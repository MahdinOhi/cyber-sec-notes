---
title: Resource Server Validation
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth2
  - resource-server
  - token-validation
  - jwt
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - RFC 6750
  - RFC 7662
  - RFC 9700
---

# Resource Server Validation

> [!info]+ Key idea
>
> A resource server must validate every access token before it serves a request. Validation means checking integrity, issuer, audience, time, and scope. Decoding a token is not validation.

> [!warning]+ Never trust an undecoded token
>
> An attacker can place arbitrary content in a token. A resource server must verify a signature or resolve the token through introspection before it reads any claim. See [[32-JWT-Access-Tokens]] for token structure.

## Introduction

The resource server is the last participant in an OAuth 2.0 exchange. It hosts the API that the client wants to use. Everything that happened before, including user authentication and consent, matters only if the resource server enforces the resulting token correctly.

Validation has two parts. The first part answers "is this token genuine and still valid". The second part answers "does this token permit this operation on this object". Many implementations do the first part and forget the second. A valid token still does not grant access to every record in the API.

This note explains the validation steps, the two main token formats, error responses, and common mistakes. [[39-Access-Token-Validation]] provides a full implementation example. [[38-Protected-API]] shows how validation fits into an API.

## Presenting a bearer token

RFC 6750 defines three ways to present a bearer token. The recommended way is the Authorization header with the Bearer scheme. A request looks like this:

```http
GET /photos HTTP/1.1
Host: albumcloud.synthetic.example
Authorization: Bearer synthetic-access-token-value
Accept: application/json
```

Purpose: show the header form of a bearer token.

Explanation: the scheme name is `Bearer`, followed by a space and the token string. The token value shown is synthetic.

The other two methods are a form-encoded body parameter and a URI query parameter. The query parameter method is a last resort because URLs appear in logs and browser history. A resource server may support only the header method.

> [!note]+ Bearer means possession
>
> Anyone who holds a bearer token can use it. There is no built-in proof that the caller is the original recipient. Sender-constrained tokens address this; see [[29-Sender-Constrained-Tokens-DPoP-mTLS]].

## Validation steps

A resource server should perform the following steps for every protected request.

1. Extract the token from the Authorization header. Reject a missing or malformed header.
2. Verify integrity. For a signed token, verify the signature with a key from the trusted issuer. For an opaque token, call the introspection endpoint.
3. Check the issuer against a configured expected value.
4. Check the audience against this resource's identifier.
5. Check the time. The current time must be after `nbf` if present and before `exp`.
6. Check that the token type is the expected type and that the token has not been revoked.
7. Check the required scope for the endpoint.
8. Apply object-level authorization for the specific record.

Each step has a distinct failure mode. Skipping signature verification allows forged tokens. Skipping issuer checks allows tokens from another server. Skipping audience checks allows cross-API replay. Skipping expiry allows indefinite use. Skipping scope allows privilege escalation. Skipping object checks allows access to other users' data.

## The validation flow

The diagram below shows the decision path at the resource server. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  RQ["Incoming API request"] -->|"extract Authorization header"| EXT["Token present and well formed"]
  EXT -->|"verify signature or introspect"| INT["Token integrity confirmed"]
  INT -->|"check issuer"| ISS["Issuer matches configuration"]
  ISS -->|"check audience"| AUD["Audience matches this API"]
  AUD -->|"check expiry and revocation"| TIM["Token is current"]
  TIM -->|"check required scope"| SCO["Scope permits operation"]
  SCO -->|"check ownership and policy"| OBJ["Object level decision"]
  OBJ -->|"allow"| RES["Serve response"]
  OBJ -->|"deny"| ERR["Return 403"]
  INT -->|"failure"| ERR
  ISS -->|"failure"| ERR
  AUD -->|"failure"| ERR
  TIM -->|"failure"| ERR
  SCO -->|"failure"| ERR
```

Read the diagram as a series of gates. A request passes through each gate. Any failure leads to a rejection. The last gate is the object-level decision, which is separate from token validation.

## Local validation of signed tokens

A JSON Web Token has three parts: a header, a payload, and a signature. The header names the algorithm and often a key identifier. The payload carries claims. The signature proves that a key holder signed those two parts.

A resource server validates a JWT with a maintained library. It must never implement signature verification from scratch. The example below uses PyJWT.

```python
import jwt
import os

public_key = os.environ["OAUTH_JWKS_PUBLIC_KEY_PEM"]
expected_issuer = "https://auth.synthetic.example"
expected_audience = "https://albumcloud.synthetic.example/api"

