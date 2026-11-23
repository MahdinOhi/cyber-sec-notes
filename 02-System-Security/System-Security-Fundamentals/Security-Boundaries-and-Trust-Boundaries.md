---
title: Security Boundaries and Trust Boundaries
aliases:
  - Trust Boundaries
  - Security Boundaries
tags:
  - system-security
  - fundamentals
  - architecture
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Boundaries and Trust Boundaries

> [!info]+ Key idea
>
> A trust boundary is a line where data or control passes from one trust level to another. Security controls belong at those lines; if a boundary is missing, misplaced, or bypassable, components on either side are effectively one system.

## What a boundary is

A boundary is a designed or de facto limit on what a component can see, do, or assume. Wherever two components with different privileges or different trust levels interact, there is a boundary. The component on the receiving side should validate what crosses it rather than assume it is safe.

The phrase "trust boundary" is slightly misleading. It does not mean that everything on one side is trustworthy. It means that the assumptions change at that line. A web application may trust its internal database connection more than a request from the internet, but if the database is compromised, the application is exposed. The boundary marks where an explicit check is required.

Security boundary is a closely related term, usually reserved for a boundary that the system actually enforces. A process boundary enforced by the kernel is a security boundary. A folder named "trusted" is not.

> [!note+] Trusted versus trustworthy
>
> In security writing, "trusted" means "we have placed trust in this component," not "this component deserves trust." A trusted component that is compromised is more dangerous than an untrusted one, because the system relies on it. The Trusted Computing Base, below, is trusted in exactly this sense.

## The four boundaries that matter on a host

### Process boundary

A process is an instance of a running program with its own address space (the memory it can address). The kernel prevents one process from reading another's memory unless explicitly allowed through shared memory or inter-process communication. This boundary is enforced by hardware memory protection and kernel scheduling.

Process boundaries limit the spread of a compromise. A bug in a browser renderer should not give access to the password manager process. When that isolation fails, as in some sandbox escapes, the impact jumps sharply.

### User boundary

User accounts separate people and services. The kernel associates each process with a user identity and checks permissions on that basis. [[Principle-of-Least-Privilege]] and [[Accountability]] depend on this boundary: it both limits rights and attributes actions.

Shared accounts erase the user boundary. If five administrators use one account, the kernel sees one principal, and no audit record can distinguish them.

### Network boundary

A network boundary separates networks with different trust levels: an internet-facing edge, a demilitarised zone, an internal LAN, a management VLAN, or a host's loopback interface. Firewalls and segmentation enforce the boundary.

A service bound to `0.0.0.0` crosses the host's network boundary for every interface; one bound to `127.0.0.1` does not. This single configuration choice changes the boundary significantly, which is why [[Attack-Surface]] pays attention to bind addresses.

### Privilege boundary

A privilege boundary separates code running at different authority levels: user mode versus kernel mode, an unprivileged service versus an administrator, or a container versus its host. Crossing requires a controlled mechanism — a system call, an elevation prompt, or a capability check.

System calls are the classic example. A user-mode program cannot read kernel memory directly; it issues a system call, and the kernel validates the request before acting. If a flaw lets the program bypass that validation, the privilege boundary has failed.

The diagram shows the boundaries together and a typical control placed at each crossing.

```mermaid
flowchart TD
    subgraph EXT["External zone"]
        USER["Remote user"]
    end
    subgraph HOST["Host"]
        WEB["Web service process, account www-data"]
        KERNEL["Kernel: reference monitor"]
        SERVICE["Backup service, privileged account"]
    end
    subgraph STORE["Data zone"]
        DB["Database"]
        BACKUP["Backup storage"]
    end
    USER -->|"network boundary: TLS, auth, firewall"| WEB
    WEB -->|"process and user boundary: DB account, query checks"| DB
    WEB -->|"privilege boundary: system call checks"| KERNEL
    SERVICE -->|"machine boundary: distinct credentials"| BACKUP
    KERNEL -->|"enforced isolation"| SERVICE
```

The labels on the arrows are the controls at each boundary. Remove one and the components on both sides behave as a single trust zone. Note also that the kernel is drawn as a hub: almost every path eventually relies on it, which is why its integrity is so important.

## The Trusted Computing Base

The Trusted Computing Base (TCB) is the set of all components — hardware, firmware, software, and configuration — whose correct behaviour is necessary to enforce the security policy. If any part of the TCB is compromised, the guarantees it provides are void.

On a typical computer the TCB includes the CPU privilege mechanisms, firmware and boot loader, the kernel, parts of the initial userspace, the authentication mechanism, and the access control configuration. It does not normally include an office application, although that application may be privileged in practice if it runs as administrator.

Three properties are desirable in a TCB, drawn from the reference monitor concept:

- Tamperproof: attackers cannot modify it.
- Always invoked: every access passes through it.
- Small enough to be verified: it can be reviewed and tested.

Real systems only approximate these properties. The TCB of a general-purpose operating system is enormous — tens of millions of lines of code including drivers — which is why kernel and driver vulnerabilities matter so much. Reducing the TCB is a major goal of security architecture: smaller kernels, minimal drivers, and hardware roots of trust all move in that direction. [[System-Security-Architecture]] develops these ideas further.

> [!important]+ Where the TCB sits in the stack
>
> [[What-Is-a-Computer-System]] showed that trust flows upward. The TCB is precisely the lower part of that stack on which everything above depends.

## Boundary violations

A boundary violation occurs when data or control crosses a boundary without the expected check, or when a component exercises more authority than its side of the boundary should allow. Common examples:

