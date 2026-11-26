---
title: Broken Authentication on the Web
aliases:
  - Broken Authentication
  - Authentication Failures
tags:
  - web-security
  - authentication
  - owasp-a07
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Broken Authentication on the Web

> [!info]+ Key idea
>
> Broken authentication happens when a web application fails to prove that a user is who they claim to be, or fails to keep that proof fresh. Attackers exploit weak credentials, flawed session handling, or missing checks to act as another user. In the OWASP Top 10 2025 this risk is category A07 Authentication Failures.

## 1. What authentication means and why it breaks

Authentication is the process of proving an identity. A user supplies evidence, usually a username and a password. The application checks that evidence against stored records. If the evidence matches, the application creates a session (a server-side record of the logged-in user) and gives the browser a session identifier (a random value that stands in for the user on later requests).

Authorization is a different step. It decides what an authenticated user is allowed to do. This note focuses on authentication. Authorization flaws are covered in [[Broken-Access-Control-Web]].

Authentication breaks in two broad ways.

- The proof is weak. Passwords are short, reused, or stored badly. An attacker can guess them.
- The proof is handled badly. Session identifiers are predictable, exposed, or never expire. An attacker can steal or reuse them.

> [!note]+ Terminology
>
> A credential is a piece of evidence used to authenticate, such as a password or a one-time code. A session identifier (session ID) is a random token that the server maps to a user. A token is a self-contained credential that carries data and a signature, such as a JSON Web Token (JWT).

Broken authentication is not one bug. It is a family of related failures. The individual notes in this section explain each one: [[Weak-Passwords]], [[Credential-Stuffing]], [[Brute-Force-Web]], [[Password-Spraying]], [[Account-Enumeration]], [[Session-Fixation]], [[Session-Hijacking]], [[Insecure-Password-Reset]], [[Weak-MFA-Implementation]], [[Remember-Me-Vulnerabilities]], [[JWT-Implementation-Mistakes]], and [[OAuth-Implementation-Mistakes]]. This note gives the common model that ties them together.

### Why it matters

An attacker who breaks authentication gains the permissions of the victim. That may mean reading private messages, changing account details, making purchases, or reaching administrative functions. If the victim is an administrator, the attacker may take over the whole application. Authentication failures are common because they sit at the boundary between the public internet and private data.

## 2. Fundamentals: the authentication contract

A secure authentication system makes four promises.

1. Only the real user can produce valid evidence.
2. Evidence is checked with a constant, careful process.
3. A successful check produces a fresh, unpredictable session.
4. The session can be ended, expired, and revoked.

Each promise maps to a control.

| Promise | Main control | Typical failure |
|---|---|---|
| Real user only | Strong password policy, multi-factor authentication | Weak or reused passwords |
| Careful checking | Rate limiting, constant-time comparison, generic errors | Brute force and enumeration |
| Fresh session | Session ID rotation after login | Session fixation |
| Endable session | Secure cookies, expiry, server-side revocation | Session hijacking and stale sessions |

The contract is only as strong as its weakest link. A perfect password policy cannot save a system that leaves session IDs in the URL. Strong multi-factor authentication (MFA) cannot help if the password reset flow skips the second factor.

### The two trust boundaries

Authentication crosses two trust boundaries. The first boundary is the network between browser and server. Transport Layer Security (TLS) protects it. The second boundary is the application itself, between the login endpoint and the session store. Application logic protects it. Most broken authentication flaws sit at the second boundary because developers assume the login form is the only way in.

## 3. Technical internals: a login request step by step

The following diagram shows a healthy login flow. Each step is a place where a control can be missing.

```mermaid
flowchart TD
  A["Browser sends login form over TLS"] --> B["Server reads username and password"]
  B --> C["Server looks up the account record"]
  C --> D{"Account found?"}
  D -->|No| E["Run dummy hash and return generic error"]
  D -->|Yes| F["Compare password with stored hash"]
  F --> G{"Hash matches?"}
  G -->|No| E
  G -->|Yes| H{"Second factor required?"}
  H -->|Yes| I["Verify one-time code"]
  H -->|No| J["Rotate session identifier"]
  I --> K{"Code valid?"}
  K -->|No| E
  K -->|Yes| J
  J --> L["Create or update server-side session"]
  L --> M["Set Secure HttpOnly SameSite cookie"]
  M --> N["Return success response"]
```

