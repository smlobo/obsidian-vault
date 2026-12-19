## Headers
```
readelf -h
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              REL (Relocatable file)
  Machine:                           AArch64
  Version:                           0x1
  Entry point address:               0x0
  Start of program headers:          0 (bytes into file)
  Start of section headers:          2288 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           0 (bytes)
  Number of program headers:         0
  Size of section headers:           64 (bytes)
  Number of section headers:         22
  Section header string table index: 21
```

## Sections
```
readelf -S
```
### .rodata
```C
const int readOnly = 100;
const float readOnlyFloat = 3.142;

const int* getReadOnly() {
    return &readOnly;
}
```

```assembly
	.text
	.align	2
	.global	getReadOnly
	.type	getReadOnly, %function
getReadOnly:
.LFB0:
	.cfi_startproc
	adrp	x0, readOnly
	add	x0, x0, :lo12:readOnly
	ret
	.cfi_endproc
.LFE0:
	.size	getReadOnly, .-getReadOnly
```

```bash
readelf -S rodata.o
[ 4] .rodata PROGBITS 0000000000000000 00000040 0000000000000008 0000000000000000 A 0 0 4

readelf -s rodata.o
 9: 0000000000000000 4 OBJECT GLOBAL DEFAULT 4 readOnly
10: 0000000000000004 4 OBJECT GLOBAL DEFAULT 4 readOnlyFloat

readelf -x .rodata rodata.o
Hex dump of section '.rodata':
0x00000000 64000000 87164940 d.....I@
```
### Relocations
```bash
readelf -r rodata.o

Relocation section '.rela.text' at offset 0x248 contains 2 entries:
  Offset          Info           Type           Sym. Value    Sym. Name + Addend
000000000000  000c00000113 R_AARCH64_ADR_PRE 0000000000000000 readOnly + 0
000000000004  000c00000115 R_AARCH64_ADD_ABS 0000000000000000 readOnly + 0
```

### Disassembly
```bash
objdump -dr rodata.o
rodata.o:     file format elf64-littleaarch64


Disassembly of section .text:

0000000000000000 <getReadOnly>:
   0:	90000000 	adrp	x0, 0 <getReadOnly>
			0: R_AARCH64_ADR_PREL_PG_HI21	readOnly
   4:	91000000 	add	x0, x0, #0x0
			4: R_AARCH64_ADD_ABS_LO12_NC	readOnly
   8:	d65f03c0 	ret
```

## Code Models
### Small
- default
- `-mcmodel=small`
- +/- 4GB
### Tiny
- `-mcmodel=tiny`
- +/- 1MB
```assembly
getReadOnly:                            // @getReadOnly
	adr	x0, readOnly
	ret
```

```bash

rodata.o:     file format elf64-littleaarch64


Disassembly of section .text:

0000000000000000 <getReadOnly>:
   0:	10000000 	adr	x0, 0 <getReadOnly>
			0: R_AARCH64_ADR_PREL_LO21	readOnly
   4:	d65f03c0 	ret
```
### Large
- `mcmodel=large` ( requires `fno-pic`)
- any address
```assembly
getReadOnly:                            // @getReadOnly
	movz	x0, #:abs_g0_nc:readOnly
	movk	x0, #:abs_g1_nc:readOnly
	movk	x0, #:abs_g2_nc:readOnly
	movk	x0, #:abs_g3:readOnly
	ret
```

```bash

rodata.o:     file format elf64-littleaarch64


Disassembly of section .text:

0000000000000000 <getReadOnly>:
   0:	d2800000 	mov	x0, #0x0                   	// #0
			0: R_AARCH64_MOVW_UABS_G0_NC	readOnly
   4:	f2a00000 	movk	x0, #0x0, lsl #16
			4: R_AARCH64_MOVW_UABS_G1_NC	readOnly
   8:	f2c00000 	movk	x0, #0x0, lsl #32
			8: R_AARCH64_MOVW_UABS_G2_NC	readOnly
   c:	f2e00000 	movk	x0, #0x0, lsl #48
			c: R_AARCH64_MOVW_UABS_G3	readOnly
  10:	d65f03c0 	ret
```
### .bss
- uninitialized data
```c
int largeBuffer[1024];

int* getLargeBuffer() {
    return largeBuffer;
}
```

```assembly
	.type	largeBuffer,@object             // @largeBuffer
	.bss
	.globl	largeBuffer
	.p2align	2, 0x0
largeBuffer:
	.zero	4096
	.size	largeBuffer, 4096
```

```bash
readelf -S bss.o
  [ 4] .bss              NOBITS           0000000000000000  0000004c
       0000000000001000  0000000000000000  WA       0     0     4

```
### .preinit_array, .init_array, .fini_array
- array of function pointers
- for glibc (note musl calls without argc, argv, envp)

