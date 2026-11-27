---
title: Memory Tool Comparison Lab
aliases:
  - Memory Tool Comparison Lab
tags:
  - digital-forensics
  - forensics-tools
  - memory-forensics
  - comparison
  - lab
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Module 10 Forensics Tools
difficulty: advanced
---

# Memory Tool Comparison Lab

> [!info]+ Key idea
>
> Memory forensic tools differ in acquisition method, symbol handling, and plugin coverage. In this lab you acquire a memory image from a disposable virtual machine, analyse it with two approaches, and document where the tools agree, where they differ, and what neither tool can prove.

## Lab Title

Memory Tool Comparison Lab: comparing Volatility 3 with a second memory analysis approach on one authorised memory image.


## Objective

The objective of this lab is to practice memory tool comparison on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Advanced. You should understand virtual memory, process address spaces, and the Volatility 3 layer model before starting. See [[Volatility-Architecture]] and [[Volatility-Layer-Architecture]].

## Estimated Completion Time

240 to 300 minutes. The time covers virtual machine preparation, acquisition, two analysis passes, comparison, and a written limitation statement.

## Learning Objectives

After finishing this lab you can:

1. Acquire a memory image from a disposable virtual machine with a documented tool.
2. Verify the image hash and record acquisition details.
3. Run equivalent process enumeration tasks with two tools.
4. Compare plugin output and explain differences.
5. Identify symbol-table or profile dependencies.
6. Separate observation from interpretation in memory findings.
7. State limits of memory analysis for attribution and timing.


## Prerequisites

Familiarity with the underlying forensic domain. Read the related domain and tool notes before starting.

## Background Scenario

A training coordinator provides a disposable Windows or Linux virtual machine with synthetic processes running. Your task is to acquire its memory, then enumerate processes with Volatility 3 and with a second approach such as MemProcFS or a built-in operating system view captured before acquisition. You compare the outputs and report differences.

The case is fictional. All processes and data are generated in the laboratory. You have permission to acquire memory from this virtual machine only.

> [!warning]+ Ethical boundary
>
> Never acquire memory from a system you do not own or are not authorised to examine. Memory images can contain credentials. Store the image in an access-controlled directory and do not copy it to personal storage.

## Evidence Description

The evidence is a memory image of a disposable virtual machine. It contains:

- A small set of known processes started by the coordinator.
- A network connection to a laboratory-only address.
- A command shell with a synthetic command executed.
- Normal operating system processes.

You also receive a pre-acquisition process list captured by the guest operating system. That list is a comparison reference, not ground truth. It can be incomplete or changed by the observer.

## Evidence Identifiers

| Identifier | Value or rule | Purpose |
|---|---|---|
| Case number | `LAB-TOOL-02` | Labels all outputs |
| Evidence item | `MEM-001` | Memory image |
| Virtual machine | `lab-vm-01` | Source system |
| Image file | `lab-memory.raw` or `lab-memory.mem` | Working evidence |
| Image hash | SHA-256 recorded at acquisition | Verifies the copy |
| Acquisition tool | Name and version | Must be recorded |
| Acquisition time | UTC with offset | Must be recorded |
| Examiner | Your laboratory alias | Appears in notes |

## Authorization and Scope

You are authorised to acquire memory from `lab-vm-01` and to analyse that image on the laboratory host. You are not authorised to acquire memory from the host itself, from other virtual machines, or from any network system. Credentials found in the image are laboratory credentials and must not be used outside the lab.

## Required Software

- Volatility 3 with symbol tables for the guest operating system.
- A second memory analysis approach, for example MemProcFS, or a guest process list captured before acquisition.
- An acquisition tool appropriate to the virtual machine, such as a hypervisor memory snapshot feature or a documented agent.
- A hashing utility.
- An isolated analysis host with free space at least twice the image size.

## Tool Versions

| Tool | Version field | Where to find it |
|---|---|---|
| Volatility 3 | `vol -v` or package version | Command line |
| Second tool | Application version | Help or About |
| Symbol tables | Bundle date or commit | Symbol directory |
| Acquisition tool | Version reported by tool | Command line or UI |
| Guest OS | Build and kernel version | Guest system information |

Record symbol bundle details. A symbol mismatch is a common cause of plugin failure. See [[Volatility-Symbol-Tables]].

## Lab Architecture

