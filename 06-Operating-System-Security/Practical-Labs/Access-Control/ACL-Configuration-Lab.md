---
title: ACL Configuration Lab
aliases:
  - ACL Configuration Lab
  - POSIX ACL Lab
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

# ACL Configuration Lab

> [!info]+ Key idea
>
> POSIX access control lists extend ordinary file permissions with named users and groups. This lab shows how an ACL is stored, how the kernel evaluates it, and how to grant precise access without creating a new shared group.

## Title and Objective

This lab is called ACL Configuration Lab. The objective is to understand POSIX ACLs on a Linux filesystem. You will set named user and group entries, read the effective permissions with `getfacl`, use default ACLs on directories, and observe how copying and moving files change ACLs. All work happens in a disposable virtual machine.

The theory behind this lab is in [[POSIX-ACLs]] and [[Linux-File-Permissions]]. It follows [[Linux-Permissions-Lab]].

## Difficulty

Intermediate. You should understand mode bits from [[Linux-Permissions-Lab]] before starting.

## Learning Outcomes

After you finish this lab you can:

1. Explain what an ACL entry looks like and what an effective permission means.
2. Grant read and write access to one named user with `setfacl`.
3. Use a default ACL so new files inherit permissions.
4. Explain the plus sign that appears in a mode string after an ACL is set.
5. Remove ACL entries and restore ordinary mode bits.

## Prerequisites

- An Ubuntu 24.04 LTS virtual machine named `acl-vm` with a snapshot named `acl-clean`.
- The `acl` package installed: `sudo apt install acl`.
- Two test user accounts created in the lab.
- The concept note [[POSIX-ACLs]].

## Required Tools

- One Ubuntu 24.04 LTS virtual machine, `acl-vm`.
- The `getfacl` and `setfacl` commands from the `acl` package.
- Shell tools: `ls`, `stat`, `cp`, `mv`, `touch`, `id`, and `su`.
- A hypervisor with snapshot support.

## Lab Environment

You work in `~/acl-lab` on a filesystem that supports ACLs, such as ext4 or xfs. The VM is isolated and needs no network access. Take the `acl-clean` snapshot before you begin. You create two test users, `labalice` and `labbob`, and a file owned by your own account.

The diagram shows how the kernel chooses a permission when several ACL entries apply.

```mermaid
flowchart TD
    A["Process requests access"] --> B["Kernel finds the owning ACL entry"]
    B --> C["Named user entry matches"]
    B --> D["Named group entry matches"]
    B --> E["Ordinary group entry matches"]
    B --> F["Other entry applies"]
    C --> G["Effective permission is the union of matched entries"]
    D --> G
    E --> G
    F --> G
    G --> H["Allow or deny the operation"]
```

Notice that several entries can match at once, unlike ordinary mode bits where only one category applies. This is the key difference an ACL introduces.

## Initial Configuration

Install the tools, create the workspace, and add two test users.

```bash
# Purpose: install ACL tools and prepare the workspace.
sudo apt update
sudo apt install -y acl
mkdir -p ~/acl-lab
cd ~/acl-lab
touch shared.txt
echo "ACL lab content" > shared.txt

# Purpose: create two throwaway accounts for access tests.
sudo useradd -m -s /bin/bash labalice
sudo useradd -m -s /bin/bash labbob
sudo passwd labalice
sudo passwd labbob
```

`apt` installs the `acl` package. The two `useradd` commands create accounts with home directories and a login shell. `passwd` prompts for a throwaway password you invent for the lab. These steps need `sudo` for package and account changes.

If `apt` reports that the package is already installed, continue. If `useradd` reports that a user exists, remove it with `sudo userdel -r` before repeating.

## Safety Requirements

> [!warning]+ Isolated VM only
>
> Work only inside `acl-vm` and only in `~/acl-lab`. Never apply ACLs to system directories or to the host filesystem. Take the `acl-clean` snapshot before the first `setfacl` command. Use only the two throwaway accounts created here.

- Do not modify ACLs on `/etc`, `/var`, or your home directory root.
- Do not grant ACL rights to real accounts or to the `root` account in this lab.
- Confirm the filesystem supports ACLs with `stat -f -c '%T' ~/acl-lab` before starting.
- If you lose access to a test file, restore from the snapshot instead of escalating on the host.

## Step-by-Step Procedure

