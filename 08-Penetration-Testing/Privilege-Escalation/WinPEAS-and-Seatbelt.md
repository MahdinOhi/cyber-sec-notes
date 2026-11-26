---
title: WinPEAS and Seatbelt
aliases:
  - WinPEAS and Seatbelt Tools
  - Windows Privilege Escalation Enumeration Scripts
tags:
  - penetration-testing
  - privilege-escalation
  - tools
  - windows
type: tool
status: reviewed
category: Privilege Escalation Tools
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# WinPEAS and Seatbelt

> [!info]+ Key idea
>
> WinPEAS and Seatbelt automate Windows host survey checks. WinPEAS highlights likely privilege paths with color-coded confidence. Seatbelt runs modular safety checks and is useful from both offensive and defensive perspectives.

> [!warning]+ Authorization boundary
>
> Run these tools only in an authorized lab or under explicit rules of engagement. They create process and file activity and may trigger endpoint detection. Do not use them to collect real credentials or personal data.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, check names, and output shapes are illustrative and were not executed on a live host.

WinPEAS is the Windows branch of the PEASS suite. Seatbelt is a C# project that performs security oriented host survey checks. Both collect facts that support privilege analysis: token privileges, group membership, service configuration, scheduled tasks, registry settings, environment paths, and interesting files. This note explains what each checks, how to interpret results, and where each can mislead. [[Windows-Native-Enumeration-Commands]] covers the underlying commands. [[Windows-Privilege-Escalation]] is the practical hub.

## 1. Fundamentals

### What WinPEAS is

WinPEAS is a Windows local privilege escalation Awesome Script. It is available as a script and as a compiled executable in the PEASS project. It examines system information, user and token data, services, tasks, registry values, environment variables, browser and application configuration, and network information. It colorizes findings by likelihood. The project provides parsers for structured output. The tool is intended for authorized testing and education.

### What Seatbelt is

Seatbelt is a C# project that runs modular host survey checks. The project describes the checks as safety checks relevant from both offensive and defensive perspectives. Commands are grouped. The system group includes checks such as token privileges, services, scheduled tasks, local users and groups, environment path, audit policies, and Windows Defender settings. The user group includes token groups, PowerShell history, and saved connection information. The misc group includes event log queries and file searches. A group can be run as a whole or individual commands can be selected.

### Why use both

WinPEAS emphasizes likely escalation paths with confidence colors. Seatbelt emphasizes broad, structured collection with selectable modules. A tester may use Seatbelt for an inventory and WinPEAS for a focused view. The overlap is useful for cross-checking. Agreement is not proof. Disagreement is a reason to investigate both.

### Detection consideration

These tools are well known. Endpoint products may flag their execution or their characteristic process patterns. In a lab this is expected and can be used to test detection. In an engagement, the rules of engagement must explicitly permit local active tooling. [[Privilege-Escalation-Detection]] covers the defensive view.

## 2. Core theory

### Check categories in WinPEAS

WinPEAS generally covers system information, user identity and groups, token privileges, services and their binary paths, scheduled tasks, registry keys that control startup and policy, environment variables and PATH, credentials in configuration, network configuration, and interesting files. Each category maps to a note in this module. A highlighted item is a lead to verify with native commands.

### Seatbelt command groups

The system group includes checks such as `TokenPrivileges`, `TokenGroups`, `Services`, `ScheduledTasks`, `LocalUsers`, `LocalGroups`, `EnvironmentPath`, `UAC`, `UserRightAssignments`, `WindowsDefender`, `AuditPolicies`, and `OSInfo`. The user group includes `TokenGroups`, `PowerShellHistory`, `PuttySessions`, and saved connection checks. The misc group includes `ProcessCreationEvents`, `LogonEvents`, and `InterestingFiles`. A tester selects only the checks needed for the hypothesis. Running every check produces a large output and more artifacts.

### Confidence colors and filtering

