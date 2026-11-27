---
title: OIDC Login Flow
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - pkce
  - login
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://www.rfc-editor.org/rfc/rfc7636
  - https://www.rfc-editor.org/rfc/rfc9700
---

# OIDC Login Flow

> [!info]+ Key idea
>
> The recommended OpenID Connect login uses the authorization code flow with PKCE. The relying party creates state, a nonce, and a code verifier before the redirect, then checks each one on return before it exchanges the code and validates the ID token.

## Introduction

A login is a coordinated exchange between a browser, an application, and an identity provider. The browser moves between the two sites, carrying a short-lived authorization code. The application then calls the provider directly to exchange that code for tokens. A complete implementation must protect each step.

This note implements the authorization code flow with PKCE, which RFC 9700 recommends. It uses discovery for endpoints, a server-side session for per-request values, strict redirect URI matching, and full ID token validation. The implicit flow is legacy and is not used here; [[17-Implicit-Flow-Legacy-Status]] explains why.

The flow has three independent protections. State protects the browser round trip against cross-site request forgery. The nonce binds the ID token to this request. PKCE ensures that only the client that started the flow can exchange the code. All three are generated before the redirect and checked after the return.

## Flow Diagram

The sequence below shows the path of the three per-request values.

```mermaid
sequenceDiagram
  participant B as Browser
  participant R as Relying party
  participant P as Provider
  R->>R: Create state nonce and verifier
  R->>B: Redirect with state nonce and challenge
  B->>P: Authorization request
  P->>B: Redirect with code and state
  B->>R: Callback with code and state
  R->>R: Check state and consumption
  R->>P: Exchange code with verifier
  P->>R: ID token and access token
  R->>R: Validate ID token and nonce
  Note over R,P: Provider never sees the verifier before exchange
```

The verifier is sent only to the token endpoint, over a direct server-to-server connection. The challenge is what travels through the browser. That is the core of PKCE.

## The Per-Request Values

### State

State is a random string stored in the browser session and sent in the authorization request. The provider returns it unchanged. On the callback, the application compares the returned value with the stored one and rejects a mismatch. State must be unpredictable, at least 128 bits, and bound to the browser session.

RFC 9207 adds an `iss` parameter in the authorization response. The application should compare it with the expected issuer before exchanging the code. Treat it as an early warning, not as proof.

### Nonce

The nonce is a separate random string that the provider copies into the ID token. After validation, the application compares the claim with the stored nonce and consumes it. [[25-Nonce-and-Auth-Time]] explains the details.

### PKCE Verifier and Challenge

The verifier is a random string of 43 to 128 characters from the unreserved character set. A 32-byte random value encoded with base64url gives 43 characters and is a common choice. The client stores the verifier locally and sends only the challenge in the authorization request.

For the S256 method, the challenge is the base64url encoding of the SHA-256 hash of the ASCII bytes of the verifier. The provider stores the challenge and, at the token endpoint, hashes the verifier the client sends and compares the result. An attacker who intercepts the code cannot exchange it without the verifier.

Use S256. The plain method sends the verifier itself in the authorization request and provides little protection.

## Detailed Steps

1. Load configuration: issuer, client identifier, redirect address, scopes, and expected algorithm. Fetch discovery and verify the metadata issuer.
2. Create `state`, `nonce`, and `code_verifier` from a secure random source. Compute the S256 challenge.
3. Store all three values in a server-side session record with a short expiry. Bind the record to the browser through a session cookie.
4. Build the authorization URL with `response_type=code`, `client_id`, `redirect_uri`, `scope=openid`, `state`, `nonce`, `code_challenge`, and `code_challenge_method=S256`.
5. Redirect the browser. The provider authenticates the user and asks for consent.
6. The provider redirects back with `code` and `state`, and optionally `iss`.
7. Compare `state` with the stored value. Compare `iss` with the configured issuer. Reject on any mismatch.
8. Exchange the code at the token endpoint with `grant_type=authorization_code`, the exact same `redirect_uri`, `code_verifier`, and client authentication.
9. Validate the ID token as described in [[27-ID-Token-Validation-Steps]]. Consume the nonce.
10. Create a local session with a regenerated identifier and redirect to the application home page.

