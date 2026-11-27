---
title: Process Address Spaces
aliases:
  - Process Memory Layout
  - User and Kernel Address Space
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

# Process Address Spaces

> [!info]+ Key idea
>
> Every process sees a private address space divided into regions such as code, data, heap, stack, and mapped libraries. The layout follows operating system rules that change with architecture and version, so a forensic examiner reads the layout from structures rather than assuming fixed addresses.

A process address space is the set of virtual addresses that one running program can use. It is the unit that gives memory forensics its structure: artifacts belong to processes, and a process's regions explain what kind of data each part holds. The address space is divided into named regions with different protections and purposes. Code is executable, data is writable, the stack grows as functions call each other, and the heap grows as a program requests memory. Libraries appear as mapped regions shared with other processes.

This note explains the common layout, how Windows and Linux organize it, how address space layout randomization changes addresses, and how an examiner reads a process layout from a memory image. It includes the required process memory layout diagram. Related notes are [[Virtual-Memory]], [[Memory-Pages]], [[Windows-Memory-Architecture]], and [[Linux-Memory-Architecture]].

## 1. Fundamentals: What an Address Space Contains

### 1.1 A working definition

A process address space is a private range of virtual addresses managed for one process by the operating system. The kernel creates it when the process starts and destroys it when the process ends. Within it, regions are assigned to specific uses. The operating system records each region's start address, end address, protections, and sometimes the file that backs it.

The address space is private in the sense that one process cannot normally read another's. It is not private in the sense that all its pages live exclusively for that process. Library code is shared, and kernel address ranges are mapped identically in every process. Privacy is enforced by page tables and privilege levels, not by physical separation.

### 1.2 Why the layout matters

The layout tells an examiner what a region is likely to contain. A writable executable region is unusual and deserves review. A private writable region may hold heap data such as user input. A mapped region with a file path points to a library or data file. A stack region holds function calls and local variables. Knowing the layout lets an examiner interpret bytes in context instead of guessing from raw strings.

The layout also matters for attribution. A string found at an address can be assigned to a process only if the examiner knows which process owned that address space at capture time, and whether the region was private or shared. Address space layout randomization means two processes will place the same library at different addresses, so the examiner must read addresses from structures, not from memory.

### 1.3 The typical regions

Most processes contain the following region types:

- Program code, often called the text segment, which holds executable instructions. It is usually read-only and executable.
- Initialized data, which holds global variables with starting values. It is writable and not executable.
- Uninitialized data, often called the BSS segment, which holds global variables that start as zeros. It is writable.
- The heap, which holds memory requested at run time. It grows as the program allocates.
- The stack, which holds function frames, local variables, and return addresses. It grows as functions are called and shrinks as they return.
- Mapped libraries, which hold shared code and data loaded into the process.
- Mapped files, which hold file contents accessed through memory operations.
- Special regions used by the loader and by the kernel for communication with user code.

Not every process has all regions, and modern systems add more. A browser, for example, maps many libraries and creates many heap regions.

### 1.4 A simple example

Imagine a text editor. Its code region holds the editor program. Its data region holds global settings. Its heap holds the document being typed. Its stack holds the current function calls. Its mapped regions hold graphics and text libraries. When the user types a character, the new text appears on the heap. A memory capture taken at that moment may contain the unsaved text in a heap region, even though no file was ever written. This is a classic reason memory forensics matters.

> [!note]+ Unsaved data
>
> A document that exists only in heap memory may be recoverable from a capture and nowhere else. Treat such findings as fragments: they may be partial, duplicated, or stale.

## 2. Technical Internals: Layout, Descriptors, and Randomization

### 2.1 The common layout model

The classic layout places code at a low address, data above it, the heap above data growing upward, mapped libraries in a middle range, and the stack at a high address growing downward. The kernel occupies the top portion of the address space and is not accessible to user code. This model is a useful teaching picture, but real layouts vary. On 64-bit systems there is so much room that regions are placed far apart with large gaps between them.

Address space layout randomization shifts the base of code, libraries, heap, and stack on each process start. Some systems also randomize the gaps between regions. The operating system records the actual addresses in structures that tools read. A report should never quote an address as if it were universal.

### 2.2 The required process memory layout diagram

The diagram below shows the common layout with the kernel at the top and growing directions marked. It is a conceptual model; actual addresses come from the structures in a capture.

```mermaid
flowchart TD
  A["High address end"] --> B["Kernel region not accessible to user code"]
  B --> C["Stack grows downward"]
  C --> D["Mapped libraries and files"]
  D --> E["Heap grows upward"]
  E --> F["Initialized and uninitialized data"]
  F --> G["Program code text segment"]
  G --> H["Low address start"]
  C --> I["User accessible regions"]
  D --> I
  E --> I
  F --> I
  G --> I
```

