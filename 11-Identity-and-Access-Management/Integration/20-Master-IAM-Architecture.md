---
title: Master IAM Architecture
module: Identity and Access Management
category: Integration
difficulty: Advanced
tags:
  - identity-and-access-management
  - integration
  - architecture
  - master-notes
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-207 Zero Trust Architecture
  - NIST SP 800-63-4
  - RFC 9700
  - OASIS SAML 2.0
---

# Master IAM Architecture

> [!info]+ Key idea
>
> A master IAM architecture connects identity data, proofing, authentication, MFA, federation, authorization, privileged access, session management, and audit into one system. No single protocol covers it. The architecture assigns each responsibility to a component and makes the boundaries explicit.

> [!warning]+ Authorized practice
>
> Model only synthetic identities and local lab services. Never diagram a production identity environment with real accounts, endpoints, or credentials. Never treat a diagram as a security proof; it is a design tool.

## 1. Introduction

This note integrates all eleven topics of the IAM module into one architecture. It does not repeat their full explanations. Instead it shows how the pieces fit together, which data crosses each boundary, and where trust is placed. [[09-Enterprise-IAM-Architecture]] introduces the enterprise architecture, and [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories used here.

The architecture has one central idea: identity is the control plane. [[35-Zero-Trust-Identity-Principles]] explains why. In a modern environment, users work remotely, applications run in clouds, and network location is not a reliable trust signal. [[15-PAM-and-Zero-Trust]] extends the idea to privileged access. [[09-Cloud-SSO]] and [[11-Identity-Broker]] show how identities cross organizational boundaries.

The reader should approach this note as a map. Each component links to a more detailed note. The map itself explains the relationships: where identity data originates, how a login becomes a session, how a session becomes an access decision, and how the whole cycle is governed and reviewed. [[21-End-to-End-Identity-Flow]] walks through the same system in time order.

## 2. Architectural Principles

The design follows six principles.

- Separate identity data from authentication. The directory stores facts; the authentication service proves a presenter controls a credential. [[11-Directory-Services-and-Identity-Stores]], [[12-Authentication-and-Authorization-Services]]
- Separate authentication from authorization. A login proves an identity; a decision grants an action. [[01-Authentication-vs-Authorization]], [[08-Authorization-and-RBAC-ABAC]]
- Put enforcement on every resource path. A policy that is not enforced is not a control. [[13-PDP-PEP-PIP-PAP]], [[25-Permission-Middleware]]
- Carry assurance across boundaries. A level that disappears at a protocol boundary cannot be enforced downstream. [[17-Authentication-Context]], [[04-Authentication-Assurance-Levels]]
- Govern the lifecycle. Identities and entitlements must be created, changed, reviewed, and removed. [[17-Joiner-Mover-Leaver]], [[25-Access-Review-and-Certification]]
- Record evidence. Every control should produce a record that can be reviewed later. [[29-Identity-Audit-Trails]], [[31-Authorization-Audit-Logging]]

> [!note]+ Principle versus component
>
> A principle is a design rule. A component is a system that performs a function. A protocol is a wire format. A product is a vendor implementation. [[22-Protocols-Architectures-Products-and-Disciplines]] explains all five categories.

### 2.1 What the Architecture Is Not

This is not a single product. No vendor product implements every component. It is not a protocol, because OAuth, OIDC, SAML, Kerberos, and LDAP each cover only part of the picture. [[04-OAuth-and-OIDC]], [[07-SAML-and-SSO]], [[10-AD-and-Kerberos]], and [[11-AD-and-LDAP]] show the scope of each. It is not a standard, because standards define requirements rather than an organization's operating model. [[16-IAM-and-NIST-Digital-Identity]], [[17-IAM-and-ISO-27001]], and [[18-IAM-and-CIS-Controls]] place standards in context.

The architecture is a reference model: a structured way to reason about responsibilities, data flows, and trust boundaries. [[20-Master-IAM-Architecture]] returns to it from the integration index. [[21-End-to-End-Identity-Flow]] adds the time dimension.

## 3. Component Map

The following diagram shows the master architecture. It is intentionally dense; each component is explained below.

```mermaid
flowchart TD
  subgraph GOV["Governance plane"]
    POL["Policy and assurance requirements"]
    JML["Joiner mover leaver workflows"]
    REV["Access review and certification"]
    AUD["Audit and monitoring"]
  end

  subgraph DATA["Identity data plane"]
    SRC["Authoritative HR and identity sources"]
    DIR["Directory and identity store"]
    ATTR["Attribute and entitlement store"]
  end

  subgraph AUTHN["Authentication plane"]
    IDP["Identity provider and authentication service"]
    MFA["MFA and authenticator management"]
    SESS["Token and session service"]
  end

  subgraph FED["Federation plane"]
    OAUTH["OAuth authorization server"]
    OIDC["OIDC provider"]
    SAML["SAML identity provider"]
    BROKER["Identity broker"]
  end

  subgraph AUTHZ["Authorization plane"]
    PDP["Policy decision point"]
    PIP["Policy information point"]
    PEP["Policy enforcement points"]
  end

  subgraph PRIV["Privileged plane"]
    VAULT["Credential vault"]
    GW["Privileged access gateway"]
    PAM["PAM policy and approval"]
  end

  RES["Applications APIs and infrastructure"]

  SRC -->|"identity facts"| DIR
  DIR -->|"attributes"| ATTR
  POL -->|"sets levels"| IDP
  POL -->|"sets rules"| PDP
  POL -->|"sets approval"| PAM
  JML -->|"create change remove"| DIR
  REV -->|"certify or revoke"| ATTR
  DIR -->|"account and verifier data"| IDP
  ATTR -->|"attributes and entitlements"| PIP
  IDP -->|"authentication events"| MFA
  MFA -->|"assurance level"| SESS
  SESS -->|"session or token"| RES
  IDP --> OAUTH
  OAUTH --> OIDC
  OAUTH --> RES
  SAML --> BROKER
  OIDC --> BROKER
  BROKER --> RES
  PIP -->|"attributes"| PDP
  PDP -->|"decision"| PEP
  PEP -->|"guard"| RES
  PAM -->|"approval"| VAULT
  VAULT -->|"bounded credential"| GW
  GW -->|"mediated session"| RES
  RES -->|"access and decision events"| AUD
  IDP -->|"authentication events"| AUD
  PEP -->|"decision events"| AUD
  AUD -->|"signals"| REV
  AUD -->|"signals"| POL
```

The diagram has six planes. Governance sets rules and reviews outcomes. Identity data holds facts. Authentication produces sessions with assurance. Federation carries identity across boundaries. Authorization makes and enforces decisions. Privileged access controls powerful accounts. [[09-Enterprise-IAM-Architecture]] describes the architecture in more detail, and [[13-PDP-PEP-PIP-PAP]] explains the decision components.

### 3.1 Governance Plane

Governance decides which identities may exist, what assurance they require, and which entitlements are appropriate. [[24-Identity-Governance-and-Administration]] explains the discipline. [[26-Separation-of-Duties-and-Least-Privilege]] explains the goals. [[27-Entitlement-Management]] covers entitlements. [[25-Access-Review-and-Certification]] covers review. [[29-Identity-Audit-Trails]] covers evidence. [[17-Joiner-Mover-Leaver]] covers the lifecycle.

Frameworks inform this plane. [[16-IAM-and-NIST-Digital-Identity]] provides assurance levels. [[17-IAM-and-ISO-27001]] provides a management system. [[18-IAM-and-CIS-Controls]] provides prioritized controls. [[19-IAM-and-OWASP-Broken-Access-Control]] connects to application risk. [[15-PAM-and-Zero-Trust]] connects to architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why governance is a discipline rather than a product.

### 3.2 Identity Data Plane

The data plane holds authoritative facts: who exists, what attributes they have, and what entitlements they hold. [[05-Identity-Attributes]] explains attributes. [[08-Identity-Repositories]] covers repositories. [[11-Directory-Services-and-Identity-Stores]] covers directories. [[01-Digital-Identity]] and [[07-Identity-vs-Account-vs-Principal-vs-Credential]] clarify the terms. [[18-Attribute-Sources]] explains authoritative sources. [[11-AD-and-LDAP]] and [[13-AD-and-RBAC]] show an Active Directory implementation. [[35-Shared-Identity-Authentication]] discusses shared identities.

Data quality determines decision quality. [[22-Reconciliation-and-Orphaned-Accounts]] covers gaps. [[23-Dormant-Accounts-and-Certification]] covers dormant accounts. [[21-Suspension-and-Deprovisioning]] covers removal. [[34-Secret-Management]] covers secrets held alongside identity data. [[30-Service-Accounts-and-Workload-Identity]] covers machine identities.

### 3.3 Authentication Plane

The authentication plane proves that a presenter controls the credential bound to an identity. [[01-Authentication-Fundamentals]] explains the process. [[03-Authentication-Factors]] covers factors. [[05-Password-Storage-and-Hashing]] and [[11-Argon2id-bcrypt-scrypt-PBKDF2]] cover password storage. [[12-Public-Key-Cryptography-Authentication]] and [[14-Mutual-TLS]] cover key-based methods. [[22-Passwordless-Authentication]] and [[24-WebAuthn-Architecture]] cover passwordless authentication. [[29-Brute-Force-and-Spraying]] and [[30-Phishing-and-AiTM]] cover attacks.

MFA raises assurance. [[01-MFA-Fundamentals]], [[02-Factor-Independence]], [[05-Phishing-Resistance]], and [[07-TOTP]] cover the mechanisms. [[01-IAM-and-Authentication]] connects the plane to governance. [[02-Authentication-and-MFA]] connects authentication to MFA. [[03-Authentication-and-OAuth]] explains the boundary with OAuth. [[04-Authentication-Assurance-and-Sessions]] connects assurance to sessions. [[15-Token-and-Session-Services]] covers the session service.

### 3.4 Federation Plane

Federation carries authentication and authorization results across organizational or protocol boundaries. [[02-Identity-Federation]] and [[04-Federation-and-Trust]] introduce the model. [[11-Trust-Relationships]] covers trust lifecycle. [[10-Identity-Providers-and-Service-Providers]] explains the roles. [[11-Identity-Broker]] explains brokering.

OAuth 2.0 delegates API access. [[01-OAuth-2.0-Fundamentals]], [[04-OAuth-and-OIDC]], and [[30-RFC-9700-OAuth-Security-BCP]] cover it. OIDC adds identity. [[01-OpenID-Connect-Fundamentals]], [[03-ID-Token-vs-Access-Token]], and [[27-ID-Token-Validation-Steps]] cover it. SAML carries XML assertions. [[01-SAML-Fundamentals]], [[37-SAML-Assertion-Validation-Steps]], and [[07-SAML-and-SSO]] cover it. [[05-OAuth-and-SSO]], [[06-OIDC-and-SSO]], and [[07-SAML-and-SSO]] show each protocol's SSO role. [[01-SSO-Fundamentals]] and [[17-SSO-Protocol-Comparison]] give the broader view.

### 3.5 Authorization Plane

The authorization plane makes decisions and enforces them. [[01-Authentication-vs-Authorization]] separates it from authentication. [[02-Subject-Object-Action-and-Permission]] defines its elements. [[05-Access-Decision-Flow]] covers the flow. [[06-Policy-Architecture-PDP-PEP]], [[08-Policy-Engines]], and [[13-PDP-PEP-PIP-PAP]] cover architecture. [[12-Role-Based-Access-Control]], [[13-Attribute-Based-Access-Control]], [[14-Rule-Based-and-ReBAC]], [[15-Capability-Based-Security]], and [[16-Access-Control-Model-Comparison]] cover models. [[17-Broken-Access-Control]] and [[19-IAM-and-OWASP-Broken-Access-Control]] cover failures. [[08-Authorization-and-RBAC-ABAC]] and [[09-Authorization-and-OAuth-Scopes]] connect the models to this architecture. [[29-Deny-by-Default]] and [[25-Permission-Middleware]] cover engineering.

### 3.6 Privileged Plane

The privileged plane controls powerful accounts. [[01-Privileged-Account-Fundamentals]] introduces them. [[07-Privileged-Session-and-Credential-Vault]] and [[08-Credential-Vault-Architecture]] cover vaults. [[12-Privileged-Access-Gateway]] covers gateways. [[05-Just-in-Time-Access]], [[06-Just-Enough-Administration]], and [[40-Temporary-Privileged-Access]] cover bounded privilege. [[11-Session-Recording]] and [[25-Command-Auditing]] cover evidence. [[09-Password-Rotation]] and [[21-Credential-Revocation]] cover lifecycle. [[12-AD-and-PAM]], [[14-PAM-and-MFA]], and [[15-PAM-and-Zero-Trust]] connect it to AD, MFA, and Zero Trust.

## 4. Trust Boundaries and Data Contracts

The architecture is secure only if data crossing boundaries is validated. The table below lists the important contracts.

| Boundary | Data crossing | Required validation |
|---|---|---|
| Source to directory | Identity facts | Authoritative source and change control |
| Directory to IdP | Attributes and verifier references | Integrity and freshness |
| User to IdP | Factors | Origin, challenge, signature |
| IdP to application | Token or assertion | Signature, issuer, audience, expiry, nonce |
| Application to PDP | Decision request | Authenticated subject and trusted attributes |
| PDP to PEP | Decision | Integrity and policy version |
| PAM to target | Credential and session | Approval and time bound |

[[28-Issuer-and-Audience-Validation]], [[27-ID-Token-Validation-Steps]], [[37-SAML-Assertion-Validation-Steps]], [[31-InResponseTo-Validation]], [[29-Signature-and-Algorithm-Confusion]], and [[23-Token-Audience-and-Issuer]] cover the validation rules. [[25-IdP-Compromise]] covers the failure of a trusted authority. [[30-Excessive-Trust]] covers over-trust. [[26-Federation-Trust-Abuse]] covers trust relationship abuse.

```mermaid
flowchart LR
  U["Untrusted user and client"] -->|"factors and requests"| IDP["Authentication boundary"]
  DIR["Authoritative directory"] -->|"facts"| IDP
  IDP -->|"signed token"| APP["Application validation boundary"]
  APP -->|"decision request with trusted context"| PDP["Policy decision boundary"]
  PDP -->|"decision and policy version"| APP
  APP -->|"guarded access"| RES["Resource boundary"]
  PAM["Privileged boundary"] -->|"mediated session"| RES
  LOG["Audit store"] -->|"evidence"| GOV["Governance review"]
```

The diagram shows that trust is not global. Each boundary validates what it receives. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why trust is an architecture property.

## 5. Security Analysis

### 5.1 Assets

The assets are identity records, verifiers, signing keys, policy rules, tokens, session handles, privileged credentials, and audit records. [[05-Identity-Attributes]] and [[19-Secret-Provisioning-and-Storage]] cover sensitive data. [[34-Secret-Management]] covers secrets. [[26-Key-Rotation]] covers keys. [[31-Authorization-Audit-Logging]] covers logs.

### 5.2 Threats and Mitigations

| Threat | Component | Mitigation |
|---|---|---|
| Orphaned account | Data plane | Lifecycle and reconciliation |
| Credential theft | Authentication plane | MFA and rate limits |
| Token replay | Federation plane | Nonce, expiry, sender constraining |
| Missing enforcement | Authorization plane | PEP on every path |
| Privilege abuse | Privileged plane | Vault, approval, recording |
| IdP compromise | Federation plane | Tiering and monitoring |
| Log tampering | Governance plane | Protected store |

[[29-Brute-Force-and-Spraying]], [[31-Token-Replay]], [[29-Sender-Constrained-Tokens-DPoP-mTLS]], [[17-Broken-Access-Control]], [[28-Credential-Theft]], [[25-IdP-Compromise]], and [[29-Identity-Audit-Trails]] cover these threats.

### 5.3 STRIDE View

Spoofing targets authentication and federation. Tampering targets identity data, policy, and tokens. Repudiation is reduced by audit records. Information disclosure targets attributes, tokens, and recordings. Denial of service targets the IdP, PDP, and directory. Elevation of privilege targets group membership, roles, and privileged checkout. [[20-Horizontal-and-Vertical-Escalation]] explains the directions. [[22-Protocols-Architectures-Products-and-Disciplines]] helps classify findings by layer.

### 5.4 Residual Risk

The architecture reduces risk but does not remove it. A compromised IdP can assert false identities. [[25-IdP-Compromise]] covers it. A stolen session bypasses login. [[32-Session-Hijacking-and-Token-Theft]] covers it. A missing PEP bypasses authorization. [[19-IAM-and-OWASP-Broken-Access-Control]] covers it. A privileged session can cause harm while active. [[15-PAM-and-Zero-Trust]] covers continuous evaluation. [[29-Identity-Audit-Trails]] covers evidence limits. Residual risk must be accepted by the system owner and reviewed. [[24-Identity-Governance-and-Administration]] explains governance.

## 6. Practical Implementation

### 6.1 Purpose

The example models a synthetic architecture configuration as structured data. It checks that each required plane has an owner and that assurance levels are explicit. It uses no real data.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later with no external packages. Values are synthetic.

### 6.3 Code

```python
import json
from dataclasses import dataclass

@dataclass(frozen=True)
class Plane:
    name: str
    owner: str
    assurance_defined: bool

PLANES = [
    Plane("data", "identity-team", True),
    Plane("authentication", "identity-team", True),
    Plane("authorization", "app-platform-team", True),
    Plane("privileged", "security-ops", True),
    Plane("audit", "security-ops", True),
]

def validate(planes: list[Plane]) -> dict:
    unowned = [p.name for p in planes if not p.owner]
    undefined = [p.name for p in planes if not p.assurance_defined]
    return {"planes": len(planes), "unowned": unowned, "undefined_assurance": undefined}

print(json.dumps(validate(PLANES), sort_keys=True))
```

### 6.4 Explanation

The function checks that each plane has an owner and an explicit assurance definition. [[24-Identity-Governance-and-Administration]] explains ownership. [[04-Authentication-Assurance-Levels]] explains assurance. [[22-Protocols-Architectures-Products-and-Disciplines]] explains categories. A production version reads from a configuration store and records the result. [[29-Identity-Audit-Trails]] covers evidence.

### 6.5 Execution and Expected Output

Run the script. Expected output shows five planes with no unowned items and no undefined assurance. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Security and Limitations

The function contains no secrets. Limitations are that it does not test real controls. A small test should assert that an unowned plane is flagged. [[31-Authorization-Unit-Tests]] covers test structure. [[20-Master-IAM-Architecture]] returns to the architecture. [[21-End-to-End-Identity-Flow]] shows the time sequence.

## 7. Advanced Topics

### 7.1 Identity as the Control Plane

Modern architecture treats identity as the control plane. [[35-Zero-Trust-Identity-Principles]] explains the principle. [[36-Continuous-and-Context-Aware-Access]] covers continuous evaluation. [[15-PAM-and-Zero-Trust]] applies it to privileged access. [[09-Cloud-SSO]] and [[11-Identity-Broker]] show cloud and hybrid patterns. [[20-Master-IAM-Architecture]] returns to the map. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why identity is a discipline rather than a single technology.

### 7.2 Scale and Federation

At scale, the architecture becomes a federation of systems. [[02-Identity-Federation]] and [[11-Trust-Relationships]] explain trust. [[10-Identity-Providers-and-Service-Providers]] and [[11-Identity-Broker]] explain providers and brokers. [[17-SSO-Protocol-Comparison]] compares protocols. [[11-AD-and-LDAP]] and [[10-AD-and-Kerberos]] show directory integration. [[13-Replication]] covers replication. [[26-Key-Rotation]] covers key rotation. [[39-OIDC-Logout-Implementation]] covers logout. [[23-Logout-Propagation]] covers propagation. [[29-Logout-Failures]] covers failures.

### 7.3 Failure Modes and Audit

Failures include stale data, missing enforcement, lost assurance claims, and log gaps. [[22-Reconciliation-and-Orphaned-Accounts]], [[17-Broken-Access-Control]], [[17-Authentication-Context]], and [[29-Identity-Audit-Trails]] cover them. [[36-SSO-Audit-Logging]] covers correlation. [[31-Authorization-Audit-Logging]] covers decisions. [[41-Administrative-Session-Logging]] covers privileged sessions. [[16-Audit-and-Monitoring-Systems]] covers collection. [[24-Identity-Governance-and-Administration]] covers oversight.

### 7.4 Governance and Standards

The architecture should be mapped to standards. [[16-IAM-and-NIST-Digital-Identity]] covers assurance. [[17-IAM-and-ISO-27001]] covers management. [[18-IAM-and-CIS-Controls]] covers controls. [[19-IAM-and-OWASP-Broken-Access-Control]] covers application risk. [[15-PAM-and-Zero-Trust]] covers architecture. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why standards, architectures, and products are different. [[20-Master-IAM-Architecture]] returns to the map.

## 8. How the Components Depend on Each Other

The components form a chain. Governance sets requirements. Data supplies facts. Authentication produces sessions. Federation carries results. Authorization makes decisions. Privileged access controls powerful sessions. Audit records everything. Governance reviews the records and adjusts requirements. [[01-IAM-and-Authentication]], [[02-Authentication-and-MFA]], [[03-Authentication-and-OAuth]], [[04-OAuth-and-OIDC]], [[05-OAuth-and-SSO]], [[06-OIDC-and-SSO]], [[07-SAML-and-SSO]], [[08-Authorization-and-RBAC-ABAC]], [[09-Authorization-and-OAuth-Scopes]], [[10-AD-and-Kerberos]], [[11-AD-and-LDAP]], [[12-AD-and-PAM]], [[13-AD-and-RBAC]], [[14-PAM-and-MFA]], [[15-PAM-and-Zero-Trust]], [[16-IAM-and-NIST-Digital-Identity]], [[17-IAM-and-ISO-27001]], [[18-IAM-and-CIS-Controls]], and [[19-IAM-and-OWASP-Broken-Access-Control]] cover each pair. [[21-End-to-End-Identity-Flow]] adds the time dimension. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

> [!important]+ Design rule
>
> Assign an owner to every plane, define assurance explicitly, validate every boundary crossing, enforce decisions on every path, and feed evidence back into governance.

## 9. Common Mistakes and Misconceptions

- Treating a product as an architecture.
- Letting a protocol define governance policy.
- Assuming identity data is correct without reconciliation.
- Losing assurance information at a protocol boundary.
- Enforcing authorization only at the web gateway.
- Ignoring the privileged path when designing the main flow.
- Treating audit as a reporting afterthought.

## 10. Summary

The master IAM architecture has six planes: governance, identity data, authentication, federation, authorization, and privileged access. Authentication produces sessions with assurance; authorization makes and enforces decisions; governance sets requirements and reviews evidence. Trust is local to each boundary. [[20-Master-IAM-Architecture]] returns to the map. [[21-End-to-End-Identity-Flow]] shows the sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

## 11. Worked Scenario and Operational Review

### 11.1 Synthetic End-to-End Path

A synthetic analyst is created from an authoritative HR source and provisioned into a directory with a viewer role. The analyst enrolls a hardware key after a strong proofing step. At login, the identity provider authenticates the key at AAL3 and creates a session. An OIDC authorization request produces an ID token with the assurance claim. The application validates the token and creates a local session. When the analyst opens a record, the PEP asks the PDP for a decision using attributes from the directory and ownership from the data store. Access is granted or denied and logged. Later the analyst requests a privileged session; PAM requires approval, releases a bounded credential, mediates the session, and records it. At the end of the day, a leaver process removes the account and its tokens. [[21-End-to-End-Identity-Flow]] shows the full sequence. [[06-OIDC-and-SSO]] explains the SSO step. [[14-PAM-and-MFA]] explains checkout.

### 11.2 Review Scenario

A quarterly review finds that one application validates ID tokens but does not check the assurance claim. The policy requires AAL2 for that application. [[04-Authentication-Assurance-Levels]] explains levels. [[17-Authentication-Context]] explains the claim. [[27-ID-Token-Validation-Steps]] covers validation. The fix is to reject tokens with a lower level. [[25-Access-Review-and-Certification]] covers review. [[24-Identity-Governance-and-Administration]] covers oversight.

### 11.3 Review Questions

1. What are the six planes of the architecture?
2. Why is identity the control plane?
3. Which plane produces sessions with assurance?
4. Which components make and enforce decisions?
5. What must cross a federation boundary for assurance to survive?
6. How does governance close the loop?

### 11.4 Detailed Boundary Analysis

The source-to-directory boundary requires authoritative data and change control. [[18-Attribute-Sources]] covers sources. The directory-to-IdP boundary requires integrity and freshness. [[11-Directory-Services-and-Identity-Stores]] covers stores. The user-to-IdP boundary requires origin and challenge validation. [[26-Origin-Binding-and-Challenge-Validation]] covers WebAuthn. The IdP-to-application boundary requires token validation. [[27-ID-Token-Validation-Steps]] and [[37-SAML-Assertion-Validation-Steps]] cover it. The application-to-PDP boundary requires trusted attributes. [[13-PDP-PEP-PIP-PAP]] covers attributes. The PAM-to-target boundary requires approval and time bounds. [[18-Access-Request-and-Approval]] covers approval. [[25-IdP-Compromise]] covers the failure of a trusted authority. [[30-Excessive-Trust]] covers over-trust.

### 11.5 Relationship to the Other Integration Notes

This note is the map. [[01-IAM-and-Authentication]] through [[19-IAM-and-OWASP-Broken-Access-Control]] are the pairwise relationships. [[21-End-to-End-Identity-Flow]] is the time-ordered walkthrough. [[22-Protocols-Architectures-Products-and-Disciplines]] is the category guide. [[20-Master-IAM-Architecture]] returns to the map. Together they form the integration layer of this module. [[09-Enterprise-IAM-Architecture]] gives the earlier foundation, and [[35-Zero-Trust-Identity-Principles]] gives the modern context.

## 12. Detailed Component Responsibilities

### 12.1 Governance Responsibilities

Governance owns policy, assurance levels, risk acceptance, lifecycle workflows, review schedules, and evidence retention. [[24-Identity-Governance-and-Administration]] explains governance. [[26-Separation-of-Duties-and-Least-Privilege]] covers separation. [[27-Entitlement-Management]] covers entitlements. [[25-Access-Review-and-Certification]] covers review. [[29-Identity-Audit-Trails]] covers the trail. [[16-IAM-and-NIST-Digital-Identity]], [[17-IAM-and-ISO-27001]], and [[18-IAM-and-CIS-Controls]] provide external requirements. [[19-IAM-and-OWASP-Broken-Access-Control]] connects to application risk. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the category.

### 12.2 Data Responsibilities

The data plane owns accuracy, completeness, freshness, and protection of identity data. [[05-Identity-Attributes]] covers attributes. [[08-Identity-Repositories]] covers repositories. [[11-Directory-Services-and-Identity-Stores]] covers directories. [[22-Reconciliation-and-Orphaned-Accounts]] covers gaps. [[23-Dormant-Accounts-and-Certification]] covers dormancy. [[21-Suspension-and-Deprovisioning]] covers removal. [[30-Service-Accounts-and-Workload-Identity]] covers machine identities. [[34-Secret-Management]] covers secrets. [[18-Attribute-Sources]] covers sources. [[16-Audit-and-Monitoring-Systems]] covers the monitoring of changes to identity data.

### 12.3 Authentication Responsibilities

The authentication plane owns factor verification, assurance computation, and session creation. [[01-Authentication-Fundamentals]] covers the process. [[01-MFA-Fundamentals]] covers MFA. [[03-Authentication-Factors]] covers factors. [[05-Phishing-Resistance]] covers strength. [[04-Authentication-Assurance-and-Sessions]] covers assurance and sessions. [[15-Token-and-Session-Services]] covers the session service. [[29-Brute-Force-and-Spraying]] and [[31-MFA-Fatigue-and-Replay]] cover attacks. [[32-Session-Hijacking-and-Token-Theft]] covers session theft. [[22-Passwordless-Authentication]] covers passwordless login.

### 12.4 Federation Responsibilities

The federation plane owns trust relationships, assertion issuance, and validation support. [[02-Identity-Federation]] covers federation. [[11-Trust-Relationships]] covers trust. [[10-Identity-Providers-and-Service-Providers]] covers roles. [[11-Identity-Broker]] covers brokers. [[04-OAuth-and-OIDC]] covers OAuth and OIDC. [[07-SAML-and-SSO]] covers SAML. [[05-OAuth-and-SSO]] and [[06-OIDC-and-SSO]] cover SSO. [[23-Logout-Propagation]] and [[29-Logout-Failures]] cover logout. [[26-Federation-Trust-Abuse]] covers abuse. [[30-Excessive-Trust]] covers over-trust.

### 12.5 Authorization Responsibilities

The authorization plane owns policy evaluation and enforcement. [[01-Authentication-vs-Authorization]] covers the boundary. [[02-Subject-Object-Action-and-Permission]] covers elements. [[05-Access-Decision-Flow]] covers flow. [[13-PDP-PEP-PIP-PAP]] covers architecture. [[08-Authorization-and-RBAC-ABAC]] covers models. [[25-Permission-Middleware]] covers enforcement. [[26-Resource-Ownership-Checks]] covers ownership. [[27-Tenant-Aware-Authorization]] covers tenants. [[29-Deny-by-Default]] covers default behavior. [[31-Authorization-Audit-Logging]] covers logs. [[17-Broken-Access-Control]] covers failures.

### 12.6 Privileged Responsibilities

The privileged plane owns vault, approval, mediation, recording, and rotation. [[01-Privileged-Account-Fundamentals]] introduces it. [[08-Credential-Vault-Architecture]] covers vaults. [[12-Privileged-Access-Gateway]] covers gateways. [[05-Just-in-Time-Access]] and [[06-Just-Enough-Administration]] cover bounded privilege. [[11-Session-Recording]] covers recording. [[09-Password-Rotation]] covers rotation. [[12-AD-and-PAM]], [[14-PAM-and-MFA]], and [[15-PAM-and-Zero-Trust]] connect the plane to the rest. [[03-Shared-and-Break-Glass-Accounts]] covers emergency accounts.

### 12.7 Audit Responsibilities

The audit plane collects, protects, and correlates evidence. [[16-Audit-and-Monitoring-Systems]] covers collection. [[29-Identity-Audit-Trails]] covers trails. [[31-Authorization-Audit-Logging]] covers decisions. [[36-SSO-Audit-Logging]] covers federation. [[41-Administrative-Session-Logging]] covers privileged sessions. [[36-SSO-Audit-Logging]] appears again because correlation across protocols is essential. [[24-Identity-Governance-and-Administration]] explains how evidence feeds governance. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why audit is a discipline, not a protocol.

### 12.8 Design Validation

A reference architecture should be validated against a concrete scenario. section 11.1 traces one synthetic analyst through every plane. section 11.4 lists the data contracts at each crossing. [[21-End-to-End-Identity-Flow]] expands the sequence into thirteen stages. [[22-Protocols-Architectures-Products-and-Disciplines]] explains how to classify each component. [[31-Authorization-Unit-Tests]] covers testing methods. [[24-Identity-Governance-and-Administration]] covers ownership. [[29-Identity-Audit-Trails]] covers evidence. A design that cannot be traced through a scenario is a diagram, not an architecture.

### 12.9 Evolution of the Architecture

The architecture evolves as the estate changes. [[09-Cloud-SSO]] and [[11-Identity-Broker]] cover cloud and broker patterns. [[35-Zero-Trust-Identity-Principles]] covers the modern principle. [[15-PAM-and-Zero-Trust]] covers privileged evolution. [[04-OAuth-and-OIDC]] and [[07-SAML-and-SSO]] cover protocol choices. [[13-Replication]] and [[26-Key-Rotation]] cover operational changes. [[23-Logout-Propagation]] and [[29-Logout-Failures]] cover session boundaries. [[25-Access-Review-and-Certification]] covers periodic review. [[20-Master-IAM-Architecture]] returns to the map. A scheduled review that asks "has any new path appeared that bypasses a plane" is more valuable than a one-time design exercise.

### 12.10 Final Note on Scope

This note is a map, not a complete specification. Each linked note provides the depth for one topic. [[01-IAM-and-Authentication]] through [[19-IAM-and-OWASP-Broken-Access-Control]] cover pairwise relationships. [[21-End-to-End-Identity-Flow]] covers the time sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] covers the categories. [[09-Enterprise-IAM-Architecture]] provides the earlier foundation. [[20-Master-IAM-Architecture]] returns to the map. A learner who can explain all six planes and their boundaries understands the module as a system rather than a list of protocols.

