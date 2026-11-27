---
title: Refresh Token Rotation
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - refresh-token
  - rotation
  - replay-detection
  - security
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Refresh Token Rotation

> [!info]+ Key idea
>
> Rotation means every use of a refresh token issues a new refresh token and invalidates the old one. RFC 9700 requires public clients to use refresh tokens that are either sender-constrained or rotated. Rotation turns a stolen token into a detectable event, because a legitimate client and an attacker cannot both present the same token without one of them triggering a reuse alarm.

## 1. Introduction: the longest-lived credential

An access token is deliberately short lived. Ten minutes or less is common. That limit reduces the value of a stolen token, but it creates a usability problem: forcing the user to sign in again every ten minutes would be unacceptable. Refresh tokens solve the problem. A refresh token is a longer-lived credential that a client can exchange for a fresh access token without involving the user.

The trade-off is clear. A refresh token lives longer, travels less often, and is usually stored in the client. If an attacker steals it, the attacker can maintain access for as long as the refresh token remains valid. Rotation addresses this by making each refresh token single use. After the client uses one, the authorization server issues a replacement and marks the original as spent. If the original appears again, the server treats it as evidence of theft.

> [!warning]+ Rotation is detection, not prevention
>
> Rotation does not stop an attacker who steals a refresh token from using it once. It stops repeated use and alerts the system. To prevent first use, bind the token to a key or certificate with DPoP (RFC 9449) or mutual TLS (RFC 8705). See [[29-Sender-Constrained-Tokens-DPoP-mTLS]].

## 2. Refresh tokens in the token lifecycle

```mermaid
flowchart TD
    A["Authorization code exchange"] --> B["Issue access token and refresh token"]
    B --> C["Client calls API with access token"]
    C --> D{"Access token expired"}
    D -->|"No"| C
    D -->|"Yes"| E["Client sends refresh token"]
    E --> F{"Token already used"}
    F -->|"Yes"| G["Reuse detected: revoke token family"]
    F -->|"No"| H["Mark old token spent"]
    H --> I["Issue new access token and new refresh token"]
    I --> C
```

The diagram shows the loop and the decision point that makes rotation useful. The client must store the replacement token immediately and discard the old one. If it crashes between receiving and storing the replacement, it may present the old token again and trigger a false alarm. Implementations therefore write the new token to durable storage before discarding the old value, and they handle a narrow retry window carefully.

## 3. What RFC 9700 requires

RFC 9700 (BCP 240, January 2025) states that refresh tokens issued to public clients must be sender-constrained or rotated. The choice is not optional. A browser application, mobile application, or desktop application that receives a plain, non-rotating refresh token is out of compliance with current guidance.

For confidential clients, rotation is still recommended. A server-side application can protect a refresh token more effectively than a browser, but a leak is possible through backups, logs, or a compromised host. Rotation adds detection at low cost.

The same document recommends that refresh tokens have a limited lifetime and that authorization servers detect and respond to replay. It also discourages indefinite refresh tokens. A practical lifetime for an interactive user session is days or weeks, not years.

## 4. Rotation mechanics in detail

A rotation protocol has five steps.

1. The client sends the refresh token to the token endpoint with `grant_type=refresh_token`. Confidential clients also authenticate. Public clients send their `client_id` and may send a DPoP proof.
2. The authorization server looks up the token record. It checks the client binding, expiry, revocation status, and any sender constraint.
3. The server checks whether the token has already been used. If so, it triggers reuse detection: all tokens in the same family are revoked, and active access tokens derived from the family may be revoked too.
4. If the token is unused, the server marks it as spent and creates a new refresh token in the same family.
5. The server returns a new access token and the new refresh token. The client stores the replacement and discards the old value.

### 4.1 Token families

A family is the chain of refresh tokens that descend from one original issuance. All members share a family identifier. When reuse is detected in any member, the server revokes the whole family. This prevents an attacker who stole an early token from continuing to use a later token that the legitimate client obtained.

Some implementations use a narrower policy: revoke only the presented token and require the user to sign in again. That is safer for the user than revoking other unrelated sessions, but it may leave a stolen later token valid. Family revocation is the stronger choice for high-value applications.

