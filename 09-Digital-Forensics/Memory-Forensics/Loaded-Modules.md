---
title: Loaded Modules
aliases:
  - Module List Analysis
  - Loaded Code Regions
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

# Loaded Modules

> [!info]+ Key idea
>
> Loaded modules are the code libraries mapped into a process or the kernel. They give an examiner a baseline of expected executable regions, so a region or thread address outside that list becomes a meaningful signal.

A loaded module is a library or executable whose code has been mapped into an address space. On Windows, user-mode modules appear in loader lists inside the process environment block and kernel-mode modules appear in a separate kernel list. On Linux, shared objects appear as file-backed regions and kernel modules appear in a kernel module list. Module analysis tells an examiner what code a process was using, where it was loaded, and whether any executable content exists outside the expected set.

This note explains how module lists are built, how to compare them with memory regions, and how to interpret differences. It follows [[Thread-Analysis]] and connects to [[DLL-Analysis]], [[Shared-Libraries]], and [[Kernel-Modules]].

## 1. Fundamentals: What a Module Is

### 1.1 A working definition

A module is a unit of code loaded into a process or the kernel. Modules carry executable instructions and often data. They are usually backed by a file on disk, such as a dynamic-link library (DLL) on Windows or a shared object (SO) on Linux. The loader records each module's base address, size, and path.

The module list is management data. The loader maintains it so the operating system can resolve function calls and manage unloading. A forensic tool reads it because it provides a clean inventory of executable code in an address space. It is not a security log, and it can be manipulated.

### 1.2 Why modules matter

Modules anchor interpretation. When a thread starts at an address inside a named module, the examiner can attribute that execution to known code. When an executable region is not in the module list, the examiner has a lead worth investigating. Module paths also allow correlation to files on disk, which can be hashed and compared with trusted baselines. A module loaded from an unexpected directory is a common indicator of suspicious activity.

Modules also support timeline work. A module's presence implies it was loaded before capture. A module with a recent load time can be correlated with process creation and network events. A module that was unloaded may still leave code pages in memory, which is a separate finding.

### 1.3 A simple example

A process lists ten modules, all from system directories. A tool also shows an executable region at an address outside all ten ranges. The examiner observes the module list and the region. The interpretation might be injected code or generated code. Checking the region's content and the process's threads decides which explanation is stronger. The module list provides the baseline that makes the region notable.

### 1.4 Core terminology

- A base address is the virtual address where a module's code begins in a process.
- A module size is the length of the mapped region.
- A full path is the file location from which the module was loaded.
- The loader is the operating system component that loads modules and maintains the list.
- A user-mode module lives in a process's address space.
- A kernel module lives in protected kernel memory.

> [!note]+ Path is a claim
>
> A module path stored in memory is the path the loader recorded. The file at that path may have changed or been deleted. Verify paths against disk evidence and hashes before relying on them.

## 2. Technical Internals: Lists, Regions, and Gaps

### 2.1 Windows module lists

On Windows, the process environment block points to loader data structures that list loaded modules. Each entry records a base address, size, and full path. Volatility 3 plugins read these through the process object and translation layers. Kernel modules are listed through separate kernel structures. Both lists require symbols matching the build.

Loader lists are convenient but not authoritative. A module can be unloaded from the list while its code remains mapped, and code can be mapped without a list entry. Comparing the list with region descriptors from page tables reveals these cases.

### 2.2 Linux shared objects

On Linux, shared objects appear as file-backed virtual memory areas with paths. There is no single loader list equivalent to Windows; the process's map is the primary source. A tool reads the area list from the memory descriptor and selects regions with file paths and executable protection. The dynamic loader's link map may also be present in memory and can provide additional detail, but it is not always reliable.

Kernel modules are enumerated from a kernel list or by scanning. Each module records a name, size, and code region. A module backed by a file on disk can be hashed. A missing file may mean the module was loaded from a deleted file or was built into the kernel.

### 2.3 Base addresses and randomization

Address space layout randomization places modules at different base addresses in different processes and across boots. An examiner compares modules by path and relative offsets, not by absolute address. A module's base address in one process does not predict its base in another. Recording the base address is still important because it lets the examiner map a thread start address or a suspicious region to a specific module.

### 2.4 Comparing list to regions

