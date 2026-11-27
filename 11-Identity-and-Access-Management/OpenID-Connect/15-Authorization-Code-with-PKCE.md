---
title: Authorization Code with PKCE
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - pkce
  - code-verifier
  - public-client
  - rfc-7636
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Proof Key for Code Exchange RFC 7636
  - OpenID Connect Core 1.0
---

# Authorization Code with PKCE

> [!info]+ Key idea
>
> PKCE binds an authorization code to the client instance that started the login. The client sends a challenge up front and proves possession of the verifier at the token endpoint. A stolen code cannot be redeemed without that verifier.

## What PKCE solves

Proof Key for Code Exchange, shortened to PKCE and pronounced "pixy", is defined in RFC 7636. It protects the Authorization Code flow against code interception.

An authorization code travels through the browser. It appears in a redirect URL. Anything that can observe that URL may capture the code. A malicious application on a mobile device can register a similar callback scheme. A browser extension can read the address bar. A log can record the URL.

Without PKCE, a captured code is useful when the attacker can also call the token endpoint. For a public client there is no secret to provide. PKCE adds a proof that only the original client can supply.

RFC 9700 states the current requirements. Public clients must use PKCE. PKCE is recommended for confidential clients. Authorization servers must support PKCE and must mitigate PKCE downgrade. The S256 transformation is the only method that does not expose the verifier.

## The verifier and the challenge

PKCE uses two values.

The code verifier is a high-entropy string created by the client. It must contain between 43 and 128 characters. Allowed characters are unreserved characters: letters, digits, hyphen, period, underscore, and tilde.

The code challenge is derived from the verifier. The client sends the challenge in the authorization request. It keeps the verifier secret.

Two transformation methods exist.

- `plain`. The challenge equals the verifier. This exposes the verifier in the request.
- `S256`. The challenge is the base64url encoding of the SHA-256 hash of the ASCII representation of the verifier.

The specification defines S256 as follows:

```text
code_challenge = BASE64URL-ENCODE(SHA256(ASCII(code_verifier)))
```

RFC 9700 notes that S256 is the only method that does not expose the verifier. Clients should use S256. Servers should require it.

> [!important]+ Hashing is not encryption
>
> The challenge is a one-way hash. An observer cannot recover the verifier from it. That is the whole security property. The verifier must still be kept secret until the token request.

## The flow with PKCE

The following diagram shows the complete OpenID Connect flow with PKCE.

```mermaid
sequenceDiagram
  participant U as End User and Browser
  participant RP as Relying Party
  participant OP as OpenID Provider

  U->>RP: Request protected page
  RP->>RP: Generate verifier and S256 challenge
  RP->>RP: Generate state and nonce
  RP->>U: Redirect with challenge state and nonce
  U->>OP: Authentication request
  OP->>OP: Store challenge with code
  OP->>U: Authenticate user and obtain consent
  U->>RP: Callback with code and state
  RP->>RP: Verify state
  RP->>OP: Token request with code and verifier
  OP->>OP: Hash verifier and compare with stored challenge
  OP->>RP: ID token and access token
  RP->>RP: Validate ID token
  RP->>U: Create session
```

Read the diagram carefully. The challenge travels through the browser. The verifier never does. The provider stores the challenge when it creates the code. At redemption time, the provider hashes the verifier and compares.

## Message detail

The authorization request adds two parameters.

| Parameter | Value |
|---|---|
| `code_challenge` | Base64url encoded hash of the verifier. |
| `code_challenge_method` | `S256`. |

An illustrative request follows. Values are synthetic.

```http
GET /connect/authorize?response_type=code&client_id=synthetic-public-client&redirect_uri=https%3A%2F%2Fspa.example.test%2Fcallback&scope=openid+profile&state=synthetic-state-991&nonce=synthetic-nonce-882&code_challenge=synthetic-challenge-value&code_challenge_method=S256 HTTP/1.1
Host: idp.example.test
```

The token request adds the verifier.

```http
POST /connect/token HTTP/1.1
Host: idp.example.test
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=synthetic-code-7f3a&redirect_uri=https%3A%2F%2Fspa.example.test%2Fcallback&client_id=synthetic-public-client&code_verifier=synthetic-verifier-value
```

A public client does not send a client secret. It identifies itself with `client_id` and proves possession of the verifier.

A confidential client may also use PKCE. It sends its normal client credentials plus the verifier.

## Provider behaviour

The provider performs these checks.

1. Confirm that the code is valid and unused.
2. Confirm that the client identifier matches the code.
3. Confirm that the redirect URI matches the one in the authorization request and registration.
4. Retrieve the stored challenge and method.
5. Hash the supplied verifier with the stored method.
6. Compare the result with the stored challenge.
7. Issue tokens only when all checks pass.

