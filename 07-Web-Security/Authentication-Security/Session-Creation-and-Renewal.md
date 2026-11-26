---
title: Session Creation and Renewal
aliases:
  - Session Regeneration
  - Session Rotation at Login
tags:
  - web-security
  - authentication
  - sessions
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Session Creation and Renewal

> [!info]+ Key idea
>
> Create a fresh session after successful authentication and regenerate the identifier whenever privileges change. Renewal limits the window in which a stolen identifier is useful and defeats session fixation.

## 1. Fundamentals

Session creation is the moment the server establishes a new authenticated context. It happens after authentication succeeds. The server generates a fresh identifier, creates a record, and sends the identifier to the browser. The critical rule is that the identifier must be new. The server must not reuse a value that existed before login.

Reusing a pre-login identifier enables session fixation. In that attack, an attacker sets a known identifier in the victim's browser, then waits for the server to attach the authenticated user to it. The attacker already knows the value and can reuse it. Creating a fresh identifier after login removes the attack entirely. This is one of the highest-value lines of code in an authentication system.

Renewal is the general form of the same idea. It means replacing an identifier with a new one while preserving the intended state. Renewal happens at login, after multi-factor authentication, after a privilege change, and sometimes on a timer during long sessions. Each renewal shortens the useful life of any value an attacker may have copied.

The distinction between creation and renewal is mostly about context. Creation happens when no authenticated session exists. Renewal happens when one exists but its identifier should change. Both use the same primitive: generate a new random value, create or update a record, and send a new cookie.

State copying is the delicate part. When a session is renewed, the application must carry forward the legitimate state but not anything an attacker planted before authentication. Use an allowlist of fields. Common fields include the account identifier, the assurance level, and a creation time. Do not copy arbitrary keys or values from the old session.

Multi-factor authentication creates a second renewal point. After the password check, the session is pending and grants no access. After the second factor succeeds, the server rotates the identifier and sets the authenticated marker. If the server fails to rotate at this point, an attacker with a pending identifier may inherit the elevated state. [[Multi-Factor-Authentication]] describes the pending-state design.

Renewal also applies to step-up authentication inside an existing session. When a user proves a second factor before a sensitive action, the session's assurance marker rises. Rotating the identifier at that moment prevents an attacker who held the old identifier from using the new privilege.

A useful analogy is changing the lock on a door after a key is copied. The contents of the room stay the same, but the old key no longer works. Renewal changes the key; the allowlist decides what stays in the room.

## 2. Architecture and Technical Internals

The following diagram shows creation and renewal in a login flow.

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as Application
  participant S as Session store
  B->>A: Login with pre-existing cookie
  A->>A: Verify credentials
  A->>S: Discard old record
  A->>S: Create new record with new identifier
  S-->>A: New identifier
  A-->>B: Set-Cookie new identifier
  B->>A: Second factor submitted
  A->>S: Rotate again and set assurance marker
  S-->>A: Newer identifier
  A-->>B: Set-Cookie newer identifier
