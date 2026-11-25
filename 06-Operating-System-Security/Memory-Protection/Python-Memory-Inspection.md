---
title: Python Memory Inspection
aliases:
  - Inspecting Memory with Python
tags:
  - operating-system-security
  - memory-protection
  - tool
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Python Memory Inspection

> [!info]+ Key idea
>
> Python can read `/proc` files and call system APIs to inspect memory usage and mappings. This gives a portable way to build small audit scripts that report address-space layout and memory growth.

## 1. Fundamentals of Python Memory Inspection

Python itself manages memory through a garbage collector and does not expose raw addresses to normal code. That is a safety advantage. For security inspection, Python is useful as a scripting layer over operating system interfaces.

Using the standard library, a Python script can:

- Read `/proc/<pid>/maps` and `/proc/<pid>/status` on Linux.
- Report virtual and resident memory of a process.
- Use `ctypes` to call system APIs on Windows.
- Track memory growth of a long-running program.
- Parse the output of tools such as `pmap`.

> [!note]+
>
> Python's own objects live in an interpreter-managed heap. The addresses you print from Python are managed by the interpreter and are not directly comparable to C local variables. This note focuses on inspecting the process and system, not on exploiting Python objects.

### 1.1 Why Script Inspection Matters

A script can run regularly, compare values over time, and alert on change. This turns a one-time command into a monitoring control. For example, a steady rise in resident memory may indicate a leak.

## 2. Technical Internals: Reading proc from Python

### 2.1 Reading maps

```python
#!/usr/bin/env python3
from pathlib import Path

def read_maps(pid="self"):
    path = Path("/proc") / str(pid) / "maps"
    with path.open(encoding="utf-8") as handle:
        for line in handle:
            fields = line.split(maxsplit=5)
            if len(fields) < 5:
                continue
            region, perms = fields[0], fields[1]
            name = fields[5].strip() if len(fields) == 6 else ""
            print(f"{region} {perms} {name}")

read_maps()
```

Explanation:

- `Path` builds the file path safely.
- `split(maxsplit=5)` separates fields while keeping pathnames with spaces intact.
- `perms` is the permission string, such as `rw-p`.
- `read_maps()` inspects the current process by default.

Expected output: one line per mapping with its address range, permissions, and pathname. Common errors: `FileNotFoundError` on non-Linux systems; permission errors for other users' processes. Security implication: this is a read-only inspection.

### 2.2 Summarising Memory Usage

```python
#!/usr/bin/env python3
from pathlib import Path

def memory_totals(pid="self"):
    path = Path("/proc") / str(pid) / "status"
    wanted = {"VmSize:", "VmRSS:", "VmSwap:"}
    with path.open(encoding="utf-8") as handle:
        for line in handle:
            if line.split(":", 1)[0] + ":" in wanted:
                print(line.strip())

memory_totals()
```

Purpose: print virtual size, resident set, and swap usage. Expected output: three lines with values in kilobytes. Security implication: tracking these over time detects leaks or exhaustion.

### 2.3 Detecting Writable Executable Mappings

```python
#!/usr/bin/env python3
from pathlib import Path

def find_rwx(pid="self"):
    path = Path("/proc") / str(pid) / "maps"
    found = []
    with path.open(encoding="utf-8") as handle:
        for line in handle:
            parts = line.split(maxsplit=5)
            if len(parts) >= 2 and "w" in parts[1] and "x" in parts[1]:
                found.append(line.strip())
    return found

issues = find_rwx()
print(f"writable executable mappings: {len(issues)}")
for item in issues:
    print(item)
```

Purpose: scan for mappings that are both writable and executable. Expected output: a count, normally zero. Security implication: any result deserves review; see [[W-X]].

### 2.4 The Inspection Flow

```mermaid
flowchart TD
    A["Python script starts"] --> B["Open /proc maps or status"]
    B --> C["Parse fields"]
    C --> D["Filter relevant lines"]
    D --> E["Report or compare over time"]
    E --> F["Alert on unexpected change"]
```

This diagram shows the script's role as a reader and interpreter of kernel-provided data. The kernel remains the source of truth.

### 2.5 Windows Usage

On Windows, use `psutil` or `ctypes` with the Windows API. `psutil` is a third-party package; check availability before use.

```python
#!/usr/bin/env python3
import psutil

process = psutil.Process()
info = process.memory_info()
print(f"rss: {info.rss}")
print(f"vms: {info.vms}")
```

Purpose: report resident and virtual memory on Windows and Linux. Expected output: two byte counts. Security implication: cross-platform monitoring with one interface. Verify that `psutil` is installed before relying on it.

## 3. Security Analysis

### 3.1 Benefits

