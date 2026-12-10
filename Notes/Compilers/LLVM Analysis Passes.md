# LLVM Analysis Passes: the ones that matter

An **analysis** computes facts about the IR and changes nothing. A **transform** uses those facts to rewrite the IR. Almost every optimization is a small rewrite guarded by an analysis query: "does this block dominate that one?", "can these two pointers alias?", "how many times does this loop run?". If you know the analyses below, you know what LLVM's optimizer can and can't prove.

Related: [[LLVM]], [[LLVM Optimization Passes]], [[Compiler & Graph Fundamentals]], [[Optimization Examples]], [[Ampere AI Compiler]], [[Dominance Trees and Frontiers]], [[Data Dependence Graph (DDG)]], [[AArch64 LLVM Backend]]

---

## 0. How analyses run (new pass manager)

- Analyses are computed **lazily and cached** by an `AnalysisManager` for each IR unit (module, CGSCC, function, loop).
  ```cpp
  PreservedAnalyses MyPass::run(Function &F, FunctionAnalysisManager &FAM) {
    auto &DT  = FAM.getResult<DominatorTreeAnalysis>(F);
    auto &LI  = FAM.getResult<LoopAnalysis>(F);
    auto &SE  = FAM.getResult<ScalarEvolutionAnalysis>(F);
    auto &AA  = FAM.getResult<AAManager>(F);
    ...
    if (!Changed) return PreservedAnalyses::all();
    PreservedAnalyses PA;
    PA.preserveSet<CFGAnalyses>();     // "I didn't change the CFG"
    return PA;                         // everything else is invalidated
  }
  ```
- **Invalidation** is the contract. A transform reports what it kept valid, and the manager discards everything else. If you keep the dominator tree valid by hand (with `DomTreeUpdater`), you avoid a full recompute. If you claim to preserve something you broke, you get miscompiles. That's why `-verify-dom-info` / `-verify-analysis-invalidation` exist.
- **Dependency chain:** most analyses build on others.
  ```mermaid
  graph BT
    DT[DominatorTree] --> LI[LoopInfo]
    DT --> MSSA[MemorySSA]
    LI --> SCEV[ScalarEvolution]
    DT --> SCEV
    AA[AliasAnalysis] --> MSSA
    SCEV --> LAA[LoopAccessAnalysis]
    AA --> LAA
    LI --> LAA
    LI --> BFI[BlockFrequencyInfo]
    BPI[BranchProbabilityInfo] --> BFI
    TTI[TargetTransformInfo]
  ```

---

## 1. DominatorTree / PostDominatorTree

**What it computes:** A **dominates** B if every path from the entry to B passes through A. Each block's **immediate dominator** (idom) is its closest strict dominator, and the idom links form a tree. **Post-dominance** is the same idea on the reversed CFG: every path from B to the exit passes through A.

**Algorithm:**
- LLVM uses **Semi-NCA**, a simplification of Lengauer–Tarjan that's fast in practice, implemented in `GenericDomTreeConstruction.h`.
- It supports **incremental updates**: `DT.applyUpdates({{Insert, A, B}, {Delete, C, D}})`, usually through `DomTreeUpdater`. A transform that edits a few edges doesn't have to rebuild the whole tree.

**Queries:**
- `DT.dominates(A, B)`: the tree caches DFS in/out numbers, so the check is O(1) via interval containment (`in[A] ≤ in[B] && out[B] ≤ out[A]`).
- `DT.dominates(Instruction*, Use&)`: SSA legality. A definition must dominate every use.
- `getNode(BB)->getIDom()`, children, and walking the tree.
- **Iterated dominance frontier:** `IDFCalculator` places φ-nodes.

**Who uses it:**
- **Everything that moves code or builds SSA:**
  - mem2reg / SROA (φ placement through the IDF)
  - GVN and EarlyCSE: a redundant value may be replaced only by a dominating one
  - LICM (hoist to the preheader)
  - LoopInfo (back edges are defined by dominance)
- **PostDominatorTree:**
  - control dependence (ADCE: aggressive dead-code elimination)
  - sinking
  - "is this block always executed after that one?" questions

**Example:**
```mermaid
graph TD
  entry --> header
  header --> body
  body --> latch
  latch -->|back edge| header
  header --> exit
```
idom(header) = entry, idom(body) = header, idom(latch) = body, idom(exit) = header. The edge latch → header is a back edge because header dominates latch.

