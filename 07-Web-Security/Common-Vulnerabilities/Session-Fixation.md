---
title: Session Fixation
aliases:
  - Session ID Fixation
tags:
  - web-security
  - sessions
  - authentication
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Session Fixation

> [!info]+ Key idea
>
> Session fixation occurs when an application keeps the same session identifier before and after login. An attacker who sets a known identifier in the victim's browser can then reuse it after the victim logs in. The fix is to rotate the session identifier on every authentication and privilege change.

## 1. Definition and purpose

A session identifier (session ID) is a random value that maps to a server-side record of a logged-in user. In session fixation, the attacker makes the victim use a session ID that the attacker already knows. When the victim logs in, the application attaches the authenticated user to that same identifier instead of creating a fresh one. The attacker then presents the known identifier and is treated as the victim.

The purpose of the attack is to skip the login step entirely. The victim does the work of authenticating, and the attacker harvests the resulting session.

> [!note]+ Difference from hijacking
>
>Session fixation plants a known identifier before login. [[Session-Hijacking]] steals a valid identifier after login. Both end with the attacker using someone else's session, but the starting point differs.

### A simple story

A vulnerable site accepts a session ID from a query string. The attacker sends the victim a link containing a session ID the attacker chose. The victim clicks it, sees the login page, and logs in. The site keeps the chosen ID and marks it as authenticated. The attacker visits the site with that ID and is logged in as the victim.

Modern applications rarely take session IDs from query strings, but fixation survives in other forms. A site that places a pre-login session cookie and never rotates it is equally vulnerable. An attacker with temporary access to the victim's browser, or with ability to set a cookie for the site, can plant the value.

## 2. Fundamentals: why rotation matters

A session identifier has three life stages.

1. Anonymous: created when a visitor first arrives, before login. It may hold a shopping cart or a language choice.
2. Authenticated: created or promoted when the user logs in.
3. Ended: invalidated on logout or expiry.

Fixation happens at the transition from stage one to stage two. If the identifier is unchanged, anyone who knew the anonymous value now knows an authenticated value. Rotation means the server discards the old identifier and issues a new random one at that transition.

```mermaid
flowchart TD
  A["Visitor arrives"] --> B["Server creates anonymous session ID"]
  B --> C["Attacker learns or sets the ID"]
  C --> D["Victim logs in"]
  D --> E{"Server rotates ID?"}
  E -->|No| F["Old ID becomes authenticated"]
  F --> G["Attacker reuses old ID"]
  E -->|Yes| H["Server issues fresh random ID"]
  H --> I["Old ID stays anonymous"]
  I --> J["Attacker gains nothing"]
```

The diagram shows the single decision that prevents the attack. Rotation breaks the link between what the attacker knows and what the authenticated session uses.

## 3. Technical internals: how an ID is planted

### Query string

Some frameworks accept a session ID in the URL, such as `?sid=abc`. This is the classic vector. It also leaks IDs through browser history, logs, and referrer headers.

### Cookie setting

If an attacker can set a cookie for the target domain, they can plant a value. This may happen through a subdomain with a weak application, through a cross-site scripting flaw, or through a man-in-the-middle attack on an unencrypted connection.

### Pre-session reuse

Many applications create a session for every visitor. If that session object is simply updated with a user identifier at login, the pre-login ID stays valid. The attacker only needs to know that early ID.

### Session identifier predictability

If identifiers are generated from a counter or a timestamp, an attacker can guess them. This is a separate weakness but often appears alongside fixation. Identifiers must come from a cryptographically secure random source with at least 128 bits of entropy.

## 4. Root cause and affected components

The root cause is reusing an identifier across a trust boundary. An anonymous session is public information. An authenticated session is private. Carrying the same value across that boundary transfers public knowledge into a private channel.

Affected components:

- Login handler: sets `session.user` without regenerating the identifier.
- Privilege-change handler: promotes a user without rotating, such as when an admin role is granted.
- Session middleware: configured to accept IDs from query strings or `POST` bodies.
- Logout handler: deletes server state but does not clear the cookie, or clears it without expiry in the past.
- Framework configuration: defaults that allow IDs in URLs for compatibility.

Rotation is also needed after a privilege change within a session, such as entering a payment area or completing a second factor. This limits what an attacker can do with a value observed before the promotion.

