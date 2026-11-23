---
title: System Security Learning Plan
aliases:
  - System Security Roadmap
  - System Security Plan
tags:
  - system-security
  - learning-plan
  - index
type: index
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# System Security Learning Plan

This file is the roadmap for the `02-System-Security/` knowledge series. It defines what you will learn, in what order, which topics depend on which, how you will practise, and how you will know you are finished. Read this page before any other note in the domain.

> [!info]+ Series goal
>
> Build a textbook-quality System Security knowledge base that takes a Computer Science undergraduate from fundamental security ideas to intermediate and advanced implementation. The series covers why systems are attacked, how operating systems and applications are protected, how weaknesses are found and fixed, and how to prove that a control actually works.

> [!warning]+ Audience and depth
>
> You are assumed to know basic programming, variables, functions, and what an operating system does. You are not assumed to know security. Every note starts with a beginner-friendly explanation and then goes deep into architecture, mechanism, commands, and trade-offs. Do not skip the early modules: later notes assume their vocabulary.

---

## 1. Learning Objectives

By the end of this series you should be able to:

1. Explain security objectives (confidentiality, integrity, availability, authenticity, accountability, non-repudiation) and distinguish them precisely.
2. Apply classic security principles such as least privilege, defense in depth, fail-safe defaults, complete mediation, and separation of duties to a real system design.
3. Model threats against a system using assets, adversaries, attack surfaces, and trust boundaries, and produce a simple threat model.
4. Harden a Linux and a Windows host using documented baselines, with verified results and a rollback plan.
5. Write and review secure configuration for SSH, sudoers, PAM, firewalls, TLS, databases, and secrets handling.
6. Manage the full patch lifecycle: inventory, identification, prioritisation, testing, deployment, verification, rollback, and emergency change.
7. Run a vulnerability management programme: discover assets, scan safely, validate findings, score and prioritise them, remediate, and report.
8. Explain how endpoint security products detect malware using signatures, heuristics, behaviour, and telemetry, and recognise their limitations.
9. Build security into software: secure design, secure coding, SAST, DAST, SCA, dependency and secret scanning, and secure review.
10. Explain common vulnerability classes (injection, XSS, path traversal, deserialisation, misconfiguration) at the level of root cause, abuse, and correct fix.
11. Perform practical hardening, assessment, and automation tasks in isolated virtual machines using the lab catalogue.
12. Produce professional artefacts: a hardening checklist, a patch inventory, a vulnerability report, a remediation plan, and a system inventory report.

---

## 2. Required Prerequisites

Before starting, you should be comfortable with:

- Basic programming in at least one language. Python examples are used throughout; you need to be able to read a function, a loop, and a dictionary.
- Basic computer architecture: CPU, memory, storage, processes, and files.
- What an operating system does: processes, users, permissions, files, and services.
- Basic command-line use: navigating directories, running a command, reading output, and redirecting output to a file.
- Basic networking from `01-Networking-Fundamentals/`: IP addresses, ports, TCP versus UDP, DNS, and TLS. If you do not know these, read [[What-Is-a-Computer-Network]], [[TCP-vs-UDP]], [[DNS]], and [[TLS]] first.

Not required before starting:

- Prior security certification or professional experience.
- Advanced cryptography. Module 7 explains the security properties you need; deep mathematics lives in `04-Cryptography/`.
- Linux or Windows administration expertise. Commands are introduced with explanation and expected output.

> [!note]+ Lab hardware and legal boundary
>
> All labs run in virtual machines or isolated local environments on hardware you control. Never scan, probe, or modify a system you do not own or have written authorisation to test. The labs use private address ranges such as `192.168.56.0/24` and dummy credentials only.

---

## 3. Complete Topic Hierarchy

The series has seven theory modules and one practical lab module.

