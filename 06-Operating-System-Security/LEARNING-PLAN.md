---
title: Operating System Security Learning Plan
aliases:
  - OS Security Roadmap
tags:
  - operating-system-security
  - learning-plan
  - index
type: index
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Operating System Security Learning Plan

This is the roadmap for `06-Operating-System-Security/`. It defines objectives, prerequisites, the complete hierarchy, dependencies, labs, cross-links, completion criteria and the final assessment. Read it before other notes in this domain.

> [!info]+ Series goal
>
> Build a detailed OS security knowledge base that explains how operating systems protect themselves: access checks, boot trust, kernel mechanisms, memory protection, process isolation, Windows architecture, and the practical commands and scripts used to inspect and harden them.

> [!warning]+ Lab boundary
>
> All practical work uses virtual machines, snapshots, containers, or isolated environments. Never run destructive experiments on the host operating system.

---

## 1. Learning Objectives

1. Explain access-control models and how Linux and Windows perform access checks internally.
4. Explain the boot chain, UEFI, Secure Boot, TPM, measured boot, and boot integrity.
3. Explain Linux kernel security mechanisms: LSM, capabilities, namespaces, cgroups, seccomp, audit, and networking controls.
4. Explain memory layout, page tables, and hardware and software memory protections.
5. Explain process lifecycle, credentials, isolation, injection concepts, and defensive monitoring.
6. Explain Windows NT architecture, authentication, tokens, integrity levels, and hardening.
7. Write Bash, Python, C, and PowerShell examples for security inspection.
8. Perform labs safely in isolated environments and document findings.

---

## 2. Prerequisites

- Computer architecture basics: CPU, memory, processes, files.
- Basic programming in C or Python.
- Linux command-line familiarity helps; Windows internals are taught from first principles.

---

## 3. Complete Topic Hierarchy

| Chapter | Directory | Notes |
|---|---|---:|
| 1 | `Access-Control/` | 52 |
| 2 | `Boot-Security/` | 42 |
| 3 | `Linux-Security/` | 47 |
| 4 | `Memory-Protection/` | 49 |
| 5 | `Process-Security/` | 42 |
| 6 | `Windows-Security/` | 53 |
| 7 | `Practical-Labs/` | 59 |

Total planned notes: **344** plus this plan, `PROGRESS.md`, `ISSUES.md` and `README.md`. The per-chapter counts in `PROGRESS.md` are authoritative; early headline estimates were revised while expanding the exact inventory.

### Chapter 1 — Access Control

Fundamentals: Access-Control-Fundamentals, Subjects-and-Objects, Permissions-and-Policies, Identification-and-Authentication, Authorization, Accounting-and-Auditing, Access-Control-Matrix, Reference-Monitor.

Models: DAC, MAC, RBAC, ABAC, Rule-Based-Access-Control, Capability-Based-Access-Control, Least-Privilege, Separation-of-Duties, Default-Deny, Complete-Mediation.

Linux: Linux-Users-and-Groups, Linux-UID-and-GID, etc-passwd, etc-shadow, etc-group, Linux-File-Permissions, SUID, SGID, Sticky-Bit, POSIX-ACLs, Linux-Capabilities, Sudo-Architecture, PAM-Architecture, Process-Credentials-Linux.

Windows: Windows-SIDs, Windows-Access-Tokens, Security-Descriptors, DACL-and-ACE, SACL-and-Auditing, NTFS-Permissions, Permission-Inheritance, UAC, Windows-Privileges, User-Rights-Assignment, Windows-Integrity-Levels, Windows-Mandatory-Integrity-Control.

Advanced: SELinux-Architecture, SELinux-Policy, AppArmor-Architecture, AppArmor-Profiles, Application-Sandboxing, Privilege-Escalation-AC, Access-Control-Auditing, Access-Control-Comparison.

### Chapter 2 — Boot Security

