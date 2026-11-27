---
title: Windows Event Logs
aliases:
  - Windows EVTX Analysis
  - Windows Event Viewer Logs
tags:
  - digital-forensics
  - log-analysis
  - windows
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Log Sources
---

# Windows Event Logs

> [!info]+ Key idea
>
> Windows event logs are structured records stored in binary EVTX files. Each record names a provider, a channel, an event identifier, and a time. An investigator reads the records to learn what Windows observed. The record does not prove who acted.

## 1. Fundamentals

### What Windows event logs are

A Windows event log is a structured record of an event observed by the operating system or an application. The Event Viewer tool displays these records in a readable form. Behind the display, Windows stores the records in files with the `.evtx` extension. The format is binary XML. A parser expands the binary data into XML that contains a `System` section and an `EventData` section.

The `System` section holds metadata. It contains the provider name, the event identifier, the level, the task, the channel, the computer name, the creation time in Coordinated Universal Time, the record identifier, and the process and thread identifiers. The `EventData` section holds fields specific to the event. A failed logon event carries a user name, a status code, a logon type, and a source address.

A provider is the component that writes the event. The provider `Microsoft-Windows-Security-Auditing` writes security events. The provider `Microsoft-Windows-Eventlog` writes events about the log service itself. A channel is a named stream of events. Security, System, and Application are the classic channels. Applications and Services Logs contain many newer channels.

### Why these logs matter

Windows logs answer questions that other artifacts cannot. They show when a user logged on, how the logon happened, which process started, and which service was installed. They show when the Security log was cleared. They show when a scheduled task was created. No single file on disk carries all of that context.

Logs also extend other evidence. A suspicious executable found on disk gains context when an event shows its process creation with a full command line. A network connection gains context when an event names the process that opened it. This is why Windows logs sit at the center of most endpoint investigations.

### Terminology

An event identifier is a number that identifies the type of event. Microsoft documents these numbers and their fields. The same number can appear in different channels with different meanings. Always read the provider and the channel together with the identifier.

A security identifier, abbreviated SID, is a value that identifies an account. Windows resolves many SIDs to names in Event Viewer. When resolution fails, the raw SID appears. A logon identifier is a hexadecimal value that links events in one logon session. Investigators use it to join a logon event to a process creation event.

A record identifier is a sequential number assigned by the log service. It shows the order of records within a file. The creation time shows when the provider wrote the event. These two values can disagree when the clock changes.

### A simple example

The event below is a successful logon. The original is XML. The display here is simplified for readability.

```xml
<Event>
  <System>
    <Provider Name="Microsoft-Windows-Security-Auditing" />
    <EventID>4624</EventID>
    <TimeCreated SystemTime="2026-11-27T09:14:22.1234567Z" />
    <Channel>Security</Channel>
    <Computer>LABHOST</Computer>
  </System>
  <EventData>
    <Data Name="TargetUserName">analyst</Data>
    <Data Name="LogonType">10</Data>
    <Data Name="IpAddress">192.0.2.55</Data>
  </EventData>
</Event>
```

Event identifier 4624 means an account logged on successfully. Logon type 10 means a remote interactive logon, which usually means Remote Desktop. The source address is `192.0.2.55`. This record supports the statement that the Security channel received a successful logon event with those fields. It does not prove that a specific person sat at a keyboard. It does not prove that the source address was not forged in another layer.

> [!warning]+ Read the whole event
>
> Never classify an event by its identifier alone. Read the channel, the provider, the logon type, the status code, and the time. Two events with the same identifier can have very different meaning.

### Historical background

Windows NT introduced the Security, System, and Application logs. Windows Vista introduced the EVTX format. The older format used a circular buffer of strings. The newer format stores binary XML in chunks and resolves templates independently of system libraries. This change helped long-running logs and moved event descriptions into the file. EVTX files from Windows Vista and later are still the current format.

## 2. Technical Internals

### EVTX file structure

An EVTX file begins with a file header. The first seven bytes are the ASCII string `ElfFile`. After the header come chunks. Each chunk is 64 kilobytes. Each chunk contains a header, a table of strings, a table of templates, and the event records. The chunk header includes a checksum. A parser can verify that checksum to detect damage.

Records use binary XML. Tokens represent element names, attribute names, and values. A template describes the structure of one event type. The record stores the values that fill the template. This design reduces repeated text and makes the file compact. It also means a record is not plain text. An investigator needs a parser to read it.

