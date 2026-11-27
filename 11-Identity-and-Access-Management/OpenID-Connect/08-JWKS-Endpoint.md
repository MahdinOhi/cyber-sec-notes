---
title: JWKS Endpoint
module: Identity and Access Management
category: OpenID Connect
difficulty: Intermediate
tags:
  - openid-connect
  - jwks
  - jwk
  - keys
  - signature
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - OpenID Connect Discovery 1.0
  - JSON Web Key RFC 7517
---

# JWKS Endpoint

> [!info]+ Key idea
>
> The JWKS endpoint publishes the public keys a relying party uses to verify provider signatures. The client fetches keys from the discovered jwks_uri, caches them, and selects the right key by key identifier. Keys from any other source must be rejected.

## Why a key distribution endpoint exists

An ID token is signed with a private key held by the provider. The relying party needs the matching public key to verify the signature. The provider must publish that public key somewhere.

OpenID Connect solves this with the `jwks_uri` metadata field. The value is an HTTPS URL that returns a JSON Web Key Set, shortened to JWKS. A JWK Set is a collection of JSON Web Keys, shortened to JWKs. Each key has fields that describe its type and intended use.

This design separates key publication from token issuance. A provider can rotate keys without changing the token endpoint. A client can cache keys and verify tokens offline. A token can carry a key identifier so the client knows which key to use.

> [!warning]+ Public keys only
>
> The discovery specification states that the JWK Set must not contain private or symmetric key values. It contains public verification keys. If a document contains a `d` parameter for RSA or a `k` parameter for a symmetric key, reject it.

## The JWKS document

A JWK Set is a JSON object with a `keys` member. The value is an array of JWK objects.

A synthetic RSA public key follows. The values are shortened placeholders, not real key material.

```json
{
  "keys": [
    {
      "kty": "RSA",
      "use": "sig",
      "alg": "RS256",
      "kid": "synthetic-key-2026-01",
      "n": "synthetic-modulus-value",
      "e": "AQAB"
    },
    {
      "kty": "EC",
      "use": "sig",
      "alg": "ES256",
      "kid": "synthetic-key-2026-02",
      "crv": "P-256",
      "x": "synthetic-x-coordinate",
      "y": "synthetic-y-coordinate"
    }
  ]
}
```

Field meanings follow.

- `kty`. The key type. `RSA` and `EC` are common.
- `use`. The intended use. `sig` means signature. `enc` means encryption.
- `alg`. The algorithm the key is intended for.
- `kid`. The key identifier. A case-sensitive string. It lets the client choose a key.
- `n` and `e`. RSA modulus and exponent.
- `crv`, `x`, and `y`. Elliptic curve name and coordinates.
- `x5c`. An optional array of X.509 certificate values.

The `use` field is required when the JWK Set contains both signing and encryption keys. Discovery states this requirement. Using one key for both purposes is not recommended.

The `kid` value appears in the JOSE header of a signed token. The client reads the header, finds the matching key, and verifies. A token with an unknown `kid` should trigger a key refresh.

## How keys are used in a token

A signed JWT has three parts. The header, the payload, and the signature are separated by dots. The header is a JSON object encoded in base64url.

A synthetic header follows.

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "synthetic-key-2026-01"
}
```

The client follows these steps.

1. Parse the header and read `alg` and `kid`.
2. Check that `alg` is in the local allow list.
3. Find the key in the cached JWK Set by `kid`.
4. If no key matches, refresh the JWK Set once.
5. Verify the signature with the matching public key.
6. Only then parse and validate the claims.

The order matters. A client must not select a key from a header-supplied URL. The header is untrusted input. Only the discovered `jwks_uri` is a trusted source.

> [!important]+ Header parameters are not key sources
>
> OpenID Connect Core says ID tokens should not use the `x5u`, `x5c`, `jku`, or `jwk` header fields. Key references should be communicated in advance through discovery and registration. A token that asks the client to fetch a key from an arbitrary URL is a red flag.

## Architecture diagram

The following diagram shows how the JWKS endpoint fits into validation. Node IDs are quoted and no semicolons appear.

```mermaid
flowchart TD
  A["Discovery document provides jwks_uri"] --> B["Client fetches JWK Set over TLS"]
  B --> C["Validate HTTPS and cache keys"]
  C --> D["Authorization endpoint issues signed ID token"]
  D --> E["Token JOSE header carries kid and alg"]
  E --> F["Client checks alg against allow list"]
  F --> G["Client selects key by kid"]
  G --> H["Client verifies signature"]
  H --> I["Client validates claims"]
  G --> J["Unknown kid triggers key refresh"]
  J --> B
