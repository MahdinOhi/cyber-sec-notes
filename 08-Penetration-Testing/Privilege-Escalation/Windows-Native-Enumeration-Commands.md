---
title: Windows Native Enumeration Commands
aliases:
  - Windows Native Enumeration Commands PE
  - Windows Privilege Enumeration Command Reference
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

# Windows Native Enumeration Commands

> [!info]+ Key idea
>
> Native Windows commands and PowerShell cmdlets provide reproducible evidence for privilege analysis. Tools such as `whoami /priv`, `whoami /groups`, `Get-CimInstance`, `sc.exe`, `schtasks`, `reg`, and `icacls` verify what automation suggests.

> [!warning]+ Authorization boundary
>
> Run these commands only in an authorized lab or engagement. Some outputs contain sensitive configuration. Handle them according to the data rules of the engagement.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, flags, and output shapes are illustrative and were not executed on a live host.

This note is the command reference for Windows privilege analysis. [[WinPEAS-and-Seatbelt]] covers automation; this note covers underlying tools and interpretation. [[Windows-Privilege-Escalation]] is the practical hub. For each command this note states purpose, syntax, important options, required privileges, expected output, interpretation, errors, limitations, and defensive relevance.

## 1. Fundamentals

### Why native commands matter

A tool color cannot show a security descriptor, a raw service path, or a task principal. Native commands can. They also exist on every Windows host without downloads. A report built on native output is reproducible. A report built on a tool screenshot is not. Module 05 covers general tooling concepts; this note adds penetration-testing application.

### Command categories

- Identity and token. `whoami`, PowerShell identity classes.
- Accounts and groups. `Get-LocalUser`, `Get-LocalGroupMember`, `net`.
- Processes and services. `Get-Process`, `Get-CimInstance`, `sc.exe`, `Get-Service`.
- Schedules. `schtasks`, `Get-ScheduledTask`, `Get-ScheduledTaskInfo`.
- Registry. `reg`, `Get-ItemProperty`, `Get-Acl`.
- File system. `icacls`, `Get-Acl`, `Get-ChildItem`.
- Network. `Get-NetTCPConnection`, `netstat`.
- Logging. `Get-WinEvent`.

### Privilege requirements

Most queries run as a standard user. Some show more detail when elevated. An access denied result is a fact. Record it. Do not bypass a restriction during an assessment without explicit authorization.

### PowerShell execution policy

Execution policy can block local scripts but usually not individual cmdlets. A tester should not change the policy on a real system. In a lab, record the policy if it affects the work. Use cmdlets directly where possible.

## 2. Core theory

### Identity commands

`whoami /user` prints the account and SID. `whoami /groups` prints group SIDs, attributes, and integrity level. `whoami /priv` prints privileges and states. `whoami /all` combines them. The PowerShell identity classes can show the current name and administrator role. [[Windows-Token-Privileges]] and [[Windows-Security-Token-Model]] explain the fields.

### Account and group commands

`Get-LocalUser` lists local accounts with enabled state and last logon. `Get-LocalGroupMember -Group "Administrators"` lists members. The `net user` and `net localgroup` commands provide alternatives on older systems. Localized Windows builds may use different group names. A SID-based check is more stable. [[User-and-Group-Enumeration-PE]] covers analysis.

### Process and service commands

`Get-Process -IncludeUserName` shows owners. `Get-CimInstance Win32_Process` shows command lines and parent identifiers. `Get-CimInstance Win32_Service` shows path and start account. `sc.exe qc` shows configuration. `Get-Service` shows state and start type. [[Windows-Services-PE]] covers interpretation.

### Schedule and registry commands

`schtasks /query /fo LIST /v` prints detailed task definitions. `Get-ScheduledTask` returns objects. `Get-ScheduledTaskInfo` shows run times. `reg query` reads registry values. `Get-ItemProperty` reads named values. `Get-Acl` on an AD or registry path returns a descriptor. [[Scheduled-Task-Misconfigurations-Windows]] and [[Windows-Registry-Permissions]] cover interpretation.

### File and network commands

`icacls` prints file and folder access entries. `Get-Acl` returns owner and rules. `Get-ChildItem` lists entries. `Get-NetTCPConnection -State Listen` shows listeners. These commands support [[Permission-Misconfigurations]] and [[Unquoted-Service-Paths]] analysis.

## 3. Technical internals

### A consolidated collection pattern

```powershell
# Illustrative read-only collection pattern. NOT_TESTED.
$out = "C:\Lab\win-enum.txt"
{
  Write-Output "--- IDENTITY ---"
  whoami /all
  Write-Output "--- ACCOUNTS ---"
  Get-LocalUser | Select-Object Name,Enabled,LastLogon
  Get-LocalGroupMember -Group "Administrators"
  Write-Output "--- PROCESSES ---"
  Get-CimInstance Win32_Process | Select-Object ProcessId,ParentProcessId,CommandLine
  Write-Output "--- SERVICES ---"
  Get-CimInstance Win32_Service | Select-Object Name,PathName,StartName,State
  Write-Output "--- TASKS ---"
  Get-ScheduledTask | Select-Object TaskName,TaskPath,State
  Write-Output "--- LISTENERS ---"
  Get-NetTCPConnection -State Listen
} | Out-File -FilePath $out
```

