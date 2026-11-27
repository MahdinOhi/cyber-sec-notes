---
title: Windows Memory Architecture
aliases:
  - Windows Kernel Memory Layout
  - Windows Executive Structures
tags:
  - digital-forensics
  - memory-forensics
  - architecture
type: architecture
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Memory Architecture
difficulty: advanced
---

# Windows Memory Architecture

> [!info]+ Key idea
>
> Windows keeps its live state in kernel structures that a forensic tool can locate with version-specific symbols. Processes, threads, modules, handles, and network state are linked through these structures, so understanding the architecture tells an examiner which sources agree and which can be hidden.

Windows memory forensics depends on the operating system's own bookkeeping. The kernel allocates objects to represent processes, threads, files, drivers, and many other resources. It links these objects into lists, stores pointers between them, and records them in structures that live in memory. A tool such as Volatility 3 uses symbol data to find and decode those structures, then presents them as plugin output. This note explains the architecture at a conceptual level, the community-documented structure names, the address space layout, and the forensic consequences. It deliberately gives no offsets, because offsets change with every build and must come from trusted symbol files. Related notes are [[Linux-Memory-Architecture]], [[Process-Enumeration]], [[Handle-Analysis]], and [[Kernel-Objects]].

## 1. Fundamentals: What Windows Keeps in Memory

### 1.1 A working definition

Windows memory architecture is the set of structures and rules the Windows kernel uses to manage memory and resources. It includes the division between user mode and kernel mode, the executive objects that represent resources, the lists that connect them, and the translation structures that give each process its address space. For forensics, it is the map of where evidence lives inside a memory image.

The architecture has two layers. User-mode structures live inside a process's address space and are accessible to that process. Kernel-mode structures live in protected memory and are accessible only to privileged code. A memory capture sees both, but a tool needs symbols for each. The most valuable artifacts often come from kernel structures because they are maintained centrally and are harder for a user-mode program to alter.

### 1.2 Why the architecture matters

The architecture explains why certain forensic methods work. Process enumeration follows a kernel list of process objects. A process tree is built from parent identifiers stored in those objects. Module lists come from structures in the process's environment block. Network connections are recovered from kernel network structures that point back to the owning process. Handles are read from a per-process table in kernel memory. Each artifact is a side effect of normal management, not a special logging feature.

It also explains failure modes. If an attacker with kernel access unlinks a process object from a list, a tool that follows only that list will miss the process. If a structure is from a different build than the symbol file, decoding produces wrong values. An examiner who understands the architecture can predict which cross-checks matter.

### 1.3 User mode and kernel mode

Windows separates code into two privilege levels. User-mode applications run with limited privileges and cannot access kernel memory directly. Kernel-mode components run with full privileges and manage hardware and resources. When a user program needs a service, it calls through a controlled interface that switches into kernel mode.

The virtual address space reflects this split. Each process sees a user region for its own code and data and a kernel region mapped into the upper part of the address space. The kernel region is the same across processes and is inaccessible from user mode. The exact boundary varies with architecture and build, so examiners read it from documentation rather than assuming a value.

### 1.4 Core terminology

- The executive is the upper layer of the Windows kernel that provides object management, memory management, and process services.
- An executive process object is the kernel structure that represents a process, commonly called the EPROCESS in community documentation.
- The process environment block (PEB) is a user-mode structure in each process that holds loader and configuration data.
- The thread environment block (TEB) is a user-mode structure that holds thread-specific data.
- A handle table is a per-process structure that maps handle values to kernel objects.
- A kernel pool is a region of kernel memory used for dynamic allocations.
- A pool tag is a short label recorded with a kernel allocation that helps identify its type.

> [!note+] Version awareness
>
> Structure names such as EPROCESS come from community research and vendor symbols. Field positions change between builds. Never quote an offset in a report unless it is tied to the exact build and cited from a symbol source.

## 2. Technical Internals: Structures and Links

### 2.1 Process objects and lists

The executive process object records a process identifier, a parent identifier, creation and exit times, an image name, and pointers to other structures. A doubly linked list connects process objects, which is the basis for list-based enumeration. A tool walks this list and collects one row per process. Because the list is central, hiding a process from it is a known attack technique. Scanning for object signatures in kernel pools can find objects that were unlinked, at the cost of more false positives.

Each process object also points to an address space descriptor and to a list of threads. The address space descriptor holds the top-level page table pointer, which a tool uses to translate the process's virtual addresses. This chain from process object to page table is the foundation of process-specific analysis.

### 2.2 Thread objects and scheduling state

Threads are represented by executive thread objects, commonly called ETHREAD in community documentation. A thread object points to its owning process and to a user-mode thread environment block. It records scheduling state, priority, and stack information. A tool can enumerate threads of a process by following the thread list stored in the process object.

Thread stacks can hold remnants of function calls, arguments, and decoded strings. They are valuable when a process has exited but its thread stacks were captured, or when an injected thread's stack shows a call path. Stack analysis is advanced and depends on version-specific symbol data. [[Thread-Analysis]] covers the artifacts in detail.

