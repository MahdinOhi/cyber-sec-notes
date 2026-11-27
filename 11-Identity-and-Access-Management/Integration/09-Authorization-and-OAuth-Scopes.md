---
title: Authorization and OAuth 2.0 Scopes
module: Identity and Access Management
category: Integration
difficulty: Advanced
tags:
  - identity-and-access-management
  - integration
  - authorization
  - oauth2
  - scopes
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6749
  - RFC 9700
  - OWASP Authorization Cheat Sheet
---

# Authorization and OAuth 2.0 Scopes

> [!info]+ Key idea
>
> An OAuth scope is a labeled permission bundled into a token. It is a coarse authorization hint, not a complete authorization model. The resource server must still check the scope on every request and combine it with its own rules before granting access.

> [!warning]+ Authorized practice
>
> Use a local authorization server and synthetic scopes. Never treat a scope string as proof of user identity, and never log raw tokens when testing scope enforcement.

## 1. Introduction

OAuth 2.0 scopes appear in almost every modern API integration. A client asks for `files.read` or `profile`, the authorization server grants a subset, and the resulting access token carries the granted value. It is tempting to conclude that authorization is solved: the token says what the bearer may do. That conclusion is incomplete.

A scope is a string agreed between a client, an authorization server, and a resource server. It has no standard semantics beyond "a permission label". RFC 6749 defines scopes as a way to limit the access of an access token, but it does not define how a resource server must enforce them. [[04-Authorization-Code-and-Scope]] introduces scopes, and [[12-Scope-Enforcement]] explains enforcement.

Authorization is the broader discipline that decides whether a subject may perform an action on an object. Scopes contribute one input to that decision. A resource server that accepts a request solely because the token contains a scope has skipped authorization. It has performed a string check. [[01-Authentication-vs-Authorization]] explains the boundary between identity and access decisions, and [[08-Authorization-and-RBAC-ABAC]] explains the models that can use scope as an input.

This note connects authorization engineering to OAuth scopes. It explains what scopes can and cannot express, how they are requested and granted, how they must be validated, and how they map to role-based and attribute-based decisions.

## 2. Definitions and Boundaries

A scope is a case-sensitive string that represents a permission or a set of permissions. The authorization server may grant less than requested. The granted scopes are attached to the token. [[03-Access-Token-and-Refresh-Token]] describes the token artifacts.

The resource server is the component that enforces scopes. [[10-Resource-Server-Validation]] covers validation. The client requests scopes in the authorization request. [[05-Consent-and-Client-Registration]] explains registration and consent.

A permission in an authorization model is an approval to perform an action on an object. [[03-Privilege-and-Entitlement]] defines privilege and entitlement. A scope is a transportable label for a permission; it is not the decision itself. [[02-Subject-Object-Action-and-Permission]] defines the decision components.

> [!note]+ Scope versus permission
>
> A scope says "this token was granted the label files.read". A permission decision says "this subject may read this specific file". The first is a claim carried by a token; the second is a decision made at the resource. Conflating them produces broken access control.

### 2.1 Scope Compared With Authorization Models

| Aspect | OAuth scope | RBAC | ABAC |
|---|---|---|---|
| Nature | Token label | Role membership | Rule evaluation |
| Granularity | Coarse to medium | Medium | Fine |
| Dynamic context | No | Weak | Strong |
| Where evaluated | Client request and resource | Policy layer | Policy layer |
| Revocation | Token expiry or revocation | Role change | Attribute change |
| Standard semantics | None beyond label | NIST model | XACML model |

A scope can be mapped to a role, to a permission, or to one attribute in an ABAC rule. [[12-Role-Based-Access-Control]] and [[13-Attribute-Based-Access-Control]] explain the models. The mapping is an application design choice, not something OAuth specifies. [[16-Access-Control-Model-Comparison]] compares models.

### 2.2 What Scopes Cannot Express

