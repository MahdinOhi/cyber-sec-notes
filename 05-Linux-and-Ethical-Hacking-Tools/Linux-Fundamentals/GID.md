---
title: Group ID (GID)
aliases:
  - GID
  - Numeric Group ID
tags:
  - linux
  - identity
  - kernel
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Group ID (GID)

> [!info]+ Key idea
>
> The Group ID (GID) is the numeric value the kernel uses to identify a group. Files record a GID as their group owner and processes carry a primary GID plus a list of supplementary GIDs, and the kernel compares these numbers to decide whether group permissions apply.

## Introduction and purpose

Just as the UID is the kernel's numeric identity for a user, the Group ID (GID) is the numeric identity for a group. Group names such as `sudo` or `developers` exist only in user-space configuration files. The kernel stores and compares integers. When you run `ls -l` and see a group name, a library has translated the file's stored GID into a name using `/etc/group` or a directory service.

The GID appears in two key places. First, every file and directory has a GID field in its inode, recording which group owns it. Second, every process has a primary GID and a supplementary group list in its credentials. Permission checks compare the file's GID against the process's group set. If any of the process's GIDs matches, the group class of the permission bits applies.

This numeric design has the same benefits and drawbacks as UIDs. It is compact and fast for the kernel, but it means that a group name has no inherent meaning to the kernel. Two group names with the same GID are the same group as far as permissions are concerned, and a file owned by a GID with no corresponding group entry displays a number instead of a name.

GIDs connect directly to [[Groups]], [[UID]], [[group-File]], and [[Filesystem-Permissions]].

## Primary GID and supplementary GIDs

A process has one primary GID, taken from the user's passwd entry, plus zero or more supplementary GIDs taken from the group database. When a program starts, the shell and login machinery assemble these into the process credential set. The primary GID is used as the group owner of new files created by the process, unless a setgid directory overrides it (see [[SGID]]). All GIDs, primary and supplementary, are used for permission checks.

You can see the GIDs of a process with `id`:

```bash
id alice
```

Illustrative output:

```text
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),100(users)
```

Here `gid=1000` is the primary GID and the numbers after `groups=` are the full set, including the primary. To see only numeric GIDs without names:

```bash
id -G alice
```

Illustrative output:

```text
1000 27 100
```

The `-G` flag prints all GIDs, and `-g` prints only the primary one. These flags are useful in scripts where numeric values are easier to compare than names.

The primary GID is also recorded in the passwd entry. To see it directly:

```bash
getent passwd alice
```

Illustrative output:

```text
alice:x:1000:1000:Alice Example,,,:/home/alice:/bin/bash
```

The fourth colon-separated field is the primary GID, here 1000.

## Where GIDs live

Group IDs are assigned in `/etc/group`, which maps a group name to a GID and a member list. Each line has four fields:

```text
group_name:password_placeholder:GID:member_list
```

For example:

```text
developers:x:1002:alice,bob
```

The member list contains users for whom this is a supplementary group. Users whose primary GID is 1002 are not listed here; that relationship is recorded in their passwd entries. This split is a frequent source of confusion when auditing membership. To find all users whose primary group is a given GID:

```bash
awk -F: '$4 == 1000 {print $1}' /etc/passwd
```

To find supplementary members of a group:

```bash
getent group developers
```

The full format and the role of `/etc/gshadow` are described in [[group-File]].

## Practical: inspecting and using GIDs

The following commands assume Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

To list groups with their numeric IDs:

```bash
getent group | cut -d: -f1,3
```

This prints the group name and GID for every known group.

To see the group ID of a file:

```bash
stat -c '%G %g %n' /srv/project
```

The `%G` format shows the group name, `%g` shows the numeric GID, and `%n` the file name. `stat` reads the inode metadata directly and is the most precise tool for file ownership.

To list numeric ownership in a directory:

```bash
ls -ln /srv
```

Illustrative output:

```text
drwxrws--- 2 1000 1002 4096 Nov 24 10:15 project
```

The fourth column is the numeric GID, here 1002.

To change a file's GID by number:

```bash
sudo chgrp 1002 /srv/project
```

`chgrp` accepts either a group name or a numeric GID. Using numbers avoids ambiguity when group names have been renamed or come from a directory service.

To create a group with a chosen GID:

```bash
sudo groupadd -g 1500 researchers
```

The `-g` flag sets a specific GID. The kernel requires it to be unique, and `groupadd` refuses duplicates.

