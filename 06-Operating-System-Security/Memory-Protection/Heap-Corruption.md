---
title: Heap Corruption
aliases:
  - Heap Overflow
  - Dynamic Memory Corruption
tags:
  - operating-system-security
  - memory-protection
  - vulnerability
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Heap Corruption

> [!info]+ Key idea
>
> Heap corruption is damage to dynamically allocated memory or to the allocator's metadata. Because heap layout is complex and shared across allocations, corruption can mislead the allocator into returning overlapping or attacker-controlled regions.

## 1. Fundamentals of Heap Corruption

The heap is the region used for memory allocated at run time with functions such as `malloc` and `free`. The allocator divides the heap into chunks and keeps metadata beside or apart from user data. The metadata records chunk sizes, free status, and links to other chunks.

Heap corruption happens when a program writes outside an allocated chunk or frees memory incorrectly. The write may damage user data in another allocation, or it may damage allocator metadata. Damaged metadata is particularly dangerous because the allocator trusts it when managing later allocations and frees.

Unlike the stack, the heap is not tied to function calls. Many allocations can be live at once, and their positions depend on allocation history, thread activity, and allocator implementation. This complexity makes heap bugs harder to find and harder to exploit reliably.

> [!note]+
>
> Heap corruption covers several related bugs: overflows, underflows, use-after-free, and double free. The last two have their own notes; see [[Use-After-Free]] and [[Double-Free]].

### 1.1 Chunks and Metadata

A typical allocator stores a chunk header next to each allocation. The header contains fields such as the chunk size and flags. Free chunks may also contain pointers that link them into free lists. An overflow from a user allocation can reach this header if the allocator places it immediately after the data.

Modern allocators add checks and move metadata to separate structures, but the principle remains: if an attacker can change allocator metadata, later allocator operations can be influenced.

### 1.2 Why the Heap Is Harder to Protect

- Layout depends on allocation history and is different across runs.
- Metadata is interspersed with data in many allocators.
- Multiple threads allocate concurrently, adding races.
- There is no single canary covering all allocations.

## 2. Technical Internals: Heap Layout and Corruption

### 2.1 A Simplified Heap Diagram

```mermaid
flowchart TD
    A["Heap start"] --> B["Chunk header with size and flags"]
    B --> C["User allocation A"]
    C --> D["Chunk header"]
    D --> E["User allocation B"]
    E --> F["Free chunk with list pointers"]
    F --> G["Heap end"]
    C --> H["Overflow from A reaches header of B"]
    H --> I["Allocator misreads size or links"]
```

In this diagram an overflow from allocation A reaches the header of allocation B. If the size or link fields change, a later free or malloc can behave incorrectly, potentially returning a chunk that overlaps other memory.

### 2.2 The Unsafe Pattern

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char **argv) {
    if (argc < 2) {
        return 1;
    }
    char *buffer = malloc(16);
    if (buffer == NULL) {
        return 1;
    }
    strcpy(buffer, argv[1]);
    printf("buffer: %s\n", buffer);
    free(buffer);
    return 0;
}
```

This local educational demo allocates sixteen bytes and copies an argument without a length check. A long argument writes past the chunk. Compile for analysis.

```bash
gcc -Wall -Wextra -O0 -o heap_bad heap_corrupt.c
```

Expected behaviour with a long argument: undefined, often a crash in the allocator during `free`. Security implication: the allocator detects some corruption by aborting, but not all.

### 2.3 Common Heap Bugs

- Heap buffer overflow: writing past an allocation.
- Heap buffer underflow: writing before an allocation.
- Invalid free: freeing a pointer that was not allocated.
- Double free: freeing the same allocation twice.
- Use-after-free: using memory after it was freed.

The last two have dedicated notes because they deserve deeper treatment.

### 2.4 Allocator Responses

Modern allocators include consistency checks. They may detect a corrupted size, a bad free, or an overlapping chunk and abort the process. This converts some corruption into a safe failure. It does not fix the bug, and not every corruption is detected.

### 2.5 Safe Alternatives

Use explicit lengths and checked allocation.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char **argv) {
    if (argc < 2) {
        return 1;
    }
    size_t size = strlen(argv[1]) + 1;
    char *buffer = malloc(size);
    if (buffer == NULL) {
        return 1;
    }
    memcpy(buffer, argv[1], size);
    printf("buffer: %s\n", buffer);
    free(buffer);
    return 0;
}
```

