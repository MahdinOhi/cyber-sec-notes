---
title: Session Expiration and Invalidation
aliases:
  - Session Timeout
  - Session Revocation
tags:
  - web-security
  - authentication
  - sessions
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Session Expiration and Invalidation

> [!info]+ Key idea
>
> Expiration ends sessions by time; invalidation ends them by event. Use both idle and absolute timeouts, and revoke sessions on logout, password change, and account disable.

## 1. Fundamentals

Session expiration ends a session because time has passed. Session invalidation ends a session because an event occurred. The two mechanisms solve different problems and both are needed.

Idle expiration ends a session after a period of inactivity. If a user walks away from a device, the session eventually stops working. A common value is 15 to 30 minutes for sensitive applications. Idle expiration protects against an attacker who finds an unattended device.

Absolute expiration ends a session after a fixed lifetime, even if the user is active. A common value is several hours. Absolute expiration forces periodic re-authentication and limits how long a stolen identifier remains useful. It also ensures that stale account state is refreshed.

Invalidation events include logout, password change, multi-factor reset, account disable, and administrator action. Each event must delete the relevant server-side records. An application that only expires sessions by time cannot respond quickly to a compromise.

The distinction matters because time alone is not enough. A stolen session may be used within the timeout window. Monitoring can detect the theft, but only invalidation can stop it. Conversely, invalidation events do not help if a user leaves a session open on a shared device and no event occurs. Timeouts cover that case.

Logout invalidates one session. A password change should invalidate all sessions for the user, because the user may be changing the password after suspecting compromise. An account disable must invalidate all sessions immediately. A role change may require re-authentication or revocation depending on policy.

A session record normally carries three timestamps: creation time, last-seen time, and an explicit expiry time. Creation time drives absolute expiry. Last-seen drives idle expiry. An explicit expiry allows the store to remove records efficiently. All decisions use server time, never client time.

Cookie lifetime is related but separate. A cookie with `Max-Age` controls how long the browser keeps the value. The server record controls whether the value is accepted. Both should be set consistently. A cookie that outlives the server record causes harmless invalid requests; a server record that outlives the cookie leaves a usable value in any copy the attacker made.

A helpful analogy is a building badge. Idle expiry is like the badge deactivating when you leave the building. Absolute expiry is like the badge expiring at the end of the day regardless of use. Invalidation is like security revoking the badge immediately when it is reported stolen.

## 2. Architecture and Technical Internals

The following diagram shows how timestamps and events drive session termination.

```mermaid
flowchart TD
  A["Request with identifier"] --> B["Load server record"]
  B --> C{"Absolute time exceeded"}
  C -->|Yes| D["Expire session"]
  C -->|No| E{"Idle time exceeded"}
  E -->|Yes| D
  E -->|No| F["Update last seen"]
  F --> G["Process request"]
  H["Logout or password change"] --> I["Delete matching records"]
  I --> J["Emit revocation event"]
  D --> J
```

Middleware checks absolute time first, then idle time, then updates the last-seen timestamp. Events such as logout and password change delete records directly and emit an event for other components.

Store cleanup is important. A database needs a scheduled job to delete rows past their absolute expiry. Redis supports native time-to-live and removes keys automatically. Cleanup reduces the size of backups and the number of usable identifiers in a leaked copy. The job should log how many records it removed.

Cascading revocation requires an index from user to sessions. When a password changes, the server looks up every session for that user and deletes them. A `password_changed_at` timestamp on the account provides a second check: any session created before that time is rejected even if the delete failed. Two mechanisms are better than one.

Event propagation matters in distributed systems. Each application instance may cache session data. A revocation event published through a message bus tells all instances to drop their caches. Without propagation, a stale cache may accept a revoked session until its local time to live expires. [[Distributed-Session-Storage]] covers the storage side.

