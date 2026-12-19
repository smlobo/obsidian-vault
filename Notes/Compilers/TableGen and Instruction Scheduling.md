# TableGen and Instruction Scheduling

How LLVM describes instructions and CPU timing in TableGen, how list scheduling uses that description, and why a reduction needs **≥ latency × pipes** independent accumulators.

Related: [[AArch64 LLVM Backend]] (section 5 is the short version of this note), [[Data Dependence Graph (DDG)]], [[Register Allocation]], [[Matmul Inner Outer]], [[Backend]], [[Round 2 Plan]] (Day 4)

All source excerpts are from the local checkout `~/repos/llvm-project` (`dfa8a1b0a`, Oct 2026). All tool output was run on that build and on an M2 Pro.

---

# Part 1: TableGen

## 1.1 What it is

TableGen is LLVM's **declarative record language**. It's used wherever LLVM would otherwise need large, repetitive C++ tables: instructions, registers, calling conventions, scheduling models, intrinsics, and MLIR ops (you used it as **ODS** in the Toy tutorial).

It runs in two stages:

1. **Frontend** (`llvm-tblgen` / `mlir-tblgen`): parses `.td` files, expands classes, multiclasses and loops, and produces a flat set of **records** (`def`s with typed fields).
2. **Backend**: a C++ generator chosen by a flag walks those records and writes a `.inc` file that the target's C++ `#include`s.

| Backend flag | Generates | Used by |
| --- | --- | --- |
| `-gen-register-info` | register enums, classes, sub-registers, aliases | everything |
| `-gen-instr-info` | opcode enum, `MCInstrDesc` table (operands, flags, sched class) | everything |
| `-gen-dag-isel` | SelectionDAG matcher table from `Pattern`s | instruction selection |
| `-gen-global-isel` | GlobalISel matcher | GlobalISel |
| `-gen-asm-writer` / `-gen-asm-matcher` | printer and assembler parser from `AsmString` | `llc -S`, `llvm-mc` |
| `-gen-emitter` / `-gen-disassembler` | encoder and decoder from `Inst{}` bits | object emission, `llvm-objdump` |
| `-gen-callingconv` | argument and return assignment | ABI lowering |
| `-gen-subtarget` | CPU features + **scheduling model tables** | scheduler, `llvm-mca`, cost models |
| `mlir-tblgen -gen-op-defs/-decls` | MLIR op classes | MLIR dialects |

## 1.2 The language

| Feature | Syntax | Meaning |
| --- | --- | --- |
| Types | `bit`, `bits<n>`, `int`, `string`, `list<T>`, `dag`, a class name | static types, checked at parse time |
| Class | `class Reg<string n, int enc> { string Name = n; }` | a template with parameters and fields; produces no record by itself |
| Def | `def X0 : Reg<"x0", 0>;` | one concrete record |
| Override | `let Latency = 5;` inside a body, or `let X = 1 in { ... }` around defs | set fields after inheritance |
| Multiclass | `multiclass M<...> { def _a : ...; def _b : ...; }` | a template that produces **several** defs |
| Defm | `defm FMLA : M<...>;` | instantiate a multiclass; record names are `FMLA` + suffix (`FMLAv4f32`) |
| Loops | `foreach i = 0-7 in def R#i : ...;` | generate records |
| Paste | `"r" # i` | concatenate names or strings |
| Bang operators | `!add`, `!if`, `!eq`, `!listconcat`, `!foreach`, `!cast<T>` | compile-time functions |
| `dag` | `(outs V128:$dst)`, `(set V128:$dst, (fma ...))` | an operator plus named arguments; used for operand lists and patterns |

A tiny example (`toy.td`):

```tablegen
class Reg<string n, int enc> { string Name = n; int Encoding = enc; }
multiclass GPRPair<string p, int base> {
  def _x : Reg<p # "x", base>;
  def _w : Reg<p # "w", !add(base, 32)>;
}
foreach i = 0-1 in defm R#i : GPRPair<"r" # i, i>;
let Encoding = 99 in def ZR : Reg<"zr", 0>;
```

Running `llvm-tblgen toy.td` with no backend prints the expanded records:

```
def R0_w {	// Reg
  string Name = "r0w";
  int Encoding = 32;
}
def R0_x { ... Encoding = 0; }
def R1_w { ... Encoding = 33; }
def R1_x { ... Encoding = 1; }
def ZR   { string Name = "zr"; int Encoding = 99; }    // the `let` won
```

One `foreach` × one `defm` gave four records. Real targets use this to describe hundreds of instruction variants with a few lines each.

## 1.3 A real instruction: `fmla v0.4s, v1.4s, v2.4s`

**Step 1: the `defm`** (`AArch64InstrInfo.td:6534`):
```tablegen
defm FMLA : SIMDThreeSameVectorFPTied<0, 0, 0b001, "fmla",
            TriOpFrag<(any_fma node:$RHS, node:$MHS, node:$LHS)> >;
```

**Step 2: the multiclass** makes one def per vector type (`v4f16`, `v8f16`, `v2f32`, `v4f32`, `v2f64`), each with an ISel pattern for that type:
```tablegen
multiclass SIMDThreeSameVectorFPTied<bit U, bit S, bits<3> opc,
                                 string asm, SDPatternOperator OpNode> {
  ...
  def v2f32 : BaseSIMDThreeSameVectorTied<0, U, {S,0b01}, {0b11,opc}, V64, ...
```

**Step 3: the base class** holds encoding, operands, syntax, the tied-operand constraint, and the **scheduling hook** (`AArch64InstrFormats.td:6366`):
```tablegen
class BaseSIMDThreeSameVectorTied<bit Q, bit U, bits<3> size, bits<5> opcode,
                        RegisterOperand regtype, string asm, string kind,
                        list<dag> pattern>
  : I<(outs regtype:$dst), (ins regtype:$Rd, regtype:$Rn, regtype:$Rm), asm,
      "{\t$Rd" # kind # ", $Rn" # kind # ", $Rm" # kind #
      "|" # kind # "\t$Rd, $Rn, $Rm}", "$Rd = $dst", pattern>,
    Sched<[!if(Q, WriteVq, WriteVd)]> {        // ← generic scheduling class
  bits<5> Rd; bits<5> Rn; bits<5> Rm;
  let Inst{31}    = 0;
  let Inst{30}    = Q;                         // 128-bit (q) vs 64-bit (d)
  let Inst{28-24} = 0b01110;
  let Inst{20-16} = Rm;
  let Inst{9-5}   = Rn;
  let Inst{4-0}   = Rd;
}
```

**Step 4: the flattened record**, from `llvm-tblgen -I ../../../include -I . AArch64.td --print-records` (1.6 million lines in total):
```
def FMLAv4f32 {	// InstructionEncoding Instruction AArch64Inst EncodedI I Sched BaseSIMDThreeSameVectorTied
  int Size = 4;
  list<Predicate> Predicates = [HasNEON];
  dag OutOperandList = (outs V128:$dst);
  dag InOperandList = (ins V128:$Rd, V128:$Rn, V128:$Rm);
  string AsmString = "fmla{	$Rd.4s, $Rn.4s, $Rm.4s|.4s	$Rd, $Rn, $Rm}";
  list<dag> Pattern = [(set (v4f32 V128:$dst), (anonymous_19373 (v4f32 V128:$Rd), ...))];
  list<SchedReadWrite> SchedRW = [WriteVq];
  string Constraints = "$Rd = $dst";
  ...
}
```

What each field drives:

| Field | Consumed by |
| --- | --- |
| `Inst{...}` bits | encoder and disassembler |
| `AsmString` | asm printer and parser |
| `OutOperandList` / `InOperandList` | `MCInstrDesc` operand info |
| `Constraints = "$Rd = $dst"` | **tied operand**: the accumulator is read and written in the same register. The two-address pass inserts a copy if needed (see [[Register Allocation]]). |
| `Pattern` | instruction selection: `fma(a, b, acc)` on `v4f32` → `FMLAv4f32` |
| `Predicates = [HasNEON]` | only selected when the subtarget has NEON |
| `SchedRW = [WriteVq]` | **the link to the scheduling model** (Part 3) |

## 1.4 Exploring it yourself

