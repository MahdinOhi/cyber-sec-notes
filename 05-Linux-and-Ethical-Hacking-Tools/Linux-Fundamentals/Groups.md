---
title: Linux Groups
aliases:
  - Unix Groups
  - Group Accounts
tags:
  - linux
  - identity
  - groups
  - access-control
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Linux Groups

> [!info]+ Key idea
>
> A Linux group is a named collection of users that acts as a unit for permission checks. Every file and directory belongs to one owning group, and the kernel grants access when the requesting process's group list contains that group, which makes groups the main tool for sharing files safely.

## Introduction and purpose

If users were the only unit of access control, sharing a file with a colleague would require giving that colleague your identity, which would destroy accountability. Groups solve this problem. A group is a label that can be attached to many accounts at once. When a file's group ownership is set to a particular group, every member of that group can be granted access without any of them sharing a password or a user account.

Consider a development team with five people who need to edit the same project directory. Without groups, an administrator would have to set permissions for each user individually, but the traditional Linux permission model only has one slots each for owner, group, and others. Groups let all five people be treated as "the group" for that directory. As people join or leave the team, the administrator changes group membership rather than touching file permissions, which is far easier to audit and maintain.

Groups also serve a second purpose: controlling access to system resources. On Debian-based systems, membership in the `sudo` group grants the ability to run commands as root through sudo. Membership in `adm` grants read access to many log files. Membership in `docker` effectively grants root-equivalent power because the Docker daemon socket is owned by root. These examples show that group membership is itself a privileged attribute that must be managed carefully.

Groups tie directly into [[Users]], [[GID]], [[passwd-File]], [[group-File]], and [[Filesystem-Permissions]].

## Primary and supplementary groups

Every user has exactly one primary group, recorded as the GID field in `/etc/passwd`. When a user creates a file, the file's group owner is normally the user's primary group. This is why many distributions use a user-private group scheme: when `alice` is created, a group also named `alice` is created and set as her primary group. Her new files are then owned by group `alice`, which by default contains only her, so no other user can read them unless permissions are changed.

In addition to the primary group, a user can belong to any number of supplementary groups, listed in `/etc/group`. These memberships do not affect the group owner of newly created files by default, but they do affect permission checks. When a process requests access to a file, the kernel compares the file's group owner against the process's full list of groups: primary plus supplementary.

It is important to understand that the group list is captured when a session starts. If an administrator adds a running user to a new group, that user will not see the new membership in their current session. They must log out and back in, or start a new session with a tool such as `newgrp` or `sg`. This surprises many learners, who add themselves to `docker` and then wonder why `docker ps` still fails until they reboot.

```bash
id alice
groups alice
```

Illustrative output:

```text
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),100(users)
alice : alice sudo users
```

The first group in `id` output after `gid=` is the primary group; the rest are supplementary.

## Group records and the group file

Groups are defined in `/etc/group` and, for group passwords, `/etc/gshadow`. Each line in `/etc/group` has four colon-separated fields:

```text
group_name:password_placeholder:GID:member_list
```

For example:

```text
developers:x:1002:alice,bob,carol
```

The fields are the group name, a password placeholder (almost always `x` because group passwords are rarely used), the numeric group ID, and a comma-separated list of supplementary members. Note that the member list does not include users for whom this is the primary group. That relationship is stored in `/etc/passwd` instead. Consequently, to find all members of a group you must consider both files, which is one reason [[GID]] and [[group-File]] are separate notes.

Group passwords are a legacy feature stored in `/etc/gshadow`. They once allowed a user to temporarily join a group with `newgrp` by entering a password. In practice they are seldom used because they create a shared secret that is hard to rotate. Do not confuse a group password with a user password. The full format is described in [[group-File]].

## Practical: managing and inspecting groups

The following commands assume Ubuntu 24.04 or Kali 2025.x. All output shown is illustrative.

To list all groups:

```bash
getent group
```

`getent` is preferred over `cat /etc/group` because it honours NSS and includes directory-service groups.

To create a group:

```bash
sudo groupadd developers
```

By default `groupadd` picks the next free GID above the system range. To choose a specific GID, use `groupadd -g 1500 developers`. A GID must be unique; attempting to reuse one produces an error such as "groupadd: GID '1500' already exists".

To add a user to a group:

```bash
sudo usermod -aG developers alice
```

The `-a` (append) flag is critical. Without it, `usermod -G developers alice` replaces alice's entire supplementary group list with just `developers`, which can silently remove her from `sudo` and lock her out of administrative access. This is one of the most common and damaging mistakes in Linux administration. A safer alternative on Debian systems is `adduser alice developers`, which appends by design.

