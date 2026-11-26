---
title: PKCE
aliases:
  - Proof Key for Code Exchange
  - PKCE Extension
tags:
  - web-security
  - authentication
  - oauth
  - pkce
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# PKCE

> [!info]+ Key idea
>
> PKCE, Proof Key for Code Exchange, binds an authorization code to the specific client instance that requested it. The client proves it started the flow by presenting a secret verifier that was never sent through the browser, so an attacker who intercepts the code cannot redeem it.

## 1. Fundamentals

### 1.1 The problem PKCE solves

Public clients cannot keep a secret. A single-page app ships its JavaScript to every browser. A mobile app can be decompiled. An attacker can extract any client secret embedded in such an app. Without PKCE, an attacker who steals an authorization code from the browser redirect can exchange it at the token endpoint, because there is no reliable way for the authorization server to tell the real client from the attacker.

PKCE was created by the IETF and published as RFC 7636 in September 2015. It is pronounced "pixy". The name literally describes the mechanism: a key is proven during the code exchange.

### 1.2 The core idea in one paragraph

Before starting the flow, the client generates a random string called the code verifier. It derives a code challenge from the verifier, usually by hashing it with SHA-256. It sends only the challenge in the authorization request. The browser and any observer see the challenge but not the verifier. When the client later redeems the code at the token endpoint, it sends the original verifier. The server hashes the verifier and compares it with the stored challenge. Only the client that created the verifier can pass this check.

### 1.3 When PKCE is required

- Public clients: always required. RFC 7636 was written for them, and RFC 8252 requires it for native apps.
- Confidential clients: strongly recommended by current best practice. Even a server that has a secret gains protection against code interception.
- OpenID Connect clients: used together with the `nonce` value. See [[State-and-Nonce]].

### 1.4 Terminology

- Code verifier: a high-entropy random string created by the client and kept secret.
- Code challenge: a transformed value derived from the verifier and sent in the authorization request.
- Transformation method: `S256` means base64url encoded SHA-256 digest. The older `plain` method sends the verifier itself and must not be used.
- Base64url encoding: a URL-safe variant of base64 that replaces `+` with `-`, `/` with `_`, and drops padding.

## 2. Architecture and Technical Internals

### 2.1 The two PKCE values

The verifier must be unpredictable. RFC 7636 requires 43 to 128 characters drawn from the unreserved set: letters, digits, hyphen, period, underscore, and tilde. A common implementation generates 32 random bytes and base64url encodes them, producing 43 characters.

The challenge for `S256` is computed as follows:

```text
code_challenge = base64url(SHA256(ASCII(code_verifier)))
```

The `plain` method sets the challenge equal to the verifier. It exists for clients that cannot perform SHA-256, but it offers much weaker protection because the challenge is the secret. Modern guidance requires `S256`.

### 2.2 Where each value travels

The following diagram shows that the verifier never enters the browser-facing request.

```mermaid
flowchart LR
  C["Client Generates Verifier"] --> H["Client Hashes to Challenge"]
  H --> A["Authorization Request with Challenge through Browser"]
  A --> S["Authorization Server Stores Challenge with Code"]
  S --> B["Browser Redirect with Code"]
  B --> C
  C --> T["Token Request with Verifier on Back Channel"]
  T --> S
  S --> V["Server Hashes Verifier and Compares"]
```

The challenge travels through the browser. The verifier travels only on the back channel. An observer of the browser sees the challenge and the code but cannot compute the verifier from the challenge because SHA-256 is one way.

### 2.3 Request and response details

Authorization request with PKCE:

```http
GET /authorize?response_type=code&
client_id=demo-client&
redirect_uri=http%3A%2F%2F127.0.0.1%3A8000%2Fcallback&
scope=openid%20profile&
state=random-state&
code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM&
code_challenge_method=S256 HTTP/1.1
Host: auth.localhost
```

Token request with the verifier:

