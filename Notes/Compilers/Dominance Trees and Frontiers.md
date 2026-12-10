# Dominance: dominator tree, post-dominator tree, dominance frontier

Three related structures computed from a **control-flow graph (CFG)**. They answer "which blocks must execute before (or after) which others", and they're the scaffolding for SSA construction, loop detection, code motion and control dependence.

Related: [[LLVM Analysis Passes]], [[LLVM Optimization Passes]], [[LLVM]], [[Compiler & Graph Fundamentals]], [[Optimization Examples]], [[Complexity Growth Rates]], [[Data Dependence Graph (DDG)]]
See also: [[Dominance.pdf]], and my C++ implementation of Cooper-Harvey-Kennedy at `~/repos/test/interview-projects/cfg-dominance.cpp`

---

## 0. Is this control flow only?

**Yes: dominance is a property of the CFG alone.** It looks at blocks and edges, never at instructions or values. Two programs with the same CFG have the same dominator tree, whatever their instructions compute.

But it's the backbone that data flow and SSA are built on:

| | Looks at | Answers |
| --- | --- | --- |
| **Dominance** | CFG shape only | "Is block A *always* executed before block B?" |
| **Post-dominance** | CFG shape only | "Is block A *always* executed after block B?" |
| **Dataflow analysis** | CFG + instructions | "What's true about values at this point?" (liveness, reaching defs, constants) |
| **SSA** | CFG + values | Each value has one definition, which **dominates** all its uses |
| **Data dependence (DDG)** | Values and memory | "Does B read what A wrote?" (a different graph) |

- **Dominance tells you *where*; dataflow tells you *what*.** Dominance says a definition in A is guaranteed to have run when B starts. Whether it's the definition B actually sees is a dataflow question (another definition could come in between).
- **Dominators are themselves a dataflow problem** (forward, all-paths, meet = ∩). See §1.
- **The concept works on any rooted directed graph.** Compilers usually apply it to CFGs, but ML compilers also apply it to dataflow graphs of ops (§7).

---

## Running example

```c
x = 0;                 // B0  entry
while (c) {            // B1  loop header
    if (d)             // B2
        x = x + 1;     // B3  then
    else               // B4  else
        ;
                       // B5  join / latch
}
return x;              // B6  exit
```

```mermaid
graph TD
  B0[B0 entry: x = 0] --> B1[B1 header: while c]
  B1 --> B2[B2: if d]
  B1 --> B6[B6 exit: return x]
  B2 --> B3[B3: x = x + 1]
  B2 --> B4[B4: else]
  B3 --> B5[B5 join / latch]
  B4 --> B5
  B5 -->|back edge| B1
```

Successors: `0:[1]  1:[2,6]  2:[3,4]  3:[5]  4:[5]  5:[1]  6:[]`

---

## 1. Dominator tree

**Definitions**
- **A dominates B** (A dom B) if every path from the entry to B goes through A. Every block dominates itself.
- **A strictly dominates B** if A dom B and A ≠ B.
- **The immediate dominator** idom(B) is the closest strict dominator of B. Every block except the entry has exactly one.
- **The dominator tree** has an edge from idom(B) to B. A dominates B exactly when A is an ancestor of B in the tree.

**Running example**

Worked iteration steps for Cooper, Harvey, Kennedy:

| Block (rpo order; DFS from `successors`) | rpo_num | Pass 1                           | Pass 2                             |
| ---------------------------------------- | ------- | -------------------------------- | ---------------------------------- |
| B0                                       | 0       | [entry]                          | -                                  |
| B1                                       | 1       | B0 (B5 not processed yet)        | `intersect(5,0)`; walk 5; stays B0 |
| B6                                       | 2       | B1                               | -                                  |
| B2                                       | 3       | B1                               | -                                  |
| B4                                       | 4       | B2                               | -                                  |
| B3                                       | 5       | B2                               | -                                  |
| B5                                       | 6       | `intersect(4,3)`; walk 4 & 3; B2 | `intersect(4,3)`; no change; done  |

