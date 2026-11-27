---
title: Token Validation Lab
module: Identity and Access Management
category: OAuth 2.0
difficulty: Advanced
tags:
  - oauth-2.0
  - lab
  - validation
  - jwt
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Token Validation Lab

> [!info]+ Key idea
>
> This lab exercises token validation with deliberately malformed and misaddressed tokens. It covers signature checks, algorithm confusion, issuer and audience mismatch, expiry, missing claims, and opaque-token introspection.

## Lab Title

Adversarial Token Validation for JWT and Opaque Tokens

## Objective

The reader will build a validation harness, present a series of crafted tokens to it, and confirm that each invalid token is rejected for the correct reason. The reader will also validate an opaque token through introspection and compare the two paths.

## Difficulty

Advanced. The reader should understand JWT structure from [[32-JWT-Access-Tokens]] and validation from [[39-Access-Token-Validation]].

## Estimated Duration

90 to 120 minutes.

## Prerequisites

- Python 3.10 or newer with PyJWT, cryptography, and requests.
- A local authorization server that issues JWT tokens and supports introspection, such as the lab server in [[Local-Authorization-Server-Lab]].
- A text editor for the harness.
- Synthetic keys and users only.

## Environment

The validation harness runs locally at `http://localhost:9100`. It trusts issuer `http://localhost:8080/realms/lab-realm` and audience `https://api.lab.test`. A synthetic RSA key pair is generated for offline token crafting. No real signing keys or tokens are used.

```text
Test harness (9100) --> JWKS endpoint at authorization server (8080)
       |
       +--> crafted tokens from a local Python script
```

Explanation: the harness sees both genuine tokens from the lab server and crafted tokens from the local script. The script never contacts an external service.

## Required Tools

- Python 3.10+, PyJWT 2.8+, cryptography, requests.
- `curl` for invoking the harness.
- The local authorization server with introspection enabled.

Install with `pip install PyJWT cryptography requests flask`.

## Setup Instructions

1. Generate a synthetic RSA key pair locally with `openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out lab-signing.pem`. Keep it inside the lab directory.
2. Configure the authorization server to use a published JWKS endpoint for its real signing key. Do not load the synthetic key into production.
3. Set environment variables for issuer, audience, and JWKS URL.
4. Obtain one genuine access token for `lab-user` using the PKCE flow.
5. Start the harness from the Commands and Code section.
6. Create the crafted token set with the local script.

## Test Identities

| Identity | Purpose | Notes |
|---|---|---|
| `lab-user` | Subject of genuine token | Synthetic |
| `lab-signing.pem` | Local key for crafted tokens | Generated for this lab |
| `harness-service` | Introspection client | Uses a locally generated credential |

## Step-by-Step Procedure

1. Call the harness with the genuine token. Expect acceptance.
2. Call it with a token modified to have `aud` set to another API. Expect `invalid_audience`.
3. Call it with a token whose `iss` claims a different server. Expect `invalid_issuer`.
4. Call it with an expired token. Expect `expired`.
5. Call it with the `alg` header set to `none` and an empty signature. Expect rejection by algorithm policy.
6. Call it with an HS256 token signed using a guessed secret. Expect rejection because the allow list contains only RS256 and ES256.
7. Call it with a token missing the `exp` claim. Expect rejection by the required-claim list.
8. Call it with a token signed by the synthetic key. Expect rejection because the key is not in the trusted JWKS.
9. Obtain an opaque token from the lab server and validate it through introspection. Expect acceptance when active and rejection after revocation.

## Commands and Code

Purpose: validate JWTs with an explicit policy and map exceptions to generic categories.

```python
import os
import jwt
from jwt import PyJWKClient
from flask import Flask, request, jsonify

app = Flask(__name__)
jwks = PyJWKClient(os.environ["OAUTH_JWKS_URL"])
ALGS = ["RS256", "ES256"]


def category(exc):
    name = type(exc).__name__
    if "Audience" in name:
        return "invalid_audience"
    if "Issuer" in name:
        return "invalid_issuer"
    if "Expired" in name:
        return "expired"
    return "invalid_token"


@app.get("/validate")
def validate():
    header = request.headers.get("Authorization", "")
    if not header.startswith("Bearer "):
        return jsonify(result="invalid_token"), 401
    token = header.removeprefix("Bearer ").strip()
    try:
        jwt.decode(
            token,
            jwks.get_signing_key_from_jwt(token).key,
            algorithms=ALGS,
            issuer=os.environ["OAUTH_ISSUER"],
            audience=os.environ["OAUTH_API_AUDIENCE"],
            options={"require": ["exp", "iat", "iss", "aud", "sub"]},
            leeway=30,
        )
        return jsonify(result="valid"), 200
    except jwt.PyJWTError as exc:
        return jsonify(result=category(exc)), 401
```

Explanation: the algorithm allow list blocks confusion attacks. Required claims block incomplete tokens. The error category is coarse and does not expose the exception text. Dependencies: Flask and PyJWT. This is `NOT_TESTED` here.

