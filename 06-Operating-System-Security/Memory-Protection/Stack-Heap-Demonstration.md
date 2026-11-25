---
title: Stack and Heap Demonstration
aliases:
  - Stack Heap Demo
tags:
  - operating-system-security
  - memory-protection
  - lab
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Stack and Heap Demonstration

> [!info]+ Key idea
>
> This demonstration shows the different growth behaviour of the stack and the heap using small local programs. It confirms that the stack grows toward lower addresses and the heap toward higher addresses.

## 1. Fundamentals of the Demonstration

The stack and heap are the two main regions for run-time data. The stack holds function frames and grows toward lower addresses as calls deepen. The heap holds dynamic allocations and generally grows toward higher addresses as more memory is requested; see [[Memory-Segments]].

This lab uses only safe programs that print addresses or allocate memory. It runs in an isolated virtual machine or container. No exploit payloads are used.

### 1.1 What You Will Observe

- Stack addresses decreasing as recursive calls add frames.
- Heap addresses increasing as more allocations are made.
- The gap between stack and heap in a process map.
- Protection faults when a stack grows beyond its limit.

## 2. Technical Internals: Growth Mechanisms

Each function call allocates a frame by moving the stack pointer toward lower addresses. The heap allocator requests blocks from the kernel with `brk` or `mmap` and returns addresses that tend to increase. A large unmapped gap separates the two; see [[Process-Address-Space]].

```mermaid
flowchart TD
    A["Program starts with a stack near high addresses"] --> B["Recursive call adds a frame"]
    B --> C["Stack pointer moves to a lower address"]
    C --> D["Heap allocation requests more memory"]
    D --> E["Heap address moves higher"]
    E --> F["Gap between regions shrinks"]
```

This diagram explains why the two regions can grow without immediate collision. A guard page protects the stack boundary; see [[Guard-Pages]].

## 3. Security Analysis

### 3.1 Why Growth Matters

Uncontrolled stack growth from deep recursion can exhaust the stack and hit a guard page. Uncontrolled heap growth can exhaust memory and cause denial of service. Understanding growth helps diagnose both.

### 3.2 Safety of the Demo

The recursion demo crashes the process intentionally to show stack exhaustion. Run it only in the lab. The heap demo allocates modest amounts and frees them.

### 3.3 Defences in Context

Guard pages, stack limits, and canaries protect against stack and heap bugs; see [[Stack-Canaries]] and [[Heap-Corruption]]. Address randomisation shifts the starting points; see [[ASLR-OS]].

## 4. Practical Implementation: Step by Step

### 4.1 Check the Stack Limit

```bash
ulimit -s
```

Purpose: show the stack size limit in kilobytes. Expected output: often 8192. Security implication: the limit controls when stack exhaustion occurs.

### 4.2 Stack Growth Program

```c
#include <stdio.h>

void recurse(int depth) {
    int local = depth;
    if (depth < 6) {
        printf("depth %d local at %p\n", depth, (void *)&local);
        recurse(depth + 1);
    }
}

int main(void) {
    recurse(1);
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O0 -g -fstack-protector-strong -o stack_growth stack_growth.c
./stack_growth
```

Purpose: print stack addresses at increasing recursion depth. Expected output: six lines whose addresses decrease as depth increases. Common errors: high optimisation may inline the function, so `-O0` is used. Security implication: shows downward stack growth.

