---
title: Memory Collection Lab
aliases:
  - Volatile Memory Acquisition Lab
tags:
  - digital-forensics
  - evidence-collection
  - lab
  - memory-forensics
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Evidence Collection Labs
difficulty: advanced
---

# Memory Collection Lab

> [!info]+ Key idea
>
> Capture memory before shutdown, hash the image because no source hash exists, and run verified Volatility 3 plugins on a working copy.

## Lab Title

Acquiring and Checking a Memory Image from a Disposable Linux Virtual Machine


## Objective

The objective of this lab is to practice memory collection on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Advanced. The learner needs Linux command-line skills, familiarity with kernel modules, and basic knowledge of Volatility 3.

## Estimated Completion Time

120 to 150 minutes, including setup, acquisition, verification, analysis, and reporting.

## Learning Objectives

After completing this lab, the learner can:

1. Explain why memory must be captured before shutdown.
2. Acquire a memory image from a disposable Linux virtual machine with a documented tool.
3. Preserve the original system state and write all output to a working directory.
4. Compute a hash for the memory image and verify it before analysis.
5. Use verified Volatility 3 plugin names to enumerate processes.
6. Separate observation, interpretation, and assumption when reading plugin output.


## Prerequisites

Knowledge of volatile evidence and acquisition concepts. Read `[[Order-of-Volatility]]` before starting.

## Background Scenario

A training instructor has supplied a disposable Linux virtual machine that simulates an incident. The learner acts as an examiner who must capture memory before the machine is powered off. All processes and data are synthetic. The goal is to practice memory acquisition and verification, not to solve a real case.

This lab applies the `Evidence-Collection/Memory-Acquisition.md` concepts and [[Volatility-3]] from the memory forensics domain. Use path text for the collection note because another domain also has a note with the same basename.

## Evidence Description

The evidence is the physical memory of the running virtual machine. It includes:

- Kernel and process structures.
- Loaded modules.
- Network state in memory.
- Shell command history in memory.

All data is synthetic. The machine is a lab asset owned by the training environment.

## Evidence Identifiers

Use these identifiers consistently:

- Case identifier: `LAB-MEM-20261127`.
- Virtual machine identifier: `LAB-MEM-01`.
- Memory image identifier: `MEM-001`.
- Working directory: `/work/lab-mem/`.
- Evidence storage: `/evidence/lab-mem/` (read-only for this lab).

See [[Evidence-Identification]].

## Authorization and Scope

This lab uses a disposable virtual machine owned by the training environment. The learner is authorized to load a memory acquisition module in the guest and to capture memory to the working directory. The learner is not authorized to capture memory from any other system.

> [!warning]+ Authorization boundary
>
> Loading a kernel module changes the running system. Do this only on a disposable lab machine you own or have explicit permission to examine. Never capture memory from a production host without authorization.

## Required Software

- A Linux virtual machine with matching kernel headers for the installed kernel.
- LiME, a Linux memory extraction tool, supplied or built by the instructor.
- Volatility 3, installed on the lab host.
- Symbol tables for the guest kernel, supplied by the instructor.
- `sha256sum` from GNU coreutils.

## Tool Versions

Record exact versions. Illustrative baseline:

- Guest Linux kernel: current long-term support release.
- LiME: instructor-supplied version.
- Volatility 3: current release.
- Python 3.11 or later on the lab host.
- `sha256sum`: coreutils 9.x.

Verify with `uname -r` in the guest and `vol -v` on the host. Never assume the baseline matches the actual environment. Volatility 3 requires symbol tables that match the guest kernel; a mismatch will cause plugin failures.

## Lab Architecture

The guest runs a memory acquisition module that writes a memory image to a shared folder on the lab host. The examiner hashes the image and then analyzes a working copy with Volatility 3. The original image is stored read-only.

```mermaid
flowchart TD
  GUEST["Disposable Linux guest LAB-MEM-01"] --> LIME["LiME kernel module"]
  LIME --> SHARED["Shared folder on lab host"]
  SHARED --> IMAGE["Memory image MEM-001"]
  IMAGE --> HASH["Compute SHA-256 hash"]
  HASH --> VERIFY["Verify before analysis"]
  VERIFY --> VOLS["Volatility 3 plugins on working copy"]
  HASH --> STORE["Read-only evidence storage"]
```

The diagram shows that acquisition runs inside the guest and writes to a shared folder. The image is hashed and verified before any plugin runs. Plugins run on a working copy, not on the image of record.

