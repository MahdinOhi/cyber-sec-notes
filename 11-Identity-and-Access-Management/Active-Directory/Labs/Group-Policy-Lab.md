---
title: Group Policy Lab
module: Identity and Access Management
category: Active Directory - Labs
difficulty: Intermediate
tags:
  - active-directory
  - group-policy
  - lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-GPOL
---

# Group Policy Lab

> [!info]+ Key idea
>
> Create GPOs in an isolated domain, observe processing order, apply inheritance and filtering, force loopback, and verify each result with reporting tools.

## Lab Title

Group Policy Lab: build and test Group Policy Objects in a lab OU to observe processing order, inheritance, security filtering, loopback processing, and troubleshooting.

## Objective

By the end of this lab you can create and link a GPO, set a harmless registry-based value, verify it on a client, demonstrate that the last processed GPO wins, block inheritance, use an enforced link, apply security filtering to a pilot group, enable loopback merge mode, and produce `gpresult` reports that explain each result.

## Difficulty

Intermediate. You should understand the concepts in `Active-Directory/40-GPO-Processing.md` and have the isolated domain from the setup lab.

## Estimated Duration

Three to four hours.

## Prerequisites

- An isolated Windows domain with a domain controller and at least one joined client.
- A lab OU named `LAB Workstations` containing the client computer object.
- A synthetic user account and a synthetic security group named `LAB Pilots`.
- The Group Policy management tools on a management machine or the domain controller.
- Written permission to modify policy in the lab only.

## Environment

All GPOs you create start with the prefix `LAB -` so they are easy to identify and remove. Use only harmless registry settings under a lab-only key such as `HKLM\SOFTWARE\LABPolicyTest`. Do not configure security settings that could lock you out of the lab.

```mermaid
flowchart TD
    A["Local GPO"] --> B["Site GPO"]
    B --> C["Domain GPO"]
    C --> D["Parent OU GPO"]
    D --> E["Child OU GPO"]
    E --> F["Last processed value wins"]
```

The diagram is the GPO processing order you will verify in this lab. Explain to a learner that each step is a stage the client processes in sequence, and the final value comes from the last stage that configured it.

## Required Tools

- Group Policy Management Console.
- PowerShell with the `GroupPolicy` and `ActiveDirectory` modules.
- `gpupdate` and `gpresult` on the lab client.
- Event Viewer for the Group Policy operational log.
- A text editor for recording expected and observed values.

## Setup Instructions

Confirm the lab OU exists and note the distinguished name.

```powershell
Get-ADOrganizationalUnit -Filter {Name -eq 'LAB Workstations'} |
  Select-Object Name, DistinguishedName
```

Purpose: find the lab OU. Expected output: the OU name and distinguished name. If nothing appears, create it before continuing. Limitation: adjust names to match your lab.

Create a harmless test GPO linked to the OU.

```powershell
$gpo = New-GPO -Name 'LAB - Order Test'
New-GPLink -Name 'LAB - Order Test' -Target 'OU=LAB Workstations,DC=lab,DC=local'
Set-GPRegistryValue -Name 'LAB - Order Test' `
  -Key 'HKLM\SOFTWARE\LABPolicyTest' -ValueName 'Stage' -Type String -Value 'First'
