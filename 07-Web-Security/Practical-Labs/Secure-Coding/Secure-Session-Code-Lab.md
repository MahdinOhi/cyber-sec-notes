---
title: Secure Session Code Lab
aliases:
  - Secure Session Code Lab
tags:
  - web-security
  - lab
  - secure-coding
  - session-management
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure Session Code Lab

> [!info]+ Key idea
>
> A session is a server-side record of a logged-in user. This lab shows how weak session code lets an attacker fix a session identifier, and how regeneration, secure cookie flags, and expiry close the gap.

## Title

Secure Session Code Lab: Building a Hardened Local Session Flow. This lab builds a local Flask service with login and profile routes. The reader tests session fixation and cookie exposure. Then the reader hardens the code and proves the attacks fail.

## Objective

The reader will build two login flows. The first reuses a session identifier across login and sets a cookie without security flags. The second rotates the identifier at login, sets secure cookie attributes, and enforces idle expiry. The reader will demonstrate session fixation against the first flow and show that the fixed flow prevents it.

## Difficulty

Intermediate. The reader needs Python, HTTP, and cookie basics. No prior session exploit experience is required.

## Learning Outcomes

After this lab, the reader can:

1. Define a session and explain why servers use them.
2. Explain session fixation and how identifier rotation stops it.
3. Explain session hijacking and the role of the `HttpOnly` flag.
4. Set `Secure`, `HttpOnly`, `SameSite`, and expiry on a cookie.
5. Store session state on the server with an opaque random identifier.
6. Enforce idle timeout and logout invalidation.
7. Inspect cookies with `curl` and browser developer tools.
8. Map the flaw to A07 Authentication Failures in OWASP Top 10 2025.

## Prerequisites

The reader should know:

- HTTP cookies and the `Set-Cookie` header.
- Basic Python dictionaries.
- The difference between a client and a server.
- The meaning of HTTPS at a basic level.

Review [[Session-Fundamentals]], [[Session-Lifecycle]], [[Secure-Cookie-Attributes]], [[Session-Fixation]], and [[Session-Hijacking]] before this lab.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs the lab app | Isolated container, loopback only |
| Python 3.11+ | Runs app and tests | No external calls |
| Flask 3.0+ | Serves login and profile routes | Local service |
| `curl` 8+ | Inspects cookies | Targets `127.0.0.1` |
| A modern browser | Inspects cookie flags | Opens localhost only |

Use a lab virtual machine. Take a snapshot before starting.

## Software Versions

The lab was designed with:

- Docker Engine 24.0.7 or newer.
- Python 3.11.8.
- Flask 3.0.3.
- `curl` 8.6.0.
- Chromium 120 or newer for developer tools.

Cookie attribute names are stable. Browser handling of `SameSite` differs for HTTP versus HTTPS. This lab records what each browser reports.

## Lab Architecture

The lab has a session store in memory, a login route, and a profile route. The diagram shows the fixation flow and the fix.

```mermaid
flowchart LR
  A["Attacker sets a known sid value"] --> B["Victim browser sends that sid"]
  B --> C{"Login rotates sid"}
  C -->|"No"| D["Old sid remains valid after login"]
  C -->|"Yes"| E["Server issues new random sid"]
  D --> F["Attacker reuses old sid"]
  E --> G["Old sid no longer maps to a session"]
  F --> H["Data exposed"]
  G --> I["Request denied"]
```

In the unsafe path, the attacker chooses a session identifier before login. The server accepts it. After login the same identifier maps to the victim's session. In the safe path, login creates a new identifier. The old value has no power.

## Environment Setup

Perform these steps in a lab virtual machine.

1. Create a working directory.

```bash
mkdir -p ~/labs/session-code && cd ~/labs/session-code
```

The command creates and enters a dedicated folder.

2. Create a `Dockerfile`.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3
COPY app.py /app/app.py
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

The file selects Python, installs Flask, copies the app, and starts the service.

3. Build and start the container.

```bash
docker build -t sec-session-lab .
docker run -d --name session-lab -p 127.0.0.1:5000:5000 sec-session-lab
```

The port mapping binds to loopback only.

