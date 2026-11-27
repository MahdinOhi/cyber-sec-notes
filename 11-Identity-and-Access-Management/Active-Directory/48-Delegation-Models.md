---
title: Delegation Models
module: Identity and Access Management
category: Active Directory - Security
difficulty: Intermediate
tags:
  - active-directory
  - delegation
  - access-control
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-ADTS
---

# Delegation Models

> [!info]+ Key idea
>
> Delegation gives a user or group the right to perform specific directory tasks without granting broad administrative membership. Done well it supports least privilege; done poorly it creates hidden paths to domain compromise.

## Introduction

Active Directory is too large for a single administrator to manage every object. Delegation spreads routine tasks to the people who own the data. A help desk team may reset passwords for one OU. A server team may join computers to a specific container. A human resources team may update user attributes in its own OU.

The Delegation of Control Wizard and access control lists make this possible. The security goal is to grant exactly the rights needed, scoped to exactly the objects needed, and no more.

This note explains common models, the mechanisms behind them, and the risks. It builds on [[50-ACLs-and-DCSync-Rights]] and supports [[45-Tiered-Administration]].

> [!warning]+ Delegation is a privilege
>
> Any delegated right that can change security-relevant attributes is effectively privileged. Granting `Reset Password` on a privileged account is different from granting it on a student account. Always consider the objects in scope, not just the task name.

## Why Delegate

Delegation provides three benefits.

1. Least privilege: an administrator gets only the rights needed for a job.
2. Scalability: routine work happens close to the data without involving domain administrators.
3. Auditability: actions are attributable to the delegated account rather than to a shared administrator credential.

The risk is that delegated rights accumulate over time. A right granted for one project may remain after the project ends. Regular access reviews are essential.

## Mechanisms of Delegation

### Access Control Lists

Directory objects have security descriptors containing access control lists. An access control entry, abbreviated ACE, grants or denies a right to a trustee such as a user or group. Delegation is usually implemented by adding ACEs to an OU and allowing them to inherit to child objects.

See [[50-ACLs-and-DCSync-Rights]] for the structure of ACLs and [[49-AdminSDHolder-and-Security-Descriptors]] for the protection of privileged objects.

### Delegation of Control Wizard

The wizard provides a guided way to apply common delegated tasks to an OU. It selects a scope, chooses a task such as reset passwords or create and delete user objects, and applies the necessary ACEs to the OU.

In a lab, use the wizard once and then inspect the resulting ACL so you understand what was granted.

### Group-Based Delegation

Always delegate to groups, not individual users. Group membership becomes the single control point for granting and revoking the right. Use a naming scheme that identifies the scope and task, such as `LAB Helpdesk Password Reset`.

### Role Groups and Built-In Groups

Active Directory includes built-in groups such as Account Operators, Server Operators, and Print Operators. These groups carry broad rights and are rarely a good fit for fine-grained delegation in a modern design. Prefer custom groups with narrowly scoped ACEs.

> [!note]> Built-in groups vary by version
>
> Built-in group capabilities have changed across Windows Server versions. Check the rights of any built-in group in your lab before relying on it. Do not assume old documentation still applies.

## Common Delegation Models

### OU-Based Administrative Delegation

A common model delegates administrative tasks over an OU tree. A regional team manages users and computers in its region's OU but cannot touch other regions.

```mermaid
flowchart TD
    A["Domain"] --> B["Region A OU"]
    A --> C["Region B OU"]
    B --> D["Delegated group A can manage users here"]
    C --> E["Delegated group B can manage users here"]
    D --> F["No rights across OU boundary"]
    E --> F
```

The diagram shows how OU boundaries create delegation scopes. Each group can act inside its own OU but not across the boundary. Explain to a learner that inheritance carries the rights down each OU tree but not sideways.

### Help Desk Password Reset

A help desk group is granted `Reset Password` and possibly `Change Password` on user objects in a workstation OU. It is not granted rights to change group membership or modify privileged attributes. This is a narrow, low-risk model when applied only to ordinary user accounts.

### Join Domain and Manage Computers

A server team is granted the right to create and delete computer objects in a specific computers OU. This lets them join servers to the domain without granting domain-wide rights.

### Attribute-Specific Delegation

Some scenarios require changing only one attribute, such as a telephone number or a department field. An ACE can be scoped to a specific attribute through a property set or a specific GUID. This is finer than broad `Write` rights.

### Read-Only Delegation

Audit and reporting teams often need read access to directory data but no write rights. Grant `Read` and `List` on the relevant containers through a group. This is the safest delegation model.

