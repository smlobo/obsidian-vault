# Keywords and Attributes Across C, C++, LLVM IR, and Assembly

How a source keyword becomes an IR attribute, then a directive, section or instruction. Grouped by **what the keyword tells the compiler**, because that's what decides which optimizations are legal.

Related: [[AArch64 Assembly Syntax]], [[AArch64 Calling Convention and Stack Frame]], [[AArch64 LLVM Backend]], [[LLVM Analysis Passes]], [[LLVM Optimization Passes]], [[Backend]]

> Snippets marked ✅ were compiled with Apple clang 17, `-O2 --target=aarch64-linux-gnu` unless noted. Others are from the language references.

---

## 0. One-table summary

| Concept                           | C                                                       | C++                                            | LLVM IR                                                                            | AArch64 assembly / ELF                                                              |
| --------------------------------- | ------------------------------------------------------- | ---------------------------------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| No aliasing                       | `restrict`                                              | `__restrict__` (extension)                     | `noalias` param/return; `!alias.scope` / `!noalias` metadata                       | nothing: it only unlocks optimizations (vectorizing without runtime overlap checks) |
| Type-based aliasing               | strict aliasing rule (implicit)                         | same                                           | `!tbaa` metadata                                                                   | nothing                                                                             |
| Don't optimize the access away    | `volatile`                                              | `volatile`                                     | `load volatile` / `store volatile`                                                 | plain `ldr`/`str`, kept and kept in order relative to each other                    |
| Atomic / memory ordering          | `_Atomic`, `<stdatomic.h>`                              | `std::atomic`, `memory_order`                  | `load atomic … acquire`, `store atomic … release`, `atomicrmw`, `cmpxchg`, `fence` | `ldar`, `stlr`, `ldxr`/`stxr` loop or LSE `ldadd`/`cas`, `dmb ish`                  |
| Read-only data                    | `const` (object)                                        | `const`, `constexpr`, `constinit`, `consteval` | `constant` global; `readonly` param, `memory(read)` function                       | `.rodata` section                                                                   |
| Per-thread storage                | `_Thread_local` (C11), `thread_local` (C23), `__thread` | `thread_local`                                 | `thread_local` global (+ TLS model)                                                | `.tdata` / `.tbss`; `mrs tpidr_el0` + `:tprel_*:` or `:tlsdesc:`                    |
| File-local symbol                 | `static` (file scope)                                   | `static`, unnamed `namespace {}`               | `internal` / `private` linkage                                                     | no `.globl` (symbol stays local)                                                    |
| External symbol                   | `extern` / default                                      | same                                           | `external` linkage; `declare`                                                      | `.globl sym`                                                                        |
| Weak symbol                       | `__attribute__((weak))`                                 | same                                           | `weak` / `extern_weak`                                                             | `.weak sym`                                                                         |
| One definition, many copies (ODR) | C `inline` rules differ                                 | `inline` functions, templates                  | `linkonce_odr` / `weak_odr` + `comdat`                                             | `.section …,comdat` / COMDAT group                                                  |
| Visibility                        | `__attribute__((visibility("hidden")))`                 | same                                           | `hidden` / `protected` / `default`                                                 | `.hidden sym`                                                                       |
| Zero-initialized global           | `int a[100];`                                           | same                                           | `zeroinitializer` (or `common` with `-fcommon`)                                    | `.bss` (`NOBITS`) or `.comm`                                                        |
| Alignment                         | `_Alignas`, `alignas` (C23)                             | `alignas`                                      | `align N`                                                                          | `.p2align N`, `.balign`                                                             |
| Never returns                     | `_Noreturn`, `[[noreturn]]` (C23)                       | `[[noreturn]]`                                 | `noreturn`, `unreachable`                                                          | caller's code after `bl` may be dropped                                             |
| Doesn't throw                     | n/a                                                     | `noexcept`, `throw()`                          | `nounwind`                                                                         | no unwind table entry needed                                                        |
| Inlining hints                    | `inline`                                                | `inline`                                       | `inlinehint`, `alwaysinline`, `noinline`                                           | nothing                                                                             |
| Signed overflow is UB             | (implicit)                                              | (implicit)                                     | `nsw` on `add`/`sub`/`mul`/`shl`                                                   | nothing; lets `x+1 > x` fold to `1`                                                 |
| Branch hints                      | `__builtin_expect`                                      | `[[likely]]`, `[[unlikely]]`                   | `!prof` branch_weights, `llvm.expect`                                              | block layout (hot path falls through)                                               |
| Assumptions                       | `__builtin_assume`, `__builtin_unreachable`             | `[[assume(x)]]` (C++23), `std::unreachable`    | `llvm.assume`, `unreachable`                                                       | nothing; code may be deleted                                                        |
| Compiler barrier                  | `asm volatile("" ::: "memory")`                         | same, `std::atomic_signal_fence`               | `asm sideeffect "", "~{memory}"`                                                   | **no instruction**                                                                  |
| Tail call                         | `[[clang::musttail]]`                                   | same                                           | `tail` / `musttail` call marker                                                    | `b` instead of `bl`                                                                 |

