---
title: Protected Users
module: Identity and Access Management
category: Active Directory - Security
difficulty: Intermediate
tags:
  - active-directory
  - privileged-access
  - authentication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-ADTS
  - Microsoft Protected Users
---

# Protected Users

> [!info]+ Key idea
>
> The Protected Users group applies stronger authentication rules to its members, including Kerberos AES, no NTLM, and no credential delegation. It reduces the value of stolen credentials but requires careful compatibility testing.

## Introduction

Protected Users is a domain security group introduced to make privileged accounts harder to abuse. Members receive additional protections automatically. There is no per-user setting to configure; membership triggers the behavior.

The group is designed for high-value accounts such as domain administrators and other tier 0 identities. It is not intended for all users, because the stricter rules can break legacy applications and some remote access scenarios.

This note explains what the group does, how it does it, and how to adopt it safely. It builds on [[44-Domain-Administrator-Security]] and supports the tiering model in [[45-Tiered-Administration]].

> [!warning]+ Test before broad deployment
>
> Adding an account to Protected Users changes authentication behavior immediately. Test with synthetic accounts in an isolated domain and verify every application the account uses before adding production administrators.

## What Membership Changes

Membership in Protected Users applies several controls. The exact behavior depends on the domain functional level and the client operating system.

1. NTLM is not used for authentication. Members authenticate with Kerberos where Kerberos is available.
2. Kerberos pre-authentication is required, and only strong encryption types are accepted. DES and RC4 are not used for the member's tickets; AES is preferred.
3. Credential delegation is disabled. This means constrained and unconstrained delegation do not produce a delegable credential for the member.
4. Kerberos ticket lifetime is limited. The ticket-granting ticket for a protected user is limited to four hours.
5. Cached credentials are not used offline for members on Windows 8.1 and newer. On older clients, behavior differs.
6. The account cannot be delegated through the `Delegation` tab, and it cannot use the `RunAs` command with network credentials in the same way as an ordinary account.

The practical effect is that common credential theft and reuse techniques become harder. A captured NTLM response is less likely because NTLM is not used. A stolen ticket has a short lifetime. A delegated credential is not available to a compromised server.

## Why These Controls Matter

Consider the attacks covered earlier in this chapter.

- Pass-the-Hash relies on NTLM. If the account cannot use NTLM, the hash is not useful for network authentication.
- Kerberoasting targets service tickets encrypted with weaker ciphers. Protected Users forces AES for the member's own tickets, which raises the cost of cracking.
- Delegation abuse relies on a server holding a forwardable ticket for the user. Protected Users blocks delegation of the member's credential.
- Golden ticket and ticket reuse rely on long-lived tickets and weak encryption. A four-hour ticket-granting ticket lifetime narrows the window.

> [!note]+ Not a complete defense
>
> Protected Users does not stop all attacks. A compromised machine where the account is logged on interactively may still expose tokens in memory. Use it with Credential Guard, tiering, and good detection.

## Requirements and Compatibility

Protected Users works best when the following conditions hold.

- The domain functional level is Windows Server 2012 R2 or higher for the full set of behaviors.
- Clients are Windows 8.1 or newer for the strongest controls, including cached credential restrictions.
- Applications use Kerberos and support AES encryption types.
- No application requires NTLM for the protected account.
- No workflow requires delegation of the protected account credential.

Common compatibility problems include the following.

- Legacy applications that call NTLM-only interfaces.
- Services that rely on constrained delegation using the privileged account.
- Scheduled tasks or services that run as the account and need network access to resources that only accept NTLM.
- Remote Desktop scenarios where the client caches credentials for offline use.
- Older operating systems that do not support all behaviors.

## Checking Domain Functional Level

```powershell
Get-ADDomain | Select-Object DomainFunctionalLevel, ForestFunctionalLevel
```

