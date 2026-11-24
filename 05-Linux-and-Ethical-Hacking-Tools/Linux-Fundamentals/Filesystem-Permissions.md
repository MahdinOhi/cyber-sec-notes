---
title: Filesystem Permissions
aliases:
  - Linux Permissions
  - chmod
  - Permission Bits
  - rwx
tags:
  - linux
  - filesystem
  - permissions
  - security
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Filesystem Permissions

> [!info]+ Key idea
>
> Linux permissions decide who can read, write, or execute a file, using three classes of user and three rights plus three special bits. The familiar `rwxr-xr-x` string is a compact encoding of that model, and `chmod`, `stat`, and `find -perm` are the tools for reading and changing it.

## Introduction

Permissions are the first line of defence on a Linux system. Every file and directory carries a mode that describes what its owner, its group, and everyone else may do. When a process tries to access a file, the kernel checks the process's identity against that mode and allows or denies the operation. Understanding this model is essential before you can understand [[Ownership]], [[ACLs]], [[SUID]], or [[Filesystem-Security]].

The model is simple at its core but has subtleties that cause real mistakes. Directories use the same three letters as files with different meanings: execute on a directory means the ability to traverse it, not to run it. The effective identity of a process may differ from its real identity when a setuid binary runs, which is examined in [[SUID]]. And special bits such as setuid, setgid, and sticky modify the basic rules, as covered in [[Special-Permissions]].

This note explains the permission model in detail, how to read `ls -l` output, how `chmod` works in both symbolic and octal form, how directory permissions differ from file permissions, and how to audit a system with `stat` and `find -perm`. All examples assume Ubuntu 24.04 or Kali 2025.x and use a lab directory.

## The Three Classes and Three Rights

Every filesystem object has three classes of user:

- User, meaning the owner of the file.
- Group, meaning members of the file's owning group.
- Other, meaning everyone else.

Each class has three possible rights:

- Read, written `r`, value 4.
- Write, written `w`, value 2.
- Execute, written `x`, value 1.

A mode such as `rwxr-xr-x` means the owner can read, write, and execute; the group can read and execute; and others can read and execute. In octal form this is `755`, because `rwx` is 4+2+1 = 7 and `r-x` is 4+0+1 = 5.

The numeric values are powers of two, so permission sets are sums: read alone is 4, write alone is 2, execute alone is 1, read and write is 6, read and execute is 5, and all three is 7. This is why `chmod 644` produces a typical readable file and `chmod 755` produces a typical executable.

> [!note]+ Where the mode lives
>
> The mode is stored in the inode, described in [[Inodes]]. A symlink's own mode is mostly ignored because access is determined by the target. Two hard links share a mode because they share an inode, as explained in [[Hard-Links]].

## Reading ls -l Output

Create a lab directory and inspect it:

```bash
mkdir -p ~/lab-perms
cd ~/lab-perms
touch sample.txt
mkdir subdir
ls -la
```

A typical line looks like:

```text
-rw-r--r-- 1 alice alice 0 Nov 25 10:30 sample.txt
```

Reading it field by field:

- The first character is the file type: `-` for regular file, `d` for directory, `l` for symbolic link, `c` for character device, `b` for block device, `p` for FIFO, and `s` for socket.
- The next nine characters are the permissions in three groups of three: user, group, and other.
- The number after the mode is the hard link count.
- The next two fields are the owner and the owning group.
- Then come the size in bytes, the modification time, and the name.

Special characters can appear in the permission string. An `s` or `S` in the user or group execute position indicates setuid or setgid; a `t` or `T` in the other execute position indicates the sticky bit. A plus sign at the end indicates an access control list, as described in [[ACLs]]. A dot at the end on SELinux systems indicates a security context. These are examined in [[Special-Permissions]], [[Sticky-Bit]], and [[ACLs]].

Confirm with `stat`, which prints the mode in both octal and symbolic form:

```bash
stat sample.txt
stat -c '%A %a %U %G %n' sample.txt
```