Purpose: collect a consistent baseline. Prerequisites: a writable lab directory and standard cmdlets. Expected output: a text file with sections. Interpretation follows the category list. Common errors include access denied on some objects and a missing module. Limitations include localized group names and filtered cmdlets. Defensive relevance: a defender can run the same pattern and compare baselines.

### Reading raw service paths

```powershell
# Illustrative commands. NOT_TESTED on a live host.
$key = "HKLM:\SYSTEM\CurrentControlSet\Services\LabSvc"
(Get-ItemProperty -Path $key -Name ImagePath).ImagePath
(Get-ItemProperty -Path $key -Name ObjectName).ObjectName
(Get-Acl -Path $key).Access | Format-Table IdentityReference,RegistryRights,AccessControlType,IsInherited
```

The first two commands read raw values. The third reads the descriptor. Expected output is a string and an access table. Interpretation asks whether the path is quoted, which account runs it, and who can write the key. [[Unquoted-Service-Paths]] and [[Windows-Services-PE]] cover the follow-up.

### Checking folder rights

```powershell
# Illustrative commands. NOT_TESTED on a live host.
icacls "C:\Program Files\LabApp"
Get-Acl -Path "C:\Program Files\LabApp" | Format-List Owner,Access
Get-ChildItem -Path "C:\Program Files\LabApp" -Force
```

`icacls` shows entries with inheritance markers. `Get-Acl` returns owner and rules. `Get-ChildItem` lists files. Expected output is a permission listing. Interpretation asks which trustee controlled by the current user has create or write rights. Deny entries take precedence. [[DLL-Search-Order-Issues]] and [[Writable-Files-and-Directories]] cover the results.