The diagram separates the kernel region from user-accessible regions. The stack grows downward toward the middle, while the heap grows upward toward the middle. Libraries occupy the space between. In a real image, the order and spacing can differ because of randomization, so the examiner reads descriptors rather than relying on this picture.

### 2.3 Windows layout and descriptors

On Windows, each process has a process environment block (PEB), a structure in the process's address space that the loader maintains. The PEB points to loader data that lists loaded modules, including their base addresses and paths. Kernel-side, the executive process object, often called the EPROCESS in community documentation, holds a pointer to the process's address space and a list of virtual address descriptors. These descriptors record regions and their protections. Thread environment blocks (TEBs) store thread-specific data and point back to the PEB.

A forensic tool reads these structures using symbol data for the exact Windows build. Offsets differ between builds. Volatility 3 plugins such as `windows.pslist` and module listing plugins work through these structures. An examiner should record the build number so the right symbols are used. Community documentation names these structures, but an examiner must not invent field offsets.

### 2.4 Linux layout and descriptors

On Linux, each process is represented by a task structure, and its address space by a memory descriptor. A list of virtual memory areas describes each region with a start, end, protections, and optional file mapping. The kernel exposes a readable view through the `/proc/<pid>/maps` interface on a live system. In a captured image, a tool finds the task structures and reads their memory descriptors and area lists.

Linux shared libraries appear as mapped file regions with paths such as those under `/lib` or `/usr/lib`. The dynamic loader's data structures are stored in the process's heap or a dedicated mapping. Address space layout randomization is controlled by kernel settings and is usually enabled. Symbol information comes from kernel debug data or a symbol table matched to the kernel version.

### 2.5 Region protections and what they imply

Each region carries protection flags. Common combinations are:

- Read and execute without write, typical for code.
- Read and write without execute, typical for data and heap.
- Read and write and execute, which is unusual and worth review.
- Copy-on-write, where a shared page becomes private when written.

A read-write-execute region is a common screening signal for injected code, but it is not proof of malware. Just-in-time compilers and emulators can create such regions legitimately. The examiner must look at what the region contains, how it was created, and whether it belongs to a known module.

### 2.6 How a tool reconstructs a process view

A tool starts from a process object, reads the pointer to its top-level page table, walks the tables, and then reads the region descriptors. The result is a list of regions with addresses, sizes, protections, and file backing. If the page tables are damaged or the process has exited, reconstruction fails. If a region's pages were paged out, the tool cannot read their content from the image alone.

The following diagram shows the reconstruction sequence. Each step depends on the previous one.

```mermaid
flowchart TD
  A["Find process object"] --> B["Read page table pointer"]
  B --> C["Walk page tables"]
  C --> D["Enumerate region descriptors"]
  D --> E["Resolve file backing paths"]
  E --> F["Read pages for each region"]
  F --> G["Present process view to examiner"]
```

The sequence explains common failures. If the process object is hidden, the chain never starts. If the page table pointer is wrong, every later step is wrong. Cross-checks with module lists and handle tables help confirm that the reconstructed view is coherent.

## 3. Forensic Analysis: Interpreting a Process Layout

### 3.1 Observable evidence

Observable evidence includes the process identifier, parent identifier, creation time, image path, the list of regions with addresses and protections, and the list of loaded modules with base addresses. Each observation should name the tool and symbol source. A region that is private and writable may contain heap data. A region backed by a library path is likely a mapped library. These are observations about structure, not conclusions about intent.

### 3.2 Artifact creation and storage

Region descriptors are created by the operating system when a process maps memory. The loader creates module entries when it loads libraries. The heap manager creates heap structures when the program allocates memory. These artifacts exist to support execution, so they are generally reliable. They are stored in kernel memory or in the process's own address space, depending on the operating system.

Some artifacts are created by user code rather than the operating system. A program that allocates executable memory creates a region that the operating system records but that has no file backing. This distinction helps an examiner decide whether a region is a normal part of a program or something added at run time.

### 3.3 Recovery methods and reliability

Recovery is most reliable when multiple sources agree. A module should appear in the loader list and as a mapped region with a matching path. A process image path should match a file on disk. A region's protection should be consistent with its content. Disagreement can mean tampering, a tool limitation, or a process in a transitional state. Reliability falls for short-lived processes and for regions whose pages were paged out.

### 3.4 Supported and unsupported conclusions

From a process layout an examiner can support statements about the state at capture time: which modules were mapped, which regions were executable, and which address ranges were private. The examiner cannot prove when a region was created unless a timestamp exists, cannot prove who wrote the data, and cannot assume the layout is the same on another machine. A claim that a region was injected requires evidence that it was not part of a normal module and that its content or origin is suspicious.

