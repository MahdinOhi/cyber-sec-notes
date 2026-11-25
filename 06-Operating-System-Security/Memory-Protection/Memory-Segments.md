---
title: Memory Segments
aliases:
  - Program Segments
  - Text Data BSS Heap Stack
tags:
  - operating-system-security
  - memory-protection
  - layout
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Segments

> [!info]+ Key idea
>
> A running C program divides its memory into segments: text for code, data and BSS for globals, heap for dynamic allocation, and stack for function calls. Each segment has a distinct purpose, growth behaviour, and permission set that shapes both correctness and security.

## 1. Fundamentals of Memory Segments

A memory segment is a contiguous region of a process address space with a common purpose and a common permission set. When you compile a C program, the compiler and linker arrange its contents into segments. When the operating system loads the program, it maps those segments into virtual memory with the right protections.

The main segments are:

- Text segment: the executable machine instructions. It is read-only and executable. Writing to it would let a program change its own code, so the operating system forbids it.
- Data segment: global and static variables that have explicit initial values. It is writable and non-executable.
- BSS segment: global and static variables that start as zero. The name comes from an old assembler directive meaning "block started by symbol". The file does not store the zero values, so the loader reserves space and fills it with zero.
- Heap: memory allocated at run time with `malloc` and friends. It grows toward higher addresses.
- Stack: memory for function call frames, return addresses, and local variables. It grows toward lower addresses.

Two more regions usually appear in the map: the libraries mapped into the process, and anonymous memory mappings created with `mmap`.

> [!note]+
>
> The word segment here is different from the segmentation hardware feature of older x86 processors. That hardware divided memory into variable-length segments with base and limit registers. Modern systems mostly use paging, but the program layout still uses the word segment.

### 1.1 Why Segments Exist

Segments separate code from data so that different permission rules can apply. Code needs to be executed but not changed. Global data needs to be writable but not executed. The heap and stack need to grow. Without this separation, the operating system would have to apply one permission to everything, which would be unsafe or inflexible.

Segments also make programs smaller on disk. The BSS values are not stored in the executable file, only their total size. The loader creates them at start-up.

## 2. Technical Internals: Segment Layout and Behaviour

### 2.1 A Diagram of the Segments

The following diagram shows the classic layout of a C program in memory. Addresses increase from bottom to top, so the stack sits at the high end.

```mermaid
flowchart TD
    A["High addresses: stack, grows downward, RW NX"] --> B["Unmapped gap between stack and heap"]
    B --> C["Memory mappings from mmap and libraries"]
    C --> D["Heap, grows upward, RW NX"]
    D --> E["BSS, zero globals, RW NX"]
    E --> F["Data, initialised globals, RW NX"]
    F --> G["Text, program code, R-X"]
    G --> H["Low addresses: reserved null page"]
```

In this diagram the text segment sits at the lowest addresses and is read-only executable. The data and BSS segments follow and are writable but non-executable. The heap grows up from BSS. Library and file mappings appear above the heap. The stack sits at the highest user addresses and grows down. The unmapped gap lets both heap and stack expand safely, and the lowest page is left empty to catch null pointers.

### 2.2 What Goes Where in C

Understanding which variable lands in which segment is a core skill. The rules are:

- Global variables with an initial value go in the data segment.
- Global variables without an initial value, or initialised to zero, go in BSS.
- Static local variables also go in data or BSS, not on the stack.
- Ordinary local variables go on the stack.
- String literals usually go in a read-only data area near the text segment.
- Memory from `malloc` goes on the heap.

### 2.3 From ELF File to Memory

On Linux the compiler produces an ELF (executable and linkable format) file. The ELF file contains sections such as `.text`, `.data`, `.bss`, and `.rodata`. Program headers tell the loader which sections to combine into loadable segments and what permissions to set. The `readelf` utility reveals this information.

```bash
readelf -l /bin/ls | head -n 30
```

Purpose: display the program headers of the `ls` executable. Syntax: `readelf` inspects ELF files; `-l` selects program header output; the pipe to `head` limits the display. Privileges: none. Expected output: entries named LOAD with fields for offset, virtual address, flags such as R E or RW, and memory size. Common errors: "Not an ELF file" if you point it at a script. Security implication: the flags show that code segments are read-execute and data segments are read-write, which the MMU enforces at run time.

### 2.4 Stack Frames and Growth

Each function call creates a stack frame containing local variables, saved registers, and the return address (the address where execution resumes after the function finishes). The stack pointer register tracks the current top of the stack. Because the stack grows downward, allocating a frame subtracts from the stack pointer.

