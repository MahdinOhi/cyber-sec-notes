---
title: Linux Logging
aliases:
  - Linux logs
  - systemd journal
tags:
  - linux
  - security
  - logging
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Logging

> [!info]+ Key idea
> Linux logging captures events from the kernel, daemons, and applications into structured records that support troubleshooting, detection, and incident response. Modern distributions combine the systemd journal, queried with `journalctl`, with traditional text logs under `/var/log`, maintained by rsyslog and logrotate. The [[Audit-Framework]] is a separate, kernel-level source that should be used alongside both.

## Fundamentals: why logs matter

Logs are the record of what a system did. They answer questions after an incident: who logged in, which service restarted, what error preceded a crash, and whether a security control blocked an action.

Linux has two major logging systems that coexist:

- The systemd journal collects messages from the kernel, systemd units, and applications that write to standard output or standard error. It stores them in a binary format with structured metadata and indexes.
- Traditional syslog stores plain-text lines in files under `/var/log`. The rsyslog daemon receives messages through Unix sockets or the network and writes them according to rules in `/etc/rsyslog.conf`.

On Ubuntu 24.04, rsyslog is installed and forwards many messages into files such as `/var/log/auth.log` while the journal remains available. On Fedora and RHEL 9, `/var/log/secure` holds authentication records and the journal is also active. Kali Linux typically has a journal and fewer configured syslog files.

> [!important]+ Journal and audit are different
> The journal stores messages produced by programs and the kernel. The audit framework stores structured kernel-generated security records. Investigators should check both, because a control denial may appear in one but not the other.

## Technical internals: journal, syslog, and rotation

### The systemd journal

The daemon `systemd-journald` receives messages from several sources: kernel log socket, systemd services, syslog socket, and the audit netlink socket where configured. Each entry carries metadata fields such as `_PID`, `_UID`, `_COMM`, `_SYSTEMD_UNIT`, `PRIORITY`, and a monotonic and realtime timestamp.

Query the journal:

```bash
journalctl
journalctl -f
journalctl -u ssh.service --since today
journalctl -k --since '10 minutes ago'
journalctl -p err -b
```

Interpretation:

- Plain `journalctl` paginates all entries from oldest to newest.
- `-f` follows new entries like `tail -f`.
- `-u` filters by systemd unit.
- `-k` shows only kernel messages.
- `-p err` shows entries at error priority or higher.
- `-b` restricts to the current boot.

Inspect disk usage:

```bash
journalctl --disk-usage
```

Control retention:

```bash
sudo journalctl --vacuum-time=30d
sudo journalctl --vacuum-size=1G
```

Persist limits in `/etc/systemd/journald.conf`:

```ini
[Journal]
SystemMaxUse=1G
RuntimeMaxUse=100M
MaxRetentionSec=30day
```

Apply with `sudo systemctl restart systemd-journald`.

### Syslog severity levels

Traditional syslog defines eight severity levels:

| Number | Name | Meaning |
|---|---|---|
| 0 | emerg | System unusable |
| 1 | alert | Immediate action needed |
| 2 | crit | Critical condition |
| 3 | err | Error condition |
| 4 | warning | Warning condition |
| 5 | notice | Normal but significant |
| 6 | info | Informational message |
| 7 | debug | Debugging detail |

Use `journalctl -p warning` to show warning and more severe entries. In rsyslog configuration, selectors such as `*.err` and `authpriv.*` route messages by facility and severity.

### Common log files

On Debian and Ubuntu systems:

- `/var/log/auth.log` records authentication, sudo, and session events.
- `/var/log/syslog` records general system messages.
- `/var/log/kern.log` records kernel messages.
- `/var/log/dmesg` records early boot messages.
- `/var/log/audit/audit.log` holds audit records when `auditd` is installed.

On RHEL, Fedora, and CentOS Stream:

- `/var/log/secure` records authentication and authorisation.
- `/var/log/messages` records general system messages.
- `/var/log/audit/audit.log` holds audit records by default.

Inspect them with:

```bash
sudo tail -n 50 /var/log/auth.log
sudo tail -n 50 /var/log/syslog
```

