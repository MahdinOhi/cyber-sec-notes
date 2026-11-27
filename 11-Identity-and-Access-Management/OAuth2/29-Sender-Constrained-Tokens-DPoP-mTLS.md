---
title: Sender-Constrained Tokens DPoP and mTLS
module: Identity and Access Management
category: OAuth 2.0
difficulty: Advanced
tags:
  - oauth-2.0
  - dpop
  - mtls
  - proof-of-possession
  - security
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Sender-Constrained Tokens DPoP and mTLS

> [!info]+ Key idea
>
> A bearer token works for whoever holds it. A sender-constrained token works only for the client that holds a specific key or certificate. RFC 9449 defines DPoP, which uses a signed proof at the application layer. RFC 8705 defines mutual-TLS client authentication and certificate-bound access tokens.

## 1. Introduction: the bearer token problem

RFC 6750 defines the bearer token, the most common access token type in OAuth 2.0. A client presents it in an Authorization header and the resource server grants access. The server does not check who presented it. This simplicity is useful and dangerous. A token stolen from a log, a browser, or a proxy works perfectly for an attacker.

Sender-constrained tokens change the rule. The authorization server binds the token to a cryptographic key or certificate. A resource server accepts the token only when the client also proves possession of that key. A stolen token string is then useless without the key.

Two standard mechanisms exist. DPoP (RFC 9449) works at the application layer with a client-generated key pair and a signed JWT proof. Mutual TLS token binding (RFC 8705) works at the transport layer with an X.509 certificate presented during the TLS handshake. Both are current under RFC 9700, and both are preferred over plain bearer tokens for high-value APIs.

> [!important]+ Terminology
>
> Demonstration of Proof-of-Possession at the Application Layer (DPoP) is not the same as Proof Key for Code Exchange (PKCE). PKCE binds an authorization code to the client that started the flow. DPoP binds an access token to a key for every API request. See [[15-PKCE]].

## 2. DPoP mechanics

### 2.1 Key pair and proof

The client generates a key pair, usually an elliptic curve or RSA key. The private key stays in the client. The authorization server and resource server learn only the public key.

For every request to the token endpoint or resource server, the client creates a DPoP proof: a signed JWT with a header containing the public key and a payload containing:

- `htm`: the HTTP method, such as `GET` or `POST`;
- `htu`: the HTTP target URI without query and fragment;
- `iat`: the issuance time;
- `jti`: a unique identifier, used for replay detection;
- `ath`: an access token hash, required on resource requests.

The JWT header includes `typ: dpop+jwt` and a `jwk` field with the public key. The server derives a thumbprint of the key and stores it. RFC 9449 defines the exact rules, including allowed algorithms and how the `jwk` must be represented.

### 2.2 Token binding

When the authorization server sees a valid DPoP proof on the token request, it binds the issued access token to the key thumbprint. For JWT access tokens it adds a `cnf` claim containing `jkt`, the JWK thumbprint. For opaque tokens it stores the thumbprint in the token record.

When the client calls the resource server, it sends the access token in an Authorization header with the scheme `DPoP` instead of `Bearer`, and includes a fresh DPoP proof in the `DPoP` header. The server verifies the proof signature, checks that `htm` and `htu` match the request, checks `ath` against the access token, checks `iat` and `jti`, and confirms that the key thumbprint matches the token binding.

```mermaid
sequenceDiagram
    participant C as Client with key pair
    participant A as Authorization server
    participant R as Resource server

    C->>C: Generate DPoP key pair
    C->>A: Token request with DPoP proof
    A->>A: Verify proof and derive jkt
    A->>C: Access token bound to jkt
    C->>R: Request with DPoP Authorization and fresh proof
    R->>R: Verify proof htm htu ath jti and jkt
    R->>C: Protected resource
```

The diagram shows that a proof is required on both the token request and the resource request. The proof is fresh for each request; an attacker who records a token and a proof cannot reuse the proof at a different method or URI.

### 2.3 Replay protection

The `jti` value must be unique for each proof. The verifier keeps a short-lived cache of seen `jti` values per key and rejects duplicates. The cache lifetime should exceed the accepted `iat` window. This prevents an attacker from replaying a captured proof on the same request.

## 3. Mutual TLS token binding

### 3.1 Client authentication