```mermaid
flowchart TD
  A["Disposable virtual machine"] --> B["Pre acquisition process list"]
  A --> C["Memory acquisition"]
  C --> D["Memory image"]
  D --> E["Hash verification"]
  E --> F["Volatility 3 plugins"]
  E --> G["Second analysis tool"]
  B --> H["Comparison table"]
  F --> H
  G --> H
  H --> I["Findings and limitations"]
```

The pre-acquisition list, Volatility 3, and the second tool are three views. Agreement strengthens an observation. Disagreement must be explained, not hidden.

## Dataset Source

The primary dataset is created within this lab by acquiring memory from the provided disposable virtual machine. The content is synthetic and generated by the training programme. No third-party dataset is required.

If a public memory sample is substituted, record its exact source URL, file name, and download date here. Public memory samples are available from the Volatility Foundation sample repository, but each sample has its own terms. Verify them before use.

## Dataset Licensing Information

The self-generated memory image contains only synthetic laboratory data. It carries no third-party licence obligations. You may analyse it in the lab and describe it in a report. Do not publish the raw image because it may contain generated credentials and configuration data.

For any public sample, record the licence statement on the source page and any attribution requirement. A repository being public does not mean its data can be redistributed. If the terms are unclear, do not use the sample.

## Setup Instructions

1. Start the disposable virtual machine and confirm the synthetic processes are running.
2. Capture the guest process list before acquisition.

```powershell
Get-Process | Select-Object Id,ProcessName,StartTime | Export-Csv C:\lab\guest-processes.csv -NoTypeInformation
```

3. Acquire memory using the tool approved for the hypervisor. Do not improvise an unauthorised method.
4. Transfer the image to the analysis host through the approved channel.
5. Create case directories.

```bash
mkdir -p /case/lab02/output/vol3 /case/lab02/output/second /case/lab02/notes
```

6. Confirm Volatility 3 can see the image and locate symbol tables.

```bash
vol -f /case/lab02/evidence/lab-memory.raw windows.info
```

Expected output includes operating system and kernel information. If symbols are missing, fix that before continuing.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Run tools against working copies only. Record the installed tool version before analysis.

## Evidence Preservation Instructions

Hash the image immediately after acquisition and again before analysis.

```bash
sha256sum /case/lab02/evidence/lab-memory.raw
```

Record the value with acquisition time and tool version. Store the image in an access-controlled directory. All analysis commands read the image and write to output directories. Never point a plugin at the original copy in a shared location.

Memory images can contain secrets. Do not paste raw strings into shared documents. Quote only the minimum needed to support a finding.

## Step-by-Step Procedure

1. Record the image hash and acquisition details.
2. Run `windows.info` to confirm OS identification.
3. Run `windows.pslist` and save output.
4. Run `windows.pstree` and save output.
5. If the guest is Linux, use `linux.pslist` and `linux.pstree` instead. Verified plugin names include `linux.pslist`, `linux.pstree`, `linux.bash`, `linux.malfind`, `linux.ip.Addr`, and `linux.ip.Link`.
6. Run the equivalent enumeration in the second tool.
7. Compare process names, process IDs, parent IDs, and start times.
8. Investigate one difference. Was the process short-lived, hidden, or filtered by one tool?
9. Compare with the pre-acquisition guest list.
10. Write a finding that separates observations from interpretations.
11. Write a limitation statement covering symbol dependency and volatile state.

## Commands and Code

Process enumeration with Volatility 3. Validation status: NOT_TESTED; plugin names are verified from official documentation but commands were not executed here.

```bash
vol -f /case/lab02/evidence/lab-memory.raw windows.pslist \
  > /case/lab02/output/vol3/pslist.txt
vol -f /case/lab02/evidence/lab-memory.raw windows.pstree \
  > /case/lab02/output/vol3/pstree.txt
```

`windows.pslist` lists processes from memory structures. `windows.pstree` shows parent-child relationships. Save each to a file so that the exact output can be archived.

Linux equivalents use the `linux.` namespace.

```bash
vol -f /case/lab02/evidence/lab-memory.raw linux.pslist > /case/lab02/output/vol3/linux-pslist.txt
vol -f /case/lab02/evidence/lab-memory.raw linux.bash > /case/lab02/output/vol3/linux-bash.txt
```

`linux.bash` reads shell history artefacts from memory where present. Do not assume it will produce output.

A small comparison script:

```python
# NOT_TESTED: adapt column names to your tool output.
import csv

with open("/case/lab02/notes/guest-processes.csv", newline="") as handle:
    guest = {row["Id"] for row in csv.DictReader(handle)}

print("Guest process IDs captured:", len(guest))
print("Compare manually with Volatility PID column.")
```

The script reads the pre-acquisition list and prints a count. It does not decide which tool is correct. Manual comparison is required because field names differ.

## Expected Output

Illustrative expected observations, not fabricated output:

- `windows.info` reports an operating system and kernel.
- `windows.pslist` shows multiple processes with PIDs and parent PIDs.
- `windows.pstree` shows a tree rooted at a system process.
- The second tool shows a similar set, with possible differences in short-lived processes.
- The guest process list may contain processes not present in memory and vice versa.

Exact process names, PIDs, and times depend on the virtual machine. Do not invent them.

## Technical Explanation

Volatility 3 uses memory layers, symbol tables, translation layers, and plugins. A plugin reads structures from a layer using offsets from a symbol table. If symbols do not match the kernel, fields are read from wrong offsets and output is unreliable. This is why `windows.info` comes first.

The Sleuth Kit is unrelated here; memory tools operate on address spaces, not file systems. MemProcFS and similar tools may present memory as a virtual file system, which makes browsing easier but adds another interpretive layer. A guest process list captured before acquisition uses a different mechanism and reflects the state at a different moment.

A process present in one view but not another may be short-lived, hidden by rootkit techniques, or simply missed because of timing. Timing differences are expected: the guest list was captured before acquisition, while the memory image reflects a later instant. See [[Process-Enumeration]] and [[Process-Trees]].

## Evidence Interpretation

Observation: Volatility 3 and the second tool both report a known synthetic process with the same PID and parent PID. This supports the statement that the process was present in the captured memory.

Interpretation: the process was running at acquisition time. This is supported by two independent memory views and the pre-acquisition list.

Unsupported conclusion: who started the process or whether it performed a specific malicious action. That needs command-line, network, or disk evidence. See [[Command-History-Artifacts]].

If one tool omits a process, record the omission as an observation. Do not call it hiding without evidence.

## Alternative Explanations

- A missing process exited between the guest list and acquisition.
- A symbol mismatch caused a plugin to miss a structure.
- A tool filters system or idle processes by design.
- A process ID may be reused, so PID comparison alone is weak.
- The guest process list may have been incomplete at capture time.

State these alternatives and identify which evidence would distinguish them.

## Validation Procedure

1. Confirm the image hash before and after analysis.
2. Confirm symbol tables match the reported OS build.
3. Re-run `windows.pslist` and compare output hashes.
4. Verify three processes against the guest list and the second tool.
5. Check that at least one parent-child relationship agrees.
6. Record all commands, versions, and symbol bundle details.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

Volatility 3 limitations:

- Requires correct symbol tables.
- Plugin names and namespaces must match the guest OS.
- Output reflects one instant, not a duration.
- Kernel-level manipulation can affect structures that plugins read.

Second-tool limitations:

- Different presentation can hide raw fields.
- Its own parsing assumptions may differ.
- A virtual file system view adds interpretation.

Shared limitations:

- Memory images contain secrets and require careful handling.
- Neither tool proves human attribution.
- Acquisition itself can perturb a live system.
- Swap, paging, and encryption limit what memory contains.


## Troubleshooting

If a command fails, confirm the installed version and its help output. A tool that outputs no records may need a different input format. Never treat an empty result as a negative finding without a second method.

## Cleanup Instructions

1. Close analysis tools and save all output files.
2. Verify the image hash again.
3. Store the image in the access-controlled location.
4. Delete any temporary extracted credentials from scratch directories.
5. Archive notes, commands, versions, and output hashes.
6. Shut down the disposable virtual machine if the lab requires it.

### Explaining disagreement between memory tools

Memory tools often disagree. This section gives a method for explaining disagreement without guessing.

First, confirm that both tools read the same image and that the image hash is stable. A different image, even by one byte, changes the analysis. Confirm that symbol tables match the operating system build reported by `windows.info` or the Linux equivalent. A symbol mismatch is the most common technical cause of missing or wrong fields.

Second, separate timing from detection. The pre-acquisition guest list was captured before the memory image. A process that exited between the two events appears in one view and not the other. A process that started after the list was captured appears only in memory. This is a timing difference, not a hiding technique. Record the capture times.

