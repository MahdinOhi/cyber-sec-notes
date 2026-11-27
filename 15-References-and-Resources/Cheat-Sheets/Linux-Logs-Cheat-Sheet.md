---
title: Linux Logs Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - linux
  - logging
  - forensics
url: https://man7.org/linux/man-pages/man1/journalctl.1.html
related_modules:
  - 02-System-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 09-Digital-Forensics/
  - 15-References-and-Resources/
---

# Linux Logs Cheat Sheet

> [!info]+ Key idea
>
> Linux logging combines systemd journal entries, traditional text logs under `/var/log/`, kernel messages, and audit records. An investigator correlates these sources by time, process, and user.

## 1. Topic and Purpose

Logs are the timeline of a system. They record authentication attempts, service starts and failures, kernel events, and application messages. On systemd-based distributions, `journald` collects structured records and `journalctl` queries them. Many applications still write plain text to `/var/log/`. The kernel ring buffer is read with `dmesg`. The Linux Audit Framework produces separate records queried with `ausearch` and `aureport`.

This cheat sheet gives the commands and flags needed to find an event, filter by time and unit, read classic log files, rotate logs, and understand severity levels. It supports troubleshooting and introductory investigation in a lab. Formal evidence handling belongs in `09-Digital-Forensics/Log-Analysis/`.

> [!note]+ Log formats vary
>
> A Debian system uses `/var/log/auth.log`; a RHEL system uses `/var/log/secure`. Check the local filesystem before relying on a path.

## 2. Prerequisites

- A Linux lab host with systemd or a traditional syslog daemon.
- A normal user account and elevated privileges where required.
- Basic text tools from [[Linux-Commands-Cheat-Sheet]].
- An understanding of time zones. Record the system time zone in every report.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `journalctl` | Query the systemd journal | `journalctl -n 20` |
| `journalctl -u` | Filter by service unit | `journalctl -u ssh` |
| `journalctl -b` | Show the current boot | `journalctl -b` |
| `journalctl --since` | Filter by start time | `journalctl --since "2026-11-27 09:00"` |
| `journalctl -f` | Follow new entries | `journalctl -f` |
| `journalctl -p` | Filter by priority | `journalctl -p warning` |
| `journalctl -o` | Choose output format | `journalctl -o short-iso` |
| `dmesg` | Read kernel ring buffer | `dmesg -T` |
| `last` | Show login history | `last labuser` |
| `logrotate` | Rotate and compress logs | `logrotate -d /etc/logrotate.conf` |
| `ausearch` | Query audit records | `ausearch -m USER_LOGIN` |
| `tail -f` | Follow a plain text log | `tail -f /var/log/syslog` |

## 4. Syntax and Parameters

### Journal query flags

`journalctl` with no arguments prints the whole journal in a pager. Useful flags are:

| Flag | Meaning |
|---|---|
| `-n N` | Show the last N entries |
| `-f` | Follow new entries as they arrive |
| `-u UNIT` | Filter by systemd unit, such as `ssh` or `nginx` |
| `-b` | Limit to the current boot; `-b -1` is the previous boot |
| `--since TIME`, `--until TIME` | Filter by a time string |
| `-p PRIORITY` | Show entries at or above a priority |
| `-o FORMAT` | Select output format such as `short`, `short-iso`, `json`, or `verbose` |
| `-k` | Show kernel messages only |
| `--no-pager` | Print directly to the terminal |
| `-D DIR` | Read a journal directory from a copied evidence set |

Priorities follow syslog severity: `emerg`, `alert`, `crit`, `err`, `warning`, `notice`, `info`, and `debug`. `-p warning` includes more severe levels.

```bash
journalctl -u ssh --since "2026-11-27 09:00" --until "2026-11-27 10:00"
journalctl -p err -b
journalctl -o short-iso -n 20
```

### Classic log files