## Kerberos Delegation

The word delegation also appears in Kerberos with a different meaning. Kerberos delegation allows a service to act on behalf of a user when connecting to another service. This is distinct from directory administrative delegation, but it is a major security topic.

### Unconstrained Delegation

A computer or service account marked as trusted for unconstrained delegation can receive a user's ticket-granting ticket and use it to authenticate elsewhere as that user. This is powerful and dangerous. If a host with unconstrained delegation is compromised, an attacker can capture delegated tickets for any user who authenticates to it.

### Constrained Delegation

Constrained delegation limits which services a host can impersonate a user to. It uses the `msDS-AllowedToDelegateTo` attribute to list target service principal names. This reduces risk but is still sensitive.

### Resource-Based Constrained Delegation

Resource-based constrained delegation, abbreviated RBCD, moves the configuration to the resource being accessed. The resource owner controls which principals may delegate to it. This model supports cross-domain scenarios more flexibly. It is also a known attack surface; see [[61-RBCD-and-ACL-Abuse]].

```mermaid
flowchart TD
    A["User authenticates to service A"] --> B{"Delegation type"}
    B -->|unconstrained| C["Service A gets user TGT and can impersonate widely"]
    B -->|constrained| D["Service A can impersonate only to listed SPNs"]
    B -->|resource based| E["Target resource controls who may delegate"]
```

The diagram distinguishes the three Kerberos delegation models. Explain to a learner that unconstrained delegation is the most dangerous and should be removed in favor of constrained or resource-based models.

### Protecting Against Delegation Abuse

1. Remove unconstrained delegation where it is not needed.
2. Add privileged accounts to Protected Users, which blocks delegation of their credentials. See [[46-Protected-Users]].
3. Disable protocol transition where not required.
4. Audit changes to `userAccountControl` flags that enable delegation.
5. Audit changes to `msDS-AllowedToDelegateTo` and `msDS-AllowedToActOnBehalfOfOtherIdentity`.

## Practical Lab Commands

### Viewing Delegation on an OU

```powershell
(Get-Acl 'AD:OU=Helpdesk Scope,DC=lab,DC=local').Access |
  Where-Object { $_.IdentityReference -like 'LAB*' } |
  Select-Object IdentityReference, ActiveDirectoryRights, InheritanceType
```

Purpose: inspect delegated rights on a lab OU. Prerequisites: the Active Directory module and read rights. Expected output: a table of trustees, rights, and inheritance. Look for groups with `GenericAll`, `WriteDacl`, or `ResetPassword`. Common error: an invalid distinguished name. Limitation: this shows explicit ACEs on the OU; inherited ACEs from parents also apply.

### Finding Accounts with Unconstrained Delegation

```powershell
Get-ADUser -Filter {TrustedForDelegation -eq $true} -Properties TrustedForDelegation |
  Select-Object Name, SamAccountName
Get-ADComputer -Filter {TrustedForDelegation -eq $true} -Properties TrustedForDelegation |
  Select-Object Name, DNSHostName
```

Purpose: list synthetic users and computers with unconstrained delegation in the lab. Prerequisites: domain read rights. Expected output: tables of objects. Each result should be justified by a documented requirement. If an account has this flag without a reason, investigate. Use only your lab domain.

### Finding Constrained Delegation Settings

```powershell
Get-ADComputer -Filter {msDS-AllowedToDelegateTo -ne $null} -Properties msDS-AllowedToDelegateTo |
  Select-Object Name, msDS-AllowedToDelegateTo
```

Purpose: list lab computers with constrained delegation targets. Prerequisites: domain read rights. Expected output: a table of computer names and service principal names. Review each target for legitimacy.

### Delegating Password Reset

```powershell
dsacls 'OU=Lab Users,DC=lab,DC=local' /G 'LAB\Helpdesk:CA;Reset Password'
```

Purpose: grant a lab help desk group the reset password right on a lab OU. Prerequisites: the `dsacls` tool and domain rights. Expected output: a confirmation message. Common error: an incorrect group name or distinguished name. Limitation: prefer the Delegation of Control Wizard for clarity when learning; command-line delegation is easy to get wrong. Verify with the ACL command above.

## Risk Analysis

### Hidden Privilege

Delegated rights can be more powerful than group membership. A user who can write the `member` attribute of Domain Administrators is effectively a domain administrator, even though they are not a member. Review delegated rights by effect, not by name.

### Inheritance Surprise

