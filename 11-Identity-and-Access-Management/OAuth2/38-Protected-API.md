---
title: Protected API
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - protected-api
  - resource-server
  - drf
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Protected API

> [!info]+ Key idea
>
> A protected API is a resource server that accepts an OAuth access token only after validating it. Validation covers signature or introspection, issuer, audience, expiry, and scope. The API then applies its own authorization rules on top of the validated token.

## 1. Introduction

OAuth 2.0 separates the authorization server that issues tokens from the resource server that serves data. The resource server must not trust a token merely because it looks well formed. It must validate the token on every request and then decide whether the validated principal may perform the requested action.

This note shows how to build protected APIs with Django REST Framework and Express. It assumes the reader has chosen a token format; see [[31-Opaque-and-Bearer-Tokens]] and [[32-JWT-Access-Tokens]].

## 2. Request flow

1. The client sends an Authorization header with a bearer token.
2. The API extracts the token and validates it locally or through introspection.
3. The API checks issuer, audience, expiry, and scope.
4. The API resolves the principal from the token's subject or a user record.
5. The API applies object-level authorization before returning data.

```mermaid
flowchart TD
    A["Request with bearer token"] --> B["Extract token from header"]
    B --> C["Validate signature or introspect"]
    C --> D["Check issuer audience expiry"]
    D --> E["Check scope"]
    E --> F["Apply object level authorization"]
    F --> G["Return response"]
```

The diagram includes object-level authorization as the final step. Token validation proves the caller holds a valid credential; it does not prove the caller may read a specific record. See `11-Identity-and-Access-Management/Authorization/`.

## 3. Django REST Framework

```python
import os
import jwt
from jwt import PyJWKClient
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed, PermissionDenied
from rest_framework.permissions import BasePermission
from rest_framework.views import APIView
from rest_framework.response import Response

jwks = PyJWKClient(os.environ["OAUTH_JWKS_URL"])


class TokenAuth(BaseAuthentication):
    def authenticate(self, request):
        parts = request.META.get("HTTP_AUTHORIZATION", "").split()
        if not parts or parts[0].lower() != "bearer":
            return None
        try:
            claims = jwt.decode(
                parts[1],
                jwks.get_signing_key_from_jwt(parts[1]).key,
                algorithms=["RS256"],
                audience=os.environ["OAUTH_API_AUDIENCE"],
                issuer=os.environ["OAUTH_ISSUER"],
                options={"require": ["exp", "iss", "aud", "sub"]},
                leeway=30,
            )
        except jwt.PyJWTError as exc:
            raise AuthenticationFailed("Invalid token") from exc
        return (claims, None)


class HasScope(BasePermission):
    def __init__(self, required):
        self.required = required

    def has_permission(self, request, view):
        scopes = request.user.get("scope", "").split()
        if self.required not in scopes:
            raise PermissionDenied("Insufficient scope")
        return True


class ProfileView(APIView):
    authentication_classes = [TokenAuth]

    def get(self, request, owner):
        if "read:profile" not in request.user.get("scope", "").split():
            raise PermissionDenied("Insufficient scope")
        if request.user.get("sub") != owner:
            return Response({"detail": "forbidden"}, status=403)
        return Response({"subject": request.user["sub"], "owner": owner})
```

Explanation: `TokenAuth` validates the token and returns claims as the principal. The view checks scope and then ownership. Dependencies: Django REST Framework and PyJWT. Install with `pip install djangorestframework PyJWT cryptography`. This is `NOT_TESTED` here.

## 4. Express

```javascript
import express from "express";
import { createRemoteJWKSet, jwtVerify } from "jose";

const app = express();
const jwks = createRemoteJWKSet(new URL(process.env.OAUTH_JWKS_URL));

async function auth(req, res, next) {
  const match = (req.headers.authorization || "").match(/^Bearer\s+(\S+)$/i);
  if (!match) return res.status(401).end();
  try {
    const { payload } = await jwtVerify(match[1], jwks, {
      issuer: process.env.OAUTH_ISSUER,
      audience: process.env.OAUTH_API_AUDIENCE,
      algorithms: ["RS256"],
    });
    req.auth = payload;
    next();
  } catch {
    res.status(401).end();
  }
}

app.get("/api/profile", auth, (req, res) => {
  if (!(req.auth.scope || "").split(" ").includes("read:profile")) {
    return res.status(403).json({ error: "insufficient_scope" });
  }
  res.json({ subject: req.auth.sub });
});
```

Explanation: `jwtVerify` performs signature and claim validation. The route then checks scope. Dependencies: Express and jose. Install with `npm install express jose`. This is `NOT_TESTED` here.

## 5. Security analysis

