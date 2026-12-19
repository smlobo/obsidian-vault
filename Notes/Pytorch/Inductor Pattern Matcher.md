# Inductor Pattern Matcher

The pattern matcher belongs to **Inductor**, not Dynamo. Dynamo only captures the graph. The pattern matcher (`torch/_inductor/pattern_matcher.py`) runs later, on the ATen graph Inductor receives. It's what turned the hand-written attention into one flash-attention call in my benchmark: **82 ms → 20 ms on CPU** (see [[PyTorch Experiments]]). Details below were checked against the installed PyTorch 2.14 source.

Related: [[Fusion Pass]], [[Online Softmax and FlashAttention]], [[Attention Graph]], [[PyTorch Execution Branches]], [[Compiler Graph Types]]

## 1. Patterns are written as ordinary Python functions
Each rewrite is a pair: a **search** function and a **replacement** function. This is pattern 1 of about 20 in `fx_passes/fuse_attention.py`:

```python
def _sfdp_pattern_1(query, key, value, inv_scale):
    return (torch.matmul(query, key.transpose(-2, -1))
            .div(inv_scale).softmax(dim=-1).matmul(value))

def _sfdp_replacement_1(query, key, value, inv_scale):
    counters["inductor"]["fuse_attention"] += 1
    return _scaled_dot_product_attention(query, key, value,
        attn_mask=None, dropout_p=0.0, is_causal=False, scale=1.0 / inv_scale)
```

The other patterns cover variants: multiply instead of divide, with or without a mask, dropout, and different transpose positions. Each variant needs its own pattern because the matching is structural (section 3).

## 2. Registration traces each search function into a pattern graph
`register_replacement(search_fn, replace_fn, example_inputs, trace_fn, pass_dict, extra_check)`:
- **Traces** the search function with example inputs, through the same decompositions Inductor uses. The pattern then has the same Core ATen form as the real graph: `matmul` becomes `expand → view → bmm → view`, as in [[Attention Graph]]. Otherwise it would never match.
- **Converts** the traced graph into a tree of matcher objects: `CallFunction(aten.bmm, Arg(), Arg())`, `KeywordArg("query")`, `Ignored()`, and so on.
- **Files** it under the op of the pattern's **last node**, e.g. `("call_function", aten.bmm)`. The registry is a `PatternMatcherPass`, a dict from `(op, target)` to a list of patterns.

Building these graphs costs time, so the attention patterns are **pre-traced and stored** (`fx_passes/serialized_patterns/`) and loaded lazily the first time a graph is compiled (`_sfdp_init`).

## 3. Matching starts from the end of each pattern
`PatternMatcherPass.apply(graph)`:
1. Finds every node in the graph whose `(op, target)` is a registered pattern's last node, for example every `bmm`. It visits them **in reverse order**, so it starts from the outputs and works up.
2. For each candidate it calls `pattern.match(node)`, which walks **backward through the node's inputs**, comparing each matcher with the graph node there: same op, the right arguments, and the same value wherever a named argument (like `query`) appears twice.
3. **Rejects a match** if:
   - **An intermediate node is used outside the pattern.** If the softmax output were also used elsewhere, replacing the subgraph would not remove it, and the compute would be duplicated.
   - **It crosses a mutation boundary** (in-place ops) or a stream boundary.
   - **`extra_check` fails.** Typical checks are on dtypes, shapes, devices, or that the scale is a constant.
4. **Replaces** the match: it traces the replacement function on the matched inputs, inserts the new nodes, rewires the users of the pattern's last node, and erases the now-dead nodes.

This is the tree/DAG-covering problem in miniature. Matching is a cheap, greedy, structural walk from each root, which is why near-identical variants each need their own pattern.

## 4. When it runs
Inductor applies groups of patterns at three stages:

| Stage | Graph | Examples |
| --- | --- | --- |
| `pre_grad` | Dynamo's graph of torch-level calls | batching similar ops together, split/cat cleanup |
| `joint_graph` | ATen graph after AOTAutograd, forward and backward together | **attention (`fuse_attention`)**, constant folding, removing no-op views |
| `post_grad` | Functionalized ATen graph, just before Inductor lowers it | `mm` + bias add → `addmm`, padding matmuls, CPU-specific (mkldnn) fusions, quantization patterns |

## 5. Checking whether it fired

```python
from torch._dynamo.utils import counters
print(counters["inductor"]["fuse_attention"])  # > 0 means the SDPA rewrite happened
```

- Turn it off with `torch._inductor.config.pattern_matcher = False`. That's how the "no pattern matcher" benchmark was run.
- In the generated code (`TORCH_LOGS="output_code"`), the difference is:
  - without it: `cpp_fused__softmax_div_view_0` plus two `bmm`s
  - with it: one `_scaled_dot_product_flash_attention_for_cpu`

## Interview framing
> "Inductor's pattern matcher is a declarative rewrite system. Patterns are Python functions traced into FX graphs and indexed by their last op. Matching walks backward from candidate nodes, with legality checks for single use, mutation boundaries, and constraints like dtype. Replacements are traced the same way. It's the PyTorch equivalent of MLIR's rewrite patterns. The big lesson is that decomposition before matching means patterns must match the *decomposed* form. That's why there are about 20 attention variants."

For my own rewrites, the simpler tool is `torch.fx.subgraph_rewriter.replace_pattern(gm, pattern_fn, replacement_fn)`. It does the same idea in one call, without the indexing and legality machinery.
