---
title: Linux DNF
aliases:
  - DNF Patch Management
  - yum and rpm on RHEL and Rocky Linux
  - Fedora and RHEL Security Updates
tags:
  - system-security
  - patch-management
  - linux
  - dnf
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Linux DNF

> [!info]+ Key idea
>
> DNF is the high-level package manager on RHEL, Rocky Linux, AlmaLinux, and Fedora. It works with RPM packages, reports security fixes through `updateinfo`, records every transaction in a history you can undo, and provides strong filtering for security-only updates.

## Scope and assumptions

This note assumes Rocky Linux 9 or RHEL 9, using a lab user with `sudo`. Examples use fictional package names such as `libwebcore` and invented output. `yum` is the older predecessor of DNF; the commands are similar but DNF is the current tool on RHEL 8 and later.

> [!note]+ Where the concepts live
>
> Repository metadata, GPG signatures, dependency solving, and transactions are explained in [[Package-Managers]]. This note focuses on commands. For Debian and Ubuntu, see [[Linux-APT]].

## Checking for updates: dnf check-update

Purpose: list available package updates without installing anything.

Syntax: `dnf check-update [options]`

Privileges: none, though refreshing metadata writes to a cache.

```bash
# Rocky Linux 9 (illustrative output)
dnf check-update
# Last metadata expiration check: 0:15:02 ago on Mon 23 Nov 2026 02:00:00 AM UTC.
#
# libwebcore.x86_64        3.4.2-2.el9       baseos
# openssl.x86_64           3.0.7-18.el9      baseos
# kernel.x86_64            5.14.0-427.el9    baseos
```

Each line shows the package, architecture, available version, and repository. A useful scripting detail is the exit code: DNF returns 100 when updates are available, 0 when none are available, and 1 on an error. Scripts must treat 100 as a normal "updates exist" result, not a failure.

```bash
# Illustrative: use the exit code in a script
dnf check-update >/dev/null
case $? in
  100) echo "updates available" ;;
  0)   echo "system is current" ;;
  *)   echo "check failed" ;;
esac
```

Common errors: `Error: Failed to download metadata for repo 'baseos'` indicates a network or repository problem; `Error: Unknown repo` means the repository name is wrong.

## Applying updates: dnf update and dnf upgrade

On DNF, `update` and `upgrade` are synonyms. Purpose: install newer versions of installed packages.

```bash
# Illustrative
sudo dnf upgrade -y
# Dependencies resolved.
# Transaction Summary:
# Upgrade  3 Packages
# Upgrading: libwebcore-3.4.2-2.el9.x86_64
# Complete!
```

`-y` assumes yes to prompts. Omit it to review the transaction list, or use `--assumeno` to compute the transaction without applying it (a dry run).

Security-only updates are often preferable because they limit the change surface:

```bash
# Apply only security updates (illustrative)
sudo dnf upgrade --security -y
```

`--security` restricts the upgrade to packages that fix security issues, based on advisory metadata. `--security-severity` can narrow further to a severity such as Critical or Important on systems that provide that metadata.

## Reading advisories: dnf updateinfo

Purpose: display security advisory information from repository metadata.

Syntax: `dnf updateinfo [subcommand] [options]`

Privileges: none for queries.

```bash
# List available security updates (illustrative output)
dnf updateinfo list security
# RHSA-2026:1234 Moderate/Sec. libwebcore-3.4.2-2.el9.x86_64
# RHSA-2026:1198 Important/Sec. kernel-5.14.0-427.el9.x86_64
```

Each line shows the Red Hat Security Advisory (RHSA) ID, severity, type, and fixed package version.

```bash
# Show details of one advisory (illustrative)
dnf updateinfo info RHSA-2026:1234
# ================================================================================
#   RHSA-2026:1234
# ================================================================================
# Type: Security
# Severity: Moderate
# CVEs: CVE-2026-99999
# Description: An update for libwebcore is now available ...
```

Useful variants:

- `dnf updateinfo list security all` includes installed updates as well as available ones.
- `dnf updateinfo list updates` lists all advisory-backed updates.
- `dnf updateinfo info --cve CVE-2026-99999` filters by CVE where supported.

