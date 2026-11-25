---
title: Process Address Space
aliases:
  - Address Space Layout
  - User Address Space
tags:
  - operating-system-security
  - memory-protection
  - layout
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Process Address Space

> [!info]+ Key idea
>
> A process address space is the complete set of virtual addresses a running program can use. It is divided into regions for code, data, heap, libraries, stack, and the kernel, each with its own permissions and growth direction.

## 1. Fundamentals of the Process Address Space

When a program starts, the operating system creates a virtual address space for it. This is a private range of addresses that belongs only to that process. The program can use these addresses as if no other program existed. The layout is not random by accident; the operating system and the program loader place each part in a predictable pattern.

The address space has two big halves on a typical 64-bit Linux system. The lower half belongs to the user process. The upper half belongs to the kernel. The split is a convention that makes permission checks simple. A single bit in the virtual address can indicate whether an address is user or kernel territory.

Inside the user half, several regions appear:

- Program code (text): the machine instructions of the executable, mapped read-only and executable.
- Read-only data: constants and string literals.
- Initialised data: global variables with starting values.
- Uninitialised data (BSS): global variables that start as zero.
- Heap: memory allocated at run time, which grows upward.
- Shared library mappings: code and data from libraries such as the C library.
- Stack: memory for function calls and local variables, which grows downward.
- Memory-mapped regions: files or anonymous memory mapped with `mmap`.

The gap between the heap and the stack is unused virtual space. It exists so that both regions can grow without colliding immediately.

> [!note]+
>
> The exact addresses in a real process change every run when address space layout randomisation is active. The relative order of the regions stays similar, but the numeric values shift. See [[ASLR-OS]].

### 1.1 Why the Layout Matters for Security

The layout determines which memory an attacker can reach and what permissions apply. If code pages were writable, an attacker could inject instructions. If stack pages were executable, an attacker could run shellcode placed there. Modern layouts make code read-only and executable, data writable and non-executable, and the kernel invisible to user code. These rules are the subject of [[W-X]], [[NX-Bit]], and [[User-and-Supervisor-Permissions]].

### 1.2 32-bit versus 64-bit Layouts

On a 32-bit system the address space is 4 gigabytes. The classic Linux split gave 3 gigabytes to the user and 1 gigabyte to the kernel. On 64-bit systems the address space is enormous, and only a small portion is actually used. The kernel occupies the very top of the range, while user mappings sit near the bottom and middle. Programs only ever touch a tiny fraction of the available addresses.

## 2. Technical Internals: How the Layout Is Built

### 2.1 The Loader and the Memory Descriptor

When `execve` starts a program, the kernel reads the executable file format (ELF on Linux). The ELF file contains program headers that describe which file segments to map and with what permissions. The kernel creates virtual memory areas (VMAs) for each segment and sets up page tables lazily. It then places the stack near the top of the user range and maps the dynamic linker.

The process memory descriptor holds the root of the page tables and the list of VMAs. Each VMA records a start address, an end address, a permission mask, and a backing object such as a file or anonymous memory. When a program accesses an address inside a VMA, the MMU uses the page tables. When it accesses an address outside any VMA, a segmentation fault occurs.

### 2.2 The Address Space Diagram

The following diagram shows a simplified 64-bit Linux user address space. Addresses increase downward in the drawing so that the stack, which grows downward, appears near the top of the user range.

```mermaid
flowchart TD
    A["0x0000... high kernel area, supervisor only"] --> B["Kernel code and data"]
    B --> C["User stack, grows downward, RW, NX"]
    C --> D["Shared library mappings, RX for code, RW for data"]
    D --> E["Heap, grows upward, RW, NX"]
    E --> F["BSS, zero-initialised globals, RW, NX"]
    F --> G["Data segment, initialised globals, RW, NX"]
    G --> H["Text segment, program code, R-X"]
    H --> I["0x0000... low address, unmapped guard region"]
```

In this diagram the kernel occupies the top addresses and is marked supervisor only. The user stack sits just below the kernel boundary and grows toward lower addresses. Libraries sit in the middle. The heap grows upward from the data region. The text segment at the bottom holds executable instructions and is read-only. The lowest addresses are left unmapped so that null pointer dereferences fail cleanly.

### 2.3 Growth Directions

