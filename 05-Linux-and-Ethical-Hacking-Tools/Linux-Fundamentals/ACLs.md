---
title: ACLs
aliases:
  - Access Control Lists
  - POSIX ACLs
  - setfacl
  - getfacl
tags:
  - linux
  - filesystem
  - permissions
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# ACLs

> [!info]+ Key idea
>
> Access control lists extend the basic owner, group, and other permissions by letting you grant specific rights to named users and groups. `setfacl` applies them and `getfacl` reveals them, with a plus sign in `ls -l` as the visual clue that an ACL is present.

## Introduction

The classic Linux permission model has one owner, one group, and everyone else. That is often not enough. Suppose a file is owned by `alice`, belongs to the group `research`, and should also be readable by `bob`, who is not in that group. With ordinary permissions you would have to add bob to the group, which may grant him access to many other files too. An access control list, or ACL, solves this by adding a specific entry for bob.

ACLs are a POSIX feature implemented in the kernel's VFS and supported by common Linux filesystems such as ext4, XFS, and Btrfs. They are stored as extended attributes associated with the inode, as described in [[Inodes]]. This note explains how ACLs work, how to set and read them, how default ACLs affect new files, and what security considerations they introduce. It builds on [[Filesystem-Permissions]] and [[Ownership]] and connects to [[Umask]] and [[Filesystem-Security]].

> [!note]+ Two kinds of ACL
>
> This note covers POSIX access ACLs, which control file access on Linux. Network filesystems and other systems may use different ACL models, such as NFSv4 ACLs, which have different syntax and semantics. Always check which model a filesystem uses.

## The Structure of a POSIX ACL

A POSIX ACL is a list of entries. Each entry specifies a type, an optional qualifier, and a set of permissions. The entry types are:

- `u::` for the owning user, with no qualifier.
- `u:username:` for a named user.
- `g::` for the owning group.
- `g:groupname:` for a named group.
- `m::` for the mask, which limits the maximum rights granted to named users and groups and to the owning group.
- `o::` for other users.

The mask is a crucial and often misunderstood part of the model. It acts as a ceiling: even if an entry grants `rwx`, the effective permission is limited by the mask. When you change a group's permission with `chmod`, you may actually be changing the ACL mask, which can silently reduce the rights of named users. This is why `ls -l` and `getfacl` sometimes appear to disagree.

The shell prompt in a `getfacl` output often shows a `#effective:` comment for entries affected by the mask. Reading those comments is the reliable way to understand the actual access.

## Creating and Reading ACLs

Create a lab file and add an ACL:

```bash
mkdir -p ~/lab-acl
cd ~/lab-acl
touch shared.txt
chmod 600 shared.txt
setfacl -m u:alice:rw shared.txt
getfacl shared.txt
ls -l shared.txt
```

The `setfacl -m` option modifies the ACL. The entry `u:alice:rw` grants the user alice read and write access. If alice does not exist, `setfacl` reports an unknown user, so create a test user in the lab or use an existing account.

`getfacl` prints the file name, owner, group, the ACL entries, and any effective comments. A long listing shows a plus sign after the mode, such as `-rw-rw----+`, which is the signal that an ACL is present.

Grant access to a group:

```bash
setfacl -m g:developers:r-x shared.txt
getfacl shared.txt
```

Remove an entry with `-x`:

```bash
setfacl -x u:alice shared.txt
```

Remove all extended ACL entries while keeping the basic ones:

```bash
setfacl -b shared.txt
```

Important options of `setfacl` include:

- `-m` to modify or add entries.
- `-x` to remove specific entries.
- `-b` to remove all extended entries.
- `-k` to remove the default ACL from a directory.
- `-R` to apply changes recursively.
- `-d` to set a default ACL on a directory.
- `--mask` to control automatic mask recalculation.
- `--reference=file` to copy an ACL from another file.

Inspect with `stat` to see the underlying mode:

```bash
stat -c '%A %a +%n' shared.txt
```

The mode shown corresponds to the owning user, the mask, and other entries, not necessarily to every named entry. This is why `getfacl` is the authoritative view.

> [!important]+ Check filesystem support
>
> ACLs require a filesystem that supports extended attributes and the POSIX ACL xattr. ext4, XFS, Btrfs, and most modern Linux filesystems do. FAT32 and some network filesystems do not, and `setfacl` will report "Operation not supported". Check with `findmnt -T`.

