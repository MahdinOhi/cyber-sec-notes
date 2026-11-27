---
title: Kerberoasting and AS-REP Roasting
module: Identity and Access Management
category: Active Directory - Attacks
difficulty: Advanced
tags:
  - active-directory
  - kerberos
  - credential-access
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 4120
  - MITRE ATT&CK T1558.003
---

# Kerberoasting and AS-REP Roasting

> [!info]+ Key idea
>
> Kerberoasting extracts service tickets encrypted with a service account password hash and guesses that password offline. AS-REP roasting targets accounts with pre-authentication disabled, whose initial response is encrypted with the account hash.

## Introduction

Both attacks turn Kerberos material into offline password guessing. They differ in which ticket or response they capture and in which account weakness they exploit. Kerberoasting targets service accounts with service principal names. AS-REP roasting targets user accounts that do not require pre-authentication.

Neither attack requires code execution on a domain controller. A domain user can request the relevant Kerberos material over the network, then test guesses offline. This makes the attacks common in penetration tests and real intrusions.

This note covers prerequisites, mechanism, protocol behavior, impact, indicators, detection sources, mitigations, incident response, and a safe lab exercise. It builds on the Kerberos sequence notes [[33-AS-REQ-and-AS-REP]], [[34-TGS-REQ-and-TGS-REP]], and [[27-Ticket-Encryption-and-Session-Keys]].

> [!warning]+ Authorized lab only
>
> Practice only in an isolated Windows domain with synthetic accounts. Never request or crack tickets in a production domain without written authorization.

## Kerberoasting

### Prerequisites

1. A domain user account, which can be a synthetic low-privilege account in a lab.
2. At least one service account with a service principal name, abbreviated SPN. See [[29-SPN]].
3. The service account password must be weak enough to guess offline.
4. A tool or script that can request service tickets and export them for offline testing.

No administrative rights are required to request a service ticket. That is what makes the attack accessible.

### Mechanism and Protocol Behavior

In Kerberos, a client requests a service ticket from the Key Distribution Center by sending a TGS-REQ. The KDC responds with a TGS-REP containing a service ticket. The service ticket is encrypted with the service account's long-term key, derived from its password. The client cannot read the ticket, but it can store it.

```mermaid
sequenceDiagram
    participant C as Attacker client
    participant K as KDC
    C->>K: TGS-REQ for a service SPN
    Note over K: Encrypt service ticket with service key
    K->>C: TGS-REP containing encrypted ticket
    Note over C: Save ticket and guess password offline
```

The diagram shows the protocol behavior. The attacker asks for a legitimate service ticket. The KDC encrypts part of the response with the service account key. The attacker then tests password guesses against that encrypted portion without further network traffic.

Why does this work? The service ticket contains data encrypted with a key derived from the service account password. If an attacker guesses the password, they can derive the same key and decrypt the ticket, which confirms the guess. The KDC cannot tell that the requester intends to guess offline.

### Impact

A successful guess yields the service account password. If that account is privileged, such as a member of Domain Administrators or a server local administrator, the attacker gains domain-wide or server-wide access. Service accounts are often over-privileged and have weak or stale passwords, which makes the attack effective.

### Indicators

- A single account requesting many different service tickets in a short time.
- TGS-REQ requests for service principal names the account has never used.
- Service tickets requested from a host that does not normally run the service.
- Event 4769 with unusual volume or unusual service names.
- Use of tools that enumerate SPNs through LDAP, visible as LDAP queries from an unexpected host.

### Detection Sources

1. Domain controller Security log event 4769, `A Kerberos service ticket was requested`. Look at the account name, service name, and client address.
2. Event 4768 for ticket-granting tickets that precede the requests.
3. Directory access logs for LDAP queries that enumerate accounts with `servicePrincipalName` set.
4. Sysmon process creation on the client for scripting tools and command interpreters.
5. Network sensors for LDAP and Kerberos traffic from unusual hosts.

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4769} -MaxEvents 200 |
  Group-Object { ($_.Message -split "`n" | Where-Object { $_ -match 'Account Name' }) } |
  Sort-Object Count -Descending |
  Select-Object Count, Name -First 10
