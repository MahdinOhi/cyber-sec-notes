---
title: Cron and Scheduled Tasks on Linux
aliases:
  - Cron and Scheduled Tasks Linux
  - Linux Scheduled Job Analysis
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

# Cron and Scheduled Tasks on Linux

> [!info]+ Key idea
>
> A scheduled job runs with the authority of its owner. If a user can change the command, the script it calls, or the environment in which it runs, that user can influence a privileged execution.

> [!warning]+ Authorization boundary
>
> Inspect and modify scheduled jobs only in an intentionally vulnerable lab or an authorized environment. Do not alter production cron tables or systemd timers, and do not use a scheduled job to read real data.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, file paths, and output shapes are illustrative and were not executed on a live host.

Linux has several schedulers. The traditional cron daemon reads tables from `/etc/crontab`, `/etc/cron.d/`, and per-user spool files. Systemd timers offer a newer mechanism with units and triggers. Anacron handles jobs on systems that are not always running. All of them share one property: the job runs later, under an identity chosen at configuration time, using input files and environment settings that may be writable by someone else. This note explains how to enumerate scheduled work and how to decide whether a job is a path. [[Writable-Files-and-Directories]] and [[PATH-Hijacking]] cover the two most common links in the chain.

## 1. Fundamentals

### What cron does

Cron is a daemon that wakes at intervals and runs commands according to tables. Each table line has five time fields followed by a command. The time fields specify minute, hour, day of month, month, and day of week. A special field may name the user under whom the command runs. System-wide tables include that user field; per-user tables do not, because the owner is implied by the spool file.

A user can list their own table with `crontab -l`. A root user can list another user's table with `crontab -u <user> -l`. System tables are plain files that can be read according to their permissions. The directory form, `/etc/cron.hourly/`, `/etc/cron.daily/`, `/etc/cron.weekly/`, and `/etc/cron.monthly/`, contains executable scripts run by a trigger from `/etc/crontab` or a timer.

### Why scheduled jobs matter for privilege

A job that runs as root is a delayed privileged execution. If any input to that execution is writable by a standard user, the user controls part of a root action. The input may be the script file, a configuration file the script reads, a directory in the command search path, or an environment variable such as `PATH` or `SHELL`. The delay does not reduce the privilege; it only changes when the action occurs.

### Systemd timers

A systemd timer unit defines when another unit, usually a service, is activated. The timer and service are files under systemd directories. The service unit has an `ExecStart` line and a `User` line. If the service runs as root and the executable is writable, the result is the same as a cron issue. Timers are more visible through `systemctl list-timers --all` and `systemctl cat`. A complete lab review includes both cron and timers.

### anacron and other schedulers

anacron runs jobs that were missed when the machine was off, using configuration in `/etc/anacrontab`. Container images and minimal distributions may use busybox cron or no scheduler at all. Record which scheduler is present. A job found in one mechanism may have no equivalent in another.

## 2. Core theory

### The environment of a scheduled job

Cron runs commands with a small, predictable environment. It does not read the user's shell profile. Variables such as `PATH`, `SHELL`, `HOME`, and `MAILTO` come from the cron table or a default set. A root cron job often has a default `PATH` such as `/usr/bin:/bin`. If a script called by the job invokes a command by bare name and a directory earlier in `PATH` is writable, the executed program can differ from what the administrator intended. That is [[PATH-Hijacking]] in a scheduled context.

Systemd services have a different environment. They inherit from the manager and from `Environment=` and `EnvironmentFile=` directives in the unit. A writable environment file can change how a root service behaves. [[Service-Misconfigurations-Linux]] covers that case.

### The trust chain of a scheduled job

A scheduled job has a chain of trust. The table names a command. The command may be a script. The script may read configuration or call other commands. Each link is an input that someone can influence. The tester draws the chain and marks who can write each link. A privileged job with a single writable link is a candidate. A job whose links are all root-owned is not.

### Delayed execution and evidence

