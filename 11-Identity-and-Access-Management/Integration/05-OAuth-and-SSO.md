---
title: OAuth 2.0 and Single Sign-On
module: Identity and Access Management
category: Integration
difficulty: Advanced
tags:
  - identity-and-access-management
  - integration
  - oauth2
  - sso
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - OpenID Connect Core 1.0
---

# OAuth 2.0 and Single Sign-On

> [!info]+ Key idea
>
> OAuth 2.0 alone does not create single sign-on. It delegates API access with a token. Single sign-on needs a shared authentication session at an identity provider and a way to carry that login to many applications. OAuth can be part of that mechanism, but the session and the authentication event are what make it SSO.

> [!warning]+ Authorized practice
>
> Build a local identity provider and synthetic applications. Never test cross-application session behavior against production systems, and never record real session identifiers or tokens.

## 1. Introduction

Single sign-on (SSO) lets a user authenticate once and then access several applications without re-entering credentials. The essential ingredient is a shared authentication session at a central authority. A user logs in at an identity provider (IdP), and each application trusts the result. [[01-SSO-Fundamentals]] introduces the model.

OAuth 2.0, defined in RFC 6749, is often used inside SSO systems, but it is not itself SSO. It issues a token that lets a client act for a resource owner at a resource server. Nothing in RFC 6749 requires an IdP session, a login event shared across applications, or a local application session. A system that implements OAuth alone can still ask the user to log in separately at every application.

The two ideas meet when an organization uses the same authorization server as a central IdP and reuses its session across many relying parties. The authorization endpoint then becomes the login front door, and the tokens it issues carry the result. To make the login portable, the organization usually adds OpenID Connect so that each application receives an ID token it can validate. [[04-OAuth-and-OIDC]] explains that layer. [[14-OAuth-and-SSO-Distinction]] discusses the distinction in more depth.

This note connects the OAuth material in [[01-OAuth-2.0-Fundamentals]] with the SSO material in [[01-SSO-Fundamentals]]. It explains what OAuth contributes to SSO, what it does not, and which additional controls are required.

## 2. Definitions and Boundaries

An SSO system has a central IdP, multiple service providers or relying parties, a user session at the IdP, and local sessions at each application. [[02-Identity-and-Service-Provider]] defines the roles. The IdP authenticates the user. The service providers consume an assertion or token and create local sessions.

A token in OAuth is a credential for an API. An assertion in SAML is a signed statement about an authentication event. An ID token in OIDC is a signed statement about an authentication event transported as a JWT. Confusing these three artifacts causes design errors. [[03-Assertion-Basics]] covers assertions, and [[03-ID-Token-vs-Access-Token]] covers ID tokens.

Federation is the set of trust relationships that let one organization's IdP authenticate users for another organization's applications. [[02-Identity-Federation]] explains the model. SSO can be local to one organization or federated across organizations.

> [!note]+ A useful test
>
> If ending the central login does not affect any application, the system is not SSO. If an application can still be entered without a token or assertion from the IdP, the system has a bypass.

### 2.1 SSO Compared With Password Synchronization

Password synchronization copies credentials between systems so that the same password works everywhere. It is sometimes mistaken for SSO. It is not. SSO moves authentication evidence; password synchronization copies secrets. The latter expands the blast radius of a breach because a compromise of one store can expose many systems. [[05-SSO-vs-Password-Synchronization]] explains the difference. A related anti-pattern is to use the resource owner password credentials grant to feed a central login, which RFC 9700 prohibits.

### 2.2 What OAuth Brings to SSO

OAuth brings a standardized way to request and issue tokens, a consent mechanism, client registration, and a separation between the client and the resource server. These are useful in an SSO system because applications are clients and the IdP is the authorization server. OAuth also defines redirect handling and authorization codes, which give the login a safe return path.

What OAuth does not bring is the shared session and the identity semantics. Those come from the IdP's own session management and from OIDC or SAML. A precise statement is that OAuth provides the transport for SSO in web systems, while the IdP session provides the state and OIDC provides the identity payload.

### 2.3 Requirement Comparison

| Requirement | OAuth alone | OAuth with OIDC | SAML SSO |
|---|---|---|---|
| Central login page | Possible | Yes | Yes |
| Shared IdP session | Not specified | Yes | Yes |
| Identity assertion to application | No standard | ID token | Assertion |
| API delegation | Yes | Yes | Not its purpose |
| Discovery metadata | RFC 8414 | Discovery 1.0 | Metadata |
| Logout propagation | No | Yes | Single logout |
| Enterprise legacy applications | Limited | Limited | Strong |