### 4.2 Reuse detection signals

A well-designed authorization server records for each refresh token: the time of first use, the client identifier, the IP address or device fingerprint, and the user agent. If the same token appears again from a different context, the server can treat it as suspicious even if the first use was legitimate. However, the basic rule is simpler: a second presentation of a spent token is reuse, regardless of context.

### 4.3 Race conditions

A client with several worker processes may refresh concurrently. If two workers present the same refresh token at the same moment, one succeeds and the other triggers reuse detection. Solutions include a single refresh coordinator per client, a short grace window in which a just-spent token may be exchanged once more, or an atomic compare-and-swap in the token store. The grace window must be very short, typically seconds, or it weakens detection.

## 5. Security analysis

| Threat | Without rotation | With rotation |
|---|---|---|
| Refresh token stolen once | Attacker has long-term access | Attacker gets one access token, then reuse is visible |
| Refresh token replayed repeatedly | No signal | Second use revokes the family |
| Old token retained in client storage | Still valid | Invalid after replacement |
| Insider reads token from backup | Long-lived access | Detected if the token appears at the endpoint |
| Concurrent workers refresh together | No issue | Possible false reuse alarm without coordination |

Residual risks: a single successful use still grants an access token, and a stolen refresh token bound to no key can be used once by the attacker before the legitimate client notices. Combine rotation with sender constraint when the client can support it, and keep access token lifetimes short so the stolen access token is useful only briefly.

## 6. Practical implementation

### 6.1 Client-side handling in Flask

This example uses Authlib to obtain tokens and a small helper to store the rotating refresh token. Use an encrypted, server-side store in production.

```python
import os
import secrets
from flask import Flask, session
from authlib.integrations.flask_client import OAuth

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SECRET_KEY"]
oauth = OAuth(app)
oauth.register(
    name="lab_as",
    client_id=os.environ["OAUTH_CLIENT_ID"],
    client_secret=os.environ.get("OAUTH_CLIENT_SECRET"),
    server_metadata_url=os.environ["OAUTH_METADATA_URL"],
    client_kwargs={"scope": "offline_access read:profile"},
)


def store_tokens(token: dict) -> None:
    session["access_token"] = token["access_token"]
    if "refresh_token" in token:
        session["refresh_token"] = token["refresh_token"]


def refresh_if_needed() -> str:
    token = oauth.lab_as.fetch_token(
        token_url=os.environ["OAUTH_TOKEN_ENDPOINT"],
        grant_type="refresh_token",
        refresh_token=session["refresh_token"],
        client_id=os.environ["OAUTH_CLIENT_ID"],
    )
    store_tokens(token)
    return token["access_token"]
```

Explanation: `fetch_token` performs the refresh request. The response normally contains a new `refresh_token`; the helper overwrites the stored value. If the server did not return a new refresh token, the client keeps the existing one. The scope `offline_access` is a convention used by many providers to request a refresh token; check the authorization server's documentation for its exact behaviour.

Prerequisites: Python 3.10+, Flask 3.x, Authlib 1.x, and a registered client that permits refresh tokens. Install with `pip install flask authlib`. Store tokens in a database keyed by session in production, not in a cookie. This code is `NOT_TESTED` here.

Common errors: a client that ignores the new refresh token will eventually trigger reuse detection; a client with two processes will race; a confidential client that forgets to authenticate on refresh will receive `invalid_client`.

### 6.2 Authorization server-side rotation logic

The following snippet illustrates the server-side database operation for a refresh token family. It is a teaching example, not a production authorization server. Use a maintained product for real deployments.

```python
from dataclasses import dataclass
import secrets
import time


@dataclass
class RefreshRecord:
    family_id: str
    token_hash: str
    used: bool
    expires_at: int


def rotate_refresh_token(store, presented_hash: str, client_id: str) -> str:
    record = store.lookup(presented_hash)
    if record is None or record.expires_at < int(time.time()):
        raise ValueError("invalid_grant")
    if record.used:
        store.revoke_family(record.family_id)
        raise ValueError("reuse_detected")
    store.mark_used(presented_hash)
    new_token = secrets.token_urlsafe(48)
    store.insert(
        RefreshRecord(
            family_id=record.family_id,
            token_hash=new_token,
            used=False,
            expires_at=int(time.time()) + 30 * 24 * 3600,
        )
    )
    return new_token
```

