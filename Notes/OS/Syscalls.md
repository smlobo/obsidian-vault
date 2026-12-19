## syscall register number

|Platform|Number in|Instruction|Notes|
|---|---|---|---|
|Linux AArch64|**x8**|`svc #0`|arguments x0–x5, result x0|
|Linux ARM32 (EABI), including 32-bit programs on an AArch64 kernel|**r7**|`svc #0`|the old OABI encoded the number in the immediate: `swi #0x900000+n`|
|macOS / iOS arm64|**x16**|`svc #0x80`|errors are signaled with the carry flag, not a negative x0. Apple doesn't support raw system calls; it expects you to go through libSystem|
|FreeBSD AArch64|x8|`svc #0`|different numbers from Linux|
|Windows ARM64|in the `svc` immediate (I believe)|`svc #N` in ntdll stubs|numbers change between builds; not a stable interface|
|Linux x86-64|**rax**|`syscall`|arguments rdi, rsi, rdx, **r10**, r8, r9; overwrites rcx and r11|
|Linux i386|eax|`int 0x80` / `sysenter`|arguments ebx, ecx, edx, esi, edi, ebp|