4. Confirm the service responds.

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:5000/health
```

Expected output is `200`.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> Use only the local session store created in this lab. Never test session tricks against a real account or public site.

- Use invented users such as `alice` and dummy profile text.
- Do not store real credentials in the lab.
- Keep the container on loopback.
- The `Secure` cookie flag needs HTTPS to be useful. This lab runs plain HTTP on loopback. The code sets the flag to show the correct configuration. Record that the browser may ignore it over HTTP.
- Take a VM snapshot before the first hostile request.
- Remove the container and image during cleanup.

## Step-by-Step Procedure

1. Start the container. Confirm `/health` returns 200.
2. Read the app. Find the unsafe route that accepts any client-supplied `sid`.
3. Set a guessed `sid` value before login. Confirm the server accepts it.
4. Log in with that `sid`. Confirm the same value still identifies the session.
5. Use the guessed value to read the profile. This demonstrates fixation.
6. Inspect the `Set-Cookie` header. Confirm the absence of `HttpOnly`, `SameSite`, and expiry.
7. Replace the unsafe routes with the hardened versions. Rebuild and restart.
8. Repeat the fixation attempt. Confirm login issues a new identifier and the old one is rejected.
9. Inspect the new `Set-Cookie` header. Confirm all flags appear.
10. Wait past the idle timeout and confirm the session expires. Complete Verification and Cleanup.

## Commands and Code

The vulnerable app comes first. Save it as `app.py`.

```python
import time
from flask import Flask, request, jsonify, make_response

app = Flask(__name__)
SESSIONS = {}
PROFILE = {"user": "alice", "note": "dummy profile text"}

@app.get("/health")
def health():
    return {"status": "ok"}

@app.post("/login")
def login():
    sid = request.args.get("sid") or request.cookies.get("sid") or "guest"
    SESSIONS[sid] = {"user": "alice", "last": time.time()}
    resp = make_response({"ok": True, "sid": sid})
    resp.set_cookie("sid", sid)
    return resp

@app.get("/profile")
def profile():
    sid = request.cookies.get("sid")
    if not sid or sid not in SESSIONS:
        return jsonify({"error": "no session"}), 401
    return jsonify(PROFILE)
```

The `/login` route takes a `sid` from the query string or a cookie. It accepts any value and stores a session under that key. An attacker can choose the value in advance. The `set_cookie` call sets no flags. The identifier is guessable and readable by JavaScript. These are the flaws.

The hardened replacement follows. Replace the two routes with these versions.

```python
import secrets

@app.post("/login")
def login():
    old = request.cookies.get("sid")
    if old in SESSIONS:
        del SESSIONS[old]
    sid = secrets.token_urlsafe(32)
    SESSIONS[sid] = {"user": "alice", "last": time.time()}
    resp = make_response({"ok": True})
    resp.set_cookie(
        "sid", sid,
        httponly=True,
        secure=True,
        samesite="Lax",
        max_age=900,
        path="/"
    )
    return resp

@app.get("/profile")
def profile():
    sid = request.cookies.get("sid")
    entry = SESSIONS.get(sid)
    if not entry:
        return jsonify({"error": "no session"}), 401
    if time.time() - entry["last"] > 900:
        del SESSIONS[sid]
        return jsonify({"error": "session expired"}), 401
    entry["last"] = time.time()
    return jsonify(PROFILE)

@app.post("/logout")
def logout():
    sid = request.cookies.get("sid")
    if sid in SESSIONS:
        del SESSIONS[sid]
    resp = make_response({"ok": True})
    resp.delete_cookie("sid", path="/")
    return resp
