---
title: Stateless and Stateful Authentication
aliases:
  - Stateful versus Stateless Authentication
  - Token versus Session
tags:
  - web-security
  - authentication
  - tokens
  - sessions
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Stateless and Stateful Authentication

> [!info]+ Key idea
>
> Stateful authentication keeps a server-side session record; stateless authentication puts the state in a signed token. Stateful designs revoke easily, while stateless designs scale without a shared store.

## 1. Fundamentals

Stateful authentication stores the authentication state on the server. After login, the server creates a session record keyed by a random identifier. The browser holds only that identifier. Every request triggers a lookup. [[Server-Side-Sessions]] describes this design in detail.

Stateless authentication puts the state in a token that the client holds. The server verifies a signature instead of looking up a record. The most common form is the JSON Web Token (JWT), described in [[JWT-Structure]]. The token carries claims such as the subject, the issuer, and an expiry time. Because the token contains the data, the server does not need to remember the user.

The terms describe where the authoritative state lives. In a stateful design, it lives on the server. In a stateless design, it lives in the token. Both still require the client to present a credential on every request; the difference is what the server does with it.

Each approach has a clear strength. Stateful sessions support immediate revocation: delete the record and the session ends. Stateless tokens scale horizontally because any server can verify a signature without a shared store. Each approach also has a clear weakness. Stateful sessions need a shared store in distributed systems. Stateless tokens are hard to revoke before they expire.

The choice is not binary. Many systems use a hybrid design. A short-lived access token is stateless and verified quickly. A long-lived refresh token is stateful and stored in a server-side record. This combines fast verification with controlled revocation. [[Access-and-Refresh-Tokens]] develops the pattern.

Stateless does not mean no storage at all. A stateless system may still store user accounts, revoked token identifiers, and keys. The term means that the authentication state for a request is carried by the client rather than looked up. Precision here avoids confusion in design discussions.

Transport protection is required in both designs. A session identifier or a token is a bearer credential. HTTPS protects it in transit. Cookie attributes or header handling protect it at rest in the client. The choice of design does not remove these requirements.

A helpful analogy is a museum ticket. A stateful design keeps a list of valid ticket numbers at the door. A stateless design prints a signed ticket with an expiry time; the guard checks the signature. Revoking a listed ticket is easy. Revoking a signed ticket requires a separate list of cancelled ones, which weakens the stateless advantage.

## 2. Architecture and Technical Internals

The two designs have different request paths. The following diagram shows both.

```mermaid
flowchart TD
  A["Client request"] --> B{"Credential type"}
  B -->|Session cookie| C["Look up server record"]
  B -->|Signed token| D["Verify signature and claims"]
  C --> E["Load state from record"]
  D --> F["Read claims from token"]
  E --> G["Authorization decision"]
  F --> G
```

With a session cookie, the server performs a lookup and loads the state. With a token, the server verifies a signature and reads the claims. Both end at the same authorization decision.

Stateful verification steps are straightforward. Read the cookie, validate the identifier format, look up the record, check expiry, and attach the user. The store may be local for one process or shared for several. Revocation is a delete operation on the record.

Stateless verification steps differ. Parse the token, identify the signing algorithm from the header, retrieve the correct key, verify the signature, and validate claims such as expiry, issuer, and audience. Every step matters. [[JWT-Verification]] explains the checks in detail. A token with a valid signature but an expired time must be rejected.

Key management replaces store management in a stateless design. The verifier needs the public key or shared secret. Rotation requires publishing the new key and keeping the old one until all tokens expire. [[JWKS]] covers key distribution. A mistake here can invalidate every token at once.

Revocation is the hardest part of stateless design. Options include short token lifetimes, a deny list of token identifiers, and a token version stored on the user account. A deny list reintroduces storage and a lookup, which reduces the scalability advantage. A version claim requires the verifier to check current user state, which also adds a lookup. There is no way to revoke a purely self-contained token without external state.

Payload size differs. A session cookie holds a short identifier. A JWT holds several claims and can be a few hundred bytes or more. It is sent on every request, which adds bandwidth. Cookies have size limits, so a large token cannot be placed in a cookie.

Cross-site request forgery behavior differs. Cookies are sent automatically, so a cookie-based session needs CSRF protection. A token in an `Authorization` header is explicit, so a cross-site request cannot attach it without script access. An application that stores a token in a cookie for convenience inherits the CSRF risk.

> [!important]+ Stateless is not automatically more secure
>
> A signed token is only as strong as its verification. Skipping claim checks or accepting an unexpected algorithm makes it weaker than a well-managed session. Choose the design that fits the revocation and scale requirements.

## 3. Security Analysis

Revocation speed is the central trade-off. A stateful session can be deleted immediately. A stateless token remains valid until it expires unless the verifier checks external state. For incident response, immediate revocation is valuable. This is why high-risk systems often favor stateful sessions or hybrid designs.

Scalability favors stateless tokens. When many servers verify requests, a token avoids a shared store and its latency. This matters for geographically distributed APIs. The trade-off must be weighed against the revocation requirement.

