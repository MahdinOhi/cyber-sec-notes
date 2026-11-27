---
title: Active Directory and Privileged Access Management
module: Identity and Access Management
category: Integration
difficulty: Advanced
tags:
  - identity-and-access-management
  - integration
  - active-directory
  - pam
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn Privileged Access
  - NIST SP 800-53 Rev. 5
  - CISA Secure by Design
---

# Active Directory and Privileged Access Management

> [!info]+ Key idea
>
> Active Directory holds the accounts that grant administrative power in a domain. Privileged Access Management controls how those powerful accounts are stored, checked out, used, and recorded. AD defines the privilege; PAM reduces how often and how long that privilege is exposed.

> [!warning]+ Authorized practice
>
> Use an isolated lab domain and synthetic administrative accounts. Never place real domain administrator credentials in a vault demonstration, and never test credential theft or ticket attacks on a production domain.

## 1. Introduction

Active Directory (AD) contains accounts, groups, and security descriptors that determine who can administer a domain. Groups such as Domain Administrators and Enterprise Administrators carry powerful rights, and a compromise of one of these accounts can affect the whole forest. [[44-Domain-Administrator-Security]] explains the risk. [[02-AD-Domain-Services]] introduces AD.

Privileged Access Management (PAM) is a security discipline and a category of products that control privileged accounts. A PAM program discovers privileged accounts, stores their credentials in a vault, grants just-in-time access, records sessions, rotates secrets, and audits use. [[01-Privileged-Account-Fundamentals]] introduces the discipline, and [[08-Credential-Vault-Architecture]] describes the vault.

The two connect naturally. AD is where many privileged accounts live. PAM is how an organization controls them. A PAM product that manages an AD administrator account must integrate with AD semantics: group membership, tiering, Kerberos tickets, and replication delays. A PAM design that ignores AD specifics creates gaps that attackers exploit. [[12-AD-and-PAM]] places the pair in the integration map.

## 2. Definitions and Boundaries

A privileged account is an account with rights beyond those of an ordinary user. In AD this includes built-in administrative groups, delegated administrators, service accounts with high rights, and local administrator accounts on member servers. [[02-Administrative-Root-and-Service-Accounts]] explains the categories.

A vault is a protected store for privileged credentials. [[08-Credential-Vault-Architecture]] describes it. A privileged access gateway mediates sessions to targets without revealing the underlying credential to the user. [[12-Privileged-Access-Gateway]] explains the gateway. Just-in-time access grants privilege only for an approved window. [[05-Just-in-Time-Access]] covers it. Just-enough-administration limits what the privilege can do. [[06-Just-Enough-Administration]] covers it.

Tiering separates administrative accounts by the scope of what they can affect. Tier zero includes domain controllers and identity systems, tier one includes servers and applications, and tier two includes workstations. [[45-Tiered-Administration]] explains the model. [[46-Protected-Users]] covers protections for sensitive accounts.

> [!note+] Discipline versus product
>
> PAM is a security discipline with goals and controls. A PAM product is software that implements some of those controls. AD is a directory product. Kerberos is a protocol. RBAC is a model. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 2.1 AD Privileged Groups and PAM Scope

| AD group or account | Scope | PAM treatment |
|---|---|---|
| Domain Administrators | Domain wide | Vault and tier zero controls |
| Enterprise Administrators | Forest wide | Strictest control and minimal membership |
| Built-in Administrator | Domain | Disable routine use and vault emergency use |
| Service accounts with high rights | Specific systems | Rotate and constrain |
| Local administrators on servers | Single system | Just-in-time and session recording |

[[44-Domain-Administrator-Security]] covers the domain groups. [[27-Service-Account-Governance]] covers service accounts. [[35-Linux-Sudo-Configuration]] and [[36-Windows-Privileged-Account-Management]] cover platform administration.

### 2.2 What PAM Does Not Replace

