---
title: Logging and Auditing
aliases:
  - System Logging
  - auditd and journalctl
  - Windows Event Logs
tags:
  - system-security
  - hardening
  - logging
  - auditing
  - linux
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Logging and Auditing

> [!info]+ Key idea
>
> Logging records what happened; auditing decides what is worth recording and checks that it was. A hardened host produces reliable, time-synchronised records of authentication, privilege use, configuration changes, and service activity, and forwards them off-host so an attacker cannot erase the evidence. Linux uses journald, rsyslog, and `auditd`; Windows uses Event Viewer, audit policy, and `Get-WinEvent`.

## Why logging is a hardening control

Hardening reduces the chance of compromise, but no control is perfect. When something does go wrong, logs answer the questions that matter: who logged in, what command was run, which file changed, and when. Without them, an investigator cannot tell whether a system was compromised, and the same weakness can be used again unnoticed.

Logs also support the verification step of the hardening workflow in [[Hardening-Methodology]]. A firewall rule change, a new service, or a sudo command should leave a record that can be checked. Logging without review is only partially useful, so retention, forwarding, and alerting are part of the design.

Three terms are worth separating:

- A log is a record of an event produced by an application or the operating system.
- Auditing is the selective recording of security-relevant events, often driven by policy.
- Log forwarding sends records to a central system so they survive if the host is damaged or wiped.

> [!warning]+ Logging changes can affect disk space and performance
>
> Enabling very verbose audit rules can generate huge volumes of data and slow a busy host. Size retention and disk capacity before enabling broad rules, and test in the lab. Never disable logging to fix a performance problem without understanding the cause; that removes your ability to investigate.

## Linux logging architecture

A modern Linux host has several logging layers:

- The kernel emits messages through `printk`, visible in `dmesg` and often in the journal.
- systemd-journald collects messages from the kernel, services, and applications into a structured journal.
- rsyslog or syslog-ng can receive messages from the journal and write them to files such as `/var/log/auth.log` or forward them to a remote server.
- auditd is a separate subsystem that records security events defined by audit rules, independent of application logging.

This separation matters: `journalctl` and `auditd` produce different record sets, and a hardened baseline should configure both.

### `journalctl` — reading the journal

```bash
# Syntax: journalctl [OPTIONS] [MATCHES]
# Purpose: query the systemd journal. Privileges: users see their own journal; root sees all.
journalctl                                  # all entries, oldest first

journalctl -b                               # current boot only
journalctl -b -1                            # previous boot
journalctl -u ssh.service -n 50             # last 50 lines from the SSH unit
journalctl -u ssh.service -f                # follow new entries live
journalctl --since '2026-11-23 09:00' --until '2026-11-23 10:00'
journalctl -p err                           # entries at error priority or higher
journalctl _UID=0                           # entries from root processes
journalctl -o verbose                       # full structured fields
journalctl --disk-usage                     # space used by archived journals
```

Important flags: `-u` filters by systemd unit, `-n` limits the number of lines, `-f` follows, `-b` selects a boot, `--since` and `--until` set a time window, `-p` filters by priority, and `-o` chooses output format.

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ journalctl -u ssh.service -n 5 --no-pager
Nov 23 09:14:02 ubuntu-lab-01 sshd[612]: Server listening on 0.0.0.0 port 22.
Nov 23 09:15:31 ubuntu-lab-01 sshd[918]: Accepted publickey for labuser from 192.168.56.20 port 54321 ssh2: ED25519 SHA256:labfingerprint
Nov 23 09:16:02 ubuntu-lab-01 sshd[918]: pam_unix(sshd:session): session opened for user labuser by (uid=0)
```

Possible errors: `No journal files were found` means journald is not storing persistently; set `Storage=persistent` in `/etc/systemd/journald.conf`. `Hint: You are currently not seeing messages from other users` means elevated rights are needed for a full view. Verification: a deliberate `sudo systemctl restart ssh.service` should appear as a new entry.

### rsyslog and forwarding

rsyslog reads journal messages and routes them according to `/etc/rsyslog.conf` and files in `/etc/rsyslog.d/`. A typical configuration writes authentication messages to `/var/log/auth.log` and forwards a copy to a central collector.

```bash
# Purpose: inspect where auth messages go and restart rsyslog after edits.
sudo grep -R 'auth' /etc/rsyslog.conf /etc/rsyslog.d/
sudo systemctl restart rsyslog
sudo systemctl status rsyslog
```

A forwarding rule using UDP or TCP to a lab collector might look like:

```text
# /etc/rsyslog.d/60-forward.conf (illustrative)
*.* @@192.168.56.50:514
```

`@@` means TCP; a single `@` means UDP. TCP is preferred because it detects delivery failures. Possible errors: a firewall blocking port 514, or DNS resolution failure for the collector; check with `ss -tunp` and the rsyslog status. Security implication: forwarded logs should be encrypted in transit where possible, and the collector should be trusted, because a fake collector could feed misleading records.

Log rotation is handled by `logrotate`, which compresses and removes old files according to `/etc/logrotate.conf`. Retention must satisfy the organisation's policy and any legal requirements, which is a governance decision recorded in [[Security-Policies-and-Procedures]].

## Linux auditing with `auditd`

`auditd` is the Linux auditing daemon. Unlike ordinary logging, auditing is rule-driven and can watch specific files, directories, system calls, and user actions. It is the mechanism behind many CIS and STIG audit-control requirements.

```bash
# Purpose: install, start, and query the audit subsystem. Root required.
sudo apt install auditd
sudo systemctl enable --now auditd

