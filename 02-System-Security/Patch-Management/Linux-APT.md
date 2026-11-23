---
title: Linux APT
aliases:
  - APT Patch Management
  - apt-get and dpkg on Debian and Ubuntu
  - Ubuntu Security Updates
tags:
  - system-security
  - patch-management
  - linux
  - apt
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Linux APT

> [!info]+ Key idea
>
> APT is the high-level package manager on Debian and Ubuntu. It refreshes repository metadata, resolves dependencies, and installs signed packages, while `dpkg` and `apt-cache` let you inspect exactly what is installed and what is available.

## Scope and assumptions

This note assumes Ubuntu 24.04 LTS or Debian 12, with a regular lab user who can use `sudo` (a command that runs another command with administrator privileges). Commands are illustrated with fictional package names such as `libwebcore` and invented output; the format is realistic but the values are dummy data.

> [!note]+ Where the concepts live
>
> The reason repositories, signatures, and dependency solving work the way they do is explained in [[Package-Managers]]. This note focuses on the commands. For RHEL-family systems, see [[Linux-DNF]].

## APT and dpkg: which tool to use

APT and dpkg are both valid but serve different purposes.

- Use `apt` for everyday operations: updating metadata, upgrading packages, installing from repositories, and resolving dependencies.
- Use `dpkg` for low-level inspection and repair of the local database, such as `dpkg -l`, `dpkg -s`, and `dpkg -i` for a local `.deb` file.
- Use `apt-cache` to query the cached metadata without changing anything.

Modern guidance prefers `apt` over the older `apt-get` for interactive use because `apt` gives clearer output and better defaults. `apt-get` remains common in scripts because its output format is more stable.

## Refreshing metadata: apt update

Purpose: download the current package lists from configured repositories so the system knows which versions are available.

Syntax: `sudo apt update`

Privileges: root, because it writes to `/var/lib/apt/lists`.

```bash
# Ubuntu 24.04 LTS (illustrative output)
sudo apt update
# Hit:1 http://archive.ubuntu.com/ubuntu noble InRelease
# Get:2 http://security.ubuntu.com/ubuntu noble-security InRelease [130 kB]
# Get:3 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages [245 kB]
# Fetched 375 kB in 2s (187 kB/s)
# Reading package lists... Done
# Building dependency tree... Done
# 3 packages can be upgraded. Run 'apt list --upgradable' to see them.
```

Important points:

- `Hit` means the metadata is unchanged; `Get` means it was downloaded.
- The `noble-security` repository is where Ubuntu publishes security fixes for 24.04. Confirm that a security repository is configured.
- This command does not install anything.

Common errors:

- `E: Could not get lock /var/lib/dpkg/lock-frontend` means another package operation is running. Wait or check with `ps aux | grep apt`.
- `W: Failed to fetch ...` indicates a network or repository problem. The command may still succeed for other repositories; check whether the security repository was reached.
- `E: The repository ... is not signed` indicates a signature problem. Do not bypass it without understanding the cause.

Security implication: a stale metadata cache means the system does not know about new security fixes. Regular updates are essential; many systems use a timer to do this automatically.

Verification: look for the security repository in the output, or run `apt-cache policy` and confirm security sources appear in version tables.

## Finding what can be upgraded: apt list --upgradable

Purpose: list installed packages that have a newer candidate version.

Syntax: `apt list --upgradable`

Privileges: none.

```bash
# Illustrative output
apt list --upgradable
# Listing... Done
# libwebcore/noble-updates 3.4.2-1ubuntu1 amd64 [upgradable from: 3.4.1-6ubuntu1]
# openssl/noble-security 3.0.13-1ubuntu1.3 amd64 [upgradable from: 3.0.13-1ubuntu1.2]
```

The output shows the package name, the repository pocket, the new version, the architecture, and the currently installed version. A fix coming from `noble-security` is a security update and is usually high priority.

Verification: cross-check a listed package with the vendor advisory to confirm the new version actually contains the fix ([[Patch-Identification]]).

## Inspecting versions: apt-cache policy and apt-cache show

`apt-cache policy` shows installed and candidate versions and the repositories offering each version.

```bash
# Illustrative output
apt-cache policy libwebcore
# libwebcore:
#   Installed: 3.4.1-6ubuntu1
#   Candidate: 3.4.2-1ubuntu1
#   Version table:
#      3.4.2-1ubuntu1 500
#         500 http://archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages
#      3.4.1-6ubuntu1 100
# ***  3.4.1-6ubuntu1 100
#         100 /var/lib/dpkg/status
```