| Path | Content |
|---|---|
| `/var/log/syslog` | General messages on Debian-based systems |
| `/var/log/messages` | General messages on RHEL-based systems |
| `/var/log/auth.log` | Authentication on Debian-based systems |
| `/var/log/secure` | Authentication on RHEL-based systems |
| `/var/log/kern.log` | Kernel messages on some distributions |
| `/var/log/dmesg` | Kernel buffer snapshot |
| `/var/log/boot.log` | Boot messages |
| `/var/log/nginx/` | Web server access and error logs |
| `/var/log/apache2/` or `/var/log/httpd/` | Web server logs |

Plain text logs are read with `cat`, `less`, `head`, `tail`, and `grep`. A typical syslog line contains timestamp, hostname, process name, PID, and message.

### Syslog severity and facility

A traditional syslog message carries a facility and a severity. Facilities include `auth`, `authpriv`, `cron`, `daemon`, `kern`, `mail`, `user`, and `local0` through `local7`. Severities are the eight levels listed above, with `emerg` as the most severe. `rsyslog` configuration under `/etc/rsyslog.conf` and `/etc/rsyslog.d/` routes messages to files or remote collectors.

### Kernel messages

`dmesg` reads the kernel ring buffer. `-T` prints human-readable timestamps where available. `-w` waits for new messages. The buffer is finite, so older entries disappear.

```bash
dmesg -T | tail -n 20
```

### Login history

`last` reads the `wtmp` database and shows login and logout events. `lastb` reads failed login records where the file exists. `who` shows current sessions. These are binary databases, not text files.

```bash
last -n 10
lastb -n 10
who
```

### Rotation

`logrotate` prevents logs from growing without bound. Configuration lives in `/etc/logrotate.conf` and `/etc/logrotate.d/`. `-d` performs a dry run and prints what would happen, which is safe for learning.

```bash
logrotate -d /etc/logrotate.conf
cat /etc/logrotate.d/rsyslog
```

### Audit records

The Linux Audit Framework records system calls and security events. `ausearch -m USER_LOGIN` searches login events. `aureport` produces summaries. Audit rules are defined with `auditctl` or files under `/etc/audit/rules.d/`. This is an advanced topic; use it in a lab only.

```bash
sudo ausearch -m USER_LOGIN --since today
sudo aureport -au
```

## 5. Practical Examples

### Example 1 — Find recent SSH failures

On a Debian lab host:

```bash
grep -i "failed" /var/log/auth.log | tail -n 20
```

On a RHEL lab host, use `/var/log/secure`. Pipe to `wc -l` for a count.

### Example 2 — Query the journal for one service

```bash
journalctl -u ssh --since "2026-11-27 09:00" -o short-iso --no-pager
```

This shows SSH entries in ISO-like timestamp format. The output is easier to paste into a report.

### Example 3 — Follow a live log

```bash
journalctl -f -u ssh
```

Open another terminal and generate a lab event. New entries appear immediately. Press Ctrl+C to stop.

### Example 4 — Inspect kernel events

```bash
dmesg -T | grep -i "eth0"
```

This finds interface-related kernel messages. Treat hardware messages as observations.

### Example 5 — Review login history

```bash
last -n 10
```

The output shows user, terminal, source address, time range, and duration. A source address from a lab range is expected.

## 6. Output Format

Illustrative journal line in `short-iso` format:

```text
2026-11-27T10:00:12+0000 labhost sshd[1234]: Failed password for invalid user labuser from 192.168.56.11 port 54321 ssh2
```

Illustrative syslog line:

```text
Nov 27 10:00:12 labhost sshd[1234]: Accepted publickey for labuser from 192.168.56.11 port 54322 ssh2
```

Illustrative `last` line:

```text
labuser  pts/0  192.168.56.11  Fri Nov 27 10:00 - 10:05  (00:05)
```

All hostnames, users, addresses, and PIDs are synthetic. No live log was read.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `journalctl: command not found` | No systemd journal | Use plain text logs under `/var/log/` |
| No entries for a unit | Wrong unit name or time window | List units with `systemctl list-units` and widen time |
| Permission denied reading a log | File restricted to privileged users | Use authorized elevation in the lab |
| Empty `/var/log/auth.log` | Wrong distribution path | Check `/var/log/secure` |
| `dmesg` shows limited history | Ring buffer overwritten | Check journal kernel entries with `journalctl -k` |
| `last` returns nothing | wtmp absent or rotated | Check `/var/log/wtmp*` |
| Log file is compressed | Rotation occurred | Read with `zcat` or `zgrep` |
| Timestamps disagree | Time zone or clock drift | Record time zone and check time synchronization |

