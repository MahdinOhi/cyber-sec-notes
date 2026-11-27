---
title: IAM and Authentication
module: Identity and Access Management
category: Integration
difficulty: Intermediate
tags:
  - identity-and-access-management
  - integration
  - authentication
  - identity-provider
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-63-4
  - OWASP Authentication Cheat Sheet
  - RFC 6749
---

# IAM and Authentication

> [!info]+ Key idea
>
> Identity and Access Management is the discipline that decides which identities exist and what they may do. Authentication is the mechanism that proves a claimed identity at a point in time. IAM provides the policy, lifecycle, and audit frame; authentication supplies the proof of identity inside that frame.

> [!warning]+ Authorized practice
>
> Every example in this note uses synthetic identities and a local lab. Never test authentication flows against a production identity provider without written permission. Never place real passwords, tokens, or multi-factor secrets in a note or a source file.

## 1. Introduction

A newcomer to security often treats identity and access management (IAM) and authentication as the same idea. They are not. IAM is the broad discipline that governs digital identities across their whole life. Authentication is one service inside that discipline. It answers a narrow question: is the person or system that claims an identity really that identity, right now?

This distinction matters in practice. A company can have excellent authentication and still suffer a breach because a former employee's account was never removed. The login worked perfectly; the IAM lifecycle failed. The reverse also happens. A company can have a perfect joiner-mover-leaver process and still be breached because its login endpoint accepts reused passwords. The lifecycle worked; the authentication failed. Both capabilities are required, and they are different.

This note explains how the two connect. It builds on the fundamentals in [[01-Authentication-Fundamentals]] and [[09-Enterprise-IAM-Architecture]]. It does not repeat their full explanations. Instead it shows the boundary between them: what IAM owns, what authentication owns, and where they exchange information.

## 2. Definitions and Boundaries

We begin with precise terms, because confusion here causes design errors later.

An identity is a set of attributes that describes a person, service, or device. An account is a record in a system that holds those attributes and entitlements. A principal is the entity that a system recognizes as the actor in an access decision. A credential is a secret or key that the principal presents to prove a claim. These four are different. See [[07-Identity-vs-Account-vs-Principal-vs-Credential]] for the full treatment.

Authentication is the process of establishing confidence that a principal is who it claims to be. It consumes a claimed identity and one or more authentication factors, then produces an authenticated session or an authentication assertion. Authorization is a separate process that decides what an authenticated principal may do. See [[01-Authentication-vs-Authorization]].

IAM is the set of policies, processes, and systems that create identities, assign entitlements, authenticate and authorize access, review access, and remove identities when they are no longer needed. Authentication is one capability in that set.

> [!note]+ A simple boundary test
>
> If a control answers "who are you", it belongs to authentication. If it answers "which accounts exist", "who approved this role", or "remove this leaver", it belongs to IAM. If it answers "what may you do", it belongs to authorization.

## 3. Historical Background

Early systems had no separate IAM layer. Each application kept its own user table, its own password store, and its own session logic. Authentication and identity management were fused inside every program. This worked when a company ran a handful of systems. It failed when companies ran hundreds.

Three pressures drove the split. First, users accumulated dozens of accounts and passwords, which led to reuse. Second, administrators had to create and delete accounts in every system by hand, which led to orphaned accounts. Third, auditors needed one place to show who had access to what. The answer was to pull identity data and authentication decisions out of applications into shared services: directories, identity providers, and authentication services. [[11-Directory-Services-and-Identity-Stores]] and [[10-Identity-Providers-and-Service-Providers]] describe those services.

The modern result is a layered architecture. A directory holds authoritative identity data. An identity provider performs authentication and issues assertions or tokens. Applications consume those assertions and make local authorization decisions. An IAM governance layer watches the whole lifecycle. Authentication became a callable service rather than a per-application feature.

This separation produced a second benefit that is easy to overlook. Once authentication is a shared service, it can be improved once for every application. Adding phishing-resistant authenticators, for example, becomes a change at the identity provider rather than a rewrite of every application. The same is true of password policy changes, lockout thresholds, and risk-based checks. Centralization turns a repeated engineering problem into a single controlled change.

