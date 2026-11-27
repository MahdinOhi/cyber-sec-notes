---
title: Authorization Code with PKCE Flow
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - pkce
  - authorization-code
  - implementation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Authorization Code with PKCE Flow

> [!info]+ Key idea
>
> The authorization code flow with PKCE is the default OAuth 2.0 flow for interactive clients. The client creates a secret verifier, sends only its S256 challenge, and proves possession of the verifier when exchanging the code. RFC 9700 requires it for public clients and recommends it for confidential clients.

## 1. Introduction

The authorization code flow separates user authentication from token issuance. The user authenticates at the authorization server, which issues a code to the client through the browser. The client exchanges the code at the token endpoint over a server-to-server channel. PKCE adds a binding between the code and the client instance that started the flow.

PKCE stands for Proof Key for Code Exchange (RFC 7636). Without it, an attacker who intercepts a code can exchange it. With it, the attacker also needs the verifier, which never leaves the client.

## 2. Steps

1. The client generates a random verifier of 43 to 128 unreserved characters.
2. The client computes the S256 challenge: Base64url(SHA256(ASCII(verifier))).
3. The client creates state, stores both values in a pending transaction, and redirects the browser with `code_challenge`, `code_challenge_method=S256`, `state`, and an exact `redirect_uri`.
4. The authorization server authenticates the user and optionally asks for consent.
5. The server issues a code and redirects with `code` and `state`.
6. The client checks state against the pending transaction.
7. The client posts the code, exact redirect URI, verifier, and any client authentication to the token endpoint.
8. The server verifies the challenge, issues tokens, and marks the code used.

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Browser
    participant A as Authorization server

    C->>C: Generate verifier challenge and state
    C->>B: Redirect with challenge and state
    B->>A: Authorization request
    A->>B: Code and state
    B->>C: Callback
    C->>C: Validate state
    C->>A: Token request with verifier
    A->>C: Access and refresh tokens
```

The diagram shows the two channels. The code travels through the browser; the verifier travels directly from client to server. An attacker with only browser access lacks the verifier.

## 3. Implementation in Flask

```python
import os
import secrets
import hashlib
import base64
from flask import Flask, redirect, request, session
from authlib.integrations.flask_client import OAuth

app = Flask(__name__)
app.secret_key = os.environ["LAB_FLASK_SECRET"]
oauth = OAuth(app)
oauth.register(
    name="lab",
    client_id=os.environ["OAUTH_CLIENT_ID"],
    client_secret=os.environ.get("OAUTH_CLIENT_SECRET"),
    server_metadata_url=os.environ["OAUTH_METADATA_URL"],
)


def make_pkce():
    verifier = secrets.token_urlsafe(48)
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()
    return verifier, challenge


@app.route("/login")
def login():
    verifier, challenge = make_pkce()
    state = secrets.token_urlsafe(32)
    session.update(verifier=verifier, state=state)
    return oauth.lab.authorize_redirect(
        "http://localhost:9000/oauth/callback",
        state=state,
        code_challenge=challenge,
        code_challenge_method="S256",
    )


@app.route("/oauth/callback")
def callback():
    if request.args.get("state") != session.pop("state", None):
        return "state mismatch", 400
    token = oauth.lab.authorize_access_token(code_verifier=session.pop("verifier"))
    session["token"] = token
    return "Authorization complete"
