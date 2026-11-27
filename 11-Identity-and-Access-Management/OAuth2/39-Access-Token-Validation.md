---
title: Access Token Validation
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - validation
  - jwt
  - introspection
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Access Token Validation

> [!info]+ Key idea
>
> Access token validation is the set of checks a resource server performs before accepting a token. For JWTs it means signature verification plus issuer, audience, time, and claim checks. For opaque tokens it means authenticated introspection plus the same claim checks.

## 1. Introduction

A resource server receives a bearer token in a request. It must decide whether to trust it. The decision is a chain of checks, and a failure at any point ends in rejection. RFC 9700 recommends strict validation as current practice.

The most common error is to decode a JWT and read its claims without verifying the signature. Base64url encoding provides no integrity. A crafted token can contain any issuer and audience values. Only signature verification makes the claims trustworthy.

## 2. Validation steps

1. Parse the token structure and reject malformed values.
2. For JWTs, select an algorithm from a fixed allow list and fetch the signing key from the trusted JWKS endpoint.
3. Verify the signature.
4. Check `iss` against the configured issuer exactly.
5. Check `aud` against this API's identifier.
6. Check `exp`, `nbf`, and `iat` with a small leeway.
7. Check required claims are present.
8. For opaque tokens, call introspection and check `active` plus the same claims.
9. Apply sender-constraint checks if the API requires them.
10. Apply scope and object-level authorization.

```mermaid
flowchart TD
    A["Token received"] --> B{"Format"}
    B -->|"JWT"| C["Verify signature"]
    B -->|"Opaque"| D["Introspect with credentials"]
    C --> E["Check claims"]
    D --> E
    E --> F["Check sender constraint"]
    F --> G["Check scope"]
    G --> H["Serve request"]
```

The diagram shows that format-specific verification converges on the same claim checks. The last steps are not optional for a high-value API.

## 3. Implementation

### 3.1 PyJWT with explicit policy

```python
import os
import jwt
from jwt import PyJWKClient

jwks = PyJWKClient(os.environ["OAUTH_JWKS_URL"])


def validate(token: str) -> dict:
    return jwt.decode(
        token,
        jwks.get_signing_key_from_jwt(token).key,
        algorithms=["RS256", "ES256"],
        issuer=os.environ["OAUTH_ISSUER"],
        audience=os.environ["OAUTH_API_AUDIENCE"],
        options={
            "require": ["exp", "iat", "iss", "aud", "sub"],
            "verify_signature": True,
        },
        leeway=30,
    )
```

Explanation: the algorithm list is explicit. Required claims block tokens missing critical fields. Dependencies: PyJWT and cryptography. This is `NOT_TESTED` here.

### 3.2 Flask middleware

```python
from flask import request, jsonify
from functools import wraps


def require_token(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        header = request.headers.get("Authorization", "")
        if not header.startswith("Bearer "):
            return jsonify(error="invalid_token"), 401
        try:
            request.claims = validate(header.removeprefix("Bearer ").strip())
        except jwt.PyJWTError:
            return jsonify(error="invalid_token"), 401
        return fn(*args, **kwargs)
    return wrapper
```

Explanation: the decorator applies validation to a route. A generic error response avoids leaking validation details. Dependencies: Flask. This is `NOT_TESTED` here.

## 4. Security analysis

| Threat | Control |
|---|---|
| Forged token | Signature verification |
| Algorithm confusion | Explicit allow list |
| Token from wrong issuer | Issuer check |
| Token for wrong API | Audience check |
| Expired token | Time checks |
| Missing claims | Required claim list |
| Stolen token | Sender constraint, short lifetime |
| Insufficient privileges | Scope check |

Residual risks: a valid stolen token still works unless sender-constrained; a deny list is needed for immediate revocation. See [[29-Sender-Constrained-Tokens-DPoP-mTLS]] and [[25-Token-Revocation]].

## 5. Background and current guidance

