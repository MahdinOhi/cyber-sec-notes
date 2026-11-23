---
title: Endpoint Telemetry
aliases:
  - Endpoint Telemetry Collection
  - Host Telemetry
tags:
  - system-security
  - endpoint-security
  - telemetry
  - monitoring
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Endpoint Telemetry

> [!info]+ Key idea
>
> Endpoint telemetry is the stream of security-relevant events an endpoint produces about what it is doing: which processes ran, which files changed, which network connections opened, which accounts logged on, and which registry or configuration values were written. Detection products cannot reason about an attack they cannot see, so telemetry is the raw material for every detection, hunt, and investigation.

## What telemetry is and why it exists

An endpoint (a laptop, desktop, or server) performs thousands of small actions every second. A user double-clicks a document, an application loads a library, a browser opens a connection, a service writes a log. Almost all of these actions are harmless. A few are the visible trace of an intrusion.

Telemetry is the systematic recording of a selected subset of those actions, plus enough context to interpret them later. The word "telemetry" literally means "remote measurement": data is measured on the host and sent somewhere else for analysis. In security practice, an agent (a small program installed on the endpoint) collects events and forwards them to a central store such as a SIEM (Security Information and Event Management system, a platform that collects and correlates logs) or an EDR (Endpoint Detection and Response, a product that records endpoint activity and supports investigation and response).

The purpose is not to record everything. A busy workstation can generate millions of events per day, and storing all of them is expensive and slow to search. The purpose is to record the right things: the events that let an analyst answer, after an incident, "what actually happened on this machine, in what order, and caused by whom?"

> [!note]+ How this note relates to logging notes
>
> This note explains telemetry as a data source for endpoint detection: what to collect, how collection works, and the trade-offs. The operating-system logging mechanisms themselves are covered in [[Host-Logging]] in this module and in [[Logging-and-Auditing]] in Module 2. Read those for `auditd` rule syntax, Windows audit policy configuration, and log retention mechanics; this note does not repeat them.

## The five core telemetry categories

Most endpoint detection designs collect five families of events. Each family answers a different question.

### Process telemetry

Process telemetry records program execution: the image path, the full command line, the parent process, the user or logon session, the process identifier (PID), and often a hash of the executable. This is the most important category because nearly every attack ultimately runs code.

The parent-child relationship matters as much as the process itself. A browser spawning `powershell.exe` with an encoded command is far more suspicious than a user launching PowerShell from the Start menu. To make this reliable across reboots, products assign a process GUID (a globally unique identifier) so events can be correlated even when the operating system reuses a PID.

On Windows, Sysmon Event ID 1 provides this data with full command lines for both the current and parent process, and Event ID 5 records termination. On Linux, process execution can be observed through `auditd` `execve` rules, eBPF (a Linux kernel technology that runs small verified programs in kernel space) tracepoints, or shell/process accounting. See [[Sysmon]] and [[Windows-Event-Logs]] for the Windows event details.

### Network telemetry

Network telemetry records connections: source and destination addresses and ports, protocol, direction, the owning process, and sometimes the requested hostname or URL. It answers "which program talked to which system?"

Endpoint-level network telemetry has an advantage over firewall or netflow data: it attributes a connection to a specific process. A connection to an unfamiliar IP address is ambiguous; the same connection originating from `svchost.exe` versus from an unsigned binary in a user's downloads folder is not.

Sysmon Event ID 3 records TCP and UDP connections with the source process, IP addresses, port numbers, and hostnames, but it is disabled by default and must be enabled in the configuration. Event ID 22 records DNS queries, which are especially valuable because malware usually resolves a command-and-control (C2, an attacker-controlled server that communicates with installed malware) domain before connecting to it.

### File telemetry

File telemetry records creation, modification, deletion, and renaming of files, usually with the full path, the acting process, and sometimes a hash of the file content. It answers "what did the attacker write, and where?"

