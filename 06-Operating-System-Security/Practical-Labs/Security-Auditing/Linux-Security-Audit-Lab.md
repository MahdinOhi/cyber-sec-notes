---
title: Linux Security Audit Lab
aliases:
  - Linux Host Audit Lab
  - Bash Security Audit Exercise
tags:
  - operating-system-security
  - security-auditing
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Security Audit Lab

> [!info]+ Key idea
>
> A Linux security audit turns a list of expectations into shell commands that collect evidence. In this lab you write a small Bash script that checks accounts, permissions, SSH, firewall, audit, and patch state, then classify each finding and explain what the check does not prove.

## Title and Objective

This lab is titled "Auditing a Linux host with shell scripts". Its objective is to build a repeatable first-pass audit. You will create a script that runs read-only checks, save its output as a report, and separate hard findings from items that need human review.

By the end of this lab you will be able to:

1. List the main areas covered by a first-pass Linux security audit.
2. Write Bash checks for privileged accounts, weak password storage, and risky file permissions.
3. Inspect SSH configuration, firewall state, and audit daemon status.
4. Classify findings as pass, fail, or review.
5. Explain why a scripted audit is a starting point, not a compliance certificate.

The theory behind this lab is in [[Linux-Security-Configuration-Audit]], [[Linux-Capability-Audit-Script]], [[Linux-Permission-Audit-Script]], and [[Lynis]].

## Difficulty

Intermediate. The Bash is simple, but interpreting findings needs care.

## Learning Outcomes

After this lab you can run a consistent audit on a lab VM, explain each check's purpose and limits, produce a structured report, and recommend follow-up work without overstating what the script proved.

## Prerequisites

- An Ubuntu 24.04 LTS VM with snapshot support.
- Bash, `find`, `awk`, `grep`, and `sudo` inside the VM.
- Optional: `lynis` for comparison, installed only inside the VM.
- Completion of [[Linux-Permissions-Lab]] in Chapter 7 is helpful.

## Required Tools

| Tool | Purpose | Check command |
|---|---|---|
| `awk` | Parse colon-separated account files | `awk --version` |
| `find` | Search files by permission bits | `find --version` |
| `systemctl` | Check service state | `systemctl is-active auditd` |
| `sysctl` | Read kernel hardening values | `sysctl kernel.randomize_va_space` |
| `apt` | List available updates | `apt list --upgradable` |
| `lynis` | Optional independent audit comparison | `command -v lynis` |

All tools except `lynis` are present in a standard Ubuntu installation.

## Lab Environment

> [!warning+] Read-only audit in a VM
>
> Take a snapshot named `linuxaudit-clean`. The script reads files and does not change configuration. Some checks need `sudo` to read shadow or firewall data. Do not run the script against the host, and do not publish the report outside the lab because it may contain account names and paths. All output shown is illustrative and was not generated in the writing environment.

Create `~/oslabs/linux-audit` for the script and report.

## Initial Configuration

Prepare the workspace and confirm tools:

```bash
# Purpose: create the directory and verify the audit commands are present.
mkdir -p ~/oslabs/linux-audit
cd ~/oslabs/linux-audit
for tool in awk find grep systemctl sysctl apt; do command -v "$tool"; done
id
```

## Safety Requirements

- Run the script only inside the VM.
- Use `sudo` only for checks that need it; do not edit files with the script.
- Do not store passwords or full shadow hashes in the report.
- Mark uncertain findings as review instead of forcing a pass or fail.
- Treat all sample findings and counts as illustrative.

## Step-by-Step Procedure

1. Create `audit_linux.sh` from the Commands and Scripts section.
2. Make it executable with `chmod +x audit_linux.sh`.
3. Run it with `sudo ./audit_linux.sh > audit-report.txt`.
4. Review each section and classify findings.
5. Confirm which checks require root and what happens when they are run without it.
6. Compare one finding with the raw source file to verify the script parsed it correctly.
7. If `lynis` is available, run a quick audit and compare the coverage of the two tools.
8. Choose one finding and describe safe remediation without applying it.
9. Explain how to store reports over time to detect drift.
10. Remove reports containing sensitive account data during cleanup.

## Commands and Scripts

Save this as `audit_linux.sh`:

```bash
#!/usr/bin/env bash
# Purpose: read-only first-pass Linux security audit for an isolated lab VM.

echo "=== Privileged accounts ==="
awk -F: '$3 == 0 {print $1}' /etc/passwd

echo "=== Accounts with empty password field ==="
sudo awk -F: '($2 == "") {print $1}' /etc/shadow

echo "=== World-writable files in /etc and /home ==="
find /etc /home -xdev -type f -perm -0002 -print 2>/dev/null | head -n 20

echo "=== Set-user-ID files in /usr/bin and /usr/sbin ==="
find /usr/bin /usr/sbin -xdev -type f -perm -4000 -print 2>/dev/null | head -n 20

echo "=== Active sudoers entries ==="
sudo grep -vE '^#|^$' /etc/sudoers /etc/sudoers.d/* 2>/dev/null

echo "=== SSH hardening values ==="
sudo grep -E '^\s*(PermitRootLogin|PasswordAuthentication|PubkeyAuthentication)' \
  /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf 2>/dev/null

echo "=== Firewall ruleset summary ==="
sudo nft list ruleset 2>/dev/null | head -n 20 || sudo ufw status 2>/dev/null

echo "=== Audit daemon state ==="
systemctl is-active auditd 2>/dev/null || echo "auditd not active"

echo "=== Address randomisation mode ==="
sysctl kernel.randomize_va_space

echo "=== Available updates ==="
apt list --upgradable 2>/dev/null | tail -n 10
```

