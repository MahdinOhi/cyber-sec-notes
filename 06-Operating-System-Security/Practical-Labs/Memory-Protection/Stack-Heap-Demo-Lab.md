---
title: Stack and Heap Demonstration Lab
aliases:
  - Stack Heap Demo Lab
  - Stack versus Heap Exercise
tags:
  - operating-system-security
  - memory-protection
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Stack and Heap Demonstration Lab

> [!info]+ Key idea
>
> The stack and the heap are two distinct regions of a process address space with different owners, growth directions, lifetimes, and failure modes. In this lab you observe both regions directly with a local C program and the kernel's mapping file, then explain why mixing them up leads to common memory errors.

## Title and Objective

This lab is titled "Observing stack and heap behaviour". Its objective is to show, without any exploit code, how automatic and dynamic memory differ in practice. You will print addresses of stack locals at several recursion depths, allocate heap blocks of increasing size, and watch the kernel's heap mapping grow. You will also trigger a controlled allocation failure to see how the two regions report exhaustion.

By the end of this lab you will be able to:

1. State who manages the stack and who manages the heap.
2. Explain why stack addresses decrease as calls nest deeper on x86_64.
3. Explain why heap addresses usually increase as more blocks are allocated.
4. Use `/proc/self/maps` to observe the heap boundary before and after allocation.
5. Distinguish stack exhaustion from heap exhaustion and name the error each produces.

The theory behind this lab is in [[Process-Address-Space]], [[Memory-Segments]], [[Stack-Corruption]], and [[Heap-Corruption]].

## Difficulty

Beginner to intermediate. The C code is short and uses only standard library calls. The main challenge is interpreting the addresses rather than writing code.

## Learning Outcomes

After this lab you can describe stack frames and the stack pointer, explain the role of the program break in classic heap allocation, predict what happens when `malloc` returns `NULL`, and explain why a stack overflow and a heap overflow are different classes of bug. You can also justify why large or long-lived data belongs on the heap rather than the stack.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- `gcc` 13.x and `make` from the `build-essential` package.
- Basic C knowledge: functions, recursion, pointers, and `malloc` and `free`.
- Completion of [[Memory-Layout-Lab]] is helpful but not required.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `gcc` | Compile the demonstration programs | `gcc --version` |
| `/proc/self/maps` | Show the live heap and stack mappings | `cat /proc/self/maps` |
| `ulimit` | Set a small stack limit for a controlled exhaustion test | `ulimit -a` |
| `free` | Show host or VM memory totals | `free -h` |
| `setarch` | Disable ASLR per process for stable addresses | `setarch --help` |

No special kernel modules and no root privileges are needed after package installation.

## Lab Environment

> [!warning]+ Isolated lab only
>
> Use a dedicated VM and take a snapshot named `stackheap-clean` before starting. The stack-exhaustion test deliberately crashes a child process. Never run it on a host or a shared system. All commands and output shown here are illustrative baselines prepared for the textbook and were not executed in the writing environment; verify them against your installed versions.

The exercise lives in `~/oslabs/stack-heap`. Each program is small, runs for under a second, and writes only to its own directory.

## Initial Configuration

Prepare the workspace and record the default stack size:

```bash
# Purpose: create the workspace and inspect the current stack limit.
mkdir -p ~/oslabs/stack-heap
cd ~/oslabs/stack-heap
ulimit -s
ulimit -c 0
gcc --version | head -n 1
```

`ulimit -s` normally prints `8192`, meaning an 8 MiB stack on Linux. `ulimit -c 0` prevents core files from being written during the intentional crash.

## Safety Requirements

- Run every program as an ordinary user inside the VM.
- Keep `ulimit -c 0` active for the crash demonstration.
- Do not raise the stack limit to extreme values, and do not lower it on the host.
- Do not attach a debugger to system processes. Only inspect processes you started in this lab.
- The code contains no exploit payload. It only reads addresses and allocates memory.

## Step-by-Step Procedure

1. Create `stack_heap.c` from the Commands and Scripts section.
2. Compile it with `gcc -g -O0 -fno-pie -no-pie -o stack_heap stack_heap.c`.
3. Run it under `setarch -R` and record the stack addresses for depths 0 through 4.
4. Confirm that each deeper frame has a lower address and that the frames are separated by a roughly constant gap.
5. Observe the printed `[heap]` mapping before and after the program allocates a 1 MiB block.
6. Run the same binary without `setarch -R` twice and note that the absolute values change while the relative pattern stays the same.
7. Create `stack_exhaust.c`, compile it, and run it with a small stack limit such as `ulimit -s 1024`. Record the signal reported by the shell.
8. Create `heap_exhaust.c`, compile it, and run it with a small address-space limit such as `ulimit -v 65536`. Record the `malloc` failure message.
9. Write a short comparison table in your notes covering owner, growth direction, lifetime, and error behaviour.

