---
title: Remember-Me Vulnerabilities
aliases:
  - Persistent Login Cookie Flaws
  - Remember Me Token Risks
tags:
  - web-security
  - sessions
  - authentication
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Remember-Me Vulnerabilities

> [!info]+ Key idea
>
> A remember-me feature keeps a user logged in across browser restarts with a long-lived cookie. That cookie is a second, persistent credential. If it is predictable, not bound to the account, not revocable, or not protected, an attacker gains a lasting session that survives password changes.

## 1. Definition and purpose

Remember-me lets a user skip login on later visits. The application sets a cookie with a long lifetime, often days or weeks. On a future visit, the server reads that cookie and rebuilds a session without asking for a password.

The purpose is convenience. The risk is that the cookie becomes a durable key to the account. Unlike a normal session cookie, which may vanish when the browser closes, a remember-me token persists and often outlives a password change.

> [!note]+ Two cookies, two jobs
>
>A short-lived session cookie marks the current browsing session. A remember-me cookie marks the standing trust in that browser. Good designs keep them separate: the long-lived token is exchanged for a fresh short session, not used directly as the session identifier.

### Why it matters

A stolen remember-me token is more valuable than a stolen short session. It works for weeks and may still work after the user changes their password. Attackers target it through cross-site scripting, malware, and shared machines.

## 2. Fundamentals: a safe design

A robust remember-me system follows four rules.

1. The token is random and long, with at least 128 bits of entropy.
2. The server stores only a hash of the token, bound to one account.
3. The token is rotated whenever it is used, so replay is detected.
4. The token is revoked when the user logs out, changes their password, or disables remember-me.

On a returning visit, the server reads the token, looks up its hash, creates a fresh short-lived session, and issues a new remember-me token. The old token is invalidated. This pattern is called rotating remember-me tokens or one-time remember-me tokens.

```mermaid
flowchart TD
  A["Returning visitor sends remember-me cookie"] --> B["Server hashes token"]
  B --> C{"Hash found and unexpired?"}
  C -->|No| D["Show login page"]
  C -->|Yes| E["Create fresh short session"]
  E --> F["Generate new remember-me token"]
  F --> G["Mark old token used"]
  G --> H["Set new cookie"]
  H --> I["Show authenticated page"]
```

The diagram shows that the old token is retired on every use. If an attacker replays a stolen token after the victim visits, the server sees a used token and can alert or force re-login.

## 3. Technical internals: token content

### What not to put in the token

A common mistake is to encode the username and a timestamp into the cookie, for example `alice|2026-11-26`. An attacker can change the username and extend the date. If the cookie is signed with a weak or missing key, the change is accepted.

Another mistake is to use a hash of the username as the token. The input is public, so the token is predictable.

### What to store

Generate a random token with a secure source. Store its hash in a database table with the user identifier, creation time, expiry time, and a used flag. A lookup on return checks all fields.

### Cookie attributes

The remember-me cookie needs Secure and HttpOnly. SameSite should be Lax or Strict. Give it an explicit expiry and a path scoped to the application. Consider the `__Host-` or `__Secure-` cookie name prefixes, which force security properties.

### Length and lifetime

A lifetime of 14 to 30 days is typical. Longer lifetimes increase exposure. Offer users a clear way to revoke the token, such as a "sign out everywhere" button.

## 4. Root cause and affected components

The root cause is treating a long-lived cookie as a convenience value rather than a credential. Predictable content, missing rotation, and weak revocation all follow from that.

Affected components:

- Login handler: sets a remember-me cookie built from public data.
- Token verification: does not check expiry or revoke used tokens.
- Session creation: uses the remember-me token directly as the session identifier.
- Logout handler: deletes the session cookie but leaves the remember-me cookie valid.
- Password change handler: does not invalidate persistent tokens.
- Cookie configuration: missing Secure, HttpOnly, or SameSite attributes.

A subtle flaw appears when remember-me skips MFA. A user who enabled MFA should not be able to bypass it with a persistent cookie created before MFA was enabled. Record the authentication strength in the token record and require step-up when needed.

## 5. Prerequisites and impact

The attacker needs to obtain the token. Sources include a cross-site scripting flaw that reads cookies, malware on a shared machine, an unencrypted network, or physical access to an unlocked browser. If the token is predictable, no theft is needed.

