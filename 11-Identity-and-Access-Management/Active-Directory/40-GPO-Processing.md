---
title: GPO Processing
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

# GPO Processing

> [!info]+ Key idea
>
> GPO processing is the ordered evaluation of every applicable Group Policy Object at startup and logon. The order determines which setting wins when two GPOs configure the same value.

## Introduction

When a Windows client starts or a user logs on, it does not apply a single policy. It collects all GPOs that apply to that computer and user, sorts them into a defined order, and then reads their settings one by one. If two GPOs set the same registry value, the one processed later overwrites the earlier one. This is why processing order is the central idea of policy behavior.

This note explains the order, the stages, and the rules that decide which settings are applied. It builds on [[39-Group-Policy-Fundamentals]]. Inheritance and filtering are covered in [[41-GPO-Inheritance-and-Filtering]], and loopback behavior in [[42-Loopback-Processing-and-Precedence]].

> [!important]+ Order decides the winner
>
> Remember one rule: later processing wins. Almost every policy conflict becomes understandable once you know the order in which GPOs are processed.

## The Processing Order

The documented order is often abbreviated as LSDOU.

1. Local GPOs.
2. Site GPOs.
3. Domain GPOs.
4. Organizational unit GPOs, from the highest-level OU down to the lowest-level OU.

Each level is processed in this sequence, so an OU GPO overrides a domain GPO, which overrides a site GPO, which overrides a local GPO. Within a single container, if several GPOs are linked, the link precedence decides the order. The GPO with the lowest link precedence number is processed last and therefore wins.

```mermaid
flowchart TD
    A["Local GPO"] --> B["Site GPOs"]
    B --> C["Domain GPOs"]
    C --> D["Parent OU GPOs"]
    D --> E["Child OU GPOs"]
    E --> F["Last processed setting wins"]
```

The diagram is the essential GPO processing diagram. It reads from top to bottom in the same order the client processes policy. The final node states the consequence: for the same setting, the value from the last processed GPO is the one that takes effect.

## Local GPOs

Every Windows computer has a local GPO stored on the machine itself. It is processed first. On a domain-joined computer, domain-based GPOs usually override local settings. Local GPOs matter in workgroup scenarios and as a baseline when no domain GPO configures a setting.

On a lab machine, the local policy can be viewed with the Local Group Policy Editor. In a domain, the domain policies appear through the Group Policy Management Console.

## Site GPOs

A site in Active Directory represents a physical or well-connected location, defined by subnets. Site-linked GPOs are processed after local GPOs and before domain GPOs. They are useful for location-specific settings such as a local download source or a site-specific proxy.

Because sites are defined by IP subnets, a client identifies its site during logon through directory lookups. A client in the wrong site will process the wrong site GPO. This is a common source of confusion and is covered in [[12-Sites-and-Subnets]].

## Domain GPOs

Domain-linked GPOs apply to all objects in the domain. They are the most common place for organization-wide security baselines, such as password policy and audit settings. Domain GPOs override site and local settings.

## Organizational Unit GPOs

OU-linked GPOs apply to objects in that OU and its child OUs. Processing starts at the top-level OU and moves down through the OU tree. A GPO linked to a child OU is processed after one linked to its parent, so child settings win.

To force a value from a parent OU, an administrator can use the `Enforced` option on the GPO link. Enforced GPOs are applied later in the order and cannot be overridden by child OUs. This interacts with inheritance blocking, which is explained in the next note.

## Link Precedence Within a Container

When several GPOs are linked to the same container, a numeric precedence controls the order. A GPO with precedence 1 has the highest priority and is processed last among that container's GPOs. The client reads them in reverse precedence order, so the highest-priority GPO is applied last and its value wins.

In the Group Policy Management Console, the link order list shows GPOs from highest to lowest precedence. The top item is the one whose settings win for conflicting values.

## Computer Configuration and User Configuration

Every GPO has two halves.

- Computer Configuration: settings applied to the computer at startup and during computer policy refresh. These include security settings, system services, and computer administrative templates.
- User Configuration: settings applied to the user at logon and during user policy refresh. These include folder redirection, user administrative templates, and user scripts.

The client processes computer configuration for the computer object's location in the directory, and user configuration for the user object's location. This distinction matters because a user and a computer can sit in different OUs. Loopback processing changes this behavior, as described in [[42-Loopback-Processing-and-Precedence]].

