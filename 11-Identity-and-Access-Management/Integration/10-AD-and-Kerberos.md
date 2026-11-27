---
title: Active Directory and Kerberos
module: Identity and Access Management
category: Integration
difficulty: Advanced
tags:
  - identity-and-access-management
  - integration
  - active-directory
  - kerberos
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 4120
  - Microsoft Learn Kerberos
  - MIT Kerberos Documentation
---

# Active Directory and Kerberos

> [!info]+ Key idea
>
> Active Directory uses Kerberos as its default domain authentication protocol. The domain controller hosts the Key Distribution Center, which issues ticket-granting tickets and service tickets. Kerberos gives AD mutual authentication and single sign-on inside a domain, but it depends on clock synchronization and strong service account keys.

> [!warning]+ Authorized practice
>
> Use only an isolated lab domain built for this purpose. Never test Kerberos attacks, ticket extraction, or domain controller access on a production domain. Never record real tickets, hashes, or keys.

## 1. Introduction

Active Directory (AD) is a directory service and identity management product from Microsoft. Kerberos is an authentication protocol standardized by RFC 4120. AD uses Kerberos as the default authentication protocol for domain joined systems. [[02-AD-Domain-Services]] introduces AD, and [[24-Kerberos-Fundamentals]] introduces Kerberos.

The relationship is worth understanding precisely. AD is not Kerberos, and Kerberos is not AD. AD is a product that implements a directory, a domain model, group policy, and identity management. Kerberos is a protocol that provides mutual authentication using tickets and symmetric cryptography. AD uses Kerberos for one purpose: proving the identity of principals inside a domain and carrying group information in a protected structure. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the category difference.

This note connects [[01-Directory-Services-Fundamentals]] and [[02-AD-Domain-Services]] with [[24-Kerberos-Fundamentals]]. It explains how AD deploys Kerberos, what the message exchanges accomplish, where the security boundaries lie, and which attacks target the protocol. It does not repeat the full AD or Kerberos notes.

## 2. Definitions and Boundaries

A principal is the entity that Kerberos authenticates: a user, a computer, or a service. A realm is the Kerberos administrative domain. In AD, a domain corresponds to a Kerberos realm, usually in uppercase form. [[28-Realm-and-Principal]] explains the naming.

The Key Distribution Center (KDC) is the trusted service that issues tickets. In AD, the KDC runs on domain controllers. [[05-Domain-Controllers-and-Global-Catalog]] describes the domain controller role. The KDC has two logical services: the Authentication Service and the Ticket-Granting Service. [[25-KDC-AS-and-TGS]] explains them.

A ticket-granting ticket (TGT) is issued after initial authentication and is used to request service tickets. A service ticket is issued for a specific service. [[26-TGT-and-Service-Ticket]] covers both. A service principal name (SPN) identifies a service instance. [[29-SPN]] explains the mapping.

The Privilege Attribute Certificate (PAC) is a structure inside AD tickets that carries group membership and other authorization data. [[30-PAC]] covers it. Kerberos itself does not define the PAC; AD adds it.

> [!note]+ Product versus protocol
>
> AD stores accounts, groups, and policy. Kerberos moves authentication evidence as tickets. When an AD user logs in, AD supplies the account data and Kerberos supplies the proof. Neither replaces the other.

### 2.1 Kerberos Compared With Other AD Authentication

| Method | Protocol family | Credential form | Mutual authentication | Typical use |
|---|---|---|---|---|
| Kerberos | RFC 4120 tickets | Symmetric keys | Yes | Domain joined systems |
| NTLM | Challenge response | Hash-based | No | Fallback and legacy |
| LDAP simple bind | Directory bind | Password or SASL | Depends | Directory access |
| Certificate mapping | X.509 | Public key | Yes | Smart card logon |

[[36-NTLM-Fundamentals]] and [[37-NTLMv1-and-NTLMv2]] describe NTLM. Kerberos is preferred because it provides mutual authentication and does not send password-derived material to the service. NTLM remains as a fallback, which creates relay risk. [[38-NTLM-Relay-and-Pass-the-Hash]] explains it.