To remove a user from a group, `gpasswd -d` is clearer than reconstructing the list:

```bash
sudo gpasswd -d alice developers
```

To change a file's group owner:

```bash
sudo chgrp developers /srv/project
```

`chgrp` changes only the group. To change owner and group together, use `chown alice:developers /srv/project`. The colon form is the common idiom.

To see which groups a file belongs to and what permissions they carry:

```bash
ls -l /srv/project
```

Illustrative output:

```text
drwxrws--- 2 alice developers 4096 Nov 24 10:15 /srv/project
```

Here the `s` in the groupexecute position is the setgid bit, which makes new files inside the directory inherit the `developers` group. This is a key technique for shared directories and is explained in [[SGID]].

To temporarily work with a different primary group:

```bash
newgrp developers
```

`newgrp` starts a subshell whose primary group is `developers`, provided the user is a member. Files created in that shell get `developers` as their group owner. Type `exit` to return.

## Directory access and the execute bit on groups

A subtle but essential point: for a directory, the execute bit means the ability to traverse it, that is, to access files inside by name. If a directory is owned by group `developers` with mode `750`, members can list and traverse it, while others have no access. If the mode is `740`, group members can list names but cannot traverse into subdirectories or open files, which is a common misconfiguration. The distinction between read and execute on directories is covered in [[Filesystem-Permissions]].

When several users need to collaborate, combining setgid on the directory with a permissive umask is the standard pattern:

```bash
sudo mkdir /srv/project
sudo chgrp developers /srv/project
sudo chmod 2775 /srv/project
```

The leading `2` sets the setgid bit. With `2775`, group members can create and modify files, and new files inherit the `developers` group. Each user still needs an appropriate umask so that colleagues can write to the resulting files; see [[Umask]].

## Security analysis

Groups are a privilege carrier, so group membership is a prime target for attackers. The security questions to ask are:

- Which groups grant power? On Debian, `sudo` and `adm`. On RHEL, `wheel`. `docker` is root-equivalent on any distribution. Groups such as `lxd`, `disk`, and `shadow` are also sensitive.
- Who is a member? Membership should be reviewed against an authorized list.
- Can membership be escalated? If a user can write to a group-owned configuration file or can invoke a setgid binary owned by a privileged group, they may gain unauthorized access.

A classic privilege-escalation pattern is a user who is a member of `docker`. The Docker socket `/var/run/docker.sock` is owned by root and group `docker`, and whoever can talk to the daemon can mount the host filesystem into a container and read or modify any file. Thus `docker` membership is effectively root. Detection is simple: `getent group docker`. Remediation is to remove unnecessary members and treat the group as equivalent to sudo. This and other misconfigurations are surveyed in [[Privilege-Escalation-Misconfigurations]].

Another concern is the `adm` group on Ubuntu, whose members can read many logs in `/var/log` such as `auth.log` and `syslog`. Log access is sensitive because logs may contain usernames, source addresses, and session tokens.

Orphaned groups are a lower but real risk. When a project ends, its group often remains with stale members. While it grants no power by itself, it indicates weak lifecycle management.

Detection commands:

```bash
getent group sudo wheel adm docker 2>/dev/null
awk -F: '$3 >= 1000 {print $1, $3}' /etc/group
```

The first command prints the membership of security-sensitive groups, suppressing errors for groups that do not exist on the distribution. The second lists non-system groups.

## Advanced: groups in directories and containers

In enterprise environments, group membership is usually delivered by a directory service through SSSD rather than stored locally. `getent group` still works because NSS abstracts the source. The cache used by SSSD means membership changes in the directory may take time to appear locally; `sss_cache -E` flushes the cache on many systems.

Group membership is captured at login into a structure called the supplementary group set, stored in the process credentials. A running process cannot normally add to this set unless it has the CAP_SETGID capability. Tools such as `sudo` deliberately rebuild the credential set when switching users, which is why `sudo -u alice id` shows alice's groups rather than yours.

In containers, groups are numeric just like users, but the mapping may be shifted by user namespaces. A file owned by group 0 inside a container might correspond to a non-root group on the host. This matters when mounting host directories into containers and is documented further in the user namespaces material referenced from [[Users]].

There is also a historical distinction between a group's "members" list in `/etc/group` and the primary group of users. Tools that only parse the member list will miss users whose primary group is the one in question. Always resolve both sources when auditing, and prefer `getent` plus `id` over manual file parsing.

## Worked example: a least-privilege group structure

To make the ideas concrete, consider a small organization with three teams: developers, operations, and auditors. A sound group design gives each team exactly the access it needs and no more.

