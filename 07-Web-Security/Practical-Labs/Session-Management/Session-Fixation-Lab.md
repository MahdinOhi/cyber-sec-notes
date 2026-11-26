---
title: Session Fixation Lab
aliases:
  - Session Fixation Lab
  - Session ID Rotation Exercise
tags:
  - web-security
  - lab
  - session
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Session Fixation Lab

> [!info]+ Key idea
>
> Session fixation lets an attacker choose the session identifier before the victim logs in. You will fix a known identifier in a victim browser, log in, and take over the same session, then stop it by rotating the identifier at authentication.

## Title

Session Fixation Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local app that accepts an attacker-supplied session identifier and uses it after login. Demonstrate fixation by logging in with a pre-set identifier and reusing it. Then rotate the identifier on login, reject uninitialised identifiers, and verify the old value has no authority.

Use the dummy identifier `attacker-known-id` and the dummy user `lab-user`. The cookie stays on localhost. Do not test this pattern outside the lab.

## Difficulty

Intermediate

## Learning Outcomes

1. Define session fixation and state the attacker's goal.
2. Show that accepting a client-supplied identifier creates the flaw.
3. Rotate the identifier at login and privilege change.
4. Reject any identifier that is not present in the server store.
5. Explain why an HttpOnly cookie alone does not fix fixation.
6. Verify that the pre-login identifier has no post-login authority.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Session-Fixation]], [[Session-Creation-and-Renewal]], [[Session-Identifiers]], [[Secure-Cookie-Attributes]].

You should know that a session identifier is sent in a cookie and used as a key into a server-side record.

## Required Tools

curl with a cookie jar. Two browser profiles help you play attacker and victim separately.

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
sequenceDiagram
  participant A as Attacker
  participant V as Victim browser
  participant S as Lab server
  A->>V: Cause browser to hold known id
  V->>S: Login with known id
  S->>V: Keep same id
  A->>S: Request with known id
  S-->>A: Victim data
```

```mermaid
flowchart TD
  A["Attacker chooses known identifier"] --> B["Victim logs in with it"]
  B --> C["Server keeps identifier"]
  C --> D["Attacker reuses identifier"]
  R["Server rotates at login"] --> S["Old identifier rejected"]
```

The attacker does not steal the identifier after login. The attacker chooses it before login and knows it throughout. Rotation at login breaks the chain.

## Environment Setup

Create the lab folder and start the service.

```bash
mkdir -p ~/session-fixation-lab && cd ~/session-fixation-lab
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

1. Start the app. Set the cookie manually to the known identifier using curl or developer tools.
2. Log in as `lab-user` with that identifier present. Confirm the server keeps the same value.
3. From a second client, send the known identifier and access the protected page. Confirm success. This is the fixation.
4. Switch to the fixed version. Set the same pre-login identifier and log in.
5. Confirm the response sets a new random identifier. Confirm the old value returns 401.
6. Send a request with an identifier that is not in the store. Confirm it is rejected rather than creating a new session.
7. Confirm a privilege change also rotates the identifier if you add an admin route.
8. Confirm a legitimate login without a pre-set identifier still works.

## Commands and Code

The vulnerable login reuses whatever identifier the browser sends.

```python
from flask import Flask, request, make_response

app = Flask(__name__)
SESSIONS = {}

@app.get("/login")
def login():
    sid = request.cookies.get("sid") or "attacker-known-id"
    SESSIONS[sid] = {"user": "lab-user"}
    resp = make_response("logged in")
    resp.set_cookie("sid", sid)
    return resp

@app.get("/profile")
def profile():
    sid = request.cookies.get("sid")
    return "hello lab-user" if sid in SESSIONS else ("denied", 401)
```

The attacker knows the identifier before and after login.

The fixed login always creates a fresh identifier.

```python
import secrets
from flask import abort

@app.get("/login")
def login():
    old = request.cookies.get("sid")
    if old in SESSIONS:
        del SESSIONS[old]
    sid = secrets.token_urlsafe(32)
    SESSIONS[sid] = {"user": "lab-user"}
    resp = make_response("logged in")
    resp.set_cookie("sid", sid, httponly=True, samesite="Lax")
    return resp

@app.get("/profile")
def profile():
    sid = request.cookies.get("sid")
    if sid not in SESSIONS:
        abort(401)
    return "hello lab-user"
```

A request with an unknown identifier is rejected because the store is checked rather than a new session created.

Demonstrate the attack.

```bash
curl -s -H 'Cookie: sid=attacker-known-id' http://127.0.0.1:5000/login
curl -s -H 'Cookie: sid=attacker-known-id' http://127.0.0.1:5000/profile
```

## Expected Output

The output below is illustrative and was not captured from a live run.

Before the fix, both commands succeed and the second returns `hello lab-user` with the attacker-known identifier.