RFC 8705 defines two client authentication methods. In `tls_client_auth`, the client presents a certificate issued by a certificate authority trusted by the authorization server. The server maps the certificate subject or subject alternative name to a registered client. In `self_signed_tls_client_auth`, the client presents a self-signed certificate whose thumbprint was registered at enrolment.

### 3.2 Certificate-bound tokens

When the authorization server issues a token to a client that authenticated with a certificate, it can bind the token to that certificate. For JWT access tokens it adds a `cnf` claim with `x5t#S256`, a SHA-256 thumbprint of the certificate. For opaque tokens it stores the thumbprint.

The client then calls the resource server over a TLS connection that presents the same certificate. The resource server compares the certificate thumbprint with the token binding. If they differ, it rejects the request.

The transport layer does part of the work. The resource server must be configured to request and validate client certificates, and the certificate chain must be trusted. In many deployments an API gateway terminates TLS and passes the validated certificate information to the application in a trusted header. That header must not be spoofable from outside the gateway.

### 3.3 Comparison

| Property | DPoP (RFC 9449) | mTLS binding (RFC 8705) |
|---|---|---|
| Layer | Application, signed JWT proof | Transport, TLS client certificate |
| Client credential | Generated key pair | X.509 certificate |
| Server changes | Verify proof, cache `jti` | Request and validate certificates |
| Browser support | Feasible with Web Crypto | Client certificates are awkward in browsers |
| Mobile support | Feasible with platform keystore | Possible with managed certificates |
| Per-request proof | Yes | TLS handshake provides possession |
| Binding claim | `cnf.jkt` | `cnf.x5t#S256` |
| Operational burden | Key storage, replay cache | PKI, certificate lifecycle |

Choose mTLS when the client is a service with a managed certificate and the infrastructure already supports it. Choose DPoP when the client is a browser or mobile application, or when a full PKI is not available. Both can coexist in one system.

## 4. Security analysis

| Threat | Bearer token | Sender-constrained token |
|---|---|---|
| Token stolen from logs | Attacker uses it | Attacker lacks key or certificate |
| Token stolen from browser storage | Attacker uses it | Attacker lacks private key if stored in keystore |
| Token replay at different endpoint | Works if audience allows | Proof binds method and URI (DPoP) |
| Token replay after capture | Works until expiry | `jti` cache blocks proof replay |
| Man-in-the-middle with stolen token | Works | Bound to client key or certificate |

Residual risks remain. DPoP protects the token but not the private key; malware running in the client can use the key. mTLS depends on certificate private key protection and correct validation at the gateway. Neither prevents an attacker with full control of the client device from acting as the client. Sender constraint raises the bar from copyable credential to device-bound credential.

## 5. Practical implementation

### 5.1 Creating a DPoP proof in Python

```python
import os
import time
import uuid
from urllib.parse import urlsplit
import jwt
from cryptography.hazmat.primitives.asymmetric import ec

PRIVATE_KEY = os.environ["DPOP_PRIVATE_KEY_PEM"]


def make_dpop_proof(
    method: str, uri: str, access_token: str | None = None, nonce: str | None = None
) -> str:
    parts = urlsplit(uri)
    target = f"{parts.scheme}://{parts.netloc}{parts.path}"
    payload = {
        "htm": method.upper(),
        "htu": target,
        "iat": int(time.time()),
        "jti": str(uuid.uuid4()),
    }
    if access_token:
        import hashlib
        import base64

        digest = hashlib.sha256(access_token.encode("ascii")).digest()
        payload["ath"] = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()
    if nonce:
        payload["nonce"] = nonce
    return jwt.encode(
        payload,
        PRIVATE_KEY,
        algorithm="ES256",
        headers={"typ": "dpop+jwt", "jwk": public_jwk()},
    )
```

Explanation: `htu` excludes the query string as required by RFC 9449. `ath` is the base64url-encoded SHA-256 hash of the access token, without padding. `jti` is unique per proof. The JWT header declares `typ: dpop+jwt` and carries the public key. In production, load the private key from a hardware-backed store or platform keystore; the environment variable here represents a secret manager injection, not a literal key.

Prerequisites: Python 3.10+, PyJWT 2.8+, cryptography. Install with `pip install PyJWT cryptography`. This code is `NOT_TESTED` here.

### 5.2 Verifying a DPoP proof at the resource server

