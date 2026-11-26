---
title: REST API Authentication
aliases:
  - REST Authentication
  - API Authentication
tags:
  - web-security
  - api
  - authentication
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# REST API Authentication

> [!info]+ Key idea
>
> REST API authentication proves the identity of the caller on every request. Most APIs use bearer tokens such as JSON Web Tokens, API keys, or mutual TLS certificates. Authentication answers who the caller is. It does not answer what the caller may do. Every request must be authenticated before any data is read or changed, with only a small explicit public list.

## 1. Fundamentals: authenticating API calls

Authentication is the process of proving an identity. In a browser application, a user types a password and receives a session. In an API, the caller is often another program. That program cannot type a password into a form. It presents a credential with each request.

A REST API is usually stateless, as explained in [[Stateless-Communication]]. The server does not keep a session between calls. Each request must carry its own proof of identity. The most common proof is a bearer token (a token that grants access to whoever holds it) placed in the `Authorization` header.

Authentication and authorization are different steps. Authentication establishes who is calling. Authorization decides whether that caller may perform the requested action. A valid token proves identity only. It does not grant access to every object or function. The note [[REST-API-Authorization]] covers authorization.

> [!note]+ Terminology
>
> A credential is evidence of identity, such as a token or certificate. A bearer token grants access to whoever holds it. A JSON Web Token (JWT) is a signed token that carries claims. An API key is a long random value that identifies an application. Mutual Transport Layer Security (TLS) proves the identity of both sides with certificates. A claim is a statement in a token, such as a subject or role.

### 1.1 Common authentication mechanisms

| Mechanism | What it proves | Typical header | Strength | Weakness |
|---|---|---|---|---|
| Bearer JWT | A signed identity issued by an authority | `Authorization: Bearer <token>` | Self-contained, no server lookup | Revocation is hard |
| Opaque token | A random token validated by introspection | `Authorization: Bearer <token>` | Easy revocation | Needs a lookup service |
| API key | An application identity | `X-API-Key` or `Authorization` | Simple | Often long-lived and shared |
| Mutual TLS | Possession of a client certificate | TLS handshake | Strong, hardware-backed possible | Complex key management |
| HTTP Basic | Username and password on each call | `Authorization: Basic <base64>` | Simple | Weak, must use TLS only |

The note [[API-Keys]] examines API keys in detail. The note [[API-TLS]] explains transport protection and mutual TLS. The notes [[Bearer-Tokens]] and [[JWT-Verification]] in the authentication chapter explain token mechanics.

### 1.2 Why API authentication fails

APIs are attractive targets because they are called by programs, not people. A developer may harden a login form but leave an API endpoint unauthenticated. An attacker scans for endpoints that return data without a token. The OWASP API Security Top 10 2023 places Broken Authentication at API2, covered in [[API2-2023-Broken-Authentication]].

Common causes include missing authentication on some endpoints, tokens that never expire, weak signing keys, and trust in client-supplied identity headers. Each cause has a direct control.

## 2. Architecture and technical internals

### 2.1 The authentication flow

```mermaid
sequenceDiagram
  participant C as Client
  participant A as Authorization Server
  participant S as API Server
  participant D as Database
  C->>A: Present credentials once
  A->>C: Issue signed access token
  C->>S: Request with Authorization bearer token
  S->>S: Verify signature, issuer, audience, expiry
  S->>S: Build trusted identity from claims
  S->>D: Query with verified identity
  D->>S: Return allowed rows
  S->>C: Response
```

The figure shows that the client obtains a token from an authorization server and presents it to the API. The API verifies the token locally. No session lookup is needed. The database query uses the identity derived from verified claims, not from the request body. The note [[OAuth-2.0-Architecture]] explains how tokens are issued.

### 2.2 Verification steps in detail

A secure verifier performs these steps on every request.

1. Read the `Authorization` header and confirm the `Bearer` scheme.
2. Split the token into header, payload, and signature.
3. Reject tokens with unsupported algorithms by using an allowlist.
4. Verify the signature with the issuer's public key.
5. Confirm the `iss` claim matches the expected issuer.
6. Confirm the `aud` claim matches this API.
7. Confirm `exp` is in the future with a small clock tolerance.
8. Confirm `nbf` is not in the future if present.
9. Extract the subject and scopes into a trusted object.
10. Only then pass control to authorization.

Skipping a step creates a known weakness. A token for a different audience must not be accepted. An expired token must be rejected. The note [[JWT-Verification]] explains each check.