| Threat | Control |
|---|---|
| Invalid token accepted | Signature or introspection validation |
| Token for another API | Audience check |
| Expired token | Expiry check |
| Token with insufficient privilege | Scope check |
| Object-level access bypass | Resource ownership check |
| Token leakage in logs | Redact Authorization headers |

## 6. Background and principles

A resource server is the OAuth role that hosts protected data. RFC 6749 describes it briefly; implementation guidance comes from bearer token usage (RFC 6750), JWT (RFC 7519), introspection (RFC 7662), and RFC 9700. The design principle is simple: never trust a token that has not been validated for this API.

Validation and authorization are separate stages. Validation establishes that the token is authentic, addressed to this API, and still fresh. Authorization establishes that the validated principal may perform the requested action on the requested object.

> [!important]+ Layered checks
>
> Token validation answers: is this credential valid for this API? Scope answers: what may this credential do? Object-level authorization answers: may this principal touch this record? All three questions need an answer.

## 7. Validation checklist

1. Does every protected endpoint require token authentication?
2. Are signature or introspection checks applied to every request?
3. Are issuer and audience checked?
4. Are expiry and required claims checked?
5. Is scope checked at each endpoint?
6. Is object-level authorization applied after scope?
7. Are error responses generic?
8. Are tokens excluded from logs and traces?
9. Is the resource server credential separate from client credentials?
10. Are sender-constraint checks enabled where required?

A "no" on items 2, 3, or 6 should block deployment.

## 8. Common mistakes and misconceptions

- Treating token validation as authorization.
- Skipping object-level checks after scope passes.
- Logging the Authorization header.
- Returning detailed validation errors to the client.
- Using the client secret as an API credential.
- Ignoring audience on opaque tokens.

## 9. Summary

A protected API validates every token and then applies its own authorization rules. Check signature or introspection, issuer, audience, expiry, and scope before resolving the principal. Keep error responses generic and never log token values.

## 7. Error handling in a protected API

A protected API returns 401 when a token is missing or invalid, and 403 when a token is valid but lacks permission. A 401 response should include a `WWW-Authenticate` header with an error code such as `invalid_token`. Keep the message generic so an attacker cannot distinguish a bad signature from a wrong audience.

Detailed reasons belong in server logs with a token digest. Log an error category, a timestamp, the client identifier if available, and the requested path. Do not log the token value or the Authorization header. Many API gateways log headers by default; disable that for Authorization.

A valid token that requests a record owned by another user should return 403 or 404. Returning 404 avoids revealing whether the record exists. Choose one policy and apply it consistently to all object endpoints.

## 8. Resolving the principal

A token's `sub` claim identifies the principal. Some APIs use it directly. Others map it to a local user record with roles and attributes. The mapping must be deterministic and must fail closed when the user record is missing or disabled.

Do not trust a client-supplied user identifier in a request body or query parameter. The principal comes only from the validated token. An attacker who can change a user identifier parameter would otherwise act as another user. This is the confused deputy problem described in `11-Identity-and-Access-Management/Authorization/`.

For machine clients, the principal may be the client identifier. Apply the same rules: derive it from the validated token, not from the request.

## 9. Opaque token variant

An API that accepts opaque tokens uses an authentication class that calls introspection. It authenticates with its own credential, checks `active`, then applies issuer and audience checks to the response. The scope and ownership checks remain unchanged.

The introspection result may be cached briefly. The cache must be shared across API instances and bounded by the token's remaining lifetime. A revoked token then becomes invalid at the next uncached check. See [[33-Token-Introspection]].

## 10. Sender-constrained token checks

A high-value API may require a DPoP proof or a client certificate in addition to the token. The proof check must happen after token validation and before scope checks. A token without a required proof is rejected.

The binding data lives in the token's confirmation information. A JWT carries `cnf` with a key or certificate thumbprint. An opaque token stores it in the server record. The API compares it with the proof or certificate presented on the request. See [[29-Sender-Constrained-Tokens-DPoP-mTLS]].

## 11. Worked example of broken object-level authorization

The following lab uses synthetic users and a local API.

Setup: an endpoint `/api/profile/{owner}` validates the token and checks the scope `read:profile`, but does not compare the owner with the token subject.

Step 1: `lab-user` obtains a valid token with `read:profile`.

Step 2: the attacker changes the URL to request `other-user`. Scope passes, so the API returns another user's profile. This is an insecure direct object reference.

Step 3: the developer adds a comparison between `request.user["sub"]` and the owner parameter. The same request now returns 403.

Step 4: an administrator role path is added explicitly and narrowly, so that an authorised administrator may access other records through a separate, audited route.

Record status codes only. See `11-Identity-and-Access-Management/Authorization/` for object-level authorization models.

## 12. Background and principles

A resource server is the OAuth role that hosts protected data. RFC 6749 describes it briefly; implementation guidance comes from bearer token usage (RFC 6750), JWT (RFC 7519), introspection (RFC 7662), and RFC 9700. The design principle is simple: never trust a token that has not been validated for this API.

