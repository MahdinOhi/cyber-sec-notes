---
title: Golden and Silver Ticket
module: Identity and Access Management
category: Privileged Access Management
difficulty: advanced
tags:
  - privileged-access-management
  - golden-ticket
  - silver-ticket
  - kerberos
  - attack
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - MITRE ATT&CK
  - Microsoft Learn
  - IETF RFC 4120
---

# Golden and Silver Ticket

> [!info]+ Key idea
>
> A Golden Ticket is a forged ticket-granting ticket signed with the KRBTGT account key, giving an attacker domain-wide access. A Silver Ticket is a forged service ticket signed with a service account key, giving access to one service. Both turn a stolen key into long-lived, legitimate-looking access.

> [!warning]+ Authorized practice only
>
> This note explains forging concepts for detection and defense in an isolated lab domain with synthetic identities. Do not forge tickets or use stolen keys on systems without written permission. No real keys or hashes appear in any example.

## Introduction

Golden and Silver Ticket attacks are the most advanced forms of Kerberos credential abuse. They do not steal a ticket. They create one. If an attacker holds the key that a domain controller or a service uses to sign tickets, they can mint tickets for any identity they choose.

MITRE ATT&CK separates these into two sub-techniques under Steal or Forge Kerberos Tickets: Golden Ticket is T1558.001 and Silver Ticket is T1558.002. The distinction matters for scope and detection.

- A Golden Ticket is a forged ticket-granting ticket (TGT). It is signed with the key of the KRBTGT account, the special account whose key the domain controller uses to encrypt TGTs. Because the domain trusts any TGT signed with that key, a Golden Ticket works across the entire domain and can be used to request service tickets for any service.
- A Silver Ticket is a forged service ticket. It is signed with the key of the service account that runs a specific service. It grants access only to that service, but it can be used without contacting a domain controller, which makes it quieter.

Both attacks are powerful because a forged ticket looks like a real ticket. The attacker does not need to contact a domain controller to obtain a Silver Ticket, and a Golden Ticket can be crafted with a long lifetime. Detection relies on ticket anomalies and on the key theft that precedes the forgery.

## Kerberos Keys and the Privileged Attribute Certificate

To understand forging, you need to know what a ticket contains and what signs it. Kerberos is specified in RFC 4120. The relevant background is in the Active Directory domain notes under `Active-Directory/`.

### Ticket Structure at a High Level

A Kerberos ticket contains, among other fields, the client identity, the service identity, timestamps, a lifetime, a session key, and authorization data. The ticket is encrypted with a key known only to the service and the key distribution center. The client cannot read or change it. That is the point.

In an Active Directory environment, the authorization data is carried in the Privileged Attribute Certificate (PAC). The PAC records the user's security identifier (SID), group memberships, and other attributes. Access decisions on a member server rely heavily on the PAC.

### What Is Signed

- A TGT is encrypted and signed with a key derived from the KRBTGT account password. Only a domain controller should hold that key.
- A service ticket is encrypted and signed with the key of the account that runs the service.

If an attacker obtains the KRBTGT key, they can sign a TGT with any PAC they like, including one that claims membership in Domain Admins. If an attacker obtains a service account key, they can sign a service ticket for that service with a chosen identity and PAC.

> [!important]+ The key is the crown jewel
>
> This is why [[32-DCSync|DCSync]] is so dangerous: it can recover the KRBTGT hash. It is also why [[30-Kerberoasting|Kerberoasting]] matters: it can recover a service account password, which yields a service account key for a Silver Ticket.

## Attack Prerequisites

### Golden Ticket

- The attacker must obtain the KRBTGT account key. This usually requires domain administrator rights or equivalent, often achieved through DCSync.
- The attacker needs the domain name, the domain SID, and the identity they want to impersonate.
- The attacker needs a host from which to use the forged ticket.
- The forged ticket can include an arbitrary PAC, so the attacker chooses the privileges.

### Silver Ticket

- The attacker must obtain the key of the service account. Sources include Kerberoasting, local credential theft on the service host, or a memory dump.
- The attacker needs the service principal name (SPN) and the realm.
- The attacker targets one service, such as a file server, a SQL server, or a web service using Kerberos authentication.

