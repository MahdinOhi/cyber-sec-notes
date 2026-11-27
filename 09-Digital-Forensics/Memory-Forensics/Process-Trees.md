---
title: Process Trees
aliases:
  - Parent Child Process Relationships
  - Process Hierarchy Analysis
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

# Process Trees

> [!info]+ Key idea
>
> A process tree arranges processes by their stored parent identifiers. It shows which process started which, which helps explain a chain of activity, but a parent that exited before capture or a forged identifier can make the tree misleading.

A process tree is a view of parent-child relationships among processes. Each process object records the identifier of the process that created it. A tool collects those identifiers and arranges the processes into a hierarchy. The result is one of the most useful artifacts in memory forensics because it turns a flat list into a story of how activity unfolded. A browser that starts a helper, a helper that starts a script interpreter, and an interpreter that opens a network connection form a chain that a list alone cannot show.

This note explains how trees are built from memory structures, which relationships are reliable, how to read a tree as evidence, and where the method fails. It follows [[Process-Enumeration]] and leads to [[Command-History-Artifacts]] and [[Malware-Detection-in-Memory]].

## 1. Fundamentals: What a Tree Shows

### 1.1 A working definition

A process tree is a hierarchical arrangement of processes based on parent identifiers. The root is a process with no parent in the captured set, such as the system's initial process. Each child points to a parent. A tool may also arrange children by creation time to show order within a level.

The tree is built from a stored field, not observed behavior. The parent identifier is recorded by the operating system at process creation. It tells which process performed the creation, not who caused that process to act. The distinction matters: a browser may start a helper because a user clicked a link, but the tree shows only the browser-to-helper link.

### 1.2 Why trees matter

Trees reveal chains that are invisible in a list. A suspicious process with a normal name can be recognized by an unusual parent. A script interpreter started by an office application is a common pattern in document-based attacks. A command shell started by a web server process may indicate a web shell. A process with no parent may be an orphan, a root process, or a hidden process whose parent was removed.

Trees also help reconstruct sequence. When a parent and child have creation times, the child cannot have been created before the parent. A time that violates this rule signals clock problems or manipulation. Trees support, but do not replace, a timeline built from all available timestamps.

### 1.3 A simple example

Imagine an image with three processes: a web browser, a helper started by the browser, and a command interpreter started by the helper. The tree shows the chain. The examiner observes the parent links and creation times. The interpretation might be that a downloaded file invoked a script. That interpretation is only supported if other evidence agrees: a command line, a file path, a network connection. The tree is a map for further work, not a verdict.

### 1.4 Core terminology

- A parent identifier is the identifier stored in a child process that names its creator.
- A child is a process whose parent identifier matches another process in the set.
- An orphan is a process whose parent is not present in the capture.
- A root process has no parent in the captured set.
- Sibling processes share the same parent.
- A broken link occurs when a parent identifier refers to a process not found in the image.

> [!note]+ Parent is not operator
>
> The tree shows which process created another. It does not show which person gave the instruction, and it does not prove that the child acted on its own. Say "started by process X" rather than "run by person Y."

## 2. Technical Internals: Building a Tree

### 2.1 Where parent identifiers come from

On Windows, the executive process object records a parent identifier. On Linux, the task structure records a parent pointer. A tool reads these fields while enumerating processes and groups children under their parent. The tree is a derived view: it does not exist as a single structure in memory.

Because the tree is derived, its correctness depends on enumeration. A missed parent turns children into orphans. A stale object can appear as a parent that never actually ran at capture time. The examiner should build trees from the same enumeration set used elsewhere and record which method produced the processes.

### 2.2 Orphans and missing parents

A parent may be absent because it exited before the capture while the child continued. A parent may be hidden by manipulation, in which case the child appears parentless. A parent may be missing because enumeration failed to find it. These three explanations produce the same tree shape. An examiner must not choose one without evidence. Cross-check with process creation times, with other enumeration methods, and with logs from the same period.

### 2.3 Creation times and ordering

Process objects record creation times, usually derived from the system clock. Within a tree, these times should place a parent at or before its children. A child created before its parent indicates an error: clock drift, time zone confusion, a reused identifier, or manipulated fields. Do not silently sort by time and ignore contradictions. Report them as observations and investigate.