### Rotation with logrotate

Logs grow indefinitely without rotation. `logrotate` compresses, archives, and deletes old files according to configuration in `/etc/logrotate.conf` and `/etc/logrotate.d/`.

```bash
cat /etc/logrotate.d/rsyslog
sudo logrotate -d /etc/logrotate.conf
```

The `-d` flag performs a dry run and reports what would happen without changing files. This is the safe way to test a new rotation policy.

## Security analysis: tampering, gaps, and detection

Attackers commonly try to erase evidence. Relevant scenarios include the following.

Local log deletion. An attacker with root truncates `/var/log/auth.log` or deletes journal files. Detection uses remote forwarding and file integrity monitoring. Remediation restores from the collector and investigates how root was obtained.

Journal vacuuming to hide events. Detection uses `journalctl --disk-usage` changes and audit watches on `/var/lib/systemd/journal/`. Remediation forwards logs off-host.

Service logs missing because output is discarded. Detection uses `journalctl -u ssh.service` returning no entries. Remediation ensures services write to standard output or standard error rather than `/dev/null`.

Clock changes making timelines unreliable. Detection uses `timedatectl status` and comparing timestamps across hosts. Remediation enables NTP or systemd-timesyncd and monitors clock adjustments.

Rate limiting dropping messages. systemd journald can suppress repeated messages, producing gaps. Detection uses journald warnings about suppressed messages. Remediation adjusts `RateLimitIntervalSec` and `RateLimitBurst` thoughtfully.

> [!warning]+ Authorized practice only
> Log tampering tests belong in a disposable VM. Do not delete or truncate logs on shared systems. Use synthetic events generated by lab services, never real user activity.

### Detection engineering with logs

Useful queries during an investigation:

```bash
sudo journalctl -u ssh.service --since '2026-11-25 00:00' | grep -E 'Failed|Accepted'
sudo journalctl _UID=0 --since today | head -n 50
sudo journalctl -p alert -p crit --since -7d
sudo journalctl -o json --since today | head -n 2
```

`_UID=0` filters entries generated by root processes. `-o json` emits structured entries suitable for parsing with Python or `jq`.

Correlate with audit:

```bash
sudo ausearch -m USER_AUTH,USER_ACCT -ts today
sudo journalctl -t audit --since today | head -n 20
```

Audit rules can protect log configuration:

```bash
sudo auditctl -w /etc/rsyslog.conf -p wa -k log_config
sudo auditctl -w /etc/systemd/journald.conf -p wa -k log_config
sudo auditctl -w /var/log/audit/ -p wa -k audit_log
sudo ausearch -k log_config -i
```

## Practical: query and forward logs

Commands assume Ubuntu 24.04 and note RHEL equivalents.

### Identify the active logging stack

```bash
systemctl status systemd-journald
systemctl status rsyslog
ls /var/log | head -n 30
```

On RHEL-family systems replace `rsyslog` with the installed implementation.

### Follow a service in real time

```bash
sudo systemctl restart ssh.service
sudo journalctl -u ssh.service -f
```

Expected output shows the service stopping and starting. Press Ctrl+C to stop following. Common error: using the wrong unit name; Debian uses `ssh.service`, while Fedora uses `sshd.service`.

### Search by boot and priority

```bash
journalctl -b -1 --no-pager | tail -n 40
journalctl -p err --since yesterday --no-pager
```

`-b -1` selects the previous boot, which is useful after a crash. `--no-pager` prints directly instead of opening a pager.

### Export structured logs

```bash
journalctl -u ssh.service -o json --since today > /tmp/ssh-journal.json
python3 -c "import json; print(sum(1 for _ in open('/tmp/ssh-journal.json')))"
```

Purpose: export entries as JSON and count them with a small Python one-liner. Each line is an independent JSON object, which makes streaming parsers straightforward.

### Configure remote forwarding with rsyslog

Add a file under `/etc/rsyslog.d/`:

```text
*.* @@192.168.56.20:514
```

Meaning: send all facilities at all severities to a remote collector using TCP, indicated by `@@`. A single `@` would use UDP. Apply with:

```bash
sudo systemctl restart rsyslog
```

On the collector, enable the TCP input module in `/etc/rsyslog.conf`:

```text
module(load="imtcp")
input(type="imtcp" port="514")
```

Restrict forwarding to a private lab network such as `192.168.56.0/24` and use TCP or TLS where confidentiality matters.

### Verify rotation

```bash
sudo logrotate -d /etc/logrotate.conf
ls -l /var/log/*.gz | head -n 10
```

The dry run must report no errors. Compressed files show that previous rotations succeeded.

> [!tip]+ Test queries before an incident
> Write and save the `journalctl` commands you expect to need during an investigation. Practising them in a lab avoids syntax mistakes under pressure.

## Advanced: centralisation, retention, and performance

Centralised logging uses tools such as rsyslog, Journalbeat, Fluent Bit, or Vector to ship events to a search platform. Retention policy must balance investigative value against storage cost and privacy obligations. Encrypt logs in transit and restrict access on the collector, because logs often contain usernames, source addresses, and command lines.

Journal performance is generally good because of indexed fields and binary storage. Text syslog is simpler to inspect but slower to search. High-volume hosts should avoid logging debug messages in production and should tune rate limits carefully.

> [!note]+ Distribution differences
> Ubuntu and Debian emphasise rsyslog files such as `/var/log/auth.log` while retaining the journal. RHEL, Fedora, and CentOS Stream use `/var/log/secure` and enable `auditd` by default. Kali often has no rsyslog configuration beyond journald. Learn both paths rather than assuming one file layout everywhere.

## Summary

Linux logging comes from the systemd journal, traditional syslog files, and the separate kernel audit subsystem. Use `journalctl` with `-u`, `-k`, `-p`, `-b`, and `--since` to query structured entries, and check `/var/log/auth.log` on Debian-family systems or `/var/log/secure` on RHEL-family systems. Manage growth with journald limits and logrotate, and forward records to a separate collector so local tampering does not destroy evidence. Monitor log configuration with audit, watch for clock changes and rate-limit gaps, and correlate journal and audit records during investigations.

## Worked example: investigate a failed login sequence

This exercise builds a realistic investigation from synthetic events. It uses a lab VM and a dummy account.

Generate failed and successful authentication attempts:

```bash
sudo useradd -m labloguser
echo 'labloguser:TemporaryLabPass123!' | sudo chpasswd
for i in 1 2 3; do
  ssh labloguser@127.0.0.1 true 2>/dev/null
done
```

Purpose: create failed attempts and one success. Any password used here is a disposable lab value and must never be reused.

Query the journal:

```bash
sudo journalctl -u ssh.service --since '-10 minutes' | \
  grep -E 'Failed password|Accepted password|Invalid user'
```

On Debian-family systems, cross-check the text log:

```bash
sudo grep -E 'Failed password|Accepted password' /var/log/auth.log | tail -n 20
```

On RHEL-family systems use `/var/log/secure` instead. If the journal and the text log disagree, check rsyslog configuration and whether the journal is configured to forward messages.

Count failures by source address:

```bash
sudo journalctl -u ssh.service --since today | \
  grep 'Failed password' | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn
```

The field position depends on log format, so verify the extracted value by printing a raw line first. This is a common source of incorrect reports.

Clean up:

```bash
sudo userdel -r labloguser
```

### Correlate with audit records

```bash
sudo ausearch -m USER_AUTH,USER_LOGIN -ts recent -i
```

Audit `USER_AUTH` records identify the account and program involved, while the journal gives human-readable context. Together they give a stronger timeline than either alone.

## Troubleshooting logging gaps

A service produces no journal entries. Check whether it writes to a file instead of standard output or standard error. Legacy daemons often log only to their own files. Add a rule in rsyslog or configure the application to use the journal.

