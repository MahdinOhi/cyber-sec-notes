---
title: Virtual Memory in the Operating System
aliases:
  - Virtual Memory
  - VM
  - Virtual Address Space
tags:
  - operating-system-security
  - memory-protection
  - virtual-memory
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Virtual Memory in the Operating System

> [!info]+ Key idea
>
> Virtual memory gives every process a private, protected view of memory that is independent of the physical RAM installed. The operating system and MMU translate the virtual addresses a program uses into physical addresses, enforcing permission rules at every step.

## 1. Fundamentals of Virtual Memory

Virtual memory is a memory management technique that separates the addresses a program uses from the physical addresses of RAM. A program deals with virtual addresses (addresses that appear to belong to the program) and the hardware translates them to physical addresses (real locations in RAM) behind the scenes.

The illusion is powerful. Each process behaves as though it owns the whole machine's memory. It sees a clean address space starting near zero, with its code, data, heap, and stack laid out predictably. It cannot see the memory of another process unless that memory is explicitly shared.

Virtual memory solves several problems at once:

- Isolation: one process cannot read or write another process's memory by accident or by intent.
- Protection: kernel memory is hidden from user programs, and code pages cannot be written.
- Efficiency: the operating system can keep only the currently used parts of a program in RAM, moving the rest to disk. This is demand paging, described in [[Paging-and-Memory-Mapping]].
- Flexibility: programs do not need to know how much RAM exists or where it is installed.

The classic analogy is a book with a table of contents. The program asks for "page 10 of my story". The operating system looks up where that page is really stored, which might be in RAM or on disk, and fetches it. The program never needs to know the physical shelf.

### 1.1 Why Virtual Memory Exists

Before virtual memory, programs addressed physical memory directly. Two programs that both used address 1000 would collide. A bug in one program could crash another or the operating system. Virtual memory introduced a level of indirection: the address a program uses is not the address the hardware uses. That indirection is the foundation of modern process isolation and security.

> [!note]+
>
> Virtual memory is not the same as swap space. Swap is disk storage used to extend RAM. Virtual memory is the address translation system. You can have virtual memory with no swap configured.

### 1.2 Key Vocabulary

- Page: a fixed-size block of virtual memory, commonly 4096 bytes.
- Page frame: a fixed-size block of physical memory, the same size as a page.
- Page table: a data structure that maps virtual pages to physical frames and stores permission bits. Covered in [[Page-Tables]].
- Translation lookaside buffer (TLB): a small hardware cache of recent translations.
- Page fault: an exception raised when a virtual address has no valid translation or violates a permission.
- Demand paging: loading a page from disk only when it is first accessed.

## 2. Technical Internals: The Translation Process

### 2.1 From Virtual Address to Physical Address

A virtual address is split into two parts. The virtual page number selects an entry in the page table. The page offset selects a byte within the page. The page table entry holds the physical page frame number plus permission and status bits. The physical address is formed by combining the frame number with the same offset.

```mermaid
flowchart TD
    A["Program issues virtual address"] --> B["Split address into page number and offset"]
    B --> C["Look up page number in TLB"]
    C --> D["TLB hit"]
    D --> E["Combine frame number with offset"]
    E --> F["Physical address sent to memory controller"]
    C --> G["TLB miss"]
    G --> H["MMU walks page table in memory"]
    H --> I["Check present bit and permissions"]
    I --> J["Valid translation loaded into TLB"]
    J --> E
    I --> K["Invalid access triggers page fault"]
    K --> L["Operating system handles fault"]
```

In this diagram the program's virtual address is divided into a page number and an offset. The translation lookaside buffer is checked first. A hit gives the frame number directly. A miss forces a page table walk, during which the MMU checks whether the page is present and whether the access is allowed. An invalid access raises a page fault that the operating system must handle.

The offset part of the address is unchanged by translation. Only the page number changes. This is why pages and frames must be the same size.

### 2.2 What the Operating System Stores

For every process, the kernel maintains a description of the virtual address space. On Linux this is the memory descriptor (the `mm_struct`). It records the list of virtual memory areas (VMAs), the page table root, and statistics. Each VMA describes a contiguous range with a permission set such as read, write, execute, or shared.

When a program calls `malloc`, the C library may extend the heap using the `brk` or `mmap` system call. The kernel creates a new VMA and page table entries lazily. When the program first writes to that memory, a page fault occurs and the kernel assigns a physical frame. This is why allocation is fast but the first touch has a cost.

### 2.3 Multiple Processes, One Set of Page Tables

Each process has its own page tables. When the scheduler switches from process A to process B, it tells the MMU to use B's page table root. This is done by loading a special register. From that moment, all virtual addresses refer to B's memory. The same virtual address in A and B maps to different physical frames, so the processes cannot see each other.