```

Read the diagram carefully. The key fetch happens before signature verification. The key refresh path returns to the fetch step. Claim validation happens only after the signature is verified.

## Full authentication flow with key use

The complete flow below shows where keys are fetched and used.

```mermaid
sequenceDiagram
  participant RP as Relying Party
  participant OP as OpenID Provider
  participant U as End User and Browser

  RP->>OP: Fetch discovery document
  OP->>RP: jwks_uri value
  RP->>OP: GET JWK Set
  OP->>RP: Public keys
  U->>RP: Request login
  RP->>U: Redirect to authorization endpoint
  U->>OP: Authentication request
  OP->>U: Authenticate user and obtain consent
  U->>RP: Callback with code
  RP->>OP: Token request
  OP->>RP: Signed ID token with kid
  RP->>RP: Select key and verify signature
  RP->>RP: Validate issuer audience time and nonce
  RP->>U: Create session
```

Note that key fetch happens before the user starts the login. A client that fetches keys during validation adds latency at the worst moment.

## Key rotation

Providers rotate signing keys. Rotation is normal and necessary. A good rotation overlaps old and new keys.

The sequence is as follows.

1. The provider generates a new key pair.
2. The provider publishes the new public key at `jwks_uri` while keeping the old key.
3. The provider starts signing new tokens with the new key and a new `kid`.
4. Clients that refresh on unknown `kid` find the new key.
5. After the old tokens expire, the provider removes the old key.

A client that caches keys forever fails at step three. A client that refreshes on every token wastes resources. A bounded refresh on unknown `kid` is the right balance.

> [!note]+ Overlap window
>
> The old key must stay published until every token signed with it has expired. Removing it early causes validation failures for valid tokens. The overlap window is at least the maximum ID token lifetime.

## Security analysis

### Assets

The private signing keys are the provider's most important asset. The public keys in JWKS are not secret, but their integrity is critical. A client that trusts a wrong public key trusts a wrong provider.

### Threats and mitigations

| Threat | Impact | Mitigation |
|---|---|---|
| Key substitution | Attacker tokens accepted | Fetch keys only from discovered jwks_uri |
| Algorithm confusion | Signature check bypassed | Local algorithm allow list |
| Header URL injection | Client fetches attacker key | Never use jku, jwk, or x5u from token header |
| Cache poisoning | Wrong key used for long time | TLS, integrity checks, bounded TTL |
| Private key exposure | Full provider impersonation | Hardware key store and rotation |
| Stale key after rotation | Valid tokens rejected | Refresh on unknown kid |

Cross-JWT confusion is a related problem. A token issued for one purpose may be used in another. Explicit token types and strict audience checks help. See [[29-Signature-and-Algorithm-Confusion]] and [[30-Key-Substitution]].

### Residual risk

A compromised provider key cannot be fixed by the client. Clients can reduce impact by detecting unexpected `kid` values and by checking issuer and audience. A short token lifetime reduces the usable window of a forged token.

## Practical example: parsing a JWK Set and selecting a key

The following Python example parses a synthetic JWK Set and selects a key by identifier. It uses the standard library for parsing. It does not implement signature verification. A production system must use a maintained JOSE library.

Purpose. Show safe key selection without trusting token headers as key sources.

Prerequisites. Python 3.9 or later.

Dependencies. Standard library only. Recommended production libraries include PyJWT or Authlib with cryptography.

Installation. No install step for this example.

```python
import json
import os

