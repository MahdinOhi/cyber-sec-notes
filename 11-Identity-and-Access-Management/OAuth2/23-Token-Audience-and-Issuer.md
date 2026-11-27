---
title: Token Audience and Issuer
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - jwt
  - audience
  - issuer
  - validation
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Token Audience and Issuer

> [!info]+ Key idea
>
> An access token must say who issued it and which API may accept it. The issuer claim (`iss`) identifies the authorization server; the audience claim (`aud`) identifies the intended resource server. A resource server that accepts a valid token without checking both claims will accept tokens meant for another API.

## 1. Introduction: a token without an address

A bearer access token is a credential. Whoever presents it gets the access it describes. That convenience is also the problem. A token issued for a reporting API would work perfectly well at a payment API if the payment API only checks the signature and the expiry. The signature proves that some authorization server produced the token; it does not prove that the token was meant for this API.

Two claims solve this. The issuer claim (`iss`) names the authorization server that created the token. The audience claim (`aud`) names the resource server or API for which the token was created. Together they turn a generic credential into an addressed one. RFC 7519 defines both claims for JWTs, and RFC 8707 defines a way for a client to request an audience explicitly through the `resource` parameter.

The same need exists for opaque tokens, but the information lives in the introspection response instead of in the token itself. RFC 7662 defines introspection fields including `iss`, `aud`, `sub`, `scope`, `exp`, and `active`. Whether the token is a JWT or an opaque string, the resource server must validate issuer and audience. See [[33-Token-Introspection]] and [[31-Opaque-and-Bearer-Tokens]].

> [!important]+ Decoding is not validation
>
> Base64url decoding a JWT reveals its claims, but it proves nothing. An attacker can craft a token with any `iss` and `aud` values. Only a verified signature or a trusted introspection response makes the claims trustworthy, and only an exact comparison with locally configured values makes them relevant.

## 2. Terminology

Issuer (`iss`): a URL that uniquely identifies the authorization server. It must match the value in the server's metadata document (RFC 8414) exactly. For OpenID Connect, the `iss` in the ID token must match the `iss` in the discovery document.

Audience (`aud`): a string or array of strings naming the recipients for which the token is intended. A JWT access token normally carries one audience, the target API. A resource server must check that its own identifier appears in the audience list.

Authorized party (`azp`): an OpenID Connect claim used when the audience contains more than one value. It identifies the client that obtained the ID token. For access tokens, the client identifier is more often found in a `client_id` claim or in introspection data.

Resource indicator (`resource`): an OAuth 2.0 parameter defined by RFC 8707. The client sends it in the authorization request and the token request to name the target resource. The authorization server binds the resulting token to that resource, typically by placing it in `aud`.

Subject (`sub`): the principal on whose behalf the token was issued. It identifies the user or service, not the API. Do not confuse subject with audience.

## 3. Threats addressed

### 3.1 Cross-API token replay

An organisation runs several APIs under one authorization server. A client obtains a token for the low-value reporting API. An attacker steals that token and presents it to the high-value admin API. If the admin API checks only the signature and expiry, access is granted. Audience checking rejects the token because its `aud` names the reporting API.

### 3.2 Cross-issuer token acceptance

A client talks to two authorization servers. An attacker obtains a valid token from the attacker's own authorization server and presents it to the client's resource server. If the resource server accepts any token signed by a key it trusts, or accepts any issuer, the attacker gains access. Exact issuer checking rejects the token.

### 3.3 Mix-up attacks

In a mix-up attack, an attacker manipulates a client that talks to several authorization servers so that the client sends its code and PKCE verifier to the wrong server. RFC 9207 introduced an `iss` parameter in the authorization response to let the client confirm which server replied. That control protects the authorization response. Audience and issuer checks on the token protect the resource server. Both are needed. See [[27-Mix-Up-Attacks]].

### 3.4 Confused deputy

A service accepts a token intended for another service and performs actions on the caller's behalf. Audience checks prevent the service from acting on a token that was not addressed to it. This is a form of the confused deputy problem described in `11-Identity-and-Access-Management/Authorization/`.

