---
title: End-to-End Identity Flow
module: Identity and Access Management
category: Integration
difficulty: Advanced
tags:
  - identity-and-access-management
  - integration
  - identity-lifecycle
  - master-notes
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - RFC 9700
  - OpenID Connect Core 1.0
  - OASIS SAML 2.0
---

# End-to-End Identity Flow

> [!info]+ Key idea
>
> An identity is created, proofed, enrolled, authenticated, authorized, monitored, reviewed, changed, and finally removed. This note walks that whole path in order and shows which system acts at each step. The master architecture in [[20-Master-IAM-Architecture]] shows the components; this note shows the sequence.

> [!warning]+ Authorized practice
>
> Use only synthetic identities and local lab services. Never record real credentials, tokens, session identifiers, recovery codes, or personal attributes in a note. Never test lifecycle automation against production accounts.

## 1. Introduction

The previous integration notes explain pairs of topics. [[01-IAM-and-Authentication]] through [[19-IAM-and-OWASP-Broken-Access-Control]] connect two concepts at a time. [[20-Master-IAM-Architecture]] joins them into a component map. This note adds the time dimension: what happens first, what happens next, and which component performs each action.

The flow has thirteen stages: identity creation, credential enrollment, authentication, MFA verification, token or assertion issuance, authorization, resource access, session management, monitoring, access review, identity modification, and deprovisioning. The count is thirteen because session management and monitoring are continuous stages that overlap with several others. A twelfth stage, access review, feeds changes back into the lifecycle.

The reader should treat the flow as a loop, not a straight line. A review can change entitlements. An incident can revoke a session. A modification can require new credentials. Deprovisioning ends one identity while a new joiner begins another. [[17-Joiner-Mover-Leaver]] describes the lifecycle, and [[21-End-to-End-Identity-Flow]] returns to this note from the integration index.

## 2. The Full Flow Diagram

The following Mermaid diagram shows all thirteen stages, the components involved, and the feedback loops.

```mermaid
flowchart TD
  S1["Stage 1 Identity creation from authoritative source"] --> S2["Stage 2 Credential enrollment and proofing"]
  S2 --> S3["Stage 3 Authentication at authorization endpoint"]
  S3 --> S4["Stage 4 MFA verification and assurance"]
  S4 --> S5["Stage 5 Token or assertion issuance"]
  S5 --> S6["Stage 6 Authorization decision"]
  S6 --> S7["Stage 7 Resource access through enforcement point"]
  S7 --> S8["Stage 8 Session management and continuous evaluation"]
  S8 --> S9["Stage 9 Monitoring and audit collection"]
  S9 --> S10["Stage 10 Access review and certification"]
  S10 -->|"changes approved"| S11["Stage 11 Identity modification"]
  S11 -->|"role or attribute change"| S6
  S11 -->|"new factor required"| S2
  S10 -->|"no change needed"| S8
  S9 -->|"risk signal"| S8
  S8 -->|"revocation"| S7
  S11 --> S12["Stage 12 Suspension and credential revocation"]
  S12 --> S13["Stage 13 Deprovisioning and reconciliation"]
  S13 -->|"new joiner begins"| S1
  S9 -->|"evidence"| S10
  S6 -->|"decision event"| S9
  S5 -->|"issuance event"| S9
  S3 -->|"authentication event"| S9

  SRC["HR and authoritative sources"] --> S1
  DIR["Directory and identity store"] --> S1
  DIR --> S2
  IDP["Identity provider"] --> S3
  MFA["MFA service"] --> S4
  AS["Authorization server"] --> S5
  PDP["Policy decision point"] --> S6
  PEP["Policy enforcement point"] --> S7
  SESS["Session service"] --> S8
  SIEM["Audit and monitoring"] --> S9
  GOV["Governance and approval"] --> S10
  PAM["PAM and vault"] --> S12
```

The diagram has a forward path from creation to deprovisioning and three feedback loops. Risk signals from monitoring return to session management. Review decisions return to identity modification. Deprovisioning leads to the next joiner. [[20-Master-IAM-Architecture]] shows the same components arranged by plane.

> [!note]+ How to read the diagram
>
> Stages one through seven happen at login and first access. Stages eight and nine continue for the life of the session. Stage ten happens on a schedule. Stages eleven through thirteen happen when a person or system changes state. The arrows back to earlier stages are what make the flow a lifecycle.

## 3. Stage 1: Identity Creation

Identity creation begins with an authoritative source, usually a human resources system or an enrollment process. [[18-Account-Creation-and-Verification]] covers the workflow. [[01-Digital-Identity]] defines identity. [[02-Human-and-Machine-Identity]] distinguishes human and machine identities. [[03-Workload-and-Service-Identity]] and [[30-Service-Accounts-and-Workload-Identity]] cover non-human identities. [[04-Device-and-Application-Identity]] covers devices and applications. [[05-Identity-Attributes]] defines the attributes recorded at creation. [[06-Identity-Proofing-and-Assurance]] explains proofing.