Purpose: craft synthetic invalid tokens offline.

```python
import time
import jwt

PRIVATE_KEY = open("lab-signing.pem", "r", encoding="utf-8").read()

now = int(time.time())
base = {
    "iss": "http://localhost:8080/realms/lab-realm",
    "aud": "https://api.lab.test",
    "sub": "lab-user",
    "iat": now,
    "exp": now + 300,
}
wrong_aud = dict(base, aud="https://other.lab.test")
expired = dict(base, exp=now - 60)
missing_exp = {k: v for k, v in base.items() if k != "exp"}

print("wrong audience:", jwt.encode(wrong_aud, PRIVATE_KEY, algorithm="RS256"))
print("expired:", jwt.encode(expired, PRIVATE_KEY, algorithm="RS256"))
print("missing exp:", jwt.encode(missing_exp, PRIVATE_KEY, algorithm="RS256"))
```

Explanation: the script prints token values to the console for immediate use in the harness. Do not save them to files or notes; they are synthetic. Dependencies: PyJWT. This is `NOT_TESTED` here.

## Expected Results

The genuine token returns `valid`. Each crafted token returns a 401 with a category. The `none` algorithm token is rejected before any claim is trusted. The HS256 token is rejected by the algorithm allow list. The token signed with the synthetic key is rejected because its key is not in the trusted JWKS. The opaque token is accepted while active and rejected after revocation.

## Technical Explanation

Validation is layered. Signature verification establishes integrity. Algorithm restriction prevents an attacker from choosing a weaker verification path. Issuer and audience checks make the token relevant to this API. Time checks make it fresh. Required claims prevent incomplete tokens from being treated as valid. A failure at any layer is sufficient to reject the token. RFC 9700 and RFC 8725 describe these practices. See [[23-Token-Audience-and-Issuer]] and [[34-Token-Expiration-and-Audience]].

## Verification

1. Confirm that a token signed by an untrusted key is rejected.
2. Confirm that `alg=none` is rejected.
3. Confirm that HS256 is rejected when not in the allow list.
4. Confirm that issuer and audience mismatches produce distinct coarse categories.
5. Confirm that an expired token is rejected with a thirty-second leeway.
6. Confirm that a missing required claim is rejected.
7. Confirm that an opaque token becomes invalid after revocation.

Record only the result category for each case.

## Troubleshooting

- If the genuine token is rejected, confirm that issuer and audience strings match exactly, including scheme and trailing characters.
- If the JWKS client fails, confirm the endpoint is reachable and that the token header contains a key identifier the server publishes.
- If all crafted tokens are accepted, confirm that the harness actually calls `jwt.decode` with the allow list.
- If error categories leak exception text, simplify the mapping function.

## Security Considerations

Use only synthetic keys and local tokens. Never place a real signing key in the crafted-token script. Do not save crafted tokens to files. Keep the harness bound to loopback. Do not expose error details that help an attacker refine a token.

## Cleanup

Stop the harness and the authorization server. Delete `lab-signing.pem` and any shell history entries containing token values. Remove environment variables from the session. Revoke the genuine token if the server remains in use.

## Review Questions

1. Why must the algorithm be restricted to an allow list?
2. Which claim identifies the intended API?
3. Why are required claims configured?
4. What does the JWKS client provide during key rotation?
5. How does opaque token validation differ from JWT validation?

### Extension Activities

1. Add a token with multiple audiences and confirm that the harness accepts it only when this API's identifier is present.
2. Add a token with a `nbf` claim in the future and confirm rejection.
3. Simulate key rotation by publishing a second key and confirming that the harness fetches it.
4. Add a DPoP proof check and confirm that a token replayed without a proof is rejected.
5. Introduce an opaque token and validate it through introspection, then revoke it and confirm rejection.

Record result categories only. Do not record token values.

### Background Notes

Validation is a layered decision. Signature verification establishes integrity. An algorithm allow list prevents confusion attacks. Issuer and audience checks make the token relevant. Time checks make it fresh. Required claims prevent incomplete tokens from being accepted. A failure at any layer rejects the token.

RFC 7519 defines JWT claims, RFC 8725 collects JWT best practices, and RFC 9700 (BCP 240, January 2025) states current OAuth security requirements. RFC 7662 defines introspection for opaque tokens. See [[39-Access-Token-Validation]] and [[33-Token-Introspection]].

> [!note]+ Illustrative output
>
> All responses described here are illustrative. No commands were executed in this environment, and code examples are `NOT_TESTED`. Keep all keys and tokens synthetic.

### Additional Review Questions

6. Why is the algorithm list fixed in code rather than read from the token?
7. Which claim identifies the token issuer?
8. Why are required claims configured?
9. What does a JWKS client do when it sees an unknown key identifier?
10. How does opaque token validation differ from JWT validation?

### Case Study 1: Algorithm Confusion Attempt

