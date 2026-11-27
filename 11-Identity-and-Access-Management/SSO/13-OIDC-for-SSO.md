---
title: OIDC for SSO
module: Identity and Access Management
category: SSO
difficulty: Intermediate
tags:
  - sso
  - openid-connect
  - id-token
  - jwt
  - authorization-code
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Core 1.0
  - OpenID Connect Discovery 1.0
  - RFC 9700 OAuth Security Best Current Practice
---

# OIDC for SSO

> [!info]+ Key idea
>
> OpenID Connect adds an identity layer to OAuth 2.0. An ID token proves that a user was authenticated. A client must validate that token before it creates a session.

## Why this note exists

OpenID Connect is the most common SSO protocol in modern web and mobile applications. It is often described as "OAuth 2.0 with login", but that phrase hides the details. This note explains what OpenID Connect adds, how its SSO flow works, and what a client must check.

## Definition

OpenID Connect 1.0 is an identity layer on top of OAuth 2.0. It lets a client verify the identity of an end user based on authentication performed by an authorization server. It also lets the client obtain profile information in a standard way.

An OpenID Provider, shortened to OP, is an authorization server that can authenticate users and issue identity information. A Relying Party, shortened to RP, is a client that relies on the OP.

> [!important]+ OAuth 2.0 alone is not authentication
>
> OAuth 2.0 is an authorization framework. It does not tell a client who the user is. OpenID Connect adds the ID token and the `openid` scope that make authentication explicit. See [[14-OAuth-and-SSO-Distinction]].

## What OpenID Connect adds

OpenID Connect adds three things to OAuth 2.0.

1. The `openid` scope. Its presence turns an OAuth authorization request into an OpenID Connect authentication request.
2. The ID token. It is a signed JSON Web Token that carries claims about the authentication.
3. The UserInfo endpoint. It returns profile claims about the user when called with an access token.

It also defines discovery, client registration, session management, and logout specifications.

## The ID token

An ID token is a JWT. It has three parts: a header, a payload, and a signature. The header names the algorithm and the key identifier. The payload holds claims. The signature proves the token came from the OP and was not changed.

Important claims include the following.

- `iss` identifies the issuer.
- `sub` identifies the subject at the issuer.
- `aud` names the intended audience, usually the client identifier.
- `exp` gives the expiry time.
- `iat` gives the issue time.
- `auth_time` gives the time of authentication.
- `nonce` binds the token to one request.
- `acr` describes the authentication context.

A client must check each of these. Decoding the token is not validation. See the OpenID Connect category of this domain for detailed validation steps.

## The SSO flow

The recommended flow is the authorization code flow with PKCE. The sequence follows these steps.

1. The RP creates a random state value and a random nonce. It stores both in the user's session.
2. The RP redirects the browser to the OP authorization endpoint. The request includes `scope=openid`, the client identifier, an exact redirect address, state, nonce, and a PKCE challenge.
3. The OP checks the client and redirect address. It checks for an OP session. If none exists, it authenticates the user.
4. The OP redirects the browser back to the RP with an authorization code and the state value.
5. The RP compares the returned state with the stored value. A mismatch ends the flow.
6. The RP sends the code and its PKCE verifier to the token endpoint from its server. Confidential clients also authenticate.
7. The OP returns an ID token, an access token, and possibly a refresh token.
8. The RP validates the ID token fully.
9. The RP creates a local session.

The diagram below shows the flow.

```mermaid
sequenceDiagram
  participant U as "User browser"
  participant RP as "Relying party"
  participant OP as "OpenID provider"
  U->>RP: "Request protected page"
  RP->>U: "Redirect with openid scope, state, nonce"
  U->>OP: "Authorization request"
  OP->>U: "Login and MFA"
  U->>RP: "Redirect with code and state"
  RP->>RP: "Check state"
  RP->>OP: "Exchange code with PKCE verifier"
  OP->>RP: "ID token and access token"
  RP->>RP: "Validate ID token and create session"
  RP->>U: "Session cookie"
```

## Session boundary

OpenID Connect creates two sessions. The OP session records authentication. The RP session records acceptance. The diagram below shows the boundary.

```mermaid
flowchart LR
  B["Browser"] -->|"OP cookie"| OP["OP session"]
  B -->|"RP cookie"| RP["RP session"]
  OP -->|"ID token at login"| RP
```

