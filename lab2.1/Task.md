# C Standard Library, Static vs. Dynamic Linking, and ELF Binary Inspection:
This task contains the source code, execution walkthrough, binary inspection analysis, and knowledge check solutions for exploring how C programs link to the C Standard Library (libc) and how Linux ELF binaries are structured.

## Overview:
When compiling and running a C program, the toolchain relies on two distinct parts of the C Standard Library (glibc on Linux):

1. Header Files (.h): Located in /usr/include/. They act like a "construction manual," providing function declarations, macros, and data types to the compiler, containing no executable machine code.

2. Library Files (.a and .so): Located in /lib/ and /usr/lib/ (e.g., /lib/x86_64-linux-gnu/). They contain the actual precompiled machine instructions for functions like printf(), getpid(), and time().

## Source Code (`procinfo.c`):
``` c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <time.h>

int main(void) {
    pid_t my_pid = getpid();
    pid_t my_ppid = getppid();

    time_t current_time = time(NULL);
    struct tm *time_info = localtime(&current_time);;

    printf("=== Process Information ===\n");
    printf("My Process ID (PID):  %d\n", my_pid);
    printf("Parent Process ID:    %d\n", my_ppid);
    printf("Current Time:         %s", asctime(time_info));
    printf("Executable Path:      /proc/self/exe\n");

    return 0;
}
```
## Lab Execution and Binary Comparision:
1. Dynamic Linking (Default):
``` bash
gcc procinfo.c -o procinfo
./procinfo
ls -lh procinfo
```
2. Static Linking:
``` bash
gcc -static procinfo.c -o procinfo_static
./procinfo_static
ls -lh procinfo_static
```

## ELF Inspection with readelf and ldd:
1. ELF Header(readelf -h):
Verifies that the file is a valid ELF executable and checks CPU architecture compatibility:
``` bash
readelf -h procinfo
```

2. Program Headers(readelf -l):
Inspects memory segments mapped by the OS loader:
``` bash
readelf -l procinfo
```

3. Dynamic Section & Dependency Tracing (readelf -d & ldd):
``` bash
readelf -d procinfo
ldd procinfo
ldd procinfo_static #the output will display "not a dynamic executable"
```

## Execution and Inspection Results:
1. Running procinfo:
``` bash
=== Process Information ===
My Process ID (PID):  12451
Parent Process ID:    8834
Current Time:         Sun Nov 22 18:31:33 2026
Executable Path:      /proc/self/exe
```

