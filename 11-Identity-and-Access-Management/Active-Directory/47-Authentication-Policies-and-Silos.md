---
title: Authentication Policies and Silos
module: Identity and Access Management
category: Active Directory - Security
difficulty: Advanced
tags:
  - active-directory
  - privileged-access
  - kerberos
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MS-ADTS
  - Microsoft auth policies
---

# Authentication Policies and Silos

> [!info]+ Key idea
>
> Authentication policies and silos restrict which accounts can authenticate to which machines and under what conditions. They enforce tiered administration at the Kerberos Key Distribution Center rather than only at the endpoint.

## Introduction

Group Policy logon restrictions are enforced on the machine being accessed. That is useful, but an attacker with local control of a machine might bypass local settings. Authentication policies and authentication silos move the decision to the domain controller, which is a more trusted location.

An authentication silo is a grouping of user accounts and computer accounts that belong together. An authentication policy defines rules such as allowed encryption types, allowed authentication methods, ticket lifetimes, and whether the policy applies to users or services. When a silo has a policy assigned, the Key Distribution Center, abbreviated KDC, enforces those rules during ticket issuance.

This note builds on [[45-Tiered-Administration]] and [[46-Protected-Users]]. It is advanced because a mistake in policy can lock administrators out of the domain.

> [!warning]+ Use a lab and a break-glass account
>
> Configure authentication policies only in an isolated domain first. Keep a break-glass account that is not in any silo so you can recover from a mistaken policy. Test every change from a synthetic account before applying it to real administrators.

## Components

### Authentication Silo

A silo is an Active Directory object that contains user and computer accounts. Membership expresses the idea that these accounts form a trust boundary. For example, a tier 0 silo could contain domain controllers, tier 0 administrative accounts, and a privileged access workstation.

### Authentication Policy

A policy defines the rules. Separate policies exist for user accounts and service accounts. Common settings include the following.

- Allowed encryption types for tickets.
- Whether NTLM is allowed.
- Ticket-granting ticket lifetime.
- Service ticket lifetime.
- Whether the account can authenticate from certain machines.
- Conditions that must be met, such as membership of a specific computer silo.

### Authentication Policy Silo

The policy silo object links users, computers, and policies. When a user and a computer are both members of the same policy silo, and the user has an authentication policy assigned, the KDC enforces the policy during authentication.

### Service Authentication Policy

A separate policy type can be assigned to service accounts. This allows an organization to enforce different rules for accounts that run services, such as restricting which hosts can obtain a ticket for the service.

## How Enforcement Works

When a user requests a ticket, the KDC checks the user's account, the computer account making the request, and the silo memberships. If a policy applies, the KDC issues a ticket only if the conditions are met. The decision happens before the ticket exists, so a blocked authentication never reaches the target service.

```mermaid
flowchart TD
    A["User requests ticket from KDC"] --> B{"User in policy silo?"}
    B -->|no| C["Issue ticket under normal policy"]
    B -->|yes| D{"Computer allowed by policy?"}
    D -->|no| E["Deny ticket issuance"]
    D -->|yes| F{"Encryption and lifetime rules met?"}
    F -->|no| E
    F -->|yes| G["Issue ticket with policy settings"]
```

The diagram shows the KDC decision path. Explain to a learner that the key difference from Group Policy is where the check happens: at ticket issuance, not at the target machine. This makes the control harder for an attacker on a compromised host to bypass.

## Typical Design

A common design mirrors the tier model.

- Tier 0 silo contains domain controllers, tier 0 administrative accounts, and privileged access workstations. Its policy requires AES encryption, denies NTLM, and restricts source machines to the silo.
- Tier 1 silo contains server administrative accounts and the management hosts used to reach servers.
- Tier 2 silo contains workstation administrative accounts and the help desk workstations.

Each silo has a user authentication policy with appropriate rules. Service accounts that need special handling get a service authentication policy.

> [!note]+ Silo membership is not an allowlist by itself
>
> Simply placing accounts in a silo does not block anything. The policy must be assigned to the user account and the silo enforcement must be configured. Verify with the Active Directory module in the lab.

## Practical Configuration in a Lab

### Creating a Silo

