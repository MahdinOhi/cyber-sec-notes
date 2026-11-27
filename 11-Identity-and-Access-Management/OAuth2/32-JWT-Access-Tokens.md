---
title: JWT Access Tokens
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - jwt
  - jws
  - access-token
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# JWT Access Tokens

> [!info]+ Key idea
>
> A JWT access token is a self-contained, signed credential that a resource server can validate locally. Its claims are Base64url encoded, not encrypted, so anyone holding the token can read them. Signature verification makes the claims trustworthy; it does not make the token confidential or automatically safe.

## 1. Introduction

A JSON Web Token (JWT, RFC 7519) is a compact format for representing claims between two parties. When used as an OAuth access token, it carries information such as the issuer, audience, subject, scopes, and expiry. The authorization server signs it, and any resource server with the public key can verify it without calling the authorization server.

This property is attractive. It removes a network dependency from every API request and lets many services validate tokens locally. It also changes the security model. A signed token is self-contained, so revocation is hard, and a readable token may disclose information to clients and logs. The phrase "JWT is safer than an opaque token" is not correct. It is different, with different trade-offs. See [[35-JWT-vs-Opaque-Tradeoffs]].

## 2. Structure

A JWT has three parts separated by dots: header, payload, and signature.

```text
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9
.
eyJpc3MiOiJodHRwczovL2FzLmV4YW1wbGUudGVzdCIsImF1ZCI6ImFwaS5leGFtcGxlLnRlc3QiLCJleHAiOjE3NjQxNjQ4MDB9
.
c2lnbmF0dXJlLXZhbHVlLWlsbHVzdHJhdGl2ZQ
```

The header declares the algorithm and token type. The payload holds claims. The signature is computed over the encoded header and payload. Base64url encoding is a transport encoding; anyone can decode it. Do not place secrets in a JWT payload.

A typical access token payload:

```json
{
  "iss": "https://as.example.test",
  "aud": "https://api.example.test",
  "sub": "user-1042",
  "client_id": "lab-web-client",
  "scope": "read:profile write:profile",
  "iat": 1764164400,
  "exp": 1764168000,
  "jti": "7f3c2a1e-9b4d-4f6a-8c21-0d5e3f7a9b12"
}
```

Explanation: `iss` identifies the authorization server, `aud` the intended API, `sub` the principal, `scope` the granted permissions, `iat` and `exp` the lifetime, and `jti` a unique identifier. All of these are claims, and all must be validated. A reader can decode them; only the signature makes them trustworthy.

## 3. Signing algorithms

Algorithms used for JWT access tokens include RS256 (RSA with SHA-256) and ES256 (ECDSA with P-256 and SHA-256). HMAC-based HS256 is sometimes used but requires a shared secret between the authorization server and every resource server, which weakens isolation. RFC 8725 recommends strong algorithms and explicit algorithm selection.

> [!warning]+ Algorithm confusion
>
> Never choose the verification algorithm from the token header without an allow list. An attacker can change the header to `none` or to an HMAC algorithm and craft a token that a naive verifier accepts. PyJWT and jose require an explicit algorithm list; use it.

## 4. Validation

A resource server validates a JWT access token in this order:

1. Parse the token and check that the header type and algorithm are expected.
2. Fetch the signing key from the issuer's JWKS endpoint, using a cached client.
3. Verify the signature with an explicit algorithm allow list.
4. Check that `iss` equals the configured issuer exactly.
5. Check that `aud` contains this API's identifier.
6. Check `exp` and `nbf` with a small leeway.
7. Apply scope or role checks.

```python
import os
import jwt
from jwt import PyJWKClient

JWKS = PyJWKClient(os.environ["OAUTH_JWKS_URL"])


def validate(token: str) -> dict:
    key = JWKS.get_signing_key_from_jwt(token).key
    return jwt.decode(
        token,
        key,
        algorithms=["RS256", "ES256"],
        issuer=os.environ["OAUTH_ISSUER"],
        audience=os.environ["OAUTH_API_AUDIENCE"],
        options={"require": ["exp", "iat", "iss", "aud"]},
        leeway=30,
    )
```

