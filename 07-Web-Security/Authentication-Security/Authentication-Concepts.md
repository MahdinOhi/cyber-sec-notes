---
title: Authentication Concepts
aliases:
  - Authentication Basics
  - Identity Verification Concepts
tags:
  - web-security
  - authentication
  - fundamentals
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Authentication Concepts

> [!info]+ Key idea
>
> Authentication is the process of proving that a user, service, or device is who it claims to be. It answers the question "who are you" before the application decides "what you may do".

> [!important]+ Terminology note
>
> This vault uses the words of NIST SP 800-63B-4. Identification is the claim of an identity. Authentication is the proof of that claim. Authorization decides what a proven identity may access. Accountability records what the identity did. Keep these four ideas separate.

## 1. Fundamentals

Authentication is the process of establishing, with an acceptable level of confidence, that an entity is the one it claims to be. The entity is called the claimant (the party that seeks access). The system that checks the claim is the verifier (also called the relying party). The claim is usually a user name, an email address, or an account number. The proof is one or more authentication factors, such as a password, a one-time code, or a fingerprint.

Consider a simple example. A person opens a browser and visits a local test application at `http://localhost:8000/login`. The person types a user name `demo@example.test` and a password. The application sends these values to a server over HTTPS. The server compares the supplied password with a stored password verifier. If the comparison succeeds, the server creates a session and returns a cookie. Later requests carry that cookie, and the server treats the requests as coming from the same person.

Authentication matters because almost every other security control depends on identity. Access control lists, audit logs, per-user data, and privilege levels all assume the system knows who is acting. If authentication is weak, an attacker can wear another person's identity and every downstream control gives the wrong answer. For this reason, broken authentication is a recurring category in major risk lists. In the OWASP Top 10 2025, authentication problems appear under A07 Authentication Failures. This is the renamed successor of A07 Identification and Authentication Failures in the 2021 release.

Several terms appear together in this domain. Learn them early:

- Identifier. A value that names an account, such as `demo@example.test`. It is not a secret.
- Credential. A secret value that proves a claim, such as a password or a private key.
- Authenticator. The thing that produces or holds a credential, such as a password manager or a security key. NIST SP 800-63B-4 uses "authenticator" for the mechanism, not only the device.
- Verifier. The server-side data used to check a credential. For passwords, the verifier is a salted hash, never the plaintext password.
- Session. A server-side record of a successful authentication that allows later requests without repeating the full proof.
- Token. A self-contained or opaque value that carries authentication state between services.

Authentication differs from two nearby ideas. Authorization happens after authentication and decides which resources the proven identity may use. For example, authentication proves the caller is `demo@example.test`; authorization decides whether that account may read `/admin/reports`. The two checks must both exist. A system that authenticates but never authorizes is vulnerable to horizontal and vertical privilege escalation. Session management is the mechanism that preserves authentication across many stateless HTTP requests. It is covered in [[Session-Fundamentals]].

The full identity lifecycle has several stages beyond the moment of login. Enrollment creates an account and collects the initial authenticator. Binding adds a second authenticator, such as a phone number or a security key. Authentication is the recurring proof event. Credential management covers changes, rotation, and revocation. Recovery restores access when a credential is lost. Deregistration closes the account and removes its data. A secure design addresses every stage. Many real failures happen at the edges of the lifecycle, especially enrollment and recovery, because those stages are less visible than the login screen.

This distinction leads to a useful mental model. Think of authentication as a pipeline. The claimant supplies an identifier and a credential. The system resolves the identifier to an account record. The system retrieves the stored verifier. The system runs the verification algorithm. The system evaluates policy, such as lockout state and risk signals. The system issues an authentication decision. Each stage can fail, and each stage can leak information. A defender examines the whole pipeline rather than only the password check.

Authentication also serves several purposes that are easy to overlook. It supports personalization, because the system can load user preferences after identity is known. It supports accountability, because audit records can name the actor. It supports access control, because permissions attach to identities. It supports billing and quotas, because usage can be charged per account. When authentication is broken, all of these functions fail together. That is why authentication is treated as a foundational control rather than a feature.

## 2. Architecture and Technical Internals

A typical web authentication flow has four trust boundaries. The browser is not trusted. The network is not trusted. The application server is partially trusted. The database is the last storage boundary. Each boundary needs its own protection.

The following diagram shows the movement of credentials and state through these boundaries.

