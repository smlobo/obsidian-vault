# Data Dependence Graph (DDG)

A **data dependence graph** has instructions (or statements, or ops) as nodes and an edge A → B when **B must run after A because of the data they touch**. It's the graph that decides what can be reordered, run in parallel, vectorized or fused.

Related: [[LLVM]], [[LLVM Analysis Passes]], [[LLVM Optimization Passes]], [[Dominance Trees and Frontiers]], [[Compiler & Graph Fundamentals]], [[Optimization Examples]]

---

## 0. Where it fits

| Graph | Nodes | Edge A → B means | Answers |
| --- | --- | --- | --- |
| **CFG** | Basic blocks | Control *may* go from A to B | What can execute next? |
| **Dominator / post-dominator tree** | Basic blocks | A always runs before / after B | Where may code move? Where do φs go? |
| **DDG** | Instructions | B uses data that A produces or touches | What order must be kept? |
| **Control dependence** | Instructions / blocks | A's branch decides whether B runs | Which branch guards this? |
| **PDG** (program dependence graph) | Instructions | DDG + control dependence | Slicing, if-conversion, parallelization |
| **ML dataflow graph** (FX, StableHLO) | Ops | B consumes a tensor A produces | A DDG at op granularity |

- **A DDG is not dataflow analysis.** Dataflow analysis computes *facts at program points* (live, constant, reaching). A DDG records *ordering constraints between instructions*. They share the word "data", which is the source of the confusion.
- **The LLVM DDG has no control dependence.** In the graph below, the branches hang off the root with no edges into the code they guard. Adding control dependences (from the post-dominator tree) turns a DDG into a PDG.

---

## 1. Kinds of dependence

For two accesses to the same location, where A comes before B:

| Name | Pattern | Also called | Real constraint? |
| --- | --- | --- | --- |
| **Flow** | A writes, B reads | true, RAW | **Yes.** B needs A's value |
| **Anti** | A reads, B writes | WAR | Yes, but it's a *name* conflict: renaming removes it |
| **Output** | A writes, B writes | WAW | Yes, but also a name conflict |
| **Input** | A reads, B reads | RAR | **No.** Only tracked for locality and reuse |

- **Register (SSA) dependences are only flow.** SSA gives every value a unique name, so anti and output dependences on registers can't exist. In LLVM these are just **def-use** edges, read straight off the SSA graph.
- **Memory dependences are the hard part.** Two loads and stores conflict only if they can touch the same address. That needs **alias analysis** (different objects?) and **dependence analysis** (different array subscripts?).
- **Anti and output dependences on memory** are why compilers do scalar expansion, privatization, and buffer copies. In ML this is in-place ops vs. functionalization: PyTorch's functionalization pass removes mutation, so only flow edges remain.

### Inside a loop: loop-independent vs loop-carried
- **Loop-independent:** both ends are in the **same iteration**.
- **Loop-carried:** the dependence crosses iterations. The source is in iteration i and the sink is in iteration i + d.
- **Distance vector:** `d` per loop level, e.g. `(1)` for "the next iteration".
- **Direction vector:** just the sign per level: `<` (a later iteration), `=` (the same iteration), `>`, or `*` (unknown).
- **Legality rule:** a transformation that reorders iterations is legal only if every dependence's vector stays **lexicographically positive**, meaning the source still runs before the sink.
  - **Interchange** permutes the vector entries.
  - **Vectorization** needs no carried dependence with a distance smaller than the vector width.
  - **Parallelizing** a loop level needs no dependence carried at that level.

**Dependence tests** decide whether two subscripts like `a[2i+1]` and `a[2i]` can ever be equal:
- **ZIV, SIV, MIV:** the subscript has zero, one, or multiple induction variables.
- **GCD test:** `2i + 1 = 2j` has no integer solution, since gcd(2,2) = 2 doesn't divide 1.
- **Banerjee bounds.**
- **Exact polyhedral tests:** integer linear programming, used in the polyhedral model and in MLIR `affine`.

