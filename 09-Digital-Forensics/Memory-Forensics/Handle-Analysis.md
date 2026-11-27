---
title: Handle Analysis
aliases:
  - Handle Table Analysis
  - Process Handles in Memory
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

# Handle Analysis

> [!info]+ Key idea
>
> Handles are references a process holds to kernel objects such as files, registry keys, sockets, and other processes. A handle table reveals what a process could access at capture time, which links a process to files and objects that may not appear anywhere else.

A handle is an identifier that a process uses to refer to an operating system object. When a program opens a file, registry key, or socket, the kernel creates a handle and places an entry in the process's handle table. The handle table lives in kernel memory and is pointed to by the process object. A forensic tool can read it and recover the objects the process had open at capture time.

Handle analysis is powerful because it connects a process to resources directly. A handle to a suspicious file links a process to a payload. A handle to another process may indicate injection or debugging. A handle to a registry key may show persistence configuration. This note explains handle tables, object types, interpretation, and limits. It follows [[Network-Connection-Analysis]] and connects to [[Kernel-Objects]], [[Process-Enumeration]], and [[Code-Injection-Indicators]].

## 1. Fundamentals: What a Handle Is

### 1.1 A working definition

A handle is a reference that a process uses to access a kernel object. It is not the object itself and not a pointer that user code can freely follow. The kernel keeps a per-process table that maps handle values to objects. When a process asks to use a handle, the kernel checks the table and grants access according to permissions.

Common object types referenced by handles include files, registry keys, sockets, events, mutexes, sections, threads, and processes. Each type has a manager in the kernel that creates and destroys objects of that type. The object manager coordinates access.

### 1.2 Why handles matter

Handles reveal capability. If a process holds a handle to a file, it had the file open and could read or write it according to permissions. If it holds a handle to another process, it could interact with that process in ways that may include reading memory. If it holds a handle to a registry key, it may have been reading or writing configuration.

Handles also survive in ways that other artifacts do not. A file may be deleted from disk, but a process that still holds a handle to it keeps the object alive. A memory image can reveal the object's name even when no directory entry exists. This makes handle analysis valuable for deleted-file investigations.

### 1.3 A simple example

An image shows a process holding a handle to a file in a temporary directory and a handle to another process. The examiner observes the object types and names. The interpretation might be that the first process read a payload and injected into the second. Alternatives include a legitimate installer or a debugging tool. The handles focus the investigation; they do not prove the actions by themselves.

### 1.4 Core terminology

- A handle table is the per-process structure mapping handle values to objects.
- An object type is the class of a kernel object, such as file or process.
- An object name is a name some objects carry, such as a file path or registry key path.
- A process handle is a handle that refers to another process object.
- A file handle refers to an open file object.
- A transient handle is one opened and closed quickly, which may leave no trace in a capture.

> [!note+] A handle shows capability
>
> Holding a handle means access was possible, not that it was used. A process may hold a handle it never acted on. Report capability and look for supporting evidence of use.

## 2. Technical Internals: Tables and Objects

### 2.1 Handle table layout

On Windows, the executive process object points to a handle table structure. The table contains entries with a pointer to the object and access flags. A forensic tool reads the table using symbol data for the build. Entry layouts change between versions, so offsets must come from trusted symbols.

On Linux, the equivalent is a file descriptor table that points to file structures. File descriptors are integers exposed to user code. A tool reads the table through the task structure and resolves each entry to a file, socket, or other object. Paths can be reconstructed but depend on namespace context.

### 2.2 Object headers and names

Kernel objects have headers that record type, reference counts, and sometimes a name. The object manager maintains a namespace for named objects. A tool can resolve a handle to an object and read its type and name. Not all objects have names; an unnamed object may still be identifiable by type and by the process that created it.

Names are strings recorded in kernel memory. A file object's name may reflect a path at open time. If the file was renamed or deleted after opening, the name may not match current disk state. Verify against disk evidence and state the time difference.

### 2.3 Process handles and injection

A handle to another process is especially significant. To read or write another process's memory, a program often opens a handle to it first. A suspicious process holding a handle to a system process is a strong screen for injection. Legitimate debugging, security tools, and process managers also hold such handles, so the context matters. Compare the handle with thread creation, memory regions, and process tree relationships.

### 2.4 File handles and deleted files

