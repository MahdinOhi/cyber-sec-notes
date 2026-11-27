---
title: Windows Event Logs Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - windows
  - event-logs
  - forensics
url: https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil
related_modules:
  - 02-System-Security/
  - 06-Operating-System-Security/
  - 09-Digital-Forensics/
  - 15-References-and-Resources/
---

# Windows Event Logs Cheat Sheet

> [!info]+ Key idea
>
> Windows Event Logs are structured records of operating system and application activity. An investigator queries channels such as Security, System, and Application by time, provider, event ID, and level.

## 1. Topic and Purpose

Windows logs are stored in channels rather than plain text files. The main channels are Application, System, Security, Setup, and Forwarded Events. Applications and services can add their own channels under Applications and Services Logs. Each record contains a provider name, event ID, level, timestamp, computer, user, and event data.

This cheat sheet covers Event Viewer, the `wevtutil` command, and PowerShell's `Get-WinEvent` with `FilterHashtable` and XPath queries. It lists selected event IDs commonly seen in labs, with the important caveat that IDs can change between Windows versions and provider updates. It also covers output formats, errors, troubleshooting, and log security.

Formal timeline work belongs in `09-Digital-Forensics/Log-Analysis/`. Service troubleshooting belongs in [[Windows-Administration-Cheat-Sheet]].

> [!note]+ Verify event IDs
>
> Event IDs are provider-specific. The IDs in this sheet are common examples, not a complete or guaranteed mapping. Confirm each ID against Microsoft documentation for the target Windows version.

## 2. Prerequisites

- A Windows lab machine with local administrator rights.
- Event Viewer, Command Prompt, and PowerShell available.
- Familiarity with [[PowerShell-Cheat-Sheet]].
- A recorded system time zone, because event timestamps are stored in UTC and displayed in local time.

## 3. Command Summary

| Tool | Purpose | Basic syntax |
|---|---|---|
| Event Viewer | Graphical log viewer | `eventvwr.msc` |
| `wevtutil el` | List event channels | `wevtutil el` |
| `wevtutil qe` | Query events from a channel | `wevtutil qe Security /c:10 /f:text` |
| `wevtutil gli` | Get log information | `wevtutil gli Security` |
| `wevtutil cl` | Clear a log, lab only | `wevtutil cl Application` |
| `Get-WinEvent` | Query logs with objects | `Get-WinEvent -LogName System -MaxEvents 20` |
| `Get-WinEvent -FilterHashtable` | Structured filtering | `Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624}` |
| `Get-WinEvent -FilterXPath` | XPath filtering | `Get-WinEvent -LogName System -FilterXPath "*[System[Level=2]]"` |
| `Get-WinEvent -ListLog` | List logs | `Get-WinEvent -ListLog * -Force` |
| `Export-Csv` | Export results | `Get-WinEvent -LogName System -MaxEvents 10 | Export-Csv events.csv -NoTypeInformation` |

## 4. Syntax and Parameters

### Channels and logs

| Channel | Content |
|---|---|
| Application | Application-reported events |
| System | Operating system component events |
| Security | Audit events such as logon and account management, requires audit policy |
| Setup | Setup and installation events |
| Forwarded Events | Events collected from other systems |
| Microsoft-Windows-Sysmon/Operational | Present only when Sysmon is installed |

`Get-WinEvent -ListLog *` lists all logs, including many application channels. The `Security` channel can be empty if audit policies are not enabled.

### Event record fields

| Field | Meaning |
|---|---|
| ProviderName | Component that wrote the event |
| Id | Provider-specific event identifier |
| Level | Severity such as Error, Warning, or Information |
| TimeCreated | Creation time, displayed in local time |
| MachineName | Computer that generated the event |
| UserId | Security identifier of the related user, when present |
| Message | Formatted description |
| Properties | Structured event data |

A record is an object in PowerShell. `Get-WinEvent -MaxEvents 1 | Format-List *` reveals all available properties.

### Selected event IDs

