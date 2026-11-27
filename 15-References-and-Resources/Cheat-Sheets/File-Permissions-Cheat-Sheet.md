---
title: File Permissions Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: beginner
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - linux
  - permissions
  - access-control
url: https://man7.org/linux/man-pages/man1/chmod.1.html
related_modules:
  - 02-System-Security/
  - 05-Linux-and-Ethical-Hacking-Tools/
  - 06-Operating-System-Security/
  - 15-References-and-Resources/
---

# File Permissions Cheat Sheet

> [!info]+ Key idea
>
> Linux file permissions control who can read, write, or execute a file. Each file has three permission sets: owner, group, and others, plus three special bits that change default behaviour.

## 1. Topic and Purpose

Every filesystem object has an owner and a group. The mode of the object is stored as a set of bits. The first three permission bits describe what the owner may do. The next three describe the group. The final three describe all other users. Read permission allows viewing contents. Write permission allows modification. Execute permission allows running a file as a program, or entering a directory.

Permissions are a core defence. A world-writable configuration file can be changed by any local user. A private key that is readable by others is ignored by OpenSSH. A directory without execute permission cannot be traversed even if its files are readable. Understanding the mode string in `ls -l` is therefore a daily security skill.

This cheat sheet explains the mode string, octal and symbolic notation, ownership commands, special bits, default permissions through umask, and access control lists (ACLs). It complements [[User-and-Group-Cheat-Sheet]] and [[Linux-Commands-Cheat-Sheet]].

> [!note]+ Scope
>
> This sheet covers traditional Unix discretionary access control on local filesystems. Other mechanisms such as SELinux, AppArmor, and mandatory access control are separate topics in `06-Operating-System-Security/`.

## 2. Prerequisites

- A Linux lab host with a normal user account.
- Basic shell navigation from [[Linux-Commands-Cheat-Sheet]].
- Understanding of users and groups from [[User-and-Group-Cheat-Sheet]].
- A scratch directory for experiments. Do not change permissions on system files.

## 3. Command Summary

| Command | Purpose | Basic syntax |
|---|---|---|
| `ls -l` | Show mode, owner, and group | `ls -l file.txt` |
| `chmod` | Change the mode | `chmod 640 file.txt` |
| `chmod` symbolic | Add or remove a permission | `chmod g+w file.txt` |
| `chown` | Change owner and group | `chown labuser:labgroup file.txt` |
| `chgrp` | Change group only | `chgrp labgroup file.txt` |
| `umask` | Show or set default mode mask | `umask 027` |
| `stat` | Show detailed file attributes | `stat file.txt` |
| `getfacl` | Show access control list | `getfacl file.txt` |
| `setfacl` | Set access control list entries | `setfacl -m u:labuser:r file.txt` |
| `find -perm` | Find files by permission | `find . -perm -4000` |

## 4. Syntax and Parameters

### Reading the mode string

An `ls -l` line begins with ten characters:

```text
-rw-r----- 1 labuser labgroup 1240 Nov 27 10:00 lab.conf
```

| Position | Meaning |
|---|---|
| 1 | File type: `-` regular file, `d` directory, `l` symlink, `c` character device, `b` block device, `p` FIFO, `s` socket |
| 2-4 | Owner permissions: read, write, execute |
| 5-7 | Group permissions |
| 8-10 | Others permissions |

A dash in a permission position means the permission is absent. For a directory, `r` lists names, `w` creates and deletes entries, and `x` allows traversal.

### Octal notation

Each permission set is a three-bit number. Read is 4, write is 2, and execute is 1. Add them for each set.

| Octal | Binary | Meaning |
|---:|---|---|
| 0 | 000 | No permissions |
| 1 | 001 | Execute only |
| 2 | 010 | Write only |
| 3 | 011 | Write and execute |
| 4 | 100 | Read only |
| 5 | 101 | Read and execute |
| 6 | 110 | Read and write |
| 7 | 111 | Read, write, and execute |

A mode of `640` means owner read and write, group read, others none. A mode of `755` means owner full, group and others read and execute, which is typical for programs and directories. A mode of `600` means owner only, which is appropriate for private keys.

