# AArch64 LLVM Backend

How LLVM turns optimized IR into AArch64 machine code: instruction selection, machine-level optimizations, instruction scheduling, register allocation and the late passes, with what's specific to AArch64 and to Ampere's cores.

Related: [[Backend]], [[x64 SPARC AArch64]], [[LLVM]], [[LLVM Analysis Passes]], [[LLVM Optimization Passes]], [[Dominance Trees and Frontiers]], [[Data Dependence Graph (DDG)]], [[Compiler & Graph Fundamentals]], [[Ampere AI Compiler]]

> All the assembly, pass names and `llvm-mca` numbers below were produced with Homebrew LLVM 23 (`clang --target=aarch64-linux-gnu -O2 -mcpu=ampere1`, `llc -debug-pass=Structure`, `llvm-mca`). Rerun them after an LLVM upgrade, since details change between releases.

---

## 0. The pipeline at a glance

```mermaid
graph TD
  IR[Optimized LLVM IR] --> PREP["IR-level codegen prep<br/>LSR, CodeGenPrepare, InterleavedAccess,<br/>AtomicExpand, SVE intrinsic opts"]
  PREP --> ISEL["Instruction selection<br/>SelectionDAG (default when optimizing)<br/>or GlobalISel"]
  ISEL --> MSSA["Machine IR in SSA form<br/>(virtual registers)"]
  MSSA --> PRE["Pre-RA machine optimizations<br/>if-conversion, ccmp, MachineLICM, MachineCSE,<br/>sinking, peepholes, MachineCombiner"]
  PRE --> OUTSSA["Out of SSA<br/>PHI elimination, two-address, coalescing"]
  OUTSSA --> SCHED1["Machine scheduler (pre-RA)"]
  SCHED1 --> RA["Greedy register allocator<br/>+ virtual register rewriter"]
  RA --> POST["Post-RA<br/>copy propagation, prologue/epilogue,<br/>load/store pair optimizer, pseudo expansion"]
  POST --> SCHED2["Post-RA machine scheduler"]
  SCHED2 --> LATE["Layout and late passes<br/>block placement, outliner, branch relaxation,<br/>PAuth/BTI, assembly printer"]
```

**Where things live in the source**
- `llvm/lib/Target/AArch64/`:
  - `AArch64ISelLowering.cpp`: SelectionDAG lowering and DAG combines
  - `AArch64InstrInfo.td`: instructions and selection patterns
  - `AArch64RegisterInfo.td`: registers
  - `AArch64Processors.td`: CPUs and their features
  - `AArch64Sched*.td`: scheduling models
  - `AArch64LoadStoreOptimizer.cpp`
  - `AArch64TargetTransformInfo.cpp`: cost model for the IR optimizer
- `llvm/lib/CodeGen/`: target-independent machinery (`MachineScheduler`, `RegAllocGreedy`, `LiveIntervals`, `MachineBlockPlacement`, …).

---

## 1. AArch64 facts that shape code generation