```mermaid
flowchart TD
    A["Client requests token with resource indicator"] --> B["AS issues token with iss and aud"]
    B --> C["Client sends token to API"]
    C --> D{"Signature or introspection valid"}
    D -->|"No"| E["Reject token"]
    D -->|"Yes"| F{"iss equals configured issuer"}
    F -->|"No"| E
    F -->|"Yes"| G{"aud contains this API"}
    G -->|"No"| E
    G -->|"Yes"| H{"exp and nbf acceptable"}
    H -->|"No"| E
    H -->|"Yes"| I["Authorize request"]
```

The diagram is a decision chain. Every check must pass. A failure at any step ends in rejection. Explain the ordering to learners: signature verification comes first because no claim can be trusted before integrity is established. Issuer and audience checks come next because they decide relevance. Time checks come last because they decide freshness.

## 4. How audience is assigned

### 4.1 With resource indicators

RFC 8707 defines the `resource` parameter. A client that needs a token for `https://api.example.test/reports` sends `resource=https%3A%2F%2Fapi.example.test%2Freports` in the authorization request and again in the token request. The authorization server records the value and places it in the token's `aud`. The resource server compares its own configured identifier with `aud`.

This matters because a client may hold tokens for several APIs at once. Without resource indicators, the authorization server has no standard way to know which API the client intends to call, and it may issue a token with a generic audience that every API accepts. That recreates the cross-API replay problem.

### 4.2 With per-client or per-API registration

Some authorization servers assign audiences from client registration. A client registered for one API always receives tokens for that API. This works when the relationship is one-to-one. It fails when a client calls several APIs, because the server cannot distinguish the intended target per request.

### 4.3 With token exchange

RFC 8693 token exchange lets a service trade one token for another with a different audience. This is useful in a microservice chain where a frontend token for the gateway is exchanged for a narrower token for an internal service. The exchanged token carries a new `aud` and may carry an `act` claim describing the actor that performed the exchange. See [[37-Token-Exchange]].

### 4.4 With opaque tokens

For opaque tokens, the authorization server stores the audience in its token record. Introspection returns it as `aud`. The resource server performs the same comparison after receiving a trusted introspection response. The logic is identical; only the source of the claims differs.

## 5. Validation in practice

### 5.1 PyJWT validation for a JWT access token

This example uses the maintained PyJWT library. It verifies the signature with a key fetched from the authorization server's JWKS endpoint, then checks issuer, audience, and time claims. Do not implement signature verification by hand.

```python
import os
import time
from functools import lru_cache
import jwt
from jwt import PyJWKClient

ISSUER = os.environ["OAUTH_ISSUER"]
API_AUDIENCE = os.environ["OAUTH_API_AUDIENCE"]
JWKS_URL = os.environ["OAUTH_JWKS_URL"]
jwks_client = PyJWKClient(JWKS_URL)


def validate_access_token(authorization_header: str | None) -> dict:
    if not authorization_header or not authorization_header.startswith("Bearer "):
        raise ValueError("Missing bearer token")
    token = authorization_header.removeprefix("Bearer ").strip()
    signing_key = jwks_client.get_signing_key_from_jwt(token).key
    claims = jwt.decode(
        token,
        signing_key,
        algorithms=["RS256", "ES256"],
        audience=API_AUDIENCE,
        issuer=ISSUER,
        options={"require": ["exp", "iat", "iss", "aud"]},
        leeway=30,
    )
    return claims
```

Explanation of the important lines:

- `PyJWKClient` fetches and caches signing keys from the JWKS endpoint. Key rotation then works without a code change.
- `algorithms` is an explicit allow list. Never derive the algorithm from the token header; algorithm confusion is a known attack.
- `audience=API_AUDIENCE` makes PyJWT reject a token whose `aud` does not contain this API's identifier.
- `issuer=ISSUER` makes PyJWT reject a token from another authorization server.
- `require` forces the presence of critical claims. A token without `exp` is rejected.
- `leeway=30` allows a small clock skew between machines. Keep it small; a large leeway extends the useful life of an expired token.

Prerequisites: Python 3.10+, PyJWT 2.8 or newer with cryptography. Install with `pip install PyJWT cryptography`. The JWKS URL and issuer come from environment variables populated from the server's metadata document. This code is `NOT_TESTED` in this environment.