Ending the RP session does not end the OP session. The user may sign into another RP silently. Ending the OP session does not automatically end RP sessions. Logout specifications exist to address this. See [[23-Logout-Propagation]].

## Discovery

An RP can fetch the OP configuration from a well-known address. The document lists the issuer, authorization endpoint, token endpoint, JSON Web Key Set address, and supported scopes.

The issuer in the document must equal the expected issuer. The issuer in the ID token must equal the same value. A mismatch must fail. A multi-tenant OP often includes a tenant path in the issuer.

The RP should cache discovery data with a bounded lifetime. It should refresh on an unknown key identifier. It should not fetch on every login.

## ID token validation

A client should perform these checks.

1. Confirm the token is signed with a key from the published key set. Confirm the algorithm is expected.
2. Confirm the issuer matches the configured value.
3. Confirm the audience contains the client identifier.
4. Confirm the current time is before expiry, with small bounded leeway.
5. Confirm the nonce matches the stored value.
6. Confirm authentication time is acceptable for the situation.
7. Confirm the authentication context meets any required level.

A token that fails any check must be rejected. A client must not create a session from an unvalidated token.

## PKCE and current guidance

Proof Key for Code Exchange, shortened to PKCE and defined in RFC 7636, protects the authorization code. The client creates a verifier and sends a challenge derived from it. At the token endpoint it presents the verifier. An attacker who steals the code cannot exchange it without the verifier.

Current guidance from RFC 9700 says public clients must use PKCE. Authorization servers must support PKCE and mitigate downgrade. The `S256` method is the only method that does not expose the verifier. Current guidance also says the implicit grant should not be used and the Resource Owner Password Credentials grant must not be used.

## Security analysis

Spoofing: an attacker submits a stolen code or forged token. State, nonce, PKCE, and signature validation defend.

Tampering: an attacker changes a token claim. The signature detects it.

Repudiation: a login cannot be reconstructed. Log issuer, subject, client, nonce, and result without logging tokens.

Information disclosure: tokens appear in logs or browser storage. Keep tokens server side and filter logs.

Denial of service: the token endpoint is flooded. Use rate limits.

Elevation of privilege: a token intended for another client is accepted. Check audience strictly. See [[31-Cross-Tenant-Identity-Errors]].

Residual risk includes a compromised OP. A signed ID token from a compromised OP is indistinguishable from a valid one. See [[25-IdP-Compromise]].

## Practical example: validating an ID token

The following function checks the context of an already decoded token. It does not verify signatures. A real client uses a maintained OpenID Connect library.

```python
import time

EXPECTED_ISSUER = "https://idp.lab.example/realms/cyberlab"
EXPECTED_AUDIENCE = "synthetic-app-alpha"

def validate_context(claims: dict, stored_nonce: str) -> None:
    if claims.get("iss") != EXPECTED_ISSUER:
        raise ValueError("issuer mismatch")
    aud = claims.get("aud")
    audiences = [aud] if isinstance(aud, str) else list(aud or [])
    if EXPECTED_AUDIENCE not in audiences:
        raise ValueError("audience mismatch")
    if int(time.time()) >= int(claims.get("exp", 0)):
        raise ValueError("token expired")
    if claims.get("nonce") != stored_nonce:
        raise ValueError("nonce mismatch")

sample = {
    "iss": EXPECTED_ISSUER,
    "aud": EXPECTED_AUDIENCE,
    "exp": int(time.time()) + 300,
    "nonce": "synthetic-nonce-19",
}
validate_context(sample, "synthetic-nonce-19")
print("context accepted")
```

Expected output is `context accepted`. A wrong issuer, audience, nonce, or an expired token raises a `ValueError`. Security considerations: signature validation is still required. Limitations: no clock skew handling and no algorithm check.

> [!note]+ Code validation status
>
> The script is marked NOT_TESTED because it was not executed here. Output is illustrative.

## Common mistakes

- Decoding a JWT and treating it as validated.
- Omitting the nonce check.
- Accepting a token with the wrong audience.
- Using the implicit flow in a new application.
- Storing tokens in browser local storage.
- Ignoring the `iss` response parameter that helps detect mix-up attacks.
- Accepting an algorithm chosen by the token header without restriction.

## Operational considerations