| Block | Dominators | idom                                |
| ----- | ---------- | ----------------------------------- |
| B0    | {0}        | — (root)                            |
| B1    | {0,1}      | B0                                  |
| B2    | {0,1,2}    | B1                                  |
| B3    | {0,1,2,3}  | B2                                  |
| B4    | {0,1,2,4}  | B2                                  |
| B5    | {0,1,2,5}  | B2 (neither B3 nor B4 dominates it) |
| B6    | {0,1,6}    | B1                                  |

```mermaid
graph TD
  B0 --> B1
  B1 --> B2
  B1 --> B6
  B2 --> B3
  B2 --> B4
  B2 --> B5
```

The tree is **not** the CFG. B5 is a child of B2 even though its CFG predecessors are B3 and B4.

**Why it's a dataflow problem**
```
Dom(entry) = {entry}
Dom(B)     = {B} ∪ ⋂ Dom(P)    over every predecessor P of B
```
This is a forward analysis with meet = intersection, because a fact must hold on *all* paths. Iterating it to a fixed point works, but it stores a set per block.

**Algorithms**

| Algorithm | Idea | Cost | Used by |
| --- | --- | --- | --- |
| Iterative sets | The equation above | O(N²) memory | Textbooks |
| **Cooper-Harvey-Kennedy** | Store only `idom[]`; intersect = nearest common ancestor in the tree, walked using RPO numbers; repeat over RPO until nothing changes | Near-linear in practice, simple | Many JITs, my implementation |
| **Lengauer-Tarjan** | Semidominators + DFS + union-find | O(E·α(E,N)) | Classic "fast" algorithm |
| **Semi-NCA** | Semidominators from Lengauer-Tarjan, then a nearest-common-ancestor pass | Fast in practice; supports incremental updates | **LLVM**, GCC |

**When does Cooper-Harvey-Kennedy need a third pass?**

The running example finishes in **2 passes**: pass 1 computes everything and pass 2 only confirms. A third pass needs an **irreducible** loop. The smallest one, found by brute force over every connected CFG of 2–5 blocks (DFS taking successors in list order), has **4 blocks and 5 edges**:

```
succ: B0:[1,2]  B1:[3]  B2:[3]  B3:[2]         entry = B0

        B0
       ↙  ↘
     B1    B2  ◄─┐
       ↘  ↙      │
        B3 ──────┘
```
The cycle B2 ⇄ B3 is entered at two different blocks (B2 from B0, B3 from B1), and neither dominates the other.

DFS 0 → 1 → 3 → 2 gives **RPO B0, B1, B3, B2** (rpo_num 0, 1, 2, 3). **B3 comes before its predecessor B2.**

| Block (RPO order) | Pass 1 | Pass 2 | Pass 3 |
| --- | --- | --- | --- |
| B1 | B0 | no change | no change |
| B3 | **B1**: only B1 is processed (B2 has no idom yet) | intersect(B2, B1): B2 → B0, then B1 → B0, gives **B0** (**changed**) | no change |
| B2 | intersect(B3, B0): B3 → B1 → B0, gives **B0** | no change | no change: done |

Final: idom(B1) = idom(B2) = idom(B3) = B0.

**Why it took three passes:** in pass 1, B3 saw only B1 and guessed "B1 dominates me". Its other predecessor came in on the **retreating edge** B2 → B3: an edge from a block later in RPO to one earlier. That edge is **not a back edge**, because B3 doesn't dominate B2. So the skipped predecessor mattered. Pass 2 fixed it; pass 3 confirmed.

**Why reducible CFGs never need three:** every retreating edge t → h is a real back edge, with h dom t. The only predecessor skipped in pass 1 is t, and t sits below h in the dominator tree, so including it can't change idom(h). Pass 1 is already right and pass 2 only confirms. **Needing a third pass is a sign of an irreducible loop.** The general bound is about d + 2 passes, where d is the most retreating edges on any path without repeated blocks (Kam and Ullman's result for iterative dataflow).

