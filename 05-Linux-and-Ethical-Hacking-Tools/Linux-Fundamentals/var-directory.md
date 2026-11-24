---
title: var Directory
aliases:
  - /var
  - Variable Data Directory
tags:
  - linux
  - filesystem
  - fhs
  - logging
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# var Directory

> [!info]+ Key idea
>
> `/var` holds variable data that changes while the system runs: logs, caches, spool queues, databases, and temporary files that must survive a reboot. It is the filesystem's record of what the machine has been doing, which makes it essential for troubleshooting, forensics, and security monitoring.

## Introduction

If `/usr` contains the programs you install, `/var` contains the data those programs produce as they work. The Filesystem Hierarchy Standard defines `/var` as non-shareable and variable data. "Variable" means files here are expected to grow and change: log files append new lines, package caches accumulate downloads, mail queues fill and drain, and application databases are updated. "Non-shareable" means the data is specific to one host, because its logs and queues describe what happened on that machine.

This matters because `/var` behaves differently from other parts of the tree. It must be writable, it can grow without bound, and it is a common target for both attackers and defenders. Attackers want to delete logs and hide traces; defenders want to preserve them and watch for anomalies. This note explains the structure of `/var`, how to inspect and manage its growth, and how to protect the data it holds. It links to [[tmp-directory]] for the temporary subdirectories, [[Disk-Usage]] for space management, and [[Filesystem-Security]] for protective controls.

## Structure of /var

The FHS requires several subdirectories under `/var`, and distributions add more. The table summarises the most important ones on Ubuntu 24.04 and Kali 2025.x.

| Path | Contents | Notes |
|---|---|---|
| `/var/log/` | System and application log files | Primary source for monitoring and forensics |
| `/var/lib/` | Persistent application state and databases | Package database, dpkg, apt, and service data |
| `/var/cache/` | Cached data that can be regenerated | apt archives, man page caches |
| `/var/spool/` | Queued work awaiting processing | Print jobs, cron spool, mail queues |
| `/var/mail/` | Incoming mail for local users | Traditional spool location |
| `/var/tmp/` | Temporary files preserved across reboots | Compared with `/tmp` in [[tmp-directory]] |
| `/var/backups/` | System backups of important files | Often holds copies of account files |
| `/var/run/` | Symbolic link to `/run` | Compatibility with older layouts |
| `/var/lock/` | Symbolic link to `/run/lock` | Compatibility with older layouts |
| `/var/www/` | Default web server document root on Debian-based systems | Not mandated by FHS |
| `/var/crash/` | Crash reports from crashed applications | Useful for debugging |
| `/var/opt/` | Variable data for software in `/opt` | Required by FHS |

Notice that `/var/run` and `/var/lock` are now symbolic links into `/run`, which is a tmpfs cleared at boot. The split reflects a design decision: data that only matters while the machine is running belongs in `/run`, while data that must survive a reboot stays in `/var`. See [[run-directory]] for the runtime side.

> [!note]+ Not every directory is universal
>
> The FHS mandates a small core; the rest is distribution or application convention. `/var/www` is a Debian habit, while Red Hat systems often use `/var/www/html` too but may place other content elsewhere. Always verify with `ls /var` on the system you are studying.

## Deep Dive: /var/log

Log files are the most security-relevant part of `/var`. On a systemd system, logs come from two sources:

- The journal, stored in `/var/log/journal/` as binary files when persistent journald logging is enabled.
- Traditional text logs written by services, such as `/var/log/auth.log` on Debian-based systems or `/var/log/secure` on Red Hat-based systems, plus `/var/log/syslog` or `/var/log/messages`.

The auth log records authentication events: logins, sudo usage, SSH successes and failures, and account changes. It is the first place an analyst looks for brute-force attempts or privilege escalation. The journal can be queried with `journalctl`, which reads the binary files and applies filters.

Inspect the logging layout:

```bash
ls -la /var/log | less
journalctl --disk-usage
```

`journalctl --disk-usage` reports how much space the journal consumes. If persistent logging is disabled, journal data lives in `/run/log/journal/` and is lost at reboot, which is a significant forensic limitation. Enable it by creating `/var/log/journal` and restarting systemd-journald, subject to your organisation's policy.

Search for authentication failures:

```bash
sudo grep 'Failed password' /var/log/auth.log | tail -n 20
```

On journald-based systems:

```bash
journalctl -u ssh --since '1 hour ago' --no-pager
```

The `-u ssh` option filters to the SSH service unit, `--since` limits the time window, and `--no-pager` prints directly instead of opening a pager. These commands are read-only and safe.

Log rotation prevents unlimited growth. The `logrotate` service, configured in `/etc/logrotate.conf` and `/etc/logrotate.d/`, compresses and removes old logs on a schedule. An attacker who deletes logs may leave gaps that rotation alone cannot explain, so integrity and centralised collection matter.

## Deep Dive: /var/lib and /var/cache