The creation step must record an owner, a purpose, and a source. [[27-Entitlement-Management]] explains entitlement governance. [[08-Identity-Repositories]] covers where the identity lives. [[11-Directory-Services-and-Identity-Stores]] and [[11-AD-and-LDAP]] show a directory implementation. [[14-Provisioning-and-Federation-Services]] covers provisioning. [[19-Provisioning-and-Role-Assignment]] covers the first role assignment. [[17-Joiner-Mover-Leaver]] places creation in the lifecycle.

A creation that bypasses the authoritative source creates an orphan. [[22-Reconciliation-and-Orphaned-Accounts]] covers detection. [[23-Dormant-Accounts-and-Certification]] covers dormant accounts. [[24-Weak-Enrollment-and-Recovery]] explains risk in the enrollment path. [[29-Identity-Audit-Trails]] requires a record of who requested and approved the account. [[28-Access-Request-and-Approval-Workflows]] covers approval. [[16-IAM-and-NIST-Digital-Identity]] defines the identity assurance level appropriate to the use case.

## 4. Stage 2: Credential Enrollment

After creation, the identity receives one or more authenticators. [[19-Secret-Provisioning-and-Storage]] covers secret provisioning. [[05-Password-Storage-and-Hashing]] and [[11-Argon2id-bcrypt-scrypt-PBKDF2]] cover password verifiers. [[12-Public-Key-Cryptography-Authentication]] and [[13-Digital-Signatures-and-Challenge-Response]] cover keys. [[24-WebAuthn-Architecture]] and [[27-WebAuthn-Registration-Ceremony]] cover WebAuthn registration. [[25-TOTP-Enrollment-Flow]] covers TOTP enrollment. [[28-Recovery-Codes]] covers recovery codes.

Enrollment must occur over a trusted channel after a strong proof of identity. [[24-Weak-Enrollment-and-Recovery]] explains why. [[34-Weak-Recovery-Workflows]] explains why recovery is part of the same risk surface. [[02-Factor-Independence]] explains that factors must be independent. [[05-Phishing-Resistance]] explains factor strength. [[04-Authentication-Assurance-Levels]] explains the assurance target. [[02-Authentication-and-MFA]] explains the MFA relationship. [[15-PAM-and-Zero-Trust]] covers privileged authenticators. [[14-PAM-and-MFA]] covers privileged checkout.

The enrollment record should include what was enrolled, when, and under what proof. [[29-Identity-Audit-Trails]] covers the trail. [[31-MFA-Status-Management]] covers ongoing status. [[19-Secret-Provisioning-and-Storage]] covers storage. [[34-Secret-Management]] covers secrets. No secret appears in the record.

```mermaid
sequenceDiagram
  participant U as Synthetic new user
  participant IDP as Identity provider
  participant DS as Directory
  participant AUTH as Authenticator

  U->>IDP: "Present identity evidence"
  IDP->>DS: "Verify account and proofing state"
  DS-->>IDP: "Proofing complete"
  IDP->>U: "Require fresh authentication"
  U->>AUTH: "navigator.credentials.create"
  AUTH-->>IDP: "Public key and signed registration data"
  IDP->>IDP: "Validate origin, challenge, signature, authenticator data"
  IDP->>DS: "Store public key reference"
  IDP-->>U: "Enrollment confirmed"
  Note over IDP,AUTH: "No private key or secret is stored by the provider"
```

The sequence shows that enrollment requires proofing first and validation of all registration data. [[26-Origin-Binding-and-Challenge-Validation]] explains origin and challenge validation. [[28-WebAuthn-Authentication-Ceremony]] covers later use. [[04-OAuth-and-OIDC]] explains token roles later in the flow.

## 5. Stage 3: Authentication

At login, the user presents a claimed identity and a first factor. [[01-Authentication-Fundamentals]] explains authentication. [[03-Authentication-Factors]] covers factors. [[04-Authentication-Assurance-and-Sessions]] connects assurance to sessions. [[29-Brute-Force-and-Spraying]] covers online guessing. [[30-Phishing-and-AiTM]] covers phishing. [[09-Offline-Cracking-and-Online-Guessing]] covers offline risk. [[10-Password-Reset-Security]] covers reset attacks. [[01-IAM-and-Authentication]] connects authentication to governance.

In a federated flow, authentication happens at the authorization endpoint. [[07-Authorization-Endpoint]] covers the endpoint. [[03-Authentication-and-OAuth]] explains the boundary with OAuth. [[05-Authentication-Request-and-Response]] covers OIDC requests. [[18-IdP-Session]] covers the IdP session that enables silent login. [[03-Central-Authentication]] and [[06-Centralized-IdP]] cover centralization. [[05-SSO-vs-Password-Synchronization]] explains why synchronization is not SSO.

The authentication service must record the event with a generic outcome. [[29-Identity-Audit-Trails]] covers the trail. [[31-MFA-Fatigue-and-Replay]] covers replay. [[32-Session-Hijacking-and-Token-Theft]] covers theft after login. [[01-IAM-and-Authentication]] links back to governance. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why authentication is a mechanism, not a protocol.

## 6. Stage 4: MFA Verification

