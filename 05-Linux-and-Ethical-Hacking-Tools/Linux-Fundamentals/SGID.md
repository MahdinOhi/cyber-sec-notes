---
title: SGID
aliases:
  - Setgid
  - Set Group ID
  - setgid bit
  - chmod g+s
tags:
  - linux
  - filesystem
  - permissions
  - privilege-escalation
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# SGID

> [!info]+ Key idea
>
> The setgid bit makes an executable run with its file's group identity and makes new files in a directory inherit that directory's group. It supports collaboration and group-scoped privileges, but a flawed setgid program can grant group-level access to an attacker.

## Introduction

Setgid, short for set group ID, is one of the three special permissions introduced in [[Special-Permissions]]. It has two distinct effects depending on whether it is applied to a file or a directory:

- On an executable file, it changes the effective group ID of the process to the file's owning group.
- On a directory, it makes newly created files and subdirectories inherit the directory's group instead of the creator's primary group.

The directory behaviour is extremely common in shared project directories and is one of the practical foundations of collaborative work on Linux. The file behaviour is less common than setuid but still security-relevant, because group membership often controls access to shared data, devices, or privileged functions.

This note explains both effects, how to set and audit the bit, how it differs from setuid, and what risks it carries. It builds on [[Ownership]], [[Filesystem-Permissions]], and [[SUID]].

> [!warning]+ Authorized lab only
>
> Practise only in a disposable virtual machine with dummy files and accounts. Never add setgid to system binaries or shared production directories, and always pair a risk discussion with a detection and remediation step.

## Setgid on Files

When an executable with the setgid bit runs, the kernel sets the process's effective group ID to the file's owning group. The real group ID remains that of the caller, just as real and effective user IDs differ for setuid programs. The process can then access files and devices that the group is permitted to use, even if the caller is not a member of that group.

Inspect the identity fields:

```bash
grep '^Gid' /proc/self/status
```

The four numbers are real, effective, saved set-group, and filesystem group ID. The `Gid` line parallels the `Uid` line described in [[SUID]] and [[proc-directory]].

Historically, setgid was used for programs that needed access to a protected group resource. For example, a game might need to write a shared high-score file owned by a games group, or a tool might need to read data restricted to a specific group. Today, many such uses have been replaced by sudo rules or capabilities, but setgid files still exist in distributions.

A setgid file appears with an `s` in the group execute position, such as `-rwxr-sr-x`, and its octal mode begins with `2`, such as `2755`.

## Setgid on Directories

The directory effect is the one you will use most. When a directory has the setgid bit, new entries inherit its group. This solves a common collaboration problem: without it, a file created by alice belongs to alice's primary group, and bob in a different primary group may not be able to edit it even if both are in a shared project group.

Set up a shared directory in a lab:

```bash
sudo groupadd projectgroup 2>/dev/null
sudo usermod -aG projectgroup "$(whoami)"
sudo mkdir -p /srv/project
sudo chgrp projectgroup /srv/project
sudo chmod 2775 /srv/project
stat -c '%a %A %U %G %n' /srv/project
newgrp projectgroup
touch /srv/project/alice-file.txt
stat -c '%U %G %a %n' /srv/project/alice-file.txt
```

The file's group should be `projectgroup`, inherited from the directory. A group member can then work on it if the mode allows group write, typically with a umask of `002` so group-write is preserved. See [[Umask]] for the calculation.

Without the setgid bit, the file would inherit the creator's primary group, which might be a personal group such as `alice`, and collaboration would require manual `chgrp` calls. The setgid bit automates that.

> [!note]+ Setgid versus default ACL
>
> A default ACL, described in [[ACLs]], can also make a shared directory work by granting group access to new files. Setgid controls inherited group ownership; a default ACL controls inherited permissions. Many well-designed shared directories use both.

## Setting and Removing the Setgid Bit

Symbolic form:

```bash
chmod g+s program
chmod g+s directory
chmod g-s program
```

Octal form:

```bash
chmod 2755 program
chmod 2775 directory
chmod 0755 program
```

The symbolic form is safer when you only want to change the special bit, because octal sets the whole mode. Verify with:

```bash
stat -c '%a %A %U %G %n' program directory
```

Check the uppercase `S` case: if the group execute bit is not set, the listing shows `S` instead of `s`. For a directory, group members need execute permission to traverse it, so `S` usually indicates a mistake.

## Finding Setgid Files and Directories

Use `find -perm` with the setgid value:

```bash
sudo find / -xdev -type f -perm -2000 -printf '%m %u %g %p\n' 2>/dev/null | sort -k4
```

Add setuid files in a combined audit:

```bash
sudo find / -xdev -type f \( -perm -4000 -o -perm -2000 \) -printf '%m %u %g %p\n' 2>/dev/null | sort -k4
```

Find setgid directories specifically:

```bash
sudo find / -xdev -type d -perm -2000 -printf '%m %u %g %p\n' 2>/dev/null | sort -k4
```

Find setgid files writable by group or others, which is especially dangerous:

```bash
sudo find / -xdev -type f -perm -2000 -perm /022 -printf '%m %u %g %p\n' 2>/dev/null
```

Verify package ownership:

```bash
dpkg -S /path/to/setgid-file
sudo debsums /path/to/setgid-file
```

A setgid file with no owning package deserves investigation, just as with setuid files. See [[SUID]] for the full triage workflow.

> [!warning]+ Audit within scope
>
> System-wide scans should be run only on machines you own or are authorised to assess. Use `-xdev` to avoid virtual filesystems, and store output securely.

## Security Analysis

Setgid has two separate risk profiles.

### Risks on files

- Group privilege escalation. A flaw in a setgid program can give an attacker access to a group's resources, such as shared data or a device. The impact is bounded by what that group can do, which may still be significant.
- Environment and path attacks. Like setuid programs, setgid programs that trust environment variables, predictable paths, or user-controlled input can be manipulated. See [[SUID]] for the categories.
- Writable setgid files. If a setgid file is writable by a group or everyone, that group can replace it with code that runs with the privileged group identity. This is a critical finding.
- Combined setuid and setgid. A file with mode `6755` runs with both the owner's user identity and the group's identity. This is legitimate only in carefully reviewed cases and deserves close scrutiny in an audit.

### Risks on directories

- Unexpected group inheritance. A directory with setgid gives new files a group that may grant access to more people than intended. Review who is in that group.
- Group-write exposure. If the directory and inherited files are group-writable, any group member can modify or delete files created by others. This is often intended for collaboration but can be abused.
- Sticky bit interaction. The sticky bit, described in [[Sticky-Bit]], restricts deletion in a directory. Combining setgid and sticky, such as mode `3775`, gives group inheritance plus owner-only deletion, which can be a reasonable design for a shared drop box.

Detection engineering includes baselines of setgid files, alerts on new setgid bits, checks for writable setgid binaries, and review of shared directories with group-write access. Remediation includes removing unnecessary bits, correcting group memberships, tightening modes, and replacing setgid files with capabilities or sudo where feasible.

## Practical: A Safe Collaboration Lab

The following exercise is safe in a disposable VM and demonstrates the intended use of setgid directories.

```bash
sudo groupadd devteam 2>/dev/null
sudo useradd -m -G devteam dev1 2>/dev/null
sudo useradd -m -G devteam dev2 2>/dev/null
sudo mkdir -p /srv/devshare
sudo chgrp devteam /srv/devshare
sudo chmod 2775 /srv/devshare
sudo -u dev1 bash -c 'umask 002; echo hello > /srv/devshare/dev1.txt'
sudo -u dev2 bash -c 'echo more >> /srv/devshare/dev1.txt'
stat -c '%U %G %a %n' /srv/devshare/dev1.txt
cat /srv/devshare/dev1.txt
```

The setgid bit ensures the file belongs to `devteam`, and the umask of `002` preserves group-write permission so dev2 can append. This demonstrates why setgid, umask, and group membership work together.

Clean up with:

```bash
sudo userdel -r dev1
sudo userdel -r dev2
sudo groupdel devteam
sudo rm -rf /srv/devshare
```