The `%A` placeholder prints the symbolic mode such as `-rw-r--r--`, and `%a` prints the octal mode such as `644`.

## What the Rights Actually Do

For a regular file:

- Read allows reading its contents.
- Write allows changing its contents.
- Execute allows running it as a program or script.

For a directory, the same letters mean something different:

- Read allows listing the names in the directory, for example with `ls`.
- Write allows adding, removing, and renaming entries in the directory.
- Execute allows traversing the directory to reach its children, for example with `cd` or by opening a file inside it.

The directory meanings are the source of many surprises. A user with write permission on a directory but no execute permission cannot create a file there effectively, because creation requires traversal. A user with execute but no read can access a file inside if they know its exact name, but cannot list the directory to discover it. This is a useful privacy technique: a directory with mode `711` lets others traverse to known files but not list names.

> [!important]+ Deleting a file depends on the directory, not the file
>
> To remove a file, a user needs write and execute permission on the containing directory, not write permission on the file itself. This is why a read-only file can still be deleted if its directory is writable. The sticky bit changes this rule in shared directories, as explained in [[Sticky-Bit]].

## Changing Permissions with chmod

The `chmod` command changes a file's mode. It supports two syntaxes.

### Symbolic form

The symbolic form uses letters for the class, an operator, and letters for the right:

```bash
chmod u+x script.sh
chmod g-w sample.txt
chmod o=r sample.txt
chmod a+x script.sh
chmod u=rwx,g=rx,o=rx script.sh
```

The class letters are `u` for user, `g` for group, `o` for other, and `a` for all. The operators are `+` to add, `-` to remove, and `=` to set exactly. This form is good for changing one right without disturbing others.

### Octal form

The octal form sets the whole mode at once:

```bash
chmod 600 secret.txt
chmod 644 sample.txt
chmod 755 script.sh
chmod 700 ~/private-dir
```

Common modes include `600` for a private file, `644` for a readable file, `700` for a private directory, `755` for a public directory or executable, and `640` for a file readable only by its owner and group.

Important options include:

- `-R` applies the change recursively to a directory tree.
- `--reference=file` copies the mode from another file.
- `-v` prints each file changed.

Recursive changes deserve caution. `chmod -R 777 /path` is a common but dangerous way to fix access problems, because it gives everyone write access to everything. Prefer the narrowest change that solves the problem.

Verify the effect:

```bash
chmod 640 sample.txt
stat -c '%A %a %n' sample.txt
ls -l sample.txt
```

### Permissions and umask

New files do not start with a mode chosen by the application alone. The requested mode is filtered by the user's umask, described in [[Umask]]. A request of `666` with a umask of `022` becomes `644`; a request of `777` becomes `755`. This is why newly created files are not executable by default.

## Effective Identity and Permission Checks

When a process requests access, the kernel follows a defined order:

1. If the process's effective user ID matches the file's owner, the user class applies.
2. Otherwise, if the process's effective group ID or a supplementary group matches the file's group, the group class applies.
3. Otherwise, the other class applies.

Only one class is used. If the owner has no write permission but the group does, the owner still cannot write, because the kernel does not combine classes. This is a frequent misunderstanding.

The effective user ID may differ from the real user ID when a setuid program runs, which is covered in [[SUID]]. Group membership is described in [[Ownership]] and the planned Groups note.

Check your identity:

```bash
id
```

The output shows the real user ID, effective user ID, real and effective group IDs, and supplementary groups. All of these influence permission decisions.

## Practical: Auditing Permissions with find

The `find` command can search by permission bits, which makes it a powerful audit tool. The `-perm` test has two important forms.

- `-perm mode` matches files whose mode is exactly `mode`.
- `-perm -mode` matches files that have all the bits in `mode` set.
- `-perm /mode` matches files that have any of the bits in `mode` set.

Find files that are writable by everyone:

```bash
find /home -xdev -type f -perm -o=w -printf '%m %u %p\n' 2>/dev/null
```

Find world-writable directories without the sticky bit, which is a common hardening check:

```bash
sudo find / -xdev -type d -perm -o=w ! -perm -o=t -printf '%m %p\n' 2>/dev/null | head -n 30
```

The `-xdev` option keeps the search on one filesystem, avoiding virtual filesystems and other mounts. Excluding the sticky bit highlights directories such as `/tmp` if their protection is missing. See [[Sticky-Bit]].

Find setuid and setgid files:

```bash
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null | head -n 30
```

This is the primary SUID and SGID audit command, discussed in [[SUID]] and [[SGID]].

Find files with no read restriction:

```bash
find /home -xdev -type f -perm /004 -printf '%m %p\n' 2>/dev/null | head -n 20
```

The `/004` test matches any file with the other-read bit set. This is a broad inventory, not necessarily a finding, because many files are meant to be readable.

> [!warning]+ Audit scope
>
> Audits can be noisy and may cross sensitive directories. Run them in a lab or on a system you are authorised to assess, use `-xdev` to control scope, and redirect expected errors to `/dev/null`. Never modify what you find without understanding its purpose.

## Security Analysis

The permission model supports several security goals, and misconfigurations map to common findings.

- World-writable files. A file writable by everyone can be modified by any user. If a privileged process later reads or executes it, the user may influence that process.
- World-writable directories without the sticky bit. Any user can delete or rename other users' files there, enabling symlink and replacement attacks. See [[Sticky-Bit]] and [[tmp-directory]].
- Overly broad executable permissions. A script writable by a group that includes unprivileged users can be turned into a privilege escalation path if it is executed by root.
- Incorrect directory permissions. A home directory with mode `777` exposes filenames and allows other users to plant files. See [[home-directory]].
- Access control list surprises. ACLs can grant access beyond the nine permission bits. The plus sign in `ls -l` is the clue, and `getfacl` reveals the details. See [[ACLs]].
- Special bits. Setuid and setgid binaries run with elevated privileges and are a major audit target. See [[SUID]] and [[SGID]].

Detection engineering includes regular scans for world-writable paths and unexpected special-bit files, file-integrity monitoring of sensitive modes, and alerting on `chmod` calls that widen access. Remediation starts with the least privilege needed, then verification with `stat` and `find -perm`.

## Advanced Topics

### Default ACLs and mode interaction

When a filesystem has a default ACL on a directory, new files inherit entries from it, and the mode displayed by `ls -l` may be influenced by the ACL mask. A file can appear to have mode `664` while an ACL grants additional access to a named user. Always check with `getfacl` when permissions seem inconsistent. See [[ACLs]].

### Permission changes and change time

Changing a mode updates the inode's change time but not its modification time, as described in [[Inodes]]. This distinction helps forensic analysts determine whether a file's content or its metadata was altered.

### Mandatory access control

