---
title: Virtual Memory
aliases:
  - virtual memory explained
  - address spaces
tags:
  - linux
  - memory
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Virtual Memory

> [!info]+ Key idea
>
> Virtual memory gives every process a private address space that the hardware translates to physical memory. It enables isolation, demand loading, sharing of libraries, and use of disk as an overflow, all managed by page tables and page faults.

## The problem virtual memory solves

If programs used physical addresses directly, they would collide: two programs could want the same location, and a program could read another's data or the kernel's memory. Physical memory is also limited and fragmented. Virtual memory solves these problems by giving each process a set of addresses that exist only in that process's view. The memory management unit, abbreviated MMU, translates those virtual addresses to physical ones on each access.

Three benefits follow. Isolation is enforced because each process's page tables map only its own memory. Efficiency improves because unused virtual pages need no physical memory. Flexibility improves because the same virtual layout can be presented on machines with different amounts of RAM.

## Address translation in outline

A virtual address is split into a virtual page number and an offset within the page. The MMU looks up the virtual page number in a page table to find the physical page frame, then appends the offset. A translation lookaside buffer, abbreviated TLB, caches recent translations so that most accesses avoid a full table walk.

On x86-64 with the common four-level page tables, addresses use 4096-byte pages and 48 significant bits. The kernel and user halves of the address space are distinguished by the high bits. Larger page sizes of 2 MiB and 1 GiB are supported for big mappings. Other architectures use different page sizes and table depths; for example, ARM64 commonly uses 4096-byte pages with 39 or 48 address bits depending on configuration.

```bash
# Confirm page size and address layout
getconf PAGESIZE
getconf LONG_BIT

# Inspect a process's virtual regions
cat /proc/self/maps | head -n 12

# Show virtual versus resident memory for the current shell
grep -E '^(VmSize|VmRSS|VmPeak)' /proc/self/status
```

`getconf PAGESIZE` reports the system page size, typically 4096. `getconf LONG_BIT` reports 64 on a 64-bit system. `/proc/self/maps` lists virtual regions and their sizes. Comparing `VmSize` with `VmRSS` shows that virtual size is usually much larger than resident memory, because much of the address space is unmapped or unused.

## Demand paging and page faults

A mapping created by `mmap` does not immediately consume physical memory. When a program first reads or writes a page, the MMU finds no translation and raises a page fault. The kernel then decides what to do.

- If the access is valid to an anonymous region, the kernel maps a zero-filled physical page.
- If it is valid to a file-backed region, the kernel reads the page from the file.
- If the page was swapped out, the kernel reads it back from swap.
- If the access is invalid, the kernel sends SIGSEGV to the process, which usually terminates it.

This lazy approach is called demand paging. It makes process creation fast, because `fork` can share pages with copy-on-write, and it lets programs reserve large virtual regions without paying for them until used. See [[Paging]] for the deeper treatment.

## Copy-on-write and fork

When `fork` creates a child, the kernel does not copy the parent's memory. Instead both processes map the same physical pages but mark them read-only. If either writes, a page fault occurs and the kernel makes a private copy for the writer. This is copy-on-write, and it makes `fork` cheap while preserving isolation. It is why the separation between `fork` and `execve` in [[Processes]] is practical.

## Shared libraries and file-backed mappings

A shared library is mapped into the address space of each process that uses it. Its read-only code pages can be shared physically among all those processes, saving memory, while writable data pages use copy-on-write. The dynamic loader maps libraries after the kernel loads the executable. See [[Shared-Libraries]] and [[Dynamic-Linking]].

File-backed mappings also allow a program to treat a file as memory: `mmap` on a file descriptor maps its contents, and changes can be written back. This is how some databases and editors work efficiently.

## Overcommitment

Linux normally allows a process to reserve more virtual memory than is physically available, a behaviour called overcommitment. The assumption is that programs rarely touch every page they reserve. The `overcommit_memory` setting under `/proc/sys/vm/` controls the policy, and `overcommit_ratio` tunes a stricter mode. Overcommitment improves efficiency but means that a program may be killed when it actually uses more memory than the system can supply.

```bash
# Show overcommit policy and related tunables
cat /proc/sys/vm/overcommit_memory
cat /proc/sys/vm/overcommit_ratio

# Show current commit charge versus limit
grep -E 'Committed_AS|CommitLimit' /proc/meminfo

# Show swap information
cat /proc/swaps
```

These are read-only checks. A high `Committed_AS` relative to `CommitLimit` indicates that the system has promised more memory than it strictly has.

## Security analysis

Virtual memory provides the isolation that makes a multi-user system safe. A compromised process cannot read another process's private pages because its page tables do not map them. The kernel enforces permissions at the page level: code regions can be non-writable, data regions non-executable, and kernel memory inaccessible from user mode. These protections underpin the boundary described in [[Kernel-Space-and-User-Space]].