Only run the cleanup on the lab VM, and confirm the paths before removing them.

## Advanced Topics

### Saved set-group ID

Setgid programs have a saved set-group ID that lets them switch between the caller's group and the file's group. This supports the same least-privilege pattern as the saved set-user ID described in [[SUID]]. A well-written program performs ordinary work as the caller and raises group privileges only for the specific operation.

### Setgid in the VFS permission check

When a process accesses a file, the VFS compares the effective group ID and supplementary groups with the file's group, as described in [[Filesystem-Permissions]]. A setgid program changes the effective group ID, which can change which permission class applies. Mandatory access controls such as SELinux are evaluated separately.

### Setgid on network filesystems

NFS and other network filesystems may implement setgid semantics differently, especially around group inheritance for new files. Check behaviour on the target filesystem rather than assuming local ext4 semantics. See [[Filesystem-Types]] and [[Mounting]].

### Setgid and file capabilities

File capabilities, described in `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/`, can replace some setgid uses with narrower grants. Changing ownership can clear capabilities, so order operations carefully. Inspect capabilities with `getcap`.

## Common Misconceptions

- "Setgid only affects group inheritance." It also changes execution identity on files.
- "A setgid directory makes files group-writable." It sets group ownership; permissions come from the mode, umask, and ACLs.
- "Setgid is as powerful as setuid." It grants group privileges rather than user privileges, which may be less or more powerful depending on the group.
- "Linux ignores setgid on scripts." This is true in the same way as setuid on scripts; interpreted scripts do not receive the privilege.

## Group Identity in Practice

Understanding setgid requires understanding how groups work on Linux. A process has an effective group ID and a list of supplementary group IDs. File access uses the effective group ID and the supplementary groups when matching the group class, as described in [[Ownership]]. A setgid executable changes the effective group ID to the file's owning group, which can grant access to resources owned by that group even if the caller is not a member.

This is less common today than setuid, but it still appears. Consider a tool that updates a shared database owned by a service group. Instead of making the tool setuid root, the administrator can make it setgid to that group. The tool gains exactly the group access it needs and nothing more, which is a smaller privilege than full root.

```bash
id
grep '^Gid' /proc/self/status
stat -c '%a %U %G %n' /path/to/setgid-tool
```

The four values in `Gid` are real, effective, saved set-group, and filesystem group ID, paralleling the user IDs described in [[SUID]]. A well-written setgid program switches between the real and effective group using the saved set-group ID, limiting the time it spends with elevated group privileges.

## Worked Example: A Research Data Directory

A research team wants every new data file to be readable and writable by all members, regardless of each person's primary group. The setgid directory mechanism is designed for this. The following lab setup shows the complete pattern.

```bash
sudo groupadd research 2>/dev/null
sudo useradd -m -G research researcher1 2>/dev/null
sudo useradd -m -G research researcher2 2>/dev/null
sudo mkdir -p /srv/research
sudo chgrp research /srv/research
sudo chmod 2775 /srv/research
sudo setfacl -d -m g:research:rwx /srv/research
sudo -u researcher1 bash -c 'umask 002; echo dataset > /srv/research/data1.txt'
sudo -u researcher2 bash -c 'echo more >> /srv/research/data1.txt'
getfacl -p /srv/research/data1.txt
stat -c '%a %U %G %n' /srv/research/data1.txt
```

Three mechanisms combine. The setgid bit makes the file's group `research`. The umask of `002` preserves group-write permission on newly created files. The default ACL ensures that even if a user has a stricter personal umask, inherited entries grant the group access. The result is a file that any researcher can edit.

Now demonstrate what happens without setgid:

```bash
sudo mkdir -p /srv/research-plain
sudo chgrp research /srv/research-plain
sudo chmod 775 /srv/research-plain
sudo -u researcher1 bash -c 'umask 002; echo data > /srv/research-plain/data2.txt'
stat -c '%a %U %G %n' /srv/research-plain/data2.txt
```

The file inherits researcher1's primary group instead of `research`. Researcher2 may still be able to write if the group has permission and the file is group-writable, but the ownership is wrong for long-term collaboration and may break other tools. This is why setgid is the standard answer.

