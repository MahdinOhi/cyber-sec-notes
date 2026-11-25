---
title: File Integrity Lab
aliases:
  - File Integrity Lab
  - AIDE Monitoring Lab
tags:
  - operating-system-security
  - linux-security
  - forensics
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# File Integrity Lab

> [!info]+ Key idea
>
> File integrity monitoring detects changes to important files by comparing current hashes with a trusted baseline. This lab builds a baseline with AIDE in a disposable VM, makes a controlled change, and reads the report that identifies exactly what changed.

## Title and Objective

This lab is called File Integrity Lab. The objective is to understand how file integrity monitoring works and how to operate it safely. You will initialise an AIDE database in an isolated Ubuntu VM, add a baseline, make a harmless change to a test file, run a check, and interpret the added, changed, and removed entries. You will also use a simple shell hash check to show the underlying idea.

The theory behind this lab is in [[File-Integrity-Monitoring-OS]]. It relates to [[Audit-Rules-Lab]].

## Difficulty

Intermediate. Basic shell skills are enough, and hashing is explained from first principles.

## Learning Outcomes

After you finish this lab you can:

1. Explain how a hash-based integrity check detects changes.
2. Initialise an AIDE database and run a check.
3. Interpret added, changed, and removed file entries in an AIDE report.
4. Use `sha256sum` to build a simple manual baseline.
5. Explain why the baseline database must be protected.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `integrity-vm` with a snapshot named `integrity-clean`.
- The `aide` package installed.
- The concept note [[File-Integrity-Monitoring-OS]].
- Familiarity with file permissions from [[Linux-Permissions-Lab]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `integrity-vm`.
- The `aide` package: `sudo apt install aide`.
- `sha256sum`, `diff`, and a text editor.
- Hypervisor snapshot support.

## Lab Environment

You work inside one Linux VM. AIDE monitors a small test directory that you create, not the whole filesystem, so the check finishes quickly. Take the `integrity-clean` snapshot before initialising the database.

The diagram shows the integrity checking cycle.

```mermaid
flowchart TD
    A["Initialize a trusted baseline database"] --> B["Files change over time"]
    B --> C["Run a check that hashes current files"]
    C --> D["Compare with stored baseline"]
    D --> E["Report added, changed, and removed files"]
    E --> F["Review and update the baseline if changes are approved"]
```

The cycle only works if the baseline was created when the system was known to be clean.

## Initial Configuration

Install AIDE and create the test directory.

```bash
# Purpose: install the AIDE integrity tool.
sudo apt update
sudo apt install -y aide

# Purpose: create a small monitored directory with test files.
mkdir -p ~/integrity-lab/monitored
echo "version one" > ~/integrity-lab/monitored/app.conf
echo "static data" > ~/integrity-lab/monitored/data.txt
ls -l ~/integrity-lab/monitored
```

`apt` installs AIDE. `mkdir -p` and `echo` create the test data. These steps need `sudo` only for installation.

If `aide` is not available, check the repository configuration. If the directory already exists, remove it with `rm -rf ~/integrity-lab` before repeating, since this is your own test directory.

## Safety Requirements

> [!warning]+ Scoped baseline only
>
> Configure AIDE to monitor only `~/integrity-lab/monitored` inside `integrity-vm`. Do not run an initialise over the whole filesystem in this lab, because it creates a large database and takes a long time. Do not store the baseline database outside the VM. Take the `integrity-clean` snapshot before initialising.

- Use only files you create in this lab.
- Do not approve changes automatically without reading the report.
- Do not replace the baseline database with an untrusted copy.
- Restore the snapshot if the VM state changes unexpectedly.

## Step-by-Step Procedure

1. Install AIDE and create the test directory as shown above.
2. Write an AIDE configuration that watches only the test directory.
3. Initialise the database with `aide --init` and move it into place.
4. Run a check immediately and confirm no changes are reported.
5. Build a manual SHA-256 baseline of the two test files with `sha256sum`.
6. Modify `app.conf` and add a new file to simulate a change.
7. Run `aide --check` and identify the added and changed entries.
8. Compare with the manual `sha256sum` baseline using `diff`.
9. Review the report, approve the change by updating the baseline, and confirm a clean check.
10. Remove the configuration and files, then restore the snapshot.

## Commands and Scripts

The AIDE configuration selects what to monitor. Save it as `~/integrity-lab/aide-lab.conf`.

```text
# Authorized lab use only, inside integrity-vm.
database=file:/home/labuser/integrity-lab/aide.db
database_out=file:/home/labuser/integrity-lab/aide.db.new
verbose=1

/home/labuser/integrity-lab/monitored {
  p,u,g,s,m,a,i,n,l,
}
```

Replace `labuser` with your login name. The rule letters choose which attributes to track: permissions, user, group, size, modification time, access time, inode, link count, and so on. Hashing is enabled by default for selected files.

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `aide --init -c CONF` | Create the initial baseline database | `--init`, `-c` config file | User or root | `AIDE, version ...` and `Start timestamp` lines |
| `mv DB.new DB` | Install the new baseline | None | Owner | No output |
| `aide --check -c CONF` | Compare current files with the baseline | `--check` runs a check | User or root | `Added entries`, `Changed entries`, `Removed entries` sections |
| `aide --update -c CONF` | Check then replace the baseline | `--update` updates after reporting | User or root | A report similar to check |
| `sha256sum FILE > baseline.txt` | Save a manual hash baseline | None | User | No output; file contains hashes |
| `sha256sum -c baseline.txt` | Verify files against saved hashes | `-c` check mode | User | `OK` or `FAILED` per file |
| `diff -u OLD NEW` | Show differences between baselines | `-u` unified format | User | Added and removed lines with plus and minus signs |

A small script demonstrates the manual hash method. Save it as `~/integrity-lab/manual-baseline.sh`.

```bash
#!/bin/bash
# Purpose: create and verify a simple SHA-256 baseline for test files.
# Authorized lab use only, inside integrity-vm.
set -euo pipefail
cd ~/integrity-lab/monitored
sha256sum app.conf data.txt > ~/integrity-lab/hashes.txt
echo "Baseline created:"
cat ~/integrity-lab/hashes.txt
echo "Verification now:"
sha256sum -c ~/integrity-lab/hashes.txt
```

Run it with `bash ~/integrity-lab/manual-baseline.sh`. After changing `app.conf`, run `sha256sum -c ~/integrity-lab/hashes.txt` to see the `FAILED` line for that file.

## Expected Output

Illustrative `aide --init` excerpt:

```text
AIDE, version 0.18.x
### AIDE database at /home/labuser/integrity-lab/aide.db.new initialized.
```

Illustrative clean `aide --check` result:

```text
AIDE found NO differences between database and filesystem. Looks okay!!
```

Illustrative report after changing and adding a file:

```text
Added entries:
f: /home/labuser/integrity-lab/monitored/newfile.txt
Changed entries:
f: /home/labuser/integrity-lab/monitored/app.conf
```

Illustrative manual hash baseline:

```text
d41d8cd98f00b204e9800998ecf8427e...  app.conf
e3b0c44298fc1c149afbf4c8996fb924...  data.txt
```

Hashes are illustrative placeholders for the purpose of showing format; your files will produce real hashes. Treat all output as illustrative and reproduce it in your VM.

## Technical Explanation

A file integrity tool stores a baseline of file attributes and cryptographic hashes. A hash is a fixed-length digest computed from file contents. SHA-256 produces a 256-bit digest, so even a one-byte change produces a completely different value. AIDE stores hashes together with metadata such as permissions, owner, group, size, and timestamps.

AIDE has two main operations. Initialise creates the baseline database from the current state. Check compares the current state with the database and reports differences as added, changed, or removed entries. Update performs a check and then replaces the database, which is how an approved change becomes the new baseline.

The baseline is only trustworthy if it was created when the system was clean. If an attacker changes a file before the baseline exists, the malicious state becomes the reference. For this reason, production deployments create the baseline during provisioning and store it on read-only media or a remote server.

The manual `sha256sum` method shows the core idea with minimal machinery. `sha256sum -c` reads lines of hash and filename pairs and reports `OK` or `FAILED` for each. It is useful for a small set of files, but it does not track metadata and does not scale to a whole system.

## Security Analysis

File integrity monitoring detects changes that other controls may miss. A replacement of a system binary, a new file in a web root, or a change to a configuration file can all be caught. This makes it valuable for detecting rootkit installation and unauthorized configuration changes.

The central operational challenge is change management. Legitimate updates also change files, so every alert must be reviewed. Approving an update means running `aide --update` after confirming the change is expected. An organisation that ignores alerts or blindly updates the baseline gains no protection.

Detection workflows compare AIDE reports with change records. An added executable in a directory that should only hold data is a strong signal. A changed configuration file with no matching change ticket deserves investigation. Correlating with audit events and boot measurements improves confidence; see [[Audit-Rules-Lab]] and [[Linux-Boot-Integrity-Lab]].

Mitigation is to protect the baseline, monitor the right paths, and forward reports to a central location. Limitations include the fact that integrity checking is retrospective, that a compromised root can alter both files and the local database, and that hashing every file is expensive. Monitoring a focused set of critical paths balances coverage and cost.

## Verification

- `aide --init` creates `aide.db.new` and moving it to `aide.db` allows checks to run.
- An immediate `aide --check` after initialisation reports no differences.
- After changing `app.conf` and adding `newfile.txt`, `aide --check` reports one changed and one added entry.
- `sha256sum -c` reports `FAILED` for the changed file and `OK` for the unchanged one.
- After `aide --update`, a new check reports no differences.
- The configuration file monitors only the test directory.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `aide --check` reports every file as changed | The baseline was not installed from `aide.db.new` | Move the new database over the configured database path |
| `aide` reports a database error | Wrong path in the configuration | Check the `database=` line and the file location |
| Too many files are reported | The rule covers a broad directory | Narrow the rule to the test directory |
| `sha256sum -c` reports no properly formatted lines | The baseline file is empty or malformed | Recreate it with `sha256sum FILE > hashes.txt` |
| Permission denied on the database | The user cannot write to the chosen path | Use a path inside your home directory or run with `sudo` |
| The check is very slow | The monitored tree is large | Restrict the rule to a small directory in the lab |

## Cleanup

1. Delete the AIDE database files with `rm -f ~/integrity-lab/aide.db ~/integrity-lab/aide.db.new`.
2. Delete the configuration and baseline files with `rm -f ~/integrity-lab/aide-lab.conf ~/integrity-lab/hashes.txt`.
3. Delete the monitored directory with `rm -rf ~/integrity-lab/monitored`.
4. Delete the helper script and remove the workspace with `rm -rf ~/integrity-lab`.
5. Shut down `integrity-vm` and restore the `integrity-clean` snapshot.

## Review Questions

1. Why must the baseline be created from a known clean state?
2. What is the difference between `aide --check` and `aide --update`?
3. Why does a one-byte change produce a completely different SHA-256 hash?
4. What does the manual `sha256sum -c` method not track?
5. Name one limitation of host-based file integrity monitoring.

## References

- [AIDE documentation — AIDE Project](https://aide.github.io/doc/), current. Accessed 2026-11-25.
- [aide(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/aide.1.html), current. Accessed 2026-11-25.
- [sha256sum(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/sha256sum.1.html), current. Accessed 2026-11-25.
- [NIST SP 800-57 Part 1 Rev. 5, Recommendation for Key Management — NIST](https://doi.org/10.6028/NIST.SP.800-57pt1r5), 2020. Accessed 2026-11-25.
- [MITRE ATT&CK, Technique T1542: Pre-OS Boot — MITRE](https://attack.mitre.org/techniques/T1542/), current. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, System and Information Integrity family — NIST](https://doi.org/10.6028/NIST.SP.800-53r5), 2020. Accessed 2026-11-25.
