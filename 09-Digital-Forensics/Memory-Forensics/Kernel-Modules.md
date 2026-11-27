---
title: Kernel Modules
aliases:
  - Loadable Kernel Modules
  - Kernel Module Analysis
tags:
  - digital-forensics
  - memory-forensics
  - artifacts
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Artifacts
difficulty: advanced
---

# Kernel Modules

> [!info]+ Key idea
>
> Kernel modules extend kernel code at run time and run with full privileges. Memory analysis lists them through kernel structures and scans, and a module hidden from a list but present in code is a strong indicator of a rootkit.

A kernel module is code loaded into the operating system kernel while it runs. Modules provide drivers, file systems, network features, and security tools. Because they run with the highest privileges, they can see and change anything on the system. This makes them valuable to legitimate administrators and attractive to attackers. A malicious kernel module can hide processes, intercept system calls, and bypass security controls.

This note explains how kernel modules are represented in memory, how enumeration works on Windows and Linux, how to validate results, and what conclusions are supported. It follows [[Kernel-Objects]] and connects to [[Driver-Analysis]], [[Malware-Detection-in-Memory]], and [[Code-Injection-Indicators]].

## 1. Fundamentals: What a Kernel Module Is

### 1.1 A working definition

A kernel module is a unit of code that can be loaded into the kernel without rebuilding or rebooting it. On Linux these are loadable kernel modules, usually with a `.ko` extension. On Windows, the equivalent kernel code is typically loaded as a driver. The kernel records each loaded module in a list or structure with a name, size, and code region.

Modules are not processes. They have no user address space and no process identifier. They run in kernel mode in the shared kernel region of every process's address space. A memory capture contains their code and their list entries.

### 1.2 Why modules matter

Modules are high-value artifacts because of their privilege level. A legitimate module can be verified against a file on disk and a signature. A module with no file, an unusual name, or a list entry that does not match its code deserves attention. Attackers use kernel modules to implement rootkits that hide other artifacts, so module analysis is often the first step when a system shows signs of hiding.

Modules also support correlation. A module name can be matched to a driver file, a service configuration, and a log event. A module's code region can be compared with system call table entries to detect hooks. A module loaded at an unusual time can be placed on the timeline.

### 1.3 A simple example

An image lists a kernel module with a name resembling a legitimate driver but no corresponding file on disk. The examiner observes the list entry and the absence of a file. The interpretation might be a malicious module loaded from a deleted file or a built-in component. Alternatives include a driver embedded in the kernel image. Checking the code region, signature, and configuration decides which explanation is stronger.

### 1.4 Core terminology

- A loadable kernel module is code loaded into a Linux kernel at run time.
- A driver is kernel-mode code on Windows that manages a device or provides a service.
- A module list is the kernel's record of loaded modules.
- A module base address is where its code begins in kernel virtual memory.
- A hook is a modification that redirects a function to other code.
- A signed driver has a digital signature that can be verified against a trusted authority.

> [!note+] Built-in versus loaded
>
> Some kernel code is compiled into the kernel image and does not appear as a loaded module. Absence from a module list does not prove absence of code. Compare with the kernel image and configuration.

## 2. Technical Internals: Lists, Code Regions, and Hooks

### 2.1 Linux module structures

Linux keeps a list of loaded modules. Each module records a name, size, code and data regions, and dependencies. A forensic tool walks this list using symbol data matched to the kernel build. Kernel address space layout randomization moves the base addresses, so a tool must determine the kernel base before decoding any list.

A module can be hidden by unlinking it from this list while its code remains in memory. Scanning the kernel region for module-like structures can find it. Validation checks include plausible name strings, code pointers into kernel memory, and dependency links to other modules.

### 2.2 Windows driver objects

Windows represents kernel-mode code through driver objects and module structures. A tool enumerates these to list loaded drivers with names and base addresses. Driver objects are also reachable through handles in user-mode processes, which gives an independent check. A driver object usually has a path to a file on disk, which can be hashed and checked for a signature.

A driver loaded from an unexpected path or with no path is a screen. Legitimate drivers can be loaded from installation directories, so the path must be judged against the system role. Built-in components may have no file path.

### 2.3 Code regions and function pointers

