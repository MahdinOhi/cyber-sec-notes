---
title: Sysmon-Tool
aliases:
  - Sysmon Forensic Tool Note
  - System Monitor Configuration
tags:
  - digital-forensics
  - log-analysis
  - tool
  - windows-event-logs
  - endpoint-telemetry
type: tool
category: log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Sysmon-Tool

> [!info]+ Key idea
>
> Sysmon is a Windows system service and device driver that writes detailed process, network, and file events into the Windows Event Log. In forensics it is treated as an event generator whose configuration must be recovered and understood before its logs are interpreted.

## 1. Fundamentals

### Definition and purpose

Sysmon, short for System Monitor, is a Windows Sysinternals tool. It is a system service with an associated kernel driver. Once installed with a configuration file, it monitors system activity and writes events to the `Microsoft-Windows-Sysmon/Operational` channel. The tool is maintained by Microsoft.

The purpose is durable, detailed telemetry. Standard Windows Security logging records many important events, but it does not record every process creation command line or every network connection by default. Sysmon fills that gap. Common event types include process creation, network connection, image load, file creation, registry events, remote thread creation, and DNS query events, depending on configuration and version.

This note is the tool reference for Sysmon. The conceptual treatment of Sysmon as a log source is in [[Sysmon]]. Both notes exist because the forensic question is different: one asks what Sysmon is as an artefact source, the other asks how to handle it as a tool and configuration.

### Why the tool exists

Windows provides a rich event logging framework, but the default configuration is designed for system management rather than investigation. A responder often needs to answer questions such as "what command line started this process", "which process opened this network connection", and "what file was written by that process". Sysmon was built to answer exactly those questions.

The tool is free and widely deployed. That makes its logs common in investigations. It also makes them predictable for attackers, who may try to disable the service or clear its channel. See [[Log-Tampering-Indicators]].

### Terminology defined at first use

- Event ID: a number that identifies the Sysmon event type, such as 1 for process creation.
- Configuration file: an XML file that defines which event types Sysmon records and which paths or processes are excluded.
- Channel: the Windows Event Log destination. Sysmon uses `Microsoft-Windows-Sysmon/Operational`.
- Driver: a kernel component that observes low-level system activity.
- Process GUID: a Sysmon identifier that links events from one process instance.
- Hash: a cryptographic digest computed by Sysmon for an image, often SHA-256.
- Exclusion: a rule that prevents certain events from being recorded.
- Working copy: a verified duplicate of evidence. See [[Original-vs-Forensic-Image-vs-Working-Copy]].

### Supported operating systems and evidence formats

Sysmon runs on supported Windows client and server versions. It writes EVTX (Windows Event Log binary format) records. It does not write a proprietary log format. It can be configured to write to a custom channel in newer versions.

| Evidence type | Location | Relevance |
|---|---|---|
| Sysmon operational log | `Microsoft-Windows-Sysmon/Operational.evtx` | Main event source |
| Sysmon configuration in registry | `HKLM\SYSTEM\CurrentControlSet\Services\SysmonDrv\Parameters` | Defines what was recorded |
| Sysmon service and driver | `HKLM\SYSTEM\CurrentControlSet\Services\Sysmon` and `SysmonDrv` | Confirms installation and state |
| Sysmon binary | `Sysmon.exe` or `Sysmon64.exe` | Version evidence |
| Archived logs | Collected EVTX files | Offline analysis |

A responder should collect the configuration and service keys with the logs. Without them, an absence of events is hard to interpret.

### A simple example

An analyst receives a collected Sysmon operational log. Before hunting, they recover the Sysmon configuration from the registry hive in the same collection. The configuration shows that DNS events were not enabled. The analyst records that absence as a collection and configuration limitation, not as evidence that no DNS activity occurred. They then parse the log with [[EvtxECmd]] and hunt with [[Hayabusa]].

## 2. Technical internals

### Architecture and components

Sysmon has a user-mode service, a kernel driver, and an Event Log provider. The diagram shows how activity becomes evidence.

```mermaid
flowchart TD
  A["System activity process network file registry"] --> B["Sysmon driver and service"]
  B --> C["Configuration filter"]
  C --> D["Sysmon event provider"]
  D --> E["Windows Event Log service"]
  E --> F["Operational EVTX file"]
  F --> G["Collection by KAPE or FTK Imager"]
  G --> H["Parsing by EvtxECmd Hayabusa or Chainsaw"]
```

System activity reaches the driver and service. The configuration filter decides which events are emitted. The event provider publishes them to the Windows Event Log service, which writes EVTX records. Collection and parsing happen later. The configuration filter is the critical forensic link: it defines what the log can possibly contain.

### Event structure and identifiers

