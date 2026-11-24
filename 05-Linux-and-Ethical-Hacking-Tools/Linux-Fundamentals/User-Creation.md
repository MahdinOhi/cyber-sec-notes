---
title: User Creation on Linux
aliases:
  - Creating Linux Users
  - useradd
  - adduser
tags:
  - linux
  - identity
  - administration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# User Creation on Linux

> [!info]+ Key idea
>
> Creating a Linux user means populating several coordinated databases and filesystem locations at once. The `useradd` command is the low-level tool used on every distribution, while `adduser` is a friendlier wrapper on Debian systems, and both must produce a consistent account across `/etc/passwd`, `/etc/shadow`, `/etc/group`, and the home directory.

## Introduction and purpose

Adding a user is one of the first administrative tasks on a new system and one of the most security-relevant. A new account is a new identity that can own files, run processes, and potentially authenticate to services. If it is created with excessive privileges, a weak or empty password, or an unsafe shell, it becomes an entry point for attackers. If it is created inconsistently, it causes confusing failures that are hard to diagnose later.

Linux provides commands that automate the whole process. Rather than editing `/etc/passwd`, `/etc/shadow`, and `/etc/group` by hand, administrators use `useradd` or `adduser`, which allocate a UID and GID, create the home directory, populate configuration, and set sensible defaults. Understanding what these commands do behind the scenes is important, because it turns a memorized command into a predictable process that can be audited and automated.

User creation connects to [[Users]], [[UID]], [[GID]], [[passwd-File]], [[shadow-File]], [[group-File]], and [[Password-Management]]. It is also the foundation for [[Account-Locking]] and [[User-Deletion]].

## What happens during account creation

When a user is created, several things happen in a defined order:

1. A UID is allocated. The value is chosen from the range defined in `/etc/login.defs` by `UID_MIN` and `UID_MAX`, and it must be unique.
2. A primary GID is allocated. On most modern distributions a user-private group with the same name as the user is created, and this becomes the primary group.
3. An entry is written to `/etc/passwd` with the name, placeholder `x`, UID, GID, GECOS field, home directory, and login shell.
4. An entry is written to `/etc/shadow`, initially with a locked or empty password field depending on the options used.
5. If a user-private group is enabled, an entry is added to `/etc/group` and `/etc/gshadow`.
6. The home directory is created from the skeleton directory `/etc/skel`, and its ownership is set to the new user.
7. The mail spool and any other configured account resources may be created.

Each step matters. Skipping the home directory, for example, leaves a user whose `~` points to a path that does not exist, causing many programs to fail in odd ways. Leaving the shadow password empty creates an account that can be logged into with no credential. The commands below handle all of these steps.

## useradd and adduser

On all Linux distributions, `useradd` is the low-level utility that performs the steps above. On Debian and Ubuntu, `adduser` is a Perl script that prompts interactively for a password and details and calls `useradd` underneath. On RHEL and Fedora, `adduser` is simply a symbolic link or alias to `useradd`. This difference causes confusion when learners move between distributions.

The syntax of `useradd` is:

```text
useradd [options] username
```

Important options include:

- `-u UID` sets a specific user ID. It must be unique unless `-o` is also given to allow non-unique UIDs.
- `-g GID` sets the primary group by name or number. Without it, a user-private group is created on Debian-based systems.
- `-G group1,group2` adds supplementary groups.
- `-d /path` sets the home directory. Without it, `/home/username` is used.
- `-m` creates the home directory if it does not exist.
- `-M` does not create the home directory.
- `-s /path/to/shell` sets the login shell.
- `-c "comment"` sets the GECOS field.
- `-e YYYY-MM-DD` sets an account expiry date.
- `-f days` sets the inactivity period after password expiry.
- `-r` creates a system account, with a UID from the system range and no home directory by default.
- `-p hash` sets an encrypted password. This is rarely used because the hash must be precomputed; use `passwd` instead.

## Practical: creating accounts

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

Create a normal user with a home directory and the default shell:

```bash
sudo useradd -m -s /bin/bash alice
```

Then set a password:

```bash
sudo passwd alice
```

The `passwd` command prompts twice for the password and writes the hash to `/etc/shadow`. Without this step, the account has a locked password and cannot be logged into with a password, although other authentication methods might still work.

