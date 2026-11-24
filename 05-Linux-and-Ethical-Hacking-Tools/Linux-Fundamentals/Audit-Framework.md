---
title: Audit Framework
aliases:
  - Linux audit framework
  - auditd
tags:
  - linux
  - security
  - logging
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Audit Framework

> [!info]+ Key idea
> The Linux audit framework is a kernel facility that records security-relevant events independently of application logs. Rules installed with `auditctl` tell the kernel what to watch, and `ausearch` queries the resulting records. Because it observes syscalls and file access in the kernel, it still produces evidence when an application tries to hide its actions.

## Fundamentals: why application logs are not enough

An application can choose what it logs, and an attacker who compromises that application can delete or forge its logs. The audit framework runs in the kernel, so it records events even when the application is malicious or crashed.

The framework was designed to support compliance requirements such as those in Common Criteria and PCI DSS. It provides records for authentication, authorisation, file access, system calls, and configuration changes.

The main components are:

- Kernel audit subsystem receives events from instrumented code paths and writes records.
- `auditd` is the user-space daemon that receives records from the kernel via netlink and writes them to `/var/log/audit/audit.log`.
- `auditctl` manages runtime rules and the daemon state.
- `ausearch` queries logs with filters.
- `aureport` produces summaries.
- `autrace` traces the syscalls of a single process for analysis.
- `audit.rules` in `/etc/audit/rules.d/` holds persistent rules loaded at boot.

> [!important]+ Audit is not the same as syslog
> syslog and the systemd journal store messages produced by applications and the kernel. The audit subsystem stores structured records produced by kernel instrumentation with fields such as syscall, user, process, and object. Use both; see [[Linux-Logging]].

## Technical internals: records, rules, and loginuid

### Record structure

An audit record is a line of space-separated fields. A typical syscall record includes:

```text
type=SYSCALL msg=audit(1699999999.123:456): arch=c000003e syscall=2 success=no exit=-13 a0=... pid=1234 uid=0 comm="cat" key="identity"
```

Interpretation:

- `type` identifies the record class, such as `SYSCALL`, `USER_AUTH`, `AVC`, or `CONFIG_CHANGE`.
- `msg=audit(timestamp:serial)` ties related records together. The serial lets you reconstruct one event from multiple lines.
- `arch` is the architecture identifier; `c000003e` means x86-64.
- `syscall` is the syscall number; `2` is `open` on x86-64.
- `success` and `exit` show the outcome and error code.
- `pid`, `uid`, and `comm` identify the actor.
- `key` is a label assigned by the rule that generated the record.

### Rule types

Audit rules fall into three groups:

- File system watches use `-w path -p permissions -k key`. Permissions are `r`, `w`, `x`, and `a` for attribute changes.
- Syscall rules use `-a action,list -S syscall -F field=value -k key`. The action is usually `always`; the list is often `exit`.
- Control rules set behaviour such as `-e 1` to enable auditing, `-f 1` to set the failure flag, and `-b` to set the backlog buffer size.

Examples of syscall rule fields include `-F arch=b64`, `-F uid=0`, `-F euid=0`, `-F path=/etc/shadow`, and `-F exit=-EACCES`.

### loginuid and sessionid

The audit framework assigns a login user identifier, abbreviated loginuid or `auid`, at login. It remains with the process across `sudo` and other privilege changes. This is crucial: a record can show both the original logged-in user and the effective UID at the time of the action.

```bash
cat /proc/self/loginuid
sudo cat /proc/self/loginuid
```

The value is typically the UID of the user who logged in, not zero, even after `sudo`.

### Rule ordering and architecture

Syscall numbers differ between architectures. Rules that use `-S` should include an architecture filter such as `-F arch=b64` and, where needed, a separate `-F arch=b32` rule. Use `ausearch -i` to decode numbers into readable names.

## Security analysis: tampering and detection gaps

Audit-related attack scenarios include the following.