Validation and authorization are separate stages. Validation establishes that the token is authentic, addressed to this API, and still fresh. Authorization establishes that the validated principal may perform the requested action on the requested object. Combining the two in one step is a common source of vulnerabilities.

> [!important]+ Layered checks
>
> Token validation answers: is this credential valid for this API? Scope answers: what may this credential do? Object-level authorization answers: may this principal touch this record? All three questions need an answer.

## 13. Validation checklist

1. Does every protected endpoint require token authentication?
2. Are signature or introspection checks applied to every request?
3. Are issuer and audience checked?
4. Are expiry and required claims checked?
5. Is scope checked at each endpoint?
6. Is object-level authorization applied after scope?
7. Are error responses generic?
8. Are tokens excluded from logs and traces?
9. Is the resource server credential separate from client credentials?
10. Are sender-constraint checks enabled where required?

A "no" on items 2, 3, or 6 should block deployment.

## 14. Common mistakes and misconceptions

- Treating token validation as authorization.
- Skipping object-level checks after scope passes.
- Logging the Authorization header.
- Returning detailed validation errors to the client.
- Using the client secret as an API credential.
- Ignoring audience on opaque tokens.
- Deriving the user identity from a request parameter.

## 15. Summary

A protected API validates every token and then applies its own authorization rules. Check signature or introspection, issuer, audience, expiry, and scope before resolving the principal. Keep error responses generic and never log token values.

## 12. Express middleware in detail

The Express authentication middleware extracts the token, calls `jwtVerify` with issuer, audience, and algorithm options, and stores the validated payload on the request. A route-level function then checks scope.

