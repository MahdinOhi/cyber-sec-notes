---
title: Password-Based Authentication
aliases:
  - Password Login
  - Password Authentication
tags:
  - web-security
  - authentication
  - passwords
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Password-Based Authentication

> [!info]+ Key idea
>
> Password-based authentication proves identity with a secret the user knows. The server never stores that secret. It stores a slow, salted verifier and checks a supplied password against it with a constant-time comparison.

## 1. Fundamentals

Password authentication is the most common form of single-factor authentication. The user supplies an identifier, such as `demo@example.test`, and a secret password. The server resolves the identifier to an account, derives a verifier from the supplied password, and compares it with a stored verifier. If the values match, the server considers the identity proven and starts a session.

The word "password" usually means a memorized secret. A passphrase is a longer variant made from several words. A personal identification number (PIN) is a short numeric password. All three belong to the knowledge factor category described in [[Authentication-Factors]]. Their strength comes from secrecy and length, not from any property of the characters themselves.

Password authentication remains common for several reasons. It is simple to implement, users understand it, and it works on every device. It also has serious weaknesses. Users choose short and predictable values. They reuse the same value on many sites. They write passwords down or share them. A password can be phished from a fake page. A breach on one site can supply credentials for another. These weaknesses are the reason password authentication is rarely used alone for sensitive systems.

The central rule of password storage is simple. Never store the plaintext password. Store a verifier produced by a slow, salted, memory-hard key derivation function (KDF) such as Argon2id. When a user logs in, the server recomputes the verifier from the supplied value and compares it with the stored one. An attacker who steals the database gets only verifiers, which are expensive to attack offline. [[Password-Storage]] and [[Password-Hashing]] cover the details.

A second rule follows from the first. The server should never learn the plaintext password for more than the few milliseconds needed to verify it. Avoid logging request bodies on login routes. Avoid sending passwords to analytics tools. Avoid placing passwords in URLs, because browser history and server logs record them. Use POST bodies over HTTPS.

Password authentication interacts with several adjacent controls. Password policy shapes what users may choose. Rate limiting limits online guessing. Account lockout slows repeated failures. Recovery restores access when a password is forgotten. Multi-factor authentication adds a second category. Each of these is developed in a dedicated note in this chapter.

A helpful distinction is between online and offline attacks. An online attack sends guesses to the server. The server can throttle it. An offline attack happens after an attacker steals the verifier database and tests guesses locally. No server-side rate limit can stop an offline attack. The only defenses are a slow memory-hard KDF and a unique salt per user. Keeping this distinction clear prevents a common mistake: believing that lockout alone protects stored passwords.

The lifecycle of a password has five stages. Creation sets the initial value and should check it against a breach list. Storage turns it into a verifier with a slow KDF. Use happens at every login and should never expose the value in logs or URLs. Rotation replaces the value after a suspected compromise or an explicit user action. Destruction removes the verifier when the account closes. A design that addresses only the storage stage leaves the other stages unguarded.

Users rarely choose passwords in isolation. A password manager generates a long random value and fills it only for the correct origin. This improves both length and uniqueness. Applications should support password managers by allowing paste into password fields, by using standard form fields, and by avoiding scripts that break autofill. Blocking paste is a misguided policy that pushes users toward shorter, reusable values.

There is also a distinction between secret and identifying data. The username is public; the password is secret. Many legacy systems blur this by using an email address as the username and treating it as confidential. Modern designs accept that identifiers are discoverable and focus protection on the verifier and on the second factor. This is why generic error messages matter: they protect the only secret that remains.

## 2. Architecture and Technical Internals

A password login request crosses several components. The following diagram shows the sequence.

```mermaid
sequenceDiagram
  participant U as Claimant
  participant B as Browser
  participant S as Server
  participant D as User database
  U->>B: Enter username and password
  B->>S: HTTPS POST with credentials
  S->>D: Look up account by username
  D-->>S: Return encoded hash or dummy hash
  S->>S: Derive candidate with KDF
  S->>S: Constant-time compare
  S-->>B: Generic success or failure
  B-->>U: Session cookie or error
```

