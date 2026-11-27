---
title: IAM and CIS Controls
module: Identity and Access Management
category: Integration
difficulty: Intermediate
tags:
  - identity-and-access-management
  - integration
  - cis-controls
  - governance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - CIS Controls v8
  - CIS Controls v8.1
  - NIST SP 800-63-4
---

# IAM and CIS Controls

> [!info]+ Key idea
>
> CIS Controls are a prioritized set of practical security actions. Several controls depend directly on IAM: account inventory, administrative access, identity proofing, authentication, and access review. IAM turns those controls into working processes and evidence.

> [!warning]+ Authorized practice
>
> Model only synthetic accounts in a lab. Never export a real account inventory or real administrative group membership into notes. This note does not provide certification or assessment advice.

## 1. Introduction

The CIS Controls are a set of security actions published by the Center for Internet Security. Version 8 reorganized the controls into eleven categories, and version 8.1 is a maintenance update. The controls are prioritized so that organizations can start with the most effective actions. Several controls are about identity and access, including inventory of accounts, management of administrative access, and use of multi-factor authentication.

Identity and Access Management (IAM) is the discipline that governs identities through their lifecycle. [[09-Enterprise-IAM-Architecture]] introduces IAM architecture, and [[24-Identity-Governance-and-Administration]] introduces governance. The controls and the discipline are naturally aligned: CIS says what actions matter, and IAM implements them in systems and processes. [[18-IAM-and-CIS-Controls]] places the pair in the integration map.

This note connects IAM to the controls without duplicating the framework material in `12-Security-Standards-and-Frameworks/`. It uses path text for that domain. It focuses on the identity-related controls, the implementation patterns, and the evidence that shows a control is working.

## 2. Definitions and Boundaries

A CIS control is a recommended security action with safeguards that describe specific implementation steps. An inventory is a complete list of assets or accounts within a defined scope. A safeguard is a concrete action under a control. An implementation group is a tier of controls that reflects increasing maturity.

IAM implements controls through directories, identity providers, authentication policies, authorization models, approval workflows, review campaigns, and audit systems. [[11-Directory-Services-and-Identity-Stores]] covers directories. [[10-Identity-Providers-and-Service-Providers]] covers providers. [[12-Role-Based-Access-Control]] covers roles. [[28-Access-Request-and-Approval-Workflows]] covers approvals. [[25-Access-Review-and-Certification]] covers reviews.

> [!note+] Control versus implementation
>
> A CIS control is a recommended action. An IAM process is an implementation of that action. A product may support several controls, but owning a product is not the same as operating a control. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 2.1 Identity-Related Control Themes

| Theme | IAM implementation | Evidence |
|---|---|---|
| Inventory of accounts | Directory and IdP inventory reports | Account lists with owner and status |
| Administrative access | Tiering, PAM, limited membership | Group lists and checkout records |
| Identity proofing | Joiner verification steps | Proofing records |
| Authentication | MFA policy and factor management | Authentication logs |
| Access review | Certification campaigns | Review decisions and remediation |
| Service accounts | Governance and rotation | Owner, purpose, and rotation records |

[[22-Reconciliation-and-Orphaned-Accounts]] covers inventory gaps. [[44-Domain-Administrator-Security]] covers administrative groups. [[18-Account-Creation-and-Verification]] covers proofing. [[01-MFA-Fundamentals]] covers MFA. [[25-Access-Review-and-Certification]] covers review. [[27-Service-Account-Governance]] covers service accounts.

### 2.2 What the Controls Do Not Specify

The controls do not define protocols, token formats, or cryptographic algorithms. [[04-OAuth-and-OIDC]], [[07-SAML-and-SSO]], and [[11-Argon2id-bcrypt-scrypt-PBKDF2]] cover those. They do not define an assurance-level taxonomy. [[16-IAM-and-NIST-Digital-Identity]] covers NIST levels. They do not provide a management system. [[17-IAM-and-ISO-27001]] covers ISO 27001. [[19-IAM-and-OWASP-Broken-Access-Control]] covers the application vulnerability view.

## 3. Background and Evolution

Version 7 of the CIS Controls grouped actions into basic, foundational, and organizational categories. Version 8 reorganized them into eleven controls and introduced implementation groups. Version 8.1 is a maintenance update that refined wording and mapping. The identity-related emphasis remained consistent: know what accounts exist, control administrative access, use strong authentication, and review access.

The reason for this emphasis is practical. [[29-Brute-Force-and-Spraying]] explains credential attacks. [[28-Credential-Theft]] explains theft. [[44-Domain-Administrator-Security]] explains the value of administrative accounts. [[22-Reconciliation-and-Orphaned-Accounts]] explains orphan risk. [[25-Access-Review-and-Certification]] explains why standing access drifts. [[35-Zero-Trust-Identity-Principles]] explains the modern shift to identity as the control plane.