```

Explanation: the verifier stays in the server-side session. The challenge is sent in the authorization request. Authlib uses the stored verifier during exchange. Dependencies: Flask 3.x, Authlib 1.x. Install with `pip install flask authlib`. This code is `NOT_TESTED` here.

## 4. Security analysis

| Control | Attack prevented |
|---|---|
| S256 challenge | Code interception by a network attacker |
| State | Code injection and login CSRF |
| Exact redirect URI | Delivery to attacker-controlled endpoint |
| Client authentication | Client impersonation at token endpoint |
| Single-use code | Replay |

RFC 9700 requires servers to support PKCE and mitigate downgrade. Plain method exposes the verifier in the challenge; use S256 only. See [[15-PKCE]].

## 5. Background and current guidance

RFC 6749 defined the authorization code grant in 2012. PKCE was added in RFC 7636 in 2015, originally for public clients such as mobile applications. RFC 9700 (BCP 240, January 2025) established the authorization code grant with PKCE as the default interactive flow, requires PKCE for public clients, recommends it for confidential clients, and requires downgrade mitigation. See [[30-RFC-9700-OAuth-Security-BCP]].

> [!warning]+ Do not build an authorization server from scratch
>
> Use a maintained product such as Keycloak, ORY Hydra, or a managed provider. The client code here is an integration pattern, not a complete server.

## 6. Transaction record design

A robust client stores a pending transaction containing state, verifier, expected issuer, exact redirect URI, client identifier, and expiry. Key the record by state. On callback, look up the record, check expiry, remove it, validate issuer when present, and exchange the code using the stored verifier.

A single global slot breaks when a user opens two tabs. Use a collection. Expire entries after ten minutes and clean them up periodically. Do not store the verifier in browser-readable storage. For multi-provider clients, include the provider identifier in the record. See [[27-Mix-Up-Attacks]].

## 7. Validation checklist

1. Is the verifier generated with a secure random source?
2. Is the challenge computed with SHA-256 and base64url without padding?
3. Does every request carry state bound to the transaction?
4. Is the redirect URI a fixed configured value?
5. Does the client use S256 and reject plain?
6. Is the verifier stored server-side?
7. Does the callback validate state before exchange?
8. Is the code single use at the server?
9. Does a confidential client authenticate at the token endpoint?
10. Does the client persist any new refresh token immediately?

A "no" on items 1, 3, or 5 should block deployment.

## 8. Common errors

- Using the same verifier for multiple flows.
- Sending the verifier in the authorization request.
- Omitting `code_challenge_method=S256`.
- Storing the verifier in a browser-readable cookie.
- Ignoring a new refresh token in the response.

## 9. Summary

Generate a random verifier, send its S256 challenge, validate state on callback, and exchange the code with the verifier. Combine with exact redirect URI matching and client authentication. This is the default interactive OAuth flow under current guidance.

## 8. Worked example of code interception

The following lab uses synthetic accounts and a local server.

Setup: a public client uses the authorization code flow without PKCE in a deliberately weakened configuration.

Step 1: the attacker observes the authorization code in the callback URL, for example through a browser extension or a shared device.

Step 2: the attacker calls the token endpoint with that code and the public client identifier. Without PKCE, no verifier is required, so a token is issued.

Step 3: enable PKCE. The attacker repeats step 1 and obtains the code. The token request without the verifier is rejected because the code was bound to the challenge created by the legitimate client.

Step 4: attempt PKCE downgrade by sending `code_challenge_method=plain`. Under current policy the server rejects it.

Record status codes and error categories only. Do not record real tokens. Related exercises are in [[PKCE-Flow-Lab]].

## 9. Transaction record design

A robust client stores a pending transaction containing state, verifier, expected issuer, exact redirect URI, client identifier, and expiry. Key the record by state. On callback, look up the record, check expiry, remove it, validate issuer when present, and exchange the code using the stored verifier.

A single global slot breaks when a user opens two tabs. Use a collection. Expire entries after ten minutes and clean them up periodically. Do not store the verifier in browser-readable storage.

For multi-provider clients, include the provider identifier in the record and never derive it from the callback URL. See [[27-Mix-Up-Attacks]].

## 10. PKCE challenge computation in detail

The verifier is a random string of 43 to 128 unreserved characters: letters, digits, hyphen, period, underscore, and tilde. A common generator produces 32 or 48 random bytes and encodes them with base64url. The resulting string satisfies the length rule.

The challenge is `BASE64URL(SHA256(ASCII(verifier)))`. Base64url omits padding. An implementation that includes padding or uses standard Base64 with plus and slash characters produces a different string and fails verification.

The `plain` method sends the verifier itself as the challenge. It is retained in RFC 7636 for compatibility but exposes the secret to anyone who can read the authorization request. S256 is the only method that does not expose the verifier. RFC 9700 requires servers to support PKCE and mitigate downgrade.

## 11. Client authentication during exchange

A confidential client authenticates at the token endpoint in addition to presenting the verifier. The verifier binds the code to the client instance; client authentication proves the client's registered identity. Both are useful.

A public client sends only its client identifier and the verifier. It must not hold a static secret. If a browser application contains a client secret in JavaScript, it is a public client in practice and should be reclassified. See [[22-Client-Authentication]].

## 12. Error handling in the exchange

The token endpoint may return `invalid_grant` for an expired code, a spent code, a wrong redirect URI, or a failed PKCE check. Returning one generic error is intentional; distinguishing the reasons would help an attacker probe the system.

The client should treat `invalid_grant` as a transaction failure. It should clear the pending record, drop any partially stored state, and offer the user a fresh sign-in. Retrying the same code cannot succeed because codes are single use.

A network timeout is different. The code may still be valid, but the client does not know whether the server issued tokens. The safest behaviour is to discard the code and start a new flow rather than risk confusing two transactions.

## 13. Background and current guidance

RFC 6749 defined the authorization code grant in 2012. PKCE was added in RFC 7636 in 2015, originally for public clients such as mobile applications. RFC 9700 (BCP 240, January 2025) established the authorization code grant with PKCE as the default interactive flow, requires PKCE for public clients, recommends it for confidential clients, and requires downgrade mitigation. The implicit grant SHOULD NOT be used and ROPC MUST NOT be used. See [[30-RFC-9700-OAuth-Security-BCP]].

> [!warning]+ Do not build an authorization server from scratch
>
> Use a maintained product such as Keycloak, ORY Hydra, or a managed provider. The client code here is an integration pattern, not a complete server.

## 14. Validation checklist

1. Is the verifier generated with a secure random source?
2. Is the challenge computed with SHA-256 and base64url without padding?
3. Does every request carry state bound to the transaction?
4. Is the redirect URI a fixed configured value?
5. Does the client use S256 and reject plain?
6. Is the verifier stored server-side?
7. Does the callback validate state before exchange?
8. Is the code single use at the server?
9. Does a confidential client authenticate at the token endpoint?
10. Does the client persist any new refresh token immediately?

A "no" on items 1, 3, or 5 should block deployment.

## 15. Testing the flow in a lab

- Confirm the authorization request contains an S256 challenge and random state.
- Confirm the callback contains the same state.
- Confirm a token request without the verifier fails.
- Confirm a wrong verifier fails.
- Confirm a replayed code fails.
- Confirm a state mismatch produces no token request.
- Confirm a new refresh token is stored.

Record result categories only. These are `NOT_TESTED` procedures here.

## 16. Common errors

- Using the same verifier for multiple flows.
- Sending the verifier in the authorization request.
- Omitting `code_challenge_method=S256`.
- Storing the verifier in a browser-readable cookie.
- Ignoring a new refresh token in the response.

## 17. Summary

Generate a random verifier, send its S256 challenge, validate state on callback, and exchange the code with the verifier. Combine with exact redirect URI matching and client authentication. This is the default interactive OAuth flow under current guidance.

## 12. Detailed flow walkthrough with requests

The authorization request carries several parameters that must be correct. A concrete example:

```http
GET /authorize?response_type=code
    &client_id=lab-web-client
    &redirect_uri=https%3A%2F%2Fapp.example.test%2Foauth%2Fcallback
    &scope=read%3Aprofile
    &state=x9F2sK0pR8vT4wQ1mZ7cN6aE3bD5hJ1
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256 HTTP/1.1
Host: as.example.test
```

Explanation: `response_type=code` selects the authorization code grant. `redirect_uri` is percent-encoded and matches a registered string exactly. `state` is random. `code_challenge` is the S256 digest. `code_challenge_method` declares S256.

The callback returns a code and the same state. The token request then carries the verifier:

```http
POST /token HTTP/1.1
Host: as.example.test
Authorization: Basic bGFiLXdlYi1jbGllbnQ6c2VjcmV0LXZhbHVlLWZyb20tc2VjcmV0LXN0b3Jl
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&code=8xLOxBtZp8
&redirect_uri=https%3A%2F%2Fapp.example.test%2Foauth%2Fcallback
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

