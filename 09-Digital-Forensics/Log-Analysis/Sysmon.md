---
title: Sysmon
aliases:
  - System Monitor
  - Sysmon Event Analysis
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

# Sysmon

> [!info]+ Key idea
>
> Sysmon is a Windows service and driver that writes detailed events about process creation, network connections, file changes, and more. It records a process GUID that stays unique. An investigator uses it to reconstruct activity that native logs describe only partially.

## 1. Fundamentals

### What Sysmon is

System Monitor, abbreviated Sysmon, is a Windows system service and device driver. Once installed, it stays resident across reboots. It monitors system activity and writes events to the Windows event log. It does not analyze events and does not hide itself from attackers.

Microsoft documents the tool and its event list. On Windows Vista and later, events are stored in Applications and Services Logs, Microsoft, Windows, Sysmon, Operational. On older systems they went to the System log. Event timestamps are in Coordinated Universal Time.

### Why Sysmon matters

Native Windows logs may record that a process started. Sysmon records the full command line, the parent process, the hash of the image, and a process GUID. That detail supports reconstruction. A process GUID stays unique even when Windows reuses a process identifier. This makes correlation more reliable.

Sysmon also records events that native logging does not cover by default. File creation time changes, DNS queries, named pipes, and process access are examples. These fill gaps in an investigation.

### Terminology

A process GUID is a unique identifier for one process instance. A session GUID groups events in one logon session. A configuration file defines filters. A filter tag is the event category in the configuration. An include rule keeps matching events. An exclude rule drops matching events.

### A simple example

An event 1 record may contain fields such as `Image`, `CommandLine`, `ParentImage`, `ProcessGuid`, and `Hash`. The observation is a report by Sysmon. It does not prove that the command completed. It does not prove that a person typed it.

> [!note]+ Sysmon is not an analysis tool
>
> Sysmon writes records. It does not decide whether an event is malicious. The analyst makes that decision. Keep observation and interpretation separate.

### Installation and configuration

Microsoft documents these command line options. Install with `sysmon64 -i` and optionally a configuration file. Update configuration with `sysmon64 -c`. Show the schema with `sysmon64 -s`. Uninstall with `sysmon64 -u`. Add `-accepteula` to accept the license automatically. Installation does not require a reboot.

A configuration file uses XML. It has a `Sysmon` element with a schema version. Event filtering lives under `EventFiltering`. Rules can include or exclude fields. The `onmatch` attribute sets the mode. Exclude matches take precedence over include matches.

```xml
<Sysmon schemaversion="4.82">
  <HashAlgorithms>sha256</HashAlgorithms>
  <EventFiltering>
    <ProcessCreate onmatch="include">
      <Image condition="end with">powershell.exe</Image>
    </ProcessCreate>
  </EventFiltering>
</Sysmon>
```

This rule includes process creation events for images ending in `powershell.exe`. A filter must be tested before deployment. A bad filter drops important events.

## 2. Technical Internals

### Architecture

Sysmon has a user mode service and a boot start driver. The driver captures activity early in boot. The service writes events to the event log. The service runs as a protected process. This limits user mode interaction. The configuration can reload when changed in the registry.

```mermaid
flowchart TD
  D["Sysmon driver captures kernel activity"] --> S["Sysmon service"]
  S --> C{"Configuration filters"}
  C -->|Match and include| E["Event written to Operational channel"]
  C -->|Excluded| X["No event written"]
  E --> W["Collector copies event"]
  E --> A["Analyst parses event"]
```

The diagram shows that configuration decides what is written. An investigator must collect the configuration with the events. A missing event may be a filter, not an absence of activity.

### Verified event identifiers

The following identifiers are verified against Microsoft's Sysmon documentation on 2026-11-27.

