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

| Dialect                   | What it does                                                                              | Lowers from                                                   | Lowers to                                                           |
| ------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------- |
| **`stablehlo`** (OpenXLA) | A versioned, portable HLO operator set. The standard exchange format for ML frameworks.   | JAX, TensorFlow, PyTorch/XLA, `torch`, `chlo`                 | `linalg`, `tosa`, `mhlo` / XLA HLO                                  |
| **`chlo`**                | Client HLO: higher-level ops and implicit broadcasting on top of HLO.                     | JAX, TensorFlow                                               | `stablehlo` / `mhlo` (decomposition)                                |
| **`mhlo`**                | XLA's internal MLIR HLO dialect. Largely superseded by `stablehlo`.                       | `stablehlo`, `tf`                                             | XLA HLO, `linalg`                                                   |
| **`tf`**                  | TensorFlow graph ops.                                                                     | TF GraphDef / SavedModel import                               | `tfl`, `tosa`, `stablehlo`/`mhlo`                                   |
| **`tfl`**                 | TensorFlow Lite ops (inference-oriented, quantization-aware).                             | `tf`                                                          | TFLite flatbuffer, `tosa`                                           |
| **`torch`** (Torch-MLIR)  | PyTorch ops on `!torch.vtensor` / `!torch.tensor` types.                                  | TorchScript / FX / `torch.export` import                      | `linalg`, `tosa`, `stablehlo` (types converted via `torch_c`)       |
| **`torch_c`**             | Conversion glue between Torch types and builtin types (e.g. `!torch.vtensor` ↔ `tensor`). | Inserted during Torch-MLIR backend conversion                 | Erased once everything is builtin types                             |
| **`onnx`** (ONNX-MLIR)    | ONNX operators.                                                                           | ONNX model import                                             | `krnl` (ONNX-MLIR's loop dialect), `tosa`, `stablehlo`              |
| **`tt`** (Triton)         | Block-level GPU kernel ops on ranked tensors.                                             | Triton Python DSL                                             | `ttg`                                                               |
| **`ttg`** (TritonGPU)     | Triton ops where the tensor encoding carries GPU layouts (blocked, shared, MMA).          | `tt`                                                          | `llvm` + `nvvm` / `rocdl` (via NVIDIA/AMD-specific Triton dialects) |
| **`flow`** (IREE)         | Splits a program into dispatch regions and models tensor dataflow between them.           | `linalg` / `tensor` (from `stablehlo`, `tosa`, `torch` input) | `stream`                                                            |
| **`stream`** (IREE)       | Async execution, scheduling and resource allocation.                                      | `flow`                                                        | `hal` (IREE's hardware abstraction layer)                           |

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

## The `affine` dialect (loops on memrefs, after bufferization)

`affine` doesn't use `tensor`; it works on `memref`s after bufferization. It's here because it's the loop layer that `linalg` and Toy lower into.

It expresses loops and memory accesses whose bounds and indices are **affine functions** of the loop variables and fixed symbols. An affine function is a sum of variables times constants, plus a constant: `i`, `2*i + j + 1` and `N - 1` qualify, while `i*j`, `A[B[i]]` and `i mod <runtime value>` don't. Because everything stays within that form, the compiler can analyze loops exactly and transform them safely. It's MLIR's polyhedral layer.

I used it in Toy Ch 5, which lowered `toy.transpose`/`mul`/`add` into `affine.for` loop nests over `memref`s:

```mlir
// C[i][j] = A[i][j] + B[i][j]   (2x3)
affine.for %i = 0 to 2 {
  affine.for %j = 0 to 3 {
    %a = affine.load %A[%i, %j] : memref<2x3xf64>
    %b = affine.load %B[%i, %j] : memref<2x3xf64>
    %c = arith.addf %a, %b : f64
    affine.store %c, %C[%i, %j] : memref<2x3xf64>
  }
}
// transpose just swaps the index map:  affine.load %A[%j, %i]
```

**Main pieces**
- **`affine.for` / `affine.if` / `affine.parallel`:** loops and conditions whose bounds and conditions must be affine.
- **`affine.load` / `affine.store`:** memory accesses whose indices are affine expressions of the loop variables.
- **`affine_map<(d0, d1)[s0] -> (d0 + s0, d1)>`:** the core idea. `d`s are dimensions (loop variables) and `s`s are symbols, values that are fixed for the whole loop nest, such as a dynamic size `N`. `linalg.generic` uses the same maps for its `indexing_maps`.
- **`affine.apply`, `affine.min`, `affine.max`:** compute an index; `min` and `max` are needed for the partial last tile when tiling.

**Why the restriction is worth it:** because every index is affine, **dependence analysis is exact**. The compiler can prove whether two iterations touch the same memory. That makes these transformations safe:
- loop fusion: the Toy Ch 5 "affine loop fusion" pass merged the transpose and mul loops into one nest
- tiling, interchange, unroll and unroll-jam, skewing
- turning scalar loops into SIMD vector ops (affine super-vectorization)
- scalar replacement and removing redundant loads (`affine-scalrep`)
- data copy generation, i.e. staging tiles into fast local memory, which is how you'd target an accelerator's on-chip SRAM

**Where it sits in the stack**
```
linalg (on tensors) → bufferize → linalg on memrefs
  → affine loops  (polyhedral-style transforms)   ← or scf directly
  → scf → cf → llvm
```
`lower-affine` converts `affine.for` to `scf.for` and index maps to `arith` ops.

**How it compares with `scf`:** `scf.for` accepts any bounds and indices, which is more general but harder to analyze. Today most ML compilers (IREE, Triton-style flows, upstream tile-and-fuse) do their tiling and fusion at the `linalg` level and lower straight to `scf`. `affine` is used when you want exact dependence analysis on a loop nest.

> **One-liner:** linalg says *what* to compute over which index spaces; affine and scf say *how*, as explicit loops; affine is the subset of loop code the compiler can analyze exactly.

## Example pipelines

### Triton

Triton compiles **one kernel at a time**; it is not a graph compiler. In PyTorch, Inductor fuses the graph and writes a `@triton.jit` Python function for each fused group; Triton compiles each of those. See [[PyTorch Execution Branches]].

#### Shared front half (all targets)
```
@triton.jit Python function
  → Python AST → tt dialect                                   [stage: ttir]
      block-level ops on tensors: tt.load / tt.store, tt.dot, tt.reduce,
      tt.make_range, pointer tensors; no thread or memory layout yet
      passes: inline, canonicalize, combine, CSE, loop unroll
  → ttg dialect (TritonGPU)                                    [stage: ttgir]
      same ops, but each tensor type carries a layout encoding:
      #blocked (how elements map to threads/warps), #shared (staged in shared memory/LDS),
      #mma / #dot_op (tensor-core operand and result layouts)
      set by num_warps, num_stages, and the target
      passes: coalesce, accelerate matmul (pick tensor-core layout),
      remove redundant layout conversions, software pipelining (num_stages),
      prefetch, optimize dot operands, reorder instructions
```
`ttir` and `ttgir` are also the file names Triton writes to its kernel cache (`~/.triton/cache`), so you can read every stage of a real kernel there. `MLIR_ENABLE_DUMP=1` prints the IR after every pass.

#### To NVIDIA
```
ttg → ttng dialect (TritonNvidiaGPU)                           [still ttgir]
        Hopper/Blackwell features: TMA async copies, wgmma, warp specialization
    → MLIR llvm + nvvm dialects
    → LLVM IR with llvm.nvvm.* intrinsics                      [stage: llir]
    → upstream NVPTX backend → PTX text                        [stage: ptx]
    → ptxas (NVIDIA, closed) → SASS machine code in a cubin    [stage: cubin]
```
Everything up to PTX is open-source LLVM. Triton pins a specific LLVM commit, but it's upstream code, not a fork. Only the last step, PTX to machine code, is NVIDIA's proprietary assembler. That's because NVIDIA doesn't publish its real machine instruction set (SASS); PTX is the stable virtual ISA it exposes instead.

#### To AMD
```
ttg → TritonAMDGPU dialect + AMD-specific passes               [still ttgir]
        matmul → MFMA (CDNA/Instinct) or WMMA (RDNA) layouts,
        stream pipelining through LDS (AMD's shared memory)
    → MLIR llvm + rocdl dialects
    → LLVM IR with llvm.amdgcn.* intrinsics                    [stage: llir]
    → upstream AMDGPU backend → GCN assembly                   [stage: amdgcn]
    → ld.lld links an ELF code object                          [stage: hsaco]
```
Same shape as NVIDIA, but open all the way down: AMD's machine ISA is public and the upstream AMDGPU backend emits real machine code, so there is no closed assembler at the end. The `hsaco` is loaded by the ROCm/HIP runtime.

#### To an ARM CPU
Mainline Triton targets **GPUs only**: the `ttg` layouts assume threads, warps, and shared memory. CPU support is experimental and lives outside the main repo:
```
triton-cpu (triton-lang/triton-cpu, experimental):
  ttir → TritonCPU dialect → vector / scf / arith / memref
       → (AArch64: arm_neon / arm_sve where used) → llvm dialect
       → LLVM IR → upstream AArch64 backend → native code

triton-shared (Microsoft, experimental):
  ttir → linalg / tensor / memref (structured ops)
       → the normal MLIR CPU pipeline (tiling, vectorization, bufferization)
       → llvm → AArch64 backend
```
Neither replaces Inductor's usual CPU path: on CPU, Inductor normally emits **C++** (OpenMP + `at::vec` SIMD) rather than Triton. Inductor does have an experimental Triton-for-CPU option, but it isn't the default.

**Why the ARM case matters for Ampere:** a block-level kernel language that lowers to `linalg`/`vector` (triton-shared's approach) is one way to bring Triton kernels to non-GPU hardware such as an AArch64 CPU or an accelerator. Its front half is reused; only the lowering after `ttir` changes.

> **Caveat:** Triton changes quickly. Pass names, the `ttng` / TritonAMDGPU split, and the status of triton-cpu / triton-shared should be checked against the current repos before quoting them.
