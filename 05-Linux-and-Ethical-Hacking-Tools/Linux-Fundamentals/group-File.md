---
title: The /etc/group File
aliases:
  - group File
  - /etc/group
tags:
  - linux
  - identity
  - configuration
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# The /etc/group File

> [!info]+ Key idea
>
> `/etc/group` is the local database that maps group names to numeric GIDs and lists each group's supplementary members. Together with the primary GID stored in `/etc/passwd`, it defines the group memberships that the kernel uses for permission checks.

## Introduction and purpose

Where `/etc/passwd` holds user accounts, `/etc/group` holds group accounts. Each line defines a group with a name, a numeric identifier, and a list of members. The file is world-readable, like `/etc/passwd`, because tools need to translate GIDs into names and enumerate memberships. Group passwords are stored separately in `/etc/gshadow`, which is root-only, following the same separation of secrets principle described in [[shadow-File]].

The file exists because the kernel works with numbers. A process's credentials contain a primary GID and a list of supplementary GIDs, and file metadata contains a GID for the group owner. The strings that humans see are resolved through `/etc/group` and any directory service configured through NSS. This is why the numeric [[GID]] is the real identity and the name is a convenience.

The group file matters in cybersecurity because group membership is a privilege. Membership in `sudo` or `wheel` grants administrative access, membership in `docker` is effectively root, and membership in `adm` grants log access. Auditing `/etc/group` is therefore a standard part of privilege review. The file connects to [[Groups]], [[GID]], and [[passwd-File]], and its companion for group passwords is described in the section on gshadow below.

## Field format

Each line has four colon-separated fields:

```text
group_name:password_placeholder:GID:member_list
```

A representative line:

```text
developers:x:1002:alice,bob,carol
```

The fields are:

- group_name: the name of the group, usually lowercase. It must be unique and conventionally contains no spaces.
- password_placeholder: almost always `x`, meaning the group password is in `/etc/gshadow`. An empty field means no group password. Group passwords are a legacy feature and are rarely used.
- GID: the numeric group ID described in [[GID]]. The kernel uses this number, not the name.
- member_list: a comma-separated list of usernames who have this group as a supplementary group. Crucially, users whose primary GID equals this GID are not listed here; that relationship is stored in their passwd entries.

A system group line may look like:

```text
sudo:x:27:alice,bob
```

Here the group `sudo` has GID 27 and two supplementary members. On Ubuntu, members of this group are granted full sudo privileges by a rule in `/etc/sudoers`, as explained in [[sudoers-File]].

A line with an empty member list:

```text
games:x:5:
```

This group exists and has a GID but no supplementary members. It may still have files owned by it from historical use.

## The primary-versus-supplementary distinction

This is the single most misunderstood aspect of `/etc/group`. A user's primary group is recorded as the GID field in `/etc/passwd`, not in `/etc/group`. The member list in `/etc/group` contains only supplementary memberships. Therefore, to find every user in a group you must check two places: the member list here, and the passwd entries whose GID matches.

For example, if alice has primary GID 1000 and the group `alice` has GID 1000 with an empty member list, alice is still a member of group `alice` through her primary GID. Tools such as `id` merge both sources:

```bash
id alice
```

Illustrative output:

```text
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),100(users)
```

The `gid=1000(alice)` part comes from `/etc/passwd`, and `27(sudo)` and `100(users)` come from the member lists in `/etc/group`.

To reproduce this manually, combine the two files:

```bash
awk -F: '$4 == 1002 {print $1}' /etc/passwd
getent group developers
```

The first finds users whose primary GID is 1002; the second lists supplementary members of `developers`.

## Practical: reading and managing the file

The following assumes Ubuntu 24.04 or Kali 2025.x. Output is illustrative.

To view all groups with their GIDs:

```bash
getent group | cut -d: -f1,3
```

`getent` honours NSS, so this includes directory-service groups on a domain-joined machine. Reading the file with `cat` would miss those.