### 12.11 Common Architectural Failures

Six failures appear repeatedly. The first is a data plane with no authoritative source, which makes every decision uncertain. [[18-Attribute-Sources]] covers sources. The second is an authentication plane without an assurance output, which prevents downstream enforcement. [[04-Authentication-Assurance-Levels]] covers levels. The third is a federation plane that drops assurance claims. [[17-Authentication-Context]] covers context. The fourth is an authorization plane with an incomplete enforcement surface. [[25-Permission-Middleware]] covers placement. The fifth is a privileged plane with direct paths around the gateway. [[12-Privileged-Access-Gateway]] covers the gateway. The sixth is an audit plane that collects events but never correlates them. [[36-SSO-Audit-Logging]] covers correlation. [[24-Identity-Governance-and-Administration]] explains why each failure is a governance finding as much as a technical one.

### 12.12 Relationship to Certification and Standards

Standards inform the architecture but do not replace it. [[16-IAM-and-NIST-Digital-Identity]] provides identity assurance language. [[17-IAM-and-ISO-27001]] provides management discipline. [[18-IAM-and-CIS-Controls]] provides prioritized actions. [[19-IAM-and-OWASP-Broken-Access-Control]] provides application risk. [[15-PAM-and-Zero-Trust]] provides the architectural model for privileged access. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why a standard, an architecture, a product, a model, and a discipline are different kinds of things. [[20-Master-IAM-Architecture]] returns to the map. [[21-End-to-End-Identity-Flow]] adds the time dimension.