IAM matured alongside the controls. Early IAM projects focused on provisioning. [[14-Provisioning-and-Federation-Services]] covers provisioning and federation. Later projects added governance and review. [[24-Identity-Governance-and-Administration]] covers governance. [[27-Entitlement-Management]] covers entitlements. [[15-PAM-and-Zero-Trust]] covers privileged access in a modern architecture. [[20-Master-IAM-Architecture]] integrates the full picture.

## 4. Architecture: Controls Implemented by IAM

The following diagram maps controls to IAM components.

```mermaid
flowchart LR
  INV["Account inventory control"] --> ID["Directory and IdP"]
  ADM["Administrative access control"] --> PAM["PAM and tiering"]
  PROOF["Identity proofing control"] --> JOIN["Joiner workflow"]
  AUTHN["Authentication control"] --> MFA["MFA policy"]
  REV["Access review control"] --> CERT["Certification campaign"]
  SVC["Service account control"] --> GOV["Service account governance"]
  ID --> DATA["Identity data"]
  PAM --> DATA
  JOIN --> DATA
  MFA --> DATA
  CERT --> DATA
  GOV --> DATA
  DATA --> EVID["Evidence store"]
  MON["Monitoring"] -->|"signals"| DATA
```

The diagram shows that IAM components produce identity data, which becomes evidence. [[16-Audit-and-Monitoring-Systems]] covers monitoring. [[29-Identity-Audit-Trails]] covers evidence collection. [[20-Master-IAM-Architecture]] shows the technical architecture.

### 4.1 Inventory as a Foundation

An accurate account inventory is the foundation of the identity controls. [[22-Reconciliation-and-Orphaned-Accounts]] covers reconciliation. [[23-Dormant-Accounts-and-Certification]] covers dormant accounts. [[42-Service-Account-Audit]] covers service accounts. [[16-Account-Discovery]] covers discovery. [[14-Discovery-Engine]] covers engines. An inventory that misses cloud-only accounts, service accounts, or local administrator accounts is incomplete. [[30-Service-Accounts-and-Workload-Identity]] covers machine identities. [[03-Workload-and-Service-Identity]] covers workload identity.

Inventory should be generated from authoritative sources and refreshed on a schedule. [[11-Directory-Services-and-Identity-Stores]] covers directories. [[10-Identity-Providers-and-Service-Providers]] covers providers. [[14-Provisioning-and-Federation-Services]] covers provisioning. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why a source, a product, and a control are different things.

### 4.2 Administrative Access

Administrative accounts deserve the strongest controls. [[44-Domain-Administrator-Security]] covers domain administrators. [[45-Tiered-Administration]] covers tiering. [[46-Protected-Users]] covers protected accounts. [[23-Privileged-Account-Separation]] covers separation. [[22-Least-Privilege-for-Admin]] covers least privilege. [[12-AD-and-PAM]] covers PAM integration. [[14-PAM-and-MFA]] covers checkout factors.

```mermaid
flowchart TD
  A["Administrator requests access"] -->|"strong authentication"| M["MFA check"]
  M -->|"assurance sufficient"| P["Approval and policy check"]
  P -->|"approved"| V["Vault releases bounded credential"]
  V --> S["Mediated and recorded session"]
  S --> L["Log and rotate"]
  REV["Access review"] -->|"membership decision"| P
```

The diagram shows the control chain for administrative access. [[05-Just-in-Time-Access]] covers bounded access. [[11-Session-Recording]] covers recording. [[09-Password-Rotation]] covers rotation. [[25-Access-Review-and-Certification]] covers review.

## 5. Security Analysis

### 5.1 Assets

The assets are the account inventory, administrative group membership, authentication settings, service account credentials, and review records. An attacker who changes a group membership can grant access while leaving other controls intact. [[49-AdminSDHolder-and-Security-Descriptors]] covers protected objects. [[61-RBCD-and-ACL-Abuse]] covers ACL abuse. [[50-ACLs-and-DCSync-Rights]] covers directory rights.

### 5.2 Threats and Mitigations

| Threat | Control area | Mitigation |
|---|---|---|
| Orphaned accounts | Inventory | Reconciliation and leaver process |
| Excessive admin rights | Administrative access | Tiering and PAM |
| Password spraying | Authentication | MFA and rate limits |
| Phishing | Authentication | Phishing-resistant factors |
| Service account abuse | Service accounts | Owners and rotation |
| Review fatigue | Access review | Risk-ranked scope |

[[29-Brute-Force-and-Spraying]], [[30-Phishing-and-AiTM]], [[22-Real-Time-Phishing-Proxies]], and [[27-Service-Account-Governance]] cover these threats. [[05-Phishing-Resistance]] explains factor strength.

### 5.3 STRIDE View