| Identifier | Event | Notes |
|---|---|---|
| 1 | Process creation | Full command line and parent, process GUID, image hash |
| 2 | File creation time changed | May be legitimate or anti-forensic |
| 3 | Network connection | Disabled by default, links a process to addresses |
| 4 | Sysmon service state changed | Started or stopped |
| 5 | Process terminated | Uses process GUID and process identifier |
| 6 | Driver loaded | Includes signature and hash |
| 7 | Image loaded | Disabled by default, high volume |
| 8 | CreateRemoteThread | Possible code injection |
| 10 | ProcessAccess | Can detect access to LSASS |
| 11 | FileCreate | File created or overwritten |
| 12 | Registry event, object create or delete | Uses abbreviated key names |
| 13 | Registry event, value set | Records values for DWORD and QWORD |
| 14 | Registry event, key or value rename | Records new name |
| 17 | Pipe created | Named pipe creation |
| 18 | Pipe connected | Named pipe connection |
| 19 | WMI filter activity | Possible WMI persistence |
| 20 | WMI consumer activity | Consumer registration |
| 21 | WMI consumer to filter activity | Binding of consumer to filter |
| 22 | DNS query | Process and query name |
| 23 | File delete archived | Deleted file saved to archive directory |
| 25 | Process tampering | Process image change such as hollowing |
| 26 | File delete detected | Deletion logged without archive |
| 255 | Error | Internal Sysmon error |

Microsoft notes that many processes legitimately change file creation time, so event 2 is not proof of malice. Event 3 is disabled by default. Event 7 is disabled by default and can generate large volumes. Event 23 saves deleted files to an archive directory, which grows over time. Event 26 logs deletion without saving the file.

### Process GUID correlation

Windows reuses process identifiers. A process identifier in one event may refer to a different process later. Sysmon includes a process GUID. Use it as the primary correlation key. Use the session GUID to group events in a logon session. Keep both in the timeline.

### Timestamps

Sysmon event timestamps are in UTC. This helps correlation. The event XML carries a `UtcTime` field. Preserve it. Compare with native Windows events for consistency.

## 3. Forensic Analysis

### Observable evidence

The investigator observes events with process, file, network, and registry detail. Useful patterns include a process with a suspicious command line, a network connection from an unusual process, a file created in a startup folder, a registry change for persistence, and a remote thread into another process.

Event 1 with a parent child relationship builds a process tree. An unusual parent for a system tool is a lead. A browser that spawns a shell is a common indicator.

### Artifact creation and storage

The driver captures activity. The service applies filters. Events go to the Operational channel. Rotation may overwrite old records. A collector copies them. Each step can drop events.

### Recovery method

Collect the Sysmon Operational EVTX file and the configuration. Parse records into a schema with process GUIDs. Normalize times. Build process trees. Join network and DNS events by process GUID.

### Supported and unsupported conclusions

An event supports a statement about what Sysmon observed. Event 1 supports a statement about a process creation and its command line. It does not prove that the command succeeded. Event 11 supports a statement that a file was created. It does not prove which person caused it.

### Alternative explanations

A remote thread may be an injector or a security tool. A file creation time change may be a backup application. A DNS query may be a browser prefetch. Ask the owner and check the tool inventory.

### Reliability and limitations

Sysmon is strong for endpoint detail. It depends on installation and configuration. An attacker with administrative rights may stop the service, producing event 4. A collector copy survives. A filter may drop the activity of interest.

### Correlation

Join Sysmon events by process GUID. Join event 3 network connections with firewall flows. Join event 22 DNS queries with resolver logs. See `[[Endpoint-Network-Correlation-Lab]]`.

## 4. Practical Implementation

### Reading Sysmon events

```powershell
# Show process creation events from a Sysmon EVTX copy
Get-WinEvent -Path 'C:\work\Sysmon.evtx' -FilterXPath "*[System[EventID=1]]" |
    Select-Object -First 20 TimeCreated, Id, Message
```

The command reads a copy. `FilterXPath` selects event 1. Expected output is a table. Interpret each row as a Sysmon report.

```powershell
# Show the current Sysmon configuration
sysmon64 -c
```

The command prints the active configuration. It requires administrative rights on the lab host. Expected output is XML. Record it with the case notes.

### Parsing Sysmon with Python