sudo auditctl -s                 # status: enabled, pid, backlog, rate limits
sudo auditctl -l                 # list current rules
sudo aureport --summary          # human-readable summary of audit events
sudo ausearch -k lab-config      # search events tagged with a key
```

Illustrative `auditctl -s` output:

```text
# Example output on Ubuntu 24.04 (illustrative)
enabled 1
failure 1
pid 512
rate_limit 0
backlog_limit 8192
lost 0
backlog 0
```

`enabled 1` means auditing is active; `failure 1` means failures are logged; a rising `lost` counter means events are being dropped, which requires urgent tuning.

Rules are stored in `/etc/audit/rules.d/audit.rules` and loaded at boot. Useful examples:

```bash
# Watch a configuration file for writes and attribute changes, tagged 'lab-config'.
sudo auditctl -w /etc/ssh/sshd_config -p wa -k lab-config

# Watch a directory for changes:
sudo auditctl -w /etc/labapp -p wa -k lab-app-change

# Record all uses of sudo and su by executable path:
sudo auditctl -a always,exit -F path=/usr/bin/sudo -F perm=x -k lab-privilege-use
sudo auditctl -a always,exit -F path=/usr/bin/su -F perm=x -k lab-privilege-use

# Make the rules immutable until reboot (use only after testing):
sudo auditctl -e 2
```

Explanation: `-w` adds a filesystem watch, `-p wa` selects write and attribute changes, `-k` attaches a searchable key, `-a always,exit` appends a syscall rule at exit, `-F path=` and `-F perm=x` narrow it to execution of a specific file, and `-e 2` locks the configuration.

Illustrative verification with `ausearch`:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ sudo ausearch -k lab-config | tail -5
time->Mon Nov 23 09:42:11 2026
type=CONFIG_CHANGE msg=audit(1763890931.442:88): auid=1000 ses=3 op=add_rule key="lab-config" list=4 res=1
----
time->Mon Nov 23 09:44:03 2026
type=SYSCALL msg=audit(1763891043.110:94): arch=c000003e syscall=257 success=yes exit=3 auid=1000 uid=0 gid=0 ... key="lab-config"
```

The event contains a timestamp, the audit user ID (`auid`) that identifies the original login even after sudo, the effective UID, and the key. That distinction is why audit records are valuable for accountability.

> [!warning]+ Immutable mode and broad syscall rules
>
> `auditctl -e 2` prevents any further rule changes until reboot, and a very broad syscall rule can flood the disk. Test rules in a lab, measure event volume with `aureport`, and only then persist them or lock the configuration. Know how to reboot into a recovery mode before using immutable mode.

Possible errors: `-w` on a path that does not exist fails; after a configuration edit with a text editor that replaces the file rather than modifying it in place, a watch may be lost, so watch the containing directory instead. Verification: touch or edit the watched file in the lab and confirm an event appears in `ausearch`.

## Windows: Event Viewer, audit policy, and `Get-WinEvent`

Windows records events in logs such as Security, System, Application, and the Windows Defender operational channels. Event Viewer (`eventvwr.msc`) is the graphical tool; PowerShell's `Get-WinEvent` is the scriptable one.

```powershell
# Purpose: read the most recent Security log entries.
# Syntax: Get-WinEvent [-LogName <name>] [-FilterHashtable <filter>]
# Privileges: reading the Security log requires administrator or Event Log Readers.
Get-WinEvent -LogName Security -MaxEvents 10 |
    Select-Object TimeCreated, Id, LevelDisplayName, Message

# Filter by event ID: 4624 = successful logon, 4625 = failed logon.
Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4625 } -MaxEvents 20

# Investigate a service-install event (7045 in the System log):
Get-WinEvent -FilterHashtable @{ LogName = 'System'; Id = 7045 } -MaxEvents 10
```