> [!note]+ Common confusion
>
> A Golden Ticket uses the KRBTGT key and produces a TGT. A Silver Ticket uses a service key and produces a service ticket. They are not the same secret and do not have the same reach.

## Attack Mechanism

### Golden Ticket Flow

1. The attacker obtains the KRBTGT key, typically through domain replication abuse.
2. The attacker crafts a TGT that names a chosen user and includes a PAC with the desired group memberships.
3. The attacker signs and encrypts the TGT with the KRBTGT key.
4. The attacker presents the TGT to a domain controller to request service tickets. The domain controller accepts it because the signature is valid.
5. The attacker uses the service tickets to access resources across the domain.
6. Because the attacker controls the lifetime, the ticket can remain valid for a long time.

### Silver Ticket Flow

1. The attacker obtains the service account key.
2. The attacker crafts a service ticket for a chosen identity, with a PAC granting the rights they want on that service.
3. The attacker signs the ticket with the service account key.
4. The attacker presents the ticket directly to the target service. No domain controller is contacted for the service ticket.
5. The target service decrypts the ticket with its own key and accepts it.

```mermaid
flowchart TD
  A["Attacker steals a signing key"] --> B{"Which key"}
  B -->|"KRBTGT key"| C["Forge TGT with chosen PAC"]
  B -->|"Service account key"| D["Forge service ticket with chosen PAC"]
  C --> E["Request service tickets from domain controller"]
  E --> F["Access any service in the domain"]
  D --> G["Present ticket directly to target service"]
  G --> H["Access one service without DC contact"]
```

The diagram highlights the key difference in reach and visibility. A Golden Ticket path contacts the domain controller, so it can be seen in ticket logs. A Silver Ticket path goes straight to the service, so domain controller logs may show nothing at all.

## Security Impact

- Domain-wide impersonation of any user, including domain administrators, with a Golden Ticket.
- Long-lived access because the attacker sets the ticket lifetime.
- Persistence that survives password resets of the impersonated user. Only resetting KRBTGT invalidates forged TGTs.
- Access to a single high-value service with a Silver Ticket, often with no domain controller log evidence.
- Bypass of multi-factor authentication for the forged session, because Kerberos does not re-prompt.
- Audit confusion, because the forged identity appears valid.

The business impact is severe. A Golden Ticket is effectively a master key for the domain. A Silver Ticket can expose a database, file share, or application without leaving the usual directory trail.

## Indicators of Compromise

- Tickets with unusually long lifetimes, far beyond the domain policy.
- Tickets with encryption types inconsistent with domain policy.
- A TGT presented from a host that never authenticated interactively.
- Service tickets with a PAC that does not match the account's actual group membership.
- Event 4769 service ticket requests where the TGT was not issued by a normal 4768 event on the domain controller.
- Service accounts authenticating from unexpected hosts.
- Replication requests from non-domain-controller hosts, which indicate the key theft that enables Golden Tickets. See [[32-DCSync|DCSync]].
- Anomalous ticket timestamps or future-dated start times.

> [!note]+ Silver Tickets are harder to see
>
> Because a Silver Ticket is presented directly to a service, the domain controller may log nothing. Detection must come from the service host and from the key theft that preceded it. This is a strong argument for endpoint telemetry and service account governance.

## Detection Sources

| Data source | What it reveals |
|---|---|
| Domain controller Security log, Event 4768 | TGT issuance and lifetimes |
| Domain controller Security log, Event 4769 | Service ticket requests and encryption types |
| Domain controller Security log, Event 4662 | Directory replication rights usage |
| Service host logs | Authentication events for the targeted service |
| Sysmon and EDR | Process behavior and LSASS access on hosts |
| Identity governance tools | KRBTGT resets and privileged group changes |

Microsoft has published guidance on detecting forged tickets by comparing PAC information and ticket characteristics against expected values. Verify the exact event fields and detection steps for your Windows version.

### Example: Reviewing TGT Lifetimes

This PowerShell snippet reads TGT issuance events and shows the requested lifetime field. It is a defensive hunt for abnormal TGT durations. Run it in a lab with synthetic data.

