---
title: Paging
aliases:
  - Linux paging
  - page tables and page faults
tags:
  - linux
  - memory
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Paging

> [!info]+ Key idea
>
> Paging divides virtual and physical memory into fixed-size blocks called pages and frames. Page tables map one to the other, and page faults let the kernel allocate or load pages only when they are first used.

## What paging is

Paging is the mechanism that makes virtual memory practical. Both the process's virtual address space and physical RAM are divided into fixed-size blocks. A virtual block is called a page; a physical block is called a page frame. The memory management unit translates a virtual address into a physical one by looking up the page number in a page table, then adding the offset within the page.

Because pages are fixed size, allocation is simple and external fragmentation is avoided. The cost is internal fragmentation: a process that needs 5 KiB uses two 4 KiB pages, wasting part of the second. The common page size on x86-64 is 4096 bytes, though larger sizes are supported.

## Address translation step by step

A virtual address such as `0x7f3a2b1004` can be split into a page number and an offset. With 4096-byte pages, the low 12 bits are the offset and the remaining high bits are the virtual page number. The MMU walks the page table using the high bits as indices through several levels, reaching a page table entry that contains the physical frame number and permission bits.

```mermaid
flowchart TD
    A["Virtual address from CPU"]
    B["Split into virtual page number and offset"]
    C["Walk multilevel page table using page number"]
    D["Read page table entry with frame number and flags"]
    E["Combine frame number with offset"]
    F["Physical address sent to memory"]
    G["If entry missing or invalid raise page fault"]

    A --> B --> C --> D
    D -->|valid| E --> F
    D -->|not present| G
```

The diagram shows the fast path and the fault path. Most accesses hit a valid entry and complete in hardware. A missing entry causes a page fault, which transfers control to the kernel.

## Multilevel page tables

A flat page table for a 64-bit address space would be enormous, so x86-64 uses a hierarchy, commonly four levels. Each level indexes a table of 512 entries, and the top level is pointed to by a special register. The hierarchy saves space because unused regions need no tables at all. Larger pages skip a level, reducing the depth of the walk.

The translation lookaside buffer, abbreviated TLB, caches recent translations. A TLB hit avoids the walk entirely. If a process changes its page tables, the kernel must invalidate stale TLB entries, which is one reason context switches have a cost.

## Page table entry flags

Each entry carries more than a frame number. Important flags include present, read/write, user or supervisor, executable or no-execute, accessed, dirty, and copy-on-write markers. These flags are the hardware enforcement of memory protection. A user process cannot write to a supervisor page, and a page marked no-execute cannot be used as instructions.

The no-execute (NX) bit is the hardware basis for non-executable stacks and heaps. The user or supervisor bit is one of the mechanisms that keeps user code out of kernel memory, as described in [[Kernel-Space-and-User-Space]].

## Page fault handling

When the MMU cannot translate an address, it raises a page fault and the kernel examines the faulting address and access type.

- If the address is valid but the page is not present, the kernel allocates a frame and updates the table. For a file-backed page it reads data from disk; for an anonymous page it supplies zeros.
- If a copy-on-write page is written, the kernel makes a private copy and updates both entries.
- If the access violates permissions, the kernel sends SIGSEGV to the process.
- If the fault occurred in kernel mode on an invalid address, the kernel may panic, because that indicates a kernel bug.

Demand paging is the reason a program can map a large region quickly and only use part of it. It is also why memory access can be slow at first and faster afterwards.

## Observing paging

```bash
# Show page size and huge page support
getconf PAGESIZE
grep -i huge /proc/meminfo | head -n 6

# Show page faults and context switches for the current shell
grep -E '^(VmSize|VmRSS|VmPTE|VmPMD)' /proc/self/status

# Read minor and major fault counters for a process
ps -o pid,minflt,majflt,comm -p $$

# Show kernel paging statistics
grep -E 'pgpgin|pgpgout|pgfault|pgmajfault' /proc/vmstat
```

`getconf PAGESIZE` reports the page size. `/proc/meminfo` reports huge page settings. `VmPTE` and `VmPMD` in `/proc/self/status` show memory used by page tables themselves. The `minflt` and `majflt` columns of `ps` count minor faults, which need no disk I/O, and major faults, which do. `/proc/vmstat` gives system-wide counters. These are read-only observations.

> [!warning]+ Illustrative output
>
> Fault counters vary with workload and machine. Record real values from the lab and do not fabricate them.

## The system calls involved

Paging is managed mostly by the kernel, but programs influence it through calls such as `mmap` (9 on x86-64), `mprotect` (10), `munmap` (11), `madvise` (28), `mremap` (25), and `mlock` (151). On ARM64, `mmap` is 222, `mprotect` is 226, and `munmap` is 215. The `mmap` call creates mappings; the kernel decides when to allocate frames. See [[System-Calls]] and [[Memory-Management]].

## Security analysis