---

## 1. Aliasing: can two pointers touch the same memory?

The question behind most memory optimizations: **may `a[i]` and `b[j]` overlap?** If the compiler can't prove they don't, it can't reorder, vectorize or keep values in registers across stores.

### `restrict` (C99) / `__restrict__` (C++ extension) → `noalias`
- A **promise by the programmer**: for this pointer's lifetime, memory accessed through it is not accessed through any other pointer not derived from it. Breaking the promise is UB.
- ✅ C → IR:
  ```c
  void add(int *restrict a, const int *restrict b, int n) { for (...) a[i] += b[i]; }
  ```
  ```llvm
  define void @add(ptr noalias nocapture noundef %0,
                   ptr noalias nocapture noundef readonly %1, i32 noundef %2)
  ```
- **Without `restrict`** the loop vectorizer emits a **runtime overlap check** and two loop versions. With it, there's one vector loop.
- After inlining, a `noalias` parameter becomes **`!alias.scope` / `!noalias` metadata** on the individual loads and stores, so the fact survives inlining.
- `noalias` on a **return value** means "fresh memory, like `malloc`".
- C++ has no `restrict` keyword. Fortran arguments behave as if they were `noalias` by default, which is one reason Fortran vectorizes well.

### Strict aliasing → `!tbaa`
- C/C++ rule: an object may only be accessed through its own type, a compatible type, or `char`/`unsigned char`/`std::byte`. So an `int*` and a `float*` are assumed not to alias.
- Clang records types as **TBAA metadata** (`!tbaa !6` on every load/store, ✅ seen on the `volatile` loads below).
- `-fno-strict-aliasing` turns it off (the Linux kernel builds with it). Type-punning legally: `memcpy`, `std::bit_cast` (C++20), or a union (allowed in C, UB in C++).

### Other IR aliasing attributes
| IR | Meaning | Where it comes from |
| --- | --- | --- |
| `nocapture` (now spelled `captures(none)`) | The function doesn't keep the pointer after it returns | Inferred by `FunctionAttrs` |
| `readonly` / `writeonly` (param) | Only reads / only writes through this pointer | Inferred; **not** from `const` (see §3) |
| `memory(none)` / `memory(read)` / `memory(argmem: readwrite)` | What memory the whole function may touch (replaced `readnone`/`readonly`/`argmemonly`) | Inferred; `__attribute__((const))` / `((pure))` |
| `nonnull`, `dereferenceable(N)`, `align N` | Pointer facts | ✅ C++ references give `nonnull align 4 dereferenceable(4)` |
| `noundef` | The value isn't `undef`/`poison` | Clang adds it to most parameters |

---

## 2. `volatile` vs atomics vs barriers (classic interview trap)

| | Compiler may remove or merge the access? | Compiler may reorder with other accesses? | CPU may reorder? | Atomic (no torn reads)? | Use for |
| --- | --- | --- | --- | --- | --- |
| plain access | yes | yes | yes | no | normal code |
| **`volatile`** | **no** | not with other volatiles; **yes with ordinary accesses** | **yes** | no guarantee | MMIO registers, `setjmp`, signal flags (`volatile sig_atomic_t`) |
| **`_Atomic` / `std::atomic` relaxed** | can't be torn | yes | yes | **yes** | counters |
| **acquire / release** | – | limited, one direction | limited | yes | locks, publishing data |
| **seq_cst** | – | no | no (a fence is emitted) | yes | default `std::atomic` |
| **`asm volatile("" ::: "memory")`** | compiler barrier | **no**, across the barrier | **yes**: no instruction is emitted | – | stopping compiler reordering only |

