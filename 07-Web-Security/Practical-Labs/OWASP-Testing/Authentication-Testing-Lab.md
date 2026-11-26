---
title: Authentication Testing Lab
aliases:
  - A07 2025 Authentication Testing Laboratory
  - Login and Session Test Lab
tags:
  - web-security
  - owasp
  - authentication
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Authentication Testing Lab

> [!info]+ Key idea
>
> Authentication testing checks whether a service proves identity safely. Different error messages for unknown and known users, unlimited guesses, and sessions that never rotate all create risk. This lab tests a local login and session flow with dummy accounts, then applies the standard fixes.

Authentication failures are A07 in the OWASP Top 10 2025. The category was named Identification and Authentication Failures in 2021 and was renamed to Authentication Failures in the 2025 release. Read [[A07-2025-Authentication-Failures]], [[Account-Enumeration]], and [[Session-Fixation]] first.

## Title

Authentication Testing Lab: enumeration, brute force, and session rotation tests against a local login service.

## Objective

You will probe a local login route with two dummy accounts, observe information leaks and missing limits, then switch to a hardened version. You will verify that error messages become uniform, that repeated failures are throttled, and that sessions rotate after login.

## Difficulty

Intermediate. You need basic HTTP and an understanding of cookies. The lab explains each concept.

## Learning Outcomes

After this lab you can:

1. State the exact 2025 name of the authentication category.
2. Detect account enumeration from response differences.
3. Explain why unlimited password guesses are dangerous.
4. Apply a simple rate limit to a login route.
5. Explain session fixation and how rotation stops it.
6. Describe credential stuffing and password spraying.
7. Explain why password hashes use a slow key derivation function.
8. Map each flaw to A07:2025 and verify its fix.

## Prerequisites

- Python 3.11+ with FastAPI, uvicorn, and `httpx`.
- Basic knowledge of HTTP cookies.
- Reading of [[Password-Hashing]] and [[Session-Creation-and-Renewal]] is helpful.
- A local machine with port 9700 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local service |
| FastAPI | Implements login and session routes |
| `httpx` | Sends repeated login attempts |
| `curl` | Inspects cookies and status codes |
| argon2-cffi (optional) | Shows a trusted password hashing library |

A key derivation function, shortened to KDF, turns a password into a hash slowly on purpose. Argon2id is a modern KDF. Never implement password hashing yourself.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- httpx 0.27 or newer.
- argon2-cffi 23.1 or newer, if used.
- OWASP Top 10 2025 release.

## Lab Architecture

One service exposes a login route, a session route, and a logout route. Two dummy accounts exist. The vulnerable mode returns different errors for unknown users and wrong passwords, has no attempt limit, and keeps the same session identifier before and after login. The secure mode fixes all three.

```mermaid
flowchart TD
  A["Login attempt with username and password"] --> B{"User exists"}
  B -- no --> C["Generic failure response"]
  B -- yes --> D["Verify stored hash"]
  D -- wrong --> C
  D -- correct --> E["Rotate session identifier"]
  E --> F["Return success with new cookie"]
```

The diagram shows that the two failure paths produce the same response. That uniformity removes the account enumeration signal. Rotation creates a fresh session identifier after a successful login.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27" "httpx>=0.27" "argon2-cffi>=23.1"
```

No database file is needed. Accounts live in a small Python dictionary with dummy hashes.

Create the service.

```python
# auth_target.py - local authentication test service
import secrets, time
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()
MODE = "vulnerable"  # change to "secure"

# Dummy accounts only. Real systems must use a slow KDF such as Argon2id.
USERS = {
    "alice": {"password": "dummy-password-one", "role": "user"},
    "bob": {"password": "dummy-password-two", "role": "admin"},
}
SESSIONS = {}
ATTEMPTS = {}

@app.post("/login")
async def login(request: Request):
    body = await request.json()
    username = body.get("username", "")
    password = body.get("password", "")

    if MODE == "secure":
        key = request.client.host
        now = time.monotonic()
        hits = [t for t in ATTEMPTS.get(key, []) if now - t < 60]
        if len(hits) >= 5:
            return JSONResponse(status_code=429, content={"detail": "Try again later"})
        ATTEMPTS[key] = hits + [now]

    known = username in USERS
    correct = known and USERS[username]["password"] == password
    if not correct:
        if MODE == "vulnerable":
            detail = "Unknown user" if not known else "Wrong password"
        else:
            # FIX: one message for both cases
            detail = "Invalid credentials"
        return JSONResponse(status_code=401, content={"detail": detail})

    # FIX: rotate the identifier on success
    sid = secrets.token_urlsafe(24) if MODE == "secure" else "fixed-session-id"
    SESSIONS[sid] = username
    r = JSONResponse({"ok": True, "role": USERS[username]["role"]})
    r.set_cookie("session", sid, httponly=True, samesite="lax", secure=False)
    return r

