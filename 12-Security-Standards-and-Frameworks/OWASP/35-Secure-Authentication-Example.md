---
title: Secure Authentication Example
module: Security Standards and Frameworks
category: Practice and Labs
difficulty: Intermediate
tags:
  - owasp
  - authentication
  - session-management
  - secure-code
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
  - https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
---

# Secure Authentication Example

> [!info]+ Key idea
>
> Secure authentication verifies identity, protects credentials, and manages the session that follows login. A strong login form with a weak session is still a broken authentication system.

## Introduction

Authentication is the process of establishing that a user is who they claim to be. In a web application it has two parts that must both be correct. The first part is credential verification: the application checks a password, a token, or a second factor. The second part is session management: the application creates a credential that the browser sends with later requests.

Most authentication failures are not exotic. They are ordinary mistakes repeated across applications. Passwords are stored with a fast hash. Error messages reveal which part failed. The session identifier stays the same before and after login. Logout deletes a browser cookie but leaves the server session alive. Password reset tokens never expire.

This note works through a complete local example in Python with Flask. It shows a vulnerable version, a corrected version, and a verification script. All examples use synthetic data and a local target. See [[11-A07-2025-Authentication-Failures]] for the risk category and [[29-Cheat-Sheet-Series]] for the source guidance.

## Threat Model

A secure authentication design starts with the attacks it must resist.

- Credential stuffing uses username and password pairs from another breach. Attackers try many pairs because people reuse passwords.
- Brute force tries many passwords against one account. Without rate limiting, this is cheap.
- Username enumeration finds valid accounts through different responses or timings for valid and invalid usernames.
- Session fixation sets a known session identifier before login. If the application does not rotate it, the attacker rides the authenticated session.
- Session hijacking steals a session identifier through cross-site scripting, an insecure cookie, or a leaked log.
- Password storage failure exposes all credentials after a database leak. A fast hash allows an attacker to test billions of guesses.
- Recovery abuse exploits a reset flow that reveals account existence, uses predictable tokens, or never expires.

> [!important]+ Authentication and authorization are different
>
> Authentication answers "who are you?". Authorization answers "may you do this?". A perfectly authenticated user can still be unauthorized for a specific record. See [[40-API-Authorization-and-Rate-Limiting]].

## How the Correct Control Works

A corrected authentication flow has several cooperating controls.

1. Credentials are stored as salted, slow password hashes. Each credential has a unique salt.
2. Verification uses a constant-time comparison so that response time does not reveal how many characters matched.
3. Failed logins are rate limited by account and by source address.
4. Every failure returns the same generic message.
5. The session identifier rotates on successful authentication and on privilege change.
6. Cookies are marked `Secure`, `HttpOnly`, and `SameSite=Lax` or `Strict`.
7. Sessions have idle and absolute timeouts.
8. Logout invalidates the server-side session.
9. Multi-factor authentication is available, and required for privileged roles.
10. Security events are logged without passwords or tokens.

```mermaid
flowchart TD
  A["Login request"] --> B["Apply rate limit"]
  B --> C{"Limit exceeded?"}
  C -->|yes| D["Generic error and log event"]
  C -->|no| E["Look up account"]
  E --> F["Verify password hash in constant time"]
  F --> G{"Correct?"}
  G -->|no| D
  G -->|yes| H["Rotate session identifier"]
  H --> I["Set secure cookie attributes"]
  I --> J["Record authentication event"]
```

The diagram shows the login path. Notice that the same generic error is used for rate-limit rejection, unknown account, and wrong password. This prevents enumeration. The session rotation happens only after successful verification.

## Vulnerable Implementation

The following Flask application contains several deliberate flaws. Run it only in a local lab with synthetic data.

Purpose: demonstrate insecure authentication and session handling.
Prerequisites: Python 3.9 or later and a local working directory. Dependencies: Flask. Installation: create a virtual environment and run `pip install flask`.
Security considerations: never use this code outside a lab. It stores plain passwords and trusts client input.