**Uses**
- **SSA legality:** a definition must dominate each use.
- **Natural loops:** an edge t → h is a **back edge** if h dom t. The loop is h plus every block that reaches t without going through h. In the example, B5 → B1 is the back edge and the loop is {B1, B2, B3, B4, B5}.
- **Code motion:** hoisting is safe into a block that dominates every use (LICM hoists to the preheader, which dominates the loop).
- **Redundancy elimination:** an expression computed in A can replace a recomputation in B only if A dom B (GVN, EarlyCSE). EarlyCSE walks the dominator tree with a scoped hash table.
- **"Guaranteed to execute":** if a block dominates the loop exit or latch, it runs on every iteration that completes.

---

## 2. Post-dominator tree

**Definitions**
- **A post-dominates B** if every path from B to the **exit** goes through A.
- This is dominance on the **reversed CFG**, rooted at the exit.
- **The immediate post-dominator** ipdom(B) is the closest one. These links form the post-dominator tree.

**Multiple exits and infinite loops:** add a virtual exit node that every return (and every block of an infinite loop) connects to. LLVM's `PostDominatorTree` can have **multiple roots** for exactly this reason.

**Running example** (exit = B6)

| Block | ipdom | Why |
| --- | --- | --- |
| B0 | B1 | Every path out goes through the header |
| B1 | B6 | The only way out of the loop |
| B2 | B5 | Both branches rejoin at B5 |
| B3, B4 | B5 | |
| B5 | B1 | The back edge always returns to the header |
| B6 | — (root) | |

```mermaid
graph TD
  B6 --> B1
  B1 --> B0
  B1 --> B5
  B5 --> B2
  B5 --> B3
  B5 --> B4
```

**The main use: control dependence**
- **Y is control dependent on X** if X has a branch where one way **always** leads to Y and the other way can avoid Y.
- Formally, there's an edge X → S where Y post-dominates S but does not strictly post-dominate X.
- **To compute it:** for each CFG edge X → S where S doesn't post-dominate X, walk up the post-dominator tree from S to ipdom(X), excluding ipdom(X). Every block on the way is control dependent on X.
- **Example:**
  - Edge B2 → B3: walk from B3 up to ipdom(B2) = B5. B3 is control dependent on B2's `if d`.
  - The same goes for B4.
  - Edge B1 → B2: walk B2 → B5 → B1, stopping before ipdom(B1) = B6. So B2, B5 and B1 itself are control dependent on the loop test `while c`.
- Equivalently, control dependence equals the **post-dominance frontier**, the frontier of §3 computed on the reversed CFG.

**Other uses of post-dominance**
- **ADCE:** an instruction is live if it has a side effect, if a live value uses it, or if it's a branch that live code is control dependent on. Branches nothing depends on are removed.
- **Program dependence graph (PDG):** control dependences plus data dependences. Used for slicing, vectorization and if-conversion.
- **Sinking and DSE:** "is this block always executed after that one?"
- **GPU divergence:** threads that split at a branch **reconverge at the branch's immediate post-dominator**. SIMT hardware and LLVM's uniformity and divergence analysis rely on this.

---

## 3. Dominance frontier

**Definition:** DF(X) is the set of blocks Y where X dominates a **predecessor** of Y but does not **strictly** dominate Y itself.

**Intuition:** the frontier is where X's dominance stops: the first blocks where control can arrive from somewhere X didn't control. If X defines a variable, DF(X) is where that definition first meets competing definitions from other paths. **That's exactly where φ-nodes go.**

**Computing it** (Cooper-Harvey-Kennedy "runner" method; only blocks with two or more predecessors matter):
```
for each block b with ≥ 2 predecessors:
    for each predecessor p of b:
        runner = p
        while runner != idom(b):
            DF(runner) += b
            runner = idom(runner)
```
Walk up the dominator tree from each predecessor until you reach b's idom. Every block passed on the way dominates a predecessor of b but not b itself.

**Running example**
- Join B5 (preds B3, B4; idom B2): runner B3 gives DF(B3) ∋ B5, then stops at B2. Likewise DF(B4) ∋ B5.
- Join B1 (preds B0, B5; idom B0): runner B0 is already idom(B1), so nothing. Runner B5 gives DF(B5) ∋ B1, then B2 gives DF(B2) ∋ B1, then B1 gives DF(B1) ∋ B1, then it stops at B0.

