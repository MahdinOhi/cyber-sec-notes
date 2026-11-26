---
title: Opaque Tokens and Introspection
aliases:
  - Opaque Access Tokens
  - Token Introspection
tags:
  - web-security
  - authentication
  - tokens
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Opaque Tokens and Introspection

> [!info]+ Key idea
>
> An opaque token is a random string with no readable meaning. The server looks it up through introspection to learn its state. This hides claims and makes revocation immediate at the cost of a lookup.

## 1. Fundamentals

An opaque token is a credential whose value reveals nothing about the user, the scope, or the expiry. It is typically a long random string generated with a secure random source. The server stores a record for the token and resolves it when the token is presented. This contrasts with a JWT, whose payload carries readable claims. [[JWT-Structure]] explains the JWT approach.

Introspection is the act of asking the server what a token means. RFC 7662 defines a standard introspection endpoint for OAuth 2.0. A resource server sends the token to the endpoint and receives metadata such as whether it is active, the subject, the scopes, and the expiry. The response lets the resource server make an authorization decision without understanding the token format.

Opaque tokens hide data. A client or an observer who holds the token cannot read claims. This is useful when claims are sensitive or when the organization does not want to expose internal identifiers. A JWT cannot provide that property because its payload is only encoded, not encrypted. [[JWT-Structure]] explains this limitation.

Revocation is simple. Because the server holds a record, deleting the record ends the token immediately. There is no need for a deny list or a version claim. This is the strongest argument for opaque tokens in systems where immediate revocation matters.

The cost is a lookup on every request. An opaque token cannot be verified locally by a service that does not share the store. Each resource server must call the introspection endpoint or share the token database. This adds latency and a dependency. [[Stateless-and-Stateful-Authentication]] compares the trade-offs.

Opaque tokens are common as refresh tokens and as access tokens in systems that prioritize control over scale. [[Access-and-Refresh-Tokens]] discusses refresh tokens, which are often opaque even when access tokens are JWTs.

The token value must be generated securely. Use at least 32 random bytes from a cryptographically secure source and encode them safely. Store only a hash of the value in the record, so a database leak does not expose usable tokens. [[Session-Identifiers]] covers the same rule for session values.

A helpful analogy is a cloakroom ticket with no printed information. The ticket itself says nothing. The attendant looks it up in a book to find the coat and its owner. Losing the ticket is a problem, but nobody can read your name from it. The lookup is the price of privacy and control.

## 2. Architecture and Technical Internals

The following diagram shows the introspection flow.

```mermaid
sequenceDiagram
  participant C as Client
  participant R as Resource server
  participant I as Introspection endpoint
  C->>R: Request with opaque token
  R->>I: Token with endpoint credential
  I->>I: Hash and look up record
  I-->>R: Active flag and metadata
  R->>R: Check scopes and expiry
  R-->>C: Resource or 401
```

The resource server cannot interpret the token. It sends the token to the introspection endpoint with its own credential. The endpoint looks up the record and returns metadata. The resource server then applies its authorization rules.

RFC 7662 defines the introspection response. The `active` field is required and tells whether the token is valid. Other fields such as `scope`, `sub`, `iss`, `aud`, `exp`, and `iat` appear when the token is active. An inactive token returns only `active: false`, which prevents information leakage about expired or revoked tokens.

The introspection endpoint must be protected. A caller must authenticate before it can introspect a token. Otherwise an attacker could probe arbitrary tokens and learn their metadata. Use a client credential, a mutual TLS identity, or another service identity. Restrict which callers may use the endpoint.

The endpoint should be rate-limited. An attacker with many candidate tokens could otherwise enumerate values. Apply limits by caller identity and by source. Log introspection requests with a hash of the token and the caller identity.

Token records hold a hash of the value, the user identifier, scopes, an expiry time, and an active flag. A lookup hashes the presented token and queries by digest. A fast hash such as SHA-256 is sufficient because the token is high-entropy. The store can be a database or a cache with expiry.

Caching introspection responses improves performance but complicates revocation. A cached active response may be used after the token is revoked. If caching is used, keep the time to live short and publish invalidation events on revocation. [[Session-Revocation-and-Monitoring]] covers event propagation.