```mermaid
flowchart TD
  U["Claimant at browser"] --> C["Credential entry over HTTPS"]
  C --> N["Network boundary TLS"]
  N --> V["Verifier in application server"]
  V --> H["Password hash comparison"]
  H --> D["User database"]
  V --> S["Session or token creation"]
  S --> B["Set-Cookie or Authorization header"]
  B --> U
```

The claimant enters a credential in the browser. Transport Layer Security (TLS) protects the value while it crosses the network. The verifier retrieves the stored hash from the database and runs a constant-time comparison. If the comparison succeeds, the server creates a session or a token and returns it through a response header. The browser stores that value and attaches it to later requests.

The verifier never stores the plaintext password. It stores a password verifier produced by a slow, salted, memory-hard function such as Argon2id. That subject is developed in [[Password-Storage]] and [[Password-Hashing]]. The comparison step must use a constant-time routine. A naive string comparison may return early on the first differing byte. The time it takes then leaks how many bytes were correct. An attacker can measure that timing across many requests and recover the value byte by byte.

Authentication state travels in one of two ways. In stateful authentication, the server keeps a session record keyed by a random session identifier. The browser holds only that identifier in a cookie. In stateless authentication, the server issues a signed token, usually a JSON Web Token (JWT). The token carries its own data and the server verifies a signature instead of looking up a record. Both approaches are compared in [[Stateless-and-Stateful-Authentication]].

The user database stores more than the verifier. It holds a unique identifier, a failure counter, a lockout timestamp, and possibly a password-change timestamp. These fields support lockout, recovery, and invalidation of old sessions. The exact fields vary by design, but the pattern is stable across frameworks. A typical account record contains the following values:

| Field | Purpose | Secret |
|---|---|---|
| `user_id` | Primary key for the account | No |
| `username` | Human-facing identifier | No |
| `password_hash` | Encoded verifier from a slow KDF | Yes |
| `failed_count` | Rolling count of bad attempts | No |
| `locked_until` | Timestamp for temporary lockout | No |
| `password_changed_at` | Timestamp used to reject old sessions | No |

The verifier column is the only field that must resist offline attack. The other fields support policy and monitoring. Notice that the username is not a secret. Treating it as one leads to weak designs that break password managers and breach-checking services.

The verification step deserves close attention. When a credential arrives, the server first looks up the account. If no account exists, the server should still run a dummy hash comparison so that the response time matches the real case. This technique prevents timing-based account enumeration. If the account exists, the server extracts the algorithm and parameters from the stored encoded hash. It derives a candidate verifier from the supplied password and the stored salt. It then compares the candidate with the stored digest using a constant-time function. Only after this step does the server evaluate lockout and issue a decision. Doing expensive work before revealing failure keeps the observable timing uniform.

A key idea in modern authentication is the authenticator assurance level (AAL). NIST SP 800-63B-4 defines three levels. AAL1 allows single-factor authentication. AAL2 requires two different factors and approved cryptography. AAL3 requires a hardware-backed authenticator with verifier impersonation resistance. Choosing an AAL is a risk decision, not a purely technical one. A banking application usually needs AAL2 or higher. A public forum may accept AAL1.

## 3. Security Analysis

Authentication has a small number of root causes that produce most failures. Study these causes once and they explain dozens of specific attacks.

First, weak verifiers. If a system stores fast hashes such as SHA-256, an attacker who steals the database can test billions of guesses per second on graphics hardware. The fix is a slow, memory-hard function with a per-user salt. Details are in [[Password-KDFs]].

Second, weak or reused credentials. Users choose short passwords and reuse them across sites. Attackers use credential stuffing, which means trying username and password pairs leaked from one site against another. Rate limiting and breach checks reduce this risk. See [[Account-Lockout-and-Rate-Limiting]].

Third, transport exposure. If credentials cross the network without TLS, any observer can read them. If a login page is available over plain HTTP, a downgrade attack becomes possible. HSTS and redirect discipline address this, and the deeper protocol treatment lives in `Web-Fundamentals/`.

Fourth, broken session handling after login. An attacker who fixes or steals a session identifier bypasses authentication completely. Session fixation, session hijacking, and weak cookie attributes are classic problems. They are covered in [[Session-Identifiers]] and [[Secure-Cookie-Attributes]].

Fifth, faulty recovery. A password reset flow that trusts a hidden field or a predictable token gives an attacker a clean path to account takeover. The flow is analyzed in [[Account-Recovery-and-Password-Reset]].

