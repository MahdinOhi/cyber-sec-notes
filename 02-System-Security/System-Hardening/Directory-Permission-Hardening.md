---
title: Directory Permission Hardening
aliases:
  - Directory Permissions
  - Sticky Bit and Traversal
  - Shared Folder Security
tags:
  - system-security
  - hardening
  - permissions
  - directories
  - linux
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Directory Permission Hardening

> [!info]+ Key idea
>
> Directories are containers, so their permissions control both listing and the ability to reach files inside them. A world-writable directory without the sticky bit lets one user delete another user's files, and a home directory that is too open exposes private data. Hardening directories means fixing traversal, write, and ownership rules, not just individual file modes.

## Why directories need their own rules

On Linux a directory's permissions have a different meaning from a file's:

- Read (`r`) on a directory allows listing the names inside it.
- Write (`w`) allows creating, deleting, and renaming entries in it.
- Execute (`x`) allows traversing it, meaning passing through it on the way to a named child.

This distinction creates intuitive traps. A directory with mode `711` lets a user reach a known file inside but not list the directory. A directory with mode `666` lets anyone create and delete entries but not traverse into subdirectories. A directory that is world-writable and lacks the sticky bit is a classic local attack: any user can delete or rename another user's files, including files a privileged process is about to read.

Windows folders use similar concepts with different names. The "List Folder Contents" right allows listing, "Traverse Folder" allows passing through, and the combination of read and execute rights usually covers both. Inheritance from parent folders is central to Windows permission design.

> [!warning]+ Changing directory permissions can break access widely
>
> A recursive change on a home directory tree or a shared folder can affect many users and services at once. Record original modes, test on a lab copy, and keep a rollback command. For Linux, `find` with `-exec chmod` is reversible only if you saved the original state.

## Traversal and the execute bit

Traversal is the ability to use a directory as part of a path. Without execute permission on every parent directory, a user cannot reach a file even if the file itself is readable.

Inspect a path component by component:

```bash
# Purpose: show permissions on every directory in a path.
namei -l /home/labuser/.ssh/authorized_keys
```

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
f: /home/labuser/.ssh/authorized_keys
drwxr-xr-x root    root    /
drwxr-xr-x root    root    home
drwxr-x--- labuser labuser labuser
drwx------ labuser labuser .ssh
-rw------- labuser labuser authorized_keys
```

This is a healthy chain. The home directory allows only its owner and group to traverse; the `.ssh` directory is private to the owner; the key file is readable only by its owner. If SSH still complains about permissions, the parent chain is the first thing to check, because `sshd` refuses to use key files in directories writable by others.

Common traversal mistakes:

- Removing execute from a parent to "hide" a directory, which also breaks legitimate access by services.
- Giving execute but not read, which allows access to known paths while hiding the listing; useful in narrow cases but confusing.
- Setting `777` on a parent to make one child accessible, which exposes everything else too.

## Finding world-writable directories

World-writable directories are not automatically wrong: `/tmp` and `/var/tmp` must be writable by all users. The problem is a world-writable directory without the sticky bit, or one in an unexpected location.

```bash
# Purpose: find world-writable directories, excluding virtual filesystems.
sudo find / -xdev -type d -perm -0002 -print 2>/dev/null

# Narrow to those missing the sticky bit:
sudo find / -xdev -type d -perm -0002 ! -perm -1000 -print 2>/dev/null
```

Flags: `-xdev` keeps the search on one filesystem, avoiding `/proc` and `/sys`; `-perm -0002` means the other-write bit is set; `! -perm -1000` means the sticky bit is not set; `2>/dev/null` hides permission-denied messages.

Illustrative output:

```text
# Example output on Ubuntu 24.04 (illustrative)
/tmp
/var/tmp
/srv/labapp/uploads
```

`/tmp` and `/var/tmp` are expected because they carry the sticky bit. `/srv/labapp/uploads` needs investigation: if an unprivileged user can write there and the sticky bit is absent, they could delete a file that a privileged process later reads or executes.

Possible errors: on a large filesystem the command can be slow; restrict the starting path. Verification: re-run the command after the fix and confirm only expected directories remain.

## The sticky bit

The sticky bit (`1000` in octal, `t` in symbolic output) on a directory means that only the owner of a file, the owner of the directory, or root may delete or rename that file. This is why `/tmp` works: everyone can create files, but nobody can delete someone else's.

```bash
# Purpose: inspect and set the sticky bit.
ls -ld /tmp
# Example output (illustrative): drwxrwxrwt 1 root root 4096 Nov 23 09:30 /tmp

sudo chmod 1777 /srv/labapp/uploads       # octal: sticky + rwx for all
sudo chmod +t /srv/labapp/uploads         # symbolic equivalent
sudo chmod -t /srv/labapp/uploads         # remove it (rollback for the change above)
```

A sticky directory still allows every user to create files, so it does not provide confidentiality. Its purpose is to prevent deletion and renaming attacks. For a shared upload area, a better design is often a dedicated group with restricted umask, described below.

Security implication: a sticky bit on a file, as opposed to a directory, has a different historical meaning related to swap caching and is rarely relevant today. Confusing the two is a common mistake.

## Home directories

User home directories are a high-value target because they hold keys, browser data, and configuration. Standard hardening is owner-only access:

```bash
# Purpose: secure a lab user's home directory and SSH metadata.
sudo chmod 750 /home/labuser
sudo chmod 700 /home/labuser/.ssh
sudo chmod 600 /home/labuser/.ssh/authorized_keys
sudo chown -R labuser:labuser /home/labuser