If policy requires more than one factor, the authentication service challenges a second factor. [[01-MFA-Fundamentals]] introduces MFA. [[02-Factor-Independence]] explains independence. [[07-TOTP]] and [[15-TOTP-Algorithm-and-Time-Steps]] cover TOTP. [[18-OTP-Replay-Prevention]] covers replay defense. [[09-Push-Notification-MFA]] covers push. [[20-MFA-Fatigue]] covers fatigue. [[21-SIM-Swapping-and-OTP-Interception]] covers SMS interception. [[22-Real-Time-Phishing-Proxies]] covers relay attacks. [[10-Hardware-Security-Keys]] and [[23-Passkeys]] cover strong factors. [[05-Phishing-Resistance]] explains resistance. [[28-WebAuthn-Authentication-Ceremony]] covers the authentication ceremony. [[26-Origin-Binding-and-Challenge-Validation]] covers validation.

The output of this stage is an achieved assurance level. [[04-Authentication-Assurance-Levels]] defines levels. [[17-Authentication-Context]] explains how the context travels. [[03-Step-Up-and-Adaptive-Authentication]] covers step-up. [[30-Step-Up-Implementation]] covers implementation. [[31-MFA-Status-Management]] covers status. [[14-PAM-and-MFA]] covers privileged checkout. [[16-IAM-and-NIST-Digital-Identity]] provides the authoritative level model. [[02-Authentication-and-MFA]] returns to the pairing.

## 7. Stage 5: Token or Assertion Issuance

After successful authentication, the system issues evidence that can be carried to applications. [[15-Token-and-Session-Services]] covers token services. [[03-Access-Token-and-Refresh-Token]] covers token types. [[11-Token-Lifecycle]] covers lifecycle. [[34-Token-Expiration-and-Audience]] covers expiry and audience. [[23-Token-Audience-and-Issuer]] covers validation. [[31-Opaque-and-Bearer-Tokens]] covers opaque tokens. [[32-JWT-Access-Tokens]] covers JWT access tokens. [[35-JWT-vs-Opaque-Tradeoffs]] compares them.

In OAuth, the authorization server issues a code and then an access token. [[01-OAuth-2.0-Fundamentals]], [[14-Authorization-Code-Grant]], [[15-PKCE]], and [[36-Authorization-Code-with-PKCE-Flow]] cover the flow. [[30-RFC-9700-OAuth-Security-BCP]] states the current baseline. [[20-State-Parameter]] and [[21-Redirect-URI-Validation]] cover request protections. [[26-Authorization-Code-Injection]], [[27-Mix-Up-Attacks]], and [[28-CSRF-and-Open-Redirectors]] cover attacks. [[29-Sender-Constrained-Tokens-DPoP-mTLS]] covers theft resistance. [[04-OAuth-and-OIDC]] connects OAuth to OIDC.

In OIDC, an ID token is also issued. [[03-ID-Token-vs-Access-Token]] explains the difference. [[21-JWT-Structure-and-JOSE]] and [[23-Issuer-Subject-Audience]] cover claims. [[25-Nonce-and-Auth-Time]] covers nonce and time. [[27-ID-Token-Validation-Steps]] covers validation. [[06-OIDC-and-SSO]] explains the SSO role. [[33-OIDC-SSO-Integration]] covers integration.

In SAML, the identity provider issues a signed XML assertion. [[03-Assertion-Basics]], [[12-XML-Assertion-Structure]], [[15-Conditions-and-Audience]], and [[16-NotBefore-and-NotOnOrAfter]] cover the assertion. [[25-Web-Browser-SSO-Profile]] and [[37-SAML-Assertion-Validation-Steps]] cover use and validation. [[07-SAML-and-SSO]] explains the SSO role. [[34-SAML-SSO-Integration]] covers integration. [[17-SSO-Protocol-Comparison]] compares protocols. [[04-Federation-and-Trust]] and [[11-Trust-Relationships]] cover the trust relationship. [[26-Federation-Trust-Abuse]] covers abuse. [[03-Authentication-and-OAuth]] and [[09-Authorization-and-OAuth-Scopes]] connect earlier stages to this one.

## 8. Stage 6: Authorization Decision

The application receives the token or assertion and asks for an access decision. [[01-Authentication-vs-Authorization]] separates this from authentication. [[02-Subject-Object-Action-and-Permission]] defines the elements. [[04-Security-Context-and-Access-Policy]] explains context. [[05-Access-Decision-Flow]] covers the flow. [[06-Policy-Architecture-PDP-PEP]] and [[13-PDP-PEP-PIP-PAP]] cover architecture. [[17-ABAC-PDP-PEP-PAP-PIP]] covers ABAC architecture. [[12-Role-Based-Access-Control]] and [[13-Attribute-Based-Access-Control]] cover models. [[16-Access-Control-Model-Comparison]] compares them. [[19-Policy-Combining-Algorithms]] resolves conflicts. [[21-Default-Deny]] covers defaults. [[08-Authorization-and-RBAC-ABAC]] returns to the pairing.

