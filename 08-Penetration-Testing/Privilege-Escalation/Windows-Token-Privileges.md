---
title: Windows Token Privileges
aliases:
  - Windows Token Privileges PE
  - Access Token Privilege Analysis
tags:
  - penetration-testing
  - privilege-escalation
  - windows
type: concept
status: reviewed
category: Privilege Escalation Concepts
difficulty: intermediate
created: 2026-11-26
updated: 2026-11-26
---

# Windows Token Privileges

> [!info]+ Key idea
>
> An access token carries privileges that allow actions beyond ordinary file permissions. A token with a powerful enabled privilege can cross a boundary even when the account is not an administrator.

> [!warning]+ Authorization boundary
>
> Analyze token privileges only in an authorized lab. Do not use a privilege to access other users' data, disable security products, or affect systems outside the lab. Do not clear or alter logs.

> [!note]+ Validation label
>
> NOT_TESTED. Commands, privilege names, and output shapes are illustrative and were not executed on a live host.

Windows privileges are account rights that control sensitive operations. They are distinct from permissions on files and registry keys. A privilege may allow debugging another process, taking ownership of an object, loading a device driver, or shutting down the system. Some are granted to administrators, others to service accounts, and some to ordinary users by default. This note explains how privileges sit inside an access token, how to read them with `whoami /priv`, how integrity levels interact, and how to validate safely in a lab. [[Windows-Security-Token-Model]] gives the full token architecture. [[Windows-Services-PE]] covers service account selection.

## 1. Fundamentals

### Privileges versus permissions

A permission is a right on a specific object, such as read access to a file. A privilege is a system-wide right that is not tied to one object. For example, `SeDebugPrivilege` allows opening processes owned by other accounts. A user may have that privilege but still lack read permission on a specific file. Conversely, a user may have full file permission without any powerful privilege. Both are part of the authorization decision.

### Where privileges live

Privileges live in an access token. A token is created at logon or when a service starts. It contains the user security identifier, group security identifiers, privileges, an integrity level, and other attributes. Each privilege has a state: enabled, disabled, or enabled by default. A disabled privilege is present in the token but not active. A process may enable a privilege it holds if policy permits.

### Why privileges matter for escalation

A privilege can let a process perform an action that crosses a boundary. `SeDebugPrivilege` can open a privileged process. `SeTakeOwnershipPrivilege` can take ownership of an object and then change its access control list. `SeImpersonatePrivilege` allows a service to act as a client. `SeLoadDriverPrivilege` allows loading a driver, which runs in kernel mode. A standard account holding one of these is over-privileged even if it is not in the Administrators group.

### Integrity levels

Mandatory integrity control adds a label to tokens and objects. Common levels are Low, Medium, High, and System. A standard user token is usually Medium. An elevated administrator token is High. By default, a lower integrity process cannot write to a higher integrity object. The check happens before the discretionary access check. This is why a file may appear writable in an access control list but still reject a write.

### User Account Control filtering

User Account Control gives an administrator two tokens. The filtered token has most privileges disabled and medium integrity. The full token becomes available after elevation. A process running with the filtered token may still hold powerful privileges in a disabled state. An escalation path can involve enabling one of them rather than obtaining a new token. [[Windows-Security-Token-Model]] explains the split.

## 2. Core theory

### The token model in context

```mermaid
flowchart TD
  A["Logon or service start"] --> B["Access token created"]
  B --> C["User SID and group SIDs"]
  C --> D["Privileges assigned"]
  D --> E["Integrity level attached"]
  E --> F["UAC filtering decision"]
  F --> G["Full or filtered token"]
  G --> H["Security descriptor check"]
  H --> I["Allowed or denied access"]
```

At logon, the system builds a token from account and group policy. Privileges are assigned from user rights. An integrity level is attached. User Account Control may produce a filtered token for interactive administrators. When the process requests access, the token is compared with the object's security descriptor after the integrity check. A tester reads each stage with `whoami /all`, `whoami /priv`, and `whoami /groups`. The diagram shows why a token with the right groups but wrong integrity can still be denied.

### Primary and impersonation tokens

A primary token represents a process. An impersonation token lets a thread act as another identity. Services use impersonation to handle client requests. Impersonation levels include anonymous, identify, impersonate, and delegate. The delegate level allows the token to be used on other systems and is especially sensitive. A tester records whether a service can impersonate and at what level. [[Windows-Security-Token-Model]] covers the details.

### Privilege state and enabling