The file lives under `%SystemRoot%\System32\winevt\Logs\`. Common files include `Security.evtx`, `System.evtx`, `Application.evtx`, `Setup.evtx`, and `ForwardedEvents.evtx`. Channels under Applications and Services Logs live in subdirectories that mirror the channel path. Sysmon events, when installed, live in `Microsoft-Windows-Sysmon%4Operational.evtx` under `Microsoft\Windows\Sysmon\`.

### Channels and their roles

| Channel | Typical content | Forensic value |
|---|---|---|
| Security | Logons, account changes, process creation, policy changes, log clearing | Highest value for intrusion analysis |
| System | Service control, boot and shutdown, device messages | Shows persistence and restarts |
| Application | Application errors and vendor events | Shows crashes and tool activity |
| Setup | Installation events | Shows software deployment |
| Forwarded Events | Events collected from other hosts | Shows a central view of the fleet |
| Microsoft-Windows-PowerShell/Operational | Script block and module logging | Shows commands and scripts |
| Microsoft-Windows-Windows Defender/Operational | Antivirus detections and actions | Shows malware detections |
| Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational | Remote Desktop session events | Shows remote access |

### Audit policy and event generation

Windows does not record every possible action by default. An event appears only when the matching audit subcategory is enabled. The Security log depends on audit policy. Common subcategories include Audit Logon, Audit Logoff, Audit Process Creation, Audit Account Management, Audit Security Group Management, and Audit Security System Extension. An investigator must know which subcategories were enabled. Otherwise a gap may be a configuration choice rather than tampering.

Command line capture in process creation events requires an extra setting. The group policy named Include command line in process creation events fills the `CommandLine` field. Without it, the field is empty. This is a common reason a 4688 event lacks the detail an investigator expects.

Audit subcategories matter in practice. If Audit Logon is set to success only, failed attempts do not appear. If Audit Process Creation is off, no 4688 events appear at all. An investigator can check the effective policy with `auditpol /get /category:*` on a lab copy. Record the output with the case notes. A gap that matches the policy is a configuration limitation. A gap that contradicts the policy is a possible tampering indicator.

Maximum log size also changes the evidence. When a channel reaches its limit, Windows overwrites old records. A busy host may keep only hours of Security events. The command `wevtutil gl Security` shows the configured size and retention on a live system. Retention settings of Do not overwrite can stop logging when the file is full. Both outcomes create gaps.

### Verified security event identifiers

The identifiers below are verified against Microsoft's event documentation on 2026-11-27. Each identifier has a fixed meaning in the Security channel.

| Identifier | Meaning | Key fields |
|---|---|---|
| 4624 | An account was successfully logged on | Target user, logon type, source address, logon identifier |
| 4625 | An account failed to log on | Target user, status, substatus, logon type, source address |
| 4688 | A new process has been created | New process name, process identifier, creator process, command line |
| 4697 | A service was installed in the system | Service name, service file name, start type, service account |
| 4698 | A scheduled task was created | Task name, task XML content, subject |
| 4732 | A member was added to a security-enabled local group | Member name, group name, subject |
| 4740 | A user account was locked out | Locked account, caller computer name |
| 1102 | The audit log was cleared | Subject who cleared the log |

Event 4624 is written on the computer where the session was created. Event 4625 is written on the computer where the attempt was made. Logon type 2 means interactive. Logon type 3 means network. Logon type 10 means remote interactive. The full list includes types 0, 4, 5, 7, 8, 9, 11, 12, and 13.

Event 4688 became more useful in later versions. Version 1 added the command line field. Version 2 added the target subject and the mandatory label. The mandatory label shows integrity level. A high integrity process runs with administrator privileges.

Event 4697 records the service image path at installation time. A later change to the path is not recorded in that event. Event 4698 includes the full task XML. The XML may contain the command that the task runs. This makes it one of the most valuable events for finding persistence.

Event 1102 is written by the Event Log provider. Microsoft notes that an administrator normally has no reason to clear the Security log. Its presence deserves investigation.

```mermaid
flowchart TD
  P["Provider writes event"] --> L["Event Log service"]
  L --> C["Channel such as Security"]
  C --> F["EVTX file on disk"]
  F --> W["Forwarder copies event"]
  W --> E["ForwardedEvents on collector"]
  F --> X["Parser expands binary XML"]
  X --> T["Timeline and analysis"]
