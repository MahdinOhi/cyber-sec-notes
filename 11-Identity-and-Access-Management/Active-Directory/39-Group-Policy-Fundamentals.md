---
title: Group Policy Fundamentals
module: Identity and Access Management
category: Active Directory - NTLM and GPO
difficulty: Beginner
tags:
  - active-directory
  - group-policy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-GPOL
---

# Group Policy Fundamentals

> [!info]+ Key idea
>
> Group Policy is the mechanism that applies configuration settings to users and computers in an Active Directory domain. It turns policy decisions into consistent settings across many machines through objects stored in the directory and replicated to domain controllers.

## Introduction

Group Policy is one of the main reasons organizations deploy Active Directory. It lets an administrator define a setting once and have it applied to many users and computers automatically. Settings range from password policy and security options to mapped drives, software installation, and script execution.

A Group Policy Object, abbreviated GPO, is a container of settings. GPOs are linked to Active Directory containers such as sites, domains, and organizational units. When a computer starts or a user logs on, the system determines which GPOs apply and processes their settings in a defined order.

This note introduces the building blocks. Later notes in this section cover processing order, inheritance and filtering, loopback processing, and troubleshooting. Those topics assume the vocabulary defined here.

> [!note]+ Policy versus preference
>
> Group Policy settings usually enforce a value and reapply it during refresh. Group Policy Preferences are a separate mechanism that can apply one-time settings such as mapped drives and local group changes. Preferences are not the same as enforced policy settings.

## Why Group Policy Exists

Before centralized policy, administrators configured each machine by hand. This did not scale and produced inconsistent security. Group Policy solves three problems.

1. Consistency: the same setting is applied to every machine in scope.
2. Automation: settings apply at startup, logon, and periodic refresh without administrator action.
3. Auditability: settings are stored in the directory and can be inventoried and reviewed.

The security value is large. Password policy, account lockout, audit policy, user rights, firewall rules, and service settings can all be managed centrally. A security baseline becomes a set of GPOs rather than a document that administrators hope someone follows.

## Core Components

### Group Policy Object

A GPO has two parts.

- Group Policy Container: an Active Directory object that holds metadata such as version information and the list of settings. It resides in the directory and replicates through normal directory replication.
- Group Policy Template: a folder in the `SYSVOL` share on domain controllers. It holds the actual setting files, including registry policy files, security settings, scripts, and administrative template data.

Both parts must be present and consistent. Replication problems between the directory and `SYSVOL` are a common cause of policy failures. See [[16-SYSVOL-and-Group-Policy]] for the underlying structure.

### Administrative Templates

Administrative templates are files with an `.admx` extension and companion language files with an `.adml` extension. They define the settings that appear in the Group Policy Management Editor. Windows ships with a large set of templates, and administrators can add templates for other products.

Each template setting typically maps to a registry value. When policy applies, the client writes that registry value. This is why many policy settings appear as registry changes on the client.

### Group Policy Management Console

The Group Policy Management Console, abbreviated GPMC, is the primary tool for creating, linking, and managing GPOs. It provides a view of the domain, sites, and organizational units with their linked GPOs. It also provides reporting and modeling tools that show which GPOs apply to a given user and computer.

### Organizational Units

An organizational unit, abbreviated OU, is a directory container used to organize users, computers, and other objects. GPOs link to OUs. The OU hierarchy is a key part of policy scope because settings flow down the tree from parent to child OUs. See [[04-Organizational-Units]] for the directory structure.

## Types of Settings

Group Policy covers many categories. Grouping them helps build a mental model.

- Software settings: install or remove software packages.
- Windows settings: scripts, security settings, and registry-based settings.
- Administrative templates: hundreds of registry-backed settings for the operating system and applications.
- Preferences: mapped drives, printers, local users and groups, scheduled tasks, and folder options.

Security settings are especially important. They include account policies, local policies, event log settings, restricted groups, system services, registry permissions, and file system permissions.

## Scope and Application

A GPO affects objects in the container to which it is linked and, by default, all child containers. If a GPO is linked to the domain, it applies to the whole domain. If linked to an OU, it applies to that OU and its child OUs.

Three questions determine whether a GPO applies to a given user or computer.

1. Is the GPO linked to a site, domain, or OU that contains the object?
2. Does the object have the permission to read and apply the GPO?
3. Do any filters exclude the object?

These questions lead into processing order, inheritance, security filtering, and WMI filtering, which are covered in later notes.

## The Processing Cycle

Policy applies at specific times.

1. At computer startup, computer configuration settings apply.
2. At user logon, user configuration settings apply.
3. During background refresh, the system re-applies policy at a default interval, typically every 90 minutes with a randomized offset.
4. On demand, an administrator can trigger a refresh with a command.