Explanation: the algorithm list is explicit, critical claims are required, and time checks use a thirty-second leeway. The JWKS client caches keys and supports rotation. Dependencies: Python 3.10+, PyJWT with cryptography. This is `NOT_TESTED` here.

See [[39-Access-Token-Validation]] and [[23-Token-Audience-and-Issuer]] for full validation notes.

## 5. Security analysis

| Property | Benefit | Risk |
|---|---|---|
| Self-contained | No introspection call | Cannot be revoked locally without a deny list |
| Signed | Claims cannot be altered | Signature does not provide confidentiality |
| Readable claims | Easy debugging | May expose user or tenant data |
| Local validation | Scales across services | Each service must validate correctly |
| `jti` present | Supports replay detection | Requires a shared cache to be useful |

Residual risks: stolen JWTs are immediately usable; key rotation must be handled correctly; a token with excessive scope remains valid until expiry. Sender constraint (RFC 9449) addresses theft; short lifetimes address exposure; scope checks address privilege.

## 6. Practical implementation

### 6.1 Django REST Framework authentication class

```python
import os
import jwt
from jwt import PyJWKClient
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed

jwks = PyJWKClient(os.environ["OAUTH_JWKS_URL"])


class JWTAuthentication(BaseAuthentication):
    def authenticate(self, request):
        parts = request.META.get("HTTP_AUTHORIZATION", "").split()
        if not parts or parts[0].lower() != "bearer":
            return None
        try:
            key = jwks.get_signing_key_from_jwt(parts[1]).key
            claims = jwt.decode(
                parts[1],
                key,
                algorithms=["RS256"],
                audience=os.environ["OAUTH_API_AUDIENCE"],
                issuer=os.environ["OAUTH_ISSUER"],
                options={"require": ["exp", "iss", "aud"]},
            )
        except jwt.PyJWTError as exc:
            raise AuthenticationFailed("Invalid token") from exc
        return (claims, None)
```

Explanation: verified claims become the request principal. Downstream permission classes can inspect `scope`. Dependencies: Django REST Framework and PyJWT. This is `NOT_TESTED` here.

### 6.2 Express with jose

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const jwks = createRemoteJWKSet(new URL(process.env.OAUTH_JWKS_URL));