Logout clears both sides. The server deletes the record. The response sends a `Set-Cookie` header with an expired date or `Max-Age=0`. A client-only logout that deletes the browser cookie leaves the record valid. A server-only logout leaves the browser presenting an invalid value, which is harmless but confusing.

Grace periods are sometimes used for token rotation, where an old value remains valid briefly. For logout and credential change, no grace period should be given. The session must stop working immediately. A grace period on a revocation event defeats the purpose.

Clock synchronization is a quiet dependency. All servers that enforce timeouts must share a reliable time source. A drifting clock can expire sessions early or accept them too long. Use a synchronized service and store timestamps in UTC.

> [!important]+ Revoke on credential change
>
> After a password reset or change, every session created before the change must be rejected. An attacker with a stolen session would otherwise keep access even though the victim changed the password.

## 3. Security Analysis

Orphaned sessions are records that remain valid after the user stops using them. They arise from incomplete logout, missing cleanup, or a browser that keeps a cookie after the server deleted the record. An attacker with a copied identifier can use an orphaned session. Delete records on logout and clean up expired ones.

Stale sessions after credential change are a serious flaw. If the application keeps them, a victim who changes a password after noticing suspicious activity has not removed the attacker. Store a credential-change timestamp and reject older sessions in middleware.

Session theft within the timeout window cannot be prevented by expiry alone. Detection and revocation are required. Log a session's first-seen address and user agent. A change suggests theft. Require step-up authentication or revoke the session when a change is detected. [[Session-Revocation-and-Monitoring]] expands this.

Denial of service through expiry is possible if idle timeouts are too short. Users may be forced to re-authenticate constantly, and an attacker can amplify this by generating events that revoke sessions. Tune timeouts with usage data. A very short timeout hurts usability without adding much security.

Race conditions in revocation can leave a session alive. If a delete and a request happen at the same time, the request may load the record just before deletion. Check the credential-change timestamp on every request as a second line of defense. Use atomic operations where possible.

Revocation bypass through alternate routes occurs when some services do not consume revocation events. An API gateway, a WebSocket handler, and a background job may each hold session state. Inventory every component that accepts a session identifier and ensure they all honor revocation.

The table below maps termination events to required actions.

| Event | Server record | Browser cookie | Other sessions |
|---|---|---|---|
| Logout | Delete current | Clear | Keep |
| Password change | Delete all | Clear current | Revoke all |
| Account disable | Delete all | Clear current | Revoke all |
| Idle timeout | Expire | Optional clear | Unaffected |
| Absolute timeout | Expire | Optional clear | Unaffected |

Detection includes logging each expiration and revocation with a timestamp and a hashed identifier. Alert on a spike in revocations, which may indicate incident response or an attack. Alert on a session used after its recorded expiry, which suggests a cache problem.

Impact analysis is direct. A session that survives logout or password change gives continued access. A session with a very long absolute timeout extends the value of a stolen identifier. Both flaws are easy to miss in functional testing because normal users do not try to reuse old sessions.

Limitations matter. Expiry and revocation cannot fix a broken authorization check. They cannot stop phishing that returns a legitimate session. They do not protect a cookie that was stolen and used before detection. Layer them with other controls.

## 4. Practical Implementation

Examples use localhost and dummy data.

### Django

Django supports idle expiry through cookie age and session settings.

```python
# settings.py — local lab configuration
SESSION_COOKIE_AGE = 1800
SESSION_EXPIRE_AT_BROWSER_CLOSE = False
SESSION_SAVE_EVERY_REQUEST = True
```

`SESSION_SAVE_EVERY_REQUEST` refreshes the last-seen time so idle expiry works. Dependencies are Django. Expected behavior is that a session stops working after 30 minutes of inactivity. A common error is setting a long cookie age and forgetting the server record. Verify locally with a short age and a timed request.

Logout deletes the record and clears the cookie:

```python
# views.py — local lab example
from django.contrib.auth import logout
from django.http import JsonResponse

def demo_logout(request):
    logout(request)
    return JsonResponse({"detail": "logged out"})
```