### 2.3 Where authentication runs

Authentication belongs in middleware that runs before the handler. A handler that authenticates itself is easy to forget on new endpoints. A global middleware with an explicit public list is safer.

```mermaid
flowchart TD
  A["Request arrives"] --> B{"Path in public list?"}
  B -- "Yes" --> C["Skip authentication"]
  B -- "No" --> D["Verify token"]
  D --> E{"Valid?"}
  E -- "No" --> F["Return 401"]
  E -- "Yes" --> G["Attach trusted user"]
  G --> H["Authorization checks"]
  H --> I["Handler runs"]
  C --> H
```

The figure shows a global middleware with a public allowlist. The list should contain only endpoints such as health checks and token issuance. Any other public route is a potential hole. A common error is to add a public route for debugging and forget to remove it. The note [[API8-2023-Security-Misconfiguration]] covers such mistakes.

### 2.4 Distinguishing 401 and 403

Status 401 Unauthorized means the server does not know who the caller is. Status 403 Forbidden means the server knows the caller but denies the action. A 401 response should include a `WWW-Authenticate` header. A 403 response should not reveal why the action was denied in detail. The note [[API-Error-Handling]] explains error strategy.

## 3. Security analysis

### 3.1 Attack surface

The authentication surface includes:

- Every endpoint that should require a token.
- Token material in headers, logs, and browser storage.
- Signature verification and algorithm selection.
- Claim validation, including issuer, audience, and expiry.
- Key storage and rotation.
- Public endpoint exceptions.
- Token issuance endpoints such as login and refresh.

An attacker probes for an endpoint that returns data without a token. They also try tokens with modified claims, wrong algorithms, and expired times. The note [[Endpoint-Enumeration]] explains discovery in a lab.

### 3.2 Root causes

Authentication failures come from five causes.

1. An endpoint is missing authentication middleware.
2. The server decodes a token without verifying it.
3. The server accepts the algorithm named in the token header.
4. The server skips issuer or audience checks.
5. Tokens are long-lived and cannot be revoked.

Each cause maps to a control: global middleware with a small public list, `verify` instead of `decode`, algorithm allowlists, full claim checks, and short lifetimes with rotation.

> [!warning]+ Common mistake
>
> A frequent mistake is trusting a header such as `X-User-Id` for identity. A client can set that header to any value. Identity must come from a verified token or certificate. A header may carry a token, but the value must be verified before use.

### 3.3 Impact

A broken authentication flaw lets an attacker act as another user or call protected endpoints anonymously. Because APIs often connect directly to data stores, the impact can be a full data breach. The note [[API2-2023-Broken-Authentication]] describes real patterns.

### 3.4 Detection and prevention

Detection includes alerting on verification failures, tokens with unexpected issuers, and requests to protected paths without credentials. Prevention follows these steps.

1. Apply authentication globally with a minimal public allowlist.
2. Use a maintained library and `verify`, never `decode`.
3. Allowlist algorithms and check all required claims.
4. Keep access tokens short-lived and rotate refresh tokens.
5. Protect signing keys and rotate them on a schedule.
6. Never place secrets in token payloads.
7. Test every endpoint for missing authentication with automated checks described in [[API-Authorization-Testing]].

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure authentication in Express.js and the secure version

```javascript
// INSECURE: identity from a client header and no verification
const express = require('express');
const app = express();

app.get('/account', (req, res) => {
  const user = req.headers['x-user-id']; // attacker chooses this
  res.json(fetchAccount(user));
});
```

This code trusts a header for identity. An attacker sends `X-User-Id: 2` and reads another account. The secure version verifies a token in middleware.

```javascript
// SECURE: verified token supplies identity
const jwt = require('jsonwebtoken');
const KEY = process.env.JWT_PUBLIC_KEY;

function requireUser(req, res, next) {
  const header = req.headers['authorization'] || '';
  if (!header.startsWith('Bearer ')) {
    return res.status(401).set('WWW-Authenticate', 'Bearer').json({ error: 'unauthorized' });
  }
  try {
    const claims = jwt.verify(header.slice(7), KEY, {
      algorithms: ['RS256'],
      issuer: 'https://auth.local',
      audience: 'https://api.local'
    });
    req.user = { id: claims.sub, scope: claims.scope };
    next();
  } catch (e) {
    return res.status(401).set('WWW-Authenticate', 'Bearer').json({ error: 'unauthorized' });
  }
}

app.get('/account', requireUser, (req, res) => {
  res.json(fetchAccount(req.user.id));
});

app.listen(3000, '127.0.0.1');
```

