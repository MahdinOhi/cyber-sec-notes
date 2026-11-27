---
title: OpenID Connect and Single Sign-On
module: Identity and Access Management
category: Integration
difficulty: Advanced
tags:
  - identity-and-access-management
  - integration
  - openid-connect
  - sso
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OpenID Connect Discovery 1.0
  - RFC 9700
---

# OpenID Connect and Single Sign-On

> [!info]+ Key idea
>
> OpenID Connect turns an OAuth authorization exchange into a single sign-on system by adding a validated ID token and a shared provider session. SSO comes from the provider session; OIDC makes the login result portable and verifiable at every application.

> [!warning]+ Authorized practice
>
> Use a local OpenID Provider and synthetic relying parties. Never record real ID tokens, session cookies, or personal claims. Never test logout propagation against production applications.

## 1. Introduction

Single sign-on means a user authenticates once and reaches several applications without repeating credentials. OpenID Connect (OIDC) is one of the main protocols used to build it for web applications. OIDC is an identity layer on OAuth 2.0, specified by the OpenID Foundation. It adds an ID token, standard claims, discovery, a JSON Web Key Set endpoint, and logout primitives. [[01-OpenID-Connect-Fundamentals]] introduces these pieces.

The SSO property itself does not come from a token. It comes from a session at the OpenID Provider (OP). When a user logs in at the OP, the OP sets a session cookie scoped to its own origin. Later, when any application redirects the browser to the OP, the OP can issue a new authorization code without prompting the user again. The ID token is the evidence each application receives that a login happened. [[18-IdP-Session]] explains the session, and [[03-ID-Token-vs-Access-Token]] explains the token.

This note connects [[01-SSO-Fundamentals]] with [[01-OpenID-Connect-Fundamentals]] and [[13-OIDC-for-SSO]]. It focuses on how the provider session, the ID token, and the local application session fit together, and on what must be validated at each step.

## 2. Definitions and Boundaries

An OpenID Provider is the authority that authenticates users and issues ID tokens. A Relying Party is an application that consumes ID tokens. [[02-OpenID-Provider-and-Relying-Party]] defines the roles. These are the same components as an identity provider and a service provider in SSO terminology.

The OP session is the shared login state. The RP session is a local session created inside each application. They have different lifetimes and different logout behavior. [[19-Application-Session]] covers the RP side. A common design error is to treat them as one session. [[23-Logout-Propagation]] explains the consequences.

An ID token is a signed JWT that asserts an authentication event for a subject at an audience. [[21-JWT-Structure-and-JOSE]] covers the structure. Access tokens are used at APIs and at the UserInfo endpoint. [[04-Claims-and-UserInfo]] explains claims.

> [!note]+ SSO boundary test
>
> If the OP session ends and a new application still signs the user in silently, SSO is active. If every application asks for credentials again, there is no shared session even if OIDC tokens are used.

### 2.1 OIDC Compared With SAML and Kerberos

| Aspect | OIDC | SAML 2.0 | Kerberos |
|---|---|---|---|
| Token format | JSON Web Token | XML assertion | Tickets |
| Browser transport | Redirect plus code | Redirect or POST binding | Not browser-native |
| Typical use | Web and mobile apps | Enterprise SaaS | Domain networks |
| Shared session | OP session | IdP session | Ticket-granting ticket |
| Logout | Front and back channel | Single logout profile | Ticket expiry |
| Key publication | JWKS endpoint | Metadata | KDC |

OIDC is often chosen for new web applications because it fits JSON tooling and supports native and mobile clients. SAML remains common in enterprise portals. Kerberos remains strong inside Windows domains. [[17-SSO-Protocol-Comparison]] and [[35-Shared-Identity-Authentication]] compare the patterns. An enterprise may run all three behind a broker. [[11-Identity-Broker]] explains the broker role.

### 2.2 What OIDC Adds to SSO

OIDC standardizes the identity artifact and its validation. Without it, an SSO system would need a proprietary way to tell each application who logged in. It also standardizes discovery so an application can find endpoints without hard-coded configuration. Discovery 1.0 defines the well-known metadata document. [[07-Provider-Metadata-and-Discovery]] covers it. The JWKS endpoint lets applications verify signatures with published keys. [[08-JWKS-Endpoint]] covers it.

