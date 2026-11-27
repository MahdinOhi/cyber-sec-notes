---
title: Thread Analysis
aliases:
  - Thread Objects in Memory
  - Stack Analysis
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

# Thread Analysis

> [!info]+ Key idea
>
> Threads are the units of execution inside a process. Their objects record state, stacks hold call history, and both can reveal activity that process-level artifacts miss, but stack decoding is version-specific and easily stale.

A process is a container; a thread is what actually runs. Each process has at least one thread and often many. When an examiner looks only at processes, important detail is lost. A malicious action may appear as an extra thread inside a legitimate process, a remote thread may be created in another process, and a terminated thread's stack may hold the last function calls before an event. Thread analysis examines these objects and their stacks to understand what a process was doing.

This note explains thread objects, user-mode thread environment blocks, stacks, and what an examiner can conclude from them. It follows [[Process-Trees]] and supports [[Code-Injection-Indicators]] and [[Malware-Detection-in-Memory]]. It uses community-documented names without fixed offsets.

## 1. Fundamentals: What a Thread Is

### 1.1 A working definition

A thread is a sequence of execution within a process. Threads of the same process share its address space and resources but have their own registers, stack, and execution state. The operating system schedules threads, not processes. A process with several threads can perform several activities at once.

In memory, each thread is represented by a kernel object. On Windows this is commonly called an executive thread object or ETHREAD. On Linux, a thread is a task structure that shares a memory descriptor with its siblings. A tool enumerates threads by following lists stored in the process object or by scanning.

### 1.2 Why threads matter

Threads answer process-level questions more precisely. A process may appear legitimate by name and path, but contain a thread whose start address lies in an unbacked executable region. That is a strong screen for injected code. A remote thread created in a system process is a classic injection technique. A thread whose stack shows calls into a suspicious module links activity to that module.

Threads also help with timing and state. A thread's creation time can be compared with a process creation time. A waiting thread versus a running thread tells something about the system at capture. A thread that no longer appears in a process list but still has a stack may be a terminated thread whose memory remains.

### 1.3 A simple example

Imagine a legitimate process with three threads. Two have start addresses inside known modules. The third starts in a private executable region that belongs to no loaded module. The examiner observes the start addresses and region ownership. The interpretation may be a injected thread. Before concluding, the examiner checks the region's content, the process's modules, and any network connections. The thread is a lead supported by other artifacts.

### 1.4 Core terminology

- A thread object is the kernel structure representing a thread.
- A thread environment block (TEB) is a user-mode structure with thread-specific data on Windows.
- A stack is a memory region that holds function frames, local variables, and return addresses.
- A start address is the location where a thread began execution.
- A remote thread is a thread created in one process by another process.
- A call stack is the chain of function calls that led to the current point of execution.

> [!note]+ Threads share memory
>
> All threads of a process see the same address space. A string found on one thread's stack is not attributed to a different process, but it may belong to that process's shared heap.

## 2. Technical Internals: Thread Objects and Stacks

### 2.1 Thread object fields

A thread object records its owning process, identifiers, creation and exit times, scheduling state, priority, and pointers to stacks. A tool enumerates threads by following the thread list in the process object or by scanning kernel pools. The owning process pointer lets a tool build a complete process-to-thread map.

Removal of a thread from the list is possible but less common than process unlinking. A thread may also be in a terminated state with its object still present. An examiner should distinguish active threads from terminated ones using state and exit time where available.

### 2.2 User-mode thread environment block

On Windows, each thread has a TEB in the process's address space. It holds thread-local storage, exception handling data, and a pointer back to the process environment block. A tool can find the TEB through the thread object and read it through translation. The TEB helps locate the stack and confirms the thread's user-mode context. A kernel-mode thread may have no TEB, which is normal.

### 2.3 Stacks and call frames

A stack grows as functions are called. Each call pushes a frame containing local variables, saved registers, and a return address. Walking a stack means following these frames to reconstruct the call chain. The result is a call stack. A call stack can show which module called a function, which is valuable when a thread's start address is suspicious.

Stack walking is version-specific. Frame layout depends on architecture, compiler, and operating system. A tool must use correct symbol data or the walk produces nonsense. An examiner should treat a partial or failed walk as a limitation, not as evidence that no calls occurred.

### 2.4 Stale stack content

Stack memory is reused. When a thread ends, its stack may keep old frames until overwritten. A captured stack may therefore describe a past call chain rather than the current one. A thread marked terminated with a readable stack is likely stale. Even an active thread's stack can contain remnants below the current stack pointer. Interpretation must account for this.

The following diagram shows the chain from process to thread to stack and what each level provides.