Federation added another layer. Instead of asking every partner to create local accounts, organizations began to trust assertions issued by a partner identity provider. Authentication could now happen in one organization while access was granted in another. This is the basis of modern single sign-on and of the protocols discussed in [[01-SSO-Fundamentals]]. The IAM discipline still owns the trust relationship and the lifecycle of the federated identity; the authentication service still performs the proof. Neither role disappears when the login moves across an organizational boundary.

Cloud and software-as-a-service delivery accelerated the trend. Applications moved outside the corporate network, so network location stopped being a useful trust signal. Identity became the primary control plane. Authentication events became the most important telemetry in many security operations centers. This shift is one reason that IAM and authentication are now treated as a single strategic capability even though their implementations remain distinct.

## 4. Architecture: Where Authentication Sits in IAM

A useful mental model places authentication between the identity repository and the authorization layer. The identity repository answers "does this principal exist and what are its attributes". Authentication answers "does this presenter control the credential bound to that principal". Authorization answers "given those attributes and that authenticated session, is this action permitted".

The components involved are:

- The identity repository or directory, which stores canonical identity records and attributes.
- The identity provider (IdP), which hosts the authentication experience and issues tokens or assertions. See [[02-Identity-and-Service-Provider]].
- The authentication service, which verifies credentials and factors. It may be part of the IdP or a separate service. See [[12-Authentication-and-Authorization-Services]].
- The session and token service, which creates and tracks the authenticated state after a successful login. See [[15-Token-and-Session-Services]].
- The policy decision point and policy enforcement point, which make and enforce access decisions. See [[13-PDP-PEP-PIP-PAP]].
- The audit and monitoring system, which records authentication events. See [[16-Audit-and-Monitoring-Systems]].
- The governance layer, which manages the identity lifecycle and access reviews. See [[24-Identity-Governance-and-Administration]].

The following diagram shows these relationships. The arrows show the direction of a typical interactive login.

```mermaid
flowchart LR
  U["User or workload"] -->|"claims identity and factors"| A["Authentication service in the IdP"]
  D["Directory and identity repository"] -->|"provides attributes and credential references"| A
  G["IAM governance layer"] -->|"defines who may exist and which factors are required"| A
  A -->|"produces authenticated session"| S["Token and session service"]
  S -->|"supplies token or assertion"| P["Policy enforcement point in the application"]
  P -->|"asks for a decision"| PD["Policy decision point"]
  D -->|"supplies attributes"| PD
  A -->|"emits authentication events"| M["Audit and monitoring system"]
  G -->|"consumes review and event data"| M
```

Read the diagram as a chain of trust. The governance layer sets the rules. The directory supplies facts about identities. The authentication service turns a presentation of factors into an authenticated session. The session service carries that state forward. The policy layer converts identity attributes and session state into an allow or deny decision. Monitoring records every step so that governance can later review and correct the system.

Notice that no application in this diagram stores its own password table. That is the central architectural gain of separating IAM from authentication: one authentication service, one policy source, many consuming applications.

## 5. Authentication Internals Inside the IAM Frame

Authentication works by comparing a presented claim against a trusted record. The record lives in the identity repository. The comparison happens in the authentication service. The result is a session with a defined assurance level.

### 5.1 Credential Verification

For password authentication, the repository does not store the password. It stores a one-way derived value produced by a slow password hashing function such as Argon2id, bcrypt, scrypt, or PBKDF2. [[11-Argon2id-bcrypt-scrypt-PBKDF2]] explains those functions. The authentication service recomputes the derived value from the presented password and compares it to the stored value in constant time. It never stores or logs the plaintext.

For public-key authentication, the repository stores a public key. The authentication service sends a random challenge, and the presenter signs it. The service verifies the signature with the stored public key. [[13-Digital-Signatures-and-Challenge-Response]] and [[12-Public-Key-Cryptography-Authentication]] cover this pattern. The important IAM detail is that the public key is an attribute of the identity record, so revoking the identity or the key has the same lifecycle path as any other attribute change.