```powershell
New-ADAuthenticationPolicySilo -Name 'LAB Tier 0 Silo' -UserAuthenticationPolicy 'LAB Tier 0 User Policy' -ComputerAuthenticationPolicy 'LAB Tier 0 Computer Policy' -ServiceAuthenticationPolicy 'LAB Tier 0 Service Policy' -ProtectedFromAccidentalDeletion
```

Purpose: create an authentication policy silo in the lab. Prerequisites: the Active Directory module, domain controller access, and the referenced policies must already exist. Expected output: the new silo object. Common error: referencing a policy that does not exist causes the command to fail. Create policies first. Limitation: exact parameter names can vary between Windows Server versions; confirm with `Get-Help New-ADAuthenticationPolicySilo` in your lab.

### Creating a User Authentication Policy

```powershell
New-ADAuthenticationPolicy -Name 'LAB Tier 0 User Policy' `
  -UserAllowedToAuthenticateFrom 'LAB\LAB Tier 0 Silo' `
  -UserTGTLifetimeMins 240
```

Purpose: define a policy that limits tier 0 users to authenticate from computers in the silo and sets a four-hour ticket-granting ticket lifetime. Prerequisites: the silo object exists. Expected output: the policy object. Error handling: if the silo is missing, the command fails. Verify with `Get-ADAuthenticationPolicy`. Do not apply this to production accounts without a recovery account outside the silo.

### Adding Accounts to a Silo

```powershell
Add-ADAuthenticationPolicySiloMember -Identity 'LAB Tier 0 Silo' -Members 'LAB\Tier0Admin01','LAB\PAW01$'
```

Purpose: add a synthetic user and a lab workstation computer account to the silo. Prerequisites: both objects exist. Expected output: no output on success. Verify membership with `Get-ADAuthenticationPolicySilo -Identity 'LAB Tier 0 Silo' -Properties Members`.

### Assigning the Policy to a User

```powershell
Set-ADUser -Identity 'Tier0Admin01' -AuthenticationPolicy 'LAB Tier 0 User Policy' -AuthenticationPolicySilo 'LAB Tier 0 Silo'
```

Purpose: bind the synthetic account to the policy and silo. Prerequisites: policy and silo exist. Expected output: no output on success. After this, the account authenticates under the policy rules. Common error: a typo in the policy name causes a directory object not found error. Limitation: changes take effect at next logon or ticket request.

## Observing Enforcement

After configuration, authenticate from an approved machine and from an unapproved machine. On the approved machine, a ticket should be issued. On the unapproved machine, the KDC should deny the request.

```powershell
klist purge
klist get krbtgt
```

Purpose: clear cached tickets and request a fresh ticket-granting ticket on a lab machine. Prerequisites: a logon session for the synthetic account. Expected output: `klist purge` clears tickets; `klist get` requests a new ticket or returns an error if denied. Error handling: a denial confirms the policy is working. Document the exact error text from your lab rather than inventing output.

On the domain controller, the Security log records Kerberos ticket requests. Event ID 4768 records a ticket-granting ticket request, and event ID 4769 records a service ticket request. Failed requests appear as audit failures.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4768} -MaxEvents 20 |
  Select-Object TimeCreated, Id, Message