Each Sysmon record contains a system section with the event ID and timestamp, and an event data section with fields relevant to the event type. Process creation includes the image path, command line, parent process, user, and process GUID. Network connection includes the source and destination addresses, ports, and process information.

Event numbering has changed over time. Common IDs in current deployments include 1 process creation, 2 file creation time changed, 3 network connection, 4 Sysmon service state changed, 5 process terminated, 6 driver loaded, 7 image loaded, 8 CreateRemoteThread, 9 RawAccessRead, 10 process access, 11 file created, 12 and 13 and 14 registry events, 15 file stream created, 16 Sysmon config state changed, 17 and 18 named pipe events, 19 and 20 WMI events, 21 and 22 DNS events, 23 file deleted, 24 clipboard change, and 25 and 26 process tampering. Treat this list as a guide, not a fixed contract. Verify against the installed version's documentation.

### Installation and dependencies

Installation requires an elevated Windows session. The documented basic form is `sysmon64.exe -i <config.xml>` for installation and `sysmon64.exe -u` for uninstall. Changing configuration uses `-c <config.xml>`. The binary and configuration are distributed by Microsoft Sysinternals; configuration files are often sourced from community projects and must be reviewed before use.

In forensics, installing Sysmon during an examination is generally wrong. It changes the system and creates new events. The tool note describes installation so that an analyst can understand how evidence was created and can build a laboratory. Deployment belongs to an authorised security programme, not to evidence preservation.

### Interface

Sysmon has a small command-line interface for management and a Windows Event Log channel for output.

| Command | Purpose | Caution |
|---|---|---|
| `sysmon64.exe -i config.xml` | Install with configuration | Changes the system; lab or authorised deployment only |
| `sysmon64.exe -c config.xml` | Apply new configuration | Changes which events are recorded |
| `sysmon64.exe -u` | Uninstall | Destroys future telemetry; do not use in casework |
| `sysmon64.exe -c` with list options | Show current configuration | Read-only; useful for documentation |
| `wevtutil` queries | Read or export the channel | Prefer a working copy for analysis |

### Important configuration concepts

A good configuration balances detail and volume. Broad process creation capture is useful. Capturing every image load can generate enormous data. Exclusions reduce noise but can hide attacker activity in excluded paths. Record the configuration hash and the source of the configuration file.

Configuration changes produce event ID 16, which records state changes. A gap in Sysmon events may follow a configuration change rather than an attack. Check for event ID 4 and 16 when evaluating a gap.

### Evidence integrity behaviour

Sysmon writes to the live event log while the system runs. That is normal system behaviour, not contamination by the examiner. Contamination occurs when an examiner installs, reconfigures, or stops Sysmon on a system under examination. Collect a working copy and analyse that copy. Use [[KAPE]] or [[FTK-Imager]] for collection.

A hash of a collected Sysmon EVTX file confirms copy integrity. It does not prove that the service was running for the whole period of interest.

## 3. Forensic analysis

### Observable evidence

Sysmon events are observations recorded by the driver at the time of activity. A process creation event records the image path and command line as observed. A network event records addresses and the owning process. These are strong observations, but they depend on configuration and on the accuracy of the system clock.

Interpretation follows separately. A PowerShell command line is an observation. Calling it malicious requires context such as the parent process, encoded content, network destination, and surrounding activity.

### Artifact creation and storage location

Records are created by the Sysmon provider and stored in the EVTX file for the configured channel. The configuration lives in the registry. The driver and service registration also live in the registry. Collect all three.

If Sysmon is not installed, there is no Sysmon channel. If it was installed and later removed, the EVTX file may remain. An old log without current service registration is a common finding. State the installation state separately from the log contents.

### Supported and unsupported conclusions

Supported conclusions include which process command lines were recorded, which network connections were observed, and which configuration was in force at collection time. Sysmon process GUIDs support linking events from one process instance across event types.

Unsupported conclusions include complete process history, complete network history, and user attribution without additional evidence. Exclusions, driver failures, log rotation, and clearing all limit coverage. A processed event does not prove that the process succeeded or that a human issued the command.

### Reliability and limitations

- Coverage is defined by configuration, which may change over time.
- Event IDs and fields differ between Sysmon versions.
- High-volume configurations can rotate logs quickly, losing older evidence.
- An attacker with administrative rights can stop the service or clear the channel.
- Timestamps depend on the source clock. See [[Clock-Synchronization]].
- Command lines can be truncated or obfuscated by the producing process.

### Correlation

Sysmon process creation links well to [[Hayabusa]] detections, [[Chainsaw]] hunts, and [[Plaso]] filesystem events. Network events can be compared with [[Wireshark]] or [[Zeek]] captures. Process GUIDs help join events within Sysmon. For cross-source joins, use parent process IDs, image paths, and normalised time. See [[Event-Correlation]].

### Alternative explanations

