---
title: "Scenario: Windows Service - Validating Service Permission Boundaries"
aliases:
  - Windows Service Scenario
tags:
  - penetration-testing
  - scenario
  - privilege-escalation
  - windows
  - services
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Windows Privilege Escalation
difficulty: Beginner
---

# Scenario: Windows Service - Validating Service Permission Boundaries

This scenario teaches privilege analysis of Windows services. You work on a deliberately vulnerable virtual machine where a service has a configuration mistake. You learn how services are identified, how their executable paths and permissions are read, and how to validate the boundary with a harmless action. The full walkthrough lives in a separate Solutions note.

> [!info]+ Key idea
>
> A Windows service runs with the privilege of its configured account. In this lab you find a service whose configuration or file permissions trust a standard user, then prove the boundary failure without causing damage.

---

## Scenario Title

Windows Service - Validating Unquoted Paths and Weak Service Permissions in a Local Lab

---

## Difficulty Level

Beginner. You should have completed [[Windows-Local-Enum-Scenario]] or have equivalent enumeration experience. Read [[Windows-Services-PE]] and [[Unquoted-Service-Paths]] before you start. [[Windows-Service-Solution]] in the Solutions folder holds the detailed walkthrough and should be used only after your own analysis.

The commands are simple. The difficulty is choosing the correct service and understanding why its configuration is weak.

---

## Estimated Completion Time

Four to five hours. This includes setup, service enumeration, safe validation, evidence capture, and a short report.

---

## Learning Objectives

By the end of this scenario you can:

1. Read service executable paths and service accounts.
2. Recognize an unquoted service path and a writable binary folder.
3. Validate one in-scope service boundary with a harmless action.
4. Leave all service configuration unchanged after the test.
5. Recommend quoted paths and restricted folder permissions.

---
## Background Story

A fictional company is reviewing a Windows server before deployment. The server hosts a small application installed as a service. A reviewer suspects that the installer left two mistakes. The service executable path may be unquoted, and the service binary folder may allow standard users to write.

The company gives you a standard user account on a local virtual machine and asks you to determine whether either mistake creates a privilege boundary problem. You are authorized to validate one issue on this machine only. You must use a harmless action and clean up every change.

The story is fictional. The machine is local and isolated. You never test service permissions on a production system without written permission.

---

## Lab Architecture

The lab has one vulnerable Windows virtual machine and one attacker workstation on an isolated network. The target has several normal services and one course-provided weak service. The weak service runs under a privileged account and has a misconfigured executable path or folder permission.

Licensing and availability note. Windows has its own licensing terms. Use an evaluation edition or a lab license that permits your use case, and verify current terms from official vendor documentation. If you use a deliberately vulnerable Windows image from a training project, verify its current availability, license, and source before use. Keep the virtual machine on a host-only or internal network. Do not expose it to the internet. Take a snapshot before you begin.

A Windows service is a long-running process managed by the service control manager. Each service has a name, a display name, an executable path, a start type, and an account under which it runs. Common service accounts include LocalSystem, Network Service, and Local Service. LocalSystem has extensive privileges on the local machine.

An unquoted service path contains spaces but is not enclosed in quotation marks. Windows may try to resolve the path by treating each space-separated token as a possible executable. A standard user who can write to a directory in that path may be able to place a file there that the service later starts. Weak folder permissions create a similar problem. [[Windows-Services-PE]] and [[Unquoted-Service-Paths]] explain both mechanisms.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- The vulnerable Windows virtual machine with the course-provided weak service.
- The standard user account supplied by the instructor.
- A client for remote access, or direct console access.
- A text editor for notes.
- Optional: WinPEAS or Seatbelt from official sources. Only run them on your own lab and verify current source and license. [[WinPEAS-and-Seatbelt]] explains their role.

Confirm that you can list services from your standard user account.

```powershell
Get-Service | Select-Object -First 10 Name, Status, DisplayName
```

Purpose and explanation. This command lists the first ten services with their names, status, and display names. Standard users can usually read service metadata. A typical result names common Windows services. If the command is denied, stop and check the lab setup. Do not try to bypass the denial.