```bash
cd ~/repos/llvm-project/llvm/lib/Target/AArch64
```
```bash
~/repos/llvm-project/build/bin/llvm-tblgen -I ../../../include -I . AArch64.td --print-records > /tmp/aarch64.records
```
```bash
awk '/^def FMLAv4f32 \{/,/^\}/' /tmp/aarch64.records
```

The generated `.inc` files are already in the build tree: `build/lib/Target/AArch64/AArch64Gen*.inc`. Start with `AArch64GenSubtargetInfo.inc` for the scheduling tables.

---

# Part 2: Instruction scheduling (theory)

## 2.1 Why schedule

- **In-order cores** (Cortex-A53/A55, many embedded and accelerator control cores) stall the moment an instruction's operand isn't ready. Static order is everything.
- **Out-of-order cores** (AmpereOne, Neoverse, Apple M) reorder within their window (a 192-entry reorder buffer on Ampere1). Scheduling still matters for:
  - long dependency chains, which out-of-order execution **cannot break**
  - front-end and dispatch limits (4-wide on Ampere1)
  - register pressure: the schedule decides how many values are live at once, so it decides spills
  - macro-fusion: keeping `cmp` + `b.cond` and similar pairs adjacent
  - loops larger than the out-of-order window

## 2.2 Latency vs throughput

| Term | Definition | Ampere1 vector `FMLA` (fp32/fp64) |
| --- | --- | --- |
| **Latency** | cycles from issue until a dependent instruction can use the result | 5 |
| **Pipes** | units that can execute it | 2 (`X` and `Y`, the `XY` group) |
| **Reciprocal throughput** | cycles between independent issues, per instruction | 0.5 (2 per cycle) |

Pipes are **pipelined**: each accepts a new FMA every cycle even though each FMA takes 5 cycles. So to keep the machine full you need

> **in flight = latency × pipes**   (Little's law: occupancy = rate × time)

That's 5 × 2 = **10** on Ampere1 and 4 × 4 = **16** on an Apple M-series P-core.

## 2.3 Why reductions need ≥ latency × pipes accumulators

`acc = fma(acc, a, b)` in a loop is a **loop-carried dependency chain**. Each FMA waits for the previous one, so you get one per *latency*, no matter how many pipes there are. Splitting into N accumulators gives N independent chains. Throughput grows linearly until N = latency × pipes, then plateaus.

**Measured on an M2 Pro** (NEON `vfmaq_f32`, N independent accumulators):

| N | FMA/ns | |
| ---: | ---: | --- |
| 1 | 0.79 | latency bound |
| 2 | 1.68 | |
| 4 | 3.40 | |
| 8 | 6.81 | |
| 12 | 9.94 | |
| **16** | **12.80** | plateau = 4 pipes × ~3.5 GHz |
| 20, 24 | ~12.4 | no gain |

**Predicted for Ampere1 by `llvm-mca`** (`-mcpu=ampere1`, loop of N `fmla` + `subs` + `b.ne`, 1000 iterations):

| N | Cycles/iteration | FMA/cycle |
| ---: | ---: | ---: |
| 1 | 5.00 | 0.20 |
| 2 | 5.00 | 0.40 |
| 4 | 5.00 | 0.80 |
| 8 | 5.01 | 1.60 |
| **10** | **5.01** | **2.00** ← full |
| 12 | 6.01 | 2.00 |

Up to 10, the iteration time is the **latency** (5 cycles) and adding accumulators is free. Past 10, it's the **throughput** (N ÷ 2 cycles).

Notes:
- **Out-of-order execution didn't help** with one accumulator on the M2, a very wide out-of-order core. It can only overlap *independent* work.
- **Compilers only split floating-point reductions under fast-math** (`-ffast-math`, `-fassociative-math`, or `reassoc` flags on the IR), because reassociation changes rounding. When allowed, the loop vectorizer's **interleave count** does exactly this. [[AArch64 LLVM Backend]] records `ampere1` getting 4 `sdot` accumulators where `neoverse-n1` gets 2.
- **GEMM micro-kernels:** an outer-product register tile gives every output element its own chain. A 4×4 fp32 tile = 4 accumulator registers (latency bound on Ampere1). An 8×8 tile = 16 (enough). See [[Matmul Inner Outer]].
- **The cost is registers.** Each accumulator is a live vector register, out of 32. This is where scheduling and register allocation pull against each other.

## 2.4 The dependence DAG

For one **scheduling region** (a basic block, or part of one between calls and other barriers):

- **Nodes** (`SUnit`s in LLVM): instructions.
- **Edges** (`SDep`s), weighted by latency:

| Kind | Cause | Latency | Notes |
| --- | --- | --- | --- |
| **Data** (true, read after write) | consumer reads the producer's result | producer's latency, minus any `ReadAdvance` | the real constraint |
| **Anti** (write after read) | a later instruction overwrites a register an earlier one reads | 0 | caused by register reuse; mostly absent before allocation (virtual regs, SSA) |
| **Output** (write after write) | two writes to the same register | ≥ 1 | same |
| **Order** | memory ordering (may-alias loads/stores), side effects, barriers | 0 or more | alias analysis removes many |
| **Artificial / Weak** | scheduler-added hints: clustering, macro-fusion | 0 | `Weak` edges can be violated |

- **Depth** of a node: longest latency path from the region's entry. **Height**: longest latency path to the exit (including its own latency).
- **Critical path** = the maximum height. It's a lower bound on the schedule length.

The same structure as [[Data Dependence Graph (DDG)]], at machine-instruction level.

## 2.5 List scheduling

The standard algorithm, a greedy heuristic:

```
compute height(n) for every node          // reverse topological order
cycle = 0; ready = { nodes with no predecessors }
while unscheduled nodes remain:
    for each issue slot this cycle:
        pick the ready node with the highest priority whose functional unit is free
        schedule it at this cycle; mark its unit busy
    cycle += 1
    move to ready every node whose predecessors' results are available by `cycle`
    (nothing ready → a stall cycle)
```

- **Priority:** usually **height (critical path)**. Ties are broken by number of successors (unblocks more work), register pressure, or source order.
- **Top-down** fills cycles from the start. **Bottom-up** schedules from the end. That makes it easier to see when a value's last use is placed, i.e. when it stops being live, so pressure tracking is easier. LLVM's `GenericScheduler` does both and picks between the two ends.
- **Complexity:** optimal scheduling with resource constraints is NP-hard. List scheduling is O(n²) naively, O(n log n) with a heap. For identical parallel units it's within **2×** of optimal (Graham's bound), and much closer in practice.

### Worked example (single issue; load = 4, mul = 3, add = 1)

```
a: ldr  x1, [x0]        lat 4   height 9  (a→c→d→g: 4+1+3+1)
b: ldr  x2, [x0, #8]    lat 4   height 9
c: add  x3, x1, x2      lat 1   height 5
d: mul  x4, x3, x9      lat 3   height 4
e: add  x5, x7, #1      lat 1   height 3
f: add  x6, x5, #1      lat 1   height 2
g: stp  x4, x6, [x8]            height 1
```

![[InstSchedExample]]
List scheduling by height, showing the ready list each cycle:

| Cycle | Ready list (height) | Picked | Why |
| --- | --- | --- | --- |
| 1 | a (9), b (9), e (3) | **a** | highest height (tie with b, broken by order) |
| 2 | b (9), e (3) | **b** | 9 beats 3 |
| 3 | **e (3)** | **e** | nothing else is ready |
| 4 | f (2) | **f** | e's 1-cycle result is ready, so f is |
| 5 | *(empty)* | stall | c still waits for b's load |
| 6 | c (5) | **c** | b issued at 2 + latency 4 = ready at 6 |
| 7 | d (4) | **d** | |
| 8–9 | *(empty)* | stall | mul latency 3: d's result is ready at 10 |
| 10 | g (1) | **g** | |

At cycle 3, `e` isn't picked for its priority: it's the only ready instruction. `c` waits for both loads, `d` and `g` are further down that chain, and `f` depends on `e`. Issuing `e` and `f` there does useful work during cycles the processor would otherwise spend waiting for the loads.

Result: 10 cycles, which is optimal (the critical path gives a bound of 9, plus 1 because single issue delays `b`). For comparison, a bad order that issues `e` and `f` before the loads finishes in 12: the loads start 2 cycles later and nothing is left to fill their latency.

## 2.6 Beyond one block