| Block | DF |
| --- | --- |
| B0 | {} |
| B1 | {B1} (a loop header is in its own frontier) |
| B2 | {B1} |
| B3 | {B5} |
| B4 | {B5} |
| B5 | {B1} |
| B6 | {} |

**Iterated dominance frontier (IDF):** placing a φ creates a new definition, which has its own frontier. DF⁺(S) is the fixed point of `S ∪ DF(S)`.

---

## 4. How they build SSA (and where dataflow comes back in)

**Cytron et al. SSA construction:**
1. **Dominator tree** (CFG only).
2. **Dominance frontiers** (CFG only).
3. **Place φs:** for each variable, take the blocks that define it and compute their **IDF**. Put a φ in each.
   Here x is defined in {B0, B3}. DF(B3) = {B5}, then DF(B5) = {B1}, then DF(B1) = {B1}, so the IDF is {B5, B1}.
4. **Rename:** a preorder walk of the **dominator tree** with a stack of current names per variable. Fill in each φ's operand from the predecessor's current name.

```
B0:  x0 = 0
B1:  x1 = φ(x0 [B0], x3 [B5])     // loop header: entry value vs back edge
     br c, B2, B6
B2:  br d, B3, B4
B3:  x2 = x1 + 1
B4:  ;
B5:  x3 = φ(x2 [B3], x1 [B4])     // join of the if
B6:  return x1
```

**Where dataflow comes in**
- **Pruned SSA:** the IDF puts a φ wherever a definition *could* merge, even if the variable is dead there. A **liveness** pass (backward dataflow) removes φs for variables not live into the block. LLVM's mem2reg computes live-in blocks and passes them to `IDFCalculator::setLiveInBlocks`.
- **SSA makes later dataflow sparse.** Because each definition dominates its uses, a fact attaches to a *value* rather than to every program point. SCCP, value ranges and constant propagation then follow def-use edges instead of iterating over every block.
- **The dominance property is the SSA invariant.** In LLVM, `DT.dominates(Def, Use)` is what the verifier checks. For a φ, the incoming value must dominate the **end of the incoming predecessor**, not the φ's own block.
- **SSA register allocation:** each live range is a subtree of the dominator tree, so the interference graph is chordal and colors optimally in dominator-tree order. See [[Complexity Growth Rates]] (chordal graphs).

**Summary:** the structure (dominators, frontiers, loops) comes from control flow; facts (live, constant, available) come from dataflow; SSA is where they meet.

---

## 5. Cheat sheet

| Structure | Graph | Question | Used for | LLVM |
| --- | --- | --- | --- | --- |
| Dominator tree | CFG, from the entry | Always runs before? | SSA legality, loops, LICM, GVN, EarlyCSE | `DominatorTree` |
| Post-dominator tree | Reversed CFG, from the exit(s) | Always runs after? | Control dependence, ADCE, DSE, sinking, GPU reconvergence | `PostDominatorTree` |
| Dominance frontier | CFG + dominator tree | Where does a definition stop being the only one? | φ placement | `DominanceFrontier` (legacy), `IDFCalculator` |
| Post-dominance frontier | Reversed CFG + post-dominator tree | What branch decides whether this runs? | Control dependence, PDG | `ReverseIDFCalculator` over the post-dominator tree (what ADCE uses) |
| Natural loops | CFG + dominator tree | Back edges and loop bodies | Every loop pass | `LoopInfo` |

---

## 6. In LLVM and MLIR

**LLVM IR**
- **`DominatorTree`** (`llvm/IR/Dominators.h`, generic code in `GenericDomTree.h`): built with **Semi-NCA** in `GenericDomTreeConstruction.h`.
  - `dominates(A, B)` for blocks.
  - `dominates(Instruction*, const Use&)` for SSA legality; inside one block it falls back to instruction order.
  - `findNearestCommonDominator(A, B)` is the same as `intersect`.
  - After enough slow queries it caches DFS in/out numbers, so `dominates` becomes an O(1) interval check.