Discretionary permissions can be overridden by mandatory access control systems such as SELinux and AppArmor, which are covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`. Even if a file is mode `777`, a SELinux policy can deny access. Conversely, a correctly configured process may be denied access that the Unix mode would allow. When troubleshooting, check both layers.

### Permission bits on different filesystems

Filesystems that lack Unix ownership and modes, such as FAT32, cannot store these bits. The kernel synthesises them from mount options such as `uid`, `gid`, `umask`, `fmask`, and `dmask`, as described in [[Mounting]] and [[Filesystem-Types]]. This is why a file copied to a USB stick may appear with different permissions after copying back.

## Common Misconceptions

- "Write permission on a file lets you delete it." Deletion depends on the directory's permissions.
- "The kernel combines user and group permissions." It uses only the single best-matching class.
- "`chmod 777` is a quick fix." It removes almost all protection and is rarely appropriate.
- "A file with no execute bit cannot be read." Read and execute are independent; you can read a non-executable text file.
- "Permissions apply equally on every filesystem." FAT32 and network filesystems may behave differently.

## A Full Worked Permission Scenario

Consider a shared project directory that must let three users collaborate while keeping other users out. The following lab setup combines ownership, group membership, setgid, and umask.

```bash
sudo groupadd project 2>/dev/null
sudo useradd -m -G project alice 2>/dev/null
sudo useradd -m -G project bob 2>/dev/null
sudo useradd -m -G project carol 2>/dev/null
sudo mkdir -p /srv/project
sudo chgrp project /srv/project
sudo chmod 2770 /srv/project
sudo -u alice bash -c 'umask 007; echo data > /srv/project/alice.txt'
sudo -u bob bash -c 'umask 007; echo more >> /srv/project/alice.txt'
stat -c '%a %A %U %G %n' /srv/project /srv/project/alice.txt
```

The directory mode `2770` means the owner and group have full access, others have none, and the setgid bit makes new files inherit the group. The umask of `007` removes write permission for others from newly created files while leaving group write intact. Bob can append to Alice's file because he is in the group and the file's group write bit is set.

Now add a named user who is not in the group, using an ACL:

```bash
sudo setfacl -m u:contractor:r-x /srv/project
getfacl /srv/project
ls -ld /srv/project
```

The plus sign in the listing signals the ACL. Note that the contractor can traverse and list the directory but, without write in the ACL or group, cannot create files. Verify with `sudo -u contractor ls /srv/project` in the lab.

Finish by demonstrating deletion rules. In a directory without the sticky bit, any member with write access can delete another member's file. Add the sticky bit with `chmod o+t` or a suitable octal mode and repeat the deletion as a non-owner; it should fail. See [[Sticky-Bit]] for the exact rule.

Clean up the lab accounts and directory when finished:

```bash
sudo userdel -r alice; sudo userdel -r bob; sudo userdel -r carol; sudo userdel -r contractor
sudo groupdel project
sudo rm -rf /srv/project
```

Use a disposable virtual machine and confirm paths before cleanup.

## Permission Decision Table

When access is denied or unexpectedly allowed, walk through this table rather than guessing.

| Question | Command | What it shows |
|---|---|---|
| What is the mode and owner? | `stat -c '%A %a %U %G %n' path` | Basic mode and ownership |
| Is an ACL present? | `getfacl -p path` | Named entries and mask |
| What filesystem governs it? | `findmnt -T path` | Mount options such as `noexec` |
| Which identity does the process use? | `id` and `/proc/<pid>/status` | Effective and real IDs |
| Is a mandatory policy active? | `getenforce` or `aa-status` | SELinux or AppArmor denials |
| Are attributes blocking changes? | `lsattr path` | Immutable or append-only flags |
| Is the path a link? | `readlink -f path` | True target of resolution |

The order matters. A file can have correct Unix permissions and still be inaccessible because of a mount option, an ACL mask, or a security label. This layered view is expanded in [[Filesystem-Security]].

## Common Permission Mistakes

The first mistake is using `chmod -R 777` to fix an access problem. It grants write access to every user, including to executable files, and creates a serious security issue. The right approach is to identify which class needs which right and change only that bit.

The second mistake is confusing file and directory permissions. A user needs execute on every parent directory to reach a file, and needs write plus execute on a directory to delete an entry there. Reading a file requires read on the file, not on the directory. List permissions are a separate right from traversal.

The third mistake is ignoring the umask when creating files from a script. A privileged script with umask `022` creates world-readable files. Set `umask 077` in scripts that handle secrets, as described in [[Umask]].

The fourth mistake is assuming the displayed mode tells the whole story. A plus sign means an ACL exists, a dot on SELinux systems means a security context is present, and mount options can override expectations. Use the decision table above.

## Auditing at Scale

On a large system, manual inspection is impractical. Build a small report that collects the most useful findings:

```bash
sudo find / -xdev -type d -perm -o=w ! -perm -o=t -printf 'WW_DIR %m %p\n' 2>/dev/null | head -n 50
sudo find / -xdev -type f -perm -o=w -printf 'WW_FILE %m %p\n' 2>/dev/null | head -n 50
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf 'SPECIAL %m %u %g %p\n' 2>/dev/null | head -n 50
```

Each line is tagged so that output from several checks can be combined and sorted. Run per filesystem with `-xdev`, store the output securely, and compare with a previous baseline. A new entry is more interesting than an old one that has been reviewed and accepted.

Interpret findings in context. Some world-writable files are intentional parts of applications. The question is whether they are expected, whether their directories are sticky, and whether a privileged process trusts them. That judgement is the core of permission auditing.

## Permissions in the VFS Permission Check

When a process requests an operation, the kernel's VFS performs a defined sequence. It resolves the path to a dentry and inode, as described in [[Inodes]], then evaluates the mode. For simpleUnix permissions, the kernel chooses one class using the effective user ID, effective group ID, and supplementary groups, and checks the relevant bits.

It is important to understand that the classes are not combined. If the owner has no write bit but the group does, an owner who is also in the group still cannot write, because the owner class matched first. This surprises people who expect the union of all applicable rights. Group membership is therefore not a way to give the owner extra permission; it is a way to give other users the same permission.

```bash
id
stat -c '%A %U %G %n' sample.txt
```

If an ACL exists, it is evaluated instead of the simple class logic, with the mask limiting named entries as described in [[ACLs]]. If SELinux or AppArmor is active, a separate policy check follows. If the filesystem is mounted read-only, the operation fails regardless of the mode. Finally, immutable and append-only flags can block modification even for root, as described in [[File-Attributes]].

Seeing this sequence explains why a single `chmod` does not always fix access. Use the layered checklist in [[Filesystem-Security]] to locate the layer that actually denied the request.

## Special Cases: Directories, Links, and Devices

Directories use the same bits with different meanings, as explained earlier. A useful mental model is that read lists names, write changes names, and execute reaches objects. A directory with mode `700` is private even if files inside are world-readable, because other users cannot traverse it. A directory with mode `711` allows others to reach a file whose exact name they know but not to discover names.

Symbolic links do not have meaningful permissions of their own. Access is decided by the target after resolution, so `chmod` on a symlink usually changes the target or fails, depending on the tool. Use `readlink -f` to find what you are actually changing, as described in [[Symbolic-Links]].

Device nodes use permission bits to decide which users may open the device, but the operation itself is handled by a driver, as described in [[dev-directory]]. A user with write access to a disk device can destroy data on it, so device modes are a serious security control.

## Worked Example: Least Privilege for a Log Directory

Suppose an application writes logs to `/var/log/myapp` and an analyst needs to read them, while other users should not. A least-privilege setup might be:

```bash
sudo useradd -r -s /usr/sbin/nologin myapp 2>/dev/null
sudo groupadd analysts 2>/dev/null
sudo mkdir -p /var/log/myapp
sudo chown myapp:analysts /var/log/myapp
sudo chmod 2750 /var/log/myapp
stat -c '%a %A %U %G %n' /var/log/myapp
```

The owner `myapp` can write, the `analysts` group can read and traverse, and others have no access. The setgid bit ensures that any subdirectory created by the application inherits the analysts group, which keeps future logs readable by the team. If more fine-grained access is needed, an ACL can add a named user without widening the group.

This pattern appears throughout a hardened system: each component owns what it writes, reads what it needs, and has no rights to everything else. It is the practical meaning of least privilege on a filesystem.

## Summary

Linux permissions encode three rights for three classes of user in a mode stored in the inode. `ls -l` shows that mode as a ten-character string, `stat` shows it in symbolic and octal form, and `chmod` changes it either symbolically or with octal values. Directory execute means traversal, and deletion depends on the directory rather than the file. Auditing with `find -perm` and understanding special bits, ACLs, and umask complete the practical picture.

## References

- [man page: chmod(1)](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: inode(7)](https://man7.org/linux/man-pages/man7/inode.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: find(1)](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: stat(1)](https://man7.org/linux/man-pages/man1/stat.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [POSIX — chmod](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/chmod.html) — The Open Group, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — VFS](https://docs.kernel.org/filesystems/vfs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [MITRE ATT&CK — File and Directory Permissions Modification](https://attack.mitre.org/techniques/T1222/) — MITRE, current. Accessed 2026-11-25.
