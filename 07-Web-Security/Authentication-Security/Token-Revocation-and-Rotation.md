---
title: Token Revocation and Rotation
aliases:
  - Token Rotation
  - JWT Revocation
tags:
  - web-security
  - authentication
  - tokens
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Token Revocation and Rotation

> [!info]+ Key idea
>
> Stateless tokens cannot be revoked without external state. Use short lifetimes, deny lists, or version claims to stop them. Rotate refresh tokens on every use and detect replay.

## 1. Fundamentals

Revocation ends a token's validity before its natural expiry. Rotation replaces a token with a new one. Both mechanisms limit the damage from theft and support logout and incident response.

Stateful session identifiers are easy to revoke: delete the record. Stateless tokens are different. A verifier checks a signature and claims, not a stored record. There is nothing to delete. To revoke a self-contained token, the verifier must consult some external state, which weakens the scalability advantage. [[Stateless-and-Stateful-Authentication]] compares the designs.

Three approaches solve this problem. Short token lifetimes limit the window in which a stolen token works. A deny list records revoked token identifiers until they expire. A version claim on the user lets the verifier reject all tokens issued before a change. Each approach trades a lookup or a delay for revocation capability.

Rotation applies mainly to refresh tokens. Each time a refresh token is used, the server issues a new one and invalidates the old. A stolen token stops working as soon as the legitimate client uses its copy. If the attacker uses the stolen token first, the legitimate client's attempt reveals the theft. This is replay detection. [[Access-and-Refresh-Tokens]] introduces the two-token pattern.

Refresh token families strengthen detection. Each token belongs to a family with a shared identifier. When a token is rotated, the new token stays in the family. Reuse of any old token in the family causes the server to revoke the whole family. This stops an attacker who copied several tokens from one device.

Access tokens are usually not rotated. They are short-lived and verified on many services. Rotating them would require a shared state that defeats their purpose. Instead, the refresh token is rotated and a new access token is issued.

Revocation events include logout, password change, account disable, administrator action, and detected replay. Each event must reach every verifier. A distributed system needs a propagation mechanism or a central check. [[Session-Revocation-and-Monitoring]] covers the general monitoring design.

A helpful analogy is a ticket with a serial number. A short-lived ticket expires at closing time. A deny list is a list of cancelled serial numbers at the gate. A version system is like numbering all tickets by season and refusing old seasons. Rotation is exchanging your ticket each time you enter so a copied ticket becomes stale.

## 2. Architecture and Technical Internals

The following diagram shows refresh rotation with replay detection.

```mermaid
flowchart TD
  A["Refresh token presented"] --> B["Hash and look up record"]
  B --> C{"Token active"}
  C -->|No| D["Check if already rotated"]
  D --> E{"Family known"}
  E -->|Yes| F["Revoke family and alert"]
  E -->|No| G["Reject token"]
  C -->|Yes| H["Mark token rotated"]
  H --> I["Issue new access and refresh tokens"]
  I --> J["Store new record in same family"]
```

When a token is presented, the server looks up its hash. If the record is no longer active, the server checks whether it was rotated. A rotated token presented again is a replay, so the family is revoked. An unknown token is simply rejected.

The refresh record holds a token hash, a user identifier, a family identifier, an expiry time, and a state such as active, rotated, or revoked. Storing a hash protects the store. A SHA-256 digest of a high-entropy token is sufficient.

Access token revocation with a deny list uses a `jti` claim. The verifier hashes the identifier and checks the list. The list holds entries until the token's expiry, then it is pruned. A fast store is required because the check is on every request. [[JWT-Claims]] explains the identifier claim.

Version-based revocation stores an integer on the user account. Each access token carries the version at issuance. Verification compares the claim with current user state. Incrementing the version revokes all tokens. This adds a user lookup but is simple and reliable.

Rotation must be atomic. Two requests using the same refresh token may arrive together. A conditional update that marks the token rotated only if it was active prevents both from succeeding. In Redis, a Lua script performs this in one step. In SQL, an update with a condition on the state column works.

