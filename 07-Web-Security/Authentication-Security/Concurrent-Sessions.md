---
title: Concurrent Sessions
aliases:
  - Multiple Active Sessions
  - Session Concurrency Policy
tags:
  - web-security
  - authentication
  - sessions
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Concurrent Sessions

> [!info]+ Key idea
>
> A user may hold several active sessions at once. The application needs a policy for how many, how they are tracked, and how they are revoked, because an attacker's session is often one of them.

## 1. Fundamentals

Concurrent sessions are multiple active sessions belonging to the same account at the same time. A typical user has a session on a laptop, one on a phone, and perhaps one on a tablet. Each is legitimate. An attacker who steals a cookie also holds a session. The application must manage the set as a whole, not only one record at a time.

The first design question is whether to allow multiple sessions. Most consumer applications allow them for usability. A high-security application may allow only one and log out an older session when a new one starts. A middle policy caps the number, such as five, and evicts the oldest when the cap is reached. Each choice has security and usability consequences.

Session tracking requires an index. The store must be able to answer "which sessions belong to this user" so it can revoke them all or show a device list. A store keyed only by identifier cannot do this efficiently. Add a secondary index from user identifier to session identifiers.

A device list gives users control. It shows where they are signed in, with information such as a device label, a location, and a last-seen time. The user can revoke individual sessions. This is a common feature in mature applications and a useful response to a stolen device.

Concurrent use is also a detection signal. If one session is used from two distant locations within minutes, the session is likely shared or stolen. If a new session appears from an unusual device while another is active nearby, that may be the attacker. Risk-based systems use these signals to require step-up authentication.

Concurrency interacts with rotation. When a session is renewed, the index must be updated with the new identifier. If the index still points to the old value, revocation by user will miss the active session. The same issue arises when a user logs in again and a policy evicts older sessions.

Session limits can cause denial of service. If an attacker can trigger many logins, they may evict all of the victim's legitimate sessions. Rate limits on login reduce this. A generous cap is safer than a strict one. Many applications prefer monitoring over hard limits.

A helpful analogy is a set of keys to the same house. A family may hold several. If one key is stolen, the owner wants to know which keys exist and be able to revoke one. Replacing all locks is possible but disruptive. Good key management means keeping a list and acting on it.

## 2. Architecture and Technical Internals

The session store needs two lookup paths. The following diagram shows the structure.

```mermaid
flowchart TD
  A["Session identifier"] --> B["Session record"]
  C["User identifier"] --> D["Index of session identifiers"]
  D --> B
  B --> E["Device label and timestamps"]
  B --> F["Assurance marker"]
```

One path looks up a record by identifier for normal requests. The other looks up all identifiers for a user, which supports revocation and a device list. Keeping both in sync is a core requirement.

Counting sessions uses the index. On login, the application reads the count and applies the policy. If the count is at the cap, the oldest session is evicted. The exact meaning of oldest can be based on creation time or last-seen time. Choose one and document it. A test should confirm the behavior.

Eviction is a write operation that must be reliable. If a new session is created but the old one is not deleted, the cap is exceeded. If the store supports transactions, perform creation and eviction together. Otherwise, delete first and create second, accepting a brief window with fewer sessions.

Concurrent logins create races. Two logins at the same time may both read a count below the cap and both create sessions, leaving too many. Use an atomic increment or a store-side script. A local in-memory store cannot coordinate across processes, so a shared store is required for an accurate count.

Rotation must preserve the index. When an identifier changes, update the user's index from the old value to the new one atomically. A failure here leaves a stale entry that cannot revoke the live session. Track this in tests by rotating and then revoking by user.

Device metadata helps detection. Store a label derived from the user agent, an approximate location from the source address, and timestamps. Do not store precise personal data without a reason. Show the list to the user with enough detail to recognize a device but not so much that it becomes a privacy risk.

Logout affects one session. A "log out everywhere" action affects all of them through the index. Both should clear the corresponding browser cookies where possible, but a remote device cannot be forced to clear its cookie. Deleting the server record is the authoritative action.

> [!important]+ Index consistency
>
> A session index that drifts from the actual records is a security problem. A user who revokes all sessions may still have a live one that the index forgot. Add a test that creates, rotates, and revokes sessions through the same path.

## 3. Security Analysis

Session theft is easier to detect when concurrent use is visible. Two sessions from distant locations within a short time suggest that one was stolen. A new device appearing while an existing session is active in a different region is another signal. Alert on these patterns and require step-up authentication.

Stale sessions accumulate when there is no cap or cleanup. Each is a usable credential if copied. A cap limits the count but does not remove old records that are still within the cap. Combine it with expiry and cleanup.

Hard limits can be abused. An attacker who knows the cap may log in repeatedly to evict the victim's sessions. Rate limits and notification reduce this. A generous cap makes the attack less useful. A device list lets the victim see what happened.

Rotation races can leave stale index entries. If a rotated session is not updated in the index, revocation by user misses it. Test the combined operation. Use atomic updates in the store.

