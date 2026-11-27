---
title: Page Tables
aliases:
  - Page Table Entries
  - Address Translation Structures
tags:
  - digital-forensics
  - memory-forensics
  - architecture
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Architecture
difficulty: advanced
---

# Page Tables

> [!info]+ Key idea
>
> Page tables are the structures that map a process's virtual pages to physical frames. A memory image contains these tables, and a forensic tool walks them to reconstruct each process's view, so symbol accuracy and version awareness decide whether the reconstruction is trustworthy.

Page tables are the bridge between the virtual world of a process and the physical world captured in a memory image. Each process has its own set of tables, and the operating system stores a pointer to them in the process's kernel object. A forensic tool that wants to read a process's memory must find that pointer, walk the table levels, and form physical addresses. This is the core job of a translation layer, described in [[Volatility-Translation-Layers]] and [[Volatility-Layer-Architecture]].

This note explains table levels, entry fields, the translation walk, the translation lookaside buffer, and how page tables appear in a capture. It deliberately avoids fixed offsets or bit positions because those depend on architecture and operating system version. The examiner must take them from trusted symbol data. Related notes are [[Virtual-Memory]], [[Memory-Pages]], and [[Process-Address-Spaces]].

## 1. Fundamentals: What Page Tables Do

### 1.1 A working definition

A page table is a data structure that holds mappings from virtual page numbers to physical page frame numbers. It is organized in levels so that the operating system does not need one giant table for a huge address space. The top level covers the whole range, and each entry points to a lower-level table that covers a smaller range. The final level holds the physical frame number and flags for the page.

Each process has a distinct set of tables, which is why the same virtual address can map to different physical memory in different processes. The kernel also has its own mappings, which appear in the upper portion of each address space.

### 1.2 Why tables have levels

A flat table for a 64-bit address space would be impossibly large. Multi-level tables save space because most virtual addresses are unused. The processor indexes the first level with the highest bits of the address, the second level with the next bits, and so on. Unused ranges need no lower-level tables at all. The number of levels depends on architecture and configuration; four and five levels are common on modern 64-bit systems, with three levels on some older or 32-bit configurations with extensions.

An examiner should not assume a level count. The tool reads the correct count from the target's symbol data or configuration. An incorrect assumption produces wrong translations and misleading region lists.

### 1.3 A simple analogy

Think of a large library catalog split into volumes. The first volume tells you which shelf section to open. The section volume tells you which aisle. The aisle volume tells you the exact crate. You only open the volumes you need. Multi-level page tables work the same way: each level narrows the search until the physical frame is found.

### 1.4 Core terminology

- A page table entry (PTE) is one record in a table, holding a frame number and flags.
- A page table walk is the process of following entries through the levels.
- The top-level table is unique per process and pointed to by a kernel structure.
- The translation lookaside buffer (TLB) is a hardware cache of recent translations.
- A page fault occurs when a walk finds no valid mapping.
- Physical Address Extension (PAE) is a feature that allows 32-bit systems to address more physical memory using larger entries and an extra level.

> [!note]+ Offsets are version-specific
>
> This note names structures but does not give offsets or bit positions. Those values change between builds and must come from symbol tables that match the image. Any claim about a specific bit requires a cited source for that exact build.

## 2. Technical Internals: Entries, Walks, and Caches

### 2.1 Fields in a page table entry

Although layouts vary, entries generally contain two kinds of information. The first is a physical frame number that points to where the page lives in RAM. The second is a set of flags that describe the page. Typical flags include:

- Present, indicating the page is in RAM.
- Read and write, indicating whether the page may be modified.
- User and supervisor, separating user access from privileged access.
- No execute, marking the page as non-executable.
- Accessed and dirty, recording whether the page was read or written.
- Copy-on-write or sharing indicators in some systems.
- Cache control bits that affect how the processor caches the page.

For forensics, a present and executable page without a known file backing is a screen for injected code. A user-mode page mapped into kernel space is unusual. A dirty flag indicates the page was written but does not say when. Each flag is a clue, not a conclusion.

### 2.2 The translation walk

When the memory management unit needs a translation, it uses the top bits of the virtual address to index the top-level table. The entry gives the physical address of the next-level table. That table is indexed with the next bits, and so on. The final entry gives the frame number. The remaining low bits of the virtual address are the offset inside the frame. The physical address is the frame base plus the offset.

