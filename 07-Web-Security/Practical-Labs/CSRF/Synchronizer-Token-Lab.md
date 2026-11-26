---
title: Synchronizer Token Lab
aliases:
  - Synchronizer Token Lab
  - CSRF Token Lab
tags:
  - web-security
  - lab
  - csrf
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Synchronizer Token Lab

> [!info]+ Key idea
>
> A synchronizer token is a random secret bound to a user session and required on every state-changing request. You will see a forged request succeed without a token, add strict server-side token validation, and test rejection of missing, stale, and cross-user tokens.

## Title

Synchronizer Token Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Implement a per-session synchronizer token in a local Flask application. Show that a request without the token is rejected. Test three failure cases: no token, a token from a different session, and a reused token after rotation. Confirm legitimate requests with the current token still succeed.

Use the dummy sessions `lab-user` and `lab-viewer`. Store tokens in memory only. Do not write secrets to disk or share them between users.

## Difficulty

Intermediate

## Learning Outcomes

1. Generate a cryptographically random token with a standard library.
2. Bind a token to a session and store it server-side.
3. Require the token on a POST route and reject missing values.
4. Explain why a cross-user token must fail.
5. Rotate a token after a sensitive action and observe stale token rejection.
6. Compare synchronizer tokens with double-submit cookies.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Synchronizer-Tokens]], [[Double-Submit-Cookies]], [[CSRF-Fundamentals]], [[CSRF-Framework-Protection]].

You should know what a session identifier is and that a server can keep a small dictionary of state in memory. The lab uses a dictionary instead of a database so the focus stays on the token.

## Required Tools

Use curl and a browser. Keep a second browser profile so you can hold two sessions at once and test a cross-user token.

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
  A["Login creates session"] --> B["Server generates random token"]
  B --> C["Server stores token for session"]
  C --> D["Form carries token field"]
  D --> E["POST arrives with cookie and token"]
  E --> F{"Token matches session token"}
  F -->|Yes| G["Accept action"]
  F -->|No| H["Reject with 403"]
```

The token travels in the request body while the session identifier travels in the cookie. The server compares the two. A forged cross-site form can send the cookie but cannot read the token from the bank page, so the comparison fails.

## Environment Setup

Create the lab folder and start the service.

```bash
mkdir -p ~/csrf-token-lab && cd ~/csrf-token-lab
docker compose up --build -d
curl -s 'http://127.0.0.1:5000/login?user=lab-user'
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the app and log in as `lab-user`. Record the token printed at login.
2. Submit a POST without a token. Confirm HTTP 403.
3. Submit a POST with the correct token. Confirm success.
4. Log in as `lab-viewer` in a second profile and record that token.
5. Submit a POST as `lab-user` with the `lab-viewer` token. Confirm HTTP 403.
6. Trigger the token rotation route as `lab-user`. Confirm a new token is issued.
7. Replay the old token. Confirm HTTP 403.
8. Use the new token. Confirm success.
9. Inspect the form HTML and confirm the token is a hidden field with a random value.

## Commands and Code

The vulnerable version accepts any POST with a valid cookie.

```python
@app.post("/update")
def update():
    return "updated"
```

The fixed version creates and checks a token.

```python
import secrets
from flask import Flask, request, abort, make_response

app = Flask(__name__)
SESSIONS = {}

@app.get("/login")
def login():
    user = request.args.get("user", "lab-user")
    sid = secrets.token_urlsafe(16)
    token = secrets.token_urlsafe(24)
    SESSIONS[sid] = {"user": user, "token": token}
    resp = make_response(f"session={sid} token={token}")
    resp.set_cookie("session", sid, samesite="Lax", httponly=True)
    return resp

@app.get("/form")
def form():
    sid = request.cookies.get("session")
    entry = SESSIONS.get(sid)
    if not entry:
        abort(401)
    return f'<form method="post" action="/update">'            f'<input type="hidden" name="csrf_token" value="{entry["token"]}">'            f'<button>Update</button></form>'

@app.post("/update")
def update():
    sid = request.cookies.get("session")
    entry = SESSIONS.get(sid)
    supplied = request.form.get("csrf_token", "")
    if not entry or not secrets.compare_digest(entry["token"], supplied):
        abort(403)
    return "updated"

@app.post("/rotate")
def rotate():
    sid = request.cookies.get("session")
    entry = SESSIONS.get(sid)
    if not entry:
        abort(401)
    entry["token"] = secrets.token_urlsafe(24)
    return f"new token={entry['token']}"
```

`secrets.compare_digest` compares strings in constant time. That reduces timing leaks. The token is bound to a session because it is stored inside that session's dictionary entry.

Test commands use curl.

```bash
SID_TOKEN=$(curl -s 'http://127.0.0.1:5000/login?user=lab-user')
echo "$SID_TOKEN"
curl -s -o /dev/null -w '%{http_code}
' -X POST   -b 'session=PASTE_SID' -d 'csrf_token=PASTE_TOKEN'   http://127.0.0.1:5000/update
```

`-w '%{http_code}'` prints only the status code. Replace the placeholders with values from the login response. The Dockerfile is a `text` block using `python:3.12-slim` with Flask.

