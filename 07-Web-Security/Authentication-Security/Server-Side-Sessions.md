---
title: Server-Side Sessions
aliases:
  - Stateful Sessions
  - Server Session Store
tags:
  - web-security
  - authentication
  - sessions
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Server-Side Sessions

> [!info]+ Key idea
>
> A server-side session keeps the authoritative state on the server and gives the browser only a random identifier. This makes revocation immediate and keeps sensitive state away from the client.

## 1. Fundamentals

A server-side session is a session design in which the application stores the session data on the server. The browser receives a short random identifier, usually in a cookie. On each request, the server uses that identifier to find the stored record. The record holds the account, timestamps, and any state the application needs.

This design is also called stateful authentication because the server keeps state. It contrasts with stateless authentication, where a signed token carries the state and the server verifies a signature. The two approaches are compared in [[Stateless-and-Stateful-Authentication]]. Server-side sessions are the default in many web frameworks, including Django and the common Express session middleware.

The main advantage is control. The server can invalidate a session at any time by deleting the record. It can change the data in the record without asking the client. It can keep sensitive values off the browser. These properties matter for logout, breach response, and step-up authentication.

The main cost is storage and lookup. Every request requires a read from the session store. In a multi-server deployment, the store must be shared, which adds a dependency and latency. If the store is unavailable, sessions cannot be validated. [[Distributed-Session-Storage]] addresses these operational concerns.

A session record typically contains an account identifier, a creation time, a last-seen time, an expiry time, and an assurance marker. It may also hold small pieces of application state, such as a pending multi-factor challenge or a shopping cart. It should not hold secrets such as passwords or API keys. The record is protected by access control, but it is not a secret vault.

The identifier is a bearer credential. Anyone who holds it can act as the user until it expires or is revoked. Its randomness and length are therefore critical. [[Session-Identifiers]] covers the requirements. The server should not derive the identifier from user data or from a counter.

Server-side sessions support several useful patterns. Revocation means deleting the record. Rotation means creating a new record with a new identifier and copying only the intended state. Idle expiry means checking the last-seen time on each request. Step-up authentication means raising an assurance marker in the record after a second factor succeeds.

A useful mental model is a coat check. The browser holds a ticket with a random number. The server holds the coat and the record. Anyone who steals the ticket can claim the coat, so the ticket must be hard to guess and hard to steal. Losing the ticket does not reveal what the coat looks like, just as stealing an identifier does not reveal the account password.

## 2. Architecture and Technical Internals

The following diagram shows the components of a server-side session system.

```mermaid
flowchart TD
  B["Browser holds cookie"] --> A["Application middleware"]
  A --> S["Session store"]
  S --> R["Session record"]
  R --> U["Account data"]
  A --> P["Policy checks"]
  P --> D["Decision to allow or deny"]
```

The browser sends the cookie. Middleware extracts the identifier, validates its format, and looks up the record in the store. The record is loaded and checked against policy, including expiry and assurance level. The application then allows or denies the request.

Storage engines vary. A database table is durable and easy to query but adds disk latency. An in-memory cache such as Redis is fast and supports native expiry but adds a service dependency. A local in-memory store is fastest but only works with one process. Signed cookies move the state to the client and are not server-side sessions in the strict sense. Choose the engine based on scale and durability needs.

The session table, when a database is used, has columns for the identifier hash, the record data, an expiry timestamp, and a last-seen timestamp. Storing a hash of the identifier limits the value of a backup leak. Lookup uses the hash. The record data may be serialized as JSON or a framework-specific format. Deserialization must be safe: never deserialize arbitrary classes from a client-controlled value.

Middleware is the enforcement point. It must run on every protected request. It reads the cookie, rejects malformed identifiers, loads the record, checks expiry, updates the last-seen time, and attaches the user to the request. If any step fails, the request is anonymous. Middleware must not create a new session for an unknown identifier on a protected route, because that enables probing.

Rotation is a key operation. On login, the server creates a new identifier and record, discarding any state set before authentication. This prevents session fixation. On privilege change, such as a step-up factor, the server rotates again or at least updates the assurance marker. Copying all old state into the new record can carry attacker-controlled values, so copy only an allowlist of fields.

Expiry has two forms. Idle expiry resets a timer on each request. Absolute expiry ignores activity and ends the session at a fixed time. Both should be enforced. Absolute expiry requires a stored creation timestamp that is never moved. Idle expiry uses a last-seen timestamp that advances.

Concurrency needs attention. Two requests may arrive with the same identifier at the same time. If both rotate the identifier, one will win and the other may break. Use atomic operations in the store and a short overlap window where both identifiers are accepted. [[Concurrent-Sessions]] examines the broader problem of multiple sessions per account.

> [!important]+ Cookie is only a pointer
>
> In a server-side design the cookie should hold only the identifier. Do not put user roles, balances, or permissions in the cookie. Those values belong in the server record, where they cannot be edited by the client.

## 3. Security Analysis

Session hijacking is the primary threat. An attacker who steals the identifier can load the record and act as the user. Controls are `HttpOnly` and `Secure` cookies, TLS, short idle and absolute timeouts, rotation, and monitoring for unusual use. [[Secure-Cookie-Attributes]] covers the attributes.

