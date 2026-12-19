# Strongly Connected Components (SCC): call graphs, inlining, interprocedural optimization

An SCC is a maximal set of nodes where every node can reach every other. In a call graph, an SCC is a group of **mutually recursive functions**. A single function is its own SCC, and it's recursive only if it has a self-edge.

Collapsing each SCC to one node gives the **condensation**, which is always a **DAG**. A cyclic call graph becomes a DAG of recursion groups, so you can walk it bottom-up (callees first) or top-down (callers first) and handle recursion only inside each SCC.

Related: [[Compiler Graph Types]], [[Tarjan's SCC Algorithm]], [[Kahn's Algorithm]], [[Dominance Trees and Frontiers]], [[LLVM Analysis Passes]], [[LLVM Optimization Passes]], [[Mock Interview 2 - Graph Algorithms]]

## Tarjan's algorithm: one DFS, O(V + E)
Each node gets:
- `index`: the order in which DFS first reached it
- `low`: the smallest index reachable from its DFS subtree through at most one back edge to a node **still on the stack**

```text
visit(v):
  v.index = v.low = counter++ ; push v ; v.onStack = true
  for each callee w of v:
    if w unvisited:   visit(w); v.low = min(v.low, w.low)
    elif w.onStack:   v.low = min(v.low, w.index)     # back edge into the current SCC
    # else: w is in an already-finished SCC → ignore
  if v.low == v.index:                                  # v is the root of an SCC
    pop nodes down to and including v → one SCC
```

**Key property:** SCCs come out in **reverse topological order** of the condensation. In a call graph that's callees first, the bottom-up order inlining wants.

**Kosaraju** is the alternative: DFS for finish order, transpose the graph, DFS in decreasing finish order. Also O(V + E), but two passes and it needs the reversed graph.

## Worked example
```text
main       → parse, run
parse      → lex, parse_expr
parse_expr → parse_term, lex
parse_term → parse_expr, lex        (mutual recursion with parse_expr)
run        → eval
eval       → eval, log              (self-recursion)
lex, log   → (no calls)
```

```text
            main
           /    \
       parse    run
       /   \       \
     lex  parse_expr  eval ⟲
       ↖   ⇅          |
         parse_term   log
```

DFS from `main`, visiting edges in the order listed:

| Step | Event | index/low | Stack after | SCC emitted |
| --- | --- | --- | --- | --- |
| 1 | visit main | main 0/0 | main | |
| 2 | visit parse | parse 1/1 | main parse | |
| 3 | visit lex, which calls nothing; low == index | lex 2/2 | main parse | **#1 {lex}** |
| 4 | visit parse_expr | 3/3 | main parse parse_expr | |
| 5 | visit parse_term | 4/4 | … parse_expr parse_term | |
| 6 | parse_term → parse_expr: on stack, so low = min(4, 3) | parse_term 4/**3** | | |
| 7 | parse_term → lex: finished SCC, ignore. Return; low 3 ≠ 4, so not a root | | | |
| 8 | parse_expr: low = min(3, 3); low == index, so pop down to parse_expr | parse_expr 3/3 | main parse | **#2 {parse_expr, parse_term}** |
| 9 | parse: low == index | parse 1/1 | main | **#3 {parse}** |
| 10 | visit run, then eval | run 5/5, eval 6/6 | main run eval | |
| 11 | eval → eval: on stack, low unchanged, **but note the self-edge** | | | |
| 12 | visit log, a leaf | log 7/7 | main run eval | **#4 {log}** |
| 13 | eval: low == index | | main run | **#5 {eval}** (recursive) |
| 14 | run, then main | | (empty) | **#6 {run}**, **#7 {main}** |

**Emitted order:** `lex → {parse_expr, parse_term} → parse → log → eval → run → main`. Every SCC comes after every SCC it calls: bottom-up.

Condensation (a DAG):
```text
main → parse → {parse_expr, parse_term} → lex
main → run → eval⟲ → log
```

**Gotcha:** a singleton SCC is recursive only if it has a self-edge (`eval`). Check for it explicitly; Tarjan doesn't flag it.

## Uses

### 1. Inlining, bottom-up (LLVM's CGSCC pass manager)
LLVM runs the inliner, plus function passes in the same pipeline, **one SCC at a time in Tarjan order**.
- **Callees are already optimized when you decide.** When the inliner considers `parse` calling `parse_expr`, `lex` has already been simplified and inlined where profitable. The cost model sees the callee's *post-optimization* size. Top-down inlining would judge callees before cleaning them up.
- **Recursion is bounded inside an SCC.** Inlining `parse_term` into `parse_expr` exposes another call to `parse_expr`, which would never end. Inliners refuse to inline a function into itself and keep an **inline history** so a call created by inlining isn't inlined again along the same cycle. `eval`'s self-call is never fully inlined; at best tail-recursion elimination turns it into a loop.
- **The graph changes as you go.** Inlining `lex` into `parse_term` removes the `parse_term → lex` edge. Deleting the last call inside a cycle can **split an SCC**. LLVM's lazy call graph updates SCCs incrementally and revisits the new, smaller ones. MLIR's inliner also walks its `CallGraph` in SCC order.

### 2. Inferring function attributes bottom-up (LLVM `FunctionAttrs`)
`readnone`/`readonly`, `nounwind`, `nofree` and `norecurse` depend on what the callees do.
- **Singleton SCCs:** look at the body plus the callees' already-computed attributes. If `log` writes to a file, it isn't `readonly`, so neither is `eval`.
- **Multi-node SCCs use an optimistic fixpoint.** Assume all members have the attribute, check every body, and if any member violates it, drop it for the whole SCC. `parse_expr` and `parse_term` can both be `readonly` even though each calls the other.
- **`norecurse`** falls straight out: a singleton SCC with no self-edge. Here that's `lex`, `log`, `parse`, `run` and `main`, but not `eval`, `parse_expr` or `parse_term`. It enables other optimizations, e.g. turning a global into a local in a function that can't re-enter itself.

### 3. Other interprocedural analyses
- **Bottom-up summaries:** which globals or memory a function reads and writes, what escapes, which arguments it captures (GlobalsModRef, argument attributes). Compute each SCC once its callees are done; iterate to a fixpoint inside cycles.
- **Top-down passes use the reverse order (callers first):** propagate constant arguments from call sites into callees (IPSCCP, function specialization), dead-argument elimination, and calling context for context-sensitive analysis.
- **Stack-depth analysis:** max stack = longest path over the condensation weighted by frame size. Any recursive SCC means unbounded depth, which embedded and GPU compilers often must reject. GPUs historically disallowed recursion for this reason.
- **Indirect calls make the graph conservative.** A call through a function pointer or virtual method adds an edge to an "external/unknown" node, which can merge SCCs and weaken every result above. Devirtualization removes those edges.

## SCCs on the CFG: irreducible loops

### Why dominators aren't enough
Loops are normally found with **dominance**. A **back edge** is `n → h` where `h` dominates `n`. The **natural loop** is `h` plus every node that reaches `n` without passing through `h`, and `h` is the single **header**. LLVM's `LoopInfo` and loop optimizations (LICM, unrolling, vectorization) rely on that one entry: the preheader, hoisting, and induction variables are all defined relative to it.

A CFG is **reducible** if every cycle has such a header. `if`/`while`/`for`/`break`/`continue` always produce reducible CFGs. An **irreducible** loop is a cycle with **more than one entry**, so no block dominates the rest, and the dominator-based definition **doesn't see it at all.**

### Smallest example
```text
       entry
       /   \
      v     v
      A ⇄  B          entry → A, entry → B, A → B, B → A
       \   /           A → exit, B → exit
        exit
```

```c
if (c) goto A; else goto B;
A: ...; if (x) goto B; else goto exit;
B: ...; if (y) goto A; else goto exit;
```

- `idom(A) = entry`, `idom(B) = entry`. Neither dominates the other.
- `B → A` isn't a back edge (A doesn't dominate B), and neither is `A → B`.
- **Natural-loop detection finds no loop.** Loop optimizations would treat A and B as straight-line code.

### Detecting it with SCCs
A loop, reducible or not, is a cycle, and the maximal set of blocks that cycle together is an **SCC** of the CFG. SCCs ignore dominance, so they find every loop.
1. Compute the CFG's SCCs (Tarjan, O(V + E)).
2. For each nontrivial SCC (more than one block, or a self-edge), find its **entries**: blocks with a predecessor *outside* the SCC.
3. **One entry that dominates the SCC ⇒ reducible** (that's the header). **More than one entry ⇒ irreducible.**

In the example, SCC = {A, B}, entries = {A, B} ⇒ irreducible.

**Nested loops (loop-nesting forest, Havlak / Ramalingam):**
1. Find the SCCs of the region.
2. Pick each SCC's header or headers (for an irreducible SCC, all of its entries).
3. Remove the edges inside the SCC that go back to those headers, breaking the outer cycle.
4. Find SCCs again *inside* it. Whatever still cycles is an inner loop.

LLVM's **`CycleInfo`** (`GenericCycleInfo`) is built this way and reports *all* cycles, irreducible included. The older `LoopInfo` reports only natural loops. GPU uniformity analysis uses `CycleInfo` for this reason.

### What compilers do with one
1. **Leave it alone.** Most loop optimizations skip irreducible regions: correct but slower code.
2. **Node splitting.** Duplicate blocks until each cycle has one entry. Copy B as B′ for the path entry → B, and the cycle A ⇄ B has the single entry A. Simple, but **exponential** in the worst case.
3. **Dispatcher block** (LLVM's `FixIrreducible`). Route every entry edge to a new header `H` that carries a selector variable:
   ```text
   entry → H (sel = A or B)
   H: switch sel → A | B
   A → H (sel = B)    B → H (sel = A)
   ```
   H now dominates the cycle, so it's a natural loop. Costs one extra branch per iteration, no code explosion.

**Why accelerator and GPU backends care:** structured control flow is **required** there.
- GPU SIMT reconvergence and AMDGPU's structurizer need reducible CFGs; AMDGPU runs `FixIrreducible`.
- WebAssembly only has structured `block`/`loop`, so its backend makes the CFG reducible first.
- MLIR's `scf` dialect (`scf.for`, `scf.while`) only expresses structured loops. Raising `cf` to `scf`, or lifting to `affine`, fails on irreducible regions until they're fixed.

**Where they come from:** `goto`, `switch`-based state machines, computed-goto interpreters, coroutine lowering, and sometimes the optimizer itself (jump threading).

### Same tool, two graphs
| Graph | An SCC is… | What SCCs give you |
| --- | --- | --- |
| Call graph | mutually recursive functions | a bottom-up (callee-first) order over the condensation |
| CFG | a loop | every cycle, with its entry count telling reducible from irreducible |

In both cases SCCs find cycles that the "nice" structure (callee-first order, dominators) can't express on its own.

## Interview framing
- "Natural loops come from dominators and miss cycles with multiple entries. SCCs find every cycle; an SCC with more than one entry is irreducible. You either skip it, split nodes, or add a dispatcher header (`FixIrreducible`) so structured backends like GPUs, Wasm, or MLIR `scf` can handle it."
- "SCCs turn a cyclic call graph into a DAG of recursion groups. Tarjan gives them in one O(V + E) DFS, already in callee-first order."
- "Bottom-up inlining and attribute inference walk that order, so callee information is final before callers use it. Inside an SCC you need a fixpoint, and inlining has to be bounded."
- **When not to reach for SCCs (Mock 1 Q8):** SCCs matter for call graphs and for CFGs with irreducible loops. A tensor dataflow graph from FX or Inductor is already a DAG, where every SCC is a single node. For fusion you need union-find and reachability, not SCCs.
