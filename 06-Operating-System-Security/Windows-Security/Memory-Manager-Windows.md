---
title: Memory Manager on Windows
aliases:
  - Windows Memory Manager
tags:
  - operating-system-security
  - windows-security
  - memory
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Manager on Windows

> [!info]+ Key idea
> The Windows Memory Manager maps virtual addresses to physical memory through page tables, enforces page protections such as no-execute, and manages working sets, section objects and the page file.

## 1. Fundamentals

The Memory Manager is the Executive component that implements virtual memory. Virtual memory gives each process the illusion of a large, private, contiguous address space. In reality the operating system and processor map virtual pages to physical frames on demand, and pages that are not in physical memory may be stored on disk in a page file.

On a 64-bit Windows system a user process sees a very large address space, split into user mode and kernel mode regions. The processor's memory management unit translates virtual addresses using page tables. The Memory Manager builds and maintains those tables. Each process has its own set of user page tables, while the kernel region is shared across processes.

A page is a fixed-size block of memory, commonly 4 KiB on x86-64 systems. Larger pages of 2 MiB or 1 GiB can be used for large allocations to reduce translation overhead. Each page-table entry records a physical frame number and protection bits. Important bits include read or write, user or supervisor, and no-execute.

The Memory Manager tracks which pages a process currently needs in a structure called a working set. When a process touches a page that is not resident, a page fault occurs and the Memory Manager loads it. If physical memory is scarce, the Memory Manager trims working sets and writes modified pages to the page file.

> [!note]+ Private and shared memory
> A process has private committed memory that belongs only to it, and shared memory mapped from files or section objects that several processes can see. The distinction matters for both performance and security.

## 2. Technical Internals

Virtual address descriptors, often shortened to VADs, describe the regions of a process address space. Each VAD records a start address, an end address, protection flags and whether the region is private or mapped from a file. When a process calls VirtualAlloc, the Memory Manager creates a VAD and reserves or commits the range. When a process maps a file with CreateFileMapping, the VAD points to a section object.

A section object represents a memory-mapped file or a shared memory region. Executable images are mapped as section objects when a process starts. This is why the Windows loader does not need to copy the whole executable into memory. The same mechanism allows several processes to share a read-only copy of a library such as ntdll.dll.

The Memory Manager enforces protections through page-table bits. The no-execute bit, also called NX on AMD processors and XD on Intel processors, marks a page as non-executable. Data pages such as stacks and heaps should carry this bit. Attempting to execute code on such a page raises an access violation. Data Execution Prevention builds on this hardware feature; see [[DEP-ASLR-Windows]].

Address Space Layout Randomization is implemented partly by the Memory Manager. When a process image is mapped, the Memory Manager chooses a randomized base address from a set of possible positions. The same happens for heap and stack regions. This makes it harder for an attacker to predict addresses for return-oriented programming. See [[DEP-ASLR-Windows]] for the full mechanism.

Kernel memory comes from two main pools. The paged pool can be moved to disk under pressure, while the nonpaged pool must remain in physical memory. Drivers allocate from these pools. Pool corruption is a classic kernel exploit technique, which is why guarded allocations and pool integrity checks exist.

The Memory Manager also supports Address Windowing Extensions for processes that need more memory than their address space allows, and large pages for performance-sensitive applications. These are specialized features with security implications because they often require elevated privileges.

```mermaid
flowchart TD
    A["Process requests virtual memory"] --> B["Memory Manager creates VAD"]
    B --> C["VirtualAlloc or section mapping"]
    C --> D["Page tables map virtual to physical"]
    D --> E["Protection bits applied"]
    E --> F["NX bit blocks execution on data pages"]
    E --> G["User supervisor bit blocks user access"]
    D --> H["Page fault loads missing page"]
    H --> I["Working set updated"]
```

The diagram connects the allocator to enforcement. Protection bits are placed at the page-table level, so they are enforced by hardware on every access rather than by a software check in each application.

## 3. Security Analysis

The Memory Manager provides the foundation for process isolation. Because each process has its own page tables, one process cannot read another process's private memory through normal virtual addresses. The kernel region is shared but marked supervisor-only, so user code cannot read it directly.

The main weakness is that memory corruption bugs bypass logical access control. If a program writes beyond a buffer and overwrites a return address or function pointer, the processor will happily execute attacker-chosen code. Virtual memory does not prevent this because the write occurs on a page the program is allowed to write. Defences such as DEP, ASLR, stack canaries and Control-Flow Guard raise the cost; see [[DEP-ASLR-Windows]] and [[Control-Flow-Guard]].

A second weakness is information disclosure. Kernel addresses can be leaked through shared structures or through drivers that return uninitialized memory. ASLR is only useful while the randomization is secret. A leak that reveals the base address of a driver or of ntoskrnl.exe removes much of its value.

A third weakness is the shared kernel address space. A vulnerable driver can corrupt memory used by security agents. Virtualization-based security addresses part of this by isolating selected code and secrets in a separate region, described in [[Credential-Guard]].

