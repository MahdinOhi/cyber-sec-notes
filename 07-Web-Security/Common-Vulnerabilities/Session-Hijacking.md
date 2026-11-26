---
title: Session Hijacking
aliases:
  - Session Token Theft
  - Cookie Theft
tags:
  - web-security
  - sessions
  - authentication
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Session Hijacking

> [!info]+ Key idea
>
> Session hijacking means an attacker obtains a valid session identifier and uses it as if they were the user. The identifier may be stolen through a script, a network, a log, or a predictable generator. Secure cookie attributes, encryption in transit, rotation, and expiry make theft and reuse hard.

## 1. Definition and purpose

A session identifier (session ID) is a bearer credential: whoever holds it is treated as the user. Session hijacking is the theft and reuse of that identifier. The attacker does not need the password. They simply present the stolen value in a cookie or header.

The purpose is to take over an existing authenticated session without going through login. This bypasses password strength and multi-factor authentication because those checks happened earlier in the session.

> [!note]+ Bearer credential
>
>A bearer credential is a token that grants access to whoever presents it, like a bus ticket. There is no further proof of identity. This is why protecting the token matters as much as protecting the password.

### Difference from fixation

[[Session-Fixation]] plants a known identifier before login. Hijacking steals a valid identifier after login. The defences overlap: rotation, secure cookies, and expiry help against both.

## 2. Fundamentals: how a session ID travels

The server creates a session identifier after a successful login. It stores the identifier in a session record on the server and sends it to the browser in a `Set-Cookie` header. On every later request, the browser sends the cookie back. The server looks up the identifier and finds the user.

```mermaid
flowchart TD
  A["Server creates random session ID"] --> B["Set-Cookie with Secure HttpOnly SameSite"]
  B --> C["Browser stores cookie"]
  C --> D["Browser sends cookie on each request"]
  D --> E["Server looks up session record"]
  E --> F{"Valid and unexpired?"}
  F -->|Yes| G["Treat request as the user"]
  F -->|No| H["Reject or redirect"]
```

A hijack occurs anywhere along this path where the identifier can be read or guessed. Attackers target the browser, the network, the server, and the logs.

## 3. Technical internals: theft vectors

### Cross-site scripting

A script injection flaw lets attacker-controlled JavaScript run in the victim's browser. If the session cookie lacks the HttpOnly attribute, the script can read `document.cookie` and send the value to the attacker. See [[XSS-Overview]] and `06-Browser-Security/` for browser controls.

### Network interception

On an unencrypted connection, anyone on the path can read cookies. Transport Layer Security (TLS) prevents this. A site that sets a session cookie over plain HTTP, or mixes HTTP and HTTPS, exposes the identifier. HTTP Strict Transport Security (HSTS) helps, and is covered in `Web-Fundamentals/HSTS.md`.

### Predictable identifiers

If identifiers are generated from a counter, a timestamp, or a weak random source, an attacker can guess them. A cryptographically secure random generator with at least 128 bits of output is required.

### URLs and logs

If a session ID appears in a URL, it leaks through browser history, server logs, referrer headers, and shared links. Accepting identifiers from query strings is a serious flaw.

### Referrer leakage

If a page with a session ID in its URL links to an external site, the browser may send the full URL in the Referer header. Modern browsers reduce this risk with referrer policies, but the safest fix is to never put identifiers in URLs.

### Cross-site request forgery interaction

Cross-site request forgery does not steal the session identifier; it uses the browser's automatic cookie sending. Secure SameSite settings reduce both cross-site request forgery and some hijacking paths. See [[CSRF-Fundamentals]].

### Server-side exposure

A database backup, an error page, or an overly verbose log may expose session identifiers. Treat session records as secrets.

## 4. Root cause and affected components

The root cause is treating the session identifier as a secret without protecting it everywhere it travels. A single weak link defeats the protection.

Affected components:

- Cookie configuration: missing Secure, HttpOnly, or SameSite attributes.
- Transport: pages or assets served over plain HTTP.
- Identifier generator: insufficient randomness or short length.
- Application code: identifiers placed in URLs, hidden fields, or JavaScript variables.
- Session store: long lifetimes, no revocation, shared across users.
- Frontend: cross-site scripting flaws that can read cookies.

## 5. Prerequisites and impact