```

Purpose: create a GPO that writes a lab-only registry value. Prerequisites: the OU exists. Expected output: no output on success. The `Set-GPRegistryValue` command writes into the GPO, not the local machine. Error handling: a distinguished name error means the target is wrong. Limitation: use a lab-only key that no application reads.

## Test Identities

| Identity | Role in this lab |
|---|---|
| `LAB\labuser1` | Synthetic user for logon and user configuration tests |
| `LAB\LAB Pilots` | Synthetic group used for security filtering |
| `LAB-CLI01$` | Computer object in the lab workstation OU |

## Step-by-Step Procedure

1. Create the first GPO and link it to `LAB Workstations` as shown above.
2. On the lab client, run `gpupdate /force` and read the registry value. It should be `First`.
3. Create a second GPO named `LAB - Order Test Two` linked to the same OU with the same registry value set to `Second`.
4. Set the second GPO's link precedence so it is processed last, then refresh and confirm the value becomes `Second`.
5. Create a domain-level GPO that sets the same value to `Domain`. Refresh and confirm the OU GPO still wins.
6. Mark the domain GPO as Enforced. Refresh and confirm the value becomes `Domain`, demonstrating that enforcement changes effective order.
7. Enable `Block Inheritance` on the `LAB Workstations` OU. Confirm the non-enforced OU GPOs still apply while inherited GPOs do not.
8. Remove enforcement and blocking. Create a new GPO, remove `Authenticated Users` from its security filter, add `LAB Pilots`, and confirm only a pilot user processes it.
9. Enable loopback merge mode on a GPO linked to the workstation OU. Set a user configuration value there and confirm it overlays a conflicting value from the user's OU.
10. Generate `gpresult /h` reports after each major change and keep them for comparison.

```mermaid
flowchart TD
    A["Create GPO"] --> B["Link to lab OU"]
    B --> C["Refresh client"]
    C --> D["Read lab registry value"]
    D --> E["Generate gpresult report"]
    E --> F["Compare with expected order"]
```

The diagram shows the verify loop used throughout the lab. Explain that each change is followed by a refresh and a report; this habit makes troubleshooting possible.

## Commands and Code

### Reading the Result

```powershell
Get-ItemProperty -Path 'HKLM:\SOFTWARE\LABPolicyTest' -Name Stage |
  Select-Object Stage
```

Purpose: read the value written by policy. Prerequisites: policy applied and local rights. Expected output: the current stage string. Error handling: if the property is missing, policy did not apply; run `gpupdate /force` and check `gpresult`.

### Setting Link Precedence

```powershell
Set-GPLink -Name 'LAB - Order Test Two' -Target 'OU=LAB Workstations,DC=lab,DC=local' -LinkOrder 1
```

Purpose: give the second GPO the highest link priority, so it is processed last among that OU's GPOs. Prerequisites: the link exists. Expected output: no output on success. Limitation: link order numbers are unique within a container; check existing orders with `Get-GPLink`.

### Enforcing a Link

```powershell
Set-GPLink -Name 'LAB - Domain Enforcement Test' -Target 'DC=lab,DC=local' -Enforced Yes
```

Purpose: enforce a domain GPO so it overrides child OU settings and blocks. Prerequisites: the link exists. Expected output: no output on success. Error handling: a link not found error means the target distinguished name is wrong. Security note: enforcement is powerful; remove it during cleanup.

### Security Filtering

```powershell
Set-GPPermissions -Name 'LAB - Pilot Filter' -TargetName 'LAB Pilots' -TargetType Group -PermissionLevel GpoApply
Set-GPPermissions -Name 'LAB - Pilot Filter' -TargetName 'Authenticated Users' -TargetType Group -PermissionLevel None
```

Purpose: restrict a GPO to a synthetic pilot group. Prerequisites: the group exists. Grant rights before removing them so you do not lose control. Expected output: no output on success. Limitation: verify with `Get-GPPermissions`.

### Loopback Merge Mode

```powershell
Set-GPRegistryValue -Name 'LAB - Loopback' `
  -Key 'HKLM\SOFTWARE\Policies\Microsoft\Windows\System' `
  -ValueName UseLoopback -Type DWord -Value 1
```

Purpose: configure loopback merge mode on a lab GPO linked to the workstation OU. Prerequisites: the GPO exists. Expected output: no output on success. Error handling: confirm the exact policy path in your lab's Group Policy Management Editor. Limitation: this is the client-side registry value; prefer the editor for clarity. Do not copy this setting into production.

### Reporting

```powershell
gpresult /h C:\LAB\gp-report.html
Get-WinEvent -LogName 'Microsoft-Windows-GroupPolicy/Operational' -MaxEvents 30 |
  Select-Object TimeCreated, Id, Message