## Dataset Source

The dataset is the live memory of a disposable virtual machine supplied by the training environment. It is synthetic. No real user data or credentials are included. Symbol tables are supplied by the instructor and are not evidence.

## Dataset Licensing Information

The virtual machine and symbol tables are provided for educational use in this course. Do not redistribute them outside the course. LiME and Volatility 3 are open-source tools with their own licenses; verify those licenses before redistributing any component. No copyrighted evidence images are used.

## Setup Instructions

1. Start the virtual machine `LAB-MEM-01` with a shared folder to the lab host.
2. Create directories on the host:

```bash
mkdir -p /work/lab-mem/{output,records,working}
mkdir -p /evidence/lab-mem
```

Purpose: separate output, records, and working files. Expected output: directories exist. Interpretation: never write memory output into evidence storage.

3. Record the guest kernel version:

```bash
uname -r
```

Purpose: select the correct symbol table for Volatility 3. Expected output: a kernel release string. Interpretation: record it exactly; a wrong symbol table will break analysis.

4. Confirm Volatility 3 is available on the host:

```bash
vol -v
```

Purpose: verify the tool and version. Expected output: a version string. Interpretation: record it. Errors: "command not found" means the tool is not installed.

5. Confirm the symbol table location supplied by the instructor.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire volatile data before powering down the test machine. Confirm the target host is a lab system.

## Evidence Preservation Instructions

The original evidence is the running memory of the guest. Capture it before shutdown. The acquisition module changes the guest by loading code, so record that side effect. All output goes to `/work/lab-mem/output/`. The image of record is never modified after hashing.

> [!important]+ Original evidence rule
>
> Do not run analysis tools on the image of record. Hash it, copy it, and analyze the working copy. Do not power off the guest until acquisition succeeds.

Because memory is volatile, a source hash cannot be computed before capture. The image hash protects the captured file from later change. See [[Forensic-Acquisition-Verification]].

## Step-by-Step Procedure

1. Record the guest kernel version and tool versions.
2. Load the memory acquisition module with output directed to the shared folder.
3. Confirm the image file was created and is not empty.
4. Compute a SHA-256 hash of the image.
5. Store the image read-only in evidence storage.
6. Create a working copy from the image.
7. Verify the working copy hash.
8. Run verified Volatility 3 plugins on the working copy.
9. Record each plugin command, output, and interpretation.
10. Write the collection record with all identifiers, times, tools, and hashes.

Stop if the image file is empty or the hash cannot be computed. Reacquire on a fresh guest.

## Commands and Code

Each block is followed by an explanation. Validation status: `NOT_TESTED`. All output shown is illustrative and was not produced by executing commands in this environment.

### Load the acquisition module

```bash
# Inside the guest, load LiME with output to the shared folder.
sudo insmod /path/to/lime.ko \
  "path=/media/shared/MEM-001.lime format=lime"
```

Purpose: capture physical memory to a file. Installation: LiME must be built for the running kernel. Syntax: `insmod` loads a kernel module; the quoted string passes module parameters; `path` sets the output file; `format=lime` selects the LiME format. Privileges: root is required. Expected output: no output on success; the file appears in the shared folder. Interpretation: confirm the file size is close to the guest's configured memory. Errors: "invalid module format" means the module was built for a different kernel. Limitations: loading a module changes kernel memory and may overwrite evidence; record this side effect. See `Evidence-Collection/Memory-Acquisition.md`.

### Confirm the image file

```bash
ls -lh /media/shared/MEM-001.lime
```

Purpose: check that the image exists and has a plausible size. Expected output: a file listing with a size. Interpretation: a tiny file indicates a failed capture. Limitations: size alone does not prove correctness.

### Hash the image

```bash
sha256sum /work/lab-mem/output/MEM-001.lime \
  | tee /work/lab-mem/records/MEM-001.sha256
```

Purpose: protect the captured file. Installation: GNU coreutils. Expected output: a hexadecimal hash. Interpretation: store it in the record; verify before analysis. Limitations: a hash does not prove the capture was complete.

### Create and verify a working copy

```bash
cp /work/lab-mem/output/MEM-001.lime \
   /work/lab-mem/working/MEM-001-working.lime

sha256sum /work/lab-mem/working/MEM-001-working.lime
```

Purpose: make a copy for analysis. Expected output: a hash equal to the image hash. Interpretation: only after the match should plugins run. Limitations: the working copy is disposable.

### Run a verified Volatility 3 plugin

