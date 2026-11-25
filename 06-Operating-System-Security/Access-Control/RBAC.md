---
title: Role Based Access Control
aliases:
  - RBAC
  - Role Based Access Control
tags:
  - operating-system-security
  - access-control
  - models
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Role Based Access Control

> [!info]+ Key idea
>
> Role based access control assigns permissions to roles and assigns users to roles, instead of assigning permissions directly to users. This adds one indirection that makes large permission sets manageable and supports principles such as least privilege and separation of duties.

## Introduction and purpose

Directly assigning permissions to every user becomes unworkable as a system grows. A hospital with thousands of staff and hundreds of applications cannot record every user's rights individually. Role based access control (RBAC) solves this by introducing a role between the user and the permission. A nurse role carries the rights a nurse needs. When a person is hired as a nurse, they are assigned to that role and receive all its rights at once. When they leave, removing the role assignment removes the rights.

RBAC is the dominant model in enterprise systems. It is used in operating systems through groups and administrative roles, in databases through database roles, and in applications through role definitions. Its popularity comes from manageability: roles mirror job functions, so administrators and auditors can reason about them in familiar terms.

> [!note]+ Roles versus groups
>
> A group is a collection of users. A role is a collection of permissions. Many systems implement roles using groups, but the concepts differ. A group answers who belongs; a role answers what power is attached. See [[Linux-Users-and-Groups]].

## Depth level 1: fundamentals

### The three core relations

RBAC is built from three relations: user to role assignment, role to permission assignment, and role to role inheritance. A user may hold several roles. A role may hold many permissions. A senior role may inherit the permissions of a junior role. The result is a compact structure that can represent a large access-control matrix. See [[Access-Control-Matrix]].

### Why roles help

Roles reduce errors. When a person changes job, an administrator changes one role assignment instead of editing dozens of access control lists. When a permission must be added to all nurses, the administrator edits one role. Auditing is also easier: you can list the permissions of a role and decide whether they suit the job.

### Sessions and active roles

A user may hold several roles but use only some at any time. A session is a period of use during which a subset of roles is active. This supports least privilege: a user who is both a developer and an auditor can activate only the role needed for the current task. Operating systems approximate this with group sets and with tools that temporarily elevate rights. See [[Least-Privilege]].

## Depth level 2: technical internals

### RBAC components in a standard model

The NIST RBAC model defines several building blocks. Users are people or processes. Roles are named job functions. Permissions are approvals of operations on objects. Sessions map a user to a set of active roles. Role hierarchies let one role include another. Constraints, such as separation of duties, restrict combinations of roles. The model distinguishes core RBAC, hierarchical RBAC, and constrained RBAC.

### Operating system implementations

Linux does not have a formal RBAC engine, but groups and sudo approximate it. A group such as `admins` acts as a role, and sudo rules attach permissions to that group. Windows uses groups and built-in administrative roles such as Administrators and Backup Operators. A user added to a group receives the rights attached to that group through token membership. See [[Sudo-Architecture]] and [[User-Rights-Assignment]].

The indirection has an important consequence. A token is created at logon and records group membership at that moment. A role change takes effect in a new logon session, not necessarily in an existing one. This is a frequent source of confusion when testing role assignments. See [[Windows-Access-Tokens]].

### The decision flow

```mermaid
flowchart TD
    A["User authenticates"] --> B["Look up roles assigned to user"]
    B --> C["Select active roles for session"]
    C --> D["Collect permissions from active roles"]
    D --> E["Expand inherited roles"]
    E --> F["Check constraints such as separation of duties"]
    F --> G{"Requested permission present"}
    G -->|Yes| H["Allow operation"]
    G -->|No| I["Deny operation"]
```

The decision checks the active roles, not every role the user holds. This is what allows a user to work with reduced rights when a powerful role is not needed.

## Depth level 3: security analysis

### Role explosion

A common failure is role explosion. Administrators create a separate role for every small variation of a job until there are hundreds of roles that nobody understands. The cure is periodic role review, merging overlapping roles, and using attributes where variation is genuinely needed. See [[ABAC]].

### Over-privileged roles

A role that accumulates rights over time becomes dangerous. Everyone assigned to it receives the extra rights. This is role creep, a form of privilege creep. Review each permission against the job description and remove anything that cannot be justified. Test role changes in a lab because removing a needed permission can stop work.

### Static and dynamic separation of duties

Constraints can be static, meaning a user may never hold two conflicting roles, or dynamic, meaning the roles cannot be active in the same session. Static constraints are simpler; dynamic ones allow more flexibility. Both implement separation of duties. See [[Separation-of-Duties]].

### Detection

Audit role assignments and role permission changes. A new member of an administrative role is a high value event. Linux can watch group database files and sudoers files with audit rules. Windows records changes to group membership in the Security log. Review role membership periodically even when no alert has fired. See [[Access-Control-Auditing]].

## Depth level 4: practical implementation

Use a disposable Linux lab. The commands inspect and modify local groups, which act as simple roles.

### Linux role-like groups

```bash
# Create a lab group that acts as a role
sudo groupadd auditors

# Add a user to that group
sudo usermod -aG auditors alice

# Show the resulting group memberships
id alice

# Show the sudo rules that apply to the group
sudo grep -R 'auditors' /etc/sudoers.d/
```

- `groupadd auditors` creates a new group. It requires root rights.
- `usermod -aG auditors alice` appends alice to the supplementary group. The `-a` flag must be used with `-G`; without it, the command replaces alice's supplementary groups.
- `id alice` prints the user's current groups. A just-added group may not appear until alice starts a new session.
- `sudo grep -R 'auditors' /etc/sudoers.d/` searches sudo rule files for the group name. `-R` searches recursively.

