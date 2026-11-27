---
title: Protected API Lab
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - lab
  - protected-api
  - django
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Protected API Lab

> [!info]+ Key idea
>
> This lab builds a Django REST Framework API that accepts OAuth access tokens. It demonstrates validation of signature, issuer, audience, and expiry, followed by scope checks and object-level authorization.

## Lab Title

Building and Testing a Django REST Framework Protected API

## Objective

The reader will implement token authentication in Django REST Framework, add scope-based permissions, add an object-level ownership check, and test the API with valid tokens, tokens for the wrong audience, expired tokens, and tokens with insufficient scope.

## Difficulty

Intermediate. The reader needs basic Django and Python knowledge and familiarity with JWT claims from [[32-JWT-Access-Tokens]].

## Estimated Duration

90 to 120 minutes.

## Prerequisites

- Python 3.10 or newer.
- Django 5.x and Django REST Framework.
- PyJWT 2.8 or newer with cryptography.
- A local authorization server that issues JWT access tokens, or a synthetic token generator for the offline variant.
- The local authorization server from [[Local-Authorization-Server-Lab]].

## Environment

The API runs at `http://localhost:8000` on the local host. It trusts one issuer, `http://localhost:8080/realms/lab-realm`, and one audience, `https://api.lab.test`. All data is synthetic. No production user records are used.

```text
Client --> Django API (8000) --> Local authorization server (8080)
                 |
                 +--> JWKS endpoint for signing keys
```

Explanation: the API fetches signing keys from the authorization server and validates tokens locally. It does not need a database of tokens.

## Required Tools

- Python 3.10+, Django, Django REST Framework, PyJWT, cryptography.
- `curl` or Python requests for API calls.
- A browser or script to obtain a token from the authorization server.

Install with `pip install djangorestframework PyJWT cryptography requests`.

## Setup Instructions

1. Create a Django project and an app named `labapi`.
2. Add `rest_framework` and `labapi` to `INSTALLED_APPS`.
3. Set environment variables for `OAUTH_ISSUER`, `OAUTH_JWKS_URL`, and `OAUTH_API_AUDIENCE`. Never place secrets in settings files.
4. Configure the authorization server to issue JWT access tokens with the audience `https://api.lab.test` and a scope named `read:profile`.
5. Create a synthetic user `lab-user` and obtain an access token using the flow in [[PKCE-Flow-Lab]].
6. Start the Django development server on port 8000.

## Test Identities

| Identity | Purpose | Notes |
|---|---|---|
| `lab-user` | Token subject | Synthetic |
| `lab-web-client` | Client that obtains tokens | Uses PKCE |
| `api-service` | API configuration | Only reads metadata and JWKS |

## Step-by-Step Procedure

1. Call the API without an Authorization header and record the 401 response.
2. Call the API with a valid token and record the successful response.
3. Call the API with a token whose audience names another API. Expect 401.
4. Call the API with an expired token. Expect 401.
5. Call the API with a valid token that lacks `read:profile`. Expect 403.
6. Request a record owned by another synthetic user. Expect 403 from the object-level check.
7. Inspect the server log to confirm that no token value appears.

## Commands and Code

Purpose: implement token authentication, scope permission, and an ownership check.

```python
import os
import jwt
from jwt import PyJWKClient
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed
from rest_framework.permissions import BasePermission
from rest_framework.views import APIView
from rest_framework.response import Response

jwks = PyJWKClient(os.environ["OAUTH_JWKS_URL"])


class OAuthAuthentication(BaseAuthentication):
    def authenticate(self, request):
        parts = request.META.get("HTTP_AUTHORIZATION", "").split()
        if not parts or parts[0].lower() != "bearer":
            return None
        try:
            claims = jwt.decode(
                parts[1],
                jwks.get_signing_key_from_jwt(parts[1]).key,
                algorithms=["RS256"],
                issuer=os.environ["OAUTH_ISSUER"],
                audience=os.environ["OAUTH_API_AUDIENCE"],
                options={"require": ["exp", "iss", "aud", "sub"]},
                leeway=30,
            )
        except jwt.PyJWTError as exc:
            raise AuthenticationFailed("Invalid token") from exc
        return (claims, None)


class HasScope(BasePermission):
    def has_permission(self, request, view):
        required = getattr(view, "required_scope", None)
        if not required:
            return True
        granted = request.user.get("scope", "").split()
        return required in granted


class ProfileView(APIView):
    authentication_classes = [OAuthAuthentication]
    permission_classes = [HasScope]
    required_scope = "read:profile"

    def get(self, request, owner):
        if request.user.get("sub") != owner:
            return Response({"detail": "forbidden"}, status=403)
        return Response({"subject": request.user["sub"], "owner": owner})
```

