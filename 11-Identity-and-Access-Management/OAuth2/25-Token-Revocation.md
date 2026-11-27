---
title: Token Revocation
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - revocation
  - logout
  - token-lifecycle
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Token Revocation

> [!info]+ Key idea
>
> Revocation ends a token's validity before its normal expiry. RFC 7009 defines an endpoint where a client asks the authorization server to revoke an access token or refresh token. Revocation is easy for opaque tokens and hard for self-contained JWTs, which is one reason access tokens should be short lived.

## 1. Introduction: why early termination matters

Every token has a planned end. An access token expires after minutes; a refresh token may last days. Planned expiry limits the damage from theft, but it is too slow for many real events. A user logs out on a shared computer. An administrator disables an account after a termination. A device is lost. A refresh token family shows signs of reuse. In each case the organisation needs to end access immediately, not wait for a clock.

Revocation is the mechanism for immediate termination. The client or an administrator tells the authorization server that a token must no longer be accepted. For opaque tokens, the server deletes or marks a record and the change takes effect at the next introspection call. For self-contained JWTs, there is no record to delete unless the system maintains an explicit deny list, so revocation is harder.

The practical consequence is a design rule. Use short-lived access tokens and treat revocation of refresh tokens as the main control. When an access token must be revoked immediately, use a deny list or an API gateway that checks token status on every request. Do not assume that a JWT can be unissued.

> [!important]+ Revocation is not deletion of evidence
>
> A revoked token still appears in logs. That is useful for investigation. Revocation changes whether the token is accepted; it does not erase the fact that the token was issued and used.

## 2. The RFC 7009 endpoint

RFC 7009 defines a revocation endpoint. The client sends a POST request with the token in a form field and authenticates itself using the same methods as the token endpoint. The server returns HTTP 200 with an empty body on success. It returns an error such as `invalid_client` or `unsupported_token_type` on failure.

```http
POST /revoke HTTP/1.1
Host: as.example.test
Authorization: Basic bGFiLXdlYi1jbGllbnQ6c2VjcmV0LXZhbHVlLWZyb20tc2VjcmV0LXN0b3Jl
Content-Type: application/x-www-form-urlencoded

token=8xLOxBtZp8
&token_type_hint=refresh_token
```

Explanation of the fields:

- `token` is the value to revoke. For a confidential client this may be an access token or a refresh token. A public client may revoke only tokens issued to it.
- `token_type_hint` is optional. It helps the server find the token in different stores. The server must not treat the hint as authoritative; it looks up the actual token.
- Client authentication follows the registered method. Public clients send `client_id` and rely on PKCE-era bindings rather than a secret.

The endpoint's location is published in Authorization Server Metadata (RFC 8414) as `revocation_endpoint`. A client library reads the metadata instead of requiring a hardcoded URL.

## 3. Token lifecycle perspective

```mermaid
flowchart TD
    A["Authorization code exchange"] --> B["Access token and refresh token issued"]
    B --> C["API access with access token"]
    C --> D{"Normal expiry or explicit revocation"}
    D -->|"Expiry"| E["Access token no longer accepted"]
    D -->|"Revocation request"| F["Server marks token or family invalid"]
    E --> G["Refresh token used for a new access token"]
    F --> H{"Token type"}
    H -->|"Opaque"| I["Introspection returns active false"]
    H -->|"JWT"| J["Deny list or gateway check required"]
    G --> K["Rotation and reuse detection"]
```

The diagram shows the two paths. An opaque token can be invalidated centrally and the effect is immediate because the resource server asks the authorization server. A JWT is verified locally, so a central change has no effect unless the resource server consults something. Explain this to learners carefully, because it is the core reason JWT revocation is described as hard.

## 4. Revoking different token types

### 4.1 Refresh tokens

Refresh tokens are the most valuable revocation target. They live longest and can produce new access tokens. A logout should always revoke the refresh token at the server. Rotation systems additionally revoke the entire token family when reuse is detected. See [[24-Refresh-Token-Rotation]].

### 4.2 Opaque access tokens

An opaque access token is a random string with a server-side record. The resource server calls the introspection endpoint (RFC 7662) and receives `active: false` after revocation. Introspection responses may be cached, so the cache time-to-live bounds how quickly revocation takes effect. Keep that cache short for high-value APIs.