Expected output for `id` is a list including `auditors` after a fresh login. A common error is using `usermod -G` without `-a`, which removes other group memberships. Always use `-aG` when adding.

### Windows role-like groups

```powershell
# Create a local group that acts as a role
New-LocalGroup -Name 'LabAuditors' -Description 'Read only audit role'

# Add a user to it
Add-LocalGroupMember -Group 'LabAuditors' -Member 'LabUser'

# List members of the group
Get-LocalGroupMember -Group 'LabAuditors'
```

- `New-LocalGroup` creates a group with a name and description. It requires elevation.
- `Add-LocalGroupMember` adds an account to the group.
- `Get-LocalGroupMember` lists the current members.

Expected output from the last command is a table with the member name and principal source. These commands change local group state, so use them only in your lab. A new logon is needed for the user's token to include the group. See [[Windows-Access-Tokens]].

## Depth level 5: advanced topics

### Hierarchical RBAC

A hierarchy lets a senior role inherit permissions from a junior one. A manager role might include all nurse permissions plus management rights. The benefit is compact definition; the risk is that inherited rights are easy to overlook during review. Tools should expand the hierarchy before showing the effective permission set.

### Constrained RBAC

Constraints add rules that the basic model lacks. Separation of duties is the most important. Others include cardinality constraints, which limit how many users may hold a role, and prerequisite constraints, which require a user to hold one role before another. These constraints are what make RBAC suitable for regulated environments.

### RBAC in cloud and applications

Cloud platforms define roles such as reader, contributor, and owner. Applications define roles such as admin, editor, and viewer. The pattern is identical: attach permissions to roles and assign roles to identities. A common mistake is to create a custom role by cloning a broad built-in role and adding one permission, which leaves excessive rights. Build narrow roles from first principles.

### Comparison with attribute based control

RBAC is easier to audit because the permission set of a role is explicit. ABAC is more flexible because it can consider context such as time and location. Many systems combine them: roles provide the base rights and attributes refine the decision. See [[ABAC]].

## Comparison of models

| Model | Indirection | Administrative ease | Expressiveness | Auditability |
|---|---|---|---|---|
| Direct permissions | None | Poor at scale | Low | Difficult |
| RBAC | Role | Good | Medium | Good |
| ABAC | Attributes and rules | Medium | High | Harder |
| MAC | Labels | Lower | Medium | Good with tools |

## Common mistakes and misconceptions

- Treating a group as identical to a role in every respect.
- Assigning a user to a powerful role for a short task and forgetting to remove it.
- Allowing role hierarchies to grow without documenting inherited rights.
- Assuming a role change affects an already running session.

## Summary

Role based access control attaches permissions to roles and assigns users to roles. It reduces administrative effort and supports least privilege and separation of duties. Linux approximates roles with groups and sudo rules; Windows uses groups and built-in roles. Watch for role explosion and over-privileged roles, and review role membership regularly.




## Applied practice

The best way to make the ideas in RBAC stick is to observe them in a disposable lab. Use a virtual machine with a snapshot you can restore, and never practise on a host you depend on. Record what you see before you change anything, because the first question in any investigation is what the configuration was at the time of the failure.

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

A role hierarchy can hide inherited rights from a reviewer.

This limitation does not make the mechanism useless. It defines the job it can do and the jobs that must be handled elsewhere. A secure design assumes each layer has a gap and places an independent control beside it. When you review a system, name the gap explicitly and identify the control that covers it. If no control covers it, record that as a finding rather than assuming some other layer will catch the problem.

The same habit helps during troubleshooting. A refusal may come from the layer you are inspecting or from an adjacent one. Check the adjacent controls before you widen a rule, because a broad rule applied to the wrong layer creates exposure without fixing the denial.

### Related notes

- [[ABAC]] covers a related part of the same decision and is worth reading next.
- [[Separation-of-Duties]] covers a related part of the same decision and is worth reading next.
- [[Least-Privilege]] covers a related part of the same decision and is worth reading next.
- [[Access-Control-Matrix]] covers a related part of the same decision and is worth reading next.

Read the related notes in sequence when you first meet this subject. On a second pass, use them as a checklist: each one asks a question that this note may not answer.

### Final checks

1. Can you state the subject side and the object side of the decision in your own words?
2. Can you name the layer that makes the final allow or deny decision?
3. Can you list one command that inspects the current configuration without changing it?
4. Can you describe one way the mechanism can be bypassed or misconfigured?
5. Can you name the log record that would prove a decision was made?

If any answer is uncertain, return to the internals section and work through the flow again before moving on.

## Scenario review

A role is a layer of indirection that makes a large permission set manageable.

Work through the following short cases. Each one asks you to apply the rules from this note rather than repeat a definition. Write your answer in one or two sentences, then check it against the relevant section.

### Case 1

A role accumulates permissions over years; describe the review.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 2

A user holds two conflicting roles; distinguish static and dynamic separation.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

### Case 3

Two roles would be easier to audit if merged; describe the tradeoff.

State the facts you would check, the rule that applies, and the outcome you expect. If you cannot name the rule, revisit the internals section before answering. Where the case involves a change, also describe how you would verify that the change took effect and which log record would prove it.

## References

- [NIST SP 800-192: RBAC](https://doi.org/10.6028/NIST.SP.800-192) — NIST. Accessed 2026-11-25.
- [sudoers(5) — Linux manual page](https://man7.org/linux/man-pages/man5/sudoers.5.html) — Linux man-pages project. Accessed 2026-11-25.
- [Microsoft Learn: Built-in groups](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-groups) — Microsoft. Accessed 2026-11-25.
- [NIST SP 800-53 Rev. 5](https://doi.org/10.6028/NIST.SP.800-53r5) — NIST. Accessed 2026-11-25.
- [[ABAC]] and [[Separation-of-Duties]].
