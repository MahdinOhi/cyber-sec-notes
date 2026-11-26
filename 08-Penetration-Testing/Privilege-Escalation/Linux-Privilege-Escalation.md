---
title: Linux Privilege Escalation
aliases:
  - Linux Local Privilege Escalation
  - Linux Privilege Escalation Methodology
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

# Linux Privilege Escalation

> [!info]+ Key idea
>
> Linux privilege escalation is the authorized analysis of how a process can move from its current user, group, and capability set to a stronger context. Most paths come from identity configuration, file permissions, delegated commands, scheduled jobs, services, or an unpatched kernel.

> [!warning]+ Authorization boundary
>
> Work only in an intentionally vulnerable local virtual machine, a disposable container, or an authorized lab. Do not run escalation techniques on production Linux hosts. Do not harvest real credentials or alter real monitoring.

> [!note]+ Validation label
>
> NOT_TESTED. Commands and output shapes are illustrative and were not executed on a live host.

This note is the Linux hub for Module 07. It introduces the Linux privilege model just enough to make the later notes readable, then gives a complete analysis workflow and the native command set. Deep architecture belongs in [[Linux-Privilege-Model]] and in `06-Operating-System-Security/`. Individual mechanisms have their own notes: [[SUID-and-SGID-PE]], [[Linux-Capabilities-PE]], [[Sudo-Misconfigurations]], [[Cron-and-Scheduled-Tasks-Linux]], [[PATH-Hijacking]], [[Service-Misconfigurations-Linux]], [[Kernel-Vulnerabilities-PE]], [[Credential-and-Secret-Exposure]], and [[Writable-Files-and-Directories]].

## 1. Fundamentals

### The root identity

Linux uses numeric identifiers. UID 0 is the superuser, normally named root. A process with effective UID 0 bypasses most permission checks. That does not mean every check disappears. Kernel modules, mandatory access control policies, and namespace boundaries can still restrict root. Students often assume that UID 0 is omnipotent. It is better to say that UID 0 holds the standard full set of discretionary rights on the host.

Users also have a group identifier (GID) and may belong to supplementary groups. Supplementary groups grant access to files and devices through group permissions. A service account in the `docker` group, for example, may control the host Docker socket. That is a privilege even without UID 0. [[User-and-Group-Enumeration-PE]] explains enumeration of these facts.

### Capabilities split root

Linux capabilities divide superuser authority into named units. `CAP_DAC_OVERRIDE` ignores file read, write, and execute permission checks. `CAP_SETUID` allows changing the user identifier. `CAP_NET_RAW` allows raw sockets. A binary can carry file capabilities so that a normal user gains one capability at execution time without becoming root. A process can also hold capabilities through its inherited, permitted, effective, bounding, and ambient sets. [[Linux-Capabilities-PE]] covers the sets and the practical checks with `getcap`.

### Special permission bits

Three special bits extend the basic read, write, execute model.

- Set-user-ID (SUID). When an executable with this bit runs, the process effective UID becomes the file owner.
- Set-group-ID (SGID). On an executable, the effective GID becomes the file group. On a directory, new files inherit the directory group.
- Sticky bit. On a directory such as `/tmp`, users may delete only their own files even though the directory is world-writable.

SUID and SGID exist to let ordinary users perform controlled privileged tasks, such as changing their own password. A mistake in such a program becomes a local escalation path. [[SUID-and-SGID-PE]] explains the analysis with safe lab examples.

### Delegation with sudo

`sudo` lets a policy grant a user the right to run specific commands as another user, usually root. The policy lives in `/etc/sudoers` and files under `/etc/sudoers.d/`. A broad rule, a wildcard, or a permitted command that can spawn a shell produces a path. The read-only check is `sudo -l`. [[Sudo-Misconfigurations]] covers the variants.

### Scheduled work and services

Cron and systemd timers run commands on a schedule. systemd services run long-lived processes. If a scheduled command or service binary is writable by a less privileged user, that user controls what root or a service account executes. [[Cron-and-Scheduled-Tasks-Linux]] and [[Service-Misconfigurations-Linux]] cover these paths. [[PATH-Hijacking]] covers the related case where a privileged process searches a directory the user controls.

### Kernel and secrets

An unpatched kernel can contain a local flaw that crosses the user-kernel boundary. [[Kernel-Vulnerabilities-PE]] explains the classes and verification workflow without weaponized code. Configuration files, environment variables, process command lines, and shell history can expose secrets. [[Credential-and-Secret-Exposure]] covers lab-safe identification and handling.

## 2. Core theory

### The Linux privilege model diagram

The diagram shows the order in which Linux constructs a process's effective authority. Each stage can add or constrain rights.