```powershell
# Purpose: list recent TGT requests with lifetime fields for review.
# Prerequisites: Kerberos audit events enabled on a lab domain controller.
# Dependencies: built-in PowerShell only.
# Security: read-only query; no credentials handled.
$filter = @{
    LogName   = "Security"
    Id        = 4768
    StartTime = (Get-Date).AddDays(-1)
}
Get-WinEvent -FilterHashtable $filter -ErrorAction SilentlyContinue |
    ForEach-Object {
        $xml = [xml]$_.ToXml()
        $d = @{}
        foreach ($i in $xml.Event.EventData.Data) { $d[$i.Name] = $i."#text" }
        [pscustomobject]@{
            Time          = $_.TimeCreated
            Account       = $d.TargetUserName
            IpAddress     = $d.IpAddress
            TicketOptions = $d.TicketOptions
            Etype         = $d.TicketEncryptionType
            Status        = $d.Status
        }
    } |
    Sort-Object Time -Descending |
    Format-Table -AutoSize
```

Explanation of the code: the filter selects Event 4768, which records TGT requests, from the last day. The XML parsing extracts named fields into an object so an analyst can spot unusual accounts or options. Expected output is a table of TGT requests; an empty table means no events. Errors occur if the security log is not accessible. Limitations: the snippet does not decode ticket lifetimes from every field, and legitimate long-lived service logons can appear. Correlate with known policy before alerting. Code validation: `NOT_TESTED`.

### Example: Logic for Golden Ticket Detection

```text
Event 4768 TGT issued for account A on host H
  AND Event 4769 service tickets for A from host H in same window
  AND host H has no matching 4624 interactive logon for A
  OR ticket lifetime exceeds domain maximum
```

Explanation: this is an illustrative rule concept, not executable code. It looks for ticket use without a matching logon, or a lifetime beyond policy. Expected result is a short list of suspects. Limitations: legitimate service logons can trigger it; tune with a baseline. Code validation: `NOT_TESTED`.

## Mitigations and Defenses

### Protect the KRBTGT Key

- Reset the KRBTGT password twice with a replication interval between resets after any suspected domain compromise. This invalidates forged TGTs. Use Microsoft's documented procedure and allow replication to complete between resets.
- Monitor replication rights and remove excessive "Replicating Directory Changes" permissions. See [[32-DCSync|DCSync]].
- Limit domain administrator membership and use tiered administration. See [[36-Windows-Privileged-Account-Management|Windows Privileged Account Management]].

### Protect Service Keys

- Use group managed service accounts so service keys rotate automatically.
- Apply the service account hardening in [[30-Kerberoasting|Kerberoasting]] and [[42-Service-Account-Audit|Service Account Audit]].
- Never store service keys in source code or configuration files. See [[26-Secrets-Protection|Secrets Protection]].

### Reduce Ticket Abuse

- Keep ticket lifetimes short and enforce PAC validation where supported.
- Prefer AES encryption over RC4 and verify service compatibility before enforcement.
- Restrict which accounts can be delegated and which services accept delegation.

### Detect and Respond

- Centralize domain controller and service host logs.
- Alert on long lifetimes, replication from non-domain controllers, and ticket use without matching logons.
- Record privileged sessions as described in [[11-Session-Recording|Session Recording]].

## Incident Response

1. Treat a confirmed Golden Ticket as a full domain compromise.
2. Identify how the KRBTGT key was stolen. Investigate DCSync indicators and privileged account compromise.
3. Perform the documented double KRBTGT reset with replication in between. Do not perform a single reset and assume the problem is solved.
4. Reset all privileged account passwords and purge tickets on affected hosts.
5. Rebuild compromised domain controllers from known-good media if their integrity is uncertain.
6. For a Silver Ticket, reset the affected service account key and restart the service.
7. Search for persistence created with the forged identity: new accounts, group memberships, scheduled tasks, and startup entries.
8. Review and improve logging so that the key theft would have been detected earlier.

> [!warning]+ Double reset is essential
>
> A single KRBTGT reset leaves a valid old key that can still sign tickets until replication completes. The two-reset procedure with a wait in between is the documented recovery pattern. Verify current Microsoft guidance before executing it in a real domain.