1. Install the tools and create the workspace and users as shown above.
2. Record the starting permissions with `ls -l shared.txt` and `getfacl shared.txt`.
3. Grant `labalice` read access with `setfacl -m u:labalice:r shared.txt`.
4. Grant the group of `labbob` write access with a named group entry.
5. Read the ACL again and identify the effective permissions shown as comments.
6. Test access by running `cat` as `labalice` and as `labbob`.
7. Create a directory and set a default ACL with `setfacl -d -m u:labalice:rwx`.
8. Create a new file inside it and confirm the inherited ACL.
9. Copy and move a file into the directory and compare how each handles the ACL.
10. Remove all ACL entries with `setfacl -b` and confirm the plus sign disappears.
11. Delete the users and workspace, then restore the snapshot.

## Commands and Scripts

| Command | Purpose | Key options | Privileges | Expected output and errors |
|---|---|---|---|---|
| `getfacl FILE` | Print the ACL of a file | `-c` omits comments, `-R` recurses | Owner or `sudo` | Lines for user, group, mask, and other |
| `setfacl -m u:labalice:r FILE` | Add or change a named user entry | `-m` modifies, `u:` names a user, `g:` names a group | Owner or `sudo` | No output; `Invalid argument` on a bad filesystem |
| `setfacl -m g:labbob:rw FILE` | Add a named group entry | `g:` selects group | Owner or `sudo` | No output; verify with `getfacl` |
| `setfacl -x u:labalice FILE` | Remove one ACL entry | `-x` removes a specific entry | Owner or `sudo` | No output |
| `setfacl -b FILE` | Remove all extended ACL entries | `-b` removes all but the base entries | Owner or `sudo` | No output; the plus sign disappears |
| `setfacl -d -m u:labalice:rwx DIR` | Set a default ACL on a directory | `-d` marks the entry as default | Owner or `sudo` | No output; verify with `getfacl -d` |
| `getfacl -d DIR` | Show only the default ACL | `-d` selects default entries | Owner or `sudo` | Default user, group, mask, and other lines |
| `stat -c '%A %a %n' FILE` | Show mode string and octal mode | `-c` selects the format | User | A mode string ending in `+` when an ACL exists |
| `su - labalice -c 'cat ~/acl-lab/shared.txt'` | Test access as a named user | `-c` runs one command | User with the account password | File content or `Permission denied` |
| `cp FILE DIR` | Copy a file into a directory | `-p` preserves mode and ACLs | User | No output |
| `mv FILE DIR` | Move a file into a directory | None | User | No output; ACL usually preserved |

A small script can set up a consistent ACL and show the result. Save it as `~/acl-lab/apply-acl.sh`.

```bash
#!/bin/bash
# Purpose: apply a named user ACL and display the resulting effective rights.
# Authorized lab use only, inside acl-vm.
set -euo pipefail
target="$HOME/acl-lab/shared.txt"
setfacl -m u:labalice:r-- "$target"
setfacl -m u:labbob:rw- "$target"
echo "Mode string:"
stat -c '%A %a %n' "$target"
echo "ACL entries:"
getfacl -c "$target"
```

Run it with `bash ~/acl-lab/apply-acl.sh`. The `setfacl -m` argument uses the form `type:name:permissions`, where type is `u` or `g`, and permissions use `r`, `w`, and `x` with hyphens for missing rights.

## Expected Output

Illustrative mode string before an ACL is set:

```text
-rw-r--r-- 1 labadmin labadmin 16 Nov 25 12:00 shared.txt
```

Illustrative mode string after `setfacl -m u:labalice:r`:

```text
-rw-r--r--+ 1 labadmin labadmin 16 Nov 25 12:00 shared.txt
```

The plus sign is the signal that an extended ACL exists. Illustrative output of `getfacl shared.txt`:

```text
# file: shared.txt
# owner: labadmin
# group: labadmin
user::rw-
user:labalice:r--            #effective:r--
group::r--
mask::r--
other::r--
```

The `user::rw-` line describes the owner. The `user:labalice:r--` line is the named entry. The mask limits the maximum rights that named users and groups may receive, and the effective comment shows the result after applying the mask. Illustrative default ACL after `setfacl -d -m u:labalice:rwx`:

```text
# default ACL of directory
default:user::rwx
default:user:labalice:rwx
default:group::r-x
default:mask::rwx
default:other::r-x
```

All names and modes here are illustrative. Your output will depend on the exact entries you choose.

## Technical Explanation

A POSIX ACL is a list of entries attached to a file's inode. Every ACL has a base set of entries: owner, owning group, and other. These correspond to the three ordinary mode triplets. An extended ACL adds named user entries and named group entries, plus a mask entry that caps the rights of all named entries and of the owning group.

When a process requests access, the kernel finds the most specific matching entry. For a named user, it uses that entry directly. For groups, it combines the rights of every group entry that matches the process, because a process can belong to several groups. It then applies the mask. This union behaviour differs from ordinary mode bits, where only one category is used.

