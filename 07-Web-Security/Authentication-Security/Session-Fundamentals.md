---
title: Session Fundamentals
aliases:
  - Web Session Basics
  - Session State
tags:
  - web-security
  - authentication
  - sessions
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Session Fundamentals

> [!info]+ Key idea
>
> A session is a server-side record of a successful authentication that lets later requests skip the full login. HTTP is stateless, so the browser carries only an identifier, while the server holds the state.

## 1. Fundamentals

A web session is a period of interaction between a browser and a server during which the server remembers a user. Because HTTP is stateless, each request arrives without knowledge of earlier requests. The session mechanism supplies that memory. After a successful login, the server creates a session record and gives the browser an identifier. The browser sends that identifier on later requests. The server looks up the record and treats the request as coming from the same user.

The session identifier is a random value. It is not the password, and it is not the user identifier. It is a bearer value: anyone who holds it can act as the user for the lifetime of the session. This is why protecting the identifier is as important as protecting the password. [[Session-Identifiers]] examines the properties it must have.

Sessions solve several problems. They avoid asking for credentials on every page. They allow the server to store per-user state such as a shopping cart or a step-up authentication marker. They give the application a place to enforce expiry and revocation. Without sessions, every request would need a full credential check or a self-contained token.

Two broad designs exist. In a stateful design, the server stores a record and the browser holds only the identifier. The record can live in memory, in a database, or in a cache. In a stateless design, the server issues a signed token that carries the state, and the browser returns the token. Each request is verified by checking a signature instead of looking up a record. The trade-offs are compared in [[Stateless-and-Stateful-Authentication]].

Sessions are not authentication itself. Authentication proves identity at a moment. A session preserves that proof across requests. If the session is stolen, the attacker inherits the proof without ever authenticating. This distinction explains why session security is a major part of authentication security.

The session lifecycle has five stages. Creation happens after successful authentication. Use happens on each request. Renewal happens periodically to limit the window of a stolen identifier. Expiration ends the session after inactivity or an absolute time. Invalidation ends it at logout or after a credential change. [[Session-Lifecycle]] develops each stage.

Sessions interact with cross-site request forgery (CSRF). Because the browser attaches cookies automatically, a malicious site can cause a request that carries the session cookie. CSRF defenses such as SameSite cookies and synchronizer tokens are required. The vulnerability class is covered in `07-Web-Security/Common-Vulnerabilities/` through the CSRF notes.

A session is a trust boundary. The browser is not trusted. The network is not trusted. The cookie is a bearer credential that crosses both. Transport Layer Security (TLS) protects it in transit, and cookie attributes protect it at rest in the browser. [[Secure-Cookie-Attributes]] covers those attributes.

## 2. Architecture and Technical Internals

A typical stateful session flow involves the browser, the application, and a session store. The following diagram shows the sequence.

```mermaid
sequenceDiagram
  participant B as Browser
  participant A as Application
  participant S as Session store
  B->>A: POST login credentials
  A->>A: Verify password
  A->>S: Create session record
  S-->>A: Return session identifier
  A-->>B: Set-Cookie with identifier
  B->>A: GET profile with cookie
  A->>S: Look up identifier
  S-->>A: Return user and state
  A-->>B: Render profile
```

After login, the server creates a record with a random identifier and stores user data such as the account number, the authentication assurance level, and a creation timestamp. It returns the identifier in a `Set-Cookie` header. On later requests, the browser sends the cookie. The application looks up the record and loads the state.

The session store can be local memory, a database, or an in-memory cache. Local memory is simple but fails when there are multiple application processes or servers, because a request may land on a different process. A shared store such as Redis or a database table solves this. [[Distributed-Session-Storage]] covers the design.

Cookie attributes control how the browser handles the identifier. `HttpOnly` stops JavaScript from reading it, which limits the damage from cross-site scripting (XSS). `Secure` prevents it from being sent over plain HTTP. `SameSite` reduces CSRF exposure. `Path` and `Domain` limit where it is sent. [[Cookie-Based-Sessions]] and [[Secure-Cookie-Attributes]] explain the details.