PAM does not replace AD governance. It does not fix excessive group membership, weak password policy, unsafe delegation, or poor tiering. A PAM vault that holds a domain administrator credential still grants domain-wide power when checked out. [[26-Separation-of-Duties-and-Least-Privilege]] explains the governance goal. PAM reduces exposure; it does not redefine privilege.

PAM also does not replace access review. [[25-Access-Review-and-Certification]] covers certification. A PAM system can report which accounts were checked out and what sessions occurred, but a human must decide whether the entitlements are still needed.

## 3. Background and Evolution

Early AD deployments used a small number of powerful administrative accounts that were shared among administrators. Credentials were known by many people, used from ordinary workstations, and never rotated. Attackers learned that compromising one administrator workstation gave them domain administrator credentials, often through pass-the-hash or keylogging. [[28-Credential-Theft]] and [[54-Pass-the-Hash-and-Ticket]] explain the attacks.

Microsoft responded with tiered administration, Protected Users, and restrictions on where privileged accounts can log on. [[45-Tiered-Administration]] and [[46-Protected-Users]] explain the controls. The principle is that a credential with domain-wide power must never be exposed on a tier two workstation. [[49-AdminSDHolder-and-Security-Descriptors]] protects key objects from unauthorized changes.

PAM products evolved in parallel. They initially focused on storing shared root and administrator passwords, then added session recording, rotation, and just-in-time access. Modern PAM integrates with directories and identity providers so that access requires strong authentication and approval. [[14-PAM-and-MFA]] explains the MFA relationship. [[15-PAM-and-Zero-Trust]] explains the Zero Trust relationship.

The convergence is practical: AD supplies the privilege model, and PAM supplies the operational controls. A mature program treats AD group membership as an entitlement under review and the PAM checkout as a controlled use of that entitlement. [[27-Entitlement-Management]] explains the governance model.

## 4. Architecture: PAM in Front of AD

The following diagram shows the components and the flow of a privileged checkout.

```mermaid
flowchart LR
  ADMIN["Administrator"] -->|"authenticates with MFA"| PAM["PAM vault and gateway"]
  PAM -->|"checks policy and approval"| WORKFLOW["Approval workflow"]
  PAM -->|"rotates and injects credential"| AD["AD privileged account"]
  AD -->|"Kerberos authentication"| DC["Domain controller"]
  PAM -->|"brokers session"| TARGET["Privileged target system"]
  REC["Session recorder"] -->|"records commands"| LOG["Audit store"]
  AD -->|"group membership"| AUTHZ["Authorization on target"]
  REVIEW["Access review"] -->|"feeds policy"| PAM
```

The diagram shows that the administrator authenticates to PAM, not directly with the AD credential. PAM holds the credential, injects it when needed, brokers the session, and records it. AD remains the authority for privilege. [[07-Privileged-Session-and-Credential-Vault]] explains the vault pattern.

### 4.1 Checkout and Just-in-Time Access

A privileged session begins with a request. The request identifies the target account, the reason, and the duration. An approval workflow evaluates policy and may require a second approver. If approved, the vault releases the credential for a bounded window. [[18-Access-Request-and-Approval]] describes the workflow. [[05-Just-in-Time-Access]] explains the timing model.

Just-in-time access reduces the standing exposure of privileged accounts. Instead of permanent domain administrator rights, an administrator receives them only for a short window. [[40-Temporary-Privileged-Access]] covers the implementation. After the window, the vault rotates the credential so that any captured value becomes invalid. [[09-Password-Rotation]] covers rotation.

### 4.2 Session Mediation and Recording

A PAM gateway mediates the session so that the administrator never sees the target credential. [[12-Privileged-Access-Gateway]] explains the gateway. The gateway records commands and, where possible, screen activity. [[11-Session-Recording]] covers recording. [[41-Administrative-Session-Logging]] covers logging requirements.

