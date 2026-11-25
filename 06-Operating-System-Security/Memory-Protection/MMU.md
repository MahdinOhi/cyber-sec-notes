---
title: Memory Management Unit
aliases:
  - MMU
  - Memory Management Hardware
tags:
  - operating-system-security
  - memory-protection
  - hardware
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Management Unit

> [!info]+ Key idea
>
> The memory management unit is the hardware block that translates virtual addresses to physical addresses and enforces page permissions on every access. It is the hardware root of process isolation and memory protection.

## 1. Fundamentals of the MMU

The memory management unit (MMU) is a hardware component, usually inside the processor, that sits between the CPU cores and physical memory. Its job is to translate the virtual addresses produced by programs into the physical addresses used by RAM. At the same time, it checks that each access obeys the permission rules stored in the page tables.

Without an MMU, every program would address physical memory directly. There would be no isolation, no protection of kernel memory, and no way to give each process a private address space. The MMU makes virtual memory real. It is the reason that two processes can use the same virtual address yet see different data.

The MMU performs three core functions:

- Address translation: convert a virtual page number into a physical frame number using page tables; see [[Page-Tables]].
- Permission checking: allow or deny reads, writes, and instruction fetches based on the page table entry.
- Fault generation: raise an exception when a translation is missing or a permission is violated, so the operating system can respond.

### 1.1 Where the MMU Sits

The MMU is on the critical path of every memory access. When a core loads or stores data, the address goes to the MMU first. The MMU produces a physical address, which goes to caches and then the memory controller. Because it is on the critical path, the MMU is designed for speed. It uses a translation lookaside buffer, a small cache of recent translations, so that most accesses do not need a full page table walk.

### 1.2 MMU and the Operating System

The MMU is hardware, but the operating system controls it. The kernel builds page tables, loads the base address of the current table into an MMU control register, and handles faults. The hardware and software must agree on the table format. This is why each architecture has its own page table layout and why the kernel has architecture-specific memory code.

> [!note]+
>
> Some embedded processors have no MMU. They run a single address space and often use a memory protection unit instead, which enforces a small number of fixed regions without translation.

## 2. Technical Internals: MMU Operation

### 2.1 The Translation Path

```mermaid
flowchart TD
    A["CPU core issues a virtual address"] --> B["MMU extracts virtual page number"]
    B --> C["Search translation lookaside buffer"]
    C --> D["TLB hit"]
    D --> E["Check permission bits"]
    E --> F["Allowed"]
    F --> G["Form physical address and access cache"]
    C --> H["TLB miss"]
    H --> I["Hardware page table walk"]
    I --> J["Load translation into TLB"]
    J --> E
    E --> K["Denied or not present"]
    K --> L["Raise page fault exception"]
```

This diagram shows the path through the MMU. A translation lookaside buffer hit skips the page table walk. Permission checks happen even on a hit, so the MMU always enforces the rules. A miss causes a hardware walk. A denied access or missing page raises an exception handled by the kernel.

### 2.2 Control Registers

The MMU is configured through control registers. On x86, the CR3 register holds the physical address of the current top-level page table. Changing CR3 switches the entire address space, which happens on a process context switch. The CR0 and CR4 registers contain flags that enable paging and features such as physical address extension. On ARM64, the translation control register and the translation table base registers serve similar roles; the ARM architecture manual documents them.

The kernel must set these registers correctly during boot. A mistake would either disable protection or make every access fault. Boot code is therefore written carefully and is part of the trusted computing base described in the Boot Security chapter.

### 2.3 Translation Lookaside Buffer Details

The translation lookaside buffer (TLB) stores recent virtual-page-to-frame mappings. It is small, often a few hundred entries, and very fast. When a process is switched, translations for the old process become invalid. The kernel either flushes the whole TLB or uses address space identifiers to keep entries from different processes separate.

Address space identifiers (ASIDs) tag each TLB entry with a process identifier. The MMU only uses an entry whose tag matches the current process. This avoids a full flush on every context switch and improves performance significantly. ARM uses address space identifiers; x86 uses process context identifiers when the feature is available.

### 2.4 Page Fault Handling