Token theft affects both designs. A stolen session identifier and a stolen token are both bearer credentials. Exposure through logs, URLs, or XSS is similar. Mitigations include short lifetimes, secure transport, and careful client storage. [[Token-Theft-and-Storage]] covers token-specific handling.

Verification complexity is higher for stateless designs. The verifier must check the signature, algorithm, issuer, audience, expiry, and not-before time. A missing check is a security flaw. Stateful verification is simpler: look up the record and check expiry. Simpler code has fewer places to hide bugs.

Key compromise is a stateless-specific risk. If the signing key leaks, an attacker can forge tokens for any user. A stateful design has no equivalent single key that grants universal access, though a store compromise is similarly severe. Protect signing keys in a secret manager or hardware module and rotate them.

Denial of service differs. A stateful store can be filled with sessions. A stateless verifier can be fed malformed tokens that consume parsing time. Both need rate limits and input size caps. [[Account-Lockout-and-Rate-Limiting]] covers the general approach.

The table below compares the two designs.

| Property | Stateful session | Stateless token |
|---|---|---|
| State location | Server record | Client token |
| Revocation | Immediate delete | Needs external state |
| Scaling | Needs shared store | No store needed |
| Verification | Lookup and expiry | Signature and claims |
| CSRF risk with cookie | Present | Present if in cookie |
| Single point of failure | Session store | Signing key |

Detection in a stateful system uses session logs. Detection in a stateless system often relies on token claims and request patterns. A token used from a new location can be flagged, but the verifier cannot revoke it without external state. [[Session-Revocation-and-Monitoring]] discusses the general monitoring design.

Impact analysis depends on the design. A revoked session that still works is a serious flaw. A token accepted with weak verification is equally serious. Choose the design whose failure modes are acceptable for the application.

Limitations matter. Neither design fixes authorization bugs. Neither protects credentials in transit without TLS. Neither stops phishing that returns a valid credential. Authentication design is one layer.

## 4. Practical Implementation

Examples use localhost and dummy data. They show both patterns in the same frameworks.

### Django

Django's default authentication is stateful, while Django REST Framework can use tokens.

```python
# settings.py — local lab stateful configuration
SESSION_ENGINE = "django.contrib.sessions.backends.db"
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication"
    ]
}
```

`SessionAuthentication` uses the Django session. Dependencies are Django and Django REST Framework. Expected behavior is that API requests use the session cookie. A common error is mixing session and token authentication without a clear policy. Verify locally with `curl` using a session cookie.

A stateless option uses a signed token library:

```python
# tokens.py — local lab example
import time
import jwt

SECRET = "local-lab-secret-not-for-production"

def make_token(user_id):
    now = int(time.time())
    return jwt.encode(
        {"sub": str(user_id), "iat": now, "exp": now + 900, "iss": "lab-app"},
        SECRET,
        algorithm="HS256"
    )
```

This function creates a short-lived token with standard claims. Dependencies are installed with `pip install pyjwt`. Expected output is a three-part string. A common error is placing the secret in source code; use an environment variable in real deployments. Verify locally by decoding the token in a script.

### Express.js

Express uses sessions by default and tokens by additional middleware.

```javascript
// stateful.js — local lab example
const session = require("express-session");

app.use(session({
  name: "lab.sid",
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { secure: false, httpOnly: true, sameSite: "lax" }
}));
```

This is the stateful path. Dependencies are `express-session`. Expected behavior is a session cookie. A common error is using the memory store in production. Verify locally with `curl -i`.

A stateless verifier uses a JWT library:

```javascript
// stateless.js — local lab example
const jwt = require("jsonwebtoken");

const SECRET = process.env.TOKEN_SECRET;

function verifyToken(token) {
  return jwt.verify(token, SECRET, {
    algorithms: ["HS256"],
    issuer: "lab-app"
  });
}
```

`verify` checks the signature, expiry, and issuer. Specifying `algorithms` prevents algorithm confusion. Dependencies are installed with `npm install jsonwebtoken`. Expected input is a signed token. Expected output is the decoded claims or an error. A common error is omitting the algorithm list. Verify locally with a token created in the same script.

The vulnerable pattern trusts an unverified token:

```javascript
// VULNERABLE — do not use
const payload = JSON.parse(Buffer.from(token.split(".")[1], "base64").toString());
req.user = payload;
```

This decodes without verifying, so any attacker can forge claims. The secure verification above replaces it.

## 5. Advanced Topics

Hybrid designs are common in practice. A short-lived access token allows fast stateless verification. A refresh token is stored in a server record and used to obtain new access tokens. Revocation targets the refresh record. This gives quick verification and practical revocation. [[Access-and-Refresh-Tokens]] explains the flow.

Token versioning is another hybrid technique. The user record holds a version number. Each token carries the current version as a claim. Verification checks that the token version matches the user record. Incrementing the version revokes all tokens. This adds a lookup but is simple and effective.

Deny lists store revoked token identifiers until they expire. The verifier checks the list before accepting. The list can be pruned as tokens expire. This restores revocation at the cost of a lookup. It is useful when a short denial window is enough.

Key rotation in stateless systems needs overlap. Publish the new public key while keeping the old one until all tokens signed with it expire. Tokens include a key identifier so the verifier picks the right key. [[JWT-Signing-Algorithms]] and [[JWKS]] cover the mechanics.

