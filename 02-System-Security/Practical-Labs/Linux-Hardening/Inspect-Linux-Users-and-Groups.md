---
title: Inspect Linux Users and Groups
aliases:
  - Linux User Audit
  - Users and Groups Inspection
  - Local Account Review Linux
tags:
  - system-security
  - linux-hardening
  - identity
  - lab
type: lab
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Inspect Linux Users and Groups

> [!info]+ Key idea
>
> Every process and file on a Linux system is owned by a user and a group, so the account list is the starting point for any hardening effort. This lab teaches you to inventory local accounts, understand the files that define them, and find accounts with dangerous privileges.

## Lab Title

Inspect Linux Users and Groups on an Isolated Ubuntu Virtual Machine.

## Objective

By the end of this lab you will be able to list every local user and group, explain the fields in `/etc/passwd` and `/etc/group`, distinguish system accounts from human accounts, find accounts with administrator-level privileges (UID 0 or membership in privileged groups), check password and login status, and record your findings in a simple inventory. The goal is not to change accounts yet, but to build the habit of measuring before you modify.

## Difficulty Level

Beginner. You only need a terminal and the ability to read command output. Every command is explained, and no destructive change is required.

## Required Knowledge

Before starting, you should understand a few basic ideas. A user is an identity that can own processes and files, identified internally by a number called a user ID (UID). A group is a collection of users, identified by a group ID (GID), used to share permissions. The root account is the built-in administrator with UID 0 and full control. A system or service account is an identity used by background programs (daemons) rather than a person; it is often given a non-login shell such as `/usr/sbin/nologin` so nobody can sign in with it interactively. If these terms are new, read [[User-Account-Hardening]] and [[Principle-of-Least-Privilege]] first; they explain why unnecessary accounts increase attack surface.

## Required Tools

- A host computer with VirtualBox or VMware Workstation Player.
- An Ubuntu 24.04 LTS virtual machine (VM) with a host-only network adapter.
- A terminal emulator and a text editor such as VS Code.
- Standard utilities already present in Ubuntu: `id`, `getent`, `awk`, `cut`, `passwd`, `chage`, `lastlog`, and `sudo`. No extra packages are needed.

## Lab Environment

You will work inside a single Ubuntu 24.04 LTS VM on an isolated host-only network. The host-only adapter gives the VM an address on `192.168.56.0/24` and cannot route to the internet or to your real LAN. Use the dummy account `labuser` with the dummy password `Lab-Only-Password-123`. Never use a real username, password, or any account from a production system in this lab. Take a snapshot of the VM before you begin, named `pre-user-audit`, so you can return to a clean state at any time.

## Network and System Architecture

The diagram shows the isolated lab. The workstation reaches the VM only through the private virtual switch. The snapshot is a saved copy of the VM disk that you can restore.

```mermaid
flowchart TD
    HOST["Workstation / host OS (192.168.56.1)"]
    SWITCH["Host-only virtual switch (192.168.56.0/24)"]
    VM["Ubuntu 24.04 LTS lab VM (192.168.56.10)"]
    USER["labuser (dummy human account)"]
    SVC["svc_backup (dummy service account)"]
    SNAP["Snapshot: pre-user-audit"]
    HOST --- SWITCH
    SWITCH --- VM
    VM --- USER
    VM --- SVC
    VM --- SNAP
```

The two accounts in the diagram are invented for practice. `labuser` represents a person and `svc_backup` represents a non-login service identity. The rest of the lab shows how to tell them apart from real output.

## Safety Requirements

Use only the isolated VM described above. Do not run these commands against a server you do not own, and do not copy real account names or password hashes into your notes. Reading `/etc/passwd` is harmless, but reading `/etc/shadow` requires root and exposes password hashes; treat any hash you see as sensitive and never paste it into a shared document. Take the snapshot before starting, and keep all example values dummy. A mistake here can expose credentials, so stay inside the lab network.

## Initial System State

Start from the snapshot-ready VM. Sign in as `labuser` and open a terminal. Create one practice service account so there is something realistic to inspect (this is reversible and uses only dummy values):

```bash
sudo useradd -m -s /usr/sbin/nologin svc_backup
```

Purpose: `useradd` creates a local account, `-m` makes a home directory, and `-s` sets the login shell to `/usr/sbin/nologin`, which prevents interactive sign-in. `sudo` is required because account creation changes system files. Verification: `getent passwd svc_backup` should show the new entry. If the command reports that the user already exists, continue; the account may have been created in a previous run.

