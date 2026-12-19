# PyTorch `add` to LLVM IR and AArch64 via torch-mlir

A PyTorch `a.add(b)` lowered through every stage down to AArch64 assembly. Script: `~/repos/pytorch/torch-add-to-llvm.py`. It writes each stage's output next to itself and prints each LLVM command it runs.

Related: [[Tensor Dialects]], [[Linalg Tile and Fuse]], [[PyTorch Execution Branches]], [[StableHLO]], [[AArch64 LLVM Backend]], [[AArch64 Calling Convention and Stack Frame]], [[Round 2 Plan]]

```
torch.add
  → torch.export + torch-mlir     torch dialect        (.torch.mlir)
  → torch-mlir lowering           linalg on tensors    (.linalg.mlir)
  → mlir-opt                      llvm dialect         (.llvm.mlir)
  → mlir-translate                LLVM IR              (.ll)
  → [opt -O2]                     vectorized LLVM IR   (.O2.ll, with --opt)
  → llc -mcpu=ampere1             AArch64 assembly     (.s / .O2.s)
```

This is the torch-mlir route in [[PyTorch Execution Branches]]. `torch.compile`'s default route (Inductor) doesn't use MLIR: it generates C++ and compiles it with clang or gcc.

## Setup
- `torch-mlir` from PyPI (nightly builds), installed with `uv pip install --python .venv-mac/bin/python torch-mlir`. It adds only that one package; torch stays 2.14. The shell's `pip` belongs to pyenv's Python 3.14, not the venv.
- MLIR tools from Homebrew LLVM 23: `/opt/homebrew/opt/llvm/bin/{mlir-opt,mlir-translate,opt,llc}`. Set `LLVM_BIN` to use another build.

```bash
python torch-add-to-llvm.py                    # size 4, no LLVM optimization
python torch-add-to-llvm.py --opt --size 1024  # opt -O2 before llc → NEON
```

## 1. PyTorch → torch dialect

```python
from torch_mlir import fx
m = fx.export_and_import(Add(), a, b, output_type="torch")
```

```mlir
func.func @main(%arg0: !torch.vtensor<[4],f32>, %arg1: !torch.vtensor<[4],f32>) -> !torch.vtensor<[4],f32> {
  %int1 = torch.constant.int 1
  %0 = torch.aten.add.Tensor %arg0, %arg1, %int1 : ... -> !torch.vtensor<[4],f32>
  return %0 : !torch.vtensor<[4],f32>
}
```

- `fx.export_and_import` runs `torch.export`, then imports the ATen graph one op at a time.
- `%int1` is `add`'s `alpha` argument (`a + alpha*b`), part of ATen's signature.
- `!torch.vtensor` is torch-mlir's value-semantics tensor type.

## 2. torch dialect → linalg on tensors

```mlir
#map = affine_map<(d0) -> (d0)>
func.func @main(%arg0: tensor<4xf32>, %arg1: tensor<4xf32>) -> tensor<4xf32> {
  %0 = tensor.empty() : tensor<4xf32>
  %1 = linalg.generic {indexing_maps = [#map, #map, #map], iterator_types = ["parallel"]}
       ins(%arg0, %arg1 : tensor<4xf32>, tensor<4xf32>) outs(%0 : tensor<4xf32>) {
  ^bb0(%in: f32, %in_0: f32, %out: f32):
    %2 = arith.addf %in, %in_0 : f32
    linalg.yield %2 : f32
  } -> tensor<4xf32>
  return %1 : tensor<4xf32>
}
```

- An elementwise op is a `linalg.generic`: identity indexing maps, one `parallel` loop, and a scalar body.
- `tensor.empty` + `outs` is destination-passing style. It says the result's shape, not where it lives in memory; bufferization decides that.

## 3. linalg → llvm dialect (`mlir-opt`)

| Pass | What it does |
| --- | --- |
| `--one-shot-bufferize=bufferize-function-boundaries` | tensors (values) → memrefs (buffers). The output becomes a `memref.alloc`; function arguments become memrefs with unknown strides |
| `--convert-linalg-to-loops` | `linalg.generic` → `scf.for` with load / `addf` / store |
| `--convert-scf-to-cf` | structured loop → basic blocks and branches |
| `--expand-strided-metadata` + `--finalize-memref-to-llvm` | memref → LLVM struct (descriptor); alloc → `malloc` |
| `--convert-arith-to-llvm`, `--convert-func-to-llvm`, `--convert-cf-to-llvm` | everything else into the `llvm` dialect |
| `--reconcile-unrealized-casts` | removes the temporary type-conversion casts between dialects |

