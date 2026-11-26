---
title: "Scenario: Linux Local Enumeration - Reading the Privilege Boundary"
aliases:
  - Linux Local Enumeration Scenario
tags:
  - penetration-testing
  - scenario
  - privilege-escalation
  - linux
  - enumeration
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Linux Privilege Escalation
difficulty: Beginner
---

# Scenario: Linux Local Enumeration - Reading the Privilege Boundary

This scenario teaches local enumeration on a Linux host. You start with a low-privilege shell on a deliberately vulnerable virtual machine. Your task is to understand your identity, the system configuration, and the privilege boundaries before you try to cross them. This is a beginner exercise. It does not reveal a full escalation path.

> [!info]+ Key idea
>
> Local privilege analysis starts with careful reading of identity, permissions, processes, and configuration. In this lab you build a map of the Linux privilege boundary using native commands before you test any weakness.

---

## Scenario Title

Linux Local Enumeration - Mapping Identity, Permissions, and Privilege Boundaries from a Low-Privilege Shell

---

## Difficulty Level

Beginner. You should be comfortable with a Linux shell and basic commands such as `ls`, `id`, and `cat`. Read [[Introduction-to-Privilege-Escalation]] and [[Linux-Privilege-Model]] first. Those notes define the terms used here. [[Linux-Native-Enumeration-Commands]] provides deeper command documentation in Module 07.

The difficulty is low because the commands are simple. The challenge is interpretation. A long output list is not useful until you can say what each item means.

---

## Estimated Completion Time

Three to four hours. This includes lab setup, working through the command groups, recording findings, and writing a short analysis report.

---

## Learning Objectives

By the end of this scenario you can:

1. Read your UID, GID, group memberships, and environment.
2. Inventory files, processes, and scheduled jobs with native commands.
3. Separate a raw observation from your interpretation of it.
4. Identify candidate privilege boundaries for later validation.
5. Explain the Linux privilege model in a short boundary paragraph.

---
## Background Story

A fictional company runs a training lab with a Linux virtual machine that has several intentional misconfigurations. The company gives you a low-privilege account on that machine. The account represents a user who has gained a foothold through an unrelated application flaw. Your assignment is to describe the local privilege boundary. You are not asked to become root in this scenario.

This framing matters. In a real engagement, a tester who gains a shell must first understand where they are. Jumping straight to escalation produces messy evidence and can miss the real risk. The company wants a clean map of identity, file permissions, running processes, scheduled work, and installed software.

The story is fictional. The machine is a local virtual machine you own. You never run these commands on a production system without written permission.

---

## Lab Architecture

The lab uses one vulnerable Linux virtual machine and one attacker workstation on an isolated network. The vulnerable machine has a low-privilege user account. The attacker workstation connects through a terminal emulator or a virtual machine console. You do not need network exploitation to start; the instructor provides the local account.

Licensing and availability note. You can use a deliberately vulnerable Linux distribution from a trusted project, or a standard Linux virtual machine with a few intentional misconfigurations applied by your instructor. If you download a vulnerable image, verify its current availability, license, and source from the official project page before use. Virtualization products have their own licenses. Check the terms for your use case. Keep the virtual machine on a host-only or internal network and never expose it to the internet.

The Linux privilege model is built on identities and permissions. Every process runs as a user identifier (UID) and a group identifier (GID). Files carry read, write, and execute permissions for owner, group, and others. A privileged process can act with root identity. Linux capabilities divide root powers into smaller units. Scheduled jobs can run with the privileges of their owner. Each of these is a boundary you will observe.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- A vulnerable or intentionally misconfigured Linux virtual machine.
- A low-privilege account on that machine, supplied by the instructor.
- An attacker workstation with a terminal emulator and an SSH (secure shell) client, or direct console access.
- A text editor on the workstation for notes.
- Optional: a copy of LinPEAS or Linux Smart Enumeration from its official source. Only run such tools on your own lab, and verify current source and license first. [[LinPEAS-and-Linux-Smart-Enumeration]] explains their role.

Confirm your shell access.

```bash
whoami
id
hostname
```

Purpose and explanation. The `whoami` command prints your current user name. The `id` command prints your UID, GID, and group memberships. The `hostname` command prints the machine name. Run these on the lab virtual machine only. A typical result shows a non-root user with a UID above 0. If the result shows root, you are not in the intended starting condition. Tell your instructor and reset the lab.