| Technique | Idea | In LLVM |
| --- | --- | --- |
| **Trace / superblock scheduling** | schedule along a hot path across branches, with fix-up code | not in the main pipeline |
| **Software pipelining (modulo scheduling)** | overlap iterations of a loop: iteration i+1's loads start during iteration i's math. II = initiation interval, bounded below by resources and by recurrence (loop-carried latency) | `MachinePipeliner` (added by Hexagon, PowerPC, ARM, RISC-V, AMDGPU; on AArch64 off by default, `-aarch64-enable-pipeliner`) |
| **Unrolling + interleaving** | create independent chains (the accumulator trick) | loop vectorizer and unroller, at IR level |
| **If-conversion** | turn short branches into `csel` so both paths schedule as straight-line code | `EarlyIfConversion` uses the sched model to decide |

The **recurrence bound** for software pipelining is exactly the accumulator rule from the other direction: a loop-carried chain of latency L forces II ≥ L, unless you split the chain.

## 2.7 The central tension: latency vs register pressure

Starting loads early and keeping many chains in flight hides latency, but every in-flight value is a live register. Past the register file size, the allocator spills, and spills cost more than the stalls you avoided. So:
- the **pre-RA scheduler** tracks pressure and backs off (`RegExcess` and `RegCritical` come *before* latency in LLVM's heuristic order, see 4.3)
- the **post-RA scheduler** has fixed registers, so anti and output dependences reappear. It only fine-tunes.

---

# Part 3: The LLVM scheduling model in TableGen

## 3.1 Two layers

1. **Target-generic scheduling classes**, attached to instructions. `AArch64Schedule.td` defines named `SchedWrite`/`SchedRead` types with no timing:
   ```tablegen
   def WriteI     : SchedWrite; // ALU
   def WriteIM64  : SchedWrite; // 64-bit Multiply
   def ReadIMA    : SchedRead;  // 32/64-bit Multiply Accumulate
   def WriteVq    : SchedWrite; // 128-bit vector op
   ```
   Instructions name them with `Sched<[...]>`. One entry per def operand (writes), then per use operand (reads). `FMLAv4f32` gets `[WriteVq]`.
2. **Per-CPU machine models** (`AArch64SchedAmpere1.td`, `...NeoverseN1.td`, …) say what each generic class *costs* on that CPU: latency, micro-ops, functional units. `-mcpu=` picks the model.

This split means one instruction definition serves 40 CPUs, and adding a CPU means writing one file.

## 3.2 `SchedMachineModel`: whole-CPU parameters

Ampere1 (`AArch64SchedAmpere1.td`):

```tablegen
def Ampere1Model : SchedMachineModel {
  let IssueWidth            =   4;  // 4-way decode and dispatch
  let MicroOpBufferSize     = 192;  // re-order buffer size
  let LoadLatency           =   4;  // Optimistic load latency
  let MispredictPenalty     =  10;  // Branch mispredict penalty
  let LoopMicroOpBufferSize =  32;  // Instruction queue size
  let CompleteModel = 0;
  list<Predicate> UnsupportedFeatures = !listconcat(SVEUnsupported.F, SMEUnsupported.F,
                                                    PAUnsupported.F, [HasMTE]);
}
```

| Field | Used for |
| --- | --- |
| `IssueWidth` | micro-ops per cycle; a scheduler resource limit |
| `MicroOpBufferSize` | out-of-order window size. `0` = in-order (strict stalls), large = out-of-order (latency is a soft constraint) |
| `LoadLatency` | default load latency |
| `MispredictPenalty` | branch vs `csel` decisions (early if-conversion) |
| `LoopMicroOpBufferSize` | runtime unroll heuristics (fit the loop buffer) |
| `CompleteModel` | `1` = tblgen errors if any instruction lacks a scheduling class |
| `UnsupportedFeatures` | instructions the core doesn't have (Ampere1: no SVE, SME, PAuth, MTE), so the model may omit them |

## 3.3 `ProcResource`: the functional units

```tablegen
// Ampere-1 has 12 pipelines that 8 independent scheduler (4 integer, 2 FP,
// and 2 memory) issue into.
def Ampere1UnitA  : ProcResource<2>;  // integer single-cycle, branch, and flags r/w
def Ampere1UnitB  : ProcResource<2>;  // integer single-cycle, and complex shifts
def Ampere1UnitBS : ProcResource<1>;  // integer multi-cycle
def Ampere1UnitL  : ProcResource<2>;  // load
def Ampere1UnitS  : ProcResource<2>;  // store address calculation
def Ampere1UnitX  : ProcResource<1>;  // FP and vector operations, and flag write
def Ampere1UnitY  : ProcResource<1>;  // FP and vector operations, and crypto
def Ampere1UnitZ  : ProcResource<1>;  // FP store data and FP-to-integer moves

def Ampere1UnitAB : ProcResGroup<[Ampere1UnitA, Ampere1UnitB]>;
def Ampere1UnitXY : ProcResGroup<[Ampere1UnitX, Ampere1UnitY]>;
```

- `ProcResource<N>`: N identical units.
- `ProcResGroup`: "any one of these". `XY` = either FP pipe, so plain FP and vector ops have 2-wide throughput, while crypto only uses `Y` and FP compares only use `X`.
- **`BufferSize`** says how the unit queues work:
  - `-1` (default): shares the `MicroOpBufferSize` reservation station
  - `0`: in-order dispatch group
  - `1`: in-order unit inside an out-of-order core, where back-to-back dependent ops always bubble
  - `> 1`: its own reservation station of that size

## 3.4 Giving a class a cost: `WriteRes`

Maps a **generic** class to resources for this CPU:

```tablegen
def : WriteRes<WriteI,     [Ampere1UnitAB]>;            // ALU: 1 cycle (default), A or B
def : WriteRes<WriteISReg, [Ampere1UnitB, Ampere1UnitA]> {
  let Latency = 2;  let NumMicroOps = 2;
}                                                       // ALU of shifted reg: 2 uops
def : WriteRes<WriteID32,  [Ampere1UnitBS]> { let Latency = 18; }   // 32-bit divide
def : WriteRes<WriteFMul,  [Ampere1UnitXY]> { let Latency = 5; }
def : WriteRes<WriteFDiv,  [Ampere1UnitXY]> { let Latency = 34; }
def : WriteRes<WriteVq,    [Ampere1UnitXY]> { let Latency = 3; }    // 128-bit vector op
def : WriteRes<WriteVLD,   [Ampere1UnitL, Ampere1UnitL]> { let Latency = 5; }
```

Fields (`ProcWriteResources` in `TargetSchedule.td`):

| Field | Meaning |
| --- | --- |
| resource list | units used, one entry per unit occupied |
| `Latency` | cycles until the result is available (default 1) |
| `NumMicroOps` | micro-ops it costs (default 1) |
| `ReleaseAtCycles` | how many cycles each unit stays **busy**. Lets a non-pipelined divider block its unit, e.g. NeoverseN1 uses `let ReleaseAtCycles = [3]` |
| `AcquireAtCycles` | the cycle the unit is first needed (later stages) |
| `BeginGroup` / `EndGroup` / `SingleIssue` | dispatch-group constraints |
| `Unsupported` | the instruction doesn't exist on this core |

> **Latency ≠ occupancy.** `Latency = 5` with the default `ReleaseAtCycles = 1` means the pipe is free next cycle (fully pipelined). `Latency = 34, ReleaseAtCycles = [17]` would mean the divider is busy for 17 cycles.

## 3.5 Per-instruction overrides: `SchedWriteRes` + `InstRW`

When a generic class is too coarse, define a named write and assign it to instructions by name or regex:

```tablegen
def Ampere1Write_5cyc_1XY : SchedWriteRes<[Ampere1UnitXY]> {
  let Latency = 5;
  let NumMicroOps = 1;
}

def : InstRW<[Ampere1Write_5cyc_1XY], (instregex "^FML[AS]v.[if](32|64)")>;   // line 914
def : InstRW<[Ampere1Write_6cyc_1XY], (instregex "^FMULX?v.[if](32|64)")>;
def : InstRW<[Ampere1Write_1cyc_1A],  (instrs Bcc, BL, RET)>;
```

**This is exactly what happens to `FMLAv4f32`:** its definition says `Sched<[WriteVq]>`, and Ampere1's `WriteVq` is 3 cycles. But the `InstRW` regex matches `FMLAv4f32`, so its real class is `Ampere1Write_5cyc_1XY`: 5 cycles on either FP pipe. That's why `llvm-mca` reports:

```
[1]    [2]    [3]    Instructions:          [1] uOps  [2] Latency  [3] RThroughput
 1      5     0.50   fmla v0.4s, v30.4s, v31.4s
```

Naming convention in AArch64 models: `<CPU>Write_<latency>cyc_<count><unit>`, e.g. `Ampere1Write_7cyc_1L_1XY` = 7 cycles, one load unit + one FP unit.

## 3.6 Forwarding: `ReadAdvance`

A read operand can consume a value **earlier** than the producer's full latency, when the hardware forwards it straight into a later stage:

```tablegen
def : ReadAdvance<ReadI,   0>;                          // no forwarding
def : ReadAdvance<ReadIMA, 1, [WriteIM32, WriteIM64]>;  // multiply-accumulate
```

`ReadIMA` is the **accumulator** input of `madd`. If it comes from another multiply (`WriteIM32`/`WriteIM64`), it's read 1 cycle late, so a chain of `madd`s through the accumulator costs latency − 1 per step. This is the hardware's own trick for accumulation chains. Effective edge latency = `producer Latency − ReadAdvance`.

## 3.7 Instructions whose cost depends on operands: `SchedWriteVariant`

```tablegen
def Ampere1Write_Arith : SchedWriteVariant<[
    SchedVar<RegExtendedPred, [Ampere1Write_2cyc_2AB]>,   // add x0, x1, w2, sxtw
    SchedVar<IsCheapLSL,      [Ampere1Write_1cyc_1AB]>,   // add x0, x1, x2, lsl #≤4
    SchedVar<NoSchedPred,     [Ampere1Write_2cyc_1B_1AB]>]>;  // anything else
```

Predicates (`AArch64SchedPredicates.td`) inspect the `MachineInstr` or `MCInst`: shift amounts, extend kinds, zero registers. The first matching variant wins. TableGen generates `resolveSchedClass()` C++ that the scheduler and `llvm-mca` both call.

## 3.8 What TableGen generates, and who reads it

`-gen-subtarget` writes `AArch64GenSubtargetInfo.inc`:
- `MCSchedClassDesc` per scheduling class: number of micro-ops, index ranges into the tables below
- `MCWriteProcResEntry` table: which units, for how many cycles
- `MCWriteLatencyEntry` table: latency per def operand
- `MCReadAdvanceEntry` table: forwarding
- `MCProcResourceDesc`: unit names, counts, buffer sizes
- `resolveVariantSchedClass` for the variants

The C++ interface is **`TargetSchedModel`** (`computeInstrLatency`, `computeOperandLatency`, `getProcResource`, `getIssueWidth`, …). Consumers:

| Consumer                                  | Uses                                                                |
| ----------------------------------------- | ------------------------------------------------------------------- |
| **MachineScheduler** (pre-RA and post-RA) | edge latencies, resource balance, stalls                            |
| **MachineCombiner**                       | e.g. whether `madd` beats `mul` + `add` on this CPU's critical path |
| **EarlyIfConversion**                     | branch vs `csel`, using `MispredictPenalty` and latencies           |
| **MachinePipeliner**                      | resource and recurrence bounds for II                               |
| **`llvm-mca`**                            | the whole model, simulated                                          |
| **`llvm-exegesis`**                       | measures real hardware to check or build models                     |
| **SelectionDAG list scheduler**           | linearizes the DAG after ISel (`-pre-RA-sched`)                     |

> The **IR-level** cost models (`TargetTransformInfo`, used by the vectorizers and the inliner) are separate hand-written C++ cost tables. They're informed by the same hardware data but are **not** generated from the scheduling model.

## 3.9 Itineraries (the older model)
Before machine models, targets described pipelines with **itineraries** (`InstrItinData`: stage-by-stage resource reservations). They're still used by some in-order and VLIW targets (Hexagon). New models use the per-operand `SchedWrite` style above. `ItinRW` bridges the two.

## 3.10 How a CPU name picks a model: the Ampere `-mcpu` options

Each `-mcpu` name is a `ProcessorModel` in `AArch64Processors.td` that ties together **three** things: the scheduling model, the ISA features (what instructions exist), and the tuning flags (how to optimize):

```tablegen
def : ProcessorModel<"ampere1",  Ampere1Model,    ProcessorFeatures.Ampere1,  [TuneAmpere1]>;
def : ProcessorModel<"ampere1a", Ampere1Model,    ProcessorFeatures.Ampere1A, [TuneAmpere1A]>;
def : ProcessorModel<"ampere1b", Ampere1BModel,   ProcessorFeatures.Ampere1B, [TuneAmpere1B]>;
def : ProcessorModel<"ampere1c", NeoverseN3Model, ProcessorFeatures.Ampere1C, [TuneAmpere1C]>;
```

| `-mcpu` | Architecture | Scheduling model | Notable features |
| --- | --- | --- | --- |
| **`neoverse-n1`** | Armv8.2 | `NeoverseN1Model` | **Ampere Altra / Altra Max**: those use Arm's own Neoverse N1 core, so they have no Ampere-specific name |
| **`ampere1`** | Armv8.6 | `Ampere1Model` | first AmpereOne core: NEON, bf16, fp16, int8 dot product and `i8mm` (int8 matrix multiply), crypto, LSE atomics; no SVE |
| **`ampere1a`** | Armv8.6 | `Ampere1Model` (shared) | `ampere1` + **MTE** (memory tagging), SM4; one extra fusion pair (`FuseAddSub2RegAndConstOne`) |
| **`ampere1b`** | Armv8.7 | **`Ampere1BModel`** (its own; dispatch width 12) | + CSSC (scalar `abs`/`min`/`max`/`cnt`), WFxT; tuning adds **select optimization** (treats `csel` as costly when the branch is predictable) |
| **`ampere1c`** | **Armv9.2** | **`NeoverseN3Model`** (borrowed) | first Ampere core with **SVE2**, plus **FP8 FMA**, **LUT** (table lookup), SVE bf16 arithmetic, SVE crypto. Drops the `ldp`/`stp` aligned-only restriction |

**Shared tuning (`TuneAmpere1*`):**
- post-RA scheduler on
- macro-fusion of `cmp`/arithmetic + `b.cc`, `adrp` + `add`, AES pairs, address and literal forming
- cheap shifted ALU operands (`ALULSLFast`)
- aggressive FMA formation
- interleave factor 4
- `ampere1`, `ampere1a` and `ampere1b` only pair loads and stores (`ldp`/`stp`) when the address is aligned

**Interview points:**
- **`ampere1c` has no scheduling model of its own yet.** It borrows Arm's Neoverse N3 model, the same kind of stand-in as `apple-m2` using the 2013 Cyclone model (5.1). Writing and tuning that model is exactly the kind of backend work a small Ampere compiler team would own.
- **`ampere1c`'s features point at AI:** SVE2, FP8 FMA, table lookup (useful for low-bit quantized weights) and bf16. Compare `ampere1`, whose `UnsupportedFeatures` list includes SVE.
- **The models differ in width:** `ampere1` dispatches 4 micro-ops per cycle and `ampere1b` 12, both with 2 FP/vector pipes.
- **Not known:** which product name each LLVM name corresponds to (for example, which one AmpereOne M is). Ask rather than guess.

See them all with:
```bash
llc -mtriple=aarch64 -mcpu=help 2>&1 | grep -i ampere
```

## 3.11 `ampere1c` latency table (from the scheduling model)

LLVM's AArch64 target has **~9,300 instruction records** (~6,400 that aren't pseudos), far too many for a table. Below are **96 representative instructions** covering each class that matters for compiler and kernel work, read from the scheduling model with `llvm-mca -instruction-info`, with `ampere1` alongside for comparison.