Impact is long-term account access that survives password changes. The attacker can return for weeks. Because the session is rebuilt automatically, there may be no new login event to alert on, which makes detection harder.

## 6. Request and response flow

Illustrative vulnerable cookie:

```http
Set-Cookie: remember=alice%7C2027-01-01; Max-Age=2592000; Path=/
```

The value names the user and an expiry. No signature or randomness protects it. An illustrative secure cookie:

```http
Set-Cookie: __Host-remember=random-256-bit-token; Max-Age=1209600; Path=/; Secure; HttpOnly; SameSite=Lax
```

The `__Host-` prefix requires Secure, a path of `/`, and no Domain attribute. These values are illustrative and use a lab context.

An illustrative returning visit:

```http
GET / HTTP/1.1
Host: 127.0.0.1:3000
Cookie: __Host-remember=random-256-bit-token
```

The server hashes the token, finds the record, rotates it, and issues a fresh session.

## 7. Detection

Testing in an authorized lab:

1. Log in with remember-me enabled and inspect the cookie attributes.
2. Decode the token if it is base64 or similar. Confirm it contains no username or date.
3. Close and reopen the browser. Confirm the token value changes after reuse.
4. Replay the old token. Confirm it is rejected.
5. Change the password and replay the token. Confirm it is rejected.
6. Log out and replay the token. Confirm it is rejected.
7. Try to use the remember-me token to reach a sensitive page that requires recent MFA. It must be blocked.

Illustrative Python rotation check:

```python
# Illustrative only. Local lab.
import requests
s = requests.Session()
r = s.post("http://127.0.0.1:3000/login",
           data={"username": "labuser", "password": "labpass", "remember": "1"})
first = s.cookies.get("remember")
s2 = requests.Session()
s2.cookies.set("remember", first, domain="127.0.0.1")
s2.get("http://127.0.0.1:3000/")
second = s2.cookies.get("remember")
print("rotated:", first != second)
```

A secure application prints `rotated: True` and invalidates the first token.

## 8. Prevention and mitigation

### Prevention

- Generate tokens with a secure random source of at least 128 bits.
- Store only a hash of the token, bound to one account.
- Rotate the token on every use and mark the previous value used.
- Revoke all persistent tokens on password change, logout everywhere, and MFA change.
- Set Secure, HttpOnly, SameSite, and an explicit expiry.
- Keep remember-me separate from the session identifier.
- Do not let a remember-me token bypass MFA or step-up requirements.
- Provide a visible list of remembered devices where users can revoke access.
- Rate limit token redemption and alert on reuse of a rotated token.

### Mitigation

If a token leak is suspected, revoke all remember-me tokens for affected users, invalidate sessions, force password changes, and notify users. Reuse alerts can identify the window of abuse.

## 9. Practical implementation

### Vulnerable Express.js remember-me

```javascript
// VULNERABLE - lab demonstration only.
app.post("/login", (req, res) => {
  const { username, password, remember } = req.body;
  const user = checkCredentials(username, password);
  if (!user) return res.status(401).send("Invalid");
  if (remember) {
    const token = Buffer.from(username + "|2027-01-01").toString("base64");
    res.cookie("remember", token, { maxAge: 2592000000 });
  }
  req.session.userId = user.id;
  res.send("Welcome");
});

app.use((req, res, next) => {
  if (!req.session.userId && req.cookies.remember) {
    const username = Buffer.from(req.cookies.remember, "base64")
                           .toString().split("|")[0];
    req.session.userId = findUser(username).id;   // trusts public data
  }
  next();
});
```

The token contains only the username and a date, both public. Missing cookie attributes expose it further.

### Corrected Express.js remember-me