**Print it:** `opt -passes='print<domtree>' -disable-output x.ll` (also `print<postdomtree>`, and `dot-dom` for a graph).

---

## 2. LoopInfo

**What it computes:** the **natural loops** and how they nest.
- **Back edge:** n → h where h dominates n. h is the **header**.
- **Natural loop:** h plus every block that can reach n without going through h. Back edges that share a header are merged into one loop.
- Loops are disjoint or nested, so they form a **loop forest** (`LI.getTopLevelLoops()`, `L->getSubLoops()`).

**Algorithm:** walk the dominator tree in postorder. For each header, follow its back edges in reverse to collect the body, which takes close to linear time. Irreducible cycles (no dominating header) are **not** loops here. `CycleInfo` handles those.

**`Loop` API vocabulary** (worth knowing cold):

| Term | Meaning |
| --- | --- |
| Header | The single entry block; dominates the loop |
| Latch | A block with a back edge to the header |
| Preheader | The single out-of-loop predecessor of the header; where LICM hoists code to |
| Exiting block | An in-loop block with an edge leaving the loop |
| Exit block | An out-of-loop block reached by an exiting edge |
| Depth | Nesting level (outermost = 1) |

**Canonical forms that other passes rely on** (these are transforms that establish a shape, not analyses):
- **LoopSimplify:** guarantees a preheader, a single latch, and dedicated exits (every exit block's predecessors are inside the loop).
- **LCSSA (loop-closed SSA):** every value defined in the loop and used outside goes through a φ in an exit block. Unrolling and similar rewrites then only need to fix those φs.
- **LoopRotate:** turns a `while` into guard + `do-while`, so the latch is also the exiting block. SCEV and the vectorizer like this form.

**Who uses it:** LICM, loop unroll, LoopVectorize, IndVarSimplify, LoopStrengthReduce, loop unswitch/interchange/fusion/distribute; also register allocation spill weights and block placement (loop depth means hotness).

**Print it:** `opt -passes='print<loops>' -disable-output x.ll`

---

## 3. ScalarEvolution (SCEV)

**What it computes:** a closed-form, symbolic description of how integer (and pointer) values change across loop iterations. It's the most important analysis for loop optimization.

**Key idea: add recurrences.** `{start,+,step}<loop>` means "start on iteration 0, add step on each iteration". These nest, so `{0,+,{1,+,1}}` describes i·(i+1)/2.

```llvm
loop:
  %i     = phi i64 [ 0, %entry ], [ %i.next, %loop ]
  %twoi  = shl nsw i64 %i, 1
  %idx   = add nsw i64 %twoi, 1              ; 2*i + 1
  %p     = getelementptr inbounds float, ptr %a, i64 %idx
  ...
  %i.next = add nuw nsw i64 %i, 1
  %c      = icmp slt i64 %i.next, %n
  br i1 %c, label %loop, label %exit
```

| Value | SCEV |
| --- | --- |
| `%i` | `{0,+,1}<nuw><nsw><%loop>` |
| `%idx` | `{1,+,2}<nuw><nsw><%loop>` |
| `%p` | `{(4 + %a),+,8}<%loop>` (bytes: 4 × idx) |
| Backedge-taken count | `(-1 + (1 smax %n))` |

**Main queries:**
- `SE.getSCEV(V)`: the expression for any value.
- `SE.getBackedgeTakenCount(L)` / `getSmallConstantTripCount(L)`: **trip counts**, exact or symbolic. Also a constant **maximum** trip count when the exact one isn't computable.
- `isKnownPredicate(ICmpInst::ICMP_SLT, A, B)`, `isKnownNonNegative`, ranges via `getSignedRange` / `getUnsignedRange`.
- Distance between two addresses (`getMinusSCEV(p1, p0)`): constant strides tell the vectorizer and LAA whether accesses are consecutive and how far apart.
- **No-wrap flags** (`nuw`/`nsw`): proving an induction variable doesn't overflow is often what makes a transform legal. C's signed-overflow undefined behaviour feeds `nsw`, which is one reason `int` loop counters optimize well.
- **`SCEVExpander`** turns an expression back into IR. IndVarSimplify and LSR use it to materialize new induction variables or exit values.

**Who uses it:**
- **Loop transforms:** IndVarSimplify (canonicalize IVs, replace exit values), LoopStrengthReduce (multiplies → adds, addressing modes), loop unroll (trip count), LoopVectorize (strides, trip count, runtime checks), LoopIdiomRecognize (turns loops into `memset`/`memcpy`).
- **Analyses built on it:** LAA, DependenceAnalysis.

**Cost:** it can be expensive (an expression DAG with caching and folding), and it must be invalidated correctly when loops change.

**Print it:** `opt -passes='print<scalar-evolution>' -disable-output x.ll`

---

## 4. Alias Analysis (AA)

**What it computes:** whether two memory locations can overlap, and whether an instruction reads or writes a location.

**Queries:**
- `AA.alias(LocA, LocB)` → `NoAlias` | `MayAlias` | `PartialAlias` | `MustAlias`. A `MemoryLocation` is (pointer, size, AA metadata).
- `AA.getModRefInfo(Inst, Loc)` → `NoModRef` | `Ref` | `Mod` | `ModRef`: can this call or store read or write that location?
- Function-level effects: `onlyReadsMemory`, `doesNotAccessMemory` (also derived as attributes such as `memory(none)` / `readonly`).

**It's a chain of analyses.** `AAManager` asks each one in turn and takes the most precise answer:

| AA | Reasons about | Example of a NoAlias it proves |
| --- | --- | --- |
| **BasicAA** | Allocation sites, GEP offsets, `noalias` arguments, escape analysis | Two different `alloca`s; `p[0]` vs `p[1]`; a local that never escapes vs any call |
| **TBAA** | Type metadata from the front end (C/C++ strict aliasing) | `int*` vs `float*` |
| **ScopedNoAliasAA** | `!alias.scope` / `!noalias` metadata (from `restrict`, inlining of `noalias` args) | Accesses through a `restrict` pointer vs others |
| **GlobalsAA** | Module-level: globals whose address never escapes | A static global vs an unknown pointer |

**Why it matters:**
- Almost every memory optimization is blocked by a `MayAlias`:
  - LICM can't hoist a load past a store that might write the same address.
  - GVN can't forward a stored value to a later load.
  - DSE can't delete a store.
  - The vectorizer needs runtime overlap checks.
- **ML connection:** kernels take several tensor pointers. Without `noalias` (`__restrict__` in C, `noalias` from MLIR bufferization or Triton), LLVM must assume `out` may overlap `in` and becomes conservative. Emitting `noalias` / alias scopes is one of the cheapest big wins for generated kernels.

**Evaluate it:** `opt -passes=aa-eval -aa-pipeline=basic-aa,tbaa -print-all-alias-modref-info -disable-output x.ll`

---

## 5. MemorySSA

**What it computes:** an SSA form for **memory**. All of memory is treated as one variable:
- **MemoryDef:** an instruction that may write (store, call, fence). It creates a new memory version.
- **MemoryUse:** an instruction that only reads (load). It uses a version.
- **MemoryPhi:** merges versions at CFG joins.
- **liveOnEntry:** the memory state on function entry.

```llvm
; 1 = MemoryDef(liveOnEntry)
store i32 1, ptr %a
; 2 = MemoryDef(1)
store i32 2, ptr %b
; MemoryUse(2)     ← the def chain says "2"
%x = load i32, ptr %a
```
The def chain is conservative: the latest write. The **walker** (`MSSA.getWalker()->getClobberingMemoryAccess(Load)`) asks AA, steps past defs that can't touch `%a` (store to `%b`, if they don't alias), and reports the **real clobber**, `1`. With that, GVN knows `%x == 1`. Walker results are cached and the search is bounded, so the cost stays predictable.