Session fixation across devices is possible if a client-supplied identifier is accepted at login. Rotation at login removes it. This rule applies to every login path, including single sign-on callbacks.

Cross-site request forgery can use an active session regardless of which device it belongs to. SameSite cookies and CSRF tokens remain necessary. Concurrent session policy does not address CSRF.

The table below maps concerns to controls.

| Concern | Risk | Control |
|---|---|---|
| Stolen session | Attacker access | Concurrent-use detection |
| Stale sessions | Usable old credentials | Cap and cleanup |
| Limit abuse | Victim evicted | Rate limits and generous cap |
| Rotation drift | Revocation misses session | Atomic index update |
| Fixation | Known identifier | Rotate at login |
| CSRF | Forced request | SameSite and tokens |

Detection includes logging session creation with device metadata and source. Alert on a new session from an unusual location while another is active. Alert on many sessions created for one account in a short period. Track the distribution of session counts per user.

Impact analysis is direct. An unmanaged attacker session gives continued access. A strict cap that can be abused gives denial of service. Both extremes are harmful. Balanced policy with monitoring is best.

Limitations matter. Concurrent session controls do not fix authorization bugs. They do not stop phishing that produces a legitimate new session. They cannot identify the attacker if the source matches the victim's usual context. Layer them with MFA and monitoring.

## 4. Practical Implementation

Examples use localhost and dummy data.

### Django

Django sessions can be listed by user when the database backend is used.

```python
# sessions.py — local lab example
from django.contrib.sessions.models import Session
from django.utils import timezone

def active_sessions_for(user):
    out = []
    for s in Session.objects.filter(expire_date__gt=timezone.now()):
        data = s.get_decoded()
        if data.get("_auth_user_id") == str(user.pk):
            out.append({
                "key_hash": hash(s.session_key),
                "last_seen": data.get("last_seen"),
                "device": data.get("device_label", "unknown")
            })
    return out
```

This function scans active sessions and returns metadata. Storing a hash of the key avoids exposing a usable identifier. Dependencies are Django and the database session backend. Expected output is a list of dictionaries. A common error is scanning a very large table on every request; use this for a device page, not middleware. Verify locally with two dummy logins.

Revoking all sessions can use the same scan:

```python
# sessions.py — local lab example
def revoke_all_for_user(user):
    n = 0
    for s in Session.objects.filter(expire_date__gt=timezone.now()):
        if s.get_decoded().get("_auth_user_id") == str(user.pk):
            s.delete()
            n += 1
    return n
```

The function deletes matching records and returns the count. Dependencies are Django. Expected behavior is that all of the user's sessions stop working. A common error is forgetting to clear the browser cookie on the current device. Verify locally with two sessions and one revocation call.

### Express.js

Redis can maintain a per-user set of session identifiers.

```javascript
// sessions.js — local lab example
const Redis = require("ioredis");
const redis = new Redis();

async function addSession(userId, sid) {
  await redis.sadd(`user:${userId}:sids`, sid);
}

async function removeSession(userId, sid) {
  await redis.srem(`user:${userId}:sids`, sid);
}

async function revokeAll(userId) {
  const sids = await redis.smembers(`user:${userId}:sids`);
  for (const sid of sids) await redis.del(`sess:${sid}`);
  await redis.del(`user:${userId}:sids`);
}
```

The set tracks all identifiers for a user. `revokeAll` deletes each record and the index. Dependencies are installed with `npm install ioredis` and a local Redis instance. Expected behavior is that all sessions are invalidated. A common error is forgetting to update the set during rotation. Verify locally with two sessions and one revoke call.

A cap can be applied at login:

```javascript
// cap.js — local lab example
async function enforceCap(userId, limit) {
  const sids = await redis.smembers(`user:${userId}:sids`);
  if (sids.length < limit) return;
  const oldest = sids[0];
  await redis.del(`sess:${oldest}`);
  await redis.srem(`user:${userId}:sids`, oldest);
}
```

This simple version evicts one entry; a production version should sort by last-seen time and handle concurrency atomically with a Lua script. Dependencies are Redis. Expected behavior is that the count stays at the cap. A common error is a race between two logins. Verify locally with sequential logins first.

The vulnerable pattern has no user index:

```javascript
// VULNERABLE — cannot revoke all sessions
app.post("/logout-everywhere", (req, res) => res.json({ ok: false }));
```

Without an index, the application cannot find the user's sessions. The structure above replaces it.

## 5. Advanced Topics

Atomic counting in Redis uses a Lua script or transaction. A read and write split across the network can race. A script runs on the server and sees a consistent view. Use it for cap enforcement and for adding a new identifier to the index. Test with parallel logins in a local lab.

Rotation under a cap requires care. If rotation counts as a new session, a user with the maximum number of sessions could be blocked from rotating. Treat rotation as an update, not an addition. Replace the identifier in the set rather than appending.

