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
