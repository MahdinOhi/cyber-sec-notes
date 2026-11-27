---
title: Virtual Memory
aliases:
  - Virtual Memory Management
  - Virtual Address Spaces
tags:
  - digital-forensics
  - memory-forensics
  - architecture
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Architecture
difficulty: intermediate
---

# Virtual Memory

> [!info]+ Key idea
>
> Virtual memory gives every process a private address space and translates its addresses into physical memory through page tables. This design creates isolation and the illusion of abundant memory, and it is the main reason a forensic tool must reconstruct address translation to interpret a process.

Every running program behaves as if it owns the machine's memory. It uses addresses that appear to start at zero and may grow into the trillions on a 64-bit system. In reality, the program shares physical RAM with many other processes, and its addresses are translated on each access. Virtual memory is the mechanism that makes this possible. For a forensic examiner, it is both a gift and a puzzle: it isolates processes so artifacts can be attributed, and it hides the mapping that tools must rebuild. This note explains the design, the translation process, paging, and the forensic consequences. It connects to [[Physical-Memory]], [[Process-Address-Spaces]], [[Memory-Pages]], and [[Page-Tables]].

## 1. Fundamentals: What Virtual Memory Is and Why It Exists

### 1.1 A working definition

Virtual memory is a memory management technique that separates the addresses a program uses, called virtual addresses, from the addresses the hardware uses, called physical addresses. The operating system and the memory management unit (MMU) work together to map one to the other. Each process receives its own set of mappings, so the same virtual address in two processes can refer to two different physical locations.

The technique has a simple goal: make each program believe it has a large, contiguous, private block of memory. Behind the scenes, the operating system places pieces of that block wherever physical pages are free, moves some pieces to disk when memory is tight, and protects one process from another.

### 1.2 Why virtual memory was invented

Early computers ran one program at a time and used physical addresses directly. This was simple but wasteful and unsafe. A program could reach memory that belonged to the operating system or another program. Multitasking demanded isolation. Virtual memory provided it, along with several other benefits:

- Isolation: a process cannot read or write another process's memory unless the operating system allows it.
- Efficient use: physical memory is allocated in small blocks where needed, leaving no large contiguous requirement.
- Overcommitment: the operating system can promise more virtual memory than physical memory exists, relying on the fact that not all processes use all their space at once.
- Memory-mapped files: file contents can be mapped into a process's address space, so normal memory reads access file data.
- Protection: pages can be marked read-only, executable, or accessible only to privileged code.

Each benefit has a forensic consequence. Isolation helps attribute artifacts to a process. Paging means parts of a process may be on disk. Overcommitment means a large address range may have little physical memory behind it.

### 1.3 Virtual versus physical in plain terms

Think of a library with books stored on many shelves. A reader receives a catalog that lists book titles in perfect order, but the actual books are scattered. The catalog entry points to a shelf location. Two readers can have catalogs that point to different books. The catalog is the virtual address space, the shelf location is the physical address, and the librarian who translates is the MMU and operating system. A forensic examiner who wants a specific book needs both the catalog and the shelf map.

### 1.4 Core terminology

- A virtual address is an address used by a program.
- A physical address is an address used by the memory hardware.
- Translation is the conversion of a virtual address to a physical address.
- The memory management unit (MMU) is hardware that performs translation.
- A page is a fixed-size block of memory, commonly four kilobytes.
- A page table is a structure that holds mappings from virtual pages to physical pages.
- A page fault occurs when a program accesses a virtual page that is not currently in RAM.
- A translation lookaside buffer (TLB) is a small hardware cache of recent translations.
- A process address space is the full set of virtual addresses available to one process.

These terms are unpacked in [[Memory-Pages]] and [[Page-Tables]]. The operating-system-specific layouts are covered in [[Windows-Memory-Architecture]] and [[Linux-Memory-Architecture]].

> [!note]+ The translation cache is not in the dump
>
> A memory image contains page tables stored in RAM. It does not contain the processor's translation lookaside buffer. A tool must rebuild translations from the tables, which is why symbol accuracy matters so much.

## 2. Technical Internals: How Translation Works

### 2.1 The translation path

When a program reads a virtual address, the MMU looks for a recent translation in the TLB. If found, the physical address is produced immediately. If not, the MMU walks the page tables, a structured set of arrays held in memory. The final entry gives the physical page number. The low bits of the virtual address select a byte inside that page. The combination produces the physical address.

A page table walk can involve several levels. Modern 64-bit systems commonly use four or five levels, where each level indexes an array of entries and points to the next level. The top-level table is unique per process, and the operating system stores a pointer to it in the process's kernel structure. Volatility 3 uses this pointer through its translation layers to reconstruct a process view, as described in [[Volatility-Translation-Layers]].

### 2.2 Page table entries

Each entry in a page table records more than an address. Common flags include a present bit, a read/write bit, a user/supervisor bit, and a no-execute bit. The present bit says whether the page is in RAM. The read/write bit controls modification. The user/supervisor bit separates user code from privileged code. The no-execute bit marks a page as non-executable, a defense against code injection. Entries may also record whether a page was accessed or modified, which the operating system uses for paging decisions.