Propagation to verifiers matters. A deny list in one service does not help another. Use a shared store or publish revocation events. Each verifier checks the shared source. [[Distributed-Session-Storage]] covers store design.

Grace periods have different rules for access and refresh tokens. For access tokens, a short revocation delay may be acceptable. For refresh tokens, rotation should be immediate. A grace window on refresh rotation creates a chance that two parties both use a token successfully.

> [!important]+ Rotation is not encryption
>
> Rotating a token changes the credential, not the data inside it. A new access token still carries claims that must be verified. Do not treat rotation as a substitute for signature checks.

## 3. Security Analysis

Token theft is the threat addressed by rotation and revocation. A stolen access token works until expiry. A stolen refresh token works until rotation or revocation. Short lifetimes and rotation together limit the total exposure window.

Replay detection can produce false positives. A client that retries a refresh after a network failure presents the old token again. If the server treats this as theft, it revokes the family and logs out the legitimate user. Use a small grace window and record a replacement token so a retry returns the new token instead of triggering an alert.

Deny list growth is a practical concern. A list that stores every revoked token grows until pruning. Short access token lifetimes keep the retention window small. Monitor the list size and alert on unexpected growth.

Version claims require a user lookup on every request, which adds latency and a dependency. If the user store is unavailable, token verification may fail. Decide the failure behavior and test it. A hybrid design checks the version only for sensitive actions.

Propagation gaps leave revoked tokens valid. An API gateway, a WebSocket server, and a background worker may each verify tokens independently. Inventory every verifier and confirm it checks the revocation source. A single service that ignores it undermines the design.

Denial of service through revocation is possible. An attacker who can force repeated revocations may log out a victim continuously. Rate-limit the events that trigger revocation and prefer step-up authentication when confidence is moderate.

Secret exposure in the store is a concern. A refresh token store that holds raw tokens becomes a credential store. Hash tokens at rest and limit access. [[Token-Theft-and-Storage]] covers storage options.

The table below compares revocation approaches.

| Approach | Lookup needed | Revocation speed | Cost |
|---|---|---|---|
| Short lifetime | None | Delayed until expiry | More refreshes |
| Deny list | Fast store | Immediate | List growth |
| Version claim | User store | Immediate | Lookup latency |
| Refresh rotation | Refresh store | Immediate for refresh | Rotation logic |

Detection includes logging every refresh, rotation, replay, and revocation with hashed tokens and family identifiers. Alert on a replay event, which is a strong theft signal. Alert on a spike in revocations.

Impact analysis is direct. A stolen refresh token without rotation gives prolonged access. A revoked access token that remains valid gives continued access after logout. Both are serious flaws that these mechanisms address.

Limitations matter. Revocation cannot detect a stolen token used from the victim's normal context. It does not fix authorization bugs. It does not protect a token sent over plain HTTP. Layer it with other controls.

## 4. Practical Implementation

Examples use localhost and dummy data.

### Django

Simple JWT supports blacklisting after rotation.

```python
# settings.py — local lab configuration
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": {"minutes": 10},
    "REFRESH_TOKEN_LIFETIME": {"days": 1},
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
}
INSTALLED_APPS += ["rest_framework_simplejwt.token_blacklist"]
```

Rotation issues a new refresh token and blacklists the old one. Dependencies are installed with `pip install djangorestframework-simplejwt`. Expected behavior is that an old refresh token is rejected after use. A common error is enabling rotation without the blacklist app. Verify locally with two sequential refresh calls.

Version-based revocation can use the user model:

```python
# revoke.py — local lab example
def revoke_all_tokens(user):
    user.token_version += 1
    user.save(update_fields=["token_version"])
```

Incrementing the version invalidates all tokens carrying an older value. Dependencies are Django. Expected behavior is that existing access tokens fail a version check. A common error is omitting the version check in the verifier. Verify locally with a custom authentication class that compares the claim.

