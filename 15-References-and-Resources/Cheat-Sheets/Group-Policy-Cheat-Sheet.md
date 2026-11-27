---
title: Group Policy Cheat Sheet
module: References and Resources
category: Cheat Sheets
resource_type: cheat-sheet
difficulty: advanced
status: UNVERIFIED
last_verified: 2026-11-27
tags:
  - cheat-sheet
  - windows
  - group-policy
  - configuration
url: https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/deploy/group-policy-settings
related_modules:
  - 02-System-Security/
  - 06-Operating-System-Security/
  - 11-Identity-and-Access-Management/
  - 15-References-and-Resources/
---

# Group Policy Cheat Sheet

> [!info]+ Key idea
>
> Group Policy is a Windows configuration framework that delivers settings from Active Directory to computers and users. Settings are stored in Group Policy Objects, which are linked to sites, domains, and organizational units.

## 1. Topic and Purpose

A Group Policy Object (GPO) is a container of configuration settings. Each GPO has two main sections: Computer Configuration and User Configuration. Within each section are Policies and Preferences. Policies are managed settings that the system enforces; Preferences are settings that can be changed locally after they are applied.

GPOs are linked to Active Directory containers. A client downloads applicable GPOs during startup and logon and refreshes them periodically. The processing order is commonly remembered as LSDOU: Local, Site, Domain, then Organizational Unit, with later settings overriding earlier ones unless a conflict rule says otherwise.

This cheat sheet explains GPO structure, linking and inheritance, processing order, filtering, the commands used to force and verify application, and the errors seen in a lab. It supports hardening work in `06-Operating-System-Security/` and identity studies in `11-Identity-and-Access-Management/`. Directory concepts are in [[Active-Directory-Cheat-Sheet]].

> [!warning]+ Wide impact
>
> A GPO linked at domain level can affect every computer and user in the domain. Test in an isolated OU first.

## 2. Prerequisites

- A lab Windows domain with at least one domain controller and one client.
- A domain account with rights to create and link GPOs.
- Group Policy Management Console (GPMC), available through RSAT.
- Understanding of OUs from [[Active-Directory-Cheat-Sheet]].

## 3. Command Summary

| Tool | Purpose | Basic syntax |
|---|---|---|
| `gpmc.msc` | Open Group Policy Management Console | `gpmc.msc` |
| `gpupdate` | Refresh policy | `gpupdate /force` |
| `gpresult` | Show applied policy | `gpresult /h C:\Lab\gp.html` |
| `gpresult /r` | Show summary result | `gpresult /r` |
| `Get-GPO` | Query GPOs | `Get-GPO -All` |
| `New-GPO` | Create a GPO | `New-GPO -Name "Lab Policy"` |
| `Set-GPLink` | Link a GPO to an OU | `Set-GPLink -Name "Lab Policy" -Target "OU=Lab,DC=lab,DC=example" -LinkEnabled Yes` |
| `Get-GPOReport` | Export a report | `Get-GPOReport -Name "Lab Policy" -ReportType HTML -Path C:\Lab\gpo.html` |
| `Set-GPRegistryValue` | Set a registry-based policy | `Set-GPRegistryValue -Name "Lab Policy" -Key "HKCU\Software\Lab" -ValueName Test -Value 1 -Type DWord` |
| `Get-GPResultantSetOfPolicy` | Generate an RSOP report | `Get-GPResultantSetOfPolicy -ReportType Html -Path C:\Lab\rsop.html` |

## 4. Syntax and Parameters

### GPO structure

| Section | Applies to | Refresh trigger |
|---|---|---|
| Computer Configuration | Machines | Startup and periodic background refresh |
| User Configuration | Users | Logon and periodic background refresh |
| Policies | Enforced managed settings | Applied by the system |
| Preferences | Desired settings | Can be altered locally after application |

Common policy categories include Software Settings, Windows Settings, and Administrative Templates. Administrative Templates expose registry-based settings grouped by feature. Security Settings include account policies, local rights, and audit policy.

### Linking and inheritance

A GPO has no effect until it is linked to a site, domain, or OU, or applied locally. A container inherits GPOs from its parents. Two modifiers change this:

- Block Inheritance stops inherited GPOs from applying to an OU.
- Enforced, formerly called No Override, makes a GPO apply to child containers even when inheritance is blocked and prevents lower-priority GPOs from overriding its settings.

