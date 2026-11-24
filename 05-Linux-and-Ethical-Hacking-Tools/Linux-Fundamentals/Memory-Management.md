---
title: Memory Management
aliases:
  - Linux memory management
  - heap and stack
tags:
  - linux
  - memory
  - internals
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Management

> [!info]+ Key idea
>
> Linux gives each process a private virtual address space and maps it to physical memory through page tables. Programs request memory with brk and mmap, while the kernel handles page faults, allocation, swapping, and protection.

## What memory management must do

A program needs memory for its instructions, its data, its stack, and its heap. The operating system must give each process the illusion of a large, private, contiguous address space while physically sharing limited RAM among many processes. It must also protect one process from another and protect the kernel from user programs.

Linux solves this with virtual memory, paging, and demand allocation. Each process sees addresses that are translated by hardware into physical locations. Most of the address space is unused at any moment, so the kernel allocates physical pages only when a program actually touches them. See [[Virtual-Memory]] and [[Paging]] for the deeper mechanisms.

## The layout of a process address space

A typical process address space contains several regions, visible in `/proc/PID/maps`.

- The text region holds program instructions and is mapped read-only and executable.
- The data region holds initialised global variables.
- The BSS region holds uninitialised global variables and is zero-filled by the kernel.
- The heap grows upward as a program requests memory and is managed with `brk` and `mmap`.
- Shared library regions map the code and data of libraries used by the program.
- The stack grows downward and holds function-local variables and call frames.
- Kernel space occupies the upper portion of the address space and is inaccessible to user code.

The direction of growth is a convention; the regions are separated by unmapped gaps that make certain bugs easier to detect.

```bash
# Show the address space of the current shell
cat /proc/self/maps | head -n 20

# Show memory accounting for the current shell
grep -E '^(VmSize|VmRSS|VmData|VmStk|VmSwap)' /proc/self/status

# Show system-wide memory totals and usage
head -n 6 /proc/meminfo
free -h
```

`cat /proc/self/maps` lists each region with its address range, permissions, offset, and backing file or anonymous label. The fields in `/proc/self/status` report virtual size, resident set size, data and stack sizes, and swapped memory. `/proc/meminfo` and `free -h` report system-wide memory. These are read-only observations.

> [!warning]+ Illustrative output
>
> Addresses and sizes change on every run because of address-space randomisation. Record your own lab output; do not invent addresses.

## The system calls that allocate memory

The primary calls on x86-64 are:

- `brk` (12) moves the program break, the end of the heap. Extending it makes more heap available; the kernel maps zero-filled pages lazily.
- `mmap` (9) maps a region of virtual memory, either anonymous or backed by a file, at a chosen or kernel-selected address.
- `mprotect` (10) changes the permissions of a mapped region, for example to make it executable or read-only.
- `munmap` (11) removes a mapping.
- `mremap` (25) resizes or moves a mapping.

On 32-bit x86, `mmap2` is number 192 and `brk` is 45. On ARM64, `mmap` is 222, `brk` is reserved at 214 but the architecture does not implement it, so allocators use `mmap` instead, `mprotect` is 226, and `munmap` is 215. See [[System-Calls]].

The C library's `malloc` uses these calls underneath. For small allocations it extends the heap with `brk`; for large allocations it usually creates a separate mapping with `mmap`. This is why a program may have many anonymous mappings rather than one continuous heap.

## A small C example

```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/mman.h>
#include <unistd.h>

int main(void) {
    long page = sysconf(_SC_PAGESIZE);
    printf("page size: %ld bytes\n", page);

    void *region = mmap(NULL, (size_t)page * 2,
                        PROT_READ | PROT_WRITE,
                        MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (region == MAP_FAILED) { perror("mmap"); return 1; }

    printf("mapped region at %p\n", region);
    sprintf(region, "lab data");

    if (mprotect(region, (size_t)page, PROT_READ) != 0) {
        perror("mprotect");
    }

    munmap(region, (size_t)page * 2);
    return 0;
}
```

`sysconf(_SC_PAGESIZE)` reports the system page size, commonly 4096 bytes on x86-64. `mmap` creates two pages of anonymous private memory with read and write permission. Writing a short string into the region demonstrates that it is usable. `mprotect` changes the first page to read-only; note that making a region executable is a common step in exploit development and is restricted by security policies. `munmap` releases the mapping. Compile with `gcc mmap_demo.c -o mmap_demo`.

## Physical allocation and the buddy allocator

When a process touches a newly mapped page, a page fault occurs and the kernel assigns a physical page frame. The buddy allocator manages free physical pages in power-of-two blocks, which makes allocation and merging efficient. Small kernel objects use the slab allocator, which caches objects of common sizes to avoid repeated allocation and initialisation. These mechanisms operate below the user-visible calls but determine performance and memory fragmentation.

## Swapping and the out-of-memory killer