✅ `volatile`: both loads stay, even though `*p + *p` looks like it could load once:
```c
int vol(volatile int *p) { return *p + *p; }
```
```llvm
%2 = load volatile i32, ptr %0, align 4, !tbaa !6
%3 = load volatile i32, ptr %0, align 4, !tbaa !6
```
In assembly they're two plain `ldr`s. **`volatile` adds no fences**, so the CPU can still reorder them with other accesses. For device registers on ARM, ordering also needs the page mapped as **Device memory** (or explicit `dmb`/`dsb`).

✅ Atomics and memory orders (`memory_order_relaxed` is `monotonic` in IR):
```llvm
%1 = atomicrmw add ptr @acnt, i32 1 monotonic, align 4
%2 = load atomic i32, ptr @acnt acquire, align 4
store atomic i32 0, ptr @acnt release, align 4
fence seq_cst
```

| IR                     | AArch64 (ARMv8.0)            | AArch64 + LSE (`-march=armv8.1-a`) | x86-64                       |
| ---------------------- | ---------------------------- | ---------------------------------- | ---------------------------- |
| `load atomic acquire`  | ✅ `ldar` (`ldapr` with RCpc) | same                               | plain `mov` (TSO)            |
| `store atomic release` | ✅ `stlr`                     | same                               | plain `mov`                  |
| `store atomic seq_cst` | `stlr`                       | same                               | `xchg` (or `mov` + `mfence`) |
| `atomicrmw add`        | ✅ `ldxr`/`stxr` retry loop   | ✅ `ldadd` (`ldaddal` for seq_cst)  | ✅ `lock xadd`                |
| `cmpxchg`              | `ldaxr`/`stlxr` loop         | `cas` / `casal`                    | `lock cmpxchg`               |
| `fence seq_cst`        | ✅ `dmb ish`                  | same                               | ✅ `mfence`                   |

Why x86 needs almost nothing: **TSO** already orders loads with loads and stores with stores. Only store→load reordering is allowed, so only seq_cst stores and fences need an instruction. AArch64 is **weakly ordered**, so acquire/release are real instructions. See [[x64 SPARC AArch64]].

Other barriers: `dsb` (wait for memory accesses to *complete*, used around MMIO and cache/TLB maintenance) and `isb` (flush the pipeline, needed after changing system registers or writing code).

---

## 3. `const` and friends: what the compiler can and can't conclude

- **A `const` object** (`const int table[4] = {…};`) can never legally change → IR **`constant`** global → **`.rodata`**. ✅
  ```llvm
  @table = dso_local constant [4 x i32] [i32 1, i32 2, i32 3, i32 4], align 4
  ```
  If its address is never taken, it's folded away and never emitted. ✅ `kconst` disappeared.
- **A pointer to const** (`const int *p`) means only "I won't write through *this* pointer". The object can still change through another alias, and casting `const` away is legal when the object itself isn't const. So **`const int *` does not produce `readonly`**. Clang infers `readonly` from the function body instead. ✅ (`b` got `readonly` because the loop only reads it.)
- C++:

| Keyword                 | Meaning                                                                                                                                            |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `constexpr`             | Value or function *can* be evaluated at compile time                                                                                               |
| `consteval` (C++20)     | Function *must* be evaluated at compile time (an "immediate function")                                                                             |
| `constinit` (C++20)     | Static/thread-local variable must be initialized at compile time (no dynamic init, so no static-init-order problem); the variable is still mutable |
| `mutable`               | Member that may change even in a `const` object (caches, mutexes)                                                                                  |
| `const` member function | `this` is `const T*`                                                                                                                               |
  
- `unnamed_addr` / `local_unnamed_addr` on globals: the address doesn't matter, only the contents, so identical constants can be **merged**. ✅ Clang adds these widely.

---

## 4. Storage duration, linkage, and where things land in ELF

