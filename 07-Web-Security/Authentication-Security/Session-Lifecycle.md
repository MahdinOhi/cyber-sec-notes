---
title: Session Lifecycle
aliases:
  - Session Life Cycle
  - Session State Transitions
tags:
  - web-security
  - authentication
  - sessions
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Session Lifecycle

> [!info]+ Key idea
>
> A session moves through creation, active use, renewal, expiry, and invalidation. Security depends on enforcing each transition on the server, especially rotation at login and revocation on logout.

## 1. Fundamentals

A session lifecycle is the set of states a session passes through from creation to destruction. The main stages are creation after authentication, active use, renewal, idle expiry, absolute expiry, and invalidation. Thinking in terms of a lifecycle makes it easier to see where controls belong.

Creation happens after a successful authentication. The server generates a new identifier, creates a record, and sends the identifier to the browser. This moment is critical because it is where session fixation is prevented. The server must ignore any identifier the client supplied before login and issue a fresh one. [[Session-Creation-and-Renewal]] covers the mechanics.

Active use happens on every request. Middleware reads the identifier, loads the record, checks expiry, and attaches the user to the request. This is the enforcement point for the whole design. A route that bypasses middleware has no session protection.

Renewal replaces the identifier while keeping the session alive. It limits the window in which a stolen identifier remains useful. Renewal happens at login, at privilege changes, and sometimes on a timer during long sessions.

Expiry has two forms. Idle expiry ends a session after a period of inactivity. Absolute expiry ends it after a fixed lifetime regardless of activity. Both matter. Idle expiry protects an unattended device. Absolute expiry forces periodic re-authentication and limits the value of a stolen identifier. [[Session-Expiration-and-Invalidation]] examines both.

Invalidation ends a session deliberately. Logout invalidates one session. A credential change should invalidate all sessions for the user. An administrator may revoke a session during incident response. These events must update server state, not just the browser.

A session may be in one of several states at any time. The following list is useful:

- Anonymous. No valid identifier is present.
- Pending. The first factor succeeded but a second factor is still required.
- Authenticated. Full access is granted at a given assurance level.
- Elevated. A step-up check raised the assurance level.
- Expired. Time limits ended the session.
- Revoked. An explicit action invalidated the session.

The pending state deserves emphasis. An application that issues a full session before multi-factor authentication has effectively skipped MFA. The pending state must grant only the ability to submit the second factor. [[Multi-Factor-Authentication]] describes this pattern.

Lifecycle management is a server responsibility. The browser can delete a cookie, but that does not end the server record. A copied identifier remains valid until the server expires or revokes it. Conversely, deleting the server record without clearing the cookie leaves a client presenting an invalid value, which is harmless but confusing.

## 2. Architecture and Technical Internals

The lifecycle can be modeled as a state diagram.

```mermaid
stateDiagram-v2
  [*] --> Anonymous
  Anonymous --> Pending: first factor passed
  Pending --> Authenticated: second factor passed
  Authenticated --> Elevated: step-up passed
  Authenticated --> Expired: idle or absolute timeout
  Elevated --> Expired: idle or absolute timeout
  Authenticated --> Revoked: logout or reset
  Elevated --> Revoked: logout or reset
  Expired --> [*]
  Revoked --> [*]
```

The diagram shows that pending sessions never grant full access directly. They move to authenticated only after all required factors. Elevated sessions are still subject to expiry and revocation.

Server records carry timestamps that drive the transitions. A creation time supports absolute expiry. A last-seen time supports idle expiry. An expiry time may be stored explicitly for efficient cleanup. A password-changed timestamp on the account supports revocation of sessions created before a credential change.

Middleware enforces the lifecycle on each request. It performs these steps in order: read the cookie, validate the identifier format, load the record, check absolute expiry, check idle expiry, update the last-seen time, and attach the user. If a check fails, the request is anonymous. Updating last-seen on every request means idle expiry is effectively a rolling window.

