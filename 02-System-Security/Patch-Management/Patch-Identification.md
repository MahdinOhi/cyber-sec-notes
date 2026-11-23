---
title: Patch Identification
aliases:
  - Mapping CVE to Patch
  - Finding the Fixed Version
  - Advisory to Package Mapping
tags:
  - system-security
  - patch-management
  - identification
  - commands
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Patch Identification

> [!info]+ Key idea
>
> Identification turns a public advisory into a precise instruction: on this host, replace this package version with that fixed version. It is the bridge between "a CVE exists" and a command an administrator can actually run.

## The identification problem

A scanner or advisory rarely tells you exactly what to type. It might say that `CVE-2026-99999` affects `libwebcore` versions before `3.4.2`. That statement leaves several questions open.

- Does my Ubuntu host's `libwebcore 3.4.1-6ubuntu1` count as affected?
- What exact package version contains the fix on Ubuntu 24.04?
- Does the RHEL build have the same version number or a different one?
- On Windows, which KB (Knowledge Base) article number corresponds to the fix?
- Is a reboot required, and does the fix need an additional configuration change?

Identification answers these questions using vendor advisories, security trackers, and local package queries. It produces a concrete mapping such as "on web-prod-01, install `libwebcore=3.4.2-1`."

> [!important]+ Identification is per platform, not per CVE
>
> The same CVE can have different fixed versions on different distributions because vendors backport (apply) fixes to their own builds. Never assume that a version number from one operating system applies to another.

## The mapping chain

Identification follows a chain of evidence:

```mermaid
flowchart LR
    A["CVE-2026-99999"] --> B["Vendor advisory or security notice"]
    B --> C["Affected product and version range"]
    C --> D["Fixed version for each platform"]
    D --> E["Local query: what is installed now?"]
    E --> F["Action: install target version on host X"]
```

Reading the chain: the CVE leads to an advisory, which defines which versions are affected and which version fixes the issue. The fixed version is platform-specific. A local query then reveals what is actually installed, and the difference between current and fixed versions becomes the action.

## Step 1: Read the advisory and the tracker

Start with authoritative sources, not blog posts.

- Microsoft products: the Microsoft Security Response Center (MSRC) update guide maps CVEs to KB articles and security bulletins.
- Ubuntu: the Ubuntu CVE Tracker and Ubuntu Security Notices (USNs) show the fixed package version per release.
- Debian: the Debian Security Tracker shows fixed versions per release.
- Red Hat: Red Hat Security Advisories (RHSA) list affected packages and fixed versions.
- Vendor-specific products: the vendor's own security advisory.

For our fictional CVE-2026-99999, an invented Ubuntu notice might state that `libwebcore 3.4.2-1` fixes the issue on Ubuntu 24.04, while a fictional Red Hat advisory states that `libwebcore-3.4.2-2.el9` is the fixed build for RHEL 9. These invented examples illustrate that version numbers differ across platforms.

## Step 2: Map a CVE to a package version on Ubuntu and Debian

The `apt-cache policy` command shows which version of a package is installed and which version the repositories offer as the candidate. It is the main tool for turning "fixed version" into "what do I need on this host."

Syntax: `apt-cache policy [options] <package>`

Privileges: none required; it only reads local metadata.

```bash
# Ubuntu 24.04 LTS (illustrative output)
apt-cache policy libwebcore
# libwebcore:
#   Installed: 3.4.1-6ubuntu1
#   Candidate: 3.4.2-1ubuntu1
#   Version table:
#      3.4.2-1ubuntu1 500
#         500 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages
#         500 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages
#  *** 3.4.1-6ubuntu1 100
#         100 /var/lib/dpkg/status
```

How to read the output:

- Installed is the version currently on the host (`3.4.1-6ubuntu1`).
- Candidate is the version the package manager will install by default (`3.4.2-1ubuntu1`).
- The version table lists available versions and their priority (500 for repository versions, 100 for the locally installed state). The `***` marker identifies the installed version.
- The source lines show which repository offers each version. A fix available only in `noble-security` confirms it is a security update.

If the candidate version is not the fixed version, the repository metadata may be stale or the fix may be in a different pocket. Run `sudo apt update` to refresh metadata, then repeat the query.