---

## Network Topology

The attacker connects to the vulnerable virtual machine over the isolated network. All service reading and validation happens locally on that machine.

```mermaid
flowchart TD
  A["Attacker workstation"] --> B["Remote desktop or console"]
  B["Remote desktop or console"] --> C["Isolated lab network"]
  C["Isolated lab network"] --> D["Vulnerable Windows virtual machine"]
  D["Vulnerable Windows virtual machine"] --> E["Standard user session"]
  E["Standard user session"] --> F["List services and paths"]
  F["List services and paths"] --> G["Check path quoting"]
  G["Check path quoting"] --> H["Check folder permissions"]
  H["Check folder permissions"] --> I["Harmless validation"]
```

Read the diagram from top to bottom. You list services, check path quoting, check folder permissions, and then validate one issue. Each step should appear in your notes.

Verify that the virtual machine is reachable and that your account is standard before you begin.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One Windows virtual machine at the lab address assigned by your instructor.
- Authorized account. The single standard user account supplied for the exercise.
- Allowed activity. Reading service configuration, checking folder permissions, and performing one controlled validation of the course-provided weak service.
- Prohibited activity. Starting or stopping services, changing service configuration, installing services, adding persistence, modifying files outside the lab folder, and testing outside the lab.
- Test window. A recorded block of time.
- Emergency stop. Stop if the virtual machine becomes unresponsive or if the service behavior changes unexpectedly.

Use [[Scope-Definition]] and [[Testing-Boundaries]] for framing. Permission to read service configuration is not permission to restart a service. Keep the scope file with your evidence.

> [!warning]+ One service only
>
> Your authorization covers the single course-provided service. Do not test any other service. Do not restart the target service unless your instructor explicitly authorizes it, because restarting changes system state.

---

## Initial Conditions

Check these conditions before you begin.

- The virtual machine is restored to a clean snapshot.
- The standard user account works.
- The course-provided weak service is present.
- A snapshot exists for the virtual machine.
- Your notes contain the scope summary and a timestamp.
- You completed the general enumeration scenario, or you can repeat its core commands quickly.

Connect and confirm identity.

```powershell
whoami
whoami /groups | Select-String "Integrity"
hostname
```

Purpose and explanation. These commands confirm the account, show the integrity level, and print the machine name. A typical result shows a standard user with medium integrity. If you are an administrator, the lab is not in the intended state. Reset it before continuing.

---

## Starting Information

You receive the following brief.

- The machine is a Windows training virtual machine.
- You have one standard user account.
- Several services exist. One was placed by the course.
- The client wants a validated boundary failure for that one service, plus a root cause.
- No service list is provided.

This is a gray-box start. Write down your assumption that the course service has either an unquoted path or a writable folder. You will confirm it from the inventory.

---

## Reconnaissance Tasks

Begin by learning what services exist.

1. List services with their executable paths and start accounts.
2. Note which services run under a privileged account.
3. Identify any executable path that contains spaces and is not quoted.
4. Compare the list with the lab brief to find the course service.
5. Record the service name, display name, path, and account.

Use the following command.

```powershell
Get-CimInstance Win32_Service | Select-Object Name, PathName, StartName, State | Format-Table -AutoSize
```

Purpose and explanation. This command queries service configuration through Windows Management Instrumentation. `PathName` is the executable command line. `StartName` is the account under which the service runs. `State` shows whether it is running. A typical result includes many services running as LocalSystem. Record the exact line for the course service. Treat external guide output as illustrative.

A common error is to read only the display name. The service name and the executable path are what matter for analysis.

---

## Enumeration Tasks

Inspect the candidate service and its folder.

1. Read the exact path string and note whether quotation marks surround the executable.
2. Note each directory in the path that has a space in its name.
3. Check permissions on the service's binary folder using `icacls` or the folder properties.
4. Check whether your standard user can create a file in that folder. Use a read-only permission check first.
5. Note whether the service runs under LocalSystem or another account.

