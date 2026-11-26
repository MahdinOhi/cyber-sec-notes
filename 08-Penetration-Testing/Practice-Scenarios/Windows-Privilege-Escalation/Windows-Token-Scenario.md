---
title: "Scenario: Windows Token - Validating Token Privileges and Impersonation Boundaries"
aliases:
  - Windows Token Scenario
tags:
  - penetration-testing
  - scenario
  - privilege-escalation
  - windows
  - tokens
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Practice Scenarios - Windows Privilege Escalation
difficulty: Advanced
---

# Scenario: Windows Token - Validating Token Privileges and Impersonation Boundaries

This scenario teaches advanced token analysis on Windows. You work on a deliberately vulnerable virtual machine where a process holds a token privilege that a standard user can misuse. You learn how token privileges work, how they differ from group membership, and how to validate the boundary without causing damage.

> [!info]+ Key idea
>
> An access token carries both group memberships and privileges. In this lab you read those fields, identify a privilege that enables a privileged action, and prove the boundary with a contained demonstration.

---

## Scenario Title

Windows Token - Validating Token Privileges, Integrity Levels, and Impersonation Boundaries

---

## Difficulty Level

Advanced. You should have completed [[Windows-Local-Enum-Scenario]], [[Windows-Service-Scenario]], and [[Windows-Registry-Scenario]], or have equivalent experience. Read [[Windows-Token-Privileges]], [[Windows-Security-Token-Model]], and [[Local-vs-Remote-Privilege-Escalation]] before you start. [[Demonstrating-Access-vs-Impact]] is important for keeping the exercise contained.

The difficulty is high because token concepts are subtle. You must distinguish a privilege that is present in a token from one that is enabled, and you must understand integrity levels and user account control.

---

## Estimated Completion Time

Six to eight hours. This includes setup, detailed token analysis, safe validation, evidence capture, and a technical report with a clear impact discussion.

---

## Learning Objectives

By the end of this scenario you can:

1. Distinguish token privileges from group memberships.
2. Explain the difference between a present and an enabled privilege.
3. Describe integrity levels and user account control in your own words.
4. Validate one token boundary with a contained, reversible proof.
5. Avoid persistence, impersonation, and credential access.

---
## Background Story

A fictional company is preparing a Windows workstation for a sensitive role. A reviewer is concerned that a custom service runs with a token that holds more privileges than it needs. The company deploys a local virtual machine with that configuration and gives you a standard user account.

Your task is to read the token configuration, identify which privileges matter, and validate one boundary with a contained demonstration. You must not expand access beyond the lab, add persistence, or affect other systems. The company wants a precise explanation of how token privileges create risk.

The story is fictional. The machine is local and isolated. You never test token manipulation on a production system without written permission.

---

## Lab Architecture

The lab has one vulnerable Windows virtual machine and one attacker workstation on an isolated network. The target has a course-provided process or service whose token includes a privilege that enables a privileged action. Your standard user session has a filtered token with limited privileges.

Licensing and availability note. Windows has its own licensing terms. Use an evaluation edition or a lab license that permits your use case, and verify current terms from official vendor documentation. If you use a deliberately vulnerable Windows image from a training project, verify its current availability, license, and source before use. Keep the virtual machine on a host-only or internal network. Do not expose it to the internet. Take a snapshot before you begin.

An access token contains the user security identifier, group security identifiers, token privileges, and an integrity level. A token privilege is a permission that enables a specific system action, such as taking ownership of a file, loading a driver, or acting as part of the operating system. A privilege can be present in a token but disabled. A process must enable it before it can use it.

User account control can create two tokens for an administrator account. A filtered token has limited privileges for ordinary tasks. An elevated token has full privileges and is used only when the user consents to elevation. A standard user has no elevated token available. Integrity levels add another boundary. A process at medium integrity cannot write to a higher integrity object even if the access control list would allow it.

The course scenario uses one privilege that a standard user can exercise through a vulnerable helper. [[Windows-Token-Privileges]] describes common privileges and their meanings. [[Windows-Security-Token-Model]] describes how the token is built.

---

## Required Software

Prepare the following items.

- A virtualization platform with host-only or internal networking. Check license terms for your use case.
- The vulnerable Windows virtual machine with the course-provided token condition.
- The standard user account supplied by the instructor.
- A client for remote access, or direct console access.
- PowerShell for token and process queries. It is included with Windows.
- A text editor for notes.
- Optional: WinPEAS or Seatbelt from official sources. Only run them on your own lab and verify current source and license. [[WinPEAS-and-Seatbelt]] explains their role.

