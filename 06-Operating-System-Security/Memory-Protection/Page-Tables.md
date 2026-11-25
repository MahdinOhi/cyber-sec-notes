---
title: Page Tables
aliases:
  - Page Table Entries
  - PTE
  - Translation Tables
tags:
  - operating-system-security
  - memory-protection
  - virtual-memory
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Page Tables

> [!info]+ Key idea
>
> Page tables are the data structures that map virtual pages to physical page frames. Each entry stores the destination frame number and the permission and status bits that the MMU checks on every memory access.

## 1. Fundamentals of Page Tables

A page table is a lookup table used by virtual memory. The operating system and the MMU use it to answer one question: for this virtual page, which physical frame holds the data, and is the access allowed?

The table is indexed by the virtual page number. Each entry is called a page table entry (PTE). The PTE contains:

- A frame number: the physical page frame that this virtual page maps to.
- A present bit: whether the page is currently in memory.
- A read or write bit: whether the page may be written.
- A user or supervisor bit: whether user code may access it.
- An execute-disable bit: whether instructions may run from it.
- Additional status bits such as accessed, dirty, and copy-on-write.

Because the table is indexed by virtual page number, translation is a direct lookup rather than a search. The MMU reads the entry for the page and combines its frame number with the page offset from the original address.

### 1.1 Why Page Tables Are Hierarchical

A single flat table would be enormous. With 48-bit virtual addresses and 4096-byte pages, there are 2 to the power of 36 possible pages. A flat table with one entry each would need hundreds of gigabytes, far more than the address space it describes.

The solution is a hierarchical, multi-level table. Only the parts actually used are allocated. The top level covers the whole address space, but its entries mostly point to nothing. Lower levels are created on demand as mappings are added. A four-level table on x86-64 divides the virtual address into four index fields plus an offset. An access walks each level in turn until it reaches the final PTE.

> [!note]+
>
> The page table walk reads memory. Each level is an extra memory access, which is slow. The translation lookaside buffer caches final translations so that most accesses avoid the walk entirely.

### 1.2 Where Page Tables Live

Page tables live in physical memory. The MMU knows the physical address of the top-level table from a control register. The kernel maintains this register and updates it when switching processes. Because page tables are in memory, they must themselves be protected. The kernel maps them as supervisor-only so user code cannot modify them.

## 2. Technical Internals: Structure and Walk

### 2.1 The Page Table Entry Bits

The exact bit layout is architecture-specific, but the concepts are shared. A typical entry contains:

| Bit or field | Meaning | Security role |
|---|---|---|
| Present | Page is in physical memory | Invalid accesses fault |
| Read or write | Page may be modified | Prevents writing to code |
| User or supervisor | User access allowed | Hides kernel memory |
| Execute disable | Instructions may not run | Blocks code execution on data pages |
| Accessed | Page was recently read | Helps the kernel manage memory |
| Dirty | Page was written | Needed for swap and copy-on-write |
| Copy on write | Write should copy the page first | Implements fast process creation |

The no-execute bit was historically implemented by the page table entry itself on x86, using a bit that only exists when physical address extension is enabled. On ARM it is a permission field. ARM's execute-never bit is described in the architecture reference manual and is the basis of no-execute protection on that platform.

### 2.2 The Walk Diagram

```mermaid
flowchart TD
    A["Virtual address with four index fields"] --> B["Read level 1 entry using index 1"]
    B --> C["Level 1 present"]
    C --> D["Read level 2 entry using index 2"]
    D --> E["Level 2 present"]
    E --> F["Read level 3 entry using index 3"]
    F --> G["Level 3 present"]
    G --> H["Read level 4 entry using index 4"]
    H --> I["Final PTE present and permissions valid"]
    I --> J["Combine frame number with page offset"]
    J --> K["Physical address ready"]
    C --> L["Any level not present triggers page fault"]
    I --> M["Permission violation triggers page fault"]
```

This diagram shows a four-level walk. Each level uses part of the virtual address as an index. If any entry is missing, the MMU raises a page fault. If the final entry violates the access type, a fault is also raised. Only after all checks pass is the physical address formed. In practice the translation lookaside buffer often supplies the result before this walk is needed.

### 2.3 Multi-level Sizes on x86-64

Linux on x86-64 commonly uses four levels with 4096-byte pages, supporting 48-bit virtual addresses. With 512 entries per table and 9 index bits per level, four levels cover 36 bits of page numbers plus 12 offset bits, giving 48 bits total. Five-level tables extend this to 57 virtual address bits for machines that need very large address spaces.