Scopes cannot identify the user. They cannot express object-level ownership, because a token issued before a resource exists cannot name that resource. They cannot express time or device conditions unless the authorization server includes such information in another claim. They cannot be revoked individually without reissuing the token. Most importantly, they cannot replace an authorization decision at the resource.

A scope such as `files.read` usually means "may call the read API", not "may read every file". The resource server must still check which files the subject owns or is entitled to. Failure to do this produces insecure direct object references and broken object level authorization. [[18-IDOR-and-BOLA]] explains the vulnerability.

## 3. Background and Evolution

Early OAuth deployments used very broad scopes, often a single value that granted everything the application could do. This made tokens equivalent to full credentials. The industry learned to split scopes into narrower labels so that a token for one function could not be used for another. Consent screens became more meaningful because users could see what was being requested. [[13-Consent-Management]] covers the user side.

RFC 6749 defines the `scope` parameter and states that the authorization server may issue a token with a different scope than requested. It also requires the server to inform the client of the final scope. RFC 9700, the OAuth Security Best Current Practice published in January 2025, reinforces the need for exact redirect matching, PKCE, and careful token handling. It does not redefine scopes, but its requirements affect how tokens carrying scopes are issued and protected.

Resource indicators, defined in RFC 8707, changed how scopes are scoped to a resource. Without a resource indicator, a token could be accepted by any resource server sharing the authorization server. A resource indicator binds the token to a specific resource, which makes audience and scope checks precise. [[23-Token-Audience-and-Issuer]] covers the validation.

Scope design has also been influenced by the principle of least privilege. A client should request the narrowest scope that allows its function, and a user should be able to see and revoke grants. [[26-Separation-of-Duties-and-Least-Privilege]] explains the governance goal. Broad scopes are a common finding in client reviews.

## 4. Architecture: Scope From Request to Enforcement

The following diagram shows the path a scope takes.

```mermaid
flowchart LR
  C["Client requests scopes"] --> AS["Authorization server"]
  AS -->|"consent and policy"| G["Grant decision"]
  G -->|"granted scopes"| T["Access token"]
  T -->|"bearer token"| RS["Resource server"]
  RS -->|"checks audience and expiry"| V["Token validation"]
  V -->|"checks required scope"| S["Scope enforcement"]
  S -->|"combined with object rules"| P["Authorization decision"]
  P -->|"allow or deny"| R["Resource response"]
  P -->|"decision event"| LOG["Audit system"]
```

The diagram shows that scope enforcement is one step inside a larger decision. Token validation and object-level rules surround it. A resource server that stops after the scope check has not completed authorization.

### 4.1 Requesting and Granting Scopes

The client includes a `scope` parameter in the authorization request. The authorization server may reduce it based on policy, client registration, or user consent. The token response includes the granted scope when it differs from the request. [[07-Authorization-Endpoint]] and [[08-Token-Endpoint]] describe the endpoints.

A client that requests more scopes than it needs increases the impact of token theft. A client that requests too few will fail at runtime. Scope design therefore requires an inventory of operations. [[04-Authorization-Code-and-Scope]] covers the request structure. [[12-Scope-Enforcement]] covers the server side.

### 4.2 Enforcing Scopes at the Resource Server

The resource server must validate the token before reading its scopes. Validation includes signature or introspection, issuer, audience, expiry, and any required claims. [[39-Access-Token-Validation]] gives the steps. Only then does it check that the token carries the scope required for the endpoint. [[41-Scope-Checking]] shows an implementation.

Scope names must be compared exactly. A prefix check or a substring check creates a bypass, because `files.read` might match `files.readwrite` under a loose comparison. Exact string comparison is a small detail with a large security effect.

```mermaid
sequenceDiagram
  participant C as Client
  participant RS as Resource server
  participant AS as Authorization server
  C->>RS: "Request with bearer token"
  RS->>AS: "Introspect token or verify signature"
  AS-->>RS: "Token metadata with scopes"
  RS->>RS: "Check audience, expiry, required scope"
  RS->>RS: "Check object ownership"
  RS-->>C: "Resource or deny"
  Note over RS,AS: "Scope check precedes object check"
```

