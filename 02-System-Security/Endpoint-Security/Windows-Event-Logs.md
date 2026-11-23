---
title: Windows Event Logs
aliases:
  - Windows Event Log Channels
  - Security Event IDs
tags:
  - system-security
  - endpoint-security
  - windows
  - logging
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Windows Event Logs

> [!info]+ Key idea
>
> Windows Event Logs are the operating system's structured record of significant events: logons, process creation, policy changes, and application activity. For endpoint security the essential channels are Security, PowerShell Operational, and (if deployed) Sysmon Operational. Knowing which event ID answers which question turns a flood of records into evidence.

## Channels and where they live

Windows organises events into channels (formerly "logs"). The main channels for endpoint security are:

| Channel (log name) | Contains | Typical use |
|---|---|---|
| Security | Logons, account management, process creation, policy changes, object access | Authentication and execution investigations |
| System | Service and driver events, boot events | Service changes, driver loads, boot problems |
| Application | Application errors and warnings | Software failures, some application security events |
| Microsoft-Windows-PowerShell/Operational | PowerShell module and script-block events | Detecting malicious scripting |
| Microsoft-Windows-Sysmon/Operational | Sysmon events when installed | Detailed process, file, registry, DNS telemetry |
| Microsoft-Windows-Windows Defender/Operational | Defender detections and scan events | Antivirus investigation |
| ForwardedEvents | Events collected from other machines via Windows Event Forwarding | Central collection on a log collector |

`Get-WinEvent -ListLog *` enumerates the channels on a host. The name you pass to PowerShell is the log name, not the display name shown in Event Viewer.

> [!note]+ De-duplication
>
> This note focuses on the event IDs and query commands an endpoint investigator uses. How to design a logging policy, configure auditing, rotate and retain logs, and forward them is covered in [[Host-Logging]] in this module and Module 2's [[Logging-and-Auditing]]. For Sysmon's own events and configuration, see [[Sysmon]].

Assumptions: Windows 11 23H2 or Windows Server 2022; elevated PowerShell for Security-log queries; PowerShell 5.1 or 7. Enable the relevant audit policies first — an event ID that is not enabled produces no records.

## The event IDs that matter most

### Logon events: 4624 and 4625

Event ID 4624 records a successful logon; 4625 records a failed logon. Both live in the Security channel. Important fields include:

- Logon Type: 2 = interactive (at the console), 3 = network (for example accessing a share), 4 = batch (scheduled task), 5 = service, 10 = remote interactive (RDP), 11 = cached interactive.
- Target User Name and Target Domain Name: the account that logged on.
- Ip Address and Ip Port: where the logon came from (often absent for local logons).
- Logon ID: a value that can be used to correlate a logon with other events in the same session.
- Authentication Package: NTLM or Kerberos, which matters for detecting legacy authentication.

A failed-logon storm (many 4625 events) may indicate password spraying or brute force. A type 3 logon from an unexpected host may indicate lateral movement. Correlate with process-creation events in that logon session to see what the account did.

### Process creation: 4688

Event ID 4688 in the Security channel records a new process: creator and target process names, the account, and optionally the full command line. It requires the "Audit Process Creation" subcategory (under Detailed Tracking) to be enabled. Including the command line is a separate setting — Group Policy's "Include command line in process creation events", or the registry value `ProcessCreationIncludeCmdLine_Enabled` under `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Audit`. Without it, 4688 tells you that PowerShell ran but not what it was told to do.

4688 is the native alternative to Sysmon Event ID 1. Sysmon is richer (parent command line, hashes, process GUID), but 4688 is available without installing anything. See [[Sysmon]] for a comparison of fields.

### PowerShell: 4103 and 4104

These events live in `Microsoft-Windows-PowerShell/Operational`:

- Event ID 4103 (Module Logging): records that module logging is enabled and logs pipeline execution details for selected modules, including command invocations and some script content.
- Event ID 4104 (Script Block Logging): records the full text of a script block when it is compiled or invoked. It is the most valuable PowerShell event for detecting obfuscated or downloaded scripts.

