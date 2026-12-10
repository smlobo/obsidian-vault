# LLM decode arithmetic

Script: `~/repos/pytorch/decode_arithmetic.py`. It reads `config.json` for the three models in my Hugging Face cache, derives the parameter count, **checks it against the safetensors checkpoint** (all three match exactly), and prints bytes per decode step, KV-cache size, arithmetic intensity, and the tokens/s ceiling at a given memory bandwidth.

```bash
python decode_arithmetic.py                               # 2048-token context, batch 1/8/32
python decode_arithmetic.py --context 4096 --bw "M-series Mac=100"
```

Related: [[Fusion Pass]], [[Ampere AI Compiler]], [[Attention]]

## The one rule

Decode generates one token per sequence per step, and every step has to read **every weight once**. At batch 1 that's a matrix-vector product: about 2 FLOPs per weight and 2 bytes per weight in bf16, so about **1 FLOP/byte**. CPUs and accelerators can do tens to hundreds of FLOPs per byte of DRAM bandwidth, so decode is **memory-bandwidth bound**:

$$\text{tokens/s} \le \frac{\text{bandwidth}}{\text{bytes read per step}}$$

Prefill is the opposite: T prompt tokens reuse each weight T times, so intensity is about T FLOP/byte (2048 for a 2k prompt). It's **compute bound**.

## Qwen3-0.6B-Base, worked through

| Item | Value |
| --- | --- |
| Shape | 28 layers, width 1024, 16 Q heads / **8 KV heads** (GQA), head_dim 128, FFN 3072, vocab 151,936, tied embeddings |
| Params | 596.0M = 28 × 15.73M (layers) + 155.6M (embedding, shared with the output layer) |
| Weights read per step | 596M params (all layers + the vocab × width output matrix; the input embedding is a 1-row gather) |
| Weight bytes | bf16 **1.19 GB**, int8 0.60 GB, int4 0.30 GB |
| KV cache per token | 2 (K,V) × 28 layers × 8 KV heads × 128 × 2 bytes = **112 KiB** |
| KV cache at 2048 tokens | **0.235 GB per sequence** |
| Bytes per step, batch 1, bf16 | 1.19 + 0.235 = 1.43 GB → 1.2 FLOP/byte |

Ceilings (theoretical peak bandwidth = channels × MT/s × 8 bytes; **check the spec sheets**, and real kernels reach maybe 60–80% of it):

| Weights | Batch | Altra 8×DDR4-3200 (205 GB/s) | AmpereOne 8×DDR5-4800 (307 GB/s) | AmpereOne M 12×DDR5-5600 (538 GB/s) |
| --- | ---: | ---: | ---: | ---: |
| bf16 | 1 | 144 tok/s | 215 | 377 |
| bf16 | 8 | 533 | 800 | 1400 |
| bf16 | 32 | 753 | 1129 | 1975 |
| int4 | 1 | 384 | 576 | 1009 |
| int4 | 32 | 839 | 1258 | 2202 |

## What to take away

1. **Quantization is a bandwidth play.** bf16 → int4 at batch 1 is about 2.7× here, not 4×, because the bf16 KV cache (0.235 GB) isn't quantized. That's why the dequant step has to be fused into the GEMM: dequantizing into a full bf16 copy in memory would give the savings back.
2. **Batching amortizes weights.** All sequences in a batch share one read of the weights, so total tokens/s rises: 144 → 753 from batch 1 → 32 (bf16, Altra). This is why vLLM batches continuously.
3. **At large batch and context, the KV cache dominates.** At batch 32 × 2k tokens Qwen3 reads 7.5 GB of KV cache vs 1.2 GB of weights. This motivates GQA (Qwen3 has 8 KV heads for 16 Q heads, halving the cache), KV-cache quantization, and PagedAttention for allocating it.
4. **Small models are dominated by the vocabulary.** Qwen3's output projection (151,936 × 1024 = 156M) is 26% of the bytes read per token. Falcon3-1B doesn't tie its embeddings, so the input embedding (268M) is stored but barely read: 1.67B params on disk, 1.40B read per token.
5. **GPT-2 (124M)** has no GQA (12 KV heads = 12 Q heads), so 36 KiB/token of KV cache for a tiny model. Its maximum context is 1024, so the 2k numbers are hypothetical.

## Falcon3-1B-Base (for comparison)

18 layers, width 2048, 8 Q / 4 KV heads, head_dim 256, FFN 8192, untied vocab 131,072. 1.40B params read per step (2.80 GB bf16), KV 72 KiB/token (0.151 GB at 2k). bf16 batch 1: 69 / 104 / 182 tok/s on the three bandwidths above.

## Gotcha I hit

Old GPT-2 checkpoints also store each layer's causal mask as `h.N.attn.bias` (1×1×1024×1024), which adds 12.6M "parameters" that aren't weights. My first filter matched names ending in `attn.bias`, which also dropped the real Q/K/V bias `c_attn.bias`. Match whole name parts, not suffixes.
