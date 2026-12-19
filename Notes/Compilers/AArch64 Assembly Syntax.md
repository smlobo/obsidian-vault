# AArch64 Assembly Syntax

Quick reference for reading compiler output (`clang -O2 -S`, `objdump -d`). GNU/LLVM syntax: **destination first**, `//` comments, `#` before immediates (optional in LLVM).

Related: [[AArch64 LLVM Backend]], [[x64 SPARC AArch64]], [[AArch64 Calling Convention and Stack Frame]], [[AArch64 Load Store Addressing Modes]]

## Registers

| Name                   | Meaning                                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `x0`–`x30`             | 64-bit general registers. `w0`–`w30` are their low 32 bits (writing `wN` zeroes the top half)                       |
| `x0`–`x7`              | Arguments and return value (`x8` = indirect result address)                                                         |
| `x9`–`x15`             | Caller-saved temporaries                                                                                            |
| `x19`–`x28`            | Callee-saved                                                                                                        |
| `x29` / `fp`           | Frame pointer                                                                                                       |
| `x30` / `lr`           | Link register (return address, set by `bl`)                                                                         |
| `sp`                   | Stack pointer, must stay 16-byte aligned                                                                            |
| `xzr` / `wzr`          | Zero register: reads 0, writes discarded. Same encoding as `sp`; the instruction decides which                      |
| `v0`–`v31`             | 128-bit SIMD/FP. Scalar views: `q` 128, `d` 64, `s` 32, `h` 16, `b` 8 bits. `v8`–`v15` low 64 bits are callee-saved |
| `z0`–`z31`, `p0`–`p15` | SVE vectors (length set by hardware, 128–2048 bits) and predicates                                                  |
| `nzcv`                 | Flags: Negative, Zero, Carry, oVerflow                                                                              |

## Load / store

Load/store architecture: only `ldr`/`str` family touch memory; ALU ops work on registers.

```asm
ldr   x0, [x1]            // x0 = *(u64*)x1
ldr   w0, [x1, #4]        // 32-bit load from x1+4 (immediate offset)
ldr   x0, [x1, x2, lsl #3]// x0 = x1[x2] for 8-byte elements (scaled register offset)
ldr   x0, [x1, #8]!       // pre-index:  x1 += 8, then load
ldr   x0, [x1], #8        // post-index: load, then x1 += 8 (pointer walk)
ldrb  w0, [x1]            // zero-extend byte (ldrh = halfword)
ldrsb x0, [x1]            // sign-extend byte (ldrsh, ldrsw likewise)
ldr   x0, =label          // pseudo: load address/constant from literal pool
str   x0, [sp, #16]       // store
strb  w0, [x1]            // store low byte
ldp   x29, x30, [sp], #16 // load pair (epilogue idiom)
stp   x29, x30, [sp, #-16]! // store pair (prologue idiom)
ldr   q0, [x0]            // 128-bit load into a SIMD register
ldar  x0, [x1]            // load-acquire (stlr = store-release)
ldxr  x0, [x1]            // load-exclusive (stxr = store-exclusive), LL/SC loop
ldadd x2, x0, [x1]        // LSE atomic: x0 = *x1; *x1 += x2 (ARMv8.1)
```

Addresses of globals take two instructions (PC-relative, ±4 GB):

```asm
adrp  x0, table           // 4 KB page of table
add   x0, x0, :lo12:table // + offset within the page
```

## Move

```asm
mov   x0, x1              // alias of orr x0, xzr, x1
mov   x0, #42             // small immediate
movz  x0, #0x1234, lsl #16// zero the rest, place 16 bits at shift 16
movk  x0, #0x5678         // keep the rest, insert 16 bits (build 64-bit constants)
movn  x0, #0              // move NOT: x0 = ~0 = -1
mov   v0.16b, v1.16b      // SIMD register copy
fmov  d0, x0              // raw bits GPR -> FP register
fmov  s0, #1.0            // small FP immediate
```