| Module | Directory | Notes | Focus |
|---|---|---|---|
| Module 1 | `System-Security-Fundamentals/` | 27 | Vocabulary, objectives, principles, risk, threat modeling, controls |
| Module 2 | `System-Hardening/` | 25 | Reducing attack surface on Linux and Windows hosts |
| Module 3 | `Secure-Configuration/` | 27 | Writing and auditing secure configuration files and policy |
| Module 4 | `Patch-Management/` | 26 | Keeping systems current with tested, verified patches |
| Module 5 | `Vulnerability-Management/` | 25 | Finding, scoring, prioritising, and fixing weaknesses |
| Module 6 | `Endpoint-Security/` | 30 | Detecting and responding to compromise on hosts |
| Module 7 | `Application-Security/` | 33 | Building and testing secure software |
| Module 8 | `Practical-Labs/` | 46 | Nine lab categories with complete procedures |

Total planned notes: 239, plus this plan, `PROGRESS.md`, and the domain `README.md`.

### Module 1 — System Security Fundamentals

- [[Introduction-to-System-Security]]
- [[What-Is-a-Computer-System]]
- [[System-Security-vs-Information-Security]]
- [[Security-Objectives-CIA-Triad]]
- [[Confidentiality]]
- [[Integrity]]
- [[Availability]]
- [[Authenticity]]
- [[Accountability]]
- [[Non-Repudiation]]
- [[Security-Principles]]
- [[Principle-of-Least-Privilege]]
- [[Defense-in-Depth]]
- [[Fail-Safe-Defaults]]
- [[Complete-Mediation]]
- [[Separation-of-Duties]]
- [[Attack-Surface]]
- [[Threat-Vulnerability-Risk-and-Exploit]]
- [[Threat-Modeling-Fundamentals]]
- [[Security-Boundaries-and-Trust-Boundaries]]
- [[Security-Controls]]
- [[Administrative-Technical-and-Physical-Controls]]
- [[Preventive-Detective-Corrective-and-Recovery-Controls]]
- [[Security-Policies-and-Procedures]]
- [[System-Security-Architecture]]
- [[Security-Lifecycle]]
- [[Security-Assessment-Fundamentals]]

### Module 2 — System Hardening

- [[Introduction-to-System-Hardening]]
- [[Hardening-Methodology]]
- [[Secure-System-Baselines]]
- [[Attack-Surface-Reduction]]
- [[Unnecessary-Services]]
- [[Service-Management]]
- [[Process-and-Daemon-Security]]
- [[User-Account-Hardening]]
- [[Privilege-Reduction]]
- [[File-Permission-Hardening]]
- [[Directory-Permission-Hardening]]
- [[Network-Service-Hardening]]
- [[Firewall-Configuration]]
- [[SSH-Hardening]]
- [[Remote-Access-Security]]
- [[Logging-and-Auditing]]
- [[Time-Synchronization]]
- [[Secure-Boot-Fundamentals]]
- [[BIOS-and-UEFI-Security]]
- [[Disk-Encryption]]
- [[Backup-Security]]
- [[Configuration-Drift]]
- [[Security-Baseline-Validation]]
- [[CIS-Benchmarks]]
- [[System-Hardening-Automation]]

### Module 3 — Secure Configuration

- [[Introduction-to-Secure-Configuration]]
- [[Security-Configuration-Baselines]]
- [[Configuration-Management]]
- [[Secure-Defaults]]
- [[Operating-System-Configuration]]
- [[Linux-Security-Configuration]]
- [[Windows-Security-Configuration]]
- [[User-and-Group-Configuration]]
- [[Authentication-Configuration]]
- [[Password-Policies]]
- [[Account-Lockout-Policies]]
- [[File-System-Security]]
- [[Registry-Security]]
- [[Service-Configuration]]
- [[Network-Configuration]]
- [[Firewall-Rules]]
- [[DNS-Configuration-Security]]
- [[SSH-Configuration]]
- [[TLS-Configuration]]
- [[Certificate-Management]]
- [[Application-Configuration]]
- [[Database-Configuration-Security]]
- [[Environment-Variable-Security]]
- [[Secrets-Management]]
- [[Configuration-Auditing]]
- [[Configuration-Compliance]]
- [[Automated-Configuration-Management]]

### Module 4 — Patch Management