Processing order in normal conditions is Local, Site, Domain, OU. Within a container, the link with the lowest precedence number is applied last and wins conflicts.

### Security filtering and WMI filtering

Security filtering uses ACLs on the GPO. A GPO applies only to principals with Read and Apply Group Policy permissions. Removing `Authenticated Users` and adding a specific lab group is a common approach. WMI filtering applies a GPO only when a WMI query evaluates true on the client, for example when the OS version or model matches.

```powershell
Set-GPPermissions -Name "Lab Policy" -TargetName "LabTeam" -TargetType Group -PermissionLevel GpoApply
Set-GPPermissions -Name "Lab Policy" -TargetName "Authenticated Users" -TargetType Group -PermissionLevel None
```

WMI filters are created in GPMC and should be tested carefully; an invalid filter prevents application.

### Loopback processing

Loopback processing changes which user settings apply on a specific computer. In Replace mode, the user settings from the computer's OU replace the normal user GPOs. In Merge mode, they are appended. This is used on shared lab machines and kiosk systems. Misconfiguration is a frequent cause of unexpected results.

### Refreshing and verifying

`gpupdate /force` reapplies all settings, which is slower but clear. `gpresult /r` shows a summary of applied GPOs. `gpresult /h path` writes a detailed HTML report. `Get-GPResultantSetOfPolicy` produces a similar report from PowerShell.

```cmd
gpupdate /force
gpresult /r
gpresult /h C:\Lab\gp.html
```

The report lists applied GPOs, filtered GPOs with reasons, and security groups.

### Creating a lab GPO

```powershell
New-GPO -Name "Lab Policy"
Set-GPLink -Name "Lab Policy" -Target "OU=LabClients,DC=lab,DC=example" -LinkEnabled Yes
Set-GPRegistryValue -Name "Lab Policy" -Key "HKCU\Software\Lab" -ValueName Enabled -Value 1 -Type DWord
```

Purpose: create a GPO, link it to a lab OU, and add a harmless registry setting. Prerequisites: domain rights. Output: confirmation objects from each cmdlet. Error handling: existing names or invalid OUs cause errors. Security: use a synthetic domain and a reversible setting. Code validation: `NOT_TESTED`.

## 5. Practical Examples

### Example 1 — List all GPOs in the lab domain

```powershell
Get-GPO -All | Select-Object DisplayName,Id,CreationTime | Format-Table -AutoSize
```

The Id is a GUID that uniquely identifies the GPO. `Get-GPO -Guid GUID` retrieves one object.

### Example 2 — Check which GPOs apply to the client

```cmd
gpresult /r
```

The report separates Computer Settings and User Settings and lists the GPOs applied in precedence order. Run it from the lab client.

### Example 3 — Force a refresh and export a report

```cmd
gpupdate /force
gpresult /h C:\Lab\gp-report.html
```

Open the HTML report in a browser on the lab host. Review the filtered section to see why a GPO did not apply.

### Example 4 — Export a GPO configuration

```powershell
Get-GPOReport -Name "Lab Policy" -ReportType Html -Path C:\Lab\lab-policy.html
```

Use `-ReportType Xml` for machine-readable output. Store reports with a timestamp.

### Example 5 — Test security filtering

```powershell
Set-GPPermissions -Name "Lab Policy" -TargetName "LabTeam" -TargetType Group -PermissionLevel GpoApply
gpupdate /force
gpresult /r
```

Run the refresh from a client whose user is in `LabTeam` and from one that is not. Compare results.

## 6. Output Format

Illustrative `gpresult /r` excerpt:

```text
COMPUTER SETTINGS
    CN=LABCLIENT,OU=LabClients,DC=lab,DC=example
    Last time Group Policy was applied: 11/27/2026 10:00:00 AM
    Applied Group Policy Objects:
        Lab Policy
        Default Domain Policy
```

Illustrative filtered entry:

```text
        Lab Policy  Filtering: Not applied (Empty)
```

"Empty" means the GPO had no applicable settings, while "Denied" indicates security filtering or another reason. All names are synthetic.

## 7. Common Errors

