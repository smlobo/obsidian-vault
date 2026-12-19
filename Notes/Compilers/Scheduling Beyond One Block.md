# Scheduling Beyond One Block

List scheduling ([[TableGen and Instruction Scheduling]] section 2.5) works inside one basic block. Basic blocks are short, often 4–6 instructions between branches, so there's little independent work to overlap. These techniques make the region bigger or remove the branches:

| Technique | Region it creates | How it handles branches | Typical use |
| --- | --- | --- | --- |
| **Trace scheduling** | a hot path through several blocks (side entries and exits) | schedules across them, adds compensation code | VLIW history (Multiflow) |
| **Superblock scheduling** | a trace with **one entry**, many exits | tail duplication removes side entries | in-order and VLIW cores, EPIC |
| **Loop unrolling** | one bigger loop body | fewer back-edges per element | everywhere; feeds the other techniques |
| **Modulo scheduling** (software pipelining) | overlapping loop iterations | loop back-edge only; body must be one block | DSPs, VLIW, in-order cores, Hexagon |
| **If-conversion** | one block instead of a diamond | branch → `csel` or predication | short, unpredictable branches |

They combine: **if-conversion** turns a loop body into one block, **unrolling** makes it bigger, **modulo scheduling** overlaps its iterations, and **superblocks** handle hot acyclic paths.

Related: [[TableGen and Instruction Scheduling]], [[AArch64 LLVM Backend]], [[AArch64 Condition Codes]], [[Data Dependence Graph (DDG)]], [[Register Allocation]], [[Round 2 Plan]]

All compiler output below is real: Homebrew clang / local `llc` / `llvm-mca` with `-mcpu=ampere1` (Ampere1 latencies: load 4, `fadd` 2, scalar `fmadd` 5, vector `fmla` 5, 2 FP pipes, 2 load pipes, 4-wide dispatch).

---

## 1. Trace scheduling (background)

**Idea (Fisher, 1981):** use profile data to pick the most likely path through a region (a **trace**), schedule it as if it were one big block, then fix up the less likely paths.

Moving an instruction across a branch on the trace breaks the other paths, so the compiler adds **compensation code**:
- Moved **above a side exit** (a branch leaving the trace): the instruction now also runs when that exit is taken. That's only legal if its result is dead on the exit path and it can't fault.
- Moved **below a side exit**: the exit path no longer runs it, so a copy goes on the exit edge.
- Moved **above a side entrance** (a branch joining the trace from elsewhere): paths entering there skip it, so a copy goes on the entering edge.

Side entrances make the bookkeeping complicated. That's what superblocks fix.

---

## 2. Superblock scheduling

**Superblock (Hwu et al., IMPACT, 1993):** a trace with **a single entry at the top** and any number of exits. Control can leave in the middle but can only enter at the top.

### 2.1 Forming one: tail duplication

Take a hot path that has a side entrance:

```
        A
       / \
  hot B   C  cold
       \ /
        D        ← side entrance: D can be reached from B or C
        |
        E
```

Trace = A → B → D → E. D has two predecessors, so it's a side entrance. **Tail duplication** copies D (and everything after it on the trace) for the cold path:

```
        A
       / \
      B   C
      |   |
      D   D'     ← copy for the cold path
      |   |
      E   E'
```

Now A → B → D → E has a single entry: a superblock. The cost is code size (D′ and E′).

### 2.2 Scheduling it

Treat the superblock as one long block where the branches are just instructions with extra dependences, and list-schedule it. The key freedom is moving instructions **upward past a side exit**, i.e. **speculation**:

```c
// p usually non-null; the branch is the side exit
if (p == NULL) return 0;
long v = *p;          // load
return v * k + 1;
```

Before (one block per piece):
```asm
    cbz   x0, .Lexit        // side exit
    ldr   x8, [x0]          // load starts only after the branch
    mul   x8, x8, x1        // waits 4 cycles for the load
    add   x0, x8, #1
    ret
```

After superblock scheduling, the load is hoisted above the exit:
```asm
    ldr   x8, [x0]          // ← speculative: runs even when p == NULL
    cbz   x0, .Lexit
    mul   x8, x8, x1
    ...
```

**Legality rules for moving instruction I above a side exit:**
1. **I's result must be dead on the exit path**, or renamed into a free register so the exit path doesn't see it.
2. **I must not cause an exception** the original program wouldn't have. Here it would: dereferencing NULL faults. So this exact move needs either a non-faulting (speculative) load, as on IA-64 (`ld.s` + `chk.s`), or a proof that the address is valid. Arithmetic that can't trap (`add`, `mul`) is always safe to hoist.
3. **No side effects:** stores, calls and volatile accesses never move above an exit.

**Moving below an exit** is the trace-scheduling case: put a copy on the exit edge.

### 2.3 Variants
- **Hyperblock:** use **predication** (section 5) instead of tail duplication to merge several paths into one single-entry block. This is IA-64's model.
- **Treegion / region scheduling:** schedule trees of blocks.

### 2.4 In LLVM
LLVM has **no superblock scheduler**. Its machine scheduler works on regions *inside* one block. On out-of-order cores like AmpereOne, the hardware does this dynamically: the branch predictor picks the trace and the reorder buffer speculates past branches, including loads, with faults suppressed until the branch resolves. LLVM keeps the pieces that still help:
- **`TailDuplication`** / `MachineBlockPlacement` lay out hot paths as fall-through and duplicate small tails.
- **`MachineLICM`, `MachineSink`, IR hoisting/sinking** move code across blocks when it's safe.
- **`EarlyIfConversion`** and SimplifyCFG's **speculation** handle the small cases (section 5).

