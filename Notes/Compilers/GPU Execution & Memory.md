# GPU Execution & Memory

How a GPU runs code, compared with starting an ELF on a CPU, and which GPUs share memory with the CPU.

Related: [[Calls Process Startup & Shutdown]], [[ELF]], [[Linking]], [[Dominance Trees and Frontiers]] (post-dominators), [[Register Allocation]], [[Matmul Inner Outer]], [[Round 2 Plan]], [[questions]]

> [!summary]
> The host compiles the kernel to a device ISA, the driver loads it, and the runtime puts a launch in a command queue and rings a doorbell. The GPU spreads thread blocks across SMs, which run warps in SIMT and hide latency by switching warps. Divergent branches are masked and reconverge at the **immediate post-dominator**.
> Backend angle: register allocation trades spills against **occupancy**, and memory layout determines **coalescing**.

The CPU host drives everything. The GPU never starts a program on its own; it runs kernels the host sends it.

---

## 1. Compile: the binary format

```
CUDA C++ ──nvcc──► PTX (virtual ISA, like LLVM IR) ──ptxas──► SASS (real machine code, per GPU generation)
Triton   ──► TTIR ──► TTGIR ──► LLVM IR (NVPTX) ──► PTX ──► cubin
```

- The **host code** compiles to a normal ELF. The **device code** is embedded inside it as a **fatbinary**, in its own section (`.nv_fatbin`). It holds SASS for specific GPUs (`sm_80`, `sm_90`) plus PTX as a fallback.
- AMD is the same idea: HIP → LLVM AMDGPU backend → a GCN/CDNA code object, which is itself an ELF.

## 2. Load: the driver plays the dynamic loader's role

- At startup, the CUDA runtime registers the embedded fatbinaries through a constructor in `.init_array`, the same hook as in [[Calls Process Startup & Shutdown]].
- When a kernel is first used, the driver picks the SASS that matches the GPU. If there isn't one, it **JIT-compiles the PTX**, much as a loader resolves a missing symbol. Then it copies the code into device memory.

## 3. Launch: no `_start`, the host enqueues work

`kernel<<<grid, block, smem, stream>>>(args)`:

1. The driver packages the **launch**: kernel code address, grid and block dimensions, shared-memory size, and argument buffer.
2. It writes the command into a **command buffer** (a ring buffer in memory both sides can see), tied to a **stream**, an in-order queue.
3. It **rings a doorbell**: a memory-mapped register write that tells the GPU new work is waiting.
4. The call **returns right away**: launches are asynchronous. Copies (`cudaMemcpy`, DMA engines) go into the same queues.

## 4. Execute: the hardware hierarchy

| Software | Hardware |
| --- | --- |
| **Grid** (the whole launch) | the whole GPU; the global scheduler hands out blocks |
| **Thread block** (e.g. 256 threads) | assigned to one **SM** (streaming multiprocessor) and stays there; shares that SM's **shared memory** and can synchronize (`__syncthreads`) |
| **Warp** (32 threads; a *wavefront* of 64 on AMD) | the unit the SM schedules: **one instruction, 32 lanes** (SIMT) |
| **Thread** | one lane, with its own registers |

- **Latency hiding replaces caches and out-of-order execution.** Each SM keeps many warps resident. When one warp waits ~500 cycles on a global-memory load, the scheduler issues from another warp the next cycle. There's no context-switch cost, because every warp's registers are already on chip.
- **Occupancy** = resident warps ÷ maximum. It's limited by **registers per thread** and **shared memory per block**. So register allocation decides how much latency the SM can hide, not just whether values spill. Spills go to "local memory", which is slow, off-chip DRAM.
- **Memory hierarchy:** registers → shared memory/L1 (on the SM, managed by software) → L2 → HBM.
- **Coalescing:** when a warp's 32 lanes access consecutive addresses, the hardware combines them into a few wide transactions.

## 5. Control flow

- **Divergence:** when lanes in a warp take different sides of an `if`, the warp runs **both sides** under an **active mask**, turning off the lanes not on that side. This is predication, the same idea as `csel` and if-conversion ([[AArch64 Condition Codes]]), done in hardware.
- **Reconvergence happens at the branch's immediate post-dominator:** the first point every path passes through. GPU compilers compute it, and may structurize the CFG, to place the reconvergence points. Good answer to "what is a post-dominator used for?"
- A **φ node** at the join point becomes a **per-lane select** between the two sides' values, under the mask.

