---
title: GPO Inheritance and Filtering
module: Identity and Access Management
category: Active Directory - NTLM and GPO
difficulty: Intermediate
tags:
  - active-directory
  - group-policy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-GPOL
---

# GPO Inheritance and Filtering

> [!info]+ Key idea
>
> Inheritance flows GPO settings from parent containers to child objects, while filtering decides exactly which objects receive each GPO. Blocking inheritance, enforced links, security filtering, and WMI filtering together control policy scope.

## Introduction

A GPO linked to a container applies to that container and, by default, to all child containers. This behavior is inheritance. It means a single domain-level GPO can affect thousands of objects without being linked anywhere else.

Inheritance is useful but sometimes too broad. An administrator may want a GPO to apply to only one security group or only to 64-bit servers. Filtering provides that precision. Security filtering uses permissions, and WMI filtering uses a query about the target machine.

This note explains the tools that shape scope. It builds on [[40-GPO-Processing]], which defines the order in which GPOs are processed. Loopback processing is covered in [[42-Loopback-Processing-and-Precedence]] and diagnostics in [[43-Group-Policy-Troubleshooting]].

> [!important]+ Scope has two layers
>
> First decide which containers a GPO is linked to. Then decide which objects inside those containers actually receive it. The first layer is inheritance; the second is filtering.

## Inheritance Basics

When a GPO is linked to a domain, every user and computer in the domain inherits it. When linked to an OU, every object in that OU and its child OUs inherits it. The client discovers these GPOs during the identification stage of processing.

Inheritance is transitive through the OU tree. A GPO linked to a parent OU reaches a computer three levels down unless something blocks it. This is why a small number of well-placed GPOs can cover an entire organization.

The advantage is simplicity. The risk is unintended reach. A test GPO linked at domain level can affect production machines if the scope is not checked carefully. Always use a lab OU for experiments.

## Blocking Inheritance

An OU can be configured to block inheritance. This stops GPOs from parent containers from reaching that OU and its children. In the Group Policy Management Console, the option is named `Block Inheritance`.

> [!warning]+ Block inheritance is not a security boundary
>
> Blocking inheritance can be overridden by an enforced GPO from a parent. It also does not hide already-applied settings that were written directly to the registry. Use it as a convenience, not as a security control.

When block inheritance is set, GPOs linked directly to the OU still apply. Only inherited GPOs are blocked. This often surprises learners who expect all policy to stop.

## Enforced GPO Links

A GPO link can be marked as Enforced. Enforcement has two effects.

1. The GPO cannot be blocked by inheritance blocking on a child OU.
2. The GPO is applied late in the processing order, so its values take precedence over GPOs from child OUs.

Enforcement is the counterweight to block inheritance. If a child OU blocks inheritance and a parent GPO is enforced, the enforced GPO still applies. This interaction is a frequent source of confusion and is a good topic for a lab exercise.

```mermaid
flowchart TD
    A["Parent domain GPO"] --> B{"Link enforced?"}
    B -->|yes| C["Applies despite child block"]
    B -->|no| D{"Child OU blocks inheritance?"}
    D -->|yes| E["GPO blocked"]
    D -->|no| F["GPO inherited normally"]
    C --> G["Applied late so value wins"]
```

The diagram shows the decision path. Start at the parent GPO. If the link is enforced, the child block does not stop it, and because enforced links are processed late, its value wins over child GPOs. If not enforced, the child block decides.

## Security Filtering

Every GPO has an access control list. For a GPO to apply to a user or computer, that object needs two permissions on the GPO.

- Read: the object can read the GPO settings.
- Apply group policy: the object is allowed to process the GPO.

By default, `Authenticated Users` has both permissions, which is why a new GPO applies to everyone in scope. Security filtering narrows this by removing or changing these permissions.

A common pattern is to remove `Authenticated Users` from a GPO and grant `Read` and `Apply group policy` to a single security group. Then only members of that group receive the GPO, even if they are in the linked OU. This is useful for piloting a change with a small group.

> [!note]+ Read alone is not enough
>
> If an object has `Read` but not `Apply group policy`, the GPO does not apply. If it has neither, the GPO is not even visible in some reports. Both permissions are required for application.

### Security Filtering and Loopback

For user configuration settings, the permissions are evaluated against the user. For computer configuration settings, they are evaluated against the computer. In loopback processing, this changes; see the next note.

### Practical Security Filtering Commands