### 4.3 JWT access tokens

A signed JWT is self-contained. The resource server verifies the signature and claims locally. Revoking it requires an additional mechanism:

- a deny list keyed by `jti` or a token hash, checked on every request;
- an API gateway that performs introspection or a status lookup before forwarding;
- very short access token lifetimes, so revocation is unnecessary for most incidents.

A deny list reintroduces the central dependency that self-contained tokens were meant to avoid. It also grows with the number of revoked tokens. Expire deny-list entries when the corresponding token would have expired naturally.

### 4.4 Device and session revocation

Some authorization servers support revoking all tokens for a client or a user session. This is more useful than revoking individual tokens during an incident. Check product support before assuming it exists. An administrator who disables a user account should trigger token revocation through the identity provider's lifecycle workflow, which is described in `11-Identity-and-Access-Management/IAM-Fundamentals/`.

## 5. Security analysis

| Threat | Without revocation | With revocation |
|---|---|---|
| User logs out on shared device | Tokens remain valid until expiry | Refresh token invalidated immediately |
| Employee offboarded | Access continues until expiry | Session tokens revoked |
| Refresh token theft detected | Attacker keeps refreshing | Family revoked |
| Device lost | Long-lived token remains usable | Device session revoked |
| Malicious client removed from tenant | Existing tokens keep working | Client tokens revoked |

Residual risks: a stolen JWT remains usable at APIs that do not check a deny list; introspection caches delay propagation; a client that never calls the revocation endpoint leaves tokens alive. Revocation is therefore a control in a layered design, not a replacement for short lifetimes and sender constraints.

## 6. Practical implementation

### 6.1 Flask client revocation with Authlib

```python
import os
from flask import Flask, session
from authlib.integrations.flask_client import OAuth

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SECRET_KEY"]
oauth = OAuth(app)
oauth.register(
    name="lab_as",
    client_id=os.environ["OAUTH_CLIENT_ID"],
    client_secret=os.environ["OAUTH_CLIENT_SECRET"],
    server_metadata_url=os.environ["OAUTH_METADATA_URL"],
)


def logout() -> None:
    token = session.get("token") or {}
    refresh_token = token.get("refresh_token")
    if refresh_token:
        oauth.lab_as.revoke_token(
            token=refresh_token, token_type_hint="refresh_token"
        )
    session.clear()
```

Explanation: `revoke_token` sends a request to the revocation endpoint from metadata and authenticates with the registered method. The local session is cleared only after the server call. If the revocation call fails, log the error and clear the session anyway, then add the token to a retry queue for operations. Never leave a user logged in locally because the server was unreachable.

Prerequisites: Python 3.10+, Flask 3.x, Authlib 1.x, and a server that advertises a revocation endpoint. Install with `pip install flask authlib`. This code is `NOT_TESTED` here.

### 6.2 Django logout view

```python
import os
from django.http import HttpResponse
from authlib.integrations.django_client import OAuth

oauth = OAuth()
oauth.register(
    name="lab_as",
    client_id=os.environ["OAUTH_CLIENT_ID"],
    client_secret=os.environ["OAUTH_CLIENT_SECRET"],
    server_metadata_url=os.environ["OAUTH_METADATA_URL"],
)


def logout(request):
    refresh_token = request.session.pop("refresh_token", None)
    if refresh_token:
        oauth.lab_as.revoke_token(
            request, token=refresh_token, token_type_hint="refresh_token"
        )
    request.session.flush()
    return HttpResponse("Logged out")
```

Explanation: `session.flush` removes all session data and rotates the session key. The refresh token is removed before the network call so that a failure does not leave a reusable value in the session. A production implementation should handle network exceptions and record a revocation failure metric.

### 6.3 Express with openid-client

```javascript
import { Issuer } from "openid-client";

const issuer = await Issuer.discover(process.env.OAUTH_ISSUER);
const client = new issuer.Client({
  client_id: process.env.OAUTH_CLIENT_ID,
  client_secret: process.env.OAUTH_CLIENT_SECRET,
});

async function revokeRefresh(refreshToken) {
  await client.revoke(refreshToken, "refresh_token");
}
```