## Commands and Scripts

Save the first program as `stack_heap.c`:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static void print_heap_map(const char *label)
{
    FILE *maps = fopen("/proc/self/maps", "r");
    char line[512];

    printf("\n[heap map: %s]\n", label);
    if (maps == NULL) {
        perror("fopen");
        return;
    }
    while (fgets(line, sizeof line, maps) != NULL) {
        if (strstr(line, "[heap]") != NULL) {
            printf("%s", line);
        }
    }
    fclose(maps);
}

static void frame(int depth)
{
    char marker[64];
    printf("stack depth %d: %p\n", depth, (void *)marker);
    if (depth < 4) {
        frame(depth + 1);
    }
}

int main(void)
{
    char *blocks[8];
    int i;

    print_heap_map("before allocation");
    frame(0);

    for (i = 0; i < 8; i++) {
        blocks[i] = malloc(128 * 1024);
        if (blocks[i] == NULL) {
            perror("malloc");
            return 1;
        }
        printf("heap block %d: %p\n", i, (void *)blocks[i]);
    }
    print_heap_map("after allocation");

    for (i = 0; i < 8; i++) {
        free(blocks[i]);
    }
    return 0;
}
```

Save the controlled stack-exhaustion demo as `stack_exhaust.c`. It uses a fixed local array so the limit is reached quickly. It never writes outside the array in normal operation.

```c
#include <stdio.h>

static void recurse(int depth)
{
    volatile char pad[32768];
    pad[0] = (char)depth;
    printf("depth %d\n", depth);
    recurse(depth + 1);
}

int main(void)
{
    recurse(1);
    return 0;
}
```

Save the heap-failure demo as `heap_exhaust.c`:

```c
#include <stdio.h>
#include <stdlib.h>

int main(void)
{
    int count = 0;

    while (1) {
        void *p = malloc(1024 * 1024);
        if (p == NULL) {
            printf("malloc failed after %d MiB\n", count);
            return 1;
        }
        count++;
    }
}
```

Build and run all three programs:

```bash
# Purpose: compile the three demonstrations.
gcc -g -O0 -fno-pie -no-pie -o stack_heap stack_heap.c
gcc -g -O0 -o stack_exhaust stack_exhaust.c
gcc -g -O0 -o heap_exhaust heap_exhaust.c

# Purpose: run the address demonstration with stable addresses.
setarch "$(uname -m)" -R ./stack_heap

# Purpose: run the stack crash in a shell with a small stack and no core dumps.
( ulimit -s 1024; ulimit -c 0; ./stack_exhaust > stack-run.txt 2>&1 )
tail -n 3 stack-run.txt

# Purpose: run the heap failure with a small virtual address space.
( ulimit -v 65536; ./heap_exhaust )
```

The parentheses start a subshell, so the limits apply only to that command and not to your interactive shell.

## Expected Output

Illustrative output from `setarch "$(uname -m)" -R ./stack_heap`:

```text
[heap map: before allocation]
00404000-00425000 rw-p 00000000 00:00 0  [heap]

stack depth 0: 0x7fffffffded0
stack depth 1: 0x7fffffffdea0
stack depth 2: 0x7fffffffde70
stack depth 3: 0x7fffffffde40
stack depth 4: 0x7fffffffde10

heap block 0: 0x4052a0
heap block 1: 0x4072b0
heap block 2: 0x4092c0
heap block 3: 0x40b2d0
heap block 4: 0x40d2e0
heap block 5: 0x40f2f0
heap block 6: 0x411300
heap block 7: 0x413310

[heap map: after allocation]
00404000-00465000 rw-p 00000000 00:00 0  [heap]
```

The exact values differ on every system. The patterns are the lesson: stack frames move to lower addresses as depth increases, heap blocks move to higher addresses, and the heap mapping end address grows from `00425000` to `00465000` in this example.

Illustrative tail of `stack-run.txt` after the stack limit is reached:

```text
depth 28
depth 29
Segmentation fault
```

The shell reports the signal; your wording may be `Segmentation fault (core dumped)` if core dumps are enabled. This is a controlled crash inside the VM.

Illustrative output from `heap_exhaust` under `ulimit -v 65536`:

```text
malloc failed after 51 MiB
```

The number depends on the libraries already mapped into the process and on the allocator's overhead. The important observation is that `malloc` returns `NULL` rather than terminating the process.

## Technical Explanation

The stack is a contiguous region reserved by the kernel when a thread is created. On x86_64 the stack pointer moves toward lower addresses as frames are pushed. Each function call typically reserves a frame holding local variables, saved registers, and a return address. The compiler knows the size of every local object at compile time, so stack allocation is a single instruction that adjusts the stack pointer. When a function returns, the frame is discarded automatically, which makes stack memory fast but short-lived.

The heap is a region that grows on demand. For small and medium allocations the C library allocator obtains pages from the kernel and subdivides them into blocks. Older descriptions call the top of the heap the program break, which the kernel moves with the `brk` system call. Large allocations are usually served with `mmap` instead, which creates a separate mapping. Both paths give the program memory whose lifetime lasts until `free` is called.

The following diagram shows the two growth directions and the gap between them:

```mermaid
flowchart TB
    TOP["High virtual addresses"] --> ST["Stack frames pushed downward"]
    ST --> GAP["Large unmapped gap"]
    GAP --> MM["mmap allocations and shared libraries"]
    MM --> HEAP["Heap blocks served by brk and mmap"]
    HEAP --> DATA["Data and BSS"]
    DATA --> LOW["Low virtual addresses"]