Deep recursion or very large local arrays can exhaust the stack. The operating system places a guard page at the stack edge to detect this; see [[Guard-Pages]]. Attackers have historically exploited stack layout to overwrite return addresses, covered in [[Stack-Corruption]].

### 2.5 Heap Management

The C library manages the heap using allocators such as glibc's ptmalloc. The allocator groups memory into chunks and maintains free lists. It requests large blocks from the kernel with `brk` or `mmap` and subdivides them for small allocations. Heap metadata sits next to user data, which is why heap overflows can corrupt allocator control structures; see [[Heap-Corruption]].

## 3. Security Analysis

### 3.1 Segment Permissions and Exploitation

The permission set of each segment blocks whole classes of attacks:

- Read-only text prevents an attacker from patching code directly.
- Non-executable data, heap, and stack prevent injected instructions from running. This is no-execute protection; see [[NX-Bit]] and [[DEP-Windows]].
- Supervisor-only kernel mappings keep user programs away from kernel data; see [[User-and-Supervisor-Permissions]].

### 3.2 Segment-Specific Vulnerabilities

- Stack: buffer overflows can overwrite local variables and return addresses. See [[Stack-Corruption]].
- Heap: overflows, double frees, and use-after-free corrupt allocator state. See [[Heap-Corruption]], [[Double-Free]], and [[Use-After-Free]].
- BSS and data: global buffers can overflow into adjacent globals. These are sometimes called `.bss` or `.data` overflows and follow the same principle as stack overflows.
- Read-only data: attempts to write here cause a segmentation fault. This is a useful failure mode because it stops corruption early.

### 3.3 Relocation and Hardening

Position-independent code allows segments to be loaded at different addresses. Full relocation now, controlled by the linker flag `-z now`, resolves function pointers at start-up and then marks the tables read-only. This prevents an attacker from overwriting a lazy binding table to redirect calls. See [[Secure-C-Compilation]].

### 3.4 Information Leakage from Segment Layout

An attacker who learns a code address can defeat address space layout randomisation for that segment. Read-only data and global pointers are common leak targets. Memory disclosure bugs are examined in [[Memory-Disclosure]].

## 4. Practical Implementation: Observing Segments

### 4.1 A C Program That Prints Segment Addresses

This local educational demo prints the address of variables from different segments. It performs no attack.

```c
#include <stdio.h>
#include <stdlib.h>

int init_global = 10;
int zero_global;

static int static_value = 5;

void show_stack(void) {
    int local = 1;
    printf("stack local    : %p\n", (void *)&local);
}

int main(void) {
    int *heap = malloc(sizeof(int));
    if (heap == NULL) {
        return 1;
    }
    printf("text (main)    : %p\n", (void *)&main);
    printf("data global    : %p\n", (void *)&init_global);
    printf("bss global     : %p\n", (void *)&zero_global);
    printf("static         : %p\n", (void *)&static_value);
    printf("heap           : %p\n", (void *)heap);
    show_stack();
    free(heap);
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O0 -o segments_demo segments_demo.c
./segments_demo
```

Purpose: identify which segment each variable occupies. Expected output: six hexadecimal addresses. Typically the text address is lowest, followed by the data and static values, then BSS, then the heap, and the stack address is highest. Because of address space layout randomisation, the numeric values differ on each run, but the ordering remains. Common errors: compiling with high optimisation can remove or merge local variables, so `-O0` is used here. Security implication: the demo only reads its own addresses and is safe to run locally.

