---
title: Memory Pages
aliases:
  - Page States
  - Page Frames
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

# Memory Pages

> [!info]+ Key idea
>
> Memory is managed in fixed-size blocks called pages. Page state explains whether data is in RAM, on disk, shared, or modified, which determines what a forensic capture can actually recover from a process.

An operating system does not track memory byte by byte. It divides physical and virtual memory into fixed-size blocks called pages, commonly four kilobytes. This choice simplifies allocation, protection, and movement between RAM and disk. For a forensic examiner, the page is the unit of recovery. A process may appear complete while some of its pages are absent from RAM, stored in a paging file, or shared with another process. Understanding page state prevents an examiner from treating missing content as erased or treating shared content as private.

This note explains page sizes, page states, page files, working sets, and the practical consequences for memory analysis. It connects to [[Virtual-Memory]], [[Page-Tables]], [[Process-Address-Spaces]], and the dump format notes.

## 1. Fundamentals: What a Page Is and Why It Exists

### 1.1 A working definition

A page is a fixed-size block of memory that the operating system treats as a unit. Virtual memory is divided into virtual pages, and physical memory is divided into page frames of the same size. Page tables map virtual pages to physical frames. When a program reads an address, the memory management unit finds the page and the offset inside it.

The most common page size is four kilobytes, meaning 4096 bytes. Many systems also support larger pages, often called huge pages, which reduce the number of mappings needed for large regions. The exact sizes depend on the processor architecture and operating system. An examiner should read page size from documentation for the target build rather than assume it.

### 1.2 Why pages exist

Pages solve several problems at once. They let the operating system allocate memory without finding large contiguous blocks. They allow protection to be applied to a whole block. They make it possible to move data between RAM and disk in consistent units. They also let processes share code efficiently by mapping the same physical page into multiple address spaces.

For forensics, pages explain three common surprises. First, a region may be declared but not backed by RAM. Second, identical bytes may appear in several processes because they share a page. Third, a page that a process freed may still hold old data until the operating system reuses it.

### 1.3 A simple analogy

Think of a warehouse that stores goods in standardized crates. Crates are easy to stack, move, and label. A catalog lists which crate holds each item. Some crates are on the floor, some are in storage off site, and some are shared by two departments. Moving one crate does not disturb the others. The crates are pages, the catalog is the page table, and the off-site storage is the paging file.

### 1.4 Core terminology

- A page frame is a physical block of RAM that can hold one page.
- A virtual page is a block of a process's address space.
- Resident means a page is currently in RAM.
- Paged out means a page has been moved to disk.
- A paging file or swap area is a file or partition that holds paged-out pages.
- A working set is the set of pages currently resident for a process.
- A page fault is an event raised when a page is not available as expected.
- A huge page is a larger page size used to reduce mapping overhead.

> [!note]+ Page file as evidence
>
> A paging file can hold pages that are absent from a memory capture. It is a separate evidence source with its own acquisition time. Correlate it with the memory image carefully and state the time difference.

## 2. Technical Internals: Page Sizes, States, and Lists

### 2.1 Page sizes and alignment

A four-kilobyte page means addresses are aligned to boundaries of 4096 bytes. The low twelve bits of an address select a byte inside the page, and the remaining bits identify the page. Larger page sizes use fewer low bits for the offset. Processors often support more than one page size at a time, and the operating system chooses based on region size and alignment.

A forensic tool must know the page size to interpret addresses and structures. If a tool assumes the wrong size, region boundaries and translations will be wrong. Symbol data and build documentation supply this information.

### 2.2 Page states in RAM

Operating systems classify pages by state. Common states include:

- Free, meaning the page holds no useful data.
- Active or in use, meaning a process is using it now.
- Standby, meaning the page was recently used and may be reused soon.
- Modified or dirty, meaning its content differs from the backing file and must be written before reuse.
- Shared, meaning several processes map the same physical page.
- Zeroed, meaning the page has been cleared for security.

Windows exposes lists such as standby, modified, and free through kernel structures. Linux uses a buddy allocator for free pages and maintains per-zone lists of active and inactive pages. These states matter because a page in a standby or modified list may still hold data from a process that no longer uses it. A capture can therefore contain remnants of past activity.