A missing Sysmon event can mean an exclusion, a configuration change, a stopped service, log rotation, or clearing. A suspicious command line can come from an administrator, installer, or attacker. A process access event can come from security software. List the alternatives and identify the evidence that distinguishes them.

## 4. Practical implementation

### Recovering the configuration from a collected hive

Use a registry parser on a working copy of the SYSTEM hive. Validation status: NOT_TESTED; commands checked against documented registry paths but not executed here.

```powershell
New-Item -ItemType Directory -Force -Path C:\case\output\sysmon
reg load HKLM\CASE_SYSTEM C:\case\working\SYSTEM
reg query HKLM\CASE_SYSTEM\CurrentControlSet\Services\SysmonDrv\Parameters /v Rules
reg unload HKLM\CASE_SYSTEM
```

`reg load` mounts the hive read-write under a temporary key; use a working copy only. The query reads the `Rules` value that holds the configuration. `reg unload` releases the hive. Never load a hive from the original evidence. Safer alternatives are dedicated registry parsers that read the hive without mounting it.

### Parsing the operational log

```powershell
EvtxECmd.exe -d "C:\case\working\Sysmon" --csv "C:\case\output\sysmon" --csvf sysmon.csv --co
```

This parses collected Sysmon EVTX files into CSV. Use `--inc` to focus on selected event IDs when the log is large. Record the filter. Expected output includes the console metrics and a CSV with mapped fields. Exact counts depend on the dataset.

### Hunting with a rule engine

```powershell
hayabusa.exe dfir-timeline -d "C:\case\working\Sysmon" -t JSONL -U -o "C:\case\output\sysmon\sysmon.jsonl"
```

This builds a UTC-normalised JSONL timeline from the Sysmon logs. Use `--include-eid` for a focused pass. Compare rule matches with the raw event fields before reporting them.

### Illustrative process creation fields

```text
Image,CmdLine,ParentImage,User,ProcessId,ProcessGuid,UtcTime
```

These fields illustrate a process creation event; they are not captured output. `ProcessGuid` is a per-boot identifier from Sysmon. It is useful inside one Sysmon data set but should not be treated as a universal host identifier.

### Common errors and troubleshooting

| Symptom | Likely cause | Response |
|---|---|---|
| No Sysmon channel | Not installed or custom channel used | Check registry service keys and all EVTX files |
| Events stop at a date | Service stopped, config changed, or log cleared | Check event IDs 4 and 16 and file timestamps |
| Many events missing | Exclusions in configuration | Recover and read the configuration |
| Wrong event ID meaning | Version difference | Verify against the installed Sysmon version |
| Command line truncated | Source process behaviour | Do not infer missing content |

### Validation procedure

Record the Sysmon binary version, configuration hash, channel name, collected EVTX hashes, and parser versions. Compare a sample of events between [[EvtxECmd]] and [[Event-Log-Explorer]]. Check that the configuration explains the observed event types. Archive the registry keys with the case record.

## 5. Advanced techniques

### Laboratory deployment

Build a Windows virtual machine, take a snapshot, install Sysmon with a reviewed configuration, and generate synthetic activity. Confirm which event IDs appear. This gives a controlled reference for field names and configuration effects. Never deploy a test configuration on a production system without authorisation.

### Configuration analysis

Compare the recovered configuration with a known baseline. New exclusions can indicate legitimate tuning or deliberate evasion. Event ID 16 records configuration state changes. Correlate the change time with other administrative actions.

### Cross-source correlation

Join Sysmon process GUID and process ID to [[Volatility-3]] process listings from a memory image. Join network events to [[Zeek]] connection logs. Join file creation events to [[Plaso]] filesystem timelines. Agreement across independent sources strengthens a finding; disagreement must be explained by time, scope, or clock differences.

### Detecting tampering

Look for event IDs 4 and 16, event ID 1102 in the Security log, and gaps in record IDs. [[Chainsaw]] can detect record ID gaps directly. A service stop followed by a gap is a stronger indicator than a gap alone. See [[Log-Tampering-Indicators]] and [[Missing-Log-Analysis]].

### Large-scale telemetry

Sysmon logs grow quickly on busy hosts. Central collection through Windows Event Forwarding or an endpoint platform reduces loss from local rotation. For forensic analysis, record which hosts forwarded events and which collected locally. A forwarded event carries source computer information that must be preserved in the timeline.

## Related notes

- [[Sysmon]] —conceptual treatment of Sysmon as a Windows log source.
- [[Hayabusa]] —rule-based hunting over Sysmon events.
- [[Chainsaw]] —Sigma hunting and gap detection over Sysmon logs.
- [[EvtxECmd]] —field-level parsing of the operational log.
- [[Event-Log-Explorer]] —visual verification of individual events.
- [[Windows-Event-Logs]], [[Event-Correlation]], [[Log-Integrity]].