| Feature | What the backend does with it |
| --- | --- |
| **31 general-purpose registers**, x0–x30 (w0–w30 are the low 32 bits), plus `xzr`/`sp` sharing encoding 31 | Low register pressure compared to x86-64's 16. x29 is the frame pointer, x30 the link register, x18 is reserved on Darwin and Windows |
| **32 SIMD/FP registers** v0–v31 (128-bit; also seen as b/h/s/d/q) | Room for many vector accumulators, e.g. a GEMM micro-kernel |
| **Calling convention (AAPCS64)** | Arguments in x0–x7 / v0–v7. x19–x28 are callee-saved, and so are the **low 64 bits** of v8–v15. The register allocator prices a first use of a callee-saved register as a save/restore |
| **Fixed 4-byte instructions, load/store architecture** | ALU instructions never touch memory; constants need `mov`/`movk` sequences or a literal load |
| **Rich addressing modes** | `[x0, x1, lsl #2]` (scaled register), `[x0, #8]` (immediate), `[x0], #8` (post-index), `[x0, #8]!` (pre-index) |
| **Flags only when asked** (`adds`, `subs`, `cmp`, `tst`) | Selects and branches can use flags set much earlier |
| **Conditional select family** (`csel`, `csinc`, `csinv`, `csneg`, `cset`) | Branchless code; target of if-conversion |
| **Conditional compare** (`ccmp`) | `a && b` comparisons with no branch |
| **Fused multiply-add** (`madd`, `msub`, `fmla`) | One instruction for `a*b + c` |
| **Bitfield instructions** (`ubfx`, `sbfx`, `bfi`, `bfxil`) | Shift + mask in one instruction |
| **Compare-and-branch** (`cbz`, `cbnz`, `tbz`, `tbnz`) | Zero tests and single-bit tests without setting flags |
| **Load/store pair** (`ldp`, `stp`) | Two registers in one instruction, formed after register allocation |
| **Weak memory model** (`ldar`/`stlr`, `dmb`; LSE atomics `ldadd`, `cas`) | `AtomicExpand` picks LSE instructions or load-exclusive/store-exclusive loops |
| **NEON** (128-bit) | Fixed-width vectors, `addv`/`addp` horizontal reductions |
| **SVE/SVE2** (128–2048-bit, vector-length agnostic) | Predicated loops (`whilelo`), `z` registers, scalable vectors in IR (`<vscale x 4 x float>`) |
| **ML extensions:** `dotprod` (`sdot`/`udot`), `i8mm` (`smmla`), `bf16` (`bfmmla`, `bfdot`), `fp16` | int8 and bf16 matrix kernels |

### Ampere's cores in LLVM
- **Ampere Altra / Altra Max** are built on Arm's **Neoverse N1** core: `-mcpu=neoverse-n1`.
- **AmpereOne** is Ampere's own core: `-mcpu=ampere1`, `ampere1a`, `ampere1b`, `ampere1c` for successive generations.
- **What `ampere1b` enables** (from `clang -mcpu=ampere1b -###`):
  - **Base:** `+v8.7a`, `+lse` (atomics), `+mte`, `+pauth`
  - **ML:** `+neon`, `+fullfp16`, `+bf16`, `+i8mm`, `+dotprod`
  - **Others:** crypto and CSSC extensions
  - **No `+sve`.** AmpereOne vectorizes with 128-bit NEON, not SVE.
- **Tuning flags:** AmpereOne sets **`ldp-aligned-only` / `stp-aligned-only`**: only form a load or store pair when it's aligned to 2 × the element size. You can see it in the output:
  ```
  long pair(struct P *p) { return p->x + p->y; }
  -mcpu=ampere1:      ldr x8, [x0]; ldr x9, [x0, #8]; add x0, x9, x8
  -mcpu=neoverse-n1:  ldp x8, x9, [x0];               add x0, x9, x8
  ```
  Turning the flag off (`-Xclang -target-feature -Xclang -ldp-aligned-only`) brings the `ldp` back on `ampere1`.
- **Other tuning knobs** in `llc -mattr=help` that a CPU can select:
  - `fuse-*`: macro-fusion pairs like `fuse-csel`, `fuse-adrp-add`, `fuse-literals`, `fuse-aes`
  - `alu-lsl-fast`
  - `predictable-select-expensive`
  - `disable-ldp`

  Which ones each CPU turns on is in `AArch64Processors.td`.

---

## 2. Before instruction selection: IR-level codegen prep

These run on LLVM IR but exist for the backend (from `llc -debug-pass=Structure`):

| Pass                                           | AArch64 relevance                                                                                                                               |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Loop Strength Reduction**                    | Rewrites induction-variable address math to fit addressing modes, e.g. post-increment `ldr x11, [x9], #8`                                       |
| **CodeGenPrepare**                             | Sinks address computations next to their loads and stores so ISel can fold them into `[base, idx, lsl #n]` (ISel only sees one block at a time) |
| **Interleaved Access**                         | Turns strided shuffles into `ld2`/`ld3`/`ld4` / `st2`–`st4` (e.g. reading RGB or complex numbers)                                               |
| **Complex Deinterleaving**                     | Complex-number arithmetic to `fcmla`/`fcadd`                                                                                                    |
| **AtomicExpand**                               | Atomics to LSE instructions, or to `ldxr`/`stxr` loops                                                                                          |
| **Expand reductions, Scalarize masked memory** | Lowers intrinsics the target can't do natively                                                                                                  |
| **SVE intrinsics opts / SVE shuffle opts**     | Cleans up predicate and shuffle patterns                                                                                                        |
| **Loop Data Prefetch**                         | Software prefetch, used only for CPUs whose tuning asks for it                                                                                  |
| **AArch64 Promote Constant**                   | Puts vector constants in globals so they can be loaded once                                                                                     |
| **Constant Hoisting**                          | Shares expensive immediates, which need `mov`/`movk` sequences                                                                                  |