```mermaid
flowchart TD
    A["GPO collected"] --> B{"Computer config?"}
    B -->|yes| C["Apply to computer at startup"]
    B -->|no| D{"User config?"}
    D -->|yes| E["Apply to user at logon"]
    C --> F["Background refresh applies both"]
    E --> F
```

The diagram shows that the two halves are applied at different times but both participate in background refresh. Explain to a learner that a value that appears only after logoff and logon may be a user setting that was not refreshed earlier.

## The Processing Stages in Detail

### Stage 1: Identify Applicable GPOs

The client queries the domain controller for GPOs linked to its site, domain, and OU, and for the user's domain and OU. It uses LDAP queries against the directory. It also reads the GPO metadata to find version numbers.

### Stage 2: Filter

For each candidate GPO, the client checks permissions and filters. Security filtering checks whether the computer or user has `Read` and `Apply group policy` rights. WMI filtering can exclude a GPO based on a query about the machine. These checks are detailed in [[41-GPO-Inheritance-and-Filtering]].

### Stage 3: Order

The client sorts the remaining GPOs by the LSDOU order and link precedence. Enforced links and inheritance settings adjust the order.

### Stage 4: Download and Process

The client downloads the policy files from `SYSVOL` and reads them in order. Registry policy files, security settings, scripts, and preferences are applied. For each setting, the last processed value wins.

### Stage 5: Report

The client writes the result to event logs and to the policy result set that `gpresult` reports. Errors are logged for settings that could not be applied.

## Refresh Behavior

Policy refreshes in the background. The default interval is 90 minutes with a random offset of up to 30 minutes. The offset avoids every client contacting domain controllers at the same moment.

Some settings apply only at startup or logon. Examples include software installation in some cases and settings that require a service restart. Others apply at every refresh. An administrator can force a refresh with `gpupdate /force`.

```powershell
gpupdate /force
```

Purpose: force a policy refresh on a lab client. Prerequisites: domain connectivity and local rights. The command reprocesses both computer and user policy. Expected output: a success message or a notice that a restart or logoff is needed for certain settings. Error handling: if the client cannot contact a domain controller, verify DNS points to the lab domain controller. Limitation: `gpupdate` does not bypass settings that are defined as startup-only.

## Slow Link Detection and Processing

Windows can detect a slow link to a domain controller. When a link is considered slow, some settings are skipped by default. This behavior is controlled by policy and affects large settings such as software installation and folder redirection. In a lab on a fast local network, slow link detection rarely triggers. In a branch office over a wide area network, it can explain why a setting did not apply.

## Security Settings Processing

Security settings are processed as part of computer configuration. They include account policies, local policies, restricted groups, system services, registry permissions, and file permissions. Security settings are applied through a different engine than registry administrative templates, and the result is written into the local security database.

Restricted groups deserve special attention. A restricted group policy can enforce membership of a local group such as the built-in Administrators group. If configured, membership is enforced on every refresh, which can remove an account added manually. This is a useful control and also a common source of unexpected behavior in labs.

## Practical Verification

### Report Applied GPOs

```powershell
gpresult /r /scope:computer
gpresult /r /scope:user
```

Purpose: show a summary of GPOs applied to the computer and to the user. Prerequisites: run on a domain-joined lab client. Expected output: a list of applied GPOs and a section showing where policy was retrieved from. If a GPO is denied, the report shows the reason. Compare this list with the expected LSDOU order.

### Detailed HTML Report

```powershell
gpresult /h C:\lab\gpo-detail.html
```

Purpose: create a detailed report including settings and errors. Prerequisites: write access to the output folder. Expected output: an HTML file. Open it and locate the `Applied GPOs` section, then check which GPO supplied a value you are studying. Do not share reports containing real user names.

### Event Log

Policy application writes events to the `Microsoft-Windows-GroupPolicy/Operational` log.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-GroupPolicy/Operational' -MaxEvents 30 |
  Select-Object TimeCreated, Id, Message
