---
title: Inspect Windows Event Logs
aliases:
  - Windows Security Log Analysis
  - Event Viewer Lab
  - Logon Event Investigation
tags:
  - system-security
  - windows-hardening
  - logging
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inspect Windows Event Logs

> [!info]+ Key idea
>
> Windows event logs are the primary record of security-relevant activity on a host, and knowing how to query them turns scattered records into evidence. This lab generates harmless logon events, then finds and interprets them with Event Viewer and PowerShell.

## Lab Title

Inspect Windows Event Logs for Logon Activity on an Isolated Windows Virtual Machine.

## Objective

By the end of this lab you will be able to describe the main Windows event logs, enable the relevant audit subcategory, generate a successful and a failed logon, find the corresponding events with `Get-WinEvent`, interpret the fields of a logon event, filter by event ID and time, and export selected events for a report.

## Difficulty Level

Intermediate. You will change an audit setting, generate events, and query a large log, so careful filtering matters.

## Required Knowledge

An event log is a chronological record of significant system or application events. Windows stores logs in categories such as Application, System, and Security. The Security log records events such as logons and account changes when audit policy enables them. An event ID is a number identifying the event type: 4624 is a successful logon, 4625 is a failed logon, 4672 is the assignment of special privileges, and 4720 is the creation of a user account. A logon type describes how the logon occurred, for example type 2 for interactive or type 3 for network. Read [[Windows-Event-Logs]] and [[Host-Logging]] for the theory, and [[Time-Synchronization]] for why timestamps must be trustworthy.

## Required Tools

- VirtualBox or VMware Workstation Player.
- A Windows 11 23H2 or Windows Server 2022 evaluation VM on a host-only network, snapshot named `pre-eventlab`.
- An elevated PowerShell terminal.
- Cmdlets `Get-WinEvent`, `auditpol`, and Event Viewer (`eventvwr.msc`).
- Dummy account `labuser` with password `Lab-Only-Password-123`.

## Lab Environment

Use one isolated Windows VM on `192.168.56.0/24`. Generate only harmless logon attempts with dummy credentials. Take the snapshot before changing audit policy. Do not attempt to log in to any real system or collect logs from a machine you do not own.

## Network and System Architecture

The diagram shows how an action becomes an event and how the audit policy acts as a gate. If the gate is closed, no record exists.

```mermaid
flowchart TD
    ACTION["User logs on or fails to log on"]
    AUDIT["Audit policy: Logon subcategory"]
    SECLOG["Security event log"]
    QUERY["Get-WinEvent or Event Viewer"]
    EXPORT["Exported evidence report"]
    TIME["Time synchronization"]
    ACTION --> AUDIT
    AUDIT -- "enabled" --> SECLOG
    SECLOG --> QUERY
    QUERY --> EXPORT
    TIME --- SECLOG
```

The audit-policy gate in the diagram is the key idea: an empty Security log may mean auditing was never enabled, not that nothing happened.

## Safety Requirements

Changing audit policy affects what Windows records, so note the original setting and restore it during cleanup. Generating failed logons with a dummy account is harmless in the lab; never apply the same technique to a real account or external system. Keep the snapshot as the rollback path. Because log queries can return large result sets, always filter by event ID or time to avoid overwhelming the console.

## Initial System State

Start from the snapshot-ready VM, open elevated PowerShell, and check current audit settings:

```powershell
auditpol /get /subcategory:"Logon"
auditpol /get /subcategory:"Account Management"
```

These commands show whether success and failure are recorded for the Logon and Account Management subcategories. If both are set to No Auditing, events will not appear. Verification: record the current values so you can restore them. `# Example output on Windows 11 23H2 (illustrative): Logon Success and Failure enabled by default on many images.`

## Step-by-Step Procedure

1. Check and, if needed, enable success and failure auditing for the Logon subcategory.
2. Generate a failed logon using the dummy account with a deliberately wrong password.
3. Generate a successful logon with the correct dummy password or use an existing session event.
4. Open Event Viewer and locate events in the Security log.
5. Query events with `Get-WinEvent` filtered by ID 4624 and 4625.
6. Inspect the fields of one event, including time, user, and logon type.
7. Filter events by a time range and export them to a file.
8. Verify the exported report contains the expected event IDs.
9. Restore audit policy and clean up.

