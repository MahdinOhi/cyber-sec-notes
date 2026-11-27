---
title: OIDC Architecture Diagram
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - architecture
  - diagrams
  - trust-boundaries
  - components
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OpenID Connect Discovery 1.0
---

# OIDC Architecture Diagram

> [!info]+ Key idea
>
> OpenID Connect is a set of components separated by trust boundaries. The browser carries redirect messages. The client and provider exchange tokens on the back channel. Public keys flow from the provider to the client through discovery and JWKS.

## Why an architecture view helps

Individual notes explain individual messages. An architecture view shows how the pieces fit. It reveals where data crosses a boundary. It reveals which component holds which secret. It reveals what fails when one component is unavailable.

This note builds a layered picture. It starts with components. It then shows the full authentication flow, the trust boundaries, the key lifecycle, and a deployment view. Each diagram is followed by an explanation.

## Component inventory

| Component | Side | Holds | Exposes |
|---|---|---|---|
| End user and browser | Neither | Session cookies | Redirect messages |
| Relying Party | Client | Client credentials, state, nonce, local session | Callback endpoint |
| Authorization endpoint | Provider | Session and consent state | Browser redirect interface |
| Token endpoint | Provider | Signing keys, code store | Token issuance API |
| UserInfo endpoint | Provider | Profile data store | Claims API |
| Discovery document | Provider | Endpoint URLs and capabilities | Well-known JSON |
| JWKS endpoint | Provider | Public verification keys | JWK Set |
| Registration endpoint | Provider | Client records | Registration API |
| End-session endpoint | Provider | Session records | Logout interface |
| Logout propagation | Both | Session identifiers | Front or back-channel notices |

The end user is not part of either system. The browser is the transport. This distinction matters when reasoning about where a token can leak.

## Diagram one: component architecture

The following flowchart shows the main components and their relationships. Node IDs are quoted. The diagram contains no semicolons.

```mermaid
flowchart TD
  U["End User and Browser"] --> AZ["Authorization Endpoint"]
  AZ --> AU["Authentication Service"]
  AU --> CS["Consent Store"]
  AZ --> CD["Authorization Code Store"]
  RP["Relying Party"] --> AZ
  RP --> TE["Token Endpoint"]
  TE --> CD
  TE --> KG["Key Manager"]
  TE --> UI["UserInfo Endpoint"]
  RP --> UI
  DS["Discovery Document"] --> RP
  JW["JWKS Endpoint"] --> RP
  KG --> JW
  RG["Registration Endpoint"] --> RP
  ES["End Session Endpoint"] --> RP
  ES --> SS["Session Store"]
  SS --> LO["Logout Propagation"]
  LO --> RP
```

Read the diagram in layers.

The top layer is the browser and the authorization endpoint. The user interacts here. This layer is the front channel.

The middle layer is the client. The relying party talks to every provider endpoint. It uses discovery and JWKS for configuration and keys.

The lower layer is the provider internals. The token endpoint reads the code store and uses the key manager. UserInfo reads profile data. The session store drives logout propagation.

Two arrows deserve attention. The key manager feeds the JWKS endpoint. The discovery document feeds the client. Together they let the client verify tokens without asking the provider each time.

## Diagram two: full authentication flow

The next diagram is the complete OpenID Connect authentication flow with PKCE. It is the most important flow in this domain.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request protected page
  RP->>RP: Generate state nonce verifier and challenge
  RP->>U: Redirect to authorization endpoint
  U->>OP: Request with openid scope code challenge state nonce
  OP->>OP: Validate client and exact redirect uri
  OP->>U: Authenticate user
  OP->>U: Obtain consent
  U->>RP: Callback with code and state
  RP->>RP: Verify state and consume it
  RP->>OP: Token request with code verifier and client auth
  OP->>OP: Validate code and verifier
  OP->>RP: ID token and access token
  RP->>RP: Verify signature issuer audience time nonce
  RP->>OP: UserInfo request with access token
  OP->>RP: Claims with matching subject
  RP->>U: Create local session