A 64-bit constant can take up to four instructions (`movz` + three `movk`), or one load from a literal pool.

## Integer arithmetic and logic

Three operands: `op dst, src1, src2`. The second source can be shifted or extended for free.

```asm
add   x0, x1, x2          // x0 = x1 + x2
add   x0, x1, #1          // 12-bit immediate (optionally lsl #12)
add   x0, x1, x2, lsl #2  // x0 = x1 + (x2 << 2), address arithmetic
add   x0, x1, w2, sxtw    // sign-extend w2 to 64 bits, then add
sub   x0, x1, x2
neg   x0, x1
adds  x0, x1, x2          // "s" suffix: also sets NZCV
mul   x0, x1, x2
madd  x0, x1, x2, x3      // x0 = x3 + x1*x2 (mul is madd with xzr)
msub  x0, x1, x2, x3      // x0 = x3 - x1*x2 (used for remainder)
smulh x0, x1, x2          // high 64 bits of signed 128-bit product
sdiv  x0, x1, x2          // signed divide (udiv unsigned). No remainder instruction
and   x0, x1, #0xff       // logical immediates are bitmask patterns, not any value
orr   x0, x1, x2
eor   x0, x1, x2          // xor
bic   x0, x1, x2          // x1 & ~x2
lsl   x0, x1, #3          // shifts: lsl, lsr, asr, ror
ubfx  x0, x1, #4, #8      // extract 8 bits starting at bit 4
clz   x0, x1              // count leading zeros (rbit, rev = byte reverse)
```

## Compare, branch, conditional select

Conditions: `eq ne` · signed `lt le gt ge` · unsigned `lo ls hi hs` · `mi pl vs vc`.

```asm
cmp   x0, x1              // subs xzr, x0, x1: set flags only
cmn   x0, #1              // compare negative (adds)
tst   x0, #1              // ands xzr: test bits
b.lt  .Lloop              // conditional branch on flags
b     .Lend               // unconditional
cbz   x0, .Lzero          // branch if x0 == 0 (cbnz), no flags used
tbnz  x0, #63, .Lneg      // branch if bit 63 set (tbz)
bl    func                // call: lr = return address
blr   x8                  // indirect call
br    x9                  // indirect jump (switch tables)
ret                       // return to lr
```

**Conditional select** instead of branches (no `cmov` name, the `cs*` family):

```asm
csel  x0, x1, x2, lt      // x0 = lt ? x1 : x2
csinc x0, x1, x2, eq      // x0 = eq ? x1 : x2 + 1
csneg x0, x1, x1, ge      // x0 = ge ? x1 : -x1   (abs)
cset  w0, gt              // w0 = gt ? 1 : 0       (bool from compare)
csetm x0, ne              // x0 = ne ? -1 : 0      (mask)
cinc  x0, x1, hi          // x0 = hi ? x1 + 1 : x1
ccmp  x2, x3, #0, eq      // if eq: compare x2,x3; else set nzcv=0 (chained a && b)
fcsel d0, d1, d2, mi      // FP select
```

## Floating point (scalar)

Uses the low lanes of `v` registers: `d` = double, `s` = float, `h` = half.

```asm
fadd  d0, d1, d2
fsub  s0, s1, s2
fmul  d0, d1, d2
fdiv  d0, d1, d2
fmadd d0, d1, d2, d3      // d0 = d3 + d1*d2, fused (one rounding)
fneg  d0, d1              // fabs, fsqrt, fmin, fmax, fminnm, fmaxnm
fcmp  d0, d1              // sets NZCV (unordered sets C and V)
fcmp  d0, #0.0
fcvt  s0, d0              // double -> float (also h <-> s/d)
scvtf d0, x0              // signed int -> double (ucvtf unsigned)
fcvtzs x0, d0             // double -> signed int, round toward zero (C cast)
frintn d0, d1             // round to nearest even, stays FP (frintm/p/z)
```

## NEON (Advanced SIMD, fixed 128-bit)