- Readable, small scripts.
- Easy integration with monitoring systems.
- Cross-platform options through libraries.
- No compilation needed.

### 3.2 Limitations

- Python adds interpreter memory to the process being measured.
- `/proc` formats can vary across kernel versions.
- Access to other processes may require privileges.
- Scripts can be fooled by containers that virtualise `/proc`.

### 3.3 Safe Use

Read only. Do not attempt to write to process memory from Python in a learning context. Reading `/proc/<pid>/mem` of another process is restricted and should not be attempted without authorisation.

### 3.4 Verification Role

Use Python scripts to verify that protections are active, such as the absence of writable executable mappings, and to track memory growth over time.

## 4. Practical Implementation: Verification

### 4.1 Run the Maps Script

```bash
python3 inspect_maps.py | head -n 10
```

Expected output: ten mapping lines. Common errors: script not executable; run with `python3`. Security implication: read-only result.

### 4.2 Run the RWX Check

```bash
python3 find_rwx.py
```

Expected output: a count of zero in a normal process. Security implication: a non-zero count triggers investigation.

### 4.3 Monitor Growth

```python
#!/usr/bin/env python3
import time
from pathlib import Path

def rss_kb():
    for line in Path("/proc/self/status").read_text(encoding="utf-8").splitlines():
        if line.startswith("VmRSS:"):
            return line.split()[1]
    return "unknown"

for _ in range(5):
    print("rss kB:", rss_kb())
    time.sleep(1)
```

Purpose: print resident memory five times at one-second intervals. Expected output: five values, which may be stable or rise slightly. Security implication: a sustained rise may indicate a leak.

### 4.4 Confirm Hardening Elsewhere

Combine the script with `cat /proc/sys/kernel/randomize_va_space` and `grep '\[stack\]' /proc/self/maps` for a fuller picture.

## 5. Advanced Topics

### 5.1 psutil for Cross-Platform Audits

`psutil` provides memory, process, and system information on many platforms. Verify its version and source before use in a security tool.

### 5.2 Parsing smaps

`/proc/<pid>/smaps` gives per-mapping resident memory. A Python script can sum resident pages per library to find heavy consumers.

### 5.3 Tracking Long-Running Services

Periodic sampling of RSS can reveal slow leaks that tests miss. Store samples with timestamps and review trends.

### 5.4 Python and Memory-Safety Research

Python's managed memory is itself a research topic for garbage collector safety and side channels. It is distinct from the C memory safety issues in this chapter.

### 5.5 Limitations of Address Randomisation Checks

A Python script can show that addresses change between runs, but it cannot prove entropy strength. That requires understanding the platform's randomisation design; see [[ASLR-OS]].


## 5.6 Extended Study Notes

### Context and Importance
Python memory inspection is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. Python scripts read proc files and system APIs to report mappings, usage, and memory growth. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Without protection, a wrong write may silently corrupt data, and a later operation may use the corrupted value as though it were valid. Protections convert that silent failure into a visible one, or make an attack that depends on exact knowledge unreliable.

The practical importance grows with scale. A bug in a local program affects one user. The same bug in a network service, browser, or kernel component can be reached by untrusted input from many people. A protection that raises the cost of exploitation therefore protects a large population. This is why operating system and toolchain vendors invest in mechanisms that many application developers rarely think about directly. When you study Python memory inspection, think about the entire path from the bug to the consequence, because the defence acts on one step of that path.

### Mechanism in Detail
The standard library can open `/proc/<pid>/maps` and `/proc/<pid>/status` and parse their lines. A script can summarise virtual and resident memory, count executable mappings, and find writable executable regions. On Windows, `psutil` or system APIs provide similar information through a cross-platform interface.

Python's own memory is managed by an interpreter, so Python object addresses are not comparable to C locals. The value of the language here is as a scripting layer for monitoring. Scripts can sample memory over time and alert on unexpected change; see [[Memory-Corruption-Detection]]. Access to other processes may need privileges, and containers can present a partial view of `/proc`.

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit, a cache of translations, or a dedicated instruction. The operating system configures the primitive and handles the exceptions it produces. The compiler inserts the instructions or metadata the runtime needs. The application developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This dependency is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe to run in a lab. It produces no exploit code and affects only the process that runs it.

```bash
python3 -c "from pathlib import Path; print(Path('/proc/self/status').read_text()[:200])"
```

This one-line script reads the current process status through Python. Extend it into a script that parses fields and compares samples. Verify that `psutil` is installed before depending on it for cross-platform checks.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, the tool version, and the configuration before drawing a conclusion. Record all three in a lab report. Repeating the same command on a different system is a good way to learn which parts of the behaviour are architectural and which are implementation choices.

