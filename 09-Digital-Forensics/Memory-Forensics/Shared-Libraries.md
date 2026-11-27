---
title: Shared Libraries
aliases:
  - Linux Shared Objects
  - ELF Shared Libraries
tags:
  - digital-forensics
  - memory-forensics
  - artifacts
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Artifacts
difficulty: intermediate
---

# Shared Libraries

> [!info]+ Key idea
>
> Shared libraries are code mapped into many processes at once. In a captured image they appear as file-backed executable regions, and their shared nature means a string found in one may not belong exclusively to that process.

Most Linux programs depend on shared libraries, usually ELF shared objects with `.so` names. The dynamic loader maps these libraries into each process that needs them, often sharing one physical copy of the code. For memory forensics, shared libraries provide a baseline of expected executable regions and a source of attribution. They also create a trap: a page shared by many processes cannot be attributed to one process just because it appears in that process's address space.

This note explains how shared libraries appear in memory, how the loader records them, how an examiner distinguishes private from shared content, and what conclusions are supported. It follows [[Loaded-Modules]] and [[DLL-Analysis]] and connects to [[Process-Address-Spaces]] and [[Code-Injection-Indicators]].

## 1. Fundamentals: What a Shared Library Is

### 1.1 A working definition

A shared library is a library of code and data that multiple programs can use at the same time. On Linux and other Unix-like systems these are usually ELF shared objects. The dynamic loader maps the library into a process's address space when needed. The operating system can map the same physical page of library code into several processes, saving memory.

The term "shared" has two meanings. The library file is shared as a resource on disk, and its mapped code pages may be shared in RAM. Data pages are often private to each process through copy-on-write, so a global variable in a library can have different values in different processes.

### 1.2 Why shared libraries matter

They matter for three reasons. First, they form the expected set of executable regions in a process, so an unexplained executable region stands out. Second, their paths allow correlation with files on disk and hashes. Third, their shared nature affects attribution: content in a shared code page is not evidence about a single process, while content in a private data page may be.

Shared libraries are also common in attacks. An attacker can set a library path environment variable so a process loads a malicious library. A malicious shared object can be preloaded into many processes. A library loaded from a writable directory is a classic screen.

### 1.3 A simple example

A process maps the C standard library from a system path. The region is executable and file-backed. A string found in that region, such as a function name, is part of the library and says nothing about the process's own data. A different private writable region contains a command line typed into an application. The examiner treats the first as shared code and the second as private data. Distinguishing them prevents wrong attribution.

### 1.4 Core terminology

- An ELF shared object is the executable and linking format library used on Linux and similar systems.
- The dynamic loader is the component that maps shared libraries into a process at run time.
- A file-backed region is a memory region whose pages come from a file.
- Copy-on-write makes a shared page private when a process writes to it.
- A link map is a loader structure that records loaded shared objects.
- Preloading forces a library to load before others, often through an environment variable.

> [!note+] Shared code is weak attribution
>
> A string inside a shared library code page may appear in many processes. Attribute content to a process only when the page is private or when a process-specific structure points to it.

## 2. Technical Internals: Mapping and Detection

### 2.1 How the loader maps libraries

When a program starts or requests a library, the dynamic loader finds the file, maps its executable and data segments into the process, and resolves symbol references. The loader records the mapping in its own structures, and the kernel records it as a virtual memory area with a file path and offset. A tool reading the process's memory descriptor sees these areas directly.

Live Linux exposes the same view through `/proc/<pid>/maps`. In a captured image, a tool reads the virtual memory area list and selects regions with executable protection and a file path. This works without trusting the loader's link map, which can be manipulated.

### 2.2 File-backed and private regions

A region backed by a library file has a path and an offset. Its code pages are usually mapped read-only and executable. Data pages are mapped writable and are private after copy-on-write. A private anonymous region has no file path and often holds heap or generated code. The examiner uses these properties to classify content:

- File-backed executable: library code, weak attribution to a process.
- File-backed writable: library data, possibly private after a write.
- Private executable: generated or injected code, strong lead.
- Private writable: heap or stack data, process-specific.

### 2.3 The link map and loader data

The dynamic loader maintains a link map with entries for loaded objects, including names and load addresses. A tool may read it from the process's memory. It provides a convenient list but is not authoritative. An attacker can alter it or map code without an entry. Comparing the link map with the kernel's region list is the reliable approach.