## Default ACLs

A default ACL set on a directory is inherited by new files and subdirectories created inside it. This is different from an access ACL, which applies to the object itself. Default ACLs are the standard way to ensure that a shared project directory gives a group consistent access to everything created there.

Set a default ACL:

```bash
mkdir -p ~/lab-acl/project
setfacl -d -m g:developers:rwx ~/lab-acl/project
setfacl -m g:developers:rwx ~/lab-acl/project
getfacl ~/lab-acl/project
touch ~/lab-acl/project/newfile.txt
getfacl ~/lab-acl/project/newfile.txt
```

The `-d` flag marks the entry as a default. Notice that you usually set both an access ACL and a default ACL on the directory: the access ACL affects the directory itself, while the default ACL affects newly created children.

Default ACLs interact with [[Umask]]. The requested mode of a new file is filtered by the umask, and the inherited ACL is then applied. The exact interaction can be subtle, so verify with `getfacl` after creating a file rather than assuming.

Remove a default ACL with:

```bash
setfacl -k ~/lab-acl/project
```

Default ACLs are inherited only at creation time. Changing the directory's default ACL does not change files that already exist. To update existing files, use `setfacl -R`.

## ACLs and chmod Interaction

This is the most confusing part of ACLs and worth slowing down for. On a file with an ACL, the group permission bits shown by `ls -l` represent the ACL mask, not the owning group's entry. Running `chmod g-w file` changes the mask, which can reduce the effective rights of all named users and groups.

Demonstrate in a lab:

```bash
touch ~/lab-acl/mask-demo.txt
setfacl -m u:alice:rwx,g:developers:rwx ~/lab-acl/mask-demo.txt
getfacl ~/lab-acl/mask-demo.txt
chmod g-w ~/lab-acl/mask-demo.txt
getfacl ~/lab-acl/mask-demo.txt
```

The second `getfacl` should show a reduced mask and `#effective` comments indicating that named entries now grant less than their stored permissions. Restoring the mask can be done with `chmod g+rw` or by setting an explicit mask with `setfacl -m m::rwx`.

> [!warning]+ Use getfacl after chmod
>
> If a file has a plus sign in `ls -l`, never assume a `chmod` group change did what you intended. Verify with `getfacl`. This is a common source of subtle access bugs.

## Practical: Auditing ACLs

The following commands are read-only.

Find all files with ACLs in a tree:

```bash
find /srv -xdev -printf '%m %p\n' 2>/dev/null | grep '+' | head -n 30
```

This uses the plus sign in the mode string as a hint. A more reliable method uses `getfacl` on candidates, because the plus sign appears for any extended ACL.

Show ACLs for a file:

```bash
getfacl -p /srv/project/file.txt
```

The `-p` option does not strip leading slashes from path names, which is useful in scripts and when piping output.

Compare ACLs with a reference file:

```bash
getfacl --absent /srv/project/file.txt 2>/dev/null
```

Find ACLs granting access to a specific user:

```bash
sudo find /srv -xdev -type f -print0 2>/dev/null | xargs -0 getfacl -p 2>/dev/null | grep -B5 'user:alice' | head -n 40
```

This is a simple inventory approach. For large systems a dedicated ACL reporting script is more efficient. Only run this on systems you are authorised to audit.

Check for ACLs on sensitive system files:

```bash
getfacl /etc/shadow /etc/sudoers 2>/dev/null
```

Unexpected ACL entries on these files are a security finding, because they grant access outside the standard root-only model described in [[etc-directory]].

> [!warning]+ Audit carefully
>
> ACL output can be long and may reveal user names and access patterns. Run audits in a lab or authorised environment, and avoid dumping results to unsecured locations.

## Security Analysis

ACLs add flexibility and complexity, both of which matter for security.

- Hidden access. A file with mode `640` may be readable by a named user through an ACL. Anyone who checks only `ls -l` can miss this. Always check for the plus sign and use `getfacl`.
- Mask mistakes. An overly broad mask can grant more access than intended to every named entry. Conversely, a restrictive mask can silently break legitimate access.
- Default ACL inheritance. A default ACL on a directory applies to future files, so a mistake affects everything created later. This can expose secrets created by applications that assume restrictive umask defaults.
- Privilege escalation. If an attacker can modify the ACL of a file that a privileged service reads or executes, they may influence that service. Ability to change ACLs follows ownership or root privileges, as described in [[Ownership]].
- Compliance and review. ACLs make access reviews harder because the effective permissions are not visible in a simple listing. Document them and include them in audits.
- Filesystem support. On filesystems without ACL support, attempts to use them fail, and applications that assume ACLs may behave differently. See [[Filesystem-Types]].