## Step-by-Step Procedure

1. Identify who you are currently signed in as with `whoami` and `id`. This confirms your starting identity before you inspect others.
2. List all local accounts by reading the account database with `getent passwd`. Count how many entries exist.
3. Examine the structure of one line of `/etc/passwd` so you understand what each colon-separated field means.
4. List all groups with `getent group`, then find which groups `labuser` belongs to with `groups labuser`.
5. Find every account with UID 0 using `awk`. More than one UID 0 account is a common hardening finding.
6. Inspect privileged group membership (for example `sudo`, `adm`, and `root`) to see who can escalate.
7. Check password status and aging for each human account with `passwd -S` and `chage -l`.
8. Review recent login activity with `lastlog` and `last` to spot dormant or unexpectedly active accounts.
9. Write the findings into a short inventory file in your home directory for later comparison.

## Commands and Scripts

Run these in the VM terminal. Each block has a purpose and explanation.

```bash
# Purpose: confirm current identity and group memberships.
whoami
id
groups labuser
```

`whoami` prints the effective username. `id` prints the UID, primary GID, and all supplementary groups; a result showing `uid=1000(labuser)` is normal. `groups labuser` lists every group the account belongs to. All three are unprivileged and safe.

```bash
# Purpose: read the local account database and split it into a name list.
getent passwd
cut -d: -f1 /etc/passwd | sort
```

`getent passwd` reads accounts from the system's configured name-service sources (normally the local `/etc/passwd` file) and prints one line per account. `cut -d: -f1` extracts the first colon-separated field (the username) and `sort` orders the list. The `-d` flag sets the delimiter and `-f` selects the field.

```bash
# Purpose: explain the seven fields of a passwd line.
# Example output on Ubuntu 24.04 (illustrative):
# labuser:x:1000:1000:Lab User,,,:/home/labuser:/bin/bash
```

The seven fields, in order, are: username; password marker (`x` means the real hash is in `/etc/shadow`); UID; GID; comment or full name; home directory; and login shell. A shell of `/usr/sbin/nologin` or `/bin/false` marks a non-interactive service account.

```bash
# Purpose: find accounts with UID 0 (full administrator privileges).
awk -F: '($3 == 0) {print $1, $3, $7}' /etc/passwd
```

`-F:` sets the field separator to a colon. The condition `$3 == 0` selects lines where the third field (UID) is zero. The action prints the name, UID, and shell. On a clean system only `root` should appear; an extra name is a finding to investigate.

```bash
# Purpose: list members of privileged groups.
getent group sudo
getent group adm
getent group root
```

Each command prints the group name, password marker, GID, and member list. Membership in `sudo` grants the ability to run commands as root, and `adm` often grants read access to logs, so both deserve close review.

```bash
# Purpose: check password and login status for a human account.
sudo passwd -S labuser
sudo chage -l labuser
sudo lastlog -u labuser
```

`passwd -S` reports whether a password is set (`P`), locked (`L`), or empty (`NP`). `chage -l` shows password aging policy such as maximum age and last change date. `lastlog -u` shows the most recent login. These require `sudo` because they read protected account metadata.

```bash
# Purpose: save a simple inventory for later comparison.
{
  echo "Linux account inventory"
  echo "Generated by: $(whoami)"
  getent passwd | cut -d: -f1,3 | sort
} > ~/user-inventory.txt
```

The braces group several commands, and `>` redirects all output into a file in the home directory. Verification: `cat ~/user-inventory.txt` shows the saved list.

## Expected Output

You should observe that `root` is the only UID 0 account, that `labuser` has UID 1000 and a `/bin/bash` shell, and that `svc_backup` has a high UID and a `/usr/sbin/nologin` shell. The group commands should show `labuser` in `sudo` if it was added during VM setup. All output is real text from the commands; the exact numbers depend on how accounts were created, so treat any example values you write down as illustrative rather than captured truth.

## Technical Explanation