The provider should treat a missing challenge when one was registered as a downgrade attempt. RFC 9700 requires providers to mitigate PKCE downgrade. A common mitigation is to require PKCE for clients registered as public.

## Architecture diagram

The following flowchart shows the verifier path. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["Client creates random verifier"] --> B["Client hashes verifier to challenge"]
  B --> C["Authorization request carries challenge"]
  C --> D["Provider stores challenge with code"]
  D --> E["Browser carries code to callback"]
  E --> F["Client reads stored verifier"]
  F --> G["Token request carries verifier"]
  G --> H["Provider hashes verifier"]
  H --> I["Provider compares with stored challenge"]
  I --> J["Match allows token issuance"]
  I --> K["Mismatch rejects request"]
```

The verifier path is local to the client until the token request. That is the property the diagram highlights.

## Security analysis

### Threats and mitigations

| Threat | Without PKCE | With PKCE |
|---|---|---|
| Code captured in browser URL | Attacker redeems code | Attacker lacks verifier |
| Malicious app claims callback scheme | Code stolen and redeemed | Code cannot be redeemed |
| Log leakage of callback URL | Code exposed | Code exposed but useless alone |
| Downgrade to plain method | Verifier exposed in request | Use S256 only |

Residual risk remains. PKCE does not protect a verifier stored insecurely in the client. A browser-only application has no secret store. A verifier in session storage can be read by scripts on the page. XSS remains a serious threat.

PKCE also does not replace state. State protects the callback against injection. PKCE protects the code against redemption. Both are needed.

> [!warning]+ Plain PKCE exposes the verifier
>
> The `plain` method sends the verifier in the authorization request. An observer of the URL can read it and redeem the code. Use `S256` for every new deployment.

## Practical example: generating a verifier and challenge

The following Python example creates a verifier and an S256 challenge. It uses the standard library. It follows the RFC rules for length and characters.

Purpose. Produce correct PKCE values without a third-party dependency.

Prerequisites. Python 3.9 or later.

Dependencies. Standard library only.

Installation. No install step.

```python
import base64
import hashlib
import os

def create_verifier(byte_count=32):
    raw = os.urandom(byte_count)
    verifier = base64.urlsafe_b64encode(raw).decode("ascii").rstrip("=")
    if not (43 <= len(verifier) <= 128):
        raise RuntimeError("Verifier length out of range")
    return verifier

def create_challenge(verifier):
    digest = hashlib.sha256(verifier.encode("ascii")).digest()
    return base64.urlsafe_b64encode(digest).decode("ascii").rstrip("=")

verifier = create_verifier()
challenge = create_challenge(verifier)