A file handle can reveal a path that no longer exists in the file system. When a file is deleted while still open, the directory entry is removed but the object remains until the handle closes. Memory analysis can therefore recover evidence of a file that disk analysis cannot find. The name comes from the object, and it may be partial or reflect an earlier path.

### 2.5 Handles to registry keys and sections

Handles to registry keys can show configuration a process was reading or writing, such as autorun entries. Handles to section objects can show shared memory used for inter-process communication. Handles to mutexes can show coordination between components. Each type adds context about what the process was doing. Object types must be decoded with correct symbols; misidentifying a type produces wrong conclusions.

The following diagram shows how a process leads to its handle table and objects. It illustrates the breadth of resources reachable from one process.

```mermaid
flowchart TD
  A["Process object"] --> B["Handle table pointer"]
  B --> C["Handle entries"]
  C --> D["File objects with paths"]
  C --> E["Process objects"]
  C --> F["Registry key objects"]
  C --> G["Socket objects"]
  C --> H["Synchronization objects"]
  D --> I["Link to disk evidence"]
  E --> J["Possible injection screen"]
  F --> K["Persistence configuration"]
  G --> L["Network correlation"]
```

The diagram shows that handle analysis fans out into many evidence types. Each branch needs its own interpretation and cross-check. The handle itself provides capability, not proof of action.

## 3. Forensic Analysis: Interpreting Handles

### 3.1 Observation

Observations are handle entries with their object types, names, and access flags, plus the owning process identifier and the tool and symbol set used. A handle to a file at a given path is an observation. A handle to another process identifier is an observation. Do not infer intent in the observation section.

### 3.2 Interpretation

Interpretation asks what the set of handles suggests. A file handle to a writable temporary path may indicate a staged payload. A process handle may indicate injection or debugging. A registry handle may indicate persistence. Each interpretation needs alternatives: installers, update tools, security products, and legitimate administration all open similar handles. Support the interpretation with region content, threads, network state, and disk evidence.

### 3.3 Assumption

Assumptions include treating a handle as proof of use, assuming a name reflects current disk state, and assuming a process handle implies malice. Test these with other artifacts. State untested assumptions as uncertainty.

### 3.4 Supported and unsupported conclusions

Supported: a process held a handle to an object of a given type and name at capture time. Unsupported: that the handle was used, that the object's name is current, that a person directed the access, or that a process handle was malicious. Handles are capability evidence within a snapshot.

### 3.5 Reliability and correlation

Reliability is high for object types when symbols match, moderate for names, and lower for access flags that vary by version. Correlate file handles with disk files and hashes, process handles with process trees and injection indicators, registry handles with registry evidence from disk, and socket handles with network rows. Agreement across sources turns capability into stronger findings.

## 4. Practical Implementation: Enumerating Handles

### 4.1 Objective and dependencies

The goal is to enumerate handles from an authorized Windows image and screen process handles and file paths. The tool is Volatility 3 with matching symbols. Confirm plugin names from current documentation.

Listing handles:

```bash
python -m volatility3 -f /lab/sample.mem windows.handles
```

Expected output is a table with process identifiers, handle values, object types, and names. Interpretation: focus on process handles and files in unusual locations. Common errors include symbol mismatch and missing names for unnamed objects. The image is read only.

### 4.2 Screening handles in Python

This script reads a handle export and reports process-object handles and file handles in writable-looking paths. It uses standard library only.

```python
import csv
from pathlib import Path

source = Path("/lab/out/handles.csv")
markers = ("temp", "appdata", "users\\public", "programdata")
for row in csv.DictReader(source.open(newline="", encoding="utf-8")):
    kind = row.get("Type", "").lower()
    name = row.get("Name", "")
    if "process" in kind:
        print("PROCESS_HANDLE", row.get("PID", ""), name)
    elif "file" in kind and any(m in name.lower() for m in markers):
        print("FILE_REVIEW", row.get("PID", ""), name)
```

The script checks object types and names and prints matching rows. Expected output is zero or more lines. Interpretation: both outputs are screens. Process handles are common for legitimate tools, and writable paths are common for applications. Validation label: `NOT_TESTED`.

### 4.3 Linking to disk evidence

A file handle name can guide a search of disk evidence for the corresponding file. If found, hash the file and compare with a baseline. If not found, the file may have been deleted while open, the path may be stale, or the name may be incomplete. Record each possibility and do not claim deletion from absence alone.