For certificate authentication, the repository trusts a certificate authority, and the service validates the chain and revocation status. [[18-Certificate-Chains-and-Validation]] and [[19-Certificate-Revocation-CRL-OCSP]] give the detail.

### 5.2 Factors and Assurance

A factor is a category of evidence: something you know, something you have, or something you are. [[03-Authentication-Factors]] defines the categories. When a system requires two independent categories, it uses multi-factor authentication. [[01-MFA-Fundamentals]] explains why independence matters.

NIST SP 800-63-4 defines authentication assurance levels (AAL). AAL1 permits single-factor authentication. AAL2 requires multi-factor authentication. AAL3 requires multi-factor authentication with a hardware-backed authenticator and verifier impersonation resistance. IAM chooses the required AAL for each resource; authentication implements it. This division is clean: governance sets the requirement, the authentication service enforces it, and the audit system records that it was met.

### 5.3 The Authentication Sequence

The next diagram shows a single login from the perspective of the components. It uses a synthetic user and a local lab identity provider.

```mermaid
sequenceDiagram
  participant U as User "lab user alice"
  participant C as Client application
  participant AS as Authentication service
  participant DS as Directory
  participant SS as Session service

  U->>C: "Enter username and password"
  C->>AS: "Verify claimed identity"
  AS->>DS: "Fetch credential record and attributes"
  DS-->>AS: "Stored verifier and attributes"
  AS->>AS: "Compare derived value and check AAL policy"
  AS-->>C: "Authentication result with assurance level"
  C->>SS: "Request session"
  SS-->>C: "Session handle"
  C-->>U: "Authenticated view"
  Note over C,SS: "TLS protects all transport hops"
```

The sequence shows why IAM and authentication are separate concerns. The directory lookup and the attribute fetch are IAM data services. The comparison and AAL check are authentication logic. The session creation is a token service. A failure in any one of them produces a different incident and a different remediation path.

### 5.4 Authentication State

It helps to model authentication as a small state machine. An identity begins in a claimed state when a principal presents an identifier. It moves to a verified state when the required factors pass. It may move to a step-up state when a sensitive action demands more assurance. It ends in a terminated state when the session expires or is revoked. IAM owns the transitions that depend on policy and lifecycle; the authentication service owns the transitions that depend on factor verification.

```mermaid
stateDiagram-v2
  state "Claimed" as SClaimed
  state "Verified" as SVerified
  state "Denied" as SDenied
  state "Step-up required" as SStepup
  state "Terminated" as STerminated
  [*] --> SClaimed
  SClaimed --> SVerified: factors accepted
  SClaimed --> SDenied: factors rejected
  SVerified --> SStepup: sensitive action
  SStepup --> SVerified: stronger factor accepted
  SVerified --> STerminated: expiry or revocation
  SDenied --> SClaimed: new attempt
  STerminated --> [*]
```

The state diagram makes two points clear. First, a verified state is not permanent; it decays with time and risk. Second, a denial is not the same as a termination. A denied attempt can be retried, while a terminated session requires a new authentication. Confusing these states is a common cause of login loops and of session fixation weaknesses, which are covered in [[24-Session-Fixation-and-Hijacking]].

## 6. Security Analysis

### 6.1 Assets

The assets in this boundary are the identity records, the stored verifiers, the authentication service configuration, the session tokens, and the authentication logs. An attacker who changes an identity record gains access without breaking authentication. An attacker who steals a session token bypasses authentication entirely. An attacker who alters the AAL policy can downgrade every login in the system.

### 6.2 Threats and Trust Boundaries

The main trust boundary sits between the client and the authentication service. Everything inside that boundary must be validated. The table below maps common threats to the component that must handle them.

