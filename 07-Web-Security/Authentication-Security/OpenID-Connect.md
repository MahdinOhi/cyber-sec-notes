---
title: OpenID Connect
aliases:
  - OIDC
  - OpenID Connect Core
tags:
  - web-security
  - authentication
  - openid-connect
  - identity
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OpenID Connect

> [!info]+ Key idea
>
> OpenID Connect is an identity layer built on OAuth 2.0. It adds an ID token that reliably states who the user is, along with discovery and a UserInfo endpoint. OAuth 2.0 answers what an app may do; OpenID Connect adds the answer to who the user is.

## 1. Fundamentals

### 1.1 The gap OAuth 2.0 leaves

OAuth 2.0 was designed for authorization, not authentication. An access token tells a resource server what a client may do. It does not reliably tell the client who the user is. The token may be opaque. It may have no subject claim. It may be issued for an API rather than for the client. An application that uses a raw OAuth access token to decide who is logged in is making an unsafe assumption.

OpenID Connect (OIDC) closes this gap. It was published by the OpenID Foundation as OpenID Connect Core 1.0 on 8 November 2014. It reuses the OAuth 2.0 flows and adds identity-specific pieces.

### 1.2 Definition

OpenID Connect is an authentication protocol built on top of OAuth 2.0. It lets a client verify the identity of an end user and obtain basic profile information. It does this through an ID token, a signed JSON Web Token (JWT) that carries identity claims.

The specification uses different names for familiar roles.

| OAuth 2.0 role | OpenID Connect name |
|---|---|
| Authorization server | OpenID Provider, OP |
| Client | Relying Party, RP |
| Resource owner | End User |
| Access token | Access token, still used for APIs |
| New | ID token |

### 1.3 The openid scope

OIDC introduces a reserved scope value named `openid`. A request that includes this scope is an OpenID Connect authentication request. Without it, the same endpoint behaves as plain OAuth 2.0 and returns no ID token. The presence of `openid` tells the provider to issue an ID token.

### 1.4 Simple example

A web application wants to sign users in. It sends an authorization request with `scope=openid profile` and a `nonce`. The user logs in at the provider. The application receives an authorization code, exchanges it for an access token and an ID token, validates the ID token, and reads the `sub` claim to identify the user. It may also call the UserInfo endpoint with the access token to get the user's name and email.

## 2. Architecture and Technical Internals

### 2.1 The components OIDC adds

OIDC builds on OAuth 2.0 and adds several elements.

- ID token: a signed JWT containing claims about the authentication event and the user.
- UserInfo endpoint: an API that returns profile claims when called with an access token.
- Discovery document: a JSON file at a well-known URL that lists endpoints and capabilities.
- Standard claims: a defined set of claim names such as `sub`, `iss`, `aud`, `iat`, `exp`, `name`, and `email`.
- Optional session management and logout specifications.

### 2.2 The code flow with OIDC

The most common OIDC flow is the Authorization Code flow with PKCE. The following diagram shows it with the identity additions highlighted.

```mermaid
sequenceDiagram
  participant U as End User Browser
  participant RP as Relying Party Client
  participant OP as OpenID Provider
  U->>RP: User clicks Sign in
  RP->>U: Redirect with openid scope state nonce and code challenge
  U->>OP: Loads authorization endpoint
  OP->>U: Authenticates user and shows consent
  U->>OP: Approves
  OP->>U: Redirect with code and state
  U->>RP: Callback with code and state
  RP->>OP: Token request with code verifier
  OP->>RP: Access token plus ID token
  RP->>RP: Validate ID token signature claims nonce
  RP->>OP: Optional UserInfo call with access token
```

The token response now contains two tokens. The access token is for APIs. The ID token is for the client's own authentication decision.

### 2.3 Token response with an ID token

```json
{
  "access_token": "EXAMPLE-ACCESS-TOKEN",
  "token_type": "Bearer",
  "expires_in": 3600,
  "id_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.EXAMPLE.SIGNATURE",
  "scope": "openid profile"
}
```

The `id_token` value is a compact JWT with three base64url parts separated by dots: header, payload, and signature. See [[ID-Tokens]] for the full claim set and [[JWT-Structure]] in the Token-Based Authentication section for JWT internals.

### 2.4 The subject identifier

