#### Static binary (no ld.so)
```
kernel: execve
├─ maps the PT_LOAD segments, zero-fills .bss (MemSiz > FileSiz)
├─ builds the stack: argc, argv, envp, auxv
└─ jumps to e_entry ─────────────────────────────────────────────────────┐
                                                                         ▼
_start                                   [crt1.o]
└─ __libc_start_main(main, argc, argv…)  [libc.a, copied into the binary]
   ├─ BEFORE main
   │  ├─ self-setup that ld.so would otherwise do:
   │  │    TLS, IRELATIVE relocations (ifuncs), static-PIE self-relocation
   │  ├─ stack canary from AT_RANDOM, stdio and locale init
   │  ├─ registers the .fini_array runner with __cxa_atexit
   │  ├─ .preinit_array
   │  ├─ _init                           [crti.o prologue + crtn.o epilogue]
   │  └─ .init_array                     [frame_dummy from crtbegin.o, your constructors]
   ├─ main(argc, argv, envp)
   └─ AFTER main: exit(ret)
      ├─ atexit / __cxa_atexit handlers, in reverse registration order
      │  └─ .fini_array (destructors, __do_global_dtors_aux from crtbegin.o), then _fini
      ├─ _IO_cleanup: flush stdio
      └─ _exit → svc: exit_group (x8 = 94)
```
#### Dynamic PIE (default)
```
kernel: execve
├─ maps the executable's PT_LOAD segments at a random base, zero-fills .bss
├─ reads PT_INTERP → maps ld-linux-aarch64.so.1
├─ builds the stack: argc, argv, envp, auxv (AT_ENTRY, AT_PHDR, AT_BASE, AT_RANDOM)
└─ jumps to ld.so's entry, not to your _start ────────────────────────┐
                                                                      ▼
ld.so  (_start → _dl_start → dl_main)
├─ relocates itself
├─ loads DT_NEEDED: libc.so.6 and others (breadth-first, in link order)
├─ symbol lookup in interposition order; applies RELATIVE, GLOB_DAT
│   (and JUMP_SLOT if BIND_NOW; otherwise lazy through PLT0 → _dl_runtime_resolve)
├─ TLS setup; RELRO mprotect
├─ _dl_init
│  ├─ the executable's .preinit_array
│  └─ each library's DT_INIT + .init_array, dependencies first (libc's own init first)
└─ jumps to AT_ENTRY ─────────────────────────────────────────────────┐
                                                                      ▼
_start                                   [Scrt1.o]
└─ bl __libc_start_main@plt  → (PLT/GOT) → libc.so.6
   __libc_start_main(main, argc, argv, …, rtld_fini = _dl_fini, stack_end)
   ├─ BEFORE main
   │  ├─ stack canary, registers rtld_fini with __cxa_atexit
   │  ├─ _init                           [crti.o + crtn.o]
   │  └─ the executable's .init_array    [frame_dummy, your constructors]
   ├─ __libc_start_call_main → main(argc, argv, envp)
   └─ AFTER main: exit(ret)
      ├─ atexit handlers, in reverse order (yours first, because they were registered later)
      │  └─ _dl_fini  [ld.so]: .fini_array + DT_FINI for the executable and every library,
      │               in reverse dependency order (destructors, __do_global_dtors_aux)
      ├─ _IO_cleanup: flush stdio
      └─ _exit → svc: exit_group (x8 = 94); the kernel keeps status & 0xff
```
#### Misc
**`linux-vdso.so.1`: virtual dynamic shared object**

- It's **not a file on disk**. The **kernel** maps it into every process and announces its address in auxv (`AT_SYSINFO_EHDR`). That's why there's no `=>` path.
- It contains kernel-provided code for system calls that only _read_ kernel data, so they can run in **user space with no `svc`**: `clock_gettime`, `gettimeofday`, `clock_getres`, and on AArch64 `rt_sigreturn` as the signal trampoline.
- libc's `clock_gettime` calls into it, which makes reading the time cost a few nanoseconds instead of a kernel entry. It's the vDSO I mentioned for your no-libc `clock_gettime` exercise; without libc, you'd have to parse auxv and its ELF yourself to use it.
- You can see it in gdb with `info sharedlibrary` or `vmmap` (listed as `[vdso]`, next to `[vvar]`, the data page it reads from).

**`libc.so.6 => /usr/lib/aarch64-linux-gnu/libc.so.6`**

- It's the program's only real `DT_NEEDED` entry: glibc, with `__libc_start_main`, `printf`, `exit` and so on.
- `=>` shows how the name in `DT_NEEDED` (`libc.so.6`, the soname) was resolved to a path. The loader searches `DT_RPATH`, `LD_LIBRARY_PATH`, `DT_RUNPATH`, /etc/ld.so.cache, then the default directories.
- `.6` is the ABI version in the soname. It hasn't changed in decades, because glibc keeps old interfaces through **symbol versioning** (`printf@GLIBC_2.17`).

**/lib/ld-linux-aarch64.so.1: the dynamic loader**

- This is the `PT_INTERP` path, written as an **absolute path** inside the executable. The kernel mapped it, and it then loaded everything else. It isn't looked up by search path.
- It's also a shared library in its own right: libc depends on it for `_dl_*` functions, `__tls_get_addr` and similar.
- It can run programs directly: `/lib/ld-linux-aarch64.so.1 ./file`. `ldd` itself is mostly a shell script that runs the loader with `LD_TRACE_LOADED_OBJECTS=1`.