```

Purpose: produce a detailed report and review processing events. Prerequisites: local rights and a recent refresh. Expected output: an HTML file and event records. Open the report and identify which GPO supplied the lab registry value.

## Expected Results

After the first stage the registry value is `First`. After adding the higher-priority OU GPO it is `Second`. An ordinary domain GPO does not override the OU value, but an enforced domain GPO does. Block inheritance stops non-enforced inherited GPOs but not GPOs linked directly to the OU. Security filtering limits a GPO to the pilot group. Loopback merge mode makes a user configuration value from the computer OU overlay a conflicting value from the user's OU.

Expected output format: a table in your notes with columns for stage, expected value, observed value, and the GPO named in `gpresult`.

## Technical Explanation

Clients process GPOs in the order local, site, domain, and organizational units from parent to child. Within a container, link precedence decides order and the last processed GPO wins conflicts. Enforcement moves a GPO later and prevents child blocking from stopping it. Security filtering checks `Read` and `Apply group policy` permissions on the GPO. Loopback processing changes the source of user configuration settings from the user's OU to the computer's OU. Background refresh repeats processing, which is why a value can change after `gpupdate /force`.

### Extended Background on Policy Storage

A GPO has a directory half and a file half. The directory half is the Group Policy Container, which holds metadata and version information. The file half is the Group Policy Template in SYSVOL, which holds the actual settings. Both must reach the domain controller a client contacts. A failure in either half produces a policy that does not apply, and the symptom can look identical.

This split explains several observations. A GPO may exist in the console but be missing from SYSVOL on one domain controller. A client may see the GPO metadata but fail to read the settings. Changing a GPO increments a version number that the client uses to decide whether to fetch a fresh copy. Understanding the split turns a confusing failure into two independent checks.

### Extended Processing Practice

After completing the basic scenarios, build a full four-level test. Configure a lab-only value at local policy, site, domain, and OU level with different values. Apply and confirm the OU value wins. Disable the OU GPO and confirm the domain value appears. Enforce the domain GPO and confirm it wins even while the OU GPO is enabled. This sequence exercises every level of the processing order in one exercise.

```powershell
Get-GPO -All | Where-Object { $_.DisplayName -like 'LAB -*' } |
  Select-Object DisplayName, Id