```mermaid
flowchart TD
  A["Process starts"] --> B["Real UID and real GID"]
  B --> C["Supplementary groups"]
  C --> D["Effective UID and effective GID"]
  D --> E["File mode bits and ACLs"]
  E --> F["SUID and SGID at exec"]
  F --> G["Capability sets"]
  G --> H["LSM policy check"]
  H --> I["Allowed or denied operation"]
```

The process begins with the identifiers inherited from its parent. Supplementary groups add memberships. Effective identifiers decide most discretionary checks. File bits and access control lists decide object access. A set-user-ID or set-group-ID executable changes effective identifiers at execution time. Capability sets may grant specific powers. A Linux Security Module (a kernel framework for mandatory access control, such as SELinux or AppArmor) can still deny the operation. The model matters because a change at one stage can be overridden at a later stage. Root inside a confined process may still be denied by a mandatory policy.

### Credentials travel with the process

Each process has a credential structure in kernel memory. A user-facing view is available in `/proc/<pid>/status`. Important fields include `Uid`, `Gid`, `Groups`, `CapInh`, `CapPrm`, `CapEff`, `CapBnd`, and `CapAmb`. The effective capability set is what the kernel checks. Reading these fields is a local, read-only operation in a lab.

Fork and execute are the two transitions. Fork copies the parent credential into the child. Execute may change the credential according to set-user-ID, set-group-ID, and capability file attributes. The kernel applies rules about which capabilities survive the transition. Understanding these rules explains why some file capability tricks work only with particular inheritance settings.

### Object permissions

Every file has an owner, a group, and three permission triples for owner, group, and others. Access control lists can add named users and groups. The kernel checks the process credential against these values. Directory execute permission allows traversing the directory. Directory write permission allows creating and deleting entries, subject to the sticky bit. Many escalation paths are simply write permission on the wrong directory.

### Why local enumeration works

Linux exposes its state through plain-text files under `/proc` and `/etc`. This is a design choice that helps administrators and also helps a tester. There is no special application programming interface to learn for most checks. The tester reads files and runs standard commands. Fine-grained access control can restrict what a low-privileged process sees, so the absence of a value is itself information.

### Distribution and version differences

Paths and defaults vary. Debian and Ubuntu use `/etc/sudoers.d/` and systemd by default. RHEL-family systems use SELinux, which can block paths that would work elsewhere. Alpine uses BusyBox, so some commands have fewer flags. Always record the distribution and version with `cat /etc/os-release` before interpreting output. Illustrative examples in this module assume a mainstream distribution with systemd and GNU coreutils.

## 3. Technical internals

### The command set and what each reveals

The table summarizes the native commands used throughout this module. Each is explained in detail in [[Linux-Native-Enumeration-Commands]].

| Command | Reveals | Typical caveat |
|---|---|---|
| `id` | Real and effective UID, GID, groups | Shows current process only |
| `whoami` | Effective user name | Not the full credential |
| `groups` | Group names | May omit cached directory groups |
| `sudo -l` | Delegated commands | May require a password |
| `find` | Files by owner, mode, type | Can be slow on large trees |
| `getcap` | File capabilities | Requires the `libcap` tools |
| `getfacl` | Access control lists | Requires ACL support |
| `ps` | Processes and owners | Other users' details may be hidden |
| `systemctl` | Units and their configuration | Needs elevation for some queries |
| `crontab` | Current user's scheduled jobs | System-wide jobs need file reads |
| `mount` | Mounts and mount options | `noexec` and `nosuid` matter |
| `/proc` | Kernel-exposed process state | Depending on kernel settings |

### find expressions for privileged objects

The `find` command searches a directory tree with tests and actions. Illustrative lab-only examples:

```bash
# Illustrative commands. NOT_TESTED on a live host.
find / -xdev -perm -4000 -type f 2>/dev/null
find / -xdev -perm -2000 -type f 2>/dev/null
find / -xdev -perm -0002 -type d 2>/dev/null
find / -xdev -user root -perm -0002 -type f 2>/dev/null
```

Purpose and flags: `-xdev` keeps the search on one file system, which avoids pseudo file systems such as `/proc`. `-perm -4000` matches files with the set-user-ID bit set. `-perm -2000` matches set-group-ID. `-perm -0002` matches world-writable objects. `-type f` restricts to regular files and `-type d` to directories. `-user root` restricts to root-owned objects. `2>/dev/null` suppresses permission-denied messages; record that suppression in the evidence note because it hides information. Expected output is a list of paths. Interpretation requires knowing which of those paths are legitimate. A world-writable `/tmp` is normal. A world-writable root-owned script in `/usr/local/bin` is not.

