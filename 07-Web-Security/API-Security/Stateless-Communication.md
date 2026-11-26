---
title: Stateless Communication
aliases:
  - Stateless API
  - Stateful versus Stateless
tags:
  - web-security
  - api
  - sessions
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Stateless Communication

> [!info]+ Key idea
>
> In a stateless API the server keeps no record of a client between requests. Every request carries the credentials and context needed to process it. This design scales well and simplifies load balancing. Its security cost is that tokens travel on every call, so token theft and revocation need careful handling.

## 1. Fundamentals: state in web communication

The Hypertext Transfer Protocol (HTTP) was designed as a stateless request and response protocol. Each request is independent. The server does not remember the previous request. This choice made the early web simple and scalable. A server could answer any request without tracking a conversation.

Applications needed memory, so developers added state in two places. Server-side sessions store data on the server and give the browser a session identifier. Client-side tokens store data in a signed object that the client sends on every request. Both approaches restore memory to an otherwise stateless protocol.

Stateless API design usually means the second approach. The server does not keep a per-client session record. Each request includes a token that the server verifies. The token carries claims (statements about the caller) such as identity, role, and expiry. Because the token is signed, the server can trust its contents without a database lookup.

> [!note]+ Terminology
>
> Stateless means the server stores no per-client conversation state between requests. Stateful means the server keeps a session record. A claim is a statement in a token, such as a user identifier. A bearer token is a token that grants access to whoever holds it. A session identifier is a random value that maps to a server-side record.

### 1.1 Stateless versus stateful at a glance

| Aspect | Stateless token | Stateful session |
|---|---|---|
| Server storage | None per client | Session record per client |
| Scaling | Any server can answer | Session must be shared or sticky |
| Revocation | Harder, token valid until expiry | Easy, delete the record |
| Data exposure | Token visible to client | Only identifier visible |
| Typical format | JSON Web Token (JWT) | Random session identifier |
| Good fit | APIs, microservices | Traditional web applications |

Neither model is universally better. The note [[Stateless-and-Stateful-Authentication]] in the authentication chapter explains the same trade-off from an identity perspective.

### 1.2 Why APIs favour stateless design

APIs often serve many clients, including mobile apps and other services. A stateless design lets a load balancer send each request to any server instance. There is no need to share a session store. This improves availability and simplifies deployment.

Stateless design also fits microservices. A service can verify a signed token without calling a central session service. That removes a dependency and a single point of failure. The cost is that every request must carry the token, and a stolen token remains usable until it expires.

## 2. Architecture and technical internals

### 2.1 The stateless request flow

```mermaid
sequenceDiagram
  participant C as Client
  participant S as API Server
  C->>S: Request with Authorization bearer token
  S->>S: Verify signature and claims
  S->>S: Check expiry and audience
  S->>S: Authorize the requested action
  S->>C: Response with data
  participant D as Database
  S->>D: Query using verified identity
  D->>S: Return rows
```

The figure shows that the server verifies the token on every request. There is no session lookup. The database query uses the identity from the verified token, not a value from the request body. A common error is to trust a user identifier from a header or body. That turns stateless design into an authorization flaw.

### 2.2 What a token carries

A JSON Web Token (JWT) has three parts encoded in base64url: a header, a payload, and a signature. The header states the algorithm. The payload carries claims. The signature proves that a trusted issuer created the token and that it was not changed.

Important claims include:

- `sub`, the subject, which identifies the caller.
- `iss`, the issuer, which identifies the token authority.
- `aud`, the audience, which identifies the intended service.
- `exp`, the expiry time.
- `iat`, the issued-at time.
- `scope` or `roles`, which describe permissions.

The note [[JWT-Verification]] explains how to check each claim. A token is not encrypted by default. Anyone who can read the token can read its claims. Secrets must never be placed in a JWT payload.

### 2.3 Verification steps

A secure server verifies a token in a fixed order.

1. Parse the three parts and reject malformed tokens.
2. Select the algorithm from an allowlist, never from the token alone.
3. Verify the signature with the issuer's public key.
4. Check that `iss` matches the expected issuer.
5. Check that `aud` matches this service.
6. Check that `exp` is in the future and allow a small clock skew.
7. Check that required scopes or roles are present.
8. Only then use the claims for authorization.

Skipping any step creates a known attack. The note [[JWT-Mistakes]] lists common failures. The note [[JWT-Signing-Algorithms]] explains why accepting the `none` algorithm or confusing asymmetric and symmetric verification is dangerous.