## 5. Advanced: Cross-Source Work and Anti-Forensics

### 5.1 Handle-based detection of injection

A process handle combined with an executable memory region in the target and a remote thread is a strong injection chain. Each artifact is separate: the handle shows access capability, the region shows code, the thread shows execution. Together they support a much stronger finding than any one alone. [[Code-Injection-Indicators]] develops this chain.

### 5.2 Deleted files and open objects

An open file handle can preserve an object after deletion. This is a legitimate mechanism used by installers and also by malware to hide files. A name recovered from a handle should be reported with its source and the observation that no directory entry exists. Avoid claiming who deleted the file or when.

### 5.3 Namespaces and path resolution

On Linux, a file descriptor may resolve to a path that differs across mount namespaces. A tool must read namespace context before interpreting a path. Record namespace identifiers where available. A path that seems unusual in one namespace may be normal inside a container.

### 5.4 Automation and baselines

Fleet analysis compares handle sets against process-role baselines. Alert on process handles from unexpected processes and file handles in writable directories. Normalize by process role and path. Require review because false positives are frequent. Store tool versions and hashes with outputs.

### 5.5 Research and validation

Handle table layouts change between builds and object types vary. Validate on a clean image of the same build. Keep symbol files. Test any new interpretation heuristic against benign and malicious samples before relying on it.

## Worked Handle Scenario

Consider an image with a process that holds a handle to a file that no longer appears in the file system. The case question is whether the file was deleted while open. The analyst follows the handle to its object and checks each claim.

### Reading the object

The analyst lists handles with object types, names, and access flags, recording the tool and symbol set. The flagged entry's type is confirmed as a file object and its name is recorded. A name in memory is a string captured when the object was created. It may differ from the current file system. The analyst does not claim deletion from the name alone.

### Verifying on disk

The path is searched in disk evidence. If no directory entry exists, the possibilities include deletion while the handle was open, a path that was never on that volume, a name that was forged, and a partial string. Each is listed. A file recovered from unallocated space with a matching name and hash would support deletion. Without it, the finding remains a lead.

### Linking to behavior

The analyst checks other handles in the same process, its command line, process tree, modules, and network connections. A file handle combined with a command naming the same path and a network connection is a stronger chain. A handle to another process adds a possible injection link. Each artifact is recorded separately with its source.

### Distinguishing capability from action

A handle shows that access was possible. It does not prove that the process read or wrote the object. The analyst states capability explicitly and looks for evidence of use, such as a matching command string, a file modification time, or a log event. Where no evidence of use exists, the report says so.

### Reporting

The report gives the handle type and name as observations. Interpretation is presented with alternatives and confidence. It does not claim that a person opened the file or that the handle was used. The acquisition method, tool versions, symbol source, and image hash are recorded.

## Common Errors and Misconceptions

- Treating a handle as proof of use. It shows capability only.
- Assuming a name reflects current disk state. It may be stale.
- Assuming a process handle proves injection. Debuggers and management tools hold them.
- Ignoring namespace context on Linux. File descriptors resolve within namespaces.
- Trusting object types without matching symbols. Wrong types produce wrong conclusions.
- Skipping the baseline. Many handles are normal for a process role.

## Validation Notes

Validate handle enumeration on a clean image of the same build. Test file-handle interpretation against a laboratory case with a known open-and-delete sequence. Keep symbol files and output hashes. A type or name that appears incorrectly on a clean image indicates a symbol problem.

## Summary

Handles record the objects a process had open at capture time, including files, registry keys, sockets, and other processes. They show capability rather than action, and names may be stale. The value comes from linking handles to disk files, network rows, injection indicators, and registry evidence. Read handles with matching symbols, list alternatives, and treat each handle as one piece of a larger chain. The next note examines kernel objects more broadly.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Microsoft Learn: Handles and Objects](https://learn.microsoft.com/en-us/windows/win32/sysinfo/handles-and-objects) — Microsoft. Accessed 2026-11-27.
- [Linux man-pages: proc_pid_fd(5)](https://man7.org/linux/man-pages/man5/proc_pid_fd.5.html) — Linux man-pages project. Accessed 2026-11-27.
- [MITRE ATT&CK: Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-27.
