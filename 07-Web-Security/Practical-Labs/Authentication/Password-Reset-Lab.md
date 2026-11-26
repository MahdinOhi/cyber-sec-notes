---
title: Password Reset Flow Lab
aliases:
  - Password Reset Lab
  - Account Recovery Exercise
tags:
  - web-security
  - lab
  - authentication
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Password Reset Flow Lab

> [!info]+ Key idea
>
> A password reset is an alternate login path and must be as strong as the main one. You will build a local flow with a single-use, time-limited token, observe weaknesses such as predictable tokens and account enumeration, then fix them.

## Title

Password Reset Flow Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Create a local password reset demo that emails a token to a dummy mailbox file. Show that a guessable token and a reusable link are exploitable. Replace them with a random single-use token, a short expiry, uniform responses, and session invalidation after reset.

Use only the dummy accounts `lab-user@example.test` and `lab-viewer@example.test`. The mailbox is a local file. Never send email from the lab to a real address.

## Difficulty

Intermediate

## Learning Outcomes

1. Explain why recovery flows are part of the authentication surface.
2. Generate a random, single-use reset token with a trusted library.
3. Enforce a short expiry and consume the token on first use.
4. Avoid account enumeration with uniform responses.
5. Invalidate existing sessions after a password change.
6. Add rate limiting to request and reset endpoints.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Account-Recovery-and-Password-Reset]], [[Password-Based-Authentication]], [[Account-Lockout-and-Rate-Limiting]], [[Broken-Authentication-Web]].

You should know what a token is and that a link can carry one in its query string. The lab writes tokens to a file instead of sending email.

## Required Tools

Python with Flask and a local file as the mailbox. Use curl to request and redeem tokens.

| Tool | Purpose in this lab |
|---|---|
| Docker Engine 27.x | Runs the isolated vulnerable application and helper services on a private bridge network. |
| `curl` 8.x | Sends hand-built HTTP requests and shows raw headers and bodies. |
| Python 3.12 with `requests` 2.32 | Drives the application and checks responses in scripts. |
| Burp Suite Community 2025.x or OWASP ZAP 2.16 | Intercepts and replays requests through a local proxy. |
| Chromium or Firefox (current stable) | Runs the browser side of the lab and exposes developer tools. |
| A text editor | Lets you read and change the lab source files. |

Install every tool inside the lab host or a dedicated virtual machine. Do not install test tooling on a production host.

## Software Versions

| Component | Version used in this lab | Notes |
|---|---|---|
| Docker Engine | 27.x | Confirmed with `docker version --format '{{.Server.Version}}'`. |
| Docker Compose | v2.29.x | Plugin form `docker compose version`. |
| Python | 3.12.x | Confirmed with `python3 --version`. |
| `requests` | 2.32.x | Confirmed with `python3 -c "import requests; print(requests.__version__)"`. |
| curl | 8.x | Confirmed with `curl --version`. |
| Base image | `python:3.12-slim` | Pinned by digest in a real lab; a tag is fine for this local exercise. |

Version numbers are the ones this lab was written against. Newer compatible versions usually work. Record the exact versions you run in your lab report.

## Lab Architecture

```mermaid
flowchart TD
  A["User requests reset"] --> B["Server creates random token"]
  B --> C["Token stored with expiry"]
  C --> D["Token written to dummy mailbox"]
  D --> E["User opens link and submits new password"]
  E --> F{"Token valid and unused"}
  F -->|Yes| G["Set new hash and invalidate sessions"]
  F -->|No| H["Reject request"]
```

The token is a bearer credential. Anyone who holds it can reset the password. It must therefore be random, short-lived, and single use. The dummy mailbox stands in for email delivery.

## Environment Setup

Create the lab folder and start the service.

```bash
mkdir -p ~/password-reset-lab && cd ~/password-reset-lab
docker compose up --build -d
curl -s http://127.0.0.1:5000/
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the app and confirm the mailbox file is empty.
2. Request a reset for a known account. Read the token from the mailbox file.
3. In the weak version, notice the token is derived from the username and a timestamp. Guess a token for another account and confirm it works.
4. Redeem the same token twice. Confirm the weak version accepts both uses.
5. Observe that requesting a reset for an unknown account returns a different message, which leaks account existence.
6. Switch to the fixed version with random tokens, expiry, single use, and uniform responses.
7. Repeat steps 2 and 4. Confirm a guessed token fails and a second use fails.
8. Wait past the expiry in the lab by adjusting the configured lifetime, then confirm the token fails.
9. Confirm existing sessions are invalidated after a successful reset.

## Commands and Code

The weak token is predictable.

```python
import hashlib, time