The table explains why large enterprises often run both OIDC and SAML. OIDC fits modern web and mobile applications, while SAML remains common in enterprise SaaS and older portals. [[17-SSO-Protocol-Comparison]] compares them fully.

## 3. Background and Evolution

The first widely deployed SSO systems were Kerberos-based. Kerberos gave a user a ticket-granting ticket and then service tickets for individual services. It worked well inside a domain but was awkward across the internet and through browsers. [[15-Kerberos-SSO]] describes it. Web SSO emerged with SAML, which used XML assertions and browser redirects to carry identity across organizational boundaries. SAML 2.0 became the enterprise standard. [[12-SAML-for-SSO]] explains its role.

OAuth 2.0 arrived with a different goal: API delegation for web applications. It was lighter than SAML and fitted the JSON and HTTP style of modern applications. Developers soon used OAuth at the center of login systems, which led to incompatible identity hacks. OIDC was standardized to fix that. Together OAuth 2.0 and OIDC now form the dominant web SSO stack. [[13-OIDC-for-SSO]] covers the integration.

A practical lesson from this evolution is that SSO is an architecture, not a protocol. Organizations can build SSO with SAML, with OIDC, or with Kerberos. They can also combine them behind an identity broker. [[11-Identity-Broker]] explains the broker pattern. The architecture is defined by where the session lives and how trust is established, not by which wire format is used. This distinction is revisited in [[22-Protocols-Architectures-Products-and-Disciplines]].

The cloud shift changed the picture again. Applications moved outside the corporate perimeter, so Kerberos was no longer sufficient for web applications. IdPs became internet-facing services and a prime target. [[25-IdP-Compromise]] explains the consequences. An SSO architecture must therefore protect the IdP with the strongest authentication, strict administrative controls, and careful monitoring.

## 4. Architecture: OAuth Inside an SSO System

The following diagram shows the components of an OAuth-based SSO system.

```mermaid
flowchart LR
  U["User with a browser"] -->|"authenticates once"| IDP["Central IdP and authorization server"]
  IDP -->|"holds shared IdP session"| SESS["IdP session store"]
  APP1["Application one as relying party"] -->|"authorization request"| IDP
  APP2["Application two as relying party"] -->|"authorization request"| IDP
  IDP -->|"code plus ID token"| APP1
  IDP -->|"code plus ID token"| APP2
  APP1 -->|"creates local session"| LS1["Local session one"]
  APP2 -->|"creates local session"| LS2["Local session two"]
  API["Shared API"] -->|"accepts access token"| IDP
```

The diagram shows the central fact of SSO: the IdP session is shared, while each application keeps its own local session. SSO does not mean one session everywhere. It means one login event that seeds many sessions. This is why logout is difficult. [[23-Logout-Propagation]] explains the problem.

### 4.1 The IdP Session as the SSO Anchor

When a user authenticates at the IdP, the IdP creates a session and sets a cookie scoped to the IdP origin. Later requests from applications redirect the browser to the authorization endpoint. If the IdP session is still valid, the endpoint may issue a new authorization code without showing a login page. This is the user-visible experience of SSO. [[18-IdP-Session]] describes the session.

The lifetime of the IdP session determines how long SSO lasts. A long lifetime is convenient but increases the value of a stolen session cookie. A short lifetime improves security but causes frequent prompts. A balanced design uses a moderate lifetime, idle timeout, and step-up for sensitive applications. [[21-Timeout-Policy]] covers the controls.

### 4.2 Audience Boundary per Application

Each application receives its own token with its own audience. An access token issued for application one must not be accepted by application two. Audience checking is what enforces this boundary. [[23-Token-Audience-and-Issuer]] and [[34-Token-Expiration-and-Audience]] explain the validation. In OAuth terms, each application is a client with its own registration and redirect URIs. [[12-Client-Registration]] covers registration.

A common error is to register one shared client for all applications. That removes the audience boundary and makes a token from one application usable at another. It also prevents per-application scope control. Each application should have its own client identifier and its own allowed redirect URIs.

```mermaid
sequenceDiagram
  participant U as User
  participant A1 as Application one
  participant IDP as Central IdP
  participant A2 as Application two
  U->>A1: "Request page"
  A1->>IDP: "Authorization request"
  IDP->>U: "Login prompt"
  U->>IDP: "Credentials and second factor"
  IDP-->>A1: "Code for application one"
  A1->>IDP: "Redeem code"
  A1-->>U: "Page with local session"
  U->>A2: "Request page"
  A2->>IDP: "Authorization request"
  IDP->>IDP: "Reuse existing IdP session"
  IDP-->>A2: "Code for application two"
  A2-->>U: "Page with local session"
  Note over IDP,A2: "No new credentials were entered"
```