```python
import hashlib
import base64
import time
import jwt

ALLOWED_ALGS = ["ES256", "RS256"]


def verify_dpop(proof: str, method: str, uri: str, token: str, replay_cache) -> dict:
    header = jwt.get_unverified_header(proof)
    if header.get("typ") != "dpop+jwt" or header.get("alg") not in ALLOWED_ALGS:
        raise ValueError("invalid proof header")
    claims = jwt.decode(proof, header["jwk"], algorithms=[header["alg"]])
    if claims["htm"] != method.upper() or claims["htu"] != uri:
        raise ValueError("proof does not match request")
    digest = base64.urlsafe_b64encode(
        hashlib.sha256(token.encode("ascii")).digest()
    ).rstrip(b"=").decode()
    if claims.get("ath") != digest:
        raise ValueError("access token hash mismatch")
    if abs(int(time.time()) - claims["iat"]) > 60:
        raise ValueError("proof too old or too new")
    key = (header["jwk"].get("kid"), claims["jti"])
    if not replay_cache.add_if_new(key, ttl=120):
        raise ValueError("proof replayed")
    return claims
```

Explanation: the algorithm comes from an allow list, but the token header selects which allowed algorithm is used; this is safe because the key is embedded in the same signed proof and the `typ` is fixed. The verifier checks method, URI, access token hash, time, and replay. Use a shared cache so that `jti` detection works across instances.

### 5.3 Express verification with jose

```javascript
import { jwtVerify, importJWK } from "jose";

async function verifyDpop(req, accessToken) {
  const proof = req.headers["dpop"];
  if (!proof) throw new Error("missing_dpop_proof");
  const protectedHeader = JSON.parse(
    Buffer.from(proof.split(".")[0], "base64url").toString()
  );
  if (protectedHeader.typ !== "dpop+jwt") throw new Error("bad_proof_type");
  const key = await importJWK(protectedHeader.jwk, protectedHeader.alg);
  const { payload } = await jwtVerify(proof, key, {
    algorithms: ["ES256", "RS256"],
  });
  if (payload.htm !== req.method || payload.htu !== expectedUri(req)) {
    throw new Error("proof_mismatch");
  }
  return payload;
}
```

Explanation: the public key is taken from the protected header after the header type is checked. Dependencies: Node 20+, `jose`. This is a lab pattern and is `NOT_TESTED` here.

### 5.4 mTLS at the gateway

A typical deployment terminates mutual TLS at an API gateway. The gateway validates the client certificate, extracts the thumbprint, and forwards a trusted header to the application. Configure the gateway to strip any client-supplied copy of that header. The application compares the thumbprint with the `cnf.x5t#S256` value from the validated token.

## 6. Advanced considerations

### 6.1 Nonces

RFC 9449 defines a `nonce` mechanism. The resource server can return a `DPoP-Nonce` header with a 400 response, and the client must include the nonce in the next proof. This lets the server challenge a client and adds protection against certain replay scenarios. Support varies; implement it when the server requires it.

### 6.2 Key rotation

A client may rotate its DPoP key by generating a new pair and using it on the next token request. The authorization server binds the new token to the new thumbprint. Old access tokens remain bound to old keys until they expire. Keep the old key until all tokens issued with it have expired.

Certificate rotation under RFC 8705 requires registering the new certificate thumbprint or ensuring the new certificate chains to a trusted authority and maps to the same client. There is an overlap window during which both certificates must work.

### 6.3 Browser and mobile constraints

Browsers cannot easily present client certificates. DPoP with the Web Crypto API is the practical choice for single-page applications. Mobile applications can store a private key in the platform keystore and generate proofs, which resists extraction better than file storage.

### 6.4 Interaction with client authentication

Sender constraint is not client authentication. A public client uses PKCE at the token endpoint and DPoP at the API. A confidential service might use private key JWT client authentication and certificate-bound access tokens. These are separate bindings with separate lifecycles. See [[22-Client-Authentication]].

### 6.5 Deployment checklist

Confirm that the authorization server advertises support in metadata, that the resource server verifies proofs or certificates, that replay caches are shared, that tokens carry the correct `cnf` claim, and that clients send the `DPoP` Authorization scheme where required. Test a stolen token without the key; it must fail.

## 7. Common mistakes and misconceptions