Clean up with `sudo userdel -r researcher1`, `sudo userdel -r researcher2`, `sudo groupdel research`, and removal of the lab directories. Use a disposable virtual machine.

> [!warning]+ Lab cleanup
>
> Confirm each path before recursive removal. Deleting the wrong directory can remove real data.

## Setgid and File Capabilities

Modern Linux can grant a file a capability instead of setgid group privileges. Capabilities divide root's power into specific units, so a helper that only needs to bind a low port receives `CAP_NET_BIND_SERVICE` rather than group or user elevation.

```bash
getcap /usr/bin/ping 2>/dev/null
getcap -r /usr/bin 2>/dev/null | head -n 20
```

Many distributions have converted tools from setuid or setgid to capabilities, which reduces the impact of a flaw. If you find a setgid tool, check whether a capability-based replacement exists. Capabilities have their own risks, especially broad ones such as `CAP_SYS_ADMIN`, so they are a reduction rather than a perfect solution. See `05-Linux-and-Ethical-Hacking-Tools/Linux-Fundamentals/` notes on Linux-Capabilities.

Changing a file's owner can clear its capabilities, so set ownership before applying capabilities. Verify with `getcap` after any change.

## Troubleshooting Setgid Behaviour

If files in a shared directory are not inheriting the expected group, check the directory mode with `stat`. The setgid bit must be present and the group execute bit should be set, so the listing shows lowercase `s` rather than uppercase `S`. Fix with `chmod g+s` and ensure the group execute bit is set with `chmod g+x`.

If a user cannot write to a file created by another group member, check the file mode with `stat` and any ACL with `getfacl`. Setgid fixes group ownership, not permissions. A umask of `022` produces group-readable but not group-writable files, which breaks collaboration, as described in [[Umask]].

If a setgid executable does not seem to grant group access, check the group it owns with `stat` and the process identity with `id`. The caller must also be allowed to execute the file. If the program is a script, remember that Linux ignores setgid on interpreted scripts, so the behaviour you expect will not occur.

If a container behaves differently from a host, check group mapping. User namespaces can map container groups to different host IDs, which changes how file group ownership appears inside and outside. See [[Mounting]] and [[Filesystem-Security]].

## Historical Uses and Modern Replacements

Setgid was historically used for games that needed to write shared high-score files, for tools that needed access to modem or tape devices owned by a hardware group, and for mail and print utilities. Many of those uses have disappeared: high scores live in databases, device access is mediated by udev group rules, and utilities have been rewritten to use capabilities or daemon helpers.

The directory use, however, is more relevant than ever. Shared project spaces, collaboration directories, and container volume permissions all rely on setgid inheritance. When you see `2775` or `2770` in a listing, recognise it as a deliberate collaboration setting rather than an odd permission. Combined with umask and ACLs, it is one of the cleanest ways to make group work work on Linux.

## Group Ownership Versus Group Membership

Setgid on a directory changes the group owner of new files. It does not add users to a group. This distinction explains many apparent failures. If a user is not in the directory's group, inheriting that group on a file gives them no automatic access; the file's mode still decides. Conversely, a user in the group can access a file whose group matches even if the file was created by someone else.

```bash
id
stat -c '%U %G %a %n' /srv/project/newfile.txt
getfacl -p /srv/project/newfile.txt
```

Check all three: the user's group list, the file's group owner, and the mode or ACL. Setgid solves only the group-owner part. The other parts come from account configuration, umask, and ACLs, as described in [[Ownership]], [[Umask]], and [[ACLs]].

## Setgid in Shared Build and CI Environments

Build systems often share artifacts between steps that run as different users. A setgid workspace with a common group prevents a later step from being unable to modify files created by an earlier one.

```bash
sudo groupadd builders 2>/dev/null
sudo usermod -aG builders builder1 2>/dev/null
sudo usermod -aG builders builder2 2>/dev/null
sudo mkdir -p /srv/build
sudo chgrp builders /srv/build
sudo chmod 2775 /srv/build
sudo -u builder1 bash -c 'umask 002; echo artifact > /srv/build/out.txt'
sudo -u builder2 bash -c 'echo more >> /srv/build/out.txt'
stat -c '%U %G %a %n' /srv/build/out.txt
```

