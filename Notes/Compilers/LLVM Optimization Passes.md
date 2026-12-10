# LLVM Optimization Passes: the ones that matter

The transform passes that do most of the work in `-O2`/`-O3`. For each one: what it does, a before/after IR example, which analyses it relies on (see [[LLVM Analysis Passes]]), and why it matters. The concepts behind them (CSE, LICM, DCE, …) are in [[Optimization Examples]]. This note is about how LLVM actually implements them.

Related: [[LLVM]], [[LLVM Analysis Passes]], [[Optimization Examples]], [[Compiler & Graph Fundamentals]], [[Ampere AI Compiler]], [[Dominance Trees and Frontiers]], [[Data Dependence Graph (DDG)]], [[AArch64 LLVM Backend]]

---

## 0. The big idea: passes enable each other

No single pass does much on its own. Their power comes from **phase ordering**: each pass creates opportunities for the next.

```mermaid
graph LR
  I[Inline] --> S[SROA: locals → SSA registers]
  S --> IC[InstCombine / SCCP: fold constants]
  IC --> CFG[SimplifyCFG: delete dead branches]
  CFG --> G[GVN / EarlyCSE: remove redundancy]
  G --> L[LICM: hoist invariants]
  L --> V[LoopVectorize / SLP]
  V --> C[InstCombine + cleanup]
```

**Example:** inlining `get(i)` exposes the callee's `alloca`. SROA turns it into SSA values. InstCombine folds a now-constant argument. SimplifyCFG deletes the branch that tested it. LICM hoists what's left. And the loop is finally simple enough to vectorize. Most passes therefore run **several times** in the pipeline, with cleanup passes (InstCombine, SimplifyCFG) between the "big" ones.

---

## 1. Default pipeline shape (`-O2`)

See the real list with `opt -passes='default<O2>' -print-pipeline-passes` and watch it run with `-debug-pass-manager`.

| Phase | Scope | Main passes |
| --- | --- | --- |
| **Module simplification** | Whole module | Annotation/attribute cleanup, IPSCCP, GlobalOpt, DeadArgElim, early InstCombine + SimplifyCFG |
| **Inliner pipeline (CGSCC)** | Call-graph SCCs, bottom-up | **Inliner**, FunctionAttrs inference, then the **function simplification pipeline** on each function |
| ↳ Function simplification | Each function | SROA, EarlyCSE, SimplifyCFG, InstCombine, JumpThreading, CorrelatedValuePropagation, Reassociate, **loop pipeline** (LoopRotate, LICM, SimpleLoopUnswitch, IndVarSimplify, LoopIdiomRecognize, LoopDeletion, full unroll), SROA again, MemCpyOpt, SCCP, **GVN**, DSE, LICM again, ADCE, InstCombine, SimplifyCFG |
| **Module optimization** | Each function, after all inlining | **LoopVectorize**, LoopLoadElimination, InstCombine, **SLPVectorizer**, **LoopUnroll** (partial/runtime), InstCombine, LICM, cleanup, GlobalDCE |
| **Codegen (llc)** | Machine level | CodeGenPrepare, **LoopStrengthReduce**, instruction selection, scheduling, **register allocation**, … |

Why the vectorizers run **late**: they need loops already simplified and inlined, and they make code harder to analyse, so they run once the scalar optimizations are done. `-O3` vs `-O2` differs mostly in thresholds (inlining, unrolling) and a few extra passes; the structure is the same.

---

## 2. SROA and mem2reg: memory → SSA registers

**What:** Clang at `-O0` (and front ends generally) give every local variable an `alloca` (a stack slot) with loads and stores. **mem2reg** promotes scalar allocas whose address never escapes into SSA values, inserting φ-nodes at the iterated dominance frontier. **SROA** (Scalar Replacement of Aggregates) first *splits* structs and arrays into individual scalars, then promotes them. SROA is what the pipeline actually uses.

```c
struct S { int x; float y; };
int f(int a, float b) {
    struct S s;
    s.x = a;
    s.y = b;
    return s.x + 1;
}
```

