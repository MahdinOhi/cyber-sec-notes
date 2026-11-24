---
title: Ownership
aliases:
  - File Ownership
  - chown
  - chgrp
  - UID and GID on Files
tags:
  - linux
  - filesystem
  - permissions
  - users
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Ownership

> [!info]+ Key idea
>
> Every Linux file has a user owner and a group owner stored in its inode, and these decide which permission class applies to a process. `chown` and `chgrp` change that metadata, and the effective user and group IDs of a process determine how it is matched.

## Introduction

Permissions alone do not say who a file belongs to. Ownership supplies that context. Each file has a user owner, identified by a numeric user ID, and a group owner, identified by a numeric group ID. When a process requests access, the kernel compares the process's effective user ID and group memberships with the file's owner and group to decide which set of permission bits applies, as explained in [[Filesystem-Permissions]].

Ownership matters far beyond file access. It determines who can change a file's mode, who can delete it in a shared directory, which quota it counts against, and how setuid and setgid behaviour works. A misplaced owner can make a sensitive file readable by the wrong people or make a service unable to write its own data.

This note explains how ownership is stored and assigned, how `chown` and `chgrp` work, how group membership affects access, and how to audit ownership across a system. It connects to [[Inodes]] for the storage, [[ACLs]] for finer-grained access, and [[SUID]] and [[SGID]] for the special bits that depend on owners.

## How Ownership Is Stored and Displayed

Ownership is part of the inode, described in [[Inodes]]. It is stored as numeric IDs, not as names. The kernel does not know the name "alice"; it knows user ID 1000. The mapping from IDs to names comes from the account databases such as `/etc/passwd` and `/etc/group`, discussed in [[etc-directory]] and the planned Users and Groups notes.

Inspect ownership in several ways:

```bash
ls -l sample.txt
stat -c '%u %g %U %G %n' sample.txt
id
```

`stat` with `%u` and `%g` prints numeric IDs, while `%U` and `%G` print the resolved names. If a file shows a numeric ID with no name, the account has been deleted or the ID is not defined locally, which can be a sign of leftover data from a removed user.

The `id` command shows the current process's identities and group memberships. Both the effective user ID and the supplementary groups matter when the kernel selects a permission class.

> [!note]+ Ownership versus permissions
>
> Ownership says who the file belongs to. Permissions say what the owner, group, and others may do. Both are required to determine access. A root-owned file with mode `777` is still writable by everyone, while an owner-readable file with mode `600` is readable only by root.

## How Ownership Is Assigned

When a new file is created, the kernel assigns its owner and group using rules:

- The user owner becomes the file creator's effective user ID.
- The group owner is usually the creator's primary group ID.
- If the parent directory has the setgid bit set, the new file inherits the directory's group instead. This behaviour is described in [[SGID]].
- On some systems, the default group can be influenced by directory inheritance settings or by the user's supplementary groups.

Create files to observe this:

```bash
mkdir -p ~/lab-ownership
cd ~/lab-ownership
touch file1.txt
stat -c '%U %G %n' file1.txt
```

The file should be owned by your account and primary group. Confirm your primary group with `id -gn`.

The setgid-on-directory rule is a useful way to make a shared directory enforce a common group:

```bash
sudo groupadd labgroup 2>/dev/null
sudo usermod -aG labgroup "$(whoami)"
sudo mkdir -p /srv/labshare
sudo chgrp labgroup /srv/labshare
sudo chmod 2775 /srv/labshare
newgrp labgroup
touch /srv/labshare/newfile.txt
stat -c '%U %G %a %n' /srv/labshare/newfile.txt
```

The `2775` mode includes the setgid bit, which causes new files to inherit `labgroup`. Log out and back in for new group memberships to apply everywhere; `newgrp` starts a shell with the group active for the current session. Clean up the lab group and directory afterwards.

> [!warning]+ Group membership changes need a new session
>
> Adding a user to a group with `usermod -aG` does not affect processes already running. The user must log out and in, or start a new shell with `newgrp`, for the change to take effect.

## Changing Ownership with chown

The `chown` command changes the user owner, the group owner, or both. Its basic syntax is:

```bash
chown [options] owner[:group] file...
```

Examples:

```bash
sudo chown alice file.txt
sudo chown alice:developers file.txt
sudo chown :developers file.txt
sudo chown -R alice:alice /home/alice
```

The first form changes only the user, the second changes both, the third changes only the group using a colon with an empty user part, and the fourth changes ownership recursively. An alternative syntax uses a dot instead of a colon, but the colon is safer because usernames may contain dots on some systems.