### 2.4 Preloading and search paths

Linux supports mechanisms that load a library before others, such as the `LD_PRELOAD` environment variable and configuration files that define library search paths. A malicious library placed in a searched directory can be loaded into many processes. In memory, this appears as an unusual library path across several processes. Environment variables stored in a process's memory can reveal the instruction to preload, which links the artifact to configuration. [[Environment-Variables]] covers this.

### 2.5 Shared pages across processes

The operating system may map one physical page of library code into several processes. In a raw image, the same physical bytes appear once, but several process views point to them. A tool that reconstructs each process sees the same content in each. An examiner should not count these as separate evidence of activity in each process. When a string appears in many processes at the same file-backed region, look for a library rather than a payload.

The following diagram shows how one library file becomes several process views. It explains why attribution depends on region type.

```mermaid
flowchart TD
  A["Library file on disk"] --> B["Physical code pages in RAM"]
  B --> C["Process A file backed region"]
  B --> D["Process B file backed region"]
  C --> E["Shared code content"]
  D --> E
  C --> F["Private data page after write"]
  D --> G["Private data page after write"]
  F --> H["Attributable to process A"]
  G --> I["Attributable to process B"]
```

The diagram shows that shared code is common to processes while written data becomes private. An examiner uses the region type to decide where attribution is justified.

## 3. Forensic Analysis: Interpreting Shared Library Evidence

### 3.1 Observation

Observations are the mapped regions with paths, offsets, protections, and base addresses. Record whether a region is file-backed or private. A library path outside standard directories is an observation. A private executable region with no path is an observation. A string found in a file-backed region is an observation about bytes, not about a person.

### 3.2 Interpretation

Interpretation asks whether the library set is normal for the process and whether any region is unexplained. An unusual path may be a private application library or a preloaded payload. A private executable region may be generated code or injected code. A library loaded into many processes may be a shared utility or a system-wide preload. Each interpretation needs alternatives and correlation with environment variables, file hashes, and process roles.

### 3.3 Assumption

Assumptions include treating every executable region as process-specific, trusting a library path string, and assuming a library in many processes is benign. Test these with region type, disk verification, and environment data. State untested assumptions.

### 3.4 Supported and unsupported conclusions

Supported: a process mapped a file-backed region from a given path at capture time. Unsupported: that bytes in a shared code page were created by that process, that the file at the path is unchanged, or that a library's presence proves an action. Shared code is weak evidence of individual behavior.

### 3.5 Reliability and correlation

Reliability is high for region paths and protections when symbols match. It falls for deleted backing files and manipulated structures. Correlate library paths with disk files and hashes, with environment variables that control loading, with thread start addresses, and with network artifacts. A library path that matches a signed system file is low risk. A library in a writable directory loaded into many processes with a preload variable is higher risk.

## 4. Practical Implementation: Listing and Classifying Regions

### 4.1 Objective and dependencies

The goal is to list shared library regions from a Linux image and classify them as file-backed or private. The tool is Volatility 3 with matching symbols. Region-level plugin names vary by version, so confirm against current documentation.

Confirming the image and listing processes:

```bash
python -m volatility3 -f /lab/sample.mem linux.pslist
python -m volatility3 -f /lab/sample.mem linux.bash
```

The first command confirms the image can be decoded. The second can recover shell commands from memory where structures are present. Expected output is two tables. Interpretation: successful decoding supports further region analysis. The image is read only.

### 4.2 Classifying regions in Python

This script reads a simplified region export and groups executable regions by whether they have a path. It uses standard library only.

```python
import csv
from collections import Counter
from pathlib import Path

source = Path("/lab/out/regions.csv")
counts = Counter()
for row in csv.DictReader(source.open(newline="", encoding="utf-8")):
    protection = row.get("Protection", "")
    path = row.get("Path", "")
    if "x" in protection:
        counts["file_backed" if path else "private"] += 1

print("executable_file_backed", counts["file_backed"])
print("executable_private", counts["private"])
```

The script counts executable regions with and without a file path. Expected output is two counts. Interpretation: private executable regions are the smaller and more interesting set, but just-in-time compilers produce them legitimately. Validation label: `NOT_TESTED`.

### 4.3 Live comparison on a lab system

A live view helps learners connect the concepts:

```bash
grep '\.so' /proc/self/maps | head -n 10
```

Expected output is mapped shared object regions with paths. Interpretation: these are the same kinds of regions a tool reconstructs from an image. A limitation is that the live view is not evidence from the case and must not be mixed with case output.

## 5. Advanced: Attribution, Preloading, and Scale

### 5.1 Attribution discipline

Before attributing content to a process, check the region type. Shared code pages carry little process-specific information. Private data pages and process-specific structures carry more. A string in a library's data page may be private to one process after a write, but a string in its code page is shared. This discipline prevents overclaiming.

### 5.2 Preload and environment correlation

A preloaded malicious library often appears with an environment variable that requests it. Reading environment variables from process memory can link the library to the configuration that caused loading. Record both as separate observations and state the inference that connects them. [[Environment-Variables]] provides the method.

### 5.3 Cross-process analysis

A library loaded into many processes may be normal or may indicate a system-wide preload. Compare paths and hashes across processes. A library present only in a few processes with unusual paths deserves more attention. Normalize by path and file hash because base addresses differ with randomization.

### 5.4 Anti-forensic considerations

An attacker can delete the backing file after loading, change the path string, or map code without a region entry. A deleted backing file still leaves a path in the region list, which is a lead. Cross-check with disk evidence and with private executable regions. Absence of a library entry does not rule out loaded code.

### 5.5 Research and validation

ELF loading and linker behavior change across distributions and versions. Validate region classification on a clean image from the same system. Keep symbol files and tool versions. Test new heuristics against benign and malicious samples before use.

## Worked Shared-Library Scenario

Consider a Linux image with several processes that all map a library from an unusual directory. The case question is whether this is a system-wide preload or a set of legitimate private libraries. The analyst classifies regions before attributing content.

### Classifying regions

For each process, the analyst lists regions with paths and protections. File-backed executable regions are identified as library code. Private executable regions are flagged for review. The analyst records which regions were enumerated and the tool and symbol set used. Regions without resident pages are noted as gaps, not deletions.

### Identifying the common library

The unusual library path is compared across processes. The analyst records which processes map it and whether their roles explain it. A library mapped only by one application may be private. A library mapped by many unrelated processes suggests a system-wide setting such as a preload variable. Environment blocks from those processes are read to find a variable that names the library.

### Verifying the file

The library path is searched in disk evidence. The file is hashed and compared with a baseline. A trusted system library supports legitimacy. A file in a writable directory with no baseline is a lead. A missing file may mean deletion after loading or a stale path. Each possibility is recorded.

### Attributing content

The analyst checks where interesting strings appear. A string inside the shared library's code page is shared across processes and carries weak attribution. A string inside a private writable page after copy-on-write belongs to one process. This distinction decides whether a finding can be attributed to a specific process. The report states the region type for every attributed string.

### Reporting

The report presents region lists and paths as observations. It gives the interpretation with alternatives and confidence. It does not claim that a person configured a preload or that the library was malicious. The acquisition method, tool versions, symbol source, and image hash are recorded.

## Common Errors and Misconceptions

- Attributing shared code to one process. File-backed code pages are shared.
- Treating a private executable region as proof of injection. Generated code is common.
- Assuming a library in many processes is suspicious. Shared utilities are normal.
- Ignoring namespace context. A path inside a container may differ from the host view.
- Trusting a path string without disk verification. It may be stale.
- Skipping symbol validation. Region lists depend on correct decoding.

## Validation Notes

Validate region classification on a clean Linux image of the same kernel version. Test preload detection against a laboratory system with a known configuration. Keep symbol files and output hashes. A heuristic that flags clean shared libraries needs adjustment before use.

## Summary

Shared libraries appear in memory as file-backed executable regions mapped by the dynamic loader. Their code pages may be shared across processes, so content in them is weak evidence about an individual process. Private executable regions are the key lead, and unusual library paths can indicate preloading or side-loading. Classify regions by type, verify paths against disk, and correlate with environment and thread evidence. The next note examines network connections recovered from memory.

## References

- [Linux man-pages: ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [System V Application Binary Interface](https://refspecs.linuxfoundation.org/elf/gabi4+/contents.html) — The Linux Foundation. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
- [MITRE ATT&CK: Hijack Execution Flow](https://attack.mitre.org/techniques/T1574/) — MITRE. Accessed 2026-11-27.