```llvm
; before (roughly what Clang emits)
define i32 @f(i32 %a, float %b) {            ; %a, %b: function parameters
  %s  = alloca { i32, float }                ; struct S s;  (stack memory)
  %f0 = getelementptr { i32, float }, ptr %s, i32 0, i32 0   ; &s.x
  %f1 = getelementptr { i32, float }, ptr %s, i32 0, i32 1   ; &s.y
  store i32 %a, ptr %f0                      ; s.x = a;
  store float %b, ptr %f1                    ; s.y = b;
  %v  = load i32, ptr %f0                    ; read s.x
  %r  = add i32 %v, 1                        ; s.x + 1
  ret i32 %r
}
```

```llvm
; after: opt -passes=sroa
define i32 @f(i32 %a, float %b) {
  %r = add i32 %a, 1
  ret i32 %r
}
```

What SROA did:
1. **Split the struct.** `%s` is only accessed at fixed offsets (`x` at bytes 0–3, `y` at bytes 4–7) and its address never escapes, so it becomes two separate variables, `s.x` and `s.y`.
2. **Promote `s.x` to SSA** (the mem2reg step). The only store to it writes `%a` and nothing changes it before the load, so the load `%v` *is* `%a`. Every use of `%v` becomes `%a`.
3. **Delete `s.y`.** It's stored but never loaded.
4. **Delete the leftovers.** The `alloca`, the `getelementptr`s, the stores and the load have no uses left, so no stack memory and no memory traffic remain.

**When it can't:** if the address of any part escapes (e.g. `&s.y` is passed to a function the compiler can't see), the whole struct stays in memory, because the callee could reach `s.x` through pointer arithmetic.

- **Uses:** DominatorTree (φ placement via IDF), AssumptionCache.
- **Legality:** the alloca must not escape (no address passed to an unknown call or stored to memory), and accesses must be at known offsets.
- **Why it matters:** it's the gateway pass. Every SSA-based optimization is blind to values kept in memory. It also runs again after inlining, because inlining brings in new allocas.

---

## 3. InstCombine (and InstSimplify): the peephole workhorse

**What:** thousands of algebraic and bitwise rewrite patterns applied from a **worklist** until nothing changes. **InstSimplify** only folds an instruction to an *existing* value or a constant. **InstCombine** can also create new instructions. InstCombine is the largest pass in LLVM by code size and runs many times in the pipeline.

| Before | After | Why |
| --- | --- | --- |
| `mul i32 %x, 8` | `shl i32 %x, 3` | Strength reduction (power of two) |
| `udiv i32 %x, 16` | `lshr i32 %x, 4` | Same, unsigned only |
| `sub (add %x, 1), 1` | `%x` | Algebra |
| `and %x, 0` | `0` | Identity |
| `icmp ult (zext i8 %a), (zext i8 %b)` | `icmp ult i8 %a, %b` | Narrowing |
| `add %x, %x` | `shl %x, 1` | Canonical form |
| `xor (xor %x, -1), -1` | `%x` | Double negation |

- **Canonicalization:** beyond making code faster, InstCombine puts code in a **canonical form** (constants on the right, `add` over `sub` where possible, a preferred spelling of each comparison). Later passes then only need to match one form. That's why `x + 1` and `1 + x` look identical to GVN.
- **Uses:** ValueTracking (`computeKnownBits`, `isKnownNonZero`), AssumptionCache, TargetLibraryInfo (to simplify library calls, e.g. `pow(x, 2.0)` → `x*x`, `strlen("abc")` → 3).
- **Floating point:** most FP algebra (reassociation, `x*0 → 0`, `x+0 → x`) is illegal unless fast-math flags (`nnan`, `ninf`, `nsz`, `reassoc`, …) are set on the instruction.
- **Correctness:** patterns are checked with **Alive2** (an SMT-based translation validator). The usual source of InstCombine bugs is poison/undef and flags (`nsw`/`nuw`/`exact`).

---

## 4. SimplifyCFG: clean up control flow

**What:** a collection of CFG rewrites:
- remove unreachable blocks; merge a block into its single predecessor; remove empty forwarding blocks
- fold branches on constant conditions
- **if-conversion:** turn a small diamond into a `select` (speculating cheap instructions, judged by TTI cost)
- **hoist or sink** identical instructions from both sides of a branch
- turn a `switch` into a **lookup table** or a range check

```llvm
; before                                ; after
br i1 %c, label %T, label %F            %r = select i1 %c, i32 %a, i32 %b
T: br label %J
F: br label %J
J: %r = phi i32 [%a, %T], [%b, %F]
```

