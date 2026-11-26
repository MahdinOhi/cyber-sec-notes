---
title: Penetration Testing
aliases:
  - Penetration Testing Domain
tags:
  - penetration-testing
  - index
type: index
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Penetration Testing

A professional textbook for authorized penetration testing. The series covers methodology, rules of engagement, reconnaissance, enumeration, vulnerability analysis, controlled exploitation, privilege escalation, post-exploitation, reporting, and integrated practice scenarios.

> [!info]+ Start here
>
> Read [[LEARNING-PLAN]] for the roadmap and [[PROGRESS]] for live status. Begin with [[Introduction-to-Penetration-Testing]] and [[Penetration-Testing-Lifecycle]].

> [!warning]+ Authorized testing only
>
> Every exercise uses a local VM, a container, an isolated network, a CTF environment, or a target with written permission. Technical access never equals authorization. Do not attack public systems.

> [!important]+ Scope of this module
>
> This module teaches penetration testing application. It links to Modules 01–07 for foundational theory. Read those modules first when a concept is unfamiliar.

---

## Module Navigation

| Module | Directory | Notes | Focus |
|---|---|---:|---|
| 01 | `Methodology/` | 30 | Lifecycle, test types, phases, ethics |
| 02 | `Rules-of-Engagement/` | 27 | Authorization, scope, boundaries, seven templates |
| 03 | `Reconnaissance/` | 28 | OSINT, DNS, certificates, attack surface mapping |
| 04 | `Enumeration/` | 36 | Ports, services, versions, protocols, AD and Linux |
| 05 | `Vulnerability-Analysis/` | 31 | CVE, CWE, CVSS v4.0, EPSS, KEV, validation |
| 06 | `Exploitation/` | 35 | Controlled validation, memory corruption concepts, tools |
| 07 | `Privilege-Escalation/` | 32 | Linux and Windows privilege models and misconfigurations |
| 08 | `Post-Exploitation/` | 22 | Access impact, evidence, cleanup, defense |
| 09 | `Reporting/` | 33 | Findings, severity, remediation, nine templates |
| 10 | `Practice-Scenarios/` | 57 | Integrated labs and separate solution notes |

---

## Recommended Sequence

1. Methodology and Rules of Engagement.
2. Reconnaissance and Enumeration.
3. Vulnerability Analysis.
4. Exploitation and Privilege Escalation.
5. Post-Exploitation.
6. Reporting.
7. Practice Scenarios.

Complete the practical exercise at the end of each phase before moving on. The final scenarios combine all phases.

---

## Important Notes

- [[Penetration-Testing-Lifecycle]] — complete engagement flow.
- [[Authorization-and-Written-Permission]] — legal boundary.
- [[Scope-Definition]] — defining assets and exclusions.
- [[CVSS-v4.0]] — current scoring standard.
- [[CISA-KEV-Catalog]] — exploited vulnerability prioritization.
- [[Linux-Privilege-Model]] and [[Windows-Security-Token-Model]] — privilege internals.
- [[Findings-Structure]] — professional finding format.
- [[Full-Network-Pentest-Scenario]] — integrated assessment example.

---

## Prerequisite Modules

- `01-Networking-Fundamentals/` — DNS, TCP, UDP, HTTP, TLS.
- `02-System-Security/` — hardening and vulnerability management.
- `03-Network-Security/` — attacks and defenses.
- `04-Cryptography/` — certificates and cryptographic primitives.
- `05-Linux-and-Ethical-Hacking-Tools/` — tool mechanics.
- `06-Operating-System-Security/` — access control and process internals.
- `07-Web-Security/` — web and API vulnerabilities.

---

## Practical Lab Requirements

Use OWASP Juice Shop, OWASP WebGoat, DVWA, Metasploitable, VulnHub, PortSwigger Web Security Academy, or local Linux and Windows VMs. Verify current availability, licensing, and account requirements before use. Isolate lab networks and take snapshots before every test. Record all work in an activity log.

---

## Progress

See [[PROGRESS]] for the current status of all 331 notes. See [[ISSUES]] for unresolved technical questions and items needing manual review.