## 5. Prerequisites and impact

The attacker needs the victim to use a known identifier. That may require sending a link, planting a cookie from a subdomain, or having brief access to the browser. The attack is simpler when the site accepts IDs from URLs.

Impact is full account takeover for the victim's session. The attacker inherits whatever the victim can do, including reading private data and changing account settings. If the victim is an administrator, the impact is severe.

## 6. Request and response flow

Illustrative vulnerable flow on a local lab host:

```http
GET /?sid=attacker-known-value HTTP/1.1
Host: 127.0.0.1:3000
```

```http
HTTP/1.1 200 OK
Set-Cookie: sid=attacker-known-value; HttpOnly
```

After the victim logs in, the same value now maps to an authenticated user. The attacker sends:

```http
GET /account HTTP/1.1
Host: 127.0.0.1:3000
Cookie: sid=attacker-known-value
```

The server returns the victim's account page. These examples are illustrative. A corrected implementation regenerates the identifier at login, so the attacker's value never maps to an authenticated user.

## 7. Detection

Testing in an authorized lab:

1. Record the session cookie before login.
2. Log in with a dummy account.
3. Record the session cookie after login.
4. Compare the two values. They must differ.
5. Replay the old cookie. The server must reject it or treat it as anonymous.
6. Check whether the site accepts a session ID from a query string or form field.
7. Repeat the comparison after a privilege change such as completing MFA.

Illustrative Python check:

```python
# Illustrative only. Local lab target.
import requests
s = requests.Session()
s.get("http://127.0.0.1:3000/")
before = s.cookies.get("sid")
s.post("http://127.0.0.1:3000/login",
       data={"username": "labuser", "password": "labpass"})
after = s.cookies.get("sid")
print("rotated:", before != after)
```

A secure application prints `rotated: True`. Never use this against a site you do not own.

## 8. Prevention and mitigation

### Prevention

- Regenerate the session identifier on login, after MFA completion, and after privilege changes.
- Never accept session identifiers from URLs or request bodies. Accept them only from cookies.
- Generate identifiers with a cryptographically secure random source.
- Set Secure, HttpOnly, and SameSite attributes on the session cookie.
- Maintain server-side session state so that an old identifier can be invalidated.
- Clear the cookie with an expiry in the past on logout, and delete the server record.
- Add absolute and idle expiry so stolen sessions have a short life.

### Mitigation

If fixation is discovered, rotate all active session identifiers, force re-login for affected users, and disable any URL-based identifier support. Review logs for reuse of pre-login identifiers.

## 9. Practical implementation

### Vulnerable Express.js login

```javascript
// VULNERABLE - lab demonstration only.
app.post("/login", (req, res) => {
  const { username, password } = req.body;
  const user = checkCredentials(username, password);
  if (!user) return res.status(401).send("Invalid");
  req.session.userId = user.id;          // same ID as before login
  res.send("Welcome");
});
```

The session identifier created before login stays in use. Anyone who knew it now controls an authenticated session.

### Corrected Express.js login

```javascript
// CORRECTED - rotate the identifier on success.
app.post("/login", (req, res) => {
  const { username, password } = req.body;
  const user = checkCredentials(username, password);
  if (!user) return res.status(401).send("Invalid");
  req.session.regenerate((err) => {
    if (err) return res.sendStatus(500);
    req.session.userId = user.id;
    res.send("Welcome");
  });
});
```

`regenerate` replaces the session identifier and clears old data. Copy only the attributes you need after rotation. Express-session stores sessions server-side by default, so the old identifier no longer maps to a record.

### Vulnerable Django login

```python
# VULNERABLE - lab demonstration only.
from django.contrib.auth.models import User

def login_manual(request):
    user = User.objects.get(username=request.POST["username"])
    request.session["uid"] = user.id   # key unchanged
    return HttpResponse("Welcome")
```

### Corrected Django login

```python
# CORRECTED - Django's login() cycles the key.
from django.contrib.auth import authenticate, login

def login_view(request):
    user = authenticate(request,
                        username=request.POST.get("username", ""),
                        password=request.POST.get("password", ""))
    if user is None:
        return HttpResponse("Invalid", status=401)
    login(request, user)               # flushes and rotates session
    return HttpResponse("Welcome")
```