```text
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir flask==3.0.3
COPY app.py .
CMD ["python", "app.py"]
```

## Expected Output

The output below is illustrative and was not captured from a live run.

Login response:

```text
session=AbC123 token=XyZ789longrandomvalue
```

POST without token returns `403`. POST with the matching token returns `200` and body `updated`. A cross-user token returns `403`. After rotation, the old token returns `403` and the new token returns `200`.

The form page shows:

```html
<form method="post" action="/update">
  <input type="hidden" name="csrf_token" value="XyZ789longrandomvalue">
  <button>Update</button>
</form>
```

## Technical Explanation

The synchronizer token pattern stores a random value on the server, associated with the user session. Every form or client request that changes state must include that value. The server rejects the request if the supplied value does not match the stored value for the session identified by the cookie.

The security relies on two properties. The token is unpredictable, so a cross-site attacker cannot guess it. The token is not readable cross-origin, so the attacker cannot copy it from a form on the bank page. The Same-Origin Policy blocks script on an attacker origin from reading the bank's HTML. A form can still be submitted cross-origin, but its author cannot see the token field to fill it.

Token scope matters. A per-session token is standard and simple. A per-request token is stronger because it also limits replay, but it complicates back-button navigation and multiple tabs. This lab rotates the token after a sensitive action to demonstrate replay rejection without building a full per-request system.

Constant-time comparison prevents an attacker from learning the token one character at a time through response timing. `secrets.compare_digest` is the standard library tool for this. A plain `==` comparison is usually fine for CSRF tokens in practice, but constant-time comparison is a good habit for secrets.

Double-submit cookies are an alternative. The server sets a random cookie and the client copies its value into a form field or header. The server compares the two. This avoids server-side token storage. It is weaker if an attacker can set cookies for the domain, for example through a subdomain, so a signed or hashed variant is preferred. The synchronizer pattern is safer for a lab because the comparison happens against server state.

Framework support is usually available. Django, Flask-WTF, Express middleware, and Spring Security all implement CSRF tokens. Use the built-in feature in production rather than a hand-written version.

## Security Analysis

The root cause addressed is the absence of proof of intent on state-changing requests.

Prerequisites for the fix are that every state-changing endpoint checks the token and that no GET endpoint changes state. A single unprotected endpoint reopens the vulnerability even if the rest are protected.

Impact of a correct implementation is strong. A cross-site form cannot include the token and is rejected. The victim's legitimate requests continue to work.

Detection of a gap involves enumerating every POST, PUT, PATCH, and DELETE route and confirming the token check. Also check routes that accept form data on unusual paths. A scanner can flag missing tokens, but manual review is more reliable.

Prevention guidance has four parts. Use a cryptographically random token from a trusted library. Bind it to the session. Reject missing or mismatched tokens with a generic error. Combine with `SameSite` cookies and `Origin` checks for defence in depth.

Limitations include multi-tab applications where rotation can invalidate a token in another tab. Tokens embedded in a page can leak through referrer headers if the form method is GET, so keep tokens in POST bodies. A token in a URL can be logged by proxies and servers. Do not place CSRF tokens in query strings. An application that relies only on a token in a cookie that the attacker can also read gains no protection.

## Verification

Verify four cases with curl and the browser. No token must return 403. A matching token must succeed. A token from another session must return 403. A stale token after rotation must return 403.

Check that the comparison uses `compare_digest`. Check that the token is not a predictable counter. Confirm the token is random by logging in twice and comparing values.

Inspect the `Set-Cookie` header and confirm `HttpOnly` and `SameSite=Lax` are present. Those are separate controls but should be in place on a session cookie.

Finally, confirm the legitimate browser form works end to end. The hidden field must carry the current token and the update must succeed. A fix that rejects everything is not a correct fix.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Every POST returns 403 | Token in request body does not match stored value. | Read the token from `/form` and send exactly that value. |
| Cross-user token succeeds | Token is global rather than stored per session. | Store the token inside each session entry. |
| Token visible in logs | You placed it in a query string. | Keep it in a hidden form field and POST body. |
| Rotation breaks a second tab | Token is shared across tabs and rotated globally. | Use per-request tokens or document the single-tab limit. |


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

1. Why must the token be bound to a session instead of shared globally?
2. What does `secrets.compare_digest` add over a plain equality check?
3. Why can the attacker submit a forged form but not fill in the token?
4. What is the trade-off between a per-session token and a per-request token?
5. How does a double-submit cookie differ from a synchronizer token?

## References

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-Site Request Forgery](https://owasp.org/www-community/attacks/csrf) — OWASP. Accessed 2026-11-26.
- [SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cross-site request forgery](https://portswigger.net/web-security/csrf) — PortSwigger. Accessed 2026-11-26.
- [CSRF protection](https://flask-wtf.readthedocs.io/en/stable/csrf.html) — Flask-WTF documentation. Accessed 2026-11-26.
- [Sec-Fetch-Site header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Site) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cookies: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF HTTP Working Group. Accessed 2026-11-26.
- [Django CSRF protection](https://docs.djangoproject.com/en/5.1/ref/csrf/) — Django Software Foundation. Accessed 2026-11-26.