## Commands and Scripts

```powershell
# Purpose: enable success and failure auditing for logons if needed.
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /get /subcategory:"Logon"
```

`auditpol /set` changes the audit policy for a subcategory; the second command verifies it. Elevated privileges are required. Warning: changing audit policy affects the whole VM, so restore the original value during cleanup. This is safe on the isolated machine.

```powershell
# Purpose: generate a failed logon with a deliberately wrong password.
net use \\localhost\IPC$ "Wrong-Lab-Password" /user:labuser
```

`net use` attempts to connect to the local IPC share using a wrong password, producing a failed logon event. Because this is a dummy account on an isolated VM, the attempt is harmless. `labuser` and `Wrong-Lab-Password` are dummy values only. Do not repeat this against any real host. Verification: the command should fail, which is the desired outcome.

```powershell
# Purpose: open Event Viewer and browse the Security log visually.
eventvwr.msc
```

Event Viewer shows logs in a tree. Expand Windows Logs → Security and look for events with IDs 4624 and 4625 near the current time. Clicking an event reveals its General and Details tabs. No special privilege is needed to read the Security log in many configurations, but an elevated session guarantees access.

```powershell
# Purpose: query recent failed and successful logons with PowerShell.
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddHours(-1)} |
  Select-Object TimeCreated, Id, ProviderName, Message | Format-List
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624; StartTime=(Get-Date).AddHours(-1)} |
  Select-Object TimeCreated, Id, ProviderName | Format-Table -AutoSize
```

`Get-WinEvent -FilterHashtable` is the efficient way to query events: it filters at the log source rather than retrieving everything. `LogName` selects the Security log, `Id` selects the event ID, and `StartTime` limits the window to the last hour. `# Example output on Windows 11 23H2 (illustrative): a 4625 event with a time close to the failed net use command.`

```powershell
# Purpose: extract structured fields from a logon event.
$event = Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624; StartTime=(Get-Date).AddHours(-1)} |
  Select-Object -First 1
$event.Properties | Select-Object -First 8 | Format-Table -AutoSize
```

The `Properties` collection holds the event's structured fields. For event 4624, fields include the logon type, account name, and source network address. The exact indexes vary by Windows version, so inspect the values rather than memorising positions. Reading these fields requires access to the Security log; an elevated terminal is safest.

```powershell
# Purpose: export filtered events as evidence.
Get-WinEvent -FilterHashtable @{
  LogName='Security'; Id=4624,4625; StartTime=(Get-Date).AddHours(-1)
} | Export-Csv "$env:USERPROFILE\Documents\logon-events.csv" -NoTypeInformation
Import-Csv "$env:USERPROFILE\Documents\logon-events.csv" | Select-Object TimeCreated, Id | Format-Table -AutoSize
```

`Export-Csv` saves the matching events, and `Import-Csv` reads them back for verification. The `Id=4624,4625` syntax selects either ID. Verification: the imported table should show at least one 4625 event from your failed attempt and likely one or more 4624 events from normal activity.

## Expected Output

After enabling auditing and running the failed logon, `Get-WinEvent` should return a 4625 event with a timestamp close to the attempt. Successful logon events with ID 4624 should also be present from ordinary session activity. Event Viewer should show the same events visually. The exported CSV should contain both event IDs. If the VM had auditing enabled originally, you may not need to change anything; note that in your findings. Exact messages and field order vary by Windows version, so treat quoted examples as illustrative.

## Technical Explanation

Windows event logging separates recording from querying. The audit policy decides which actions generate records; the Event Log service stores them; and tools such as Event Viewer and `Get-WinEvent` read them. This means a missing event has two possible causes: the action did not happen, or the policy did not record it. Checking audit policy first, as this lab does, avoids the mistake of concluding that a quiet log proves no activity.