Django's `login` function flushes the existing session data and creates a new key when the user is different. After a second factor succeeds, call `login` again or explicitly cycle the key so the pre-MFA identifier is retired.

### Secure cookie configuration in Django

```python
# settings.py - CORRECTED hardening.
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = "Lax"
SESSION_EXPIRE_AT_BROWSER_CLOSE = True
SESSION_COOKIE_AGE = 3600               # absolute idle window in seconds
```

These settings reduce theft and limit lifetime. They do not replace rotation. Both controls are needed.

## 10. Testing method

1. Start a local app with a dummy account.
2. Use a fresh browser session and record the cookie before login.
3. Log in and record the cookie after login.
4. Confirm the values differ.
5. Send the old cookie in a new request and confirm it cannot access authenticated pages.
6. Confirm the app ignores a `sid` query parameter.
7. Complete an MFA step in the lab and confirm another rotation occurs.

Illustrative `curl` replay:

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Cookie: sid=old-anonymous-value" \
  http://127.0.0.1:3000/account
```

A `302` to the login page or a `401` is the expected secure result. A `200` with private data means fixation or stale-session reuse. The value shown is illustrative.

## 11. Advanced considerations

Single-page applications often use tokens instead of server sessions. A token issued before login should also be replaced after authentication. Reusing an anonymous token has the same logical flaw.

Distributed systems complicate rotation. If sessions are stored in a shared cache, the old identifier must be deleted there too. A stateless JSON Web Token cannot be deleted, so rotation means issuing a fresh token and ensuring the old one is not accepted. See [[JWT-Implementation-Mistakes]].

Session fixation is classified under broken authentication in OWASP Top 10 2025 category A07. Related session controls are covered in `Authentication-Security/Session-Lifecycle.md`.

> [!important]+ Key takeaway
>
>Treat a pre-login session as public. Never carry its identifier into an authenticated state. Rotate at login, after MFA, and after privilege changes. Reject identifiers from URLs. A one-line difference in the login handler removes the whole attack.

## 12. Summary

Session fixation plants a known session identifier before login and reuses it after login. The root cause is carrying an anonymous identifier across the authentication boundary. Detect it by comparing cookies before and after login and replaying the old value. Prevent it with rotation, secure cookies, random identifiers, and server-side invalidation. Test only in a local lab.

## Background and evolution

Session fixation was described in early web security literature and appeared in common frameworks that accepted session identifiers in URLs. Cookies were not universally used, and some applications supported URL rewriting so that sessions worked without cookies. That compatibility feature created the classic attack.

As browsers and frameworks matured, URL-based identifiers fell out of favour. Many frameworks now reject them by default. The underlying flaw did not disappear, however. Applications that create a session for every visitor and simply add a user identifier at login still keep the pre-login identifier alive. This is the modern form of fixation.

Guidance now treats login as a trust boundary. The identifier used before authentication is public; the identifier after authentication is private. Rotating at that boundary is a one-step control that removes the attack. Rotation after MFA and after privilege changes extends the same idea.

## Worked example in a local lab

A lab application accepts a session identifier from a query string. A student opens a link containing a chosen identifier, logs in with a dummy account, then sends that identifier from a second client. The second client is treated as logged in. After the fix, the login handler calls `regenerate` and the second client sees only the anonymous state.

The student repeats the test with a pre-session cookie instead of a query parameter. The result is the same without rotation, which shows that the delivery mechanism is not the real issue.

Illustrative comparison check:

```python
# Illustrative only. Local lab.
import requests
s = requests.Session()
s.get("http://127.0.0.1:3000/")
before = s.cookies.get("sid")
s.post("http://127.0.0.1:3000/login",
       data={"username": "labuser", "password": "labpass"})
