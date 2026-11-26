---
title: Introduction to Privilege Escalation
aliases:
  - Privilege Escalation Overview
  - Privilege Escalation Fundamentals
tags:
  - penetration-testing
  - privilege-escalation
  - authorization
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: beginner
created: 2026-11-26
updated: 2026-11-26
---

# Introduction to Privilege Escalation

> [!info]+ Key idea
>
> Privilege escalation is the authorized analysis of whether a user or process can gain access rights beyond those intended. In a penetration test it answers one question: what could an attacker do after an initial foothold on this host.

> [!warning]+ Authorization boundary
>
> Every technique in this module belongs in an intentionally vulnerable local virtual machine, an isolated container lab, a CTF platform, or a system with written permission. Technical access never equals authorization. Do not apply these methods to public or production systems.

> [!note]+ Validation label
>
> NOT_TESTED. All commands and output shapes in this note are illustrative. No command was executed on a live host while writing this note.

Privilege escalation sits between exploitation and post-exploitation in the assessment lifecycle. Module 06 covers how a tester validates a weakness and obtains an initial foothold in a controlled lab. This module covers what happens next. The tester studies the identity, the permission model, the running services, and the configuration of the compromised host. The goal is not to cause damage. The goal is to document whether a boundary between identities can be crossed, and what impact that crossing would have.

This note builds the mental model for the rest of the module. It defines the terms, explains where privilege boundaries live, and gives a repeatable analysis workflow. It also states the safety rules that apply to every later note. Detailed mechanisms follow in [[Linux-Privilege-Model]] and [[Windows-Security-Token-Model]]. OS-level background belongs to `06-Operating-System-Security/`. This module adds penetration-testing application, not a duplicate of that explanation.

## 1. Fundamentals

### What privilege means

A privilege is an allowed action. An operating system grants privileges to identities and to the processes that act for those identities. Reading a file, binding a low port, changing a password, installing a service, and loading a kernel module are all privileges. Each is allowed or denied by a decision rule. The decision rule differs by operating system.

On Linux, the kernel checks a process credential (a set of numeric identifiers and capability flags) against the file mode bits, access control lists (lists of named user and group permissions), and security module policies attached to an object. On Windows, the kernel checks an access token against a security descriptor attached to an object. Both models answer the same question: does this subject have the right to perform this operation on this object?

### Definitions used in this module

- Subject. The active entity that requests access. Usually a process or thread.
- Object. The passive entity that is accessed. A file, registry key, service, process, or device.
- Identity. The name or numeric identifier associated with a subject. Examples are a Linux user identifier (UID) and a Windows security identifier (SID).
- Authorization. The decision that grants or denies an operation.
- Privilege boundary. The enforcement point where a subject is prevented from acting as another identity or reaching a protected object.
- Vertical escalation. Moving from a lower privilege level to a higher one. A standard user becoming an administrator is the classic example.
- Horizontal escalation. Moving to a different identity at the same privilege level. A user accessing another user's data is the classic example.
- Foothold. The initial access obtained after a validated weakness.
- Impact. The business or technical consequence that a tester can demonstrate safely.

### Why this phase exists

An initial foothold rarely tells the whole story. A web application may run as a service account, a shell may arrive as a low-privileged user, or a lab account may be a member of several groups. The tester must determine the effective rights of that context. Without this analysis, a report can only say that access was obtained. With it, the report can say what that access enables and how a defender could break the path.

The phase also tests defense in depth. A single misconfiguration rarely causes a full compromise on a well-built host. Several small issues often chain together. A writable directory plus a privileged scheduled job plus a permissive token can form a path. Finding each link matters more than finding a single dramatic flaw.

### Where privilege boundaries live

Boundaries exist at several layers. Understanding the layer tells you which command or control to examine.