Spoofing appears when weak authentication allows an attacker to claim an identity. Tampering targets inventory data and group membership. Repudiation is reduced by audit trails. Information disclosure appears when inventory or review reports leak. Denial of service can target the identity provider. Elevation of privilege appears when administrative access is not controlled. [[20-Horizontal-and-Vertical-Escalation]] explains the directions. [[07-Access-Control-Lists-and-Security-Descriptors]] covers enforcement.

### 5.4 Residual Risk

A control can be present but ineffective. [[19-IAM-and-OWASP-Broken-Access-Control]] explains application failures. [[15-PAM-and-Zero-Trust]] explains why continuous evaluation is needed. [[32-Session-Hijacking-and-Token-Theft]] covers session theft. [[31-MFA-Fatigue-and-Replay]] covers replay. [[29-Identity-Audit-Trails]] covers evidence limits. Residual risk should be recorded and reviewed. [[24-Identity-Governance-and-Administration]] explains governance.

## 6. Practical Implementation

### 6.1 Purpose

The example generates a synthetic account inventory report that supports the inventory control. It uses no real data.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later with no external packages. Values are synthetic.

### 6.3 Code

```python
import json
from dataclasses import dataclass, asdict

@dataclass(frozen=True)
class Account:
    account_id: str
    account_type: str
    owner: str
    active: bool
    last_login_days: int

def summarize(accounts: list[Account]) -> dict:
    total = len(accounts)
    active = sum(1 for a in accounts if a.active)
    dormant = [a.account_id for a in accounts if a.last_login_days > 90]
    unowned = [a.account_id for a in accounts if not a.owner]
    return {
        "total": total,
        "active": active,
        "dormant_ids": dormant,
        "unowned_ids": unowned,
    }

sample = [
    Account("synthetic-user-01", "human", "team-lab", True, 10),
    Account("synthetic-svc-01", "service", "", True, 200),
]
print(json.dumps(summarize(sample), sort_keys=True))
```

### 6.4 Explanation

The function counts accounts, flags dormant ones, and flags missing owners. [[22-Reconciliation-and-Orphaned-Accounts]] covers orphan detection. [[23-Dormant-Accounts-and-Certification]] covers dormant accounts. [[27-Service-Account-Governance]] covers service accounts. [[16-Account-Discovery]] covers discovery. A production version pulls from directory, IdP, cloud, and local sources and records the collection time. [[29-Identity-Audit-Trails]] covers the trail.

### 6.5 Execution and Expected Output

Run the script. Expected output shows two accounts, two active, one dormant identifier, and one unowned identifier. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Security and Limitations

The function contains no secrets and handles synthetic data. Limitations are that it has no source attribution and no deduplication. A small test should assert that a dormant account is flagged and an unowned account is flagged. [[31-Authorization-Unit-Tests]] covers test structure.

### 6.7 Evidence Records

A control is demonstrated by records, not by a script alone. [[29-Identity-Audit-Trails]] covers collection. [[31-Authorization-Audit-Logging]] covers decision logs. [[41-Administrative-Session-Logging]] covers privileged sessions. [[24-Identity-Governance-and-Administration]] explains oversight. [[25-Access-Review-and-Certification]] covers review.

## 7. Advanced Topics

### 7.1 Implementation Groups

Implementation groups help an organization prioritize. The earliest group focuses on basic hygiene, including inventory and strong authentication. IAM can support each group progressively. [[35-Zero-Trust-Identity-Principles]] explains the identity foundation. [[01-MFA-Fundamentals]] covers MFA. [[22-Reconciliation-and-Orphaned-Accounts]] covers inventory. [[12-AD-and-PAM]] covers privileged access. [[15-PAM-and-Zero-Trust]] covers advanced architecture. [[20-Master-IAM-Architecture]] shows the target state.

### 7.2 MFA Implementation

MFA is one of the highest-value controls. [[01-MFA-Fundamentals]] explains the concept. [[02-Factor-Independence]] explains independence. [[05-Phishing-Resistance]] explains strength. [[13-MFA-Method-Comparison]] compares methods. [[14-PAM-and-MFA]] covers privileged checkout. [[24-WebAuthn-Architecture]] covers WebAuthn. [[16-IAM-and-NIST-Digital-Identity]] provides assurance levels. A control that mandates "MFA" without defining strength can be satisfied by a weak factor. [[22-Real-Time-Phishing-Proxies]] explains why strength matters.

### 7.3 Administrative Inventory

Administrative inventory must include more than domain groups. [[44-Domain-Administrator-Security]] covers domain groups. [[27-Service-Account-Governance]] covers service accounts. [[36-Windows-Privileged-Account-Management]] covers Windows administration. [[35-Linux-Sudo-Configuration]] covers Linux administration. [[12-AD-and-PAM]] covers directory integration. [[24-Session-Isolation]] covers isolation. [[25-Command-Auditing]] covers auditing. [[26-Federation-Trust-Abuse]] covers federated privilege. [[30-Excessive-Trust]] covers over-trust.