An ACE applied to a parent OU inherits to all child objects. A delegation intended for one team can reach accounts that team should not manage. Scope delegation to the smallest OU that contains the intended objects, and consider blocking inheritance where appropriate.

### Protected Objects

Members of protected groups have their ACLs reset by AdminSDHolder. Delegated rights granted to a protected account may be reverted. Do not rely on delegation to manage privileged accounts. See [[49-AdminSDHolder-and-Security-Descriptors]].

### Detection Sources

1. Directory service change events 5136 when ACEs are modified.
2. Changes to `userAccountControl` flags for delegation.
3. Changes to `msDS-AllowedToDelegateTo` and `msDS-AllowedToActOnBehalfOfOtherIdentity`.
4. Event 4732 and 4756 for group membership changes in delegated groups.
5. Kerberos service ticket events 4769 for unexpected impersonation patterns.

## Incident Response

If delegation abuse is suspected, inventory all delegated rights in the affected OU path, check for recently added ACEs, and review Kerberos delegation attributes on service accounts. Look for service ticket requests where the client address does not match the expected host. Remove the offending ACE or delegation flag, then rotate credentials for any account whose ticket may have been captured. Preserve directory change logs before making changes.

## Safe Lab Exercise

Build an isolated domain with a `Lab Users` OU and a synthetic help desk group. Use the Delegation of Control Wizard to grant password reset on the OU, then inspect the resulting ACE with `dsacls` or PowerShell. Confirm a help desk member can reset a synthetic user's password but cannot change group membership. Create a service account with constrained delegation to a lab service principal name and observe the `msDS-AllowedToDelegateTo` value. Create a computer with unconstrained delegation and observe the difference in ticket behavior using `klist`. Review directory change events for each modification. Use only synthetic identities and never connect the lab to a production network.

## Summary

Delegation grants specific directory tasks to groups without broad administrative membership. OU-based delegation, help desk password reset, and attribute-specific delegation are common models. Kerberos delegation is a separate concept with unconstrained, constrained, and resource-based forms. Unconstrained delegation is dangerous and should be removed. Delegated rights must be reviewed by their effective power, scoped to the smallest OU, and monitored through directory change events.

## Directory and Kerberos Delegation Compared

The word delegation is used for two different ideas. Directory delegation grants administrative rights over objects. Kerberos delegation lets a service act for a user. Confusing the two leads to design errors and missed findings in audits.

### Step-by-Step Detail

1. Directory delegation is implemented with ACEs on OUs and objects, usually granted to groups.

2. The Delegation of Control Wizard applies common task sets such as password reset or computer object creation.

3. Kerberos unconstrained delegation gives a service a forwardable ticket-granting ticket and is dangerous.

4. Constrained delegation limits targets with the msDS-AllowedToDelegateTo attribute.

5. Resource-based constrained delegation puts the decision on the target resource and is configurable by its owner.


### Practical Exercises in the Lab

#### Exercise 1

Use the Delegation of Control Wizard on a lab OU to grant password reset, then inspect the resulting ACE with dsacls.

#### Exercise 2

Find lab accounts with TrustedForDelegation set to true and decide whether each has a documented reason.

#### Exercise 3

Configure constrained delegation on a service account and view the msDS-AllowedToDelegateTo value, then compare with a resource-based configuration.

### Common Mistakes and Misconceptions

- Granting rights to individuals instead of groups, which makes review and revocation difficult.

- Assuming built-in groups have fixed capabilities across Windows versions.

- Leaving unconstrained delegation enabled on hosts that do not need it.

- Scoping delegation too broadly through an inherited parent OU ACE.

- Ignoring delegation settings when auditing privilege.


### Case Study with Synthetic Accounts

A synthetic help desk group is granted password reset on a parent OU. The ACE inherits to a child OU containing a privileged account. An attacker who compromises a help desk account resets the privileged account password. The review finds that the delegation scope was too broad.Remediation moves the privileged account to a protected OU and narrows the delegation scope.

### Large-Scale and Advanced Considerations

Adopt group-based delegation with a naming convention that describes scope and task. Review delegated rights by their effective power rather than their friendly task name. Remove stale groups. Include delegation attributes in privileged access reviews and monitor changes with directory service events. Prefer constrained or resource-based models over unconstrained delegation.

### Key Takeaways

Directory delegation grants object rights through ACEs. Kerberos delegation lets services impersonate users. Unconstrained delegation is dangerous. Delegate to groups, scope narrowly, and audit by effect.

## Worked Example: Narrow Delegation