The browser sends credentials in a POST body over HTTPS. The server looks up the account. If the account does not exist, the server still performs a dummy derivation so the timing matches a real case. This prevents an attacker from enumerating accounts by measuring response time. The server derives a candidate verifier using the parameters stored inside the encoded hash. A constant-time comparison decides success. The response is generic for all failures.

The encoded hash is a single string that contains the algorithm name, the cost parameters, the salt, and the digest. This design lets the server upgrade parameters without invalidating existing users. When a user logs in with an old, weaker hash, the server can verify it and then compute a new hash with current parameters. This is called lazy upgrading. [[Password-Hashing]] explains the encoding format used by libraries.

The KDF is deliberately slow and memory-hard. Argon2id is the preferred choice. The OWASP Password Storage Cheat Sheet recommends a minimum configuration of 19 MiB of memory, two iterations, and one degree of parallelism. This makes each guess expensive on commodity hardware and much harder to accelerate on graphics processors. If Argon2id is unavailable, scrypt with a cost of two to the power of seventeen, block size eight, and parallelism one is the next choice. For legacy systems, bcrypt with a work factor of at least ten is acceptable, with a 72-byte input limit. When FIPS compliance is required, PBKDF2 with HMAC-SHA-256 and at least 600,000 iterations is the standard path. All four algorithms are compared in [[bcrypt-and-scrypt-and-PBKDF2]].

Salting and peppering add protection. A salt is a unique random value stored with the hash. It ensures that two users with the same password have different verifiers and that precomputed rainbow tables do not work. Modern libraries generate and store the salt automatically. A pepper is a secret value shared across all passwords and stored outside the database. It protects hashes if only the database leaks. [[Salting-and-Peppering]] covers both.

The account record also holds failure state. A failed count and a lockout timestamp support throttling. A password-changed timestamp lets the server reject sessions created before a credential change. These fields are part of a complete design, not optional extras.

Framework internals vary. Django stores encoded hashes in the `password` field of the user model and provides `check_password` and `set_password` helpers. It uses Argon2id by default in current releases and supports multiple hashers for upgrades. Express has no built-in user system, so applications use libraries such as `argon2` or `bcryptjs` and store the encoded hash in their own database. Both frameworks rely on the same underlying principle: delegate the cryptography to a maintained library.

> [!important]+ Never hand-roll cryptography
>
> Do not write your own hashing loops, salt generation, or comparison functions. Use Argon2id through a vetted library. Hand-written crypto almost always contains subtle flaws that are invisible to the author and obvious to an attacker.

## 3. Security Analysis

Password systems face a well-understood set of attacks. Each has a specific root cause and control.

Credential stuffing uses username and password pairs from a breach. Attackers automate logins across many sites because users reuse credentials. The root cause is reuse plus unlimited attempts. Controls include rate limiting, breach checks against known leaked passwords, multi-factor authentication, and alerting on many accounts failing from one source. [[Account-Lockout-and-Rate-Limiting]] develops the mechanisms.

Brute-force attacks try many passwords against one account. The root cause is weak passwords and unlimited attempts. Controls include a strong KDF, rate limits, and lockout. A password policy that enforces length and screens against a breached-password list helps more than arbitrary character rules. See [[Password-Policies]].

Offline cracking happens after a database theft. The root cause is a fast hash or a missing salt. Controls are Argon2id, a unique salt, and a pepper stored outside the database. The work factor must be tuned so that verification stays acceptable for users but expensive for an attacker.

Account enumeration reveals which usernames exist. The root cause is distinct error messages or timing differences. The control is a generic response and a dummy hash for missing accounts. Avoid messages such as "no such user" on a login route.

Password reset abuse is an alternate path to the same goal. An attacker who cannot crack the hash may reset it through a weak email flow. The reset token must be random, single-use, and short-lived. [[Account-Recovery-and-Password-Reset]] covers the full flow.

Transport interception is possible if the login page is served over plain HTTP. TLS protects the credential in transit. HSTS reduces downgrade risk. The deeper protocol treatment belongs to `Web-Fundamentals/`.

Logging mistakes cause credential leaks. A framework that logs all POST bodies will write passwords into log files. A reverse proxy that records full URLs will capture credentials placed in query strings. Review logging configuration on every authentication route and scrub secret fields.