An RP should cache keys and discovery data. It should rotate client credentials. It should review registered redirect addresses. It should export logs with a correlation identifier.

A logout design must handle both sessions. OpenID Connect defines front-channel and back-channel logout. A design should test both. See [[29-Logout-Failures]].

## Discovery in detail

Discovery is what lets an RP avoid hard-coded endpoint addresses. The RP fetches a JSON document from a well-known path. It reads the authorization endpoint, token endpoint, JSON Web Key Set address, and supported features.

An issuer value anchors everything. The RP pins the expected issuer. It checks that the discovered issuer matches. It checks that each token carries the same issuer. A mismatch is a sign of a hostile discovery document.

A large provider may serve many tenants. The discovery document for each tenant has a distinct issuer path. An RP configured for one tenant must not accept tokens from another. See [[31-Cross-Tenant-Identity-Errors]].

Caching matters. Fetching discovery on every login wastes time and creates a dependency. A bounded cache with a refresh on an unknown key identifier is the standard pattern.

## UserInfo and claims

The UserInfo endpoint returns profile claims when called with an access token. It is optional. An RP may get all needed claims from the ID token instead.

UserInfo returns JSON. The RP should treat it as data from the OP. It should not assume that values are validated unless the OP signs the response. A signed UserInfo response is available in some deployments.

Claim names are standardised for common values such as `name` and `email`. Custom claims use a namespace to avoid collision. An RP should request only the scopes it needs.

## Authentication context

The `acr` claim describes how authentication happened. It lets an RP apply step-up. A sensitive action may require a stronger context than a routine login.

The `auth_time` claim records when authentication occurred. A fresh login is stronger than one from hours earlier. An RP can require a recent authentication for a sensitive action.

A client must not infer context from the flow it ran. The context must come from a signed claim. An unsigned value can be changed by the browser.

## Real-world scenario: two applications, one OP

A company runs two applications. Both use the same OP. A user signs in to the first application. The OP sets a session cookie. When the user opens the second application, the redirect to the OP returns proof immediately because the OP session exists. The second application validates the token and creates its own session.

The user then logs out at the first application. The first application ends its session. The OP session is still active. The second application still has a session. The user can keep working there. Only an OP logout with logout signals ends all sessions. This scenario is covered in the multi-application lab at the end of this category.

## Detailed STRIDE review

Spoofing: an attacker submits a stolen authorization code. PKCE and exact redirect matching defend.

Tampering: an attacker changes a token claim. Signature validation detects it.

Repudiation: a login cannot be traced. Log issuer, subject, client, nonce, and result.

Information disclosure: tokens appear in logs or browser storage. Keep tokens server side.

Denial of service: the token endpoint is flooded. Use rate limits and bounded timeouts.

Elevation of privilege: a token for one client is accepted by another. Check the audience.

Residual risk includes a compromised OP and a compromised browser endpoint.

## Common mistakes revisited

- Treating a decoded JWT as validated.
- Accepting a token whose audience is a different client.
- Skipping the nonce check.
- Accepting any algorithm named in the token header.
- Allowing a wildcard redirect address.
- Ignoring logout propagation.
- Storing an ID token in a browser cookie.

## Operational checklist

Before go-live, confirm that discovery is pinned, redirect addresses are exact, PKCE is enabled, state and nonce are checked, the ID token is fully validated, keys are cached with refresh, and logout is tested. A failed item blocks onboarding.

## Client registration

An RP registers with the OP before it can authenticate users. Registration records the client identifier, the exact redirect addresses, the allowed grant types, and the client authentication method.

A confidential client authenticates at the token endpoint with a secret or a private key. A public client cannot hold a secret and must use PKCE. Current guidance says public clients must use PKCE and confidential clients should also use it.

Registration should be reviewed. An old redirect address with a wildcard is a live vulnerability. A retired client should be removed.

## Token storage

The ID token proves authentication at login. An RP usually does not need it afterwards. The RP can validate it, extract the subject, and discard the token.

The access token authorizes API calls. The refresh token obtains a new access token. These belong in server-side storage, not in browser local storage. A backend-for-frontend pattern keeps tokens at the server and gives the browser only an opaque session cookie.

A client that stores a refresh token in browser storage is exposed to cross-site scripting. Current guidance says refresh tokens for public clients must be sender-constrained or rotated. See the OAuth 2.0 category of this domain.