The secure version uses `verify`, allowlists RS256, and checks issuer and audience. Identity comes from the verified `sub` claim. A common error is to use the signing secret where a public key is required. Install with `npm install express jsonwebtoken`. Illustrative response for a valid token is a JSON account object. This output is not captured evidence.

### 4.2 FastAPI global dependency with a public list

```python
from fastapi import FastAPI, Depends, HTTPException, Header

app = FastAPI()
PUBLIC_PATHS = {'/health', '/token'}

def require_user(authorization: str | None = Header(None)):
    if not authorization or not authorization.startswith('Bearer '):
        raise HTTPException(status_code=401, detail='unauthorized')
    claims = verify_token(authorization[7:])
    if claims is None:
        raise HTTPException(status_code=401, detail='unauthorized')
    return {'id': claims['sub'], 'scope': claims.get('scope')}

@app.middleware('http')
async def auth_gate(request, call_next):
    if request.url.path in PUBLIC_PATHS:
        return await call_next(request)
    header = request.headers.get('authorization', '')
    if not verify_token(header[7:] if header.startswith('Bearer ') else ''):
        from fastapi.responses import JSONResponse
        return JSONResponse({'detail': 'unauthorized'}, status_code=401)
    return await call_next(request)
```

This middleware rejects requests to non-public paths without a valid token. Handlers still declare `Depends(require_user)` to obtain the trusted user object. Defence in depth means both layers verify. The `verify_token` function must use a maintained library such as PyJWT with an algorithm allowlist. Install with `pip install fastapi pyjwt cryptography uvicorn` and bind to `127.0.0.1`.

### 4.3 Django REST Framework authentication classes

```python
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed

class BearerAuthentication(BaseAuthentication):
    def authenticate(self, request):
        header = request.META.get('HTTP_AUTHORIZATION', '')
        if not header.startswith('Bearer '):
            return None
        claims = verify_token(header[7:])
        if claims is None:
            raise AuthenticationFailed('invalid token')
        return (TrustedUser(claims['sub']), None)

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [BearerAuthentication],
}
```

Setting a default authentication class makes authentication the default for every view. An insecure alternative is to add authentication only to selected views. A common error is to leave session authentication enabled on an API that should use tokens only. Review the default classes carefully.

## 5. Advanced topics

### 5.1 Token issuance and rotation

Authentication depends on a trustworthy issuer. The authorization server authenticates the user or service and signs a token. Access tokens should be short-lived, often 5 to 15 minutes. Refresh tokens are longer-lived and used to obtain new access tokens. The note [[Access-and-Refresh-Tokens]] explains the flow. Rotation replaces a refresh token on each use, which detects theft. The note [[Token-Revocation-and-Rotation]] explains the mechanics.

### 5.2 Authentication in microservices

A service that receives a token from another service must verify it just as a public API would. Internal networks are not trusted. A compromised service can call others. The note [[Microservice-Authentication]] explains service identity. Mutual TLS, covered in [[Mutual-TLS]], adds a second proof based on certificates.

### 5.3 Multi-factor authentication for APIs

Programmatic clients cannot complete interactive multi-factor challenges. For human users, multi-factor authentication happens at token issuance. The API then sees only the resulting token. The note [[Multi-Factor-Authentication]] explains the user-side controls. An API should not try to re-prompt for a second factor on each call.

### 5.4 Research and current practice

Research on API authentication highlights algorithm confusion, missing audience checks, and endpoints forgotten by middleware. Automated tests that call every documented route without credentials find missing authentication quickly. The note [[OpenAPI-Based-Testing]] explains how to derive tests from a specification. The OWASP API Security Top 10 2023 ranks broken authentication second, reflecting how often it occurs.

> [!important]+ Key takeaway
>
> Authenticate every request with a verified credential. Use global middleware with a minimal public list. Verify signatures, algorithms, issuer, audience, and expiry with a maintained library. Derive identity from verified claims, never from a client header. Keep tokens short-lived and plan revocation. Authorization is a separate step that must still check objects and functions.

## 6. Summary

REST API authentication proves caller identity on each stateless request. Common mechanisms are bearer JSON Web Tokens, opaque tokens, API keys, and mutual TLS. Verification must cover signature, algorithm, issuer, audience, and expiry. Authentication belongs in global middleware with a small public allowlist. Identity comes from verified claims. Express.js, FastAPI, and Django REST Framework examples show secure verification. Authentication answers who the caller is; authorization answers what they may do.