# Verify:
ls -ld /home/labuser /home/labuser/.ssh /home/labuser/.ssh/authorized_keys
```

A home directory mode of `750` lets the owner and their primary group traverse; `700` is stricter. Group-readable homes are common where a shared group is needed, but they expose data to every group member. Check what the group contains before choosing.

For new accounts, the `HOME_MODE` setting in `/etc/login.defs` controls the default home directory mode on many distributions, and `useradd -K` can override it. This is the default-setting approach described in [[File-Permission-Hardening]].

> [!warning]+ Root's home and service homes
>
> Securing `/root` to `700` is normal and important. Service accounts often have a home directory such as `/var/lib/labsvc`; tightening it may break the service if it lacks permission to read its own data. Verify with the service's unit file and logs before changing ownership or mode.

## Shared folders and group collaboration

A shared directory needs a different model from a private home. The usual Linux pattern is a dedicated group with setgid on the directory so new files inherit the group:

```bash
# Create the group and add members:
sudo groupadd labteam
sudo usermod -aG labteam labuser

# Set ownership and the setgid bit; 2770 means setgid + rwx for owner and group only.
sudo mkdir -p /srv/labshare
sudo chown root:labteam /srv/labshare
sudo chmod 2770 /srv/labshare
```

With setgid (`2000`), files created inside inherit the `labteam` group rather than the creator's primary group. Combined with a `umask` of `002` in the group's shell or a default ACL, members can write each other's files. Default ACLs are set with `setfacl -d -m g:labteam:rwx /srv/labshare` and were introduced in [[File-Permission-Hardening]].

Illustrative verification:

```text
# Example output on Ubuntu 24.04 (illustrative)
$ ls -ld /srv/labshare
drwxrws--- 2 root labteam 4096 Nov 23 09:40 /srv/labshare
```

The `s` in the group execute position marks setgid. Possible errors: group changes do not take effect in an existing session until the user logs out and back in, which is a common source of confusion.

Windows shared folders combine NTFS permissions with share permissions. The effective access is the more restrictive of the two, so a share granted Everyone Full Control is still limited by NTFS, but a misconfigured NTFS grant can expose data over the network. Use a dedicated domain or local group, grant it Modify on the folder, and avoid broad Everyone grants. `icacls` and Effective Access were covered in [[File-Permission-Hardening]].

## Special and sensitive directories

Several system directories deserve explicit attention in a baseline:

| Directory | Typical mode | Why it matters |
|---|---|---|
| `/tmp`, `/var/tmp` | `1777` | World-writable with sticky bit required for normal operation |
| `/home` | `755` or `751` | Parent of user homes; should not be writable by users |
| `/root` | `700` | Contains root's keys and history |
| `/etc/ssh` | `755`, files `644` or `600` | `sshd` refuses group/world-writable configuration or keys |
| `/var/log` | `755` | Logs must be readable for operations but not writable by all users |
| `/srv/<app>` | role-specific | Application data should be writable only by its service account |

For log directories, note that write access often needs to be granted to a specific logging group while read access is restricted to administrators and the monitoring system; see [[Logging-and-Auditing]].

## Windows folder hardening equivalent

On Windows, the folder-level equivalents are:

- Remove inherited permissions where they grant overly broad access, using the Advanced Security Settings dialog or `icacls /inheritance:r`, then add explicit grants.
- Ensure user profile folders grant access only to the user, SYSTEM, and Administrators.
- Keep `C:\Program Files` and `C:\Windows` writable only by SYSTEM and Administrators, so ordinary users cannot replace binaries.
- For shared folders, grant a dedicated group and review both share and NTFS permissions.
- Use Group Policy to enforce folder permissions centrally where needed; see [[Secure-System-Baselines]].

Example of removing inheritance and granting a narrow set:

```powershell
# WARNING: removing inheritance can break access for many users. Test first.
icacls C:\Lab\secure /inheritance:r
icacls C:\Lab\secure /grant "LAB-VM01\labuser:(RX)" "NT AUTHORITY\SYSTEM:(F)" "BUILTIN\Administrators:(F)"
```

Verify with `icacls C:\Lab\secure` and with an actual access test as the affected user.

## Security analysis and mistakes

Directory misconfigurations are a common local privilege-escalation path. A world-writable directory without a sticky bit allows deletion races; a writable directory on `PATH` allows a malicious binary to be picked up instead of the legitimate one; a writable configuration directory allows an attacker to inject settings loaded by a privileged service.

Common mistakes:

- Removing the sticky bit from `/tmp` to "tighten" it, which creates a deletion attack instead of fixing one.
- Using `chmod -R 777` on a tree to solve a single write-permission problem.
- Granting group write to home directories without checking group membership.
- Forgetting that setgid inheritance applies to directories created later, and that existing files keep their old group.
- Ignoring Windows share permissions while focusing only on NTFS.
- Not verifying with an actual access test as the intended user; theoretical permissions and effective access can differ through group membership and inheritance.

## Summary

Directory permissions control listing, traversal, and creation/deletion, so they need different treatment from file modes. Use `namei -l` to check traversal chains, `find -perm -0002` to find world-writable directories, the sticky bit on shared temporary areas, and setgid plus group ownership for collaboration. Secure home directories to the owner, and on Windows review both NTFS and share permissions. Record original state and test access as the affected user after every change.

## References

- [chmod(1) manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [find(1) manual page](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [path_resolution(7) manual page](https://man7.org/linux/man-pages/man7/path_resolution.7.html) — Linux man-pages project, current. Accessed 2026-11-23.
- [icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft Learn, current. Accessed 2026-11-23.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-23.
- [File System Permissions (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/win32/fileio/file-system-security) — Microsoft, current. Accessed 2026-11-23.