### 2.3 Demand paging and the paging file

When memory pressure rises, the operating system selects pages to move to disk. The choice is guided by recent use. Pages marked as clean can be discarded if a file backs them, because they can be reloaded. Modified pages must be written first. The paging file holds private pages that have no file backing.

On Windows the paging file is usually named `pagefile.sys` at the root of a volume. On Linux, swap may be a partition or a swap file, configured through the swap system. Hibernation files also hold memory images but serve a different purpose. All of these are non-volatile sources that extend what a volatile capture can recover, and all need separate acquisition and hashing.

### 2.4 Working sets and trimming

A working set is the collection of pages currently resident for a process. The operating system balances working sets so that active processes keep enough pages. When memory is tight, it trims working sets by moving pages to standby or modified lists. A process may continue running with fewer resident pages, taking page faults when it needs the rest.

For analysis, a trimmed working set means a region may be partially present. A tool may show a region with correct size and protection but with some pages missing or stale. An examiner should not describe a region as fully recovered unless every page was present.

### 2.5 Copy-on-write and sharing

Copy-on-write is a technique where several processes initially share the same physical page, marked read-only. If one process writes to it, the operating system creates a private copy for that process and updates the mapping. This saves memory for shared code and data such as library pages.

For forensics, a shared page found in one process may also belong to others. A string in a library page is not evidence about that process specifically. A private copy created by a write is attributable to the process that wrote it. Distinguishing these requires checking the mapping flags and whether a private copy exists.

The following diagram shows how a page moves between states and where the paging file fits. Each transition explains why content can be absent from a capture.

```mermaid
flowchart TD
  A["Free page"] --> B["Allocated to process"]
  B --> C["Active resident page"]
  C --> D["Modified dirty page"]
  C --> E["Standby page"]
  D --> F["Written to paging file"]
  F --> G["Page frame freed"]
  G --> A
  E --> A
  C --> H["Shared copy on write page"]
  H --> I["Private copy after write"]
  I --> C
```

The diagram shows that content can persist in standby or modified lists after a process releases a page. It also shows that paged-out content leaves RAM. An examiner should map each observed region to one of these states before claiming recovery.

## 3. Forensic Analysis: What Page Behavior Means for Evidence

### 3.1 Observable evidence

An examiner observes page sizes, region boundaries, resident pages, and protections. Tools report region addresses and whether pages are present. A page that is not present cannot be read from the image. A page in a standby list may contain old bytes that no longer belong to the listed process. Observations must state which pages were actually read.

### 3.2 Artifact creation and location

Pages are created when the operating system satisfies an allocation or a page fault. They are stored in physical frames. Their state is recorded in kernel lists and page table entries. Process-specific metadata about pages lives in the process's descriptors. Paged-out content lives in a paging file on disk. Each location carries a different acquisition requirement and a different timestamp context.

### 3.3 Recovery methods and reliability

Recovery starts with the process list and region descriptors, then reads resident pages through translation. Reliability is high for active private pages and lower for shared or standby pages. Paged-out pages require a separate file and careful reconstruction, which is difficult and version-specific. An examiner should state how many pages of a region were recoverable and treat gaps as limits, not as evidence of deletion.

### 3.4 Supported and unsupported conclusions

An examiner can conclude that a page with given content was resident at capture time. The examiner cannot prove that the page belonged exclusively to one process if it is shared, cannot prove that absent pages were deleted, and cannot infer when a page was last modified from its state alone. A claim that data was intentionally erased requires far more evidence than a page being free.

### 3.5 Alternative explanations

Old data in a standby page can be a normal result of process termination. A large private region with gaps can be normal paging behavior. Shared bytes can come from a standard library. Every finding about page content needs at least one benign explanation. Confidence rises when the same content appears in a live region of the owning process and agrees with other artifacts.

### 3.6 Correlation

Page findings should be correlated with paging files, disk files, and process creation times. A mapped file region can be verified against the file on disk. A page in a paging file can sometimes be matched to a virtual address by operating-system-specific structures. These reconstructions are advanced and version-dependent, so the examiner must document the method and its limits. [[Memory-Dump-Formats]] and [[Memory-Acquisition-Workflow]] cover acquisition of paging sources.