- [[Introduction-to-Patch-Management]]
- [[Why-Security-Patches-Matter]]
- [[Patch-Lifecycle]]
- [[Vulnerability-Discovery]]
- [[Patch-Identification]]
- [[Patch-Prioritization]]
- [[Patch-Testing]]
- [[Patch-Deployment]]
- [[Patch-Verification]]
- [[Patch-Rollback]]
- [[Emergency-Patching]]
- [[Operating-System-Updates]]
- [[Application-Updates]]
- [[Firmware-Updates]]
- [[Kernel-Updates]]
- [[Dependency-Updates]]
- [[Package-Managers]]
- [[Linux-APT]]
- [[Linux-DNF]]
- [[Windows-Update]]
- [[Windows-Update-for-Business]]
- [[Automated-Patch-Management]]
- [[Patch-Compliance]]
- [[Unsupported-Software]]
- [[End-of-Life-Systems]]
- [[Patch-Management-Automation]]

### Module 5 — Vulnerability Management

- [[Introduction-to-Vulnerability-Management]]
- [[Vulnerability-vs-Threat-vs-Risk]]
- [[Vulnerability-Management-Lifecycle]]
- [[Asset-Discovery]]
- [[Asset-Inventory]]
- [[Vulnerability-Scanning]]
- [[Authenticated-Scanning]]
- [[Unauthenticated-Scanning]]
- [[False-Positives]]
- [[False-Negatives]]
- [[Vulnerability-Validation]]
- [[Vulnerability-Prioritization]]
- [[CVE]]
- [[CVSS]]
- [[CWE]]
- [[CPE]]
- [[EPSS]]
- [[Known-Exploited-Vulnerabilities-Catalog]]
- [[Risk-Based-Vulnerability-Management]]
- [[Vulnerability-Remediation]]
- [[Vulnerability-Mitigation]]
- [[Vulnerability-Acceptance]]
- [[Vulnerability-Reporting]]
- [[Continuous-Vulnerability-Monitoring]]
- [[Vulnerability-Management-Automation]]

### Module 6 — Endpoint Security

- [[Introduction-to-Endpoint-Security]]
- [[Endpoint-Threat-Landscape]]
- [[Endpoint-Protection-Architecture]]
- [[Antivirus]]
- [[Anti-Malware]]
- [[Endpoint-Detection-and-Response]]
- [[Extended-Detection-and-Response]]
- [[Host-Based-Intrusion-Detection]]
- [[Host-Based-Firewalls]]
- [[Application-Control]]
- [[Device-Control]]
- [[USB-Security]]
- [[Endpoint-Disk-Encryption]]
- [[Endpoint-Data-Protection]]
- [[Host-Logging]]
- [[Endpoint-Telemetry]]
- [[Behavioral-Detection]]
- [[Signature-Based-Detection]]
- [[Heuristic-Detection]]
- [[Malware-Detection-Fundamentals]]
- [[Ransomware-Protection]]
- [[Rootkit-Detection]]
- [[Persistence-Detection]]
- [[Windows-Defender-Architecture]]
- [[Microsoft-Defender-Antivirus]]
- [[Linux-Endpoint-Security]]
- [[Sysmon]]
- [[Windows-Event-Logs]]
- [[Endpoint-Monitoring]]
- [[Endpoint-Security-Incident-Response]]

### Module 7 — Application Security

- [[Introduction-to-Application-Security]]
- [[Secure-Software-Development-Lifecycle]]
- [[Security-Requirements]]
- [[Secure-Design]]
- [[Threat-Modeling-for-Applications]]
- [[Secure-Coding]]
- [[Code-Review]]
- [[Static-Application-Security-Testing]]
- [[Dynamic-Application-Security-Testing]]
- [[Software-Composition-Analysis]]
- [[Interactive-Application-Security-Testing]]
- [[Dependency-Security]]
- [[Secrets-Detection]]
- [[Input-Validation]]
- [[Output-Encoding]]
- [[Authentication-Security]]
- [[Authorization-Security]]
- [[Session-Management]]
- [[Cryptographic-Implementation]]
- [[Error-Handling]]
- [[Logging-Security]]
- [[API-Security-Fundamentals]]
- [[Database-Security]]
- [[SQL-Injection-Fundamentals]]
- [[Cross-Site-Scripting-Fundamentals]]
- [[Command-Injection-Fundamentals]]
- [[Path-Traversal-Fundamentals]]
- [[Insecure-Deserialization]]
- [[Security-Misconfiguration]]
- [[Supply-Chain-Security]]
- [[Software-Bill-of-Materials]]
- [[Application-Security-Testing]]
- [[Security-Testing-Automation]]

