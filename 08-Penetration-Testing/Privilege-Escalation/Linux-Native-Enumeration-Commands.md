---
title: Linux Native Enumeration Commands
aliases:
  - Linux Native Enumeration Commands PE
  - Linux Privilege Enumeration Command Reference
tags:
  - penetration-testing
  - privilege-escalation
  - tools
  - linux
type: tool
status: reviewed
category: Privilege Escalation Tools
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# Linux Native Enumeration Commands

> [!info]+ Key idea
>
> Native Linux commands are the reliable way to verify privilege boundaries. Automation produces leads. Commands such as `id`, `sudo -l`, `find`, `getcap`, `getfacl`, `ps`, `systemctl`, `crontab`, `mount`, and `/proc` produce evidence.

> [!warning]+ Authorization boundary
>
> Run these commands only in an authorized lab or engagement. Read-only checks are safe by nature, but output can contain sensitive data. Handle it according to the data rules of the engagement.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, flags, and output shapes are illustrative and were not executed on a live host.

This note is the command reference for Linux privilege analysis. [[LinPEAS-and-Linux-Smart-Enumeration]] covers automation; this note covers the underlying tools and their interpretation. [[Linux-Privilege-Escalation]] is the practical hub. For each command this note states purpose, syntax, important flags, required privileges, expected output, output interpretation, common errors, limitations, and defensive relevance. Module 05 covers general tool concepts; this note adds the penetration-testing application.

## 1. Fundamentals

### Why native commands matter

A script can highlight a file, but only a native command shows the owner, mode, access control list, and mount options that decide whether it is usable. A report that cites a script color is weak. A report that cites `getfacl` output and a cron entry is reproducible. Native commands also work on minimal systems where scripts cannot be downloaded.

### Command categories

- Identity. `whoami`, `id`, `groups`, `getent`.
- Delegation. `sudo -l`.
- Files. `find`, `ls`, `getfacl`, `getcap`, `namei`, `stat`.
- Processes. `ps`, `/proc/<pid>/status`.
- Schedules. `crontab`, `systemctl list-timers`.
- Services. `systemctl`, `service`.
- Mounts and kernel. `mount`, `uname`, `lsmod`, `/proc/sys`.
- Network. `ss`, `ip`.

### Privilege requirements

Most commands run as a standard user. Some show more detail as root. A permission-denied result is a fact to record. It can also be evidence that a control is working. Do not assume that a command failed because it is broken.

### Output handling

Capture output with timestamps and the exact command line. Store it in the approved evidence folder. Do not paste real secrets into notes. Use lab-only data for examples. Label illustrative output clearly.

## 2. Core theory

### Identity commands

`whoami` prints the effective user name. `id` prints real and effective identifiers, the primary group, and supplementary groups. `groups` prints group names. `getent passwd` and `getent group` query the naming service. `id -u` and `id -g` print numeric values, which are useful in scripts. A set-user-ID program may show a different effective identifier from the real one. [[User-and-Group-Enumeration-PE]] covers the analysis.

### Delegation commands

`sudo -l` lists policy entries. `-U <user>` lists another user's entries and requires elevation. A `NOPASSWD` entry is significant. A wildcard is significant. A password prompt is a policy fact. [[Sudo-Misconfigurations]] covers interpretation.

### File commands

`find` searches trees with tests. `-xdev` stays on one filesystem. `-perm -4000` matches set-user-ID files. `-perm -2000` matches set-group-ID files. `-perm -0002` matches world-writable objects. `-user root` restricts to root-owned objects. `-type f` and `-type d` restrict type. `getfacl` prints access control lists. `getcap` prints file capabilities, and `-r` scans recursively. `namei -l` walks path components. `stat` shows metadata. [[SUID-and-SGID-PE]], [[Linux-Capabilities-PE]], and [[Writable-Files-and-Directories]] cover the results.

### Process commands

