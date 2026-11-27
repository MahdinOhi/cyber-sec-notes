---
title: Kernel Objects
aliases:
  - Executive Objects in Memory
  - Kernel Pool Objects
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

# Kernel Objects

> [!info]+ Key idea
>
> Kernel objects are the structures the operating system uses to represent resources. They carry type information and names, and scanning for them can find objects hidden from ordinary lists, but freed objects can look valid and need careful validation.

The kernel represents resources as objects. Files, processes, threads, registry keys, drivers, mutexes, and sockets are all objects managed by kernel components. Each object has a header with type and reference information and a body with type-specific data. A memory image contains these objects in kernel pools. A forensic tool can read them through lists, through handle tables, or by scanning for signatures.

Kernel object analysis matters because it gives an examiner a source independent of user-mode lists. An attacker who unlinks a process from a list cannot remove the object from memory while it is still in use. Scanning can recover it. The same capability creates risk: a freed object may still be present and look like a live one. This note explains object structure, recovery methods, validation, and interpretation. It follows [[Handle-Analysis]] and connects to [[Kernel-Modules]], [[Driver-Analysis]], and [[Process-Enumeration]].

## 1. Fundamentals: What a Kernel Object Is

### 1.1 A working definition

A kernel object is a structure in protected memory that represents a system resource. It has a header that records its type and management data, and a body that holds the resource's state. Objects are created and destroyed by kernel components as resources are used. Handles from processes point to them.

Objects are different from logs. They exist to support current operations, and they change as resources are opened and closed. A captured image shows objects that existed at that moment. It does not show objects that were created and destroyed earlier.

### 1.2 Why kernel objects matter

They matter for four reasons. First, they are a source of truth independent of user-mode observations. Second, they can reveal objects hidden from lists. Third, they carry names and types that link to files, registry keys, and processes. Fourth, their presence in pools can indicate activity that left no other trace.

A process found only in a pool scan may be hidden or may be terminated. A driver object with no file may be legitimate or malicious. A registry key object from a sensitive path may show configuration access. Each case needs validation and alternatives.

### 1.3 A simple example

An examiner scans kernel pools and finds a process-like object with a valid identifier and pointers, but it is absent from the process list. The observation is the candidate object and its fields. The interpretation might be direct kernel object manipulation to hide the process. Alternatives include a recently terminated process whose object was not yet reused. Checking threads, handles, and creation times decides which explanation is stronger.

### 1.4 Core terminology

- A pool is kernel memory used for dynamic allocations.
- A pool tag is a short marker recorded with an allocation to identify its type.
- An object header records type and management information.
- An object body holds data specific to the type.
- A reference count records how many users hold the object.
- Direct kernel object manipulation (DKOM) changes object lists to hide resources.

> [!note+] Pool allocation names vary
>
> Pool tags and allocation names are documented for specific builds. Do not assume a tag value from memory. Use symbol data or documented research for the exact operating system version.

## 2. Technical Internals: Object Structure and Scanning

### 2.1 Object headers and bodies

Windows executive objects have a header with fields such as type, reference counts, and a name information structure, followed by a type-specific body. Linux objects such as task structures and inodes have their own headers and links. A tool uses symbol data to locate fields. Because layouts change with builds, an examiner must match symbols to the image.

Object names are stored as strings in kernel memory. A named object appears in the object manager namespace. Unnamed objects can still be reached through handles or internal pointers. A name recovered in memory is a string, not proof that the resource still exists on disk or in the registry.

### 2.2 Kernel pools and tags

Kernel memory is allocated from pools. Each allocation records a tag that helps developers identify leaks and helps examiners recognize object types. Scanning searches pool memory for tags and validates candidates by checking internal consistency. A valid candidate has plausible links, identifiers, and pointers into mapped memory.

Pool scanning is noisy. Tags can appear by chance in unrelated data, and freed allocations may retain their tags. A tool that reports every tag match will produce many false positives. Validation is the essential step: check structure fields, cross-reference with lists and handles, and discard candidates that fail.

### 2.3 List-based versus scan-based recovery

List-based recovery follows kernel lists and is precise when lists are intact. Scan-based recovery finds objects regardless of list membership and can find hidden or freed objects. The two methods produce different sets. A robust analysis runs both and compares. A process in a scan but not a list needs explanation; a process in a list but not a scan may reflect a scanner limitation.

