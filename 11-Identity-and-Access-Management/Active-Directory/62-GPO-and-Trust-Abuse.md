---
title: GPO and Trust Abuse
module: Identity and Access Management
category: Active Directory - Attacks
difficulty: Advanced
tags:
  - active-directory
  - group-policy
  - trusts
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-GPOL
  - MITRE ATT&CK T1484
---

# GPO and Trust Abuse

> [!info]+ Key idea
>
> An attacker with rights to edit a Group Policy Object can push settings to every machine in its scope, while trust relationships can provide paths between domains. Both convert administrative configuration into an attack path.

## Introduction

Group Policy and domain trusts are administrative mechanisms. Group Policy delivers configuration at scale. Trusts connect domains and forests so users and resources can interact. Both are useful and both can be abused.

GPO abuse gives an attacker a way to change many machines at once without touching each host. A malicious script, a local group membership change, or a disabled security setting can be deployed through policy and reapplied at every refresh.

Trust abuse focuses on the relationships between domains. Misconfigured or overly permissive trusts let an attacker move from a compromised domain into another domain or forest.

This note covers prerequisites, mechanism, protocol behavior, impact, indicators, detection sources, mitigations, incident response, and a safe lab exercise. It builds on [[40-GPO-Processing]], [[11-Trust-Relationships]], and [[49-AdminSDHolder-and-Security-Descriptors]].

> [!warning]+ Authorized lab only
>
> Practice only in an isolated Windows domain or forest you own. Never modify Group Policy or trust relationships in a production environment without written authorization.

## Part 1: GPO Abuse

### Prerequisites

1. A principal with rights to edit a GPO or modify its security filtering.
2. A GPO linked to a container with valuable targets.
3. A setting that creates an effect the attacker wants, such as a startup script, a restricted group change, or a security setting change.
4. Time for the policy to apply at refresh.

### Mechanism and Protocol Behavior

GPOs are stored partly in the directory as Group Policy Containers and partly in `SYSVOL` as Group Policy Templates. The client reads both during processing. An attacker who can edit either can change the settings that clients apply.

Common abuse options include the following.

- Adding a startup or logon script that runs attacker code.
- Using Restricted Groups to add the attacker to a privileged local group on every targeted machine.
- Disabling security settings such as auditing or firewall rules.
- Modifying security filtering so a malicious GPO applies to more objects.
- Changing a GPO link precedence so a malicious GPO wins conflicts.

```mermaid
flowchart TD
    A["Attacker has GPO edit rights"] --> B["Add malicious setting to GPO"]
    B --> C["GPO linked to target OU"]
    C --> D["Clients refresh policy"]
    D --> E["Malicious setting applied fleet-wide"]
    E --> F["Attacker gains persistence on targets"]
```

The diagram shows the GPO attack path. Explain to a learner that processing repeats, so the malicious setting is reapplied even if it is removed locally. This is what makes GPO persistence durable.

### Impact

A malicious GPO can disable defenses, create local administrators, run code, or collect data across every machine in scope. If the GPO is linked at domain level, the impact is domain-wide. If it is linked to a privileged OU, the impact can include tier 0 systems.

### Indicators

- A new GPO created by an unexpected account.
- Changes to GPO settings, links, or security filtering.
- New scripts in `SYSVOL` or changes to existing script files.
- A local privileged group gaining an unexpected member after policy refresh.
- Security settings changing without an approved change.
- GPO version numbers increasing without a corresponding change ticket.

### Detection Sources

1. Directory service change events for GPO object modifications. GPO settings are stored in the `cn=Policies` container; monitor event 5136 there.
2. File integrity monitoring on the `SYSVOL` share.
3. Security log events 4732 and 4756 for privileged group membership changes on targeted machines.
4. Client Group Policy operational events that show a new or modified GPO being applied.
5. Sysmon process creation for scripts launched from `SYSVOL` paths.
6. Change management records compared with observed GPO versions.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=5136} -MaxEvents 100 |
  Where-Object { $_.Message -match 'GroupPolicyContainer' } |
  Select-Object TimeCreated, Id, Message