After bufferizing and lowering to loops:

```mlir
func.func @add(%arg0: memref<4xf32, strided<[?], offset: ?>>, %arg1: memref<4xf32, strided<[?], offset: ?>>) -> memref<4xf32> {
  %alloc = memref.alloc() {alignment = 64 : i64} : memref<4xf32>
  scf.for %i = %c0 to %c4 step %c1 {
    %0 = memref.load %arg0[%i]
    %1 = memref.load %arg1[%i]
    %2 = arith.addf %0, %1 : f32
    memref.store %2, %alloc[%i]
  }
  return %alloc : memref<4xf32>
}
```

This is Toy chapters 5–6 with `linalg` in place of `toy`: partial lowering to loops on memrefs, then full lowering to the `llvm` dialect.

## 4. LLVM IR (`mlir-translate --mlir-to-llvmir`)
- **The memref descriptor:** each memref becomes `{ ptr, ptr, i64, [1 x i64], [1 x i64] }`: allocated pointer, aligned pointer, offset, sizes, strides. As a function argument it's expanded into **5 separate arguments**.
- **The output buffer:** `malloc(80)`, then aligned to 64 bytes by hand (`add 63`, `urem 64`, `sub`).
- **The loop:** a `phi` for the induction variable, then `getelementptr` / `load` / `fadd` / `store`, with each index multiplied by the stride passed in at run time.

## 5. AArch64 assembly (`llc -O2 -mcpu=ampere1`)

```asm
.LBB0_1:
	mul	x11, x8, x19          // i * stride_a
	ldr	s0, [x9, x11, lsl #2]
	mul	x11, x8, x24          // i * stride_b
	ldr	s1, [x10, x11, lsl #2]
	fadd	s0, s0, s1
	str	s0, [x1, x8, lsl #2]
	add	x8, x8, #1
	cmp	x8, #3
	b.le	.LBB0_1
```

What it shows:
- **One scalar `fadd` per element, not NEON.** The strides are only known at run time (`strided<[?]>`), and `llc` only generates code: it doesn't run the loop vectorizer.
- **More than 8 arguments go on the stack**, like `ten-args.S` in `~/repos/assembly/arm`. Two memref inputs × 5 fields = 10 arguments; the 10th (the second input's stride) is read with `ldr x24, [sp, #72]`.
- **Callee-saved registers:** `stp x24, x23` … `x20, x19` save the registers holding values that must survive the `bl malloc` call (register allocation and the calling convention, Day 2 of [[Round 2 Plan]]).
- **The returned descriptor comes back in x0–x4**: allocated pointer, aligned pointer (`x1`), offset `x2 = 0`, size `x3 = 4`, stride `x4 = 1`.
- **64-byte alignment by hand:** `add x9, x0, #63` then `and x1, x9, #0xffffffffffffffc0`.

## 6. With `opt -O2`: NEON (`--opt --size 1024`)
Running LLVM's IR optimizer before `llc` vectorizes the loop: `fadd v0.4s, v0.4s, v2.4s`, interleaved several times. Because the strides and buffers are only known at run time, the vectorizer adds **run-time checks** in the `.O2.ll` before entering the vector loop:
- `%ident.check = icmp ne i64 %stride, 1` for each input: the vector loop needs contiguous data
- `%diff.check`: the output must not overlap the inputs (an alias check)

If any check fails, it takes the scalar loop (`scalar.ph`) instead. This is **loop versioning**.

## Takeaways
- **Each layer drops information.** `torch` knows it's `aten.add`, `linalg` knows it's elementwise and parallel, and after bufferization only memrefs with unknown strides are left. LLVM then has to recover contiguity and no-aliasing with run-time checks.
- **The better fix is earlier in the pipeline:** have the frontend pass static strides and no-alias information, or vectorize in MLIR (`linalg` → `vector` → `arm_neon`/`arm_sve`). See [[Linalg Tile and Fuse]].
- **The calling convention sees the abstraction.** Memref descriptors as 5 arguments each push real programs past 8 argument registers, onto the stack.