Computer-Startup-Process, CPU-Reset-State, POST, BIOS, UEFI, MBR, GPT, EFI-System-Partition, Boot-Managers, Bootloaders, Linux-Boot-Process, Windows-Boot-Process, Kernel-Loading, Initramfs, UEFI-Variables, Firmware-Security, Secure-Boot-Architecture, Root-of-Trust, Chain-of-Trust, UEFI-Secure-Boot-Keys, PK-KEK-db-dbx, Signature-Verification, Linux-Secure-Boot, Windows-Secure-Boot, Measured-Boot, Trusted-Boot, TPM-2.0, TPM-Architecture, Platform-Configuration-Registers, TPM-Measurements, TPM-Attestation, BitLocker-Integration, Bootkits, Rootkits-Boot, Firmware-Persistence, Bootloader-Tampering, Evil-Maid-Attack, Firmware-Integrity-Monitoring, Boot-Log-Analysis, Secure-Boot-Troubleshooting, Boot-Security-Comparison, Boot-Hardening.

### Chapter 3 — Linux Security

Linux-Security-Architecture-OS, Kernel-Mode-and-User-Mode-OS, System-Calls-OS, LSM, Kernel-Security-Hooks, Process-Credentials-Linux-OS, Linux-Capabilities-OS, PAM-Authentication-OS, Linux-Password-Storage, SSH-Security-OS, Sudo-Architecture-OS, Privilege-Dropping, SELinux-Architecture-OS, SELinux-Policy-OS, AppArmor-Architecture-OS, AppArmor-Profiles-OS, Netfilter-OS, nftables-OS, iptables-OS, UFW, Firewalld, Linux-Audit-Subsystem, auditd-OS, Journald, Syslog-Linux, File-Integrity-Monitoring-OS, Kernel-Hardening-OS, Linux-Namespaces-OS, Cgroups-OS, Seccomp-OS, Service-Hardening-OS, Disk-Encryption-OS, Security-Updates-Linux, CIS-Benchmarks-Linux, Lynis, OpenSCAP, Linux-Security-Audit-Script, Linux-Authentication-Log-Analysis, Linux-Process-Inventory-Script, Linux-Security-Configuration-Audit, Linux-Capability-Audit-Script, Linux-Permission-Audit-Script, Linux-User-Group-Inspection, Linux-Security-Monitoring, Kernel-Hardening-Sysctl, Linux-Security-Limitations, Linux-Security-Comparison.

### Chapter 4 — Memory Protection

Physical-Memory, Virtual-Memory-OS, Process-Address-Space, Memory-Segments, Page-Tables, Paging-and-Memory-Mapping, MMU, User-and-Supervisor-Permissions, NX-Bit, DEP-Windows, ASLR-OS, KASLR, Stack-Canaries, Guard-Pages, W-X, CFI, Shadow-Stacks, Intel-CET, ARM-Pointer-Authentication, Memory-Protection-Comparison, Buffer-Overflow, Stack-Corruption, Heap-Corruption, Use-After-Free, Double-Free, Out-of-Bounds-Access, Integer-Overflow, Format-String-Vulnerability, ROP-Concepts, Memory-Disclosure, Memory-Corruption-Root-Causes, Memory-Corruption-Detection, Memory-Corruption-Mitigation, AddressSanitizer, UndefinedBehaviorSanitizer, Valgrind, GDB-Basics, proc-Memory-Inspection, Windows-Memory-Protection, C-Memory-Layout-Demo, C-Safe-Buffer-Example, Python-Memory-Inspection, Memory-Mapping-Inspection, ASLR-Verification, Stack-Heap-Demonstration, Secure-C-Compilation, Memory-Protection-Limitations, Memory-Protection-Research, Memory-Protection-Summary.

### Chapter 5 — Process Security

Process-and-Thread-Fundamentals-OS, Process-States-and-Lifecycle-OS, Process-Creation-OS, Fork-and-Exec-OS, Context-Switching, Scheduling-OS, Process-Identifiers, Parent-and-Child-Processes, Signals-OS, IPC-OS, Process-Credentials-Process, Windows-Access-Tokens-Process, Process-Permissions, Process-Isolation, Linux-Namespaces-Process, Cgroups-Process, Seccomp-Process, Windows-Job-Objects, Protected-Processes, Process-Injection-Concepts, DLL-Injection-Concepts, Process-Hollowing-Concepts, Process-Masquerading, Privilege-Escalation-Process, Race-Conditions, Suspicious-Process-Behavior, Linux-proc-Process, ps-top-htop-lsof, strace, Sysmon-Process, Windows-Event-Logs-Process, Process-Monitor, EDR-Telemetry, Process-Tree-Analysis, Process-Inventory-Python, Process-Tree-Python, Suspicious-Process-Python, Windows-Process-PowerShell, Process-Monitoring-Architecture, Process-Security-Limitations, Process-Security-Comparison, Process-Security-Summary.