After the fix, login sets a new random identifier. A request with `attacker-known-id` returns HTTP 401. A request with the new identifier returns `hello lab-user`.

## Technical Explanation

Session fixation is an attack where the attacker sets the victim's session identifier before login. The attacker does not need to steal it later because they already know it. After the victim authenticates, the server attaches the user's identity to that identifier. The attacker then sends the same identifier and is treated as the victim.

The flaw exists when the server accepts a session identifier from the client and continues to use it after a privilege change. A related flaw is a server that creates a session record for any identifier it receives. Both are fixed by issuing a new identifier at authentication and by never trusting an unrecognised identifier.

Rotation means creating a fresh identifier and moving the authenticated state to it. The old identifier must be deleted. It is not enough to add a new one while leaving the old record valid.

Some applications embed the identifier in a URL. That is risky because URLs are logged, shared, and sent in referrer headers. A cookie with HttpOnly is better, but HttpOnly does not fix fixation. It only limits script access. A cookie can still be set by an attacker through a subdomain or a response splitting flaw, so rotation remains necessary.

Rotation should also happen when privileges change, such as moving from an anonymous session to an authenticated one or from a normal user to an administrator. Each transition creates a new authority level and should create a new identifier.

In a clustered application the session store is shared, so rotation must remove the old key everywhere. A stale replica that still honours the old identifier reopens the attack. Centralised session storage or a version field on the user record avoids that gap.

A version field is a compact alternative. Each user record carries an integer. The session identifier and the version are both required. Incrementing the version invalidates every session for that user at once. Rotation at login increments the version, so a pre-login identifier stops working without a separate delete. This design is common when sessions are stateless tokens that cannot otherwise be removed.

Fixation can also arrive through a URL. Some applications place the session identifier in a query string when cookies are disabled. That value is logged by servers and proxies, sent in referrer headers, and visible in browser history. A better design refuses to run without cookies. If URL identifiers are unavoidable, rotate at login and strip the identifier from the address bar after the first request.

Test every entry point that can create a session. A password login, a single sign-on callback, and an anonymous checkout flow may each use a different code path. A rotation implemented in only one of them leaves the others exposed. Keep a regression test that sets a known identifier and confirms it changes after each authentication event.

## Security Analysis

The root cause is accepting a client-chosen identifier as the authenticated session key.

Prerequisites are a fixed or predictable identifier and a server that does not rotate at login.

Impact is full account takeover in the victim's context. The attacker inherits every action the victim can perform.

Detection involves setting a known identifier, logging in, and checking whether the identifier changes. Also check whether an unknown identifier creates a valid session.

Prevention guidance has four parts. Generate identifiers with a secure random source on the server. Rotate at login and privilege change. Delete the old record. Reject identifiers that are not in the store.

Limitations include subdomain cookie setting and clustered stores. A `__Host-` cookie prefix limits subdomain override. Test rotation across all login paths, including single sign-on callbacks.

Rotate the identifier when the user steps up privileges. A normal authenticated session and an administrative session should not share a key. If an attacker fixes the identifier before a low-privilege login, a later privilege upgrade must still create a new value. Otherwise the attacker inherits the higher role.

Session fixation is often reported with a low severity when the application only exposes public data. The severity rises sharply when a fixed identifier can survive into an authenticated or administrative session. Assess the finding in context rather than by the label alone. In this lab the protected page is the evidence. A real assessment should show the highest privilege the fixed identifier reaches.

Finally, confirm that logout from every device is possible. A user who suspects fixation needs a global revocation control, not a per-browser cookie clear. Implement it as a server-side operation keyed by user and test that it invalidates all stored identifiers.

## Verification

Confirm the vulnerable login keeps the chosen identifier and that a second client can use it. Confirm the fixed login changes the identifier and that the old value returns 401.

Confirm an unknown identifier is rejected. Confirm the cookie has HttpOnly and SameSite in the fixed version. Confirm a legitimate login still produces a working session.

Note in your report that this lab uses a memory store. State that a clustered deployment needs the same rotation behaviour across all nodes.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Old identifier still works | Rotation added a new entry without deleting the old. | Remove the old key from the store. |
| Fixed login rejects all sessions | You reject any pre-existing cookie before login. | Reject only unrecognised identifiers; rotate recognised ones. |
| Attacker client keeps old cookie | Browser cached it. | Clear site data and set the cookie explicitly. |
| Rotation breaks single sign-on | Callback path does not call the rotation function. | Route all authentication paths through one login routine. |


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

1. What is the attacker trying to achieve in session fixation?
2. Why does HttpOnly not fix session fixation?
3. Why must the old identifier be deleted during rotation?
4. Which privilege transitions should trigger rotation?
5. What extra problem does a clustered session store introduce?

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. Accessed 2026-11-26.
- [Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-26.
- [RFC 7518: JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-26.
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-26.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