When the MMU cannot translate an address or a permission fails, it raises a page fault. The processor saves state and jumps to the kernel's fault handler. The handler examines the faulting address, the access type, and the page table entry. It then decides whether to load a page, copy a page for copy-on-write, or terminate the process. See [[Paging-and-Memory-Mapping]] for the paging flow.

### 2.5 Permission Enforcement

The MMU checks permissions on every access. The common checks are:

- User or supervisor: can user code access this page? See [[User-and-Supervisor-Permissions]].
- Read or write: is this write allowed?
- Execute disable: may instructions be fetched from this page? See [[NX-Bit]].
- Access flag and dirty flag: the MMU may set these bits to help the kernel manage memory.

The checks are performed by hardware, so software cannot bypass them by simply ignoring a rule. This is why hardware support is trusted more than software-only checks.

## 3. Security Analysis

### 3.1 The MMU as a Security Boundary

The MMU is one of the most important security boundaries in a computer. Process isolation, kernel protection, and no-execute protection all depend on it. If the MMU is disabled or misconfigured, all higher-level protections fail at once. This is why attackers who gain kernel code execution often try to modify MMU configuration or page tables.

### 3.2 Threats Involving the MMU

- Speculative execution side channels: CPUs may perform memory accesses based on predicted values before permission checks finish. Traces remain in caches, leaking data. Spectre and Meltdown are the best-known examples. See [[Memory-Protection-Limitations]].
- Translation lookaside buffer aliasing: stale entries after a permission change can allow access. Correct invalidation is essential.
- Malicious page table entries: if an attacker can write page tables, they can map any physical memory into their process.
- Direct memory access bypass: devices may access physical memory without the MMU. Input/output memory management units extend MMU-like protection to devices.

### 3.3 Hardware-Assisted Security

Modern MMUs support features for stronger security. Execute-disable bits provide no-execute protection. Protection keys add fine-grained access control. Virtualisation extensions add a second translation layer for virtual machines. Control-flow enforcement technology adds shadow stacks that are checked by hardware; see [[Intel-CET]].

### 3.4 Trust and Limits

The MMU is trusted hardware, but it is not omniscient. It enforces the rules given to it by the kernel. If the kernel is compromised, the attacker can change those rules. This is why kernel hardening and kernel isolation are as important as the MMU itself.

## 4. Practical Implementation: Observing MMU Effects

You cannot directly read MMU registers from user space, but you can observe its effects.

### 4.1 Checking That Paging Is Active

```bash
grep -E 'paging|Virtual' /proc/self/status | head -n 5
```

Purpose: show virtual memory statistics of the current process, which only exist when paging is active. Expected output: lines such as `VmSize` and `VmPeak` with values in kilobytes. Privileges: none. Common errors: none on Linux. Security implication: these values confirm that the process runs in a virtual address space managed by the MMU.

### 4.2 Observing a Protection Violation Safely

This program tries to write to a string literal, which is stored in a read-only region. The write causes a segmentation fault. Run it only to observe the fault; the program does no damage.

```c
#include <stdio.h>

int main(void) {
    char *text = "read only";
    printf("about to attempt an illegal write\n");
    text[0] = 'X';
    printf("this line will not be reached\n");
    return 0;
}
```

Compile and run.

```bash
gcc -Wall -Wextra -O0 -o readonly_demo readonly_demo.c
./readonly_demo
```

Purpose: show that the MMU blocks writes to read-only pages. Expected output: the first message, then the shell reports `Segmentation fault` and the second message never appears. Common errors: some compilers optimise away the undefined write at high optimisation levels, so `-O0` is used. Security implication: the fault is the MMU and kernel enforcing the read-only permission. This is a safe local demonstration of protection, not an exploit.