Superblock scheduling matters most on **in-order and VLIW targets**, which includes many accelerator control cores and DSPs.

---

## 3. Loop unrolling

**Unrolling** copies the loop body *k* times and runs the loop 1/*k* as many times:

```c
for (i = 0; i < n; i++)        →    for (i = 0; i + 3 < n; i += 4) {
    s += a[i];                          s += a[i]; s += a[i+1];
                                        s += a[i+2]; s += a[i+3];
                                    }
                                    for (; i < n; i++) s += a[i];   // remainder
```

### 3.1 What it buys
- **Less overhead:** one increment, compare and branch per *k* elements.
- **A bigger block** for the list scheduler to fill.
- **Pairing and addressing:** neighboring loads become `ldp`, and constant offsets replace pointer updates.
- **Independent chains**, but **only if reassociation is allowed** (below). Unrolling a reduction by itself leaves one chain: `s += a[i]; s += a[i+1];` is still serial.

### 3.2 What it costs
- **Code size and I-cache.** The `LoopMicroOpBufferSize` of 32 on Ampere1 is a hint: a loop that fits the loop buffer avoids re-fetching.
- **Register pressure:** *k* copies of live values. Past 32 vector registers, spills.
- **A remainder loop** for `n mod k`, or a vector epilogue.

### 3.3 Variants
| Kind | What | LLVM |
| --- | --- | --- |
| Full unroll | constant trip count, loop disappears | `LoopUnrollPass` (full) |
| Partial / runtime unroll | unroll by *k*, remainder loop | `LoopUnrollPass` (runtime) |
| **Interleaving** | vectorizer unrolls the vector loop *k* times with *k* accumulators | `LoopVectorize`, interleave count; Ampere's tuning sets `MaxInterleaveFactor4` |
| Unroll-and-jam | unroll an outer loop, fuse the copies of the inner loop (register blocking for GEMM) | `LoopUnrollAndJamPass` |

Controls: `#pragma clang loop unroll_count(4)`, `#pragma clang loop interleave_count(4)`, `-funroll-loops`, `-mllvm -unroll-count=N`.

### 3.4 Real example: a dot product, with and without reassociation

```c
float dot(const float *a, const float *b, int n) {
  float s = 0;
  for (int i = 0; i < n; i++) s += a[i] * b[i];
  return s;
}
```

**`-O2 -mcpu=ampere1` (strict IEEE, no reassociation).** It vectorizes the multiply, but the sum must be added **in original order**:
```asm
.LBB0_5:
    ldr   q1, [x10], #16
    ldr   q2, [x11], #16
    fmul  v1.4s, v1.4s, v2.4s       // 4 products at once
    mov   s4, v1.s[1]
    fadd  s0, s0, s1                // then added one at a time,
    mov   s3, v1.s[2]
    mov   s2, v1.s[3]
    fadd  s0, s0, s4                // each waiting for the last:
    fadd  s0, s0, s3                // one serial chain of 4 fadds
    fadd  s0, s0, s2
    subs  x12, x12, #4
    b.ne  .LBB0_5
```
Recurrence: 4 × `fadd` latency 2 = **8 cycles per 4 elements**.

**`-O2 -ffast-math -mcpu=ampere1`.** Reassociation is allowed, so the vectorizer **interleaves by 4** (Ampere's `MaxInterleaveFactor4`), giving 4 vector accumulators `v0`–`v3`:
```asm
.LBB0_7:
    ldur  q4,  [x11, #-32]
    ldur  q5,  [x11, #-16]
    ldur  q16, [x12, #-32]
    fmla  v0.4s, v4.4s, v16.4s      // chain 0
    ldur  q17, [x12, #-16]
    ldr   q6,  [x11]
    ldr   q7,  [x11, #16]
    ldr   q18, [x12]
    ldr   q19, [x12, #16]
    fmla  v1.4s, v5.4s, v17.4s      // chain 1
    fmla  v2.4s, v6.4s, v18.4s      // chain 2
    fmla  v3.4s, v7.4s, v19.4s      // chain 3
    add   x11, x11, #64
    add   x12, x12, #64
    subs  x13, x13, #16
    b.ne  .LBB0_7
// after the loop: combine the 4 accumulators, then reduce across lanes once
    fadd  v0.4s, v1.4s, v0.4s
    fadd  v1.4s, v3.4s, v2.4s
    fadd  v0.4s, v1.4s, v0.4s
    faddp v0.4s, v0.4s, v0.4s
    faddp s0, v0.2s
```
Bounds per iteration (16 elements): recurrence = `fmla` latency **5**; resources = 8 loads ÷ 2 load pipes = **4**, ~16 µops ÷ 4 dispatch = 4. So about **5 cycles per 16 elements, vs 8 per 4**: roughly **6× faster**.

Two lessons:
- **Unrolling is what makes room for independent chains; reassociation is what allows them.**
- 4 accumulators is still recurrence bound on Ampere1 (it needs 10 to fill both FP pipes, per [[TableGen and Instruction Scheduling]] 2.3), but here the **loads** limit next: 2 loads per `fmla`.

---

## 4. Modulo scheduling (software pipelining)

### 4.1 Idea

Start a new iteration every **II** cycles (the **initiation interval**), before the previous ones finish, like an assembly line. Each iteration is split into **stages** of II cycles. In steady state, the kernel runs stage 1 of iteration *i+2*, stage 2 of *i+1* and stage 3 of *i* at the same time:

```
cycle →     0      II     2·II    3·II    4·II
iter 0:   [ S1 ] [ S2 ] [ S3 ]
iter 1:          [ S1 ] [ S2 ] [ S3 ]
iter 2:                 [ S1 ] [ S2 ] [ S3 ]
iter 3:                        [ S1 ] [ S2 ] [ S3 ]
          └ prologue ┘  └── kernel (repeats) ──┘ └ epilogue ┘
```

- **Prologue:** fills the pipeline (starts the first iterations).
- **Kernel:** the steady-state loop. One iteration's worth of work every II cycles, made of pieces from different iterations.
- **Epilogue:** drains the pipeline (finishes the last iterations).

Steady-state cost: **II cycles per iteration**, regardless of how long one iteration takes from start to finish.

### 4.2 The two lower bounds: MII = max(ResMII, RecMII)

**Resource bound:**
> **ResMII = max over resources ⌈uses per iteration ÷ units⌉** (dispatch width counts as a resource)

**Recurrence bound:** loop-carried dependence cycles.
> **RecMII = max over dependence cycles ⌈Σ latency ÷ Σ iteration distance⌉**

The distance is how many iterations later the value is used: `s = s + x` is distance 1.

### 4.3 Worked example: the vector dot-product loop on Ampere1

```asm
loop:
  ldr  q1, [x0, x8]
  ldr  q2, [x1, x8]
  fmla v0.4s, v1.4s, v2.4s      // v0 carried to the next iteration
  add  x8, x8, #16
  cmp  x8, x9
  b.ne loop
```

| | 1 accumulator | 4 accumulators (unrolled ×4) | 8 accumulators (unrolled ×8) |
| --- | --- | --- | --- |
| Loads ÷ 2 load pipes | 2 ÷ 2 = 1 | 8 ÷ 2 = **4** | 16 ÷ 2 = **8** |
| `fmla` ÷ 2 FP pipes | 1 ÷ 2 → 1 | 4 ÷ 2 = 2 | 8 ÷ 2 = 4 |
| µops ÷ 4 dispatch | 6 ÷ 4 → 2 | ~15 ÷ 4 → 4 | ~27 ÷ 4 → 7 |
| **ResMII** | 2 | 4 | **8** |
| **RecMII** (`fmla` 5, distance 1) | **5** | **5** | 5 |
| **II** | 5 | 5 | 8 |
| Cycles per original iteration (4 floats) | **5** | **1.25** | **1.0** |
| Limited by | recurrence | recurrence | **resources (loads)** |

Splitting the accumulator lowers the recurrence cost per element until the resources, here the **load pipes**, become the bottleneck. Past that point, more accumulators don't help.

### 4.4 The algorithm (iterative modulo scheduling, Rau 1994)

1. Build the dependence graph **including loop-carried edges** (with distance).
2. Compute **ResMII** from the scheduling model, and **RecMII** by finding the dependence cycles (Johnson's elementary-circuits algorithm in LLVM).
3. For II = MII, MII+1, …:
   - place each instruction at a cycle *t* that respects its dependences:
     `t(consumer) ≥ t(producer) + latency − II × distance`
   - track units in a **modulo reservation table (MRT)**: a unit used at cycle *t* is busy at slot *t mod II* in every iteration
   - if an instruction doesn't fit, backtrack (evict and retry) up to a budget; if that fails, try II + 1
4. Generate the prologue, kernel and epilogue.

**Modulo reservation table** for II = 2, two load pipes (L0, L1) and two FP pipes (X, Y):

| slot (cycle mod 2) | L0 | L1 | X | Y |
| --- | --- | --- | --- | --- |
| 0 | `ldr q1` (iter i+1) | `ldr q2` (iter i+1) | `fmla` (iter i) | |
| 1 | | | | |

The kernel contains instructions from **different iterations**, which is why the loads (i+1) and the `fmla` (i) share slot 0.

### 4.5 The register problem
A value that lives longer than II cycles is overwritten by the next iteration's copy before its last use. Two fixes:
- **Modulo variable expansion:** unroll the kernel and rename registers. This costs code size.
- **Rotating registers** (IA-64, some DSPs): hardware renames registers automatically every iteration.

So software pipelining **raises register pressure**, the same tension as in list scheduling. LLVM uses **Swing Modulo Scheduling** (Llosa et al.), which orders nodes to keep values' lifetimes short.

### 4.6 Real example: LLVM's MachinePipeliner on Ampere1

The scalar dot product (`-fno-vectorize`), with the pipeliner switched on:
```bash
llc -O2 -mtriple=aarch64-linux-gnu -mcpu=ampere1 -aarch64-enable-pipeliner -debug-only=pipeliner dot.ll
```
Loop body: two post-increment loads `ldr s, [xN], #4`, one `fmadd s0, s1, s2, s0`, one `subs`, one `b.ne`.

```
calculateResMII:
MII = 2 MAX_II = 12 (rec=2, res=2)
  Rec NodeSet Num nodes 3 rec 2 ...   PHI → LDRSpost → COPY     (pointer a)
  Rec NodeSet Num nodes 3 rec 2 ...   PHI → LDRSpost → COPY     (pointer b)
  Rec NodeSet Num nodes 3 rec 2 ...   PHI → SUBSXri → COPY      (counter)
  Rec NodeSet Num nodes 2 rec 1 ...   PHI → FMADDSrrr           (the sum)
Schedule Found? 1 (II=2)
```
It then emitted **two prologue blocks**, a kernel where the `fmadd` uses values loaded by the *previous* iteration's loads, and an epilogue: the shape in 4.1.

> **Observed discrepancy:** the pipeliner scored the `fmadd` recurrence as **rec 1**, but `fmadd` latency on Ampere1 is 5. `llvm-mca` on the same loop reports **5 cycles per iteration** (`Total Cycles: 5007` for 1000 iterations). So the true RecMII here is 5, and the hardware runs the kernel at 5 cycles, not 2. It looks like the loop-carried edge through the φ isn't charged the full producer latency in this build. This is worth checking in `SwingSchedulerDAG` before trusting the pipeliner's II on reductions, and it's a good example of why models and heuristics need validating.

### 4.7 In LLVM
- `MachinePipeliner` runs on Machine IR before register allocation, on single-block loops.
- Hexagon, PowerPC, ARM, RISC-V, AMDGPU and AArch64 all add the pass, but several only behind a flag or subtarget tuning (e.g. `-amdgpu-enable-pipeliner`). On **AArch64 it's off** unless you pass `-aarch64-enable-pipeliner`. Out-of-order AArch64 cores already overlap iterations dynamically, as long as independent work exists.
- Flags: `-pipeliner-force-ii=N`, `-pipeliner-max-stages=N`, `-debug-only=pipeliner`, `#pragma clang loop pipeline(disable)`.
- Where it matters: **in-order and VLIW cores** (DSPs, accelerator control or vector cores), where nothing in hardware overlaps iterations for you.

### 4.8 Modulo scheduling vs loop unrolling

Both overlap work from different loop iterations. They differ in **how** they do it and **what remains at the loop's back edge**.

| | Loop unrolling | Modulo scheduling |
| --- | --- | --- |
| What it does | copies the body *k* times into one bigger iteration | starts a new iteration every **II** cycles, before earlier ones finish |
| Overlap | only **within** the unrolled body | **across** iterations, continuously |
| At the back edge | the pipeline **drains**: the next trip starts from scratch | **no drain**: the kernel already holds pieces of the next iterations |
| Code | *k* copies of the body plus a remainder loop | one kernel plus a prologue and an epilogue (plus some copies if registers need renaming) |
| Startup cost paid | once per unrolled trip | once per loop |
| A schedule decision? | no: a transformation; the list scheduler then orders the bigger block | yes: it **is** the scheduler, working at the loop level |
| Breaks a reduction chain? | no, not by itself (needs reassociation for separate accumulators) | no; RecMII still applies |

**Example:** a loop body of `load → fmadd → store` on `ampere1`: load 4 cycles, `fmadd` 5, store 1.

- **Unrolled ×4 and list-scheduled:** the scheduler hoists all 4 loads to the top. Then the first `fmadd` still waits 4 cycles for its load, and the last store waits for the last `fmadd`. Each unrolled trip pays roughly the full load → `fmadd` → store latency (~10 cycles) once, spread over 4 elements. **It then pays it again on the next trip**, because nothing from trip 2 starts until trip 1's code is done (in a static, in-order schedule).
- **Modulo scheduled:** the kernel issues the load for iteration *i+2*, the `fmadd` for *i+1* and the store for *i* in the same II. The latency is paid **once in the prologue**, and in steady state every II cycles finishes one element. No drain at the back edge.

```
Unrolled ×4, trip after trip:
  [ L L L L · · · F F F F · · · · S S S S ][ L L L L · · · F F F F … ]
                                           ↑ ramps up again every trip

Modulo scheduled (stages from different iterations overlap):
  prologue: L₀  L₁F₀ ...
  kernel:   L(i+2) F(i+1) S(i)   L(i+3) F(i+2) S(i+1)   …   ← never empties
```

**They're often used together:**
- **Fractional II:** II must be a whole number of cycles. If ResMII is 1.5, unroll by 2 and modulo schedule with II = 3 for 2 iterations.
- **Register renaming:** a value that lives longer than II gets overwritten by the next iteration's copy before its last use. Unrolling the kernel lets each copy use its own register (modulo variable expansion, 4.5).
- **Reductions:** unroll with separate accumulators (needs reassociation, 3.4) to lower RecMII, then modulo schedule what's left.

**On an out-of-order core like AmpereOne**, the hardware does a dynamic version of modulo scheduling: the reorder buffer starts iteration *i+1*'s loads while *i*'s `fmadd` is still running, so the back edge doesn't drain. That's why LLVM's software pipeliner is off by default on AArch64 (4.7), while unrolling and interleaving stay on: they still cut overhead and create independent chains for the hardware to overlap.

### 4.9 A modulo-scheduled loop written by hand in C

The pipeliner works on machine instructions, but the transformation is easier to see in C. All three versions below were checked against the plain loop for every `n` from 0 to 64.

**The original loop.** There's no loop-carried dependence, so RecMII = 0 and only resources and latency matter:
```c
void affine_ref(float *y, const float *x, float a, float b, int n) {
    for (int i = 0; i < n; i++) 
	    y[i] = a * x[i] + b;
}
```
Split each iteration into three operations: **L** = load `x[i]`, **C** = compute `a*x + b`, **S** = store `y[i]`.

#### Version 1: three stages, one slot apart
Iteration *i* does L at slot *i*, C at slot *i+1* and S at slot *i+2*. One slot is one II.
```
slot:      0     1     2      3      …    n      n+1
iter 0:    L0    C0    S0
iter 1:          L1    C1     S1
iter 2:                L2     C2     S2
…
           └prologue┘  └── kernel: S(k-2) C(k-1) L(k) ──┘  └epilogue┘
```
```c
void affine_pipelined(float *restrict y, const float *restrict x,
                      float a, float b, int n) {
    if (n < 2) { 
	    if (n == 1)
		    y[0] = a * x[0] + b;
		return;
	}
	
    /* prologue: fill the pipeline */
    float xv = x[0];                 /* slot 0: L(0)        */
    float t  = a * xv + b;           /* slot 1: C(0)        */
    xv = x[1];                       /*         L(1)        */
    /* kernel: slot k does S(k-2), C(k-1), L(k) */
    for (int k = 2; k < n; k++) {
        y[k - 2] = t;                /* S(k-2) */
        t  = a * xv + b;             /* C(k-1) */
        xv = x[k];                   /* L(k)   */
    }
    /* epilogue: drain the pipeline */
    y[n - 2] = t;                    /* slot n:   S(n-2)    */
    t = a * xv + b;                  /*           C(n-1)    */
    y[n - 1] = t;                    /* slot n+1: S(n-1)    */
}
```
How to read it:
- **The kernel body mixes three different iterations.** `y[k-2]`, `a*xv+b` (for iteration k-1) and `x[k]` don't depend on each other inside one kernel trip. A scheduler, or VLIW hardware, can issue all three in the same cycle. That's the whole point: the load's latency overlaps with the previous element's compute and the one before that's store.
- **The kernel is written in reverse stage order (S, then C, then L)** so each statement reads a register *before* the next one overwrites it. `y[k-2] = t` stores the old `t` before `t` is recomputed, and `t = a*xv+b` uses the old `xv` before the new load replaces it. In machine code the scheduler gets the same effect from latencies: an instruction reads its operands at issue, before a later write lands.
- **Prologue and epilogue** are the partial kernels at either end: the first two slots have no S yet, and the last two slots have no new L.
- **The trip count shrinks by stages − 1 = 2.** The kernel runs `n - 2` times, and loops shorter than the pipeline (`n < 2` here) need a separate path. Real pipeliners do the same thing with a runtime trip-count check that falls back to the original loop.
- **`restrict` is what makes it legal.** Loading `x[k]` before storing `y[k-2]` reorders a load above an earlier iteration's store. That's only safe if `x` and `y` don't overlap: it's a memory dependence question (see [[Data Dependence Graph (DDG)]]).

#### Version 2: a longer load latency needs more stages and more registers
Now suppose a load takes two slots to return (on `ampere1` a load is 4 cycles, so with II = 2 that's 2 slots). Iteration *i* does L at slot *i*, C at *i+2* and S at *i+3*. Now **two loads are in flight at once**, so the kernel needs two registers for them, `xa` (older) and `xb` (newer):
```c
void affine_pipelined_lat2(float *restrict y, const float *restrict x,
                           float a, float b, int n) {
    if (n < 3) { affine_ref(y, x, a, b, n); return; }
    /* prologue */
    float xa = x[0];                 /* slot 0: L(0)              */
    float xb = x[1];                 /* slot 1: L(1)              */
    float t  = a * xa + b;           /* slot 2: C(0)              */
    xa = xb;  xb = x[2];             /*         rotate, L(2)      */
    /* kernel: slot k does S(k-3), C(k-2), L(k) */
    for (int k = 3; k < n; k++) {
        y[k - 3] = t;                /* S(k-3) */
        t  = a * xa + b;             /* C(k-2) */
        xa = xb;                     /* rotate the in-flight loads */
        xb = x[k];                   /* L(k)   */
    }
    /* epilogue */
    y[n - 3] = t;  t = a * xa + b;   /* slot n:   S(n-3), C(n-2)  */
    y[n - 2] = t;  t = a * xb + b;   /* slot n+1: S(n-2), C(n-1)  */
    y[n - 1] = t;                    /* slot n+2: S(n-1)          */
}
```
- **A loaded value lives longer than one II,** so one register isn't enough: the next iteration's load would overwrite it before C reads it. That's the register problem from 4.5.
- **`xa = xb` is a software register rotation.** IA-64-style rotating registers do this in hardware for free.

#### Version 3: modulo variable expansion (unroll the kernel, rename, no copies)
Instead of copying `xa = xb` every slot, unroll the kernel ×2 and let the two registers **swap roles**:
```c
    for (; k + 1 < n; k += 2) {
        y[k - 3] = t;  t = a * xa + b;  xa = x[k];       /* slot k:   S(k-3) C(k-2) L(k)   */
        y[k - 2] = t;  t = a * xb + b;  xb = x[k + 1];   /* slot k+1: S(k-2) C(k-1) L(k+1) */
    }
    if (k < n) {  /* one leftover kernel slot */
        y[k - 3] = t;  t = a * xa + b;  xa = xb;  xb = x[k];
    }
    /* then the same epilogue as version 2 */