The diagram shows three important ideas. First, the "account not found" path runs a dummy hash. This keeps timing similar to the real path and blunts user enumeration. Second, session rotation happens only after all factors pass. Third, the cookie carries security attributes. Each of these is explained in later notes.

### What the server stores

A beginner might expect the server to store the password. It should not. It stores a password hash (the output of a slow, salted one-way function). Modern guidance recommends Argon2id as the first choice, with bcrypt, scrypt, or PBKDF2 as acceptable alternatives. Hashing and salting are covered in depth in `04-Cryptography/` and in `Authentication-Security/Password-Hashing.md` of this vault.

The server also stores a session record. A simple record contains a session ID, a user identifier, a creation time, and an expiry time. In memory, that record may look like this:

```text
session_id = "a8f3...random 32 bytes..."
user_id    = 42
created    = 2026-11-26T10:00:00Z
expires    = 2026-11-26T22:00:00Z
```

This is illustrative data, not captured output. The important part is the shape: the browser knows only the random session ID, never the user record itself.

### Cookies and their attributes

The browser returns the session ID in a cookie. Four attributes matter.

- Secure: the browser sends the cookie only over HTTPS.
- HttpOnly: JavaScript cannot read the cookie, which blocks many theft attempts.
- SameSite: the browser restricts when the cookie is sent on cross-site requests.
- Path and Domain: they limit where the cookie is sent.

A missing attribute is a common broken authentication cause. [[Session-Hijacking]] explains the attack that follows.

## 4. Root cause and affected components

The root cause of broken authentication is trusting evidence without checking its strength, freshness, or origin. This root cause appears in several components.

- Login endpoint: accepts unlimited guesses, reveals whether an account exists, or returns detailed errors.
- Password storage: uses a fast hash such as MD5 or SHA-1, or stores passwords in plain text.
- Session manager: reuses a session ID across login, skips rotation, or never expires sessions.
- Password reset: uses guessable tokens or does not invalidate old sessions.
- Multi-factor flow: accepts a code without binding it to the login attempt, or lets the user skip it.
- Token validation: trusts unsigned data, ignores expiry, or accepts the wrong algorithm.

Affected components span the whole request path. A flaw in one component often defeats a strong control in another. For example, a perfect Argon2id hash does not help if the login endpoint allows a million guesses per minute.

> [!warning]+ Scope boundary
>
>Broken authentication is about proving identity. Access control decides what the proven identity may do. Students often mix the two. A user who logs in as themselves but reads another user's record is an access control problem ([[IDOR]]), not an authentication problem.

## 5. Security analysis: threats, prerequisites, and mechanism

### Threat model

The attacker is usually remote and unauthenticated. They control requests to the login endpoint and can read responses. They may control a malicious website that a victim visits. They may hold a list of leaked usernames and passwords. They rarely control the server or the network.

### Common prerequisites

Not every attack needs the same starting point.

- Credential stuffing needs a list of leaked credentials and no lockout.
- Brute force needs a known username and no rate limit.
- Session fixation needs the application to accept a session ID chosen by the attacker.
- Session hijacking needs a way to read the session ID, often an insecure cookie or a cross-site scripting flaw.
- Password reset abuse needs a reset token that is guessable or not bound to one account.

### Mechanism

The general attack mechanism has three phases.

1. Probe. The attacker learns how the authentication flow behaves. They compare responses for known and unknown users. They measure timing. They look at cookies and headers.
2. Guess or steal. The attacker tries passwords, reuses leaked credentials, or steals a session identifier.
3. Reuse. The attacker sends the stolen or guessed credential as if it were legitimate. The application accepts it because it cannot tell the difference.

The reason the application cannot tell the difference is that it treats the credential as proof of identity without checking how the credential was obtained. Rate limits, rotation, and expiry add checks that separate a real login from an replayed one.

### Impact

Impact depends on whose identity is taken.

- A normal user account: privacy loss, financial loss, spam, or reputational damage.
- A privileged account: full application control, data theft, persistence, and lateral movement to connected systems.
- A service account: access to internal application programming interfaces (APIs) and backend data stores.

Real incidents often start with one reused password and end with a large breach. This is why A07 Authentication Failures stays near the top of the OWASP Top 10 year after year.

## 6. Detection and prevention