---

## Network Topology

The attacker workstation connects to the vulnerable virtual machine over the isolated network. All commands in this scenario run locally on the target after you connect.

```mermaid
flowchart TD
  A["Attacker workstation"] --> B["Terminal or SSH client"]
  B["Terminal or SSH client"] --> C["Isolated lab network"]
  C["Isolated lab network"] --> D["Vulnerable Linux virtual machine"]
  D["Vulnerable Linux virtual machine"] --> E["Low privilege shell"]
  E["Low privilege shell"] --> F["Identity and permission data"]
  E["Low privilege shell"] --> G["Processes and services"]
  E["Low privilege shell"] --> H["Scheduled jobs"]
```

Read the diagram from top to bottom. You connect from your workstation to the lab virtual machine. Once connected, you work from a low-privilege shell. The shell lets you read three categories of information. Each category is a section of your report.

Verify that the virtual machine is on the lab subnet. Confirm that it has no route to the public internet that would expose it accidentally.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One Linux virtual machine at the lab address assigned by your instructor.
- Authorized account. The single low-privilege account supplied for the exercise.
- Allowed activity. Reading system configuration, listing files and processes, and recording observations.
- Prohibited activity. Changing system files, adding users, installing software, starting services, scanning outside the lab subnet, and attempting escalation in this beginner scenario.
- Test window. A recorded block of time.
- Emergency stop. Stop if the virtual machine becomes unresponsive.

Use [[Scope-Definition]] and [[Authorization-and-Written-Permission]] for framing. A local shell is not a license to change the machine. Keep the scope file with your notes.

> [!warning]+ Read-only local work
>
> This scenario authorizes observation only. Do not modify files or create users. Do not run any tool that changes system state. Escalation belongs to later scenarios with their own scope.

---

## Initial Conditions

Check these conditions before you begin.

- The virtual machine is running and reachable from the workstation.
- The low-privilege account works.
- A snapshot exists for the virtual machine.
- Your notes contain the scope summary and a timestamp.
- You know the lab address and the account name.

Connect with SSH if the lab provides it.

```bash
ssh labuser@192.168.56.40
```

Purpose and explanation. This command opens a secure shell session to the lab virtual machine. Replace the user name and address with your own lab values. If the lab uses console access instead, use your virtualization platform's console window. A successful connection shows a shell prompt for the low-privilege user. A connection refused error means the service is not running or the address is wrong. Do not proceed until you have a shell.

---

## Starting Information

You receive the following brief.

- The machine is a Linux virtual machine in a training lab.
- You have one low-privilege account.
- You do not have the root password.
- The client wants a description of the privilege boundary, not an escalation.
- No vulnerability list is provided.

This is a gray-box start. You know the operating system and your account, but not the configuration. Write down your assumptions. Record the date and time of each command block so your evidence has a timeline.

---

## Reconnaissance Tasks

Reconnaissance on a local host means gathering context.

1. Record the kernel version and distribution. Use `uname -a` and the distribution release file.
2. Record your identity and group memberships with `id`.
3. List environment variables and note any path settings.
4. Check the current working directory and home directory permissions.
5. Note the system uptime and time zone. These help correlate logs later.

Use the following commands on the lab machine.

```bash
uname -a
cat /etc/os-release
id
pwd
echo "$PATH"
```

Purpose and explanation. The `uname -a` command prints kernel and architecture details. The `cat /etc/os-release` command prints distribution information. The `id` command shows identity and groups. The `pwd` command prints the current directory. The `echo "$PATH"` command shows the command search path. A typical result names a Linux distribution and a kernel version. Record the exact values from your own lab. Do not assume that a kernel version is vulnerable without checking a trustworthy source. [[Kernel-Vulnerabilities-PE]] covers that topic in depth.

---

## Enumeration Tasks

Build a structured inventory of privilege-relevant information.

Work through these command groups and save the output to your notes.

1. Users and groups. Read `/etc/passwd` and `/etc/group`. Note accounts with a shell and privileged group memberships.
2. File permissions. List your home directory and key system directories with `ls -la`. Note world-writable files and directories.
3. Processes. Run `ps aux` and note processes running as root.
4. Scheduled work. Read `/etc/crontab` and list `/etc/cron.*` directories. Note jobs and their owners.
5. Installed software. List packages where possible. Note any tool that may run with elevated privileges.

