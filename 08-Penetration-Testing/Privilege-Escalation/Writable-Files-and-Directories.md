---
title: Writable Files and Directories
aliases:
  - Writable Files and Directories PE
  - World Writable Object Analysis
tags:
  - penetration-testing
  - privilege-escalation
  - linux
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# Writable Files and Directories

> [!info]+ Key idea
>
> A writable object matters when a privileged process trusts it. Write access to a file changes its content; write access to a directory changes which names exist there. Both can redirect a privileged action.

> [!warning]+ Authorization boundary
>
> Search for and modify writable objects only in an authorized lab. Do not write to real configuration, do not replace real binaries, and do not use discovered access to read personal data.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, paths, and output shapes are illustrative and were not executed on a live host.

World-writable objects are common and often harmless. Shared temporary directories, collaboration folders, and application caches need broad write access. They become escalation paths when a privileged process reads, executes, or searches them. This note explains the difference between file write and directory write, gives native enumeration commands, and provides a decision method for deciding whether a writable object is a finding. [[Permission-Misconfigurations]] covers the broader permission model; [[PATH-Hijacking]], [[Cron-and-Scheduled-Tasks-Linux]], and [[Service-Misconfigurations-Linux]] cover privileged consumers.

## 1. Fundamentals

### File write versus directory write

Writing a file changes its bytes. It does not, by itself, allow replacing the file with a different name. Writing a directory changes its entries. A user with write access to a directory can create new files, delete existing names, and rename entries, subject to the sticky bit. Deleting a file does not require write permission on the file itself; it requires write permission on the parent directory. This is a frequent source of confusion.

The sticky bit changes the deletion rule. On a directory with the sticky bit, a user may delete only entries they own, or entries whose owner is the directory owner, unless the user is root. `/tmp` normally has mode 1777. A world-writable directory without the sticky bit lets any user delete any name inside it. That difference decides whether a privileged script stored there can be replaced.

### What makes a writable object important

Three conditions turn a writable object into a path. A privileged process must use the object. The current identity must be able to write it. The write must change what the privileged process does. If any condition is missing, the object is not a path. A world-writable cache directory with no privileged consumer is normal. A root-owned script in a world-writable directory is a path if a root job executes it.

### Common lab targets

- Scripts invoked by cron jobs or systemd timers.
- Binaries referenced by service definitions.
- Configuration files read at service startup.
- Directories in the `PATH` of a privileged process.
- Library directories searched by a privileged program.
- Environment files used by systemd services.
- Log directories where a privileged process follows a symlink.

Each target appears in another note. This note provides the shared enumeration method.

### Extended attributes and ACLs

Mode bits are not the whole story. An access control list can grant write access to a named user or group even when the mode bits look restrictive. A plus sign at the end of a mode string in `ls -l` signals an ACL. `getfacl` shows the entries. A file with correct mode bits but a named write entry is still writable. Always check both representations.

## 2. Core theory

### How the kernel checks directory operations

Creating a file requires write and execute permission on the parent directory. Deleting a name requires write and execute on the parent, plus the sticky bit rule if present. Renaming is a combination of the two. Opening an existing file for writing requires write permission on the file, or a capability that bypasses the check. This separation explains two results that seem contradictory: a user cannot open a file for writing, but can delete it from a writable parent directory.

On Windows the equivalent concept is the right to create files or delete files on a folder, which is separate from write data on a file. `icacls` shows these as `WD` and `AD` rights in abbreviated form. A folder grant can therefore be significant even when the file itself is protected.

### Symlinks and following behavior

A symbolic link is a file that contains a path to another object. If a privileged process follows a symlink in a writable directory, it may read or write a target the caller chose. Many programs use safe file opening flags or check the link target. A tester verifies behavior in the lab rather than assuming. The safe proof uses a marker file, not a real target. A marker in a protected directory proves that the privileged process followed the link.

### Mount options as a constraint

A mount with `noexec` prevents execution of files on that mount. A mount with `nosuid` ignores set-user-ID and file capability bits. A read-only mount blocks writes regardless of mode bits. These options can make a writable directory harmless for direct execution. Read `mount` or `/proc/mounts` before concluding. Record the options as part of the evidence.

### Containers and overlay layers

Inside a container, a writable layer may sit above a read-only image layer. A path that appears writable in the container may correspond to a host path through a bind mount. Permissions shown by `ls` may reflect the container view, not the host view. A tester analyzing containers must record both views. [[Container-Privilege-Boundaries]] covers the model.

## 3. Technical internals

### Finding writable files and directories

Illustrative lab commands:

```bash
# Illustrative commands. NOT_TESTED on a live host.
find / -xdev -perm -0002 -type d 2>/dev/null
find / -xdev -perm -0002 -type f 2>/dev/null
find / -xdev -user root -perm -0002 -type f 2>/dev/null
find / -xdev -perm -1000 -type d 2>/dev/null
ls -ld /tmp /var/tmp /dev/shm
```