### 2.4 Object types of forensic interest

Common interesting object types include:

- Process and thread objects, for hidden execution.
- Driver objects, for kernel-level code and rootkits.
- File objects, for files held open or deleted.
- Registry key objects, for configuration and persistence.
- Section objects, for shared memory used between processes.
- Synchronization objects, for coordination between components.

Each type requires different interpretation and different cross-checks. Object type detection must come from symbols; a wrong type produces wrong conclusions.

### 2.5 Freed objects and stale data

When an object is freed, its memory may be reused. Until reuse, the old content remains. A scan can find it and a tool may present it as valid. Signs of a freed object include an exit time, a zero reference count, pointers to unmapped memory, or values that conflict with other structures. An examiner should label such candidates as possible residual objects and avoid treating them as live resources.

The following diagram shows the paths to objects and the validation step. It emphasizes that scanning produces candidates, not findings.

```mermaid
flowchart TD
  A["Kernel pools in image"] --> B["Scan for tags and signatures"]
  B --> C["Candidate objects"]
  C --> D["Validate fields and pointers"]
  D --> E["Accepted objects"]
  A --> F["Kernel lists"]
  F --> G["Listed objects"]
  E --> H["Compare with listed objects"]
  G --> H
  H --> I["Agreement increases confidence"]
  H --> J["Differences need explanation"]
```

The diagram shows that agreement between scan and list results is the main confidence builder. Differences are questions, not conclusions. Validation filters false positives before comparison.

## 3. Forensic Analysis: Interpreting Object Evidence

### 3.1 Observation

Observations are object types, names, identifiers, pointers, and the source method, with the tool and symbol set recorded. A candidate process object with fields matching a valid structure is an observation. A driver object with a name but no file path is an observation. Do not assign intent in the observation section.

### 3.2 Interpretation

Interpretation asks what the object implies in context. An object hidden from a list may indicate manipulation or normal termination. A file object with a deleted path may indicate anti-forensic deletion or normal installer behavior. A synchronization object shared by suspicious processes may indicate coordination. Each interpretation needs alternatives and support from handles, modules, network state, and disk evidence.

### 3.3 Assumption

Assumptions include treating scanned objects as live, trusting names, and assuming hidden objects are malicious. Test with validation checks and cross-source evidence. State untested assumptions as uncertainty.

### 3.4 Supported and unsupported conclusions

Supported: an object with given type and fields existed in memory at capture time. Unsupported: that it was active, that a person created it, that its name reflects current disk state, or that it was hidden deliberately. Object evidence is structural and must be combined with behavioral evidence for stronger claims.

### 3.5 Reliability and correlation

Reliability is high for objects found by both list and scan with consistent fields. It falls for scan-only candidates, stale objects, and symbol mismatches. Correlate with handle tables, process lists, module lists, file system evidence, and registry evidence. Agreement across independent sources turns a candidate into a supported finding.

## 4. Practical Implementation: Scanning and Comparing Objects

### 4.1 Objective and dependencies

The goal is to scan kernel objects from an authorized image and compare with list-based results. The tool is Volatility 3 with matching symbols. Plugin names and availability change by version; confirm from current documentation.

Running a process scan:

```bash
python -m volatility3 -f /lab/sample.mem windows.psscan
```

Expected output is a table of candidate process objects with identifiers and names. Interpretation: compare with the list-based process table. Candidates absent from the list need validation. Common errors include symbol mismatch and plugin unavailability. The image is read only.

### 4.2 Validating candidates in Python

This script reads two exports and reports identifiers found only by scanning. It uses standard library only.

```python
import csv
from pathlib import Path

def ids(path):
    result = set()
    with Path(path).open(newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            value = row.get("PID", "")
            if value.isdigit():
                result.add(value)
    return result

listed = ids("/lab/out/pslist.csv")
scanned = ids("/lab/out/psscan.csv")
for value in sorted(scanned - listed):
    print("SCAN_ONLY_CANDIDATE", value)
```

The script parses identifiers from both exports and prints those found only by scanning. Expected output is zero or more lines. Interpretation: a scan-only candidate may be hidden, terminated, or a false positive. Validation label: `NOT_TESTED`.