The table below maps attacks to controls for quick reference.

| Attack | Root cause | Control |
|---|---|---|
| Credential stuffing | Reuse and no throttling | Rate limits plus MFA |
| Brute force | Weak secret and no limit | KDF plus lockout |
| Offline cracking | Fast hash or no salt | Argon2id with salt and pepper |
| Enumeration | Distinct errors and timing | Generic errors and dummy hash |
| Reset abuse | Weak token | Single-use short-lived token |
| Transport capture | No TLS | HTTPS and HSTS |

Detection relies on structured logs. Record a timestamp, a source address, an account identifier, and an outcome for each attempt. Never record the submitted password. Alert on a high failure rate for one account, which suggests brute force, and on many accounts targeted from one source, which suggests stuffing or spraying. Record a successful login from a new device and require step-up for sensitive actions.

Limitations must be stated plainly. A perfect password system is still vulnerable to phishing, keyloggers, and social engineering. Password authentication alone does not provide high assurance. NIST SP 800-63B-4 allows single-factor authentication at AAL1 but recommends additional factors for higher risk. Treat password authentication as a base layer rather than a complete solution.

## 4. Practical Implementation

The examples use dummy users and localhost. They depend on maintained libraries and show both a vulnerable pattern and its correction.

### Django

The vulnerable pattern compares plaintext values. Never do this.

```python
# VULNERABLE — do not use
def bad_login(request):
    user = User.objects.filter(username=request.POST["username"]).first()
    if user and user.password == request.POST["password"]:
        login(request, user)
```

This code stores and compares plaintext passwords. A database leak exposes every credential. The secure alternative uses Django's built-in helpers.

```python
# SECURE — local lab example
from django.contrib.auth import authenticate, login
from django.http import JsonResponse
from django.views.decorators.http import require_POST

@require_POST
def good_login(request):
    user = authenticate(
        request,
        username=request.POST.get("username", ""),
        password=request.POST.get("password", "")
    )
    if user is None:
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    login(request, user)
    return JsonResponse({"detail": "ok"})
```

`authenticate` runs the configured hashers and performs a constant-time check. It returns `None` for both an unknown user and a wrong password, so the view can return one generic message. `login` rotates the session key. Dependencies are Django and a local database. Expected input is a POST body. Expected output is a 401 error or a success response with a cookie. A common error is reading `request.GET` instead of `request.POST`, which places credentials in the URL. Verify locally with `curl -i -X POST http://127.0.0.1:8000/login -d "username=demo&password=lab-only"`.

Check the active hashers with a shell command during testing:

```bash
python manage.py shell -c "from django.conf import settings; print(settings.PASSWORD_HASHERS)"
```

This prints the ordered list of hashers. Django uses the first entry for new hashes and can verify any entry in the list. Expected output is a Python list containing `Argon2PasswordHasher`. A common error is placing a weak hasher first, which affects all new accounts.

### Express.js

The vulnerable pattern stores the password directly in a document.

```javascript
// VULNERABLE — do not use
app.post("/bad-login", async (req, res) => {
  const user = await findLocalUser(req.body.username);
  if (user && user.password === req.body.password) res.json({ ok: true });
});
```

This code leaks plaintext passwords from the database and uses a non-constant-time comparison. The corrected version uses `argon2`.

```javascript
// SECURE — local lab example
const argon2 = require("argon2");

app.post("/login", async (req, res) => {
  const { username, password } = req.body;
  const user = await findLocalUser(username);
  const ok = user ? await argon2.verify(user.hash, password) : false;
  if (!ok) return res.status(401).json({ detail: "Invalid credentials" });
  req.session.regenerate(() => {
    req.session.userId = user.id;
    res.json({ detail: "ok" });
  });
});
```

`argon2.verify` reads the algorithm and parameters from the encoded hash and performs a constant-time comparison. On success, the session identifier is regenerated. Dependencies are installed with `npm install express express-session argon2`. The session middleware must also be configured with a secret from the environment. Expected input is JSON or a form body. Expected output is a 401 error or a success body. A common error is passing a plaintext password to a fast hash such as SHA-256 before storage. Verify locally with `curl -i -X POST http://127.0.0.1:3000/login -H "Content-Type: application/json" -d "{\"username\":\"demo\",\"password\":\"lab-only\"}"`.

