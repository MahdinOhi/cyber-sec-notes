---
title: File Permission Hardening
aliases:
  - File Permissions
  - chmod chown umask and ACLs
  - NTFS Permissions
tags:
  - system-security
  - hardening
  - permissions
  - linux
  - windows
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# File Permission Hardening

> [!info]+ Key idea
>
> File permissions decide who may read, write, or execute data and programs. Hardening them means giving each file the narrowest access that still works, setting safe defaults for new files, and using access control lists when the basic owner-group-other model is not expressive enough. Linux uses `chmod`, `chown`, `umask`, and `setfacl`; Windows uses NTFS permissions and `icacls`.

## The permission model and why it matters

Every multi-user operating system must answer three questions for each file access: who is asking, what are they trying to do, and are they allowed? The answer is stored as metadata attached to the file. If that metadata is too broad, an attacker who gains any foothold can read configuration files with secrets, modify binaries, or plant startup scripts.

Hardening file permissions serves several goals at once:

- Confidentiality: only the owner or a service account can read secret material.
- Integrity: only administrators can change executables and configuration.
- Accountability: individual accounts are used instead of shared ones, so audit records make sense.
- Containment: a compromised service account cannot write outside its own directory.

This is a direct application of [[Complete-Mediation]]: the operating system checks permissions on every access, not only when a file is opened. Directory-specific concerns such as traversal, sticky bits, and world-writable directories are covered separately in [[Directory-Permission-Hardening]].

> [!warning]+ Permission changes can break software and lock you out
>
> Removing read or execute permission from the wrong file can stop a service, and changing ownership can make configuration unwritable by its daemon. Take a snapshot or backup, record the original mode and owner before changing anything, and test in a lab. Have a root or administrator path available for rollback.

## Linux: the owner-group-other model

Each Linux file has an owner, a group, and three permission triples: read (`r`), write (`w`), and execute (`x`) for owner, group, and others. A directory's execute bit means the ability to traverse it, not to run it. Symbolic modes such as `rwxr-x---` map to octal values: `r=4`, `w=2`, `x=1`, so `rwxr-x---` is `750`.

Inspect permissions and ownership:

```bash
# Purpose: list files with permissions, owner, and group.
ls -l /etc/ssh/sshd_config
# Example output (illustrative):
# -rw-r--r-- 1 root root 3251 Nov 23 09:12 /etc/ssh/sshd_config

# Show numeric IDs and SELinux context where applicable:
ls -ln /etc/shadow
# Example output (illustrative):
# ---------- 1 0 42 812 Nov 23 09:12 /etc/shadow
```

`/etc/shadow` with mode `000` and root ownership is the expected hardened state on most distributions: even the group cannot read password hashes.

### `chmod` — change mode

```bash
# Syntax: chmod [options] MODE FILE...
# Privileges: the file owner or root.

# Symbolic form: remove group and other write/execute bits.
chmod go-wx labfile.txt

# Octal form: owner read/write/execute, group read/execute, none for others.
chmod 750 labscript.sh

# Recursive change (use with care).
sudo chmod -R o-rwx /srv/labapp
```

Flags: `-R` applies recursively; `--reference=FILE` copies the mode of another file, which is useful for consistency; `-v` prints each change. A common error is a recursive `chmod -R 777`, which creates a severe security hole and is never appropriate as a fix for an access-denied problem.

Possible errors: `chmod: changing permissions of 'file': Operation not permitted` means you are neither the owner nor root. Verification: `ls -l` shows the new mode. Security implication: executable bits on files in world-writable directories are a common escalation path, so keep such directories sticky as described in [[Directory-Permission-Hardening]].

### `chown` — change owner and group

```bash
# Syntax: chown [options] [OWNER][:GROUP] FILE...
# Privileges: root to change the owner; a user in the group to change the group to one they belong to.

sudo chown root:root /etc/labapp.conf
sudo chown labsvc:labsvc /srv/labapp/data
sudo chown -R labsvc:labsvc /srv/labapp
sudo chgrp labgroup /srv/shared/file.txt
```

The colon separates owner and group; `:group` changes only the group, and `owner:` changes only the owner. `-R` is recursive, and `--reference=FILE` copies ownership from another file.

Possible errors: `chown: invalid user: 'labuser'` means the account does not exist; `Operation not permitted` when changing ownership without root. Verification: `ls -l` or `stat -c '%U:%G %a %n' FILE`. Security implication: a file in a system directory owned by an ordinary user can allow that user to replace configuration or binaries, so ownership is as important as mode.