Arrangement suffix = lanes × element: `.16b .8b .8h .4h .4s .2s .2d`. Lane access `v0.s[1]`.

```asm
ld1   {v0.4s}, [x0]       // load 4 floats (ld1 {v0.4s, v1.4s} = 2 registers)
ld1   {v0.4s}, [x0], #16  // post-increment
ld2   {v0.4s, v1.4s}, [x0]// de-interleave pairs (ld3/ld4: RGB, RGBA)
st1   {v0.4s}, [x1]
fadd  v0.4s, v1.4s, v2.4s // 4 float adds
fmla  v0.4s, v1.4s, v2.4s // v0 += v1 * v2 (fused, accumulate in place)
fmla  v0.4s, v1.4s, v2.s[0] // by-element: broadcast lane 0 of v2 (GEMM inner loop)
add   v0.4s, v1.4s, v2.4s // integer lanes
dup   v0.4s, w0           // broadcast scalar to all lanes
dup   v0.4s, v1.s[2]      // broadcast a lane
ins   v0.s[1], w0         // insert scalar into a lane (mov alias)
umov  w0, v0.s[1]         // extract lane to GPR
faddp v0.4s, v1.4s, v2.4s // pairwise add
faddp s0, v0.2s           // add the 2 lanes of v0 into a scalar
addv  s0, v0.4s           // across-lanes sum (integer; fmaxv/fminv for float)
fcmgt v0.4s, v1.4s, v2.4s // lane mask: all ones where v1 > v2
bsl   v0.16b, v1.16b, v2.16b // bitwise select with mask in v0 (NEON's vector csel)
zip1  v0.4s, v1.4s, v2.4s // interleave low halves (zip2, uzp1/2, trn1/2: transposes)
ext   v0.16b, v1.16b, v2.16b, #4 // byte-wise concatenate and shift (sliding window)
tbl   v0.16b, {v1.16b}, v2.16b   // table lookup / byte shuffle
sdot  v0.4s, v1.16b, v2.16b // int8 dot product: 4 bytes per lane into int32 (ARMv8.2)
bfdot v0.4s, v1.8h, v2.8h   // bf16 pairs dot into fp32 lanes (ARMv8.6)
fcvtn v0.4h, v1.4s        // narrow float -> half (fcvtl widens)
```

Integer widening/narrowing: `sxtl`/`uxtl` widen, `xtn` narrows, `smull`/`umull` widening multiply, `sqxtn` saturating narrow (quantization).

Braces `{ }` mark a register **list** and appear only in load/store (`ld1`–`ld4`, `st1`–`st4`) and `tbl`/`tbx`. Arithmetic takes plain registers: `fmax v1.4s, v1.4s, v2.4s`.

### Reductions: pairwise (`…p`) vs across (`…v`)

- **`…p` (pairwise)** adds adjacent pairs of lanes: `faddp v0.4s, v1.4s, v2.4s` gives `[a+b c+d e+f g+h]`. The 2-lane scalar form `faddp s0, v0.2s` gives `x+y`.
- **`…v` (across vector)** reduces all lanes to one scalar: `fmaxv s0, v0.4s` gives `max(a,b,c,d)`.

|  | pairwise | across all lanes |
|---|---|---|
| float add | `faddp` | — (use `faddp` twice) |
| float max/min | `fmaxp`, `fminp`, `fmaxnmp` | `fmaxv`, `fminv`, `fmaxnmv` |
| integer add | `addp` | `addv` |
| integer max/min | `smaxp`, `umaxp`, `sminp`, `uminp` | `smaxv`, `umaxv`, `sminv`, `uminv` |

**Why there is no `faddv`:** max, min and integer add are associative, so a reduction gives the same result in any order. FP add is not associative, so NEON makes you choose the order explicitly with `faddp`. This is also why compilers need `-ffast-math` / `reassoc` to vectorize a float sum, but not a float max.