### 2.2 What Kerberos Does Not Do

Kerberos authenticates principals; it does not store accounts, enforce group policy, or make application authorization decisions. AD supplies the account database and the group membership in the PAC. The application or file system consumes the PAC to make an authorization decision. [[13-AD-and-RBAC]] explains how AD groups map to roles. [[07-Access-Control-Lists-and-Security-Descriptors]] covers access control lists.

Kerberos also assumes synchronized clocks. Tickets carry timestamps, and a service rejects a ticket outside the allowed skew. [[32-Ticket-Lifetime-and-Clock-Skew]] explains the details. A domain with poor time synchronization can fail logins across many systems.

## 3. Background and Evolution

Kerberos was developed at MIT and standardized as RFC 4120. Its design assumes a trusted KDC shared between clients and services. It avoids sending passwords over the network by using symmetric keys derived from passwords and long-lived service keys stored in the KDC. [[24-Kerberos-Fundamentals]] explains the design goals.

AD adopted Kerberos as its default protocol because it fit the domain model: a domain controller already held account data and could host the KDC. This gave domain joined systems single sign-on and mutual authentication. NTLM remained for compatibility with systems that could not use Kerberos. [[03-Domain-Tree-and-Forest]] describes the domain structure in which the KDC operates.

Over time, attackers focused on the protocol's trust assumptions. Because service accounts hold long-lived keys, an attacker who can read those keys can forge service tickets. Kerberoasting exploits weak service account passwords by requesting service tickets and testing them offline. [[53-Kerberoasting-and-AS-REP-Roasting]] covers it. Golden and silver ticket attacks use stolen keys to forge tickets. [[56-Golden-and-Silver-Ticket]] covers them. These attacks do not break the cryptography; they abuse the trust model.

Microsoft added protections such as PAC signature validation, restricted delegation, and the Protected Users group. [[46-Protected-Users]] and [[48-Delegation-Models]] explain the controls. The protocol itself remains RFC 4120; the security improvements live in the AD implementation and configuration.

## 4. Architecture: AD as a Kerberos Environment

The following diagram shows the components and the three message exchanges.

```mermaid
flowchart LR
  U["User logs on at a domain joined workstation"] -->|"AS-REQ"| KDC["KDC on domain controller"]
  KDC -->|"AS-REP with TGT"| U
  U -->|"TGS-REQ with TGT"| KDC
  KDC -->|"TGS-REP with service ticket"| U
  U -->|"AP-REQ with service ticket"| SVC["Service with SPN"]
  SVC -->|"validates ticket and PAC"| AUTHZ["Local authorization decision"]
  AD["AD account and group data"] -->|"keys and PAC content"| KDC
  TIME["Time synchronization"] -->|"timestamp validation"| SVC
```

The diagram shows the three exchanges: AS for initial authentication, TGS for service tickets, and AP for presenting the ticket to the service. AD account data feeds the KDC. Time synchronization is a dependency for every ticket check. [[05-Domain-Controllers-and-Global-Catalog]] explains the domain controller role.

### 4.1 AS Exchange

In the Authentication Service exchange, the client sends an AS-REQ and receives an AS-REP containing a TGT. The KDC verifies the client's long-term key, which is derived from the account credential. RFC 4120 defines the message sequence; this note does not invent fields. [[33-AS-REQ-and-AS-REP]] describes the exchange.

A relevant AD weakness is an account configured without the requirement for pre-authentication. Such an account can receive an AS-REP that an attacker can test offline. [[53-Kerberoasting-and-AS-REP-Roasting]] explains AS-REP roasting. The mitigation is to require pre-authentication for all accounts.

### 4.2 TGS and AP Exchanges