Explanation: the redirect URI is repeated exactly. The verifier satisfies the challenge. The Basic header authenticates the confidential client. A public client omits the header but still sends the verifier.

## 13. Verification steps for a reviewer

A reviewer can verify the flow without reading every line of code.

1. Capture the authorization request and confirm S256, random state, and exact redirect URI.
2. Confirm the client stores the verifier in a server-side session or protected store.
3. Capture the callback and confirm the returned state equals the stored value.
4. Confirm the token request contains the verifier and, for a confidential client, the authentication header.
5. Attempt the same code twice and confirm the second attempt fails.
6. Attempt a code injection into a fresh session and confirm state rejection.

Record status codes and categories only. These are `NOT_TESTED` procedures here; see [[PKCE-Flow-Lab]].

## 14. Failure modes and recovery

If the token endpoint is unreachable after the callback, the client does not know whether a token was issued. The code may still be valid. The safest recovery is to discard the code and start a new flow. Retrying the same code risks confusion if the first request succeeded but the response was lost.

If state validation fails, the client should discard the pending transaction and show a generic error. It should not attempt to exchange the code. A failed callback is a security event worth logging with a token digest and a coarse network location.

If the authorization server returns `invalid_grant`, the code is expired, spent, or bound to a different verifier or redirect URI. The client cannot repair the transaction and must start again.