@app.get("/session")
def session(request: Request):
    sid = request.cookies.get("session", "")
    return {"user": SESSIONS.get(sid, "anonymous")}

@app.post("/logout")
def logout(request: Request):
    sid = request.cookies.get("session", "")
    SESSIONS.pop(sid, None)
    return {"ok": True}
```

Start the service.

```bash
uvicorn auth_target:app --host 127.0.0.1 --port 9700
```

## Safety Requirements

> [!warning+] Dummy credentials only
>
> The passwords in this lab are dummy strings stored in plain text for teaching. Never store real passwords this way. Do not test these credentials on any real service.

- Use only the two dummy accounts provided.
- Keep the service on loopback.
- Do not attempt a large brute force; five to ten attempts are enough.
- Stop the service after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Send a login with an unknown username and record the message.
2. Send a login with a known username and wrong password. Record the message.
3. Compare the two responses and decide whether enumeration is possible.
4. Send more than five wrong attempts in one minute. Record whether the service throttles.
5. Log in successfully and record the session cookie value.
6. Switch `MODE` to `secure`, restart, and repeat steps 1 to 5.
7. Confirm that the session identifier changes on success.
8. Explain how a slow hash and MFA would further harden the service.

## Commands and Code

Probe enumeration.

```bash
curl -s -X POST http://127.0.0.1:9700/login \
  -H "Content-Type: application/json" \
  -d '{"username":"nobody","password":"x"}'

curl -s -X POST http://127.0.0.1:9700/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"x"}'
```

In vulnerable mode the two messages differ. In secure mode both return `Invalid credentials`.

Run repeated attempts.

```python
# auth_tests.py - small local attempt sequence
import httpx

url = "http://127.0.0.1:9700/login"
codes = []
for _ in range(7):
    r = httpx.post(url, json={"username": "alice", "password": "wrong"})
    codes.append((r.status_code, r.json().get("detail")))
print(codes)
```

Seven attempts are enough to see a limit of five. This is a controlled local test, not a real brute force.

Inspect the session rotation.

```bash
curl -s -c cookies.txt -X POST http://127.0.0.1:9700/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"dummy-password-one"}'
cat cookies.txt
```

The `-c` flag saves cookies to a file. In vulnerable mode the value is `fixed-session-id`. In secure mode it is a long random string.

Show a trusted password hashing approach.

```python
# password_hash_example.py - hashing with a trusted library
from argon2 import PasswordHasher