The attacker needs a way to read or guess the identifier. That may be a script injection flaw, a position on the network, access to logs, or a weak generator. They also need to reach the application with the stolen value before it expires.

Impact is full impersonation of the victim for the life of the session. The attacker can read private data, perform actions, and change settings. If the victim is an administrator, the attacker gains administrative control.

## 6. Request and response flow

An illustrative vulnerable cookie:

```http
HTTP/1.1 200 OK
Set-Cookie: sid=abc123; Path=/
```

This cookie lacks Secure and HttpOnly. A script could read it, and it could be sent over plain HTTP.

An illustrative hijack request:

```http
GET /account HTTP/1.1
Host: 127.0.0.1:3000
Cookie: sid=abc123
```

The server cannot distinguish the attacker from the victim because the identifier is identical. These examples are illustrative and use a lab host.

A corrected cookie:

```http
Set-Cookie: sid=random-256-bit-value; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=3600
```

HttpOnly blocks script access. Secure blocks plain HTTP. SameSite limits cross-site sending. Max-Age caps the lifetime.

## 7. Detection

### Testing in a laboratory

1. Log in and inspect `Set-Cookie` with browser developer tools. Confirm all attributes.
2. Check whether the identifier appears in any URL after login.
3. Attempt to read the cookie with a harmless test script you control in the lab. HttpOnly should block it.
4. Log out and replay the old identifier. It must be rejected.
5. Compare identifiers from many fresh logins. They must look unrelated and never repeat.
6. Confirm the site redirects HTTP to HTTPS for every page.

### Monitoring in production

- Alert on one identifier used from two distant locations within a short time.
- Alert on a session whose user agent or device fingerprint changes.
- Track sessions that access an unusual number of sensitive endpoints.

Illustrative Python check of cookie attributes:

```python
# Illustrative only. Local lab target.
import requests
r = requests.get("http://127.0.0.1:3000/login", allow_redirects=False)
raw = r.headers.get("Set-Cookie", "")
for attr in ["HttpOnly", "Secure", "SameSite"]:
    print(attr, attr.lower() in raw.lower())
```

A secure response prints `True` for all three. Note that a local lab over plain HTTP may omit Secure in test configuration; document that deviation rather than treating it as proof of a flaw.

## 8. Prevention and mitigation

### Prevention

- Set Secure, HttpOnly, and SameSite on every session cookie.
- Serve the entire site over TLS and enable HSTS.
- Generate identifiers with a cryptographically secure random source.
- Never place identifiers in URLs, logs, or client-side storage.
- Rotate at login and after privilege changes. See [[Session-Fixation]].
- Add idle and absolute expiry, and revoke sessions server-side on logout.
- Prevent cross-site scripting with output encoding and Content Security Policy.
- Consider binding sessions to device signals, with care to avoid false positives.

### Mitigation during an incident

Invalidate all sessions for affected accounts. Force a password reset if theft may have come from malware. Review logs for actions taken with the stolen identifier. Notify users when required.

## 9. Practical implementation

### Vulnerable Express.js configuration

```javascript
// VULNERABLE - lab demonstration only.
app.use(session({
  secret: "hardcoded-secret",
  resave: false,
  saveUninitialized: true,
  name: "sid"
}));
app.get("/account", (req, res) => res.send(privateData(req.session.userId)));
```

The cookie has no security attributes, the secret is hard-coded, and a session is created for every visitor. An attacker can read the cookie with a script or sniff it on the network.

### Corrected Express.js configuration

```javascript
// CORRECTED - hardened session middleware.
app.set("trust proxy", 1);
app.use(session({
  name: "__Host-sid",
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: true,
    httpOnly: true,
    sameSite: "lax",
    maxAge: 3600000,
    path: "/"
  },
  store: new RedisStore({ client: redisClient })
}));
```

The `__Host-` prefix requires Secure, a path of `/`, and no Domain attribute, so a subdomain cannot override the cookie. `saveUninitialized: false` avoids creating sessions for anonymous visitors. A Redis store keeps state shared across instances and allows invalidation. Set `SESSION_SECRET` from a secret manager, never in source code.

### Vulnerable Django settings

```python
# VULNERABLE - lab demonstration only.
SESSION_COOKIE_SECURE = False
SESSION_COOKIE_HTTPONLY = False
SESSION_COOKIE_AGE = 60 * 60 * 24 * 30
```

