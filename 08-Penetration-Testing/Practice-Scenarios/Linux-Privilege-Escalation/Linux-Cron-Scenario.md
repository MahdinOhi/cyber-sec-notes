---
title: "Scenario: Linux Cron - Validating Scheduled Task Boundaries"
aliases:
  - Linux Cron Scenario
tags:
  - penetration-testing
  - scenario
  - privilege-escalation
  - linux
  - cron
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Linux Privilege Escalation
difficulty: Intermediate
---

# Scenario: Linux Cron - Validating Scheduled Task Boundaries

This scenario teaches privilege analysis of scheduled tasks on Linux. You work on a deliberately vulnerable virtual machine where a root-owned cron job reads or executes a file that a low-privilege user can influence. You learn how cron works, how to read its configuration, and how to validate the boundary safely.

> [!info]+ Key idea
>
> A scheduled job runs with the privileges of its owner. In this lab you find a root-owned job that trusts a writable file, then prove the boundary failure with a harmless action and clean up every change.

---

## Scenario Title

Linux Cron - Validating a Root-Owned Scheduled Job That Trusts User-Writable Files

---

## Difficulty Level

Intermediate. You should have completed [[Linux-Local-Enum-Scenario]] or have equivalent enumeration experience. Read [[Cron-and-Scheduled-Tasks-Linux]] and [[Permission-Misconfigurations]] before you start. [[Sudo-Misconfigurations]] is useful background for the idea of a privileged helper.

The difficulty is moderate because timing matters. A cron job runs on a schedule, so you must observe, wait, and verify without rushing.

---

## Estimated Completion Time

Five to six hours. This includes setup, configuration review, safe validation with a controlled wait, evidence capture, and reporting.

---

## Learning Objectives

By the end of this scenario you can:

1. Read system and user crontab configuration without changing it.
2. Identify a root-owned job and the file it trusts.
3. Validate the boundary with a reversible marker action.
4. Restore the original input file after capturing evidence.
5. Recommend restrictive permissions on inputs used by privileged jobs.

---
## Background Story

A fictional company runs a training lab with a Linux virtual machine. A maintenance script on that machine runs every minute as root. The script was written for the course and contains a deliberate mistake. It reads a configuration file from a directory that the low-privilege user can write.

The company gives you a low-privilege account and asks whether this scheduled job creates a privilege boundary problem. You are authorized to validate the issue on this machine only. You must use a harmless action, avoid persistent change, and clean up afterward.

The story is fictional. The machine is local and isolated. You never test scheduled tasks on a production system without written permission.

---

## Lab Architecture

The lab has one vulnerable Linux virtual machine and one attacker workstation on an isolated network. The target runs the cron daemon and a root-owned scheduled job. The job calls a script that reads a file from a user-writable location.

Licensing and availability note. Use a deliberately vulnerable Linux image from a trusted project or a standard Linux virtual machine with a course-provided cron misconfiguration. If you download an image, verify its current availability, license, and source from the official project page. Keep the virtual machine on a host-only or internal network. Do not expose any service to the internet. Treat specific configuration paths in external guides as distribution-dependent and confirm them on your own machine.

Cron is a time-based job scheduler. A daemon named `crond` reads crontab files and runs commands at defined times. System-wide jobs live in `/etc/crontab` and in directories such as `/etc/cron.d`, `/etc/cron.hourly`, and `/etc/cron.daily`. Individual users can have their own crontabs. A crontab line includes minute, hour, day of month, month, day of week, the user account, and the command. The user field is present in system crontabs but absent in user crontabs.

The privilege boundary comes from the owner field. A job listed as root runs with root privileges. If that job reads a file a low-privilege user can change, the user can influence what root executes. [[Cron-and-Scheduled-Tasks-Linux]] explains this pattern in detail.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- The vulnerable Linux virtual machine with the course-provided cron job.
- The low-privilege account supplied by the instructor.
- A terminal emulator or SSH client on the workstation.
- A text editor for notes.
- A clock or timer to observe the scheduled interval. The system clock on the workstation is enough.

Confirm that the cron daemon is running on the lab machine.

```bash
ps aux | grep '[c]ron'
```