Memory pressure creates a reliability dimension. A process that commits more memory than the system can back may be terminated. Administrators configure page-file size and commit limits. Attackers sometimes exhaust memory as a denial-of-service technique. Monitoring committed memory and working set size is part of [[Windows-Security-Monitoring]].

> [!warning]+ NX is not a complete defence
> A no-execute bit stops code execution on data pages. It does not stop an attacker from reusing existing executable code through return-oriented programming. Combine NX with ASLR and control-flow protections.

## 4. Practical Implementation

These read-only commands show the Memory Manager state that PowerShell can observe.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object TotalVisibleMemorySize, FreePhysicalMemory, TotalVirtualMemorySize, FreeVirtualMemory
```

Get-CimInstance queries Win32_OperatingSystem through Windows Management Instrumentation. The four properties report physical and virtual memory totals and free amounts in kilobytes. This is a safe overview of system-wide memory pressure.

```powershell
Get-Process -Id $PID | Select-Object Id, WorkingSet64, PrivateMemorySize64, VirtualMemorySize64
```

Get-Process selects the current process by its identifier. Select-Object prints the working set, private committed memory and virtual memory size in bytes. These values correspond to concepts maintained by the Memory Manager for this process.

```powershell
Get-Counter '\Memory\Available Mbytes' -SampleInterval 1 -MaxSamples 3
```

Get-Counter reads a performance counter. The quoted path names the Available Mbytes counter in the Memory object. SampleInterval sets one second between samples and MaxSamples limits the run to three readings. The output is a small set of samples. This is read-only and useful for a quick trend check.

```powershell
Get-Command Get-Counter -Syntax
```

Get-Command prints the syntax of Get-Counter. Use it to confirm parameter names before building longer monitoring scripts.

```powershell
$os = Get-CimInstance Win32_OperatingSystem
[math]::Round($os.FreePhysicalMemory / $os.TotalVisibleMemorySize, 3)
```

The first line stores operating system facts. The second line divides free by total memory and rounds to three decimal places. This produces a simple free-memory ratio. No state is changed.

```powershell
Get-CimInstance Win32_PageFileUsage | Select-Object Name, AllocatedBaseSize, CurrentUsage, PeakUsage
```

Get-CimInstance queries Win32_PageFileUsage, which reports configured page files. Select-Object prints the path, allocated size and current and peak usage in megabytes. This connects the page-file concept to observable state.

> [!note]+ Illustrative values
> Memory numbers differ on every machine. Report them as observations, not as expected constants. Never treat a single sample as evidence of a memory leak.

## 5. Advanced Topics

Analysts inspect VADs and page tables with kernel debuggers or with Sysinternals tools. VAD enumeration reveals mapped executable images and hidden injected regions. A region that is committed as read-write-execute and has no corresponding file is a common sign of shellcode. This technique is used in memory forensics, covered by path text at `09-Digital-Forensics/`.

The Memory Manager participates in exploit mitigation in ways that are easy to overlook. Kernel Address Space Layout Randomization randomizes driver load addresses at boot. Randomization quality depends on entropy sources available early in boot. Research has examined whether repeated boots produce distinct layouts and whether leaks in one process reveal the layout of another.

Control-Flow Guard depends on a table of valid indirect call targets generated at compile time and enforced at run time. The Memory Manager maps these tables and protects them. Hardware-enforced stack protection uses a second shadow stack, which requires Memory Manager support for the protected allocations. See [[Control-Flow-Guard]].

Another advanced topic is memory compression. Modern Windows can compress inactive pages in memory instead of writing them immediately to disk. This improves responsiveness but changes how analysts interpret memory pressure and page-file usage. It also affects forensic acquisition because data may exist in compressed form.

For defenders, the practical recommendation is to collect memory-related telemetry only where it answers a question. Counters for committed memory, page-file usage and working sets help diagnose denial of service and leaks. They rarely detect a targeted intrusion on their own. Combine them with process and event data described in [[Windows-Security-Monitoring]].

## Summary

The Memory Manager maps virtual addresses to physical memory, tracks regions with virtual address descriptors, enforces protection bits through page tables, and manages working sets and page files. Its protections are hardware-enforced but do not stop memory-corruption bugs that operate within permitted pages.

## Cross-Links

- [[Kernel-Mode-and-User-Mode-Windows]] explains supervisor-only mappings.
- [[DEP-ASLR-Windows]] builds on no-execute and layout randomization.
- [[Control-Flow-Guard]] covers advanced control-flow defences.
- Memory forensics: `09-Digital-Forensics/` as path text.

## References

- [Memory Manager](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/memory-manager) — Microsoft. 2026. Accessed 2026-11-25.
- [Virtual memory in Windows](https://learn.microsoft.com/en-us/windows/win32/memory/virtual-memory) — Microsoft. 2026. Accessed 2026-11-25.
- [Data Execution Prevention](https://learn.microsoft.com/en-us/windows/win32/memory/data-execution-prevention) — Microsoft. 2026. Accessed 2026-11-25.
- [Address Space Layout Randomization](https://learn.microsoft.com/en-us/security-portal/address-space-layout-randomization) — Microsoft. 2026. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. 2020. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. 2026. Accessed 2026-11-25.