async function authenticate(req, res, next) {
  const match = (req.headers.authorization || "").match(/^Bearer\s+(\S+)$/i);
  if (!match) return res.status(401).end();
  try {
    const { payload } = await jwtVerify(match[1], jwks, {
      issuer: process.env.OAUTH_ISSUER,
      audience: process.env.OAUTH_API_AUDIENCE,
      algorithms: ["RS256", "ES256"],
    });
    req.auth = payload;
    next();
  } catch {
    res.status(401).end();
  }
}
```

Explanation: `createRemoteJWKSet` handles key rotation. Dependencies: Node 20+, jose. This is `NOT_TESTED` here.

## 7. Advanced considerations

### 7.1 Key rotation

Publish new keys in JWKS before using them to sign. Keep old keys published until all tokens signed with them have expired. Clients must refresh their JWKS cache when they encounter an unknown `kid`. A failure to do so causes valid tokens to be rejected after rotation.

### 7.2 Revocation

A JWT cannot be unissued. Options are very short lifetimes, a deny list keyed by `jti`, or an introspecting gateway. A deny list reintroduces central state; short lifetimes are the usual first choice. See [[25-Token-Revocation]].

### 7.3 Confidentiality

A signed JWT is readable. If claims contain sensitive data, use encrypted JWTs (JWE) or avoid placing the data in the token. Do not assume Base64url is encryption.

### 7.4 Audience and resource indicators

Request a specific audience with the `resource` parameter (RFC 8707) so the token is addressed to one API. See [[23-Token-Audience-and-Issuer]].

### 7.5 Token exchange

Token exchange (RFC 8693) can issue a narrower JWT for a downstream service. See [[37-Token-Exchange]].

## 8. Common mistakes and misconceptions

- Decoding a JWT and trusting its claims without verifying the signature.
- Treating Base64url as encryption.
- Accepting the algorithm from the token header.
- Skipping issuer or audience checks.
- Using a very long access token lifetime.
- Publishing a new signing key before clients can fetch it, or removing the old key too soon.
- Assuming JWTs are automatically safer than opaque tokens.

## 9. Summary

JWT access tokens are self-contained and locally verifiable. Verify the signature with an explicit algorithm list, then check issuer, audience, expiry, and required claims. Treat payload data as readable, keep lifetimes short, plan key rotation, and add sender constraint or a deny list where theft or revocation is a concern.

## 9. Why JWT is not automatically safer

A common claim in tutorials is that JWT access tokens are safer because they are signed. That claim confuses integrity with confidentiality and validation with policy. Consider the properties carefully.

An opaque token is a random handle. An attacker who steals it has a credential, but the token reveals nothing about the user or the grant. A JWT is self-contained and readable. An attacker who steals it gets both a credential and a description of the user, the scope, and the internal identifiers. That is a greater information disclosure.

Signature verification proves that the authorization server produced the claims. It does not prove that the token was intended for this API, that it is still valid, or that the presenter is the original recipient. Those properties come from audience checks, expiry checks, and sender constraint. An implementation that verifies the signature but skips audience is less safe than an opaque token validated through introspection that checks `active`.

JWTs are also harder to revoke. An opaque token is invalidated by changing one server-side record. A JWT remains valid until expiry unless the system adds a deny list or an introspection step. The extra machinery reintroduces the central dependency that self-contained tokens were meant to remove.

> [!important]+ Balanced view
>
> JWTs are useful when many services must validate tokens locally without a network call. They are not inherently more secure. Choose the format from operational requirements, then apply the same validation policy to either format. See [[35-JWT-vs-Opaque-Tradeoffs]].

## 10. Background and standards evolution

JWT was standardised as RFC 7519 in 2015, building on JSON Object Signing and Encryption work. It defined a compact representation of claims with three parts and a set of registered claim names. RFC 7515 defined JWS, the signing mechanism, and RFC 7516 defined JWE, encryption. RFC 7517 defined JWK, the key format, and RFC 7518 defined the algorithms.

OAuth 2.0 adopted JWT as an access token format but did not require it. RFC 8725, published later, collected best practices: use strong algorithms, validate issuer and audience, avoid none, protect against algorithm confusion, and use short lifetimes. RFC 9700 (BCP 240, January 2025) placed JWT access tokens in the wider OAuth security picture and recommended sender-constrained tokens.

The sequence matters for learners. A format specification tells you how to build and parse a token. It does not tell you how to deploy it safely. Later documents supply that guidance. When reading an old tutorial that verifies only the signature, recognise that it predates the current baseline.

## 11. Worked example of algorithm confusion

The following lab uses synthetic keys and a local harness. Do not point it at a real provider.

Setup: a resource server accepts RS256 and has a public key in its JWKS. A developer mistakenly chooses the verification algorithm from the token header without an allow list.

Step 1: the attacker reads the public key from the JWKS endpoint. Public keys are meant to be readable.

Step 2: the attacker crafts a token with the header `alg: HS256` and signs it with HMAC using the public key bytes as the secret. This is possible because the public key text is known.

Step 3: a naive verifier reads `alg: HS256`, constructs an HMAC verifier with the configured public key, and accepts the forged token. The attacker can set any issuer, audience, and subject.

Step 4: the developer fixes the verifier with an explicit allow list of asymmetric algorithms. The forged token is rejected before any claim is read. PyJWT and jose enforce this when the caller passes `algorithms`.

Record the result categories, not token values. Run this only in a lab such as [[Token-Validation-Lab]].

## 12. Key rotation in detail

Signing keys change. A robust rotation procedure has four phases. First, publish the new public key in JWKS while continuing to sign with the old key. Second, wait until all clients have refreshed their JWKS caches. Third, switch signing to the new key. Fourth, keep the old key published until every token signed with it has expired.

The maximum access token lifetime sets the minimum retention period. If tokens live for ten minutes, the old key can be removed after ten minutes plus clock leeway. If tokens live for an hour, retention is an hour.

Clients must handle an unknown key identifier. A cached JWKS that does not contain the key referenced by a token should trigger a refresh and one retry. Without that behaviour, valid tokens are rejected after rotation. The maintained PyJWT `PyJWKClient` and the `jose` remote JWKS set implement this pattern.

## 13. Validation checklist for reviewers

1. Is the algorithm restricted to an allow list?
2. Is the `typ` header checked where the ecosystem defines a value?
3. Is the issuer compared exactly with trusted metadata?
4. Is this API's identifier present in the audience?
5. Are `exp`, `iat`, `iss`, `aud`, and `sub` required?
6. Is leeway thirty seconds or less?
7. Are signing keys fetched from a trusted JWKS endpoint?
8. Does the JWKS client refresh on an unknown key identifier?
9. Are validation failures returned as generic 401 responses?
10. Are token values excluded from logs and traces?
11. Are token lifetimes short enough that revocation is rarely needed?
12. Is sender constraint enabled for high-value APIs?

A "no" on items 1, 4, or 5 should block deployment.

## 14. Testing JWT validation in a lab

Use synthetic keys and local tokens.

- Present a genuine token and confirm acceptance.
- Change the audience and confirm rejection.
- Change the issuer and confirm rejection.
- Expire a token and confirm rejection with a small leeway.
- Set `alg` to `none` and confirm rejection.
- Sign with HS256 using the public key as a guessed secret and confirm rejection.
- Sign with an untrusted RSA key and confirm rejection.
- Remove a required claim and confirm rejection.
- Rotate the signing key and confirm the JWKS client adapts.

Record result categories only. These are `NOT_TESTED` procedures here.

## 15. Token lifecycle perspective

```mermaid
flowchart TD
    A["AS signs JWT with private key"] --> B["Token contains iss aud exp sub"]
    B --> C["Client sends token to API"]
    C --> D["API fetches public key from JWKS"]
    D --> E["Verify signature and claims"]
    E --> F{"All checks pass"}
    F -->|"No"| G["Reject"]
    F -->|"Yes"| H["Serve request"]
    H --> I["Expiry or deny list ends validity"]