Purpose and explanation. This command lists processes whose command line contains `cron`. The bracket pattern avoids matching the `grep` process itself. A typical result shows a `crond` or `cron` process. If no process appears, the lab is not in the intended state. Tell your instructor rather than starting the daemon yourself, because starting it changes system state.

---

## Network Topology

The attacker connects to the vulnerable virtual machine over the isolated network. All configuration reading and validation happens locally on that machine.

```mermaid
flowchart TD
  A["Attacker workstation"] --> B["SSH or console"]
  B["SSH or console"] --> C["Isolated lab network"]
  C["Isolated lab network"] --> D["Vulnerable Linux virtual machine"]
  D["Vulnerable Linux virtual machine"] --> E["Low privilege shell"]
  E["Low privilege shell"] --> F["Read cron configuration"]
  F["Read cron configuration"] --> G["Identify root job"]
  G["Identify root job"] --> H["Inspect writable input file"]
  H["Inspect writable input file"] --> I["Harmless validation"]
```

Read the diagram from top to bottom. You read the cron configuration, identify the root job, inspect the file it trusts, and then perform a harmless validation. Each step needs evidence.

Verify that the virtual machine is reachable and that your account is low privilege before you begin.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One Linux virtual machine at the lab address assigned by your instructor.
- Authorized account. The single low-privilege account supplied for the exercise.
- Allowed activity. Reading cron configuration, inspecting the job script, writing to the specific lab file named by the instructor, waiting for one scheduled run, and cleaning up all changes.
- Prohibited activity. Editing system crontab files, changing the cron daemon configuration, adding new scheduled jobs, using destructive commands, adding persistence, and testing outside the lab.
- Test window. A recorded block of time that includes at least one scheduled interval.
- Emergency stop. Stop if the virtual machine becomes unresponsive or if the job behaves unexpectedly.

Use [[Scope-Definition]] and [[Testing-Boundaries]] for framing. Permission to read cron configuration is not permission to edit it. Keep the scope file with your evidence.

> [!warning+] Harmless action only
>
> Your validation must use a harmless action such as writing a marker to a file in your own home directory. Do not use a command that deletes data or changes system configuration. The job runs as root, so a mistake has a wide effect.

---

## Initial Conditions

Check these conditions before you begin.

- The virtual machine is restored to a clean snapshot.
- The low-privilege account works.
- The cron daemon is running.
- The course-provided job and its input file are present.
- A snapshot exists for the virtual machine.
- Your notes contain the scope summary and a timestamp.

Connect and confirm identity.

```bash
whoami
id
date
```

Purpose and explanation. These commands confirm your account and show the current system time. The `date` command matters because cron runs on a schedule. Record the time so you can correlate a job run with your evidence. A typical result shows a non-root user and the lab clock time.

---

## Starting Information

You receive the following brief.

- The machine is a Linux training virtual machine.
- You have one low-privilege account.
- A root-owned cron job runs every minute.
- The job calls a script that reads a file from a shared location.
- The client wants a validated boundary failure with a harmless action, plus a root cause.

This is a gray-box start. You know the schedule and the general problem but not the exact file path. Write down your assumption that the shared file is writable by your account. You will confirm it.

---

## Reconnaissance Tasks

Begin by reading cron configuration without changing it.

1. Read the system crontab file.
2. List the cron directories and read any files you are allowed to read.
3. Check your own crontab with a read-only command.
4. Note the schedule, the owner, and the command for each job.
5. Identify the course-provided job from the lab brief.

Use the following commands.

```bash
cat /etc/crontab
ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily 2>/dev/null
crontab -l 2>/dev/null
```

Purpose and explanation. The `cat` command prints the system crontab. The `ls -la` command lists cron directories with permissions. The `crontab -l` command lists your own crontab, and the redirection hides the message that appears if you have none. A typical system crontab includes comment lines and job entries with a user field. Record the exact job line for the course-provided job. Do not edit any of these files.

---

## Enumeration Tasks

Inspect the job script and the file it trusts.

1. Read the script that the job calls. Note the interpreter and the file path it reads.
2. Check permissions on that file and its parent directory with `ls -l` and `ls -ld`.
3. Check whether your account can write to the file or replace it.
4. Note any environment variables the script uses, such as PATH.
5. Note the output destination of the job. Some jobs write to a log, others to a user's home directory.