Compile safely with protections; note that the fault still occurs because it is caused by the MMU:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o readonly_demo readonly_demo.c
```

### 4.3 Inspecting Kernel Boot Parameters for MMU Features

```bash
cat /proc/cpuinfo | grep -m 1 flags
```

Purpose: show CPU feature flags, which indicate hardware support for MMU-related features. `grep -m 1` stops after the first matching line. Expected output: a long line containing flags such as `pae`, `nx`, `pse`, and possibly `pkey`. Privileges: none. Common errors: none on Linux. Security implication: the presence of `nx` confirms hardware no-execute support, and `pkey` confirms memory protection keys.

### 4.4 Checking Memory Protection Key Support in the Kernel

```bash
cat /proc/self/status | grep -i pkey
```

Purpose: check whether protection keys are reported for the process. Expected output: a line such as `Pkeys: 0` or no output on systems without support. Security implication: protection keys can be used for fine-grained in-process isolation.

## 5. Advanced Topics

### 5.1 IOMMU

The input/output memory management unit extends translation and protection to devices. It maps device addresses to physical memory and restricts which regions a device can reach. This prevents a compromised device from reading arbitrary memory through direct memory access. The Linux kernel exposes this through the DMA mapping subsystem.

### 5.2 Nested Translation and Virtualisation

Virtual machine monitors use extended page tables (Intel) or nested page tables (AMD) for the second translation layer. The MMU caches combined translations. A guest that can influence nested page tables may escape isolation, so hypervisors guard these structures carefully.

### 5.3 Memory Protection Unit in Embedded Systems

Microcontrollers often lack a full MMU and use a memory protection unit (MPU) instead. The MPU defines a small number of regions with base, size, and permissions, but does no translation. It provides isolation between tasks in real-time operating systems. ARM Cortex-M devices are a common example.

### 5.4 MMU Performance Tuning

Large pages, address space identifiers, and TLB-friendly layouts reduce translation overhead. Databases and virtual machines tune these deliberately. Security engineers should know that performance tuning can weaken protection granularity, because large pages cover more memory with one permission bit.

### 5.5 Formal Analysis of MMU Behaviour

Researchers model MMU behaviour formally to prove isolation properties and to find speculative execution flaws. These studies show that even correct page tables can leak information through microarchitectural state. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
The memory management unit is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It translates virtual addresses and enforces permissions on every memory access. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study The memory management unit, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The MMU sits between CPU cores and physical memory. It splits a virtual address into a page number and offset, looks up the page table entry, checks permissions, and forms a physical address. A translation lookaside buffer caches recent translations so most accesses avoid a page table walk. A missing or forbidden access raises a page fault handled by the kernel.

The MMU is the enforcement point for process isolation, kernel protection, and no-execute protection; see [[User-and-Supervisor-Permissions]] and [[NX-Bit]]. Control registers hold the page table root and enable paging. Address space identifiers tag cached translations so a context switch does not require a full flush. Devices can bypass the MMU unless an IOMMU restricts them; see [[Physical-Memory]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
grep -m 1 flags /proc/cpuinfo | tr ' ' '\n' | grep -E 'nx|pkey|pae'
```

Check CPU flags for no-execute support, protection keys, and physical address extension. Observe the effects of translation through `/proc/self/status` and a safe program that faults on a read-only page.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming a user program can learn a physical address.
- Ignoring the need to flush translations after a permission change.
- Treating the TLB as part of the software page table.
- Comparing MMU behaviour across architectures without checking the manual.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A permission change appears not to take effect. The likely cause is a stale translation in the TLB. Confirm that the kernel performed the required invalidation and that the page table entry was updated; see [[Page-Tables]]. Treat this as a correctness issue in low-level code, not as a hardware failure.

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
1. What problem does The memory management unit solve, and which step of an attack does it block?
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
See [[Page-Tables]], [[Virtual-Memory-OS]], [[Paging-and-Memory-Mapping]], and [[NX-Bit]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

The MMU is the hardware that translates virtual addresses and enforces page permissions on every access. It uses page tables, a translation lookaside buffer, and control registers, and it raises page faults when translation or permission fails. Process isolation, kernel protection, and no-execute protection all depend on it. You can observe MMU effects through `/proc/self/status`, a safe read-only-page fault demo, and CPU feature flags. The next note examines user and supervisor permissions in detail.

## References

- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A: System Programming Guide](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel Corporation. Accessed 2026-11-25.
- [ARM Architecture Reference Manual, ARMv8-A](https://developer.arm.com/documentation/ddi0487/latest) — Arm Limited. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [GCC documentation: Option Summary](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — GNU Project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
