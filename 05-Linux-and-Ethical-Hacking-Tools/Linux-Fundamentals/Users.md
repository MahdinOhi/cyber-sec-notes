---
title: Linux Users
aliases:
  - Unix Users
  - User Accounts
tags:
  - linux
  - identity
  - users
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Users

> [!info]+ Key idea
>
> A Linux user is an account that the operating system tracks with a numeric identity, a set of group memberships, a home directory, and a login shell. Everything a person or service does on a Linux system is performed in the context of a user, which makes users the foundation of authentication, authorization, and accountability.

## Introduction and purpose

Linux is a multi-user operating system. This means the kernel is designed from the ground up to run many different accounts on the same machine at the same time, keeping their work separate. A user (sometimes called an account or a principal) is the identity under which a process runs and a file is owned. When you type a command in a terminal, the shell starts a process, and that process carries a numeric user identity that the kernel checks on every privileged operation.

The idea of a user exists for three reasons. First, it provides isolation: one user's files and running programs cannot be freely read or changed by another. Second, it provides authorization: the system can grant or refuse an action based on who is asking. Third, it provides accountability: logs can record which account performed an action, which is essential for security investigations.

A common point of confusion is the difference between a human being and a user account. One human can have several accounts, and several humans can share one account, although sharing is bad practice because it destroys accountability. There are also accounts that no human ever logs into directly. These are service accounts such as `www-data`, `mysql`, `sshd`, and `nobody`. They exist so that a daemon (a background service) can run with a limited identity instead of with full administrator power. If a web server is compromised, the attacker inherits only the web server account's permissions, not the administrator's.

Users matter in cybersecurity because nearly every access-control decision resolves to a user identity. File permissions, sudo rules, SSH logins, cron jobs, and audit records all refer to users. Understanding users is therefore a prerequisite for [[Groups]], [[UID]], [[Root-User]], and [[Sudo]].

## What the system actually stores about a user

A user is not a single object stored in one place. It is a collection of records spread across several configuration files. The core record lives in `/etc/passwd`, which maps a login name to a numeric UID, a primary GID, a home directory, and a login shell. The password hash lives separately in `/etc/shadow`. Group membership lives in `/etc/group` and `/etc/gshadow`. These files are described in detail in [[passwd-File]], [[shadow-File]], and [[group-File]].

The separation between `/etc/passwd` and `/etc/shadow` is historically important. Old Unix systems stored password hashes in `/etc/passwd`, which had to be readable by everyone so that tools could translate UIDs to names. That meant any local user could read everyone's password hashes and crack them offline. Modern systems move the hashes into `/etc/shadow`, which is readable only by root, and leave a placeholder `x` in `/etc/passwd`. This is a direct example of how the user model supports security.

When the system needs to resolve a user name to an identity, it calls library functions such as `getpwnam`, which read these files (or consult a directory service such as LDAP through the Name Service Switch). The kernel itself does not know user names. It knows only numeric IDs. The name-to-number translation happens in user space.

## Real and system users

Linux distributions divide users into ranges by convention. The numeric boundary differs between distributions, but the idea is consistent.

On Ubuntu and Debian, UIDs 0 to 999 are reserved for system accounts, and normal login accounts start at 1000. On RHEL, Rocky, and Fedora, system accounts use UIDs below 1000 and regular users start at 1000 as well, though older RHEL used 500. These ranges are conventions enforced by tools such as `useradd`, not by the kernel.

System users are created when packages are installed. They typically have a shell of `/usr/sbin/nologin` or `/bin/false`, no usable password, and a home directory under `/var/lib` or `/nonexistent`. The point is that they can own files and run a service but cannot be used to open an interactive login session. Regular users get a real shell and a home directory under `/home`.

> [!note]+ Why system accounts have no login shell
>
> Setting the shell to `/usr/sbin/nologin` does not disable the account for all purposes. It only refuses an interactive login. The account can still run a daemon, own files, and be targeted by `su -s /bin/bash` if an administrator has root. This nuance matters when auditing which accounts can actually be used to get a shell.

## Practical: inspecting users

The following commands assume Ubuntu 24.04 or Kali 2025.x. Output shown is illustrative and must not be treated as recorded from a specific machine.

To see who you currently are, use `whoami`. It prints the effective user name.

```bash
whoami
```

Illustrative output:

```text
alice
```

To see your identity in full, including numeric IDs and all group memberships, use `id`.

```bash
id
```

Illustrative output:

```text
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),100(users)
```

The meaning of each field is explained in [[UID]] and [[GID]]. The important point here is that `id` reports both the effective user and every group the account belongs to.

To list all local accounts, read `/etc/passwd` through a column-aware tool:

```bash
cut -d: -f1,3,4 /etc/passwd
```

This uses `cut` with `:` as the field delimiter and prints fields 1, 3, and 4, which are the login name, UID, and primary GID. Field 2 is the password placeholder and field 7 is the shell. A full breakdown of the colon-separated format is in [[passwd-File]].

To list only accounts that have a real login shell, filter out the nologin shells:

```bash
awk -F: '$7 !~ /nologin|false/ {print $1, $3, $7}' /etc/passwd
```

Here `awk` splits each line on `:` and prints name, UID, and shell whenever the shell field does not match `nologin` or `false`. This is a quick way to answer the security question "which accounts could a person log into?"

To see who is currently logged in and where from, use `who` and `w`:

```bash
who
w
```

`who` reads the utmp database and shows login name, terminal, and login time. `w` adds the current process and load information. Both are read-only and safe.

To see the last login times of accounts, use `lastlog`:

```bash
lastlog
```

This reads `/var/log/lastlog` and is useful for spotting stale accounts that have never been used or accounts with a surprising recent login.

## Security analysis of the user model

The user model creates a clear attack surface. Anything that lets an attacker change which user a process runs as is a privilege boundary crossing. The main categories are:

- Credential compromise: guessing or stealing a user's password or private key gives the attacker that user's identity.
- Account provisioning flaws: a new account with a weak password, a predictable UID, or an overly broad group membership expands access.
- Orphaned accounts: when an employee leaves and the account is not removed, it remains a valid target.
- Shared accounts: when several people use one account, logs cannot identify who did what, which defeats accountability.
- Service accounts with login shells: if a daemon account can be used interactively, compromising the service may yield an interactive foothold.

Detection starts with inventory. Administrators should regularly compare the list of accounts against an authorized list, check for UID 0 accounts other than root, and look for accounts with shells that should not have them. The command `awk -F: '$3 == 0 {print $1}' /etc/passwd` reveals every account with UID 0. More than one is a red flag unless intentionally configured.

Remediation follows the principle of least privilege: each account should have only the access it needs, service accounts should be locked from interactive login, and departed users should be removed or disabled promptly. [[Account-Locking]] and [[User-Deletion]] cover the mechanics.

> [!warning]+ Authorized use only
>
> All account inspection and manipulation described in this domain should be performed on a local virtual machine, a private lab range such as 192.168.56.0/24, or an authorized system. Never probe or modify accounts on systems you do not own or have written permission to test.

## Advanced: users across the network

On a standalone machine, user records come from local files. In an enterprise, they usually come from a directory service. The Name Service Switch (NSS) decides where to look, configured in `/etc/nsswitch.conf`. A typical line is:

```text
passwd: files systemd sss
```

This tells the system to consult local files first, then the systemd user database, then the System Security Services Daemon (sss), which can talk to LDAP, Active Directory, or FreeIPA. The order matters because the first match wins. An attacker who can influence NSS configuration can change how identities resolve, which is why `/etc/nsswitch.conf` is a sensitive file.

Pluggable Authentication Modules (PAM) handle the actual authentication of a user, separately from the storage of the account record. [[PAM]] explains that stack in detail. Centralized identity means an account can exist without a local `/etc/passwd` entry, which is why tools that only read `/etc/passwd` give an incomplete picture on enterprise machines.