The decision uses identity attributes from the directory and ownership data from the resource. [[18-Attribute-Sources]] explains sources. [[26-Resource-Ownership-Checks]] covers ownership. [[27-Tenant-Aware-Authorization]] covers tenant boundaries. [[09-Authorization-and-OAuth-Scopes]] explains that a scope is one input, not the whole decision. [[41-Scope-Checking]] covers scope checks. [[19-IAM-and-OWASP-Broken-Access-Control]] covers failures. [[17-Broken-Access-Control]] and [[18-IDOR-and-BOLA]] explain object-level failures. [[19-Broken-Function-Level-Authorization]] explains function-level failures. [[20-Horizontal-and-Vertical-Escalation]] explains escalation. [[21-Mass-Assignment]] and [[22-Tenant-Isolation-Failures]] cover other failures. [[23-Confused-Deputy]] covers delegation. [[24-Insecure-Default-Permissions]] covers defaults. [[29-Deny-by-Default]] covers the engineering rule. [[31-Authorization-Audit-Logging]] covers decision logs. [[30-Authorization-Testing]] covers tests.

## 9. Stage 7: Resource Access

The enforcement point allows or denies the request. [[25-Permission-Middleware]] covers middleware. [[26-Resource-Ownership-Checks]] covers ownership. [[28-Django-Permission-Decorators]] and [[29-Express-Authorization-Middleware]] show framework patterns. [[07-Access-Control-Lists-and-Security-Descriptors]] covers Windows enforcement. [[13-AD-and-RBAC]] maps directory groups to roles. [[19-IAM-and-OWASP-Broken-Access-Control]] returns to the application view. [[32-Multi-Tenant-Access-Checks]] covers tenant checks. [[31-Cross-Tenant-Identity-Errors]] covers identity errors. [[30-Excessive-Trust]] covers over-trust. [[09-Centralized-vs-Distributed-Authorization]] covers enforcement placement. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why enforcement is an architecture concern.

Privileged resource access uses a separate path. [[12-Privileged-Access-Gateway]] covers the gateway. [[24-Session-Isolation]] covers isolation. [[25-Command-Auditing]] covers commands. [[11-Session-Recording]] covers recording. [[12-AD-and-PAM]], [[14-PAM-and-MFA]], and [[15-PAM-and-Zero-Trust]] connect the privileged path to AD, MFA, and Zero Trust. [[44-Domain-Administrator-Security]] covers the most powerful accounts. [[45-Tiered-Administration]] covers tiers. [[05-Just-in-Time-Access]] covers bounded grants. [[40-Temporary-Privileged-Access]] covers implementation. [[20-Emergency-Access]] covers emergency paths. [[03-Shared-and-Break-Glass-Accounts]] covers break-glass accounts.

## 10. Stage 8: Session Management and Continuous Evaluation

A successful authentication creates a session that must be managed. [[20-Session-Cookies]] covers cookies. [[19-Application-Session]] covers local sessions. [[18-IdP-Session]] covers IdP sessions. [[04-Authentication-and-Application-Session]] covers the boundary. [[20-Front-Channel-and-Back-Channel-Logout]] covers OIDC logout. [[19-RP-Initiated-Logout]] covers RP logout. [[23-Logout-Propagation]] covers propagation. [[26-Single-Logout-Profile]] covers SAML logout. [[29-Logout-Failures]] covers gaps. [[22-Session-Revocation]] covers revocation. [[24-Session-Fixation-and-Hijacking]] covers fixation. [[32-Session-Hijacking-and-Token-Theft]] covers theft. [[33-Session-Hijacking]] covers hijacking. [[21-Timeout-Policy]] covers timeouts. [[32-Clock-Skew]] covers time tolerance.

Continuous evaluation rechecks context during the session. [[36-Continuous-and-Context-Aware-Access]] covers the model. [[35-Zero-Trust-Identity-Principles]] covers principles. [[15-PAM-and-Zero-Trust]] applies them to privileged access. [[03-Step-Up-and-Adaptive-Authentication]] covers step-up. [[30-Step-Up-Implementation]] covers implementation. [[04-Authentication-Assurance-and-Sessions]] connects assurance to sessions. [[03-Authentication-and-OAuth]] explains token roles. [[17-SSO-Protocol-Comparison]] compares protocols. [[33-OIDC-Session-Security]] covers OIDC sessions. [[40-Refresh-Token-Handling]] covers refresh. [[24-Refresh-Token-Rotation]] covers rotation. [[25-Token-Revocation]] covers revocation. [[20-Master-IAM-Architecture]] returns to the map. [[21-End-to-End-Identity-Flow]] returns to this note.

## 11. Stage 9: Monitoring and Audit

Every stage produces events that must be collected and correlated. [[16-Audit-and-Monitoring-Systems]] covers collection. [[29-Identity-Audit-Trails]] covers identity trails. [[31-Authorization-Audit-Logging]] covers decisions. [[36-SSO-Audit-Logging]] covers federation correlation. [[41-Administrative-Session-Logging]] covers privileged sessions. [[36-SSO-Audit-Logging]] is relevant again because login events span protocols. [[25-Command-Auditing]] covers commands. [[11-Session-Recording]] covers recordings. [[24-Identity-Governance-and-Administration]] explains how evidence feeds governance. [[29-Identity-Audit-Trails]] covers retention.