To find all files owned by a GID:

```bash
sudo find / -xdev -gid 1002 -print 2>/dev/null
```

The `-gid` test matches by numeric group owner. This is useful when auditing a shared project directory or cleaning up after a group is removed.

To find files with a GID that has no group entry:

```bash
sudo find / -xdev -nogroup -print 2>/dev/null
```

The `-nogroup` test finds orphaned group ownership, which is a hygiene issue similar to orphaned UIDs.

## Real and effective GIDs

The kernel tracks real, effective, and saved GIDs for processes, just as it does UIDs, though they are discussed less often. The effective GID is used for permission checks. The setgid bit on an executable allows a program to change its effective GID to the file's group, which is how some privileged utilities access group-owned resources. The saved set-group-ID permits switching back.

A common real-world example on some systems is a program that needs access to a device file owned by a special group. Instead of running the program as root, the administrator sets its group to the device group and applies the setgid bit. The program then gains that group's access while remaining an ordinary user. This is a smaller privilege grant than full root and is a good application of least privilege. Setgid mechanisms are covered in [[SGID]].

Most administrators rarely manipulate real and effective GIDs directly because setgid file behavior handles the common cases. It is still important to know the terms when reading security advisories about setgid vulnerabilities.

## Security analysis

GIDs are a privilege carrier. Several attack patterns involve them:

- A user added to a powerful group such as `sudo`, `wheel`, `docker`, `adm`, or `disk` inherits that group's access. `docker` and `disk` are particularly sensitive because they can lead to full system compromise.
- A world-writable directory with the setgid bit can cause files to be created with an unexpected group owner, possibly granting access to a privileged group.
- A setgid binary owned by a powerful group may be exploitable to gain that group's rights.
- Orphaned GID ownership can become dangerous if the GID is later reassigned to a different group.

Detection commands:

```bash
getent group sudo wheel adm docker disk 2>/dev/null
sudo find / -xdev -perm /2000 -print 2>/dev/null
```

The first command shows membership of sensitive groups. The second lists setgid files, where `/2000` tests the setgid bit. Comparing that list with a known baseline is a standard integrity check.

Remediation for excessive group membership is to remove the user with `gpasswd -d` or `usermod`. Remediation for unexpected setgid files is to investigate their origin, then clear the bit with `chmod g-s` if they are not legitimate. Both actions should be preceded by evidence preservation in an incident. [[Privilege-Escalation-Misconfigurations]] surveys these issues in a broader context.

> [!warning]+ Authorized use only
>
> Group membership changes and setgid auditing should be performed on a local lab VM, an isolated network such as 192.168.56.0/24, or a system you are explicitly authorized to administer and test.

## Advanced: GIDs in enterprise and container contexts

In enterprise environments, group membership often comes from LDAP or Active Directory through SSSD. Numeric GIDs may be assigned automatically by the directory or by ID mapping rules. Tools such as `getent group` still work because NSS hides the source, but caching can delay the appearance of changes. Flushing the SSSD cache with `sss_cache -E` forces a refresh on many systems.

Active Directory uses security identifiers rather than GIDs natively. When a Linux host joins a domain, SSSD maps SIDs to UIDs and GIDs. Misconfigured ID mapping can cause the same account to receive different GIDs on different hosts, which breaks NFS access and file ownership consistency. This is a classic enterprise integration problem.

In containers, GIDs are numbers in the container's user namespace. A mount may translate them through an idmapped mount, so a file that appears owned by GID 0 inside a container may be owned by GID 100000 on the host. When troubleshooting ownership inside containers, always inspect both the container view and the host view using `stat`.

Large group lists can cause performance problems. The kernel stores supplementary groups in a fixed-size array, historically 16 groups per process, though modern kernels support more. NFS and some filesystems can struggle when a user belongs to very many groups. This is why some environments use nested or consolidated groups carefully.

## Worked example: building a shared project directory

To see how GIDs work together in practice, consider setting up a directory that three developers can share. Each developer is a member of the group `developers`, which has GID 1002. The goal is that any file created by any of them is readable and writable by the others, and that new files automatically carry the `developers` group owner.

The procedure is as follows. First create the group and add the members, then create the directory and set its group owner, then apply the setgid bit and appropriate permissions, and finally verify the result.

