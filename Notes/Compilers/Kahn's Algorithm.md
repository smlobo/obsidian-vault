# Kahn's Algorithm: topological sort and cycle detection

Repeatedly remove nodes with no remaining inputs. If you get stuck before removing every node, what's left is in or behind a cycle.

Related: [[Data Dependence Graph (DDG)]], [[Dominance Trees and Frontiers]], [[Mock Interview 2 - Graph Algorithms]]

## Algorithm
1. Compute each node's **in-degree**: how many edges point into it.
2. Put every node with in-degree 0 into a **ready** queue. Their inputs are all available.
3. Repeatedly pop a node, append it to the order, and decrement the in-degree of each consumer. A consumer that reaches 0 becomes ready.
4. At the end: **order holds all N nodes ⇒ DAG**. **Fewer ⇒ cycle.**

## Example 1: a DAG
An attention-like graph:

```text
x → q ─┐
x → k ─┴→ s → p
```

Edges: x→q, x→k, q→s, k→s, s→p.

| Step | Ready queue | Pop | In-degrees after the pop | Order |
| --- | --- | --- | --- | --- |
| start | [x] | | x0 q1 k1 s2 p1 | |
| 1 | [x] | x | q**0** k**0** s2 p1 → push q, k | x |
| 2 | [q, k] | q | s**1** | x q |
| 3 | [k] | k | s**0** → push s | x q k |
| 4 | [s] | s | p**0** → push p | x q k s |
| 5 | [p] | p | | x q k s p |

5 of 5 emitted ⇒ DAG. `x q k s p` is a valid execution order.

At step 2 both `q` and `k` were ready; either choice is valid. **That freedom is where a compiler plugs in a heuristic:** make the ready queue a priority queue keyed on memory, critical path, or locality.

## Example 2: add a cycle
Add **s → k**, the kind of edge an illegal fusion or a buggy rewrite produces. Now `k` depends on `s`, which depends on `k`.

| Step | Ready queue | Pop | In-degrees after the pop | Order |
| --- | --- | --- | --- | --- |
| start | [x] | | x0 q1 **k2** s2 p1 | |
| 1 | [x] | x | q**0**, k**1** → push q only | x |
| 2 | [q] | q | s**1** | x q |
| 3 | [] | | **stuck** | x q |

2 of 5 emitted ⇒ cycle. `k` waits on `s` and `s` waits on `k`, so neither reaches in-degree 0.

- Leftover nodes `{k, s, p}` contain the cycle k ⇄ s.
- `p` isn't in the cycle; it's **blocked behind** it.
- To report the exact cycle, run a DFS restricted to the leftover nodes.

## Code
```python
from collections import deque

def kahn(nodes, edges):                 # edges: list of (u, v) meaning u → v
    succ = {n: [] for n in nodes}
    indeg = {n: 0 for n in nodes}
    for u, v in edges:
        succ[u].append(v)
        indeg[v] += 1

    ready = deque(n for n in nodes if indeg[n] == 0)
    order = []
    while ready:
        u = ready.popleft()
        order.append(u)
        for v in succ[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                ready.append(v)

    has_cycle = len(order) < len(nodes)
    return order, has_cycle

nodes = ["x", "q", "k", "s", "p"]
dag   = [("x","q"), ("x","k"), ("q","s"), ("k","s"), ("s","p")]
print(kahn(nodes, dag))                 # (['x','q','k','s','p'], False)
print(kahn(nodes, dag + [("s","k")]))   # (['x','q'], True)
```

## Cost
**O(N + E).** Each node is pushed and popped once; each edge is decremented once.

## Kahn's vs. three-color DFS

| | Kahn's | Three-color DFS |
| --- | --- | --- |
| Complexity | O(N + E) | O(N + E) |
| Cycle detection | Emitted fewer than N nodes | Back edge to a grey (in-progress) node |
| Reports the cycle | No, only the leftover set (cycle + nodes behind it) | Yes, directly from the back edge |
| Topological order | The emitted order | Reverse postorder |
| Scheduling hook | **The ready set**: pick by priority | Order is fixed by the traversal |
| Deep graphs | Iterative by nature | Recursive version can hit the recursion limit; use an explicit stack |

Compiler schedulers (e.g. list scheduling on a DDG, Inductor-style op ordering) tend to be built on Kahn's because of the ready set.