Note that a parent can exit before its children. A tree can therefore contain leaves whose parent existed earlier but is not present now. This is normal and must not be treated as hiding without additional evidence.

### 2.4 Trees across operating systems

Windows trees often begin with a system process and include service hosts that manage many services. A single service host with many children is normal. Linux trees begin with an initial process and include many daemon processes; container runtimes add nested trees with their own structure. Interpretations must be based on what is normal for the target system, not on a generic expectation. Record the operating system and role of the machine.

### 2.5 The tree as a derived diagram

The following diagram shows how a tool builds a tree from process objects. It illustrates that the tree is assembled, not read directly.

```mermaid
flowchart TD
  A["Enumerated process objects"] --> B["Read each parent identifier"]
  B --> C["Group children by parent"]
  C --> D["Attach groups to parents"]
  D --> E["Mark missing parents as orphans"]
  E --> F["Sort siblings by creation time"]
  F --> G["Present tree to examiner"]
```

The steps show where errors enter. A wrong parent identifier or a missing process propagates into the final tree. Sorting siblings by time does not fix a broken link. The examiner should inspect the underlying rows, not only the rendered tree.

## 3. Forensic Analysis: Reading a Tree as Evidence

### 3.1 Observation

Observations are the parent-child pairs, the identifiers, and the creation times as stored. Record them before interpreting the shape. A row with a parent identifier that has no match is an observation. A child created before its parent is an observation. These facts are reproducible from the same image and tool.

### 3.2 Interpretation

Interpretation asks what the relationships suggest. An unusual parent for a command interpreter may suggest a web shell or a document exploit. A chain through a script interpreter may suggest execution of a payload. A group of orphans may suggest that parents exited normally, that enumeration missed them, or that an attacker hid them. Each interpretation must list alternatives and cite supporting observations from other artifacts.

### 3.3 Assumption

Common assumptions include treating the root as harmless, assuming a missing parent is malicious, and assuming creation times are accurate. Test each. A root process can be compromised. A missing parent can be ordinary. A timestamp can be wrong because of clock settings. State any assumption that remains untested.

### 3.4 Supported and unsupported conclusions

Supported: process X recorded parent Y at capture time. Unsupported: that Y issued a human command, that the chain completed successfully, that a malicious act occurred, or that the tree is complete. A tree shows relationships recorded in structures, not the full history of execution.

### 3.5 Reliability and correlation

Reliability depends on complete enumeration, correct symbols, and agreement with timestamps. A tree built from a single list is less reliable than one cross-checked with scanning. Correlate each suspicious chain with command lines, module lists, network connections, and file evidence. A chain whose child has a matching file on disk and a log event at its creation time is well supported. A chain with no supporting artifacts remains a lead.

## 4. Practical Implementation: Building and Comparing Trees

### 4.1 Objective and dependencies

The goal is to produce a process tree from an authorized Windows image and to examine orphan relationships. The tool is Volatility 3 with matching symbols.

Producing the tree:

```bash
python -m volatility3 -f /lab/sample.mem windows.pstree
```

Expected output is an indented tree with process identifiers, parent identifiers, image names, and times. Interpretation: start from chains that include unusual parents or command interpreters. Do not conclude malicious intent from shape alone. Common errors include symbol mismatch and truncated output; check the full table. The image is read only.

### 4.2 Linux tree for comparison

```bash
python -m volatility3 -f /lab/sample.mem linux.pstree
```

Expected output is a tree rooted in the initial process with daemons and children. Interpretation: container runtimes and service managers create deep trees that are normal. Compare against a baseline from a similar clean system before calling a shape unusual.

### 4.3 Finding orphans in Python

This script reads a process CSV export and reports processes whose parent identifier is not in the set. It uses standard library only.

```python
import csv
from pathlib import Path

source = Path("/lab/out/pslist.csv")
rows = []
with source.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        pid = row.get("PID", "")
        ppid = row.get("PPID", "")
        if pid.isdigit() and ppid.isdigit():
            rows.append((pid, ppid, row.get("ImageFileName", "")))

known = {pid for pid, _, _ in rows}
for pid, ppid, name in rows:
    if ppid not in known:
        print("ORPHAN", pid, "parent", ppid, name)
```

