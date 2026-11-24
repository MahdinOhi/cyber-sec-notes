---
title: Permission Commands
aliases:
  - chmod command
  - chown command
  - chgrp command
  - umask command
  - getfacl command
  - setfacl command
tags:
  - linux
  - command-reference
  - permissions
  - security
type: command-reference
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Permission Commands

> [!info]+ Key idea
>
> `chmod` changes permission bits, `chown` and `chgrp` change ownership, `umask` controls default permissions on new files, `getfacl` and `setfacl` read and write extended access control lists, and `chattr` and `lsattr` manage filesystem attributes. Together they decide who can read, write, and execute each object.

Linux uses a discretionary access control model: each file and directory has an owner, a group, and three sets of permission bits. The sets are for the owner (user), the group, and everyone else (others). Each set contains three bits: read (`r`), write (`w`), and execute (`x`). For a directory, read means list names, write means create or remove entries, and execute means search or traverse into it.

Permissions are displayed as a ten-character string. The first character is the file type: `-` for a regular file, `d` for a directory, `l` for a symbolic link. The next nine are three groups of `rwx`. For example, `-rw-r--r--` means a regular file where the owner can read and write, the group can read, and others can read. In octal notation, `r` is 4, `w` is 2, and `x` is 1, so that string is `644`.

Three special bits extend the model. The set-user-ID bit (`4000` in octal, shown as `s` in the owner execute position) makes an executable run with the file owner's privileges. The set-group-ID bit (`2000`) does the equivalent for groups and also makes new files in a directory inherit its group. The sticky bit (`1000`, shown as `t` in the others execute position) on a directory prevents users from deleting each other's files, as on `/tmp`.

```mermaid
flowchart TD
    REQ["Access request"] --> OWNER{"Is requester the owner?"}
    OWNER -->|"Yes"| U["Apply user permission bits"]
    OWNER -->|"No"| GROUP{"In the file group?"}
    GROUP -->|"Yes"| G["Apply group permission bits"]
    GROUP -->|"No"| O["Apply other permission bits"]
    U --> ACL{"ACL entry matches?"}
    G --> ACL
    O --> ACL
    ACL --> RESULT["Allow or deny"]
```

The diagram shows the evaluation order: only one of the three permission sets applies, then an access control list (ACL, an extended per-user or per-group permission list) can refine the decision.

---

## chmod

Purpose. `chmod` changes the permission bits of files and directories. It accepts either symbolic notation, which adjusts permissions relative to their current state, or octal notation, which sets them absolutely. It is used daily to make scripts executable, protect private files, and correct insecure permissions.

Syntax.

```text
chmod [OPTION]... MODE FILE...
chmod [OPTION]... OCTAL-MODE FILE...
```

Important options.

- `-R` / `--recursive`: change permissions recursively for directories and their contents.
- `-v` / `--verbose`: show each file whose mode changed.
- `-c` / `--changes`: like verbose but only when a change actually occurs.
- `-f` / `--silent` / `--quiet`: suppress most error messages.
- `--reference=RFILE` (GNU): copy the mode from RFILE instead of specifying one.
- `--preserve-root` (GNU, default): refuse recursive operations on `/`.
- `-F` / `--fully-visible` (some BSD versions): show all permission bits including hidden ones in verbose output.

Mode notation. Symbolic modes have the form `WHO OPERATION PERMISSIONS`:

- WHO: `u` for user (owner), `g` for group, `o` for others, `a` for all three.
- OPERATION: `+` adds, `-` removes, `=` sets exactly.
- PERMISSIONS: `r`, `w`, `x`, `s` for special bits, `t` for sticky.
- Octal modes are one to four digits, for example `644`, `755`, `600`, `2750`, or `1777`.

Arguments. A mode followed by one or more file paths.

Privileges. Only the owner of a file or root can change its permissions. Changing a file you do not own fails even if you have write access to it.

Expected output (illustrative). `chmod` is silent on success. With `-v`:

```text
mode of 'script.sh' changed from 0644 (rw-r--r--) to 0755 (rwxr-xr-x)
```

An error looks like:

```text
chmod: changing permissions of 'x': Operation not permitted
```

Practical examples.

```bash
chmod 600 private.txt
chmod 755 script.sh
chmod u+x script.sh
chmod go-w shared.txt
chmod -R 750 project/
chmod 2750 sharedgroup/
chmod 1777 /tmp/lab-shared
chmod --reference=good.conf new.conf
```