| Disagreement | Test | Plausible explanation |
|---|---|---|
| Process in guest list only | Check exit between captures | Short-lived process |
| Process in Volatility only | Check start time | Started after guest list |
| Process in second tool only | Check tools' filtering rules | Different selection criteria |
| Parent PID differs | Compare process GUID and offsets | PID reuse or symbol issue |
| Plugin error | Verify symbol bundle | Wrong kernel symbols |

Third, check plugin semantics. Some plugins enumerate from linked lists, others scan for signatures. A list-based plugin can miss an unlinked process; a scanning plugin can produce false candidates. Know which method each tool uses before calling a result a Detection. See [[Process-Enumeration]] and [[Process-Trees]].

Fourth, treat credentials carefully. A memory image may contain generated passwords or tokens. Do not quote them in the report. If a finding needs to mention a credential artefact, describe its type and location without reproducing the secret. Store the image in an access-controlled location.

Fifth, write the limitation statement. It should cover symbol dependency, the single instant captured, the effect of acquisition on a live system, and the absence of human attribution. It should also say that the pre-acquisition list is a comparison reference and not ground truth. A tool that agrees with the guest list is not automatically correct.

### Optional extension

Run a second plugin that targets command history, such as `linux.bash` on a Linux guest, or a process-time plugin on Windows. Compare the command line recorded in memory with the process creation event from [[Sysmon-Tool]] if available. Agreement across memory and log evidence is stronger than agreement between two views of the same memory image. Record that difference in evidence source.

### Symbols, offsets, and false confidence

A Volatility plugin that produces clean output can still be wrong. If symbols do not match the kernel, fields are read from incorrect offsets. The result may look plausible: process names and IDs can still appear. This is more dangerous than an obvious error because it invites confidence.

The first control is `windows.info` or the Linux equivalent. Compare the reported build with the guest system information recorded before acquisition. If they differ, stop and obtain matching symbols. A mismatch is a technical failure, not a finding about the system. See [[Volatility-Profiles-and-Symbols]].

The second control is cross-plugin agreement. `windows.pslist` reads process structures; `windows.pstree` derives parent-child relationships from those structures. Agreement between them is expected because they share data. It is weaker than agreement with a memory view from a different tool family or with a pre-acquisition OS list.

| Control | What it detects | What it does not detect |
|---|---|---|
| OS build comparison | Wrong symbol set | Subtle structure changes |
| Plugin re-run | Non-deterministic output | Systematic wrong offsets |
| Second tool | Tool-specific assumptions | Shared acquisition gaps |
| Guest list | Timing differences | Hidden processes |
| Hash check | Changed image | Wrong acquisition |

A third control is understanding tool method. List-based enumeration can miss unlinked processes. Scanning can create false candidates. Neither is universally better. Report which method a tool uses when explaining a difference.

### Handling credentials safely

Memory images often contain generated credentials. A report should not quote them. Describe the artefact type and location instead. If a finding depends on the existence of a credential, state that a credential artefact was observed without reproducing the value. Store the image in an access-controlled folder and delete scratch extracts after analysis.

### Limitation wording

Use precise wording. Say "the image was acquired at 09:15 UTC from a disposable virtual machine". Do not say "the system had no other processes". Say "both tools reported the same process set for the supplied image". Do not say "the process was benign". The first pair describes evidence; the second pair overstates it. See [[Memory-Forensic-Limitations]].

## Review Questions

1. Why is `windows.info` run before process enumeration?
2. What happens if symbol tables do not match the kernel?
3. Why can two memory tools report different process sets?
4. Which observation supports that a process was present at acquisition?
5. Why does a PID alone not prove process identity over time?
6. What is the difference between a memory observation and an attribution conclusion?
7. Name two limitations that apply to both tools.
8. How does recording the acquisition time help interpretation?

## References

- [Volatility 3 Documentation](https://volatility3.readthedocs.io/en/latest/) — Volatility Foundation. Accessed 2026-11-27.
- [Volatility GitHub Repository](https://github.com/volatilityfoundation/volatility3) — Volatility Foundation. Accessed 2026-11-27.
- [MemProcFS Project](https://github.com/ufrisk/MemProcFS) — Ulf Frisk. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [DFRWS](https://dfrws.org/) — Digital Forensics Research Workshop. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