```mermaid
flowchart TD
  A["Process object"] --> B["Thread list"]
  B --> C["Thread object"]
  C --> D["Start address"]
  C --> E["Thread state and times"]
  C --> F["Stack pointer"]
  F --> G["Stack frames"]
  G --> H["Return addresses into modules"]
  D --> I["Region ownership check"]
  H --> J["Call chain interpretation"]
```

The diagram separates direct observations (start address, state, pointer) from derived interpretation (call chain). A wrong value at any early step weakens every later step.

### 2.5 Remote threads and injection

A thread created in another process is a common injection technique. The creator calls a function to start execution in the target process. The target's thread object may show a start address in a region that the target did not load from disk. A tool can compare the start address with the target's module list. A mismatch is a strong screen, but just-in-time compilers also create threads in generated code, so state the alternative.

### 2.6 Threads across operating systems

On Windows, the executive thread object and TEB are the main sources. On Linux, tasks are threads, and grouping by memory descriptor identifies a process. A tool that reports each Linux task as a process will inflate the process count. An examiner should confirm how the tool groups tasks and adjust counts accordingly. Kernel threads appear as tasks without user address spaces and are normal.

## 3. Forensic Analysis: Interpreting Threads

### 3.1 Observation

Observations are the thread identifiers, owning process, state, times, start address, and readable call frames. Record whether a thread came from a list or a scan. A start address that falls inside a named module is an observation. A return address pointing to a specific module is an observation. Do not attach intent to these facts in the observation section.

### 3.2 Interpretation

Interpretation asks what the start address and call chain suggest. A start address in an unbacked executable region may indicate injected code. A call chain through an unexpected module may indicate a hook. A remote thread from one process into another may indicate injection. Each interpretation needs alternatives: generated code, debugging, legitimate instrumentation, or stale stack data.

### 3.3 Assumption

Assumptions include treating a readable stack as current, assuming a start address identifies the thread's purpose, and assuming all threads were found. Test these against thread state, symbol consistency, and cross-source artifacts. State untested assumptions as uncertainty.

### 3.4 Supported and unsupported conclusions

Supported: a thread object with given state and start address existed at capture time. Unsupported: that the thread completed its work, that a person directed it, that a call chain is complete, or that a remote thread was malicious. A stale stack can show calls that happened earlier or in a different context.

### 3.5 Reliability and correlation

Reliability is high for start addresses and owning process, moderate for state and times, and lower for deep call stacks. Correlate with module lists, region protections, network connections, and process trees. A thread whose start address is unbacked, whose process has a suspicious connection, and whose parent chain is unusual is well supported as a lead. A single unusual start address is not.

## 4. Practical Implementation: Listing and Screening Threads

### 4.1 Objective and dependencies

The goal is to enumerate threads from an authorized Windows image and screen their start addresses against module regions. The tool is Volatility 3 with matching symbols. Verify plugin names against current documentation because availability changes.

Listing threads:

```bash
python -m volatility3 -f /lab/sample.mem windows.threads
```

Expected output is a table of threads with owning process identifiers, thread identifiers, start addresses, and times. Interpretation: compare each start address with the owning process's modules. Common errors include a missing symbol table and truncated output. The image is read only.

### 4.2 Screening start addresses in Python

This script reads a thread export and a module export and reports threads whose start address falls outside all listed module ranges. Addresses are parsed as hexadecimal integers. It uses standard library only.

```python
import csv
from pathlib import Path

def load_threads(path):
    rows = []
    with Path(path).open(newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            try:
                start = int(row["StartAddress"], 16)
                pid = row.get("PID", "")
            except (KeyError, ValueError):
                continue
            rows.append((pid, start, row.get("ImageFileName", "")))
    return rows

def load_ranges(path):
    ranges = []
    with Path(path).open(newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            try:
                base = int(row["Base"], 16)
                size = int(row["Size"], 0)
            except (KeyError, ValueError):
                continue
            ranges.append((base, base + size))
    return ranges

threads = load_threads("/lab/out/threads.csv")
ranges = load_ranges("/lab/out/modules.csv")
for pid, start, name in threads:
    if not any(low <= start < high for low, high in ranges):
        print("UNBACKED", pid, hex(start), name)
```

The script parses hexadecimal addresses from two CSV files and prints threads whose start address is outside all module ranges. Expected output is zero or more lines. Interpretation: an unbacked start address is a screening signal, not a finding. Just-in-time compilers and packers produce them. Validation label: `NOT_TESTED`.

## 5. Advanced: Injection, Stacks, and Scale

### 5.1 Remote thread detection

