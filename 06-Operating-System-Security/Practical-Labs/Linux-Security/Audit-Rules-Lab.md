---
title: Audit Rules Lab
aliases:
  - Audit Rules Lab
  - auditd Rule Writing Lab
tags:
  - operating-system-security
  - linux-security
  - auditing
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Audit Rules Lab

> [!info]+ Key idea
>
> The Linux audit subsystem records security-relevant events with precise rules. This lab shows how to write rules for a file and a syscall, load them with `auditctl`, generate a test event, and read the record with `ausearch`.

## Title and Objective

This lab is called Audit Rules Lab. The objective is to understand how `auditd` rules are written and read in a disposable Ubuntu virtual machine. You will add a filesystem watch on a test file, add a syscall rule, trigger both, and locate the resulting records. You will not audit sensitive host paths or collect real credentials.

The theory behind this lab is in [[Linux-Audit-Subsystem]] and [[auditd-OS]]. It supports [[Suspicious-Login-Analysis-Lab]] and [[File-Integrity-Lab]].

## Difficulty

Intermediate. Basic shell skills are enough, and each rule field is explained.

## Learning Outcomes

After you finish this lab you can:

1. Explain what the Linux audit subsystem records and why it is useful.
2. Write a filesystem watch rule with `auditctl` and a key.
3. Write a syscall rule that filters by syscall name.
4. Generate a test event and find it with `ausearch` using the key.
5. Make a rule persistent and verify it after loading.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `audit-vm` with a snapshot named `audit-clean`.
- The `auditd` package installed and running.
- The concept notes [[Linux-Audit-Subsystem]] and [[auditd-OS]].
- Familiarity with syscalls from `06-Operating-System-Security/System-Calls-OS.md` if available.

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `audit-vm`.
- The `auditd` package providing `auditctl`, `ausearch`, and `aureport`.
- Shell tools: `touch`, `cat`, `grep`, and `tail`.
- Hypervisor snapshot support.

## Lab Environment

You work in `~/audit-lab` inside the VM. Rules watch only files you create and a harmless syscall. Take the `audit-clean` snapshot before you add any rule.

The diagram shows the audit event path.

```mermaid
flowchart TD
    A["Rule loaded into the kernel"] --> B["Process performs a matching operation"]
    B --> C["Kernel audit subsystem creates a record"]
    C --> D["auditd writes the record to the log"]
    D --> E["ausearch finds the record by key"]
```

The rule lives in the kernel, so events are generated even if no user space tool is watching at that moment.

## Initial Configuration

Install and confirm `auditd`, then create a test file.

```bash
# Purpose: install and start the audit daemon.
sudo apt update
sudo apt install -y auditd
sudo systemctl status auditd --no-pager

# Purpose: prepare a test file and record the baseline rules.
mkdir -p ~/audit-lab
touch ~/audit-lab/watched.txt
echo "baseline data" > ~/audit-lab/watched.txt
sudo auditctl -l
```

`systemctl status auditd` confirms the daemon is running. `auditctl -l` lists current rules. These steps need `sudo` for installation and rule listing.

If `auditd` is not active, start it with `sudo systemctl start auditd`. If `auditctl -l` reports permission denied, run it with `sudo`.

## Safety Requirements

> [!warning]+ Scoped rules only
>
> Write rules only for files inside `~/audit-lab` inside `audit-vm`. Do not watch `/etc/passwd`, `/etc/shadow`, or system directories in this lab. Do not create a rule that audits every syscall, because it will flood the log and slow the VM. Take the `audit-clean` snapshot before adding rules.

- Use a unique key such as `labwatch` so you can find your events.
- Remove every rule you add during cleanup.
- Do not collect real user data or credentials.
- Restore the snapshot if the VM becomes slow or unresponsive.

## Step-by-Step Procedure

1. Install `auditd` and create the test file as shown above.
2. Verify the daemon is running and record the baseline rule list.
3. Add a watch rule on `watched.txt` with the key `labwatch`.
4. Confirm the rule appears in `auditctl -l`.
5. Read the file to trigger a read event.
6. Find the event with `ausearch -k labwatch`.
7. Add a syscall rule for `openat` with a separate key.
8. Trigger the rule by opening a file and find the record.
9. Add the watch rule to `/etc/audit/rules.d/lab.rules` and reload with `augenrules --load`.
10. Remove all temporary rules and files, then restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `sudo auditctl -w PATH -p r -k KEY` | Watch a path for permissions | `-w` path, `-p` permission set, `-k` key | root | No output; verify with `auditctl -l` |
| `sudo auditctl -l` | List active rules | `-l` list | root | A list of rules with paths, permissions, and keys |
| `sudo ausearch -k labwatch` | Find events by key | `-k` key string | root | Records containing `key="labwatch"` |
| `sudo ausearch -m SYSCALL -ts recent` | Find recent syscall records | `-m` type, `-ts` time | root | SYSCALL records with syscall names |
| `sudo auditctl -a always,exit -F arch=b64 -S openat -k labopen` | Add a syscall rule | `-a` action and list, `-F` filter, `-S` syscall | root | No output; errors if the syscall name is wrong |
| `sudo auditctl -d RULE` | Delete a rule | `-d` delete by rule text | root | No output |
| `sudo auditctl -D` | Delete all rules | `-D` flush rules | root | `All rules removed` — destructive, lab only |
| `sudo augenrules --load` | Load persistent rules from files | `--load` reload | root | No output on success |
| `sudo aureport -k` | Summarise events by key | `-k` key report | root | A table of keys and event counts |

A small script adds one watch rule and finds its event. Save it as `~/audit-lab/lab-audit.sh`.

