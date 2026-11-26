---
title: "Scenario: Windows Local Enumeration - Reading the Token Boundary"
aliases:
  - Windows Local Enumeration Scenario
tags:
  - penetration-testing
  - scenario
  - privilege-escalation
  - windows
  - enumeration
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Windows Privilege Escalation
difficulty: Beginner
---

# Scenario: Windows Local Enumeration - Reading the Token Boundary

This scenario teaches local enumeration on a Windows host. You start with a low-privilege account on a deliberately vulnerable virtual machine. Your task is to understand your identity, groups, privileges, services, and scheduled tasks before you test any boundary. This is a beginner exercise and does not reveal an escalation path.

> [!info]+ Key idea
>
> Windows authorization is based on access tokens and security descriptors. In this lab you read your token, list services and tasks, and map where the machine trusts user-controlled configuration.

---

## Scenario Title

Windows Local Enumeration - Mapping Identity, Tokens, Services, and Tasks from a Standard User Account

---

## Difficulty Level

Beginner. You should be comfortable with a Windows command prompt or PowerShell (a scripting shell and automation framework from Microsoft). Read [[Introduction-to-Privilege-Escalation]] and [[Windows-Security-Token-Model]] first. [[Windows-Native-Enumeration-Commands]] in Module 07 provides deeper command documentation.

The commands are straightforward. The challenge is interpreting Windows-specific terms such as security identifier (SID), integrity level, and token privilege.

---

## Estimated Completion Time

Four to five hours. This includes lab setup, working through command groups, recording findings, and writing a short analysis report.

---

## Learning Objectives

By the end of this scenario you can:

1. Read your account, security identifier, groups, and integrity level.
2. Inventory services, scheduled tasks, and registry locations.
3. Record access denied results as evidence of a boundary that held.
4. Identify candidate privilege boundaries for later validation.
5. Explain the Windows token model in a short boundary paragraph.

---
## Background Story

A fictional company runs a training lab with a Windows virtual machine that has several intentional misconfigurations. The company gives you a standard user account. The account represents a user who has gained a foothold through an unrelated application flaw. Your assignment is to describe the local privilege boundary. You are not asked to become an administrator in this scenario.

In a real engagement, a tester who gains a foothold must first learn where they are. Windows has several layers of privilege: user account control (UAC), access tokens, token privileges, integrity levels, and service identities. Each layer matters. The company wants a clean map before any escalation test.

The story is fictional. The machine is a local virtual machine you own. You never run these commands on a production Windows system without written permission.

---

## Lab Architecture

The lab uses one vulnerable Windows virtual machine and one attacker workstation on an isolated network. The vulnerable machine has a standard user account. The attacker workstation connects through a remote desktop client or the virtualization console. You do not need network exploitation to start.

Licensing and availability note. Windows has its own licensing terms. Use an evaluation edition or a lab license that permits your use case, and verify the current terms from the official vendor documentation. If you use a deliberately vulnerable Windows image from a training project, verify its current availability, license, and source before use. Keep the virtual machine on a host-only or internal network and never expose it to the internet. Take a snapshot before you begin.

The Windows security model uses an access token. When a user logs on, the system creates a token that contains the user's security identifier, group security identifiers, and privileges. Each securable object has a security descriptor with an access control list. The system compares the token with the descriptor to decide access. An integrity level adds another boundary, with higher integrity subjects allowed to write to lower integrity objects but not the reverse. [[Windows-Security-Token-Model]] explains this model in detail.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- A Windows virtual machine with a standard user account, configured by your instructor.
- A client for remote access, or direct console access through the virtualization platform.
- A text editor on the workstation for notes.
- Optional: a copy of WinPEAS or Seatbelt from its official source. Only run such tools on your own lab, and verify the current source and license first. [[WinPEAS-and-Seatbelt]] explains their role.

Confirm your shell and identity.

```powershell
whoami
whoami /user
whoami /groups
```

