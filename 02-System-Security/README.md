---
title: System Security
aliases:
  - System Security Vault
  - System Security Domain
tags:
  - system-security
  - index
type: index
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# System Security

Welcome to the System Security domain. This is a complete, beginner-to-advanced textbook that teaches how computer systems are protected, how they are attacked, how weaknesses are found and fixed, and how to prove that a security control works.

> [!info]+ Start here
>
> Read [[LEARNING-PLAN]] first. It defines the learning objectives, prerequisites, module order, dependency diagrams, lab catalogue, and completion criteria. Then follow the modules in order, beginning with [[Introduction-to-System-Security]]. Use [[PROGRESS]] to see what is complete.

> [!warning]+ Study order matters
>
> Module 8 labs assume the theory from Modules 1 to 7. Do not start with the labs unless you already know the material. If a lab does not make sense, return to the theory note it links to.

---

## How to Use This Domain

1. Read [[LEARNING-PLAN]] once in full.
2. Work through Modules 1 to 7 in order. Each note links to related notes.
3. Take notes on every command you run and what it changed.
4. After the theory, work through Module 8 labs in the order listed in the plan.
5. Attempt the final practical assessment in [[LEARNING-PLAN#13. Final Practical Assessment|LEARNING-PLAN]] without consulting the notes.

---

## Module Index

### Module 1: System Security Fundamentals

Directory: `System-Security-Fundamentals/`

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

### Module 2: System Hardening

Directory: `System-Hardening/`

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

### Module 3: Secure Configuration

Directory: `Secure-Configuration/`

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

### Module 4: Patch Management

Directory: `Patch-Management/`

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

### Module 5: Vulnerability Management

Directory: `Vulnerability-Management/`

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

### Module 6: Endpoint Security

Directory: `Endpoint-Security/`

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

### Module 7: Application Security

Directory: `Application-Security/`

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

### Module 8: Practical Labs

#### Linux Hardening

- [[Inspect-Linux-Users-and-Groups]]
- [[Audit-File-Permissions]]
- [[Identify-Unnecessary-Services]]
- [[Configure-SSH-Securely]]
- [[Configure-Host-Firewall]]
- [[Audit-Sudo-Privileges]]
- [[Inspect-Running-Processes]]
- [[Configure-Audit-Logging]]
- [[Apply-Linux-Security-Baseline]]

#### Windows Hardening

- [[Inspect-Windows-Security-Settings]]
- [[Audit-Local-Accounts]]
- [[Inspect-Windows-Services]]
- [[Configure-Windows-Defender-Firewall]]
- [[Review-Windows-Defender-Status]]
- [[Inspect-Windows-Event-Logs]]
- [[Configure-BitLocker]]
- [[Audit-PowerShell-Security-Settings]]

#### Secure Configuration

- [[Secure-SSH-Configuration-Review]]
- [[Audit-Sudoers-and-PAM-Configuration]]

#### Patch Management

- [[Inspect-Installed-Packages]]
- [[Identify-Outdated-Packages]]
- [[Apply-Updates-in-Test-Environment]]
- [[Verify-Installed-Patch-Versions]]
- [[Create-Patch-Inventory-Report]]

#### Vulnerability Assessment

- [[Discover-Hosts-in-Private-Lab]]
- [[Scan-Open-Ports]]
- [[Identify-Service-Versions]]
- [[Run-Local-Vulnerability-Assessment]]
- [[Validate-a-Finding]]
- [[Prioritize-Findings]]
- [[Prepare-Remediation-Report]]

#### Endpoint Security

- [[Endpoint-Inventory-with-PowerShell]]
- [[Linux-Endpoint-Inspection-Script]]

#### Application Security

- [[Detect-Hardcoded-Secrets]]
- [[Scan-Dependencies]]
- [[Run-Static-Analysis]]
- [[Test-Input-Validation]]
- [[Fix-Vulnerable-Application]]
- [[Verify-Security-Fix]]

#### Security Auditing

- [[Linux-Security-Audit-with-Lynis]]
- [[Windows-Security-Audit-with-Compliance-Toolkit]]

#### Automation

- [[Create-Linux-Security-Audit-Script]]
- [[Create-Windows-Security-Audit-Script]]
- [[Generate-System-Inventory-Report]]
- [[Generate-Patch-Status-Report]]
- [[Automate-Security-Checks]]

---

## Project Records

- [[LEARNING-PLAN]] — objectives, prerequisites, hierarchy, dependencies, lab catalogue, tools, environments, cross-links, completion criteria, final assessment.
- [[PROGRESS]] — live status of all 239 notes.

---

## Safety and Ethics

> [!warning]+ Authorized environments only
>
> Every lab runs in a virtual machine or isolated local environment you control. Take a snapshot before each change. Use private address ranges and dummy credentials. Never scan public IP addresses, never test systems you do not own or have written permission to test, and never use production systems for destructive experiments. Offensive techniques are described only so you can recognise and defend against them.

---

## Cross-Domain Connections

This domain connects to:

- `01-Networking-Fundamentals/` — protocols, TLS, addressing, and traffic.
- `03-Network-Security/` — network attacks and defences.
- `04-Cryptography/` — algorithms, keys, and certificates.
- `05-Linux-and-Ethical-Hacking-Tools/` — command-line and tool fluency.
- `06-Operating-System-Security/` — OS internals and memory protection.
- `07-Web-Security/` — web-specific vulnerabilities.
- `08-Penetration-Testing/` — authorised testing methodology.
- `09-Digital-Forensics/` — logs and telemetry as evidence.
- `10-Malware-Analysis/` — malware artefacts and behaviour.
- `11-Identity-and-Access-Management/` — enterprise identity controls.
- `12-Security-Standards-and-Frameworks/` — governance and compliance.
- `13-Security-Research-and-Case-Studies/` — real incidents and research.
- `14-Practical-Labs-and-CTFs/` — additional practice platforms.
- `15-References-and-Resources/` — shared standards library.

A full connection table is in [[LEARNING-PLAN#11. Cross-Links to Other Vault Sections|LEARNING-PLAN]].

---

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology, 2024. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-23.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-23.
- [Microsoft Learn: Security documentation](https://learn.microsoft.com/en-us/security/) — Microsoft. Accessed 2026-11-23.