ARM64 uses a similar hierarchical design with configurable levels and granularity. The number of levels depends on the configured virtual address size and page size. The kernel documentation and ARM architecture manual give the exact combinations.

### 2.4 Huge Page Entries

A page table entry can point to a large page instead of a normal page. In a four-level table, an entry at level two or three may have a special bit marking it as a 2-megabyte or 1-gigabyte mapping. This skips lower levels and reduces the number of entries needed. The permission bits still apply to the whole large page.

### 2.5 Page Table Mutations

The kernel changes page tables when:

- A process allocates memory and touches it for the first time.
- A page is swapped out, clearing the present bit.
- A page is shared with copy-on-write after a fork.
- Memory protection is changed, for example when making a page read-only.
- A mapping is removed with `munmap`.

Each change must be followed by a translation lookaside buffer flush for the affected address, otherwise a CPU might keep a stale translation. The operating system uses targeted invalidation instructions where possible.

## 3. Security Analysis

### 3.1 Page Tables as the Enforcement Point

Every memory protection in this chapter reduces to bits in a page table entry. No-execute protection is the execute-disable bit. Kernel isolation is the user or supervisor bit. Copy-on-write and guard pages are also encoded through entry states. An attacker who can modify page tables can disable all of these protections, which is why kernel exploits frequently target page table memory.

### 3.2 Threats

- Page table corruption: a heap overflow in kernel memory can overwrite a PTE and map kernel memory into user space. Kernel hardening makes kernel page tables read-only after boot where possible.
- Translation lookaside buffer poisoning: if the cache is not flushed after a protection change, the CPU may honour an old permissive translation. Correct invalidation is essential.
- Speculative translation: CPUs may speculatively use translations before all checks finish, leading to side channels. This is discussed in [[Memory-Protection-Limitations]].
- Row-hammer: repeated access to adjacent rows can flip bits in DRAM, including in page tables. Error-correcting memory and targeted mitigations help.

### 3.3 Defensive Design

The kernel keeps its own page tables separate from user mappings where possible. Some designs use a single kernel mapping in every address space with supervisor permission. Others switch page tables entirely on kernel entry. The choice affects both performance and resistance to speculation attacks.

## 4. Practical Implementation: Observing Translation State

### 4.1 Inspecting Page Faults

```bash
grep -E 'pgpgin|pgpgout|fault' /proc/vmstat | head -n 10
```

Purpose: show paging and fault statistics from the kernel. Syntax: `grep` filters the virtual memory statistics file. Expected output: lines such as `pgpgin` and `pgpgout` with counters. Privileges: none. Common errors: none on Linux. Security implication: a rapid rise in major faults may indicate memory pressure or an attempt to force swapping. This is a monitoring clue, not proof of an attack.

### 4.2 Checking Translation Lookaside Buffer Information

Some CPUs expose translation lookaside buffer details through performance counters.

```bash
perf stat -e dtlb_load_misses.walk_completed -a sleep 1
```

Purpose: count completed page table walks caused by data translation lookaside buffer misses on all CPUs for one second. Syntax: `perf stat` runs a command and reports performance counters; `-e` selects an event; `-a` measures all CPUs; `sleep 1` is the measured workload. Privileges: typically requires root or a suitable perf event permission setting. Expected output: a counter value and the label `dtlb_load_misses.walk_completed`. On CPUs that do not support this event, perf reports that the event is not supported. Security implication: a high walk rate can hurt performance and may indicate a workload with poor memory locality. Treat this as a tuning tool, not a security sensor.

### 4.3 A C Demo of a Page Fault on First Touch

