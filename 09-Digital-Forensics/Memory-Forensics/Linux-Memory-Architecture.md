---
title: Linux Memory Architecture
aliases:
  - Linux Kernel Memory Layout
  - Linux Task Structures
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

# Linux Memory Architecture

> [!info]+ Key idea
>
> Linux represents each process with a task structure and its memory with a memory descriptor and area list. A forensic tool finds these structures with kernel symbols, then reconstructs processes, libraries, connections, and loaded modules from the links between them.

Linux memory forensics follows the same principle as Windows forensics: the kernel keeps management structures in memory, and those structures become artifacts. The names and organization differ. Processes are represented as tasks, address spaces as memory descriptors, and regions as virtual memory areas. Kernel code and modules live in a reserved upper portion of the address space. This note explains the Linux model, the community-documented structure names, the symbol problem, and the forensic consequences. It avoids fixed offsets, which depend on kernel version and configuration. Related notes are [[Windows-Memory-Architecture]], [[Process-Enumeration]], [[Shared-Libraries]], and [[Kernel-Modules]].

## 1. Fundamentals: What Linux Keeps in Memory

### 1.1 A working definition

Linux memory architecture is the set of kernel structures and rules that represent processes, memory, and resources. It includes the task structure for each process or thread, the memory descriptor for an address space, the area list for regions, the page allocator for physical pages, and the lists of loaded kernel modules. For forensics, it is the map that tells an examiner where a fact lives inside a captured image.

Linux treats processes and threads uniformly. Each schedulable entity has a task structure. A single-threaded process has one task; a multithreaded process has several tasks that share a memory descriptor. This design affects enumeration: a tool must group tasks into processes to avoid double counting. It also affects attribution, because a thread's view of memory is shared with its sibling threads.

### 1.2 Why the architecture matters

The architecture determines which artifacts are recoverable and how they link. A task structure holds a process identifier, a parent pointer, and a pointer to its memory descriptor. The memory descriptor holds the top-level page table pointer and a list of virtual memory areas. Each area records a start, an end, protections, and an optional file mapping. Kernel modules are linked in a list and each records a name and code region. Network sockets are represented by structures that link to the owning task.

Because these structures are management data, they are created and updated by normal operation. They are not audit logs. They show current state, which is what a memory capture provides. Understanding the links lets an examiner verify one artifact against another, such as checking that a mapped library path agrees with a module list in the process.

### 1.3 User space and kernel space

Linux divides the virtual address space into a user portion and a kernel portion. User code runs in a privileged mode with restricted access. Kernel code runs with full privileges. The kernel portion is mapped into every process's address space but is inaccessible from user mode. The exact split depends on architecture and configuration, so examiners read it from documentation and symbols rather than assuming a value.

Kernel memory is allocated by a buddy allocator for page-sized blocks and by slab or SLUB allocators for smaller objects. Objects such as task structures come from caches managed by these allocators. Freed objects may remain in a cache with recognizable contents, which is both an opportunity for scanning and a source of stale data.

### 1.4 Core terminology

- A task structure is the kernel representation of a schedulable process or thread.
- A memory descriptor is the structure that describes a process's address space.
- A virtual memory area (VMA) describes one region of an address space.
- The kernel symbol table maps structure and field names to locations for a specific build.
- The kernel image is the compiled kernel code and data loaded at boot.
- A kernel module is code loaded into the kernel at run time.
- A socket structure represents a network endpoint and links to the owning task.
- A cgroup controls resource use for a group of processes and appears in task structures.

> [!note]+ Symbols are the key
>
> Linux builds vary widely because of configuration options. The same field may exist or not depending on the build. A symbol file that does not match the kernel version will misdecode structures. Record the kernel version and symbol source for every analysis.

## 2. Technical Internals: Structures and Links

### 2.1 Task structures and process grouping

Each task structure records identifiers, state, scheduling information, parent and sibling links, and pointers to other structures. Community documentation commonly calls it `task_struct`. A tool enumerates tasks by following a list or by scanning for signatures. Because threads are tasks too, a tool must decide whether to report each task as a process or group them by shared memory descriptor. Reporting a thread as a separate process is a common error in naive analyses.

The parent pointer lets a tool build a process tree. A parent may have exited while a child remains, which produces an orphan relationship. A tool should show the stored parent identifier and note when the parent is absent, rather than inventing a relationship. [[Process-Trees]] develops this.

### 2.2 Memory descriptors and area lists

The memory descriptor, commonly called `mm_struct`, describes an address space. It holds a pointer to the top-level page table and a list of virtual memory areas. Each area, commonly called `vm_area_struct`, records a start address, an end address, protections, flags, and an optional pointer to a backing file with an offset. A tool uses these to list regions with paths for mapped files and libraries.