Confirm that you can read your own token.

```powershell
whoami /priv
```

Purpose and explanation. This command lists the privileges in your current token and shows whether each is enabled. A typical result for a standard user shows a short list with most privileges disabled. Record the exact values from your own lab. Do not assume a fixed set across Windows versions.

---

## Network Topology

The attacker connects to the vulnerable virtual machine over the isolated network. All token reading and validation happens locally on that machine.

```mermaid
flowchart TD
  A["Attacker workstation"] --> B["Remote desktop or console"]
  B["Remote desktop or console"] --> C["Isolated lab network"]
  C["Isolated lab network"] --> D["Vulnerable Windows virtual machine"]
  D["Vulnerable Windows virtual machine"] --> E["Standard user filtered token"]
  E["Standard user filtered token"] --> F["Read privileges and groups"]
  F["Read privileges and groups"] --> G["Inspect process tokens"]
  G["Inspect process tokens"] --> H["Identify enabled privileged action"]
  H["Identify enabled privileged action"] --> I["Contained demonstration"]
```

Read the diagram from top to bottom. You read your own token, inspect other process tokens, identify the relevant privilege, and perform a contained demonstration. Each step needs evidence.

Verify that the virtual machine is reachable and that your account is standard before you begin.

---

## Scope and Authorization

Write a scope document with the following fictional authorization.

- Authorized target. One Windows virtual machine at the lab address assigned by your instructor.
- Authorized account. The single standard user account supplied for the exercise.
- Allowed activity. Reading token privileges, groups, and integrity levels. Inspecting process token metadata. Performing one contained demonstration of the course-provided privilege misuse.
- Prohibited activity. Creating new tokens for persistence, impersonating a real user, accessing a real credential, changing system configuration, adding users, installing software, and testing outside the lab.
- Test window. A recorded block of time.
- Emergency stop. Stop if the virtual machine becomes unresponsive or if the demonstration affects a resource outside the lab.

Use [[Scope-Definition]] and [[Technical-Access-vs-Authorization]] for framing. Permission to read token data is not permission to manipulate tokens on any other system. Keep the scope file with your evidence.

> [!warning]+ Contained demonstration only
>
> Your demonstration must prove that a privilege enables an action. It must not create a lasting identity, harvest a credential, or affect another user. [[Demonstrating-Access-vs-Impact]] explains the boundary between proof and expansion.

---

## Initial Conditions

Check these conditions before you begin.

- The virtual machine is restored to a clean snapshot.
- The standard user account works.
- The course-provided token condition is present.
- A snapshot exists for the virtual machine.
- Your notes contain the scope summary and a timestamp.
- You have a reference for token privilege names, such as Microsoft Learn documentation.

Connect and confirm identity.

```powershell
whoami
whoami /user
whoami /groups
```

Purpose and explanation. These commands print your account, security identifier, groups, and integrity level. A typical result shows a standard user with medium integrity. If you are an administrator, the lab is not in the intended state. Reset it before continuing.

---

## Starting Information

You receive the following brief.

- The machine is a Windows training virtual machine.
- You have one standard user account.
- A course-provided process holds a privilege that enables a privileged action.
- The client wants the privilege named, its state recorded, and one contained demonstration.
- No process list is provided.

This is a gray-box start. Write down your assumption that the relevant token belongs to a course service or helper. You will confirm it from process token metadata. [[Gray-Box-Testing]] describes this style.

---

## Reconnaissance Tasks

Begin by reading your own token and the tokens of visible processes.

1. List your privileges and note which are enabled.
2. List your groups and note your integrity level.
3. Check whether user account control is enabled and what it means for your account.
4. List processes with their owners and note any running under a privileged account.
5. Identify the course-provided process from the lab brief.

Use the following commands.

```powershell
whoami /priv
whoami /groups
Get-CimInstance Win32_Process | Select-Object Name, ProcessId | Format-Table -AutoSize
```

Purpose and explanation. The first command lists privileges. The second lists groups and integrity level. The third lists process names and identifiers. A typical result shows many processes owned by system accounts. Record exact values from your own lab. Do not infer privilege from process name alone.

---

## Enumeration Tasks

Inspect the course process token metadata.