Session lookup must happen on every protected request. Middleware reads the cookie, validates the identifier format, and loads the record. If no valid record exists, the request is treated as anonymous. The middleware must reject malformed identifiers early and must not create a new session for an unknown identifier on a protected route, because that would help an attacker probe identifiers.

Session data should be minimal. Store the account identifier, an assurance marker, and timestamps. Do not store passwords, secrets, or large objects. Data in a server-side record is more protected than data in a client-side token, but it is still exposed to anyone who can read the store. Keep it small.

Idle timeout and absolute timeout serve different purposes. Idle timeout ends a session after a period of inactivity. Absolute timeout ends it after a fixed lifetime regardless of activity. Use both. Idle timeout limits the window on an unattended device. Absolute timeout forces periodic re-authentication and limits the value of a stolen identifier.

Session renewal regenerates the identifier while preserving the state. This limits the window in which a stolen identifier remains useful. Regenerate at login, after a privilege change, and periodically during a long session. [[Session-Creation-and-Renewal]] describes the mechanics.

> [!important]+ Bearer value rule
>
> Treat the session identifier exactly like a password. Never place it in a URL, never log it, never expose it to JavaScript when `HttpOnly` can prevent it, and never include it in a referrer header.

## 3. Security Analysis

Session hijacking is the primary threat. An attacker who obtains a valid identifier can act as the user. The identifier can be stolen through XSS, network sniffing on plain HTTP, a leaked log, or a referrer header. Controls are `HttpOnly`, `Secure`, TLS, short lifetime, renewal, and logging of new-device use. [[Session-Revocation-and-Monitoring]] covers detection.

Session fixation is a different attack. The attacker sets a known identifier in the victim's browser before login, then waits for the server to associate that identifier with the authenticated user. The attacker reuses the known identifier to gain access. The fix is to regenerate the identifier at login and at every privilege change. A server that accepts identifiers from a query string is especially vulnerable.

Prediction is possible if the identifier is not random. Sequential numbers, timestamps, and values derived from the user identifier can be guessed. Generate identifiers with a cryptographically secure random source and at least 128 bits of entropy. Test that two sessions get different values.

Session enumeration can occur if error behavior differs for known and unknown identifiers. Keep responses uniform. Do not create a new session for an unknown identifier on a protected route. Rate-limit requests with malformed identifiers.

Cross-site request forgery exploits the browser's automatic cookie attachment. SameSite cookies reduce the risk. Synchronizer tokens provide a stronger defense. An application that relies only on a cookie for state-changing requests is vulnerable. The CSRF notes in Chapter 2 cover the mechanisms.

Cross-site scripting can read a cookie if `HttpOnly` is absent. With `HttpOnly`, script cannot read the identifier directly, although it can still make requests that carry it. CSP and output encoding remain necessary. Cookie attributes limit the impact; they do not fix XSS.

Session storage exposure matters. A database backup that contains active sessions gives an attacker usable identifiers. Store only hashes of identifiers if the store supports lookup by hash, or encrypt the store. Limit access and expire old records promptly.

The table below maps threats to controls.

| Threat | Root cause | Control |
|---|---|---|
| Hijacking | Identifier theft | `HttpOnly`, `Secure`, TLS, short life |
| Fixation | No rotation at login | Regenerate identifier |
| Prediction | Weak randomness | Secure random source |
| Enumeration | Distinct responses | Uniform handling and rate limits |
| CSRF | Automatic cookie sending | SameSite and tokens |
| Storage leak | Plain identifiers in store | Hash or restrict access |

Detection includes logging a session creation, a new-device use, an idle expiration, and a revocation. Alert on one identifier used from very different locations shortly apart, which suggests theft. Alert on a high rate of session fixation attempts, visible as many logins with pre-set identifiers.