```powershell
Set-GPPermissions -Name 'LAB - Pilot Settings' -TargetName 'LAB Pilots' -TargetType Group -PermissionLevel GpoApply
Set-GPPermissions -Name 'LAB - Pilot Settings' -TargetName 'Authenticated Users' -TargetType Group -PermissionLevel None
```

Purpose: restrict a lab GPO to a pilot group. Prerequisites: a lab GPO named `LAB - Pilot Settings` and a lab group named `LAB Pilots`. The first command grants the group `Apply group policy` rights, which include `Read`. The second removes all permissions from `Authenticated Users`. Expected result: only pilot group members process the GPO. Common error: removing permissions before granting them can leave the GPO unapplied to everyone, so grant first. Limitation: if the computer needs the GPO for computer settings, the computer account also needs permission.

### Viewing Permissions

```powershell
Get-GPPermissions -Name 'LAB - Pilot Settings' -All
```

Purpose: display the security filtering of a GPO. Prerequisites: rights to read the GPO. Expected output: a list of trustees and their permission levels. Use this to confirm the pilot group has `GpoApply` and `Authenticated Users` does not.

## WMI Filtering

WMI filtering uses a Windows Management Instrumentation query to decide whether a GPO applies to a computer. The query runs against the computer, not the user. If the query returns a result, the GPO applies; otherwise it does not.

WMI filters are useful for hardware or operating system differences. Examples include applying a setting only to servers, only to a specific Windows version, or only to machines with a certain amount of memory.

```text
SELECT * FROM Win32_OperatingSystem WHERE ProductType = "Server"
```

Purpose of the example: match server operating systems. `ProductType` is `Server` for servers and `Workstation` for clients. A WMI filter with this query applies the GPO only to servers. Expected behavior: client machines skip the GPO. Error handling: a malformed query causes the filter to fail and the GPO may not apply; test the query locally before attaching it.

> [!note]+ WMI filtering is computer-side
>
> WMI filters evaluate the computer. You cannot use them to target a user by name or group. Use security filtering for user targeting and WMI filtering for machine attributes.

### WMI Filter Performance

Each WMI filter adds a query during processing. Complex queries on many GPOs slow down logon. Prefer simple queries, use them sparingly, and test in a lab. When possible, use OU structure and security filtering instead, because they are faster and easier to understand.

## Item-Level Targeting

Group Policy Preferences support item-level targeting. This is different from GPO-level WMI filtering. Item-level targeting applies to individual preference items inside a GPO and can test conditions such as security group membership, operating system, IP address, or the presence of a file.

The practical difference is granularity. WMI filtering applies to the entire GPO. Item-level targeting applies to one preference item. A single GPO can therefore contain several preference items that target different machines.

Because item-level targeting is evaluated at the client, it is flexible but also harder to audit. Keep the conditions simple and document them.

## Interaction of Inheritance, Filtering, and Enforced

The effective scope of a GPO is the result of several checks in sequence.

1. Is the GPO linked to a container in the object's site, domain, or OU path? Inheritance and blocking decide this.
2. Is the link enforced? If yes, child blocking does not stop it.
3. Does the object have `Read` and `Apply group policy`? Security filtering decides this.
4. If a WMI filter exists, does the query match? WMI filtering decides this.
5. In processing order, does another GPO later set the same value? Order decides the winner.

```mermaid
flowchart TD
    A["Candidate GPO"] --> B{"Linked in object path?"}
    B -->|no| X["Not applied"]
    B -->|yes| C{"Enforced or not blocked?"}
    C -->|no| X
    C -->|yes| D{"Has Read and Apply?"}
    D -->|no| X
    D -->|yes| E{"WMI filter matches?"}
    E -->|no| X
    E -->|yes| F["Applied with order precedence"]
```

The diagram summarizes the decision chain. Explain to a learner that a GPO can disappear at any stage, and `gpresult` is the tool that reveals which stage removed it.

## Security Analysis

### Why Scope Control Matters

A GPO that configures security settings has a blast radius equal to its scope. A mistake in inheritance or filtering can apply a weakening setting to the whole domain. Conversely, a narrowly scoped GPO can be used to pilot a hardening change safely.

### Attack Surface

An attacker who can change security filtering or link a GPO to a broad container can expand the reach of a malicious setting. Adding a group to a GPO's security filter is less visible than editing the GPO settings themselves, so it is a useful persistence technique for an attacker with sufficient rights.

### Defensive Controls

1. Keep GPO links at the narrowest container that achieves the goal.
2. Document every use of block inheritance and enforcement.
3. Review GPO permissions quarterly and remove stale groups.
4. Use modeled results in the Group Policy Management Console before changing scope.
5. Audit changes to GPO links, permissions, and WMI filters.
6. Keep a lab OU that mirrors production structure for testing scope changes.