`ps -ef` lists all processes with owners. `--forest` shows parent-child relationships. `-eo user,pid,ppid,comm` selects columns. `/proc/<pid>/status` shows credential and capability fields. `/proc/<pid>/cmdline` shows the command line. `ps` may hide details of other users' processes. Record that limitation. [[Linux-Privilege-Model]] explains the fields.

### Schedule and service commands

`crontab -l` lists the current user's table. `crontab -u <user> -l` requires elevation. `cat /etc/crontab` and files under `/etc/cron.d/` show system tables. `systemctl list-units --type=service` lists services. `systemctl list-timers --all` lists timers. `systemctl cat <unit>` shows merged configuration, including drop-ins. [[Cron-and-Scheduled-Tasks-Linux]] and [[Service-Misconfigurations-Linux]] cover interpretation.

### Mount and kernel commands

`mount` and `cat /proc/mounts` show filesystems and options such as `nosuid`, `noexec`, and `ro`. `uname -a` shows kernel release. `cat /etc/os-release` shows distribution. `lsmod` lists loaded modules. `sysctl` values under `/proc/sys` show configuration. [[Kernel-Vulnerabilities-PE]] covers the assessment workflow. [[PATH-Hijacking]] and [[SUID-and-SGID-PE]] depend on mount options.

## 3. Technical internals

### A consolidated lab script pattern

```bash
# Illustrative read-only collection pattern. NOT_TESTED.
{
  echo "---IDENTITY ---"
  whoami
  id
  groups
  sudo -l 2>&1
  echo "---KERNEL ---"
  uname -a
  cat /etc/os-release
  echo "---PRIVILEGED FILES ---"
  find / -xdev -perm -4000 -type f 2>/dev/null
  getcap -r / 2>/dev/null
  echo "---WRITABLE ---"
  find / -xdev -perm -0002 -type d 2>/dev/null
  echo "---PROCESSES ---"
  ps -ef --forest
  echo "---MOUNTS ---"
  mount
} > lab-enumeration.txt 2>&1
```

Purpose: collect a consistent baseline into one file. Structure: sections are separated by labels. Prerequisites: standard lab account and a writable output directory. Expected output is a text file with sections. Interpretation follows the category list. Common errors include long run times and suppressed permission errors. Limitations include skipped filesystems due to `-xdev`. Defensive relevance: a defender can run the same pattern and compare baselines. Do not add automatic state changes to this script.

### Interpreting getcap and getfacl together

A file with `getcap` output and a file with `getfacl` output can both be significant. A capability grants kernel authority at execution. An access control list grants object access. A file with `cap_setuid=ep` and a named write entry for a lab user is a strong candidate. A file with a capability in a protected directory and no named entries may be expected. [[Credential-and-Secret-Exposure]] covers secrets in configuration; [[Linux-Capabilities-PE]] covers capability sets.

### Reading /proc safely

```bash
# Illustrative commands. NOT_TESTED on a live host.
cat /proc/self/status
cat /proc/self/environ | tr '\0' '\n'
cat /proc/self/cmdline | tr '\0' ' '
cat /proc/mounts
cat /proc/sys/kernel/randomize_va_space
```

`/proc` is a pseudo filesystem that exposes kernel state. Reading it is usually safe. Some files reveal sensitive data; handle output according to the engagement rules. Expected output is plain text. Interpretation asks which fields are relevant to the current hypothesis. Limitations include namespace-relative values and kernel restrictions. [[Credential-and-Secret-Exposure]] covers environment exposure carefully.

## 4. Practical implementation

### Lab preparation

Use a deliberately vulnerable Linux virtual machine. Create a fictional standard account. Snapshot the machine. Define which commands are permitted and where output may be stored. Record authorization.

### Step-by-step workflow

1. Run identity commands and save output.
2. Run kernel and distribution commands.
3. Run privileged file searches.
4. Run capability and access control list checks.
5. Run process and schedule listings.
6. Run service and mount checks.
7. Build a worksheet of candidates.
8. Verify each with a focused native command.
9. Validate confirmed candidates with harmless markers.
10. Restore the snapshot and remove output from shared locations.

