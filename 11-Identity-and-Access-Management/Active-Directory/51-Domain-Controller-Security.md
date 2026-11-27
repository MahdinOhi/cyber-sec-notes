---
title: Domain Controller Security
module: Identity and Access Management
category: Active Directory - Security
difficulty: Advanced
tags:
  - active-directory
  - domain-controller
  - hardening
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft DC hardening
  - CISA AD secure
---

# Domain Controller Security

> [!info]+ Key idea
>
> A domain controller holds the directory database and issues authentication tickets. Hardening it means reducing its attack surface, restricting who can log on, protecting the database and backups, and monitoring security events closely.

## Introduction

Domain controllers are the most sensitive servers in an Active Directory forest. They host the directory database file `NTDS.dit`, run the Kerberos Key Distribution Center, and enforce policy. Compromise of a domain controller is compromise of the identity plane.

This note covers the architecture, attack surface, and defensive controls for domain controllers. It builds on [[05-Domain-Controllers-and-Global-Catalog]] and supports [[44-Domain-Administrator-Security]] and [[45-Tiered-Administration]].

> [!warning]+ Tier 0 asset
>
> Treat every domain controller and its backup as tier 0. Any account that can log on to a domain controller or restore its database holds domain-wide authority.

## What a Domain Controller Does

A domain controller provides several critical services.

- Directory service: answers LDAP queries and stores the directory database.
- Authentication: runs the KDC for Kerberos and validates NTLM responses through the Netlogon secure channel.
- Group Policy: serves policy files from the `SYSVOL` share.
- Replication: exchanges directory changes with other domain controllers.
- Flexible single master operations roles, abbreviated FSMO: perform special tasks such as issuing relative identifiers and managing the PDC emulator.
- Time service: the PDC emulator often acts as the authoritative time source for the domain.

Each service is an attack surface. Reducing unnecessary services and restricting network access are core hardening steps.

## Architecture and Files

### NTDS.dit

The directory database file `NTDS.dit` stores directory objects and password hashes. It is located by default in `%SystemRoot%\NTDS` on a domain controller. The file is protected by the system, and a running domain controller holds it open. Volume shadow copies can expose a copy, which is why backup security is critical.

### SYSVOL

The `SYSVOL` share holds Group Policy templates, scripts, and logon scripts. It replicates between domain controllers. An attacker who can write to `SYSVOL` can push a malicious script or policy. Protect share and NTFS permissions and monitor changes. See [[16-SYSVOL-and-Group-Policy]].

### Netlogon Secure Channel

Member servers and workstations maintain a secure channel with a domain controller. Netlogon uses this channel to validate credentials and to establish trust. Attacks that break or abuse the secure channel, such as those affecting Netlogon, are high impact. Keep systems patched.

## Attack Surface

### Excessive Logon Rights

Any account that can log on locally to a domain controller can potentially access the directory database or its backups. Restrict `Allow log on locally` to the minimum set of tier 0 accounts.

### Excessive Network Rights

Accounts with rights to modify the directory, Group Policy, or replication can act with domain-wide authority. See [[50-ACLs-and-DCSync-Rights]] for replication rights and [[48-Delegation-Models]] for delegated rights.

### Backup Exposure

A domain controller backup contains the directory database including secrets. A backup stored on an unprotected share or with weak encryption can be copied and analyzed offline. Protect backups as tier 0 assets.

### Unpatched Services

Vulnerabilities in directory, authentication, or replication services can lead to remote code execution. A well-known example is the PrintNightmare class of print spooler issues, which led to the recommendation to disable the print spooler on domain controllers.

### Weak Protocols

NTLM, LLMNR, and NetBIOS name resolution create relay and spoofing opportunities. Disable unnecessary legacy protocols on domain controllers where compatibility allows.

### Physical and Virtual Exposure

A domain controller running as a virtual machine inherits the security of the virtualization host. A compromised hypervisor can access the virtual disk containing `NTDS.dit`. Protect the virtualization plane as tier 0.

## Hardening Controls

### 1. Restrict Logon Rights

Use Group Policy to limit `Allow log on locally` on domain controllers to tier 0 administrative accounts. Deny network logon to domain controllers for lower-tier accounts.

```powershell
Get-ADGroupMember -Identity 'Domain Controllers' -Recursive |
  Select-Object Name, objectClass
```

Purpose: verify the computer accounts in the Domain Controllers group in the lab. Prerequisites: domain read rights. Expected output: a list of domain controller computer objects. Any user account here is suspicious.

### 2. Disable Unnecessary Services

Disable services not required on a domain controller. The print spooler is a common example.