OIDC also carries authentication context through the `acr` and `amr` claims. An application that requires multi-factor authentication can check these claims rather than assume them. [[17-Authentication-Context]] explains the values. This is where IAM policy and the SSO protocol connect.

## 3. Background and Evolution

OIDC was created to solve the identity gap in OAuth-based login systems. Early web SSO used SAML, which worked but was heavy for modern applications. As applications adopted OAuth 2.0 for API delegation, teams needed a light identity layer that reused the same endpoints and token flow. OIDC Core 1.0 delivered that.

The initial specification included implicit and hybrid flows. Those flows delivered tokens through the browser and were vulnerable to leakage through browser history and referrers. Current practice uses the authorization code flow with PKCE. RFC 9700, the OAuth Security Best Current Practice published in January 2025, requires PKCE for public clients and recommends it for confidential clients. It also states that the implicit grant should not be used. [[17-Implicit-Flow-Legacy-Status]] records the status of the legacy flow.

Logout was added in a separate specification after deployments discovered that ending the OP session did not end RP sessions. OpenID Connect defines RP-initiated logout, front-channel logout, and back-channel logout. [[19-RP-Initiated-Logout]] and [[20-Front-Channel-and-Back-Channel-Logout]] explain them. Logout remains imperfect because the browser is distributed and untrusted.

Federation added another dimension. A company could let a partner's IdP authenticate users for its own applications. OIDC supports this through trust relationships and issuer validation. [[11-Trust-Relationships]] explains the governance. [[33-OIDC-SSO-Integration]] describes how OIDC fits a broader SSO program.

## 4. Architecture: OIDC SSO Components

The following diagram shows a provider serving two relying parties.

```mermaid
flowchart LR
  U["User"] -->|"authenticates once"| OP["OpenID Provider"]
  OP -->|"shared OP session"| SESS["OP session store"]
  RP1["Relying Party one"] -->|"auth request"| OP
  RP2["Relying Party two"] -->|"auth request"| OP
  OP -->|"code and ID token"| RP1
  OP -->|"code and ID token"| RP2
  RP1 -->|"creates"| LS1["Local session one"]
  RP2 -->|"creates"| LS2["Local session two"]
  DISC["Discovery document"] -->|"endpoints"| RP1
  JWKS["JWKS endpoint"] -->|"public keys"| RP2
  LOGOUT["Logout service"] -->|"front or back channel"| RP1
```

The diagram shows the asymmetry of SSO. One OP session feeds several independent RP sessions. Discovery and JWKS are configuration inputs that must be trusted. Logout must reach every RP; otherwise sessions remain alive.

### 4.1 First Login and Silent Login

On the first login, the OP shows a login page and authenticates the user. It creates an OP session and issues a code to the RP. On later logins to a different RP, the OP sees a valid session and may skip the login page. The RP still receives a fresh code and a fresh ID token. This is why the nonce matters: it binds the new token to the new request even though no new credentials were entered. [[25-Nonce-and-Auth-Time]] explains the claim.

A subtle risk is that a long-lived OP session lets anyone with access to the browser silently sign in to every connected application. Physical device access therefore becomes more valuable to an attacker. Short idle timeouts and re-authentication for sensitive applications reduce this risk. [[21-Timeout-Policy]] covers the controls.

### 4.2 Validation at Each Relying Party

Every RP must validate the ID token independently. It verifies the signature with a key from the trusted JWKS, checks issuer, audience, expiry, and nonce, and then creates a local session. One RP's validation does not protect another. [[27-ID-Token-Validation-Steps]] gives the ordered steps. A common error is to rely on the OP session cookie at the RP, which couples the application to the provider and breaks when session policies differ.

```mermaid
sequenceDiagram
  participant U as User
  participant RP as Relying Party
  participant OP as OpenID Provider
  U->>RP: "Open application"
  RP->>OP: "Auth request with nonce and state"
  OP->>U: "Login prompt on first access"
  U->>OP: "Credentials and factor"
  OP-->>RP: "Authorization code"
  RP->>OP: "Redeem code with PKCE verifier"
  OP-->>RP: "ID token and access token"
  RP->>OP: "Fetch JWKS keys"
  RP->>RP: "Validate all required claims"
  RP-->>U: "Local application session"
  Note over RP,OP: "Each RP validates independently"
```