## Logout considerations

OpenID Connect defines front-channel and back-channel logout. Front-channel uses the browser to visit each RP. Back-channel sends direct requests to each RP.

An RP must implement a logout endpoint and validate the logout request. A front-channel logout request must be bound to the correct OP session so an attacker cannot log out another user.

A complete logout ends the OP session and every RP session. A logout at one RP ends only that RP session. See [[23-Logout-Propagation]].

## Key takeaways

Four rules cover OpenID Connect SSO. The ID token proves authentication. Validation must check signature, issuer, audience, expiry, and nonce. Authorization code with PKCE is the current flow. Tokens belong server side.

## Comparison with SAML

| Aspect | OpenID Connect | SAML 2.0 |
|---|---|---|
| Token format | JSON Web Token | Signed XML assertion |
| Key source | JSON Web Key Set | Metadata certificate |
| Browser proof | Authorization code | Signed assertion |
| Configuration | Discovery and registration | Metadata exchange |
| Typical audience | Web and mobile applications | Enterprise web federation |

Both are mature. OpenID Connect is easier to use with JSON APIs. SAML is deeply embedded in enterprise portals. Many IdPs support both. See [[17-SSO-Protocol-Comparison]].

## Algorithm confusion

A JWT header names the signing algorithm. A naive client may trust that value and accept a token signed with a different algorithm. A classic attack substitutes a symmetric algorithm and signs with the public key as a secret.

The defence is to pin the allowed algorithm at the client. The client should accept only the algorithm the OP is known to use. It should not choose an algorithm from an untrusted header. See the OpenID Connect category of this domain.

## Key rotation

The OP publishes a key set. Each key has an identifier. The token header names the key used. The client caches the set and selects the key by identifier.

When an unknown identifier appears, the client refetches the set once. If the key is still unknown, the token is rejected. A client that never refetches breaks after rotation. A client that refetches on every request creates a dependency on the OP.

## Testing the flow in a lab

A learner can run a local OP and two local RPs. The exercise has five parts.

1. Fetch discovery from the OP and confirm the issuer matches the configured value.
2. Perform a login and capture the authorization request. Confirm state, nonce, and PKCE challenge.
3. Inspect the ID token claims. Confirm issuer, audience, nonce, and expiry.
4. Sign in to the second RP and observe the silent login.
5. Log out at one RP and confirm which sessions remain.

Use synthetic users and local hostnames. Never place a real token in a note.

## Final checklist

Confirm exact redirect matching, pinned issuer, pinned algorithm, full ID token validation, state and nonce checks, PKCE, server-side token storage, and tested logout. Each item addresses a known attack.

## Closing perspective

OpenID Connect is the default choice for new SSO integrations. It gives a standard identity proof on top of a widely deployed authorization framework. Its safety depends on disciplined validation and on keeping tokens out of the browser.

## Relationship to OAuth 2.0

OpenID Connect reuses the OAuth 2.0 authorization code flow. It adds the `openid` scope, the ID token, and UserInfo. An access token may still be issued for API calls. The two tokens have different jobs. An ID token proves authentication. An access token authorizes an API. See [[14-OAuth-and-SSO-Distinction]].

## Scope and consent

The `openid` scope is required. Other standard scopes request profile details such as `profile` and `email`. An RP should request only the scopes it needs. Extra scopes produce extra claims and extra privacy exposure.

A consent screen may appear when a client requests access for the first time. The user should see the client name and the requested scopes. A consent decision should be revocable. An RP that requests excessive scopes trains users to click approve without reading.

## Final takeaways

The ID token is evidence, not a session. Validation is a checklist, not a single step. PKCE and exact redirect matching protect the code. Logout must reach both the OP and every RP. These rules apply to every OpenID Connect integration in this vault.

## Extended discussion

This section covers discovery, UserInfo, context, key rotation, and logout.

### Discovery

Discovery provides endpoints and keys. Pin the issuer. The issuer in discovery and in tokens must match. A multi-tenant provider uses a tenant path. Cache discovery with a bounded lifetime.

### UserInfo

The UserInfo endpoint returns profile claims. It is optional. An RP may get claims from the ID token. Treat the response as data from the OP. Request only needed scopes.

### Authentication context

