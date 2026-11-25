---
title: Event Log Analysis Lab
aliases:
  - Windows Event Log Analysis Lab
  - Security Event Correlation Exercise
tags:
  - operating-system-security
  - windows-security
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Event Log Analysis Lab

> [!info]+ Key idea
>
> Windows event logs are the durable record of security-relevant actions on an endpoint. In this lab you read the Security channel, enable process-creation auditing in a VM, generate a known event, and filter it by identifier and time with PowerShell and `wevtutil`.

## Title and Objective

This lab is titled "Analysing Windows security event logs". Its objective is to build a repeatable query workflow. You will inspect log channels, check audit policy, enable one subcategory inside the VM, launch a harmless process, and find both the logon and process-creation records that result.

By the end of this lab you will be able to:

1. List event log channels and identify the Security, System, and Application logs.
2. Read audit subcategory settings with `auditpol`.
3. Enable process-creation success auditing in an isolated VM.
4. Query events by log name, identifier, and time range with `Get-WinEvent`.
5. Explain the meaning of common identifiers such as 4624, 4625, 4634, and 4688.

The theory behind this lab is in [[Windows-Event-Logs-OS]], [[Windows-Security-Auditing]], and [[Windows-Event-Log-Analysis-PS]].

## Difficulty

Intermediate. The commands are simple, but the event identifiers and fields take practice to read.

## Learning Outcomes

After this lab you can produce a filtered event report, explain why an event may be missing, interpret a 4688 record, and describe the difference between a log channel and an event provider. You can also explain why time synchronisation matters in investigations.

## Prerequisites

- A Windows 11 or Windows Server 2022 evaluation VM with snapshot support.
- PowerShell running as Administrator inside the VM.
- Basic understanding of Windows accounts and processes.
- Completion of [[PowerShell-Process-Lab]] is helpful.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `Get-WinEvent` | Query logs with filters | `Get-Command Get-WinEvent` |
| `Get-WinEvent -ListLog` | List available channels | `Get-WinEvent -ListLog Security` |
| `auditpol` | Read and set audit subcategories | `auditpol /get /category:*` |
| `wevtutil` | Command-line event log tool | `wevtutil el` |
| Event Viewer | Graphical log inspection | `eventvwr.msc` |

All tools are built into Windows.

## Lab Environment

> [!warning+] Audit policy changes inside the VM
>
> Take a snapshot named `eventlog-clean`. Enabling audit policy changes what the machine records; do this only in the VM. Do not clear the Security log on a system you do not own. All output shown is illustrative and was not generated in the writing environment; event counts, times, and identifiers will differ.

Create `C:\Lab\EventLogs` for your reports.

## Initial Configuration

Create the workspace and list the relevant channels:

```powershell
# Purpose: prepare the directory and confirm the Security log is present.
New-Item -ItemType Directory -Force -Path C:\Lab\EventLogs | Out-Null
Set-Location C:\Lab\EventLogs
Get-WinEvent -ListLog Security, System, Application |
    Select-Object LogName, RecordCount, IsEnabled
auditpol /get /subcategory:"Process Creation"
```

## Safety Requirements

- Make audit policy changes only inside the VM and restore the original setting at cleanup.
- Do not clear or delete event logs during the lab.
- Run queries with the least privilege needed; reading Security events may require elevation.
- Treat all sample event records and counts as illustrative.
- Keep timestamps in mind; the VM clock should be correct for meaningful correlation.

## Step-by-Step Procedure

1. List the Security, System, and Application channels and note their record counts.
2. Read the current Process Creation audit subcategory setting with `auditpol`.
3. Enable success auditing for Process Creation inside the VM.
4. Launch Notepad with a distinctive argument and then close it.
5. Query the newest Event ID 4688 record and record the process name, identifier, and command line.
6. Query recent Event ID 4624 successful logon records and identify the logon type.
7. Query Event ID 4625 failed logon records if any exist; otherwise note that none were generated.
8. Repeat the queries with `wevtutil` to confirm the same records are visible through a different tool.
9. Explain why a 4688 event may be absent if the subcategory was not enabled.
10. Restore the original Process Creation audit setting at the end.

## Commands and Scripts

List and read events:

```powershell
# Purpose: show available channels and basic counts.
Get-WinEvent -ListLog Security, System, Application |
    Select-Object LogName, RecordCount, IsEnabled, MaximumSizeInBytes

# Purpose: read recent successful logon events.
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624
    StartTime = (Get-Date).AddHours(-2)
} -MaxEvents 5 | Select-Object TimeCreated, Id, ProviderName, Message |
    Format-List

# Purpose: count failed logon events in the same window.
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
    StartTime = (Get-Date).AddHours(-2)
} -ErrorAction SilentlyContinue | Measure-Object
```

Enable process auditing and read the result:

```powershell
# Purpose: record the original audit setting before changing it.
auditpol /get /subcategory:"Process Creation" | Out-File .\audit-before.txt

# Purpose: enable success auditing for process creation inside the VM.
auditpol /set /subcategory:"Process Creation" /success:enable

# Purpose: generate a known process creation event.
Start-Process -FilePath notepad.exe -ArgumentList 'C:\Lab\EventLogs\marker.txt'
Start-Sleep -Seconds 2
Get-Process -Name notepad | Stop-Process

# Purpose: query the newest process creation event.
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4688
    StartTime = (Get-Date).AddMinutes(-5)
} -MaxEvents 1 | Select-Object TimeCreated, Id, Message | Format-List

# Purpose: read the same channel with wevtutil.
wevtutil qe Security /c:3 /f:text /rd:true
```

## Expected Output