```mermaid
flowchart TD
    A["Computer starts"] --> B["Process computer configuration GPOs"]
    C["User logs on"] --> D["Process user configuration GPOs"]
    B --> E["Background refresh every 90 minutes"]
    D --> E
    E --> F["Reapply settings and report errors"]
```

The diagram shows that processing happens in stages and repeats. The repeat matters because a setting changed outside policy is corrected at the next refresh. It also means that a policy error may appear some time after the original change.

## Practical Commands

All commands below are for an isolated lab domain with synthetic accounts.

### Listing GPOs

```powershell
Get-GPO -All | Select-Object DisplayName, Id, CreationTime | Format-Table -AutoSize
```

Purpose: list all GPOs in the lab domain. Prerequisites: the Group Policy module installed and rights to read the domain. The command queries the domain and prints a table of names, identifiers, and creation times. Expected output: one row per GPO. If the command is not recognized, install the Remote Server Administration Tools or run it on a domain controller.

### Creating and Linking a GPO

```powershell
$gpo = New-GPO -Name 'LAB - Password Policy'
New-GPLink -Name 'LAB - Password Policy' -Target 'ou=Workstations,dc=lab,dc=local'
```

Purpose: create a GPO and link it to a lab OU. Prerequisites: a lab domain and an OU named `Workstations`. The first command creates the object; the second links it to the distinguished name of the target OU. Expected output: confirmation of the link. Replace the distinguished name with the one from your lab. Never run this against a production directory.

### Setting a Policy Value

```powershell
Set-GPRegistryValue -Name 'LAB - Password Policy' -Key 'HKLM\SOFTWARE\Policies\Example' -ValueName 'Enabled' -Type DWord -Value 1
```

Purpose: set a registry-backed policy value inside the GPO. Prerequisites: the GPO exists. The command writes a value into the registry policy file of the GPO rather than changing the local machine. Expected result: the value appears when the GPO is edited in the Group Policy Management Editor. Common error: an invalid registry key path causes a failure. Limitation: not every setting should be configured this way; prefer the editor for complex settings.

### Forcing a Refresh on a Client

```powershell
gpupdate /force
```

Purpose: trigger an immediate policy refresh on a lab client. Prerequisites: the client is domain joined and can reach a domain controller. Expected output: a message that computer policy and user policy were updated, or a warning that some settings require a restart or logoff. If access to a domain controller fails, check DNS and network connectivity.

### Viewing Applied Policy

```powershell
gpresult /h C:\lab\gpo-report.html
```

Purpose: generate an HTML report of policy applied to the current user and computer. Prerequisites: write access to the output path. Expected output: an HTML file that lists applied GPOs and settings. Open it in a browser to review. Do not place real user data into the report; use a synthetic lab account.

## Security Relevance

Group Policy is both a defense and an attack surface.

As a defense, it enforces baselines such as password policy, auditing, service hardening, and firewall rules. A well-designed set of GPOs raises the cost of an attack across the entire fleet.

As an attack surface, a GPO can be abused. An attacker with rights to modify a GPO can push settings that disable defenses, add an account to a privileged local group, or run a script. This is why GPO modification rights must be tightly controlled and monitored. See [[62-GPO-and-Trust-Abuse]] for the attack perspective.

> [!important]+ Protect the policy chain
>
> Anyone who can edit a GPO linked to a privileged OU can change the security posture of every machine in that OU. Treat GPO editing rights as highly privileged and audit changes to GPOs and `SYSVOL`.

## Relationship to Other Notes

Processing order is explained in [[40-GPO-Processing]]. Scope control through inheritance and filtering is in [[41-GPO-Inheritance-and-Filtering]]. Loopback behavior and precedence are in [[42-Loopback-Processing-and-Precedence]]. Diagnostic methods are in [[43-Group-Policy-Troubleshooting]]. The hands-on exercise is `Active-Directory/Labs/Group-Policy-Lab.md`. Directory storage is in [[16-SYSVOL-and-Group-Policy]] and OU structure is in [[04-Organizational-Units]].

## Summary

Group Policy applies configuration to users and computers through GPOs stored partly in the directory and partly in `SYSVOL`. It exists to make settings consistent, automatic, and auditable. Settings include administrative templates, security settings, scripts, and preferences. Processing happens at startup, logon, background refresh, and on demand. Because GPOs can change security posture across many machines, both the settings and the rights to edit them are high-value assets.

## Historical Context

Group Policy evolved from earlier Windows NT system policy mechanisms. The original approach wrote settings directly into the registry and was difficult to manage at scale. Group Policy introduced a structured object model, storage in the directory, and a processing engine on clients. Administrative templates made settings discoverable and describable, so an administrator could see what a setting did before enabling it.

The introduction of Group Policy Preferences expanded the range of tasks. Preferences could create local users, map drives, and set folder options without writing custom scripts. This convenience introduced a new risk: preferences could store credentials in policy files. Modern versions encrypt such values, and administrators should still avoid placing secrets in preferences because the encryption keys are widely known in some configurations.