WinPEAS colors results by likelihood. A red or high-confidence result deserves early attention. A low-confidence result may still matter in a specific environment. Seatbelt filters some output by default and supports a full mode that removes filtering. A tester should record whether full mode was used. A filtered result may hide a relevant entry.

### False positives and negatives

Common false positives include expected token privileges on service accounts, default scheduled tasks authored by the operating system, and configuration files with harmless content. A common false negative is a check that cannot run because access is denied or a module is unavailable. A clean report is not proof of a clean host. Native verification remains necessary.

### Structured output

Both tools can produce structured output. WinPEAS parsers can convert output to formats such as JSON or HTML. Seatbelt supports output to a file and can write JSON when the file name ends with the appropriate extension. Structured output helps comparison before and after remediation. Store it in the approved evidence folder only.

## 3. Technical internals

### Illustrative WinPEAS usage

```powershell
# Illustrative lab-only commands. NOT_TESTED.
.\winpeas.exe > C:\Lab\winpeas-output.txt 2>&1
```

Purpose: run the compiled tool and capture output. Installation: obtain a release from the official project in an authorized lab. Syntax depends on the current release; read the project documentation rather than guessing flags. Privileges: designed for a standard user, with more checks when elevated in the lab. Expected output is a colorized report that becomes plain text when redirected. Interpretation follows the category list. Common errors include blocked execution by policy, a missing runtime component, and truncation. Limitations include checks that require elevation. Defensive relevance: focus detection on the pattern of many checks rather than a single file name.

### Illustrative Seatbelt usage

```powershell
# Illustrative lab-only commands. NOT_TESTED.
.\Seatbelt.exe -group=system -outputfile="C:\Lab\seatbelt-system.txt"
.\Seatbelt.exe TokenPrivileges TokenGroups
.\Seatbelt.exe -group=user -q -outputfile="C:\Lab\seatbelt-user.json"
```

The first command runs the system group and writes a file. The second runs two specific checks. The third runs the user group quietly with JSON output. Expected output is a structured report or a file. Interpretation focuses on the checks relevant to the hypothesis. Common errors include a wrong command name in a different version and access denied on some checks. Record the version used. Limitations include filtered output and remote checks that require authorization.

### Reading the output

A four-pass method works well. First, read system and identity facts to understand context. Second, read high-confidence privilege items and write a hypothesis for each. Third, read lower-priority items for chain links. Fourth, verify with native commands such as `whoami /priv`, `icacls`, `Get-CimInstance Win32_Service`, and `Get-ScheduledTask`. A result that cannot be reproduced natively is not verified. [[Windows-Native-Enumeration-Commands]] lists these commands.

### Safe lab workflow

Run in a disposable virtual machine with a snapshot. Capture output to a lab file. Select checks rather than running everything when a hypothesis is narrow. Do not use any feature that collects real credentials. After analysis, delete the tools and output from the lab or store them in approved evidence. Restore the snapshot.

## 4. Practical implementation

### Lab preparation

Use a deliberately vulnerable Windows evaluation virtual machine. Create fictional accounts. Configure one lab service with a weak folder and one task with a writable action. Snapshot the machine. Record authorization for local collection tooling.

### Step-by-step workflow

1. Record a native baseline first.
2. Run WinPEAS and capture output.
3. Run selected Seatbelt groups and capture output.
4. Build a worksheet of highlighted items.
5. Verify each item with native commands.
6. Reject false positives with reasons.
7. Validate confirmed candidates with harmless lab markers.
8. Restore the snapshot and remove artifacts.

### Expected output and interpretation

Expected output is a broad report from WinPEAS and structured sections from Seatbelt. A verified finding needs native output and a privileged consumer. A highlighted service with protected inputs is rejected. A highlighted task with a protected action is rejected. Interpretation must state the rejection reason.

### Common errors

- Treating a color as proof.
- Running every check without a hypothesis.
- Using an unofficial download source.
- Ignoring filtered output in Seatbelt.
- Leaving tools in a shared directory.

