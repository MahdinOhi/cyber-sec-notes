---
title: The /etc/passwd File
aliases:
  - passwd File
  - /etc/passwd
tags:
  - linux
  - identity
  - configuration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# The /etc/passwd File

> [!info]+ Key idea
>
> `/etc/passwd` is the local database that maps user names to numeric identities and stores each account's primary group, home directory, and login shell. It is deliberately world-readable because many tools need name resolution, while the password hash itself lives in the protected `/etc/shadow` file.

## Introduction and purpose

Every local user account on a Linux system has a record in `/etc/passwd`. The file is a plain-text list with one line per account and fields separated by colons. When a tool translates a UID into a user name, or looks up where a user's home directory is, it ultimately consults this file through library functions such as `getpwnam` and `getpwuid`. It is one of the oldest and most stable parts of Unix, dating back to the earliest versions, and its format is specified by the POSIX standard.

The file has an unusual security design. It must be readable by every user because ordinary programs need to resolve names and home directories. But if it contained password hashes, any user could read and crack them offline. Early Unix systems did exactly that, which was a serious weakness. Modern systems move hashes to `/etc/shadow`, which only root can read, and leave a placeholder in `/etc/passwd`. This split is one of the clearest examples of how the user model evolved to support security.

Understanding `/etc/passwd` is prerequisite knowledge for [[Users]], [[UID]], [[shadow-File]], and [[group-File]]. It is also a key file to monitor for signs of compromise, because attackers often add a new account to it to maintain access.

## Field format

Each line has seven colon-separated fields:

```text
username:password:UID:GID:GECOS:home_directory:login_shell
```

Consider a representative line:

```text
alice:x:1000:1000:Alice Example,,,:/home/alice:/bin/bash
```

The fields are:

- username: the login name, usually lowercase and without spaces. This is what you type at a login prompt.
- password: historically the encrypted password, but now almost always the single character `x`, which means the real hash is in `/etc/shadow`. On some systems you may see `*` or `!`, both of which indicate that password login is not possible. A blank field, very rarely seen, means no password is required, which is extremely dangerous.
- UID: the numeric user ID, described in [[UID]]. Here it is 1000, a typical first login account on Ubuntu.
- GID: the numeric primary group ID, described in [[GID]]. Here it is 1000, indicating the user-private group scheme.
- GECOS: a free-text field for descriptive information such as the user's full name, office, and phone numbers. The name comes from the General Electric Comprehensive Operating System, whose accounting data influenced early Unix. It is rarely used today but can be read with the `finger` command where that service exists. Because it may contain personal information, treat it as sensitive.
- home directory: the absolute path to the user's home, used as the initial working directory at login and as the base for `~` expansion.
- login shell: the program started at login, usually `/bin/bash` on Ubuntu or `/bin/zsh` on some systems. A value of `/usr/sbin/nologin` or `/bin/false` prevents an interactive login. See [[Login-Shells]].

A system account line looks different:

```text
sshd:x:111:65534::/run/sshd:/usr/sbin/nologin
```

Here the UID is 111, the GECOS field is empty (the two colons in a row show this), the home is `/run/sshd`, and the shell is `/usr/sbin/nologin`. This account exists so the SSH daemon can own resources but cannot be logged into interactively.

## Practical: reading and querying the file

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

To view the whole file:

```bash
cat /etc/passwd
```

To print selected fields in a table:

```bash
cut -d: -f1,3,4,7 /etc/passwd
```

This uses `cut` with a colon delimiter and prints name, UID, GID, and shell.

To look up one user:

```bash
getent passwd alice
```

`getent` is generally better than `grep` on the file because it honours the Name Service Switch configuration in `/etc/nsswitch.conf` and can return accounts from LDAP or SSSD. On a standalone lab machine the result is the same, but in an enterprise the difference matters.

To resolve a UID to a name:

```bash
getent passwd 1000
```

To list only accounts with a real shell:

```bash
awk -F: '$7 !~ /nologin|false/ {print $1, $3, $7}' /etc/passwd
```