The sequence shows that both checks are required. A token with the right scope but no ownership is denied. A token with ownership but no scope is also denied.

## 5. Security Analysis

### 5.1 Assets

The assets are the scope definitions, the client registrations that list allowed scopes, the granted scopes in tokens, and the enforcement logic at the resource server. An attacker who registers a client with broad scopes can obtain powerful tokens. An attacker who changes a scope definition can confuse enforcement. An attacker who bypasses the scope check gains functions beyond the grant.

### 5.2 Threats and Mitigations

| Threat | Target | Mitigation |
|---|---|---|
| Over-scoped client | Token grant | Review allowed scopes at registration |
| Scope check bypass | Resource endpoint | Central scope middleware |
| Loose string matching | Scope enforcement | Exact comparison |
| Token theft | Bearer token | Short lifetime and sender constraining |
| Audience confusion | Resource server | Check resource indicator and audience |
| Consent fatigue | User approval | Clear and minimal scope descriptions |

[[28-CSRF-and-Open-Redirectors]] and [[26-Authorization-Code-Injection]] cover attacks on the authorization exchange that can lead to tokens being issued with unintended scopes. [[29-Sender-Constrained-Tokens-DPoP-mTLS]] covers token theft mitigation.

### 5.3 STRIDE View

Spoofing appears when a client impersonates another to obtain broader scopes. Tampering targets the token or the scope definition. Repudiation requires logs that record the token identifier, the required scope, and the decision. Information disclosure appears when a token with broad scope is logged or leaked. Denial of service targets introspection endpoints. Elevation of privilege is the primary risk, both functional and object-level. [[20-Horizontal-and-Vertical-Escalation]] explains the directions.

### 5.4 Residual Risk and Trust Boundaries

A scope is a claim in a token. It is only as trustworthy as the token validation and the authorization server that issued it. A compromised authorization server can issue tokens with any scope. [[25-IdP-Compromise]] covers the scenario. A resource server that accepts a token from an unexpected issuer has no trustworthy scope information at all.

```mermaid
flowchart LR
  AS["Authorization server issues scoped token"] -->|"token"| C["Client is untrusted"]
  C -->|"token"| RS["Resource server validation boundary"]
  RS -->|"validated scopes"| ENF["Scope enforcement"]
  ENF -->|"with object rules"| DEC["Authorization decision"]
  OBJ["Object store"] -->|"ownership data"| DEC
  RS -->|"decision event"| LOG["Audit store"]
```

The client is only a courier. The resource server validates before it enforces, and object data comes from an authoritative store.

## 6. Practical Implementation

### 6.1 Purpose

The example enforces a required scope with exact matching and then applies an ownership rule. It uses only the standard library and synthetic data.

### 6.2 Prerequisites and Dependencies

Use Python 3.11 or later. No external packages are required. All values are synthetic.

### 6.3 Code

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class TokenContext:
    subject: str
    audience: str
    scopes: frozenset[str]
    expiry: int

@dataclass(frozen=True)
class Resource:
    resource_id: str
    owner_subject: str

def authorize_read(ctx: TokenContext, resource: Resource, now: int) -> str:
    if now >= ctx.expiry:
        return "deny"
    if ctx.audience != "synthetic-resource-server":
        return "deny"
    if "files.read" not in ctx.scopes:
        return "deny"
    if resource.owner_subject != ctx.subject:
        return "deny"
    return "permit"

