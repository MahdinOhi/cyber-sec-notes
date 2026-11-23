---
title: Operating System Configuration
aliases:
  - OS Security Configuration
  - Host Configuration Policy
tags:
  - system-security
  - secure-configuration
  - operating-systems
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Operating System Configuration

> [!info]+ Key idea
>
> Operating system configuration is the layer of secure settings that applies to the host itself, below applications: accounts, authentication, filesystem, services, network stack, logging, and kernel or registry parameters. Linux expresses these mostly as text files under `/etc`; Windows expresses them as policy objects and registry values. This note is the map; the two notes that follow give the detail.

## Scope of this note

This note assumes a lab host, either Ubuntu 24.04 LTS or Windows Server 2022, and gives the conceptual structure that [[Linux-Security-Configuration]] and [[Windows-Security-Configuration]] implement. Software versions differ, so confirm the exact version before copying any value.

> [!warning]+ Check the version before copying any directive
>
> Confirm the installed version with `cat /etc/os-release`, `ssh -V`, `nginx -v`, `psql --version`, or the Windows build number. A directive that exists in one release may be renamed, removed, or given a different default in another. Never copy a configuration block without checking the version and testing it in a lab.

The operating system is the trust base for everything above it. If the host allows any local user to load a kernel module, disable the firewall, or read another user's files, then application-level controls can be bypassed. OS configuration is therefore the foundation of host security.

> [!note+] Cross-platform vocabulary
>
> The same idea has different names. Linux uses files such as `/etc/login.defs`, PAM stacks, and `sysctl`; Windows uses Local Security Policy, Group Policy Objects, and registry keys. The concepts of authentication, least privilege, and audit exist in both. This note groups settings by function rather than by platform so the parallel is clear.

## Configuration domains

Operating system configuration divides into eight domains. Each maps to later notes in this module.

1. Accounts and groups: who exists on the system and what they belong to. See [[User-and-Group-Configuration]].
2. Authentication and passwords: how identity is proven and how credentials are managed. See [[Authentication-Configuration]], [[Password-Policies]], and [[Account-Lockout-Policies]].
3. Filesystem and storage: permissions, mount options, and mandatory access control. See [[File-System-Security]].
4. Services and daemons: what runs automatically and with what privileges. See [[Service-Configuration]].
5. Network stack and firewall: how the host communicates and what it accepts. See [[Network-Configuration]] and [[Firewall-Rules]].
6. Name resolution: how the host finds other machines. See [[DNS-Configuration-Security]].
7. Logging and audit: what is recorded and where. See [[Configuration-Auditing]] and, in Module 2, `Logging-and-Auditing`.
8. Policy enforcement and registry: the central stores that hold many of the above. See [[Registry-Security]].

The diagram shows how these domains relate to the two configuration stores and to the services that consume them.

```mermaid
flowchart TD
    subgraph Stores
        E["Linux /etc files and sysctl"]
        R["Windows registry and policy objects"]
    end
    subgraph Domains
        U["Accounts and groups"]
        A["Authentication and passwords"]
        F["Filesystem and storage"]
        S["Services"]
        N["Network and firewall"]
        L["Logging and audit"]
    end
    E --> U
    E --> A
    E --> F
    E --> S
    E --> N
    E --> L
    R --> U
    R --> A
    R --> S
    R --> N
    R --> L
    U --> P["Effective host security posture"]
    A --> P
    F --> P
    S --> P
    N --> P
    L --> P
```

The diagram's key point is fan-in: many stores feed many domains, and all domains contribute to one posture. A mistake in any domain weakens the whole host, which is why baselines cover all of them.

## Required privileges and change safety

Most OS security settings require elevated rights: `root` or `sudo` on Linux, and an administrator token on Windows. These rights should be used for the smallest possible command.

Before any change, take the following steps.

1. Record the current value with a read command.
2. Back up the file or export the policy.
3. Test syntax where a test mode exists.
4. Apply the change with the least disruptive method, such as reload instead of restart.
5. Verify the effective value and a functional behavior.
6. Record the change in version control or the configuration record.