- Treating DPoP as a replacement for PKCE.
- Using the same `jti` for multiple proofs.
- Including the query string in `htu`.
- Accepting any algorithm named in the proof header.
- Assuming a bearer token becomes sender-constrained because the client also uses TLS.
- Forgetting to strip gateway-injected certificate headers at the edge.
- Confusing `cnf.jkt` with `cnf.x5t#S256`.
- Losing the private key and assuming the token can still be used.

## 8. Summary

Sender-constrained tokens require proof of possession. DPoP uses a signed JWT proof with method, URI, hash, nonce, and replay fields; mTLS uses a client certificate bound to the token. Both are current mechanisms under RFC 9700 and both turn a copyable token into a device-bound credential. Choose based on client platform and infrastructure, and keep PKCE, audience checks, and short lifetimes as complementary controls.

## 8. Background: from bearer tokens to proof of possession

Bearer tokens became popular because they are simple. RFC 6750 describes a token that anyone who holds it may use. That model fits web APIs well, and it scales because the resource server does not need to track who presented the token. The cost became clear as token theft incidents grew. A token in a log file, a browser extension, or a compromised proxy is immediately reusable.

The security community had already solved a similar problem in other protocols. Kerberos tickets require the presenter to prove possession of a session key. TLS client certificates prove possession of a private key. OAuth 2.0 adopted these ideas in two forms. RFC 8705 (2018) bound tokens to X.509 certificates. RFC 9449 (2023) added an application-layer proof that works where client certificates are impractical.

RFC 9700 (BCP 240, January 2025) recommends sender-constrained tokens as a defence against token replay. It does not require them for every client, because the operational cost is real. A low-value internal API with short-lived tokens may accept bearer tokens. An API that moves money or health data should prefer sender constraint.

> [!important]+ Standards status
>
> Both RFC 9449 and RFC 8705 are published RFCs. Product support varies. Check the authorization server metadata and the resource server's capabilities before choosing one.

## 9. Worked example of token theft

The following lab uses a synthetic client and a local authorization server.

Setup: an API accepts bearer access tokens with a one-hour lifetime. A test harness captures a token from a deliberately instrumented proxy.

Step 1: the attacker sends the captured token to the API in a normal Authorization header. The API accepts it. This demonstrates the baseline weakness.

Step 2: configure the API and client for DPoP. The token now carries a `cnf.jkt` thumbprint. The attacker replays the same token with no DPoP proof. The API rejects it.

Step 3: the attacker replays the token together with a previously captured proof. The API checks `htm`, `htu`, `ath`, and `jti`. If the method or URI differs, or if the `jti` is already in the replay cache, the request fails.

Step 4: repeat the test with mTLS binding. The attacker's token has `cnf.x5t#S256`. Without the matching client certificate, the TLS handshake or the thumbprint check fails.

Record status codes and failure categories only. Do not record tokens or proofs. These are `NOT_TESTED` procedures here; see [[Token-Validation-Lab]] for related exercises.

## 10. Operational considerations

Key storage is the foundation. A DPoP key stored in a file on a shared host is little better than a bearer token. Use a platform keystore, hardware security module, or managed key service. Generate keys inside the store where possible so the private key never appears in application memory as an exportable value.

The replay cache must be shared across all resource server instances. A per-process cache lets an attacker replay a proof against another instance. Use a low-latency distributed store with a time-to-live longer than the accepted proof window. Monitor cache size and failure rate.

Clock skew affects both mechanisms. DPoP proofs carry `iat`, and certificates have validity windows. Keep server clocks synchronised with NTP. A large skew causes valid proofs to be rejected or expired proofs to be accepted.

Plan for key and certificate rotation. Issue new tokens bound to new keys, and let old tokens expire naturally. During a certificate overlap window, accept both thumbprints. Retire the old key only after every token bound to it has expired.

## 11. Validation checklist for reviewers

1. Does the authorization server bind tokens to a key thumbprint or certificate thumbprint?
2. Does the token contain the correct `cnf` claim?
3. Does the client send a fresh proof on every request?
4. Does the verifier check `htm`, `htu`, `ath`, `iat`, and `jti`?
5. Is the proof algorithm restricted to an allow list?
6. Is the `typ` header checked before the key is used?
7. Is the replay cache shared across instances?
8. Does the resource server accept the DPoP Authorization scheme where required?
9. For mTLS, does the gateway validate certificates and strip spoofable headers?
10. Are keys and certificates stored in a protected store?
11. Is there a test that replays a stolen token without the key?
12. Are rotation procedures documented and tested?

