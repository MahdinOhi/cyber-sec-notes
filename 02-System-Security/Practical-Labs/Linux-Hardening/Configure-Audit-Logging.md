---
title: Configure Audit Logging
aliases:
  - Linux auditd Lab
  - Audit Rules Configuration
  - ausearch Evidence Lab
tags:
  - system-security
  - linux-hardening
  - logging
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Configure Audit Logging

> [!info]+ Key idea
>
> Audit logging records security-relevant events such as file changes and privilege use, giving you evidence after an incident. This lab installs and configures `auditd`, adds a rule to watch a sensitive file, generates a test event, and searches the audit log for it.

## Lab Title

Configure Linux Audit Logging with auditd on an Isolated Ubuntu Virtual Machine.

## Objective

By the end of this lab you will be able to explain what the Linux auditing framework records, install and start `auditd`, add a watch rule for a sensitive file, trigger and then find the corresponding event with `ausearch`, produce a summary with `aureport`, and remove the rule cleanly. You will understand the difference between audit records and ordinary application logs.

## Difficulty Level

Intermediate. You will edit system audit rules and restart a service, but every step is reversible and performed in the lab.

## Required Knowledge

Auditing is the systematic recording of events relevant to security, such as who accessed a file or when a privileged command ran. On Linux, the kernel auditing subsystem generates events and the `auditd` daemon writes them to disk. A rule tells the kernel what to watch, for example reads, writes, or permission changes on a path. A watch on `/etc/passwd` is useful because that file defines local accounts and should rarely change. Read [[Logging-and-Auditing]] and [[Time-Synchronization]] first: accurate timestamps make audit evidence meaningful, and [[Host-Logging]] explains how host records support investigations.

## Required Tools

- VirtualBox or VMware Workstation Player.
- An Ubuntu 24.04 LTS VM on a host-only network with a snapshot named `pre-audit-lab`.
- `auditd`, `auditctl`, `ausearch`, and `aureport` (install with `sudo apt install auditd`).
- The dummy account `labuser` with password `Lab-Only-Password-123`.
- A terminal and enough free disk space for audit logs.

## Lab Environment

Use one isolated Ubuntu VM on `192.168.56.0/24`. Only dummy files and accounts are involved. Take the snapshot before installing or changing audit rules. Audit logs can grow quickly, so keep rules narrow in the lab and watch disk usage. Never enable broad audit rules on a production host without capacity planning.

## Network and System Architecture

The diagram shows how an event travels from the kernel to your search command. This data flow is the same on a real host, only the scale differs.

```mermaid
flowchart TD
    ACT["User or process accesses /etc/passwd"]
    KERN["Kernel audit subsystem matches rule"]
    DAEMON["auditd writes /var/log/audit/audit.log"]
    SEARCH["ausearch filters the log"]
    REPORT["aureport summarises events"]
    NTP["Time sync provides accurate timestamps"]
    ACT --> KERN
    KERN --> DAEMON
    DAEMON --> SEARCH
    DAEMON --> REPORT
    NTP --- DAEMON
```

The time-sync input matters: if the VM clock is wrong, event times cannot be correlated with other logs. Check with `timedatectl status` before you begin.

## Safety Requirements

Audit rules affect the kernel and can generate large volumes of log data. Use a single narrow watch rule in this lab, and remove it during cleanup. Ensure `auditd` is running before adding rules, and validate rules with `auditctl` before making them permanent. Keep the snapshot so you can undo any change. Work only inside the isolated VM and do not audit a system you do not own.

## Initial System State

Install and start the auditing service, then confirm its state:

```bash
sudo apt update
sudo apt install -y auditd
sudo systemctl status auditd --no-pager
sudo auditctl -s
```

`apt install auditd` adds the daemon and tools. `systemctl status` confirms it is active. `auditctl -s` reports the audit subsystem status, including whether auditing is enabled. `sudo` is required for all of these. Verification: `auditd` should be active and `auditctl -s` should show `enabled 1`. If installing auditd changes the kernel boot parameters, a reboot may be needed; follow the package output.

## Step-by-Step Procedure