### Worked example: interpreting a process tree

A useful Sysmon exercise is to reconstruct a short process tree from a collected operational log. The question is whether a generated script process was started by a shell and whether it opened a network connection. The analyst works on a copy of the log and records the configuration recovered from the SYSTEM hive.

The first check is coverage. If the recovered configuration did not enable network connection events, the analyst cannot answer the second part of the question from Sysmon alone. They record that limitation and look for network evidence in [[Wireshark]] or [[Zeek]] instead. This step comes before hunting. Many incorrect findings come from assuming that Sysmon records everything.

The second check is event structure. Process creation events carry `ProcessGuid`, `ProcessId`, `ParentProcessGuid`, `Image`, `CommandLine`, and `User`. A process tree built from `windows.pstree` in [[Volatility-3]] or from Sysmon parent GUIDs can show relationships. Process IDs alone are weak links because they can be reused. GUIDs are stronger within one Sysmon data set but are not universal identifiers.

| Field | Supported statement | Unsupported statement |
|---|---|---|
| `Image` | Path recorded in the event | That the file was genuine |
| `CommandLine` | Text recorded at creation | That the command succeeded |
| `ParentProcessGuid` | Relationship in Sysmon data | That a human launched the parent |
| `UtcTime` | Time recorded by Sysmon | That the system clock was correct |
| Event ID 3 | Connection recorded by the driver | That data was transferred |

The third step is correlation. The analyst takes the child process GUID and searches network events for the same GUID. If a match exists, the observation supports a relationship between that process instance and the connection. The interpretation is that the process likely initiated the connection. The assumption that the activity was malicious requires command content, destination reputation, or independent host evidence.

Timestamps require care. Sysmon writes UTC values in event data, while event viewers may display local time. The analyst normalises all times to UTC before comparing with logs from other hosts. Clock drift on the source host remains possible. See [[Clock-Synchronization]].

The report then includes a limitation paragraph. It states which event IDs were enabled, whether any configuration change events were present, and whether the log had gaps. Event ID 16 can show configuration changes; event ID 4 can show service state changes. A gap without those events can still result from rotation or clearing. [[Chainsaw]] gap detection can add a structural check. The finding does not claim complete process history.

### Configuration changes and their effect on evidence

The most common mistake in Sysmon analysis is reading the log without recovering the configuration. A log without a configuration has unknown coverage. The examiner cannot say whether DNS events, image loads, or file creation events were enabled. Always collect the registry keys with the EVTX file. A second mistake is treating all event IDs as stable across versions. Fields and numbering have changed; verify against the installed version. A third mistake is assuming that a missing event means no activity. Exclusions and log rotation are ordinary explanations.

| Mistake | Consequence | Correction |
|---|---|---|
| Configuration not collected | Coverage unknown | Collect SYSTEM hive and service keys |
| Version assumed | Wrong field meaning | Record binary version |
| Event IDs treated as fixed | Mislabelled detections | Check version documentation |
| Exclusions ignored | False absence claims | Read configuration rules |
| Local time compared with UTC | False sequence | Normalise to UTC |

A fourth mistake is reconfiguring Sysmon on a system under examination. That changes future logging and produces event ID 16. It belongs to an authorised deployment programme, not to evidence preservation.

A checklist for each case:

1. Record installation state and binary version.
2. Recover the configuration from a working copy of the registry hive.
3. Hash the configuration value and the EVTX files.
4. Note enabled event types and exclusions.
5. Check for event IDs 4 and 16 that indicate state changes.
6. Parse the log with a field-level tool.
7. Verify one alerted event in a viewer.
8. Correlate with logs or memory from a different source.
9. Write a coverage limit paragraph.
10. Preserve all records with the case file.

Consider a host where Sysmon was installed after the suspected incident. The log begins on the installation date. Events before that date are absent because the tool did not exist, not because the activity did not happen. The report must say that Sysmon coverage started at installation. Without that sentence, a reader may treat the log start as the start of hostile activity.

## References

- [Sysinternals Sysmon Documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-27.
- [Sysmon Event IDs and Fields](https://github.com/SigmaHQ/sigma/wiki/Sysmon-Event-IDs) — SigmaHQ. Accessed 2026-11-27.
- [SwiftOnSecurity Sysmon Configuration](https://github.com/SwiftOnSecurity/sysmon-config) — SwiftOnSecurity. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006, historical guidance. Accessed 2026-11-27.
- [Windows Event Log MS-EVEN6 Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-even6/) — Microsoft. Accessed 2026-11-27.
- [Hayabusa Windows Logging and Sysmon Resources](https://yamato-security.github.io/hayabusa/resources/windows-logging/) — Yamato Security. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