> **Caveat:** `ampere1c` uses the borrowed **`NeoverseN3Model`** (3.10). These are **Arm Neoverse N3 numbers, not measured on Ampere silicon**. The `ampere1` column is Ampere's own model, but it has approximations too: its dividers show a reciprocal throughput of 0.5–1 despite 18–62 cycle latency, i.e. they're modeled as pipelined (no `ReleaseAtCycles`), which real dividers are not.

### The execution units behind the numbers

Reciprocal throughput (RThr) follows from **how many units can run an instruction**. A fully pipelined, single-µop instruction that can go to *n* units has RThr = 1/*n*. From `AArch64SchedNeoverseN3.td` (used by `ampere1c`) and `AArch64SchedAmpere1.td`:

| Unit class | `ampere1c` (N3 model) | `ampere1` | RThr for a 1-µop instruction | Examples in the tables below |
| --- | --- | --- | --- | --- |
| **Dispatch** (µops per cycle) | 5 | 4 | floor of **0.20** / **0.25** per µop | `ptrue` 0.20 on `ampere1c` |
| **Integer ALU** (single-cycle) | 4: `S` ×2 + `M0` + `M1` | 4: `A` ×2 + `B` ×2 | **0.25** / **0.25** | `add`, `and`, `mov` |
| ↳ ALU ops limited to one pair | — | `A` ×2 (flags, branches) or `B` ×2 (shifts) | – / **0.50** | `adds`, `cmp`, `csel`, `lsl` on `ampere1` |
| **Integer multi-cycle** (mul, div) | 2: `M0`, `M1` | 1: `BS` | **0.50** / **1.00** | `mul` |
| ↳ not pipelined (divider) | `M` held for several cycles | modeled as pipelined (simplification) | **7.00** / 1.00 | `sdiv` |
| **Branch** | 2: `B` ×2 | 2: `A` ×2 | **0.50** / **0.50** | `b.eq`, `cbz` |
| **Load** | 3: `L01` ×2 + `L2` | 2: `L` ×2 | **0.33** / **0.50** | `ldr`, `ld1`, `ld1w` |
| **Store address** | 2: `L01` ×2 | 2: `S` ×2 | **0.50** / **0.50** | `str`, `stp` |
| **Store data** | 2: `D` ×2 (integer) | 1: `Z` (FP/vector data) | – / **1.00** for vector stores | `str q0` on `ampere1` |
| **FP / SIMD** | 2: `V0`, `V1` | 2: `X`, `Y` | **0.50** / **0.50** | `fadd`, `fmla`, `sdot`, `tbl` |
| ↳ FP/SIMD ops on one pipe only | `V0` only | `X` only (FP compare) or `Y` only (crypto) | **1.00** | vector `mul`/`mla`, `sshr`, `smull` on `ampere1c`; `fcmp` on `ampere1` |

**Reading RThr with this table:**
- **1/units:** `add` = 0.25 (4 ALUs), `ldr` = 0.33 on `ampere1c` (3 load pipes) vs 0.50 on `ampere1` (2), `fmla` = 0.50 on both (2 FP pipes).
- **Larger than 1/units** means one of:
  - **more µops** sharing the same units: `ldp` 0.67 = 2 load µops ÷ 3 pipes; `fdiv v0.4s` 4.00 = 4 µops on one divider
  - **a unit held for several cycles** (`ReleaseAtCycles`, 3.4): `sdiv` 7.00
  - **fewer eligible units** than the class has: the "↳ one pipe only" rows
- **Dispatch is a floor for the whole loop:** total µops ÷ 5 (`ampere1c`) or ÷ 4 (`ampere1`) cycles per iteration, whatever the per-unit numbers say.

Columns: **Lat** = latency (cycles), **RThr** = reciprocal throughput (cycles per instruction when independent, see 2.2), **µops** = micro-ops. "—" = instruction not available on `ampere1` (no CSSC, no SVE, no FP8/LUT).

### Integer and branch

| Instruction               | `ampere1c` Lat | RThr | µops | `ampere1` Lat | RThr |
| ------------------------- | -------------: | ---: | ---: | ------------: | ---: |
| `add x0, x1, x2`          |              1 | 0.25 |    1 |             1 | 0.25 |
| `add x0, x1, x2, lsl #2`  |              1 | 0.25 |    1 |             1 | 0.25 |
| `add x0, x1, x2, lsl #12` |              2 | 0.50 |    1 |             2 | 0.50 |
| `add x0, x1, w2, sxtw`    |              2 | 0.50 |    1 |             2 | 0.50 |
| `adds x0, x1, x2`         |              1 | 0.25 |    1 |             1 | 0.50 |
| `and x0, x1, x2`          |              1 | 0.25 |    1 |             1 | 0.25 |
| `lsl x0, x1, #3`          |              1 | 0.25 |    1 |             1 | 0.50 |
| `mov x0, #1234`           |              1 | 0.25 |    1 |             1 | 0.25 |
| `movk x0, #1, lsl #16`    |              1 | 0.25 |    1 |             1 | 0.25 |
| `csel x0, x1, x2, eq`     |              1 | 0.25 |    1 |             1 | 0.50 |
| `cmp x0, x1`              |              1 | 0.25 |    1 |             1 | 0.50 |
| `mul x0, x1, x2`          |              2 | 0.50 |    1 |             3 | 1.00 |
| `madd x0, x1, x2, x3`     |              2 | 1.00 |    1 |             3 | 1.00 |
| `smulh x0, x1, x2`        |              3 | 0.50 |    1 |             3 | 1.00 |
| `sdiv w0, w1, w2`         |              7 | 7.00 |    1 |            18 | 1.00 |
| `sdiv x0, x1, x2`         |              7 | 7.00 |    1 |            34 | 1.00 |
| `clz x0, x1`              |              1 | 0.25 |    1 |             1 | 0.25 |
| `abs x0, x1` (CSSC)       |              1 | 0.25 |    1 |             — |    — |
| `smax x0, x1, x2` (CSSC)  |              1 | 0.25 |    1 |             — |    — |
| `cnt x0, x1` (CSSC)       |              1 | 0.25 |    1 |             — |    — |
| `b.eq` / `cbz`            |              1 | 0.50 |    1 |             1 | 0.50 |
| `bl`                      |              1 | 0.50 |    2 |             1 | 0.50 |
| `ret`                     |              1 | 0.50 |    1 |             1 | 0.50 |

### Loads and stores

| Instruction | `ampere1c` Lat | RThr | µops | `ampere1` Lat | RThr |
| --- | ---: | ---: | ---: | ---: | ---: |
| `ldr x0, [x1]` | 4 | 0.33 | 1 | 4 | 0.50 |
| `ldr x0, [x1, x2, lsl #3]` | 4 | 0.33 | 1 | 5 | 0.50 |
| `ldr x0, [x1], #8` (post-index) | 4 | 0.33 | 2 | 4 | 0.50 |
| `ldp x0, x1, [x2]` | 4 | 0.67 | 2 | 4 | 1.00 |
| `str x0, [x1]` | 1 | 0.50 | 2 | 1 | 0.50 |
| `stp x0, x1, [x2]` | 1 | 0.50 | 2 | 2 | 0.50 |
| `ldr q0, [x1]` | 6 | 0.33 | 1 | 4 | 0.50 |
| `ldp q0, q1, [x1]` | 6 | 0.67 | 2 | 5 | 1.00 |
| `str q0, [x1]` | 2 | 0.50 | 2 | 2 | 1.00 |
| `ld1 {v0.4s}, [x1]` | 6 | 0.33 | 1 | 5 | 0.50 |
| `ld1r {v0.4s}, [x1]` (load + broadcast) | 6 | 0.33 | 1 | 7 | 0.50 |
| `ldar x0, [x1]` (acquire) | 4 | 0.33 | 1 | 4 | 0.50 |
| `ld1w {z0.s}, p0/z, [x1]` (SVE) | 6 | 0.33 | 1 | — | — |
| `st1w {z0.s}, p0, [x1]` (SVE) | 2 | 0.50 | 2 | — | — |

Three load pipes on `ampere1c` (RThr 0.33) vs two on `ampere1` (0.5).

### Scalar floating point

| Instruction | `ampere1c` Lat | RThr | µops | `ampere1` Lat | RThr |
| --- | ---: | ---: | ---: | ---: | ---: |
| `fadd d0, d1, d2` | 2 | 0.50 | 1 | 2 | 0.50 |
| `fmul d0, d1, d2` | 3 | 0.50 | 1 | 5 | 0.50 |
| `fmadd d0, d1, d2, d3` | 4 | 0.50 | 1 | 5 | 0.50 |
| `fdiv s0, s1, s2` | 7 | 1.00 | 1 | 19 | 0.50 |
| `fdiv d0, d1, d2` | 12 | 1.00 | 1 | 34 | 0.50 |
| `fsqrt d0, d1` | 12 | 1.00 | 1 | 62 | 0.50 |
| `fcmp d0, d1` | 2 | 0.50 | 1 | 5 | 1.00 |
| `fcsel d0, d1, d2, eq` | 2 | 0.50 | 1 | 11 | 1.00 |
| `fcvtzs x0, d1` (fp → int) | 3 | 1.00 | 1 | 10 | 1.00 |
| `scvtf d0, x1` (int → fp) | 3 | 1.00 | 1 | 6 | 0.50 |
| `fmov d0, x0` (GPR → FPR) | 3 | 1.00 | 1 | 4 | 1.00 |
| `fmov x0, d0` (FPR → GPR) | 3 | 0.50 | 1 | 5 | 1.00 |

### NEON (128-bit) arithmetic

| Instruction                               | `ampere1c` Lat |     RThr | µops | `ampere1` Lat |     RThr |
| ----------------------------------------- | -------------: | -------: | ---: | ------------: | -------: |
| `add v0.4s, v1.4s, v2.4s`                 |              2 |     0.50 |    1 |             3 |     0.50 |
| `mul v0.4s, v1.4s, v2.4s`                 |              4 |     1.00 |    1 |             3 |     0.50 |
| `mla v0.4s, v1.4s, v2.4s`                 |              4 |     1.00 |    1 |             3 |     0.50 |
| `fadd v0.4s, v1.4s, v2.4s`                |              2 |     0.50 |    1 |             5 |     0.50 |
| `fmul v0.4s, v1.4s, v2.4s`                |              3 |     0.50 |    1 |             6 |     0.50 |
| **`fmla v0.4s, v1.4s, v2.4s`**            |          **4** | **0.50** |    1 |         **5** | **0.50** |
| `fmla v0.4s, v1.4s, v2.s[1]` (by element) |              4 |     0.50 |    1 |             5 |     0.50 |
| `fmla v0.2d, v1.2d, v2.2d`                |              4 |     0.50 |    1 |             5 |     0.50 |
| `fmla v0.8h, v1.8h, v2.8h` (fp16)         |              4 |     0.50 |    1 |             4 |     0.50 |
| `fdiv v0.4s, v1.4s, v2.4s`                |             10 |     4.00 |    4 |            19 |     0.50 |
| `faddp v0.4s, v1.4s, v2.4s` (pairwise)    |              3 |     0.50 |    1 |             5 |     0.50 |
| `addv s0, v1.4s` (across lanes)           |              3 |     1.00 |    1 |             9 |     1.50 |
| `fmaxv s0, v1.4s` (across lanes)          |              4 |     1.00 |    2 |            10 |     1.00 |
| `smull v0.8h, v1.8b, v2.8b` (widening)    |              4 |     1.00 |    1 |             3 |     0.50 |
| `sshr v0.4s, v1.4s, #3`                   |              2 |     1.00 |    1 |             3 |     0.50 |

### ML-oriented NEON: dot product, matrix multiply, bf16, conversions

| Instruction | `ampere1c` Lat | RThr | µops | `ampere1` Lat | RThr |
| --- | ---: | ---: | ---: | ---: | ---: |
| `sdot v0.4s, v1.16b, v2.16b` (int8 dot) | 3 | 0.50 | 1 | 3 | 0.50 |
| `usdot v0.4s, v1.16b, v2.16b` (mixed sign) | 3 | 0.50 | 1 | 3 | 0.50 |
| `smmla v0.4s, v1.16b, v2.16b` (int8 2×8 · 8×2) | 3 | 0.50 | 1 | 6 | 1.00 |
| `bfdot v0.4s, v1.8h, v2.8h` | 4 | 0.50 | 1 | 2 | 0.50 |
| `bfmmla v0.4s, v1.8h, v2.8h` (bf16 matrix) | 5 | 0.50 | 1 | 4 | 1.00 |
| `bfcvtn v0.4h, v1.4s` (fp32 → bf16) | 4 | 2.00 | 2 | 7 | 1.00 |
| `fcvtn v0.4h, v1.4s` (fp32 → fp16) | 4 | 2.00 | 2 | 8 | 1.00 |
| `fcvtl v0.4s, v1.4h` (fp16 → fp32) | 4 | 2.00 | 2 | 6 | 0.50 |

### NEON data movement and permutes

| Instruction | `ampere1c` Lat | RThr | µops | `ampere1` Lat | RThr |
| --- | ---: | ---: | ---: | ---: | ---: |
| `tbl v0.16b, {v1.16b}, v2.16b` | 2 | 0.50 | 1 | 2 | 0.50 |
| `ext v0.16b, v1.16b, v2.16b, #4` | 2 | 0.50 | 1 | 2 | 0.50 |
| `zip1 v0.4s, v1.4s, v2.4s` | 2 | 0.50 | 1 | 2 | 0.50 |
| `dup v0.4s, w1` (GPR → vector) | 3 | 1.00 | 1 | 5 | 1.00 |
| `dup v0.4s, v1.s[0]` | 2 | 0.50 | 1 | 2 | 0.50 |
| `mov v0.s[1], w1` (insert) | 5 | 1.00 | 2 | 7 | 1.00 |
| `mov w0, v1.s[1]` (extract) | 2 | 1.00 | 2 | 6 | 1.00 |

### Crypto

| Instruction | `ampere1c` Lat | RThr | µops | `ampere1` Lat | RThr |
| --- | ---: | ---: | ---: | ---: | ---: |
| `aese v0.16b, v1.16b` | 2 | 0.50 | 1 | 2 | 0.50 |
| `pmull v0.1q, v1.1d, v2.1d` | 2 | 1.00 | 1 | 2 | 0.50 |
| `sha256h q0, q1, v2.4s` | 4 | 1.00 | 1 | 4 | 1.00 |

### SVE / SVE2 and new Armv9 features (`ampere1c` only)

| Instruction | Lat | RThr | µops |
| --- | ---: | ---: | ---: |
| `fadd z0.s, z1.s, z2.s` | 2 | 0.50 | 1 |
| `fmla z0.s, p0/m, z1.s, z2.s` (predicated) | 4 | 0.50 | 1 |
| `fmul z0.s, z1.s, z2.s` | 3 | 0.50 | 1 |
| `sdot z0.s, z1.b, z2.b` | 3 | 0.50 | 1 |
| `bfdot z0.s, z1.h, z2.h` | 4 | 0.50 | 1 |
| `bfmmla z0.s, z1.h, z2.h` | 5 | 0.50 | 1 |
| `whilelo p0.s, x0, x1` (loop predicate) | 2 | 0.50 | 1 |
| `ptrue p0.s` | 0 | 0.20 | 1 |
| `faddv s0, p0, z1.s` (reduction) | 4 | 1.00 | 2 |
| `uzp1 z0.s, z1.s, z2.s` | 2 | 0.50 | 1 |
| `fmlalb v0.8h, v1.16b, v2.16b` (FP8 FMA) | 2 | 0.50 | 1 |
| `famax v0.4s, v1.4s, v2.4s` (FAMINMAX) | 2 | 0.50 | 1 |
| `luti2 v0.16b, {v1.16b}, v2[0]` (LUT) | 2 | 0.50 | 1 |

**Not modeled:** `ldadd` (LSE atomic) has no scheduling info in this model, and SVE `luti2 z0.b, …` is unsupported. `llvm-mca` has to skip them. The FP8 `fmlalb` row shows 2 cycles and is flagged *may load*, which suggests it fell into a generic class rather than a real FP8 entry. Treat it as unreliable. These gaps are what you'd expect from a borrowed model.

### What the table says

- **FMA accumulator rule for `ampere1c`:** the listed `fmla` latency is 4, but the N3 model **forwards the accumulator** (`N3Rd_FPMA : SchedReadAdvance<2, ...>`, see 3.6). A chain through the accumulator operand costs 4 − 2 = **2 cycles**, so 2 × 2 pipes = **4 accumulators** fill the FP pipes. `llvm-mca -mcpu=ampere1c` confirms it: 1, 2 or 4 accumulators all run at 2 cycles per iteration (1, 2, 4 FMA per 2 cycles), and 8 takes 4. Compare **10** on `ampere1` (latency 5 × 2 pipes, no FP accumulator forwarding in its model). Integer vector `mla` is forwarded even more (`N3Rd_VMA : SchedReadAdvance<3, ...>`): a chain of `mla`s costs 1 cycle each. Forwarding only applies to the accumulator input; a chain through a multiplicand still pays the full 4 cycles.
- **Divides and square root** are 2–5× faster in the N3 model, and integer divide is modeled as **not pipelined** (RThr 7.00), which is realistic. On `ampere1` the 0.5–1.0 RThr for 18–62-cycle dividers is a modeling simplification.
- **Vector loads are slower (6 vs 4–5 cycles) but there are 3 load pipes** instead of 2.
- **GPR ↔ vector moves** (`dup`, `fmov`, lane insert/extract) are 2–5 cycles on both. Keep data in vector registers inside kernels.
- **Cross-lane reductions** (`addv`, `fmaxv`, `faddv`) cost 3–4 cycles each. Accumulate in vector lanes in the loop and reduce once at the end.
- **Matrix ops** (`smmla`, `bfmmla`) produce a 2×2 output tile per instruction at the same 0.5 throughput as `sdot`/`bfdot`, so they do more math per instruction. That's why quantized GEMM kernels use them.

### Reproduce it

```bash
llvm-mca -mtriple=aarch64 -mcpu=ampere1c -instruction-info -iterations=1 -skip-unsupported-instructions=any ops.s
```

`ops.s` is one instruction per line, with a trailing label `lbl:` for the branches. Swap `-mcpu=ampere1` for the comparison column. Instructions that `ampere1` lacks are skipped as parse failures.

## 3.12 Latency vs micro-ops

Only loosely related. They measure different things, and the model stores them as two independent fields (`Latency` and `NumMicroOps` in `WriteRes`, 3.4):

| | Measures | Limits |
| --- | --- | --- |
| **Latency** | cycles until a result can be used by a dependent instruction | **dependency chains** |
| **Micro-ops** | how many internal operations the instruction is split into; each needs a dispatch slot and a pipe | **throughput**: dispatch width and pipe occupancy |

All four combinations appear in the `ampere1c` table (3.11):

| Instruction | µops | Latency | Why |
| --- | ---: | ---: | --- |
| `fmla v0.4s` | 1 | 4 | one micro-op, but a deep FP pipeline |
| `sdiv x0, x1, x2` | 1 | 7 | one micro-op that occupies a non-pipelined divider (RThr 7) |
| `ldr x0, [x1], #8` | 2 | 4 | same latency as a plain `ldr`: the extra micro-op (base register update) runs **in parallel** |
| `mov v0.s[1], w1` | 2 | 5 | the 2 micro-ops run **in series**: move from the integer side to the vector side, then insert the lane |
| `fdiv v0.4s` | 4 | 10 | split into 4 micro-ops that share one divider; RThr 4 |

**When more micro-ops do mean more latency:** when they run in sequence, one feeding the next, as in the lane insert or a load + operate combination. When they run in parallel, as with post-index writeback or `stp` (address + data), latency doesn't grow at all.

**What micro-ops always cost is throughput:**
- **Dispatch:** `ampere1` dispatches 4 micro-ops per cycle (`IssueWidth`), so a loop body's micro-op count ÷ 4 is a lower bound on cycles per iteration. `llvm-mca` includes this in Block RThroughput.
- **Pipes:** each micro-op occupies a unit. `fdiv v0.4s` has a reciprocal throughput of 4 because its 4 micro-ops queue for the same divider.

**Latency is per result, not per instruction.** `ldr x0, [x1], #8` produces two values: the loaded `x0` (4 cycles) and the updated `x1` (about 1 cycle, from the address unit). That's why the generated tables keep a latency for each result an instruction writes (`MCWriteLatencyEntry`, 3.8), and why a pointer-increment chain through post-index loads isn't slowed by load latency.

**Interview answer:** "Latency limits dependency chains; micro-ops limit throughput. They're correlated only when an instruction's micro-ops run one after another."

---

# Part 4: The schedulers in LLVM

## 4.1 Where they run

```
SelectionDAG ISel ── SelectionDAG scheduler (linearize the DAG into MachineInstrs)
  ↓ SSA Machine IR
  … PHI elimination, two-address, register coalescing …
MachineScheduler (pre-RA)     ← most of the scheduling
  ↓
Register allocation (greedy)
  ↓
Prologue/epilogue insertion
PostMachineScheduler (post-RA) ← latency fine-tuning on physical registers
  ↓
… block placement, branch relaxation, emission
```

The main classes are in `llvm/lib/CodeGen/MachineScheduler.cpp`:
- **`ScheduleDAGMILive`** builds the DAG for each region (`SUnit`s and `SDep`s) and tracks live intervals and pressure.
- **DAG mutations** are post-processing passes that add edges before scheduling. AArch64 adds **macro-fusion** (`AArch64MacroFusion.cpp`: keep `cmp` + `b.cc`, `adrp` + `add`, `aese` + `aesmc`, … adjacent) and **load/store clustering** (neighboring addresses, so the load/store optimizer can later form `ldp`/`stp`).
- **`GenericScheduler`** is the strategy that picks the next instruction.
- **`SchedBoundary`** (one for Top, one for Bot) tracks the current cycle, micro-ops issued this cycle, reserved resources, and hazards for its end of the region.

## 4.2 GenericScheduler: bidirectional list scheduling

The region is scheduled from **both ends at once**. Each step, take the best candidate from the top ready queue and the best from the bottom ready queue, compare them, and commit one. The schedule grows from both ends and meets in the middle.

It also decides per region whether it's **latency limited** (critical path > resource bound, so prioritize latency) or **resource limited** (some unit is oversubscribed, so balance resources).

## 4.3 The heuristic order: `GenericScheduler::tryCandidate`

From the source, in order. The first rule that distinguishes two candidates decides:

1. **`tryBiasPhysRegs`**: keep copies to and from physical registers (argument and return registers) at the edges of the region
2. **`RegExcess`**: don't push any register class **above its limit**
3. **`RegCritical`**: don't raise pressure in already-critical register classes
4. *(same end only)* **latency, if the loop is acyclic-latency-limited**
5. *(same end only)* **`Stall`**: fewer stall cycles from unbuffered (in-order) resources
6. **`Cluster`**: keep clustered memory ops together
7. *(same end only)* **`Weak`**: respect weak edges (fusion and clustering hints)
8. **`RegMax`**: don't raise the region's overall max pressure
9. *(same end only)* **`ResourceReduce` / `ResourceDemand`**: avoid oversubscribed units, balance the rest
10. *(same end only)* **`tryLatency`**: prefer the node on the critical path (height for bottom-up, depth for top-down)
11. **`NodeOrder`**: original order

**Register pressure outranks latency** (rules 2–3 come before 10). That's 2.7 in code form. The post-RA strategy (`PostGenericScheduler`) has no pressure rules, because registers are fixed.

## 4.4 Watching it work (local debug build)

```llvm
define i64 @f(ptr %p, i64 %a, i64 %b) {
  %q = getelementptr i64, ptr %p, i64 1
  %x = load i64, ptr %p
  %y = load i64, ptr %q
  %s = add i64 %x, %y
  %m = mul i64 %s, %a
  %e = add i64 %b, 1
  %g = add i64 %e, 7
  %r = xor i64 %m, %g
  ret i64 %r
}
```
```bash
~/repos/llvm-project/build/bin/llc -O2 -mtriple=aarch64-linux-gnu -mcpu=ampere1 -debug-only=machine-scheduler sched.ll -o sched.s
```

**The DAG it built** (excerpt; the two `add`s were already folded into `add x, b, #8`):
```
SU(3):   %3:gpr64 = LDRXui %0, 0        Latency: 4  Depth: 1  Height: 9
    SU(5): Data Latency=4 Reg=%3
    SU(4): Ord  Latency=0 Cluster          ← the two loads clustered (for ldp)
SU(5):   %5:gpr64 = ADDXrr %3, %4       Latency: 1  Depth: 5  Height: 5
SU(6):   %6:gpr64 = MADDXrrr %5, %1, $xzr   Latency: 3  Depth: 6  Height: 4
SU(7):   %7:gpr64common = ADDXri %2, 8, 0    Latency: 1  Depth: 1  Height: 2
SU(8):   $x0 = EORXrr %6, %7            Latency: 1  Depth: 9  Height: 1
Critical Path(GS-RR ): 10
```
Heights are exactly the hand calculation in 2.5: load (4) → add (1) → mul (3) → eor (1), plus the incoming copy.

**The pick log** (pre-RA) shows the `tryCandidate` reasons:
```
Pick Bot Cand SU(8) ONLY1       ← only one ready
Pick Top Cand SU(0) PHYS-REG    ← rule 1: argument copies first
Pick Bot Cand SU(7) ORDER       ← rule 11
Pick Bot Cand SU(4) WEAK        ← rule 7: cluster edge
  - Latency limited.
```

**The post-RA scheduler then interleaves the independent add:**
```
SU(0):   renamable $x8 = LDRXui renamable $x0, 0
SU(1):   renamable $x9 = LDRXui renamable $x0, 1
SU(2):   $x8 = ADDXrs renamable $x8, renamable $x9, 0
SU(4):   renamable $x9 = ADDXri renamable $x2, 8, 0     ← moved up
SU(3):   renamable $x8 = MADDXrrr renamable $x8, renamable $x1, $xzr
SU(5):   $x0 = EORXrs renamable $x8, renamable $x9, 0
```
The independent `add` fills a slot on the critical path's way to the `mul`. Final assembly:
```asm
ldr  x8, [x0]
ldr  x9, [x0, #8]
add  x8, x8, x9
add  x9, x2, #8
mul  x8, x8, x1
eor  x0, x8, x9
```

## 4.5 Useful flags

| Flag | Effect |
| --- | --- |
| `-debug-only=machine-scheduler` | DAG, heights and depths, picks with reasons, final schedule (debug/assert build) |
| `-misched-print-dags` | print the DAG of each region |
| `-view-misched-dags` | open the DAG in Graphviz |
| `-misched-prera-direction=topdown\|bottomup\|bidirectional` | force a direction |
| `-misched-postra-direction=...` | same, post-RA |
| `-enable-misched=false` / `-enable-post-misched=false` | turn a scheduler off to compare |
| `-misched=<name>` | choose the strategy: `default`, `converge` (GenericScheduler), `ilpmax`, `ilpmin`, `shuffle` |
| `-misched-cluster`, `-misched-fusion`, `-misched-regpressure` | toggle clustering, macro-fusion, pressure tracking |
| `-misched-dump-schedule-trace` | per-cycle resource booking table |
| `-mcpu=ampere1` | selects the machine model (and tuning flags) |

---

# Part 5: `llvm-mca`

`llvm-mca` simulates a code snippet against a CPU's **scheduling model**: no hardware needed. It's the fastest way to sanity-check a kernel and to see what the compiler "believes" about a core.

```bash
llvm-mca -mtriple=aarch64 -mcpu=ampere1 -iterations=1000 kernel.s
```
```bash
llvm-mca -mtriple=aarch64 -mcpu=ampere1 -timeline -instruction-info -resource-pressure kernel.s
```

Reading the output:
- **Block RThroughput:** the best possible cycles per iteration from **resources** alone (ignores dependences).
- **Total Cycles ÷ iterations:** the simulated reality, including dependences. If it's larger than RThroughput, the loop is **latency bound** (a chain). If they're equal, it's **throughput bound**.
- **Timeline** (`D` dispatched, `e` executing, `E` done, `R` retired, `=` waiting for operands, `-` waiting to retire). One accumulator on Ampere1:
  ```
  [0,0]     DeeeeeER  . .   fmla	v0.4s, v30.4s, v31.4s
  [1,0]     D=====eeeeeER   fmla	v0.4s, v30.4s, v31.4s    ← waits 5 for v0
  ```
  The `=====` is the latency chain made visible.
- **Resource pressure:** which unit is the bottleneck (`Ampere1UnitX`/`Y` for FP work).

Its accuracy is only as good as the model, and some Ampere1 entries are approximations (`CompleteModel = 0`). Measure on real hardware for final numbers (`perf`, `llvm-exegesis`).

## 5.1 Case study: `-mcpu=apple-m2` uses a 2013 model

For an M2 / M2 Pro / Max / Ultra, the CPU name is **`-mcpu=apple-m2`** (Apple clang's `-mcpu=native` resolves to it). In `AArch64Processors.td`:

```tablegen
def : ProcessorModel<"apple-a15", CycloneModel, ProcessorFeatures.AppleA15, [TuneAppleA15]>;
def : ProcessorAlias<"apple-m2", "apple-a15">;
def : ProcessorModel<"apple-m4", CycloneModel, ProcessorFeatures.AppleM4, ...>;
```

Every Apple core through `apple-m4` reuses **`CycloneModel`** (`AArch64SchedCyclone.td`), written for the **2013 Apple A7**. The instruction features and tuning flags are updated per chip, but the scheduling model isn't. Cyclone puts vector FMA on `CyUnitVM : ProcResource<2>` with latency 4.

Same accumulator loop, model vs hardware:

| | FMA latency | FMA pipes | Accumulators to saturate | Peak FMA/cycle |
| --- | ---: | ---: | ---: | ---: |
| `llvm-mca -mcpu=apple-m2` (Cyclone model) | 4 | 2 | 8 | 2 |
| **M2 Pro, measured** (section 2.3) | ~4 | **4** | **16** | **~4** |

`llvm-mca` prints ~4 cycles/iteration up to 8 accumulators, then 6 for 12, 8 for 16, and 10 for 20 accumulators. In other words it predicts the plateau at 8, while the real chip keeps scaling to 16. The latency is right; the pipe count is from a core 10 years older.

**Lessons:**
- A scheduling model is **data**, and it can be stale. The compiler (unroll and interleave decisions, machine scheduling) and `llvm-mca` will both under-use this M2.
- Vendors keep models accurate by measuring: microbenchmarks like the accumulator sweep and `llvm-exegesis`, then fixing `ProcResource` counts, `WriteRes` latencies, `InstRW` overrides. That's real work a CPU vendor's compiler team (like Ampere's) owns for its own cores.
- In practice: use `-mcpu=ampere1` with `llvm-mca` to reason about Ampere, and use the M2 only for real timings.

---

# Part 6: Interview answers

- **What is TableGen?** A declarative record language. `.td` files describe instructions, registers, calling conventions, scheduling models and MLIR ops; backends generate the C++ tables (`.inc`) for ISel, encoding, asm printing and parsing, and scheduling. One instruction definition feeds all of them.
- **How does an instruction get its timing?** It names a generic `SchedWrite` (`Sched<[WriteVq]>`). Each CPU model maps that class to latency, micro-ops and units with `WriteRes`, or overrides it per instruction with `InstRW`. Forwarding uses `ReadAdvance`; operand-dependent costs use `SchedWriteVariant`.
- **Latency vs throughput?** Latency = cycles until the result is usable. Throughput = how many can start per cycle (number of pipelined units). A dependency chain runs at latency; independent work runs at throughput.
- **Why ≥ latency × pipes accumulators?** That's how many operations must be in flight to fill every pipe every cycle (Little's law). Ampere1 FMLA: 5 × 2 = 10. I measured the plateau at 16 on an M2 (4 × 4), and `llvm-mca` shows 10 for Ampere1.
- **How does list scheduling work?** Dependency DAG with latency-weighted edges; priority = critical-path height; each cycle, issue the highest-priority ready instructions whose units are free. Greedy, near-optimal in practice, within 2× in theory.
- **Why two schedulers in LLVM?** Pre-RA has freedom (no false dependences on virtual registers) but must control register pressure, so pressure comes before latency in its heuristics. Post-RA sees the real registers and only fine-tunes latency.
- **Does scheduling matter on an out-of-order core?** Less for small reorderings, but it can't remove true dependence chains, the dispatch width is finite, the schedule determines register pressure, and macro-fusion needs adjacent pairs. The compiler must create independent chains (unroll, interleave, accumulators) so out-of-order hardware has something to overlap.
- **How would you add a scheduling model for a new core or accelerator?** Write a `SchedMachineModel` (issue width, buffer, penalties), `ProcResource`s for each pipe, `WriteRes` for the generic classes, `InstRW` overrides where measurements differ, `ReadAdvance` for forwarding paths. Validate with `llvm-exegesis` and microbenchmarks like the accumulator sweep, check with `llvm-mca`, and set `CompleteModel = 1` once everything is covered.