Monitoring should detect anomalies: unusual login times, failed challenge patterns, broad directory queries, unexpected privileged checkout, and access to objects outside a user's normal scope. [[29-Brute-Force-and-Spraying]], [[20-MFA-Fatigue]], [[59-LDAP-Enumeration]], [[53-Kerberoasting-and-AS-REP-Roasting]], and [[30-Excessive-Trust]] provide the patterns. [[30-Authorization-Testing]] covers validation. [[30-Excessive-Trust]] covers over-trust. [[25-IdP-Compromise]] covers the strongest threat. [[26-Federation-Trust-Abuse]] covers federated abuse. [[31-Cross-Tenant-Identity-Errors]] covers tenant anomalies. [[36-SSO-Audit-Logging]] ties them together. [[21-End-to-End-Identity-Flow]] returns to this note.

Audit records must contain enough context to explain a decision later. [[31-Authorization-Audit-Logging]] covers policy versions. [[27-ID-Token-Validation-Steps]] covers issuer and audience checks. [[37-SAML-Assertion-Validation-Steps]] covers SAML checks. [[28-Issuer-and-Audience-Validation]] covers claim checks. [[30-Key-Substitution]] covers key trust. [[23-Token-Audience-and-Issuer]] covers token validation. [[39-OIDC-Logout-Implementation]] covers logout evidence. [[43-Group-Policy-Troubleshooting]] covers a different log source. [[29-Identity-Audit-Trails]] covers the general model. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why audit is a discipline.

## 12. Stage 10: Access Review and Certification

On a schedule, the organization reviews the access held by identities. [[25-Access-Review-and-Certification]] covers certification. [[23-Dormant-Accounts-and-Certification]] covers dormant accounts. [[22-Reconciliation-and-Orphaned-Accounts]] covers orphans. [[27-Entitlement-Management]] covers entitlements. [[11-Role-Lifecycle-and-Certification]] covers role certification. [[42-Service-Account-Audit]] covers service accounts. [[26-Separation-of-Duties-and-Least-Privilege]] covers separation. [[09-Role-Engineering]] covers role design. [[10-Role-Mining-and-Explosion]] covers role explosion. [[24-Identity-Governance-and-Administration]] explains oversight. [[17-IAM-and-ISO-27001]], [[18-IAM-and-CIS-Controls]], and [[19-IAM-and-OWASP-Broken-Access-Control]] place review in frameworks. [[16-IAM-and-NIST-Digital-Identity]] covers assurance. [[15-PAM-and-Zero-Trust]] covers privileged review. [[20-Master-IAM-Architecture]] returns to the map. [[21-End-to-End-Identity-Flow]] returns to the flow.

Review should be risk-ranked and evidence-based. [[04-Authentication-Assurance-Levels]] informs priority. [[44-Domain-Administrator-Security]] covers high-risk groups. [[45-Tiered-Administration]] covers tiers. [[28-Access-Request-and-Approval-Workflows]] covers approval. [[20-Access-Changes-and-Temporary-Access]] covers temporary changes. [[30-Authorization-Testing]] covers validation. [[31-Authorization-Audit-Logging]] covers decision evidence. [[29-Identity-Audit-Trails]] covers the trail. [[28-Access-Request-and-Approval-Workflows]] covers the workflow. [[17-Joiner-Mover-Leaver]] places review in the lifecycle. [[24-Identity-Governance-and-Administration]] explains closure.

## 13. Stage 11: Identity Modification

A mover event or a review finding changes the identity. [[17-Joiner-Mover-Leaver]] covers the lifecycle. [[20-Access-Changes-and-Temporary-Access]] covers changes. [[19-Provisioning-and-Role-Assignment]] covers assignment. [[11-Role-Lifecycle-and-Certification]] covers role changes. [[26-Role-Permission-Mapping]] covers mapping. [[10-Role-Mining-and-Explosion]] covers role growth. [[27-Entitlement-Management]] covers entitlements. [[05-Identity-Attributes]] covers attributes that change. [[21-LDAP-Modify-Operations]] covers directory modification. [[11-AD-and-LDAP]] covers directory access. [[13-AD-and-RBAC]] covers group mapping. [[09-Role-Engineering]] covers role design. [[24-Identity-Governance-and-Administration]] covers oversight. [[28-Access-Request-and-Approval-Workflows]] covers approval. [[29-Identity-Audit-Trails]] records the change. [[20-Master-IAM-Architecture]] returns to the map.

Modification has two timing effects. A role change affects future authorization decisions. [[13-PDP-PEP-PIP-PAP]] covers decisions. [[31-Authorization-Audit-Logging]] covers logs. [[30-PAC]] explains that group membership travels in a ticket and may be stale. [[32-Ticket-Lifetime-and-Clock-Skew]] explains the timing. [[32-Session-Hijacking-and-Token-Theft]] covers session risk. [[22-Session-Revocation]] covers revocation. [[21-Suspension-and-Deprovisioning]] covers removal. [[21-End-to-End-Identity-Flow]] returns to this note.

If a new factor is required, the flow loops back to enrollment. [[19-Secret-Provisioning-and-Storage]] covers provisioning. [[25-TOTP-Enrollment-Flow]] covers TOTP enrollment. [[27-WebAuthn-Registration-Ceremony]] covers WebAuthn registration. [[24-Weak-Enrollment-and-Recovery]] covers enrollment risk. [[02-Authentication-and-MFA]] covers factors. [[14-PAM-and-MFA]] covers privileged factor changes. [[04-Authentication-Assurance-Levels]] covers levels. [[22-Protocols-Architectures-Products-and-Disciplines]] explains categories.