Passwords must never travel in query strings:

```bash
curl -i "http://127.0.0.1:3000/login?username=demo&password=lab-only"
```

This command is shown only to illustrate what not to do. The URL is logged by browsers, proxies, and servers. Always use a POST body over HTTPS.

## 5. Advanced Topics

Password breach checking improves security without changing the hash. When a user sets a password, the application hashes it and sends only a short prefix of the hash to a breach service. The service returns the count of matching prefixes from known leaks. If the count is high, the application rejects the value. The full password never leaves the server. This is the k-anonymity model used by the Pwned Passwords service. It addresses weak and reused passwords more effectively than character-class rules.

Lazy hash upgrades keep a system current. When a user logs in, the server checks the encoded hash. If it uses old parameters, the server verifies it with the old settings and immediately stores a new hash with current settings. Over time the database migrates without forcing a global password reset. The upgrade must happen only after successful verification.

Rehash-on-change is a related idea. Any password change should use the current strongest configuration. Administrators should schedule periodic reviews of the cost parameters because hardware gets faster. A configuration that was expensive five years ago may be cheap today.

Passwordless designs remove the knowledge factor entirely. Passkeys and WebAuthn use public-key credentials bound to an origin. They resist phishing and eliminate reusable secrets. [[Passwordless-Authentication]] and [[Passkeys]] explain the model. Many systems keep a password as a fallback, but a weak fallback undermines a strong primary method, so the fallback should be removed where possible.

Delegated password management through an identity provider centralizes policy. Applications then trust signed assertions instead of storing their own verifiers. This reduces the number of places where passwords exist. The trade-off is dependence on the provider and the need to validate assertions correctly, which is covered in [[OpenID-Connect]].

Research on password strength has changed practice. Length is a better predictor of resistance to guessing than symbol variety. The NIST guidance discourages forced periodic rotation and arbitrary composition rules because they lead to predictable choices. Rotation should happen after a suspected compromise, not on a fixed calendar. See [[Password-Policies]].

Global password operations need planning. Changing the Argon2id memory cost across a fleet affects login latency and server capacity. Raise parameters gradually and measure the effect on the ninety-fifth percentile response time. A sudden jump can overload authentication servers during peak traffic. Keep the old parameters readable so existing hashes still verify, and let lazy upgrades migrate accounts over days or weeks.

There is also a multi-region concern. If user data is replicated across regions, password changes must propagate quickly. A stale verifier in one region can accept a password that should no longer work. Either centralize authentication or use a write-through design with strong consistency for credential changes. Session invalidation has the same requirement, which is discussed in [[Session-Expiration-and-Invalidation]].

Finally, consider the endpoint that changes a password. It must require the current password, revoke existing sessions, and notify the user through a trusted channel. A change endpoint that trusts only a session cookie is dangerous, because an attacker with a stolen session could lock the victim out by changing the password. Requiring the current password turns the change into a fresh proof of the knowledge factor.

> [!important]+ Standards anchor
>
> The OWASP Password Storage Cheat Sheet recommends Argon2id with 19 MiB, two iterations, and parallelism one. NIST SP 800-63B-4 is the current federal guideline, released as final in July 2025. Both were checked on 2026-11-26.

## Summary

Password authentication is simple but fragile. The server stores a slow salted verifier, never the secret. Verification uses a constant-time comparison through a trusted library. Online attacks are throttled; offline attacks are slowed by the KDF. Breach checks, MFA, and careful logging complete the defense. The next note examines [[Password-Storage]] in detail.

## References

- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Authentication Documentation](https://docs.djangoproject.com/en/stable/topics/auth/) — Django Software Foundation. Accessed 2026-11-26.
- [argon2 npm package](https://github.com/ranisalt/node-argon2) — argon2 project. Accessed 2026-11-26.
- [Have I Been Pwned API — Pwned Passwords](https://haveibeenpwned.com/API/v3#PwnedPasswords) — Troy Hunt. Accessed 2026-11-26.