1. Read the process owner and session for the course process.
2. Note any privilege that appears in the process token but not in yours.
3. Look up each unfamiliar privilege in official documentation and write one sentence about what it enables.
4. Note the integrity level of the course process.
5. Record whether the privilege is enabled or only present.

Use the following command. Replace the process name with one from your own lab.

```powershell
Get-Process -Name CourseHelper -ErrorAction SilentlyContinue | Select-Object ProcessName, Id, Path
```

Purpose and explanation. This command finds the course process by name and prints its identifier and executable path. A typical result shows one process. If the process does not appear, check the lab brief for the correct name. Do not try to read another process's memory or secrets. Token metadata is enough for this scenario.

Keep a candidate table with the process, owner, privilege, state, and meaning.

---

## Vulnerability Analysis Tasks

Form a hypothesis before you act.

1. Confirm that the course process token holds a privilege that enables a privileged action.
2. Explain the difference between a privilege that is present and one that is enabled.
3. Predict what a contained demonstration would show. For a privilege that permits taking ownership, a harmless file ownership change in a lab folder is enough. For a privilege that permits a system action, a harmless metadata read is enough. [[Local-Code-Execution-Concepts]] describes proof of execution.
4. Choose a demonstration that can be fully reversed.
5. Write the precondition and predicted observation in your notes.

Use a note format like this.

```text
Candidate T1
  Process: CourseHelper
  Owner: privileged account
  Relevant privilege: present and enabled
  Meaning: permits a specific privileged action in the lab
  Planned proof: reversible action on a lab-only object
  Status: hypothesis only
```

Purpose and explanation. This text block is a note template, not executable code. It records reasoning before action. Do not include the exact command here. The learning goal is to connect a token privilege to the action it enables.

Add a privilege from your own token that you expect to be harmless in context, and explain why. Testing your own expectation keeps the work honest.

---

## Exploitation Validation Tasks

Validate the hypothesis with one contained demonstration.

Rules for validation.

- Use only the course-provided process or helper named in your scope.
- Use a reversible action on a lab-only object.
- Do not create a new token for persistence.
- Do not impersonate a real user or access a real credential.
- Record the exact action, the exact output, and the evidence file.
- Restore the object immediately after capturing evidence.

Proof of a token boundary failure means that your standard user session caused an action that normally requires the privilege. A reversible change to a lab file or a harmless metadata result is enough. If the result does not appear, check whether the privilege is enabled rather than merely present. [[Exploit-Validation-Methods]] explains proof standards.

Stop as soon as one clear result is captured. Do not chain the result into further access. [[Demonstrating-Access-vs-Impact]] explains why the distinction matters.

> [!note]+ No command sequence here
>
> This scenario does not include the exact demonstration commands. The learning goal is to reason about token state and design a contained proof. Ask your instructor for the intended proof condition if your course has no Solutions note for this exercise.

---

## Privilege Analysis Tasks

Analyze what the result means.

1. Explain how an access token carries identity, groups, privileges, and integrity level. [[Windows-Security-Token-Model]] defines each field.
2. Explain why a present but disabled privilege cannot be used until enabled.
3. Explain how user account control changes the token of an administrator account. [[Windows-Token-Privileges]] covers this.
4. Classify the result as vertical escalation if it enabled a privileged action. [[Horizontal-vs-Vertical-Privilege-Escalation]] defines the term.
5. Explain why a contained demonstration is not the same as full compromise. [[Demonstrating-Access-vs-Impact]] makes the distinction clear.

Do not expand the result into persistence, credential access, or lateral movement. Those actions are outside the scenario boundary.

---

## Evidence Collection Tasks

Collect the following evidence.

- The scope document with a timestamp.
- Your own token privilege and group listings.
- The course process metadata and privilege list.
- Documentation links or notes that define the relevant privilege.
- The exact demonstration action and output.
- A record that you restored the affected object.
- A statement that no new token or persistence was created.

Never fabricate output. If you reformat output for readability, keep the raw file. Label illustrative examples clearly. [[Evidence-Collection-PE]] gives the standard for minimal evidence.

Redact any security identifier that maps to a real person outside the lab. Do not include real personal data.

---

## Reporting Tasks

Write one finding and a short token analysis summary.

The finding should include the following parts.

