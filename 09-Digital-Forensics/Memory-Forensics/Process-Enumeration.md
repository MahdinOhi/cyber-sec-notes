---
title: Process Enumeration
aliases:
  - Enumerating Processes from Memory
  - Process List Analysis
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

# Process Enumeration

> [!info]+ Key idea
>
> Process enumeration finds the processes that existed in a memory image. List-based methods are precise but can be deceived by unlinking; scanning methods find hidden objects but produce false positives. Report both and separate what was observed from what it might mean.

The first question in most memory investigations is what was running. Process enumeration answers it by finding and decoding the kernel objects that represent processes. On Windows these are executive process objects; on Linux they are task structures grouped by shared address space. The method matters because an attacker with kernel privileges can remove a process from a list while it keeps running, and because freed objects can linger in memory and look like live processes.

This note explains the enumeration methods, the fields an examiner can trust, the tests that distinguish running from stale objects, and the limits of the result. It follows [[Windows-Memory-Architecture]] and [[Linux-Memory-Architecture]] and leads into [[Process-Trees]], [[Thread-Analysis]], and [[Malware-Detection-in-Memory]].

## 1. Fundamentals: What Enumeration Produces

### 1.1 A working definition

Process enumeration is the recovery of a list of processes from a memory image, with identifiers, parent identifiers, image names, and creation and exit times where available. The result is a view of the system at capture time. It is not a complete history of every process that ever ran.

A process object is created by the operating system when a process starts and freed when it ends. While it exists, it is linked into lists and referenced by other structures. Enumeration exploits those links. The examiner should remember that the list is a management structure, not an audit log. It shows what the kernel was tracking at one moment.

### 1.2 Why enumeration matters

Every other process-centric artifact depends on it. To read a process's modules, handles, threads, or network connections, a tool must first find the process object and its address space. If enumeration misses a process, all downstream analysis misses it too. If enumeration reports a stale object, downstream analysis may produce misleading data from pages that no longer belong to that process.

Enumeration also answers direct questions. An unexpected process name can focus an investigation. A process with no parent can suggest an orphan or manipulation. A process whose image path points to a temporary directory may warrant a file hash check. Each of these is a screening step, not a conclusion.

### 1.3 A simple example

Consider an image with a process named `svchost.exe` and a process named `update_helper.exe`. Enumeration lists both with identifiers and parents. The tree shows the second was started by a browser. This is an observation. The interpretation that it is unwanted software requires more work: checking the image path, the command line, loaded modules, network connections, and the file on disk. Enumeration starts the chain; it does not finish it.

### 1.4 Core terminology

- A process identifier is a number the operating system assigns to a process.
- A parent identifier links a process to the process that created it.
- A list walk follows links between process objects.
- Pool scanning searches kernel memory for object signatures or tags.
- Direct kernel object manipulation (DKOM) is a technique that unlinks an object to hide it.
- A stale or terminated process object is one that remains in memory after the process ended.

> [!note+] Name what the tool did
>
> Say whether a result came from a list walk, a scan, or both. A process found only by scanning needs a different explanation from one found in a list.

## 2. Technical Internals: How Tools Find Processes

### 2.1 List-based enumeration

A list-based tool follows the kernel's process list from a known head. For each object it reads identifiers, times, image name, and pointers. The method is fast and precise when the list is intact. Its weakness is dependence on the list: unlinking hides a process, and a corrupted pointer can truncate the walk.

List-based results inherit the operating system's own grouping. On Linux, the tool must group tasks by memory descriptor to avoid reporting threads as separate processes. On Windows, the list contains process objects directly and threads are reached through a separate list.

### 2.2 Scanning-based enumeration

Scanning looks for patterns that mark process objects, such as allocation tags or structures with plausible field values. Each candidate is validated by checking internal consistency: pointers should land in mapped memory, identifiers should be in expected ranges, and times should be plausible. Accepted candidates are reported.

Scanning finds objects removed from lists and objects that were freed but not overwritten. The second case is the main source of false positives. A terminated process object can still look valid. An examiner must decide whether a scanned object represents a live process at capture time, which requires cross-checks with threads, handles, and address space structures.

### 2.3 Fields and their reliability

Common fields include process identifier, parent identifier, image name, creation time, exit time, and pointers to threads and address space. Identifiers and names are stable while the object is live. Times come from the system clock and are affected by time zone and drift. Image names may be truncated or derived from a path, so they are weaker evidence than a full image path from loader data.