Expected behavior is that the old identifier no longer loads state. A common error is clearing only the browser cookie. Verify locally by reusing the old cookie after logout.

A password change should revoke all sessions. Django's session backend stores sessions in a table that can be filtered by account:

```python
# revoke.py — local lab example
from django.contrib.sessions.models import Session
from django.utils import timezone

def revoke_all_for_user(user):
    for s in Session.objects.filter(expire_date__gt=timezone.now()):
        data = s.get_decoded()
        if data.get("_auth_user_id") == str(user.pk):
            s.delete()
```

This function scans active sessions and deletes those belonging to the user. Dependencies are Django and the database session backend. Expected output is that all of the user's sessions stop working. A common error is relying on this scan without also storing a credential-change timestamp. Verify locally by creating two sessions and changing the password.

### Express.js

Express supports idle expiry through cookie options and store behavior.

```javascript
// app.js — local lab example
app.use(session({
  name: "lab.sid",
  secret: process.env.SESSION_SECRET,
  resave: true,
  saveUninitialized: false,
  cookie: { secure: false, httpOnly: true, sameSite: "lax", maxAge: 1800000 }
}));
```

`resave: true` refreshes the idle timer in stores that need it. Dependencies are `express-session`. Expected output is a cookie with a 30-minute lifetime. A common error is expecting cookie expiry alone to delete the server record. Verify locally with `curl -i`.

Logout destroys the record:

```javascript
// logout.js — local lab example
app.post("/logout", (req, res) => {
  req.session.destroy(() => {
    res.clearCookie("lab.sid");
    res.json({ detail: "logged out" });
  });
});
```

`destroy` removes the record; `clearCookie` removes the browser copy. Dependencies are `express-session`. Expected behavior is that the old identifier is rejected. A common error is calling only `clearCookie`. Verify locally by reusing the old value.

A credential-change timestamp check adds a second layer:

```javascript
// guard.js — local lab example
function rejectStaleSession(req, res, next) {
  if (!req.session.userId) return next();
  const created = req.session.createdAt;
  if (!created || created < req.user.passwordChangedAt) {
    return req.session.destroy(() => res.status(401).json({ detail: "session expired" }));
  }
  next();
}
```

This middleware rejects a session created before the last password change. Dependencies are the application data layer. Expected output is a 401 for stale sessions. A common error is comparing timestamps in different formats or time zones. Store all timestamps as UTC epoch values. Verify locally with a modified account record.

## 5. Advanced Topics

Distributed revocation needs a fast propagation path. A message bus or cache invalidation channel can notify all instances. Each instance drops cached session data when it receives the event. The event must be reliable; a missed message leaves a stale cache. Track delivery with sequence numbers.

Grace periods are appropriate for token rotation but not for revocation. A revoked session should stop working immediately. If a system requires a grace period for in-flight requests, keep it below a few seconds and document it.

Cleanup jobs should be monitored. A job that fails silently lets expired records accumulate. Log the number deleted on each run and alert if the count falls to zero unexpectedly in a large system. Set a retention ceiling for records past expiry.

Compliance frameworks require defined timeouts and immediate revocation on logout. OWASP ASVS includes relevant checks. Provide evidence from configuration and tests. A written policy without enforcement is not a control.

Account deletion is a special revocation case. All sessions must be removed and the records must not be recreatable. A soft-delete flag on the account should also cause session rejection. Review data retention rules for session records.

Research on expiry is stable. Use idle and absolute timeouts and revoke on events. Newer work focuses on stateless tokens, where revocation requires a deny list or short lifetimes. [[Token-Revocation-and-Rotation]] covers that design.

> [!note]+ Not executed
>
> Examples were not run during writing. Verify session deletion with a local store inspection. The Django session scan is illustrative and may need optimization for large tables.

## Design Decisions and Trade-offs

