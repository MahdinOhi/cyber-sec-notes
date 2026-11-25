---
title: Windows Privileges
aliases:
  - Windows Privileges
  - Token Privileges
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Windows Privileges

> [!info]+ Key idea
>
> Windows privileges are system-wide rights held in an access token, such as shutting down the machine or loading a driver. They differ from object permissions and are usually disabled by default, so they must be enabled before use.

## Introduction and purpose

A DACL controls access to a specific object. Some actions are not about a particular object: backing up any file, shutting down the system, or loading a device driver. Windows represents these system-wide rights as privileges stored in the access token. See [[Windows-Access-Tokens]] and [[User-Rights-Assignment]].

Privileges are powerful and are granted sparingly. Most are disabled in a normal token even when present. A program must explicitly enable one before the operating system will honour it. This reduces accidental damage and makes privilege use visible in audits. See [[Least-Privilege]].

> [!note+] Privilege versus access right
>
> An access right applies to an object and is evaluated against a DACL. A privilege is system-wide and is evaluated against the token. A user can hold a privilege yet still be blocked by an object DACL. Both checks must pass.

## Depth level 1: fundamentals

### Common privileges

Examples include SeDebugPrivilege, which allows accessing other processes' memory; SeBackupPrivilege and SeRestorePrivilege, which allow reading and writing files regardless of DACL for backup purposes; SeLoadDriverPrivilege, which allows loading drivers; SeShutdownPrivilege, which allows shutting down; SeTakeOwnershipPrivilege, which allows taking ownership of objects; and SeSystemtimePrivilege, which allows changing the system clock. See the Microsoft reference for the full list.

### Enabled and disabled state

A token lists each privilege with a state of enabled or disabled. A disabled privilege cannot be used. A program calls a Windows API to enable one when needed. This is why `whoami /priv` often shows privileges as Disabled. See [[Windows-Access-Tokens]].

### Assignment

Privileges are assigned to users or groups through user rights assignment in local security policy or group policy. Adding a user to a group that has a privilege gives that user the privilege in new logon sessions. See [[User-Rights-Assignment]].

## Depth level 2: technical internals

### Where privileges are checked

Some operations check privileges directly instead of or in addition to object DACLs. For example, opening another process with full access may require SeDebugPrivilege. Loading a driver requires SeLoadDriverPrivilege. Backup applications use SeBackupPrivilege to read files they would otherwise be denied. The kernel checks the enabled privilege in the token. See [[Reference-Monitor]].

```mermaid
flowchart TD
    A["Program requests privileged action"] --> B["Kernel reads token privileges"]
    B --> C{"Required privilege present and enabled"}
    C -->|No| D["Deny operation"]
    C -->|Yes| E["Perform action"]
    E --> F["Generate audit event if configured"]
```

The enabled state is crucial. A privilege that is present but disabled does not satisfy the check.

### Enabling a privilege

A process calls `AdjustTokenPrivileges` with the privilege name or LUID and sets the enabled attribute. The call succeeds only if the privilege is present in the token. A process cannot add a privilege it does not hold. This is why a standard user cannot enable SeDebugPrivilege by calling the API.

### Interaction with integrity levels

Privileges do not override mandatory integrity control. A low integrity process cannot write to a high integrity object even with a privilege that would normally allow it. This layering limits the damage of a compromised low integrity process. See [[Windows-Mandatory-Integrity-Control]].

## Depth level 3: security analysis

### Dangerous privileges

SeDebugPrivilege is highly dangerous because it allows reading and writing other processes, including privileged ones. SeLoadDriverPrivilege can lead to kernel code execution. SeTakeOwnershipPrivilege and SeRestorePrivilege can bypass DACLs. Granting these to ordinary users is equivalent to giving them high power. Review assignments regularly.

### Backup privileges abuse

Attackers enable SeBackupPrivilege to copy protected files such as the SAM database or domain controller secrets. Defenders should remove unnecessary backup privileges from accounts and monitor their use. See [[Privilege-Escalation-AC]].

### Disabled by default as a control

Because privileges start disabled, a bug in a program cannot use them unless the program explicitly enables them. This is a meaningful defence. Auditing should alert when a privilege is enabled during normal operations. See [[Accounting-and-Auditing]].

### Detection

Windows can audit privilege use with specific audit subcategories. Sysmon and event logs show processes with unusual privileges. Alert on SeDebugPrivilege or SeLoadDriverPrivilege being enabled by unexpected processes. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. Inspecting privileges is read-only.

### Viewing privileges

