---
title: User Rights Assignment
aliases:
  - User Rights Assignment
  - Windows User Rights
tags:
  - operating-system-security
  - access-control
  - windows
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# User Rights Assignment

> [!info]+ Key idea
>
> User rights assignment is the Windows policy that decides which users and groups receive system-wide privileges and logon rights. It is the central place to control who can shut down a machine, log on interactively, or load drivers.

## Introduction and purpose

Windows separates two kinds of authority. Object permissions are set on each file or registry key. User rights are system-wide and are assigned through policy. User rights assignment controls actions such as logging on at the console, accessing the machine from the network, shutting down, taking ownership, loading drivers, and increasing quotas. See [[Windows-Privileges]].

These rights appear in the tokens of logged on users. A change to user rights assignment takes effect in new logon sessions, not in existing tokens. This mirrors the group membership behaviour. See [[Windows-Access-Tokens]].

> [!note+] Right versus permission
>
> A right is system-wide, such as the right to log on interactively. A permission applies to a specific object through its DACL. Both are called rights in some documentation, which causes confusion. This note uses right for the system-wide case.

## Depth level 1: fundamentals

### Categories of rights

Rights fall into two broad groups. Logon rights control how a user may access the system, such as interactively, over the network, or as a batch job or service. Privilege rights control actions, such as shutting down, backing up, debugging, and taking ownership. See [[Windows-Privileges]].

### Where they are configured

Local rights are configured in Local Security Policy under User Rights Assignment. Domain rights are usually configured through Group Policy and applied to many machines. The effective setting on a machine reflects policy precedence. See `06-Windows-Security/` in this vault for Group Policy details.

### Default assignments

Windows ships with sensible defaults. Administrators have powerful rights, standard users have a small set, and service accounts have specific rights such as log on as a service. Deviating from defaults should be deliberate and documented. Security baselines define recommended settings. See `12-Security-Standards-and-Frameworks/` in this vault.

## Depth level 2: technical internals

### From policy to token

When a user logs on, LSA reads the assigned rights and places the corresponding privileges in the new token. The privileges are usually disabled at first. A program enables a privilege when needed. If a right is removed from policy, existing tokens keep it until the user logs on again. See [[Windows-Access-Tokens]].

```mermaid
flowchart TD
    A["Administrator edits user rights policy"] --> B["Policy stored in local or domain policy"]
    B --> C["User logs on"]
    C --> LSA["LSA reads effective rights"]
    LSA --> D["Privileges placed in new token"]
    D --> E["Program enables a privilege when needed"]
```

The diagram shows why a rights change needs a new logon. The token is created from the policy at logon time.

### Logon rights and logon types

Logon rights determine which logon type a user may use. Deny logon through Terminal Services blocks remote interactive logon. Allow logon locally permits console use. Log on as a service allows a service to start under an account. These rights are checked during logon, before a token is built. See [[Identification-and-Authentication]].

### Security settings and SIDs

Rights are stored as lists of SIDs rather than names. Renaming an account preserves the right; deleting it leaves an orphaned SID. Group policy can populate the list with built in groups such as Administrators or Backup Operators. See [[Windows-SIDs]].

## Depth level 3: security analysis

### Excess rights

Granting SeDebugPrivilege or SeLoadDriverPrivilege to broad groups is a serious weakness. Excess logon rights let an account access machines it should not. Review assignments against the principle of least privilege and remove anything not tied to a documented task. See [[Least-Privilege]].

### Deny rights

Windows supports deny versions of some logon rights, such as Deny logon locally. A deny overrides an allow. Use them carefully because a mistaken deny can block legitimate administration, including emergency access. Document and test deny rights in a lab. See [[Default-Deny]].

### Stale assignments

Accounts that have been disabled or deleted may still appear in rights lists as SIDs. Old service accounts are a common example. Clean these during periodic review. Orphaned SIDs do not grant access to current accounts but complicate audits.

### Detection

Monitor changes to user rights assignment and alert on additions of powerful rights to non administrative groups. Review effective settings with policy tools. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a Windows evaluation virtual machine. Viewing settings is read-only; changing them needs elevation.

### Viewing effective user rights

```powershell
# Export security policy and show selected rights
secedit /export /cfg C:\Lab\policy.inf /areas SECURITYPOLICY | Out-Null
Select-String -Path C:\Lab\policy.inf -Pattern 'SeInteractiveLogonRight|SeNetworkLogonRight|SeDebugPrivilege|SeLoadDriverPrivilege'
```

- `secedit /export /cfg` writes security policy to a file. `/areas SECURITYPOLICY` selects the section. `Out-Null` hides status output.
- `Select-String` finds lines that define the named rights.

Expected output lists rights and assigned SIDs. Reading policy generally needs administrator rights. See [[Windows-Privileges]].

### Opening the policy editor

```powershell
# Open Local Security Policy for interactive review in the lab
secpol.msc
```

- `secpol.msc` opens the Local Security Policy console. Navigate to Local Policies, then User Rights Assignment.
- Expected result is a graphical list of rights and the accounts assigned to each. This is a manual inspection step; close the console when done.

Do not change settings on a production machine without a change record. Keep the lab snapshot current.

## Depth level 5: advanced topics

### Group Policy precedence

Domain policy overrides local policy. Multiple group policy objects apply in order, and later settings can override earlier ones. The effective setting is what LSA reads. Use policy modelling tools to see the result before deployment. See `06-Windows-Security/` in this vault.

### Rights and privilege escalation

Attackers look for accounts with SeBackupPrivilege or SeDebugPrivilege because these can lead to credential theft or process injection. They also look for accounts allowed to log on as a service, which can be used to run code with service rights. Review these assignments as part of privilege escalation defence. See [[Privilege-Escalation-AC]].

