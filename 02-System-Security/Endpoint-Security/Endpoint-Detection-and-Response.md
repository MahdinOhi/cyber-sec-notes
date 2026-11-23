---
title: Endpoint Detection and Response
aliases:
  - EDR
  - Endpoint Detection and Response Workflow
tags:
  - system-security
  - endpoint-security
  - edr
  - incident-response
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Endpoint Detection and Response

> [!info]+ Key idea
>
> Endpoint Detection and Response (EDR) continuously records and analyses activity on endpoints so that suspicious behaviour can be found, investigated, and stopped. Where antivirus asks "is this file bad?", EDR asks "is what is happening on this device normal, and what happened before and after this alert?"

This is one of the core notes of the module. It covers EDR architecture, the telemetry that powers it, behavioural analytics, the investigation workflow, containment options, and rollback. [[Extended-Detection-and-Response]] widens the view beyond the endpoint; [[Endpoint-Security-Incident-Response]] covers the broader incident process.

---

## What EDR adds beyond antivirus

Antivirus is primarily preventive and file-focused. EDR is primarily detective and behaviour-focused. The distinction is not absolute: products overlap, and many suites include both. But the design difference is real.

Antivirus strengths are blocking known malicious files and doing fast file scans. Its blind spots are new threats, credential misuse, and actions carried out by legitimate tools. EDR addresses those blind spots by:

- Recording a broad set of endpoint events over time, not only file scans.
- Analysing relationships between events, such as which process started which other process.
- Supporting retrospective hunting: searching old data after new evidence appears.
- Providing response actions such as isolating a device or killing a process.
- Keeping evidence in a central store so it survives a device being wiped.

> [!note]+ The four mechanisms again
>
> EDR relies on all four ideas from [[Introduction-to-Endpoint-Security]]: signatures identify known artefacts, heuristics flag suspicious characteristics, behavioural analysis evaluates actions over time, and telemetry supplies the data. EDR is mostly an application of the third on top of the fourth.

---

## EDR architecture

An EDR deployment has the same three planes described in [[Endpoint-Protection-Architecture]], but tuned for investigation rather than pure prevention.

### On the endpoint

- A sensor collects process, file, registry, network, and logon events from operating-system sources.
- A local agent enforces response actions and can sometimes block behaviour inline.
- A local cache buffers events during disconnection.
- Self-protection prevents tampering by a local administrator where the OS allows it.

### In the backend

- An ingestion layer normalises events into a common schema.
- A telemetry store keeps events for weeks or months, indexed for fast search.
- An analytics engine runs rules and models, producing alerts with an evidence chain.
- An identity and asset context service adds user, device, and group information.
- A management console lets analysts search, view timelines, and take action.

### The most important event types

Not all telemetry is equally useful. EDR products prioritise events that reveal intent and relationships.

| Event | Why it matters | Typical source |
|---|---|---|
| Process creation with command line | Shows what was executed and with which arguments | ETW, Sysmon Event ID 1, auditd |
| Parent-child process relationship | Reveals a document spawning a shell, or a service spawning a script | ETW, Sysmon, auditd |
| File creation and modification | Shows dropped payloads and mass renames in ransomware | Minifilter, Sysmon Event ID 11, auditd |
| Registry changes | Shows persistence entries and policy tampering | Sysmon Event IDs 12-14 |
| Network connections and DNS | Reveals command-and-control and exfiltration | ETW, Sysmon Event IDs 3 and 22 |
| Logon events | Reveals credential use and lateral movement | Windows Security log, auth logs |
| Module and driver loads | Reveals injected code and rootkits | Sysmon Event ID 7, kernel callbacks |

The level of detail is decisive. "powershell.exe started" is almost useless. "powershell.exe started with an encoded command from a Word document, then connected to an unusual address" is a detection. This is why command-line capture and process-parent data are treated as high-value telemetry.

> [!important]+ Telemetry without context is noise
>
> An event that cannot be tied to a user, a process lineage, and a point in time is hard to interpret. EDR therefore enriches events with asset and identity context during ingestion.

---

## Behavioural analytics

Behavioural analytics is the engine that turns events into detections. It works at several levels.

### Rule-based detection

A rule expresses a known suspicious pattern, for example: if a process whose parent is an office application starts a command shell, raise an alert. Rules are transparent and easy to tune, and they encode expert knowledge. Their weakness is that attackers can change the pattern slightly.

### Sequence and chain detection

Instead of one event, the engine looks for a sequence that matches a phase of an attack: process spawned, then a scheduled task created, then an outbound connection to a rare domain. Chaining reduces false positives because the combination is less likely to be accidental.

### Statistical and baseline detection

The product learns what is normal for a device or user: usual logon hours, typical processes, common destinations. Deviations are scored. This can find novel behaviour, but it needs a learning period and produces false positives when people change routines.

### Threat-intelligence matching

Indicators such as malicious hashes, domains, and IP addresses are matched against telemetry. This is essentially signature logic applied to events rather than files. It is precise but only as current as the intelligence feed.

### Detection in layers