Expected output: a dictionary of verified claims. On failure, PyJWT raises a specific exception such as `InvalidAudienceError`, `InvalidIssuerError`, or `ExpiredSignatureError`. Catch these and return a generic 401 response; do not include the exception text in the response.

### 5.2 Django REST Framework permission class

```python
import os
import jwt
from jwt import PyJWKClient
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed

jwks = PyJWKClient(os.environ["OAUTH_JWKS_URL"])


class OAuthTokenAuthentication(BaseAuthentication):
    keyword = b"Bearer"

    def authenticate(self, request):
        header = request.META.get("HTTP_AUTHORIZATION", "").split()
        if not header or header[0].encode().lower() != self.keyword:
            return None
        if len(header) != 2:
            raise AuthenticationFailed("Malformed authorization header")
        try:
            key = jwks.get_signing_key_from_jwt(header[1]).key
            claims = jwt.decode(
                header[1],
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

Explanation: returning `None` means this authentication class does not handle the request, which lets other classes such as session authentication run. A malformed bearer header raises an error instead. The verified claims become `request.user`, so downstream permission classes can inspect scopes or roles. Keep the error message generic to avoid giving an attacker a validation oracle.

### 5.3 Express with jose

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const JWKS = createRemoteJWKSet(new URL(process.env.OAUTH_JWKS_URL));

async function verifyToken(req, res, next) {
  const header = req.headers.authorization || "";
  const match = header.match(/^Bearer\s+(\S+)$/i);
  if (!match) return res.status(401).json({ error: "invalid_token" });
  try {
    const { payload } = await jwtVerify(match[1], JWKS, {
      issuer: process.env.OAUTH_ISSUER,
      audience: process.env.OAUTH_API_AUDIENCE,
      algorithms: ["RS256", "ES256"],
    });
    req.auth = payload;
    return next();
  } catch {
    return res.status(401).json({ error: "invalid_token" });
  }
}
```

Explanation: `createRemoteJWKSet` caches keys and handles rotation. `jwtVerify` checks signature, issuer, audience, and time claims when the options are supplied. Dependencies: Node 20+, `jose`. Install with `npm install jose`. This is `NOT_TESTED` here.

## 6. Security analysis

| Threat | Without the control | With the control |
|---|---|---|
| Token stolen and used at another API | Accepted if signature valid | Rejected by audience mismatch |
| Token from attacker's issuer | Accepted if key trusted | Rejected by exact issuer match |
| Token signed with unexpected algorithm | Possible confusion attack | Explicit algorithm allow list |
| Expired token | Accepted forever | Rejected by `exp` check |
| Token from future time window | Accepted | Rejected by `nbf` and small leeway |
| Missing claims | Accepted with defaults | Rejected by required-claim list |
| Stale signing key after rotation | Verification fails | JWKS client refreshes keys |

Residual risks remain. A valid token with the correct issuer and audience can still be replayed at the intended API by an attacker who steals it. Sender-constrained tokens address that risk. Scope checks address the risk that a token with the right audience carries too little privilege. Audience and issuer checks do not replace either control.

## 7. Advanced considerations

### 7.1 Exact issuer matching and normalisation

The issuer string must match exactly, including scheme, host, port, and any path. Do not compare after lowercasing or removing a trailing slash unless the specification for your ecosystem explicitly requires it. RFC 8414 metadata gives the authoritative issuer value; configure the resource server from that metadata rather than typing a URL by hand.

A subtle failure occurs when a deployment changes from `https://as.example.test` to `https://as.example.test/tenant-a` without updating resource servers. Every token then fails issuer validation. This is a deployment issue, not a cryptographic one, and it is another reason to load configuration from metadata.

### 7.2 Multiple audiences

A JWT may carry an array of audiences. A resource server must accept the token only if its own identifier is present. Do not require the array to have exactly one element, because some ecosystem tokens legitimately list several. However, treat a token with many audiences as a reason to review the client's scope and the authorization server's policy, because a broad audience increases replay potential.

### 7.3 Audience versus scope

