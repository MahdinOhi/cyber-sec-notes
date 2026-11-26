---
title: "Scenario: Windows Registry - Validating Registry Permission Boundaries"
aliases:
  - Windows Registry Scenario
tags:
  - penetration-testing
  - scenario
  - privilege-escalation
  - windows
  - registry
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Windows Privilege Escalation
difficulty: Intermediate
---

# Scenario: Windows Registry - Validating Registry Permission Boundaries

This scenario teaches privilege analysis of the Windows registry. You work on a deliberately vulnerable virtual machine where a registry configuration can be influenced by a standard user. You learn how the registry is structured, how to read permissions on keys, and how to validate the boundary safely.

> [!info]+ Key idea
>
> The Windows registry stores configuration that privileged processes read. In this lab you read registry keys and their permissions, find one that a standard user can change, and prove the boundary with a harmless action.

---

## Scenario Title

Windows Registry - Validating Weak Key Permissions and User-Controlled Autorun Values

---

## Difficulty Level

Intermediate. You should have completed [[Windows-Local-Enum-Scenario]] or have equivalent enumeration experience. Read [[Windows-Registry-Permissions]] and [[Windows-Security-Token-Model]] before you start. [[Scheduled-Task-Misconfigurations-Windows]] is useful background for autorun concepts.

The difficulty is moderate. The registry is large, and key names can be unfamiliar. You must connect a writable key to a privileged reader.

---

## Estimated Completion Time

Five to six hours. This includes setup, registry exploration, permission review, safe validation, evidence capture, and reporting.

---

## Learning Objectives

By the end of this scenario you can:

1. Distinguish HKCU from HKLM and explain why the difference matters.
2. Read the access control entries on a registry key.
3. Identify a privileged reader of a user-writable value.
4. Validate with a reversible marker and restore the original value.
5. Recommend restricting privileged configuration keys to administrators.

---
## Background Story

A fictional company is reviewing a Windows workstation before it joins a production network. The workstation has a custom application that stores its startup configuration in the registry. A reviewer suspects that the application wrote a key with permissions that allow standard users to change it.

The company gives you a standard user account on a local virtual machine and asks whether this registry configuration creates a privilege boundary problem. You are authorized to validate one issue on this machine only. You must use a harmless action and restore the original configuration afterward.

The story is fictional. The machine is local and isolated. You never test registry permissions on a production system without written permission.

---

## Lab Architecture

The lab has one vulnerable Windows virtual machine and one attacker workstation on an isolated network. The target has a course-provided registry key under a hive that a standard user can modify. A privileged process or a scheduled task reads that key.

Licensing and availability note. Windows has its own licensing terms. Use an evaluation edition or a lab license that permits your use case, and verify current terms from official vendor documentation. If you use a deliberately vulnerable Windows image from a training project, verify its current availability, license, and source before use. Keep the virtual machine on a host-only or internal network. Do not expose it to the internet. Take a snapshot before you begin.

The registry is a hierarchical database. A hive is a top-level section such as HKEY_LOCAL_MACHINE (often shortened to HKLM) or HKEY_CURRENT_USER (often shortened to HKCU). HKLM holds machine-wide settings. HKCU holds settings for the current user. A key is a node in the hierarchy, and a value is a named entry under a key. Values can hold strings, numbers, or binary data.

Autorun locations are registry keys that Windows or applications read when a user logs on or a process starts. A standard user can usually write to their own HKCU autorun key. That is expected and not itself a boundary failure. The problem appears when a privileged process reads a value that a standard user controls. [[Windows-Registry-Permissions]] explains how permissions are evaluated.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- The vulnerable Windows virtual machine with the course-provided registry key.
- The standard user account supplied by the instructor.
- A client for remote access, or direct console access.
- PowerShell for registry queries. It is included with Windows.
- A text editor for notes.
- Optional: WinPEAS or Seatbelt from official sources. Only run them on your own lab and verify current source and license. [[WinPEAS-and-Seatbelt]] explains their role.

Confirm that you can read a registry key.

```powershell
Get-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Run"
```

