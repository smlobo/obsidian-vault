# MLIR Dialects That Use TensorType

Dialects that use MLIR's builtin `tensor<...>` type (`RankedTensorType` / `UnrankedTensorType`). "Lowers from" means what typically gets converted into the dialect, and "Lowers to" means what it's converted into next.

## Upstream MLIR

| Dialect | What it does | Lowers from | Lowers to |
|---|---|---|---|
| **`tensor`** | Builds, slices, reshapes, pads and casts immutable tensor values. | `tosa`, `stablehlo`, `torch`, `linalg` (tiling produces `extract_slice`/`insert_slice`) | `memref` (via bufferization); some ops to `linalg` (e.g. `tensor.pad`) or `scf` |
| **`linalg`** | Structured ops: named ops (`matmul`, `conv`) and `linalg.generic`, on tensors or memrefs. The main layer for tiling, fusion and vectorization. | `tosa`, `stablehlo`, `mhlo`, `torch` | `scf` / `affine` loops (after bufferization), `vector` (vectorization), `sparse_tensor` code (sparsification) |
| **`tosa`** | A small, stable ML operator set on ranked tensors, used as a portable front-end target. | `tfl`, `tf`, `torch`, `onnx` | `linalg`, `tensor`, `arith`, `scf` (control flow) |
| **`sparse_tensor`** | Sparse formats (CSR, COO, …) defined as tensor encoding attributes, plus the compiler that generates sparse loops. | `linalg` / `tensor` code annotated with sparse encodings | `scf`, `memref`, `arith`, plus runtime support library calls (`func` → `llvm`) |
| **`bufferization`** | Bridges tensors and memrefs (`to_tensor`, `to_buffer`, `alloc_tensor`). One-Shot Bufferize lives here. | Inserted during bufferization of tensor programs | `memref` |
| **`arith`** | Integer and float arithmetic, comparisons, casts, constants. Works on scalars, vectors and tensors. | Almost everything | `llvm`, `spirv`, `emitc` |
| **`math`** | Math functions (`exp`, `log`, `tanh`, `sqrt`, …). | `tosa`, `linalg` bodies, `stablehlo`, `torch` | `llvm` intrinsics, `libm` calls, `spirv`, or polynomial approximations in `arith` |
| **`complex`** | Complex-number arithmetic. | `stablehlo`, `tosa`, front ends | `arith`/`math`, `llvm`, `libm` |
| **`shape`** | Shape computations and constraints (`shape_of`, broadcast, `cstr_*`). | `chlo`/`mhlo` broadcasting, dynamic-shape front ends | `arith`, `tensor`, `scf`, `cf` |
| **`vector`** | Virtual n-D SIMD vectors: `transfer_read`/`transfer_write`, contractions, shuffles. | `linalg` vectorization, `affine` super-vectorization | `llvm`, `scf`, `spirv`, `gpu`, target vector dialects (`arm_neon`, `arm_sve`, `x86vector`, `amx`) |
| **`shard`** (formerly `mesh`) | Sharding annotations and collective ops for splitting tensors across devices. | Front ends / user sharding annotations | Per-device code with collectives, then `mpi` |
| **`ml_program`** | Top-level ML program structure: global tensor variables, subgraphs. | `tf`, front ends | `memref` (`memref.global` via bufferization); also consumed downstream, e.g. by IREE |
| **`func`** | Functions, calls, returns. Type-agnostic, so it carries tensors. | Everything | `llvm`, `spirv`, `emitc` |
| **`scf`** | Structured control flow (`for`, `forall`, `while`, `if`). Can carry tensors as loop-carried values. | `linalg` tiling/lowering, `affine`, `tosa` | `cf`, `gpu` (parallel loops), `openmp` |
| **`cf`** | Unstructured control flow (branches, blocks). | `scf` | `llvm`, `spirv` |

## Out of tree

| Dialect | What it does | Lowers from | Lowers to |
|---|---|---|---|
| **`stablehlo`** (OpenXLA) | A versioned, portable HLO operator set. The standard exchange format for ML frameworks. | JAX, TensorFlow, PyTorch/XLA, `torch`, `chlo` | `linalg`, `tosa`, `mhlo` / XLA HLO |
| **`chlo`** | Client HLO: higher-level ops and implicit broadcasting on top of HLO. | JAX, TensorFlow | `stablehlo` / `mhlo` (decomposition) |
| **`mhlo`** | XLA's internal MLIR HLO dialect. Largely superseded by `stablehlo`. | `stablehlo`, `tf` | XLA HLO, `linalg` |
| **`tf`** | TensorFlow graph ops. | TF GraphDef / SavedModel import | `tfl`, `tosa`, `stablehlo`/`mhlo` |
| **`tfl`** | TensorFlow Lite ops (inference-oriented, quantization-aware). | `tf` | TFLite flatbuffer, `tosa` |
| **`torch`** (Torch-MLIR) | PyTorch ops on `!torch.vtensor` / `!torch.tensor` types. | TorchScript / FX / `torch.export` import | `linalg`, `tosa`, `stablehlo` (types converted via `torch_c`) |
| **`torch_c`** | Conversion glue between Torch types and builtin types (e.g. `!torch.vtensor` ↔ `tensor`). | Inserted during Torch-MLIR backend conversion | Erased once everything is builtin types |
| **`onnx`** (ONNX-MLIR) | ONNX operators. | ONNX model import | `krnl` (ONNX-MLIR's loop dialect), `tosa`, `stablehlo` |
| **`tt`** (Triton) | Block-level GPU kernel ops on ranked tensors. | Triton Python DSL | `ttg` |
| **`ttg`** (TritonGPU) | Triton ops where the tensor encoding carries GPU layouts (blocked, shared, MMA). | `tt` | `llvm` + `nvvm` / `rocdl` (via NVIDIA/AMD-specific Triton dialects) |
| **`flow`** (IREE) | Splits a program into dispatch regions and models tensor dataflow between them. | `linalg` / `tensor` (from `stablehlo`, `tosa`, `torch` input) | `stream` |
| **`stream`** (IREE) | Async execution, scheduling and resource allocation. | `flow` | `hal` (IREE's hardware abstraction layer) |

## Tutorial

| Dialect | What it does | Lowers from | Lowers to |
|---|---|---|---|
| **`toy`** | The tutorial language: `transpose`, `mul`, `add`, `print` on `f64` tensors. | Toy source AST (MLIRGen) | `affine` + `memref` + `arith` + `func` (Ch 5), then `llvm` (Ch 6) |

## Typical pipeline

```
front end (tosa / stablehlo / torch / Toy)
  → linalg on tensors  (+ tensor, arith; tiling/fusion here)
  → bufferization      (tensor → memref)
  → affine / scf on memrefs → llvm
```

> **Caveat:** Written from memory, not checked against docs. Out-of-tree projects (Triton, IREE, Torch-MLIR, ONNX-MLIR, StableHLO) change their lowering paths often; check their repos for current conversion passes.
