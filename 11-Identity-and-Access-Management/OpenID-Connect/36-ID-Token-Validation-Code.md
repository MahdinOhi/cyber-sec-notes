---
title: ID Token Validation Code
module: Identity and Access Management
category: OpenID Connect
difficulty: advanced
tags:
  - oidc
  - validation
  - python
  - nodejs
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://openid.net/specs/openid-connect-core-1_0.html
  - https://pyjwt.readthedocs.io/
  - https://github.com/panva/jose
---

# ID Token Validation Code

> [!info]+ Key idea
>
> A validation module takes a token plus expected values and returns verified claims or a specific error. Use a maintained JWT library, pass the algorithm allow-list and key source as configuration, and keep nonce handling in the calling login flow.

## Introduction

[[27-ID-Token-Validation-Steps]] explains the validation sequence. This note turns that sequence into reusable code. The goal is a small module that a login handler can call with a token and the per-request context, and that either returns verified claims or raises a clear error.

The module design matters. A validation function that silently performs some checks and leaves others to the caller is easy to misuse. The version below performs the cryptographic and claim checks in one place, while leaving the one-time nonce store to the login flow because that store depends on the application's session design.

Two implementations are shown. Python uses `PyJWT` for verification and `requests` for discovery. Node.js uses the `jose` library. Both take all expected values from environment variables, so no secret or endpoint is hardcoded.

> [!warning]+ Decoding is not validation
>
> These modules verify signatures and claims. A helper that only decodes base64url segments must never be substituted for them. The decoded values are useful for debugging, but they are attacker-controlled until verification succeeds.

## Module Design

The validation module has three inputs: the raw token string, the expected nonce for this flow, and optional assurance requirements. It reads long-lived configuration at import time. It returns a dictionary of verified claims.

The module performs these operations in order: load and verify discovery metadata, select a key from the published JWK Set, enforce the algorithm allow-list, verify signature and standard claims, check `azp`, nonce, authentication time, ACR, and an application lifetime policy. It logs the reason for each failure without writing token material.

The calling flow is responsible for creating and consuming the nonce, checking `state`, exchanging the code with PKCE, and creating the local session. That split keeps the module stateless, which makes it easy to test.

## Python Module

Purpose: provide a reusable validation function for a Python relying party. Prerequisites: Python 3.9 or later and a local provider. Dependencies: `PyJWT` 2.x and `requests`. Installation: `python -m pip install PyJWT requests`. The issuer, client identifier, JWK Set address, allowed algorithm, leeway, and maximum lifetime come from environment variables.

```python
import os
import secrets
import time
import jwt
import requests

ISSUER = os.environ["OIDC_ISSUER"]
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]
JWKS_URI = os.environ["OIDC_JWKS_URI"]
ALGORITHM = os.environ.get("OIDC_ALGORITHM", "RS256")
LEEWAY = int(os.environ.get("OIDC_LEEWAY", "30"))
MAX_LIFETIME = int(os.environ.get("OIDC_MAX_LIFETIME", "900"))

class ValidationError(Exception):
    pass

def load_jwks():
    response = requests.get(JWKS_URI, timeout=10)
    response.raise_for_status()
    return response.json()["keys"]

def select_key(keys, kid):
    matches = [
        k for k in keys
        if k.get("kid") == kid
        and k.get("use") in (None, "sig")
        and k.get("kty") == "RSA"
        and k.get("alg") in (None, ALGORITHM)
    ]
    if len(matches) != 1:
        raise ValidationError("No unique signing key")
    return jwt.algorithms.RSAAlgorithm.from_jwk(matches[0])

def validate(token, expected_nonce, max_age=None, required_acr=None):
    header = jwt.get_unverified_header(token)
    if header.get("alg") != ALGORITHM:
        raise ValidationError("Algorithm not allowed")
    keys = load_jwks()
    key = select_key(keys, header.get("kid"))
    try:
        claims = jwt.decode(
            token,
            key,
            algorithms=[ALGORITHM],
            issuer=ISSUER,
            audience=CLIENT_ID,
            leeway=LEEWAY,
            options={"require": ["iss", "sub", "aud", "exp", "iat"]},
        )
    except jwt.PyJWTError as exc:
        raise ValidationError("Library verification failed: " + str(exc)) from exc
    if "azp" in claims and claims["azp"] != CLIENT_ID:
        raise ValidationError("azp mismatch")
    received = claims.get("nonce")
    if not isinstance(received, str) or not secrets.compare_digest(received, expected_nonce):
        raise ValidationError("Nonce mismatch")
    if max_age is not None:
        if "auth_time" not in claims:
            raise ValidationError("auth_time missing")
        if int(time.time()) - int(claims["auth_time"]) > max_age + LEEWAY:
            raise ValidationError("Authentication too old")
    if required_acr and claims.get("acr") not in required_acr:
        raise ValidationError("ACR not satisfied")
    if int(claims["exp"]) - int(claims["iat"]) > MAX_LIFETIME:
        raise ValidationError("Lifetime exceeds policy")
    return claims
```