```

Read the flow in four phases.

Phase one is client preparation. The RP creates state, nonce, a PKCE verifier, and a challenge. State protects the callback. Nonce protects the ID token. PKCE protects the code.

Phase two is front-channel authentication. The browser carries the request to the provider. The provider authenticates the user and obtains consent. The browser carries a code back.

Phase three is back-channel exchange. The RP authenticates itself and sends the verifier. The provider validates both. Tokens return in a JSON body.

Phase four is validation and session creation. The RP verifies the signature with a cached key. It validates claims against the request. It optionally calls UserInfo. It then creates a local session.

The flow appears in more detail in [[14-Authorization-Code-Flow]] and [[15-Authorization-Code-with-PKCE]].

## Diagram three: trust boundaries

The following flowchart marks the four boundaries that carry risk. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["Browser front channel"] -->|Code and state| B["Relying Party"]
  B -->|Client credentials and code verifier| C["Token endpoint"]
  C -->|ID token and access token| B
  B -->|Access token| D["UserInfo endpoint"]
  E["Discovery and JWKS"] -->|Public keys and endpoints| B
  F["Private signing key store"] -->|Signatures| C
  A --> G["Authorization endpoint"]
  G -->|Code| A
```

Boundary one is browser to relying party. State protects it. Boundary two is relying party to token endpoint. Client authentication and PKCE protect it. Boundary three is relying party to resource endpoint. Access token audience and scope protect it. Boundary four is the provider key store. Hardware isolation and rotation protect it.

Notice that public keys cross from provider to client. They are not secret. Their integrity matters. They arrive over TLS from a discovered URL.

## Diagram four: key lifecycle

The following state diagram shows the life of a signing key. It explains why clients must refresh keys.

```mermaid
stateDiagram-v2
  Generated --> Published: Add to JWK Set
  Published --> Active: Sign new tokens
  Active --> Retiring: Stop signing
  Retiring --> Removed: All old tokens expired
  Removed --> Generated: Next rotation
```

Read the states carefully.

A generated key is published before it is used. That lets clients fetch it first. An active key signs tokens. When rotation starts, the key stops signing but remains published. It is removed only after all tokens signed with it have expired.

A client that caches keys forever fails during the active-to-retiring transition. A client that refreshes on an unknown `kid` follows the lifecycle.

## Diagram five: deployment view

The next flowchart shows a common multi-tenant deployment. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  LB["TLS Load Balancer"] --> AP["Authorization Endpoint Pool"]
  LB --> TP["Token Endpoint Pool"]
  LB --> UP["UserInfo Endpoint Pool"]
  AP --> SS["Shared Session Store"]
  TP --> CS["Shared Code Store"]
  TP --> KM["Key Manager with HSM"]
  UP --> PD["Profile Data Store"]
  KM --> JW["JWKS Endpoint per Issuer"]
  SS --> LO["Logout Propagation Service"]
  RP1["Tenant A Relying Party"] --> LB
  RP2["Tenant B Relying Party"] --> LB
  KM --> AU["Audit Service"]
```

Read the deployment view as a scale pattern. Each endpoint pool scales independently. Session and code state are shared so that any instance can serve a request. The key manager uses a hardware security module, shortened to HSM, for private keys.

The JWKS endpoint is shown per issuer. A host may serve many issuers by path. Each issuer publishes its own key set. A client cache keyed by host alone will mix tenants.

## Practical example: architecture configuration validation

The following Python example validates a small architecture configuration. It checks that scopes, response types, and endpoint schemes are consistent. It uses the standard library.

Purpose. Catch configuration drift before deployment.

Prerequisites. Python 3.9 or later.

Dependencies. Standard library only.

Installation. No install step.

```python
import os

