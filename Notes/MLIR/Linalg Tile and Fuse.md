# `linalg.generic` and tile-and-fuse

Example: `~/repos/pytorch/mlir/linalg_tile_fuse.mlir`. Output: `mlir/linalg_tile_fuse.out.mlir`. Runs with Homebrew `mlir-opt` (LLVM 23.1.1):

```bash
mlir-opt mlir/linalg_tile_fuse.mlir --transform-interpreter --canonicalize --cse
```

Related: [[Tensor Dialects]] (the `affine` section), [[Fusion Pass]], [[Online Softmax and FlashAttention]]

## `linalg.generic` in one paragraph

A `linalg.generic` describes a loop nest without writing loops:
- **`indexing_maps`:** one affine map per operand, saying which element that operand contributes at iteration point `(i, j, ...)`.
- **`iterator_types`:** each loop is `parallel` (iterations are independent) or `reduction` (accumulates into the output).
- **A body region:** the scalar computation for one point.

Every named op (`matmul`, `conv`, elementwise ops) is a generic with specific maps. That's why one tiling and fusion implementation works for all of them.

`linalg.matmul` after `--linalg-generalize-named-ops`:

```mlir
// (i, j, k):  X[i,k] * W[k,j] accumulated into Y[i,j]
indexing_maps = [(i,j,k) -> (i,k), (i,j,k) -> (k,j), (i,j,k) -> (i,j)]
iterator_types = ["parallel", "parallel", "reduction"]
^bb0(%x: f32, %w: f32, %y: f32):
  %p = arith.mulf %x, %w : f32
  %s = arith.addf %y, %p : f32
  linalg.yield %s : f32
```

The bias + ReLU in my example:

```mlir
indexing_maps = [(i,j) -> (i,j), (i,j) -> (j), (i,j) -> (i,j)]   // bias broadcast over rows
iterator_types = ["parallel", "parallel"]
body: addf, then maximumf with 0
```

## The example: `Y = relu(X @ W + b)` (the linear → activation pattern)

X 128×256, W 256×512, b 512. Before: `linalg.fill` (zero) → `linalg.matmul` → `linalg.generic` (bias + ReLU), each over the whole 128×512 tensor.

**Schedule (transform dialect, kept separate from the computation):**
1. `tile_using_forall` the **consumer** (bias + ReLU) with tile sizes `[32, 64]` → an `scf.forall` over 4 × 8 tiles.
2. `fuse_into_containing_op` the **producer** matmul into that loop, then the `fill` that zeroes its accumulator.

**After** (abridged from the real output):

```mlir
scf.forall (%i, %j) in (4, 8) shared_outs(%out = %empty) {
  %X_t = tensor.extract_slice %X[%i*32, 0]  [32, 256]   // rows of X this tile needs
  %W_t = tensor.extract_slice %W[0, %j*64]  [256, 64]   // columns of W
  %acc = linalg.fill 0 -> tensor<32x64xf32>
  %mm  = linalg.matmul ins(%X_t, %W_t) outs(%acc)       // 32x64 slice of X@W
  %b_t = tensor.extract_slice %b[%j*64] [64]
  %y   = linalg.generic (bias + relu) ins(%mm, %b_t)    // applied immediately
  parallel_insert_slice %y into %out[%i*32, %j*64] [32, 64]
}
```

## What to say about it

- **Fusion is driven by the consumer's tiles.** Tile the last op, then ask each producer "compute only the slice this tile needs" (the slice is derived from the indexing maps). It's the same idea as epilogue fusion in Inductor or [[Fusion Pass]], expressed structurally rather than by matching names.
- **The 128×512 matmul result never exists as a whole.** Each tile's 32×64 result stays local, which after bufferization means registers or on-chip memory: the same goal as FlashAttention's tiles.
- **Tile sizes are the hardware knob:** they're chosen to fit the cache, SRAM, or matrix-unit shape. On an accelerator this is where the matrix engine's native tile size (e.g. 16×16, or Ampere's "tiled by 16 rows" Q8R16 layout) would show up.
- **The reduction dimension (k = 256) wasn't tiled.** Tiling it too (e.g. `[32, 64, 64]` with `tile_using_for` on the matmul) adds an inner loop that accumulates partial sums. That's needed when a full K slice doesn't fit on chip.
- **The transform dialect separates *what* from *how*:** the computation stays the same and the schedule is a script. That's the same split as Halide/TVM schedules, and it lets a vendor tune per hardware without changing the model's IR.
- **Next steps in a real pipeline:** vectorize the tile body (`linalg` → `vector`, then `arm_neon` / `arm_sve` on AArch64) → one-shot bufferize (tensor → memref) → lower `scf.forall` to threads → LLVM.