token = TokenContext(
    subject="synthetic-alice",
    audience="synthetic-resource-server",
    scopes=frozenset({"files.read"}),
    expiry=1800000000,
)
item = Resource("synthetic-file-01", "synthetic-alice")
print({"decision": authorize_read(token, item, 1799999000)})
```

### 6.4 Explanation

The function checks expiry and audience before looking at scopes, which is the correct validation order. The scope check uses exact membership in a set, not string matching. The final check enforces object ownership, which a scope alone cannot express. [[41-Scope-Checking]] covers scope checking in a web framework, and [[26-Resource-Ownership-Checks]] covers ownership.

### 6.5 Execution and Expected Output

Run the script. Expected output is `{"decision": "permit"}` because the token has the required scope and the subject owns the resource. Changing the owner produces `deny`. Output is illustrative and not a captured run. Validation state is `NOT_TESTED`.

### 6.6 Error Handling, Security, Limitations, and Testing

The function returns a single deny result for all failures, which avoids leaking which check failed. Limitations are that no signature verification is shown and that the resource owner is supplied by the caller. A small test should assert that an expired token, a wrong audience, a missing scope, and a non-owner are all denied.

### 6.7 Scope Mapping to RBAC

A second example can map a scope to a role permission. A token with `reports.approve` is treated as evidence that the client may invoke the approval function, but the user's role is still checked in the application. [[08-Authorization-and-RBAC-ABAC]] explains how scopes become one input to an authorization model. A test should assert that a scope without the role is denied.

## 7. Advanced Topics

### 7.1 Scope Design

Good scope names are stable, meaningful, and narrow. A common pattern is resource and action, such as `files.read` and `files.write`. Avoid encoding user identity or specific object identifiers in scopes, because tokens are issued before the object is known. Avoid overly broad labels such as `admin`, because they concentrate power in one string. [[12-Scope-Enforcement]] discusses enforcement-friendly design.

### 7.2 Downscoping and Token Exchange

A client may hold a token with broad scopes and need a narrower one for a specific call. Token exchange, specified in RFC 8693, allows a token to be exchanged for another with different properties. [[37-Token-Exchange]] covers the flow. Downscoping reduces the impact of a leaked token. The authorization server must enforce the reduction; a client cannot simply edit the scope claim.

### 7.3 Scope and Consent

The consent screen is where a user sees what a client requests. Clear scope descriptions matter because users approve based on them. Vague descriptions produce consent fatigue, where users approve everything. [[13-Consent-Management]] explains management. A scope that cannot be explained to a user in one sentence is probably too broad.

### 7.4 Failure Modes and Audit

Failures include missing scopes, wrong audiences, expired tokens, and inconsistent scope definitions across services. Audit should record the token identifier, audience, required scope, decision, and a hash of the subject, but never the raw token. [[31-Authorization-Audit-Logging]] covers the model. [[41-Scope-Checking]] covers implementation details.

### 7.5 Scale Considerations

At scale, scope checks should be centralized in middleware so that every endpoint is covered. [[25-Permission-Middleware]] explains middleware patterns. Token introspection at every request can be expensive, so local validation with cached keys is preferred when tokens are JWTs. [[33-Token-Introspection]] compares approaches. A scope registry should be versioned so that changes are reviewable.

### 7.6 Governance of Scopes

Scopes are entitlements and need owners and reviews. A scope that no client uses should be removed. A scope granted to a client that no longer exists is an orphaned entitlement. [[27-Entitlement-Management]] explains the governance model. [[22-Reconciliation-and-Orphaned-Accounts]] describes reconciliation. Client registration reviews should include the allowed scope list. [[05-Consent-and-Client-Registration]] covers registration.

### 7.7 Relationship to Zero Trust

Zero Trust requires decisions based on current context, not only on a static token. A scope is static for the life of the token. Continuous evaluation can add device posture and risk signals to the decision. [[36-Continuous-and-Context-Aware-Access]] explains the model. [[15-PAM-and-Zero-Trust]] applies it to privileged access. Scopes remain useful as a coarse baseline, but they are not the whole decision.

## 8. How Authorization and Scopes Depend on Each Other

Authorization is the decision; a scope is one labeled input to that decision. A token carries the label from the authorization server to the resource server. The resource server validates the token and then makes the decision using scope plus its own rules. Without authorization logic, a scope is just a string that grants a function to anyone holding the token. Without a scope, a resource server has no portable statement of what the client was granted.

The two are often confused because both use the word "permission". A scope is a permission label in a token. An authorization permission is an approval in a model, evaluated against a subject, object, and action. [[09-Authorization-and-OAuth-Scopes]] returns to the pair from the integration side.

> [!important]+ Design rule
>
> Validate the token first, check the scope with exact matching, then apply object and context rules. Never treat a scope as proof of identity or as the complete authorization decision.

## 9. Common Mistakes and Misconceptions

- Treating a scope as user identity.
- Using a substring or prefix match for scope names.
- Skipping object ownership checks because the scope is present.
- Registering clients with broad scopes for convenience.
- Assuming the authorization server's granted scope is enforced automatically.
- Logging raw tokens during debugging.

## 10. Summary

OAuth scopes are coarse permission labels carried in a token. They help limit token power but do not replace authorization. The resource server validates the token, enforces the scope exactly, and then applies object-level and contextual rules. Scopes map to roles or attributes as one input to a decision. Governance keeps scope definitions and client grants reviewed.

## 11. Worked Scenario and Operational Review

### 11.1 Synthetic API Scenario

A synthetic client requests `files.read` and `files.write`. The authorization server grants only `files.read` based on client registration. The token carries that scope. The client calls a write endpoint; the resource server validates the token, checks the audience, finds that `files.write` is required, and denies the request. The client then calls a read endpoint for a file owned by another user; the scope is present but the ownership rule denies the request. Both denials are logged with the same token identifier but different reasons, which helps an investigator understand the attempts.

### 11.2 Review Questions

1. What does a scope express, and what does it not express?
2. Why must scope comparison be exact?
3. What checks precede scope enforcement?
4. How can a scope be mapped to an RBAC permission?
5. Why does object ownership require a separate check?
6. What should a scope audit record contain?

### 11.3 Risk and Governance

The main risk is over-scoped tokens and missing enforcement. [[17-Broken-Access-Control]] explains the vulnerability class. Governance requires an owner for each scope and a review of client grants. [[25-Access-Review-and-Certification]] covers certification. [[26-Separation-of-Duties-and-Least-Privilege]] connects scopes to least privilege.

### 11.4 Detailed Enforcement Order

A robust resource server follows five steps: verify the token cryptographically or through introspection, check issuer and audience, check expiry, check the required scope with exact comparison, and apply object and context rules. [[39-Access-Token-Validation]] covers the first steps. [[41-Scope-Checking]] covers the scope step. [[26-Resource-Ownership-Checks]] covers object rules. A failure at any step produces a generic deny and a detailed internal log entry.

### 11.5 Relationship to Other Models

Scopes are often mistaken for a complete authorization model. They are not. An RBAC system can use a scope as a proxy for a role, and an ABAC system can treat it as one attribute. [[08-Authorization-and-RBAC-ABAC]] explains the models. [[22-Protocols-Architectures-Products-and-Disciplines]] explains why a token label is not the same as an architecture or a discipline. The practical conclusion is to keep the decision logic in one place and let the scope be one input.

## 12. Detailed Theory of Scope Enforcement

### 12.1 Scope as a Capability Label

A scope can be understood as a coarse capability: a label that says the bearer was granted a class of operations. Unlike a true capability system, the label does not identify a specific object and is not unforgeable by itself. It becomes meaningful only when the token carrying it is validated. [[15-Capability-Based-Security]] explains the capability model for contrast. A scope is weaker than a capability because it is a string in a token that can be replayed, but stronger than no label because it bounds the surface available to a stolen token.

This framing leads to two design rules. First, minimize the scopes granted to a client, because each scope expands the surface of a leaked token. Second, validate the token before reading the scope, because an unvalidated label is just attacker-controlled text. [[29-Sender-Constrained-Tokens-DPoP-mTLS]] describes a way to reduce replay even when a token is stolen.

### 12.2 Scope Granularity Tradeoffs

Fine-grained scopes reduce the impact of a stolen token but increase the complexity of client registration and consent. A system with one scope per operation may have hundreds of scopes, which users cannot meaningfully review. A system with one scope per application concentrates power. A practical middle ground groups operations into resource-and-action pairs, such as `files.read`, `files.write`, and `reports.approve`. [[13-Consent-Management]] discusses how users perceive scope lists. A scope description should be understandable in one sentence.

Another granularity decision concerns object identifiers. Some systems issue scopes such as `file:123:read`. This binds the token to a specific object, which is powerful, but it requires a token per object and breaks when objects are created dynamically. The usual answer is to keep object checks in the resource server and let the scope describe only the class of operation. [[18-IDOR-and-BOLA]] explains what happens when object checks are omitted.

### 12.3 Token Types and Scope Lifetimes

Access tokens are usually short-lived, which limits the window in which a scope can be abused. Refresh tokens are longer-lived and do not normally carry scopes for direct use at a resource. [[03-Access-Token-and-Refresh-Token]] explains the distinction. When a refresh token is used, the authorization server may issue a new access token with a reduced scope. This is a useful way to implement downscoping. [[24-Refresh-Token-Rotation]] covers rotation.

Opaque tokens require introspection at the resource server, which gives the authorization server a chance to revoke a token and have the change take effect immediately. Self-contained JWT tokens are validated locally, which is faster but means revocation must be handled another way. [[35-JWT-vs-Opaque-Tradeoffs]] compares the options. The choice affects how quickly a scope grant can be withdrawn.

### 12.4 Consent and Grant Records

The grant recorded at the authorization server is the authoritative list of scopes for a client and user. A resource server that relies only on the token does not know whether the grant was later revoked. A system with high revocation requirements should either use introspection or keep grant state accessible to resource servers. [[25-Token-Revocation]] covers revocation. [[13-Consent-Management]] covers grant management.

Users should be able to review and revoke grants. A consent screen that cannot be revisited leaves users with no way to undo an approval. [[13-Consent-Management]] explains the management side. Revocation should propagate to tokens in a predictable time, which is another reason short token lifetimes help.

### 12.5 Common Failure Analysis

A frequent failure is a scope check implemented at the gateway but not in the application, leaving an internal route open. Another is a scope check that uses string containment rather than exact membership. A third is a token from one resource server accepted by another because the audience was not checked. Each failure is detectable with negative tests: request an endpoint with a token that lacks the required scope, with a token for a different audience, and with a token for another resource. [[30-Authorization-Testing]] describes testing methods.

A less obvious failure is a scope definition that changes meaning over time. If `files.read` once meant only metadata and later includes content, a token issued under the old definition gains new power. Version scope definitions and review changes. [[27-Entitlement-Management]] covers entitlement governance.

### 12.6 Mapping to Enterprise Authorization

Enterprise systems often need to combine a token scope with directory-backed entitlements. A token may say the client may call the report API, while the directory says the user belongs to a group that may view a particular report. [[11-AD-and-LDAP]] explains directory access, and [[13-AD-and-RBAC]] explains mapping directory groups to roles. The resource server performs both checks. [[08-Authorization-and-RBAC-ABAC]] explains how the two inputs combine in an authorization model.

This combination is where OAuth meets IAM governance. The token carries a client-level grant; the directory carries a user-level entitlement. Neither alone is sufficient. A client with a broad scope cannot read data the user is not entitled to, and a user with entitlements cannot use a client that was not granted the function. [[12-AD-and-PAM]] extends the pattern to privileged access.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 8693: OAuth 2.0 Token Exchange](https://www.rfc-editor.org/rfc/rfc8693) — IETF. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. Accessed 2026-11-27.
