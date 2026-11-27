---
title: Linux Live Acquisition Lab
aliases:
  - Linux Live Response Lab
tags:
  - digital-forensics
  - evidence-collection
  - lab
  - linux
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Evidence Collection Labs
difficulty: intermediate
---

# Linux Live Acquisition Lab

> [!info]+ Key idea
>
> Live Linux state disappears at shutdown. Capture volatile data first, write all output to a working directory, and verify hashes before reporting.

## Lab Title

Linux Live Acquisition on a Disposable Virtual Machine


## Objective

The objective of this lab is to practice linux live acquisition on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner needs basic Linux command-line skills and familiarity with hashing and process concepts.

## Estimated Completion Time

90 to 120 minutes, including setup, collection, verification, and reporting.

## Learning Objectives

After completing this lab, the learner can:

1. Explain why volatile data must be collected before powering off a system.
2. Collect process, network, and system state from a running Linux system in a documented way.
3. Preserve original evidence and write all output to a separate working directory.
4. Compute and verify hashes for collected data.
5. Separate observation, interpretation, and assumption in a collection record.
6. Identify artifacts created by the collector itself.


## Prerequisites

Knowledge of volatile evidence and acquisition concepts. Read `[[Order-of-Volatility]]` before starting.

## Background Scenario

A training instructor has provided a disposable Linux virtual machine that simulates an incident. The machine is running. The learner plays the role of an examiner who must capture volatile state before the machine is shut down. The data is synthetic and contains no real personal information. The goal is not to solve a crime but to practice a repeatable live collection workflow.

This lab follows the principles in [[Live-vs-Dead-Acquisition]] and [[Order-of-Volatility]]. It uses a disposable system so that no real evidence is touched.

## Evidence Description

The evidence is the running state of the virtual machine. It includes:

- The current process list.
- Established network connections.
- The system time and timezone.
- Kernel and distribution information.
- Selected log files and shell history.

All data is synthetic. The machine is a lab asset owned by the training environment. It is not a real victim system.

## Evidence Identifiers

Use these identifiers in all records:

- Case identifier: `LAB-LINUX-20261127`.
- Virtual machine identifier: `LAB-LX-01`.
- Collection record: `LAB-LINUX-20261127-REC-001`.
- Working directory: `/work/lab-linux/`.
- Evidence storage directory: `/evidence/lab-linux/` (read-only for this lab).

Identifiers must be unique and used consistently. See [[Evidence-Identification]] and [[Evidence-Identification-CoC]].

## Authorization and Scope

This lab is performed on a disposable virtual machine owned by the training environment. The learner is authorized to run read-only collection commands on that machine. The learner is not authorized to access any other system, to install persistent software, or to modify the guest operating system beyond what the lab instructions require.

> [!warning]+ Authorization boundary
>
> Do not use these techniques on any system you do not own or have explicit written permission to examine. This lab is confined to `LAB-LX-01`.

## Required Software

- A virtualization application such as VirtualBox or VMware Workstation.
- A Linux guest operating system, preferably a current Ubuntu or Debian release.
- Standard Linux utilities: `bash`, `coreutils`, `procps`, `iproute2`, `util-linux`.
- A hashing tool such as `sha256sum` from GNU coreutils.
- Optional: a text editor for writing the collection record.

## Tool Versions

Record the exact versions observed in the lab. Illustrative baseline for this lab:

- Linux kernel: current long-term support release.
- Ubuntu or Debian: current stable release.
- `bash`: 5.x.
- `coreutils`: 9.x.
- `procps` (provides `ps`): 4.x.
- `iproute2` (provides `ss`): 6.x.
- `sha256sum`: from coreutils 9.x.

Verify versions in the guest with `uname -a` and `--version` flags. Never assume the baseline matches the actual environment.

## Lab Architecture

The lab uses an isolated host-only network. The examiner console and the target virtual machine are on the same host-only segment. No production network is connected.

```mermaid
flowchart TD
  HOST["Physical lab host"] --> VM["Disposable Linux VM LAB-LX-01"]
  HOST --> CONSOLE["Examiner console terminal"]
  CONSOLE --> SSH["SSH or direct console session"]
  SSH --> VM
  VM --> WORK["Working directory on lab host"]
  WORK --> HASH["Hash manifest and collection record"]
```

The diagram shows that the examiner reaches the target through a local console or SSH session. Output moves to a working directory on the lab host, where hashes and records are created. The target never writes to the evidence storage area.