Sixth, information leakage. A login form that says "unknown user" for one case and "wrong password" for another lets an attacker enumerate valid accounts. The safe pattern is a generic failure message for all cases. Timing must also be similar, because a missing account may skip the expensive hash comparison and return faster.

The impact of authentication failure is usually account takeover. From there, an attacker reads private data, performs actions as the victim, and pivots to other systems. In an administrative account, the impact becomes full application compromise.

Detection relies on logs. Record every failed login, every lockout, every successful login from a new device, and every password change. Never log passwords or full session identifiers. Alert on spikes in failures across many accounts, which suggests password spraying, and on high failure rates for a single account, which suggests brute force. Logging is developed in [[Authentication-Logging]].

The main attack classes map cleanly to root causes. The table below is a reference you can reuse across this chapter.

| Attack class | Root cause | Primary control |
|---|---|---|
| Offline cracking | Fast or unsalted hash | Argon2id with unique salt |
| Credential stuffing | Reused passwords | Rate limits and breach checks |
| Brute force | Unlimited attempts | Lockout and throttling |
| Session fixation | Identifier not rotated at login | Rotate on privilege change |
| Session hijacking | Weak cookie or transport | `Secure`, `HttpOnly`, TLS |
| Account enumeration | Distinct error messages | Generic responses, uniform timing |
| Recovery abuse | Weak reset token or email | Single-use, short-lived tokens |

Prevention is layered. Use strong verifiers. Require multiple factors for sensitive actions. Rate-limit every credential-checking endpoint. Use generic errors. Rotate session identifiers at login. Protect cookies with `Secure`, `HttpOnly`, and `SameSite`. Monitor and alert. No single control is enough.

AuthN and authZ must be checked at every request, not only at login. A common design error is to authenticate once and then trust a client-supplied role field on later calls. The role must be derived from server-side state. If a token carries roles, the token must be signed and its signature verified on every request, and a revocation check should be applied where immediate cut-off matters.

> [!warning]+ Common misconception
>
> "We use HTTPS, so our authentication is secure." TLS protects credentials in transit. It does nothing about weak password hashes, credential stuffing, session theft, or a broken reset flow. Transport security is necessary but not sufficient.

## 4. Practical Implementation

This section shows the shape of correct authentication in two popular frameworks. Both examples use local test data only and both avoid any hand-written cryptography.

### Django

Django ships an authentication framework that handles hashing, session creation, and password validation. The default hasher in modern Django is Argon2id. A minimal login view uses the built-in functions and never compares passwords directly.

```python
# views.py — local lab example, dummy credentials only
from django.contrib.auth import authenticate, login
from django.http import JsonResponse
from django.views.decorators.http import require_POST

@require_POST
def demo_login(request):
    username = request.POST.get("username", "")
    password = request.POST.get("password", "")
    user = authenticate(request, username=username, password=password)
    if user is None:
        return JsonResponse({"detail": "Invalid credentials"}, status=401)
    login(request, user)  # rotates the session key on success
    return JsonResponse({"detail": "ok"})
```

This view calls `authenticate`, which runs the configured password hashers and returns a user object or `None`. The `login` function rotates the session key to prevent session fixation. The error message is generic, so it does not reveal whether the account exists. Dependencies are Django and a local database. Expected input is a POST with two form fields. Expected output is either a 401 JSON error or a success message with a session cookie. A common error is forgetting `require_POST`, which allows login through a GET request and leaks credentials into logs and browser history. You can verify the behavior with `curl -i -X POST http://127.0.0.1:8000/login -d "username=demo&password=lab-only"` against a local development server.

The hashers are configured in settings:

```python
# settings.py — ordered from strongest to weakest
PASSWORD_HASHERS = [
    "django.contrib.auth.hashers.Argon2PasswordHasher",
    "django.contrib.auth.hashers.PBKDF2PasswordHasher",
]
```

Django stores a hash string that contains the algorithm, parameters, salt, and digest. On login, it reads the parameters from the stored string, so old hashes remain valid after parameters are raised. This property, called hash upgrading, is explored in [[Password-Hashing]].

### Express.js

Express has no built-in authentication system, so the application composes trusted libraries. A common stack uses `argon2` for hashing and `express-session` for state. Never write the password comparison by hand.

