---
title: Windows Live Acquisition Lab
aliases:
  - Windows Live Response Lab
tags:
  - digital-forensics
  - evidence-collection
  - lab
  - windows
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Evidence Collection Labs
difficulty: intermediate
---

# Windows Live Acquisition Lab

> [!info]+ Key idea
>
> Live Windows state disappears at shutdown. Capture volatile data first, write all output to a working directory, and verify hashes before reporting.

## Lab Title

Windows Live Acquisition on a Disposable Virtual Machine


## Objective

The objective of this lab is to practice windows live acquisition on a prepared evidence set. The learner applies the documented procedure, records each step, and explains what the result supports. Completion requires the expected evidence artifacts and a written statement of limitations.

## Difficulty

Intermediate. The learner needs basic PowerShell skills and familiarity with processes, network connections, and hashing.

## Estimated Completion Time

90 to 120 minutes, including setup, collection, verification, and reporting.

## Learning Objectives

After completing this lab, the learner can:

1. Explain why live Windows state must be captured before shutdown.
2. Collect process, network, and log data with PowerShell in a documented way.
3. Keep original evidence unchanged and write all output to a working directory.
4. Compute and verify hashes for collected data.
5. Identify artifacts created by the collection process.
6. Write a record that separates observation, interpretation, and assumption.


## Prerequisites

Knowledge of volatile evidence and acquisition concepts. Read `[[Order-of-Volatility]]` before starting.

## Background Scenario

A training instructor has provided a disposable Windows virtual machine that simulates an incident. The machine is running. The learner acts as an examiner who must capture volatile state before shutdown. All data is synthetic and contains no real personal information. The goal is to practice a repeatable live collection workflow, not to solve a real case.

This lab applies [[Live-vs-Dead-Acquisition]] and [[Order-of-Volatility]] in a Windows environment. The system is disposable, so no real evidence is touched.

## Evidence Description

The evidence is the running state of the virtual machine:

- Current processes and their start times.
- Established network connections and owning processes.
- System time and timezone.
- Selected Windows Event Log entries.
- A selected preset shell history or transcript file, if supplied by the instructor.

All evidence is synthetic. The machine is a lab asset owned by the training environment.

## Evidence Identifiers

Use these identifiers consistently:

- Case identifier: `LAB-WIN-20261127`.
- Virtual machine identifier: `LAB-WN-01`.
- Collection record: `LAB-WIN-20261127-REC-001`.
- Working directory: `C:\work\lab-win\`.
- Evidence storage: `C:\evidence\lab-win\` (read-only for this lab).

See [[Evidence-Identification]] for identifier practice.

## Authorization and Scope

This lab is performed on a disposable virtual machine owned by the training environment. The learner is authorized to run read-only collection commands on that machine. The learner is not authorized to examine any other host, to install persistent software, or to change system settings beyond what the instructions require.

> [!warning]+ Authorization boundary
>
> Use these techniques only on systems you own or have explicit written permission to examine. This lab is confined to `LAB-WN-01`.

## Required Software

- A virtualization application such as VirtualBox or VMware Workstation.
- A Windows guest operating system, preferably a current Windows 11 or Windows Server release.
- PowerShell 5.1 or later, included with Windows.
- Optional: Sysinternals tools supplied by the instructor for comparison.
- A hashing utility such as `Get-FileHash`, included with PowerShell.

## Tool Versions

Record the exact versions in the lab. Illustrative baseline:

- Windows 11 or Server, current release.
- PowerShell 5.1 or 7.x.
- `Get-FileHash` from the installed PowerShell version.
- `Get-Process`, `Get-NetTCPConnection`, and `Get-WinEvent` from the installed operating system.

Verify with `$PSVersionTable` and `(Get-Command Get-FileHash).Version`. Do not assume the baseline matches the environment.

## Lab Architecture

The lab uses an isolated host-only network. The examiner console is on the lab host and connects to the guest through the virtualization console or PowerShell remoting. Output moves to a working directory on the lab host.

```mermaid
flowchart TD
  HOST["Physical lab host"] --> VM["Disposable Windows VM LAB-WN-01"]
  HOST --> PS["Examiner PowerShell console"]
  PS --> CONNECT["Console or PowerShell remoting session"]
  CONNECT --> VM
  VM --> WORK["Working directory C:\work\lab-win"]
  WORK --> RECORD["Hash manifest and collection record"]
```

The diagram shows that the examiner reaches the target locally. All output goes to the working directory, where hashes and records are created. The guest does not write to the evidence storage area.

## Dataset Source

The dataset is the live state of the disposable virtual machine supplied by the training environment. It is synthetic. If the instructor supplies prepared event logs or scripts, they are teaching materials created for this course. No real user data or production logs are used.

## Dataset Licensing Information

The dataset is provided for educational use in this course. Do not redistribute it outside the course. Windows and any third-party tools follow their own licenses; verify those before copying components. No copyrighted evidence images are used.

## Setup Instructions

1. Start the virtual machine `LAB-WN-01` with the host-only network adapter.
2. Log in with the lab account supplied by the instructor.
3. On the lab host, create the working and record directories:

```powershell
New-Item -ItemType Directory -Force -Path C:\work\lab-win\output,
  C:\work\lab-win\records, C:\evidence\lab-win