`Get-WinEvent` with a filter hashtable is preferred over retrieving all events and filtering in PowerShell because it asks the log service to do the work, which is much faster on large logs. Event IDs provide the first level of classification, but meaningful interpretation requires the structured fields. For a logon event, the target account, logon type, source address, and timestamp together tell you who connected, from where, and how. A type 3 network logon at an unusual hour from an unexpected address is far more interesting than a routine type 2 interactive logon at the console.

Security logs support accountability and detection, two recurring themes in this series. They are also sensitive: they record account names and source addresses, so protect them and forward copies to a central collector in real environments. Because local logs can be cleared by an attacker with administrative rights, centralisation and time synchronization are important, as discussed in [[Host-Logging]] and [[Endpoint-Telemetry]]. This lab focuses on the hands-on query technique; the deeper evidence-handling theory belongs in Module 6 and, later, in the digital forensics domain (referenced as `09-Digital-Forensics/` in plain text, since that vault domain is currently empty).

## Verification Procedure

Verify that the audit change worked and that evidence was captured:

```powershell
auditpol /get /subcategory:"Logon"
Import-Csv "$env:USERPROFILE\Documents\logon-events.csv" | Group-Object Id | Select-Object Name, Count
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddHours(-1)} | Measure-Object | Select-Object Count
```

The audit policy should still be enabled for success and failure while you are collecting evidence. The grouped count should include both 4624 and 4625 entries. The final count should be at least one for 4625. If the counts are zero, confirm the failed logon command actually ran and that you are querying the correct time window.

## Common Errors

- Querying the Security log without the right audit subcategory enabled and assuming the log is empty because nothing happened.
- Using `Get-EventLog` instead of `Get-WinEvent` for the Security log; the older cmdlet has limitations.
- Filtering by a time window that excludes the event you just generated.
- Treating the `Message` field as stable; its wording changes between Windows versions, so prefer structured `Properties`.

## Troubleshooting

If no events appear, re-run `auditpol /get` and enable the subcategory if needed, then generate another failed logon. If access to the Security log is denied, use an elevated terminal. If `Get-WinEvent` returns a large result, tighten `StartTime` or add more filter keys. If the CSV export fails, check that the Documents path is writable. The snapshot restores audit policy if you cannot determine the original value.

## Security Observations

Event logs turn actions into evidence, but only when auditing is configured and logs are reviewed. Useful signals include repeated 4625 failures suggesting credential guessing, a 4672 event granting special privileges to an unexpected account, and a 4720 event showing a new account. Correlating these with process and service evidence gives a fuller picture than any single log. The main limitation is that a local administrator can clear or tamper with the local log, so centralised collection is essential. These practices are expanded in [[Windows-Event-Logs]], [[Host-Logging]], and [[Security-Objectives-CIA-Triad]] accountability.

## Cleanup Procedure

Restore the audit policy if you changed it, remove the exported evidence, and restore the snapshot:

```powershell
# Substitute the original values you recorded at the start:
auditpol /set /subcategory:"Logon" /success:disable /failure:disable
auditpol /get /subcategory:"Logon"
Remove-Item "$env:USERPROFILE\Documents\logon-events.csv" -ErrorAction SilentlyContinue
```

Only run the disable command if the original value was No Auditing; otherwise restore the values you recorded. The final `auditpol /get` verifies the restored state. Then shut down the VM and restore the `pre-eventlab` snapshot to remove all generated events and policy changes. Do not leave modified audit policy in the VM.

## Questions

1. Why can a Security log be empty even when activity occurred?
2. What is the difference between event ID 4624 and 4625?
3. Why is `Get-WinEvent` with a filter hashtable preferred over retrieving all events?
4. Which structured fields of a logon event help identify a suspicious connection?
5. Why is centralised log collection important if local logs already exist?

## References

- [Microsoft Learn: Windows Event Logs](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: auditpol](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol) — Microsoft. Accessed 2026-11-23.
- [Microsoft Learn: Audit Logon events](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft, event 4624 documentation. Accessed 2026-11-23.
- [Microsoft Learn: Event 4625](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) — Microsoft. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
