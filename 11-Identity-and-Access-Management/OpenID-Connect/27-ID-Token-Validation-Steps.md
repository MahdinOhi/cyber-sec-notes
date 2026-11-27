---
title: ID Token Validation Steps
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - id-token
  - validation
  - security
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://openid.net/specs/openid-connect-discovery-1_0.html
  - https://www.rfc-editor.org/rfc/rfc9700
---

# ID Token Validation Steps

> [!info]+ Key idea
>
> An ID token is accepted only after a fixed sequence: establish expected values, verify the signature with a key from discovery, then check issuer, audience, time, nonce, and authentication context. Every step is mandatory, and a failure at any step rejects the token.

## Introduction

Validation is the process of deciding whether an ID token may be trusted for a specific login. It is not a single operation. It is a sequence of checks that together establish who issued the token, who it is about, who it was intended for, when it was issued, and whether it belongs to the browser request that is being completed.

This note presents the full sequence and implements it with maintained libraries in Python and Node.js. The sequence follows OpenID Connect Core 1.0, section 3.1.3.7, and incorporates the current OAuth security guidance in RFC 9700. It is the most important note in this category because every login decision depends on it.

> [!warning]+ Decoding is not validation
>
> Splitting a JWT on dots and reading the payload proves nothing. An attacker can construct any payload and sign it with a key they control. Never treat a decoded `sub`, `iss`, or `exp` value as verified. Use a maintained library with an explicit algorithm allow-list, a trusted key source, and the expected claim values supplied by your own configuration.

## What You Must Know Before Validating

A relying party cannot validate a token in isolation. It needs a set of expected values gathered before the login started.

- The expected issuer, loaded from trusted configuration.
- The client identifier registered with the provider.
- The nonce created for this browser session.
- The authentication request details, including requested ACR values and maximum age.
- The signing algorithms the application is willing to accept.
- The location of the provider's JWK Set, read from discovery.

These values are inputs to validation, not outputs. A design that derives them from the token circular defeats the purpose. In particular, the issuer must not be taken from the token or from an untrusted authorization response; RFC 9207 describes how the provider can return the issuer in the authorization response as an additional signal, but the application still compares it with its own configuration.

## The Validation Sequence

The following numbered list is the full sequence for the authorization code flow. Step one prepares the inputs. Steps two and three establish cryptographic trust. Steps four through twelve establish contextual trust.

1. Confirm the token is a compact JWT with three parts, or handle decryption first if the provider uses JWE.
2. Read the protected header and confirm the algorithm is on your allow-list.
3. Verify the signature with a key fetched from the provider's JWK Set at the fixed discovery address.
4. Check that `iss` matches the configured issuer exactly.
5. Check that `aud` contains your client identifier. If `azp` is present, check that it also equals your client identifier.
6. Check that `exp` is in the future and that `iat` is not implausibly far in the future.
7. Check `nbf` if present, and any maximum lifetime configured by your policy.
8. Check that `nonce` matches the value stored for this browser session, and consume it once.
9. If you requested ACR values, check that the returned `acr` satisfies the requirement.
10. If you used `max_age`, check that `auth_time` is recent enough.
11. Check that `sub` is present and non-empty, and look up the local account by issuer and subject.
12. Apply any profile-specific checks, such as `at_hash` in the hybrid flow, then create the local session only if all checks passed.

Steps two and three are often combined inside a library call. That is fine as long as the library receives the allow-list and the key source from your configuration. Steps four through ten can also be performed by the library when you pass the expected values. The important thing is that all of them happen, and that failures reject the token.

## Validation Flow Diagram

The diagram below shows the decision gates. Each gate must pass before the next one is reached.