To look up one group:

```bash
getent group sudo
```

Illustrative output:

```text
sudo:x:27:alice,bob
```

To find which groups a user is in:

```bash
groups alice
id -Gn alice
```

Both produce a list of group names. `id -Gn` is more convenient in scripts where you may also want numeric IDs with `id -G`.

To create a group:

```bash
sudo groupadd developers
```

To create a group with a specific GID:

```bash
sudo groupadd -g 1500 researchers
```

The GID must be unique. Attempting to reuse one gives "groupadd: GID already exists".

To add a member:

```bash
sudo gpasswd -a alice developers
```

Alternatively `usermod -aG developers alice` appends the group to alice's supplementary list. Remember that adding a user to a group does not affect their existing login sessions; a new session is required.

To remove a member:

```bash
sudo gpasswd -d alice developers
```

To delete a group:

```bash
sudo groupdel developers
```

Deletion fails if the group is the primary group of any user. You must change those users' primary GIDs first. Files owned by the group are not deleted, but they become owned by an orphaned GID, which is why `find -nogroup` is a useful cleanup command.

To edit the file safely:

```bash
sudo vigr
```

`vigr` locks the file and checks syntax before saving. Direct editing with a general-purpose editor risks corruption. For group passwords, use `gpasswd` rather than editing `/etc/gshadow` by hand.

> [!warning]+ Authorized use only
>
> Group changes should be made only on a local lab VM or an authorized system. A malformed group file can break login and permission resolution. Take a snapshot, keep a root shell open, and use dummy accounts only.

## Group passwords and gshadow

The `/etc/gshadow` file holds group password hashes and administrators for each group. Its format is:

```text
group_name:password:administrators:members
```

For example:

```text
developers:!:alice:alice,bob,carol
```

A password of `!` means no group password is set. Group passwords were once used with `newgrp` to let a user temporarily join a group by entering a shared secret. In practice, shared group passwords are poor security because the secret is hard to rotate and hard to attribute, so most systems leave them unset. Modern workflows add users to the group directly or use sudo for controlled elevation. Group passwords are therefore a legacy feature to be aware of rather than one to deploy.

## Security analysis

The group file is a map of privilege. Attack patterns include:

- Adding a user to `sudo`, `wheel`, `docker`, `adm`, `disk`, or `lxd` to grant or expand access. `docker` and `disk` are effectively root-equivalent.
- Creating a group with a GID of 0, which makes its members effectively root for group-owned resources.
- Modifying the member list of a group that owns sensitive files.
- Leaving stale members in groups after a role change, which violates least privilege.

Detection commands:

```bash
getent group sudo wheel adm docker disk lxd 2>/dev/null
awk -F: '$3 == 0 {print $1}' /etc/group
ls -l /etc/group /etc/gshadow
grep -R '^docker:' /etc/group
```

The first shows the membership of sensitive groups. The second finds any group with GID 0. The third verifies that the files are owned by root and not writable by ordinary users; `/etc/group` is normally mode 644 and `/etc/gshadow` mode 640 or 600. The fourth is a direct check of the Docker group.

Remediation for excessive membership is to remove users with `gpasswd -d` and review the corresponding sudo rules in `/etc/sudoers.d`. Remediation for a GID 0 group is to investigate it as a persistence indicator. File-integrity monitoring on `/etc/group` and `/etc/gshadow` gives detection of unauthorized changes, and audit rules can record writes in real time. [[Privilege-Escalation-Misconfigurations]] surveys these and related issues.

## Advanced: NSS and directory-backed groups

On enterprise systems, group membership often comes from LDAP or Active Directory through SSSD. `getent group` still works because NSS abstracts the source, but `grep /etc/group` does not. Audits must use `getent` to be complete.