Use the following commands. Replace the path with the one from your own lab.

```bash
cat /opt/lab/scripts/maintenance.sh
ls -l /opt/lab/scripts/maintenance.sh
ls -ld /opt/lab/shared
ls -l /opt/lab/shared/task.conf
```

Purpose and explanation. These commands read the script and show permissions on the script, its directory, and the input file. A typical result shows a root-owned script and a shared file that your account can write. Treat external guide output as illustrative. Your own lab is authoritative.

If you cannot read a file, record the permission error. It may mean that the boundary holds.

---

## Vulnerability Analysis Tasks

Form a hypothesis before you act.

1. Confirm that the job runs as root.
2. Confirm that the script reads a file your account can change.
3. Predict what the script will do with a changed value.
4. Choose a harmless action that proves the script ran with root privileges. A marker file in your home directory is enough. [[Local-Code-Execution-Concepts]] describes proof of execution.
5. Write the precondition and predicted observation in your notes.

Use a note format like this.

```text
Candidate C1
  Job: root-owned maintenance job, interval one minute
  Trusted file: /opt/lab/shared/task.conf
  Writable by: low-privilege lab user
  Prediction: a changed value in that file is used by the root job
  Planned proof: harmless marker file owned by root in my lab home directory
  Status: hypothesis only
```

Purpose and explanation. This text block is a note template, not executable code. It records your reasoning before you change anything. That order protects you from acting on a guess. Do not paste the exact command here. The point is to understand the boundary.

Add one hypothesis you expect to be disproved, such as a job whose input file is not writable. Testing it shows that you are looking for evidence rather than only for failures.

---

## Exploitation Validation Tasks

Validate the hypothesis with one controlled change and one scheduled run.

Rules for validation.

- Change only the specific file named in your scope.
- Use a harmless marker action. Do not delete, overwrite system files, or change configuration.
- Wait for one scheduled interval. Do not start the job manually unless your instructor explicitly authorizes it.
- Record the exact change, the time, and the result.
- Remove your change immediately after capturing evidence.

Proof of a cron boundary failure means that a marker appeared with root ownership after your low-privilege change. A file owned by root in your home directory is a clear, contained result. If no marker appears, check the schedule and the script path before you conclude that the control held.

After validation, restore the input file to its original content. Keep a copy of the original content in your notes before you change it. [[Exploit-Validation-Methods]] explains what counts as proof.

> [!note]+ No exact payload here
>
> This scenario does not include the exact file content to write. The learning goal is to design a harmless test from the script logic you read. Use an instructor-provided Solutions note only after your hypothesis is complete.

---

## Privilege Analysis Tasks

Analyze the privilege change.

1. Explain why the job inherits root privileges from the crontab owner field. [[Linux-Privilege-Model]] defines process identity.
2. Describe the boundary that failed. Name the trusted file and the missing ownership check.
3. Classify this as vertical escalation. [[Horizontal-vs-Vertical-Privilege-Escalation]] defines the term.
4. Explain why a marker file is proof of execution and not a description of impact. [[Demonstrating-Access-vs-Impact]] covers the difference.
5. Note how a short interval increases how quickly a mistake can repeat. This is why you must clean up promptly.

Do not add a second change to keep a longer presence. That would create persistence, which is outside the scope. [[Persistence-Risk-Assessment]] explains why testers avoid it.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- The cron configuration lines for the job.
- The script contents and permission listings.
- A copy of the original input file content.
- The exact change you made and the time.
- The marker file listing that shows its owner.
- A record that you restored the input file.

Never fabricate output. If you waited two intervals and the result appeared on the second, record that honestly. [[Evidence-Collection-PE]] gives the standard for minimal evidence.

Redact any credential you find in scripts or configuration files. Do not include real personal data.

---

## Reporting Tasks

Write one finding and a short configuration summary.

The finding should include the following parts.