Verify the result:

```bash
id alice
getent passwd alice
sudo passwd -S alice
ls -ld /home/alice
```

Illustrative output:

```text
uid=1000(alice) gid=1000(alice) groups=1000(alice)
alice:x:1000:1000::/home/alice:/bin/bash
alice P  11/24/2026 0 99999 7 -1
drwxr-x--- 2 alice alice 4096 Nov 24 11:20 /home/alice
```

The home directory mode of 750 is a secure default: only the owner and group can access it, and others have no access. Check this with `ls -ld`, because some configurations create 755 homes, which expose files to other users.

Create a user with supplementary groups:

```bash
sudo useradd -m -G sudo,users bob
```

This creates bob and adds him to `sudo` and `users`. Adding someone to `sudo` grants full administrative rights, as explained in [[sudoers-File]], so this should be done only for trusted administrators.

Create a service account that cannot log in interactively:

```bash
sudo useradd -r -s /usr/sbin/nologin -d /var/lib/myapp myapp
```

The `-r` flag creates a system account, `-s /usr/sbin/nologin` prevents interactive login, and `-d` points to a state directory. No password is set, so password authentication is impossible. This is the correct pattern for daemons.

Create a user with a specific UID and expiry date:

```bash
sudo useradd -m -u 1500 -e 2026-12-31 -c "Contractor" contractor
```

This is useful when consistency across machines matters, for example with NFS where UIDs must match. The expiry date disables the account automatically at the end of the contract, which is a good hygiene practice.

On Debian-based systems, the interactive alternative is:

```bash
sudo adduser alice
```

This prompts for a password and optional details and is less error-prone for beginners. It also creates the home directory and copies skeleton files by default, whereas `useradd` requires `-m` on Debian.

> [!warning]+ Authorized use only
>
> Create accounts only on a local lab VM or an authorized system. Use dummy credentials, never real passwords. Test new accounts in a lab before deploying them widely, and follow your organization's account-provisioning policy.

## Defaults and configuration files

Several files control what `useradd` does by default. `/etc/login.defs` contains settings such as `UID_MIN`, `UID_MAX`, `GID_MIN`, `PASS_MAX_DAYS`, `PASS_MIN_DAYS`, `PASS_WARN_AGE`, and `CREATE_HOME`. View them with:

```bash
grep -E '^(UID|GID|PASS|CREATE_HOME)' /etc/login.defs
```

`/etc/default/useradd` contains additional defaults, including the default shell, the skeleton directory, and whether to create a mail spool:

```bash
cat /etc/default/useradd
```

Illustrative output:

```text
SHELL=/bin/sh
HOME_MODE=0750
CREATE_HOME=yes
```

The `SHELL=/bin/sh` default is why `useradd` without `-s` may give a user `/bin/sh` rather than bash on some distributions. Explicitly specifying `-s /bin/bash` avoids ambiguity.

The skeleton directory `/etc/skel` contains files copied into every new home directory, such as `.bashrc` and `.profile`. Administrators can place a standard message or configuration there so all new users start with a consistent environment. Because these files end up in user-owned homes, they should not contain secrets.

To see the effective defaults before creating an account:

```bash
useradd -D
```

This prints the values from `/etc/default/useradd`, giving a quick sanity check.

## Security analysis

Account creation is a provisioning boundary, and several security issues can arise:

- An account created without a password but with a valid shell may be accessible through other authentication paths or may allow anyone to log in at the console if the password field is empty.
- An account placed in `sudo` or `docker` by mistake grants administrative power.
- A reused UID causes two accounts to share ownership of files, which can leak data between users.
- A home directory with permissive mode, such as 777, lets other users read or modify the new user's files.
- An account with no expiry for a temporary contractor remains valid indefinitely, which is a common audit finding.

Detection and verification commands:

```bash
awk -F: '$3 >= 1000 {print $1, $3}' /etc/passwd
sudo awk -F: '($2 == "") {print $1}' /etc/shadow
ls -ld /home/*
getent group sudo docker
```

The first lists regular accounts and their UIDs so duplicates can be spotted. The second finds empty password fields, which should produce no output. The third checks home directory permissions. The fourth reveals who holds privileged group memberships.