Monolith to microservices migrations often move from stateful to stateless. The driver is avoiding a shared store across many services. The cost is a more complex verification path and weaker revocation. Document the reason and mitigate with short token lifetimes.

Compliance frameworks may require immediate revocation on logout. A pure stateless design cannot satisfy this without external state. Hybrid designs are usually the answer. Show a test that logs out and confirms the token is rejected.

Research on authentication architecture continues. Passkeys and WebAuthn change how the initial proof is obtained but not how state is carried after login. The stateful versus stateless decision remains relevant. [[Passkeys]] covers the newer proof mechanism.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify token decoding and verification in a local script. Secrets shown are placeholders for local use only.

## Design Decisions and Trade-offs

The first decision is revocation requirement. If sessions must end immediately on logout or credential change, a stateful or hybrid design is necessary. If a short delay is acceptable, stateless tokens with short lifetimes may work. Write the requirement down before choosing.

The second decision is scale. A single application with moderate traffic benefits from the simplicity of stateful sessions. Many services across regions benefit from stateless verification. A shared store is not inherently bad; it is a dependency that must be operated.

The third decision is where the credential lives. A cookie is sent automatically and needs CSRF protection. An authorization header is explicit and suits APIs. A token in local storage is exposed to script and needs careful XSS defense. Each placement has different risks.

The fourth decision is token lifetime. Short tokens reduce theft value and revocation delay but require frequent refresh. Long tokens reduce refresh traffic but increase exposure. A common pattern is a short access token and a longer refresh record.

The fifth decision is verification complexity. Stateless verification has many checks, each of which must be correct. Use a maintained library and a fixed set of expected algorithms and claims. Avoid custom parsers.

The final decision is observability. A stateless verifier sees less context per request than a store lookup. Add structured logging of token claims such as subject and issuer, without logging the token itself. This supports investigation.

## Practical Rules

- Choose stateless only when the revocation trade-off is acceptable.
- Use short access tokens and stateful refresh records when both speed and revocation matter.
- Verify signatures and every required claim.
- Fix the allowed algorithm list in the verifier.
- Protect signing keys in a secret manager.
- Use CSRF protection when credentials travel in cookies.
- Log claim metadata, never the token value.
- Test logout and revocation in the chosen design.

A final rule is to document the state location in one sentence in the design record. If a reviewer cannot tell where the authoritative authentication state lives, the design is not clear enough to review safely.

## Practical Comparison in Detail

Consider logout in both designs. With a stateful session, the server deletes the record. A copied identifier stops working immediately. The browser cookie may remain, but it points to nothing. With a stateless token, deleting a cookie only affects that browser. Any copy of the token remains valid until expiry. To achieve the same effect, the verifier must consult a deny list or a version number. This single example captures most of the trade-off.

Consider scaling. Adding an application server in a stateful design requires that the new server reach the shared store. If the store is not configured correctly, users routed to the new server appear logged out. In a stateless design, the new server only needs the verification key. This is why stateless designs are attractive in autoscaling environments where instances appear and disappear rapidly.

Consider a breach response. If a signing key leaks in a stateless system, an attacker can forge tokens for any identity. The response is to rotate the key and reject tokens signed with the old one, which may log out every user. If a session store leaks in a stateful system, the response is to revoke all sessions, which also logs out every user. Both are disruptive; the difference is which secret must be rotated and how quickly it can be done.

Consider debugging. A stateful record can be inspected in the store to see exactly what state the server holds. A stateless token can be decoded, but its contents reflect what was true when it was issued, not what is true now. A user whose role changed may present a token with an old role claim. The verifier must either check current state or accept staleness. This is a common source of authorization bugs in stateless systems.

Consider network cost. A session cookie is small. A token with many claims can be several hundred bytes and is sent on every request. In a high-traffic API, this adds measurable bandwidth. Keep tokens small and put only necessary claims in them. Details can be loaded from a database using the subject claim.

Consider client compatibility. A browser handles cookies automatically. A mobile application or a command-line tool must store and attach a token explicitly. Both patterns are well supported, but the client code differs. Choose a design that fits the clients you must support rather than forcing every client into one model. A mixed fleet often justifies a hybrid approach, with cookies for browsers and tokens for other clients, both backed by the same authorization rules and the same revocation policy. Keep the verification logic shared so the two paths cannot drift apart over time and produce different authorization decisions for the same user over time in production.

## Summary

Stateful sessions keep state on the server and revoke easily. Stateless tokens carry state in a signed value and scale without a store. Hybrid designs combine short access tokens with stateful refresh records. The choice depends on revocation needs and scale. The next note covers [[Access-and-Refresh-Tokens]].

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF, 2015. Accessed 2026-11-26.
- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-26.
- [Django REST Framework Authentication](https://www.django-rest-framework.org/api-guide/authentication/) — Django REST Framework project. Accessed 2026-11-26.
- [express-session Documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [jsonwebtoken Documentation](https://github.com/auth0/node-jsonwebtoken) — Auth0. Accessed 2026-11-26.
