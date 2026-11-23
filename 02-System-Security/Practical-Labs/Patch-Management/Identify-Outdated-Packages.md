---
title: "Identify Outdated Packages"
aliases:
  - Outdated Package Discovery
  - apt List Upgradable Lab
tags:
  - system-security
  - patch-management
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Identify Outdated Packages

> [!info]+ Key idea
>
> Finding outdated software means comparing the versions you have with the versions your trusted repositories offer. This lab refreshes package metadata, lists what can be upgraded, simulates the upgrade without changing anything, and separates security fixes from ordinary updates.

> [!warning]+ Authorisation boundary
>
> Work only on owned virtual machines on an internal or host-only network. Never scan public IP addresses and never modify a system without written authorisation. All addresses and credentials here are private lab values.

## Lab Title

Identify Outdated Packages — discovering available updates on an owned Ubuntu 24.04 LTS virtual machine without installing them.

## Objective

By the end of this lab you will be able to:

1. Refresh the local APT metadata with `apt update` and explain what it changes.
2. List upgradable packages with `apt list --upgradable`.
3. Simulate a full upgrade with `apt-get -s upgrade` and read the plan.
4. Compare Installed and Candidate versions with `apt-cache policy`.
5. Separate security updates from routine updates using repository information.
6. Record a small list of findings with versions for the next lab.

This lab implements [[Patch-Identification]] and feeds [[Patch-Prioritization]]. It continues directly from [[Inspect-Installed-Packages]].

## Difficulty Level

Beginner to intermediate. Commands are mostly read-only; only `apt update` changes local metadata, and it is safe and reversible in a lab.

## Required Knowledge

Review these notes first:

- [[Linux-APT]] — what `apt update` does and how Candidate versions are chosen.
- [[Patch-Identification]] — how an advisory becomes a named package update.
- [[Patch-Prioritization]] — why not every upgradable package is equally urgent.
- How the source lists described in [[Linux-APT]] control which versions are visible.

## Required Tools

- An owned Ubuntu 24.04 LTS VM with host-only or internal networking.
- Internet access to Ubuntu's repositories during `apt update`, or a local lab mirror. The VM must never be bridged to a network containing real machines; if you use NAT only for package downloads, disable it afterwards.
- `apt`, `apt-get`, `apt-cache`, and `grep`.
- The inventory output from the previous lab.
- A VM snapshot taken before starting.

## Lab Environment

| Role | Hostname | Address | Operating system |
|---|---|---|---|
| Target VM | `lab-pkg` | `192.168.56.22` | Ubuntu 24.04 LTS |
| Network | — | `192.168.56.0/24` | Host-only; temporary NAT only for metadata refresh |

## Network and System Architecture

```mermaid
flowchart TD
    SRC["Ubuntu repositories (lab mirror or approved mirror)"] -->|"apt update"| IDX["Local package index (/var/lib/apt/lists/)"]
    DB[("/var/lib/dpkg/status")] --> CMP["Version comparison"]
    IDX --> CMP
    CMP --> LIST["apt list --upgradable"]
    CMP --> SIM["apt-get -s upgrade (simulation)"]
    CMP --> POL["apt-cache policy (installed vs candidate)"]
```

`apt update` does not install anything. It downloads small index files into `/var/lib/apt/lists/`. APT then compares each installed version from the dpkg database with the newest Candidate version in that index. This design is important: if you never refresh the index, `apt list --upgradable` may confidently report an empty list even when fixes exist.

## Safety Requirements

> [!warning]+ Isolate and snapshot first
>
> Use an isolated VM on a host-only or internal network. Take a snapshot before any configuration change. Do not use production systems.

Specific rules for this lab:

- Never scan public IP addresses or unauthorised systems.
- Do not run `apt upgrade` or `apt full-upgrade` here. That is the next lab. The `-s` flag makes the simulation read-only.
- If you enable NAT temporarily to reach a mirror, turn it off before any scanning labs so the vulnerable target stays isolated.
- Record the repository URLs you see; an unexpected source can change which "updates" are offered.
- Use only the dummy credentials above.