## Advanced Considerations

### Why PAC Validation Matters

Some services validate the PAC by asking a domain controller whether the signature is valid. This can catch a forged PAC on a Silver Ticket. Not all services do this, and configuration matters. Where PAC validation is available, enable it and test the effect on legitimate traffic.

### Time and Lifetime

An attacker can set a long lifetime on a forged ticket. Detection by expiration is therefore unreliable. Defense must rely on signature validity and behavioral analysis, not on waiting for the ticket to expire.

### Golden versus Silver Visibility

A Golden Ticket usually produces domain controller events because it is exchanged for service tickets. A Silver Ticket may produce no domain controller events at all. This asymmetry means a Silver Ticket attack can be more stealthy even though its reach is smaller.

### Relationship to Other Attacks

The key theft step links these attacks to [[28-Credential-Theft|Credential Theft]] and [[32-DCSync|DCSync]]. The service key source links Silver Tickets to [[30-Kerberoasting|Kerberoasting]]. Replay of valid tickets is covered in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]].

## Common Mistakes and Misconceptions

- Believing a password reset of the impersonated user invalidates a Golden Ticket. It does not; only the KRBTGT key matters.
- Performing a single KRBTGT reset after compromise.
- Assuming all ticket forging generates domain controller logs. Silver Tickets may not.
- Ignoring service key protection because the service account is not a domain administrator.
- Treating a long ticket lifetime as proof of attack without checking policy and legitimate exceptions.

## Relationship to Other Controls

Forging depends on stolen keys, so the starting point is [[28-Credential-Theft|Credential Theft]]. KRBTGT theft is central to [[32-DCSync|DCSync]]. Service key theft is covered in [[30-Kerberoasting|Kerberoasting]]. Replay is described in [[29-Pass-the-Hash-and-Ticket|Pass-the-Hash and Pass-the-Ticket]]. Recovery depends on rotation practices in [[38-Secret-Rotation|Secret Rotation]] and on monitoring in [[41-Administrative-Session-Logging|Administrative Session Logging]]. Kerberos protocol sequence and message names are confirmed by RFC 4120; deeper protocol context is in the Active Directory notes under `Active-Directory/`.

## The Privileged Attribute Certificate in Detail

The Privileged Attribute Certificate, usually called the PAC, carries authorization data inside a Kerberos ticket. It contains the user's security identifier, the security identifiers of groups the user belongs to, and other information that a service uses to build an access token. On a member server, the service often relies on the PAC rather than querying the directory again.

This is why a forged PAC is so powerful. An attacker who can sign a ticket can insert the security identifier of Domain Admins into the PAC. The target service reads the PAC and grants the corresponding rights. The attacker does not need to change the real account at all.

PAC validation is a defense where supported. In validation, a service asks a domain controller to check the PAC signature. This can detect a forged ticket because the attacker's signature will not match the domain controller's trusted key. Not all services support or enable validation, and configuration matters. Test in a lab before relying on it.

## Parameters an Attacker Needs

A Golden Ticket requires several pieces of information. The attacker needs the KRBTGT key, the domain name, the domain security identifier, and the identity to impersonate. The domain security identifier is readable from the directory. The identity can be any account name. The KRBTGT key is the hard part, and it is why DCSync is such a serious finding.

A Silver Ticket requires the key of the service account, the service principal name, and the realm. The service account key can come from Kerberoasting, from local credential theft on the service host, or from a configuration file where a password was stored. This is why service key hygiene matters even when the service account is not a domain administrator.

Understanding these parameters helps defenders. Protect each parameter and the attack becomes impractical. Protect the KRBTGT account through Tier 0 controls. Protect service keys through gMSA and vaults. Make directory security identifiers less useful by monitoring use rather than relying on secrecy.

## Golden and Silver Compared

| Property | Golden Ticket | Silver Ticket |
|---|---|---|
| Signing key | KRBTGT account key | Service account key |
| Ticket type | Ticket-granting ticket | Service ticket |
| Reach | Whole domain | One service |
| Domain controller contact | Yes, to request service tickets | No, presented directly to service |
| Detection source | Domain controller ticket logs | Service host logs and endpoint telemetry |
| Recovery | Double KRBTGT reset | Reset service account key |
| Typical lifetime | Chosen by attacker | Chosen by attacker |