Detection engineering includes scanning for ACLs on sensitive paths, monitoring `setfacl` invocations, and reviewing default ACLs on directories that hold credentials or configuration. Remediation includes removing unexpected entries, correcting masks, and simplifying the ACL where a group membership would express the same policy more clearly.

## Advanced Topics

### ACLs and extended attributes

POSIX ACLs are stored in extended attributes with names such as `system.posix_acl_access` and `system.posix_acl_default`. The extended attribute subsystem also carries security labels used by SELinux, covered in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`. Inspect raw xattrs with `getfattr -d -m - file` where available. This connection explains why ACL support depends on filesystem xattr support.

### ACLs in the VFS permission check

When a process requests access, the VFS evaluates the ACL if one is present, using the entry that best matches the process. The mask is applied to named entries, and the result determines the decision. Mandatory access controls such as SELinux are checked separately and can still deny the operation. See [[Filesystem-Permissions]] and [[Linux-Filesystem-Hierarchy]] for the VFS context.

### NFSv4 ACLs

NFSv4 defines a richer ACL model with entries such as allow and deny and a wider set of rights. Tools such as `nfs4_getfacl` and `nfs4_setfacl` handle that model. Do not assume POSIX semantics on an NFSv4 mount; check the filesystem type with `findmnt -T` and consult the relevant documentation.

### Default ACLs versus setgid directories

Both default ACLs and the setgid bit can make a shared directory work for a group. The setgid bit controls inherited group ownership, described in [[SGID]], while a default ACL controls inherited permissions. Many well-designed shared directories use both: setgid so files get the right group, and a default ACL so they get the right access.

## Common Misconceptions

- "A plus sign in `ls -l` means the file is executable." It means an extended ACL is present.
- "ACLs replace ordinary permissions." They extend them; the basic owner, group, and other entries still exist.
- "`chmod` affects only the three visible bits." On an ACL file, changing group bits changes the mask, which affects named entries.
- "All filesystems support ACLs." FAT32 and some network filesystems do not.
- "A default ACL changes existing files." It applies only to newly created children.

## A Complete Shared Directory Example

This worked example combines an access ACL, a default ACL, setgid inheritance, and a restrictive umask. It is the standard pattern for a directory where a team creates files that all members can edit.

```bash
sudo groupadd team 2>/dev/null
sudo useradd -m -G team team1 2>/dev/null
sudo useradd -m -G team team2 2>/dev/null
sudo mkdir -p /srv/teamshare
sudo chgrp team /srv/teamshare
sudo chmod 2770 /srv/teamshare
sudo setfacl -m g:team:rwx /srv/teamshare
sudo setfacl -d -m g:team:rwx /srv/teamshare
sudo setfacl -d -m o::--- /srv/teamshare
getfacl -p /srv/teamshare
```

Now create files as two different users and inspect the result:

```bash
sudo -u team1 bash -c 'umask 007; echo one > /srv/teamshare/team1.txt'
sudo -u team2 bash -c 'echo two >> /srv/teamshare/team1.txt'
getfacl -p /srv/teamshare/team1.txt
stat -c '%a %U %G %n' /srv/teamshare/team1.txt
```

The setgid bit gives the file the `team` group. The default ACL gives group members read, write, and execute on new files, and the explicit `o::---` default denies access to everyone else. The umask of `007` removes other-write from the requested mode but leaves group access intact.

Notice that the mode shown by `stat` reflects the ACL mask, not necessarily every named entry. If a later `chmod g-w` reduces the mask, the named entry still exists but its effective rights shrink. The `#effective` comments in `getfacl` show this clearly.

Clean up the lab with `sudo userdel -r team1`, `sudo userdel -r team2`, `sudo groupdel team`, and `sudo rm -rf /srv/teamshare`.

> [!warning]+ Lab only
>
> Create accounts and shared directories only in a disposable virtual machine. Confirm paths before recursive removal.

## Mask Behaviour in Detail

The mask is the most misunderstood part of POSIX ACLs. It is not a separate permission for a particular user; it is a ceiling applied to the owning group and all named user and group entries. The only entries it does not limit are the owning user and other.