| Threat | Component that owns the defense | Typical mitigation |
|---|---|---|
| Password spraying and brute force | Authentication service | Rate limits, lockout, breached-password screening |
| Credential stuffing | Authentication service and IAM | Reuse detection, MFA, identity risk scoring |
| Phishing and adversary-in-the-middle | Authentication service and MFA | Phishing-resistant factors such as WebAuthn |
| Orphaned account after departure | IAM lifecycle | Automated deprovisioning and reconciliation |
| Stolen session token | Session service | Short lifetimes, rotation, sender constraining |
| Privileged account misuse | IAM and PAM | Separation of duties, vaulting, just-in-time access |
| Log tampering | Audit system | Append-only storage and independent time source |

### 6.3 STRIDE View

Applying the STRIDE model to the authentication boundary gives a compact threat inventory. Spoofing is the primary concern: an attacker presents a false identity. Tampering appears when an attacker alters an assertion or a session. Repudiation appears when logs are incomplete. Information disclosure appears when verifiers or tokens leak. Denial of service appears when the authentication service is flooded. Elevation of privilege appears when a low-assurance session is accepted for a high-assurance action.

Each STRIDE category maps back to a shared control. Spoofing is met with strong factors and assurance levels. Tampering is met with signatures and validation. Repudiation is met with tamper-evident audit logs. Information disclosure is met with secret management. Denial of service is met with rate limiting and capacity planning. Elevation is met with step-up authentication and policy checks at the resource.

### 6.4 Residual Risk

No design removes all risk. A phishing-resistant authenticator reduces credential theft but does not protect a session after the login. A perfect lifecycle process does not help if an account is shared. Residual risk must be accepted explicitly by the system owner and reviewed on a schedule. This is an IAM governance decision, not an authentication decision.

Three residual risks deserve special attention. The first is session theft: once authentication produces a token, anyone who holds that token may replay it until it expires. The second is recovery abuse: an attacker who cannot beat the login often attacks the password reset path instead. [[34-Weak-Recovery-Workflows]] explains this pattern. The third is insider misuse: a legitimate user with excessive entitlements does not need to defeat authentication at all. [[26-Separation-of-Duties-and-Least-Privilege]] describes the governance control.

A mature team tracks these risks with metrics rather than opinions. Useful measures include the percentage of logins that use phishing-resistant factors, the median time to deprovision a leaver, the count of orphaned accounts found in reconciliation, and the share of privileged sessions that require step-up. Each metric spans both disciplines, which is another reason to govern them together.

## 7. Practical Implementation

The following example demonstrates the narrow handoff between IAM data and authentication logic. It uses a synthetic identity record and a local password hashing library. It never stores a plaintext password.

### 7.1 Purpose

The example verifies a submitted password against a stored Argon2id verifier and then records an authentication event. It shows how the identity record comes from a directory-like store and how the authentication result is emitted for monitoring.

### 7.2 Prerequisites and Dependencies

Use Python 3.11 or later in an isolated lab. Install the maintained Argon2 library with `pip install argon2-cffi`. No secret is hard-coded. The placeholder synthetic values come from environment variables so that nothing sensitive can be committed.

### 7.3 Code

```python
import os
import json
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError, VerificationError

hasher = PasswordHasher()

#Synthetic lab record. In production this comes from the directory service.
def load_identity_record(user_id: str) -> dict:
    return {
        "user_id": user_id,
        "required_aal": os.environ.get("LAB_REQUIRED_AAL", "aal2"),
        "stored_verifier": os.environ["LAB_SYNTHETIC_VERIFIER"],
        "active": True,
    }

def verify_password(user_id: str, submitted: str) -> dict:
    record = load_identity_record(user_id)
    if not record["active"]:
        return {"result": "deny", "reason": "inactive_identity"}
    try:
        hasher.verify(record["stored_verifier"], submitted)
    except (VerifyMismatchError, VerificationError):
        return {"result": "deny", "reason": "invalid_factor"}
    if hasher.check_needs_rehash(record["stored_verifier"]):
        pass  # Rehash through the IAM update path, never inline in the login.
    return {"result": "allow", "user_id": user_id, "aal": record["required_aal"]}

def emit_auth_event(event: dict) -> None:
    print(json.dumps({"event": "authentication", **event}, sort_keys=True))

if __name__ == "__main__":
    submitted = os.environ.get("LAB_SUBMITTED_PASSWORD", "")
    outcome = verify_password("synthetic-user-01", submitted)
    emit_auth_event(outcome)
    print(outcome["result"])
```

