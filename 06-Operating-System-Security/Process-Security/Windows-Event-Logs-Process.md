---
title: Windows Event Logs for Process Security
aliases:
  - Windows Event Logs Process
tags:
  - operating-system-security
  - process-security
  - windows-tools
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Event Logs for Process Security

> [!info]+ Key idea
>
> Windows Event Logs are the built-in record of system activity. They provide process creation, logon, and policy events without extra software, but they lack detail unless auditing is configured. Sysmon fills the gaps for deep process monitoring.

## Introduction

Windows has recorded events since the early NT systems. The logs are stored as structured records with an identifier, a level, a timestamp, a source, and fields specific to the event. Administrators read them with Event Viewer or PowerShell.

For process security, several logs matter. The Security log records process creation when auditing is enabled, along with logon events that give identity context. The System log records service changes. The Application log records program errors. Sysmon, if installed, writes to its own Operational log; see [[Sysmon-Process]].

This note explains the log structure, how to enable the relevant auditing, which event identifiers matter, and how to query the logs with PowerShell. All examples run in a lab virtual machine.

## Log Structure and Channels

Windows logs are grouped into channels. Common channels include:

- Application. Events from programs.
- System. Events from Windows components and drivers.
- Security. Audit events such as logons and process creation.
- Setup. Installation events.
- Forwarded Events. Events collected from other machines.
- Microsoft-Windows-Sysmon/Operational. Sysmon events, if installed.
- Microsoft-Windows-PowerShell/Operational. PowerShell activity, if enabled.

Each event has an identifier that names its type. The same identifier can appear in different channels with different meanings, so always specify the log when searching.

## Enabling Process Creation Auditing

By default, Windows may not record command lines for process creation. Enable it through Group Policy in a lab.

The policy path is Computer Configuration, Windows Settings, Security Settings, Advanced Audit Policy Configuration, Detailed Tracking, Audit Process Creation. Enable success. Then enable the setting "Include command line in process creation events" under Computer Configuration, Administrative Templates, System, Audit Process Creation.

After policy refresh, new events appear in the Security log. A command that forces a policy refresh:

```cmd
gpupdate /force
```

`gpupdate` applies Group Policy. `/force` reapplies all settings. The expected output is a short confirmation. This requires administrator privilege. In a standalone lab, use the Local Group Policy Editor instead of domain policy.

> [!note]+
>
> Enabling command-line auditing increases log volume and may capture sensitive data. Plan retention and access controls before enabling it widely.

## Important Event Identifiers

| ID | Log | Meaning | Security use |
|---|---|---|---|
| 4688 | Security | A process was created | Parent and child identity, command line |
| 4689 | Security | A process exited | Lifecycle correlation |
| 4624 | Security | An account logged on | Identity context |
| 4625 | Security | A logon failed | Brute-force detection |
| 4672 | Security | Special privileges assigned | Privilege escalation signal |
| 4697 | Security | A service was installed | Persistence |
| 4698 | Security | A scheduled task was created | Persistence |
| 1102 | Security | The audit log was cleared | Anti-forensics |
| 7045 | System | A service was installed | Persistence, older channel |
| 1 | Sysmon | Process creation | Rich detail, command line, hash |
| 10 | Sysmon | Process accessed | Injection preparation |

Event 4688 is the core process event. Important fields include `New Process Name`, `Command Line`, `Parent Process Name`, `Subject User Name`, and integrity information when available. The parent field is derived from the kernel's creator record at creation time. See [[Parent-and-Child-Processes]].

Event 4624 provides logon context. Correlating a process creation with the user's logon session helps distinguish interactive activity from remote or service activity.

Event 1102 is important because an attacker who clears the audit log creates this event. A cleared log on a system that should be logging is a strong signal.

## Querying Logs

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4688
} -MaxEvents 10 | Select-Object TimeCreated, Id, Message
```

`Get-WinEvent` reads events. `FilterHashtable` selects the Security log and event 4688. `MaxEvents` limits the result. The expected output is a list of process creation events with detailed messages. Reading the Security log usually requires administrator privilege.

To search by time range:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4688
    StartTime=(Get-Date).AddHours(-2)
} | Select-Object TimeCreated, Message
```

`StartTime` limits the query to the last two hours. `Get-Date` returns the current time and `AddHours` subtracts two. The expected output is events from that window. Filtering by time is much faster than retrieving all events.

To find log clear events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=1102
} -MaxEvents 5
```

The expected output is up to five log-clear events. An empty result is normal on a healthy lab machine.

To export events:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4688,4624,4672
} | Export-Csv C:\Lab\security-events.csv -NoTypeInformation
```