Use the following commands. Replace the path with the one from your own lab.

```powershell
(Get-CimInstance Win32_Service -Filter "Name='CourseSvc'").PathName
icacls "C:\Program Files\Course App"
```

Purpose and explanation. The first command prints the executable path for one service. The second command prints the access control list for a folder. A typical result lists identities such as Users or Authenticated Users with write permissions. Treat that description as illustrative. Your own lab is authoritative. Do not create a file during enumeration; only read permissions.

Keep the candidate table with a column for the path, the account, and the permission result.

---

## Vulnerability Analysis Tasks

Form a hypothesis before you act.

1. Confirm that the service runs under a privileged account.
2. Decide whether the issue is an unquoted path, a writable folder, or both.
3. Predict what would happen if the service resolves its executable from a location your account can influence.
4. Choose a harmless proof that reports identity or writes a marker in a lab folder. [[Local-Code-Execution-Concepts]] describes proof of execution.
5. Write the precondition and predicted observation in your notes.

Use a note format like this.

```text
Candidate S1
  Service: CourseSvc
  Account: LocalSystem
  Path issue: contains spaces and is not quoted
  Folder permission: standard users can write
  Prediction: a user-controlled file in the path is treated as the executable
  Planned proof: harmless marker that shows the privileged context
  Status: hypothesis only
```

Purpose and explanation. This text block is a note template, not executable code. It records reasoning before action. Do not write the exact command here. The walkthrough belongs in [[Windows-Service-Solution]].

Add one service you expect to be safe and explain why. Testing your own expected failure keeps the work honest.

---

## Exploitation Validation Tasks

Validate the hypothesis with one controlled action.

Rules for validation.

- Use only the course-provided service named in your scope.
- Use a harmless marker or identity report as proof. Do not use destructive commands.
- Do not stop or restart the service unless your instructor explicitly authorizes it.
- Remove every file you create immediately after capturing evidence.
- Stop as soon as one clear result is captured.

Proof of a service boundary failure means that an action you performed as a standard user caused code to run in the privileged service context. A marker file with a privileged owner or a harmless identity report is enough. If the result does not appear, check whether a restart is required and ask your instructor before restarting anything.

Clean up every temporary file and leave the service configuration unchanged. [[Exploit-Validation-Methods]] explains proof standards.

> [!note]+ Walkthrough is separate
>
> This scenario does not include the exact command sequence. The learning goal is to reason about path resolution and folder trust before you act. [[Windows-Service-Solution]] in the Solutions folder contains the full walkthrough. Read it only after your own hypothesis is written.

---

## Privilege Analysis Tasks

Analyze the privilege change.

1. Explain why a service running as LocalSystem has more privilege than your interactive user. [[Windows-Security-Token-Model]] describes token identity.
2. Describe the boundary that failed. Name the trusted path or folder and the missing restriction.
3. Classify this as vertical escalation. [[Horizontal-vs-Vertical-Privilege-Escalation]] defines the term.
4. Explain why a marker proves execution but does not describe full business impact. [[Demonstrating-Access-vs-Impact]] covers the difference.
5. Note that the service account determines the privilege of every action the service performs.

Do not add persistence or change other services. Those actions are outside the scenario boundary. [[Persistence-Risk-Assessment]] explains why testers avoid them.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- The service enumeration output saved as a text file.
- The exact path string for the course service.
- The folder permission output.
- The exact validation action and its output.
- A record of every file you created and removed.
- A note stating that service configuration was unchanged.

Never fabricate output. If you needed a restart and your instructor authorized it, record that fact. If you did not, say so. [[Evidence-Collection-PE]] gives the standard for minimal evidence.

Redact any credential you encounter. Do not include real personal data.

---

## Reporting Tasks

Write one finding and a short service summary.

The finding should include the following parts.