Token generation uses a secure random source. A 32-byte value encoded as base64url produces a compact string with ample entropy. Never derive a token from a user identifier, timestamp, or counter. [[Session-Identifiers]] explains why.

> [!important+] Introspection is a privileged operation
>
> The endpoint reveals token metadata. Protect it with caller authentication, rate limits, and logging. Do not expose it to unauthenticated clients.

## 3. Security Analysis

Token leakage is the main threat. An opaque token is still a bearer credential, so anyone who holds it can use it. Controls include TLS, secure storage, log scrubbing, and short lifetimes. [[Token-Theft-and-Storage]] covers these.

Enumeration through introspection is possible if the endpoint is unprotected. An attacker could test tokens and learn which are active. Protect the endpoint and rate-limit it. Return only `active: false` for invalid tokens.

Store exposure is a concern. A database of token hashes is less useful to an attacker than a database of plaintext tokens, but the associated records still contain user identifiers and scopes. Restrict access and limit retention.

Caching staleness weakens revocation. A resource server that caches an active response for minutes may continue accepting a revoked token. Keep the cache short or avoid caching on sensitive paths. Publish revocation events when possible.

Denial of service can target the introspection endpoint. A call flood consumes store and network resources. Rate-limit by caller and source, and set timeouts on the call so a slow endpoint does not block requests indefinitely.

Caller impersonation is a risk when the resource server's credential leaks. An attacker who can call introspection can probe tokens, but cannot necessarily use them at the resource server unless the token itself is stolen. Protect the caller credential in a secret manager.

Scope overreach is still possible. Introspection returns the scopes, but the resource server must check them against the requested action. A resource server that accepts any active token has skipped authorization. [[OAuth-Scopes-and-Consent]] covers scope design.

The table below compares opaque tokens with JWTs.

| Property | Opaque token | JWT |
|---|---|---|
| Payload readable | No | Yes |
| Local verification | No | Yes |
| Lookup required | Yes | No |
| Revocation | Delete record | Needs extra state |
| Size | Short | Larger |
| Key management | None for verification | Signing keys |

Detection includes logging introspection calls with caller identity and a token hash. Alert on a high rate of inactive responses, which suggests probing. Alert on a caller using introspection from a new source.

Impact analysis is clear. A stolen opaque token grants access until revoked. Because revocation is immediate, a detection system can stop the attacker quickly. This is a practical advantage over stateless tokens.

Limitations matter. Opaque tokens require shared infrastructure. They do not fix authorization bugs. They do not protect tokens in transit without TLS. Layer them with the usual controls.

## 4. Practical Implementation

Examples use localhost and dummy values.

### Django

A token model stores hashes of opaque values.

```python
# models.py — local lab example
from django.db import models
from django.contrib.auth import get_user_model

class OpaqueToken(models.Model):
    user = models.ForeignKey(get_user_model(), on_delete=models.CASCADE)
    token_hash = models.CharField(max_length=64, unique=True)
    scopes = models.CharField(max_length=255)
    expires_at = models.DateTimeField()
    active = models.BooleanField(default=True)
```

The model stores a hash, not the token. Dependencies are Django and the ORM. Expected output is a row created at issuance. A common error is storing the raw token. Verify locally by creating a row and confirming the field does not equal the token.

Issuance uses a secure generator:

```python
# tokens.py — local lab example
import secrets
import hashlib
from django.utils import timezone
from datetime import timedelta

def issue_token(user, scopes):
    value = secrets.token_urlsafe(32)
    digest = hashlib.sha256(value.encode()).hexdigest()
    OpaqueToken.objects.create(
        user=user,
        token_hash=digest,
        scopes=scopes,
        expires_at=timezone.now() + timedelta(minutes=30)
    )
    return value
```

`token_urlsafe` draws from the secure source. The stored value is a digest. Dependencies are Django. Expected output is a random string. A common error is using `random` from Python's standard library. Verify locally by issuing two tokens and confirming they differ.

Introspection view validates a caller credential:

```python
# views.py — local lab example
from django.http import JsonResponse
from django.views.decorators.http import require_POST

@require_POST
def introspect(request):
    if request.headers.get("X-Client-Key") != CLIENT_KEY:
        return JsonResponse({"active": False}, status=401)
    token = request.POST.get("token", "")
    digest = hashlib.sha256(token.encode()).hexdigest()
    row = OpaqueToken.objects.filter(token_hash=digest, active=True,
                                     expires_at__gt=timezone.now()).first()
    if not row:
        return JsonResponse({"active": False})
    return JsonResponse({
        "active": True, "sub": str(row.user_id),
        "scope": row.scopes, "exp": int(row.expires_at.timestamp())
    })
```

The view authenticates the caller and returns only an active flag for invalid tokens. Dependencies are Django. Expected output is a metadata object or an inactive response. A common error is returning details for unknown tokens. Verify locally with a dummy token.

### Express.js

Node generates and hashes the token:

```javascript
// tokens.js — local lab example
const crypto = require("crypto");

function issueToken(userId, scopes) {
  const value = crypto.randomBytes(32).toString("base64url");
  const digest = crypto.createHash("sha256").update(value).digest("hex");
  storeToken(digest, userId, scopes);
  return value;
}
```

The generator uses the platform secure source and stores a hash. Dependencies are built in. Expected output is a random string. A common error is using `Math.random`. Verify locally by generating two values.

Introspection middleware resolves the token:

```javascript
// introspect.js — local lab example
app.post("/introspect", requireClientCredential, async (req, res) => {
  const token = req.body.token || "";
  const digest = crypto.createHash("sha256").update(token).digest("hex");
  const row = await findActiveToken(digest);
  if (!row) return res.json({ active: false });
  res.json({
    active: true,
    sub: String(row.userId),
    scope: row.scopes,
    exp: row.expiresAt
  });
});
```

The endpoint authenticates the caller and returns minimal data. Dependencies are the application data layer. Expected output is a metadata object. A common error is skipping the caller credential check. Verify locally with a dummy token.

A resource server uses the result:

```javascript
// resource.js — local lab example
async function requireScope(req, res, next) {
  const token = (req.headers.authorization || "").replace(/^Bearer /, "");
  const info = await callIntrospection(token);
  if (!info.active || !info.scope.split(" ").includes("read:profile")) {
    return res.status(401).json({ detail: "Unauthorized" });
  }
  req.userId = info.sub;
  next();
}
```

The middleware checks both the active flag and the required scope. Dependencies are an HTTP client. Expected output is either a 401 or an authenticated request. A common error is trusting the active flag alone. Verify locally with a token lacking the scope.

## 5. Advanced Topics

Distributed introspection needs a shared store or a replicated cache. A resource server in another region may call a remote endpoint, adding latency. A local replica with event-based invalidation reduces the delay but introduces consistency questions. Choose based on the revocation requirement.

Caller credentials deserve rotation. The credential used by a resource server to call introspection is a long-lived secret. Store it in a secret manager and rotate it on a schedule. Restrict each caller to the introspection endpoint.

Introspection response caching is a trade-off. A short cache reduces load but delays revocation. A common pattern caches for a few seconds and publishes invalidation on revoke. Measure the effect before choosing.

Opaque tokens in OAuth 2.0 are common. The authorization server issues them and resource servers introspect them. RFC 7662 defines the endpoint. [[OAuth-2.0-Architecture]] covers the broader flow.

Hybrid designs use both token types. An access token may be a JWT for fast verification, while the refresh token is opaque for revocation. The reverse is also possible. Choose each token type independently based on its requirements.

Compliance frameworks may require immediate revocation. Opaque tokens satisfy this directly. Show a test that revokes a token and confirms introspection reports it inactive.

Research on token formats is mature. Opaque tokens trade local verification for control. The choice is architectural rather than cryptographic. Document the reason so future reviewers understand it.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify introspection behavior locally with dummy tokens. Client keys shown are placeholders for a lab only.

## Design Decisions and Trade-offs

The first decision is token format. An opaque token hides claims and revokes easily but needs a lookup. A JWT verifies locally but exposes claims and revokes with extra state. Choose based on the architecture.

The second decision is store location. A shared database is durable but slower. A cache is fast but adds consistency questions. A replicated store with events balances both. Operate whichever the team can monitor well.

