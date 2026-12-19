# Instruction Selection

**Instruction selection** turns the compiler's target-independent IR into **real machine instructions** for a specific CPU. It's a **pattern-matching and covering problem**: the IR is a graph of small operations, each machine instruction covers some *pattern* of those operations, and the goal is to cover the whole graph with the cheapest set of instructions.

Related: [[AArch64 LLVM Backend]] (§3: the SelectionDAG and GlobalISel pipeline), [[TableGen and Instruction Scheduling]], [[Backend]], [[Complexity Growth Rates]] (NP-completeness), [[Compiler & Graph Fundamentals]]

---

## 1. The example

```c
int f(int *a, long i, int b, int c) { return a[i] * b + c; }
```
The IR, as a DAG of operations:
```
        add
       /   \
     mul    c
    /   \
  load   b
    |
  add (address)
  /    \
 a     shl
      /   \
     i     2
```
A simple **one IR node = one instruction** selection:
```asm
lsl  x8, x1, #2        // i * 4
add  x8, x0, x8        // a + i*4
ldr  w8, [x8]          // load
mul  w8, w8, w2        // * b
add  w0, w8, w3        // + c
```
A good selection on **AArch64** covers bigger patterns with single instructions:
```asm
ldr  w8, [x0, x1, lsl #2]   // covers  load(add(a, shl(i, 2)))   — scaled register addressing mode
madd w0, w8, w2, w3         // covers  add(mul(x, b), c)          — multiply-add
```
That's **2 instructions instead of 5**. Recognizing multi-node patterns is the core of instruction selection.

## 2. Where it sits in the backend

```
LLVM IR → [instruction selection] → MachineInstr (virtual registers)
        → instruction scheduling → register allocation → prolog/epilog → emit asm
```
Instruction selection runs **before register allocation**, so it works with unlimited virtual registers and picks instructions without worrying about register pressure.

---

## 3. The theory

| Problem shape | Algorithm | Optimal? | Cost |
|---|---|---|---|
| **Trees** | **Maximal munch**: top-down, at each node pick the biggest pattern that matches | locally greedy, usually good | linear |
| **Trees** | **Dynamic programming** (Aho–Ganapathi–Tjiang, BURG/BURS, iburg): bottom-up, the cheapest cover for each subtree, for each "nonterminal" (result in a register, usable as an address, …) | **optimal for trees** | linear in tree size × number of patterns |
| **DAGs** (shared values) | **Optimal DAG covering is NP-complete** | — | heuristics in practice |

**Why DAGs are hard:** if a value is used twice, for example `t = a * b` feeding two adds, folding `t` into each user's pattern means computing it twice. Not folding it means keeping it in a register. Choosing optimally across all sharing is a combinatorial problem.

**The standard heuristic** (LLVM and most compilers): treat a node with **more than one use** as a tree boundary. Its value goes in a register, and only single-use nodes are folded into bigger patterns. That's LLVM's `hasOneUse()` check in pattern predicates and combines. §5 shows it on real compiler output, along with the exception.

---

## 4. How LLVM does it

Three selectors share the same goal:

| Selector | Works on | Used for |
|---|---|---|
| **SelectionDAG** (SDAG) | one basic block at a time, as a DAG | the default for optimized builds on most targets |
| **GlobalISel** | the whole function, generic MachineInstrs (`G_ADD`, `G_LOAD`) | the default at `-O0` on AArch64, and increasingly used at higher levels; faster, and can see across blocks |
| **FastISel** | instruction by instruction, no DAG | `-O0` on other targets: fast compiles, poor code |

**SelectionDAG pipeline per block:**
1. **Build** the DAG from IR (`SelectionDAGBuilder`).
2. **Combine**: target-independent and target-specific peephole rewrites (`DAGCombiner`).
3. **Legalize types**: an `i128` add becomes two `i64` adds with a carry; a `<3 x float>` widens to `<4 x float>`.
4. **Legalize operations**: ops the target lacks are expanded (no integer divide instruction → a library call), promoted, or custom-lowered.
5. **Combine** again.
6. **Select**: match patterns and replace generic nodes with target nodes (`AArch64::MADDWrrr`).
7. **Schedule** the DAG into a linear order of MachineInstrs.