```bash
# Enumerate processes from the working copy.
vol -f /work/lab-mem/working/MEM-001-working.lime \
    linux.pslist
```

Purpose: list processes from the memory image. Installation: Volatility 3 and matching symbol tables. Syntax: `-f` selects the image file; `linux.pslist` is a verified Volatility 3 plugin name. Privileges: none for analysis on the host. Expected output: a table of processes with process identifiers and parent identifiers. Interpretation: compare with the live `ps` output captured earlier if available. Errors: symbol table errors mean the wrong profile; plugin not found means the name is wrong. Limitations: process names can be changed; hidden processes may not appear. Never assume a Volatility 2 plugin name exists in Volatility 3.

### Run additional verified plugins

```bash
vol -f /work/lab-mem/working/MEM-001-working.lime linux.pstree
vol -f /work/lab-mem/working/MEM-001-working.lime linux.bash
vol -f /work/lab-mem/working/MEM-001-working.lime linux.malfind
vol -f /work/lab-mem/working/MEM-001-working.lime linux.ip.Addr
vol -f /work/lab-mem/working/MEM-001-working.lime linux.ip.Link
```

Purpose: gather process trees, shell history, suspicious memory regions, and network configuration. Each plugin name above is verified from official Volatility 3 documentation. Expected output: plugin-specific tables. Interpretation: `linux.bash` may show command fragments; `linux.malfind` flags regions that need further review. Limitations: `linux.bash` output is fragmentary; `linux.malfind` produces false positives. Record the exact plugin names used. See [[Volatility-Plugin-Selection]].

## Expected Output

The learner should produce:

- `output/MEM-001.lime`, the memory image.
- `records/MEM-001.sha256` and a collection record.
- `working/MEM-001-working.lime`, a verified working copy.
- Text files or terminal captures of plugin output for at least three verified plugins.
- A short report separating observation, interpretation, and assumption.

Illustrative `linux.pslist` excerpt (not real captured data):

```text
PID    PPID   COMM             OFFSET
1      0      systemd          0x00000000
2310   1      bash             0x00000000
```

The offsets and identifiers above are placeholders. Never present invented plugin output as real evidence.

## Technical Explanation

Physical memory holds data that is lost at shutdown. A memory acquisition module writes the contents of physical memory to a file. Loading the module changes the system, so the acquisition is not perfectly transparent. Record that side effect.

Volatility 3 reads the memory image through layers. It uses symbol tables to understand kernel structures. Translation layers map virtual addresses to physical offsets. Plugins then query those structures. A symbol table that does not match the guest kernel will produce errors or wrong results. See the memory forensics domain for architecture detail.

Hashing protects the captured file. Because the source cannot be hashed before capture, the hash serves a different purpose than in disk imaging: it proves the image did not change after capture. The record supplies the context.

### Extended technical notes

Physical memory is a set of addressable storage cells used by the running system. A capture tool reads those cells and writes them to a file. The result is a snapshot of physical memory at one moment. It is not a snapshot of every process's virtual address space in a clean, ordered form. Tools such as Volatility 3 rebuild that view using kernel structures, symbol tables, and translation layers.

Symbol tables describe the layout of kernel structures for a specific build. If the symbol table does not match the guest kernel, a plugin may read the wrong offsets and return wrong results. This is why the kernel version is recorded before acquisition and checked before analysis. A plugin error often means a symbol mismatch, not an evidence problem. See `Memory-Forensics/Volatility-Symbol-Tables.md`.

The LiME format includes a header and memory ranges. The tool writes only ranges that are readable. A memory image may be smaller than the configured physical memory for that reason. A plausible size is a sanity check, not proof of completeness. Record the configured memory size and the image size.

Verified plugin names in this lab come from official Volatility 3 documentation. `linux.pslist` lists processes, `linux.pstree` shows parent relationships, `linux.bash` recovers shell command fragments, `linux.malfind` flags suspicious regions, and `linux.ip.Addr` and `linux.ip.Link` report network configuration. Never assume a plugin name from an older framework version exists in Volatility 3. See `Memory-Forensics/Volatility-3.md`.

### Glossary for this lab

Physical memory is the system's random access memory. Snapshot is a state captured at one instant. Kernel module is code loaded into the kernel at runtime. Symbol table is metadata describing structure layouts. Translation layer maps virtual addresses to physical offsets. Plugin is a module that performs a specific analysis task. Process identifier is a number assigned to a process. Working copy is a duplicate used for analysis. Collector artifact is a change caused by the acquisition tool. Illustrative output is example text not produced by a real run.