To find all UID 0 accounts:

```bash
awk -F: '$3 == 0 {print $1, $7}' /etc/passwd
```

Only root should appear. A second UID 0 account is a classic persistence mechanism and is discussed in [[Privilege-Escalation-Misconfigurations]].

To check field count and spot malformed lines:

```bash
awk -F: 'NF != 7 {print NR, $0}' /etc/passwd
```

A line with a field count other than seven is corrupt and can cause unpredictable behaviour in account tools.

## Editing the file

Although it is technically possible to edit `/etc/passwd` directly with a text editor, this is bad practice. Distribution-provided commands such as `useradd`, `usermod`, and `userdel` maintain consistency across `/etc/passwd`, `/etc/shadow`, `/etc/group`, home directories, and mail spools. Direct edits can leave the account database inconsistent, for example a passwd entry with no shadow entry, which results in an account with no password.

If an emergency edit is unavoidable, use a tool that validates syntax and take a backup first:

```bash
sudo cp /etc/passwd /etc/passwd.bak
sudo vipw
```

`vipw` is the safe editor for `/etc/passwd`. It locks the file against concurrent modification and checks the result before committing. The equivalent for `/etc/shadow` is `vipw -s`, and for `/etc/group` it is `vigr`. These tools are part of the standard passwd package.

> [!warning]+ Authorized use only
>
> Account database changes must be performed only on a local lab VM or an authorized system. A malformed `/etc/passwd` can prevent all users from logging in. Keep a root shell open and take a snapshot before any manual edit, and use dummy accounts only.

## Security analysis

Because `/etc/passwd` is world-readable, it is not a secret, but it is highly useful to an attacker for reconnaissance. It reveals every account name, every UID, home directory paths, shells, and descriptive information. An attacker uses this to identify which accounts exist, which have shells, and which are likely to have privileges.

The main attack patterns are:

- Adding a new UID 0 account for persistence. This is easy to detect with the UID 0 check above.
- Changing an existing account's UID to 0, which grants it root power without adding a new name.
- Changing the shell of a system account to a real shell so it can be used for interactive login.
- Reading the GECOS field to build a target profile for social engineering.

Detection measures include file-integrity monitoring and regular audits:

```bash
ls -l /etc/passwd
sudo stat -c '%a %U %G %n' /etc/passwd
grep -R '^[^:]*:[^:]*:0:' /etc/passwd
```

The file should normally be mode 644, owned by root and group root, and not writable by anyone else. A writable `/etc/passwd` is a critical vulnerability because any user could add a root account. The third command is another way to find UID 0 entries.

Remediation for a suspicious entry is to preserve evidence, determine how it was created, and remove it with `userdel` or a careful `vipw` edit. Examine `/etc/shadow`, `/etc/group`, SSH authorized keys, and shell history for related changes. Forward authentication and audit logs off-host so a compromised root cannot erase the trail. [[Account-Locking]] and [[User-Deletion]] describe the account-management mechanics.

## Advanced: NSS, directory services, and consistency

`/etc/passwd` is only one possible source of account data. The Name Service Switch configuration in `/etc/nsswitch.conf` determines the order in which sources are consulted. A typical line is:

```text
passwd: files systemd sss
```

This means local files first, then the systemd user database, then SSSD for directory-service accounts. Consequently, `getent passwd` may return accounts that are not in the file at all. Any audit that only reads `/etc/passwd` is incomplete on a domain-joined machine.

The systemd user database is worth noting. Systems with systemd can hold dynamically allocated users for services in `/var/lib/systemd`, with UIDs in the range 60001 and above. These accounts do not appear in `/etc/passwd`, which surprises administrators who assume the file is the whole story.

Consistency between `/etc/passwd` and `/etc/shadow` matters. Each account in passwd normally has a corresponding shadow entry. The `pwck` command checks this:

```bash
sudo pwck
```

It reports malformed entries, duplicate UIDs, and missing shadow records. Running it after manual edits or during a security audit is good practice. The companion `grpck` checks group files.