```

Purpose: find GPO object changes in the lab. Prerequisites: directory service change auditing enabled. Expected output: event records with changed attributes. Error handling: adjust the match string for your version. Limitation: GPO settings stored in `SYSVOL` are not fully reflected in directory events, so monitor both sources.

## Part 2: Trust Abuse

### Prerequisites

1. A compromised account or host in one domain.
2. A trust relationship to another domain or forest.
3. Permissions or configuration that allow the attacker to cross the trust, such as SID history, privileged group membership across the trust, or weak trust settings.

### Mechanism and Protocol Behavior

A trust allows authentication to flow between domains. When a user in domain A accesses a resource in domain B, the referral and ticket flow cross the trust. If the trust is configured to allow certain identities to authenticate, an attacker who controls one of those identities may use it to reach the other domain.

Abuse scenarios include the following.

- An external trust with broad scope that allows access to a more sensitive domain.
- Exploitation of sid history or privileged groups that are trusted across a forest trust.
- Moving from a compromised child domain into the forest root through enterprise-wide groups.
- Using a one-way trust in the direction that favors the attacker.

```mermaid
flowchart TD
    A["Compromise in domain A"] --> B["Enumerate trust relationships"]
    B --> C["Identify permitted cross-domain identities"]
    C --> D["Authenticate into domain B"]
    D --> E["Escalate using cross-domain group rights"]
```

The diagram shows the trust abuse path. Explain to a learner that enumeration usually comes first: the attacker reads trust information with LDAP queries, then selects a path.

### Impact

Trust abuse can expand an incident from one domain to many. A compromised child domain can become a path to the forest root. A weak external trust can expose a partner domain. Impact depends on the trust direction and the rights granted across it.

### Indicators

- LDAP queries enumerating trust objects, often through `systemFlags` or the `TrustedDomain` class.
- Authentication events from accounts crossing a trust unexpectedly.
- New trust relationships or changes to trust attributes such as `trustDirection` or `trustType`.
- Use of accounts that are members of groups trusted across the forest.
- Service ticket requests with referral indicators from unusual hosts.

### Detection Sources

1. Directory change events for trust object modifications.
2. Domain controller events 4768 and 4769 showing referral tickets across trusts.
3. LDAP query monitoring for trust enumeration.
4. Network monitoring for cross-domain authentication from unexpected hosts.
5. Periodic inventory of trusts compared with an approved list.

```powershell
Get-ADTrust -Filter * |
  Select-Object Name, Direction, TrustType, ForestTransitive
```

Purpose: list trusts in the lab forest. Prerequisites: domain or forest read rights. Expected output: a table of trust names and properties. Compare with the approved inventory. Any unexpected trust deserves investigation. Limitation: trust properties vary by version; inspect all fields in your lab.

## Combined Attack Path

An attacker may combine both techniques. For example, GPO abuse in a child domain can disable security settings, and trust abuse can then use cross-domain group membership to reach the forest root. BloodHound Community Edition can reveal such paths in a lab by mapping group memberships and trust relationships.

```mermaid
flowchart TD
    A["Edit GPO in child domain"] --> B["Add attacker to local admins"]
    B --> C["Compromise child host with cross-domain rights"]
    C --> D["Use trust to reach forest root"]
    D --> E["Domain-wide compromise"]
