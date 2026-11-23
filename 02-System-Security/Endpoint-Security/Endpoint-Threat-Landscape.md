---
title: Endpoint Threat Landscape
aliases:
  - Endpoint Threats
  - Endpoint Attack Surface
tags:
  - system-security
  - endpoint-security
  - threats
  - mitre-attack
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Endpoint Threat Landscape

> [!info]+ Key idea
>
> The endpoint threat landscape is the collection of ways attackers get onto, move through, and act on a device. It ranges from traditional malware to phishing, ransomware, misuse of built-in tools, compromised software updates, insiders, and personally owned devices. MITRE ATT&CK gives us a shared vocabulary to describe these behaviours.

This note describes the threats the controls in this module are designed against. Understanding the threat first makes the later tools make sense: a signature is useful against known malware, application control against unapproved executables, behaviour detection against living-off-the-land, and encryption against physical loss.

> [!note]+ Vocabulary reminder
>
> A threat is a possible cause of harm; a vulnerability is a weakness; a risk is the chance that a threat exploits a weakness and causes harm. These were defined in [[Threat-Vulnerability-Risk-and-Exploit]]. This note is about threats and how they appear on endpoints.

---

## Why a threat model for endpoints starts with the attacker's goals

An attacker does not set out to "use malware". They set out to achieve an outcome, then choose techniques. Grouping threats by attacker goal makes the landscape much easier to remember.

1. Get initial access: trick a user, exploit a vulnerability, or delivery via a removable device.
2. Establish a foothold: make the access survive reboots (persistence).
3. Raise privilege and steal credentials: become local administrator or obtain accounts that are trusted elsewhere.
4. Move laterally: use the endpoint as a bridge to other systems.
5. Act on the objective: steal data, encrypt files, disrupt operations, or remain hidden.

Every threat below fits somewhere in that sequence. The controls in this module attack different steps: endpoint protection tries to stop step 1, application control limits step 2, behavioural detection exposes steps 3-5, and encryption and DLP reduce the damage of step 5.

---

## The main threat categories

### Malware

Malware (malicious software) is any program written to cause harm or act without the owner's consent. Older textbooks split it into viruses (which attach to other files), worms (which spread on their own), and trojans (which pretend to be something useful). Those labels still appear, but modern discussion often groups by behaviour.

Common endpoint malware behaviours include:

- Downloading and running additional payloads.
- Capturing keystrokes or screenshots.
- Stealing browser cookies and credential stores.
- Opening a remote shell so an attacker can issue commands.
- Joining a botnet (a network of compromised machines controlled by one operator).

Malware is the classic target of signatures and heuristics, described in [[Introduction-to-Endpoint-Security]] and [[Antivirus]]. The limitation is that malware changes faster than signature databases, so a malware-only view of the threat is incomplete.

### Phishing

Phishing is a social-engineering technique where a deceptive message persuades a person to reveal credentials, approve a payment, or open an attachment or link. On endpoints, phishing is important because it delivers the attacker's first action through a legitimate user session.

Endpoint-relevant forms include:

- Credential phishing: a link to a fake sign-in page collecting a username and password.
- Malicious attachments: a document that, when opened, starts a script or exploits an office application.
- HTML smuggling: an email attachment containing script that reconstructs a malicious file locally, so no suspicious file crosses the mail gateway as a normal attachment.
- Multi-factor authentication fatigue: repeated push notifications until the user approves one.

The endpoint connection is that a stolen cookie or token can be replayed from another machine, so identity compromise is also an endpoint problem. [[Extended-Detection-and-Response]] explains how identity signals are combined with endpoint signals.

### Ransomware

Ransomware is malware that encrypts files or blocks access and demands payment for restoration. Modern ransomware is usually operated by organised groups and often follows a double-extortion pattern: data is stolen first, then encrypted, so the victim is pressured by both loss of access and threat of disclosure.

The typical endpoint sequence is:

1. Initial access, often through phishing, a stolen credential, or an exposed service.
2. Reconnaissance: the attacker learns the environment and finds valuable shares.
3. Credential access and lateral movement.
4. Deployment: the ransomware binary is copied and executed, often on many machines at once.
5. Execution: volume shadow copies may be deleted, then files are encrypted and a note is left.

File-rename bursts, rapid creation of files with unusual extensions, and deletion of shadow copies are behaviours that behavioural detection looks for. [[Ransomware-Protection]] goes deeper, and [[Endpoint-Disk-Encryption]] covers a different use of encryption (protective, not malicious).

### Living-off-the-land

Living-off-the-land (often shortened to LoL) means using tools that are already legitimate on the system to carry out malicious actions. Instead of dropping a recognisable virus file, the attacker uses what is there.

