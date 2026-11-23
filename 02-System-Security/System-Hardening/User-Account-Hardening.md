---
title: User Account Hardening
aliases:
  - Account Hardening
  - Local Account Security
  - Service Accounts
tags:
  - system-security
  - hardening
  - identity
  - linux
  - windows
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# User Account Hardening

> [!info]+ Key idea
>
> Accounts are the identities the operating system trusts, so hardening them means having only the accounts you need, each with the smallest useful privilege, strong authentication, and an owner. Default and shared accounts are removed or disabled, interactive accounts are separated from service accounts, and password ageing and lockout rules limit the value of a stolen credential.

## Why accounts are a primary target

Permissions, firewalls, and encryption all ultimately ask the question "who is doing this?" An attacker who obtains a legitimate set of credentials can often walk through controls that would stop an outsider. This is why account hardening is one of the highest-value parts of a baseline and why CIS Benchmarks and STIGs devote entire sections to it.

The account attack surface has several parts:

- Default accounts created by the installer, such as a `root` alternative, a guest account, or vendor service accounts with published passwords.
- Shared accounts used by several people, which destroy accountability because actions cannot be attributed to an individual.
- Accounts with excessive privilege, including a second UID 0 account on Linux or a user in the local Administrators group on Windows.
- Accounts with weak or non-expiring credentials, including service accounts with interactive logins.
- Dormant accounts belonging to people who left the organisation.

The principle of least privilege from [[Principle-of-Least-Privilege]] and the concept of accountability from [[Accountability]] are the guiding ideas here. Detailed password policy and authentication policy authoring belong to Module 3; this note covers the decisions and the account-management commands.

> [!warning]+ Account changes can lock you out
>
> Disabling an account, expiring a password, or removing a group membership can end your own access. Keep an active administrative session, confirm a break-glass account exists, and use a lab VM with a dummy account such as `labuser` / `P@ssw0rd-Lab-Only` before touching real systems. Take a snapshot first and know the rollback command.

## Linux account model essentials

Linux identifies users by a numeric user ID (UID). The `/etc/passwd` file maps names to UIDs, home directories, and login shells; `/etc/shadow` holds password hashes and ageing fields and is readable only by root. Groups are defined in `/etc/group`, and a user's primary group is stored in `/etc/passwd`.

Key facts that matter for hardening:

- UID 0 is root. Any account with UID 0 is fully privileged, regardless of its name.
- System accounts conventionally have low UIDs (below 1000 on Ubuntu), while regular users start at 1000. This is a convention, not a security control.
- A login shell of `/usr/sbin/nologin` or `/bin/false` prevents interactive login while allowing the account to own files or run a service.
- Password hashes in `/etc/shadow` beginning with `!` or `*` mean the account cannot be logged into with a password.
- An empty password field in `/etc/shadow` means passwordless login from the console, which is extremely dangerous.

Inspect the current state:

```bash
# Purpose: list all accounts and their UID, group, home, and shell.
# Privileges: none for /etc/passwd.
cat /etc/passwd

# Find every root-equivalent account:
awk -F: '$3 == 0 { print $1 }' /etc/passwd

# Inspect password status and ageing (root only):
sudo passwd -S labuser
sudo chage -l labuser

# List accounts that have a real shell (candidates for interactive use):
awk -F: '$7 !~ /(nologin|false)$/ { print $1, $3, $7 }' /etc/passwd
```

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ awk -F: '$3 == 0 { print $1 }' /etc/passwd
root