Paging enforces the memory protections that security depends on. A region that is read-only cannot be modified even by a bug in the program, and a region marked non-executable cannot host injected instructions. Attacks try to change page permissions or find pages that are both writable and executable. Kernel exploits may attempt to corrupt page table entries to gain access to kernel memory.

Defences build on these flags. Non-executable stacks and heaps, address-space layout randomisation, kernel page-table isolation, and supervisor-mode access prevention all rely on paging features. Conversely, an analyst can inspect `/proc/PID/maps` to look for suspicious mappings, such as anonymous executable regions, which are a common sign of injected code.

## Advanced topics

Huge pages use 2 MiB or 1 GiB entries to reduce page table depth and TLB misses, which benefits databases and virtual machines. Transparent huge pages automate this for ordinary applications. Page cache pages are file-backed and can be reclaimed under pressure by writing dirty data back to disk. NUMA systems have memory attached to particular CPUs, so page placement affects performance. The `userfaultfd` mechanism lets user space participate in fault handling, which checkpointing and live migration tools use.

## Common misconceptions

A common misconception is that a page fault always means an error; most are normal demand paging events. Another is that all pages are the same size; larger pages are supported. A third is that a process can see physical addresses; it sees only virtual addresses, and the translation is hidden by the MMU.

## Related notes

See [[Virtual-Memory]], [[Memory-Management]], [[Shared-Libraries]], [[Kernel-Space-and-User-Space]], and [[System-Calls]].

## Translation lookaside buffers in detail

Walking a four-level page table for every memory access would be far too slow, so the processor caches recent translations in the translation lookaside buffer. A TLB entry records a virtual page number, the corresponding physical frame, and permission bits. On a hit, translation completes without consulting memory. On a miss, the hardware walks the tables and may update the TLB. Because each core has its own TLB, moving a task to another core loses its cached translations, which is part of the cost of migration.

When the kernel changes a page table, it must invalidate stale TLB entries. The `invlpg` instruction invalidates one entry, while changing the page table base register effectively flushes many. These operations are why context switches and large unmaps have a cost. Huge pages reduce the number of translations needed for a large region, improving TLB hit rates significantly.

```bash
# Show page sizes supported by the system
getconf PAGESIZE
grep -i huge /proc/meminfo | head -n 8

# Show TLB-related performance events if perf is available
perf stat -e dTLB-loads,dTLB-load-misses /bin/ls /tmp >/dev/null 2>&1 || echo 'perf counters unavailable'
```

The `perf` line is illustrative and may fail in a virtual machine without access to hardware counters; the fallback handles that. When available, the counts show how often translations missed.

## Page cache and writeback

Not all physical pages belong to processes. The page cache holds file data that has been read from disk, so a second read of the same file is fast. Pages in the page cache are file-backed and can be shared among processes mapping the same file. When a program writes to a file-backed mapping, the page becomes dirty, and the kernel writes it back later. The `msync` call requests an immediate flush, while `sync` flushes all dirty data.

```bash
# Show page cache and dirty page statistics
grep -E 'Cached|Dirty|Writeback' /proc/meminfo

# Show per-process dirty and resident page information
grep -E '^(VmRSS|VmSize)' /proc/self/status
```

A large `Cached` value is normal and beneficial; it means memory is being used to speed up file access. Memory pressure causes the kernel to reclaim clean pages first, because they can be discarded without writing. Dirty pages must be written before reclaim, which is why a sudden burst of writeback can slow a system.

## Copy-on-write mechanics

After `fork`, parent and child share physical pages marked read-only in both page tables. A write to one triggers a protection fault. The kernel checks whether the page is legitimate and whether the mapping is marked copy-on-write. It allocates a new frame, copies the old contents, updates the writing process's entry to point to the new frame with write permission, and resumes the instruction. The other process keeps the original frame.

```bash
# Build a small program that demonstrates copy-on-write through fork
cat > cow_demo.c <<'EOF'
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>
int main(void) {
    int *shared = malloc(sizeof(int));
    *shared = 42;
    pid_t p = fork();
    if (p == 0) { *shared = 7; printf("child sees %d at %p\n", *shared, (void*)shared); _exit(0); }
    wait(NULL);
    printf("parent sees %d at %p\n", *shared, (void*)shared);
    free(shared);
    return 0;
}
EOF
gcc cow_demo.c -o cow_demo && ./cow_demo
rm -f cow_demo.c cow_demo
```

Both processes print the same virtual address but different values, which is the essence of copy-on-write: the address is unchanged, the physical mapping diverges. This is a compact and memorable demonstration.

## Security analysis continued

Paging enforces the memory protections on which security depends. A writable page can be made read-only with `mprotect`, and a data page can be marked non-executable. These flags are the basis of non-executable stacks and of read-only program code. Attacks try to find writable and executable pages or to change protections; defences include address randomisation, control-flow protection, and monitoring of process maps.

In an authorized lab, an analyst can inspect `/proc/PID/maps` for regions marked both writable and executable, which are unusual in normal programs. Legitimate just-in-time compilers do create such regions, so context matters. Record a baseline for a clean VM and compare after an exercise.