### Common Mistakes and Troubleshooting
- Assuming Python object addresses reveal physical memory.
- Parsing proc fields with a fixed split that breaks on pathnames with spaces.
- Running inspection scripts against unauthorised processes.
- Treating a container view as a full host view.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by the hardware, or supported but disabled by configuration. Verification closes this gap. Another recurring pattern is treating a detected failure as a fix. A canary abort, a sanitizer report, or a guard fault means the mechanism worked, but the underlying bug remains and must still be corrected; see [[Memory-Corruption-Root-Causes]].

### Scenario: Investigating an Unexpected Result
A script reports a growing resident set for a long-running service. Confirm the trend with `/proc/<pid>/status` directly, then use Valgrind or ASan to find the allocation site; see [[Valgrind]]. Compare virtual and resident totals to distinguish a leak from demand paging.

The response to such a finding follows a consistent order. Confirm the observation with a second, independent tool. Check the configuration that controls the behaviour. Reproduce the result in an isolated environment. Identify the root cause before changing any setting. Fix the cause, add a regression test, and verify the fix with the same tools that found the problem. Avoid the temptation to disable a protection to make a symptom disappear, because that trades a visible failure for a hidden weakness; see [[Memory-Protection-Limitations]]. Once the fix is deployed, confirm that the original observation no longer occurs and keep the evidence for the record.

### Verification Checklist
1. Record the platform, operating system version, and tool versions before testing.
2. Confirm that the mechanism is supported by the hardware where relevant.
3. Confirm that the build includes the necessary compiler or linker options.
4. Confirm the runtime state with an operating system interface such as a `/proc` file.
5. Confirm that the expected protection or failure behaviour occurs in a controlled lab.
6. Record the exact commands and observations so the result can be compared later.
7. Restore any temporary configuration change before finishing the session.
8. Remove generated binaries and test output during cleanup.
9. Add a regression test so the finding cannot silently return in a future release.

### Historical Context
Early systems offered little protection against memory mistakes. Programs addressed memory directly, and a single error could corrupt the operating system. Virtual memory introduced a level of indirection that made permission checks possible. Hardware vendors then added dedicated bits and instructions, and compilers learned to insert checks automatically so protections could be applied without rewriting every program. Understanding this order explains why modern systems need cooperation across many layers. Each generation added a mechanism on top of assumptions established by the previous one, and those assumptions still shape the design today.

### Review Questions
1. What problem does Python memory inspection solve, and which step of an attack does it block?
2. Which layers must cooperate for it to work, and what happens when one is missing?
3. How would you verify that it is active on a system you are authorised to inspect?
4. What class of attack remains possible even when it is enabled?
5. Which bug classes does it prevent, and which does it only detect?
6. How does it interact with address randomisation and no-execute protection?
7. What would you record in a lab report to make the result reproducible?
8. Why is a detected failure not the same as a fixed bug?
9. How does the mechanism behave under optimisation or in a multithreaded program?
10. Where would you look first if a test showed the protection was absent?

Answering these questions from memory is a useful self-test. If an answer is unclear, return to the relevant section and to the related notes. The goal is not to memorise names but to explain the mechanism, its scope, and its limits to another person.

### Related Notes
See [[proc-Memory-Inspection]], [[Memory-Mapping-Inspection]], [[Memory-Corruption-Detection]], and [[Valgrind]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time. The strongest result comes from applying all three approaches together, then verifying that each layer is actually present.


### Final Practical Note
When you finish a study session on this topic, write a short summary in your own words that covers three things: what the mechanism protects, what it does not protect, and how you would verify it. This habit turns reading into understanding. Test the summary by explaining it to someone who has not read the note. If you cannot answer a question without looking, revisit that section. Keep a small lab directory with the commands you ran and the observations you recorded, because memory behaviour depends on exact versions and settings, and a result without that context is hard to reuse.

## Summary

Python is a convenient scripting layer for memory inspection through `/proc` and system libraries. Scripts can read mappings, report memory totals, find writable executable regions, and track growth. They are read-only and safe when limited to authorised processes. Remember that Python's own memory is interpreter-managed. The next note covers memory mapping inspection specifically.

## References

- [Python documentation: pathlib](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Accessed 2026-11-25.
- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [psutil documentation](https://psutil.readthedocs.io/en/latest/) — psutil contributors. Accessed 2026-11-25.
- [Microsoft Learn: Process memory usage](https://learn.microsoft.com/en-us/dotnet/api/system.diagnostics.process.workingset64) — Microsoft. Accessed 2026-11-25.
- [Linux kernel documentation: proc filesystem](https://www.kernel.org/doc/html/latest/filesystems/proc.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