### Module 8 — Practical Labs

Lab categories and counts:

| Category | Directory | Labs |
|---|---|---|
| Linux Hardening | `Practical-Labs/Linux-Hardening/` | 9 |
| Windows Hardening | `Practical-Labs/Windows-Hardening/` | 8 |
| Secure Configuration | `Practical-Labs/Secure-Configuration/` | 2 |
| Patch Management | `Practical-Labs/Patch-Management/` | 5 |
| Vulnerability Assessment | `Practical-Labs/Vulnerability-Assessment/` | 7 |
| Endpoint Security | `Practical-Labs/Endpoint-Security/` | 2 |
| Application Security | `Practical-Labs/Application-Security/` | 6 |
| Security Auditing | `Practical-Labs/Security-Auditing/` | 2 |
| Automation | `Practical-Labs/Automation/` | 5 |

---

## 4. Module Descriptions

### Module 1: System Security Fundamentals

This module builds the language of the rest of the series. It starts with what a computer system actually is, from hardware and firmware through the operating system and applications to users and data. It then defines the six security objectives, explains the classic principles, and introduces risk, threat modeling, trust boundaries, controls, policies, architecture, lifecycle, and assessment. The central idea is that a weakness in one layer can undermine every layer above it.

### Module 2: System Hardening

This module is about reducing attack surface. It teaches a repeatable methodology: inventory, baseline, remove unnecessary capability, restrict privilege, protect the filesystem and network, configure logging, secure the boot chain and storage, and validate continuously. Linux and Windows are covered side by side with real commands and verification steps. Every risky command is flagged with its potential impact.

### Module 3: Secure Configuration

Configuration is where policy becomes reality. This module teaches how to write, review, and audit configuration files and policy objects. It covers `/etc/ssh/sshd_config`, `/etc/sudoers`, PAM, firewall rules, Windows Local Security Policy and Registry, nginx and Apache, and PostgreSQL. Each topic includes before-and-after examples with an explanation of why the insecure setting is dangerous and what the secure alternative changes.

### Module 4: Patch Management

Patch management is the disciplined process of keeping systems current. This module covers discovery, identification, prioritisation, testing, deployment, verification, rollback, and emergency change. It explains APT, DNF, RPM, dpkg inspection, Windows Update, and Windows Update for Business, and it includes a sample patch inventory and status report. The recurring theme is that speed without testing creates outages, and delay without justification creates breaches.

### Module 5: Vulnerability Management

This module turns scanning into a decision-making process. It explains asset discovery, authenticated and unauthenticated scanning, false positives and negatives, validation, CVSS and its limitations, CWE, CPE, EPSS, the Known Exploited Vulnerabilities catalog, risk-based prioritisation, remediation, mitigation, acceptance, reporting, and continuous monitoring. Tools are introduced conceptually here and exercised in Module 8.

### Module 6: Endpoint Security

Endpoints are where most intrusions land. This module explains the endpoint threat landscape, protection architecture, antivirus and anti-malware, EDR and XDR, host firewalls and intrusion detection, application and device control, disk encryption, telemetry, signature, heuristic and behavioural detection, ransomware and rootkit defence, Windows Defender internals, Sysmon, and incident response. It is explicit about what antivirus cannot do.

### Module 7: Application Security

This module moves from hosts to the software running on them. It covers the secure SDLC, requirements, design, threat modeling, secure coding, review, SAST, DAST, SCA, IAST, dependency and secret scanning, input validation, output encoding, authentication, authorisation, session management, cryptography use, error handling, logging, API and database security, and the major vulnerability classes. Vulnerable and corrected code is shown side by side, with Python, JavaScript, and Django examples.