A "no" on items 2, 4, or 7 means sender constraint is not actually enforced.

## 12. Relationship to the token lifecycle

Sender constraint applies at issuance and on every use. It does not replace client authentication at the token endpoint, audience validation at the API, or refresh token rotation. It adds a possession requirement to the token itself.

```mermaid
flowchart TD
    A["Client generates key or certificate"] --> B["Token request with proof or certificate"]
    B --> C["AS binds token to thumbprint"]
    C --> D["API request with fresh proof"]
    D --> E{"Proof and binding match"}
    E -->|"No"| F["Reject request"]
    E -->|"Yes"| G["Authorize with audience and scope checks"]
    G --> H["Refresh with new proof"]
    H --> I["Rotation and revocation"]
```

Related notes are [[22-Client-Authentication]], [[23-Token-Audience-and-Issuer]], [[24-Refresh-Token-Rotation]], and [[30-RFC-9700-OAuth-Security-BCP]].

## 13. Nonces and error handling

RFC 9449 defines a nonce mechanism that a resource server can use to challenge a client. When the server needs a nonce, it rejects a request with a 400 response and a `DPoP-Nonce` header. The client then creates a new proof that includes the `nonce` value and retries. The server verifies that the value is one it issued and has not expired.

Implement nonce handling as part of the client library rather than in each endpoint. A retry loop should be bounded to two attempts; an unbounded loop can hide a permanent configuration error. Log nonce challenges as a diagnostic signal. A high rate may indicate clock skew, a misconfigured key, or an attacker probing the endpoint.

Error responses must not include the proof or the access token. Return a short error code such as `invalid_dpop_proof` or `use_dpop_nonce`. Detailed reasons belong in server logs with a token identifier or digest. Consistent error handling prevents an attacker from using the API as an oracle for key validity.

### 13.1 Interaction with token rotation

When a DPoP-bound access token expires, the client refreshes it. The refresh request needs a fresh DPoP proof bound to the same key or to a newly registered key. If the client rotates its DPoP key at the same time as refreshing, the authorization server binds the new token to the new thumbprint. Old tokens remain bound to old keys, so the client must keep old keys until those tokens expire. See [[24-Refresh-Token-Rotation]] for the related refresh family rules.

## 14. Threat model of sender constraint

Spoofing: an attacker presents a stolen token without the key. Proof verification prevents it. Tampering: a modified proof fails signature verification. Repudiation: log proof identifiers and token digests. Information disclosure: the proof carries a public key and a token hash, not secrets. Denial of service: the replay cache can be exhausted; bound its size and rate limit. Elevation of privilege: a token bound to one key cannot be used with another.

Residual risk: malware in the client can use the key. Sender constraint raises the bar from a copyable credential to a device-bound one; it does not make a compromised client safe.

## 15. Decision record

```yaml
mechanism: dpop_for_browsers_mtls_for_services
proof_algorithms: [ES256, RS256]
replay_cache: shared_with_ttl
iat_window_seconds: 60
nonce_support: when_server_requires
key_storage: platform_keystore
rotation_overlap: until_tokens_expire
```

Explanation: the record makes the policy reviewable. See [[30-RFC-9700-OAuth-Security-BCP]].

## 16. Migration to sender constraint

Enable support at the authorization server and resource server before changing clients. Issue new tokens with confirmation data. Update clients to generate proofs or present certificates. Keep bearer tokens valid during the overlap if the product allows it, then require sender constraint for high-value APIs. Monitor proof failures closely during rollout; clock skew and key storage are common problems.

## References

- [RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6750 — The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 7636 — Proof Key for Code Exchange by OAuth Public Clients](https://www.rfc-editor.org/rfc/rfc7636) — IETF. Accessed 2026-11-27.
- [RFC 7638 — JSON Web Key (JWK) Thumbprint](https://www.rfc-editor.org/rfc/rfc7638) — IETF. Accessed 2026-11-27.
- [jose Documentation](https://github.com/panva/jose) — Panva and contributors. Accessed 2026-11-27.