| Layer | Linux example | Windows example | Typical weakness |
|---|---|---|---|
| Identity | UID, GID, supplementary groups | User SID, group SIDs | Overly broad group membership |
| Process | Effective UID, capabilities | Access token, impersonation | Token with powerful privileges |
| File system | Mode bits, ACLs, set-user-ID bit | Discretionary access control list | World-writable script or binary |
| Configuration | sudoers, cron, systemd units | Service ImagePath, registry ACL | Writable privileged configuration |
| Kernel | System call interface, modules | Kernel and driver interface | Unpatched local vulnerability |
| Directory and cloud | LDAP, Kerberos, container runtime | Active Directory, Kerberos delegation | Excessive delegated rights |

The table is a map, not a checklist to memorize. Each later note opens one row and explains it in depth.

## 2. Core theory

### The authorization decision

Every privileged operation passes through a decision path. The path has three parts. First, the subject presents its identity. Second, the system retrieves policy data attached to the object. Third, the kernel or a security service compares the two and returns allow or deny. On Linux this comparison uses process credentials and object metadata. On Windows it uses the token and the security descriptor. [[Linux-Privilege-Model]] and [[Windows-Security-Token-Model]] show the full flows.

A useful mental model is that identity travels with the process. When a user logs in, the system creates a subject with a set of rights. When that subject starts a child process, the child inherits a copy or a derived version of those rights. Privilege escalation becomes possible when the derived rights are stronger than the policy intended, or when an object the subject can write influences a process that holds stronger rights.

### The two classic mechanisms

Most local escalation paths fall into two families.

The first family is confused authority. A privileged process trusts input from a less privileged subject. The input may be a script in a writable directory, a library loaded from a user-controlled folder, a configuration file that the privileged process reads at startup, or a command found through a writable path variable. The privileged process does not become malicious. It performs exactly what it was told, but the tester changed what it was told. These paths are configuration problems, and they are usually the most reliable and the easiest to harden.

The second family is boundary failure. A bug in the kernel, a driver, or a privileged service lets a subject perform an operation it should not. Memory corruption, race conditions, and unchecked access checks belong here. These paths depend on versions and build options. They are also the ones that must be handled most carefully in a lab, because they can crash a system.

A third family sometimes appears in enterprise networks: delegated authority. An account holds rights over a directory object, a certificate template, or a group that are broader than intended. The tester does not break a technical boundary at all. The tester uses the authority the directory already granted. [[Active-Directory-Privilege-Escalation-Concepts]] covers this family.

### Trust and influence

A productive way to reason about escalation is to ask who can influence a privileged process. Draw the process, then list everything it reads at startup and during execution: configuration files, environment variables, libraries, scripts, sockets, and named pipes. For each item ask who can write it. If a low-privileged subject can write an item that a high-privileged process trusts, a boundary failure exists.

This question works on both operating systems. A Linux service with an writable `ExecStart` target is the same pattern as a Windows service whose binary folder is writable by standard users. A cron job that calls a script without an absolute path is the same pattern as a Windows service with an unquoted binary path containing spaces. Studying the pattern once saves relearning it twice.

### Authority versus access

Students often confuse three ideas. Access is the ability to reach an object now. Authority is the right to change future access. Trust is the willingness of another component to accept your input. A user may have read access to a configuration file but no authority to edit it. The same user may have write access to a folder where a privileged process looks for a library. That is trust without authority, and it is the seed of an escalation path.

Good hardening removes unnecessary trust. It also reduces authority by applying least privilege (granting only the rights needed for a task). Good detection watches for the moment trust is exercised in an unexpected way, such as a privileged process starting an unusual child or loading a library from a user-writable folder.

### Local versus remote framing

Privilege escalation is usually local. The tester already has a foothold and works on the host. Remote escalation starts from a network position and ends with code running at a higher privilege level on the target. The two overlap. A remote code execution flaw in a service that runs as root or SYSTEM immediately produces high privilege. Module 06 covers the remote validation portion. This module starts after the foothold. [[Local-vs-Remote-Privilege-Escalation]] makes the distinction precise.

## 3. Technical internals

### What the tester actually observes

Escalation analysis is observation before action. The tester collects facts about the current context. The minimal fact set is:

1. Who am I. User name, numeric identity, group memberships.
2. What can I run. Delegated commands, allowed sudo entries, token privileges.
3. What runs here. Processes, services, scheduled jobs, and their owners.
4. What can I write. Files, directories, registry keys, and configuration.
5. What is installed. Kernel version, patch level, software versions.
6. What is stored nearby. Configuration files, environment variables, and secrets.

Native commands answer most of these questions. On Linux the core set is `id`, `whoami`, `groups`, `sudo -l`, `find`, `getcap`, `getfacl`, `ps`, `systemctl`, `crontab`, `mount`, and files under `/proc`. On Windows the core set includes `whoami /priv`, `whoami /groups`, PowerShell cmdlets, `sc.exe`, `schtasks.exe`, `reg.exe`, and `icacls.exe`. [[Linux-Native-Enumeration-Commands]] and [[Windows-Native-Enumeration-Commands]] explain each one with flags and interpretation.

### Process lineage matters

A privileged child process inherits context from its parent. Process lineage therefore tells a story. A shell running as a low-privileged user that spawns a root-owned helper is interesting. A service running as SYSTEM that starts a command interpreter is more interesting. The tester records parent-child relationships with `ps -ef` or PowerShell `Get-CimInstance Win32_Process`, then looks for unusual transitions.

Lineage also guides detection. Endpoint telemetry often records process creation with the parent command line. A rule that watches for a privileged process spawning a shell from a user-writable path can catch many confused-authority paths. Detail lives in [[Privilege-Escalation-Detection]].

### The role of configuration files

Configuration is executable intent. A systemd unit, a sudoers file, a cron table, a registry value, or a task XML file states what a privileged component will do later. Because configuration is stored as data, a permission error on the data becomes a privilege error later. This is why file permissions on configuration files deserve as much attention as permissions on binaries.