## Initial System State

The VM has the baseline inventory from [[Inspect-Installed-Packages]]. Several packages are behind their repository versions, including a security fix for the SSH server and a routine fix for a library. No `apt update` has been run since installation. The snapshot `before-outdated-lab` exists.

## Step-by-Step Procedure

1. Record the current package sources.
2. Refresh metadata with `apt update` and read its summary lines.
3. List upgradable packages and count them.
4. Show installed versus candidate versions for three interesting packages.
5. Simulate the upgrade and read the plan, including how much data would change.
6. Identify which updates come from the security pocket.
7. Write a findings table with package names and versions.
8. Verify that no packages were actually changed.

## Commands and Scripts

Record sources. This prints active repository lines and skips comments:

```bash
grep -RhE '^(deb|deb-src)' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

Refresh metadata. `sudo` is required because APT writes to `/var/lib/apt/lists/`:

```bash
sudo apt update
```

Read the summary. Lines such as `5 packages can be upgraded` are the quickest signal. For a count without reading the whole output:

```bash
apt list --upgradable 2>/dev/null | tail -n +2 | wc -l
```

`tail -n +2` drops the header line, and `wc -l` counts the rest.

Show versions for a chosen package:

```bash
apt-cache policy openssh-server nginx libc6
```

Simulate the upgrade. The `-s` flag means simulate; it prints the plan without downloading or installing:

```bash
apt-get -s upgrade
```

For a concise list of what would change:

```bash
apt-get -s upgrade | grep -E '^(Inst|Conf) '
```

`Inst` lines are packages that would be installed or upgraded; `Conf` lines are configuration steps.

Check the Ubuntu update-notifier counter if installed:

```bash
/usr/lib/update-notifier/apt-check --human-readable 2>/dev/null
```

## Expected Output

Illustrative output from Ubuntu 24.04 LTS:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ apt list --upgradable 2>/dev/null | grep -E '^(openssh-server|libc6|nginx)/'
libc6/jammy-updates,jammy-security 2.35-0ubuntu3.8 amd64 [upgradable from: 2.35-0ubuntu3.7]
nginx/jammy-updates 1.24.0-2ubuntu7.4 amd64 [upgradable from: 1.24.0-2ubuntu7.3]
openssh-server/jammy-security 1:9.6p1-3ubuntu13.6 amd64 [upgradable from: 1:9.6p1-3ubuntu13.5]

$ apt-get -s upgrade | grep -E '^Inst ' | head -n 3
Inst libc6 [2.35-0ubuntu3.7] (2.35-0ubuntu3.8 Ubuntu:22.04/jammy-updates)
Inst openssh-server [1:9.6p1-3ubuntu13.5] (1:9.6p1-3ubuntu13.6 Ubuntu:22.04/jammy-security)
Inst nginx [1.24.0-2ubuntu7.3] (1.24.0-2ubuntu7.4 Ubuntu:22.04/jammy-updates)
```

The suffix `-security` on the source identifies a security update, which normally deserves faster attention than the routine `-updates` fix. Treat this output as illustrative; your versions and counts will differ.

Sample findings table for your lab note:

| Package | Installed version | Candidate version | Source pocket | Type |
|---|---|---|---|---|
| `openssh-server` | `1:9.6p1-3ubuntu13.5` | `1:9.6p1-3ubuntu13.6` | `-security` | Security |
| `libc6` | `2.35-0ubuntu3.7` | `2.35-0ubuntu3.8` | `-updates` | Routine |
| `nginx` | `1.24.0-2ubuntu7.3` | `1.24.0-2ubuntu7.4` | `-updates` | Routine |

## Technical Explanation

Ubuntu and Debian publish packages into pockets. The base release contains the versions shipped at launch; `-updates` holds stable bug fixes; `-security` holds fixes for confirmed security vulnerabilities. When `apt update` downloads the indexes, each package entry records which pocket offers it. That is why `apt list --upgradable` can show the source in the version name, and why the same version number might appear in more than one pocket.