Validation guidance evolved from JWT specifications and OAuth security analysis. RFC 7519 defined the claims; RFC 8725 collected JWT best practices; RFC 9700 (BCP 240, January 2025) made strict validation part of the current OAuth security baseline. A resource server that verifies only a signature does not meet that baseline.

> [!warning]+ Never validate by decoding
>
> A decoder reads a token. A validator verifies it. Keep the two operations separate in code so that a future change cannot accidentally skip verification.

## 6. Key rotation and opaque tokens

The JWKS client must refresh when it sees an unknown key identifier. Publish new keys before signing with them and keep old keys until all tokens expire. The maintained PyJWT `PyJWKClient` and the `jose` remote JWKS set implement this pattern.

For opaque tokens, use authenticated introspection. Check `active`, issuer, audience, and expiry. Keep the cache short. See [[33-Token-Introspection]].

## 7. Validation checklist

1. Are tokens validated on every request, including cached ones?
2. Is the algorithm restricted to an allow list?
3. Are critical claims required?
4. Is issuer compared exactly with configured metadata?
5. Is this API's identifier in the audience?
6. Are time claims checked with small leeway?
7. Are signing keys fetched from a trusted JWKS endpoint?
8. Are opaque tokens introspected with a resource server credential?
9. Are failure responses generic?
10. Are token values excluded from logs?

A "no" on items 2, 4, or 5 should block deployment.

## 8. Common mistakes and misconceptions

- Decoding without verifying.
- Trusting the algorithm from the token header.
- Skipping audience or issuer checks.
- Using a large leeway.
- Accepting tokens without expiry.
- Logging tokens on validation failure.

## 9. Summary

Validate every token on every request with an explicit, local policy. Verify signature or introspection, check issuer, audience, and time claims, require critical claims, and apply scope checks afterwards. Use generic errors and safe logging.

## 7. Detailed claim validation

Issuer comparison is exact. Configure the issuer from trusted metadata and compare the token's `iss` value byte for byte. Do not normalise case or remove a trailing slash. A mismatch is a rejection, not a warning.

Audience comparison accepts the token if this API's identifier appears in `aud`. The claim may be a string or an array. A token with many audiences is valid if ours is present, but it deserves review because it increases replay potential. Do not accept a wildcard audience.

Required claims prevent incomplete tokens from being accepted. A token without `exp` never expires and must be rejected. A token without `aud` cannot be addressed and must be rejected. A token without `sub` has no principal and must be rejected.

Time checks use a small leeway of thirty seconds. A larger leeway extends token life. A malformed time value is a rejection, not a default.

## 8. Key resolution and rotation

The signing key is selected with the key identifier in the token header. A JWKS client fetches keys from the trusted endpoint and caches them. When it encounters an unknown identifier, it refreshes the cache and retries once. This is how rotation works without a restart.

Publish new keys before signing with them. Keep old keys published until every token signed with them has expired. The maximum token lifetime sets the minimum retention period.

Fetch JWKS only from the issuer's configured endpoint. An attacker who can supply a JWKS URL can supply their own signing key. Treat the URL as trusted configuration, never as request input. See [[23-Token-Audience-and-Issuer]].

## 9. Opaque token validation

For opaque tokens, validation is an authenticated introspection request. The resource server authenticates with its own credential and sends the token. The response includes `active` and, when active, the claims. Check `active`, issuer, audience, and expiry in the same way as for a JWT.

The `token_type_hint` field is a hint only. The server must look in all stores if the first lookup fails. A client must not treat the hint as proof of type.

Cache introspection results briefly, with a shared cache and a key based on a hash of the token. A long cache delays revocation. See [[33-Token-Introspection]].

## 10. Sender constraint checks

A high-value API may require proof of possession. For DPoP, verify the signed proof against the public key in its header, check that the method and URI match the request, check the access token hash, check the issue time, and reject a replayed identifier. The token's confirmation data must match the proof key thumbprint.