Each module occupies a code region in kernel memory. A forensic tool can compare the system call table and other function pointer tables against module ranges. An entry pointing inside a known module is normal. An entry pointing to an unlisted region is a screen for a hook. Some operating systems legitimately patch functions, so state that alternative.

### 2.4 Signed and unsigned modules

Many systems require drivers to be signed before loading. A valid signature supports legitimacy but does not prove safety; a signed driver can be vulnerable or misused. An unsigned driver may be legitimate on a system that permits it or may be malicious. Signature status is one input, not a verdict. Verify signatures on disk evidence and record the policy of the target system.

### 2.5 Hidden modules and rootkits

A rootkit can unlink a module from the list while keeping its code active. Detection compares the list with code regions and with function pointer tables. A module present as code but absent from the list is a strong screen. It may be a hidden rootkit or a leftover from an unloaded module. Cross-check with driver objects, handles, and file evidence.

The following diagram shows the sources for module enumeration and the comparison step. The mismatch branches are where rootkit screens arise.

```mermaid
flowchart TD
  A["Kernel region in image"] --> B["Module or driver list"]
  A --> C["Scan for module structures"]
  B --> D["Listed modules"]
  C --> E["Candidate modules"]
  D --> F["Compare sets"]
  E --> F
  F -->|Listed only| G["Possible list artifact"]
  F -->|Candidate only| H["Possible hidden module"]
  D --> I["Check code regions"]
  I --> J["Detect hooks in function tables"]
  H --> K["Validate and correlate"]
```

The diagram shows that disagreement between list and scan is a lead. Validation and correlation are required before calling a hidden module malicious.

## 3. Forensic Analysis: Interpreting Module Evidence

### 3.1 Observation

Observations are module names, base addresses, sizes, paths, and list or scan source, with symbol set recorded. A module name with no file path is an observation. A candidate found only by scanning is an observation. A system call entry pointing outside known modules is an observation. Do not label any as malicious in the observation section.

### 3.2 Interpretation

Interpretation asks whether the module set is normal for the system and whether any code is unexplained. An unlisted module may be a rootkit or a stale entry. An unexpected path may be a legitimate third-party driver or a malicious payload. A hook may be legitimate patching or malicious redirection. Each interpretation needs alternatives and support from file hashes, signatures, configuration, and other memory artifacts.

### 3.3 Assumption

Assumptions include trusting the module list, assuming unsigned means malicious, and assuming a hook is malicious. Test against system policy and baselines. State untested assumptions as uncertainty.

### 3.4 Supported and unsupported conclusions

Supported: a module with given name and region existed at capture time. Unsupported: that it performed any action, that it was loaded by a person, that its file is currently available, or that a hook was malicious. Module evidence is structural; behavior needs corroboration.

### 3.5 Reliability and correlation

Reliability is high for list entries when symbols match and the kernel is intact, lower for scanned candidates and paths. Correlate with driver files on disk and their hashes, with service and configuration records, with process handles to driver objects, and with function pointer tables. Agreement across sources turns a module from a name into a supported finding.

## 4. Practical Implementation: Listing and Validating Modules

### 4.1 Objective and dependencies

The goal is to list kernel modules from an authorized image and screen for unusual names or missing paths. The tool is Volatility 3 with matching symbols. Confirm plugin names from current documentation because availability changes.

Listing Linux kernel modules:

```bash
python -m volatility3 -f /lab/sample.mem linux.lsmod
```

Expected output is a table of module names and base addresses where supported. Interpretation: compare against a known-good list for the kernel version. Common errors include a missing symbol table or wrong kernel base. The image is read only.

### 4.2 Windows drivers for comparison

```bash
python -m volatility3 -f /lab/sample.mem windows.modules
```

Expected output is a table of loaded kernel modules or drivers with names and paths. Interpretation: review paths outside standard directories and entries without a path. The plugin reports symbols and structures, not trust.

### 4.3 Screening module names in Python

This script reads a module export and flags names that contain unusual characters or common obfuscation patterns. It uses standard library only.

```python
import csv
from pathlib import Path

source = Path("/lab/out/modules.csv")
markers = ("temp", "tmp", "appdata", "random")
for row in csv.DictReader(source.open(newline="", encoding="utf-8")):
    name = row.get("Name", "")
    path = row.get("Path", "")
    combined = (name + " " + path).lower()
    if any(m in combined for m in markers):
        print("REVIEW_MODULE", name, path)
```