Use `chmod 600` for private keys and credential files, `755` for programs and directories others should traverse, and `1777` for a shared scratch directory where users must not delete each other's files.

Common errors.

- Setting a directory to `644`: users cannot traverse it because the execute bit is missing. Directories normally need `x`.
- Using `chmod -R 777`: this creates a serious security problem by granting everyone write access.
- Symbolic modes with `a+x` adding execute for everyone: use `u+x` unless all users should run the file.
- `chmod: changing permissions of 'x': Operation not permitted`: you are not the owner. Use `sudo` only when appropriate.
- Recursive chmod changing file execute bits unintentionally: `-R` applies the mode to files and directories alike. Use `find -type d -exec chmod ...` and `find -type f -exec chmod ...` for precise control.

Security implications. chmod is central to hardening. World-writable files and directories enable tampering and symlink attacks; set-user-ID binaries can elevate privileges if they are flawed or writable. Attackers use chmod to make dropped tools executable and to open files they need. Defenders audit with `find / -perm -4000` for set-user-ID files and `find / -perm -0002` for world-writable files. Recursive changes on system paths can break services that rely on specific modes. Never use chmod to work around a permission model you do not understand; find the correct group or ACL instead.

Verification. Confirm with `ls -l` and `stat -c '%a %A' file` on GNU systems, or `stat -f '%Sp %OLp' file` on BSD. After a recursive change, sample files at several depths with `find`. Test access as the intended user in a lab with `su - user -c 'cat file'`.

Related commands. `chown` and `chgrp` change ownership. `umask` controls defaults. `getfacl` and `setfacl` for extended permissions. `install` sets a mode while copying. `find -perm` audits modes. `stat` reports the current mode.

Implementation differences. POSIX specifies symbolic and octal modes and `-R`. GNU adds `-v`, `-c`, `-f`, `--reference`, and `--preserve-root`. BSD `chmod` supports `-R`, `-v`, `-f`, and `-F` but not GNU's `--reference`. BusyBox `chmod` supports symbolic and octal modes plus `-R` in typical builds. The meaning of `s` and `t` is consistent across implementations.

---

## chown

Purpose. `chown` changes the owner and optionally the group of files and directories. On Unix, ownership determines which permission set applies first and who can change permissions. Changing ownership is a privileged operation because it can transfer control of a file to another account.

Syntax.

```text
chown [OPTION]... [OWNER][:[GROUP]] FILE...
chown [OPTION]... --reference=RFILE FILE...
```

Important options.

- `-R` / `--recursive`: change ownership recursively.
- `-v` / `--verbose`: show each changed file.
- `-c` / `--changes`: show only files that actually changed.
- `-f` / `--silent`: suppress most errors.
- `--dereference`: affect the target of a symbolic link, which is the default on GNU.
- `-h` / `--no-dereference`: affect the symbolic link itself instead of its target.
- `--from=OWNER:GROUP` (GNU): change ownership only if the current owner matches, useful in scripts.
- `--reference=RFILE` (GNU): copy ownership from RFILE.
- `-L` / `-H` / `-P` (GNU): control how symbolic links encountered during recursion are handled.
- `--preserve-root` (GNU, default): refuse recursive operations on `/`.

Arguments. An owner specification and one or more paths. Forms include `user`, `user:group`, `:group` to change only the group, and `user:` to set the user's primary group.

Privileges. Only root can change the owner of a file. A non-root owner can change the group only to a group they belong to. These restrictions are enforced by the kernel.

Expected output (illustrative). `chown` is silent on success. With `-v`:

```text
changed ownership of 'data.txt' from root:root to student:student
```

Practical examples.

```bash
sudo chown student:student file.txt
sudo chown -R student:student /home/student
sudo chown :labteam shared.txt
sudo chown -h student:student symlink
sudo chown --reference=template.txt newfile.txt
```

The `-h` example changes the ownership of the symlink itself, not the file it points to. This is a rarely needed but important distinction.

Common errors.

- `chown: changing ownership of 'x': Operation not permitted`: you are not root, or you are trying to set a group you do not belong to.
- `chown: invalid user: 'student:'`: the user does not exist. Check with `getent passwd`.
- Recursively changing `/`: GNU refuses by default. Do not override this.
- Following symlinks during recursion unexpectedly: use `-P` or `-h` to avoid changing targets.
- Ownership changes not reflected in an open file descriptor: existing descriptors keep their access checks based on the inode; new opens see the new owner.