Common errors: an empty result may mean the repository does not publish updateinfo metadata, or metadata is stale. Run `sudo dnf makecache`. Security implication: advisory metadata is signed by the vendor, making it a trustworthy source for mapping CVEs to fixed versions ([[Patch-Identification]]).

Verification: after an upgrade, re-run `dnf updateinfo list security` and confirm the advisory no longer appears as available.

## Inspecting packages: rpm -q, rpm -qi, rpm -V, and rpm -Va

`rpm` is the low-level package tool. Its most important queries for patching are:

```bash
# Is a specific package installed and at what version? (illustrative)
rpm -q libwebcore
# libwebcore-3.4.2-2.el9.x86_64

# Detailed information including install date (illustrative)
rpm -qi libwebcore
# Name        : libwebcore
# Version     : 3.4.2-2.el9
# Install Date: Mon 23 Nov 2026 02:20:00 AM UTC

# List all installed packages matching a pattern (illustrative)
rpm -qa | grep -i webcore
# libwebcore-3.4.2-2.el9.x86_64
```

If a package is not installed, `rpm -q` prints `package libwebcore is not installed` and returns a non-zero exit code.

`rpm -V` verifies that a package's installed files match the RPM database:

```bash
# Verify one package (illustrative)
rpm -V libwebcore
# S.5....T.  c /etc/labapp/app.conf
```

The leading characters describe what differs: `S` size, `5` checksum, `T` modification time. A `c` marks a configuration file. Changes to configuration files are common and often legitimate because RPM does not overwrite local edits during upgrades. Unexpected changes to binaries deserve investigation.

```bash
# Verify all installed packages (illustrative)
rpm -Va
# S.5....T.  c /etc/labapp/app.conf
# ....L....  c /etc/pam.d/system-auth
# (many lines omitted)
```

`rpm -Va` can produce a lot of output and takes time. The `L` in the second example indicates a link mismatch. Use it as a periodic integrity check and investigate unexpected differences. This is a useful verification tool after a patch campaign because it can reveal files changed by an update or by an attacker.

> [!note]+ Changed configuration files are normal
>
> RPM deliberately preserves locally modified configuration files and may leave an `.rpmnew` file with the vendor's version. After a patch, compare the two and merge any required security setting deliberately.

## Transaction history: dnf history

Purpose: list, inspect, undo, or roll back package transactions.

```bash
# List recent transactions (illustrative output)
dnf history list
# ID     | Command line            | Date and time    | Action(s)  | Altered
# 42     | upgrade --security -y   | 2026-11-23 02:15 | Upgrade    | 3
# 41     | install nginx           | 2026-11-20 11:02 | Install    | 3
```

```bash
# Inspect a transaction before undoing it (illustrative)
dnf history info 42
# Transaction ID: 42
# Command Line: upgrade --security -y
# Action(s): Upgrade
#   libwebcore-3.4.1-3.el9.x86_64 -> 3.4.2-2.el9.x86_64
```

```bash
# Undo a transaction (illustrative)
sudo dnf history undo 42
# Reverting:
#   libwebcore  3.4.2-2.el9 -> 3.4.1-3.el9
```

`dnf history undo <ID>` reverses one transaction; `dnf history rollback <ID>` returns the system to the state after a given transaction by undoing later ones. The rollback form is more powerful and riskier. See [[Patch-Rollback]].

Common errors: `Error: History id not found` means the ID is wrong; `No package available for rollback` means the older version is no longer in any repository.

## Downgrading a package

```bash
# Downgrade one package to the previous available version (illustrative)
sudo dnf downgrade libwebcore
# Downgrading: libwebcore-3.4.1-3.el9.x86_64
```

Verification: `rpm -q libwebcore` should show the older version. Remember that downgrading a security patch re-opens the vulnerability and needs a compensating control ([[Patch-Rollback]]).

## Automatic updates: dnf-automatic

`dnf-automatic` is the RHEL-family equivalent of unattended-upgrades.

```bash
# Install and enable the timer (illustrative)
sudo dnf install dnf-automatic
sudo systemctl enable --now dnf-automatic.timer
```

The configuration file is `/etc/dnf/automatic.conf`:

```ini
# /etc/dnf/automatic.conf (illustrated excerpt)
[commands]
upgrade_type = security
download_updates = yes
apply_updates = no

[emitters]
emit_via = stdio
```

Key settings:

- `upgrade_type = security` limits updates to security fixes.
- `apply_updates = no` means updates are downloaded but not installed, which suits a system where a human approves the change.
- `emit_via` controls how results are reported; `stdio` writes to standard output and `email` can send a report.

Check the timer and its logs:

```bash
# Illustrative
systemctl list-timers dnf-automatic.timer
journalctl -u dnf-automatic.timer --since "1 day ago" | tail -n 10
```

Security implication: automatic application shortens exposure but bypasses testing. Limit it to security updates and monitor the logs. For critical systems, use a managed process ([[Automated-Patch-Management]]).

## Troubleshooting

| Error or symptom | Likely cause | Response |
|---|---|---|
| Metadata download failed | Network or repository issue | Check connectivity; run `sudo dnf makecache` |
| No security updates available | Metadata stale or repo lacks updateinfo | Refresh cache; check repository config |
| Transaction check error | Dependency conflict | Read the full error; avoid `--best --allowerasing` unless you understand the consequences |
| Package is not installed | Wrong name or not applicable | Check with `rpm -qa | grep <name>` |
| GPG key retrieval failed | Missing or expired vendor key | Import the correct key from the vendor; do not disable gpgcheck |

The flag `--allowerasing` lets DNF remove packages to resolve a conflict. It is powerful and can remove software you need; use it only after reviewing the simulated transaction.

## Security and operational best practices

- Refresh metadata before each patch cycle.
- Use `--security` for urgent fixes to limit the change surface.
- Review transactions with `--assumeno` before applying unfamiliar changes.
- Verify with `rpm -q` and `rpm -V`, not only the exit code.
- Use `dnf history` to record and, when needed, undo changes.
- Prefer official repositories and keep GPG checking enabled.
- Treat automatic updates as a monitored exception, not a set-and-forget control.

## Inspecting candidate versions with repoquery

Sometimes you need to know which versions are available before deciding whether an upgrade will provide the fix. The `dnf repoquery` command reads repository metadata without changing the system.

```bash
# Illustrative: list available versions of a package
dnf repoquery --showduplicates libwebcore
# libwebcore-3.4.1-3.el9.x86_64
# libwebcore-3.4.2-2.el9.x86_64
```

Purpose: show all versions in the configured repositories, which helps confirm that the fixed version is available. Privileges: none. A common error is an empty result, which means the package is not in any configured repository or metadata is stale. Verification: compare the listed version with the fixed version in the advisory from `dnf updateinfo`.

If a package must be held at a specific version, the `dnf-plugins-core` package provides version locking:

```bash
# Illustrative: lock a package to its current version
sudo dnf versionlock add libwebcore
sudo dnf versionlock list
# libwebcore-3.4.1-3.el9.*
```

As with APT holds ([[Linux-APT]]), a version lock is a security exception: record it, assign an owner, and review it. Remove it with `sudo dnf versionlock delete libwebcore` when the compatibility issue is resolved.

## Summary

DNF manages RHEL-family updates with a strong security focus. `dnf check-update` lists available versions and signals with exit code 100, `dnf upgrade --security` applies security fixes narrowly, `dnf updateinfo` maps advisories and CVEs to fixed versions, `dnf history` records and can undo transactions, and `rpm -q`, `rpm -V`, and `rpm -Va` inspect installed versions and file integrity. `dnf-automatic` can apply or download updates on a schedule. Signature checking, dry runs, and explicit verification keep the process trustworthy.

## References

- [Red Hat Enterprise Linux 9: Managing software with the DNF tool](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/) — Red Hat, current. Accessed 2026-11-23.
- [Red Hat Security Data](https://access.redhat.com/security/data) — Red Hat, current. Accessed 2026-11-23.
- [RPM man page](https://man7.org/linux/man-pages/man8/rpm.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [DNF documentation](https://dnf.readthedocs.io/en/latest/) — DNF project, current. Accessed 2026-11-23.
- [Fedora Docs: DNF](https://docs.fedoraproject.org/en-US/quick-docs/dnf/) — Fedora Project, current. Accessed 2026-11-23.