Compile the same program with protections:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o segments_demo segments_demo.c
```

Explain each flag: `-fstack-protector-strong` adds stack canaries; `-D_FORTIFY_SOURCE=2` strengthens library calls; `-Wl,-z,relro,-z,now` makes relocation tables read-only at start-up. These flags do not change the addresses but do add defences.

### 4.2 Inspecting Symbol Placement

```bash
nm -n segments_demo | head -n 15
```

Purpose: list symbols in address order. Syntax: `nm` reads symbol tables from object files and executables; `-n` sorts by address; `head` limits output. Privileges: none. Expected output: symbol names with address and a letter such as `T` for text, `D` for data, `B` for BSS. Common errors: `nm: no symbols` on a stripped binary. Security implication: symbol information helps attackers find functions, which is why production binaries are often stripped.

### 4.3 Verifying Segment Permissions in the Map

```bash
cat /proc/self/maps | grep -E 'r-xp|rw-p' | head -n 10
```

Purpose: show executable and writable mappings of the current process. Expected output: lines with permission strings such as `r-xp` for code and `rw-p` for data. Security implication: no line should be both writable and executable for the main binary and libraries under a hardened configuration. A `rwxp` mapping would violate write-xor-execute and indicate a misconfiguration; see [[W-X]].

### 4.4 Measuring Segment Sizes

```bash
size /bin/ls
```

Purpose: report the text, data, and BSS sizes of a binary. Syntax: `size` is part of the GNU binutils. Privileges: none. Expected output: three numeric columns labelled text, data, and bss, followed by total and the file name. Security implication: a surprisingly large data or BSS section may indicate embedded tables or buffers worth reviewing.

## 5. Advanced Topics

### 5.1 Thread Stacks

Each thread has its own stack but shares the heap, data, and text segments with other threads in the same process. This is why a stack overflow in one thread can corrupt adjacent thread stacks if guard pages are missing. Thread stack size is set at creation and is a common tuning parameter in servers.

### 5.2 Custom Segment Attributes

Linker scripts can place variables in custom sections with specific attributes. Embedded systems use this to place data in flash or fast RAM. On general-purpose systems, custom sections are mostly used by security tools to store metadata such as canary values.

### 5.3 Segment Hardening in Compilers

Modern toolchains add special segments. A read-only relocation table allows full relocation now. A separate `.eh_frame` section holds exception handling data that can be used for control flow analysis. A GNU build ID section identifies the exact binary build. These extras support debugging and security tooling.

### 5.4 Memory Protection Keys

Intel's memory protection keys let user code change permissions for groups of pages without a system call. This can create fine-grained zones inside the heap, for example to hide encryption keys from the rest of the process. It is an advanced hardware feature discussed in [[Memory-Protection-Limitations]].

### 5.5 Historical Segmentation

Older x86 processors used hardware segmentation with base and limit registers. A logical address consisted of a segment selector and an offset. The hardware checked the offset against the segment limit before adding the base. Modern 64-bit mode largely disables segmentation, using a flat model, but the concept survives in the way we talk about program segments.


## 5.6 Extended Study Notes

### Context and Importance
Memory segments is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. They divide a program into text, data, BSS, heap, and stack with distinct purposes and permissions. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Memory segments, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The linker places initialised globals in data, zero-initialised globals in BSS, machine instructions in text, and string literals in read-only data. The loader maps these segments with permissions: text is read-execute, data and BSS are read-write, and literals are read-only. The heap grows upward from the data region and the stack grows downward from high addresses.

Segment permissions implement the core policy that code cannot be written and data cannot be executed; see [[W-X]]. Global buffers can overflow into adjacent globals, heap buffers into allocator metadata, and stack buffers into frames; see [[Buffer-Overflow]] and [[Stack-Corruption]]. Full relocation now makes the dynamic tables read-only after start-up; see [[Secure-C-Compilation]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
readelf -l /bin/ls | head -n 30 && nm -n ./segments_demo | head -n 15
```

The first command shows program headers and their flags. The second lists symbols in address order with letters that identify segments. Compare these with addresses printed by a small C program and with `/proc/self/maps`.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Confusing program segments with old hardware segmentation.
- Assuming string literals are writable.
- Forgetting that static locals are not stored on the stack.
- Ignoring the effect of optimisation on variable placement.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A global variable changes value without any code writing to it. Check whether a neighbouring global buffer overflows into it with ASan; see [[AddressSanitizer]]. Examine the symbol order with `nm -n` to find adjacent objects and fix the bounds error; see [[Out-of-Bounds-Access]].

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
1. What problem does Memory segments solve, and which step of an attack does it block?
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
See [[Process-Address-Space]], [[W-X]], [[Buffer-Overflow]], and [[proc-Memory-Inspection]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Memory segments organise a program into text, data, BSS, heap, and stack. The linker decides what goes where, and the loader maps each segment with the right permissions. The stack grows downward, the heap upward, and unmapped gaps separate them. Segment permissions block code modification and data execution. You can observe segments with a small C program, `readelf`, `nm`, `/proc/self/maps`, and `size`. The next note explains the page tables that implement these permissions.

## References

- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [GNU Binutils: nm manual](https://sourceware.org/binutils/docs/binutils/nm.html) — GNU Project. Accessed 2026-11-25.
- [GCC documentation: Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project. Accessed 2026-11-25.
- [Oracle: Linker and Libraries Guide](https://docs.oracle.com/cd/E37838_01/html/E61017/index.html) — Oracle. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