### Comparison with Linux

Linux has no direct equivalent of user rights assignment. Power is expressed through UID 0, capabilities, sudo rules, and PAM configuration. Each is configured in a different place, whereas Windows centralises system-wide rights in one policy view. See [[Sudo-Architecture]] and [[Linux-Capabilities]].

### Baselines and compliance

Security baselines from Microsoft and CIS define recommended user rights. Map your settings to a baseline and document exceptions. A deviation should have an owner and a justification. See `12-Security-Standards-and-Frameworks/` in this vault.

## Worked example: restricting shutdown rights

A server should only be shut down by a small operations group. The default policy gives shutdown rights to a broader set including Administrators. The administrator edits user rights assignment to remove the broad groups and add the operations group. They verify with `secedit /export` on the server and test that a standard user cannot shut down. They document the change and add it to the baseline. This is a straightforward rights hardening task. See [[Least-Privilege]].

## Working with rights in practice

Rights assignment changes should follow a change process. Record the right being changed, the accounts affected, the reason, the requester, and the approver. Apply the change in a test environment first and verify the effect with the policy export command. Then deploy through group policy so the setting is consistent and can be reported on later. Keep the previous value in the change record so the change can be reversed.

Troubleshooting a rights problem starts with determining which right matters. A user who cannot log on interactively may be denied by the logon right, by an expired account, or by a time restriction. A service that fails to start may lack the log on as a service right. A program that cannot load a driver may lack the load driver privilege. Identify the failing operation first, then look up the right that controls it. Changing rights at random is slow and often creates new exposure.

Rights and privileges appear in a token only at logon. After a change, the affected user or service must obtain a new token. For a service this usually means a restart. For an interactive user it means signing out and back in. For a scheduled task it may mean recreating the task. Document this requirement in the change procedure so that a correct policy change is not reported as ineffective.

## Rights in security baselines

Security baselines define recommended rights settings. A common recommendation is to remove shutdown rights from broad groups, limit debug and load driver rights to administrators, and deny network logon to built in accounts. Deviations should be rare and documented. Automatic compliance tools can compare effective settings with the baseline and report drift. See `12-Security-Standards-and-Frameworks/` in this vault.

Baseline work is also an opportunity to remove legacy assignments. Old service accounts and groups often retain rights from earlier deployments. Because rights are stored as SIDs, a deleted account may still appear. Clean these entries during review. An orphaned SID grants nothing to current accounts, but it hides the true state of the policy and confuses future audits.

## Interaction with other controls

User rights are one part of a decision. A user who holds a right may still be denied by an object DACL, by a mandatory integrity level, or by an account restriction. For example, the right to log on as a service allows an account to start a service, but the service still needs rights on its files and registry keys. The right to back up files allows reading through backup APIs, but a mandatory label can still block the operation. Keep these layers separate when troubleshooting. Changing a right to fix a problem that actually comes from a DACL widens access without solving anything. See [[Windows-Privileges]] and [[Windows-Mandatory-Integrity-Control]].

Rights also interact with UAC. An administrator may hold powerful rights in the full token but not in the filtered token used for daily work. A program that needs the right must be elevated. This is why a task works from an elevated command prompt and fails from a normal one. See [[UAC]].

## Auditing rights changes

Changes to user rights assignment are high value audit events. Enable policy change auditing and forward the records to a collector. Alert when a powerful right is added to a group that is not administrative, and when a logon right is granted to a broad group. Review the effective settings on a schedule rather than only after an incident. A drift report that shows a right changed outside a maintenance window deserves investigation. See [[Accounting-and-Auditing]].

Include service accounts and scheduled task accounts in periodic review. These accounts rarely appear in interactive checklists but often hold powerful rights. A service account with the log on as batch job right and access to a writable script directory is a common escalation path. Map each account to a documented owner before deciding whether its rights are justified. See [[Privilege-Escalation-AC]].

## Common mistakes and misconceptions

- Granting powerful privileges to broad groups for convenience.
- Assuming a rights change affects an existing logon session.
- Ignoring deny rights that can block emergency access.
- Leaving orphaned SIDs in rights lists.

## Summary

User rights assignment is the Windows policy controlling system-wide privileges and logon rights. LSA places assigned privileges into tokens at logon, so changes need a new session. Keep defaults where possible, remove excess rights, document exceptions, and monitor changes. Remember that rights operate alongside object DACLs and integrity levels, so a right alone does not grant access to a resource. Apply changes through a documented process, verify the effective setting after deployment, and require a new logon or service restart for the change to reach a token. Include service and scheduled task accounts in every review, because they hold powerful rights while appearing in few interactive checklists.



## Limits and cross references

### Where this mechanism falls short

Rights changes only reach tokens created after the change.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[Windows-Privileges]] covers a related part of the same decision and is worth reading next.
- [[UAC]] covers a related part of the same decision and is worth reading next.
- [[Windows-Access-Tokens]] covers a related part of the same decision and is worth reading next.
- [[Accounting-and-Auditing]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

System wide rights are set centrally and delivered to a token at logon.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A broad group gains a debug right; describe the review.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A rights change does not affect a session; explain why.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

An orphaned SID remains in a rights list; describe the cleanup.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [Microsoft Learn: User rights assignment](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/user-rights-assignment) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: secedit](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/secedit) — Microsoft. Accessed 2026-11-25.
- [Microsoft Learn: Privileges](https://learn.microsoft.com/en-us/windows/win32/secauthz/privileges) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5, AC-6](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[Windows-Privileges]] and [[UAC]].