```

Purpose: review policy processing events. Prerequisites: local rights on the lab client. Expected output: event records that show processing start, success, and any failures. Event IDs around 1000 to 1100 cover many processing outcomes. If the log is empty, policy processing may not have run recently; trigger a refresh.

## Security Analysis

### Attack Surface

An attacker who can modify a GPO can change settings on every machine in scope. Because processing repeats, a malicious setting is reapplied even if an administrator removes it locally. Common abuse paths include adding a user to a privileged local group through Restricted Groups, disabling audit settings, or configuring a script that runs at startup.

### Defensive Controls

1. Restrict who can create and edit GPOs, and review those rights regularly.
2. Monitor changes to GPOs and to `SYSVOL` files.
3. Apply the `Enforced` option deliberately and document why it is used.
4. Keep the OU design simple so that processing order is understandable.
5. Use modeling tools in the Group Policy Management Console to predict the result of a change before linking a GPO.
6. Collect policy operational logs centrally so processing failures are visible.

See [[62-GPO-and-Trust-Abuse]] for the offensive view and [[49-AdminSDHolder-and-Security-Descriptors]] for related protection of privileged objects.

## Safe Lab Exercise

In an isolated domain, create four GPOs: one local, one linked to the site, one linked to the domain, and one linked to a test OU containing a synthetic computer. Configure each to set a different value for the same harmless registry setting under a lab-only key. Apply policy and read the resulting registry value on the client. It should match the OU GPO, confirming that the last processed GPO wins. Then mark the domain GPO as Enforced and reapply. The value should now match the domain GPO, demonstrating that enforcement changes the effective order. Generate `gpresult /h` after each stage and keep the reports for comparison. Use only synthetic names and lab-only registry keys.

## Summary

GPO processing follows the LSDOU order: local, site, domain, then organizational units from parent to child. Within a container, link precedence decides the order, and the last processed GPO wins for conflicting settings. Computer configuration and user configuration are processed at different stages. Background refresh repeats the cycle and corrects drift. Understanding the order is the key to predicting and troubleshooting policy behavior.

## Processing Stages in Practice

The documented order is only useful when you can see it happening. This section makes each stage concrete with commands and expected observations in the isolated lab. Work through the stages in order and record the result of each one.

### Step-by-Step Detail

1. Discovery: the client queries the directory for GPOs linked to its site, domain, and OU path. In the lab, gpresult lists the GPOs found at this stage.

2. Filtering: the client checks Read and Apply group policy permissions, then evaluates any WMI filter. A denied GPO appears in reports with a reason.

3. Ordering: the client sorts GPOs by local, site, domain, and OU, then by link precedence within each container.

4. Application: the client reads SYSVOL files in order and writes settings. For the same registry value, the last write wins.

5. Reporting: the client writes results to the operational log and to the result set that gpresult displays.


### Practical Exercises in the Lab

#### Exercise 1

Create two GPOs on the same OU that set the same lab registry value. Change link precedence and refresh. Confirm that the value follows precedence.

#### Exercise 2

Link a GPO at domain level with a conflicting value. Confirm the OU GPO still wins, then mark the domain link enforced and confirm the value changes.

#### Exercise 3

Enable the Group Policy operational log, refresh, and map events to the five stages described above. Record event IDs and their meaning in your notes.

### Common Mistakes and Misconceptions

- LSDOU is a suggestion rather than a rule. It is the actual processing order.

- Link precedence number one means processed first. It means highest priority, which is applied last among that container's GPOs.

- Enforcement only blocks inheritance blocking. It also changes effective order by applying late.

- Security filtering is evaluated after settings are written. It is evaluated before application.

- Background refresh uses a fixed ninety minute interval with no variation. It includes a random offset to spread load.


### Case Study with Synthetic Accounts

A synthetic OU contains a workstation. A domain GPO sets a value to DomainValue and an OU GPO sets it to OUValue. The observed value is OUValue. The administrator marks the domain GPO enforced. After refresh the value becomes DomainValue. This single exercise demonstrates both inheritance order and the effect of enforcement, and it gives the learner a reliable mental model for conflict resolution.

### Large-Scale and Advanced Considerations

Large environments should keep the OU hierarchy shallow enough that processing order remains understandable. Document every enforced link and every use of block inheritance. Use modeling before high-impact changes. Collect operational logs centrally so that processing failures are visible across the fleet. Keep the number of GPOs that touch the same setting small, because conflicts are hard to reason about at scale.

### Key Takeaways

Discovery, filtering, ordering, application, and reporting are the five stages. LSDOU plus link precedence decides the winner. Enforcement applies late and ignores child blocks. Verify every claim with gpresult and the operational log.

## Worked Example: Resolving a Conflict

Work through a concrete conflict to see processing order in action. In the lab, create a GPO linked to the domain that sets the lab-only value `Stage` to `DomainValue`. Create a second GPO linked to the workstation OU that sets the same value to `OUValue`. Apply policy and read the registry value on the client. It should be `OUValue` because organizational unit GPOs are processed after domain GPOs. Now mark the domain GPO link as Enforced and apply again. The value becomes `DomainValue`. This single exercise shows both the base order and the effect of enforcement.

Repeat the exercise with two GPOs linked to the same OU. Give them link precedence values of one and two. The GPO with precedence one is processed last among that OU's GPOs and wins. Change the precedence and confirm the value follows. Create a third GPO linked to a parent OU and confirm that it is processed before the child OU GPO. These experiments give a reliable intuition for conflicts.

Now add a layer of filtering. Remove Apply group policy from the winning GPO for the synthetic user and confirm that the value falls back to the next GPO in order. This demonstrates that a GPO must both be in scope and pass filtering before its value can win. Order only matters among GPOs that actually apply.

## Detailed Verification Checklist

Use the following checklist every time you change policy in the lab.

1. Confirm the target domain and OU with Get-ADDomain and Get-ADOrganizationalUnit.
2. Confirm the GPO is linked to the intended container with Get-GPO and the console.
3. Confirm link precedence within that container.
4. Confirm enforcement and block inheritance settings on parent and child containers.
5. Confirm security filtering with Get-GPPermissions and check both Read and Apply group policy.
6. Confirm WMI filters by running the query locally on the client.
7. Confirm replication of the directory and SYSVOL to the domain controller the client contacts.
8. Run gpupdate /force and generate gpresult /h.
9. Read the winning value from the client.
10. Compare the report with the expected order and document any difference.

Each step eliminates a class of cause. Skipping steps is the main reason troubleshooting takes longer than necessary. Save the checklist in the lab notes and follow it literally for the first several exercises.

## Incident Case: Unexpected Security Setting

A synthetic administrator reports that auditing was disabled on a group of lab workstations even though a hardening GPO enables it. The report shows both the hardening GPO and a legacy GPO configuring the setting. The legacy GPO is linked to the same OU with higher precedence, so it is processed later and wins. Removal of the legacy GPO restores the intended value after refresh. The lesson is that a correct setting in one GPO does not guarantee the final value; the entire processed set must be considered.

A second case involves a GPO that was enforced years earlier for a temporary reason. A child OU now blocks inheritance to isolate a test group, but the enforced GPO still applies. The test group receives settings the administrator thought were blocked. Reviewing enforcement flags resolves the mystery. Document every enforcement with an owner and a review date.

## Consolidating the Processing Model

To finish this topic, consolidate what has been covered into a reusable mental model for Group Policy processing. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Processing follows local, site, domain, and organizational unit order, with parent units before child units.

2. Within one container, link precedence decides which GPO is processed later and therefore wins conflicts.

3. Enforced links are applied late and are not stopped by inheritance blocking on a child unit.

4. Computer configuration and user configuration are processed at different stages and from different object locations.

5. Background refresh repeats processing, so a value changed outside policy is corrected at the next cycle.

6. Some settings require a restart or logoff and will not appear after a simple gpupdate.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Generate gpresult /r for computer scope and compare the applied list with the expected LSDOU order.

2. Create two GPOs with a conflicting value and confirm the higher link precedence wins.

3. Enable the Group Policy operational log and map events to discovery, filtering, application, and reporting.

4. Mark a GPO enforced and confirm the change in the effective value after refresh.

5. Read the final registry value on the client rather than trusting the report alone.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Record the expected order and the observed winning GPO before changing anything.

2. Check scope and filtering before examining the individual setting.

3. Restore the intended precedence or remove the unexpected enforcement.

4. Refresh the client and verify the value returned to the expected state.

5. Document the cause so the same mistake is not repeated.


### The Transferable Lesson

Processing order is the single idea that explains most policy conflicts. Once the order is understood, enforcement, blocking, and precedence become variations on one rule: later wins. This is the same reasoning used later when evaluating GPO abuse, where an attacker deliberately manipulates precedence to win a conflict.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## References

- [MS-GPOL: Group Policy: Core Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gpol/) — Microsoft. Accessed 2026-11-27.
- [Group Policy Processing](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/policy/group-policy-processing) — Microsoft Learn. Accessed 2026-11-27.
- [Group Policy Management Console](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpmc) — Microsoft. Accessed 2026-11-27.
- [gpupdate](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpupdate) — Microsoft. Accessed 2026-11-27.
- [gpresult](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult) — Microsoft. Accessed 2026-11-27.
- [Group Policy Operational Events](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/eventviewer) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