## Safe Lab Exercise

In an isolated domain with synthetic accounts, create a parent OU and a child OU. Link a GPO to the parent that sets a harmless lab-only registry value. Place a synthetic computer in the child OU and confirm the GPO applies through inheritance. Enable `Block Inheritance` on the child OU and confirm the value is removed after refresh. Mark the parent GPO link as Enforced and confirm the value returns despite the block. Next, remove `Authenticated Users` from the security filter of a second GPO and add a pilot group containing one synthetic user. Confirm only that user processes the GPO. Finally, attach a WMI filter that matches only server operating systems and confirm it excludes a client machine. Generate `gpresult /h` reports at each stage and compare them.

## Summary

Inheritance carries GPO settings from parent containers to child objects. Blocking inheritance stops that flow, but an enforced link overrides the block and is processed late so its values win. Security filtering uses `Read` and `Apply group policy` permissions to target specific groups. WMI filtering uses a computer-side query to target machine attributes. Item-level targeting narrows individual preference items. Effective scope is the result of all these checks plus processing order.

## Scope Control in Detail

Scope is decided by a chain of checks. A GPO must be linked in the object's path, survive inheritance blocking or enforcement, pass permission checks, and satisfy any WMI filter. Each check is independent and each can be verified in the lab.

### Step-by-Step Detail

1. Link check: the object must be inside the site, domain, or OU to which the GPO is linked.

2. Block check: a child OU can block inherited GPOs, but an enforced parent GPO still applies.

3. Permission check: the target object needs both Read and Apply group policy on the GPO.

4. WMI check: if a filter is attached, the query must return a result on the computer.

5. Order check: even an applied GPO can lose a conflicting value to a later GPO.


### Practical Exercises in the Lab

#### Exercise 1

Create a parent and child OU, link a GPO to the parent, and confirm inheritance. Enable block inheritance on the child and confirm the GPO disappears. Enforce the parent link and confirm it returns.

#### Exercise 2

Remove Authenticated Users from a GPO's security filter, add a pilot group, and confirm only pilot members process the GPO. Grant before removing so control is not lost.

#### Exercise 3

Attach a WMI filter that matches only server operating systems and confirm it excludes a lab client. Run the query locally to confirm the match result.

### Common Mistakes and Misconceptions

- Block inheritance stops all GPOs. It stops only inherited GPOs, not those linked directly to the OU.

- Enforcement is only about blocking. It also moves a GPO later in processing order.

- Read permission alone is enough to apply a GPO. Apply group policy is also required.

- WMI filters target users. They evaluate the computer.

- Item-level targeting is the same as a WMI filter. One targets individual preference items, the other an entire GPO.


### Case Study with Synthetic Accounts

A synthetic pilot group is used to test a setting. An administrator removes Authenticated Users from the security filter but forgets to grant Apply group policy to the pilot group. The GPO appears linked but applies to nobody. The report shows it as denied. The fix is to grant the permission before removing the broad group, and to verify with Get-GPPermissions.

### Large-Scale and Advanced Considerations

Document every block and enforcement decision with a reason and an owner. Avoid broad WMI filters that slow processing. Prefer OU structure and security filtering where possible. Review GPO permissions quarterly and remove stale groups. Use modeling to predict scope changes before applying them. In a large forest, keep a registry of approved exceptions.

### Key Takeaways

Scope is a chain: link, block, enforcement, permissions, WMI, and order. Block and enforcement interact. Security filtering needs two permissions. WMI filtering is computer-side. Verify each check with gpresult and permission queries.

## Worked Example: Building a Pilot Scope

Suppose a lab wants to pilot a setting for one group without affecting the rest of the OU. Start by creating a security group named for the pilot. Create a GPO and grant the group Read and Apply group policy. Remove Authenticated Users only after the grant succeeds. Link the GPO to the OU that contains the pilot user objects. Generate reports for a pilot user and a non-pilot user. The pilot report should list the GPO; the other should show it as denied.

Next, add a WMI filter that matches only server operating systems. Run the query locally on both a lab server and a lab client. Confirm it returns a result only on the server. Attach the filter and verify that the client skips the GPO. Remember that the WMI check evaluates the computer, not the user, so a user-targeted GPO with a server-only filter will apply on servers only.