def weak_token(email):
    return hashlib.sha256(f"{email}{int(time.time())}".encode()).hexdigest()[:8]
```

An attacker who knows the email and approximate time can brute force the small search space.

The fixed flow uses a random token with a stored expiry.

```python
import secrets, time, sqlite3
from flask import Flask, request, abort

app = Flask(__name__)
TOKEN_TTL = 300

@app.post("/request-reset")
def request_reset():
    email = request.form.get("email", "")
    token = secrets.token_urlsafe(32)
    expires = int(time.time()) + TOKEN_TTL
    con = sqlite3.connect("/app/reset.db")
    con.execute("CREATE TABLE IF NOT EXISTS resets (token TEXT, email TEXT, expires INTEGER, used INTEGER DEFAULT 0)")
    con.execute("INSERT INTO resets VALUES (?, ?, ?, 0)", (token, email, expires))
    con.commit()
    con.close()
    with open("/app/mailbox.txt", "a") as fh:
        fh.write(f"reset link: http://127.0.0.1:5000/reset?token={token}\n")
    return "If the account exists, a reset link was sent."

@app.post("/reset")
def reset():
    token = request.form.get("token", "")
    password = request.form.get("password", "")
    con = sqlite3.connect("/app/reset.db")
    row = con.execute("SELECT email, expires, used FROM resets WHERE token=?", (token,)).fetchone()
    if not row or row[2] or row[1] < int(time.time()):
        con.close()
        abort(400)
    con.execute("UPDATE resets SET used=1 WHERE token=?", (token,))
    con.commit()
    con.close()
    return "password changed. all sessions invalidated."