Security implications. Ownership is a security boundary. Giving a file to another user transfers the ability to change its permissions. Root-owned files that are writable by others are dangerous because a compromise of any user could modify them. Set-user-ID binaries owned by root are especially sensitive: if an attacker can change their owner or content, they gain privilege escalation. Attackers who gain root often change ownership of files to hide their activity or to grant themselves persistent access. Auditing ownership with `find / -user root -perm -0002` helps find risky combinations. Limit recursive chown to paths you have inspected.

Verification. Confirm with `ls -l` and `stat -c '%U %G %u %g' file` on GNU systems. After recursion, sample several paths. Check group membership with `id user` when setting a group.

Related commands. `chgrp` changes only the group. `chmod` changes permission bits. `getfacl` and `setfacl` for ACLs. `stat` reports ownership. `find -user` audits by owner. `install` sets owner and mode when copying.

Implementation differences. GNU `chown` supports all listed options. BSD `chown` supports `-R`, `-v`, `-f`, `-h`, `-L`, `-H`, and `-P`, but not `--from` or `--reference`. BusyBox `chown` supports `-R`, `-v`, `-f`, and `-h` in many builds. The `user:group` syntax is POSIX and portable; the `:group` and `user:` shorthand is widely supported but worth verifying.

---

## chgrp

Purpose. `chgrp` changes the group ownership of files and directories. It is equivalent to `chown :GROUP` and exists as a separate command for clarity and portability. Changing a file's group lets members of that group use the group permission bits.

Syntax.

```text
chgrp [OPTION]... GROUP FILE...
chgrp [OPTION]... --reference=RFILE FILE...
```

Important options.

- `-R` / `--recursive`: change the group recursively.
- `-v` / `--verbose`: show each changed file.
- `-c` / `--changes`: show only files that changed.
- `-f` / `--silent`: suppress most errors.
- `-h` / `--no-dereference`: affect a symbolic link itself rather than its target.
- `--dereference`: the default, affect the target of a symbolic link.
- `--reference=RFILE` (GNU): copy the group from RFILE.
- `-L` / `-H` / `-P` (GNU): control symbolic-link handling during recursion.
- `--preserve-root` (GNU, default): refuse recursive operations on `/`.

Arguments. A group name or GID, followed by one or more paths.

Privileges. The owner of a file can change its group only to a group they belong to. Root can set any group. This is less restrictive than changing the owner.

Expected output (illustrative). Silent on success. With `-v`:

```text
changed group of 'report.txt' from student to labteam
```

Practical examples.

```bash
chgrp labteam report.txt
sudo chgrp -R labteam /srv/labshare
chgrp -h labteam symlink
chgrp --reference=template.txt newfile.txt
```

Common errors.

- `chgrp: changing group of 'x': Operation not permitted`: you are not the owner, or you are not a member of the target group. Use `groups` to check.
- `chgrp: invalid group: 'x'`: the group does not exist locally. Check with `getent group`.
- Group change not visible to a running process: group membership is captured at login; use `newgrp` or a new session.
- Recursive changes following symlinks unintentionally: control with `-P` or `-h`.

Security implications. Group ownership is the basis of shared access. Assigning a file to a broad group such as `users` can expose it to every account on the host. In setgid directories, new files inherit the directory's group, which is the recommended way to manage collaborative directories without repeated chgrp commands. Attackers change group ownership to gain access to files through group permissions, so monitor changes on sensitive data.

Verification. Confirm with `ls -l` and `stat -c '%G %g' file`. Check group membership with `id` or `groups`. After recursion, sample files at several depths.

Related commands. `chown` for owner and group. `chmod` for bits. `groupadd` and `gpasswd` for groups. `newgrp` for switching primary group. `find -group` for auditing.

Implementation differences. POSIX specifies `chgrp` with `-R`. GNU adds `-v`, `-c`, `-f`, `-h`, `--reference`, and link-handling flags. BSD `chgrp` supports `-R`, `-v`, `-f`, `-h`, `-H`, `-L`, and `-P`. BusyBox `chgrp` supports `-R`, `-v`, and `-f` in many builds. All implementations accept a group name or numeric GID.

---

## umask

Purpose. `umask` sets or displays the file mode creation mask. The kernel applies the mask when a new file or directory is created, clearing permission bits from the requested mode. It is the reason a newly created file usually has mode `644` and a directory `755` rather than `666` and `777`.