```javascript
// app.js — local lab example, dummy credentials only
const express = require("express");
const session = require("express-session");
const argon2 = require("argon2");

const app = express();
app.use(express.urlencoded({ extended: false }));
app.use(session({
  name: "lab.sid",
  secret: process.env.SESSION_SECRET, // loaded from the environment, not source
  resave: false,
  saveUninitialized: false,
  cookie: { secure: false, httpOnly: true, sameSite: "lax" }
}));

app.post("/login", async (req, res) => {
  const { username, password } = req.body;
  const user = await findLocalUser(username); // parameterized query in real code
  const ok = user ? await argon2.verify(user.hash, password) : false;
  if (!ok) return res.status(401).json({ detail: "Invalid credentials" });
  req.session.regenerate((err) => {
    if (err) return res.sendStatus(500);
    req.session.userId = user.id;
    res.json({ detail: "ok" });
  });
});
```

This code registers a session middleware with a secret from the environment. On login, it looks up a local user and calls `argon2.verify`, which performs a constant-time check against the stored encoded hash. The `regenerate` call issues a new session identifier after success, which prevents session fixation. `secure: false` is used only for local plain HTTP testing; a real deployment behind HTTPS must set it to true. Dependencies are installed with `npm install express express-session argon2`. Expected input is a URL-encoded POST. Expected output is a 401 error or a success body with a session cookie. A common error is storing the session secret in source control. Verify locally with `curl -i -X POST http://127.0.0.1:3000/login -d "username=demo&password=lab-only"`.

> [!note]+ Safe comparison
>
> Both examples delegate the check to a library. The `===` operator on secrets must never appear in application code. Library verification functions use constant-time comparison internally.

## 5. Advanced Topics

At enterprise scale, authentication becomes a system design problem. Several patterns matter.

Single sign-on (SSO) centralizes authentication in an identity provider. Applications trust signed assertions instead of collecting passwords themselves. OpenID Connect provides an identity layer on top of OAuth 2.0, and its flow is studied in [[OpenID-Connect]]. SSO reduces password reuse and gives one place to enforce policy. The trade-off is that the identity provider becomes a high-value target.

Risk-based authentication adds context to the decision. The system considers device fingerprint, geographic location, time of day, and network reputation. A request that matches the usual pattern proceeds with one factor. An unusual request triggers an extra factor. This is sometimes called adaptive authentication. NIST SP 800-63B-4 discusses risk management and continuous evaluation around authentication decisions.

Continuous authentication moves beyond a single login event. Instead of trusting a session for hours, the system keeps evaluating signals during the session. Behavioral biometrics, such as typing rhythm, are one example. This field is still active research and results vary. Treat claims carefully and prefer established signals such as re-authentication before sensitive actions.

Phishing-resistant authentication removes the shared secret that a fake site can steal. WebAuthn and passkeys bind a credential to the legitimate origin, so a look-alike domain cannot obtain a usable signature. This is the strongest practical answer to credential theft and is covered in [[Passkeys]] and [[WebAuthn]].

Account recovery is the weakest link in many strong systems. An attacker who cannot beat Argon2id may instead abuse a help desk or a recovery email. Any recovery path is effectively an alternate login path and must be defended with the same care. See [[Recovery-Mechanisms]].

> [!important]+ Standards anchor
>
> The current NIST guideline is SP 800-63B-4, released as final in July 2025. It supersedes the 2017 Revision 3 text. When an older article cites SP 800-63B without a revision, check which version it means.

## Summary

Authentication proves identity before authorization grants access. The core components are an identifier, a credential, an authenticator, a verifier, and a stored verifier based on a slow salted hash. State is preserved with sessions or tokens. Most failures come from weak hashes, weak credentials, transport exposure, poor session handling, broken recovery, and information leakage. Defense is layered and relies on trusted libraries. The next notes build each component in detail, starting with [[Authentication-Factors]].

## References

- [NIST SP 800-63B-4: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — National Institute of Standards and Technology, final July 2025. Accessed 2026-11-26.
- [NIST SP 800-63 Digital Identity Guidelines, Revision 4](https://pages.nist.gov/800-63-4/) — National Institute of Standards and Technology, July 2025. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025, A07 Authentication Failures](https://owasp.org/Top10/A07_2025-Authentication_Failures/) — OWASP, 2025. Accessed 2026-11-26.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Django Authentication Documentation](https://docs.djangoproject.com/en/stable/topics/auth/) — Django Software Foundation. Accessed 2026-11-26.
- [express-session README](https://github.com/expressjs/session) — Express.js project. Accessed 2026-11-26.
- [MDN Web Docs: Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies) — Mozilla. Accessed 2026-11-26.