The first decision is idle timeout length. A short timeout protects unattended devices but interrupts active users who pause. Choose based on the environment. A shared workstation needs 10 to 15 minutes. A personal device in a low-risk application may allow longer.

The second decision is absolute timeout. It forces re-authentication even for active users. Several hours is typical. A very long absolute timeout effectively removes the control. A very short one creates friction. Tie it to the sensitivity of the data.

The third decision is revocation scope. Logout ends one session. Password change should end all. Account disable ends all immediately. Role change may end all or require step-up. Define the matrix and implement it uniformly across every service that accepts sessions.

The fourth decision is consistency in distributed systems. Strong consistency makes revocation immediate but adds latency to every request. Eventual consistency is faster but can leave a revoked session valid briefly. For sensitive applications, prefer immediate invalidation at the authoritative store and accept the latency.

The fifth decision is cleanup strategy. Native store expiry is simplest. A database job is predictable but must be monitored. Without cleanup, backups contain many stale records. Choose a mechanism the team will operate reliably.

The final decision is what to do with cookies on expiry. Clearing the cookie on the server response is tidy but not required for security, because the server rejects the record. Leaving it allows a smooth redirect to login. Either is acceptable as long as the server check is authoritative.

## Practical Rules

- Enforce idle and absolute timeouts on the server.
- Delete session records on logout, not only browser cookies.
- Revoke all sessions after a password change or reset.
- Reject sessions created before the credential-change timestamp.
- Revoke immediately on account disable.
- Clean up expired records on a schedule.
- Propagate revocation events to all application instances.
- Log expiry and revocation events with hashed identifiers.

A final rule is to test reuse explicitly. After logout, replay the old cookie and confirm anonymous access. After a password change, replay a session created before the change and confirm rejection. These two tests catch the most common revocation gaps.

## Additional Design Notes

Expiry and revocation interact with observability. A team that does not record these events cannot tell whether the controls work. Emit a structured event for each expiration reason, such as idle, absolute, logout, or credential change. Keep a dashboard of counts over time. A steady rate of idle expirations is normal. A sudden spike in credential-change revocations may indicate an incident or a broken flow that forces repeated resets.

The order of checks in middleware matters. Revoke and expiry checks must run before any code that changes state. A request that passes the checks but is processed slowly may still act on a session that expires during processing. For highly sensitive actions, recheck the session state immediately before the action. A short, expensive operation does not need a second check; a long one does.

Clock skew between servers is a frequent cause of subtle bugs. If one server writes a timestamp in local time and another reads it as UTC, sessions may expire at the wrong moment. Standardize on UTC epoch values or an unambiguous string format. Add a test that constructs a session on one instance and validates it on another with a different configured time zone.

Cleanup jobs need a failure path. If the job cannot connect to the store, it should alert rather than silently skip. A skipped cleanup accumulates records and increases the value of a backup leak. Keep a metric for the age of the oldest active record and alert when it exceeds the absolute timeout by a wide margin.

Finally, document the termination matrix in one place. List every event and the sessions it affects. Include logout, password change, MFA reset, account disable, role change, and administrator action. A matrix that is agreed on during design prevents disagreement during an incident, when speed matters and ambiguity is costly. Review it whenever a new privilege level or login path is added, since each new path is a potential source of sessions that the matrix does not cover. Add the matrix to the authentication test suite as documentation that is checked by humans, not as executable code. A short review of the matrix during each release is enough to keep it accurate.

Another practical point is the user message shown when a session expires. A generic message that asks the user to sign in again is sufficient. Do not reveal whether the session expired because of idle time, a password change, or an administrator action. That information can help an attacker understand the state of a stolen session. Log the reason internally for responders and keep the user-facing text simple.

## Summary

Expiration ends sessions by time; invalidation ends them by event. Use idle and absolute timeouts, delete records on logout, and revoke all sessions on credential change. Distributed systems need event propagation and cleanup. The next note covers [[Concurrent-Sessions]].

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Session Documentation](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-26.
- [express-session Documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