- **Incremental updates:** `DT.applyUpdates({{DominatorTree::Insert, A, B}, {DominatorTree::Delete, C, D}})`, usually through `DomTreeUpdater`. That way SimplifyCFG and loop transforms don't rebuild the tree.
- **`PostDominatorTree`** (`llvm/Analysis/PostDominators.h`): same template, reversed, possibly with several roots.
- **Frontiers:**
  - **`IDFCalculator`** (`IteratedDominanceFrontier.h`) computes the **iterated frontier directly**, without building every DF set. It uses Sreedhar-Gao's method with a priority queue ordered by dominator-tree level.
  - mem2reg and SROA use it for φs.
  - MemorySSA uses it for `MemoryPhi`s.
  - The old `DominanceFrontier` analysis is mostly legacy.
- **Analysis dependency chain:**
  - `DominatorTree` → `LoopInfo`, `MemorySSA`
  - `LoopInfo` + `DominatorTree` → `ScalarEvolution`
- **Who preserves it:** a pass that doesn't touch the CFG reports `PA.preserveSet<CFGAnalyses>()`, which keeps both trees valid. `-verify-dom-info` catches passes that break the tree.
- **Seeing it:**
  ```
  opt -passes='print<domtree>'     -disable-output x.ll
  opt -passes='print<postdomtree>' -disable-output x.ll
  opt -passes='dot-dom,dot-postdom' -disable-output x.ll     # writes .dot files
  ```
  ![[dominators.svg]]

**MLIR**
- **`DominanceInfo` and `PostDominanceInfo`** (`mlir/IR/Dominance.h`) work **per region**.
  - Within a block: operation order.
  - Across blocks: the region's CFG.
  - Across regions: a value defined outside a region dominates uses inside it.
- **Block arguments** replace φs. The rule is the same: the value passed on each branch edge must dominate that branch.
- **Graph regions** (`RegionKind::Graph`) don't require dominance at all, since there's no control flow. The verifier error *"operand #0 does not dominate this use"* is the SSA invariant failing.
- **Structured control flow** (`scf.for`, `scf.if`) makes dominance mostly implicit in nesting. Lowering to `cf` produces an explicit CFG where the trees matter again.

---

## 7. In ML compilers

- **Most ML graphs have no control flow.** FX graphs, Inductor IR and StableHLO functions are mostly straight-line DAGs of ops. Control flow shows up as `torch.cond` / `while_loop`, or `scf` / `stablehlo.while` regions.
- **Dominance on the dataflow graph:** the same definitions apply when nodes are ops and edges carry tensors.
  - **TVM's FuseOps** builds a **post-dominator tree over the operator graph**. If op A's immediate post-dominator is P, every path from A's output reaches P. Then the ops between A and P can be fused into one kernel without the intermediates escaping.
  - **Rematerialization and checkpointing:** a node that dominates a subgraph is a natural cut point. If every path from the inputs to X goes through Y, saving Y is enough to recompute X.
- **GPU code generation:** divergent branches in kernels reconverge at the immediate post-dominator. Uniformity analysis decides which branches are divergent.
- **After lowering**, once linalg or loops become `scf` and then `cf`/LLVM IR, everything in §1–§6 applies directly. LICM, GVN and loop passes all start from the dominator tree.

---

## 8. Interview quick answers

- **"What's a dominator?"** A dominates B if every path from the entry to B goes through A. The immediate dominators form a tree, built in near-linear time with Cooper-Harvey-Kennedy or Lengauer-Tarjan; LLVM uses Semi-NCA.
- **"Control flow or dataflow?"** Dominance is purely control flow, from the CFG's shape. It's *computed* like a forward all-paths dataflow problem, and SSA and sparse dataflow are *built on* it.
- **"Post-dominance, what for?"** Dominance on the reversed CFG. Gives control dependence (ADCE, the PDG), and GPU reconvergence points.
- **"Dominance frontier, what for?"** Where a definition's dominance ends, so where competing definitions merge. The iterated frontier of a variable's definition blocks is where φs go. Liveness prunes the dead ones.
- **"How do you find loops?"** A back edge t → h has h dom t. The natural loop is h plus everything that reaches t without going through h. A cycle with no such edge is **irreducible**.
- **"Why does LLVM care about keeping it updated?"** Almost every transform queries it. Recomputing after every CFG edit is expensive, so passes update it incrementally with `DomTreeUpdater` and report it preserved.
