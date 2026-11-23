---
title: Host Logging
aliases:
  - Endpoint Logging
  - Host Log Sources
tags:
  - system-security
  - endpoint-security
  - logging
  - forensics
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Host Logging

> [!info]+ Key idea
>
> Host logging is the disciplined collection, storage, and forwarding of security-relevant events from an endpoint. Detection rules, EDR investigations, and incident response all depend on it. An event that was never recorded, was overwritten, or has the wrong timestamp cannot be used as evidence.

This note describes the main Windows and Linux log sources, how collection is configured, how retention and forwarding work, and why time synchronisation is not optional. [[Endpoint-Telemetry]] covers the agent-side view; this note focuses on the operating-system logs themselves.

---

## Why host logging matters

Security tools answer questions, but only if the data exists. Consider a typical investigation:

- When did the suspicious process start? That needs process-creation logs with timestamps.
- What did it connect to? That needs network or DNS logs.
- Which user was signed in? That needs authentication logs.
- Did it modify configuration? That needs file and registry audit logs.
- Did the same thing happen on other machines? That needs central collection and a common time base.

If any of those sources is missing, the investigation stalls. Logging is therefore a foundational control, not an optional extra. Module 1's [[Logging-and-Auditing]] and [[Time-Synchronization]] introduced the ideas; this note applies them to endpoints.

> [!note]+ Logs versus telemetry
>
> Logs are records produced by the operating system or an application. Telemetry is a broader term for structured event data collected from endpoints, including logs and agent-generated events. [[Endpoint-Protection-Architecture]] describes the pipeline that carries both.

---

## Windows log sources

Windows stores events in named logs that can be queried with `Get-WinEvent` or Event Viewer.

### Security log

The Security log records authentication, account management, process creation when auditing is enabled, and access to audited objects. Important event identifiers include:

- 4624: successful logon.
- 4625: failed logon.
- 4688: process creation, including command line when configured.
- 4663: an attempt to access an audited object, when object-access auditing is configured.
- 4720: a user account was created.
- 1102: the audit log was cleared, a strong anti-forensics indicator.

Many of these events are not generated unless audit policy or Advanced Audit Policy settings enable them. Enabling 4688 with command-line capture is especially valuable because it reveals what a process was told to do.

### System and Application logs

The System log records service and driver events, including service installation and unexpected shutdowns. The Application log holds application-reported errors and warnings. Both are useful for establishing context around an incident.

### PowerShell logs

PowerShell is heavily used both legitimately and by attackers, so its logs are high value. Relevant logs include:

- Microsoft-Windows-PowerShell/Operational, where script block logging records event ID 4104 with the content of executed script blocks.
- Microsoft-Windows-PowerShell/WmiEvent, if enabled.
- Module logging and transcription, which can produce additional records.

Script block logging can capture decoded commands even when an attacker tries to hide them with encoding. This makes it one of the most useful sources for detecting living-off-the-land activity ([[Endpoint-Threat-Landscape]]).

### Sysmon

System Monitor (Sysmon) is a Windows Sysinternals tool that installs a driver and logs detailed events into the Microsoft-Windows-Sysmon/Operational log. Commonly cited event IDs include:

- 1: process creation, with command line, parent process, and hashes.
- 3: network connection.
- 7: image (DLL) loaded.
- 8: remote thread creation.
- 11: file created.
- 12, 13, 14: registry object created, value modified, key renamed.
- 22: DNS query.

A good Sysmon configuration filters noise while keeping high-value events. [[Sysmon]] covers configuration in depth.

### Finding and reading logs

```powershell
# List Security-like logs and their current size settings
Get-WinEvent -ListLog 'Security', 'System',
    'Microsoft-Windows-PowerShell/Operational',
    'Microsoft-Windows-Sysmon/Operational' -ErrorAction SilentlyContinue |
    Select-Object LogName, RecordCount, IsEnabled, MaximumSizeInBytes |
    Format-Table -AutoSize

# Read recent process-creation events from the Security log
Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    Id        = 4688
    StartTime = (Get-Date).AddHours(-6)
} -ErrorAction SilentlyContinue |
    Select-Object -First 10 TimeCreated, Id, ProviderName |
    Format-Table -AutoSize
```

Explanation:

- `Get-WinEvent -ListLog` queries log configuration and record counts. `-ErrorAction SilentlyContinue` prevents an error if Sysmon is not installed. The selected fields show whether a log is enabled and how large it may grow.
- The second command reads events. `-FilterHashtable` is the efficient way to filter by log, identifier, and time; filtering at the source is much faster than retrieving everything and filtering afterwards.
- `Select-Object -First 10` limits output, and `Format-Table` keeps it readable.

Privileges: reading the Security log and Sysmon log typically requires elevation. Illustrative output (lab VM):