## 14. Stage 12: Suspension and Credential Revocation

Suspension stops access without deleting the identity. [[21-Suspension-and-Deprovisioning]] covers the distinction. [[21-Credential-Revocation]] covers credential revocation. [[25-Token-Revocation]] covers token revocation. [[22-Session-Revocation]] covers session revocation. [[32-Ticket-Lifetime-and-Clock-Skew]] explains why existing tickets may remain valid. [[30-PAC]] explains group staleness. [[33-OIDC-Session-Security]] covers OIDC sessions. [[23-Logout-Propagation]] covers logout. [[29-Logout-Failures]] covers gaps. [[38-Secret-Rotation]] covers rotation. [[09-Password-Rotation]] covers password rotation. [[26-Key-Rotation]] covers keys. [[34-Secret-Management]] covers secrets. [[15-Secrets-Management-and-PIG]] covers a product pattern. [[12-AD-and-PAM]] covers privileged credentials. [[20-Emergency-Access]] covers emergency use. [[03-Shared-and-Break-Glass-Accounts]] covers break-glass accounts. [[29-Identity-Audit-Trails]] records the suspension. [[24-Identity-Governance-and-Administration]] explains oversight. [[20-Master-IAM-Architecture]] returns to the map. [[21-End-to-End-Identity-Flow]] returns to the flow.

## 15. Stage 13: Deprovisioning and Reconciliation

Deprovisioning removes the identity and its entitlements. [[21-Suspension-and-Deprovisioning]] covers removal. [[22-Reconciliation-and-Orphaned-Accounts]] covers reconciliation. [[23-Dormant-Accounts-and-Certification]] covers dormancy. [[27-Service-Account-Governance]] covers service account removal. [[42-Service-Account-Audit]] covers audits. [[34-Secret-Management]] covers secret cleanup. [[25-Token-Revocation]] covers token revocation. [[22-Session-Revocation]] covers session revocation. [[11-Role-Lifecycle-and-Certification]] covers role retirement. [[27-Entitlement-Management]] covers entitlements. [[29-Identity-Audit-Trails]] records the removal. [[24-Identity-Governance-and-Administration]] explains oversight. [[17-Joiner-Mover-Leaver]] returns to the lifecycle. [[01-IAM-and-Authentication]] explains why lifecycle matters to authentication. [[16-IAM-and-NIST-Digital-Identity]] covers assurance implications. [[17-IAM-and-ISO-27001]] covers management evidence. [[18-IAM-and-CIS-Controls]] covers control evidence. [[19-IAM-and-OWASP-Broken-Access-Control]] covers residual application risk. [[15-PAM-and-Zero-Trust]] covers privileged residual risk. [[20-Master-IAM-Architecture]] returns to the map.

Reconciliation asks whether every account has an owner and a purpose. [[22-Reconciliation-and-Orphaned-Accounts]] covers the method. [[23-Dormant-Accounts-and-Certification]] covers dormant accounts. [[42-Service-Account-Audit]] covers service accounts. [[14-Discovery-Engine]] covers discovery. [[16-Account-Discovery]] covers inventory. [[11-Directory-Services-and-Identity-Stores]] covers stores. [[11-AD-and-LDAP]] and [[13-Replication]] cover replication delays. [[32-Ticket-Lifetime-and-Clock-Skew]] covers ticket timing. [[21-End-to-End-Identity-Flow]] returns to this note.

## 16. Practical Implementation

### 16.1 Purpose

The example models the thirteen-stage flow as a state machine in Python. It uses synthetic stage names and no real data.

### 16.2 Prerequisites and Dependencies

Use Python 3.11 or later with no external packages. Values are synthetic.

### 16.3 Code

```python
from dataclasses import dataclass

STAGES = [
    "identity_creation",
    "credential_enrollment",
    "authentication",
    "mfa_verification",
    "token_issuance",
    "authorization",
    "resource_access",
    "session_management",
    "monitoring",
    "access_review",
    "identity_modification",
    "suspension",
    "deprovisioning",
]

@dataclass(frozen=True)
class FlowRecord:
    subject: str
    stage: str
    outcome: str

def advance(record: FlowRecord) -> tuple[bool, str]:
    if record.stage not in STAGES:
        return False, "unknown_stage"
    if record.stage == "deprovisioning":
        return True, "cycle_complete"
    return True, "continue"

record = FlowRecord("synthetic-user-01", "mfa_verification", "accepted")
print(advance(record))
```

### 16.4 Explanation

The function validates the stage name and recognizes that deprovisioning completes the cycle. [[17-Joiner-Mover-Leaver]] covers the lifecycle. [[20-Master-IAM-Architecture]] shows the components. [[21-End-to-End-Identity-Flow]] returns to this note. [[31-Authorization-Unit-Tests]] covers testing. [[29-Identity-Audit-Trails]] covers evidence records.

### 16.5 Execution and Expected Output