### Module 8: Practical Labs

Nine categories of hands-on labs turn theory into skill. Every lab states its objective, difficulty, prerequisites, tools, environment, architecture, safety rules, initial state, procedure, commands, expected output, technical explanation, verification, common errors, troubleshooting, security observations, cleanup, questions, and references.

---

## 5. Topic Dependencies

### Learning path

```mermaid
flowchart TD
    M1["Module 1: Fundamentals"] --> M2["Module 2: System Hardening"]
    M1 --> M3["Module 3: Secure Configuration"]
    M2 --> M3
    M3 --> M4["Module 4: Patch Management"]
    M3 --> M5["Module 5: Vulnerability Management"]
    M4 --> M5
    M5 --> M6["Module 6: Endpoint Security"]
    M5 --> M7["Module 7: Application Security"]
    M2 --> M6
    M6 --> M8["Module 8: Practical Labs"]
    M7 --> M8
```

### Detailed dependency map

```mermaid
flowchart TD
    SYS["What Is a Computer System"] --> LAYERS["Hardware, firmware, OS, applications, users"]
    LAYERS --> CIA["CIA and other objectives"]
    CIA --> PRIN["Security principles"]
    PRIN --> RISK["Threat, vulnerability, risk, exploit"]
    RISK --> TM["Threat modeling and trust boundaries"]
    TM --> CTRL["Security controls"]
    CTRL --> BASE["Secure baselines"]
    BASE --> HARD["Hardening: services, users, permissions, firewall"]
    HARD --> CONFIG["Secure configuration and secrets"]
    CONFIG --> PATCH["Patch management"]
    PATCH --> VULN["Vulnerability management"]
    HARD --> ENDPOINT["Endpoint security"]
    VULN --> ENDPOINT
    CONFIG --> APPSEC["Application security"]
    VULN --> APPSEC
    ENDPOINT --> LABS["Practical labs"]
    APPSEC --> LABS
```

### Why this order

- Fundamentals must come first because every later note uses words such as control, threat, trust boundary, and attack surface.
- Hardening and secure configuration are tightly coupled. Hardening decides what to change; configuration shows how to express the change and keep it consistent.
- Patch management and vulnerability management are different disciplines. Patching fixes known flaws in known software; vulnerability management decides what to fix first based on exposure and risk. Patch mechanics are learned before scanning so the reader understands what a scan result means.
- Endpoint security assumes you know what a service, a permission, and a baseline are.
- Application security assumes the host and its configuration are already understood, because application flaws and host misconfiguration interact.
- Labs come last so that every command and tool has already been explained.

---

## 6. Recommended Learning Sequence

1. Phase 1, Foundations: read all of Module 1 in order. Do not skim [[Threat-Vulnerability-Risk-and-Exploit]] or [[Security-Boundaries-and-Trust-Boundaries]]; later modules depend on them.
2. Phase 2, Host defence: read Module 2, then Module 3. Keep a personal checklist of every command you run and what it changes.
3. Phase 3, Maintaining defence: read Module 4, then Module 5. Build a small patch inventory and a mock vulnerability register as you go.
4. Phase 4, Detection and software: read Module 6, then Module 7. These are the largest modules; take them in the listed order.
5. Phase 5, Practice: work through Module 8 labs in the order given in each category. Start with Linux Hardening, then Windows Hardening, then Vulnerability Assessment, Patch Management, Application Security, Automation, and the auditing categories.
6. Phase 6, Assessment: attempt the final practical assessment in section 13 without looking at the notes.

---

## 7. Practical Exercises

Practical work is not optional. The following exercises are available in `Practical-Labs/`.