A mature product combines these: a rule may raise a low-severity alert, a threat-intelligence match may raise the severity, and a statistical anomaly may add context. Analysts see one incident with several contributing signals rather than a pile of disconnected alerts.

> [!warning]+ Behavioural detections are not certainties
>
> An alert says "this looks like an attack pattern". Administrative scripts, software installers, and security tests can look identical. Every alert needs validation before disruptive action.

---

## The detection and response workflow

The diagram below shows the full loop. It is the central process this note teaches.

```mermaid
flowchart TD
    A["Telemetry collected from endpoints"] --> B["Normalise and enrich events"]
    B --> C["Analytics: rules, behaviour, intelligence"]
    C --> D{"Detection produced?"}
    D -->|"No"| A
    D -->|"Yes"| E["Triage: severity and confidence"]
    E --> F["Investigate: timeline, process tree, scope"]
    F --> G{"Confirmed incident?"}
    G -->|"False positive"| H["Tune rule or document exception"]
    G -->|"Yes"| I["Contain: isolate host, kill process, block"]
    I --> J["Eradicate: remove artefacts and persistence"]
    J --> K["Recover: rebuild or restore, rotate credentials"]
    K --> L["Lessons learned: update detections and policy"]
    H --> A
    L --> A
```

Reading the diagram: collection and analysis run continuously. A detection enters triage, then investigation. Only after confirmation does containment happen. The loop closes by feeding lessons back into detection and policy, which is what makes the system improve over time. Two common failures are visible in the structure: skipping investigation (acting on every alert) and skipping the feedback loop (fighting the same attack repeatedly).

---

## Investigation in practice

Investigation is the disciplined reconstruction of what happened. A good investigation produces a timeline with evidence for each claim.

### Step 1: Triage

Decide whether the alert deserves attention. Consider:

- Severity and confidence assigned by the product.
- Asset importance: a domain controller matters more than a test VM.
- User context: an administrator account raises the stakes.
- Corroboration: are there other alerts on the same device?

### Step 2: Build the timeline

Use the EDR console or log queries to order events. Start from the detection and work backwards to patient zero (the first point of compromise), then forwards to see the full impact.

Key questions:

- What process started first, and with what command line?
- What did it write, spawn, or connect to?
- Which user was signed in?
- Did the same activity appear on other devices?

### Step 3: Establish scope

Search the fleet for the same indicators: file hash, process name, domain, user account. Scope determines whether this is a single-device issue or an organisation-wide incident.

### Step 4: Document evidence

Record the event IDs, timestamps, process IDs, file paths, and command lines. [[Host-Logging]] and [[Endpoint-Telemetry]] explain where these come from. Evidence must be time-synchronised, or the order cannot be trusted.

### Step 5: Decide and act

Choose containment and eradication actions proportionate to the confirmed impact. Record who authorised each action and why.

---

## Containment options

Containment stops further damage. Options, from least to most disruptive:

- Kill a process: stops the immediate activity but the attacker may restart it.
- Block a file hash or application: prevents execution across the fleet.
- Block network destinations: cuts command-and-control or exfiltration.
- Quarantine a device: move files to a protected area while keeping the host online.
- Network isolate the device: allow only the management channel; see [[Endpoint-Protection-Architecture]].
- Disable an account: stops credential use but may affect legitimate work.
- Full isolation or power-off: preserves the device but destroys volatile memory evidence.

> [!warning]+ Power-off destroys memory evidence
>
> Turning a machine off loses RAM contents, which may contain decryption keys, injected code, or network connections. Prefer network isolation while you collect volatile data. In a lab, practise the order of operations on a disposable VM.

Containment must be authorised and coordinated. Isolating a clinical or industrial system can cause physical harm; follow your organisation's incident-response plan.

---

## Eradication and rollback

Eradication removes the attacker's foothold: malicious files, scheduled tasks, startup entries, new accounts, and modified configuration. Rollback attempts to undo changes automatically, for example deleting dropped files or reverting registry keys recorded at the time of an action.

Rollback is useful but limited:

- It only reverses changes the product recorded.
- It cannot undo data theft.
- It may fail if the attacker also disabled the product.
- It should be followed by verification, not assumed successful.

For a high-confidence compromise, the safest recovery is often a rebuild from a known-good image, combined with credential rotation. [[Backup-Security]] in Module 2 covers recovery planning.

---

## Practical: gathering EDR evidence from the command line

Console-driven investigation is normal, but command-line collection is useful in a lab and when the console is unavailable. Assumed OS: Windows 11 23H2 and Ubuntu 24.04. All values are invented.

### Windows: recent process-creation events

```powershell
# Query the Security log for process creation events (Event ID 4688)
Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    Id        = 4688
    StartTime = (Get-Date).AddHours(-2)
} -ErrorAction SilentlyContinue |
    Select-Object -First 20 TimeCreated, Id, Message |
    Format-List
```

Purpose: `Get-WinEvent` reads Windows event logs. The filter selects Event ID 4688 (process creation) from the Security log over the last two hours. `Select-Object -First 20` limits output. `-ErrorAction SilentlyContinue` avoids a hard failure when the log is inaccessible.