Consider an ACL with `user:alice:rwx` and a mask of `r--`. Alice's stored entry still says `rwx`, but her effective permission is read only. Restoring the mask with `setfacl -m m::rwx` or `chmod g+rwx` restores the effective rights without changing Alice's entry.

```bash
touch ~/lab-acl/mask-study.txt
setfacl -m u:alice:rwx ~/lab-acl/mask-study.txt
setfacl -m m::r-- ~/lab-acl/mask-study.txt
getfacl ~/lab-acl/mask-study.txt
setfacl -m m::rwx ~/lab-acl/mask-study.txt
getfacl ~/lab-acl/mask-study.txt
```

This demonstration uses a file you own and a real account name in the lab. Compare both outputs and find the `#effective` comment. Once you understand this, apparently contradictory `ls -l` and `getfacl` output makes sense.

## ACLs and Security Auditing

ACLs can grant access that is invisible in a simple listing, so they matter in audits. A file with mode `640` and a named user entry granting read is accessible to that user even though the other class has no rights.

```bash
getfacl -R -p /srv/project 2>/dev/null | head -n 80
find /srv -xdev -printf '%m %p\n' 2>/dev/null | grep '+' | head -n 30
```

The first command prints ACLs recursively. The second uses the plus sign as a quick filter, though `getfacl` is the authoritative check. Review named entries against the current team roster: a former employee's entry left in an ACL is a real finding.

Default ACLs deserve special scrutiny because they affect future files. A default entry that grants write to a broad group can expose credentials created later by an application that assumes a restrictive umask. Check defaults on any directory that will hold generated secrets.

## ACLs Across Filesystems and Tools

Not every tool preserves ACLs. A plain `cp` without `-p` or `-a` creates a new file with the default mode and no extended ACL. `tar` and `rsync` preserve ACLs only with the correct options, typically `--acls` for rsync and `--xattrs` where labels are involved. Backups that silently drop ACLs can change access control after a restore.

```bash
cp -a source.txt backup.txt
getfacl source.txt backup.txt
rsync -a --acls /srv/project/ /backup/project/
```

Network filesystems complicate matters further. NFSv4 uses a different ACL model with allow and deny entries, and Linux tools for POSIX ACLs do not interpret it correctly. Check the filesystem type with `findmnt -T` before assuming POSIX behaviour, as described in [[Filesystem-Types]] and [[Mounting]].

## How ACLs Interact with umask and Change Time

Creating a file in a directory with a default ACL involves two steps. The kernel first applies the process umask to the requested mode, then the filesystem applies the inherited ACL entries and computes the mask. This is why the resulting `ls -l` mode may not match what the umask alone predicts. The only reliable answer comes from `getfacl` after creation.

```bash
mkdir -p ~/lab-acl/inherit
setfacl -d -m u:alice:rw ~/lab-acl/inherit
umask 077
echo data > ~/lab-acl/inherit/new.txt
getfacl ~/lab-acl/inherit/new.txt
stat -c '%a %A %n' ~/lab-acl/inherit/new.txt
```

The file may show a restrictive mode in `ls -l` while the ACL grants alice access. The displayed group bits represent the mask, not a literal group entry. Once you see this, the plus sign in listings becomes a prompt to investigate rather than a mystery.

ACL changes also update the inode's change time but not its modification time, as described in [[Inodes]]. This helps in investigations: a file whose change time is recent but modification time is old had its metadata altered, which could include an ACL change. Record both times before modifying evidence.

## Troubleshooting ACL Problems

When a user can access a file that should be forbidden, check for an ACL first:

```bash
ls -l path
getfacl -p path
```

A named entry or a broad mask is the usual cause. Remove the entry with `setfacl -x` or reset the ACL with `setfacl -b`, then verify with `ls -l` and a test access.

When a legitimate user is denied access despite correct group membership, check the mask. A reduced mask silently limits every named entry, and `#effective` comments in `getfacl` reveal the problem. Restore with `setfacl -m m::rwx` or an appropriate `chmod g+` operation.

When new files lack the expected access, check the default ACL on the parent directory:

```bash
getfacl -p /srv/project
```

Default ACLs apply only at creation. Files that existed before the default was set are unaffected, so apply changes recursively with `setfacl -R` if you intend to update existing files. Test on a copy before doing this on a large tree.