```text
LogName                                  RecordCount IsEnabled MaximumSizeInBytes
-------                                  ----------- --------- ------------------
Security                                        8241 True             209715200
Microsoft-Windows-Sysmon/Operational              317 True             104857600
```

Possible errors: `No events were found` means the event ID is not being generated; check audit policy. `Access is denied` means elevation is needed. Security implication: a `RecordCount` of zero for Sysmon means the tool is not collecting, which is a visibility gap. Verification: generate a harmless process in the lab and confirm a new event appears.

---

## Linux log sources

### auditd

The Linux audit daemon (auditd) records system calls according to rules, providing detailed evidence of file access, process execution, and configuration changes. Rules live in `/etc/audit/rules.d/` and are loaded with `augenrules` or `auditctl`. Events are written under `/var/log/audit/`.

Useful commands:

```bash
# Show the audit subsystem status: enabled, running, and failure mode
sudo auditctl -s

# List currently loaded rules
sudo auditctl -l

# Search events by key and show a readable report
sudo ausearch -k lab-file-watch -i | head -n 20

# Produce a summary report of events by type
sudo aureport --summary | head -n 20
```

- `auditctl -s` reports status fields such as `enabled` and whether the audit daemon is running.
- `auditctl -l` lists active rules, which is the verification step after adding one.
- `ausearch -k` finds events tagged with a rule key; `-i` interprets values.
- `aureport --summary` aggregates events into a readable summary.

Privileges: root. Possible errors: `Error sending request` means the audit daemon is not running; `no matches` means the key has not fired. Security implication: if auditd is not running, no audit events are recorded. Verification: confirm `enabled 1` from `auditctl -s` and that your rule appears in `auditctl -l`.

### journald

systemd's journal collects kernel and service messages into a structured store queried with `journalctl`.

```bash
# Show the last 50 system messages, newest last
journalctl -n 50 --no-pager

# Follow messages for one service in real time
journalctl -u ssh --follow

# Show kernel messages from the current boot
journalctl -k -b --no-pager | head -n 20

# Check how much disk space the journal uses
journalctl --disk-usage
```

- `journalctl -n 50` shows the last 50 entries; `--no-pager` prints directly.
- `-u ssh` filters to a systemd unit, and `--follow` streams new entries like `tail -f`.
- `-k` shows kernel messages and `-b` limits to the current boot.
- `--disk-usage` reports storage consumed by the journal.

Privileges: normal users see their own and many system messages; root sees everything. Possible errors: `No journal files were found` means logging is disabled or the store was removed. Verification: compare disk usage against the retention policy.

> [!warning+] Be careful with journal vacuuming
>
> `journalctl --vacuum-time=...` deletes old entries. It is a legitimate retention tool but destroys evidence. Use it only under a documented retention policy, never during an investigation.

### Other Linux sources

- `/var/log/auth.log` on Debian-family systems or `/var/log/secure` on RHEL-family systems records authentication.
- `/var/log/syslog` or `/var/log/messages` holds general system messages.
- Application logs such as `/var/log/nginx/access.log` and `/var/log/cups/` hold web and print activity.
- Shell history and process accounting are supplementary, and can be modified by a user, so treat them as lower-trust evidence.

---

## The log pipeline

Logging is a pipeline with four stages that must all work.

```mermaid
flowchart LR
    SRC["Sources: Security, Sysmon, PowerShell, auditd, journald"] --> COL["Collection and local buffering"]
    COL --> RET["Local retention and rotation"]
    RET --> FWD["Forwarding to central store"]
    FWD --> IDX["Indexing and correlation"]
    IDX --> USE["Detection, hunting, and investigation"]
    TIME["Trusted time source"] -.-> SRC
    TIME -.-> FWD
```

Reading the diagram: sources generate events, the host stores them locally, forwarding copies them to a central system, and indexing makes them searchable. Time synchronisation feeds both the source and the forwarding stage, because an event's timestamp must be comparable across machines.

### Collection

Collection means enabling the right sources. On Windows this involves audit policy plus Sysmon installation. On Linux it means loading audit rules and configuring the journal. Collection settings should be version-controlled and included in the system baseline, as described in [[Security-Configuration-Baselines]].

### Retention

Local retention is bounded by disk space. Windows logs have a maximum size and a behaviour when full (overwrite oldest, archive, or do not overwrite). Linux journals have rotation settings; audit logs have their own rotation.

Key decisions:

- How much local history is needed before forwarding fills the gap?
- What happens when the disk is full? Overwriting loses evidence; refusing to write can stop the system.
- How long does the central store keep data?

Short central retention is a common weakness: an incident discovered today may need evidence from three months ago. Balance cost against investigation needs and regulatory requirements.

### Forwarding

Forwarding copies events off the host so they survive device loss or tampering. Options include:

- Windows Event Forwarding, where a collector subscribes to events from managed hosts.
- A security agent that streams events to a cloud backend, as described in [[Endpoint-Protection-Architecture]].
- Linux log shippers such as rsyslog or Filebeat sending to a central server.
- journald's remote forwarding capabilities.