```javascript
// CORRECTED - random, hashed, rotating, revocable.
const crypto = require("crypto");

function hashToken(token) {
  return crypto.createHash("sha256").update(token).digest("hex");
}

app.post("/login", async (req, res) => {
  const { username, password, remember } = req.body;
  const user = await checkCredentials(username, password);
  if (!user) return res.status(401).send("Invalid");
  if (remember) {
    const token = crypto.randomBytes(32).toString("base64url");
    await db.rememberTokens.create({
      userId: user.id, hash: hashToken(token),
      expiresAt: new Date(Date.now() + 14 * 86400000), used: false
    });
    res.cookie("__Host-remember", token, {
      maxAge: 14 * 86400000, httpOnly: true,
      secure: true, sameSite: "lax", path: "/"
    });
  }
  req.session.userId = user.id;
  res.send("Welcome");
});

app.use(async (req, res, next) => {
  if (!req.session.userId && req.cookies["__Host-remember"]) {
    const hash = hashToken(req.cookies["__Host-remember"]);
    const record = await db.rememberTokens.findUsed(hash);
    if (record && record.expiresAt > Date.now()) {
      await db.rememberTokens.markUsed(record.id);
      const fresh = crypto.randomBytes(32).toString("base64url");
      await db.rememberTokens.create({
        userId: record.userId, hash: hashToken(fresh),
        expiresAt: new Date(Date.now() + 14 * 86400000), used: false
      });
      res.cookie("__Host-remember", fresh, {
        maxAge: 14 * 86400000, httpOnly: true,
        secure: true, sameSite: "lax", path: "/"
      });
      req.session.userId = record.userId;
    }
  }
  next();
});
```

Key changes: the token is random, only its hash is stored, the old token is marked used, and a fresh one is issued. The `__Host-` prefix and attributes protect the cookie. Production code needs a transaction around the lookup and rotation to prevent races.

### Django pattern

```python
# CORRECTED - Django token model and rotation outline.
import secrets, hashlib
from django.utils import timezone
from datetime import timedelta

def issue_remember_token(user, response):
    token = secrets.token_urlsafe(32)
    RememberToken.objects.create(
        user=user,
        digest=hashlib.sha256(token.encode()).hexdigest(),
        expires_at=timezone.now() + timedelta(days=14),
    )
    response.set_cookie(
        "__Host-remember", token, max_age=14 * 86400,
        httponly=True, secure=True, samesite="Lax", path="/"
    )
```

Django's session framework already sets a signed session cookie. Keep remember-me in its own model and route so revocation is explicit.

## 10. Testing method

1. Run the lab app locally with dummy accounts.
2. Enable remember-me and inspect the cookie.
3. Confirm the token is long and unstructured.
4. Reuse the token and confirm rotation and old-token rejection.
5. Change the password in the lab and confirm the token stops working.
6. Revoke all remembered devices and confirm rejection.
7. Attempt to reach a step-up protected page with only the remember-me cookie.

Illustrative check of attributes:

```bash
curl -i -s -c lab-cookies.txt -X POST http://127.0.0.1:3000/login \
  -d "username=labuser&password=labpass&remember=1" | head -n 15
```

The `-c` flag stores cookies for later replay. This targets only the local lab host.

## 11. Advanced considerations

Rotation detection is valuable. If a used token is presented again, the attacker may be replaying a stolen value. Log the event, revoke all tokens for that user, and notify them. This turns a theft into a detectable incident.

Device tracking improves user control. Store a label such as "Chrome on Windows" with each token and show a list in account settings. Let users revoke individual devices. Keep the label informational because user agents can be spoofed.

Stateless designs encode data in a signed cookie. If you use this approach, include a version and a random identifier, sign with a strong key, and keep an expiry. The downside is that revocation requires a lookup or a short lifetime. Server-side token records are simpler to reason about.

> [!important]+ Key takeaway
>
>Remember-me is a credential with a long life. Make it random, hash it, bind it to one account, rotate it on use, and revoke it on password change and logout. Keep it separate from the session identifier and never let it bypass MFA.

## 12. Summary

Remember-me vulnerabilities turn a convenience cookie into a persistent back door. Flaws include predictable tokens, no rotation, no revocation, missing attributes, and MFA bypass. The root cause is treating the cookie as a preference rather than a credential. Detect with rotation and replay tests. Prevent with random hashed tokens, rotation, revocation, secure attributes, and device tracking. Test only in a local lab.

## Background and evolution

Remember-me cookies appeared as a usability feature in the early web. They let a user skip login on a trusted machine. Early implementations often stored the username and an expiry date in the cookie, sometimes encoded but not signed. An attacker could change the value and become another user.

Frameworks improved this by signing cookies. Signing prevents tampering but does not solve reuse. A signed token that never rotates can be stolen and replayed for its whole lifetime. Modern designs add rotation, hashed storage, revocation, and single-use semantics.

Guidance now treats the persistent token as a credential with a long life. That framing changes the design. A long-lived credential needs limited scope, short practical lifetime, visible revocation, and detection of replay. Each of these ideas is borrowed from session management.