```python
from flask import Flask, request, session

app = Flask(__name__)
app.secret_key = "replace-me-in-a-lab"   # hard-coded key is a flaw

USERS = {"learner": "summer2026"}        # plain text password is a flaw

@app.post("/login")
def login_vulnerable():
    username = request.form.get("username", "")
    password = request.form.get("password", "")
    expected = USERS.get(username)
    if expected is None:
        return "no such user", 404       # reveals account existence
    if password != expected:
        return "wrong password", 401     # reveals which part failed
    session["user"] = username           # no rotation after login
    return "logged in"

@app.get("/profile")
def profile_vulnerable():
    if "user" not in session:
        return "denied", 403
    return f"profile of {session['user']}"

@app.post("/logout")
def logout_vulnerable():
    session.clear()                      # only clears client cookie
    return "logged out"
```

Explanation of the flaws:

- The secret key is hard-coded. An attacker who reads the source can forge session cookies.
- Passwords are stored in plain text. A leak exposes them directly.
- Different error messages and status codes reveal whether a username exists.
- String comparison with `!=` is not constant time.
- The session identifier is not rotated after login, which allows session fixation.
- There is no rate limiting, no multi-factor option, no timeout, and no server-side logout invalidation.

Expected output format: HTTP responses with plain text bodies. Error handling is intentionally absent. Limitations: this is a teaching example, not a realistic application. Code status: NOT_TESTED.

## Corrected Implementation

The corrected version addresses the same flows. It uses the Python standard library for password hashing so that the example has no extra dependency beyond Flask. In production, prefer a maintained password hashing library that supports Argon2id.

Purpose: demonstrate secure authentication and session handling.
Prerequisites: Python 3.9 or later. Dependencies: Flask. Installation: `pip install flask` inside a virtual environment.

```python
import hmac
import os
import secrets
import time
from hashlib import pbkdf2_hmac

from flask import Flask, request, session

app = Flask(__name__)
app.secret_key = os.environ["LAB_SECRET_KEY"]

app.config.update(
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
    PERMANENT_SESSION_LIFETIME=1800,
)

ITERATIONS = 200_000
ATTEMPTS = {}

def hash_password(password: str, salt: bytes) -> bytes:
    return pbkdf2_hmac("sha256", password.encode("utf-8"), salt, ITERATIONS)

def verify_password(password: str, salt: bytes, expected: bytes) -> bool:
    candidate = hash_password(password, salt)
    return hmac.compare_digest(candidate, expected)

def rate_limited(key: str) -> bool:
    now = time.monotonic()
    window, limit = 60, 5
    hits = [stamp for stamp in ATTEMPTS.get(key, []) if now - stamp < window]
    hits.append(now)
    ATTEMPTS[key] = hits
    return len(hits) > limit

@app.post("/login")
def login_corrected():
    username = request.form.get("username", "")
    password = request.form.get("password", "")
    source = request.remote_addr or "unknown"
    key = f"{source}:{username}"
    if rate_limited(key):
        return "invalid credentials", 429

    record = USERS_DB.get(username)
    generic = "invalid credentials"
    if record is None:
        return generic, 401
    if not verify_password(password, record["salt"], record["hash"]):
        return generic, 401

    session.clear()
    session.permanent = True
    session["user"] = username
    session["auth_time"] = int(time.time())
    return "logged in"

@app.post("/logout")
def logout_corrected():
    session.clear()
    return "logged out"
```

Supporting synthetic credential store, created at startup:

```python
SALT = secrets.token_bytes(16)
USERS_DB = {
    "learner": {
        "salt": SALT,
        "hash": hash_password("synthetic-lab-password", SALT),
    }
}
```

Explanation of the corrections:

- The secret key comes from the environment variable `LAB_SECRET_KEY`. Set it locally before starting the app. Never commit a real key.
- `pbkdf2_hmac` with 200,000 iterations makes guessing expensive. Each user has a unique salt.
- `hmac.compare_digest` compares hashes in constant time.
- Both failure paths return the same message and status, which blocks enumeration.
- `rate_limited` keeps a small in-memory window. This is suitable for a single-process lab; use a shared store such as Redis in production.
- `session.clear()` before setting the authenticated values rotates the session identifier.
- Cookie attributes restrict transport and script access. `Secure` requires HTTPS, so run a local HTTPS setup or relax it only in a lab.
- `PERMANENT_SESSION_LIFETIME` sets an absolute lifetime. Idle timeout needs additional logic in real deployments.