For mTLS, compare the certificate thumbprint from the validated TLS connection with the token's confirmation data. If an API gateway terminates TLS, it must pass the validated thumbprint in a header that cannot be spoofed from outside. See [[29-Sender-Constrained-Tokens-DPoP-mTLS]].

## 11. Error handling and logging

Return a generic 401 response for all validation failures. A distinct external error for each failure helps an attacker refine a forged token. Log detailed categories server-side with a digest of the token, the issuer observed, and the audience observed.

Do not include the token in exception messages, traces, or analytics. A common leak is an error tracker that captures request headers. Configure it to redact Authorization before sending events.

## 12. Worked example of a misaddressed token

The following lab uses synthetic APIs and a local authorization server.

Setup: two APIs share an issuer. The admin API validates signatures and expiry but not audience.

Step 1: a client obtains a token for the reporting API with scope `read:reports`.

Step 2: an attacker sends that token to the admin API. The signature is valid and the expiry is in the future, so the API accepts it.

Step 3: the admin API adds an audience check. The same request is rejected because the token's audience names the reporting API.

Step 4: the attacker crafts a JWT with the admin audience and signs it with a synthetic key. The API rejects it because the key is not in the trusted JWKS.

Record result categories only. See [[Token-Validation-Lab]].

## 13. Background and current guidance

Validation guidance evolved from JWT specifications and OAuth security analysis. RFC 7519 defined the claims; RFC 8725 collected JWT best practices; RFC 9700 (BCP 240, January 2025) made strict validation part of the current OAuth security baseline. A resource server that verifies only a signature does not meet that baseline.

> [!warning]+ Never validate by decoding
>
> A decoder reads a token. A validator verifies it. Keep the two operations separate in code so that a future change cannot accidentally skip verification.

## 14. Validation checklist

1. Are tokens validated on every request, including cached ones?
2. Is the algorithm restricted to an allow list?
3. Are critical claims required?
4. Is issuer compared exactly with configured metadata?
5. Is this API's identifier in the audience?
6. Are time claims checked with small leeway?
7. Are signing keys fetched from a trusted JWKS endpoint?
8. Are opaque tokens introspected with a resource server credential?
9. Are failure responses generic?
10. Are token values excluded from logs?

A "no" on items 2, 4, or 5 should block deployment.

## 15. Testing validation in a lab

- Present a genuine token and expect acceptance.
- Change audience and issuer and expect rejection.
- Expire a token and expect rejection.
- Set `alg` to none and expect rejection.
- Sign with an untrusted key and expect rejection.
- Remove required claims and expect rejection.
- Rotate keys and confirm the resolver adapts.
- Confirm logs contain no token values.

Record result categories only. These are `NOT_TESTED` procedures here.

## 16. Common mistakes and misconceptions

- Decoding without verifying.
- Trusting the algorithm from the token header.
- Skipping audience or issuer checks.
- Using a large leeway.
- Accepting tokens without expiry.
- Logging tokens on validation failure.
- Fetching keys from a URL supplied by the caller.

## 17. Summary

Validate every token on every request with an explicit, local policy. Verify signature or introspection, check issuer, audience, and time claims, require critical claims, and apply scope checks afterwards. Use generic errors and safe logging.

## 14. Detailed validation policy example

A production validation policy combines several checks in one call to a maintained library. The explicit options are what matter:

```python
import os
import jwt
from jwt import PyJWKClient

jwks = PyJWKClient(os.environ["OAUTH_JWKS_URL"])


def validate(token: str) -> dict:
    return jwt.decode(
        token,
        jwks.get_signing_key_from_jwt(token).key,
        algorithms=["RS256", "ES256"],
        issuer=os.environ["OAUTH_ISSUER"],
        audience=os.environ["OAUTH_API_AUDIENCE"],
        options={"require": ["exp", "iat", "iss", "aud", "sub"]},
        leeway=30,
    )
```