Renewal is implemented by generating a new identifier and record. The server copies only an allowlist of state into the new record. It invalidates the old identifier after a short overlap so concurrent requests do not fail. The overlap must be short enough that a stolen old identifier is not useful for long.

Cleanup removes expired records from the store. Some stores support native expiry, such as Redis time-to-live. A database needs a scheduled job that deletes rows older than the maximum lifetime. Cleanup is both a hygiene and a security control: an attacker with a backup should not find many live sessions.

Logout invalidates the current record and clears the browser cookie. A complete logout also rotates any cross-site token and clears client-side caches of user data. A client-only logout is not a logout in security terms; it merely hides the cookie.

Revocation of all sessions uses a user identifier as the lookup key. The store needs an index from user to session records. When a password changes, the server deletes all records for that user. The account's password-changed timestamp provides a second line of defense for records that were missed.

> [!warning]+ Pending sessions expire too
>
> A pending multi-factor challenge must have a short lifetime. If it never expires, an attacker who obtains a pending session from a password-only login may complete the second factor at leisure or find another way to escalate it.

## 3. Security Analysis

Session fixation occurs at creation. The fix is a fresh identifier after authentication and after privilege changes. Test by setting a known cookie before login and confirming the value changes.

The hijacking window is the time between theft and revocation. Short idle and absolute timeouts reduce it. Renewal further limits how long any single identifier is useful. Monitoring can detect theft and trigger revocation. [[Session-Revocation-and-Monitoring]] covers detection.

Orphaned sessions are records that remain valid after the user leaves. They arise when logout clears only the cookie or when the store lacks cleanup. An attacker with a copied identifier can use an orphaned session. Delete the record on logout and expire records on a schedule.

Stale sessions after credential change are a common flaw. If a user changes a password because they suspect compromise, all existing sessions should end. A system that keeps them alive lets the attacker continue. Store a password-changed timestamp and reject older sessions.

Pending-state escalation is subtle. If the application treats a pending session as authenticated for any endpoint, MFA is bypassed. Gate every sensitive endpoint on an assurance marker in the server record. A marker in a client-readable cookie is not acceptable.

Denial of service through session churn is possible if anonymous requests create records. Create sessions only after a meaningful event such as successful authentication. Express's `saveUninitialized: false` helps. Rate-limit endpoints that create sessions.

Concurrency problems appear during renewal. Two requests with the same identifier may both try to rotate. Use atomic store operations and a short overlap. Test with parallel requests in a local lab.

The table below maps lifecycle flaws to controls.

| Flaw | Stage | Control |
|---|---|---|
| Fixation | Creation | Fresh identifier at login |
| MFA bypass | Pending | Gate on server-side marker |
| Hijacking | Active use | Short timeouts and renewal |
| Orphaned record | Logout | Delete record and clear cookie |
| Stale session | Credential change | Reject by timestamp |
| Churn | Creation | Create only after success |

Detection includes logging each transition with a timestamp and a hashed identifier. Alert on a session created and used from very different locations shortly apart. Alert on a high rate of revocations, which may indicate incident response or an attack.

Impact analysis is direct. A session that survives logout or password change gives an attacker continued access. A pending session that escalates defeats MFA. These flaws often escape testing because developers focus on the login form.

Limitations matter. A perfect lifecycle cannot fix a broken authorization check. It cannot stop phishing that produces a legitimate session. It does not protect a cookie stolen before expiry if no monitoring detects the theft. Lifecycle is one layer.

## 4. Practical Implementation

Examples use localhost and dummy data.

### Django

Django handles most lifecycle transitions through its session and auth framework.

```python
# settings.py — local lab configuration
SESSION_COOKIE_AGE = 1800
SESSION_EXPIRE_AT_BROWSER_CLOSE = False
SESSION_SAVE_EVERY_REQUEST = True
```

`SESSION_SAVE_EVERY_REQUEST` updates the last-seen time so idle expiry works. Dependencies are Django and the session middleware. Expected behavior is that a session expires after 30 minutes of inactivity. A common error is leaving the default 2-week lifetime for a sensitive application. Verify locally by setting a short age and waiting.