### 7.4 Explanation

`load_identity_record` stands in for the directory lookup. It reads a synthetic verifier from an environment variable, so no secret appears in the source. `verify_password` checks the active flag before testing the factor. This order prevents a disabled identity from being used even if its verifier still matches. The `check_needs_rehash` branch shows where a parameter upgrade belongs: in the IAM update path, not inside the login request. `emit_auth_event` writes a structured event to standard output for collection by the monitoring system.

### 7.5 Execution and Expected Output

Set `LAB_SYNTHETIC_VERIFIER` to the hash of a synthetic test value and run the script. With a correct submitted value the result line is `allow` and the event object contains `aal2`. With an incorrect value the result line is `deny` and the reason is `invalid_factor`. Output shown here is illustrative and not a captured run.

### 7.6 Error Handling, Security, Limitations, and Testing

The code handles a failed verification explicitly and returns a deny result. It does not reveal whether the user exists, which prevents user enumeration through response differences. In a real system the deny path also feeds a rate limiter. Security depends on the maintained Argon2 library rather than custom cryptography. Limitations are significant: this example has no rate limiting, no multi-factor step, and no session creation. It illustrates only the credential comparison. A small test should assert that an inactive identity is denied even with a correct factor, and that a wrong factor is denied. Validation state is `NOT_TESTED`; the snippet has not been executed.

### 7.7 Recording the Handoff

The second example shows how an authentication result becomes a session record. It is deliberately simple and uses a synthetic random identifier from the platform. It does not generate tokens and does not implement cryptography.

```python
import secrets
import time
from dataclasses import dataclass

@dataclass
class SessionRecord:
    handle: str
    user_id: str
    aal: str
    issued_at: int
    expires_at: int

def create_session(user_id: str, aal: str, lifetime_seconds: int = 900) -> SessionRecord:
    now = int(time.time())
    return SessionRecord(
        handle=secrets.token_urlsafe(32),
        user_id=user_id,
        aal=aal,
        issued_at=now,
        expires_at=now + lifetime_seconds,
    )

record = create_session("synthetic-user-01", "aal2")
print({"handle_length": len(record.handle), "aal": record.aal})
```

The `secrets` module supplies a cryptographically secure random handle. The lifetime is short on purpose, because session theft is easier when tokens live long. A production system adds rotation, revocation, and binding to the client. [[20-Session-Cookies]] and [[22-Session-Revocation]] cover those controls. The expected output format is a small object with `handle_length` around 43 and `aal` equal to `aal2`. This is illustrative and not a captured run. Validation state is `NOT_TESTED`.

## 8. Advanced Topics

### 8.1 Adaptive and Step-Up Authentication

Modern IAM frameworks do not treat authentication as a single all-or-nothing event. They evaluate risk signals such as device posture, location, and time, then choose an assurance level. If risk is high, the framework demands a second factor. [[03-Step-Up-and-Adaptive-Authentication]] covers the mechanics. The IAM layer defines the policy and the authentication layer executes it. [[36-Continuous-and-Context-Aware-Access]] extends this to continuous evaluation during a session.

### 8.2 Machine and Workload Identities

Authentication is not only about people. Services authenticate to other services using short-lived credentials or signed assertions. [[03-Workload-and-Service-Identity]] and [[32-Short-Lived-Credentials-and-Workload-Federation]] describe these patterns. IAM still owns the lifecycle: a workload identity must be issued, rotated, and retired just like a human identity. The authentication service verifies a key or token instead of a password.

### 8.3 Failure Modes and Audit Limits