`fmaxv` exists only for `.4s` (and fp16 `.4h`/`.8h`); for `.2d` use `fmaxp d0, v0.2d`. SVE adds `faddv` with a defined tree order, and `fadda` for strict left-to-right order.

### Bitwise select: `bsl` vs `bit` vs `bif`

All three compute `mask ? x : y` bit by bit. Each reads its destination as an input and overwrites it, so they differ in **which input is consumed**.

| | mask in | where mask = 1 | where mask = 0 | register destroyed |
|---|---|---|---|---|
| `bsl Vd, Vn, Vm` | Vd | Vn | Vm | the mask |
| `bit Vd, Vn, Vm` ("insert if true") | Vm | Vn | Vd (old) | the "false" value |
| `bif Vd, Vn, Vm` ("insert if false") | Vm | Vd (old) | Vn | the "true" value |

```asm
// v0 = mask (from fcmgt), v1 = a, v2 = b;  goal: mask ? a : b
bsl  v0.16b, v1.16b, v2.16b     // result in v0 (mask dead)
bit  v2.16b, v1.16b, v0.16b     // result in v2 (b dead, mask kept)
bif  v1.16b, v2.16b, v0.16b     // result in v1 (a dead, mask kept)
```

Always `.16b`/`.8b`, since the operation is bitwise. With three variants, you overwrite whichever input is dead instead of adding a `mov`. LLVM selects a `BSP` pseudo-instruction, and after register allocation `AArch64ExpandPseudoInsts` picks `bsl`/`bit`/`bif` based on which register became the destination.

### Permutes

With `a = [a0 a1 a2 a3]` and `b = [b0 b1 b2 b3]` (`.4s`, lane 0 on the left):

| Instruction | Result | Meaning |
|---|---|---|
| `trn1 d, a, b` | `[a0 b0 a2 b2]` | even lanes, alternating (transpose 2×2 blocks) |
| `trn2 d, a, b` | `[a1 b1 a3 b3]` | odd lanes, alternating |
| `zip1 d, a, b` | `[a0 b0 a1 b1]` | interleave low halves (`st2` in registers) |
| `zip2 d, a, b` | `[a2 b2 a3 b3]` | interleave high halves |
| `uzp1 d, a, b` | `[a0 a2 b0 b2]` | even lanes of a, then of b (`ld2` in registers) |
| `uzp2 d, a, b` | `[a1 a3 b1 b3]` | odd lanes of a, then of b |
| `ext d.16b, a.16b, b.16b, #4` | `[a1 a2 a3 b0]` | window into `[a ∣ b]` starting at **byte** 4 |
| `rev64 d.4s, a.4s` | `[a1 a0 a3 a2]` | reverse elements inside each 64-bit chunk (also `rev16`, `rev32`) |
| `tbl d.16b, {t.16b}, idx.16b` | `d.b[i] = t.b[idx.b[i]]` | arbitrary byte shuffle or 16-entry LUT; index out of range → 0 (`tbx`: unchanged) |

(Lane results checked with NEON intrinsics.)

| Need | Use |
|---|---|
| Matrix transpose (packing, NCHW ↔ NHWC) | `trn1/trn2` at `.4s`, then at `.2d` |
| Interleave streams (re/im, RGB out) | `zip1/zip2` or `st2/st3` |
| Split interleaved data | `uzp1/uzp2` or `ld2/ld3` |
| Shift a window by k elements (stencil, convolution) | `ext` |
| Endian swap, reverse an order | `rev16/32/64` (full 4-lane reverse: `rev64` + `ext #8`) |
| Irregular shuffle, 4-bit dequant LUT (llama.cpp IQ4_NL) | `tbl` / `tbx` (table = 1–4 registers) |

LLVM IR has a single `shufflevector`. The AArch64 backend matches each constant mask to `zip`/`uzp`/`trn`/`ext`/`rev`/`dup`, and falls back to `tbl` with a constant-pool index vector when nothing matches.

## SVE / SVE2 (scalable vectors)