### Express.js

Redis supports atomic rotation with a Lua script.

```javascript
// rotate.js — local lab example
const crypto = require("crypto");
const Redis = require("ioredis");
const redis = new Redis();

function hashToken(t) {
  return crypto.createHash("sha256").update(t).digest("hex");
}

async function rotateRefresh(token) {
  const key = "refresh:" + hashToken(token);
  const next = crypto.randomBytes(32).toString("hex");
  const nextKey = "refresh:" + hashToken(next);
  const ok = await redis.eval(
    "if redis.call('GET', KEYS[1]) == 'active' then " +
    "redis.call('SET', KEYS[1], 'rotated') and " +
    "redis.call('SET', KEYS[2], ARGV[1]) and return 1 else return 0 end",
    2, key, nextKey, "active"
  );
  return ok ? next : null;
}
```

The script marks the old token rotated and stores the new one atomically. Dependencies are installed with `npm install ioredis`. Expected output is the new token or null. A common error is performing these steps as separate commands, which races. Verify locally with parallel calls.

A deny list check for access tokens:

```javascript
// deny.js — local lab example
async function isRevoked(jti) {
  const hit = await redis.get("deny:" + jti);
  return hit !== null;
}
```

The verifier calls this after signature validation. Dependencies are Redis. Expected output is a boolean. A common error is checking the deny list before verifying the signature, which wastes store lookups. Verify locally by adding an entry and confirming rejection.

The vulnerable pattern never rotates:

```javascript
// VULNERABLE — do not use
function refresh(oldToken) {
  return issueAccessFromRecord(oldToken);
}
```

A stolen token remains valid indefinitely. The rotation logic above replaces it.

## 5. Advanced Topics

Refresh token families deserve a concrete design. The record for each token includes a family identifier. When reuse is detected, find all records with that family and mark them revoked. Publish an event so verifiers drop cached state. Alert with the family identifier so responders can correlate.

Grace windows for retries need careful design. When a token is rotated, store the replacement token hash with a short expiry. If the old token appears again within the window, return the replacement instead of revoking. Outside the window, treat reuse as theft. This balances reliability and security.

Proof-of-possession tokens reduce the value of theft. Mutual TLS and DPoP bind a token to a key. A stolen token cannot be used without the key. These designs complement rotation but add client complexity. [[Bearer-Tokens]] introduces the concept.

Key rotation interacts with token revocation. When a signing key is retired, all tokens signed with it must be rejected. This is a form of mass revocation. Keep key identifiers in logs so responders can see which key a token used.

Compliance frameworks may require immediate revocation on logout. A deny list or version claim satisfies this. Show a test that logs out and confirms rejection at every verifier. Short lifetimes alone may not satisfy a strict requirement.

Research on token revocation focuses on reducing the lookup cost. Cryptographic accumulators and short-lived tokens are active topics. For practical systems, short lifetimes plus a small deny list remain the standard approach.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify Lua script behavior locally against a test Redis instance. Do not use the lab keys in production.

## Design Decisions and Trade-offs

The first decision is access token lifetime. A short lifetime reduces the need for revocation. Ten minutes is common. A longer lifetime increases the value of a stolen token and the size of any deny list.

The second decision is revocation mechanism. A deny list gives precise control but adds a per-request lookup. A version claim gives bulk revocation with a user lookup. Short lifetimes avoid both but accept a delay. Choose based on the response requirement.

The third decision is rotation policy. Rotate refresh tokens on every use. This gives strong replay detection but needs careful concurrency handling. Not rotating simplifies the client but leaves a stolen token valid.

The fourth decision is replay response. Strict revocation on reuse can log out a legitimate user after a network retry. A grace window with a replacement token reduces false positives. Document the window and test it.

The fifth decision is propagation. A shared store is simple but adds a dependency. Events but require reliable delivery. Use whichever the system already supports well, and test across all verifiers.