Another advanced topic is the `+` and `-` entries used with NIS, an older directory service. A line beginning with `+` includes NIS entries at that point, and one beginning with `-` excludes them. Modern systems rarely use this, but seeing such a line indicates legacy NIS configuration that deserves review.

## Historical background and standards

The passwd file dates to the earliest Unix systems and was originally integrated with the password hashing scheme: the second field held the encrypted password. This design was adequate when computers were isolated and users were trusted, but as networks grew it became clear that exposing hashes to every local user enabled offline cracking. The shadow password scheme, which moved hashes to a protected file, appeared in the 1980s and became widespread in the 1990s. The placeholder `x` in the second field is the visible remnant of that change.

The format is formalised by POSIX, which specifies the functions for reading it, such as `getpwent`, `getpwnam`, and `getpwuid`. POSIX does not mandate the shadow split, which is why it is a Unix and Linux convention rather than a standard requirement. This matters when porting applications to systems such as BSD variants, which have their own shadow-like databases.

The GECOS field is a fascinating historical artifact. It originally held data for the General Electric Comprehensive Operating System, which early Unix installations used for batch accounting. The abbreviation stuck even though the original purpose vanished. Modern systems use the field for the user's full name and contact details, and it is shown by commands such as `finger` where that service is enabled. Because it can contain personal information, some privacy-focused configurations leave it empty.

## A worked field-by-field walkthrough

To make the format concrete, consider this entry and interpret each field in turn:

```text
svc_backup:x:995:992:Backup service:/var/lib/backup:/usr/sbin/nologin
```

- The name is `svc_backup`, indicating a service account rather than a person.
- The `x` means the password hash, if any, is in `/etc/shadow`.
- UID 995 places it in the system range on Ubuntu, below the login threshold of 1000.
- GID 992 is its primary group, probably a matching service group.
- The GECOS field is a description, which is good practice for service accounts because it explains their purpose.
- The home directory `/var/lib/backup` gives the service a place to store state.
- The shell `/usr/sbin/nologin` prevents interactive login, which is appropriate because no human should log into this account.

From this single line, an auditor can conclude that the account is a low-privilege service identity with no interactive access. If the shell were `/bin/bash`, that would be a finding worth investigating. If the UID were 0, it would be a severe finding.

## Common passwd-related errors

`useradd: user 'alice' already exists` means the name is taken. Check with `getent passwd alice`.

`useradd: UID 1000 is not unique` means another account already holds that UID. Duplicate UIDs are dangerous because they make two names refer to the same identity.

A user who cannot log in despite a correct password may have an expired account or a locked shadow entry. Check `chage -l` and `passwd -S`, as described in [[Account-Locking]].

A file showing a numeric owner instead of a name means the UID has no passwd entry, which is the orphan problem covered in [[UID]].

`pwck` reports "no shadow password entry" when an account lacks a corresponding shadow record. This can happen after a manual file edit and should be fixed by recreating the account properly or adding a valid shadow entry with root privileges.

## Relationship to other account files

The passwd file is one part of a set of related databases. The shadow file holds the password hash and ageing fields; the group file holds group definitions; gshadow holds group secrets. Together they form the local account database. A consistent account exists in passwd and shadow, with its primary group defined in the group file. Tools such as `useradd` maintain all of them, which is why manual edits are discouraged.

The `getent` command queries all of these through NSS, so it is the right tool for both scripts and audits. When a user is reported by `getent passwd` but not by `grep /etc/passwd`, the account comes from a directory service. When a user appears in passwd but not in shadow, the account database is inconsistent and `pwck` will report it.

Home directories and mail spools are file-system state associated with accounts but not recorded inside these files beyond a path. Deleting a passwd entry does not delete the home directory, which is why [[User-Deletion]] discusses cleanup. Conversely, leaving a home directory behind after deleting an account can expose data to a future user who receives the same UID.

## Common mistakes and misconceptions

Assuming `/etc/passwd` contains password hashes is wrong on modern systems; the field is a placeholder and the hash is in `/etc/shadow`.