The most useful check compares module list entries with executable regions from page tables. Four outcomes are possible: a region matches a module, a region has no module, a module has no matching executable region, or a module path is unexpected. Each outcome has benign and suspicious explanations:

- Matching region and module: normal code.
- Executable region with no module: generated code, packer, or injection.
- Module with no region: unloaded module or stale list entry.
- Unexpected path: legitimate custom library or a malicious payload.

### 2.5 Unloaded and hidden modules

An attacker can unload a module from the list while leaving its code mapped, or load code without a list entry. A tool that trusts the list will miss it. Scanning executable regions and checking whether each is covered by a module list entry is the main defense. A region that remains after a module was removed from the list may hold useful code, but its provenance is unclear.

The following diagram shows the comparison workflow. It illustrates how a module list becomes an analytical baseline.

```mermaid
flowchart TD
  A["Process object"] --> B["Module list from loader"]
  A --> C["Regions from page tables"]
  B --> D["Module base and size"]
  C --> E["Executable regions"]
  D --> F{"Region matches module"}
  E --> F
  F -->|Yes| G["Normal mapped code"]
  F -->|No executable region| H["Unbacked executable region"]
  F -->|Module without region| I["Unloaded or stale entry"]
  H --> J["Inspect content and threads"]
```

The diagram shows that the analytical value comes from the mismatch branches H and I. Those are leads, not findings. Each needs content inspection and cross-source checks.

## 3. Forensic Analysis: Interpreting Module Evidence

### 3.1 Observation

Observations are module paths, base addresses, sizes, and the executable regions found in the address space. Record which source produced each value: loader list, page table regions, or kernel module list. A path pointing to a temporary directory is an observation. An executable region outside all module ranges is an observation.

### 3.2 Interpretation

Interpretation asks whether the observed set of modules and regions is normal for this process and role. An unexpected path may be a custom library or a payload. An unbacked executable region may be generated code or injected code. A stale list entry may be a normal unload. Each interpretation needs alternatives and supporting evidence from files, threads, and network artifacts.

### 3.3 Assumption

Assumptions include trusting the loader list, assuming all modules are file-backed, and assuming an unexpected path is malicious. Test these with region comparison and file verification. State any assumption that cannot be tested.

### 3.4 Supported and unsupported conclusions

Supported: a module entry with given path and base address existed at capture time. Unsupported: that the file at that path is the same file now on disk, that the module performed any action, or that an unbacked region was necessarily malicious. A module list is a snapshot of the loader's view, not a complete inventory of every byte of executable code.

### 3.5 Reliability and correlation

Reliability is high for module entries when symbols match and the process is live. It falls for short-lived processes, manipulated lists, and mismatched symbols. Correlate module paths with disk files and hashes, with thread start addresses, and with driver or service configuration. A module path that matches a signed file and a normal process role is low risk. A module path in a writable temporary directory with an unbacked region is higher risk.

## 4. Practical Implementation: Listing and Comparing Modules

### 4.1 Objective and dependencies

The goal is to list modules from an authorized image and compare their paths with expected locations. The tool is Volatility 3 with matching symbols.

Listing Windows modules:

```bash
python -m volatility3 -f /lab/sample.mem windows.modules
```

Expected output is a table of modules with base addresses, sizes, and paths. Interpretation: review paths for unexpected directories. Common errors include symbol mismatch. The image is read only.

### 4.2 Linux module view

```bash
python -m volatility3 -f /lab/sample.mem linux.lsmod
```

Expected output is a table of kernel modules with names and base addresses where supported. Interpretation: compare module names with a known-good baseline for the kernel version. Plugin availability depends on the Volatility 3 version, so confirm against current documentation.

### 4.3 Screening module paths in Python

This script reads a module export and flags paths that are not under a set of expected directories. It uses standard library only.

```python
import csv
from pathlib import Path, PureWindowsPath

source = Path("/lab/out/modules.csv")
expected = ("C:\\Windows\\System32", "C:\\Program Files")
for row in csv.DictReader(source.open(newline="", encoding="utf-8")):
    path = row.get("FullPath", "")
    if not any(path.lower().startswith(e.lower()) for e in expected):
        print("PATH_REVIEW", row.get("PID", ""), path)
```

The script reads module rows, checks each path against expected prefixes, and prints those needing review. Expected output is zero or more lines. Interpretation: an unexpected path is a screening result only. Installed applications legitimately load modules outside system directories. Validation label: `NOT_TESTED`.