Because the job runs later, evidence must include the schedule. Record the time fields, the current time, and the observed execution time. If the job runs once a day, waiting may not fit the lab window. Use the lab-provided run control if the rules of engagement permit it, or record the limitation. Never trigger a production job manually without authorization.

### File location matters

Different locations carry different identity and parsing rules. A line in `/etc/crontab` includes a user field. A line in `/etc/cron.d/` follows the same format. A per-user table does not include a user field. A script in `/etc/cron.daily/` runs as root by default. A test that assumes the wrong format can misread the effective identity. Record the source location for every job.

## 3. Technical internals

### Enumerating cron tables

Illustrative lab commands:

```bash
# Illustrative commands. NOT_TESTED on a live host.
crontab -l
ls -la /etc/cron* /var/spool/cron/crontabs
cat /etc/crontab
cat /etc/anacrontab
grep -R "" /etc/cron.d/ 2>/dev/null
```

`crontab -l` prints the current user's table. Listing `/etc/cron*` shows system directories and files. `cat /etc/crontab` shows the system table. `grep -R ""` prints all lines in `/etc/cron.d/`. Expected output is a set of schedule lines and script paths. Interpretation asks for each job: who owns it, under which identity it runs, and what it reads.

Common errors include an empty user table, which is normal, and permission denied when reading another user's spool file. Limitations include distributions that store spool files elsewhere, and containers with no cron daemon. Record the distribution and scheduler version.

### Enumerating systemd timers

```bash
# Illustrative commands. NOT_TESTED on a live host.
systemctl list-timers --all
systemctl list-unit-files --type=timer
systemctl cat lab-backup.timer
systemctl cat lab-backup.service
```

`list-timers` shows active timers and next trigger times. `list-unit-files` lists installed timer units. `systemctl cat` prints merged unit content, including drop-in overrides. Expected output is a table of timers and unit definitions. Interpretation focuses on the `ExecStart` path, the `User` directive, and environment directives. An `ExecStart` pointing into a writable directory is a candidate. A missing `User` directive usually means root.

### Checking the script and its inputs

```bash
# Illustrative commands. NOT_TESTED on a live host.
ls -l /usr/local/sbin/lab-sync.sh
getfacl /usr/local/sbin/lab-sync.sh
cat /usr/local/sbin/lab-sync.sh
grep -n "PATH\|source\|\." /usr/local/sbin/lab-sync.sh
```

`ls -l` shows owner and mode. `getfacl` shows named entries. `cat` shows the script content. The `grep` looks for path and sourcing references. Interpretation asks whether the script calls commands by bare name, reads a writable configuration file, or sources a file from a user-controlled directory. Each of those is a link in the trust chain.

### Safe lab demonstration

The lab contains a root cron job that runs a harmless script. The script writes a marker file to a root-owned directory. The lab owner deliberately places the script in a directory writable by a standard user. The tester records the cron line, the script permissions, and the directory permissions. With the rules of engagement permitting a lab change, the tester places a harmless marker-writing version of the script. When the job runs, a root-owned marker appears. The tester records the timestamp and file owner. No real data is read and no shell is started.

## 4. Practical implementation

### Lab preparation

Use a disposable Linux virtual machine with cron or systemd timers active. Create one fictional standard user. Configure one root job with a writable script and one root job that is correctly protected. Snapshot the machine. Define which changes are allowed and which directories may hold markers.

### Step-by-step workflow

1. Record identity and scheduler with `id`, `crontab -l`, and `systemctl list-timers --all`.
2. Read every system table and cron directory.
3. Read every timer and its associated service unit.
4. For each job, write the schedule, identity, command, and input files in a worksheet.
5. Check permissions on each command and input file.
6. Form a hypothesis for any writable link.
7. Validate with a harmless marker in the lab.
8. Record the execution time, file ownership, and command output.
9. Restore the snapshot.

### Expected output and interpretation

