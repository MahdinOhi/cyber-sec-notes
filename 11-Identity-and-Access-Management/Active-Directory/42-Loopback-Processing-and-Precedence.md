---
title: Loopback Processing and Precedence
module: Identity and Access Management
category: Active Directory - NTLM and GPO
difficulty: Advanced
tags:
  - active-directory
  - group-policy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-GPOL
---

# Loopback Processing and Precedence

> [!info]+ Key idea
>
> Loopback processing makes a computer use its own organizational unit's user settings instead of the user's organizational unit settings. It exists for shared machines where configuration must follow the computer, not the person.

## Introduction

Normally, user configuration settings come from GPOs linked to the user's organizational unit, while computer configuration settings come from GPOs linked to the computer's organizational unit. This works when users and machines are organized together. It fails for shared machines such as kiosks, labs, terminal servers, and jump hosts, where many users log on to one computer and the configuration must be identical regardless of who logs on.

Loopback processing solves this. When enabled on a computer, it changes the source of user configuration settings so that the computer's OU is used. It does not change computer configuration processing.

This note explains the two loopback modes, the resulting precedence rules, and how to verify the behavior. It builds on [[40-GPO-Processing]] and [[41-GPO-Inheritance-and-Filtering]].

> [!important]+ Loopback affects user settings only
>
> If you are debugging a computer setting, loopback is not the cause. Loopback changes which GPOs supply user configuration. Computer configuration still follows the computer's own OU.

## Why Loopback Exists

Consider a training room with twenty machines in an OU named `Training Rooms`. Users from many different OUs log on to these machines. The organization wants the same desktop restrictions, the same mapped drives, and the same start menu layout on every training machine, no matter who logs on.

Without loopback, each user would receive user settings from their own OU, producing different desktops on the same machine. With loopback, the machine reads user settings from the `Training Rooms` OU, producing a consistent environment.

Common use cases include the following.

- Shared laboratory and classroom machines.
- Kiosk and public access computers.
- Remote Desktop Session Host servers.
- Privileged access workstations and jump servers that need a fixed user environment.
- Application servers where a service account logs on interactively.

## The Two Modes

Loopback processing has two modes, set through the policy `Configure user Group Policy loopback processing mode`.

### Replace Mode

In replace mode, the user configuration GPOs from the user's OU are ignored. The computer uses only the user configuration GPOs linked to the computer's OU. The user's own OU settings are discarded.

This gives the strictest consistency. It is appropriate when the shared machine must have a fixed environment regardless of the user.

### Merge Mode

In merge mode, both sets of user configuration GPOs are processed. The user's own OU GPOs are applied first, then the computer's OU GPOs are applied on top. Because later processing wins, the computer's OU settings override conflicting user settings.

Merge mode is useful when most user settings should still follow the user, but a few settings must be enforced on the shared machine.

```mermaid
flowchart TD
    A["User logs on to shared computer"] --> B{"Loopback enabled?"}
    B -->|no| C["User config from user OU"]
    B -->|replace| D["User config from computer OU only"]
    B -->|merge| E["User config from user OU then computer OU"]
    E --> F["Computer OU values win conflicts"]
```

The diagram shows the three paths. Without loopback, user settings come from the user's OU. Replace mode discards those settings. Merge mode processes them first and then overlays the computer's OU settings.

## Where the Setting Is Configured

The loopback processing setting is a computer configuration setting. It is found under Computer Configuration, Administrative Templates, System, Group Policy. Because it is a computer setting, it is read from the computer's OU during computer policy processing and then consulted during user logon.

Setting the value in user configuration does not work for this purpose. That is a common mistake in labs.

## Precedence Rules in Detail

### Without Loopback

For a user on a computer, the applied user settings come from GPOs linked to the user's site, domain, and OU, in the standard order. Settings from the computer's OU do not affect the user configuration.

### With Replace Mode

The applied user settings come from GPOs linked to the computer's site, domain, and OU. The user's OU is not consulted for user configuration. Computer configuration is unchanged and still comes from the computer's OU.

### With Merge Mode

The applied user settings come from two lists processed in sequence. First, GPOs linked to the user's site, domain, and OU are applied. Second, GPOs linked to the computer's site, domain, and OU are applied. Because the second list is processed later, its values win for any setting configured in both.