```

Related controls are in [[11-Token-Lifecycle]], [[23-Token-Audience-and-Issuer]], [[34-Token-Expiration-and-Audience]], and [[39-Access-Token-Validation]].

## 16. Claims in detail

Registered claims have standard names in RFC 7519. `iss` names the issuer. `sub` names the subject. `aud` names the recipients. `exp`, `nbf`, and `iat` control time. `jti` provides a unique identifier. OAuth access tokens often add `client_id`, `scope`, and `cnf` for sender constraint. OpenID Connect ID tokens add `nonce`, `auth_time`, and `azp`, but those belong to authentication and are described in the OpenID Connect notes.

Private claim names are allowed. Use them sparingly and document them. A private claim crosses a trust boundary when the token leaves the authorization server, so do not put internal database keys or sensitive attributes in it. An API that needs detailed user data should fetch it from a protected endpoint using the token.

The `aud` claim may be a string or an array. A resource server accepts the token if its own identifier appears. An array with many audiences increases replay potential and deserves review.

## 17. Privacy considerations

A JWT payload is readable by the client and by anyone who obtains the token. Do not place passwords, MFA secrets, recovery codes, private keys, or sensitive personal data in a payload. Do not treat Base64url as a confidentiality mechanism. If confidentiality is required, use JWE (RFC 7516) or keep the data server-side.

Consider logging. Many API gateways record request headers. If an Authorization header is logged, the JWT inside it can be decoded by anyone with log access. Redact the header at the logging layer and store only a digest of the token for correlation.

## 18. Error handling and diagnostics

Validation failures should return a generic 401 response. Detailed reasons belong in server logs with a token digest. A distinct error category for each failure helps diagnosis, but the external response should not distinguish `invalid_audience` from `bad_signature`.

Diagnostics are useful during development. Log the issuer and audience values seen in a rejected token, because a mismatch often reveals a configuration error. Do not log the full token. A common rollout bug is a new audience string that some services have not received; metrics by failure category make that visible quickly.

## 19. Testing and verification checklist

1. Confirm that a genuine token is accepted.
2. Confirm that a token signed by an untrusted key is rejected.
3. Confirm that `alg: none` is rejected.
4. Confirm that a symmetric algorithm is rejected when not in the allow list.
5. Confirm that issuer and audience mismatches are rejected.
6. Confirm that an expired token is rejected with small leeway.
7. Confirm that a token missing required claims is rejected.
8. Confirm key rotation works without a restart.
9. Confirm that logs contain no token values.

Record categories only. These are `NOT_TESTED` procedures here; use [[Token-Validation-Lab]] as the exercise.

## 12. Field notes on JWT deployment

Observation one: unverified decoding. A developer decodes the JWT payload to obtain the user identifier and skips signature verification because the API sits behind a gateway. An attacker crafts a token with an arbitrary subject. The fix is to verify the signature at the gateway and pass a signed internal identity, or verify in the API. Decoding never establishes trust.

Observation two: algorithm confusion. A verifier chooses the algorithm from the token header. An attacker changes the header to HS256 and signs with the public key as the secret. The fix is an explicit algorithm allow list in the verification call. PyJWT and jose both require this.

Observation three: key rotation outage. The authorization server publishes a new key and removes the old one immediately. Tokens signed with the old key are still valid for ten minutes. Every API rejects them. The fix is to publish the new key first, switch signing, and retain the old key until all its tokens expire.

Observation four: sensitive claims. A team places an email address and an internal user identifier in the JWT payload. The token is logged by an error tracker. The data is now in a support system. The fix is to keep the payload minimal and fetch sensitive attributes from a protected endpoint. A signed JWT is not encrypted.

Observation five: long lifetime. An API accepts JWTs valid for twenty-four hours because revocation is difficult. A stolen token works for a day. The fix is a ten-minute access token plus refresh, and a deny list or introspection for the rare case where immediate revocation is needed.

## 13. Detailed validation checklist

1. Is the algorithm restricted to an allow list?
2. Is the `typ` header checked where the ecosystem defines it?
3. Is issuer compared exactly with metadata?
4. Is this API's identifier in the audience?
5. Are `exp`, `iat`, `iss`, `aud`, and `sub` required?
6. Is leeway thirty seconds or less?
7. Are keys fetched from a trusted JWKS endpoint?
8. Does the resolver refresh on an unknown key identifier?
9. Are failures returned as generic 401 responses?
10. Are token values excluded from logs and traces?
11. Are lifetimes short enough that revocation is rarely needed?
12. Is sender constraint enabled for high-value APIs?

A "no" on items 1, 4, or 5 should block deployment.

## 14. Verification matrix

| Check | Expected result | Failure meaning |
|---|---|---|
| Genuine token | Accepted | Baseline works |
| Token signed by untrusted key | Rejected | Key allow list missing |
| `alg: none` | Rejected | Algorithm policy missing |
| HS256 with public key secret | Rejected | Confusion defence missing |
| Wrong audience | Rejected | Audience check missing |
| Expired token | Rejected | Time check missing |
| Missing `sub` | Rejected | Required claims missing |
| New signing key | Accepted after JWKS refresh | Rotation broken |

Record result categories only. These are `NOT_TESTED` procedures here; see [[Token-Validation-Lab]].

## 15. Operational playbook

Publish new signing keys before using them. Retain old keys until all tokens signed with them expire. Alert on unknown key identifier events, which usually indicate a rotation ordering problem. Store private keys in a hardware module or managed key service; never place them in source control.

Monitor validation failures by category. A spike in bad signature events may indicate an attack or a key rotation error. A spike in audience failures may indicate a client calling the wrong API. Log token digests, not token values.

When a token leak is reported, add its digest to a deny list if one exists, revoke any associated refresh token, and review logs for use. Because JWTs are self-contained, revocation of the signing key is a last resort that invalidates every token and should be planned carefully.

## 16. Summary

JWT access tokens are self-contained and locally verifiable. Verify the signature with an explicit algorithm list, then check issuer, audience, expiry, and required claims. Treat payload data as readable, keep lifetimes short, plan key rotation, and add sender constraint or a deny list where theft or revocation is a concern.

## References

- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 8725 — JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [PyJWT Documentation](https://pyjwt.readthedocs.io/) — PyJWT maintainers. Accessed 2026-11-27.