### 3.5 Alternative explanations and uncertainty

Unbacked executable regions may come from just-in-time compilers, script engines, packers, or injection. Large private writable regions may be caches or document buffers. A missing module may have been unloaded normally. Each important observation needs a benign alternative. Uncertainty is stated explicitly, and the examiner says which evidence favors which explanation.

### 3.6 Correlation with other sources

Process layout findings are strengthened by disk and log evidence. A module path can be checked against the file system and hashed. A process image path can be matched to an executable on disk. Process creation times can be compared with event logs. [[Memory-Timeline-Analysis]] and [[Loaded-Modules]] extend this work. Cross-domain fundamentals live in `06-Operating-System-Security/`.

## 4. Practical Implementation: Examining Regions

### 4.1 Objective and dependencies

The goal is to list a live process's regions with protections and then list mapped modules from an image. The lab uses an authorized Linux system and a provided sample image. All reads are from a working copy.

Listing regions with a readable format:

```bash
pid=$$
awk '{print $1, $2, $3}' /proc/$pid/maps | head -n 15
```

The command reads the process's map interface and prints only the address range and protection fields for the first fifteen regions. Expected output is lines with a range such as `55d3...-55d4...` and a protection such as `r--p`. Interpretation: the protection tells whether a region is readable, writable, executable, and private or shared. A limitation is that the maps file reflects the live kernel at read time and may change between reads.

### 4.2 A Python region analysis script

This script reads a saved maps file and flags regions that are both writable and executable. It uses standard library only.

```python
from pathlib import Path

maps_file = Path("/lab/process.maps")
for line in maps_file.read_text(encoding="utf-8").splitlines():
    parts = line.split()
    if len(parts) < 2:
        continue
    protection = parts[1]
    if "w" in protection and "x" in protection:
        print("WX_REGION", parts[0], protection, " ".join(parts[5:]))
```

The script splits each line, checks the protection string for both write and execute flags, and prints matching regions with any path. Expected output is zero or more lines. Interpretation: a writable and executable region is a screening signal, not a finding. Legitimate just-in-time compilers produce them. The examiner must inspect content and origin. Validation label: `NOT_TESTED`.

### 4.3 Volatility plugin for module view

On a Windows image, the module list plugin demonstrates the same idea from a capture:

```bash
python -m volatility3 -f /lab/sample.mem windows.modules
```

Expected output is a table of modules with base addresses, sizes, and paths. Interpretation: base addresses reflect the randomization chosen when the process or system started. Compare these paths with disk evidence before drawing conclusions. Common errors include missing symbols for the image's build, which the tool reports clearly. Evidence integrity is preserved because the tool opens the image read-only.

## 5. Advanced: Randomization, Correlation, and Anti-Forensics

### 5.1 Address space layout randomization in analysis

Randomization complicates comparison across images. The same library will appear at different base addresses in different captures. Analysts normalize by module name and path rather than address. When comparing regions across processes, they compare relative offsets inside a module, not absolute addresses. Recording the randomization state of the captured system, if available, helps explain layout.

### 5.2 Cross-process correlation

A shared library appears in many processes at possibly different addresses. An examiner can correlate by module path and hash of the mapped file pages. If one process maps a library from an unexpected path, that is a stronger signal than an address alone. Cross-process comparison also reveals code injection where the same unknown region appears in several processes.

### 5.3 Anti-forensic changes to layout

An attacker can unmap a region after using it, unload a module from a loader list while leaving code mapped, or overwrite region descriptors. A tool that trusts only one list will miss these changes. Comparing descriptor lists with page table entries and with scanning results helps detect manipulation. Hiding a module from a list does not remove its code pages, so a scan for executable regions can still find them.

### 5.4 Research and validation

Address space layouts change with processor features, kernel configuration, and hardening options. Newer systems randomize more aggressively and add guarded regions. An examiner who needs to rely on a layout detail should validate it on a test machine with the same operating system build. Published documentation gives the model; validation gives confidence for the specific case.

## Summary

A process address space is a private virtual range divided into code, data, heap, stack, and mapped regions. Windows exposes it through the process environment block and related kernel structures; Linux exposes it through memory descriptors and area lists. Randomization moves addresses, so examiners read layouts from structures rather than assuming fixed positions. Region protections provide screening signals that must be interpreted with care. The next notes examine pages and page tables, the building blocks that make these layouts possible.

## References

- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Linux man-pages: proc_pid_maps(5)](https://man7.org/linux/man-pages/man5/proc_pid_maps.5.html) — Linux man-pages project. Accessed 2026-11-27.
- [Intel 64 and IA-32 Architectures Software Developer's Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html) — Intel. Accessed 2026-11-27.