## 5. Advanced practice

### Extended theory: offensive and defensive uses

Seatbelt's own description calls its checks safety checks relevant from both perspectives. A defender can run the same modules to inventory exposure. The difference is intent and authorization. A purple-team exercise can compare tool output with detection telemetry. If a module ran but no alert fired, the detection has a gap. If an alert fired with no corresponding module, it may be a false positive. [[Privilege-Escalation-Detection]] covers this measurement.

### Extended workshop: interpreting a sample section

WinPEAS highlights a service whose binary folder is writable by Authenticated Users. The tester runs `Get-CimInstance Win32_Service` to confirm the account and path, then `icacls` on the folder. If the grant is confirmed and the service runs as LocalSystem, the hypothesis is valid. Validation uses a harmless stub and an authorized restart. [[Windows-Services-PE]] covers the method.

Seatbelt `TokenPrivileges` output shows `SeTakeOwnershipPrivilege` enabled on a standard lab account. The tester runs `whoami /priv` to confirm, then reads user rights assignment in the lab. If the account should not hold the right, the hypothesis is valid. [[Windows-Token-Privileges]] covers the method.

### Extended workshop: practice questions

1. Explain why a tool color is not evidence.
2. State two Seatbelt groups and one check in each.
3. Explain why filtered output matters.
4. Describe why a native baseline comes before automation.
5. Explain how a clean report can still miss a path.
6. State what evidence is required to confirm a highlighted item.

### Extended workshop: reporting checklist

Include the tool name and version, the groups or checks used, the output mode, the highlighted items, the native verification for each, the rejected items with reasons, and the validated findings. State that the tools ran in an authorized lab and that artifacts were removed. Do not cite tool colors as evidence.

## Extended study guide

### Glossary of tool terms

A host survey is a broad collection of local facts. A module is a single check in a tool. A command group is a named set of modules. A confidence color estimates likelihood. A verbosity or filter setting changes how much output appears. A full mode removes filtering. Structured output is data in a machine-readable format. A native command is an operating system tool used for verification. A hypothesis is a one-sentence trust statement. A false positive is a highlighted item that is not a usable path. An artifact is a file or process created by the tool. Endpoint detection is a product that observes process behavior. A snapshot is the restorable lab state.

### Questions and answers

1. Why use a native baseline first? It provides context for color-coded results.

2. Name two Seatbelt groups. The system group and the user group. Each contains named checks.

3. Why does filtered output matter? A default filter can hide an entry that matters for a specific hypothesis.

4. What does WinPEAS color express? A heuristic estimate of likelihood, not proof.

5. Why select checks instead of running all of them? To reduce output, artifacts, and noise in the lab.

6. How can a clean report miss a path? A check may be unavailable, blocked, or not implemented.

7. What is a common false positive? An expected token privilege on a service account.

8. Why verify natively? Native output is reproducible and specific to the configuration.

9. Why record the tool version? Check names and flags change between releases.

10. What should be cleaned up? Tool binaries, output files, temporary artifacts, and the lab state.

### Troubleshooting matrix

| Symptom | Likely cause | Safe response |
|---|---|---|
| Tool blocked on launch | Policy or signature detection | Record in lab, do not bypass |
| Check name unknown | Version difference | Read the project documentation |
| Output truncated | Redirect or console issue | Write to a lab file |
| Access denied on a check | Insufficient rights | Record as limitation |
| Different tool results | Different filters or timing | Compare native facts |

### Cross-reference map

Native Windows commands are covered in [[Windows-Native-Enumeration-Commands]]. The practical hub is [[Windows-Privilege-Escalation]]. Token privileges are covered in [[Windows-Token-Privileges]]. Services are covered in [[Windows-Services-PE]]. Scheduled tasks are covered in [[Scheduled-Task-Misconfigurations-Windows]]. Detection is covered in [[Privilege-Escalation-Detection]]. The Linux equivalents are covered in [[LinPEAS-and-Linux-Smart-Enumeration]]. Use the check name as the common key across these notes.