Purpose and explanation. The `whoami` command prints the current account. The `/user` flag adds the security identifier. The `/groups` flag lists group memberships and integrity levels. Run these in PowerShell on the lab machine only. A typical result shows a standard user with a medium integrity level. If the result shows an administrator, the lab is not in the intended state. Reset it before continuing.

---

## Network Topology

The attacker workstation connects to the vulnerable virtual machine over the isolated network. All commands in this scenario run locally on the target after you connect.

```mermaid
flowchart TD
  A["Attacker workstation"] --> B["Remote desktop or console"]
  B["Remote desktop or console"] --> C["Isolated lab network"]
  C["Isolated lab network"] --> D["Vulnerable Windows virtual machine"]
  D["Vulnerable Windows virtual machine"] --> E["Standard user session"]
  E["Standard user session"] --> F["Identity and token data"]
  E["Standard user session"] --> G["Services and tasks"]
  E["Standard user session"] --> H["Registry and file permissions"]
```

Read the diagram from top to bottom. You connect to the lab machine, then read three categories of information. Each category becomes a section of your report.

Verify that the virtual machine is on the lab subnet. Confirm that it has no unintended route to the internet.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One Windows virtual machine at the lab address assigned by your instructor.
- Authorized account. The single standard user account supplied for the exercise.
- Allowed activity. Reading identity, group, token, service, task, and registry configuration. Recording observations.
- Prohibited activity. Changing system configuration, creating users, installing software, starting or stopping services, scanning outside the lab subnet, and attempting escalation in this beginner scenario.
- Test window. A recorded block of time.
- Emergency stop. Stop if the virtual machine becomes unresponsive.

Use [[Scope-Definition]] and [[Authorization-and-Written-Permission]] for framing. A local session is not a license to change the machine. Keep the scope file with your notes.

> [!warning]+ Read-only local work
>
> This scenario authorizes observation only. Do not modify the registry, stop services, or create tasks. Escalation belongs to later scenarios with their own scope.

---

## Initial Conditions

Check these conditions before you begin.

- The virtual machine is running and reachable from the workstation.
- The standard user account works.
- A snapshot exists for the virtual machine.
- Your notes contain the scope summary and a timestamp.
- You know the lab address and the account name.

Connect with remote desktop or the console.

```powershell
hostname
$env:USERNAME
$env:USERPROFILE
```

Purpose and explanation. These PowerShell commands print the machine name, the current user name, and the user profile path. Use them to confirm that you are on the lab machine as the intended account. A typical result shows the lab host name and the standard user name. If the values are unexpected, stop and check your connection.

---

## Starting Information

You receive the following brief.

- The machine is a Windows virtual machine in a training lab.
- You have one standard user account.
- You do not have administrator credentials.
- The client wants a description of the privilege boundary, not an escalation.
- No vulnerability list is provided.

This is a gray-box start. Write down your assumptions. Record the date and time of each command block so your evidence has a timeline. [[Gray-Box-Testing]] describes this style.

---

## Reconnaissance Tasks

Reconnaissance on a local Windows host means gathering context.

1. Record the operating system version and build number.
2. Record your identity, security identifier, groups, and integrity level.
3. List your token privileges and note which are enabled.
4. Check whether user account control is enabled and note your elevation state.
5. Note the system time and time zone.

Use the following commands.

```powershell
Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version, BuildNumber
whoami /all
Get-Date
```

Purpose and explanation. The first command queries operating system details through Windows Management Instrumentation (WMI, a management interface). The `Select-Object` command keeps only three fields. The `whoami /all` command prints identity, groups, privileges, and integrity level. The `Get-Date` command prints the current time. A typical result names a Windows edition and shows a medium integrity level for a standard user. Record exact values from your own lab.

Do not assume that a build number is vulnerable without checking a trustworthy source. [[Kernel-Vulnerabilities-PE]] covers that topic in a Linux context, and the same caution applies here.

---

## Enumeration Tasks

Build a structured inventory of privilege-relevant information.

