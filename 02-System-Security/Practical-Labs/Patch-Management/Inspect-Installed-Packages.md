---
title: "Inspect Installed Packages"
aliases:
  - Installed Package Inventory Lab
  - dpkg and APT Inspection
tags:
  - system-security
  - patch-management
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inspect Installed Packages

> [!info]+ Key idea
>
> You cannot patch what you have not inventoried. This lab builds a trustworthy picture of the software installed on an owned Linux VM by reading the package database directly, then compares two independent tools so you know the list is complete.

> [!warning]+ Authorisation boundary
>
> Work only on owned virtual machines on an internal or host-only network. Never scan public IP addresses and never modify a system without written authorisation. All addresses and credentials here are private lab values.

## Lab Title

Inspect Installed Packages — building a baseline software inventory on an owned Ubuntu 24.04 LTS virtual machine.

## Objective

By the end of this lab you will be able to:

1. Explain what a package manager and a package database are.
2. List installed packages with `dpkg -l`, `dpkg-query`, and `apt list --installed`.
3. Read a package's exact installed version with `dpkg -s` and `dpkg-query`.
4. Inspect the configured software repositories with `apt-cache policy`.
5. Produce a small, repeatable inventory command you can reuse in later labs.
6. Verify that two different tools report the same installed version.

This lab is the first step of the patch lifecycle described in [[Patch-Lifecycle]] and supports the asset work in [[Asset-Inventory]]. It uses the mechanics introduced in [[Package-Managers]] and [[Linux-APT]].

## Difficulty Level

Beginner. The commands are read-only and safe. The main challenge is learning to interpret version strings and package status flags.

## Required Knowledge

Review these notes first:

- [[Package-Managers]] — what dpkg and APT do and how they differ.
- [[Linux-APT]] — repositories, package versions, and `apt-cache`.
- [[Patch-Lifecycle]] — why inventory comes before identification.
- [[Asset-Inventory]] — how a software list supports risk decisions.

Basic shell skills (piping, redirecting output) are assumed from the prerequisites in the learning plan.

## Required Tools

- An owned Ubuntu 24.04 LTS VM on a host-only or internal network.
- A user account `labuser` with dummy password `P@ssw0rd-Lab-Only`.
- `dpkg`, `apt`, `apt-cache`, `grep`, `wc`, and `sort`.
- Optional: an RHEL-family VM for the `rpm -qa` comparison noted below.
- A VM snapshot, though this lab makes no changes.

## Lab Environment

| Role | Hostname | Address | Operating system |
|---|---|---|---|
| Target VM | `lab-pkg` | `192.168.56.22` | Ubuntu 24.04 LTS |
| Network | — | `192.168.56.0/24` | Host-only, no bridge |

All commands run locally on `lab-pkg`. No network scanning is involved.

## Network and System Architecture

```mermaid
flowchart LR
    DB[("/var/lib/dpkg/status (package database)")] --> DPKG["dpkg / dpkg-query"]
    DB --> APT["APT front end"]
    REPO[("Configured repositories (/etc/apt/sources.list.d/)")] --> CACHE["apt-cache policy"]
    DPKG --> OUT["Installed-package inventory"]
    APT --> OUT
    CACHE --> VER["Candidate vs installed version"]
```

The package database is the local source of truth for what is installed. APT reads that same database but adds knowledge of remote repositories, which is why `apt-cache policy` can show both an installed version and a candidate version. Keeping these two views separate prevents a common error: mistaking the newest available version for the one actually on disk.

## Safety Requirements

> [!warning]+ Isolate and snapshot first
>
> Use an isolated VM on a host-only or internal network. Take a snapshot before any configuration change. Do not use production systems.

Specific rules for this lab:

- Never scan public IP addresses or unauthorised systems. This lab performs no scanning at all.
- All commands here are read-only. Do not run `apt upgrade` or `apt remove` in this lab; those belong to later labs.
- Treat package lists as sensitive inventory data. Do not publish them outside the lab.
- Use only the dummy credentials above.

## Initial System State