## 8. Troubleshooting

1. Determine the distribution and expected log paths.
2. Confirm the time window and time zone.
3. Start broad with `journalctl -n 50` or `tail -n 50`.
4. Filter by unit or log file, then by severity or keyword.
5. Correlate with `last` for authentication events.
6. Check kernel messages with `journalctl -k` or `dmesg -T`.
7. Check rotated files with `zgrep` when the current file has no entries.
8. Use `-o verbose` in journalctl to see all structured fields.
9. Record the exact command, time window, and result in the lab notes.

## 9. Security Considerations

- Logs are a primary source for detection and investigation but can be altered by an attacker with sufficient privilege. Corroborate with a second source where possible.
- Forward logs to a collector in a real environment. A local log is vulnerable to deletion.
- Use time synchronization so events from several hosts can be correlated.
- Do not paste real usernames, addresses, or tokens into notes. Use synthetic identities.
- Reading logs can expose sensitive content. Restrict access to the lab report.
- `journalctl -D` and copied logs preserve evidence better than retyping output.
- Audit rules can generate high volume. Scope them carefully in a lab.
- Treat a failed login line as an event, not proof of an attacker. Correlate source, time, and outcome.

## 10. Related Notes

- [[Linux-Commands-Cheat-Sheet]] — `grep`, `tail`, and pipelines.
- [[User-and-Group-Cheat-Sheet]] — accounts seen in authentication logs.
- [[Process-Management-Cheat-Sheet]] — PIDs referenced in log lines.
- [[Windows-Event-Logs-Cheat-Sheet]] — Windows comparison.
- [[Bash-Scripting-Cheat-Sheet]] — parsing logs with a script.

## 11. Time Correlation

One more habit helps in every investigation: write down what was expected before running the query. If the expectation and the log disagree, the difference is the most useful part of the exercise. It may reveal a wrong assumption about timing, a disabled audit policy, or a service that writes to a different channel. Record both the expectation and the observed result.

An investigation depends on accurate time. A log entry has a timestamp, but that value is only useful when the time zone and clock source are known. Journal entries are stored internally as microseconds since the Unix epoch and displayed in the local time zone. Plain text logs usually store local time with an explicit offset or no offset at all.

Record three facts at the start of any lab investigation: the local time zone, whether network time synchronisation is active, and the clock source. `timedatectl` reports these settings on systemd hosts. `chronyc tracking` or `ntpq -p` shows time source details where those tools are installed.

```bash
timedatectl
date -u
```

When correlating events across hosts, convert all times to UTC. The journal output format `short-iso` already includes an offset, which makes conversion straightforward. For plain text logs, note the host's time zone and apply the offset consistently.

Log retention is another practical concern. The journal may be volatile by default on some distributions, meaning entries disappear after a reboot. Check `journalctl -D` against a copied directory when reading preserved evidence. Traditional logs are rotated by `logrotate`; older entries may be compressed with a `.gz` suffix and require `zcat` or `zgrep`.

A simple correlation workflow is: select a narrow time window, list events from the journal, list events from the relevant text log, then compare process names and PIDs. A PID can be reused after a process exits, so a PID alone does not identify a process across a long window. Combine PID with start time and image path where available.

Forwarding logs to a central collector is a standard defence. In a lab, a single host can simulate this by copying journal exports to a second machine. Preserve originals and analyse copies.

## References

- [journalctl(1) manual page](https://man7.org/linux/man-pages/man1/journalctl.1.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [syslog(3) manual page](https://man7.org/linux/man-pages/man3/syslog.3.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [logrotate(8) manual page](https://man7.org/linux/man-pages/man8/logrotate.8.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [ausearch(8) manual page](https://man7.org/linux/man-pages/man8/ausearch.8.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