```mermaid
sequenceDiagram
  participant A as Administrator
  participant PAM as PAM gateway
  participant AP as Approval service
  participant AD as AD and domain controller
  participant T as Target server
  A->>PAM: "Request admin session with MFA"
  PAM->>AP: "Request approval"
  AP-->>PAM: "Approved for 30 minutes"
  PAM->>AD: "Inject credential into session"
  A->>PAM: "Commands"
  PAM->>T: "Relay commands"
  T-->>PAM: "Output"
  PAM-->>A: "Output"
  PAM->>PAM: "Record session events"
  Note over PAM,T: "Credential is never displayed to the administrator"
```

The sequence shows that approval precedes credential release and that all commands pass through the gateway. An administrator who bypasses the gateway has bypassed recording, which is a common finding in PAM assessments.

## 5. Security Analysis

### 5.1 Assets

The assets are the vault master key, the privileged credentials, the AD group memberships that grant power, the session recordings, and the approval records. A stolen vault master key exposes every privileged credential. A stolen session recording may reveal sensitive commands. An unauthorized group membership change grants privilege without touching the vault.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| Credential theft | Vault and AD accounts | Vault encryption and rotation |
| Pass-the-hash | Privileged identities | Tiering and Protected Users |
| Kerberoasting | Service account keys | Strong keys and rotation |
| DCSync | Directory replication rights | Protect ACLs and monitor |
| Golden ticket | krbtgt key | Protect and rotate carefully |
| Session bypass | Gateway | Block direct paths and monitor |
| Approval fatigue | Workflow | Clear requests and time limits |

[[28-Credential-Theft]], [[29-Pass-the-Hash-and-Ticket]], [[30-Kerberoasting]], [[32-DCSync]], and [[31-Golden-and-Silver-Ticket]] explain these attacks. [[50-ACLs-and-DCSync-Rights]] covers the rights that enable DCSync.

### 5.3 STRIDE View

Spoofing appears when an attacker uses a stolen privileged credential. Tampering targets group membership and ACLs. Repudiation requires recorded sessions and approval records. Information disclosure appears when vault credentials or recordings leak. Denial of service can target the vault or the domain controllers. Elevation of privilege is the central risk, because PAM exists to control it.

### 5.4 Residual Risk and Trust Boundaries

PAM reduces but does not remove risk. A privileged session recorded by the gateway can still cause damage during the session. A compromised approval authority can authorize attacker sessions. A privileged account that is never removed from AD remains powerful outside the vault. [[22-Least-Privilege-for-Admin]] explains the governing principle. [[23-Privileged-Account-Separation]] covers separation.

```mermaid
flowchart LR
  ADMIN["Administrator is untrusted"] -->|"request"| PAM["PAM boundary"]
  VAULT["Encrypted vault"] -->|"credential"| PAM
  PAM -->|"mediated session"| TARGET["Target boundary"]
  AD["AD privilege authority"] -->|"group rights"| TARGET
  PAM -->|"recordings and events"| LOG["Audit store"]
```

The vault is a protected asset, PAM is a control boundary, AD is the privilege authority, and the target enforces the rights. Every boundary must hold.

## 6. Practical Implementation

### 6.1 Purpose

The example models a just-in-time privileged grant in Python. It uses synthetic accounts and a time window, with no real credentials.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later with no external packages. All values are synthetic and produced in code.

### 6.3 Code

```python
import os
import secrets
import time
from dataclasses import dataclass

APPROVED_SECONDS = int(os.environ.get("LAB_APPROVED_SECONDS", "1800"))

@dataclass
class Elevation:
    request_id: str
    account: str
    approved_at: int
    expires_at: int

def grant_elevation(account: str, now: int) -> Elevation:
    return Elevation(
        request_id=secrets.token_urlsafe(12),
        account=account,
        approved_at=now,
        expires_at=now + APPROVED_SECONDS,
    )

def is_active(elevation: Elevation, now: int) -> bool:
    return elevation.approved_at <= now < elevation.expires_at

grant = grant_elevation("synthetic-lab-admin", int(time.time()))
print({"active": is_active(grant, int(time.time()))})
```

### 6.4 Explanation