When physical memory becomes scarce, the kernel can write less-used pages to a swap area on disk, freeing RAM for active work. This is controlled by swappiness, a tunable value under `/proc/sys/vm/swappiness`. Swapping keeps systems responsive under moderate pressure but is slow because disk is far slower than RAM.

If pressure becomes severe and the kernel cannot reclaim enough memory, the out-of-memory killer selects a process to terminate. The choice is based on a score influenced by memory usage and an adjustable oom_score_adj value. Understanding this mechanism matters when a lab VM with several tools unexpectedly loses a process.

```bash
# Show swappiness and overcommit settings
cat /proc/sys/vm/swappiness
cat /proc/sys/vm/overcommit_memory

# Show a process's OOM score
cat /proc/$$/oom_score

# Show physical and swap usage
free -h
swapon --show 2>/dev/null || true
```

These commands are read-only. `swapon --show` lists configured swap areas if any exist.

## Security analysis

Memory management is central to security. Each mapping has permissions, and the kernel enforces them through page tables. Making a region both writable and executable is a strong indicator of exploit activity, because injected code needs both properties. Address-space layout randomisation shifts regions so an attacker cannot rely on fixed addresses. Stack canaries detect overwrite attempts, and non-executable stacks prevent code placed there from running.

Memory corruption bugs remain a leading source of vulnerabilities. A buffer overflow writes past the end of an allocation; a use-after-free accesses memory after it has been released; a double free corrupts allocator metadata. Kernel memory bugs are especially serious because they run with privilege. Defences include compiler hardening, allocator checks, and sandboxing.

## Advanced topics

Huge pages use larger page sizes to reduce translation overhead for big regions, which matters for databases and virtual machines. Transparent huge pages automate this for ordinary applications. Memory cgroups limit how much memory a group of processes may use, which containers rely on. The `madvise` call hints to the kernel how a region will be used, and `mlock` prevents pages from being swapped, which is useful for cryptographic keys but requires privilege. Tracing allocation with `perf` and heap-profiling tools reveals memory leaks and fragmentation.

## Common misconceptions

A common misconception is that a large virtual size means a process uses that much RAM; most of the address space may be unmapped or untouched. Another is that `malloc` always calls `brk`; large allocations commonly use `mmap`. A third is that swap is an extension of RAM with similar speed; it is far slower and only a safety valve.

## Related notes

See [[Virtual-Memory]], [[Paging]], [[Shared-Libraries]], [[Processes]], [[Kernel-Architecture]], and [[System-Calls]].

## Allocation on the heap and the role of malloc

Most programs obtain memory through `malloc` rather than calling `brk` or `mmap` directly. The allocator manages a heap region by tracking free and used blocks. For small requests it extends the heap with `brk` and carves blocks from it. For large requests it creates a separate mapping with `mmap`, which can be returned to the kernel with `munmap` when freed. This split explains why a program's memory map often contains many anonymous regions in addition to the main heap.

Allocation has a cost and a failure mode. A program that frees memory but retains a pointer has a use-after-free bug, and one that frees the same pointer twice corrupts allocator metadata. Both are serious vulnerability classes. Allocators add checks and canaries to detect some corruption, but correct program logic is the real defence.

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int n = 4;
    int *values = malloc((size_t)n * sizeof(*values));
    if (!values) return 1;
    for (int i = 0; i < n; i++) values[i] = i * i;
    for (int i = 0; i < n; i++) printf("%d ", values[i]);
    putchar('\n');
    free(values);
    values = NULL;
    return 0;
}
```

This small program allocates an array on the heap, fills it, prints it, and frees it. Setting the pointer to NULL after freeing is a simple habit that turns a later accidental use into a clear crash rather than silent corruption. Compile with `gcc malloc_demo.c -o malloc_demo`.

## Measuring memory use accurately

Several numbers describe memory use, and confusing them causes mistakes. Virtual size, `VmSize`, is the total address space reserved. Resident set size, `VmRSS`, is the physical pages currently mapped. Proportional set size, reported in `smaps`, divides shared pages among the processes using them. Swapped memory is `VmSwap`. A process may have a large virtual size but a small resident set because most regions are unmapped or untouched.

```bash
# Compare the common memory metrics for the current shell
grep -E '^(VmSize|VmRSS|VmData|VmStk|VmSwap)' /proc/self/status

# Show detailed per-mapping accounting
head -n 25 /proc/self/smaps 2>/dev/null

# Summarise system memory
free -h
cat /proc/meminfo | head -n 6
```

`smaps` shows fields such as Rss, Pss, and Shared_Clean for each mapping. Reading it alongside the summary fields makes the distinction concrete. These are read-only observations useful for diagnosing memory growth.

## The out-of-memory killer in practice

When the kernel cannot reclaim enough memory, it terminates a process to free pages. The choice uses an oom score influenced by memory use and an adjustable adjustment value. System administrators can protect critical services by lowering their adjustment, while a runaway process can be made a preferred target by raising it.

```bash
# Show the OOM score and adjustment for the current shell
cat /proc/$$/oom_score
cat /proc/$$/oom_score_adj 2>/dev/null