### 2.3 The process environment block and loader data

The PEB lives in the process's user-mode address space. It holds pointers to loader data, environment variables, the command line, the current directory, and other configuration. The loader data contains lists of loaded modules with base addresses, sizes, and full paths. A tool reads the PEB through the process object and translates its virtual addresses into physical locations.

Module lists in the PEB are convenient but not authoritative. A module can be unloaded from the list while its code remains mapped, or loaded without a proper list entry. Cross-checking with mapped regions from page tables and with kernel driver lists improves confidence. [[DLL-Analysis]] and [[Loaded-Modules]] develop these checks.

### 2.4 Handles and the object manager

The object manager is the kernel component that manages resources as objects. Processes refer to objects through handles, which are indices into a per-process handle table. The handle table lives in kernel memory and is pointed to by the process object. Each entry records the object type and a pointer to the object.

Handles reveal what a process could access: files, registry keys, mutexes, events, sections, and other processes. A handle to another process is especially interesting because it may indicate code injection or debugging. A handle to a suspicious file can link a process to a payload. Handle analysis requires knowing the object types, which come from symbol data. See [[Handle-Analysis]] and [[Kernel-Objects]].

### 2.5 Kernel pools and tags

Kernel memory is allocated from pools. Each allocation records a tag, a short label that identifies the type of allocation or the component that requested it. Pool tags help a scanner recognize candidate objects such as process objects or network structures. Scanning a raw image for tags and validating candidates against structure fields can recover objects missing from lists.

Pool scanning is noisy. A tag can appear in unrelated data, and a freed allocation may still show a plausible tag. Every candidate must be validated by checking internal consistency, such as pointers that land in valid memory and identifiers that fit expected ranges. An examiner records how many candidates were accepted and why.

### 2.6 Kernel modules and drivers

Kernel-mode code is loaded as drivers. A tool can enumerate loaded drivers from kernel structures or by scanning for module objects. Drivers are significant because a malicious driver runs with full privileges and can hide processes, hooks, and network activity. A driver may be file-backed with a path on disk, which allows correlation to a file and hash. A driver without a plausible file is suspicious but needs a benign explanation such as a built-in component. [[Driver-Analysis]] and [[Kernel-Modules]] cover these artifacts.

The following diagram shows the central links between structures. It illustrates why a process object is the starting point for many analyses.

```mermaid
flowchart TD
  A["Process object"] --> B["Parent identifier"]
  A --> C["Thread list"]
  A --> D["Handle table pointer"]
  A --> E["Address space descriptor"]
  E --> F["Top level page table pointer"]
  D --> G["Kernel objects by type"]
  C --> H["Thread objects and stacks"]
  F --> I["Process virtual regions"]
  I --> J["PEB and loader lists"]
  J --> K["Loaded modules"]
```

The diagram shows that a single process object leads to threads, handles, translations, and user-mode loader data. An examiner who starts from a reliable process list can reach most other artifacts. An attacker who breaks the list can still be found by scanning, but the links must be rebuilt from candidates.

## 3. Forensic Analysis: Reading Windows Structures

### 3.1 Observable evidence

Observables include process identifiers and creation times from process objects, parent identifiers for trees, thread lists, module paths and base addresses from loader data, handle entries with object types, driver names and paths, and network structures with local and remote addresses. Each observation should name the plugin and symbol set used. A value decoded with the wrong symbols is not an observation; it is an error.

### 3.2 Artifact creation and storage

Windows creates these structures to manage the system. Process objects are created at process start and freed at exit. Loader entries are added and removed as modules load and unload. Handle table entries are created when a process opens an object. Network structures are created when sockets open. Because they are management data, they are generally reliable while the system is running and consistent. They are not logging records, so they show current state rather than history.

### 3.3 Recovery methods and reliability

Three methods are common. List traversal follows kernel lists and is precise. Pool scanning looks for object signatures and can find unlinked objects. Cross-source verification compares results from several structures. Reliability is highest when all three agree. It falls for short-lived objects, for structures freed and reused, and for objects deliberately hidden. A process present only by scanning may be a terminated process whose object was not yet overwritten, which is a different finding from a running hidden process.

### 3.4 Supported and unsupported conclusions

An examiner can conclude that a structure with given fields existed at capture time. The examiner cannot prove who used a process, cannot prove that a network connection was established by a person, and cannot infer exact activity times from object timestamps without considering clock settings. A claim that a driver is malicious requires evidence beyond its presence, such as a file hash, signing status, or behavior seen in memory.

### 3.5 Alternative explanations and uncertainty

An unusual parent relationship can occur with legitimate installers and service managers. A hidden process found by scanning may be a terminated process. A handle to another process may be normal for a debugger or security product. An unsigned driver may be a legacy legitimate component. Every interpretation needs at least one benign alternative, and the examiner states which evidence tips the balance.

### 3.6 Correlation with other sources

