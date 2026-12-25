# Function, Process Creation, Execution, and Synchronization

## Overview
This lab demonstrates multi-processing and parallel execution in C using POSIX system calls (fork() and wait()). A parent process spawns three child processes to compute independent sums concurrently, exits each child immediately after its task, and synchronizes completion before terminating.

## Source Code (process_approach.c)
See process_approach.c for the full implementation. Key components include:

calculate_sum(int a, int b, int id): Computes a + b and prints a labeled result line.

fork(): Duplicates the calling process into a parent (receives child PID $> 0$ or $-1$ on error) and a child (receives $0$).

Early return 0; inside each child branch: Prevents a child from continuing into subsequent fork() calls and spawning unintended sibling clones.

Wait(NULL) loop: Blocks the parent until each of the three child processes terminates.

## Compilation and Execution
``` bash
gcc process_approach.c -o process_approach
./process_approach
```

### Output
``` bash
[Parent Process] Forking children to perform parallel calculations...

[Child Process 1] Math: 10 + 5 = 15
[Child Process 3] Math: 100 + 200 = 300
[Child Process 2] Math: 50 + 25 = 75

[Parent Process] All children finished their work. Exiting
```

## Question answers
Output Reordering: When running process_approach multiple times, the completion lines for Child 1, Child 2, and Child 3 do not always appear in strict numerical order (1, 2, 3).

Explanation: Although fork() is invoked sequentially in the parent, the OS CPU scheduler decides which runnable process gets CPU time next, when context switches occur, and how I/O buffers flush. Because the children run asynchronously and independently, any interleaving of their printf outputs is valid.

## Conclusion
Using fork() with explicit exit guards and wait() synchronization illustrates how operating systems enforce process isolation while coordinating parallel workers. The non-deterministic output order highlights why concurrent programs require synchronization primitives when ordering or shared state matters.

