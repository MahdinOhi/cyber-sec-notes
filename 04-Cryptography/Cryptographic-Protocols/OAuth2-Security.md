---
title: OAuth 2.0 Security
aliases:
  - OAuth2 Security
  - OAuth 2 Cryptography
tags:
  - cryptography
  - protocol
  - authorization
  - web-security
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# OAuth 2.0 Security

> [!info]+ Key idea
>
> OAuth 2.0 is an authorization framework, not an encryption protocol. Its security comes from TLS, from proof-of-possession techniques such as PKCE and sender-constrained tokens, and from careful validation of tokens and redirect URIs. The cryptographic work that matters most is signature verification on JWTs and binding a token to the client that first received it.

## Purpose and scope

OAuth 2.0, defined in RFC 6749 and RFC 6750, lets a resource owner grant a third-party application limited access to a protected resource without handing over the resource owner's password. It is used for API access, delegated permissions, and as the foundation of OpenID Connect. The threat model was originally documented in RFC 6819 and substantially updated by RFC 9700, a Best Current Practice published in January 2025.

The web-application framing of OAuth, including browser behaviour and session handling, belongs in `07-Web-Security/`. The identity layer built on top of it is documented in [[OpenID-Connect-Security]]. This note explains the cryptographic part: what is signed, what is encrypted, how keys are discovered, how tokens are bound to senders, and which validation mistakes turn a correct framework into a vulnerable one.

## Architecture, participants, and message sequence

Four roles participate. The resource owner is usually a user. The client is the application requesting access. The authorization server issues tokens after authenticating the user and obtaining consent. The resource server hosts the API and accepts tokens. The authorization server and resource server may belong to the same organisation but are logically distinct.

The authorization code flow with PKCE is the recommended flow. The client sends the user to the authorization endpoint with a client ID, a requested scope, a redirect URI, a state value, and a PKCE challenge. The user authenticates at the authorization server. The server redirects back to the client with a short-lived authorization code. The client exchanges the code at the token endpoint, including a PKCE verifier and, if it is a confidential client, its own authentication credentials. The server returns an access token and optionally a refresh token. The client then calls the resource server with the access token in the Authorization header.

```mermaid
flowchart TD
    A["Client creates PKCE verifier and challenge"] --> B["Authorization request with client ID, scope, state, challenge"]
    B --> C["User authenticates at authorization server"]
    C --> D["Redirect with authorization code and state"]
    D --> E["Token request with code, verifier and client authentication"]
    E --> F["Authorization server validates and issues access token"]
    F --> G["Resource server validates token signature, audience, issuer and expiry"]
```

The state value protects the browser redirect against cross-site request forgery. The PKCE challenge protects the code: an attacker who intercepts the redirect code cannot redeem it without the verifier, which never leaves the client.

## Cryptographic primitives

OAuth 2.0 does not mandate a single token format. Opaque tokens are random strings whose meaning is known only to the authorization server; the resource server validates them by calling the token introspection endpoint defined in RFC 7662. Structured tokens are JSON Web Tokens from RFC 7519, signed with JSON Web Signature from RFC 7515 and optionally encrypted with JSON Web Encryption from RFC 7516. JSON Web Keys from RFC 7517 and algorithms from RFC 7518 complete the ecosystem.

A signed JWT consists of three base64url-encoded parts separated by dots: a header, a payload, and a signature. The signature is computed over the ASCII encoding of the first two parts. With RS256, the authorization server signs with an RSA private key and publishes the corresponding public key. With ES256, it uses ECDSA on the P-256 curve. With PS256, it uses RSA-PSS, which is preferable to PKCS#1 v1.5 for new systems. The mathematical details of these signature schemes are in [[RSA-PSS]] and [[ECDSA]].

PKCE is a hash-based proof, not encryption. The client generates a high-entropy verifier of at least 43 characters and computes:

$$
\text{code\_challenge} = \text{BASE64URL}(\text{SHA256}(\text{ASCII}(\text{code\_verifier})))
$$

Only the challenge appears in the authorization request, which may be visible in browser history and logs. The verifier appears only in the direct token request over TLS. RFC 9700 states that S256 is the only acceptable challenge method, because the older plain method exposes the verifier in the first request.

Client authentication may use a shared secret, but asymmetric methods are preferred. RFC 7523 defines the JWT assertion method often called private_key_jwt, in which the client signs a short-lived JWT with its own private key. RFC 8705 defines mutual TLS client authentication, where the client certificate itself is the credential. Both avoid storing a reusable symmetric secret at the authorization server.

## Key establishment and key discovery