| ID | Common meaning |
|---:|---|
| 4624 | An account was successfully logged on |
| 4625 | An account failed to log on |
| 4634 | An account was logged off |
| 4647 | User initiated logoff |
| 4688 | A new process was created, when process audit is enabled |
| 4697 | A service was installed |
| 4698 | A scheduled task was created |
| 4700 | A scheduled task was enabled |
| 4720 | A user account was created |
| 4722 | A user account was enabled |
| 4723 | An attempt was made to change an account password |
| 4732 | A member was added to a security-enabled local group |
| 1102 | The audit log was cleared |
| 7045 | A service was installed, from the System channel |

Logon type matters. Type 2 is an interactive logon, type 3 is a network logon, type 4 is a batch logon, type 5 is a service, type 7 is an unlock, type 8 is a network cleartext logon, type 9 is a new credentials logon, and type 10 is a remote interactive logon such as RDP. These values are part of Windows audit documentation and should be confirmed for the target version.

### `Get-WinEvent` filters

`-LogName` selects a channel. `-MaxEvents` limits output. `-StartTime` and `-EndTime` restrict the window. `-FilterHashtable` accepts keys such as `LogName`, `ProviderName`, `Id`, `Level`, `StartTime`, and `EndTime`. Multiple values can be supplied as arrays. `-FilterXPath` accepts an XPath expression for advanced filtering.

```powershell
Get-WinEvent -LogName Security -MaxEvents 20
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624,4625; StartTime=(Get-Date).AddHours(-2)}
Get-WinEvent -LogName System -FilterXPath "*[System[Level=2]]" -MaxEvents 10
```

`-FilterHashtable` is faster than piping all events to `Where-Object` because the filter is applied by the event log service.

`Level` values are 1 for Critical, 2 for Error, 3 for Warning, 4 for Information, and 5 for Verbose.

### `wevtutil`

`wevtutil el` lists channels. `wevtutil qe CHANNEL /c:N /f:text` queries N events in text format; `/f:xml` produces XML. `/rd:true` reads newest first. `wevtutil gli CHANNEL` shows file path, size, and record count. `wevtutil cl CHANNEL` clears a log and must be used only in a controlled lab because it destroys records.

```cmd
wevtutil el | findstr /i "security"
wevtutil qe Security /c:5 /rd:true /f:text
wevtutil gli Security
```

### Export and formatting

`Select-Object` chooses properties. `Export-Csv -NoTypeInformation` writes a CSV without the type header. `ConvertTo-Json` creates structured output. Keep formatting cmdlets at the end of a pipeline.

```powershell
Get-WinEvent -LogName Security -MaxEvents 50 |
  Where-Object Id -eq 4625 |
  Select-Object TimeCreated,Id,ProviderName,Message |
  Export-Csv C:\Lab\failed-logons.csv -NoTypeInformation
```

## 5. Practical Examples

### Example 1 — Find failed logons in the last two hours

```powershell
Get-WinEvent -FilterHashtable @{
  LogName = 'Security'
  Id = 4625
  StartTime = (Get-Date).AddHours(-2)
} | Select-Object TimeCreated,Id,Message
```

Purpose: list failed logon events. Prerequisites: audit policy that records logon failures. Output: a table with time, ID, and message.

### Example 2 — Find successful remote interactive logons

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} |
  Where-Object { $_.Message -match 'Logon Type:\s*10' } |
  Select-Object TimeCreated,Id,Message
```

This filters type 10 events by searching the message text. A structured alternative is to read the `TargetLogonType` property where available.

### Example 3 — List installed services from the System channel

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; Id=7045} -MaxEvents 20 |
  Select-Object TimeCreated,ProviderName,Message
```

Service installation events can be useful when investigating persistence in a lab. Treat an event as an indicator and confirm with `Get-Service`.

### Example 4 — Check whether the Security log was cleared

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=1102} -MaxEvents 5
```

Event 1102 records log clearing. Its absence does not prove the log was never cleared; an attacker with sufficient access may have used other techniques.

### Example 5 — Query from Command Prompt

```cmd
wevtutil qe System /c:10 /rd:true /f:text
```

This prints the ten newest System events as text. It works without PowerShell, which is useful in a limited lab environment.

## 6. Output Format

Illustrative text output from `wevtutil qe`:

```text
Event[0]:
  Log Name: System
  Source: Service Control Manager
  Event ID: 7045
  Level: Information
  Time: 2026-11-27T10:00:00.0000000Z
  A service was installed in the system.