Expected output is a list of jobs and permission lines. A correctly protected root job has a root-owned script in a root-owned directory with no writable configuration. A candidate has at least one writable link. Interpretation must distinguish a writable script from a writable directory that merely contains the script. Deleting and recreating a file in a directory without a sticky bit is possible even when the file itself is not writable. [[Writable-Files-and-Directories]] explains this difference.

### Common errors

- Assuming a cron job runs immediately. Record the schedule and wait or use an authorized trigger.
- Misreading the user field in a per-user table. Per-user tables do not have one.
- Ignoring `/etc/cron.d/` files that do not end with a newline. Some cron implementations ignore them.
- Forgetting that a `PATH` inside the script may differ from the cron table's `PATH`.
- Treating an empty timer list as proof that no scheduler exists. Check cron separately.

## 5. Advanced practice

### Chaining schedule with path and permissions

A root cron job may call a script by bare name, and the cron `PATH` may include a user-writable directory. That combines this note with [[PATH-Hijacking]]. A root job may also read a configuration file from a writable directory, combining with [[Permission-Misconfigurations]]. A complete report names every link. Remediation can target the schedule, the permission, or the command resolution. Prefer the change that removes the most chains.

### Timer units versus cron

Systemd timers provide finer controls such as `Persistent`, `AccuracySec`, and `RandomizedDelaySec`. They also integrate with service sandboxing directives. A migration from cron to timers can improve security if the service unit drops capabilities and uses `ProtectSystem`. It can reduce security if the new service unit has a writable `ExecStart`. Compare both forms in the lab before recommending a migration.

### Automation with enumeration scripts

LinPEAS and Linux Smart Enumeration collect cron entries, timer units, and file permissions. [[LinPEAS-and-Linux-Smart-Enumeration]] explains how to interpret a flagged job. The scripts cannot tell whether a job's input is genuinely writable by the current identity in all cases. Manual permission checks remain the verification method.

### Practice questions for the lab

1. List every scheduled job on the lab host and state the identity under which each runs.
2. Explain why a per-user crontab has no user field while `/etc/crontab` does.
3. Find a root job whose script is in a writable directory and describe the trust chain.
4. Compare the `PATH` in a cron table with the `PATH` in an interactive shell. Explain the difference.
5. Use `systemctl cat` on a timer and its service. Identify the executable and its owner.
6. Describe how you would verify that a remediation removed the path without breaking the job.

## Extended discussion

### Glossary for scheduled work

A schedule expression is the set of time fields that decides when a job runs. A spool file is the per-user table stored under the cron spool directory. A drop-in is a small configuration file that overrides part of a systemd unit. A trigger is the event that activates a timer. An environment file is a plain-text file of variable assignments read by a service. A trust chain is the sequence of inputs a job consumes before it performs an action. A marker is a harmless file used to prove that an action happened. These terms appear in findings and in tool output, so knowing them prevents misreadings.

### Worked case: the writable script in a protected directory

A lab host has a root cron job that runs `/usr/local/sbin/lab_sync.sh` every ten minutes. The script itself is root-owned with mode 0755. The directory `/usr/local/sbin` is root-owned with mode 0755. On the surface the job looks safe. The tester then reads the script and finds that it calls a helper by bare name, `lab_helper`, and that the cron table sets `PATH=/opt/lab/bin:/usr/bin:/bin`. The directory `/opt/lab/bin` is owned by a standard lab user. The trust chain is: cron table names the script, script calls a helper by bare name, cron `PATH` points first to a writable directory. The candidate is real even though the script is protected. The safe proof places a harmless helper in `/opt/lab/bin` that writes a marker. The next run creates a root-owned marker. The finding names two root causes: an unsafe `PATH` in the job environment and a writable directory ahead of trusted system directories. Remediation sets `PATH=/usr/bin:/bin` and removes the writable directory from the schedule environment.

### Worked case: the systemd timer with a writable environment file

