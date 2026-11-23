---
title: Introduction to System Hardening
aliases:
  - Host Hardening
  - System Hardening Overview
  - Hardening Fundamentals
tags:
  - system-security
  - hardening
  - defense-in-depth
  - attack-surface
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Introduction to System Hardening

> [!info]+ Key idea
>
> System hardening is the discipline of reducing a computer's attack surface by removing unnecessary capability, restricting what remains, and proving the result. It is not a single setting or tool; it is a repeatable programme that turns a general-purpose default installation into a system with a known, defensible security state.

## What system hardening actually means

When an operating system is installed with its default settings, it is built to be convenient and compatible. It comes with services ready to accept connections, user accounts that can do many things, permissive file defaults, and a boot process that trusts whatever is on disk. That is useful for getting a machine working quickly, but it gives an attacker a great deal to work with. A service nobody uses is still a service an attacker can exploit. An account with more privilege than needed is an account an attacker wants to steal.

System hardening is the process of deliberately changing that default state so the system does only what it is supposed to do, and does it with the least privilege necessary. The formal definition used in this series is:

> Hardening is the application of a set of measures, called controls, that reduce the number of ways a system can be attacked (its attack surface) and limit the damage if an attack succeeds.

The word control is used here in the same sense as in [[Security-Controls]] from Module 1: something that prevents, detects, or corrects a security problem. A hardening control can be a service that is turned off, a permission that is tightened, a firewall rule that blocks a port, or a boot setting that refuses an unsigned bootloader.

> [!note]+ Hardening sits between design and operations
>
> Hardening is not the same as writing secure software (Module 7) and not the same as detecting intrusions (Module 6). It is the middle layer: taking a system that already exists and making its configuration as safe as the software allows. Module 3, Secure Configuration, shows how to write and audit the actual configuration files. This module explains which hardening decisions to make and why.

## Why hardening exists: a short background

Early multi-user systems were developed for research environments where users were trusted. Defaults were permissive because the main goal was sharing resources. As networks grew, two things changed. First, systems became reachable by people who were not their administrators, so remote services such as remote shell and file sharing became attack paths. Second, software defects became a business risk, and an exposed service with a defect became a way into an organisation.

The industry response developed in stages:

- In the 1990s, administrators maintained handwritten checklists: remove unused accounts, stop unused services, set a root password. These were the first hardening guides.
- In the 2000s, standards bodies published formal configuration recommendations. The Center for Internet Security (CIS) Benchmarks and the US Defense Information Systems Agency Security Technical Implementation Guides (DISA STIGs) gave organisations numbered, auditable settings.
- In the 2010s, automation became normal. Configuration management tools could apply the same hardened state to thousands of hosts and report drift.
- Today, hardening is expected to be continuous and evidence-based. A hardened system is one whose state can be measured, compared with a baseline, and reported at any time.

The NIST Cybersecurity Framework 2.0 places configuration and identity management inside its Protect function, and NIST SP 800-53 Rev. 5 contains entire control families for configuration management (CM), access control (AC), and system and information integrity (SI). Hardening is the practical work that satisfies many of those controls.

## The objectives hardening serves

Hardening contributes to all six security objectives introduced in Module 1, but in different ways:

- Confidentiality is served by file and directory permissions, disk encryption, and removing remote access paths that bypass authentication.
- Integrity is served by Secure Boot, measured boot, audit logging, and restricting who can change configuration.
- Availability is served by removing unstable or unnecessary services, by resource limits on processes, and by backups that support recovery.
- Authenticity is served by key-based SSH authentication, multi-factor remote access, and disabling default or shared accounts.
- Accountability is served by individual accounts instead of shared ones and by logging that records who did what.
- Non-repudiation is supported when accounts are individual and logs are protected from alteration and forwarded off-host.

Notice that hardening rarely achieves an objective alone. It works as part of a system of controls, which is why [[Defense-in-Depth]] is one of its guiding ideas.

## The principles behind every hardening decision

Four principles from Module 1 do most of the work in this module.

The principle of least privilege, explained fully in [[Principle-of-Least-Privilege]], says that a user, process, or service should have only the permissions it needs to do its job. In practice this means a backup job gets its own service account that can read only the directories it archives, rather than running as root or as a domain administrator.

Attack surface reduction, introduced in [[Attack-Surface]], says that every running service, open port, installed package, and privileged account is a possible entry point. If a capability is not needed, removing it is safer than defending it.