## 13. Self-Check Questions and Answers

1. What are the six planes? Governance, identity data, authentication, federation, authorization, and privileged access. [[20-Master-IAM-Architecture]]
2. Why is identity the control plane? Network location is not a reliable trust signal for remote users and cloud resources. [[35-Zero-Trust-Identity-Principles]]
3. Which plane produces sessions with assurance? The authentication plane, with MFA determining the achieved level. [[04-Authentication-Assurance-and-Sessions]]
4. Which components make and enforce decisions? A PDP makes decisions and PEPs enforce them at resource boundaries. [[13-PDP-PEP-PIP-PAP]]
5. What must cross a federation boundary for assurance to survive? An assurance claim such as `acr` or an authentication context. [[17-Authentication-Context]]
6. How does governance close the loop? It reviews evidence from audit and changes policy, levels, and entitlements. [[24-Identity-Governance-and-Administration]]
7. Why is the directory separate from the IdP? The directory stores facts; the IdP proves a presenter controls a credential. [[11-Directory-Services-and-Identity-Stores]]
8. What data does the PIP supply? Attributes from authoritative sources for policy evaluation. [[18-Attribute-Sources]]
9. Why is the privileged path separate? Because its consequences are highest and it needs approval, mediation, and recording. [[12-AD-and-PAM]]
10. What happens when a trusted authority is compromised? Assertions from it become false, so monitoring and tiering are essential. [[25-IdP-Compromise]]
11. Why must audit be protected? An attacker who modifies logs can hide a policy change or a privileged session. [[29-Identity-Audit-Trails]]
12. How does the architecture relate to standards? Standards inform requirements but do not arrange components. [[16-IAM-and-NIST-Digital-Identity]]
13. How does the flow relate to the map? The map shows components; the flow shows the order in which they act. [[21-End-to-End-Identity-Flow]]