```bash
sudo groupadd -g 1002 developers
sudo usermod -aG developers alice
sudo usermod -aG developers bob
sudo usermod -aG developers carol
sudo mkdir -p /srv/project
sudo chgrp 1002 /srv/project
sudo chmod 2775 /srv/project
```

The mode `2775` breaks down as follows. The leading `2` is the setgid bit. The `7` for the owner means read, write, and execute. The `7` for the group means the same for group members. The `5` for others means read and execute, allowing others to traverse and read but not write. In a more sensitive setting you might use `2770` to deny all access to others.

Now, when alice creates a file inside the directory, the setgid bit forces the file's group owner to be `developers` rather than alice's primary group:

```bash
touch /srv/project/notes.txt
ls -l /srv/project
```

Illustrative output:

```text
-rw-r--r-- 1 alice developers 0 Nov 24 11:02 notes.txt
```

The group is `developers` even though alice's primary group is `alice`. Without the setgid bit, the group would have been `alice` and the other developers could not edit the file even with directory access. This single mechanism is why setgid on shared directories is a standard pattern.

There is one more piece: the file mode `-rw-r--r--` gives the group only read access. For colleagues to edit the file, alice's umask must permit group write. A umask of `002` rather than the common `022` produces group-writable files. This is why shared-directory setups are often paired with a login script that sets `umask 002`, as discussed in [[Umask]]. The interaction between the setgid bit and the umask is a frequent source of confusion and is worth testing in a lab.

## Troubleshooting GID problems

Several symptoms point to GID misconfiguration. Learning to recognise them saves time.

A user can see a file name but cannot open it. This often means the directory has the execute bit for the group but the file lacks group read, or the user's session predates their addition to the group. Check with `id` to confirm the group is present, then `ls -l` to inspect the mode.

A new file gets the wrong group owner in a shared directory. This means the setgid bit is missing or was cleared. Check with `stat -c '%A %a %U %G'` on the directory and reapply `chmod g+s` if needed. Note that copying a directory with `cp -r` does not preserve setgid unless `-p` or `-a` is used.

A file displays a number instead of a group name. This means no group with that GID exists in the naming sources. It may be an orphan from a deleted group or an artifact of a file copied from another machine. Use `chgrp` to fix it.

A process does not see a newly added group. Group membership is captured at session start. The user must log out and back in, or an administrator can start a fresh process with `sudo -u alice id` to verify the new membership without waiting.

## Relationship to file modes and ACLs

The group class of a file's mode bits is only the first layer of group-based access. Access control lists (ACLs) can grant permissions to specific groups beyond the single owning group, which is useful when a file must be shared with several groups without changing its owner. The `getfacl` and `setfacl` commands manage these extended rules, and they are described in [[ACLs]]. When diagnosing an access problem that seems inconsistent with the mode bits, always check for an ACL with `getfacl`, because an ACL mask can override the apparent group permissions shown by `ls -l`.

Mandatory access control systems such as SELinux and AppArmor add another layer that is independent of GIDs. A process with the correct GID can still be denied by a SELinux policy, so Linux access decisions are the combination of discretionary checks (UID, GID, mode bits, ACLs) and mandatory checks.

## Common mistakes and misconceptions

Assuming the GID in a file listing is the user's primary GID is wrong. It is the group owner of that file, which may be any group the creator had as primary or which was set explicitly.

Assuming a group name uniquely identifies a group across systems is unsafe. The GID is the real identifier, and two machines can map the same GID to different names.

Forgetting that supplementary group changes require a new login session leads to confusing test results.

Confusing setuid and setgid bits. The setgid bit on a file changes effective GID, while on a directory it controls group inheritance of new files.

## Summary

The GID is the kernel's numeric group identity. Files store a GID as their group owner and processes carry a primary GID plus supplementary GIDs, and permission checks compare these integers. Knowing how to read, find, and change GIDs is essential for managing shared directories, auditing privileged groups, and avoiding ownership bugs.

## References

- [group(5) — Linux manual page](https://man7.org/linux/man-pages/man5/group.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [chgrp(1) — Linux manual page](https://man7.org/linux/man-pages/man1/chgrp.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [find(1) — Linux manual page](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Red Hat Enterprise Linux 9 documentation — Managing users and groups](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-users-and-groups) — Red Hat, current. Accessed 2026-11-25.
- [Linux Users and Groups — ArchWiki](https://wiki.archlinux.org/title/Users_and_groups) — Arch Linux community, current. Accessed 2026-11-25.