Purpose and explanation. This command reads values from the current user's autorun key. A typical result lists startup entries or returns nothing if the key is empty. If the command is denied, stop and check the lab setup. Do not try to bypass the denial.

---

## Network Topology

The attacker connects to the vulnerable virtual machine over the isolated network. All registry reading and validation happens locally on that machine.

```mermaid
flowchart TD
  A["Attacker workstation"] --> B["Remote desktop or console"]
  B["Remote desktop or console"] --> C["Isolated lab network"]
  C["Isolated lab network"] --> D["Vulnerable Windows virtual machine"]
  D["Vulnerable Windows virtual machine"] --> E["Standard user session"]
  E["Standard user session"] --> F["Read registry hives"]
  F["Read registry hives"] --> G["Check key permissions"]
  G["Check key permissions"] --> H["Identify privileged reader"]
  H["Identify privileged reader"] --> I["Harmless validation"]
```

Read the diagram from top to bottom. You read registry values, check permissions, identify the privileged reader, and validate with a harmless action. Each step needs evidence.

Verify that the virtual machine is reachable and that your account is standard before you begin.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One Windows virtual machine at the lab address assigned by your instructor.
- Authorized account. The single standard user account supplied for the exercise.
- Allowed activity. Reading registry keys and permissions, changing the single course-provided value, waiting for or triggering the documented reader, and restoring the original value.
- Prohibited activity. Changing other registry keys, creating new autorun entries, adding users, installing software, adding persistence, and testing outside the lab.
- Test window. A recorded block of time.
- Emergency stop. Stop if the virtual machine becomes unresponsive or if the registry reader behaves unexpectedly.

Use [[Scope-Definition]] and [[Testing-Boundaries]] for framing. Permission to read a key is not permission to change it. Keep the scope file with your evidence.

> [!warning]+ One value only
>
> Your authorization covers the single course-provided value. Do not add a new autorun entry. Do not change any other key. Restore the original value immediately after capturing evidence.

---

## Initial Conditions

Check these conditions before you begin.

- The virtual machine is restored to a clean snapshot.
- The standard user account works.
- The course-provided registry value is present.
- A snapshot exists for the virtual machine.
- Your notes contain the scope summary and a timestamp.
- You have a record of the original value content from your instructor or from your own read.

Connect and confirm identity.

```powershell
whoami
whoami /groups | Select-String "Integrity"
hostname
```

Purpose and explanation. These commands confirm the account, integrity level, and machine name. A typical result shows a standard user with medium integrity. If you are an administrator, the lab is not in the intended state. Reset it before continuing.

---

## Starting Information

You receive the following brief.

- The machine is a Windows training virtual machine.
- You have one standard user account.
- A custom application stores startup configuration in the registry.
- One key may allow standard users to change a value that a privileged process reads.
- The client wants the issue named, explained, and validated with a harmless action.

This is a gray-box start. Write down your assumption that a HKLM key or a key read by a privileged process has weak permissions. You will confirm it. [[Gray-Box-Testing]] describes this style.

---

## Reconnaissance Tasks

Begin by reading autorun and application configuration locations.

1. Read the standard user autorun key and note the entries.
2. Read the machine-wide autorun key if your account can read it.
3. Look for the course application's key under HKLM or HKCU.
4. Note the value names and their data types.
5. Record any key whose name suggests a privileged reader, such as an application service configuration.