A developer leaves the algorithm choice to the token header. The attacker reads the public key from the JWKS endpoint and signs a forged token with HS256 using that public key text as the HMAC secret. The naive verifier accepts it. After the harness is fixed with an explicit RS256 allow list, the same forged token is rejected before any claim is read. Record the result category. Do not keep the forged token.

### Case Study 2: Audience Confusion Across APIs

Two APIs share an issuer. The first API validates signature, audience, and expiry. The second validates only signature and expiry. A token for the first API is presented to the second and accepted. After the second API adds an audience check, the token is rejected. This demonstrates that a correct validation policy is per API, not per issuer.

### Case Study 3: Stale Key After Rotation

The authorization server publishes a new signing key and stops publishing the old one before existing tokens expire. The harness encounters an unknown key identifier and fails. After the old key is restored to JWKS, validation succeeds. This shows why key retention must cover the maximum token lifetime.

### Operational Notes

Keep every key and token synthetic. Do not connect the harness to a provider outside the lab. Do not copy token values into the report. Use a token digest for correlation. Redact Authorization headers in any logging layer.

Record only result categories and status codes. These procedures are `NOT_TESTED` here. Confirm library versions before repeating them in a new environment.

### Detailed Verification Matrix

| Check | Expected result | Meaning on failure |
|---|---|---|
| Genuine token | Accepted | Baseline works |
| Untrusted key | Rejected | Key allow list missing |
| `alg: none` | Rejected | Algorithm policy missing |
| HS256 secret attack | Rejected | Confusion defence missing |
| Wrong audience | Rejected | Audience check missing |
| Expired token | Rejected | Time check missing |
| Missing required claim | Rejected | Required claims missing |
| Opaque token revoked | Rejected | Revocation propagation broken |

Record result categories only. These procedures are `NOT_TESTED` here.

### Extended Case Study

A resource server validates tokens with an explicit algorithm allow list but fetches JWKS from a URL taken from a token header. An attacker supplies their own JWKS URL and signs a token with their own key. The fix is to treat the JWKS URL as trusted configuration loaded from metadata, never as request input. Key selection by identifier is safe only when the key set is trusted.

### Additional Operational Notes

Keep all keys and tokens synthetic and local. Do not connect the harness to a real provider. Do not save crafted tokens to files. Redact Authorization headers in logs. All responses described here are illustrative and the code is `NOT_TESTED`.

### Extended Practical Exercise

Add a token with an audience array that includes this API and confirm acceptance. Add one where the array excludes this API and confirm rejection. Then add a token with a `nbf` claim in the future and confirm rejection. These cases cover claim encodings and time boundaries.

Add a final exercise where the harness fetches JWKS from a URL taken from a token header. Craft a token with an attacker-controlled JWKS URL and a self-signed key. The harness must reject it because the URL comes from trusted configuration, not the token. Record the result category.

### Additional Review Material

Validation guidance comes from RFC 7519, RFC 8725, and RFC 9700 (BCP 240, January 2025). Introspection guidance comes from RFC 7662. A validator must check integrity, issuer, audience, time, and required claims. See [[39-Access-Token-Validation]] and [[33-Token-Introspection]].

### Additional Operational Notes

Keep all keys and tokens synthetic. Do not save crafted tokens to files. Redact Authorization headers in logs. All responses described here are illustrative and the code is `NOT_TESTED`.

### Additional Technical Notes

Validation order matters for diagnosis, not for security, as long as every check runs. Verify integrity first, because no claim can be trusted before the signature is checked. Then check issuer and audience, because they decide relevance. Then check time and required claims.

A JWKS client caches keys and refreshes on an unknown key identifier. A client that refetches on every request creates load and a denial-of-service opportunity. A client that never refetches breaks after rotation. The maintained implementations balance both.

Different error categories are useful in logs but should not be returned to the caller. A generic 401 prevents an attacker from using the API as a validation oracle.

### Additional Verification

Confirm that a token with an audience array containing this API is accepted. Confirm that one without it is rejected. Confirm that a token signed with an untrusted key is rejected even when its claims are correct. Record result categories only. These procedures are `NOT_TESTED` here.

### Practice Questions With Answers

1. Why fix the algorithm list? To prevent confusion attacks that use the header to select a weaker path.
2. Which claim identifies the issuer? The `iss` claim.
3. Why require claims? A token without expiry or audience cannot be validated properly.
4. What does a JWKS client do on an unknown key? It refreshes the key set and retries once.
5. How does opaque validation differ? It uses authenticated introspection instead of local signature verification.
6. What does a uniform inactive response prevent? An oracle for token validity.
7. Why avoid token values in logs? Tokens are credentials.
8. What rejects an expired token? The expiry check with a small leeway.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 8725 — JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-27.
- [RFC 7662 — Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
- [PyJWT Documentation](https://pyjwt.readthedocs.io/) — PyJWT maintainers. Accessed 2026-11-27.
