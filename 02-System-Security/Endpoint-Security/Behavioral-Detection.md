---
title: Behavioral Detection
aliases:
  - Behavioural Detection
  - Behavior-Based Detection
tags:
  - system-security
  - endpoint-security
  - detection
  - attck
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Behavioral Detection

> [!info]+ Key idea
>
> Behavioral detection looks for what an attacker does rather than what their file looks like. Instead of asking "does this bytestring match a known virus?", it asks "why did a word processor spawn a command shell that queried the domain controller and then compressed a folder?" This lets it catch new and fileless attacks, at the cost of more complexity and more false positives.

## What behaviour means in detection

A signature is a fact about an object: this file contains these bytes, or this file has this hash. A behaviour is a fact about a sequence of actions over time: process A spawned process B, which opened process C, which wrote a file to a startup directory. Behavioural detection therefore needs three things a signature scanner does not: telemetry with context, a model of the sequence, and a time window in which to evaluate it.

The classic mental model is the kill chain. The term comes from a Lockheed Martin paper that described intrusions as phases: reconnaissance, weaponisation, delivery, exploitation, installation, command and control, and actions on objectives. The value of the model is that each phase produces different observable behaviour, so each phase can be detected differently. A later model, MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge, a curated knowledge base of real attacker behaviour), organises techniques by tactic such as Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Lateral Movement, and Impact. ATT&CK is now the common language for describing what a detection covers.

> [!note]+ Relationship to other detection methods
>
> This note explains the behavioural mechanism. Signature and hash detection is covered in [[Signature-Based-Detection]], rule-and-score generic detection in [[Heuristic-Detection]], and the overall pipeline and comparison in [[Malware-Detection-Fundamentals]]. The telemetry that feeds behaviour rules is described in [[Endpoint-Telemetry]].

## How a behavioural detection works

```mermaid
flowchart TD
    A["Telemetry events<br/>process, network, file, registry, logon"] --> B["Normalise and enrich<br/>hashes, signatures, reputation, prevalence"]
    B --> C["Build context<br/>process tree, logon session, user identity"]
    C --> D{"Detection logic"}
    D -->|"Sequence rule"| E["Ordered events within time window"]
    D -->|"State rule"| F["Entity changes state, e.g. new service"]
    D -->|"Statistical rule"| G["Deviation from baseline"]
    E --> H["Score and threshold"]
    F --> H
    G --> H
    H --> I{"Above threshold?"}
    I -->|"Yes"| J["Alert with evidence and ATT&CK mapping"]
    I -->|"No"| K["Keep as low-signal context"]
```

### Step 1: collect contextual telemetry

Raw events are rarely enough. A process creation event becomes useful when you know its parent, the full command line, whether the binary is signed, how common it is across the estate, and which user session it belongs to. This is why behavioural detection depends on the collection architecture in [[Endpoint-Telemetry]], and why Sysmon's process GUID (see [[Sysmon]]) matters: it keeps a process's events linked even when PIDs are reused.

### Step 2: model sequences and states

Three rule families dominate:

- Sequence rules require several events in order within a time window. For example: a mail client writes a file to a temporary directory, then that file is executed, then the new process opens a network connection to an address with low reputation.
- State rules watch for a resource changing into a suspicious state: a new service whose binary path points to `AppData`, a Run key value written by a process other than the installer, or a scheduled task registered by a script interpreter.
- Statistical and baseline rules compare current behaviour with a learned or configured norm: a user who has never logged on interactively to a server, a process that suddenly starts making hundreds of DNS queries, or a host whose typical outbound traffic is a few megabytes per day sending gigabytes.

Rules can be expressed as detection-as-code. Sigma is a vendor-neutral, YAML-based rule format for log events; the snippet below is an illustrative rule in that style and must be adapted and tested against your own field names before use.

```yaml
# Illustrative Sigma-style rule — lab use only, field names depend on your backend
title: Lab Suspicious Encoded PowerShell From Office Parent
id: 9b1e6c40-3a11-4d2e-9a77-000000000001
status: test
logsource:
  product: windows
  service: sysmon
detection:
  selection:
    EventID: 1
    ParentImage|endswith:
      - '\winword.exe'
      - '\excel.exe'
    Image|endswith: '\powershell.exe'
    CommandLine|contains:
      - '-enc'
      - '-encodedcommand'
  condition: selection
falsepositives:
  - Internal administrative scripts launched from documents (verify with owner)
level: high
tags:
  - attack.execution
  - attack.t1059.001
```