```powershell
# List privileges and their state in the current token
whoami /priv

# Show privileged accounts via user rights assignment
whoami /groups | Select-String -Pattern 'Administrators|Integrity'
```

- `whoami /priv` prints privilege names with state such as Enabled or Disabled.
- `whoami /groups` lists groups including the integrity level. `Select-String` filters relevant lines.

Expected output is a table of privileges and states. On a standard shell most will be Disabled or absent. No elevation is needed. See [[Windows-Access-Tokens]].

### Querying user rights assignment

```powershell
# Show accounts assigned a given right using the local security policy tool
secedit /export /cfg C:\Lab\secpolicy.inf /areas SECURITYPOLICY | Out-Null
Select-String -Path C:\Lab\secpolicy.inf -Pattern 'SeDebugPrivilege|SeLoadDriverPrivilege|SeBackupPrivilege'
```

- `secedit /export` exports security policy to a file. `/cfg` names the output and `/areas SECURITYPOLICY` selects that section. `Out-Null` hides the status message.
- `Select-String` finds lines that define the named privileges.

Expected output shows assignment lines such as `SeDebugPrivilege = *S-1-5-32-544`, meaning the Administrators group. Reading policy needs administrator rights on many systems. Keep the exported file in the lab. See [[User-Rights-Assignment]].

## Depth level 5: advanced topics

### Privileges and service accounts

Services often hold privileges needed for their function. A service running with SeLoadDriverPrivilege is a high value target. Configure services with the minimum rights and a dedicated account. Group Managed Service Accounts reduce credential exposure. See [[User-Rights-Assignment]].

### Privileges and UAC

UAC affects privileges as well as groups. The filtered token may have powerful privileges disabled that the full token enables. Elevation therefore changes both group membership and privilege state. See [[UAC]].

### Comparison with Linux capabilities

| Aspect | Windows privileges | Linux capabilities |
|---|---|---|
| Location | Access token | Credentials structure |
| State | Enabled or disabled | Permitted, effective, inheritable sets |
| Scope | System wide actions | System wide actions |
| Default | Usually disabled | Limited by bounding set |
| Example | SeDebugPrivilege | CAP_SYS_PTRACE |

### Least privilege in practice

List the privileges each service and administrative account actually uses. Remove rights that are never used. Use separate accounts for backup, restore, and daily administration. This turns a broad account into a set of narrow tools. See [[Least-Privilege]].

## Worked example: removing an unnecessary privilege

An administrator finds that a group of users holds SeLoadDriverPrivilege because of an old setup script. No legitimate task needs it. They edit user rights assignment in group policy to remove the group, then confirm on a lab client with `whoami /priv` after a new logon that the privilege is absent. They verify that device installation still works through the approved mechanism. This is a routine least privilege improvement. See [[User-Rights-Assignment]].

## Privilege use in real operations

Understanding where privileges are required helps you avoid granting them too widely. Backing up files with the backup APIs uses SeBackupPrivilege to read objects that the DACL would deny. Restoring files uses SeRestorePrivilege to write them. Debugging another process uses SeDebugPrivilege to open it with broad access. Changing the system clock uses SeSystemtimePrivilege. Loading a kernel driver uses SeLoadDriverPrivilege. Each operation is checked independently, and a failed check does not affect unrelated operations.

This independence is why a narrow privilege is useful. An account with only SeBackupPrivilege can read protected files through backup APIs but cannot debug a process or load a driver. An attacker who compromises that account gets a limited capability rather than full administrative power. The same account still cannot read a file using ordinary APIs if the DACL denies it, because the privilege applies only when the backup path is used. See [[User-Rights-Assignment]].

## Reviewing privilege assignments

Start by listing accounts and groups with powerful privileges. Compare each with a job description. Remove any assignment that has no documented task behind it. Pay particular attention to service accounts and scheduled task accounts, because they are often overlooked and run continuously. A service with SeLoadDriverPrivilege is effectively a kernel code execution path if that service can be influenced.

Check the effective state after a change. A privilege that was removed from policy remains in tokens until the next logon. Use `whoami /priv` in a fresh session to confirm the absence. Review audit records for privilege use, not just assignment. A privilege that is assigned but never used is a candidate for removal; a privilege used unexpectedly is a candidate for investigation. See [[Accounting-and-Auditing]].

## Privileges and attack surface

Privileges expand what a compromised process can do, so the privilege list of a service is a direct measure of its potential impact. A service with no special privileges can still be harmful if it runs under an account with broad group membership, because group rights flow through the DACL. Evaluate both the privilege list and the group list. A dedicated service account with a small DACL and no privileges is a strong configuration; a built in administrative account is a weak one regardless of how few privileges appear.