A tool reconstructs this process in software. It finds the top-level pointer from the process object, reads the tables from the image using physical addresses, and computes the final location. If any table is missing from the capture, the walk fails. If a pointer is corrupted, the walk may land on unrelated data.

The following diagram shows a generic four-level walk. Real systems may use a different number of levels, so the examiner reads the count from symbol data.

```mermaid
flowchart TD
  A["Virtual address"] --> B["Level one index selects entry"]
  B --> C["Level two index selects entry"]
  C --> D["Level three index selects entry"]
  D --> E["Level four index selects final entry"]
  E --> F["Frame number plus offset"]
  F --> G["Physical address in image"]
```

Each step depends on reading a table from physical memory. A failure at any level breaks the chain. This is why a tool reports translation errors rather than silently producing wrong bytes.

### 2.3 The translation lookaside buffer

Walking several levels for every memory access would be slow. The processor caches recent translations in the translation lookaside buffer. When a translation is cached, the MMU skips the walk. When it is not, a walk occurs. The operating system must flush relevant entries when it changes mappings, a costly operation.

A memory image does not contain the translation lookaside buffer. It contains only the tables in RAM. This is a crucial point: a tool must rebuild translations and cannot rely on cached state from the moment of capture. If a table was changed just before capture and the TLB still held the old mapping, the image reflects the table, not the cached value. The examiner should describe the image as the state recorded in structures, not necessarily the last value the processor used.

### 2.4 Page faults and invalid entries

If an entry has no present flag, the processor raises a page fault. The operating system then checks whether the address is valid. A valid but absent page may be loaded from a file or paging area. An invalid address produces an error. In a captured image, absent entries appear as gaps. A tool may show a region as reserved or not present. These gaps are normal and must not be described as deleted data.

### 2.5 Page tables in Windows and Linux

Both operating systems use multi-level tables, but the names of top-level structures and the way tools find them differ. Windows stores a pointer to the process's top-level table in the executive process object. Linux stores it in the process's memory descriptor. Tools use symbol data to locate these pointers and to understand the level count and entry format.

Community books document names such as page directory pointer table and page map level four for certain architectures. These names are useful for discussion but must not be turned into fixed offsets in a report. The examiner records the operating system build, architecture, and symbol source instead.

### 2.6 Large pages and modified layouts

When a region uses a large page, an entry at an intermediate level may point directly to a physical frame, skipping lower levels. A tool must recognize this case or it will misread the address. Nested paging in virtualization adds another translation layer: guest virtual to guest physical, then guest physical to host physical. A capture from inside the guest sees guest physical frames; a capture from the host sees host frames. The examiner must state which layer the image represents.

## 3. Forensic Analysis: Reconstructing Process Memory

### 3.1 Observable evidence

The examiner observes the top-level pointer for each process, the entries in decoded tables, and the resulting physical addresses. Tools present this as region lists and read process memory through the reconstructed view. Observations include region start and end addresses, protection flags, and whether a region is file-backed. Every observation should be tied to the symbol set used to decode the tables.

### 3.2 Artifact creation and storage

Page tables are created by the operating system when a process starts and updated as memory is allocated and freed. They live in kernel memory and are captured as part of physical RAM. The pointer to the top-level table lives in the process object. Tables are frequently modified, so they reflect the most recent mapping recorded by the operating system, not necessarily every mapping the process ever used.

### 3.3 Recovery methods and reliability

Recovery is reliable when the process object is intact, the symbol set matches, and all table levels are present in RAM. Reliability drops when a process has ended, because its tables may be freed or reused. It also drops for regions whose pages were paged out, because the entry may be marked absent. Scanning for table-like patterns is possible but produces many false positives. Cross-checks with region descriptors and module lists help confirm that a reconstructed view is coherent.

### 3.4 Supported and unsupported conclusions

An examiner can conclude that a virtual address mapped to a physical frame at capture time according to the tables. The examiner cannot prove that the processor last used that mapping, cannot recover pages absent from RAM, and cannot assume the same layout on another system. A claim about code at an address requires showing that the address belongs to a known module or an unbacked region, and that the mapping was valid.

### 3.5 Alternative explanations and uncertainty

A table entry that points to an unexpected frame can result from copy-on-write, a recent allocation, or manipulation. A missing entry can result from normal paging. A region with unusual flags can come from a just-in-time compiler. The examiner lists these alternatives and states which evidence favors one. Uncertainty is higher for short-lived processes and for images taken long after the activity of interest.

### 3.6 Correlation