## Administrative Template Internals

An administrative template file uses an XML-based format. It declares categories, settings, and the registry values each setting writes. Companion language files provide the display text. When a GPO is edited, the template data defines what appears in the console. When policy applies, the client reads the resulting registry policy files and writes the values.

This design explains several behaviors. A setting may appear in the console but not apply because the client lacks the corresponding template. A setting may be written to the registry but have no effect because the application does not read that registry value. A custom template can add settings for an application, but it must be deployed to the management machines and to clients that need to interpret it.

> [!note]+ Templates are not the settings themselves
>
> Templates describe settings. The GPO stores the chosen values. Removing a template from a client does not remove a value already written to the registry.

## Security Settings Engine

Security settings are processed by a different engine from registry administrative templates. They include account policies, local policies, restricted groups, system services, registry permissions, and file system permissions. The result is written into the local security configuration of the machine.

Account policy settings are special. Password and lockout policy for domain accounts are defined at domain level, not in an ordinary GPO applied to a workstation. Settings for local accounts on member machines are defined in the local security policy of those machines. This distinction causes frequent confusion. A learner should always ask whether a policy affects domain accounts or local accounts.

Restricted Groups deserves special attention. It can enforce membership of the built-in Administrators group on every targeted machine. On refresh, members not listed are removed. This is a strong control and a common source of unexpected behavior when an administrator adds a user locally and sees the user disappear.

## Preference Credentials

Group Policy Preferences once allowed administrators to embed credentials for tasks such as creating local accounts or mapping drives. The values were encrypted with a publicly documented key. An attacker who obtained the policy file from `SYSVOL` could decrypt the value. Modern guidance is to avoid storing credentials this way. Use Group Managed Service Accounts or a privileged access solution instead.

In a lab, search GPO files for the `cpassword` attribute to confirm that no sample policy contains a credential. Treat any result as a finding. Never place real credentials in a GPO, even in a lab.

## Detailed Lab Exercises

### Exercise A: Create and Edit a GPO

Create a GPO in the lab OU, open it in the Group Policy Management Editor, and locate a harmless administrative template setting under a lab-only key. Enable it, run `gpupdate /force` on the client, and read the registry value. Confirm that the console description matches the observed effect.

### Exercise B: Restricted Groups

Create a Restricted Groups policy in the lab that enforces membership of the local Administrators group on a lab workstation. Add a synthetic group. Add a different synthetic user locally, refresh policy, and observe the local addition removed. This demonstrates the enforcement behavior of the security settings engine.

### Exercise C: Preference Credential Check

Create a preference item in the lab that does not require a credential, then inspect the resulting XML file in `SYSVOL`. Confirm that no credential field is present. If you find a `cpassword` attribute in any lab GPO, remove the preference and use a managed service account pattern instead.

### Exercise D: Inventory Baseline

Generate a report of all GPOs in the lab and record their names, links, and versions. Save it as a baseline. Later labs will modify policy, and the baseline lets you identify what changed.

## Common Mistakes and Misconceptions

- A GPO is a script. A GPO is a container of settings; scripts are only one kind of setting.
- GPOs apply instantly. They apply at startup, logon, background refresh, or on demand.
- Computer settings need a user logon. They apply at startup regardless of which user logs on.
- All settings refresh the same way. Some require a restart or logoff.
- Preferences and policy settings are the same. Preferences are not enforced in the same way and support one-time application.
- A GPO linked to the domain always applies to every object. Filtering and blocking can exclude objects.

## Large-Scale Operation

A large environment benefits from a small number of well-named GPOs with clear purposes. Avoid a single GPO that configures unrelated settings, because a change to one setting affects everything else linked to it. Use a naming convention that identifies scope and function. Document the owner of each GPO.

Model changes before applying them. The Group Policy Management Console includes modeling and planning tools that predict which settings would apply to a user and computer combination. Use them for high-impact changes. Keep a lab OU that mirrors the production OU structure so that changes can be rehearsed.

## Summary of Key Takeaways

Group Policy delivers configuration through GPOs stored in the directory and in `SYSVOL`. Administrative templates describe registry-backed settings, while security settings use a separate engine. Preferences extend the range of tasks but must never carry credentials. Processing occurs at startup, logon, and refresh. Use a lab to observe each mechanism before applying it in an organization.

## Deeper Look at Group Policy Processing Stages

The client does not simply read a GPO and apply it. It performs a sequence of discovery and filtering steps. First it determines its site from its IP subnet through a directory lookup. Then it queries the domain for GPOs linked to the site, the domain, and each OU in its own location and the user's location. It reads GPO metadata to learn version numbers and decides whether a fresh copy of the policy files is needed.