The acr claim describes how authentication happened. The auth_time claim records when. An RP can require a fresh strong context for a sensitive action. Context must come from a signed claim.

### Key rotation

The OP publishes a key set with identifiers. Cache it. Refetch on an unknown identifier. A cache that never refreshes breaks.

### Logout

Front-channel uses the browser. Back-channel uses direct requests. An RP must validate the logout token. A complete logout ends the OP session and every RP session.

## Additional depth

The theme of OpenID Connect validation and tokens benefits from a closer look at how the pieces fit together. This section consolidates the practical lessons and common pitfalls.

### Principles

Start with the trust boundary. Every SSO design has a central authority and several relying parties. The authority authenticates. The relying parties validate proof. The boundary between them is where security lives.

Validate everything. A signature confirms integrity but not intent. The issuer must be expected. The audience must match. The time window must be current. The request binding must be present. Each check narrows what the system accepts.

Keep sessions separate. The central session and each application session are different records with different lifetimes. Ending one does not end the others. Logout and revocation must reach every layer.

Use least privilege. Trust one issuer per application. Request only needed scopes. Release only needed attributes. Remove stale federation links and retired clients.

### Common failure patterns

Configuration errors cause most incidents. A wildcard redirect address, a wrong issuer, a missing nonce check, or a stale certificate produces either an outage or a vulnerability. A change process with review prevents many of these.

Time errors are frequent. Clock drift invalidates proof. A small bounded leeway helps but cannot hide large drift. Synchronise clocks across all participants.

Revocation is often incomplete. Disabling an account stops new logins but not existing sessions. A complete response ends sessions, revokes tokens, signals applications, and rotates keys when needed.

### Operational practice

Maintain an inventory. Record the issuer, client identifiers, redirect addresses, key sources, and logout endpoints for every application. A missing entry becomes an incident.

Export logs. An attacker who controls one component should not erase evidence. Join records with a correlation identifier. Filter tokens and secrets.

Test regularly. Exercise login, silent login, logout, revocation, and key rotation in a lab. Negative tests matter more than positive ones because they prove the boundaries work.

### Security analysis using STRIDE

Spoofing is addressed by signatures, issuer checks, and protected cookies. Tampering is addressed by signatures and exact matching. Repudiation is addressed by complete logs. Information disclosure is addressed by attribute minimisation and log filtering. Denial of service is addressed by rate limits and redundant instances. Elevation of privilege is addressed by audience checks and tenant filters.

Residual risk remains. A compromised central authority can issue valid proof. Short sessions and step-up authentication limit the damage. No protocol removes the need to protect the authority.

### Practical verification

A lab should confirm the following behaviours.

1. A valid authentication creates exactly one central session and one session per application.
2. A second application signs in silently.
3. Invalid proof is rejected and creates no session.
4. A changed issuer, audience, or request binding is rejected.
5. Logout reaches every session when configured.
6. A disabled account loses new access and its sessions end.
7. Logs contain the correlation identifier and no secrets.

Each result should be recorded. A failed check is a finding to resolve.

### Advanced considerations

At scale, automation matters. Provisioning creates accounts. Reconciliation finds orphans. Key rotation runs on a schedule. Analytics detect unusual patterns. A manual process does not scale and drifts over time.

In a Zero Trust design, SSO supplies identity and authentication context. A policy engine combines that with device and network signals. SSO is one input, not the whole decision.

Migration is gradual. Applications move one at a time. A broker can translate protocols. A recorded owner and a rollback path keep the migration safe.

### Summary of lessons

The central lessons are consistent across every protocol. Trust is explicit and narrow. Proof is validated in full. Sessions are separate and revocable. Logs make the system observable. Practice makes recovery possible.


## Summary

OpenID Connect supplies SSO through a validated ID token issued by an OpenID Provider. It adds identity to OAuth 2.0. The client must validate the token before creating a session. Authorization code with PKCE is the current recommended flow. Strict validation of issuer, audience, expiry, nonce, and signature is what makes the proof trustworthy.

## References

- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) - OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) - IETF. January 2025. Accessed 2026-11-27.
- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) - IETF. September 2015. Accessed 2026-11-27.
- [JSON Web Token, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) - IETF. May 2015. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) - IETF. June 2018. Accessed 2026-11-27.
- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) - OpenID Foundation. Accessed 2026-11-27.