The `logsource` block says which data the rule expects. The `selection` block is the pattern: Sysmon Event ID 1, an Office parent, a PowerShell child, and an encoding flag. `condition` decides how selections combine. `falsepositives` and `tags` are documentation: the latter maps the rule to ATT&CK technique T1059.001, "Command and Scripting Interpreter: PowerShell." A real rule needs field-name mapping to the backend, unit tests with benign and malicious sample events, and a tuning period.

### Step 3: score and threshold

A single weak signal is usually not an alert. Products combine signals into a score: a rare parent process adds points, an unsigned binary adds points, a known-good signer subtracts points, and a first-seen domain adds points. An alert fires when the total crosses a threshold. This is the same general idea as heuristic scoring in [[Heuristic-Detection]], but the inputs are relationships and sequences rather than file properties.

Scoring has a useful property: it lets low-confidence signals contribute without each one generating an alert. It also has a danger: a long chain of individually weak signals can produce a high score by coincidence, so every weighted rule needs testing against normal traffic.

### Step 4: enrich and present

An alert is only useful if an analyst can act on it. Good behavioural alerts include the full process tree, the command lines, user and host identity, the ATT&CK technique, related events before and after, and a clear statement of why the rule fired. "Suspicious behaviour detected" without evidence is an annotation, not an alert.

## Kill-chain and ATT&CK mapping

Mapping detections to ATT&CK serves two purposes: it exposes coverage gaps, and it lets you communicate what a control actually does. A simplified mapping looks like this:

| Attack phase | Example technique | Behavioural signal | Data source |
|---|---|---|---|
| Delivery | Phishing attachment (T1566.001) | Mail client writes file, then spawns an unusual child | Process + file telemetry |
| Execution | Command and scripting interpreter (T1059) | Script interpreter with encoding or download flags | Process creation, command line |
| Persistence | Scheduled Task/Job (T1053) | `schtasks` or task XML written by non-installer | Process creation, file, Task Scheduler events |
| Defense evasion | Process injection (T1055) | Remote thread or process-access event | Sysmon 8 and 10 |
| Credential access | OS Credential Dumping (T1003) | Unusual process opens LSASS with broad access | Sysmon 10, Security 4656 |
| Lateral movement | Remote Services (T1021) | New logon type 3 plus remote service creation | Logon and service events |
| Impact | Data Encrypted for Impact (T1486) | Rapid mass file renames and canary-file writes | File telemetry |

The table is illustrative, not exhaustive. Each row should become a tested rule with known false positives. MITRE ATT&CK is the authoritative catalogue; use the ATT&CK Navigator (a web tool for visualising and annotating technique coverage) to track which techniques your rules cover.

## Anomalies versus signatures

An anomaly is anything that deviates from an expected pattern. A signature is an exact or fuzzy match to a known pattern. The distinction has practical consequences:

- Signatures are precise and cheap. A hash match is either true or false, and scanning is fast. They cannot detect anything new.
- Anomaly and behaviour rules can catch novel attacks, because they do not need prior knowledge of the specific malware. They need prior knowledge of normal behaviour, which is harder to define.
- Attacks that mimic normal activity are the hardest case. This is the "living off the land" problem: using legitimate administrative tools (PowerShell, WMI, `certutil`, `bitsadmin`) so that the behaviour resembles routine administration. Detection then depends on subtle context such as unusual parents, unusual targets, or unusual timing.
- Behavioural rules can be evaded by slowing down (staying under time-window thresholds), by using signed or widely used binaries, and by disabling the telemetry source. A rule that depends on one event type has a single point of failure.

Neither approach is sufficient alone. [[Malware-Detection-Fundamentals]] contains the side-by-side comparison table and the detection pipeline diagram that shows how these methods layer.

## False positives and how to manage them

A false positive is an alert on benign activity. Too many of them cause alert fatigue: analysts stop investigating carefully, and real attacks are missed. False positives are not a bug to be eliminated; they are a property of any rule that generalises, so they must be managed.

1. Understand before suppressing. For each false positive, identify the exact field that made the rule match. "It was noisy so we disabled it" removes coverage silently.
2. Add a narrow exception, not a broad one. Exclude the specific signed binary and path, not all processes from a vendor.
3. Use allow-lists with an owner and an expiry date. Software changes; an exception that was safe last year may not be safe now.
4. Tune with prevalence. An executable present on 9,000 of 10,000 hosts is unlikely to be interesting; one present on two hosts deserves attention. Prevalence should be a signal, not an automatic exclusion.
5. Measure. Track true-positive rate, false-positive rate, and mean time to triage per rule. A rule with a 99% false-positive rate is a telemetry generator, not a detection.
6. Retest after changes. Windows updates, new software, and configuration changes all alter normal behaviour. A rule that was clean for months can become noisy overnight.