### Reading event logs

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4688} -MaxEvents 50
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'; Id=1} -MaxEvents 50
```

These commands read process creation events. Expected output is event records. Interpretation uses user, parent, and command line. Common errors include a disabled audit policy and a missing Sysmon channel. [[Privilege-Escalation-Detection]] covers the defensive view.

## 4. Practical implementation

### Lab preparation

Use a deliberately vulnerable Windows evaluation virtual machine. Create fictional accounts. Configure one lab service with a weak folder and one task with a writable action. Snapshot the machine. Record authorization.

### Step-by-step workflow

1. Run identity commands and save output.
2. Run account and group commands.
3. Run process and service commands.
4. Run schedule commands.
5. Run registry and permission commands.
6. Run listener and event commands.
7. Build a worksheet of candidates.
8. Verify each candidate with a focused command.
9. Validate confirmed candidates with harmless markers.
10. Restore the snapshot and remove output from shared locations.

### Expected output and interpretation

Expected output is a set of tables. A candidate becomes a finding only after identifying a privileged consumer. A command that returns an empty result is valid. Interpretation must include the exact command and timestamp. Common errors include using a cmdlet unavailable in the edition.

## 5. Advanced practice

### Extended theory: object versus formatted output

PowerShell formatting can hide values. A formatted table may truncate a long command line. A `Format-List` view may show more. Raw registry values preserve quotes that a formatted service display can hide. A tester should use raw queries when the exact string matters, especially for path analysis. [[Unquoted-Service-Paths]] depends on this distinction.

### Extended workshop: three interpretations

Case one: `whoami /priv` shows `SeDebugPrivilege` enabled on a standard lab account. `whoami /groups` shows medium integrity. The finding is over-privilege because the account is not an administrator. [[Windows-Token-Privileges]] covers the method.

Case two: `Get-CimInstance Win32_Service` shows a LocalSystem service with `PathName` in a folder where `icacls` shows Users modify rights. The candidate is confirmed after a harmless stub test. [[Windows-Services-PE]] covers the method.

Case three: `Get-ScheduledTask` shows a SYSTEM task whose action points to a protected file. No writable input exists. Reject with reason. [[Scheduled-Task-Misconfigurations-Windows]] covers the method.

### Extended workshop: practice questions

1. Explain what `whoami /groups` adds beyond `whoami /user`.
2. Explain why raw registry output matters for service paths.
3. Describe how `Get-CimInstance Win32_Process` supports lineage analysis.
4. Explain why deny entries matter when reading `icacls` output.
5. State what `Get-ScheduledTaskInfo` adds to a task review.
6. State what evidence is required to confirm a service path.

### Extended workshop: reporting checklist

Include the exact command, the timestamp, relevant output lines, interpretation, and follow-up verification. State the Windows build and edition. Record any command that could not run and why. Do not cite tool colors as evidence.

## Extended command reference table

| Command | Core purpose | Important option | Privilege needed | Common error |
|---|---|---|---|---|
| `whoami /user` | Account and SID | none | standard | none |
| `whoami /groups` | Groups and integrity | none | standard | cached membership |
| `whoami /priv` | Privileges and states | none | standard | disabled state misread |
| `Get-LocalUser` | Accounts | `Select-Object` | standard | none |
| `Get-LocalGroupMember` | Group membership | `-Group` | standard | localized name |
| `Get-Process` | Processes and owners | `-IncludeUserName` | standard | access denied |
| `Get-CimInstance Win32_Process` | Command lines | `-Filter` | standard | long lines truncated |
| `Get-CimInstance Win32_Service` | Service configuration | `Select-Object` | standard | none |
| `sc.exe qc` | Service details | service name | standard | name mismatch |
| `Get-Service` | State and start type | none | standard | none |
| `schtasks /query` | Task definitions | `/fo LIST /v` | standard | long output |
| `Get-ScheduledTask` | Task objects | `-TaskName` | standard | none |
| `reg query` | Raw registry values | key path | standard | missing key |
| `Get-ItemProperty` | Named values | `-Name` | standard | missing value |
| `Get-Acl` | Security descriptor | `-Path` | standard | access denied |
| `icacls` | File entries | path | standard | truncated output |
| `Get-NetTCPConnection` | Listeners | `-State Listen` | standard | none |
| `Get-WinEvent` | Event logs | `-FilterHashtable` | standard or elevated | channel disabled |

### Extended interpretation examples

A `whoami /groups` result with a high integrity level explains why a write succeeds where a medium token would fail. A `Get-CimInstance Win32_Service` result with a path in a protected folder but a writable registry key points to the key as the control plane. A `schtasks` result with a SYSTEM principal and a protected action is expected. A `Get-Acl` result with an inherited allow entry for Authenticated Users on a service folder is significant because inheritance is as effective as a direct grant. Each example shows that the decisive field is often not the most obvious one.

### Extended practice questions

1. Explain why `whoami /all` is more useful than a user name query.
2. Describe how `Get-CimInstance Win32_Process` supports parent-child analysis.
3. Explain why raw registry output matters for a path with spaces.
4. Describe how inherited entries affect a folder permission conclusion.
5. State what `Get-ScheduledTaskInfo` adds to a task review.
6. State what evidence is required to confirm a token privilege finding.

## Additional scope note

Record the Windows build and edition with every command set. Some cmdlets and event channels differ between editions, and a missing result may reflect the edition rather than a secure configuration. Keep raw output for paths and descriptors, because formatted tables can hide quotes and long arguments. Confirm after the exercise that no lab output remains on a shared drive.

## Detection

Many of these commands are normal administration. Detection focuses on breadth and context. A process that runs many identity, service, and permission queries in a short period, especially after an unusual parent, is notable. Central logging and process lineage help. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Hardening is not directed at the commands but at what they reveal. Reduce interesting findings by narrowing privileges, protecting service folders, removing unused tasks, and restricting registry keys. Maintain baselines. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Delete collected output from shared locations. Restore the snapshot. Confirm no lab files remain outside the evidence folder. Check that no scheduled or service state was changed during the exercise and that all fictional accounts are back in their original groups. Keep only approved evidence. Record any command that could not be repeated after restoration, because it may indicate a leftover lab change that needs attention before the next test begins.

## Summary

Native Windows commands provide reproducible evidence. Use `whoami /priv` and `/groups` for the token, `Get-CimInstance` for processes and services, `schtasks` and `Get-ScheduledTask` for schedules, `reg` and `Get-Acl` for registry, and `icacls` for files. Verify every automation lead with these commands.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for Windows native enumeration commands. The routine works on Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are token facts, raw registry value, and icacls. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- token facts: the starting fact that gives the rest of the analysis context.
- raw registry value: the condition that makes a configuration meaningful rather than merely unusual.
- access entries: the property that decides whether a control still applies after a change.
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
3. How do you identify the privileged consumer? Read process and configuration listings with reg query and follow the path they name.
4. What does icacls add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A raw service path, a registry descriptor, and a folder access list were read together before a service hypothesis was accepted. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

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

- [whoami — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami) — Microsoft. Accessed 2026-11-26.
- [Get-LocalUser — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser) — Microsoft. Accessed 2026-11-26.
- [Get-CimInstance — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft. Accessed 2026-11-26.
- [schtasks — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks) — Microsoft. Accessed 2026-11-26.
- [Get-ScheduledTask — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/get-scheduledtask) — Microsoft. Accessed 2026-11-26.
- [icacls — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft. Accessed 2026-11-26.
- [Get-WinEvent — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. Accessed 2026-11-26.
- [reg — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/reg) — Microsoft. Accessed 2026-11-26.