This is the same pattern as the research directory but in a build context. The security consideration is that any user in `builders` can modify artifacts, including build scripts. Keep that group small and review membership, because a compromised build user can influence every later step.

In container-based CI, the workspace may be a bind-mounted host directory. Group IDs inside and outside the container must match, or setgid inheritance appears not to work. Verify numeric IDs rather than names, as described in [[Ownership]].

## Auditing Setgid Directories

A setgid directory is usually intentional, but an unexpected one can grant group access to files created by privileged processes. Audit them alongside setgid files:

```bash
sudo find / -xdev -type d -perm -2000 -printf '%m %u %g %p\n' 2>/dev/null | sort -k4 | head -n 40
```

Review each entry against a baseline. A new setgid directory under a user's home may be an attempt to gain group inheritance for a collaboration that should not exist. A setgid directory under `/srv` may be a legitimate project space. As always, interpret findings in context and verify with `getfacl` where ACLs are present.

## Troubleshooting Group Inheritance Across Filesystems

Group inheritance can behave differently on network filesystems and copy-on-write filesystems. On NFS, the server may be responsible for applying setgid semantics, and client-side expectations may not hold. On Btrfs, copy-on-write operations can change the apparent group ownership in ways that differ from ext4.

```bash
findmnt -no FSTYPE -T /srv/project
stat -c '%U %G %a %n' /srv/project
```

If inheritance fails, check the filesystem type first and consult its documentation, as described in [[Filesystem-Types]]. Then verify the directory mode and the creator's group membership. A process with a primary group that differs from the user's login group, for example after `newgrp`, will create files with that active group unless setgid overrides it.

## Setgid and the Principle of Least Group Privilege

Just as setuid should grant the smallest possible user privilege, setgid should grant the smallest possible group privilege. A program that only needs to read a group-owned file does not need to run setgid if the caller is already in that group. A program that needs to write a single shared file may be better replaced by a small daemon that owns the file and accepts a narrow request.

```bash
stat -c '%a %U %G %n' /path/to/group-owned-file
id
```

If a setgid binary is the chosen design, keep it small, validate all input, and drop the elevated group ID as soon as possible using the saved set-group ID. Review it whenever the group's access changes, because a privilege that was harmless when the group had one file may become significant when the group gains access to more data. This is the same least-privilege reasoning applied to setuid in [[SUID]], but scaled to group scope.

## Final Checks for a Setgid Directory

Before declaring a shared directory complete, verify all four properties together.

```bash
stat -c '%a %A %U %G %n' /srv/project
getfacl -p /srv/project
sudo -u team1 bash -c 'umask; touch /srv/project/check.txt; stat -c "%a %U %G %n" /srv/project/check.txt'
sudo -u team2 bash -c 'echo ok >> /srv/project/check.txt'
```

The directory should have the setgid bit, the expected group owner, a mode that permits the team, and a default ACL if one is part of the design. A file created by one member should carry the group and be writable by another. If any check fails, fix the specific layer rather than widening everything. This discipline is what separates a secure collaboration space from an accidental open directory.

## Summary

The setgid bit has two roles: it makes executables run with their file's group identity, and it makes directories pass their group to new files. The directory role underpins shared project spaces, working with umask and group membership. The file role can grant group-level privileges and carries risks similar to setuid, so auditing with `find -perm -2000`, checking writability, and verifying package ownership are essential.

## References

- [man page: credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: setgid(2)](https://man7.org/linux/man-pages/man2/setgid.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: chmod(1)](https://man7.org/linux/man-pages/man1/chmod.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: find(1)](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [man page: umask(2)](https://man7.org/linux/man-pages/man2/umask.2.html) — Linux man-pages project, current. Accessed 2026-11-25.
- [MITRE ATT&CK — Setuid and Setgid](https://attack.mitre.org/techniques/T1548/003/) — MITRE, current. Accessed 2026-11-25.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security, current. Accessed 2026-11-25.
