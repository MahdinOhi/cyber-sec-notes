---
title: JWKS
aliases:
  - JSON Web Key Set
  - JWKS URI
tags:
  - web-security
  - authentication
  - openid-connect
  - jwt
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# JWKS

> [!info]+ Key idea
>
> A JSON Web Key Set, or JWKS, is a published collection of public keys that lets a client verify signed tokens without sharing a secret. The key identifier in a token header selects the right key, which makes rotation possible.

## 1. Fundamentals

### 1.1 The problem JWKS solves

A client that receives a signed ID token needs the provider's public key to verify the signature. Hard-coding one key makes rotation difficult. Sharing a symmetric secret would let the client forge tokens too. A JWKS solves this by publishing public keys at a stable URL. The client fetches the set, selects a key, and verifies. Only the provider holds the private key.

### 1.2 Definition

A JSON Web Key Set is a JSON object with a `keys` array. Each element is a JSON Web Key (JWK), a structure that represents a cryptographic key in JSON form. RFC 7517 defines JWK, and OpenID Connect Discovery defines the `jwks_uri` metadata field that points to the set.

### 1.3 Simple example

An ID token header contains `kid: "key-2026-01"`. The client fetches the provider's JWKS, finds the key whose `kid` is `key-2026-01`, and verifies the signature with it. When the provider rotates keys, it adds a new key and keeps the old one until all tokens signed with it have expired.

### 1.4 Terminology

- JWK: a JSON object representing one key.
- JWKS: a set of JWKs.
- Key ID (`kid`): an identifier that links a token to a key.
- Key type (`kty`): the family of key, such as RSA or EC.
- Algorithm (`alg`): the intended algorithm for the key.
- Public use (`use`): whether the key is for signing (`sig`) or encryption (`enc`).

## 2. Architecture and Technical Internals

### 2.1 A JWKS document

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "key-2026-01",
      "use": "sig",
      "alg": "RS256",
      "n": "EXAMPLE-MODULUS-BASE64URL",
      "e": "AQAB"
    },
    {
      "kty": "EC",
      "kid": "key-2026-02",
      "use": "sig",
      "alg": "ES256",
      "crv": "P-256",
      "x": "EXAMPLE-X-COORDINATE",
      "y": "EXAMPLE-Y-COORDINATE"
    }
  ]
}
```

All values are illustrative. For an RSA key, `n` is the modulus and `e` is the public exponent. For an elliptic curve key, `crv` names the curve and `x` and `y` are the point coordinates. Only public values appear in a JWKS; private parameters must never be published.

### 2.2 How a client uses the set

The following diagram shows the verification path.

```mermaid
flowchart TD
  A["Receive Signed Token"] --> B["Read kid from Unverified Header"]
  B --> C["Fetch JWKS from Provider URI"]
  C --> D["Find Key with Matching kid"]
  D --> E["Confirm kty and alg Are Expected"]
  E --> F["Verify Signature with Public Key"]
  F --> G["Then Validate Claims"]