SSSD caches group membership locally, so changes in the directory may take time to appear. The `sss_cache -E` command flushes the cache on many systems. Nested groups, where one group is a member of another, are supported by some directory services but not representable in the simple member list of `/etc/group`, which is why `getent` and `id` are the authoritative way to compute effective membership.

Large group memberships can cause problems. The kernel's supplementary group list has a finite size, historically 16 entries, though modern systems support more. NFS in particular can behave badly when a user belongs to many groups, because the client must send the entire list in each request. Some environments therefore use ACLs on a small set of groups instead of many overlapping memberships.

In containers, group names inside the image may map to different numeric GIDs on the host, especially with user namespaces or idmapped mounts. When investigating a permission problem that involves a bind-mounted directory, compare the GID numbers on both sides rather than relying on names.

## Historical background

Groups were part of Unix from its early years, originally as a single group per user recorded alongside the account. Supplementary groups were added later as shared projects became common, which is why the primary group still lives in the passwd file while supplementary memberships live in the group file. The two-file design is a historical layering rather than a deliberate separation of concerns, and it is the root cause of most confusion about group membership.

The group password mechanism is another relic. In early systems, `newgrp` could be used with a group password to temporarily change the primary group, a useful feature when users had only one group. Once supplementary groups existed, the need largely disappeared, and group passwords are now rarely configured. The `gshadow` file remains because the format is still supported, but most entries have a `!` in the password field.

On modern systems, directory services have largely replaced local group files for enterprise users. Nevertheless, local groups remain important for system roles such as `sudo`, `adm`, `docker`, and `cdrom`, so understanding the file is still essential even on domain-joined hosts.

## A worked membership-resolution example

Suppose an auditor wants to know every effective member of the group `developers`, which has GID 1002. The correct procedure combines several sources.

First, find users whose primary GID is 1002:

```bash
awk -F: '$4 == 1002 {print $1}' /etc/passwd
```

Second, find supplementary members from the group database:

```bash
getent group developers
```

Illustrative output:

```text
developers:x:1002:alice,bob
```

Third, confirm with the authoritative per-user view:

```bash
id alice
id bob
id carol
```

If carol's `id` output includes `developers` but the group member list does not, then developers is carol's primary group and she appeared in the first step. If a user appears in `getent group` but their `id` output does not show it, their session predates the membership change and must be restarted. This three-step method avoids the common error of reading only the member list and missing primary members.

## Common group-file errors

`groupadd: GID '1002' already exists` means the chosen numeric ID is taken. Use `getent group 1002` to see which group holds it.

`groupdel: cannot remove the primary group of user 'alice'` means you must change alice's primary group before deleting this one. Use `usermod -g <newgroup> alice`.

A file showing a numeric group owner where a name should be indicates the GID has no group entry. The `find -nogroup` command locates such files, and `chgrp` fixes them.

`grpck` reports inconsistencies such as duplicate GIDs or malformed member lists. Run it with root privileges after manual edits or during an audit.

## Relationship to files and permissions

The group file is only useful because files carry a GID. When a file is created, its group owner is normally the creator's primary group, or the group of a setgid parent directory. The mode bits then grant read, write, and execute rights to that group. Changing group membership therefore changes which files a user can access, without changing any file metadata. This indirection is what makes groups a scalable access-control tool.

Access control lists extend this model by allowing named groups in addition to the owning group. A file could be owned by group `developers` but also grant read access to group `auditors` through an ACL. The `getfacl` command reveals these entries, which `ls -l` hides behind a plus sign in the mode string. When a group permission problem seems inexplicable, checking for an ACL is the next step; see [[ACLs]].

Mandatory access control adds a further layer. SELinux and AppArmor can deny an access even when the group bits allow it, so group membership is necessary but not always sufficient. These systems are introduced in [[SELinux]] and [[AppArmor]].

## Common mistakes and misconceptions

Assuming the member list includes users whose primary group is this group is wrong; it does not.