**Why it exists:** the older `MemoryDependenceAnalysis` scanned backwards through instructions for each query, which is quadratic and needs arbitrary limits. MemorySSA gives use-def chains for memory, so passes can reason about loads and stores the same way they reason about SSA registers: sparse, cached, and incrementally updatable (`MemorySSAUpdater`).

**Who uses it:** LICM (is anything in the loop clobbering this load?), EarlyCSE, DSE (is this store overwritten before any read?), NewGVN, MemCpyOpt, GVNHoist/GVNSink.

**Print it:** `opt -passes='print<memoryssa>' -disable-output x.ll`

---

## 6. LoopAccessAnalysis (LAA) and DependenceAnalysis (DA)

Both answer "can loop iterations be reordered or run in parallel?" They target different consumers.

**LoopAccessAnalysis: for innermost loops, used by the vectorizer**
- Collects every load and store in the loop and expresses their addresses with SCEV.
- For each pair that may alias, computes the **dependence distance** in iterations. A forward dependence, or a backward one with distance ≥ VF (vectorization factor), is safe. LAA reports the **max safe vector width**.
- When it can't prove separation statically (pointers from arguments), it produces **runtime checks**: "do `[a, a+n)` and `[b, b+n)` overlap?". The vectorizer then **versions** the loop, running the vector version if there's no overlap and the scalar one otherwise.
- **Users:** LoopVectorize, LoopDistribute, LoopLoadElimination, LoopVersioningLICM.
- **Print it:** `opt -passes='print<access-info>' -disable-output x.ll`