The `***` marker identifies the installed version. The candidate is what `apt install` or `apt upgrade` would choose. If the candidate is not the fixed version, refresh metadata or check whether the package is held.

`apt-cache show` (or the newer `apt show`) displays detailed package metadata:

```bash
# Illustrative output
apt-cache show libwebcore | head -n 12
# Package: libwebcore
# Version: 3.4.2-1ubuntu1
# Architecture: amd64
# Priority: optional
# Section: libs
# Depends: libc6 (>= 2.38)
# Homepage: https://example.invalid/libwebcore
# Description: fictional core library for web applications
```

Useful fields include Version, Depends, and Description. The `example.invalid` domain is intentionally fictional and safe to display.

## Installing and upgrading: apt upgrade, full-upgrade, and install

### apt upgrade

Purpose: upgrade all installed packages to their candidate versions without adding or removing packages.

```bash
# Illustrative
sudo apt upgrade -y
# The following packages will be upgraded:
#   libwebcore openssl
# 2 upgraded, 0 newly installed, 0 to remove and 1 not upgraded.
# Setting up libwebcore (3.4.2-1ubuntu1) ...
```

The `-y` flag assumes yes to prompts. It is convenient in automation but removes the chance to review the plan. For a change you have not made before, prefer to omit `-y` and read the list, or use `--simulate`.

`apt upgrade` will not remove a package even if removal is needed to upgrade another. In that case it reports "held broken packages" or leaves the upgrade deferred.

### apt full-upgrade

Purpose: upgrade packages and add or remove others if required to resolve dependencies. The older name `dist-upgrade` is still accepted.

```bash
# Preview first (illustrative)
sudo apt full-upgrade --simulate
# NOTE: This is only a simulation.
# The following packages will be REMOVED:
#   obsolete-helper
# The following NEW packages will be installed:
#   new-dependency
```

> [!warning]+ full-upgrade can remove packages
>
> Always use `--simulate` first and read the REMOVED list. Removing a package a business application needs can cause an outage. This is the APT equivalent of a higher-risk change and deserves the same testing and approval.

### apt install and reinstall

Purpose: install a specific version or repair an installation.

```bash
# Install a specific fixed version (illustrative)
sudo apt install libwebcore=3.4.2-1ubuntu1

# Reinstall the current version to repair damaged files (illustrative)
sudo apt install --reinstall libwebcore
```

`--reinstall` downloads and installs the currently selected version again. It is useful when files are missing or corrupted, but it restores package files, not custom configuration files that you edited.

A related command for a single package is `--only-upgrade`, which upgrades an installed package but will not install it if absent:

```bash
sudo apt install --only-upgrade libwebcore
```

## Inspecting installed packages: dpkg

### dpkg -l

```bash
# Illustrative output
dpkg -l libwebcore
# Desired=Unknown/Install/Remove/Purge/Hold
# | Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
# +++-==============-===============-============-============================
# ii  libwebcore     3.4.2-1ubuntu1 amd64        fictional core library
```

The first two characters are the state: `ii` means installed and configured. Other combinations such as `iF` (half-configured) signal a problem. Use `dpkg -l | grep <pattern>` or a wildcard such as `dpkg -l 'libweb*'` to narrow large lists.

### dpkg -s

```bash
# Illustrative output
dpkg -s libwebcore
# Package: libwebcore
# Status: install ok installed
# Version: 3.4.2-1ubuntu1
# Architecture: amd64
```

`Status: install ok installed` is the clearest confirmation that a package is fully installed. This is the preferred verification command after an APT change.

### dpkg -S and dpkg -L

```bash
# Which package owns a file? (illustrative)
dpkg -S /usr/lib/x86_64-linux-gnu/libwebcore.so.3
# libwebcore: /usr/lib/x86_64-linux-gnu/libwebcore.so.3

# Which files does a package contain? (illustrative, abbreviated)
dpkg -L libwebcore | head
# /usr
# /usr/lib
# /usr/lib/x86_64-linux-gnu/libwebcore.so.3
```

These help when an advisory names a file rather than a package.

## Holding packages

A hold prevents APT from upgrading a package. It is sometimes used to keep a known-good version while a compatibility issue is investigated, but it can silently leave a vulnerability in place.

```bash
# Show held packages (illustrative)
apt-mark showhold
# libwebcore

# Hold a package
sudo apt-mark hold libwebcore
# libwebcore set on hold.

# Release the hold
sudo apt-mark unhold libwebcore
# Canceled hold on libwebcore.
```