Purpose: read the functional levels of the lab domain. Prerequisites: the Active Directory module and domain read rights. Expected output: a numeric or named level. If the level is below Windows Server 2012 R2, upgrade the lab domain before relying on the full Protected Users behavior. This is a lab check only; changing functional levels in production is a major project.

## Adding an Account

```powershell
Add-ADGroupMember -Identity 'Protected Users' -Members 'LAB\Tier0Admin01'
```

Purpose: add a synthetic tier 0 account to Protected Users in the lab. Prerequisites: rights to modify the group and the account exists. Expected output: no output on success. Verify with `Get-ADGroupMember`. Common error: an access denied message means insufficient rights. Limitation: the change takes effect at next logon or ticket renewal. Do not add real production accounts without a test plan.

### Verifying Membership

```powershell
Get-ADGroupMember -Identity 'Protected Users' -Recursive |
  Select-Object Name, SamAccountName, objectClass
```

Purpose: list recursive members. Prerequisites: read rights. Expected output: a table of members. Check for nested groups that may add accounts unexpectedly.

## Observing the Behavior

### Kerberos Encryption Types

After adding an account and logging on again, inspect the ticket encryption type on a lab machine.

```powershell
klist
```

Purpose: list cached Kerberos tickets for the current logon session. Prerequisites: a domain-joined lab client and a logon after the account was protected. Expected output: ticket entries with encryption types. Look for AES-based types rather than RC4 or DES. If RC4 appears, check the account's `msDS-SupportedEncryptionTypes` attribute and the domain configuration. Do not paste real ticket data into notes.

```powershell
Get-ADUser -Identity 'Tier0Admin01' -Properties msDS-SupportedEncryptionTypes |
  Select-Object Name, msDS-SupportedEncryptionTypes
```

Purpose: inspect the supported encryption types attribute for a synthetic account. Prerequisites: domain read rights. Expected output: a numeric bitmask. A value that allows only AES supports the Protected Users model. A value including RC4 indicates a compatibility setting that may need review.

### NTLM Behavior

Attempt an NTLM-only authentication from a lab client using the protected account and confirm it fails or falls back to Kerberos. Use a lab resource that accepts only NTLM. Record the event 4625 result and the authentication package in the event details. This demonstrates the practical effect of the group.

### Ticket Lifetime

Use `klist` to view the ticket-granting ticket end time. For a protected account, the ticket-granting ticket should show a shorter lifetime bounded by the four-hour rule. Note that the observed lifetime depends on domain policy and client behavior; record what your lab shows rather than assuming a value.

## Detection and Monitoring

Monitor the following.

1. Any NTLM logon attempt by a protected account, from event 4624 or 4625 where the authentication package shows NTLM.
2. Failed logons from applications that cannot handle the stricter rules.
3. Changes to Protected Users membership, from directory change events.
4. Use of weaker encryption types in tickets for protected accounts.
5. Accounts added to the group that do not belong to tier 0.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 50 |
  Where-Object { $_.Message -match 'Tier0Admin01' } |
  Select-Object TimeCreated, Id, Message