Syntax.

```text
umask [-S] [MASK]
```

It is usually a shell builtin, so it affects the current shell and its child processes. A separate `/usr/bin/umask` also exists.

Important options and behaviour.

- No arguments: print the current mask in octal, for example `0022`.
- `MASK` as an octal value: set the mask, for example `umask 077`.
- `-S` / `--symbolic`: display or accept the mask in symbolic form such as `u=rwx,g=rx,o=rx`.
- The mask is applied by bitwise AND with the complement: a requested mode of `666` with a mask of `022` results in `644`. A requested mode of `777` becomes `755`.
- Directories need execute bits for traversal, so the system requests `777` for directories and `666` for files, then applies the mask.

Arguments. An optional octal or symbolic mask.

Privileges. Any user can set their own shell's umask. Changing the system-wide default requires editing configuration such as `/etc/profile`, `/etc/bash.bashrc`, or PAM settings, which needs root.

Expected output (illustrative). Running `umask` with no arguments prints:

```text
0022
```

The symbolic form `umask -S` prints:

```text
u=rwx,g=rx,o=rx
```

Practical examples.

```bash
umask
umask 077
umask -S
umask 022
(umask 077; touch private.txt)
```

The subshell example sets a restrictive mask for a single command without changing the parent shell, which is a clean way to create a private file.

Common errors.

- Expecting umask to change existing files: it only affects newly created ones. Use `chmod` for existing files.
- Confusing the mask with a mode: `umask 022` removes write permission for group and others; it does not set mode 022.
- Setting `umask 000`: new files become world-writable, a serious security problem.
- A umask set in one shell not applying to another: each shell has its own mask. Configure login files for persistence.
- Services started by systemd using a different umask: set `UMask=` in the unit file where needed.

Security implications. umask is a quiet but important security control. A default of `022` gives group and others read access to new files, which is fine for many files but wrong for credentials and private keys. A umask of `077` creates files readable only by the owner, which is appropriate for sensitive data. Attackers sometimes set a permissive umask so that files they create remain accessible to other accounts they control. Defensively, use a restrictive umask for work with secrets and check the result with `stat`.

Verification. Create a test file and directory, then inspect with `ls -l` and `stat`. Run `umask` to confirm the current value. Check the effective default in a new login shell with `umask` after sourcing profile files.

Related commands. `chmod` for changing existing modes. `install -m` for creating a file with an exact mode. `stat` for verifying. Shell startup files and `/etc/login.defs` for system defaults. `systemd.exec(5)` for service UMask settings.

Implementation differences. POSIX specifies `umask` as a shell builtin with octal and `-S` symbolic forms. GNU coreutils also provides an external `umask`. BSD shells behave similarly. BusyBox ash includes umask. The symbolic output format is consistent across mainstream shells.

---

## getfacl and setfacl

Purpose. ACLs (access control lists) extend the basic owner/group/others model with named entries for specific users and groups. `getfacl` displays ACLs, and `setfacl` sets them. They are available on filesystems that support extended attributes, such as ext4, XFS, and btrfs, when mounted with ACL support.

Syntax.

```text
getfacl [OPTION]... FILE...
setfacl [OPTION]... ACL FILE...
```

Important options for getfacl.

- `-a` / `--access`: show only the access ACL, not the default ACL.
- `-d` / `--default`: show only the default ACL.
- `-c` / `--omit-header`: omit the comment header with the file name.
- `-R` / `--recursive`: list ACLs recursively.
- `-p` / `--absolute-names`: do not strip leading slashes from paths.
- `--tabular`: output in a tabular form.

Important options for setfacl.

- `-m ACL` / `--modify=ACL`: add or modify ACL entries.
- `-x ACL` / `--remove=ACL`: remove specified ACL entries.
- `-b` / `--remove-all`: remove all extended ACL entries, keeping the base ones.
- `-k` / `--remove-default`: remove the default ACL.
- `-d` / `--default`: apply operations to the default ACL, which new files in a directory inherit.
- `-R` / `--recursive`: apply recursively.
- `-n` / `--no-mask`: do not recalculate the effective rights mask.
- `--mask`: recalculate the effective rights mask, which is the default behaviour.
- `--set=ACL`: replace the entire ACL.
- `--reference=FILE`: copy the ACL from another file.