## Dataset Source

The dataset is the live state of the disposable virtual machine supplied by the training environment. It is synthetic. No real personal data, credentials, or production logs are included. If the instructor supplies prepared files, they come from a teaching dataset created for this course.

## Dataset Licensing Information

The dataset is provided by the training environment for educational use. It is licensed for classroom and personal practice only. Do not redistribute it outside the course. The guest operating system and tools follow their own licenses; verify those licenses before copying any component. No copyrighted third-party evidence images are used.

## Setup Instructions

1. Start the virtual machine `LAB-LX-01` with the host-only network adapter.
2. Confirm that the machine is running and that a login prompt is available.
3. On the lab host, create the working and record directories:

```bash
mkdir -p /work/lab-linux/{output,logs,records}
mkdir -p /evidence/lab-linux
```

Purpose: create separate areas for output, logs, records, and evidence storage. Installation: any Linux shell. Expected output: the directories exist. Interpretation: keep evidence storage separate from working files.

4. Record the start time in UTC:

```bash
date -u +%Y-%m-%dT%H:%M:%SZ
```

Purpose: anchor the collection in UTC. Expected output: a timestamp such as `2026-11-27T10:00:00Z`. Interpretation: use this value in the collection record.

5. Verify tool versions in the guest:

```bash
uname -a
ps --version
ss -V
```

Purpose: document the environment. Expected output: version strings. Interpretation: record them exactly; do not guess.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire volatile data before powering down the test machine. Confirm the target host is a lab system.

## Evidence Preservation Instructions

The original evidence is the running virtual machine state. It must not be powered off until volatile collection is complete. All commands are read-only. All output is written to `/work/lab-linux/`, never into the guest evidence area and never into `/evidence/lab-linux/`.

> [!important]+ Original evidence rule
>
> Do not write to the guest file system during collection. Do not run repair tools. Do not change the clock. If a command produces output, redirect it to the working directory on the lab host.

Before starting, hash any static files that will be collected. Keep the original files in place and analyze copies. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

## Step-by-Step Procedure

1. Record the UTC start time and tool versions as shown in setup.
2. Capture system identity and time.
3. Capture the process list with parent identifiers.
4. Capture network connections and routing state.
5. Capture loaded kernel modules.
6. Capture selected log files and shell history by reading them.
7. Hash each output file.
8. Write the collection record with identifiers, times, tools, and hashes.
9. Verify hashes against the record.
10. Only after collection is complete, shut down the virtual machine if the instructor requires it.

Perform the steps in this order because process and network state are the most volatile. This order reflects the priority described in [[Volatile-Evidence]].

## Commands and Code

Each command block below is followed by an explanation of purpose, syntax, privileges, expected output, errors, and limitations. Validation status: `NOT_TESTED`. All output shown in this lab is illustrative and was not produced by executing commands in this environment.

### Capture system identity and time

```bash
{
  echo "collection_start_utc: $(date -u +%Y-%m-%dT%H:%M:%SZ)"
  echo "hostname: $(hostname)"
  echo "kernel: $(uname -a)"
} | tee /work/lab-linux/output/system.txt
```

Purpose: record the machine identity and the time of collection. Syntax: a brace group sends several `echo` and command outputs into `tee`, which writes to a file and the screen. Privileges: none required. Expected output: three labelled lines. Interpretation: the UTC time anchors all other observations. Errors: an empty hostname suggests a misconfigured guest. Limitations: the reported time depends on the guest clock, which may drift. Forensic relevance: record the clock source in the collection record.

### Capture processes with parent identifiers

```bash
ps -eo pid,ppid,lstart,user,comm \
  | tee /work/lab-linux/output/processes.txt
```

Purpose: list processes with parent process identifiers and start times. Options: `-e` selects all processes; `-o` chooses columns; `pid` is the process identifier; `ppid` is the parent identifier; `lstart` is the start time; `user` is the owner; `comm` is the command name. Privileges: none for basic listing; elevated rights reveal more detail. Expected output: a table of processes. Interpretation: parent identifiers allow reconstruction of a process tree. Errors: an empty list indicates a problem with `procps`. Limitations: start times depend on the guest clock and process names can be changed by a process. See [[Process-Trees]].

### Capture network connections

```bash
ss -tunap | tee /work/lab-linux/output/network.txt
```