SYNTHETIC_CONFIG = {
    "issuer": "https://idp.example.test",
    "authorization_endpoint": "https://idp.example.test/connect/authorize",
    "token_endpoint": "https://idp.example.test/connect/token",
    "jwks_uri": "https://idp.example.test/jwks.json",
    "response_types": ["code"],
    "scopes": ["openid", "profile", "email"],
    "signing_algs": ["RS256"]
}

def validate(config):
    errors = []
    if not config["issuer"].startswith("https://"):
        errors.append("issuer must use https")
    for field in ("authorization_endpoint", "token_endpoint", "jwks_uri"):
        if not config.get(field, "").startswith("https://"):
            errors.append(field + " must use https")
    if "openid" not in config.get("scopes", []):
        errors.append("openid scope missing")
    if "code" not in config.get("response_types", []):
        errors.append("Authorization Code flow not enabled")
    if "RS256" not in config.get("signing_algs", []):
        errors.append("RS256 must be supported")
    return errors

errors = validate(SYNTHETIC_CONFIG)
print("configuration errors:", errors)
```

Explanation of the code.

- The configuration is synthetic and uses reserved example domains.
- Every endpoint must use HTTPS.
- The `openid` scope is required for OpenID Connect.
- The `code` response type is required for the recommended flow.
- RS256 support is required by the specification.
- The function returns a list of errors instead of raising. This suits a pre-deployment check.

Execution.

```bash
python3 validate_architecture_config.py
```

Expected output format. One line. Illustrative output follows. It is not captured output.

```text
configuration errors: []
```

Error handling. A non-empty list should block deployment. In a pipeline, exit with a non-zero status.

Security considerations. Keep the configuration under version control. Do not store secrets in it. Validate the discovery document against this configuration at runtime.

Limitations. The example does not fetch live metadata. It does not validate keys. It does not check redirect URIs. Code status: NOT_TESTED in this note.

Testing. Change a scheme to `http` and confirm an error. Remove `openid` and confirm a second error.

## Security analysis of the architecture

### Assets by component

- Browser. Session cookies and transient redirect values.
- Relying Party. Client credentials, state, nonce, tokens, local sessions.
- Authorization endpoint. Session and consent records.
- Token endpoint. Signing keys and code records.
- UserInfo endpoint. Profile data.
- Key manager. Private signing keys.

### Trust boundaries and controls

The browser boundary is untrusted. An attacker may modify query parameters. State and nonce are the defences.

The client-to-provider boundary is authenticated. The client authenticates at the token endpoint. The provider authenticates at the authorization endpoint through the user login.

The key boundary is one-way. Private keys never leave the key manager. Public keys flow to clients through JWKS.

### Failure analysis

If discovery fails, the client cannot build requests. It must use validated cached metadata or stop.

If JWKS fails, the client cannot verify new tokens. It must use cached keys within their lifetime or stop.

If the token endpoint fails, active logins stop. Existing local sessions may continue.

If UserInfo fails, login can still succeed with ID token claims. The client should degrade gracefully.

If the key manager is compromised, the provider must rotate keys and revoke tokens. Clients must refresh keys.

### Residual risk

Architecture reviews cannot find every flaw. Implementation errors such as skipped validation remain common. Protocol level reviews help, but code review and testing are still required.

## Reading the diagrams as a security review

An architecture diagram becomes useful when you ask the right questions of it. Use the following review method on any OpenID Connect design.

Question one. Where does the browser go? Every browser-facing URL is exposed to the user and to network observers. The authorization endpoint and the callback belong in this category. Query parameters there must not contain secrets.

Question two. Where do tokens go? In the recommended flow, tokens move from token endpoint to client over the back channel. They then move from client to resource server. If a diagram shows tokens in a browser redirect, the design uses a discouraged flow.

Question three. Where are secrets held? Client credentials belong at the client. Private signing keys belong at the provider. Public keys may be copied freely. If a diagram shows a secret in the browser, the design is broken.

Question four. Where are trust decisions made? The client validates ID tokens. The resource server validates access tokens. The provider validates the request and the client. A component that validates nothing is a weak link.

Question five. What happens on failure? Every arrow may fail. A design needs a defined behaviour for discovery failure, key fetch failure, token endpoint failure, and logout notification failure.

Question six. How many issuers exist? A multi-tenant design needs separate state per issuer. A diagram that shows one shared client identifier for all issuers is wrong.

These questions turn a picture into a review tool. They also reveal where notes in this domain apply.

## Data flow inventory

The following table lists the important data items and where they travel. It complements the diagrams.

| Data | From | To | Protection |
|---|---|---|---|
| Authentication request | Client through browser | Authorization endpoint | TLS and state |
| Authorization code | Authorization endpoint through browser | Client callback | Exact redirect URI and PKCE |
| State | Client through browser | Client callback | Session binding |
| Nonce | Client request | ID token claim | Fresh randomness |
| Client credentials | Client | Token endpoint | TLS and secure storage |
| PKCE verifier | Client | Token endpoint | Bound to challenge |
| ID token | Token endpoint | Client | Signature and claim validation |
| Access token | Token endpoint | Client then resource server | TLS and audience checks |
| Public keys | JWKS endpoint | Client | TLS and issuer binding |
| Profile claims | UserInfo endpoint | Client | Subject match |
| Logout hint | Client through browser | End-session endpoint | Issuance check |
| Logout token | Provider | Client back channel | Signature and event check |

Two patterns appear in the table. Browser flows carry short-lived or public values. Back-channel flows carry credentials and tokens. The architecture keeps these channels separate.

The nonce deserves a special note. It travels in two places. It goes from client to provider in the request. It returns inside the signed ID token. The client compares the two values. That round trip binds the token to the request.

The public key flow also travels two ways in a sense. The client fetches keys from the provider. The provider uses the matching private key to sign. The client never sends a key to the provider for ID token validation.

## Worked scenario: adding a second provider

Consider a synthetic relying party that adds support for a second provider. Today it serves users from `idp.example.test`. Tomorrow it must also serve users from `idp.example.net`.

The first design mistake is to reuse the same client identifier at both providers. Client identifiers are local to an issuer. The RP must register separately and store a credential per issuer.

The second mistake is to share the key cache. Both providers publish keys at their own JWKS URLs. A cache keyed only by a key identifier will collide. The cache key must include the issuer.

The third mistake is to derive endpoints from a hostname pattern. The RP must read discovery for each issuer. The two providers may place endpoints at different paths.

The flow starts with issuer selection. The user supplies an identifier or a tenant hint. The RP resolves it to an issuer. It loads metadata for that issuer. It validates the issuer value. It then builds the authentication request with that issuer's client identifier.

At the callback, the RP must know which issuer started the flow. It stores the issuer in the pending session state along with nonce and state. When the callback arrives, it uses that issuer's metadata and keys.

The `iss` parameter from RFC 9207 helps detect a callback from the wrong issuer. The RP compares it with the stored issuer. A mismatch stops the login.

Tokens are stored with issuer and subject as a composite key. A subject value alone is not unique across providers. Two issuers may issue the same string to different users.

Logout also needs per-issuer handling. The RP stores the ID token hint from the correct issuer. It sends the logout request to that issuer's end-session endpoint. It registers post-logout URIs per issuer.

When these rules are followed, adding a provider is configuration work. When they are ignored, the RP can mix identities across issuers. That failure is subtle and dangerous.

## Common mistakes and misconceptions

Mistake one. Drawing the browser as part of the client or the provider. It is a separate transport.

Mistake two. Showing tokens flowing through the browser in the code flow. They do not.

Mistake three. Forgetting the discovery and JWKS arrows. Clients need configuration and keys before login.

Mistake four. Treating public keys as secrets. Their integrity matters, not their confidentiality.

Mistake five. Assuming one shared issuer for a multi-tenant host. Each tenant is a distinct issuer.

Mistake six. Ignoring logout paths in the diagram. Logout is part of the architecture.

## Advanced considerations

High availability designs replicate session and code stores. Replicas must share the same view. A code redeemed on one token endpoint instance must be marked used everywhere.

Key rotation in an HSM environment is automated. The key manager publishes new public keys before signing with the new key. Clients that refresh on unknown identifiers follow without downtime.

Observability should follow the boundaries. Metrics per endpoint, issuer, and client identifier help detect failures. Logs must not contain tokens or secrets.

Zero Trust designs treat the identity statement as one signal. The architecture view shows where that signal enters the system. Policy enforcement remains in the application. See `IAM-Fundamentals/35-Zero-Trust-Identity-Principles.md`.

## Evolution of the architecture

The architecture described here is the result of several design decisions. Knowing them helps when reading older documentation.

Early web login systems kept everything in one application. The application stored passwords and sessions. Each new application repeated the work.

Federated systems split authentication from applications. SAML 2.0 did this with XML assertions and browser redirects. OpenID 2.0 did it with identifiers and a different protocol.

OAuth 2.0 introduced delegated authorization with bearer tokens. It solved API access but not identity. Applications invented custom identity APIs on top.

OpenID Connect combined the two. It reused OAuth 2.0 flows and endpoints. It added an ID token, UserInfo, discovery, and registration. The result is an architecture where one provider serves both authorization and authentication.

The layers in this note reflect that history. The OAuth endpoints carry the flow. The identity additions carry the user information. The browser remains the transport between them.

Modern guidance narrows the choices. The Authorization Code flow with PKCE is recommended. Implicit and hybrid flows remain in the specifications for compatibility. Logout and sender-constrained tokens fill gaps that the original design left open.

## Final guidance

Use the diagrams in this note as a checklist. Trace every message from source to destination. Ask whether it crosses the browser boundary. Ask whether it carries a secret. Ask which component validates it. Then compare the answer with the flow notes in this domain. A design that survives that review is likely to survive deployment.

Architecture also has a human dimension. The client operator and the provider operator must agree on issuer, redirect URI, algorithms, and logout behaviour. Write those decisions down. Most integration failures come from a mismatch in assumptions, not from a protocol bug.

## Why boundaries are more important than boxes

A diagram can show boxes for components. The boxes are easy to draw. The important part is the space between them. That space is where data crosses from one trust domain to another.

The browser boundary carries values the user can observe. A client must assume that anything in a URL may be read and replayed. It sends only codes and public parameters there.

The client boundary carries credentials. The client authenticates to the provider. It stores tokens and local sessions. Anything that compromises the client compromises those assets.

The provider boundary carries identity. It holds private keys and user sessions. A compromise there affects every client that trusts it.

The key boundary is unusual. Public keys cross from provider to client. Private keys never cross. The client builds a cache of public keys. That cache becomes part of its trust configuration.

When you review a design, draw the boundaries first. Then place the data. If a secret appears on the browser side of a boundary, stop. If a token appears in a URL, stop. If a trust decision is made without a validated input, stop. This method finds more problems than counting boxes.

## Summary

The architecture separates browser, client, and provider components. Discovery and JWKS feed configuration and keys to the client. The authorization endpoint handles the user. The token endpoint handles the client. UserInfo handles profile data. Four trust boundaries need distinct controls. The key lifecycle requires client refresh. Multi-tenant deployments need per-issuer state.

The next note begins the Flows section with the Authorization Code flow.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) — IETF. June 2018. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [JSON Web Key, RFC 7517](https://www.rfc-editor.org/rfc/rfc7517) — IETF. May 2015. Accessed 2026-11-27.
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) — OpenID Foundation. 12 September 2022. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