### 2.4 Revocation and rotation

Because the server keeps no state, a stolen token stays valid until expiry. Short lifetimes reduce the window. A refresh token with a longer lifetime obtains new access tokens. The note [[Access-and-Refresh-Tokens]] explains the pattern. When immediate revocation is required, a server can keep a small deny list of token identifiers. This adds a small amount of state but is simpler than full sessions. The note [[Token-Revocation-and-Rotation]] explains the options.

## 3. Security analysis

### 3.1 Attack surface

The stateless attack surface includes:

- Tokens in headers, logs, browser storage, and error messages.
- Signature verification code and algorithm selection.
- Claim validation, especially issuer, audience, and expiry.
- Key management for signing and verification.
- Token lifetime and refresh behaviour.
- Cross-service trust when several services accept the same token.

An attacker who steals a token can replay it from any machine. There is no server-side session to invalidate. This makes storage and transport critical.

### 3.2 Root causes

Stateless failures come from four causes.

1. The server trusts claims without verifying the signature.
2. The server accepts an algorithm supplied by the token.
3. The server omits audience or issuer checks, so a token for another service works here.
4. The token lifetime is long and there is no revocation path.

Each cause maps to a control. Verify signatures, allowlist algorithms, check all claims, and keep lifetimes short with a revocation plan.

> [!warning]+ Common mistake
>
> A frequent mistake is to treat a decoded token as a verified token. Decoding base64url requires no key. Any attacker can decode a token and change claims, but the signature will then fail. The server must verify the signature before reading claims for authorization. Use a maintained library, not hand-written parsing.

### 3.3 Impact

A token flaw can let an attacker impersonate any user, change roles, or access a service for which the token was not intended. Because stateless tokens are accepted by many services, one weak verifier can compromise the whole system. The note [[API2-2023-Broken-Authentication]] explains how broken authentication ranks in the API Security Top 10 2023.

### 3.4 Detection and prevention

Detection includes logging verification failures, alerting on tokens with unexpected issuers or audiences, and monitoring replay from unusual addresses. Prevention follows these steps.

1. Use a maintained JWT library and a strong signing algorithm such as EdDSA or RS256.
2. Allowlist algorithms and reject everything else.
3. Verify issuer, audience, expiry, and signature on every request.
4. Keep access tokens short-lived and rotate refresh tokens.
5. Store tokens in memory or secure storage, never in logs or URLs.
6. Maintain a revocation path for high-risk actions.
7. Use TLS on every request so tokens are not exposed in transit.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure token handling in Express.js and the secure version

```javascript
// INSECURE: decodes token without verifying signature
const jwt = require('jsonwebtoken');

app.get('/profile', (req, res) => {
  const token = req.headers['authorization'].split(' ')[1];
  const payload = jwt.decode(token); // decode does not verify
  res.json({ user: payload.sub, role: payload.role });
});
```

This code calls `jwt.decode`, which only reads the payload. An attacker can craft a token with `role: "admin"` and the server will believe it. The secure version verifies the signature and claims.

```javascript
// SECURE: verify signature and claims before use
const jwt = require('jsonwebtoken');
const PUBLIC_KEY = process.env.JWT_PUBLIC_KEY;

function requireUser(req, res, next) {
  const header = req.headers['authorization'] || '';
  const token = header.startsWith('Bearer ') ? header.slice(7) : null;
  if (!token) return res.status(401).json({ error: 'unauthorized' });
  try {
    const payload = jwt.verify(token, PUBLIC_KEY, {
      algorithms: ['RS256'],
      issuer: 'https://auth.local',
      audience: 'https://api.local'
    });
    req.user = { id: payload.sub, role: payload.scope };
    next();
  } catch (e) {
    return res.status(401).json({ error: 'unauthorized' });
  }
}

app.get('/profile', requireUser, (req, res) => {
  res.json({ user: req.user.id, role: req.user.role });
});
```

The secure version uses `jwt.verify`, allowlists RS256, and checks issuer and audience. It returns a generic 401 for any failure. The public key comes from configuration, not from the request. A common error is to use the secret instead of the public key with an asymmetric algorithm. Install with `npm install jsonwebtoken`. Illustrative response for a valid token is `{"user":"42","role":"reader"}`. This output is not captured evidence.

### 4.2 FastAPI dependency with PyJWT