Explanation: the server stores a hash of each refresh token, never the token itself. `mark_used` and `insert` must run in one transaction so that concurrent requests cannot both succeed. On reuse, `revoke_family` invalidates all descendants. A 30-day lifetime is a lab example; choose a lifetime appropriate to the session policy.

### 6.3 Express client with openid-client

```javascript
import { Issuer } from "openid-client";

const issuer = await Issuer.discover(process.env.OAUTH_ISSUER);
const client = new issuer.Client({
  client_id: process.env.OAUTH_CLIENT_ID,
  client_secret: process.env.OAUTH_CLIENT_SECRET,
  redirect_uris: [process.env.OAUTH_REDIRECT_URI],
});

async function refresh(refreshToken) {
  const tokens = await client.refresh(refreshToken);
  await tokenStore.save(tokens.access_token, tokens.refresh_token);
  return tokens.access_token;
}
```

Explanation: `client.refresh` handles the token request and returns whatever the server issues. The application must persist `tokens.refresh_token`, which may be a new value. Dependencies: Node 20+, `openid-client`. This is `NOT_TESTED` here.

## 7. Advanced considerations

### 7.1 Sender-constrained refresh tokens

A refresh token bound to a client key or certificate cannot be used by an attacker who steals only the token. RFC 9449 DPoP proofs can cover refresh requests, and RFC 8705 certificate-bound tokens can be used on the refresh endpoint. An organisation with high-value sessions should prefer sender constraint over rotation alone, or use both.

### 7.2 Refresh token lifetime and inactivity

Set an absolute lifetime and an inactivity timeout. An absolute lifetime caps how long a stolen token can be useful even if the client keeps refreshing. An inactivity timeout ends sessions that are no longer used. A common pattern is a 30-day absolute lifetime with a 7-day inactivity window. Apply the policy consistently at the authorization server; the client cannot enforce it reliably.

### 7.3 Rotation and offline access

Long-lived offline access, such as a background synchronisation job, is a legitimate use of refresh tokens. In that case the client often runs unattended and cannot prompt the user. Rotation still applies. The operator must monitor for reuse alerts and have a re-enrolment process when a family is revoked.

### 7.4 Logging and alerting

Log rotation events with a token family identifier, a timestamp, the client identifier, and a coarse network location. Do not log the token value or its raw hash in application logs. A reuse event should generate a high-priority alert because it usually means a credential was stolen. Provide a user-facing session history where possible, so the user can revoke devices.

### 7.5 Revocation on logout

Logout should revoke the refresh token and, where supported, the access token. RFC 7009 defines a revocation endpoint. A client that clears only its local cookies leaves the refresh token valid at the server. See [[25-Token-Revocation]].

## 8. Common mistakes and misconceptions

- Ignoring a new refresh token in the token response.
- Storing refresh tokens in browser `localStorage` for a public client.
- Using a non-expiring refresh token.
- Treating rotation as a replacement for sender constraint when the client can support sender constraint.
- Races between worker processes that refresh the same token.
- Storing refresh tokens in plaintext in a database.
- Failing to revoke the whole family after reuse is detected.
- Logging the refresh token for debugging.

## 9. Summary

Rotation makes each refresh token single use. On every refresh, the server issues a replacement and invalidates the original; a second presentation signals theft and revokes the token family. RFC 9700 requires rotation or sender constraint for public clients. Store hashes, handle concurrency, keep lifetimes bounded, log reuse events, and combine rotation with sender-constrained tokens for high-value sessions.

## 9. Background: why rotation became standard

RFC 6749 defined refresh tokens but did not require rotation. Early implementations issued a refresh token that remained valid until it expired or was explicitly revoked. That model was simple and convenient. It also meant that a single theft produced a credential that could be used repeatedly for weeks or months.

Incident reports changed the guidance. Attackers harvested refresh tokens from browser storage, mobile backups, logs, and compromised build agents. Because refresh tokens were long lived, a theft discovered weeks later still had value. Rotation emerged as a practical response: make each token single use, and treat a second presentation as a security event.