The daemon is stopped. An attacker with root can run `systemctl stop auditd`, after which no new records reach the log. Detection uses `systemctl status auditd` and `auditctl -s`. Remediation restarts the daemon and alerts on service stops. Setting `-f 2` in audit rules causes the kernel to panic on certain failures, which is a strong but disruptive measure.

Rules are removed at runtime. `auditctl -D` deletes all rules. Detection uses `auditctl -l` compared with a baseline. Remediation reloads rules from `/etc/audit/rules.d/` and restricts who may execute `auditctl`.

Auditing is disabled at boot with `audit=0` on the kernel command line. Detection uses `cat /proc/cmdline` and `auditctl -s`. Remediation removes the parameter from the bootloader configuration and verifies after reboot.

Logs are deleted. An attacker with root may truncate `/var/log/audit/audit.log`. Detection uses file integrity monitoring and remote log shipping. Remediation forwards records to a separate collector so local deletion does not destroy evidence.

Rules are too narrow. A common mistake is watching `/etc/passwd` but not `/etc/passwd-` or `/etc/shadow`. Detection uses a coverage review against a baseline such as the CIS benchmark. Remediation adds the missing watches.

> [!warning]+ Authorized practice only
> Audit tampering tests belong in a disposable virtual machine. Do not stop auditd or delete logs on a shared or production system. Use synthetic accounts and files, and never collect real user credentials during exercises.

### Detection engineering with audit

A practical baseline rule set for a lab host:

```bash
sudo auditctl -e 1
sudo auditctl -w /etc/passwd -p wa -k identity
sudo auditctl -w /etc/shadow -p wa -k identity
sudo auditctl -w /etc/group -p wa -k identity
sudo auditctl -w /etc/sudoers -p wa -k scope
sudo auditctl -w /etc/sudoers.d/ -p wa -k scope
sudo auditctl -w /etc/ssh/sshd_config -p wa -k ssh_config
sudo auditctl -a always,exit -F arch=b64 -S setuid,setgid -k privilege
sudo auditctl -a always,exit -F arch=b64 -S unshare,setns -k namespace_change
```

Each `-w` watches a file or directory for writes and attribute changes. The `-a` rules log specific syscalls with a shared key.

Watch the watchers:

```bash
sudo auditctl -w /usr/sbin/auditctl -p x -k audit_tamper
sudo auditctl -w /etc/audit/rules.d/ -p wa -k audit_tamper
sudo ausearch -k audit_tamper -i
```

## Practical: configuring and querying audit

Commands assume Ubuntu 24.04 or RHEL 9 with `auditd` installed. Install on Debian-family systems with:

```bash
sudo apt-get install -y auditd audispd-plugins
```

On RHEL-family systems it is installed and enabled by default.

### Check status and rules

```bash
sudo auditctl -s
sudo auditctl -l
systemctl status auditd
```

`auditctl -s` reports whether auditing is enabled, the backlog, and failure flag. `auditctl -l` lists active rules. A status of `enabled 0` means no events are being recorded.

### Persist rules

Place persistent rules in `/etc/audit/rules.d/hardening.rules`:

```text
-e 1
-f 1
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k scope
-a always,exit -F arch=b64 -S setuid,setgid -k privilege
```

Apply with:

```bash
sudo augenrules --load
sudo auditctl -l
```

`augenrules` concatenates all `.rules` files in the directory and loads them. The `-f 1` setting enables failure mode; `-f 2` triggers a kernel panic on failure and should be used only with careful operational planning.

### Generate and query events

Make a harmless change in the lab:

```bash
sudo touch /etc/passwd-lab-audit-test
sudo useradd -m labaudituser
sudo passwd labaudituser
```

Then query with the assigned key:

```bash
sudo ausearch -k identity -i
sudo ausearch -k identity -ts recent
sudo aureport -k
sudo aureport -au --summary
```

`ausearch -k` filters by key and `-i` decodes identifiers. `-ts recent` limits to events since the last `ausearch` checkpoint. `aureport -k` summarises events by key, and `aureport -au` summarises authentication reports.

Clean up the lab account with:

```bash
sudo userdel -r labaudituser
sudo rm -f /etc/passwd-lab-audit-test
```

### Search by user, syscall, or file

```bash
sudo ausearch -ua 1000 -i
sudo ausearch -sc setuid -i
sudo ausearch -f /etc/shadow -i
sudo ausearch -m USER_AUTH,USER_ACCT -ts today
```

`-ua` filters by audit user ID, `-sc` by syscall, `-f` by filename, and `-m` by record type. These searches are the bread and butter of audit-based investigations.

### Trace one command

```bash
sudo autrace /usr/bin/id
sudo ausearch -p $(pgrep -n auditctl) -i
```

`autrace` adds temporary rules, runs the command, then removes the rules. It is useful for learning which syscalls a program uses. Use it only in a lab because it changes live rules briefly.

### Check shipped logs from the journal

```bash
sudo journalctl -t audit --since today | head -n 40
```

When `auditd` is not running, the kernel may route records to the systemd journal instead. This is common in containers. Check both locations before concluding that auditing is absent.

> [!tip]+ Use keys consistently
> A short, stable set of keys such as `identity`, `scope`, `privilege`, and `firewall_change` makes `ausearch` fast and reports readable. Avoid one key per rule unless there is a specific need.

## Advanced: remote forwarding and performance

The audit dispatcher `audispd` can forward records to a remote collector. On modern systems this is configured through plugins in `/etc/audit/plugins.d/`. Remote forwarding is important because a compromised host cannot delete evidence already stored elsewhere.

Events can be filtered before the log using `exclude` rules:

```text
-a never,exit -F arch=b64 -S stat -F exe=/usr/bin/labmonitor
```

Use exclusions sparingly. Over-aggressive filtering creates blind spots that attackers can exploit.

Performance depends on event volume. Broad syscall rules on busy hosts can flood the kernel backlog, causing dropped records counted in `/proc/sys/kernel/audit_backlog_limit` and auditd warnings. Start with file watches and high-value syscalls, measure with `aureport`, then expand selectively.

> [!note]+ Distribution differences
> RHEL, Fedora, and their derivatives enable `auditd` by default and integrate it with SELinux AVC logging. Debian and Ubuntu ship `auditd` as an optional package and rely more on the systemd journal for general logging. Kali Linux normally does not run `auditd`. Command syntax is the same, but the daemon may need installing and enabling on Debian-family hosts.

## Summary

The Linux audit framework records kernel-level events for identity changes, privilege use, file modification, and syscall activity. `auditctl` manages runtime rules, persistent rules live in `/etc/audit/rules.d/`, and `ausearch` and `aureport` query and summarise records. Use keys consistently, filter by architecture where syscalls are involved, and remember the loginuid when tracing actions through `sudo`. Watch for the daemon being stopped, rules being cleared, boot parameters disabling audit, logs being deleted, and narrow rule coverage. Forward records off-host in any environment where evidence integrity matters.

## Worked example: reconstruct an event from multiple records

A single action often produces several audit records with the same event serial. Learning to correlate them is more useful than memorising individual fields.

Create a test event in the lab:

```bash
sudo useradd -m labtrace
sudo usermod -aG sudo labtrace
sudo -u labtrace sudo id
```

Purpose: generate a privilege escalation chain with a clear start and end. Then query by the login user:

```bash
sudo ausearch -ua labtrace -i --start today | head -n 60
```

`ausearch -ua` accepts a username as well as a numeric ID when `-i` is used. Look for `USER_AUTH`, `USER_ACCT`, `USER_CMD`, and `SYSCALL` records. Records that share the same `msg=audit(timestamp:serial)` prefix belong to one event.

Narrow to changes of effective UID:

```bash
sudo ausearch -m SYSCALL -x sudo -i --start today
sudo aureport -x --summary
```

`aureport -x` summarises executed commands and is useful for spotting unusual binaries. A report dominated by a single process during a quiet period deserves attention.

Clean up:

```bash
sudo userdel -r labtrace
```