## Worked example in a local lab

A lab application sets a remember-me cookie containing a base64 encoding of the username. A student decodes it, changes the name, and is logged in as another dummy user. After the fix, the cookie holds a random token whose hash is stored with a user and expiry.

The student then closes and reopens the browser. In the fixed version the token changes on reuse and the old value is rejected. Replaying the old token in a second client triggers a warning in the lab log. Finally the student changes the password and confirms the persistent token stops working.

Illustrative rotation observation:

```python
# Illustrative only. Local lab values.
def fingerprint(token):
    return token[:8] + "..." + str(len(token))
print(fingerprint(first), fingerprint(second))
```

The two prefixes and lengths should differ. Never print or store real token values in notes.

## Device tracking and user control

A good remember-me implementation shows users where they are logged in. Each token record can hold an informational label such as a browser and operating system name. The user can revoke individual devices. This turns an invisible credential into something the user can manage.

The label is informational only. User agents can be spoofed, so the label must never be used for authorization. The token hash and owner remain the authoritative data.

Reuse detection is a powerful signal. If a used token is presented again, someone may be replaying a stolen value. Revoke all tokens for that user and notify them. This converts a silent theft into a detected incident.

## Comparison with session cookies

| Property | Session cookie | Remember-me token |
|---|---|---|
| Lifetime | Minutes or hours | Days or weeks |
| Rotation | At login | On every use |
| Storage | Server session record | Hashed token record |
| Main risk | Theft during a session | Long-term replay |
| Revocation | Logout and expiry | Logout everywhere and password change |

The table shows why the two must be separate. A single cookie serving both roles would have to choose between short lifetime and long convenience.

## Common mistakes and misconceptions

- Encoding a username in the cookie and calling it a token.
- Using the remember-me value directly as the session identifier.
- Never rotating the token after use.
- Leaving the token valid after a password change.
- Setting the cookie without Secure and HttpOnly.
- Allowing the persistent token to bypass MFA.
- Keeping tokens forever because users rarely clear them.

## Defence in depth checklist

1. Generate random tokens of at least 128 bits.
2. Store only hashes bound to one account.
3. Rotate on every use and mark the old token used.
4. Revoke on password change, MFA change, and logout everywhere.
5. Set Secure, HttpOnly, SameSite, and an explicit expiry.
6. Provide a device list with individual revocation.
7. Alert on reuse of a rotated token.
8. Test rotation, replay, and revocation in the lab.

## Deployment and operational notes

Persistent tokens should be visible to users. Show a list of remembered devices with a label and a revocation control. The label is informational because user agents can be spoofed. The token hash and owner remain authoritative.

Reuse detection is a powerful signal. When a used token is presented again, revoke all tokens for that user and notify them. A replay usually means theft. This turns a silent long-term compromise into an observable incident.

Set a clear lifetime and explain it. Fourteen days is a reasonable default. Longer lifetimes increase the value of a stolen token. Offer users a way to shorten it on shared machines.

## Trade-offs and residual risk

Rotation on every use means a token presented by two clients at nearly the same time can race. Use a transaction that marks the token used and creates the replacement atomically. If one client loses the race, ask it to re-authenticate rather than granting access.

Stateless signed cookies are simpler but hard to revoke. Server-side token records cost a database row but allow precise control. Choose the design that matches the revocation needs of the system.

## Review checklist

1. Generate random tokens and store only hashes.
2. Rotate on every use and mark the old token used.
3. Revoke on password change and logout everywhere.
4. Set Secure, HttpOnly, SameSite, and an expiry.
5. Never let the token bypass MFA.
6. Provide device revocation controls.
7. Alert on reuse of a rotated token.

## Final verification note

Include a rotation and replay check in the release suite. Confirm that an old token stops working after reuse and that a password change revokes every persistent token. These two assertions catch the most common regressions in remember-me implementations.

## Final operational reminder

Run the rotation and revocation assertions on every release. Confirm that a used token is rejected and that a password change invalidates it. These two checks cover the most common regression in persistent login features.

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Session documentation](https://docs.djangoproject.com/en/5.2/topics/http/sessions/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [express-session documentation](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [MDN Web Docs: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
- [RFC 6265bis: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Session management](https://portswigger.net/web-security/authentication/other-mechanisms) — PortSwigger. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
