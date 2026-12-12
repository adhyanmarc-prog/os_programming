# Mapping Process Runtime Topography Using Low Level Hardware Debugging Infrastructure

## Source Code:

``` c
#include <stdio.h>
#include <stdlib.h>

int bss_global_var;

int main() {
    int stack_local_var = 42;

    int *heap_ptr = (int *)malloc(sizeof(int));
    if (heap_ptr == NULL) {
        return 1;
    }
    *heap_ptr = 99;

    printf("Addresses:\n");
    printf("BSS (Global): %p\n", (void*)&bss_global_var);
    printf("Stack (Local): %p\n", (void*)&stack_local_var);
    printf("Heap (Dynamic): %p\n", (void*)heap_ptr);

    printf("Ready for GDB inspection!\n");

    free(heap_ptr);
    return 0;
}
```

## Execution and Inspection:

### Compile with debug symbols:
``` bash
gcc -g demo.c -o demo
```

### Launch GDB, set a breakpoint at line 23, and run:
``` bash
gdb ./demo
```

Inside (gdb):
``` bash
break 23
run
```

### Map .bss bounds and inspect &bss_global_var:
Inside (gdb):
``` bash
info files
print &bss_global_var
```

### Compare with readelf -l:
``` bash
!readelf -l demo
```

### Extract kernel virtual memory mappings:
Inside (gdb):
``` bash
info proc mappings
```

### Audit stack, stack pointer and heap:
Inside (gdb):
``` bash
print stack_local_var
print &stack_local_var
x/4wx $sp
```

Inspecting the heap pointer and target value:
``` bash
print heap_ptr
x/1wd heap_ptr
```

## Outputs:

``` bash
break 23:
Breakpoint 1 at 0x1277: file demo.c, line 24.

Run:
Starting program: /mnt/c/Users/Lenovo/adhyan/os_programming/lab3.2/demo
[Thread debugging using libthread_db enabled]
Using host libthread_db library "/usr/lib/x86_64-linux-gnu/libthread_db.so.1".
Addresses:
BSS (Global): 0x555555558014
Stack (Local): 0x7fffffffde6c
Heap (Dynamic): 0x555555559010

Breakpoint 1, main () at demo.c:24
24          printf("Ready for GDB inspection!\n");

Info files:
Symbols from "/mnt/c/Users/Lenovo/adhyan/os_programming/lab3.2/demo".
Native process:
        Using the running image of child process 1522.
        While running this, GDB does not access memory from...

Local exec file:
        `/mnt/c/Users/Lenovo/adhyan/os_programming/lab3.2/demo',
        file type elf64-x86-64.
        Entry point: 0x5555555550e0
        0x0000555555554350 - 0x0000555555554374 is .note.gnu.build-id
        0x0000555555554374 - 0x0000555555554390 is .interp
        0x0000555555554390 - 0x00005555555543b4 is .gnu.hash
        0x00005555555543b8 - 0x00005555555544c0 is .dynsym
        0x00005555555544c0 - 0x000055555555457b is .dynstr
        0x000055555555457c - 0x0000555555554592 is .gnu.version
        0x0000555555554598 - 0x00005555555545d8 is .gnu.version_r
        0x00005555555545d8 - 0x0000555555554698 is .rela.dyn
        0x0000555555554698 - 0x0000555555554710 is .rela.plt
        0x0000555555555000 - 0x000055555555501b is .init
        0x0000555555555020 - 0x0000555555555080 is .plt
        0x0000555555555080 - 0x0000555555555090 is .plt.got
        0x0000555555555090 - 0x00005555555550e0 is .plt.sec
        0x00005555555550e0 - 0x00005555555552ad is .text
        0x00005555555552b0 - 0x00005555555552bd is .fini
        0x0000555555556000 - 0x0000555555556062 is .rodata
        0x0000555555556064 - 0x0000555555556098 is .eh_frame_hdr
        0x0000555555556098 - 0x0000555555556144 is .eh_frame
        0x0000555555556148 - 0x0000555555556178 is .note.gnu.property
        0x0000555555556178 - 0x0000555555556198 is .note.ABI-tag
        0x0000555555557d98 - 0x0000555555557da0 is .init_array
        0x0000555555557da0 - 0x0000555555557da8 is .fini_array
        0x0000555555557da8 - 0x0000555555557f98 is .dynamic
        0x0000555555557f98 - 0x0000555555558000 is .got
        0x0000555555558000 - 0x0000555555558010 is .data
        0x0000555555558010 - 0x0000555555558018 is .bss
        0x00007ffff7fc02a8 - 0x00007ffff7fc02cc is .note.gnu.build-id in /lib64/ld-linux-

x86-64.so.2:
        0x00007ffff7fc02d0 - 0x00007ffff7fc0408 is .hash in /lib64/ld-linux-x86-64.so.2
        0x00007ffff7fc0408 - 0x00007ffff7fc0564 is .gnu.hash in /lib64/ld-linux-x86-64.so.2
--Type <RET> for more, q to quit, c to continue without paging–

print &bss_global_var:
$1 = (int *) 0x555555558014 <bss_global_var>


!readelf -l demo:
Elf file type is DYN (Position-Independent Executable file)
Entry point 0x10e0
There are 14 program headers, starting at offset 64