```powershell
Get-Service -Name Spooler | Select-Object Name, Status, StartType
```

Purpose: check print spooler status on a lab domain controller. Prerequisites: local rights. Expected output: service name, status, and start type. If it is running and printing is not required, plan to stop and disable it through a controlled change. Limitation: disabling printing affects any workflow that relies on the domain controller as a print server; verify first.

### 3. Protect the Directory Database

Use BitLocker on the volume containing `NTDS.dit`. Restrict who can take backups. Store backups encrypted and isolated from general-purpose networks.

### 4. Enable Auditing

Enable advanced audit policy for directory service access, logon, account management, and policy change. Forward events to a central collector that tier 2 administrators cannot modify.

```powershell
auditpol /get /category:*
```

Purpose: list current audit categories on a lab domain controller. Prerequisites: local administrator rights. Expected output: a table of categories and subcategories with settings. Compare with the organization's audit baseline. Limitation: domain controller audit policy is often managed through Group Policy, so local settings may be overridden.

### 5. Patch and Maintain

Keep the operating system patched. Establish a controlled patch cycle for domain controllers and test updates in a lab that mirrors the production forest.

### 6. Network Segmentation

Restrict inbound network access to domain controllers to required protocols and trusted source networks. Use firewalls to limit replication endpoints to other domain controllers.

```mermaid
flowchart TD
    A["Internet and user network"] --> B["Firewall allows only required ports"]
    B --> C["Domain controller"]
    D["Other domain controllers"] --> E["Replication ports allowed"]
    E --> C
    C --> F["Audit events forwarded to collector"]
```

The diagram shows a segmented design. User networks reach only the authentication and directory ports they need. Replication ports are restricted to known domain controllers. Events flow to a collector that is protected from lower-tier modification.

## Monitoring Domain Controllers

Collect the following event sources centrally.

- Security log: events 4624, 4625, 4672, 4720, 4732, 4756, 4768, 4769, 4776, 5136.
- Directory service events for replication failures.
- Microsoft-Windows-NTLM/Operational for NTLM traffic.
- System log for service changes and time service errors.
- File and object access events for `SYSVOL` changes if enabled.

Build alerting around the following.

1. Logon by an account that is not a tier 0 administrator.
2. Changes to privileged groups.
3. Changes to the domain root ACL or AdminSDHolder.
4. Replication service ticket requests from non-domain-controller hosts.
5. Service installation or spooler activation on a domain controller.
6. Attempts to access `NTDS.dit` or volume shadow copies.

> [!important]+ Protect the log collector
>
> A collector that lower-tier administrators can modify is not useful evidence. Place the collector in tier 0 or in a separate security logging domain.

## Read-Only Domain Controllers

A read-only domain controller, abbreviated RODC, holds a filtered copy of the directory and does not store all secrets. It is useful in branch offices where physical security is weaker. Password replication policy controls which account secrets may be cached on the RODC.

Security benefits include the following.

- Secrets for sensitive accounts are not replicated to the RODC by default.
- A compromised RODC exposes only the secrets that were allowed to replicate.
- Credential caching can be revoked centrally.

RODCs introduce design complexity and must be planned carefully. Use a lab to understand password replication policy before deploying one.

## Backup and Recovery

A domain controller backup is a tier 0 asset.

1. Encrypt backups at rest and in transit.
2. Restrict restore rights to tier 0 administrators.
3. Store backups where a workstation compromise cannot reach them.
4. Test restores in an isolated lab.
5. Protect the backup service account from credential theft.

After a suspected domain compromise, a restore may reintroduce malicious changes if the backup predates detection but contains them already. Investigate before restoring.

## Incident Response

When a domain controller is suspected compromised, follow an ordered approach.

1. Preserve logs from all domain controllers, not only the suspected one.
2. Identify the account and host used in the initial access.
3. Check for directory changes, GPO changes, new accounts, and ACL changes.
4. Look for DCSync indicators as described in [[57-DCSync-and-DCShadow]].
5. Determine whether `NTDS.dit` or a backup was copied.
6. Isolate the domain controller if active malicious control is observed, following an approved procedure that considers authentication impact.
7. Rebuild from trusted media and restore directory data after validation.
8. Rotate credentials for exposed accounts, including `krbtgt` when domain-wide compromise is confirmed.

## Safe Lab Exercise

Build an isolated domain with one domain controller and a synthetic tier 0 account. Record the baseline logon rights and service state. Restrict `Allow log on locally` and verify a tier 2 synthetic account cannot log on. Check the print spooler state and stop it if not required. Enable advanced auditing and confirm events 4624, 4768, 4769, and 5136 appear after generating lab activity. Attempt a replication service ticket request from a lab workstation and confirm the event is visible. Review the backup location and confirm it is not on a general-purpose share. Record only synthetic names and observed event IDs.