Run the script. Expected output is `(True, 'continue')` for the synthetic stage. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 16.6 Security and Limitations

The function contains no secrets and handles synthetic data. Limitations are that it does not enforce transitions and does not store records. A small test should assert that an unknown stage is rejected and that deprovisioning completes the cycle. [[21-End-to-End-Identity-Flow]] returns to this note. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why this is a model, not a protocol.

## 17. Security Analysis of the Flow

### 17.1 Assets

The assets are identity records, verifiers, assurance claims, tokens, sessions, policy rules, credentials, and audit records. [[05-Identity-Attributes]], [[19-Secret-Provisioning-and-Storage]], [[04-Authentication-Assurance-Levels]], [[11-Token-Lifecycle]], [[15-Token-and-Session-Services]], [[31-Authorization-Audit-Logging]], and [[34-Secret-Management]] cover them. [[20-Master-IAM-Architecture]] shows the map. [[21-End-to-End-Identity-Flow]] shows the sequence.

### 17.2 Threats and Mitigations

| Threat | Stage | Mitigation |
|---|---|---|
| Forged proofing | Creation | Verify with authoritative sources |
| Weak enrollment | Enrollment | Fresh authentication and validation |
| Credential stuffing | Authentication | MFA and rate limits |
| MFA fatigue | MFA verification | Number matching and strong factors |
| Token theft | Issuance | Short lifetime and sender constraining |
| Missing enforcement | Authorization and access | PEP on every path |
| Session hijack | Session management | Rotation and continuous evaluation |
| Log tampering | Monitoring | Protected append-only store |
| Stale access | Review | Risk-ranked certification |
| Excess change | Modification | Approval and audit |
| Standing privilege | Suspension | Time-bounded grants |
| Orphaned account | Deprovisioning | Reconciliation |

[[06-Identity-Proofing-and-Assurance]], [[24-Weak-Enrollment-and-Recovery]], [[29-Brute-Force-and-Spraying]], [[20-MFA-Fatigue]], [[29-Sender-Constrained-Tokens-DPoP-mTLS]], [[19-IAM-and-OWASP-Broken-Access-Control]], [[32-Session-Hijacking-and-Token-Theft]], [[29-Identity-Audit-Trails]], [[25-Access-Review-and-Certification]], [[28-Access-Request-and-Approval-Workflows]], [[05-Just-in-Time-Access]], and [[22-Reconciliation-and-Orphaned-Accounts]] cover the defenses.

### 17.3 STRIDE View

Spoofing targets creation, authentication, and federation. Tampering targets attributes, tokens, policy, and logs. Repudiation is reduced by event records at every stage. Information disclosure targets attributes, tokens, and recordings. Denial of service targets the IdP, PDP, and directory. Elevation of privilege targets role assignment and privileged checkout. [[20-Horizontal-and-Vertical-Escalation]] explains the directions. [[20-Master-IAM-Architecture]] shows the planes. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

### 17.4 Residual Risk

The flow reduces risk but does not remove it. [[25-IdP-Compromise]] covers a trusted authority failure. [[32-Session-Hijacking-and-Token-Theft]] covers token theft. [[19-IAM-and-OWASP-Broken-Access-Control]] covers missing enforcement. [[15-PAM-and-Zero-Trust]] covers privileged sessions. [[29-Identity-Audit-Trails]] covers evidence limits. [[24-Identity-Governance-and-Administration]] explains risk acceptance. [[16-IAM-and-NIST-Digital-Identity]], [[17-IAM-and-ISO-27001]], and [[18-IAM-and-CIS-Controls]] place residual risk in frameworks.

## 18. How the Flow Depends on the Architecture

The architecture defines components and responsibilities. The flow defines the order in which those components act. [[20-Master-IAM-Architecture]] is the map; [[21-End-to-End-Identity-Flow]] is the journey. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why the flow is not a protocol and the map is not a product. The pairwise integration notes [[01-IAM-and-Authentication]] through [[19-IAM-and-OWASP-Broken-Access-Control]] give the detailed relationships at each step.

> [!important]+ Design rule
>
> Record evidence at every stage, carry assurance across every boundary, enforce decisions on every path, and feed review findings back into the lifecycle. A flow with missing evidence is a flow that cannot be governed.

## 19. Common Mistakes and Misconceptions

- Treating creation as complete before proofing is verified.
- Enrolling a factor from a session created with a weak credential.
- Assuming an access token proves authentication.
- Checking a scope but not object ownership.
- Ignoring session revocation after a role change.
- Reviewing membership without reviewing the rights the role grants.
- Deleting an account without revoking its tokens and sessions.

## 20. Summary

The end-to-end identity flow has thirteen stages from creation to deprovisioning. Authentication produces sessions with assurance, authorization produces decisions, monitoring produces evidence, and review feeds changes back into the lifecycle. The flow is a loop, not a line. [[20-Master-IAM-Architecture]] shows the components. [[21-End-to-End-Identity-Flow]] returns to the flow. [[22-Protocols-Architectures-Products-and-Disciplines]] explains the categories.

## 21. Worked Scenario and Operational Review

### 21.1 Synthetic Walkthrough