Fixation is prevented by rotation at login. A server that accepts an identifier chosen by the client and simply attaches the authenticated user to it is vulnerable. The fix is to create a fresh record and identifier after authentication and to ignore the pre-login identifier. Test this by setting a cookie before login and confirming it changes.

Store exposure is a concern. A database backup containing session records gives an attacker usable identifiers unless they are hashed. Restrict access, expire records promptly, and store only hashes where the lookup supports it. Encrypt the store if policy requires it.

Deserialization risks arise when session records are serialized objects. A framework that accepts arbitrary class names from a stored value can be tricked into executing code if an attacker can write to the store. Use JSON or a framework-safe serializer. Never accept a serialized object from a client.

Denial of service is possible if session creation is unbounded. An attacker who can create unlimited anonymous sessions may fill the store. Set `saveUninitialized: false` in Express and create sessions only after a meaningful event. Apply rate limits to endpoints that create sessions.

Cross-site request forgery exploits automatic cookie sending. Server-side sessions do not fix CSRF. Use SameSite cookies and a synchronizer token. The CSRF notes in Chapter 2 develop this defense.

Session fixation through subdomains is possible when a cookie is scoped too broadly. An attacker who controls a sibling subdomain may set a value that the parent application accepts. Regenerate at login and scope the cookie narrowly.

The table below maps threats to controls.

| Threat | Root cause | Control |
|---|---|---|
| Hijacking | Identifier theft | Secure cookies and short lifetime |
| Fixation | No rotation at login | Fresh record and identifier |
| Store leak | Plain identifiers in store | Hash identifiers and restrict access |
| Deserialization | Unsafe serializer | JSON or framework-safe format |
| Resource exhaustion | Unlimited sessions | Create only after success |
| CSRF | Automatic cookies | SameSite and tokens |

Detection includes logging session creation, rotation, expiry, and revocation. Alert on an identifier used from two distant locations in a short time. Record a hash of the identifier, not the value. Alert on a high rate of session creation, which suggests an attack on the store.

Impact analysis is direct. A stolen server-side session grants access until it is revoked. Because revocation is immediate, a monitoring system that detects theft can cut off the attacker. This is an advantage over stateless tokens, where revocation is harder.

Limitations matter. Server-side sessions require a shared store in distributed systems. They add a lookup latency. They do not fix authorization flaws. They do not prevent phishing that returns a valid session. Treat them as one component of an authentication design.

## 4. Practical Implementation

Examples use localhost and dummy data.

### Django

Django stores sessions in a configurable engine. The database engine is the default in many projects.

```python
# settings.py — local lab configuration
SESSION_ENGINE = "django.contrib.sessions.backends.db"
SESSION_COOKIE_AGE = 1800
SESSION_EXPIRE_AT_BROWSER_CLOSE = False
SESSION_SAVE_EVERY_REQUEST = True
```

`SESSION_SAVE_EVERY_REQUEST` updates the last-seen time on each request, which supports idle expiry. Dependencies are Django and the session middleware. Expected behavior is a row in the `django_session` table with an expiry timestamp. A common error is disabling the middleware, which leaves cookies without validation. Verify locally by logging in and inspecting the table with the Django shell.

Session data is accessed through the request object:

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
    login(request, user)
    request.session["aal"] = 1
    request.session.set_expiry(1800)
    return JsonResponse({"detail": "ok"})
```

`login` cycles the key. The assurance marker is stored in server-side state, not in the cookie. `set_expiry` sets an idle window. Dependencies are Django. Expected output is a success body with a new cookie. A common error is storing the whole user object in the session. Store only the identifier and small markers. Verify locally with `curl -i` and a Django shell query.

Logout deletes the record:

```python
# views.py — local lab example
from django.contrib.auth import logout
from django.http import JsonResponse

def demo_logout(request):
    logout(request)
    return JsonResponse({"detail": "logged out"})
```

`logout` flushes the session and clears the cookie. Dependencies are Django. Expected behavior is that the old identifier no longer loads any record. A common error is clearing only the browser cookie in JavaScript. Verify locally by reusing the old cookie after logout and confirming anonymous access.

### Express.js

Express uses a session store that can be swapped for Redis.

```javascript
// app.js — local lab example
const session = require("express-session");
const RedisStore = require("connect-redis").default;
const Redis = require("ioredis");