1. Users and groups. List local users and members of privileged groups.
2. Services. List services and note their executable paths and the accounts they run under.
3. Scheduled tasks. List tasks and note their owners and actions.
4. Registry. Check common autorun locations and read-only registry keys of interest.
5. File permissions. Check permissions on program folders and user-writable locations.

Use the following commands.

```powershell
Get-LocalUser | Select-Object Name, Enabled
Get-LocalGroupMember Administrators
Get-CimInstance Win32_Service | Select-Object Name, PathName, StartName | Format-Table -AutoSize
Get-ScheduledTask | Select-Object TaskName, TaskPath, State
```

Purpose and explanation. Each command reads one category. `Get-LocalUser` lists accounts. `Get-LocalGroupMember` lists members of the Administrators group. `Get-CimInstance Win32_Service` lists services with their command lines and service accounts. `Get-ScheduledTask` lists scheduled tasks. A typical result shows several services running as LocalSystem. Treat external guide output as illustrative. Your own lab is authoritative.

Save the output to text files in your notes. Do not paste large dumps into the report. [[Windows-Native-Enumeration-Commands]] explains these commands in more depth.

---

## Vulnerability Analysis Tasks

Turn the inventory into observations about the privilege boundary.

1. Note any standard user that is a member of a privileged group. This may be intentional in a lab.
2. Note services whose executable path is not quoted and contains spaces. [[Unquoted-Service-Paths]] explains why this matters.
3. Note services whose binary folder is writable by standard users. [[Windows-Services-PE]] covers this pattern.
4. Note scheduled tasks that run under a privileged account and reference a writable file. [[Scheduled-Task-Misconfigurations-Windows]] explains the boundary.
5. Note registry keys under user control that a privileged process might read. [[Windows-Registry-Permissions]] covers this topic.

Use a note format that separates observation from meaning.

```text
Observation W2
  Command: Get-CimInstance Win32_Service
  Observed: service path contains spaces and is not enclosed in quotes
  Meaning: path interpretation may be ambiguous
  Status: observation only
```

Purpose and explanation. This text block is a note template, not executable code. It forces you to record the command, the raw observation, and your interpretation separately. Do not label an observation as a vulnerability yet. A finding needs validation in a later scenario. [[Vulnerability-vs-Threat-vs-Risk]] explains the vocabulary.

---

## Exploitation Validation Tasks

This is a beginner enumeration scenario. Do not perform escalation here. Your task is to decide which observations deserve validation later.

For each observation, answer three questions.

1. What command produced it?
2. What would a safe validation look like on this virtual machine?
3. What evidence would prove or disprove a boundary failure?

Pick the three most relevant observations. Write them as questions for a later exercise. For example, ask whether a privileged service reads a file that your account can change. Do not answer that question with action in this scenario.

[[Windows-Service-Scenario]] covers service boundaries in the next exercise. [[Windows-Registry-Scenario]] covers registry boundaries. [[Windows-Token-Scenario]] covers token privileges.

> [!note]+ No escalation inline
>
> This scenario intentionally withholds an escalation path. The learning goal is to read a Windows privilege boundary. A separate exercise can demonstrate a specific weakness without weakening this one.

---

## Privilege Analysis Tasks

Now describe the boundary in your own words.

1. Explain vertical escalation. It means moving from a standard user to an administrator or system context. [[Horizontal-vs-Vertical-Privilege-Escalation]] defines both terms.
2. Explain the role of an access token. The token carries identity, groups, and privileges. [[Windows-Security-Token-Model]] describes the model.
3. Explain user account control. It can split a privileged user's token into a filtered token and an elevated token. [[Windows-Token-Privileges]] covers privileges in more depth.
4. Identify which observations relate to token boundaries and which relate to service or task configuration.
5. Explain why a service running as LocalSystem has more privilege than your interactive user.