Important options include:

- `-R` applies the change recursively.
- `--reference=file` copies ownership from another file.
- `-v` prints each file processed.
- `-h` affects a symbolic link itself rather than its target, where the filesystem supports changing link ownership.

Only root can change the user owner of a file, because doing so transfers a resource between accounts. An ordinary user can change the group owner only to a group of which they are a member. Attempting otherwise produces "Operation not permitted".

Verify a change:

```bash
sudo chown alice:developers sample.txt
stat -c '%U %G %a %n' sample.txt
```

> [!warning]+ Recursive chown is powerful
>
> `chown -R` on the wrong directory can change ownership of system files and break the machine. Confirm the path with `pwd` and `ls` first, and work in a lab directory. Avoid using wildcards that could expand more broadly than expected.

## Changing Group with chgrp

The `chgrp` command changes only the group owner:

```bash
chgrp developers file.txt
chgrp -R developers /srv/project
chgrp --reference=template.txt file.txt
```

It is equivalent to `chown :developers` and is a little clearer when only the group matters. The same restrictions apply: the caller must be a member of the target group, unless root.

## Why Ownership Matters for Security

Ownership is a security control in several ways.

- Access class selection. The kernel uses ownership to choose between user, group, and other bits, as described in [[Filesystem-Permissions]]. Wrong ownership can grant or deny access unintentionally.
- Ability to change metadata. Only the owner or root can change a file's mode. An attacker who becomes the owner of a sensitive file can loosen its permissions.
- Deletion in shared directories. In a directory without the sticky bit, any user with write access can delete files there regardless of file ownership. The sticky bit, described in [[Sticky-Bit]], restores the rule that only the owner, directory owner, or root may delete.
- Quotas. Disk quotas are often assigned per user or group, so ownership determines whose quota a file consumes. See [[Disk-Usage]].
- Service accounts. Daemons run as dedicated users such as `www-data` or `mysql`. Their files must be owned by those accounts or by a group they belong to, or the service cannot write. Granting ownership to root instead is a common misconfiguration.
- Setuid and setgid. When a setuid binary runs, the effective user becomes the file's owner. If ownership is wrong, the privileges granted are wrong. See [[SUID]] and [[SGID]].

A frequent finding is a configuration or data file owned by a user who should not control it, such as a web application file writable by a developer account that the web server also uses. That combination can turn a small application flaw into remote code execution.

## Practical: Auditing Ownership

The following commands are read-only and safe.

Show ownership of a directory tree:

```bash
ls -lR /srv/labshare | head -n 40
```

Find files not owned by any known user:

```bash
sudo find /home /srv -xdev \( -nouser -o -nogroup \) -printf '%u %g %p\n' 2>/dev/null
```

Files with no valid owner or group often remain after accounts are deleted. They are not inherently dangerous, but they complicate access control and should be reviewed.

Find files owned by root in a user's home directory:

```bash
sudo find /home/alice -xdev -user root -printf '%m %u %p\n' 2>/dev/null | head -n 30
```

Some are normal, such as system-managed dotfiles, but unexpected root-owned files may indicate a misconfiguration or an attack.

Find files writable by a specific user:

```bash
sudo find /srv -xdev -user alice -perm /u=w -printf '%m %p\n' 2>/dev/null
```

Find files with a group owner that is not a system group:

```bash
sudo find /srv -xdev -group developers -printf '%m %g %p\n' 2>/dev/null | head -n 30
```

Check a service account's files:

```bash
sudo find /var/www -xdev ! -user www-data -printf '%u %g %p\n' 2>/dev/null | head -n 30
```

This reveals web content not owned by the web server user. Whether that is a problem depends on the deployment model, so interpret results in context.

> [!tip]+ Use numeric output in scripts
>
> When writing automation, prefer `%u` and `%g` numeric fields from `stat` or `find`. Numeric IDs are stable even if a name is renamed or missing, and they avoid ambiguity from duplicate names across directory services.

## Advanced Topics

### Effective IDs and setuid

A process has a real user ID, an effective user ID, a saved set-user ID, and a filesystem user ID. The effective ID is normally what the kernel uses for permission checks. When a setuid binary runs, the effective ID becomes the file owner's ID, which is how a tool such as `passwd` can write the root-owned shadow file. The `Uid` line in `/proc/<pid>/status`, described in [[proc-directory]], shows these values. See [[SUID]] for the full mechanism and risks.

### Chown and capabilities

