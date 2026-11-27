---
title: User and Group Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: intermediate
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - linux
  - users
  - groups
  - identity
url: https://man7.org/linux/man-pages/man8/useradd.8.html
related_modules:
  - 02-System-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 06-Operating-System-Security/
  - 11-Identity-and-Access-Management/
  - 15-References-and-Resources/
---

# User and Group Cheat Sheet

> [!info]+ Key idea
>
> Linux identifies accounts by numeric user IDs and group IDs. Human-readable names are stored in text databases, and every process runs with an effective user and group that determine what it may access.

## 1. Topic and Purpose

A user account represents an identity that can log in and own files. A group is a collection of users, used to share access efficiently. The kernel works with numeric IDs: a user ID (UID) and a primary group ID (GID). The mapping between names and numbers lives in `/etc/passwd`, `/etc/shadow`, and `/etc/group`.

This cheat sheet explains those files, the commands for creating and modifying accounts, password ageing, identity inspection, privilege elevation with `sudo`, and common errors. It supports labs in `02-System-Security/` and `06-Operating-System-Security/`. Identity concepts that apply across platforms belong in `11-Identity-and-Access-Management/`.

> [!warning]+ Change control
>
> Create and modify accounts only in a lab host you own. A mistaken change to a production account can lock out administrators.

## 2. Prerequisites

- A Linux lab host with an administrative account.
- Familiarity with file permissions from [[File-Permissions-Cheat-Sheet]].
- Understanding that a process inherits the identity of the user who started it.
- Access to a terminal with `sudo` or root in the lab.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `id` | Show current UID, GID, and groups | `id` |
| `whoami` | Print the effective username | `whoami` |
| `useradd` | Create a user | `sudo useradd -m labuser` |
| `usermod` | Modify a user | `sudo usermod -aG labgroup labuser` |
| `userdel` | Delete a user | `sudo userdel -r labuser` |
| `groupadd` | Create a group | `sudo groupadd labgroup` |
| `gpasswd` | Manage group membership | `sudo gpasswd -a labuser labgroup` |
| `passwd` | Set or change a password | `passwd labuser` |
| `chage` | Manage password ageing | `chage -l labuser` |
| `su` | Switch user | `su - labuser` |
| `sudo` | Run a command with elevated privileges | `sudo command` |
| `visudo` | Edit the sudoers file safely | `sudo visudo` |
| `last`, `who` | Show login history and sessions | `last labuser` |

## 4. Syntax and Parameters

### `/etc/passwd`

Each line has seven colon-separated fields:

```text
labuser:x:1000:1000:Lab User:/home/labuser:/bin/bash
```

| Field | Meaning |
|---|---|
| 1 | Username |
| 2 | Historical password marker; `x` means the hash is in `/etc/shadow` |
| 3 | UID |
| 4 | Primary GID |
| 5 | Comment or full name |
| 6 | Home directory |
| 7 | Login shell |

A shell of `/usr/sbin/nologin` or `/bin/false` prevents interactive login, which is common for service accounts. A UID of 0 belongs to root.

### `/etc/shadow`

This file stores password hashes and ageing information. It is readable only by privileged processes. Each line contains the username, hash, last change date, minimum age, maximum age, warning period, inactivity period, and expiry date. An `!` or `*` before the hash indicates a locked account. An empty password field is a serious finding.

### `/etc/group`

Each line contains group name, password marker, GID, and a comma-separated member list. A user's primary group is recorded in `/etc/passwd`; supplementary groups are listed here or managed through `usermod -aG`.

### `useradd`

`-m` creates the home directory. `-s` sets the login shell. `-u` sets a specific UID. `-g` sets the primary group; `-G` sets supplementary groups. `-c` adds a comment. `-e` sets an expiry date.

```bash
sudo useradd -m -s /bin/bash -c "Lab User" labuser
sudo useradd -m -s /usr/sbin/nologin service-lab
```

On Debian-based systems, `adduser` is a friendlier interactive wrapper. On RHEL-based systems, `useradd` is the standard tool.

### `usermod` and `userdel`

`-aG` appends supplementary groups. Without `-a`, a `-G` call replaces the entire supplementary group list, which is a common mistake. `-l` renames an account. `-L` locks and `-U` unlocks. `-s` changes the shell. `-d` changes the home directory.

```bash
sudo usermod -aG labgroup labuser
sudo usermod -s /usr/sbin/nologin labuser
sudo userdel -r labuser
```

`-r` removes the home directory and mail spool. Verify the account name twice before using it.

### Group management

`groupadd` creates a group. `groupmod -n` renames one. `gpasswd -a` adds a member and `-d` removes one. The `groups` command lists the groups of a user.

```bash
sudo groupadd labgroup
sudo gpasswd -a labuser labgroup
groups labuser
```

### Passwords and ageing

`passwd USER` prompts for a new password. `passwd -l` locks and `-u` unlocks. `chage -l USER` shows ageing information. `chage -M 90 USER` sets a maximum password age of 90 days. `chage -E 2026-12-31 USER` sets an account expiry date.

```bash
sudo passwd labuser
chage -l labuser
sudo chage -M 90 labuser
```

### Identity inspection

`id` prints UID, GID, and group memberships. `whoami` prints the effective username. `who` shows current sessions. `last` reads the login history from the authentication log. `finger` is historical and often disabled.

```bash
id
id labuser
whoami
last labuser
```

### Privilege elevation

`su - labuser` starts a login shell as another user and reads that user's environment. `sudo command` runs one command with elevated privileges according to `/etc/sudoers`. `sudo -l` lists what the current user may run. `visudo` edits sudoers with a syntax check, which prevents a broken configuration from locking out administrators.

