---
title: Driver Analysis
aliases:
  - Windows Driver Analysis
  - Kernel Driver Artifacts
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

# Driver Analysis

> [!info]+ Key idea
>
> Drivers are kernel-mode code that manage devices and extend the kernel. A driver object in memory reveals its name, path, and code, which can be checked against files on disk and signatures, but a missing path or hidden object needs careful interpretation.

Driver analysis examines the kernel-mode code loaded on a Windows system. Drivers run with full privileges and can interact directly with hardware and kernel structures. Legitimate drivers are essential for a working system, and malicious drivers are a powerful tool for attackers because they can hide processes, intercept calls, and bypass protections. A memory image contains driver objects and their code, giving an examiner a way to inventory kernel-mode software at capture time.

This note explains what driver objects contain, how they are recovered, how to verify them against disk files and signatures, and which patterns deserve attention. It follows [[Kernel-Modules]] and connects to [[Kernel-Objects]], [[Malware-Detection-in-Memory]], and [[Code-Injection-Indicators]].

## 1. Fundamentals: What a Driver Is

### 1.1 A working definition

A driver is kernel-mode software that manages a device or provides a kernel service. Windows loads drivers from files, usually with a `.sys` extension, into kernel memory. The kernel creates a driver object for each loaded driver and records its name, entry points, and associated devices. A forensic tool reads these objects to list loaded drivers.

Drivers differ from user applications. They run in kernel mode with no memory protection between them and the kernel. A flaw in a driver can compromise the whole system. This is why driver signing and validation are common defenses.

### 1.2 Why driver analysis matters

Drivers matter for three reasons. First, a malicious driver can hide other artifacts, so finding it may explain why other analysis produced odd results. Second, a driver object can link to a file path that can be hashed and checked against a trusted baseline. Third, driver code regions can be compared with function pointer tables to find hooks.

Driver analysis also supports attribution of kernel-level behavior. A process holding a handle to a driver object shows a link between user and kernel components. A driver loaded at a time that matches an incident is more relevant than one loaded at boot.

### 1.3 A simple example

An image shows a driver named like a network filter but loaded from a user-writable directory. The examiner observes the name, path, and code region. The interpretation might be a malicious filter driver. Alternatives include a legitimate third-party security product installed by an administrator. Checking the file hash, signature, service configuration, and network behavior decides which explanation is stronger.

### 1.4 Core terminology

- A driver object is the kernel structure representing a loaded driver.
- A driver file is the `.sys` file from which the driver was loaded.
- An entry point is a function in the driver that the kernel calls.
- A device object represents a device managed by a driver.
- Driver signing is a digital signature that can be verified against a trusted authority.
- A filter driver attaches to an existing driver stack to intercept operations.

> [!note+] Signed is not proof of safe
>
> A valid signature shows the file was signed by the named authority. It does not prove the driver is safe or intended. An unsigned driver may be legitimate on a system that allows it. Judge with policy and baselines.

## 2. Technical Internals: Objects, Files, and Hooks

### 2.1 Driver objects in memory

A driver object records the driver name, a pointer to its code region, entry points, and links to device objects. A forensic tool reads these using symbol data for the Windows build. The object name is often the driver's internal name, which may differ from the file name. A full path may be available from related module structures.

The kernel may unload a driver, but its object can remain until references are released. A driver object without a matching code region may be stale. Validate with pointers and with the module list before drawing conclusions.

### 2.2 Recovering driver paths

A driver path may come from a loaded module structure rather than the driver object itself. A tool combines these sources. A path that points to a standard system directory is common. A path in a temporary or user directory is a screen. A missing path may mean the file was deleted after loading, the driver is built in, or the structure is incomplete. Each explanation needs checking.

### 2.3 File verification and signatures

When disk evidence is available, the driver file can be extracted and hashed. The hash can be compared with a baseline or a known-good list. A digital signature can be checked if the file retains it. The memory path and the disk file are different evidence sources with different collection times, so record both. A hash match supports correlation; it does not prove who installed the driver.

### 2.4 Driver code and hooks

A driver occupies a code region in kernel memory. A tool can compare function pointer tables with driver ranges. An entry pointing to an unlisted region is a screen for a hook. Compare code bytes in memory with the file on disk; a difference may indicate patching. Legitimate hotpatching and security products also modify code, so list that alternative.

