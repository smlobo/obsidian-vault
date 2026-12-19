# AArch64 Condition Codes

The 16 condition codes used by `b.cond`, `csel`, `cset`, `ccmp`, `fcsel` and friends: which NZCV flags each one tests, and what it means after an integer `cmp` and after a floating-point `fcmp`.

Related: [[AArch64 Assembly Syntax]], [[x64 SPARC AArch64]], [[AArch64 LLVM Backend]], [[Keywords and Attributes Across C, C++, LLVM IR, and Assembly]]

---

## The flags (NZCV)

| Flag | Name | Set by `cmp a, b` (= `subs xzr, a, b`) when… |
|---|---|---|
| **N** | Negative | bit 63 (or 31) of `a − b` is 1 |
| **Z** | Zero | `a − b == 0`, i.e. `a == b` |
| **C** | Carry | no unsigned borrow, i.e. `a ≥ b` unsigned (**ARM's C is inverted vs x86's CF for subtraction**) |
| **V** | oVerflow | the signed subtraction overflowed |

Only instructions with an `s` suffix (`adds`, `subs`, `ands`, plus `cmp`, `cmn`, `tst`, `fcmp`, `ccmp`) write the flags. Plain `add` / `sub` don't. That is unlike x86, where nearly every ALU op clobbers EFLAGS.

---

## The table

Inverse pairs differ only in bit 0 of the encoding, so a compiler inverts a branch by flipping one bit.

| Code | Encoding | Flags tested | After `cmp a, b` (integer) | C equivalent | After `fcmp a, b` (FP) | Inverse |
|---|---|---|---|---|---|---|
| `eq` | 0000 | Z == 1 | equal | `a == b` | equal | `ne` |
| `ne` | 0001 | Z == 0 | not equal | `a != b` | not equal, **or unordered** | `eq` |
| `hs` / `cs` | 0010 | C == 1 | unsigned ≥ (carry set) | `(unsigned) a >= b` | ≥, **or unordered** | `lo` |
| `lo` / `cc` | 0011 | C == 0 | unsigned < (carry clear) | `(unsigned) a < b` | < (ordered) | `hs` |
| `mi` | 0100 | N == 1 | negative (minus) | `a - b < 0` | < (ordered) | `pl` |
| `pl` | 0101 | N == 0 | positive or zero (plus) | `a - b >= 0` | ≥, **or unordered** | `mi` |
| `vs` | 0110 | V == 1 | signed overflow | `__builtin_sub_overflow` | **unordered** (a NaN) | `vc` |
| `vc` | 0111 | V == 0 | no signed overflow | | ordered (no NaN) | `vs` |
| `hi` | 1000 | C == 1 && Z == 0 | unsigned > | `(unsigned) a > b` | >, **or unordered** | `ls` |
| `ls` | 1001 | C == 0 \|\| Z == 1 | unsigned ≤ | `(unsigned) a <= b` | ≤ (ordered) | `hi` |
| `ge` | 1010 | N == V | signed ≥ | `a >= b` | ≥ (ordered) | `lt` |
| `lt` | 1011 | N != V | signed < | `a < b` | <, **or unordered** | `ge` |
| `gt` | 1100 | Z == 0 && N == V | signed > | `a > b` | > (ordered) | `le` |
| `le` | 1101 | Z == 1 \|\| N != V | signed ≤ | `a <= b` | ≤, **or unordered** | `gt` |
| `al` | 1110 | — | always | `true` | always | — |
| `nv` | 1111 | — | always (behaves as `al`; reserved) | | always | — |

**Mnemonic:** **h**igher / **l**ower / **s**ame are **unsigned**, while **g**reater / **l**ess are **signed**. `hs` = higher or same, `ls` = lower or same.

---

## Signed vs unsigned in C → condition

| C (`a OP b`) | signed `int` | `unsigned` | `double` / `float` (ordered, IEEE) |
|---|---|---|---|
| `==` | `eq` | `eq` | `eq` |
| `!=` | `ne` | `ne` | `ne` (true for NaN, as IEEE requires) |
| `<` | `lt` | `lo` | `mi` |
| `<=` | `le` | `ls` | `ls` |
| `>` | `gt` | `hi` | `gt` |
| `>=` | `ge` | `hs` | `ge` |

This is why compiled FP code uses `mi` and `ls` for `<` and `<=`: `lt` and `le` would also be true when either operand is NaN.

---

## How `fcmp` sets NZCV

| Result of `fcmp a, b` | N | Z | C | V |
|---|---|---|---|---|
| a < b | 1 | 0 | 0 | 0 |
| a == b | 0 | 1 | 1 | 0 |
| a > b | 0 | 0 | 1 | 0 |
| unordered (either is NaN) | 0 | 0 | 1 | 1 |