Another advanced topic is user namespaces (documented in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/Linux-Namespaces.md`). A user namespace can map an unprivileged host user to a privileged user inside a container, so an account that is UID 1000 on the host can appear as UID 0 inside a container. This is why "root inside a container" is not always the same as root on the host.

## Common mistakes and misconceptions

Believing that UID 0 must be named root is wrong. The kernel cares only about the number. An account named `toor` with UID 0 is fully root. Renaming root does not remove its power.

Believing that a locked password prevents all access is wrong. SSH key authentication, `sudo` configurations such as `NOPASSWD`, and credentialless services can still grant access. See [[Account-Locking]].

Believing that `/etc/passwd` is world-readable and therefore contains no sensitive data is mostly true on modern systems, but the GECOS field and home directory paths can still be useful to an attacker building a target profile.

## The user lifecycle and administration commands

Creating, changing, and removing accounts is a lifecycle. Most distributions provide a consistent set of commands for it. Understanding the lifecycle matters because each transition is a security-relevant event that should be deliberate and logged. The commands below are safe to practise in a lab VM.

The `useradd` command creates an account. On Debian-based systems it is a low-level tool that sets the fields in `/etc/passwd` and `/etc/shadow` but does not set a password by default. On RHEL-based systems the wrapper `adduser` is a friendlier front end, while on Debian `adduser` is itself a Perl script that prompts for details. This difference trips up learners who move between distributions. The details are covered in [[User-Creation]].

The `usermod` command changes an existing account. Common options include `-aG` to append supplementary groups (the `a` is essential; without it you replace the whole group list), `-s` to change the login shell, `-d` to change the home directory, `-L` to lock the account, and `-U` to unlock it. A frequent destructive mistake is `usermod -G sudo alice`, which removes alice from every other group. The safe form is `usermod -aG sudo alice`.

The `chsh` command changes a user's login shell, while `chfn` changes the GECOS (finger information) field. The `passwd` command sets or changes a password, and `chage` controls password ageing and expiry. All of these are explored in [[Password-Management]] and [[Login-Shells]].

To inspect the fields of a specific account, `getent` is more reliable than reading the file directly because it honours NSS:

```bash
getent passwd alice
```

Illustrative output:

```text
alice:x:1000:1000:Alice Example,,,:/home/alice:/bin/bash
```

The `getent` tool queries the same sources the system uses for real lookups, so it will find LDAP or SSSD accounts that are not in `/etc/passwd`. That makes it the correct tool for inventory on a domain-joined machine.

To see which groups an account belongs to, `id` and `groups` both work:

```bash
groups alice
id alice
```

`groups` prints only the group names, whereas `id` adds the numeric IDs. The first group returned is the primary group, read from the GID field in `/etc/passwd`.

## Naming conventions and account hygiene

Good account hygiene reduces the attack surface. Use lowercase names with no spaces, because many tools and scripts assume a restricted character set. Avoid names that reveal roles in a way that helps an attacker, such as `admin_backup`, and avoid reusing usernames after an account is deleted, because file ownership is recorded by UID rather than name. If you delete `alice` with UID 1000 and later create `bob` with UID 1000, bob inherits alice's old files. This is a classic and subtle security bug that [[User-Deletion]] addresses.

Set a consistent policy for service accounts: no interactive shell, a locked password, a home directory that is not writable by others, and a clear owner in the GECOS field. Document why each service account exists. An undocumented account is very hard to remove safely later.

Password ageing is another part of hygiene. The `chage -l alice` command shows when the password was last changed, when it expires, and how long the warning period is. For service accounts, expiry is usually disabled because a daemon cannot respond to a password prompt. For human accounts, an expiry policy forces periodic credential rotation, although modern guidance from NIST now emphasises long unique passwords over frequent forced rotation. The nuance is that rotation should happen on evidence of compromise, not blindly on a schedule.

## Accountability and auditing user actions

Because every process runs as a user, logs can be attributed to accounts. The audit framework (`auditd`) can watch account files and record changes. A rule such as the following watches `/etc/passwd` for writes:

```bash
sudo auditctl -w /etc/passwd -p wa -k identity_change
```

Here `-w` specifies the file to watch, `-p wa` selects write and attribute-change permissions, and `-k` attaches a searchable key. Changes can later be found with `ausearch -k identity_change`. This is a concrete detection control for unauthorized account creation. [[Audit-Framework]] and [[Linux-Logging]] cover the wider logging system.

Shell history also provides weak accountability. Bash writes commands to `~/.bash_history` when the session ends. Because history files are user-owned, a determined user can edit them, so they are not a trustworthy security record. Centralized audit logging is the reliable alternative.

The `last` command reads `/var/log/wtmp` and shows the full history of logins and logouts, including reboots. Comparing `last` output with the authorized-access policy is a simple way to find logins at unusual times or from unexpected terminals. For SSH access, `/var/log/auth.log` on Debian or `/var/log/secure` on RHEL records authentication attempts in detail, as discussed in [[SSH-Authentication-Linux]].

## Summary

Users are the identity primitives of Linux. They tie together authentication (proving who you are), authorization (what you may do), and accountability (what gets logged). The numeric UID is what the kernel actually enforces, while the human-readable name is a convenience resolved in user space. Mastering users prepares the ground for groups, permissions, sudo, and every access-control mechanism that follows.

## References

- [passwd(5) — Linux manual page](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [getpwnam(3) — Linux manual page](https://man7.org/linux/man-pages/man3/getpwnam.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [nsswitch.conf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu Server documentation — Users and groups](https://documentation.ubuntu.com/server/how-to/security/users-and-groups/) — Canonical, current. Accessed 2026-11-25.
- [Red Hat Enterprise Linux 9 documentation — Managing users and groups](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-users-and-groups) — Red Hat, current. Accessed 2026-11-25.
- [Linux Users and Groups — ArchWiki](https://wiki.archlinux.org/title/Users_and_groups) — Arch Linux community, current. Accessed 2026-11-25.