### `umask` — default permissions for new files

`umask` is a shell setting, not a command that changes existing files. It subtracts permissions from the default mode used when a process creates a file. The default is 666 for regular files and 777 for directories; a umask of 022 produces 644 files and 755 directories, while 027 produces 640 files and 750 directories.

```bash
# Purpose: view and set the default permission mask for the current shell.
# Syntax: umask [-S] [MASK]
umask            # current value, e.g. 0022
umask -S         # symbolic form, e.g. u=rwx,g=rx,o=rx
umask 027        # new files 640, new directories 750
```

To make it persistent, set it in `/etc/profile`, a file in `/etc/profile.d/`, or the user's shell profile. For daemons, systemd provides `UMask=` in the unit file, which is the reliable way to control the permissions of files they create.

Illustrative verification:

```bash
umask 027
touch labfile.txt
mkdir labdir
ls -ld labfile.txt labdir
# Example output (illustrative):
# -rw-r----- 1 labuser labuser 0 Nov 23 09:20 labfile.txt
# drwxr-x--- 2 labuser labuser 4096 Nov 23 09:20 labdir
```

Possible errors: a umask that is too strict, such as 077, can break shared workflows because group members cannot read each other's files. Security implication: a lax umask such as 000 creates world-writable files by default, which is a slow but serious baseline failure.

### ACLs with `setfacl`

The owner-group-other model cannot express "give this one user read access without changing the group." Access control lists (ACLs) add named user and group entries. They require filesystem support, which ext4, XFS, and most common filesystems provide.

```bash
# Purpose: view and modify extended permissions.
# Syntax: setfacl [options] -m| -x RULES FILE...
# Privileges: file owner or root.

getfacl /srv/labapp/config.ini
sudo setfacl -m u:auditor:r /srv/labapp/config.ini
sudo setfacl -m g:labteam:rwx -R /srv/labapp
sudo setfacl -x u:auditor /srv/labapp/config.ini
sudo setfacl -b /srv/labapp/config.ini        # remove all extended ACL entries
```

Rule syntax: `u:USER:PERMS` for a named user, `g:GROUP:PERMS` for a named group, and `m::PERMS` for the effective rights mask. `-m` modifies, `-x` removes a specific entry, `-R` applies recursively, and `-b` removes all extended entries.

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ getfacl /srv/labapp/config.ini
# file: srv/labapp/config.ini
# owner: root
# group: root
user::rw-
user:auditor:r--
group::r--
mask::r--
other::---
```

A `+` after the mode in `ls -l` indicates an ACL is present. Possible errors: `setfacl: Operation not supported` means the filesystem or mount does not support ACLs; `setfacl: Invalid argument` often means a malformed rule. Verification: `getfacl` shows the entry and `ls -l` shows the `+`.

Security implication: ACLs are powerful but easy to overlook in audits, because a file with a harmless-looking `644` mode may grant access through named entries. Include `getfacl` in baseline validation where ACLs are used.

## Windows: NTFS permissions and `icacls`

Windows filesystems (NTFS and ReFS) store permissions as access control entries in a discretionary access control list (DACL). Each entry has a trustee (a user or group) and a set of rights such as FullControl, Modify, ReadAndExecute, Write, and ListFolderContents. Permissions are inherited from parent folders unless inheritance is disabled.

Key concepts:

- Inheritance propagates permissions to child objects, which is why fixing a top-level folder's ACL often fixes an entire tree.
- Explicit deny entries override allows, so they should be used sparingly and never for broad groups.
- The effective permissions of a user are the combined result of all applicable entries, including group membership.
- Ownership matters because owners can change the DACL, even if they cannot read the file.

Inspect and change with `icacls`:

```powershell
# Purpose: display or modify NTFS permissions.
# Syntax: icacls <path> [/grant trustee:rights] [/remove trustee] [/inheritance:e|d|r]
# Privileges: owner, administrator, or an account with WRITE_DAC; run elevated for system paths.

icacls C:\Lab\app\config.ini

# Grant read and execute to a group, then a specific user:
icacls C:\Lab\app /grant "BUILTIN\Users:(RX)"
icacls C:\Lab\app\config.ini /grant "LAB-VM01\auditor:(R)"