### Expected output and interpretation

Expected output is a set of text files. A candidate becomes a finding only after identifying the privileged consumer. A command that returns nothing is a valid result. Interpretation must include the command line and timestamp. Common errors include using a distribution-specific flag without checking the manual page.

## 5. Advanced practice

### Extended theory: command availability

Minimal distributions and containers may omit common tools. A command not found result is a fact. Use the closest available tool and record the substitution. `getent` may replace direct file reads. `busybox` versions of commands have fewer flags. A tester should check the manual page for the installed version before relying on a flag. This is a practical cause of false results.

### Extended workshop: three command interpretations

Case one: `find / -xdev -perm -4000` lists a shell in `/opt/lab/bin`. `getfacl` shows the directory is writable by the lab user. `ps` shows no service using it. The item is suspicious but not confirmed. Record it as a candidate needing a consumer.

Case two: `getcap -r /` shows `cap_net_bind_service=ep` on a network utility in `/usr/bin`. Owner is root and directory is protected. Expected configuration. Reject with reason.

Case three: `systemctl cat lab.service` shows `EnvironmentFile=/etc/lab/lab.env`, and `ls -l` shows the file owned by the lab user. A root service reads user-controlled configuration. Candidate confirmed after marker validation. [[Service-Misconfigurations-Linux]] covers the method.

### Extended workshop: practice questions

1. Explain what `id` shows that `whoami` does not.
2. Choose a `find` expression for world-writable directories and explain each flag.
3. Explain why `getfacl` is needed when mode bits look correct.
4. Describe what `/proc/<pid>/status` reveals about capabilities.
5. Explain why `systemctl cat` is better than reading a single unit file.
6. State how mount options can change a candidate's result.

### Extended workshop: reporting checklist

Include the exact command, the timestamp, the relevant output lines, the interpretation, and the follow-up verification. State the distribution and version. Do not cite a script color as evidence. Record any command that could not be run and why.

## Extended command reference table

| Command | Core purpose | Important flag | Privilege needed | Common error |
|---|---|---|---|---|
| `whoami` | Effective user name | none | standard | none |
| `id` | Identifiers and groups | `-u`, `-g` | standard | none |
| `groups` | Group names | optional user | standard | missing cached groups |
| `getent` | Naming service query | `passwd`, `group` | standard | source unavailable |
| `sudo -l` | Delegated commands | `-U` | standard or elevated | password prompt |
| `find` | Search trees | `-xdev`, `-perm` | standard | permission denied lines |
| `getfacl` | Access control list | `-p` | standard | ACL unsupported |
| `getcap` | File capabilities | `-r` | standard | tool not installed |
| `ls` | Mode and owner | `-l`, `-ld` | standard | none |
| `namei` | Path components | `-l` | standard | none |
| `ps` | Process list | `-ef`, `--forest` | standard | hidden details |
| `crontab` | User schedule | `-l`, `-u` | standard or elevated | no table |
| `systemctl` | Units and timers | `cat`, `list-units` | standard | no systemd |
| `mount` | Mounts and options | none | standard | long output |
| `uname` | Kernel release | `-a` | standard | none |
| `lsmod` | Loaded modules | none | standard | module data hidden |
| `ss` | Sockets and listeners | `-tulpn` | standard for own processes | process names hidden |

### Extended interpretation examples

A `sudo -l` result that lists a command with an editor is a candidate because editors can launch other commands. A `find` result that shows a set-user-ID binary in a standard directory is expected. A `getfacl` result that shows a named user entry on a root-owned script is a candidate because a user can change root-executed code. A `ps --forest` result that shows a root process with a user-owned parent is a candidate. A `mount` result with `nosuid` explains why a set-user-ID bit appears but does not work. Each example shows that interpretation requires a consumer and a constraint, not just a raw value.

