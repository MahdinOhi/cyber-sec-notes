---
title: Cross-Site Request Forgery Attack Lab
aliases:
  - CSRF Attack Lab
  - CSRF Reproduction Exercise
tags:
  - web-security
  - lab
  - csrf
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cross-Site Request Forgery Attack Lab

> [!info]+ Key idea
>
> A cross-site request forgery attack makes a victim browser send a state-changing request to a site where the victim is logged in. The browser adds the session cookie automatically. You will build that flow on localhost and then stop it with a token and a SameSite cookie attribute.

## Title

Cross-Site Request Forgery Attack Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local bank demo that lets a logged-in user transfer dummy funds with a simple POST form. Create a second local page that silently submits that form in the victim's browser. Observe the unauthorized transfer. Then add a synchronizer token and a `SameSite=Lax` cookie and confirm the attack fails.

All balances are fictional and all users are `lab-user` and `lab-attacker`. Both sites run on localhost on different ports. Never adapt this lab for a real financial system or a public host.

## Difficulty

Intermediate

## Learning Outcomes

1. Explain why a browser attaches cookies to cross-site requests.
2. Build a local state-changing endpoint and a hostile auto-submitting page.
3. Demonstrate a forged transfer with a victim session.
4. Distinguish a same-origin request from a cross-site request.
5. Apply a per-session CSRF token and verify it blocks the forged request.
6. Apply `SameSite=Lax` and explain which requests it protects.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[CSRF-Fundamentals]], [[CSRF-Attack-Flow]], [[Browser-Cookie-Behavior-CSRF]], [[Synchronizer-Tokens]], [[SameSite-Cookies-CSRF]].

You should know what a cookie is and that a browser stores cookies for a site and sends them with later requests. You should also know the difference between a GET request and a POST request.

## Required Tools

Use two local ports so the bank and the hostile page have different origins. Two browser profiles help you separate the logged-in victim from the attacker page.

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
  participant V as Victim browser
  participant B as Bank app localhost 5000
  participant A as Attacker page localhost 5001
  V->>B: Log in and receive session cookie
  V->>A: Open hostile page
  A->>B: Auto-submit transfer form
  B->>B: Read cookie and accept transfer
```

```mermaid
flowchart TD
  A["Victim logs in to bank"] --> B["Bank sets session cookie"]
  B --> C["Victim opens hostile page"]
  C --> D["Browser sends cookie to bank"]
  D --> E["Bank performs transfer"]
```

The victim logs in to the bank on port 5000 and receives a session cookie. Later the victim opens a page on port 5001. Different ports mean different origins, but the browser still sends the bank cookie when a form targets the bank. The bank cannot tell that the user did not click its own button.

## Environment Setup

Create two folders for the two local sites.

```bash
mkdir -p ~/csrf-lab/bank ~/csrf-lab/attacker && cd ~/csrf-lab
```

The bank publishes on `127.0.0.1:5000`. The attacker page publishes on `127.0.0.1:5001`. Both use the same dummy data file concept, but only the bank holds balances.

Start both services.

```bash
docker compose up --build -d
curl -s http://127.0.0.1:5000/login
curl -s http://127.0.0.1:5001/
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start both containers and confirm each site responds.
2. In a browser profile named victim, open the bank login page and log in as `lab-user`. Confirm the session cookie in developer tools.
3. Note the starting balance shown on the bank account page.
4. In the same victim profile, open the attacker page on port 5001. It auto-submits a form to the bank.
5. Return to the bank account page and reload. Confirm the balance changed without the victim clicking a bank button.
6. Read the bank server log and confirm the transfer request arrived with the victim cookie.
7. Update the bank to issue a CSRF token with each session and require it on the transfer route.
8. Update the login form and account page to include the token in the form body.
9. Repeat steps 2 to 5. Confirm the forged transfer is rejected and a legitimate transfer still works.
10. Add `SameSite=Lax` to the session cookie and repeat. Confirm the cross-site POST no longer carries the cookie.