```

The client reads only the header to find the key. It does not trust any claim until the signature is verified.

### 2.3 Rotation mechanics

Key rotation follows a safe sequence.

1. The provider generates a new signing key and adds its public part to the JWKS.
2. New tokens are signed with the new key and carry its `kid`.
3. The provider keeps the old public key in the JWKS until all tokens signed with it have expired.
4. The provider removes the old key.

Clients must refresh the JWKS when they see an unknown `kid`. If they do not, tokens signed with the new key will fail validation. Refresh should be rate limited to avoid an attacker forcing constant fetches with random key IDs.

### 2.4 Caching and refresh

A client caches the JWKS in memory with a time to live. On an unknown `kid`, it refetches once. If the key is still absent, it rejects the token. This balances freshness with resilience. The HTTP response should include cache headers, but the client must not rely solely on them.

### 2.5 Key selection rules

A safe client applies several rules.

- Match by `kid` exactly.
- Confirm `kty` is the expected family.
- Confirm `alg` matches the configured allowed algorithm.
- Confirm `use` is `sig` for signature verification.
- Reject keys with missing or contradictory fields.

RFC 8725 emphasizes pinning algorithms and rejecting unexpected key types. This prevents an attacker from supplying a key of a type that makes verification weak.

## 3. Security Analysis

### 3.1 JWKS injection

If a client fetches a JWKS from an attacker-controlled URL, the attacker can supply their own public key and forge tokens that the client will accept. Mitigation: take the JWKS URI from a validated discovery document whose issuer is trusted, and use HTTPS.

### 3.2 Algorithm confusion through key type

An attacker may change the token header to name a different algorithm, such as switching from `RS256` to `HS256`, and supply a symmetric key. If the client accepts the header's algorithm and treats the public key as a shared secret, the attacker can forge a signature. Mitigation: pin the algorithm in the client configuration and reject keys whose `alg` does not match.

### 3.3 Unknown key ID handling

A client that falls back to the first key when `kid` does not match may verify with the wrong key. A client that refreshes on every unknown `kid` can be used for denial of service. Mitigation: exact match, one refresh attempt, then reject.

### 3.4 Stale keys

Removing a public key too early breaks validation of tokens that are still valid. Removing it too late extends the value of a compromised private key. Operators choose a retention window longer than the maximum token lifetime.

### 3.5 Private key exposure

A JWKS must contain only public keys. Publishing a private key, even by mistake, lets anyone sign tokens. Mitigation: generate keys in a hardware security module or secure store, publish only public parts, and audit the endpoint output.

### 3.6 Detection

Monitor JWKS fetch failures, unknown key IDs, algorithm mismatches, and sudden changes in the key set. Alert on any key whose `use` or `alg` differs from the established policy.

## 4. Practical Implementation

### 4.1 Fetching a JWKS in Python

```python
import requests

def fetch_jwks(jwks_uri):
    response = requests.get(jwks_uri, timeout=10)
    response.raise_for_status()
    data = response.json()
    if "keys" not in data or not isinstance(data["keys"], list):
        raise ValueError("Invalid JWKS structure")
    return data
```

Explanation: the function fetches the JWKS, raises on HTTP errors, and validates that the document has a `keys` array. Expected output is the JWKS dictionary. A common error is to trust the document without checking its structure.

### 4.2 Selecting a key safely

```python
def select_verification_key(jwks, kid, expected_alg):
    for key in jwks["keys"]:
        if key.get("kid") != kid:
            continue
        if key.get("use", "sig") != "sig":
            continue
        if key.get("alg") != expected_alg:
            continue
        return key
    raise ValueError("No suitable verification key")
```

Explanation: the function matches the key ID and enforces the expected algorithm and use. Expected output is a JWK dictionary. A common error is to return a key based only on `kid` without checking `alg`.

### 4.3 Vulnerable and corrected verification setup

Here is a vulnerable pattern that trusts the token's algorithm header.

```python
# Vulnerable: algorithm chosen from the untrusted token header.
def vulnerable_verify(token, key, header):
    return verify_signature(token, key, algorithm=header["alg"])
```

Here is the corrected pattern.

```python
# Corrected: algorithm fixed by client policy.
def safe_verify(token, key, expected_alg="RS256"):
    if key.get("alg") != expected_alg:
        raise ValueError("Unexpected key algorithm")
    return verify_signature(token, key, algorithm=expected_alg)
