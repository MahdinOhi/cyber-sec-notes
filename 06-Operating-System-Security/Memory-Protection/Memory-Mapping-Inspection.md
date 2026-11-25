---
title: Memory Mapping Inspection
aliases:
  - Inspecting Memory Mappings
tags:
  - operating-system-security
  - memory-protection
  - tool
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Memory Mapping Inspection

> [!info]+ Key idea
>
> Memory mapping inspection means listing the regions mapped into a process and interpreting their addresses, permissions, and backing files. It confirms how files, libraries, heap, and stack are placed and protected.

## 1. Fundamentals of Mapping Inspection

Every running process has a set of memory mappings. Each mapping is a virtual address range with a permission set and an optional backing object such as a file. Inspecting them answers practical questions: which libraries are loaded, whether the stack is executable, where the heap sits, and whether any region is both writable and executable.

On Linux the main source is `/proc/<pid>/maps`; see [[proc-Memory-Inspection]]. On Windows the equivalents are Process Explorer and system APIs. This note focuses on reading and interpreting mappings using ordinary tools.

> [!note]+
>
> Inspect your own processes or systems you are authorised to examine. Mapping data can reveal loaded software and paths, which is sensitive in some contexts.

### 1.1 What a Mapping Line Means

A line from `/proc/self/maps` has this form:

```text
7f3a2c000000-7f3a2c021000 r--p 00000000 08:01 1234 /usr/lib/libexample.so
```

- The first field is the address range.
- The second is permissions: read, write, execute, private or shared.
- The third is the offset in the backing file.
- The fourth and fifth identify the device and inode.
- The last field is the pathname or a label such as `[heap]` or `[stack]`.

## 2. Technical Internals: Inspection Tools

### 2.1 Listing Mappings

```bash
cat /proc/self/maps
```

Purpose: show all mappings of the current process. Expected output: many lines covering the executable, libraries, heap, stack, and anonymous regions. Security implication: this is the authoritative view of the address space.

### 2.2 Using pmap

```bash
pmap -x $$ | head -n 15
```

Purpose: show a process's memory map with resident and dirty page counts. `$$` is the shell's process identifier. `-x` requests extended format. Expected output: a table with address, size, resident memory, dirty memory, permissions, and mapping name. Common errors: pmap may be absent on minimal systems. Security implication: identifies which mappings consume physical memory.

### 2.3 Filtering by Permission

```bash
grep 'r-xp' /proc/self/maps | wc -l
```

Purpose: count executable mappings. Expected output: a number. Security implication: unexpected executable mappings, especially anonymous ones, may indicate injected code or just-in-time compilation.

```bash
grep 'rwxp' /proc/self/maps
```

Purpose: find writable executable mappings. Expected output: normally no lines. Security implication: any match should be investigated; see [[W-X]].

### 2.4 The Inspection Diagram

```mermaid
flowchart TD
    A["Process address space"] --> B["Read /proc/pid/maps"]
    B --> C["Group mappings by permission"]
    C --> D["Executable code regions"]
    C --> E["Writable data regions"]
    C --> F["Anonymous and special regions"]
    F --> G["Identify heap, stack, and mmap areas"]
    D --> H["Check for unexpected executable memory"]
```

This diagram shows a workflow: read, group by permission, and interpret. It turns a raw list into a security judgement.

### 2.5 Observing a New Mapping

Run the `mmap` demo from [[Paging-and-Memory-Mapping]] in the background and inspect its maps before and after allocation. The new anonymous mapping appears as a region with `rw-p` and no pathname.

## 3. Security Analysis

### 3.1 What Inspection Detects

- Writable executable mappings that violate policy.
- Unexpected anonymous executable memory.
- Libraries loaded at unusual addresses or from unexpected paths.
- Stack mapping that is executable.
- Large anonymous mappings that may indicate hoarding of memory.

### 3.2 Limitations