```python
from Evtx.Evtx import Evtx
from xml.etree import ElementTree as ET
import json

NS = {'e': 'http://schemas.microsoft.com/win/2004/08/events/event'}


def fields_from_record(record):
    root = ET.fromstring(record.xml())
    system = root.find('e:System', NS)
    event_id = system.findtext('e:EventID', namespaces=NS)
    data = {node.attrib.get('Name', ''): (node.text or '')
            for node in root.findall('.//e:Data', NS)}
    return event_id, data


def export_process_creations(evtx_path, output_path):
    count = 0
    with Evtx(evtx_path) as log, open(output_path, 'w', encoding='utf-8') as out:
        for record in log.records():
            event_id, data = fields_from_record(record)
            if event_id != '1':
                continue
            out.write(json.dumps({
                'event_id': event_id,
                'utc_time': data.get('UtcTime', ''),
                'process_guid': data.get('ProcessGuid', ''),
                'image': data.get('Image', ''),
                'command_line': data.get('CommandLine', ''),
                'parent_image': data.get('ParentImage', ''),
                'hash': data.get('Hash', ''),
            }, sort_keys=True) + '\n')
            count += 1
    return count
```

Objective: export Sysmon process creation events to JSON Lines. Dependencies: Python 3 and `python-evtx`. Installation: `pip install python-evtx`. Structure: `fields_from_record` parses XML and maps field names. `export_process_creations` filters event 1 and writes JSON. Execution: run in a working directory with a Sysmon EVTX copy. Expected output: a count. Interpretation: the process GUID is the correlation key. Limitations: field names vary by Sysmon version. Read a sample first. Validation status: NOT_TESTED.

### Building a process tree

```python
def build_tree(rows):
    by_guid = {r['process_guid']: r for r in rows}
    children = {}
    for row in rows:
        parent = row.get('parent_process_guid', '')
        children.setdefault(parent, []).append(row)
    return by_guid, children
```

The function maps GUIDs to rows and groups children by parent GUID. An analyst can walk from a root process. A missing parent GUID means the parent was not captured. State that gap. Validation status: NOT_TESTED.

### JSON output

```python
import json

def write_jsonl(rows, output_path):
    with open(output_path, 'w', encoding='utf-8') as handle:
        for row in rows:
            handle.write(json.dumps(row, sort_keys=True) + '\n')
```

JSON Lines keeps nested details. Keep the source EVTX separate.

## 5. Advanced Topics

### Automation and baselines

Learn normal command lines per role. Alert on rare parent child pairs. Keep the baseline versioned with software changes. A deployment tool produces many process events. Exclude it with a tested filter.

### Anti-forensic indicators

Event 4 shows a service state change. An unexpected stop is a strong indicator. Event 25 shows process tampering. Event 2 shows file time changes. See `[[Log-Tampering-Indicators]]`.

### Cross-source correlation

Join event 1 with Windows event 4688. Join event 3 with firewall logs. Join event 22 with DNS logs. Join event 11 with file system artifacts. See `[[Event-Correlation]]`.

### Large-scale processing

Sysmon can generate high volume. Filter carefully at the host. Keep the original configuration with the events. Count events by identifier. A sudden drop in event 1 may mean a filter change or a stopped service.

### Research and validation

Read Microsoft's Sysmon documentation for the exact version in the case. Verify event identifiers and field names before reporting. Test parsers on samples. Label untested output as preliminary.

## Common mistakes to avoid

Do not assume all events are enabled. Do not assume a process identifier is stable. Use the process GUID. Do not treat event 2 as proof of malice. Do not ignore the configuration. Do not assume the local log survived.

## Summary

Sysmon writes detailed Windows events with verified identifiers. Process GUIDs support reliable correlation. Parse events with python-evtx, keep the configuration, and build process trees. Correlate with native logs and network evidence. Absence of a Sysmon event does not prove that no activity occurred.

## References

- [Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Updated 2026-09-10. Accessed 2026-11-27.
- [Event 4688 — A new process has been created](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4688) — Microsoft. Accessed 2026-11-27.
- [python-evtx parser](https://github.com/williballenthin/python-evtx) — Willi Ballenthin. Apache License 2.0. Accessed 2026-11-27.
- [NIST SP 800-92, Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Windows Event Forwarding](https://learn.microsoft.com/en-us/windows/security/threat-protection/use-windows-event-forwarding-to-assist-in-incident-response) — Microsoft. Accessed 2026-11-27.