RFC 9700 (BCP 240, January 2025) turned this practice into a requirement for public clients and a recommendation for confidential clients. The same document allowed an alternative: sender-constrained refresh tokens. A sender-constrained token is bound to a key or certificate, so possession of the token string alone is not enough. Where the client can support DPoP or mutual TLS, that is a stronger option. Where it cannot, rotation is the fallback.

> [!note]+ Standards status
>
> Rotation and sender constraint are both current under RFC 9700. This note describes rotation because it works for the widest range of clients. Sender constraint is covered in [[29-Sender-Constrained-Tokens-DPoP-mTLS]] and [[15-PKCE]].

## 10. Worked example of refresh token theft

The following scenario uses synthetic identities and a local authorization server.

Setup: a public single-page application receives a refresh token with a 30-day lifetime. The authorization server does not rotate tokens. An attacker obtains the token from a browser profile on a shared machine.

Step 1: the attacker sends the refresh token to the token endpoint and receives a fresh access token. The legitimate user notices nothing.

Step 2: over the next week, the attacker refreshes repeatedly. Each request looks like a normal client refresh. There is no server-side signal that anything is wrong.

Step 3: with rotation enabled, the first attacker refresh invalidates the token held by the legitimate client. When the user returns, the client presents the old token. The server sees a spent token, identifies reuse, and revokes the whole family. Both the user and the attacker lose access.

Step 4: the user signs in again and receives a new family. The attacker's copy is now useless. Security operations receive an alert with the family identifier and timestamps, which supports an investigation.

This example shows both the value and the cost of rotation. The attacker is stopped, but the legitimate session is also terminated. That is the correct trade-off: a detected credential theft should end the affected session. Design the user experience so that re-authentication is straightforward and the reason is explained without exposing technical details.

## 11. Storage and handling rules

Refresh tokens deserve the same care as passwords. The following rules apply to both clients and servers.

Clients should store refresh tokens in a location that is protected from script access and from casual extraction. A server-side session record is best. A secure, HttpOnly cookie is acceptable for some web applications. Browser `localStorage` is a poor choice, because any script running on the origin can read it. Mobile applications should use platform keychain or keystore facilities.

Servers should store only a hash of each refresh token. Use a keyed hash or a slow hash if the token store could leak, because a plain SHA-256 hash of a high-entropy token is not a password hash but still protects against direct reuse if the store is read. Encrypt the store at rest, restrict access, and exclude it from routine backups where possible.

Never place a refresh token in a URL, a log line, an analytics event, or an error message. A refresh token in a URL can leak through history and referrer headers. A refresh token in a log can be read by anyone with log access. Redact the field at the logging layer, not only in one handler.

## 12. Validation checklist for reviewers

1. Are refresh tokens issued only to clients that need offline or long-lived access?
2. Are public clients using rotation or sender constraint, as RFC 9700 requires?
3. Does the server mark a token as spent atomically before issuing the replacement?
4. Does a second presentation of a spent token revoke the family?
5. Are refresh tokens hashed at rest?
6. Are absolute and inactivity lifetimes configured?
7. Does the client persist the replacement token immediately?
8. Is concurrent refresh coordinated within the client?
9. Are client authentication and sender constraints checked on refresh?
10. Are reuse events logged and alerted without recording token values?
11. Does logout revoke the refresh token at the server?
12. Is there a documented recovery path for a user whose family was revoked?

A "no" on items 3 or 4 means rotation is not actually enforced. A "no" on item 7 means the client will generate false reuse alarms.

## 13. Testing rotation in a lab

Run these checks against an isolated authorization server with synthetic users.

- Complete a code exchange and record the refresh token in the test harness. Refresh once and confirm that a new refresh token is returned.
- Present the original token again. Expect reuse detection and revocation of the family.
- Confirm that the replacement token is also invalid after family revocation.
- Confirm that an access token issued before the reuse event is rejected or accepted only for a short grace period, according to policy.
- Refresh from two processes at the same time. Expect one success and, without coordination, one reuse alarm. Add coordination and repeat.
- Wait past the absolute lifetime and attempt a refresh. Expect rejection.
- Attempt a refresh with a different client identifier. Expect rejection because the token is bound to one client.
- Attempt a refresh with a DPoP proof from a different key. Expect rejection when sender constraint is enabled.