Compare each thread's owning process with the process that created it where creation data exists. A thread in a system process with a start address in a private region is a strong screen. Follow with region content and network checks. Injection techniques vary, and some do not create a new thread, so absence of a remote thread does not rule out code injection.

### 5.2 Stack-based interpretation

A decoded call stack can link a thread to a module function. Use it to support or refute a hypothesis about what the thread was doing. Treat incomplete walks as limits. A stack that shows a return address inside a suspicious region strengthens a lead; a stack that shows only system calls may mean the thread was waiting.

### 5.3 Anti-forensic considerations

An attacker can terminate a thread after an action, leaving a stale stack, or create a thread that immediately sleeps to avoid detection. A tool that reports only active threads may miss it. Scanning for thread objects and checking state helps. Correlate with other artifacts that persist, such as handles and network connections.

### 5.4 Automation and baselines

Fleet analysis compares thread counts and unbacked start addresses against baselines. Normalize by process role, because some applications legitimately create many threads. Store outputs with hashes and tool versions. Require analyst review of alerts because false positives are common.

### 5.5 Research and validation

Thread and stack layouts change with architecture and compiler. Validate stack walking on a test system before relying on it. Keep the symbol file used. Research on new injection techniques is useful but must be tested against the actual tool and build.

## Worked Thread Scenario

Consider an image with a trusted process that contains a thread starting outside its known modules. The case question is whether that thread represents injected execution. The analyst treats the start address as a screen and tests it carefully.

### Establishing module coverage

The analyst lists the process's modules with base addresses and sizes. Each module range is recorded. The thread list is then exported with start addresses. A thread whose start address falls inside no module range becomes a candidate. The analyst checks that the address is a valid virtual address in the reconstructed address space, because a corrupted field can produce a false candidate.

### Testing the region

The region containing the start address is examined. Its protection, size, and file backing are recorded. A private executable region is stronger than a file-backed one. The region's content is checked for recognizable code structures and strings. A just-in-time compiler is the leading benign alternative, so the analyst determines whether the process is known to generate code. A system utility that does not is a stronger lead.

### Reading the stack

If a call stack can be walked with correct symbols, return addresses are compared with module ranges. A return address inside the unexplained region supports execution there. The analyst records that a stack may be stale and that an incomplete walk is a limitation, not evidence of absence. A thread in a waiting state may have a stack that shows only system calls.

### Corroborating with other artifacts

A remote thread created by another process is a stronger signal. The analyst checks handles to the owning process and the process tree for a second process that could have created the thread. Network connections from the owning process are recorded. A candidate with a remote thread, a handle, and an external connection is well supported as a lead. Each source is logged separately with its own time basis.

### Reporting

The report states the start address, owning process, region type, and call frames as observations. It gives the interpretation with alternatives and confidence. It does not claim that the thread was malicious or that a person created it. The acquisition method, symbols, and tool versions are recorded.

## Common Errors and Misconceptions

- Treating a stack as current. Stacks are reused and can be stale.
- Assuming every task is a process on Linux. Group by memory descriptor.
- Assuming an unbacked start address proves injection. Generated code is common.
- Trusting a deep call walk without matching symbols. Wrong symbols produce nonsense.
- Ignoring thread state. A waiting or terminated thread changes interpretation.
- Overstating a negative result. A thread may have ended before capture.

## Validation Notes

Validate thread enumeration and stack walking on a clean image with known threads. Keep symbol files. Test the unbacked-start heuristic against applications that generate code legitimately. Record false-positive rates so future findings can weigh the signal properly.

## Summary

Thread objects and stacks add execution-level detail that process lists cannot. Start addresses, owning processes, state, and call frames are the main observations. Decoding is version-specific and stale stacks are common, so treat stacks as supporting evidence and list benign alternatives. Remote threads and unbacked start addresses are strong screens that need corroboration. The next note examines loaded modules, which provide the baseline for judging thread addresses.

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [The Art of Memory Forensics](https://www.wiley.com/en-us/The+Art+of+Memory+Forensics-p-9781118825098) — Ligh, Case, Levy, and Richard. Wiley. 2014. Accessed 2026-11-27.
- [Windows Internals, 7th Edition](https://learn.microsoft.com/en-us/sysinternals/resources/windows-internals) — Russinovich, Solomon, and Ionescu. Microsoft Press. 2017. Accessed 2026-11-27.
- [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/) — Bovet and Cesati. O'Reilly Media. 2005. Accessed 2026-11-27.
- [Microsoft Learn: Threads](https://learn.microsoft.com/en-us/windows/win32/procthread/threads) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Process Injection](https://attack.mitre.org/techniques/T1055/) — MITRE. Accessed 2026-11-27.