## 5. Advanced: Hiding, Correlation, and Scale

### 5.1 Module hiding and unloaded code

A privileged attacker can remove a module from a loader list while leaving its code mapped, or map code with no list entry. Compare executable regions with module ranges to find these cases. A region that is executable and private with no module is a strong screen. Follow with content inspection, thread start addresses, and network evidence.

### 5.2 Hash-based verification

A module path can be verified by extracting the corresponding file from disk evidence and hashing it. A hash that matches a trusted baseline supports legitimacy. A hash with no baseline still supports correlation between memory and disk. State that a path in memory is a recorded string, not proof of the file's content.

### 5.3 Cross-process module comparison

A malicious library may be loaded into several processes. Comparing module paths across processes reveals shared unusual modules. Normalize by path and hash rather than base address, because randomization changes addresses. A module loaded only into one process with an unbacked executable region deserves more attention than a module loaded system-wide by a known product.

### 5.4 Automation and baselines

Fleet analysis compares module sets against baselines built from clean systems of the same role. Alert on modules outside the baseline and on executable regions with no module. Require analyst review because software updates change baselines. Store tool versions and hashes with every output.

### 5.5 Research and validation

Module structures and loader behavior change with operating system versions. Validate comparisons on a clean image from the same build. Keep symbol files. Research into new hiding techniques should be tested against the actual tool before it supports a finding.

## Worked Module Scenario

Consider an image with a process whose loader list shows only standard libraries, while a region-level view shows an executable private region. The case question is whether the region belongs to a legitimate component or to injected code. The analyst uses the module list as a baseline and then tests it.

### Building the baseline

The analyst lists modules with base addresses, sizes, and paths, and records the tool and symbols used. Each path is checked against the system role. Modules from standard directories form the expected set. Any module from a writable directory is flagged for review. The analyst also records the operating system build because module structures differ across builds.

### Comparing with regions

Executable regions from page tables are listed with address ranges and protections. The analyst checks whether each executable region is covered by a module range. A covered region is expected. An uncovered private executable region becomes a lead. A module entry with no corresponding region may be a stale entry from an unloaded module, which is different from hidden code.

### Testing the mismatch

The content of the uncovered region is examined for a portable executable header and recognizable imports. The process's threads are reviewed for start addresses inside it. Handles and network connections are checked for support. A just-in-time compiler or a plugin is the benign alternative. The analyst states which evidence favors which explanation and does not call the region malicious without corroboration.

### Verifying paths

Module paths are strings. The analyst searches disk evidence for each flagged path, hashes any file found, and compares with a baseline. A file that matches a trusted hash supports legitimacy. A missing file may mean deletion after loading or a stale string. Both are reported as possibilities.

### Reporting

The report gives module entries and region comparisons as observations. It presents the mismatch as a lead with alternatives and confidence. It does not claim that a module performed an action or that a person loaded it. The acquisition method, tool versions, symbol source, and image hash are recorded.

## Common Errors and Misconceptions

- Trusting the loader list as complete. Code can be mapped without an entry.
- Assuming an unbacked region is malicious. Generated code is common.
- Treating a path string as proof of file content. Verify on disk.
- Assuming a stale entry is hidden code. Check region coverage first.
- Comparing absolute addresses across processes. Randomization changes them; compare by path and offset.
- Skipping symbol validation. Wrong symbols produce wrong base addresses.

## Validation Notes

Validate module enumeration on a clean image of the same build. Test the region-coverage comparison against applications that generate code. Keep the symbol file and output hashes. A heuristic that flags a clean image is a false-positive source and must be adjusted.

## Summary

Loaded modules provide the baseline of expected executable code in a process or the kernel. Windows uses loader lists, Linux uses file-backed regions and kernel module lists. Comparing list entries with executable regions reveals unbacked code, unloaded modules, and unexpected paths. Each mismatch is a lead that needs content, thread, and file correlation. The next note focuses on Windows dynamic-link libraries specifically.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Microsoft Learn: Dynamic-link libraries](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-libraries) — Microsoft. Accessed 2026-11-27.
- [Linux man-pages: dlopen(3)](https://man7.org/linux/man-pages/man3/dlopen.3.html) — Linux man-pages project. Accessed 2026-11-27.
- [MITRE ATT&CK: Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-27.