A privilege marked Enabled is active now. A privilege marked Disabled is present but inactive. A privilege enabled by default is active without a separate step. A process can enable a disabled privilege it holds. The state reported by `whoami /priv` is a fact about that process, not about the account in general. A new process may show a different state. Record the process context in evidence.

### Well-known dangerous privileges

- `SeDebugPrivilege`. Open and debug processes owned by another account.
- `SeImpersonatePrivilege` and `SeAssignPrimaryTokenPrivilege`. Impersonate clients or replace a process token.
- `SeTakeOwnershipPrivilege`. Take ownership of securable objects.
- `SeLoadDriverPrivilege`. Load device drivers.
- `SeBackupPrivilege` and `SeRestorePrivilege`. Read and write files regardless of access control lists in certain operations.
- `SeManageVolumePrivilege`. Perform volume management tasks.
- `SeShutdownPrivilege`. Shut down the system.

The presence of one of these on a standard account is a finding when the account does not need it. The effect must be demonstrated safely in the lab.

### Restricted tokens

A restricted token has fewer privileges or deny-only group SIDs. Restricted processes are used in sandboxes and browsers. A tester should not assume that a token seen in one process applies to all processes of that user. Child processes may receive a restricted or full variant depending on how they were started.

## 3. Technical internals

### Reading privileges

```powershell
# Illustrative commands. NOT_TESTED on a live host.
whoami /user
whoami /priv
whoami /groups
whoami /all
```

`whoami /priv` prints privilege names and states. `whoami /groups` prints group SIDs and the mandatory integrity level. `whoami /all` combines identity, groups, and privileges. Expected output is a table with a State column. Interpretation asks which privileges are enabled and whether those privileges are appropriate for the account. Common errors include a long output that wraps in a terminal and a command unavailable on very old builds. Limitations include cached token state after a group change.