The following command groups these checks in a readable way.

```bash
id
ls -la /home
ls -ld /tmp /var/tmp /dev/shm
ps aux | head -n 30
cat /etc/crontab 2>/dev/null
ls -la /etc/cron.d /etc/cron.daily 2>/dev/null
```

Purpose and explanation. Each line here reads one category of information. The `ls -ld` command shows directory permissions rather than their contents. The `ps aux` command lists processes with their owners. The pipe to `head` limits output. The redirection to `/dev/null` suppresses errors for paths that may not exist. A typical result shows several root-owned processes and system cron directories. Treat any sample output in external guides as illustrative. Your own lab output is authoritative.

Do not paste large dumps into your report. Summarize what matters and keep the raw output in a local evidence file.

---

## Vulnerability Analysis Tasks

Turn the inventory into observations about the privilege boundary.

1. Note any account with UID 0 other than root. Such an account has full privileges.
2. Note group memberships that grant special access, such as a group that can read privileged files.
3. Note world-writable directories. A world-writable directory can allow a user to place or replace files that another process later reads.
4. Note root-owned processes and ask what inputs they accept.
5. Note cron jobs and ask who controls the files those jobs read or execute.

Use a note format that separates observation from meaning.

```text
Observation L2
  Command: ls -ld /tmp
  Observed: directory permissions allow all users to write
  Meaning: a shared writable location exists
  Status: observation only
```

Purpose and explanation. This text block is a note template, not executable code. It forces you to record the command, the raw observation, and your interpretation separately. That separation prevents a report from overclaiming. [[Permission-Misconfigurations]] explains how writable locations become security issues. [[Cron-and-Scheduled-Tasks-Linux]] covers scheduled work.

Do not label an observation as a vulnerability yet. A finding needs validation in a later scenario.

---

## Exploitation Validation Tasks

This is a beginner enumeration scenario. Do not perform escalation here. Your task is to decide which observations deserve validation later.

For each observation, answer three questions.

1. What command produced it?
2. What would a safe validation look like on this virtual machine?
3. What evidence would prove or disprove a boundary failure?

Keep the list short. Pick the three observations that seem most relevant. Write them as questions for a later exercise. For example, ask whether a root-owned process reads a file that your account can change. Do not answer that question with action in this scenario.

If your course provides a Solutions note for a later escalation exercise, read it only after your own analysis is complete. [[Linux-SUID-Scenario]] is the next step for file permission boundaries. [[Linux-Capabilities-Scenario]] covers capability boundaries.

> [!note]+ No escalation inline
>
> This scenario intentionally withholds an escalation path. The learning goal is to read a privilege boundary. A separate exercise can demonstrate a specific weakness without weakening this one.

---

## Privilege Analysis Tasks

Now describe the boundary in your own words.

1. Explain vertical escalation. It means moving from a low-privilege user to a higher privilege such as root. [[Horizontal-vs-Vertical-Privilege-Escalation]] defines both terms.
2. Explain horizontal escalation. It means moving between users at the same privilege level.
3. Identify which observations relate to vertical boundaries and which relate to horizontal ones.
4. Describe the role of UID and GID in every process. Use [[Linux-Privilege-Model]] for the model.
5. Explain why a file permission is a boundary only when a privileged process trusts that file.

Write a short paragraph that summarizes the boundary. A reader who has not seen the machine should understand where privileges change. This paragraph is the core of your report.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- Raw command output saved in a text file, grouped by category.
- The observation table with command, output, meaning, and status.
- Your short boundary paragraph.
- A snapshot identifier or note that records the virtual machine state at the start.

Never fabricate command output. If you clean up output for readability, keep the raw file beside the cleaned version. Label any example output in your notes as illustrative. [[Evidence-Collection]] gives the general standard.

Redact any credential you find in configuration files. Do not place a real password in a report, even in a lab. [[Credential-and-Secret-Exposure]] explains the risk of exposed secrets.

---

## Reporting Tasks

Write a short local analysis report.

Include the following parts.

