---
title: Session Identifiers
aliases:
  - Session ID
  - Session Token Value
tags:
  - web-security
  - authentication
  - sessions
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Session Identifiers

> [!info]+ Key idea
>
> A session identifier is a random bearer value that points to server-side session state. It must be unpredictable, long, and protected from disclosure, because anyone who holds it can act as the user.

## 1. Fundamentals

A session identifier is the value that links a browser to a session record on the server. It is usually stored in a cookie and sent on every request. The server uses it as a lookup key. The identifier carries no meaning by itself; it is an opaque pointer.

The identifier is a bearer credential. This means possession is enough to use it. There is no additional proof such as a signature from the client or a device bound to the value. Anyone who copies the value can present it and be treated as the user until it expires or is revoked. This is the central reason session identifiers need strong protection.

Four properties define a good identifier. It must be random, so an attacker cannot guess it. It must be long, so a brute-force search is impractical. It must be unique, so two sessions never collide. It must be opaque, so it reveals nothing about the user or the system. A sequential counter, a timestamp, or a value derived from a user name fails all four.

Length is measured in bits of entropy, not characters. A value with 128 bits of entropy is the common target. A 32-byte random value encoded as hexadecimal produces 64 characters and 256 bits of entropy, which is ample. Encoding does not add entropy; it only changes representation. A long string made from a predictable source is still weak.

Session identifiers differ from user identifiers. A user name or account number is not secret and often appears in URLs and logs. A session identifier is secret and should never appear in a URL, a log, or a referrer header. Confusing the two leads to designs that place the session value in a query string, where browser history and proxy logs capture it.

Rotation changes the identifier while preserving the session state. It happens at login and at privilege changes. Rotation limits the window in which a stolen identifier remains useful. It also defeats session fixation, where an attacker sets a known value before login. [[Session-Creation-and-Renewal]] covers rotation mechanics.

Identifiers appear in several designs. In a server-side session, the value is a short random key. In a stateless token, the value is a signed structure. In an opaque token used by an API, the value may be a random string that the server introspects. This note focuses on the random pointer used with server-side sessions.

A helpful analogy is a ticket number at a cloakroom. The number means nothing on its own, but the attendant can use it to find your coat. If the numbers are sequential, you can guess other tickets. If the number is written on a postcard anyone can read, it can be copied. Randomness and secrecy are the whole design.

## 2. Architecture and Technical Internals

Generation must use a cryptographically secure random number generator (CSPRNG). Such a generator draws entropy from the operating system and is designed to be unpredictable. In Python, `secrets.token_urlsafe` or `os.urandom` are appropriate. In Node.js, `crypto.randomBytes` is appropriate. General-purpose random functions such as `Math.random` or Python's `random` module are not.

The following diagram shows the lifecycle of an identifier.

```mermaid
flowchart TD
  A["CSPRNG generates bytes"] --> B["Encode to safe string"]
  B --> C["Store hash in session store"]
  B --> D["Set cookie with value"]
  D --> E["Browser sends on requests"]
  E --> F["Server hashes and looks up"]
  F --> G["Rotate at login or privilege change"]
  G --> A
```

The generator produces bytes, which are encoded into a string safe for HTTP headers. The server stores a hash of the value in the session store and sends the raw value in the cookie. On each request, the server hashes the presented value and looks up the record. Rotation generates a new value and discards the old one after a short overlap.

Encoding choices matter. Base64 URL-safe encoding produces a compact string that is safe in headers and cookies. Hexadecimal is simple but twice as long. Whichever is used, the decoder must be strict. A server that accepts malformed identifiers and normalizes them can be fooled into treating different values as the same session.

Validation before lookup prevents abuse. Check the length and character set of the presented value before querying the store. Reject anything malformed. This stops an attacker from sending huge strings to the lookup path and reduces the chance of parsing bugs. Do not create a new session for a malformed identifier.