```bash
#!/bin/bash
# Purpose: add a scoped audit watch and display the matching event.
# Authorized lab use only, inside audit-vm.
set -euo pipefail
target="$HOME/audit-lab/watched.txt"
sudo auditctl -w "$target" -p r -k labwatch
echo "Rule list:"
sudo auditctl -l | grep labwatch
echo "Trigger the rule by reading the file:"
cat "$target"
echo "Matching audit event:"
sudo ausearch -k labwatch | tail -12
```

Run it with `bash ~/audit-lab/lab-audit.sh`. The permissions `-p r` mean read access; other letters are `w` write, `x` execute, and `a` attribute change.

## Expected Output

Illustrative `auditctl -l` entry:

```text
-w /home/labuser/audit-lab/watched.txt -p r -k labwatch
```

Illustrative `ausearch -k labwatch` record:

```text
time->Wed Nov 25 12:10:00 2026
type=SYSCALL msg=audit(1764031000.200:120): arch=c000003e syscall=257 success=yes
exe="/usr/bin/cat" key="labwatch"
type=PATH msg=audit(1764031000.200:120): name="/home/labuser/audit-lab/watched.txt"
```

Illustrative `aureport -k` excerpt:

```text
Key            Event Count
labwatch       3
```

Timestamps, syscall numbers, and event counts are illustrative. Your VM will show its own values.

## Technical Explanation

The audit subsystem is part of the kernel. Rules loaded with `auditctl` tell it which operations to record. A filesystem watch with `-w` monitors a path for the permissions listed after `-p`. A syscall rule with `-a always,exit` records a syscall when it exits, and filters narrow it to an architecture, a user, or a syscall name.

Every rule can carry a key with `-k`. The key appears in the record as `key="labwatch"`, which makes events easy to find with `ausearch -k`. This is why a unique key matters in a lab and in production.

The daemon `auditd` writes records to `/var/log/audit/audit.log`. A single logical event can produce several records with the same timestamp and serial number, such as a SYSCALL record and a PATH record. Reading them together gives the full picture of which process accessed which path.

Rules added with `auditctl` are lost on reboot. Persistent rules live in `/etc/audit/rules.d` and are loaded by `augenrules` or by `auditd` at startup. Always verify with `auditctl -l` after a reload, because a syntax error in a rules file may prevent some rules from loading.

## Security Analysis

Auditing provides evidence. It answers who did what, when, and to which object. This is valuable for detecting unauthorized access, investigating incidents, and meeting compliance requirements. A well-designed rule set focuses on sensitive files, privilege changes, and security-relevant syscalls.

The main risk is volume. A rule that is too broad fills the log, slows the system, and hides important events in noise. This is why the lab uses one test file and one syscall. In production, rules are planned around specific assets and reviewed for their event rate.

Detection uses the records themselves. A key that produces events at an unusual time or from an unexpected process is a signal. Correlating audit events with authentication logs strengthens the conclusion. Tools such as `aureport` summarise activity by key, user, or syscall.

Mitigation is to keep rules targeted, protect the audit log from modification, and forward events to a central collector. Limitations include the fact that auditing records an operation but does not prevent it, that some syscalls behave differently across architectures, and that a compromised root account can alter local rules. Combining audit with file integrity monitoring and central logging addresses these gaps.

## Verification

- `sudo auditctl -l` shows the watch rule with the key `labwatch`.
- Reading `watched.txt` produces a record found by `sudo ausearch -k labwatch`.
- The SYSCALL record names `cat` as the executable and the watched file in a PATH record.
- A second syscall rule with key `labopen` produces a record when a file is opened.
- After `sudo augenrules --load`, `auditctl -l` still lists the persistent rule.
- After cleanup, `sudo auditctl -l` matches the baseline and no `lab` keys remain.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `auditctl -l` returns permission denied | Missing root privileges | Prefix with `sudo` inside the VM |
| No event found by key | Rule not loaded or wrong key spelling | Check `auditctl -l` and recheck the key string |
| `auditctl` reports error adding rule | Unsupported option or wrong syscall name | Verify the option and syscall on this kernel |
| The log has no records | `auditd` not running | Start with `sudo systemctl start auditd` |
| `augenrules --load` drops the rule | Syntax error in the rules file | Check the file and reload, then verify with `auditctl -l` |
| The VM slows down | A rule is too broad | Remove it with `sudo auditctl -D` in the lab and restore the snapshot |

## Cleanup

1. Delete the temporary rules with `sudo auditctl -D` if this VM had no baseline rules, or remove them individually with `sudo auditctl -d`.
2. Delete the persistent rules file with `sudo rm -f /etc/audit/rules.d/lab.rules` and reload with `sudo augenrules --load`.
3. Confirm `sudo auditctl -l` matches the baseline.
4. Delete the workspace with `rm -rf ~/audit-lab`.
5. Shut down `audit-vm` and restore the `audit-clean` snapshot.

## Review Questions

1. What information does an audit rule key provide?
2. What is the difference between a watch rule and a syscall rule?
3. Why do a SYSCALL record and a PATH record share a serial number?
4. Why must rules be verified after `augenrules --load`?
5. Name one risk of an overly broad audit rule.

## References

- [auditctl(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/auditctl.8.html), current. Accessed 2026-11-25.
- [ausearch(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/ausearch.8.html), current. Accessed 2026-11-25.
- [audit.rules(7) — Linux man-pages project](https://man7.org/linux/man-pages/man7/audit.rules.7.html), current. Accessed 2026-11-25.
- [Linux Audit documentation — Linux Audit Project](https://github.com/linux-audit/audit-documentation), current. Accessed 2026-11-25.
- [Red Hat System Auditing guide — Red Hat](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/security_hardening/auditing-the-system), version 9. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, Audit and Accountability family — NIST](https://doi.org/10.6028/NIST.SP.800-53r5), 2020. Accessed 2026-11-25.