```javascript
import { createRemoteJWKSet, jwtVerify } from "jose";

const jwks = createRemoteJWKSet(new URL(process.env.OAUTH_JWKS_URL));

async function auth(req, res, next) {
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

Explanation: the algorithm list prevents confusion attacks. The remote JWKS set handles key rotation. Dependencies: Node 20+, jose. This is `NOT_TESTED` here.

## 13. Verification checklist for a reviewer

1. Confirm that every protected route uses the authentication middleware.
2. Confirm that issuer and audience are loaded from configuration, not from the request.
3. Confirm that a token for another audience is rejected.
4. Confirm that scope is checked after validation.
5. Confirm that object-level checks run on every object route.
6. Confirm that error responses are generic.
7. Confirm that Authorization headers are redacted in logs.

These are `NOT_TESTED` procedures here; see [[Protected-API-Lab]].

## 14. Summary

A protected API validates every token and then applies its own authorization rules. Check signature or introspection, issuer, audience, expiry, and scope before resolving the principal. Keep error responses generic and never log token values.

## 12. Verification matrix

| Check | Expected result | Failure meaning |
|---|---|---|
| No token | 401 | Authentication applied |
| Valid token with scope | 200 | Baseline works |
| Token for another audience | 401 | Audience check missing |
| Expired token | 401 | Time check missing |
| Valid token without scope | 403 | Scope check missing |
| Other user's object | 403 or 404 | Ownership check missing |
| Token value in logs | Absent | Redaction missing |

Record status codes only. These are `NOT_TESTED` procedures here; see [[Protected-API-Lab]].

## 13. Case study: the ignored audience

Two APIs share an issuer. An attacker presents a token issued for the reporting API to the admin API. The admin API validates the signature and expiry but not the audience, and grants access. The fix is an audience check in the authentication class, configured from trusted metadata. This is one of the most common audit findings.

## 14. Case study: identity from a request parameter

An endpoint reads a user identifier from a query parameter and uses it as the principal, while only checking that the token is valid. An attacker changes the parameter to another user and reads their data. The fix is to derive the principal from the validated token's `sub` claim and ignore any client-supplied identity.

## 15. Case study: the logging leak

An error tracker captures request headers when an exception occurs. A token appears in the tracker and is visible to support staff. The fix is to redact the Authorization header at the logging layer before the event is emitted. Add a regression test that submits a synthetic token and checks that its digest, but not its value, appears in logs.

## 16. Operational playbook

Add a route-to-scope mapping in one place so a new endpoint must be registered. Deny by default for routes with no mapping. Apply object-level checks through a shared helper rather than ad hoc code in each handler.

Monitor 401 and 403 rates by client and route. A rise in 403 for one scope may indicate a client requesting access it no longer has. A rise in 401 may indicate clock drift or a client that stopped refreshing. Log a token digest, not the token value.

## 17. Summary

A protected API validates every token and then applies its own authorization rules. Check signature or introspection, issuer, audience, expiry, and scope before resolving the principal. Keep error responses generic and never log token values.

## 17. Threat model of a resource server

Spoofing: a forged token is rejected by signature or introspection validation. Tampering: a modified payload fails signature verification. Repudiation: log request identifiers and token digests. Information disclosure: an Authorization header must not be logged; a JWT payload may contain readable claims. Denial of service: validation must be cheap and introspection caches bounded. Elevation of privilege: scope and object-level checks prevent a valid token from accessing the wrong record.

The resource server is the last enforcement point. A failure here cannot be repaired by the authorization server, because the request has already reached the data.

## 18. Testing procedure with synthetic tokens

1. Obtain a valid token for the API and confirm a 200 response.
2. Change one character in the token and confirm 401.
3. Present a token with a different audience and confirm 401.
4. Present an expired token and confirm 401.
5. Present a valid token without the required scope and confirm 403.
6. Request a record owned by another synthetic user and confirm 403.
7. Inspect logs and confirm the token value is absent.

Record status codes only. These are `NOT_TESTED` procedures here; run them in [[Protected-API-Lab]].

## 18. Practice questions with answers

Question one: why does token validation come before scope checking? Answer: scope claims are only trustworthy after integrity and relevance are established. A token for another API may carry a similar scope name; audience validation rejects it first.

Question two: is scope checking the same as authorization? Answer: no. Scope answers what the token may do. Object-level authorization answers whether this principal may access this record. Both are required on every object endpoint.

Question three: where does the principal come from? Answer: the validated token's subject claim, or a local record mapped from it. Never from a request parameter supplied by the client.

Question four: why should error responses be generic? Answer: distinct errors for bad signature, wrong audience, and expired tokens give an attacker a validation oracle. Log detailed categories server-side with a token digest and return one generic 401.

## 19. Summary

A protected API validates every token and then applies its own authorization rules. Check signature or introspection, issuer, audience, expiry, and scope before resolving the principal. Keep error responses generic and never log token values.

## 20. Final review checklist

1. Apply token authentication to every protected route.
2. Check signature or introspection on every request.
3. Check issuer against trusted metadata exactly.
4. Require this API's identifier in the audience.
5. Require expiry and other critical claims with small leeway.
6. Check scope after validation and audience.
7. Apply object-level ownership on every object endpoint.
8. Derive the principal from validated claims, never from request parameters.
9. Return generic 401 and 403 responses.
10. Redact Authorization headers in all logging and tracing layers.
11. Use a separate resource server credential for introspection.
12. Enable sender-constraint checks for high-value APIs.

A failure on items 2, 4, or 7 should block deployment.

## 21. Summary

A protected API validates every token and then applies its own authorization rules. Check signature or introspection, issuer, audience, expiry, and scope before resolving the principal. Keep error responses generic and never log token values.

## 22. Additional case study: multi-tenant ownership

A SaaS API serves several tenants. A token carries a tenant identifier claim in addition to `sub` and `aud`. The API validates the token, checks the audience, checks the scope, and then confirms that the requested record belongs to the token's tenant. A user from tenant A cannot read tenant B's record even if they know its identifier.

The tenant identifier must come from the validated token, never from a request header. A header can be added by a client; a signed claim cannot. The ownership helper takes the validated claims and the record and returns a boolean; every object endpoint calls it. A test suite enumerates all object endpoints and asserts that each calls the helper. This is stronger than a code review checklist because it runs on every change.

## 23. Summary

A protected API validates every token and then applies its own authorization rules. Check signature or introspection, issuer, audience, expiry, and scope before resolving the principal. Keep error responses generic and never log token values.

## 24. Closing note on test coverage

Authorization defects are silent: a request succeeds when it should fail. For that reason, the test suite must include denial cases for every protection described here. A suite that only tests the happy path will pass even when every check has been removed. Add a test that strips each check in turn and confirms a regression failure. Keep the suite in CI so a future refactor cannot weaken the API without a visible signal. See [[Protected-API-Lab]] for a lab exercise that follows this pattern.

## 25. Final note

The resource server is the last place where an access decision can be enforced. Once data is returned, no downstream control can undo the disclosure. Treat validation and authorization as mandatory on every request, including cached and retried ones, and keep the tests that prove they are present.

## 26. Final note on depth

A protected API combines several small controls. Each is simple on its own, and the security comes from applying all of them on every request. Reviewers should look for the weakest link rather than the strongest one: an object endpoint without an ownership check defeats a perfect token validator. Keep the full chain in mind when adding a new route.

## 27. Final note on tests

Keep a regression test for each control described here. A test that fails when a check is removed is worth more than a policy document that describes the check. Store the tests beside the code so they run on every change and keep them in a protected branch so they cannot be disabled casually.

## References

- [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [Django REST Framework Documentation](https://www.django-rest-framework.org/) — DRF contributors. Accessed 2026-11-27.
- [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