1. Title naming the cron boundary failure.
2. Scope statement with the authorized machine and job.
3. Precondition, including the job owner and the writable file.
4. Reproduction steps with the exact change and the wait interval.
5. Evidence reference.
6. Root cause. State that a privileged job trusted a file controlled by a lower-privilege user.
7. Impact. Describe the real-world risk in plain language and tie it to the harmless proof.
8. Remediation. Recommend root-owned files with restrictive permissions, absolute paths, owned directories, and regular review of scheduled jobs. [[Mitigation-and-Hardening-PE]] covers hardening.
9. Severity using [[CVSS-v4.0]]. Consider the schedule interval as a factor in exploitability. [[Exploitability-Assessment]] helps with that judgment.

The configuration summary should list how many jobs you reviewed and which ones held. Use [[Reporting-in-Penetration-Testing]] for structure.

Write an executive summary without command syntax. A manager needs to know that a routine maintenance job could be influenced by an ordinary user.

---

## Expected Observations

You should observe the following.

- A root-owned cron job runs on a short interval.
- Its script reads a file that your account can write.
- After a harmless change and one interval, a marker file appears with root ownership.
- Your login identity remains unchanged.
- The input file can be restored to its original content.

You should not observe system configuration changes, persistence, or effects on other machines. If any of those happen, stop and restore the snapshot.

Your own lab is authoritative. Do not force results to match this list.

---

## Hints

- If the job does not run, confirm the schedule and the system clock before you change anything else.
- If the marker does not appear, check the script path and the output location.
- If the input file is not writable, record the permission error as a control that held.
- Keep a copy of the original file content before you change it.
- Use a marker that proves execution without changing system state.
- Restore the file immediately after capturing evidence.
- Read [[Cron-and-Scheduled-Tasks-Linux]] in Module 07 if the crontab fields are unfamiliar.

---

## Common Mistakes

- Editing the system crontab during a read-only configuration review.
- Using a destructive command in the trusted file.
- Forgetting to restore the original file content.
- Waiting too long and leaving the change in place.
- Assuming a job runs as the file owner rather than the crontab owner.
- Adding a second job to maintain access.
- Reporting the marker as full impact rather than proof of execution.
- Ignoring a job whose boundary held.
- Testing cron on a machine outside the lab.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Restore the input file to its original content.
2. Remove the marker file from your home directory.
3. Confirm that no new scheduled job exists.
4. Close the SSH session or console window.
5. Save notes and evidence in the dedicated folder.
6. Restore the virtual machine snapshot.

A snapshot restore returns the filesystem to the starting state. If snapshots are unavailable, power off the virtual machine and discard changes according to your lab policy. Confirm that no test process remains running. [[Cleanup-and-Restoration]] explains the professional reason for restoration.

---

## Discussion Questions

1. Why does the crontab owner field matter more than the script file owner?
2. How would a short interval change the urgency of cleanup?
3. What is the difference between proof of execution and business impact here?
4. Why should a tester avoid adding persistence after a successful validation?
5. Which remediation fixes the root cause rather than the symptom?
6. How would you retest after the input file permissions are corrected?
7. What would you tell a manager about scheduled task risk in two sentences?

---

## Further Learning Resources

- [[Cron-and-Scheduled-Tasks-Linux]] for cron internals and configuration fields.
- [[Permission-Misconfigurations]] for writable-file boundaries.
- [[Linux-Local-Enum-Scenario]] for the enumeration pass that precedes this exercise.
- [[Linux-SUID-Scenario]] for a different privilege mechanism.
- [[Persistence-Risk-Assessment]] for why testers avoid lasting changes.
- [[Mitigation-and-Hardening-PE]] for defensive guidance.
- `06-Operating-System-Security/` in this vault for process identity background.

## References
- [Linux man pages - crontab(5)](https://man7.org/linux/man-pages/man5/crontab.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [Linux man pages - cron(8)](https://man7.org/linux/man-pages/man8/cron.8.html) — Linux man-pages project. Accessed 2026-11-26.
- [Linux man pages - credentials(7)](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [MITRE ATT&CK - Scheduled Task/Job](https://attack.mitre.org/techniques/T1053/) — MITRE. Accessed 2026-11-26.
- [MITRE CWE-732 Incorrect Permission Assignment](https://cwe.mitre.org/data/definitions/732.html) — MITRE. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