```

Purpose: list recent ticket-granting ticket events on a lab domain controller. Prerequisites: audit logon events enabled. Expected output: event records with account names and result codes. Compare successful and failed requests from the two lab machines.

## Relationship to Protected Users

Protected Users applies a fixed set of stronger behaviors to all members. Authentication policies allow custom rules per account or per group. The two can be combined, but the settings must be consistent. If Protected Users blocks NTLM and a policy also blocks NTLM, the result is clear. If a policy attempts to allow a weaker encryption type that Protected Users rejects, the stricter behavior wins. Document the combined effect in a lab test matrix.

## Detection and Monitoring

1. Monitor failed Kerberos events 4768 and 4769 with result codes that indicate policy denial.
2. Alert on authentication policy or silo membership changes.
3. Review account attributes `msDS-AuthenticationPolicy` and `msDS-AuthenticationPolicySilo` for privileged accounts.
4. Check that all domain controllers have current policy information; replication delays can cause inconsistent enforcement.
5. Look for attempts to authenticate tier 0 accounts from non-silo machines.

## Incident Response Value

If a tier 0 account is used from an unexpected machine, the authentication policy should have blocked ticket issuance. If a ticket was issued, investigate whether the source machine was in the silo or whether policy replication failed. Preserve domain controller Security logs and the silo configuration at the time of the incident. Recovery may require removing a compromised machine from the silo and forcing ticket purge across tier 0 assets.

## Common Mistakes

- Locking out the only administrative account by placing it in a strict silo with no recovery path.
- Forgetting to include domain controllers or privileged workstations in the silo.
- Applying a service authentication policy to a user account by mistake.
- Assuming silo membership alone enforces restrictions.
- Testing only from approved machines, never verifying the denial path.
- Overlooking replication delays to additional domain controllers.

## Safe Lab Exercise

Build an isolated domain with one domain controller, a synthetic tier 0 administrative account, one privileged lab workstation, and one ordinary lab workstation. Create a tier 0 authentication policy silo and policies following the commands in this note. Add the synthetic account and privileged workstation to the silo and assign the policy. Purge tickets and request a ticket from the privileged workstation, then from the ordinary workstation. Confirm success in the first case and denial in the second. Review events 4768 and 4769 on the domain controller to see both outcomes. Keep a synthetic break-glass account outside the silo for recovery. Record only synthetic names and the exact event text you observe.

## Summary

Authentication policies and silos enforce access rules at the KDC during ticket issuance. A silo groups users and computers; a policy defines encryption, lifetime, and source restrictions. They enforce tiered administration more strongly than endpoint-only controls. Because mistakes can lock out administrators, build in a lab, keep a break-glass account, test both allow and deny paths, and monitor policy membership changes.

## Policy Design and Recovery

Authentication policies move the enforcement point to the Key Distribution Center. That gives a stronger control than endpoint settings, but it also means a mistake can prevent all administrative access. Design and recovery planning come before configuration.

### Step-by-Step Detail

1. Define a silo that groups administrative accounts, their management hosts, and domain controllers.

2. Create a user authentication policy with source restrictions and a ticket lifetime.

3. Create separate policies for service accounts where needed.

4. Assign the policy to the user and add both user and computer to the silo.

5. Test allow and deny paths from a lab machine inside and outside the silo.


### Practical Exercises in the Lab

#### Exercise 1

Create a lab silo and policy, then authenticate from an approved machine and confirm a ticket is issued.

#### Exercise 2

Attempt authentication from an unapproved machine and confirm the denial, reviewing events 4768 and 4769.

#### Exercise 3

Purge tickets with klist and document the exact denial text observed in your lab rather than assuming a value.

### Common Mistakes and Misconceptions

- Assuming silo membership alone enforces restrictions. The policy must be assigned.

- Placing the only administrative account in a strict silo with no recovery path.

- Applying a service authentication policy to a user account.

- Testing only the allowed path and never verifying denial.

- Forgetting that replication delays can cause inconsistent enforcement across domain controllers.


### Case Study with Synthetic Accounts

A synthetic organization places its only tier 0 account in a silo that excludes the domain controllers. Ticket issuance fails and no administrator can recover access. The lab exercise demonstrates why a break-glass account outside all silos is mandatory. Recovery uses that account to correct the silo membership, after which administrative access returns.

### Large-Scale and Advanced Considerations

Use silos to enforce tier boundaries at the KDC. Keep a break-glass account outside every silo and protect it with separate controls. Document each policy with its allowed sources and ticket lifetime. Verify replication before relying on enforcement. Include silo membership in privileged access reviews and monitor policy changes.

### Key Takeaways

Silos group accounts and machines; policies define ticket rules enforced by the KDC. Always keep a recovery account. Test both allow and deny paths. Monitor 4768 and 4769 and review silo membership regularly.

## Worked Example: Allow and Deny Paths

Create a tier 0 silo in the lab with a synthetic administrative account, a privileged workstation computer account, and the domain controller. Create a user authentication policy with a source restriction and a four-hour ticket-granting ticket lifetime. Assign the policy to the synthetic user and add both user and computer to the silo. Keep a break-glass account outside every silo.

Test the allow path. Purge tickets with klist on the privileged workstation and request a fresh ticket. Confirm success and record the encryption type and end time. Review event 4768 on the domain controller. Test the deny path from an ordinary lab workstation that is not in the silo. Purge tickets and attempt the same request. Confirm denial and record the exact event result observed in your lab.

Now break the configuration deliberately. Remove the domain controller from the silo and confirm the behavior changes. Restore it with the break-glass account. This exercise demonstrates why recovery planning comes before enforcement. Never run this scenario outside the lab.

## Detailed Design Considerations

Decide which accounts and machines belong together based on the tier model. A silo should contain the administrative accounts, their management hosts, and the infrastructure they manage. Keep the membership small so that the policy is predictable. Separate user and service policies. A service account that runs on one host needs different rules from an interactive administrator.

Document each policy with its allowed sources, encryption requirements, and ticket lifetime. Verify replication to all domain controllers before relying on enforcement, because a stale domain controller may apply older rules. Include silo membership in privileged access reviews and alert on changes. Monitor event 4768 for denials that indicate a legitimate host was left out of the silo.

## Incident Case: Lockout by Policy

A synthetic organization configures a strict silo and places its only administrative account inside it but forgets to add the domain controller computer account. Ticket issuance fails and no administrator can log on. The break-glass account, kept outside all silos, restores the membership. The review adds a pre-deployment checklist that verifies allow and deny paths and confirms the recovery account can still authenticate. The case is a direct illustration of why enforcement changes require rehearsal.

## Consolidating Authentication Silos

To finish this topic, consolidate what has been covered into a reusable mental model for authentication policies and silos. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. A silo groups administrative users, their machines, and the infrastructure they manage.

2. A policy defines encryption, lifetime, and source restrictions enforced by the KDC.

3. Silos alone do not enforce anything; the policy must be assigned to the user.

4. Separate policies exist for user and service accounts.

5. A break-glass account outside all silos is required for recovery.

6. Replication must be healthy before enforcement can be trusted across domain controllers.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Confirm a ticket is issued from an approved lab machine inside the silo.

2. Confirm denial from an unapproved machine and record the exact event result.

3. Verify the assigned policy and silo attributes on the synthetic user.

4. Check replication health before relying on enforcement.

5. Test the break-glass account after each policy change.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Use the break-glass account to correct the silo membership or policy assignment.

2. Purge tickets from affected hosts after the change.

3. Review events 4768 and 4769 to confirm the new behavior.

4. Document the approved sources and lifetime for the policy.

5. Expand the checklist to include the domain controller computer account.


### The Transferable Lesson

Moving enforcement to the KDC makes a control stronger and more dangerous. A mistake affects ticket issuance everywhere at once. Rehearse every change in the lab, keep a recovery path, and verify both allow and deny behavior before relying on the policy.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Allowed Source

Setup. A tier 0 silo contains an account, a management host, and the domain controller. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Purge tickets on the management host and request a fresh ticket. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Ticket issuance succeeds because the policy conditions are met. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Denied Source

Setup. An ordinary lab workstation is outside the silo. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Purge tickets there and attempt the same request. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The KDC denies issuance, enforcing the tier boundary at ticket time. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: Recovery Account

Setup. The domain controller is accidentally removed from the silo. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Use the break-glass account outside all silos to restore membership. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Recovery is possible because a path was reserved before enforcement. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Replication Check

Setup. Two domain controllers serve the lab domain. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Verify policy replication before testing enforcement on the second controller. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Inconsistent policy information would otherwise produce different results per host. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for authentication silos, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [MS-ADTS: Active Directory Technical Specification](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-adts/) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Authentication Policies and Authentication Silos](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/authentication-policies-and-authentication-silos) — Microsoft. Accessed 2026-11-27.
- [Microsoft: AD Authentication Policy cmdlets](https://learn.microsoft.com/en-us/powershell/module/activedirectory/new-adauthenticationpolicy) — Microsoft. Accessed 2026-11-27.
- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [Microsoft: Audit Kerberos Authentication Service](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-kerberos-authentication-service) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Protected Users Security Group](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/protected-users-security-group) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