Hashing at rest protects backups. If the store holds raw identifiers, anyone with a database dump can use them while they are valid. Storing a SHA-256 digest of the identifier and looking up by digest removes that risk. A keyed hash adds a secret but introduces rotation complexity. For random high-entropy identifiers, an unkeyed hash is sufficient.

Transmission is almost always through a cookie. The cookie should carry only the identifier and have `HttpOnly`, `Secure`, and `SameSite` attributes. [[Secure-Cookie-Attributes]] explains each. An identifier in a URL appears in browser history, server logs, and the `Referer` header. Never place it in a query string or path segment.

Rotation requires atomicity. If two requests arrive with the same identifier and both attempt rotation, the store must handle it. Use an atomic operation that invalidates the old value and creates the new one. A short overlap where both work prevents a legitimate request from failing. [[Concurrent-Sessions]] discusses multiple sessions per account.

Framework behavior varies. Django generates a 32-character session key from a secure source and stores it in the configured backend. Express session middleware generates a value using a secure generator and signs the cookie to prevent tampering. In both cases, application code should not generate its own identifier unless it has a specific reason.

> [!important]+ Entropy is not length
>
> A 64-character string built from a timestamp and a user name has almost no entropy. A 32-character string from a secure random source has plenty. Always judge identifiers by how they were generated, not how long they look.

## 3. Security Analysis

Prediction is the oldest attack. If the identifier is sequential or time-based, an attacker can guess another user's value. Use a CSPRNG with at least 128 bits of entropy. Test by generating many identifiers and confirming no pattern.

Brute force becomes possible with weak generators. If the identifier has only 32 bits of entropy, an attacker can test a large fraction of the space. A 128-bit value makes this impossible within any practical time. Do not reduce entropy for convenience.

Leakage is the most common real problem. Identifiers appear in URLs when developers pass them as query parameters. They appear in logs when a framework logs full request headers. They appear in referrer headers when a page with a token in its URL loads an external resource. Never put the identifier in a URL. Configure log scrubbing for cookie headers. Set a restrictive referrer policy.

Fixation happens when the server accepts a client-chosen identifier at login. Rotate at login and ignore any pre-existing value. Test by setting a known cookie before login and checking that it changes. A server that accepts identifiers from a query string is especially vulnerable.

Collision is unlikely with a good generator but must be handled. If a generated identifier already exists, generate another rather than overwriting the existing session. Frameworks usually do this. A custom implementation should check and retry.

Session theft through cross-site scripting is limited by `HttpOnly`. Without that attribute, script can read `document.cookie` and exfiltrate the identifier. With it, script cannot read the value directly. The identifier can still be used by requests the script makes, so output encoding and CSP remain necessary.

The table below maps threats to controls.

| Threat | Root cause | Control |
|---|---|---|
| Prediction | Sequential or weak value | CSPRNG with 128 bits |
| Brute force | Low entropy | Long random value |
| Leakage | URL, logs, referrer | Cookie only and log scrubbing |
| Fixation | No rotation at login | Rotate identifier |
| Collision | Poor uniqueness handling | Check and retry |
| Script theft | Missing HttpOnly | Set HttpOnly cookie |

Detection relies on logs that contain hashes, not raw values. Alert on an identifier used from two distant locations in a short period. Alert on a high rate of malformed identifiers, which suggests probing. Track rotation events and confirm they occur at login.

Impact analysis is direct. A stolen identifier gives the attacker the victim's session. Because it is a bearer value, no further proof is needed. Revocation is the only remedy once theft is detected, which is why monitoring matters.

Limitations deserve emphasis. A perfect identifier cannot protect a value sent over plain HTTP. It cannot stop a user from pasting it into a chat. It does not fix authorization flaws. Treat identifier strength as one requirement among several.

## 4. Practical Implementation

Examples use localhost and dummy data. They rely on framework or standard-library generators.

### Django