### 7.4 Failure Modes and Audit

Failures include incomplete inventory, unowned service accounts, weak factors, missing reviews, and unmonitored privileged paths. [[22-Reconciliation-and-Orphaned-Accounts]], [[42-Service-Account-Audit]], [[31-MFA-Fatigue-and-Replay]], and [[12-AD-and-PAM]] cover these. [[29-Identity-Audit-Trails]] covers evidence. [[36-SSO-Audit-Logging]] covers correlation. [[31-Authorization-Audit-Logging]] covers decisions. [[17-Broken-Access-Control]] covers application failures.

### 7.5 Scale Considerations

At scale, inventories are large and change quickly. [[14-Discovery-Engine]] covers discovery. [[16-Audit-and-Monitoring-Systems]] covers monitoring. [[27-Entitlement-Management]] covers governance. [[09-Centralized-vs-Distributed-Authorization]] discusses architecture. [[08-Policy-Engines]] discusses engines. Risk ranking focuses effort. [[04-Authentication-Assurance-Levels]] informs priority. [[25-Access-Review-and-Certification]] covers review. [[23-Dormant-Accounts-and-Certification]] covers dormancy.

### 7.6 Governance and Review

A control is sustained by governance. [[24-Identity-Governance-and-Administration]] explains governance. [[25-Access-Review-and-Certification]] covers certification. [[26-Separation-of-Duties-and-Least-Privilege]] covers separation. [[27-Entitlement-Management]] covers entitlements. [[17-IAM-and-ISO-27001]] covers the management system. [[16-IAM-and-NIST-Digital-Identity]] covers assurance levels. [[19-IAM-and-OWASP-Broken-Access-Control]] covers application risk. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

## 8. How IAM and CIS Controls Depend on Each Other

CIS Controls need IAM to turn recommended actions into operating processes. Without account inventory, administrative controls, authentication, and review, the identity-related controls are only documents. IAM needs the controls for a prioritized target. Without them, an IAM program can overinvest in low-value features and underinvest in inventory and MFA.

The dependency is asymmetric. IAM can exist without CIS Controls. The controls can be adopted without a mature IAM program, but their identity themes would be hard to implement. [[18-IAM-and-CIS-Controls]] returns to the pair from the integration index.

> [!important]+ Design rule
>
> Start with a complete account inventory, then control administrative access, require strong MFA, govern service accounts, and review access on a schedule with recorded evidence.

## 9. Common Mistakes and Misconceptions

- Treating a product purchase as control implementation.
- Building an inventory that omits cloud, service, or local accounts.
- Mandating MFA without defining factor strength.
- Reviewing every account equally instead of ranking by risk.
- Failing to record remediation of review findings.
- Ignoring session security after strong authentication.

## 10. Summary

CIS Controls provide prioritized security actions. IAM implements the identity-related ones through inventory, administrative controls, proofing, authentication, review, and service account governance. The controls define what matters; IAM makes them operate and produces evidence. [[18-IAM-and-CIS-Controls]] returns to the pairing.

## 11. Worked Scenario and Operational Review

### 11.1 Synthetic Control Implementation

A synthetic organization builds an account inventory from a directory, an identity provider, and a lab cloud tenant. A service account with no owner is flagged. [[27-Service-Account-Governance]] covers the fix. A dormant human account is flagged. [[23-Dormant-Accounts-and-Certification]] covers the review. Administrative membership is compared to an approved list. [[44-Domain-Administrator-Security]] covers the group. MFA strength is checked against the policy. [[05-Phishing-Resistance]] explains the standard. [[29-Identity-Audit-Trails]] records the results.

### 11.2 Review Scenario

A quarterly review finds that administrative checkout records exist but direct paths bypass the gateway. [[12-Privileged-Access-Gateway]] covers the gateway. [[30-Authorization-Testing]] covers finding gaps. [[15-PAM-and-Zero-Trust]] covers continuous evaluation. The finding leads to a corrective action with an owner and due date. [[24-Identity-Governance-and-Administration]] explains oversight.

### 11.3 Review Questions

1. What is a CIS safeguard?
2. Why is account inventory a foundation?
3. Which administrative controls does IAM implement?
4. Why is "MFA" too vague as a control statement?
5. What evidence should a review produce?
6. How do IAM and CIS Controls depend on each other?

### 11.4 Detailed Evidence Mapping

Inventory evidence is a timestamped list with sources. Administrative evidence is a membership list plus checkout and session records. Authentication evidence is a log with factor types and assurance levels. Review evidence is a decision record with approver and remediation. [[29-Identity-Audit-Trails]], [[41-Administrative-Session-Logging]], [[36-SSO-Audit-Logging]], and [[25-Access-Review-and-Certification]] cover the sources. [[24-Identity-Governance-and-Administration]] explains oversight. Evidence should be protected and retained. [[51-Domain-Controller-Security]] discusses protecting high-value systems.