The VM is a freshly installed Ubuntu 24.04 LTS system with the OpenSSH server, `curl`, `nginx`, and a few libraries installed. The package database at `/var/lib/dpkg/status` is populated. APT sources are the standard Ubuntu repositories. No updates have been applied since installation, so some packages are already behind the repository versions; you will discover those in the next lab.

## Step-by-Step Procedure

1. Confirm the operating system version so results are reproducible.
2. Count installed packages with two different commands and compare.
3. List packages with `dpkg -l` and filter for a few known names.
4. Query exact versions using `dpkg -s` and `dpkg-query`.
5. List packages through APT with `apt list --installed`.
6. Inspect repository sources and the candidate versions with `apt-cache policy`.
7. Create a small reusable inventory script and save its output.
8. Verify that both tools agree on the version of a chosen package.

## Commands and Scripts

Confirm the OS release. `cat` prints a file; `/etc/os-release` is the standard description file:

```bash
cat /etc/os-release | grep -E '^(PRETTY_NAME|VERSION_ID)='
```

Count installed packages. `dpkg -l` lists packages with status flags; the `ii` flag means installed and configured. `grep -c` counts matching lines, and `awk` selects the second column:

```bash
dpkg -l | grep -c '^ii'
dpkg --get-selections | grep -c 'install$'
```

List and filter. `dpkg -l` columns are: desired action, status, name, version, architecture, and description:

```bash
dpkg -l | grep -E '^ii\s+(openssh-server|nginx|curl)\s'
```

Query an exact version. `dpkg -s` shows full status including Version; `dpkg-query -W -f` formats output with a custom template:

```bash
dpkg -s openssh-server | grep -E '^(Package|Status|Version):'
dpkg-query -W -f='${binary:Package}\t${Version}\n' openssh-server
```

In the format string, `${binary:Package}` is the package name and `${Version}` is the installed version; `\t` and `\n` are tab and newline.

List through APT. `apt list --installed` reads the same database but prints a friendlier view; the second field after the slash shows the installed version:

```bash
apt list --installed 2>/dev/null | grep -E '^(openssh-server|nginx|curl)/'
```

Inspect repositories. `apt-cache policy` shows the installed version and the candidate version for each package, plus the source repository:

```bash
apt-cache policy nginx
```

A small reusable inventory script:

```bash
# Save as ~/inspect-packages.sh, then run with bash ~/inspect-packages.sh
#!/usr/bin/env bash
set -euo pipefail
echo "Host: $(hostname)"
echo "OS: $( . /etc/os-release; echo "$PRETTY_NAME" )"
echo "Kernel: $(uname -r)"
echo "Installed package count: $(dpkg -l | grep -c '^ii')"
echo "--- selected packages ---"
dpkg-query -W -f='${binary:Package}\t${Version}\n' \
  openssh-server nginx curl 2>/dev/null | sort
```

`set -euo pipefail` makes the script fail loudly on errors and undefined variables, which is good practice for anything you will reuse.

## Expected Output

Illustrative output from Ubuntu 24.04 LTS:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ dpkg -s openssh-server | grep -E '^(Package|Status|Version):'
Package: openssh-server
Status: install ok installed
Version: 1:9.6p1-3ubuntu13.5

$ dpkg-query -W -f='${binary:Package}\t${Version}\n' openssh-server nginx curl
curl       7.81.0-1ubuntu1.16
nginx      1.24.0-2ubuntu7.3
openssh-server 1:9.6p1-3ubuntu13.5

$ apt-cache policy nginx
nginx:
  Installed: 1.24.0-2ubuntu7.3
  Candidate: 1.24.0-2ubuntu7.4