The sequence shows the second application receiving a code without a new login. The user experiences SSO. From the protocol perspective, two independent OAuth flows occurred, both backed by the same IdP session.

## 5. Security Analysis

### 5.1 Assets

The assets are the IdP session cookie, the client registrations, the redirect URI list, the access and ID tokens, and the local session stores at each application. A stolen IdP session cookie is the most damaging because it can seed sessions at every application. A broad client registration can be used to capture codes. A local session that is not invalidated after logout leaves access alive.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| IdP session theft | Shared session cookie | Secure cookie flags, short lifetime, binding |
| Malicious client registration | Authorization codes | Owner approval and exact redirect matching |
| Cross-application token reuse | Access token | Audience and client binding |
| Logout failure | Local sessions | Front-channel or back-channel logout |
| IdP compromise | All applications | Strong admin controls and monitoring |
| Consent phishing | User approval | Verified publishers and clear consent text |

[[25-IdP-Compromise]], [[27-Redirect-Misconfiguration]], and [[29-Logout-Failures]] explain these scenarios. [[26-Federation-Trust-Abuse]] covers trust relationships.

### 5.3 STRIDE View

Spoofing appears when an attacker uses a stolen IdP session to impersonate a user at multiple applications. Tampering targets redirect URIs and discovery data. Repudiation requires logs that join IdP authentication events with each application's session creation. Information disclosure targets tokens and session cookies. Denial of service targets the IdP, which can block every application at once. Elevation of privilege appears when a token for a low-privilege application is accepted by a high-privilege application.

### 5.4 Residual Risk and Trust Boundaries

OAuth-based SSO concentrates risk at the IdP. That is both a strength and a weakness. A single strong control protects everything, but a single failure exposes everything. Residual risk includes browser compromise, local session theft, and logout gaps. Defense in depth uses short lifetimes, step-up for sensitive actions, and continuous evaluation. [[36-Continuous-and-Context-Aware-Access]] explains the model.

```mermaid
flowchart LR
  IDP["Central IdP is a high value target"] -->|"session and tokens"| APPS["Applications"]
  BROWSER["User browser is untrusted"] -->|"carries codes and cookies"| IDP
  BROWSER -->|"carries codes"| APPS
  APPS -->|"local sessions"| STORE["Application session stores"]
  LOG["Audit system"] -->|"correlates events"| IDP
```

The diagram shows that the browser is in the middle of every flow but is not trusted. Applications trust the IdP, not the browser. Correlation in the audit system is what makes incidents reconstructable. [[36-SSO-Audit-Logging]] covers the logging.

## 6. Practical Implementation

### 6.1 Purpose

The example models client registration for a two-application SSO lab. It shows how to give each application its own identifier, redirect URI, and audience, using synthetic values from the environment.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later with no external packages. All values are synthetic and come from environment variables. The script writes a local JSON file in the lab directory.

### 6.3 Code

```python
import json
import os
from pathlib import Path

OUTPUT = Path(os.environ["LAB_CLIENT_REGISTRY_PATH"])

def build_client(client_id: str, redirect_uri: str, audience: str, scopes: list[str]) -> dict:
    return {
        "client_id": client_id,
        "redirect_uri": redirect_uri,
        "audience": audience,
        "allowed_scopes": scopes,
        "token_endpoint_auth_method": "none",
    }

clients = [
    build_client(
        os.environ["LAB_APP1_CLIENT_ID"],
        os.environ["LAB_APP1_REDIRECT_URI"],
        os.environ["LAB_APP1_AUDIENCE"],
        ["openid", "profile"],
    ),
    build_client(
        os.environ["LAB_APP2_CLIENT_ID"],
        os.environ["LAB_APP2_REDIRECT_URI"],
        os.environ["LAB_APP2_AUDIENCE"],
        ["openid", "email"],
    ),
]

OUTPUT.write_text(json.dumps({"clients": clients}, indent=2), encoding="utf-8")
print({"registered_clients": len(clients)})
```

### 6.4 Explanation

Each client has a distinct identifier, redirect URI, and audience. The `token_endpoint_auth_method` of `none` marks a public client, which must use PKCE under RFC 9700. Scopes are limited to what each application needs. The registry is written to a local file for the lab IdP to consume. Exact redirect URI strings matter: RFC 9700 requires exact matching, and wildcards create a code-interception risk. [[42-Secure-Redirect-URI-Validation]] explains the rule.

### 6.5 Execution and Expected Output