### Why a source hash is unavailable

A disk can be hashed before imaging because it is stable. A running memory image cannot. By the time a hash is computed on the source, the source has changed. The image hash therefore protects the captured file from later change, not the source. The report must say this plainly. A claim that the memory image was verified against the source would be false. The correct claim is that the image was hashed after capture and re-verified before analysis.

### Common lab mistakes and how to avoid them

Mistake one: building the LiME module for the wrong kernel. `insmod` will fail with an invalid module format. Record the guest kernel version first.

Mistake two: writing the image into the guest. Output must go to the shared folder on the lab host. A file written into the guest changes the system.

Mistake three: skipping the size check. A tiny image indicates a failed capture. Compare the file size with the configured memory size and record both.

Mistake four: treating the image hash as a source hash. No stable source exists for live memory. State that the hash protects the captured file only.

Mistake five: using a symbol table that does not match the kernel. Plugins will fail or return wrong data. Record the kernel version and the symbol table used.

Mistake six: using a plugin name from an older framework. Only verified Volatility 3 names are used here. Check documentation before adding a plugin.

Mistake seven: presenting a `linux.malfind` hit as malware. It is a flag for review, not a conclusion. Offer alternatives.

Mistake eight: copying illustrative plugin output into the report. Use measured output only, and label any example clearly.

### Closing note

Memory collection differs from disk imaging in one important way: there is no stable source to hash before capture. The learner should be able to explain that the image hash protects the captured file from later change and does not prove that the capture was complete. The symbol table must match the guest kernel, and each plugin name must be verified against current documentation. When a plugin returns a surprising result, the correct response is to check the inputs and offer alternatives, not to announce a finding. That discipline separates a forensic examination from a tool demonstration. See [[Forensic-Acquisition-Verification]] for the general verification rules.

## Evidence Interpretation

Observation: `linux.pslist` lists a `bash` process. Interpretation: the process existed when memory was captured. Assumption: nothing about who used it or when it started. Observation: `linux.bash` shows a command fragment. Interpretation: the fragment may be part of a shell command. Assumption: the fragment is complete or attributable to a person. The learner must state these limits.

Observation: `linux.malfind` flags a region. Interpretation: the region has characteristics worth review. Assumption: it is malicious. Many legitimate regions are flagged. Offer alternatives.

## Alternative Explanations

- A process missing from `linux.pslist` may have exited before capture or may be hidden.
- A `linux.bash` fragment may be stale data from a previous session.
- A `linux.malfind` hit may be normal executable memory.
- A plugin error may come from a wrong symbol table, not from evidence problems.
- Loading LiME may have overwritten small amounts of evidence in memory.

State alternatives for each finding and mark uncertainty.

## Validation Procedure

1. Confirm the image file exists and has a plausible size.
2. Confirm the image hash matches the value in the record.
3. Confirm the working copy hash equals the image hash.
4. Confirm the guest kernel version matches the symbol table used.
5. Confirm every plugin name used is a verified Volatility 3 plugin.
6. Confirm the report separates observation, interpretation, and assumption.
7. Have a second learner run one plugin and compare results.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- Acquisition changes memory because a module is loaded.
- A hash cannot be computed on the live source before capture.
- Symbol tables must match the kernel exactly.
- Some plugins produce fragmentary or noisy output.
- This lab uses a synthetic guest, not a real incident.
- All output is illustrative and was not generated in this environment.


## Troubleshooting

If a volatile artifact is missing, record the collection order and the time gap. Do not infer that the artifact never existed. A permission error usually means the collector lacks the required lab privileges.

## Cleanup Instructions

1. Unload the LiME module in the guest if the instructor requires it.
2. Keep the image and records until the report is reviewed.
3. Shut down the guest only after the image is verified.
4. Discard the working copy after the report if requested.
5. Do not modify the image of record.
6. Keep the collection record with the case files.

## Review Questions

1. Why must memory be captured before shutdown?
2. Why is a source hash not available for memory acquisition?
3. What side effect does loading an acquisition module have?
4. Why must the working copy be verified before plugins run?
5. Name three verified Volatility 3 plugin names used in this lab.
6. Why is a `linux.malfind` hit not proof of malware?

## References

- [Volatility 3 documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [LiME GitHub repository](https://github.com/504ensicsLabs/LiME) — 504ensics Labs. Accessed 2026-11-27.
- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