1. Check that time synchronization is active and note the current time.
2. Confirm `auditd` is running and view the current rules with `auditctl -l`.
3. Add a temporary watch rule on `/etc/passwd` for write and attribute-change events.
4. Confirm the rule appears in the active list.
5. Trigger a harmless event by touching a copy of the watched path or by making a dummy change inside the lab, then look for the event.
6. Search the audit log with `ausearch` filtered by file path.
7. Generate a summary report with `aureport`.
8. Make the rule permanent by placing it in a rules file, or keep it temporary and note the difference.
9. Remove the rule and verify no watch remains.

## Commands and Scripts

```bash
# Purpose: confirm time synchronization and current rules.
timedatectl status
sudo auditctl -l
```

`timedatectl status` shows whether the system clock is synchronized; `auditctl -l` lists active rules. A clean VM usually has no custom rules. Knowing the starting list lets you detect exactly what you add.

```bash
# Purpose: add a watch on /etc/passwd for writes and metadata changes.
sudo auditctl -w /etc/passwd -p wa -k lab_passwd_watch
sudo auditctl -l
```

`-w` specifies the path to watch. `-p wa` selects the permissions to record: `w` for write and `a` for attribute changes such as permissions or ownership. `-k` attaches a key string, `lab_passwd_watch`, which makes searching easy. `sudo` is required because audit rules affect the kernel. The second command verifies the rule was accepted. Warning: keep the watch narrow; broad directory watches can flood the log.

```bash
# Purpose: trigger a harmless attribute-change event on the watched file.
sudo touch /etc/passwd
sudo ausearch -k lab_passwd_watch
```

`touch` updates a file's timestamps, which counts as a metadata change and should match the `a` permission in the rule. It does not alter the content of `/etc/passwd`, so it is safe. `ausearch -k` filters records by the key you supplied. If no event appears immediately, wait a few seconds for `auditd` to flush and search again. The output should include a record with the path `/etc/passwd`, a timestamp, and a user or process identifier.

```bash
# Purpose: search by file path and produce a summary.
sudo ausearch -f /etc/passwd
sudo aureport -f --summary | head -20
```

`-f` filters by file name, which is an alternative to the key. `aureport -f --summary` groups file-access events for a high-level view; `head -20` keeps the output readable. These commands read the log stored at `/var/log/audit/audit.log` and require `sudo`.

```bash
# Purpose: make the rule persistent and load it.
echo '-w /etc/passwd -p wa -k lab_passwd_watch' | sudo tee /etc/audit/rules.d/lab-passwd.rules
sudo augenrules --load
sudo auditctl -l
```

Rules in `/etc/audit/rules.d/` are combined by `augenrules` into the active configuration, surviving reboots. `tee` writes the line with root privileges. `augenrules --load` applies all rule files. For this lab the rule is already active from `auditctl`, so persistence is optional; note in your findings whether you kept it. The final command confirms the rule list.

```bash
# Purpose: remove the temporary and persistent rule.
sudo auditctl -D -k lab_passwd_watch
sudo rm -f /etc/audit/rules.d/lab-passwd.rules
sudo auditctl -l
```

`-D` deletes rules; adding `-k` targets only the rule with that key, avoiding removal of unrelated rules. Removing the file prevents the rule from returning after reboot. The final `auditctl -l` should no longer show `lab_passwd_watch`. Verify this before cleanup ends.

## Expected Output

After adding the rule, `auditctl -l` lists a watch on `/etc/passwd` with permissions `wa` and key `lab_passwd_watch`. After `touch`, `ausearch -k lab_passwd_watch` returns at least one event containing the path and a timestamp. `aureport` shows a small count of file events. After deletion, `auditctl -l` no longer shows the rule. Exact record formats differ between audit versions, so treat any example records you write down as illustrative and rely on your own VM output.

## Technical Explanation

Linux auditing is implemented in the kernel. When a system call touches a watched object, the kernel checks the active rules and, on a match, emits a record containing the event type, timestamp, process ID, user identity, and object path. The `auditd` daemon consumes these records from the kernel and writes them to disk. Separating generation (kernel) from storage (daemon) means the kernel can keep emitting events even if the daemon is busy, within buffer limits.