The function creates a bounded grant with a unique request identifier. `is_active` checks the current time against the window, so a grant expires automatically. [[05-Just-in-Time-Access]] explains the pattern. A production system adds approval state, credential rotation at expiry, and recording. The example stores no credential.

### 6.5 Execution and Expected Output

Set `LAB_APPROVED_SECONDS` to a synthetic value and run. Expected output is `{"active": true}`. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The code fails closed if the time is outside the window. Limitations are that no approval is modeled and no AD change is made. A small test should assert that a grant is inactive before its start and after its expiry. [[31-Authorization-Unit-Tests]] covers test structure.

### 6.7 Vault Inventory Check

A companion script can list synthetic privileged accounts from AD using a read-only query and flag those not covered by a vault policy. [[16-Account-Discovery]] covers discovery, and [[14-Discovery-Engine]] covers the engine. A test should assert that a known synthetic privileged account appears in the list.

## 7. Advanced Topics

### 7.1 Tiering and PAM

Tiering limits where a privileged credential can be used. PAM enforces this by allowing checkout only to approved tier-one or tier-zero systems. [[45-Tiered-Administration]] explains the tiers. [[51-Domain-Controller-Security]] covers tier-zero protection. [[50-ACLs-and-DCSync-Rights]] covers the rights that cross tiers. A PAM policy that allows a tier-zero credential on a tier-two workstation defeats tiering.

### 7.2 Break-Glass Accounts

Emergency accounts must be available when the PAM vault or IdP is unavailable. They are stored offline under strict custody, and their use triggers a high-priority alert. [[03-Shared-and-Break-Glass-Accounts]] explains the pattern. [[20-Emergency-Access]] covers the workflow. A lab should test the procedure without exposing real credentials.

### 7.3 MFA and PAM

PAM checkout should require a strong factor, preferably phishing resistant. [[14-PAM-and-MFA]] explains the relationship. [[05-Phishing-Resistance]] explains why some factors are stronger. A checkout approved by a single weak factor is a weak control even if the vault is well protected.

### 7.4 Failure Modes and Audit

Failures include expired approvals, missed rotation, recording gaps, and direct access paths that bypass the gateway. Audit records should include the requester, approver, account, target, time window, and session identifier. [[41-Administrative-Session-Logging]] covers the logging. [[29-Identity-Audit-Trails]] covers the general model. [[42-Service-Account-Audit]] covers account reviews.

### 7.5 Scale Considerations

At scale, PAM must handle many simultaneous checkouts and recordings. The vault becomes a critical dependency, so it needs high availability and careful backup of encrypted data. Rotation must account for AD replication delay. [[09-Password-Rotation]] covers rotation. [[13-Replication]] covers replication. Capacity planning should include peak incident periods when many administrators need access at once.

### 7.6 Governance and Review

Every privileged account needs an owner, a purpose, and a review schedule. [[27-Service-Account-Governance]] covers service accounts. [[25-Access-Review-and-Certification]] covers certification. [[24-Identity-Governance-and-Administration]] covers oversight. A PAM report is useful only if someone acts on it. Review findings should lead to membership removal, credential rotation, or policy changes.

### 7.7 PAM and Zero Trust

Zero Trust requires continuous evaluation rather than trust based on network location. [[15-PAM-and-Zero-Trust]] explains the application to privileged access. A PAM gateway can enforce device posture, step-up authentication, and session monitoring. [[35-Zero-Trust-Identity-Principles]] explains the principles. [[36-Continuous-and-Context-Aware-Access]] shows the evaluation model.

## 8. How AD and PAM Depend on Each Other

AD defines which accounts are privileged and what those accounts can do. PAM controls how those accounts are accessed and used. Without AD, PAM has no privilege model to govern. Without PAM, AD privilege is exposed through standing accounts and unrecorded sessions.

The dependency is asymmetric but strong. AD can operate without PAM, as many small environments do. PAM needs a directory or identity authority to govern. When combined, AD group membership is the entitlement and PAM checkout is the controlled use of that entitlement. [[13-AD-and-RBAC]] explains how AD groups map to roles. [[12-AD-and-PAM]] returns to the pair from the integration index.