The redirect address must match the registered value character for character. RFC 9700 requires exact string matching. A wildcard or prefix match creates an open redirect and code theft risk.

## Python Implementation

Purpose: implement the login flow with maintained libraries. Prerequisites: Python 3.9 or later and a local provider with a synthetic client. Dependencies: `requests`, `PyJWT`. Installation: `python -m pip install requests PyJWT`. All configuration comes from environment variables; no secret is stored in source.

```python
import base64
import hashlib
import os
import secrets
import time
import jwt
import requests

ISSUER = os.environ["OIDC_ISSUER"]
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]
REDIRECT_URI = os.environ["OIDC_REDIRECT_URI"]
CLIENT_SECRET = os.environ["OIDC_CLIENT_SECRET"]
sessions = {}

def b64url(data):
    return base64.urlsafe_b64encode(data).rstrip(b"=").decode("ascii")

def start_login(session_id):
    state = secrets.token_urlsafe(32)
    nonce = secrets.token_urlsafe(32)
    verifier = secrets.token_urlsafe(32)
    challenge = b64url(hashlib.sha256(verifier.encode("ascii")).digest())
    sessions[session_id] = {
        "state": state, "nonce": nonce, "verifier": verifier,
        "expires": time.time() + 300,
    }
    meta = requests.get(
        ISSUER.rstrip("/") + "/.well-known/openid-configuration", timeout=10
    ).json()
    params = {
        "response_type": "code", "client_id": CLIENT_ID,
        "redirect_uri": REDIRECT_URI, "scope": "openid",
        "state": state, "nonce": nonce,
        "code_challenge": challenge, "code_challenge_method": "S256",
    }
    query = "&".join(f"{k}={requests.utils.quote(str(v))}" for k, v in params.items())
    return meta["authorization_endpoint"] + "?" + query

def handle_callback(session_id, code, state, returned_issuer=None):
    record = sessions.pop(session_id, None)
    if record is None or time.time() > record["expires"]:
        raise ValueError("No active login")
    if not secrets.compare_digest(state, record["state"]):
        raise ValueError("State mismatch")
    if returned_issuer and returned_issuer != ISSUER:
        raise ValueError("Issuer mismatch in response")
    meta = requests.get(
        ISSUER.rstrip("/") + "/.well-known/openid-configuration", timeout=10
    ).json()
    response = requests.post(
        meta["token_endpoint"],
        data={
            "grant_type": "authorization_code", "code": code,
            "redirect_uri": REDIRECT_URI,
            "code_verifier": record["verifier"],
            "client_id": CLIENT_ID, "client_secret": CLIENT_SECRET,
        },
        timeout=10,
    )
    response.raise_for_status()
    tokens = response.json()
    keys = requests.get(meta["jwks_uri"], timeout=10).json()["keys"]
    kid = jwt.get_unverified_header(tokens["id_token"]).get("kid")
    key_data = next(k for k in keys if k.get("kid") == kid and k.get("use") == "sig")
    key = jwt.algorithms.RSAAlgorithm.from_jwk(key_data)
    claims = jwt.decode(
        tokens["id_token"], key, algorithms=["RS256"],
        issuer=ISSUER, audience=CLIENT_ID,
        options={"require": ["iss", "sub", "aud", "exp", "iat"]},
    )
    if not secrets.compare_digest(claims.get("nonce", ""), record["nonce"]):
        raise ValueError("Nonce mismatch")
    return claims, tokens
```

Explanation. `start_login` creates the three values and stores them. `handle_callback` consumes the record immediately, checks state and the optional issuer, exchanges the code with the verifier, and validates the token. Expected output format is a claims dictionary and a tokens dictionary on success.

Error handling: a state mismatch raises `ValueError`; a failed token exchange raises an HTTP error; validation raises the appropriate `PyJWT` error. Security considerations: the client secret is an environment variable, and a confidential client may also use private key JWT authentication. Limitations: the snippet does not check authentication time or ACR. Testing: run the flow against the local provider as `alice-test`, then replay the callback and confirm the second call fails because the record was consumed.

## Node.js Implementation

Purpose: implement the same flow with `openid-client`. Prerequisites: Node.js 18 or later. Dependency: `openid-client`, installed with `npm install openid-client`.