- Linux Hardening: inspect users and groups, audit file permissions, identify unnecessary services, configure SSH securely, configure a host firewall, audit sudo privileges, inspect running processes, configure audit logging, apply a baseline.
- Windows Hardening: inspect security settings, audit local accounts, inspect services, configure Defender Firewall, review Defender status, inspect Event Logs, configure BitLocker where supported, audit PowerShell security settings.
- Secure Configuration: review an SSH configuration, audit sudoers and PAM.
- Patch Management: inspect installed packages, identify outdated packages, apply updates in a test environment, verify installed versions, create a patch inventory report.
- Vulnerability Assessment: discover hosts in a private lab, scan open ports, identify service versions, run a local assessment, validate a finding, prioritise findings, prepare a remediation report.
- Endpoint Security: endpoint inventory with PowerShell, Linux endpoint inspection with a Bash script.
- Application Security: detect hardcoded secrets, scan dependencies, run static analysis, test input validation, fix a vulnerable application, verify the fix.
- Security Auditing: Linux audit with Lynis, Windows audit with the Microsoft Security Compliance Toolkit.
- Automation: Linux audit script, Windows audit script, system inventory report, patch status report, automated checks.

Each lab must end with a verification step. A change you cannot verify is not a completed change.

---

## 8. Required Tools

These tools are used in the labs. All are free or have free evaluation options.

- Virtualisation: VirtualBox or VMware Workstation Player.
- Linux: a current Ubuntu LTS or Debian stable VM, and optionally RHEL or Rocky Linux for DNF practice.
- Windows: a Windows 11 or Windows Server evaluation VM.
- Command line: Bash, PowerShell 7, Windows Terminal.
- Scanning: Nmap, Greenbone/OpenVAS or Nessus essentials concepts, Trivy, Lynis, OWASP Dependency-Check, OSV Scanner.
- Application security: Bandit for Python, Semgrep, npm audit or pip-audit, GitLeaks or trufflehog in a lab repository.
- Configuration and automation: OpenSSH, sudo, `auditd`, `journalctl`, `nftables`, `ufw`, Group Policy, Ansible concepts.
- Text editor or IDE: Visual Studio Code.

---

## 9. Recommended Software

- Ubuntu 24.04 LTS or a later LTS for consistent `systemd`, APT, and OpenSSH behaviour.
- Rocky Linux 9 or RHEL 9 for DNF, RPM, and SELinux context.
- Windows 11 23H2 or Windows Server 2022 evaluation for Group Policy, Defender, BitLocker, and Sysmon.
- Python 3.11 or later with `pip`, `venv`, and a local Git repository.
- Docker Desktop or Podman for isolated intentionally vulnerable applications such as OWASP Juice Shop, used only on a host-only network.
- A password manager for lab credentials, with dummy values only.

---

## 10. Suggested Lab Environments

> [!warning]+ Isolate everything
>
> Run all labs on a host-only or internal virtual network. Do not bridge a vulnerable VM to a network that contains real machines. Take a VM snapshot before every configuration change. Never use production systems for destructive experiments.

- Environment A, Linux hardening lab: one Ubuntu VM, host-only adapter, snapshot taken, a non-root lab user with a dummy password.
- Environment B, Windows hardening lab: one Windows evaluation VM, host-only adapter, local administrator access, restore point created.
- Environment C, vulnerability lab: two VMs on one internal network, one attacker-style Linux VM and one intentionally vulnerable target VM, both owned and operated by the learner.
- Environment D, application security lab: a local Git repository with deliberately vulnerable Python and JavaScript examples, plus a virtual environment. Never publish credentials or findings from this repo.
- Environment E, automation lab: a control VM that runs audit scripts against the other lab VMs using read-only credentials created for the lab.

---

## 11. Cross-Links to Other Vault Sections

Other domains in this vault are currently empty, so they are listed as paths rather than broken Obsidian links. The connections are real and will become clickable as those domains are written.

