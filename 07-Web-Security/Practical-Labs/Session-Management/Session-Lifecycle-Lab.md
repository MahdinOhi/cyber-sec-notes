---
title: Session Lifecycle Lab
aliases:
  - Session Lifecycle Lab
  - Session State Exercise
tags:
  - web-security
  - lab
  - session
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Session Lifecycle Lab

> [!info]+ Key idea
>
> A session moves through creation, use, renewal, idle timeout, absolute timeout, and invalidation. You will build each state in a local app, observe weak handling, and implement rotation, expiry, and logout that truly destroys server-side state.

## Title

Session Lifecycle Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Model a complete session lifecycle with a local Flask app and an in-memory store. Show the weakness of a fixed identifier and a logout that only clears the client cookie. Then implement identifier rotation at login, an idle timeout, an absolute timeout, and server-side deletion on logout.

Use only the dummy user `lab-user`. All session records live in memory and disappear when the container stops. No real account data is used.

## Difficulty

Intermediate

## Learning Outcomes

1. Describe the six stages of a session lifecycle.
2. Generate a high-entropy session identifier with a trusted library.
3. Rotate the identifier at login to resist session fixation.
4. Implement idle and absolute timeouts with distinct purposes.
5. Delete server-side state on logout rather than only clearing the cookie.
6. Explain concurrent sessions and invalidation across devices.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Session-Lifecycle]], [[Session-Creation-and-Renewal]], [[Session-Expiration-and-Invalidation]], [[Session-Identifiers]], [[Cookie-Based-Sessions]].

You should know that HTTP is stateless and that a session identifier lets the server connect requests from the same user. The lab stores that mapping in a Python dictionary.

## Required Tools

Python with Flask. curl with a cookie jar file tracks session cookies across commands. Developer tools show the browser view.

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
stateDiagram-v2
  [*] --> Created: Login and rotate identifier
  Created --> Active: Authenticated requests
  Active --> Active: Renew idle timer
  Active --> Expired: Idle or absolute timeout
  Active --> Invalidated: Logout
  Expired --> [*]
  Invalidated --> [*]
```

```mermaid
flowchart LR
  A["Login creates session"] --> B["Active requests"]
  B --> C["Idle timeout"]
  B --> D["Absolute timeout"]
  B --> E["Logout deletion"]
```

The state diagram shows the lifecycle. Renewal updates the idle timer but never extends the absolute deadline. Both logout and timeout end at server-side deletion.

## Environment Setup

Create the lab folder and start the service.

```bash
mkdir -p ~/session-lifecycle-lab && cd ~/session-lifecycle-lab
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

1. Start the app and log in as `lab-user`. Record the session identifier from the response.
2. Use the cookie jar to access the protected route. Confirm the same identifier is reused for every request in the weak version.
3. Observe that logout in the weak version only clears the client cookie. Reuse the old cookie value with curl and confirm the session still works on the server.
4. Switch to the fixed version. Log in and confirm the identifier changes from any pre-login value.
5. Wait past the idle timeout in a scratch run and confirm access is denied.
6. Confirm that activity before the absolute timeout does not extend the absolute deadline.
7. Log out and reuse the old cookie. Confirm the server no longer recognises it.
8. Open a second session from another browser profile. Log out one and confirm the other behaviour matches your chosen policy.
9. Write notes explaining why server-side deletion is the decisive logout step.

## Commands and Code

The weak version keeps one identifier and logout only affects the browser.

```python
from flask import Flask, request, make_response
import secrets

app = Flask(__name__)
SESSIONS = {"fixed-session-id": {"user": "lab-user"}}

@app.get("/login")
def login():
    resp = make_response("logged in")
    resp.set_cookie("sid", "fixed-session-id")
    return resp

@app.get("/profile")
def profile():
    sid = request.cookies.get("sid")
    if sid not in SESSIONS:
        return "denied", 401
    return "hello lab-user"

@app.get("/logout")
def logout():
    resp = make_response("logged out")
    resp.delete_cookie("sid")
    return resp
```

The identifier never changes and the dictionary entry survives logout.

The fixed version rotates, times out, and deletes.

```python
import secrets, time

SESSIONS = {}
IDLE_SECONDS = 300
ABSOLUTE_SECONDS = 3600

@app.get("/login")
def login():
    sid = secrets.token_urlsafe(32)
    now = int(time.time())
    SESSIONS[sid] = {"user": "lab-user", "last": now, "born": now}
    resp = make_response("logged in")
    resp.set_cookie("sid", sid, httponly=True, samesite="Lax")
    return resp

@app.get("/profile")
def profile():
    sid = request.cookies.get("sid")
    entry = SESSIONS.get(sid)
    now = int(time.time())
    if not entry:
        return "denied", 401
    if now - entry["last"] > IDLE_SECONDS or now - entry["born"] > ABSOLUTE_SECONDS:
        del SESSIONS[sid]
        return "session expired", 401
    entry["last"] = now
    return "hello lab-user"

@app.get("/logout")
def logout():
    sid = request.cookies.get("sid")
    SESSIONS.pop(sid, None)
    resp = make_response("logged out")
    resp.delete_cookie("sid")
    return resp
```