Audience answers which API may accept the token. Scope answers what the token may do at that API. Both are required. A token for the reporting API with scope `read:reports` must not be able to delete records even if the audience is correct. See [[41-Scope-Checking]] and [[12-Scope-Enforcement]].

### 7.4 Multi-tenant resource servers

A shared service that serves several tenants may accept tokens from several issuers. Keep an explicit mapping from issuer to permitted audiences, and load it from trusted configuration. On each request, find the issuer in the mapping, then check the audience against that issuer's entry. Never accept an issuer simply because its signing key appears in a JWKS cache.

### 7.5 Opaque token validation

When introspection is used, the resource server sends the token to the authorization server over a mutually authenticated TLS connection or with its own client credential. It then checks `active`, `iss`, `aud`, `exp`, and `scope` in the response. Caching the response for a short time reduces load, but the cache lifetime must be shorter than the token's remaining validity. see [[33-Token-Introspection]].

## 8. Common mistakes and misconceptions

- Checking only the signature and expiry, and assuming that is enough.
- Decoding the JWT payload and trusting `aud` without verifying the signature.
- Accepting any issuer whose key is in the JWKS cache.
- Using a wildcard audience such as `*` or `any`.
- Confusing `aud` with `scope` or with `sub`.
- Setting a leeway of several minutes to avoid support tickets.
- Hardcoding the issuer in each microservice instead of loading metadata.
- Forgetting to check audience when moving from JWT tokens to opaque tokens.

## 9. Summary

Issuer and audience turn a bearer token into an addressed credential. Request a specific audience with the resource indicator, issue tokens with correct `iss` and `aud` claims, and validate both at the resource server with an explicit algorithm allow list and short leeway. Apply the same checks to opaque tokens through introspection. Combine these controls with scope enforcement and sender-constrained tokens for a complete design.

## 10. Standards evolution and current guidance

JWT claims for issuer and audience came from RFC 7519 in 2015. OAuth 2.0 itself did not define a standard audience parameter, so early implementations used whatever the authorization server chose. That led to incompatible behaviour: some servers issued tokens with a generic audience, others used the client identifier, and others omitted the claim. Resource servers could not reliably tell whether a token was meant for them.

RFC 8707 filled the gap by defining the `resource` parameter. A client names the target resource in the authorization and token requests; the server echoes that value into the token audience. RFC 8414 gave clients a standard place to discover the issuer and endpoints. RFC 9207 added issuer identification to authorization responses. RFC 9700 (BCP 240, January 2025) tied these pieces together as current best practice. RFC 8725 collected JWT-specific advice, including explicit algorithm selection and protection against algorithm confusion.

For a learner, the sequence shows a recurring pattern in security standards. The base protocol defines a workable mechanism. Deployment experience reveals ambiguity. A later specification narrows the ambiguity. A best current practice document then states the required deployment choices. When reading older material, check whether it predates the narrowing.

> [!important]+ Current practice
>
> Treat exact issuer matching, explicit audience assignment, and strict JWT validation as current practice under RFC 9700. A system that accepts a token without these checks is behind current guidance even if it passed a review years ago.

## 11. Worked example of cross-API replay

The following lab uses synthetic APIs and a local authorization server. It demonstrates the failure that audience checks prevent.

Setup: an authorization server issues JWT access tokens for two APIs, `reports-api` and `admin-api`. A developer mistakenly configures both APIs with the same issuer and no audience check. Each API verifies signatures against the same JWKS endpoint.

Step 1: a client obtains a token with `aud` set to `reports-api` and scope `read:reports`. The token is legitimately delivered to the reporting frontend.

Step 2: an attacker obtains that token through a browser extension, a leaked log, or a proxy in a lab simulation. The token is not expired.

Step 3: the attacker sends the token to `admin-api` in an Authorization header. Because the signature is valid and the issuer is correct, `admin-api` accepts it. If the admin API's authorization layer only checks for an authenticated principal, the attacker gains whatever the principal may do there.

Step 4: the developer adds audience validation to both APIs. The same request now fails because `aud` contains `reports-api`, not `admin-api`. No new cryptographic operation is required; the fix is a comparison against local configuration.