ACL entry format. Entries look like `u:username:perms`, `g:groupname:perms`, `o::perms`, and `m::perms` for the effective rights mask. Permissions are letters such as `rwx` or octal digits. A default entry is prefixed with `d:`, for example `d:u:alice:rwx`.

Arguments. A file or directory path, plus ACL operations for setfacl.

Privileges. The file owner or root can change the ACL. Reading ACLs is generally allowed.

Expected output (illustrative). A `getfacl` listing looks like:

```text
# file: shared
# owner: student
# group: labteam
user::rwx
user:alice:rw-
group::r--
group:analysts:r-x
mask::rwx
other::---
default:user::rwx
default:group::r-x
default:other::---
```

The mask limits the maximum permissions granted to named users and groups. Entries beyond the base three appear with a plus sign in `ls -l`, for example `drwxrwx---+`.

Practical examples.

```bash
getfacl shared/
setfacl -m u:alice:rw shared.txt
setfacl -m g:analysts:rx shared.txt
setfacl -x u:alice shared.txt
setfacl -m d:g:analysts:rwx shared/
setfacl -b shared.txt
setfacl --set=u::rwx,g::r-x,o::--- shared.txt
```

The default ACL example makes new files in a directory inherit the group's permissions, which is a cleaner solution than repeated chmod commands in collaborative directories.

Common errors.

- `setfacl: Operation not supported`: the filesystem does not support ACLs or was mounted without the option. Remount with `acl` where supported.
- Forgetting the mask: a named user may appear to have permissions but be limited by the mask. Check with `getfacl` and use `--mask`.
- `setfacl: 'file': Permission denied`: you are neither the owner nor root.
- ACLs lost when copying: use `cp -a` or `rsync -A` to preserve them.
- Confusing default and access ACLs: default entries affect future children; access entries affect the object itself.

Security implications. ACLs provide fine-grained sharing but add complexity. A named-user entry can grant access without changing group membership, which is useful but easy to overlook during audits; always check with `getfacl`, because `ls -l` only shows a plus sign. The effective rights mask can silently reduce permissions, leading to surprising denials or unintended access. Attackers with access to a privileged account may add ACL entries to maintain access to sensitive files without changing ownership. Remove stale ACLs with `-b` during cleanup, and include ACLs in configuration backups.

Verification. Confirm with `getfacl` after every change. Use `ls -l` to spot the leading plus sign on the mode string. Test access as the named user in a lab with `su - user -c 'cat file'`. Check filesystem support with `mount | grep acl` or `tune2fs -l`.

Related commands. `chmod`, `chown`, `chgrp`, `stat`, `ls -l`, `cp -a`, `rsync -A`, `getfattr` and `setfattr` for other extended attributes.

Implementation differences. `getfacl` and `setfacl` come from the `acl` package on GNU/Linux and follow POSIX ACL semantics, which are also available on FreeBSD and macOS with some differences in default-ACL handling. BusyBox does not include them. Filesystem support varies: ext4, XFS, btrfs, and ZFS support ACLs, while older filesystems may not. NFS behaviour depends on server and client configuration.

---

## chattr and lsattr

Purpose. `chattr` changes filesystem attributes on ext2, ext3, ext4, and some other filesystems; `lsattr` lists them. Attributes are different from permissions: they are filesystem-level flags such as immutable (cannot be modified or deleted) and append-only (data can only be added). They are a stronger protection than chmod because even root must remove the flag before changing the file.

Syntax.

```text
chattr [OPTION]... [-+=] [ATTRIBUTES] FILE...
lsattr [OPTION]... [FILE]...
```

Important options and attributes for chattr.

- `-R`: change attributes recursively.
- `-V`: be verbose.
- `-f`: suppress most errors.
- `+i`: set the immutable attribute. The file cannot be changed, renamed, or deleted.
- `-i`: remove the immutable attribute.
- `+a`: set the append-only attribute. Data can only be appended.
- `-a`: remove append-only.
- `+A`: disable atime updates, which can reduce write activity.
- `+s` and `+S`: secure deletion and synchronous updates where supported; availability depends on filesystem and kernel.
- `+d`: exclude from dump backups.

Important options for lsattr.

- `-a`: list all files, including hidden ones.
- `-d`: list directories themselves rather than their contents.
- `-R`: list recursively.
- `-v`: show the file's version or generation number.

Arguments. One or more file paths, and for chattr an attribute operation.

Privileges. Changing the immutable or append-only attributes requires root or the `CAP_LINUX_IMMUTABLE` capability. Listing attributes needs no special privileges.