- Mappings are a snapshot and can change.
- Just-in-time runtimes legitimately create executable anonymous memory.
- Some mappings are labelled only by inode, which needs extra lookup.
- Containers can present a partial view.

### 3.3 Safe Practice

Use inspection as verification, not as a sole detection control. Record the normal mapping set for a critical process and compare over time. Investigate deviations with additional evidence.

## 4. Practical Implementation: Guided Inspection

### 4.1 Inspect the Current Shell

```bash
echo "shell pid: $$"
cat /proc/self/maps | grep -E 'r-xp|rw-p' | head -n 10
```

Expected output: the shell identifier and ten code or data mappings. Security implication: confirms the permission split.

### 4.2 Check the Stack

```bash
grep '\[stack\]' /proc/self/maps
```

Expected output: a mapping with `rw-p` permissions. Security implication: the third character being `-` confirms a non-executable stack; see [[NX-Bit]].

### 4.3 Inspect a Program's mappings

```bash
./layout_demo & pid=$!; sleep 1; cat /proc/$pid/maps | head -n 20; wait
```

Purpose: view a running program's mappings while it executes. Expected output: mappings for its binary and libraries. Security implication: connects layout theory to a live process.

### 4.4 Use pmap for Sizes

```bash
pmap -x $$ | tail -n 5
```

Expected output: summary lines including total memory. Security implication: useful for spotting excessive memory use.

## 5. Advanced Topics

### 5.1 smaps for Detail

`/proc/<pid>/smaps` expands each mapping with resident, shared, dirty, and swap usage. It is slower to read but gives precise per-region accounting.

### 5.2 Mapping Names and Special Regions

Labels such as `[heap]`, `[stack]`, and `[vdso]` describe special regions. The virtual dynamic shared object (vdso) provides fast system call entry and is mapped executable by design. Recognising it prevents false alarms.

### 5.3 Windows Mapping Inspection

Process Explorer shows mapped regions and their permissions. PowerShell can call Windows APIs through `ctypes`-style interop or use `psutil`. See [[Windows-Memory-Protection]].

### 5.4 Mapping Inspection in Forensics

Memory images contain mapping information that helps reconstruct process state. This belongs to `09-Digital-Forensics/`.

### 5.5 Research Uses

Researchers study mapping patterns to detect anomalies and to evaluate randomisation entropy. See [[Memory-Protection-Research]].

### 5.6 Extended Discussion: Reading a Full Map

A complete `/proc/<pid>/maps` output can contain dozens of lines. Reading it effectively requires a method. Start at the lowest addresses and move upward. The first mappings belong to the executable: a read-only executable text region, then read-only data, then read-write data. These lines share the pathname of the binary. Next come anonymous regions for the heap, which may be one large `rw-p` line or several smaller ones. Then come the libraries, each usually contributing a read-only executable segment and one or two data segments. Near the top of the user range sits the stack, labelled `[stack]`. Other labels include `[vdso]`, which is a small executable region provided by the kernel for fast system calls, and `[heap]`.

The permission string is the most security-relevant field. Its four characters are read, write, execute, and private or shared. A `p` in the fourth position means a private mapping, usually with copy-on-write semantics; an `s` means shared. A shared writable mapping can be observed by other processes that map the same object, which matters for shared memory. Code is normally `r-xp`, data is `rw-p`, and constants are `r--p`. Any `rwxp` line deserves investigation, though a just-in-time compiler may create one temporarily; see [[W-X]].

The offset and inode fields help identify anonymous versus file-backed memory. Anonymous mappings have an inode of zero and no pathname. File-backed mappings carry the device and inode of the file. If a pathname is missing, you can sometimes resolve it by looking up the inode in `/proc/<pid>/fd`, but this is not always possible. The address range tells you the virtual addresses, which you can compare with addresses printed by a program or observed in GDB; see [[GDB-Basics]].

### 5.7 Worked Scenario: Finding an Unexpected Mapping

