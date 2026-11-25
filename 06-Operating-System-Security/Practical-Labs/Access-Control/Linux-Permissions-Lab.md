---
title: Linux Permissions Lab
aliases:
  - Linux Permissions Lab
  - Linux Mode Bits Lab
tags:
  - operating-system-security
  - access-control
  - linux
  - lab
type: lab
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Permissions Lab

> [!info]+ Key idea
>
> Every Linux file and directory carries three sets of permission bits and an owner. This lab shows how those bits are stored, how the kernel checks them, and how to change them safely in a disposable virtual machine.

## Title and Objective

This lab is called Linux Permissions Lab. The objective is to understand traditional Unix permissions, often called mode bits. You will read permissions, change them with `chmod`, change ownership with `chown`, and observe how the `umask` value affects new files. You will work only on generated test files inside an isolated Ubuntu virtual machine.

The theory behind this lab is in [[Linux-File-Permissions]], [[Subjects-and-Objects]], and [[Permissions-and-Policies]]. Apply these ideas in [[Linux-Users-and-Groups-Lab]] and [[ACL-Configuration-Lab]].

## Difficulty

Beginner. No prior permission knowledge is assumed. Each symbol is explained when it first appears.

## Learning Outcomes

After you finish this lab you can:

1. Read a ten-character permission string and explain each character.
2. Explain what read, write, and execute mean for a file and for a directory.
3. Change permissions in symbolic and octal form with `chmod`.
4. Change the owner and group of a file with `chown`.
5. Explain how `umask` removes permissions from newly created files.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `perm-vm` with a snapshot named `perm-clean`.
- The concepts in [[Linux-Users-and-Groups]] and [[Linux-File-Permissions]].
- Ability to use `sudo` inside the VM.

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `perm-vm`.
- Bash shell and coreutils: `chmod`, `chown`, `umask`, `stat`, `touch`, `mkdir`, `ls`, and `id`.
- A hypervisor with snapshot support.
- A test user account created in the lab, not a real account.

## Lab Environment

You work in a dedicated directory under your home folder, such as `~/perm-lab`. The directory contains only files you generate. The VM is isolated and needs no network access. Take the `perm-clean` snapshot before you begin.

The diagram shows the path a process takes when it asks to open a file. The kernel checks the process identity against the file's mode bits before it allows the operation.

```mermaid
flowchart TD
    P["Process requests file access"] --> K["Kernel reads process UID and GID"]
    K --> O["Is process the owner"]
    O -->|"yes"| UM["Apply owner bits"]
    O -->|"no"| G["Is process in the file group"]
    G -->|"yes"| GM["Apply group bits"]
    G -->|"no"| OT["Apply other bits"]
    UM --> D["Allow or deny"]
    GM --> D
    OT --> D
```

The kernel uses only the first matching category. Owner bits win over group bits, and group bits win over other bits. This order explains several surprising results you will see.

## Initial Configuration

Create the working directory and a few harmless test files.

```bash
# Purpose: create an isolated workspace and sample files.
mkdir -p ~/perm-lab
cd ~/perm-lab
touch file.txt
mkdir subdir
echo "lab data" > data.txt

# Purpose: record the current user identity and umask before changes.
id
umask
ls -la
```

`mkdir -p` creates the directory and does not fail if it already exists. `touch` creates an empty file. `echo ... >` writes text into a file. `ls -la` lists all files with their permissions and owners. These commands need only user privileges because the workspace is inside your home directory.

If `mkdir` fails with a permission error, confirm you are in your home directory with `pwd`. If the directory already contains files from another exercise, remove it with `rm -rf ~/perm-lab` only after confirming it is your own test directory.

## Safety Requirements

> [!warning]+ Isolated VM only
>
> Do all work in `~/perm-lab` inside `perm-vm`. Never run `chmod`, `chown`, or `umask` experiments on the host or on system directories such as `/etc`, `/usr`, or `/var`. Never use `chmod -R 777 /` or recursive ownership changes on your home directory. Take the `perm-clean` snapshot before the first change.

- Use only files created in this lab.
- Do not change permissions on your own home directory or on files you did not create.
- If you lock yourself out of a test file, restore the snapshot rather than escalating on the host.
- Confirm the working directory with `pwd` before any recursive command.

## Step-by-Step Procedure