Expected output (illustrative). An `lsattr` listing shows a string of attribute letters followed by the path:

```text
----i---------e------- /etc/lab/protected.conf
```

The `i` in the fourth position indicates immutable. The `e` flag means the file uses extents, which is normal on ext4 and cannot be changed.

Practical examples.

```bash
sudo chattr +i /etc/lab/protected.conf
lsattr /etc/lab/protected.conf
sudo chattr -i /etc/lab/protected.conf
sudo chattr +a /var/log/lab.log
lsattr -R /etc/lab
```

The immutable attribute is useful in labs for demonstrating how hardening can protect critical files, but remember to remove it before editing or deleting the file.

Common errors.

- `chattr: Operation not permitted while setting flags`: you need root or the required capability, or the filesystem does not support the attribute.
- Cannot delete an immutable file even as root: remove the attribute first with `chattr -i`.
- `lsattr` output appearing empty: the file may be on a filesystem that does not support attributes, or you listed a directory without `-d`.
- Surprise when copying an immutable file: attributes are not preserved by ordinary `cp`; use `cp -a` where supported.

Security implications. Immutable and append-only attributes are valuable hardening controls. Setting `+i` on sensitive configuration or binaries prevents accidental or malicious modification, and `+a` on log files helps preserve evidence by preventing deletion or rewriting. Attackers who gain root may remove these attributes, so they are a hurdle rather than an absolute defence. Detection can include monitoring for `chattr` invocations. Be careful: setting immutable on system files can break updates and package management, so use it selectively in labs and document where it was applied.

Verification. Confirm with `lsattr file` after each change. Test that the file cannot be modified in a lab, then remove the attribute and confirm modification works. Check filesystem type with `lsblk -f` or `df -T` before relying on attributes.

Related commands. `ls -l` and `stat` for permissions and metadata. `chmod` for permission bits. `getfacl` for ACLs. `mount` for filesystem options. `lsblk -f` for filesystem types.

Implementation differences. `chattr` and `lsattr` are Linux-specific, provided by the `e2fsprogs` package, and work mainly on ext2/3/4; XFS supports a subset such as immutable. BSD systems have different flags manipulated with `chflags` and `ls -lO`. BusyBox includes `chattr` and `lsattr` applets in some builds with a limited attribute set. Always confirm filesystem support before depending on these flags.

---

## Cross-cutting notes for this group

Read the effective result, not just the command. After a permission change, inspect with `ls -l`, `stat`, and `getfacl`. For ACLs, the mask can reduce a named user's effective rights. For directories, verify both read and execute bits.

Least privilege. Grant the minimum access needed: `600` for private keys and credentials, `750` for group-shared project directories, `1777` only for controlled scratch areas. Avoid `777` and avoid adding users to privileged groups without review.

SUID, SGID, and sticky bits. Audit set-user-ID files with `find / -perm -4000 -type f -print` in labs. Understand that these bits change effective identity and are a frequent privilege-escalation target. The sticky bit on `/tmp` is protective, not permissive in the same sense.

Authorized-lab framing. Apply permission changes on lab files and test accounts you control. Snapshot a VM before recursive changes to system paths. Never weaken permissions on systems outside your authorized scope, and never use these commands to bypass access controls on evidence.

## Related commands

- [[Identity-id-whoami-who-w-groups]] for the users and groups involved in permission checks.
- [[User-Management-Commands]] for creating accounts and assigning group membership.
- [[File-Creation-touch-mkdir-cp-mv-rm-ln]] for how creation sets initial modes and how copying can preserve them.
- [[Find-Locate-File-Stat]] for auditing permissions across a tree.

## References

- [GNU Coreutils Manual: chmod invocation](https://www.gnu.org/software/coreutils/manual/html_node/chmod-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: chown invocation](https://www.gnu.org/software/coreutils/manual/html_node/chown-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [GNU Coreutils Manual: umask invocation](https://www.gnu.org/software/coreutils/manual/html_node/umask-invocation.html) — Free Software Foundation, current. Accessed 2026-11-25.
- [POSIX specification: chmod](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/chmod.html) — The Open Group, Issue 7. Accessed 2026-11-25.
- [Linux man-pages: acl(5)](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux man-pages: chattr(1)](https://man7.org/linux/man-pages/man1/chattr.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Linux man-pages: inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [NIST SP 800-53, Access Control family](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST, current. Accessed 2026-11-25.