Program Headers:
  Type           Offset             VirtAddr           PhysAddr
                 FileSiz            MemSiz              Flags  Align
  PHDR           0x0000000000000040 0x0000000000000040 0x0000000000000040
                 0x0000000000000310 0x0000000000000310  R      0x8
  INTERP         0x0000000000000374 0x0000000000000374 0x0000000000000374
                 0x000000000000001c 0x000000000000001c  R      0x1
      [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
  LOAD           0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000710 0x0000000000000710  R      0x1000
  LOAD           0x0000000000001000 0x0000000000001000 0x0000000000001000
                 0x00000000000002bd 0x00000000000002bd  R E    0x1000
  LOAD           0x0000000000002000 0x0000000000002000 0x0000000000002000
                 0x0000000000000198 0x0000000000000198  R      0x1000
  LOAD           0x0000000000002d98 0x0000000000003d98 0x0000000000003d98
                 0x0000000000000278 0x0000000000000280  RW     0x1000
  DYNAMIC        0x0000000000002da8 0x0000000000003da8 0x0000000000003da8
                 0x00000000000001f0 0x00000000000001f0  RW     0x8
  NOTE           0x0000000000000350 0x0000000000000350 0x0000000000000350
                 0x0000000000000024 0x0000000000000024  R      0x4
  NOTE           0x0000000000002148 0x0000000000002148 0x0000000000002148
                 0x0000000000000030 0x0000000000000030  R      0x8
  NOTE           0x0000000000002178 0x0000000000002178 0x0000000000002178
                 0x0000000000000020 0x0000000000000020  R      0x4
  GNU_PROPERTY   0x0000000000002148 0x0000000000002148 0x0000000000002148
                 0x0000000000000030 0x0000000000000030  R      0x8
  GNU_EH_FRAME   0x0000000000002064 0x0000000000002064 0x0000000000002064
                 0x0000000000000034 0x0000000000000034  R      0x4
  GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000000 0x0000000000000000  RW     0x10
  GNU_RELRO      0x0000000000002d98 0x0000000000003d98 0x0000000000003d98
                 0x0000000000000268 0x0000000000000268  R      0x1

 Section to Segment mapping:
  Segment Sections...
   00
   01     .interp
   02     .note.gnu.build-id .interp .gnu.hash .dynsym .dynstr .gnu.version .gnu.version_r .rela.dyn .rela.plt
   03     .init .plt .plt.got .plt.sec .text .fini
   04     .rodata .eh_frame_hdr .eh_frame .note.gnu.property .note.ABI-tag
   05     .init_array .fini_array .dynamic .got .data .bss
   06     .dynamic
   07     .note.gnu.build-id
   08     .note.gnu.property
   09     .note.ABI-tag
   10     .note.gnu.property
   11     .eh_frame_hdr
   12
   13     .init_array .fini_array .dynamic .got


info proc mappings:
process 1522
Mapped address spaces:

Start Addr         End Addr           Size               Offset             Perms File
0x0000555555554000 0x0000555555555000 0x1000             0x0                r--p  /mnt/c/Users/Lenovo/adhyan/os_programming/lab3.2/demo
0x0000555555555000 0x0000555555556000 0x1000             0x1000             r-xp  /mnt/c/Users/Lenovo/adhyan/os_programming/lab3.2/demo
0x0000555555556000 0x0000555555557000 0x1000             0x2000             r--p  /mnt/c/Users/Lenovo/adhyan/os_programming/lab3.2/demo
0x0000555555557000 0x0000555555558000 0x1000             0x2000             r--p  /mnt/c/Users/Lenovo/adhyan/os_programming/lab3.2/demo
0x0000555555558000 0x0000555555559000 0x1000             0x3000             rw-p  /mnt/c/Users/Lenovo/adhyan/os_programming/lab3.2/demo
0x0000555555559000 0x000055555557a000 0x21000            0x0                rw-p  [heap]
0x00007ffff7c00000 0x00007ffff7c28000 0x28000            0x0                r--p  /usr/lib/x86_64-linux-gnu/libc.so.6
0x00007ffff7c28000 0x00007ffff7dc0000 0x198000           0x28000            r-xp  /usr/lib/x86_64-linux-gnu/libc.so.6
0x00007ffff7dc0000 0x00007ffff7e0e000 0x4e000            0x1c0000           r--p  /usr/lib/x86_64-linux-gnu/libc.so.6
0x00007ffff7e0e000 0x00007ffff7e12000 0x4000             0x20e000           r--p  /usr/lib/x86_64-linux-gnu/libc.so.6
0x00007ffff7e12000 0x00007ffff7e14000 0x2000             0x212000           rw-p  /usr/lib/x86_64-linux-gnu/libc.so.6
0x00007ffff7e14000 0x00007ffff7e21000 0xd000             0x0                rw-p
0x00007ffff7fad000 0x00007ffff7fb0000 0x3000             0x0                rw-p
0x00007ffff7fb6000 0x00007ffff7fb8000 0x2000             0x0                rw-p
0x00007ffff7fb8000 0x00007ffff7fbc000 0x4000             0x0                r--p  [vvar]
0x00007ffff7fbc000 0x00007ffff7fbe000 0x2000             0x0                r--p  [vvar_vclock]
0x00007ffff7fbe000 0x00007ffff7fc0000 0x2000             0x0                r-xp  [vdso]
0x00007ffff7fc0000 0x00007ffff7fc1000 0x1000             0x0                --Type <RET> for more, q to quit, c to continue without paging–

print stack_local_var:
$2 = 42

print &stack_local_var:
$3 = (int *) 0x7fffffffde6c

x/4wx $sp:
0x7fffffffde60: 0x00000000      0x00000000      0x00000000      0x0000002a

print heap_ptr: 
$4 = (int *) 0x555555559010

x/1wd heap_ptr: 
0x555555559010: 99


```