The stack grows from high addresses toward low addresses. Each function call pushes a new stack frame. The heap grows from low addresses toward high addresses as `malloc` requests more memory. This arrangement lets both regions share the large free middle region. A stack that grows too far can collide with the heap, a condition called stack exhaustion. A guard page between them helps detect this; see [[Guard-Pages]].

### 2.4 Where malloc Gets Memory

The C library uses two system calls to obtain heap memory. For small requests it extends the program break with `brk`, which moves the top of the data segment. For larger requests it uses `mmap` to create an independent mapping. Understanding this distinction helps when reading `/proc/self/maps`, because large allocations appear as separate mapped regions rather than part of the heap.

## 3. Security Analysis

### 3.1 Permissions as a Security Policy

Each region's permission set is a security decision. The text segment is read-only and executable, so an attacker cannot patch code. The heap and stack are writable but non-executable, so injected data cannot run. The kernel half is supervisor-only, so user code cannot read kernel secrets. These rules are enforced by the MMU using bits in the page table entries described in [[Page-Tables]].

### 3.2 Address Space Layout Randomisation

Because the operating system controls the layout, it can randomise the starting addresses of regions. This breaks attacks that rely on knowing exact addresses, such as return-oriented programming described in [[ROP-Concepts]]. Randomisation is covered in [[ASLR-OS]] and its kernel counterpart in [[KASLR]].

### 3.3 Threats and Failure Modes

- Stack overflow: deep recursion or large local arrays can exhaust the stack. Guard pages turn this into a detectable fault.
- Heap exhaustion: uncontrolled allocation consumes the address space and then physical memory, causing denial of service.
- Mapping collisions: a program that maps a fixed address can fail if another mapping already occupies it. This is why position-independent code is preferred.
- Information disclosure: a process that can read its own maps can learn library addresses. This is acceptable in the same process but becomes dangerous when combined with a memory disclosure bug; see [[Memory-Disclosure]].

### 3.4 The Null Page

The lowest virtual addresses are deliberately left unmapped. A program that dereferences a null pointer therefore causes a fault instead of reading valid memory. Some systems allow mapping the null page for compatibility, which reopens a class of kernel bugs. The `mmap_min_addr` setting on Linux controls this; it is part of kernel hardening in `03-Linux-Security/`.

## 4. Practical Implementation: Inspecting a Real Layout

### 4.1 The maps File

```bash
cat /proc/self/maps
```

Purpose: list every virtual memory area of the current process. Syntax: `cat` prints the file `/proc/self/maps`. Privileges: none for your own process. Expected output: one line per mapping, with fields for address range, permissions, file offset, device, inode, and pathname. Permissions use four characters: read, write, execute, and private or shared. Common errors: permission denied when reading another user's maps on some systems. Security implication: you can confirm that the binary and libraries are mapped executable but not writable, and that the stack is non-executable. See [[proc-Memory-Inspection]].

### 4.2 A C Program That Prints Its Own Layout

This educational program prints addresses of a global variable, a heap allocation, a library function, and a local variable. It reveals the relative order of the regions.

```c
#include <stdio.h>
#include <stdlib.h>

int global_initialised = 7;

int main(void) {
    int local = 3;
    int *heap = malloc(sizeof(int));
    if (heap == NULL) {
        return 1;
    }
    printf("code   : %p\n", (void *)&main);
    printf("global : %p\n", (void *)&global_initialised);
    printf("heap   : %p\n", (void *)heap);
    printf("stack  : %p\n", (void *)&local);
    free(heap);
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O0 -o layout_demo layout_demo.c
./layout_demo
```

Purpose: observe relative addresses within one process. `malloc` allocates four bytes on the heap. `free` releases it. Expected output: four hexadecimal addresses. Typically the code address is lowest, then the global, then the heap, and the stack highest. The exact values change with address space layout randomisation. Common errors: a missing cast from `int *` to `void *` yields a compiler warning about `%p`. Security implication: the program only reads its own addresses, which is harmless. It teaches why attackers need memory disclosure to defeat randomisation.