# Remove a trustee's entries:
icacls C:\Lab\app\config.ini /remove "LAB-VM01\olduser"

# Make an administrator the owner:
icacls C:\Lab\app /setowner "LAB-VM01\labadmin"
```

Illustrative output:

```text
# Example output on Windows Server 2022 (illustrative)
C:\Lab\app\config.ini NT AUTHORITY\SYSTEM:(I)(F)
                      BUILTIN\Administrators:(I)(F)
                      LAB-VM01\auditor:(R)
                      BUILTIN\Users:(RX)
```

Rights abbreviations: `F` full control, `M` modify, `RX` read and execute, `R` read, `W` write, and `(I)` means inherited.

Possible errors: "Access is denied" without elevation; `icacls` may warn about processing a path with inherited entries when using `/grant` without `/inheritance`. Verification: re-run `icacls`, or use the Effective Access tab of the folder's Properties → Security dialog.

For a complete view including inherited vs explicit entries, use PowerShell:

```powershell
(Get-Acl -Path 'C:\Lab\app\config.ini').Access |
    Select-Object IdentityReference, FileSystemRights, AccessControlType, IsInherited
```

Security implication: granting `Users` write access to program directories is a common misconfiguration that allows malware to replace binaries. Application directories should generally be writable only by administrators or the installing service, while data directories get narrower grants.

## Special bits and dangerous permissions

Both platforms have metadata beyond ordinary read/write/execute:

- Linux setuid (`4000`) and setgid (`2000`) bits make a program run with the file owner's or group's privileges. They are necessary for tools such as `passwd` but dangerous on custom binaries. Find them with `find / -xdev -type f -perm /6000 -ls`.
- The sticky bit (`1000`) on a directory restricts deletion of files to their owner or the directory owner; see [[Directory-Permission-Hardening]].
- Windows files marked as executables can be blocked by Windows Defender Application Control, which is introduced in [[Introduction-to-System-Hardening]] and developed in Module 6.

## Hardening workflow for permissions

1. Inventory sensitive paths: configuration directories, credential stores, executable locations, and data directories.
2. Record the current mode, owner, and ACLs as the rollback baseline.
3. Decide the required access for each identity, starting from deny and adding only what is needed.
4. Apply changes to a lab copy, then verify software still works.
5. Deploy with a script or configuration management so the state is repeatable; see [[System-Hardening-Automation]].
6. Validate with `ls -l`, `getfacl`, `icacls`, or `Get-Acl`, and keep the output as evidence.
7. Monitor for changes with audit rules or object-access auditing, described in [[Logging-and-Auditing]].

> [!tip]+ Fix the default, not just the exceptions
>
> Tightening `umask` and Windows default folder ACLs prevents new insecure files from appearing. Cleaning up one file at a time leaves the underlying cause in place and the problem returns after the next software update.

## Security analysis and common mistakes

Overly broad permissions are a frequent root cause of privilege escalation. A world-readable credential file turns any local foothold into a credential theft; a writable service binary turns any write access into code execution as that service. Attackers actively search for these conditions after initial access.

Common mistakes:

- Using `chmod 777` or granting Everyone Full Control to fix an access problem.
- Recursive ownership or permission changes without checking what is in the tree.
- Forgetting that ACL entries can grant access beyond the mode bits.
- Setting `umask` in a shell profile but not for daemons, so service-created files remain permissive.
- Leaving setuid binaries in place without verifying they are legitimate and needed.
- Ignoring inherited permissions on Windows, so a child folder remains exposed after its parent was fixed.
- Assuming a file is protected because its parent directory is protected; hard links and alternate access paths can complicate this.

## Summary

File permission hardening applies least privilege to data and executables. On Linux use `chmod` for modes, `chown` for ownership, `umask` for safe defaults, and `setfacl` for named entries. On Windows use NTFS DACLs with `icacls` or `Get-Acl`, respecting inheritance. Record the original state, test in the lab, verify with inspection commands, and monitor for change. Directory-level concerns are covered in [[Directory-Permission-Hardening]].

## References

- [chmod(1) manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [chown(1) manual page](https://man7.org/linux/man-pages/man1/chown.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [acl(5) manual page](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [setfacl(1) manual page](https://man7.org/linux/man-pages/man1/setfacl.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft Learn, current. Accessed 2026-11-23.
- [Access Control in Windows (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control) — Microsoft, current. Accessed 2026-11-23.