### 2.5 Handles and services

User-mode processes can hold handles to driver objects. A handle from an unexpected process is a screen for user-kernel interaction. Driver configuration often lives in registry service entries, which may be visible in registry objects in memory or in disk registry evidence. Linking a driver object, a handle, and a service configuration forms a stronger chain.

The following diagram shows the sources for driver analysis. The convergence on a verified finding is the goal.

```mermaid
flowchart TD
  A["Driver object in memory"] --> B["Name and code region"]
  A --> C["Associated device objects"]
  B --> D["Driver path from module structures"]
  D --> E["Find file on disk evidence"]
  E --> F["Hash and check signature"]
  B --> G["Compare function pointers"]
  C --> H["Handles from processes"]
  F --> I["Corroborated assessment"]
  G --> I
  H --> I
```

The diagram shows that memory alone gives the object and code, while corroboration comes from disk, handles, and function tables. Each independent source adds confidence.

## 3. Forensic Analysis: Interpreting Driver Evidence

### 3.1 Observation

Observations are driver names, code base addresses, paths, device objects, and handles, with the tool and symbol set recorded. A driver loaded from a writable directory is an observation. A function pointer outside known driver ranges is an observation. A handle from a user process to a driver object is an observation. Do not attach intent in the observation section.

### 3.2 Interpretation

Interpretation asks whether the driver set is normal for the system. An unexpected path may be a third-party product or a malicious driver. A hook may be a security product or a rootkit. A missing file may be a deleted payload or a built-in component. Each interpretation needs alternatives and support from hashes, signatures, configuration, and behavior.

### 3.3 Assumption

Assumptions include trusting the path string, assuming unsigned means malicious, and assuming a hook is malicious. Test against policy and baselines. State untested assumptions as uncertainty.

### 3.4 Supported and unsupported conclusions

Supported: a driver object with given name and code region existed at capture time. Unsupported: that the driver performed any action, that a person installed it, that the file at the path is unchanged, or that a hook was malicious. Structural evidence needs behavioral corroboration for stronger claims.

### 3.5 Reliability and correlation

Reliability is high for driver objects when symbols match, moderate for paths, and lower for stale objects. Correlate with driver files, hashes, signatures, service registry entries, handles, and function tables. A driver with a valid file, a trusted hash, a normal configuration, and no hooks is low risk. A driver with a missing file, an unusual path, and hooks is higher risk.

## 4. Practical Implementation: Listing Drivers

### 4.1 Objective and dependencies

The goal is to list kernel drivers from an authorized Windows image and screen their paths. The tool is Volatility 3 with matching symbols. Confirm plugin names from current documentation.

Listing drivers:

```bash
python -m volatility3 -f /lab/sample.mem windows.driverscan
```

Expected output is a table of driver objects with names and addresses where supported. Interpretation: compare names and paths with a known-good baseline. Common errors include plugin unavailability and symbol mismatch. The image is read only.

### 4.2 Screening driver paths in Python

This script reads a driver export and flags paths outside common system directories. It uses standard library only.

```python
import csv
from pathlib import Path

source = Path("/lab/out/drivers.csv")
system_prefixes = ("\\system32\\drivers", "\\windows\\system32")
for row in csv.DictReader(source.open(newline="", encoding="utf-8")):
    path = row.get("Path", "")
    if not any(prefix in path.lower() for prefix in system_prefixes):
        print("PATH_REVIEW", row.get("Name", ""), path)
```

The script checks each driver path against system prefixes and prints those needing review. Expected output is zero or more lines. Interpretation: third-party drivers legitimately load from program directories. A path is a screen, not a finding. Validation label: `NOT_TESTED`.

### 4.3 Verifying against disk evidence

A driver path found in memory can guide extraction of the file from disk evidence. Hash the extracted file and compare with a baseline or known-good list. Record that the memory path and disk file were collected from different sources at different times. Do not claim the file was unchanged between times without evidence.

## 5. Advanced: Rootkits, Correlation, and Scale

### 5.1 Rootkit-oriented analysis