Compile safely with standard protections:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o layout_demo layout_demo.c
```

### 4.3 Checking Stack Limits

```bash
ulimit -s
```

Purpose: show the maximum stack size in kilobytes. Syntax: `ulimit` controls shell resource limits; `-s` selects stack size. Privileges: none to view. Expected output: a number such as `8192`. Common errors: none. Security implication: a low stack limit makes stack exhaustion attacks easier, while a very high limit can let recursion consume memory unpredictably.

### 4.4 Verifying Non-Executable Stack

```bash
grep '\[stack\]' /proc/self/maps
```

Purpose: find the stack mapping and inspect its permission string. Expected output: a line ending in `[stack]` with permissions such as `rw-p`, where the third character being `-` means non-executable. Security implication: this confirms no-execute protection is active for the stack. This relates to [[NX-Bit]] and [[DEP-Windows]].

## 5. Advanced Topics

### 5.1 Position-Independent Executables

Position-independent executables (PIE) can be loaded at any address. They are built with the `-fPIE` and `-pie` flags. PIE is essential for address space layout randomisation of the main program. Without it, the code segment stays at a fixed address even if libraries move. Most modern distributions build PIE by default.

### 5.2 Address Space and Sandboxes

A sandbox restricts which addresses and system calls a process can use. Seccomp filters system calls, described in `03-Linux-Security/`, while address space restrictions can be enforced by software fault isolation or hardware features such as memory protection keys. These techniques create a smaller address space than the process would otherwise see.

### 5.3 32-bit Compatibility on 64-bit Systems

A 64-bit kernel can run 32-bit programs through a compatibility layer. The process sees a 32-bit address space while the kernel remains 64-bit. This requires separate page table layouts and adds complexity to the kernel. It is a common source of bugs and is often disabled in hardened environments.

### 5.4 ASLR Entropy

The number of possible layouts is called entropy. More entropy means a lower chance that an attacker guesses a valid address. The entropy depends on how many bits the operating system randomises and on the address space size. A 64-bit system offers far more entropy than a 32-bit one, which is one reason 64-bit systems are more resistant to memory attacks.

### 5.5 Research Direction: Layout Randomisation Alternatives

Researchers have proposed finer-grained randomisation, such as randomising inside functions or rotating register assignments, to raise the cost of code-reuse attacks. These designs trade performance for security and are discussed in [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
The process address space is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It is the private virtual range a process uses, divided into code, data, heap, libraries, and stack. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study The process address space, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The loader maps executable segments with their permissions and places the stack near the top of the user range. Shared libraries occupy an intermediate region. The heap grows upward and the stack downward, leaving a gap between them. The kernel is mapped into the upper portion of every address space with supervisor-only permissions.

Each region's permission set is a security decision: code is read-execute, data is read-write and non-executable, and the kernel is hidden from user code; see [[W-X]] and [[User-and-Supervisor-Permissions]]. Position-independent executables allow the main program to be randomised; see [[ASLR-OS]]. A null page is left unmapped to catch null pointer dereferences.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
cat /proc/self/maps | head -n 20 && ulimit -s
```

The first command shows the real layout of the current process. The second shows the stack limit. Compare the output with the diagram in this note and identify each region by its pathname or label.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Expecting identical numeric addresses across runs.
- Assuming all libraries sit below the heap.
- Ignoring the kernel region because user code cannot see its contents.
- Confusing the address space with the physical memory installed.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A program faults when it touches a very low address. Check whether the null page is unmapped and whether a pointer was not initialised. Inspect the faulting instruction with GDB; see [[GDB-Basics]]. Fix the pointer handling rather than mapping the low page.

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
1. What problem does The process address space solve, and which step of an attack does it block?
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
See [[Memory-Segments]], [[ASLR-OS]], [[Page-Tables]], and [[proc-Memory-Inspection]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

A process address space is a private virtual range divided into code, data, heap, libraries, stack, and kernel regions. The stack grows downward and the heap upward, with a gap between them. Permissions on each region implement the core security policy that makes code read-only, data non-executable, and the kernel invisible. You can inspect a real layout with `/proc/self/maps`, a small C program, `ulimit -s`, and by checking the stack permission string. The next notes describe the segments in more detail and the page tables that enforce these rules.

## References

- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: execve(2)](https://man7.org/linux/man-pages/man2/execve.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [GCC documentation: Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project. Accessed 2026-11-25.
- [Oracle: Linker and Libraries Guide, Position-Independent Code](https://docs.oracle.com/cd/E37838_01/html/E61017/pic.html) — Oracle. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