Use the following commands.

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Run" -ErrorAction SilentlyContinue
Get-ItemProperty -Path "HKLM:\SOFTWARE\CourseApp" -ErrorAction SilentlyContinue
```

Purpose and explanation. The first command reads the machine-wide autorun key. The second reads a course application key. The `ErrorAction SilentlyContinue` parameter suppresses errors for keys that do not exist or cannot be read. A typical result lists value names and data. Record exact values from your own lab. Treat external guide output as illustrative.

If a key is unreadable, record the error. It may mean the boundary holds.

---

## Enumeration Tasks

Inspect the key permissions and find the reader.

1. Read the security descriptor of the candidate key.
2. Identify whether standard users or the Users group have write access.
3. Determine which process or task reads the value. Look at scheduled tasks and services.
4. Note whether the reader runs under a privileged account.
5. Save a copy of the original value content before any change.

Use the following command. Replace the path with a candidate from your own lab.

```powershell
(Get-Acl -Path "HKLM:\SOFTWARE\CourseApp").Access | Format-Table IdentityReference, RegistryRights, AccessControlType -AutoSize
```

Purpose and explanation. The `Get-Acl` command reads the security descriptor of a registry key. The `Access` property lists access control entries. The `Format-Table` command keeps three useful columns. A typical result includes entries for Administrators, SYSTEM, and possibly Users. Treat that description as illustrative. Your own lab is authoritative.

Keep a candidate table with the key path, the writable identity, and the privileged reader.

---

## Vulnerability Analysis Tasks

Form a hypothesis before you act.

1. Confirm that a standard user can write the value.
2. Confirm that a privileged process reads the value.
3. Predict what the reader will do with a changed value.
4. Choose a harmless action that proves the reader used your changed value. A marker written to a lab folder is enough. [[Local-Code-Execution-Concepts]] describes proof of execution.
5. Write the precondition and predicted observation in your notes.

Use a note format like this.

```text
Candidate R1
  Key: HKLM\SOFTWARE\CourseApp
  Writable identity: Users
  Reader: scheduled task running as SYSTEM
  Prediction: a changed value is used by the privileged reader
  Planned proof: harmless marker in a lab folder
  Status: hypothesis only