Examples on Windows include PowerShell, Windows Management Instrumentation (WMI, a management framework), `certutil`, `bitsadmin`, and administrative shells. On Linux, common examples include `bash`, `curl`, `wget`, `ssh`, `tar`, and system utilities for enumeration.

Why this matters:

- There is no new binary to match against a malware signature.
- The tools are signed and expected, so application control may allow them.
- The activity is visible mainly through behaviour and telemetry: unusual command-line arguments, a document spawning a shell, a system utility connecting to an unknown address.

This is the strongest argument for behavioural analytics and good logging. [[Host-Logging]] and [[Sysmon]] explain how to capture the event data that makes LoL detectable.

> [!tip]+ A concrete illustration
>
> A Word document that opens and immediately launches a PowerShell command is not normal. The document itself may contain no known malware bytes. Only the behaviour (process parent-child relationship plus command line) reveals the attack.

### Supply chain compromise

A supply chain attack compromises something trusted before it reaches the victim. On endpoints the most relevant forms are:

- Software update compromise: a vendor's update mechanism delivers a malicious update to many customers at once.
- Malicious package: a dependency in a language package repository contains harmful code.
- Compromised installer or ISO image downloaded from a site that appears legitimate.
- Firmware or hardware tampering before delivery.

Endpoint defences have limited power here because the malicious code arrives signed or through a trusted channel. Mitigations rely on verifying signatures and hashes, restricting which software may run, and detecting the behaviour after installation. [[Application-Control]] is the most relevant control, and Module 7 covers software supply-chain practices by name.

### Insider threat

An insider is someone with legitimate access who causes harm, intentionally or accidentally. Examples include an employee copying customer data to a personal drive, a departing worker sabotaging systems, or an administrator misconfiguring a backup.

The insider problem is difficult because the activity uses valid credentials and often legitimate tools. Controls that help include data loss prevention ([[Endpoint-Data-Protection]]), USB and device control ([[Device-Control]], [[USB-Security]]), encryption, and detailed logging. The goal is not to distrust everyone, but to make risky actions visible and reversible.

### BYOD and unmanaged devices

Bring-your-own-device (BYOD) means staff use personally owned phones, tablets, or laptops for work. These devices may not run corporate security agents, may be unpatched, and may hold both personal and company data.

Risks include:

- No endpoint protection or telemetry, so the device is a blind spot.
- Mixed data making incident response and legal hold difficult.
- Lost or stolen devices exposing company information.
- The device bridging a trusted home network and the corporate network.

Organisations respond with mobile device management (MDM, software that enforces policy on mobile devices), conditional access (allowing resources only from compliant devices), and clear separation of work and personal data. [[Device-Control]] explains MDM concepts in more detail.

---

## A single attack path, end to end

The diagram below ties several categories together. It is illustrative: real intrusions vary, and not every step is present in every case.

```mermaid
flowchart TD
    A["Phishing email with malicious link"] --> B["User enters credentials on fake page"]
    B --> C["Attacker signs in using stolen session cookie"]
    C --> D["Uses existing PowerShell on the laptop - living off the land"]
    D --> E["Discovers shared drives and steals data"]
    E --> F["Copies a ransomware payload via a compromised software update"]
    F --> G["Disables shadow copies and encrypts files"]
    G --> H["Ransom note and data-leak threat"]
```

Notice that no step requires the attacker to write a new virus. The controls that interrupt this path are: anti-phishing and identity controls at the start, behavioural detection at the PowerShell step, application control and device control at the copy step, and backups plus EDR response at the encryption step.

---

## Mapping threats to MITRE ATT&CK

MITRE ATT&CK (a publicly available knowledge base of real-world attacker tactics and techniques, maintained by the MITRE Corporation) gives security teams a common language. A tactic is the attacker's goal; a technique is how they achieve it.

The table maps the categories above to the leading Enterprise ATT&CK tactics. This is a simplified map for learning, not a complete one; each tactic contains many techniques.

| Threat category | ATT&CK tactic(s) | Typical endpoint evidence |
|---|---|---|
| Malware delivery | Initial Access, Execution | New executable, suspicious process tree, detection alert |
| Phishing | Initial Access (Phishing) | Credential entry, new logon, browser artefact |
| Ransomware | Impact (Data Encrypted for Impact) | Mass file rename, shadow copy deletion, ransom note file |
| Living-off-the-land | Execution, Defense Evasion, Discovery | Shell spawned by document, unusual command line, signed binary misuse |
| Supply chain compromise | Initial Access, Trusted Relationship | Signed installer, unexpected child process of update service |
| Insider | Collection, Exfiltration | Large copy to removable media, unusual print or upload volume |
| BYOD / unmanaged | Initial Access, Persistence | Unknown device on network, no agent telemetry, unpatched OS |