| Array                                  | How glibc calls each entry |
| -------------------------------------- | -------------------------- |
| `.preinit_array`                       | `fn(argc, argv, envp)`     |
| `.init_array` (includes `constructor`) | `fn(argc, argv, envp)`     |
| `.fini_array` (includes `destructor`)  | `fn()`                     |
```bash
readelf -x .init_array init_fini
Hex dump of section '.init_array':
0x0001fd88 a4080000 00000000 60080000 00000000 ........`.......
0x0001fd98 fc080000 00000000 c0080000 00000000 ................

readelf -s init_fini | grep 8a4
66: 00000000000008a4 28 FUNC LOCAL DEFAULT 12 ctor_early
```
## PLT calls
```c
// executable.c
int addTen(int);
int main() {
    return addTen(1);
}

// shared_library.c
int addTen(int x) {
    return x + 10;
}
```

```bash
objdump -dr executable.o

executable.o:	file format elf64-littleaarch64

Disassembly of section .text:

0000000000000000 <main>:
       0: d10083ff     	sub	sp, sp, #0x20
       4: a9017bfd     	stp	x29, x30, [sp, #0x10]
       8: 910043fd     	add	x29, sp, #0x10
       c: b81fc3bf     	stur	wzr, [x29, #-0x4]
      10: 52800020     	mov	w0, #0x1                // =1
      14: 94000000     	bl	0x14 <main+0x14>
		0000000000000014:  R_AARCH64_CALL26	addTen
      18: a9417bfd     	ldp	x29, x30, [sp, #0x10]
      1c: 910083ff     	add	sp, sp, #0x20
      20: d65f03c0     	ret

readelf -r executable.o
Relocation section '.rela.text' at offset 0x190 contains 1 entry:
  Offset          Info           Type           Sym. Value    Sym. Name + Addend
000000000014  00070000011b R_AARCH64_CALL26  0000000000000000 addTen + 0
```
#### lazy binding (default)

```bash
readelf -s executable | grep -e '\(addTen\|Symbol\)'
Symbol table '.dynsym' contains 10 entries:
     8: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND addTen
Symbol table '.symtab' contains 90 entries:
    86: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND addTen

readelf -j .rela.plt executable

Relocation section '.rela.plt' at offset 0x578 contains 5 entries:
  Offset          Info           Type           Sym. Value    Sym. Name + Addend
000000020000  000300000402 R_AARCH64_JUMP_SL 0000000000000000 __libc_start_main@GLIBC_2.34 + 0
000000020008  000500000402 R_AARCH64_JUMP_SL 0000000000000000 __cxa_finalize@GLIBC_2.17 + 0
000000020010  000600000402 R_AARCH64_JUMP_SL 0000000000000000 __gmon_start__ + 0
000000020018  000700000402 R_AARCH64_JUMP_SL 0000000000000000 abort@GLIBC_2.17 + 0
000000020020  000800000402 R_AARCH64_JUMP_SL 0000000000000000 addTen + 0

objdump -dr -j .text executable
00000000000007a8 <main>:
 7a8:	d10083ff 	sub	sp, sp, #0x20
 7ac:	a9017bfd 	stp	x29, x30, [sp, #16]
 7b0:	910043fd 	add	x29, sp, #0x10
 7b4:	b81fc3bf 	stur	wzr, [x29, #-4]
 7b8:	52800020 	mov	w0, #0x1                   	// #1
 7bc:	97ffffad 	bl	670 <addTen@plt>
 7c0:	a9417bfd 	ldp	x29, x30, [sp, #16]
 7c4:	910083ff 	add	sp, sp, #0x20
 7c8:	d65f03c0 	ret

objdump -d -j .plt executable
0000000000000670 <addTen@plt>:
 670:	90000110 	adrp	x16, 20000 <__libc_start_main@GLIBC_2.34>
 674:	f9401211 	ldr	x17, [x16, #32]
 678:	91008210 	add	x16, x16, #0x20
 67c:	d61f0220 	br	x17
```

```bash
# before the call
gef➤ bt
#0 0x0000aaaaaaaa07bc in main () at executable.c:3
gef➤ p &_GLOBAL_OFFSET_TABLE_
$2 = (<variable (not text or data), no debug info> *) 0xaaaaaaabffb8
gef➤ x/gx 0xaaaaaaac0020
0xaaaaaaac0020 <addTen@got.plt>: 0x0000aaaaaaaa0610
gef➤ info files
...
0x0000aaaaaaaa0610 - 0x0000aaaaaaaa0680 is .plt
...
# after the call
gef➤ ni
gef➤ x/gx 0xaaaaaaac0020
0xaaaaaaac0020 <addTen@got.plt>: 0x0000fffff7f905a8
gef➤ info address addTen
Symbol "addTen" is a function at address 0xfffff7f905a8.
```

#### immediate binding
- **Hardened builds:** many distro packages are linked with `-z now`.
- **At run time:** `LD_BIND_NOW=1 ./file` forces immediate binding without relinking.
- **To check:** `readelf -d file | grep -E 'BIND_NOW|FLAGS'`. If it shows `BIND_NOW` or the `NOW` flag, binding is immediate.