The script builds a set of known identifiers and prints rows whose parent is not in that set. Expected output is zero or more lines. Interpretation: an orphan may be a root process, an exited parent, a hidden parent, or an enumeration gap. Validation label: `NOT_TESTED`.

## 5. Advanced: Correlation, Anti-Forensics, and Scale

### 5.1 Correlating trees with timelines

A tree plus creation times gives a partial order. Combine it with file timestamps and log events to build a fuller timeline. Conflicts between tree order and timestamps should be investigated rather than smoothed over. Time zone handling and clock drift affect every timestamp, so normalize to a common reference and record the original zone.

### 5.2 Forged or manipulated relationships

A privileged attacker can change a parent identifier in a process object, producing a false chain. Cross-check with other sources such as audit logs that record process creation, or with the child's command line and module set. A chain that makes sense structurally but has no supporting artifacts deserves caution. Manipulation of relationships is harder than hiding a process and requires kernel access.

### 5.3 Process chains in attack analysis

Certain chains recur in investigations: an office application starting a script interpreter, a web server starting a shell, a script interpreter starting a network tool. These patterns are leads, not proof, because legitimate administration can produce the same shapes. Use hashes, paths, command lines, and network destinations to decide. [[Malware-Detection-in-Memory]] and [[Command-History-Artifacts]] add context.

### 5.4 Automation at scale

Fleet analysis compares trees against known-good baselines. Normalize by image path and role. Store the tree output with the image hash and tool version. Alert on unusual chains but require analyst review, because baseline drift is common in dynamic environments.

### 5.5 Research and validation

Tree semantics differ across operating systems and versions. Validate interpretation on a clean image from the same build. Keep the symbol file used. Community guidance on suspicious parent-child pairs is useful for screening but must not replace case-specific evidence.

## Worked Tree Scenario

Consider an image whose process list contains an interpreter started by an unexpected parent. The case question is whether the chain is meaningful. The analyst builds the tree from the same enumeration set used elsewhere and records the tool and symbol set.

### Building the tree

The analyst exports the process list and constructs the parent-child pairs from stored identifiers. Each pair is recorded with creation and exit times where available. The tree is rendered with the root at the top and siblings ordered by creation time. The analyst notes that the tree is a derived view, not a structure read from memory, and that a missed process changes its shape.

### Examining the chain

The interpreter's parent is identified and checked against the baseline for the system role. A web server starting a shell may be normal on a web server and unusual on a workstation. The analyst reads the command line and the environment of both processes, and looks for a file handle that explains why the interpreter was started. A browser starting a helper is a common pattern and may be entirely legitimate.

### Handling orphans

Several processes have parents not present in the capture. The analyst lists the possible explanations: the parent exited normally, enumeration missed it, or it was hidden. Creation times help; a child created long after its parent exited is a normal orphan. A child whose parent should still be running is a lead. The analyst does not label an orphan as malicious without corroboration.

### Checking times

The analyst verifies that each child's creation time is not earlier than its parent's. A violation is recorded as an observation and investigated. Clock drift, time zone errors, reused identifiers, and manipulated fields are all possible. The report states the time basis and uncertainty.

### Reporting

The report presents the tree as a derived view with its source. It states relationships as observations: process X recorded parent Y. Interpretation is limited to what the chain suggests, with alternatives listed. The reader can see which parts of the tree are corroborated by files, logs, and network evidence.

## Common Errors and Misconceptions

- Treating a tree as a complete history. It is a snapshot of stored links.
- Assuming a missing parent means hiding. Orphans are common.
- Assuming a parent caused a person's action. The link shows process creation only.
- Trusting time order across systems without synchronization. Clocks differ.
- Using a generic suspicious-parent list without a role baseline. Context decides.
- Ignoring that a tree can change between enumeration and rendering if the image is not a working copy.

## Validation Notes

Build a tree from a clean image of the same build and compare it with a known-good baseline. Test interpretation of unusual chains against benign administration. Keep the symbol file and tool versions. A chain that appears only because a process was missed by enumeration is an artifact, not evidence.

## Summary

A process tree is a derived view of parent-child links stored in process objects. It turns a flat list into a chain of relationships that guides further analysis. Missing parents, forged identifiers, and clock errors can mislead, so compare with other enumeration methods and correlate with files, logs, and network data. Report relationships as observations and keep interpretations explicit. The next note examines the threads inside processes.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