Translation results should be checked against other structures. A module's base address from the loader list should match a mapped region in the reconstructed view. A stack region should contain plausible call frames for the process. Disagreement prompts further work, not silent acceptance. [[Thread-Analysis]], [[Loaded-Modules]], and [[Volatility-Output-Interpretation]] extend these checks.

## 4. Practical Implementation: Decoding a Translation

### 4.1 Objective and dependencies

The goal is to confirm that a tool can use page tables from an image and to illustrate a small software walk for teaching. The trusted tool is Volatility 3 with symbols matching the image. The Python example is illustrative and operates on a simplified table model, not on a real image, so it cannot be used as a production parser.

Confirm symbol and layer support:

```bash
python -m volatility3 -f /lab/sample.mem windows.info
python -m volatility3 -f /lab/sample.mem windows.pslist
```

The first command reports the detected operating system build, which determines the symbol set. The second lists processes, which requires successful translation. Expected output is a metadata table and a process table. If symbols do not match, the tool reports that it cannot find required symbols. Interpretation: success confirms the image can be decoded with the chosen symbols. Evidence integrity is preserved because all reads target a working copy.

### 4.2 An illustrative walk in Python

This script demonstrates the idea of indexed levels using a simplified in-memory model. It does not parse a real image and must not be presented as a memory analysis tool.

```python
LEVELS = [
    {3: 2},
    {1: 5},
    {4: 9},
]
PAGE_SIZE = 4096

def walk(indices):
    table = LEVELS[0]
    for level, index in enumerate(indices):
        if index not in table:
            return None
        value = table[index]
        if level + 1 < len(LEVELS):
            table = LEVELS[level + 1]
        else:
            return value * PAGE_SIZE

print(walk([3, 1, 4]))
print(walk([3, 7, 4]))
```

The script defines three levels of dictionaries that stand in for page tables. The `walk` function follows the supplied indices and returns a frame base when it reaches the final level. Expected output is one physical base address and then `None` for the missing index. Interpretation: this shows why a missing entry breaks translation. Validation label: `NOT_TESTED`. Limitations: real tables are binary structures read from an image, not Python dictionaries, and real entries carry flags that this model ignores.

### 4.3 Evidence-integrity implications

The illustrative code reads only its own data. The Volatility commands read a working copy. No output is written back to the image. The examiner records the tool version and symbol file so the walk can be repeated. Any derived report is labeled as analysis, not raw evidence.

## 5. Advanced: Nested Paging, Hardening, and Research

### 5.1 Nested paging in virtual machines

A virtual machine adds a second translation layer. The guest operating system maps guest virtual addresses to guest physical addresses. The hypervisor maps guest physical addresses to host physical addresses. A capture from inside the guest contains guest physical frames and the guest's tables. A capture from the host may expose host frames. An examiner must state the layer and the tool used, because the same virtual address yields different physical results at each layer.

### 5.2 Hardware hardening and table protection

Features such as supervisor-only execution and hardware guard pages change what user code can access. Some systems encrypt or obscure page table entries. An examiner cannot assume that a decoded entry reveals a simple physical address. When a protection changes the format, symbol data or vendor documentation must describe it. Claims beyond documented behavior are speculation.

### 5.3 Anti-forensic table manipulation

A privileged attacker can change an entry to hide a region, map code under a benign module, or point a region at unrelated data. A tool that trusts the table will then show a misleading view. Cross-checks with region descriptors, loader lists, and content signatures help detect this. Manipulation of translation data is harder to spot than a hidden process list entry, and it remains an active research area.

### 5.4 Research and symbol maintenance

Processor features and operating system layouts evolve. New level counts, larger pages, and protection bits appear over time. Symbol providers update their data to match. An examiner should follow official documentation, record the symbol version, and validate new claims on a test image before using them in a report. Community research is valuable but must be checked against primary sources.

## Summary

Page tables map virtual pages to physical frames through several levels of entries with frame numbers and flags. A memory image contains the tables but not the processor's translation cache, so tools must walk the tables in software. Correct symbol data is essential because layouts change across builds. Gaps and unusual flags are normal and need careful interpretation. This note completes the architecture group; the remaining module notes apply these ideas to individual artifacts and tools.

## References

- [Intel 64 and IA-32 Architectures Software Developer's Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel. Accessed 2026-11-27.
- [AMD64 Architecture Programmer's Manual](https://www.amd.com/en/support/tech-docs.html) — Advanced Micro Devices. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en/us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