```

Purpose: create separate output, records, and evidence directories. Syntax: `New-Item -ItemType Directory` creates folders; `-Force` avoids errors if they exist. Expected output: directory objects. Interpretation: keep evidence storage separate from working files.

4. Record the UTC start time:

```powershell
Get-Date -Format o
```

Purpose: capture an ISO 8601 timestamp. Expected output: a value such as `2026-11-27T10:00:00.0000000+00:00`. Interpretation: record the offset so times can be converted to UTC.

5. Verify PowerShell version:

```powershell
$PSVersionTable.PSVersion
```

Purpose: document the tool version. Expected output: a version number. Interpretation: record it exactly.


## Safety Requirements

Use the isolated lab network and the supplied synthetic evidence. Do not connect the lab to a production network. Do not run commands on the host or on a device that contains private data. Keep the original evidence read-only and analyze only the verified working copy. Replace placeholder paths, hashes and versions with values observed in your lab. Acquire volatile data before powering down the test machine. Confirm the target host is a lab system.

## Evidence Preservation Instructions

The original evidence is the running virtual machine state. It must not be powered off until volatile collection is complete. All commands are read-only. Output is written to `C:\work\lab-win\`, never into the guest evidence area and never into `C:\evidence\lab-win\`.

> [!important]+ Original evidence rule
>
> Do not write files into the guest system directories during collection. Do not clear logs. Do not change the clock. Redirect all output to the working directory on the lab host.

Hash any static files that are collected. Keep original files in place and analyze copies. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

## Step-by-Step Procedure

1. Record UTC start time and PowerShell version.
2. Capture system identity and time.
3. Capture the process list with start times.
4. Capture established network connections.
5. Capture selected Windows Event Log entries.
6. Capture a selected shell history or transcript file by reading it.
7. Hash each output file with `Get-FileHash`.
8. Write the collection record.
9. Verify hashes against the record.
10. Shut down the guest only after collection is complete.

Order matters. Process and network state are the most volatile, so capture them first. See [[Volatile-Evidence]].

## Commands and Code

Each block is followed by an explanation of purpose, syntax, privileges, expected output, errors, and limitations. Validation status: `NOT_TESTED`. All output shown is illustrative and was not produced by executing commands in this environment.

### Capture system identity and time

```powershell
@(
  "collection_start_utc: $((Get-Date).ToUniversalTime().ToString('o'))"
  "hostname: $env:COMPUTERNAME"
  "os: $((Get-CimInstance Win32_OperatingSystem).Caption)"
) | Tee-Object -FilePath C:\work\lab-win\output\system.txt
```

Purpose: record machine identity and UTC time. Syntax: an array of strings is piped to `Tee-Object`, which writes to a file and the screen. Privileges: none required for basic queries. Expected output: three labelled lines. Interpretation: the UTC time anchors other observations. Errors: a CIM query failure suggests permissions or service problems. Limitations: the reported time depends on the guest clock. Forensic relevance: record the clock source.

### Capture processes

```powershell
Get-Process |
  Select-Object Id, ProcessName, StartTime, Path |
  Export-Csv -Path C:\work\lab-win\output\processes.csv -NoTypeInformation
```

Purpose: record processes with start times and paths. Syntax: `Get-Process` reads current processes; `Select-Object` chooses columns; `Export-Csv` writes a CSV file. Privileges: elevated rights reveal more paths. Expected output: a CSV file. Interpretation: start times depend on the guest clock; paths may be empty for protected processes. Errors: access denied on some processes is normal. Limitations: a snapshot only. See [[Process-Trees]].

### Capture established connections

```powershell
Get-NetTCPConnection -State Established |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, OwningProcess |
  Export-Csv -Path C:\work\lab-win\output\network.csv -NoTypeInformation
```

Purpose: record established TCP connections. Options: `-State Established` filters connections. Privileges: elevated rights help resolve owning processes. Expected output: a CSV table. Interpretation: compare `OwningProcess` with the process list. Errors: an empty result may mean no connections or a filter problem. Limitations: UDP connections require `Get-NetUDPEndpoint`. See [[Network-Connection-Analysis]].

### Capture selected event log entries

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; StartTime=(Get-Date).AddHours(-1)} |
  Select-Object TimeCreated, Id, ProviderName, Message |
  Export-Csv -Path C:\work\lab-win\output\security-events.csv -NoTypeInformation
```

