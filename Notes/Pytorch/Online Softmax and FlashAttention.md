# Online softmax and FlashAttention (whiteboard version)

Script: `~/repos/pytorch/online_softmax_attention.py`. It checks chunked softmax against `torch.softmax` and tiled attention against `F.scaled_dot_product_attention` (causal and non-causal, square and 4 queries × 512 keys, float64). All pass.

Related: [[Attention]], [[Causal Attention]], [[LLM Decode Arithmetic]]

## The problem

`softmax(QKᵀ/√d) V` written naively builds the `[T, T]` scores matrix, writes it to memory, reads it back for softmax, writes the probabilities, and reads them again for `@ V`. Memory traffic grows as T². Softmax looks like it needs the whole row first (the max and the sum) before any output can be produced. Online softmax removes that requirement.

## Step 1: safe softmax

$$\text{softmax}(x)_i = \frac{e^{x_i - m}}{\sum_j e^{x_j - m}}, \qquad m = \max_j x_j$$

Subtracting `m` doesn't change the result (it cancels) but keeps `exp` from overflowing. Naively that's 3 passes: max, sum, divide.

## Step 2: online softmax (one pass for max and sum)

Keep two numbers while reading x in chunks:
- `m` = the largest value seen so far
- `l` = Σ exp(x_j − m) over everything seen so far

When a new chunk arrives with a larger max `m'`:

$$l' = l \cdot e^{m - m'} + \sum_{j \in \text{chunk}} e^{x_j - m'}$$

**The key line to derive:** each old term was `exp(x_j − m)` but should be `exp(x_j − m')`, and `exp(x_j − m') = exp(x_j − m) · exp(m − m')`. So one multiplication by `exp(m − m')` corrects the whole old sum. If the max doesn't change, the factor is 1.

## Step 3: fold in `@ V` (FlashAttention forward)

Attention doesn't need the probabilities themselves, only `Σ_j p_j v_j`. So keep, per query row:
- `m`: running max of the scores
- `l`: running sum of exp(score − m)
- `acc`: running Σ exp(score − m) · v_j, the **unnormalized output**

For each key/value block (a tile `S = q_blk k_blkᵀ / √d` of size `[Bq, Bk]`):

```text
m_new = max(m, rowmax(S))
P     = exp(S - m_new)                    # [Bq, Bk] tile, never the full row
c     = exp(m - m_new)                    # correction for the old state
l     = l * c + rowsum(P)
acc   = acc * c + P @ V_blk
m     = m_new
```

and at the end `out = acc / l`. `acc` gets the same correction as `l` because every term in it was weighted by the same `exp(score − m)`.

## Why it matters (the compiler view)

- **Memory:** the largest intermediate is one `[Bq, Bk]` tile. In my script, 64×64 = 4,096 elements vs 262,144 for the full 512×512 matrix (64× smaller). On a GPU or accelerator the tile lives in on-chip SRAM/shared memory, and **the scores never touch DRAM**.
- **It's a fusion:** matmul + scale + mask + softmax + matmul become one kernel. A graph compiler can't get this from generic elementwise fusion. The algorithm has to be rewritten using the rescaling trick, which is why attention is usually a dedicated op (SDPA) or a pattern a backend recognizes and replaces.
- **Causal masking skips work:** tiles entirely above the diagonal are skipped, not just masked. In my script, 28 of 64 tiles were skipped at T=512 with 64×64 tiles. Tiles that cross the diagonal are masked with −inf before the exp.
- **Exact, not approximate:** results match SDPA in float64. The order of floating-point operations differs, so in fp16/bf16 the results differ slightly from the naive version.
- **Decode:** with one query, the work is a loop over KV-cache blocks. FlashDecoding splits that loop across cores and merges the partial `(m, l, acc)` triples with the same correction formula. The merge is associative, which is what makes the parallel split possible.

## The backward pass (one line)

FlashAttention doesn't store P for the backward pass. It stores only `m` and `l` per row (the "logsumexp") and recomputes the P tiles during backward: more FLOPs, much less memory traffic. Recompute-vs-store is the same trade-off as activation checkpointing and AOTAutograd's min-cut partitioner.