## Commands and Code

The vulnerable bank transfer route trusts the cookie alone.

```python
from flask import Flask, request, make_response

app = Flask(__name__)
BALANCE = {"lab-user": 100}

@app.get("/login")
def login():
    resp = make_response("logged in")
    resp.set_cookie("session", "dummy-session-id")
    return resp

@app.get("/account")
def account():
    return f"balance: {BALANCE['lab-user']}"

@app.post("/transfer")
def transfer():
    BALANCE["lab-user"] -= int(request.form["amount"])
    return "transfer done"
```

There is no check that the request came from the bank's own form. A cookie is enough.

The hostile page on port 5001 auto-submits a form.

```html
<!doctype html><html><body>
  <form id="f" method="post" action="http://127.0.0.1:5000/transfer">
    <input type="hidden" name="amount" value="10">
  </form>
  <script>document.getElementById("f").submit();</script>
</body></html>
```

The form is invisible to the victim apart from the navigation. The browser adds the bank cookie because the request targets the bank origin.

The fixed bank adds a token and checks it.

```python
import secrets
from flask import Flask, request, make_response, abort

app = Flask(__name__)
BALANCE = {"lab-user": 100}
TOKENS = {}

@app.get("/login")
def login():
    token = secrets.token_urlsafe(24)
    TOKENS["dummy-session-id"] = token
    resp = make_response(f"logged in. token: {token}")
    resp.set_cookie("session", "dummy-session-id", samesite="Lax", httponly=True)
    return resp

@app.post("/transfer")
def transfer():
    if request.form.get("csrf_token") != TOKENS.get("dummy-session-id"):
        abort(403)
    BALANCE["lab-user"] -= int(request.form["amount"])
    return "transfer done"
```

`secrets.token_urlsafe` creates a random token bound to the session. The attacker page cannot read it because the Same-Origin Policy blocks cross-origin reads. `abort(403)` rejects a request without a valid token.

A legitimate transfer now includes the token.

```bash
curl -s -X POST http://127.0.0.1:5000/transfer   -b 'session=dummy-session-id'   -d 'amount=5' -d 'csrf_token=TOKEN_FROM_LOGIN'
```

Replace `TOKEN_FROM_LOGIN` with the value printed at login. The Dockerfiles use the standard `python:3.12-slim` image with Flask installed and are written as `text` blocks in the lab folder.

## Expected Output

The output below is illustrative and was not captured from a live run.

Before the fix, the bank account page shows:

```text
balance: 100
```

After the victim opens the attacker page and returns:

```text
balance: 90
```

The bank log shows a `POST /transfer` with `amount=10` and the victim cookie.

After the fix, the same forged request returns HTTP 403. The account page still shows `balance: 90` because the forced transfer was rejected. A legitimate request with the correct token returns `transfer done` and reduces the balance by five.

## Technical Explanation

CSRF exploits a browser rule. When a request targets a site, the browser attaches that site's cookies. The rule applies no matter which page caused the request. A form on another origin, an image tag, or a fetch request all carry the cookie if the browser decides the cookie matches.

The bank in this lab uses a cookie to identify the session. It does not check whether the user intended the action. That is the root cause. Authentication answers who you are. CSRF protection answers whether the request was deliberately made by that user.

A synchronizer token fixes the gap. The server creates a random value for the session and places it in a form or a response header. State-changing requests must carry the same value. An attacker on another origin cannot read the token because the Same-Origin Policy prevents reading the bank's response. The forged form can carry a guessed value, but a random 24-byte token is not guessable.

SameSite is a cookie attribute that narrows when the browser sends the cookie. `SameSite=Lax` sends the cookie on same-site requests and on top-level safe navigations such as a link click. It does not send it on a cross-site POST form. `SameSite=Strict` is tighter and withholds the cookie on any cross-site navigation. `SameSite=None` allows cross-site sending and requires the `Secure` attribute.

