---
title: Address Space Layout Randomisation
aliases:
  - ASLR
  - Address Randomisation
tags:
  - operating-system-security
  - memory-protection
  - exploitation-defense
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Address Space Layout Randomisation

> [!info]+ Key idea
>
> Address space layout randomisation places program code, libraries, heap, and stack at unpredictable addresses. It raises the cost of attacks that rely on knowing where code or data lives.

## 1. Fundamentals of ASLR

Address space layout randomisation (ASLR) is a defence that shifts the locations of memory regions each time a program starts. Instead of loading the stack, heap, libraries, and executable at fixed addresses, the operating system chooses new positions from a range of possibilities. An attacker who guesses an address has only a small chance of being right.

The technique matters because many attacks need an address. A buffer overflow that overwrites a return address must put a valid destination there. A return-oriented programming chain needs addresses of useful instruction sequences. If those addresses change on every run, a single guess may crash the program instead of succeeding.

ASLR does not fix the underlying memory bug. It makes exploitation unreliable. It is best combined with other protections such as no-execute pages, stack canaries, and control-flow integrity. Think of it as a lock that forces the attacker to solve a new puzzle every time.

> [!note]+
>
> ASLR randomises addresses, not contents. It does not hide secrets already in memory, and it does not stop an attacker who learns an address through a memory disclosure bug; see [[Memory-Disclosure]].

### 1.1 What Gets Randomised

On a typical Linux system, ASLR shifts:

- The base address of the executable, if it was built as a position-independent executable.
- The base addresses of shared libraries.
- The start of the heap.
- The starting address of the stack.
- The location of anonymous memory mappings.

Some layouts also randomise the gap between regions and the offset of individual objects within them. The amount of variation is called entropy.

### 1.2 Entropy and Success Probability

Entropy is measured in bits. If a region has 8 bits of entropy, there are 256 possible positions, so a random guess has about a 1 in 256 chance. If it has 28 bits, there are hundreds of millions of possibilities. A 64-bit system offers far more entropy than a 32-bit one because there is more address space to spread across.

Attackers improve their odds with techniques such as brute force on a long-running service, heap spraying, or information leaks. Defences try to make each attempt expensive and to remove leaks.

## 2. Technical Internals: How ASLR Is Applied

### 2.1 The Linux Control

Linux exposes ASLR through a sysctl value.

```bash
cat /proc/sys/kernel/randomize_va_space
```

Purpose: show the global ASLR setting. Syntax: `cat` reads the sysctl file. Expected output: a number, commonly 0, 1, or 2. A value of 0 means disabled, 1 means partial (stack and libraries randomised), and 2 means full (also randomises the heap). Privileges: none to read. Common errors: none on Linux. Security implication: a value of 2 is the hardened default. A value of 0 removes a major defence and should be investigated.

### 2.2 How the Kernel Randomises

When the kernel loads a program, it calls a random number generator to choose offsets. These offsets are applied when creating virtual memory areas and page tables. Because the mapping is virtual, moving a region is just a matter of choosing different page table entries. No data needs to move physically.

Position-independent code is essential. A position-independent executable can run at any base address because its internal references use relative addressing. Without it, the code assumes a fixed address and cannot move. Most modern distributions build position-independent executables by default.

### 2.3 Randomisation Diagram

```mermaid
flowchart TD
    A["Program starts"] --> B["Kernel draws random offsets"]
    B --> C["Place executable at random base"]
    C --> D["Place libraries at random bases"]
    D --> E["Place heap at random offset"]
    E --> F["Place stack at random offset"]
    F --> G["Build page tables for this layout"]
    G --> H["Program runs with unique addresses"]
    H --> I["Next run draws new offsets"]
```

This diagram shows that randomisation happens at process start. Each run draws fresh offsets and builds page tables accordingly. The relative order of regions stays similar, but the numeric addresses differ.

### 2.4 Address Space and Entropy Limits

On 32-bit systems the address space is only 4 gigabytes, which limits entropy. On 64-bit systems the address space is vast, but the kernel uses only part of it, and page alignment reduces the number of possible positions. The effective entropy is therefore lower than the theoretical maximum.

### 2.5 Windows ASLR

Windows implements the same idea. Each executable and dynamic link library has a flag that indicates whether it can be relocated at load time. Modern binaries are built with this flag. The system chooses a base address from a range and rebases the image. Windows also randomises the stack and heap. The combination of DEP and ASLR is a baseline defence; see [[DEP-Windows]].

## 3. Security Analysis

### 3.1 What ASLR Stops

- Blind return address guesses in stack overflows.
- Hard-coded jumps to library functions.
- Reuse of addresses learned from a previous run of a program that restarts.

### 3.2 What ASLR Does Not Stop

- Attacks that leak an address first, then use it in the same run.
- Brute-force attacks against a service that restarts many times without changing layout, or where a failed guess does not terminate the process.
- Data-only attacks that do not need addresses of code.
- Attacks against non-randomised components, such as a library built without position-independent code.

### 3.3 Interaction with Other Defences

No-execute protection forces attackers to reuse existing code, and ASLR hides where that code is. Stack canaries detect stack corruption before the return. Control-flow integrity restricts where execution may go. Together they cover different stages of an attack. Removing any one weakens the whole chain.

### 3.4 Detection and Measurement

You can measure whether ASLR is active by running a program twice and comparing addresses. A lab script can do this safely. A security audit checks the sysctl value, whether key binaries are position-independent, and whether any are built with ASLR disabled.

## 4. Practical Implementation: Verifying ASLR

### 4.1 Observe Two Runs of a Program

Use the layout demo from [[Process-Address-Space]].

```bash
gcc -Wall -Wextra -O2 -fPIE -pie -o layout_demo layout_demo.c
./layout_demo
./layout_demo
```