Write a short paragraph that summarizes the boundary. A reader who has not seen the machine should understand where privileges change. This paragraph is the core of your report.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- Raw command output saved in text files, grouped by category.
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
3. Identity section. State your account, security identifier, groups, privileges, and integrity level.
4. Service and task section. Summarize privileged services and scheduled tasks.
5. Registry and file section. Summarize notable configuration locations and permissions.
6. Boundary paragraph. Present the short explanation you wrote.
7. Questions for later validation. List the three most relevant observations as questions.
8. Limitations. State that no escalation was attempted.

Use [[Reporting-in-Penetration-Testing]] for structure. Write an executive summary that avoids command names. A manager needs to know where the machine trusts user-controlled input, not every cmdlet you typed.

---

## Expected Observations

A correct enumeration pass should produce the following kinds of information.

- Your session is a standard user with a medium integrity level.
- Several services run as LocalSystem or another privileged account.
- At least one service path or task action references a writable location.
- Registry autorun locations exist under both user and machine hives.
- User account control is enabled.
- At least one configuration item looks unusual relative to its purpose.

You should not have changed any configuration, created any user, or gained administrator rights. If you did, stop and restore the snapshot.

Different lab images show different details. Treat this list as a guide. Your own evidence is authoritative.

---

## Hints

- If a command returns an access denied error, record it. It is evidence of a boundary that held.
- If output is long, save it to a file and summarize only the notable lines.
- If a service path contains spaces, note it without changing anything.
- If a task is unclear, read its action rather than guessing.
- If you find a credential in a file, redact it immediately in your notes.
- Record the exact command beside every observation. Memory is not evidence.
- Use [[Windows-Native-Enumeration-Commands]] in Module 07 for deeper command explanations.

---

## Common Mistakes

- Modifying system configuration during a read-only enumeration task.
- Treating a writable path as proof of escalation without a privileged reader.
- Copying a found credential into a shared report.
- Ignoring an access denied error instead of recording it.
- Assuming every service runs as LocalSystem without checking.
- Reporting an observation as a validated finding.
- Skipping the snapshot and losing track of the starting state.
- Running an automated enumeration tool on a machine outside the lab.
- Quoting a fixed vulnerability catalog count that changes daily.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Close the remote desktop session or console window.
2. Save notes and evidence in the dedicated folder.
3. Delete any local copy of output that contains a credential you do not need.
4. Restore the virtual machine snapshot.

A snapshot restore is the cleanest method because it returns every setting and file to the starting state. If your platform does not support snapshots, power off the virtual machine and discard its changes according to your lab policy. Confirm that no service you touched remains running. [[Cleanup-and-Restoration]] explains the professional reason for restoration.

---

## Discussion Questions

1. Why does a tester map the boundary before trying to cross it?
2. Which observation in your inventory is most likely to matter, and why?
3. What is the difference between a token privilege and a group membership?
4. Why should an access denied error be recorded as evidence?
5. How does user account control change the privilege story for an administrator account?
6. What would you add to scope if the client allowed a controlled escalation test?
7. How would you explain the Windows token model to a non-technical manager?

---

## Further Learning Resources

- [[Windows-Security-Token-Model]] for the token and integrity level model.
- [[Windows-Native-Enumeration-Commands]] in Module 07 for deeper command documentation.
- [[Introduction-to-Privilege-Escalation]] for boundary vocabulary.
- [[Windows-Service-Scenario]] for the next exercise on service boundaries.
- [[Windows-Registry-Scenario]] for registry boundaries.
- [[Windows-Token-Scenario]] for token privileges.
- [[WinPEAS-and-Seatbelt]] for automated helpers, used only in authorized labs.
- `06-Operating-System-Security/` in this vault for Windows access control background.

## References
- [Microsoft Learn - Access tokens](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-26.
- [Microsoft Learn - whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami) — Microsoft. Accessed 2026-11-26.
- [Microsoft Learn - Get-ScheduledTask](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/get-scheduledtask) — Microsoft. Accessed 2026-11-26.
- [Microsoft Learn - User Account Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK - Local Privilege Escalation](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