```mermaid
flowchart TD
  A["ID token arrives"] --> B["Check structure and algorithm"]
  B --> C["Verify signature with trusted JWK"]
  C --> D["Check issuer"]
  D --> E["Check audience and azp"]
  E --> F["Check expiration and issued at"]
  F --> G["Check nonce once"]
  G --> H["Check auth time and ACR"]
  H --> I["Check subject and local account"]
  I --> J["Create local session"]
  B --> X["Reject token"]
  C --> X
  D --> X
  E --> X
  F --> X
  G --> X
  H --> X
  I --> X
```

The left-to-right path is the success path. Every gate also has a reject edge. A common implementation error is to treat one of the middle gates as a warning instead of a rejection. There is no partial acceptance of an ID token.

## Why Each Step Exists

### Signature and Algorithm

The signature establishes that the token was created by the holder of a private key. It does not establish which issuer that key belongs to until you use the key published by the expected issuer and check the issuer claim. The algorithm allow-list prevents an attacker from choosing a weaker verification path. [[29-Signature-and-Algorithm-Confusion]] explains the attack in detail.

The key source must be fixed. Use the `jwks_uri` value from discovery, fetched over HTTPS, and never a URL or key embedded in the token. [[30-Key-Substitution]] covers the attack that exploits a flexible key source.

### Issuer and Audience

The issuer check stops a token from a different provider, including another tenant of the same provider. The audience check stops a token intended for a different client. Both compare exact strings. Together they answer whether this token was meant for this application. [[28-Issuer-and-Audience-Validation]] gives the detailed rules.

### Time

The expiration check limits the window in which a stolen token is useful. The issued-at check detects implausible values. A small leeway handles clock skew. Authentication time and ACR answer assurance questions rather than freshness alone. [[24-Expiration-and-Issued-At]] and [[25-Nonce-and-Auth-Time]] cover these claims.

### Nonce

The nonce binds the token to the request that the browser just started. It must match the stored value and be consumed once. This is the step that detects a replayed or substituted token whose signature and other claims are otherwise perfect.

### Subject

The subject determines which local account is being signed in. Look it up as a pair with the issuer, never by email address. If no local account exists, either create one through a verified provisioning process or reject the login. Automatically creating an account from an arbitrary subject is acceptable only when the provider is trusted and the registration policy permits it.

## Complete Python Implementation

Purpose: validate an ID token with every required check using maintained libraries. Prerequisites: Python 3.9 or later, a local test provider, and a synthetic client registration. Dependencies: `PyJWT`, `requests`. Installation: `python -m pip install PyJWT requests`. All endpoints, identifiers, and expected values come from environment variables; no secret or token is stored in source.

```python
import os
import secrets
import time
import jwt
import requests

ISSUER = os.environ["OIDC_ISSUER"]
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]
ALLOWED_ALGS = ["RS256"]
LEEWAY = 30

def load_metadata():
    url = ISSUER.rstrip("/") + "/.well-known/openid-configuration"
    meta = requests.get(url, timeout=10).json()
    if meta.get("issuer") != ISSUER:
        raise ValueError("Discovery issuer mismatch")
    return meta

def load_keys(jwks_uri):
    return requests.get(jwks_uri, timeout=10).json()["keys"]

def select_key(keys, kid):
    for key in keys:
        if key.get("kid") != kid:
            continue
        if key.get("use") not in (None, "sig"):
            continue
        if key.get("alg") not in (None, *ALLOWED_ALGS):
            continue
        return jwt.algorithms.RSAAlgorithm.from_jwk(key)
    raise ValueError("No suitable signing key")

def validate(token, expected_nonce, max_age=None, required_acr=None):
    header = jwt.get_unverified_header(token)
    if header.get("alg") not in ALLOWED_ALGS:
        raise ValueError("Algorithm not allowed")
    meta = load_metadata()
    key = select_key(load_keys(meta["jwks_uri"]), header.get("kid"))
    claims = jwt.decode(
        token,
        key,
        algorithms=ALLOWED_ALGS,
        issuer=ISSUER,
        audience=CLIENT_ID,
        leeway=LEEWAY,
        options={"require": ["iss", "sub", "aud", "exp", "iat"]},
    )
    received_nonce = claims.get("nonce")
    if not isinstance(received_nonce, str) or not secrets.compare_digest(
        received_nonce, expected_nonce
    ):
        raise ValueError("Nonce mismatch")
    if "azp" in claims and claims["azp"] != CLIENT_ID:
        raise ValueError("azp mismatch")
    if max_age is not None:
        if "auth_time" not in claims:
            raise ValueError("auth_time missing")
        if int(time.time()) - int(claims["auth_time"]) > max_age + LEEWAY:
            raise ValueError("Authentication too old")
    if required_acr and claims.get("acr") not in required_acr:
        raise ValueError("ACR not satisfied")
    lifetime = int(claims["exp"]) - int(claims["iat"])
    if lifetime > 900:
        raise ValueError("Token lifetime exceeds policy")
    return claims
```