Explanation of the parts. `select_key` requires exactly one eligible key, which avoids ambiguity during rotation. The unverified header supplies only the key identifier; the algorithm is fixed by configuration. `jwt.decode` performs signature verification and the issuer, audience, expiration, and issued-at checks. The remaining checks are explicit and raise a `ValidationError` with a reason.

Expected output format is a dictionary of claims. A successful call returns values such as `alice-test` for `sub`. Error handling: every failure is normalised to `ValidationError`, which lets the caller log one exception type and map it to a generic login failure. Security considerations: the JWK address and issuer are configuration values, never values from the token. Limitations: the module does not decrypt JWE tokens, and it does not check `at_hash` or `c_hash`.

Testing: create a synthetic token from the local provider, validate it with the correct nonce, and confirm success. Then change each expected value in turn and confirm the specific error. Run the module against a second realm and confirm that signature or issuer verification fails.

## Node.js Module

Purpose: provide the same reusable validation in a Node.js application. Prerequisites: Node.js 18 or later. Dependency: `jose`, installed with `npm install jose`.

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const issuer = process.env.OIDC_ISSUER;
const clientId = process.env.OIDC_CLIENT_ID;
const algorithm = process.env.OIDC_ALGORITHM ?? "RS256";
const jwksUri = process.env.OIDC_JWKS_URI;
const JWKS = createRemoteJWKSet(new URL(jwksUri), { cooldownDuration: 30000 });

export async function validate(token, expectedNonce, options = {}) {
  const { payload } = await jwtVerify(token, JWKS, {
    issuer,
    audience: clientId,
    algorithms: [algorithm],
    clockTolerance: 30,
    requiredClaims: ["iss", "sub", "aud", "exp", "iat", "nonce"],
  });
  if (payload.azp !== undefined && payload.azp !== clientId) {
    throw new Error("azp mismatch");
  }
  if (payload.nonce !== expectedNonce) {
    throw new Error("Nonce mismatch");
  }
  if (options.maxAge !== undefined) {
    if (payload.auth_time === undefined) throw new Error("auth_time missing");
    const age = Math.floor(Date.now() / 1000) - payload.auth_time;
    if (age > options.maxAge + 30) throw new Error("Authentication too old");
  }
  if (options.requiredAcr && !options.requiredAcr.includes(payload.acr)) {
    throw new Error("ACR not satisfied");
  }
  if (payload.exp - payload.iat > 900) {
    throw new Error("Lifetime exceeds policy");
  }
  return payload;
}
```

`createRemoteJWKSet` fetches keys from the fixed address and refreshes on an unknown identifier with a cooldown. `jwtVerify` verifies signature and standard claims. The explicit checks add `azp`, nonce, assurance, and lifetime policy. Expected output is the payload object. A thrown error indicates the failed check. Security considerations: the nonce comparison here is not constant time; for a higher assurance deployment, use a timing-safe comparison helper. Testing mirrors the Python module.

## Error Mapping

The calling handler should map library exceptions to a consistent outcome.

| Cause | Safe response |
|---|---|
| Token expired | Generic sign-in failure, log reason |
| Audience mismatch | Generic sign-in failure, log reason |
| Signature failure | Generic sign-in failure, alert on rate |
| Nonce mismatch | Discard flow and start new login |
| Algorithm rejected | Security alert, discard token |
| Key not found | Refresh once, then generic failure |

Never show the detailed reason to an unauthenticated user in a production application. It can help an attacker probe the validation logic. Log the reason with a flow identifier and keep tokens out of logs.

## Unit Test Structure

Purpose: verify each gate with a synthetic token. Prerequisites: `pytest` or a plain Python script and `PyJWT`. Use locally generated keys and fictional claims.

Write tests for a valid token, an expired token, a wrong audience, a wrong issuer, a wrong nonce, a missing nonce, an `azp` mismatch, an unsupported algorithm, an authentication time older than the maximum, and a lifetime beyond policy. Each test asserts the exact failure reason from `ValidationError`.

```python
import os
import time
import jwt