Compile with protections.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o heap_safe heap_safe.c
```

Here the allocation size is derived from the input length, so the copy fits exactly. Expected output: the full argument. Security implication: the bug is eliminated. For very large inputs, add a size limit to avoid memory exhaustion.

## 3. Security Analysis

### 3.1 Root Causes

- Assuming a fixed size when the input is variable.
- Computing sizes with integer arithmetic that can overflow.
- Mixing allocation and free across components with unclear ownership.
- Reusing pointers after free.

### 3.2 Impact

- Process crash from allocator abort.
- Silent data corruption in other allocations.
- Overlapping allocations that let one write affect another object.
- In older systems, code execution by redirecting function pointers stored near corrupted chunks.

### 3.3 Detection

- AddressSanitizer detects out-of-bounds writes and many allocator errors; see [[AddressSanitizer]].
- Valgrind detects invalid writes and leaks without recompilation; see [[Valgrind]].
- Allocator consistency checks abort on detected corruption.
- Fuzzing with many input lengths finds boundary failures.

### 3.4 Mitigation

- Compute allocation sizes from the actual data length.
- Use bounded copy functions.
- adopt clear ownership rules for freed memory.
- Use hardened allocators where available.
- Prefer memory-safe languages for new components.

## 4. Practical Implementation: Observing Heap Corruption Safely

### 4.1 Detect with AddressSanitizer

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o heap_asan heap_corrupt.c
./heap_asan $(python3 -c 'print("B"*40)')
```

Purpose: get a detailed report of the heap overflow. Expected output: an ASan report showing a heap-buffer-overflow write, the allocation site, and the requested size. Common errors: ASan must be enabled at compile and link time. Security implication: this is the standard way to find heap bugs during development.

### 4.2 Detect with Valgrind

```bash
valgrind --tool=memcheck ./heap_bad $(python3 -c 'print("B"*40)')
```

Purpose: check memory errors without recompiling. Expected output: a report mentioning an invalid write of size greater than the allocated block. Common errors: Valgrind must be installed; it slows execution greatly. Security implication: useful for programs where recompilation with sanitizers is not practical; see [[Valgrind]].

### 4.3 Inspect Allocations with GDB

```bash
gcc -Wall -Wextra -O0 -g -o heap_gdb heap_corrupt.c
gdb -q ./heap_gdb
```

Inside GDB:

```text
break main
run CCCCCCCCCCCCCCCC
print buffer
```

Purpose: observe the allocated pointer. Expected output: the address stored in `buffer`. Security implication: this supports learning about heap layout. Do not build exploit payloads with it.

### 4.4 Verify the Safe Version

```bash
./heap_safe $(python3 -c 'print("B"*40)')
./heap_safe $(python3 -c 'print("B"*40)') > /dev/null && echo "no allocator abort"
```

Expected output: the full string and the message confirming no abort. Security implication: correct sizing prevents corruption.

## 5. Advanced Topics

### 5.1 Allocator Hardening

Modern glibc includes checks such as safe linking, which obscures free-list pointers, and alignment checks. These make many classic heap techniques unreliable. Other allocators, such as jemalloc and mimalloc, use different designs with their own trade-offs.

### 5.2 Heap Layout Randomisation

Some systems randomise heap layout to make exploitation harder. This is part of user ASLR; see [[ASLR-OS]]. Randomisation does not fix corruption but reduces reliability.

### 5.3 Threaded Heaps

Thread-aware allocators use per-thread caches to reduce locking. Corruption in one thread can still affect shared metadata. Bugs involving concurrent allocation and free are especially hard to reproduce.

### 5.4 Heap Grooming

Attackers sometimes shape the heap by making controlled allocations before triggering a bug, so that a useful object sits next to the overflow. Defences include randomised allocation order and quarantine zones. This is an exploitation concept only; no procedure is given here.

### 5.5 Research Directions

Research explores hardened allocators, automatic detection of ownership errors, and memory-safe language adoption. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
Heap corruption is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It damages dynamic memory or allocator metadata so later allocations behave incorrectly. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Heap corruption, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The allocator divides the heap into chunks with headers that record size and status. An overflow from a user allocation can reach the header of the next chunk or its data. A corrupted size or link makes later allocation and free operations misbehave. Modern allocators include consistency checks that abort the process when certain corruptions are detected.