Explanation: `client.revoke` uses the metadata-discovered endpoint and the configured authentication method. Dependencies: Node 20+, `openid-client`. Install with `npm install openid-client`. Keep credentials in environment variables.

### 6.4 JWT deny list in a gateway

```python
import hashlib
import os
import time
from jwt import PyJWTError

DENY_TTL = 15 * 60


def deny_token(token: str, store) -> None:
    digest = hashlib.sha256(token.encode("utf-8")).hexdigest()
    store.setex(f"deny:{digest}", DENY_TTL, "1")


def is_denied(token: str, store) -> bool:
    digest = hashlib.sha256(token.encode("utf-8")).hexdigest()
    return store.exists(f"deny:{digest}") == 1
```

Explanation: only a hash of the token is stored, which reduces the impact of a deny-list leak. The entry expires after the maximum access token lifetime, so the list does not grow forever. Call `is_denied` after signature validation and before authorisation. This snippet is a lab pattern; a production gateway should use a maintained plugin or module.

## 7. Advanced considerations

### 7.1 Propagation delay

Revocation of an opaque token takes effect at the next introspection call. If the resource server caches introspection results for five minutes, revocation may take five minutes to propagate. Choose the cache lifetime from the sensitivity of the API. A payment API might use no cache; a read-only reporting API might use one minute.

JWT deny lists have a similar propagation issue if the gateway caches decisions. Keep deny-list checks local to each API instance or distribute them through a low-latency store.

### 7.2 Revocation and logout protocols

OAuth 2.0 does not define single logout. OpenID Connect defines RP-initiated logout and front-channel or back-channel logout, which end the browser session at the provider. Token revocation is a separate action. A complete logout ends the application session, asks the provider to end its session, and revokes the refresh token. See the OpenID Connect notes in `11-Identity-and-Access-Management/OpenID-Connect/`.

### 7.3 Revoke versus rotate

Rotation invalidates a refresh token as a side effect of normal use. Revocation is explicit. Both are needed. Rotation detects theft; revocation ends sessions on logout and incidents. A client that only rotates but never revokes on logout leaves valid tokens behind.

### 7.4 Authorization server hardening

The revocation endpoint accepts a token from a client. A permissive server could let one client revoke another client's tokens. Enforce that the authenticated client owns the token, or that an administrator credential is present for administrative revocation. Rate-limit the endpoint to prevent enumeration of token values. Return the same success response for an unknown token and a revoked token, so an attacker cannot use the endpoint to test token validity.

### 7.5 Incident response

When a token leak is reported, revoke the refresh token family first, then the access tokens if the token format allows it. Rotate the client credential if the leak may include it. Review logs for use of the token before revocation. Update the deny list with a hash of the token if the API uses JWTs. Record the timeline in the incident log without copying the token value.

## 8. Common mistakes and misconceptions

- Clearing local cookies and assuming the server-side token is gone.
- Revoking only the access token while leaving the refresh token valid.
- Assuming a JWT can be revoked by deleting a server-side record.
- Caching introspection results for longer than the token lifetime.
- Returning different errors for an unknown token and a valid token, creating an oracle.
- Logging the token value in the revocation handler.
- Calling revocation only on the happy path, not on error or account disablement.
- Believing that revocation fixes a token that was already stolen and used at an API that does not check status.

## 9. Summary

Revocation ends token validity before expiry. Use RFC 7009 on logout, account disablement, and suspected theft. Opaque tokens revoke cleanly through server state and introspection; JWTs need short lifetimes, a deny list, or gateway checks. Revoke refresh token families first, keep introspection caches short, enforce ownership at the endpoint, and never log token values.

## 10. How revocation guidance evolved

RFC 6749 gave authorization servers a way to issue tokens but no standard way to take them back. Products solved this in incompatible ways. Some offered an administrative API; others relied on deleting a user from a directory and hoping tokens expired soon. Self-contained JWTs made the problem worse, because there was no central record to remove.

RFC 7009 was published to define a common revocation endpoint. It deliberately kept the response simple and allowed servers to support revocation of access tokens, refresh tokens, or both. RFC 7662 added introspection, which let a resource server ask about a token's current state. Together these two specifications made central revocation possible for opaque tokens.