The sequence shows that validation is local to each RP. The OP issues; the RP decides. This separation is what makes federation safe.

## 5. Security Analysis

### 5.1 Assets

The assets are the OP session cookie, the ID token, the signing keys, the client registrations, the discovery document, and the local RP sessions. A stolen OP session can seed many applications. A stolen signing key can forge identity for all RPs. A poisoned discovery document can redirect every RP to attacker endpoints.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| OP session theft | Shared session | Secure cookies, idle timeout, binding |
| ID token replay | RP validation | Nonce bound to request |
| Audience confusion | RP session | Explicit audience check |
| Discovery poisoning | Client config | Issuer match on discovery document |
| Logout gap | Local sessions | Front and back channel logout |
| Assurance downgrade | Sensitive action | Check `acr` and `amr` claims |
| IdP compromise | All applications | Tiered administration and monitoring |

[[31-Token-Replay]], [[28-Issuer-and-Audience-Validation]], and [[29-Logout-Failures]] explain these attacks. [[25-IdP-Compromise]] covers the compromise scenario.

### 5.3 STRIDE View

Spoofing is reduced by signed ID tokens but returns if the OP is compromised. Tampering targets tokens and discovery; signatures and issuer checks address it. Repudiation requires correlating IdP authentication with RP session creation. Information disclosure targets claims and session cookies. Denial of service targets the OP, which can block all applications. Elevation of privilege appears when an RP ignores assurance claims and accepts a weak login for a sensitive function.

### 5.4 Residual Risk and Trust Boundaries

OIDC SSO does not eliminate session theft. A stolen RP session cookie bypasses OIDC entirely. It does not guarantee logout, because browser state is distributed. It does not prove that the right human performed the login if the OP authentication is weak. Defense in depth uses short lifetimes, step-up, continuous evaluation, and audit correlation. [[36-Continuous-and-Context-Aware-Access]] extends the model.

```mermaid
flowchart LR
  OP["Trusted OP"] -->|"signed token"| RP["RP validation boundary"]
  DISC["Discovery is untrusted until checked"] -->|"metadata"| RP
  JWKS["Published keys"] -->|"verification keys"| RP
  RP -->|"fresh local session"| LS["Local session store"]
  BROWSER["Browser is untrusted"] -->|"carries codes"| RP
```

Only the RP creates the local session, and only after validation. The browser is a courier, not an authority.

## 6. Practical Implementation

### 6.1 Purpose

The example creates an RP configuration and a local session record from a validated identity. It uses only the standard library and synthetic values.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later. No external packages are required. Values come from environment variables and are synthetic.

### 6.3 Code

```python
import os
import secrets
import time
from dataclasses import dataclass

ISSUER = os.environ["LAB_ISSUER"]
CLIENT_ID = os.environ["LAB_CLIENT_ID"]
AUDIENCE = os.environ["LAB_AUDIENCE"]

@dataclass
class LocalSession:
    handle: str
    subject: str
    acr: str
    issued_at: int

def create_local_session(validated_claims: dict) -> LocalSession:
    if validated_claims["iss"] != ISSUER:
        raise ValueError("issuer mismatch")
    if CLIENT_ID not in validated_claims["aud"]:
        raise ValueError("audience mismatch")
    return LocalSession(
        handle=secrets.token_urlsafe(32),
        subject=validated_claims["sub"],
        acr=validated_claims.get("acr", "unknown"),
        issued_at=int(time.time()),
    )

session = create_local_session({
    "iss": ISSUER,
    "aud": [CLIENT_ID],
    "sub": "synthetic-subject-0100",
    "acr": "aal2",
})
print({"handle_length": len(session.handle), "acr": session.acr})
```

### 6.4 Explanation

The function rechecks issuer and audience before creating a session, so validation is not assumed from a caller. The session handle is generated fresh after login, which avoids session fixation. `secrets` provides a secure random source. The assurance context is stored so later authorization decisions can use it. [[38-OIDC-Session-Creation]] covers a fuller implementation.