Create a lab OU named Helpdesk Scope with a synthetic user and a help desk group. Use the Delegation of Control Wizard to grant password reset to the group on that OU. Inspect the resulting ACE with dsacls or PowerShell. Confirm that a help desk member can reset the synthetic user's password but cannot change group membership. Add a privileged account to a different OU and confirm the help desk cannot reset it. This exercise establishes a narrow, auditable delegation.

Next, test inheritance. Move the synthetic user into a child OU and confirm the delegation still applies through inheritance. Move a privileged account into the same child OU and observe that the delegation now reaches it. The fix is to keep privileged accounts in a separate OU outside the delegated scope. This is the most important design rule in directory delegation.

Now configure Kerberos delegation on a lab service account. Set constrained delegation to a lab service principal name and view the msDS-AllowedToDelegateTo attribute. Create a second configuration using resource-based constrained delegation and compare where the setting lives. Remove any unconstrained delegation flag you find and confirm the account still works for its intended purpose.

## Detailed Audit Procedure

Audit delegation in four passes. First, enumerate group membership in privileged groups including nesting. Second, enumerate delegated rights on OUs with a focus on GenericAll, WriteDacl, and ResetPassword. Third, enumerate Kerberos delegation attributes on users and computers. Fourth, review replication rights on the domain root. Combine the results into a single privilege map. A principal that appears in several passes deserves closer review because its effective power is greater than any single finding.

Monitor changes with directory service events. Event 5136 records attribute changes, including delegation attributes. Event 4732 and 4756 record group membership changes. Alert on any change to a delegation attribute on a privileged object, and correlate it with an approved change request. Treat delegation changes as privileged events.

## Incident Case: Hidden Effective Privilege

A synthetic user is not a member of any privileged group. An audit of group membership shows nothing unusual. A deeper review of OU ACLs finds that the user's group can modify the member attribute of a privileged group. The effective privilege is therefore high. The review expands to include ACL analysis as a standard step. The case demonstrates why an audit that checks only group membership is incomplete.

## Consolidating Delegation

To finish this topic, consolidate what has been covered into a reusable mental model for delegation models. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Directory delegation grants object rights through access control entries, usually to groups.

2. Kerberos delegation lets a service act for a user and comes in unconstrained, constrained, and resource-based forms.

3. Unconstrained delegation exposes a forwardable ticket-granting ticket and should be removed.

4. Resource-based constrained delegation places the decision on the target resource.

5. Delegated rights must be reviewed by their effective power rather than their task name.

6. Inheritance multiplies the scope of a delegation applied to a parent OU.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Use the wizard to grant password reset and inspect the resulting ACE.

2. Find accounts and computers with TrustedForDelegation set and justify each result.

3. Review msDS-AllowedToDelegateTo and msDS-AllowedToActOnBehalfOfOtherIdentity values.

4. Confirm a delegated user cannot reset a privileged account in a different OU.

5. Monitor event 5136 for changes to delegation attributes.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Identify the exact right and the container where it was granted.

2. Determine every object that inherits the right.

3. Remove stale group membership and narrow the scope where possible.

4. Rotate credentials for accounts whose passwords may have been reset.

5. Check Kerberos delegation attributes on related service accounts.


### The Transferable Lesson

Delegation is a power multiplier. Used well it supports least privilege and attribution. Used carelessly it creates privilege that no group membership review will find. Audit both the directory ACLs and the Kerberos attributes, because they address different halves of the problem.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Help Desk Delegation

Setup. A help desk group needs password reset on one OU. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Grant the right with the wizard, inspect the ACE, and test a user inside and outside the OU. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The right is narrow and auditable when scoped correctly. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Inheritance Surprise

Setup. A privileged account is moved into a child OU covered by the delegation. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Attempt a password reset with the help desk account. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Inheritance widened the scope; privileged accounts require a separate OU. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Unconstrained Flag

Setup. A lab computer is marked trusted for unconstrained delegation. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Find the flag with PowerShell and observe ticket behavior, then remove it. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The risk of a forwardable ticket-granting ticket becomes tangible. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Two Constrained Models

Setup. A service account uses constrained delegation and another uses resource-based delegation. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. View the attributes that store each configuration and compare where the decision lives. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The front-end versus resource-owned models are distinct and must be audited separately. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for delegation models, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Delegation of Control Wizard](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/delegate-administrative-permissions) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Kerberos Constrained Delegation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/kerberos-constrained-delegation) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Resource-Based Constrained Delegation](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/resource-based-constrained-delegation) — Microsoft. Accessed 2026-11-27.
- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [Microsoft: dsacls](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dsacls) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