LLVM's `DependenceAnalysis` implements Goff, Kennedy and Tseng's *Practical Dependence Testing*.

---

## 2. The example: `sum_positive`

C equivalent:
```c
int sum_positive(int *a, unsigned long n) {
    int sum = 0;
    for (unsigned long i = 0; i < n; i++)
        if (a[i] > 0)
            sum += a[i];
    return sum;
}
```

LLVM IR, reconstructed from `cfg.svg`:
```llvm
define i32 @sum_positive(ptr %a, i64 %n) {
entry:
  br label %header
header:
  %i = phi i64 [ 0, %entry ], [ %i.next, %latch ]
  %sum = phi i32 [ 0, %entry ], [ %sum.next, %latch ]
  %more = icmp ult i64 %i, %n
  br i1 %more, label %body, label %exit
body:
  %p = getelementptr i32, ptr %a, i64 %i
  %x = load i32, ptr %p, align 4
  %positive = icmp sgt i32 %x, 0
  br i1 %positive, label %add, label %skip
add:
  %added = add i32 %sum, %x
  br label %latch
skip:
  br label %latch
latch:
  %sum.next = phi i32 [ %added, %add ], [ %sum, %skip ]
  %i.next = add i64 %i, 1
  br label %header
exit:
  ret i32 %sum
}
```

The DDG for the loop `header`, from `opt -passes='verify,function(dot-cfg,dot-dom,loop(dot-ddg))'` (see [[LLVM]]):

![[ddg.svg]]

The same graph, simplified:
```mermaid
graph TD
  R((root)) -.rooted.-> B1["br label %latch (add)"]
  R -.rooted.-> B2["br label %latch (skip)"]
  R -.rooted.-> B3["br label %header (latch)"]
  R -.rooted.-> PI1
  subgraph PI1 [pi-block: induction variable]
    I["%i = phi"] --> IN["%i.next = add %i, 1"]
    IN -->|carried| I
  end
  PI1 -->|def-use| CMP["%more = icmp ult %i, %n<br/>br %more"]
  PI1 -->|def-use| LD["%p = gep %a, %i<br/>%x = load %p"]
  LD -->|def-use| POS["%positive = icmp sgt %x, 0<br/>br %positive"]
  LD -->|def-use| PI2
  subgraph PI2 [pi-block: reduction]
    S["%sum = phi"] --> ADD["%added = add %sum, %x"]
    ADD --> SN["%sum.next = phi"]
    S --> SN
    SN -->|carried| S
  end
```

### From `cfg.svg` to the pi-blocks, step by step
`dot-ddg` builds the graph mechanically from the IR in `cfg.svg`. These are the builder's steps (§4), worked on this function.

**Step 1: pick the loop.** The `latch → header` edge is a back edge, because `header` dominates `latch`. So the natural loop is `{header, body, add, skip, latch}`. `entry` and `exit` are outside it, which is why `br label %header` from `entry` and `ret i32 %sum` don't appear in the DDG.

**Step 2: one node per instruction.** There are 14 instructions in the loop:

| Block | Instructions |
|---|---|
| header | `%i`, `%sum`, `%more`, `br %more` |
| body | `%p`, `%x`, `%positive`, `br %positive` |
| add | `%added`, `br label %latch` |
| skip | `br label %latch` |
| latch | `%sum.next`, `%i.next`, `br label %header` |

Function arguments (`%a`, `%n`) and constants aren't instructions, so they aren't nodes.

**Step 3: def-use edges.** For every operand that is an instruction inside the loop, add an edge **def → user**. The key point is that **φ operands count too, whichever block they come from**:

| Def | Users (edges) |
|---|---|
| `%i` | `%i.next`, `%more`, `%p` |
| `%i.next` | **`%i`** (the φ's `[ %i.next, %latch ]` operand) |
| `%sum` | `%added`, `%sum.next` (the φ's `[ %sum, %skip ]` operand) |
| `%added` | `%sum.next` (the φ's `[ %added, %add ]` operand) |
| `%sum.next` | **`%sum`** (the φ's `[ %sum.next, %latch ]` operand) |
| `%p` | `%x` |
| `%x` | `%positive`, `%added` |
| `%more` | `br %more` |
| `%positive` | `br %positive` |

The three unconditional `br`s have only block labels as operands, which aren't values, so they get no incoming edges. **The CFG's edges don't appear here at all.** The T/F arrows in `cfg.svg` are control flow; only *values* create DDG edges.

**Step 4: memory edges.** There's one load and no stores. Read-after-read isn't a dependence, so no edges are added.

Before collapsing anything, the graph looks like this. The dashed edges are the φ operands that come around the back edge from `%latch`, and they're what closes the cycles:
```mermaid
graph TD
  I["%i = phi"] --> IN["%i.next"]
  IN -.φ operand from latch.-> I
  I --> MORE["%more"] --> BR1["br %more"]
  I --> P["%p = gep"] --> X["%x = load"]
  X --> POS["%positive"] --> BR2["br %positive"]
  X --> ADD["%added"]
  S["%sum = phi"] --> ADD --> SN["%sum.next = phi"]
  S --> SN
  SN -.φ operand from latch.-> S
  B3["br label %latch (add)"]
  B4["br label %latch (skip)"]
  B5["br label %header"]
```

**Step 5: find the SCCs** (Tarjan; see [[Tarjan's SCC Algorithm]]). An SCC is a maximal set of nodes where each can reach every other:
- `%i → %i.next → %i` is a cycle, so **{%i, %i.next}** is an SCC.
- `%sum → %added → %sum.next → %sum` (and `%sum → %sum.next → %sum`) are cycles, so **{%sum, %added, %sum.next}** is an SCC.
- Every other node is a single-node SCC, because nothing downstream of it leads back to it. For example:
  - `%x` feeds `%added`, but nothing in the reduction reaches `%x`. `%x` depends only on `%p ← %i`. So `%x` is **outside** the reduction SCC: it's an input to the recurrence, not part of it.
  - `%more` uses `%i`, but nothing reaches back from `%more` to `%i`, so the exit test is outside the induction SCC.

**Step 6: collapse each multi-node SCC into a pi-block.** Edges that crossed the SCC boundary now attach to the pi-block: `%i → %more` and `%i → %p` become `pi-block 1 → …`, and `%x → %added` becomes `… → pi-block 2`. The graph of SCCs (the **condensation**) is always a **DAG**, which is why the final DDG has no cycles outside pi-blocks.

**Step 7: merge simple chains.** If A has exactly one successor B, and B has exactly one predecessor A, merge them into one multi-instruction node:
- `%more → br` merges, and so does `%positive → br`.
- `%p → %x` merges into the `gep + load` node.
- The `%x` node does **not** merge with `%positive`, because `%x` has two successors (`%positive` and pi-block 2).
- Pi-blocks are never merged with anything.

**Step 8: add the root.** Every node with no incoming edge gets a `[rooted]` edge: the three unconditional `br`s and **pi-block 1**. Its only incoming edges came from inside its own cycle, and `0` and `%n` aren't nodes. Pi-block 2 isn't rooted, because the `%x` node feeds it.

That's exactly `ddg.svg`: root → 3 `br`s + pi-block 1 → {exit test, gep+load} → {positive test, pi-block 2}.

**About the "carried" labels in the Mermaid diagram:** those are my own annotation. LLVM's DDG labels these edges plain `def-use`. It doesn't say they cross iterations. You know they're loop-carried because the φ operand comes in from `%latch`, the back edge's source.

### Reading it node by node
- **Root** has a `[rooted]` edge to every node with no incoming edges. It's an artificial entry so the graph has one starting point. It carries no dependence.
- **The three unconditional `br`s** use no values, so they depend on nothing and only hang off the root.
- **Pi-block 1, `{%i, %i.next}`:** a **cycle**. `%i.next` uses `%i`, and `%i` (through the φ) uses `%i.next` from the previous iteration. This is the **induction variable**. The edge back to the φ is **loop-carried** with distance 1.
- **`%more` + `br`:** uses `%i`. It's the loop exit test.
- **`%p` + `%x = load`:** the address depends on `%i`, and the load depends on the address. LLVM merged the two into one **multi-instruction node** because they form a simple chain.
- **`%positive` + `br`:** uses `%x`.
- **Pi-block 2, `{%sum, %added, %sum.next}`:** another cycle, through the back edge. This is the **reduction** `sum += x`. It depends on `%x` from the load node.

### What the graph tells a loop optimizer
- **Everything outside a pi-block can run for all iterations in parallel**, once the induction variable is known. The `gep`, the load and the compare are independent across iterations, so they vectorize.
- **Pi-blocks are recurrences** and must be handled specially:
  - The **induction variable** is replaced by a closed form through SCEV (`%i` = 0, 1, 2, …), so the cycle disappears.
  - The **reduction** is vectorized with partial sums per lane plus a final horizontal add. That's only legal because integer add is associative; for floating point it needs `reassoc` / fast-math.
- **There are no memory edges.** The loop has only one load and no stores, and reads don't conflict with reads. Input dependences aren't drawn.
- **The `if` doesn't appear as an edge.** `%added` only runs when `%positive` is true, but that's **control** dependence, which this DDG doesn't model. A vectorizer turns it into data by **if-conversion**: `select %positive, %added, %sum`. That's also what the `%sum.next` φ already expresses.

---

## 3. Adding memory dependences

### Same-iteration (loop-independent)
Add `store i32 %added, ptr %p` after the add, so the loop writes back `a[i]`:
- The DDG gains a **`[memory]` edge from the load to the store**: an anti (WAR) dependence. The store must not move above the load of the same `a[i]`.
- `opt -passes='print<da>'` reports `anti [*|<]!`. The `*` means DependenceAnalysis couldn't pin the direction and stayed conservative.

### Across iterations (loop-carried)
`a[i+1] = a[i] + 1`, with `inbounds` GEPs and an `nuw nsw` increment so SCEV can reason about the subscripts:
```
Src: %x = load  a[i]   -->  Dst: store a[i+1]
  da analyze - anti [-1]!
```
- DA lists pairs in program order, load first. A **negative** distance means the dependence actually runs the other way: the store in iteration i writes `a[i+1]`, and the load in iteration **i+1** reads it.
- So it's really a **loop-carried flow (RAW) dependence with distance 1**. Each iteration needs the previous one's result. That's a serial recurrence through memory, so the loop **can't be vectorized** as written.
- Without `inbounds`/`nsw`, DA returns `[*]` for everything: overflow could make the subscripts wrap, so nothing can be proved.

---

## 4. How LLVM builds it (`llvm/Analysis/DDG.h`)

- **`DataDependenceGraph`** is built **per loop** (or per function) through `AbstractDependenceGraphBuilder`:
  1. One node per instruction.
  2. **Def-use edges** from SSA uses.
  3. **Memory edges** between loads and stores that `DependenceInfo` can't prove independent.
  4. **Pi-blocks:** each strongly connected component (SCC) collapses into one `PiBlockDDGNode`.
  5. **Simplify:** chains with a single predecessor and successor merge into multi-instruction nodes. That's why `gep + load` appear as one node.
  6. **Root node:** a `RootDDGNode` with `[rooted]` edges to everything that has no predecessor.
- **Node kinds:** `root`, `single-instruction`, `multi-instruction`, `pi-block`.
- **Edge kinds:** `def-use`, `memory`, `rooted`.
- **The pi-block name** comes from the classic parallelization literature (Kuck, Wolfe): the "π-blocks" of a dependence graph are its SCCs.
  - A **topological order of the pi-blocks** is the basis of **loop distribution**, the Allen-Kennedy algorithm: give each SCC its own loop, in topological order.
  - Statements in the same SCC must stay together.
- **Who uses it:** in LLVM today the DDG is mainly an analysis and visualization tool. The production loop passes (`LoopVectorize`, `LoopDistribute`, `LoopLoadElimination`) query `LoopAccessAnalysis` and `DependenceAnalysis` directly. `LoopInterchange` and `LoopFuse` also use `DependenceInfo`.
- **Commands:**
  ```
  opt -passes='loop(print<ddg>)' -disable-output x.ll    # text
  opt -passes='loop(dot-ddg)'    -disable-output x.ll    # ddg.<fn>.<loop>.dot
  opt -passes='print<da>'        -disable-output x.ll    # dependence vectors
  opt -passes='print<access-info>' -disable-output x.ll  # LoopAccessAnalysis
  ```

---

## 5. Graph algorithms on a DDG

| Question | Algorithm | Example |
| --- | --- | --- |
| Valid execution order | **Topological sort** (Kahn or DFS) | Instruction scheduling, Inductor's node order |
| Which statements form recurrences? | **SCCs** (Tarjan or Kosaraju) | Pi-blocks, loop distribution |
| Longest dependency chain | **Longest path in a DAG** (DP in topological order) | Critical path: the lower bound on schedule length |
| Can A and B fuse? | **Reachability**: is there a path A → … → B through some other node? | Fusing them would create a cycle |
| What does this value depend on? | **Backward slice** (reverse DFS) | Debugging, dead-code elimination |

**List scheduling** is a topological sort with priorities, usually the critical-path height. It's the standard heuristic for the NP-hard resource-constrained scheduling problem (see [[Complexity Growth Rates]]).

---

## 6. In ML compilers

- **The FX or StableHLO graph is a DDG at op granularity.** Nodes are ops, edges are tensors, and there's no control flow inside a straight-line graph. Most passes are graph algorithms on this DDG:
  - topological order for execution
  - reachability checks for fusion
  - liveness on the topological order for memory planning
- **Fusion legality = no cycle.** Fusing A and B is illegal if a path A → C → B goes through an unfused C. Afterwards the fused node would both feed and depend on C. Inductor's scheduler checks exactly this.
- **Inductor tracks memory dependences explicitly.** Each `SchedulerNode` has `read_writes` with `MemoryDep(buffer, index expression)`. Two nodes fuse "vertically" when the consumer reads what the producer writes, *with a compatible index*. Comparing index expressions is a small dependence test.
- **Functionalization removes anti and output dependences.** In-place ops (`add_`, `copy_`) create WAR and WAW hazards. Rewriting them into pure ops leaves only flow edges, so reordering and fusion become simple. Mutations come back at the end as copies.
- **MLIR `affine`/`linalg`:** affine dependence analysis (`checkMemrefAccessDependence`) and `linalg` indexing maps give exact dependence information. That makes tiling, interchange and fusion legal by construction.
- **Loop-level DDG work returns at codegen.** When a fused kernel lowers to loops, vectorizing the inner loop and recognizing reductions (pi-block 2 above) is the same analysis as in §2.

---

## 7. Interview quick answers

- **"What's a data dependence graph?"** Nodes are instructions or ops; an edge means B must follow A because of the data they share. It decides reordering, parallelism, vectorization and fusion.
- **"Kinds of dependence?"** Flow (RAW) is the real one. Anti (WAR) and output (WAW) are name conflicts that renaming or privatization can remove; SSA removes them for registers. Input (RAR) isn't a constraint.
- **"Loop-carried vs loop-independent?"** Whether source and sink are in the same iteration. Distance and direction vectors describe it. A transformation is legal if every vector stays lexicographically positive.
- **"What's a pi-block?"** An SCC of the DDG: a recurrence such as an induction variable or a reduction. Its statements can't be split into separate loops, and it needs special handling to vectorize.
- **"Is control flow in the DDG?"** Not in LLVM's DDG. Control dependence comes from the post-dominator tree, and DDG plus control dependence is the PDG. Vectorizers turn control into data with if-conversion (`select`).
- **"How does this relate to PyTorch?"** An FX graph is a DDG of ops. Fusion is merging nodes without creating a cycle, scheduling is a topological sort, and functionalization removes the anti and output edges that mutation introduces.