| C / C++                                           | Storage    | Linkage                                               | LLVM IR                                                        | ELF section / directive                               |
| ------------------------------------------------- | ---------- | ----------------------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------- |
| `int g = 1;` (file scope)                         | static     | external                                              | `global i32 1`                                                 | `.data`, `.globl g`                                   |
| `int z[100];`                                     | static     | external                                              | ✅ `global [100 x i32] zeroinitializer`                         | ✅ `.bss` (takes no file space)                        |
| `int z;` with `-fcommon` (tentative definition)   | static     | external                                              | ✅ `common global`                                              | `.comm z,4,4`                                         |
| `static int counter;`                             | static     | **internal**                                          | ✅ `internal unnamed_addr global`                               | `.bss`, no `.globl`                                   |
| `const int t[] = {…};`                            | static     | external in C, **internal in C++** at namespace scope | `constant`                                                     | `.rodata`                                             |
| local `int x;`                                    | automatic  | none                                                  | `alloca` → usually promoted to SSA registers by `mem2reg`/SROA | stack frame or registers                              |
| `static int x;` inside a function                 | static     | none                                                  | `internal global`                                              | `.bss`/`.data`                                        |
| `extern int g;`                                   | –          | external                                              | `@g = external global i32`                                     | undefined symbol, resolved by the linker              |
| `_Thread_local int t;`                            | **thread** | external                                              | ✅ `thread_local global`                                        | ✅ `.tbss` / `.tdata`                                  |
| `__attribute__((weak)) int w = 3;`                | static     | weak                                                  | ✅ `weak global`                                                | ✅ `.weak w`                                           |
| `__attribute__((visibility( "hidden")))`          | –          | –                                                     | ✅ `hidden global`                                              | ✅ `.hidden sym`                                       |
| `__attribute__((section( ".mysec")))`             | –          | –                                                     | `section ".mysec"`                                             | `.section .mysec`                                     |
| `__attribute__((used))`                           | –          | –                                                     | `@llvm.used`                                                   | kept even if unreferenced                             |
| `__attribute__((constructor))` / C++ dynamic init | –          | –                                                     | `@llvm.global_ctors`                                           | `.init_array` (run by the startup code before `main`) |

**Old and reused storage keywords:**
- `auto`: storage-class keyword in C (means automatic, the default). C++11 reused it for **type deduction**. C23 also allows it for type inference.
- `register`: a hint to keep a variable in a register; you can't take its address. Ignored by modern optimizers. **Removed in C++17**, still valid in C.
- `extern "C"` (C++): no name mangling and C calling convention.

**C++ linkage specifics** ✅:
```llvm
$_Z1fi = comdat any
define linkonce_odr dso_local noundef i32 @_Z1fi(i32 noundef %0) comdat         ; inline int f(int)
define linkonce_odr dso_local noundef i32 @_Z2sqIiET_S0_(i32 noundef %0) comdat ; template sq<int>
```
- **`linkonce_odr`**: each object file may hold a copy; the linker keeps one (one-definition rule). It may be dropped entirely if unused.
- **`weak_odr`**: like that, but must be kept (explicit template instantiations).
- **`comdat`**: ELF COMDAT group, so the linker deduplicates the whole group together.
- **`dso_local`**: the symbol resolves inside this shared object/executable, so no GOT access is needed.
- C `inline` is different: a plain `inline` definition in C is an *inline definition only*, and exactly one translation unit must provide an `extern inline` (or non-inline) definition. That's the opposite of the GNU89 rules.

---

## 5. Thread-local storage in detail

| Source | IR | Linux AArch64 asm |
| --- | --- | --- |
| `_Thread_local` / `thread_local` / `__thread` | `thread_local global` (+ optional `localdynamic`, `initialexec`, `localexec`) | `.tbss` (zero) or `.tdata` (initialized), flags `"awT"` |

Accesses go through `llvm.threadlocal.address` in IR ✅, then depend on the **TLS model**:

| Model | When | AArch64 code |
| --- | --- | --- |
| **local-exec** | Executable, variable defined in it | ✅ `mrs x8, tpidr_el0` → `add x8, x8, :tprel_hi12:t` → `add x8, x8, :tprel_lo12_nc:t` |
| **initial-exec** | Executable, variable in a library loaded at startup | `mrs tpidr_el0` + offset loaded from the GOT |
| **general-dynamic** (TLS descriptors) | Shared library (`-fPIC`) | ✅ `adrp x0, :tlsdesc:t` → `ldr x1, [x0, :tlsdesc_lo12:t]` → `.tlsdesccall t` → `blr x1` |
| **local-dynamic** | Several TLS variables in the same library | One descriptor call for the module, then offsets |

