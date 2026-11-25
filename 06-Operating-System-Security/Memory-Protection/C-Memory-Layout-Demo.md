---
title: C Memory Layout Demonstration
aliases:
  - Memory Layout Demo
tags:
  - operating-system-security
  - memory-protection
  - lab
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# C Memory Layout Demonstration

> [!info]+ Key idea
>
> A small C program can print the addresses of variables from different segments. This makes the abstract address-space layout visible and shows how code, globals, heap, and stack are ordered.

## 1. Fundamentals of the Demonstration

This note presents a local educational program that prints addresses. It does not exploit anything. The purpose is to connect the segment concepts from [[Memory-Segments]] and [[Process-Address-Space]] to real numbers you can observe.

The program prints:

- The address of a function, representing the text segment.
- The address of an initialised global, representing the data segment.
- The address of an uninitialised global, representing BSS.
- The address of a heap allocation.
- The address of a local variable, representing the stack.
- The address of a string literal, representing read-only data.

### 1.1 Safety Boundary

All addresses belong to the program itself. Printing them is harmless. The demo must never construct exploit payloads or attempt to access other memory. Run it only on your own machine or a lab virtual machine.

## 2. Technical Internals: The Program

### 2.1 Full Source

```c
#include <stdio.h>
#include <stdlib.h>

int init_global = 42;
int zero_global;

static int static_global = 7;

void show_local(void) {
    int local = 1;
    printf("stack local : %p\n", (void *)&local);
}

int main(void) {
    int local = 2;
    int *heap = malloc(sizeof(int));
    if (heap == NULL) {
        return 1;
    }

    printf("text main   : %p\n", (void *)&main);
    printf("text helper : %p\n", (void *)&show_local);
    printf("data global : %p\n", (void *)&init_global);
    printf("bss global  : %p\n", (void *)&zero_global);
    printf("static      : %p\n", (void *)&static_global);
    printf("heap        : %p\n", (void *)heap);
    printf("stack main  : %p\n", (void *)&local);
    printf("string lit  : %p\n", (void *)"literal");

    show_local();
    free(heap);
    return 0;
}
```

Explanation:

- `&main` and `&show_local` are function addresses in the text segment.
- `&init_global` is an initialised global in the data segment.
- `&zero_global` is an uninitialised global in BSS.
- `&static_global` is a static global, also in data or BSS depending on its value.
- `heap` holds the address returned by `malloc`.
- `&local` is an address on the stack.
- The string literal address lies in a read-only region.

### 2.2 Building the Demo

```bash
gcc -Wall -Wextra -O0 -o layout_demo layout_demo.c
./layout_demo
```

Purpose: compile and run the layout program. Options: `-O0` keeps optimisation off so that locals are not removed; `-Wall -Wextra` enable warnings. Expected output: eight lines of hexadecimal addresses in a typical order. Common errors: omitting the `(void *)` cast produces a warning with `%p`. Security implication: the program reads only its own addresses.

Build a hardened version too:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o layout_demo_hard layout_demo.c
```

### 2.3 Expected Order

On a typical 64-bit Linux system:

- Text addresses are lowest.
- Data and BSS follow, with BSS often just above data.
- The heap appears above the globals.
- Library mappings appear above the heap.
- The stack addresses are highest.

The exact numbers change because of address space layout randomisation; see [[ASLR-OS]]. The relative order usually stays consistent.

### 2.4 Layout Diagram

```mermaid
flowchart TD
    A["High addresses: stack"] --> B["Library and mmap region"]
    B --> C["Heap"]
    C --> D["BSS uninitialised globals"]
    D --> E["Data initialised globals"]
    E --> F["Read-only data strings"]
    F --> G["Text functions"]
    G --> H["Low addresses: reserved null page"]