```

Illustrative PowerShell table:

```text
TimeCreated           Id  ProviderName
-----------           --  ------------
11/27/2026 10:00:00   4625 Microsoft-Windows-Security-Auditing
```

All values are synthetic and shown for format only. No live log was read in this environment.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `No events found` | No matching events or audit policy disabled | Widen the time window and check audit policy |
| Access denied reading Security | Not elevated | Run an elevated lab session |
| `Get-WinEvent : The log name ... does not exist` | Wrong channel name | List logs with `Get-WinEvent -ListLog *` |
| FilterHashtable type mismatch | Wrong value type for a key | Use arrays for Id and DateTime objects for time keys |
| XPath query fails | Invalid XPath or namespace | Use a simple XPath and build up complexity |
| Timestamps differ from expectation | UTC stored, local time displayed | Record the time zone and convert explicitly |
| Export-Csv produces one long line | Formatting cmdlet used before export | Move `Format-Table` out of the pipeline |
| Event ID meaning differs | Version or provider change | Confirm against Microsoft docs for the target version |

## 8. Troubleshooting

1. Confirm the channel exists with `Get-WinEvent -ListLog`.
2. Check whether the channel has any events with `-MaxEvents 5`.
3. Confirm the time zone and widen the time window.
4. Check audit policy if Security events are missing.
5. Use a simple filter first, then add keys.
6. Inspect one full record with `Format-List *` to learn its properties.
7. Use `-Verbose` to see how `Get-WinEvent` resolves a filter.
8. Export a small set to CSV for offline review with synthetic data only.
9. Record the query, channel, window, and result in the lab notes.

## 9. Security Considerations

- Event logs can be cleared or tampered with. Event 1102 records clearing, but a determined attacker may target the log service itself.
- Forward events to a collector in a real environment so local deletion does not erase the record.
- Protect log files with permissions and monitor for changes.
- A single event ID is an indicator, not proof. Correlate user, time, source, and process.
- Do not paste real usernames, SIDs, or IP addresses into notes. Use synthetic lab identities.
- Event messages are formatted from event data and can contain unusual strings. Treat them as untrusted text.
- `wevtutil cl` is destructive. Use it only when a lab exercise explicitly requires a clean log.
- Preserve original logs and work on copies when performing analysis.

## 10. Related Notes

- [[Windows-Administration-Cheat-Sheet]] — service and account management.
- [[PowerShell-Cheat-Sheet]] — object pipeline and filtering.
- [[Active-Directory-Cheat-Sheet]] — domain logon events.
- [[Sysinternals-Cheat-Sheet]] — Sysmon event generation.
- [[Linux-Logs-Cheat-Sheet]] — Linux log comparison.

## 11. Building a Simple Timeline

A timeline puts events from several channels into one order. Start by choosing a narrow window, then query each relevant channel for that window. Use the same sort direction everywhere. `Get-WinEvent` with `-FilterHashtable` and a `StartTime` is efficient for this task.

```powershell
$start = Get-Date "2026-11-27 09:00"
$end   = Get-Date "2026-11-27 10:00"
Get-WinEvent -FilterHashtable @{LogName='Security'; StartTime=$start; EndTime=$end} |
  Sort-Object TimeCreated |
  Select-Object TimeCreated,Id,ProviderName
```

Purpose: collect security events in chronological order. Prerequisites: readable Security channel. Output: a sorted table. Error handling: an empty result means no matching records or an audit policy gap. Security: use synthetic times and hosts. Code validation: `NOT_TESTED`.

Add System and Application events with separate queries, then merge the results in the report. Keep the channel name beside each row because the same event ID can mean different things in different providers. Include the time zone in the timeline heading. A reader who knows the time zone can compare the timeline with records from another host.

## References

- [wevtutil documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Windows Event Log documentation](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Audit Policy documentation](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-policy) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