```http
POST /token HTTP/1.1
Host: auth.localhost
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=EXAMPLE-CODE&
redirect_uri=http%3A%2F%2F127.0.0.1%3A8000%2Fcallback&
client_id=demo-client&
code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

The challenge value shown is the example from RFC 7636. The verifier shown is the matching example from that RFC. They are illustrative and must not be reused in a real deployment.

### 2.4 Server-side validation steps

The authorization server performs these checks at the token endpoint.

1. Confirm the code is valid, unexpired, and unused.
2. Confirm the client ID matches the client to which the code was issued.
3. Confirm the redirect URI matches the one in the original request.
4. Compute the SHA-256 digest of the submitted verifier and base64url encode it.
5. Compare the result with the stored challenge using a constant-time comparison.
6. Only then issue the token.

If the client is confidential, the server also authenticates it. PKCE does not replace client authentication; it adds a per-request proof.

### 2.5 State and PKCE are different controls

Readers often confuse the two.

| Value | Purpose | Bound to | Threat stopped |
|---|---|---|---|
| `state` | CSRF protection | Browser session | Login cross-site request forgery |
| PKCE verifier | Proof of client origin | Client instance that started the flow | Authorization code interception |

Both are required. State stops an attacker from injecting a code into the victim's browser. PKCE stops an attacker who reads a code from redeeming it. See [[State-and-Nonce]].

## 3. Security Analysis

### 3.1 Code interception threat

An attacker may read the redirect URL through browser history, a malicious extension, a referrer header, or a competing mobile app registered for the same custom URL scheme. Without PKCE the attacker redeems the code. With PKCE the attacker lacks the verifier, so the token request fails. This is the central security claim of RFC 7636.

### 3.2 Weak verifiers

If the verifier has low entropy, an attacker can brute force it by computing candidate hashes. The RFC minimum of 43 characters from the unreserved set gives roughly 256 bits of entropy when generated randomly. A common mistake is to use a predictable value such as a timestamp or a user ID. That reduces the protection to zero.

### 3.3 The plain method

The `plain` method sends the verifier as the challenge. Anyone who reads the authorization request then knows the verifier and can redeem a stolen code. The method was included for compatibility but should never be used. Best practice requires `S256`, and a server should reject requests that ask for `plain`.

### 3.4 Downgrade attempts

An attacker might try to remove the PKCE parameters from a request or change the method. The server must require PKCE when the client is registered as a public client, and it must reject a token request that lacks a verifier when a challenge was stored. If PKCE is optional, an attacker can simply omit it from the authorization request. Modern guidance makes it mandatory.

### 3.5 Impact and detection

Failure of PKCE leads to code interception and token theft, and therefore to unauthorized access within the token scope. Defenders can detect problems by alerting on token requests with missing verifiers, on verifier mismatches, and on many failed exchanges from one client. A verifier mismatch may be an attack or a client bug, so logs should include the client ID and a request identifier but never the verifier itself.

### 3.6 Limitations

PKCE does not protect against a fully compromised client device, because malware on the device can read the verifier from memory. It does not protect the access token after it is issued. It does not provide identity. It only binds the code to the client instance that began the flow.

## 4. Practical Implementation

### 4.1 Generating the verifier and challenge in JavaScript

The following browser code uses the Web Crypto API. It is intended for a local lab.

```javascript
function randomVerifier() {
  const bytes = new Uint8Array(32);
  crypto.getRandomValues(bytes);
  return base64UrlEncode(bytes);
}

function base64UrlEncode(bytes) {
  let binary = "";
  for (const b of bytes) binary += String.fromCharCode(b);
  return btoa(binary).replace(/\+/g, "-").replace(/\//g, "_").replace(/=+$/, "");
}

async function makeChallenge(verifier) {
  const digest = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(verifier));
  return base64UrlEncode(new Uint8Array(digest));
}
```

Explanation: `randomVerifier` uses `crypto.getRandomValues`, which is a cryptographically secure random source. `base64UrlEncode` converts bytes to the URL-safe form required by RFC 7636. `makeChallenge` hashes the verifier with SHA-256. Expected output is a 43-character challenge string. A common error is to use `Math.random`, which is not secure, or to forget base64url encoding and send standard base64 with padding.

### 4.2 Generating the same values in Python

```python
import base64
import hashlib
import secrets

def make_pkce():
    verifier = base64.urlsafe_b64encode(secrets.token_bytes(32)).rstrip(b"=").decode()
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()
    return verifier, challenge