This program allocates memory and writes one byte. The first write triggers a minor page fault because the virtual mapping exists but no physical frame is assigned yet.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    char *buffer = malloc(4096);
    if (buffer == NULL) {
        return 1;
    }
    printf("allocated at %p, now touching one byte\n", (void *)buffer);
    buffer[0] = 1;
    printf("value after touch: %d\n", buffer[0]);
    free(buffer);
    return 0;
}
```

Compile and run with gcc.

```bash
gcc -Wall -Wextra -O0 -o page_touch page_touch.c
./page_touch
```

Purpose: demonstrate lazy allocation. Expected output: the allocated address, a message, and the value 1. Common errors: none if malloc succeeds. Security implication: allocation alone does not commit physical memory, which is the basis of overcommit and also affects how memory exhaustion attacks behave.

Compile safely:

```bash
gcc -Wall -Wextra -O2 -fstack-protector-strong -D_FORTIFY_SOURCE=2 -Wl,-z,relro,-z,now -o page_touch page_touch.c
```

### 4.4 Verifying the Page Size in Use

```bash
getconf PAGESIZE
```

Purpose: report the page size used for translations. Expected output: usually 4096. Security implication: permission granularity equals the page size, so small pages give finer protection but larger tables.

## 5. Advanced Topics

### 5.1 Page Table Isolation

Some kernels remove most kernel mappings from user page tables to defend against speculation side channels. Separate page tables for user and kernel mean a context switch on every system call, which costs performance. This design is a direct response to attacks that read kernel memory through speculative execution.

### 5.2 Memory Protection Keys for Userspace

Protection keys add a small set of permission bits stored in the page table entry but controlled by a user register. A program can change access rights for a group of pages without a system call. This allows fine-grained in-process isolation, for example protecting a secret key from the rest of the program. Intel and AMD implement similar features with different names.

### 5.3 Nested Page Tables in Virtual Machines

A virtual machine monitor maintains nested page tables that map guest physical addresses to host physical addresses. The hardware combines guest and nested translations. A flaw here can let a guest escape to the host. Hypervisors treat nested page table code as security critical.

### 5.4 Formal Verification of Page Table Code

Because page tables are the root of memory security, researchers have formally verified small kernels and hypervisors to prove that page table updates preserve isolation. These projects show that correct page table management is possible but requires careful design. See [[Memory-Protection-Research]].

### 5.5 Common Mistakes

- Forgetting to flush the translation lookaside buffer after changing a permission.
- Assuming a page table entry is present just because a mapping exists in a VMA.
- Confusing a virtual address with a physical frame number.
- Ignoring the effect of huge pages on permission granularity.


## 5.6 Extended Study Notes

### Context and Importance
Page tables is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. They map virtual pages to physical frames and store the permission bits the MMU enforces. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Page tables, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
A page table entry contains a frame number plus bits for present, read or write, user or supervisor, execute disable, and status. Hierarchical tables keep memory use reasonable by allocating only the levels that are needed. On x86-64 four levels cover 48-bit virtual addresses with 4096-byte pages. An access walks the levels until it reaches the final entry, and the translation lookaside buffer caches the result.

Every protection in this chapter reduces to a bit in a page table entry; see [[NX-Bit]] and [[User-and-Supervisor-Permissions]]. An attacker who can write page tables can disable all of them. The kernel must flush cached translations after changing an entry. Huge pages reduce walk overhead but apply one permission to a larger region; see [[Paging-and-Memory-Mapping]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
grep -E 'pgpgin|pgpgout' /proc/vmstat | head && getconf PAGESIZE
```

These commands show paging counters and the system page size. A small C program that touches a freshly allocated page demonstrates a minor page fault. Use `perf stat` with a translation lookaside buffer event where the CPU supports it.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Confusing a virtual address with a frame number.
- Forgetting the translation lookaside buffer flush after a permission change.
- Assuming a mapping in a VMA means the page is present.
- Ignoring the effect of huge pages on permission granularity.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A permission change does not take effect immediately. Check that the page table entry was updated and that the appropriate invalidation was performed. A stale cached translation explains the behaviour; see [[MMU]]. Confirm with a controlled test rather than assuming a hardware fault.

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
1. What problem does Page tables solve, and which step of an attack does it block?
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
See [[MMU]], [[Virtual-Memory-OS]], [[NX-Bit]], and [[Paging-and-Memory-Mapping]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.

## Summary

Page tables map virtual pages to physical frames and store the permission bits that enforce memory protection. Hierarchical tables keep memory use reasonable, and the translation lookaside buffer keeps translation fast. Every protection in this chapter, from no-execute to kernel isolation, is encoded in a page table entry. You can observe paging through `/proc/vmstat`, `perf stat`, and a first-touch C demo. The next note explains the broader paging and mapping mechanisms built on these tables.

## References

- [Intel 64 and IA-32 Architectures Software Developer's Manual, Volume 3A: System Programming Guide](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel Corporation. Accessed 2026-11-25.
- [ARM Architecture Reference Manual, ARMv8-A](https://developer.arm.com/documentation/ddi0487/latest) — Arm Limited. Accessed 2026-11-25.
- [Linux kernel documentation: Memory Management](https://www.kernel.org/doc/html/latest/core-api/mm-api.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [perf: Linux profiling with performance counters](https://perf.wiki.kernel.org/index.php/Main_Page) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
