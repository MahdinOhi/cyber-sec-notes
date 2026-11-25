---
title: Paging and Memory Mapping
aliases:
  - Demand Paging
  - mmap
  - Memory Mapping
tags:
  - operating-system-security
  - memory-protection
  - virtual-memory
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Paging and Memory Mapping

> [!info]+ Key idea
>
> Paging divides memory into fixed-size blocks so that only the parts a program uses need to be in RAM. Memory mapping connects a file or device to a region of virtual address space, letting normal memory reads and writes operate on files.

## 1. Fundamentals of Paging and Mapping

Paging is the technique that makes virtual memory practical. Both virtual memory and physical memory are divided into fixed-size blocks called pages and page frames. A page is a block of virtual memory; a frame is a block of physical memory of the same size. The page table maps one to the other, as described in [[Page-Tables]].

Because pages are fixed-size, the operating system can move them between RAM and disk without worrying about variable-sized holes. When a program touches a page that is not in RAM, a page fault occurs and the operating system loads it. This is demand paging: load only what is needed, when it is needed.

Memory mapping is a related idea. The `mmap` system call connects a file, a device, or anonymous memory to a range of virtual addresses. Once mapped, the program can read and write the file by accessing memory. The operating system handles the loading and writing behind the scenes. Memory mapping is used by the program loader, by shared libraries, and by many high-performance applications.

### 1.1 The Two Uses of mmap

- File-backed mapping: a file is mapped into memory. Reading a virtual address reads the file. Writing may update the file, depending on whether the mapping is private or shared.
- Anonymous mapping: no file backs the memory. It behaves like zero-filled memory and is used for the heap and for large allocations.

A private mapping uses copy-on-write. When a program writes to a private file mapping, the kernel copies the page first so the original file is unchanged. A shared mapping writes directly to the file object, so changes are visible to other processes that map the same file.

> [!note]+
>
> The C library's `malloc` uses anonymous `mmap` for large allocations and `brk` for small ones. This is why large allocations appear as separate mappings in `/proc/self/maps`.

### 1.2 Why Mapping Matters for Security

Mapping decides what a program can access and with what permissions. Mapping a file read-only executable gives code. Mapping a file read-write gives data. Mapping shared memory gives a channel between processes. The permission bits in the page table enforce these choices. Correct mapping is therefore a security control.

## 2. Technical Internals: Paging Mechanisms

### 2.1 Demand Paging Step by Step

When a program reads an address on a page that is not in memory, the following happens:

1. The MMU finds the page table entry and sees the present bit is clear.
2. The MMU raises a page fault exception.
3. The kernel checks whether the address belongs to a valid virtual memory area.
4. If valid, the kernel chooses a physical frame, possibly evicting another page.
5. If the evicted page was modified, the kernel writes it to disk first.
6. The kernel reads the needed page from disk into the frame.
7. The kernel updates the page table entry and sets the present bit.
8. The instruction is retried and now succeeds.

If the address is not valid, the kernel sends a segmentation fault signal to the process instead.

### 2.2 The Paging Flow Diagram

```mermaid
flowchart TD
    A["Program reads a virtual address"] --> B["MMU checks page table entry"]
    B --> C["Present bit set"]
    C --> D["Access proceeds to physical memory"]
    B --> E["Present bit clear"]
    E --> F["MMU raises page fault"]
    F --> G["Kernel checks virtual memory area"]
    G --> H["Address valid"]
    H --> I["Choose physical frame"]
    I --> J["Evict modified page if needed"]
    J --> K["Load page from disk"]
    K --> L["Update page table entry"]
    L --> D
    G --> M["Address invalid"]
    M --> N["Send segmentation fault signal"]
```

This diagram shows the two outcomes of a page fault. A valid access causes a page to be loaded and the instruction to be retried. An invalid access results in a signal that usually terminates the process. The present bit and the virtual memory area list are the two checks the kernel relies on.

### 2.3 Swap and Backing Store

When physical memory is full, the kernel moves less-used pages to a swap area on disk. The page table entry records that the page is swapped and where it lives. A later access triggers a major page fault and the page is read back. Swap extends the apparent memory available but is much slower than RAM.

Security note: swap can contain sensitive data such as encryption keys. Many systems encrypt swap, and some hardened configurations disable swap entirely. This is a trade-off between memory flexibility and data exposure.

