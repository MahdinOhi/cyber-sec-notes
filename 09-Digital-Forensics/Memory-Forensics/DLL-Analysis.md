---
title: DLL Analysis
aliases:
  - Dynamic Link Library Analysis
  - Windows DLL Artifacts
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

# DLL Analysis

> [!info]+ Key idea
>
> Dynamic-link libraries are the Windows modules that supply most code to a process. Their loader entries reveal base addresses and paths, and comparing those entries with memory regions exposes injected or unloaded code.

A dynamic-link library (DLL) is a file containing code and data that a Windows program loads when needed. Nearly every Windows process uses DLLs, from core system libraries to application components. Because DLLs supply the code a process runs, their loaded list is a strong baseline for deciding what is normal. A DLL loaded from an unexpected directory, a DLL that is missing from disk, or executable memory with no DLL entry can all be important findings.

This note explains how Windows records DLLs in memory, how an examiner reads and verifies them, and which patterns deserve attention. It follows [[Loaded-Modules]] and connects to [[Code-Injection-Indicators]], [[Shared-Libraries]], and [[Malware-Detection-in-Memory]].

## 1. Fundamentals: What a DLL Is

### 1.1 A working definition

A dynamic-link library is a library that a program loads at run time rather than embedding in its executable file. The loader maps the DLL's code into the process's address space and records the load in a structure. Several processes can use the same DLL, with one physical copy of the code mapped into each address space.

DLLs provide shared functions such as file operations, graphics, networking, and encryption. They also allow applications to extend themselves through plugins. This flexibility is useful and is also attractive to attackers, because code can be loaded into a process without changing its main executable.

### 1.2 Why DLL analysis matters

DLL analysis answers several questions. Which libraries did a process use? Were any loaded from unusual locations? Does every executable region belong to a known DLL? Did a DLL appear in memory but not on disk? Each answer narrows the interpretation of a process. A process that loads only standard system DLLs looks different from one that loads a DLL from a temporary directory.

DLLs are also central to common attack techniques. Side-loading places a malicious DLL where an application will find it before the legitimate one. Reflective loading maps a DLL without using the standard loader, so no list entry appears. Process hollowing replaces a process's image while keeping its name. Each technique leaves a different trace in DLL structures.

### 1.3 A simple example

A text editor loads a DLL from its installation directory. The DLL's path and base address appear in the loader list. A tool also shows an executable region at a different address with no DLL entry. The examiner observes both. The interpretation might be generated code or injected code. Checking the region's bytes and the process's threads decides. The DLL list makes the unexplained region visible.

### 1.4 Core terminology

- A DLL list is the loader's record of loaded dynamic-link libraries in a process.
- A base address is where a DLL's code starts in the process's virtual space.
- Side-loading is tricking an application into loading a malicious DLL from an unintended location.
- Reflective loading maps a DLL into memory without standard loader calls.
- DLL hollowing or process hollowing replaces a process's loaded image with other code.
- A forwarded export is a function that a DLL delegates to another library.

> [!note+] Path and name are strings
>
> A DLL path stored in memory is a string the loader recorded. It can be changed by a program. Verify it against disk files and hashes before treating it as proof of which file was loaded.

## 2. Technical Internals: Loader Structures and Regions

### 2.1 The loader list in memory

On Windows, each process's process environment block points to loader data that contains lists of loaded modules. Each entry records a base address, an image size, a full path, and links to neighboring entries. A forensic tool reads these entries using symbol data for the exact Windows build. Volatility 3 presents them through module and DLL related plugins.

The list records what the loader knows. It does not necessarily include code mapped by other means. It can also contain entries for modules that were unloaded but not yet removed. Comparing with region descriptors from page tables is therefore essential.

### 2.2 Base addresses and loaded order

DLLs are placed at base addresses chosen with address space layout randomization. The order of entries in the loader list often reflects load order, but this is an implementation detail and should not be treated as a reliable timeline. An examiner can use load times when a tool provides them, and should state the source.

A DLL's base address lets the examiner map a thread start address or a suspicious code region to a specific library. Relative offsets inside a DLL are stable across processes, so a function at a given offset can be compared across images even when base addresses differ.

### 2.3 Side-loading and search order

Windows resolves a DLL name by searching a defined set of locations. If an application requests a DLL by name without a full path, the search order can include the application's directory before system directories. An attacker who can place a file in that directory may cause it to be loaded. In memory, the result is a DLL path outside the expected system location. This is a screen, not proof, because applications legitimately load private DLLs from their own directories.