Purpose: compare addresses across runs. The `-fPIE` flag produces position-independent code and `-pie` links it as an executable. Expected output: two sets of addresses that differ between runs. Common errors: on a system with ASLR disabled the addresses repeat. Security implication: differing addresses confirm randomisation is active.

### 4.2 Check a Binary's ELF Type

```bash
file /bin/ls
```

Purpose: identify the executable format and whether it is position-independent. Expected output: a line containing `ELF 64-bit` and `pie executable` on hardened distributions. Common errors: none. Security implication: a binary described as `executable` rather than `pie executable` may not be randomised. On 64-bit systems the difference matters less than on 32-bit ones, but it is still worth checking.

### 4.3 Inspect Library Load Addresses

```bash
ldd /bin/ls
```

Purpose: list shared libraries used by a program. Expected output: library names and resolved paths. This tool does not show load addresses, so to see them use `/proc/<pid>/maps` while the program runs. Security implication: knowing which libraries are loaded helps an attacker; this is ordinary system information and is not itself a vulnerability.

### 4.4 Change the ASLR Setting Only in a Lab

```bash
sudo sysctl -w kernel.randomize_va_space=0
```

Purpose: disable ASLR temporarily for a classroom demonstration. Syntax: `sysctl -w` writes a kernel parameter; the name and value follow. Privileges: root or sudo. Expected output: `kernel.randomize_va_space = 0`. Common errors: permission denied without sudo. Security implication: this weakens the whole system and must be restored immediately. Restore with the same command using value 2. Never do this outside an isolated virtual machine.

### 4.5 A Safe Verification Script

This shell snippet checks the ASLR setting and reports it without changing anything.

```bash
#!/bin/bash
value=$(cat /proc/sys/kernel/randomize_va_space)
if [ "$value" -eq 2 ]; then
    echo "ASLR: full randomisation active"
else
    echo "ASLR: value is $value, review configuration"
fi
```

Purpose: report the ASLR state. `value` stores the sysctl value; the `if` statement compares it with 2. Expected output: one of the two messages. Security implication: include this check in a host audit.

## 5. Advanced Topics

### 5.1 ASLR Bypasses

Information leaks are the main bypass. If a program prints a pointer or writes one into a file an attacker can read, randomisation is defeated for that process. Heap spraying and brute forcing also reduce effectiveness. Defenders respond by removing leaks and by rate limiting process restarts.

### 5.2 Fine-Grained Randomisation

Researchers have proposed randomising the order of functions inside a binary, the layout of stack frames, and even register allocation. These approaches raise the cost of code-reuse attacks without relying only on base addresses. They are discussed in [[Memory-Protection-Research]].

### 5.3 ASLR in Virtual Machines

A hypervisor randomises guest physical memory in addition to guest virtual memory. This adds a layer for attacks that escape a guest. Nested page tables translate the randomised layout.

### 5.4 ASLR on Mobile Platforms

Mobile operating systems randomise app libraries and heap, often with stronger entropy than desktop systems. They also use code signing, which prevents an attacker from introducing new executable code. The combination makes exploitation harder.

### 5.5 Common Misconceptions

- ASLR is not encryption. Addresses are visible to the process itself.
- ASLR does not change between threads of one process; they share an address space.
- A single run with predictable addresses does not mean ASLR is broken if the process was built without position-independent code.


## 5.6 Extended Study Notes

### Context and Importance
Address space layout randomisation is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It places code, libraries, heap, and stack at unpredictable addresses so attacks cannot rely on fixed locations. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Address space layout randomisation, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
At process start the kernel draws random offsets and applies them while building virtual memory areas and page tables. Position-independent code allows the main executable to move as well as libraries. The stack and heap receive their own offsets. Because the mappings are virtual, changing a layout costs little and requires no physical movement of data.

Randomisation raises the cost of attacks that need an address but does not fix the memory bug. Entropy depends on the address space and alignment constraints, and a single pointer leak can defeat it for the whole process; see [[Memory-Disclosure]]. It works best together with no-execute protection, canaries, and control-flow integrity. Windows implements the same concept with different tooling; see [[Windows-Memory-Protection]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
cat /proc/sys/kernel/randomize_va_space && ./layout_demo && ./layout_demo
```

The first command reads the ASLR policy, where 2 means full randomisation. Running a small position-independent program twice shows changing addresses. Compare the output across runs and record the compiler flags used to build the program.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming that a single run proves the entropy is strong.
- Forgetting that a forked child inherits its parent layout.
- Using a non-PIE binary and expecting the code address to change.
- Changing the sysctl on a production system instead of a lab.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A service always starts at the same addresses. Read the sysctl value, check whether the binary is position-independent, and look for environment settings that disable randomisation. If addresses change only after a full restart but not across child processes, remember that fork does not apply fresh randomisation; see [[ASLR-Verification]] for a controlled test.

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
1. What problem does Address space layout randomisation solve, and which step of an attack does it block?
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
See [[KASLR]], [[ASLR-Verification]], [[ROP-Concepts]], and [[Memory-Disclosure]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Address space layout randomisation moves code, libraries, heap, and stack to unpredictable addresses at process start. It raises the cost of attacks that need an address but does not fix memory bugs. Entropy depends on the platform and address space size, and information leaks can defeat it. You can verify it with the sysctl value, `file`, repeated runs of a position-independent demo, and a simple check script. The next note covers randomisation of the kernel itself.

## References

- [Linux kernel documentation: randomize_va_space](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/kernel.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [GCC documentation: Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) — GNU Project. Accessed 2026-11-25.
- [Microsoft Learn: Address Space Layout Randomization](https://learn.microsoft.com/en-us/windows/security/threat-protection/microsoft-defender-atp/address-space-layout-randomization) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