```javascript
import { discovery, generators, codePkce } from "openid-client";

const issuer = new URL(process.env.OIDC_ISSUER);
const client = await discovery(issuer, process.env.OIDC_CLIENT_ID, {
  client_secret: process.env.OIDC_CLIENT_SECRET,
  redirect_uris: [process.env.OIDC_REDIRECT_URI],
});
const state = generators.state();
const nonce = generators.nonce();
const verifier = generators.codeVerifier();
const challenge = generators.codeChallenge(verifier);

const url = client.authorizationUrl({
  scope: "openid", state, nonce,
  code_challenge: challenge,
  code_challenge_method: "S256",
});

const params = client.callbackParams(req);
const tokens = await client.callback(
  process.env.OIDC_REDIRECT_URI,
  params,
  { state, nonce, code_verifier: verifier }
);
console.log(tokens.claims().sub);
```

The library generates the random values, builds the URL, and validates state, nonce, and PKCE during `callback`. Expected output is the subject value. A thrown error means a check failed. Security considerations: store the generated values in the server-side session between the two requests. Limitations: library APIs vary by version; pin the dependency. Testing mirrors the Python case.

## Error Handling and User Experience

A failed login must fail closed. Clear the per-request records on failure so that the same values cannot be reused. Show a generic message to the user and log the specific reason with only non-secret identifiers. Do not include the code, verifier, or token in the log.

A callback that arrives without state, with an unexpected state, or with a provider error parameter should stop immediately. A token endpoint failure should be logged with the HTTP status but not the request body if the body might contain credentials. Validation failures should map to a generic sign-in failure for the user.

## PKCE Internals

PKCE protects the authorization code. The client creates a verifier with at least 256 bits of entropy from an approved character set. For the S256 method it computes the challenge by hashing the verifier with SHA-256 and encoding the result with base64url without padding. The challenge goes in the authorization request; the verifier goes in the token request.

The provider stores the challenge with the code. At exchange time it computes the hash of the submitted verifier and compares. An attacker who intercepts the code in the browser has no verifier, so the exchange fails. Even if the attacker knows the client identifier and secret for a public client, there is no secret to steal.

RFC 9700 requires public clients to use PKCE and recommends it for confidential clients. It also requires authorization servers to support PKCE and to mitigate downgrade attacks. A client must send `code_challenge_method=S256` explicitly and must reject a flow that attempts to fall back to plain.

A subtle error is regenerating the verifier at the callback instead of reusing the stored one. The verifier must be created before the redirect and kept in the session. Another error is truncating the verifier below the minimum length. Use the generator supplied by your library or a standard random token function with sufficient bytes.

## Client Authentication at the Token Endpoint

A confidential client authenticates when it exchanges a code. The simplest method is HTTP Basic authentication with the client identifier and secret, or the equivalent form parameters shown in the Python example. A stronger method is private key JWT, where the client signs a short assertion with its own key. Choose the method supported by the provider and store credentials in a secret manager.

A public client has no secret. It authenticates by proving possession of the PKCE verifier. Never embed a client secret in a mobile or browser application; it can be extracted from the binary or the script. RFC 9700 is explicit about this distinction.

The client secret must not appear in logs or URLs. Configure the HTTP client to redact authorization headers. If a secret is exposed, rotate it at the provider and update the deployment configuration.

## Request Parameter Reference

The authorization request carries several parameters. Understanding each one helps when diagnosing a failed login.

`response_type=code` selects the authorization code flow. `client_id` identifies the registered client. `redirect_uri` must match the registered value exactly. `scope` must include `openid` for an OIDC login and may include `profile` or `email`. `state` carries the CSRF value. `nonce` carries the token binding value. `code_challenge` and `code_challenge_method` carry PKCE data. `prompt`, `max_age`, and `acr_values` request specific authentication behaviour.

The token request carries `grant_type=authorization_code`, the `code`, the exact same `redirect_uri`, and the `code_verifier`. A mismatch in the redirect address between the two requests is a common error and a security control at the same time. The provider must reject the exchange if the two values differ.

## Lab: Walking Through the Flow