Attacks target weaknesses in this model. Speculative-execution attacks exploited CPU behaviour to observe data across boundaries; mitigations include kernel page-table isolation and microcode updates. Exploit payloads look for pages that are both writable and executable or attempt to overwrite return addresses on the stack. Defences include address-space layout randomisation, non-executable stacks, stack canaries, and control-flow protection.

## Advanced topics

Memory cgroups cap the memory available to a group of processes, which containers use to prevent one workload from starving others. Huge pages reduce TLB pressure for large regions. The `madvise` call lets a program tell the kernel its access pattern, and `userfaultfd` lets user space handle page faults, which checkpointing systems use. The `/proc/PID/pagemap` file reveals which virtual pages are resident, though access is restricted. Tracing page faults with `perf` reveals whether a workload is fault-heavy.

## Common misconceptions

A common misconception is that virtual memory is simply "using disk as RAM"; that is only the swapping aspect. Another is that a process's virtual size equals its memory use; most virtual space may be unused. A third is that shared libraries consume no memory; their writable pages still use physical pages per process.

## Related notes

See [[Memory-Management]], [[Paging]], [[Shared-Libraries]], [[Kernel-Space-and-User-Space]], [[Processes]], and [[System-Calls]].

## The process view of virtual memory in detail

It is worth building a complete picture of one process's address space. When a program starts, the kernel creates a memory descriptor and an initial set of virtual memory areas. The ELF loader maps the program's code at a read-only executable address, its initialised data at a writable address, and reserves a region for uninitialised data that is zero-filled on demand. The dynamic loader adds mappings for shared libraries, each with its own code and data areas. The allocator establishes a heap region and may create additional anonymous mappings for large allocations. Finally, a stack region is placed near the top of the user space, with a guard region below it.

None of these regions necessarily has physical memory behind it yet. The mappings describe permissions and backing objects, and physical pages arrive when a program touches them. This is why `VmSize` can be much larger than `VmRSS`, and why starting a process is fast.

```bash
# Walk through the regions of the current shell in order
cat /proc/self/maps | head -n 30

# Show the summary fields that describe the same address space
grep -E '^(VmSize|VmRSS|VmData|VmStk|VmPTE)' /proc/self/status

# Show the heap and stack labels specifically
grep -E '\[heap\]|\[stack\]' /proc/self/maps
```

Reading the map from top to bottom shows the layout. The permission string contains read, write, execute, and private or shared flags. The offset and device fields identify a backing file for file-backed regions, while anonymous regions show no file. The heap and stack labels make those regions easy to spot.

## Protection and the user-kernel split

The upper portion of each address space is reserved for the kernel. Those pages are marked supervisor-only, so a user-mode instruction cannot read or write them even though they appear in the map. This arrangement lets the kernel use the current process's page tables while servicing a system call, avoiding an expensive table switch. When the processor returns to user mode, the same tables still map the kernel region, but hardware prevents access.

Reflection of this design appears in several security mechanisms. Kernel page-table isolation reduces the amount of kernel mapping present while user code runs, trading some performance for resistance to side-channel attacks. Supervisor Mode Access Prevention prevents the kernel from accidentally using user pointers, closing a class of exploitation techniques. Address randomisation shifts both user and kernel regions between boots and between processes.

## Demand paging and the cost of first access

A virtual region becomes physical through a page fault. The first touch of a zero-filled anonymous page requires the kernel to find a free frame and install a mapping. The first touch of a file-backed page requires reading from storage or finding the page in the page cache. These operations are much slower than a memory access that hits the TLB and a resident page, which is why first-touch latency can be visible in performance measurements.

The kernel tries to reduce this cost with readahead, reading neighbouring pages when a sequential access pattern is detected. Programs can provide hints with `madvise`, declaring whether access will be sequential, random, or will not be needed again. Databases and large-data applications use these hints deliberately.

```bash
# Show page fault counters before and after touching memory
python3 -c '
import os
pid = os.getpid()
def faults():
    for line in open(f"/proc/{pid}/stat"):
        f = line.split()
        return int(f[9]), int(f[11])
print("before:", faults())
data = bytearray(16 * 1024 * 1024)
for i in range(0, len(data), 4096):
    data[i] = 1
print("after: ", faults())
'
```

The script allocates a byte array and writes one byte per page to force faults. The minor fault count should rise sharply. This is a concrete demonstration that virtual memory is allocated lazily.

## Overcommitment and its consequences

Linux normally allows a process to reserve more virtual memory than the system could supply. This works because programs rarely touch everything they reserve. The `overcommit_memory` setting controls the policy: heuristic mode makes a judgement, always mode permits all reservations, and strict mode refuses reservations that exceed available memory plus swap. Strict mode is safer for systems that cannot tolerate sudden termination but can cause allocations to fail earlier than expected.