The table shows why Silver Tickets are harder to detect even though they are less powerful. They avoid the domain controller entirely. A detection program that watches only domain controllers will miss them. Service host logs and endpoint telemetry are essential.

## Recovery Decision Tree

When a Golden Ticket is suspected, first decide whether the KRBTGT key is definitely exposed. Evidence includes DCSync from a non-domain-controller host, domain administrator compromise, and unusual ticket lifetimes. If exposure is confirmed, plan the double reset. Reset the KRBTGT password once, wait for replication to complete across all domain controllers, then reset it a second time. Verify replication after each step. A single reset leaves an old key valid and does not invalidate forged tickets.

For a Silver Ticket, identify the affected service. Reset the service account key, restart the service so it uses the new key, and review the service host for persistence. Because the ticket was forged for one service, the blast radius is smaller, but the service may hold sensitive data.

In both cases, search for actions performed with the forged identity. Look for new accounts, privileged group changes, scheduled tasks, and unexpected access to sensitive data. Ticket invalidation stops future use but does not undo changes already made.

## Comparing Forged and Legitimate Tickets

A forged ticket can look valid in many fields. The differences are usually in context rather than structure. Legitimate tickets are issued by a domain controller after a real authentication. A Golden Ticket is presented without a corresponding ticket-granting ticket issuance event for that session. Legitimate tickets have lifetimes consistent with policy. Forged tickets may have much longer lifetimes. Legitimate PAC contents match the account's real group membership. Forged PAC contents may claim groups the account does not have.

No single difference is proof. Correlate several. Build detections that combine a ticket anomaly with a source host anomaly and, where possible, with endpoint telemetry. Document false positives carefully because administrative tools can produce unusual but legitimate ticket patterns.

## Practical Checklist

Use this checklist after a suspected ticket forgery incident. First, decide which key was exposed. If it was the KRBTGT key, plan the double reset. If it was a service key, reset that service account and restart the service. Second, identify the identities that were impersonated and the actions they performed. Third, search for persistence created with those identities. Fourth, review how the key was stolen, because the same path may have exposed other secrets. Fifth, update detection with the observed ticket characteristics. Sixth, reduce the privileges of the accounts involved. Seventh, record the timeline with timestamps and evidence sources.

For prevention, keep Tier 0 accounts off lower-tier devices, limit replication rights, use gMSA for services, and monitor ticket lifetimes. Verify that PAC validation is enabled where supported. Test the recovery procedure in a lab before you need it, because the double reset has timing requirements that are easy to misunderstand under pressure.


## Summary

Golden and Silver Ticket attacks forge Kerberos tickets using stolen signing keys. A Golden Ticket uses the KRBTGT key to create a domain-wide TGT with a chosen PAC. A Silver Ticket uses a service account key to create a service ticket that bypasses the domain controller. Defenses protect the keys, shorten lifetimes, validate PACs, and monitor ticket anomalies. Recovery from a Golden Ticket requires a double KRBTGT reset with replication in between.

## References

- [MITRE ATT&CK: Golden Ticket (T1558.001)](https://attack.mitre.org/techniques/T1558/001/) — The MITRE Corporation. Accessed 2026-11-27.
- [MITRE ATT&CK: Silver Ticket (T1558.002)](https://attack.mitre.org/techniques/T1558/002/) — The MITRE Corporation. Accessed 2026-11-27.
- [IETF RFC 4120: The Kerberos Network Authentication Service (V5)](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [Microsoft: Kerberos authentication overview](https://learn.microsoft.com/en-us/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK Mitigation: Active Directory Configuration (M1015)](https://attack.mitre.org/mitigations/M1015/) — The MITRE Corporation. Accessed 2026-11-27.
- [Microsoft: Group Managed Service Accounts overview](https://learn.microsoft.com/en-us/windows-server/security/group-managed-service-accounts/group-managed-service-accounts-overview) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Steal or Forge Kerberos Tickets (T1558)](https://attack.mitre.org/techniques/T1558/) — The MITRE Corporation. Accessed 2026-11-27.