```

Purpose: find accounts with high service ticket request volume in the lab. Prerequisites: audit logon events enabled and Security log access on a lab domain controller. Expected output: a table of counts and account strings. Error handling: message text varies by Windows version, so adjust the parse pattern if groups are empty. Limitation: grouping by raw message text is a rough method; use a SIEM for production analysis. Establish a baseline before treating volume as malicious.

### Mitigations

1. Use long, random, managed passwords for service accounts, at least 25 characters.
2. Use Group Managed Service Accounts, abbreviated gMSA, which provide automatic strong password rotation. See [[30-Service-Accounts-and-Workload-Identity]] by path text in the vault for the general pattern.
3. Remove unnecessary service principal names from privileged accounts.
4. Prefer AES encryption for service tickets by setting supported encryption types to AES only. RC4-based tickets are much faster to guess offline.
5. Add privileged accounts to Protected Users where compatible. See [[46-Protected-Users]].
6. Place service accounts in the appropriate tier and restrict their logon rights.
7. Monitor event 4769 for enumeration patterns.

> [!important]+ Password length is the decisive control
>
> Offline guessing cost grows with password entropy. A long random service account password makes Kerberoasting impractical. Encryption type changes help, but a weak password still falls.

### Incident Response

If Kerberoasting is suspected, identify the requesting account and host, list the service principal names requested, and determine which service accounts may be exposed. Rotate those service account passwords with long random values. Check for logons using the guessed accounts. Review the host for the tool that performed enumeration. Preserve event 4769 records before rotating.

### Safe Lab Exercise

In an isolated domain, create a synthetic service account with an SPN and a deliberately weak lab-only password. From a synthetic low-privilege user, request a service ticket using a standard Kerberos client command such as `klist get` after setting the SPN, or an appropriate lab tool. Export the ticket for offline testing using a maintained tool in the lab. Confirm that a guess of the weak password succeeds offline. Repeat with a long random password and observe that guessing is impractical. Review event 4769 on the domain controller. Then set the account to use AES only and repeat the observation. Use only synthetic accounts and never expose real tickets.

## AS-REP Roasting

### Prerequisites

1. A user account with the setting `Do not require Kerberos preauthentication` enabled.
2. Network access to the domain controller Kerberos port.
3. A tool that can send an AS-REQ and capture the AS-REP.

No prior authentication is required, which makes this attack usable from an unauthenticated position if the account is found.

### Mechanism and Protocol Behavior

Kerberos normally requires pre-authentication. The client sends an initial AS-REQ without pre-auth data, and the KDC responds with an error that tells the client to include a timestamp encrypted with the user's key. The client then sends a second AS-REQ with that encrypted timestamp. The KDC verifies it before issuing a ticket-granting ticket.

When pre-authentication is disabled, the KDC skips this check. An attacker can send an AS-REQ for the account and receive an AS-REP directly. Part of the AS-REP is encrypted with the user's key derived from the password. The attacker can guess the password offline.

```mermaid
sequenceDiagram
    participant A as Attacker
    participant K as KDC
    A->>K: AS-REQ for account with preauth disabled
    Note over K: No preauthentication check
    K->>A: AS-REP with data encrypted by user key
    Note over A: Guess password offline
```

The diagram shows the contrast with normal Kerberos. The KDC returns usable encrypted material before proving that the requester knows the password. Explain to a learner that disabling pre-authentication removes a protective step, not just a convenience.

### Impact

A successful guess yields the user's password. If the account is privileged, the attacker gains that account's access. Because the attack needs no prior authentication and no special rights, any account with pre-authentication disabled is exposed to anyone who can discover it.

### Indicators

- AS-REQ requests for accounts that do not normally authenticate from the source host.
- Event 4768 entries with pre-authentication type 0, indicating no pre-authentication.
- LDAP queries that search for accounts with the `DONT_REQ_PREAUTH` flag in `userAccountControl`.
- Repeated failed logons that do not match normal user behavior.

### Detection Sources

1. Domain controller event 4768 with pre-authentication type 0.
2. LDAP query logs from hosts enumerating `userAccountControl` values.
3. Sysmon process creation and network events on the requester.
4. Periodic directory audits for accounts with pre-authentication disabled.

```powershell
Get-ADUser -Filter {userAccountControl -band 4194304} -Properties userAccountControl |
  Select-Object Name, SamAccountName, userAccountControl