On Linux, a unit file under `/etc/systemd/system/` is root-owned by default. If a lab setup makes it writable, the tester can change the executed command. On Windows, a service `ImagePath` under `HKLM\SYSTEM\CurrentControlSet\Services\` is protected by default. If an ACL grants write access to a standard user, the binary path can be changed. Both are examples of [[Permission-Misconfigurations]].

### Why output interpretation is a skill

Enumeration tools produce lists. A list is not a finding. The tester must distinguish a theoretical weakness from a usable path. Consider a set-user-root binary. Some such binaries are required for normal operation and do not offer a path to a shell. Others accept arguments that can execute a command. The tester verifies behavior in a lab before writing a finding. This discipline prevents false positives and is the subject of the tool interpretation notes [[LinPEAS-and-Linux-Smart-Enumeration]] and [[WinPEAS-and-Seatbelt]].

### Kernel boundary basics

The kernel is the final authority. User processes request kernel services through system calls. The kernel validates each request. If a flaw lets a user process change kernel memory or confuse a kernel check, the process can act with kernel privileges. That is why kernel version and configuration matter. [[Kernel-Vulnerabilities-PE]] explains the classes of flaws and the patch verification workflow without providing weaponized code. The operating system background is in `06-Operating-System-Security/`.

### Container boundary basics

Containers look like lightweight virtual machines but they share the host kernel. A root user inside a container may be mapped to a non-root user on the host through user namespaces, or may not be mapped at all. A misconfigured container can mount the host Docker socket or run with elevated capabilities. Then a boundary crosses between container and host. [[Container-Privilege-Boundaries]] explains this model and the lab controls that keep it safe.

## 4. Practical implementation

### Laboratory requirements

Use one of these environments:

- A local Linux virtual machine with a deliberately vulnerable configuration, isolated from the internet.
- A local Windows evaluation virtual machine with a lab-only account and no domain connection.
- A CTF virtual machine from a reputable platform, used according to its terms.
- A disposable container with a known misconfiguration, run on the tester's own host.

Take a snapshot before each exercise. Record the authorization statement in the lab notebook. Use fictional host names and lab-only addresses. Never connect the lab to a production network.

### A repeatable analysis workflow

The following workflow is safe because it is observational first and only changes state in a disposable lab.

1. Confirm authority. Record the scope document, the lab boundary, and the snapshot identifier.
2. Establish context. Run identity commands. Record user, group, and privilege output.
3. Map processes. List processes with owners. Note anything running as root, SYSTEM, or a service account.
4. Map configuration. List scheduled jobs, services, delegated commands, and startup locations.
5. Map writable objects. Find files and directories writable by the current identity. Include configuration and binaries.
6. Check versions. Record kernel and patch level. Compare with vendor advisories.
7. Form hypotheses. For each candidate, write the trust relationship in one sentence.
8. Validate safely. In the lab only, demonstrate the smallest effect that proves the boundary failure. Use a harmless marker file rather than a real payload.
9. Record evidence. Save command output, timestamps, and the exact configuration that caused the issue.
10. Restore. Revert the snapshot and remove test artifacts.

### Native commands used in the workflow

Linux context commands in a lab:

```bash
# Illustrative commands. NOT_TESTED on a live host.
whoami
id
groups
sudo -l
uname -a
cat /etc/os-release
```

Purpose and interpretation follow. `whoami` prints the effective user name. `id` prints the real and effective user identifier, the real and effective group identifier, and supplementary groups. Supplementary groups matter because they can grant file access even when the primary group does not. `groups` prints group names only. `sudo -l` lists commands the current user may run through sudo, if sudo is installed and the policy allows listing. An entry with `NOPASSWD` is significant because it removes the password challenge. `uname -a` prints the kernel release and build. `cat /etc/os-release` prints distribution information. Common errors include a `sudo -l` password prompt that cannot be answered, or a `command not found` message when a tool is absent. Both are facts to record, not failures to hide.

Windows context commands in a lab:

```powershell
# Illustrative commands. NOT_TESTED on a live host.
whoami /all
whoami /priv
whoami /groups
Get-LocalUser | Format-Table Name,Enabled,LastLogon
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber
```

`whoami /all` combines identity, group, and privilege information. `whoami /priv` lists token privileges and whether each is enabled, disabled, or enabled by default. `whoami /groups` lists group security identifiers and integrity level. `Get-LocalUser` lists local accounts and their state. The CIM query prints the operating system build. These commands are read-only. PowerShell execution policy may block a script but not these cmdlets. If a command is unavailable, record that and use the equivalent GUI or `net` command in the lab.

### Building a hypothesis table

A simple table keeps analysis honest.

| Observation | Trust relationship | Candidate class | Verification in lab | Result |
|---|---|---|---|---|
| Script writable by current user | Privileged job reads script at 02:00 | Scheduled task | Place harmless marker file | Confirmed or rejected |
| Token has SeDebugPrivilege | Process can open privileged process | Token privileges | Read-only handle check | Confirmed or rejected |
| Service binary folder writable | Service loads binary at start | Service configuration | Start service with marker binary | Confirmed or rejected |

The table forces the tester to state the mechanism before acting. It also makes the final report easy to write. Each confirmed row becomes a finding with root cause, evidence, and remediation.

### Safety rules for validation

- Demonstrate access with a marker file or a harmless command, not a real payload.
- Do not disable security products, clear logs, or alter monitoring in a production environment.
- Do not move to other hosts unless the scope explicitly allows it.
- Do not collect real credentials or personal data. Use lab-only accounts.
- Stop if the host becomes unstable. Revert the snapshot.
- Keep a written activity log with times and commands.

## 5. Advanced practice

### Chaining small weaknesses

Enterprise hosts often require a chain. A user belongs to a group that can read a backup file. The backup contains a configuration value that reveals another account. That account can write a script invoked by a scheduled task. No single step is dramatic. The report must describe the chain and the point where it breaks. Defenders break chains by removing any one link, so the tester should identify several remediation options.

### Automation and its limits

Scripts such as LinPEAS and WinPEAS speed up collection. They do not replace reasoning. A high-confidence finding from a script still needs manual verification. A low-confidence result may be important in a specific environment. Automation also creates noise: process command lines, temporary files, and network connections may trigger endpoint alerts. Run it only in the lab or under explicit rules of engagement that permit active local tooling. [[LinPEAS-and-Linux-Smart-Enumeration]] and [[WinPEAS-and-Seatbelt]] explain the checks and interpretation.

### Measuring remediation

After the lab owner applies a fix, rerun the same commands and compare output. A remediation is verified only when the original path no longer works and no new path appeared. Record the before and after evidence. This is the same principle used in retesting in Module 01 and in the reporting workflow later in this domain.

### Threat-informed framing

MITRE ATT&CK places privilege escalation in tactic TA0004. Using that vocabulary helps a reader connect a lab exercise to adversary behavior. It does not prove an incident. In a report, say that a technique resembles a known tactic, then describe the actual evidence. Avoid claiming intent that you did not observe.

### Common mistakes

- Treating a tool's color coding as proof. Colors express probability, not certainty.
- Ignoring group membership. Supplementary groups and domain groups often matter more than the primary identity.
- Forgetting patch level. A clean configuration on an old kernel can still fail.
- Confusing root inside a container with root on the host.
- Skipping cleanup. Leftover test files can confuse later tests and undermine trust.
- Reporting a path that was never validated.

## Detection

Detection focuses on behavior around a boundary crossing. Useful signals include a privileged process spawning a shell, a service binary changing, a new SUID file appearing, a scheduled task created outside a change window, a privileged command executed by an unexpected account, and unusual library loads. On Linux, audit rules can watch `execve` for sensitive binaries and changes to `/etc/sudoers`, cron directories, and systemd units. On Windows, Sysmon process creation events, service configuration changes, and registry writes to service keys are valuable. Log aggregation matters more than local logs, because a local administrator may alter local records. Baseline normal behavior first. A rule that flags every sudo use will drown in noise. A rule that flags sudo from an unusual parent process is far more useful.

## Hardening

Apply least privilege everywhere. Remove unnecessary group memberships and sudo entries. Keep configuration and binaries owned by root or by a protected service account. Remove set-user-ID and set-group-ID bits that are not required. Restrict file capabilities to the minimum set. Use absolute paths in privileged scripts and quote service paths. Keep the kernel and drivers patched. Disable unnecessary services and scheduled jobs. On Windows, remove excessive token privileges from service accounts, use managed service accounts where practical, and protect service registry keys with strong access control lists. On Linux, consider systemd sandboxing directives such as `ProtectSystem`, `NoNewPrivileges`, and `PrivateTmp`. Review container runtime privileges. Details appear in [[Mitigation-and-Hardening-PE]].

## Cleanup

After a lab exercise, delete marker files and test accounts, remove any temporary scripts, restore changed permissions, and revert the virtual machine snapshot. Confirm that services and scheduled jobs run their original commands. Review logs to note what the exercise generated so that a later test can distinguish it. Keep only the evidence needed for the report, stored according to the data handling rules of the engagement. Never leave a weaponized artifact in a shared folder.

## Summary

Privilege escalation is a structured analysis of trust and authority, not a collection of tricks. Establish identity, map processes, map configuration, find writable objects, check versions, form hypotheses, and validate in a lab. Record evidence and restore the environment. Later notes apply this workflow to each boundary.

## References

- [NIST SP 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. 2008. Accessed 2026-11-26.
- [MITRE ATT&CK, Privilege Escalation Tactic TA0004](https://attack.mitre.org/tactics/TA0004/) — MITRE. Updated 2026. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [credentials(7) — Linux manual page](https://man7.org/linux/man-pages/man7/credentials.7.html) — Linux man-pages project. Accessed 2026-11-26.
- [Access tokens — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-26.
- [PEASS-ng, Privilege Escalation Awesome Scripts SUITE](https://github.com/peass-ng/PEASS-ng) — PEASS-ng contributors. Current master. Accessed 2026-11-26.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-26.