### 11.5 Relationship to Other Frameworks

CIS Controls are actionable. ISO 27001 is a management system. [[17-IAM-and-ISO-27001]] covers ISO. NIST SP 800-63-4 defines identity assurance levels. [[16-IAM-and-NIST-Digital-Identity]] covers NIST. OWASP focuses on application risk. [[19-IAM-and-OWASP-Broken-Access-Control]] covers OWASP. [[20-Master-IAM-Architecture]] integrates them. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why a control set, a standard, and a discipline are different categories.

## 12. Detailed Implementation Theory

### 12.1 Inventory Design

An inventory should answer four questions for every account: who owns it, what type it is, whether it is active, and when it was last used. [[03-Workload-and-Service-Identity]] covers machine identities. [[04-Device-and-Application-Identity]] covers devices. [[30-Service-Accounts-and-Workload-Identity]] covers service accounts. [[02-Human-and-Machine-Identity]] covers the human and machine distinction. [[08-Identity-Repositories]] covers repositories. [[22-Reconciliation-and-Orphaned-Accounts]] covers gaps. A field that cannot be populated is a finding, not a blank to ignore.

### 12.2 Administrative Control Depth

Administrative control has four layers: membership, authentication, use, and review. [[44-Domain-Administrator-Security]] covers membership. [[14-PAM-and-MFA]] covers authentication. [[12-AD-and-PAM]] covers use. [[25-Access-Review-and-Certification]] covers review. [[23-Privileged-Account-Separation]] covers separation. [[45-Tiered-Administration]] covers tiers. [[22-Least-Privilege-for-Admin]] covers the principle. [[24-Session-Isolation]] covers isolation. A weakness in one layer cannot be fully compensated by strength in another.

### 12.3 Authentication Control Quality

A quality authentication control defines the required strength, enforces it centrally, records the achieved level, and handles recovery as strongly as login. [[04-Authentication-Assurance-Levels]] defines levels. [[29-MFA-Middleware]] covers enforcement. [[36-SSO-Audit-Logging]] covers evidence. [[34-Weak-Recovery-Workflows]] covers recovery. [[10-Password-Reset-Security]] covers reset. [[24-Weak-Enrollment-and-Recovery]] covers enrollment. [[05-Phishing-Resistance]] explains strength. [[22-Real-Time-Phishing-Proxies]] explains the attack. [[02-Factor-Independence]] explains independence.

### 12.4 Review Process Quality

A quality review is risk-ranked, evidence-based, and closed-loop. [[25-Access-Review-and-Certification]] covers certification. [[27-Entitlement-Management]] covers entitlements. [[23-Dormant-Accounts-and-Certification]] covers dormancy. [[30-Authorization-Testing]] covers testing. [[31-Authorization-Audit-Logging]] covers decisions. [[24-Identity-Governance-and-Administration]] covers oversight. [[19-Provisioning-and-Role-Assignment]] covers assignment. [[21-Suspension-and-Deprovisioning]] covers removal. A review that ends with a spreadsheet and no changes is not a control.

### 12.5 Final Integration View

CIS Controls are a prioritized action set. IAM is a discipline that implements identity controls. Kerberos is a protocol. Active Directory is a product. RBAC is a model. Zero Trust is an architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories. [[18-IAM-and-CIS-Controls]] returns to the pairing. [[20-Master-IAM-Architecture]] shows the integrated architecture. [[21-End-to-End-Identity-Flow]] shows the lifecycle sequence that produces the evidence.

## 13. Detailed Practice

### 13.1 Building the Inventory

Inventory begins with source enumeration. Sources include the directory, the identity provider, local operating system accounts, cloud identity services, database accounts, application-local accounts, and service identities. [[11-Directory-Services-and-Identity-Stores]] covers directories. [[10-Identity-Providers-and-Service-Providers]] covers providers. [[30-Service-Accounts-and-Workload-Identity]] covers service accounts. [[32-Short-Lived-Credentials-and-Workload-Federation]] covers workload credentials. [[34-Secret-Management]] covers secrets. Each source should have an owner and a refresh schedule. [[22-Reconciliation-and-Orphaned-Accounts]] covers gaps.

Deduplication matters. The same human may appear in a directory, an identity provider, and a cloud tenant. [[07-Identity-vs-Account-vs-Principal-vs-Credential]] explains the difference between an identity and an account. [[05-Identity-Attributes]] covers attributes that can link accounts. [[08-Identity-Repositories]] covers repositories. A report that counts accounts without linking them to identities overstates the number of people and understates the risk of one person holding many powerful accounts.