On modern Linux, changing ownership of a file can clear certain file capabilities, because capabilities are tied to the file's identity. Tools that set capabilities should do so after setting ownership. File capabilities are an alternative to setuid, covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes on Linux-Capabilities.

### Ownership on network and non-Unix filesystems

NFS maps user IDs between client and server, so mismatched IDs can cause one user to appear as another. Filesystems such as FAT32 cannot store Unix IDs and use mount options instead, as described in [[Mounting]]. These cases require extra care when auditing ownership.

### setgid directories and collaboration

The setgid bit on a directory is the standard way to keep a shared project group-owned. Combined with a umask of `002` and default ACLs, it lets a team create files that all group members can edit. See [[SGID]], [[Umask]], and [[ACLs]].

## Common Misconceptions

- "Ownership is stored as a username." It is stored as a numeric ID and resolved to a name for display.
- "Any user can give a file to someone else." Only root can change the user owner; ordinary users can only change the group to one they belong to.
- "The owner always has full access." The owner class applies, but if its bits deny a right, the owner cannot perform that action, except that root bypasses normal checks.
- "chown changes the file's content." It changes only metadata in the inode and updates the change time.

## Ownership in Multi-User and Service Contexts

On a personal machine, ownership is often simple: the user owns their files and root owns system files. On a multi-user system or a server, the picture is richer. Services run as dedicated accounts, shared directories use group ownership, and network filesystems map identities between systems.

A web server is a useful example. Static content may be owned by a developer group with mode `640`, while the server process runs as `www-data` and is a member of that group. Uploaded content may be owned by `www-data` so the service can manage it. If the developer and the service share write access to executable content, a flaw in the application can turn into code execution, so many designs deliberately separate ownership of code from ownership of data.

```bash
stat -c '%U %G %a %n' /var/www/html/index.html 2>/dev/null
ps -eo user,comm | grep -E 'www-data|apache|nginx' | head
```

The planned Linux-Logging and service-management notes cover how daemons are configured. The ownership principle here is simple: give each component only the ownership it needs to do its job.

## Worked Example: Repairing Ownership After a Restore

Restoring files as root often changes their owner to root. The following lab workflow repairs a user's home directory.

```bash
sudo chown -R labuser:labuser /home/labuser
sudo find /home/labuser -xdev ! -user labuser -printf '%u %p\n' 2>/dev/null | head -n 20
sudo chmod u+rwX,go-rwx /home/labuser
stat -c '%a %U %G %n' /home/labuser
```

The uppercase `X` in the chmod expression applies execute only to directories and to files that already have execute permission, which avoids making ordinary documents executable. This is a safer pattern than `chmod -R 700`, which would strip execute from directories incorrectly or add it to files. Use it for home directories that should be private.

Verify with `sudo -u labuser` commands that the user can read and write expected files. If SELinux is active, restored files may also need label repair, which is handled by `restorecon` as described in the planned SELinux note.

> [!warning]+ Ownership repair can hide problems
>
> Changing ownership recursively on a directory that contains setuid files or service data can break those components. Inspect the tree first with `find` and limit the change to paths you understand.

## Orphaned Files and Identity Mapping

When an account is deleted, files it owned remain with the old numeric ID. A long listing shows a number instead of a name. These orphaned files are not automatically dangerous, but they complicate access control and audits.

```bash
sudo find / -xdev \( -nouser -o -nogroup \) -printf '%u %g %p\n' 2>/dev/null | head -n 30
```

Decide what to do with each: assign it to a current account if it is still needed, archive it, or delete it in a lab. Avoid a blanket `chown` to root, because it can grant access to data that was previously private.

On NFS, identity mapping adds another layer. The server and client must agree on user IDs, or a file owned by one person may appear owned by another. This is a security concern in networked home directories, as discussed in [[home-directory]]. Always verify numeric IDs, not just names, when diagnosing cross-system access problems.

## Summary

Every file has a user and group owner stored as numeric IDs in its inode, and these decide which permission class applies to a process. New files inherit the creator's IDs or the setgid directory's group, and `chown` and `chgrp` change this metadata subject to privilege rules. Auditing for orphaned, root-owned, or wrongly grouped files is a practical security task that connects directly to permissions, quotas, and privileged binaries.

## References

- [man page: chown(1)](https://man7.org/linux/man-pages/man1/chown.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: chgrp(1)](https://man7.org/linux/man-pages/man1/chgrp.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: find(1)](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: passwd(5)](https://man7.org/linux/man-pages/man5/passwd.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK — File and Directory Permissions Modification](https://attack.mitre.org/techniques/T1222/) — MITRE, current. Accessed 2026-11-25.