Common failures include a directory outage that blocks every login, a monitoring gap that hides a spike in failures, and a lifecycle gap that leaves a departed user active. Audit data has limits: a log that records a successful login does not prove that the right person typed the password. Correlating authentication events with lifecycle changes is the only way to detect some account misuse. [[29-Identity-Audit-Trails]] discusses these limits.

### 8.4 Zero Trust

Zero Trust assumes that no network location is trustworthy. Authentication becomes one signal in every access decision rather than a one-time gate at the network edge. [[35-Zero-Trust-Identity-Principles]] and [[15-PAM-and-Zero-Trust]] explain the model. The practical effect is that authentication must be frequent, assurance-aware, and bound to the resource, not just to the network.

### 8.5 Federation and Trust Lifecycle

When authentication is federated, the identity provider that performs the login is not the application that grants access. The relationship between them is a trust relationship, and trust relationships have a lifecycle just like accounts. They must be created with a clear owner, scoped to specific audiences, monitored for misuse, and revoked when the partnership ends. [[11-Trust-Relationships]] and [[04-Federation-and-Trust]] describe the mechanisms. An expired or over-broad trust relationship can allow a partner's weak authentication to grant access to a strong resource, which is why governance must review federation settings on the same schedule as user access.

### 8.6 Scale and Availability

At large scale, the authentication service becomes a critical dependency. A directory outage can stop every login, so systems cache non-sensitive identity attributes and degrade gracefully. Caching sensitive verifiers is dangerous because a cache can outlive a revocation. A good design caches attributes but always rechecks active status at the authoritative source for privileged actions. Rate limiting must be distributed so that an attacker cannot bypass it by spreading attempts across nodes. Capacity planning uses observed peak login rates rather than average load.

## 9. How the Two Disciplines Depend on Each Other

The relationship can be stated in one sentence in each direction.

IAM depends on authentication to make the lifecycle meaningful. A role assignment has no value until a real principal can prove it controls the identity that holds the role. Without authentication, an entitlement is just a row in a table.

Authentication depends on IAM for authority. The authentication service must know which identities exist, which factors are enrolled, which assurance level is required, and when to stop trusting an identity. Without IAM, the service would be verifying credentials against data with no owner and no lifecycle.

This mutual dependency is why mature organizations put both under one governance model. They also keep the implementation boundaries sharp so that a change to a password policy does not require a change to the joiner process, and a change to the lifecycle process does not require a change to the login endpoint.

> [!important]+ Design rule
>
> Put lifecycle decisions in IAM, factor verification in the authentication service, and access decisions in authorization. Let them communicate through well-defined data: identity records, assurance levels, sessions, and events.

## 10. Common Mistakes and Misconceptions

- Treating a successful login as proof of authorization. A login proves identity; it does not grant access.
- Storing application-local password tables when a shared IdP exists. This recreates the problem IAM was built to solve.
- Skipping deprovisioning because "the account will just be disabled later". Orphaned accounts are a top finding in access reviews.
- Using self-asserted assurance. A client that says it is multi-factor authenticated is not a trusted source. The IdP must assert it.
- Ignoring log correlation. Authentication events are only useful when joined with lifecycle and authorization events.
- Assigning assurance levels per application instead of per resource. A single application may contain both public and sensitive functions.
- Treating a disabled account as equivalent to a deleted account. Disabled identities can be re-enabled by an attacker who gains administrative access.
- Letting service accounts use interactive passwords. Workload identities should use keys or short-lived credentials.

## 11. Summary

IAM is the governing discipline; authentication is one mechanism inside it. IAM decides which identities exist, what assurance they require, and when they are removed. Authentication proves a claimed identity to that required level and produces a session. The two exchange identity records, assurance levels, sessions, and events. Keeping the boundary clear prevents design errors and makes incidents easier to diagnose.

## References

- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [CISA Identity and Access Management](https://www.cisa.gov/topics/cyber-best-practices/identity-and-access-management) — CISA. Accessed 2026-11-27.
- [Microsoft Learn: Identity and access management](https://learn.microsoft.com/azure/active-directory/identity-fundamentals/) — Microsoft. Accessed 2026-11-27.
