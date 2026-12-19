# Inductor CPU Kernel: restrict and LICM

What `torch.compile` generates on CPU for `a + b + c`, down to AArch64 assembly. The broadcast scalar `c` is reloaded on **every iteration** because LLVM can't prove the output pointer doesn't overlap it.

Continues [[Inductor Production Path]]. Script: `~/repos/pytorch/fuse_cpu_test.py`.

## The program
```python
def my_fuzed_add(a: torch.Tensor, b: torch.Tensor, c: torch.Tensor) -> torch.Tensor:
    return a + b + c

compiled_fn = torch.compile(my_fuzed_add, fullgraph=True)
r = compiled_fn(torch.randn(1024), torch.randn(1024), torch.tensor(2.0))
```
- `c` as a 0-d **tensor** makes it a graph input (`in_ptr2`). As a Python float, Dynamo writes it into the graph as a constant (`static_cast<float>(2.0)`) and guards on its value.
- Use lowercase `torch.tensor(2.0)`. `torch.Tensor(2.0)` is the legacy constructor and expects sizes.

## 1. Fusion happens during lowering
| Stage | What it shows |
|---|---|
| FX graph after post-grad passes (`TORCH_LOGS=post_grad_graphs`) | two nodes: `aten.add(a, b)` → `aten.add(add, c)` |
| `ir_pre_fusion.txt` (`TORCH_COMPILE_DEBUG=1`) | already **one** node `op0`, loop body has both `ops.add` |
| `ir_post_fusion.txt` | identical, so the scheduler had nothing left to merge |
| C++ | one kernel, `cpp_fused_add_0` |

Elementwise chains are inlined when lowering into Inductor's loop IR, so the intermediate never gets a buffer. The scheduler (`can_fuse` / `score_fusion`) fuses whatever buffers remain. `graph_diagram.svg` draws the scheduler's nodes **after fusion**, so the two adds and the constant are hidden inside one `fused_add` box.

## 2. The generated C++
```cpp
for (int64_t x0 = 0; x0 < 1024; x0 += 4) {
    auto tmp0 = at::vec::Vectorized<float>::loadu(in_ptr0 + x0, 4);   // a
    auto tmp1 = at::vec::Vectorized<float>::loadu(in_ptr1 + x0, 4);   // b
    auto tmp3 = in_ptr2[0];                                           // c, a scalar, loaded inside the loop
    auto tmp2 = tmp0 + tmp1;                                          // vaddq_f32
    auto tmp4 = at::vec::Vectorized<float>(tmp3);                     // vdupq_n_f32 (broadcast)
    auto tmp5 = tmp2 + tmp4;
    tmp5.store(out_ptr0 + x0);
}
```
- On AArch64, `Vectorized<float>` is NEON (`ATen/cpu/vec/vec128/vec128_float_neon.h`): `operator+` → `vaddq_f32`, and the scalar constructor → `vdupq_n_f32`.
- It computes `(a+b)+c` in the same order as eager, so the results are bit-identical. Inductor's compile flags (`cpp_builder.py`) include `-fno-unsafe-math-optimizations -ffp-contract=off`, so clang may not reassociate or contract.

## 3. The assembly
Disassembled from the `.so` Inductor built: `otool -tvV` on the `*.main.so` in Inductor's cache directory.
```asm
loop:
  ldr     q0, [x0], #16        ; a
  ldr     q1, [x1], #16        ; b
  ld1r.4s {v2}, [x2]           ; c, reloaded and broadcast EVERY iteration
  fadd.4s v0, v0, v1
  fadd.4s v0, v0, v2
  str     q0, [x3], #16
  add / cmp / b.lo
```
9 instructions per 4 elements, 3 loads. Not unrolled.

## 4. Why: clang's optimization remarks
I rebuilt the kernel in plain C with NEON intrinsics; it gives the same assembly. Then:
```bash
clang -O3 -S k.c -Rpass=licm -Rpass-missed='licm|loop-unroll|loop-vectorize' -Rpass-analysis=loop-vectorize
```
| Remark | Meaning |
|---|---|
| `failed to move load with loop-invariant address because the loop may invalidate its value [licm]` | the `str` through `out_ptr0` might write `in_ptr2[0]` |
| `loop not vectorized: instruction return type cannot be vectorized` | the loop vectorizer skips loops already using vector types, **so it doesn't interleave them either** |
| *(no unroll remark)* | the unroller's cost model chose not to unroll |

Why LLVM can't move the load:
- `const float*` means *this pointer* can't write; it doesn't promise the memory never changes.
- Both pointers are `float*`, so type-based alias analysis can't separate them.
- `LoopVersioningLICM` (a run-time overlap check plus a second copy of the loop) is off by default.