Explanation: the authentication class validates the token and returns claims as the principal. `HasScope` checks the granted scope. The view adds an ownership check, required even when scope passes. Dependencies: Django REST Framework and PyJWT. This is `NOT_TESTED` here.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8000/api/profile/lab-user
curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer $ACCESS_TOKEN" \
  http://localhost:8000/api/profile/lab-user
```

Explanation: the first request expects 401. The second expects 200. The environment variable holds the token only in the shell session and is never written to a file.

## Expected Results

Missing token returns 401. Valid token with the correct scope and owner returns 200. Wrong audience returns 401. Expired token returns 401. Missing scope returns 403. Wrong owner returns 403. Logs contain no token values.

## Technical Explanation

Token validation and authorization are separate stages. Validation answers whether the token is authentic and addressed to this API. Scope answers whether the token carries the required permission. Ownership answers whether this principal may access this record. A failure at any stage blocks the request. RFC 9700 requires strict token validation as current practice. See [[39-Access-Token-Validation]], [[41-Scope-Checking]], and [[38-Protected-API]].

## Verification

1. Confirm that a token for another audience is rejected.
2. Confirm that an expired token is rejected with a small leeway.
3. Confirm that a token missing `sub` is rejected by the required-claim list.
4. Confirm that a valid token without the required scope receives 403.
5. Confirm that a valid token requesting another user's record receives 403.
6. Confirm that server logs show only a generic error category.

## Troubleshooting

- If every request returns 401, check the issuer and audience configuration and confirm the JWKS URL is reachable.
- If key lookup fails after rotation, confirm that the JWKS client refreshes on an unknown key identifier.
- If scope checks always fail, confirm whether the server emits a string or a list and adapt the helper.
- If the ownership check is bypassed, confirm that it runs on every object endpoint.

## Security Considerations

Use synthetic users and a local server. Do not log tokens. Do not hardcode the issuer or audience in source files. Keep the leeway small. Do not treat scope as a substitute for object-level authorization. Avoid returning detailed validation errors to clients.

## Cleanup

Stop the Django server and the authorization server. Delete synthetic users and tokens from the lab. Remove environment variables from the shell. Confirm that no token values were written to log files.

## Review Questions

1. Why is validation performed before scope checking?
2. What claim identifies the intended API?
3. Why is an object-level check needed after a scope check?
4. What does a small leeway protect against?
5. Why should logs not contain token values?

### Extension Activities

1. Introduce an opaque token variant and add introspection-based authentication alongside the JWT class.
2. Rotate the signing key at the authorization server and confirm that the API accepts tokens signed with the new key without a restart.
3. Add a deny list for a specific `jti` and confirm that the API rejects that token before scope checks.
4. Add a sender-constrained token check if the server supports DPoP and confirm that a token without a proof is rejected.

### Background Notes

A protected API is a resource server. It must validate every token before granting access. RFC 6750 defines bearer token presentation, RFC 7519 defines JWT claims, and RFC 9700 (BCP 240, January 2025) states current security requirements. Django REST Framework separates authentication and permission classes, which makes the layered design explicit.

> [!note]+ Illustrative output
>
> All responses described here are illustrative. No commands were executed in this environment, and code examples are `NOT_TESTED`. Confirm framework versions before repeating the lab.

### Additional Review Questions

6. Why does token validation come before scope checking?
7. What claim identifies the intended API?
8. Why is an object-level check still needed after scope passes?
9. What does the JWKS client provide during key rotation?
10. Why should error responses be generic?

### Case Study 1: Missing Object-Level Check

An endpoint validates the token and checks the `read:profile` scope but does not compare the owner parameter with the token subject. A user requests another synthetic user's record and receives it. After the ownership comparison is added, the same request returns 403. Record the status codes, not the token values.

### Case Study 2: Opaque Token Variant

Add a second authentication class that calls introspection. Obtain an opaque token from the lab authorization server, confirm that a valid request succeeds, then revoke the token and confirm that the next request fails. The scope and ownership checks are unchanged, which demonstrates that authorization logic is independent of token format.

### Case Study 3: Key Rotation

Publish a second signing key at the authorization server and switch signing to it without restarting the API. The remote JWKS client should fetch the new key when it sees an unknown key identifier. Confirm that tokens signed with the new key are accepted and that tokens signed with the old key remain valid until they expire.

### Operational Notes

Use synthetic users and a local server. Do not hardcode issuer or audience in source files. Keep leeway small. Redact Authorization headers in logs. Confirm framework versions before repeating the lab. All responses described here are illustrative and the code is `NOT_TESTED`.

### Detailed Verification Matrix

| Check | Expected result | Meaning on failure |
|---|---|---|
| No token | 401 | Authentication middleware missing |
| Valid token with scope | 200 | Baseline works |
| Token for another audience | 401 | Audience check missing |
| Expired token | 401 | Time check missing |
| Missing scope | 403 | Permission class missing |
| Other user's object | 403 or 404 | Ownership check missing |
| Token value in logs | Absent | Redaction missing |

Record status codes only. These procedures are `NOT_TESTED` here.

### Extended Case Study

A developer adds a new endpoint but forgets to add it to the route-to-scope mapping. The endpoint has no permission class and is reachable with any valid token. The fix is deny by default: a route with no mapping is rejected. Add a test that enumerates all routes and asserts each has a required scope or an explicit public marker.

### Additional Operational Notes

Use synthetic users and a local server. Do not hardcode issuer or audience in source files. Keep leeway small. Redact Authorization headers in logs. Confirm framework versions before repeating the lab. All responses described here are illustrative and the code is `NOT_TESTED`.

### Extended Practical Exercise

Add a second API audience to the authorization server and obtain a token for it. Confirm that the original API rejects the new token. Then add a scope check that requires a scope the token does not carry and confirm a 403 before the ownership check runs. This verifies the order of checks.

Add a third exercise with a token that carries a scope list instead of a space-separated string. Adapt the helper to accept both encodings and confirm that both work.

### Additional Review Material

A resource server performs validation and authorization. Validation establishes authenticity and audience. Authorization establishes scope and object access. RFC 9700 (BCP 240, January 2025) states current security requirements. RFC 7519 defines JWT claims. RFC 6750 defines bearer presentation. See [[38-Protected-API]] and [[41-Scope-Checking]].

### Additional Operational Notes

Use synthetic users and a local server. Do not hardcode issuer or audience in source files. Redact Authorization headers in logs. All responses described here are illustrative and the code is `NOT_TESTED`.

### Additional Technical Notes

The authenticated principal comes from validated claims, not from the request. A route that reads a user identifier from a query parameter is vulnerable even when token validation is correct. Add a test that submits a different identifier and confirms the response still uses the token subject.

The ownership check must run on every object endpoint. A single endpoint that omits it exposes the data. A central helper reduces the chance of omission. Add a test that enumerates all routes and asserts each has either a scope requirement with an ownership check or an explicit public marker.

Introspection-based authentication uses the same authorization logic as JWT authentication. Add the introspection class as a second authentication class and confirm the scope and ownership checks are unchanged.

### Additional Verification

Confirm that a token signed with an untrusted key is rejected. Confirm that a token missing the subject claim is rejected. Confirm that logs contain token digests but not token values. Record status codes only. These procedures are `NOT_TESTED` here.

### Practice Questions With Answers

1. Why validate before scope? Claims are not trustworthy until integrity and relevance are checked.
2. Which claim identifies the API? The audience claim.
3. Why check object ownership? Scope does not identify a specific record.
4. What does a small leeway allow? Ordinary clock skew without extending token life.
5. Why avoid token values in logs? A log is a credential store if it contains tokens.
6. What happens when a token for another API is presented? The audience check rejects it with 401.
7. What happens when scope is missing? The permission class returns 403.
8. Where does the principal come from? The validated token subject, not a request parameter.

### Final Verification Checklist

1. Token authentication applied to every route.
2. Signature, issuer, audience, and expiry checked on every request.
3. Scope checked after validation.
4. Object ownership checked on every object endpoint.
5. Principal derived from validated claims.
6. Generic 401 and 403 responses.
7. Authorization headers redacted in logs.
8. Opaque variant validated through authenticated introspection.
9. Key rotation handled by the JWKS client.
10. Synthetic identities only and clean shutdown.

### Additional Case Study: Principal From Request

An endpoint reads a user identifier from a query parameter and uses it to select a profile, while validating the token only for authenticity. A request with another synthetic identifier succeeds. The fix is to use the token subject as the principal. Add a regression test that changes the parameter and asserts the response still reflects the token subject.

### Additional Case Study: Untrusted Signing Key

A test harness signs a synthetic JWT with a locally generated key and presents it to the API. The API rejects it because the key is not in the trusted JWKS. Record the status code and error category. This confirms that signature verification uses a trusted key set rather than a key supplied by the caller.

### Closing Note

Record the status codes for every case in the verification table. A written result with a timestamp and a category is better evidence than a remembered observation. Do not include token values in the report.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-27.
- [RFC 6750 — Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF. Accessed 2026-11-27.
- [Django REST Framework Documentation](https://www.django-rest-framework.org/) — DRF contributors. Accessed 2026-11-27.
- [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
