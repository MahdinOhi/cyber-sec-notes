---
title: Use-After-Free
aliases:
  - UAF
  - Dangling Pointer
tags:
  - operating-system-security
  - memory-protection
  - vulnerability
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Use-After-Free

> [!info]+ Key idea
>
> A use-after-free bug occurs when a program keeps using a pointer after the memory it points to has been freed. The allocator may have given that memory to another object, so the stale pointer reads or writes the wrong data.

## 1. Fundamentals of Use-After-Free

When a program frees memory, the allocator marks the region available for reuse. Any pointer that still refers to that region is called a dangling pointer. If the program reads or writes through a dangling pointer, it is using memory it no longer owns. This is a use-after-free bug, often shortened to UAF.

The danger comes from reuse. After the free, the allocator may hand the same region to a different object. The stale pointer then refers to that new object. A write through the stale pointer corrupts the new object; a read through it exposes the new object's data. If the new object contains a function pointer or other control data, corruption can affect control flow.

Use-after-free is distinct from a buffer overflow. An overflow writes past a valid allocation. A use-after-free uses a valid-looking pointer to memory whose lifetime has ended. Both are memory corruption bugs but have different causes and fixes; see [[Heap-Corruption]].

> [!note]+
>
> Freeing memory does not always erase its contents. The bytes may remain until reused. This is why a use-after-free can appear to work correctly, which makes it hard to notice without tools.

### 1.1 Why It Happens

Common causes include:

- Freeing an object but leaving pointers to it in other structures.
- Returning a pointer to a local or freed object from a function.
- Error paths that free an object while normal paths still use it.
- Callback or event systems where an object is destroyed during processing.
- Ownership confusion between modules about who frees what.

## 2. Technical Internals: The Lifetime Problem

### 2.1 The Sequence

```mermaid
flowchart TD
    A["Allocate object at address X"] --> B["Store pointer P to X"]
    B --> C["Free X"]
    C --> D["Allocator marks X reusable"]
    D --> E["Stale pointer P still exists"]
    E --> F["Allocate new object at X"]
    F --> G["Program uses P"]
    G --> H["Read exposes new object data"]
    G --> I["Write corrupts new object"]
```

This diagram shows the lifetime mismatch. The pointer is valid at step two but invalid at step seven. If a new object occupies the same address, the stale pointer aliases it.

### 2.2 A Local Educational Demo

This program frees an allocation and then reads from the stale pointer. It is a bug demonstration, not an exploit.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    char *message = malloc(32);
    if (message == NULL) {
        return 1;
    }
    strcpy(message, "original data");
    printf("before free: %s\n", message);
    free(message);
    printf("after free: %s\n", message);
    return 0;
}
```

Compile and run with AddressSanitizer.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o uaf_demo uaf_demo.c
./uaf_demo
```

Purpose: detect the stale read. Expected output: an AddressSanitizer heap-use-after-free report showing the read, the allocation site, and the free site. Common errors: without ASan the program may print stale bytes or crash unpredictably. Security implication: ASan gives a precise diagnosis; do not add exploit payloads.

### 2.3 Detection Tools

- AddressSanitizer poisons freed memory so any access is reported immediately; see [[AddressSanitizer]].
- Valgrind Memcheck tracks freed blocks and reports invalid reads and writes; see [[Valgrind]].
- Debuggers can watch a memory address for changes; see [[GDB-Basics]].
- Static analysis can find some obvious lifetime errors.

### 2.4 The Fix

Set pointers to null after freeing and check before use, or better, restructure ownership so stale pointers cannot exist.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(void) {
    char *message = malloc(32);
    if (message == NULL) {
        return 1;
    }
    strcpy(message, "original data");
    printf("before free: %s\n", message);
    free(message);
    message = NULL;
    if (message != NULL) {
        printf("after free: %s\n", message);
    } else {
        printf("pointer cleared, no use after free\n");
    }
    return 0;
}
```

Compile with protections.

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o uaf_safe uaf_safe.c
```

Expected output: the before message and the cleared-pointer message. Security implication: the null check prevents the stale use. Setting to null is a partial fix; clear ownership is stronger.

## 3. Security Analysis

### 3.1 Root Cause

The root cause is a mismatch between object lifetime and pointer lifetime. Memory has a clear lifetime from allocation to free. Pointers do not automatically become invalid when memory is freed, so the programmer must manage correctness.

### 3.2 Impact

- Read: disclosure of data belonging to a new object.
- Write: corruption of a new object's data or control fields.
- Crash: if the memory is unmapped or reused for incompatible data.
- Control-flow changes: if a corrupted field is used as a function pointer.

### 3.3 Real-World Relevance

Use-after-free bugs are common in browsers, office suites, and operating system components, especially where objects are referenced across callbacks. They are a leading source of high-severity advisories. This note does not describe exploitation techniques.

### 3.4 Defences

- Memory-safe languages with ownership and borrowing prevent dangling pointers in safe code.
- Garbage collection delays or avoids explicit frees.
- Hardened allocators quarantine freed chunks briefly, so reuse is less immediate.
- AddressSanitizer catches errors during testing.
- Reference counting and smart pointers reduce lifetime mistakes in C++.