### 6.5 Execution and Expected Output

Set the environment variables and run. Expected output is a small object with `handle_length` around 43 and `acr` equal to `aal2`. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The function fails closed on a mismatch. Limitations are that it does not verify a signature and does not check expiry; those happen earlier in the validation pipeline. A small test should assert that a wrong issuer raises, a wrong audience raises, and a valid claim set produces a fresh handle that differs between calls.

### 6.7 Logout Record

A companion function can record logout by hashing the session handle. The hash is sufficient for correlation and does not create a replayable secret in the log. [[39-OIDC-Logout-Implementation]] explains the logout flow.

## 7. Advanced Topics

### 7.1 Step-Up and Assurance Propagation

An application can request a higher assurance level when a sensitive action is attempted. The OP performs step-up and issues a token with a stronger `acr`. The application must replace or augment the existing session assurance rather than keep the old level. [[30-Step-Up-Implementation]] explains the mechanism. [[03-Step-Up-and-Adaptive-Authentication]] covers the policy.

### 7.2 Logout Propagation

Front-channel logout uses the browser to notify RPs, which is simple but can fail if a browser is closed. Back-channel logout uses direct server requests, which is reliable but requires server-to-server connectivity. [[20-Front-Channel-and-Back-Channel-Logout]] compares them. [[26-Single-Logout-Profile]] compares the SAML equivalent. A robust system may use both.

### 7.3 Federation and Brokering

An OP can federate with other providers so that a partner's users can access local applications. The local OP becomes a broker. [[11-Trust-Relationships]] explains the trust review. Every federated assertion must still be validated against the expected issuer. [[32-Account-Linking-Vulnerabilities]] describes a failure that occurs when subject binding is wrong.

### 7.4 Failure Modes and Audit

Common failures include stale JWKS caches, clock skew, audience mismatch, and logout gaps. Audit records should include issuer, subject, audience, assurance context, and a hash of the local session handle. [[36-SSO-Audit-Logging]] covers correlation. Without these records, the impact of an OP compromise cannot be scoped.

### 7.5 Scale Considerations

A provider serving many RPs must handle high redirect and token volumes. Discovery documents and JWKS sets should be cached with refresh on rotation. [[26-Key-Rotation]] explains rotation. OP session stores must be shared across nodes so that a user is not prompted again when a request lands on a different node.

### 7.6 Governance of Relying Parties

Each RP is an entitlement holder with an owner and a reviewed scope set. [[27-Entitlement-Management]] explains the governance model. New RPs should require approval, and retired RPs should be removed from the provider's registration list. Orphaned registrations are a recurring finding in access reviews. [[25-Access-Review-and-Certification]] covers the review process.

### 7.7 Protocol Choice

OIDC is not the only SSO protocol. The choice depends on the application estate. [[22-Protocols-Architectures-Products-and-Disciplines]] explains how to reason about protocols versus architectures. [[17-SSO-Protocol-Comparison]] compares the options. The governance requirement is constant: whichever protocol is used, authentication strength must be enforced and evidence must be auditable.

## 8. How OIDC and SSO Depend on Each Other

OIDC gives SSO a portable, verifiable login artifact. SSO gives OIDC a shared authentication session that makes silent login possible. Without the OP session, OIDC becomes a per-application login, which is not SSO. Without OIDC, an SSO system needs a proprietary assertion format.

The dependency is mutual in practice. SSO needs a standard identity token to tell applications who logged in. OIDC needs a session at the provider to deliver the user experience that SSO promises. IAM sets the assurance policy above both. [[06-OIDC-and-SSO]] provides the broader integration view.

> [!important]+ Design rule
>
> Keep the OP session and RP sessions separate. Validate every ID token at every RP. Propagate logout explicitly and record the result.

## 9. Common Mistakes and Misconceptions

- Treating the OP session cookie as an RP session.
- Skipping nonce validation on silent login because no new credentials were entered.
- Assuming one RP's validation protects another RP.
- Ignoring `acr` and `amr` claims when policy requires MFA.
- Believing that ending the OP session ends all application sessions.
- Hard-coding discovery endpoints instead of validating the issuer.

## 10. Summary