OAuth does not perform a key exchange between client and server. It relies on TLS for channel security and on out-of-band key distribution for token signing. Authorization servers publish their signing keys at a JWKS URI, usually discovered through the metadata document defined in RFC 8414. The document lists endpoints, supported scopes, response types, and the location of the JSON Web Key Set.

The resource server fetches the JWKS, caches it, and selects a key by the `kid` header parameter in the JWT. Key rotation is handled by publishing the new key before the old one is retired, so that tokens signed with either key remain valid during the overlap. A resource server that caches keys forever will reject tokens after a rotation; one that refetches on every request is vulnerable to denial of service if the metadata endpoint is slow or compromised. A bounded cache with a refresh interval is the normal pattern.

Sender-constrained tokens solve a different problem. A bearer token can be used by anyone who reads it. RFC 8705 binds the token to a client certificate, so the resource server expects the same TLS client certificate on the API call. RFC 9449 defines Demonstrating Proof of Possession, or DPoP, where the client generates its own key pair and signs a proof JWT containing the HTTP method, URI, and a server-provided nonce for each request. The access token is then associated with a thumbprint of the DPoP public key.

## Authentication, integrity, and token validation

There are three authentication tasks. The authorization server authenticates the user through whatever mechanism it supports. It authenticates the client at the token endpoint if the client is confidential. The resource server authenticates the token by validating its signature and claims.

A resource server that accepts JWT access tokens must check all of the following: the signature with the correct key, the `iss` value against the expected issuer, the `aud` value containing its own identifier, the `exp` and `nbf` times, the signature algorithm against an allow-list, and any scope or authorisation details needed for the decision. RFC 8725 documents the pitfalls. The most dangerous is accepting the `none` algorithm, which means no signature at all. The second is algorithm confusion, where an attacker changes `RS256` to `HS256` and signs the token using the public key as if it were a shared secret. An explicit algorithm allow-list and distinct key types prevent both.

Integrity of the authorization response itself is provided by TLS and by the binding of state and PKCE. RFC 9101 defines JWT-secured authorization responses, known as JARM, which sign the response so that tampering is detectable even before the code is redeemed. RFC 9207 adds an `iss` parameter to the authorization response so a client talking to several authorization servers can tell which one replied.

## Replay protection and freshness

Authorization codes must be single use and short lived. RFC 6749 requires the authorization server to invalidate a code after its first successful redemption. RFC 9700 further recommends revoking tokens already issued from that code if a second redemption attempt occurs, because it may indicate the code leaked first.

Tokens carry explicit expiry times. Access tokens are typically valid for minutes to an hour; refresh tokens may last much longer but should be rotated for public clients. Refresh token rotation means every use returns a new token and invalidates the old one, with replay detection to catch theft.

Nonces appear in several places. The state value binds the redirect to the browser session. The DPoP proof includes a server-generated nonce to prevent replay of the proof itself. JWT access tokens may carry a `jti` identifier that a resource server can cache to reject reuse, although this is more common for high-value tokens than for ordinary API calls.

## Trust model and security assumptions

The client trusts the authorization server to issue correct tokens and to authenticate the user properly. The resource server trusts the authorization server's signing key and metadata. The user trusts the client not to exceed the granted scope. OAuth assumes all parties communicate over TLS, that the authorization server's signing keys are protected, that redirect URIs are registered exactly, and that clients validate everything they receive.

It does not assume the browser is trustworthy. Much of OAuth's design exists to survive a malicious site that can redirect the user's browser or read URLs. It also does not assume a single authorization server: modern clients often interact with several, which creates the mix-up attack surface described in RFC 9700.

## Common attacks and failure modes

Insufficient redirect URI validation lets an attacker receive the authorization code. Pattern matching with wildcards is error-prone; RFC 9700 requires exact string comparison, with a narrow exception for loopback ports in native applications. Open redirectors on the client have the same effect and must be removed.

Mix-up attacks target clients that talk to multiple authorization servers. A malicious server can redirect the user to an honest server, obtain a code from the honest server, and then trick the client into redeeming it at the attacker's token endpoint. Defenses are the `iss` response parameter from RFC 9207, the `iss` claim in an ID token, or a distinct redirect URI for each issuer.

Authorization code injection and credential leakage through Referer headers or browser history are covered extensively in RFC 9700. Access tokens in URL query parameters are especially bad because they appear in logs and history. The implicit flow, which returned access tokens in a URL fragment, is deprecated for exactly this reason. The resource owner password credentials grant is also prohibited by RFC 9700 because it exposes the user's password to the client.

## Defensive configuration and practical implementation