### Corrected Django settings

```python
# CORRECTED - modern cookie hardening.
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"
SESSION_COOKIE_AGE = 3600
SESSION_EXPIRE_AT_BROWSER_CLOSE = True
```

Django signs session data by default when using signed-cookie sessions. Prefer database or cache-backed sessions when you need server-side revocation. Keep the secret key in the environment.

## 10. Testing method

1. Deploy the local app on `127.0.0.1` with a self-signed certificate for the Secure attribute test, or document the HTTP deviation.
2. Log in and capture the `Set-Cookie` header.
3. Verify HttpOnly, Secure, SameSite, and a reasonable Max-Age.
4. Inject a harmless lab script that tries to read the cookie. Confirm it fails.
5. Log out, then replay the old cookie against a protected page. Confirm rejection.
6. Generate twenty sessions and check that identifiers are unique and long.

Illustrative inspection:

```bash
curl -i -s -c cookies.txt http://127.0.0.1:3000/login | head -n 12
```

The `-c` flag writes cookies to a file. The `-i` flag shows headers. This targets only the lab host. Do not paste real session values into notes or logs.

## 11. Advanced considerations

Token-based authentication changes the theft surface. A JSON Web Token in local storage is readable by any script, so cross-site scripting becomes a direct token theft path. Storing tokens in HttpOnly cookies reduces that risk but introduces cross-site request forgery concerns that SameSite and tokens address. See [[JWT-Implementation-Mistakes]] and `Authentication-Security/Token-Theft-and-Storage.md`.

Session binding ties an identifier to a device fingerprint or client certificate. It raises the bar but is not perfect: fingerprints change with browser updates and can be spoofed. Use it as a risk signal, not as the only control.

Short lifetimes limit the value of a stolen token. Refresh tokens with rotation let a user stay logged in without a long-lived access token. If a refresh token is stolen, reuse detection can invalidate the whole family.

> [!important]+ Key takeaway
>
>A session identifier is a bearer credential. Protect it in transit with TLS, in the browser with cookie attributes, in the generator with strong randomness, and over time with expiry and revocation. One weak link is enough to lose the session.

## 12. Summary

Session hijacking steals and reuses a valid session identifier. Theft vectors include cross-site scripting, network interception, predictable identifiers, URLs, logs, and server exposure. The root cause is failing to protect a bearer credential everywhere it travels. Defences are Secure, HttpOnly, SameSite cookies, TLS, strong randomness, rotation, expiry, and script injection prevention. Test locally with labelled examples.

## Background and evolution of session protection

Session hijacking has existed since cookies became the standard way to keep state in the browser. Early applications sent cookies over unencrypted connections and marked them with no security attributes. Any observer on the network could read a session identifier and reuse it. The introduction of Transport Layer Security removed the easiest interception path, but it did not remove the other paths.

Cross-site scripting became the next major source of stolen sessions. When a script could run in the victim's browser, it could read a cookie that lacked the HttpOnly attribute. Browser vendors added HttpOnly to close that path, and SameSite reduced cross-site abuse. Each browser defence closed one door and pushed attackers toward the others.

Predictable identifiers were another historical problem. Early systems sometimes derived identifiers from a counter or a timestamp. An attacker could guess an active identifier without stealing anything. Modern generators use cryptographically secure random sources, which makes guessing impractical.

The modern lesson is layered protection. No single attribute solves hijacking. TLS protects the network path, cookie attributes protect the browser, randomness protects the generator, and expiry limits the value of a stolen token.

## Worked example in a local lab

A lab application serves a page over plain HTTP and sets a cookie with no attributes. A student reads the cookie from the browser developer tools and sends it in a second client. The second client is treated as the same user. After enabling Secure, HttpOnly, and SameSite, the student repeats the test. Reading the cookie with a test script now fails, and the identifier is no longer sent on cross-site navigation.

A second experiment compares identifiers from twenty fresh logins. With a weak generator the values show a visible pattern. With a secure generator they look unrelated. The student records sample lengths and explains why length alone is not enough if the source is predictable.

Illustrative attribute check:

```python
# Illustrative only. Local lab.
import requests
r = requests.get("http://127.0.0.1:3000/login", allow_redirects=False)
raw = r.headers.get("Set-Cookie", "")
print(raw)
```