> [!warning]+ Reversibility
>
> Some changes can deny access. Authentication, firewall, and service changes are the riskiest. Keep an existing administrative session open, and have a console or out-of-band path available on important hosts. On a VM, a snapshot is the simplest rollback.

## Before and after: a host-level posture check

INSECURE example, a fresh host where core protections are left off:

```bash
# Observation commands on Ubuntu 24.04 (no changes made)
sudo sysctl net.ipv4.ip_forward          # may be 1 on a default host
sudo sysctl kernel.randomize_va_space    # verify value
sudo sshd -T | grep -i permitrootlogin   # may show yes
```

SECURE replacement, setting key host values explicitly:

```bash
# /etc/sysctl.d/99-lab-security.conf
net.ipv4.ip_forward = 0
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.all.rp_filter = 1
net.ipv4.tcp_syncookies = 1
kernel.randomize_va_space = 2
fs.protected_hardlinks = 1
fs.protected_symlinks = 1
```

Apply and verify:

```bash
sudo sysctl --system
sudo sysctl net.ipv4.ip_forward kernel.randomize_va_space
```

What changed and why:

- `net.ipv4.ip_forward = 0` stops the host from routing packets between interfaces, which is what a dedicated host should do unless it is intentionally a router.
- Disabled ICMP redirects and source routing prevent an attacker from manipulating the host's routing decisions.
- `rp_filter` enables reverse-path filtering, dropping packets whose source address is not reachable on the interface they arrived on.
- `tcp_syncookies` helps resist SYN flood denial of service.
- `kernel.randomize_va_space = 2` enables full address space layout randomization, making memory corruption exploits harder.
- `fs.protected_hardlinks` and `fs.protected_symlinks` block common symlink and hardlink attacks in world-writable directories.
- Persistence is achieved by placing values in `/etc/sysctl.d/`; the exact file name should sort late so it wins.

Expected result: `sysctl --system` applies the values without error, and the two read commands return `0` and `2`. Common error: editing `/etc/sysctl.conf` while a later file in `/etc/sysctl.d/` overrides it. Always check effective values with `sysctl`, not just the file.

## Platform comparison at a glance

| Function | Linux location | Windows location |
|---|---|---|
| Password and lockout policy | `/etc/login.defs`, PAM, `faillock` | Local Security Policy, Account Policies |
| User rights | sudoers, file permissions, capabilities | User Rights Assignment, group membership |
| Audit settings | `auditd` rules, `journald` | Advanced Audit Policy, Event Logs |
| Network settings | `sysctl`, `/etc/netplan` | Network profiles, registry, PowerShell cmdlets |
| Firewall | `nftables` or `ufw` | Defender Firewall with Advanced Security |
| Service config | systemd units | Services snap-in, registry, PowerShell |
| Mandatory access control | SELinux or AppArmor | Mandatory Integrity Control, AppLocker/WDAC |

This table is a map only. Do not use it as a configuration reference; each cell expands into a full note.

## Configuration validation and drift

A host is compliant when its effective settings match the approved baseline. Verification uses read commands rather than file inspection alone, because the effective value can be overridden. Examples include `sshd -T` for SSH, `sysctl` for kernel parameters, `getfacl` for filesystem permissions, `systemctl show` for services, and `secedit /export` or PowerShell for Windows policy.

Drift is detected by running those checks repeatedly and comparing results. [[Configuration-Management]] shows the correction loop; [[Configuration-Auditing]] covers the tools that automate the checks.

## Summary

Operating system configuration is the host-level layer covering accounts, authentication, filesystem, services, network, logging, and policy stores. Linux uses `/etc` files and sysctl; Windows uses policy objects and the registry. Every change follows a safe sequence of record, back up, test, apply, verify, and document. Because a mistake in any domain weakens the whole host, baselines must cover all domains and effective values must be checked with read commands.

## References

- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [Linux kernel documentation — sysctl / proc/sys](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/) — Linux Kernel Organization, current. Accessed 2026-11-23.
- [Microsoft Learn — Windows Security documentation](https://learn.microsoft.com/en-us/windows/security/) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5 — System and Communications Protection](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [Linux man-pages: sysctl(8)](https://man7.org/linux/man-pages/man8/sysctl.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