Journal entries disappear after reboot. By default the journal is persisted under `/var/log/journal` only if that directory exists. Create it and restart journald:

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
```

Check the result with `journalctl -b -1`, which should show entries from the previous boot.

Log files grow without bound. Verify logrotate configuration and run a dry run with `logrotate -d`. A missing rotation rule for a custom application is a common operational defect.

Clock changes corrupt timelines. Confirm time synchronisation:

```bash
timedatectl status
```

Enable NTP where appropriate and record any manual clock changes in the incident notes.

> [!tip]+ Forward before you need it
> Log forwarding configured after an incident cannot recover events that were already deleted. Set it up during baseline build and verify delivery with a synthetic event.

## Comparison of logging layers

| Layer | Format | Query tool | Best use |
|---|---|---|---|
| systemd journal | Structured binary | `journalctl` | Service and kernel context |
| syslog files | Plain text | `grep`, `tail` | Compatibility and simple review |
| Audit log | Structured kernel records | `ausearch`, `aureport` | Security decisions and attribution |
| Application log | Application-defined | Varies | Domain-specific detail |
| Remote collector | Centralised | Search platform | Correlation across hosts |

Each layer has a different trust level. The audit log is produced by the kernel and is the hardest to forge locally, while application logs depend on the application's own behaviour.

## Common mistakes checklist

- Looking only in `/var/log/auth.log` on a RHEL-family host, where authentication records live in `/var/log/secure`.
- Assuming the journal is persistent. Without `/var/log/journal`, entries from the previous boot are unavailable.
- Parsing text logs with fixed field positions without printing a raw line first. Formats vary between OpenSSH versions and distributions.
- Deleting or truncating logs during an incident. Preserve a copy before any cleanup.
- Ignoring rate-limit notices from journald. Suppressed messages create gaps in the timeline.
- Treating shell history as authoritative evidence. It is user-controlled and easily edited.

A compact health check:

```bash
systemctl is-active systemd-journald
journalctl --disk-usage
journalctl -b -1 --no-pager | tail -n 2
ls -l /var/log/auth.log /var/log/secure 2>/dev/null
```

Purpose: confirm the journal daemon is running, see how much disk the journal uses, verify that the previous boot is readable, and identify which authentication log file exists on this distribution.

### Correlation workflow

Start with the journal for service-level context, move to audit records for security decisions, then consult application logs for detail. Record the timezone and clock synchronisation state at the beginning of every investigation, because timestamps from different sources are only comparable when the clocks agree.

## Final assessment notes

A logging assessment should answer four questions with evidence. First, are logs being produced? Check the journal with `journalctl -u ssh.service` and the relevant text log for the distribution. Second, are they retained? Check `journalctl --disk-usage` and the logrotate configuration. Third, are they protected? Check file ownership and whether records are forwarded off-host. Fourth, are they usable? Run one realistic query and confirm the timestamps and fields make sense.

A system that produces logs but retains only one day of history cannot support an investigation into a longer-running intrusion. A system that forwards logs to a collector but has no clock synchronisation produces records that cannot be correlated reliably. Both are findings even though the logging service itself is running.

Record the distribution in the report because log file paths differ. `/var/log/auth.log` is the Debian-family convention while `/var/log/secure` is the RHEL-family convention. A reviewer who looks in the wrong file may conclude incorrectly that authentication events are absent.

## References

- [journalctl man page](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — systemd project, current. Accessed 2026-11-25.
- [systemd-journald man page](https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html) — systemd project, current. Accessed 2026-11-25.
- [rsyslog documentation](https://www.rsyslog.com/doc/master/) — rsyslog project, current. Accessed 2026-11-25.
- [logrotate man page](https://man7.org/linux/man-pages/man8/logrotate.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu logging documentation](https://documentation.ubuntu.com/server/how-to/security/monitor-logs/) — Canonical, current. Accessed 2026-11-25.
- [Red Hat viewing and managing log files](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_and_managing_networking/assembly_viewing-and-managing-log-files) — Red Hat, RHEL 9. Accessed 2026-11-25.
- [NIST SP 800-92 Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST, 2006. Accessed 2026-11-25.
- [MITRE ATT&CK T1070.002 Clear Linux or Mac System Logs](https://attack.mitre.org/techniques/T1070/002/) — MITRE, current. Accessed 2026-11-25.