### 13.2 Administrative Access Design

Administrative design starts with a list of what must be administered. [[22-Least-Privilege-for-Admin]] explains the principle. [[06-Just-Enough-Administration]] covers scope. [[05-Just-in-Time-Access]] covers time. [[23-Privileged-Account-Separation]] covers separation. [[45-Tiered-Administration]] covers tiers. [[44-Domain-Administrator-Security]] covers the most powerful group. [[46-Protected-Users]] covers protected accounts. [[03-Shared-and-Break-Glass-Accounts]] covers emergency accounts. [[12-AD-and-PAM]] covers directory integration. [[15-PAM-and-Zero-Trust]] covers continuous evaluation. Each of these is a control decision supported by IAM.

### 13.3 Authentication Control Decisions

The organization should decide, in writing, which factors are acceptable at which assurance levels. [[04-Authentication-Assurance-Levels]] explains levels. [[02-Factor-Independence]] explains independence. [[05-Phishing-Resistance]] explains resistance. [[10-Hardware-Security-Keys]] covers hardware keys. [[07-TOTP]] covers TOTP. [[09-Push-Notification-MFA]] covers push. [[11-Smart-Cards-and-Certificate-MFA]] covers smart cards. [[13-MFA-Method-Comparison]] compares methods. [[14-PAM-and-MFA]] applies them to privileged access. [[16-IAM-and-NIST-Digital-Identity]] provides the authoritative level model.

A weak decision is to mandate "two factors" without saying whether they must be independent. [[03-Step-Up-and-Adaptive-Authentication]] shows how to apply friction where risk is high. [[20-MFA-Fatigue]] explains what happens when prompts are excessive. [[22-Real-Time-Phishing-Proxies]] explains why phishable factors can fail. [[24-WebAuthn-Architecture]] covers the strongest browser-based option. [[26-Origin-Binding-and-Challenge-Validation]] explains the validation requirement.

### 13.4 Service Account Governance

Service accounts are a common control gap. [[30-Service-Accounts-and-Workload-Identity]] introduces them. [[27-Service-Account-Governance]] covers governance. [[34-Secret-Management]] covers secrets. [[38-Secret-Rotation]] covers rotation. [[26-Secrets-Protection]] covers protection. [[15-Secrets-Management-and-PIG]] covers a product pattern. [[42-Service-Account-Audit]] covers auditing. [[27-Entitlement-Management]] covers entitlements. [[31-Authorization-Audit-Logging]] covers decisions. [[29-Identity-Audit-Trails]] covers evidence. A service account with no owner, no purpose, and no rotation is a finding under several control themes.

### 13.5 Review and Remediation

A review should produce change. [[25-Access-Review-and-Certification]] covers certification. [[23-Dormant-Accounts-and-Certification]] covers dormancy. [[22-Reconciliation-and-Orphaned-Accounts]] covers orphans. [[21-Suspension-and-Deprovisioning]] covers removal. [[20-Access-Changes-and-Temporary-Access]] covers changes. [[27-Entitlement-Management]] covers entitlements. [[24-Identity-Governance-and-Administration]] covers oversight. [[17-Joiner-Mover-Leaver]] covers the lifecycle. [[30-Authorization-Testing]] covers validation. A closed-loop review records what changed, who approved it, and when it took effect.

### 13.6 Measurement

Measurement turns controls into a program. [[16-Audit-and-Monitoring-Systems]] covers collection. [[29-Identity-Audit-Trails]] covers trails. [[36-SSO-Audit-Logging]] covers correlation. [[04-Authentication-Assurance-Levels]] informs factor metrics. [[14-PAM-and-MFA]] informs privileged metrics. [[35-Zero-Trust-Identity-Principles]] explains the architecture. [[15-PAM-and-Zero-Trust]] connects architecture to controls. [[24-Identity-Governance-and-Administration]] explains ownership. A metric without an owner is a number, not a control.

### 13.7 Final Note

The controls are prioritized for a reason. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why knowing which category a control belongs to helps design. [[18-IAM-and-CIS-Controls]] returns to the pairing. [[17-IAM-and-ISO-27001]] provides the management view. [[16-IAM-and-NIST-Digital-Identity]] provides the assurance view. [[19-IAM-and-OWASP-Broken-Access-Control]] provides the application view. [[20-Master-IAM-Architecture]] integrates the technical system.

### 13.8 Common Failure Patterns

Three failures recur in control programs. The first is inventory without ownership, where a list exists but nobody maintains it. The second is authentication without strength definition, where a factor exists but is phishable. The third is review without remediation, where findings accumulate without change. [[22-Reconciliation-and-Orphaned-Accounts]], [[05-Phishing-Resistance]], and [[25-Access-Review-and-Certification]] address them. [[24-Identity-Governance-and-Administration]] explains why ownership matters. [[24-Weak-Enrollment-and-Recovery]] and [[34-Weak-Recovery-Workflows]] explain why the weakest path determines the effective control strength.

