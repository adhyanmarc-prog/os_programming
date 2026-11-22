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
ldd procinfo_static #the output will display Outputs: "not a dynamic executable"
```