# Show the global overcommit policy
cat /proc/sys/vm/overcommit_memory
grep -E 'Committed_AS|CommitLimit' /proc/meminfo
```

`oom_score` is the computed likelihood of being killed; `oom_score_adj` is the administrative input. Reading them is safe. Changing the adjustment requires care because it changes which process the kernel sacrifices under pressure.

## Security analysis continued

Memory management is a central security surface. Permissions on mappings enforce isolation and non-executable data pages. Address-space randomisation makes exploitation harder by moving regions between runs. Stack canaries detect overwrite attempts, and control-flow protections limit what an attacker can do after corrupting a pointer.

Attackers look for pages that are both writable and executable, for fixed addresses they can rely on, and for allocator bugs that let them control memory layout. Defenders use compiler options, runtime protections, and monitoring of `/proc/PID/maps` for suspicious mappings. An anonymous executable region in a process that should not have one is a strong indicator of injected code.

## Summary and study path

Linux gives each process a virtual address space managed through `brk`, `mmap`, `mprotect`, and `munmap`, with physical pages allocated on demand. The allocator, page faults, swapping, and the out-of-memory killer complete the picture. Continue with [[Virtual-Memory]], [[Paging]], [[Shared-Libraries]], and [[System-Calls]].

## Mapping files and memory-mapped I/O

The `mmap` call can map a file into a process's address space, so reading and writing memory becomes reading and writing the file. The kernel fills pages from the file on first access and writes dirty pages back later, either when the program calls `msync`, when memory pressure forces reclaim, or when the mapping is unmapped. This is memory-mapped I/O, and it is used by databases, editors, and many runtimes because it avoids explicit read and write loops.

```c
#include <stdio.h>
#include <sys/mman.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <unistd.h>

int main(void) {
    const char *path = "/etc/hostname";
    int fd = open(path, O_RDONLY);
    if (fd < 0) return 1;
    struct stat st;
    if (fstat(fd, &st) != 0) { close(fd); return 1; }
    char *region = mmap(NULL, (size_t)st.st_size, PROT_READ, MAP_PRIVATE, fd, 0);
    if (region == MAP_FAILED) { close(fd); return 1; }
    fwrite(region, 1, (size_t)st.st_size, stdout);
    munmap(region, (size_t)st.st_size);
    close(fd);
    return 0;
}
```

This program maps a small file and writes its contents to standard output. `fstat` obtains the size, `mmap` creates a private read-only mapping, and `munmap` releases it. Compile with `gcc mmap_file.c -o mmap_file`. It demonstrates that no explicit `read` loop is needed; page faults bring the data in as it is accessed.

## Stack and heap growth

The stack holds function frames and local variables and grows toward lower addresses on most architectures. The heap grows toward higher addresses when `brk` extends the program break. Between them lies unused address space, which allows either to grow. A stack that grows too far meets a guard region and causes a stack overflow, reported as SIGSEGV. A heap that grows too far fails allocation or triggers the out-of-memory killer.

```bash
# Observe stack and heap related regions
grep -E '\[stack\]|\[heap\]' /proc/self/maps

# Show stack and data sizes
grep -E '^(VmStk|VmData)' /proc/self/status

# Show the stack size limit
ulimit -s
```

The map listing labels the stack and heap regions. `VmStk` and `VmData` report their sizes, and `ulimit -s` shows the maximum stack size. These checks are useful when diagnosing a crash caused by deep recursion or a large allocation.

## Memory leaks and growth

A memory leak occurs when a program allocates memory and loses the reference to it without freeing it. The process grows over time until allocation fails or the system kills it. Leaks are common in long-running services and are diagnosed by tracking resident memory over time. Tools such as Valgrind and AddressSanitizer detect leaks and invalid accesses during testing.

```bash
# Sample resident memory of a lab process over time
sleep 120 & lab_pid=$!
for i in 1 2 3; do
  grep VmRSS /proc/$lab_pid/status
  sleep 1
done
kill -TERM $lab_pid
```

The loop samples resident memory three times. For a stable process the value stays roughly constant; a growing value suggests allocation without release. This is a simple diagnostic that requires no special tooling.

## Summary continued

Programs obtain memory through the heap and through mappings created by `mmap`, while the kernel supplies physical pages on demand and reclaims them under pressure. Understanding the difference between virtual size and resident memory is essential for diagnosis. Continue with [[Virtual-Memory]], [[Paging]], [[Shared-Libraries]], and [[System-Calls]].

## References

- [mmap(2) — Linux manual page](https://man7.org/linux/man-pages/man2/mmap.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [brk(2) — Linux manual page](https://man7.org/linux/man-pages/man2/brk.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [mprotect(2) — Linux manual page](https://man7.org/linux/man-pages/man2/mprotect.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux Kernel Documentation: memory management](https://docs.kernel.org/mm/) — Linux kernel community, current. Accessed 2026-11-25.
- [malloc(3) — Linux manual page](https://man7.org/linux/man-pages/man3/malloc.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