1. Title naming the service boundary failure.
2. Scope statement with the authorized machine and service.
3. Precondition, including the service account and path or permission condition.
4. Reproduction steps clear enough for another student to follow.
5. Evidence reference.
6. Root cause. State that the service trusted a path or folder that a lower-privilege user could influence.
7. Impact. Describe the real-world risk in plain language and tie it to the harmless proof.
8. Remediation. Recommend quoting service paths, restricting folder permissions to administrators, using a dedicated low-privilege service account, and auditing service configurations. [[Mitigation-and-Hardening-PE]] covers hardening.
9. Severity using [[CVSS-v4.0]] with current v4.0 metric names. [[Exploitability-Assessment]] helps you judge reachability.

The service summary should list how many services you reviewed and which ones held. Use [[Reporting-in-Penetration-Testing]] for structure.

Write an executive summary without command syntax. A manager needs to know that a routine service could be influenced by an ordinary user.

---

## Expected Observations

You should observe the following.

- Several services run under privileged accounts.
- One course service has an unquoted path or a folder writable by standard users.
- A harmless validation shows code running in the privileged context.
- Your login identity remains a standard user.
- The service configuration is unchanged after cleanup.

You should not observe persistence, changed services, or effects on other machines. If any of those happen, stop and restore the snapshot.

Your own lab is authoritative. Do not force results to match this list.

---

## Hints

- If many services appear, start with those whose paths contain spaces.
- If a path is quoted, check folder permissions instead of assuming the issue is absent.
- If a proof does not appear, check whether the service reads its executable only at startup.
- Ask your instructor before restarting any service.
- Use a harmless marker that proves execution without changing system state.
- Remove every temporary file you create.
- Read [[Unquoted-Service-Paths]] in Module 07 if path resolution is unfamiliar.

---

## Common Mistakes

- Restarting a service without authorization.
- Testing more than the single in-scope service.
- Using a destructive proof in a privileged context.
- Leaving a temporary file in a service folder.
- Assuming every service runs as LocalSystem.
- Adding persistence after a successful validation.
- Reporting the marker as full impact rather than proof of execution.
- Ignoring a service whose configuration held.
- Testing services on a machine outside the lab.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Remove every file you created during validation.
2. Confirm that the service configuration and path are unchanged.
3. Confirm that no new service was installed.
4. Close the remote desktop session or console window.
5. Save notes and evidence in the dedicated folder.
6. Restore the virtual machine snapshot.

A snapshot restore returns the machine to the starting state. If snapshots are unavailable, power off the virtual machine and discard changes according to your lab policy. Confirm that no test process remains running. [[Cleanup-and-Restoration]] explains the professional reason for restoration.

---

## Discussion Questions

1. Why does the service account matter more than the interactive user for a service action?
2. How does an unquoted path create ambiguity?
3. Which remediation fixes the root cause, and which only reduces impact?
4. Why is a harmless marker enough to prove a boundary failure?
5. Why should a tester avoid restarting services without permission?
6. How would you retest after the folder permissions are corrected?
7. What would you tell a manager about service risk in two sentences?

---

## Further Learning Resources

- [[Windows-Service-Solution]] for the complete walkthrough and reasoning.
- [[Windows-Services-PE]] for service privilege mechanics.
- [[Unquoted-Service-Paths]] for path resolution details.
- [[Windows-Local-Enum-Scenario]] for the enumeration pass that precedes this exercise.
- [[Windows-Registry-Scenario]] for a different Windows boundary.
- [[Mitigation-and-Hardening-PE]] for defensive guidance.
- `06-Operating-System-Security/` in this vault for Windows service internals.

## References
- [Microsoft Learn - Windows services](https://learn.microsoft.com/en-us/windows/win32/services/services) — Microsoft. Accessed 2026-11-26.
- [Microsoft Learn - Win32_Service class](https://learn.microsoft.com/en-us/windows/win32/cimwin32prov/win32-service) — Microsoft. Accessed 2026-11-26.
- [Microsoft Learn - icacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK - Windows Service](https://attack.mitre.org/techniques/T1543/003/) — MITRE. Accessed 2026-11-26.
- [MITRE CWE-428 Unquoted Search Path](https://cwe.mitre.org/data/definitions/428.html) — MITRE. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