A forensic examiner should not hardcode entry layouts. Bits and field positions vary with architecture and operating system version. Trust the symbol data and document it. Claims about a specific flag at a specific bit position require a cited source for that exact build.

### 2.3 Demand paging and page faults

Virtual memory would be impractical if every promised page had to sit in RAM. Demand paging loads a page only when accessed. When a program touches a virtual page whose entry is not present, the processor raises a page fault. The operating system then decides what to do. If the page is valid but stored on disk, it reads the page into RAM, updates the entry, and resumes the program. If the address is invalid, the operating system delivers an error such as a segmentation fault or access violation.

For forensics, demand paging means a process's memory may be incomplete in a capture. Pages that were paged out live in a paging file or swap area on disk. A tool may show a region as present but filled with zeros or stale data where pages were not resident. An examiner who needs those pages must acquire the paging source separately and note the time difference.

### 2.4 Address space layout randomization

Address space layout randomization (ASLR) moves the base addresses of code, libraries, stack, and heap each time a process starts. It makes exploitation harder because an attacker cannot predict where code lives. For forensics, ASLR means the examiner cannot assume a fixed address for a structure. It also means a module's load address in one process will differ from another. Tools find modules through loader structures rather than fixed addresses. ASLR is a key reason hardcoded offsets fail across images.

### 2.5 Shared memory and memory-mapped files

Virtual memory supports sharing. Two processes can map the same physical pages into their address spaces. Shared libraries work this way: one copy of a library's code is in RAM, and many processes map it. Memory-mapped files let a process access file contents through memory reads. The file-backed pages can be flushed to disk to persist changes.

The forensic consequence is attribution. A page found in memory may belong to several processes. A string found inside a mapped file page may come from the file on disk, not from a process's private data. An examiner must decide whether a region is private or shared before attributing content. [[Shared-Libraries]] and [[Loaded-Modules]] develop this point.

### 2.6 User and kernel halves

Most operating systems split the virtual address space into a user half and a kernel half. User code runs with limited privileges and cannot access kernel addresses. The kernel runs with full privileges and occupies the upper portion of each process's address space, mapped in a way that is shared across processes. The exact split depends on architecture and build. On Windows, kernel structures are reachable through privileged pointers in process and thread objects. On Linux, the kernel portion is reached through the process descriptor. These layouts are described in the two architecture notes.

The following diagram shows the relationship between virtual and physical views and where the forensic capture fits.

```mermaid
flowchart TD
  A["Process A virtual addresses"] --> D["MMU and page tables"]
  B["Process B virtual addresses"] --> D
  C["Kernel virtual addresses"] --> D
  D --> E["Physical page frames in RAM"]
  E --> F["Raw memory capture"]
  F --> G["Tool rebuilds translations"]
  G --> H["Per-process reconstructed view"]
```

The diagram shows many virtual views converging on one physical pool. The capture sees the pool. The tool must rebuild each process view from page tables found in the pool. Any missing or corrupted page table limits what can be reconstructed.

## 3. Forensic Analysis: Consequences for Evidence

### 3.1 Observable evidence

In a memory image, the examiner observes page tables, process structures that point to them, and the pages themselves. Decoded correctly, these show which virtual regions a process used and which were resident. Observables include region start and end addresses, protection flags, and whether a region is backed by a file. A tool such as a module list plugin derives these from loader structures and page tables.

### 3.2 Artifact creation and storage

Virtual memory artifacts are created by the operating system to manage processes. Each process receives a top-level page table pointer stored in its kernel object. Loader structures record loaded modules and their base addresses. Region descriptors record protections and file backing. These structures live in kernel or process memory and are updated as the process runs. They are reliable sources because the operating system needs them for normal operation.

Attribution depends on following pointers correctly. A region found by scanning bytes without linking it to a process cannot be attributed. This is why a process-centric analysis is stronger than a raw string search. [[Process-Enumeration]] explains how tools find processes first and then read their address spaces.

### 3.3 Recovery methods and limitations

Recovery uses symbol-based decoding plus translation. If the top-level page table pointer is found and the symbol data matches the build, the tool can walk the tables and read pages. Two limitations dominate. First, pages not in RAM are absent. Second, structures may have been freed and reused. A freed process object may still contain plausible pointers to pages now owned by another process, which can produce misleading output. Cross-checks with creation times and module lists help detect this.

### 3.4 Supported and unsupported conclusions

An examiner can support statements about the virtual layout of a process at capture time, such as which modules were mapped and which regions were executable. The examiner cannot prove that a page was present earlier, cannot recover a page that was paged out without its disk source, and cannot assume a fixed address across systems because of ASLR. A claim that code at a given virtual address is malicious requires linking the address to a module or to an unbacked region, and checking what created it.

### 3.5 Alternative explanations

