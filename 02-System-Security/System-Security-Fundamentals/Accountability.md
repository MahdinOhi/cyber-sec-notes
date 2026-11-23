---
title: Accountability
aliases:
  - Auditability
  - Accountability Objective
tags:
  - system-security
  - fundamentals
  - objectives
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Accountability

> [!info]+ Key idea
>
> Accountability is the ability to trace actions on a system back to a specific identity. It requires unique identities, reliable authentication, and tamper-resistant records; without it, an organisation can detect that something happened but cannot say who did it.

## Definition and purpose

Accountability is the property that the actions of an entity can be traced uniquely to that entity. It is not the same as simply having logs. A log line that says "configuration changed" has no accountability value unless it also says which identity made the change and the identity cannot be plausibly denied.

The purpose is practical. Accountability supports:

- Investigation: reconstructing what happened after an incident.
- Deterrence: people behave more carefully when actions are attributable.
- Access review: determining who has access and whether it is still appropriate.
- Compliance: demonstrating that required controls were followed.
- Recovery: knowing exactly what changed so it can be undone.

Accountability depends on [[Authenticity]]. If authentication is weak, the identity in the log is a guess. It also leans on [[Integrity]], because a log that an attacker can edit is not a reliable record. [[Non-Repudiation]] is the stronger form of accountability, adding evidence sufficient to convince a third party.

## What makes accountability work

Four conditions must hold together.

1. Unique identities. Every person and service has its own account. Shared accounts destroy attribution: if five administrators use `admin`, a log entry proves only that one of the five acted.
2. Strong authentication. The system must verify that the claimant really controls the identity, ideally with multi-factor authentication for privileged use.
3. Complete, protected records. Events that matter must be recorded, with timestamps, source, and outcome, and the records must be harder to alter than the actions they describe.
4. Synchronised time. Logs from several hosts can only be correlated if their clocks agree. Network Time Protocol (NTP) or an equivalent is therefore part of accountability, not merely an operational convenience; see [[Time-Synchronization]].

The relationship is shown below. Each stage is a prerequisite for the next; a failure early cannot be repaired later.

```mermaid
flowchart TD
    A["Unique identity assigned"] --> B["Authentication verifies claimant"]
    B --> C["Action permitted by authorisation"]
    C --> D["Audit record written with identity and time"]
    D --> E["Record protected and shipped off-host"]
    E --> F["Investigation can attribute the action"]
```

If stage A is missing because a team shares one account, stage F can never produce a person's name. If stage E is missing because logs are only local, an attacker with administrative access can erase the trail.

## The audit trail

An audit trail is a chronological record of events. A useful security audit record includes:

- A timestamp, preferably synchronised and in a consistent time zone.
- The identity that performed the action, including the original login identity if privileges were elevated.
- The source, such as an IP address or terminal.
- The action, such as a file read, a service restart, or a permission change.
- The object affected, such as a filename or account name.
- The result: success or failure, and an error code where relevant.

On Linux, several facilities contribute. Authentication records go to logs such as `/var/log/auth.log` on Debian-family systems or `/var/log/secure` on RHEL-family systems, usually through the `journald` service. The kernel audit framework, `auditd`, can record finer-grained events such as access to a specific file. sudo (a tool that lets permitted users run commands as another user) records who invoked it and what command they ran.

On Windows, the Security event log is the central record, with event IDs for logon, account management, process creation, and object access. Advanced Audit Policy controls which categories are captured. Sysmon, covered in Module 6's [[Sysmon]], adds detailed process and network events.

## Identities on a real host

The following commands show the identity machinery on Linux. Illustrative output is labelled.

```bash
# Example output on Ubuntu 24.04 (illustrative)
id
# uid=1001(labuser) gid=1001(labuser) groups=1001(labuser),27(sudo)

whoami
# labuser
```

`id` prints the effective user ID, primary group, and supplementary groups; `whoami` prints the current username. Groups matter for accountability because a group such as `sudo` or `docker` grants powerful capabilities; two users in the same group are distinguishable by username, so attribution still works.

```bash
getent passwd labuser
# Example output (illustrative)
# labuser:x:1001:1001:Lab User,,,:/home/labuser:/bin/bash
```

`getent passwd` queries the account database. The seven colon-separated fields are username, password placeholder, UID, GID, description, home directory, and login shell. The `x` in the password field indicates that hashes are stored in the separate shadow file. Accounts with UID 0 have root privileges; there should normally be exactly one, and no other account should share it.

```bash
sudo -l
# Example output on Ubuntu 24.04 (illustrative)
# User labuser may run the following commands on lab-host:
#     (root) NOPASSWD: /usr/bin/systemctl restart nginx
```

`sudo -l` lists the commands the current user may run through sudo. It requires the user's password unless configured otherwise. This output reveals a deliberate delegation: `labuser` may restart one service as root without a password. That is good least-privilege design, and it is also an accountability detail — sudo logs each invocation, so the restart is attributed to `labuser`.

> [!warning+] Shared accounts break accountability
>
> If several people know the root password and log in directly as root, sudo records nothing useful. Use individual accounts plus sudo delegation, and reserve the root login for genuine break-glass situations.

On Windows, equivalent checks are:

```powershell
# Windows 11 23H2 / Windows Server 2022 (illustrative output)
Get-LocalUser | Select-Object Name, Enabled, LastLogon
# Name        Enabled LastLogon
# ----        ------- ---------
# Administrator   True 11/22/2026 09:14
# labuser         True 11/23/2026 08:02

whoami /groups
# Example output (illustrative, abbreviated)
# Group Name                            Type     Status
# ============================================================
# LABHOST\labuser                       Alias    Enabled group
# BUILTIN\Administrators                Alias    Enabled group
```

`whoami /groups` shows group membership including the powerful `Administrators` group. Members of that group can disable logging, so their actions need particularly careful monitoring.

## Viewing the record

Linux examples:

```bash
# Who is currently logged in, and who logged in recently
who
# Example output (illustrative)
# labuser  pts/0  2026-11-23 08:01 (192.168.56.10)

last -n 5
# Example output (illustrative)
# labuser  pts/0  192.168.56.10  Mon Nov 23 08:01   still logged in
# reboot   system boot  6.8.0-45-generic Mon Nov 23 07:59
```

`who` reads the current login records; `last -n 5` shows the five most recent sessions from the wtmp database, including reboots. These are useful for a quick sanity check but are not a substitute for protected audit logs, since a privileged attacker can alter them.

```bash
journalctl -u sudo --since "today" --no-pager
# Example output (illustrative, abbreviated)
# Nov 23 08:14:02 lab-host sudo[1421]: labuser : TTY=pts/0 ; PWD=/home/labuser ;
#   USER=root ; COMMAND=/usr/bin/systemctl restart nginx
```

`journalctl -u sudo` filters systemd logs to the sudo unit; `--since "today"` limits the range. The record contains the original user, terminal, working directory, target user, and command — exactly the fields accountability needs.

Windows example:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 5 |
  Select-Object TimeCreated, Id, Message
# Example output (illustrative, abbreviated)
# TimeCreated          Id  Message
# -----------          --  -------
# 11/23/2026 08:01:22  4624  An account was successfully logged on...
```

Event ID 4624 is a successful logon. `Get-WinEvent` reads event logs; `FilterHashtable` selects by log name and event ID. The full message contains the account name and source network address.

> [!note]+ Logs are evidence only if protected
>
> Ship logs promptly to a separate collector that the hosts being monitored cannot modify. This is a recurring theme in [[Integrity]] and [[Security-Controls]].

## Attacks against accountability

- Shared or generic accounts remove attribution entirely.
- Log tampering removes or rewrites incriminating records; this is why local-only logs are weak evidence.
- Clock manipulation makes correlation unreliable and can hide an attack in a time gap.
- Log flooding buries meaningful events in noise, a denial-of-service against the audit system.
- Disabled auditing by a privileged attacker stops records being written.
- Credential sharing means the identity in the log is not the person who acted, even when accounts are formally unique.

Defences include unique accounts, restricted administrative access, immediate off-host log shipping, append-only or write-once storage, time synchronisation, monitoring of the audit system itself, and regular review of account inventories.

## Accountability and non-repudiation

The two are related but different. Accountability says we can trace an action to an identity inside our system. Non-repudiation says we can produce evidence strong enough that the actor cannot reasonably deny the action to a third party, such as a court or an auditor.

A normal application log provides accountability but not strong non-repudiation: an administrator could have fabricated the entry. A digital signature created with a key only the actor possessed is much stronger evidence, because the actor cannot claim the system made it up. [[Non-Repudiation]] develops this distinction, including the limitations of both.

## Advanced considerations

Privacy and accountability pull in opposite directions. Detailed logs can expose personal data, so retention limits, access controls on the logs themselves, and redaction are necessary. A programme that logs everything forever creates its own confidentiality risk.

In large environments, correlation is the hard part. A single action may appear in an endpoint log, a directory service log, a firewall log, and an application log, each with a different timestamp and identifier. A security information and event management system (a platform that collects and correlates logs) helps, but its output is only as good as the clocks and identities feeding it.

Service accounts deserve special attention. They are identities too, and automation often uses one credential across many systems. Give each automation purpose its own account, restrict its permissions, rotate its secrets, and record which human or pipeline triggered it.

## Summary

Accountability makes actions traceable to identities. It depends on unique accounts, strong authentication, complete and protected audit records, and synchronised time. Shared accounts and editable logs destroy it, while off-host logging and sudo-style delegation preserve it. It is the foundation on which the stronger claim of non-repudiation is built.

## References

- [NIST SP 800-53 Rev. 5: Security and Privacy Controls for Information Systems and Organizations](https://doi.org/10.6028/NIST.SP.800-53r5) — National Institute of Standards and Technology, 2020, updated 2022. Accessed 2026-11-23.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://doi.org/10.6028/NIST.SP.800-92) — National Institute of Standards and Technology, September 2006. Accessed 2026-11-23.
- [NIST SP 800-12 Rev. 1: An Introduction to Information Security](https://doi.org/10.6028/NIST.SP.800-12r1) — National Institute of Standards and Technology, June 2017. Accessed 2026-11-23.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — R. Shirey, IETF, August 2007. Accessed 2026-11-23.
- [The Protection of Information in Computer Systems](https://web.mit.edu/Saltzer/www/publications/protection/) — J. H. Saltzer and M. D. Schroeder, Proceedings of the IEEE, 63(9), 1975. Accessed 2026-11-23.
- [Microsoft Learn: Audit policies](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-policy) — Microsoft, current. Accessed 2026-11-23.