```bash
su - labuser
sudo -l
sudo visudo
```

A sudoers entry has the form `user host=(runas) command`. Least privilege means granting only the specific commands needed. Full `ALL=(ALL) ALL` grants broad administrative rights.

## 5. Practical Examples

### Example 1 — Create a lab user with a home directory

```bash
sudo useradd -m -s /bin/bash labuser
sudo passwd labuser
id labuser
```

The first command creates the account, the second sets a password, and the third verifies UID, GID, and groups.

### Example 2 — Add the user to a lab group

```bash
sudo groupadd labteam
sudo usermod -aG labteam labuser
id labuser
```

Group membership changes take effect for new sessions. An existing session may need to log out and back in.

### Example 3 — Create a service account without login

```bash
sudo useradd -r -s /usr/sbin/nologin labsvc
grep labsvc /etc/passwd
```

`-r` creates a system account with a UID below the regular user range.

### Example 4 — Review password ageing

```bash
chage -l labuser
```

Illustrative output shows last password change, expiry, warning period, and whether the account is locked.

### Example 5 — Check sudo rights

```bash
sudo -l
```

Output lists the commands the current user may run. If it reports that the user is not in the sudoers file, the account lacks elevation rights in the lab.

## 6. Output Format

Illustrative `id labuser` output:

```text
uid=1001(labuser) gid=1001(labuser) groups=1001(labuser),1002(labteam)
```

Illustrative `last labuser` output:

```text
labuser  pts/0  192.168.56.11  Fri Nov 27 10:00   still logged in
```

All names and addresses are synthetic. The exact format varies with the util-linux version.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `useradd: user already exists` | Account present | Use `usermod` or choose another name |
| `useradd: group exists` with different UID | GID conflict | Choose an unused UID and GID |
| `sudo: command not found` | sudo not installed | Use the lab root account or install sudo |
| `user is not in the sudoers file` | No elevation rights | Add the account with `visudo` in the lab |
| `Permission denied` writing to home | Wrong ownership | Check with `ls -ld` and use `chown` |
| `su: Authentication failure` | Wrong password or locked account | Check with privileged access in the lab |
| Group membership not active | Session started before the change | Log out and back in |
| `visudo` syntax error | Malformed sudoers line | Use `visudo -c` to check, then fix |

## 8. Troubleshooting

1. Confirm the effective identity with `id` and `whoami`.
2. Check the account entry with `grep username /etc/passwd`.
3. Check the shadow entry with a privileged command; never share its hash.
4. Check group membership with `groups` and `id`.
5. Check home directory ownership with `ls -ld`.
6. Check sudo rights with `sudo -l`.
7. Review recent logins with `last`.
8. Validate sudoers with `visudo -c` after any change.
9. Record the account name, UID, GID, and change reason in the lab notes.

## 9. Security Considerations

- Use unique accounts for each person. Shared accounts destroy accountability.
- Prefer key-based SSH authentication and disable password login for lab servers where practical.
- Set password ageing according to lab policy and explain that ageing is one control, not a complete solution.
- Lock or remove accounts that are no longer needed.
- Service accounts should not have interactive shells.
- Grant sudo rights with `visudo`, never by editing the file directly.
- Treat `/etc/shadow` as sensitive. Do not copy hashes into notes or reports.
- Do not set empty passwords. An empty password field allows passwordless login on many systems.
- Use synthetic usernames and lab addresses in examples.

## 10. Related Notes

- [[File-Permissions-Cheat-Sheet]] — how UID and GID affect file access.
- [[Linux-Commands-Cheat-Sheet]] — shell commands used here.
- [[Linux-Logs-Cheat-Sheet]] — authentication log inspection.
- [[SSH-Cheat-Sheet]] — key-based authentication.
- [[Active-Directory-Cheat-Sheet]] — Windows domain identity comparison.

## 11. Account Lifecycle

Remember that group membership changes may not appear in an already open session. On Linux, the `newgrp` command or a fresh login refreshes the group set; on Windows, a sign out and sign in is usually required. A troubleshooting session that reports stale membership is often looking at an old token rather than a failed directory change.

An account normally moves through a lifecycle: request, creation, use, change, disable, and removal. A lab exercise should follow the same sequence so that the learner understands each state. Creation adds the entry to the account databases and creates the home directory. Use includes logon, group membership changes, and password updates. A change of role should update group membership rather than sharing credentials.

Disabling is usually safer than deleting. A disabled account cannot log on, but its files and ownership remain. This preserves information and avoids reusing a UID, which could give a new user access to old files. Deletion removes the account entry; `userdel -r` also removes the home directory. On a real system, retain data according to policy before deletion.

Least privilege means giving an account only the rights needed for its task. In a lab, create separate accounts for administration and daily work. Use group membership to grant shared access rather than copying credentials. Review group membership regularly; membership that is no longer needed is a common source of excess access.

Password policy is only one control. Length, ageing, and complexity can be configured with `chage` and PAM modules, but strong authentication also depends on rate limiting, locking, and monitoring. Review failed logon events with [[Linux-Logs-Cheat-Sheet]] rather than relying on password rules alone.

A lab checklist: record the username, UID, primary group, supplementary groups, home directory, shell, expiry date, and reason for creation. Record the same fields at removal. This makes the change auditable and teaches the habit of documentation.

## References

- [useradd(8) manual page](https://man7.org/linux/man-pages/man8/useradd.8.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [usermod(8) manual page](https://man7.org/linux/man-pages/man8/usermod.8.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [passwd(5) manual page](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [shadow(5) manual page](https://man7.org/linux/man-pages/man5/shadow.5.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [sudoers(5) manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
