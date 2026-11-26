---
title: Windows Security Token Model
aliases:
  - Windows Security Token Model
  - Windows Access Token Architecture
tags:
  - penetration-testing
  - privilege-escalation
  - windows
  - architecture
type: architecture
status: reviewed
category: Privilege Escalation Concepts
difficulty: advanced
created: 2026-11-26
updated: 2026-11-26
---

# Windows Security Token Model

> [!info]+ Key idea
>
> Windows authorization compares an access token carried by a subject with a security descriptor attached to an object. Token composition, integrity, privileges, and impersonation decide the result.

> [!warning]+ Authorization boundary
>
> Inspect tokens and security descriptors only in an authorized lab. Do not use impersonation or privileges to access real accounts, processes, or systems outside the lab.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, event names, and output shapes are illustrative and were not executed on a live host.

This note is the architecture reference for Windows privilege. [[Windows-Privilege-Escalation]] is the practical hub. This note explains the token and descriptor structures, the access check algorithm, integrity policy, User Account Control, and impersonation. OS design background belongs to `06-Operating-System-Security/`. [[Windows-Token-Privileges]] covers the practical privilege analysis; [[Windows-Services-PE]] covers service contexts.

## 1. Fundamentals

### The access token

An access token is a kernel object that describes a security context. It holds a user security identifier, group security identifiers, privileges, an integrity level, a logon session identifier, and other attributes. Every process has a primary token. Threads can have impersonation tokens. The token travels with the process and is used for access checks.

A security identifier, shortened to SID, is a unique value for an account or group. Built-in groups have well-known SIDs that remain stable when names change. A group SID in a token may be enabled or deny-only. A deny-only SID is used only to deny access.

### The security descriptor

A securable object has a security descriptor. It contains an owner SID, a discretionary access control list, and a system access control list. The discretionary list holds allow and deny entries. The system list controls auditing. Each entry names a trustee SID and an access mask. Deny entries take precedence. A null discretionary list allows everyone. An empty list allows no one.

### Privileges and integrity

A privilege is a system-wide right stored in the token, such as `SeDebugPrivilege`. It is separate from object permissions. An integrity level is a mandatory trust label. Common levels are Low, Medium, High, and System. Mandatory integrity control runs before the discretionary check. A lower integrity subject cannot write to a higher integrity object by default.

### User Account Control

User Account Control gives an administrator two tokens. The filtered token has medium integrity and reduced privileges. The full token has high integrity and full privileges. An elevation prompt produces the full token for a process. Many escalation analyses ask whether a process obtained the full token without the expected prompt.

## 2. Core theory

### The Windows token model diagram

```mermaid
flowchart TD
  A["User logon or service start"] --> B["Primary access token created"]
  B --> C["User SID and group SIDs attached"]
  C --> D["Privileges assigned from policy"]
  D --> E["Integrity level attached"]
  E --> F["UAC filtering decision"]
  F --> G["Full or filtered token"]
  G --> H["Object security descriptor read"]
  H --> I["Integrity check then DACL check"]
  I --> J["Allowed or denied access"]
```

The diagram follows a logon to an access decision. The system creates a primary token. User and group identifiers attach. Privileges come from policy. An integrity level is assigned. User Account Control may filter the token. When the process requests access, Windows reads the object's security descriptor. It performs the integrity check first, then the discretionary check. The result is allow or deny. A tester reads token facts with `whoami /all` and descriptor facts with `Get-Acl` or `icacls`.

### Primary and impersonation tokens

A primary token represents a process identity. An impersonation token lets a thread use a different identity temporarily. Servers use impersonation to act as clients. Impersonation levels describe how fully the token can be used. Anonymous provides no identity. Identify allows identity queries. Impersonate allows actions on the local system. Delegate allows actions on other systems. A service with delegate-level impersonation can use a client identity across the network. A tester records the level in the lab.

### The access check algorithm

The kernel performs a sequence of checks. It reads the token's integrity level and the object's mandatory label. It denies a write if the subject level is lower than the object level, subject to policy. It then evaluates deny entries in the discretionary list. It accumulates allowed rights from matching allow entries. Privileges may override certain checks for specific operations. The result is an access mask that is returned to the caller. A tester who understands this sequence can explain why a write fails even when an access control entry appears to allow it.

### Restricted tokens

A restricted token has two sets of SIDs. The normal set is used for allow decisions. The restricting set is also checked, and access must be allowed for both. Restricted tokens are used in sandboxed applications. A process seen in one session may not represent the full user context. A tester records the process context.