Impact analysis is direct. A stolen session gives the attacker the victim's access without needing credentials. For an administrative account, that means full compromise. Session flaws often combine with other issues: an XSS flaw becomes account takeover when the cookie is readable.

Limitations matter. Sessions do not fix authorization bugs. They do not stop phishing that returns a valid session. They can be bypassed through alternate routes that issue sessions without proper checks. Treat session security as one layer.

## 4. Practical Implementation

Both examples use localhost and dummy users. They rely on maintained session libraries.

### Django

Django provides a session framework backed by a configurable engine.

```python
# settings.py — local lab configuration
SESSION_ENGINE = "django.contrib.sessions.backends.db"
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SECURE = False  # local HTTP only
SESSION_COOKIE_SAMESITE = "Lax"
SESSION_COOKIE_AGE = 1800
SESSION_EXPIRE_AT_BROWSER_CLOSE = False
```

The database engine stores session records server-side. `HTTPONLY` blocks script access. `SECURE` must be true in production behind HTTPS. `SAMESITE=Lax` reduces CSRF risk. The age sets a 30-minute window. Dependencies are Django and its session middleware. Expected behavior is a cookie named `sessionid` with the stated attributes. A common error is leaving `SECURE=False` in production. Verify locally with `curl -i` against `http://127.0.0.1:8000/login`.

Login rotates the identifier through the framework:

```python
# views.py — local lab example
from django.contrib.auth import authenticate, login
from django.http import JsonResponse

def demo_login(request):
    user = authenticate(
        request,
        username=request.POST.get("username", ""),
        password=request.POST.get("password", "")
    )
    if user is None:
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    login(request, user)  # cycles the session key
    return JsonResponse({"detail": "ok"})
```

Django's `login` function cycles the session key when a session already exists, which prevents fixation. Dependencies are Django. Expected output is a success body and a new cookie. A common error is manually setting `request.session["user"]` without calling `login`, which skips rotation. Verify locally by capturing the cookie before and after login.

### Express.js

Express uses `express-session` with a configurable store.

```javascript
// app.js — local lab example
const session = require("express-session");

app.use(session({
  name: "lab.sid",
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { secure: false, httpOnly: true, sameSite: "lax", maxAge: 1800000 }
}));
```

The secret signs the cookie to prevent tampering. `resave: false` and `saveUninitialized: false` avoid creating sessions for anonymous requests. The cookie settings mirror the Django example. Dependencies are installed with `npm install express-session`. The default store is in memory, which is not suitable for production. Expected output is a cookie named `lab.sid`. A common error is storing the secret in source code. Verify locally with `curl -i`.

