# The production PyTorch path: Inductor generates C++

On CPU, `torch.compile`'s default backend, **Inductor**, generates C++ and compiles it with the system C++ compiler. On GPU it generates **Triton** instead, and Triton goes through MLIR and LLVM. The `cpp_fused_cos_sin_0` kernel in `~/repos/pytorch/compile_dynamo.err` is a real example.

Related: [[PyTorch Execution Branches]], [[TorchDynamo Backends]], [[compile vs export]], [[Inductor Pattern Matcher]], [[PyTorch to LLVM IR via torch-mlir]], [[Self-Attention Compile Guards]], [[AArch64 LLVM Backend]]

## The `torch.compile` path on CPU

```
Python model
 → Dynamo         reads the Python bytecode → FX graph + guards (graph breaks fall back to Python)
 → AOTAutograd    functionalization (no in-place ops), decompositions to Core ATen,
                  joint forward+backward graph, split into forward and backward graphs
 → Inductor
     1. Pattern-matcher passes (e.g. the attention → SDPA rewrite)
     2. Lowering: each ATen op → Inductor IR, a loop-level IR
        (Pointwise / Reduction nodes, each one a Python function for its loop body)
     3. Scheduler: fusion (e.g. cos+sin into one loop), buffer reuse, memory planning
     4. Codegen:
          - fused loops → C++ using at::vec::Vectorized<float> (SIMD) + OpenMP threads
          - matmul / conv / SDPA → extern kernels (library calls, not generated code)
          - a Python "wrapper" that allocates buffers and calls the kernels in order
 → the system C++ compiler (clang or g++) builds each kernel into a shared library (.so)
 → loaded into Python and called through `cpp_pybinding`; compiled code is cached on disk
```

What `compile_dynamo.err` shows:
- **The kernel:** `cpp_fused_cos_sin_0 = async_compile.cpp_pybinding(...)`, with a C++ body that loads with `Vectorized<float>::loadu`, then computes `.cos()`, `.sin()`, and stores.
- **The wrapper:** `call(args)` checks the input's size and strides (`assert_size_stride`), allocates `buf0` (`empty_strided_cpu`), calls the kernel, and returns the buffer.

**Extern kernels are where most of the time goes.** Matmuls (`addmm`, `bmm`) call a math library: MKL or oneDNN on x86, and OpenBLAS or oneDNN with the Arm Compute Library / KleidiAI on AArch64. Attention calls PyTorch's own flash-attention C++ kernel. Inductor generates the glue around them, the elementwise ops and reductions, and fuses that glue. That's why compiling the Linear + SDPA block barely helped (see [[Self-Attention Compile Guards]]).

## The other paths

| Path | What gets generated | Compiled by |
| --- | --- | --- |
| **Eager** (no compile) | Nothing at run time. Each op dispatches to a precompiled ATen kernel | C++ / CUDA compiled when PyTorch itself was built |
| **`torch.compile`, CPU** | C++ (+ OpenMP, vector intrinsics) | clang / g++ at run time → `.so` |
| **`torch.compile`, CUDA** | **Triton** Python kernels | Triton: TTIR → TritonGPU IR (MLIR) → LLVM IR → PTX → GPU binary |
| **`torch.compile`, MPS** | Metal shaders | Metal compiler |
| **AOTInductor** | `torch.export` → the same Inductor C++/Triton kernels plus a **C++ wrapper** instead of Python | Packaged as a `.so` / `.pt2` that runs without Python |
| **torch-mlir** (not the default) | `torch` → `linalg` → LLVM IR | MLIR + LLVM; see [[PyTorch to LLVM IR via torch-mlir]] |

## Why C++ and not LLVM IR directly
- **Simpler:** Inductor writes loops as C++ source, and clang or gcc handles instruction selection, register allocation, and further vectorization. PyTorch doesn't have to maintain a compiler backend.
- **Portable:** any machine with a C++ compiler works, including AArch64.
- **The cost:** less control. Inductor only influences the final machine code through the C++ it writes: vector widths in `Vectorized<>`, loop structure, and compiler flags.

## For the Ampere backend role
On an AmpereOne server, the production `torch.compile` path is Inductor C++ compiled by clang or gcc, plus calls into GEMM libraries. So the LLVM AArch64 backend's code quality directly affects PyTorch performance. That's likely part of what the director meant by "the AI software stack uses this backend" ([[Director Interview]]). A custom accelerator would instead need its own Inductor backend, or a separate path such as torch-mlir, a vendor dialect and their LLVM backend.