### Chapter 6 — Windows Security

Windows-NT-Architecture, Kernel-Mode-and-User-Mode-Windows, Executive-Subsystem, Object-Manager, Security-Reference-Monitor, I/O-Manager, Memory-Manager-Windows, Process-Manager-Windows, Windows-System-Calls, Native-API-and-Win32, Windows-Authentication-Architecture, Winlogon, LSASS, SAM-Database, Kerberos-Windows, NTLM, Windows-Access-Tokens-Sec, Windows-SIDs-Sec, Windows-Security-Descriptors, DACL-and-ACE-Windows, SACL-Windows, UAC-Windows, Windows-Integrity-Levels-Sec, NTFS-Permissions-Windows, Group-Policy-Security, Security-Baselines-Windows, Windows-Defender-Architecture-OS, Attack-Surface-Reduction, Windows-Firewall-OS, Exploit-Protection, Credential-Guard, Secure-Boot-Windows-OS, Trusted-Boot-Windows, BitLocker-OS, TPM-Integration-Windows, DEP-ASLR-Windows, Control-Flow-Guard, Driver-Signing, Windows-Event-Logs-OS, Sysmon-OS, PowerShell-Logging, Windows-Security-Auditing, Windows-Hardening, Windows-Process-Inventory-PS, Windows-Permission-Audit-PS, Windows-Event-Log-Analysis-PS, Windows-Security-Config-Audit-PS, Windows-Authentication-Flow, Windows-Access-Check-Flow, Windows-Security-Monitoring, Windows-Security-Limitations, Windows-Security-Comparison, Windows-Security-Summary.

### Chapter 7 — Practical Labs

`Practical-Labs/Access-Control/` (10): Linux-Users-and-Groups-Lab, Linux-Permissions-Lab, SUID-SGID-Analysis-Lab, ACL-Configuration-Lab, Linux-Capabilities-Lab, Sudo-Auditing-Lab, Windows-NTFS-Permissions-Lab, Windows-Access-Token-Lab, SELinux-Policy-Lab, AppArmor-Profile-Lab.

`Practical-Labs/Boot-Security/` (6): BIOS-UEFI-Inspection-Lab, Secure-Boot-Verification-Lab, Linux-Boot-Integrity-Lab, TPM-Status-Lab, BitLocker-Inspection-Lab, Boot-Log-Analysis-Lab.

`Practical-Labs/Linux-Security/` (9): Linux-Hardening-Lab, SSH-Hardening-Lab, Firewall-Configuration-Lab, SELinux-Troubleshooting-Lab, AppArmor-Configuration-Lab, Audit-Rules-Lab, Suspicious-Login-Analysis-Lab, File-Integrity-Lab, Lynis-Audit-Lab.

`Practical-Labs/Memory-Protection/` (7): Memory-Layout-Lab, Stack-Heap-Demo-Lab, ASLR-Verification-Lab, Buffer-Boundary-Error-Lab, Secure-C-Compilation-Lab, AddressSanitizer-Lab, Memory-Mapping-Lab.

`Practical-Labs/Process-Security/` (8): Process-Tree-Lab, Process-Permission-Lab, Linux-Process-Monitoring-Lab, Namespace-Isolation-Lab, Seccomp-Lab, Suspicious-Process-Lab, Sysmon-Process-Lab, PowerShell-Process-Lab.

`Practical-Labs/Windows-Security/` (9): Defender-Configuration-Lab, Windows-Firewall-Lab, Event-Log-Analysis-Lab, Sysmon-Configuration-Lab, UAC-Behavior-Lab, NTFS-Permission-Lab, BitLocker-Lab, Security-Baseline-Lab, PowerShell-Security-Lab.