Regenerate the identifier at login:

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
    res.json({ detail: "ok" });
  });
});
```

`regenerate` creates a new identifier and discards the old session data. Dependencies are `express-session`. Expected output is a success body and a new cookie. A common error is copying data from the old session into the new one without review, which can carry an attacker's pre-set values. Verify locally with a dummy account.

The vulnerable pattern accepts a client-supplied identifier:

```javascript
// VULNERABLE — do not use
app.get("/profile", (req, res) => {
  const sid = req.query.sid;
  const user = sessions[sid];
  res.json(user);
});
```

This enables fixation and hijacking. The library-based flow above replaces it.

## 5. Advanced Topics

Distributed sessions require a shared store. Redis is common because it offers low latency and expiry. The store must be reachable from every application instance. A local in-memory store causes requests to fail when they land on another instance. [[Distributed-Session-Storage]] compares options.

Stateless sessions use signed tokens instead of server records. They scale without a shared store but are hard to revoke. A hybrid design keeps a short-lived access token and a server-side refresh record. [[Stateless-and-Stateful-Authentication]] analyzes the trade-off.

Session fixation across subdomains is a subtle risk. A cookie scoped to a parent domain may be set by a sibling application. An attacker who controls a subdomain can set a known identifier for the parent. Use a restrictive `Domain` attribute and regenerate at login. [[Secure-Cookie-Attributes]] covers scoping.

Session pinning describes an attacker who fixes an identifier but does not know the victim's credentials. Rotation at login defeats it. Another variant uses a logout-then-login sequence to reuse an identifier. Always regenerate on privilege change, not only on first login.

Monitoring session behavior is valuable. Track a session identifier's first-seen address and user agent. A sudden change suggests theft. Require step-up authentication when a change is detected. Store only a hash of the identifier in logs.

Session storage encryption protects backups. If identifiers are stored in plaintext, anyone with a backup can use them while they are valid. Store a hash of the identifier and look up by hash, or encrypt the store with a managed key. Weigh this against lookup performance.

Compliance frameworks often require idle timeouts and logout. OWASP ASVS includes session lifecycle requirements. Document the chosen timeouts and show that they are enforced. A policy that exists only in documentation is not a control.

Research on session security is mature. The core recommendations have been stable for years: random identifiers, rotation, secure cookies, expiry, and revocation. Newer work focuses on token-based designs and browser privacy changes that affect cookies. Follow standards rather than trends.

> [!note]+ Not executed
>
> Configuration examples were not run during writing. Verify cookie attributes with a local `curl -i` request. The output attributes described here are from documentation, not a captured response.

## Design Decisions and Trade-offs

The first decision is storage. A server-side record gives strong control over revocation and lets the application store arbitrary state. It requires a shared store and adds a lookup on every request. A signed client-side token removes the store but makes revocation difficult. Choose based on how quickly you must be able to cut off access.

The second decision is identifier placement. A cookie is sent automatically, which is convenient and creates CSRF risk. An `Authorization` header is explicit, which suits APIs and avoids CSRF but requires JavaScript handling and exposes the token to script. Web applications usually use cookies; APIs usually use headers. Mixing the two without a clear policy creates gaps.

The third decision is lifetime. Short sessions reduce the value of a stolen identifier but require frequent re-authentication. Long sessions improve usability but increase exposure. Use an idle timeout for unattended devices and an absolute timeout to force periodic renewal. Step-up authentication lets you keep a long session for low-value actions while protecting sensitive ones.

The fourth decision is where to rotate. Rotation at login is mandatory. Rotation at privilege change is also important. Periodic rotation reduces the window of theft but adds complexity because concurrent requests may use the old identifier. A small overlap window avoids breaking legitimate requests.

The fifth decision is what to log. Logging full identifiers creates a secret in the log system. Logging a hash of the identifier supports investigation without exposing a usable value. Record creation, use from a new location, expiry, and revocation. Avoid logging cookie headers verbatim.

The final decision is the logout design. Logout must invalidate the server record and clear the cookie. A client-only logout that deletes the cookie leaves the server record valid until expiry, so a copied identifier still works. Implement both sides.

## Practical Rules

- Generate identifiers with a secure random source.
- Regenerate the identifier at login and privilege changes.
- Set `HttpOnly`, `Secure`, and `SameSite` on session cookies.
- Use both idle and absolute timeouts.
- Keep session state minimal and free of secrets.
- Store hashes of identifiers in logs.
- Use a shared store for multi-process deployments.
- Invalidate the server record on logout, not only the browser cookie.

A final rule is to test fixation explicitly. Set a known cookie value before login, complete login, and assert that the identifier changed. This single test catches a common and damaging flaw. Add it to the authentication test suite. A second test should assert that logout invalidates the server record, not only the browser cookie. Together these two checks cover the most frequent session implementation errors. Run them on every release that touches authentication middleware, because a small refactor can silently remove rotation or revocation. Keep the tests fast enough that developers do not skip them. Review them when the session library is upgraded, since default behavior can change between versions. Confirm the cookie attributes and timeouts again at the same time.

## Summary

A session preserves authentication across stateless HTTP requests. The browser holds a random identifier and the server holds the state. Rotation, secure cookies, expiry, and revocation are the core controls. The next note covers [[Server-Side-Sessions]].

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [Django Session Documentation](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-26.
- [express-session Documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [MDN Web Docs: Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — Mozilla. Accessed 2026-11-26.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