### Token creation at logon and service start

At interactive logon, the Local Security Authority authenticates the user, obtains group membership, and builds a token. For a service, the Service Control Manager obtains a token for the configured account. Group membership is captured at token creation. A later group change does not alter an existing token. A new logon or service restart is required. This explains lab results where membership appears correct in the directory but not in the token.

### Deny-only SIDs and universal groups

A deny-only SID appears in the token for deny decisions only. It cannot grant access. Domain group expansion may include nested groups. A tester records enabled groups separately from deny-only groups. A conclusion based on a group name without checking its token state can be wrong.

## 3. Technical internals

### Reading the token

```powershell
# Illustrative commands. NOT_TESTED on a live host.
whoami /user
whoami /groups
whoami /priv
whoami /all
```

`whoami /user` prints the account and SID. `whoami /groups` prints group SIDs, attributes, and integrity level. `whoami /priv` prints privileges and states. `whoami /all` combines them. Expected output is a table. Interpretation focuses on enabled groups, integrity level, and enabled privileges. Common errors include cached group membership and a long output that wraps. Limitations include an edition without the command, in which case PowerShell alternatives apply.

### Reading a security descriptor

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-Acl -Path "C:\Lab\File.txt" | Format-List Owner,Access
icacls "C:\Lab\File.txt"
(Get-Acl -Path "C:\Lab\File.txt").Sddl
```

`Get-Acl` returns owner and access rules. `icacls` prints entries with inheritance markers. The SDDL form is a compact string representation. Expected output is a set of entries. Interpretation asks which trustee matches the token and whether a deny entry applies. Common errors include truncated output and access denied. Limitations include nested domain groups that are not expanded in the local descriptor.

### Observing process tokens

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-Process -Name LabSvc -IncludeUserName
Get-CimInstance Win32_Process | Select-Object ProcessId,ParentProcessId,CommandLine
```

These commands show process owners and command lines. A service process running as LocalSystem holds a broad token. A child process inherits a derived token. A tester records the parent-child chain. Expected output is a table. Interpretation uses the owner and parent to explain token origin.

### Safe lab demonstration

The lab has two fictional accounts at different integrity levels. The tester records `whoami /groups` for each and reads a lab file whose mandatory label is higher than the lower account. A write attempt from the lower account fails. The tester records both integrity values and the access control entry. No real data is read and no security product is disabled. The lab state is restored.

## 4. Practical implementation

### Lab preparation

Use a disposable Windows evaluation virtual machine. Create two fictional accounts. Set a lab file with a high mandatory label and a permissive discretionary entry. Snapshot the machine. Define which read-only checks are permitted and where markers may be written.

### Step-by-step workflow

1. Record identity with `whoami /all`.
2. Identify enabled groups and integrity level.
3. Read the target object's descriptor with `Get-Acl` and `icacls`.
4. Predict the access decision using the algorithm.
5. Confirm with a harmless lab operation.
6. Record the token fields, descriptor entries, and observed result.
7. Restore the snapshot.

### Expected output and interpretation

Expected output is a token table and a descriptor table. A correct prediction shows understanding of integrity precedence and deny entries. A wrong prediction identifies a missed field. Common errors include treating a deny-only SID as an enabled group and ignoring integrity.

## 5. Advanced practice

### Extended theory: token manipulation concepts

A process can open its own token and adjust privileges it holds. A disabled privilege may be enabled if policy permits. A process can create a new process with a different primary token if it holds the right. Impersonation lets a thread adopt a client token temporarily. These mechanisms are legitimate and widely used. A tester records which ones are available in the lab. [[Windows-Token-Privileges]] covers the privilege side. A report should describe the mechanism without using it against real systems.

### Extended workshop: three model cases

Case one: a medium integrity token has a deny entry for its group on a file. The read fails even though another group is allowed. Deny precedence explains it.

Case two: a high integrity token reads a low integrity object with a restrictive discretionary list. The discretionary list still denies access because integrity only adds a restriction, not a grant.

Case three: a service token captured before a group change lacks the new group SID. A new logon adds it. Token creation time explains the difference.

### Extended workshop: practice questions

1. Explain why an access token is compared with a security descriptor.
2. List three fields in an access token.
3. Explain the difference between a primary and an impersonation token.
4. Describe why integrity is checked before the discretionary list.
5. Explain why group changes require a new logon.
6. State what evidence explains a denied write despite an allow entry.

### Extended workshop: reporting checklist