1. Create the workspace as shown in Initial Configuration.
2. Run `ls -la` and `stat file.txt` and write down the permission string of each item.
3. Use `chmod` in symbolic form to remove read permission from `file.txt` and confirm the result.
4. Restore access with a symbolic `chmod` and confirm the result.
5. Use `chmod` in octal form to set `file.txt` to mode 640 and confirm with `stat`.
6. Change the group of `data.txt` with `sudo chown` and confirm the new group.
7. Set a restrictive `umask` such as 077, create a new file, and observe its permissions.
8. Compare the permissions of files created with umask 022 and umask 077.
9. Test directory permissions by removing execute from `subdir` and trying to enter it.
10. Restore all permissions, delete the workspace, and restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `ls -la` | List files with permissions, owner, and group | `-l` long format, `-a` includes hidden files | User | Lines beginning with a ten-character mode string |
| `stat FILE` | Show detailed file metadata | `-c` selects a format | User | Includes mode in octal, for example `Access: (0644/-rw-r--r--)` |
| `chmod u-r file.txt` | Remove read permission from the owner | `u` owner, `g` group, `o` other, `a` all; `+` adds, `-` removes, `=` sets exactly | Owner of the file | No output; verify with `ls -l` |
| `chmod 640 file.txt` | Set the exact octal mode | Digits map to owner, group, other | Owner of the file | No output; verify with `stat` |
| `chown :labgroup data.txt` | Change only the group | `:` before the name changes group only | `sudo` | No output; `invalid user` if group is missing |
| `chown owner:group FILE` | Change owner and group | Both names separated by a colon | `sudo` | No output; `Operation not permitted` without root |
| `umask` | Show or set the file creation mask | A three-digit octal value sets a new mask | User, affects the current shell | Prints current mask, for example `0022` |
| `touch FILE` | Create an empty file or update its timestamp | `-c` does not create | User | No output |
| `cd subdir` | Change the working directory | None | User, needs execute on the directory | No output; `Permission denied` if execute is absent |
| `chmod -R` | Apply a change recursively | `-R` descends into directories | Owner | No output; risky on large trees |

A short script can demonstrate how umask affects new files. Save it as `~/perm-lab/umask-demo.sh`.

```bash
#!/bin/bash
# Purpose: create two files under different umask values and show their modes.
# Authorized lab use only, inside perm-vm.
set -euo pipefail
cd ~/perm-lab
umask 022
touch mask022.txt
umask 077
touch mask077.txt
echo "File created with umask 022:"
stat -c '%a %A %n' mask022.txt
echo "File created with umask 077:"
stat -c '%a %A %n' mask077.txt
umask 022
```

Run it with `bash ~/perm-lab/umask-demo.sh`. The `stat -c` format `%a` prints octal mode and `%A` prints the symbolic string. The script restores umask 022 at the end so later files are not unexpectedly private.

## Expected Output

Illustrative output of `ls -la` in the new workspace:

```text
total 8
drwxr-xr-x 2 labadmin labadmin 4096 Nov 25 12:00 .
drwxr-x--- 1 labadmin labadmin 4096 Nov 25 12:00 ..
-rw-r--r-- 1 labadmin labadmin    0 Nov 25 12:00 file.txt
-rw-r--r-- 1 labadmin labadmin    9 Nov 25 12:00 data.txt
drwxr-xr-x 2 labadmin labadmin 4096 Nov 25 12:00 subdir
```

The first character shows the type. A hyphen means a regular file and `d` means a directory. The next nine characters are three groups of read `r`, write `w`, and execute `x` bits for owner, group, and other. Illustrative output after `chmod 640 file.txt`:

```text
-rw-r----- 1 labadmin labadmin 0 Nov 25 12:00 file.txt
```

Illustrative output of the umask demo:

```text
File created with umask 022:
644 -rw-r--r-- mask022.txt
File created with umask 077:
600 -rw------- mask077.txt
```

A newly created regular file starts with mode 666, and a directory starts with 777. The umask bits are subtracted from those starting values. Your numbers may differ if your shell sets a different umask. Treat all output as illustrative.

## Technical Explanation

A mode string has ten characters. Character one is the file type. The remaining nine are three sets of three: owner, group, and other. Within each set, the positions mean read, write, and execute. For a regular file, read allows reading the contents, write allows changing the contents, and execute allows running the file as a program. For a directory, the meanings change. Read allows listing names, write allows creating or deleting entries, and execute allows traversing the directory to reach a named child. This is why removing execute from a directory blocks access even when you can still list its name.

Octal notation packs the nine bits into three digits. Read is 4, write is 2, and execute is 1. Adding them gives a digit from 0 to 7 for each category. Mode 640 means owner has read and write, group has read, and other has nothing. Mode 755 means owner has all rights and group and other have read and execute. The `chmod` command with a symbolic form such as `u+r` changes one part while leaving the rest alone.