Exact versus approximate counting is a trade-off. An exact shared index gives correct caps but adds writes. A probabilistic structure is cheaper but cannot support precise revocation. For authentication, prefer exactness.

Risk-based policies can vary the cap. An administrator may be limited to two sessions, while a standard user has five. A session from an untrusted location may trigger revocation of others. Store the policy with the account and apply it at login.

WebSocket connections complicate concurrency. A WebSocket may outlive the HTTP session that created it. When a session is revoked, close its sockets. Maintain a mapping from session identifier to active connections and publish revocation events.

Compliance frameworks may require a session inventory and the ability to revoke. Show the device list and the revoke-all action in tests. OWASP ASVS includes relevant requirements.

Research on concurrent sessions focuses on usability and detection. Strict caps are unpopular with users. Monitoring with step-up authentication is often more effective. Choose based on the risk profile of the application.

> [!note]+ Not executed
>
> Redis examples were not run during writing. Verify set operations and cap behavior locally. The simple cap example is not concurrency-safe and is shown as a starting point.

## Design Decisions and Trade-offs

The first decision is whether to cap sessions. A cap limits exposure but can be abused to evict the user. No cap improves usability but lets stale sessions accumulate. A generous cap with monitoring is a reasonable middle ground. A high-security application may choose one session and accept the usability cost.

The second decision is eviction order. Oldest by creation time is simple. Oldest by last-seen time keeps active devices logged in. The second is friendlier but requires updating a timestamp on every request. Choose based on the value of avoiding support tickets.

The third decision is whether to show a device list to users. It improves control and transparency but requires storing metadata with privacy implications. Keep the data minimal and explain it to users. A rough device label and a region are usually enough.

The fourth decision is how to handle rotation under a cap. Rotation must not be treated as a new session. Replace the identifier in the index atomically. A failure here leaves a stale entry that can block future rotations or cause a missed revocation.

The fifth decision is what to do with WebSocket connections. If a revoked session keeps a live socket, access continues outside the normal request path. Close sockets on revocation. This adds complexity but is necessary when real-time features exist.

The final decision is detection strictness. Alerting on every new device creates noise. Alert on a combination of signals, such as a new device and a distant location. Use step-up authentication rather than immediate revocation when confidence is moderate.

## Practical Rules

- Maintain a user-to-session index in the store.
- Keep the index in sync during login, rotation, and logout.
- Use atomic operations for caps and revocation.
- Treat rotation as an update, not a new session.
- Choose a generous cap and monitor abuse.
- Show a minimal device list and allow individual revocation.
- Close WebSocket connections when a session is revoked.
- Alert on concurrent use from distant locations.

A final rule is to test the index after every session operation. Create two sessions, rotate one, revoke all, and confirm neither works. This single test catches the drift that makes revocation unreliable. Run it against the same store used in production.

## Device Metadata and User Control

A device list is only as useful as the information it shows. A label such as "Chrome on Windows" is more recognizable than a raw user agent string. An approximate region is more useful than a precise coordinate. Show a last-seen time so the user can tell an old session from a current one. Mark the current session clearly so the user does not accidentally revoke it.

The metadata should be derived on the server. Do not accept a device name from a client-supplied field without validation, because an attacker can set it to something reassuring. Parse the user agent on the server and map it to a short label. Derive a region from the source address with a coarse service. Keep the original values out of the user interface if they contain sensitive detail.

Revoking one session needs a clear user flow. After the action, the current view should refresh so the user sees the updated list. If the revoked session belongs to a stolen device, the attacker loses access immediately because the server record is gone. The browser on that device may still hold the cookie, but it no longer resolves to a valid record.

Revoking all sessions should also rotate the current session if the user stays signed in. Otherwise the user is logged out everywhere, including the device they are using. A better flow deletes all old records and creates one fresh session for the current device. This keeps the user signed in while removing every other session.

Notifications support this design. When a new session is created from an unfamiliar device, send a message to the registered email address. When sessions are revoked in bulk, send a confirmation. These messages give the victim a signal during an attack and reassurance during normal use.

There is also a support angle. Help desks often receive calls about unexpected logouts. A device list and a clear notification let users resolve many cases themselves. This reduces the pressure on support staff to bypass security procedures, which is a real benefit during account recovery incidents. Keep the notification text short and free of sensitive detail. A message that says a new device signed in is enough; a message that lists an exact address or a full device fingerprint exposes more than the user needs and can itself be phished by an attacker who learns what the real notifications look like and copies them convincingly to a victim during a targeted attack at a moment of confusion during account recovery.

## Summary

Concurrent sessions need an index from user to session identifiers. Use it for caps, device lists, and revocation. Keep the index in sync during rotation, and prefer generous limits with monitoring over strict caps. The next note covers [[Secure-Cookie-Attributes]].

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Session Documentation](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-26.
- [Redis Documentation](https://redis.io/docs/latest/) — Redis. Accessed 2026-11-26.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