Expected output format: `logged in` with a session cookie on success; `invalid credentials` with status 401 or 429 on failure. Error handling: a missing `LAB_SECRET_KEY` raises `KeyError`, which is deliberate so that the app cannot start with a default key. Limitations: the in-memory rate limiter does not survive restarts, there is no multi-factor authentication, and logout does not revoke other sessions. Code status: NOT_TESTED.

> [!warning]+ Use Argon2id in production
>
> PBKDF2 is acceptable for teaching because it is in the standard library. A real application should use a memory-hard password hashing function such as Argon2id through a maintained library, with parameters chosen from current guidance.

## Additional Controls

### Multi-Factor Authentication

A second factor protects against password reuse and theft. Time-based one-time passwords (TOTP) are common. The server stores a per-user secret, and the client generates a six-digit value that changes every thirty seconds. Verification allows a small clock skew. Recovery codes must be stored with the same care as passwords.

Enrolment must be protected: require the current password before showing a secret or recovery codes. Otherwise an attacker with a stolen session can enrol their own second factor.

### Account Recovery

Recovery is often weaker than login. A secure recovery flow uses single-use tokens with a short expiry, sends them through a verified channel, and never reveals whether an account exists. The response should always say that, if the account exists, instructions have been sent. Log recovery events and invalidate active sessions after a password change.

### Session Invalidation

Logout should invalidate the session record on the server. If the application uses a stateless signed token instead of server sessions, invalidation needs a token revocation list or very short lifetimes. This is a known trade-off of stateless authentication.

## Verification with a Python Script

The following script checks a local application for three authentication properties: generic error messages, session rotation, and rate limiting. It uses the `requests` library.

Purpose: perform basic authentication control checks against a local lab application.
Prerequisites: Python 3.9 or later, a running local application, and a virtual environment. Dependencies: `requests`. Installation: `pip install requests`.
Security considerations: point the script only at a local lab. Use synthetic credentials. Do not send real passwords.

```python
import os
import requests

BASE = "http://127.0.0.1:5000"
USERNAME = "learner"
PASSWORD = os.environ.get("LAB_PASSWORD", "synthetic-lab-password")

def check_generic_errors() -> None:
    bad_user = requests.post(
        f"{BASE}/login",
        data={"username": "does-not-exist", "password": "irrelevant"},
        allow_redirects=False,
        timeout=5,
    )
    bad_pass = requests.post(
        f"{BASE}/login",
        data={"username": USERNAME, "password": "wrong-value"},
        allow_redirects=False,
        timeout=5,
    )
    print(f"generic errors: {bad_user.text == bad_pass.text} "
          f"({bad_user.status_code} vs {bad_pass.status_code})")

def check_rotation() -> None:
    before = requests.get(f"{BASE}/profile", timeout=5)
    pre_login_cookie = before.cookies.get("session")
    after = requests.post(
        f"{BASE}/login",
        data={"username": USERNAME, "password": PASSWORD},
        allow_redirects=False,
        timeout=5,
    )
    post_login_cookie = after.cookies.get("session")
    print(f"session rotated: {bool(pre_login_cookie) and pre_login_cookie != post_login_cookie}")

def check_rate_limit() -> None:
    codes = []
    for _ in range(8):
        response = requests.post(
            f"{BASE}/login",
            data={"username": USERNAME, "password": "wrong-value"},
            allow_redirects=False,
            timeout=5,
        )
        codes.append(response.status_code)
    print(f"status codes: {codes}")

if __name__ == "__main__":
    check_generic_errors()
    check_rotation()
    check_rate_limit()
```

Explanation: `check_generic_errors` compares response bodies and status codes for an unknown user and a wrong password. They must match. `check_rotation` captures a cookie before login and after login; the values must differ. `check_rate_limit` sends several bad attempts and prints the status codes so that you can see whether a 429 appears.

Expected output format: three lines. The first reports whether error responses match. The second reports whether rotation occurred. The third lists status codes. This note does not print results because it was not executed. Error handling: connection errors raise exceptions from `requests`; add a retry wrapper if you run this in CI. Limitations: the script does not test multi-factor flows, password storage, or session expiry. Code status: NOT_TESTED.