The first two commands match world-writable directories and files. The third restricts to root-owned files, which are more significant. The fourth matches sticky-bit directories, so the tester can check whether broad write access is mitigated. `ls -ld` shows the sticky bit as a `t` in the final execute position. Expected output is a list of paths. Interpretation asks for each path what privileged process uses it.

Common errors include suppressing permission-denied lines and then missing a relevant object, and traversing network mounts that behave differently from local filesystems. `-xdev` avoids pseudo filesystems but can skip relevant mount points. Record the filesystem layout from `mount` so the scope of the search is clear.

### Checking ACLs and effective writability

```bash
# Illustrative commands. NOT_TESTED on a live host.
getfacl /etc/lab/lab.conf
ls -l /etc/lab/lab.conf
namei -l /usr/local/sbin/lab_sync.sh
```

`getfacl` prints named entries. `ls -l` shows the mode string with an optional plus sign. `namei -l` walks each path component and shows permissions, which helps find a writable parent directory. Expected output is a permission listing per component. Interpretation: the weakest writable component may allow replacement even when the final file is protected.

### Windows equivalent checks

```powershell
# Illustrative commands. NOT_TESTED on a live host.
icacls "C:\LabServices" | Select-String "Users|Everyone|Authenticated"
Get-Acl -Path "C:\LabServices" | Format-List Owner,Access
Get-ChildItem "C:\LabServices" -Force | Select-Object Name,FullName
```

`icacls` shows access entries with inheritance markers. `Get-Acl` returns owner and rules. `Get-ChildItem` lists entries. Interpretation focuses on broad trustees with create or write rights on a folder that a privileged process uses. A grant to `Everyone` on a service folder is stronger evidence than a grant to a specific account. Deny entries take precedence and must be read carefully.

### Safe lab demonstration

The lab has a root cron job that runs a script from a world-writable directory without the sticky bit. The tester records the cron line, directory mode, and script ownership. With authorization, the tester renames the original script to a backup name and places a harmless marker-writing script at the original path. When the job runs, a root-owned marker appears. The tester restores the original name and then the snapshot. No real command is executed and no data is read.

## 4. Practical implementation

### Lab preparation

Use a disposable Linux virtual machine and, optionally, a Windows virtual machine. Create one standard lab account. Configure one root job with a writable script directory and one correctly protected job. Snapshot both machines. Define which writes are allowed and which marker paths may be used.

### Step-by-step workflow

1. Record identity and mount options.
2. Search for world-writable files and directories.
3. Check ACLs on suspicious objects.
4. Walk path components with `namei -l`.
5. Identify privileged consumers with `ps`, `systemctl`, and schedule enumeration.
6. Form a hypothesis for each object that is writable and consumed.
7. Validate with a harmless marker in the lab.
8. Record the path, permissions, consumer, execution time, and marker owner.
9. Restore the snapshot.

### Expected output and interpretation

Expected output is a list of paths and permission strings. A path becomes a finding only when a privileged consumer is identified. A world-writable `/tmp` with the sticky bit and no privileged consumer is not a finding. A root-owned script in a directory without the sticky bit, invoked by a root job, is a finding. The finding names the directory permission as the root cause and the job as the consumer.

### Common errors

- Confusing file mode with parent directory mode.
- Forgetting the sticky bit rule for deletion.
- Ignoring ACLs.
- Ignoring mount options that block execution or set-user-ID bits.
- Testing a symlink against a real target instead of a marker path.

## 5. Advanced practice

### Chaining writable paths with search order

A writable directory in the `PATH` of a privileged process is a [[PATH-Hijacking]] case. A writable directory searched for libraries is a [[DLL-Search-Order-Issues]] case. A writable script called by a service is a [[Service-Misconfigurations-Linux]] case. The shared element is write access. A mature remediation removes the write access and uses absolute paths so that even a writable directory cannot be searched.

### Extended discussion: glossary and edge cases

A sticky bit limits deletion inside a world-writable directory. An access control list adds named permissions beyond mode bits. A drop-in override is a small configuration file that changes part of a unit. A bind mount maps a host path into a container. A dangling symbolic link points to a path that does not yet exist, which a privileged process may create later. A hard link gives a second name to the same file data; permissions live on the underlying object, not the name. Understanding hard links prevents a tester from assuming that replacing a name replaces the data.

Edge cases worth recording in the lab worksheet include a directory writable through a group rather than through others, a file writable only through an ACL, a writable parent containing an immutable file, and a read-only mount where mode bits still look permissive. Each case changes the conclusion.

### Extended discussion: worked comparison

Case one: `/home/lab/shared` has mode 0777 without a sticky bit. A root job reads a report from that folder but does not execute anything there. A standard user can delete the report. The result is denial of availability of the report, not privilege escalation. Record it as an integrity or availability issue with low privilege impact.

Case two: `/opt/lab/sbin` has mode 0777 without a sticky bit. A root timer executes `/opt/lab/sbin/lab_task` from it. A standard user can replace the executable. The result is vertical escalation. Record the directory mode and the timer unit as evidence.