Privileges: reading the Security log usually requires administrator rights, and process-creation auditing must be enabled to generate 4688 events in the first place (see [[Host-Logging]]).

Illustrative output (lab VM):

```text
TimeCreated : 11/23/2026 09:41:12
Id          : 4688
Message     : A new process has been created.
              New Process ID: 0x7a4c
              New Process Name: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe
              Creator Process Name: C:\Program Files\LabApp\labapp.exe
```

The interesting field is the creator process name. If the creator were a document viewer rather than an application, the chain would be suspicious. Possible errors: `No events were found` means auditing is off or there was no activity; `Access is denied` means elevation is needed. Verification: cross-check with `Get-MpThreatDetection` and Sysmon events if installed.

### Windows: collect diagnostic support files

```dos
cd /d "%ProgramFiles%\Windows Defender"
MpCmdRun.exe -GetFiles
```

Purpose: Microsoft documents `-GetFiles` as generating a compressed support file containing Defender logs, saved under `C:\ProgramData\Microsoft\Windows Defender\Support\MpSupportFiles.cab`. This is useful for package-level troubleshooting after a detection.

Privileges: elevated Command Prompt. Expected output: a confirmation that the cabinet file was created. Security implication: the archive contains diagnostic data, so handle it as sensitive and do not publish it. Verification: confirm the file exists with `dir "%ProgramData%\Microsoft\Windows Defender\Support\MpSupportFiles.cab"`.

### Linux: audit events for a specific key

```bash
# Search audit logs for events tagged with a lab rule key
sudo ausearch -k lab-file-watch -i | head -n 30

# Show recent system journal entries for a service of interest
journalctl -u example-edr --since "2 hours ago" --no-pager | tail -n 20
```

- `ausearch -k` searches the audit log for events with the given key, a label assigned when an audit rule is created.
- `-i` interprets numeric values into readable names.
- `head -n 30` limits output.
- `journalctl -u` filters by systemd unit; `--since` limits by time; `--no-pager` avoids an interactive pager.

Illustrative output (lab VM):

```text
type=SYSCALL msg=audit(11/23/2026 09:44:03.112:1841): arch=c000003e syscall=257
success=yes exit=3 a0=ffffff9c a1=7ffd1a2b3c40 items=1 ppid=1042 pid=1887
comm="labagent" exe="/usr/bin/labagent" key="lab-file-watch"
```

Interpretation: the event shows a process opening a file path that matched an audit rule. Without the rule and key, this event would not exist, which is why logging configuration is part of detection. Possible errors: `no matches` means the key is wrong or no rule fired; `ausearch: command not found` means the audit package is not installed. Verification: confirm the rule is loaded with `sudo auditctl -l`.

---

## Limitations and common mistakes

- Alert fatigue: too many low-confidence detections exhaust analysts. Tune and prioritise.
- Missing telemetry: if command lines or parent-process data are not collected, the most useful detections cannot fire.
- Over-reliance on automation: automatically isolating on every alert can stop the business.
- Ignoring offline time: devices that were disconnected have gaps; check health reports.
- Short retention: an incident discovered today may need data from weeks ago.
- Poor time synchronisation: unreliable clocks make timelines meaningless.
- Assuming EDR prevents everything: it detects and responds; it is not a replacement for patching or application control.

---

## Advanced considerations

- Retrospective hunting: when a new indicator is learned, query historical telemetry to find earlier victims. This is the main reason to invest in retention.
- Attack-path analysis: graph-based approaches link an alert to all related entities, reducing manual correlation.
- Automated response with guardrails: allow low-impact actions automatically (kill a known malicious process), require approval for disruptive ones (isolate a server).
- Deception: planted decoy files or accounts can generate high-confidence alerts when touched.
- Privacy: behavioural analytics can expose personal activity. Define collection boundaries and access controls.
- Performance: deep telemetry can affect high-I/O workloads. Measure before enabling new event categories fleet-wide.
- Managed services: many organisations outsource EDR monitoring to a security operations centre; ensure the contract defines detection coverage, response authority, and data ownership.

---

## Where to go next

Read [[Extended-Detection-and-Response]] for cross-domain correlation, [[Behavioral-Detection]] and [[Endpoint-Telemetry]] for mechanisms, [[Sysmon]] and [[Windows-Event-Logs]] and [[Host-Logging]] for data sources, and [[Endpoint-Security-Incident-Response]] for the full incident lifecycle. Module 8 provides the hands-on endpoint labs.

---

## References

- [NIST SP 800-61 Revision 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — The MITRE Corporation, ongoing. Accessed 2026-11-23.
- [Sysmon documentation (Windows Sysinternals)](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Use the command line to manage Microsoft Defender Antivirus](https://learn.microsoft.com/en-us/defender-endpoint/command-line-arguments-microsoft-defender-antivirus) — Microsoft, updated 2026. Accessed 2026-11-23.
- [Microsoft Learn: Get-WinEvent](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft, current. Accessed 2026-11-23.
- [auditd(8) manual page](https://man7.org/linux/man-pages/man8/auditd.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