### Extended practice questions

1. Explain why `id -u` is useful in scripts.
2. Choose a `find` expression for root-owned world-writable files and explain each flag.
3. Explain why `namei -l` can reveal a writable parent that `ls -l` on the file does not.
4. Describe what `CapEff` in `/proc/self/status` means.
5. Explain why `systemctl cat` may differ from the on-disk unit file.
6. State how `mount` options can invalidate an otherwise interesting candidate.

## Detection

Native enumeration is normal administration. Detection focuses on breadth and context. A process that runs many identity and permission checks in a short period, especially after an unusual parent process, is notable. Central logging and process lineage help. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Hardening is not directed at the commands but at what they reveal. Reduce the number of interesting findings. Maintain baselines of SUID files, capabilities, schedule entries, and world-writable directories. Review after software changes. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Delete collected output from shared locations. Restore the snapshot. Confirm no files were created outside the lab evidence folder. Keep only approved evidence.

## Summary

Native commands provide reproducible evidence for privilege analysis. Use `id` and `whoami` for identity, `sudo -l` for delegation, `find`, `getcap`, and `getfacl` for files, `ps` and `/proc` for processes, `systemctl` and `crontab` for schedules and services, and `mount` for constraints. Verify every automation lead with these commands.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for Linux native enumeration commands. The routine works on Linux and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are delegation, file metadata, and ps -ef. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- delegation: the starting fact that gives the rest of the analysis context.
- file metadata: the condition that makes a configuration meaningful rather than merely unusual.
- process state: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use sudo -l and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with getfacl and follow the path they name.
4. What does ps -ef add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A sudo policy entry with a wildcard was compared with a set-user-ID file listing and a process tree before a hypothesis was written. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

### Troubleshooting matrix

| Observation | Likely explanation | Safe response |
|---|---|---|
| Command returns nothing | Configuration absent on this build | Record the exact command and the empty result |
| Access denied | Restricted object or missing right | Record as a limitation, do not bypass |
| Result differs from expectation | Stale state or wrong context | Check identity and re-read the source |
| Marker not created | Consumer did not run | Check the trigger and the input path |
| Effect appears without a test | Another process created the artifact | Re-run with timestamps and stop if unclear |

### Cross-references

The practical hub is [[Linux-Privilege-Escalation]] for Linux work and [[Windows-Privilege-Escalation]] for Windows work. Identity background is in [[User-and-Group-Enumeration-PE]]. Defense is in [[Mitigation-and-Hardening-PE]] and detection in [[Privilege-Escalation-Detection]]. Follow the specific mechanism in the related note rather than repeating its explanation here.

### Reporting checklist

Include the exact commands, the output lines that matter, the identity before and after, the configuration that named the consumer, the permission evidence, the marker result, and the restoration confirmation. State the platform and version. Record rejected candidates with reasons. Do not present a tool highlight as evidence. State that the lab was authorized and disposable.

### Self-check exercise

Repeat the observation once without the workbook, then compare the result with the sequence above. Note any step you skipped and what consequence it had. If the conclusion changed after a step was added, the skipped step was important. Keep this comparison in the study notes, not in the engagement report. The goal is a habit that produces reproducible findings under time pressure.

## References

- [id(1) — Linux manual page](https://man7.org/linux/man-pages/man1/id.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [find(1) — Linux manual page](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [getfacl(1) — Linux manual page](https://man7.org/linux/man-pages/man1/getfacl.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [getcap(8) — Linux manual page](https://man7.org/linux/man-pages/man8/getcap.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [proc(5) — Linux manual page](https://man7.org/linux/man-pages/man5/proc.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [systemctl — systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) — freedesktop.org. Accessed 2026-11-26.
- [sudoers manual](https://www.sudo.ws/docs/man/sudoers.man/) — sudo project. Accessed 2026-11-26.
- [crontab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/crontab.5.html) — Linux man-pages project. Accessed 2026-11-26.
