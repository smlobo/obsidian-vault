# AArch64 Calling Convention and Stack Frame

The **AAPCS64** (Procedure Call Standard for the Arm 64-bit Architecture) rules for passing arguments, returning values, and laying out the stack. Linux follows it. Apple follows it with a few differences, listed at the end. All examples are real `clang -O2` output for `aarch64-linux-gnu` and `arm64-apple-macos`.

Related: [[AArch64 Assembly Syntax]], [[AArch64 LLVM Backend]], [[x64 SPARC AArch64]]

![[aarch64-stack-frame.svg]]

## Register roles

| Registers | Role | Preserved across a call? |
| --- | --- | --- |
| `x0`–`x7` | Integer/pointer arguments 1–8; `x0` (and `x1`) return values | No |
| `v0`–`v7` | FP/SIMD arguments 1–8; `v0` (up to `v3`) return values | No |
| `x8` | Indirect result: address where a large struct return goes | No |
| `x9`–`x15` | Temporaries | No |
| `x16`, `x17` | IP0/IP1: scratch for linker veneers and PLT stubs. Don't keep values in them across a call | No |
| `x18` | Platform register. Reserved on Apple and Windows; a temporary on Linux | n/a |
| `x19`–`x28` | General callee-saved | **Yes** |
| `x29` (fp) | Frame pointer | **Yes** |
| `x30` (lr) | Return address, written by `bl`/`blr` | Saved by any non-leaf function |
| `sp` | Must be 16-byte aligned whenever it's used to access memory | **Yes** |
| `v8`–`v15` | **Only the low 64 bits** (`d8`–`d15`) are callee-saved | Partly |
| `v16`–`v31` | Temporaries | No |

Caller-saved means a caller that needs the value after the call must save it. Callee-saved means a function that uses the register must restore it before returning.

## Passing arguments

Integer and FP arguments are counted **separately**. Each kind fills its own registers in order:

```c
double mixed(int i, double d, float f, long l);
//            w0      d0       s1      x1
```

- **Integers, pointers**: next free `x0`–`x7` (`w` for 32-bit types). The callee can't assume the upper bits of a narrow `w` argument; clang extends them when needed.
- **float/double/half, NEON vectors**: next free `v0`–`v7`, seen as `s`, `d`, `h` or `q`.
- **Once a register class runs out, further arguments go on the stack**, in 8-byte slots starting at the caller's `sp`:
  ```asm
  // caller of many(a0, …, a7, a8=8, a9=x)
  mov  w8, #8
  stp  x8, x0, [sp]      // a8 at [sp], a9 at [sp+8]
  mov  w1, #1            // … a1–a7 in w1–w7
  bl   many
  // callee
  ldp  x8, x9, [sp]      // reads a8, a9 from the stack at entry
  ```
  The caller allocates this outgoing-argument area in its own frame, and the caller cleans it up. There's no push/pop, and the callee never pops anything.

### Structs (composite types)

| Struct | How it's passed | Example |
| --- | --- | --- |
| ≤ 16 bytes | In 1–2 integer registers, like a pair of `long`s | `struct {long a,b;}` → `x0`, `x1` |
| > 16 bytes | **By reference**: the caller makes a copy and passes its address | `struct {long a,b,c;}` → `x0` = pointer to the copy |
| **HFA/HVA**: 1–4 members, all the same FP or vector type | One `v` register per member | `struct {double x,y,z;}` → `d0`, `d1`, `d2` |

If a struct doesn't fit in the registers that are left, all of it goes on the stack. A struct is never split between registers and the stack.

## Returning values

- Integer ≤ 64 bits: `x0`. 128-bit values or 16-byte structs: `x0`:`x1`.
- FP: `d0`/`s0`; an HFA in `v0`–`v3`.
- **Larger structs**: the caller passes a buffer address in **`x8`** and the callee writes the result there. This doesn't use up `x0`:
  ```asm
  ret_big:                 // struct Big ret_big(long v)
      stp  x0, x0, [x8]    // write fields through x8
      str  x0, [x8, #16]
      ret
  ```

## Variadic functions (`printf`): Linux and Apple differ

- **Linux**: variadic arguments use the same registers as named ones. A `va_list` is a struct pointing at areas where `va_start` saved `x0`–`x7` and `q0`–`q7`.
  ```asm
  // printf("%ld %f\n", x, d)
  mov  x1, x0          // x in x1, d stays in d0
  adrp x0, .L.str
  add  x0, x0, :lo12:.L.str
  b    printf          // tail call
  ```
- **Apple**: **every variadic argument goes on the stack**, in 8-byte slots. `va_list` is just a `char *`.
  ```asm
  str  d0, [sp, #8]
  str  x0, [sp]
  adrp x0, l_.str@PAGE
  bl   _printf
  ```
  Declaring a function without its prototype on Apple, or getting variadic-ness wrong, breaks things in ways it often doesn't on Linux.