### Symbolic notation

`chmod` accepts `who+operator+permission`. The `who` values are `u` for user, `g` for group, `o` for others, and `a` for all. Operators are `+` to add, `-` to remove, and `=` to set exactly. Permissions are `r`, `w`, and `x`.

```bash
chmod u+x script.sh
chmod go-w shared.txt
chmod a=r public.txt
```

### `chown` and `chgrp`

`chown USER:GROUP file` changes owner and group together. `chown USER file` changes only the owner. `chown :GROUP file` changes only the group. `-R` applies changes recursively, and `-v` prints each change. Changing ownership usually requires elevated privileges.

```bash
sudo chown labuser:labgroup lab.conf
sudo chown -R labuser:labgroup labdir/
```

### Special bits

| Bit | Octal | Effect |
|---|---:|---|
| Set user ID (SUID) | 4000 | A program runs with the file owner's privileges |
| Set group ID (SGID) | 2000 | On a program, runs with the group's privileges; on a directory, new files inherit the group |
| Sticky bit | 1000 | In a directory, only the owner can delete their own files |

In a long listing, the execute position may show `s` instead of `x` for SUID or SGID, and `t` instead of `x` for the sticky bit on a directory. A capital `S` or `T` means the execute bit is absent, which is usually a mistake.

```bash
chmod u+s lab-program
chmod g+s shared-dir/
chmod +t /tmp
```

Common lab examples of SUID programs are `passwd` and `sudo`. A newly discovered SUID binary is a security interest because it can be a privilege escalation path. Find them with `find / -perm -4000 -type f 2>/dev/null` in the lab.

### umask

A new file is created with a base mode of `666`, and a new directory with `777`. The umask removes permissions from that base. A umask of `022` produces files with `644` and directories with `755`. A umask of `027` produces files `640` and directories `750`.

```bash
umask
umask 027
```

The `umask` command with no argument prints the current value. With an argument it changes the value for the current shell session.

### Access control lists

An ACL extends the three-set model with named users and groups. `getfacl` displays entries; `setfacl -m` modifies them; `-x` removes an entry; `-R` applies recursively; `-d` sets defaults on a directory so new children inherit them.

```bash
getfacl lab.conf
setfacl -m u:auditor:r lab.conf
setfacl -x u:auditor lab.conf
```

A plus sign at the end of the mode string in `ls -l`, such as `-rw-r--r--+`, indicates that an ACL is present.

## 5. Practical Examples

### Example 1 — Protect a private key

```bash
chmod 600 ~/.ssh/lab_ed25519
ls -l ~/.ssh/lab_ed25519
```

Expected mode is `-rw-------`. OpenSSH ignores a private key that is accessible by others.

### Example 2 — Make a script executable

```bash
chmod u+x lab-script.sh
./lab-script.sh
```

Execute permission is required to run a script directly. Without it, the shell reports permission denied.

### Example 3 — Create a shared lab directory

```bash
mkdir -p /tmp/lab-share
sudo chgrp labgroup /tmp/lab-share
chmod 2770 /tmp/lab-share
```

The leading `2` sets SGID so new files inherit `labgroup`. Mode `770` gives owner and group full access and denies others.

### Example 4 — Verify a sticky directory

```bash
ls -ld /tmp
```

The mode normally ends with `t`, for example `drwxrwxrwt`. Any user can create a file, but only the owner can remove it.

### Example 5 — Find world-writable files in the lab

```bash
find /tmp -type f -perm -002 -print
```

`-perm -002` matches files with the others-write bit set. In a lab this can reveal a misconfiguration.

## 6. Output Format

Illustrative `stat` output:

```text
  File: lab.conf
  Size: 1240            Blocks: 8          IO Block: 4096   regular file
Access: (0640/-rw-r-----)  Uid: ( 1000/labuser)   Gid: ( 1000/labgroup)
Modify: 2026-11-27 10:00:00.000000000 +0000
```