```

The new login route deletes any old session first. It then generates a fresh identifier with `secrets.token_urlsafe(32)`. That function uses a cryptographically secure source. Rotation at login stops fixation. The cookie flags matter. `httponly=True` blocks JavaScript from reading the cookie. That reduces theft through XSS. `secure=True` tells the browser to send the cookie only over HTTPS. `samesite="Lax"` limits cross-site sending. That reduces cross-site request forgery risk. `max_age=900` gives a fifteen-minute lifetime.

The profile route enforces idle expiry. It compares the current time with the last activity time. If more than 900 seconds passed, it deletes the session and returns 401. Each successful request refreshes the timestamp. The logout route deletes the server record and the browser cookie. Both sides forget the session.

The test commands follow. Build and start the container as shown in the Environment Setup section.

Demonstrate fixation on the unsafe app.

```bash
curl -s -c victim.cookie "http://127.0.0.1:5000/login?sid=ATTACKER_CHOSEN"
curl -s -b victim.cookie http://127.0.0.1:5000/profile
```

The second command returns the dummy profile. The attacker knew the identifier from the start. That is the fixation.

Inspect the unsafe cookie header.

```bash
curl -s -D - -o /dev/null "http://127.0.0.1:5000/login?sid=ATTACKER_CHOSEN"
```

The `Set-Cookie` header shows only a name and value. No flags appear.

After the fix, repeat the attempt.

```bash
curl -s -c victim2.cookie "http://127.0.0.1:5000/login?sid=ATTACKER_CHOSEN"
curl -s -D - -o /dev/null -b victim2.cookie http://127.0.0.1:5000/profile
```

The login response no longer echoes the chosen value. The cookie file contains a new random identifier. The old value is not a key in the session store.

Inspect the hardened cookie header.

```bash
curl -s -D - -o /dev/null -X POST http://127.0.0.1:5000/login
```

The header shows `HttpOnly`, `Secure`, `SameSite=Lax`, and `Max-Age=900`.

Test logout.

```bash
curl -s -X POST -b victim2.cookie http://127.0.0.1:5000/logout
curl -s -o /dev/null -w "%{http_code}\n" -b victim2.cookie http://127.0.0.1:5000/profile
```

Expected status is 401 after logout.

## Expected Output

The following output is illustrative. It was not captured from a live run.

Unsafe login response:

```json
{"ok": true, "sid": "ATTACKER_CHOSEN"}
```

Unsafe `Set-Cookie` header:

```http
Set-Cookie: sid=ATTACKER_CHOSEN; Path=/
```

Hardened `Set-Cookie` header:

```http
Set-Cookie: sid=RANDOM_43_CHAR_VALUE; HttpOnly; Secure; SameSite=Lax; Max-Age=900; Path=/
```

Profile after logout:

```text
401
```

The random value is shown as a placeholder. Real output contains a different URL-safe string each run.

## Technical Explanation

A session is a server-side record that remembers a user across requests. HTTP is stateless. Each request stands alone. The server needs a way to link requests from one user. It issues a session identifier and stores a record under that identifier. The browser sends the identifier back on later requests. The identifier is a bearer value. Anyone who holds it can act as the user.

Session fixation works when the server accepts an identifier chosen before login. The attacker sets a known value in the victim's browser. That might happen through a crafted link or a cross-site request. The victim logs in. If the server keeps the same identifier, the attacker now knows the value that maps to the logged-in session. The attacker sends that value and gains access. Rotation at login defeats this. The server creates a new identifier after authentication. The old value no longer maps to anything.

Session hijacking is broader. It means an attacker obtains a valid identifier by any means. Common routes include cross-site scripting, network sniffing on an unsecured connection, and predictable identifiers. The `HttpOnly` flag blocks JavaScript from reading the cookie. That reduces the XSS route. The `Secure` flag stops the browser from sending the cookie over plain HTTP. That reduces sniffing. A long random identifier stops guessing. Transport security with HTTPS is mandatory in real deployments. See [[Secure-Cookie-Attributes]] for the full set.

The `SameSite` flag limits when the browser sends a cookie on cross-site requests. `Lax` sends cookies on top-level navigations but not on most cross-site subrequests. `Strict` is stronger and can break legitimate links. `None` allows all cross-site sending and requires `Secure`. This lab uses `Lax` as a balanced default. This flag is a cross-site request forgery control, not a session secrecy control.

Idle expiry limits the window of a stolen identifier. After a period of inactivity the server invalidates the record. An absolute lifetime also matters. A user who stays active for hours still needs a new session at some point. Production systems often combine idle and absolute expiry. This lab implements idle expiry only.

Logout must invalidate the record on the server. Deleting only the browser cookie is not enough. A copy of the identifier would still work. Server-side deletion closes that path. This is the mirror of rotation at login.

Storing sessions in memory is fine for a lab. It fails in production for two reasons. A restart loses all sessions. Multiple server instances do not share the store. Production systems use a shared store such as Redis or a signed cookie scheme. See `04-Cryptography/` for the cryptographic background and the Authentication Security chapter for session storage depth.

In OWASP Top 10 2025, session flaws fall under A07 Authentication Failures. The 2021 release called that category Identification and Authentication Failures. The 2025 release shortened the name. The category number stayed seven.

Absolute lifetime is a second clock. Idle expiry resets on activity. A user who stays active forever keeps the session forever. A stolen identifier used continuously would also stay valid. An absolute lifetime caps this. After a fixed period from login, the session ends even if the user is active. Production systems often combine both clocks. This lab implements idle expiry only. Record that gap as a design decision.

Session storage deserves a note. This lab keeps sessions in a Python dictionary. That works for one process. It fails when the service runs in several containers because each process has its own dictionary. A shared store such as Redis solves this. A signed cookie is another option, but it moves state to the client and needs careful key management. See the Authentication Security chapter for both patterns. `04-Cryptography/` explains the signing primitives.

Cookies also interact with cross-site request forgery. The `SameSite` flag reduces risk but does not remove it. A state-changing route still needs a CSRF token or an Origin check. The labs in the CSRF chapter cover that control. Security controls rarely replace one another completely. They narrow different paths to the same asset.

## Security Analysis

The threat model has an attacker who can influence a victim's browser before login and can later send requests with a known identifier. The asset is the victim's authenticated session.

The attack surface is the login route, the cookie attributes, and the session store. Each has a check in the hardened version.

The root cause of the found issue is accepting a client-chosen identifier without rotation. The prerequisite is a login flow that reuses a value supplied before authentication. The mechanism is identifier fixation. The impact in this lab is reading one dummy profile. In a real system the impact could be full account takeover.

Detection starts by inspecting `Set-Cookie` headers. If login echoes a client-supplied value, the flow is suspicious. Send a chosen identifier before login and check whether it remains valid afterward. If it does, fixation exists. Check for `HttpOnly`, `Secure`, and `SameSite` flags. Their absence is a finding.

Prevention uses layered controls. Rotate at login. Generate identifiers from a secure random source. Set all cookie flags. Enforce idle and absolute expiry. Invalidate on logout. Store state on the server or sign it correctly. Use HTTPS everywhere.

Mitigation after discovery follows a clear order. Add rotation at login. Add the flags. Add expiry and logout deletion. Invalidate all existing sessions if a breach is suspected. Add regression tests. Deploy. Re-run the fixation attempt.

Limitations matter. This lab runs plain HTTP on loopback, so the `Secure` flag means the browser will not send the cookie here after a reload over HTTP. That can break the lab flow in a browser. `curl` still sends stored cookies manually. Record this behavior. In a real deployment HTTPS is required. The in-memory store is also a simplification.

Residual risk remains. XSS can still read data in the page even with `HttpOnly`. `HttpOnly` only protects the cookie. Cross-site request forgery needs separate token defenses. Session fixation is one of several session attacks.

## Verification

Perform these checks before finishing.

1. With the hardened app, send a chosen `sid` before login. Confirm the login response does not echo it.
2. Read the cookie file after login. Confirm the identifier is long and random.
3. Inspect the header. Confirm `HttpOnly`, `Secure`, `SameSite=Lax`, and `Max-Age=900`.
4. Request the profile. Confirm status 200 with the dummy profile.
5. Log out. Confirm a later profile request returns 401.
6. Wait past the idle timeout or shorten it temporarily in a local copy. Confirm 401 with `session expired`. Restore the file.
7. Confirm the old chosen value never returns a profile.
8. In a browser, check that JavaScript cannot read the cookie with `document.cookie`. Confirm the cookie is hidden by `HttpOnly`.

Record each result in your notebook.

> [!note]+ Evidence quality
>
> Output shown above is illustrative and was not captured from a live run. Record your own observed headers and label them as captured.

## Troubleshooting

Problem: The browser stops sending the cookie after the `Secure` flag is set.
Solution: That is expected over plain HTTP. Use `curl` for header checks. If you need a browser flow, terminate TLS locally with a self-signed certificate or accept that the cookie will not be sent over HTTP.

Problem: Route returns a 405 error on login.
Solution: Confirm the request uses POST. The login route accepts POST only. A GET request to `/login` returns 405 by design.

Problem: The session expires too quickly during testing.
Solution: Increase `max_age` and the idle threshold temporarily in a local copy. Restore the production values before finishing.

Problem: The cookie file still contains the old value after login.
Solution: Use a new cookie jar file with `-c`. The `-c` flag overwrites the jar with the new `Set-Cookie` value.

## Cleanup

Run these commands when the lab is complete.

```bash
docker stop session-lab
docker rm session-lab
docker rmi sec-session-lab
rm -f victim.cookie victim2.cookie
rm -rf ~/labs/session-code
```

These commands stop and remove the container and image, delete cookie jars, and remove the working directory. Revert the virtual machine snapshot if you used one. Confirm no lab container remains.

## Review Questions

1. Why does a server need sessions when HTTP is stateless?
2. Explain session fixation in three sentences.
3. How does rotation at login stop fixation?
4. What does `HttpOnly` protect against? What does it not protect against?
5. Why does `Secure` need HTTPS to be useful?
6. What does `SameSite=Lax` change about cross-site requests?
7. Why must logout delete the server record and not only the browser cookie?
8. Which OWASP Top 10 2025 category covers these flaws, and what was its 2021 name?

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Top 10 2025: A07 Authentication Failures](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
- [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
- [RFC 6265bis: Cookies](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF. Accessed 2026-11-26.
- [Flask Documentation: Response.set_cookie](https://flask.palletsprojects.com/en/stable/api/#flask.Response.set_cookie) — Pallets Projects. Accessed 2026-11-26.
- [Python secrets Documentation](https://docs.python.org/3/library/secrets.html) — Python Software Foundation. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Session fixation](https://portswigger.net/web-security/sessions/fixation) — PortSwigger. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