> [!important]+ Design rule
>
> Keep privileged accounts in AD under least privilege and tiering. Put their credentials in a vault, require approval and MFA for checkout, mediate every session, record it, and rotate credentials after use.

## 9. Common Mistakes and Misconceptions

- Treating a PAM product as a replacement for AD governance.
- Allowing standing domain administrator membership because "the vault controls use".
- Letting a tier-zero credential be used on a tier-two workstation.
- Forgetting break-glass procedures when the vault is unavailable.
- Ignoring direct access paths that bypass the gateway.
- Failing to rotate credentials after a session ends.

## 10. Summary

AD holds the privileged accounts and defines their power. PAM controls their storage, checkout, use, and recording. Tiering, just-in-time access, MFA, session mediation, rotation, and review form the control set. PAM reduces exposure but does not fix excessive privilege or poor AD governance.

## 11. Worked Scenario and Operational Review

### 11.1 Synthetic Privileged Session

A synthetic administrator requests access to a lab domain controller. PAM authenticates the administrator with a phishing-resistant factor, checks that the request is within policy, and obtains approval. The vault releases a time-bounded credential into a mediated session. The administrator performs maintenance. Every command is recorded. When the window expires, the credential is rotated and the session ends. AD group membership was not permanently changed; the vault controlled use rather than redefining privilege.

### 11.2 Attack Scenario

An attacker compromises a tier-two workstation and finds a cached privileged credential because an administrator once used it there. The attacker passes the hash to a domain controller. [[54-Pass-the-Hash-and-Ticket]] explains the technique. Tiering would have prevented the credential from ever being exposed on that workstation. [[45-Tiered-Administration]] explains the control. PAM would have mediated the session and rotated the credential afterward.

### 11.3 Review Questions

1. What does AD contribute to a PAM program?
2. What does PAM contribute to AD security?
3. Why is tiering important for privileged accounts?
4. What does just-in-time access reduce?
5. Why must sessions be mediated and recorded?
6. How does a break-glass account fit into the design?

### 11.4 Detailed Control Chain

The control chain has six links: discover the privileged account, place its credential in the vault, require strong authentication and approval for checkout, grant time-bounded access, mediate and record the session, and rotate the credential at the end. A weakness in any link reduces the value of the others. [[16-Account-Discovery]] covers discovery. [[17-Credential-Onboarding]] covers onboarding. [[18-Access-Request-and-Approval]] covers approval. [[19-Session-Establishment-and-Monitoring]] covers session handling. [[21-Credential-Revocation]] covers revocation.

### 11.5 Relationship to Other Domains

AD and PAM connect to Kerberos, LDAP, MFA, and Zero Trust. [[10-AD-and-Kerberos]] covers authentication tickets. [[11-AD-and-LDAP]] covers directory access. [[14-PAM-and-MFA]] covers factors. [[15-PAM-and-Zero-Trust]] covers continuous evaluation. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why PAM is a discipline, AD is a product, and Kerberos is a protocol.

## 12. Detailed Deployment Theory

### 12.1 Privilege Discovery

Discovery must find both obvious and hidden privileged accounts. Obvious accounts are members of built-in administrative groups. Hidden accounts include service accounts with rights on a subset of systems, local administrators on servers, accounts with Delegated rights, and accounts that can modify group policy. [[14-Discovery-Engine]] explains the mechanism. [[16-Account-Discovery]] covers the inventory. A discovery pass that only checks group membership misses the hidden set.

### 12.2 Credential Onboarding

Once discovered, credentials move into the vault under a controlled process. The original owner is recorded, the account purpose is documented, and the rotation schedule is set. [[17-Credential-Onboarding]] covers the process. A credential onboarded without an owner becomes an orphaned secret. [[34-Secret-Management]] explains secret governance.

### 12.3 Policy and Approval