### 13.9 Relationship to Lab Work

A lab can demonstrate each identity control without real data. Create synthetic accounts, assign a synthetic role, authenticate with a synthetic factor, generate a review flag, and record the remediation. [[21-End-to-End-Identity-Flow]] shows the complete sequence. [[31-Authorization-Unit-Tests]] covers test structure. [[29-Identity-Audit-Trails]] covers evidence. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why a lab exercise tests a control implementation, not a protocol or a product. [[18-IAM-and-CIS-Controls]] returns to the pairing.

A final practical note concerns prioritization. An organization should not try to implement every identity control at once. [[35-Zero-Trust-Identity-Principles]] explains the identity foundation. [[01-MFA-Fundamentals]] covers the highest-value authentication control. [[22-Reconciliation-and-Orphaned-Accounts]] covers the inventory foundation. [[15-PAM-and-Zero-Trust]] covers the advanced state. [[20-Master-IAM-Architecture]] shows the target. A phased program that produces evidence at each phase is more durable than a large project that produces nothing until the end.

## 13. Self-Check Questions and Answers

1. What is a CIS safeguard? A specific implementation action under a control. [[18-IAM-and-CIS-Controls]]
2. Why is account inventory a foundation? Controls cannot protect accounts that nobody knows exist. [[22-Reconciliation-and-Orphaned-Accounts]]
3. Which administrative controls does IAM implement? Tiering, limited membership, PAM checkout, recording, and review. [[44-Domain-Administrator-Security]]
4. Why is 'MFA' too vague as a control statement? It does not say whether factors are independent or phishing resistant. [[02-Factor-Independence]]
5. What evidence should a review produce? Risk-ranked decisions, approver identity, and recorded remediation. [[25-Access-Review-and-Certification]]
6. How do IAM and CIS Controls depend on each other? The controls say what matters; IAM implements and evidences it. [[18-IAM-and-CIS-Controls]]
7. Which sources belong in an inventory? Directory, IdP, local OS accounts, cloud identity, databases, applications, and service identities. [[11-Directory-Services-and-Identity-Stores]]
8. Why must an inventory link accounts to identities? A person with many powerful accounts is a larger risk than account count alone suggests. [[07-Identity-vs-Account-vs-Principal-vs-Credential]]
9. What are the four layers of administrative control? Membership, authentication, use, and review. [[12-AD-and-PAM]]
10. What is a quality authentication control? It defines required strength, enforces centrally, records achieved level, and protects recovery. [[34-Weak-Recovery-Workflows]]
11. What is a closed-loop review? One that records what changed, who approved it, and when it took effect. [[21-Suspension-and-Deprovisioning]]
12. How does implementation-group thinking help? It lets a program deliver value progressively instead of attempting everything at once. [[35-Zero-Trust-Identity-Principles]]
13. What is the most common inventory failure? A list with no owner and no refresh schedule. [[14-Discovery-Engine]]

## 15. Additional Design Considerations

### 15.1 Control Evidence in Practice

Each identity control should produce a record that can be inspected. [[29-Identity-Audit-Trails]] covers collection. [[18-Account-Creation-and-Verification]] covers creation evidence. [[28-Access-Request-and-Approval-Workflows]] covers approval records. [[19-Provisioning-and-Role-Assignment]] covers assignment. [[31-Authorization-Audit-Logging]] covers decisions. [[36-SSO-Audit-Logging]] covers federation. [[41-Administrative-Session-Logging]] covers privileged sessions. [[25-Access-Review-and-Certification]] covers certification. [[21-Suspension-and-Deprovisioning]] covers removal. [[24-Identity-Governance-and-Administration]] explains oversight. [[18-IAM-and-CIS-Controls]] returns to the controls. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why evidence is a discipline concern.

### 15.2 Privileged Control Depth

Privileged control has four layers. [[44-Domain-Administrator-Security]] covers membership. [[14-PAM-and-MFA]] covers authentication. [[12-AD-and-PAM]] covers use. [[25-Access-Review-and-Certification]] covers review. [[45-Tiered-Administration]] covers tiers. [[46-Protected-Users]] covers protected accounts. [[23-Privileged-Account-Separation]] covers separation. [[22-Least-Privilege-for-Admin]] covers the principle. [[05-Just-in-Time-Access]] covers time. [[06-Just-Enough-Administration]] covers scope. [[11-Session-Recording]] covers evidence. [[24-Session-Isolation]] covers isolation. [[09-Password-Rotation]] covers rotation. [[03-Shared-and-Break-Glass-Accounts]] covers emergency accounts. [[15-PAM-and-Zero-Trust]] covers continuous evaluation. [[18-IAM-and-CIS-Controls]] returns to the control set.