| System Security topic | Related domain | Nature of the connection |
|---|---|---|
| Module 1 principles and trust boundaries | `03-Network-Security/` | Network segmentation and perimeter design implement these ideas. |
| [[TLS-Configuration]], [[Certificate-Management]] | `04-Cryptography/` | Cipher suites, keys, hashing, and certificates are cryptographic mechanisms. |
| [[SSH-Hardening]], Linux and Windows command notes | `05-Linux-and-Ethical-Hacking-Tools/` | Command fluency and tool usage are developed there. |
| [[BIOS-and-UEFI-Security]], [[Disk-Encryption]], [[Secure-Boot-Fundamentals]] | `06-Operating-System-Security/` | That domain goes deeper into OS internals and memory protection. |
| [[SQL-Injection-Fundamentals]], [[Cross-Site-Scripting-Fundamentals]], [[API-Security-Fundamentals]] | `07-Web-Security/` | Web-specific exploitation and defence are covered there. |
| [[Vulnerability-Scanning]], [[Threat-Modeling-Fundamentals]] | `08-Penetration-Testing/` | Authorised testing uses the same discovery and modeling skills. |
| [[Host-Logging]], [[Endpoint-Telemetry]], [[Windows-Event-Logs]] | `09-Digital-Forensics/` | Logs and telemetry become evidence during investigations. |
| [[Malware-Detection-Fundamentals]], [[Persistence-Detection]] | `10-Malware-Analysis/` | That domain analyses the artifacts these notes teach you to detect. |
| [[Password-Policies]], [[Authentication-Configuration]], [[Authorization-Security]] | `11-Identity-and-Access-Management/` | IAM implements identity controls at enterprise scale. |
| [[CIS-Benchmarks]], [[Security-Policies-and-Procedures]] | `12-Security-Standards-and-Frameworks/` | Standards provide the governance context for baselines. |
| [[CVE]], [[CVSS]], [[Known-Exploited-Vulnerabilities-Catalog]] | `13-Security-Research-and-Case-Studies/` | Real incidents show how scoring translates to impact. |
| All Module 8 labs | `14-Practical-Labs-and-CTFs/` | Additional lab platforms extend this catalogue. |
| Every References section | `15-References-and-Resources/` | A central library of standards and documentation. |

> [!note]+ Linking within this domain
>
> Use `[[Note Name]]` freely for notes listed in this plan. Do not create placeholder notes merely to satisfy a link. If a related note is not planned, describe the connection in words instead.

---

## 12. Module Completion Criteria

### General criteria applied to every note

- [ ] Definition, purpose, background, and importance are explained in beginner-friendly English.
- [ ] Jargon is defined in parentheses at first use.
- [ ] Internal architecture, components, data flow, and configuration mechanisms are explained.
- [ ] Attack surface, threats, root causes, impact, detection, and mitigation are covered where applicable.
- [ ] At least one real, explained command, script, code sample, or configuration example is included where appropriate.
- [ ] Every command or script has its purpose, syntax, arguments, privileges, expected output, errors, security implications, and verification explained.
- [ ] Advanced considerations, trade-offs, and enterprise context are included where applicable.
- [ ] Mermaid diagrams are used where they clarify and are explained in surrounding text.
- [ ] `## References` contains real primary sources with title, organisation, URL, date or version, and access date.
- [ ] No invented commands, CVEs, options, references, or output. Illustrative output is labelled.
- [ ] No `==highlighting==`, minimal bold, valid Markdown, language-tagged code blocks.
- [ ] Obsidian links resolve to notes in this plan.
- [ ] No substantial duplication of another note.

### Module 1 checklist

- [ ] All 27 notes exist and explain the hardware/firmware/OS/application/user stack.
- [ ] All six security objectives have distinct notes with clear examples.
- [ ] Risk terminology is consistent across [[Threat-Vulnerability-Risk-and-Exploit]] and [[Vulnerability-vs-Threat-vs-Risk]].
- [ ] Threat modeling is introduced once here and adapted for applications in Module 7.
- [ ] Control categories are explained with concrete system examples.

### Module 2 checklist

- [ ] All 25 notes exist with both Linux and Windows examples where relevant.
- [ ] Every required Linux command (`systemctl`, `ps`, `ss`, `lsof`, `chmod`, `chown`, `umask`, `sudo`, `visudo`, `ufw`, `nftables`, `iptables`, `journalctl`, `auditd`, `fail2ban`) is explained with flags and verification.
- [ ] Every required Windows topic (Defender Firewall, Microsoft Defender, Services, Local Security Policy, Group Policy, Event Viewer, PowerShell, Update, BitLocker, UAC, WDAC) is covered.
- [ ] Risky commands carry warnings and rollback guidance.
- [ ] Disk encryption concepts here are not repeated in Module 6.