The script checks names and paths for screening markers and prints matches. Expected output is zero or more lines. Interpretation: a marker is a lead, not a finding. Third-party drivers often contain such words legitimately. Validation label: `NOT_TESTED`.

## 5. Advanced: Hooks, Rootkits, and Scale

### 5.1 Detecting hooks

Compare function pointer tables with module code ranges. An entry outside known modules is a screen. Also compare code bytes in memory with the file on disk; a difference can indicate patching or legitimate hotpatching. Record both explanations and seek corroboration from behavior and configuration.

### 5.2 Rootkit investigations

A rootkit may hide processes, files, and connections as well as itself. Start with module analysis, then check process lists against scans, file system enumeration against file objects, and network structures against logs. A chain of independent discrepancies is much stronger than one. [[Kernel-Objects]] and [[Malware-Detection-in-Memory]] provide supporting methods.

### 5.3 Automation and baselines

Fleet analysis compares module sets against clean baselines for each kernel version. Alert on new or unlisted modules and on modules with no file path. Normalize by name and hash. Require analyst review because legitimate updates change baselines. Store symbol files and hashes with outputs.

### 5.4 Anti-forensic considerations

An attacker can unlink a module, overwrite its structure, or remove its file. A scan may still find code, but absence does not rule out activity. Combine memory findings with logs, configuration, and disk evidence. State limits explicitly.

### 5.5 Research and validation

Module structures and kernel protections change across versions. Validate enumeration on a clean image from the same build and test hidden-module detection in a laboratory with a known sample. Keep symbol files. Test new heuristics against benign systems before use.

## Worked Kernel Module Scenario

Consider an image from a laboratory system where a module appears in a code scan but not in the module list. The case question is whether a kernel rootkit hid the module. The analyst validates the candidate before interpreting it.

### Validating the candidate

The analyst checks the candidate's name string, code pointers, and dependency links. Code pointers should land in the kernel region, and dependencies should refer to known modules. A failure rejects the candidate. A pass promotes it to an accepted candidate. The analyst records each check with the symbol set used.

### Comparing sources

The candidate is compared with the module list, with driver objects, and with handles from user processes. A module present as code but absent from the list is a strong screen. A handle from a suspicious process to a related driver object adds a user-kernel link. Function pointer tables are checked for entries pointing into the candidate's code region. Each source is logged separately.

### Considering alternatives

The analyst lists explanations: a hidden rootkit, a module unloaded while code remained mapped, a built-in component with no list entry, and a scanning false positive. A candidate with valid code, active function pointers, and no file is harder to explain as benign. A candidate with stale pointers and no references is likely residual. The analyst states which explanation is favored.

### Reporting

The report gives the candidate's fields and validation results as observations. Interpretation is presented with alternatives and confidence. It does not claim that an attacker installed the module or that it performed any action. The acquisition method, tool versions, symbol source, and image hash are recorded.

## Common Errors and Misconceptions

- Treating a scan candidate as a loaded module without validation.
- Assuming absence from a list proves hiding. Built-in code has no list entry.
- Assuming a hook is malicious. Legitimate patching exists.
- Trusting a module name as proof of identity. Verify with a file hash where possible.
- Ignoring kernel protections. They can change what an image shows.
- Skipping symbol validation. Module structures differ across kernel versions.

## Validation Notes

Validate module enumeration and scanning on a clean image of the same build. Test hidden-module detection on a controlled sample with a known module. Keep symbol files and output hashes. A heuristic that flags a clean kernel is a false-positive source and must be adjusted.

## Summary

Kernel modules run with full privileges and are therefore high-value forensic artifacts. Linux exposes them through a module list, Windows through driver objects and module structures. Scanning can find hidden modules, but validation is essential because unloaded modules also leave traces. Correlate names and paths with disk files, hashes, signatures, configuration, and function pointer tables. The next note focuses on Windows driver analysis specifically.

## References

- [Linux Insides](https://0xax.gitbooks.io/linux-insides/) — Kuznetsov. Accessed 2026-11-27.
- [Microsoft Learn: Kernel-mode drivers](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/what-is-a-driver-) — Microsoft. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
- [MITRE ATT&CK: Rootkit](https://attack.mitre.org/techniques/T1014/) — MITRE. Accessed 2026-11-27.