`token_urlsafe(32)` gives 256 bits of entropy. `last` drives idle timeout. `born` drives absolute timeout.

Track cookies across requests with curl.

```bash
curl -s -c cookies.txt http://127.0.0.1:5000/login
curl -s -b cookies.txt http://127.0.0.1:5000/profile
curl -s -b cookies.txt http://127.0.0.1:5000/logout
```

## Expected Output

The output below is illustrative and was not captured from a live run.

Weak version: the cookie jar always contains `fixed-session-id`. After logout, reusing that value with curl still returns `hello lab-user`.

Fixed version: login returns a new random identifier. The protected route returns `hello lab-user` while valid. After the idle timeout or absolute timeout, it returns `session expired`. After logout, the old cookie returns `denied` even though the browser still holds the value.

## Technical Explanation

A session is a server-side record keyed by an identifier held by the client. HTTP itself carries no memory between requests, so the identifier links them. Because that identifier is a bearer credential, anyone who holds it is treated as the user. Its secrecy and lifetime determine session security.

The lifecycle starts at authentication. The server should create a new identifier at login and discard any identifier supplied before login. This is called rotation and it prevents session fixation, where an attacker sets a known identifier in the victim's browser before login.

During use, the server looks up the identifier and checks the session state. An idle timeout ends a session after a period of inactivity. It limits the window for an abandoned browser. An absolute timeout ends a session after a fixed lifetime no matter how active the user is. It limits the value of a stolen identifier and bounds the damage from a long-lived session. The two must be independent, because renewing activity should not extend the absolute deadline.

Renewal has a trade-off. Rotating the identifier on each request gives strong protection against theft but complicates caching and concurrent requests. Many applications rotate at login, privilege change, and a periodic interval instead.

Logout must delete server-side state. Clearing the cookie in the browser is not enough, because a copied cookie still works. A robust logout also invalidates the identifier in every store: application memory, a shared cache, and any token introspection service. For absolute revocation across devices, the user record needs a session version or a list of active sessions.

Concurrent sessions are a policy decision. Some applications allow them, some allow one per device type, and some allow one globally. Whatever the choice, the server must enforce it centrally. A client-side check cannot do so.

The lab uses a memory dictionary, which makes each state change visible in one line of code. A production store has different behaviour. A shared cache such as Redis adds network latency and a failure mode. If the store is unavailable, the application must fail closed and deny requests rather than accept any identifier. Decide that behaviour before deployment and test it.

Another practical detail is what happens to a session when a password changes. A password change that follows a suspected compromise should invalidate all sessions, not just the current one. A benign change from an authenticated user may keep the current session and revoke the rest. Both policies need a server-side list of active sessions keyed by user. Without that list, neither can be implemented reliably.

## Security Analysis

The root cause addressed is a session identifier that never changes and a logout that does not revoke server state.

Prerequisites for a secure lifecycle are high-entropy identifiers, a server-side store, and consistent expiry checks on every protected route.

Impact of weak handling includes session fixation, indefinite use of a stolen identifier, and ineffective logout.

Detection involves comparing identifiers before and after login, reusing a cookie after logout, and waiting past configured timeouts. Each is a concrete test in this lab.

Prevention guidance has four parts. Rotate at login and privilege change. Use idle and absolute timeouts. Delete server state on logout. Define and enforce a concurrent session policy.

Limitations include memory-only stores that lose sessions on restart, which may be acceptable in a lab but not in production. A stateless token cannot be revoked individually without a separate revocation list. Clock skew and time zones must be handled consistently.

Write down the chosen timeout values and the reason for each. A short idle timeout on a banking application is reasonable but frustrating on a collaborative tool. There is no universal number. What matters is that the value is deliberate, enforced on the server, and tested. Record whether the absolute timeout can be extended by activity; the answer should be no. Review these decisions when the product changes.

## Verification

Confirm the weak logout leaves the server record intact. Confirm the fixed logout removes it and that a replayed cookie is denied.

Confirm the identifier changes at login. Confirm the idle timeout triggers after inactivity and the absolute timeout triggers even with continuous activity. Use short values in a scratch run so you do not wait an hour.

Confirm the cookie has `HttpOnly` and `SameSite` in the fixed version. Confirm the protected route checks the store on every request.

Finally, confirm a legitimate session still works. Record any behaviour you did not test, such as a clustered store, in your notes.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Old cookie still works after logout | Server record not deleted. | Remove the entry from the session store. |
| Session expires too early | Idle timer updated only at login. | Refresh `last` on every authenticated request. |
| Absolute deadline keeps extending | Same timestamp used for both timers. | Keep separate `born` and `last` fields. |
| Cookie jar does not persist | Missing `-c` or `-b` flag. | Use `-c` at login and `-b` on later requests. |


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

1. Why should the identifier change at login?
2. What is the difference between an idle and an absolute timeout?
3. Why is clearing the browser cookie not sufficient for logout?
4. What does a concurrent session policy decide?
5. Why does a stateless token need a separate revocation mechanism?

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. Accessed 2026-11-26.
- [Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-26.
- [RFC 7518: JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-26.
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-26.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