```

Purpose: find lab accounts with pre-authentication disabled. Prerequisites: domain read rights. Expected output: a table of accounts. The numeric value shown is the flag for `DONT_REQ_PREAUTH`; confirm the value in Microsoft documentation for your version. Limitation: a bitmask filter with `-band` may need adjustment depending on PowerShell version. Use the result as an audit list. Every result should have a documented reason.

### Mitigations

1. Require pre-authentication for every account. Remove the `DONT_REQ_PREAUTH` flag.
2. Use long, unique passwords.
3. Add accounts to Protected Users, which requires pre-authentication and strong encryption.
4. Monitor event 4768 for pre-authentication type 0.
5. Review `userAccountControl` flags regularly as part of privilege audits.
6. Keep domain controllers patched and log centrally.

### Incident Response

Identify accounts with pre-authentication disabled and determine whether they were targeted. Review event 4768 for AS-REQ from unexpected hosts. Enable pre-authentication immediately. Rotate passwords for any account whose AS-REP may have been captured. Check for logons with those accounts and investigate the requesting host.

### Safe Lab Exercise

In an isolated domain, create a synthetic user with a weak lab-only password and disable pre-authentication. From a lab workstation, send an AS-REQ using an appropriate tool and capture the AS-REP. Confirm offline guessing recovers the weak password. Re-enable pre-authentication and confirm the attack no longer yields an AS-REP with usable encrypted material. Review event 4768 before and after the change. Audit `userAccountControl` flags with the command above. Use only synthetic identities and keep all material in the lab.

## Comparison

| Property | Kerberoasting | AS-REP Roasting |
|---|---|---|
| Target | Service account with SPN | User with pre-authentication disabled |
| Kerberos message | TGS-REP | AS-REP |
| Prerequisite access | Domain user | Network access to KDC |
| Key used for encryption | Service account key | User account key |
| Main mitigation | Strong managed service passwords | Enable pre-authentication |

## Summary

Kerberoasting and AS-REP roasting convert Kerberos material into offline password guesses. Kerberoasting uses service tickets encrypted with service account keys. AS-REP roasting uses the initial response from accounts that skip pre-authentication. Both require no domain controller code execution. Strong managed passwords, AES-only encryption, pre-authentication, and monitoring of events 4768 and 4769 are the main defenses.

## Advanced Operational Detail

Both roasting attacks rely on weak password choices, but they reach different keys. Kerberoasting targets a service account key in a service ticket. AS-REP roasting targets a user key in the initial response. The defensive strategy differs slightly: managed service passwords address the first, while pre-authentication addresses the second. Both benefit from AES-only encryption and long passwords.

### Detection Engineering Notes

Build detection around observable facts rather than assumptions. The following sources are useful in the isolated lab. For each one, collect a baseline first, then generate the lab activity and confirm the expected record appears. Record the exact event text you observe, because field names differ between Windows versions.

1. Review event 4769 for accounts requesting many different service principal names. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

2. Review event 4768 for pre-authentication type zero, which indicates no pre-authentication. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

3. Monitor LDAP queries that enumerate accounts with servicePrincipalName set. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

4. Collect process creation events from workstations that run directory query tools. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.

5. Build a baseline of normal service ticket volume per account before writing alerts. Collect it centrally where possible and correlate it with the account and source host, not with the event alone.


### Incident Response Playbook

Use this playbook only in the lab. A real incident follows an approved organizational procedure with legal and communications involvement.

1. Identify the requesting account and the source host from ticket events. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

2. List the service principal names or accounts targeted. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

3. Determine which service or user passwords may be exposed. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

4. Rotate those passwords with long random values. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

5. Check for logons using the recovered accounts. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.

6. Investigate the requesting host for the enumeration tool. Preserve evidence before changing configuration, because a cleanup step can destroy the record that explains the attack.


### Common Mistakes and Misconceptions

- Assuming roasting requires domain administrator rights.

- Believing AES encryption makes a weak password safe.

- Ignoring accounts with pre-authentication disabled because they seem inactive.

- Treating a single high-volume event as proof without a baseline.

- Rotating one service password while leaving other over-privileged service accounts unchanged.

- Forgetting that service accounts often hold more privilege than expected.


### Additional Lab Exercises

#### Exercise 1

Create a synthetic service account with a weak lab password and an SPN, request a ticket, and demonstrate offline guessing in the lab. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 2

Enable pre-authentication on a synthetic account and confirm the AS-REP attack no longer yields usable material. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.

#### Exercise 3

Write a query that flags an account requesting more than an expected number of service tickets and test it against a baseline. Use only synthetic identities, keep captures inside the lab, and label any command output as illustrative unless you executed it yourself.


### Closing Perspective

The technique described in this note is one step in a chain. An attacker needs discovery, access, and a path to the target. Removing any one step breaks the chain. Defensive work is therefore layered: reduce what a low-privilege account can learn, protect credentials on endpoints, restrict where privileged identities can be used, and monitor for the anomalies that remain. Practice the entire chain in the lab so that the defensive controls are understood in context rather than as isolated settings.

## Consolidating Offline Guessing Attacks

To finish this topic, consolidate what has been covered into a reusable mental model for Kerberoasting and AS-REP roasting. The model has four parts: the mechanism, the evidence it leaves, the controls that stop it, and the recovery steps when it succeeds. Each part is useful on its own, but the value comes from moving between them during an investigation or a design review.

### Mechanism in Summary Form

The following statements capture the technical core. Read each one and explain it in your own words before moving on. If a statement cannot be explained clearly, return to the relevant section earlier in this note.

1. Kerberoasting targets service tickets encrypted with a service account key.

2. AS-REP roasting targets the initial response of accounts without pre-authentication.

3. Neither attack needs code execution on a domain controller.

4. Offline guessing cost depends on password entropy and encryption type.

5. Managed service accounts remove the weak-password problem for services.

6. Enabling pre-authentication removes the AS-REP roasting prerequisite.


### Evidence and Verification Checklist

Evidence is only useful when it is collected deliberately. The following checks turn the mechanism into observable facts. Run each one in the isolated lab, record what you see, and compare the result with the expected behavior described in this note. Do not assume a value from documentation alone; Windows versions differ in event text and field names.

1. Review event 4769 for accounts requesting many service principal names.

2. Review event 4768 for pre-authentication type zero.

3. Find lab accounts with the no-preauthentication flag set.

4. Review supported encryption types on service accounts.

5. Build a baseline of normal ticket volume before alerting.


### Response and Recovery Sequence

When the control fails, work in a fixed order. Preserve evidence first, because a cleanup action can overwrite the record that explains the incident. Identify the source and scope before removing access. Then restore configuration from a known baseline and verify that the system returns to the expected state. The sequence below is a teaching example; a real incident follows the organization's approved procedure.

1. Identify the requesting account and the source host.

2. Determine which passwords may have been exposed.

3. Rotate service or user passwords with long random values.

4. Enable pre-authentication on affected accounts.

5. Check for logons using recovered credentials.


### The Transferable Lesson

These attacks convert protocol material into password guesses. The protocol behaves correctly; the weakness is password choice and configuration. Strong managed credentials and correct pre-authentication settings remove the prerequisite, while event monitoring reveals the reconnaissance that precedes the attack.

Keep this model with the lab notes. Revisit it when studying related notes in this category, because the same four-part structure applies to most identity attacks and controls. The goal is not to memorize steps but to recognize the shape of a problem quickly and know which evidence to seek.

## Additional Worked Scenarios

The following scenarios apply the ideas in this note to small, complete problems. Each one uses the isolated lab and synthetic identities only. Work through them in order, because later scenarios build on the habits formed in earlier ones. Write down the evidence you collected and the decision you made; the written record is as valuable as the commands.

### Scenario 1: Weak Service Password

Setup. A synthetic service account has an SPN and a weak lab password. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Request a ticket and test guesses offline in the lab. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The weak password is recovered, showing the attack's dependence on entropy. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 2: Managed Password

Setup. The service account is replaced with a managed account pattern. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Repeat the request and confirm guessing is impractical. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. Removing the weak password removes the prerequisite. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 3: No Preauthentication

Setup. A synthetic account has pre-authentication disabled. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Capture the AS-REP and test guesses offline, then enable pre-authentication and repeat. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. The control removes the attack entirely. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### Scenario 4: Volume Baseline

Setup. Normal service ticket volume is recorded for a lab account. Before starting, record the current state as a baseline so that every change can be measured against it.

Action. Generate many requests and test a threshold alert against both states. Run the steps slowly and observe the system after each one rather than executing a batch and hoping for the best.

Result. A baseline turns a raw count into a useful detection. Compare what happened with what you predicted. If they differ, explain the difference using the mechanism described earlier in this note. A mismatch between prediction and observation is the best learning opportunity in the lab.

### How to Use These Scenarios

After completing all scenarios for offline guessing attacks, write a one-page summary that answers four questions. What was the mechanism? What evidence revealed it? Which control prevented or limited it? What would you do first in an incident? If you cannot answer a question without looking back, revisit that part of the note. The purpose is fluency, not memorization.

## References

- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [MITRE ATT&CK: Kerberoasting T1558.003](https://attack.mitre.org/techniques/T1558/003/) — MITRE. Accessed 2026-11-27.
- [Microsoft: Kerberos Preauthentication](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understanding-kerberos-preauthentication) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Audit Kerberos Authentication Service](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-kerberos-authentication-service) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Group Managed Service Accounts](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-managed-service-accounts/group-managed-service-accounts-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft: Kerberos encryption types](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understanding-kerberos-encryption-types) — Microsoft. Accessed 2026-11-27.
- [CISA: Securing Active Directory](https://www.cisa.gov/resources-tools/resources/securing-active-directory) — CISA. Accessed 2026-11-27.