Purpose: list TCP and UDP sockets with owning processes. Options: `-t` TCP, `-u` UDP, `-n` numeric addresses, `-a` all sockets, `-p` process information. Privileges: elevated rights are needed to see all process owners. Expected output: a table of sockets with local and remote addresses and process names. Interpretation: correlate sockets with the process list. Errors: "command not found" means `iproute2` is missing. Limitations: the snapshot shows state at command time only. See [[Network-Connection-Analysis]].

### Capture kernel modules

```bash
lsmod | tee /work/lab-linux/output/modules.txt
```

Purpose: record loaded kernel modules. Privileges: none required. Expected output: a module table. Interpretation: compare with a known baseline if available. Limitations: module names alone do not prove malicious behavior.

### Read a selected log file

```bash
sudo tail -n 100 /var/log/auth.log \
  > /work/lab-linux/output/auth-tail.txt 2>/work/lab-linux/logs/auth.err
```

Purpose: copy recent authentication log lines to the working directory. Privileges: elevated rights are usually needed. Expected output: a file with the last 100 lines and an error log. Interpretation: read the copy, not the original file. Limitations: `tail` captures only the end of the log; record that the rest was not collected. See [[Linux-System-Logs]].

### Hash the collected output

```bash
cd /work/lab-linux/output
sha256sum * > /work/lab-linux/records/hashes.sha256
```

Purpose: record integrity for every collected file. Expected output: a manifest of hashes and file names. Interpretation: store the manifest outside the output directory. Limitations: the manifest does not prove that collection was complete.

### Verify the hashes

```bash
sha256sum -c /work/lab-linux/records/hashes.sha256
```

Purpose: confirm files have not changed. Expected output: `OK` for each file. Interpretation: a failure means the file changed and must be investigated. Limitations: verification protects the working files, not the guest.

## Expected Output

The learner should produce:

- A directory `/work/lab-linux/output/` with `system.txt`, `processes.txt`, `network.txt`, `modules.txt`, and `auth-tail.txt`.
- A log directory with any error output.
- A records directory with `hashes.sha256` and a written collection record.
- A short report that separates observation, interpretation, and assumption.

Illustrative output excerpt for the process file (not real captured data):

```text
PID    PPID   START                  USER    COMMAND
1204   1      Thu Nov 27 09:58:12 2026 root    systemd
2310   1204   Thu Nov 27 09:59:03 2026 labuser bash
```

The times above are illustrative. Do not treat them as real evidence. The learner must record the actual output from the lab environment.

## Technical Explanation

Live acquisition captures state that disappears at shutdown. The process list comes from the `/proc` pseudo-file system, which the kernel exposes as a view of current processes. The `ps` command reads that view. Network sockets also come from kernel state. The `ss` command reads socket information and resolves owning processes where privileges allow.

Because the system is running, the data changes during collection. Each command gives a snapshot at a slightly different moment. The order of commands matters. The learner records times so later analysis can place each snapshot in sequence. See [[Volatile-Evidence]].

Hashing provides integrity for the collected files. A hash does not prove the guest was in a particular state; it proves the output file did not change after hashing. The collection record supplies the context that a hash cannot.

### Extended technical notes

The `/proc` file system is not stored on disk. The kernel builds it when a process reads it. That is why `ps` shows the current process set and why a second run of the same command may differ. The process start time reported by `ps` comes from the kernel's clock. If the guest clock is wrong, every start time is wrong by the same offset. Record the offset from a UTC query rather than assuming it is zero.

Network socket state from `ss` also comes from the kernel. A socket may disappear between the time `ps` runs and the time `ss` runs. This is not an error; it is the nature of live collection. The collection record should list the commands in order so a reviewer knows which snapshot came first. Two snapshots that disagree are a legitimate observation, not something to smooth over.

Authentication logs on a Linux system are usually text files under `/var/log/`. They rotate, which means older entries may be in a compressed file with a numeric suffix. This lab reads only the tail of one file. In a real case, record the rotation scheme and collect the rotated files as separate items with their own identifiers. See `Log-Analysis/` for rotation and retention detail.

### Glossary for this lab

Process identifier (PID) is a number the kernel assigns to a process. Parent process identifier (PPID) identifies the process that started it. Snap time is a single observation at one instant. UTC is Coordinated Universal Time, the reference time zone used for all records. A working directory is a case-specific folder where output is written. A collector artifact is a file or log entry created by the examination rather than the incident. Illustrative output is example text that was not produced by a real run. Validation status `NOT_TESTED` means the commands were not executed in this environment.