Now introduce a child OU with Block Inheritance enabled. Link a separate GPO to the parent. Confirm that the child does not receive the parent GPO. Mark the parent link Enforced and confirm the child receives it again. This combination of block and enforce is the most common source of confusion in scope design. Draw the resulting order in notes and keep it as a reference.

## Detailed Verification Checklist

Verify scope with a fixed sequence. First confirm the object's distinguished name and the GPO link target. Second, read the GPO permissions and check both required rights. Third, run any WMI filter locally. Fourth, inspect block inheritance and enforcement on every OU in the path. Fifth, generate gpresult and confirm the applied list. Sixth, read the setting on the client. If a GPO is missing from the report, the cause is in the first four checks. If it is present but the value is wrong, the cause is processing order.

Document each GPO with a short scope statement: which containers it is linked to, which group can apply it, and whether any filter or enforcement applies. This documentation pays off when a change is needed months later. Use a naming convention that encodes scope, such as a prefix for the domain and a suffix for the target group.

## Incident Case: Overwritten Delegation

A synthetic help desk group is granted password reset on a parent OU. The ACE inherits to a child OU that holds a privileged account. An attacker who compromises a help desk account resets the privileged account password. Review shows that the delegation was technically correct for the intended task but scoped too broadly. Remediation moves privileged accounts to a separate OU not covered by the delegation, and reduces the delegation scope. The case illustrates that inheritance is a scope multiplier and must be considered in every delegation decision.

## Consolidating Scope Control

To finish this topic, consolidate what has been covered into a reusable mental model for Group Policy scope control. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Inheritance carries GPOs from parent containers to all objects beneath them.

2. Blocking inheritance stops inherited GPOs but not GPOs linked directly to the child container.

3. An enforced parent GPO ignores a child block and is processed late.

4. Security filtering requires both Read and Apply group policy on the GPO.

5. WMI filtering evaluates the computer and excludes machines whose query result is empty.

6. Item-level targeting narrows individual preference items rather than an entire GPO.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Compare the applied GPO list on a child object before and after enabling block inheritance.

2. Grant Apply group policy to a pilot group and confirm a non-member is denied.

3. Run a WMI query locally on a server and a client to confirm where it matches.

4. Review a GPO ACL with Get-GPPermissions and verify both required rights.

5. Generate gpresult and confirm the reported denial reason matches the filtering mistake you created.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Identify which of the scope checks failed: link, block, enforcement, permission, or filter.

2. Restore permissions before changing links, because removing rights first can lock out your own account.

3. Clarify the intended scope in writing before making the change.

4. Refresh clients and confirm the applied list matches the intended scope.

5. Review inherited rights from parent OUs, which are easy to overlook.


### The Transferable Lesson

Scope is a chain of independent checks. A GPO must pass every link, permission, and filter before it can influence a setting. Security reviews of Group Policy should follow the same chain, because an attacker can widen scope by changing a permission or filter without editing any setting.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: The Pilot That Reached Everyone

Setup. A GPO is created for a pilot group and linked to a lab OU. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Grant Apply group policy to the pilot group before removing Authenticated Users, then generate reports for a pilot and a non-pilot user. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The pilot report lists the GPO and the other shows it denied. Reversing the order of the two permission changes shows why grant-first matters. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: The Parent GPO That Would Not Stop

Setup. A parent GPO is inherited by a child OU that then blocks inheritance. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Enable block inheritance, observe the GPO disappear, then mark the parent link enforced and observe it return. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Blocking and enforcement interact in a fixed way; the enforced link is applied late and cannot be blocked. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: The Filter That Excluded Servers

Setup. A WMI filter is attached to a GPO to target servers only. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Run the filter query locally on a lab server and client, then apply policy and compare reports. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The client skips the GPO because WMI filters evaluate the computer, not the user. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: The Hidden Overwrite

Setup. Two GPOs configure the same lab value in opposite directions. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Change link precedence and read the final value after each refresh. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The value follows precedence, confirming that scope plus order decides the effective setting. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for GPO scope control, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [MS-GPOL: Group Policy: Core Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gpol/) — Microsoft. Accessed 2026-11-27.
- [Group Policy Filtering](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/group-policy-filtering) — Microsoft Learn. Accessed 2026-11-27.
- [WMI Filtering in Group Policy](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wmi-filters) — Microsoft. Accessed 2026-11-27.
- [Group Policy Security Filtering](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/policy/group-policy-security-filtering) — Microsoft. Accessed 2026-11-27.
- [Item-Level Targeting](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/policy/item-level-targeting) — Microsoft. Accessed 2026-11-27.
- [Group Policy Modeling and Planning](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpmc) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
