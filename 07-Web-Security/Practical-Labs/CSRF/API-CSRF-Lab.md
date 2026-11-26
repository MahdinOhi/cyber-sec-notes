---
title: API Cross-Site Request Forgery Lab
aliases:
  - API CSRF Lab
  - API Cross-Site Request Forgery Exercise
tags:
  - web-security
  - lab
  - csrf
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Cross-Site Request Forgery Lab

> [!info]+ Key idea
>
> CORS controls reading responses, not sending requests. You will build a local JSON API that accepts cookie-authenticated POST requests, show that a cross-site form can change data even when the response cannot be read, and fix it with tokens, SameSite, and origin checks.

## Title

API Cross-Site Request Forgery Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Create a local API that changes dummy data through a JSON POST and authenticates with a cookie. Demonstrate that Cross-Origin Resource Sharing does not prevent the state change. Then apply a CSRF token in a custom header, a SameSite cookie, and an origin allowlist, and verify all three layers.

The API and the hostile page run on localhost ports 5000 and 5001. Use fictional records only. Do not call any external API from this lab.

## Difficulty

Advanced

## Learning Outcomes

1. Explain why CORS is not a CSRF defence.
2. Build a cookie-authenticated JSON endpoint on localhost.
3. Show that a simple cross-site request can change state without reading the response.
4. Require a token in a custom header and explain preflight behaviour.
5. Apply `SameSite=Lax` and an origin allowlist to the API.
6. Describe the bearer-token alternative for browser APIs.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[API-CSRF-Risks]], [[CSRF-Fundamentals]], [[Origin-and-Referer-Validation]], [[SameSite-Cookies-CSRF]].

You should know what a JSON body is and that a browser can send a request without reading its response. You should also know that CORS is a browser rule about reading cross-origin responses.

## Required Tools

Use curl for direct API calls and the browser for cross-site requests. Developer tools help you see whether a preflight OPTIONS request occurs.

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
  A["Hostile page sends cross-site request"] --> B["Browser adds session cookie"]
  B --> C["API changes state"]
  C --> D["Browser blocks response read by CORS"]
  D --> E["Attacker cannot read but state changed"]
```

The response may be hidden by CORS, but the side effect already happened on the server. The diagram separates sending from reading. Confusing the two is a common source of CSRF in APIs.

## Environment Setup

Create the two-service folder and start the stack.

```bash
mkdir -p ~/api-csrf-lab/api ~/api-csrf-lab/hostile && cd ~/api-csrf-lab
docker compose up --build -d
curl -s 'http://127.0.0.1:5000/login'
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start both services and log in to the API to receive a session cookie.
2. Add a dummy record with a legitimate curl call that includes the cookie. Confirm it appears in the list.
3. From the hostile page, send a form-like POST that adds a record. Confirm the record appears even though the response cannot be read.
4. Inspect developer tools. Confirm a CORS error may appear for reading while the state change already occurred.
5. Add a custom header `X-CSRF-Token` requirement to the API and issue a token at login.
6. Update the legitimate client to send the header. Confirm it works and observe any preflight OPTIONS request.
7. Replay the hostile request. Confirm it is rejected.
8. Add `SameSite=Lax` to the cookie and an origin allowlist. Confirm layered rejection.
9. Discuss how a bearer token in `Authorization` would remove reliance on ambient cookies.

## Commands and Code

The vulnerable API accepts cookie-authenticated JSON without a token.

```python
from flask import Flask, request, make_response

app = Flask(__name__)
RECORDS = ["initial-dummy"]

@app.get("/login")
def login():
    resp = make_response("logged in")
    resp.set_cookie("session", "lab-user-session")
    return resp

@app.get("/records")
def records():
    return {"records": RECORDS}

@app.post("/records")
def add_record():
    if not request.cookies.get("session"):
        return {"error": "no session"}, 401
    RECORDS.append(request.get_json().get("name", "empty"))
    return {"ok": True}
```

A hostile page can use a form that posts a simple request.

```html
<!doctype html><html><body>
  <form id="f" method="post" action="http://127.0.0.1:5000/records"
        enctype="text/plain">
    <input name='{"name":"forged-record","pad":"' value='x"}'>
  </form>
  <script>document.getElementById("f").submit();</script>
</body></html>
```

A `text/plain` body with a JSON-looking shape is a classic way to smuggle JSON-like data through a simple form. The server's parser may or may not accept it. The learning point is that the request is sent regardless of CORS.

The fixed API requires a token in a custom header.

```python
import secrets
from flask import abort

TOKEN = "lab-issued-random-token"

@app.post("/records")
def add_record():
    if not request.cookies.get("session"):
        abort(401)
    if request.headers.get("X-CSRF-Token") != TOKEN:
        abort(403)
    if request.headers.get("Origin") != "http://127.0.0.1:5001-app":
        abort(403)
    RECORDS.append(request.get_json().get("name", "empty"))
    return {"ok": True}
```

Use the real application origin in the allowlist. A custom header makes the request non-simple, so the browser sends a preflight `OPTIONS` request. The server must answer that preflight without applying the state change. In a production API, configure CORS to allow only your front-end origin and only the needed headers.

Legitimate call:

```bash
curl -i -X POST http://127.0.0.1:5000/records   -b 'session=lab-user-session'   -H 'Content-Type: application/json'   -H 'X-CSRF-Token: lab-issued-random-token'   -d '{"name":"legit-record"}'
```

The Dockerfile is a `text` block using Flask on `python:3.12-slim`.

## Expected Output

The output below is illustrative and was not captured from a live run.

After a legitimate add, the record list contains:

```json
{"records": ["initial-dummy", "legit-record"]}
```

After the hostile form, the list may contain a forged entry even though the browser reported a CORS read error:

```json
{"records": ["initial-dummy", "legit-record", "forged-record"]}
```

After the fix, the hostile request returns HTTP 403 and the list is unchanged. A legitimate request with the header succeeds. Developer tools show a preflight `OPTIONS` request before the real POST.

## Technical Explanation

CORS and CSRF solve different problems. CORS lets a server permit a browser to read a cross-origin response. It does not stop the browser from sending the request. For simple requests, such as a form POST with standard content types, no preflight occurs at all. The request reaches the server and changes state before any CORS decision is applied.

A custom request header changes this. A request with `X-CSRF-Token` is not a simple request. The browser sends an `OPTIONS` preflight first and waits for permission. If the server does not allow the header, the real request is never sent. This is one reason tokens in custom headers work well for APIs. The token itself is still the decisive secret; preflight is a useful side effect.

Cookie-authenticated APIs are exposed to CSRF in the same way as browser pages. The browser attaches the cookie because the target origin matches the cookie. The attacker does not need to read the response. A bearer token in an `Authorization` header is different. JavaScript must add the header explicitly, and a cross-origin attacker cannot read it from the legitimate client. That removes ambient authority, though the token must still be stored safely in the browser.

Origin validation adds a second check. The server compares the `Origin` header with an allowlist. Fetch Metadata headers can also be checked. Fail closed on missing headers. Do not rely on CORS configuration alone, because a misconfigured wildcard origin can allow reading but still does not prevent sending.

A strict SameSite cookie reduces the number of requests that carry the session. With Lax, a cross-site POST has no cookie. That blocks classic API CSRF when the front end is same-site. Cross-site front ends need None with Secure and therefore need strong tokens.

## Security Analysis

The root cause is API authentication that relies on a cookie sent automatically by the browser.

Prerequisites for the attack are a state-changing endpoint, cookie authentication, and a request shape the browser will send without a preflight. The attacker does not need to read the response.

Impact includes unauthorized creation, modification, or deletion of records. The attacker cannot see the data, but many business flows care only about the side effect.

Detection involves sending a cross-site request with a simple content type and checking whether the state changed. Review all API routes that accept cookies for authentication. Check whether any state change is exposed through GET.

Prevention has four parts. Prefer bearer tokens for APIs used by browser clients. If cookies are required, use CSRF tokens in custom headers. Set SameSite on the cookie and validate Origin. Keep CORS strict, but treat it as a reading control, not a CSRF control.

Limitations include preflight handling on the server. A careless CORS setup may answer preflight in a way that allows the real request. A wildcard allowed origin with credentials is invalid under CORS rules, but misconfigurations still occur. A token stored in local storage can be stolen by XSS, so the choice between cookie and bearer storage depends on the threat model. A `SameSite=None` cookie is exposed by design.

## Verification

Verify the vulnerable state by checking the record list before and after the hostile page loads. If a forged entry appears, the API accepted a cross-site state change. Note whether a CORS read error appeared; its presence does not undo the change.

Verify the fixed state with curl. A request without the token must return 403. A request with the token and a correct origin must succeed. A request with the token but a hostile origin must return 403.

Check the cookie header for SameSite. Check the browser Network tab for a preflight before the real POST. Confirm the preflight response does not itself change state.

Finally, confirm the legitimate front-end flow still works. Bearer-token designs can be discussed as an alternative but do not need to be built in this lab.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No forged record in vulnerable phase | Browser or server rejected the `text/plain` body shape. | Use a simple form POST or adjust the parser to accept the lab shape. |
| Preflight returns 403 for legitimate client | CORS does not allow the custom header. | Allow `X-CSRF-Token` for the trusted origin only. |
| Token header missing in browser request | Front end did not add it. | Add the header in the client fetch call. |
| Cookie absent on cross-site POST | SameSite already applied. | That is the intended fix; record the result and test the token separately. |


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

1. Why does a CORS error not prove that a CSRF attack failed?
2. What is a simple request in the CORS sense and why does it matter here?
3. Why does a custom header usually trigger a preflight request?
4. How does a bearer token in Authorization remove ambient authority?
5. Why must CORS and CSRF controls be designed separately?

## References

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-Site Request Forgery](https://owasp.org/www-community/attacks/csrf) — OWASP. Accessed 2026-11-26.
- [SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cross-site request forgery](https://portswigger.net/web-security/csrf) — PortSwigger. Accessed 2026-11-26.
- [CSRF protection](https://flask-wtf.readthedocs.io/en/stable/csrf.html) — Flask-WTF documentation. Accessed 2026-11-26.
- [Sec-Fetch-Site header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Site) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cookies: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF HTTP Working Group. Accessed 2026-11-26.
- [Django CSRF protection](https://docs.djangoproject.com/en/5.1/ref/csrf/) — Django Software Foundation. Accessed 2026-11-26.