Remediation for a wrongly configured account is to fix it immediately with `usermod` and `passwd`, or remove it with `userdel` if it was created in error. Because every change to account files is security-relevant, configure auditd to watch them, as described in [[Users]]. [[Privilege-Escalation-Misconfigurations]] discusses how excessive provisioning can be abused.

## Advanced: automation and centralized identity

On a single machine, `useradd` is sufficient. In a fleet, accounts should come from a central directory so that provisioning and deprovisioning happen in one place. SSSD connects Linux to LDAP, Active Directory, or FreeIPA, and PAM uses it for authentication. In such environments, local `useradd` should be reserved for break-glass accounts, and those accounts should be tightly controlled and audited.

Automation tools such as Ansible use modules like `ansible.builtin.user`, which wrap `useradd` and `usermod` idempotently. An idempotent operation can be repeated safely, which is important for configuration management. A typical task specifies the name, UID, groups, shell, and whether the account should be present, and the tool only makes changes if the current state differs.

When automating account creation, never pass passwords as plain text on a command line, because command lines are visible in the process table and may be logged. Use the tool's secure mechanisms, such as Ansible Vault or a secrets manager. Similarly, avoid `useradd -p` with a precomputed hash in a shell script, because the hash becomes a credential in source control.

Another advanced consideration is UID allocation across many machines. For NFS or distributed filesystems to work correctly, the same user must have the same UID everywhere. Organisations therefore maintain a central UID registry or rely on directory-server ID mapping. Allowing each machine to allocate UIDs independently leads to collisions and inaccessible files.

## Common useradd errors

`useradd: user 'alice' already exists` means the name is in use. Verify with `getent passwd alice`.

`useradd: UID 1000 is not unique` means another account holds that UID. Use `getent passwd 1000` to identify it. Duplicate UIDs make two names refer to the same identity and must be avoided unless there is a deliberate reason and the `-o` flag is used.

`useradd: group 'developers' does not exist` when using `-G` means the supplementary group must be created first with `groupadd`.

`useradd: invalid home directory` can occur when the path is not absolute or the parent does not exist. Use an absolute path and ensure the parent is present.

`useradd: cannot create directory /home/alice` usually means the parent directory is missing or permissions are wrong. Check with `ls -ld /home`.

A user who cannot log in after creation usually has no password set or a locked shadow entry. Check `sudo passwd -S alice` and set a password with `sudo passwd alice`. Another possibility is that the shell is `/usr/sbin/nologin`, which happens when `-s` is omitted on systems where the default is not interactive. See [[Login-Shells]].

## Account creation in automated environments

On a single host, `useradd` and `passwd` are enough. In a fleet, manual creation leads to inconsistent UIDs, shells, and group memberships, which breaks NFS and complicates audits. Configuration-management tools such as Ansible, Puppet, or Salt express the desired account state declaratively and make repeated runs safe. An Ansible task might specify the user name, UID, groups, shell, and home directory, and the tool only makes changes if the current state differs.

When automating, never place passwords in a playbook or script in plain text, and never use `useradd -p` with a literal hash in version control. Use a secrets manager, Ansible Vault, or a post-creation step that sets the password through a secure channel. Better still, avoid passwords for service accounts and use keys or tokens, which are easier to rotate and revoke.

Centralized identity through SSSD changes the picture again: on a domain-joined host, most accounts come from the directory and local creation should be limited to break-glass accounts. Those local accounts should be few, documented, and monitored, because they do not benefit from centralized policy. [[Access-Control-Linux]] discusses how NSS determines which sources are consulted.

## Checking defaults before creating accounts

Before creating a batch of accounts, inspect the effective defaults so the result is predictable. The command `useradd -D` prints the shell, home base directory, skeleton directory, group behaviour, and expiry defaults drawn from `/etc/default/useradd`. Together with the UID and GID ranges in `/etc/login.defs`, this determines what an account will look like when options are omitted.

```bash
useradd -D
grep -E '^(UID_MIN|UID_MAX|GID_MIN|GID_MAX|CREATE_HOME|USERGROUPS_ENAB)' /etc/login.defs
```

If `USERGROUPS_ENAB` is enabled, a user-private group is created for each new account, which is the modern default and improves isolation. If it is disabled, new users share a common group such as `users`, which means new files may be readable or writable by colleagues depending on the umask. Knowing this in advance prevents mistaken assumptions about file ownership.