A process with an exit time set is likely terminated, but the object may still be referenced. A process with no exit time and active threads is a stronger sign of a live process. Cross-check the exit time against the thread list and handle table.

### 2.4 Hidden and unlinked processes

An attacker can unlink a process object from the list while it continues to run. The object remains in memory because other structures reference it. A list walk misses it; a scan finds it. Another screen is to enumerate threads and look for threads whose owning process is absent from the process list. A mismatch is strong evidence of hiding, though a freed object can produce a similar pattern. State both possibilities.

### 2.5 Stale objects and false positives

When a process exits, its object may remain in a pool until memory is reused. Fields can still be plausible. A scan may report it as a process. Distinguishing a stale object from a live one uses exit time, thread state, and page table validity. A stale object's page table pointer may be invalid or point to reused pages. An examiner should label scanned-only results as candidate processes until validated.

The following diagram shows the two enumeration paths and where they converge. It also shows the validation step that separates reliable results from candidates.

```mermaid
flowchart TD
  A["Memory image"] --> B["List walk"]
  A --> C["Pool or signature scan"]
  B --> D["Listed processes"]
  C --> E["Candidate objects"]
  E --> F["Validate fields and pointers"]
  F --> G["Accepted candidates"]
  D --> H["Compare sets"]
  G --> H
  H --> I["Live processes"]
  H --> J["Discrepancies to explain"]
```

The diagram shows that the strongest result comes from comparing both sets. Agreement raises confidence. A process in one set only becomes a question to investigate, not a finding by itself.

## 3. Forensic Analysis: Interpreting a Process List

### 3.1 Observation

Observations are the rows produced by the tool with their source method. For each process, record identifier, parent identifier, image name, times, and whether it came from a list, a scan, or both. A row is a fact about the image, not a claim about a person or about malicious intent.

### 3.2 Interpretation

Interpretation begins when the examiner asks what the rows imply. An unexpected name may indicate a payload, a legitimate tool, or a system component with an unfamiliar name. A missing parent may indicate an orphan, a captured moment during process creation, or hiding. A future time may indicate clock error rather than attacker activity. Each interpretation must be tied to specific observations and paired with an alternative explanation.

### 3.3 Assumption

Assumptions are unstated beliefs that can mislead. Examples include assuming the system clock was correct, assuming every process has a visible parent, or assuming a scanned object is live. Make assumptions explicit and test them against other sources. If an assumption cannot be tested, state it as uncertainty in the report.

### 3.4 Supported and unsupported conclusions

Supported: a process object with given fields existed in the image at capture time. Unsupported: that a person launched it, that it performed any specific action, that it was the only instance, or that it was malicious. Enumeration alone cannot establish intent or actions. It establishes presence and relationships in the captured state.

### 3.5 Reliability and correlation

Reliability rises with agreement between list and scan results, with active threads, and with a valid image path that matches a file on disk. It falls for short-lived processes, for objects found only by scanning, and for images with symbol mismatches. Correlate with logs, file system evidence, and network artifacts. A process found in memory with a matching executable on disk and a log event at its creation time is a much stronger finding than a name in a table.

## 4. Practical Implementation: Enumerating and Comparing

### 4.1 Objective and dependencies

The goal is to enumerate processes from a Windows image with two methods and compare the results. The tool is Volatility 3 with symbols matching the image build. The image is an authorized laboratory sample.

List-based enumeration:

```bash
python -m volatility3 -f /lab/sample.mem windows.pslist
```

Expected output is a table of processes with identifiers, parents, image names, and times. Interpretation: use this as the authoritative list view. Common errors include symbol mismatch, which the tool reports. The command reads a working copy only.

### 4.2 Scanning-based enumeration

Some Volatility 3 installations provide a process scan plugin whose availability depends on the version. Verify the plugin list from official documentation before relying on it.

```bash
python -m volatility3 -f /lab/sample.mem windows.psscan
```

Expected output is a table of candidate process objects. Interpretation: compare identifiers with the list result. A candidate absent from the list needs validation. Limitations: the plugin may not exist in every version, so do not assume it. A scanned candidate may be a terminated process.

### 4.3 Comparing outputs in Python

This script reads two CSV exports and reports identifiers present in one but not the other. It uses standard library only.

```python
import csv
from pathlib import Path

def ids(path):
    result = set()
    with Path(path).open(newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            value = row.get("PID")
            if value and value.isdigit():
                result.add(value)
    return result

listed = ids("/lab/out/pslist.csv")
scanned = ids("/lab/out/psscan.csv")
print("scan_only", sorted(scanned - listed))
print("list_only", sorted(listed - scanned))
```