Heap layout depends on allocation history, thread activity, and allocator implementation, which makes heap bugs harder to reproduce than stack bugs. Use-after-free and double free are related lifetime bugs with dedicated notes; see [[Use-After-Free]] and [[Double-Free]]. AddressSanitizer and Valgrind are the main detection tools; see [[AddressSanitizer]] and [[Valgrind]]. Correct sizing and clear ownership are the real fixes.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o heap_demo heap_demo.c && ./heap_demo LONG_INPUT
```

Compile a local demo that allocates a small block and copies a long argument into it. AddressSanitizer reports a heap-buffer-overflow with the allocation site. Rebuild the safe version that computes the size from the input length and confirm that no report appears.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming the allocator will always detect corruption.
- Using a fixed size that does not match the input length.
- Freeing a block while another pointer still refers to it.
- Testing only a single allocation pattern.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A service aborts during `free` with an allocator message. Replay the request under ASan to locate the first invalid write. Inspect the allocation and the copy that wrote past it. If the size came from a calculation that can wrap, check it with UBSan; see [[Integer-Overflow]]. Fix the size calculation and add a regression test.

The response to such a finding follows a consistent order. Confirm the observation with a second, independent tool. Check the configuration that controls the behaviour. Reproduce the result in an isolated environment. Identify the root cause before changing any setting. Fix the cause, add a regression test, and verify the fix with the same tools that found the problem. Avoid the temptation to disable a protection to make a symptom disappear, because that trades a visible failure for a hidden weakness; see [[Memory-Protection-Limitations]]. Once the fix is deployed, confirm that the original observation no longer occurs and keep the evidence for the record.

### Verification Checklist
1. Record the platform, operating system version, and tool versions before testing.
2. Confirm that the mechanism is supported by the hardware where relevant.
3. Confirm that the build includes the necessary compiler or linker options.
4. Confirm the runtime state with an operating system interface such as a `/proc` file.
5. Confirm that the expected protection or failure behaviour occurs in a controlled lab.
6. Record the exact commands and observations so the result can be compared later.
7. Restore any temporary configuration change before finishing the session.
8. Remove generated binaries and test output during cleanup.
9. Add a regression test so the finding cannot silently return in a future release.

### Historical Context
Early systems offered little protection against memory mistakes. Programs addressed memory directly, and a single error could corrupt the operating system. Virtual memory introduced a level of indirection that made permission checks possible. Hardware vendors then added dedicated bits and instructions, and compilers learned to insert checks automatically so protections could be applied without rewriting every program. Understanding this order explains why modern systems need cooperation across many layers. Each generation added a mechanism on top of assumptions established by the previous one, and those assumptions still shape the design today.

### Review Questions
1. What problem does Heap corruption solve, and which step of an attack does it block?
2. Which layers must cooperate for it to work, and what happens when one is missing?
3. How would you verify that it is active on a system you are authorised to inspect?
4. What class of attack remains possible even when it is enabled?
5. Which bug classes does it prevent, and which does it only detect?
6. How does it interact with address randomisation and no-execute protection?
7. What would you record in a lab report to make the result reproducible?
8. Why is a detected failure not the same as a fixed bug?
9. How does the mechanism behave under optimisation or in a multithreaded program?
10. Where would you look first if a test showed the protection was absent?

Answering these questions from memory is a useful self-test. If an answer is unclear, return to the relevant section and to the related notes. The goal is not to memorise names but to explain the mechanism, its scope, and its limits to another person.

### Related Notes
See [[Use-After-Free]], [[Double-Free]], [[AddressSanitizer]], and [[Integer-Overflow]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Heap corruption damages dynamic memory or allocator metadata. It includes overflows, underflows, invalid frees, use-after-free, and double free. Complex layout makes it harder to detect and exploit than stack corruption. Allocator checks, AddressSanitizer, and Valgrind provide detection, while correct sizing and bounded copies fix the bug. The next note examines use-after-free in detail.

## References

- [man7.org: malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: free(3)](https://man7.org/linux/man-pages/man3/free.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Valgrind documentation: Memcheck](https://valgrind.org/docs/manual/mc-manual.html) — Valgrind Developers. Accessed 2026-11-25.
- [GCC documentation: Option Summary](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — GNU Project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