Purpose and privileges: `apt-mark` changes package selection state and requires root. Verification: `apt-mark showhold` should list the package when held and not list it after unholding.

> [!warning]+ A held package is a security exception
>
> Record every hold with a reason, an owner, and a review date. A hold that nobody remembers is a permanent vulnerability. See [[Patch-Compliance]] for exception handling.

## Automatic security updates: unattended-upgrades

Ubuntu and Debian can install updates automatically with the `unattended-upgrades` package.

```bash
# Install and enable (illustrative)
sudo apt install unattended-upgrades
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

The second command opens a configuration prompt. The main configuration file is `/etc/apt/apt.conf.d/50unattended-upgrades`, which defines which repositories are allowed to update automatically (typically the security pocket) and options such as whether to remove unused dependencies or reboot.

```text
# /etc/apt/apt.conf.d/50unattended-upgrades (illustrated excerpt)
Unattended-Upgrade::Allowed-Origins {
    "${distro_id}:${distro_codename}-security";
};
Unattended-Upgrade::AutoFixInterruptedDpkg "true";
Unattended-Upgrade::Remove-Unused-Dependencies "false";
Unattended-Upgrade::Automatic-Reboot "false";
```

Key settings:

- Allowed-Origins controls which repositories are updated automatically. Keeping this to the security pocket limits the change surface.
- AutoFixInterruptedDpkg helps recover from a failed dpkg operation.
- Remove-Unused-Dependencies set to false avoids surprising removals.
- Automatic-Reboot controls whether the system restarts after a kernel update. In a server environment this is usually false so reboots can be scheduled.

Check status and logs:

```bash
# Illustrative
systemctl status unattended-upgrades
grep -i unattended /var/log/dpkg.log | tail -n 5
```

Security implication: automatic updates shorten the exposure window, which is valuable, but they bypass human testing. They are best suited to less critical systems or to the narrow security pocket, with monitoring and clear logs. For critical systems, use a managed process with testing ([[Automated-Patch-Management]]).

## Troubleshooting

| Error or symptom | Likely cause | Response |
|---|---|---|
| Could not get lock | Another apt or dpkg process is running | Wait; check `ps aux | grep apt`; never delete a live lock |
| Unable to locate package | Wrong name or stale metadata | Run `sudo apt update`; check spelling |
| Version not found | Old version no longer in repositories | Use a snapshot or local archive for rollback |
| Held broken packages | Dependency conflict or hold | Inspect `apt-mark showhold` and read the full error |
| 401 Unauthorized from repository | Corporate proxy or expired credential | Check network configuration and credentials |
| Partial upgrade after power loss | Interrupted dpkg | Run `sudo dpkg --configure -a` with care |

`dpkg --configure -a` completes any half-configured packages. It is a repair action, so take a snapshot before using it on an important system.

## Security and operational best practices

- Refresh metadata before every patch cycle.
- Prefer the security pocket for urgent fixes and use `--simulate` for unfamiliar changes.
- Verify with `dpkg -s` or `dpkg -l`, not just the exit code.
- Track held packages as documented exceptions.
- Keep at least one previous kernel installed for rollback.
- Use automatic updates selectively and monitor their logs.
- Never add untrusted repositories or disable signature verification.

## Summary

APT manages Debian and Ubuntu updates through a clear sequence: `apt update` refreshes metadata, `apt list --upgradable` and `apt-cache policy` identify what can change, `apt upgrade` or `apt full-upgrade` applies changes, and `dpkg -l`, `dpkg -s`, and `apt-cache show` inspect the result. `apt install --reinstall` repairs a package, `apt-mark` holds or releases versions, and `unattended-upgrades` automates security fixes. Signature verification, careful handling of `full-upgrade` and holds, and explicit verification keep the process safe.

## References

- [Ubuntu Server Documentation: Software and package management](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [APT User's Guide](https://www.debian.org/doc/manuals/apt-guide/) — Debian Project, current. Accessed 2026-11-23.
- [dpkg man page](https://man7.org/linux/man-pages/man1/dpkg.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [apt man page](https://manpages.ubuntu.com/manpages/noble/en/man8/apt.8.html) — Ubuntu manpages, Ubuntu 24.04 (Noble), current. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Package management](https://documentation.ubuntu.com/server/how-to/software/package-management/) — Ubuntu community documentation, current. Accessed 2026-11-23.