The expected result is a CSV file. Use a lab path and treat the contents as sensitive.

## The Event Correlation Diagram

```mermaid
flowchart TD
    A["Logon event 4624"] --> B["User session"]
    B --> C["Process creation 4688"]
    C --> D["Privilege event 4672"]
    D --> E["Service or task event"]
    E --> F["Log cleared 1102"]
    C --> G["Correlated timeline"]
    D --> G
    E --> G
    F --> G
```

The diagram shows how separate events form one story. A defender starts from one event and walks the chain. A single 4688 record is hard to judge; the chain gives context.

## Security Analysis

Process creation with command line is the most valuable addition. It reveals encoded commands, unusual arguments, and living-off-the-land activity. Without it, a process name is nearly useless for detection.

Logon events provide identity context. A process created in a logon session that started minutes earlier from a remote address is different from one created in a session that has existed for days.

Privilege events reveal escalation. Event 4672 indicates special privileges assigned to a new logon. Follow it with high-integrity process creation for a complete picture. See [[Privilege-Escalation-Process]].

Log clearing is anti-forensics. Event 1102 should be rare and always investigated.

## Limitations

Standard logs lack memory and thread telemetry. They cannot show injection directly. Sysmon or an endpoint agent is needed for that. See [[Sysmon-Process]] and [[EDR-Telemetry]].

Command lines are not enabled by default. Without the policy described above, event 4688 exists but lacks the most useful field.

Logs are local by default. An attacker with administrative rights can clear them. Forward events to a central collector quickly. See [[Process-Monitoring-Architecture]].

Volume can be high. Filtering by event identifier and time is essential for useful queries.

## Common Mistakes and Misconceptions

Event identifiers are channel-specific. ID 1 in Sysmon means process creation; ID 1 in another log means something else. Always include the log name.

`Get-WinEvent` may return no events because the log is empty, auditing is disabled, or the query is wrong. Check the log name and identifier before concluding.

A process exit event does not prove the process completed normally. It records termination by any means. See [[Process-States-and-Lifecycle-OS]].

## Additional Lab Exercise

In an isolated Windows virtual machine, enable process creation auditing with command line through Local Group Policy. Run `gpupdate /force`, start Notepad, and query event 4688. Confirm that the command line field is present. Then check event 4624 for a recent logon and event 4672 for privileges. Export the events to CSV and build a short timeline. Disable the audit setting afterwards if it was not already enabled.

## Advanced Perspective

Windows Event Forwarding lets a collector subscribe to events from many machines. It is built into Windows and requires no additional agent, which makes it attractive for organisations with strict software policies. The Forwarded Events channel on the collector holds the received records.

Event IDs can be mapped to MITRE ATT&CK techniques. A detection engineering team maintains this mapping so that coverage can be measured. A gap in mapping often reveals a gap in collection.

Advanced Query Language in Event Viewer and `Get-WinEvent` supports XPath filtering. Structured filtering is faster than post-filtering with `Where-Object`, especially on large logs. Learn XPath for production queries and use simple filters for lab work.

## Historical Background

Windows NT introduced the Event Log service as a central place for system, application, and security records. Early versions supported a small set of event types and were mostly used for troubleshooting. Security auditing was limited and often disabled.

Later versions added advanced audit policy, which split auditing into many subcategories such as Detailed Tracking, Logon, and Object Access. This gave administrators finer control over what was recorded. The addition of command-line capture for process creation was a major improvement for security teams, because it turned a process name into meaningful evidence.

Windows Event Forwarding added central collection using only built-in components. This mattered for organisations that could not install third-party agents. Modern versions also support XPath filtering and structured event data, which makes automated analysis practical.

## Working with Event XML

Every Windows event can be viewed as XML. The message text is a formatted version of structured fields. Automated analysis is more reliable when it uses the fields rather than parsing the message.

```powershell
$e = Get-WinEvent -FilterHashtable @{
    LogName='Security'
    Id=4688
} -MaxEvents 1
$e.ToXml()
```

`ToXml` prints the event as XML. The expected output is a block with a system section and an event data section. Fields such as `NewProcessName`, `CommandLine`, and `ParentProcessName` appear as named data elements. Reading XML is more work than reading the message, but it avoids mistakes when field order changes.

To access a field directly:

```powershell
$e.Properties | Select-Object -First 10 Name, Value
```

`Properties` lists the event data fields. The expected output is a table of names and values. Field order depends on the event version, so name-based access is safer when available.