PowerShell 5.0 and later also has "protected event logging" to encrypt sensitive event content, and transcription can write session transcripts to a file or share. Script block logging can generate sensitive data (passwords passed as arguments), so protect the log and restrict access.

### Other useful IDs

| ID | Meaning | Use |
|---|---|---|
| 1102 | Audit log cleared | Strong indicator of anti-forensics |
| 4720 / 4722 / 4725 / 4726 | Account created / enabled / disabled / deleted | Unauthorised account activity |
| 4732 | Member added to a security-enabled local group | Privilege escalation, e.g. added to Administrators |
| 7045 | A service was installed | Persistence ([[Persistence-Detection]]) |
| 4697 | A service was installed (Security log variant) | Persistence |
| 4698 / 4702 | Scheduled task created / updated | Persistence |
| 4656 / 4663 | Handle requested / object accessed | Sensitive file or LSASS access |
| 4616 | System time changed | Anti-forensics or misconfiguration |

## Auditing policy: making the events exist

Events are produced only if the corresponding audit subcategory is enabled. The main tool is `auditpol` (Audit Policy command-line tool).

```cmd
:: Requires: elevated Command Prompt
:: Purpose: check and enable key audit subcategories
auditpol /get /category:"Logon/Logoff"
auditpol /get /category:"Detailed Tracking"
auditpol /set /subcategory:"Process Creation" /success:enable
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

`auditpol /get /category:"..."` shows current settings for a category. `/set /subcategory:"Process Creation" /success:enable` turns on successful process-creation auditing, which produces 4688. The Logon subcategory with success and failure enabled produces 4624 and 4625.

Expected output (illustrative):

```text
Logon                        Success and Failure
Logoff                       Success
...
Process Creation             Success
```

If `auditpol` reports "Access is denied", run elevated. If a subcategory name differs, list all with `auditpol /get /category:*` and copy the exact name. In domain environments these settings normally come from Group Policy; a local change may be overwritten at the next policy refresh. Record the effective value with `auditpol /get` after any change.

PowerShell script block logging can be enabled by Group Policy ("Turn on PowerShell Script Block Logging") or by registry:

```powershell
# Requires: elevated PowerShell; lab only
# Purpose: enable PowerShell script block logging and verify
$base = 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
New-Item -Path $base -Force | Out-Null
New-ItemProperty -Path $base -Name EnableScriptBlockLogging -Value 1 -PropertyType DWord -Force | Out-Null
Get-ItemProperty -Path $base | Select-Object EnableScriptBlockLogging
```

`New-Item -Force` creates the policy key if absent. `New-ItemProperty -PropertyType DWord -Value 1` sets the enabling value; `-Force` overwrites an existing setting, so capture the old value first on a real system. The final command verifies the change. Group Policy is the preferred production method. Rebooting is not normally required, but already-running PowerShell sessions may not pick up the change.

## Querying with Get-WinEvent

### Filter with a hashtable

```powershell
# Requires: elevated PowerShell
# Purpose: show the five most recent successful interactive logons
Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    Id        = 4624
    StartTime = (Get-Date).AddDays(-1)
} -MaxEvents 5 |
  Select-Object TimeCreated, Id, ProviderName, Message |
  Format-List
```

`LogName`, `Id`, and `StartTime` filter at the source, which is much faster than retrieving all events and filtering afterwards. `-MaxEvents` limits output. If no events are returned, check that auditing is enabled (above) and that the time range is correct.

### Filter with XPath

XPath gives finer control, including on fields inside the event XML.

```powershell
# Requires: elevated PowerShell
# Purpose: failed logons (4625) from the last 24 hours, using XPath
$xpath = '*[System[(EventID=4625) and TimeCreated[@SystemTime >= "2026-11-22T00:00:00Z"]]]'
Get-WinEvent -LogName 'Security' -FilterXPath $xpath -MaxEvents 10 |
  Select-Object TimeCreated, Id, Message |
  Format-Table -Wrap -AutoSize