after = s.cookies.get("sid")
print("different:", before != after)
```

A secure application prints `True`. Both values are dummy session identifiers from the lab.

## Comparison with related session flaws

| Flaw | What the attacker does | Key control |
|---|---|---|
| Fixation | Plants an identifier before login | Rotate at login |
| Hijacking | Steals an identifier after login | Cookie attributes and TLS |
| Stale session | Reuses an identifier after logout | Server-side invalidation |
| Predictable ID | Guesses an identifier | Secure randomness |

The table shows that rotation, protection, and invalidation are separate controls. A system needs all three.

## Common mistakes and misconceptions

- Believing that rejecting URL identifiers fixes fixation. Pre-session reuse still works.
- Rotating only at login and forgetting MFA completion.
- Copying all pre-login data into the new session, including attacker-controlled values.
- Using a client-side flag to mark a session as regenerated.
- Clearing the cookie on logout without deleting the server record.
- Assuming a signed cookie removes the need for rotation. Signing protects integrity, not freshness.

## Defence in depth checklist

1. Regenerate the identifier on login and after MFA.
2. Regenerate again after privilege changes.
3. Accept identifiers only from cookies.
4. Generate identifiers with a secure random source.
5. Set Secure, HttpOnly, and SameSite attributes.
6. Delete server-side session records on logout and expiry.
7. Reject the old identifier after rotation.
8. Test before-and-after cookie values in continuous integration.

## Design patterns that prevent fixation by construction

The strongest designs remove the possibility of carrying an anonymous identifier into an authenticated state. One pattern creates a new session object at login and discards the old one entirely. Another uses a different cookie name for pre-login and authenticated states, so the two can never be confused.

Single-page applications need the same care. An anonymous token issued when the page loads should be replaced when authentication completes. Reusing it has the same logical flaw as reusing a session identifier. Reference `Authentication-Security/Stateless-and-Stateful-Authentication.md` in this vault for the wider token lifecycle.

Framework defaults help but should be verified. Some frameworks rotate automatically when the user identity changes; others only clear data. Read the documentation for the version in use and confirm behaviour with a local test rather than assuming it.

A post-incident review should ask where the pre-login identifier came from. If it came from a URL, remove that support. If it came from a persistent cookie, check whether a subdomain could set it. Fixing the rotation is essential; removing the delivery path adds defence in depth.

## Detailed review notes

Session fixation is a boundary problem. A value that was public before authentication becomes private after it. If the identifier does not change at that boundary, knowledge of the old value becomes knowledge of the new one. This framing explains why so many different delivery mechanisms lead to the same attack. A query parameter, a pre-session cookie, or a subdomain-set cookie all produce the same result when rotation is missing.

Modern frameworks have reduced the URL-based form. Many reject an identifier supplied outside a cookie. That improvement removed the classic link-based attack but not the underlying issue. Applications that create a session for every visitor and then add a user identifier to that session at login still keep the pre-login value alive. An attacker with brief access to the browser, or with the ability to set a cookie from a sibling subdomain, can still know the identifier before the victim authenticates.

Rotation means discarding the old identifier and creating a fresh one. It is not enough to clear selected data from the old session object. Any value the attacker controlled before login must not survive into the authenticated state. Copy over only the information the application genuinely needs, such as a language choice or a pending checkout step, and validate that data as untrusted input.

The timing of rotation matters. Rotate after the password check, after the second factor succeeds, and after any privilege change. A session that is promoted from ordinary user to administrator without rotation gives anyone who observed the earlier value a path to the elevated state. Each of these transitions is a trust boundary in its own right.

Cookie configuration supports rotation but does not replace it. Secure, HttpOnly, and SameSite attributes reduce the chance that the identifier is read or sent in the wrong context. A cryptographically secure generator makes the new value unguessable. Server-side invalidation ensures the old value no longer maps to a record. All four controls work together.

Testing compares values rather than inspecting code. Record the identifier before login, log in with a dummy account, and record it again. The two must differ. Then replay the old value in a fresh client and confirm it cannot reach authenticated pages. Repeat the comparison after a second-factor step and after a privilege change. These assertions are cheap enough to run on every release.

During an incident, rotate all active session identifiers for affected accounts rather than trying to identify which ones were planted. Force a re-login and review logs for reuse of anonymous identifiers. If the application ever accepted identifiers from URLs, remove that support and check browser history and server logs for exposure.

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Session fixation](https://portswigger.net/web-security/authentication/other-mechanisms) — PortSwigger. Accessed 2026-11-26.
- [express-session documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [Django Session documentation](https://docs.djangoproject.com/en/5.2/topics/http/sessions/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
- [NIST Special Publication 800-63B](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