```
- The unroll factor is ⌈longest lifetime ÷ II⌉, here 2.
- The cost is code size plus a leftover slot when the kernel count is odd. That's the trade-off described in 4.5.

#### Summary
| | Version 1 | Version 2 | Version 3 |
|---|---|---|---|
| Stages | 3 | 4 (L, wait, C, S) | 4 |
| Iterations in flight | 3 | 4 | 4 |
| Registers for loaded values | 1 | 2 + a copy each slot | 2, no copy |
| Minimum `n` for the pipelined path | 2 | 3 | 3 |

More stages hide more latency, but they need more registers and longer prologue and epilogue code, and short loops never reach the kernel. These are the same trade-offs `MachinePipeliner` weighs (`-pipeliner-max-stages`).

**Will the compiler keep the hand schedule?** On an out-of-order core like AmpereOne it doesn't matter much: the hardware overlaps iterations of the original loop anyway (4.8). Clang may also vectorize or reorder the C code. Writing it by hand pays off on in-order or VLIW targets, in DSP and accelerator kernels, and in GPU code. There the same idea appears as **multi-buffering**: in a GEMM's K loop, issue the async copies (`cp.async`, TMA) for the next one or two tiles while the tensor cores compute on the current tile. Triton's `num_stages` sets how many tiles are in flight, which is the stage count of that software pipeline.

---

## 5. If-conversion

**Idea:** turn a **control dependence** (a branch) into a **data dependence** (a select or predicated instruction), so a diamond of blocks becomes straight-line code.

```
    if (c) r = a; else r = b;          →          r = c ? a : b      // csel
    ┌──cond──┐
    then  else
    └──join──┘