```

The diagram shows two paths from one record. A forwarder copies events to a collector. A local parser expands the same records for analysis. Both paths are useful. The collector copy may survive when the local file is cleared.

### Other useful channels

The System channel records service state changes. Event 7045 is widely used to identify a service installation by the Service Control Manager. Events 6005, 6006, and 6008 are widely used to identify the event log service starting, stopping, and an unclean shutdown. These numbers are established in operational practice. Verify them against the current provider documentation for the Windows version in the case before relying on them in a report.

PowerShell script block logging writes event 4104 to the Microsoft-Windows-PowerShell/Operational channel. Microsoft documents this identifier and channel. The event contains the script block text. Module logging adds related events, and transcription can write full session text to files. Protected Event Logging can encrypt sensitive content using Cryptographic Message Syntax.

Microsoft Defender Antivirus writes to Microsoft-Windows-Windows Defender/Operational. Microsoft documents event 1116 as a malware detection and event 1117 as an action taken. The event fields include threat name, path, detection source, action, signature version, and engine version. An action of Allow or No action means the threat was not remediated.

Status codes in event 4625 refine the picture. Microsoft documents `0xC0000064` as a misspelled or bad user account and `0xC000006A` as a misspelled or bad password. The code `0xC0000234` means the account is locked out. A run of bad-user codes suggests enumeration. A run of bad-password codes against one account suggests guessing. These are interpretations, not facts. State the code and then state the interpretation separately.

## 3. Forensic Analysis

### Observable evidence

The investigator observes records inside EVTX files. Each record has a creation time in UTC, a channel, a provider, an identifier, and fields. The investigator also observes file properties. File size, modification time, and record identifier range help detect clearing or truncation.

An analyst should collect the whole set of EVTX files. A case that uses only the Security channel misses service changes, PowerShell scripts, and antivirus detections. Collect the Applications and Services Logs tree as well. KAPE and similar tools can collect these channels in a repeatable way.

### Artifact creation and storage

A provider writes an event through the Event Log service. The service appends a record to the channel's EVTX file. The file grows until it reaches its configured maximum size. When the limit is reached, Windows overwrites the oldest records by default. This is the circular behavior of EVTX files. Retention is therefore a policy choice, not a guarantee.

A clear operation removes records. Event 1102 may remain because the clear operation writes its own event. An attacker who clears the log also removes many records. A collector copy is the best defense against this loss.

### Recovery method

Work on a verified copy. Hash the EVTX file before parsing. Parse it with a trusted library. Export records to JSON or CSV in a working directory. Normalize the UTC timestamps. Sort by time and record identifier. Filter by channel and identifier.

Records in unallocated space may sometimes be recovered from a disk image. This is difficult because EVTX chunks are large and may be partially overwritten. Do not promise recovery. Test it on a working copy and report the result honestly. See `04-Disk-Forensics/` for image handling concepts.

### Supported and unsupported conclusions

An event supports a statement about what Windows recorded. Event 4688 with a command line supports the statement that a process creation event named that command. It does not prove that the command completed. It does not prove that the named user typed it. A process can be created by another process with a different token.

Event 4624 with logon type 10 supports the statement that a remote interactive session was created. It does not prove that the source address was a person's own computer. Network address translation and compromised hosts both change attribution.

The absence of an event does not prove an action did not occur. Audit policy may have disabled the subcategory. The log may have wrapped. A clear operation may have removed the record. State the gap as uncertainty.

### Alternative explanations

A new service may be a legitimate software update. A scheduled task may be a vendor maintenance job. A failed logon may be a stale saved password. A cleared log may be an administrator following a bad checklist. An investigator must check change records and ask the owner before calling an event malicious.

### Reliability and limitations

Windows logs are strong when audit policy is comprehensive and forwarding is active. They are weak when the local system is compromised and no collector exists. The Security log is a local file that an administrator can clear. The EVTX format has checksums that detect damage, but a determined attacker can rebuild a chunk.

Timestamps are recorded in UTC. This reduces timezone confusion. Clock drift still changes event order across hosts. Record the time synchronization state for each computer.

### Recording EVTX evidence

Before parsing, record the fields below for each EVTX file. A matching hash supports integrity of the working copy. It does not prove that the events were recorded correctly.

| Field | Example value | Why it matters |
|---|---|---|
| Evidence identifier | EVTX-SEC-001 | Links the file to the case |
| Source path | `C:\Windows\System32\winevt\Logs\Security.evtx` | Identifies the original location |
| Collector and date | Analyst B, 2026-11-27 | Documents acquisition |
| Tool and version | KAPE version recorded in case notes | Supports repeatability |
| Hash algorithm and value | SHA-256 of the copy | Detects later changes |
| Verification status | Verified after copy | Separates integrity from authenticity |
| Timezone of source | UTC from event records | Explains timestamps |
| Storage location | Evidence locker path | Supports chain of custody |

Keep the original file read-only. Parse a copy. If a parser modifies a file, stop and use a fresh copy.

### Correlation

Join events by logon identifier, process identifier, process path, user name, and time. A 4624 event gives a logon identifier. A 4688 event created in that session carries the same identifier. A Sysmon process GUID gives a more stable join because Windows reuses process identifiers. See `[[Event-Correlation]]` for a full method.

## 4. Practical Implementation

### Reading events with PowerShell

The `Get-WinEvent` cmdlet reads event logs and EVTX files. The commands below are read-only.

```powershell
# Show the 20 newest security logon events
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624,4625} -MaxEvents 20 |
    Select-Object TimeCreated, Id, ProviderName, Message