```

The browser may arrive with an identifier from a previous anonymous visit. The server discards it and creates a new one after credentials are verified. After the second factor, the server rotates again. The state carried forward is limited to an allowlist.

Atomicity matters. A rotation performs two changes: invalidate the old identifier and create the new record. If these are separate operations, a failure between them can leave no valid session or two valid identifiers. Use a single store transaction where possible. If the store lacks transactions, create the new record first, then invalidate the old one after a short delay.

Concurrency is the other operational challenge. A user may have several requests in flight when rotation happens. If the old identifier is invalidated immediately, those requests fail. A short overlap window where both identifiers are accepted avoids this. The overlap should be seconds, not minutes. [[Concurrent-Sessions]] discusses related issues.

Cookie replacement follows from the `Set-Cookie` header. A browser updates a cookie when it receives the same name, domain, and path. Rotation therefore sends a new value under the same name. A client that stores the identifier in a header rather than a cookie must be updated separately.

Framework support is usually built in. Django's `login` function cycles the session key when a session already exists. Express middleware provides `req.session.regenerate`, which creates a fresh identifier and discards the old session data. Both are preferable to custom code because they handle store details.

Creation must avoid state pollution. An anonymous session may have accumulated data such as a shopping cart or a CSRF token. Copying all of it into the authenticated session can carry attacker-controlled values. Decide deliberately which anonymous state survives login. A shopping cart is often kept; a role or an assurance marker must be reset.

Logging should record rotation events. Store a hash of the old and new identifiers with a timestamp and the reason, such as login, MFA, or step-up. Do not log raw identifiers. These records help during incident response.

> [!important]+ Rotate on every privilege change
>
> Login, multi-factor completion, step-up authentication, and role elevation all change what the session can do. Rotate the identifier at each of these points. A rotation only at initial login leaves a window for fixation at later stages.

## 3. Security Analysis

Session fixation is the primary threat addressed by creation rules. An attacker who plants an identifier before login expects the server to reuse it. A fresh identifier defeats the attack. Test by setting a known cookie before login and checking that the response sets a different value.

Pending-state escalation is a related threat. If a session created after a password check can access protected endpoints, MFA is ineffective. Gate endpoints on a server-side assurance marker and rotate when it changes. A marker in a client-readable cookie is not acceptable.

Leakage through stale identifiers is reduced by renewal. If an attacker copies an identifier at time T, it remains useful only until the next rotation. A short rotation interval limits the window. Periodic renewal is most valuable in long-lived sessions.

Race conditions can undermine rotation. Two simultaneous rotations may produce inconsistent state. Use atomic operations and a short overlap. Test with parallel requests against a local store.

State pollution is a subtle risk. An attacker may place values in an anonymous session before login. If those values are copied into the authenticated session, the attacker can influence application behavior. Use an allowlist and reset security-relevant fields.

Denial of service can arise from overly aggressive rotation. If every request rotates the identifier, concurrent requests break and store writes increase. Rotate only at meaningful transitions. The benefit of frequent rotation does not justify the complexity.

The table below maps events to rotation requirements.

| Event | Rotate identifier | Reason |
|---|---|---|
| Initial login | Yes | Prevent fixation |
| Multi-factor success | Yes | Prevent pending escalation |
| Step-up authentication | Yes | Protect elevated privilege |
| Role change | Yes or revoke all | Prevent stale privilege |
| Password change | Revoke all | Invalidate stolen sessions |
| Logout | Delete record | End session |

Detection includes alerting on a login that reuses a pre-existing identifier, which suggests a fixation attempt. Track rotation counts and compare with login counts. A large gap may indicate that rotations are not happening.

Impact analysis is clear. A failure to rotate at login or privilege change enables account takeover with a known identifier. The attacker does not need the victim's password after the fixation succeeds.

Limitations matter. Rotation does not fix a stolen identifier that is used before the next rotation. It does not stop CSRF or XSS. It does not make authorization correct. Combine it with short timeouts, secure cookies, and monitoring.

## 4. Practical Implementation

Examples use localhost and dummy data.

### Django

Django rotates the key through `login`.

```python
# views.py — local lab example
from django.contrib.auth import authenticate, login
from django.http import JsonResponse
from django.views.decorators.http import require_POST

@require_POST
def demo_login(request):
    before = request.session.session_key
    user = authenticate(
        request,
        username=request.POST.get("username", ""),
        password=request.POST.get("password", "")
    )
    if user is None:
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    login(request, user)  # cycles the key when one exists
    after = request.session.session_key
    if before == after:
        return JsonResponse({"detail": "rotation failed"}, status=500)
    return JsonResponse({"detail": "ok"})