## Common mistakes and misconceptions

Forgetting the `-m` flag on Debian means no home directory is created, and many programs then misbehave.

Forgetting to set a password leaves the account locked for password login, which may be intended for service accounts but is a mistake for human accounts.

Using `useradd -G` without also considering the primary group can produce unexpected file ownership in shared directories.

Adding a user to `sudo` casually grants full administrative rights; prefer a narrower group and sudo rule where possible.

Assuming account creation is complete when the passwd entry exists is wrong; shadow, group, and home directory state must all be correct.

## Verifying a newly created account

Creation is not complete until the account works. A short verification checklist catches the mistakes that otherwise surface days later. Check the passwd and shadow entries, the home directory, the shell, group membership, and a real login attempt in a lab:

```bash
getent passwd alice
sudo passwd -S alice
id alice
stat -c '%U %G %a %n' /home/alice
```

Illustrative output:

```text
alice:x:1000:1000::/home/alice:/bin/bash
alice P  11/24/2026 0 99999 7 -1
uid=1000(alice) gid=1000(alice) groups=1000(alice)
alice alice 750 /home/alice
```

The first line confirms the account exists with the expected UID and shell. The second shows a usable password, not a locked one. The third confirms group membership. The fourth confirms home ownership and restrictive permissions. [[Users]] and [[UID]] explain the fields, and [[Login-Shells]] explains why the shell value matters.

Finally, test an actual login from another terminal or with `su - alice`. A correct database entry is not enough if the shell binary is missing or the filesystem is full. Verification in the real context is the only reliable proof. [[PAM]] explains the authentication and account stages that also participate.

## Common provisioning policies

Organisations usually define a standard for new accounts: UID range, shell, home directory location, primary group scheme, initial group memberships, password length, and expiry. Encoding this standard in a script or configuration-management role prevents each administrator from making slightly different choices. [[Group-Management]] shows declarative group tasks, and the same approach applies to users.

For temporary accounts, include an expiry date at creation:

```bash
sudo useradd -m -e 2026-12-31 -s /bin/bash contractor
```

Illustrative verification:

```bash
sudo chage -l contractor | grep 'Account expires'
```

Illustrative output:

```text
Account expires                                         : Dec 31, 2026
```

This makes the account self-disabling at the end of the engagement, which is a useful hygiene control. [[Account-Locking]] and [[User-Deletion]] explain the follow-up steps. [[Password-Management]] covers password policy.

## Creation on a domain-joined host

On a machine joined to a directory, most users come from the directory and there is no local creation step. `getent passwd` will show them, but `grep /etc/passwd` will not. Local accounts should be reserved for break-glass access, documented, and monitored. [[passwd-File]] explains NSS ordering, and [[PAM]] explains how directory authentication is integrated through SSSD.

If a local break-glass account is created, treat it as highly privileged even if it has no special group membership, because it works when the directory is unavailable. Give it a strong password or key, store the credential securely, rotate it periodically, and audit every use. [[Root-User]] and [[Privilege-Escalation-Misconfigurations]] discuss why such accounts need extra control.
## Summary

Creating a user is a coordinated operation across UID allocation, passwd, shadow, group files, and the home directory. `useradd` is the universal low-level tool, `adduser` is a friendlier Debian wrapper, and understanding the defaults in `/etc/login.defs` and `/etc/default/useradd` makes the result predictable. Verifying UID uniqueness, home permissions, group membership, and password state turns creation into a secure, auditable process.

## References

- [useradd(8) — Linux manual page](https://man7.org/linux/man-pages/man8/useradd.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [adduser(8) — Debian manual page](https://manpages.debian.org/bookworm/adduser/adduser.8.en.html) — Debian project, current. Accessed 2026-11-25.
- [login.defs(5) — Linux manual page](https://man7.org/linux/man-pages/man5/login.defs.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [passwd(1) — Linux manual page](https://man7.org/linux/man-pages/man1/passwd.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu Server documentation — Users and groups](https://documentation.ubuntu.com/server/how-to/security/users-and-groups/) — Canonical, current. Accessed 2026-11-25.
- [Ansible documentation — user module](https://docs.ansible.com/ansible/latest/collections/ansible/builtin/user_module.html) — Red Hat, current. Accessed 2026-11-25.
