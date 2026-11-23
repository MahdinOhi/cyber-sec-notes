---
title: Endpoint Security Incident Response
aliases:
  - Endpoint IR Workflow
  - Host Incident Response
tags:
  - system-security
  - endpoint-security
  - incident-response
  - forensics
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Endpoint Security Incident Response

> [!info]+ Key idea
>
> Endpoint incident response is the disciplined process of turning an alert into a contained, understood, and fully resolved event. The sequence is detect, triage, contain, investigate, eradicate, recover, and learn — mapped to NIST SP 800-61's four phases. Preserve evidence before you change anything, because containment actions destroy volatile data.

## Why endpoints need a repeatable workflow

An alert on an endpoint can be a false positive, a routine misconfiguration, or the beginning of a breach. The difference between a good and a bad outcome is rarely luck; it is whether the responder follows a sequence that avoids destroying evidence, contains the spread quickly, and verifies that the cause is gone.

NIST SP 800-61 Rev. 2 organises incident response into four phases: preparation; detection and analysis; containment, eradication, and recovery; and post-incident activity. The seven steps below expand that model for endpoint work.

> [!note]+ Relationship to other notes
>
> Detection mechanisms are in [[Malware-Detection-Fundamentals]] and the detection notes; monitoring and alert routing are in [[Endpoint-Monitoring]]; evidence sources are [[Windows-Event-Logs]], [[Sysmon]], and [[Endpoint-Telemetry]]. Disk-encryption recovery considerations are in [[Endpoint-Disk-Encryption]]; ransomware-specific recovery is in [[Ransomware-Protection]]. This note focuses on the workflow and the commands used during it.

> [!warning]+ Authorised labs only
>
> Practise these steps on an isolated VM you own, with a snapshot taken beforehand. Isolation and account-disable commands can interrupt network access and lock out users. Never apply them to a production system without authorisation, a change record, and a rollback plan.

## The workflow

```mermaid
flowchart TD
    P["Preparation<br/>inventory, baselines, tools, contacts"] --> D["1. Detect<br/>alert or report arrives"]
    D --> T{"2. Triage<br/>is it real and how severe?"}
    T -->|"False positive"| L["Document and tune"]
    T -->|"Confirmed or suspected"| C["3. Contain<br/>isolate host, preserve evidence first"]
    C --> I["4. Investigate<br/>timeline, scope, root cause"]
    I --> E["5. Eradicate<br/>remove malware, persistence, rotate secrets"]
    E --> R["6. Recover<br/>restore clean state, monitor closely"]
    R --> L2["7. Lessons learned<br/>report, detections, control changes"]
    L --> L2
    C -.->|"evidence preserved"| I
    I -.->|"scope may require more containment"| C
```

The dotted arrows are important. Evidence must be preserved before containment changes the host, and investigation often reveals additional hosts that require containment. The process is a loop until scope is understood, not a straight line.

### Preparation

Preparation happens before any incident: an accurate asset inventory, known-good baselines, working logging and forwarding ([[Endpoint-Monitoring]]), a documented contact list, pre-staged forensic tools, and rehearsed procedures. Without it, responders improvise — and improvised responses lose evidence.

### 1. Detect

Detection arrives as an EDR/antivirus alert, a SIEM correlation, a Sysmon or PowerShell event ([[Sysmon]], [[Windows-Event-Logs]]), or a user report. Record the time, the source, the affected host and user, and the rule or indicator that fired. Do not delete or "clean" anything yet.

### 2. Triage

Triage answers three questions quickly:

1. Is this real? Check the raw events behind the alert, file reputation, and process context. A quick false positive is closed and documented so the rule can be tuned.
2. How severe? Consider asset criticality, the account involved (ordinary user versus administrator), the technique (persistence or credential access is more serious than a benign policy warning), and the number of hosts affected.
3. What must be preserved now? Volatile evidence disappears fastest.

### 3. Contain

Containment stops further damage. Prefer network isolation over shutting the machine down, because shutdown destroys memory contents. The order is: preserve volatile evidence, then isolate, then decide whether to power off.

Isolation options, from least to most disruptive:

- EDR console isolation: use the product's "isolate device" action (for example in the Microsoft Defender portal). This is preferred because it keeps the agent connected for live response while blocking network traffic. No local command is invented here — use the documented console action for your product.
- Host firewall: block traffic with local rules when EDR isolation is unavailable. This cuts network access, including remote management, so use a local console or out-of-band access.
- Interface down: disable the network interface as a last resort.

### 4. Investigate