A step-up marker demonstrates the pending and elevated states:

```python
# views.py — local lab example
from django.http import JsonResponse

def sensitive_action(request):
    if request.session.get("aal", 0) < 2:
        return JsonResponse({"detail": "step-up required"}, status=403)
    return JsonResponse({"detail": "ok"})
```

The marker is read from server-side session state, not from a cookie. Dependencies are Django. Expected output is a 403 until the second factor succeeds. A common error is storing the marker in a client-readable cookie. Verify locally with a dummy session.

Logout flushes the record:

```python
# views.py — local lab example
from django.contrib.auth import logout
from django.http import JsonResponse

def demo_logout(request):
    logout(request)
    return JsonResponse({"detail": "logged out"})
```

`logout` deletes the session record and clears the cookie. Dependencies are Django. Expected behavior is that the old identifier no longer loads state. Verify locally by reusing the old cookie after logout.

### Express.js

Express exposes expiry through cookie options.

```javascript
// app.js — local lab example
const session = require("express-session");

app.use(session({
  name: "lab.sid",
  secret: process.env.SESSION_SECRET,
  resave: true,          // refresh idle timer
  saveUninitialized: false,
  rolling: false,
  cookie: { secure: false, httpOnly: true, sameSite: "lax", maxAge: 1800000 }
}));
```

`resave: true` writes the session on each request, which supports idle expiry in a store without native touch. Dependencies are `express-session`. Expected output is a cookie with a 30-minute lifetime. A common error is enabling `resave` without understanding its load on the store. Verify locally with `curl -i`.

Rotation and logout demonstrate the transitions:

```javascript
// lifecycle.js — local lab example
app.post("/elevate", (req, res) => {
  req.session.aal = 2;
  req.session.save(() => res.json({ detail: "elevated" }));
});

app.post("/logout", (req, res) => {
  req.session.destroy(() => {
    res.clearCookie("lab.sid");
    res.json({ detail: "logged out" });
  });
});
```

The elevate route raises the assurance marker. The logout route destroys the record and clears the cookie. Dependencies are `express-session`. Expected output is a JSON body. A common error is clearing the cookie without calling `destroy`. Verify locally by reusing the old identifier after logout.

The vulnerable pattern keeps the session after logout:

```javascript
// VULNERABLE — do not use
app.post("/bad-logout", (req, res) => {
  res.clearCookie("lab.sid");
  res.json({ detail: "logged out" });
});
```

The server record remains valid. The secure pattern above replaces it.

## 5. Advanced Topics

Distributed cleanup needs a plan. Redis handles expiry natively. A database needs a scheduled job. The job should delete records past the absolute lifetime and log how many it removed. A growing count suggests a bug in expiry or logout.

Event-driven revocation scales better than polling. When a password changes or an administrator revokes access, the system emits an event that all application instances consume. Each instance invalidates cached session data. This avoids a stale cache serving a revoked session.

Session fixation across deployments can occur when several applications share a domain and a store. A value created by one may be trusted by another. Use distinct cookie names and rotate at login in each application.

Compliance frameworks require defined timeouts and logout. Show the configuration and tests. OWASP ASVS includes lifecycle requirements. A policy in a document is not a control unless the code enforces it.

Monitoring should cover the lifecycle. Track creations, rotations, expirations, and revocations with timestamps and hashed identifiers. A sudden drop in revocations after a release may indicate a logout bug. A rise in expirations may indicate a timeout change.

Research on session lifecycle is stable. The recommendations have not changed much: rotate at privilege change, expire on two clocks, revoke on credential change. Newer work focuses on token-based designs where revocation is harder. [[Token-Revocation-and-Rotation]] covers that side.

> [!note]+ Not executed
>
> Code examples were not run during writing. Verify session behavior with local requests and a session store inspection. Output messages are illustrative.

## Design Decisions and Trade-offs