A hardened deployment uses the authorization code flow with PKCE S256 for every client, exact redirect URI matching, state or nonce binding, short token lifetimes, audience restriction, sender-constrained tokens where feasible, and asymmetric client authentication. The following illustration shows the two critical requests:

```text
GET /authorize?response_type=code&client_id=client-123
    &redirect_uri=https://app.example/cb&scope=read:data
    &state=random-per-session&code_challenge_method=S256
    &code_challenge=BASE64URL(SHA256(verifier))

POST /token
    grant_type=authorization_code&code=issued-code
    &redirect_uri=https://app.example/cb
    &code_verifier=original-random-verifier
    &client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
    &client_assertion=signed-jwt
```

The verifier must be generated with a cryptographically secure random source and must never be logged. A Python illustration of the PKCE derivation uses only the standard library:

```python
import base64
import hashlib
import secrets

verifier = secrets.token_urlsafe(64)
challenge = base64.urlsafe_b64encode(
    hashlib.sha256(verifier.encode("ascii")).digest()
).rstrip(b"=").decode("ascii")
```

The `secrets` module provides the unpredictability that PKCE requires. Using `random` would weaken the proof and is never acceptable for security tokens.

## Token formats, introspection, and audience restriction

The choice between opaque tokens and JWTs is a trust and architecture decision. An opaque token is a random string, often 256 bits, that carries no information. The resource server must call the authorization server's introspection endpoint to learn its validity, scope, subject, and audience. This gives immediate revocation and simple key management, at the cost of a network call on every request and a availability dependency on the authorization server.

A JWT access token is self-contained. The resource server verifies the signature locally, so it needs no call to the authorization server. The cost is that revocation becomes difficult: a token remains valid until it expires unless the resource server keeps a deny-list. Short lifetimes, typically five to fifteen minutes, are the usual compensation. Refresh tokens, which are long-lived, should be opaque and stored only at the authorization server so that theft can be detected through rotation.

Audience restriction is essential for both formats. A token intended for one API must be rejected by every other API. In a JWT this is the `aud` claim; in an opaque token it is part of the introspection response. Without it, an attacker who obtains a token for a low-value service can replay it against a high-value one if both share an authorization server. RFC 9700 recommends restricting tokens to a single resource server where possible, and using the `resource` parameter from RFC 8707 or the `aud` claim from RFC 9068 to express the intent.

Scope is the second restriction. A token for reading a calendar should not permit sending mail. Authorization servers should issue the narrowest scope that satisfies the request, and resource servers must enforce it on every call. Treating scope as advisory rather than mandatory is a frequent source of privilege escalation.

## Worked PKCE and DPoP flow

An illustration makes the proof-of-possession idea concrete. A public client generates a 32-byte random verifier and computes its SHA-256 digest as the challenge. It sends the challenge in the authorization request. The authorization server stores the challenge alongside the issued code. When the client redeems the code, it sends the original verifier over TLS. The server hashes it and compares with the stored challenge. An attacker who learned only the code cannot supply the verifier, so redemption fails.

DPoP extends this idea to every API call. The client generates a key pair and computes a thumbprint of the public key. During the token request it sends a signed DPoP proof containing the token endpoint URL and an HTTP method. The authorization server binds the issued token to that thumbprint. On each API call, the client creates a fresh proof containing the resource URL, method, a timestamp, and a nonce supplied by the resource server. The resource server checks the proof signature with the public key, verifies the nonce and URL, and only then accepts the bearer token.

The nonce matters because without it a captured proof could be replayed to the same endpoint. The URL and method binding prevents a proof for a read operation from being reused for a write. Together these checks turn a bearer token into a sender-constrained token, which is the main defence against token theft recommended in RFC 9700.

## Relationship to the rest of the vault

Browser-side and session-level aspects belong in `07-Web-Security/`. The identity layer is in [[OpenID-Connect-Security]]. The signature and token primitives are in [[Digital-Signatures]], [[HMAC]], [[RSA-PSS]], and [[ECDSA]]. The broader design principles are in [[Protocol-Design-Principles]] and [[Replay-Protection]]. Identity and access management belong in `11-Identity-and-Access-Management/`.

## References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, 2012. Accessed 2026-11-24.
- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF, 2012. Accessed 2026-11-24.
- [RFC 6819: OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819) — IETF, 2013. Accessed 2026-11-24.
- [RFC 7636: Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF, 2015. Accessed 2026-11-24.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF, 2015. Accessed 2026-11-24.
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-24.
- [RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF, 2023. Accessed 2026-11-24.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF, 2025. Accessed 2026-11-24.