Django generates session keys through its session backend.

```python
# views.py — inspect the generated key locally
from django.contrib.sessions.backends.db import SessionStore

s = SessionStore()
s["demo"] = "lab-only"
s.create()
print(len(s.session_key), s.session_key[:8])
```

`SessionStore.create` generates a key with the framework's secure generator and saves a new record. Expected output is a 32-character key; only the prefix is printed. Dependencies are Django and the database backend. A common error is assigning a custom session key from application code. Verify locally with a Django shell.

Rotation at login is handled by `login`, but explicit rotation is available:

```python
# views.py — local lab example
from django.contrib.auth import login
from django.http import JsonResponse

def demo_login(request):
    user = authenticate_user_from_local_form(request)
    if user is None:
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    prior = request.session.session_key
    login(request, user)
    assert request.session.session_key != prior
    return JsonResponse({"detail": "ok"})
```

The assertion demonstrates that the key changed. In production, log a rotation event rather than using an assertion. Dependencies are Django. Expected output is a new cookie value. A common error is calling `cycle_key` without updating the user state, which loses the login. Verify locally by comparing cookie values before and after login.

### Express.js

Node's crypto module provides the generator.

```javascript
// sid.js — local lab example
const crypto = require("crypto");

function newSessionId() {
  return crypto.randomBytes(32).toString("base64url");
}
```

This function produces 32 random bytes encoded as a URL-safe base64 string. Dependencies are built in. Expected output is a 43-character string. A common error is using `Math.random().toString(36)`, which is predictable. Verify locally by generating two values and confirming they differ.

The session middleware generates the identifier automatically:

```javascript
// app.js — local lab example
const session = require("express-session");

app.use(session({
  name: "lab.sid",
  secret: process.env.SESSION_SECRET,
  genid: () => newSessionId(),
  resave: false,
  saveUninitialized: false,
  cookie: { secure: false, httpOnly: true, sameSite: "lax" }
}));
```

The `genid` option supplies the custom generator. Dependencies are `express-session`. Expected output is a cookie containing the generated value. A common error is returning a value with characters that break the cookie header. Verify locally with `curl -i`.

Hashing at rest can be added in a custom store:

```javascript
// store.js — local lab example
const crypto = require("crypto");

function keyFor(sid) {
  return crypto.createHash("sha256").update(sid).digest("hex");
}
```

The store uses this key instead of the raw identifier. Dependencies are built in. Expected behavior is that a database dump shows hashes, not usable values. A common error is hashing inconsistently, which makes lookup fail. Verify locally by inserting and retrieving a record.

The vulnerable pattern uses a counter:

```javascript
// VULNERABLE — do not use
let counter = 0;
function weakSid() { return "sid-" + (++counter); }
```

An attacker can guess other values. The secure generator above replaces it.

## 5. Advanced Topics

Keyed hashing at rest adds a secret to the stored digest. This protects against an attacker who has both the database and a list of candidate identifiers. The cost is that the key must be managed and rotated. For high-entropy session identifiers, an unkeyed hash is usually enough, so the added complexity is rarely justified.

Log hygiene is essential. Many frameworks log full request headers by default, which includes the cookie. Configure scrubbing so the session cookie value is replaced with a marker. If correlation is needed, log a hash of the identifier. An incident log that contains raw identifiers becomes a stolen-credential store.

Cross-subdomain leakage occurs when a cookie is scoped to a parent domain. A helpful subdomain controlled by another team may set a value that the parent reads. Rotate at login and use a narrow `Domain`. [[Cookie-Based-Sessions]] discusses scoping.

Identifier rotation on privilege change is a subtle defense. When a user completes MFA or an administrative action, the session gains privileges. An attacker with the pre-escalation identifier could otherwise inherit them. Rotate at that moment. Copy only an allowlist of state.