Reading the FP column of the main table from these four rows: a condition is "or unordered" exactly when it evaluates true for `0011`. `fcmpe` is the same, but it also raises Invalid Operation for quiet NaNs (used for C's `<`, `<=`, `>`, `>=` under strict FP).

---

## Ordered vs unordered

An IEEE 754 compare has **four** outcomes, not three: `<`, `==`, `>`, and **unordered**, when at least one operand is **NaN**. NaN has no place on the number line, so none of the first three holds. `fcmp` encodes unordered as NZCV = `0011`, and every condition code then falls into one of two groups:

- **Ordered:** true only if neither operand is NaN **and** the relation holds.
- **Unordered-or:** true if the relation holds **or** either operand is NaN.

To classify any code, plug in N=0, Z=0, C=1, V=1:

| Code | Test | With NaN (`0011`) | After `fcmp` it means |
|---|---|---|---|
| `mi` | N == 1 | false | **<, ordered** |
| `lt` | N != V | true | **< or unordered** |
| `ls` | C == 0 \|\| Z == 1 | false | **≤, ordered** |
| `le` | Z == 1 \|\| N != V | true | **≤ or unordered** |
| `eq` | Z == 1 | false | ==, ordered |
| `ne` | Z == 0 | true | ≠ or unordered |

**Why it matters:**

- **C needs the ordered codes.** Every C comparison except `!=` is false when an operand is NaN (`NaN == NaN` is false, `NaN != NaN` is true). So `a < b` on doubles compiles to `b.mi`, not `b.lt`, and `a <= b` compiles to `b.ls`, not `b.le`.
- **Negation flips ordered ↔ unordered.** For floats, `!(a < b)` is **not** `a >= b`: with NaN, the first is true and the second is false. The inverse of `mi` (ordered <) is `pl` (≥ or unordered), which is exactly `!(a < b)`. So inverting a branch by flipping bit 0 stays correct. What the compiler **cannot** do is rewrite `!(a < b)` as `a >= b`, unless `-ffinite-math-only` / `-ffast-math` tells it there are no NaNs.
- **NaN test:** `fcmp d0, d0; b.vs` is `isnan(x)`. Only NaN is unordered with itself.
- **LLVM IR has the same split.** `fcmp` predicates come in pairs: `olt`/`ult`, `ole`/`ule`, `oeq`/`ueq`, `one`/`une` (**o** = ordered, **u** = unordered-or), plus `ord` (neither is NaN) and `uno` (at least one is NaN). C's `<` becomes `fcmp olt`, and `!=` becomes `fcmp une`. A few predicates, such as `one` and `ueq`, need **two** condition codes, so they lower to two branches or to `fcmp` + `fccmp` / `csel`.

---

## Instructions that consume a condition

| Instruction | Meaning | Example |
|---|---|---|
| `b.cond label` | conditional branch (±1 MB) | `b.lt .Lloop` |
| `csel  d, a, b, cond` | `d = cond ? a : b` | `csel x0, x1, x2, gt` (max) |
| `csinc d, a, b, cond` | `d = cond ? a : b + 1` | |
| `csinv d, a, b, cond` | `d = cond ? a : ~b` | |
| `csneg d, a, b, cond` | `d = cond ? a : -b` | `cmp x0, #0; csneg x0, x0, x0, ge` (abs) |
| `cset  d, cond` | `d = cond ? 1 : 0` (alias of `csinc d, zr, zr, !cond`) | `cmp x0, x1; cset w0, lo` |
| `csetm d, cond` | `d = cond ? -1 : 0` (all ones: a mask) | |
| `cinc / cinv / cneg d, a, cond` | `d = cond ? a+1 / ~a / -a : a` | |
| `ccmp  a, b, #nzcv, cond` | if `cond`: flags = `cmp a, b`; else flags = `#nzcv` | `cmp x0, #0; ccmp x1, #5, #0, ne; b.eq …` → `if (x0 != 0 && x1 == 5)` |
| `ccmn` | the same with `cmn` (compare with negative) | |
| `fcsel d, a, b, cond` | FP select | `fcmp s0, #0.0; fcsel s0, s0, s1, gt` (relu) |
| `fccmp / fccmpe` | conditional FP compare | |

**No flags needed** (compare and branch in one instruction):

| Instruction | Branches if | Range |
|---|---|---|
| `cbz  x, label` / `cbnz` | register is zero / non-zero | ±1 MB |
| `tbz  x, #bit, label` / `tbnz` | bit `#bit` of the register is 0 / 1 | ±32 KB |

**Vector compares don't use NZCV.** `fcmgt`, `cmeq`, `cmhi` and the rest write all-ones / all-zeros **per lane** into a register, which `bsl` / `bit` / `bif` then use as a mask. Integer vector compares follow the same naming: `cmgt` / `cmge` are signed, `cmhi` / `cmhs` are unsigned.

---

## Why it matters for the compiler

- **If-conversion:** a short, data-dependent `if` becomes `cmp` + `csel` / `cset`, removing a branch that could be mispredicted (the `early-ifcvt` and `aarch64-ccmp` passes in [[AArch64 LLVM Backend]]).
- **`&&` / `||` chains** become `cmp` + `ccmp` + one `b.cond`, instead of a branch per term.
- **Branch inversion** (for layout or fall-through) only needs `cond ^ 1`.
- **Flag liveness:** NZCV is a single implicit register. Instruction selection must not schedule a flag-setting instruction between a `cmp` and its user. LLVM models it as the physical register `NZCV`.
- **x86 comparison:** the same idea, with `jl`/`jb` ≈ `b.lt`/`b.lo`; `cmovcc` ≈ `csel`; `setcc` ≈ `cset`. x86's CF after `cmp` means *borrow*, so ARM `hs` (C=1) corresponds to x86 `jae` (CF=0).