Include the account and SID, enabled groups, deny-only groups, privileges with states, integrity level, object owner and access entries, integrity label, and the observed result. State which field was decisive. Use the model explanation to clarify a configuration finding, not as a separate finding.

## Extended reference: reading the model field by field

### Token fields in detail

The user SID identifies the account. Group SIDs represent direct and nested memberships captured at token creation. Enabled groups participate in allow decisions. Deny-only groups participate only in deny decisions. Privileges are system-wide rights with a state. The integrity level is a mandatory label. The logon session identifier links the token to an audit session. The owner SID identifies the default owner for new objects. A restricted token adds a second SID set that must also allow access. A tester reads each field with `whoami /all` where possible. Not all fields are exposed by that command, so a lab tool may be needed for deeper inspection.

### Descriptor fields in detail

The owner SID identifies who can change the descriptor, subject to policy. The discretionary access control list contains allow and deny entries. Each entry names a trustee and an access mask. Inheritance flags propagate entries to children. The system access control list controls auditing of successful and failed access. The SDDL form is a compact representation used in scripts and documentation. A tester reads both direct and inherited entries and records deny entries separately. A conclusion based only on allow entries is incomplete.

### Integrity precedence

Mandatory integrity control is evaluated before discretionary access. A subject at medium integrity cannot write to an object labeled high, even if the discretionary list grants write. A subject at high integrity can write to a lower object, subject to the discretionary list. A write that fails despite an allow entry is often explained by integrity. A tester records both labels in evidence. This is a common source of confusion when a configuration appears correct but behavior differs.

### Privilege interaction

Privileges can override some access checks for specific operations. Backup and restore privileges allow certain file operations without normal access control. Debug privilege allows opening processes. Take ownership privilege allows changing an object's owner. A privilege that is present but disabled does not override anything until enabled. A tester records the state exactly. [[Windows-Token-Privileges]] covers the practical analysis.

### Lab exercise sequence

1. Record the token of the lab account with `whoami /all`.
2. Read a lab file descriptor with `Get-Acl`.
3. Identify the matching group entries and any deny entry.
4. Record the integrity level of the token and the mandatory label of the object.
5. Predict the access result.
6. Perform a harmless read or write in the lab.
7. Record the observed result and explain any difference.
8. Restore the snapshot.

### Practice questions

1. Explain why deny-only SIDs cannot grant access.
2. Describe how inheritance affects a descriptor on a child object.
3. Explain why integrity is evaluated before discretionary access.
4. State why group changes require a new logon.
5. Explain how a privilege can override a normal access check.
6. State which field explains a denied write despite an allow entry.

### Reporting checklist

Include the token fields, descriptor entries with inheritance markers, integrity values, privilege states, and the observed access result. State which field was decisive. Use the model explanation to clarify a configuration finding, not as a separate finding. State that the lab was restored.

## Detection

Model knowledge improves detection. A rule that watches integrity level changes can catch unexpected elevation. A rule that watches token privileges enabled by a standard account can catch over-privilege. Baseline normal service tokens. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Reduce group membership and privileges. Keep integrity levels appropriate for applications. Use User Account Control and avoid bypassing it. Restrict impersonation rights. Use managed service accounts. Protect securable objects with strong descriptors. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

This note is mostly read-only. Remove any lab-only test files created for the demonstration. Restore the snapshot. Keep only approved evidence.

## Summary

Windows authorization compares a token with a security descriptor. The token carries SIDs, privileges, and integrity. The descriptor carries owner, allow entries, deny entries, and an auditing list. Integrity is checked before discretionary access. Read both sides with `whoami /all` and `Get-Acl` to explain access results.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for the Windows security token model. The routine works on Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are security identifier, integrity level, and icacls. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- security identifier: the starting fact that gives the rest of the analysis context.
- integrity level: the condition that makes a configuration meaningful rather than merely unusual.
- access check: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use whoami /all and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with Get-Acl and follow the path they name.
4. What does icacls add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A medium integrity token was denied a write to a high integrity object even though the discretionary list allowed it. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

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

- [Access tokens — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-26.
- [Security descriptors — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-descriptors) — Microsoft. Accessed 2026-11-26.
- [Mandatory integrity control — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-26.
- [Impersonation levels — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/impersonation-levels) — Microsoft. Accessed 2026-11-26.
- [Security identifiers — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/security-identifiers) — Microsoft. Accessed 2026-11-26.
- [whoami — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami) — Microsoft. Accessed 2026-11-26.
- [Get-Acl — PowerShell documentation](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) — Microsoft. Accessed 2026-11-26.