The two controls are complementary. Tokens protect state-changing endpoints even when a browser sends the cookie. SameSite reduces the number of requests that carry the cookie at all. Real applications use both, because tokens can leak through subdomains and SameSite has edge cases such as top-level GET requests.

The lab uses two ports to create two origins. Origin is the combination of scheme, host, and port. Different ports are different origins even on the same machine. The browser still sends cookies based on domain and path, not port, which is why the attack works before the fix.

## Security Analysis

The root cause is relying on ambient authority. The cookie is sent automatically, so the server treats the request as authorized without proof of intent.

Prerequisites for a CSRF attack are a state-changing action, cookie-based authentication, and no unpredictable per-request value in the request. The attacker does not need to read the response. That is why the Same-Origin Policy does not stop the attack by itself.

Impact includes unauthorized transfers, changed email addresses, password resets to an attacker address, forum posts, and settings changes. The impact is limited to actions the victim can perform. It does not grant direct reading of data, because the attacker cannot read the response in a classic CSRF flow.

Detection involves sending a state-changing request from another origin and checking whether it succeeds. A safer test in a lab uses a form on a different localhost port. In production testing, use a controlled account and record only whether the state changed.

Prevention has four parts. Use CSRF tokens on all state-changing requests. Set `SameSite=Lax` or `Strict` on session cookies. Validate the `Origin` or `Sec-Fetch-Site` header as a second check. Prefer frameworks with built-in CSRF protection instead of hand-written checks.

Limitations matter. A token stored in a cookie without a separate secret is not a defence; the attacker can read it in some setups. GET requests must never change state, because SameSite Lax still sends cookies on top-level GET navigation. Tokens must be bound to the session, not global, or one user's token could help another. A `SameSite=None` cookie with a weak token leaves the application exposed.

## Verification

Verify the vulnerable flow by checking the balance before and after the attacker page loads. The change proves the forged request succeeded without a user action on the bank site.

Verify the token fix with two requests. First, POST without a token using curl and confirm HTTP 403. Second, POST with the token from login and confirm success. Confirm the forged auto-submit page now fails because it has no token.

Verify SameSite by inspecting the cookie in browser developer tools. Confirm it shows `SameSite=Lax`. Open the attacker page and check the Network tab: the POST to port 5000 should not include the session cookie after the attribute is set.

Finally, confirm a normal user flow still works. Log in, view the account, and perform a legitimate transfer with the token. Security control verification must never stop the intended function.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Forged request lacks the cookie | Browser blocked a third-party cookie in its default settings. | Use two ports on localhost and check the Network tab for cookie presence. |
| Legitimate transfer returns 403 | Token was not included or session token changed. | Read the token from login and send it in the form body. |
| SameSite has no effect | Cookie attribute was not set on the login response. | Confirm the `Set-Cookie` header in developer tools. |
| Attacker page cannot submit | Pop-up or navigation blocking in browser. | Allow the local form submission and use a normal page load. |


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

1. Why does the browser send the bank cookie when the request starts from a different port?
2. Why can the attacker submit the form but not read the bank response?
3. What property makes the CSRF token unguessable in this lab?
4. Which cross-site requests does `SameSite=Lax` still allow?
5. Why should GET requests never change application state?

## References

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-Site Request Forgery](https://owasp.org/www-community/attacks/csrf) — OWASP. Accessed 2026-11-26.
- [SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cross-site request forgery](https://portswigger.net/web-security/csrf) — PortSwigger. Accessed 2026-11-26.
- [CSRF protection](https://flask-wtf.readthedocs.io/en/stable/csrf.html) — Flask-WTF documentation. Accessed 2026-11-26.
- [Sec-Fetch-Site header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Site) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cookies: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF HTTP Working Group. Accessed 2026-11-26.
- [Django CSRF protection](https://docs.djangoproject.com/en/5.1/ref/csrf/) — Django Software Foundation. Accessed 2026-11-26.