### 15.3 Authentication Control Quality

A quality authentication control defines strength, enforces centrally, records achievement, and protects recovery. [[04-Authentication-Assurance-Levels]] defines levels. [[29-MFA-Middleware]] covers enforcement. [[36-SSO-Audit-Logging]] covers evidence. [[34-Weak-Recovery-Workflows]] covers recovery. [[10-Password-Reset-Security]] covers reset. [[24-Weak-Enrollment-and-Recovery]] covers enrollment. [[05-Phishing-Resistance]] explains strength. [[02-Factor-Independence]] explains independence. [[22-Real-Time-Phishing-Proxies]] explains the attack. [[24-WebAuthn-Architecture]] covers the strongest browser option. [[26-Origin-Binding-and-Challenge-Validation]] covers validation. [[13-MFA-Method-Comparison]] compares methods. [[16-IAM-and-NIST-Digital-Identity]] provides the authoritative model. [[18-IAM-and-CIS-Controls]] returns to the controls.

### 15.4 Review and Measurement

[[25-Access-Review-and-Certification]] covers certification. [[23-Dormant-Accounts-and-Certification]] covers dormancy. [[22-Reconciliation-and-Orphaned-Accounts]] covers orphans. [[27-Entitlement-Management]] covers entitlements. [[16-Audit-and-Monitoring-Systems]] covers measurement. [[04-Authentication-Assurance-Levels]] informs factor metrics. [[14-PAM-and-MFA]] informs privileged metrics. [[24-Identity-Governance-and-Administration]] covers ownership. [[17-IAM-and-ISO-27001]] covers management review. [[20-Master-IAM-Architecture]] shows the target. [[21-End-to-End-Identity-Flow]] shows the sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] explains categories. [[18-IAM-and-CIS-Controls]] returns to the prioritized actions.

### 15.5 Final Note

The controls are prioritized for a reason. [[35-Zero-Trust-Identity-Principles]] explains the identity foundation. [[01-MFA-Fundamentals]] covers the highest-value authentication control. [[22-Reconciliation-and-Orphaned-Accounts]] covers inventory. [[15-PAM-and-Zero-Trust]] covers the advanced state. [[20-Master-IAM-Architecture]] shows the target. [[18-IAM-and-CIS-Controls]] returns to the pairing. A phased program that produces evidence at each phase is more durable than a large project that produces nothing until the end.

## 16. Closing Notes on Control Operation

### 16.1 From Inventory to Action

An inventory becomes useful only when it leads to action. [[22-Reconciliation-and-Orphaned-Accounts]] explains how gaps are found. [[23-Dormant-Accounts-and-Certification]] explains how dormant accounts are treated. [[27-Service-Account-Governance]] covers service account owners. [[42-Service-Account-Audit]] covers audits. [[28-Access-Request-and-Approval-Workflows]] covers the approval that should precede creation. [[17-Joiner-Mover-Leaver]] covers the full lifecycle. [[21-Suspension-and-Deprovisioning]] covers removal. [[29-Identity-Audit-Trails]] records each step. [[24-Identity-Governance-and-Administration]] explains oversight. [[18-IAM-and-CIS-Controls]] returns to the control set. A list that nobody acts on is not an inventory control.

### 16.2 Common Deployment Sequence

A practical sequence starts with source enumeration, [[14-Discovery-Engine]], then identity data cleanup, [[22-Reconciliation-and-Orphaned-Accounts]], then administrative control, [[44-Domain-Administrator-Security]], then MFA, [[05-Phishing-Resistance]], then service account governance, [[27-Service-Account-Governance]], then review, [[25-Access-Review-and-Certification]]. [[20-Master-IAM-Architecture]] shows the target. [[21-End-to-End-Identity-Flow]] shows the sequence. [[35-Zero-Trust-Identity-Principles]] provides the principle. [[15-PAM-and-Zero-Trust]] provides the advanced state. [[17-IAM-and-ISO-27001]] provides the management frame. [[16-IAM-and-NIST-Digital-Identity]] provides assurance. [[19-IAM-and-OWASP-Broken-Access-Control]] provides the application view. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories. [[18-IAM-and-CIS-Controls]] returns to the prioritized actions.

### 16.3 Final Synthesis

CIS Controls and IAM are complementary. The controls identify actions that reduce risk. IAM implements those actions with owned processes and evidence. [[18-IAM-and-CIS-Controls]] returns to the pairing. [[20-Master-IAM-Architecture]] shows the architecture. [[21-End-to-End-Identity-Flow]] shows the lifecycle. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories. A program that treats controls as projects with owners, evidence, and review will sustain them. A program that treats them as a one-time checklist will drift.

## References

- [CIS Controls v8](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [CISA: Secure by Design](https://www.cisa.gov/securebydesign) — CISA. Accessed 2026-11-27.