Testing method: run the script against the vulnerable version and then the corrected version. The corrected version should show matching errors, session rotation, and a rate-limit status after several attempts.

## Mapping to Standards

| Control | ASVS area | WSTG area | Risk |
|---|---|---|---|
| Password storage | Cryptography and authentication | Cryptography tests | [[11-A07-2025-Authentication-Failures]] |
| Generic errors | Error handling | Authentication tests | Username enumeration |
| Session rotation | Session management | Session management tests | Session fixation |
| Rate limiting | Authentication and business logic | Authentication tests | Credential stuffing |
| Logout invalidation | Session management | Session management tests | Session reuse |

## Common Mistakes

1. Rotating the session on logout but not on login.
2. Using `==` for hash comparison instead of a constant-time function.
3. Returning different status codes for unknown user and wrong password.
4. Forgetting that `Secure` cookies require HTTPS.
5. Implementing rate limiting only by account, which allows one attacker to target many accounts.
6. Storing recovery tokens in plain text.
7. Logging the submitted password "for debugging".

## Framework Variations

The principle is the same in every stack, but the mechanism differs. Knowing the mechanism prevents you from applying a pattern from one framework to another incorrectly.

### Django

Django provides a built-in authentication system with password hashing, session rotation on login, and cookie settings. Use `django.contrib.auth` rather than writing your own login view. Configure `SESSION_COOKIE_SECURE`, `SESSION_COOKIE_HTTPONLY`, and `SESSION_COOKIE_SAMESITE` in settings. Use `AUTH_PASSWORD_VALIDATORS` to reject weak passwords and consider a breached-password check. Add rate limiting at the edge or with a package, because Django does not rate limit login by default.

### Express with Node.js

Express does not include authentication. A common choice is a maintained library such as Passport or an OpenID Connect client. Store session state in a server-side store such as Redis rather than in a signed cookie when you need reliable revocation. Call `req.session.regenerate` after login to rotate the identifier. Set `secure`, `httpOnly`, and `sameSite` on the session cookie, and trust the proxy only when you know which proxy sets the forwarded headers.

### FastAPI

FastAPI is often used with OAuth2 and JSON Web Tokens. A JSON Web Token is a signed credential that carries claims. It is convenient for service-to-service calls but hard to revoke. If you use tokens, keep their lifetime short, validate the signature and the issuer on every request, and maintain a revocation mechanism for logout. Do not store a password in a token. See [[40-API-Authorization-and-Rate-Limiting]].

> [!important]+ Do not mix token and session patterns blindly
>
> A browser session cookie and a bearer token have different properties. A cookie is sent automatically and can be protected with `SameSite`. A bearer token in local storage is readable by JavaScript. Choose the mechanism that fits the client and document the revocation strategy.

## Session Storage and Expiry in Detail

A session identifier is a random value that maps to server-side state. The random value must come from a cryptographically secure generator. Flask's default session cookie is signed but not encrypted, so do not place sensitive data in it. Server-side sessions keep state on the server and send only an identifier.

Two timeouts matter. An idle timeout ends a session after a period of inactivity. An absolute timeout ends a session after a fixed lifetime regardless of activity. Both are useful. Idle timeout limits the window after an unattended workstation. Absolute timeout limits the benefit of a stolen identifier.

Implement idle timeout by storing a last-seen timestamp and updating it on each authenticated request. Reject a request when the difference exceeds the limit. Implement absolute timeout by storing the authentication time and comparing it on each request. Invalidate the server-side record on logout, on password change, and when a suspicious event is detected.

Cookie attributes complete the picture. `HttpOnly` prevents JavaScript from reading the cookie, which limits the impact of cross-site scripting. `Secure` prevents transmission over plain HTTP. `SameSite` reduces cross-site request forgery risk. Use a path of `/` and avoid overly broad domains.

## Logging and Monitoring Authentication Events

Authentication logs are valuable for detection and investigation. Record successful login, failed login, account lockout or rate-limit events, password change, recovery request, recovery completion, and logout. Include a timestamp, a synthetic or redacted principal, a source address, and a correlation identifier.