print("verifier length:", len(verifier))
print("challenge length:", len(challenge))
print("method: S256")
```

Explanation of the code.

- `os.urandom` supplies 256 bits of entropy.
- Base64url encoding produces 43 characters after padding removal.
- The length check enforces the RFC bounds.
- SHA-256 hashes the ASCII representation of the verifier.
- Base64url encoding of the digest produces the 43-character challenge.
- The script prints lengths, not the values.

Execution.

```bash
python3 pkce_values.py
```

Expected output format. Three lines. Illustrative output follows. It is not captured output.

```text
verifier length: 43
challenge length: 43
method: S256
```

Error handling. A length failure raises `RuntimeError`. A production client should treat this as a critical configuration error.

Security considerations. Keep the verifier in server-side storage for a web application. A browser-only client can keep it in memory for the duration of the flow. Never log it. Never place it in a URL except as the hashed challenge.

Limitations. The example does not send requests. It does not store the verifier. It does not validate the provider's response. Code status: NOT_TESTED in this note.

Testing. Run the script twice and confirm the values differ. Compute the challenge from a known verifier and compare with a trusted implementation.

## Common mistakes and misconceptions

Mistake one. Sending the verifier in the authorization request. Send the challenge. Keep the verifier for the token request.

Mistake two. Using the plain method. It exposes the verifier.

Mistake three. Generating a new verifier for the token request. The verifier must match the challenge from the same request.

Mistake four. Treating PKCE as a replacement for state. The two controls protect different attacks.

Mistake five. Treating PKCE as a replacement for client authentication. Confidential clients still authenticate.

Mistake six. Accepting a token response when the provider did not enforce PKCE. A provider that ignores the challenge offers no protection.

## Advanced considerations

Refresh tokens for public clients must be sender-constrained or rotated, according to RFC 9700. PKCE protects the initial code. It does not protect a refresh token stored in a browser. Use rotation and short lifetimes.

Native applications should use the loopback redirect URI where possible. A custom scheme may be claimed by another application. PKCE reduces the impact but does not fix scheme ownership.

Single-page applications have no secure storage. Keep the verifier in memory and complete the flow quickly. Avoid persisting it in local storage. A cross-site scripting flaw can read anything the page can read.

A provider should bind the challenge to the code, not to the client alone. A code issued to one client must not be redeemable by another even if both know a verifier.

Audit records should record whether PKCE was used and which method. They must not record the verifier or challenge.

## PKCE in the protocol timeline

To see exactly what PKCE protects, place it on a timeline. The client creates the verifier before any network message. It derives the challenge and sends it in the authorization request. The browser carries that request to the provider. The provider stores the challenge next to the code it creates.

The code then travels back through the browser. This is the moment when interception can happen. An observer sees the callback URL. Without PKCE, the observer can go directly to the token endpoint and redeem the code. With PKCE, the observer lacks the verifier. The verifier never left the client.

At the token endpoint, the client sends the verifier over a TLS-protected connection. The provider hashes it and compares with the stored challenge. Only a match releases tokens.

The timeline explains two design rules. The challenge must be sent before the code exists. The verifier must stay local until the token request. A client that generates both values at callback time has broken the binding.

It also explains why the challenge can be public. A hash cannot be reversed to the verifier. An attacker who reads the authorization request learns nothing usable.

## Downgrade attacks and defences

A downgrade attack tries to make a secure flow run in a weaker mode. PKCE has several possible downgrade paths.

The first path is the plain method. RFC 7636 allows it. An attacker who can see the authorization request can read the challenge, which equals the verifier. The client should never offer plain. S256 should be the only method configured.

The second path is omitting PKCE from the request. A provider that does not require it may issue a code without a stored challenge. An attacker can then redeem a captured code. RFC 9700 says authorization servers must mitigate PKCE downgrade. A provider can require PKCE for all public clients and reject requests that lack a challenge.

The third path is method confusion. The request says S256, but the provider stores the challenge as plain. The verifier then fails comparison. A client sees a failed login rather than a security failure. Correct provider implementation is required.

The fourth path is challenge replacement. An attacker changes the challenge in the authorization request to one they know. The provider stores the attacker's challenge. The attacker can then redeem the code. A signed request object protects the request parameters from change. Pushed Authorization Requests move the parameters to a back channel.

A client should verify that the provider enforced the challenge. It cannot observe this directly. It can test during integration by trying to redeem a code without a verifier. The provider must reject it.

## PKCE with confidential clients

PKCE was designed for public clients. RFC 9700 recommends it for confidential clients too. The reason is defence in depth.

A confidential client has a secret or private key. That credential protects the token endpoint. A code captured from the browser is not enough. But credentials leak. A secret may appear in a log or a configuration file. PKCE adds a second factor that is tied to the specific login request.

A confidential client sends both its credentials and the PKCE verifier. The provider checks both. An attacker would need both the credential and the verifier.

Private key JWT is a strong client authentication method. Combined with S256 PKCE, it gives two independent proofs. One is a long-lived key held by the client. The other is a fresh verifier created for one login.

A client should store the verifier with the same care as the pending state. A server-side store keyed by session works well. A browser-only client keeps it in memory.

## Testing a PKCE integration

A useful lab checks four cases.

Case one. Complete a normal login with S256. Confirm that tokens are returned. Confirm that the verifier is not present in any browser URL.

Case two. Capture the code from the callback and try to redeem it without the verifier. The provider must reject the request. This proves that PKCE is enforced.

Case three. Send the wrong verifier. The provider must reject the request. This proves that the challenge is compared, not just present.

Case four. Send `code_challenge_method=plain`. The provider may accept it if it supports plain. The client should never generate it. A high-security provider can reject plain entirely.

A fifth case tests downgrade. Start a login without a challenge for a client registered as public. The provider should reject the request.

All tests belong in an isolated lab with synthetic clients and users. Never test against a production provider without written permission.

## Threat model in depth

The assets in a PKCE flow are the code, the verifier, the challenge, the client credentials, and the tokens. Each has a different exposure.

The code is exposed in the browser. It is short-lived and single use. Its value comes from the fact that the provider will exchange it only with the right client and verifier.

The verifier is never exposed in a network message except the token request. It lives in client memory or server-side storage. An attacker who reads client memory or a compromised session store obtains it.

The challenge is public. It is sent in the authorization request. Its one-way property means an observer cannot derive the verifier.

The client credential is a long-lived secret or key. It is protected by storage, not by the protocol.

The tokens are the final assets. They are returned over the back channel.

The threat actors differ. A network observer can see URLs and TLS-protected bodies only if they break TLS. A malicious application on the same device can claim callback schemes and read redirects. A script injection flaw can read client-side storage. A compromised client can use its own credentials.

PKCE addresses the malicious observer and the malicious application. It does not address a compromised client or a script injection flaw that reads the verifier. Those need other controls.

## Design patterns by client type

A server-side web application keeps the verifier in a server-side session store. The browser receives only the challenge in the redirect. At callback time, the server reads the verifier from the session. This is the strongest pattern because the verifier never reaches the browser.

A single-page application keeps the verifier in memory. It must survive the redirect. Memory survives a redirect within the same tab. It does not survive a full reload or a new tab. The client should handle failure by restarting the login. It should not persist the verifier in local storage.

A native application keeps the verifier in memory during the flow. On mobile platforms it can use secure storage if the flow spans an app restart. The loopback interface is preferred for the callback. A custom URI scheme is convenient but can be claimed by another app.

A backend-for-frontend pattern keeps all tokens out of the browser. The browser has a session cookie. The backend holds verifier, code, and tokens. This pattern gives a single-page application the security of a server-side client.

Each pattern has a different failure mode. A server-side store can be lost across load-balanced instances. A shared store solves that. A browser memory pattern fails on reload. A restart flow solves that. A native pattern fails when another app claims the scheme. PKCE reduces the impact.

## Operational checklist

Before deployment, verify the following.

1. The client generates a fresh verifier for every login.
2. The verifier has at least 43 characters of allowed characters.
3. The challenge uses S256.
4. The challenge is sent in the authorization request.
5. The verifier is stored in a trusted place.
6. The token request includes the verifier from the same login.
7. The client never logs the verifier.
8. The provider is configured to require PKCE.
9. The provider rejects a code redemption without a verifier.
10. The provider rejects a wrong verifier.

At runtime, monitor the rate of PKCE failures. A sudden increase may indicate an attack or a client bug. Record issuer, client identifier, and outcome. Do not record the verifier.

During rotation of client keys or secrets, keep PKCE unchanged. PKCE is per request. It does not depend on long-lived credentials.

## The relationship to other controls

State and PKCE are often confused because both are generated before the redirect. Their purposes are different.

State answers the question: did this callback come from a request we started? PKCE answers the question: is the party redeeming this code the party that started the request?

Client authentication answers a third question: is this the registered client? A confidential client answers with credentials. A public client cannot answer. PKCE partly fills that gap.

Nonce answers a fourth question: was this ID token created for this request? It is checked inside the token.

A secure client uses all four. Removing one leaves a specific attack open. A review that asks which question each control answers is more useful than a checklist of parameter names.

## Common integration errors

Three errors appear often in PKCE integrations.

The first error is sending the verifier where the challenge belongs. The authorization request must contain `code_challenge`. Sending `code_verifier` there does not work and may leak the verifier in the URL.

The second error is regenerating the challenge at callback time. The challenge must be created before the redirect and stored with state. A challenge computed later will not match the stored one.

The third error is forgetting the verifier in the token request. The provider rejects the request. The client should report a clear configuration error.

A fourth error involves character encoding. The verifier must be ASCII. The hash is computed over ASCII bytes. A verifier with non-ASCII characters is invalid.

A fifth error involves padding. The challenge must be base64url encoded without padding. Adding an equals sign changes the string and breaks comparison.

These errors are easy to catch in a lab. A test suite that checks the exact request parameters is worth more than a long manual review.

## Final note

PKCE is small in code and large in value. A few lines of verifier generation remove a whole class of code theft attacks. Use S256. Keep the verifier local. Treat it as part of the login state.

## Closing perspective

A PKCE verifier is a small value with a precise job. It travels only once, only from client to provider, and only after the code is returned. That limited journey is what makes it useful. Any change that widens the journey weakens the protection.

## Summary

PKCE binds a code to the client instance that requested it. The client sends an S256 challenge in the authorization request and the verifier in the token request. The provider hashes and compares. Public clients must use PKCE. Confidential clients should use it too. PKCE complements state and client authentication; it does not replace them.

The next note covers the Hybrid flow.

## References

- [Proof Key for Code Exchange, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) — IETF. September 2015. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [The OAuth 2.0 Authorization Framework, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) — IETF. October 2012. Accessed 2026-11-27.
- [OAuth 2.0 Multiple Response Type Encoding Practices](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html) — OpenID Foundation. February 2014. Accessed 2026-11-27.
- [JSON Web Token Best Current Practices, RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) — IETF. February 2020. Accessed 2026-11-27.
- [OAuth 2.0 Authorization Server Metadata, RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) — IETF. June 2018. Accessed 2026-11-27.
