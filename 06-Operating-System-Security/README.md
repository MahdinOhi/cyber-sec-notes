---
title: Operating System Security
aliases:
  - OS Security Domain
tags:
  - operating-system-security
  - index
type: index
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Operating System Security

A detailed technical knowledge base about how operating systems protect themselves: access checks, boot trust, kernel mechanisms, memory protection, process isolation, Windows security, and practical auditing.

> [!info]+ Start here
>
> Read [[LEARNING-PLAN]] for the roadmap and [[PROGRESS]] for live status. Begin with [[Access-Control-Fundamentals]] and [[Computer-Startup-Process]].

> [!warning]+ Lab boundary
>
> All labs use virtual machines, snapshots, containers, or isolated environments. Never run destructive experiments on the host operating system.

---

## Chapters

| Chapter | Directory | Focus |
|---|---|---|
| 1 | `Access-Control/` | Subjects, objects, models, Linux and Windows access checks |
| 2 | `Boot-Security/` | Firmware, UEFI, Secure Boot, TPM, measured boot |
| 3 | `Linux-Security/` | Kernel mechanisms, LSM, namespaces, firewall, audit |
| 4 | `Memory-Protection/` | Virtual memory, NX, ASLR, canaries, CFI, memory errors |
| 5 | `Process-Security/` | Process lifecycle, credentials, isolation, monitoring |
| 6 | `Windows-Security/` | NT architecture, authentication, Defender, hardening |
| 7 | `Practical-Labs/` | 59 labs in eight categories |

## Project records

- [[LEARNING-PLAN]] — objectives, hierarchy, dependencies, labs, completion criteria.
- [[PROGRESS]] — live status of all 344 planned notes.
- [[ISSUES]] — technical issues and unresolved work.

## Cross-domain connections

Related domains: `01-Networking-Fundamentals/`, `02-System-Security/`, `03-Network-Security/`, `04-Cryptography/`, `05-Linux-and-Ethical-Hacking-Tools/`, `07-Web-Security/`, `08-Penetration-Testing/`, `09-Digital-Forensics/`, `10-Malware-Analysis/`, `11-Identity-and-Access-Management/`, `12-Security-Standards-and-Frameworks/`.

## References

- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Windows security](https://learn.microsoft.com/en-us/windows/security/) — Microsoft. Accessed 2026-11-25.