### 3.5 Limitations of Defences

Quarantine delays reuse but does not fix the bug. Nulling pointers helps only when every stale copy is found. Garbage collection does not cover external resources. Testing tools only find paths they exercise.

## 4. Practical Implementation: Testing and Verification

### 4.1 Confirm ASan Detects the Bug

```bash
./uaf_demo 2>&1 | head -n 12
```

Purpose: view the first lines of the ASan report. Expected output: a header naming heap-use-after-free and stack traces. Common errors: output goes to standard error, hence the redirection. Security implication: include this kind of test in continuous integration.

### 4.2 Confirm the Safe Version Runs Cleanly

```bash
./uaf_safe
valgrind --tool=memcheck --error-exitcode=1 ./uaf_safe
```

Purpose: verify no invalid memory access. Expected output: the two messages and no Valgrind errors. Security implication: both tools should pass before release.

### 4.3 Watch Free and Reuse with GDB

```bash
gcc -Wall -Wextra -O0 -g -o uaf_gdb uaf_demo.c
gdb -q ./uaf_gdb
```

Inside GDB:

```text
break main
run
watch message
continue
```

Purpose: observe when the pointer variable changes. Expected output: GDB reports watchpoint triggers. Security implication: this is a debugging technique for understanding lifetime, not an exploitation method.

### 4.4 Compile with Fortify and Relro

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o app app.c
```

Purpose: apply standard hardening. Security implication: these flags reduce impact of many bugs but do not fix use-after-free.

## 5. Advanced Topics

### 5.1 Quarantine and Delayed Free

Some allocators place freed chunks in a quarantine before reuse. This makes use-after-free detection more likely to hit untouched memory and reduces exploit reliability. The cost is higher memory use.

### 5.2 Use-After-Free in Browsers

Browsers use complex object graphs and just-in-time code, making lifetime errors frequent. Vendors use custom allocators, quarantine, and aggressive fuzzing. This is a major area of applied memory security research.

### 5.3 Kernel Use-After-Free

Kernel objects are freed with functions such as `kfree`. A stale pointer in kernel code can read or write freed slabs. Kernel hardening includes free-list poisoning and type-safe allocators.

### 5.4 Temporal Memory Safety

Temporal safety means memory is valid only during its lifetime. Spatial safety means accesses stay within bounds. Most bugs fall into one category. New hardware and language designs aim to enforce temporal safety cheaply.

### 5.5 Research Directions

Research includes hardware tagged memory, pointer capabilities, and automated lifetime verification. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
Use-after-free is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It uses a pointer after the memory it refers to has been freed and possibly reused. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Use-after-free, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
After `free`, the allocator marks the region available. A stale pointer still refers to that address. If a new object occupies it, a read through the stale pointer exposes the new object's data and a write corrupts it. AddressSanitizer poisons freed memory and reports the access with the free site and the allocation site.

The root cause is a lifetime mismatch, often from unclear ownership, error paths, or callbacks that destroy an object during processing; see [[Memory-Corruption-Root-Causes]]. Quarantine delays reuse but does not fix the bug. Clear ownership, nulling pointers, and memory-safe languages are the durable fixes; see [[Double-Free]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O1 -g -fsanitize=address -o uaf uaf.c && ./uaf
```

Build a local demo that frees a buffer and then reads it. AddressSanitizer reports a heap-use-after-free with both stack traces. Rebuild the safe version that clears the pointer and checks before use, then confirm no report.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Nulling one pointer while copies remain.
- Assuming freed memory is erased immediately.
- Treating a quarantine as a fix.
- Testing only the success path where no object is destroyed.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A browser-like service crashes intermittently. Run it under ASan with the failing input to identify the stale access and the free site. Trace the ownership of the object and ensure one component releases it. Add the input as a regression test; see [[Memory-Corruption-Detection]].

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
1. What problem does Use-after-free solve, and which step of an attack does it block?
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
See [[Double-Free]], [[Heap-Corruption]], [[AddressSanitizer]], and [[Memory-Disclosure]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

A use-after-free bug uses a pointer after its memory has been freed. The allocator may reuse that memory, so the stale pointer aliases a new object and causes disclosure or corruption. The root cause is a lifetime mismatch. AddressSanitizer and Valgrind detect it; clear ownership and nulling pointers fix it. You can observe detection with a small local C demo. The next note covers double free, a related lifetime bug.

## References

- [man7.org: free(3)](https://man7.org/linux/man-pages/man3/free.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [Clang documentation: AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html) — LLVM Project. Accessed 2026-11-25.
- [Valgrind documentation: Memcheck](https://valgrind.org/docs/manual/mc-manual.html) — Valgrind Developers. Accessed 2026-11-25.
- [GCC documentation: Option Summary](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — GNU Project. Accessed 2026-11-25.
- [Microsoft Learn: /GS Buffer Security Check](https://learn.microsoft.com/en-us/cpp/build/reference/gs-buffer-security-check) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