**DependenceAnalysis: for loop nests**
- Classic dependence testing: ZIV/SIV/MIV tests, GCD and Banerjee tests.
- Produces **direction / distance vectors** for each pair of accesses, e.g. `[=, <]`.
- **Users:** LoopInterchange, LoopFuse, LoopUnrollAndJam. A transform is legal if, after reordering, every dependence vector stays lexicographically positive.
- **Print it:** `opt -passes='print<da>' -disable-output x.ll`

**ML connection:** this is the same legality question as tiling and fusing tensor loops. MLIR's affine dialect does it exactly, with polyhedral dependence analysis on `affine.for` and `memref` accesses. LLVM has to recover the information from raw pointers.

---

## 7. TargetTransformInfo (TTI)

**What it is:** not a program analysis but the **target cost model**. It's how IR-level passes ask the backend about the hardware without depending on it.
- `getInstructionCost(I, CostKind)`: throughput, latency, or code size.
- `getRegisterBitWidth(Vector)`: NEON = 128 bits; SVE is scalable.
- `getMaxInterleaveFactor`, `getUnrollingPreferences`, `getMemoryOpCost`, `getShuffleCost`.
- Legality: `isLegalMaskedLoad`, `isLegalAddressingMode`, `supportsScalableVectors`.

**Who uses it:** LoopVectorize (choose VF and interleave count by cost), SLPVectorizer, loop unroll, LoopStrengthReduce (which addressing modes are free), the inliner (cost of the callee body), SimplifyCFG (whether to speculate or convert to `select`).

**Ampere connection:** `AArch64TTIImpl` plus the subtarget features chosen by `-mcpu` (e.g. `-mcpu=ampere1`). Wrong or missing cost-model data for a core is a common reason the vectorizer picks a bad VF. Tuning TTI for a specific microarchitecture is real compiler work.

---

## 8. BranchProbabilityInfo / BlockFrequencyInfo

**What they compute:**
- **BPI:** the probability of each CFG edge. It comes from `!prof` metadata (PGO, `__builtin_expect`) or, without a profile, from heuristics: loop back edges are likely taken, branches to `unreachable` or cold calls are unlikely, a pointer compared against null is usually non-null.
- **BFI:** a relative **execution frequency** for each block, obtained by propagating the probabilities through the CFG with loop scaling (using LoopInfo).

**Who uses them:**
- The inliner (hot call sites)
- Block placement (lay out hot paths as fall-throughs)
- Register allocation (spill in cold blocks)
- Hot/cold splitting
- LICM / sinking decisions
- Loop unroll

**Print them:** `opt -passes='print<branch-prob>'` and `print<block-freq>`.

---

## 9. CallGraph / LazyCallGraph

**What it computes:** who calls whom, organized into **SCCs** (groups of mutually recursive functions) in bottom-up order.

**Why it matters:**
- The new pass manager's **CGSCC pipeline** runs the inliner and function passes **bottom-up over call-graph SCCs**. A callee is optimized, and its attributes inferred, *before* its callers decide whether to inline it.
- **FunctionAttrs** infers `memory(none)`, `readonly`, `nocapture`, `nounwind` and `norecurse` bottom-up. Those attributes then feed AA at the call sites (section 4).
- `LazyCallGraph` builds edges on demand and updates SCCs incrementally as inlining and devirtualization change the graph.