The most valuable paths are those that grant persistence or deliver code: Windows Startup folders, the `Windows\Temp` and user `AppData` directories, browser download directories, and system directories. On Windows, Sysmon Event ID 11 logs file creation and Event IDs 23 and 26 log deletion (23 additionally archives a copy of the deleted file). Event ID 15 captures named file streams, which is how browsers attach the "mark of the web" and how some malware hides payloads.

### Registry and configuration telemetry

On Windows, the registry is the central configuration database, and attackers use it to store payloads, disable defenses, and achieve persistence. Registry telemetry records key creation and deletion (Sysmon Event ID 12), value writes (Event ID 13), and renames (Event ID 14). Event ID 13 records the actual value written for numeric (DWORD and QWORD) values, which is what makes it possible to tell whether a Run key was pointed at a legitimate updater or at malware.

On Linux, the equivalent data lives in configuration files under `/etc`, in systemd unit files, in user shell profiles, and in cron tables. The telemetry equivalent is file-integrity monitoring plus `auditd` watches on those paths. [[Persistence-Detection]] covers the specific mechanisms and audit commands.

### Logon and identity telemetry

Logon telemetry records who authenticated, from where, using which method, and with which result. It answers "was this action performed by the legitimate user?" Windows Security log Event ID 4624 records a successful logon and 4625 a failed one; the logon type field distinguishes an interactive console logon from a network logon or a scheduled task. PowerShell script block logging (Event ID 4104) is also identity-adjacent because it captures the commands a user or attacker executed. See [[Windows-Event-Logs]] for the event IDs and auditing policy.

## Collection architecture

Telemetry collection is a pipeline with five stages. Understanding the stages helps you reason about where data can be lost or manipulated.

```mermaid
flowchart LR
    A["Endpoint activity<br/>process, file, network, registry, logon"] --> B["Kernel and OS providers<br/>ETW, eBPF, auditd, callbacks"]
    B --> C["Local agent<br/>filter, enrich, buffer"]
    C --> D["Local event store<br/>Sysmon Operational, journal"]
    D --> E["Forwarder<br/>WEF, syslog, EDR service"]
    E --> F["Central store<br/>SIEM or EDR cloud"]
    F --> G["Analytics<br/>detections, hunts, dashboards"]
```

### Stage 1: observation sources

An agent cannot simply "ask the operating system what happened" after the fact; it must subscribe to event sources as events occur. The main sources are:

- Windows ETW (Event Tracing for Windows), a high-performance kernel and user-mode tracing framework that many security products subscribe to.
- Kernel callbacks and filters, such as the process-creation and image-load callbacks used by EDR drivers, and file-system minifilters that observe file writes.
- Windows Security, System, and Application event logs, plus the Sysmon Operational log.
- Linux `auditd`, which hooks system calls through the kernel audit subsystem.
- eBPF programs attached to kernel tracepoints or kprobes, used by modern Linux EDR agents for low-overhead observation.

The choice of source determines the blind spots. A purely user-mode agent can be bypassed by kernel malware; a kernel driver sees more but is harder to write safely and can destabilise the host if it has a bug. Sysmon itself runs as a protected process (a Windows protection level that restricts user-mode interaction) and its driver is a boot-start driver, so it can capture activity very early in boot. Even so, the Sysmon documentation is explicit that it does not hide itself from attackers and does not analyse the events it generates.

### Stage 2: local agent processing

The agent filters, enriches, and buffers events before forwarding. Filtering drops known-noise events (for example, a software updater creating thousands of temporary files). Enrichment adds context the raw event lacks: the file's hash, whether the binary is signed and by whom, the process's parent chain, geo-IP information for an address, or a reputation score from a cloud service. Buffering absorbs bursts so that a network outage does not lose events.

> [!warning]+ Filtering is a security decision
>
> Every exclusion is a blind spot. If the agent drops all events from a "trusted" updater and that updater is compromised or abused (a supply-chain or living-off-the-land-trust scenario), the malicious activity is invisible. Record and review exclusions as security-relevant configuration, not as performance tuning.

### Stage 3: local store and forwarding