ph = PasswordHasher()
stored = ph.hash("dummy-password-one")
assert ph.verify(stored, "dummy-password-one")
print("Hash verification succeeded")
```

This example does not change the lab service. It shows the correct replacement for the plain-text comparison. Argon2id resists offline guessing because it is deliberately slow and memory-hard.

## Expected Output

The following output is illustrative.

In vulnerable mode the two probes return `Unknown user` and `Wrong password`. Seven attempts all return 401. The saved cookie contains `fixed-session-id`.

In secure mode both probes return `Invalid credentials`. The first five attempts return 401 and the next two return 429. The saved cookie contains a long random value that changes on each successful login.

## Technical Explanation

Account enumeration is the practice of determining which usernames exist by observing response differences. Differences can appear in the message, the status code, the response time, or a header. A robust service uses one response for all failures. It also keeps the response time similar, which is harder and often needs a dummy hash verification for unknown users.

Unlimited guesses make password attacks practical. A brute force attack tries many passwords for one account. Credential stuffing uses username and password pairs from a breach across many sites. Password spraying tries a few common passwords across many accounts. A rate limit per address and per account slows all three. Account lockout is another control but can be abused to deny service to legitimate users, so many teams prefer throttling with increasing delays.

Session fixation occurs when an attacker sets a session identifier before the victim logs in and the server keeps using it after login. The attacker then knows the identifier and can use the session. Rotation means generating a new identifier on every privilege change, especially login. The old identifier should be invalidated.

Password storage must use a slow KDF with a unique salt. Argon2id is a current recommendation. Bcrypt, scrypt, and PBKDF2 are acceptable when configured correctly. Plain text and fast general-purpose hashes such as SHA-256 are not acceptable for passwords.

Multi-factor authentication adds a second proof. Testing MFA is beyond this lab, but common flaws include accepting a code without checking the factor state and allowing reuse of a one-time code. Those are covered in the Authentication Security chapter.

The category name matters in a report. Use A07 Authentication Failures for the 2025 release. Do not write Identification and Authentication Failures unless you are explicitly discussing the 2021 list.

## Security Analysis

The threat actor wants to gain access to an account. The prerequisite for enumeration is only access to the login route. For brute force the attacker needs a wordlist and time. For session fixation the attacker needs a way to plant an identifier. The impact is account takeover, which can lead to further access control failures.

Detection uses response comparison and log review. Send a request for a known and unknown user and diff the responses. Watch authentication logs for repeated failures from one address or across many accounts. A spike in 429 responses is a useful signal.

Prevention combines uniform failures, throttling, session rotation, secure cookies, slow password hashing, and MFA. Add generic responses to other account flows such as password reset, where a different message can also reveal existence.

Limitations: the token map and in-memory sessions in this lab are simplified. Real systems use distributed session stores and careful cookie attributes. Rate limiting by address behind a proxy needs the trusted client address, not a spoofable header. Time-based side channels are not fully addressed here.

Multi-factor authentication testing adds more cases. A tester checks whether the second factor is required on every sensitive action, whether codes can be reused, and whether the factor state can be skipped by calling a later step directly. Each step should depend on the successful completion of the previous one. A service that sets a flag in a client-side value trusts the client and is easy to bypass.

Password reset flows need the same scrutiny as login. The reset token should be random, single-use, and short-lived. The response should not reveal whether an account exists. The token should not appear in a referrer header or a log. Testing these properties is covered in the Common Vulnerabilities chapter and in [[Password-Reset-Testing]].

Token-based authentication has its own checks. A JSON Web Token must be verified with the correct algorithm and key, and its claims must be checked. The expiry claim, the issuer, and the audience all matter. A token that is decoded but not verified is not authentication at all. See [[JWT-Verification]] for the full procedure.

Timing differences are a subtle enumeration channel. If a lookup for an unknown user returns much faster than a password verification for a known user, an attacker can measure the difference. A common mitigation is to run a dummy hash verification for unknown users so both paths take similar time. This adds work but removes the signal.

Cookie attributes complete the picture. `HttpOnly` blocks JavaScript access, `Secure` limits transport, `SameSite` limits cross-site sending, and a bounded lifetime limits exposure. Testing should confirm each attribute in the browser rather than trusting the source code.

Session expiry deserves its own test. A session that never expires gives a stolen identifier unlimited value. A short idle timeout limits the window. Record the creation time and the last activity time on the server, and invalidate a session after a fixed period even if it is active. Logout must remove the server-side record, not just clear the browser cookie.

In a report, distinguish authentication from authorization. A broken password check is A07 Authentication Failures in the 2025 release. A valid user reading another user's record is A01 Broken Access Control. The two often appear in the same application but need different fixes and different owners. Keep the evidence for each finding separate so a reader can trace the conclusion back to a specific response.

## Verification

Assert the secure behaviour.

```python
# verify_auth.py - checks uniform errors, throttling, and rotation
import httpx

url = "http://127.0.0.1:9700/login"
a = httpx.post(url, json={"username": "nobody", "password": "x"})
b = httpx.post(url, json={"username": "alice", "password": "x"})
assert a.json()["detail"] == b.json()["detail"] == "Invalid credentials"

codes = [httpx.post(url, json={"username": "bob", "password": "wrong"}).status_code
         for _ in range(7)]
assert 429 in codes

s1 = httpx.post(url, json={"username": "alice", "password": "dummy-password-one"})
s2 = httpx.post(url, json={"username": "alice", "password": "dummy-password-one"})
assert s1.cookies.get("session") != s2.cookies.get("session")
print("All authentication assertions passed")
```

Run this after restarting in secure mode with a fresh process so the attempt counter starts empty. The expected line is `All authentication assertions passed`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| 429 on first attempt | Counter not reset | Restart the service |
| Messages still differ | Mode not changed | Set `MODE = "secure"` and restart |
| Cookie value fixed | Rotation branch not active | Confirm secure mode |
| 422 on login | Body not JSON | Add `Content-Type: application/json` |
| Argon2 import error | Package missing | Install `argon2-cffi` |

## Cleanup

Stop uvicorn with Ctrl+C. Delete `cookies.txt`. Deactivate the virtual environment. Restore your VM snapshot if you used one.

## Review Questions

1. What is the exact 2025 category name for authentication failures?
2. How does account enumeration work?
3. What is the difference between brute force and credential stuffing?
4. Why rotate the session identifier after login?
5. Why use Argon2id instead of SHA-256 for passwords?
6. What does a 429 response tell the client?
7. Why must password reset responses also be uniform?

## References

- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. 2025 release. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B: Authentication and Authenticator Management](https://pages.nist.gov/800-63-3/sp800-63b.html) — NIST. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Authentication Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/04-Authentication_Testing/) — OWASP. Accessed 2026-11-26.
- [argon2-cffi Documentation](https://argon2-cffi.readthedocs.io/en/stable/) — argon2-cffi project. Accessed 2026-11-26.