The script parses both CSV files into sets of identifiers and prints the differences. Expected output is two lists, possibly empty. Interpretation: scan-only identifiers are candidates for a hidden or stale object. List-only identifiers can occur if a scan missed an object. Neither difference proves tampering. Validation label: `NOT_TESTED`.

## 5. Advanced: Automation, Anti-Forensics, and Scale

### 5.1 Automated enumeration across images

Large cases use scripts that run enumeration on many images, store outputs with hashes, and compare against a baseline of expected processes. Normalization matters because names and identifiers repeat. An analyst should compare by image path and hash where possible, not just by name. Automation must keep each image's chain of custody intact.

### 5.2 Anti-forensic considerations

Beyond unlinking, an attacker can overwrite process object fields, use a rootkit to filter tool reads, or create a process with a benign-looking name. A tool that reads memory through the operating system may be deceived by a hook; a tool that reads the raw image is harder to fool. Compare results from raw-image analysis with live response data and note differences.

### 5.3 Memory-only processes and fileless activity

A process may run code that was never written to disk. Enumeration still finds the process object, but the image path may point to a legitimate host process or to a deleted file. The absence of a matching file does not prove malicious activity, but it raises the value of module and region analysis. [[Memory-Resident-Artifacts]] and [[Malware-Detection-in-Memory]] continue this work.

### 5.4 Research and validation

Process object layouts change with builds. An examiner should validate enumeration on a test image from the same operating system version before relying on it. Keep the symbol file and tool version. Community research into new hiding techniques is useful but must be tested against the actual tool before a finding rests on it.

## Worked Enumeration Scenario

Consider an image from an authorized laboratory system. The case question is which processes were running at capture time and whether any were hidden. The analyst uses two enumeration methods and compares the results before drawing conclusions.

### Step one: confirm decoding

The analyst runs an operating system information plugin and records the detected build, architecture, and symbol set. A hash of the image is recorded. If the build cannot be matched to symbols, the analyst stops, because a process list decoded with wrong symbols is worse than no list. This step prevents confident errors.

### Step two: run both methods

A list-based plugin produces one process table. A scanning plugin produces a second table of candidate objects. The analyst records which plugin produced each row. The two tables are exported with hashes, and the tool versions are recorded. The analyst does not treat either table as authoritative yet.

### Step three: compare sets

The analyst compares identifiers across the two sets. Processes present in both are high confidence. Processes present only in the list may reflect a scan limitation. Processes present only in the scan need validation: the analyst checks creation and exit times, thread lists, handle tables, and whether the page table pointer resolves to valid memory. A candidate that fails these checks is likely a freed object.

### Step four: interpret with alternatives

A scan-only candidate with a valid page table and active threads is a strong lead for a hidden process. The alternatives are a terminated process whose object was not reused and a false positive from tag scanning. The analyst lists both and states which evidence favors the hidden-process interpretation. A candidate with no threads and an exit time is reported as a residual object, not a live process.

### Step five: report

The report gives the count of processes from each method, the differences, and the validation decisions. It states that a process object with given fields existed in the image at capture time. It does not claim that a person ran it or that it performed any action. The acquisition method, tool versions, symbol source, and image hash are recorded.

## Common Errors and Misconceptions

- Treating a list as complete. A list can be manipulated. Use scanning as a cross-check.
- Treating a scan result as live. Freed objects look valid. Validate with threads and page tables.
- Assuming a parent identifier always resolves. Orphans are common and not automatically suspicious.
- Ignoring threads on Linux. Tasks and processes differ; grouping by memory descriptor avoids double counting.
- Overstating absence. A process that ended before capture leaves nothing or only residue.
- Skipping symbol validation. Wrong symbols produce wrong fields, which look convincing.

## Validation Notes

Validate enumeration on a clean image from the same build and on a laboratory image with a known hidden process. Keep the symbol file and tool versions. Record the number of false positives produced by scanning on clean data. A scanning method that reports many residual objects needs stricter validation rules before its output supports a finding.

## Summary

Process enumeration recovers processes from kernel objects using list walks and scanning. List walks are precise but can be deceived; scanning finds hidden or stale objects but needs validation. Compare both sets, treat differences as questions, and keep observation separate from interpretation. Correlation with files, logs, and network data turns presence into supported findings. The next note builds parent-child relationships from these results.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
- [Volatility Foundation Symbol Tables](https://volatility3.readthedocs.io/en/latest/symbol-tables.html) — Volatility Foundation. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