Defense in depth, from [[Defense-in-Depth]], says that controls should be layered so that failure of one does not mean total compromise. A public web service is protected by a firewall, a restricted service account, file permissions, logging, and a host intrusion detection capability at the same time.

Fail-safe defaults, from [[Fail-Safe-Defaults]], say that the default decision should be to deny. A firewall that starts with "block everything, then allow specific traffic" fails closed; one that starts with "allow everything, then block known bad traffic" fails open.

Complete mediation, from [[Complete-Mediation]], says every access must be checked, not just the first one. This is why permissions are enforced on every file operation and why a firewall inspects every packet, not just the first packet of a connection.

## Control placement: where hardening controls live

A useful mental model is to picture a system as layers, from the hardware at the bottom to the data at the top. Each layer has controls that belong to it, and a weakness lower down undermines everything above.

```mermaid
flowchart TD
    subgraph HW["Hardware and firmware"]
        F["UEFI settings, firmware passwords, Secure Boot keys"]
    end
    subgraph OS["Operating system"]
        B["Boot chain integrity, disk encryption, kernel settings"]
        P["Processes and daemons with dropped privileges"]
        U["Users, groups, sudo / UAC, Polkit"]
        FS["File and directory permissions, ACLs"]
    end
    subgraph NET["Network"]
        FW["Host firewall: ufw, nftables, Defender Firewall"]
        SVC["Network services bound to required addresses only"]
        RA["Remote access: VPN, SSH gateways, MFA"]
    end
    subgraph OBS["Observation and recovery"]
        L["Logging, auditd, audit policy, time sync"]
        BK["Backups and tested restores"]
    end
    D["Application data"]
    F --> B --> P --> U --> FS --> SVC --> FW --> RA --> D
    L -. records .-> OS
    L -. records .-> NET
    BK -. recovers .-> D
```

The arrows show the path an attacker would have to travel to reach data, and the dotted lines show controls that observe or recover from that path. Firmware controls matter because malware that loads before the operating system can disable the operating system's own defences. Disk encryption protects data at rest if the machine is stolen. Process and account controls limit what a compromised application can do. Network controls decide what can reach the machine at all. Logging and backups do not stop an attack at that moment, but they make detection, investigation, and recovery possible.

Two practical consequences follow from this picture. First, controls are not interchangeable: a strong firewall does not compensate for a world-writable configuration directory. Second, controls at lower layers are harder to change later, which is why firmware and boot settings are decided early in a build.

## The two platform families

This module treats Linux and Windows side by side because most estates contain both. The mechanisms differ but the decisions are often the same.

| Hardening decision | Linux mechanisms | Windows mechanisms |
|---|---|---|
| Reduce services | `systemctl`, `systemd` units, package removal | Services console, `Get-Service`, `sc.exe` |
| Restrict privilege | `sudo`, `visudo`, Polkit, capability dropping | User Account Control, Local Security Policy, Group Policy |
| Control files | `chmod`, `chown`, `umask`, `setfacl` | NTFS permissions, `icacls`, inherited ACLs |
| Filter network traffic | `ufw`, `nftables`, `iptables` | Windows Defender Firewall, `New-NetFirewallRule` |
| Secure remote access | OpenSSH, key authentication, `sshd_config` | VPN, Remote Desktop with MFA, jump hosts |
| Record events | `journald`, `rsyslog`, `auditd` | Event Viewer, audit policy, `Get-WinEvent` |
| Protect boot | UEFI Secure Boot, `mokutil`, TPM | UEFI Secure Boot, `Confirm-SecureBootUEFI`, BitLocker |
| Protect data at rest | LUKS / dm-crypt, `cryptsetup` | BitLocker, recovery keys |
| Enforce baseline at scale | Ansible, Puppet, audit scripts | Group Policy, PowerShell Desired State Configuration |

Windows ships a set of built-in protective components that a hardening programme should account for rather than ignore. The Windows Security app is the user-facing dashboard for device security; Microsoft Defender Antivirus provides real-time anti-malware protection; Windows Defender Firewall filters network traffic; SmartScreen and reputation checks add cloud verdicts; and Windows Defender Application Control (WDAC) can restrict which binaries are allowed to run. These are introduced here and used where relevant in later notes; Module 6, Endpoint Security, covers their detection behaviour in depth.

## What hardening does not do

It is worth being precise about boundaries, because misunderstanding them causes bad security decisions.

