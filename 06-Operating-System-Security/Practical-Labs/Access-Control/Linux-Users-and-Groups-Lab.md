---
title: Linux Users and Groups Lab
aliases:
  - Linux Users and Groups Lab
  - Linux Identity Lab
tags:
  - operating-system-security
  - access-control
  - linux
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Users and Groups Lab

> [!info]+ Key idea
>
> Linux decides who you are with numeric identifiers called a UID and a GID. This lab runs inside a disposable Ubuntu virtual machine and shows how accounts and groups are stored, created, inspected, and removed, and why those choices matter for security.

## Title and Objective

This lab is called Linux Users and Groups Lab. It is a hands-on exercise in an isolated Ubuntu 24.04 virtual machine. The objective is to understand how Linux represents people and services as accounts, how those accounts are grouped, and how to inspect and change them safely. You will work only with accounts you create inside the VM. You will never modify accounts on the host computer.

The theory behind this lab is in [[Linux-Users-and-Groups]], [[Linux-UID-and-GID]], [[etc-passwd]], [[etc-shadow]], and [[etc-group]]. Related practical work is in [[Linux-Permissions-Lab]].

## Difficulty

Beginner. You need only basic familiarity with a Linux terminal. Every command is explained, and no programming is required.

## Learning Outcomes

After you finish this lab you can:

1. Explain the difference between a user, a group, a UID, and a GID.
2. Read the fields in `/etc/passwd`, `/etc/shadow`, and `/etc/group`.
3. Distinguish a primary group from supplementary groups.
4. Create, modify, inspect, and delete a test user and a test group with the standard commands.
5. Explain why unused accounts and broad group membership are security risks.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine with a working console.
- Ability to take and restore a virtual machine snapshot.
- Basic terminal skills: running a command, reading output, and using `sudo`.
- The concept notes [[Linux-Users-and-Groups]] and [[Linux-UID-and-GID]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine named `identity-vm`.
- A hypervisor with snapshot support, such as VirtualBox or VMware Workstation.
- The `shadow` utilities (`useradd`, `usermod`, `userdel`, `groupadd`, `groupdel`), included by default on Ubuntu.
- Standard shell tools: `id`, `whoami`, `getent`, `stat`, `awk`, and `last`.
- A text editor such as `nano` (install with `sudo apt install nano` if missing).

## Lab Environment

The lab runs on a single virtual machine called `identity-vm`. It has no network role and needs no network access. You connect through the VM console or a local terminal inside the VM. You must take a snapshot named `identity-clean` before you change anything. All accounts you create are artificial test accounts with obvious names.

The diagram shows how a user creation command updates several files. The kernel and the Name Service Switch layer read those files when a process asks who a user is.

```mermaid
flowchart TD
    A["Administrator runs useradd"] --> B["System picks a free UID and GID"]
    B --> C["Entry added to /etc/passwd"]
    B --> D["Entry added to /etc/shadow"]
    B --> E["Private group added to /etc/group"]
    C --> F["NSS resolves names to IDs"]
    D --> F
    E --> F
    F --> G["id and whoami report identity"]
```

NSS means Name Service Switch, the library that maps user and group names to numbers. The diagram matters because one command changes several files, and all of them must agree.

## Initial Configuration

Confirm your identity and record the baseline account files. Run these in the VM.

```bash
# Purpose: confirm which account is running the commands.
whoami
id

# Purpose: count the existing accounts and save a baseline copy.
getent passwd | wc -l
cp /etc/passwd /etc/group ~/passwd-baseline.txt
```

The `whoami` command prints your current username. The `id` command prints your UID, GID, and group list. `getent passwd` reads accounts through NSS, so it shows local and network accounts. `wc -l` counts lines. `cp` makes a baseline you can compare later. These commands run as a normal user; reading `/etc/passwd` is allowed for everyone, but editing it is not.

If `getent` is missing, install the `libc-bin` package. If the copy fails with a permission error, check the destination path.

## Safety Requirements

> [!warning]+ Isolated VM only
>
> Work only inside `identity-vm`. Never run these commands on the host or on a shared server. Take the `identity-clean` snapshot before the first change. Never delete or edit built-in accounts such as `root`, `daemon`, `bin`, or `sys`. Use only the artificial accounts created in this lab. Never set a real password that you use elsewhere.

- Verify with `whoami` that you are inside the VM before each destructive command.
- Use names that begin with `lab`, such as `labuser1`, so you can recognise test accounts.
- Keep a second console or snapshot ready in case you lock yourself out.
- Do not change the UID or GID of your own login account.
- If the VM becomes unusable, restore the `identity-clean` snapshot instead of debugging on the host.

## Step-by-Step Procedure

1. Record the baseline with the commands in Initial Configuration.
2. Inspect your own identity with `whoami` and `id`. Note your UID and GID.
3. Read your entry in `/etc/passwd` with `getent passwd` and your group entries with `getent group`.
4. Create a test group named `labteam` with `groupadd`.
5. Create a test user named `labuser1` with a home directory and a login shell.
6. Set a throwaway password on `labuser1` with `passwd`.
7. Add `labuser1` to the `labteam` group as a supplementary group.
8. Switch identity to `labuser1` and confirm the new groups with `id`.
9. Inspect the changed files and compare them with the baseline.
10. Lock the account, then remove the user and the group.
11. Confirm the files match the baseline and restore the snapshot.

## Commands and Scripts

Each command below is also used in the procedure. The table explains its purpose, important options, required privileges, and common errors.

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `whoami` | Print the current username | None | User | A single username; no error |
| `id USER` | Show UID, GID, and groups | `USER` selects another account | User | `uid=... gid=... groups=...`; `id: 'USER': no such user` if absent |
| `getent passwd USER` | Read an account entry through NSS | A username filters the result | User | A colon-separated line; empty output if absent |
| `getent group GROUP` | Read a group entry | A group name filters the result | User | A colon-separated line; empty output if absent |
| `groupadd labteam` | Create a new group | `-g` sets a specific GID | `sudo` | No output on success; `group already exists` if present |
| `useradd -m -s /bin/bash labuser1` | Create a user with a home directory and shell | `-m` makes the home directory, `-s` sets the login shell, `-u` sets UID, `-g` sets primary group | `sudo` | No output; `user already exists` if present |
| `passwd labuser1` | Set or change a password | No flags prompts interactively | `sudo` for another user | `Updating password for user labuser1` then prompts |
| `usermod -aG labteam labuser1` | Add a supplementary group | `-aG` appends to the group list without removing others | `sudo` | No output; `group does not exist` if typo |
| `su - labuser1` | Switch to the test user | `-` gives a login shell with that user's environment | User with the password, or `sudo` | A new shell prompt; `Authentication failure` for a wrong password |
| `id labuser1` | Verify the new identity | Username argument | User | Shows UID, GID, and `labteam` in groups |
| `usermod -L labuser1` | Lock the account password | `-L` places a lock marker in the shadow entry | `sudo` | No output; verify with `passwd -S` |
| `userdel -r labuser1` | Delete the user and home directory | `-r` removes the home directory and mail spool | `sudo` | No output; `user is currently used by process` if logged in |
| `groupdel labteam` | Delete the empty group | No flags | `sudo` | No output; `group cannot be removed` if it is a primary group |

A small helper script can show the fields of an account entry in a readable way. Save it as `~/show-account.sh`.

```bash
#!/bin/bash
# Purpose: print the seven fields of one /etc/passwd entry with labels.
# Authorized lab use only, inside identity-vm.
set -euo pipefail
name="$1"
line="$(getent passwd "$name")"
if [ -z "$line" ]; then
  echo "No such account: $name"
  exit 1
fi
echo "Raw entry: $line"
echo "Login name:      $(echo "$line" | cut -d: -f1)"
echo "Password marker: $(echo "$line" | cut -d: -f2)"
echo "UID:             $(echo "$line" | cut -d: -f3)"
echo "GID:             $(echo "$line" | cut -d: -f4)"
echo "Description:     $(echo "$line" | cut -d: -f5)"
echo "Home directory:  $(echo "$line" | cut -d: -f6)"
echo "Login shell:     $(echo "$line" | cut -d: -f7)"
```

To use it, run `chmod +x ~/show-account.sh` then `~/show-account.sh labuser1`. The `cut -d: -fN` command selects field N of a colon-separated line. `set -euo pipefail` makes the script stop on errors and undefined variables. The script needs only user privileges because `/etc/passwd` is world-readable.

## Expected Output

Illustrative output of `id` before creating the account, on a fresh Ubuntu user:

```text
uid=1000(labadmin) gid=1000(labadmin) groups=1000(labadmin),27(sudo)
```

Illustrative `/etc/passwd` entry for the new account:

```text
labuser1:x:1001:1001:Lab Test User:/home/labuser1:/bin/bash
```

The seven fields are login name, password marker, UID, GID, description, home directory, and login shell. The `x` in the password field means the real hash is stored in `/etc/shadow`. Illustrative output of `id labuser1` after the group change:

```text
uid=1001(labuser1) gid=1001(labuser1) groups=1001(labuser1),1002(labteam)
```

The exact UID and GID numbers depend on what already exists in your VM. Treat all numbers as examples, not fixed values. If you see an error instead of an entry, recheck the account name and whether the creation command succeeded.

## Technical Explanation

Linux does not store a user's name as the real identity. The kernel works with numbers. A UID, or user identifier, is a 32-bit number that the kernel attaches to a process. A GID, or group identifier, is the equivalent number for a group. Every file also carries a UID and a GID, and the kernel compares these numbers when it decides who may read or change the file.

The /etc/passwd file is a plain text database with one line per account. Each line has seven fields separated by colons: login name, password marker, UID, primary GID, description, home directory, and login shell. The file is readable by all users because many programs need to map a name to a UID. The password marker is usually `x`, which is a pointer to the shadow file rather than a real password.

The /etc/shadow file stores the password hash and ageing information. It is readable only by root, with typical permissions of 640 owned by root and the `shadow` group. When `passwd labuser1` runs, it updates this file through a privileged helper, not by writing the file directly.

The /etc/group file lists groups with four fields: group name, password marker, GID, and a comma-separated member list. A user has one primary GID, recorded in /etc/passwd, and any number of supplementary groups, recorded in /etc/group and used when the kernel builds the group list of a new process. The `usermod -aG` command appends to that list. Without `-a`, the command replaces all supplementary groups, which can remove access unexpectedly.

The diagram in Lab Environment showed one command updating three files. This is deliberate. The kernel and NSS expect the files to agree. If you edit them by hand and make them inconsistent, tools such as `id` report confusing results. Always use the standard commands.

## Security Analysis

Accounts are a trust boundary. An attacker who finds an unused account with a weak or empty password can log in without exploiting any software bug. This is why you should list accounts regularly and remove or lock those that are no longer needed. The `passwd -S` command shows whether an account has a usable password, and `last` shows recent logins.

UID 0 is the superuser. Any process with UID 0 bypasses most permission checks. A second account with UID 0 is a hidden administrator, so check for duplicate zero UIDs when auditing. On Debian and Ubuntu, regular users normally start at UID 1000. Lower numbers are reserved for system and service accounts. A service account with a login shell is riskier than one with `/usr/sbin/nologin`, because it can be used to open a session.

Group membership is also an attack surface. Membership of `sudo` or `adm` grants powerful rights. Adding a user to a broad group gives them every permission that group holds, so grant only what the task needs. When a user is removed, leftover files still owned by the old UID are called orphaned files. They may become readable by a new user who gets the same UID later. The `-r` flag reduces this by removing the home directory.

Detection is straightforward. Monitor `/etc/passwd`, `/etc/shadow`, and `/etc/group` with a file integrity tool such as AIDE, and alert on changes outside an approved change window. See [[File-Integrity-Lab]] for a practical exercise. Limitations include the fact that these files describe local accounts only; network accounts from LDAP or SSSD appear through NSS and need separate auditing.

## Verification

- `id labuser1` shows UID 1001, primary GID 1001, and `labteam` in the group list.
- `getent passwd labuser1` returns one line with seven colon-separated fields.
- `~/show-account.sh labuser1` prints the labelled fields correctly.
- `passwd -S labuser1` shows `L` after locking, meaning the password is locked.
- After `userdel -r labuser1`, `getent passwd labuser1` returns nothing and `/home/labuser1` is gone.
- `diff <(getent passwd) ~/passwd-baseline.txt` shows no differences after cleanup.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `useradd: user already exists` | A previous run left the account behind | Inspect with `getent passwd labuser1` and either reuse it or delete it first |
| `groupadd: group already exists` | The test group is still present | Use `getent group labteam` and `groupdel labteam` after checking membership |
| `su` reports authentication failure | Wrong or unset password | Set a throwaway password again with `sudo passwd labuser1` |
| `userdel` says the user is in use | A session is still open as that user | Exit the `su` session with `exit`, then retry |
| `groupdel` refuses to remove the group | It is the primary GID of an existing user | Remove or change that user's primary group first |
| `id` shows unexpected groups | Stale group cache or wrong flag on `usermod` | Log out and back in; recheck with `id` and use `-aG` always |

## Cleanup

1. Exit any session running as `labuser1` by typing `exit`.
2. Lock and remove the test user with `sudo usermod -L labuser1` and `sudo userdel -r labuser1`.
3. Remove the test group with `sudo groupdel labteam`.
4. Delete the helper files with `rm ~/show-account.sh ~/passwd-baseline.txt`.
5. Confirm the account files match the baseline using the `diff` command in Verification.
6. Shut down `identity-vm` and restore the `identity-clean` snapshot if the environment will be reused.

## Review Questions

1. Why does the kernel use a UID instead of a username when checking permissions?
2. What is the difference between a primary group and a supplementary group?
3. Why is the password field in `/etc/passwd` usually just the letter `x`?
4. What can go wrong if you use `usermod -G` instead of `usermod -aG`?
5. Name two signs that an account should be locked or removed during an audit.

## References

- [passwd(5) — Linux man-pages project](https://man7.org/linux/man-pages/man5/passwd.5.html), current. Accessed 2026-11-25.
- [shadow(5) — Linux man-pages project](https://man7.org/linux/man-pages/man5/shadow.5.html), current. Accessed 2026-11-25.
- [group(5) — Linux man-pages project](https://man7.org/linux/man-pages/man5/group.5.html), current. Accessed 2026-11-25.
- [useradd(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/useradd.8.html), current. Accessed 2026-11-25.
- [usermod(8) — Linux man-pages project](https://man7.org/linux/man-pages/man8/usermod.8.html), current. Accessed 2026-11-25.
- [id(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/id.1.html), current. Accessed 2026-11-25.
- [NSS — glibc documentation, GNU Project](https://www.gnu.org/software/libc/manual/html_node/Name-Service-Switch.html), current. Accessed 2026-11-25.
- [Ubuntu Server Documentation: Users and groups — Canonical](https://documentation.ubuntu.com/server/how-to/security/users-and-groups/), current. Accessed 2026-11-25.