```

Versions vary by release and mirror. The epoch prefix `1:` in the OpenSSH version is part of Debian versioning and must be kept when comparing versions.

## Technical Explanation

A package is an archive containing files plus metadata such as version, dependencies, and maintainer scripts. A package manager installs, removes, and tracks packages so the system knows what is present. On Debian and Ubuntu, `dpkg` is the low-level tool that unpacks packages and maintains the database at `/var/lib/dpkg/status`. APT is a higher-level front end that resolves dependencies and fetches packages from repositories listed under `/etc/apt/sources.list.d/`. The relationship is explained more fully in [[Package-Managers]].

The status flags in `dpkg -l` are two letters. The first is the desired action (`i` for install, `r` for remove); the second is the current state (`i` for installed, `c` for config files only, `F` for half-configured). A healthy installed package shows `ii`. Counting `^ii` lines is therefore a reliable inventory measure, while an `iF` or `iU` flag signals a broken installation worth investigating.

Version strings are not plain numbers. Debian and Ubuntu versions may include an epoch (`1:`), an upstream version, and a distribution revision (`-3ubuntu13.5`). Comparing them correctly requires the package manager's own comparison logic, which is why the next lab uses APT to decide what is outdated rather than comparing strings by hand.

On RHEL-family systems the equivalent database lives in RPM, and the equivalent command is `rpm -qa`. The principle is the same: read the local database, not a guess. That path belongs to [[Linux-DNF]].

## Verification Procedure

1. Compare counts from `dpkg -l | grep -c '^ii'` and `dpkg --get-selections | grep -c 'install$'`; they should be equal.
2. For `openssh-server`, confirm that `dpkg -s` and `dpkg-query` print the same Version string.
3. Confirm that `apt-cache policy` lists the same Installed version as `dpkg -s`.
4. Run the inventory script twice and confirm the output is stable.
5. Save the output into a lab note as the baseline for the next lab.

## Common Errors

- Using `dpkg -l` without filtering and assuming the first column is the version; it is the desired action.
- Comparing version strings manually and misreading epochs or distribution revisions.
- Running `apt list --installed` without updating first and expecting candidate versions to be current; this lab does not run `apt update` deliberately.
- Forgetting that `grep` patterns are case-sensitive and package names are lowercase.
- Using `rpm -qa` on an Ubuntu system, which returns a command-not-found error.

## Troubleshooting

If `dpkg -l` shows packages with `iF` or `iU` status, note them as findings and investigate with `sudo dpkg --audit` before patching. If `dpkg-query` returns no output for a package name, the package may not be installed or the name may differ; search with `dpkg -l | grep -i <term>`. If the inventory script fails under `set -u`, check that every referenced environment variable is defined. If command output is too long, pipe through `less` or redirect to a file rather than scrolling.

## Security Observations

An installed-package inventory is more than a list for auditors. It defines the attack surface: every package is code that may contain a vulnerability, and an unused package still contributes risk if it is reachable. This is the practical link to [[Attack-Surface]] and [[Unnecessary-Services]]. Recording exact versions now lets you answer later questions such as "was this host affected when the advisory appeared?" A trustworthy inventory also makes rollback possible, because you know the precise state to restore. The next lab builds on this baseline to find outdated packages; the patch inventory report later in this category turns it into a deliverable.

## Cleanup Procedure

This lab makes no persistent changes. Remove any temporary output files you created with `rm ~/inspect-packages.sh` if you do not want to keep the script, or keep it as the starting point for the automation labs. Revert the VM snapshot only if you accidentally installed or removed something.

## Questions

1. Why is the local package database a better source of truth than `apt-cache policy` alone?
2. What does the `ii` status mean, and why does counting it give a reliable installed-package count?
3. Explain why version strings such as `1:9.6p1-3ubuntu13.5` should not be compared with a simple numeric sort.
4. How does an installed-package inventory support vulnerability prioritisation?
5. What command would you use on an RHEL-family VM, and what database does it read?

## References

- [dpkg manual page](https://man7.org/linux/man-pages/man1/dpkg.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [apt manual page](https://manpages.debian.org/stable/apt/apt.8.en.html) — Debian project, current stable. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Package management](https://documentation.ubuntu.com/server/how-to/software/package-management/) — Canonical, current. Accessed 2026-11-23.
- [Debian Policy Manual: Version control](https://www.debian.org/doc/debian-policy/ch-controlfields.html#version) — Debian project, current. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