The printed header should show HttpOnly, Secure, and SameSite. A local HTTP lab may omit Secure; document that deviation instead of claiming it is a flaw.

## Device binding and risk signals

Some systems bind a session to a device fingerprint. A fingerprint is a set of browser and operating system attributes that tends to stay stable for a real user. If a request arrives with a different fingerprint, the system can require a second factor. This raises the bar for an attacker who has only the identifier.

Fingerprints are imperfect. Browser updates, privacy features, and network changes alter them. Use the fingerprint as a risk signal that triggers a challenge, not as a hard denial. A false positive should inconvenience the user briefly rather than lock them out.

Location and timing signals add more context. A session that moves between distant regions within minutes is suspicious. A session that suddenly accesses an administrative page for the first time deserves a step-up check. Reference `Authentication-Security/Session-Revocation-and-Monitoring.md` in this vault for the monitoring design.

## Comparison with related threats

| Threat | What is stolen | Where it is used | Key control |
|---|---|---|---|
| Session hijacking | Session identifier | Same site, attacker device | Cookie attributes and TLS |
| Credential stuffing | Password pair | Login endpoint | MFA and rate limits |
| Cross-site scripting | Script execution | Victim browser | Output encoding and CSP |
| Token theft | Bearer token | API calls | Secure storage and rotation |

The table shows that hijacking is one step in a chain. A script injection flaw often supplies the stolen identifier. Fixing the injection prevents the theft; fixing the cookie prevents the reuse.

## Common mistakes and misconceptions

- Setting Secure but forgetting HttpOnly, leaving the cookie readable by scripts.
- Storing a session identifier in local storage where any script can read it.
- Assuming HTTPS on the login page is enough when other pages still use HTTP.
- Using a long random value from a weak generator. Randomness quality matters more than length alone.
- Keeping sessions alive for days without idle expiry.
- Logging full session identifiers in application logs.
- Treating SameSite as a complete cross-site request forgery defence without tokens.

## Defence in depth checklist

1. Set Secure, HttpOnly, SameSite, and a short Max-Age on session cookies.
2. Serve the entire site over TLS and enable HSTS.
3. Generate identifiers from a secure random source.
4. Rotate identifiers at login and privilege changes.
5. Revoke sessions server-side on logout and password change.
6. Prevent script injection with encoding and Content Security Policy.
7. Alert on changed device, location, or behaviour within a session.
8. Test attribute presence and replay behaviour in continuous integration.

## Deployment and operational notes

Test cookie attributes through the deployed proxy path, not only the application. A proxy can strip or rewrite headers. A setting that looks correct in source may disappear in production. Inspect the response a real browser receives.

Session monitoring should look at behaviour after login as well as login events. A session that changes device fingerprint, region, or access pattern deserves a step-up check. Treat these as risk signals that trigger a challenge rather than hard denials.

Keep session lifetimes short. Idle expiry ends abandoned sessions; absolute expiry caps the value of a stolen identifier. Combine both with server-side revocation on logout and password change.

## Trade-offs and residual risk

Device fingerprinting is imperfect. Browser updates and privacy features change fingerprints. A false positive should be a small inconvenience. Never use a fingerprint as the sole authorization decision.

HttpOnly cookies reduce script theft but introduce cross-site request forgery concerns. SameSite and tokens address that side. The two controls solve different problems and both are needed.

## Review checklist

1. Set Secure, HttpOnly, SameSite, and Max-Age.
2. Serve all pages over TLS and enable HSTS.
3. Generate identifiers with secure randomness.
4. Rotate at login and privilege changes.
5. Revoke sessions server-side.
6. Prevent script injection with encoding and CSP.
7. Alert on changed device or location within a session.

## Final verification note

Inspect the cookie a real browser receives after a production deployment. Configuration layers can add or remove attributes between the application and the client. A header check at the origin is useful but does not replace an end-to-end observation.

## Final operational reminder

Check the cookie in a real browser after each deployment. Proxy and framework configuration can change attributes between the code and the client. Keep the observation in the release checklist so it is not forgotten.

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6265bis: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF. Accessed 2026-11-26.
- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
- [express-session documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [Django Session documentation](https://docs.djangoproject.com/en/5.2/topics/http/sessions/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Session hijacking](https://portswigger.net/web-security/authentication/other-mechanisms) — PortSwigger. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