Events are normally written to a local log first and then forwarded. On Windows, Sysmon writes to `Applications and Services Logs/Microsoft/Windows/Sysmon/Operational`; forwarding can use Windows Event Forwarding (WEF) or an EDR agent. On Linux, events may go to `/var/log/audit/audit.log` via `auditd`, to the systemd journal, or to a vendor agent's own store. Forwarding must be reliable and authenticated: an attacker who can stop the forwarder creates a gap in the timeline.

### Stage 4: central store and schema normalisation

Different sources describe the same concept differently. One calls it `Image`, another `process.executable`, another `exe`. A normalisation layer maps fields into a common schema such as ECS (Elastic Common Schema), ASIM (Advanced Security Information Model, used in Microsoft Sentinel), or a vendor's internal model. Without normalisation, a detection rule cannot be written once and applied to both Windows and Linux data.

### Stage 5: analytics and feedback

Detections, dashboards, and hunts consume the normalised data. Crucially, this stage feeds back into stage 2: when analysts find that a detection is noisy or that an important event is missing, the collection configuration is changed. Telemetry design is iterative, not a one-time setup.

## Volume, retention, and privacy trade-offs

### Volume

Telemetry volume is the central engineering constraint. A single Sysmon configuration that logs every image load (Event ID 7) or every process access (Event ID 10) can produce enormous event counts; the Sysmon documentation specifically warns that image-load monitoring generates a significant amount of logging, and that process-access monitoring should use filters to remove expected accesses. A practical strategy is tiered collection:

- Collect high-value, low-volume events everywhere (process creation, logons, persistence-related registry writes).
- Collect high-volume events (DNS queries, all network connections, image loads) only on high-value hosts or during an active hunt, and filter aggressively.
- Sample or aggregate where an exact event list is not needed, such as counting connections per process rather than storing each one.

### Retention

Retention means how long data is kept. Detection needs days to weeks of searchable data; incident response often needs months, because an intrusion may have begun long before it was discovered. A common design keeps recent data in fast, expensive storage ("hot") and older data in cheaper, slower storage ("warm" or "cold"). NIST SP 800-61 Rev. 2 notes that the value of log data decreases with age but that older data is sometimes the only evidence of an early-stage compromise. The right retention period is a risk decision, not a default.

### Privacy

Endpoint telemetry can reveal sensitive information: command lines sometimes contain passwords or tokens, clipboard content (Sysmon Event ID 24) can contain anything the user copied, and DNS queries reveal browsing behaviour. Privacy controls therefore matter:

- Data minimisation: collect the fields needed for the detection use case, not every available field.
- Purpose limitation and access control: restrict who can query raw telemetry and log that access.
- Masking or hashing of sensitive fields where full values are not needed.
- Clear notice and legal basis, especially for employee monitoring, which is regulated differently in different jurisdictions.

> [!tip]+ Practical rule
>
> If you cannot explain which detection or investigation question a telemetry field supports, do not collect it. "It might be useful someday" is the path to high cost and high privacy risk.

## Practical inspection on Windows and Linux

The commands below illustrate how to verify that telemetry is actually arriving. They assume a lab VM: Windows 11 23H2 with Sysmon installed, or Ubuntu 24.04 with `auditd`. They are read-only and safe, but querying large logs can be slow.

### Windows: check that Sysmon is active and count recent process-creation events

```powershell
# Requires: elevated PowerShell (Run as Administrator) for reliable log access
# Purpose: confirm the Sysmon service exists and count Event ID 1 in the last 24 hours
Get-Service -Name Sysmon64 | Select-Object Name, Status, StartType

$since = (Get-Date).AddHours(-24)
$ids   = Get-WinEvent -FilterHashtable @{
    LogName   = 'Microsoft-Windows-Sysmon/Operational'
    Id        = 1
    StartTime = $since
} -ErrorAction SilentlyContinue
"Sysmon process-create events in last 24h: $(@($ids).Count)"
```