```

### 5.1 Why
- **No misprediction:** a mispredicted branch costs ~10 cycles on Ampere1 (`MispredictPenalty = 10`) and 14–19 on Apple cores.
- **Bigger blocks:** the list scheduler and modulo scheduler see one region.
- **Vectorization:** a loop body with a branch can't be vectorized directly. Converting it to selects (`bsl`/`bif` in NEON) or predication (SVE) makes it vectorizable.
- **Graph capture:** it's the same move as `torch.where(c, a, b)` instead of a Python `if` on tensor data. The graph stays a pure data-dependence graph.

### 5.2 The cost and the legality rules
- **Both sides always execute.** This only pays off when the sides are short and the branch is **unpredictable**. A well-predicted branch is nearly free, while `csel` adds the *slower* side's latency to the critical path.
- **Speculating a side must be safe:** no stores, calls or side effects; **no possible fault** (a load from an address that might be invalid, a divide that might be by zero); no volatile accesses.

### 5.3 AArch64 tools
| Instruction | Meaning |
| --- | --- |
| `csel x0, x1, x2, cc` | x0 = cc ? x1 : x2 |
| `csinc` / `csinv` / `csneg` | x0 = cc ? x1 : (x2 + 1 / ~x2 / −x2) |
| `cset`, `cinc`, `cneg` | aliases: 0/1 flag, conditional increment, conditional negate |
| `ccmp` / `ccmn` | **conditional compare**: `a && b` conditions without a branch |
| `fcsel` | floating-point select |
| `bsl` / `bit` / `bif` | NEON per-lane select |
| SVE predicates (`p0`–`p15`) | full **predication**: per-lane, on nearly every instruction (`fmla z0.s, p0/m, ...`) |

See [[AArch64 Condition Codes]].

### 5.4 Real examples (`-O2 -mcpu=ampere1`)

**A clamp becomes `csel`:**
```c
long clamp_add(long x, long y, long lim) {
  long s = x + y;
  if (s > lim) s = lim;
  return s;
}
```
```asm
    add   x8, x1, x0
    cmp   x8, x2
    csel  x0, x8, x2, lt        // no branch
    ret