### Reading token details with PowerShell

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-Process -Id $PID -IncludeUserName
[Security.Principal.WindowsIdentity]::GetCurrent().Name
[Security.Principal.WindowsPrincipal]::new([Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

These commands show the current process owner, the identity name, and whether the token has administrator role. Expected output is a name and a Boolean. Interpretation: a False result with an enabled powerful privilege is a strong signal of over-privilege. A True result with high integrity is expected for an elevated administrator. Limitations include the difference between role membership and actual privilege state.

### Inspecting another process token

```powershell
# Illustrative commands. NOT_TESTED on a live host.
Get-CimInstance Win32_Process | Select-Object ProcessId,Name,CommandLine
Get-Process -Name LabSvc -IncludeUserName
```

The CIM query shows command lines, and `Get-Process` shows owners. A service running as LocalSystem typically holds a broad privilege set. A tester records the process name and owner and, where the lab permits, the privilege state from a tool that reads that process token. Do not attempt to open a privileged process on a real system.

### Safe lab demonstration

The lab runs a service account with `SeDebugPrivilege` enabled. The tester records `whoami /priv` for that context and identifies that the account is not an administrator. With authorization, the tester uses a harmless operation that requires the privilege, such as reading a marker from a lab-only process created for the exercise. The marker proves the capability. No real process is opened and no data is read. The account configuration is restored afterward.

## 4. Practical implementation

### Lab preparation

Use a disposable Windows evaluation virtual machine. Create fictional accounts. Configure one lab service account with a powerful privilege and one standard account without it. Snapshot the machine. Define which operations are permitted and where markers may be written.

### Step-by-step workflow

1. Record identity with `whoami /all`.
2. Identify enabled privileges and integrity level.
3. Compare with the account's role and purpose.
4. List processes and their owners.
5. Identify services running under accounts with powerful privileges.
6. Form a hypothesis for any privilege that exceeds the account's needs.
7. Validate with a harmless lab operation.
8. Record privilege names, states, integrity level, and marker result.
9. Restore the snapshot.

### Expected output and interpretation

Expected output is a privilege table and a process table. A finding requires an enabled privilege, an account that should not hold it, and a demonstrated effect. A disabled privilege is a weaker finding because it is not active. A privilege that is normal for the account role is not a finding. The integrity level explains why some writes fail.

### Common errors

- Treating a disabled privilege as enabled.
- Ignoring integrity level.
- Assuming all privileges on an administrator token are abnormal.
- Comparing token state from different sessions.
- Attempting a real privileged operation outside the lab.

## 5. Advanced practice

### Extended theory: user rights assignment

Privileges are granted through user rights assignment in local or domain policy. A setting such as Debug Programs maps to `SeDebugPrivilege`. A tester reads the policy in the lab to find why an account holds a privilege. The root cause may be a group membership rather than a direct assignment. Remediation removes the account or group from the right. [[User-and-Group-Enumeration-PE]] covers group analysis.

### Extended workshop: three lab cases

Case one: a lab service account has `SeBackupPrivilege` enabled. The account's role is backup. The privilege is appropriate. No finding. The tester records the review.

Case two: a standard user has `SeTakeOwnershipPrivilege` enabled through a misconfigured user right. The tester takes ownership of a lab-only object and writes a marker. Root cause is the user right assignment. Remediation removes the assignment.

Case three: a medium integrity token holds `SeDebugPrivilege` disabled. The tester cannot use it without enabling it, and policy prevents enabling. Result is exposure without demonstrated effect. Report the privilege state honestly.

### Extended workshop: practice questions

1. Explain the difference between a privilege and a permission.
2. Identify an enabled privilege on the lab account and state whether it is appropriate.
3. Explain how integrity level affects a write attempt.
4. Describe the difference between a primary and an impersonation token.
5. Explain why a disabled privilege is a weaker finding.
6. State the evidence needed to confirm that a privilege crosses a boundary.

## Extended study guide

### Glossary of token terms

An access token is the kernel object that describes a process's identity and rights. A security identifier is the unique value for an account or group. A group SID is an entry representing membership. A privilege is a system-wide right held in the token. A privilege state is enabled, disabled, or enabled by default. An integrity level is a mandatory trust label. A primary token describes a process. An impersonation token lets a thread act as another identity. An impersonation level describes how fully the token may be used. A filtered token is the reduced token produced by User Account Control. A restricted token has fewer rights than the user's normal token. A user right is a policy setting that assigns a privilege. A trustee is the SID named in an access control entry.

### Questions and answers

1. Why is a privilege different from a file permission? A privilege is system-wide and not attached to one object. A permission applies to a specific object.

2. Why does the state column matter? Only enabled privileges are active. A disabled privilege may be raisable, but it is not currently usable.

3. What does integrity level add? Mandatory integrity control blocks lower integrity subjects from writing higher integrity objects before the discretionary check.

4. Why do administrators have two tokens? User Account Control provides a filtered token for ordinary work and a full token after elevation.

5. What is impersonation? A thread temporarily uses a token representing another identity, commonly used by services for client requests.

6. Why is the delegate impersonation level sensitive? It allows the token to be used on other systems, extending identity beyond one host.

7. How do user rights create privilege assignments? Policy settings map to privileges and apply to users or groups. A group membership can therefore grant a privilege indirectly.

8. Why should a tester record the process context? Token state can differ between processes of the same user because of filtering or restriction.

9. When is a privilege finding valid? When an enabled powerful privilege is held by an account that does not need it and the effect is demonstrated safely.

10. Why is central logging important? A host with elevated access can change local logs, so the only reliable record is stored elsewhere.

### Troubleshooting matrix

| Symptom | Likely cause | Safe response |
|---|---|---|
| Privilege shown disabled | Policy or filtering | Record state, do not assume usability |
| No administrator role but powerful privilege | User right assignment | Record and trace the policy source |
| Write blocked despite permission | Integrity level | Record the integrity values |
| Token differs by process | Filtering or restriction | Record each process separately |
| Command unavailable | Old build or edition | Use equivalent tool and note it |

### Cross-reference map

Token composition is detailed in [[Windows-Security-Token-Model]]. Service accounts are covered in [[Windows-Services-PE]]. Group membership is covered in [[User-and-Group-Enumeration-PE]]. Registry policy that grants rights is covered in [[Windows-Registry-Permissions]]. Detection of privilege use is covered in [[Privilege-Escalation-Detection]]. Domain-level rights are covered in [[Active-Directory-Privilege-Escalation-Concepts]]. Use the privilege name as the common key when following a finding across these notes.

### Reporting checklist

Include the account name and SID, the privilege names with states, the integrity level, the administrator role result, the process context, the policy source where known, the harmless demonstration result, and the restored state. State whether the privilege was enabled or disabled. State that no real data or process was accessed outside the lab.

## Additional notes on scope and evidence

A token finding must be tied to a specific process and time. Token state can differ between a newly started process and a long-running one. Record the process identifier and the command used to read the token. If the lab requires a new logon to refresh group membership, state that. Do not compare token output from different sessions as if it were one observation. Keep evidence of the original user rights assignment so the owner can restore it.

## Detection

Useful signals include a standard account enabling a powerful privilege, a process with an unusual privilege set, an integrity level change, and a service starting under an account with rights beyond its role. Windows security logs can record privilege use for audited events. Sysmon can show process creation with the account and integrity context. Central logging prevents local tampering. Baseline normal service and administrator behavior. [[Privilege-Escalation-Detection]] covers rule design.

## Hardening

Remove unnecessary user rights assignments. Keep users out of groups that grant powerful privileges. Run services under accounts with minimal rights. Prefer managed service accounts. Use User Account Control and avoid bypassing it. Apply integrity-based isolation where the application supports it. Review privilege assignments after software installation. Centralize security logs. [[Mitigation-and-Hardening-PE]] gives the wider checklist.

## Cleanup

Restore original user rights assignments and service accounts from the snapshot. Delete markers and lab processes. Confirm token state returns to the original. Keep only approved evidence. Report any unreverted change.

## Summary

Token privileges are system-wide rights stored in an access token. Read them with `whoami /priv` and combine with group and integrity information from `whoami /groups`. A powerful enabled privilege on an account that does not need it is a boundary failure. Validate with harmless lab operations and restore the machine.

## Extended laboratory workbook

### Purpose of this workbook

This section turns the guidance in this note into a repeatable study routine for Windows token privileges. The routine works on Windows and uses only the native commands described above. It assumes an authorized lab with a snapshot and fictional accounts. It adds no new technique. It shows how to organize observation so that a finding is reproducible. The three ideas to keep in mind are privilege state, integrity level, and Get-Process. Each appears in the worked observation below.

A student often reads a note and understands each section, then struggles when facing a real host. The difficulty is not the commands. It is deciding which facts matter. This workbook closes that gap by giving a fixed sequence. Record the identity first. Record the configuration second. Record the permissions third. Only then form a hypothesis. The order prevents the common mistake of finding an interesting value and assuming it is a path before checking who can reach it.

### Terms to revisit

- privilege state: the starting fact that gives the rest of the analysis context.
- integrity level: the condition that makes a configuration meaningful rather than merely unusual.
- user right: the property that decides whether a control still applies after a change.
- Baseline: the expected state of a host before any test action.
- Consumer: the privileged process that reads or executes an object.
- Trust chain: the sequence of inputs a privileged process consumes.
- Hypothesis: one sentence joining an identity, a writable input, and a consumer.
- Marker: a harmless file or value used to prove an effect.
- Snapshot: the restorable state of the lab machine.
- Evidence: the verified output that supports a conclusion.

### Questions and answers

1. What should be recorded before any other command? The identity and the environment. Use whoami /priv and note the exact output.
2. Why is a baseline useful? It separates normal configuration from a deviation that matters.
3. How do you identify the privileged consumer? Read process and configuration listings with whoami /groups and follow the path they name.
4. What does Get-Process add to the analysis? It shows metadata that a single listing cannot provide, such as structure or permissions.
5. When is a configuration interesting? When a less privileged identity can influence it and a privileged process consumes it.
6. Why write a hypothesis before testing? It forces the reason for the test to be explicit and prevents aimless action.
7. Why use a marker instead of a real payload? A marker proves the effect without exposing data or changing systems outside the lab.
8. What is a rejected candidate? An item that was considered and ruled out with a recorded reason.
9. Why restore the snapshot? It returns the lab to its known state and prevents later tests from inheriting earlier changes.
10. What belongs in evidence? The exact commands, the relevant output lines, timestamps, and the interpretation.

### Worked observation

In the lab, A standard lab account held SeTakeOwnershipPrivilege through a misconfigured user right, and a lab-only object proved the effect. The tester recorded the identity before the action, read the configuration that named the consumer, and checked who could write the relevant input. The hypothesis was written in one sentence before any change was made. The harmless marker was created only after the hypothesis was complete. The result was classified by the identity observed after the action rather than by the name of the command used. This sequence is the same on both platforms. It is the reason the note starts with observation and ends with cleanup.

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

- [Privileges — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/privileges) — Microsoft. Accessed 2026-11-26.
- [Access tokens — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/access-tokens) — Microsoft. Accessed 2026-11-26.
- [Mandatory integrity control — Windows documentation](https://learn.microsoft.com/en-us/windows/win32/secauthz/mandatory-integrity-control) — Microsoft. Accessed 2026-11-26.
- [whoami — Windows commands documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami) — Microsoft. Accessed 2026-11-26.
- [User rights assignment — Windows documentation](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/user-rights-assignment) — Microsoft. Accessed 2026-11-26.
- [Sysmon — Windows Sysinternals](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) — Microsoft. Accessed 2026-11-26.
- [CVE Program](https://www.cve.org/) — MITRE. Accessed 2026-11-26.