### 2.4 Reflective loading and unbacked DLLs

Reflective loading maps a DLL into memory and resolves its imports without calling the standard loader. The code appears as an executable private region with no DLL list entry. A tool that trusts the loader list will miss it. Detection relies on enumerating executable regions and checking whether each belongs to a known module. The region may still contain a portable executable (PE) header and recognizable import names, which supports interpretation.

### 2.5 Hollowing and mismatched image paths

In process hollowing, a legitimate process is started in a suspended state, its image is replaced with other code, and execution resumes. The process name may remain legitimate while the code belongs to something else. Memory analysis can reveal a mismatch between the recorded image path and the code in memory, an unbacked executable region, or a DLL list that does not match the expected set for that process.

The following diagram shows how the DLL list compares with regions and disk files. The mismatch branches are where analysis focuses.

```mermaid
flowchart TD
  A["Process environment block"] --> B["Loader list entries"]
  B --> C["DLL paths and base addresses"]
  A --> D["Page table regions"]
  D --> E["Executable private regions"]
  C --> F{"Region covered by DLL"}
  E --> F
  F -->|Yes| G["Expected mapped code"]
  F -->|No| H["Unbacked executable code"]
  C --> I["Verify path on disk"]
  I --> J["Hash and compare with baseline"]
  H --> K["Inspect header imports and threads"]
```

The diagram shows three checks: list coverage, path verification, and content inspection. Agreement lowers risk; disagreement raises it. Each branch produces observations that must be interpreted with alternatives.

## 3. Forensic Analysis: Interpreting DLL Evidence

### 3.1 Observation

Observations are DLL paths, base addresses, sizes, and the executable regions found in the process. Record the plugin and symbol set. A DLL loaded from a user-writable directory is an observation. An executable region outside all DLL ranges is an observation. A DLL path with no matching file on disk is an observation. Do not label any of them as malicious in the observation section.

### 3.2 Interpretation

Interpretation asks what the pattern suggests. An unexpected path may be a private plugin or a side-loaded payload. An unbacked region may be generated code or reflective loading. A missing file may mean the DLL was deleted after loading or that the path string is stale. Each interpretation needs a benign alternative and support from other artifacts such as threads, handles, and network connections.

### 3.3 Assumption

Assumptions include trusting the path string, assuming the loader list is complete, and assuming an unbacked region is malicious. Test these with region comparison and disk verification. State untested assumptions as uncertainty.

### 3.4 Supported and unsupported conclusions

Supported: a DLL entry with given path and base address existed at capture time. Unsupported: that the file currently at that path is the same file, that the DLL was loaded by a user action, or that an unbacked region was necessarily injected. A DLL list is the loader's view, not an independent record of disk truth.

### 3.5 Reliability and correlation

Reliability is high for entries when symbols match and the process is live, lower for path truth and unloaded entries. Correlate with disk files and hashes, with thread start addresses, with handles to files, and with known-good baselines. A DLL from a system directory that matches a signed file is low risk. A DLL from a writable directory with an unbacked executable region and a suspicious network connection is higher risk.

## 4. Practical Implementation: Listing and Screening DLLs

### 4.1 Objective and dependencies

The goal is to list DLLs from an authorized Windows image and screen paths for unusual locations. The tool is Volatility 3 with matching symbols. Confirm plugin names against current documentation.

Listing DLLs:

```bash
python -m volatility3 -f /lab/sample.mem windows.dlllist
```

Expected output is a table of DLLs with process identifiers, base addresses, sizes, and paths. Interpretation: review paths outside system directories and note any DLL with no plausible file. Common errors include a missing symbol table. The image is read only.

### 4.2 Screening writable-looking paths in Python

This script reads a DLL export and flags paths containing user-writable indicators. It uses standard library only.

```python
import csv
from pathlib import Path

source = Path("/lab/out/dlllist.csv")
markers = ("temp", "appdata", "users\\public", "programdata")
for row in csv.DictReader(source.open(newline="", encoding="utf-8")):
    path = row.get("FullPath", "").lower()
    if any(marker in path for marker in markers):
        print("REVIEW_PATH", row.get("PID", ""), row.get("FullPath", ""))
```

The script checks each DLL path for common writable-location markers and prints matches. Expected output is zero or more lines. Interpretation: a writable path is a screening signal, not a finding. Legitimate applications keep private DLLs in user directories. Validation label: `NOT_TESTED`.

### 4.3 Checking a DLL path against disk evidence