Token formats for APIs differ. An opaque API token may be longer and stored with a hash, then resolved through introspection. [[Opaque-Tokens-and-Introspection]] covers that design. The same entropy rule applies: generate with a CSPRNG.

Compliance frameworks require randomness and length. OWASP ASVS includes checks for session identifier strength and rotation. Show evidence from tests. A statement in documentation is not enough.

Research on session identifiers is settled. The recommendations have been stable for years: secure randomness, sufficient entropy, opacity, rotation, and careful handling. Newer work focuses on browser privacy changes and token-based designs, but the identifier rules remain the same.

> [!note]+ Not executed
>
> Code examples were not run during writing. The 43-character length of base64url-encoded 32 bytes is derived from the encoding, not measured in a run. Confirm framework behavior locally.

## Design Decisions and Trade-offs

The first decision is who generates the identifier. Framework defaults are usually good and tested. Custom generation is justified only when a framework lacks a secure option or when a specific format is required. If you generate your own, use the platform CSPRNG and document the entropy.

The second decision is encoding. Hexadecimal is easy to inspect but long. Base64 URL-safe is compact but has more parsing edge cases. Choose one and validate strictly on input. A decoder that accepts multiple representations of the same value can create aliasing bugs.

The third decision is storage form. Storing raw identifiers supports debugging but exposes backups. Storing hashes protects backups but prevents support staff from reading the value. Most teams can live without raw values. Log a hash for correlation instead.

The fourth decision is rotation frequency. Rotate at login and privilege change. Periodic rotation reduces the window of theft but complicates concurrent requests. Use an overlap window and atomic operations. Do not rotate on every request; the cost and complexity are not worth the small gain.

The fifth decision is what to do with malformed identifiers. Reject them with a generic anonymous response and count them for monitoring. Do not create a new session, because that gives an attacker a way to force state creation. Do not return a detailed error that helps probing.

The final decision is cookie placement. A cookie is sent automatically, which is convenient for web pages but creates CSRF risk. A header is explicit and suits APIs. If the identifier is in a cookie, add SameSite protection and a CSRF token for state-changing requests.

## Practical Rules

- Generate identifiers with a CSPRNG and at least 128 bits of entropy.
- Never derive an identifier from a timestamp, counter, or user data.
- Keep the identifier out of URLs, logs, and referrers.
- Set `HttpOnly` and `Secure` on the cookie.
- Rotate at login and privilege changes.
- Validate format before lookup.
- Store hashes at rest where lookup supports it.
- Reject malformed identifiers without creating a session.

A final rule is to test the generator in continuous integration. Generate a large sample and assert uniqueness and expected length. This catches a regression to a weak generator before it reaches production. Keep the test fast by sampling a modest number of values.

Two more details matter in real deployments. First, an identifier should be valid only for the session it belongs to. If a design allows one identifier to be exchanged for a different user's session through a parameter, the whole scheme collapses. Derive the account solely from the server record associated with the identifier, never from a client-supplied value. Second, rotation must be reflected in every place that holds the value. A browser cookie, a mobile client, and a service-to-service cache may all carry the old identifier. Document the propagation path and update each one, or users will be logged out unexpectedly.

Identifier format can also carry a version tag. A prefix such as `v2.` followed by random bytes lets the server recognize older formats during a migration. Validation must still check the whole value. A version tag is not a secret and does not reduce entropy, but it helps operations when the format changes and several generations are active at once during a gradual migration of the session store.

## Summary

Session identifiers are random bearer values that point to server state. They need high entropy, strict validation, careful transport, and rotation at privilege changes. Never place them in URLs or logs. The next note covers [[Cookie-Based-Sessions]].

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [Django Session Documentation](https://docs.djangoproject.com/en/stable/topics/http/sessions/) — Django Software Foundation. Accessed 2026-11-26.
- [express-session Documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [Node.js Crypto Documentation](https://nodejs.org/api/crypto.html) — Node.js project. Accessed 2026-11-26.
- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