## 15. Advanced considerations for browser clients

A single-page application has no server-side session. It generates state and a verifier with the Web Crypto API and keeps them in memory. A maintained library such as `oidc-client-ts` handles this. Do not place the verifier in `localStorage`, where any script on the origin can read it.

Browser clients must avoid third-party scripts on the callback page. A script loaded from another origin can read the URL, including the code and state. Set a restrictive Referrer-Policy so the callback URL is not sent to third parties.

Silent renewal in an iframe still needs state and PKCE. Frame the callback only from expected origins and set a Content-Security-Policy with frame-ancestors. Check current browser behaviour for third-party cookies, because it changes frequently.

## 16. Summary

Generate a random verifier, send its S256 challenge, validate state on callback, and exchange the code with the verifier. Combine with exact redirect URI matching and client authentication. This is the default interactive OAuth flow under current guidance.

## 14. Verification matrix

| Check | Expected result | Failure meaning |
|---|---|---|
| Authorization request has S256 challenge | Yes | Weak method or missing PKCE |
| Verifier stored server-side | Yes | Verifier exposed to scripts |
| Callback with correct state | Accepted | Baseline works |
| Callback with wrong state | Rejected before exchange | State check missing |
| Token request without verifier | Rejected | PKCE not enforced |
| Replayed code | Rejected | Code not single use |
| Wrong redirect URI | Rejected | Exact matching missing |
| New refresh token stored | Yes | Rotation will fail |

Record result categories only. These are `NOT_TESTED` procedures here; see [[PKCE-Flow-Lab]].

## 15. Case study: the two-tab failure

A user opens two tabs to sign in. Each tab generates a state value and a verifier. The client stores a single `oauth_state` value in the session. The second tab overwrites the first. When the first callback arrives, state does not match and the user sees an error. The fix is to store a collection of pending transactions keyed by state. Each callback removes its own entry. Expire entries after ten minutes.

## 16. Case study: the verifier in browser storage

A single-page application stores the PKCE verifier in `localStorage`. A third-party analytics script loaded on the callback page reads it and the authorization code. Both leave the browser. The fix is to keep the verifier in memory, use a maintained client library, avoid third-party scripts on the callback page, and set a restrictive Referrer-Policy.

## 17. Case study: the downgrade attempt