`/var/lib` holds persistent state that programs need to function. Examples include `/var/lib/dpkg/` for the Debian package database, `/var/lib/apt/` for package lists, `/var/lib/systemd/` for journal and machine ID data, and directories for databases such as `/var/lib/mysql` or `/var/lib/postgresql`. Deleting these files can break the application, so unlike cache they are not safe to clear.

`/var/cache` holds data that can be regenerated. The apt package archive in `/var/cache/apt/archives/` stores downloaded `.deb` files. Clearing it frees space without harming the system:

```bash
sudo apt clean
```

The `apt clean` command removes cached package files, while `apt autoclean` removes only obsolete ones. On Red Hat systems the equivalent is `dnf clean all`. These commands modify the system cache but are safe and reversible because packages can be downloaded again.

Distinguishing lib from cache is a useful habit: if deleting a directory forces a download or rebuild, it is cache; if it destroys state, it is lib.

## Spool Directories and Queued Work

`/var/spool` contains work waiting to be processed. Printing queues, cron timing data, and mail spools are classic examples. A filled spool can indicate a malfunction: a broken printer can cause a print queue to grow, and a misconfigured mail server can accumulate undelivered messages. Inspect spool sizes with:

```bash
sudo du -ah /var/spool | sort -rh | head -n 20
```

The `-a` option includes files, `-h` prints human-readable sizes, `sort -rh` sorts numerically in reverse, and `head` limits the output. `du` is covered in [[Disk-Usage]].

## Practical: Inspecting and Managing /var

The following commands are safe read-only checks unless noted.

See which subdirectories consume the most space:

```bash
sudo du -h --max-depth=1 /var 2>/dev/null | sort -rh
```

Find the largest files under `/var`:

```bash
sudo find /var -type f -size +100M -printf '%s %p\n' 2>/dev/null | sort -rn | head -n 20
```

The `-size +100M` test matches files larger than 100 mebibytes. This often reveals oversized logs or forgotten downloads.

Check the filesystem that hosts `/var`:

```bash
df -hT /var
```

If `/var` shares the root filesystem and fills up, the whole system suffers. Many production designs give `/var` its own partition so that a log flood cannot fill `/`. See [[Disk-Usage]] and [[Mounting]].

List files recently changed in `/var/log`:

```bash
sudo find /var/log -type f -mmin -60 -printf '%TY-%Tm-%Td %TH:%TM %p\n' | sort
```

The `-mmin -60` test matches files modified in the last 60 minutes. This can reveal active logging or suspicious tampering.

Audit log file permissions:

```bash
sudo find /var/log -type f -perm /022 -ls 2>/dev/null
```

This finds log files writable by group or other users. A world-writable log can be forged or erased by any user, undermining its value as evidence. See [[Filesystem-Permissions]] for the meaning of `-perm /022`.

> [!warning]+ Do not delete logs by hand
>
> Deleting active log files can confuse services that hold them open and may destroy evidence. Use log rotation and retention policies instead. All commands above are read-only; the `apt clean` example is the only modifying command shown and only touches the package cache.

## Security Analysis

`/var` is central to both attack and defence.

- Log tampering. An attacker who gains root often clears or edits logs to hide activity. Centralised logging to a separate, write-only collector defeats local deletion. File-integrity monitoring and immutable attributes, described in [[File-Attributes]], can also protect logs.
- Log flooding. Filling `/var` with noise can cause denial of service, crash services that need disk space, and hide a real attack in the noise. Partitioning and rate limiting help.
- Sensitive state. Databases and application state in `/var/lib` may contain personal data or secrets. Their permissions and encryption at rest matter.
- World-writable temporary space. `/var/tmp` is world-writable, so it needs the sticky bit and safe file creation practices, just like `/tmp`. See [[Sticky-Bit]].
- Web content. On Debian systems, `/var/www` may be writable by a deployment user. If the web server can write there, a vulnerability can become remote code execution through an uploaded file.
- Backups. `/var/backups` may contain copies of `/etc/passwd` and other sensitive files. Protect it accordingly.

Detection engineering for `/var` includes monitoring for deletion or truncation of logs, alerting on unusual write access to `/var/log`, tracking disk usage spikes, and shipping logs off-host in near real time. Remediation after tampering includes rebuilding the affected host, since local logs can no longer be trusted.

## Advanced Topics

### The journal versus text logs

Systemd's journal stores structured binary entries with metadata such as the emitting unit, process ID, and priority. Text logs are human-readable but unstructured. Many systems run both, with journald forwarding to traditional files. Analysts should know which source is authoritative on a given host, because a gap in one may be filled by the other. `journalctl -o json` produces JSON output that automation can parse.

### Log forwarding and SIEM integration

Production systems rarely rely on local logs alone. Agents forward entries to a central SIEM, where correlation across hosts can detect attacks that are invisible on a single machine. The local `/var/log` remains useful for immediate troubleshooting and as a fallback when forwarding fails.

### Filesystem choice for /var

Because `/var` is write-heavy, filesystem choice and mount options matter. Databases may prefer XFS, while log directories benefit from journalling and adequate inode counts. Mounting `/var` with `noatime` reduces unnecessary writes. These topics connect to [[Filesystem-Types]] and [[Mounting]].