$ sudo passwd -S labuser
labuser P 2026-11-23 0 99999 7 -1
```

Reading `passwd -S`: the `P` means a usable password is set; `L` means locked; `NP` means no password. The remaining fields are the last change date, minimum age, maximum age, warning period, and inactivity period in days.

## Creating and modifying Linux accounts

### `useradd`

```bash
# Purpose: create a new user account with a home directory and a shell.
# Syntax: sudo useradd [options] USERNAME
# Privileges: root or sudo.
sudo useradd -m -s /bin/bash -c "Lab operator" labuser
```

Important flags:

- `-m` creates the home directory.
- `-s SHELL` sets the login shell; use `/usr/sbin/nologin` for a service account.
- `-c COMMENT` sets the account description, which helps identify the owner.
- `-u UID` sets a specific UID.
- `-g GROUP` sets the primary group; `-G GROUPS` adds supplementary groups.
- `-e EXPIRE_DATE` sets an account expiry date in `YYYY-MM-DD` format.
- `-r` creates a system account, which has no home directory by default and a low UID.

`passwd` then sets the credential, using a dummy lab value here:

```bash
sudo passwd labuser
# Prompt: New password: (lab uses P@ssw0rd-Lab-Only)
# Prompt: Retype new password:
```

Possible errors: `useradd: user 'labuser' already exists` means the name is taken; `useradd: group ... does not exist` means a referenced group must be created first with `groupadd`. Verification: `id labuser` shows the UID, GID, and groups.

Security implication: adding a user to `sudo`, `wheel`, or `adm` grants power; always check `id` after creation and avoid broad supplementary groups.

### `usermod`

```bash
# Purpose: modify an existing account.
# Syntax: sudo usermod [options] USERNAME
sudo usermod -aG labgroup labuser          # append to a supplementary group
sudo usermod -s /usr/sbin/nologin oldsvc  # remove interactive login from a service account
sudo usermod -e 2027-11-23 contractor      # set an expiry date
sudo usermod -L labuser                    # lock the account
```

The `-a` in `-aG` is critical: without it, `-G` replaces all supplementary groups, which can accidentally remove needed memberships. Other useful flags are `-d` to change the home directory, `-m` to move its contents, `-u` to change the UID, and `-U` to unlock.

Possible errors: `usermod: user is currently used by process ...` occurs when changing a UID or home while the user is logged in; log the user out first. Verification: `id USERNAME` and `getent passwd USERNAME`.

### Locking, expiry, and deletion

```bash
# Purpose: lock an account's password without deleting the account.
sudo passwd -l oldsvc

# Verify the lock:
sudo passwd -S oldsvc
# Example output (illustrative): oldsvc L 2026-11-23 0 99999 7 -1

# Unlock (rollback):
sudo passwd -u oldsvc

# Delete an account and its home directory and mail spool:
sudo userdel -r oldsvc
```

`passwd -l` prefixes the hash with `!`, which prevents password authentication. It does not stop SSH key authentication, so for a compromised or departing account also disable the SSH keys in `~/.ssh/authorized_keys`, kill active sessions with `pkill -u oldsvc`, and check for scheduled tasks. This limitation is a common mistake.

### `chage` — password and account ageing

```bash
# Purpose: view or set password ageing and account expiry.
# Syntax: sudo chage [options] USERNAME
sudo chage -l labuser

# Require a change every 90 days, warn 14 days ahead, allow 7 days after expiry:
sudo chage -M 90 -W 14 -I 7 labuser

# Force a password change at next login:
sudo chage -d 0 labuser

# Expire the account entirely on a date:
sudo chage -E 2027-11-23 contractor
```

Flags: `-d` sets the last-change date, `-m` the minimum days between changes, `-M` the maximum days, `-W` the warning days, `-I` the inactivity days before locking, and `-E` the account expiry date.

Illustrative `chage -l` output:

```text
# Example output on Ubuntu 24.04 (illustrative)
Last password change                                    : Nov 23, 2026
Password expires                                        : Feb 21, 2027
Password inactive                                       : Feb 28, 2027
Account expires                                         : never
Minimum number of days between password change          : 0
Maximum number of days between password change          : 90
Number of days of warning before password expires       : 14
```

Possible errors: `chage: user 'labuser' does not exist` is straightforward; setting `-M` below `-m` produces an inconsistent policy. Security implication: ageing reduces the window of usefulness of a stolen password but drives users to write passwords down if set too aggressively. Modern guidance, including NIST SP 800-63B, favours long passwords and change-on-compromise over frequent forced rotation; the policy decision belongs in Module 3's [[Password-Policies]].

## Windows accounts with PowerShell

`Get-LocalUser` and the LocalAccounts module manage local accounts. On a domain-joined host, Active Directory accounts are managed centrally, but local accounts still exist and must be controlled.

```powershell
# Purpose: list local accounts with key properties.
# Syntax: Get-LocalUser [-Name <name>]
# Privileges: reading is allowed; some detail and changes need elevation.
Get-LocalUser | Select-Object Name, Enabled, LastLogon, PasswordLastSet, PasswordExpires

# Inspect a single account:
Get-LocalUser -Name labuser | Format-List *

# List members of privileged groups:
Get-LocalGroupMember -Group 'Administrators'
Get-LocalGroupMember -Group 'Remote Desktop Users'
```

Illustrative output:

```text
# Example output on Windows 11 23H2 (illustrative)
Name     Enabled LastLogon            PasswordLastSet      PasswordExpires
----     ------- ---------            ---------------      ---------------
Administrator False   9/1/2026 8:12 AM  8/20/2026 9:00 AM   Never
DefaultAccount False
Guest    False
labuser  True    11/23/2026 9:14 AM 11/23/2026 9:10 AM     Never
```

Disabling default accounts is a standard hardening step:

```powershell
# WARNING: confirm you have another administrative account before disabling Administrator.
# Purpose: disable built-in default accounts.
Disable-LocalUser -Name Guest
Disable-LocalUser -Name Administrator