In the Ticket-Granting Service exchange, the client presents the TGT and requests a service ticket for an SPN. The KDC verifies the TGT and issues a service ticket encrypted with the service account's key. [[34-TGS-REQ-and-TGS-REP]] describes the exchange. In the Application Server exchange, the client presents the service ticket in an AP-REQ, and the service validates it. [[35-AP-REQ-and-AP-REP]] describes that exchange.

Because the service ticket is encrypted with the service account key, an attacker who obtains service tickets for many SPNs can test them offline. This is Kerberoasting. [[53-Kerberoasting-and-AS-REP-Roasting]] explains the attack. Strong, long, random service account keys and regular rotation are the defenses. [[38-Secret-Rotation]] covers rotation.

```mermaid
sequenceDiagram
  participant U as User
  participant KDC as KDC on domain controller
  participant SVC as Service
  U->>KDC: "AS-REQ for initial authentication"
  KDC-->>U: "AS-REP with TGT"
  U->>KDC: "TGS-REQ for service SPN"
  KDC-->>U: "TGS-REP with service ticket"
  U->>SVC: "AP-REQ with service ticket"
  SVC->>SVC: "Validate ticket, PAC, and timestamp"
  SVC-->>U: "Service response"
  Note over U,KDC: "Password is never sent to the service"
```

The sequence shows that the password is not sent to the service. The service trusts the KDC-issued ticket. This is the core security benefit over NTLM.

## 5. Security Analysis

### 5.1 Assets

The assets are the KDC service accounts and their keys, the krbtgt account key, TGTs, service tickets, the PAC, and time synchronization. A stolen krbtgt key allows an attacker to forge tickets for any service, which is a golden ticket attack. [[56-Golden-and-Silver-Ticket]] explains it. A stolen service account key allows silver tickets for that service.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| Kerberoasting | Service account keys | Long random keys and rotation |
| AS-REP roasting | Accounts without pre-auth | Require pre-authentication |
| Golden ticket | krbtgt key | Protect and rotate carefully |
| Silver ticket | Service account key | Strong service keys and PAC validation |
| Pass-the-ticket | Stolen tickets | Limit ticket lifetime and monitor use |
| Clock skew abuse | Ticket timestamps | Synchronized time sources |
| Delegation abuse | Trusted-for-delegation accounts | Restricted delegation |

[[54-Pass-the-Hash-and-Ticket]], [[56-Golden-and-Silver-Ticket]], and [[48-Delegation-Models]] explain these attacks and controls. [[45-Tiered-Administration]] limits the spread of compromise.

### 5.3 STRIDE View

Spoofing appears when an attacker uses a stolen ticket. Tampering targets the PAC; PAC signature validation addresses it. Repudiation requires domain controller and service logs that record ticket use. Information disclosure appears when tickets or keys are extracted. Denial of service can target the KDC or time sources. Elevation of privilege appears when a forged PAC grants group membership that the user does not hold.

### 5.4 Residual Risk and Trust Boundaries

Kerberos concentrates trust in the KDC and the krbtgt key. That key is one of the most valuable assets in a domain. [[51-Domain-Controller-Security]] covers protection. Residual risk includes ticket theft from a compromised workstation, which is hard to detect because the ticket is valid. [[49-AdminSDHolder-and-Security-Descriptors]] and [[50-ACLs-and-DCSync-Rights]] cover related privilege controls.

```mermaid
flowchart LR
  KDC["KDC is a trusted authority"] -->|"tickets"| CLIENT["Client"]
  CLIENT -->|"ticket"| SVC["Service validates boundary"]
  AD["AD account store feeds the KDC"] -->|"keys and groups"| KDC
  TIME["Time source"] -->|"skew check"| SVC
  LOG["Security logs"] -->|"ticket events"| SIEM["Monitoring"]
```

The service does not trust the client; it trusts the KDC-issued ticket. The time source is a hidden dependency. Monitoring must correlate ticket requests across the domain.

## 6. Practical Implementation

### 6.1 Purpose

The example inspects a synthetic Kerberos configuration to check for risky settings. It uses PowerShell in a lab domain and does not retrieve real tickets or keys.