## Retention and Forwarding

Local logs have limited size. When they fill, Windows overwrites older records unless the policy is configured to archive. An attacker who wants to hide activity may deliberately generate noise to force overwriting.

Configure retention based on your organisation's requirements and forward events to a collector. A central store should be protected with different credentials from the endpoints, so a compromised administrator account on one machine cannot erase the central record.

Windows Event Forwarding uses a subscription model. A collector subscribes to specific event identifiers from source computers. The source computers send events to the Forwarded Events channel on the collector. This needs no additional agent, which makes it useful in restricted environments.

## Common Mistakes and Misconceptions Revisited

Enabling audit policy does not retroactively populate logs. Only new events are recorded. Plan ahead of an investigation.

`Get-WinEvent` may fail with an access denied error when reading the Security log without elevation. Use an elevated PowerShell session in the lab.

A cleared log does not necessarily mean an attacker acted. Software installations and maintenance can clear logs legitimately. Investigate the surrounding events before concluding.

## Additional Lab Exercises

In an isolated Windows virtual machine, complete these exercises. First, enable process creation auditing with command line and confirm an event appears for a harmless program. Second, view the event as XML and identify the structured fields. Third, query events from a two-hour window and export them to CSV. Fourth, examine the log size and retention settings in Event Viewer. Restore the original audit settings afterwards.

## Defensive Checklist

- Enable process creation auditing with command lines through policy.
- Monitor logon, privilege, service, and scheduled task events alongside process creation.
- Alert on log clearing events.
- Use structured fields rather than message text in automation.
- Forward events to a protected central collector.
- Set retention to meet investigative and compliance needs.
- Record which audits are enabled so coverage gaps are visible.

## Comparing Log Sources

Different logs answer different questions. The Security log is authoritative for logons, privilege assignment, and audit policy events. The System log is best for service and driver changes. The Application log holds program errors that may explain a crash. Sysmon is best for detailed process and memory activity. PowerShell logs are best for script content.

An investigation usually starts in one log and moves to others. A suspicious process creation in event 4688 leads to a logon event for the user, then to a service installation event, then to a PowerShell script block event. Building that chain is the analyst's core task.

## Building a Timeline

Start from the earliest event of interest and sort forward. Include logon events, process creation, privilege events, service or task changes, and log clearing. Add the user and machine to each row.

Gaps are meaningful. A long gap between a logon and the first process may mean the user was idle, or it may mean logging was disabled for a period. Check the log's health records before assuming the gap is benign.

End the timeline at the point where activity stops or where containment began. Record what evidence exists after that point. An incident report should say what was observed and what could not be observed.

## Practice Questions

1. Which policy setting adds command lines to process creation events?
2. Why should event 1102 be investigated?
3. How do logon events improve the interpretation of process creation events?
4. Why is XPath filtering preferable to post-filtering with `Where-Object`?

Answer these from the note before continuing.

## Key Takeaways

Built-in logs give breadth; Sysmon gives depth. Use both where possible.

Enable command-line auditing before you need it, because audit policy is not retroactive.

Correlate process creation with logon, privilege, and persistence events.

## Final Note on Scope

All commands in this note use lab virtual machines. Enabling audit policy changes system behaviour and log volume, so restore settings after an exercise. Handle exported events as sensitive data because they contain user names and command lines. Record what you observed, including any events that did not appear, since absence of expected events often reveals a configuration gap.

## Summary

Windows Event Logs provide built-in records of process creation, logon, privilege assignment, and log clearing. Enable process creation auditing with command lines through policy. Query with `Get-WinEvent` using a log name, identifiers, and a time range. Correlate events 4624, 4688, 4672, and 1102 into a timeline. Standard logs lack memory and thread detail, so pair them with Sysmon or endpoint telemetry and forward records centrally.

## References

- [Windows Event Log — Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft. Accessed 2026-11-25.
- [Audit Process Creation — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-process-creation) — Microsoft. Accessed 2026-11-25.
- [Get-WinEvent — Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-winevent) — Microsoft. Accessed 2026-11-25.
- [Event 4688 — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) — Microsoft. Accessed 2026-11-25.
- [Windows Event Forwarding — Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/threat-protection/use-windows-event-forwarding-to-assist-in-intrusion-detection) — Microsoft. Accessed 2026-11-25.
- [Sysmon — Microsoft Learn](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: T1562.002 Impair Defense: Disable Windows Event Logging](https://attack.mitre.org/techniques/T1562/002/) — MITRE. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AU-2 Event Logging](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