Illustrative output:

```text
# Example output on Windows Server 2022 (illustrative)
TimeCreated         Id LevelDisplayName Message
-----------         -- ---------------- -------
11/23/2026 9:14 AM 4624 Information     An account was successfully logged on.
11/23/2026 9:15 AM 4625 FailureAudit    An account failed to log on.
```

Important event IDs to know: 4624 successful logon, 4625 failed logon, 4634 logoff, 4672 special privileges assigned, 4720 user created, 4732 member added to a privileged group, 7045 service installed, and 1102 audit log cleared. Module 6's [[Windows-Event-Logs]] covers the detection side in depth.

Audit policy determines which events are recorded. Configure it locally in Local Security Policy (`secpol.msc`) under Advanced Audit Policy Configuration, or centrally through Group Policy. Categories include Logon/Logoff, Account Management, Privilege Use, Detailed Tracking, and Object Access. Enable "Audit: Force audit policy subcategory settings" so subcategory settings are honoured.

Inspect audit policy from PowerShell:

```powershell
auditpol /get /category:*
```

Possible errors: `Get-WinEvent` returns "No events were found" when the requested event is not enabled in audit policy; enable the relevant subcategory first. Verification: perform a deliberate logon failure with a dummy account and confirm event 4625 appears.

## Retention, forwarding, and protection

A hardened logging design addresses four questions:

- What is recorded? Defined by audit policy and rules, aligned to the baseline.
- How long is it kept? Retention is set by policy and legal requirements, implemented through log rotation and collector storage.
- Where is it stored? Local logs plus a central collector, so an attacker cannot erase all copies.
- Who can read and change it? Access to log files and the audit configuration must be restricted to administrators and the monitoring system.

Forwarding to a central platform is the key anti-tamper measure. On Windows, the Windows Event Forwarding subsystem can subscribe to events from many hosts; on Linux, rsyslog or an agent ships records. Both depend on working name resolution and time synchronisation, covered in [[Time-Synchronization]].

Log integrity can be strengthened by writing to append-only storage, signing records, or using a write-once repository. These are advanced measures used where logs are evidence, discussed in Module 6 and in the forensics domain.

## Security analysis and common mistakes

Logs are both a detection source and an evidence source. An attacker who gains access will often try to clear logs or stop the logging service, so monitoring the logging pipeline itself is important. Audit rules on the log directory and alerts for service stops are good practice.

Common mistakes:

- Enabling logging but never reviewing or alerting on it.
- Keeping logs only on the host that an attacker can wipe.
- Enabling audit rules so broad that the disk fills and events are lost.
- Forgetting time synchronisation, so events from different hosts cannot be ordered.
- Ignoring `lost` events in `auditctl -s`, which indicates the audit buffer is overflowing.
- Watching a single file with `auditd` when editors replace it atomically.
- Not protecting the audit configuration with file permissions or immutable mode after testing.

## Advanced considerations

Structured logging, where records are emitted as key-value data rather than plain text, makes automated analysis far more reliable. journald's structured fields and Windows Event IDs are examples. High-volume environments use a collector and indexer, with retention tiers that move old records to cheaper storage.

Performance tuning includes choosing appropriate backlog limits, excluding noisy events, and forwarding only security-relevant channels. The goal is complete coverage of important events, not collection of everything.

## Summary

Logging and auditing make a hardened host observable. Use `journalctl` for the systemd journal, rsyslog for routing and forwarding, `auditd` with tagged rules for security-relevant file and privilege events, and Event Viewer or `Get-WinEvent` with audit policy on Windows. Set retention, forward records off-host, protect the logging configuration, and correlate events using reliable time.

## References

- [journalctl(1) manual page](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html) — freedesktop.org, current. Accessed 2026-11-23.
- [auditctl(8) manual page](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: Auditing the system](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/auditing-the-system_security-hardening) — Red Hat, current. Accessed 2026-11-23.
- [Get-WinEvent (Microsoft.PowerShell.Diagnostics)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) — Microsoft Learn, current. Accessed 2026-11-23.
- [Advanced Audit Policy Configuration](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-audit-policy-configuration) — Microsoft Learn, current. Accessed 2026-11-23.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://doi.org/10.6028/NIST.SP.800-92) — NIST, 2006. Accessed 2026-11-23.