Next it evaluates security filtering. The client checks whether the computer or user has both `Read` and `Apply group policy` on each GPO. If a WMI filter is attached, it runs the query. Only then does it sort the GPOs into processing order and read the files from `SYSVOL`. Errors at any stage produce a policy that does not apply, which is why troubleshooting follows the same sequence in reverse.

This explains a common observation. A GPO may appear in the Group Policy Management Console as linked to an OU but not appear in `gpresult`. The cause is usually filtering, not linking. Conversely, a GPO may appear in the report but a setting may not take effect because a later GPO overwrote it.

## Security Boundary Considerations

Group Policy is a configuration mechanism, not a security boundary by itself. A user with local administrative rights can often change a setting that policy wrote, at least until the next refresh. Policy reapplication provides correction, not prevention. For prevention, combine policy with technical controls that the user cannot alter, such as application control or hardened service configuration.

The same reasoning applies to the GPOs themselves. The ability to edit a GPO linked to a privileged OU is effectively a privileged right. A delegated administrator who can change a GPO can change the security posture of every machine in its scope. Treat GPO editing rights as part of the privileged access model.

## Reinforcing the Processing Model

A useful way to consolidate the basics is to follow one setting from creation to effect. An administrator selects a setting in the editor, the value is written into the Group Policy Container and the registry policy file in SYSVOL, the client discovers the GPO during processing, and the client writes the value to its local registry. Each step can fail independently. Knowing the steps makes both design and troubleshooting easier.

### Step-by-Step Detail

1. The editor writes the chosen value into the GPO rather than into the administrator's own machine.

2. The directory part of the GPO replicates through normal domain replication, while the SYSVOL part replicates through the file replication mechanism.

3. The client discovers the GPO by querying its site, domain, and OU path.

4. The client checks permissions and any WMI filter before reading the settings.

5. The client writes the value in processing order, so a later GPO can overwrite an earlier one.


### Practical Exercises in the Lab

#### Exercise 1

Create a GPO that sets a lab-only registry value, apply it, and read the value back. Change the value in the GPO and confirm a refresh updates the client.

#### Exercise 2

Disable a GPO link without deleting the GPO, refresh, and confirm the value is no longer managed. Re-enable the link and confirm the value returns.

#### Exercise 3

Use the modeling tool in the console to predict which GPOs would apply to a synthetic user and computer pair, then verify the prediction with gpresult.

### Common Mistakes and Misconceptions

- A GPO setting applies as soon as it is saved in the editor. It applies only when a client processes the GPO.

- Both parts of a GPO replicate together automatically. The directory and SYSVOL halves use different replication systems.

- A setting that appears in the registry must have come from Group Policy. Applications and users write registry values too.

- Removing a GPO link removes the setting from the client immediately. The value may remain until another GPO writes it or a refresh corrects it.

- The Group Policy Management Console shows the effective result for a single machine. Modeling and gpresult are needed for that.


### Case Study with Synthetic Accounts

A synthetic organization links a GPO at the domain root that sets a harmless lab value. A second GPO linked to a workstation OU sets a different value. An administrator expects the domain value to win because it was created first. The observed value comes from the OU GPO. Reviewing the processing order explains the result: OU GPOs are processed after domain GPOs, and later values win. The lesson is that creation time has no effect on precedence.

### Large-Scale and Advanced Considerations

In a large environment, GPOs should be few, clearly named, and owned by a documented team. Model high-impact changes before linking them. Maintain a lab OU that mirrors production structure so that changes can be rehearsed. Review GPO permissions quarterly and remove stale trustees. Monitor changes to the Policies container and to SYSVOL files, because both are part of the policy chain.

### Key Takeaways

Follow a setting from the editor to the client registry. Discovery, filtering, ordering, and application are separate stages. The directory and SYSVOL halves must both replicate. Later processing wins conflicts, and modeling plus gpresult reveal the effective result.

## References

- [MS-GPOL: Group Policy: Core Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gpol/) — Microsoft. Accessed 2026-11-27.
- [Group Policy Overview](https://learn.microsoft.com/en-us/windows-server/administration/windows-server-update-services/deploy/group-policy) — Microsoft Learn. Accessed 2026-11-27.
- [Group Policy Management Console](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/gpmc) — Microsoft. Accessed 2026-11-27.
- [Group Policy Preferences](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/policy/group-policy-preferences) — Microsoft. Accessed 2026-11-27.
- [Windows Security Policy Settings](https://learn.microsoft.com/en-us/windows/security/threat-protection/security-policy-settings/) — Microsoft. Accessed 2026-11-27.
- [CISA: Microsoft Windows Group Policy](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
- [Microsoft: SYSVOL](https://learn.microsoft.com/en-us/windows-server/storage/dfs-replication/dfsr-overview) — Microsoft. Accessed 2026-11-27.