Build a timeline from the preserved evidence: first suspicious event, execution chain, persistence added, accounts used, systems contacted, and data accessed. Map actions to MITRE ATT&CK techniques so you can hunt for the same behaviour on other hosts. Determine patient zero and the full scope before declaring the incident over.

### 5. Eradicate

Remove the cause: delete malware and persistence entries ([[Persistence-Detection]]), rebuild compromised systems from trusted media where possible, patch the exploited vulnerability, rotate credentials and tokens that may have been stolen, and disable or reset compromised accounts. Eradication is incomplete if the initial access path is still open.

### 6. Recover

Return systems to normal operation: restore from known-clean backups ([[Ransomware-Protection]]), scan restored data, reconnect gradually, and monitor intensely for reinfection. Recovery is verified when the business process works and no new detections appear.

### 7. Lessons learned

Write a post-incident report: what happened, the timeline, the impact, what worked, what failed, and specific improvements with owners and dates. Feed new indicators and behaviour into detections, update baselines, and fix the control that allowed the intrusion. NIST treats this phase as essential to improving future response.

## Evidence preservation

Evidence is perishable. The order of volatility (from most to least fragile) guides collection:

1. CPU registers and memory
2. Network connections and routing/ARP state
3. Running processes, open handles, and loaded modules
4. Filesystem contents and logs
5. Backups, archived logs, and offline media

Collect the most volatile data first, and record the UTC time, the collector's identity, and a hash of each artifact. Work on copies, never on originals, and keep a chain of custody: who collected what, when, where it was stored, and who accessed it.

### Windows: collect volatile and log evidence

```powershell
# Requires: elevated PowerShell; lab VM with a snapshot taken first
# Purpose: collect volatile state and export the Security log to an evidence folder
$ev = 'C:\Lab\Evidence'
New-Item -ItemType Directory -Force -Path $ev | Out-Null        # 1

Get-Process | Select-Object Id, ProcessName, Path, StartTime |
  Export-Csv "$ev\processes.csv" -NoTypeInformation            # 2
Get-NetTCPConnection |
  Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess |
  Export-Csv "$ev\connections.csv" -NoTypeInformation          # 3
Get-CimInstance Win32_Process |
  Select-Object ProcessId, ParentProcessId, Name, CommandLine |
  Export-Csv "$ev\process_commandlines.csv" -NoTypeInformation # 4

wevtutil epl Security "$ev\Security.evtx"                      # 5
Get-FileHash "$ev\Security.evtx" -Algorithm SHA256 |
  Select-Object Path, Hash | Export-Csv "$ev\hashes.csv" -NoTypeInformation  # 6

Get-ChildItem $ev | Select-Object Name, Length, LastWriteTime   # 7
```

1. Creates the evidence directory; `-Force` is harmless if it already exists.
2. Exports the process list with paths and start times.
3. Exports live network connections with the owning PID.
4. Exports process command lines and parent PIDs via CIM — useful for finding the process that started the malware.
5. Uses `wevtutil epl` to save a binary copy of the Security log, preserving its structure.
6. Computes a SHA-256 hash of the exported log so the copy can be verified later.
7. Lists the collected artifacts with sizes and timestamps for the chain of custody.

Expected output (illustrative):

```text
Name                     Length LastWriteTime
----                     ------ -------------
processes.csv             18432 11/23/2026 10:31:00
connections.csv            2048 11/23/2026 10:31:01
process_commandlines.csv  22640 11/23/2026 10:31:02
Security.evtx           2097152 11/23/2026 10:31:03
hashes.csv                  512 11/23/2026 10:31:04
```

Errors: `wevtutil epl` requires elevation; `Get-NetTCPConnection` is unavailable on very old PowerShell versions (use `netstat -ano` as a fallback). If a CSV is empty, verify the command without `Export-Csv`. Store artifacts outside the suspect host as soon as possible.

### Linux: collect volatile state and logs

```bash
# Requires: root/sudo; lab VM with a snapshot taken first
EV=/root/lab_evidence
mkdir -p "$EV"
ps auxf > "$EV/processes.txt"                 # process tree
ss -tunap > "$EV/connections.txt"             # sockets with owning processes
sudo cat /proc/net/arp > "$EV/arp.txt"        # ARP cache
sudo cp /var/log/auth.log "$EV/auth.log" 2>/dev/null || \
  sudo cp /var/log/secure "$EV/secure.log" 2>/dev/null   # distro-dependent auth log
sha256sum "$EV"/* > "$EV/SHA256SUMS"          # integrity record for collected files
ls -la "$EV"
```