A watch rule has three practical parts: the path, the permission mask, and the key. The mask defines which actions generate records; `r` is read, `w` is write, `x` is execute, and `a` is attribute change. Watches on frequently read files with `r` can produce enormous log volume, so most security watches use `w` and `a`. The key is a label that makes retrieval precise, which is why `ausearch -k` is more reliable than scanning raw text. Persistent rules live in `/etc/audit/rules.d/` and are compiled by `augenrules`; rules added with `auditctl` alone disappear on reboot.

Audit logs differ from ordinary syslog or journal records. Syslog often holds application messages, while audit records focus on security-relevant actions with consistent fields suitable for compliance and investigation. This makes them valuable evidence but also sensitive, because they can reveal user behavior. Protect log files with permissions, ship them to a central collector in real environments, and keep time synchronized so events can be correlated across hosts, as discussed in [[Time-Synchronization]] and [[Endpoint-Telemetry]]. The audit approach here supports the broader controls in [[Logging-and-Auditing]] and [[Security-Objectives-CIA-Triad]] accountability.

## Verification Procedure

Verify that the watch was effective and then fully removed:

```bash
sudo auditctl -l
sudo ausearch -k lab_passwd_watch | tail -5
ls -l /etc/audit/rules.d/lab-passwd.rules 2>/dev/null || echo 'rule file removed'
```

The first command must not list the lab rule after cleanup. The second should still find historical events because deleting a rule does not erase past records; this proves the watch worked. The third should confirm the persistent file is gone. Also run `sudo aureport --summary` to check that the audit service is healthy and producing records. If no events were found before deletion, repeat the trigger step before cleaning up.

## Common Errors

- Adding a watch before confirming `auditd` is running, so events are not written.
- Using `-p r` on a busy path and generating excessive log volume.
- Forgetting `sudo`, which makes `auditctl` and `ausearch` fail with permission errors.
- Expecting `auditctl -D -k` to erase past records; it only removes active rules.
- Not waiting for the daemon to flush, so a just-triggered event is briefly missing.

## Troubleshooting

If `ausearch` returns nothing, check that the rule is listed with `auditctl -l`, confirm the key spelling matches, and retry the `touch` with a short pause. If `auditd` is not active, start it with `sudo systemctl start auditd`. If disk usage grows quickly, remove the rule immediately with the deletion command and check `sudo ausearch -m` for unexpected event types. If `augenrules --load` reports a syntax issue, inspect the rule file for typos and correct it before reloading.

## Security Observations

Audit logging provides accountability, one of the core security objectives, by tying actions to identities and times. A watch on account files is valuable because unauthorized changes there can create persistent backdoor accounts. However, logging is detective, not preventive: it tells you what happened after the fact. Its value depends on logs being complete, time-correct, protected from tampering, and actually reviewed. An unmonitored audit log is merely disk usage. In production you would define abaseline covering authentication, privilege use, and configuration changes, then forward records to a central system as part of [[Logging-and-Auditing]] and [[Configuration-Drift]] monitoring.

## Cleanup Procedure

You already removed the rule above; finish by confirming state and restoring the snapshot:

```bash
sudo auditctl -D -k lab_passwd_watch 2>/dev/null || true
sudo rm -f /etc/audit/rules.d/lab-passwd.rules
sudo ausearch -k lab_passwd_watch | tail -3
```

Verify the rule is absent from `auditctl -l`. Then shut down the VM and restore the `pre-audit-lab` snapshot so the installed audit configuration and generated logs are removed. If you chose to keep auditd installed for other labs, note that decision, but the snapshot restore is the cleanest rollback.

## Questions

1. What is the difference between a rule added with `auditctl` and one in `/etc/audit/rules.d/`?
2. Why do most security watches use `w` and `a` rather than `r`?
3. What does the `-k` key accomplish?
4. Why is time synchronization important for audit evidence?
5. Is audit logging preventive or detective? Explain your answer.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: System Auditing documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9) — Red Hat. Accessed 2026-11-23.
- [auditctl(8) — Linux manual page](https://man7.org/linux/man-pages/man8/auditctl.8.html) — Linux man-pages project. Accessed 2026-11-23.
- [ausearch(8) — Linux manual page](https://man7.org/linux/man-pages/man8/ausearch.8.html) — Linux man-pages project. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