Never log passwords, session identifiers, recovery tokens, or full cookies. A log that contains credentials becomes a secondary breach. Apply the same rule to error messages and analytics events.

Use the logs for detection. A useful signal is many failed logins across many accounts from one source, or one account targeted from many sources. Another signal is a successful login immediately after a burst of failures. These are candidates for credential stuffing. Route them to a monitoring process described in [[13-A09-2025-Security-Logging-and-Alerting-Failures]].

> [!note]+ Keep logs useful and lawful
>
> Log enough to investigate, but not more than you need. Define retention in policy and protect access to log stores. In a lab, use synthetic identities only.

## Worked Account Recovery Flow

A recovery flow is part of authentication. The following sequence is a safe pattern.

1. The user requests a reset and supplies an email address or username.
2. The application always returns the same generic message, whether or not the account exists.
3. If the account exists, the application creates a single-use token with a short expiry, stores a hash of the token, and sends it through a verified channel.
4. The user submits the token and a new password.
5. The application hashes the submitted token, finds the record, checks expiry, and rejects reuse.
6. The application updates the password hash, invalidates all sessions for that account, and logs the event.

Notice that the stored token is a hash. If the token store leaks, an attacker cannot use the raw values. This is the same principle as password storage, applied to a short-lived secret.

## Testing Against the Vulnerable Application

To see the difference directly, run both versions on loopback on different ports and repeat four checks.

1. Submit an unknown username and then a known username with a wrong password. In the vulnerable version, the messages differ. In the corrected version, they match.
2. Capture the session cookie before login and after login. In the vulnerable version, the value is unchanged. In the corrected version, it changes.
3. Send eight bad logins in quick succession. In the vulnerable version, all responses are the same. In the corrected version, a rate-limit status appears.
4. Log out and replay the old cookie against the profile endpoint. In a production-correct implementation, the server-side session is invalid. The teaching version only clears the browser cookie, which is a documented limitation.

Record the results in a short table with the check, the vulnerable observation, and the corrected observation. This makes the effect of each control concrete. Use the local lab applications in [[33-Juice-Shop-and-WebGoat]] if you want a fuller target with authentication challenges.

## Comparing Password Hashing Options

Different password hashing functions have different properties. Understanding them helps you choose correctly.

A fast general-purpose hash such as SHA-256 is not suitable for passwords. It is designed to be quick, which helps an attacker test guesses. A salted slow hash such as PBKDF2 raises the cost of each guess. A memory-hard function such as Argon2id also makes each guess expensive in memory, which reduces the advantage of specialized hardware.

| Function | Strength | Teaching use |
|---|---|---|
| Plain text | None | Never |
| Fast SHA-256 with salt | Weak | Not recommended |
| PBKDF2 with high iteration count | Acceptable | Standard-library examples |
| bcrypt | Good | Widely deployed |
| Argon2id | Strong | Preferred for new systems |

Parameters matter as much as the algorithm. An iteration count that was acceptable years ago may be too low today. Use the current guidance from a maintained library and record the parameters with the stored hash, because they will change over time.

> [!note]+ Migrate gradually
>
> When you change the hashing scheme, do not force a global password reset. Verify old hashes with the old parameters, and upgrade each stored hash the next time the user logs in. Record the scheme version alongside the hash.

## Common Failure Patterns

Several authentication failures recur across codebases. Recognising them speeds up review.

- A login handler that returns different messages for unknown users and wrong passwords.
- A session identifier that is created before login and kept afterwards.
- A logout route that clears a browser cookie but leaves a server-side record active.
- A password reset token that is stored in plain text and never expires.
- A rate limiter that counts only by source address, punishing shared users.
- A password policy that bans symbols but allows a short common word.

Each pattern has a direct counterpart in the corrected implementation shown earlier. When reviewing a new authentication feature, check these six first. They account for a large share of real findings.

## Summary

Secure authentication is a chain. Password storage, verification, error handling, rate limiting, and session lifecycle all have to be correct. Break one link and the whole control fails.

## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [Python hmac documentation](https://docs.python.org/3/library/hmac.html) — Python Software Foundation. Accessed 2026-11-27.
