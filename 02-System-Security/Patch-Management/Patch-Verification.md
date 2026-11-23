---
title: Patch Verification
aliases:
  - Verifying Installed Patches
  - Post-Patch Verification
  - Confirming Patch Installation
tags:
  - system-security
  - patch-management
  - verification
  - commands
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Patch Verification

> [!info]+ Key idea
>
> A patch is not finished until you have proved it is installed and the system is healthy. Verification checks the installed version, the integrity of files, the state of services, and ideally the absence of the original vulnerability through a fresh scan.

## Why exit codes are not enough

When a package manager prints "done" or returns exit code zero, it means the tool completed its operation. It does not prove that the vulnerability is gone. A patch can appear to install but fail to take effect because a service was not restarted, a reboot is pending, the wrong package was targeted, or a configuration override re-enabled the vulnerable behaviour.

Verification answers three distinct questions:

1. Presence: is the expected version or KB actually installed?
2. Health: is the system still working after the change?
3. Effectiveness: is the original weakness no longer detectable?

All three matter. A system can have the right version (presence) but a stopped service (poor health), or the right version and healthy service yet still be flagged by a scanner because the fix needs a reboot (ineffective).

```mermaid
flowchart TD
    A["Deployment completed"] --> B["Presence: query package or KB version"]
    B --> C["Health: check services, logs, and basic function"]
    C --> D["Effectiveness: re-scan or re-test the original finding"]
    D --> E{"All three checks pass?"}
    E -->|"Yes"| F["Record evidence and close the change"]
    E -->|"No"| G["Diagnose; if needed trigger rollback"]
```

Reading the diagram: verification has three sequential checks, and all three must pass before the change is closed. Failure leads to diagnosis and, when necessary, rollback.

## Verifying on Debian and Ubuntu

### dpkg -l: list installed packages

Syntax: `dpkg -l [pattern]`

Privileges: none; it reads the dpkg database.

```bash
# Ubuntu 24.04 LTS (illustrative output)
dpkg -l libwebcore
# Desired=Unknown/Install/Remove/Purge/Hold
# | Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
# +++-==============-===============-============-=================================
# ii  libwebcore     3.4.2-1ubuntu1 amd64        fictional core library for web apps
```

The first two characters are the important part. `ii` means desired state is install and current state is installed, which is the healthy state. An `iU` or `iF` indicates an unpacked or half-configured package, meaning the installation did not complete. The third field is the version, which should match the target version from identification.

`dpkg -l` accepts wildcard patterns, for example `dpkg -l 'libweb*'`. Be aware that the output can be very long without a pattern.

### dpkg -s: show package status

Syntax: `dpkg -s <package>`

```bash
# Illustrative
dpkg -s libwebcore
# Package: libwebcore
# Status: install ok installed
# Version: 3.4.2-1ubuntu1
# Architecture: amd64
```

`Status: install ok installed` is the clear confirmation that the package is fully installed. This is more explicit than the compact `ii` code from `dpkg -l`.

### apt-cache policy and apt-cache show

Re-running `apt-cache policy` after deployment should show the installed version equal to the candidate:

```bash
# Illustrative
apt-cache policy libwebcore
# libwebcore:
#   Installed: 3.4.2-1ubuntu1
#   Candidate: 3.4.2-1ubuntu1
# *** 3.4.2-1ubuntu1 500
```

`apt-cache show` (or `apt show`) confirms package metadata such as version and dependencies from the repository. It is useful for checking that the version you installed is the one described as fixed in the advisory.

Common errors:

- `dpkg: warning: files list file for package ... missing` suggests a damaged dpkg database; investigate before trusting the output.
- A version that is still the old one after a successful-looking upgrade may mean the command targeted a different package or a held package. Check `apt-mark showhold`.

## Verifying on RHEL, Rocky Linux, and Fedora

### rpm -q: query installed packages

Syntax: `rpm -q [options] <package>`

Privileges: none.

```bash
# Rocky Linux 9 (illustrative output)
rpm -q libwebcore
# libwebcore-3.4.2-2.el9.x86_64
```

The output includes the name, version, release, and architecture. Compare it with the fixed version from the advisory. Useful variants:

- `rpm -qa` lists all installed packages; combine with `grep`, for example `rpm -qa | grep libwebcore`.
- `rpm -qi <package>` shows detailed information including install date.
- `rpm -ql <package>` lists the files owned by the package.

If the package is not installed, `rpm` prints `package libwebcore is not installed` and returns a non-zero exit code. In a script, check the exit code rather than parsing the text.

### rpm -Va: verify all installed packages

`rpm -V` verifies that the files of a package match the recorded metadata (size, checksum, permissions, owner, and so on). `rpm -Va` verifies all installed packages.

```bash
# Illustrative: verify all packages and show any differences
rpm -Va
# S.5....T.  c /etc/labapp/app.conf
# (other lines omitted)
```

Each output line describes a file that differs from the RPM database. A typical line begins with a series of characters where a dot means "matches" and a letter means a specific property changed: `S` size, `5` checksum (MD5), `T` modification time, `c` marks a configuration file. Differences in configuration files are often legitimate because administrators edit them. Unexpected changes in binaries can indicate tampering or an incomplete update, and warrant investigation.

> [!note]+ Configuration files are expected to differ
>
> RPM deliberately does not overwrite modified configuration files during an upgrade; it leaves the local version and may create an `.rpmnew` file. A changed config file in `rpm -Va` is not automatically a problem, but it is worth reviewing because a patch may require a configuration change.

### dnf history and updateinfo

`dnf history` lists transactions, and `dnf history info <ID>` shows what a transaction changed. This confirms that the deployment happened and what else it touched.