## 6. Completion

The host finds out a kernel is done through **events, fences or `cudaStreamSynchronize`**: the GPU writes a completion value to memory, or raises an interrupt. Results come back through DMA, unless memory is unified or shared (section 8).

## 7. CPU vs GPU

| | ELF on a CPU | Kernel on a GPU |
| --- | --- | --- |
| Entry | `_start` → `main` | the host's launch command; many threads start at the kernel function at once |
| Loader | kernel + `ld.so` | CUDA driver (fatbinary, PTX JIT) |
| Parallelism | a few threads, out-of-order cores | thousands of threads, warps of 32 in lockstep |
| Hiding latency | caches, out-of-order execution, prediction | switching between warps (occupancy) |
| Branch | predict and jump | mask lanes, reconverge at the post-dominator |
| Register pressure costs | spills | **occupancy**, plus spills |

---

## 8. Unified vs separate memory

"Unified memory" means two different things:

- **Physically shared memory:** CPU and GPU use the same DRAM chips. No copy over a bus.
- **Unified address space (programming model):** CUDA's `cudaMallocManaged` gives one pointer usable on both sides. On a discrete GPU the memory is still separate, and the driver **migrates pages** over PCIe when one side touches them. Convenient, not free.

### Physically shared (same DRAM)

| Type | Examples |
| --- | --- |
| **Apple silicon** | M1–M4: CPU, GPU and Neural Engine share one pool of LPDDR (my MPS runs) |
| **Laptop / desktop integrated GPUs** | Intel Iris Xe / Arc (Meteor Lake, Lunar Lake); AMD Ryzen APUs, including Strix Halo (Ryzen AI Max, up to 128 GB) |
| **Phones / embedded SoCs** | Qualcomm Adreno, Arm Mali/Immortalis, Imagination PowerVR |
| **NVIDIA edge / robotics** | **Jetson Orin, Jetson Thor**, DGX Spark (GB10, 128 GB LPDDR5X): the **physical AI** market |
| **Data-center APU** | **AMD MI300A**: CPU and GPU chiplets share HBM3 (El Capitan) |
| **Game consoles** | PS5, Xbox Series X/S (shared GDDR6) |

### Separate (discrete GPUs: own VRAM/HBM over PCIe)

| Type | Examples |
| --- | --- |
| **NVIDIA** | GeForce RTX; data center A100, H100, H200, B200 |
| **AMD** | Radeon RX; Instinct MI250, **MI300X**, MI325X, MI355X (GPU-only, unlike MI300A) |
| **Intel** | Arc discrete (Alchemist, Battlemage), Data Center GPU Max |

### In between: separate memories, coherently connected

**NVIDIA Grace Hopper (GH200) / Grace Blackwell (GB200):** the Grace CPU has LPDDR5X and the GPU has HBM, so the memories are physically separate. They're joined by **NVLink-C2C** (~900 GB/s), which is cache-coherent with one address space. The GPU reads CPU memory directly, at ~7× PCIe Gen5 bandwidth.

### Why a compiler / runtime engineer cares

- **Copy cost:** PCIe Gen5 x16 ≈ 64 GB/s each way vs H100 HBM ≈ 3.35 TB/s. On a discrete GPU, **where the graph is split between CPU and accelerator** decides how much data crosses the slow link. With shared memory those transfers disappear and partitioning gets much cheaper.
- **Capacity vs bandwidth:** unified LPDDR systems hold large models (128 GB) but have lower bandwidth (~250–550 GB/s; M4 Max 546 GB/s) than HBM. LLM decode is bandwidth-bound, so tokens/s drops even when the model fits.
- **Zero-copy still needs synchronization:** cache coherence or explicit flushes, plus fences so the GPU doesn't read before the CPU finishes writing.
- **Ampere:** AmpereOne M's in-core matrix units are the extreme shared case: no device, no driver queue, just instructions in the CPU stream. A separate accelerator chip brings back every copy and partitioning question (question 3 in [[questions]]).

> [!tip] One line
> Integrated and SoC GPUs (Apple, Jetson, MI300A, phones) share DRAM. Discrete GPUs (RTX, H100, MI300X) have their own HBM over PCIe. Grace Hopper sits in between: separate memories, coherently linked. CUDA "Unified Memory" is a programming model that migrates pages, not physically shared memory.
