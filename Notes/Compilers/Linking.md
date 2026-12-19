#### PIE vs PIC

Both produce code that runs at any load address. They differ in what they assume about **global symbols**:

|-|`-fPIE` (executables)|`-fPIC` (shared libraries)|
|---|---|---|
|Its **own** global data, e.g. `&readOnly`|Direct PC-relative: `adrp` + `add :lo12:`|Through the **GOT**: `adrp :got:` + `ldr :got_lo12:`|
|Calls to its own global functions|Direct `bl`|Through the **PLT**|
|Why|Nothing can override the executable's own symbols|Another library or the executable may define the same symbol and take its place at load time (**symbol interposition**), so every global reference must go through a table the loader can patch|

So PIE is the cheaper of the two: it only goes through the GOT for symbols defined in _other_ modules.

#### Interpose

Use `LD_PRELOAD` to interpose on a global symbol
```c
// executable_global_int.c
extern int global_int;
int main() {
    return global_int;
}
// shared library libglobal_int.so
int global_int = 10;
// shared library libinterpose_library.so
int global_int = 255;
```

```bash
# GOT slot
readelf -r executable_global_int
00000001ffc8 000600000401 R_AARCH64_GLOB_DA 0000000000000000 global_int + 0
# gdb
gef➤ set environment LD_PRELOAD=libinterpose_library.so
gef➤ p/x &_GLOBAL_OFFSET_TABLE_
$4 = 0xaaaaaaabffb0
gef➤ x/gx 0xaaaaaaabffc8
0xaaaaaaabffc8: 0x0000fffff7fb0018
gef➤ | info files | grep \\.data | grep test
0x0000fffff7fb0010 - 0x0000fffff7fb001c is .data in /repos/test/C/libinterpose_library.so
0x0000fffff7f80010 - 0x0000fffff7f8001c is .data in /repos/test/C/libglobal_int.so
```
