# Compiler Graph Types

Interval graphs, and where they sit among the other graphs a compiler uses.

Related: [[Data Dependence Graph (DDG)]], [[Dominance Trees and Frontiers]], [[Kahn's Algorithm]], [[LLVM Analysis Passes]], [[Mock Interview 2 - Graph Algorithms]]

---

## Interval graph

Take a set of intervals on a line. Make each interval a node, and connect two nodes when their intervals **overlap**.

In compilers, the line is the program's linear schedule and each interval is a **value's lifetime**, from its definition to its last use:

```text
step:   0   1   2   3   4
a       [=======]              a: 0–2
b           [===========]      b: 1–4
c                   [===]      c: 3–4
d       [===]                  d: 0–1

edges (lifetimes overlap):  a–b, a–d, b–c, b–d
```

The edges answer one question: **which values can't share a register or memory slot?** That makes it a special case of an **interference graph**.

### Why it matters: coloring an interval graph is easy
Coloring a general graph is NP-hard. Interval graphs are much nicer:

- **Colors needed = the largest clique.** The largest clique is the maximum number of intervals live at the same moment. So registers needed = peak liveness, exactly. (Interval graphs are *chordal* and *perfect*, which is why this holds.)
- **A greedy pass is optimal.** Sort by start point and give each interval the lowest free color. O(n log n), provably optimal.
- **This is linear-scan register allocation** (Poletto & Sarkar). LLVM's fast allocator and JITs use it. It's *exact* for straight-line code and only approximate once control flow appears, because then a lifetime is no longer one interval.
- **Tensors break the easy case.** Tensor memory planning has intervals of **different sizes**. Equal-sized slots are easy; variable sizes turn it into 2-D packing over time × address (*dynamic storage allocation*), which is NP-hard. See Q3 in [[Mock Interview 2 - Graph Algorithms]].


---

## Where it fits among compiler graphs

| Graph | Nodes / edges | Shape | What it's for | Key algorithm |
| --- | --- | --- | --- | --- |
| **Control-flow graph (CFG)** | basic blocks / possible jumps | directed, cycles (loops) | every dataflow analysis: liveness, reaching definitions | iterative fixpoint, RPO traversal |
| **Dominator tree** | blocks / immediate dominator | tree, derived from the CFG | SSA placement, natural loops, hoisting | Cooper–Harvey–Kennedy, Lengauer–Tarjan; dominance frontiers |
| **Loop nest tree** | loops / nesting | tree | loop optimizations, tiling | back edges whose target dominates their source |
| **Call graph** | functions / call sites | directed, cycles (recursion) | inlining order, interprocedural analysis | SCCs (Tarjan), bottom-up over the condensation; see [[Strongly Connected Components (SCC)]] |
| **Def-use / SSA graph** | values / uses | directed | CSE/GVN, constant propagation, DCE | hash-consing in topological order |
| **Dataflow DAG** (FX graph, MLIR region, Inductor IR) | ops / tensors | **DAG** | fusion, partitioning, scheduling | topological sort, reachability, critical path |
| **Dependence graph** (in loops) | statements / dependences with distance vectors | directed, cycles carried by loops | vectorization, parallelization, tiling legality | dependence tests (GCD, Banerjee, polyhedral) |
| **Program dependence graph** | statements / data + control dependences | directed | slicing, scheduling across branches | post-dominators |
| **Interference graph** | values / lifetimes overlap | undirected, **general** | register allocation with control flow | Chaitin–Briggs coloring: NP-hard, heuristic, spills |
| ↳ **Chordal interference graph** | same, from **SSA** form | undirected, chordal | SSA register allocation | optimal coloring in polynomial time |
| ↳ **Interval graph** | lifetimes on a **linear** order | undirected, chordal | linear scan; tensor memory planning | greedy by start point (optimal) |
| ↳ **Weighted interval "graph"** | tensor lifetimes **with sizes** | not really a coloring problem anymore | arena / buffer planning | greedy by size (heuristic; NP-hard) |
| **Flow network** | ops / capacity = bytes | directed, source and sink | recompute vs. save (AOTAutograd), partition cut cost | max-flow / min-cut |

## How they connect

- The **directed** graphs (CFG, dataflow DAG, dependence graphs) say **what must happen before what**. Liveness analysis over them gives each value a lifetime.
- The **undirected** graphs (interference → chordal → interval) say **what can't share a resource**.
- Each step down that chain adds structure and makes allocation cheaper:
  - general interference graph: NP-hard coloring
  - SSA form → chordal: optimal in polynomial time
  - a linear schedule → interval graph: an optimal greedy pass

For an ML graph compiler, the **dataflow DAG** is the main structure, and the **interval graph** shows up as soon as you fix a schedule and plan memory. That's why choosing the order (Q1) and planning the arena (Q3) in [[Mock Interview 2 - Graph Algorithms]] are really one problem: the order decides how the lifetime intervals overlap, and that sets peak memory.

---

## Worked example: an interference graph for register allocation

### 1. The code (straight-line, SSA)

```text
1: a = load x
2: b = load y
3: c = a + b
4: d = a * 2
5: e = c + d
6: f = b + e
7: return f
```

### 2. Liveness: what's live just after each instruction

| After | Defines | Live out | Why things die |
| --- | --- | --- | --- |
| 1 | a | {a} | |
| 2 | b | {a, b} | |
| 3 | c | {a, b, c} | ← **peak = 3** |
| 4 | d | {b, c, d} | `a` last used at 4 |
| 5 | e | {b, e} | `c` and `d` last used at 5 |
| 6 | f | {f} | `b` and `e` last used at 6 |

**Rule:** a value *interferes* with everything live at the point it's defined. Those values can't share its register.

### 3. The interference graph

| Defined at | New edges |
| --- | --- |
| 2: b | b–a |
| 3: c | c–a, c–b |
| 4: d | d–b, d–c |
| 5: e | e–b |
| 6: f | none (f is alone) |

```text
      a ─── b ─── e
       \   / \
        \ /   \
         c ─── d          f   (no edges)
```

`{a, b, c}` is a triangle, a clique of 3. That's the peak liveness at instruction 3, so **at least 3 registers** are needed.

### 4. Coloring with k = 3 registers (Chaitin–Briggs simplify/select)

**Simplify:** repeatedly remove a node with fewer than k neighbors and push it on a stack. Such a node is always colorable, whatever its neighbors get.

| Step | Remove | Degrees left |
| --- | --- | --- |
| 1 | f (0) | a 2, b 4, c 3, d 2, e 1 |
| 2 | e (1) | b drops to 3 |
| 3 | a (2) | b 2, c 2 |
| 4 | d (2) | b 1, c 1 |
| 5 | c (1) | b 0 |
| 6 | b (0) | empty |

**Select:** pop in reverse order and give each node the lowest register its already-colored neighbors aren't using.

| Pop | Neighbors already colored | Register |
| --- | --- | --- |
| b | none | **R0** |
| c | b = R0 | **R1** |
| d | b = R0, c = R1 | **R2** |
| a | b = R0, c = R1 | **R2** (same as d: their lifetimes don't overlap) |
| e | b = R0 | **R1** (reuses c's register; c is dead by then) |
| f | none | **R0** (reuses b's register) |

Six values fit in three registers. `a`/`d` share one, `c`/`e` share one, and `b`/`f` share one.

### 5. With only k = 2 registers: spill

The triangle `{a, b, c}` can't be 2-colored, so simplify gets stuck with every remaining node at ≥ 2 neighbors. Pick a **spill candidate** by cost ÷ degree. `b` is the natural pick: it has the most neighbors (4) and the longest lifetime (2 → 6), and it's used only twice.

Spill `b`: store it right after it's loaded, and reload it just before each use. That splits it into two short values:

```text
2:  b1 = load y ; store b1 → stack
3:  c  = a + b1
4:  d  = a * 2
5:  e  = c + d
5': b2 = load stack
6:  f  = b2 + e
```

Now the most values live at any point is 2 (`{a, b1}`, `{a, c}`, `{c, d}`, `{e, b2}`), so 2 registers suffice. The cost is a store and a load. A **spill** is the register-allocation version of the "recompute or offload" choice for tensors.

### 6. Why this example was easy, and when it isn't

This code is straight-line, so every lifetime is one interval and the graph is an **interval graph**. Peak liveness = registers needed, and the greedy pass is optimal. Two things make real register allocation harder:

- **Control flow.** A value can be live on one branch and dead on the other, or live around a loop back edge. Its lifetime becomes a set of intervals with holes, so the graph is a general interference graph, and coloring is NP-hard. Chaitin–Briggs is a heuristic there. Linear scan approximates by filling in the holes, or splits lifetimes at them.
- **Copies (`x = y`).** These add *move edges*. **Coalescing** merges x and y into one node, so they share a register and the copy disappears. Coalescing too eagerly creates high-degree nodes and forces spills, so Briggs and George use conservative tests before merging.