Set the environment variables to synthetic local values and run the script. Expected output is `{"registered_clients": 2}`. The generated file contains two client records with no secrets. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The script fails if the output path variable is missing. Security depends on the lab IdP enforcing the registry exactly. Limitations are that no secret handling is shown and no approval workflow exists. A small test should assert that the two audiences differ and that neither redirect URI contains a wildcard.

### 6.7 Checking Session Separation

A second script can model local session creation. Each application creates a fresh identifier after receiving a code. A test should assert that the two identifiers differ and that neither equals the IdP session identifier. This captures the SSO principle that one login seeds many sessions but does not merge them. [[19-Application-Session]] explains the model.

## 7. Advanced Topics

### 7.1 Step-Up Across Applications

A user may log in at the IdP at a low assurance level and then open an application that requires a stronger level. The application sends an authentication request with an assurance requirement, and the IdP performs step-up. [[30-Step-Up-Implementation]] covers the mechanics. [[03-Step-Up-and-Adaptive-Authentication]] explains the policy. This is where IAM, authentication, and SSO meet.

### 7.2 Single Logout

Single logout attempts to end all sessions created from one login. SAML defines a single logout profile, and OIDC defines front-channel and back-channel logout. Both are imperfect because browser state is distributed. [[26-Single-Logout-Profile]] and [[20-Front-Channel-and-Back-Channel-Logout]] explain them. An OAuth-only SSO system has no logout specification, so logout must be designed explicitly.

### 7.3 Identity Brokering

Large organizations connect many IdPs and service providers through a broker. The broker translates between protocols and maintains a normalized identity. [[11-Identity-Broker]] explains the pattern. A broker can let a SAML-only application consume an OIDC login, which is a common migration path. The trust relationships must still be reviewed. [[11-Trust-Relationships]] covers that governance.

### 7.4 Failure Modes and Audit

SSO failures include IdP session expiry, redirect mismatch, audience mismatch, and logout gaps. Each should be logged. Audit records should include the IdP session identifier, the client identifier, the scopes granted, and the resulting local session identifier, but never the token values. [[36-SSO-Audit-Logging]] covers correlation. Without it, an investigator cannot tell which application sessions came from a compromised IdP session.

### 7.5 Scale Considerations

An IdP that serves many applications becomes a critical dependency. Session stores must be shared across nodes, and logout messages must reach every application. Token endpoint load grows with the number of applications. Caching discovery and keys reduces load but requires rotation handling. [[26-Key-Rotation]] explains rotation. Capacity planning should use peak login periods, such as the start of a workday.

### 7.6 Governance of Applications

Every application registered in the SSO system is an entitlement holder. It should have an owner, a documented purpose, a reviewed scope set, and a retirement path. [[27-Entitlement-Management]] explains the governance model. Orphaned clients are as dangerous as orphaned users because they may hold broad redirect permissions. [[22-Reconciliation-and-Orphaned-Accounts]] covers reconciliation.

### 7.7 OAuth, OIDC, and SAML Together

Many enterprises run all three. OAuth delegates API access, OIDC handles modern web login, and SAML serves legacy enterprise applications. The IdP is common to all. This is an architecture decision, not a protocol decision, and it is covered in [[22-Protocols-Architectures-Products-and-Disciplines]]. The governance rule is that every protocol path must enforce the same authentication strength and produce auditable evidence.

## 8. How OAuth and SSO Depend on Each Other

OAuth contributes a token transport and a client model to SSO. SSO contributes a shared authentication session that makes the token meaningful as a login result. Neither is sufficient alone for a modern web SSO system: OAuth without an IdP session asks the user to log in repeatedly, and an IdP session without a standardized token cannot safely tell applications who logged in.

The dependency is asymmetric. SSO can be built without OAuth, using Kerberos or SAML. OAuth can be used without SSO, for pure API delegation. When they are combined, the IdP session is the anchor, OAuth carries the code and token, and OIDC supplies the identity assertion. [[06-OIDC-and-SSO]] explains that final piece.

> [!important]+ Design rule
>
> Give each application its own client registration and audience. Treat the IdP session as the SSO anchor, and create a fresh local session at each application after validation.

## 9. Common Mistakes and Misconceptions

- Claiming that OAuth alone provides SSO. It does not define a shared login session.
- Registering one shared client for all applications, which removes the audience boundary.
- Treating the IdP session and application sessions as one session.
- Ignoring logout propagation.
- Using the password grant to simulate a central login, which RFC 9700 prohibits.
- Allowing wildcard redirect URIs for convenience.

## 10. Summary