Explanation: the algorithm allow list blocks confusion. Required claims block incomplete tokens. The issuer and audience make the token relevant. The leeway absorbs clock skew. Dependencies: PyJWT with cryptography. This is `NOT_TESTED` here.

## 15. Verification checklist

1. Present a genuine token and expect acceptance.
2. Change audience and issuer and expect rejection.
3. Expire a token and expect rejection.
4. Set `alg` to none and expect rejection.
5. Sign with an untrusted key and expect rejection.
6. Remove required claims and expect rejection.
7. Rotate keys and confirm the resolver adapts.
8. Confirm logs contain no token values.

Record result categories only. These are `NOT_TESTED` procedures here; see [[Token-Validation-Lab]].

## 16. Summary

Validate every token on every request with an explicit, local policy. Verify signature or introspection, check issuer, audience, and time claims, require critical claims, and apply scope checks afterwards. Use generic errors and safe logging.

## 14. Verification matrix

| Check | Expected result | Failure meaning |
|---|---|---|
| Genuine token | Accepted | Baseline works |
| Untrusted signing key | Rejected | Key allow list missing |
| `alg: none` | Rejected | Algorithm policy missing |
| HS256 secret attack | Rejected | Confusion defence missing |
| Wrong issuer | Rejected | Issuer check missing |
| Wrong audience | Rejected | Audience check missing |
| Expired token | Rejected | Time check missing |
| Missing `sub` | Rejected | Required claims missing |
| Rotated key | Accepted after JWKS refresh | Rotation broken |

Record result categories only. These are `NOT_TESTED` procedures here; see [[Token-Validation-Lab]].

## 15. Case study: the trusted decoder

A service decodes a JWT to read a role claim and skips verification because a gateway is assumed to have checked it. The gateway was misconfigured and only checked the signature when a particular header was present. An attacker crafts a token with an admin role. The fix is to verify the token in the service, or to have the gateway pass a signed internal identity that the service verifies.

## 16. Case study: the rotation outage

The authorization server publishes a new signing key and removes the old one in the same deployment. Tokens signed with the old key are still valid for ten minutes. Every API rejects them until the old key is restored. The fix is to publish the new key first, switch signing, and retain the old key until all tokens expire. See [[32-JWT-Access-Tokens]].

## 17. Operational playbook

Store issuer, audience, and JWKS URL in version-controlled configuration with review. Validate at startup that all three are present. A service that starts with an empty audience would accept nothing; a service that starts with a wildcard would accept everything. Fail closed.

Alert on unknown key identifier events, which usually indicate a rotation ordering problem. Alert on audience and issuer failure spikes, which usually indicate configuration drift. Log token digests, never token values. Redact Authorization headers in error trackers and traces.

## 18. Summary

Validate every token on every request with an explicit, local policy. Verify signature or introspection, check issuer, audience, and time claims, require critical claims, and apply scope checks afterwards. Use generic errors and safe logging.

## 16. Threat model of validation

Spoofing: a forged token is rejected by signature verification. Tampering: a modified claim invalidates the signature. Repudiation: validation events with token digests support investigation. Information disclosure: a token in logs exposes a credential and any readable claims. Denial of service: a JWKS fetch on every request could overwhelm the metadata endpoint; use a cached client. Elevation of privilege: skipping audience or scope checks lets a valid token be used at the wrong API or action.

These categories show why validation is a chain. A strong signature check does not compensate for a missing audience check.

## 17. Detailed decision record

A team should record its validation policy in a short decision document. State the issuer source, the audience identifier, the algorithm allow list, the required claims, the leeway, the JWKS URL, and the cache behaviour. State the rationale for each choice.

```yaml
issuer_source: metadata
audience: https://api.example.test
algorithms: [RS256, ES256]
required_claims: [exp, iat, iss, aud, sub]
leeway_seconds: 30
jwks_cache: enabled
on_unknown_kid: refresh_once_then_retry
error_response: generic_401
log_token_value: false
```