```

Purpose: find failed logons for a synthetic protected account in the lab. Prerequisites: Security log access. Expected output: failure events with failure codes and authentication packages. A failure caused by NTLM restriction is diagnostic, not necessarily an attack. Correlate with the application that generated it.

## Relationship to Other Controls

Protected Users is one layer in a stack.

- Tiering decides which credentials exist and where they may be used. See [[45-Tiered-Administration]].
- Authentication silos add explicit machine and user grouping with policy. See [[47-Authentication-Policies-and-Silos]].
- Credential Guard protects hashes on endpoints.
- AdminSDHolder protects the access control lists of privileged accounts. See [[49-AdminSDHolder-and-Security-Descriptors]].
- Domain controller hardening protects the KDC and directory. See [[51-Domain-Controller-Security]].

> [!important]+ Compatibility first, then enforcement
>
> The safe sequence is to inventory privileged accounts, test them in a lab, deploy the group to a pilot, address failures, and then expand. Never add all administrators at once without testing.

## Incident Response Relevance

If a protected account is compromised, the attacker has a smaller set of options. NTLM-based lateral movement is blocked, delegation is unavailable, and tickets expire quickly. This narrows the investigation. Still rotate the account password, review logons on all tier 0 assets, and check for directory changes made with the account. The shorter ticket lifetime means that revoking tickets has a smaller residual window.

## Safe Lab Exercise

Use an isolated Windows domain with synthetic accounts. Confirm the domain functional level supports the full behavior. Create a synthetic tier 0 account and verify it can authenticate with Kerberos to a lab server. Add it to Protected Users and log on again. Run `klist` and record the encryption types and ticket end time. Attempt NTLM authentication to a lab-only resource that requires NTLM and record the result. Add a service that uses constrained delegation with the protected account and observe the delegation failure. Review event 4624 and 4625 entries to see the authentication package values. Document every compatibility issue you find and how you would resolve it. Use synthetic identities and do not connect the lab to a production network.

## Summary

Protected Users strengthens authentication for privileged accounts by disabling NTLM, requiring strong Kerberos encryption, blocking delegation, and limiting ticket lifetime. It is applied by group membership and works best on modern domains and clients. Compatibility testing is essential because legacy applications may fail. Use it as one layer within tiered administration, credential protection, and monitoring.

## Operational Details of Protection

The value of Protected Users comes from a fixed set of authentication behaviors triggered by group membership. Learn those behaviors as observable effects rather than as a list of names.

### Step-by-Step Detail

1. NTLM is not used by members where Kerberos is available, which removes many hash reuse paths.

2. Kerberos pre-authentication is required and strong encryption is used for tickets.

3. Delegation of the member's credential is disabled, which blocks many service impersonation paths.

4. The ticket-granting ticket lifetime is limited, narrowing the window for ticket theft.

5. Cached credentials are not used offline on modern clients, which changes remote work behavior.


### Practical Exercises in the Lab

#### Exercise 1

Add a synthetic account to Protected Users, log on again, and use klist to record encryption types and ticket end times.

#### Exercise 2

Attempt NTLM authentication to a lab-only resource that requires NTLM and record the result in event logs.

#### Exercise 3

Configure a service with constrained delegation using the protected account and observe the delegation failure, then document the application impact.

### Common Mistakes and Misconceptions

- Adding all administrators at once without compatibility testing.

- Assuming Protected Users replaces tiering or Credential Guard. It is one layer.

- Expecting offline cached logon to behave the same on older clients.

- Forgetting that scheduled tasks and services may rely on NTLM or delegation.

- Treating the group as a replacement for strong passwords.


### Case Study with Synthetic Accounts

A synthetic help desk account is added to Protected Users. A scheduled task that used NTLM to reach a legacy file server begins to fail. The team tests the dependency in the lab, moves the task to a dedicated service account with appropriate rights, and then re-adds the help desk account. The lesson is that compatibility failures are design signals, not reasons to abandon the control.

### Large-Scale and Advanced Considerations

Adopt Protected Users in phases. Inventory privileged accounts, test each application class, pilot with a small group, address failures, and expand. Keep a documented exception list with owners and expiry dates. Combine with authentication policies and silos for stronger machine restrictions. Monitor failed logons during rollout to detect compatibility problems early.

### Key Takeaways

Protected Users disables NTLM, requires strong Kerberos, blocks delegation, and limits ticket lifetime. Test compatibility before deployment. Use it with tiering, Credential Guard, and monitoring. Treat rollout failures as dependency discoveries.

## Worked Example: Observing the Protections

Add a synthetic account to Protected Users in the lab and log on again. Run klist and record the encryption types and the ticket end time. Compare with the same account before membership. Attempt NTLM authentication to a lab-only resource that accepts NTLM and record the result. Configure a service with constrained delegation using the protected account and observe that delegation fails. Each observation maps to a specific protection and makes the group's behavior concrete.

Review the domain functional level and client operating system before interpreting results. Some behaviors require a newer functional level or client. If an expected protection does not appear, check those prerequisites rather than assuming the group is ineffective. Document the version-dependent behavior observed in your lab.

Create a compatibility matrix with rows for file access, legacy application, service account, scheduled task, and remote access. Test each with a protected synthetic account. Record success or failure and the event that explains it. This matrix is the evidence base for a production rollout plan.

## Detailed Rollout Plan

Phase one inventories privileged accounts and their application dependencies. Phase two tests each dependency in the lab with a synthetic protected account. Phase three pilots a small group of administrators and monitors failed logons for compatibility problems. Phase four addresses failures by moving legacy workloads to dedicated service accounts with narrower rights. Phase five expands coverage and documents exceptions with owners and expiry dates.

Combine Protected Users with authentication policies and silos. The group fixes a set of authentication behaviors; silos restrict which machines can be used. Together they address both credential strength and location. Keep Credential Guard and LSA protection enabled on administrative workstations so that theft remains difficult even when the protocol protections apply.

## Incident Case: Blocked Delegation

A synthetic protected account is used for an administrative application that relies on constrained delegation. After membership, the delegation fails and the application reports an authentication error. The team investigates in the lab and confirms that Protected Users blocks delegation of the member credential. The application is moved to a dedicated service account with the required delegation and no interactive logon. The protected account remains protected. The case shows that compatibility failures often reveal an underlying design weakness rather than a problem with the control.

## Consolidating Protected Users

To finish this topic, consolidate what has been covered into a reusable mental model for the Protected Users group. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Membership applies stronger authentication behavior without per-user configuration.

2. NTLM is not used by members where Kerberos is available.

3. Kerberos pre-authentication is required and strong encryption is used.

4. Delegation of the member's credential is disabled.

5. Ticket-granting ticket lifetime is limited to narrow the theft window.

6. Offline cached credentials are restricted on modern clients.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Compare klist output before and after adding a synthetic account to the group.

2. Attempt NTLM authentication in the lab and record the result in event logs.

3. Test a service that relies on constrained delegation and document the failure.

4. Review event 4768 for pre-authentication type on the protected account.

5. Check domain functional level and client version before interpreting results.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Identify which application failed and why it needed the blocked behavior.

2. Move legacy workloads to a dedicated service account with narrower rights.

3. Keep the protected account protected rather than removing it from the group.

4. Review logons by the account for unexpected sources.

5. Rotate credentials if the account may have been exposed.


### The Transferable Lesson

Protected Users is a compact control with broad effects. Its failures are informative because they expose dependencies on weak authentication. Adopt it in phases, treat each failure as a design finding, and combine it with endpoint credential protection and location restrictions.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Before and After

Setup. A synthetic account is tested before and after membership in Protected Users. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Compare klist encryption types and ticket end times in both states. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Stronger encryption and a shorter ticket lifetime appear after membership. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: The Failed Delegation

Setup. An application relies on constrained delegation using the protected account. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Configure the delegation in the lab, add the account to the group, and observe the failure. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The group blocks delegation of the member credential as intended. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: The NTLM Test

Setup. A lab resource accepts only NTLM. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Attempt authentication with the protected account and review event 4625. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. NTLM use is blocked, which removes a common lateral movement path. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Phased Rollout

Setup. A rollout plan covers five application classes. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Test each class in the lab and record compatibility results with owners and expiry dates for exceptions. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The matrix becomes evidence for a safe production plan rather than a guess. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for Protected Users, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Protected Users Security Group](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/protected-users-security-group) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Protected Users group requirements](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/protected-users-security-group#requirements) — Microsoft. Accessed 2026-11-27.
- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [Microsoft: Kerberos encryption types](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understanding-kerberos-encryption-types) — Microsoft. Accessed 2026-11-27.
- [Microsoft: klist](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/klist) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