```

The comparison shows that rotation occurred. In production, log an event instead of returning an error to the client. Dependencies are Django. Expected output is a success body and a new cookie. A common error is setting the user directly in the session without calling `login`, which skips rotation. Verify locally by comparing cookie values before and after login.

Second-factor completion rotates again:

```python
# views.py — local lab example
from django.contrib.auth import login
from django.http import JsonResponse

def complete_mfa(request, user, device):
    if not device.verify_token(request.POST.get("code", "")):
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    before = request.session.session_key
    login(request, user)
    request.session["aal"] = 2
    request.session.cycle_key()
    return JsonResponse({"detail": "ok"})
```

This example calls `login` and then `cycle_key` to ensure a fresh identifier after the second factor. Dependencies are Django and a TOTP device library. Expected output is a new cookie with an elevated marker. A common error is setting `aal` before rotation, which may copy an unintended value. Verify locally with a dummy TOTP seed.

### Express.js

Express uses `regenerate` for rotation.

```javascript
// login.js — local lab example
app.post("/login", async (req, res) => {
  const { username, password } = req.body;
  const user = await findLocalUser(username);
  const ok = user ? await verifyPassword(user.hash, password) : false;
  if (!ok) return res.status(401).json({ detail: "Invalid credentials" });
  req.session.regenerate((err) => {
    if (err) return res.sendStatus(500);
    req.session.userId = user.id;
    req.session.aal = 1;
    res.json({ detail: "ok" });
  });
});
```

`regenerate` creates a new identifier and discards old data. Only allowlisted fields are set afterward. Dependencies are `express-session`. Expected output is a success body and a new cookie. A common error is copying the old session object back in. Verify locally with a dummy account.

Step-up authentication rotates again:

```javascript
// stepup.js — local lab example
app.post("/stepup", (req, res) => {
  if (req.session.aal !== 1) return res.status(400).json({ detail: "Invalid state" });
  const ok = verifySecondFactor(req.session.pendingUserId, req.body.code);
  if (!ok) return res.status(401).json({ detail: "Invalid code" });
  const userId = req.session.pendingUserId;
  req.session.regenerate(() => {
    req.session.userId = userId;
    req.session.aal = 2;
    res.json({ detail: "ok" });
  });
});
```

The user identifier is captured before regeneration and restored afterward through an allowlist. Dependencies are `express-session` and a second-factor library. Expected output is a new cookie with an elevated marker. A common error is losing the user identifier during regeneration. Verify locally with a dummy code.

The vulnerable pattern reuses the pre-login identifier:

```javascript
// VULNERABLE — do not use
app.post("/bad-login", async (req, res) => {
  req.session.userId = user.id;
  res.json({ detail: "ok" });
});
```

An attacker who set the identifier earlier can reuse it. The secure pattern above replaces it.

## 5. Advanced Topics

Custom rotation in a distributed store needs atomic operations. Redis supports transactions and Lua scripts for this purpose. A database can use a single update that changes the identifier column conditionally. Avoid a read-modify-write sequence across a network boundary, because two requests can interleave.

Overlap windows require care. When both old and new identifiers are accepted briefly, an attacker with the old value may still use it during that window. Keep the window as short as operationally possible. A few seconds is usually enough for in-flight requests to finish.

Client propagation is often forgotten. A browser updates cookies automatically. A mobile application, a command-line client, or a service-to-service caller may cache the identifier. Rotation must include a response that updates each client. Document the clients and test the update path.

Session fixation across single sign-on is a special case. The identity provider and the relying application each create sessions. Both must rotate at their own authentication boundaries. A relying party that accepts a pre-existing local session after SSO has the same flaw as a local login.

Compliance frameworks require rotation at reauthentication. OWASP ASVS includes checks. Show a test that verifies identifier change at login and privilege change. A configuration statement is not evidence.

Research on rotation is stable. The core advice has not changed: fresh identifier at login and privilege change. Newer work focuses on token rotation in stateless systems, which has similar goals but different mechanics. [[Token-Revocation-and-Rotation]] covers that side.

> [!note]+ Not executed
>
> Examples were not run during writing. Verify cookie changes with `curl -i` in a local lab. Compare the `Set-Cookie` values before and after login.

## Design Decisions and Trade-offs

The first decision is where to rotate. At minimum, rotate at initial authentication and at privilege change. Each additional rotation point reduces the value of a stolen identifier but adds complexity. Focus on transitions that change what the session can do.

The second decision is state copying. An allowlist is safer than copying everything, but it requires maintenance. When a new session field is added, the allowlist must be updated or the field will be lost on rotation. Add a test that checks required fields survive rotation.

The third decision is overlap. A longer overlap reduces broken requests but extends the window in which a stolen identifier works. A short overlap with atomic store operations is the best balance. Measure how long in-flight requests take under load and set the overlap just above that.

The fourth decision is who owns rotation in a single sign-on flow. The identity provider rotates its session, and the relying party rotates its own. Both are necessary. Document the boundary so neither side assumes the other handles it.

The fifth decision is how to handle clients that cannot accept a new cookie. A legacy client may ignore updated `Set-Cookie` headers. Either support the old identifier for a bounded period with reduced privileges or require a client update. Do not leave the old identifier fully valid indefinitely.

The final decision is logging. Rotation events are useful for incident response but must not contain raw identifiers. Log a hash of the old and new values with a reason. Keep the log retention period consistent with other authentication events.

## Practical Rules

- Generate a new identifier after every successful authentication.
- Rotate again at MFA completion and step-up.
- Copy state through an allowlist.
- Reset security-relevant fields on rotation.
- Use atomic store operations and a short overlap.
- Update every client that caches the identifier.
- Log rotation events with hashed identifiers.
- Test that a pre-login cookie changes after login.

A final rule is to treat rotation as a security boundary in code review. Any new route that raises privileges must include a rotation step. Add a checklist item for this so a reviewer does not miss it when a new elevation path is introduced.

## Further Details on Rotation Design

Rotation interacts with cache design in ways that are easy to overlook. If the application caches loaded session records in process memory, a rotation performed by another instance will not update that cache. A request routed to the stale instance may still accept the old identifier. Either keep the cache small with a short time to live, or publish invalidation events to all instances. A system that ignores this problem will show intermittent session behavior under load.

Creation timing also deserves attention. The identifier should be generated after all authentication checks pass, not before. Generating it early and then discarding it on failure is harmless in most cases, but it creates extra store writes and can be used to consume resources. Place creation at the end of the successful path, immediately before the response that establishes the session.

The content of the new record matters as much as the identifier. Security-relevant fields should be set explicitly rather than inherited. Set the assurance level, creation time, and expiry from the current authentication result. Do not copy a value that came from the pre-authentication session, because it may have been influenced by an attacker. This rule is stricter for security fields than for convenience fields such as a shopping cart.

Idle timers should restart after rotation. If an old timer carries over, a freshly created session may expire sooner than expected. Set the last-seen time to the moment of rotation. Verify this behavior in a test that logs in, waits a short period, and confirms the session remains valid.

Finally, rotation should be observable. Emit a structured event with the reason for each rotation. Over time, the distribution of reasons reveals how often step-up and MFA events occur. A sudden change in that distribution may indicate a problem in the authentication flow or an attack that forces repeated reauthentication. Keep the event schema stable so dashboards continue to work across releases. Include the reason, a timestamp, and hashed identifiers, but no user-supplied text. Review the schema when the session library changes, since event hooks may move between versions and a dropped event can silently break monitoring until an incident reveals the gap at the worst possible moment during an active incident.

## Summary

Creation and renewal both depend on generating a fresh identifier. Rotation at login prevents fixation; rotation at privilege changes prevents escalation with a stolen value. Use an allowlist for state, atomic store operations, and a short overlap. The next note covers [[Session-Expiration-and-Invalidation]].

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Session Documentation](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-26.
- [express-session Documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