The kernel, however, must be accessible to every process. It does this by mapping the kernel into the upper portion of every process's address space, with supervisor-only permissions. User code that tries to touch those addresses triggers a fault. The exact split between user and kernel address space is described in [[Process-Address-Space]].

### 2.4 Page Faults

A page fault is not always an error. There are three common causes:

- Minor fault: the page is in memory but not yet mapped into this process's page table. This happens on first touch of a freshly allocated page.
- Major fault: the page is not in memory and must be read from disk.
- Invalid fault: the access violates a permission or the address is not part of any valid mapping. This usually results in the process receiving a signal such as segmentation fault.

The operating system distinguishes these by examining the page table entry and the VMA list. Security depends on this handling being correct. A bug that makes an invalid fault appear valid would let a process escape isolation.

## 3. Security Analysis

### 3.1 Protection Through Indirection

Because every access goes through translation, the operating system can enforce a policy on each page. This is the basis of all the protections in this chapter: no-execute pages in [[NX-Bit]], kernel/user separation in [[User-and-Supervisor-Permissions]], and guard pages in [[Guard-Pages]].

An attacker who wants to read another process's memory cannot simply guess a physical address. They only control virtual addresses, and translation blocks them. This is a fundamental security improvement over physical addressing.

### 3.2 Threats Against Virtual Memory

- Page table manipulation: if an attacker can write page table entries, they can map arbitrary physical memory into their process. Kernel exploits often aim for this.
- Translation lookaside buffer poisoning: a stale translation in the TLB could allow access to a frame that should no longer be mapped. The kernel must flush the TLB correctly on context switches.
- Speculative execution: modern CPUs speculate on memory accesses before permission checks complete. Side channels such as Spectre exploit this; see [[Memory-Protection-Limitations]].
- Overcommit abuse: the kernel may promise more virtual memory than physical memory exists. A program that touches all of it can trigger the out-of-memory killer, a denial of service.

### 3.3 Impact of Failures

A virtual memory bug can have severe consequences. If user code can map kernel pages, it can read encryption keys and modify security data structures, gaining full control. If permissions are wrong, executable code can be injected into data pages, defeating no-execute defences. This is why virtual memory code in the kernel is highly audited.

## 4. Practical Implementation: Observing Virtual Memory

All commands below are read-only and safe on your own system or a virtual machine.

### 4.1 Viewing a Process Address Space

```bash
cat /proc/self/maps | head -n 20
```

Purpose: display the virtual memory mappings of the current shell process. Syntax: `/proc/self` is a special symlink to the current process. `maps` is a file listing each mapped region with its address range, permissions, offset, and pathname. `head -n 20` shows the first twenty lines. Privileges: none for your own process. Expected output: lines such as `55d4a1b000-55d4a1c000 r--p 00000000 08:01 1234 /usr/bin/bash`, where the first field is a virtual address range and the second is the permission string. Common errors: permission denied when inspecting another user's process. Security implication: the permission strings show no-execute and read-only policies in action. This file is examined in detail in [[proc-Memory-Inspection]].

### 4.2 Seeing Memory Usage of a Single Process

```bash
grep -E 'VmSize|VmRSS|VmSwap' /proc/self/status
```

Purpose: show virtual size, resident set size, and swap usage of the current process. Syntax: `grep` searches the file for lines matching the extended regular expression. `VmSize` is the total virtual address space. `VmRSS` is the portion currently in physical RAM. `VmSwap` is the portion on disk. Privileges: none for your own process. Expected output: three lines with numeric values in kilobytes. Common errors: none on Linux; the file is absent on other operating systems. Security implication: a large gap between VmSize and VmRSS is normal and shows demand paging at work.

### 4.3 A C Demo Showing Two "Copies" of the Same virtual Address

This program forks a child. Both processes print the address of the same global variable. The addresses are identical because each process has its own address space. The values differ because each process gets a private copy when one writes. This is copy-on-write, a virtual memory optimisation.

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int shared_global = 10;

int main(void) {
    pid_t pid = fork();
    if (pid == 0) {
        shared_global = 20;
        printf("child: address %p value %d\n", (void *)&shared_global, shared_global);
    } else {
        wait(NULL);
        printf("parent: address %p value %d\n", (void *)&shared_global, shared_global);
    }
    return 0;
}
```

Compile with gcc.

```bash
gcc -Wall -Wextra -O0 -o fork_vm_demo fork_vm_demo.c
./fork_vm_demo
```

Purpose: demonstrate private address spaces. `fork()` creates a child process. `wait(NULL)` makes the parent wait for the child. Expected output: two lines showing the same pointer address but different values (child 20, parent 10). The address is identical because each address space starts from the same layout. The values differ because the write caused a copy-on-write page fault. Common errors: forgetting to include `sys/wait.h` produces an implicit declaration warning. Security implication: this is exactly why one process cannot modify another's variables even when the virtual address looks the same.

Build with protections for habit:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o fork_vm_demo fork_vm_demo.c
```