To see detailed information about a package, including its version, dependencies, and description:

```bash
# Illustrative
apt-cache show libwebcore
# Package: libwebcore
# Version: 3.4.2-1ubuntu1
# Architecture: amd64
# Depends: libc6 (>= 2.38), ...
# Description: fictional core library for web applications
```

`apt-cache show` reads the cached package metadata. `apt show` is the newer, more readable equivalent; both are valid.

To find which package provides a particular file or library, use `dpkg -S` (search installed packages for a file) or `apt-file` (search repository contents, requires installation and an updated index):

```bash
# Which installed package owns this file?
dpkg -S /usr/lib/x86_64-linux-gnu/libwebcore.so.3
# libwebcore: /usr/lib/x86_64-linux-gnu/libwebcore.so.3
```

Common errors:

- `E: Unable to locate package libwebcore` means the package name is wrong or repository metadata has not been refreshed. Run `sudo apt update` and check the spelling.
- An empty version table means the package is not available from any configured repository.

Security implications: identifying the correct fixed version prevents two mistakes. Installing a version that looks newer but does not actually contain the fix leaves the vulnerability in place; installing a version from an untrusted source can introduce malicious code. Only use configured, signed repositories.

Verification: after identification, re-run `apt-cache policy` and confirm the candidate is the fixed version, and confirm the advisory explicitly lists that version as fixed.

## Step 3: Map a CVE to a package version on RHEL and Rocky Linux

On RHEL-family systems, `dnf updateinfo` reads the update metadata that accompanies repository packages and reports which available updates are security fixes.

Syntax: `dnf updateinfo [subcommand] [options]`

Privileges: reading update info requires no special privileges, though refreshing metadata does.

```bash
# Rocky Linux 9 (illustrative output)
dnf updateinfo list security
# RHSA-2026:1234 Moderate/Sec. libwebcore-3.4.2-2.el9.x86_64
# RHSA-2026:1198 Important/Sec. kernel-5.14.0-427.el9.x86_64
```

Each line shows the advisory ID, its severity, and the package and version that contains the fix. To filter by CVE, you can query the update info for a specific advisory or use `dnf updateinfo info`:

```bash
# Show details of a specific advisory (illustrative)
dnf updateinfo info RHSA-2026:1234
# ================================================================================
#   RHSA-2026:1234
# ================================================================================
#   Type: Security
#   Severity: Moderate
#   CVEs: CVE-2026-99999
#   Description: An update for libwebcore is now available ...
```

To check a specific installed package's version:

```bash
# Query installed RPM package (illustrative)
rpm -q libwebcore
# libwebcore-3.4.1-3.el9.x86_64
```

`rpm -q` (query) reads the RPM database. Useful variants include `rpm -qa` (query all installed packages), `rpm -qi <package>` (information), and `rpm -ql <package>` (list files). See [[Linux-DNF]] for full coverage.

To ask DNF which updates would be installed for security reasons:

```bash
# List available security updates only (illustrative)
dnf updateinfo list security all
# Or, on modern DNF, apply only security updates:
# sudo dnf upgrade --security
```

Common errors:

- `Error: No security updates available` may mean metadata is stale (`sudo dnf makecache`) or that the system uses a repository without updateinfo metadata.
- `No match for argument` means the package name or advisory ID is wrong.

Security implications: `dnf updateinfo` is authoritative because it reflects the signed advisory metadata from the vendor repository. Always prefer it over guessing from upstream version numbers.

Verification: confirm the advisory's CVE list includes your CVE, and confirm the fixed version matches what `dnf` would install.

## Step 4: Map a CVE to a Windows update

Windows updates are identified by KB (Knowledge Base) numbers rather than package versions. The MSRC update guide maps each CVE to one or more KB articles.

The built-in PowerShell cmdlet `Get-HotFix` lists updates installed on the local or a remote computer.

Syntax: `Get-HotFix [-Id <KB number>] [-ComputerName <name>]`

Privileges: reading local hotfixes requires no elevation; querying a remote computer typically requires appropriate credentials and firewall access.