synthetic_jwks = {
    "keys": [
        {
            "kty": "RSA",
            "use": "sig",
            "alg": "RS256",
            "kid": "synthetic-key-2026-01",
            "n": "synthetic-modulus",
            "e": "AQAB"
        }
    ]
}

ALLOWED_ALGS = {"RS256", "ES256"}
ALLOWED_KTY = {"RSA", "EC"}

def select_key(jwks, header):
    alg = header.get("alg")
    kid = header.get("kid")
    if alg not in ALLOWED_ALGS:
        raise RuntimeError("Algorithm not allowed")
    if not kid:
        raise RuntimeError("Key identifier missing")

    candidates = [key for key in jwks.get("keys", []) if key.get("kid") == kid]
    if len(candidates) != 1:
        raise RuntimeError("Key identifier not unique or not found")

    key = candidates[0]
    if key.get("use") != "sig":
        raise RuntimeError("Key is not a signing key")
    if key.get("kty") not in ALLOWED_KTY:
        raise RuntimeError("Key type not allowed")
    if key.get("alg") and key.get("alg") != alg:
        raise RuntimeError("Key algorithm mismatch")
    return key

header = json.loads(os.environ.get(
    "SYNTHETIC_JOSE_HEADER",
    '{"alg":"RS256","typ":"JWT","kid":"synthetic-key-2026-01"}'
))