## Summary and study path

Paging divides memory into fixed-size pages and frames, maps them through multilevel page tables cached in the TLB, and uses faults to allocate pages lazily. Copy-on-write, the page cache, and huge pages are variations on the same mechanism. Continue with [[Virtual-Memory]], [[Memory-Management]], [[Kernel-Space-and-User-Space]], and [[System-Calls]].

## Page sizes and alignment

A page is the unit of translation and protection, so alignment matters. An address is page-aligned when its low bits are zero, and a region length that is a multiple of the page size maps cleanly. The `mmap` call accepts arbitrary addresses and lengths but aligns them internally; a program that inspects `/proc/self/maps` sees aligned boundaries. A page table entry covers a whole page, so permission changes affect at least a page at a time.

Large pages of 2 MiB and 1 GiB reduce the number of entries and TLB pressure. They require contiguous physical memory and aligned virtual addresses, which is why they are used for large, stable regions such as database buffers rather than small allocations. Transparent huge pages automate this for some workloads.

```bash
# Check alignment of a mapped region
python3 -c '
import mmap, os
p = os.sysconf("SC_PAGE_SIZE")
m = mmap.mmap(-1, p)
print("page size:", p, "allocation aligned:", (id(m) % p) == 0)
m.close()
'
```

The snippet allocates an anonymous mapping and checks alignment of the Python object address, which is illustrative rather than a direct mapping address. The page size value is the important part.

## Kernel page tables and process switching

Each process has its own page tables, rooted at a physical address stored in a control register. On a context switch the kernel loads the outgoing process's root, which changes the entire user view. Kernel mappings are present in every table, so kernel code and data keep their addresses across switches. The translation lookaside buffer entries from the previous process may still be present, which is why address-space identifiers are used to tag them and avoid unnecessary flushes.

```bash
# Observe the number of context switches over a short interval
grep '^ctxt' /proc/stat
sleep 2
grep '^ctxt' /proc/stat
```

The counter increases as tasks switch. A very high rate with little useful work suggests excessive preemption or I/O waiting. Reading it twice with a short gap gives a rate without special tools.

## Summary continued

Paging is the mechanism that turns virtual addresses into physical ones, with page tables, TLBs, faults, and page sizes shaping both correctness and performance. It is the hardware foundation of virtual memory and memory protection. Continue with [[Virtual-Memory]], [[Memory-Management]], [[Kernel-Space-and-User-Space]], and [[System-Calls]].

## Verification checklist

Confirm the page size, inspect page table accounting, count minor and major faults, and read cache statistics. These four observations cover most practical questions about paging behaviour.

```bash
getconf PAGESIZE
grep -E '^(VmPTE|VmRSS)' /proc/self/status
ps -o pid,minflt,majflt,comm -p $$
grep -E 'Cached|Dirty|pgfault|pgmajfault' /proc/meminfo /proc/vmstat 2>/dev/null | head -n 8
```

A common mistake is treating a page fault as an error; most are ordinary demand paging. Another is assuming that all pages are the same size. A third is ignoring the page cache when interpreting memory statistics, which makes a machine appear short of memory when it is simply caching files.

## Study path

Paging underpins virtual memory and memory protection. See [[Virtual-Memory]], [[Memory-Management]], [[Kernel-Space-and-User-Space]], and [[System-Calls]].

## Summary and further context

Paging is the mechanism that connects a process's private virtual addresses to real physical memory. Multilevel page tables keep the mapping compact for 64-bit address spaces, the translation lookaside buffer keeps common lookups fast, and page faults let the kernel allocate memory lazily or read file data on demand. Permissions stored in each page table entry are what make memory protection possible: a page can be read-only, non-executable, or accessible only to supervisor mode.

Three ideas are worth carrying forward. First, a page fault is often normal work rather than a failure. Second, physical pages are shared when several processes map the same file, which is why shared libraries cost less memory than their size suggests. Third, huge pages trade alignment constraints for fewer translations and better performance on large regions. Each of these ideas reappears in the memory, linking, and security notes that follow.

When you inspect a process in a lab, connect the numbers you see to this model. Resident size counts physical pages currently assigned, virtual size counts reserved address space, and page fault counters describe how often the kernel had to fill in a mapping. Understanding that chain turns a confusing set of statistics into a clear story about what a program is doing.

## References

- [mmap(2) — Linux manual page](https://man7.org/linux/man-pages/man2/mmap.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation: paging and mm](https://docs.kernel.org/mm/) — Linux kernel community, current. Accessed 2026-11-25.
- [Documentation/mm/hugetlbpage.rst](https://docs.kernel.org/mm/hugetlbpage.html) — Linux kernel community, current. Accessed 2026-11-25.
- [madvise(2) — Linux manual page](https://man7.org/linux/man-pages/man2/madvise.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Intel 64 and IA-32 Architectures Software Developer's Manuals](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel, current. Accessed 2026-11-25.