An executable unbacked region can be a just-in-time compiler, a packer, or injected code. A shared page can come from a normal library or from a malicious one loaded into many processes. A large private region can be a cache, a database mapping, or a hidden payload. Each pattern needs at least one benign explanation before a malicious conclusion. Reliability grows when multiple independent artifacts agree.

### 3.6 Correlation

Virtual memory findings should be checked against disk files and logs. A mapped module path can be verified against the file on disk and hashed. A memory-mapped file region can be compared with the file's content. Process creation times can be compared with log events. [[Memory-Timeline-Analysis]] and [[Memory-Disk-Correlation-Lab]] provide the methods. Cross-domain sources in `05-Linux-and-Ethical-Hacking-Tools/` and `06-Operating-System-Security/` supply supporting fundamentals.

## 4. Practical Implementation: Listing Regions and Testing a Translation

### 4.1 Objective and dependencies

The goal is to observe a live process's virtual memory regions on a Linux laboratory system, then confirm that a raw image contains the page table structures a tool would need. Commands are read-only. The image is a working copy from an authorized lab.

Listing a process's mapped regions:

```bash
pid=$$
cat /proc/$pid/maps | head -n 20
grep -E 'VmPeak|VmSize|VmRSS' /proc/$pid/status
```

The first lines print the shell's own process identifier and the first mapped regions from the kernel's map interface. Each line shows an address range, protections, an offset, a device, and a path. The second command prints peak virtual size, current virtual size, and resident set size. Expected output is a set of region lines and three size values. Interpretation: the difference between virtual size and resident size shows that not all declared memory is in RAM. A limitation is that `/proc` reflects the live kernel, not a captured image.

### 4.2 A Python region summary

This script parses a saved `maps` text file and counts regions by protection string. It uses standard library only and reads no private data in this example.

```python
from pathlib import Path
from collections import Counter

maps_file = Path("/lab/process.maps")
counts = Counter()
for line in maps_file.read_text(encoding="utf-8").splitlines():
    parts = line.split()
    if len(parts) >= 2:
        counts[parts[1]] += 1
for protection, number in counts.most_common():
    print(protection, number)
```

The script reads the saved map file, splits each line into fields, and counts the second field, which is the protection string such as `r-xp` for readable and executable private memory. Expected output is a list of protection strings with counts. Interpretation: many executable private regions may warrant closer review, but just-in-time compilers also produce them, so this is a screening step, not a finding. Validation label: `NOT_TESTED`.

### 4.3 Inspecting translation support in a Volatility run

The analysis side uses a documented plugin to show regions for a process in an image:

```bash
python -m volatility3 -f /lab/sample.mem windows.modules
python -m volatility3 -f /lab/sample.mem linux.pslist
```

The first plugin lists kernel modules on a Windows image and demonstrates that symbol-based decoding works. The second lists processes on a Linux image. Expected output is a table in each case. If translation fails, the tool reports an invalid layer or missing symbols. Interpretation: a successful run confirms the image can be decoded; it does not confirm that every page was resident. Evidence integrity is preserved because the tool reads the working copy only.

## 5. Advanced: Scale, Encryption, and Research

### 5.1 Large address spaces and scanning cost

A 64-bit address space is enormous, but a process uses only a small fraction. Tools therefore walk structured lists rather than scanning every possible address. Automation should record which regions were enumerated and which were skipped. For large images, scanning every page for signatures becomes expensive; targeted scans based on process and module lists are faster but can miss hidden objects. Balancing coverage and cost is an active practical decision.

### 5.2 Virtual memory and encryption

Encrypted processes and protected containers change the virtual view. A secure enclave or protected process may keep memory that the operating system cannot read, so a capture sees encrypted or missing pages. Memory encryption technologies can render captured pages unreadable without hardware keys. An examiner must state that content may be unreadable rather than absent.

### 5.3 Anti-forensic manipulation

An attacker with privileged access can alter page table entries, unmap regions, or hide modules from loader lists. A tool that trusts only loader lists will miss a hidden module. Comparing region protections from page tables with loader lists helps reveal manipulation. [[Code-Injection-Indicators]] and [[Kernel-Objects]] explain these checks. Manipulation of translation structures is harder to detect than manipulation of a single list, which is a research topic.

### 5.4 Research directions

Virtual memory behavior changes with new processor features such as larger pages, hardware keys, and nested paging in virtualization. Researchers publish updated symbol sets and translation techniques. An examiner should follow official project documentation and record the versions used. Claims about a new feature should be validated on a test system before they appear in a report.

## Summary

Virtual memory separates program addresses from physical memory through page tables and the MMU. It provides isolation, efficient allocation, overcommitment, and protection. For forensics it means that a raw capture shows physical pages while meaning lives in per-process virtual views that tools must reconstruct. Paging, address space layout randomization, and shared mappings all shape what can be recovered and attributed. The next notes examine individual pages and the page tables that connect the two worlds.

## References

- [Intel 64 and IA-32 Architectures Software Developer's Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel. Accessed 2026-11-27.
- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Linux man-pages: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-27.