A synthetic analyst is created from an HR source with a viewer role. The analyst enrolls a hardware key after proofing. At login, the identity provider authenticates the key at AAL3 and issues an OIDC ID token with an assurance claim. The application validates the token and creates a local session. A request to read a record reaches a PEP, which asks the PDP for a decision using directory attributes and ownership data. Access is granted and logged. Monitoring notices a broad directory query and raises a risk signal. The session service shortens the analyst's session. A quarterly review confirms the viewer role is still needed. Later the analyst moves to a new team; the old role is removed and an auditor role is added. The change requires a new logon to take effect. When the analyst leaves, the account is suspended, tokens and sessions are revoked, and the account is removed after reconciliation. [[17-Joiner-Mover-Leaver]], [[06-OIDC-and-SSO]], [[13-PDP-PEP-PIP-PAP]], [[36-Continuous-and-Context-Aware-Access]], [[25-Access-Review-and-Certification]], and [[21-Suspension-and-Deprovisioning]] cover the stages.

### 21.2 Review Questions

1. What are the thirteen stages of the flow?
2. Why is the flow a loop rather than a line?
3. Which stage produces assurance, and which consumes it?
4. Why must assurance survive a protocol boundary?
5. What evidence should each stage produce?
6. Why does deprovisioning require reconciliation?

### 21.3 Detailed Stage Dependencies

Creation feeds enrollment. [[18-Account-Creation-and-Verification]] and [[19-Secret-Provisioning-and-Storage]] cover them. Enrollment feeds authentication. [[02-Authentication-and-MFA]] covers the link. Authentication feeds MFA and assurance. [[04-Authentication-Assurance-Levels]] covers levels. Assurance feeds token issuance. [[03-ID-Token-vs-Access-Token]] covers artifacts. Tokens feed authorization. [[09-Authorization-and-OAuth-Scopes]] covers scopes. Authorization feeds resource access. [[25-Permission-Middleware]] covers enforcement. Access feeds sessions and monitoring. [[15-Token-and-Session-Services]] and [[16-Audit-and-Monitoring-Systems]] cover them. Monitoring feeds review. [[29-Identity-Audit-Trails]] covers the trail. Review feeds modification. [[27-Entitlement-Management]] covers entitlements. Modification feeds suspension and deprovisioning. [[21-Suspension-and-Deprovisioning]] covers removal. [[20-Master-IAM-Architecture]] shows the map. [[21-End-to-End-Identity-Flow]] returns to the flow.

### 21.4 Relationship to the Other Integration Notes

[[01-IAM-and-Authentication]] through [[19-IAM-and-OWASP-Broken-Access-Control]] cover pairs. [[20-Master-IAM-Architecture]] covers components. [[21-End-to-End-Identity-Flow]] covers sequence. [[22-Protocols-Architectures-Products-and-Disciplines]] covers categories. [[20-Master-IAM-Architecture]] returns to the map. A learner who can trace a synthetic identity through all thirteen stages understands how the module fits together.

## 22. Self-Check Questions and Answers

1. What are the thirteen stages? Creation, enrollment, authentication, MFA verification, token issuance, authorization, resource access, session management, monitoring, review, modification, suspension, and deprovisioning. [[21-End-to-End-Identity-Flow]]
2. Why is the flow a loop? Review findings change entitlements and deprovisioning leads to the next joiner. [[17-Joiner-Mover-Leaver]]
3. Which stage produces assurance and which consumes it? MFA verification produces it and authorization consumes it. [[04-Authentication-Assurance-Levels]]
4. Why must assurance survive a protocol boundary? A relying party cannot enforce a requirement it did not receive. [[17-Authentication-Context]]
5. What evidence should each stage produce? A record of the actor, time, input, decision, and resulting state. [[29-Identity-Audit-Trails]]
6. Why does deprovisioning require reconciliation? Because accounts can exist outside the main lifecycle and remain active. [[22-Reconciliation-and-Orphaned-Accounts]]
7. Why must enrollment follow strong proofing? Otherwise an attacker with a stolen password can register their own authenticator. [[24-Weak-Enrollment-and-Recovery]]
8. What is the role of the IdP session? It enables silent login for later applications, which is the SSO experience. [[18-IdP-Session]]
9. How does a role change reach an existing session? It may not until a new logon, because group data travels in tickets. [[30-PAC]]
10. What should monitoring detect? Unusual login times, failed challenges, broad directory queries, and unexpected privileged checkout. [[16-Audit-and-Monitoring-Systems]]
11. Why should access reviews be risk-ranked? Privileged and high-value access deserves more attention than routine roles. [[25-Access-Review-and-Certification]]
12. What is the difference between suspension and deprovisioning? Suspension stops access while keeping the identity; deprovisioning removes it. [[21-Suspension-and-Deprovisioning]]
13. How do the map, flow, and category guide relate? The map shows components, the flow shows sequence, and the guide classifies concepts. [[22-Protocols-Architectures-Products-and-Disciplines]]

## References

- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OASIS SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/) — OASIS. Accessed 2026-11-27.
- [RFC 4120: The Kerberos Network Authentication Service](https://www.rfc-editor.org/rfc/rfc4120) — IETF. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — NIST. August 2020. Accessed 2026-11-27.
