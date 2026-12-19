# How `torch.cond` captures control flow

`torch.cond` captures **both** branches as subgraphs and keeps the choice between them as one node in the graph, decided at run time. A plain Python `if` can't do that, because Dynamo traces only the one path it actually ran. Both versions below were run with PyTorch 2.14.

Related: [[Self-Attention Compile Guards]], [[compile vs export]], [[Inductor Pattern Matcher]], [[Data Dependence Graph (DDG)]], [[Round 2 Plan]]

## The problem: a plain `if` on a tensor value

```python
return x.sin() if x.sum() > 0 else x.cos() + 1
```

While tracing, `x.sum() > 0` is a symbolic value with no concrete answer, so Dynamo can't pick a branch:
- **`torch.compile`:** a graph break, logged as `Graph Break Reason: Data-dependent branching`. The `if` runs in ordinary Python, with a compiled graph before it and one after.
- **`torch.export`:** an error, `GuardOnDataDependentSymNode: Could not guard on data-dependent expression`. Export doesn't allow graph breaks.

An `if` on a **shape** or a Python value is different. Dynamo picks a branch while tracing and adds a **guard**, so it recompiles if the condition changes. That's the specialization measured in [[Self-Attention Compile Guards]].

## What `torch.cond` does

```python
import torch

class M(torch.nn.Module):
    def forward(self, x):
        def true_fn(x):  return x.sin()
        def false_fn(x): return x.cos() + 1
        return torch.cond(x.sum() > 0, true_fn, false_fn, (x,))

ep = torch.export.export(M(), (torch.randn(3),))
print(ep.graph_module.print_readable(print_output=False))
for x in (torch.ones(3), -torch.ones(3)):          # exercises both branches
    torch.testing.assert_close(ep.module()(x), M()(x))
```

The exported graph:

```python
gt = torch.ops.aten.gt.Scalar(sum_1, 0)                      # the predicate is ordinary data
cond = torch.ops.higher_order.cond(gt, true_graph_0, false_graph_0, (x,))
return (cond[0],)

class true_graph_0:   # sin(x)
class false_graph_0:  # cos(x) + 1
```

1. **It's a higher-order op**, `torch.ops.higher_order.cond`: an operator whose arguments include other graphs.
2. **Dynamo traces each branch function separately** into its own subgraph (`true_graph_0`, `false_graph_0`), stored as child modules of the main graph.
3. **The predicate is just another computed tensor** (`gt`) that flows into the `cond` node. The branch is chosen at run time, so one exported program handles both cases. The test above checks `ones` and `-ones` against eager, and both match.

**Rules the branches must follow:**
- **The same outputs:** the same number, shapes and dtypes. The code after `cond` needs one known type whichever branch runs.
- **Explicit inputs:** they go through `operands`. Branch functions can't mutate their inputs or have side effects.
- **The predicate:** a boolean tensor with one element, or a Python bool or symbolic bool.

`torch.while_loop` is the matching op for loops: a condition subgraph plus a body subgraph.

## What happens after capture
- **Inductor** compiles each subgraph on its own, and the generated wrapper chooses one at run time. Fusion stops at the `cond` boundary.
- **Autograd:** the backward pass is also a `cond`, with the backward of each branch as its subgraphs.
- **MLIR / StableHLO** have the same construct: `scf.if` and `stablehlo.if`/`case`, both region-based ops. Like `cond`, they hold the branch bodies as nested regions instead of turning the branch into unstructured jumps.

## Two ways to handle control flow

| | `torch.cond` | `torch.where(c, a, b)` |
| --- | --- | --- |
| How it works | A real branch: **one** side runs | **Both** sides are computed, then an elementwise select |
| Graph shape | Control flow kept as nested subgraphs | A flat **data dependence graph** |
| Compiler analog | `scf.if`; a branch in machine code | **If-conversion**: AArch64 `csel`, SVE predication |
| Cost | Only the chosen side | Both sides, which is good when they're cheap and enables fusion |
| Per element? | No: one decision for the whole call | Yes: each element can take a different side |

## Interview answer
This was a missed question in the [[Director Interview]]. The csel/DDG answer is the `torch.where` route, which turns a control dependence into a data dependence. `torch.cond` is the other answer: it keeps real control flow, captured as region-structured subgraphs.

> "A Python `if` on a tensor value can't be traced, so `torch.compile` breaks the graph and `torch.export` fails. There are two ways to keep it in the graph. `torch.where` computes both sides and selects per element: that's if-conversion, like `csel`, and it keeps the graph a pure data dependence graph that fuses well. `torch.cond` is a higher-order op that captures each branch as a subgraph and picks one at run time, like `scf.if`. Use `where` when both sides are cheap or the decision differs per element; use `cond` when one side is expensive or the branches differ in structure."