---

## 10. Value-fact analyses (brief)

These answer "what do we know about this integer?" and drive local simplification:
- **ValueTracking** (`computeKnownBits`, `isKnownNonZero`, `isKnownToBeAPowerOfTwo`, `ComputeNumSignBits`): utility functions, not a cached pass. They're used constantly by InstCombine. For example, a power-of-two check (see [[CS Fundamentals - Algorithms]] §7) enables `udiv x, 8` → `lshr x, 3`.
- **LazyValueInfo (LVI):** lazily computed value **ranges** per block, including ranges implied by branch conditions. Used by CorrelatedValuePropagation and JumpThreading.
- **DemandedBits:** which bits of a value are actually used, so computation can be narrowed. Used by BDCE (bit-tracking dead-code elimination) and the vectorizer, to use narrower element types.
- **AssumptionCache / TargetLibraryInfo:** `llvm.assume` facts, and knowledge of which library functions (`memcpy`, `sqrtf`, …) exist and how they behave.

---

## Who uses what (cheat sheet)

| Transform | DT | LI | SCEV | AA | MSSA | LAA / DA | TTI | BFI |
| --- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| mem2reg / SROA | ✓ | | | | | | | |
| GVN / NewGVN / EarlyCSE | ✓ | | | ✓ | ✓ | | | |
| LICM | ✓ | ✓ | ✓ | ✓ | ✓ | | ✓ | ✓ |
| DSE | ✓ | | | ✓ | ✓ | | | |
| IndVarSimplify / LSR | ✓ | ✓ | ✓ | | | | ✓ | |
| Loop unroll | ✓ | ✓ | ✓ | | | | ✓ | ✓ |
| LoopVectorize | ✓ | ✓ | ✓ | ✓ | | LAA | ✓ | ✓ |
| LoopInterchange / Fuse | ✓ | ✓ | ✓ | ✓ | | DA | ✓ | |
| Inliner | | | | ✓ | | | ✓ | ✓ |
| ADCE | post-DT | | | | | | | |

---

## MLIR counterparts

| LLVM | MLIR |
| --- | --- |
| DominatorTree / PostDominatorTree | `DominanceInfo` / `PostDominanceInfo` (per region) |
| LoopInfo | Mostly unnecessary: loops are **structured ops** (`scf.for`, `affine.for`) implementing `LoopLikeOpInterface` |
| SCEV / DA | **Affine analysis:** exact dependence via polyhedral math on `affine.for` + `memref` (`checkMemrefAccessDependence`) |
| AA / ModRef | `MemoryEffectOpInterface` (each op declares its read/write/alloc/free effects), plus `AliasAnalysis` (e.g. `LocalAliasAnalysis`) |
| Value facts | The dataflow framework (`DataFlowSolver`): `IntegerRangeAnalysis`, `SparseConstantPropagation`, `DeadCodeAnalysis` |
| Liveness | `mlir::Liveness` (used by buffer deallocation and memory planning) |
| CallGraph | `CallGraph` analysis (`CallOpInterface` / `CallableOpInterface`) |

**The theme:** MLIR keeps high-level structure (loops, tensor semantics, declared effects), so it can *read off* facts that LLVM has to *recover* with SCEV and AA. That's the argument for doing graph-level optimizations (fusion, tiling, layout) in MLIR or a graph IR, and leaving LLVM to do the scalar and vector clean-up.

---

## 30-second answer: "What are the key analyses in LLVM?"
> "The dominator tree is the foundation: SSA construction, code motion legality, and loop detection all depend on it. LoopInfo finds natural loops from dominance back edges. ScalarEvolution models induction variables as add recurrences, which gives trip counts and strides for unrolling and vectorization. Alias analysis is a chain (BasicAA, TBAA, scoped noalias, GlobalsAA) that decides whether memory operations can be reordered. MemorySSA puts memory into SSA form so GVN, LICM and DSE get sparse clobber queries instead of quadratic scans. LoopAccessAnalysis gives the vectorizer safe distances and runtime checks. TTI is the cost model connecting all of this to the target. Transforms declare which analyses they preserve, and everything else is invalidated."
