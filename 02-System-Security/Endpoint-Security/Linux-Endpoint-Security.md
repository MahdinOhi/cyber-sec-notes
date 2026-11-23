---
title: Linux Endpoint Security
aliases:
  - Linux Endpoint Protection
  - Linux Host Security Tools
tags:
  - system-security
  - endpoint-security
  - linux
  - auditing
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Linux Endpoint Security

> [!info]+ Key idea
>
> Linux endpoint security is a collection of independent controls rather than one product: antivirus scanning with ClamAV, rootkit checks, audit logging, mandatory access control with AppArmor or SELinux, systemd hardening, package integrity verification, and, in enterprises, an EDR agent. Their strength is transparency and composability; their weakness is that you must configure and verify each one yourself.

## The Linux control stack

The layers correspond to the detection pipeline in [[Malware-Detection-Fundamentals]]:

- Prevention at execution: AppArmor, SELinux, systemd sandboxing, and application allow-listing.
- Prevention at delivery: ClamAV scanning of files and mail, plus SmartScreen-like reputation is largely absent in the default Linux stack.
- Detection on the host: `auditd`, eBPF-based agents, and log analysis (see [[Host-Logging]] and [[Logging-and-Auditing]] in Module 2).
- Investigation: rootkit checkers, package integrity tools, and EDR telemetry.
- Recovery: backups and configuration management (Module 2's [[Backup-Security]]).

> [!note]+ De-duplication
>
> This note explains the endpoint-security role of each tool and shows inspection commands. Writing `auditd` rules, log rotation, and log retention belong to [[Host-Logging]] and Module 2's [[Logging-and-Auditing]]. General hardening of services and permissions belongs to Module 2. This note links to those rather than repeating them.

Assumptions: Ubuntu 24.04 LTS for Debian-family commands, Rocky Linux 9 / RHEL 9 for RPM-family commands. Commands that read system-wide state require root or `sudo`. All examples are read-only unless explicitly stated and should first be run in an isolated lab VM with a snapshot.

## ClamAV

ClamAV is an open-source antivirus engine used mainly on mail gateways, file servers, and Linux endpoints. It uses signature databases (`.hdb` for MD5 hashes, `.sha256.hdb` for SHA-256, `.ndb` for byte patterns) plus heuristic and phishing checks. It is a signature/ heuristics engine in the sense described in [[Signature-Based-Detection]] and [[Heuristic-Detection]].

Installation and basic use on Ubuntu 24.04:

```bash
sudo apt update
sudo apt install -y clamav clamav-daemon
sudo systemctl enable --now clamav-freshclam
sudo freshclam                       # update signature databases (needs network)
clamscan --infected --recursive /home/labuser/Downloads --log=/tmp/clamav-lab.log
tail -n 20 /tmp/clamav-lab.log
```

`clamav-daemon` provides `clamd`, a persistent scanning service for high-throughput use; `freshclam` updates definitions. `clamscan --infected` prints only detections, `-r` recurses, and `--log` writes a report. `tail` verifies the result; a clean scan reports `Infected files: 0`.

Common errors: "Can't open /var/lib/clamav/daily.cvd" means signatures were never downloaded (run `sudo freshclam`); "Permission denied" means choose a writable log path or use sudo. Verify signature freshness with `clamscan --version` (which prints engine and definition dates) and confirm `freshclam` is scheduled.

Limitations: ClamAV is mainly a signature scanner. It is weak against fileless attacks, packing, and novel threats compared with a commercial EDR. Treat it as one layer, not a complete endpoint solution — an instance of the antivirus limitations in [[Malware-Detection-Fundamentals]].

## rkhunter and chkrootkit

These are user-space rootkit checkers.

- `rkhunter` (Rootkit Hunter) compares system binaries against known-good hashes, checks for known rootkit files and strings, and inspects permissions and configuration. It keeps a property database that must be initialised with `rkhunter --propupd` on a known-clean system and updated after legitimate changes.
- `chkrootkit` scans for signs of known rootkits using strings, file checks, and a few behavioural tests.

```bash
sudo apt install -y rkhunter chkrootkit
sudo rkhunter --update
sudo rkhunter --propupd          # establish baseline on a KNOWN-CLEAN system
sudo rkhunter --check --sk
sudo tail -n 50 /var/log/rkhunter.log
sudo chkrootkit | tail -n 30
```

`--sk` skips keypresses for unattended runs. Results in `/var/log/rkhunter.log` contain `OK`, `Warning`, and `Not found` lines. Warnings are leads, not proofs: legitimate software often triggers them. Investigate changed binaries by checking ownership, hashes against the package database, and modification time.

Both tools operate at user level and can be fooled by a kernel rootkit or by a modified tool they rely on. Their value is triage and baseline comparison, not proof of absence. [[Rootkit-Detection]] explains the limits in depth.

## auditd and endpoint telemetry

`auditd` is the Linux audit daemon. It uses kernel audit rules to record system calls such as `execve` (process execution), file accesses, and changes to identity or network configuration. Its endpoint-security role is to supply the process, file, and identity telemetry that behaviour rules need; the rule syntax and log management are covered in [[Host-Logging]].

For endpoint work, focus rules on:

- Process execution (`execve`) for all users, which gives a command-line audit trail.
- Watches on `/etc/passwd`, `/etc/shadow`, `/etc/sudoers`, SSH configuration, and systemd directories.
- Watches on `/etc/ld.so.preload` and kernel module paths.
- Logon and privilege-escalation events.

Verification commands (read-only):

```bash
sudo systemctl is-active auditd      # expect: active
sudo auditctl -l                     # list active rules
sudo ausearch -m execve -ts recent | head -n 20
```

If `auditd` is not active, start it with `sudo systemctl enable --now auditd` on the lab host. If `ausearch` returns nothing, either no `execve` rule is loaded or the time window is empty. Confirm the log location in `/etc/audit/auditd.conf`. Forwarding these logs off-host is essential: a compromised host can edit local logs, a point developed in [[Endpoint-Telemetry]].

## AppArmor and SELinux

Mandatory access control (MAC) restricts what a process can do even if it runs as root. Discretionary access control (the usual file permissions) lets an owner decide; MAC adds a system-wide policy that the owner cannot override.

- AppArmor (Ubuntu, Debian, SUSE) uses per-program profiles that list allowed file paths, capabilities, and network actions. Profiles can be in enforce or complain mode.
- SELinux (RHEL, Fedora, Rocky) uses labels and type enforcement: a process running in one context can only access objects of permitted contexts. Modes are Enforcing, Permissive, and Disabled.

```bash
# Ubuntu 24.04 (AppArmor)
sudo aa-status                       # profiles loaded, modes, and enforced processes
sudo apparmor_status | head -n 20    # alternative on some releases

# Rocky Linux 9 / RHEL 9 (SELinux)
getenforce                           # Enforcing, Permissive, or Disabled
sestatus                             # detailed policy and mode information
```

`aa-status` lists loaded profiles and the processes running under them; a profile in complain mode logs violations without blocking them. `getenforce` prints one word; `sestatus` shows the loaded policy type and mode. If `aa-status` is missing, install `apparmor-utils`; if SELinux commands are missing on a Debian system, that is expected — SELinux is not the default there.

Security value: MAC can stop a compromised web server from reading `/etc/shadow` or spawning a shell, even when the service runs as root. It is one of the strongest controls against post-exploitation, but it needs policy maintenance. Disabled SELinux or all-complain AppArmor profiles mean the control is decorative.

## systemd hardening

Systemd unit files can apply sandboxing directives that reduce what a service can access. Common examples:

- `NoNewPrivileges=true` — prevents the service and its children from gaining new privileges via setuid or file capabilities.
- `PrivateTmp=true` — gives the service a private `/tmp` and `/var/tmp`.
- `ProtectSystem=strict` — mounts most of the filesystem read-only for the service.
- `ProtectHome=true` — hides home directories.
- `ReadOnlyPaths=` and `ReadWritePaths=` — fine-grained file access.
- `CapabilityBoundingSet=` — limits Linux capabilities.
- `RestrictAddressFamilies=` — limits network protocols the service can use.

Audit a service with:

```bash
# Requires: systemd; read-only
systemctl show nginx.service -p NoNewPrivileges -p PrivateTmp -p ProtectSystem -p ProtectHome
systemd-analyze security nginx.service | head -n 30
```

`systemctl show ... -p` prints the effective values of selected properties, which is more reliable than reading the unit file because it includes drop-in overrides. `systemd-analyze security` scores the unit's exposure and lists the hardening directives it lacks, with lower scores meaning better hardening. Output format varies by systemd version; use `systemd --version` to note the version in your records.

> [!warning]+ Test before enforcing
>
> Applying `ProtectSystem=strict` to a service that needs to write configuration will break it. Use a lab VM, add one directive at a time, reload with `sudo systemctl daemon-reload`, restart the service, and check `systemctl status` and its logs. Roll back by removing the directive and reloading.

## Package integrity

Package managers can verify installed files against the checksums recorded at install time. This detects accidental corruption and many rootkit-style file replacements.

```bash
# Debian/Ubuntu
sudo apt install -y debsums
sudo debsums -c                 # list files whose checksums differ (changed config files are common)

# RHEL/Rocky/Family
sudo rpm -Va                    # verify all installed packages
```

`debsums -c` checks only changed files; legitimate changes to configuration under `/etc` will appear, so interpret results with the package inventory. `rpm -Va` prints nothing when everything matches; otherwise each line has a code string such as `..5....T.` where the positions indicate size, digest, link target, user, group, mode, and timestamp differences. A changed binary in a system package is a strong investigation lead. Compare the file's hash with the vendor's published value and check its modification time.

Limitations: the verification database itself can be altered by a root-level attacker, and packages installed outside the package manager are not covered. Combine with file-integrity monitoring and external logs.

## EDR agents on Linux

Enterprise EDR extends the native controls with continuous telemetry, behavioural detection, and response. Linux agents typically use eBPF or kernel modules to observe process execution, file writes, network connections, and shell activity, and forward events to a cloud console. Examples include commercial products such as Microsoft Defender for Endpoint for Linux and CrowdStrike Falcon, and open-source stacks such as Wazuh (an agent plus a SIEM). The specific product is less important than these evaluation criteria:

- Which events are collected, and whether `execve`, network, and file events are included.
- Whether the agent can function without a kernel module, which matters on hardened or container hosts.
- Overhead and failure behaviour: does a crashed agent fail open or block legitimate work?
- Tamper resistance: can a local root user stop the agent?
- Log export: can data be forwarded to your own SIEM rather than only the vendor's cloud?

See [[Endpoint-Detection-and-Response]] for EDR concepts and [[Endpoint-Telemetry]] for the data and privacy trade-offs.

## A Bash endpoint inspection script

The script below performs read-only checks and prints a labelled report. It uses only standard Linux utilities and dummy values. Run it first on an isolated lab VM; some checks need root for complete output. It makes no changes.

```bash
#!/usr/bin/env bash
# endpoint_inspection_lab.sh — read-only Linux endpoint inventory
# Usage: sudo bash endpoint_inspection_lab.sh
# All values shown at runtime come from the local host; no data is sent anywhere.
set -u

echo "=== Endpoint inspection: $(date -u +%FT%TZ) ==="
echo "Host: $(hostname)"                                   # 1
echo "User: $(id -un) (UID $(id -u))"                       # 2

echo "--- OS and kernel"                                    # 3
. /etc/os-release 2>/dev/null && echo "$PRETTY_NAME"        # 4
uname -r                                                   # 5

echo "--- privileged accounts (UID 0)"                      # 6
awk -F: '$3==0 {print $1}' /etc/passwd                      # 7

echo "--- listening TCP sockets"                            # 8
ss -lntp 2>/dev/null | head -n 15                           # 9

echo "--- root crontab"                                     # 10
crontab -l -u root 2>/dev/null | grep -v '^#'              # 11

echo "--- recently modified systemd units"                  # 12
find /etc/systemd/system -type f -mtime -30 2>/dev/null     # 13

echo "--- SSH authorized keys"                              # 14
find /root /home -path '*/.ssh/authorized_keys' \
     -exec ls -la {} \; 2>/dev/null                         # 15

echo "--- SUID binaries in common paths"                    # 16
find /usr/bin /bin -perm -4000 -type f 2>/dev/null | head -n 20  # 17

echo "--- security service status"                          # 18
for svc in auditd clamav-freshclam; do                      # 19
  printf '%s: ' "$svc"                                     # 20
  systemctl is-active "$svc" 2>/dev/null || echo 'not-installed'  # 21
done

echo "--- MAC status"                                       # 22
getenforce 2>/dev/null || echo 'SELinux not present'        # 23
aa-status 2>/dev/null | head -n 5 || echo 'AppArmor tools not present'  # 24

echo "=== End of report ==="
```

Line explanations:

1. Prints a UTC timestamp so reports can be compared over time.
2. Shows who ran the script; some checks are incomplete without root.
3–5. Sources `/etc/os-release` for the distribution name and prints the kernel release with `uname -r`.
6–7. Lists every account with UID 0. More than `root` is suspicious unless documented.
8–9. `ss -lntp` lists listening TCP sockets with the owning process; `head` keeps the report short.
10–11. Reads root's crontab and hides comment lines; a new entry is a persistence lead ([[Persistence-Detection]]).
12–13. Finds system unit files changed in the last 30 days.
14–15. Locates SSH authorized keys and prints their permissions and timestamps.
16–17. Finds SUID binaries, which run with the owner's privileges; compare against a baseline.
18–21. Loops over two security services and prints their state, defaulting to `not-installed` if `systemctl` reports nothing.
22–24. Reports SELinux mode or AppArmor profile summary, with fallbacks for distributions that do not ship the tool.

`2>/dev/null` suppresses expected errors (missing commands or permissions) so the report stays readable; when a check matters, remove the redirection to see why it failed. Required privileges: root or sudo for complete crontab, authorized-key, and audit information. Expected output (illustrative, shortened):

```text
=== Endpoint inspection: 2026-11-23T10:30:00Z ===
Host: lab-linux-01
User: root (UID 0)
--- OS and kernel
Ubuntu 24.04.1 LTS
6.8.0-45-generic
--- privileged accounts (UID 0)
root
--- listening TCP sockets
State  Recv-Q Send-Q Local Address:Port  Process
LISTEN 0      4096   0.0.0.0:22          users:(("sshd",pid=812,fd=3))
--- security service status
auditd: active
clamav-freshclam: active
--- MAC status
SELinux not present
5 profiles are loaded.
2 profiles are in enforce mode.
```

Verification: run the script twice, diff the outputs, and confirm that differences correspond to known changes. If `ss` is missing, install `iproute2`. If `aa-status` prints a permission warning, rerun with sudo. Do not copy the report to a public location — it contains host and account details.

## Summary

Linux endpoint security is assembled from multiple tools: ClamAV for signature scanning, rkhunter and chkrootkit for rootkit triage, `auditd` for telemetry, AppArmor or SELinux for mandatory access control, systemd directives for service sandboxing, package verification for integrity, and an EDR agent for continuous detection and response. Each has clear limits and must be verified. Use a small read-only inspection script to gather consistent evidence, compare it against a baseline, and forward it off-host.

## References

- [ClamAV documentation](https://docs.clamav.net/) — ClamAV Team / Cisco, current. Accessed 2026-11-23.
- [rkhunter documentation](http://rkhunter.sourceforge.net/) — rkhunter project, current. Accessed 2026-11-23.
- [AppArmor documentation](https://documentation.ubuntu.com/server/latest/explanation/security/apparmor/) — Canonical, current. Accessed 2026-11-23.
- [SELinux documentation](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/index) — Red Hat, RHEL 9. Accessed 2026-11-23.
- [systemd.directives(7)](https://www.freedesktop.org/software/systemd/man/latest/systemd.directives.html) — freedesktop.org, current. Accessed 2026-11-23.
- [debsums(1) manual page](https://manpages.debian.org/stable/debsums/debsums.1.en.html) — Debian man-pages, current. Accessed 2026-11-23.
- [rpm(8) manual page](https://man7.org/linux/man-pages/man8/rpm.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