Windows memory artifacts should be checked against event logs, the file system, and network captures. A process image path should match a file on disk that can be hashed. A driver path should match a driver file with a signature. A network connection should match a firewall or proxy log. Cross-domain sources in `08-Log-Analysis/` and `07-Network-Forensics/` provide these checks. [[Memory-Timeline-Analysis]] builds the common timeline.

## 4. Practical Implementation: Enumerating Core Windows Artifacts

### 4.1 Objective and dependencies

The goal is to confirm operating system detection and run core Windows plugins against an authorized sample image. The tool is Volatility 3 with symbols matching the image build. All commands read a working copy.

Confirming the image and listing processes:

```bash
python -m volatility3 -f /lab/sample.mem windows.info
python -m volatility3 -f /lab/sample.mem windows.pslist
python -m volatility3 -f /lab/sample.mem windows.pstree
```

The first plugin reports the detected build and architecture, which determine the symbol set. The second lists processes with identifiers, parents, and times. The third arranges processes into a tree by parent identifier. Expected output is three tables. Interpretation: agreement between processes in the list and the tree supports a coherent process view. Common errors include symbol mismatch, which the tool reports. Evidence integrity is preserved because the image is read only.

### 4.2 Credential material and caution

A documented plugin can locate hash-related material in a Windows image:

```bash
python -m volatility3 -f /lab/sample.mem windows.hashdump
```

Expected output is a table of account names and hash values if the relevant structures are present. This is sensitive output. Handle it under the case's access controls and store it with the namespace and symbol set used. Interpretation: the presence of a hash does not prove that any person used it. A missing result does not prove absence of credentials. [[Credential-Exposure-Risks-MF]] explains the limits. Do not attempt to use recovered material outside the authorized scope.

### 4.3 A Python record extractor

This script reads a Volatility-style CSV export and selects rows where the parent identifier is not four, a common root value in teaching examples. It uses standard library only and does not claim that any process is malicious.

```python
import csv
from pathlib import Path

source = Path("/lab/out/pslist.csv")
rows = []
with source.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        try:
            parent = int(row.get("PPID", "0"))
        except (TypeError, ValueError):
            continue
        if parent != 4:
            rows.append((row.get("PID"), parent, row.get("ImageFileName")))

for pid, parent, name in rows[:25]:
    print(pid, parent, name)
```

The script opens a CSV export, parses each row, filters by parent identifier, and prints the first twenty-five matches. Expected output is a list of process identifiers, parent identifiers, and image names. Interpretation: the filter is a screening aid only. Parent identifier four is a convention that must be checked for the target build, and a different root value will change results. Validation label: `NOT_TESTED`.

## 5. Advanced: Hiding, Hardening, and Cross-Source Work

### 5.1 Direct kernel object manipulation

An attacker with kernel privileges can unlink a process object from the process list while the process keeps running. List-based enumeration then misses it. Pool scanning can recover the object, and comparing thread lists with process lists can reveal a process that has threads but no list entry. An examiner should run at least two enumeration methods for high-value cases and document the differences.

### 5.2 Hooks and patching

Malware may patch kernel or user-mode functions to redirect execution. Hooks can be found by comparing code in memory with the file on disk, or by checking known function entry points. Version-specific symbol data is required. A difference between memory and disk can also come from legitimate patching or hotpatching by the operating system, so state the alternative. [[Malware-Detection-in-Memory]] covers this.

### 5.3 Hardening effects

Features such as kernel address space layout randomization, driver signature enforcement, and protected processes change what a tool can read and where structures live. Protected processes may hide some user-mode content even from privileged reads. An examiner should record the build and hardening features detected and adjust expectations. A gap caused by protection is not evidence of an attacker.

### 5.4 Cross-source correlation at scale

Large environments produce many images. Analysts automate plugin runs, store outputs with hashes, and compare results across machines using shared indicators such as driver hashes, command lines, and network addresses. Normalization matters because identifiers and paths repeat across systems. Automation must preserve the chain-of-custody record for each image and never merge evidence from different cases without clear labeling.

### 5.5 Research and symbol maintenance

Windows structures change with each release and update. Symbol providers publish data for many builds, but an image from an unusual build may lack a matching table. The examiner should record the exact build, obtain a trusted symbol set, and validate it on a test image. Research into undocumented structures is useful but must be verified against primary or well-established sources before it supports a finding.

## Summary

Windows keeps process, thread, handle, module, driver, and network state in linked kernel and user-mode structures. A process object is the hub that leads to most other artifacts. Tools decode these structures with version-specific symbols, and reliability improves when list traversal, pool scanning, and cross-source checks agree. Hiding, hardening, and version drift are the main sources of error. The next note presents the equivalent architecture on Linux.

## References

- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Microsoft Learn: Kernel-Mode Architecture](https://learn.microsoft.com/en-us/windows-hardware/drivers/kernel/windows-kernel-mode-architecture) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Processes and Threads](https://learn.microsoft.com/en-us/windows/win32/procthread/processes-and-threads) — Microsoft. Accessed 2026-11-27.
- [Volatility Foundation Symbol Tables](https://volatility3.readthedocs.io/en/latest/symbol-tables.html) — Volatility Foundation. Accessed 2026-11-27.