### 4.3 Recording validation decisions

For each candidate, the examiner should record which fields were checked, which lists were compared, and why the candidate was accepted or rejected. This record is the difference between a reproducible finding and an unverified claim. Store it with the tool version and symbol file used.

## 5. Advanced: Rootkits, Correlation, and Scale

### 5.1 Rootkit detection

Rootkits modify kernel structures to hide processes, drivers, and files. Detection relies on comparing multiple sources: process lists versus scans, module lists versus executable regions, file system enumeration versus file objects. A discrepancy is a screen for manipulation, not proof, because legitimate termination also produces discrepancies.

### 5.2 Correlation with handles and modules

A process object hidden from a list may still be referenced by a handle in another process. A driver object absent from a module list may still be mapped in kernel memory. Handle analysis and module analysis provide independent confirmation. [[Handle-Analysis]] and [[Kernel-Modules]] extend these checks.

### 5.3 Automation at scale

Fleet analysis compares object sets against baselines. Alert on scan-only objects and on objects with unusual names or types. Normalize by type and identifier. Require analyst review because false positives are common. Store tool versions, symbol files, and hashes with each output.

### 5.4 Anti-forensic limitations

An attacker can overwrite freed objects, forge tags, or manipulate the pool structure. A scan then finds nothing or finds misleading data. Absence of an object is not proof of absence of activity. Combine memory findings with logs and disk evidence to reduce blind spots.

### 5.5 Research and validation

Object layouts and pool structures change between builds. Validate scanning on a clean image and an image with a known hidden object in a laboratory. Keep symbol files. Test new signatures against benign data before relying on them.

## Worked Object Scenario

Consider an image in which a process-like object is found by scanning but is absent from the process list. The case question is whether it is a hidden running process or a terminated object. The analyst validates the candidate before interpreting it.

### Validating the candidate

The analyst checks the candidate's internal fields. Pointers should land in mapped memory, identifiers should be plausible, and times should be consistent. A validation failure rejects the candidate. A validation pass promotes it to an accepted candidate, not yet a finding. The analyst records each check and its result with the tool and symbol set used.

### Comparing sources

The accepted candidate is compared with the list-based process set. It is also compared with thread objects and handle tables. Active threads whose owning pointer leads to the candidate support a live process. A handle from another process to the candidate supports the same conclusion. A candidate with an exit time and no threads is likely residual.

### Considering alternatives

The analyst lists explanations for the discrepancy: direct kernel object manipulation, normal termination with an unreused object, a list-walk failure, and a scanning false positive. Each is tested where possible. A candidate supported by threads and handles is harder to explain as residue. A candidate with no supporting artifacts remains uncertain.

### Reporting

The report gives the candidate's fields as observations and the validation results as tests. Interpretation states which explanation is favored and which alternatives remain. It does not claim that an attacker hid the object or that a person used it. The acquisition method, tool versions, symbol source, and image hash are recorded.

## Common Errors and Misconceptions

- Treating every scan hit as an object. Tags occur by chance in unrelated data.
- Treating a valid-looking object as live. Freed objects keep their fields until reused.
- Assuming a list discrepancy proves hiding. Termination and tool limits produce the same shape.
- Trusting names without verification. Object names are strings in memory.
- Ignoring handle and thread evidence. These provide independent confirmation.
- Skipping symbol validation. Object layouts differ across builds.

## Validation Notes

Validate scanning on a clean image and record how many candidates fail validation. Test on a laboratory image with a known hidden object. Keep symbol files and output hashes. A scanning method that produces many residual candidates needs strict validation rules before its output supports a finding.

## Summary

Kernel objects are the kernel's representations of resources, stored in protected pools with type headers and names. Scanning can find objects hidden from lists, but validation is essential because freed objects look valid. Compare list and scan results, correlate with handles and modules, and report differences as questions. The next note focuses on kernel modules, a specific object type with high forensic value.

## References

- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Microsoft Learn: Kernel objects](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/kernel-objects) — Microsoft. Accessed 2026-11-27.
- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
- [MITRE ATT&CK: Rootkit](https://attack.mitre.org/techniques/T1014/) — MITRE. Accessed 2026-11-27.