Line by line: `Get-Service` checks the driver-backed service is Running; `Select-Object` keeps only the useful columns. `$since` calculates the lower time bound. The hashtable passed to `Get-WinEvent -FilterHashtable` filters by log, event ID, and start time at the source, which is far faster than retrieving all events and filtering in PowerShell. `-ErrorAction SilentlyContinue` suppresses the error that occurs when no events match. The final line prints the count.

Expected output (illustrative):

```text
Name     Status  StartType
----     ------  ---------
Sysmon64 Running Automatic

Sysmon process-create events in last 24h: 1483
```

Common errors: "No events were found that match the specified selection criteria" means the filter is too narrow or Sysmon is not logging; "The event log ... does not exist" means Sysmon is not installed or the log name differs. Verify with `Get-WinEvent -ListLog *sysmon*`. If access is denied, run the shell elevated.

### Linux: check audit daemon status and recent process-execution records

```bash
# Requires: root or sudo to read /var/log/audit/audit.log
# Purpose: confirm auditd is running and show recent execve records
sudo systemctl is-active auditd

sudo ausearch -m execve -ts recent | head -n 20
```

`systemctl is-active` prints `active` if the auditing daemon is running. `ausearch -m execve` selects process-execution records; `-ts recent` limits to the current time window; `head` keeps the output readable. Expected output begins with `----` separators followed by lines such as:

```text
# Example output on Ubuntu 24.04 (illustrative)
type=SYSCALL msg=audit(1732387200.123:456): arch=c000003e syscall=59 success=yes exit=0 ... exe="/usr/bin/bash"
type=EXECVE msg=audit(1732387200.123:456): argc=2 a0="bash" a1="-c"
```

If `ausearch` returns nothing, either no `execve` rule is loaded or the time window is empty. Verify rules with `sudo auditctl -l` and confirm the log path in `/etc/audit/auditd.conf`. A full explanation of writing audit rules belongs in [[Host-Logging]] and Module 2's [[Logging-and-Auditing]].

## Advanced considerations

- Time synchronisation is a hidden dependency. If hosts disagree about the current time, a correlation across machines produces an impossible sequence. Use a single trusted time source and record the time zone of each event; Sysmon timestamps are in UTC.
- Clock changes and log clearing are attacker techniques. Monitor for Event ID 4 (Sysmon service state changed) and for Windows Security events that indicate the log was cleared.
- Agent health is a monitoring target in its own right. A dead agent looks exactly like a quiet, healthy host unless you alert on "no telemetry received for N hours."
- Encrypted or compressed traffic hides payload content but not connection metadata; endpoint telemetry is often the only place where the process behind an encrypted connection is visible.
- Modern EDR products combine local telemetry with a cloud graph that links processes, files, and identities across the estate. That raises the privacy and retention stakes because correlation makes apparently harmless events revealing.
- Detection engineering should treat telemetry coverage as measurable: map each MITRE ATT&CK technique you care about to the data source needed to detect it, then verify that the data source is actually enabled. [[Behavioral-Detection]] expands on this mapping.

## Summary

Telemetry is the evidence base of endpoint security. Five categories (process, network, file, registry/configuration, and logon) cover most of what an investigator needs. The collection pipeline runs from kernel and OS providers through a local agent and store to a central analytics platform, and every stage is a place where data can be filtered, lost, or tampered with. More data is not automatically better: volume, retention cost, and privacy all push toward collecting less. The correct approach is to choose telemetry deliberately for the detections you intend to build, verify it arrives, and review the configuration as an attacker would.

## References

- [Sysmon - Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft (Mark Russinovich and Thomas Garnier), updated 2026-09-10. Accessed 2026-11-23.
- [Event Tracing for Windows](https://learn.microsoft.com/en-us/windows/win32/etw/about-event-tracing) — Microsoft Learn, current. Accessed 2026-11-23.
- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [CIS Control 8: Audit Log Management](https://www.cisecurity.org/controls/v8/audit-log-management) — Center for Internet Security, CIS Controls v8. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [Elastic Common Schema reference](https://www.elastic.co/guide/en/ecs/current/index.html) — Elastic, current. Accessed 2026-11-23.