A lab service unit runs as root and reads `/etc/lab/lab.env` through `EnvironmentFile=`. The file is owned by the lab user because it was created during development. The timer activates the service once an hour. The tester checks the unit with `systemctl cat`, reads the environment file, and confirms ownership. The service uses the variable `LAB_TARGET` as a destination path. Changing the variable to a lab marker path changes where the root service writes. The chain has two links: a writable environment file and a privileged consumer. Remediation makes the file root-owned with mode 0600 and moves it to a protected directory. Verification reruns the service and confirms the original destination is used.

### Troubleshooting the lab

| Symptom | Likely cause | Safe response |
|---|---|---|
| Job never runs | Scheduler stopped or schedule misread | Check daemon state and time fields |
| Marker not created | Script path differs from the documented path | Read the actual job definition |
| Permission denied on marker | Mandatory policy or read-only mount | Record the constraint and stop |
| Timer not listed | Timer unit not enabled | Check unit files, do not enable in production |
| Output goes to mail | `MAILTO` default | Record the message source, do not read real mail |

### Reporting guidance

A scheduled-job finding must include the exact schedule line or unit content, the effective identity, the writable input, the observed execution time, and the marker evidence. State whether the job was triggered naturally or by a lab control. If it was triggered manually, say so. Do not claim that the job would run at a specific time on a production host unless the schedule was read there. Separate the finding about the schedule from any finding about the script's code quality. A reviewer should be able to reconstruct the chain from the evidence alone.

### Practice questions

1. Explain why a root script can still be a path when its directory is protected.
2. Draw the trust chain of one job on the lab host and label each input with its owner.
3. Compare `crontab -l` with `/etc/crontab` and explain the user field difference.
4. Use `systemctl cat` on a service unit and identify every file it reads at startup.
5. Describe how you would verify that a tightened `PATH` removed the path without breaking the job.
6. Explain why waiting for a daily job may be impractical and how to record that limitation.

## Additional evidence notes

Save the schedule source, the exact time fields, the job identity, the permission listing for every input, and the marker metadata together. State whether the job ran naturally or was triggered by a lab control. Confirm after restoration that the original schedule and script are in place. A reviewer should be able to reconstruct the trust chain without re-running the job.

## Detection

Useful signals include a change to a root-owned job script, a new cron entry, a new timer unit, a marker file created by a scheduled process, and a root process spawning a command from a user-owned directory. `auditd` can watch writes to cron tables, cron directories, and systemd unit directories. File integrity monitoring can detect mode changes on job scripts. Central logging prevents local tampering. Correlate a file change with the next scheduled execution time. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Keep job scripts and their directories owned by root and not writable by others. Use absolute paths in every scheduled command. Set an explicit and safe `PATH` in cron tables. Protect environment files used by systemd services. Remove jobs that are no longer needed. Review timers and cron entries after software installation. Use service sandboxing directives where practical. Monitor changes to schedule definitions. [[Mitigation-and-Hardening-PE]] gives the full checklist.

## Cleanup

Restore the original job definitions and file permissions from the snapshot. Delete marker files and test scripts. Confirm that cron and timer lists match the original state. Remove any entries added for the exercise. Keep only approved evidence. Report any change that could not be restored.

## Summary

Scheduled jobs are delayed privileged executions. Enumerate user tables, system tables, cron directories, anacron configuration, and systemd timers. For each job, draw the trust chain and mark who can write each link. Validate only with harmless lab markers, then restore the machine.

## References

- [crontab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/crontab.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [cron(8) — Linux manual page](https://man7.org/linux/man-pages/man8/cron.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [anacrontab(5) — Linux manual page](https://man7.org/linux/man-pages/man5/anacrontab.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [systemd.timer — systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) — freedesktop.org. Accessed 2026-11-26.
- [systemd.service — systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html) — freedesktop.org. Accessed 2026-11-26.
- [systemctl — systemd documentation](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) — freedesktop.org. Accessed 2026-11-26.
- [find(1) — Linux manual page](https://man7.org/linux/man-pages/man1/find.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