```

The `FilterHashtable` parameter selects a log and identifiers. `MaxEvents` limits output. `Select-Object` chooses fields. The `Message` field is rendered by Windows and can be long. Expected output is a table of events. Interpret each row as a record from the Security channel.

```powershell
# Read an EVTX file from a working copy with an XPath filter
$filter = @{Path='C:\work\Security.evtx'; Id=4688}
Get-WinEvent -FilterHashtable $filter |
    Where-Object { $_.Message -match 'powershell' } |
    Select-Object TimeCreated, Id, Message
```

The `Path` key reads a file instead of a live channel. The `Where-Object` clause filters the rendered message. This is useful for a quick search. It is not a substitute for full parsing.

```powershell
# Enable script block logging for a lab host
$base = 'HKLM:\Software\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging'
New-Item -Path $base -Force | Out-Null
Set-ItemProperty -Path $base -Name EnableScriptBlockLogging -Value 1
```

This command changes the lab host. It belongs in an authorized lab only. It enables event 4104 for future sessions. It does not create past events.

### Parsing EVTX with Python

The `python-evtx` library is a pure Python parser. It is licensed under Apache License 2.0. It works on Windows, macOS, and Linux. Install it with `pip install python-evtx`. The library exposes a file object and an iterator of records. Each record has an `xml()` method.

```python
from Evtx.Evtx import Evtx
from xml.etree import ElementTree as ET
import csv

NS = {'e': 'http://schemas.microsoft.com/win/2004/08/events/event'}


def event_to_row(record):
    root = ET.fromstring(record.xml())
    system = root.find('e:System', NS)
    event_id = system.findtext('e:EventID', namespaces=NS)
    created = system.findtext('e:TimeCreated', namespaces=NS) or ''
    channel = system.findtext('e:Channel', namespaces=NS)
    computer = system.findtext('e:Computer', namespaces=NS)
    time_value = ''
    for key, value in created and system.find('e:TimeCreated', NS).attrib.items():
        if key.endswith('SystemTime'):
            time_value = value
    data = {}
    for node in root.findall('.//e:Data', NS):
        data[node.attrib.get('Name', '')] = node.text or ''
    return {
        'event_id': event_id,
        'time_utc': time_value,
        'channel': channel,
        'computer': computer,
        'target_user': data.get('TargetUserName', ''),
        'new_process': data.get('NewProcessName', ''),
        'command_line': data.get('CommandLine', ''),
        'source_address': data.get('IpAddress', ''),
    }


def export_timeline(evtx_path, output_path):
    rows = []
    with Evtx(evtx_path) as log:
        for record in log.records():
            rows.append(event_to_row(record))
    rows.sort(key=lambda r: (r['time_utc'], r['event_id']))
    with open(output_path, 'w', newline='', encoding='utf-8') as handle:
        writer = csv.DictWriter(handle, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)
    return len(rows)


if __name__ == '__main__':
    total = export_timeline('Security.evtx', 'security_timeline.csv')
    print(f'Exported {total} records')
```

Objective: convert EVTX records into a sorted CSV timeline. Dependencies: Python 3 and `python-evtx`. Installation: `pip install python-evtx`. Structure: `Evtx` opens the file. `records()` yields records. `record.xml()` returns XML text. `ElementTree` extracts fields. The namespace dictionary matches the Windows event schema. `export_timeline` writes a CSV in a working directory. Execution: copy `Security.evtx` to the working directory and run the script. Expected output: the text `Exported N records`. The CSV holds one row per record. Interpretation: each row is derived evidence. Validate field names against the event version in the case. Error handling: a malformed record may raise a parse error. Catch it and count skipped records. Limitations: the script extracts a small set of fields. Other events need other field names. Evidence integrity: the script opens the file for reading. It writes output separately. Validation status: NOT_TESTED.

### JSON output for EVTX

JSON keeps nested fields better than CSV. The function below writes one JSON object per record.

```python
import json