Detection in a lab: correlate token identifiers in API logs. If the same token identifier appears at two different APIs in a short interval, that is a replay indicator. JWTs may carry a `jti` claim; opaque tokens can be tracked by a server-side identifier. Alerting on cross-API reuse is a useful defence in depth even after audience checks are in place.

## 12. Validation checklist for code review

Use this list when reviewing a resource server or a token validation library configuration.

1. Is the issuer loaded from trusted metadata rather than typed into many files?
2. Is the expected audience configured explicitly for this API?
3. Is the algorithm restricted to an allow list, never taken from the token header?
4. Are `exp`, `iat`, `iss`, and `aud` required claims?
5. Is the clock leeway thirty seconds or less?
6. Are signing keys fetched from a cached JWKS client that supports rotation?
7. Are validation failures returned as generic 401 responses?
8. Are raw tokens excluded from logs, traces, and error messages?
9. Does the client send the `resource` parameter for each target API?
10. Does the authorization server place the resource value into `aud`?
11. For opaque tokens, is the introspection response checked for `active`, `iss`, `aud`, and `exp`?
12. Are scope or role checks applied after token validation, not instead of it?

Items 2, 3, and 4 are critical. A failure in any of them invalidates the rest of the design.

## 13. Testing issuer and audience handling

Run these checks in an isolated lab with synthetic tokens. Never use production tokens in a test harness.

- Obtain a token for API A and present it to API B. Expect rejection with an audience error logged server-side.
- Change the issuer string in a lab token and re-sign it with a lab key. Expect rejection against the configured issuer.
- Present a token with no `aud` claim. Expect rejection because the claim is required.
- Present a token with `aud` as an array that includes another API but not this one. Expect rejection.
- Present a token with `aud` as an array that includes this API. Expect acceptance, if other checks pass.
- Present an expired token. Expect rejection with a small leeway.
- Present a token signed with a different algorithm than the allow list. Expect rejection.
- Rotate the signing key at the authorization server and confirm that the JWKS client picks up the new key without a restart.

Record the HTTP status and error category only. Do not copy tokens into the report. These are `NOT_TESTED` procedures here; run them in [[Token-Validation-Lab]].

## 14. Operational considerations

Issuer and audience configuration changes are a common source of outages. Treat them as deployments. Store the issuer and audience in version-controlled configuration with review, and validate at application startup that they are present and well formed. If the authorization server metadata changes the issuer, roll the resource servers before the server switches.

Log validation failures with a category such as `invalid_issuer`, `invalid_audience`, `expired`, or `bad_signature`. Do not log the token value. A sudden rise in one category is diagnostic: a spike in `invalid_audience` often means a client started sending tokens to the wrong API, while a spike in `bad_signature` may mean a key rotation went wrong.

Incident response benefits from token identifiers. If a `jti` claim is present, store its hash with a timestamp and client identifier. When a token is reported stolen, revocation is straightforward for opaque tokens; JWTs usually require short lifetimes or a revocation list because they are self-contained. See [[25-Token-Revocation]].

## 15. Relationship to the token lifecycle

Audience and issuer checks apply at several points in the token lifecycle. The authorization server sets them at issuance. The client may verify issuer identification in the authorization response. The resource server checks them on every API call. A token exchange issues a new token with a new audience, and the checks apply again.

```mermaid
flowchart TD
    A["Authorization request with resource parameter"] --> B["AS sets iss and aud at issuance"]
    B --> C["Client receives token"]
    C --> D["Resource server validates iss and aud"]
    D --> E["Token exchange for narrower audience"]
    E --> F["Second resource server validates new token"]
    F --> G["Refresh and revocation"]
```

The diagram shows that the checks repeat rather than happen once. A token that was valid at one API is not automatically valid at another, and an exchanged token must be validated afresh. Related lifecycle controls are in [[11-Token-Lifecycle]] and [[30-RFC-9700-OAuth-Security-BCP]].

## References

- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 8707 — Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707) — IETF. Accessed 2026-11-27.
- [RFC 8414 — OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 8725 — JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-27.
- [PyJWT Documentation](https://pyjwt.readthedocs.io/) — PyJWT maintainers. Accessed 2026-11-27.