### 6.2 Prerequisites and Dependencies

Use a Windows lab machine joined to an isolated test domain. Run PowerShell with read-only domain access. No external packages are needed. All identity names are synthetic.

### 6.3 Code

```powershell
#Inspect accounts that are allowed to skip pre-authentication.
$users = Get-ADUser -Filter { UserAccountControl -band 0x400000 } -Properties UserAccountControl
foreach ($user in $users) {
    [pscustomobject]@{
        SamAccountName = $user.SamAccountName
        PreAuthNotRequired = [bool]($user.UserAccountControl -band 0x400000)
    }
}

#List service principal names on synthetic service accounts.
Get-ADUser -Filter { ServicePrincipalName -like "*" } -Properties ServicePrincipalName |
    Select-Object SamAccountName, ServicePrincipalName
```

### 6.4 Explanation

The first query filters accounts with the flag that disables pre-authentication, which enables AS-REP roasting. The output shows whether the flag is set. The second query lists service accounts with SPNs, which are candidates for Kerberoasting. [[42-Service-Account-Audit]] covers the review. These are read-only commands suitable for an authorized lab.

### 6.5 Execution and Expected Output

Run in the lab domain. Expected output is a list of synthetic accounts with a boolean flag and a list of service accounts with their SPNs. A well-configured lab has no accounts with pre-authentication disabled. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The commands require the Active Directory PowerShell module and appropriate read permissions. Limitations are that they do not check password strength or key rotation. A small verification step should confirm that a known synthetic account with the flag appears in the list. The commands make no changes and are safe in an authorized lab.

### 6.7 Time Synchronization Check

A second check confirms that domain controllers use a reliable time source. Kerberos rejects tickets outside the configured skew. [[32-Ticket-Lifetime-and-Clock-Skew]] explains the limit. In PowerShell, `w32tm /query /status` shows the current source; the result should point to the lab's authoritative time hierarchy, not to an external untrusted source. No secrets are involved.

## 7. Advanced Topics

### 7.1 Authorization Data in the PAC

The PAC carries group membership and is signed. A service that trusts an unsigned or modified PAC can grant access based on false group membership. [[30-PAC]] explains the structure. [[56-Golden-and-Silver-Ticket]] explains how attackers craft tickets with privileged PAC content. Validation of the PAC signature at the service is an important defense.

### 7.2 Delegation

Delegation allows a service to act on behalf of a user at another service. Unconstrained delegation is dangerous because the service can use the user's TGT anywhere. Constrained and resource-based constrained delegation limit the scope. [[48-Delegation-Models]] explains the models. [[61-RBCD-and-ACL-Abuse]] covers abuse. AD governance should prefer constrained forms.

### 7.3 AD Trust Relationships

Trusts between domains or forests extend Kerberos authentication across boundaries. [[11-Trust-Relationships]] explains the relationship model. [[13-Replication]] covers replication of account data. A trust is a governance decision: it should have an owner, a documented purpose, and a review schedule. [[26-Federation-Trust-Abuse]] covers abuse of trust.

### 7.4 Failure Modes and Audit

Failures include clock skew, expired tickets, SPN duplicates, and KDC unavailability. Audit records should include the account, the service, the ticket time, and the result. [[29-Identity-Audit-Trails]] covers the general model. [[41-Administrative-Session-Logging]] covers privileged sessions. Correlating KDC events with service events is the only way to see a ticket used on an unexpected system.

### 7.5 Scale Considerations

At enterprise scale, the KDC on domain controllers handles a high volume of requests. Replication of account and key data must be healthy, or logins fail at sites with stale data. [[05-Domain-Controllers-and-Global-Catalog]] explains site awareness. Time synchronization must be consistent across all sites. Capacity planning should consider login storms at the start of a workday.

### 7.6 Governance of Service Accounts