Purpose: observe the complete login with a local provider and synthetic identities. Prerequisites: a running local provider, a registered confidential client, and the Python code above. Use the synthetic users `alice-test` and `bob-test`.

Configure `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_REDIRECT_URI`, and `OIDC_CLIENT_SECRET` from the lab configuration. Call `start_login` with a synthetic session identifier and open the returned URL in a browser. Sign in as `alice-test`. The browser returns to the redirect address with a code and state. Call `handle_callback` with those values.

Expected output format is a claims dictionary containing the synthetic subject and a tokens dictionary. Record the `alg` and `kid` from the ID token header. Repeat the callback with the same code and confirm that the provider rejects it as single-use. Repeat with a different state and confirm the local state check rejects it.

Error handling: an invalid client error means the secret or identifier is wrong. An invalid grant error often means the code was reused or the verifier does not match. Security considerations: keep all values synthetic and delete the token variables after the exercise. Limitations: the lab uses plain HTTP; add TLS in a deployment that resembles production.

## Testing Checklist

A login test suite should cover eight cases. A complete flow succeeds. A callback with the wrong state fails. A callback with no state fails. A code exchanged with the wrong verifier fails. A code exchanged with a different redirect address fails. A reused code fails. A token with the wrong nonce fails. A token from another client fails at audience validation.

Assert the failure reason in each case. Run two logins concurrently to confirm that per-request values are isolated. Repeat after upgrading the client library, because defaults for PKCE and state handling have changed between versions.

## Session Binding During Login

The per-request values must survive the redirect without being exposed. Store them in a server-side record keyed by the pre-login session identifier. The browser carries only an `HttpOnly` cookie with that identifier. When the callback arrives, look up the record, consume it, and later regenerate the session identifier when creating the authenticated session.

Concurrency requires care. If a user opens two tabs and starts two logins, the second request must not overwrite the first record. Use a flow identifier in the redirect state, or store a list of pending flows keyed by the browser session. Each flow then has its own state, nonce, and verifier.

Set a short expiry on pending flows. An abandoned login should leave no usable values behind. A five-minute lifetime is usually enough for an interactive login and limits the window for an attacker who obtains a session cookie.

## Hybrid and Legacy Flows

The hybrid flow returns an authorization code and some tokens from the authorization endpoint. It requires additional checks such as `c_hash` and `at_hash` and is more complex than the code flow. Unless a deployment profile requires it, use the code flow with PKCE.

The implicit flow returns tokens directly in the browser fragment and is described as legacy in current guidance. RFC 9700 states that the implicit grant should not be used. If you encounter an existing implicit client, plan a migration to the code flow with PKCE rather than adding more checks to the old flow.

The resource owner password grant is also forbidden by current best practice. It handles the user's password directly in the client and cannot support modern multi-factor methods well. [[17-Implicit-Flow-Legacy-Status]] and `OAuth2/30-RFC-9700-OAuth-Security-BCP.md` explain the status of these grants.

## Operational Logging

Log the start and completion of each login with a flow identifier, the issuer, the client identifier, and the outcome. Do not log the state, nonce, verifier, code, or token values. A rejection reason such as state mismatch is safe and useful.

Track the rate of failures by reason. A rise in state mismatches suggests a browser or proxy issue, or an attack. A rise in PKCE failures suggests a client version mismatch or an active code interception attempt. Alert on a sudden change rather than on a fixed threshold that depends on deployment size.

During troubleshooting, a developer may be tempted to log the authorization URL. That URL contains state, nonce, and challenge. Log only the parameter names and the flow identifier. If the challenge is needed for diagnosis, record a hash of it rather than the value.

## Security Analysis of the Flow

The login flow crosses several trust boundaries. The browser moves from the application to the provider and back, carrying values that must not be changed. The token endpoint call moves from the application to the provider over a direct connection, carrying the code and the PKCE verifier. The ID token moves back over that connection and must be validated before it is trusted.

The assets are the per-request values and the resulting session. State and nonce are secret until the response arrives. The verifier is secret until the exchange. The code is a bearer credential for a few minutes. The ID token is a proof of authentication that can be replayed if the nonce check is weak.

The main threats are code interception, response injection, token substitution, and session fixation. PKCE addresses interception. State addresses injection. Nonce addresses substitution. Session identifier regeneration addresses fixation. Each control covers a different entry point, so removing one leaves a real gap even if the others remain.