### Detection

Detection has two layers.

- Active testing in an authorized lab. Send repeated logins and watch for lockout. Compare response bodies and timing for valid and invalid usernames. Inspect cookies after login and logout. Try to reuse a session ID after logout.
- Passive monitoring in production. Alert on many failed logins from one internet protocol (IP) address. Alert on one account receiving logins from many countries. Alert on successful logins that follow a burst of failures.

Illustrative detection logic in Python:

```python
# Illustrative only. Runs against logs you own in a lab.
from collections import defaultdict

failures = defaultdict(int)
for event in login_events:                 # event has ip, result, timestamp
    if event["result"] == "failure":
        failures[event["ip"]] += 1
    if failures[event["ip"]] >= 20:
        print("Alert: repeated failures from", event["ip"])
```

This code counts failures per IP address. It needs a source of log events and a threshold that fits the environment. A low threshold causes false positives on shared network address translation (NAT) gateways. A high threshold lets slow attacks through. Pair it with per-account counters.

### Prevention

Prevention follows the four promises from Section 2.

1. Enforce strong credentials. Use a breached-password check and a minimum length. Never cap length low. Never store plain text.
2. Slow down guessing. Apply per-account and per-IP rate limits. Add progressive delay. Lock accounts carefully to avoid denial of service.
3. Hide account state. Return the same message for unknown user and wrong password. Run a dummy hash for unknown users.
4. Protect sessions. Rotate the session ID after login and after privilege change. Set Secure, HttpOnly, and SameSite cookies. Expire idle and absolute sessions.
5. Add a second factor. Prefer phishing-resistant methods such as WebAuthn (a web authentication standard) over short message service (SMS) codes.
6. Validate tokens strictly. Verify signature, algorithm, audience, issuer, and expiry on every request.

### Mitigation during an incident

If an attack is underway, raise rate limits, invalidate all active sessions for affected accounts, force password resets, and preserve logs. Do not delete logs. Evidence supports later investigation.

## 7. Practical implementation: vulnerable and corrected code

Both examples are deliberately small. They run only in a local lab with dummy data. They are not working exploits against a real system.

### Vulnerable Express.js login handler

```javascript
// VULNERABLE - lab demonstration only. Do not deploy.
const express = require("express");
const app = express();
app.use(express.urlencoded({ extended: false }));

const users = { alice: { password: "1234" } }; // plain text password

app.post("/login", (req, res) => {
  const { username, password } = req.body;
  const user = users[username];
  if (!user) {
    return res.status(401).send("User does not exist"); // enumeration
  }
  if (user.password === password) {                    // plain comparison
    req.session.userId = username;                     // no rotation
    res.cookie("sid", req.session.id);                 // no attributes
    return res.send("Welcome");
  }
  res.status(401).send("Wrong password");
});
```

This handler has five flaws. It stores a plain text password. It reveals whether a user exists. It uses a fast string comparison. It does not rotate the session on login. It sets a cookie without Secure, HttpOnly, or SameSite. An attacker can guess freely, learn valid usernames, and later steal the session cookie.

Dependencies: Node.js 20 or later, Express 4, and express-session. Install them inside a lab container with `npm install express express-session`. Expected behaviour in the lab: repeated wrong passwords never slow down, and the response text differs for an unknown user.

### Corrected Express.js login handler

```javascript
// CORRECTED - still simplified for teaching.
const express = require("express");
const session = require("express-session");
const bcrypt = require("bcryptjs");
const rateLimit = require("express-rate-limit");

const loginLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 10,
  standardHeaders: true,
  legacyHeaders: false,
});

const DUMMY_HASH = bcrypt.hashSync("not-a-real-password", 12);

app.post("/login", loginLimiter, async (req, res) => {
  const { username, password } = req.body;
  const user = await db.users.findByUsername(username);
  const hash = user ? user.passwordHash : DUMMY_HASH;
  const ok = await bcrypt.compare(password, hash);
  if (!user || !ok) {
    return res.status(401).send("Invalid username or password");
  }
  req.session.regenerate((err) => {          // rotate on login
    if (err) return res.sendStatus(500);
    req.session.userId = user.id;
    res.cookie("sid", req.session.id, {
      httpOnly: true, secure: true, sameSite: "lax",
    });
    res.send("Welcome");
  });
});
```

