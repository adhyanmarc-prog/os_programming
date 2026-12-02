# Auditing of Text and Initialized Data Segments via Hardware Disassembly
this lab documents the laboratory investigation into Linux ELF virtual memory segmentation—specifically isolating and inspecting the .text (executable code), .rodata (read-only string constants), and .data (initialized read-write global variables) sections using gcc and gdb.

## Source Code:
``` c
# include <stdio.h>

// 1. Data Section (Initialized global data)
int data_global_var = 0x12345678;

// 2. RoData Section (Read-only string constant literal)
const char *text_string_literal = " Text_Segment_Verification";

// 3. Text Section (Function execution code block)
void check_execution() {
    printf("Executing within the text segment instruction block.\n");
}

int main() {
    printf("Addresses:\n");
    printf("Data (Global Initialized): %p\n", (void*)&data_global_var);
    printf("Text String (ROData): %p\n", (void*)text_string_literal);
    printf("Text Code (Function): %p\n", (void*)&check_execution);

    check_execution();

    // Breakpoint here to inspect text and data layers
    printf("Ready for Text/Data segment inspection!\n");
    return 0;
}
```

## Step by step lab execution:

### Task A: Building with debugging symbols:
Compile demo2.c with -g to preserve debugging metadata and symbol names:
``` bash
gcc -g demo2.c -o demo2

```

### Task B: Setting Brreakpoints and Runtime Positioning
Launch GDB, set a breakpoint at line 22, and run the binary:
``` bash
gdb ./demo2

```

Inside (gdb):
``` bash
break 22
run

```

### Task C: Mapping Static Text and Data Section Bounds
Query the linker-generated section layout map:
``` bash
info files

```

### Task D: Auditing Initialized Data Memory Layouts
Inspect the variable addresses, raw 32-bit hex words (x/wx), and string contents (x/s):
``` bash
print &data_global_var
x/wx &data_global_var
print text_string_literal
x/s text_string_literal
print &text_string_literal

```

### Task E: Workspace Demobilization
Resume execution and exit GDB cleanly:
``` bash
continue
quit

```

## Verification Questions & Answers
a) Verification Questions for Task B
1. Based on the host library trace, identify the specific hardware architecture layout running this binary environment.
Answer: The binary is running on a 64-bit ARM (aarch64) architecture, evidenced by the host thread debugging library path /lib/aarch64-linux-gnu/libthread_db.so.1 and the elf64-littleaarch64 target format. 

2. Record the absolute runtime address pointer generated for the initialized global data variable.
Answer: 0xaaaaaaac0010 (for data_global_var).

3. Contrast the pointer address of the Data segment against the Text Code (Function) location. Which block sits lower in the address layout?
Answer:

Text Code (Function) (check_execution): 0xaaaaaaaa07d8

Data (Global Initialized) (data_global_var): 0xaaaaaaac0010

Comparison: The Text Code (.text) segment sits lower in virtual memory (0xaaaaaaaa07d8 < 0xaaaaaaac0010), separated by roughly 0x1f838 (~129 KB) of page-aligned boundary space from the .data segment.

4. Explain why GDB noted a breakpoint execution match at line 23 when the assignment instruction specified line 22.
Answer: Line 22 (// Breakpoint here to inspect text and data layers) is a C source comment, which is stripped out during preprocessing and generates zero machine instructions. When a breakpoint is requested on a non-executable line (a comment or blank line), GDB automatically slides the breakpoint forward to the next valid executable statement in that scope—which is line 23 (printf("Ready for Text/Data segment inspection!\n");).

b) Verification Questions for Task C
1. What information does the file type descriptor elf64-littleaarch64 (or elf64-x86-64) reveal about the hardware platform's structural address sizing and byte serialization constraints?
elf64: Indicates a 64-bit ELF object format using 64-bit (8-byte) virtual memory pointers and address spaces.

little: Indicates Little-Endian byte serialization, meaning the least significant byte (LSB) of a multi-byte word is stored at the lowest memory address.

aarch64 (or x86-64): Specifies the target CPU instruction set architecture (ISA) required to decode the machine opcodes in .text.

2. Locate the boundary space mapped to the .rodata segment. Verify mathematically if the string literal pointer address falls within this section.
.rodata section bounds: 0x0000aaaaaaaa0880 to 0x0000aaaaaaaa0978

text_string_literal pointer target: 0xaaaaaaaa0888

Mathematical verification:

$$\text{0xaaaaaaaa0880} \le \text{0xaaaaaaaa0888} < \text{0xaaaaaaaa0978}$$

3. Locate the boundary parameters allocated to the .data section. Does the global variable address fit within this sector map?
Answer:

.data section bounds: 0x0000aaaaaaac0000 to 0x0000aaaaaaac0020

data_global_var address: 0xaaaaaaac0010

Verification: Yes. 0xaaaaaaac0000 <= 0xaaaaaaac0010 < 0xaaaaaaac0020 (located at offset +0x10 into the .data section).

4. Analyze the relative positions of the .data and .bss sections. Which segment occupies the lower memory range?
Answer:



.data section: 0x0000aaaaaaac0000 – 0x0000aaaaaaac0020

.bss section: 0x0000aaaaaaac0020 – 0x0000aaaaaaac0028

Analysis: The .data section occupies the lower memory range, and .bss (uninitialized/zero-initialized global/static data) immediately follows it contiguously at 0xaaaaaaac0020 within the same Read-Write (RW) memory page.


c) Verification Questions for Task D
1. Review the output of the examine command (x/wx &data_global_var and x/s text_string_literal):
x/wx &data_global_var reads 1 word (4 bytes) formatted in hexadecimal at 0xaaaaaaac0010, returning 0x12345678—confirming the global integer was initialized at load time inside .data.

x/s text_string_literal dereferences the pointer 0xaaaaaaaa0888 in .rodata and prints the null-terminated ASCII string " Text_Segment_Verification".

print &text_string_literal reveals 0xaaaaaaac0018, demonstrating the distinction between the pointer variable (stored in .data, writable) and the string literal data it points to (stored in .rodata, read-only).