# Verify:
Get-LocalUser -Name Guest, Administrator | Select-Object Name, Enabled
```

Possible errors: `Disable-LocalUser` requires elevation; Windows may warn about disabling the last administrator, which is why a named break-glass account should exist first. Group Policy can enforce account settings across a domain, which is described in [[Secure-System-Baselines]]. Verification: `Get-LocalUser` should show `False` for the disabled accounts after a policy refresh.

For password settings on a standalone host, Local Security Policy (`secpol.msc`) sets length, complexity, and lockout. Do not confuse `PasswordExpires` on an account with the policy that governs it.

## Default accounts and service accounts

Default accounts exist because installers need an initial identity. They are dangerous because their names and sometimes their passwords are known. Actions include:

- Rename or disable the built-in Administrator on Windows, and disable Guest.
- Lock or remove Linux accounts created by packages that are no longer installed.
- Change vendor default passwords immediately; a device with a published default password is compromised by definition once reachable.
- Ensure no account other than root has UID 0 on Linux.

Service accounts are identities used by software rather than people. Rules for them:

- One service, one account, so compromise can be attributed and contained.
- No interactive login, with `/usr/sbin/nologin` on Linux or a denied logon-as-batch restriction on Windows.
- Minimum filesystem and registry permissions, scoped to the service's own files.
- Passwords or keys stored securely and rotated, never hardcoded in a config file readable by all users; see Module 3's [[Secrets-Management]].
- On Windows, prefer a managed service account or virtual account over a shared human account; see [[Process-and-Daemon-Security]] for the service-side view.

Illustrative Linux service account creation:

```bash
sudo useradd -r -s /usr/sbin/nologin -c "Lab daemon account" labsvc
sudo passwd -l labsvc
id labsvc
# Example output (illustrative): uid=991(labsvc) gid=991(labsvc) groups=991(labsvc)
```

## Dormant accounts and lifecycle

An account should have an owner, a purpose, and a review date. Quarterly reviews should find accounts with no recent login, accounts whose owner has left, and accounts with privilege they no longer need. On Linux, `lastlog` shows last login times; on Windows, `Get-LocalUser.LastLogon` and Event ID 4624 in the Security log provide the same information.

Deletion must be careful: removing an account leaves files owned by its UID or SID, and a reused UID can accidentally grant access to the old owner's files. Prefer disable, then delete after a retention period, and archive the data first.

> [!tip]+ Use a break-glass account deliberately
>
> Keep one named emergency administrative account with a long credential stored in a sealed process, disabled for normal use and enabled only through an approved procedure. This prevents the common mistake of disabling the only administrator during hardening.

## Security analysis and mistakes

Account attacks include password spraying, credential stuffing, brute force, and phishing. Hardening accounts reduces the number of valid targets and the damage each yields. Fail2ban can slow brute force against SSH and is covered in [[SSH-Hardening]].

Common mistakes:

- Locking the password but leaving SSH keys valid.
- Using `-G` without `-a` in `usermod`, unintentionally removing group memberships.
- Creating a second UID 0 account as a convenience backdoor.
- Sharing one administrative account among several people.
- Giving service accounts interactive logon rights.
- Leaving default accounts enabled with default credentials.
- Forgetting to update automation when an account is renamed, so the configuration management tool re-creates it; see [[Configuration-Drift]].

## Summary

Account hardening reduces the number of identities, removes defaults and sharing, and limits what each surviving identity can do. On Linux use `useradd`, `usermod`, `passwd -l`, and `chage`, and check UID 0 accounts and shells. On Windows use `Get-LocalUser`, `Disable-LocalUser`, and group membership reviews, with Group Policy enforcing the baseline. Always keep a break-glass account and a rollback path, because account mistakes are the most common way to lock yourself out of a host.

## References

- [useradd(8) manual page](https://man7.org/linux/man-pages/man8/useradd.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [usermod(8) manual page](https://man7.org/linux/man-pages/man8/usermod.8.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [chage(1) manual page](https://man7.org/linux/man-pages/man1/chage.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [Get-LocalUser (Microsoft.PowerShell.LocalAccounts)](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.localaccounts/get-localuser) — Microsoft Learn, current. Accessed 2026-11-23.
- [NIST SP 800-63B: Digital Identity Guidelines — Authentication and Authenticator Management](https://doi.org/10.6028/NIST.SP.800-63b) — NIST, 2017, updated 2020. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