## 15. Closing Notes on Using the Map

### 15.1 Reading the Architecture as a System

A learner should read the map in three passes. The first pass follows identity data from the source to the directory. [[18-Attribute-Sources]] and [[11-Directory-Services-and-Identity-Stores]] cover that path. The second pass follows authentication and federation to a session. [[01-Authentication-Fundamentals]], [[04-OAuth-and-OIDC]], and [[07-SAML-and-SSO]] cover it. The third pass follows a request through authorization to a resource. [[13-PDP-PEP-PIP-PAP]] and [[25-Permission-Middleware]] cover it. [[20-Master-IAM-Architecture]] returns to the map. [[21-End-to-End-Identity-Flow]] adds time. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories. [[24-Identity-Governance-and-Administration]] explains oversight. [[29-Identity-Audit-Trails]] explains evidence.

### 15.2 Maintenance of the Architecture

An architecture becomes stale when the estate changes. [[09-Cloud-SSO]] and [[11-Identity-Broker]] cover new patterns. [[35-Zero-Trust-Identity-Principles]] covers the modern principle. [[15-PAM-and-Zero-Trust]] covers privileged evolution. [[13-Replication]] and [[26-Key-Rotation]] cover operations. [[23-Logout-Propagation]] and [[29-Logout-Failures]] cover session boundaries. [[25-Access-Review-and-Certification]] covers periodic review. [[27-Entitlement-Management]] covers entitlements. [[22-Reconciliation-and-Orphaned-Accounts]] covers drift. [[24-Identity-Governance-and-Administration]] explains ownership. [[20-Master-IAM-Architecture]] returns to the map. [[16-IAM-and-NIST-Digital-Identity]], [[17-IAM-and-ISO-27001]], and [[18-IAM-and-CIS-Controls]] supply external requirements. [[19-IAM-and-OWASP-Broken-Access-Control]] supplies the application view.

### 15.3 Final Synthesis

The master architecture is the structural center of this module. [[09-Enterprise-IAM-Architecture]] provides the earlier foundation. [[21-End-to-End-Identity-Flow]] provides the sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] provides the categories. [[01-IAM-and-Authentication]] through [[19-IAM-and-OWASP-Broken-Access-Control]] provide the pairwise relationships. [[17-Joiner-Mover-Leaver]] provides the lifecycle. [[20-Master-IAM-Architecture]] returns to the map. A system designer who can assign every responsibility to a plane, validate every boundary crossing, and produce evidence for every control has understood the module as an architecture rather than a list of protocols.

## References

- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — NIST. August 2020. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [OASIS SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/) — OASIS. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [CISA: Identity and Access Management](https://www.cisa.gov/topics/cyber-best-practices/identity-and-access-management) — CISA. Accessed 2026-11-27.