Using `grep` instead of `getent` on a domain-joined machine gives an incomplete answer.

Leaving a blank password field, or `nullok` in PAM, creates an account with no password and should never be done.

Editing the file directly instead of using `useradd` and friends risks inconsistent account state.

Thinking that a world-readable file is unimportant for security is wrong; it is a rich source of reconnaissance for an attacker.

## The passwd file and login behaviour

The shell field of a passwd entry determines what happens after authentication, but the file also influences other login behaviour. The home directory path is used as the initial working directory and as the base for tilde expansion, as described in [[Shell-Expansion]]. If that directory does not exist, many programs fail in confusing ways even though login itself succeeds. [[Login-Shells]] explains the startup files that are then read.

The GECOS field can be set with `chfn` and displayed by `finger` where that service is available. Because it may contain personal information, some privacy policies require it to be empty. An auditor can check it quickly:

```bash
awk -F: 'length($5) > 0 {print $1, $5}' /etc/passwd
```

Illustrative output lists accounts with descriptive information. [[Users]] discusses why the field exists and [[passwd-File]] above covers the seven-field format.

## Home directory ownership and permissions

A passwd entry that points to a home directory with wrong ownership or permissions is a security problem. If the directory is owned by another user, the account may not be able to write its configuration, or worse, another user may be able to modify files it reads. Check with:

```bash
while IFS=: read -r u x uid gid gecos home shell; do
    [ -d "$home" ] || continue
    stat -c '%U %G %a %n' "$home"
done < /etc/passwd
```

Illustrative output:

```text
root root 700 /root
alice alice 750 /home/alice
www-data www-data 755 /var/www
```

Illustrative only; actual output depends on the system. Home directories for human users are commonly mode 750 or 700, while service directories vary. [[Filesystem-Permissions]] and [[Umask]] explain how these modes are set and interpreted. [[User-Creation]] describes the skeleton directory copied into a new home.

## Consistency with the shadow file

Every local account should have a corresponding shadow entry. The `pwck` command checks this and reports inconsistencies:

```bash
sudo pwck
```

Illustrative output is silent on a healthy system. A message such as "no shadow password entry" indicates an inconsistent account database, which can result in an account with no password or one that cannot authenticate. The fix is to recreate the account properly or add a valid shadow entry with root privileges, not to edit files by hand. [[shadow-File]] describes the shadow format, and [[User-Creation]] explains how accounts are normally created.

A missing passwd entry with an existing shadow entry is similarly inconsistent and produces an orphaned hash. It may indicate a clumsy manual deletion. [[User-Deletion]] covers the proper removal process and the orphaned-file problem that follows UID reuse.

## Passwd file in the boot and recovery process

The passwd file is needed early in boot and during single-user recovery. If it is missing or malformed, login fails and services that resolve user names may not start. This is why recovery procedures often boot from a live environment and edit the file directly, as noted in [[Root-User]]. Keeping a known-good copy in a secure location and using file-integrity monitoring makes such incidents easier to resolve. [[Audit-Framework]] and [[Linux-Logging]] cover detection.
## Summary

`/etc/passwd` is the seven-field local account database that maps names to UIDs, primary groups, home directories, and shells. Its world-readable design is safe only because password hashes were moved to `/etc/shadow`. Reading it correctly with `getent`, auditing it for unexpected UID 0 or shell changes, and maintaining it with the proper tools are essential administrative and defensive skills.

## References

- [passwd(5) — Linux manual page](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [getpwnam(3) — Linux manual page](https://man7.org/linux/man-pages/man3/getpwnam.3.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [vipw(8) — Linux manual page](https://man7.org/linux/man-pages/man8/vipw.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [nsswitch.conf(5) — Linux manual page](https://man7.org/linux/man-pages/man5/nsswitch.conf.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [pwck(8) — Linux manual page](https://man7.org/linux/man-pages/man8/pwck.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Red Hat Enterprise Linux 9 documentation — Managing users and groups](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-users-and-groups) — Red Hat, current. Accessed 2026-11-25.