The Candidate version is the version APT would install if you asked it to. It is chosen by pinning rules and the contents of the source lists; the highest priority candidate wins. `apt-cache policy` exposes this decision explicitly, showing an Installed line, a Candidate line, and a version table. Reading it prevents a subtle mistake: a newer version can exist in a repository you have not enabled, so it will never be offered as a candidate.

Simulation with `apt-get -s upgrade` is valuable because it reveals dependencies and service restarts before any change. If a simulated upgrade proposes removing packages, that is a warning sign to investigate with `apt-get -s full-upgrade` and human review. This habit underpins the testing discipline in [[Patch-Testing]] and the safety of [[Patch-Deployment]].

Held packages are another wrinkle. `apt-mark showhold` lists packages pinned to their current version. A held package will not appear in a normal upgrade plan even if it is outdated, so check holds whenever a list looks suspiciously short.

## Verification Procedure

1. Re-run `apt-cache policy openssh-server` and confirm that Installed and Candidate differ, proving there is something to fix.
2. Run `apt-get -s upgrade` again and confirm the package count matches `apt list --upgradable`.
3. Run `dpkg -s openssh-server | grep '^Version'` and confirm it still shows the old version, proving the simulation changed nothing.
4. Run `apt-mark showhold` and note any held packages.
5. Save the findings table into your lab notes as input to the prioritisation step.

## Common Errors

- Reading `apt list --upgradable` without running `apt update` first and trusting an empty result.
- Confusing the Candidate version with the Installed version in `apt-cache policy` output.
- Assuming every `-security` update is more urgent than every `-updates` fix without considering exposure; prioritisation is covered in [[Patch-Prioritization]].
- Forgetting `sudo` on `apt update`, which fails to write the package index.
- Leaving NAT enabled on the vulnerable VM after the lab, breaking network isolation.

## Troubleshooting

If `apt update` reports signature or `NO_PUBKEY` errors, the repository key is missing or stale; in a lab you should fix the source configuration rather than disabling verification. If it reports temporary DNS failures, check the VM's network adapter before repeating. If `apt list --upgradable` shows far fewer packages than expected, check `apt-mark showhold` and review the source list. If a package appears upgradable but `apt-get -s upgrade` does not include it, it may be held or blocked by dependency conflicts; read the full simulation output instead of filtering it.

## Security Observations

An outdated package is not automatically an exploitable one. Exposure matters: an SSH server reachable on the lab network is more urgent than a library used only by an offline tool. The security pocket is a strong signal but not a complete risk score. To make a defensible decision you will later combine version data with a vulnerability feed, a scanner finding, and the asset's role, which is the subject of [[Risk-Based-Vulnerability-Management]]. For now, the key habit is to record exact Installed and Candidate versions so every later claim can be checked.

## Cleanup Procedure

No packages were installed in this lab. Remove temporary output files if you wish. If you enabled NAT temporarily to reach a mirror, disable it now and confirm the VM is back on the host-only network only. Restore the `before-outdated-lab` snapshot if you accidentally upgraded anything.

## Questions

1. Why must `apt update` run before `apt list --upgradable` is trusted?
2. What does the `-s` flag on `apt-get` guarantee, and why is that useful here?
3. How can you tell a security update from a routine update in the output?
4. What is a held package and how does it affect the upgrade list?
5. Why is an outdated version not the same thing as an exploitable vulnerability?

## References

- [apt manual page](https://manpages.debian.org/stable/apt/apt.8.en.html) — Debian project, current stable. Accessed 2026-11-23.
- [apt-cache manual page](https://manpages.debian.org/stable/apt/apt-cache.8.en.html) — Debian project, current stable. Accessed 2026-11-23.
- [Ubuntu Server Documentation: Package management](https://documentation.ubuntu.com/server/how-to/software/package-management/) — Canonical, current. Accessed 2026-11-23.
- [Ubuntu Security notifications](https://ubuntu.com/security/notices) — Canonical, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