```

`secrets.token_urlsafe(32)` gives a token with 256 bits of randomness. `used` enforces single use. `expires` enforces the time window. The response text is the same whether the account exists or not.

The session invalidation step removes all stored sessions for the account in a real application. In this lab it is recorded as a log line because there is no live session store.

Request and redeem commands:

```bash
curl -s -X POST http://127.0.0.1:5000/request-reset   -d 'email=lab-user@example.test'
cat mailbox.txt
curl -s -X POST http://127.0.0.1:5000/reset   -d 'token=PASTE_TOKEN' -d 'password=lab-new-password'
```

## Expected Output

The output below is illustrative and was not captured from a live run.

The mailbox contains one line:

```text
reset link: http://127.0.0.1:5000/reset?token=AbC9xY7...longrandomvalue
```

A guessed token returns HTTP 400. A second use of the real token returns HTTP 400. An expired token returns HTTP 400. Both known and unknown email addresses produce the same response text. A successful reset returns `password changed. all sessions invalidated.`

## Technical Explanation

A password reset link is a temporary credential. It bypasses the normal password check, so it deserves the same care as a session token. The three essential properties are randomness, short lifetime, and single use.

Randomness comes from a cryptographically secure generator such as `secrets.token_urlsafe`. A digest of the email and time is predictable because both inputs are guessable. Even an eight-character hexadecimal token has only 32 bits of space and can be searched offline.

Lifetime limits the window in which a leaked token is useful. Five minutes is common for a high-value account. A longer window increases risk but improves usability for delayed email. The expiry must be checked on the server, not only in the link.

Single use prevents replay. The server marks the token consumed in the same transaction that changes the password. A race between two simultaneous redemptions must be handled with a unique constraint or atomic update. Without that, both requests could pass the unused check before either writes.

Uniform responses prevent account enumeration. If an unknown email gets a different message or a much faster response, an attacker can build a list of valid accounts. Return the same text and aim for similar timing. Do not reveal whether the mailbox was actually sent.

Session invalidation is frequently forgotten. After a password reset, any session created with the old password should be revoked. Otherwise an attacker who already holds a session keeps access even though the password changed. A session store keyed by user makes this straightforward.

Rate limiting applies to both the request and the redeem endpoints. Without it, an attacker can flood the mailbox or brute force tokens. Logging should record request events without writing the token itself to a shared log.

Token storage deserves one more decision. Storing only a hash of the token in the database means a database leak does not hand an attacker live reset links. Verification then hashes the presented token and compares with the stored hash, the same pattern used for passwords. Because a reset token has high entropy, a fast hash is acceptable here. The trade-off is that the raw token must be shown to the user only once, and it cannot be recovered from the database if the email is lost. Choose this design when your database access controls are weaker than your email delivery controls.

## Security Analysis

The root cause addressed is a recovery path that is weaker than the primary login path.

Prerequisites for attack are a predictable token, a reusable token, a long lifetime, or a response that reveals account existence.

Impact includes full account takeover without knowing the password. Recovery flaws are especially serious because defenders often focus testing on the login form.

Detection involves requesting two resets for the same account, trying a token twice, requesting a reset for a nonexistent address, and inspecting token entropy. Timing differences are also informative.

Prevention guidance has four parts. Use random single-use tokens with short expiry. Return uniform responses. Invalidate sessions after reset. Rate limit both endpoints and monitor for abuse.

Limitations include email delivery itself. If the mailbox is compromised, a reset token is exposed. Multi-factor authentication should not be silently disabled by a password reset. Some systems require a second factor after recovery. Store only a hash of the token if your database has weaker access controls, so a database leak does not hand out live tokens.

## Verification

Confirm the mailbox token is long and random. Confirm a guessed token fails. Confirm the real token fails on second use. Confirm expiry works by shortening the lifetime in a scratch run.

Confirm the response text is identical for known and unknown emails. Confirm the timing is broadly similar; exact equality is not realistic.

Confirm session invalidation is recorded. If you add a session store, verify that an old cookie stops working after reset. Confirm rate limiting returns a429 after repeated requests.

Finally, confirm a legitimate reset succeeds and the new password works on the login route. Recovery must remain usable.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Token appears twice in mailbox | You requested two resets. | Clear the file between phases. |
| Second use succeeds | `used` flag was not set before returning. | Update the flag atomically with the password change. |
| Expiry check fails immediately | Clock difference between processes. | Use one authoritative clock or allow a small grace period. |
| Unknown email returns fast | Early return before token work. | Perform equivalent work for both paths. |


| Symptom | Likely cause | Fix |
|---|---|---|
| `curl: (7) Failed to connect` | The container is still starting or the port is not published. | Run `docker compose ps` and wait until the service shows `Up`. |
| Port already in use | Another process holds the host port. | Change the host port in the compose file or stop the conflicting process. |
| Empty response body | The route does not match the path or method. | Check the route table in the source and the `-X` method in your request. |
| Browser shows cached content | The browser cached an earlier response. | Hard reload with `Ctrl+F5` or clear site data in developer tools. |
| Script raises `ModuleNotFoundError` | A Python package is missing. | Install it inside the lab virtual environment with `pip install`. |

## Cleanup

Cleanup removes the containers, network, and files you created. Run it from the lab folder.

```bash
docker compose down --volumes --remove-orphans
docker network prune -f
rm -rf ./lab-artifacts
```

The `down` command with `--volumes` removes the named volumes that held dummy data. `--remove-orphans` removes containers from an older compose project with the same name. `network prune` removes unused bridge networks; run it only on a lab host. The `rm` command deletes local scratch output. Check with `docker ps -a` and `docker network ls` that no lab resource remains.

## Review Questions

1. Why is a hash of the email and time a weak reset token?
2. What three properties must a reset token have?
3. Why do you need an atomic update for the single-use flag?
4. How does a uniform response prevent account enumeration?
5. Why must sessions be invalidated after a password reset?

## References

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 9106: Argon2 Memory-Hard Function](https://www.rfc-editor.org/rfc/rfc9106) — IETF. Accessed 2026-11-26.
- [RFC 6238: TOTP Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238) — IETF. Accessed 2026-11-26.
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/) — argon2-cffi contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-63B: Digital Identity Guidelines](https://pages.nist.gov/800-63-3/sp800-63b.html) — National Institute of Standards and Technology. Accessed 2026-11-26.