```python
from fastapi import FastAPI, Depends, HTTPException, Header
import jwt

app = FastAPI()
PUBLIC_KEY = open('dev_public.pem').read()

def require_user(authorization: str = Header(...)):
    if not authorization.startswith('Bearer '):
        raise HTTPException(status_code=401, detail='unauthorized')
    token = authorization[7:]
    try:
        claims = jwt.decode(
            token, PUBLIC_KEY,
            algorithms=['RS256'],
            issuer='https://auth.local',
            audience='https://api.local'
        )
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, detail='unauthorized')
    return {'id': claims['sub'], 'role': claims.get('scope')}

@app.get('/profile')
def profile(user=Depends(require_user)):
    return {'user': user['id'], 'role': user['role']}
```

This dependency centralises verification. Every handler that declares it receives a trusted user object. Install with `pip install pyjwt cryptography`. Bind the server to `127.0.0.1`. The vulnerable alternative would decode without verification. Never do that.

### 4.3 A curl test with a dummy token

```bash
curl -H "Authorization: Bearer dummy-token" http://127.0.0.1:8000/profile
```

This command sends a dummy token to the local service. Because the token is not validly signed, the illustrative response is a 401 status with `{"detail":"unauthorized"}`. This output is not captured evidence. Verify against the running server. Do not use real credentials in test commands.

## 5. Advanced topics

### 5.1 Stateless design in microservices

A microservice environment may have dozens of services that all accept the same token. The blast radius of a signing key compromise is therefore large. Key rotation limits the damage. Services fetch public keys from a JSON Web Key Set (JWKS) endpoint and cache them briefly. The note [[Microservice-Authentication]] explains the model. The note [[Opaque-Tokens-and-Introspection]] in the authentication chapter describes an alternative where the token is random and the server asks an authority to validate it.

### 5.2 Browser storage trade-offs

A browser client must store the token somewhere. Local storage is easy to read from JavaScript, so a cross-site scripting flaw steals it. Cookies with `HttpOnly` protect against script access but require cross-site request forgery defences. Many APIs use an access token in memory and a refresh token in a secure cookie. The note [[Token-Theft-and-Storage]] explains the options.

### 5.3 Hybrid designs

Pure statelessness is rare in practice. Most systems keep a small amount of state: a deny list, a refresh token record, or a rate-limit counter. Rate limiting, covered in [[Rate-Limiting-APIs]], requires shared state to count requests across servers. The goal is not zero state, but minimal and intentional state.

### 5.4 Research and current practice

Research on stateless authentication focuses on key rotation, algorithm confusion, and claim validation gaps. A well-known class of attacks changes the algorithm in the token header to trick a verifier into using the wrong key type. The defence is an explicit algorithm allowlist. The OWASP JWT Cheat Sheet is a primary reference.

> [!important]+ Key takeaway
>
> Stateless communication means the server verifies a self-contained token on every request instead of looking up a session. It scales well but makes revocation harder and token theft more dangerous. Verify signature, algorithm, issuer, audience, and expiry on every call. Keep tokens short-lived, store them carefully, and use TLS everywhere.

## 6. Summary

Stateless APIs carry all request context in each call, usually as a signed JSON Web Token. The server verifies the token and derives identity from claims. This removes per-client server state and improves scaling. The main risks are unverified decoding, algorithm confusion, missing claim checks, long lifetimes, and token theft. Controls include maintained verification libraries, algorithm allowlists, full claim validation, short lifetimes, refresh rotation, revocation paths, and TLS. Express.js and FastAPI examples show secure verification dependencies.

## 7. Extended analysis: building a stateless token pipeline

A stateless API lives or dies by its token pipeline. The pipeline is the set of steps that turns an incoming header into a trusted identity object. A single weakness at any step can invalidate every authorization decision downstream. This section builds the pipeline in detail and shows how to reason about its failure modes.

The pipeline begins at the transport. TLS must protect the token in transit, and the token must never appear in a URL. A token in a query string is written to access logs, proxy logs, and browser history. A token in a header is less likely to be recorded, but a careless logger can still write it. The note [[API-Logging]] explains redaction.

The next step is extraction. The server reads the `Authorization` header and confirms that it begins with the `Bearer` scheme. A malformed value is rejected with 401 and a `WWW-Authenticate` header. The server must not fall back to reading a token from a query parameter or a cookie unless that is an explicit design choice. Multiple accepted locations increase the chance that one is forgotten in a control.