### Reading the loginuid

The audit loginuid survives privilege changes. Demonstrate it:

```bash
id -u
cat /proc/self/loginuid
sudo cat /proc/self/loginuid
```

The first value is the ordinary user, while the loginuid stays the same before and after `sudo`. In an investigation this distinguishes the human account from the privileged process that performed an action.

## Troubleshooting audit coverage

No records appear after a rule is added. Possible causes are that `auditd` is not running, auditing is disabled with `-e 0`, or the rule uses a syscall that does not exist on that architecture. Check `auditctl -s`, `auditctl -l`, and `systemctl status auditd`.

Records appear but lack keys. This happens when a different rule matched first. Review rule order with `auditctl -l` and make keys unique.

The backlog grows and records are dropped. Reduce rule breadth, exclude noisy benign events with an `exclude` rule, and confirm that the disk is not full.

Rules disappear after reboot. Persistent rules must be in `/etc/audit/rules.d/` and loaded by `augenrules`. Runtime rules added with `auditctl` are lost on reboot by design.

> [!note]+ Distribution differences
> RHEL, Fedora, and derivatives enable auditd and integrate SELinux AVC records by default. Debian and Ubuntu ship auditd as an optional package. Kali commonly has no audit daemon. The rule syntax is identical, but the service may need installing and enabling first.

## Comparison with other evidence sources

| Source | Produced by | Strength | Limitation |
|---|---|---|---|
| Audit records | Kernel instrumentation | Structured, hard to forge locally | Requires rule design |
| systemd journal | Services and kernel messages | Rich operational context | Programs control their own messages |
| Application logs | Applications | Domain-specific detail | Can be altered by the application |
| Shell history | Shell | Quick user-action overview | Easily edited and not authoritative |
| eBPF tracing | User-space probes | Flexible, low overhead | Requires privileges and tooling |

Use audit for security decisions, the journal for operational context, and application logs for detail. Correlate timestamps across all three.

## Common mistakes checklist

- Adding audit rules with `auditctl` and expecting them to survive reboot. Persistent rules must live in `/etc/audit/rules.d/` and be loaded by `augenrules`.
- Writing syscall rules without an architecture filter. On a mixed 32-bit and 64-bit host, `arch=b64` rules miss 32-bit processes.
- Watching a directory but forgetting trailing slash behaviour. A watch on `/etc/sudoers.d` and a watch on `/etc/sudoers.d/` can behave differently for files created directly in the directory.
- Assuming every event carries a key. Unkeyed events still exist and must be found by type with `ausearch -m`.
- Storing audit logs only on the host. An attacker with root can remove them; forward them to a separate collector.
- Treating a quiet audit log as proof of safety. A quiet log may mean no rules are loaded, so check `auditctl -l` first.

A compact health check combines the important state checks:

```bash
systemctl is-active auditd
auditctl -s | head -n 4
auditctl -l | wc -l
ausearch -m CONFIG_CHANGE -ts recent -i | tail -n 5
```

A non-zero rule count plus an enabled status is the minimum acceptable state on a host that claims to be audited.

## References

- [Linux audit framework documentation](https://docs.kernel.org/security/audit.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [auditctl man page](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [ausearch man page](https://man7.org/linux/man-pages/man8/ausearch.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Red Hat auditing documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/auditing-the-system) — Red Hat, RHEL 9. Accessed 2026-11-25.
- [Ubuntu auditd documentation](https://documentation.ubuntu.com/server/how-to/security/auditd/) — Canonical, current. Accessed 2026-11-25.
- [CIS Distribution Independent Linux Benchmark](https://www.cisecurity.org/benchmark/distribution_independent_linux) — Center for Internet Security, current. Accessed 2026-11-25.
- [NIST SP 800-92 Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST, 2006. Accessed 2026-11-25.
- [MITRE ATT&CK T1562.001 Impair Defenses Disable or Modify Tools](https://attack.mitre.org/techniques/T1562/001/) — MITRE, current. Accessed 2026-11-25.