Using ATT&CK in practice means asking two questions during a review: which techniques can my controls actually see, and which techniques would be invisible? A device with only antivirus has coverage mainly at the file level; it is weak against credential misuse and living-off-the-land.

> [!warning]+ ATT&CK is not a checklist to complete
>
> ATT&CK describes possibilities, not a to-do list for attackers and not a compliance score for defenders. Use it to reason about coverage, not to claim that a high percentage of techniques means safety.

---

## Practical: looking for evidence on a lab endpoint

The commands below are read-only. They show where threat evidence appears in Windows and Linux. Run them in an isolated lab VM you own.

### Windows: view recorded threat detections

Purpose: list Microsoft Defender threat detections in PowerShell. Requires an elevated PowerShell and the Defender module. Assumed OS: Windows 11 23H2.

```powershell
# List recent Defender detections with key fields
Get-MpThreatDetection |
    Sort-Object InitialDetectionTime -Descending |
    Select-Object -First 10 |
    Format-Table ThreatID, Resources, InitialDetectionTime -AutoSize
```

- `Get-MpThreatDetection` reads the detection history from the local Defender service; it does not run a new scan.
- `Sort-Object ... -Descending` puts newest detections first.
- `Select-Object -First 10` limits output so the table stays readable.
- `Format-Table ... -AutoSize` selects the threat identifier, the affected resources, and the time.

Illustrative output on a lab VM:

```text
ThreatID  Resources                  InitialDetectionTime
--------  ---------                  --------------------
214759    file:_C:\Users\labuser\Downloads\invoice.doc   11/20/2026 09:14:22
```

Error to expect: `Access is denied` if not elevated, or an empty result if there have been no detections. An empty result is not proof of no malware; it is only proof of no recorded detection. Verification: confirm the service is running with `Get-Service WinDefend`.

### Linux: look for suspicious process parents

Purpose: list processes with their parent process IDs so you can spot unusual chains. Works as any user on Ubuntu 24.04.

```bash
# Show processes with PID, parent PID, and command
ps -eo pid,ppid,comm,args --sort=pid | head -n 25
```

- `ps` reports a snapshot of current processes.
- `-eo` selects every process with a custom output format.
- `pid,ppid,comm,args` shows process ID, parent process ID, command name, and full command line.
- `--sort=pid` orders the list so it is stable between runs.
- `head -n 25` keeps only the first lines.

Illustrative output (lab VM):

```text
    PID    PPID COMMAND         CMD
      1       0 systemd         /sbin/init
   1042       1 labagent        /usr/bin/labagent --checkin
   1887    1042 bash            /usr/bin/bash -c /usr/bin/curl http://192.168.56.5/labtest
```

The third line is invented but shows the pattern a responder looks for: a service process spawning a shell that launches a download tool. A single snapshot cannot prove malice; telemetry over time gives context. Verification: repeat the command and see whether the chain persists.

---

## Limitations and common mistakes

- Focusing on malware and ignoring identity theft. Many intrusions never drop a classic virus.
- Assuming signed or built-in tools are safe. That is exactly what living-off-the-land relies on.
- Treating BYOD as purely an IT policy issue. It is an endpoint visibility problem too.
- Confusing the ATT&CK tactic with the technique. "Execution" is a goal; the specific command is the technique.
- Ignoring the supply chain. Even perfect local controls can be undermined by a trusted update.

---

## Where to go next

The controls that answer these threats are described from [[Endpoint-Protection-Architecture]] onward. For detection mechanisms, revisit [[Introduction-to-Endpoint-Security]] and then read [[Signature-Based-Detection]], [[Heuristic-Detection]], and [[Behavioral-Detection]]. Ransomware-specific defence is in [[Ransomware-Protection]].

---

## References

- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/tactics/enterprise/) — The MITRE Corporation, ongoing. Accessed 2026-11-23.
- [MITRE ATT&CK: Initial Access tactic TA0001](https://attack.mitre.org/tactics/TA0001/) — The MITRE Corporation, ongoing. Accessed 2026-11-23.
- [NIST SP 800-61 Revision 2: Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology, 2012. Accessed 2026-11-23.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security, 2021. Accessed 2026-11-23.
- [Microsoft Learn: Get-MpThreatDetection](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpthreatdetection) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Use the command line to manage Microsoft Defender Antivirus](https://learn.microsoft.com/en-us/defender-endpoint/command-line-arguments-microsoft-defender-antivirus) — Microsoft, updated 2026. Accessed 2026-11-23.