Purpose: copy recent Security log entries to the working directory. Syntax: `FilterHashtable` selects a log and a time window. Privileges: reading the Security log usually needs elevated rights. Expected output: a CSV of events. Interpretation: read the copy, not the live log. Errors: "no events found" may mean the log is empty or access was denied. Limitations: the one-hour window excludes older events; record the window. See [[Windows-Event-Logs]].

### Hash collected files

```powershell
Get-ChildItem C:\work\lab-win\output -File |
  Get-FileHash -Algorithm SHA256 |
  Export-Csv -Path C:\work\lab-win\records\hashes.csv -NoTypeInformation
```

Purpose: record integrity for each output file. Syntax: `Get-ChildItem` lists files; `Get-FileHash` computes SHA-256 values; `Export-Csv` writes the manifest. Expected output: a CSV with paths and hashes. Interpretation: store the manifest outside the output directory. Limitations: the manifest does not prove collection completeness.

### Verify hashes

```powershell
Import-Csv C:\work\lab-win\records\hashes.csv |
  ForEach-Object {
    $current = (Get-FileHash -Algorithm SHA256 $_.Path).Hash
    [pscustomobject]@{
      Path = $_.Path
      Match = ($current -eq $_.Hash)
    }
  }
```

Purpose: recheck each file against the manifest. Expected output: a table with `Match` values. Interpretation: any `False` requires investigation. Limitations: this protects working files, not the guest.

## Expected Output

The learner should produce:

- `output\system.txt`, `processes.csv`, `network.csv`, and `security-events.csv`.
- `records\hashes.csv` and a written collection record.
- A short report separating observation, interpretation, and assumption.

Illustrative process CSV excerpt (not real captured data):

```text
"Id","ProcessName","StartTime","Path"
"4","System","11/27/2026 9:58:12 AM",""
"2310","powershell","11/27/2026 9:59:03 AM","C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe"
```

The values above are illustrative. Use actual lab output in a real record.

## Technical Explanation

Windows exposes process and network state through system APIs that PowerShell cmdlets query. `Get-Process` reads process objects. `Get-NetTCPConnection` reads network stack state. `Get-WinEvent` reads the Windows Event Log service. Each command produces a snapshot at its execution time.

Because the system is live, data changes during collection. The order of commands matters. Recording UTC times allows later analysis to place each snapshot in sequence. Hashing protects the output files. A hash does not prove the guest was in a particular state; it proves the output file did not change after hashing. See [[Forensic-Acquisition-Verification]].

### Extended technical notes

PowerShell cmdlets return objects rather than plain text. `Get-Process` returns process objects with properties such as `Id`, `ProcessName`, `StartTime`, and `Path`. `Select-Object` reduces those objects to the properties the examiner wants. `Export-Csv` then writes them to a file. This structure is useful because the examiner can re-run a query with different properties without changing the source. It is also a risk: a CSV file may reflect the selected properties rather than the full object. Record the exact `Select-Object` list.

`Get-NetTCPConnection` reads the Windows network stack. The `OwningProcess` property links a connection to a process. Elevated rights improve the chance that this property is populated. A blank owner is not proof of malicious activity; it may be a permission limit. Record whether the session was elevated.

The Windows Event Log is a service, not a single file. `Get-WinEvent` queries the service through a filter. A filter by time window is convenient but may exclude events that were recorded earlier and are relevant to the incident. Record the window used. In a real case, export the whole log channel through a supported tool and hash the export. See `Log-Analysis/Windows-Event-Logs.md`.

`Get-FileHash` computes a cryptographic hash of a file. The default algorithm depends on the PowerShell version, so specify SHA-256 explicitly. Record the algorithm in the collection record. A hash of a CSV file proves the CSV did not change after hashing; it says nothing about the Windows state the CSV describes.

### Glossary for this lab

Cmdlet is a small command in PowerShell. Object is a structured value with properties. CSV stands for comma-separated values, a plain-text table format. Event Log service is the Windows component that records and stores events. FilterHashtable is a PowerShell structure that selects events by log name, time, and other fields. Session elevation means running with administrative rights. UTC is Coordinated Universal Time. Working directory is the case-specific folder for output. Collector artifact is an entry created by the examination. Illustrative output is example text not produced by a real run.

### Why the output is labelled illustrative

All command blocks are marked `NOT_TESTED`, and the sample CSV rows are illustrative. A real collection record must contain only measured values. If a command returns an error, record the error and the response. Do not replace a failed result with an example. The purpose of the lab is to practise discipline as much as commands.

### Common lab mistakes and how to avoid them

Mistake one: relying on default hash algorithm. `Get-FileHash` may default to a different algorithm depending on version. Specify SHA-256 every time and record the choice.

Mistake two: exporting a CSV with the full object. A CSV contains only the properties selected. Record the `Select-Object` list so a reviewer knows what was excluded.