A live system exposes the same information through the `/proc/<pid>/maps` interface. In a captured image, the tool reads the structures directly. If the memory descriptor is shared by several tasks, those tasks are threads of one process. If a task has no descriptor, it may be a kernel thread with no user address space. Kernel threads are legitimate and should not be reported as suspicious simply because they lack user memory.

### 2.3 Kernel image and modules

The compiled kernel occupies a reserved region of memory. It contains code and data for core services. Kernel modules add code at run time and are linked in a list; each module records a name, size, and code region. A tool enumerates modules by walking this list or by scanning. Loaded modules are important because a malicious module runs with full privileges and can hide processes or intercept calls. A module may be backed by a file on disk, which allows hashing and signature checks. See [[Kernel-Modules]].

Kernel address space layout randomization moves the kernel base address on each boot. A tool must determine the base from symbol data or from relocation information in the image. A wrong base means every kernel structure is decoded at the wrong address.

### 2.4 System call table and interrupt handlers

The system call table is an array of function pointers used when user code requests a kernel service. Intercepts often modify entries in this table to redirect calls. A tool can check whether entries point inside the kernel image or a known module; an entry pointing elsewhere is a screen for a hook. Interrupt handlers and other function pointer tables can also be targeted. Interpretation requires symbols and a known-good comparison, because legitimate patching exists.

### 2.5 Network and file structures

Sockets are represented by kernel structures that link to a task and to network namespace data. A tool can enumerate them to recover open ports and connections. Files open by a process appear in a file descriptor table, which points to file structures with paths. These artifacts link a process to its network activity and files. Network namespaces and mount namespaces change what a process can see, so a tool must account for namespace context when interpreting paths and addresses.

The following diagram shows the central links in the Linux model. It parallels the Windows diagram but uses Linux structure names.

```mermaid
flowchart TD
  A["Task structure"] --> B["Parent and sibling links"]
  A --> C["Memory descriptor pointer"]
  C --> D["Top level page table pointer"]
  C --> E["Virtual memory area list"]
  E --> F["File backed regions"]
  A --> G["File descriptor table"]
  G --> H["Open files and sockets"]
  A --> I["Namespace context"]
  I --> H
  J["Kernel module list"] --> K["Kernel code regions"]
```

The diagram shows that a task leads to its address space, files, sockets, and namespace context. Kernel modules sit outside individual tasks but affect all of them. An examiner who starts from a reliable task list can reach most artifacts; an attacker who breaks the list must be found by scanning and cross-checks.

## 3. Forensic Analysis: Reading Linux Structures

### 3.1 Observable evidence

Observables include task identifiers and parent links, creation times where recorded, memory descriptor pointers, region lists with protections and paths, module names and base addresses, open file paths, and socket state. Every observation should name the kernel version, symbol file, and plugin used. A decoded field from a mismatched symbol file is not a reliable observation.

### 3.2 Artifact creation and storage

The kernel creates task structures when processes and threads start, and frees them when they exit. Area lists change as a process maps and unmaps memory. Module lists change as modules load and unload. Socket structures appear when endpoints open. These structures live in kernel memory and are captured with physical RAM. Freed objects may remain in allocator caches, which is why scanning finds candidates that are not currently active.

### 3.3 Recovery methods and reliability

List traversal is precise but misses unlinked objects. Scanning finds unlinked or freed objects but produces false positives. Cross-source validation compares task lists, area lists, and file descriptors. Reliability is highest when all agree and the kernel version matches the symbols. It falls for short-lived processes, containers with many namespaces, and images from unusual kernel builds.

### 3.4 Supported and unsupported conclusions

An examiner can conclude that a task with given fields existed at capture time. The examiner cannot prove who operated it, cannot prove that a socket was active earlier, and cannot infer exact event times without considering clock settings. A claim that a module is malicious needs supporting evidence such as a file hash, behavior, or comparison with a known-good image. Absence from a list is not proof of absence from the system.

### 3.5 Alternative explanations and uncertainty

A task with no parent in the image may be an orphan whose parent exited. A kernel thread has no user address space by design. A module with no file path may be built into the kernel or loaded from a deleted file. An executable private region may come from a just-in-time compiler. Each interpretation needs a benign alternative, and the examiner states which evidence favors one reading.

### 3.6 Correlation

Linux memory findings should be checked against logs, the file system, and network evidence. A mapped library path can be verified against a file and hashed. A command line in a task structure can be compared with shell history. A socket can be compared with firewall logs. Cross-domain fundamentals live in `05-Linux-and-Ethical-Hacking-Tools/` and `06-Operating-System-Security/`. [[Memory-Timeline-Analysis]] provides the correlation method.