- Hardening does not fix software defects. Turning off an unused service removes one exposure; a service that must remain needs patches, which is the subject of [[Patch-Lifecycle]] in Module 4.
- Hardening is not the same as secure configuration authoring. This module explains which settings to choose; Module 3, [[Security-Configuration-Baselines]] and [[SSH-Configuration]], explain how to write and audit the files.
- Hardening is not a substitute for detection. A hardened host can still be compromised through a vulnerability in a required service; that is why [[Introduction-to-Endpoint-Security]] exists.
- Hardening cannot fix a bad design. If an application requires a database password to be readable by every user, no permission setting will make that safe.

## Threats hardening is designed to reduce

Thinking in terms of attacker goals makes the value of each control clearer:

- An attacker who finds an exposed, unpatched service on a forgotten port wants remote code execution. Service removal and firewall rules remove that path.
- An attacker who phishes a user wants that user's privileges. Least privilege and User Account Control limit what the stolen account can change.
- An attacker with brief physical access wants the data on the disk. Disk encryption and firmware passwords address this.
- An attacker who gains a foothold wants to stay hidden and move laterally. Restricted accounts, logging, and network segmentation make both harder.
- An attacker who alters configuration wants the change to survive a reboot. File permissions, audit rules, and configuration drift detection make the change visible.

Each of these is a scenario in the threat-model sense of [[Threat-Modeling-Fundamentals]]: an asset, an adversary, a capability, and a control.

## The trade-off: security, usability, and functionality

Every hardening decision is a negotiation between three goals. Removing a service improves security but may break a workflow that depended on it. Forcing multi-factor authentication on every remote login improves authenticity but adds friction. Blocking all outbound traffic is excellent containment but usually breaks software updates and DNS.

> [!warning]+ Hardening can break systems
>
> A hardening change that stops a required service, blocks a needed port, or locks out an administrator is a self-inflicted outage. Before any change in this module: take a snapshot or backup, confirm you have a working out-of-band or console path, keep a tested rollback, and apply changes first in an isolated lab on a network such as `192.168.56.0/24`. Never experiment on a production host.

The professional way to manage the trade-off is to document the decision: what was changed, what it protects against, what it might break, who approved it, and how it will be rolled back. That record becomes part of the exception and change-management process described in [[Hardening-Methodology]].

> [!tip]+ Prefer reversible controls first
>
> Start with changes that are easy to undo and easy to verify: disabling a service, adding a firewall rule, tightening a file permission. Save irreversible or high-risk choices, such as disk encryption with no recovery key, firmware passwords, and SSH settings that could lock out your own session, for a later phase with a tested recovery path.

## Where this module fits in the series

The notes in Module 2 follow the control placement picture above in a practical order:

- [[Hardening-Methodology]] gives the repeatable nine-phase workflow used by every later note.
- [[Secure-System-Baselines]] and [[CIS-Benchmarks]] define what "hardened" means for a given platform.
- [[Attack-Surface-Reduction]], [[Unnecessary-Services]], [[Service-Management]], and [[Process-and-Daemon-Security]] remove and constrain what runs.
- [[User-Account-Hardening]], [[Privilege-Reduction]], [[File-Permission-Hardening]], and [[Directory-Permission-Hardening]] constrain who can do what.
- [[Network-Service-Hardening]], [[Firewall-Configuration]], [[SSH-Hardening]], and [[Remote-Access-Security]] control network exposure.
- [[Logging-and-Auditing]] and [[Time-Synchronization]] provide evidence.
- [[Secure-Boot-Fundamentals]], [[BIOS-and-UEFI-Security]], [[Disk-Encryption]], and [[Backup-Security]] protect the lower layers and support recovery.
- [[Configuration-Drift]], [[Security-Baseline-Validation]], and [[System-Hardening-Automation]] keep the state correct over time.

Module 8, Practical Labs, provides the hands-on procedures that exercise these ideas in isolated virtual machines.

## Summary

System hardening turns a permissive default installation into a system with a known, defensible state. It applies least privilege, attack surface reduction, defense in depth, fail-safe defaults, and complete mediation across every layer from firmware to data. It is a continuous, evidence-based programme rather than a one-time checklist, and every change must be planned, tested, verified, and reversible. Later notes in this module implement that programme for Linux and Windows; Module 3 handles the configuration-file detail, and Modules 4 and 6 handle patching and detection.

## References

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology, 2024. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-123: Guide to General Server Security](https://doi.org/10.6028/NIST.SP.800-123) — NIST, 2008. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [Security Principles (System Security Fundamentals)](https://learn.microsoft.com/en-us/security/engineering/security-principles) — Microsoft Learn, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