Key changes: a rate limiter caps attempts, a dummy hash equalises timing, the error message is identical in all failure cases, bcrypt compares a stored hash, and `regenerate` rotates the session identifier. The cookie now carries security attributes. Note that a real application also needs TLS, a secure session store, and account lockout logic tuned to avoid denial of service.

### Vulnerable Django view and corrected view

```python
# VULNERABLE - lab demonstration only.
from django.http import HttpResponse
from django.contrib.auth.models import User

def login_view(request):
    username = request.POST["username"]
    password = request.POST["password"]
    try:
        user = User.objects.get(username=username)
    except User.DoesNotExist:
        return HttpResponse("No such user")
    if user.password == password:      # never compare plain text
        request.session["uid"] = user.id
        return HttpResponse("Welcome")
    return HttpResponse("Bad password")
```

Django stores hashed passwords in `user.password`, so a plain comparison will not work in a real project and this view fails open in surprising ways. The teaching point is that hand-written authentication bypasses the built-in, audited system.

```python
# CORRECTED - use Django's audited authentication framework.
from django.contrib.auth import authenticate, login
from django.middleware.csrf import CsrfViewMiddleware

def login_view(request):
    user = authenticate(
        request,
        username=request.POST.get("username", ""),
        password=request.POST.get("password", ""),
    )
    if user is None:
        return HttpResponse("Invalid username or password", status=401)
    login(request, user)               # rotates the session key
    return HttpResponse("Welcome")
```

`authenticate` checks the hash with the configured hasher and `login` cycles the session key. Add rate limiting at the reverse proxy or with a Django throttling package. The built-in CSRF middleware must stay enabled so that the login form cannot be forged.

## 8. Testing method in an authorized lab

1. Start a local application such as OWASP Juice Shop inside Docker on `127.0.0.1`. Use dummy accounts only.
2. Send ten wrong passwords for a known user and time the responses. A missing rate limit shows as constant fast replies.
3. Try an unknown username and a known username. Compare status codes, response length, and wording.
4. Log in, record the session cookie, log out, then replay the cookie. A server that accepts it has stale-session problems.
5. Inspect `Set-Cookie` with browser developer tools or `curl -i`. Confirm Secure, HttpOnly, and SameSite are present.
6. Confirm that the session ID changes across login. Compare values before and after.

An illustrative `curl` inspection (not captured output):

```bash
curl -i -X POST http://127.0.0.1:3000/login \
  -d "username=alice&password=wrong" | head -n 12
```

This prints the first twelve lines of the response, including headers. The `-i` flag includes headers. The `-d` flag sends a form body. Run it only against the local lab host.

## 9. Advanced: defense in depth and trade-offs

Strong authentication at scale needs more than one control.

- Use a central identity provider so that many applications share one audited login service. This reduces drift between teams. OpenID Connect is a common standard for this pattern.
- Prefer phishing-resistant MFA. SMS and email codes can be intercepted. WebAuthn uses public-key cryptography bound to the site origin.
- Monitor sessions, not just logins. A session that suddenly changes internet protocol address or device fingerprint deserves a step-up check.
- Design for revocation. Stateless tokens are convenient but hard to revoke. Keep a short access-token life and a rotating refresh token, or keep sessions server-side.
- Balance lockout against denial of service. An attacker can lock out many accounts on purpose. Rate limit by IP and by account, and use delays before hard locks.

A common trade-off is user experience versus friction. Every extra check annoys some users. The right level follows the value of the asset. An email client may need only a password plus risk-based checks. A bank transfer needs a second factor.

> [!important]+ Key takeaway
>
> Authentication is a chain of checks, not a single form. Strength comes from the weakest check. Fix the login form, the hash storage, the session lifecycle, and the recovery flow together, or an attacker will simply go around the control you added.

## 10. Summary

Broken authentication means the application accepts a false identity or loses track of a real one. The root cause is weak evidence or careless handling of that evidence. The main controls are strong hashing, rate limiting, generic errors, session rotation, secure cookies, MFA, and strict token validation. Each control defends against a specific attack described in the rest of this section. Test every control in a local lab, and monitor both login attempts and session behaviour in production.

## References

- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Authentication documentation](https://docs.djangoproject.com/en/5.2/topics/auth/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [express-session middleware](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [NIST Special Publication 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Testing Authentication](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