### 2.4 Copy-on-Write

When a process calls `fork`, the child initially shares the parent's pages. Both page tables point to the same physical frames, marked read-only and copy-on-write. When either process writes, a page fault occurs, the kernel copies the page, and the writer gets a private frame. This makes process creation fast and saves memory.

Copy-on-write also implements private `mmap` mappings, as described above. The page table entry's copy-on-write bit is examined in [[Page-Tables]].

### 2.5 The mmap System Call

The `mmap` system call creates a new mapping in the calling process. Its simplified signature is:

```c
void *mmap(void *addr, size_t length, int prot, int flags, int fd, off_t offset);
```

The arguments are:

- addr: a suggested starting address; passing NULL lets the kernel choose.
- length: the mapping length in bytes.
- prot: desired protections, such as PROT_READ, PROT_WRITE, or PROT_EXEC.
- flags: mapping behaviour, such as MAP_PRIVATE or MAP_SHARED, and MAP_ANONYMOUS for memory with no file.
- fd: a file descriptor for file-backed mappings, or -1 for anonymous mappings.
- offset: an offset into the file, which must be aligned to the page size.

The kernel checks the arguments and creates a virtual memory area. Physical pages are assigned lazily on first access.

## 3. Security Analysis

### 3.1 Mapping Permissions as Policy

A mapping's protection flags become page table permissions. A file mapped `PROT_READ | PROT_EXEC` can run code but not be changed. A mapping with `PROT_WRITE | PROT_EXEC` violates write-xor-execute and is often blocked by security policies; see [[W-X]]. Attackers try to create writable executable mappings to place and run code, so the kernel may refuse such requests or log them.

### 3.2 Threats

- Mapping race conditions: a file mapped private and then modified on disk can behave unexpectedly. Correct use of file locks and copy-on-write semantics matters.
- Swap disclosure: unencrypted swap may leak secrets to disk.
- Shared memory abuse: a process that can map another process's shared memory can read or write its data. Access controls on shared memory objects matter.
- Overcommit exhaustion: because pages are assigned lazily, a program can reserve huge address spaces and then touch them all, exhausting memory.

### 3.3 Defensive Controls

The kernel checks that the file descriptor is open with compatible permissions before creating a mapping. A file opened read-only cannot be mapped writable in a shared mapping. The `mmap_min_addr` setting prevents mapping the lowest virtual addresses, closing null-pointer kernel bugs. Security modules can add further checks on shared memory objects.

## 4. Practical Implementation: Mapping and Paging in Practice

### 4.1 A C Demo Using mmap

This local educational demo maps an anonymous region, writes a byte, and reads it back. It performs no attack.

```c
#include <stdio.h>
#include <sys/mman.h>
#include <string.h>

int main(void) {
    size_t length = 4096;
    char *region = mmap(NULL, length, PROT_READ | PROT_WRITE,
                        MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (region == MAP_FAILED) {
        perror("mmap");
        return 1;
    }
    strcpy(region, "mapped memory works");
    printf("%s at %p\n", region, (void *)region);
    if (munmap(region, length) != 0) {
        perror("munmap");
        return 1;
    }
    return 0;
}
```

Compile with gcc.

```bash
gcc -Wall -Wextra -O0 -o mmap_demo mmap_demo.c
./mmap_demo
```

Purpose: demonstrate anonymous memory mapping. `mmap` requests one page of read-write private memory from the kernel. `strcpy` writes a short string. `munmap` removes the mapping. Expected output: the text `mapped memory works at` followed by a virtual address. Common errors: forgetting the include for `sys/mman.h` produces undeclared constant errors; an unaligned offset on file mappings fails with `EINVAL`. Security implication: the program only touches its own anonymous memory, so it is safe. It shows how large allocations become independent mappings.