### Module 3 checklist

- [ ] All 27 notes exist with real configuration examples.
- [ ] `/etc/ssh/sshd_config`, `/etc/sudoers`, PAM, firewall config, Local Security Policy, Registry, nginx, Apache, and PostgreSQL are represented.
- [ ] Each configuration topic has an insecure example and a secure replacement with explanation.
- [ ] A version-check warning appears before configuration guidance.
- [ ] TLS handshake details are linked to the networking domain, not repeated.

### Module 4 checklist

- [ ] All 26 notes exist and cover the full lifecycle.
- [ ] APT, DNF, RPM, Debian package inspection, and PowerShell update commands are explained.
- [ ] A sample patch inventory and a sample patch status report are included.
- [ ] Testing and rollback are treated as mandatory, not optional.
- [ ] End-of-life and unsupported software are handled explicitly.

### Module 5 checklist

- [ ] All 25 notes exist.
- [ ] CVE structure, CVSS metrics, CWE, CPE, EPSS, and KEV are explained with examples.
- [ ] The difference between CVSS severity and organisational risk is explicit.
- [ ] A sample vulnerability assessment report is included.
- [ ] Tool guidance stays in authorized-lab scope.

### Module 6 checklist

- [ ] All 30 notes exist.
- [ ] Signature, heuristic, behavioural detection, and telemetry are distinguished clearly.
- [ ] Windows Defender, Sysmon, and Windows Event Logs are covered with real commands.
- [ ] Antivirus limitations are stated without ambiguity.
- [ ] Endpoint disk encryption links to Module 2 rather than repeating it.

### Module 7 checklist

- [ ] All 33 notes exist.
- [ ] Secure SDLC and each major testing method are explained.
- [ ] Vulnerable and corrected code appear side by side for the major vulnerability classes.
- [ ] Python, JavaScript, and Django examples are used where they fit.
- [ ] OWASP is a primary reference.
- [ ] Web Security and Network Security domains are linked by path, not duplicated.

### Module 8 checklist

- [ ] All 46 labs exist in the correct category directory.
- [ ] Every lab has all 20 required sections in order.
- [ ] Every lab states its isolated environment and safety rules.
- [ ] Every lab has a verification procedure and a cleanup procedure.
- [ ] Every lab ends with questions and references.
- [ ] No lab targets a public IP address or an unauthorised system.

---

## 13. Final Practical Assessment

Complete this assessment in your lab environment without consulting the notes. Record your evidence in a single Markdown report.

1. Build a small network of one Linux and one Windows VM on an internal virtual switch. Take snapshots before starting.
2. Produce an asset inventory: hostnames, IP addresses, operating system versions, installed software versions, and local accounts.
3. Create a threat model for one host. Identify assets, trust boundaries, two credible threats, and one control for each threat.
4. Harden the Linux host: remove an unnecessary service, restrict a file permission, secure SSH, configure a host firewall, and enable audit logging. Verify each change with a command and save the output.
5. Harden the Windows host: review local accounts, inspect services, enable and test a firewall rule, review Defender status, and inspect a security event log. Verify each change.
6. Write a secure configuration snippet for SSH or nginx and explain every directive.
7. Inspect installed packages on Linux and Windows, identify one outdated item, and document a safe update plan including test and rollback steps.
8. Run an authorized vulnerability scan against your own lab target. Validate one finding manually, score it, prioritise it, and write a short remediation report.
9. Inspect endpoint telemetry on one host and describe one normal and one suspicious event.
10. Take a deliberately vulnerable Python function, explain the flaw, write the corrected version, and show a test that proves the fix.
11. Write a Bash or PowerShell script that gathers a basic security inventory and explain each line.
12. Submit a final report containing all evidence, commands, outputs, decisions, and lessons learned.

Passing standard: every claim in the report is backed by command output or configuration evidence, all findings are prioritised with a stated rationale, and no lab action touched an unauthorised system.

---

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology, 2024. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-23.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-23.
- [Microsoft Learn: Security documentation](https://learn.microsoft.com/en-us/security/) — Microsoft, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