## Stack frame

The prologue and epilogue for `long frame(long n) { long buf[4]; buf[0] = n; return use(buf) + n; }`:

```asm
frame:
    sub  sp, sp, #64          // allocate the whole frame at once
    stp  x29, x30, [sp, #32]  // frame record: old fp, return address
    str  x19, [sp, #48]       // callee-saved register used to keep n across the call
    add  x29, sp, #32         // fp points at the frame record
    mov  x19, x0
    str  x0, [sp]             // buf lives at sp+0..31
    mov  x0, sp               // pass &buf
    bl   use
    add  x0, x0, x19
    ldp  x29, x30, [sp, #32]  // restore in reverse
    ldr  x19, [sp, #48]
    add  sp, sp, #64
    ret
```

From high addresses to low (see the drawing):

1. **Incoming stack arguments**, in the caller's frame at `[entry sp + 0, + 8, …]`.
2. **Callee-saved registers** the body uses (`x19`–`x28`, `d8`–`d15`), usually stored in pairs with `stp`.
3. **Frame record**: 16 bytes holding the caller's `x29` and `x30`. `x29` points at it, so the saved `x29` values form a **linked list of frames**. Debuggers, profilers (`perf`), and unwinders walk it.
4. **Locals and spill slots.** With fixed-size frames they're addressed from `sp`; with `alloca` or variable-length arrays, from `x29`.
5. **Outgoing argument area**, for calls that pass more than 8 arguments of one class, at `[sp + 0, …]`.

Other rules:

- **`sp` stays 16-byte aligned.** Frames are rounded up to a multiple of 16. That's why the prologue usually saves registers in pairs.
- **Leaf functions** (no calls) often have no frame at all: arguments in, result in `x0`, `ret`. `lr` is never overwritten, so nothing needs saving.
- **Frame pointer:** Linux makes it optional (`-fomit-frame-pointer` is allowed). **Apple requires** `x29` to always be a valid frame record.
- **Red zone**, the area below `sp` a leaf function may use without moving `sp`: **none** under AAPCS64 on Linux; **128 bytes** on Apple.
- **Pointer authentication:** with `-mbranch-protection=standard`, or the Apple arm64e ABI, the prologue signs `lr` (`paciasp`) and the epilogue checks it (`autiasp`) before `ret`, so overwriting a return address on the stack gets caught.
- **Large frames:** when a frame is bigger than one guard page, Linux compilers emit stack probing (`-fstack-clash-protection`) that touches each page as `sp` moves down.

## Apple arm64 differences, summarized

| | Linux (AAPCS64) | Apple arm64 |
| --- | --- | --- |
| Variadic arguments | Registers, like named ones | All on the stack |
| Stack argument slots | 8 bytes each | Packed at the argument's natural size and alignment (a `char` takes 1 byte) |
| `x18` | Temporary | Reserved, don't touch |
| Frame pointer | Optional | Required |
| Red zone | None | 128 bytes |
| Narrow integer arguments | Upper bits unspecified | Caller sign- or zero-extends to 32 bits |
| Symbols | `func` | `_func` |

## SVE vectors

Functions that take or return SVE vectors use a variant convention: arguments in `z0`–`z7` and predicates in `p0`–`p3`, and **`z8`–`z23` and `p4`–`p15` become callee-saved**. Ordinary functions don't preserve SVE state beyond `d8`–`d15`, so calling one from an SVE loop forces the compiler to spill the live `z` registers.

## Why this matters for compilers and for an AI compiler on Ampere

- **Inlining and calls:** every call clobbers `x0`–`x18` and `v0`–`v7`, `v16`–`v31`, so live values must be in callee-saved registers or spilled. In `frame` above, `n` survives the call only because it was moved into `x19`, which costs a save and a restore. Inlining removes this cost.
- **Kernel interfaces:** a generated kernel that takes many tensor pointers plus sizes runs past 8 integer registers, so the rest go on the stack. Packing them in a struct passed by pointer is common.
- **FP-heavy code** has only 8 callee-saved FP registers, and only their low 64 bits. A NEON loop that calls a math function (`expf`) loses all of its 128-bit vector state, which is why vectorized math libraries use their own vector calling convention (`aarch64_vector_pcs`).

## Reproduce

```bash
clang --target=aarch64-linux-gnu -O2 -S -o - abi.c
clang --target=arm64-apple-macos -O2 -S -o - abi.c
```

Reference: [AAPCS64 specification](https://github.com/ARM-software/abi-aa/blob/main/aapcs64/aapcs64.rst) · [Apple arm64 ABI differences](https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms)