Token manipulation attacks aim to add a privilege or a SID to a token. Windows requires high privilege to create or adjust tokens, so this is usually a post compromise step. Defences include preventing the initial compromise, running services with minimal rights, and monitoring for process creation with unexpected tokens. Protected processes and Credential Guard reduce the value of token theft from high value accounts. See [[Windows-Access-Tokens]] and [[Privilege-Escalation-AC]].

## Comparing with sudo and capabilities

Linux offers two rough equivalents. Capabilities are named privileges that live in process credentials and can be limited per service. Sudo rules let a user run a specific command with elevated rights after a policy check. Windows privileges are closer to capabilities in form: named, held in the token, and enabled when needed. UAC and run as administrator are closer to sudo in effect: a deliberate elevation for a task. The mapping is imperfect but useful when reading documentation. See [[Linux-Capabilities]] and [[Sudo-Architecture]].

## Common mistakes and misconceptions

- Assuming a privilege in the token is active. Check the enabled state.
- Granting backup privileges to general administrative accounts.
- Believing a privilege overrides object DACLs and integrity levels. It does not always.
- Ignoring privileges held by services and scheduled tasks.

## Summary

Windows privileges are system-wide rights in the access token, usually disabled until a program enables them. They control actions such as loading drivers and debugging processes. Review assignments, remove unnecessary rights, monitor enabling of dangerous privileges, and remember that DACLs and integrity levels still apply. Evaluate the group list as well as the privilege list, because group rights travel through DACLs and can be as powerful as any named privilege. A dedicated service account with a small DACL and no privileges is a strong baseline; an administrative account is weak no matter how few privileges appear. Treat token manipulation as a post compromise step and reduce the value of stolen tokens with protected processes and Credential Guard.




## Applied practice

The best way to make the ideas in Windows Privileges stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

Start with a read only pass. Run the inspection commands from the practical section and save their output. Compare the output with the explanation in the internals section. If a field or a column does not match what the text described, find out why before continuing. A difference is often a distribution choice or a policy setting, and understanding it prevents a wrong conclusion later.

Next make one small change and observe the effect. Change one setting, run the same inspection command again, and describe the difference in a sentence. Then attempt an operation that should still succeed and one that should now fail. Testing both outcomes is important: a configuration change that fixes a denial while silently granting too much is worse than the original problem. Write down the expected result before you run the test so that you cannot reinterpret an unexpected outcome afterwards.

Finally check the audit trail. A security control that cannot explain its decisions is hard to trust. Find the log record for the change and for the allowed and denied operations. Confirm that the record contains the subject, the object, and the outcome. If it does not, note the gap and decide whether a rule needs to be added. This closes the loop between configuration, enforcement, and accountability.

When you finish, restore the snapshot and run the inspection commands one more time. The environment should match the starting state. If it does not, the difference is a reminder that a lab change can persist in ways that are not obvious. Keeping the lab reproducible is what allows you to repeat an experiment when an answer is uncertain.

### Questions to answer after the lab

1. Which value changed, and which command showed the change?
2. What operation was still allowed after the change, and why?
3. What operation was denied, and which layer produced the denial?
4. Which log entry recorded the event, and did it include the subject identity?
5. What would you check first if the same symptom appeared on a different host?

Answering these in writing turns a hands on exercise into knowledge you can reuse. A short lab notebook with one page per topic is enough. Review it before an exam or a real incident, because the commands and the reasoning fade faster than the general idea.

## Limits and cross references

### Where this mechanism falls short

A privilege in the token is unusable until it is explicitly enabled.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[User-Rights-Assignment]] covers a related part of the same decision and is worth reading next.
- [[Windows-Access-Tokens]] covers a related part of the same decision and is worth reading next.
- [[UAC]] covers a related part of the same decision and is worth reading next.
- [[Privilege-Escalation-AC]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

A privilege is a system wide right that is usually disabled until a program enables it.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

An account has a privilege shown as disabled; explain the state.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A service holds SeDebugPrivilege; describe the risk.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

A privilege appears in policy but not in a running token; explain why.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: Privileges](https://learn.microsoft.com/en-us/windows/win32/secauthz/privileges) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Privilege constants](https://learn.microsoft.com/en-us/windows/win32/secauthz/privilege-constants) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: whoami](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/whoami) — Microsoft. Accessed 2026-11-25.
- [MITRE ATT&CK: Privilege Escalation](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-25.
- [[User-Rights-Assignment]] and [[Windows-Access-Tokens]].