## 7. Operational checklist and common errors

A practical rollout follows a short checklist. First, list every endpoint and mark the few that must be public. Second, configure authentication as a default in the framework, then add explicit exceptions. Third, centralise token verification in one library function so that claim checks cannot drift. Fourth, add a test that calls every endpoint without credentials and expects 401 for protected routes. Fifth, log verification failures with the reason but without the token value.

Common errors are worth naming explicitly. A token placed in a URL query string leaks through logs and browser history. A token stored in browser local storage can be stolen by a cross-site scripting flaw. A verification function that checks the signature but not the audience accepts tokens intended for another service. A public health endpoint that returns build details gives an attacker useful reconnaissance. Each error has a fix described in the relevant note in this chapter.

## 8. Extended analysis: an authentication review

A review of API authentication starts with a route inventory. Every route is either public or protected. The public list should be short and deliberate. A review that finds an undocumented public route has found a likely flaw. A route can become public by accident when a developer adds it to an exception list for testing and forgets to remove it. The note [[Endpoint-Enumeration]] explains how an attacker finds such routes.

For each protected route, confirm the mechanism. A bearer token must be verified before the handler runs. An API key must be hashed and compared in constant time. A mutual TLS identity must come from a validated client certificate. A common error is a route that accepts more than one mechanism, where one is strict and one is weak. An attacker will use the weak one. Choose one mechanism per route family and document it in the OpenAPI Specification, covered in [[OpenAPI-Specifications]].

The next pass examines credential lifecycle. How long does an access token live? How is it refreshed? Can it be revoked? Where is it stored on the client? A token that lasts for days and cannot be revoked is a serious risk even if verification is perfect. The note [[Access-and-Refresh-Tokens]] explains the pattern that limits exposure.

```mermaid
flowchart TD
  A["Route inventory"] --> B{"Public by design?"}
  B -- "Yes" --> C["Confirm minimal exception"]
  B -- "No" --> D["Identify mechanism"]
  D --> E["Verify before handler"]
  E --> F["Check lifecycle and storage"]
  F --> G["Test failure cases"]
  G --> H["Record findings"]
```

The figure shows the review as a sequence. A test at the end covers the failure cases that most often hide flaws: no token, malformed token, expired token, token for another audience, token signed by the wrong key, and a token in a query string. Each should produce a generic 401 with a `WWW-Authenticate` header. A response that differs between cases may reveal internal detail.

> [!warning]+ Common review finding
>
> A frequent finding is a token accepted in a query parameter. The handler works, so nobody notices, but every token is written to logs. Move the token to the `Authorization` header and treat the old behaviour as a deprecation. The note [[API-Logging]] explains redaction.

A final pass covers verification keys. A signing key must be protected, rotated, and loadable only by the verification service. A public key may be distributed widely, but the endpoint that publishes it must be trusted, because an attacker who replaces it can forge tokens. A JSON Web Key Set endpoint should be served over TLS and cached briefly. The note [[JWT-Verification]] explains how keys are selected.

The outcome of a good review is a table with one row per route. Columns record the mechanism, the public or protected status, the claim checks, the lifetime, and the observed failure behaviour. Any blank cell is a gap. The note [[API-Authorization-Testing]] explains how to extend the same table to authorization decisions.

## 9. Final note on testing

Authentication tests should be run against every endpoint, not only the ones that developers remember. A route added by a new dependency or a generated controller may bypass the global middleware. A test that iterates over the route inventory and asserts a 401 for protected paths catches this class of mistake. Keep the public list in one file so the test and the middleware read the same source of truth.

## References

- [RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) - Internet Engineering Task Force. 2012. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) - Internet Engineering Task Force. 2015. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API2 Broken Authentication](https://owasp.org/API-Security/2023/en/2-broken-authentication/) - OWASP. 2023. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [FastAPI security documentation](https://fastapi.tiangolo.com/tutorial/security/) - FastAPI project. Accessed 2026-11-26.
- [Django REST Framework authentication](https://www.django-rest-framework.org/api-guide/authentication/) - Django Software Foundation. Accessed 2026-11-26.
- [node-jsonwebtoken documentation](https://github.com/auth0/node-jsonwebtoken) - Auth0. Accessed 2026-11-26.
- [Mozilla: Authorization header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) - Mozilla. Accessed 2026-11-26.