RFC 9700 (BCP 240, January 2025) placed revocation in the wider security picture. It recommends short access token lifetimes, refresh token rotation or sender constraint for public clients, and revocation when a session ends. The current view is that revocation is one control among several, not a substitute for short lifetimes. A learner should resist the temptation to solve token theft only with revocation; by the time revocation happens, the token may already have been used.

> [!note]+ Version awareness
>
> Older tutorials often say that JWTs cannot be revoked. That was true of early designs but is no longer the whole story. A deny list or an introspecting gateway can revoke a JWT. The cost is an additional state dependency, which is why short lifetimes remain the first recommendation.

## 11. Worked example of an offboarding failure

The following lab scenario shows why revocation belongs in the identity lifecycle.

Setup: an employee uses a client application with a 60-day refresh token and a one-hour access token. The administrator disables the employee's account in the directory but does not revoke OAuth tokens.

Step 1: the account is disabled. Interactive sign-in now fails, because the directory rejects the credential.

Step 2: the client presents its refresh token. The authorization server checks the refresh token record, which is still valid, and issues a new access token. If the server does not re-check account status on refresh, access continues for up to 60 days.

Step 3: the resource server accepts the access token because its signature, audience, and expiry are correct. It has no way to know that the user was disabled.

Step 4: the organisation adds a lifecycle hook that revokes all refresh tokens when an account is disabled, and shortens refresh token lifetime. A later offboarding test confirms that the next refresh fails and the user loses access within minutes.

Detection in a lab: attempt a refresh after disabling a synthetic account and observe whether a token is issued. A successful refresh is a finding. Repeat the test after configuring the lifecycle hook.

## 12. Storage and logging rules

A revocation system handles token values that are still sensitive until they are revoked. Apply the following rules.

Store token hashes rather than raw values in deny lists and revocation records. Use a stable digest so that the same token produces the same entry. Expire entries when the token would have expired, so the store does not grow without bound.

Never write a token value to an application log, an audit event, or a monitoring trace. Log a token identifier or digest instead. If the authorization server assigns a `jti` claim, use its hash as the correlation key. If it does not, compute a digest of the token itself.

Record revocation events with the client identifier, token type, reason code, and time. Reason codes such as `logout`, `user_disabled`, `reuse_detected`, and `admin_action` are useful for analysis. Do not record the user's full identity in a shared log if privacy policy forbids it.

Protect the revocation endpoint with client authentication and rate limiting. An unauthenticated endpoint could be used to deny service by revoking guessed tokens, or as an oracle to test whether a token is valid.

## 13. Validation checklist for reviewers

1. Does logout call the revocation endpoint for the refresh token?
2. Does account disablement revoke tokens through a lifecycle hook?
3. Are access token lifetimes short enough that un-revocable JWTs are low risk?
4. Does the resource server check a deny list or introspection for high-value operations?
5. Are introspection caches shorter than the remaining token lifetime?
6. Are only token hashes stored in deny lists?
7. Does the revocation endpoint require client authentication?
8. Does the server verify that the client owns the token?
9. Are unknown tokens and revoked tokens treated identically in the response?
10. Are revocation failures logged and retried?
11. Does refresh token reuse revoke the whole family?
12. Is there a documented incident procedure for token leakage?

Items 1, 3, and 11 are the highest priority. A design that passes all three has a reasonable baseline even if some advanced features are missing.

## 14. Testing revocation in a lab

Use only synthetic users and a local authorization server.

- Obtain a refresh token, call the revocation endpoint, then attempt a refresh. Expect failure.
- Call the revocation endpoint twice for the same token. Expect the same successful response both times.
- Call the revocation endpoint with a random token string. Expect a response that does not reveal whether the token existed.
- Revoke a token while authenticated as a different client. Expect rejection.
- For an opaque access token, revoke it and confirm that introspection returns `active: false`.
- For a JWT, add its digest to a deny list and confirm that the API rejects it after signature validation.
- Let a deny-list entry expire and confirm that an expired token is still rejected by the normal expiry check.
- Disable a synthetic account and attempt a refresh. Confirm failure after the lifecycle hook is configured.