```

**Two different operations on each side: the compiler finds a cheaper form**
```c
long pick(long c, long a, long b) {
  long r;
  if (c) r = a + b;
  else   r = a - b;
  return r;
}
```
```asm
    cmp   x0, #0
    cneg  x8, x2, eq            // x8 = (c == 0) ? -b : b
    add   x0, x8, x1            // a + x8: one add instead of add + sub + csel
    ret
```
Instead of computing both `a + b` and `a − b` and selecting, it rewrote the select as `a + (c ? b : −b)`.

**An expensive, faulting side keeps its branch:**
```c
long costly(long c, long *p, long a) {
  if (c) return a / p[0] + a / p[1];
  return a;
}
```
```asm
    cbz   x0, .LBB2_2           // branch kept
    ldr   x8, [x1]
    ldr   x9, [x1, #8]
    sdiv  x8, x2, x8
    sdiv  x9, x2, x9
    add   x2, x9, x8
.LBB2_2:
    mov   x0, x2
    ret
```
It can't be converted: the loads might fault when `c` is 0, a divide by zero could trap, and two 34-cycle divides would cost far more than a mispredict.

### 5.5 In LLVM
| Pass | Level | What it does |
| --- | --- | --- |
| **SimplifyCFG** | IR | folds small diamonds into `select`s; speculates cheap, safe instructions (`-phi-node-folding-threshold`, `-two-entry-phi-node-folding-threshold`) |
| **LoopVectorize** | IR | if-converts loop bodies into masked/select vector code |
| **`EarlyIfConversion`** | Machine IR, before RA | decides using the **scheduling model**: compares the critical path with and without the branch, against `MispredictPenalty` |
| **`AArch64ConditionalCompares`** | Machine IR | turns `if (a && b)` branch chains into `cmp` + `ccmp` + one branch |
| **`SelectOptimize`** | IR, the reverse | converts `select`s **back into branches** when the condition is predictable and a side is expensive. `ampere1b`/`ampere1c` turn it on (`FeatureEnableSelectOptimize`, `FeaturePredictableSelectIsExpensive`) |
| **`IfConversion`** | Machine IR, late | full predication for targets with predicated instructions (32-bit ARM, Hexagon) |

---

## 6. Where these techniques matter: Hexagon (VLIW) vs AmpereOne

**Hexagon is Qualcomm's DSP architecture**, the digital signal processor inside Snapdragon chips, and an LLVM backend target (`llvm/lib/Target/Hexagon`). It's used for audio, voice, camera and image processing, sensor processing, modem work, and **on-device AI inference**. Qualcomm's "Hexagon NPU" grew out of this DSP, with large vector and tensor units added.

It's a **VLIW** machine, the opposite design point from AmpereOne:

| | Hexagon (VLIW, in-order) | AmpereOne (out-of-order superscalar) |
| --- | --- | --- |
| Who finds the parallelism | **the compiler**: it groups up to 4 instructions into a **packet** that issues together | the hardware, at run time (reorder buffer, renaming) |
| Stalls | in-order: a dependent instruction that isn't ready stalls the packet | hidden by reordering, within the window |
| Branches | static scheduling matters a lot; predication and hardware loops are common | branch predictor plus speculation |
| Compiler techniques that pay off | **software pipelining**, packetization, predication, if-conversion | unrolling and interleaving for independent chains; scheduling mostly for pressure and fusion |
| Latency hiding across threads | **hardware multithreading**: several threads take turns, which hides latency without OoO | OoO window |

That's why, in LLVM:
- **`MachinePipeliner` was originally written for Hexagon** and is enabled there, but off by default on AArch64 (4.7).
- Hexagon has a **packetizer** pass (`HexagonVLIWPacketizer`) that bundles independent instructions. That's the compiler doing what AmpereOne's dispatch hardware does.
- It has **hardware loops** (`loop0`/`loop1`: zero-overhead loop counters, no compare and branch), which suit the pipeliner's prologue/kernel/epilogue structure.
- **HVX** (Hexagon Vector eXtensions) adds 1024-bit vector registers for image and ML work; newer versions add matrix/tensor units.

**Why it matters for an AI-accelerator compiler role:** many AI accelerators look more like Hexagon than like AmpereOne: in-order or VLIW control cores, wide vector or matrix units, explicit local memories, and the compiler responsible for the schedule. On such hardware, the techniques in this note that are optional on an out-of-order CPU (modulo scheduling, superblocks, predication and if-conversion, careful register and memory planning) become central.

Question to ask: *"Is the accelerator's control core in-order or VLIW, and does the compiler do the static scheduling?"*

---

## 7. How good is an out-of-order core at avoiding stalls?

Very good at short, independent latencies, and not much help with dependency chains, long cache misses or mispredictions. The key number is how far ahead it can look.

### 7.1 How far ahead: the window

An out-of-order core can only overlap work that's inside its **reorder buffer (ROB)**. From the scheduling models:

| | ROB (`MicroOpBufferSize`) | Dispatch width | Lookahead ≈ ROB ÷ width |
| --- | ---: | ---: | ---: |
| `ampere1` | 192 µops | 4 | **~48 cycles** |
| `ampere1c` (N3 model) | 160 µops | 5 | ~32 cycles |

While one instruction waits, the core keeps dispatching younger instructions until the ROB is full, roughly 48 cycles of work on `ampere1`. **A stall shorter than that can be hidden, if the window contains independent work. A longer one can't:** the ROB fills, dispatch stops, and the core stalls.

It's Little's law again: to hide latency L at dispatch width W, the window needs about L × W independent micro-ops.

### 7.2 What it hides well

| Stall | Typical cost | Hidden? |
| --- | ---: | --- |
| L1 hit (load-use) | 4–6 cycles | **yes**, with independent work nearby |
| FP / FMA latency | 4–5 cycles | **yes**, if there are independent chains |
| L2 hit | ~10–15 cycles | **mostly** |
| Small loops' back edges | — | **yes**: the next iteration starts before the current one finishes (dynamic software pipelining, 4.8) |
| Predictable branches | ~0 | **yes**: speculation past them (the dynamic superblock, 2.4) |
| A poor static instruction order | — | **mostly**: why scheduling matters less than on Hexagon (section 6) |

### 7.3 What it can't hide

1. **True dependency chains.** The critical path is a hard limit. On an M2 Pro, 1 accumulator was 16× slower than 16, on one of the widest out-of-order cores there is ([[TableGen and Instruction Scheduling]] 2.3).
2. **Long cache misses.** A DRAM access is roughly 100+ ns, about 300 cycles at 3 GHz, far beyond a ~48-cycle window. The ROB fills behind the missing load and the core stalls. The core's real strength here is **memory-level parallelism**: if several independent misses are in the window, they overlap, up to the number of outstanding-miss buffers. A pointer chase, where each load's address depends on the previous one, gets none of that.
3. **Branch mispredictions.** ~10 cycles on `ampere1` (`MispredictPenalty`), plus all the wrong-path work is discarded. A full window makes a mispredict *more* expensive.
4. **Front-end stalls.** I-cache and iTLB misses, decode limits: if instructions don't arrive, there's nothing to reorder.
5. **Running out of resources:** ROB entries, scheduler queues, load/store queue, physical registers. A burst of loads fills the load queue long before the ROB.
6. **Serializing instructions:** barriers (`dmb`, `dsb`, `isb`), some system-register accesses, atomics, and acquire/release ordering limit reordering.

### 7.4 What that means for the compiler on AmpereOne

The compiler's job shifts from ordering instructions to **giving the hardware independent work**:
- **Shorten and split chains:** multiple accumulators, reassociation, interleaving (3.4).
- **Expose memory-level parallelism:** independent loads early, software prefetch for long-stride access, data layout that avoids pointer chasing.
- **Avoid mispredicts:** if-conversion of unpredictable branches, but convert back when the branch is predictable (`SelectOptimize`, 5.5).
- **Keep loops small:** fit the loop buffer (`LoopMicroOpBufferSize`) and the I-cache.
- **Control register pressure:** spills add loads and stores that use window and load/store queue entries.

LLVM's scheduler uses this directly. With a large `MicroOpBufferSize` it treats latency as a soft constraint, assuming the hardware will cover it. In loops, `GenericScheduler` checks whether the loop's latency fits in the buffer (`IsAcyclicLatencyLimited`) and only then schedules aggressively for latency.

### 7.5 Loop buffer vs reorder buffer

They're two different buffers at opposite ends of the pipeline. Instructions pass through the loop buffer first and then into the ROB.

```
 FRONT END                                   BACK END
 fetch → decode → [loop buffer / µop queue] → rename/dispatch → [ ROB ] → execute → retire
                    LoopMicroOpBufferSize                       MicroOpBufferSize
                    ampere1: 32                                 ampere1: 192
```

| | Loop buffer (`LoopMicroOpBufferSize`) | Reorder buffer (`MicroOpBufferSize`) |
| --- | --- | --- |
| Where | **front end**, after decode | **back end**, from dispatch to retirement |
| Holds | already-decoded µops of a **small loop body** | **every in-flight µop**, until it retires in program order |
| Purpose | replay the loop without fetching and decoding it again: saves power and front-end bandwidth, removes the bubble at the taken back-edge branch | out-of-order execution: lets younger independent µops run while older ones wait; keeps exceptions precise |
| If it's too small | the loop doesn't fit, so it runs from the normal fetch/decode path (slower, more power) | less lookahead: shorter stalls are enough to fill it and stall the core (~48 cycles on `ampere1`, 7.1) |
| `ampere1` | 32 ("Instruction queue size") | 192 ("re-order buffer size") |
| `ampere1c` (N3 model) | 16, with the note "Copied from Cortex-A57" | 160, "Copied from N2" |

**How they relate:**
- **The loop buffer feeds the ROB.** A small hot loop replayed from the loop buffer keeps dispatch supplied at full width every cycle, so the ROB stays full of useful work. The ROB then overlaps many iterations of that loop at once: 192 µops is about 6 iterations of a 32-µop loop in flight.
- **They limit different things:** the loop buffer limits how fast the front end can **supply** µops; the ROB limits how far ahead the back end can **look**.
- **The sizes are independent design choices.** The loop buffer is small, because a loop has to fit in it entirely to benefit. The ROB is large, because more lookahead hides more latency.

**How LLVM uses each one:**
- **`MicroOpBufferSize`** goes to the **machine scheduler**. If it's greater than 1, the core is out of order, so latency is a soft constraint. In loops it's used to decide whether the latency is already covered by the hardware (`IsAcyclicLatencyLimited`, 7.4).
- **`LoopMicroOpBufferSize`** goes to the **loop unroller**. From the comment in `MCSchedule.h`: *"the optimal number of micro-ops in a loop body. A loop may be partially unrolled to bring the count of micro-ops in the loop body closer to this number."* In `BasicTTIImpl.h` it becomes `UP.PartialThreshold`, the size budget for partial and runtime unrolling (section 3). AArch64 doubles it for inner loops (`L->getLoopDepth() > 1`, `AArch64TargetTransformInfo.cpp`).

So on `ampere1`, unrolling aims for loop bodies of about 32 µops, roughly 64 for inner loops: big enough to cut loop overhead and create independent chains, small enough to keep running from the loop buffer.

`ampere1c`'s 16 comes from a 2014 core, Cortex-A57. That's another borrowed value that changes real compiler decisions: it halves the unroll budget for any code compiled with `-mcpu=ampere1c`.

---

## 8. Interview answers

- **Why schedule beyond one block?** Blocks are short, so there's little to overlap. You need a larger region (trace, superblock, unrolled body, overlapped iterations) or fewer branches (if-conversion).
- **Trace vs superblock?** Both schedule a hot path as one block. A trace can be entered from the side, which needs compensation code; a superblock has a single entry, created by tail duplication, so only exits need care.
- **When can you hoist an instruction above a branch?** When its result is dead (or renamed) on the other path, it can't fault, and it has no side effects. Loads usually need hardware support (speculative loads) or proof that the address is valid.
- **What does unrolling buy, and what doesn't it buy?** Lower overhead, a bigger block, load pairing. It does *not* break a reduction chain by itself: that needs reassociation (fast-math for floats). Costs: code size, register pressure, a remainder loop.
- **What's II and what bounds it?** Cycles between starting consecutive iterations. ResMII = max ⌈uses ÷ units⌉; RecMII = max ⌈latency ÷ distance⌉ over loop-carried cycles; II ≥ max of the two. A dot product on Ampere1 goes from recurrence bound (II 5 with one accumulator) to load bound (8 cycles for 8 iterations with eight).
- **Modulo scheduling vs unrolling?** Unrolling makes the loop body bigger so a block scheduler can overlap within it, but each unrolled trip still ramps up and drains. Modulo scheduling overlaps successive iterations directly, so the pipeline stays full across the back edge. Neither breaks a loop-carried chain by itself.
- **How good is an out-of-order core at avoiding stalls?** It hides stalls up to about its window, ROB size ÷ dispatch width, about 48 cycles on AmpereOne, provided there's independent work. It can't break true dependency chains, can't hide DRAM latency except by overlapping independent misses, and pays extra on mispredicts. So on out-of-order cores the compiler's job is to create independence and memory-level parallelism, not to order every instruction.
- **Why is software pipelining off on AArch64 by default?** Out-of-order cores overlap iterations in hardware as long as the code has independent chains. It matters for in-order and VLIW hardware, where nothing else does it.
- **When is if-conversion a win?** Short sides, unpredictable condition, nothing on the speculated side that can fault or has side effects. LLVM decides with the scheduling model (`EarlyIfConversion`) and can undo it when the branch is predictable (`SelectOptimize`, on for `ampere1b`/`ampere1c`).