Mistake three: assuming a blank process path is suspicious. Protected processes often hide paths from ordinary queries. Record whether the session was elevated and treat the blank as a limitation.

Mistake four: using only a one-hour event window. A window excludes earlier events that may be relevant. Record the exact window and state that older entries were not collected.

Mistake five: writing output into guest system directories. All output goes to `C:\work\lab-win\`. A file written to the guest is a collector artifact that may be mistaken for evidence.

Mistake six: forgetting the UTC anchor. Record `Get-Date` converted to UTC and keep it in the system file. Compare it with the target timezone.

Mistake seven: skipping hash verification after analysis. Re-run the check to confirm the output files did not change during examination.

Mistake eight: presenting illustrative CSV rows as real. The sample rows in this lab were not produced by a run. Use measured output in the record.

### Closing note

Live Windows collection is a balance between speed and care. The commands in this lab are read-only, but they still change the system through authentication, tool execution, and log entries. A good record makes those changes visible. The learner should finish this lab able to explain why the CSV files are derived evidence rather than the original state, why the UTC anchor matters more than a single timestamp, and why an illustrative value must never enter a real record. Those three habits carry into every later lab and into real case work. See [[Original-vs-Forensic-Image-vs-Working-Copy]] for the layer model that makes the distinction clear.

### Final reminder

Before submitting the report, open the collection record and read it as if you were a reviewer who was not present. Can you identify the host, the account, the commands, the order, the UTC times, the timezone, the tool versions, and the hashes? Can you explain which entries came from the collector and which describe the incident? If either answer is no, complete the record before reporting. The technical work in this lab is short; the discipline of recording it is the part that transfers to real cases. A clear record is the difference between a snapshot that can be trusted and a snapshot that only the collector can explain.

## Evidence Interpretation

Observation: a process named `powershell` has a start time shortly after login. Interpretation: the process may belong to the lab session. Assumption: nothing about who used it. The learner must not claim a person acted at a given time from a process start time alone. Timezone and clock drift affect every timestamp.

Observation: an established connection to an address. Interpretation: the guest communicated with that address. Assumption: whether it was benign or malicious cannot be decided from the connection alone. Correlate with event logs and network captures. The `Forensics-Fundamentals/` domain explains the discipline of separating interpretation from assumption.

## Alternative Explanations

- A process with an unusual name may be a normal Windows service.
- A network connection may belong to the examiner's remoting session.
- An empty event log result may come from a filter or access restriction.
- A process with an empty path may be protected, not malicious.
- A timestamp that seems wrong may reflect an unsynchronized guest clock.

List alternatives for each finding and state uncertainty explicitly.

## Validation Procedure

1. Confirm every output file exists in the working directory.
2. Confirm `Get-FileHash` recheck reports `Match = True` for every file.
3. Confirm the collection record has UTC time, PowerShell version, identifiers, and hashes.
4. Confirm no command wrote into the guest system directories or evidence storage.
5. Repeat one command and compare results; differences are expected and must be recorded.
6. Confirm the report separates observation, interpretation, and assumption.


## Verification

Verify the evidence identifier, source hash, acquisition method and tool version before analysis. Recalculate the working-copy hash and compare it with the recorded value. Confirm that output artifacts were written to the working directory and not to the evidence image. Record each command and its observed output. A successful lab produces the expected output and a consistent evidence trail.

## Limitations

- The guest clock may be unsynchronized, so timestamps are approximate.
- Cmdlets give snapshots, not continuous records.
- The event log time window excludes older entries.
- Protected processes may hide paths.
- No memory image is captured in this lab.
- All output is illustrative and was not generated in this environment.


## Troubleshooting

If a volatile artifact is missing, record the collection order and the time gap. Do not infer that the artifact never existed. A permission error usually means the collector lacks the required lab privileges.

## Cleanup Instructions

1. Verify output and records are copied to the lab host.
2. Shut down the virtual machine through the virtualization application.
3. Keep the working directory until the report is reviewed.
4. Disconnect any PowerShell remoting sessions.
5. Return the virtual machine to its original snapshot if required.
6. Keep the collection record with the case files.

Do not modify the guest disk in place. Use a snapshot or fresh copy for a repeat attempt.

## Review Questions

1. Why must live Windows state be captured before shutdown?
2. What is the difference between the guest state and the CSV files in the working directory?
3. Why is a hash of a CSV file not proof that the guest was in a particular state?
4. Name two artifacts the collection process itself creates.
5. How does the event log time window affect completeness?
6. Why must alternatives accompany every interpretation?

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [Microsoft PowerShell documentation](https://learn.microsoft.com/en-us/powershell/) — Microsoft. Accessed 2026-11-27.
- [Get-WinEvent documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. Accessed 2026-11-27.
- [Get-FileHash documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash) — Microsoft. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