```

Explanation: `secrets.token_bytes` gives secure randomness. `urlsafe_b64encode` with padding removed produces the base64url form. `hashlib.sha256` performs the required hash. The function returns both values so the caller can store the verifier and send the challenge. Expected output is a pair of 43-character strings. A common error is to hash the base64 encoded verifier rather than its ASCII characters.

### 4.3 Vulnerable and corrected server checks

Here is a vulnerable server check that treats PKCE as optional.

```python
# Vulnerable: accepts a token request with no verifier.
def vulnerable_token_check(stored_challenge, submitted_verifier):
    return True
```

Here is the corrected check.

```python
# Corrected: requires and verifies the verifier with constant time comparison.
import base64
import hashlib
import hmac

def safe_token_check(stored_challenge, submitted_verifier):
    if not stored_challenge or not submitted_verifier:
        return False
    digest = hashlib.sha256(submitted_verifier.encode("ascii")).digest()
    computed = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()
    return hmac.compare_digest(computed, stored_challenge)
```

The vulnerable function lets anyone redeem a stolen code. The corrected function hashes the verifier and compares with a constant-time function. A real server must also check the code, client, redirect URI, and expiry. These examples show only the PKCE comparison.

### 4.4 Lab verification checklist

1. Generate a verifier and challenge with the Python function.
2. Start an authorization request with the challenge and `S256`.
3. Confirm the token endpoint accepts the matching verifier.
4. Confirm it rejects a wrong verifier.
5. Confirm it rejects a request with no verifier when a challenge was stored.
6. Confirm that the verifier never appears in the authorization URL.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 PKCE for confidential clients

Current guidance recommends PKCE for confidential clients too. A server-side app has a client secret, but an attacker who steals a code may sometimes also obtain the secret through a separate flaw. PKCE adds a per-request factor that is not stored long term. It also protects when a code is leaked through logs. The cost is small, so the control is widely adopted.

### 5.2 PKCE with OpenID Connect

OpenID Connect uses both PKCE and `nonce`. PKCE binds the code to the client; `nonce` binds the ID token to the authentication request and prevents replay of the ID token. The two values serve different purposes and both must be present. See [[ID-Tokens]].

### 5.3 Interaction with refresh tokens

PKCE protects the initial code exchange. Refresh tokens need separate protection through rotation and replay detection. An attacker who steals a refresh token can obtain new access tokens without any PKCE check, so refresh token storage and rotation are critical. See [[Token-Revocation-and-Rotation]].

### 5.4 Research and standards direction

RFC 7636 is stable and widely implemented. The OAuth 2.0 Security Best Current Practice document upgrades PKCE from a public-client extension to a default requirement. The draft OAuth 2.1 merges it into the core code flow. Research into proof-of-possession tokens aims to give access tokens a similar binding, but that work is not yet a standard.

## 6. Worked Examples and Deeper Analysis

### 6.1 A worked computation

RFC 7636 provides a canonical example. The verifier is a 43-character string beginning with `dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk`. Hashing it with SHA-256 and base64url encoding gives a challenge beginning with `E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM`. These values appear in the RFC as test vectors. A developer can use them to check that their implementation computes the challenge correctly before testing with a live provider.

The computation has three steps. First, take the ASCII bytes of the verifier. Second, compute the SHA-256 digest. Third, base64url encode the digest and remove padding. Skipping any step produces a challenge the provider will reject.

### 6.2 Why S256 is required

The `plain` method sends the verifier itself as the challenge. Any observer of the authorization request then knows the verifier. If that observer also obtains the code, they can redeem it. The method exists only for clients that cannot compute SHA-256, which is rare today. Current best practice requires `S256` and recommends that servers reject `plain`.

The security of `S256` rests on the one-way property of SHA-256. An observer sees the challenge but cannot derive the verifier. Guessing is infeasible when the verifier has at least 128 bits of entropy.

### 6.3 Entropy requirements in detail

RFC 7636 requires the verifier to be 43 to 128 characters from the unreserved set. Generating 32 random bytes and base64url encoding them produces exactly 43 characters and 256 bits of entropy. This is the recommended approach.

Common mistakes include using a shorter string, using a human-readable phrase, or deriving the verifier from a timestamp. Each reduces entropy and makes brute force possible. Because an attacker can test candidate verifiers offline by hashing them and comparing with the challenge, low entropy is fatal.

### 6.4 Case study: code interception in a mobile app

Two mobile apps register the same custom URL scheme. An attacker's app catches the authorization redirect intended for the legitimate app and reads the code. Without PKCE, the attacker redeems it because a public client has no secret. With PKCE, the attacker lacks the verifier generated inside the legitimate app. The token request fails. This is the scenario RFC 7636 was designed for, and it is why RFC 8252 requires PKCE for native apps.

### 6.5 Case study: PKCE omitted by the server

A client sends the challenge, but the server does not store it. At the token endpoint, the server accepts a request with no verifier. The client appears to use PKCE but gains no protection. A test must verify the server-side behavior: send a valid code with a wrong verifier and confirm rejection. Client-side code alone cannot prove that PKCE is enforced.

### 6.6 PKCE with confidential clients

A confidential client has a secret, so why add PKCE? First, secrets leak through repositories, logs, and compromised hosts. Second, PKCE binds the code to the exact request that produced it, so a code stolen from a log cannot be redeemed even if the secret is also available. Third, a single pattern across all clients reduces implementation errors. The cost is small, so current guidance recommends PKCE for every client.

### 6.7 Interaction with browser storage

The verifier must be kept until the token request completes. A browser application typically stores it in session storage. An attacker with script execution could read it, but such an attacker can also read the resulting token, so PKCE does not make browser storage safe by itself. Use a Backend for Frontend for sensitive applications. See [[Token-Theft-and-Storage]].

### 6.8 Testing PKCE locally

1. Generate a verifier and challenge with the RFC test vector and confirm the challenge matches.
2. Start a code flow with `code_challenge_method=S256`.
3. Confirm the token endpoint accepts the matching verifier.
4. Confirm it rejects a wrong verifier.
5. Confirm it rejects a missing verifier.
6. Confirm it rejects a request that asks for `plain`.
7. Confirm the verifier never appears in the authorization URL or browser history.

Record only observed behavior. If the provider does not support a test, mark it as untested.

### 6.9 Common errors

- Using `Math.random` or `random` for the verifier. Fix: use a secure generator.
- Forgetting base64url encoding. Fix: use the URL-safe alphabet and strip padding.
- Using `plain`. Fix: require `S256`.
- Reusing one verifier for many flows. Fix: generate a fresh one per request.
- Logging the verifier. Fix: redact it.
- Assuming client-side code is enough. Fix: verify server-side enforcement.

Each error has a direct test, so a small local suite can verify the implementation.

## 8. Final Notes

PKCE is a small extension that solved a real and common problem. Its strength comes from a simple property: the secret needed to redeem the code never travels through the browser. That property is easy to verify in a log or a network trace, which makes PKCE a good control to audit.

Two final cautions. First, PKCE protects the code exchange only. Once an access token is issued, protecting it is a separate problem. Second, the verifier must be generated fresh for every authorization request. Reusing it across flows would let an attacker who learned it attack later flows. Treat it as a one-time secret.

For learners building a first implementation, the RFC test vector is the best starting point. If the computed challenge does not match the published example, the encoding is wrong. Fix that before connecting to any provider, because a challenge mismatch is otherwise hard to distinguish from a server configuration problem.

Treat the verifier like a password for one request: generate it in a secure context, keep it only as long as needed, and discard it after the exchange.

## Summary

PKCE adds a per-request secret to the Authorization Code flow. The client sends a hashed challenge in the front channel and proves possession of the original verifier on the back channel. An attacker who intercepts the code cannot redeem it. Use `S256`, generate the verifier with secure randomness, require PKCE for all clients, and combine it with `state` for a complete defense.

## References

- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF, September 2015. Accessed 2026-11-26.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, October 2012. Accessed 2026-11-26.
- [RFC 8252: OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252) — IETF, October 2017. Accessed 2026-11-26.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, January 2013. Accessed 2026-11-26.
- [OAuth 2.0 Security Best Current Practice draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-security-topics/) — IETF OAuth Working Group. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth_2.0_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation, November 2014. Accessed 2026-11-26.