- **Uses:** TTI (is speculation cheap? are lookup tables allowed?), DominatorTree (kept up to date through DomTreeUpdater).
- **Why it matters:** branchless code vectorizes and pipelines better. A clean CFG makes every other pass simpler and faster. It runs after almost every pass that changes control flow.

---

## 5. Inliner: the biggest enabler

**What:** replace a call with the callee's body. It runs **bottom-up over call-graph SCCs**: callees are simplified first, so the inliner sees their *optimized* size.

- **Cost model:** it estimates the callee's cost after simplifying with the call site's arguments (constant arguments fold away branches), then compares against a threshold. The default is around 225 at `-O2`, higher at `-O3`, lower at `-Os`/`-Oz`.
  - Bonuses: last call to a `static` (local-linkage) function (the function then disappears), vector-heavy code, hot call sites (from profiles).
  - Penalties: cold call sites, large callees.
- **Attributes:** `always_inline`, `noinline`, `optsize`, `minsize`.
- **Uses:** CallGraph / LazyCallGraph, TTI (instruction costs), BFI/PGO (hotness), AA (to update `noalias` scopes on inlined pointer arguments).
- **Why it matters:**
  - Removes call overhead and register save/restore.
  - Mainly, it lets everything after it see **across the call boundary**: constants flow in, allocas become SROA candidates, loops get trip counts.
  - Too much inlining bloats code and instruction-cache footprint, so the threshold is a real trade-off.
- **Related IPO passes:**
  - **FunctionAttrs** infers `memory(none)`, `readonly`, `nocapture`, `nounwind` and `norecurse` bottom-up. AA uses these at call sites.
  - **ArgumentPromotion** turns a by-pointer argument into a by-value one.
  - **IPSCCP**, including **function specialization**: clone a function for constant arguments.
  - **GlobalOpt** (constant globals, internalization), **GlobalDCE**, **DeadArgElim**.
  - All are far stronger with **LTO / ThinLTO**, where they see the whole program.

---

## 6. SCCP / IPSCCP: sparse conditional constant propagation

**What:** propagates constants over SSA def-use chains and, at the same time, tracks which CFG edges can execute. Each value sits in a lattice: ⊤ (unknown yet) → constant → ⊥ (overdefined). It's optimistic: everything starts as ⊤ and all edges start as not executable.

```llvm
%x = add i32 2, 3          ; 5
%c = icmp eq i32 %x, 5     ; true
br i1 %c, label %A, label %B   ; only %A is executable
B: %y = ...                ; never reached → %y stays ⊤ and doesn't pollute φs
```

- **Why "conditional" matters:** a value merged at a φ only from **executable** edges can stay constant. Running constant propagation and DCE separately and alternating them misses this: each blocks the other. SCCP finds the joint fixed point in one pass, in O(edges × lattice height).
- **IPSCCP** extends it across functions with internal linkage (arguments and return values), and drives **function specialization**.
- It's the dataflow-lattice theory from [[Compiler & Graph Fundamentals]] (monotone transfer functions, a finite-height lattice → terminates) running in production.

---

## 7. EarlyCSE and GVN: redundancy elimination

**EarlyCSE (cheap, runs early and often):**
- Walks the **dominator tree** with a **scoped hash table**. The key is `(opcode, operands, type, flags)`. If a dominating instruction has the same key, it replaces this one. Leaving a dominator-tree subtree pops that scope.
- Also eliminates redundant **loads** when no write could have happened between them (tracked with a "memory generation" counter, or with MemorySSA).

**GVN (Global Value Numbering, more expensive and more thorough):**
- Assigns value numbers across the whole function (including through φs), so congruent values are found even when they're spelled differently.
- **Load elimination:** store→load forwarding, and removing redundant loads. Uses MemoryDependence / MemorySSA + AA.
- **PRE (Partial Redundancy Elimination):** if a value is computed on *some* paths into a block and recomputed there, insert it on the missing paths so the recomputation becomes fully redundant. The best-known case is **load PRE**:
  ```llvm
  ; before: %v loaded in %then and again in %join
  then: %a = load i32, ptr %p   ...
  join: %b = load i32, ptr %p        ; redundant on the %then path only
  ; after: insert the load in %else, put a φ in %join, delete %b
  ```