**The patterns are written in TableGen** in the target's `.td` files and compiled into a **matcher table** (a bytecode state machine) by `-gen-dag-isel`:
```tablegen
def : Pat<(add (mul GPR32:$a, GPR32:$b), GPR32:$c),
          (MADDWrrr GPR32:$a, GPR32:$b, GPR32:$c)>;
```
Bigger and more profitable patterns are tried first, following complexity scores (`AddedComplexity`). Anything too complex for a pattern goes in C++ (`AArch64ISelDAGToDAG.cpp`, `AArch64ISelLowering.cpp`), for example addressing-mode matching (`SelectAddrModeWRO`) and calling-convention lowering.

**GlobalISel** runs in steps: `IRTranslator` → `Legalizer` → `RegBankSelect` (choose GPR or FPR/vector registers) → `InstructionSelect`, mostly reusing the same TableGen patterns.

---

## 5. Splitting the DAG at multi-use values: real output

Compiled with `clang -O2 --target=aarch64-linux-gnu`. Inspected straight after instruction selection with `llc -print-after=finalize-isel`, and as final assembly.

### 5.1 `mul` + `add`: an expensive shared value is split

```c
int one_use(int a, int b, int c)         { int t = a * b; return t + c; }
int two_uses(int a, int b, int c, int d) { int t = a * b; return (t + c) ^ (t + d); }
```
```
one_use:                    two_uses:
    add                          xor
   /   \                       /     \
 mul    c                    add     add
 / \                        /  \    /  \
a   b                      |    c  |    d
                            \      /
                              mul        ← 2 uses
                              / \
                             a   b
```
```asm
one_use:                       two_uses:
  madd w0, w1, w0, w2            mul  w8, w1, w0        // t computed once
  ret                            add  w9, w8, w2        // t + c
                                 add  w8, w8, w3        // t + d
                                 eor  w0, w8, w9
                                 ret
```
- **`one_use`:** the `mul` has one user, so it's folded into that user's instruction. `madd` covers the whole `add(mul(a, b), c)` tree.
- **`two_uses`:** folding the `mul` into both adds would give two `madd`s. That's also 2 instructions, but it **does the multiply twice**. Multiplies are slower than adds (3+ cycles against 1), so LLVM computes `t` once into a register and the two adds read it.
- The multi-use `mul` became a **boundary**: its result goes in a register, and the patterns above it see only a register, not a `mul`.

> **AArch64 detail:** this particular fold doesn't happen in instruction selection itself. Straight after instruction selection, both functions still have a separate multiply (`MADDWrrr …, $wzr`, which is just `mul`) and a separate `ADDWrr`. The `madd` is formed later by the **MachineCombiner** pass, which applies the same one-use check on the multiply's result. Many targets put this check in the selection patterns themselves; AArch64 moved it into this later pass. The rule is the same either way: fold only if the value has one use.

### 5.2 Address arithmetic: a cheap shared value is duplicated

```c
int addr_one(int *p, long i)         { return p[i]; }
int addr_two(int *p, long i, int *q) { int *e = p + i; *q = (int)(long)e; return *e; }
```
```asm
addr_one:                            addr_two:
  ldr w0, [x0, x1, lsl #2]             add x8, x0, x1, lsl #2      // e, kept for the store
  ret                                  str w8, [x2]
                                       ldr w0, [x0, x1, lsl #2]    // e recomputed inside the load
                                       ret
```
- **`addr_one`:** `load(add(p, shl(i, 2)))` is folded into one load with a scaled-register addressing mode (`LDRWroX` straight out of instruction selection).
- **`addr_two`:** the address `e` has **two uses**: it's stored as a value, and it's loaded from. LLVM **still folds it into the `ldr`**, and *also* computes it separately for the store. The `add` is effectively duplicated.

That's the **exception to the rule**. The one-use check is a **cost heuristic**, not a law. Folding a multi-use value is fine when recomputing it costs nothing. The addressing-mode hardware does the shift and add for free as part of the load, so duplicating costs one extra `add` at most and saves the load from waiting on a register. AArch64's address matcher (`isWorthFoldingAddr`) has exactly this exception for cheap shifts. A `mul` isn't free, so it gets split.

### 5.3 The general principle

| Value with several uses | What the selector does | Why |
|---|---|---|
| Expensive (`mul`, `div`, `load`) | **Split**: compute once into a register | duplicating would repeat real work |
| Free or nearly free (address arithmetic, small shifts, immediates) | **Duplicate**: fold into every user | the user's instruction does it at no extra cost |
| Has side effects (`load`, `store`, calls) | **Never duplicated** | doing it twice changes behavior, or at least memory traffic |