### Container volume semantics

Containers often mount host directories into `/var/lib` to persist database state. If those host directories are misconfigured, a container escape or a privileged container can modify them directly. Understanding which `/var` paths are bind-mounted is part of container hardening.

## Common Misconceptions

- "`/var/tmp` and `/tmp` are the same." They serve similar purposes, but `/var/tmp` survives reboots while `/tmp` usually does not.
- "All of `/var` can be deleted to free space." Only caches are safely removable; deleting `/var/lib` can destroy application state.
- "`/var/www` is required by the FHS." It is a distribution convention, not a standard requirement.
- "Logs in `/var/log` are trustworthy after a breach." A root-level attacker can edit them; use centralised, off-host logs.

## Worked Example: Investigating a Log Flood

A rapidly growing log is both an operational and a security concern. The following workflow finds the source and controls it without destroying evidence.

```bash
df -h /var
sudo du -h --max-depth=2 /var 2>/dev/null | sort -rh | head -n 20
sudo find /var/log -type f -size +100M -printf '%s %TY-%Tm-%Td %p\n' 2>/dev/null | sort -rn | head -n 10
sudo tail -n 20 /var/log/auth.log
```

The first command confirms which filesystem is full. The second identifies the growing subtree. The third lists large log files with their dates, and the fourth shows recent authentication events, which may reveal a brute-force attempt causing the flood.

If a single service is responsible, identify it with `journalctl --disk-usage` and `journalctl -u service --since '1 hour ago'`. Control the size with log rotation rather than deleting an active file:

```bash
sudo logrotate -d /etc/logrotate.conf 2>&1 | head -n 30
sudo logrotate -f /etc/logrotate.conf
```

The `-d` option performs a dry run and prints what would happen, which is the safe way to test a configuration. The `-f` option forces rotation. If the journal is consuming the space, set a size limit with `journalctl --vacuum-size=500M` or configure `SystemMaxUse` in `/etc/systemd/journald.conf`.

Preserve a copy of any log that may be evidence before rotating it:

```bash
sudo cp /var/log/auth.log /var/log/auth.log.incident
sudo chmod 640 /var/log/auth.log.incident
```

Store the copy in a protected location and record who accessed it. See [[var-directory]] and [[Filesystem-Security]] for the role of logs in detection.

## Log Retention and Compliance

Log retention is a policy decision with technical consequences. Short retention limits storage cost but reduces the window in which an incident can be investigated. Long retention increases storage and privacy obligations. Many frameworks expect a defined period, such as 90 days or a year, depending on the log type and jurisdiction. Check the relevant standard rather than guessing.

Logrotate configuration expresses retention in days or number of rotations:

```ini
/var/log/myapp.log {
    rotate 14
    daily
    compress
    missingok
    notifempty
    create 0640 myapp adm
}
```

This keeps fourteen daily rotations, compresses old files, ignores a missing file, skips rotation when empty, and recreates the active file with specific ownership and mode. Test any new file with `logrotate -d` before letting the scheduled job run.

Local logs should be forward to a central collector. A local attacker with root can delete local logs, as described in [[var-directory]], but cannot easily alter a copy sent to a separate system. Central collection also enables correlation across hosts, which is where many attacks become visible.

## Troubleshooting /var Problems

Beyond log growth, several /var issues recur.

A package manager that fails with disk errors may have a full `/var/cache`. `sudo apt clean` removes cached package archives safely, as described in [[var-directory]].

A database service that refuses to start may lack permission on its state directory under `/var/lib`. Check ownership with `stat -c '%U %G %a %n'` and compare with the service account shown in its systemd unit.

A mail or print queue that grows without bound indicates a stuck service. Inspect `/var/spool` with `du` and check the corresponding service logs. Do not manually delete queue files unless you understand the spool format.

A world-writable log file can be forged by any user. Audit with `sudo find /var/log -type f -perm /022 -ls 2>/dev/null` and tighten modes with `chmod`, taking care not to break the logging service.

## Summary

`/var` is the home of variable, host-specific data: logs, state, caches, spool queues, and preserved temporary files. Its subdirectories follow a practical split between data that must persist and data that can be regenerated or is cleared at boot. Because it records system activity and holds application state, `/var` is a primary focus for monitoring, disk management, and incident response.

## References

- [Filesystem Hierarchy Standard 3.0 — /var](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03s20.html) — Linux Foundation, 2015. Accessed 2026-11-25.
- [systemd Documentation — journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — freedesktop.org, current. Accessed 2026-11-25.
- [man page: logrotate(8)](https://man7.org/linux/man-pages/man8/logrotate.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: du(1)](https://man7.org/linux/man-pages/man1/du.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu Server Documentation — Logging](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-25.
- [NIST SP 800-92 — Guide to Computer Security Log Management](https://csrc.nist.gov/publications/detail/sp/800-92/final) — NIST, 2006. Accessed 2026-11-25.
- [MITRE ATT&CK — Indicator Removal: Clear Linux or Log System Logs](https://attack.mitre.org/techniques/T1070/002/) — MITRE, current. Accessed 2026-11-25.
