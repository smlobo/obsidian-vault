# AArch64 Load Store Addressing Modes

Every way `ldr`/`str` (and `ldp`/`stp`) can form an address, the offset ranges for each, and which registers are allowed in each position.

Related: [[AArch64 Assembly Syntax]], [[AArch64 Calling Convention and Stack Frame]]

## Addressing modes

| Mode | Syntax | Address used | Base updated? | Typical use |
| --- | --- | --- | --- | --- |
| **Base only** | `ldr x0, [x1]` | x1 | No | Pointer dereference |
| **Scaled unsigned offset** | `ldr x0, [x1, #16]` | x1 + 16 | No | Struct fields, stack slots |
| **Unscaled signed offset** | `ldur x0, [x29, #-12]` | x29 − 12 | No | Negative or odd offsets |
| **Pre-index** | `ldr x0, [x1, #16]!` | x1 + 16 | **Yes, first**: x1 += 16, then access | Push (`stp … [sp, #-16]!`) |
| **Post-index** | `ldr x0, [x1], #16` | x1 | **Yes, after**: access, then x1 += 16 | Pop, walking through an array |
| **Register offset** | `ldr x0, [x1, x2, lsl #3]` | x1 + (x2 << 3) | No | `array[i]` |
| **PC-relative literal** | `ldr x0, label` | pc + offset | n/a | Loading constants (**load only**) |

## Offset ranges

| Form | Range | Notes |
| --- | --- | --- |
| `[Xn, #imm]` (scaled) | 0 to 4095 × size | Must be a multiple of the access size. For `ldr x`: 0–32760 in steps of 8 |
| `ldur`/`stur` `[Xn, #imm]` | −256 to 255 | Any byte offset. Writing `ldr` with a negative or unaligned offset makes the assembler use `ldur` |
| Pre-/post-index | −256 to 255 | |
| `ldp`/`stp` (offset, pre, post) | −64 to 63 × size | W pairs: −256 to 252 in steps of 4. X pairs: −512 to 504 in steps of 8 |
| Register offset | Shift is 0 or log2(size) | `lsl #3` for X, `lsl #2` for W. A W index can be extended: `[x1, w2, sxtw #2]` sign-extends a 32-bit `int` index |
| Literal | ±1 MB from pc | |

`ldp`/`stp` only have offset, pre-index and post-index forms. They have no register-offset or literal forms.

## Extend modes (register offset)

Address arithmetic is 64-bit. When the index is a 32-bit W register, it has to be extended to 64 bits first. The register-offset form does the extend and the shift in one step:

```asm
ldrsh w0, [x8, w0, uxtw #1]   // x8 + (zero_extend(w0) << 1)
```

Naming pattern: **[u|s] + xt + [b|h|w|x]** = **U**nsigned/**S**igned e**XT**end from **B**yte (8) / **H**alfword (16) / **W**ord (32) / doubleword (**X**, 64). Unsigned fills the new high bits with 0s; signed copies the sign bit into them.

| Modifier in `[Xn, Rm, …]` | Index register | Meaning |
| --- | --- | --- |
| `lsl #s` (same as `uxtx`) | X | 64-bit index, shifted |
| `uxtw #s` | W | Zero-extend 32 → 64, then shift |
| `sxtw #s` | W | Sign-extend 32 → 64, then shift |
| `sxtx #s` | X | 64-bit index (sign-extend is a no-op), then shift |

Load/store addressing only allows these four. The byte and halfword extends (`uxtb`, `sxtb`, `uxth`, `sxth`) work in `add`/`sub` with an extended register (`add x0, x1, w2, sxtb`), but not inside `[…]`.

The shift `#s` must be 0 or log2(access size): `#1` for `short`, `#2` for `int`/`float`, `#3` for `long`/`double`/pointers.

**The C index type picks the extend** (`clang -O2`, `short a[]`):

| C index type | Instruction | Why |
| --- | --- | --- |
| `unsigned` (32-bit) | `ldrsh w0, [x8, w0, uxtw #1]` | Zero-extend: `0xFFFFFFFF` is 4,294,967,295 |
| `int` (32-bit) | `ldrsh w0, [x8, w0, sxtw #1]` | Sign-extend: `a[-1]` must be `x8 − 2` |
| `size_t` / `long` (64-bit) | `ldrsh w0, [x8, x0, lsl #1]` | Already 64-bit, plain shift |

Don't use `[x8, x0, lsl #1]` for a 32-bit argument: the calling convention doesn't guarantee the upper 32 bits of `x0`, so they may contain junk.

Extends also exist as standalone instructions (aliases of `sbfm`/`ubfm`): `sxtw x0, w1`, `sxtb w0, w1`, `uxth w0, w1`. There's no standalone `uxtw`, because `mov w0, w1` already zeroes the upper half.

## Which registers are allowed where

Register number 31 means **`sp`** in some positions and **`xzr`/`wzr`** in others, which explains most of the restrictions.

| Position | Allowed | Not allowed |
| --- | --- | --- |
| **Base** `[Xn …]` | `x0`–`x30`, **`sp`** | `xzr`; W registers (the base is always 64-bit) |
| **Index** `[…, Xm]` | `x0`–`x30`, `xzr`, or `w0`–`w30` with an extend | `sp` |
| **Data** (Rt) | `w0`–`w30`, `x0`–`x30`, **`wzr`/`xzr`** (`str wzr, [x0]` stores zero), FP/SIMD `b`/`h`/`s`/`d`/`q` | `sp` (copy it first: `mov x9, sp`) |

## Rules and pitfalls

- **Don't write back to a register you're also loading or storing.** With pre- or post-index, the data register can't be the base: `ldr x1, [x1], #8` is "unpredictable" and the assembler warns or rejects it. With `ldp`, the two data registers must differ.
- **`sp` alignment.** When `sp` is the base, it must be 16-byte aligned at the time of the access. macOS and Linux both enforce this. Other base registers can be misaligned (normal memory allows unaligned access, it's just slower).
- **Use pre-/post-index on `sp` only in the prologue and epilogue.** In a function body, use plain `[sp, #n]` offsets. A stray post-index moves `sp`:
  ```asm
  // WRONG: tries to store the 9th and 10th args
  str  w7, [sp]
  str  w7, [sp], #8     // same address again, then sp += 8 → misaligned
  bl   ten_args          // the callee's stack access faults; and the
                         // epilogue's ldp x29, x30, [sp, #16] reads 8 bytes too high

  // RIGHT (Apple: stack ints packed at 4-byte spacing)
  stp  w9, w10, [sp]    // 9th → [sp], 10th → [sp+4]; sp unchanged
  ```
  The callee must not move `sp` to pop arguments either: the caller owns the outgoing-argument area.
- **Size variants** use the same modes:
  - `ldrb`/`strb`: one byte. `ldrh`/`strh`: a halfword (2 bytes).
  - `ldrsb`, `ldrsh`, `ldrsw`: load and sign-extend, for example a negative `int` into an X register.
  - Loading into a W register zero-extends into the full X register.
- **`ldr x0, =0x12345678`** is an assembler convenience, not a real mode. The constant goes in a nearby literal pool and is loaded PC-relative. Apple's assembler doesn't support it; use `mov`/`movk` or `adrp` + `add`.

## Seeing it in a debugger

```
(lldb) si                                # step one instruction
(lldb) register read sp x29 x30
(lldb) memory read -fx -s8 -c6 $sp       # six 8-byte values from sp
```

Watching `sp` before and after a pre- or post-indexed instruction shows the write-back directly.