An attacker modifies the authorization request to use `code_challenge_method=plain`, which exposes the verifier in the challenge. A permissive server accepts it. The fix is to configure S256 as the only accepted method and to reject requests that omit the challenge. RFC 9700 requires servers to support PKCE and mitigate downgrade.

## 18. Operational playbook

Log failed callbacks with a state digest, a timestamp, and a coarse network location. Do not log the code. A rising rate of state mismatches suggests automated probing. Alert on statistical change rather than single events.

Coordinate token exchange errors carefully. A timeout leaves the client unsure whether a token was issued. Discard the code and start a new flow rather than risk a confused transaction. A `invalid_grant` response cannot be repaired; the code is expired, spent, or bound to different parameters.

## 19. Summary

Generate a random verifier, send its S256 challenge, validate state on callback, and exchange the code with the verifier. Combine with exact redirect URI matching and client authentication. This is the default interactive OAuth flow under current guidance.

## 20. Threat model of the flow

A STRIDE-style view clarifies what each control contributes.

Spoofing: state prevents an attacker from injecting a response into a victim's session. Client authentication prevents an impersonator at the token endpoint. Tampering: PKCE prevents modification of the code exchange by a party without the verifier. Repudiation: transaction logs with state digests and timestamps support investigation. Information disclosure: the code appears in the callback URL; exact redirect matching and Referrer-Policy limit where it goes. Denial of service: pending transaction records must expire, or an attacker can grow them without bound. Elevation of privilege: a code bound to a different scope is rejected by scope checks at the API.

No single control covers all categories. The flow is secure because the controls overlap.

## 21. Advanced browser patterns

A single-page application that uses PKCE must keep the verifier in memory. The Web Crypto API can generate the verifier and compute the digest. A maintained library such as `oidc-client-ts` handles the details, including the callback parsing and the token request.

Silent renewal in a hidden iframe still requires state and PKCE. Set Content-Security-Policy frame-ancestors to allow only the expected origins. Check current browser behaviour for third-party cookies before relying on silent renewal, because browser policies change.

Cross-origin requests from the application to the token endpoint require CORS configuration at the authorization server. Restrict allowed origins to registered client origins. A wildcard origin would let any site perform the exchange.

## 22. Practice questions with answers

Question one: why is the verifier never sent in the authorization request? Answer: it would be exposed in browser history, logs, and referrers. Only the S256 challenge travels; the verifier stays in the client and is sent directly to the token endpoint over TLS.

Question two: what does state add that PKCE does not? Answer: state binds the response to the browser transaction that started it. PKCE binds the code exchange to the client instance. An attacker with a code but no matching state cannot inject a response into a victim's session.

Question three: why must codes be single use? Answer: a reusable code can be replayed by an attacker who intercepted it. Single use also makes reuse detection possible: a second presentation is a security event.

Question four: what happens if a client ignores a new refresh token in the token response? Answer: it keeps presenting the old token, which rotation has already spent. The next refresh triggers reuse detection and revokes the family. Persist the replacement immediately.

## 23. Final review checklist

1. Generate a fresh 43 to 128 character verifier per flow with a secure random source.
2. Compute the challenge as base64url SHA-256 without padding.
3. Store verifier and state in a pending transaction bound to the browser session.
4. Send an exact registered redirect URI in both authorization and token requests.
5. Validate state before any token exchange.
6. Check the issuer parameter when the provider supports it.
7. Require the verifier at the token endpoint and authenticate confidential clients.
8. Persist any replacement refresh token immediately.
9. Expire pending transactions after ten minutes and clean them up.
10. Log failures with state digests and coarse location, never raw codes.
11. Test code replay, state mismatch, wrong verifier, and PKCE downgrade in a lab.
12. Confirm no third-party scripts run on the callback page.

A failure on items 1, 3, 5, or 7 should block deployment.

## References

- [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [Authlib Documentation](https://docs.authlib.org/en/latest/) — Authlib project. Accessed 2026-11-27.
- [RFC 9207 — Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