```powershell
# Windows 11 23H2 / Windows Server 2022 (illustrative output)
Get-HotFix | Select-Object -First 5 HotFixID, InstalledOn, Description
# HotFixID   InstalledOn  Description
# --------   -----------  -----------
# KB5034121  11/15/2026   Update
# KB5033118  10/12/2026   Update
# KB5032278  9/14/2026    Update
```

To check for one specific KB:

```powershell
# Illustrative: does this host have the fix?
Get-HotFix -Id KB5034121
# Source  Description  HotFixID  InstalledBy    InstalledOn
# ------  -----------  --------  -----------    -----------
# HOST1   Update       KB5034121 NT AUTHORITY\SYSTEM 11/15/2026 12:00:00 AM
```

If the KB is not installed, the cmdlet returns an error similar to `Get-HotFix : No hotfixes found matching the specified criteria`.

> [!note]+ WMIC is deprecated
>
> Older guides use `wmic qfe list` to list quick fix engineering (QFE) updates. WMIC (Windows Management Instrumentation Command-line) is deprecated and removed from recent Windows versions. Prefer `Get-CimInstance Win32_QuickFixEngineering` or `Get-HotFix`.

For a modern WMI-based query:

```powershell
# Modern replacement for wmic qfe list (illustrative)
Get-CimInstance Win32_QuickFixEngineering | Select-Object HotFixID, InstalledOn
# HotFixID   InstalledOn
# --------   -----------
# KB5034121  11/15/2026 0:00:00
```

`Get-WmiObject` is the older cmdlet with similar output; `Get-CimInstance` is preferred because it uses the newer CIM infrastructure and works with modern Windows.

> [!note]+ Get-WindowsUpdate is not built in
>
> The `Get-WindowsUpdate` cmdlet comes from the third-party PSWindowsUpdate PowerShell module, not from Windows itself. Where available, it can list applicable updates: `Install-Module PSWindowsUpdate` then `Get-WindowsUpdate`. Because it is not a Microsoft built-in, do not rely on it being present on managed servers. See [[Windows-Update]] for details.

Common errors:

- Access denied on a remote query: use an account with local administrator rights on the target and check firewall rules.
- Empty result: the host may genuinely have no updates, or the query may be scoped to a different computer.

Security implications: KB mapping matters because several KBs may be superseded by later cumulative updates. Applying the latest cumulative update often includes the fix for an older CVE, but the advisory must be checked to confirm supersession.

Verification: after deployment, re-run `Get-HotFix -Id <KB>` and confirm the update appears with a plausible install date.

## Building the identification record

A good identification record captures all of the following for each affected host:

| Field | Example (fictional) |
|---|---|
| CVE | CVE-2026-99999 |
| Advisory | USN-9999-1 / RHSA-2026:1234 / MSRC CVE page |
| Host | web-prod-01 |
| Current version | libwebcore 3.4.1-6ubuntu1 |
| Fixed version | libwebcore 3.4.2-1ubuntu1 |
| Source repository | noble-security |
| Reboot required | No |
| Verification command | `dpkg -l libwebcore` |

This record feeds directly into prioritisation ([[Patch-Prioritization]]) and becomes part of the change ticket and the final status report.

## Summary

Identification converts a CVE into a platform-specific fixed version and a local action. On Ubuntu and Debian, `apt-cache policy`, `apt-cache show`, and `dpkg -S` reveal current and candidate versions and file ownership. On RHEL-family systems, `dnf updateinfo` and `rpm -q` provide advisory and version data. On Windows, `Get-HotFix` and `Get-CimInstance Win32_QuickFixEngineering` report installed KBs, while `Get-WindowsUpdate` is only available through a third-party module. Always use authoritative vendor sources and always verify the mapping before changing anything.

## References

- [Ubuntu Server Documentation: Software and package management](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [Debian APT User's Guide](https://www.debian.org/doc/manuals/apt-guide/) — Debian Project, current. Accessed 2026-11-23.
- [Red Hat Enterprise Linux 9: Managing software with the DNF tool](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/managing_software_with_the_dnf_tool/) — Red Hat, current. Accessed 2026-11-23.
- [RPM man page](https://man7.org/linux/man-pages/man8/rpm.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Microsoft Learn: Get-HotFix](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-hotfix) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Security Response Center: Update Guide](https://msrc.microsoft.com/update-guide) — Microsoft, current. Accessed 2026-11-23.