`Practical-Labs/Security-Auditing/` (5): Linux-Security-Audit-Lab, Windows-Security-Audit-Lab, Access-Control-Audit-Lab, Memory-Protection-Audit-Lab, Process-Security-Audit-Lab.

`Practical-Labs/Troubleshooting/` (5): Boot-Failure-Troubleshooting, Permission-Failure-Troubleshooting, Authentication-Failure-Troubleshooting, Memory-Error-Troubleshooting, Process-Failure-Troubleshooting.

---

## 4. Module Descriptions

- Access Control: subjects, objects, models, Linux and Windows permission internals.
- Boot Security: firmware, boot chain, Secure Boot, TPM, measured boot, boot defences.
- Linux Security: kernel mechanisms, LSM, namespaces, firewall, audit and hardening.
- Memory Protection: virtual memory, page tables, NX, ASLR, canaries, CFI and memory errors.
- Process Security: lifecycle, credentials, isolation, injection concepts and monitoring.
- Windows Security: NT architecture, authentication, tokens, integrity, Defender and hardening.
- Practical Labs: 59 labs in eight categories.

---

## 5. Topic Dependencies

```mermaid
flowchart TD
    A["Access Control"] --> B["Boot Security"]
    A --> C["Linux Security"]
    A --> D["Process Security"]
    B --> C
    C --> E["Memory Protection"]
    D --> E
    A --> F["Windows Security"]
    B --> F
    C --> G["Practical Labs"]
    E --> G
    F --> G
```

```mermaid
flowchart TD
    M["Memory model"] --> MP["Memory protections"]
    P["Process model"] --> PS["Process isolation"]
    MP --> PS
    AC["Access checks"] --> PS
    K["Kernel mode"] --> AC
    K --> MP
    FW["Firmware root of trust"] --> K
```

---

## 6. Recommended Learning Sequence

Access Control → Boot Security → Linux Security → Memory Protection → Process Security → Windows Security → Practical Labs. Read labs after the matching theory chapter.

---

## 7. Required Tools and Environments

Ubuntu 24.04 VM, Windows 11 or Server 2022 evaluation VM, GCC/Clang, Python 3.11+, PowerShell 7, Bash, man-pages, `auditd`, `systemd`, `getcap`, `nft`, `bpftrace` where available, Sysmon, Windows Event Viewer, and a hypervisor with snapshot support.

---

## 8. Practical Lab Requirements

All labs use isolated VMs or containers, private address ranges, generated test data, and snapshots. Every lab contains the 18 required sections and includes cleanup and safety requirements. No destructive experiments on the host.

---

## 9. Cross-Module Links

Use path text for other domains: `01-Networking-Fundamentals/`, `02-System-Security/`, `03-Network-Security/`, `04-Cryptography/`, `05-Linux-and-Ethical-Hacking-Tools/`, `07-Web-Security/`, `08-Penetration-Testing/`, `09-Digital-Forensics/`, `10-Malware-Analysis/`, `11-Identity-and-Access-Management/`, `12-Security-Standards-and-Frameworks/`.

---

## 10. Completion Criteria

- [x] All 344 notes exist with non-empty content.
- [x] Each note has frontmatter, key-idea callout and References with access date.
- [x] All labs have the 18 required sections in order.
- [x] Mermaid diagrams use valid node IDs and contain no semicolons.
- [x] Internal links resolve to notes in this plan.
- [x] Code has language identifiers and is explained.
- [x] ISSUES.md records all unresolved items.
- [x] Local validation is recorded.

---

## 11. Final Assessment

1. Explain and diagram an access check on Linux and Windows.
2. Verify Secure Boot state and explain the chain of trust.
3. Audit a Linux host with shell scripts and explain findings.
4. Explain memory protection mechanisms with address-space diagrams.
5. Analyse a process tree and identify suspicious behaviour.
6. Inspect Windows authentication and event logs with PowerShell.
7. Complete selected labs and document evidence.

---

## References

- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/) — Linux Kernel Organization. Accessed 2026-11-25.
- [Microsoft Learn: Windows security](https://learn.microsoft.com/en-us/windows/security/) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — CIS. Accessed 2026-11-25.
- [UEFI Specifications](https://uefi.org/specifications) — UEFI Forum. Accessed 2026-11-25.