Explanation of the important parts. `get_unverified_header` is used only to read the key identifier; it does not establish trust. `select_key` filters by identifier, use, and algorithm before converting the JWK. `jwt.decode` performs signature verification and the issuer, audience, expiration, and issued-at checks in one call. The remaining functions check nonce, `azp`, authentication time, ACR, and an application-defined maximum lifetime. `secrets.compare_digest` gives a constant-time nonce comparison.

Expected output format: the function returns a dictionary of verified claims. A successful call from the local provider returns values such as `alice-test` for `sub` and the configured issuer for `iss`. Error handling: `jwt.ExpiredSignatureError`, `jwt.InvalidAudienceError`, `jwt.InvalidIssuerError`, and `jwt.InvalidSignatureError` cover the common library failures; the explicit checks raise `ValueError` with a descriptive message. Network failures raise `requests` exceptions.

Security considerations: consume the nonce in the session store immediately after a successful call. Cache the JWK Set and refresh it on an unknown key identifier with a cooldown, as shown in [[26-Key-Rotation]]. Limitations: this function assumes a signed ID token; encrypted tokens require decryption first. It does not check `at_hash` or `c_hash`, which are relevant to the hybrid flow.

Testing: validate a token from the synthetic realm and confirm success. Then change one expected value at a time, issuer, audience, nonce, and confirm rejection. Repeat with a token from a different client. Do not paste real tokens into logs.

## Complete Node.js Implementation

Purpose: implement the same sequence in a Node.js application. Prerequisites: Node.js 18 or later. Dependency: `jose`, installed with `npm install jose`.

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const issuer = process.env.OIDC_ISSUER;
const clientId = process.env.OIDC_CLIENT_ID;
const expectedNonce = process.env.OIDC_EXPECTED_NONCE;
const jwksUri = process.env.OIDC_JWKS_URI;
const token = process.env.OIDC_ID_TOKEN;

const JWKS = createRemoteJWKSet(new URL(jwksUri), {
  cooldownDuration: 30000,
});

const { payload, protectedHeader } = await jwtVerify(token, JWKS, {
  issuer,
  audience: clientId,
  algorithms: ["RS256"],
  clockTolerance: 30,
  requiredClaims: ["iss", "sub", "aud", "exp", "iat", "nonce"],
});