```

Purpose and explanation. This text block is a note template, not executable code. It records reasoning before action. Do not include the exact changed value here. The point is to connect a writable key to a privileged reader.

Add a key you expect to be safe, such as the HKCU autorun key for your own account, and explain why it is not a boundary failure.

---

## Exploitation Validation Tasks

Validate the hypothesis with one controlled change.

Rules for validation.

- Change only the course-provided value named in your scope.
- Use a harmless marker action. Do not use destructive commands.
- Wait for the documented reader or trigger it only if your instructor authorizes it.
- Record the exact original value, the exact change, and the result.
- Restore the original value immediately after capturing evidence.

Proof of a registry boundary failure means that a privileged process used your changed value. A marker file in a lab folder with a privileged owner is a clear, contained result. If no marker appears, check the reader schedule and the value name before you conclude that the control held.

Do not add a new autorun entry to keep a lasting effect. That would create persistence, which is outside the scope. [[Persistence-Risk-Assessment]] explains why testers avoid it. [[Exploit-Validation-Methods]] explains proof standards.

> [!note]+ No exact value here
>
> This scenario does not include the exact value to write. The learning goal is to design a harmless test from the reader logic you observed. Use an instructor-provided Solutions note only after your hypothesis is complete.

---

## Privilege Analysis Tasks

Analyze the privilege change.

1. Explain why a privileged reader applies its own token when it uses a registry value. [[Windows-Security-Token-Model]] describes token identity.
2. Describe the boundary that failed. Name the writable key and the missing access restriction.
3. Classify this as vertical escalation. [[Horizontal-vs-Vertical-Privilege-Escalation]] defines the term.
4. Explain why a standard user's own HKCU autorun key is expected and not a boundary failure. The distinction is the identity of the reader.
5. Note that a registry key can be read by more than one process, which increases the impact of weak permissions.

Do not expand the result into persistence or lateral movement. Those actions are outside the scenario boundary.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- The registry values you read, saved as text.
- The access control entry output for the candidate key.
- A copy of the original value content.
- The exact change you made and the time.
- The marker listing that shows the privileged owner.
- A record that you restored the original value.

Never fabricate output. If you waited for two reader cycles and the result appeared on the second, record that honestly. [[Evidence-Collection-PE]] gives the standard for minimal evidence.

Redact any credential you find in registry values. Do not include real personal data.

---

## Reporting Tasks

Write one finding and a short registry summary.

The finding should include the following parts.

1. Title naming the registry boundary failure.
2. Scope statement with the authorized machine and key.
3. Precondition, including the writable identity and the privileged reader.
4. Reproduction steps with the exact key, value, and wait interval.
5. Evidence reference.
6. Root cause. State that a privileged process trusted a registry value that a lower-privilege user could change.
7. Impact. Describe the real-world risk in plain language and tie it to the harmless proof.
8. Remediation. Recommend restricting key permissions to administrators, storing privileged configuration in protected locations, validating values before use, and auditing registry access control lists. [[Mitigation-and-Hardening-PE]] covers hardening.
9. Severity using [[CVSS-v4.0]]. Consider how the reader interval affects exploitability. [[Exploitability-Assessment]] helps with that judgment.

The registry summary should list the locations you reviewed and which ones held. Use [[Reporting-in-Penetration-Testing]] for structure.

Write an executive summary without command syntax. A manager needs to know that a routine configuration value could be influenced by an ordinary user.

---

## Expected Observations

You should observe the following.

- Standard users can write to their own HKCU autorun key. This is expected.
- One HKLM or application key allows a standard user to change a value.
- A privileged process or scheduled task reads that value.
- After a harmless change, a marker appears with a privileged owner.
- The original value can be restored.
- Your login identity remains a standard user.

You should not observe new autorun entries, persistence, or effects on other machines. If any of those happen, stop and restore the snapshot.

Your own lab is authoritative. Do not force results to match this list.

---

## Hints

- If a key is unreadable, record the error instead of guessing its contents.
- If many values appear, focus on the application named in the lab brief.
- If the reader does not run, check its schedule before changing the value again.
- Keep a copy of the original value before you change anything.
- Use a marker that proves execution without changing system state.
- Restore the value immediately after capturing evidence.
- Read [[Windows-Registry-Permissions]] in Module 07 if access control entries are unfamiliar.

---

## Common Mistakes

- Adding a new autorun entry instead of changing the in-scope value.
- Confusing HKCU with HKLM when identifying the privileged reader.
- Forgetting to restore the original value.
- Using a destructive command in the changed value.
- Treating a standard user's own HKCU key as a vulnerability.
- Adding persistence after a successful validation.
- Reporting the marker as full impact rather than proof of execution.
- Ignoring a key whose permissions held.
- Testing registry permissions on a machine outside the lab.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Restore the registry value to its original content.
2. Remove the marker file from the lab folder.
3. Confirm that no new autorun entry exists.
4. Close the remote desktop session or console window.
5. Save notes and evidence in the dedicated folder.
6. Restore the virtual machine snapshot.

A snapshot restore returns the machine to the starting state. If snapshots are unavailable, power off the virtual machine and discard changes according to your lab policy. Confirm that no test process remains running. [[Cleanup-and-Restoration]] explains the professional reason for restoration.

---

## Discussion Questions

1. Why is a writable HKCU key usually expected but a writable HKLM key is not?
2. How do you identify the privileged reader of a registry value?
3. Why is a marker enough to prove a boundary failure?
4. What remediation fixes the root cause rather than the symptom?
5. Why should a tester avoid adding persistence after validation?
6. How would you retest after the key permissions are corrected?
7. What would you tell a manager about registry risk in two sentences?

---

## Further Learning Resources

- [[Windows-Registry-Permissions]] for registry access control in depth.
- [[Windows-Security-Token-Model]] for the token identity of a privileged reader.
- [[Windows-Local-Enum-Scenario]] for the enumeration pass that precedes this exercise.
- [[Windows-Service-Scenario]] for a different Windows boundary.
- [[Windows-Token-Scenario]] for token privileges.
- [[Persistence-Risk-Assessment]] for why testers avoid lasting changes.
- `06-Operating-System-Security/` in this vault for Windows configuration internals.

## References
- [Microsoft Learn - Registry](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry) — Microsoft. Accessed 2026-11-26.
- [Microsoft Learn - Get-Acl](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) — Microsoft. Accessed 2026-11-26.
- [Microsoft Learn - Registry Security and Access Rights](https://learn.microsoft.com/en-us/windows/win32/sysinfo/registry-security-and-access-rights) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK - Registry Run Keys](https://attack.mitre.org/techniques/T1547/001/) — MITRE. Accessed 2026-11-26.
- [MITRE CWE-732 Incorrect Permission Assignment](https://cwe.mitre.org/data/definitions/732.html) — MITRE. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