`ps auxf` shows a process tree; `ss -tunap` lists TCP/UDP sockets with owning processes; `/proc/net/arp` records the ARP cache. The auth-log path differs between Debian (`/var/log/auth.log`) and RHEL-family (`/var/log/secure`), hence the fallback with `||`. `sha256sum` records hashes. `ls -la` verifies what was collected.

If `auth.log` is missing on a systemd host, use `journalctl _COMM=sshd > "$EV/sshd.txt"` instead. Avoid raw disk imaging commands such as `dd` unless you are trained and have verified the target device name — writing to the wrong device destroys data. For full memory or disk acquisition, use a documented forensic tool and a trusted external storage location.

## Isolation commands and rollback

> [!warning]+ These commands break network access
>
> Run them only on an isolated lab VM with local or console access available. They will terminate remote sessions, including your own if you are connected over the network. Record the original state and restore it during recovery.

Windows host firewall isolation:

```powershell
# Requires: elevated PowerShell on the lab VM
New-NetFirewallRule -DisplayName 'LAB IR Block Inbound'  -Direction Inbound  -Action Block -Enabled True
New-NetFirewallRule -DisplayName 'LAB IR Block Outbound' -Direction Outbound -Action Block -Enabled True
Get-NetFirewallRule -DisplayName 'LAB IR*' | Select-Object DisplayName, Enabled, Direction, Action

# Rollback during recovery:
Remove-NetFirewallRule -DisplayName 'LAB IR Block Inbound'
Remove-NetFirewallRule -DisplayName 'LAB IR Block Outbound'
```

`New-NetFirewallRule` creates a blocking rule; `-Direction` sets inbound or outbound; `-Action Block` denies matching traffic. `Get-NetFirewallRule` verifies both rules exist. `Remove-NetFirewallRule` restores connectivity. If a rule with that display name already exists, the creation fails — check with `Get-NetFirewallRule` first.

Linux interface isolation:

```bash
# Requires: root; identify the interface first with: ip link show
sudo ip link set enp0s8 down     # isolate: disable the lab interface
ip link show enp0s8              # verify state shows DOWN
sudo ip link set enp0s8 up       # rollback during recovery
```

Replace `enp0s8` with the actual interface name from `ip link show`. Disabling the interface drops all traffic, including SSH. Verify with `ip link show` before and after, and always have console access when doing this on a real host.

Disable a compromised local account (Windows):

```powershell
# Requires: elevated PowerShell; dummy lab account only
Disable-LocalUser -Name 'labuser'
Get-LocalUser -Name 'labuser' | Select-Object Name, Enabled

# Rollback only after credentials are rotated and the incident is resolved:
Enable-LocalUser -Name 'labuser'
```

`Disable-LocalUser` prevents further logons with that account; `Get-LocalUser` verifies `Enabled = False`. Re-enabling before the password is rotated would restore attacker access.

## Common mistakes

- Rebooting or reimaging before capturing volatile data and logs.
- Declaring victory after removing one file, while persistence and stolen credentials remain.
- Isolating by unplugging the network before checking whether the EDR agent needs connectivity for live response.
- Writing evidence to the suspect machine's only disk and overwriting the evidence you came to collect.
- Skipping the post-incident phase, so the same weakness is exploited again.
- Making containment changes without a rollback plan, leaving users locked out or services down.

## Summary

Endpoint IR follows seven steps inside NIST's four-phase model: prepare, detect, triage, contain, investigate, eradicate, recover, and learn. Preserve evidence in order of volatility before containment; use EDR isolation where available, firewall rules or interface shutdown as fallbacks, and always record rollback steps. Build a timeline, find every affected host, remove both malware and its access path, restore from clean backups, and turn the lessons into new detections and control changes.

## References

- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [NIST SP 800-83 Rev. 1: Guide to Malware Incident Prevention and Handling](https://doi.org/10.6028/NIST.SP.800-83r1) — National Institute of Standards and Technology, 2013. Accessed 2026-11-23.
- [CISA Incident Response Guide](https://www.cisa.gov/resources-tools/resources/incident-response-guide) — Cybersecurity and Infrastructure Security Agency, current. Accessed 2026-11-23.
- [Microsoft Defender for Endpoint: isolate a device](https://learn.microsoft.com/en-us/defender-endpoint/isolate-device-portal) — Microsoft Learn, current. Accessed 2026-11-23.
- [wevtutil](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil) — Microsoft Learn, current. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [CIS Control 17: Incident Response Management](https://www.cisecurity.org/controls/v8/incident-response-management) — Center for Internet Security, CIS Controls v8. Accessed 2026-11-23.