Using `usermod -G` without `-a` replaces the supplementary list and can remove access unexpectedly.

Assuming group membership takes effect in an already-running session is wrong; a new login is needed.

Treating group passwords as a modern access-control tool is misguided; they are legacy and rarely used.

Using `grep` rather than `getent` on a domain-joined host gives an incomplete answer.

## Group files and NSS ordering

The group file is only one source of group data. The Name Service Switch configuration in `/etc/nsswitch.conf` decides the order in which sources are consulted:

```bash
grep '^group:' /etc/nsswitch.conf
```

Illustrative output:

```text
group:          files systemd sss
```

This means local files first, then the systemd group database, then SSSD for directory-service groups. `getent group` honours this order, while `grep /etc/group` does not. On a domain-joined machine, an audit based solely on the file will miss groups that grant access. [[GID]] and [[Groups]] explain the numeric identity and membership model.

Systemd's dynamic group database is another source that surprises administrators. Service-specific groups can be allocated with GIDs above 60000 and stored under `/var/lib/systemd`, so a GID may resolve without any entry in `/etc/group`. `getent group <gid>` resolves it correctly. [[passwd-File]] notes the analogous issue for users.

## Group file integrity and permissions

The group file is world-readable by design, because tools need to resolve GIDs to names. It must not be world-writable, because any user could then add themselves to `sudo` or another privileged group. Verify with:

```bash
stat -c '%a %U %G %n' /etc/group /etc/gshadow
```

Illustrative output:

```text
644 root root /etc/group
640 root shadow /etc/gshadow
```

Modes may vary slightly by distribution, but neither file should be writable by ordinary users. An audit rule that watches `/etc/group` for writes, as shown in [[Group-Management]], provides detection. [[Audit-Framework]] covers the logging configuration.

Consistency checks with `grpck` catch duplicate GIDs and malformed member lists:

```bash
sudo grpck
```

Run it after any manual edit or during a periodic audit. Silent output means no problems were found. An inconsistent group database can cause login failures and incorrect permission decisions, so fixing it promptly matters.

## Group names and rename side effects

Renaming a group with `groupmod -n` leaves the GID unchanged, so file ownership remains correct. However, every configuration reference to the old name breaks. Sudoers rules using `%groupname`, application configuration, and file ACLs that name the group are all affected. Before renaming, search for references:

```bash
grep -R 'developers' /etc/sudoers /etc/sudoers.d/ /etc/ 2>/dev/null | head -20
```

Illustrative output lists the places where the name appears. After renaming, update each reference and re-run checks. `sudo -l -U alice` confirms that sudo rules still apply as intended. [[sudoers-File]] explains group-based rules, and [[ACLs]] covers named group entries in access control lists.

Changing a GID is more disruptive than renaming. Files keep the old numeric owner, so they must be reassigned with `find -gid` and `chgrp`, as described in [[Group-Management]]. Where possible, keep GIDs stable and change names instead.
## Summary

`/etc/group` is the four-field local group database that maps names to GIDs and lists supplementary members. Because the kernel works with GIDs and primary membership lives in `/etc/passwd`, correct interpretation requires both files. Auditing group membership, especially for privileged groups, is a core defensive practice.

## References

- [group(5) — Linux manual page](https://man7.org/linux/man-pages/man5/group.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [gshadow(5) — Linux manual page](https://man7.org/linux/man-pages/man5/gshadow.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [gpasswd(1) — Linux manual page](https://man7.org/linux/man-pages/man1/gpasswd.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [vigr(8) — Linux manual page](https://man7.org/linux/man-pages/man8/vigr.8.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Red Hat Enterprise Linux 9 documentation — Managing users and groups](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-users-and-groups) — Red Hat, current. Accessed 2026-11-25.
- [Linux Users and Groups — ArchWiki](https://wiki.archlinux.org/title/Users_and_groups) — Arch Linux community, current. Accessed 2026-11-25.