**This is also the fusion question in ML compilers.** A tensor with two consumers (`t = gelu(x)` feeding two matmuls) is the multi-use node:
- **Split:** materialize `t` in memory and read it twice.
- **Duplicate:** recompute `gelu(x)` inside both consumer kernels.

Inductor makes the same call. Cheap pointwise ops get recomputed and fused into each consumer (`realize` heuristics), while expensive reductions and matmuls are materialized once.

### 5.4 Reproduce it
```bash
clang -O2 --target=aarch64-linux-gnu -S -o - multiuse.c                    # final assembly
clang -O2 --target=aarch64-linux-gnu -S -emit-llvm -o multiuse.ll multiuse.c
llc -O2 -mtriple=aarch64-linux-gnu -print-after=finalize-isel multiuse.ll -o /dev/null   # right after ISel
```

---

## 6. Things instruction selection has to handle

- **Addressing modes:** base + offset, base + scaled index, pre/post-increment (`ldr x, [x0], #8`). They're often the biggest single win. CodeGenPrepare sinks address computations next to their loads and stores first, because SelectionDAG only sees one block.
- **Fused operations:** `madd`/`msub`, `fmadd` (only when contraction is allowed: `-ffp-contract`), shifted operands (`add x0, x1, x2, lsl #3`), compare and branch (`cbz`, `tbz`).
- **Immediates:** which constants fit in the instruction encoding. AArch64's logical immediates are bit patterns, and other constants take a `movz`/`movk` sequence or a constant-pool load.
- **Conditional code:** `select` → `csel`, compares and flags (see [[AArch64 Condition Codes]]).
- **Vector code:** `<4 x float>` ops → Neon, `shufflevector` → `zip`/`uzp`/`tbl`/`dup`, reductions → `addv`/`faddp`.
- **Intrinsics:** `llvm.aarch64.neon.*`, `llvm.fma`, `llvm.smax`, matrix intrinsics.
- **Instruction cost:** the selector picks by pattern complexity and target hooks (`isProfitableToFold…`). The scheduling model comes later and isn't the selector's cost function.

---

## 7. In ML compilers

The same idea, "cover the graph with the best available operations", appears at every level:

| Level | Pattern | Selected as |
|---|---|---|
| **Graph** (Inductor, XLA) | `matmul → +bias → gelu` | an extern GEMM (cuBLAS, oneDNN, ACL) with a fused epilogue, or a Triton template |
| **Graph** | the `q·kᵀ → scale → mask → softmax → ·v` subgraph | one **SDPA / FlashAttention** kernel (Inductor's pattern matcher, `fuse_attention.py`) |
| **MLIR** | `linalg.matmul` | `vector.contract` → `arm_sme` outer products, `amx`, or an accelerator's matrix-unit intrinsic |
| **Machine** | `add(mul)` | `madd` / `fmla` |

For an accelerator like Ampere's, the high-level "instruction selection" is deciding which **subgraphs** map onto the hardware's big operations: a matrix unit, a fused attention engine, DMA with on-the-fly transposes. It's the same tree/DAG-covering problem, with the same multi-use (sharing) difficulty. If a tensor feeds two consumers, folding it into one kernel means recomputing it or materializing it in memory, which is the fusion-versus-recompute trade-off from §5.3.

---

## 8. Interview answers

- **"Explain instruction selection."** It maps IR operations onto target instructions by covering the IR graph with instruction patterns at minimum cost. Trees can be covered optimally with dynamic programming (BURS), but DAG covering is NP-complete, so LLVM splits the DAG at multi-use values and matches TableGen-generated patterns greedily, biggest first. It works per block in SelectionDAG or per function in GlobalISel, after legalizing types and operations for the target. Folding address arithmetic into addressing modes and `mul+add` into `madd` is where most of the gain comes from.
- **"Why is DAG covering hard, and what does LLVM do about it?"** Shared values: folding a shared value into each user duplicates work, and keeping it in a register forgoes the fold. LLVM cuts the DAG at multi-use nodes, so `a*b + c` becomes one `madd`, but if `a*b` has two users you get one `mul` and two `add`s. The exception is values that are free to recompute, like address arithmetic, which LLVM folds into every load's addressing mode even when it's shared.
- **"SelectionDAG vs GlobalISel?"** SelectionDAG builds a DAG per basic block: mature, the default for optimized builds, but blind across blocks. GlobalISel works on the whole function with generic machine instructions: faster, sees across blocks, the default at `-O0` on AArch64, and falls back to SelectionDAG for anything it can't handle.