A key property is reliable delivery with buffering: if the link is down, events should queue locally and resume later. Another is authentication: the collector must verify the source, and the source must verify the collector, to prevent forged logs.

### Time synchronisation

All of the above is useless if clocks disagree. Use a trusted time source such as NTP (Network Time Protocol) or a domain time service, and monitor for drift. Windows provides `w32tm`; Linux provides `timedatectl` and `chronyc`.

```powershell
# Show Windows time service configuration and last sync
w32tm /query /status
```

```bash
# Show Linux clock and NTP status
timedatectl status
timedatectl show -p NTP --value
```

Purpose: verify that the host synchronises time. Illustrative Linux output:

```text
               Local time: Mon 2026-11-23 10:31:02 UTC
           Universal time: Mon 2026-11-23 10:31:02 UTC
                 NTP service: active
```

Possible errors: `NTP service: inactive` means no synchronisation; `w32tm : The service has not been started` means the Windows Time service is disabled. Security implication: skewed clocks can make an attacker's activity appear to happen at a different time, breaking correlation and timelines. Verification: compare the host clock with a trusted reference and repeat after a reboot.

---

## Practical: a small log-health check

The following read-only check confirms that key sources are enabled on a lab host.

```bash
#!/usr/bin/env bash
# Log-health check for an Ubuntu 24.04 lab host - read-only

echo "=== Log health check ==="

# 1. Is the journal receiving entries?
echo "Journal entries this boot: $(journalctl -b --no-pager | wc -l)"

# 2. Is auditd active and enabled?
echo "auditd active: $(systemctl is-active auditd 2>/dev/null)"
echo "auditd enabled: $(systemctl is-enabled auditd 2>/dev/null)"

# 3. How many audit rules are loaded?
echo "Audit rules: $(sudo auditctl -l 2>/dev/null | wc -l)"

# 4. Is time synchronisation on?
echo "NTP: $(timedatectl show -p NTP --value 2>/dev/null)"

echo "=== end ==="
```

Line-by-line explanation:

- Line 4 prints a heading.
- Line 7 counts journal lines from the current boot with `wc -l`. Very low numbers suggest logging problems.
- Lines 10-11 report whether auditd is currently active and enabled at boot. Both should be `active` and `enabled`.
- Line 14 counts loaded audit rules. Zero rules means no custom audit coverage.
- Line 17 reports whether network time synchronisation is on.
- Line 19 prints an end marker.

Illustrative output (lab VM):

```text
=== Log health check ===
Journal entries this boot: 1842
auditd active: active
auditd enabled: enabled
Audit rules: 9
NTP: yes
=== end ===
```

Possible errors: `sudo: a password is required` in an unattended run means interactive authentication is needed; run manually or configure a lab-only sudo rule. Verification: run the check after a reboot and confirm the values persist.

---

## Limitations and common mistakes

- Assuming a log exists. Most useful Windows events require audit policy to be enabled first.
- Too much logging. High-volume event IDs can fill disks and slow the host; filter deliberately.
- No forwarding. Local logs can be deleted by an attacker with administrative rights.
- Short retention. Evidence disappears before an investigation starts.
- Clock drift. Timelines become unreliable.
- Ignoring log tampering. Event ID 1102 on Windows means the audit log was cleared and should be treated as a serious signal.
- No verification. A logging configuration that was deployed but not enabled is a gap.

---

## Advanced considerations

- Structured logging: JSON-formatted logs are easier to query and normalise than free text; many modern agents emit structured events.
- Central indexing: storing logs centrally allows retrospective hunting after new indicators appear; see [[Endpoint-Detection-and-Response]].
- Integrity protection: write-once storage or signed log forwarding makes tampering harder.
- Coverage metrics: track the percentage of endpoints reporting logs within the last hour. A silent device may be compromised or simply broken; both need attention.
- Privacy: logs can contain personal data. Define access controls and retention in line with policy and law.
- Compliance mapping: many standards require audit logging and retention; see `12-Security-Standards-and-Frameworks/` as path text.
- Performance: audit rules on high-I/O paths can degrade performance. Test rule sets on a representative workload before fleet rollout.

---

## Where to go next

Read [[Endpoint-Telemetry]] for the agent-generated side of the data, [[Sysmon]] and [[Windows-Event-Logs]] for platform depth, and [[Endpoint-Detection-and-Response]] for how logs become detections. Module 8 provides hands-on practice, and the forensic value of these records is explored in `09-Digital-Forensics/` as path text.

---

## References

- [Sysmon documentation (Windows Sysinternals)](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft, current. Accessed 2026-11-23.
- [auditd(8) manual page](https://man7.org/linux/man-pages/man8/auditd.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [journalctl manual page](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — systemd project, current. Accessed 2026-11-23.
- [NIST SP 800-61 Revision 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