SSO needs a shared IdP session and a trusted identity assertion. OAuth supplies the token transport and client model, but not the session or the identity semantics. OIDC or SAML supplies the assertion. Each application keeps a local session and validates every token. The IdP is the high-value target, and audit correlation is what makes the architecture defensible.

## 11. Worked Scenario and Operational Review

### 11.1 A Synthetic Morning

Consider a synthetic employee who starts a workday. She opens the expense application and is redirected to the IdP. She enters a username, a password, and a one-time code. The IdP creates a session with an assurance level of AAL2. The expense application receives a code, redeems it, validates the ID token, and creates a local session scoped to the `expenses.read` and `expenses.write` scopes. Later she opens the document portal. The browser is redirected to the same IdP. The IdP session is still valid, so no login prompt appears. The portal receives its own code, its own ID token with its own audience, and creates its own local session. She has authenticated once and reached two applications.

Now consider an attacker who steals only the portal's access token. The token audience is the portal, so the expense API rejects it. This is the value of per-application registration. If both applications had shared a single client identifier, the token might have been accepted at the expense API, and the attacker would have gained a second application from one theft.

### 11.2 What the Logs Must Show

An investigator reconstructing this morning needs four correlated records. The IdP must record the original authentication with its assurance level. Each application must record the code redemption and the ID token validation with the client identifier and audience. Each application must record local session creation with a fresh session identifier. The logout service must record which sessions were ended. Without these records, the question "which application sessions came from this login" cannot be answered. [[29-Identity-Audit-Trails]] explains the general audit model, and [[36-SSO-Audit-Logging]] applies it to SSO.

Log records must never include token values or session identifiers in a form that can be replayed. A hash of a session identifier is sufficient for correlation. This is a small detail that prevents the log store from becoming a credential store.

### 11.3 Migration Path

Organizations rarely replace an SSO system in one step. A common path is to introduce an identity broker that speaks SAML to legacy applications and OIDC to modern ones. The broker becomes the central IdP from the perspective of the applications, while it federates with the organization's authoritative IdP. [[11-Identity-Broker]] explains the pattern. During migration, both paths must enforce the same authentication strength; otherwise an attacker chooses the weaker path. This is a governance decision that belongs to IAM, not to the protocol implementation team.

A second migration concern is logout. During a transition, some applications may support single logout and others may not. The organization should document which applications leave sessions alive after logout and should shorten those applications' local session lifetimes to compensate. [[29-Logout-Failures]] explains the failure modes.

### 11.4 Review Questions

1. Why does OAuth alone not create single sign-on?
2. Which component is the SSO anchor, and what happens when its session is stolen?
3. Why must each application have its own client identifier and audience?
4. What records are needed to reconstruct a login that seeded three application sessions?
5. How does step-up change the relationship between the IdP session and a sensitive action?
6. Why is logout harder in SSO than in a single application?

### 11.5 Risk Concentration

Every SSO design concentrates risk. The IdP is a single authority, so compromising it gives an attacker access to every connected application. This is unavoidable in SSO; the benefit of one strong login comes with the cost of one critical dependency. The mitigation is not to abandon SSO but to treat the IdP as a tier-one asset. That means phishing-resistant authentication for administrators, strict separation of administrative roles, offline break-glass accounts with monitored use, and frequent review of IdP configuration changes. [[44-Domain-Administrator-Security]] and [[45-Tiered-Administration]] discuss tiering in the Active Directory context, and the same principle applies to an IdP.

Risk concentration also appears in the client registry. A client with a wildcard redirect URI or a broad scope is a latent vulnerability. Reviews should ask not only whether a client is active but whether its configuration is still the minimum needed. [[42-Service-Account-Audit]] describes a similar review for service accounts, and the method transfers well to client registrations.

### 11.6 Relationship to Zero Trust

SSO and Zero Trust are compatible but not identical. SSO provides a login event and an IdP session. Zero Trust requires that every access decision be evaluated with current context, not merely accepted because a session exists. An SSO system that issues a long-lived session and never re-evaluates is not Zero Trust. [[35-Zero-Trust-Identity-Principles]] explains the principles. The practical bridge is step-up and continuous evaluation: the SSO login establishes an initial assurance level, and subsequent access decisions refresh it when risk changes. This keeps the usability benefit of SSO while reducing the risk of a stale session. The architecture note [[15-PAM-and-Zero-Trust]] shows the same pattern for privileged access: authenticate strongly, then keep evaluating rather than trusting a past login forever.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OASIS SAML 2.0](https://docs.oasis-open.org/security/saml/v2.0/) — OASIS. Accessed 2026-11-27.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [CISA: Secure by Design Identity](https://www.cisa.gov/securebydesign) — CISA. Accessed 2026-11-27.