Illustrative channel listing:

```text
LogName      RecordCount IsEnabled MaximumSizeInBytes
-------      ----------- --------- ------------------
Security             812 True             20971520
System              1430 True             20971520
Application          640 True             20971520
```

Illustrative 4688 excerpt:

```text
TimeCreated : 11/25/2026 12:42:10 PM
Id          : 4688
Message     : A new process has been created.

              New Process ID: 0x2a10
              New Process Name: C:\Windows\System32\notepad.exe
              Token Elevation Type: %%1936
              Creator Process ID: 0x1834
              Process Command Line: notepad.exe C:\Lab\EventLogs\marker.txt
```

The token elevation type value indicates whether the process received a full or limited token, which connects to [[UAC-Behavior-Lab]]. Values are rendered as display strings such as `Type 2 (Limited token)` in many event viewers.

Illustrative `wevtutil` excerpt:

```text
Event[0]:
  Log Name: Security
  Event ID: 4688
  Time: 2026-11-25T12:42:10.3310000Z
  Computer: WIN11VM
```

Illustrative logon event identifiers:

```text
4624  An account was successfully logged on
4625  An account failed to log on
4634  An account was logged off
4672  Special privileges assigned to new logon
4688  A new process has been created
4697  A service was installed
4720  A user account was created
```

All counts, times, and process identifiers are examples.

## Technical Explanation

Windows logs are organised into channels such as Security, System, and Application. A channel stores records from one or more providers. A provider is the component that publishes events, for example `Microsoft-Windows-Security-Auditing`. `Get-WinEvent` filters by channel, identifier, provider, keywords, and time. Filtering on the server side with `-FilterHashtable` is faster than retrieving all records and filtering in PowerShell.

Whether an event is produced depends on audit policy. The Security channel does not record every process creation by default; the Process Creation subcategory must be enabled. `auditpol` reads and writes these subcategory settings. Other subcategories cover logon, account management, and object access.

A 4688 record includes the new process name, its identifier, the creator process identifier, and, when command-line auditing is enabled, the command line. This is the native Windows counterpart to Sysmon Event ID 1, but it carries fewer fields. Sysmon adds parent command lines, hashes, and integrity levels as shown in [[Sysmon-Process-Lab]].

```mermaid
flowchart TD
    A["Audit policy subcategory"] --> B{"Success auditing enabled?"}
    B -->|"no"| C["No 4688 record"]
    B -->|"yes"| D["Provider emits event"]
    D --> E["Written to Security channel"]
    E --> F["Get-WinEvent or wevtutil query"]
    F --> G["Analyst reads fields and correlates"]
```

## Security Analysis

Event logs are the primary source for reconstruction after an incident. Logon events show who accessed a system and how. Process events show what ran. Account management events show changes to the security configuration. Correlating these channels builds a timeline that can answer what happened and in what order.

Missing events are a common problem. If the relevant subcategory was disabled, the evidence was never created. If log retention is short, old events are overwritten. If an attacker clears the log, the gap is itself a signal, though Windows records log-clear events in some channels. An analyst should verify that logging is enabled and centrally collected before relying on it.

Time matters. Events from multiple systems can only be correlated if clocks are synchronised. Domain members normally use domain time, while standalone lab VMs may drift. Record the VM's time source when collecting evidence.

## Verification

- The three channels are listed with record counts.
- `auditpol` shows the original Process Creation setting in `audit-before.txt`.
- After enabling the subcategory, launching Notepad produces a 4688 event.
- The 4688 event contains the new process name and creator process identifier.
- Recent 4624 events are found in the Security channel.
- `wevtutil` returns records from the same channel.
- The Process Creation subcategory is restored to its original value.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Access is denied` reading Security events | PowerShell not elevated | Run the session as Administrator inside the VM |
| No 4688 events found | Process Creation auditing was disabled | Enable the subcategory and generate a new process |
| 4688 has no command line | Command-line auditing not enabled | Note the gap; use Sysmon for richer data |
| `auditpol` command not recognised | Running in PowerShell 7 with different path | Use `auditpol.exe` from `C:\Windows\System32` |
| `wevtutil` returns empty output | Wrong channel name or time window | Confirm the channel with `Get-WinEvent -ListLog` |
| Event times look wrong | VM clock drift | Check the system time and domain time source |

## Cleanup

1. Restore the original audit setting with `auditpol /set /subcategory:"Process Creation" /success:disable` if that was the recorded baseline.
2. Confirm with `auditpol /get /subcategory:"Process Creation"`.
3. Remove `C:\Lab\EventLogs` and any marker file.
4. Shut down the VM and restore the `eventlog-clean` snapshot.

## Review Questions

1. What is the difference between a log channel and an event provider?
2. Which audit subcategory controls Event ID 4688?
3. What extra fields does Sysmon Event ID 1 provide compared with 4688?
4. Why is server-side filtering with `-FilterHashtable` preferable?
5. Name two reasons an expected event might be missing.
6. Why is clock synchronisation important in an investigation?

## References

- [Windows Event Log — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft, current. Accessed 2026-11-25.
- [Get-WinEvent — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-windeven) — Microsoft, current. Accessed 2026-11-25.
- [auditpol — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol) — Microsoft, current. Accessed 2026-11-25.
- [wevtutil — Microsoft Learn](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil) — Microsoft, current. Accessed 2026-11-25.
- [Event ID 4688 — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) — Microsoft, current. Accessed 2026-11-25.
- [Event ID 4624 — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft, current. Accessed 2026-11-25.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://doi.org/10.6028/NIST.SP.800-92) — NIST, 2006. Accessed 2026-11-25.