Service accounts with SPNs hold long-lived keys and are attractive targets. Each should have an owner, a minimal privilege set, a strong random key, and a rotation schedule. [[27-Service-Account-Governance]] explains the governance. [[38-Secret-Rotation]] covers rotation. Accounts that are no longer used should be removed. [[42-Service-Account-Audit]] covers auditing.

### 7.7 Kerberos in SSO

Kerberos provides single sign-on inside a domain: a user obtains a TGT at logon and receives service tickets silently afterward. [[15-Kerberos-SSO]] explains the SSO role. It does not work naturally through the public internet, which is why web SSO uses SAML or OIDC. [[17-SSO-Protocol-Comparison]] compares the protocols. An enterprise may use Kerberos internally and OIDC at the web edge. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the layering.

## 8. How AD and Kerberos Depend on Each Other

AD needs Kerberos to authenticate domain principals without sending passwords to services and to carry group membership in a protected ticket. Kerberos needs AD for the account database, the long-term keys, and the SPN mappings that make ticket issuance possible. Neither works in a domain context without the other.

The dependency has a governance implication. Because AD controls the keys and the group data, an AD compromise undermines Kerberos completely. Because Kerberos tickets carry authorization data, a weak Kerberos configuration undermines AD access control. [[10-AD-and-Kerberos]] returns to the pair from the integration side.

> [!important]+ Design rule
>
> Protect the KDC and the krbtgt key, require pre-authentication, use strong service account keys, constrain delegation, and keep time synchronized across the estate.

## 9. Common Mistakes and Misconceptions

- Treating Kerberos as a directory service. It is a protocol; AD is the directory.
- Allowing accounts with pre-authentication disabled.
- Using weak or shared service account keys with SPNs.
- Allowing unconstrained delegation without a documented need.
- Ignoring time synchronization as an authentication dependency.
- Assuming a valid ticket proves the current group membership if the PAC is stale.

## 10. Summary

AD deploys Kerberos with the KDC on domain controllers. The AS, TGS, and AP exchanges issue a TGT, a service ticket, and a validated service request. AD supplies account data, keys, and group membership in the PAC. Kerberos supplies mutual authentication and domain SSO. Strong keys, pre-authentication, constrained delegation, time sync, and monitoring keep the trust model sound.

## 11. Worked Scenario and Operational Review

### 11.1 Synthetic Logon Chain

A synthetic domain user logs on to a workstation. The workstation sends an AS-REQ to the KDC and receives a TGT. When the user opens a file share, the workstation sends a TGS-REQ naming the share's SPN and receives a service ticket. The workstation sends the ticket in an AP-REQ. The file server validates the ticket, checks the PAC for group membership, checks the timestamp, and grants access. No password is sent to the file server. The user did not type credentials again, which is domain SSO.

### 11.2 Attack Chain to Defend

An attacker enumerates service accounts with SPNs and requests service tickets. Because one service account has a short password, the attacker tests the ticket offline and recovers the key. The attacker then forges service tickets for that SPN. The defense is a long random key, rotation, and monitoring for unusual ticket requests. [[53-Kerberoasting-and-AS-REP-Roasting]] explains the attack. [[45-Tiered-Administration]] limits the damage if a service account is compromised.

### 11.3 Review Questions

1. Which component hosts the KDC in an AD domain?
2. What are the three Kerberos message exchanges?
3. What does the PAC carry?
4. Why is time synchronization an authentication dependency?
5. How does Kerberoasting abuse the protocol?
6. Why is unconstrained delegation dangerous?

### 11.4 Detailed Trust Analysis

The KDC is trusted to issue tickets, and services trust tickets rather than clients. That means a service never verifies the user's password; it verifies the KDC's work. If the krbtgt key is stolen, every service trusts forged tickets. This is why the krbtgt key is treated as a crown jewel and why rotation is a carefully planned operation. [[44-Domain-Administrator-Security]] explains the administrative controls. [[51-Domain-Controller-Security]] covers protection of the domain controller.

### 11.5 Relationship to Other Domains