The `sub` claim is the subject identifier. It is a locally unique and never reassigned identifier for the user at that provider. A client should key its user records on the pair of `iss` and `sub`, not on an email address. Emails can change and may not be unique across providers. Subject identifiers may be pairwise, meaning a different value for each client, which improves privacy.

### 2.5 Discovery

OIDC Discovery 1.0 defines a metadata document at `/.well-known/openid-configuration`. A client fetches it and learns the authorization endpoint, token endpoint, UserInfo endpoint, JWKS URI, supported scopes, and supported claims. This avoids hard-coded URLs. See [[UserInfo-and-Discovery]].

### 2.6 Keys and signatures

The provider signs ID tokens with a private key and publishes the public key in a JSON Web Key Set (JWKS) at the URI named in discovery. The client fetches the JWKS, selects the correct key using the `kid` header, and verifies the signature. See [[JWKS]].

## 3. Security Analysis

### 3.1 Treating an access token as identity

This is the most common OIDC mistake. An access token may be opaque, may lack a subject, and may be intended for a different audience. A client that reads identity from it can be fooled. Mitigation: require an ID token and validate it fully.

### 3.2 Skipping ID token validation

A signed token is only useful if the client checks it. The client must verify the signature, issuer, audience, expiry, issued-at time, and nonce. Skipping any check enables forgery or replay. See [[JWT-Verification]].

### 3.3 Mix-up attacks

A client that talks to several providers can be tricked into sending its code or credentials to the wrong one. Binding each request to an issuer and validating the `iss` claim in the ID token mitigates this. See [[OAuth-Security-Threats]].

### 3.4 Audience confusion

If a client accepts an ID token whose `aud` claim does not match its client ID, an attacker can present a token issued to a different client. Strict audience validation is mandatory. The `azp` claim is used when there are multiple audiences.

### 3.5 Nonce replay

Without nonce, an old ID token may be replayed as a fresh login. With nonce, the token must contain the exact random value the client sent. See [[State-and-Nonce]].

### 3.6 Detection

Log issuer, subject, audience, and validation failures for every ID token. Alert on tokens with unknown issuers, audience mismatches, nonce mismatches, and unexpected key IDs. These signals indicate either attacks or misconfiguration.

## 4. Practical Implementation

### 4.1 Validating an ID token in Python

The following example uses a trusted library rather than hand-written cryptography.

```python
import time

def validate_id_token(claims, expected_issuer, expected_audience, expected_nonce):
    if claims.get("iss") != expected_issuer:
        raise ValueError("Bad issuer")
    aud = claims.get("aud")
    if isinstance(aud, list):
        if expected_audience not in aud:
            raise ValueError("Bad audience")
    elif aud != expected_audience:
        raise ValueError("Bad audience")
    now = int(time.time())
    if claims.get("exp", 0) <= now:
        raise ValueError("Expired token")
    if claims.get("nonce") != expected_nonce:
        raise ValueError("Bad nonce")
    return claims["sub"]
```

Explanation: this function performs claim checks after the signature has been verified by a library such as PyJWT or Authlib. It handles audience as either a string or a list. Expected output is the subject identifier. A common error is to call this before verifying the signature, which makes every check meaningless. Never implement JWT signature verification from scratch.

### 4.2 Requesting identity claims

```http
GET /authorize?response_type=code&
client_id=web-app&
redirect_uri=http%3A%2F%2F127.0.0.1%3A8000%2Fcallback&
scope=openid%20profile%20email&
state=s-abc123&
nonce=n-xyz789&
code_challenge=EXAMPLE-CHALLENGE&
code_challenge_method=S256 HTTP/1.1
Host: auth.localhost
```

The `openid` scope triggers OIDC behavior. The `profile` and `email` scopes request additional claims. The server may include those claims in the ID token or require a UserInfo call. The client must not assume they are present.

### 4.3 Vulnerable and corrected identity decisions

Here is a vulnerable decision that trusts an unverified token part.

```python
# Vulnerable: decodes the token payload without checking the signature.
import base64, json
def vulnerable_identity(id_token):
    payload = id_token.split(".")[1]
    return json.loads(base64.urlsafe_b64decode(payload + "=="))["sub"]
```

Here is the corrected decision.