> [!warning]+ Suppression is also an attack surface
>
> An attacker who knows an exclusion exists can hide behind it. Keep exclusion lists under change control, review them periodically, and never exclude a broad directory such as a whole user profile from behaviour monitoring simply to reduce volume.

## Practical verification in a lab

The following is read-only and safe on an isolated Windows lab VM with Sysmon installed. It looks for a specific behavioural pattern: `cmd.exe` or PowerShell launched by an Office application.

```powershell
# Requires: Elevated PowerShell; Sysmon Operational log present
# Purpose: find Office processes that spawned a shell in the last 7 days
$events = Get-WinEvent -FilterHashtable @{
    LogName   = 'Microsoft-Windows-Sysmon/Operational'
    Id        = 1
    StartTime = (Get-Date).AddDays(-7)
} -ErrorAction SilentlyContinue

$events | Where-Object {
    $xml = [xml]$_.ToXml()
    $parent = $xml.Event.EventData.Data | Where-Object Name -eq 'ParentImage' |
              Select-Object -ExpandProperty '#text'
    $image  = $xml.Event.EventData.Data | Where-Object Name -eq 'Image' |
              Select-Object -ExpandProperty '#text'
    ($parent -match '\\(winword|excel|outlook)\.exe$') -and
    ($image  -match '\\(cmd|powershell)\.exe$')
} | Select-Object TimeCreated, Id, ProviderName |
    Format-Table -AutoSize
```

`Get-WinEvent -FilterHashtable` retrieves only Sysmon process-creation events from the last week. `[xml]$_.ToXml()` converts each event's XML payload into an object so individual fields can be read by name. The two `-match` expressions implement the behaviour: an Office parent and a shell child. `Select-Object`/`Format-Table` present a compact result.

Expected output on a clean lab is typically empty; if the pattern exists you will see rows with timestamps. An empty result confirms nothing by itself — first verify events exist at all with `($events | Measure-Object).Count`, otherwise you may simply be querying the wrong log or time range. If `Get-WinEvent` reports access denied, elevate. If parsing returns null fields, inspect one raw event with `$events[0].ToXml()` to check the field names in your Sysmon schema version.

## Advanced considerations

- Detection engineering is a lifecycle: gather a threat intel requirement, map it to ATT&CK, write a rule, test with benign and simulated malicious events (atomic tests), deploy in audit mode, tune, then promote to alerting. Store rules in version control and review changes like code.
- Purple team exercises validate that a rule fires on a realistic emulation rather than on a synthetic event crafted to satisfy its conditions.
- Cross-host correlation catches lateral movement that a single-host view misses: the same unusual account authenticating to many hosts in a short period is a strong signal.
- Machine learning can help with clustering and outlier detection, but it does not remove the need for human-defined context. An opaque model that flags an activity without explaining why is hard to triage and hard to defend in a report.
- Adversaries publish and share evasion techniques. A behavioural rule that relies on a single vendor's telemetry field should have a documented fallback data source.

## Summary

Behavioural detection models attacker actions as sequences, states, and deviations from a baseline, using process trees, enrichment, and scoring to decide what deserves an alert. It is the layer that can catch novel and fileless attacks, but it depends on complete telemetry, careful tuning, and honest measurement of false positives. Map rules to ATT&CK, test them with realistic events, and remember that an attacker who can suppress the underlying telemetry can suppress the detection.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [MITRE Cyber Analytics Repository (CAR)](https://car.mitre.org/) — MITRE, current. Accessed 2026-11-23.
- [Attack Lifecycle Model ("Cyber Kill Chain")](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html) — Lockheed Martin, 2011. Accessed 2026-11-23.
- [Sigma: Generic Signature Format for SIEM Systems](https://sigmahq.io/docs/) — Sigma Project, current. Accessed 2026-11-23.
- [NIST SP 800-61 Rev. 2: Computer Security Incident Handling Guide](https://doi.org/10.6028/NIST.SP.800-61r2) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [Sysmon - Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft, updated 2026-09-10. Accessed 2026-11-23.