The third decision is introspection protection. Require caller authentication and rate limits. A public introspection endpoint leaks metadata and invites probing.

The fourth decision is caching. A short cache improves performance but delays revocation. No cache gives immediate revocation but adds load. Choose based on sensitivity.

The fifth decision is response content. Return only the fields the resource server needs. An inactive response should contain only the active flag. More data increases leakage if the endpoint is misused.

The final decision is scope checking. Introspection provides the scopes, but the resource server must enforce them. Keep authorization logic in one shared module so every resource server applies the same rules.

## Practical Rules

- Generate opaque tokens with a secure random source of at least 32 bytes.
- Store only a hash of each token.
- Protect the introspection endpoint with caller authentication.
- Rate-limit and log introspection calls.
- Return only `active: false` for invalid tokens.
- Check scopes at the resource server, not only the active flag.
- Keep introspection caches short or invalidate on revocation.
- Delete the record to revoke immediately.

A final rule is to test revocation through introspection. Revoke a token, call introspection, and confirm an inactive response. Then try to use the token at the resource server and confirm rejection. This proves both sides of the design work.

## Operating an Introspection Service

An introspection endpoint is a small service with a large responsibility. Every protected request may depend on it. Treat it as production infrastructure with an owner, monitoring, and a runbook.

Latency is the first operational concern. The endpoint performs a hash and a store lookup, which is fast, but network travel adds time. Place the endpoint close to the resource servers or deploy local readers backed by a replicated store. Measure the ninety-fifth percentile latency under load. A slow introspection call slows every authenticated request in the system.

Availability is the second concern. If introspection is down, resource servers cannot validate tokens. Options include failing closed, which denies all requests, or using a short-lived cached response. A cache improves availability but delays revocation. Choose deliberately and test the behavior during a simulated outage.

Key and credential management is the third concern. The caller credential used by a resource server is a long-lived secret. Store it in a secret manager and rotate it with overlap. Each resource server should have its own credential so one compromise does not affect all callers. Record the caller identity in audit logs.

Store hygiene is the fourth concern. Token records accumulate. Set a time to live on each record that matches the maximum token lifetime. A scheduled cleanup removes expired rows. Monitor the count and alert on unexpected growth. A record that outlives its token is dead weight and a small information leak.

Auditing is the fifth concern. Record the caller identity, a hash of the token, the outcome, and a timestamp for each introspection call. Do not record the token. A high rate of inactive responses from one caller suggests probing or a stale client. A sudden change in call volume may indicate an attack.

Incident response is the sixth concern. If a token leaks, revoke its record immediately. If a caller credential leaks, rotate it and review its introspection history. If the store leaks, revoke all tokens and reissue them. A prepared runbook makes these actions fast and consistent.

Finally, review the endpoint's scope of exposure. It should be reachable only by resource servers, not by end users. Network controls add a layer beyond caller authentication. A public endpoint invites enumeration even when authentication is required. Keep it internal where the architecture allows. Document the network path so a future change does not accidentally expose the endpoint through a public gateway during a migration. Review the endpoint's access list on the same schedule as the caller credentials, since both change when a resource server is added or removed. A stale access rule that allows a decommissioned service to call introspection is a quiet risk that only a scheduled review will catch, so tie it to the credential rotation date and record who approved each change in the access list and why it was needed at the time of the change during a scheduled deployment review held each quarter.

## Summary

Opaque tokens carry no readable meaning, so resource servers resolve them through introspection. This hides claims and makes revocation immediate at the cost of a lookup. Protect the introspection endpoint, hash tokens at rest, and enforce scopes at the resource server. This completes Chapter 4's authentication fundamentals, session management, and token-based authentication notes.

## References

- [RFC 7662: OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF, 2015. Accessed 2026-11-26.
- [RFC 6750: Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750) — IETF, 2012. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519) — IETF, 2015. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Models Documentation](https://docs.djangoproject.com/en/stable/topics/db/models/) — Django Software Foundation. Accessed 2026-11-26.
- [Node.js Crypto Documentation](https://nodejs.org/api/crypto.html) — Node.js project. Accessed 2026-11-26.