PAM policy decides who may request which account, from which device, at what time, and with what approval. [[13-Approval-Workflow]] explains the workflow. [[18-Access-Request-and-Approval]] covers the request path. Policy should be expressed in terms of roles and attributes, not individual names, so that it scales. [[08-Authorization-and-RBAC-ABAC]] explains the models.

### 12.4 Session Isolation

Session isolation prevents the administrator from using the privileged session to reach unrelated systems or copy data. [[24-Session-Isolation]] covers the control. [[25-Command-Auditing]] covers command logging. In a lab, a session should be tested for the ability to reach a non-target system; if it can, isolation is incomplete.

### 12.5 Special AD Cases

AD has special accounts and objects that require extra care. The krbtgt account key must never be placed in a routine vault rotation without a carefully tested plan. [[56-Golden-and-Silver-Ticket]] explains why. AdminSDHolder protects certain objects from inheritance changes. [[49-AdminSDHolder-and-Security-Descriptors]] explains the mechanism. A PAM design should account for these AD-specific behaviors rather than treating every account identically.

### 12.6 Standing Privilege Versus Checkout

The central measurement in a PAM program is standing privilege: how many accounts hold powerful rights at rest. A vault does not reduce standing privilege unless membership is removed or made time-bounded. [[40-Temporary-Privileged-Access]] explains temporary grants. [[22-Least-Privilege-for-Admin]] explains the goal. A useful metric is the count of accounts with domain-wide rights at rest, which should trend downward. A second metric is the share of privileged sessions that passed through the gateway, which should trend upward toward one hundred percent.

These two metrics together reveal whether the program is real. A low checkout rate with high standing privilege means the vault is optional. A high checkout rate with high standing privilege means the vault adds recording but not much risk reduction. Both can be acceptable during migration, but they should be explicit rather than accidental.

### 12.7 AD Replication and Rotation

When a vault rotates an AD credential, the change must replicate to all domain controllers before the old credential is considered invalid. [[13-Replication]] explains replication. A rotation that ignores replication can lock out services at sites that still hold the old value. [[09-Password-Rotation]] covers rotation mechanics. A lab should include two domain controllers and verify that a rotated credential works at both after convergence. This is a practical detail that separates a design from a working deployment.

### 12.8 Service Accounts and Kerberos

Privileged service accounts with SPNs are a special case. Their keys support Kerberos service tickets, and weak keys enable Kerberoasting. [[53-Kerberoasting-and-AS-REP-Roasting]] explains the attack. [[29-SPN]] explains service principal names. A PAM program should either vault and rotate these keys or replace them with group-managed service accounts where possible. [[27-Service-Account-Governance]] covers the governance. [[38-Secret-Rotation]] covers rotation.

### 12.9 Detection in a PAM Environment

A PAM system generates rich events: checkout requests, approvals, credential releases, session commands, and rotations. Detection should look for checkouts outside normal hours, requests by unusual identities, sessions to unexpected targets, and commands that indicate reconnaissance. [[25-Command-Auditing]] covers command logging. [[29-Identity-Audit-Trails]] covers the trail. [[59-LDAP-Enumeration]] describes a reconnaissance pattern that may appear inside a privileged session.

### 12.10 Governance Ownership

PAM can fail for organizational reasons rather than technical ones. If no one owns the privileged account inventory, discovered accounts are never removed. If no one owns the approval policy, exceptions accumulate. [[24-Identity-Governance-and-Administration]] explains the governance discipline. [[25-Access-Review-and-Certification]] covers certification. [[27-Entitlement-Management]] covers entitlements. A sound program assigns an owner to each privileged account, each policy, and each report before deploying technology.

### 12.11 Final Integration View

AD and PAM are complementary layers. AD is a product and an architecture that defines privilege. PAM is a discipline and a product category that controls privileged use. Kerberos is a protocol used in AD authentication. RBAC and ABAC are models that can express PAM policy. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why keeping these categories distinct matters. [[12-AD-and-PAM]] returns to the pair from the integration index.