> [!note]+ Security filtering still applies
>
> In loopback merge mode, the user still needs `Read` and `Apply group policy` rights on the GPOs, including those linked to the computer's OU. If filtering excludes the user, the GPO does not apply even though loopback is enabled.

## Interaction with Security Filtering

Security filtering evaluates permissions against the user for user configuration settings. When loopback is enabled, the GPOs from the computer's OU are now supplying user configuration, but the permission check is still against the user account. If a computer OU GPO has been filtered to a group that does not include the user, that GPO will not supply user settings.

This interaction often explains why loopback appears not to work. Check permissions with `Get-GPPermissions` and the applied list with `gpresult`.

```powershell
Get-GPPermissions -Name 'LAB - Shared Desktop' -All
gpresult /h C:\lab\loopback-report.html
```

Purpose: check filtering and produce a policy report. Prerequisites: a lab GPO and a domain-joined lab computer. The first command shows which groups can apply the GPO. The second writes an HTML report. Expected output: a permissions table and an HTML file. In the report, look for the user configuration section and confirm which GPO supplied each setting. Use only synthetic users and lab-only settings.

## Interaction with Inheritance and Enforcement

Loopback does not disable inheritance or enforcement. If a parent OU GPO is enforced, it is still processed late in the order and its values can win over a child OU GPO even in loopback scenarios. Block inheritance still affects GPOs from parent containers in the computer's OU path.

The practical advice is to keep loopback configurations simple. Use a dedicated OU for shared machines, link only the necessary GPOs to it, and avoid inherited GPOs for user settings where possible.

## Common Misconceptions

- Loopback changes computer settings. It does not. It changes where user settings come from.
- Loopback is a security boundary. It is not. It is a configuration mechanism.
- Merge mode always gives the user's settings priority. It does not. The computer's OU GPOs are processed later and win conflicts.
- Loopback requires the user object to be in the same OU as the computer. It does not. The whole point is that they are usually in different OUs.
- Loopback applies only during logon. It also affects background refresh of user policy.

## Practical Configuration in a Lab

Enable loopback processing on a GPO linked to a shared machine OU.

```powershell
Set-GPRegistryValue -Name 'LAB - Shared Machines Loopback' `
  -Key 'HKLM\SOFTWARE\Policies\Microsoft\Windows\System' `
  -ValueName 'UseLoopback' -Type DWord -Value 1
```

Purpose: configure loopback processing in merge mode on a lab GPO. Prerequisites: the GPO exists and is linked to a lab computer OU. The value `1` corresponds to merge mode and `2` corresponds to replace mode. Expected result: computers in the OU process user settings from their own OU. Common error: writing this value to the local registry instead of into the GPO, which affects only one machine. Limitation: the registry path shown is the effective client value; in the Group Policy Management Editor, set the policy through the Administrative Templates node for clarity.

> [!warning]+ Verify the exact setting path
>
> Setting paths for group policy can vary between Windows versions and template versions. Confirm the policy in the Group Policy Management Editor of your lab before relying on a registry-level command. Do not copy this value into a production GPO without testing.

## Verification Workflow

1. Confirm the loopback GPO is linked to the computer's OU and is a computer configuration setting.
2. Confirm the mode is replace or merge as intended.
3. Log on with a synthetic user from a different OU.
4. Generate `gpresult /h` on the shared machine.
5. In the report, inspect the user configuration section and identify which GPOs supplied settings.
6. Compare with a logon on a machine without loopback.
7. Trigger `gpupdate /force` and confirm the same user settings are reapplied.

Expected output format: an HTML report that lists user settings from the computer's OU GPOs. If the report still shows the user's OU GPOs in replace mode, confirm the setting is under computer configuration and that the GPO applied to the computer.

## Security Analysis

Loopback is useful for hardening shared machines. It lets an administrator enforce a fixed user environment on a jump server or administrative workstation regardless of which administrator logs on. This supports tiered administration by keeping the privileged session environment consistent. See [[45-Tiered-Administration]] for the broader model.

The risk is that a malicious or mistaken loopback GPO can impose settings on every user of a shared machine. Because shared machines are often high-value targets, the GPOs linked to their OU deserve strict change control and monitoring.

## Safe Lab Exercise