Kerberos inside a domain and OIDC on the web are complementary. [[15-Kerberos-SSO]] and [[13-OIDC-for-SSO]] show the two SSO patterns. An identity broker can bridge them for hybrid environments. [[11-Identity-Broker]] explains the broker. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why Kerberos is a protocol, AD is a product, and SSO is an architecture. Keeping those categories clear prevents design mistakes.

## 12. Detailed Protocol Notes

### 12.1 Message Discipline

Only the message sequence AS-REQ, AS-REP, TGS-REQ, TGS-REP, AP-REQ, and AP-REP is stated here. RFC 4120 defines the fields, and this note does not invent them. A learner who wants implementation detail should read the RFC and [[33-AS-REQ-and-AS-REP]] through [[35-AP-REQ-and-AP-REP]]. The practical point is that each exchange has a purpose: obtain a TGT, obtain a service ticket, and use the service ticket. Confusing the exchanges leads to incorrect attack descriptions and incorrect defenses.

### 12.2 Key Hierarchy

Long-term keys derive from credentials for users and from configured secrets for services. The KDC uses these to encrypt ticket material. The krbtgt key protects TGTs. Service keys protect service tickets. Because these keys are long-lived, their protection dominates the security model. [[34-Secret-Management]] explains secret protection generally, and [[27-Service-Account-Governance]] applies it to AD service accounts.

### 12.3 Detection Opportunities

Detection focuses on anomalies rather than malformed tickets. Unusual volumes of TGS requests, requests for many distinct SPNs from one account, ticket use from unexpected workstations, and changes to delegation settings are useful signals. [[53-Kerberoasting-and-AS-REP-Roasting]] and [[56-Golden-and-Silver-Ticket]] describe patterns. [[29-Identity-Audit-Trails]] explains how to collect the evidence. A lab should generate these events synthetically and verify that monitoring detects them.

### 12.4 Operational Hardening

Hardening steps include requiring pre-authentication, disabling weak encryption types, using long random service keys, constraining delegation, protecting domain controllers, and synchronizing time. [[51-Domain-Controller-Security]] covers the domain controller. [[47-Authentication-Policies-and-Silos]] covers policy. Each step reduces a specific abuse path rather than changing the protocol. This is an important idea: AD hardening changes the configuration of a Kerberos deployment, not the Kerberos standard itself.

### 12.5 Time as a Security Control

Kerberos timestamps are not cosmetic. A service rejects a ticket whose time is outside the configured skew, which prevents replay of old tickets. [[32-Ticket-Lifetime-and-Clock-Skew]] explains the limit. If an attacker can change a domain's time source, they can make expired tickets valid again or cause widespread denial of service. Time synchronization is therefore part of the identity security boundary, even though it looks like infrastructure. A lab should include a controlled time source and verify that a skewed workstation fails authentication, which demonstrates the dependency without touching a real domain.

### 12.6 Ticket Lifetime and Revocation

Tickets have lifetimes, and a TGT is renewed for a bounded period. A service ticket that has been issued cannot easily be revoked before expiry, which is why lifetimes are kept short enough to limit abuse but long enough to avoid constant KDC traffic. [[32-Ticket-Lifetime-and-Clock-Skew]] covers the parameters. When a user is disabled, existing tickets may remain valid until they expire. [[21-Suspension-and-Deprovisioning]] explains the lifecycle problem. A strong deprovisioning process accounts for this gap by also revoking sessions and keys where possible.

### 12.7 Relationship to Authorization Models

Kerberos authenticates a principal and AD supplies group membership in the PAC. The consuming service then makes an authorization decision using those groups. [[13-AD-and-RBAC]] explains how AD groups map to roles. [[07-Access-Control-Lists-and-Security-Descriptors]] explains how Windows resources use security descriptors. The important separation is that Kerberos does not make the access decision; it carries the evidence. This is the same principle seen in OIDC, where an ID token carries identity and the application decides access. [[04-OAuth-and-OIDC]] makes the parallel explicit.

### 12.8 Cross-Domain Considerations