1. Scope restatement. Name the authorized virtual machine and the read-only boundary.
2. Method summary. List the command groups you used and why.
3. Identity section. State your UID, GID, groups, and environment.
4. Permission section. Summarize notable file and directory permissions.
5. Process and schedule section. Summarize root processes and scheduled jobs.
6. Boundary paragraph. Present the short explanation you wrote.
7. Questions for later validation. List the three most relevant observations as questions.
8. Limitations. State that no escalation was attempted.

Use [[Reporting-in-Penetration-Testing]] for structure. Write an executive summary that avoids command names. A manager needs to know where the machine trusts user-controlled input, not every flag you typed.

---

## Expected Observations

A correct enumeration pass should produce the following kinds of information.

- Your shell is a non-root account with a UID above 0.
- Several processes run as root.
- At least one shared directory allows all users to write.
- Cron jobs exist and run as specific users.
- The system has a known distribution and kernel version.
- At least one file permission looks unusual relative to its purpose.

You should not have changed any file, added any user, or gained root. If you did, stop and restore the snapshot. Then review which step exceeded the scope.

Different lab images show different details. Treat this list as a guide. Your own evidence is authoritative.

---

## Hints

- If a command returns a permission error, record the error. It is evidence of a boundary that held.
- If output is long, save it to a file and summarize only the notable lines.
- If a directory is world-writable, note it without trying to place a file there.
- If a cron job is unclear, read the script it calls rather than guessing.
- If you find a credential in a file, redact it immediately in your notes.
- Record the exact command beside every observation. Memory is not evidence.
- Use [[Linux-Native-Enumeration-Commands]] in Module 07 for deeper command explanations.

---

## Common Mistakes

- Modifying system files during a read-only enumeration task.
- Treating a world-writable directory as proof of escalation without a privileged reader.
- Copying a found credential into a shared report.
- Ignoring a permission error instead of recording it.
- Assuming a kernel is vulnerable from its version alone.
- Reporting an observation as a validated finding.
- Skipping the snapshot and losing track of the starting state.
- Running an automated enumeration tool on a machine outside the lab.
- Quoting a fixed vulnerability catalog count that changes daily.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Close the SSH session or console window.
2. Save notes and evidence in the dedicated folder.
3. Delete any local copy of output that contains a credential you do not need.
4. Restore the virtual machine snapshot.

A snapshot restore is the cleanest method because it returns every file and process to the starting state. If your platform does not support snapshots, power off the virtual machine and discard its changes according to your lab policy. Confirm that no service you started remains running. [[Cleanup-and-Restoration]] explains the professional reason for restoration.

---

## Discussion Questions

1. Why does a tester map the boundary before trying to cross it?
2. Which observation in your inventory is most likely to matter, and why?
3. What is the difference between a writable file and a privileged reader of that file?
4. Why should a permission error be recorded as evidence?
5. How would vertical escalation differ from horizontal escalation on this machine?
6. What would you add to scope if the client allowed a controlled escalation test?
7. How would you explain the Linux privilege model to a non-technical manager?

---

## Further Learning Resources

- [[Linux-Privilege-Model]] for the UID, GID, and capability model.
- [[Linux-Native-Enumeration-Commands]] in Module 07 for deeper command documentation.
- [[Introduction-to-Privilege-Escalation]] for boundary vocabulary.
- [[Linux-SUID-Scenario]] for the next exercise on file permissions.
- [[Linux-Capabilities-Scenario]] for capability boundaries.
- [[LinPEAS-and-Linux-Smart-Enumeration]] for automated helpers, used only in authorized labs.
- `06-Operating-System-Security/` in this vault for Linux access control background.
- `05-Linux-and-Ethical-Hacking-Tools/` for command-line tooling background.

## References
- [Linux man pages - id(1)](https://man7.org/linux/man-pages/man1/id.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [Linux man pages - ps(1)](https://man7.org/linux/man-pages/man1/ps.1.html) — Linux man-pages project. Accessed 2026-11-26.
- [Linux man pages - crontab(5)](https://man7.org/linux/man-pages/man5/crontab.5.html) — Linux man-pages project. Accessed 2026-11-26.
- [Linux capabilities overview](https://man7.org/linux/man-pages/man7/capabilities.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [MITRE ATT&CK - Local Privilege Escalation](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