When disk evidence is available, a file hash can be compared with a baseline. This is a separate analysis and must be logged as such. The memory path and the disk file belong to different evidence sources with different collection times. Record both hashes and do not imply they were collected together.

## 5. Advanced: Injection, Baselines, and Scale

### 5.1 Detecting reflective loading

Reflective loading leaves no loader entry. Enumerate executable private regions and inspect those not covered by a DLL or module. Look for a portable executable header, import names, and code that references network functions. Correlate with thread start addresses inside the region. A just-in-time compiler is the main benign alternative.

### 5.2 Side-loading investigations

A side-loaded DLL often has the same internal name as a legitimate library but a different path and hash. Compare module names and hashes across processes. A library with the same name loaded from two different paths is a strong screen. Verify signatures on the disk copy where possible.

### 5.3 Automation and baselines

Fleet analysis compares DLL sets against baselines for each process role. Normalize by file name and hash. Alert on new DLLs, unusual paths, and executable regions with no module. Require analyst review because software updates routinely change DLL sets.

### 5.4 Anti-forensic considerations

An attacker can remove a DLL entry from the list, delete the file from disk, or forge the path string. Cross-source checks are the defense: region coverage, disk file existence, thread addresses, and network artifacts. Absence of a DLL entry does not rule out loaded code.

### 5.5 Research and validation

Loader structures change between Windows builds. Validate DLL analysis on a clean image of the same build. Keep symbol files and tool versions. Test any new detection heuristic against both malicious and benign samples before relying on it.

## Worked DLL Scenario

Consider an image with a process that loads a DLL from a user-writable directory. The case question is whether the DLL is legitimate or a side-loaded payload. The analyst works from the loader entry outward and verifies each claim.

### Establishing the entry

The analyst lists DLLs with base addresses, sizes, and full paths, recording the plugin and symbol set. The flagged entry's name and path are noted. The name may resemble a system library while the path points elsewhere, which is a classic side-loading pattern. The analyst does not conclude from the name alone; many applications ship private copies of similarly named libraries.

### Verifying the file

The path is searched in disk evidence. If a file exists, it is extracted to a working area and hashed. The hash is compared with a baseline and a signature check is performed where policy allows. A signed file from the application's own directory is legitimate in many cases. An unsigned file in a temporary directory is a stronger lead. A missing file may mean deletion after loading or a stale path string.

### Comparing with regions and threads

The DLL's base address is compared with executable regions in the process. If the region exists and is covered by the module, the mapping is consistent. An executable region outside all DLL ranges remains a lead. Thread start addresses are checked against the DLL range; a thread starting inside a suspicious DLL links execution to it. Handles to the DLL's file and network connections from the process add context.

### Testing alternatives

The analyst lists benign explanations: a private plugin, a developer build, an application-local copy of a common library, and a restored session. Each is tested with the file hash, signature, process role, and configuration. Only a DLL that remains unexplained after testing supports a stronger interpretation.

### Reporting

The report states the DLL name, path, and base address as observations. It gives the interpretation with alternatives and confidence. It does not claim that the DLL was malicious or that a person loaded it. The acquisition method, tool versions, symbol source, and image hash are recorded.

## Common Errors and Misconceptions

- Assuming a system-looking name means a system file. Check the path and hash.
- Treating a writable path as proof of malice. Applications keep private DLLs there legitimately.
- Ignoring unbacked executable regions. A loader list can be bypassed.
- Trusting the path string without disk verification. It may be stale or forged.
- Comparing absolute base addresses across processes. Use path and relative offsets.
- Skipping symbol validation. Loader structures differ across builds.

## Validation Notes

Validate DLL enumeration on a clean image of the same build. Test path-screening heuristics against legitimate applications with private libraries. Keep the symbol file and output hashes. A heuristic that flags a clean application is a screening aid, not a detection.

## Summary

DLL analysis reads the Windows loader list to learn which libraries a process used and where they were loaded. Comparing entries with executable regions reveals unbacked code, unloaded modules, and unusual paths. Path strings are claims that need disk verification. Interpret mismatches with benign alternatives and corroborate with threads, handles, and network evidence. The next note covers the equivalent shared-library concepts on Linux.

## References

- [Microsoft Learn: Dynamic-link libraries](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-libraries) — Microsoft. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [MITRE ATT&CK: DLL Search Order Hijacking](https://attack.mitre.org/techniques/T1574/001/) — MITRE. Accessed 2026-11-27.
- [MITRE ATT&CK: Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-27.
