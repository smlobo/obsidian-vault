# Graph fusion in a custom `torch.compile` backend

Script: `~/repos/pytorch/fx_fusion_pass.py`. Two FX passes run inside a custom backend, on a GPT-2 style block (LayerNorm → Q/K/V → causal SDPA → out proj; LayerNorm → fc → GELU → proj), width 1024, 16 heads, CPU fp32.

```bash
python fx_fusion_pass.py          # prints the FX graph before/after, checks, benchmarks
python fx_fusion_pass.py --quick  # 20 iterations instead of 200
```

Related: [[Self-Attention Compile Guards]], [[TorchDynamo Backends]], [[Ampere AI Compiler]]

## Pass 1: horizontal fusion of linears that share an input (Q/K/V)

```text
before:  q = linear(h, Wq, bq)   k = linear(h, Wk, bk)   v = linear(h, Wv, bv)
after:   qkv = linear(h, cat[Wq,Wk,Wv], cat[bq,bk,bv])          # one [3072 x 1024] GEMM
         q, k, v = split(qkv, [1024, 1024, 1024], dim=-1)
```

- **Matching:** group `torch._C._nn.linear` nodes (that is `F.linear`) by their input node; fuse groups of 2 or more.
- **Legality checks:** every weight and bias is a graph input whose example value is an `nn.Parameter`; all have a bias or none do; all have the same input width. The new linear goes before the first linear of the group, where the input and the new constants already exist and every user of the outputs comes later.
- **Weights:** Dynamo passes parameters to the backend as **placeholders**, and `example_inputs` holds the real tensors. The pass concatenates them **once, at compile time**, and stores the result on the graph module (`register_buffer` + `get_attr`). This is inference-only "freezing": if training updates the weights, the fused copy is stale. Concatenating at run time instead would cost a 12 MB copy per call and wipe out the gain.

## Pass 2: pattern match `linear → gelu`

```text
before:  y = linear(x, W, b);  z = gelu(y)
after:   z = ampere_demo::linear_gelu(x, W, b)
```

- **Legality:** the GELU must be the linear's **only user**. Otherwise the un-activated `y` is still needed, and an in-place GELU would corrupt it.
- The replacement is a `torch.library.custom_op` with a `register_fake` (shape-only) implementation, so Dynamo and Inductor can trace through it. Its body runs the matmul, then GELU in place on the result, which saves one intermediate tensor. **On real hardware this op is where a vendor's fused GEMM + activation kernel would be called.** That's how an accelerator backend takes over a recognized pattern.
- Alternatives to hand matching: `torch.fx.subgraph_rewriter.replace_pattern`, Inductor's `pattern_matcher`, MLIR `RewritePattern` / DRR / PDLL.

## Correctness

Every variant is checked with `torch.testing.assert_close` against eager (rtol/atol 1e-4, fp32), at both shapes. All pass.

## Results (MacBook CPU, 8 threads, median of 200 runs, two separate runs)

**Q/K/V projections alone, eager:**

| Shape | 3 linears | 1 fused linear + split | Speedup |
| --- | ---: | ---: | ---: |
| decode, B=1 T=1 | 0.080 / 0.087 ms | 0.074 / 0.076 ms | 1.07–1.14× |
| prefill, B=1 T=512 | 2.74 / 2.75 ms | 2.08 / 2.13 ms | **1.29–1.31×** |

**Whole block (ms):**

| Shape | eager | passes → eager | inductor | passes → inductor |
| --- | ---: | ---: | ---: | ---: |
| decode T=1 | 0.98 / 0.98 | 1.05 / 1.03 | 1.06 / 1.05 | 1.07 / 1.08 |
| prefill T=512 | 12.4 / 13.0 | 12.3 / 13.6 | 12.7 / 13.2 | 12.9 / 13.9 |

## What the numbers say (the interview story)

1. **The fusion works in isolation:** about 1.3× on the Q/K/V projections at prefill. One `[512×1024] @ [1024×3072]` GEMM uses the cores better and reads the input once instead of three times.
2. **Decode gains little.** At batch 1 the GEMMs are matrix-vector products bound by memory bandwidth. Fusing doesn't reduce the bytes of weights read (still 3 × 4 MB); it only saves dispatch overhead. See [[LLM Decode Arithmetic]].
3. **The end-to-end block shows no clear gain.** Amdahl: Q/K/V is about 2.7 ms of a 12.5 ms block, so the best case is about 0.65 ms (5%), and laptop run-to-run noise is about the same size. *Measure the op alone, then end to end, and know the noise floor before claiming a win.*
4. **I checked one suspected cause:** the split leaves Q/K/V as strided views (stride 3072 instead of 1024). SDPA ran at the same speed on strided and contiguous inputs (1.53 vs 1.54 ms), so layout wasn't the problem here. Layout changes from fusion are still worth checking on other hardware.
5. **Custom op vs Inductor:** a custom op is opaque to Inductor, so Inductor can no longer fuse its own epilogue into that matmul. That's the trade-off when a vendor backend claims a pattern: you replace the generic compiler's fusion with your own kernel, which has to be better.
6. Inductor has its own inference "freezing" mode (`torch._inductor.config.freezing = True`) that turns parameters into constants so passes like this can fold them. I haven't checked which fusions it applies on CPU.

## Problems I hit (useful debugging stories)

- **`AssertionError: _fused_linear_0_weight not found in param_name_to_source`.** Inductor reads Dynamo's metadata listing the original parameters, and the new fused constants aren't in it. Fix: hand Inductor a fresh `torch.fx.GraphModule(gm, gm.graph)`, which carries the new buffers but not the stale metadata.
- **`CppCompileError: ... precompiled header ... has been modified`.** A stale precompiled header in Inductor's temp folder (`$TMPDIR/torchinductor_<user>/precompiled_headers`), unrelated to this code. Workaround: run with `TMPDIR` pointed at a fresh folder. Deleting that `precompiled_headers` folder should also fix it.