**The experiment:** `float* __restrict__ out_ptr0`, on the output **only**:
```
remark: hoisting load [licm]
```
```asm
  ld1r.4s {v0}, [x2]          ; hoisted above the loop
loop:
  ldr q1 / ldr q2 / fadd / fadd / str / add / cmp / b.lo   ; 8 instructions, 2 loads
```
`restrict` is only needed on the pointer being **written**. Read-only pointers may overlap each other without any problem.

## 5. Why Inductor doesn't emit `__restrict__`
- **Dynamo is the wrong layer.** Its graph has value semantics, with no pointers. Dynamo and AOTAutograd do track aliasing at the tensor level (duplicate inputs, mutated inputs that overlap each other → a single merged buffer), but pointers only exist in codegen.
- **Inductor does know the answer here.** The wrapper allocates `buf0 = empty_strided_cpu(...)` fresh, so it can't overlap the inputs.
- **It uses `restrict` only in the GEMM templates.** `codegen/cpp_micro_gemm.py` has `const T* __restrict__ A, B, C`. The pointwise kernels in `cpp.py` never use it.
- **Reasons, as I understand them:**
  - Inductor vectorizes explicitly, so it doesn't need clang's auto-vectorizer, which is where `restrict` usually pays off most: it removes run-time overlap checks.
  - The guarantee is hard to state for every kernel: mutated graph inputs, inputs that are views of the same memory, in-place buffer reuse (`in_out_ptr0`).
  - Getting it wrong is undefined behaviour: silently wrong results, not a crash.

## 6. Unrolling
I tried unrolling by hand with a stride of 256 (4 copies of the body at x0, x0+256, x0+512, x0+768):
- **The values are legal:** each element sees the same IEEE operations. But the code doesn't compile as written: `tmp*` is redeclared in the same scope.
- **Not a good shape:**
  - it creates 12 separate memory streams instead of 3, which is harder on the hardware prefetcher
  - neighbouring loads can't merge into `ldp q, q`
  - `c` is still reloaded
- **Plain unrolling buys little on a wide out-of-order core** (M1, Ampere1). The `add/cmp/b` run on spare ports, the branch is predicted, and iterations already overlap. The limit is **load ports**, and unrolling doesn't reduce the number of loads.

Better: move the load out of the loop, and unroll over **contiguous** elements:
```cpp
auto vc = at::vec::Vectorized<float>(in_ptr2[0]);        // one load + dup in total
for (int64_t x0 = 0; x0 < 1024; x0 += 16)
    for (int k = 0; k < 16; k += 4) {                     // fixed trip count of 4 → fully unrolled
        auto v = Vectorized<float>::loadu(in_ptr0 + x0 + k) + Vectorized<float>::loadu(in_ptr1 + x0 + k);
        (v + vc).store(out_ptr0 + x0 + k);
    }
```
Inductor's own way of splitting the range into chunks is `#pragma omp parallel for` across cores, above a size threshold.

**Ranked by benefit:**
1. Remove the redundant load: 3 → 2 loads per vector, and loads are the bottleneck.
2. Contiguous unroll, so the compiler can use `ldp`/`stp`.
3. Unrolling to cut loop overhead (close to free on out-of-order cores).

## 7. Possible upstream change
- **Hoist index-invariant loads in Inductor's C++ codegen** (`CppKernel` / `CppVecKernel` in `codegen/cpp.py`). This is safer than `restrict`.
  - **Condition:** the load's index doesn't depend on the loop variable, and the kernel doesn't write that buffer (it isn't among the kernel's `out_ptr` / `in_out_ptr`).
  - **Test:** add a FileCheck test in `test/inductor/test_cpu_repro.py` asserting that the load appears before the `for`.
- **Measure first.** The `ld1r` hits L1 and occupies a load port, not memory bandwidth. The best case for a gain is a broadcast along a row inside a 2-D loop (per-channel bias or scale, layer-norm `x * w + b`). At 1024 elements the Python wrapper dominates.
- No existing pytorch/pytorch issue or PR found (searched 2026-12-16). Open an issue first, labelled `module: inductor` / `oncall: cpu inductor`.

## Interview answer
> "I traced a fused add from `torch.compile` down to the `.so`. Inductor emits explicit NEON vectors, so LLVM's loop vectorizer skips the loop, and with it the interleaving it would normally do. LICM couldn't hoist the broadcast scalar because the output pointer might overlap it. `restrict` on just the output fixes that, as `-Rpass=licm` shows. Inductor knows the output buffer is fresh, but it only emits `__restrict__` in its GEMM templates, because in-place reuse and mutated inputs make the guarantee hard to state in general. Moving the load out of the loop in codegen would get the same win without `restrict`."

Related: [[Inductor Production Path]], [[Inductor Pattern Matcher]], [[PyTorch to LLVM IR via torch-mlir]]