In an isolated domain, create two OUs: `Users OU` with a synthetic user and `Shared PCs OU` with a lab computer. Link a GPO to `Users OU` that sets a harmless user registry value to `UserValue`. Link a GPO to `Shared PCs OU` that sets the same value to `ComputerValue`. Log on without loopback and confirm the value is `UserValue`. Enable loopback in merge mode on the shared PC GPO and confirm the value becomes `ComputerValue`. Switch to replace mode and confirm the same result but that the user's OU GPO no longer appears in the report. Generate `gpresult /h` after each step. Use only synthetic accounts and lab-only registry keys.

## Summary

Loopback processing changes the source of user configuration settings from the user's OU to the computer's OU. Replace mode uses only the computer's OU. Merge mode processes the user's OU first and the computer's OU second, so computer settings win conflicts. The setting is under computer configuration and does not affect computer settings. Security filtering still applies to the user, and inheritance and enforcement still work. Keep shared machines in a dedicated OU and verify behavior with `gpresult`.

## Loopback Behavior in Practice

Loopback processing is easiest to learn by comparing what happens with and without it on the same pair of OUs. The key variable is the source of user configuration settings. Everything else, including computer configuration, remains unchanged.

### Step-by-Step Detail

1. Without loopback, user configuration comes from GPOs linked to the user's OU.

2. With replace mode, user configuration comes only from GPOs linked to the computer's OU.

3. With merge mode, user configuration comes first from the user's OU and then from the computer's OU.

4. Because the computer's OU is processed later in merge mode, its values win conflicts.

5. Security filtering still evaluates the user account, even for GPOs supplied by the computer's OU.


### Practical Exercises in the Lab

#### Exercise 1

Set a conflicting user registry value in a user OU GPO and a computer OU GPO. Log on without loopback, then with merge mode, and observe which value wins.

#### Exercise 2

Switch to replace mode and confirm the user's OU GPO no longer appears in the user section of the report.

#### Exercise 3

Remove Apply group policy from the computer OU GPO for the synthetic user and confirm merge mode no longer supplies that value, demonstrating that filtering still applies.

### Common Mistakes and Misconceptions

- Loopback changes computer configuration. It changes only the source of user configuration.

- Replace mode merges settings. It discards the user's OU settings entirely.

- Merge mode gives the user's OU priority. The computer's OU is processed later and wins.

- Loopback is configured in user configuration. The setting is under computer configuration.

- Loopback is a security control. It is a configuration mechanism and must be combined with logon restrictions.


### Case Study with Synthetic Accounts

A synthetic training room has machines in a shared OU and users from many OUs. Without loopback, each user sees a different desktop. With replace mode, every machine presents the same environment. With merge mode, most user preferences remain but a few enforced settings from the shared OU always win. Testing all three modes in the lab makes the distinction clear.

### Large-Scale and Advanced Considerations

Loopback is valuable on jump servers and privileged access workstations because it gives a consistent administrative environment. Keep shared machines in a dedicated OU. Avoid inherited GPOs for user settings on those machines where possible. Document the mode chosen and the reason, because a future administrator may otherwise change it without understanding the consequence.

### Key Takeaways

Loopback changes where user settings come from. Replace discards the user's OU; merge overlays the computer's OU. The setting is under computer configuration. Filtering still applies to the user. Verify with gpresult after each mode change.

## Worked Example: Shared Training Room

Build the training room scenario in the lab. Place a synthetic computer in an OU named Shared PCs. Place a synthetic user in a different OU named Users. Create a GPO linked to Users that sets a lab-only user registry value to UserValue. Create a GPO linked to Shared PCs that sets the same value to ComputerValue. Log on without loopback and confirm the value is UserValue. Enable merge mode on the Shared PCs GPO and confirm the value becomes ComputerValue. Switch to replace mode and confirm that the Users GPO no longer appears in the user section of gpresult.

Now test filtering. Remove Apply group policy on the Shared PCs GPO for the synthetic user. Even in merge mode the computer OU GPO no longer supplies the value. This demonstrates that loopback changes the source of settings but does not bypass security filtering. Add the permission back and confirm the value returns.

Test a computer setting at the same time. Set a harmless computer configuration value in the Shared PCs GPO and confirm it applies regardless of loopback mode. This reinforces that loopback affects user configuration only.