The developers need to share source files in `/srv/dev`. They get a group `devteam` with a shared directory that has the setgid bit so new files inherit the group. The operations team needs to restart services and read system logs. On Ubuntu, membership in `sudo` would give far too much power, so instead a custom group `ops` is given narrow sudo rules for specific service commands through `/etc/sudoers.d/ops`. The auditors need read-only access to logs, which on Debian can be achieved with membership in `adm`, but if that is too broad, an ACL on the specific log directory is preferable.

```bash
sudo groupadd devteam
sudo groupadd ops
sudo usermod -aG devteam alice
sudo usermod -aG ops bob
sudo mkdir -p /srv/dev
sudo chgrp devteam /srv/dev
sudo chmod 2770 /srv/dev
```

The resulting access is deliberate. Alice can work in `/srv/dev` but cannot restart services. Bob can restart services but cannot read the source directory. Carol, the auditor, can read logs but cannot modify them. Each permission is traceable to a group membership, which makes review straightforward.

This design also makes offboarding simple. When alice leaves, removing her from `devteam` with `gpasswd -d` immediately removes her file access on the next login, and deleting her account leaves files owned by her UID that can be reassigned. The whole process is auditable through the audit rule shown earlier.

## Group membership and the sudoers file

On Debian-based systems, the predefined group `sudo` is granted broad privileges by a line in the default sudoers file:

```text
%sudo   ALL=(ALL:ALL) ALL
```

The percent sign means "members of the group sudo". This single line is why adding a user to `sudo` is equivalent to granting full administrator rights. On RHEL-based systems the equivalent group is `wheel`, with a similar line that is often commented out by default. The syntax and safety rules for editing this file are explained in [[sudoers-File]] and [[Sudo]].

Never add a user to `sudo` merely to let them run one command. Create a dedicated group with a narrow rule instead. This is a direct application of least privilege and is one of the most valuable habits in Linux administration.

## Historical perspective

Groups were present in early Unix and were originally intended to support sharing on multi-user time-sharing systems. The original design had a single group per user, which is why the primary GID still lives in the passwd file. Supplementary groups were added later as systems grew more complex and users needed to belong to several projects at once. The legacy of that evolution is visible today in the split between `/etc/passwd` and `/etc/group` and in the fact that group membership requires a new login session to take effect.

## Relationship to permissions and ACLs

Groups interact with the standard permission model in a precise way. The group class of a file's mode bits applies to the file's owning group and to any process that has that GID in its credential set. The `setfacl` command can add named group entries that grant access to other groups without changing ownership, which is helpful when a resource must be shared with more than one team. See [[ACLs]] for the full mechanism. When troubleshooting, `getfacl` reveals named entries and the effective mask that `ls -l` hides, so it should be part of any group-access investigation.

It is also worth remembering that mandatory access control can deny access even when group permissions allow it. SELinux and AppArmor policies are enforced after the discretionary checks, so a correct group setup is necessary but not always sufficient. These systems are introduced in [[SELinux]] and [[AppArmor]].

## Common mistakes and misconceptions

Thinking that adding a user to a group takes effect immediately in their open session is wrong. They need a new login session.

Using `usermod -G` without `-a` replaces the supplementary list and can remove administrative access. Always use `-aG`.

Assuming a shared group password is a secure way to grant temporary membership is wrong. It creates a shared secret and is rarely audited.

Assuming the `group` field of a file is just a label with no security effect is wrong. It is one of the three permission classes the kernel checks.

## Summary

Groups turn individual users into manageable teams and are the mechanism behind shared file access and many privilege grants. Every process carries a group list, every file has a group owner, and the kernel compares them on each access. Managing groups carefully, especially the privileged ones, is a core administrative and defensive skill.

## References

- [group(5) — Linux manual page](https://man7.org/linux/man-pages/man5/group.5.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [gpasswd(1) — Linux manual page](https://man7.org/linux/man-pages/man1/gpasswd.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [Ubuntu Server documentation — Users and groups](https://documentation.ubuntu.com/server/how-to/security/users-and-groups/) — Canonical, current. Accessed 2026-11-25.
- [Red Hat Enterprise Linux 9 documentation — Managing users and groups](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/configuring_basic_system_settings/managing-users-and-groups) — Red Hat, current. Accessed 2026-11-25.
- [Docker documentation — Docker daemon socket and security](https://docs.docker.com/engine/security/) — Docker, current. Accessed 2026-11-25.
- [Linux Users and Groups — ArchWiki](https://wiki.archlinux.org/title/Users_and_groups) — Arch Linux community, current. Accessed 2026-11-25.