Suppose an audit finds an anonymous `rwxp` mapping in a long-running server. The first question is whether the process legitimately generates code. Check the process command line with `tr '\0' ' ' < /proc/<pid>/cmdline` and identify the binary. If it is a browser, language runtime, or database with a just-in-time compiler, the mapping may be expected. If it is a small utility with no such feature, the finding is suspicious.

Next, look at the mapping's size and neighbours. A large anonymous executable region next to writable anonymous regions is typical of a just-in-time compiler. A small one near the heap could be injected code. Check whether the mapping appeared after a network request by sampling the maps file repeatedly. Then examine the executable's own segments with `readelf -l` and confirm that its legitimate code is `r-x` and not `rwxs`.

If the process is not authorised to generate code, capture the finding with timestamps and correlate it with network logs and crash reports. Do not attempt to dump or analyse the contents in a production environment without authorisation. In a lab, reproduce the observation with a controlled test program and use AddressSanitizer or a debugger to understand the cause; see [[AddressSanitizer]].

### 5.8 Troubleshooting Table

| Observation | Likely cause | Next check |
|---|---|---|
| No `[stack]` line | Process exited before inspection | Keep process alive with a sleep |
| Many anonymous `r-xp` lines | Just-in-time compiler or loaded plugins | Identify the process and its purpose |
| A `rwxp` line | Dynamic code generation or corruption | Check binary and process role |
| Permission denied | Process owned by another user | Use authorised context only |
| Missing pathname | Anonymous mapping or deleted file | Check inode and fd links |

### 5.9 Verification Checklist

- Record the process identifier, command line, and inspection time.
- Confirm the executable segments are read-execute and read-write, not write-execute.
- Confirm the stack permission lacks the execute character.
- Count anonymous executable mappings and explain each one.
- Compare two samples to identify mappings that appear dynamically.
- Explain any `rwxp` mapping before closing the finding.
- Keep the captured output in an access-controlled location.

Mapping inspection is a verification technique. It tells you what the kernel has mapped, not why. Why a mapping exists comes from the program's design and its runtime behaviour. Combining both views is what makes the check useful.


## 5.6 Extended Study Notes

### Context and Importance
Memory mapping inspection is one layer in a defence system that spans hardware, the operating system kernel, compilers, and application code. It lists the regions mapped into a process and interprets their addresses, permissions, and backing files. The reason such layers exist is that software written in C and C++ operates close to the machine, where a small mistake can change behaviour without producing an obvious symptom. Protections convert a silent failure into a visible one, or make an attack that depends on exact knowledge unreliable. The practical importance grows with scale: a bug in a local program affects one user, while the same bug in a network service or browser can be reached by untrusted input from many people.

### Mechanism in Detail
The maps file lists virtual ranges with permissions, offsets, device and inode identifiers, and pathnames. Code is normally read-execute, data is read-write, and constants are read-only. Anonymous mappings have no pathname. The virtual dynamic shared object is a small executable region provided by the kernel for fast system calls. A writable executable line deserves investigation, though a just-in-time compiler may create one temporarily.

Read a full map from the lowest address upward: executable, its data, heap, libraries, stack, and special regions. The fourth permission character distinguishes private from shared mappings, which matters for shared memory. Combine maps with `pmap -x` for resident sizes. The output is a snapshot and must be interpreted alongside the process role; see [[proc-Memory-Inspection]] and [[W-X]].

The mechanism depends on cooperation across several layers. Hardware provides a primitive such as a permission bit or a translation cache. The operating system configures the primitive and handles exceptions. The compiler inserts instructions or metadata, and the developer selects build options that activate the feature. If any layer is missing, the protection is absent even though the source code looks correct. This is why verification with tools such as `readelf`, `nm`, and `/proc` files is part of a serious security review; see [[Secure-C-Compilation]] and [[proc-Memory-Inspection]].

### Worked Local Demonstration
The following demonstration is safe in a lab and produces no exploit code.

```bash
grep -E 'r-xp|rw-p' /proc/self/maps | head -n 10 && pmap -x $$ | tail -n 5
```