```python
# Corrected: signature verified by a library, then claims checked.
def safe_identity(id_token, jwks, issuer, audience, nonce):
    claims = verify_with_trusted_library(id_token, jwks, issuer, audience)
    return validate_id_token(claims, issuer, audience, nonce)
```

The vulnerable code accepts any token whose payload can be decoded, so an attacker can forge a subject. The corrected code delegates signature verification to a maintained library and then checks claims. `verify_with_trusted_library` is a placeholder for a real library call.

### 4.4 Lab verification checklist

1. Confirm a request without `openid` returns no ID token.
2. Confirm the ID token signature verifies with the published JWKS.
3. Confirm a token with the wrong audience is rejected.
4. Confirm a token with a wrong nonce is rejected.
5. Confirm UserInfo returns claims only with a valid access token.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 OAuth 2.0 versus OpenID Connect, definitively

The distinction can be stated precisely.

| Aspect | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Standards body and document | IETF RFC 6749 | OpenID Foundation, OpenID Connect Core 1.0 |
| Primary question answered | May this app access this resource | Who is this user |
| Token used for the main decision | Access token | ID token |
| Token format requirement | Unspecified, may be opaque | ID token must be a signed JWT |
| Required scope | Any scope | `openid` is required |
| Discovery | RFC 8414 metadata | OIDC Discovery plus RFC 8414 |
| Identity claims | Not defined | Standard claim set defined |
| UserInfo endpoint | Not defined | Defined |

A system can use both at once: OIDC for sign-in and OAuth 2.0 for API access. The two token types coexist in one response for exactly this reason.

### 5.2 Multi-provider clients

An application that supports several providers must track which issuer issued each ID token. Use the `iss` claim as a key, validate it against a configured allowlist, and keep per-issuer client IDs and secrets. Without this, a token from one provider could be accepted on another provider's account.

### 5.3 Session management and logout

OIDC defines additional specifications for session management, front-channel logout, and back-channel logout. These are separate from Core and are optional. They address the problem that ending a session at the client does not necessarily end the session at the provider. Implementers should read the relevant specifications if single logout is required.

### 5.4 Standards direction

OIDC Core 1.0 is stable and widely deployed. The FIDO and OpenID communities are exploring tighter integration between passkeys and OIDC, described in the OpenID Connect for FIDO profiles work. Current security guidance recommends the code flow with PKCE, state, and nonce, which this note has described.

## 6. Worked Examples and Deeper Analysis

### 6.1 The layers of OpenID Connect

OIDC is not one document but a small family of specifications. Understanding the layers helps a reader know which document answers which question.

| Specification | Answers |
|---|---|
| OpenID Connect Core 1.0 | ID token, claims, authentication flows |
| OpenID Connect Discovery 1.0 | Where the endpoints and keys are |
| OAuth 2.0 RFC 6749 | The underlying authorization framework |
| RFC 8414 | Metadata for providers without identity features |
| OIDC Session Management | How sessions relate across client and provider |
| OIDC Front-Channel and Back-Channel Logout | How to end sessions at the provider |

A deployment does not need every document. Core, Discovery, and the underlying RFCs are the foundation. Session management and logout are optional additions that solve specific problems.

### 6.2 A full sign-in walkthrough with values

The following example traces a complete sign-in with illustrative values on localhost.

1. The client generates `state = s-abc` and `nonce = n-xyz`, plus a PKCE verifier and challenge.
2. It redirects the browser to `http://auth.localhost/authorize` with `scope=openid profile`, `response_type=code`, the redirect URI, state, nonce, and challenge.
3. The provider authenticates the user and displays consent for view profile.
4. The provider redirects to `http://127.0.0.1:8000/callback?code=c-123&state=s-abc`.
5. The client checks that the returned state equals the stored state.
6. The client posts to `/token` with the code, verifier, client ID, and, for a confidential client, credentials.
7. The provider returns an access token and an ID token.
8. The client verifies the ID token signature with the published JWKS.
9. It checks issuer, audience, expiry, and nonce.
10. It reads `sub` and creates a local session.
11. Optionally it calls UserInfo with the access token to get the name and email.

Each step has a failure mode described in earlier sections. A test suite should exercise the negative path at each step.

### 6.3 Identity assurance and authentication context