`0640` is the octal mode and `-rw-r-----` is the symbolic mode. The two representations must agree. Illustrative `getfacl` output:

```text
 # file: lab.conf
 # owner: labuser
 # group: labgroup
user::rw-
user:auditor:r--
group::r--
mask::r--
other::---
```

The `mask` limits the effective permissions of named users and groups. All names are synthetic.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| `Permission denied` | Missing read, write, or execute bit | Inspect with `ls -l` and adjust with `chmod` |
| `Operation not permitted` on `chown` | Insufficient privilege | Use an authorized elevated account in the lab |
| Script reports `bad interpreter` | Windows line endings or wrong path | Convert line endings and check the shebang |
| Cannot delete a file in a writable directory | Sticky bit on the directory | Use the file owner account or remove the sticky bit in the lab |
| ACL changes appear ineffective | Mask restricts entries | Review `getfacl` and adjust the mask |
| Capital `S` or `T` in mode | Special bit set without execute | Add the execute bit if the behaviour is intended |
| Changes lost after restart | Filesystem does not support ACLs | Check the filesystem type in the lab |

## 8. Troubleshooting

1. Read the exact mode with `ls -l` or `stat`.
2. Translate the mode string into octal and compare with the expected value.
3. Check the directory path as well as the file. Missing execute permission on a parent blocks access.
4. Check ownership with `ls -l` and group membership with `id`.
5. Check for an ACL with `getfacl`.
6. Check special bits if behaviour differs from the basic mode.
7. Verify the effective identity with `whoami` and `id`.
8. Make one change at a time and retest.

## 9. Security Considerations

- Grant the least permission that allows the task. Start with `600` for private files.
- World-writable directories without the sticky bit allow users to delete each other's files.
- SUID and SGID programs run with elevated privileges. Audit them in the lab and remove the bit from files that do not need it.
- A private key must be owner-only. A permissive mode is a common finding in security assessments.
- `chmod -R 777` is almost never correct. It removes access control and often breaks services that check permissions.
- ACLs add complexity. Use them only when the three-set model is insufficient.
- Do not change permissions on system files outside the lab.
- Record the original mode before experimenting so it can be restored.

## 10. Related Notes

- [[User-and-Group-Cheat-Sheet]] — owners, groups, and membership.
- [[Linux-Commands-Cheat-Sheet]] — the shell commands used here.
- [[SSH-Cheat-Sheet]] — key file permission requirements.
- [[Bash-Scripting-Cheat-Sheet]] — executable scripts.
- [[PowerShell-Cheat-Sheet]] — Windows permission comparison.

## 11. Mode Planning Guide

A simple planning table prevents permission mistakes. Choose the tightest mode that allows the task, then widen only when a concrete failure requires it.

| Object | Suggested mode | Reason |
|---|---|---|
| Private key | 600 | Only the owner may read or write it |
| User notes file | 640 | Owner edits, group reads, others denied |
| Script | 750 or 755 | Owner edits, group and others execute |
| Shared lab directory | 2770 | Group collaboration with inherited group ownership |
| Public documentation file | 644 | Everyone may read, only owner writes |
| Temporary sticky directory | 1777 | Users manage their own files only |

A directory needs execute permission for traversal. A common error is granting read permission without execute, which allows a user to list names but not open files. For a directory that should be private, `700` is usually correct.

When a new file does not have the expected mode, inspect the umask of the process that created it. A service may run with a different umask from an interactive shell. When a file is created through a shared directory with SGID set, the group should be inherited; if it is not, check whether the parent directory actually has the SGID bit.

Before changing permissions recursively, make a list of the current modes. A `find` command with `-printf` can create a snapshot in the lab. Restore from that snapshot or from a backup copy if a change has unintended effects.

## References

- [chmod(1) manual page](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [chown(1) manual page](https://man7.org/linux/man-pages/man1/chown.1.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [umask(2) manual page](https://man7.org/linux/man-pages/man2/umask.2.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [acl(5) manual page](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Linux man-pages project index](https://man7.org/linux/man-pages/) — Michael Kerrisk. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