Linux stores local identity data in plain-text database files. `/etc/passwd` holds account names, UIDs, GIDs, home directories, and shells but not password hashes; the separate `/etc/shadow` file holds the hashes and is readable only by root. This split exists so that ordinary programs can look up user names without gaining access to password material. The `getent` command queries the Name Service Switch (the system's configured lookup sources), which means it also works if the VM is later joined to LDAP or another directory, whereas reading `/etc/passwd` directly would miss those accounts.

UID 0 is special because the kernel treats it as the superuser. Any process running with UID 0 bypasses most permission checks, so an unexpected second UID 0 account is effectively a hidden administrator. This is why the `awk` check matters more than simply counting names. Group membership matters for a similar reason: the `sudo` group is granted root privileges through the sudoers policy, and `adm` typically grants access to system logs. An attacker who compromises a member of these groups inherits far more power than a normal user.

Service accounts exist so daemons can run with an identity separate from any human. Giving them a non-login shell reduces the chance that someone can use them to open an interactive session, and giving them no valid password blocks password-based sign-in. Checking `passwd -S` reveals the account state: `L` means locked, `NP` means no password has been set, and `P` means a password is present. Dormant accounts that still have passwords are a common finding during audits because they expand attack surface without providing value.

## Verification Procedure

A change you cannot verify is not a completed change. Re-run the key checks and confirm the expected state:

```bash
awk -F: '($3 == 0) {print $1}' /etc/passwd
getent passwd svc_backup
sudo passwd -S svc_backup
cat ~/user-inventory.txt
```

The first command should print only `root`. The second should show `svc_backup` with `/usr/sbin/nologin`. The third should report the account as locked or with no usable password (`L` or `NP`), since `useradd` without `-p` does not set a password. The fourth should display your saved inventory. If any check differs, investigate before moving on.

## Common Errors

- Running `awk` without `-F:` produces no useful match because the default separator is whitespace, not a colon.
- Expecting `/etc/shadow` to be readable as `labuser`; it is not, and `sudo` is required for password-status checks.
- Confusing the comment field (full name) with the username; the username is always the first field.
- Assuming every high-UID account is a human; service accounts also occupy the high range on many distributions.

## Troubleshooting

If `getent passwd` returns nothing, check that you are in the VM and not on the host. If `sudo` asks for a password, enter the dummy `Lab-Only-Password-123`. If `useradd` reports that `svc_backup` already exists, the VM was not reset; restore the `pre-user-audit` snapshot and repeat. If output looks unfamiliar, compare it field by field with the illustrative line in the Commands section rather than guessing.

## Security Observations

The account inventory is a live picture of who can act on the system. Human accounts with root-level group membership concentrate power and should be few. Service accounts with login shells are a weakness because they give an attacker a convenient interactive target. Dormant accounts with passwords are also a weakness: they are rarely monitored, so misuse can go unnoticed. In a real environment you would repeat this audit on a schedule and compare inventories to detect drift, a topic expanded in [[Configuration-Drift]] and [[Security-Baseline-Validation]]. This lab links to [[Attack-Surface]] because each unnecessary account is an extra way into the host.

## Cleanup Procedure

Remove only the practice account you created, then restore the snapshot if you want the VM exactly as it was:

```bash
sudo userdel -r svc_backup
rm -f ~/user-inventory.txt
```

`userdel -r` removes the account and its home directory and mail spool; `sudo` is required. Verify with `getent passwd svc_backup`, which should return no output. If you created other practice accounts, remove them the same way. Finally, shut down the VM and restore the `pre-user-audit` snapshot from your hypervisor menu so no lab state persists. Do not skip the snapshot restore if you plan to reuse the VM for other labs.

## Questions

1. Why does Linux keep password hashes in `/etc/shadow` instead of `/etc/passwd`?
2. What does a shell of `/usr/sbin/nologin` tell you about an account?
3. Which field does `awk -F: '($3 == 0)'` examine, and why is it security-relevant?
4. How would you tell a service account from a human account using only `getent passwd` output?
5. Why is an unexpected second UID 0 account more serious than an ordinary new user?

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-23.
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/) — Canonical. Accessed 2026-11-23.
- [passwd(5) — Linux manual page](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project. Accessed 2026-11-23.
- [shadow(5) — Linux manual page](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project. Accessed 2026-11-23.
- [useradd(8) — Linux manual page](https://man7.org/linux/man-pages/man8/useradd.8.html) — Linux man-pages project. Accessed 2026-11-23.
- [NIST SP 800-53 Rev. 5: Security and Privacy Controls](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST, 2020, updated 2022. Accessed 2026-11-23.