When an operation reports "Operation not supported", the filesystem may not support ACLs. Check with `findmnt -T path` and consult [[Filesystem-Types]]. FAT32 and some network filesystems cannot store POSIX ACLs, so use mount options or the filesystem's native model instead.

## ACLs in Backup and Migration

Backups must preserve ACLs if access control is to survive a restore. Test the tools you use rather than assuming:

```bash
cp -a source.txt copy.txt
getfacl source.txt copy.txt
```

If both outputs match, the copy preserved the ACL. For directory trees, `rsync -a --acls` is the usual choice, and `--xattrs` is needed when SELinux labels must also be preserved. An archive tool that drops ACLs will silently weaken security after a restore, which is a common finding when migrating servers.

When migrating to a different filesystem, verify that ACL support exists and that the same model applies. Moving from ext4 to FAT32 loses ACLs and Unix ownership entirely, while moving to NFSv4 changes the ACL model. Plan the access-control mapping before the migration, and verify with `getfacl` afterwards.

## ACLs and the Principle of Least Surprise

ACLs are powerful because they let you express an exception without changing group membership. That power also makes them easy to overuse. A directory with dozens of named entries is hard to reason about, and a new administrator may not notice them in a listing. Before adding an ACL, ask whether a group already expresses the same access. If the answer is yes, adding the user to that group is simpler and more visible.

Use named entries when the access is genuinely exceptional, such as a contractor who needs read-only access to one directory for a limited time. Record the reason and set a review date. Remove entries when they are no longer needed:

```bash
setfacl -x u:contractor /srv/project
getfacl -p /srv/project
```

For temporary access, an ACL combined with a calendar reminder is safer than permanent group membership. The plus sign in `ls -l` makes the exception visible to anyone who knows what it means.

## Default ACLs and Directory Inheritance in Depth

A default ACL is inherited by new files and directories, but inheritance is not the same as copying. When a subdirectory is created, it receives a copy of the default ACL as its own access ACL and default ACL. When a file is created, the default ACL supplies entries that are then filtered by the requested mode and umask. The mask is recalculated to reflect the resulting entries.

```bash
mkdir -p ~/lab-acl/deep
setfacl -d -m g:team:rwx ~/lab-acl/deep
mkdir -p ~/lab-acl/deep/child
touch ~/lab-acl/deep/child/file.txt
getfacl -p ~/lab-acl/deep/child
getfacl -p ~/lab-acl/deep/child/file.txt
```

This shows that inheritance propagates through directories automatically. It also shows why a mistake in a top-level default ACL can affect an entire subtree created later. Test defaults on a small lab tree before applying them to a production share.

## ACLs in Access Reviews

An access review should include ACLs, not just group memberships. A user who left a team may still have a named entry that grants access. A group that was removed may still appear in an ACL by numeric ID.

```bash
getfacl -R -p /srv/project 2>/dev/null | grep '^user:' | sort -u
getfacl -R -p /srv/project 2>/dev/null | grep '^group:' | sort -u
```

Extract the entries, compare with the current roster, and remove anything that no longer has a purpose. Because ACLs can grant access outside the visible mode, skipping this step can leave a real security gap even when permissions look correct. See [[Filesystem-Security]] for how ACLs fit into a layered review.

## Summary

POSIX ACLs extend the owner, group, and other model with named user and group entries and a mask that limits their effective rights. `setfacl` sets entries, `getfacl` shows the true effective access, and a plus sign in `ls -l` signals that an ACL exists. Default ACLs propagate access to new files, while the mask interaction with `chmod` is a common source of mistakes. Because ACLs can hide access from a simple listing, they are an important part of both access control and security auditing.

## References

- [man page: acl(5)](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: setfacl(1)](https://man7.org/linux/man-pages/man1/setfacl.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: getfacl(1)](https://man7.org/linux/man-pages/man1/getfacl.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [POSIX.1e ACL documentation](https://www.suse.com/support/kb/doc/?id=000017047) — SUSE, current. Accessed 2026-11-25.
- [Red Hat Documentation — Access Control Lists](https://docs.redhat.com/) — Red Hat, current. Accessed 2026-11-25.
- [Linux Kernel Documentation — VFS](https://docs.kernel.org/filesystems/vfs.html) — The Linux Kernel Organization, current. Accessed 2026-11-25.
- [man page: xattr(7)](https://man7.org/linux/man-pages/man7/xattr.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