The first decision is idle timeout length. A short timeout protects unattended devices but interrupts users who pause during work. A common range is 15 to 30 minutes for sensitive applications. Longer sessions are acceptable for low-value services. Choose based on the environment: a shared workstation needs a shorter timeout than a personal laptop.

The second decision is absolute timeout. It forces re-authentication even for active users. A common value is several hours. It limits the value of a stolen identifier and ensures periodic rechecking of account state. A very long absolute timeout effectively removes the control.

The third decision is renewal frequency. Rotating at login and privilege change is mandatory. Periodic rotation adds defense but complicates concurrent requests. If a long-lived session is required, rotate periodically with an overlap window. Keep the overlap short.

The fourth decision is cleanup strategy. Native store expiry is simplest when available. A database job is predictable but adds an operational task. Without cleanup, expired records accumulate and backups grow. Choose a mechanism that the team will actually monitor.

The fifth decision is what revokes sessions. Logout ends one. Password change should end all. Role change may end all or require re-authentication for sensitive actions. An administrator action should end the targeted session immediately. Define the matrix before implementation.

The final decision is how pending sessions expire. Give them a short lifetime, such as a few minutes. A pending session that outlives its challenge can be reused or escalated. Clear pending state after a fixed number of failed attempts as well.

## Practical Rules

- Rotate the identifier at login and privilege changes.
- Gate sensitive actions on a server-side assurance marker.
- Enforce both idle and absolute timeouts.
- Give pending multi-factor sessions a short lifetime.
- Delete the server record on logout and clear the cookie.
- Reject sessions created before a password change.
- Clean up expired records on a schedule.
- Log every lifecycle transition with a hashed identifier.

A final rule is to test the full lifecycle in one suite. Create a session, elevate it, let it expire, log out, and attempt to reuse it. A single end-to-end test catches gaps that isolated unit tests miss. Run it against the same store used in production.

## Additional Lifecycle Considerations

Sessions in real applications rarely follow a perfectly clean sequence. A user may log in on several devices, change a password from one of them, and expect the others to be handled sensibly. The lifecycle design must state what happens in each of these cases. Ambiguity here is what produces orphaned sessions and confusing support tickets.

One common question is whether a password change should log the user out of the current device. The secure answer is to revoke all sessions and issue a fresh one for the device that performed the change. This gives the user a clean state and removes any session an attacker may have created. An alternative that keeps the current session is convenient but harder to reason about during an incident.

Another question is what to do with sessions when an administrator disables an account. The session record must be invalidated immediately, not left to expire. If the application checks account status on every request, a disabled account is denied even with a live session. Both approaches are useful: revoke the records and check status as a second line of defense.

Clock accuracy matters more than it first appears. Idle and absolute timeouts depend on server time. A server with a drifting clock may expire sessions too early or too late. Use a synchronized time source and store timestamps in a consistent format, such as UTC. Avoid relying on client-supplied time for any lifecycle decision.

Session state and authorization state should be separated in the design. A session proves that a user authenticated at a certain time and assurance level. Authorization data, such as the current role, should be read from the authoritative source when a decision matters. If roles are copied into the session, a role change may not take effect until the session ends. Explicitly invalidate sessions on role change if copies are used.

Finally, consider the observability of lifecycle events. A team cannot respond to session theft it cannot see. Record a creation event, a rotation event, an expiry event, and a revocation event for each session, using a hash of the identifier. Build a dashboard that shows counts over time. A sudden change in the normal pattern is often the first sign of a problem. Track the ratio of revocations to creations as a simple health metric. A value near zero over a long period may mean that logout is broken or that users never leave the application at all during a typical work day in the environment you monitor.

## Summary

A session lifecycle moves from anonymous through pending, authenticated, and elevated states to expiry or revocation. Each transition needs a server-side control. Rotation, dual timeouts, pending expiry, and complete logout are the essentials. The next note covers [[Session-Creation-and-Renewal]].

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Session Documentation](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-26.
- [express-session Documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