secret = os.urandom(32)
now = int(time.time())

def make_token(**overrides):
    claims = {
        "iss": "http://localhost:8080/realms/synthetic",
        "sub": "alice-test",
        "aud": "synthetic-client",
        "iat": now,
        "exp": now + 300,
        "nonce": "test-nonce-1234567890",
    }
    claims.update(overrides)
    return jwt.encode(claims, secret, algorithm="HS256")

expired = make_token(exp=now - 10)
audience = make_token(aud="other-client")
assert jwt.decode(make_token(), secret, algorithms=["HS256"],
                  audience="synthetic-client")["sub"] == "alice-test"
```

Expected output is a silent pass for the assertions. Security considerations: the test key is generated randomly at run time and never written to source; use the same discipline in production. Limitations: these tests check library behaviour, not the full module; configure the module with a local HS256 realm to exercise it end to end.

## Configuration Management

The module reads configuration once at import time. That design makes behaviour predictable and avoids a request changing the trust settings. In a container deployment, supply the values through environment variables populated by the secret manager. Do not read configuration from a file that the application process can modify.

The issuer and client identifier are not secrets but are security critical. A typo in either value will reject every token, which is safer than accepting the wrong ones. Validate them at start-up by fetching discovery and comparing the metadata issuer. Fail the process if the check fails, rather than serving a login endpoint that can never succeed.

The JWK Set address should come from discovery, not from a separate hardcoded value. A module that accepts a configured `OIDC_JWKS_URI` is convenient for a lab, but production code should derive it from the verified metadata. Doing so prevents a mismatch between the issuer and the key source.

The algorithm allow-list belongs in the module as a single value. If the provider supports several algorithms, choose one deliberately. A list that contains both symmetric and asymmetric algorithms is a sign that the design needs review, because symmetric algorithms require a shared secret that a public client cannot keep.

## Integrating with the Login Handler

The login handler calls the module after the code exchange. It passes the raw ID token, the nonce stored for the flow, and any assurance requirements for that route. The module returns claims; the handler then creates the local session using the subject and issuer values.

The handler consumes the nonce in its own store. A good pattern is to call the validation module first, then atomically consume the nonce, then create the session. If nonce consumption fails because the value was already used, the handler discards the flow and does not create a session.

Assurance requirements are route-specific. A normal login may need no ACR value; a financial action may require a specific one and a short maximum age. Pass those requirements explicitly rather than embedding them in the module, so that different routes can apply different policies.

Error handling at the handler level is simple. Catch `ValidationError`, log the reason and flow identifier, clear the pending login records, and return a generic failure page. Do not retry the code exchange automatically; a code is single-use and a retry will fail.

## Key Selection and Rotation in the Module

The `select_key` function requires exactly one eligible key. That strictness is useful during rotation. When the provider publishes two keys, only the one named by the token's `kid` is selected, so the presence of a second key does not create ambiguity. When an identifier is unknown, the function raises an error and the caller can refresh the JWK Set once.

A library based key set, such as `createRemoteJWKSet`, handles caching and refresh automatically. The Python example uses a simple fetch on each call to keep the logic visible. In production, add a cache with a time-to-live and a cooldown on refreshes, as described in [[26-Key-Rotation]].

Filtering by `use`, `alg`, and `kty` prevents a key intended for encryption from being used for signature verification. A provider that omits these members is still supported because the filter treats them as optional. A provider that publishes contradictory values is rejected, which is the safe outcome.

## Testing with a Local Provider

Purpose: run the module against a real provider with synthetic identities. Prerequisites: a local provider, a registered client, and the Python or Node.js module. Use the synthetic user `alice-test`.

Procedure. Complete a login with the code flow and capture the ID token. Set the required environment variables and call `validate` with the stored nonce. Record the returned claims. Then call it again with the same nonce; the nonce comparison fails only if the caller enforces one-time use, so also exercise the handler's store.

Next, capture a token from a second client and validate with the first client's configuration. The expected result is an audience error. Capture a token from a second realm and confirm a signature or issuer error. Finally, rotate the provider key and validate a new token without changing configuration; the key set refresh should make this work.

Expected output is a claims dictionary for valid tokens and a descriptive error for each invalid case. Security considerations: delete token files after the tests and use only fictional accounts. Limitations: a local provider in development mode may not use TLS; account for that difference when deploying.

## Review Checklist

A reviewer should confirm six properties. The algorithm is a fixed configuration value. The key source is fixed from discovery. The issuer and audience are passed to the library. The nonce is checked and consumed. Failures normalise to one error type. Logs contain no token material.

Then run the negative tests and confirm each reason. A module that passes all positive tests but fails to distinguish rejection reasons will be difficult to operate, because a configuration error and an active attack look identical in logs.

## Operational Deployment Notes

The module performs a network fetch for the JWK Set. In a service with strict egress rules, the provider address must be allowed. A blocked fetch appears as a validation failure for every login, so monitor network policy changes alongside authentication metrics.

Set a timeout on every network call. A provider that is slow or unreachable should produce a fast, clear failure rather than a request that hangs until the web server times out. A short timeout also limits the effect of a denial of service against the provider.

Library upgrades deserve a full test run. Verification defaults have changed between major versions, especially around required claims and algorithm handling. Pin versions in the dependency file and read the release notes before upgrading. Run the negative test set after every upgrade.

## Extending the Module

Some deployments need extra checks. A financial profile may require signed request objects or encrypted ID tokens. A government profile may require a specific ACR value and a signed UserInfo response. Add these checks as explicit options in the module, not as scattered code in handlers.

For encrypted ID tokens, add a decryption step before verification. Use a maintained JWE library and the key configured at registration. The plaintext is a signed JWT; pass it to the same verification function. Keep the two operations separate so that a failure can be attributed to the right layer.

For multi-tenant deployments, make the configuration a parameter rather than module-level constants. Pass the issuer, client identifier, and key set for the selected tenant. Never allow the token to choose which configuration is loaded; select it from trusted request context before calling the module.

## Anti-patterns in Review

A common anti-pattern is a function named `verify` that only calls `jwt.decode` without an algorithm list or expected values. Another is a helper that returns decoded claims on any exception so that the login can continue. Both should be treated as critical findings.

A third anti-pattern is storing the function result in a cookie and treating it as a session. Validation is a point-in-time decision. A claim that was true at validation may not be true later, and a signed cookie is not a server-side revocable session.

A fourth is checking audience or issuer after creating the session. The decision to create a session must come last, after every gate has passed. Code that writes the session early and validates later is difficult to repair without a redesign.

## Common Mistakes

The first mistake is decoding the token and checking claims manually instead of calling the library. The second is passing the token's `alg` value to the verifier. The third is fetching keys from a token-supplied URL. The fourth is leaving nonce handling out of the module entirely, so the caller forgets it.

The fifth mistake is catching all validation errors and returning decoded claims. The sixth is logging the token on failure. The seventh is using a module-level mutable cache that mixes issuers. Each mistake turns a strong library into a weak login path.

An eighth mistake is treating the library's default clock tolerance as adequate without measuring clock skew. Set the leeway deliberately. A ninth is accepting a token whose lifetime is far longer than your policy because the claims are otherwise valid. Add the lifetime check as shown.

## Final Integration Notes

The validation module is the gate between an untrusted token and a trusted session. Keep it small enough that a reviewer can read it in one sitting, and keep the security policy visible in its configuration. When you add a feature, add the corresponding negative test at the same time.

Document the expected values the caller must supply. A login handler that forgets to pass the nonce will produce tokens that fail validation in production, which is safer than a silent bypass but still a poor user experience. A startup check that exercises a synthetic token catches the mistake before deployment.

### Factoring Shared Logic

When several applications validate tokens, duplicate code leads to drift. One client may forget the `azp` check while another omits the lifetime policy. Put the verification logic in one library or service that all clients call. The library takes expected values as arguments and never reads them from the token.

A shared library also makes testing economical. Write the negative matrix once and run it for every consumer. When a library upgrade changes behaviour, one test run reveals the impact for all applications. This is a practical argument for centralisation that also improves security.

Keep the library small enough to review. A validation module with a hundred lines and a clear test suite is easier to trust than a framework that hides verification behind configuration. Explicit code makes it obvious which checks run and in what order.

### Handling Multiple Algorithms Safely

Some providers use different algorithms for ID tokens, access tokens, and logout tokens. A single verification helper that accepts any of them is dangerous. Give each token type its own helper with its own algorithm list, issuer, and audience. A logout token must never be accepted by the ID token path, and an access token must never be accepted as proof of a login.

During an algorithm migration the provider may publish both old and new keys. Configure the module with the one algorithm your application currently accepts. Add the new algorithm only after confirming that the provider has stopped signing with the old key and that every old token has expired. Then remove the old algorithm and the old key from the JWK Set in the same change window.

Reject a token whose header contains a critical parameter your library does not understand. Most libraries expose this as an unhandled-critical error. Treat it as a rejection, not a warning. An attacker may use a critical extension to change how the token should be interpreted.

### Observability

Validation metrics are a security signal. Count successes and failures by reason over time. A steady rate of expired tokens is normal. A sudden burst of signature failures is not. A single algorithm rejection may be a probe worth recording; a burst suggests active testing.

Log the issuer, client identifier, key identifier, and failure reason. Do not log the token, the nonce, or the decoded claims. Use a flow identifier to connect a failure to a login attempt without exposing the token value.

Expose a health check that confirms the provider metadata and JWK Set were fetched successfully. A client that cannot reach its provider will reject every token, and the root cause should be visible without reading authentication logs.

### Testing in Continuous Integration

Run the validation tests in the build pipeline. Synthesis a token with a short lifetime using a local key and configure the module to trust it in the test environment only. Cover the positive case and every negative case. Assert the exact error category.

Never use production credentials in a test. Generate keys in the test process and discard them afterwards. If the provider cannot be embedded in the pipeline, use a recorded synthetic token and a fixed JWK document. Mark such tests as fixtures, and refresh them when the provider version changes.

Add a test that reads the module configuration and asserts the algorithm list has exactly one entry. This catches a careless broadening of the allow-list during a refactor.

### Deployment Configuration

Configuration must be complete before the service starts. Validate at start-up that the issuer, client identifier, JWK address, algorithm, leeway, and maximum lifetime are present and internally consistent. Fetch discovery once and confirm the metadata issuer matches. A service that starts with missing configuration will fail every login and confuse operators.

Supply all values through environment variables populated by the deployment system. Keep the client secret in a secret manager. If the module uses private key JWT authentication, keep the private key in the same protected store and never copy it into an image.

Document the source of each value. An operator changing a provider should know which files or variables to update. Include the expected issuer string and the registered redirect address in that documentation, because they must match the provider exactly.

## Summary

A validation module should be small, explicit, and testable. Configure the algorithm, issuer, audience, key address, leeway, and lifetime policy from trusted settings. Use `PyJWT` or `jose` for signature verification and standard claims, then check `azp`, nonce, assurance, and policy explicitly. Normalise errors, log without token material, and cover every gate with a synthetic unit test.

## References

- [OpenID Connect Core 1.0, Section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html) — OpenID Foundation. Accessed 2026-11-27.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-27.
- [jose JavaScript library documentation](https://github.com/panva/jose) — Panva. Accessed 2026-11-27.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