def validate_access_token(authorization_header):
    if not authorization_header or not authorization_header.startswith("Bearer "):
        raise ValueError("Missing bearer token")
    token = authorization_header.split(" ", 1)[1]
    claims = jwt.decode(
        token,
        public_key,
        algorithms=["RS256"],
        issuer=expected_issuer,
        audience=expected_audience,
        options={"require": ["exp", "iat", "iss", "aud"]}
    )
    return claims
```

Purpose: verify a signed access token and return its claims.

Prerequisites: Python 3, the PyJWT package installed with `pip install PyJWT`, and a PEM public key from the authorization server. Use a synthetic lab key.

Dependencies: PyJWT and the cryptography package that PyJWT uses for RSA verification.

Explanation: `jwt.decode` verifies the signature with the specified algorithm. It checks the issuer and audience. It requires the presence of `exp`, `iat`, `iss`, and `aud`. The algorithm list is explicit to prevent algorithm confusion. The function returns claims only after all checks pass.

Expected output format: a dictionary of claims such as `sub`, `scope`, `iss`, `aud`, and `exp`.

Error handling: `jwt.InvalidTokenError` and its subclasses signal failures. Map them to an HTTP 401 response.

Security considerations: never use `algorithms` with a value taken from the token header. Never accept the `none` algorithm. Never skip audience or issuer checks. Do not print the token.

Limitations: the example loads a single key from an environment variable. A production service loads a key set and selects by key identifier. It was not executed while writing this note, so no output is claimed.

## Opaque tokens and introspection

An opaque token is a random string. The resource server cannot read claims from it. It calls the introspection endpoint defined in RFC 7662.

The request is a POST to the introspection endpoint with the token value and a client credential for the resource server. The response is a JSON document with an `active` field. An inactive token needs no further processing.

```python
import json
import os
import urllib.parse
import urllib.request

endpoint = os.environ["OAUTH_INTROSPECTION_ENDPOINT"]
rs_id = os.environ["RS_CLIENT_ID"]
rs_secret = os.environ["RS_CLIENT_SECRET"]

def introspect(token):
    body = urllib.parse.urlencode({
        "token": token,
        "token_type_hint": "access_token"
    }).encode("utf-8")
    request = urllib.request.Request(endpoint, data=body, method="POST")
    request.add_header("Content-Type", "application/x-www-form-urlencoded")
    with urllib.request.urlopen(request, timeout=5) as response:
        result = json.load(response)
    if not result.get("active"):
        return None
    return result