```

Growth direction depends on architecture and implementation, but on mainstream x86_64 Linux the pattern above holds. Do not treat it as a universal constant; the lab uses `setarch` to remove randomisation only so the pattern is easy to see.

The two failure modes differ. Stack exhaustion happens when nested calls consume more than the fixed stack limit. The kernel delivers a segmentation signal because the program touches a guard page below the stack. Heap exhaustion happens when the allocator cannot obtain more memory. The C library returns `NULL`, and the program decides what to do. Ignoring that return value is a common bug that leads to a null-pointer crash or, worse, to writing through a null-derived address.

## Security Analysis

Stack memory is attractive to attackers because it holds return addresses. A stack buffer overflow (writing past the end of a local array) can overwrite a saved return address and redirect execution. The classic defence is a stack canary (a random value placed next to the return address and checked before the function returns). The heap is attractive for different reasons: heap metadata and object pointers can be corrupted to gain arbitrary write or control of function pointers. Defences include heap hardening in the allocator, safe unlinking checks, and address randomisation.

Writing large arrays on the stack is risky even without an attacker. A recursive function with a big local buffer can exhaust the stack with modest input depth, as the lab shows. Move large buffers to the heap when their size depends on input, and always check the result of `malloc`. Use bounded copy functions such as `snprintf` or `fgets` instead of unbounded ones, and prefer a language or library that tracks lengths when the security requirement is high.

## Verification

- Stack addresses in the five frames decrease as depth increases.
- The gap between successive frame addresses is roughly constant.
- Heap block addresses increase across the eight allocations.
- The `[heap]` end address in `/proc/self/maps` is larger after allocation.
- The stack-exhaustion run ends with a segmentation signal inside the subshell limit.
- The heap-exhaustion run prints a `malloc failed` line instead of crashing.
- Re-running without `setarch` changes absolute addresses but keeps the growth pattern.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Stack addresses increase with depth | Architecture or atypical compiler layout | Confirm `uname -m` is `x86_64`; explain the result rather than forcing it |
| No `[heap]` line printed | Optimiser removed the allocations or glibc used mmap only | Compile with `-O0` and keep all blocks in use through `printf` |
| Stack crash never happens | Stack limit too high or recursion too shallow | Lower the subshell limit to 512 KiB and keep the 32 KiB pad |
| Heap loop allocates far more than expected | `ulimit -v` not applied to the subshell | Check the parentheses around the `ulimit` command |
| `Segmentation fault (core dumped)` | Core dumps not disabled | Add `ulimit -c 0` inside the subshell |
| Addresses identical every run without `setarch` | ASLR disabled system-wide | Read `/proc/sys/kernel/randomize_va_space`; re-enable only inside this VM |

## Cleanup

1. Delete the build artefacts: `rm -rf ~/oslabs/stack-heap`.
2. Confirm limits in your interactive shell were not changed: `ulimit -s` should still show the original value.
3. Check for leftover processes with `pgrep -a stack_` and stop any that remain.
4. Shut down the VM and restore the `stackheap-clean` snapshot.

## Review Questions

1. Why is stack allocation faster than heap allocation?
2. What information is typically stored in a stack frame besides local variables?
3. Why does the kernel use a guard page below the stack?
4. When should a program use the heap instead of the stack for an input-sized buffer?
5. Explain the difference between a `NULL` return from `malloc` and a segmentation fault from stack exhaustion.
6. How does a stack canary defend against a stack buffer overflow without preventing the overflow itself?

## References

- [mmap(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/mmap.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [brk(2) — Linux man-pages](https://man7.org/linux/man-pages/man2/brk.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [malloc(3) — Linux man-pages](https://man7.org/linux/man-pages/man3/malloc.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [GCC: Stack Protector](https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html) — GNU Project, GCC 13.x. Accessed 2026-11-25.
- [CERT C Coding Standard: MEM35-C](https://wiki.sei.cmu.edu/confluence/display/c/MEM35-C.+Allocate+sufficient+memory+for+an+object) — Carnegie Mellon University, current. Accessed 2026-11-25.
- [NIST SP 800-153](https://doi.org/10.6028/NIST.SP.800-153) — NIST, 2012. Accessed 2026-11-25.