2. Linking & ELF Inspection Outputs:
Dynamic vs. Static Size (ls -lh procinfo procinfo_static):
``` bash
-rwxr-xr-x 1 oden oden  16K Nov 22 18:03 procinfo
-rwxr-xr-x 1 oden oden 961K Nov 22 18:03 procinfo_static
```
ELF Header (readelf -h procinfo):
``` bash
ELF Header:
  Magic:   7f 45 4c 46 02 01 01 00 00 00 00 00 00 00 00 00 
  Class:                             ELF64
  Data:                              2's complement, little endian
  Version:                           1 (current)
  OS/ABI:                            UNIX - System V
  ABI Version:                       0
  Type:                              DYN (Position-Independent Executable file)
  Machine:                           Advanced Micro Devices X86-64
  Version:                           0x1
  Entry point address:               0x1140
  Start of program headers:          64 (bytes into file)
  Start of section headers:          14264 (bytes into file)
  Flags:                             0x0
  Size of this header:               64 (bytes)
  Size of program headers:           56 (bytes)
  Number of program headers:         14
  Size of section headers:           64 (bytes)
  Number of section headers:         31
  Section header string table index: 30 
```
Program Headers (readelf -l procinfo):
``` bash
Elf file type is DYN (Position-Independent Executable file)
Entry point 0x1140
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
                 0x00000000000007b8 0x00000000000007b8  R      0x1000
  LOAD           0x0000000000001000 0x0000000000001000 0x0000000000001000
                 0x0000000000000311 0x0000000000000311  R E    0x1000
  LOAD           0x0000000000002000 0x0000000000002000 0x0000000000002000
                 0x00000000000001d8 0x00000000000001d8  R      0x1000
  LOAD           0x0000000000002d80 0x0000000000003d80 0x0000000000003d80
                 0x0000000000000290 0x0000000000000298  RW     0x1000
  DYNAMIC        0x0000000000002d90 0x0000000000003d90 0x0000000000003d90
                 0x00000000000001f0 0x00000000000001f0  RW     0x8
  NOTE           0x0000000000000350 0x0000000000000350 0x0000000000000350
                 0x0000000000000024 0x0000000000000024  R      0x4
  NOTE           0x0000000000002188 0x0000000000002188 0x0000000000002188
                 0x0000000000000030 0x0000000000000030  R      0x8
  NOTE           0x00000000000021b8 0x00000000000021b8 0x00000000000021b8
                 0x0000000000000020 0x0000000000000020  R      0x4
  GNU_PROPERTY   0x0000000000002188 0x0000000000002188 0x0000000000002188
                 0x0000000000000030 0x0000000000000030  R      0x8
  GNU_EH_FRAME   0x00000000000020a0 0x00000000000020a0 0x00000000000020a0
                 0x0000000000000034 0x0000000000000034  R      0x4
  GNU_STACK      0x0000000000000000 0x0000000000000000 0x0000000000000000
                 0x0000000000000000 0x0000000000000000  RW     0x10
  GNU_RELRO      0x0000000000002d80 0x0000000000003d80 0x0000000000003d80
                 0x0000000000000280 0x0000000000000280  R      0x1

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
```
Dynamic Section (readelf -d) & Dependencies (ldd):
``` bash
Dynamic section at offset 0x2d90 contains 27 entries:
  Tag        Type                         Name/Value
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000000c (INIT)               0x1000
 0x000000000000000d (FINI)               0x1304
 0x0000000000000019 (INIT_ARRAY)         0x3d80
 0x000000000000001b (INIT_ARRAYSZ)       8 (bytes)
 0x000000000000001a (FINI_ARRAY)         0x3d88
 0x000000000000001c (FINI_ARRAYSZ)       8 (bytes)
 0x000000006ffffef5 (GNU_HASH)           0x390
 0x0000000000000005 (STRTAB)             0x508
 0x0000000000000006 (SYMTAB)             0x3b8
 0x000000000000000a (STRSZ)              208 (bytes)
 0x000000000000000b (SYMENT)             24 (bytes)
 0x0000000000000015 (DEBUG)              0x0
 0x0000000000000003 (PLTGOT)             0x3f80
 0x0000000000000002 (PLTRELSZ)           192 (bytes)
 0x0000000000000014 (PLTREL)             RELA
 0x0000000000000017 (JMPREL)             0x6f8
 0x0000000000000007 (RELA)               0x638
 0x0000000000000008 (RELASZ)             192 (bytes)
 0x0000000000000009 (RELAENT)            24 (bytes)
 0x000000000000001e (FLAGS)              BIND_NOW
 0x000000006ffffffb (FLAGS_1)            Flags: NOW PIE
 0x000000006ffffffe (VERNEED)            0x5f8
 0x000000006fffffff (VERNEEDNUM)         1
 0x000000006ffffff0 (VERSYM)             0x5d8
 0x000000006ffffff9 (RELACOUNT)          3
 0x0000000000000000 (NULL)               0x0


	linux-vdso.so.1 (0x00007fbfd5a73000)                                              # ldd output
	libc.so.6 => /usr/lib/libc.so.6 (0x00007fbfd5800000)
	/lib64/ld-linux-x86-64.so.2 => /usr/lib64/ld-linux-x86-64.so.2 (0x00007fbfd5a75000)

	not a dynamic executable    # ldd output of static
```