```bash
cat /proc/sys/vm/overcommit_memory
cat /proc/sys/vm/overcommit_ratio
grep -E 'MemTotal|CommitLimit|Committed_AS' /proc/meminfo
```

`CommitLimit` is the amount the kernel considers available under strict accounting and `Committed_AS` is what has been promised. When the latter approaches the former, a memory-hungry process may trigger the out-of-memory killer. Understanding this helps diagnose unexpected process termination under load.

## Security analysis continued

Virtual memory provides the hardware-backed isolation that makes multi-user computing safe. A compromised process cannot read another process's private pages because its page tables do not map them. File-backed mappings carry permissions from the underlying file, so mapping a file read-only cannot be used to write it. Kernel pages are inaccessible from user mode. These are strong guarantees, but they depend on correct page table management.

Attacks focus on breaking these guarantees. Kernel exploits try to install a page table entry that maps kernel memory into user space or marks a page executable. Rowhammer-style hardware attacks exploit electrical interference between memory cells to flip bits in adjacent pages. Side-channel attacks infer data from timing and shared hardware state. Defences include kernel address randomisation, page-table isolation, memory encryption on some platforms, and careful restriction of interfaces that expose physical memory.

## Summary and study path

Virtual memory gives each process a private address space backed by page tables and physical pages allocated on demand. Isolation, sharing of libraries, swapping, and overcommitment all follow from this design. Continue with [[Memory-Management]], [[Paging]], [[Kernel-Space-and-User-Space]], and [[Shared-Libraries]].

## Virtual memory in containers and virtual machines

Containers and virtual machines both rely on virtual memory but in different ways. A container shares the host kernel, so every container process uses the host's page tables and physical memory, with namespaces shaping what the process can see and control groups limiting what it can consume. A virtual machine runs a guest kernel that maintains its own page tables, translating guest virtual addresses to guest physical addresses, while the hypervisor translates those to host physical addresses. This second layer of translation has a cost, which hardware virtualisation features reduce.

```bash
# Observe the memory view inside a lab VM or container
cat /proc/self/cgroup
grep -E '^(VmSize|VmRSS)' /proc/self/status

# Show whether this is a virtualised guest
systemd-detect-virt 2>/dev/null || true
```

`systemd-detect-virt` reports the virtualisation technology if present. The cgroup and status files show the memory view and limits. Understanding which layer you are in prevents misinterpretation of memory numbers on a nested system.

## Swapping and memory pressure

When physical memory is scarce, the kernel chooses pages to write to swap. Anonymous pages are candidates; file-backed clean pages can simply be dropped because they can be read again. The choice uses a reclaim algorithm that approximates recent use. Swapping keeps more processes alive but is slow because even a solid-state device is far slower than RAM. A system that swaps heavily is usually struggling.

```bash
# Show swap configuration and current use
swapon --show 2>/dev/null || true
cat /proc/swaps
sysctl vm.swappiness
```

`swapon --show` and `/proc/swaps` list swap areas. `vm.swappiness` expresses how eagerly the kernel swaps, with lower values preferring to drop file-backed pages. These are read-only checks useful when a machine feels slow.

## Summary continued

Virtual memory underpins isolation, efficient sharing, and graceful handling of memory pressure. It also shapes how containers and virtual machines behave. Continue with [[Memory-Management]], [[Paging]], [[Kernel-Space-and-User-Space]], and [[Shared-Libraries]].

## Verification checklist

Compare the virtual and resident sizes of a process, then inspect its mappings to see where the address space is actually backed. Sample page faults to confirm that allocation is lazy, and read the overcommit values to understand system-wide behaviour.

```bash
grep -E '^(VmSize|VmRSS|VmPTE)' /proc/self/status
cat /proc/self/maps | head -n 12
grep -E 'Committed_AS|CommitLimit' /proc/meminfo
cat /proc/sys/vm/overcommit_memory
```

A common mistake is treating virtual size as memory use. Another is assuming that a mapping consumes physical memory immediately; pages arrive on first touch. A third is ignoring overcommitment when diagnosing an unexpected process termination.

## Study path

See [[Memory-Management]], [[Paging]], [[Kernel-Space-and-User-Space]], and [[Shared-Libraries]] for the mechanisms that build on virtual memory.

## References

- [mmap(2) — Linux manual page](https://man7.org/linux/man-pages/man2/mmap.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation: memory management](https://docs.kernel.org/mm/) — Linux kernel community, current. Accessed 2026-11-25.
- [Documentation/vm/overcommit-accounting](https://docs.kernel.org/vm/overcommit-accounting.html) — Linux kernel community, current. Accessed 2026-11-25.
- [getconf(1) — Linux manual page](https://man7.org/linux/man-pages/man1/getconf.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [The Linux Programming Interface](https://man7.org/tlpi/) — Michael Kerrisk, current. Accessed 2026-11-25.