Common errors include a truncated output from a timeout, missing results on a mounted file system skipped by `-xdev`, and permission-denied lines when redirection is removed. Limitations include symbolic links and overlay file systems in containers, which can make results hard to compare with a physical host.

### sudo -l interpretation

`sudo -l` prints the policy entries for the current user. Look for `NOPASSWD`, command lists, wildcards, and `runas` specifications. A rule that permits a single safe command is not automatically a path. A rule that permits an editor, a package manager, a scripting interpreter, or a pager may allow command execution through the tool's own features. Verify in the lab with the smallest harmless command. Never assume a path from a name alone.

### Mount options and why they matter

`mount` or `/proc/mounts` shows options such as `nosuid`, `noexec`, and `nodev`. A world-writable directory mounted with `noexec` prevents direct execution of a dropped file, though a script interpreter may still read it. `nosuid` prevents set-user-ID and file capability bits from taking effect on that mount. These options often explain why a candidate path fails. Record them before concluding that a misconfiguration is not exploitable.

### Processes and capabilities in /proc

An illustrative inspection:

```bash
# Illustrative commands. NOT_TESTED on a live host.
ps -eo user,pid,ppid,stat,comm --forest
cat /proc/1/status
grep -E 'Cap(Inh|Prm|Eff|Bnd|Amb)' /proc/self/status
```

`ps` shows user, process identifier, parent identifier, state, and command name. A process running as root with a parent owned by a standard user is worth investigating. `/proc/1/status` shows the credential fields of the init process. The `grep` extracts capability sets for the current process. Capability values are hexadecimal masks; a reader can decode them with documented capability numbers. The practical question is whether any surprising capability is effective.

## 4. Practical implementation

### Lab preparation

Use a local Linux virtual machine with a known vulnerable configuration, or a deliberately misconfigured container run on the tester's own machine. Isolate networking. Take a snapshot. Define the authorized actions in the lab notebook, including which configuration changes are allowed. Create only fictional accounts.

### Step-by-step workflow

1. Record the distribution, kernel, and host name.
   ```bash
   cat /etc/os-release
   uname -a
   hostname
   ```
2. Record identity and group context with `whoami`, `id`, and `groups`.
3. Record process context with `ps` and `/proc/self/status`.
4. List delegated commands with `sudo -l`.
5. List SUID, SGID, world-writable, and capability-bearing files with `find` and `getcap`.
6. List scheduled jobs in user and system locations.
   ```bash
   crontab -l
   ls -la /etc/cron* /etc/systemd/system/timers.target.wants
   systemctl list-timers --all
   ```
7. List services and unit files with `systemctl list-units --type=service` and read suspicious unit files.
8. List mounts and options with `mount` and `cat /proc/mounts`.
9. Check patch level against vendor advisories in the lab documentation, not by contacting production systems.
10. Form hypotheses in a worksheet, then validate with harmless markers.
11. Restore the snapshot.

### Expected output and interpretation

Expected output for identity commands is a small set of lines naming a user and groups. Expected output for `find` is a longer list of paths. The interpretation step is what turns output into a finding. Ask three questions for each candidate: who owns it, who can write it, and who trusts it when it runs. A candidate that satisfies all three deserves validation.

### Safe validation example pattern

For a writable cron script, the harmless proof is a marker file in a directory writable only by the privileged account. The tester replaces the script with a command that creates the marker, waits for the scheduled run or uses the lab run control permitted by scope, then confirms the marker. No data is copied and no real account is used. Restore the snapshot immediately after recording evidence.

### Common errors

- Assuming a missing command means a missing feature. Some distributions place tools in different packages.
- Reading `/etc/shadow` without permission and treating the denial as a finding. A denial is normal.
- Forgetting that `sudo -l` may be restricted by policy. Record the message.
- Ignoring mandatory access control. SELinux can deny an otherwise valid path.
- Testing on a mounted file system with `nosuid` without noticing the option.

## 5. Advanced practice

### Building a repeatable enumeration script

A student may write a small shell script that captures the read-only checks into a timestamped folder. Keep it simple and readable. Use absolute paths for the tools it calls, because a script that inherits a hostile path variable is itself an example of [[PATH-Hijacking]]. Label all captured output as lab evidence. Do not add automatic exploitation steps. The script should stop at collection so it stays safe to run in any authorized lab.

### Chaining findings

A typical lab chain combines group membership, a writable directory, and a privileged service. Each link appears in a different note. Document the chain as separate findings plus one combined impact statement. This helps the owner fix the links independently.

### Automation with LinPEAS and LSE

[[LinPEAS-and-Linux-Smart-Enumeration]] explains how automated scripts collect the same facts with color-coded confidence. Use them after learning the native commands, not instead. A script result is a lead to verify. It is never a finding by itself. Automation creates process and file artifacts, so run it within the rules of engagement.