List code and data mappings of the current shell and show a size summary with pmap. Count executable mappings and search for `rwxp` lines. Explain every unexpected line before closing a finding.

Expected output varies with the platform, so treat any sample as illustrative rather than guaranteed. If a result differs from the description, check the platform, tool version, and configuration before drawing a conclusion. Record all three in a lab report.

### Common Mistakes and Troubleshooting
- Assuming a just-in-time mapping is malicious without identifying the process.
- Inspecting a process after it has exited, producing no maps.
- Ignoring container namespaces that present a partial view.
- Treating a snapshot as a permanent property of the process.

Each mistake shares the same root pattern: assuming the protection is active without verifying it. A feature can be compiled but not enabled, enabled but unsupported by hardware, or supported but disabled by configuration. Verification closes this gap.

### Scenario: Investigating an Unexpected Result
An audit finds an anonymous `rwxp` mapping in a server. Identify the process command line and determine whether it generates code. Sample the maps repeatedly to see if the mapping is transient. If the process has no reason to generate code, capture evidence with timestamps and investigate in a lab reproduction; see [[AddressSanitizer]].

The response follows a consistent order. Confirm the observation with a second independent tool. Check the configuration that controls the behaviour. Reproduce the result in an isolated environment. Identify the root cause before changing a setting. Fix the cause, add a regression test, and verify with the same tools that found the problem. Do not disable a protection to make a symptom disappear, because that trades a visible failure for a hidden weakness; see [[Memory-Protection-Limitations]].

### Verification Checklist
1. Record the platform, operating system version, and tool versions.
2. Confirm hardware support where relevant.
3. Confirm the build includes the necessary compiler or linker options.
4. Confirm the runtime state through an operating system interface.
5. Confirm the expected protection behaviour in a controlled lab.
6. Record exact commands and observations for later comparison.
7. Restore any temporary configuration change before finishing.
8. Remove generated binaries and test output during cleanup.

### Historical Context
Early systems offered little protection against memory mistakes. Virtual memory introduced a level of indirection that made permission checks possible. Hardware vendors added dedicated bits and instructions, and compilers learned to insert checks automatically. Each generation added a mechanism on top of assumptions established by the previous one, and those assumptions still shape the design today.

### Review Questions
1. What problem does Memory mapping inspection solve, and which step of an attack does it block?
2. Which layers must cooperate for it to work?
3. How would you verify it is active on a system you are authorised to inspect?
4. What attack class remains possible when it is enabled?
5. How does it interact with randomisation and no-execute protection?
6. Why is a detected failure not the same as a fixed bug?

Answering these questions from memory is a useful self-test. The goal is to explain the mechanism, its scope, and its limits to another person.

### Related Notes
See [[proc-Memory-Inspection]], [[W-X]], [[GDB-Basics]], and [[Windows-Memory-Protection]].

These connections matter because no protection works in isolation. A memory bug can be prevented at the source, detected during testing, and made harder to exploit at run time.

## Summary

Mapping inspection lists virtual regions, permissions, and backing files. Use `/proc/<pid>/maps`, `pmap`, and permission filters to find code, data, heap, and stack regions. Look for writable executable mappings and executable stacks as signs of weak policy. Treat the output as a snapshot and consider legitimate just-in-time regions. The next note covers an ASLR verification lab.

## References

- [man7.org: proc(5)](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [man7.org: pmap(1)](https://man7.org/linux/man-pages/man1/pmap.1.html) — Linux man-pages project. Accessed 2026-11-25.
- [Linux kernel documentation: proc filesystem](https://www.kernel.org/doc/html/latest/filesystems/proc.html) — Linux Kernel Organization. Accessed 2026-11-25.
- [man7.org: mmap(2)](https://man7.org/linux/man-pages/man2/mmap.2.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Memory Management](https://learn.microsoft.com/en-us/windows-hardware/drivers/memory/memory-management) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