Case three: `C:\LabSvc` grants modify rights to Authenticated Users. A service running as LocalSystem loads its binary from that folder. The result is vertical escalation on Windows. Remediation restricts the folder to a protected deployment group.

### Practice questions

1. Explain why deleting a file requires write access on its parent directory.
2. Identify a world-writable directory on the lab host and state whether it has a privileged consumer.
3. Use `getfacl` to find a named write entry that mode bits do not show.
4. Use `namei -l` to find a writable parent of a protected file.
5. Explain how a sticky bit changes the deletion rule.
6. Describe the evidence needed to show that a writable directory caused a privileged action.

## Additional theory: why broad write access persists

Broad write access survives because it solves real problems. A shared directory lets several services drop results in one place. A temporary directory lets unprivileged programs create files without administrator help. A build pipeline writes artifacts into a staging folder owned by several accounts. Removing all broad write access without understanding the workflow breaks legitimate functions. The tester's job is not to demand that every world-writable path be removed. The job is to identify the paths where write access crosses a privilege boundary.

A useful way to explain this to a reader is the difference between a workspace and a control plane. A workspace holds data that users are expected to change. A control plane holds the instructions that privileged processes follow. Write access in a workspace is normal. Write access in a control plane is dangerous. A folder used by a root job to store its scripts is a control plane even if nobody thinks of it that way. A folder used to collect user uploads is a workspace. Classifying the folder first avoids false positives.

Another reason broad permissions persist is inheritance. A folder created with permissive rights passes them to children. A later fix that changes only the top folder may leave existing children writable. A tester should check both the parent and the objects inside it. `namei -l` helps with the parent; `getfacl` and `ls -l` show the children. After remediation, verify both.

## Additional cases from the lab

Case four: a log directory is writable by a standard user, and a root log rotation job follows symbolic links in it. The tester creates a harmless symbolic link to a marker path in a root-owned directory. The rotation job writes through the link. The class is vertical because a root process wrote to a location chosen by the user. Remediation removes write access from the log directory or configures the job to refuse symbolic links.

Case five: a directory has mode 0777 with the sticky bit set. A root job executes a script stored there. The sticky bit does not prevent replacement by the directory owner, which is root in this lab, but it does prevent a standard user from deleting the root-owned script. The script itself is root-owned, so the user cannot replace it either. The path is not usable. The tester records the sticky bit as the reason for rejection. This is a good example of a control that changes the conclusion.

Case six: a folder on Windows grants write access to a lab group, but a deny entry for the same group blocks modification of executables. The tester reads both entries and concludes that the folder is not a service binary path. Deny precedence is the reason. Recording this rejection shows careful analysis.

## Reporting and verification notes

The report should state the exact path, the permission evidence, the privileged consumer, and the harmless proof. It should also state which alternative explanations were rejected and why. A reader who sees a claim that a world-writable directory caused root execution will want to know whether the sticky bit or mount options were considered. Include them.

Verification after remediation has two parts. First, repeat the permission check and confirm the broad right is gone. Second, repeat the original test and confirm the marker is no longer created. If the marker still appears, another writable link exists and the chain is not fully broken. If the marker no longer appears but the legitimate job fails, the remediation broke function and must be adjusted. Record both outcomes.

## Detection

Useful signals include a new world-writable directory in a protected path, a mode change on a privileged script or its parent, a privileged process executing a file from a world-writable directory, and a symlink created in a directory a privileged process follows. `auditd` can watch mode changes and executions. Windows auditing can record folder permission changes. Central logging prevents local tampering. Baseline normal shared directories so alerts are meaningful. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Remove world-writable bits unless a directory truly needs them. Set the sticky bit on shared temporary directories. Keep privileged scripts and binaries in root-owned directories with mode 0755 or stricter. Remove named access control entries that grant write to broad groups. Use absolute paths in privileged code so search order cannot reach writable directories. Mount untrusted directories with `noexec` and `nosuid` where practical. On Windows, restrict folder rights to protected groups. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Before cleanup, confirm that the evidence folder contains the permission listings, the consumer identification, and the marker metadata. Restore original permissions and file names from the snapshot. Delete markers and test scripts. Confirm scheduled jobs and services use their original binaries. Remove enumeration output from shared paths. Keep only approved evidence. Report any unreverted change.

## Summary

A writable object is a path only when a privileged process trusts it. Distinguish file write from directory write, check the sticky bit, check ACLs, and read mount options. Enumerate with `find`, `getfacl`, `namei`, `ls`, and `icacls`. Validate with harmless lab markers and restore the environment.

## References

- [find(1) — Linux manual page](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [acl(5) — Linux manual page](https://man7.org/linux/man-pages/man5/acl.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [namei(1) — Linux manual page](https://man7.org/linux/man-pages/man1/namei.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [mount(8) — Linux manual page](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [icacls — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft. Accessed 2026-11-26.
- [Get-Acl — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) — Microsoft. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