## 4. Practical Implementation: Enumerating Linux Artifacts

### 4.1 Objective and dependencies

The goal is to confirm Linux image detection and run core plugins against an authorized sample image. The tool is Volatility 3 with symbols matching the kernel build. All commands read a working copy.

Confirming the image and listing tasks:

```bash
python -m volatility3 -f /lab/sample.mem linux.info
python -m volatility3 -f /lab/sample.mem linux.pslist
python -m volatility3 -f /lab/sample.mem linux.pstree
```

The first plugin reports kernel details used to select symbols. The second lists processes, and the third arranges them by parent. Expected output is three tables. Interpretation: agreement between the list and the tree supports a coherent view. A common error is a missing symbol table for the kernel build, which the tool reports. Evidence integrity is preserved by reading a working copy only.

### 4.2 Documented command-history plugin

Linux shell history can sometimes be recovered from process memory:

```bash
python -m volatility3 -f /lab/sample.mem linux.bash
```

Expected output is a table of commands associated with bash processes if the relevant structures are present. Interpretation: a recovered command is evidence that the string existed in that process's memory at capture time. It is not proof that the command completed successfully or that a person typed it. A missing result does not prove no command was run. See [[Command-History-Artifacts]].

### 4.3 Python filtering of a task export

This script reads a task CSV export and groups tasks by memory descriptor value to illustrate thread grouping. It uses standard library only and makes no claim about malicious activity.

```python
import csv
from pathlib import Path
from collections import defaultdict

source = Path("/lab/out/pslist.csv")
groups = defaultdict(list)
with source.open(newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        key = row.get("Mm", "") or "none"
        groups[key].append(row.get("Comm", ""))

for key, names in groups.items():
    if len(names) > 1:
        print("SHARED_MM", key, names)
```

The script groups task rows by the memory descriptor field and prints groups with more than one task. Expected output is zero or more lines listing shared descriptors and task names. Interpretation: a shared descriptor suggests threads of one process, but the field name and format depend on the tool version and must be confirmed. Validation label: `NOT_TESTED`.

## 5. Advanced: Namespaces, Containers, and Anti-Forensics

### 5.1 Namespaces and containers

Linux namespaces isolate processes from each other. A process in a network namespace sees a different set of interfaces and sockets; a process in a mount namespace sees a different file system view. Containers rely heavily on namespaces. A forensic tool must read namespace context to interpret a path or address correctly. Two processes with the same virtual path may refer to different files in different mount namespaces. An examiner should record namespace identifiers where the tool provides them.

### 5.2 Kernel hardening and read restrictions

Features such as kernel address space layout randomization, read-only data structures, and restricted access to kernel memory change what an image reveals. Some distributions enable stricter defaults. An examiner should record the kernel version, configuration where available, and any hardening detected. A gap caused by a protection is not evidence of attacker activity.

### 5.3 Rootkits and manipulation

A privileged attacker can hide a process by unlinking its task structure, hide a module from the module list, or patch the system call table. Scanning and cross-source checks help detect these changes. For example, a task found by scanning but absent from the list is a strong screen, though it may be a freed object. A module present in code regions but absent from the list needs investigation. [[Code-Injection-Indicators]] and [[Kernel-Objects]] extend these methods.

### 5.4 Large fleets and automation

Analysis at scale requires consistent symbol management. A single wrong symbol file can corrupt results across many images. Automation should validate symbol matching for each image before running plugins, store outputs with hashes, and normalize identifiers for comparison. Record the tool version and output hash for each run. Never merge results from different cases without clear labeling.

### 5.5 Research and validation

Linux kernels change rapidly and distributions apply different configurations. An examiner who relies on a structure detail should confirm it in the source or official documentation for that version and validate on a test image. Community research is valuable but must be checked. Keep copies of symbol files and tools used so a finding can be reproduced later.

## Summary

Linux represents processes as tasks, address spaces as memory descriptors, and regions as virtual memory areas. Kernel modules and function tables live in a reserved kernel region, and namespaces shape what each process can see. Tools decode these structures with version-specific symbols and reach most artifacts from a reliable task list. List traversal, scanning, and cross-source validation must work together to counter hiding and version drift. The next group of notes applies this foundation to individual memory artifacts.

## References

- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
- [Linux Insides](https://0xax.gitbooks.io/linux-insides/) — Kuznetsov. Accessed 2026-11-27.
- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Linux man-pages: proc_pid_maps(5)](https://man7.org/linux/man-pages/man5/proc_pid_maps.5.html) — Linux man-pages project. Accessed 2026-11-27.
- [The Linux Kernel Documentation](https://www.kernel.org/doc/html/latest/) — The Linux Kernel Organization. Accessed 2026-11-27.