OIDC SSO rests on a shared OP session and independently validated ID tokens at each RP. The provider authenticates once; each application creates a fresh local session after full validation. Assurance claims carry the strength of the login. Logout must be propagated explicitly, and audit records must correlate the OP login with every RP session.

## 11. Worked Scenario and Operational Review

### 11.1 A Synthetic Login Chain

A synthetic analyst opens three applications in one morning. The first login at the OP uses a password and a hardware key, producing an `acr` of AAL3. Each application receives a code, redeems it, validates the ID token, and creates a local session with its own audience. When the analyst opens the third application, the OP session is still valid, so no new credential prompt appears. The third token has a fresh nonce, so it cannot be replayed from the earlier request. An attacker who steals the second application's token cannot use it at the first application because the audiences differ. This is the intended behavior of OIDC SSO.

### 11.2 Logout Reconstruction

If the analyst logs out, the OP must notify all three RPs. A front-channel message may be dropped by a closed browser tab; a back-channel message reaches only RPs with server connectivity. The audit system should record which RPs confirmed logout and which did not. The organization can then shorten local session lifetimes at the unconfirmed RPs. [[29-Logout-Failures]] explains these gaps. A hash of each session handle allows correlation without storing replayable secrets.

### 11.3 Migration Path

An enterprise moving from a legacy SAML system often introduces a broker that speaks SAML to old applications and OIDC to new ones. The broker must preserve assurance information across the translation. If the SAML assertion carries an authentication context and the OIDC token carries `acr`, the broker must map them explicitly. [[17-Authentication-Context]] explains the SAML side. A silent downgrade during migration is a common finding and should be tested.

### 11.4 Review Questions

1. What component provides the SSO property in an OIDC system?
2. Why does each RP validate the ID token independently?
3. What does the nonce protect, and why does it matter on silent login?
4. How do `acr` and `amr` connect IAM policy to the SSO flow?
5. Why is logout harder than login in a federated system?
6. What would an attacker gain from stealing the OP session versus one RP token?

### 11.5 Risk and Zero Trust

OIDC SSO concentrates trust in the provider. That makes the provider a tier-one asset requiring strong administrative controls and monitoring. [[45-Tiered-Administration]] gives the tiering model. SSO alone is not Zero Trust, because a valid session is still a static grant. [[35-Zero-Trust-Identity-Principles]] explains the additional requirement for continuous evaluation. Step-up and session re-evaluation bridge the two. A practical first step is to record assurance claims in every local session, because a system cannot enforce a level it did not store.

## 12. Detailed Component Responsibilities

### 12.1 The Provider's Obligations

The OpenID Provider has more obligations than a plain OAuth authorization server. It must authenticate the user at a policy-defined assurance level, maintain a session with a defined lifetime and idle timeout, issue ID tokens with correct issuer, subject, audience, and time claims, publish discovery metadata and signing keys, and participate in logout propagation. Each of these is a trust boundary in its own right. A provider that issues correct tokens but fails at logout leaves sessions alive. A provider with strong authentication but weak session cookie protection can be bypassed without touching the login. [[33-OIDC-Session-Security]] covers session protections.

The provider also owns the registration of relying parties. Each registration binds a client identifier to redirect URIs, allowed scopes, and an audience. RFC 9700 requires exact redirect URI string matching, and a provider that accepts loosely matched URIs creates a code interception path. Registration changes should be audited and reviewed on a schedule, because a registration modified by an attacker can redirect every future login. [[41-IdP-Configuration]] explains the configuration surface.

### 12.2 The Relying Party's Obligations

The relying party must build the authentication request correctly, bind state and nonce to its own session, protect the PKCE verifier, validate the returned token in full, and create a fresh local session only after validation. It must also implement logout handling and decide how to use assurance claims in authorization decisions. A relying party that delegates validation to a client-side library without checking the configuration has not actually validated anything. [[36-ID-Token-Validation-Code]] shows a code-level implementation.

The relying party should also decide what to do when the provider is unavailable. A system that fails open and accepts users without a token has a critical vulnerability. A system that fails closed is safer but less available. Many organizations cache validated identity data for a short period and revalidate when the provider returns. The cache must never outlive the assurance decision it supported.

### 12.3 The User's Role