- **Uses:** DominatorTree, AA, MemorySSA or MemDep, TargetLibraryInfo, AssumptionCache.
- **NewGVN** is a newer, more complete algorithm (optimistic congruence classes). It's still not the default.

**Why it matters:** removes repeated address computations, repeated loads of the same tensor element, and repeated `x*scale` expressions. This is the "redundancy elimination" in the job description, at the instruction level.

---

## 8. DCE family: ADCE, BDCE, DSE

- **DCE / InstSimplify:** delete instructions with no uses and no side effects.
- **ADCE (Aggressive DCE):** *assumes everything is dead*, then marks as live the roots (stores, calls with side effects, returns) and everything they depend on: operands, plus control dependences via the **post-dominator tree**. Whatever is never marked gets deleted, including entire dead loops that compute only unused values and branches nothing depends on.
- **BDCE (Bit-tracking DCE):** uses **DemandedBits** to remove computation of bits nobody reads (e.g. the high bits of a value that's later truncated).
- **DSE (Dead Store Elimination):** remove a store that's **overwritten before any read**, or that writes to an object that dies (a local that goes out of scope or is freed) without being read. Uses MemorySSA + AA + PostDominatorTree.
  ```llvm
  store i32 1, ptr %p      ; dead: overwritten with no read in between
  store i32 2, ptr %p
  ```
  It also shortens partially overwritten stores and `memset`s.

---

## 9. LICM: loop-invariant code motion

**What:**
- **Hoist** computations whose operands don't change inside the loop to the **preheader**.
- **Sink** values used only after the loop to the exit blocks.
- **Scalar promotion:** keep a memory location in a register for the whole loop (load before, store after).

```c
for (i = 0; i < n; i++)
    out[i] = in[i] * (alpha * beta);   // alpha*beta is invariant → hoisted
```
```c
for (i = 0; i < n; i++) *sum += a[i];  // promoted: s = *sum; loop: s += a[i]; *sum = s;
```

- **Legality:**
  - Hoisting an instruction that could trap (division, a load) requires either that it's **safe to speculate** (e.g. a load from known-dereferenceable memory) or that it's **guaranteed to execute** on every iteration.
  - Hoisting a load needs **no aliasing store in the loop**, so AA and MemorySSA decide it.
  - Scalar promotion also needs the location not to be accessed through other pointers in the loop, plus thread-safety conditions (no new stores introduced on paths that didn't have one).
- **Uses:** LoopInfo, DominatorTree, AA, MemorySSA, SCEV, TTI, BFI (don't hoist from cold paths into hot ones).
- **Why it matters:** the inner loops of generated kernels often recompute the same addresses, scales and broadcasts. Without `noalias` on tensor pointers, LICM can't hoist loads past stores to `out`. That's the clearest example of an analysis limiting an optimization.

---

## 10. The loop pipeline: canonicalize, then simplify

These run on each loop, innermost first, with LoopSimplify and LCSSA form maintained throughout.

| Pass | What it does |
| --- | --- |
| **LoopRotate** | `while` → guard + `do-while`, so the latch becomes the exit test. Required shape for LICM and the vectorizer |
| **SimpleLoopUnswitch** | Hoist a loop-invariant branch *out* of the loop by duplicating the loop for each side (`if (flag)` inside → two loops, no branch) |
| **IndVarSimplify** | Canonicalize induction variables. **Widen** i32 IVs to i64 to remove `sext` on every array index (important on 64-bit targets). Replace exit values with closed forms from SCEV. Rewrite the exit test (linear function test replace, LFTR) |
| **LoopIdiomRecognize** | Turn loops into library calls or intrinsics: zero-fill → `memset`, copy → `memcpy`, bit-counting loops → `ctpop` / `ctlz` / `cttz` |
| **LoopDeletion** | Delete loops with no side effects whose results are unused (and that provably terminate) |
| **LoopFullUnroll** | Completely unroll loops with small constant trip counts |
| **LoopStrengthReduce** (in codegen) | Rewrite address arithmetic to use cheaper induction variables and the target's **addressing modes** (via TTI). Choose the set of IVs that minimizes register pressure. `base + i*16` → a pointer bumped by 16 each iteration |

All of these depend on **SCEV**, which supplies trip counts, strides, exit values and no-wrap facts.

**LoopIdiom example**, linking to [[CS Fundamentals - Algorithms]] §7:
```c
while (x) { x &= x - 1; count++; }   // recognized → count = popcount(x) → CNT on Arm
```

---

## 11. LoopUnroll

**What:** replicate the loop body to cut loop overhead and expose instruction-level parallelism and scheduling freedom.
- **Full unroll:** constant small trip count → no loop left. Runs early, in the loop pipeline.
- **Partial / runtime unroll:** body × U, plus a **remainder** loop for the leftover `n % U` iterations. Runs late.
- **Unroll-and-jam:** unroll an outer loop and fuse the copies of the inner loop. This is register blocking for nests like GEMM.

- **Uses:** SCEV (trip count, max trip count), LoopInfo, TTI (`getUnrollingPreferences`: per-target thresholds), BFI / profiles, the `#pragma unroll` / `llvm.loop.unroll.*` metadata.
- **Trade-off:** more ILP and fewer branches versus code size, instruction-cache pressure and register pressure. Runtime unrolling only pays off for hot loops.

---

## 12. LoopVectorize: SIMD across iterations

**What:** turns a scalar loop into one that processes **VF** iterations at a time with vector instructions, optionally **interleaved** UF times (several independent vector accumulators, for ILP). Remaining iterations run in a scalar (or smaller vector) **epilogue**.

```c
for (i = 0; i < n; i++) y[i] = a * x[i] + y[i];   // SAXPY
// NEON, fp32: VF = 4 → one FMLA per 4 elements; interleave 2 → two independent vectors per iteration
```

**Pipeline inside the pass:**
1. **Legality** (`LoopVectorizationLegality`):
   - Single-entry, countable loop with a known trip count expression from SCEV.
   - Recognized **inductions** and **reductions**. A reduction (`sum += x[i]`) can only be vectorized if reassociation is allowed: always for integers, only with the `reassoc` flag or fast-math for FP.
   - Memory dependences from **LAA** (max safe VF) plus **runtime overlap checks** when needed, which makes the vectorizer **version** the loop.
   - Control flow inside the body becomes **if-conversion with masking / predication** (masked loads and stores, or `select`).
2. **Cost model:** for each candidate VF (and scalable VF for SVE, e.g. `vscale × 4`), ask TTI for the cost of every widened instruction, including gathers, scatters and shuffles for non-unit strides. Pick the cheapest VF and interleave count, or decide not to vectorize.
3. **Plan and execute:** the **VPlan** representation models the vectorized loop before generating IR.

**Inspect it:** `clang -O2 -Rpass=loop-vectorize -Rpass-missed=loop-vectorize -Rpass-analysis=loop-vectorize`. The output says, for example, "vectorized loop (vectorization width: 4, interleaved count: 2)", or *why not*: "loop not vectorized: cannot identify array bounds", "value that could not be identified as reduction is used outside the loop", "unsafe dependent memory operations in loop".

**Common blockers:** possible aliasing (fix with `restrict` / `noalias`), FP reductions without fast-math, calls without vector variants, unknown trip counts with early exits, non-unit strides or gathers that the cost model rejects.

---

## 13. SLPVectorizer: SIMD within straight-line code

**What:** **Superword-Level Parallelism**. It finds *isomorphic* scalar operations in the same basic block and packs them into vector instructions. It's the complement to LoopVectorize: it handles unrolled code, struct fields, and the remainder left after loop vectorization.

```c
a[0] = b[0] + c[0];
a[1] = b[1] + c[1];       →   vload b[0..3]; vload c[0..3]; vadd; vstore a[0..3]
a[2] = b[2] + c[2];
a[3] = b[3] + c[3];
```

- **Algorithm:**
  1. Start from **seeds**: groups of consecutive stores (also reductions and vector-building sequences).
  2. Build a **tree** bottom-up through the operands, as long as each level is isomorphic (same opcode, consecutive or loadable operands).
  3. Ask TTI for the cost of the vector tree versus the scalar code, including **shuffles and extract/insert** to and from scalar code at the edges.
  4. Vectorize if the vector tree is cheaper.
- **Uses:** TTI, AA (can these loads and stores be reordered into one vector access?), SCEV (consecutive addresses), DemandedBits (narrower types).
- **Why it matters for generated code:** kernel generators often emit fully unrolled inner tiles (e.g. a 4×4 register block). SLP is what turns them back into vector instructions when the generator didn't emit vectors itself.

---

## 14. Smaller but frequently cited

| Pass | What it does | Relies on |
| --- | --- | --- |
| **JumpThreading** | If a predecessor already determines a later branch's outcome, route that predecessor straight to the target, duplicating the in-between blocks | LazyValueInfo, DomTree |
| **CorrelatedValuePropagation** | Use value ranges implied by dominating conditions (e.g. inside `if (x >= 0)`): `sdiv` → `udiv`, remove redundant compares, add `nsw`/`nuw` | LazyValueInfo |
| **Reassociate** | Reorder chains of commutative/associative ops by "rank" so constants group together and common subexpressions line up for GVN (integers; FP only with `reassoc`) | — |
| **MemCpyOpt** | Merge adjacent stores into `memset`/`memcpy`; remove memcpy-of-memcpy; "call slot" optimization (have a callee write directly into the final destination) | MemorySSA, AA |
| **LoopLoadElimination** | Forward a value stored in iteration i to a load in iteration i+k (store→load forwarding across iterations) | LAA |
| **LoopDistribute / LoopFuse / LoopInterchange** | Split, merge or swap loops to enable vectorization or locality. Mostly off by default or conservative | LAA, DA |

---

## 15. Seeing the passes work

```bash
opt -passes='default<O2>' -print-pipeline-passes -disable-output x.ll   # the pipeline
opt -passes='sroa,instcombine,gvn' -S x.ll                               # run specific passes
opt -passes='default<O2>' -print-after-all -disable-output x.ll 2>&1 | less
opt -passes='default<O2>' -print-changed -disable-output x.ll           # only passes that changed something
clang -O2 -Rpass='.*' -Rpass-missed='loop-vectorize|licm|inline' x.c     # optimization remarks
clang -O2 -fsave-optimization-record x.c                                 # YAML remarks → opt-viewer.py
```
Compiler Explorer (godbolt.org) has an **Opt Pipeline** view that shows the IR before and after every pass.

---

## 16. ML compiler connection

| Layer | Who optimizes |
| --- | --- |
| **Graph level:** op fusion, layout (NCHW/NHWC/blocked), tiling, memory planning, KV-cache layout | **The graph compiler** (Inductor, XLA, MLIR linalg/affine, a vendor's accelerator compiler). LLVM can't do these: it only sees loops and pointers, and has lost the tensor semantics |
| **Kernel level:** scalar clean-up, address arithmetic, vectorization of the inner loop, unrolling, register allocation | **LLVM**: InstCombine, GVN, LICM, LoopVectorize, SLP, LSR, the backend |

**Takeaways:**
- **Hand LLVM easy code:**
  - `noalias` on buffers (so AA → LICM / LoopVectorize work)
  - unit strides and known trip counts (so SCEV → the vectorizer works)
  - fast-math flags where numerically acceptable (for FP reductions)
  - the right `-mcpu` / target features (so the TTI cost model matches the hardware)
- **Don't rely on LLVM to rediscover structure.** Inductor's CPU backend emits explicit `Vectorized<float>` code instead of trusting the autovectorizer, and MLIR lowers through `vector` dialect ops with explicit vector widths.
- **Triton, XLA CPU/GPU and MLIR all end in an LLVM pipeline**, so a miscompile or missed optimization in a pass above can show up as a kernel performance problem.

---

## 30-second answer: "What are the most important LLVM optimizations?"
> "The inliner and SROA are the enablers: inlining exposes context, and SROA turns stack variables into SSA values so everything else can see them. InstCombine and SimplifyCFG are the peephole and CFG cleanup passes that run between the big ones and keep the IR canonical. SCCP, EarlyCSE and GVN remove constant and redundant computation; GVN does load forwarding and PRE. DSE and ADCE delete dead stores and code. In loops, LICM hoists invariants, IndVarSimplify and LSR clean up induction variables and addressing, LoopUnroll exposes ILP, and LoopVectorize and SLP produce SIMD code using LAA for legality and TTI for cost. They're useful in combination because each creates opportunities for the next, which is why cleanup passes run repeatedly."