A malicious driver may hide processes and files. When other artifacts suggest hiding, examine drivers for unlisted or unusual code. Compare driver code regions with function pointer tables and check process lists against scans. A chain of independent discrepancies supports a rootkit hypothesis more strongly than any single gap.

### 5.2 User-kernel links

A process handle to a driver object or device shows a channel between user and kernel components. An unexpected process with such a handle may be the user-mode controller of a malicious driver. Correlate with process tree, command line, network connections, and file handles. [[Handle-Analysis]] provides the method.

### 5.3 Automation and baselines

Fleet analysis compares driver sets against baselines for each hardware and software role. Alert on new drivers, missing paths, and unusual hashes. Normalize by name and hash. Require analyst review because legitimate updates and hardware changes alter driver sets. Store symbol files and hashes with outputs.

### 5.4 Anti-forensic considerations

An attacker can unload a driver, delete its file, or forge its name. Memory may still hold the code or a stale object. Absence of a driver entry does not rule out kernel-level activity. Combine with logs, configuration, and other memory artifacts.

### 5.5 Research and validation

Driver structures and signing policy change across Windows versions. Validate enumeration on a clean image of the same build. Test detection of hidden drivers in a laboratory with a known sample. Keep symbol files. Test new heuristics against benign systems before use.

## Worked Driver Scenario

Consider an image from a workstation whose role is known and whose clean baseline is available. The case question is whether a driver with an unusual path is malicious. The analyst works from the driver object outward and records each source separately.

### Establishing the expected set

The analyst lists loaded drivers and compares them with the baseline for the same build and role. Drivers present in the baseline are set aside unless other evidence points at them. A driver absent from the baseline becomes a candidate. Its name, path, code base address, and associated device objects are recorded with the plugin and symbol set used.

### Verifying the file

A path in memory is a recorded string. The analyst searches disk evidence for the corresponding file, extracts it to a working area, and computes a hash. If the file matches a signed baseline, the candidate is downgraded. If no file exists, the possibilities include a deleted payload, a renamed file, a built-in component, and a stale object. Each is listed and tested where possible. A hash match supports correlation but does not prove who installed the driver.

### Checking behavior

The analyst looks for handles to the driver object from user processes and compares function pointer tables with the driver's code region. A handle from an unexpected process or a pointer outside known modules raises concern. A security product may produce both legitimately, so the process role and signature are considered. Memory findings are correlated with service configuration and logs stored on disk.

### Reporting

The report states that a driver with a given name and path was loaded at capture time, that its file did or did not match a baseline, and which behavioral signals were present. It lists alternatives and gives confidence. It does not claim that the driver performed harmful actions or that a person installed it. The acquisition method, tool versions, symbol source, and image hash are recorded.

## Common Errors and Misconceptions

- Assuming unsigned means malicious. Policy varies by system and version.
- Trusting the path string. It may be stale, forged, or refer to a deleted file.
- Treating a hook as proof. Legitimate hotpatching and security tools modify code.
- Ignoring built-in code. Some kernel code never appears as a loaded driver.
- Overstating a negative result. A driver may have been unloaded before capture.
- Skipping the baseline. Without a role-appropriate baseline, unusual is undefined.

## Defensive Use

A driver finding can inform defense. An organization may verify signatures, restrict who can load drivers, and monitor handles to driver objects from unexpected processes. Recommendations should be general and tied to policy. The report should not name an individual as responsible based on memory evidence alone.

For validation, test the enumeration and screening on a clean image of the same build. Keep the symbol file and tool versions. A heuristic that raises an alert on a clean image is a false-positive source and must be adjusted before use in casework.

## Summary

Drivers are kernel-mode code represented by driver objects in memory. They can be listed, their paths checked against disk files and signatures, and their code compared with function pointer tables. Missing paths, unusual directories, and hooks are screens that need alternatives and corroboration. The strongest findings link driver objects to files, handles, configuration, and behavior. The next note turns to command history artifacts.

## References

- [Microsoft Learn: Kernel-mode drivers](https://learn.microsoft.com/en-us/windows-hardware/drivers/gettingstarted/what-is-a-driver-) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Driver signing](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/driver-signing) — Microsoft. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [MITRE ATT&CK: Rootkit](https://attack.mitre.org/techniques/T1014/) — MITRE. Accessed 2026-11-27.