1. Title naming the token privilege and the affected process.
2. Scope statement with the authorized machine and process.
3. Precondition, including the token state and the standard user context.
4. Reproduction steps with the exact demonstration at a reproducible level.
5. Evidence reference.
6. Root cause. State that a privileged token exposed an action to a lower-privilege caller.
7. Impact. Describe the real-world risk in plain language and tie it to the contained proof.
8. Remediation. Recommend least privilege for service tokens, disabling unneeded privileges, limiting who can interact with the process, and monitoring privilege use. [[Mitigation-and-Hardening-PE]] covers hardening.
9. Severity using [[CVSS-v4.0]] with current v4.0 metric names. [[Exploitability-Assessment]] helps you judge reachability.

The token analysis summary should list the privileges you reviewed and which ones were irrelevant in context. Use [[Reporting-in-Penetration-Testing]] for structure.

Write an executive summary in plain language. A manager needs to know that a process had more privilege than its role required and that the lab proof was contained. Keep detailed token terminology in the technical section.

---

## Expected Observations

You should observe the following.

- Your standard user token has a short list of privileges, most disabled.
- Your integrity level is medium.
- The course process runs under a privileged account or with a privileged token.
- One privilege in that token enables a specific action.
- A contained demonstration shows that the action can be performed from your session.
- The affected object can be restored to its original state.

You should not observe new tokens, persistence, credential access, or effects on other machines. If any of those happen, stop and restore the snapshot.

Your own lab is authoritative. Do not force results to match this list.

---

## Hints

- If a privilege is present but disabled, record that state. It matters.
- Look up an unfamiliar privilege in official documentation before you form a hypothesis.
- If a demonstration fails, check the token state before you change the target object.
- Choose a reversible action on a lab-only object.
- Do not impersonate a real user or read a real credential.
- Restore every object you touch.
- Read [[Windows-Token-Privileges]] in Module 07 if the privilege names are unfamiliar.

---

## Common Mistakes

- Treating a present privilege as an enabled privilege.
- Creating a token for persistence after a successful demonstration.
- Impersonating a real account or accessing a real credential.
- Using an irreversible action to prove a point.
- Confusing group membership with token privilege.
- Ignoring integrity level when interpreting an access result.
- Reporting the demonstration as full compromise.
- Testing token manipulation on a machine outside the lab.

---

## Cleanup Instructions

Clean up at the end of the session.

1. Restore every object you changed during the demonstration.
2. Confirm that no new token, scheduled task, or service was created.
3. Confirm that no credential was copied to your notes or evidence folder.
4. Close the remote desktop session or console window.
5. Save notes and evidence in the dedicated folder.
6. Restore the virtual machine snapshot.

A snapshot restore returns the machine to the starting state. If snapshots are unavailable, power off the virtual machine and discard changes according to your lab policy. Confirm that no test process remains running. [[Cleanup-and-Restoration]] explains the professional reason for restoration.

---

## Discussion Questions

1. Why does an access token carry both groups and privileges?
2. What is the difference between a present privilege and an enabled privilege?
3. How does user account control change the privilege story for an administrator?
4. Why is a contained demonstration enough for a finding?
5. How does an integrity level restrict a process even when an access control list allows access?
6. Which remediation reduces the chance of misuse, and which detects it?
7. How would you explain token risk to a non-technical manager in two sentences?

---

## Further Learning Resources

- [[Windows-Token-Privileges]] for token privilege meanings.
- [[Windows-Security-Token-Model]] for the full token model.
- [[Local-vs-Remote-Privilege-Escalation]] for the scope of local escalation.
- [[Demonstrating-Access-vs-Impact]] for containment discipline.
- [[Windows-Local-Enum-Scenario]] for the enumeration pass that precedes this exercise.
- [[Mitigation-and-Hardening-PE]] for defensive guidance.
- `06-Operating-System-Security/` in this vault for Windows identity internals.

## References
- [Microsoft Learn - Access tokens](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-26.
- [Microsoft Learn - Privileges](https://learn.microsoft.com/en-us/windows/win32/secauthz/privileges) — Microsoft. Accessed 2026-11-26.
- [Microsoft Learn - Windows integrity mechanism](https://learn.microsoft.com/en-us/windows/win32/secauthz/windows-integrity-mechanism-design) — Microsoft. Accessed 2026-11-26.
- [Microsoft Learn - User Account Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/) — Microsoft. Accessed 2026-11-26.
- [MITRE ATT&CK - Access Token Manipulation](https://attack.mitre.org/techniques/T1134/) — MITRE. Accessed 2026-11-26.
- [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 specification](https://www.first.org/cvss/v4.0/) — FIRST. Accessed 2026-11-26.