```

Purpose: resolve an opaque token through the introspection endpoint.

Prerequisites: Python 3, a registered resource server credential, and the three environment variables.

Dependencies: none beyond the Python standard library.

Explanation: the function sends the token to the introspection endpoint. It returns the claim set only when `active` is true. The resource server must still check issuer, audience, scope, and time using the returned values.

Expected output format: a dictionary of claims or `None`.

Error handling: a network failure should be treated as a temporary failure, not as permission granted.

Security considerations: introspection requests carry credentials. Protect them with TLS and never log the body.

Limitations: a live introspection call adds latency and a dependency on the authorization server. It was not executed while writing this note, so no output is claimed.

## Issuer and audience checks

The issuer must be compared with a configured expected value. This value should come from deployment configuration, not from the token. A server that accepts whatever issuer the token claims will accept tokens from any provider it can reach.

The audience must match the resource server's own identifier. RFC 8707 lets a client request a token for one resource. The authorization server records that value as the audience. A resource server that ignores audience may accept a token minted for a different API.

A token may contain several audiences. The resource server checks that its own identifier is among them. A token with no audience should be rejected.

## Scope and object-level decisions

Scope is checked after token integrity. An endpoint that reads photos requires `photos.read`. An endpoint that deletes photos requires `photos.delete`. The mapping from endpoint to scope should be defined in code near the endpoint, not in a distant configuration file that drifts.

Object-level authorization comes last. A token with `photos.read` permits reading photos, but it does not necessarily permit reading another user's photos. The resource server must compare the token subject with the owner of the requested record. This is the same broken access control problem described in [[18-IDOR-and-BOLA]].

> [!important]+ Three different questions
>
> Token integrity asks whether the token is genuine. Scope asks what the token may do. Object-level authorization asks whether this caller may act on this record. All three must be answered.

## Error responses

RFC 6750 defines the `WWW-Authenticate` header for bearer token errors. A 401 response should include the scheme and an error code. Common values are `invalid_token` for a bad token and `invalid_request` for a malformed header.

A failed scope or object-level check normally returns HTTP 403. The response should not explain in detail why access was denied, because that helps an attacker enumerate resources.

## JWT validation pitfalls

Signed tokens are convenient because validation needs no network call. That convenience produces several recurring mistakes.

The first mistake is selecting the verification algorithm from the token header. An attacker can craft a token whose header names a different algorithm. A verifier must have an explicit list of allowed algorithms. The example in this note passes `algorithms=["RS256"]` for that reason.

The second mistake is accepting the `none` algorithm. Some libraries treat an unsigned token as valid when `none` is allowed. Never allow it.

The third mistake is skipping audience verification. A valid signature proves only that the issuer created the token. It says nothing about which API should accept it.

The fourth mistake is ignoring the key identifier. An issuer may rotate keys. A verifier should select the public key whose identifier matches the token header, and re-fetch the key set when it sees an unknown identifier.

The fifth mistake is treating a decoded payload as facts without checking time. A signed token from last year is still signed. The expiry claim must be enforced.

## Introspection response handling

Introspection returns an `active` field. A false value means the resource server should reject the token immediately. There is no need to examine other fields.

When `active` is true, the response may include issuer, audience, scope, subject, expiry, and other claims. The resource server must still check the values it cares about. A common error is assuming that an active token is automatically appropriate for this API.

Introspection responses can contain more information than the client needs. A resource server should read only the fields it uses. It should not echo the full response to the caller.

Introspection adds a network dependency. If the authorization server is unavailable, the resource server must decide how to fail. Denying access is the safe choice. Serving requests from a cached active result is risky because revocation would be missed.

## Key distribution and rotation

A resource server that validates JWTs needs the issuer's public keys. RFC 8414 publishes the `jwks_uri`. The resource server fetches the set and caches it.

Rotation works by publishing a new key while keeping the old one available. New tokens are signed with the new key. Old tokens remain valid until expiry. The resource server may see a token with an unknown key identifier. It should re-fetch the set once, then reject if the key is still absent.

A resource server must limit re-fetch attempts. An attacker can send many tokens with random key identifiers to cause a flood of requests to the key endpoint. Rate limiting the re-fetch is a practical defence.

## Error handling and responses

RFC 6750 defines `WWW-Authenticate` for bearer errors. A 401 response should include the Bearer scheme and an error code such as `invalid_token`. A malformed header uses `invalid_request`.

A scope failure normally produces HTTP 403 rather than 401. The caller has a valid token but lacks permission. The response should not explain which scope was missing in detail.

A server should not reveal whether a token exists when it rejects a request. A generic message avoids helping an attacker probe the system.

## Testing validation

A validation test suite should cover the following cases with synthetic tokens.

- A token signed by the expected key with correct issuer, audience, and scope is accepted.
- A token signed by a different key is rejected.
- A token with the wrong issuer is rejected.
- A token with the wrong audience is rejected.
- An expired token is rejected.
- A token with an insufficient scope is rejected.
- A token for another user's object is rejected.
- A token using the `none` algorithm is rejected.

Run these tests in an isolated lab. Never use production tokens in a test suite.

## Review questions

1. Why must the algorithm list be configured rather than read from the token?
2. What does the `active` field of an introspection response mean?
3. Why is an audience check still needed after signature verification?
4. How should a resource server handle an unknown key identifier?
5. Which HTTP status suits a scope failure?

## Common mistakes

A frequent mistake is decoding a JWT without verifying the signature. Another is accepting the algorithm named in the token header. A third is checking scope but not audience.

A fourth mistake is treating a successful introspection response as sufficient. The response tells you the token is active. It does not tell you that the token is for this API.

A fifth mistake is skipping object-level checks because the token is valid. A valid token with the right scope can still be used to read another tenant's data.

## Synthetic case study: an album API

A synthetic photo service exposes an API at `albumcloud.synthetic.example`. It accepts bearer tokens issued by `auth.synthetic.example`. The API team configures three values at startup: the expected issuer, the expected audience, and the location of the JWKS document.

A request arrives with an Authorization header. Middleware extracts the token and verifies its signature with a key selected by the key identifier. It checks that the issuer matches the configured value and that the audience contains the API identifier. It checks expiry with a small tolerance for clock skew. It reads the scope claim and compares it with the scope required by the route.

The handler for a single photo then checks that the photo owner matches the token subject. This last check prevents a caller with a valid read token from fetching another user's photo.

One day an attacker presents a token signed by a different authorization server. The signature check fails before any claim is read. On another day a token for the billing API arrives. Its signature is valid, but the audience check rejects it. Both attacks are stopped by configuration that the API team controls.

## Security analysis with STRIDE

Spoofing. An attacker may forge a token. Signature verification and a trusted key set address this. An attacker may also replay a stolen token. Short lifetimes and sender constraining reduce the window.

Tampering. An attacker may alter a token's claims. Any change breaks the signature. An attacker may alter an HTTP header. TLS protects the request in transit.

Repudiation. The API should log a request identifier, token subject, outcome, and endpoint. It must not log the token value.

Information disclosure. A token with a broad scope may reveal data the service did not intend. Narrow scopes and object-level checks address this.

Denial of service. A flood of invalid tokens can exhaust verification resources. Rate limiting and caching of verified keys help.

Elevation of privilege. A token with a different audience or fewer scopes must not grant extra access. Both checks are mandatory.

## Operational runbook

Configure each API with an expected issuer and audience before deployment. Refuse to start if either value is missing.

Fetch the key set at startup and refresh it when an unknown key identifier appears. Rate limit re-fetch attempts.

Map each route to a required scope explicitly. Deny by default for routes with no mapping.

Test object-level authorization for every endpoint that returns a specific record. A scope check is not a substitute.

Monitor validation failures by reason. A rise in audience failures may mean a client is sending tokens to the wrong API. A rise in signature failures may mean a key rotation problem.

## Review questions

1. Which three configuration values should every API define?
2. Why is object-level authorization still needed after a scope check?
3. How does a resource server respond to an unknown key identifier?
4. Which STRIDE category covers a replayed token?
5. What should an API log on a validation failure?

## Comparing local and introspection validation

Local validation of signed tokens removes a network dependency from every API call. It also lets the resource server make decisions when the authorization server is unavailable. The cost is key management and the difficulty of immediate revocation.

Introspection gives the authorization server control. A revoked token becomes inactive immediately. The cost is a network call on every request and a dependency on the authorization server's availability.

A common hybrid design uses short-lived JWTs for most APIs and introspection for a small number of high-risk operations. The high-risk endpoint accepts the latency in exchange for immediate revocation.

The two formats also differ in information exposure. A JWT carries readable claims that anyone holding the token can inspect. An opaque token reveals nothing. A service that places sensitive attributes in a token should prefer opaque tokens or introspection.

## Relationship to object-level authorization

Token validation answers whether the caller holds a valid credential. It says nothing about the specific record. A resource server must determine the tenant and owner of the requested object and compare them with the token context.

A typical check reads a tenant identifier from the validated token and compares it with the tenant of the record. A mismatch returns 403. A further check may compare the token subject with the record owner. Some systems use a role claim, but a role from a token must be trusted only if the token is validated and the role is part of the signed claims.

Broken object-level authorization is one of the most common API vulnerabilities. A perfect token validator does not fix it. See [[18-IDOR-and-BOLA]] for the underlying problem.

## Review questions

1. Which validation method removes a network dependency?
2. Which method supports immediate revocation?
3. Why might a high-risk endpoint use introspection?
4. What does object-level authorization check after token validation?
5. Why must a role claim be read only from a validated token?

## Validation in layered architectures

An API gateway may perform the first validation gates and pass verified claims to the application in a signed internal header. The application must trust only its gateway. A caller that can bypass the gateway and reach the application directly could forge the internal header. Network policy should block direct access.

If the application performs its own validation, the gateway check is redundant but harmless. Redundancy is useful when the two layers are operated by different teams.

## Validation and privacy

A verified token may carry personal attributes. A resource server should read only the claims it needs. It should not copy the whole claim set into application logs or downstream headers. Data minimization applies to token claims just as it applies to other identity data.

## Summary of required checks

The following checklist can be used during a code review. The token is extracted from the Authorization header. Integrity is verified with a trusted key or introspection. The issuer matches configuration. The audience includes this resource. The time is valid. The scope covers the endpoint. The object belongs to the caller's tenant or ownership context. Failures return 401 or 403 without revealing details. No token value appears in logs.

A reviewer who finds a missing item should treat it as a defect. A signed token with no audience check is still a defect. A valid token with no object check is still a defect. The checks are independent and each one closes a different attack.

## Summary

Resource server validation is a chain of gates. Verify integrity, check issuer, check audience, check time, check scope, then apply object-level policy. Use maintained libraries for signature verification. Never decode a token and trust it without validation.

## References

- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 7662: OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
- [RFC 9700: Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