### 12.12 Recovery and Continuity

A PAM deployment must be available during an incident, because that is exactly when administrators need privileged access. An outage of the vault or the gateway can block incident response. [[20-Emergency-Access]] explains the emergency path. [[03-Shared-and-Break-Glass-Accounts]] describes break-glass accounts. The procedure should be tested in the lab, stored offline, and audited when used. A break-glass credential that is never tested is likely to fail when needed.

### 12.13 The Human Factor

PAM changes administrator workflow, so adoption depends on usability. A checkout process that takes longer than the task encourages workarounds, such as keeping a local administrative password. [[20-MFA-Fatigue]] describes a similar effect in MFA. [[03-Step-Up-and-Adaptive-Authentication]] shows how friction can be applied only when risk is high. A PAM program should measure workarounds, not only successful checkouts, because workarounds are where the risk accumulates.

A final consideration is the boundary between PAM and IAM governance. PAM manages the use of privileged accounts; IAM decides which identities should exist and what entitlements they should hold. [[24-Identity-Governance-and-Administration]] explains governance. [[19-Provisioning-and-Role-Assignment]] explains assignment. A new administrator should be provisioned through IAM, granted minimal AD rights, and then onboarded into PAM. A departure should remove the account and revoke the vault credential in one coordinated workflow. [[21-Suspension-and-Deprovisioning]] covers the leaver path.

## 13. Self-Check Questions and Answers

1. What does AD contribute to PAM? The privileged accounts, group membership, and rights that define what power exists. [[44-Domain-Administrator-Security]]
2. What does PAM contribute to AD security? Vaulting, approval, time-bounded checkout, session mediation, recording, and rotation. [[08-Credential-Vault-Architecture]]
3. Why is tiering important? A credential with domain-wide power must never be exposed on a lower-tier workstation. [[45-Tiered-Administration]]
4. What does just-in-time access reduce? Standing exposure of privileged rights, by granting them only for an approved window. [[05-Just-in-Time-Access]]
5. Why must sessions be mediated and recorded? Otherwise an administrator can bypass the gateway and no evidence exists. [[11-Session-Recording]]
6. How does a break-glass account fit? It provides emergency access when the vault or IdP is unavailable, with strict custody and alerts. [[03-Shared-and-Break-Glass-Accounts]]
7. Why must credentials be rotated after use? Any captured value becomes invalid, which limits replay. [[09-Password-Rotation]]
8. How does AD replication affect rotation? A change must reach every domain controller before the old value is considered invalid. [[13-Replication]]
9. Which AD accounts need special care? Service accounts with SPNs, because weak keys enable Kerberoasting. [[53-Kerberoasting-and-AS-REP-Roasting]]
10. What is standing privilege? Accounts that hold powerful rights at rest, independent of checkout. [[22-Least-Privilege-for-Admin]]
11. Why is PAM not a substitute for governance? A vault holding a domain administrator credential still grants domain-wide power when released. [[26-Separation-of-Duties-and-Least-Privilege]]
12. How does PAM relate to Zero Trust? It removes implicit trust from privileged paths through verification and continuous evaluation. [[15-PAM-and-Zero-Trust]]
13. What should a privileged checkout log include? Requester, approver, account, target, time window, and a session identifier, but never the credential. [[41-Administrative-Session-Logging]]

## References

- [Microsoft Learn: Privileged access management](https://learn.microsoft.com/security/identity/privileged-access-management) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [CISA: Secure by Design](https://www.cisa.gov/securebydesign) — CISA. Accessed 2026-11-27.
- [Microsoft Learn: Protected Users](https://learn.microsoft.com/windows-server/identity/ad-ds/manage/protected-users-security-group) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Tiered administration](https://learn.microsoft.com/windows-server/identity/ad-ds/plan/security-best-practices/implementing-least-privilege-administrative-models) — Microsoft. Accessed 2026-11-27.
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) — OWASP. Accessed 2026-11-27.