```bash
# Illustrative
dnf history list | head
# ID     | Command line             | Date and time    | Action(s)      | Altered
# 42     | upgrade --security       | 2026-11-23 02:15 | Upgrade        | 1
```

## Verifying on Windows

### Get-HotFix

Syntax: `Get-HotFix [-Id <KB>] [-ComputerName <name>]`

Privileges: local reads need no elevation; remote reads need appropriate rights.

```powershell
# Windows 11 / Server 2022 (illustrative output)
Get-HotFix -Id KB5034121
# Source  Description  HotFixID  InstalledBy           InstalledOn
# ------  -----------  --------  -----------           -----------
# WEB01   Update       KB5034121 NT AUTHORITY\SYSTEM   11/23/2026 12:00:00 AM
```

A result confirms the KB is present. If it is missing, PowerShell returns an error such as `Get-HotFix : No hotfixes found matching the specified criteria`. Note that cumulative updates can supersede older KBs, so confirm with the vendor advisory whether the latest cumulative update includes the fix.

### Get-CimInstance Win32_QuickFixEngineering and Get-WmiObject

These are WMI-based alternatives to `Get-HotFix`.

```powershell
# Modern CIM query (illustrative)
Get-CimInstance Win32_QuickFixEngineering |
    Select-Object HotFixID, InstalledOn |
    Sort-Object InstalledOn -Descending |
    Select-Object -First 5
# HotFixID   InstalledOn
# --------   -----------
# KB5034121  11/23/2026 0:00:00
```

`Get-WmiObject Win32_QuickFixEngineering` is the older equivalent and still works on many systems, but `Get-CimInstance` is preferred on modern Windows. The deprecated `wmic qfe list` command produces similar data in a plain-text table; it is shown here only so you can recognise it in older documentation:

```powershell
# Deprecated; for recognition only (illustrative)
wmic qfe list full /format:table
```

WMIC is deprecated and removed from recent Windows releases, so do not build new processes around it.

### Pending reboots

Some updates require a restart before they take effect. A host can show the KB as installed yet still be vulnerable until rebooted. Check for pending reboot indicators such as the registry keys below, or use a module that checks them for you.

```powershell
# Check common pending-reboot indicators (illustrative)
Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending"
Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired"
# True
```

A `True` result means a restart is pending. Verification cannot be considered complete for an update that needs that restart.

## Health checks after patching

Presence alone is not health. After verifying the version, confirm that the system still does its job.

```bash
# Linux: check service state and recent errors (illustrative)
systemctl is-active nginx
# active
journalctl -u nginx --since "10 minutes ago" | tail -n 5
# -- Logs begin at ... --
# nginx: configuration file /etc/nginx/nginx.conf test is successful
```

```powershell
# Windows: check a service and recent system log errors (illustrative)
Get-Service -Name W32Time | Select-Object Name, Status
# Name    Status
# ----    ------
# W32Time Running
Get-WinEvent -FilterHashtable @{LogName='System'; Level=2; StartTime=(Get-Date).AddMinutes(-10)} |
    Select-Object -First 5 TimeCreated, Id, Message
```

`journalctl -u` shows logs for one systemd unit; `--since` limits the time range. `Get-WinEvent` with a filter table retrieves recent error-level events from the System log. The goal is to catch problems that a version query would miss.

## Effectiveness: scanning again

The strongest verification is to re-run the check that originally found the vulnerability. If a scanner reported CVE-2026-99999 on web-prod-01 before the change, an authenticated re-scan after the change should no longer report it. This closes the loop from detection to remediation.

> [!note]+ Scanning belongs to Module 5 and the labs
>
> This note explains the role of re-scanning in verification. The mechanics of safe, authorised scanning are covered in `05-Vulnerability-Management/` and the labs in `08-Practical-Labs/`. Never scan systems you do not own or have written permission to test.

If a re-scan still reports the flaw, check in order: the wrong version was installed, a reboot or service restart is pending, a scanner false positive, or a configuration setting still exposes the vulnerable behaviour.

## Recording evidence

Verification produces evidence for the change record and the compliance report. A good evidence set includes:

- The command and its full output showing the target version or KB.
- A health check result.
- A re-scan result, where applicable.
- A timestamp and the name of the person or automation that ran the checks.

Illustrative evidence record:

| Field | Example (fictional) |
|---|---|
| Host | web-prod-01 |
| Change | CHG-2041 |
| Command | `dpkg -l libwebcore` |
| Observed version | 3.4.2-1ubuntu1 |
| Health check | `systemctl is-active nginx` returned active |
| Re-scan | CVE-2026-99999 no longer reported |
| Verified by | sec-ops, 2026-11-23 03:10 UTC |

## Summary

Verification proves presence, health, and effectiveness. On Debian and Ubuntu use `dpkg -l`, `dpkg -s`, and `apt-cache policy`; on RHEL-family systems use `rpm -q`, `rpm -Va`, and `dnf history`; on Windows use `Get-HotFix`, `Get-CimInstance Win32_QuickFixEngineering`, and pending-reboot checks. Add service and log checks, and re-scan where possible. Record the evidence, because an unverified patch is an assumption and assumptions do not satisfy either security or audit requirements.

## References

- [dpkg man page](https://man7.org/linux/man-pages/man1/dpkg.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [RPM man page](https://man7.org/linux/man-pages/man8/rpm.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: Managing software with the DNF tool](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/) — Red Hat, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-HotFix](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-hotfix) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-CimInstance](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-40 Rev. 3: Guide to Enterprise Patch Management Technologies](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-40r3.pdf) — NIST, July 2013. Accessed 2026-11-23.