```

This diagram shows the order the program expects to observe. Use it to interpret the printed numbers.

## 3. Security Analysis

### 3.1 What the Demo Teaches

- A pointer is a virtual address, not a physical address.
- Data and code live in separate permission zones.
- The heap and stack are far apart, with room to grow.
- Randomisation changes numbers but keeps structure.

### 3.2 Safe Interpretation

The printed addresses reveal the layout of this process only. They are not secrets in this context because the program chooses to print them. In a real program, leaking such addresses to an attacker can defeat randomisation; see [[Memory-Disclosure]].

### 3.3 Verification Uses

Run the demo twice and compare. If address randomisation is active, the numbers change. If they stay the same, check the sysctl value described in [[ASLR-OS]].

## 4. Practical Implementation: Verification Steps

### 4.1 Compare Two Runs

```bash
./layout_demo > run1.txt
./layout_demo > run2.txt
diff run1.txt run2.txt
```

Purpose: see which addresses change. Expected output: differences in most lines. Security implication: changing addresses confirm randomisation.

### 4.2 Confirm Segment Membership

```bash
nm -n layout_demo | grep -E 'init_global|zero_global|main'
```

Purpose: find symbol addresses and types. Expected output: symbols with a letter such as `T` for text, `D` for data, or `B` for BSS. Security implication: confirms which segment each variable uses.

### 4.3 Compare with proc Maps

Run the program in the background and inspect its maps.

```bash
./layout_demo & pid=$!; sleep 1; grep -E '\[stack\]|\[heap\]' /proc/$pid/maps; wait
```

Purpose: connect printed addresses to mapped regions. Expected output: stack and heap mapping lines. Security implication: illustrates that the addresses are part of real mappings.

### 4.4 Check Permissions

```bash
cat /proc/self/maps | grep -E 'r-xp|rw-p' | head -n 5
```

Purpose: see that code is executable and data is writable but not executable. Security implication: confirms the permission policy behind the layout.

## 5. Advanced Topics

### 5.1 Effect of PIE

Build with `-fPIE -pie` to make the executable relocatable.

```bash
gcc -Wall -Wextra -O2 -fPIE -pie -o layout_pie layout_demo.c
./layout_pie
```

Expected output: the main function address changes between runs. Security implication: PIE is required for randomising the main program; see [[ASLR-OS]].

### 5.2 Effect of Optimisation

At `-O2`, the compiler may remove the unused local or keep it in a register. The `-O0` build gives a clearer teaching example. This is why the demo uses `-O0`.

### 5.3 Static Linking

A statically linked binary includes library code in the text segment. The number of library mappings drops. Security implication: static linking changes layout and can reduce attack surface but increases binary size.

### 5.4 Address Space Layout on Other Systems

Windows and macOS use different ordering and naming, but the same principle of separate code, data, heap, and stack regions applies. See [[Windows-Memory-Protection]].


## 5.6 Extended Study Notes

### Context and Importance
The C memory layout demonstration is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It prints addresses of functions, globals, heap, and stack so the abstract layout becomes visible. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study The C memory layout demonstration, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The program prints the address of two functions, an initialised global, an uninitialised global, a static global, a heap allocation, a local variable, and a string literal. Each address belongs to a different segment. Functions sit in read-execute text, globals in data or BSS, the allocation in the heap, and the local in the stack. String literals sit in a read-only data area.

The exact numbers change with address randomisation, but the relative order stays stable. The demo uses `-O0` so the compiler does not remove locals or keep them in registers. Use `nm` to confirm segment letters and `/proc/self/maps` to confirm that the addresses fall inside real mappings; see [[Memory-Segments]] and [[proc-Memory-Inspection]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O0 -g -o layout_demo layout_demo.c && ./layout_demo
```

Compile with optimisation off and debug information. Run the program and observe the order of addresses. Run it again to see randomisation. Use `nm -n` on the binary to see symbol types such as T for text and B for BSS.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Compiling with high optimisation and losing the local variable.
- Expecting identical numeric addresses across runs.
- Confusing a printed virtual address with a physical address.
- Comparing addresses from two different processes as though they shared a layout.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A printed heap address does not appear to be inside any mapping. Inspect the maps of the live process while it is still running, because a short-lived program may exit before the inspection. Add a short sleep before exit in a lab copy of the program and repeat; see [[Memory-Mapping-Inspection]].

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
1. What problem does The C memory layout demonstration solve, and which step of an attack does it block?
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
See [[Process-Address-Space]], [[Memory-Segments]], [[ASLR-OS]], and [[GDB-Basics]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.


### Final Practical Note
When you finish a study session on this topic, write a short summary in your own words that covers three things: what the mechanism protects, what it does not protect, and how you would verify it. This habit turns reading into understanding. Test the summary by explaining it to someone who has not read the note. If you cannot answer a question without looking, revisit that section. Keep a small lab directory with the commands you ran and the observations you recorded, because memory behaviour depends on exact versions and settings, and a result without that context is hard to reuse.

## Summary

This demonstration prints addresses of functions, globals, heap, and stack from a small C program. It makes the address-space layout visible without exploiting anything. Build with `-O0` for clear results, compare runs to see randomisation, and use `nm` and `/proc` maps to confirm segment membership. The next note presents the safe version of a buffer copy.

## References

- [GCC documentation: Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [GNU Binutils: nm manual](https://sourceware.org/binutils/docs/binutils/nm.html) — GNU Project. Accessed 2026-11-25.
- [man7.org: malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