### Why the output is labelled illustrative

Every command block in this lab is marked `NOT_TESTED`, and the example output is labelled illustrative. This is an honesty rule. The learner must not copy an illustrative value into a real collection record. A real record contains only measured values. When the learner runs the commands in the lab environment, the resulting values replace the examples. If a command fails, the failure itself is recorded rather than hidden by using an example value.

### Common lab mistakes and how to avoid them

Mistake one: writing output into the guest instead of the lab host. This changes the system under examination. Always redirect to `/work/lab-linux/` and verify the path before pressing enter.

Mistake two: forgetting the UTC anchor. Without it, later timestamps cannot be placed in a timeline. Run the date command first and keep its output in the system file.

Mistake three: assuming `tail` collected the whole log. It collected only the last hundred lines. State that limit in the record so nobody assumes the log was fully preserved.

Mistake four: treating illustrative output as real. The example text in this lab was not produced by a command. Replace it with measured output and label any remaining example clearly.

Mistake five: skipping hash verification. A file that has not been verified may have changed between collection and analysis. Run `sha256sum -c` before analysis and again after.

Mistake six: confusing the collector's SSH session with suspect activity. The management connection belongs to the examiner. Record the channel so it can be excluded.

Mistake seven: powering off the guest before collection is verified. Shutdown destroys volatile state. Wait until output and hashes are confirmed.

Mistake eight: writing conclusions without alternatives. Every observation has more than one possible explanation. List at least two before finalising the report.

## Evidence Interpretation

Interpretation must be cautious. Observation: the process list contains a process named `bash` with a start time shortly after boot. Interpretation: the process may belong to a lab user who logged in. Assumption: nothing about who controlled the keyboard. The learner must not claim that a person acted at a given time based only on a process start time. Clock drift and timezone settings affect every timestamp.

Observation: a socket is established to an address. Interpretation: the guest communicated with that address. Assumption: the communication was benign or malicious cannot be decided from the socket alone. Correlate with logs and network evidence. The `Forensics-Fundamentals/` domain explains the discipline of separating interpretation from assumption.

## Alternative Explanations

- A process that looks unusual may be a normal system service or a lab tool.
- A network connection may belong to the examiner's SSH session, not an adversary.
- A missing log line may result from `tail` reading only the end of the file.
- A timestamp that seems wrong may reflect an unsynchronized guest clock.
- An empty module list may be normal for a minimal kernel.

The learner must list alternatives for each finding and state uncertainty explicitly.

## Validation Procedure

1. Confirm that every output file exists in the working directory.
2. Confirm that `sha256sum -c` reports `OK` for every file.
3. Confirm that the collection record contains a UTC start time, tool versions, identifiers, and hash values.
4. Confirm that no command wrote into the guest or the evidence storage directory.
5. Have a second learner repeat one command and compare results. Differences are expected because state changes; record them.
6. Confirm that the report separates observation, interpretation, and assumption.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- The guest clock may be unsynchronized, so timestamps are approximate.
- `ps` and `ss` give snapshots, not continuous records.
- `tail` collects only part of a log.
- Process names can be changed by a running process.
- No memory image is captured in this lab; see the memory collection lab.
- All output is illustrative and was not generated in this environment.


## Troubleshooting

If a volatile artifact is missing, record the collection order and the time gap. Do not infer that the artifact never existed. A permission error usually means the collector lacks the required lab privileges.

## Cleanup Instructions

1. Verify that all output and records are copied to the lab host.
2. Shut down the virtual machine through the virtualization application.
3. Do not delete the working directory until the report is reviewed.
4. Remove any temporary SSH sessions.
5. Return the virtual machine to its original snapshot if the instructor requires it.
6. Keep the collection record with the case files.

Do not modify the original virtual machine disk in place. Use a snapshot or a fresh copy for any repeat attempt.

## Review Questions

1. Why must volatile data be collected before powering off a system?
2. What is the difference between the guest state and the output files in the working directory?
3. Why is a hash of an output file not proof that the guest was in a particular state?
4. Name two artifacts that the collection process itself creates.
5. How would an unsynchronized clock affect the process start times?
6. Why are alternatives required for every interpretation?

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [ps(1) manual page](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project. Accessed 2026-11-27.
- [ss(8) manual page](https://man7.org/linux/man-pages/man8/ss.8.html) — Linux man-pages project. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