Explanation: the record makes the policy reviewable. A change to any field requires review. This is especially useful when several services must use the same policy.

## 18. Summary

Validate every token on every request with an explicit, local policy. Verify signature or introspection, check issuer, audience, and time claims, require critical claims, and apply scope checks afterwards. Use generic errors and safe logging.

## 19. Practice questions with answers

Question one: what is wrong with decoding a JWT and trusting its claims? Answer: decoding does not establish integrity. Anyone can craft a token with arbitrary claims. Only signature verification or a trusted introspection response makes claims trustworthy.

Question two: why must the algorithm come from an allow list? Answer: an attacker can change the header to a symmetric algorithm and sign with the public key as the secret. An allow list of asymmetric algorithms prevents the confusion.

Question three: how much clock leeway is reasonable? Answer: about thirty seconds. More extends the useful life of expired tokens. Fix clock drift with NTP rather than hiding it with a large leeway.

Question four: what does a JWKS client do on an unknown key identifier? Answer: it refreshes the cached key set and retries once. This is how rotation works without a restart. A client that never refreshes rejects valid tokens after rotation.

## 20. Summary

Validate every token on every request with an explicit, local policy. Verify signature or introspection, check issuer, audience, and time claims, require critical claims, and apply scope checks afterwards. Use generic errors and safe logging.

## 21. Final review checklist

1. Validate tokens on every request, including cached or retried ones.
2. Use an explicit algorithm allow list.
3. Require `exp`, `iat`, `iss`, `aud`, and `sub`.
4. Compare issuer exactly with trusted metadata.
5. Require this API's identifier in the audience.
6. Check time claims with a leeway of thirty seconds or less.
7. Fetch keys from a trusted JWKS endpoint and refresh on unknown identifiers.
8. Use authenticated introspection for opaque tokens and check the same claims.
9. Apply sender-constraint checks where required.
10. Return generic error responses.
11. Log token digests and failure categories, never token values.
12. Load all validation configuration from version-controlled files.

A failure on items 2, 4, or 5 should block deployment.

## 22. Summary

Validate every token on every request with an explicit, local policy. Verify signature or introspection, check issuer, audience, and time claims, require critical claims, and apply scope checks afterwards. Use generic errors and safe logging.

## 23. Additional case study: staged rollout

A platform team tightens token validation across fifty services. They first deploy metrics-only mode, where each check runs but failures are logged rather than enforced. The metrics show that three services are sending tokens with a stale audience string. The team fixes the clients before enabling enforcement.

Enforcement is rolled out in batches. Each batch monitors validation failure categories for an hour before the next batch. The rollout completes without an outage because the misconfigurations were found in metrics-only mode. A regression suite submits crafted tokens with wrong audience, expired time, missing claims, and untrusted signatures to a test instance. The suite runs in CI. A change that weakens any check fails the build.

## 24. Summary

Validate every token on every request with an explicit, local policy. Verify signature or introspection, check issuer, audience, and time claims, require critical claims, and apply scope checks afterwards. Use generic errors and safe logging.

## 25. Closing note on shared policy

When many services validate the same token, put the validation policy in one shared library or gateway configuration. Independent implementations drift: one service adds a check, another forgets it, and the weakest service becomes the entry point. A shared policy with versioned configuration gives a consistent decision and a single place to fix a defect. Each service still verifies that the policy loaded successfully at startup.

## 26. Final note

Validation is a boundary control. Keep it at the boundary, keep it explicit, and keep it under test. A service that trusts a token because another service was supposed to check it has no boundary at all.

## 27. Final note on depth

Validation is a chain, and the chain is only as strong as its weakest check. A perfect signature verification with no audience check accepts a token intended for another API. Required claims with no expiry check accept a token forever. Reviewers should enumerate every link rather than stopping at the cryptographic one. See [[34-Token-Expiration-and-Audience]] for the time and audience checks that complete the chain.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 8725 — JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-27.
- [RFC 7662 — Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
- [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