Compile safely for habit:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o mmap_demo mmap_demo.c
```

### 4.2 Viewing Mappings with proc

```bash
cat /proc/self/maps | tail -n 10
```

Purpose: show the most recent mappings of the current process. `tail -n 10` displays the last ten lines, which often include anonymous mappings and the stack. Security implication: check that no mapping is both writable and executable under normal operation.

### 4.3 Watching Page Faults Live

```bash
watch -n 1 'grep -E "pgfault|pgmajfault" /proc/vmstat'
```

Purpose: refresh paging fault counters every second. `watch` repeats a command; `-n 1` sets a one-second interval; the quoted command filters the fault counters. Privileges: none. Expected output: two counters that may increase when programs allocate memory. Common errors: the shell quoting must be correct, or the pipe is interpreted by the outer shell. Security implication: rising major fault counts can indicate memory pressure.

### 4.4 Checking Swap Configuration

```bash
cat /proc/sys/vm/swappiness
```

Purpose: show how eagerly the kernel swaps pages. Syntax: `cat` reads a sysctl value. Expected output: a number from 0 to 100. Security implication: systems handling secrets often set this low or disable swap to reduce data exposure.

## 5. Advanced Topics

### 5.1 Huge Pages and Transparent Huge Pages

Transparent huge pages automatically group 4096-byte pages into 2-megabyte pages when possible. This reduces page table walks and translation lookaside buffer pressure. The kernel exposes settings under `/sys/kernel/mm/transparent_hugepage`. Security implication: a huge page applies one permission to two megabytes, which reduces the precision of protection.

### 5.2 Memory-Mapped Files and Performance

Databases map data files into memory so that page faults load records automatically. This avoids explicit read system calls. The operating system becomes the cache manager. Correctness depends on understanding dirty pages and flush behaviour.

### 5.3 Userfaultfd

The `userfaultfd` mechanism lets a user program handle page faults for a region. It is used by virtual machine monitors and live migration tools. It is also a security-sensitive feature because it lets user code influence kernel paging; the kernel restricts its use accordingly.

### 5.4 Mapping and Sandbox Escape

If a bug lets an attacker change the protection of a mapping, they can turn data into executable code. Some kernel exploits target the system call that changes memory protection. Hardened kernels check these requests carefully and may require signatures for executable mappings.

### 5.5 Research: Demand Paging and Side Channels

Page fault timing can reveal which pages a process accessed. This has been used in page-fault side-channel attacks against enclaves and sandboxes. Mitigations include avoiding secret-dependent memory access patterns. See [[Memory-Protection-Research]].


## 5.6 Extended Study Notes

### Context and Importance
Paging and memory mapping is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. Paging loads only used pages, and mmap connects files or anonymous memory to virtual addresses. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Paging and memory mapping, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
Virtual and physical memory are divided into fixed blocks. A page fault on a non-present page causes the kernel to find a frame, possibly evict a page, and load the needed data. The mmap system call creates file-backed or anonymous mappings with explicit protections. Private mappings use copy-on-write so a write copies the page before changing it.

Copy-on-write makes process creation fast and private mappings efficient; see [[Process-Address-Space]]. Swap extends apparent memory but can expose secrets, so many hardened systems encrypt or disable it. A mapping's protection flags become page table permissions, so a request for a writable executable mapping is a policy concern; see [[W-X]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
gcc -Wall -Wextra -O0 -o mmap_demo mmap_demo.c && ./mmap_demo && tail -n 10 /proc/self/maps
```

Build a local demo that maps an anonymous page and reads it back. Inspect the process maps to find the new region. Watch page fault counters with `watch -n 1` on `/proc/vmstat` to see the effect of first touches.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Expecting allocation to commit physical memory immediately.
- Using an unaligned offset on a file mapping.
- Assuming private and shared mappings behave the same on write.
- Ignoring swap exposure when handling secrets.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A large allocation succeeds but the process slows sharply on first use. This is demand paging: the address space was reserved but frames were assigned lazily; see [[Page-Tables]]. Check `/proc/<pid>/status` for the gap between virtual size and resident size and confirm the behaviour.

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
1. What problem does Paging and memory mapping solve, and which step of an attack does it block?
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
See [[Page-Tables]], [[Virtual-Memory-OS]], [[W-X]], and [[proc-Memory-Inspection]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Paging divides memory into fixed blocks so that pages load only when touched. Demand paging uses the present bit and page faults, while copy-on-write makes process creation and private mappings efficient. The `mmap` system call maps files or anonymous memory into the address space with explicit protections, which become page table permissions. You can observe this with an `mmap` C demo, `/proc/self/maps`, `/proc/vmstat`, and the swappiness setting. The next note focuses on the MMU hardware that performs translation.

## References

- [man7.org: mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel Corporation. Accessed 2026-11-25.
- [GCC documentation: Option Summary](https://gcc.gnu.org/onlinedocs/gcc/Option-Summary.html) — GNU Project. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