gpresult /r /scope:computer
Get-ItemProperty 'HKLM:\SOFTWARE\LABPolicyTest' -Name Stage
```

Purpose: inventory lab GPOs, confirm the applied list, and read the effective value. Prerequisites: lab GPOs created and policy refreshed. Expected output: a GPO list, an applied list, and the winning stage value. Error handling: if the registry value is missing, check that the GPO is linked to the OU containing the computer object.

### Interpreting Reports

A report has separate sections for computer and user configuration. Read the correct section for the setting you are testing. The applied GPO list is ordered, which lets you identify which GPO was processed last. A denied GPO includes a reason; read it before checking anything else. The error information identifies settings that could not be applied, often because of missing permissions or files.

### Common Lab Mistakes

Configuring a security setting that locks out the lab account is the most serious mistake. Use only harmless lab-only registry keys. Marking a GPO enforced and forgetting to remove the enforcement is another common problem. Name every lab GPO with a prefix so cleanup is unambiguous. Verify the target domain before creating or deleting GPOs.

### Cleanup Verification

After removing the lab GPOs, refresh the client and confirm the lab registry key is no longer managed. Check the console to confirm no `LAB -` GPO remains and no stray link exists at domain or site level. Restore any audit settings you changed for the exercise.

### Extension Idea

Repeat the loopback test with a second user from a different OU and a second computer in the same OU. Confirm that the result depends on the computer's OU and not on the user's OU. This reinforces the central idea of loopback processing.

### Why GPOs Have Two Storage Locations

The Group Policy Container in the directory holds metadata and version information. The Group Policy Template in SYSVOL holds the settings. Clients read both. A policy failure can come from either side, and the symptom looks the same. This is why troubleshooting includes both a directory check and a SYSVOL folder check.

Replication of the directory half uses normal domain replication. Replication of SYSVOL uses a file replication mechanism. A domain controller can have current directory metadata but an outdated SYSVOL folder. In that state a client sees the GPO in its list but cannot read the settings. The operational log records the error, which is why it is a primary diagnostic source.

### The Meaning of Version Numbers

Every GPO has a version number that increments when settings change. The client compares the version in the directory with the version of the copy it holds. If they differ, the client downloads fresh policy files. If they match, it uses the local copy. This mechanism reduces network traffic but means a stale domain controller can serve an old version until replication catches up.

### Why Enforcement Changes Order

An enforced link cannot be blocked by a child organizational unit and is processed late in the order. Both properties follow from the design goal: a central security baseline should not be undone by a local administrator. In the lab, enforcement flips the winning value in a conflict. In production, excessive enforcement makes the effective policy hard to predict, so document every use.

### Designing Safe Tests

Use a lab-only registry key that no application reads. Never configure password policy, audit policy, or local group membership during a first policy exercise unless you intend to manage the consequences. Prefix every GPO with LAB so cleanup is unambiguous. Generate a report after each stage and keep it as evidence; a report from the wrong stage is a common source of confusion.

### Loopback as a Design Choice

Loopback processing is most useful on machines where the environment must be consistent regardless of the user. Shared workstations, kiosks, and administrative jump hosts are typical examples. Choose replace mode when the user's own settings must not apply. Choose merge mode when most user settings should remain but a few must be enforced. Record the choice because it changes every user session on the machine.

## Verification

Confirm the winning GPO in the report.

```powershell
gpresult /r /scope:computer
```

Expected output: a list of applied computer GPOs. Compare with the expected order. If an unexpected GPO appears, check links and filtering.

Confirm filtering outcome with a non-pilot user.

```powershell
gpresult /r /scope:user
```

Expected output: the user configuration section. The filtered GPO should be absent for a user outside `LAB Pilots`. If it appears, confirm that `Authenticated Users` was removed and that the pilot group has `GpoApply`.

## Troubleshooting

- The registry value does not change: run `gpupdate /force` and check that the GPO is linked to the OU containing the computer object.
- The value reverts after a later refresh: a higher-priority GPO is configuring the same value; check the report.
- A GPO is listed as denied: check security filtering and WMI filters.
- Enforcement does not change the result: confirm the link target is the domain, not an OU.
- Loopback appears not to work: confirm the setting is under computer configuration and that the GPO applies to the computer.
- Reports show an old value: confirm you are looking at the computer section for computer settings and the user section for user settings.

## Security Considerations

Use only harmless lab-only registry keys. Do not configure password policy, audit policy, or local group membership in this lab unless you intend to manage the consequences. Keep every GPO name prefixed with `LAB -` for safe cleanup. Verify the target domain before creating or linking GPOs. Remember that in a real domain, the ability to edit a GPO is a powerful privilege because it changes many machines at once. See `Active-Directory/62-GPO-and-Trust-Abuse.md` for the abuse perspective.

## Cleanup

Remove the links first, then delete the GPOs. Restore default loopback behavior by removing the loopback GPO.

```powershell
Get-GPO -All | Where-Object { $_.DisplayName -like 'LAB -*' } |
  ForEach-Object { Remove-GPLink -Name $_.DisplayName -Target 'OU=LAB Workstations,DC=lab,DC=local' -ErrorAction SilentlyContinue }
Get-GPO -All | Where-Object { $_.DisplayName -like 'LAB -*' } |
  Remove-GPO -Confirm:$false
```

Purpose: remove all lab GPOs and their links. Prerequisites: rights to delete GPOs. Expected output: no output on success. Limitation: links at domain level may need separate removal; review links in the console afterward. Run `gpupdate /force` on the client and confirm the lab registry key is no longer managed.

## Review Questions

1. What does LSDOU stand for and why does order matter?
2. Why does an enforced domain GPO override a child OU GPO?
3. What two permissions are required for security filtering to apply a GPO?
4. What changes under loopback merge mode?
5. Which report section shows computer settings and which shows user settings?

## References

- [MS-GPOL: Group Policy: Core Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gpol/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: New-GPO](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/new-gpo) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Set-GPLink](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/set-gplink) — Microsoft. Accessed 2026-11-27.
- [Microsoft: gpresult](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Group Policy loopback processing](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/group-policy-loopback-processing) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