const client = new Redis();
app.use(session({
  store: new RedisStore({ client }),
  name: "lab.sid",
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { secure: false, httpOnly: true, sameSite: "lax", maxAge: 1800000 }
}));
```

This configuration stores sessions in a local Redis instance. Dependencies are installed with `npm install express-session connect-redis ioredis`. The default in-memory store is unsuitable for production. Expected behavior is a key in Redis for each session. A common error is forgetting to set a strong secret. Verify locally with `redis-cli keys '*'` after a login.

Rotation at login uses `regenerate`:

```javascript
// login.js — local lab example
app.post("/login", async (req, res) => {
  const { username, password } = req.body;
  const user = await findLocalUser(username);
  const ok = user ? await verifyPassword(user.hash, password) : false;
  if (!ok) return res.status(401).json({ detail: "Invalid credentials" });
  req.session.regenerate(() => {
    req.session.userId = user.id;
    req.session.aal = 1;
    req.session.cookie.maxAge = 1800000;
    res.json({ detail: "ok" });
  });
});
```

`regenerate` creates a fresh identifier and record. Only allowlisted fields are copied. Dependencies are `express-session`. Expected output is a success body with a new cookie. A common error is copying the entire old session object, which can carry attacker-controlled values. Verify locally with a dummy account.

The vulnerable pattern stores state in the cookie without a server record:

```javascript
// VULNERABLE — do not use
res.cookie("role", "admin", { httpOnly: true });
```

A client can edit this value. The server-side record above replaces it.

## 5. Advanced Topics

Store selection depends on scale. A single process can use memory. Multiple processes need a shared store. Redis is common for its speed and expiry support. A database is durable and easy to audit but slower. Some systems use both: a fast cache with database persistence. Document the choice and its failure behavior.

High availability adds complexity. If the session store is down, no request can be validated. Options include failing open, which creates security risk, or failing closed, which causes an outage. A replicated store with a short failover window reduces both risks. Test failure behavior in a lab before relying on it.

Session fixation across frameworks can occur when several applications share a domain. A cookie set by one application may be read by another. Use distinct cookie names and narrow `Domain` and `Path` values. Rotate at login in every application.

Hash-at-rest design stores a digest of the identifier rather than the value. Lookup hashes the cookie value and queries by digest. A leaked backup then contains no usable identifiers. The trade-off is that the application cannot display the identifier for support purposes, which is usually acceptable.

Session data minimization reduces exposure. Store an account identifier and small markers. Load other data from the primary database when needed. A large session record increases store cost and the chance that stale data is used after a change.

Revocation architecture should be explicit. Deleting a record ends one session. Deleting all records for a user ends all sessions. A `password_changed_at` timestamp lets the application reject records created before a credential change. [[Session-Revocation-and-Monitoring]] expands this.

Compliance frameworks often require that sessions be invalidated on logout and after a period of inactivity. Show enforcement in code and tests. A policy in documentation without enforcement is not a control. OWASP ASVS includes relevant requirements.

Research on session stores focuses on consistency and latency. Strong consistency makes revocation immediate but slows writes. Eventual consistency improves speed but can leave a revoked session valid briefly. Choose based on the sensitivity of the application.

> [!note]+ Not executed
>
> Examples were not run during writing. Redis key output and cookie attributes are described from documentation. Verify option names against installed library versions.

## Design Decisions and Trade-offs

The first decision is whether to use server-side sessions at all. They give immediate revocation and keep state off the client. They cost a store and a lookup. For a traditional web application with server-rendered pages, the trade-off strongly favors server-side sessions. For a distributed API consumed by many clients, signed tokens may be simpler.

The second decision is the store. Memory is fast but breaks with multiple processes. A database is durable and familiar but adds latency. Redis is fast and supports expiry but is another service to operate. Choose based on the deployment model, and plan for the store's failure. A system that cannot survive a store outage will eventually face one.

The third decision is identifier hashing. Storing hashes protects backups but complicates support. Most teams can live without seeing the raw identifier. If support needs to correlate a user with a session, log a hash of the identifier and correlate on that value.

The fourth decision is rotation scope. Rotating at login is non-negotiable. Rotating periodically reduces the window of theft but complicates concurrent requests. A short overlap where both identifiers work avoids broken requests. Copy only a small allowlist of state into the new record.

The fifth decision is what data lives in the record. Minimizing data reduces exposure and stale state. If a user's role changes, a role stored in the session may remain outdated until the session ends. Load authorization data from the authoritative source on sensitive requests, or invalidate sessions on role change.

The final decision is logout behavior. Deleting the record is the real logout. Clearing the cookie is only browser hygiene. A system that does both is robust. A system that does only one leaves a usable credential on one side of the boundary.

## Practical Rules

- Keep the cookie as a pointer; store state on the server.
- Generate identifiers with a secure random source.
- Rotate the identifier at login and privilege changes.
- Use a shared store when more than one process serves requests.
- Store only minimal, non-secret data in the record.
- Hash identifiers at rest where lookup supports it.
- Enforce both idle and absolute expiry.
- Delete the server record on logout.

A final rule is to test revocation after a credential change. Change a password, then try to use a session created before the change. The session must be rejected. This test catches a common gap in otherwise well-designed systems. Run it for each session store configuration, because an in-memory store and a shared store can behave differently under a deployment change, a restart, or a sudden failover event.

## Summary

Server-side sessions keep authoritative state on the server and give the browser only an identifier. They support immediate revocation and keep secrets off the client. The store, rotation, expiry, and logout design determine the strength of the implementation. The next note covers [[Session-Identifiers]].

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Session Documentation](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-26.
- [express-session Documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [connect-redis Documentation](https://github.com/redis-developer/connect-redis) — Redis and Express community. Accessed 2026-11-26.
- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