- The thread pointer: AArch64 `tpidr_el0`; ✅ x86-64 the `%fs` segment (`movl %fs:tls_counter@TPOFF, %eax`).
- **C++ `thread_local` with dynamic initialization** ✅ gets a **wrapper function** (`_ZTW3dyn`, `weak_odr hidden`), an init function (`_ZTH3dyn` → `__tls_init`) and a guard (`@__tls_guard = internal thread_local global i8`). Every access calls the wrapper, which initializes on first use in each thread. `constinit` or a constant initializer avoids that cost.

---

## 6. Function-level keywords and attributes

| C / C++ | LLVM IR | Effect |
| --- | --- | --- |
| `inline` | `inlinehint` (weak hint) | Mostly about linkage today; the inliner uses its own cost model |
| `__attribute__((always_inline))` | `alwaysinline` | Inlined even at `-O0` (an error if it can't be) |
| `__attribute__((noinline))` | `noinline` | Never inlined |
| `_Noreturn`, `[[noreturn]]` | `noreturn`; the call is followed by `unreachable` | Code after the call is dead |
| `noexcept` | `nounwind` (at `-O2`); at `-O0` ✅ clang wraps calls with a `personality` + `__clang_call_terminate` handler | No unwind tables needed; `std::terminate` if something throws anyway |
| `__attribute__((const))` | `memory(none)` | Result depends only on the arguments → CSE, hoisting |
| `__attribute__((pure))` | `memory(read)` | May read memory, no writes |
| `__attribute__((cold))` / `hot` | `cold` / `hot` | Placement (`.text.unlikely`), size vs speed |
| `__attribute__((naked))` | `naked` | No prologue or epilogue; body must be inline asm |
| `[[clang::musttail]] return f(x);` | `musttail call` | Guaranteed tail call (`b`, not `bl`), or a compile error |
| (optimizer) | `tail call` marker | Tail call allowed but not required |
| `__attribute__((nonnull))` / C++ `&` | `nonnull`, `dereferenceable(N)` | Null checks removed |
| `__attribute__((pcs("aapcs-vfp")))`, `__vectorcall`, `preserve_most` | `cc N` / `aarch64_vector_pcs`, `preserve_mostcc` | Calling convention |
| struct returned by value | `sret` param | AArch64 passes its address in **x8** |
| small int args | `zeroext` / `signext` | Who extends `char`/`short` to 32 bits |
| aggregate passed by value on the stack | `byval` | Copy made by the caller |

Clang and the `FunctionAttrs` pass also **infer** `nounwind`, `nofree`, `nosync`, `norecurse`, `willreturn`, `mustprogress` ✅. `mustprogress` comes from the C++ rule that a side-effect-free infinite loop is UB, which lets the optimizer delete such loops.

---

## 7. Undefined behavior as optimization keywords

The source language has no keyword for these, but its rules become IR flags.

| Rule | IR | Example ✅ |
| --- | --- | --- |
| Signed overflow is UB | **`nsw`** (no signed wrap) | `int sx(int x) { return x + 1 > x; }` → `ret i32 1`. The `unsigned` version keeps the compare, because unsigned overflow wraps |
| Unsigned can't overflow (proven) | `nuw` | Index arithmetic |
| Division known exact | `exact` on `sdiv`/`udiv`/`lshr`/`ashr` | Pointer differences |
| Out-of-bounds indexing is UB | `getelementptr inbounds` | Address arithmetic without overflow |
| Fast-math (`-ffast-math`) | `nnan ninf nsz arcp contract afn reassoc` (`fast` = all) | Reassociating reductions so they vectorize |
| `-ffp-contract=fast` / `#pragma STDC FP_CONTRACT ON` | `contract`, `llvm.fmuladd` | Fused `fmadd` on AArch64 |
| `__builtin_unreachable()` / `std::unreachable()` | `unreachable` | Dead paths removed |
| `__builtin_assume(c)` / `[[assume(c)]]` | `llvm.assume(i1 %c)` | Range facts for later passes |
| `__builtin_expect(x, 1)` / `[[likely]]` | `llvm.expect` → `!prof !{"branch_weights", …}` | Hot path placed as the fall-through |
| Reading an uninitialized value | `undef` / `poison`, `freeze` | Why `noundef` matters |

---

## 8. Inline assembly keywords

```c
__asm__ volatile ("" ::: "memory");   // compiler barrier
```
✅ → `tail call void asm sideeffect "", "~{memory}"()`, and **no instruction** in the output.

| Source | IR | Meaning |
| --- | --- | --- |
| `asm volatile` | `sideeffect` | Don't delete or hoist it, even if its outputs look unused |
| `"memory"` clobber | `~{memory}` | Asm may read or write any memory, so values cached in registers must be stored before and reloaded after |
| `"cc"` clobber | `~{cc}` | Condition flags change (NZCV on AArch64) |
| `"=r"(out) : "r"(in)` | `"=r,r"` constraint string | Register operands; `"m"` memory, `"i"` immediate, `"w"` (AArch64) a SIMD/FP register |
| `asm goto` | `callbr` | Asm may jump to C labels |
| `register int x asm("x19");` | named register | Pin a variable to a register (global register variables) |

---

## 9. Assembly-only directives worth knowing

| Directive | Meaning |
| --- | --- |
| `.text`, `.data`, `.bss`, `.section .rodata,"a",@progbits` | Choose the section ✅ |
| `.section .tbss,"awT",@nobits` | TLS zero-initialized (`T` = TLS, `@nobits` = no file space) ✅ |
| `.globl sym` / `.weak sym` / `.hidden sym` / `.local sym` | Binding and visibility ✅ |
| `.comm sym, size, align` / `.lcomm` | Common (tentative) symbol |
| `.type sym, %function` / `.size sym, .-sym` | ELF symbol type and size (for debuggers and the linker) |
| `.p2align 2` / `.balign 16` | Align to 2^N / N bytes |
| `.byte` `.hword` `.word` `.xword` `.ascii` `.asciz` | Emit data |
| `.L…` labels | Local labels, not put in the symbol table (Apple uses `L…`). Your `platform.h` `LABEL()` macro handles this |
| `.cfi_startproc` / `.cfi_def_cfa` / `.cfi_offset` | Call-frame info for unwinding (`.eh_frame`) |
| `.tlsdesccall sym` | Marks the TLS-descriptor call for linker relaxation ✅ |
| `:lo12:`, `:tprel_hi12:`, `:got:`, `:tlsdesc:` | Relocation operators: which part of an address an instruction holds |
| Mach-O (Apple): `@PAGE`, `@PAGEOFF`, `__TEXT,__text`, `_` symbol prefix | Same ideas, different object format |

---

## 10. Interview quick answers
- **`volatile` vs atomic?** `volatile` stops the *compiler* from removing or merging accesses. It doesn't make them atomic and emits no fences, so it isn't for threads. Atomics give indivisible accesses plus ordering (`ldar`/`stlr`/`dmb` on AArch64).
- **What does `restrict` buy you?** `noalias` in IR. The vectorizer drops runtime overlap checks, loads can be hoisted past stores, values stay in registers. Lying about it is UB.
- **Does `const int *p` let the compiler assume `*p` doesn't change?** No. Only a `const` *object* (or `readonly`, proven by analysis) does. Another alias can write it, and a function call might.
- **Where does a zero-initialized global go?** `.bss`, type `NOBITS`: in memory but not in the file. The loader maps zero pages (on bare metal, crt0 zeroes it).
- **`static` means three things:** internal linkage (file scope), static storage duration (inside a function), and in C++ a class-level member. In IR the first two are an `internal` global.
- **How is a `thread_local` accessed?** Through the thread pointer (`tpidr_el0` / `%fs`) plus an offset. The cost depends on the TLS model: local-exec is 3 instructions, general-dynamic is a descriptor call.
- **Why can `x + 1 > x` be folded to true for `int` but not `unsigned`?** Signed overflow is UB, so `add` gets `nsw`. Unsigned wraps by definition.