```

The XPath expression selects events whose `EventID` is 4625 and whose system timestamp is at or after a given UTC time. Replace the date with your own; quoting and the `Z` UTC suffix matter. A simpler alternative is `*[System[EventID=4625]]`. If the query returns nothing, first verify events with `Get-WinEvent -LogName Security -MaxEvents 5` and check that the log is enabled.

### Query PowerShell script blocks

```powershell
# Requires: elevated PowerShell; script block logging enabled
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-PowerShell/Operational'
    Id      = 4104
} -MaxEvents 10 |
  Select-Object TimeCreated, Id, Message |
  Format-List
```

Each 4104 event contains the script text in `Message`. Look for encoded commands (`-enc`), download cradles (`Invoke-WebRequest`, `DownloadString`), and obfuscation. Because the text can be long, `Format-List` is more readable than a table. Protect the output — it may contain credentials.

## Querying with wevtutil

`wevtutil` is the command-line event-log utility. It is useful for quick checks and from scripts where PowerShell is unavailable.

```cmd
:: Requires: elevated Command Prompt for Security access
:: Purpose: list logs, show log settings, and read recent events
wevtutil el
wevtutil gli Security
wevtutil qe Security /f:text /c:5 /rd:true
wevtutil qe "Microsoft-Windows-PowerShell/Operational" /f:text /c:5 /rd:true
```

`el` lists log names. `gli` shows log information such as size, retention, and record count. `qe` queries events; `/f:text` selects text format, `/c:5` limits to five events, and `/rd:true` reads newest first. A common error is "Access is denied" without elevation. Another is "The event log is not enabled" — verify with `wevtutil gli <logname>` and enable with `wevtutil sl <logname> /e:true` (requires elevation; take a backup of settings first on production systems).

## Verification workflow

A reliable investigation checks three things before trusting a negative result:

1. The channel exists and is enabled: `Get-WinEvent -ListLog 'Security' | Select-Object LogName, IsEnabled, RecordCount`.
2. The audit policy produces the event: `auditpol /get /category:*` and the registry values for command-line and script-block logging.
3. The query is correct: start broad (`Get-WinEvent -LogName Security -MaxEvents 5`) and narrow gradually.

Only then conclude that an event type did not occur. An empty query against a disabled channel proves nothing.

## Advanced considerations

- Forward events off-host promptly. A local Security log can be cleared by an administrator (Event ID 1102 records the clearing, but only if the log still exists when forwarded). Windows Event Forwarding and SIEM agents are covered in [[Endpoint-Monitoring]].
- Size and retention are capacity decisions: a busy domain controller's Security log grows quickly. Size it to cover your investigation window and forward to central storage for longer retention.
- Time correlation across hosts requires synchronised clocks; see [[Endpoint-Telemetry]].
- Event IDs can vary by Windows version and by feature enablement. Keep a version-specific note of the IDs you rely on and retest after major upgrades.
- PowerShell event 4104 can contain secrets; apply the same access controls as to credential material, and consider protected event logging where supported.
- Sysmon does not replace the Security log. Use 4688 for broad coverage and Sysmon 1 for detail; use 4624 logon IDs to tie process events to sessions.

## Summary

Windows Event Logs are the primary evidence source on a Windows endpoint. Use the Security channel for logons (4624/4625), process creation (4688), and account and persistence changes; the PowerShell Operational channel for script activity (4103/4104); and Sysmon Operational for fine-grained telemetry. Events exist only when auditing is enabled, so verify policy before drawing conclusions. Query efficiently with `Get-WinEvent -FilterHashtable` or `-FilterXPath`, and use `wevtutil` for log and channel management.

## References

- [Windows Event Log](https://learn.microsoft.com/en-us/windows/win32/eventlog/event-logging) — Microsoft Learn, current. Accessed 2026-11-23.
- [Audit Policy (auditpol)](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol) — Microsoft Learn, current. Accessed 2026-11-23.
- [Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft Learn, current. Accessed 2026-11-23.
- [wevtutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil) — Microsoft Learn, current. Accessed 2026-11-23.
- [About Logging (PowerShell)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging) — Microsoft Learn, current. Accessed 2026-11-23.
- [Event ID 4624: An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft Learn, current. Accessed 2026-11-23.
- [Event ID 4688: A new process has been created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) — Microsoft Learn, current. Accessed 2026-11-23.