The user is not a trusted component, but the user experience determines whether security controls are followed. A login that asks for too many factors too often encourages workarounds, such as writing down one-time codes or approving prompts without reading them. [[20-MFA-Fatigue]] explains the effect. Adaptive authentication reduces friction by stepping up only when risk is high. [[03-Step-Up-and-Adaptive-Authentication]] covers the policy. IAM owns the balance between friction and assurance.

### 12.4 The Audit System's Role

The audit system must join events across three systems: the provider's authentication and session events, each relying party's token validation and session events, and the logout service's propagation events. Without all three, an investigator cannot determine the impact of a provider compromise. [[29-Identity-Audit-Trails]] explains the general model, and [[36-SSO-Audit-Logging]] applies it. Records should use hashes of session handles and token identifiers so that correlation does not create a new secret store.

## 13. Threat Modeling Exercise

A useful exercise is to apply STRIDE to a three-application OIDC SSO lab. For spoofing, ask whether an attacker can forge an ID token or reuse an OP session. For tampering, ask whether discovery or redirect values can be changed. For repudiation, ask whether a user can deny approving a login. For information disclosure, ask whether claims or session cookies leak. For denial of service, ask what happens if the OP or JWKS endpoint is unavailable. For elevation of privilege, ask whether a low-assurance assertion can be used for a sensitive function. Each answer should map to a control described above, and any answer without a control is a finding.

The exercise is valuable because it forces the team to consider the whole chain rather than one component. A common finding is that logout has no control in the model, or that assurance claims are not checked. Both are architecture gaps rather than code bugs. [[22-Protocols-Architectures-Products-and-Disciplines]] explains how to classify such findings.

The exercise should be repeated after every major change: a new relying party, a new assurance policy, a new logout mechanism, or a change in federation partners. SSO systems drift because each application adds its own session behavior. A scheduled review keeps the architecture aligned with the documented model. [[25-Access-Review-and-Certification]] describes the review discipline that can be reused for application registrations.

For a lab report, record each threat, the control that addresses it, and the residual risk that remains. Keep the report short enough that a reviewer can read it in one sitting. A long threat model that nobody reads provides less protection than a short one that is reviewed every quarter. The goal is understanding, not document volume.

## 14. Self-Check Questions and Answers

1. Which component provides the SSO property in an OIDC system? The OpenID Provider session. A token alone makes each application log in separately. [[18-IdP-Session]]
2. Why does every RP validate its own ID token? Because one RP's validation does not protect another. Each RP has a different audience and a different nonce. [[27-ID-Token-Validation-Steps]]
3. What does the nonce protect on a silent login? It binds the new token to the new request, so an older token cannot be replayed even though no new credential was entered. [[25-Nonce-and-Auth-Time]]
4. How do `acr` and `amr` connect policy to the flow? They carry the achieved assurance so the RP can compare it with its requirement. [[17-Authentication-Context]]
5. Why is logout harder than login? Because login is one event but logout must reach several independent local sessions through an untrusted browser. [[23-Logout-Propagation]]
6. What would an attacker gain from stealing the OP session? The ability to seed sessions at every connected RP, which is more than stealing one RP token. [[25-IdP-Compromise]]
7. What must an RP do before creating a local session? Build the authentication request correctly, bind state and nonce, protect the verifier, and fully validate the token. [[38-OIDC-Session-Creation]]
8. Why should discovery be validated? An untrusted document can redirect the RP to attacker endpoints, so the issuer inside it must match the issuer used to build the URL. [[07-Provider-Metadata-and-Discovery]]
9. How does step-up work in SSO? The RP requests a higher assurance level and the OP performs it, then issues a token with stronger claims. [[03-Step-Up-and-Adaptive-Authentication]]
10. What does Zero Trust add to SSO? Re-evaluation during the session, because a valid login is still a static grant. [[35-Zero-Trust-Identity-Principles]]
11. Why is each RP a governance object? It holds an entitlement to identity data and should have an owner, a scope set, and a retirement path. [[27-Entitlement-Management]]
12. What is the single most useful audit field? A hash of the local session handle, which lets investigators correlate sessions without storing a replayable secret. [[36-SSO-Audit-Logging]]

## References

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [OASIS SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/) — OASIS. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
