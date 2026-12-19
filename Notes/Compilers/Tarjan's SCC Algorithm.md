# Tarjan's SCC Algorithm

Find every **strongly connected component** (a maximal set of nodes where each can reach every other) in **one DFS, O(V + E)**. The SCCs come out in **reverse topological order** of the condensation: every SCC is emitted after all the SCCs it points to.

For what compilers do with SCCs (bottom-up inlining, attribute inference, irreducible loops) and a call-graph example, see [[Strongly Connected Components (SCC)]].

Related: [[Kahn's Algorithm]], [[Compiler Graph Types]], [[Dominance Trees and Frontiers]]

## The idea in three parts
1. **DFS numbers nodes in visit order.** `index[v]` = when DFS first reached v.
2. **`low[v]` = the smallest index v's DFS subtree can get back to** using tree edges down and one edge up to a node that's **still on the stack**. If v's subtree can reach something older than v, v is part of a bigger cycle that started earlier.
3. **v is the root of an SCC iff `low[v] == index[v]`**: nothing below v can climb above it. Every node pushed since v that's still on the stack is in v's SCC, so pop them all.

**Why a separate stack (not just the DFS call stack)?** A node stays on Tarjan's stack after its DFS call returns, until its SCC's root pops it. In the example below, C's call returns, but C stays on the stack until A finishes, because C belongs to A's SCC.

## Pseudocode
```text
visit(v):
  index[v] = low[v] = counter++
  push v; onStack[v] = true
  for each edge v → w:
    if w unvisited:      visit(w); low[v] = min(low[v], low[w])    # tree edge
    elif onStack[w]:     low[v] = min(low[v], index[w])            # edge back into the current SCC
    else:                ignore                                     # w is in an already-finished SCC
  if low[v] == index[v]:                                            # v is an SCC root
    pop down to and including v → one SCC

for each node v: if unvisited: visit(v)
```

## Worked example
Edges: A→B, B→C, C→A, B→D, D→E, E→F, F→D, E→G, G→H.

```mermaid
flowchart LR
  subgraph S1["SCC {A, B, C}"]
    A --> B --> C --> A
  end
  subgraph S2["SCC {D, E, F}"]
    D --> E --> F --> D
  end
  subgraph S3["{G}"]
    G
  end
  subgraph S4["{H}"]
    H
  end
  B --> D
  E --> G --> H
```

DFS from A, visiting successors in the order listed. (Trace checked by running the code below.)

| Step | Event | Update | Stack after | SCC emitted |
| --- | --- | --- | --- | --- |
| 1 | visit A | A: index 0, low 0 | A | |
| 2 | visit B | B: 1/1 | A B | |
| 3 | visit C | C: 2/2 | A B C | |
| 4 | C → A: A is **on the stack** | low[C] = min(2, index[A] = 0) = **0** | A B C | |
| 5 | C finishes: low 0 ≠ index 2 → not a root, **stays on stack** | | A B C | |
| 6 | back at B from C | low[B] = min(1, low[C] = 0) = **0** | A B C | |
| 7 | visit D | D: 3/3 | A B C D | |
| 8 | visit E | E: 4/4 | A B C D E | |
| 9 | visit F | F: 5/5 | A B C D E F | |
| 10 | F → D: on stack | low[F] = min(5, 3) = **3** | | |
| 11 | back at E from F | low[E] = min(4, 3) = **3** | | |
| 12 | visit G | G: 6/6 | A B C D E F G | |
| 13 | visit H, no edges: low == index = 7 → root | | A B C D E F G | **#1 {H}** |
| 14 | back at G: low[G] = min(6, 7) = 6 = index → root | | A B C D E F | **#2 {G}** |
| 15 | back at E: low[E] = min(3, 6) = 3 → not a root | | | |
| 16 | back at D: low[D] = min(3, 3) = 3 = index → root, pop down to D | | A B C | **#3 {D, E, F}** |
| 17 | back at B: low[B] = min(0, 3) = 0 → not a root | | | |
| 18 | back at A: low 0 = index 0 → root, pop down to A | | (empty) | **#4 {A, B, C}** |

**Final values:**

| Node | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| low | 0 | 0 | 0 | 3 | 3 | 3 | 6 | 7 |

Nodes in the same SCC end up with the same `low`, equal to their root's index. (That's true here and is a handy check, but the algorithm only relies on the `low == index` test at the root.)

**Emitted order:** {H}, {G}, {D, E, F}, {A, B, C}. Each SCC comes after everything it points to. Collapsing each SCC to one node gives the condensation, always a DAG:

```mermaid
flowchart LR
  ABC["{A,B,C}"] --> DEF["{D,E,F}"] --> G["{G}"] --> H["{H}"]
```

Reverse the emitted order and you have a topological order of the condensation.

## Why ignore edges to finished SCCs?
An edge to a node that's already been popped means "I can reach that SCC," not "it can reach me." Using its index would merge nodes that aren't strongly connected.

```text
X → Y,  X → Z,  Z → Y        (no cycles: three separate SCCs)
```

- DFS: X (0), Y (1). Y has no edges → root, **pop {Y}**.
- Visit Z (2). Edge Z → Y: Y is finished.
  - **Correct (ignore):** low[Z] stays 2 → root, pop {Z}. Then X → root, pop {X}. Three SCCs. ✓
  - **Wrong (use index[Y] = 1):** low[Z] = 1, so Z isn't a root. Back at X, low[X] = min(0, 1) = 0 → X pops **{Z, X}** as one SCC. But Z can't reach X. ✗

That's why the test is `onStack[w]`, not just "visited."

## Edge cases
- **Self-loop (v → v):** v is on the stack, so low[v] = min(low[v], index[v]), no change. v comes out as a **singleton SCC**, and Tarjan doesn't mark it as cyclic. If you care whether a singleton is recursive (a self-recursive function, a one-block loop), check for the self-edge separately.
- **Disconnected graph:** the outer loop restarts DFS from every unvisited node, so every node ends up in exactly one SCC.
- **`index[w]` vs `low[w]` on the on-stack edge:** Tarjan's original uses `index[w]`. Using `low[w]` there still finds the right SCCs, but `low` then no longer means exactly what part 2 above says. Use `index[w]` and you can explain it cleanly.
- **Deep graphs:** recursion depth equals the longest DFS path. A 100,000-node chain overflows Python's (and a small C++) stack: use the iterative version below. LLVM's `scc_iterator` is iterative for this reason.

## Complexity
- **Time O(V + E):** each node is visited once and each edge examined once; each node is pushed and popped once.
- **Space O(V):** index, low, on-stack flag, and the stack.
- **Kosaraju's algorithm** is the common alternative: one DFS for finish order, transpose the graph, then DFS in decreasing finish order. Also O(V + E), but two passes and it needs the reversed edges. Tarjan does it in one pass with no transpose.

## Code (tested)
```python
def tarjan(graph):                      # graph: {node: [successors]}
    index, low = {}, {}
    stack, on_stack = [], set()
    sccs, counter = [], 0

    def visit(v):
        nonlocal counter
        index[v] = low[v] = counter
        counter += 1
        stack.append(v)
        on_stack.add(v)
        for w in graph[v]:
            if w not in index:           # tree edge: recurse
                visit(w)
                low[v] = min(low[v], low[w])
            elif w in on_stack:          # edge back into the current SCC
                low[v] = min(low[v], index[w])
            # else: w is in a finished SCC → ignore
        if low[v] == index[v]:           # v is the root of an SCC
            scc = []
            while True:
                w = stack.pop()
                on_stack.discard(w)
                scc.append(w)
                if w == v:
                    break
            sccs.append(scc)

    for v in graph:
        if v not in index:
            visit(v)
    return sccs


G = {"A": ["B"], "B": ["C", "D"], "C": ["A"], "D": ["E"],
     "E": ["F", "G"], "F": ["D"], "G": ["H"], "H": []}
print(tarjan(G))   # [['H'], ['G'], ['F', 'E', 'D'], ['C', 'B', 'A']]
```

### Iterative version (no recursion limit)
```python
def tarjan_iterative(graph):
    index, low = {}, {}
    stack, on_stack = [], set()
    sccs, counter = [], 0
    for root in graph:
        if root in index:
            continue
        work = [(root, iter(graph[root]))]       # explicit DFS stack: (node, remaining successors)
        index[root] = low[root] = counter; counter += 1
        stack.append(root); on_stack.add(root)
        while work:
            v, succs = work[-1]
            for w in succs:
                if w not in index:
                    index[w] = low[w] = counter; counter += 1
                    stack.append(w); on_stack.add(w)
                    work.append((w, iter(graph[w])))
                    break                        # descend into w; resume v later
                elif w in on_stack:
                    low[v] = min(low[v], index[w])
            else:                                # all successors of v done
                work.pop()
                if work:                         # propagate low to the DFS parent
                    parent = work[-1][0]
                    low[parent] = min(low[parent], low[v])
                if low[v] == index[v]:
                    scc = []
                    while True:
                        w = stack.pop(); on_stack.discard(w); scc.append(w)
                        if w == v:
                            break
                    sccs.append(scc)
    return sccs
```

Both versions were checked on 2,000 random graphs against a brute-force reachability answer, and the emitted order was checked to be reverse topological (every edge points to an SCC emitted earlier or the same one).

## Interview framing
> "Tarjan's does one DFS. Each node gets a visit index and a low-link: the smallest index its subtree can reach through an edge to a node still on the stack. A node whose low equals its own index is the root of an SCC, so I pop the stack down to it. Edges to nodes in finished SCCs are ignored, because reaching an SCC doesn't mean it can reach you. It's O(V + E), and SCCs come out in reverse topological order, which is exactly the callee-first order a bottom-up interprocedural pass wants."
