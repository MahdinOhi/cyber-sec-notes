---
title: User and Group Configuration
aliases:
  - Linux User Configuration
  - Local Users and Groups
tags:
  - system-security
  - secure-configuration
  - identity
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# User and Group Configuration

> [!info]+ Key idea
>
> User and group configuration decides who exists on a host and what they can do. On Linux this means the files `/etc/passwd`, `/etc/shadow`, `/etc/group`, and the sudoers policy. On Windows it means local accounts and groups managed through PowerShell. Getting this layer wrong undermines every other control.

## Version assumptions

Assume Ubuntu 24.04 LTS with shadow-utils 4.13 and sudo 1.9.15, or Windows Server 2022 with PowerShell 7.4. Commands and defaults differ by version: for example, the default shell for new users and the hashing algorithm in `/etc/login.defs` vary across distributions. Check with `useradd --version`, `sudo --version`, and `$PSVersionTable`.

> [!warning]+ Options differ by version
>
> Some tutorials still describe editing `/etc/passwd` directly to change passwords. Never do that. Passwords live in `/etc/shadow`, and direct edits bypass locking and validation. Use `passwd`, `chage`, `usermod`, and `useradd` instead.

## The Linux account files

Three files form the core of Linux identity.

- `/etc/passwd` lists every account: username, UID, primary GID, home directory, and login shell. It is world-readable.
- `/etc/shadow` stores password hashes and ageing fields. It is readable only by root, normally mode 0640.
- `/etc/group` defines groups and their members. It is world-readable.

A line in `/etc/passwd` has seven colon-separated fields:

```text
labuser:x:1001:1001:Lab User:/home/labuser:/bin/bash
```

The fields are username, password placeholder (`x` means the hash is in shadow), UID, primary GID, GECOS comment, home directory, and login shell.

The diagram shows how the files are consulted during login and elevation.

```mermaid
flowchart TD
    L["Login attempt for labuser"] --> P["Read /etc/passwd for UID, GID and shell"]
    P --> S["Read /etc/shadow for hash and ageing"]
    S --> G["Read /etc/group for group membership"]
    G --> A["PAM auth and account phases decide access"]
    A --> U["On sudo, consult /etc/sudoers for allowed commands"]
```

The important detail is that each file answers a different question. Removing a user from one file but not the others produces inconsistent behavior, which is why creation and deletion must use the dedicated commands.

A line in `/etc/shadow` has nine fields, the first two being username and hash:

```text
labuser:$6$SALT$DUMMYHASHVALUEFORLABONLY:19800:0:90:14:7::
```

The `$6$` prefix indicates SHA-512. The remaining fields are last-change days, minimum days, maximum days, warning days, inactive days, and expiry days. Never place a real hash in documentation; the value above is a dummy.

## Before and after: account file hygiene

INSECURE example, a legacy account with a weak shell and an empty password placeholder:

```text
# /etc/passwd (insecure)
legacy::0:0:root:/root:/bin/bash
```

SECURE replacement:

```text
# /etc/passwd (secure)
root:x:0:0:root:/root:/usr/sbin/nologin
labuser:x:1001:1001:Lab User:/home/labuser:/bin/bash
```

What changed and why:

- An empty second field would mean no password hash. The `x` placeholder forces lookup in `/etc/shadow`.
- The legacy account with UID 0 is removed; UID 0 belongs only to `root`.
- `root` is given `/usr/sbin/nologin` as its shell so direct interactive login is impossible; administrators use a named account plus sudo.
- Ordinary users get a real shell only if they need interactive access.

Verify the files and their permissions:

```bash
stat -c '%a %U %G %n' /etc/passwd /etc/shadow /etc/group
awk -F: '($2==""){print $1}' /etc/shadow          # accounts with empty passwords
awk -F: '($3==0){print $1}' /etc/passwd           # accounts with UID 0
getent passwd labuser
```

Expected result: `/etc/passwd` and `/etc/group` are 0644, `/etc/shadow` is 0640 root:shadow, the empty-password check prints nothing, and only `root` has UID 0. Common error: a world-readable `/etc/shadow` exposes every hash to offline cracking.

## Creating and managing accounts safely

| Command | Purpose | Key flags |
|---|---|---|
| `useradd -m -s /bin/bash labuser` | Create account with home and shell | `-m` home, `-s` shell, `-u` UID, `-G` groups |
| `usermod -aG sudo labuser` | Add to a supplementary group | `-aG` append groups; never omit `-a` |
| `passwd labuser` | Set or change password | Prompts; hash written to shadow |
| `chage -M 90 -m 1 -W 14 labuser` | Set password ageing | `-M` max days, `-m` min, `-W` warn |
| `usermod -L labuser` | Lock an account | Prefixes hash with `!` |
| `userdel -r labuser` | Delete account and home | Destructive; verify first |

Required privileges: root or sudo. Verify with `id labuser`, `getent passwd labuser`, and `chage -l labuser`.

> [!warning]+ Destructive operations
>
> `userdel -r` removes the account's home directory and mail spool. Confirm the target with `id` and take a backup before deleting anything on a real host.

## Sudoers configuration

Sudo lets a permitted user run commands as another user, normally root, with logging. The policy lives in `/etc/sudoers` and files under `/etc/sudoers.d/`. Always edit with `visudo`, which validates syntax before installing the file.

INSECURE example:

```text
# Insecure sudoers
labuser ALL=(ALL) NOPASSWD: ALL
```

SECURE replacement:

```text
# Secure sudoers (illustrative lab policy)
Defaults   env_reset
Defaults   secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"
Defaults   timestamp_timeout=5
Defaults   logfile="/var/log/sudo.log"
Defaults   !visiblepw
Cmnd_Alias WEB_OPS = /usr/bin/systemctl restart nginx, /usr/bin/systemctl status nginx
root       ALL=(ALL:ALL) ALL
%sudo      ALL=(ALL:ALL) ALL
labuser    ALL=(root) WEB_OPS
```

What changed and why:

- Removing blanket `NOPASSWD: ALL` means elevation requires a password, which creates a deliberate step and a log record.
- `env_reset` clears environment variables that could subvert a command, such as `LD_PRELOAD`.
- `secure_path` fixes the `PATH` used when running commands, preventing a user-controlled directory from supplying a fake binary.
- `timestamp_timeout=5` shortens the period during which a password is cached, limiting window-of-opportunity abuse.
- `Cmnd_Alias WEB_OPS` grants only two specific commands to `labuser`, following least privilege.
- `logfile` keeps an audit trail and `!visiblepw` stops the password being echoed.

Apply with `sudo visudo` or install a drop-in file with `visudo -cf /etc/sudoers.d/labuser` first. Verify with `sudo -l -U labuser` and `visudo -c`. Expected result: the syntax check passes and the command list for `labuser` shows only the allowed operations. Common error: a wildcard or relative path in a command spec that lets a user substitute a different binary; always use absolute paths.

> [!note]+ Group-based administration
>
> Adding a user to `sudo` or `wheel` grants broad administrative rights. Prefer narrow command grants where practical, and reserve full sudo for designated administrators. [[Principle-of-Least-Privilege]] in Module 1 develops this idea.

## Windows local users and groups

Windows local accounts are managed through the Local Users and Groups console (`lusrmgr.msc`) or PowerShell. The `LocalAccounts` module provides the cmdlets.

INSECURE example, a weak local account added to Administrators:

```powershell
# Insecure: simple password, broad group, no comment
New-LocalUser -Name "labadmin" -Password (ConvertTo-SecureString "pass123" -AsPlainText -Force)
Add-LocalGroupMember -Group "Administrators" -Member "labadmin"
```

SECURE replacement:

```powershell
# Secure: strong dummy password, description, dedicated group
$pwd = ConvertTo-SecureString "P@ssw0rd-Lab-Only" -AsPlainText -Force
New-LocalUser -Name "labadmin" -Password $pwd -Description "Lab administrator" -PasswordNeverExpires:$false
Add-LocalGroupMember -Group "Administrators" -Member "labadmin"
Get-LocalUser -Name "labadmin" | Select-Object Name, Enabled, PasswordLastSet, Description
Get-LocalGroupMember -Group "Administrators"
```

What changed and why:

- The password is longer and includes multiple character classes. It is a dummy value for the lab only.
- `-Description` records the account's purpose, which helps later review.
- `-PasswordNeverExpires:$false` keeps the account subject to password policy; a never-expiring password is a common persistence mechanism.
- Verification commands list the account's state and the Administrators membership so the result is visible.

Required privileges: an elevated PowerShell session. Expected result: the account exists, is enabled, has a recent `PasswordLastSet`, and appears in Administrators. Common errors: trying to create a local user on a domain controller, which is not possible, or forgetting `-AsPlainText -Force` when building the secure string.

Useful verification cmdlets:

```powershell
Get-LocalUser | Format-Table Name, Enabled, LastLogon, PasswordRequired
Get-LocalGroup | Select-Object Name
Get-LocalGroupMember -Group "Administrators"
```

## Built-in account handling

Both platforms ship built-in accounts that need attention.

- Linux: ensure only `root` has UID 0, lock or remove unused accounts such as `games` and `news`, and set shells like `/usr/sbin/nologin` for service accounts.
- Windows: disable the built-in Guest account, and rename or disable the built-in Administrator where policy allows. Use a named administrative account instead so actions are attributable.

Rename the Windows Administrator through Security Options or:

```powershell
Rename-LocalUser -Name "Administrator" -NewName "LabAdminRenamed"
```

Verify with `Get-LocalUser | Where-Object { $_.SID -like '*-500' }`, which finds the account by its well-known SID regardless of name.

## Summary

User and group configuration controls identity and privilege. Linux stores identity in `/etc/passwd`, hashes in the protected `/etc/shadow`, and groups in `/etc/group`; accounts are managed with `useradd`, `usermod`, `chage`, and `passwd`, and elevation with `visudo`. Windows uses `New-LocalUser`, `Add-LocalGroupMember`, and related cmdlets. The recurring rules are to keep hashes protected, avoid UID 0 duplicates, deny direct root login, use absolute paths and least privilege in sudoers, and verify with read commands.

## References

- [Linux man-pages: passwd(5), shadow(5), group(5)](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [sudoers manual page](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project, current. Accessed 2026-11-23.
- [Ubuntu Server Documentation — Users and groups](https://documentation.ubuntu.com/server/) — Canonical, current. Accessed 2026-11-23.
- [Microsoft Learn — LocalAccounts module](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/) — Microsoft, current. Accessed 2026-11-23.
- [Microsoft Learn — Local Users and Groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-local-users) — Microsoft, current. Accessed 2026-11-23.
- [NIST SP 800-63B — Digital Identity Guidelines: Authentication](https://doi.org/10.6028/NIST.SP.800-63b) — NIST, 2017, updated 2020. Accessed 2026-11-23.