Run with `sudo bash audit_linux.sh > audit-report.txt`. The script uses `head` to limit noisy output from file searches.

## Expected Output

Illustrative report excerpt:

```text
=== Privileged accounts ===
root
=== Accounts with empty password field ===
=== World-writable files in /etc and /home ===
=== Set-user-ID files in /usr/bin and /usr/sbin ===
/usr/bin/passwd
/usr/bin/sudo
/usr/bin/chfn
=== Active sudoers entries ===
root ALL=(ALL:ALL) ALL
%sudo ALL=(ALL:ALL) ALL
=== SSH hardening values ===
PermitRootLogin prohibit-password
PasswordAuthentication yes
=== Firewall ruleset summary ===
table inet filter {
...
=== Audit daemon state ===
active
=== Address randomisation mode ===
kernel.randomize_va_space = 2
=== Available updates ===
...
```

The empty result for accounts with an empty password field is a pass, not a missing check. The presence of `sudo` and `passwd` as set-user-ID binaries is normal and should be compared with a known-good list rather than treated as a finding by itself.

## Technical Explanation

The script demonstrates the basic audit loop: choose a control, collect the value from an authoritative source, and compare it with an expectation. `/etc/passwd` lists accounts and numeric identifiers. An unexpected account with UID zero has full privilege. `/etc/shadow` holds password hashes and expiry fields; an empty password field means no password, which is a serious finding.

Permission checks use `find` with permission expressions. `-perm -0002` matches any file with the world-writable bit. `-perm -4000` matches files with the set-user-ID bit. These are candidates for review, not automatic failures, because some system tools require those bits.

Service and kernel checks widen the audit beyond files. `systemctl is-active auditd` shows whether audit logging is running. `sysctl kernel.randomize_va_space` shows the address randomisation mode. `apt list --upgradable` reveals pending patches, which is a patch-management finding rather than a local configuration issue.

```mermaid
flowchart TD
    A["Audit scope defined"] --> B["Collect account evidence"]
    A --> C["Collect file permission evidence"]
    A --> D["Collect service and kernel evidence"]
    B --> E["Compare with expectations"]
    C --> E
    D --> E
    E --> F["Pass, fail, or review"]
    F --> G["Report and track remediation"]
```

## Security Analysis

A first-pass script is valuable because it is consistent and cheap to run. It cannot replace a full audit framework because it does not understand system role, business context, or compensating controls. A set-user-ID binary on a general workstation may be suspicious, while the same binary on a dedicated authentication server may be expected. Findings must be interpreted.

False positives are common. World-writable files under a temporary directory are normal. Disabled accounts with old password hashes are not an active risk. False negatives also occur: a rootkit can hide files from user-space tools. Defence in depth means combining scripted checks with package integrity verification, audit logs, and endpoint telemetry.

Report handling matters. An audit report can reveal account names, home directory paths, and configuration weaknesses. Store it with limited permissions, delete it after assessment, and never send it to an untrusted location. Over time, archived reports support drift detection by showing which settings changed.

## Verification

- The script runs to completion without syntax errors.
- Each section header appears in the report.
- The privileged account check lists `root` and no unexpected UID zero account.
- The set-user-ID list contains familiar system binaries.
- SSH settings are shown from the active configuration files.
- The audit daemon state is reported.
- The randomisation value matches the expected mode for the VM.
- Findings are classified with reasons rather than copied blindly.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `awk: permission denied` on `/etc/shadow` | Script run without root | Run with `sudo bash audit_linux.sh` |
| `nft: command not found` | nftables not installed | The script falls back to `ufw status`; install nftables only in the VM |
| Set-user-ID list is empty | Search path differs on this distribution | Extend the `find` paths after checking `echo $PATH` |
| SSH values are missing | Configuration uses a different include directory | Inspect `/etc/ssh/sshd_config` for `Include` lines |
| `apt list` is slow | Package index not refreshed | Wait, or skip the update section in the lab report |
| Too many world-writable files | Search includes noisy directories | Keep the scope to `/etc` and `/home` as shown |

## Cleanup

1. Remove the report and script: `rm -rf ~/oslabs/linux-audit`.
2. Confirm no `sudo` credentials are cached that you wish to retain: `sudo -k`.
3. Shut down the VM and restore the `linuxaudit-clean` snapshot.
4. Keep only your written findings and classification table.

## Review Questions

1. Why is an unexpected UID zero account a serious finding?
2. Why are set-user-ID files candidates for review rather than automatic failures?
3. What does `systemctl is-active auditd` prove and what does it not prove?
4. How can archived reports help detect configuration drift?
5. Name one false positive and one false negative in scripted auditing.
6. Why should audit reports be treated as sensitive data?

## References

- [Lynis auditing tool — CISOfy](https://cisofy.com/lynis/) — CISOfy, current. Accessed 2026-11-25.
- [CIS Benchmarks for Linux — Center for Internet Security](https://www.cisecurity.org/cis-benchmarks) — CIS, current. Accessed 2026-11-25.
- [find(1) — Linux man-pages](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [shadow(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [sshd_config(5) — Linux man-pages](https://man7.org/linux/man-pages/man5/sshd_config.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, CA-7 Continuous Monitoring](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020. Accessed 2026-11-25.