selected = select_key(synthetic_jwks, header)
print("selected kty:", selected["kty"])
print("selected kid:", selected["kid"])
```

Explanation of the code.

- The JWK Set is synthetic and contains only public key fields.
- The algorithm is checked against a local allow list before a key is selected.
- A missing `kid` is an error. A missing identifier makes key selection ambiguous.
- Exactly one key must match. Duplicate identifiers are a configuration error.
- The `use` field must be `sig`. An encryption key must not verify signatures.
- The key type is checked against a local allow list.
- The key's `alg` is compared with the header when present.
- The function returns key metadata only. The caller must still verify the signature.

Execution.

```bash
python3 select_key.py
```

Expected output format. Two lines. Illustrative output follows. It is not captured output.

```text
selected kty: RSA
selected kid: synthetic-key-2026-01
```

Error handling. Every check raises `RuntimeError`. A production client maps these to a failed login and logs the reason without token values.

Security considerations. Never fetch a key from a URL in the token header. Never use a symmetric key from JWKS. Never skip signature verification after a successful key lookup.

Limitations. The example does not fetch the JWK Set over HTTP. It does not implement cache refresh. It does not verify a signature. Code status: NOT_TESTED in this note.

Testing. Change the header algorithm to `HS256` and confirm rejection. Change the `kid` to an unknown value and confirm the not-found error.

## JOSE concepts behind the JWK Set

To understand JWKS, you need three related JOSE standards. JOSE stands for JSON Object Signing and Encryption.

JSON Web Key, or JWK, is a JSON structure that represents a cryptographic key. It describes the key type, the intended use, the algorithm, and the key material. For an RSA public key, the material is a modulus and an exponent. For an elliptic curve key, it is a curve name and two coordinates.

JSON Web Signature, or JWS, is a structure for signed data. It uses a header, a payload, and a signature. The header carries the algorithm and often the key identifier. The signature covers the encoded header and the encoded payload.

JSON Web Token, or JWT, is a compact claims container. An ID token is a JWT secured with JWS. The claims are the payload of the JWS.

The JWK Set ties them together. The token header names a key. The JWK Set supplies that key. The JWS structure defines how the signature is computed and checked.

Key identifiers are not cryptographic values. They are labels. An attacker can choose any label in a forged token. That is why the client must find the key in its own cached set. A lookup that falls back to a URL from the token header defeats the design.

The `use` and `alg` fields add constraints. A key marked for signature must not be used for encryption. A key marked for RS256 should not be used with another algorithm. These fields are hints from the provider. The client's local policy is still authoritative.

X.509 certificates may be included with `x5c`. The discovery specification says the bare key values must still be present and must match the certificate. A client normally uses the raw key fields. Certificate chain validation is an extra decision that belongs to the deployment policy.

## Key publication and rotation operations

A provider operates the JWKS endpoint as part of its key lifecycle. The lifecycle has three rules.

Rule one is publish before use. A new public key must appear at the endpoint before any token is signed with the matching private key. A client that refreshes on an unknown identifier then finds the key.

Rule two is overlap. The old key stays published until every token signed with it has expired. The maximum ID token lifetime sets the minimum overlap. Providers often keep keys for days.

Rule three is stability of the endpoint URL. The `jwks_uri` value should change rarely. Clients cache it from discovery. A change requires metadata refresh on the client side.

Rotation is triggered by time or by an incident. Time-based rotation follows a schedule. Incident-based rotation follows a suspected key compromise. In the second case, the provider also revokes tokens and asks clients to refresh keys.

Clients should treat the JWKS fetch as a bounded operation. Use a timeout. Limit the response size. Reject a JWK Set with duplicate identifiers. Reject keys that contain private material. Reject symmetric keys. Cache the validated set.

A useful cache design stores two entries. The first is the active set. The second is a recently retired set kept for a short period. This helps during a rotation overlap when a client refreshes and loses an older key.

## Worked scenario: an unknown key identifier

Consider a synthetic relying party with a cached JWK Set containing `synthetic-key-2026-01`. A login completes and the token endpoint returns an ID token with `kid` equal to `synthetic-key-2026-02`.

The client follows a defined path. It reads the header. It checks that the algorithm is RS256, which is in its allow list. It looks for the identifier in the cache. The lookup fails.

The client does not reject the token immediately. It performs one refresh of the JWK Set from the discovered `jwks_uri`. The refreshed set contains both keys. The lookup now succeeds. The client verifies the signature and continues claim validation.

If the refresh also fails to find the key, the client rejects the token. It logs the issuer and the identifier. It does not log the token. The event is useful for detecting misconfiguration or an attack.

Now consider a malicious token. The header contains a `jku` value pointing to an attacker site and an unknown `kid`. A correct client ignores `jku`. It refreshes only from its discovered URL. If the key is still unknown, it rejects the token.

Now consider an algorithm confusion attempt. The header says `HS256` and supplies a key that is actually the RSA public modulus. A client with a local algorithm allow list rejects HS256 before it tries any key. A client without the allow list may treat the public key bytes as an HMAC secret and accept a forged signature. This is why algorithm checking precedes key selection.

Now consider a stale cache during rotation. The provider published the new key but removed the old one too early. A token signed with the old key arrives. The client refreshes and still cannot find the key. The token is rejected. The provider must fix the overlap window. The client behaviour is correct.

## Common mistakes and misconceptions

Mistake one. Fetching the key named by the `jku` header. The header is attacker-controlled. Only the discovered `jwks_uri` is trusted.

Mistake two. Allowing `alg=none`. An unsigned token has no integrity. The only narrow exception is a code flow where the client explicitly requested none at registration.

Mistake three. Treating a JWK Set as secret. It contains public keys. Its integrity matters, not its confidentiality.

Mistake four. Using the same key for signing and encryption. Discovery says this is not recommended. Separate keys give clearer trust boundaries.

Mistake five. Never refreshing keys. Rotation will break logins.

Mistake six. Refreshing keys on every failure without a limit. An attacker can send many bad tokens and cause a fetch storm. Use one refresh per unknown key with a rate limit.

## Advanced considerations

Hardware security modules hold private keys in production. The public half is published in JWKS. Rotation is often automated. The client sees only a new `kid`.

A provider may publish X.509 certificates with `x5c`. The bare key values must still be present and must match the certificate. A client that validates the certificate chain adds another trust decision. Most OpenID Connect clients rely on the raw key fields instead.

Multi-tenant providers publish a JWK Set per issuer. A cache keyed only by host will mix tenants. The cache key must include the full issuer string.

JWKS endpoints should support CORS because JavaScript clients fetch them directly. They should set cache headers that allow bounded caching. A very long cache lifetime prevents rotation. A very short one wastes bandwidth.

Audit logs should record key identifier, issuer, validation result, and refresh events. They must not record private key material or token values.

## Operational details of the key endpoint

The JWKS endpoint is small but operationally important. A few details make the difference between smooth rotation and a login outage.

Response size matters. A provider with many active keys publishes a large set. A client should limit the size it accepts. An unbounded fetch can exhaust memory. A size limit also reduces the impact of a malicious endpoint.

Cache headers matter. A provider may set a max-age value. The client should respect it but keep its own upper bound. A very long provider max-age can prevent a client from seeing a new key. A bounded refresh on unknown identifier is still needed.

Key ordering matters for debugging. A set that contains both active and retired keys should mark them with clear identifiers. The identifier is the only selection signal the client has. Reusing an identifier for a different key is a serious error. It can make a client verify with the wrong key.

Key material must be public. A set that contains a private exponent or a symmetric secret must be rejected. Such a document indicates a serious provider misconfiguration.

Error handling matters. A failed fetch should not delete the cached set. Deleting valid keys on a transient network error causes every login to fail. Keep the last known good set until a successful refresh replaces it.

Testing matters. A lab should simulate rotation by adding a new key and changing the signing key. The client should refresh once and continue. A lab should also simulate an unknown identifier that never resolves. The client should reject the token and log the event.

These details are not in the core flow diagrams. They appear in production.

## Final guidance

Key handling rewards conservative choices. Fetch keys only from the discovered endpoint. Cache them with a bounded lifetime. Refresh once on an unknown identifier. Keep the last good set on a transient failure. Reject private or symmetric key material. Enforce a local algorithm allow list before you select a key. Each rule removes a path that attackers have used in real incidents.

## Why key trust cannot be delegated to the token

A signed token contains a header that names the key used to sign it. It is natural to read that header and then look for the key. The dangerous step is asking the token where to find the key. JOSE headers can carry URLs and embedded keys. Those fields are part of the untrusted token. A forged token can point to a key controlled by the attacker.

OpenID Connect addresses this by fixing the source of keys in advance. Discovery provides `jwks_uri`. Registration provides client keys. The token may name a key by identifier, but it may not choose the source. The client looks in its own set. An unknown identifier triggers a refresh from the same fixed URL.

This design is an example of a broader rule. A protocol message should never be allowed to supply its own trust anchor. The trust anchor comes from configuration that was validated earlier. The message only selects among values the client already trusts.

The same rule appears in other parts of OpenID Connect. The issuer in an ID token is checked against the configured issuer. The audience is checked against the registered client identifier. The redirect URI is checked against the registered value. In each case, configuration wins over message content.

A client that follows this rule has a short list of trusted inputs. That list is easier to review and easier to monitor. A client that follows message-supplied URLs has a trust boundary that moves with every request. That is not a boundary at all.

## Summary

The JWKS endpoint publishes public verification keys. Each key has a type, use, algorithm, and identifier. The client selects a key by `kid` from the token header, but only from the discovered `jwks_uri`. Keys are cached and refreshed on an unknown identifier. The local algorithm allow list and exact issuer checks stop substitution and confusion attacks.

The next note covers the authorization and token endpoints.

## References

- [OpenID Connect Discovery 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [OpenID Connect Core 1.0 incorporating errata set 2](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. 15 December 2023. Accessed 2026-11-27.
- [JSON Web Key, RFC 7517](https://www.rfc-editor.org/rfc/rfc7517) — IETF. May 2015. Accessed 2026-11-27.
- [JSON Web Signature, RFC 7515](https://www.rfc-editor.org/rfc/rfc7515) — IETF. May 2015. Accessed 2026-11-27.
- [JSON Web Algorithms, RFC 7518](https://www.rfc-editor.org/rfc/rfc7518) — IETF. May 2015. Accessed 2026-11-27.
- [JSON Web Token Best Current Practices, RFC 8725](https://www.rfc-editor.org/rfc/rfc8725) — IETF. February 2020. Accessed 2026-11-27.
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