## Summary

Domain controllers host the directory database, the KDC, Group Policy, and replication. Their attack surface includes logon rights, delegated rights, backup exposure, unnecessary services, weak protocols, and the virtualization layer. Harden them by restricting logon, disabling unneeded services, encrypting backups, enabling auditing, patching, and segmenting the network. Monitor tier 0 events centrally and prepare an incident response plan that rebuilds from trusted media.

## Advanced Operational Detail

Hardening a domain controller is an exercise in reducing both the number of administrative entry points and the value of what a compromised host exposes. Start with an inventory of services, logon rights, backup locations, and network reachability. Every control should be verified with a command or an event, because a policy that exists in a document but not in configuration provides no protection.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Collect Security events 4624, 4625, 4672, 4768, 4769, and 5136 from every domain controller. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Monitor the domain controller System log for service changes and unexpected restarts. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Forward the NTLM operational log and review NTLM use from unexpected hosts. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Compare the Domain Controllers group with the approved inventory on a regular schedule. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Collect file integrity events for SYSVOL and for the directory database location. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Preserve logs from all domain controllers, not only the suspected host. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. Identify the account and the source host used in the initial access. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Check for directory changes, Group Policy changes, new accounts, and ACL changes. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Look for replication indicators that suggest DCSync. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Determine whether NTDS.dit or a backup was copied. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Rebuild from trusted media and rotate privileged credentials after validation. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Treating a domain controller like an ordinary member server for patching and service configuration.

- Allowing tier 2 administrators to log on for convenience.

- Storing backups on a general-purpose file share.

- Ignoring the virtualization host that runs a domain controller.

- Assuming that disabling the print spooler has no compatibility impact anywhere.

- Using a log collector that lower-tier administrators can modify.


### Additional Lab Exercises

#### Exercise 1

Restrict logon rights in the lab and confirm a synthetic tier 2 account is denied. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Stop the print spooler on a lab domain controller and record the dependencies you discover. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Generate activity and confirm events 4768, 4769, and 5136 appear in the collected log set. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Domain Controller Hardening

To finish this topic, consolidate what has been covered into a reusable mental model for domain controller security. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. A domain controller hosts NTDS.dit, the KDC, DNS, Group Policy, and replication.

2. Each service is an attack surface and unnecessary services should be disabled.

3. Restricting logon rights limits who can reach the directory database.

4. Backups contain secrets and belong in tier 0 with encryption and restricted restore.

5. The virtualization host is part of the trust boundary for a virtualized domain controller.

6. Centralized logs must be protected from lower-tier modification.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Review local logon rights and confirm only tier 0 accounts are allowed.

2. Check the print spooler state and document any dependency before disabling it.

3. Confirm advanced audit subcategories are enabled on every domain controller.

4. Compare the Domain Controllers group with the approved inventory.

5. Verify backup location and encryption in the lab.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Preserve logs from all domain controllers before isolating a host.

2. Identify the account and source host used for initial access.

3. Check for directory, policy, account, and ACL changes.

4. Rebuild from trusted media rather than attempting in-place cleanup.

5. Rotate privileged credentials after the directory is restored.


### The Transferable Lesson

Domain controller security is the foundation of identity security. Hardening is not a single setting but a combination of reduced services, restricted access, protected backups, and verified logging. A gap in any one of those areas can undermine the others.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Logon Restriction

Setup. A deny logon right is configured for a lab workstation OU. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Attempt logon with a tier 0 account and review event 4625. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The boundary is enforced and recorded. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Service Reduction

Setup. The print spooler is running on a lab domain controller. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Stop it, record dependencies, and verify no required workflow breaks in the lab. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Reducing services shrinks the attack surface with measured impact. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Audit Coverage

Setup. Advanced audit subcategories are enabled. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Generate logon, ticket, and directory events and confirm all appear in the collected log set. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Coverage is proven by observed events rather than by policy statements. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Backup Review

Setup. A lab backup is stored on a shared folder. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Move it to an encrypted, restricted location and verify restore still works. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Backups contain secrets and require tier 0 protection. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for domain controller security, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [Microsoft: Domain Controller Hardening](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/securing-domain-controllers-against-attack) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Securing Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
- [Microsoft: Audit Policy Recommendations](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/advanced-security-audit-policy) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Read-Only Domain Controllers](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/rodc-planning) — Microsoft. Accessed 2026-11-27.
- [MS-DRSR: Directory Replication Service Remote Protocol](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-drsr/) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Domain Controller Compromise](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-27.