- Confused deputy: a privileged program performs an action on behalf of an unprivileged caller without checking whether the caller is allowed. A set-UID utility that writes to any filename supplied by a user is a confused deputy.
- Path traversal and symlink attacks: a program checks a path in one directory, then an attacker substitutes a symbolic link to somewhere else. This is the TOCTOU pattern from [[Complete-Mediation]].
- DLL or library search-order hijacking: a privileged application loads a library from a writable directory because the search path includes it, so attacker-controlled code runs inside the privileged process.
- Container escape: a container process exploits a kernel or runtime flaw to reach the host, crossing the isolation boundary.
- Credential reuse across zones: the same password works in both the web application and the management network, so a compromise on one side opens the other.
- Backup reachability: production credentials can delete backups, collapsing the boundary between the data zone and the recovery zone.
- Shared kernel dependencies: a host firewall, EDR agent, and logger all run in the same compromised kernel, so one boundary failure disables three controls. This limitation of [[Defense-in-Depth]] is a boundary problem.

Each violation has the same shape: something was trusted because of where it came from, not because it was checked.

## Observing boundaries on a host

The following read-only commands reveal boundaries in practice. Assume Ubuntu 24.04 unless stated; illustrative output is labelled.

```bash
# Show the process tree with users, exposing process and user boundaries.
ps -eo user,pid,ppid,cmd --forest | head -n 15
# Example output (illustrative, abbreviated)
# USER       PID  PPID CMD
# root         1     0 /sbin/init
# root       612     1 /usr/sbin/sshd -D
# www-data   980   612 php-fpm: pool www
# labuser   1420   900 sshd: labuser@pts/0
```

The `USER` column shows which identity each process runs under. A web worker as `www-data` is separated from `sshd` as root and from the interactive user. `-eo` selects all processes with specified columns; `--forest` shows parent-child relationships.

```bash
id www-data
# Example output (illustrative)
# uid=33(www-data) gid=33(www-data) groups=33(www-data)
```

This confirms that the web account has no administrative groups. Compare it with `id root` or `id labuser`.

Network boundaries appear in bind addresses:

```bash
ss -tulpn
# Example output (illustrative, abbreviated)
# Netid State   Local Address:Port   Process
# tcp   LISTEN  0.0.0.0:22           sshd
# tcp   LISTEN  127.0.0.1:3306       mysqld
```

`0.0.0.0` means all interfaces, including external ones; `127.0.0.1` means loopback only. A database on loopback is separated from the external network by the host's own boundary.

On Windows, tokens and group membership show the user and privilege boundaries:

```powershell
# Windows 11 23H2 / Windows Server 2022 (illustrative output)
whoami /groups
# Group Name                     Type     Status
# ==================================================
# Everyone                       Well-known group Enabled
# BUILTIN\Users                  Alias    Enabled
# BUILTIN\Administrators         Alias    Enabled

Get-Process -Name sshd -IncludeUserName
# Example output (illustrative)
# Id   ProcessName UserName
# --   ----------- --------
# 4120 sshd        NT AUTHORITY\SYSTEM
```

`whoami /groups` lists the security identifiers in the current token; `Get-Process -IncludeUserName` shows the account a process runs under. `NT AUTHORITY\SYSTEM` is highly privileged, so a service running as SYSTEM sits on the privileged side of the boundary.

> [!warning]+ Read-only checks only
>
> These commands inspect state. Changing service accounts, firewall rules, or isolation settings can break access. Snapshot the lab VM first and verify each change.

## Designing with boundaries

A practical design method:

1. Draw the components and the data flows between them, as in [[Threat-Modeling-Fundamentals]].
2. Mark every place the trust level changes — a new user, a new process, a new network, a higher privilege.
3. For each boundary, name the control that validates traffic and the component that enforces it.
4. Ask whether there is an alternate path around the control.
5. Ask what happens if the component on the trusted side is compromised. If the answer is "everything is lost," the boundary is too large; split it.
6. Verify the boundary at runtime with commands like those above.

This is the same loop used in [[System-Security-Architecture]] and [[Security-Assessment-Fundamentals]] to place and test controls.

## Advanced considerations

Boundaries are not always clean. Shared libraries, shared caches, and shared CPUs create side channels that leak across process boundaries despite logical isolation; this is the least-common-mechanism principle in [[Security-Principles]]. Hardware features such as cache partitioning and encrypted memory attempt to restore separation.

Virtualisation adds a boundary below the guest operating system. The hypervisor is part of a cloud customer's TCB whether or not the customer controls it, which is why the shared responsibility model matters. A compromised hypervisor can observe all guests.

Zero trust architectures deliberately increase the number of boundaries: identity becomes a boundary at every request, not just at the network edge. This applies [[Complete-Mediation]] at scale but requires strong automation to remain usable.

## Summary

Trust boundaries are the lines where assumptions change, and security controls belong at those lines. The four important host boundaries are process, user, network, and privilege. The Trusted Computing Base is the set of components whose correctness everything depends on, and boundary violations occur when trust replaces validation. Draw the boundaries, place a check at each one, look for bypasses, and verify the result.

## References

- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), September 1975. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-160 Vol. 1: Systems Security Engineering](https://doi.org/10.6028/NIST.SP.800-160) — National Institute of Standards and Technology, 2016. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [Microsoft Learn: Threat modeling — trust boundaries](https://learn.microsoft.com/en-us/security/engineering/threat-modeling) — Microsoft, current. Accessed 2026-11-23.
- [MITRE CWE-441: Unintended Proxy or Intermediary](https://cwe.mitre.org/data/definitions/441.html) — MITRE, current. Accessed 2026-11-23.