The mask is important and often misunderstood. Adding a named user entry with `setfacl` can change the group triplet shown by `ls -l`, because the group bits now display the mask. If the mask is too small, a named entry appears in `getfacl` but its effective rights are reduced. You can repair it with `setfacl -m m:rwx FILE`.

A default ACL belongs to a directory, not to a file. When a new child is created inside that directory, the kernel copies the default ACL to the child as its access ACL. This is how inherited permissions work. Copying with `cp` does not automatically copy an ACL unless you use `cp -p` or `cp -a`. Moving with `mv` usually preserves the ACL because the inode is unchanged.

Filesystems must support ACLs, and the mount must allow them. ext4, xfs, and btrfs do. A filesystem mounted with `noacl` will reject `setfacl`. Checking with `stat -f -c '%T'` confirms the type.

## Security Analysis

ACLs solve a real problem. Without them, granting one extra user access to one file requires changing the group or making the file world-readable, both of which widen access more than needed. An ACL keeps the change narrow, which supports least privilege. This is useful in shared project directories and in multi-user research systems.

The risk is complexity. A file with many named entries and a restrictive mask can be hard to reason about, and permissions can become stale when people leave a team. Review ACLs regularly with `getfacl -R` and compare against an approved list. A named entry for a departed account is a finding in an audit.

From a detection viewpoint, a mode string ending in `+` is the quick indicator that ACLs are in use. File integrity tools that record only mode bits miss ACL changes unless configured to record extended attributes. Audit rules on the `setfacl` executable or on the relevant syscall can capture changes; see [[Audit-Rules-Lab]].

Mitigation is to prefer groups over long lists of named users when access is naturally a role, and to use default ACLs carefully because they affect every future child. A limitation is that POSIX ACLs are not the same as Windows discretionary access control lists, and tools that copy files between systems may drop them. Cross-platform migrations need explicit verification.

## Verification

- `getfacl shared.txt` shows the named user entries you added.
- `stat -c '%A' shared.txt` ends in `+` while the ACL exists and loses the `+` after `setfacl -b`.
- `su - labalice -c 'cat ~/acl-lab/shared.txt'` prints the content when read access is granted.
- A file created after setting a default ACL shows inherited entries in `getfacl`.
- `setfacl -m m:rwx shared.txt` removes any `#effective` comment that was reducing named rights.
- `setfacl -b shared.txt` returns the file to its original mode string.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `setfacl: Operation not supported` | Filesystem or mount does not support ACLs | Check with `stat -f -c '%T'` and move the workspace to ext4 or xfs |
| Named entry shows reduced effective rights | The mask is too small | Raise it with `setfacl -m m:rwx FILE` |
| `ls -l` group bits changed after adding an entry | The group triplet now displays the mask | Read the real values with `getfacl` |
| A new file has no inherited ACL | Default ACL was set on the wrong directory | Set it on the parent with `setfacl -d -m ...` |
| `cp` dropped the ACL | Copy without a preservation flag | Use `cp -p` or `cp -a` |
| `getfacl: Permission denied` | You do not own the file and lack rights | Use `sudo` inside the VM |

## Cleanup

1. Remove ACLs from all test files with `setfacl -b -R ~/acl-lab`.
2. Delete the test users with `sudo userdel -r labalice` and `sudo userdel -r labbob` after exiting their sessions.
3. Remove the workspace with `rm -rf ~/acl-lab`.
4. Confirm no mode string in your home ends in `+` for these files.
5. Shut down `acl-vm` and restore the `acl-clean` snapshot.

## Review Questions

1. What does the plus sign at the end of a mode string tell you?
2. Why can several ACL group entries apply to one process at the same time?
3. What is the purpose of the mask entry, and how does it produce an effective permission?
4. Why does `cp` usually drop an ACL while `mv` preserves it?
5. Give a case where an ACL is preferable to adding a user to a group.

## References

- [acl(5) — Linux man-pages project](https://man7.org/linux/man-pages/man5/acl.5.html), current. Accessed 2026-11-25.
- [setfacl(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/setfacl.1.html), current. Accessed 2026-11-25.
- [getfacl(1) — Linux man-pages project](https://man7.org/linux/man-pages/man1/getfacl.1.html), current. Accessed 2026-11-25.
- [POSIX Access Control Lists on Linux — Linux Kernel Organization](https://www.kernel.org/doc/Documentation/filesystems/posix_acl.txt), current. Accessed 2026-11-25.
- [acl(2) — Linux man-pages project](https://man7.org/linux/man-pages/man2/acl.2.html), current. Accessed 2026-11-25.
- [Red Hat Enterprise Linux User Guide, ACLs — Red Hat](https://docs.redhat.com/), current. Accessed 2026-11-25.