The final decision is logging. Record rotation, replay, and revocation with hashed tokens and family identifiers. Do not log raw tokens. A replay event should always produce an alert.

## Practical Rules

- Keep access tokens short-lived.
- Rotate refresh tokens on every use.
- Hash refresh tokens in the store.
- Use atomic operations for rotation.
- Revoke the family on replay, with a small retry grace window.
- Use a deny list or version claim when immediate access revocation is required.
- Confirm every verifier checks the revocation source.
- Alert on replay and bulk revocation events.

A final rule is to test logout end to end. Log out, then present the access token and the refresh token. Both must be rejected. This single test confirms that revocation works for both token types.

## Replay Detection in Detail

Replay detection is what turns rotation into a theft signal. Without it, rotation only shortens the life of a copied token. With it, the server learns that two parties used the same credential and can assume the worst. This is a strong signal because legitimate clients normally use each refresh token exactly once.

The server needs state to detect replay. The refresh record must remember that a token was rotated and, ideally, what it was replaced by. When a token is presented in the rotated state, the server looks for the replacement. If the presentation happens within a short grace window, returning the replacement is safer than revoking. Outside the window, revocation is appropriate.

The grace window should be short. A few seconds to a minute covers network retries without giving an attacker a long second life for a stolen token. Record the exact value in the design and use the same value in every environment. A mismatch between staging and production makes behavior hard to predict.

Family revocation is the response to a confirmed replay. Find every refresh token in the family and mark it revoked. The attacker may hold several tokens copied from one device, so revoking only the replayed one is insufficient. Publish an event so other services drop cached state. Notify the user through a trusted channel.

False positives need monitoring. Track how often replay events occur and how many are confirmed theft. A high false-positive rate means the grace window is too short or clients are retrying aggressively. Tune with data rather than guessing. A rule that fires constantly will be ignored.

Access tokens are not part of family revocation in the same way. They are short-lived and stateless. To stop them immediately, rely on a deny list or a version claim. Family revocation stops the attacker from minting new access tokens, and short lifetimes ensure the existing ones expire soon.

Logging should preserve the family identifier and a hash of the token. A responder can then see all events for one login sequence. Do not log raw tokens. A log that contains a valid refresh token is itself a breach.

Testing replay requires simulating two uses. Create a refresh token, use it once, then present the same value again. Confirm the replacement is returned inside the grace window and that the family is revoked outside it. Run the test against the same store used in production, because atomicity behavior differs across stores.

Finally, connect replay detection to user recovery. After a family is revoked, the user must authenticate again. A strong second factor or a fresh password check is appropriate. [[Account-Recovery-and-Password-Reset]] explains how to design that path safely. A user who is unexpectedly logged out should receive a short explanation and a clear way back in, without details that would help an attacker who is watching the same channel. The message should say that a new sign-in is required rather than naming the detected signal. Store cleanup deserves the same attention as session cleanup. A deny list with no pruning grows until the store is full. A refresh record with no expiry keeps revoked values forever. Set a time to live on each entry that matches the token's maximum lifetime, and monitor the key count. A count that grows without bound indicates a missing expiry or a bug in the rotation logic that leaves records active and usable long after they should have expired under the documented token lifetime for that environment and that token type in the production environment.

## Summary

Stateless tokens need external state for revocation. Short lifetimes, deny lists, and version claims are the main options. Refresh tokens should rotate on every use, with replay detection across the family. The next note covers [[Token-Theft-and-Storage]].

## References

- [RFC 8725: JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF, 2020. Accessed 2026-11-26.
- [RFC 6749: The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749) — IETF, 2012. Accessed 2026-11-26.
- [OWASP OAuth 2.0 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Security_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Simple JWT Documentation](https://django-rest-framework-simplejwt.readthedocs.io/) — django-rest-framework-simplejwt project. Accessed 2026-11-26.
- [Redis Documentation](https://redis.io/docs/latest/) — Redis. Accessed 2026-11-26.