def write_json(records, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        json.dump(records, handle, indent=2, sort_keys=True)
```

`json.dump` writes a JSON array. `indent=2` makes it readable. `sort_keys=True` stabilizes field order. Keep the JSON file as derived evidence. Record the parser name and version in the case notes.

XPath filters offer another route. Windows Event Viewer can export a query as XML. The `Get-WinEvent` cmdlet accepts an XPath string through the `FilterXPath` parameter. Use it when a filter must match a specific field, such as a target user name. XPath is precise but easy to get wrong. Test the filter on a small set of records before running it on a whole file.

## 5. Advanced Topics

### Automation and forwarding

Windows Event Forwarding lets a collector subscribe to events from many hosts. Source-initiated subscriptions scale well because hosts pull the subscription from the collector. The collector stores events in ForwardedEvents. This channel often holds the only surviving copy after a local clear.

Automation should include a count of received events per host. A host that suddenly stops sending may be compromised or offline. Treat a reporting gap as an alert. See `[[Missing-Log-Analysis]]`.

### Tampering indicators

Indicators include a gap in record identifiers, event 1102, a Security file with a modified creation time, and a collector that has events missing from the local file. Event 104 on the System channel is also commonly used to indicate that the event log service was cleared. Verify that number for the target version before reporting it.

### Large-scale processing

Fleet analysis needs a pipeline. Collect with KAPE or an agent. Normalize with a parser such as EvtxECmd, Hayabusa, Chainsaw, or Plaso. Store in an index. Query by event identifier and field. Keep the original EVTX files for reference. A parsed record is a summary, not a replacement.

### Cloud and hybrid evidence

Hybrid environments send Windows events to cloud logs. Microsoft Sentinel and other platforms ingest them. The cloud copy has its own retention and its own access control. Record the region, workspace, and retention period. A cloud log may outlive the on-premises file. See `[[Cloud-Audit-Logs]]`.

## Common mistakes to avoid

One mistake is filtering only on event identifiers. The same identifier can appear in more than one channel. Another mistake is trusting the rendered `Message` field as raw data. The message is formatted by the local system and may depend on language. Prefer the structured fields in `EventData`. A third mistake is ignoring audit policy. A missing event may be a configuration gap, not evidence of cleanup.

A fourth mistake is reading only the Security channel. Process command lines, script text, and antivirus detections live in other channels. A fifth mistake is treating a process identifier as a permanent identity. Windows reuses process identifiers after a process ends. Sysmon adds a process GUID that stays unique. Use the GUID when available. See `[[Sysmon]]` for details.

## Summary

Windows event logs are structured EVTX records organized into channels. Security, System, Application, and the Applications and Services Logs hold the most useful evidence. Event identifiers such as 4624, 4625, 4688, 4697, 4698, 4732, 4740, and 1102 are verified against Microsoft documentation. Parse records with a trusted library, normalize times, and keep derived output separate. Read each event in full. Absence of a record does not prove absence of an action.

A final practical note: record the parser version and the hash of each EVTX file in the case notes. A later analyst should be able to reproduce the timeline exactly. Keep every derived file separate from the original evidence.

## References

- [Event 4624 — An account was successfully logged on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624) — Microsoft. Accessed 2026-11-27.
- [Event 4625 — An account failed to log on](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625) — Microsoft. Accessed 2026-11-27.
- [Event 4688 — A new process has been created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) — Microsoft. Accessed 2026-11-27.
- [Event 4697 — A service was installed](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4697) — Microsoft. Accessed 2026-11-27.
- [Event 4698 — A scheduled task was created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4698) — Microsoft. Accessed 2026-11-27.
- [Event 4732 — A member was added to a security-enabled local group](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4732) — Microsoft. Accessed 2026-11-27.
- [Event 4740 — A user account was locked out](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4740) — Microsoft. Accessed 2026-11-27.
- [Event 1102 — The audit log was cleared](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-1102) — Microsoft. Accessed 2026-11-27.
- [about_Logging — PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_logging) — Microsoft. Accessed 2026-11-27.
- [python-evtx parser](https://github.com/williballenthin/python-evtx) — Willi Ballenthin. Apache License 2.0. Accessed 2026-11-27.