---

## 3. Instruction selection

LLVM IR is target-independent; ISel maps it to AArch64 `MachineInstr`s that still use **virtual registers in SSA form**.

For the theory (tree covering, why DAG covering is NP-complete, splitting at multi-use values) and tested AArch64 examples, see [[Instruction Selection]].

### SelectionDAG (the default for optimized builds)
1. **Build** a DAG **per basic block**: nodes are operations, edges are data and chain (ordering) dependences.
2. **Combine:** generic and AArch64 DAG combines (`AArch64ISelLowering.cpp`, `performXXXCombine`).
3. **Legalize types** (e.g. split `i128`, widen `<3 x float>`) and **legalize operations** (expand what AArch64 doesn't have).
4. **Select:** **TableGen patterns** from `AArch64InstrInfo.td` match DAG subtrees, largest first. This is tree-pattern matching, the BURS family from [[Compiler & Graph Fundamentals]].
5. **Schedule** the DAG into a linear list of instructions.

**Limitation:** one basic block at a time. Cross-block cleanup is left to CodeGenPrepare before ISel and to the machine passes after it.

### GlobalISel
- **Steps:** `IRTranslator` → `Legalizer` → `RegBankSelect` → `InstructionSelect`, plus combiner passes.
  - `RegBankSelect` picks GPR vs FPR for each value. That matters on AArch64 because moving between the two banks costs an `fmov`.
- **Works on whole functions** with generic machine IR (`G_ADD`, `G_LOAD`), instead of one DAG per block.
- **Default at `-O0` on AArch64.** For optimized builds it's mature but SelectionDAG is still the default, and GlobalISel falls back to SelectionDAG for anything it can't handle. The `llc -O2` pass list shows both selectors plus `ResetMachineFunction`, the reset step for that fallback.

### What the patterns produce (real `-O2 -mcpu=ampere1` output)
| C                    | AArch64                                           | Pattern used                                        |
| -------------------- | ------------------------------------------------- | --------------------------------------------------- |
| `return a[i];`       | `ldr w0, [x0, x1, lsl #2]`                        | Address math folded into the addressing mode        |
| `a*b + c` (integer)  | `madd x0, x1, x0, x2`                             | Multiply-add fusion                                 |
| `a > b ? a : b`      | `cmp w0, w1; csel w0, w0, w1, gt`                 | Select, no branch                                   |
| `a == 0`             | `cmp w0, #0; cset w0, eq`                         | Flag to 0/1                                         |
| `(x >> 5) & 0x3f`    | `ubfx w0, w0, #5, #6`                             | Bitfield extract                                    |
| `x & 8 ? 1 : 7`      | `tst w0, #0x8; mov w8, #7; csinc w0, w8, wzr, eq` | `csinc`: `wzr + 1 = 1` when the bit is set          |
| `max(0, x)` (scalar) | `bic w11, w11, w11, asr #31`                      | Clear x when its sign bit is set: no compare at all |

---

## 4. Machine-level optimizations before register allocation

These run on machine IR (`MachineInstr`, virtual registers, still SSA). The LLVM 23 order at `-O2` is:

| Pass                                                        | What it does                                                                                                                                                       |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Early Tail Duplication**                                  | Copies small blocks into predecessors to expose straight-line code                                                                                                 |
| **Optimize machine PHIs, Remove dead machine instructions** | Cleanup after ISel                                                                                                                                                 |
| **AArch64 Condition Optimizer**                             | Reuses flags: turns `cmp x, #5` + `cmp x, #4` into one compare with adjusted conditions                                                                            |
| **AArch64 Conditional Compares**                            | Turns chains like `if (a == 0 && b > 3)` into `cmp` + `ccmp` + one branch                                                                                          |
| **Machine InstCombiner** (MachineCombiner)                  | Reassociates and forms `madd`/`fmla` **when the scheduling model says it shortens the critical path**, using `MachineTraceMetrics`                                 |
| **AArch64 Conditional Branch Tuning**                       | Chooses between `cbz`/`tbz` and `cmp`+`b.cond` forms                                                                                                               |
| **Early If-Conversion**                                     | Replaces short branches with `csel` when the trace cost model says it's cheaper. `predictable-select-expensive` makes it prefer branches on CPUs that predict well |
| **AArch64 Store Pair Suppression**                          | Avoids `stp` forms that are slow on some cores                                                                                                                     |
| **AArch64 SIMD instructions optimization**                  | Replaces SIMD instructions that are slow on the target CPU with faster sequences, based on the scheduling model                                                    |
| **Early MachineLICM**                                       | Hoists loop-invariant machine instructions (address materialization, constants)                                                                                    |
| **MachineCSE**                                              | Common subexpressions at machine level, using the machine dominator tree                                                                                           |
| **Machine code sinking**                                    | Moves instructions into the successor that actually uses them, off the hot path                                                                                    |
| **Peephole + AArch64 MI Peephole**                          | Local rewrites: fold a `cmp` into a preceding `subs`, remove redundant zero-extends (a 32-bit write already zeroes the top half)                                   |
| **AArch64 Dead register definitions**                       | Unused results are written to `xzr`/`wzr`, freeing a register                                                                                                      |
| **Detect Dead Lanes, Init Undef**                           | Subregister liveness cleanups                                                                                                                                      |

---

## 5. Instruction scheduling

### Two schedulers
1. **Pre-RA `MachineScheduler`** (after coalescing, before allocation). This is where most of the scheduling happens.
   - It's **list scheduling** over a dependence DAG of each scheduling region: a block, or part of one between calls and other boundaries. This is the DDG idea from [[Data Dependence Graph (DDG)]], at machine level.
   - `GenericScheduler` schedules bottom-up and top-down at the same time. It picks the next instruction by these heuristics, in order:
     1. avoid **register pressure** above the limit
     2. avoid stalls (latency)
     3. balance the CPU's functional units
     4. cluster loads and stores to neighboring addresses (helps `ldp`/`stp` forming)
     5. keep original order
   - Before allocation it has to balance **latency against register pressure**. Starting loads early lengthens live ranges and can cause spills.
2. **Post-RA scheduler** (`PostMachineScheduler`), after register allocation and prologue/epilogue insertion. Registers are now fixed, so the scheduler sees anti and output dependences on physical registers, and it only fine-tunes latency.

### The scheduling model (TableGen)
Each CPU has a `SchedMachineModel`, in files like `AArch64SchedNeoverseN1.td` and the AmpereOne models (`AArch64SchedAmpere1*.td`). It describes:
- **Issue / dispatch width** (micro-ops per cycle)
- **Functional units** (`ProcResource`s: integer ALUs, FP/SIMD pipes, load/store units) and their counts
- **Per-instruction write classes:** latency, how many micro-ops, which units for how many cycles
- **Read advance** (forwarding: an `fmla` accumulator input can be read later)
- **Micro-op buffer size** (out-of-order window), mispredict penalty, load latency

The **same model** is used by the MachineScheduler, MachineCombiner, early if-conversion, the vectorizer's cost model (indirectly through TTI) and `llvm-mca`.

**Macro-fusion:** the CPU can fuse some adjacent pairs into one micro-op (`cmp` + `b.cond`, `adrp` + `add`, AES pairs, `cmp` + `csel`). The `fuse-*` flags tell the scheduler to **keep those pairs adjacent** (`AArch64MacroFusion.cpp`).

### Seeing the model with `llvm-mca`
A two-accumulator FMA loop:
```
ldp  q4, q5, [x8], #32
ldp  q6, q7, [x9], #32
fmla v0.4s, v4.4s, v6.4s
fmla v1.4s, v5.4s, v7.4s
subs x10, x10, #8
b.ne loop
```

| `-mcpu`     | Dispatch width | Block reciprocal throughput | Cycles for 200 iterations | Cycles per iteration |
| ----------- | -------------- | --------------------------- | ------------------------- | -------------------- |
| ampere1     | 4              | 2.0                         | 1008                      | ≈5                   |
| neoverse-n1 | 3              | 3.3                         | 811                       | ≈4                   |
| neoverse-v2 | 6              | 2.7                         | 611                       | ≈3                   |

- On `ampere1` the model gives `fmla` a **5-cycle latency** and 2 pipes (reciprocal throughput 0.5). The resources alone could run an iteration every 2 cycles ("Block RThroughput 2.0"), but it takes **5**. Each accumulator must wait for its previous `fmla`.
- **The loop is latency bound, not throughput bound.** To keep 2 FMA pipes busy at 5-cycle latency, you need 5 × 2 = **10 independent accumulators**.
- This is why the vectorizer **interleaves**. For the int8 dot product, `ampere1` gets **4** `sdot` accumulators, unrolled 64 bytes per iteration, while `neoverse-n1` gets 2 accumulators with `ldp` loads. Different CPU models give different loops from the same source.
- It's the same reduction-latency issue as in GEMM micro-kernels: choosing the accumulator tile size is a scheduling decision.

---

## 6. Register allocation

### Getting out of SSA first
1. **PHI elimination:** φs become copies in predecessor blocks.
2. **Two-address pass:** for instructions that must read and write the same register (some SVE and accumulator forms, like a `fmla` destination that is also the accumulator), insert copies so the constraint holds.
3. **Register Coalescer:** removes copies by merging live intervals that don't interfere. This is the "copy coalescing" row in [[Backend]].
4. **AArch64 Post Coalescer.**

### The greedy allocator (`RegAllocGreedy`, the default when optimizing)
LLVM's allocator is **not** graph coloring. It works on **live intervals** (`LiveIntervals`: ranges of slot indices per virtual register) and a **`LiveRegMatrix`** that records which physical register is busy where.

1. **Priority queue:** larger and more important live ranges go first. Priority comes from the interval's size and spill weight.
2. **Try a free register** in the register class (`GPR64`, `GPR32`, `FPR128`, …). **Hints** come from copies, to avoid moves, and from the calling convention (arguments in x0–x7).
3. **Evict:** if all registers are taken, take one from an interval with a **lower spill weight**. That interval goes back in the queue.
4. **Split:** if eviction fails, **split** the live range:
   - **region split** around loops and blocks where pressure is high, using `SpillPlacement` and edge bundles
   - **local split** inside a block
   - **per-instruction split**

   The pieces are queued again and may now fit.
5. **Spill:** as a last resort, store to a stack slot and reload before uses. The spiller **rematerializes** instead of reloading when the value is cheap to recompute (a constant or an address).
6. **Last-chance recoloring:** try reassigning neighbors to make room.

**Spill weights** come from **block frequency**: a use inside a loop counts much more than one outside it. That's why `MachineBlockFrequencyInfo` and loop information appear around the allocator in the pass list.

**After allocation:**
- **Virtual Register Rewriter:** replaces virtual registers with physical ones.
- **Stack Slot Coloring:** shares stack slots between spills that don't overlap, like interval coloring for memory planning.
- **Machine Copy Propagation:** removes copies left after allocation.
- **AArch64 Redundant Copy Elimination:** after `cbz x0, L`, x0 is known to be zero on that path, so a `mov x0, #0` there is removed.

### AArch64 specifics
- **Sub-registers:** `w0` is the low half of `x0`. `b0`/`h0`/`s0`/`d0`/`q0` are views of `v0`. Writing `w0` zeroes the top 32 bits of `x0`, so zero-extends are often free.
- **Callee-saved cost:** the first use of x19–x28 or v8–v15 costs a save and restore in the prologue and epilogue. **Shrink-wrapping** moves those saves off paths that don't need them.
- **With 31 GPRs and 32 vector registers**, integer spills are rarer than on x86-64. Vector code like GEMM tiles can still run out of registers: a micro-kernel tile is sized to the 32 v-registers.
- **Diagnostics:** `clang -Rpass-missed=regalloc` reports spills, reloads and copies for each loop and function, e.g. `4 virtual registers copies 1.17 total copies cost generated in function`.
- **Other allocators:** `-regalloc=fast` (`-O0`: local, per block), `basic`, `pbqp`. There are also ML-guided eviction and priority advisors (MLGO); the defaults appear in the pass list as "Default Regalloc Eviction Advisor" and "Default Regalloc Priority Advisor".

---

## 7. After register allocation

| Pass | What it does |
| --- | --- |
| **Shrink wrapping + Prologue/Epilogue Insertion** | Places callee-saved saves and stack adjustments, then resolves frame indices into `[sp, #off]` or `[x29, #off]` |
| **Control Flow Optimizer** (branch folding), **Tail Duplication** | Merges identical tails and removes jumps to jumps |
| **Post-RA pseudo expansion + AArch64 pseudo expansion** | Expands `MOVi64imm` into `movz`/`movk` and other multi-instruction pseudos |
| **AArch64 Load/Store Optimizer** | **Pairs** neighboring loads and stores into `ldp`/`stp` (subject to `ldp-aligned-only` on AmpereOne). **Merges a base-register update** into pre/post-index forms (`ldr x11, [x9], #8`). **Forwards** a store to a following load, and widens narrow zero stores |
| **PostRA Machine Scheduler** | Final latency tuning |
| **Block placement** (MachineBlockPlacement), **AArch64 Code Layout Optimization** | Puts the likely successor on the fall-through path and aligns loop headers |
| **Machine Outliner** | Pulls repeated instruction sequences into shared functions (code size, `-Oz`) |
| **Branch relaxation** | Conditional branches reach only ±1 MiB (`b.cond`, `cbz`) or ±32 KiB (`tbz`); this pass inserts longer branches when targets are too far |
| **Compress Jump Tables** | Uses 1- or 2-byte table entries when they fit |
| **Security and hardening** | Pointer authentication (`paciasp`/`autiasp`), branch target identification (`bti`), speculation and SLS hardening |
| **Errata workarounds** | e.g. Cortex-A53 erratum 835769, Falkor prefetch fix (only active for those CPUs) |

---

## 8. Vectorization targets on AArch64

The loop and SLP vectorizers run in the IR pipeline. They query **`AArch64TargetTransformInfo`** for costs, register width (128 for NEON; scalable for SVE) and interleave counts, so `-mcpu` changes the loops you get.

| Source | `-O2 -mcpu=ampere1` (NEON) | Notes |
| --- | --- | --- |
| `s += p[i]` (int64) | 4 × `add v.2d` accumulators, then `addp d0, v0.2d` | Reduction with interleave 4, then a horizontal reduce |
| `if (a[i] > 0) s += a[i]` | `smax v.4s, v.4s, 0` + `add v.4s` ×4, then `addv s0` | The `if` became `max(0, x)` (SCEV/InstCombine) |
| `y[i] += a * x[i]` | `fmla v.4s, v.4s, v0.s[0]` | FMA with a broadcast lane |
| int8 dot product | `sdot v.4s, v.16b, v.16b` ×4 accumulators | Uses `+dotprod`: 16 int8 multiply-adds per instruction |
| same, `-mcpu=neoverse-v2` | `sdot z.s, z.b, z.b` | SVE2 scalable registers |

**Typical vectorized loop shape:** a minimum-iterations check → the vector body → a horizontal reduce → a **scalar remainder loop** (e.g. `ldr w11, [x9], #4`) for the leftover iterations.

SVE can instead use a **predicated** body (`whilelo`) with no scalar remainder. Whether it does depends on the cost model and flags like `-prefer-predicate-over-epilogue`.

---

## 9. How to look inside

```bash
# Assembly for a specific core
clang --target=aarch64-linux-gnu -O2 -mcpu=ampere1 -S -o - k.c

# The pass pipeline
llc -mtriple=aarch64 -mcpu=ampere1 -O2 x.ll -o /dev/null -debug-pass=Structure

# Machine IR at a stage (.mir), then run single passes on it
llc -mtriple=aarch64 -O2 x.ll -stop-after=finalize-isel -o x.mir
llc -mtriple=aarch64 -run-pass=machine-scheduler x.mir -o -
llc -mtriple=aarch64 -O2 x.ll -print-after=greedy -o /dev/null

# Why something did or didn't happen
clang ... -Rpass=loop-vectorize -Rpass-missed=loop-vectorize -Rpass-analysis=loop-vectorize
clang ... -Rpass-missed=regalloc

# Static throughput and latency with the CPU's scheduling model
llvm-mca -mtriple=aarch64 -mcpu=ampere1 -timeline -bottleneck-analysis loop.s

# Features and tuning flags
llc -mtriple=aarch64 -mcpu=help        # CPUs
llc -mtriple=aarch64 -mattr=help       # features + tuning knobs
clang --target=aarch64-linux-gnu -mcpu=ampere1b -### -c x.c   # features a CPU turns on
```
Debug-only options like `-debug-only=machine-scheduler`, `-view-isel-dags` and `-stats` need an LLVM build with assertions enabled. Homebrew's build doesn't have them.

---

## 10. Why this matters for an AI compiler on Ampere

- **The graph compiler produces the loops, but this backend decides how fast they run.** An MLIR path (`linalg` → `vector` → `arm_neon`/`arm_sve` → LLVM dialect) or an Inductor C++ kernel ends up as LLVM IR going through everything above.
- **Kernel shape is register allocation plus scheduling:**
  - An fp32 GEMM micro-kernel tile, e.g. 8×12 = 24 `fmla` accumulators, is sized to the **32 vector registers** and the **FMA latency × pipes** product (§5).
  - Too small a tile is latency bound. Too big a tile spills.
- **Quantized inference:**
  - **int8:** `sdot` (`+dotprod`) and `smmla` (`+i8mm`) are the instructions llama.cpp-style Q4/Q8 kernels target on Arm.
  - **bf16:** `bfmmla`/`bfdot` (`+bf16`).
  - **AmpereOne has all three but no SVE**, so NEON code paths matter.
- **Graph decisions feed the backend:**
  - **Fusion** keeps intermediates in registers instead of memory.
  - **Layout** (packing, blocking for the 128-bit vector width) makes accesses contiguous, so the vectorizer and the load/store optimizer can do their jobs.
  - **Picking the right `-mcpu`** gives the right scheduling model and tuning (e.g. `ldp-aligned-only`).

---

## 11. Interview quick answers

- **"Walk me through the LLVM backend."** Codegen prep on IR (LSR, CodeGenPrepare). Instruction selection (SelectionDAG pattern matching per block, or GlobalISel). Machine SSA optimizations (if-conversion, ccmp, LICM, CSE, MachineCombiner). Out of SSA and coalescing. Pre-RA scheduling. Greedy register allocation. Prologue/epilogue. Load/store pairing. Post-RA scheduling. Block placement. Emission.
- **"How does LLVM allocate registers?"** Not Chaitin coloring: a greedy allocator over live intervals with a priority queue, eviction by spill weight (weighted by block frequency), live-range splitting, then spilling with rematerialization.
- **"How does scheduling work?"** List scheduling on a dependence DAG per region, driven by a TableGen machine model: latencies, functional units, issue width. Pre-RA it balances latency against register pressure; post-RA it fine-tunes. The same model drives `llvm-mca`.
- **"What's AArch64-specific?"** Addressing-mode folding, `csel`/`ccmp` if-conversion, `madd`/`fmla` combining, `ldp`/`stp` pairing and pre/post-index merging, `cbz`/`tbz`, LSE atomics, `sdot`/`i8mm`/`bf16` for ML, SVE predication.
- **"What's Ampere-specific in LLVM?"** The `ampere1*` CPUs: their own scheduling models and tuning (e.g. only aligned `ldp`/`stp`), Armv8.6–8.7 features with bf16/i8mm/dotprod, no SVE. Altra is Neoverse N1.