Record the HTTP status, error category, and whether a token was issued. These are `NOT_TESTED` procedures here; run them in [[Token-Validation-Lab]] or [[Local-Authorization-Server-Lab]].

## 15. Relationship to the wider token lifecycle

Revocation is the last control in the token lifecycle, but its design starts at issuance. The lifetime chosen when a token is created determines how important revocation is. A five-minute access token needs little revocation support. A thirty-day refresh token needs strong revocation and reuse detection.

```mermaid
flowchart TD
    A["Token issuance with lifetime"] --> B["API use"]
    B --> C["Refresh or continued use"]
    C --> D["Normal expiry"]
    C --> E["Explicit revocation"]
    E --> F["Opaque token state updated"]
    E --> G["JWT deny list or gateway check"]
    F --> H["Introspection reports inactive"]
    G --> H
    D --> H
    H --> I["Session ended and event logged"]
```

The diagram ties issuance, expiry, and revocation together. Related controls are in [[11-Token-Lifecycle]], [[33-Token-Introspection]], [[24-Refresh-Token-Rotation]], and [[30-RFC-9700-OAuth-Security-BCP]].

## 16. Logout and session termination in detail

Logout is the most common trigger for revocation. A complete logout has three parts, and skipping any one of them leaves a usable credential behind.

The first part is the application session. The client clears its local cookie or session record. This ends the user's experience of being signed in, but it does not affect any token the client previously stored. An attacker with the token can still call the API.

The second part is the provider session. In OpenID Connect, RP-initiated logout can ask the provider to end its browser session so that the user is not silently signed back in on the next login. That mechanism is described in the OpenID Connect notes. It does not revoke OAuth tokens by itself.

The third part is token revocation. The client calls the revocation endpoint for the refresh token, because that is the credential that can mint new access tokens. If refresh token rotation is enabled, the client should also revoke the whole family where the server supports it. Access tokens are revoked only when the server supports it and the API checks status; otherwise the client relies on short lifetime.

A logout that clears only local state is a cosmetic logout. It looks correct to the user and leaves the security problem intact. Reviewers should test logout by capturing a refresh token before logout and attempting to use it afterwards. If the refresh succeeds, the logout is incomplete.

> [!note]+ Availability trade-off
>
> If the revocation endpoint is unreachable, the client should still clear the local session and queue the revocation for retry. Leaving the user logged in because the network failed is worse than a short delay in server-side revocation.

## 17. Threat model of revocation

Spoofing: an attacker uses a revoked token at an API that does not check status. Tampering: a modified token fails validation. Repudiation: log revocation events with token digests and reason codes. Information disclosure: a token in a revocation log exposes a credential. Denial of service: an unauthenticated revocation endpoint could be abused; require client authentication and rate limit. Elevation of privilege: a client that can revoke another client's tokens causes denial of service.

Residual risk: a stolen JWT remains usable at APIs that validate locally without a deny list. Short lifetimes bound the window.

## 18. Decision record

```yaml
revocation_endpoint: from metadata
logout_revokes_refresh: true
jwt_strategy: short_lifetime_plus_deny_list
deny_list_key: token_digest_hash
cache_ttl_seconds: 30
uniform_inactive_response: true
log_token_value: false
```

Explanation: the record makes the policy reviewable. A change to any field requires review. See [[30-RFC-9700-OAuth-Security-BCP]].

## 19. Migration to complete logout

Inventory every logout path and confirm each revokes the refresh token server-side. Add a test that captures a refresh token, performs logout, and attempts a refresh. A success is a finding. Queue revocation for retry when the endpoint is unreachable, and clear the local session regardless.

## References

- [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009) — IETF. Accessed 2026-11-27.
- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 7662 — OAuth 2.0 Token Introspection](https://www.rfc-editor.org/rfc/rfc7662) — IETF. Accessed 2026-11-27.
- [RFC 8414 — OAuth 2.0 Authorization Server Metadata](https://www.rfc-editor.org/rfc/rfc8414) — IETF. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [Authlib Documentation](https://docs.authlib.org/en/latest/) — Authlib project. Accessed 2026-11-27.
- [openid-client Documentation](https://github.com/panva/openid-client) — Panva and contributors. Accessed 2026-11-27.