### Reporting checklist

Include the tool name and version, the groups or checks used, the output mode and filters, the highlighted items, native verification for each, rejected items with reasons, and validated findings. State that the tools ran in an authorized lab and that artifacts were removed. Do not cite colors as evidence. Separate tool observations from verified findings.

## Detection

Execution of these tools creates a burst of process creation and reads of many configuration sources. Detection signals include a single process spawning many native enumeration commands, repeated access to service and task configuration by a standard account, and a new executable in a temporary directory. Endpoint telemetry may flag known tool signatures. Baseline administrative tooling first. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Apply the controls in [[Mitigation-and-Hardening-PE]]. Reduce the number of interesting items by removing unnecessary privileges, narrow group memberships, protected service folders, and unused tasks. A smaller attack surface reduces the value of automated enumeration and makes anomalies easier to see.

## Cleanup

Delete tool binaries and output files from the lab. Remove temporary artifacts. Restore the snapshot. Confirm no tool remains in a shared location. Keep only approved evidence. Report any artifact that could not be removed.

## Summary

WinPEAS and Seatbelt automate Windows host survey checks. Use them after a native baseline. Read all categories, verify highlighted items with native commands, and reject false positives with reasons. Select checks where possible, run only in an authorized lab, and clean up afterward.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for WinPEAS and Seatbelt. The routine works on Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are command group, filtered output, and Get-Acl. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- command group: the starting fact that gives the rest of the analysis context.
- filtered output: the condition that makes a configuration meaningful rather than merely unusual.
- native verification: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use whoami /priv and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with Get-CimInstance Win32_Service and follow the path they name.
4. What does Get-Acl add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A tool highlighted a service with a writable folder, and native service and access control queries confirmed the configuration. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

### Troubleshooting matrix

| Observation | Likely explanation | Safe response |
|---|---|---|
| Command returns nothing | Configuration absent on this build | Record the exact command and the empty result |
| Access denied | Restricted object or missing right | Record as a limitation, do not bypass |
| Result differs from expectation | Stale state or wrong context | Check identity and re-read the source |
| Marker not created | Consumer did not run | Check the trigger and the input path |
| Effect appears without a test | Another process created the artifact | Re-run with timestamps and stop if unclear |

### Cross-references

The practical hub is [[Linux-Privilege-Escalation]] for Linux work and [[Windows-Privilege-Escalation]] for Windows work. Identity background is in [[User-and-Group-Enumeration-PE]]. Defense is in [[Mitigation-and-Hardening-PE]] and detection in [[Privilege-Escalation-Detection]]. Follow the specific mechanism in the related note rather than repeating its explanation here.

### Reporting checklist

Include the exact commands, the output lines that matter, the identity before and after, the configuration that named the consumer, the permission evidence, the marker result, and the restoration confirmation. State the platform and version. Record rejected candidates with reasons. Do not present a tool highlight as evidence. State that the lab was authorized and disposable.

### Self-check exercise

Repeat the observation once without the workbook, then compare the result with the sequence above. Note any step you skipped and what consequence it had. If the conclusion changed after a step was added, the skipped step was important. Keep this comparison in the study notes, not in the engagement report. The goal is a habit that produces reproducible findings under time pressure.

## References

- [PEASS-ng, Privilege Escalation Awesome Scripts SUITE](https://github.com/peass-ng/PEASS-ng) — PEASS-ng contributors. Current master. Accessed 2026-11-26.
- [winPEAS directory in PEASS-ng](https://github.com/peass-ng/PEASS-ng/tree/master/winPEAS) — PEASS-ng contributors. Accessed 2026-11-26.
- [Seatbelt — GhostPack](https://github.com/GhostPack/Seatbelt) — GhostPack contributors. Current master. Accessed 2026-11-26.
- [whoami — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami) — Microsoft. Accessed 2026-11-26.
- [Get-CimInstance — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [Sysmon — Windows Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-26.