if (payload.nonce !== expectedNonce) {
  throw new Error("Nonce mismatch");
}
if (payload.azp !== undefined && payload.azp !== clientId) {
  throw new Error("azp mismatch");
}
if (payload.exp - payload.iat > 900) {
  throw new Error("Token lifetime exceeds policy");
}
console.log(protectedHeader.alg, payload.iss, payload.sub);
```

`jwtVerify` verifies the signature and checks issuer, audience, time, and required claims. `createRemoteJWKSet` fetches keys from the fixed address and refreshes on an unknown identifier. The subsequent checks add nonce, `azp`, and lifetime policy. Expected output is the algorithm, issuer, and subject. A thrown `JWTClaimValidationFailed` or `JWTVerificationFailed` means the token was rejected.

Security considerations: the JWK address and issuer must come from configuration. Do not derive them from `protectedHeader`. Limitations: authentication time and ACR checks are added in the same way as in the Python example. Testing mirrors the Python procedure.

## Encrypted ID Tokens in the Sequence

If the provider delivers an encrypted ID token, decryption becomes step zero. The discovery document advertises the algorithms supported for ID token encryption, and the client registration may specify a key and algorithm. The token is a nested JWT: the plaintext is a signed JWT. Decrypt first with the client's private key or shared key, then validate the inner JWS exactly as described above.

Order matters. Verifying a signature over ciphertext would check the encryption wrapper, not the claims. The `cty` header of the outer JWE normally indicates that the plaintext is a JWT. A client that expects signed-only tokens but receives an encrypted one should fail clearly rather than attempting to parse the five-part compact form as three parts. [[22-JWS-and-JWE]] explains both structures.

Use a maintained library for decryption. Decryption implementations contain many subtle checks around key wrapping, initialization vectors, and authentication tags. Never write one from scratch for a production login.

## at_hash and c_hash Checks

The hybrid flow can return an access token or an authorization code from the authorization endpoint. To bind those values to the ID token, the provider may include an `at_hash` claim or a `c_hash` claim. Each is a hash of the corresponding value, truncated and encoded as defined by OpenID Connect Core 1.0.

A client that receives an access token or a code from the front channel should compute the hash and compare it with the claim before using that value. The comparison protects against an attacker who substitutes a code or token in the browser response. The current best practice of using the authorization code flow with PKCE avoids most of this complexity, because the ID token and the token response arrive from different channels; nevertheless, a client that supports the hybrid flow must implement the checks.

The hash is calculated over the ASCII bytes of the token value using the hash algorithm indicated by the signing algorithm, then truncated to half the hash length and base64url encoded without padding. Use the helper supplied by your library if it offers one. A manual implementation is easy to get wrong and should be covered by a test with a known synthetic value.

## Building Expected Values from Discovery and Registration

A robust application builds a configuration object at start-up. It loads the issuer, client identifier, allowed algorithms, and expected ACR values from trusted deployment settings. It fetches discovery once, verifies that the metadata issuer equals the configured issuer, and stores the authorization, token, UserInfo, JWK Set, and end-session addresses from that document.

The JWK Set address is especially important. It must be the exact `jwks_uri` from discovery. A client that constructs the address by string concatenation from a guessed path may work with one provider and fail with another. It also risks trusting a different endpoint if the provider changes its layout. [[07-Provider-Metadata-and-Discovery]] describes the metadata document in detail.

The expected nonce is not part of this static configuration. It is created per authentication request and stored in the browser session. The same applies to state and the PKCE verifier. A validation function therefore takes two kinds of input: long-lived configuration and per-request values. Keeping them separate makes the code easier to review and prevents a developer from accidentally substituting one for the other.

## Validation in a Multi-Tenant Application

A multi-tenant relying party repeats the configuration for each tenant. Before validating a token, it selects the tenant configuration using a value it already trusts, such as the host name or the path prefix of the request. It then uses only that tenant's issuer, client identifier, and JWK Set. It must not select the configuration from the token's issuer claim, because that would let an attacker choose which trust settings apply.

RFC 9207 adds the issuer to the authorization response as a hint. A client may use that hint to detect a mix-up early, but it still compares the hint with the allow-list. The definitive check remains the issuer claim inside the verified ID token. [[28-Issuer-and-Audience-Validation]] and `OAuth2/27-Mix-Up-Attacks.md` cover the surrounding defences.

A useful test in a multi-tenant lab is to issue a token for tenant A while the request path names tenant B. Validation must fail at the issuer or audience gate. If it succeeds, the application is selecting trust settings from the token and needs to be corrected before any real accounts are involved.

## Ordering Rationale and Fail-Closed Behaviour

The order of checks is not arbitrary. Cryptographic checks come first because every later check depends on the claims being authentic. There is no point comparing an issuer claim that an attacker can change at will. Once the signature is verified, the claims become evidence, and the contextual checks decide whether that evidence is relevant to this application and this browser session.

Fail-closed means that any failure stops the login. Do not continue with a partially validated token, do not downgrade to a weaker check, and do not create a session while an error is being logged. A common anti-pattern is to catch a validation exception, log a warning, and proceed with claims decoded from the token. That converts a strong protocol into no protection at all.

The only acceptable recovery is to discard the token, clear the per-request values, and start a new authentication flow. The user sees a failed login and can retry. This is preferable to accepting a token that fails a check, because the consequence of a false acceptance is an account takeover.

Timeouts and network failures also fail closed. If discovery or the JWK Set cannot be fetched, the application must not fall back to a cached document of unknown age without an explicit, bounded policy. A stale document is acceptable only within a defined refresh window; an indefinitely cached key is not.

## Test Matrix for Validation Code

A validation implementation should have a test for every gate. Use synthetic tokens from the local provider and deliberately modify one value at a time.

| Test case | Expected result |
|---|---|
| Valid token with matching nonce | Accepted |
| Signature made by another realm | Rejected at signature |
| Issuer with trailing slash difference | Rejected at issuer |
| Audience set to another client | Rejected at audience |
| `azp` present with another client | Rejected at `azp` |
| Expired token | Rejected at time |
| Nonce from another browser | Rejected at nonce |
| Nonce reused | Rejected at nonce |
| Authentication time older than maximum | Rejected at assurance |
| Unknown key identifier after rotation | Refreshed once, then accepted or rejected |

Each test asserts the failure reason, not just a generic error. That practice catches a class of bugs where a token is rejected for the wrong reason, for example a network error masking a missing audience check. Run the matrix again after every library upgrade.

## Handling Failures

The following table gives a diagnostic order that avoids guessing.

| Failure | What to check first |
|---|---|
| Signature verification failed | Key identifier, published keys, algorithm allow-list |
| Issuer mismatch | Trailing slash, scheme, port, realm name |
| Audience mismatch | Client identifier spelling, multiple audiences, `azp` |
| Expired | Clock skew, token lifetime, leeway |
| Nonce mismatch | Session storage, one-time use, refresh tokens |
| Unknown key | Stale cache, rotation in progress, cooldown |

Log the failure reason and the key identifier, never the raw token. A pattern of failures across many users points to a configuration or rotation problem. A single failure points to a browser session issue.

After diagnosis, record the observed failure in the lab report and link it to the relevant gate in the diagram at the start of this note. That habit helps a new engineer see that validation is a chain rather than a single library call. It also makes it clear which check protect which attack, so that future refactors do not quietly remove one.

### Evidence and Limitations

The code in this note uses synthetic configuration and was not executed against a live provider while writing. It is `NOT_TESTED`. Record the observed results and library versions in the lab report. Do not include raw tokens.

The validation sequence described here applies to the recommended authorization code flow. Encrypted tokens need a decryption step first. Hybrid flows add hash checks. Refresh flows change nonce behaviour. Each variation is covered in the linked notes.

### Residual Risk

Validation cannot detect a compromised provider that issues internally consistent but false claims. It cannot detect a browser that is fully controlled by an attacker. It cannot make a stolen token unusable before expiration. Those limits are handled by short lifetimes, sender-constrained tokens, and monitoring rather than by more claim checks.

## Summary

Validation is an ordered sequence of mandatory checks. Prepare expected values first, verify the signature with a key from the fixed discovery address and an explicit algorithm allow-list, then check issuer, audience, `azp`, time, nonce, authentication context, and subject. Maintained libraries perform several checks when given the expected values, but the application still supplies those values and enforces the remaining rules. A token is accepted only when every gate passes; the local session is created after that point.

## References

- [OpenID Connect Core 1.0, Section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207) — IETF. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
- [jose JavaScript library documentation](https://github.com/panva/jose) — Panva. Accessed 2026-11-27.