OIDC Core defines `acr` and `amr` claims so a client can learn something about the authentication method. An `amr` value might list `pwd` for password and `otp` for one-time password. An `acr` value names an assurance level agreed between client and provider.

These claims are useful only when the client trusts the provider's definitions. A client should configure a required assurance level for sensitive actions and reject tokens that do not meet it. NIST SP 800-63B defines authenticator assurance levels that can inform these policies. See also [[Authentication-Factors]] and [[Multi-Factor-Authentication]].

### 6.4 Pairwise subjects and privacy

A provider may issue a different `sub` value to each client for the same user. This is called a pairwise subject identifier. It prevents clients from correlating users through the subject value. The client must store the issuer and subject together and must not assume the value is stable across providers.

A public subject, by contrast, is the same value for all clients at that issuer. It is simpler but enables correlation. Privacy-focused deployments prefer pairwise subjects.

### 6.5 Case study: using the access token as identity

A client receives both tokens but uses the access token to decide who is logged in, decoding its subject claim. The provider later changes the access token format to an opaque string. The client breaks. Worse, if the access token was issued for an API with a different audience, its subject may not correspond to the client's user at all. The fix is to use only the ID token for identity and the access token only for API calls. This separation is the central design rule of OIDC.

### 6.6 Case study: multiple providers without issuer binding

An application supports two providers. It stores one state value and one nonce per browser session. A user starts logins with both providers in two tabs. The second login overwrites the stored values. The first callback fails. An attacker exploits similar confusion to swap responses. The fix is to key correlation values by a unique flow identifier and to validate the issuer of each ID token against the issuer recorded for that flow.

### 6.7 Testing OIDC locally

1. Start a local OpenID Provider serving discovery, JWKS, authorize, token, and UserInfo endpoints.
2. Fetch discovery and confirm the issuer matches configuration.
3. Complete a code flow with PKCE, state, and nonce.
4. Confirm the token response includes both an access token and an ID token.
5. Validate the ID token and confirm the subject identifies the user.
6. Call UserInfo and confirm the subject matches.
7. Confirm a request without `openid` returns no ID token.
8. Replay an old ID token and confirm rejection due to nonce.

Record only observed results. Mark untested steps clearly.

### 6.8 Common errors

- Using an access token for login. Fix: validate the ID token.
- Skipping nonce. Fix: generate and verify it.
- Keying users by email. Fix: use issuer plus subject.
- Hard-coding endpoints. Fix: use discovery with issuer validation.
- Accepting any issuer. Fix: allowlist issuers.
- Sending ID tokens to APIs. Fix: use access tokens for APIs.

Each error has a direct test in the local lab. A small integration suite should cover all of them.

## 7. Quick Reference for the OAuth versus OIDC Decision

Use plain OAuth 2.0 when the application only needs to call an API on the user's behalf and does not need to know who the user is. Use OpenID Connect when the application must identify the user, create a login session, or display the user's name. In practice most sign-in systems use both: an ID token for identity and an access token for APIs.

A simple decision test helps. Ask: does the application store a user record keyed by an identity? If yes, use OIDC. Ask: does it only fetch or update a resource through an API? If yes, OAuth 2.0 is enough. If both are true, request `openid` and the needed API scopes in one authorization request and expect both tokens in the response.

## 8. Final Notes

OIDC is often described as a thin layer over OAuth 2.0, and that description is accurate. It adds a few messages and claims but inherits the security of the underlying framework. A client that gets the OAuth basics wrong cannot be made safe by adding an ID token. Correct redirect handling, PKCE, state, and nonce are all part of one design.

For learners, the most valuable exercise is to implement a small relying party against a local provider and watch every message. Seeing the ID token arrive in the token response, rather than in a redirect, makes the distinction between identity and authorization concrete.

## Summary

OpenID Connect adds identity to OAuth 2.0 through a signed ID token, the `openid` scope, discovery, standard claims, and a UserInfo endpoint. The key difference is that OAuth 2.0 grants access while OIDC proves identity. A secure client validates the ID token signature, issuer, audience, expiry, and nonce before using the subject to log a user in.

## References

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation, 8 November 2014. Accessed 2026-11-26.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation, 8 November 2014. Accessed 2026-11-26.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF, May 2015. Accessed 2026-11-26.
- [RFC 8414: OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF, June 2018. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