```

The vulnerable function lets an attacker select a weak or confused algorithm. The corrected function pins the algorithm and checks the key. `verify_signature` is a placeholder for a trusted library call.

### 4.4 Lab verification checklist

1. Confirm the JWKS endpoint returns only public parameters.
2. Confirm a token with an unknown `kid` is rejected or triggers one refresh.
3. Confirm a key with the wrong `alg` is rejected.
4. Confirm rotation works when a new key is added.
5. Confirm an old key is retained until token expiry.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Hardware-backed keys

High-value providers store signing private keys in a hardware security module. The public part still appears in the JWKS. Rotation and access controls on the module become part of the security boundary.

### 5.2 Multiple keys and multiple algorithms

A provider may publish both RSA and elliptic curve keys during a migration. Clients must support the algorithms they are configured for and reject the rest. Publishing many algorithms increases the testing burden and the chance of a confusion bug, so migrations should be short.

### 5.3 Federation and distributed trust

In a federated identity system, many providers publish JWKS documents. A relying party validates each against a trusted federation metadata document. This adds a trust chain but scales better than pairwise configuration.

### 5.4 Standards direction

RFC 7517 defines JWK and JWKS. RFC 7518 defines the algorithms and key parameters. RFC 8725 records current best practices. OpenID Connect Discovery defines how clients find the JWKS URI. These documents are stable; the main evolution is in operational practice around rotation and hardware protection.

## 6. Worked Examples and Deeper Analysis

### 6.1 Why public key distribution matters

A symmetric secret used to verify tokens gives the verifier the power to create tokens. That is unacceptable when the verifier is an untrusted client or a third-party service. Public key cryptography separates the two abilities: the provider signs with a private key that never leaves its secure store, and every verifier receives only the public key. A JWKS is the standard container for publishing those public keys.

This design has a second benefit. Many verifiers can fetch the same document without a per-client provisioning step. When the provider adds a key, every verifier can learn it from one place. This is why OIDC Discovery names the JWKS URI rather than embedding keys in the metadata document itself.

### 6.2 JWK parameters in detail

A JWK represents a key as a JSON object. The parameters differ by key type.

| Parameter | Meaning | Applies to |
|---|---|---|
| `kty` | Key type, such as RSA or EC | All keys |
| `kid` | Key identifier selected by token header | All keys |
| `use` | Intended use, `sig` or `enc` | All keys |
| `alg` | Intended algorithm, such as RS256 | All keys |
| `key_ops` | Allowed operations array | All keys |
| `n` | RSA modulus | RSA |
| `e` | RSA public exponent | RSA |
| `crv` | Elliptic curve name | EC |
| `x`, `y` | Elliptic curve point coordinates | EC |
| `x5c` | X.509 certificate chain | Optional for all |

A verifier must confirm that `kty` matches the expected family and that `alg` matches the configured policy. A key with `use` set to `enc` must not be used for signature verification. Private parameters such as `d` for RSA or EC must never appear in a published JWKS. Their presence indicates a serious key management error.

### 6.3 A local JWKS inspection walkthrough

The following commands are templates for a local provider on `127.0.0.1`. They are not captured output.

```bash
curl -s http://127.0.0.1:9000/jwks
```

Purpose: fetch the JWKS document. The expected output is a JSON object with a `keys` array. Verify that no private parameters are present. A common error is to fetch the document over plain HTTP on a remote host, which permits tampering.

```bash
python -c "import jwt, requests; d=requests.get('http://127.0.0.1:9000/jwks').json(); print([k['kid'] for k in d['keys']])"
```

Purpose: list the key identifiers from the JWKS. The `requests` library fetches the document, and the list comprehension prints each `kid`. Expected output is a list of strings. A common error is to assume the first key is always the current signing key.

### 6.4 Case study: algorithm confusion

A provider publishes an RSA key with `alg` set to `RS256`. A client verifies with a library but passes the token header's `alg` value into the library instead of a fixed policy. An attacker changes the header to `HS256` and signs the token using the RSA public key bytes as an HMAC secret. Because the verifier now expects a symmetric algorithm, the forged signature passes. The fix is to pass an explicit allowed algorithm list to the library, as shown in Section 4.3. RFC 8725 documents this class of attack. A test suite should include a token with a mismatched algorithm and assert rejection.

### 6.5 Case study: premature key removal

A provider rotates keys and removes the old public key immediately. Tokens signed with the old key are still valid for another hour. Clients that cached the old JWKS continue to work, but clients that refetch reject valid tokens until the cache is cleared. Users are logged out unexpectedly. The fix is to keep the old public key in the JWKS until every token signed with it has expired, plus a safety margin for clock skew.

### 6.6 Key generation and storage practices

Providers should generate signing keys with a cryptographically secure generator and sufficient size. For RSA, a modulus of at least 2048 bits is standard. For elliptic curves, P-256 or stronger is appropriate. Private keys should live in a hardware security module or a protected key store with access logging. The public half is exported as a JWK and published.

Key generation should be an audited operation. New keys should be added to the JWKS before they are used, so verifiers can fetch them in advance. A staged rollout reduces the chance of validation failures.

### 6.7 Verifier caching policy

A verifier needs a predictable caching policy.

1. Fetch the JWKS at client startup or first use.
2. Cache the keys in memory with a time to live measured in minutes.
3. On an unknown key ID, refetch once and retry verification.
4. If the key is still missing, reject the token and log the event.
5. Rate limit refetches so an attacker cannot force constant network traffic.
6. Refresh the JWKS when discovery metadata changes.

This policy balances freshness with resilience. A verifier that refetches on every token is slow and can be used for denial of service. A verifier that never refetches breaks during rotation.

### 6.8 Testing checklist for a local lab

1. Publish a JWKS with two keys and confirm the client selects the one named by `kid`.
2. Change a token's `kid` to an unknown value and confirm one refresh occurs.
3. Change the token algorithm and confirm rejection.
4. Add a third key and confirm the client can verify tokens signed with it.
5. Publish a key with `use` set to `enc` and confirm the client refuses it for signing.
6. Confirm no private parameters appear in the document.

Record the actual behavior observed. If a step is not run, mark it as untested rather than describing an assumed result.

### 6.9 Common errors

- Publishing the entire key pair instead of only the public part.
- Using the same key for signing and encryption without separating `use`.
- Trusting the token's `alg` header instead of a configured policy.
- Falling back to the first key when `kid` does not match.
- Removing old keys before token expiry.
- Fetching JWKS over an untrusted channel without validating discovery first.

Each error maps to a specific test, so a small automated suite can prevent all of them.

## 7. Design Review Checklist

A reviewer should confirm the following points for both providers and verifiers.

1. The JWKS contains only public key parameters.
2. Each key has a unique `kid` and an explicit `use` of `sig` for signing keys.
3. The verifier pins the allowed algorithm and does not trust the token header alone.
4. The verifier matches `kid` exactly and does not fall back to the first key.
5. The verifier refetches at most once on an unknown `kid` and rate limits refetches.
6. Old public keys remain published until all tokens signed with them have expired.
7. New keys are added to the JWKS before they are used to sign tokens.
8. Private keys are stored in a protected key store with access logging.
9. The JWKS URI comes from a validated discovery document and uses HTTPS.
10. Monitoring alerts on unexpected key set changes and algorithm mismatches.

Test these points against a local provider. Confirm that a token signed with a new key is accepted after one refresh, that a token with a wrong algorithm is rejected, and that a key marked `enc` is not used for verification. Record observed behavior and mark untested steps.

## 8. Final Notes

A JWKS endpoint is a high-value target for an attacker. If an attacker can modify the published keys, they can mint tokens that every client accepts. Protect the endpoint with the same controls as a signing key store: restricted write access, audit logging, integrity monitoring, and HTTPS in production. A content security policy cannot help here because the document is fetched by a server, but transport protection and access control are essential.

Finally, treat key identifiers as opaque strings. Do not encode meaning such as dates into them unless the client ignores that meaning. A client should select keys only by exact match and configured policy, never by interpreting the value.

## Summary

A JWKS publishes public keys so clients can verify signed tokens without shared secrets. Select keys by exact `kid`, pin the expected algorithm and key type, cache with a bounded refresh on unknown IDs, and publish only public parameters. Rotation works by overlapping old and new keys until old tokens expire.

## References

- [RFC 7517: JSON Web Key](https://www.rfc-editor.org/rfc/rfc7517) — IETF, May 2015. Accessed 2026-11-26.
- [RFC 7518: JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518) — IETF, May 2015. Accessed 2026-11-26.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, November 2020. Accessed 2026-11-26.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation, 8 November 2014. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF, May 2015. Accessed 2026-11-26.
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