## Detailed Verification Checklist

Verify loopback in five steps. First, confirm the setting is under Computer Configuration in the GPO. Second, confirm the GPO is linked to the computer's OU. Third, confirm the mode is merge or replace as intended. Fourth, generate a report after a fresh logon and inspect the user configuration section. Fifth, compare with a machine that has no loopback. If replace mode still shows the user's OU GPO, the setting is in the wrong half of the GPO or the report is stale. If merge mode shows the wrong winner, check processing order among the computer OU GPOs.

Keep the OU structure simple for shared machines. Put all shared machines in one OU and link only the intended GPOs to it. Avoid inherited user GPOs where the behavior must be deterministic. Document the chosen mode and the reason, because a future change to merge or replace can alter many user sessions at once.

## Incident Case: Inconsistent Kiosk Desktop

A synthetic kiosk fleet shows different desktops for different users. The team expected a fixed environment. Investigation shows that loopback was configured in user configuration rather than computer configuration, so it never took effect. Moving the setting to the computer half of the GPO fixes the problem. A second incident shows an administrator changing merge to replace without realizing that user preferences would disappear. Both cases are configuration errors that a verification checklist would have caught.

## Consolidating Loopback Behavior

To finish this topic, consolidate what has been covered into a reusable mental model for loopback processing. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Loopback changes the source of user configuration settings to the computer's organizational unit.

2. Replace mode discards user configuration from the user's own organizational unit.

3. Merge mode processes the user's organizational unit first and the computer's organizational unit second.

4. In merge mode, computer organizational unit values win conflicts because they are processed later.

5. The loopback setting is under computer configuration and is read during computer policy processing.

6. Security filtering still evaluates the user account for user settings supplied by the computer's organizational unit.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Compare gpresult user sections with and without loopback enabled.

2. Set a conflicting user registry value in both organizational units and observe the winner in each mode.

3. Confirm a computer configuration value is unaffected by the loopback mode.

4. Remove the user's Apply group policy right on the computer GPO and confirm merge mode stops supplying it.

5. Verify that a report from a fresh logon is used, because loopback results can be cached.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Determine whether the unexpected value is user or computer configuration.

2. Confirm the mode and the container where the setting is configured.

3. Check whether filtering excludes the user from the computer organizational unit GPO.

4. Switch mode in the lab and verify the change with a fresh logon.

5. Document the mode, because a future administrator may not know why it was chosen.


### The Transferable Lesson

Loopback is a scope mechanism for user settings on shared machines. It is most valuable on administrative workstations and terminal servers, where the environment must be consistent. The same property that makes it useful makes it risky: a mistake changes every user session on the machine.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Three Modes on One Machine

Setup. A shared lab computer and a user from a different OU are available. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Set a conflicting user value, test no loopback, merge mode, and replace mode in turn. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The winning value and the applied GPO list differ in each mode exactly as the processing rules predict. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Filtering Still Applies

Setup. Merge mode is enabled on a computer OU GPO. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Remove Apply group policy for the synthetic user on that GPO and refresh. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The computer OU GPO no longer supplies the value, proving loopback does not bypass filtering. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Computer Settings Unchanged

Setup. A computer configuration value is set in the same GPO. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Toggle loopback mode and read the computer value after each change. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The computer setting is unaffected, reinforcing that loopback changes user configuration only. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Stale Report Confusion

Setup. An administrator reads a report generated before a mode change. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Change the mode, log on again, generate a fresh report, and compare with the old one. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Loopback results depend on logon time; a stale report is misleading. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for loopback processing, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [MS-GPOL: Group Policy: Core Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gpol/) — Microsoft. Accessed 2026-11-27.
- [Group Policy loopback processing](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/group-policy-loopback-processing) — Microsoft Learn. Accessed 2026-11-27.
- [Configure user Group Policy loopback processing mode](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/configure-user-group-policy-loopback-processing-mode) — Microsoft. Accessed 2026-11-27.
- [gpresult](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult) — Microsoft. Accessed 2026-11-27.
- [Group Policy Management Console](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpmc) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
- [Microsoft: Remote Desktop Session Host Group Policy](https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/rds-group-policies) — Microsoft. Accessed 2026-11-27.