### Containers as a variation

Inside a container, `id` may show UID 0 while the host sees a different identifier. `mount` may reveal a bind-mounted host path. `getcap` may show capabilities that a hardened runtime should have dropped. [[Container-Privilege-Boundaries]] explains the difference between container root and host root.

### Trade-offs in remediation

Removing every SUID bit can break password changes and mount helpers. Removing every sudo rule can block legitimate administration. Hardening must preserve function. Prefer targeted changes: drop bits that are unused, restrict wildcards, own configuration files with root, and apply service sandboxing. Verify functionality after each change.

## Detection

Linux detection for privilege escalation combines audit data with process telemetry. Useful signals include a change to `/etc/sudoers` or files under `/etc/sudoers.d/`, creation of a new SUID or SGID file, a world-writable file appearing in a protected directory, a root process spawning a shell from a user-owned path, a new cron entry, and an unusual capability assignment. `auditd` rules can watch file attribute changes and executions. Central collection matters because a host with elevated access can edit local logs. Baseline normal administrative behavior first; sudo use by an administrator is not suspicious by itself. [[Privilege-Escalation-Detection]] gives a rule design process.

## Hardening

Apply least privilege to users and groups. Remove unused sudo rules and wildcards. Remove unnecessary set-user-ID and set-group-ID bits. Drop file capabilities that are not required. Set strict ownership and modes on configuration, service binaries, and scheduled scripts. Use absolute paths in privileged code. Mount untrusted directories with `noexec` and `nosuid` where practical. Keep the kernel and packages patched. Use systemd sandboxing options such as `NoNewPrivileges`, `ProtectSystem`, and `PrivateTmp`. Consider a mandatory access control policy for higher-value hosts. Review container runtime privileges. Full detail is in [[Mitigation-and-Hardening-PE]].

## Cleanup

Remove marker files and lab accounts. Restore any changed permissions, cron entries, unit files, and sudo rules. Revert the snapshot. Confirm that scheduled jobs and services match their original definitions. Keep only the evidence required for the report. Record any change that could not be restored and notify the lab owner.

## Summary

Linux escalation analysis starts with identity, capabilities, and credentials, then moves through files, delegated commands, scheduled jobs, services, mounts, and the kernel. Use native read-only commands first. Form a hypothesis for each candidate. Validate with harmless markers in an authorized lab, record evidence, and restore the environment.

## Command quick reference with flags

The following table consolidates the native commands used across this module. It is a memory aid, not a replacement for the per-command explanations in [[Linux-Native-Enumeration-Commands]].

| Command | Useful flags in this module | What the flags change |
|---|---|---|
| `id` | none needed | Prints real and effective identifiers and groups |
| `whoami` | none | Prints effective user name |
| `groups` | optional user name | Prints group names for a user |
| `sudo -l` | `-U <user>` with elevation | Lists policy for another user |
| `find` | `-xdev`, `-perm`, `-user`, `-type` | Restricts filesystem, matches mode bits, owner, type |
| `getcap` | `-r` | Scans directories recursively |
| `getfacl` | `-p` | Preserves leading path in output for clarity |
| `ps` | `-ef`, `--forest`, `-eo` | Shows all processes, parent tree, selected columns |
| `systemctl` | `list-units`, `cat`, `list-timers` | Lists units, shows unit file content, lists timers |
| `crontab` | `-l`, `-u` | Lists the current or a named user's table |
| `mount` | none | Lists mounts and options |
| `/proc` | path specific | Exposes kernel state as files |

A few interpretation notes complete the reference. `sudo -l` may prompt for a password; a prompt is a policy fact. `find -perm -4000` matches the bit regardless of other bits, while `find -perm /4000` matches any bit in the mask on some versions. Check the manual page for the installed version before relying on the distinction. `ps --forest` is useful for lineage but may be unavailable on minimal builds. `systemctl cat <unit>` shows merged unit content, which may differ from the on-disk file because of drop-in overrides. Always check both when analyzing a service.

## Where OS internals end and this module begins

`06-Operating-System-Security/` explains how Linux access control is designed, including credentials, process isolation, and memory protection. This module assumes that foundation and asks a different question: given this host as built, can a tester cross a boundary? The OS module answer is the model. This module answer is the measured state of a specific machine. Keeping the two separate prevents duplicated explanation and keeps the finding focused on configuration and evidence.

## References

- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [capabilities(7) — Linux manual page](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [find(1) — Linux manual page](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project. Accessed 2026-11-26.
- [crontab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/crontab.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [systemd.service — systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) — freedesktop.org. Accessed 2026-11-26.
- [mount(8) — Linux manual page](https://man7.org/linux/man-pages/man8/mount.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-26.