Verification follows. A maintained library verifies the signature with the issuer's public key. The algorithm comes from a server-side allowlist, not from the token header. This prevents algorithm confusion, where an attacker changes the algorithm to one the verifier handles unsafely. The note [[JWT-Signing-Algorithms]] explains the attack. Verification also checks issuer, audience, expiry, and not-before time. Each claim has a purpose: issuer prevents tokens from another authority, audience prevents tokens for another service, and expiry bounds the lifetime.

```python
import jwt
from datetime import timedelta

PUBLIC_KEY = open('dev_public.pem').read()

def verify_access_token(header: str):
    if not header.startswith('Bearer '):
        return None
    token = header[7:]
    try:
        claims = jwt.decode(
            token,
            PUBLIC_KEY,
            algorithms=['RS256'],
            issuer='https://auth.local',
            audience='https://api.local',
            leeway=int(timedelta(seconds=30).total_seconds())
        )
    except jwt.PyJWTError:
        return None
    return {'id': claims.get('sub'), 'scopes': claims.get('scope', '').split()}
```

This function centralises verification. The `algorithms` list is an allowlist. The `leeway` value allows a small clock difference between servers. A common error is to use `jwt.decode` without verification options, which some libraries allow. Install with `pip install pyjwt cryptography`. Bind any test server to `127.0.0.1`.

After verification comes mapping. The claims become a trusted user object. The application must not overwrite fields of that object with values from the request body. A common flaw is a handler that accepts a `user_id` field and merges it into the authenticated identity. The note [[API-Mass-Assignment]] explains the consequence. The trusted object is the only source of identity for ownership checks.

Revocation is the hardest part of stateless design. A signed token remains valid until it expires, even if the user logs out. A short lifetime limits the window. A refresh token with rotation detects replay. The note [[Access-and-Refresh-Tokens]] explains the pattern. When immediate revocation is required, maintain a small deny list keyed by a token identifier claim. This adds a tiny amount of state but is far simpler than full sessions. A deny list also needs expiry so that it does not grow forever.

| Stage | Failure mode | Control |
|---|---|---|
| Transport | Token captured in transit | TLS on every request |
| Extraction | Token read from an unexpected location | Single explicit header |
| Verification | Algorithm confusion or weak key | Allowlist and asymmetric keys |
| Claims | Wrong audience or expired token | Check issuer, audience, expiry |
| Mapping | Client overwrites identity | Trusted object only |
| Revocation | Stolen token used until expiry | Short lifetime and deny list |

Testing the pipeline is straightforward. Send a request with no token, a malformed token, an expired token, a token signed by the wrong key, a token with the wrong audience, and a valid token. Each case should produce a predictable outcome. Record whether the response is 401 and whether the detail is generic. Add the test to the build so that a future change cannot silently disable a claim check. The note [[JWT-Mistakes]] lists additional failures to test.

## 8. Summary of failure modes

A short list of failure modes helps during review. Verify first that the `Authorization` header is the only accepted token location. Verify that verification uses a maintained library and an algorithm allowlist. Verify that issuer, audience, and expiry are checked. Verify that the resulting user object cannot be overwritten by request data. Verify that a revocation path exists for the token lifetime. Each of these checks is cheap and each prevents a known attack.

A second group concerns operational behaviour. Tokens must never be written to logs or URLs. Browser clients must not store long-lived tokens in local storage where script can read them. Internal services must verify tokens even on a private network. A gateway that injects identity headers must be the only source of those headers, and the backend must reject them from any other path. The note [[Microservice-Authentication]] explains how services establish trust without relying on network position.

The final question is whether stateless design is the right choice at all. A traditional browser application with server-side sessions may be simpler and easier to revoke. An API with many services benefits from self-contained tokens. A hybrid keeps a small deny list and short lifetimes. There is no universally correct answer, but the security properties of each choice should be stated and tested. A team that cannot revoke a token within an acceptable window should shorten its lifetime or add a deny list.

## References

- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) - Internet Engineering Task Force. 2022. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) - Internet Engineering Task Force. 2015. Accessed 2026-11-26.
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [auth0 node-jsonwebtoken documentation](https://github.com/auth0/node-jsonwebtoken) - Auth0. Accessed 2026-11-26.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) - PyJWT project. Accessed 2026-11-26.
- [FastAPI security documentation](https://fastapi.tiangolo.com/tutorial/security/) - FastAPI project. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API2 Broken Authentication](https://owasp.org/API-Security/2023/en/2-broken-authentication/) - OWASP. 2023. Accessed 2026-11-26.
- [Microsoft: Stateless versus stateful authentication](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/) - Microsoft. Accessed 2026-11-26.