### 4.4 Checking Page Size

```bash
getconf PAGESIZE
```

Purpose: report the system page size in bytes. Syntax: `getconf` queries system configuration variables; `PAGESIZE` is the variable name. Privileges: none. Expected output: `4096` on most x86 and ARM systems. Common errors: none on Linux. Security implication: page size determines the granularity of permission checks and the layout of page tables.

## 5. Advanced Topics

### 5.1 Huge Pages

Standard pages are 4096 bytes. Large pages, often 2 megabytes or 1 gigabyte, reduce the number of page table entries needed for large memory regions. Fewer entries mean fewer translation lookaside buffer misses. Databases and virtual machines use huge pages for speed. From a security view, huge pages make fine-grained permission control harder because a single permission bit covers a much larger block.

### 5.2 Kernel Same-Page Merging and Deduplication

Some systems merge identical physical pages to save memory. This can create side channels because two virtual machines can detect when a page they share is modified. Cloud providers disable cross-tenant deduplication for this reason. This is an advanced isolation concern related to [[Memory-Protection-Limitations]].

### 5.3 Address Space Layout Randomisation Interaction

Virtual memory makes address space layout randomisation possible, because the operating system can choose where to place mappings. Without virtual memory there would be nothing to randomise. The relationship is explored in [[ASLR-OS]] and [[KASLR]].

### 5.4 Virtual Memory in Virtual Machines

A virtual machine monitor adds a second layer of translation: guest virtual address to guest physical address, then guest physical to host physical. Extended page tables (Intel) or nested page tables (AMD) perform the second translation in hardware. A bug in this nested translation can break guest isolation, which is why hypervisor memory code is a high-value target.

### 5.5 Common Misconceptions

- "Virtual memory means using disk as RAM." That is only partly true. Disk backing is one feature. The core idea is address translation and protection.
- "A virtual address is unique across all processes." It is not. The same virtual address in different processes maps to different physical memory.
- "More virtual memory means more speed." Large address spaces can increase page table overhead and translation lookaside buffer pressure.


## 5.6 Extended Study Notes

### Context and Importance
Virtual memory is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It gives each process a private address space and translates virtual addresses to physical ones. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Virtual memory, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
A virtual address is split into a page number and an offset. The MMU looks up the page number in page tables held in physical memory and combines the frame number with the offset. A translation lookaside buffer caches recent results. Page faults handle first touches, disk loads, and invalid accesses.

Virtual memory provides isolation, protection, demand paging, and flexibility. Each process has its own page tables, so the same virtual address maps to different physical frames in different processes; see [[Process-Address-Space]] and [[Page-Tables]]. The kernel is mapped into every address space with supervisor permissions; see [[User-and-Supervisor-Permissions]]. Nested translation adds another layer in virtual machines.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
cat /proc/self/maps | head -n 10 && getconf PAGESIZE
```

Inspect the current process mappings and the system page size. Use `/proc/self/status` to compare virtual size with resident size, which demonstrates demand paging. Run the fork demo to see identical virtual addresses with different values.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Confusing virtual memory with swap space.
- Assuming a virtual address is unique across processes.
- Treating a large VmSize as physical usage.
- Ignoring translation lookaside buffer behaviour when reasoning about performance.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
Two processes print the same address for a global variable but different values. This is expected with copy-on-write after fork; see [[Memory-Segments]]. Explain it with private page tables rather than treating it as a bug; see [[Page-Tables]].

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
1. What problem does Virtual memory solve, and which step of an attack does it block?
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
See [[Physical-Memory]], [[Page-Tables]], [[MMU]], and [[Paging-and-Memory-Mapping]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Virtual memory inserts a translation layer between the addresses programs use and the physical RAM they occupy. Each process gets a private address space, page tables map virtual pages to physical frames, and the MMU enforces permissions on every access. Page faults handle first touches, disk loads, and invalid accesses. You can inspect virtual memory through `/proc/self/maps`, `/proc/self/status`, and `getconf PAGESIZE`, and the fork demo shows how identical virtual addresses yield separate physical storage. The next notes examine the address space layout and the segments inside it.

## References

- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A: System Programming Guide](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel Corporation. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: getconf(1)](https://man7.org/linux/man-pages/man1/getconf.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [GCC documentation: Option Summary](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — GNU Project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