Residual risk includes a compromised provider, a compromised browser, and leaked client credentials. These cannot be eliminated by flow design alone. Short token lifetimes, careful cookie handling, and monitoring limit the damage.

## Client Registration Prerequisites

Before the flow works, the client must be registered with the provider. Registration supplies the client identifier, one or more exact redirect addresses, allowed grant types, and the client authentication method. For a confidential client, the secret or private key is issued at registration and stored in a secret manager.

The redirect address used in code must equal a registered value exactly. This includes scheme, host, port, path, and trailing slash. A development client should use a local address reserved for the lab, and a production client should use HTTPS. Do not use a wildcard redirect address.

Request only the scopes the application needs. `openid` is required for an OIDC login. Add `profile` or `email` when the application has a real use for those attributes. Narrow scopes reduce the data exposed by a token leak.

## Common Mistakes

The first mistake is omitting PKCE. The second is using the plain PKCE method. The third is generating state or nonce from a counter. The fourth is accepting a redirect address that only partially matches the registered value.

The fifth mistake is exchanging the code before checking state. The sixth is skipping ID token validation because the code exchange succeeded. The seventh is reusing the same session record for several concurrent logins. Each mistake creates a path for code injection, replay, or token substitution.

### Callback Validation Order

The callback is the most sensitive handler in the application. Its order of operations matters. Look up the flow record first. Check expiry. Compare state. Compare the returned issuer when available. Only then exchange the code. After the exchange, validate the ID token, compare the nonce, consume the flow record, and create the session.

Reversing two steps creates real weaknesses. Exchanging the code before checking state lets an attacker trigger a token request with a code from another flow. Creating the session before nonce validation lets a token substitution become an authenticated user. Consuming the record after the session is created leaves no way to roll back safely.

A callback that arrives with an error parameter should still look up the flow record. If the state matches, the flow was genuine and the user may have declined consent. Show a clear message and discard the record. If the state does not match, ignore the request.

### Token Handling After Exchange

The token endpoint returns an ID token, an access token, and often a refresh token. Each has a different purpose. Validate the ID token before any user-facing decision. Keep the access token in a server-side store if the application calls APIs. Store the refresh token only if the application needs long-lived access and can protect it.

Do not return any token to the browser in a cookie or a response body. A token in the browser is available to script and to any extension with page access. The browser needs only the application session cookie created after validation.

A refresh token for a public client must be sender-constrained or rotated under RFC 9700. For a confidential client, the provider may still rotate it. Handle rotation by storing the replacement immediately and by revoking the chain when reuse is detected.

### Consent Declined and Provider Errors

A user may decline the consent screen. The provider then redirects with an error parameter instead of a code. The application should treat that as a normal outcome, clear the pending flow, and show a message that explains which permissions are needed. It should not retry automatically; that would present the consent screen again and frustrate the user.

Provider errors such as temporary unavailability should be logged with a flow identifier. Do not include the full callback URL, which may contain a code. A generic failure page is appropriate, with a retry link that starts a fresh flow.

### Concurrency and Multiple Tabs

Two tabs may start two flows at the same time. A store keyed by user rather than by flow will overwrite one record. The second login then fails with a state mismatch. Key records by state or by a dedicated flow identifier embedded in the state value.

When one flow completes, leave the other untouched. If the two flows belong to different users, both may legitimately complete. The application session created by the second should replace the first, and the cookie identifier must be regenerated.

### Evidence and Testing Notes

All output described in this note is illustrative. No live flow was executed while writing it. The code is `NOT_TESTED`. Record your own observations with the provider version and synthetic usernames, and keep codes and tokens out of the report.

## Summary

The authorization code flow with PKCE is the current recommended login. Create state, nonce, and a verifier before redirecting, store them in the browser session, send only the S256 challenge, check state and issuer on return, exchange the code with the verifier, and validate the ID token before creating a local session. Use maintained libraries to generate values and perform checks, and fail closed on every mismatch.

## References

- [OpenID Connect Core 1.0, Section 3.1](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 7636: Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [openid-client documentation](https://github.com/panva/openid-client) — Panva. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