The vector length (VL) is unknown at compile time. One binary runs on 128- to 2048-bit hardware. Element suffix only: `.b .h .s .d`. Predicates `p0`–`p15` mask lanes; `/z` zeroes inactive lanes, `/m` keeps (merges) them.

```asm
        mov     x2, #0
        whilelo p0.s, x2, x3        // p0 lane i active while x2+i < x3 (n)
.Lloop:
        ld1w    {z0.s}, p0/z, [x0, x2, lsl #2] // predicated load of floats
        ld1w    {z1.s}, p0/z, [x1, x2, lsl #2]
        fmla    z1.s, p0/m, z0.s, z2.s        // z1 += z0 * z2 on active lanes
        st1w    {z1.s}, p0, [x1, x2, lsl #2]
        incw    x2                  // x2 += number of 32-bit lanes (VL/32)
        whilelo p0.s, x2, x3        // recompute mask; also sets flags
        b.first .Lloop              // loop while the first lane is active
```

No scalar tail loop: the last iteration simply runs with a partial predicate.

```asm
ptrue   p0.s              // all lanes active
cntw    x0                // x0 = lanes of 32 bits (cntb/cnth/cntd)
dup     z0.s, w1          // broadcast
faddv   s0, p0, z0.s      // reduce across active lanes
ld1rw   {z0.s}, p0/z, [x0]// load one value and broadcast
sel     z0.s, p1, z1.s, z2.s // per-lane select by predicate
```

**Matrix extensions** (newer cores): `bfmmla`/`smmla` do 2×2 tile matrix multiplies inside a vector (I8MM / BF16); SME adds a `za` matrix tile register and streaming mode.

## Anything else worth knowing

- **Fixed 4-byte instructions.** Immediates are small; anything large needs `movz/movk`, `adrp+add`, or a literal pool. Branch ranges: `b`/`bl` ±128 MB, `b.cond`/`cbz` ±1 MB, `tbz` ±32 KB.
- **No push/pop.** Prologue and epilogue:
  ```asm
  stp   x29, x30, [sp, #-32]!  // save fp, lr; allocate 32 bytes
  mov   x29, sp
  str   x19, [sp, #16]         // save callee-saved register
  // ... body ...
  ldr   x19, [sp, #16]
  ldp   x29, x30, [sp], #32
  ret
  ```
  Leaf functions often skip saving `lr` entirely.
- **Weak memory model.** Ordinary loads/stores can be reordered. Use `ldar`/`stlr`, `dmb ish` (full barrier between cores), `dsb`, `isb`. Porting x86 code with races usually breaks here.
- **Hints and system:** `nop`, `yield`, `prfm pldl1keep, [x0, #256]` (prefetch), `mrs x0, tpidr_el0` (thread pointer), `svc #0` (Linux syscall, number in `x8`).
- **Security features in compiler output:** `paciasp`/`autiasp` (pointer authentication of `lr`), `bti c` (branch target identification). They're `hint` encodings, so they act as `nop` on older cores.
- **Aliases:** most readable mnemonics are aliases. `mov` = `orr`, `cmp` = `subs` to `xzr`, `lsl #imm` = `ubfm`, `mul` = `madd`. Disassemblers print the alias.
- **Apple vs Linux:** Mach-O uses `adrp x0, sym@PAGE` / `add x0, x0, sym@PAGEOFF` and an `_` prefix on symbols. ELF uses `:lo12:`. Apple also reserves `x18`.

## Seeing it yourself

```bash
clang --target=aarch64-linux-gnu -O2 -S -o - foo.c                 # Linux syntax
clang --target=aarch64-linux-gnu -O3 -march=armv8.6-a+sve -S foo.c  # with SVE
llvm-mc -triple=aarch64 -mattr=+sve2 --show-encoding foo.s           # assemble and show bytes
```

[Compiler Explorer](https://godbolt.org) with `armv8-a clang` is the fastest way to see what a C loop becomes.