```

This AD attack path diagram shows the combination. Explain to a learner that each step is a separate configuration weakness, and breaking any one step stops the path.

## Mitigations

### For GPO

1. Restrict who can create and edit GPOs and who can change links and filtering.
2. Monitor directory changes in the `Policies` container and file changes in `SYSVOL`.
3. Review GPO permission delegations quarterly.
4. Use a dedicated, protected account for GPO administration and place it in tier 0.
5. Limit script use in GPOs and review script contents.
6. Generate `gpresult` reports periodically and compare with the expected baseline.

### For Trusts

1. Inventory all trusts and justify each one.
2. Use selective authentication across forest trusts where appropriate.
3. Restrict membership in groups that are trusted across forests.
4. Disable SID history where not required.
5. Monitor trust changes and cross-domain authentication events.
6. Apply tiered administration consistently across trusted domains.

## Incident Response

If GPO abuse is suspected, preserve the GPO settings and `SYSVOL` files, identify the account that changed them from directory events, determine the scope from GPO links, and check targeted machines for the malicious setting. Remove or restore the GPO, then verify clients return to the expected state after refresh.

If trust abuse is suspected, preserve trust configuration and cross-domain authentication logs, identify the accounts that crossed the trust, and determine what rights they used. Remove malicious cross-domain group memberships and disable unnecessary trusts. Rotate credentials for affected accounts.

## Safe Lab Exercise

Use an isolated lab forest with two domains and synthetic accounts. For GPO abuse, grant a synthetic user rights to edit a lab GPO linked to a workstation OU, add a harmless startup script in `SYSVOL`, and confirm it runs after refresh. Detect the change through directory events and file monitoring. Restore the GPO and confirm the script stops. For trust abuse, enumerate the lab trust with PowerShell, identify a synthetic group with cross-domain rights, and authenticate across the trust using a synthetic account. Review events 4768 and 4769 for referral tickets. Remove the cross-domain membership and confirm access is denied. Use only synthetic identities and keep all outputs inside the lab.

## Summary

GPO abuse turns policy edit rights into fleet-wide change, including scripts and local group membership. Trust abuse turns domain relationships into paths between domains. Both are configuration abuses rather than software exploits. Defenses include strict edit rights, monitoring of `SYSVOL` and directory changes, trust inventories, selective authentication, and tiered administration. Practice only in an isolated lab forest.

## Advanced Operational Detail

Configuration mechanisms become attack paths when edit rights are too broad. Group Policy changes many machines at once, and trusts connect identity domains. Both require strict change control and monitoring because each step of an abuse path looks like normal administration.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Monitor event 5136 in the Policies container for GPO changes. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Monitor file integrity on the SYSVOL share for new or modified scripts. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Review directory changes for new trusts or changes to trust attributes. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Collect service ticket events that show referral traffic across trusts. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Use relationship mapping in the lab to reveal combined GPO and trust paths. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Preserve GPO settings and SYSVOL files for the affected policy. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Identify the account that changed the GPO from directory events. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Determine the scope of the GPO from its links and filtering. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Check targeted machines for the malicious setting and remove it. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. For trust abuse, preserve trust configuration and cross-domain authentication logs. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Remove malicious cross-domain memberships and disable unnecessary trusts. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Treating GPO editing rights as ordinary delegation.

- Monitoring only directory changes and ignoring SYSVOL files.

- Assuming a trust direction is safe without validating its configuration.

- Ignoring cross-domain group membership in reviews.

- Deploying a malicious script and assuming a local removal is sufficient, because policy reapplies.

- Practicing in a forest connected to production.


### Additional Lab Exercises

#### Exercise 1

Add a harmless startup script to a lab GPO and confirm it runs after refresh, then detect the change. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Enumerate the lab trust and authenticate across it with a synthetic account, reviewing referral ticket events. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Remove the cross-domain membership and confirm access is denied. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Configuration Abuse

To finish this topic, consolidate what has been covered into a reusable mental model for GPO and trust abuse. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Editing a GPO changes many machines at once, including scripts and local group membership.

2. Policy reapplies at refresh, so a malicious setting is persistent.

3. Trusts connect identity domains and allow authentication to cross boundaries.

4. Cross-domain group membership can turn a child domain compromise into a forest compromise.

5. Both mechanisms are normal administration, so abuse looks like legitimate configuration.

6. Detection relies on change monitoring and relationship mapping.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Monitor event 5136 in the Policies container for GPO changes.

2. Monitor file integrity on SYSVOL for new or modified scripts.

3. Review directory changes for new trusts or trust attribute changes.

4. Collect service ticket events that show referral traffic across trusts.

5. Use relationship mapping in the lab to reveal combined paths.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Preserve GPO settings and SYSVOL files before changing anything.

2. Identify the account that changed the GPO from directory events.

3. Determine the scope from GPO links and filtering.

4. Remove the malicious setting and verify clients return to the expected state.

5. For trust abuse, remove cross-domain memberships and disable unnecessary trusts.


### The Transferable Lesson

Configuration mechanisms are attractive to attackers because they scale. A single change can affect thousands of machines or connect two domains. Treat edit rights as privileged, monitor changes as security events, and keep an approved baseline for both policy and trust relationships.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Malicious Script

Setup. A lab GPO is edited to add a harmless startup script. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Refresh a client and confirm the script runs. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Policy delivers code at scale and reapplies it at every refresh. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Detect the Change

Setup. Directory auditing and file integrity monitoring are enabled. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Locate the GPO change event and the SYSVOL file change. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Both halves of the policy chain must be monitored. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Cross-Domain Path

Setup. A lab trust exists between two domains. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Enumerate the trust and authenticate with a synthetic account that has cross-domain rights. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Referral ticket events show the boundary being crossed. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Break the Path

Setup. The cross-domain membership is removed. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Repeat the authentication and confirm denial. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Removing one step breaks the combined attack path. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for configuration abuse, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [MS-GPOL: Group Policy: Core Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-gpol/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Group Policy Security](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/group-policy-security) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Active Directory Trusts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-trusts) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Selective Authentication](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/selective-authentication) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Domain or Tenant Policy Modification T1484](https://attack.mitre.org/techniques/T1484/) — MITRE. Accessed 2026-11-27.
- [BloodHound Community Edition](https://bloodhound.specterops.io/) — SpecterOps. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