Ownership consists of a UID and a GID stored in the file's inode, a metadata structure the kernel keeps for each file. `stat` reads this inode through the `stat` system call. Only root may change the owner with `chown`. A normal user may change the group only to a group they belong to. The kernel checks ownership before permission bits, so an owner who removes their own read bit still cannot read the file, even if the group bits allow it.

The umask is a per-process value inherited by child processes. When a new file is created, the kernel applies `mode & ~umask`. A umask of 022 turns 666 into 644, so the owner keeps write access while group and other can read. A umask of 077 turns 666 into 600, which is private to the owner. The umask is a default, not a restriction on later changes.

## Security Analysis

Traditional permissions implement discretionary access control, where the owner decides who may access a file. This is flexible but weak against a compromised account that runs with the owner's identity. If a malicious program runs as you, it inherits your rights and can read everything your account can read. This is why permissions are only one layer and should be combined with Mandatory Access Control such as SELinux or AppArmor.

World-writable files, shown by a `w` in the final triplet, are a common weakness. Any local user can change them. Directories that are world-writable without the sticky bit, shown as `drwxrwxrwt`, let any user delete any other user's file. The sticky bit is the topic of [[SUID-SGID-Analysis-Lab]]. A safe baseline is mode 644 for regular files and 755 for directories, with tighter modes for secrets and configuration.

Privilege problems often come from ownership mistakes rather than wrong mode bits. A file in a web root owned by the web server and writable by the owner lets a compromised service rewrite its own code. Detection uses `find` to search for suspicious modes, for example `find / -xdev -type f -perm -0002`, which lists world-writable files. Run such searches in the VM and review the results rather than changing them blindly.

Limitations include the fact that mode bits cannot express rules such as "Alice and Bob may read but only Bob may write" without creating a group. POSIX access control lists solve this and are covered in [[ACL-Configuration-Lab]].

## Verification

- `stat -c '%a %n' file.txt` returns 640 after the octal change.
- `ls -l subdir` shows that removing execute blocks `cd subdir` with `Permission denied`.
- `stat -c '%a %n' mask022.txt` returns 644 and `mask077.txt` returns 600.
- `chown :labgroup data.txt` changes only the group field shown by `ls -l`.
- Restoring permissions with `chmod 644` and `chmod 755` returns the workspace to its original state before cleanup.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `chmod: Operation not permitted` | You do not own the file | Use `sudo` only inside the VM and only on your test files |
| `chown: invalid group` | The group name does not exist | Create it with `sudo groupadd labgroup` first |
| `cd: Permission denied` on a directory | Execute bit removed | Restore with `chmod 755 subdir` |
| A file stays unreadable after changing group bits | You are still the owner, so owner bits apply | Check `id` and remember the kernel uses only the first matching category |
| New files are more private than expected | A restrictive umask is active | Run `umask` and reset with `umask 022` |
| `stat` reports a different mode than `ls` | Leading zero or setuid bit confusion | Compare the octal digit carefully and use `stat -c '%a %A %n'` |

## Cleanup

1. Restore modes with `chmod 644 ~/perm-lab/*.txt` and `chmod 755 ~/perm-lab/subdir`.
2. Delete the workspace with `rm -rf ~/perm-lab` after confirming the path with `pwd`.
3. Reset the shell umask with `umask 022` if you changed it.
4. Remove `~/perm-lab/umask-demo.sh` if you saved it outside the workspace.
5. Shut down `perm-vm` and restore the `perm-clean` snapshot.

## Review Questions

1. Why does execute on a directory matter even when you can list its names?
2. If owner bits deny read but group bits allow it, can the owner read the file? Explain why.
3. Convert mode 750 into a symbolic permission string.
4. Why does umask 077 produce 600 for a new regular file and 700 for a new directory?
5. Give one example of a permission problem that mode bits cannot express.

## References

- [chmod(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/chmod.1.html), current. Accessed 2026-11-25.
- [chown(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/chown.1.html), current. Accessed 2026-11-25.
- [umask(2) — Linux man-pages project](https://man7.org/linux/man-pages/man2/umask.2.html), current. Accessed 2026-11-25.
- [inode(7) — Linux man-pages project](https://man7.org/linux/man-pages/man7/inode.7.html), current. Accessed 2026-11-25.
- [stat(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/stat.1.html), current. Accessed 2026-11-25.
- [Filesystem Hierarchy Standard — Linux Foundation](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html), version 3.0. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, Access Control family — NIST](https://doi.org/10.6028/NIST.SP.800-53r5), 2020. Accessed 2026-11-25.