### 4.3 Heap Growth Program

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    for (int i = 0; i < 5; i++) {
        char *block = malloc(4096);
        if (block == NULL) {
            return 1;
        }
        printf("allocation %d at %p\n", i, (void *)block);
    }
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -o heap_growth heap_growth.c
./heap_growth
```

Purpose: show heap addresses across successive allocations. Expected output: five addresses that generally increase. Common errors: the allocator may reuse freed blocks, but this program keeps all of them. Security implication: shows upward heap growth. Note that this program intentionally does not free before exit for demonstration clarity; production code must free.

### 4.4 View the Gap in Maps

```bash
./heap_growth & pid=$!; sleep 1; grep -E '\[heap\]|\[stack\]' /proc/$pid/maps; wait
```

Purpose: show heap and stack ranges in one process. Expected output: two lines with a large address gap. Security implication: the gap is the free virtual space the regions grow into.

### 4.5 Safe Stack Exhaustion

Use the recursive demo from [[Guard-Pages]] to hit the stack limit. Expected output: a segmentation fault after deep recursion. Security implication: the guard and limit stop growth before it reaches the heap.

## 5. Advanced Topics

### 5.1 Heap Reuse

If a program frees a block and allocates again, the allocator may reuse the same address. This is why heap addresses can decrease in real programs. The demo avoids free to show the basic trend.

### 5.2 Thread Stacks

Each thread has its own stack, placed in the same address space with guard pages between them. A thread stack overflow can corrupt a neighbouring stack if guards are missing.

### 5.3 Stack Clash

A very large single stack frame can jump over the guard page. Compilers add stack probes to touch each page; see [[Guard-Pages]].

### 5.4 Memory Safety Implications

Overflow direction differs: a stack overflow can reach the return address, while a heap overflow reaches allocator metadata or other allocations; see [[Stack-Corruption]] and [[Heap-Corruption]].

### 5.5 Reporting

Record the stack limit, compiler version, and sample addresses. Treat exact values as illustrative because randomisation changes them.

### 5.6 Extended Discussion: Interpreting the Results Carefully

The two programs in this note are deliberately simple, and their simplicity can mislead. Real applications rarely show such clean patterns. A program that allocates and frees repeatedly will often receive addresses that move down again, because the allocator reuses freed chunks. A multithreaded program will have several stacks, none of which sit at the location a single-threaded demo suggests. A program linked against a large framework may have many anonymous mappings that look like heap regions but are actually thread stacks or mapped files. For these reasons, treat the demo as a way to learn the basic direction of growth, not as a map of every real process.

The stack addresses decrease with recursion because the stack pointer is decremented when a frame is created. The size of each frame depends on local variables, saved registers, and alignment padding. At `-O0` the compiler keeps most locals in memory, so the frames are large and the effect is obvious. At `-O2` the compiler may keep values in registers, inline the recursive function, or transform tail recursion into a loop. This is why the demo uses `-O0`. If you repeat the experiment with `-O2`, you may see fewer frames or none at all. That difference is a useful lesson in itself: source-level reasoning about stack layout must account for compiler optimisation.

The heap addresses increase in the demo because none of the blocks are freed. If you add `free` calls between allocations, the allocator may return the same addresses again. This is normal and efficient. It also explains why heap-related bugs are hard to reproduce: the layout depends on the entire history of allocations and frees, not just the code near the bug. Tools such as AddressSanitizer help because they add redzones and quarantine freed blocks, making errors visible even when the layout would otherwise hide them; see [[AddressSanitizer]] and [[Heap-Corruption]].

### 5.7 Worked Scenario: Diagnosing a Real Stack Exhaustion

Suppose a service crashes after processing a deeply nested data structure. The crash is reported as a segmentation fault, and the backtrace shows the parser function repeated many times. The first hypothesis is stack exhaustion. Check the stack limit with `ulimit -s` and confirm the guard mapping in `/proc/<pid>/maps`. Run a controlled reproduction in a lab by feeding the parser an input with increasing nesting depth and observe where it fails. If the failure point moves when you raise the stack limit, stack exhaustion is confirmed.

The fix is not to raise the limit indefinitely. A parser that recurses on untrusted input should either enforce a maximum nesting depth or use an explicit heap-allocated stack data structure. Adding a depth check at the parser entry is a small change that removes the denial-of-service condition. Compile with `-fstack-protector-strong` so that any accidental frame corruption is caught; see [[Stack-Canaries]]. Add a regression test with a deeply nested input so the fix cannot be undone.

Now suppose the crash instead occurs during a large allocation with no recursion. Check `/proc/<pid>/status` for VmSize and VmRSS. If VmSize grows without bound, the program may be leaking allocations. Run it under Valgrind with `--leak-check=full` to find the allocation site; see [[Valgrind]]. If the growth stops at a limit and the program then fails, the issue is a resource limit rather than a bug in the heap itself.

### 5.8 Troubleshooting Table

| Observation | Likely cause | Next check |
|---|---|---|
| Stack addresses do not change with depth | Compiler inlined or optimised recursion | Rebuild with `-O0` |
| Heap addresses repeat | Allocator reused freed chunks | Remove frees or inspect allocation history |
| No `[stack]` line in maps | Process already exited, or container view is partial | Keep process alive with a sleep |
| Crash at guard boundary | Stack exhaustion | Check `ulimit -s` and recursion depth |
| Crash during allocation | Memory exhaustion or corrupted metadata | Check VmSize and run under ASan |

### 5.9 Verification Checklist

- Confirm the stack limit with `ulimit -s` before the experiment.
- Confirm the stack mapping permission is `rw-p`, not `rwe`.
- Confirm that printed stack addresses decrease with recursion depth.
- Confirm that printed heap addresses generally increase without frees.
- Confirm that a deep recursion eventually faults in the lab.
- Record the compiler version and optimisation level with each result.
- Restore any changed system limits after the experiment.
- Clean up generated binaries and output files.

The verification steps matter because memory behaviour is sensitive to environment. A result recorded without the compiler version and flags cannot be compared with a later run.


## 5.7 Extended Study Notes

### Context and Importance
Stack and heap demonstration is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It shows that stack frames move toward lower addresses while heap allocations generally move higher. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Protections convert a silent failure into a visible one, or make an attack that depends on exact knowledge unreliable. The practical importance grows with scale: a bug in a local program affects one user, while the same bug in a network service or browser can be reached by untrusted input from many people.

### Mechanism in Detail
Each recursive call moves the stack pointer toward lower addresses to create a frame. The heap allocator requests blocks from the kernel with `brk` or `mmap` and returns addresses that tend to increase when blocks are kept. A large unmapped gap separates the two regions. The demo uses `-O0` so the compiler does not remove locals or turn recursion into a loop.

Real programs rarely show such clean patterns. Freed blocks are reused, threads have separate stacks, and frameworks create many anonymous mappings. Treat the demo as a lesson in growth direction rather than a map of every process. If a recursion demo faults, the guard at the stack boundary is working; see [[Guard-Pages]]. If a heap demo shows repeated addresses, the allocator reused a freed block; see [[Heap-Corruption]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit or a translation cache. The operating system configures the primitive and handles exceptions. The compiler inserts instructions or metadata, and the developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe in a lab and produces no exploit code.

```bash
gcc -Wall -Wextra -O0 -g -o growth growth.c && ./growth && ./growth & pid=$!; sleep 1; grep -E '\[heap\]|\[stack\]' /proc/$pid/maps; wait
```

Compile a local recursion demo and a heap allocation demo. Compare stack addresses across recursion depth and heap addresses across allocations. Inspect the live process maps to see the gap between the two regions. Treat exact values as illustrative because randomisation changes them; see [[ASLR-Verification]].

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, tool version, and configuration before drawing a conclusion. Record all three in a lab report.

### Common Mistakes and Troubleshooting
- Compiling with high optimisation and losing the recursion frames.
- Freeing blocks between allocations and expecting addresses to increase.
- Running the exhaustion demo outside a lab because it crashes the process.
- Assuming a single-threaded layout applies to a multithreaded service.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by hardware, or supported but disabled by configuration. Verification closes this gap.

### Scenario: Investigating an Unexpected Result
A service crashes after processing deeply nested input. Check the stack limit with `ulimit -s` and the guard mapping in `/proc`. Reproduce with increasing nesting depth in a lab. If raising the limit moves the failure point, stack exhaustion is confirmed. Fix the cause by enforcing a maximum depth or using an explicit heap-allocated stack; see [[Stack-Corruption]].

The response follows a consistent order. Confirm the observation with a second independent tool. Check the configuration that controls the behaviour. Reproduce the result in an isolated environment. Identify the root cause before changing a setting. Fix the cause, add a regression test, and verify with the same tools that found the problem. Do not disable a protection to make a symptom disappear, because that trades a visible failure for a hidden weakness; see [[Memory-Protection-Limitations]].

### Verification Checklist
1. Record the platform, operating system version, and tool versions.
2. Confirm hardware support where relevant.
3. Confirm the build includes the necessary compiler or linker options.
4. Confirm the runtime state through an operating system interface.
5. Confirm the expected protection behaviour in a controlled lab.
6. Record exact commands and observations for later comparison.
7. Restore any temporary configuration change before finishing.
8. Remove generated binaries and test output during cleanup.

### Historical Context
Early systems offered little protection against memory mistakes. Virtual memory introduced a level of indirection that made permission checks possible. Hardware vendors added dedicated bits and instructions, and compilers learned to insert checks automatically. Each generation added a mechanism on top of assumptions established by the previous one, and those assumptions still shape the design today.

### Review Questions
1. What problem does Stack and heap demonstration solve, and which step of an attack does it block?
2. Which layers must cooperate for it to work?
3. How would you verify it is active on a system you are authorised to inspect?
4. What attack class remains possible when it is enabled?
5. How does it interact with randomisation and no-execute protection?
6. Why is a detected failure not the same as a fixed bug?

Answering these questions from memory is a useful self-test. The goal is to explain the mechanism, its scope, and its limits to another person.

### Related Notes
See [[Memory-Segments]], [[Guard-Pages]], [[Heap-Corruption]], and [[ASLR-Verification]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time.

## Summary

This demonstration shows stack frames moving to lower addresses with recursion and heap allocations moving to higher addresses. It inspects the gap with `/proc` maps and observes a safe stack exhaustion fault. Use an isolated environment, explain that address values vary, and connect the behaviour to guard pages and corruption risks. The next note covers secure C compilation flags.

## References

- [GCC documentation: Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project. Accessed 2026-11-25.
- [man7.org: malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