When a user logs into a domain that trusts another domain, the KDC may issue a referral ticket and the client follows the trust path. [[11-Trust-Relationships]] explains the trust relationship. A trust should be documented, scoped, and reviewed because it extends authentication authority across a boundary. [[10-Domain-Architecture]] describes domain structure. An attacker who compromises a trusted domain may be able to request tickets for resources in the trusting domain, which is why forest trust design is a governance decision rather than a purely technical one.

### 12.9 Monitoring Design

A useful monitoring design correlates three event types: AS exchanges, TGS exchanges, and service validation. A single account requesting many service tickets in a short window is suspicious. A service accepting tickets from an unexpected source is suspicious. A change to delegation settings is suspicious. [[41-Administrative-Session-Logging]] covers privileged session logging, and [[29-Identity-Audit-Trails]] covers the broader trail. In a lab, synthetic events can be generated and the detection rules verified. In production, the same rules must be tuned to avoid noise. The goal is to detect abuse of valid tickets, which signature-based tools cannot see.

A final point for learners is that Kerberos is a good example of a protocol whose security depends on operational discipline. The cryptography is well studied and standardized. Most real incidents come from weak keys, disabled pre-authentication, broad delegation, stale time, or excessive privilege, not from a flaw in the protocol. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why the product configuration and the governance discipline matter as much as the standard itself.

## 13. Self-Check Questions and Answers

1. Which component hosts the KDC in an AD domain? A domain controller, which runs the Authentication Service and Ticket-Granting Service. [[05-Domain-Controllers-and-Global-Catalog]]
2. What are the three message exchanges? AS-REQ and AS-REP, TGS-REQ and TGS-REP, and AP-REQ and AP-REP. [[33-AS-REQ-and-AS-REP]]
3. What does the PAC carry? Group membership and authorization data inside AD tickets, signed by the KDC. [[30-PAC]]
4. Why is time synchronization an authentication dependency? Tickets carry timestamps and a service rejects a ticket outside the configured skew. [[32-Ticket-Lifetime-and-Clock-Skew]]
5. How does Kerberoasting abuse the protocol? It requests service tickets for SPNs and tests them offline against weak service account keys. [[53-Kerberoasting-and-AS-REP-Roasting]]
6. Why is unconstrained delegation dangerous? It allows a compromised service to use a user's TGT anywhere in the domain. [[48-Delegation-Models]]
7. What does a golden ticket require? The krbtgt key, which is why it is a crown-jewel asset. [[56-Golden-and-Silver-Ticket]]
8. What does a silver ticket require? A service account key, which is why service keys must be long and rotated. [[38-Secret-Rotation]]
9. Why is pre-authentication important? Without it an attacker can obtain an AS-REP for offline testing. [[53-Kerberoasting-and-AS-REP-Roasting]]
10. Does Kerberos make authorization decisions? No. It carries evidence; AD groups and resource descriptors decide access. [[13-AD-and-RBAC]]
11. How does Kerberos provide SSO? A TGT obtained at logon is reused to request service tickets silently. [[15-Kerberos-SSO]]
12. Why does web SSO use SAML or OIDC instead? Kerberos is not browser-native and does not travel well across the public internet. [[17-SSO-Protocol-Comparison]]
13. What is the security value of mutual authentication? The client verifies the service as well as the service verifying the client, which stops a fake service from collecting tickets. [[35-AP-REQ-and-AP-REP]]

## References

- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [Microsoft Learn: Kerberos](https://learn.microsoft.com/windows-server/security/kerberos/kerberos-authentication-overview) — Microsoft. Accessed 2026-11-27.
- [MIT Kerberos Documentation](https://web.mit.edu/kerberos/krb5-latest/doc/) — MIT. Accessed 2026-11-27.
- [Microsoft Learn: Service Principal Names](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/service-principal-names) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [CISA: Active Directory Security](https://www.cisa.gov/news-events/cybersecurity-advisories) — CISA. Accessed 2026-11-27.