## 4. Practical Implementation: Observing Page Behavior

### 4.1 Objective and dependencies

The goal is to observe page-related counts on a live Linux system and to summarize page presence in a saved region report. Commands are read-only and run in an authorized lab with synthetic data.

Reading page statistics:

```bash
grep -E 'MemTotal|MemFree|Buffers|Cached|SwapTotal|SwapFree' /proc/meminfo
cat /proc/self/statm
```

The first command prints memory and swap totals, which show how much data can live outside RAM. The second prints the current process's virtual size, resident size, and shared page count in units of pages. Expected output is one line of values. Interpretation: the difference between virtual and resident size shows pages not currently in RAM. A limitation is that these are live kernel statistics, not image contents.

### 4.2 A Python page summary

This script reads a simple text report of region records and counts how many pages were resident. Each record is assumed to have a start address, end address, and a resident-page count. The format is illustrative and must be defined by the tool that produced it.

```python
from pathlib import Path

report = Path("/lab/region-report.txt")
total_resident = 0
regions = 0
for line in report.read_text(encoding="utf-8").splitlines():
    if not line.strip() or line.startswith("#"):
        continue
    parts = line.split()
    if len(parts) < 3:
        continue
    total_resident += int(parts[2])
    regions += 1

print("regions", regions)
print("resident_pages", total_resident)
print("resident_bytes", total_resident * 4096)
```

The script parses a whitespace-separated report, sums the resident-page counts, and converts pages to bytes using a 4096-byte page size. Expected output is three lines. Interpretation: the byte count shows how much of the analyzed region set was actually in RAM. The 4096 assumption must match the target system; if the target uses a different page size, change the constant and document it. Validation label: `NOT_TESTED`.

### 4.3 Volatility view of regions

A Volatility 3 plugin can present region information from an image. The exact plugin names depend on the target operating system and version, so the examiner should consult current documentation.

```bash
python -m volatility3 -f /lab/sample.mem linux.pslist
```

Expected output is a process list that confirms the image is decodable. Region-level plugins may vary by version and should be checked against the official list. Interpretation: a successful process list confirms symbol matching, which is a prerequisite for any page-level work. Common errors include a missing symbol table, which the tool reports. Evidence integrity is preserved by reading a working copy only.

## 5. Advanced: Large Pages, Anti-Forensics, and Research

### 5.1 Huge pages and memory-intensive applications

Databases and virtual machines often use huge pages to reduce translation overhead. A huge page covers a much larger address range with one mapping. For forensics, this means a single page table entry can point to a large block, and region boundaries may align differently. A tool must support huge page mappings to decode such regions correctly. Missing support can cause a region to appear smaller or absent.

### 5.2 Anti-forensic use of paging

An attacker who knows that memory is captured may force sensitive data into a paging file, or may allocate and free memory quickly so that evidence lives only in standby lists. Neither technique guarantees concealment, but both reduce what a plain capture shows. An examiner should acquire paging sources when authorized and when the case warrants the extra work. Document why each source was collected.

### 5.3 Cold boot and page residue

Physical memory can retain page content briefly after power loss. Research has shown that encryption keys can be recovered under controlled cooling. This is a hardware phenomenon described in [[RAM-Architecture]]. For page analysis, the consequence is that immediate acquisition preserves more residue. Delayed acquisition may show zeroed or overwritten pages.

### 5.4 Research and validation

Page sizes, states, and list names change between operating system versions. An examiner who relies on a specific state should confirm it in the official documentation for that build and validate with a test image. Published books provide models, but the case record must cite the version actually used. New research on memory deduplication and encryption continues to change what pages contain.

## Summary

Pages are the fixed-size units that make virtual memory practical. Their states explain whether data is resident, shared, modified, or stored on disk. A memory image recovers resident pages; paged-out content requires separate sources. Working sets, copy-on-write, and standby lists all affect attribution and completeness. An examiner who understands pages can distinguish absence from erasure and shared data from private data. The next note explains the tables that map virtual pages to physical frames.

## References

- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Linux man-pages: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-27.
- [Intel 64 and IA-32 Architectures Software Developer's Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel. Accessed 2026-11-27.