Record status codes and event categories only. Do not copy tokens into reports. These are `NOT_TESTED` procedures here; run them in [[Local-Authorization-Server-Lab]].

## 14. Operational considerations

Rotation creates a new class of support incident: a legitimate user whose family was revoked because of a race or a stale device. Provide a clear re-authentication path and avoid locking the account. Revoke tokens, not user accounts.

Monitor the ratio of reuse events to successful refreshes. A low but nonzero rate usually indicates client bugs such as stale tokens in old app versions. A sudden spike suggests a credential leak. Correlate reuse events with client version, device type, and network location.

Plan key and secret rotation for the authorization server itself. If the server encrypts its token store with a key that changes, it must still be able to read existing records. Use envelope encryption or a key version field so that old records remain accessible during migration.

## 15. Relationship to the token lifecycle

Rotation is one stage of the token lifecycle. The earlier stages are authorization request, code issuance, and code exchange. The later stages are API use, expiry, and revocation. Rotation sits at the boundary between access token expiry and continued access.

```mermaid
flowchart TD
    A["Code exchange issues refresh token"] --> B["Access token used at API"]
    B --> C["Access token expires"]
    C --> D["Refresh with rotation"]
    D --> E{"Reuse detected"}
    E -->|"Yes"| F["Revoke family and alert"]
    E -->|"No"| G["New access and refresh tokens"]
    G --> B
    G --> H["Logout or expiry revokes final token"]
```

The diagram shows that rotation is part of a loop that ends only at revocation or expiry. Related lifecycle controls are in [[11-Token-Lifecycle]], [[25-Token-Revocation]], and [[40-Refresh-Token-Handling]].

## 16. Threat model and residual risk

Spoofing: an attacker presenting a stolen refresh token is detected by rotation or sender constraint. Tampering: a modified token value fails lookup. Repudiation: log rotation and reuse events with token digests and family identifiers. Information disclosure: a refresh token in browser storage or a log is a long-lived credential leak. Denial of service: an attacker replaying a spent token may revoke a legitimate family; rate limit and monitor. Elevation of privilege: a refresh request that broadens scope must be rejected by policy.

Residual risk: rotation detects theft after the first use. Sender constraint prevents first use where the client supports it. A grace window for concurrent workers weakens detection and must be very short.

## 17. Decision record

```yaml
rotation: required
sender_constraint: dpop_when_available
family_revocation_on_reuse: true
absolute_lifetime_days: 30
inactivity_timeout_days: 7
concurrency_strategy: per_session_lock
grace_window_seconds: 5
log_token_value: false
```

Explanation: the values are a lab baseline. Choose from session risk. Longer lifetimes increase theft value; shorter ones increase re-authentication. Document the reason for each value.

## 18. Migration to rotation

Enable rotation in three phases. First, update the server to accept existing tokens and issue replacements on refresh. Second, update the client to persist the replacement immediately. Third, enable reuse detection and family revocation once all clients have deployed the change. Enabling reuse detection too early causes false revocations.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework, Section 6](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [RFC 9449 — OAuth 2.0 Demonstrating Proof of Possession (DPoP)](https://www.rfc-editor.org/rfc/rfc9449) — IETF. Accessed 2026-11-27.
- [RFC 8705 — OAuth 2.0 Mutual-TLS Client Authentication and Certificate-Bound Access Tokens](https://www.rfc-editor.org/rfc/rfc8705) — IETF. Accessed 2026-11-27.
- [RFC 7009 — OAuth 2.0 Token Revocation](https://www.rfc-editor.org/rfc/rfc7009) — IETF. Accessed 2026-11-27.
- [Authlib Documentation](https://docs.authlib.org/en/latest/) — Authlib project. Accessed 2026-11-27.
- [openid-client Documentation](https://github.com/panva/openid-client) — Panva and contributors. Accessed 2026-11-27.