| Error | Cause | Fix |
|---|---|---|
| GPO does not apply | Not linked, filtered, or wrong OU | Check link, security filtering, and WMI filter |
| `gpupdate` reports access denied | Insufficient rights or network issue | Use an authorized account and check DC connectivity |
| Changes revert at next refresh | A higher-precedence GPO conflicts | Inspect precedence and enforced settings |
| Loopback produces unexpected user settings | Replace or Merge mode misunderstood | Verify mode on the computer GPO |
| WMI filter blocks all clients | Invalid or overly narrow query | Test the query with `Get-WmiObject` in the lab |
| Registry preference not visible | Wrong hive or policy vs preference | Check the GPO section and `gpresult` report |
| `Get-GPO` not recognized | RSAT missing | Install the Group Policy module |
| Slow logon | Many GPOs or network latency | Review the number of linked GPOs in the lab |

## 8. Troubleshooting

1. Confirm the GPO exists with `Get-GPO -All`.
2. Confirm it is linked to the correct container with `Get-GPLink`.
3. Check whether inheritance is blocked or the link is enforced.
4. Check security filtering and WMI filtering.
5. Run `gpupdate /force` on the lab client.
6. Run `gpresult /h` and read both applied and filtered sections.
7. Check the event log for Group Policy errors, as described in [[Windows-Event-Logs-Cheat-Sheet]].
8. Use `Get-GPOReport -ReportType Xml` for detailed comparison.
9. Record GPO name, GUID, link target, and client result.

## 9. Security Considerations

- Test in a lab OU before linking at domain level. A mistake can lock out users or disable services broadly.
- Use security filtering to limit a GPO to a lab group.
- Document enforced and blocked inheritance because they are easy to forget.
- Restrict who can create or edit GPOs; GPO modification is a powerful administrative capability.
- Avoid storing secrets in preferences. Some preference values have historically been readable by domain users.
- Review GPO changes through event logs and directory auditing.
- Do not use Group Policy to modify systems outside the authorized domain.
- Remove lab GPOs and links when the exercise ends.

## 10. Related Notes

- [[Active-Directory-Cheat-Sheet]] — OUs, domains, and group membership.
- [[Windows-Administration-Cheat-Sheet]] — local policy and service changes.
- [[Windows-Event-Logs-Cheat-Sheet]] — Group Policy event IDs.
- [[PowerShell-Cheat-Sheet]] — cmdlet syntax and object output.
- [[Sysinternals-Cheat-Sheet]] — checking the effect of policy on processes.

## 11. Backup, Restore, and Design Notes

A final point about timing: Group Policy refreshes in the background roughly every 90 minutes by default, with a randomized offset. `gpupdate /force` does not guarantee that every setting reapplies, because some settings apply only at startup or logon. When a lab result seems inconsistent, sign out and back in, or restart the client, before concluding that the GPO is broken.

A GPO is stored in two places: the directory object that defines linking and scope, and a file in the SYSVOL share that contains the actual settings. Both must be healthy for policy to apply. Replication of SYSVOL and directory partitions is therefore a prerequisite for consistent policy. In a single domain-controller lab this is simple; in a multi-site lab, replication delay is a common cause of confusing results.

Back up GPOs before significant changes. The Group Policy Management Console offers a backup and restore function. PowerShell can automate this with `Backup-GPO -Name "Lab Policy" -Path C:\Lab\GpoBackup`. Restore with `Restore-GPO` when a change must be rolled back. Store backups with a timestamp and a short description of the intended change.

Resultant Set of Policy is the set of settings that actually applies to a computer and user after all conflicts and filters are resolved. `gpresult` and `Get-GPResultantSetOfPolicy` both produce this view. Always verify the resultant set rather than assuming that a single GPO's settings took effect.

A few design rules keep a lab manageable. Put similar computers in the same OU. Link narrow GPOs at the OU that needs them. Avoid many GPOs at domain level. Use security filtering instead of creating duplicate GPOs for small groups. Document any enforced link or blocked inheritance because these modifiers override the normal order. Use descriptive GPO names that state purpose and scope.

Avoid configuring secrets in Group Policy Preferences. Some preference values have historically been readable by ordinary domain users, which makes them unsuitable for passwords. Use a dedicated secret management approach in real environments.

## References

- [Group Policy documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/deploy/group-policy-settings) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Group Policy PowerShell module](https://learn.microsoft.com/en-us/powershell/module/grouppolicy/) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [gpresult documentation](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpresult) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Group Policy processing order documentation](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/policy/group-policy-processing) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
- [Microsoft Security Compliance Toolkit](https://www.microsoft.com/en-us/download/details.aspx?id=55319) — Microsoft. Not directly fetched on 2026-11-27; treat the URL as UNVERIFIED until checked.
