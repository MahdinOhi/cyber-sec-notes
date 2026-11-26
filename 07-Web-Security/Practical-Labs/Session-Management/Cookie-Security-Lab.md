---
title: Secure Cookie Attributes Lab
aliases:
  - Cookie Security Lab
  - Cookie Attributes Exercise
tags:
  - web-security
  - lab
  - session
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure Cookie Attributes Lab

> [!info]+ Key idea
>
> Cookie attributes decide when a browser sends a cookie and who can read it. You will compare a bare session cookie with one carrying HttpOnly, Secure, SameSite, Path, and a strict expiry, then observe each attribute in browser tools and in JavaScript.

## Title

Secure Cookie Attributes Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Set two cookies in a local app: one with no security attributes and one fully hardened. Use browser developer tools and JavaScript to inspect document.cookie, attempt script access, and confirm cross-site behaviour. Then add a fixed set of attributes to the session cookie and verify each one.

Use the dummy value `lab-session-value` only. Keep everything on localhost and do not place the cookie on a real domain.

## Difficulty

Beginner to Intermediate

## Learning Outcomes

1. Explain what HttpOnly changes for script access.
2. Explain what Secure changes for transport.
3. Compare SameSite Strict, Lax, and None with a local example.
4. Set Path and Max-Age deliberately and explain their limits.
5. Read cookies with developer tools rather than document.cookie for HttpOnly values.
6. Choose a hardened default for a session cookie.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Secure-Cookie-Attributes]], [[Cookie-Based-Sessions]], [[SameSite-Cookies-CSRF]].

You should know that a cookie is sent by the browser in a request header and can also be created by JavaScript. The lab shows both views.

## Required Tools

A current browser with developer tools. Chromium-based browsers show cookie attributes clearly in the Application tab.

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
  A["Server sends Set-Cookie"] --> B["Browser stores attributes"]
  B --> C["Script tries document.cookie"]
  C --> D{"HttpOnly set"}
  D -->|Yes| E["Script cannot read cookie"]
  D -->|No| F["Script reads cookie"]
  B --> G["Request to another site"]
  G --> H{"SameSite decision"}
  H --> Lax["Lax sends on top-level GET"]
  H --> Strict["Strict withholds cross-site"]
```

The attributes are stored with the cookie and applied by the browser. The server cannot observe them directly, so the browser is the place to verify behaviour.

## Environment Setup

Create the lab folder and start the service.

```bash
mkdir -p ~/cookie-security-lab && cd ~/cookie-security-lab
docker compose up --build -d
curl -s -D - -o /dev/null http://127.0.0.1:5000/weak
curl -s -D - -o /dev/null http://127.0.0.1:5000/strong
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the app and open `/weak` in the browser. In the console run `document.cookie`. Confirm the cookie is visible to script.
2. Open `/strong` in a new profile. Run `document.cookie`. Confirm the session cookie is absent from the result.
3. In the Application tab, confirm the strong cookie is present with HttpOnly set. This shows the difference between storage and script access.
4. Inspect the `Set-Cookie` headers with curl. List each attribute and its value.
5. Confirm `Secure` is set. On localhost the browser may still send it; note that behaviour as an exception, not a rule.
6. Open the hostile page on port 5001 with a link and a form. Confirm SameSite behaviour for the Lax cookie.
7. Change the attribute to Strict in a scratch run and repeat. Confirm the top-level link no longer carries the cookie.
8. Confirm Path limits which routes receive the cookie. Confirm Max-Age controls expiry.
9. Write a table comparing the weak and strong cookie configurations.

## Commands and Code

The weak route sets a bare cookie.

```python
from flask import Flask, make_response

app = Flask(__name__)

@app.get("/weak")
def weak():
    resp = make_response("weak cookie set")
    resp.set_cookie("weak_session", "lab-session-value")
    return resp
```

The hardened route sets attributes explicitly.

```python
@app.get("/strong")
def strong():
    resp = make_response("strong cookie set")
    resp.set_cookie(
        "session", "lab-session-value",
        httponly=True,
        secure=True,
        samesite="Lax",
        path="/",
        max_age=1800,
    )
    return resp
```

`httponly=True` blocks `document.cookie` access. `secure=True` limits the cookie to HTTPS in normal deployments. `samesite="Lax"` blocks cross-site POST requests from carrying it. `path="/"` scopes it to the site. `max_age=1800` sets a 30-minute lifetime.

A diagnostic page shows what JavaScript can see.

```html
<!doctype html><html><body>
  <pre id="out"></pre>
  <script>document.getElementById("out").textContent = document.cookie;</script>
</body></html>
```

Inspect headers with curl.

```bash
curl -s -D - -o /dev/null http://127.0.0.1:5000/strong
```

The `Set-Cookie` header lists all attributes. Use the Application tab to see the stored form.

## Expected Output

The output below is illustrative and was not captured from a live run.

Weak `Set-Cookie`:

```http
Set-Cookie: weak_session=lab-session-value; Path=/
```

Strong `Set-Cookie`:

```http
Set-Cookie: session=lab-session-value; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=1800
```

`document.cookie` on the weak page shows `weak_session=lab-session-value`. On the strong page it shows an empty string or only other non-HttpOnly cookies. The Application tab still shows the strong cookie with its attributes.

## Technical Explanation

A cookie has a name, a value, and several attributes. The attributes are instructions to the browser, not to the server. The browser decides whether to store the cookie, when to send it, and whether script can read it.

`HttpOnly` is the oldest security attribute. It tells the browser to exclude the cookie from `document.cookie`. A script in an XSS payload then cannot read the session identifier directly. The cookie is still sent with requests, so the application continues to work. This is a damage-limiting control, not a fix for XSS.

`Secure` tells the browser to send the cookie only over HTTPS. Without it, a cookie can travel over plain HTTP and be captured by a network observer. On localhost, browsers often treat the context as trustworthy and allow Secure cookies over HTTP. That is an exception for development and must not be relied on in deployment.

`SameSite` controls cross-site sending. Strict withholds the cookie on any cross-site navigation. Lax allows it on top-level safe navigations such as following a link. None allows all cross-site sending and requires Secure. Lax is a common default for session cookies.

`Path` limits which request paths carry the cookie. It is not a security boundary, because a path prefix does not protect against a related application on the same host. `Domain` broadens the scope to subdomains and should be avoided for session cookies unless there is a documented need.

`Max-Age` and `Expires` control lifetime. A session cookie without either is discarded when the browser closes. A persistent cookie survives restarts, which is usually inappropriate for a high-value session. The server must still enforce its own expiry, because a client can keep or replay a cookie regardless of the browser's rule.

Cookie prefixes such as `__Host-` and `__Secure-` add stricter requirements. `__Host-` requires Secure, a path of `/`, and no Domain attribute. These prefixes help prevent a subdomain from overriding a cookie.

A browser may store more than one cookie with the same name if the path or domain differs. When a request matches several cookies, the browser may send several values. An application that reads only the first one can be confused. Keeping one session cookie name, one path, and no Domain attribute avoids that ambiguity. The `__Host-` prefix enforces exactly that shape.

Cookie size is limited. Browsers typically accept around four kilobytes per cookie. A session cookie should hold only an identifier, never user data. Putting a role or a display name in the cookie invites trust in client-controlled data. The server must look up the session record and derive authority from it.

Finally, remember that the browser is the party applying these attributes. The server cannot confirm that HttpOnly was honoured by reading a request. Verification belongs in the browser developer tools and in a real browser test. Automated header checks are useful, but they do not prove browser behaviour.

## Security Analysis

The root cause addressed is a session cookie that script can read or that travels in unsafe contexts.

Prerequisites for the attributes are browser support and correct server configuration. The server must set them on every response that creates or refreshes the cookie.

Impact of a hardened cookie is reduced theft through XSS and reduced CSRF exposure. It does not fix either vulnerability at its root.

Detection involves inspecting `Set-Cookie` headers and the stored cookie in developer tools. Check every route that sets a cookie, including login and remember-me endpoints.

Prevention guidance has four parts. Set HttpOnly and Secure on session cookies. Choose Lax unless a cross-site feature needs None. Keep Path at `/` and avoid Domain. Use a short Max-Age and enforce server expiry.

Limitations include subdomains, which can sometimes override cookies without the `__Host-` prefix. Old browsers may not understand SameSite. A cookie with None and Secure is exposed to cross-site requests by design.

Include cookie attributes in your security test plan. A header-level test can assert that every session cookie carries HttpOnly, Secure, and the intended SameSite value. A browser-level test can assert script behaviour and cross-site sending. Both are needed because a framework may add attributes in a middleware layer that a source review misses. Keep the tests with the application so a future change cannot silently remove an attribute.

## Verification

Confirm `document.cookie` hides the HttpOnly cookie while developer tools still show it. Confirm the `Set-Cookie` header contains every intended attribute.

Confirm the SameSite behaviour with a cross-site link and form. Repeat with Strict in a scratch run. Confirm the Secure attribute is present and note the localhost exception.

Confirm the cookie expires after Max-Age in a fresh profile. Confirm the Path restricts the cookie in a route test.

Finally, confirm a legitimate login still works with all attributes set. Security attributes must not break the application.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| HttpOnly cookie still visible | You inspected the wrong cookie name. | Check both cookies in `document.cookie`. |
| Secure cookie rejected | Serving over plain HTTP on a non-local host. | Use HTTPS or keep the test on localhost. |
| SameSite has no apparent effect | Browser cached the old cookie. | Clear site data and set the cookie again. |
| Cookie sent to unexpected path | Path set too broadly. | Set the narrowest path that still works. |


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

1. What does HttpOnly prevent and what does it not prevent?
2. Why is the localhost Secure behaviour an exception?
3. Which cross-site requests does Lax still allow?
4. Why is Path not a strong security boundary?
5. What extra guarantees does the `__Host-` prefix provide?

## References

- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF. Accessed 2026-11-26.
- [Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519) — IETF. Accessed 2026-11-26.
- [RFC 7518: JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518) — IETF. Accessed 2026-11-26.
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725) — IETF. Accessed 2026-11-26.
- [PyJWT documentation](https://pyjwt.readthedocs.io/) — PyJWT contributors. Accessed 2026-11-26.
- [A07 Authentication Failures, OWASP Top 10 2025](https://owasp.org/Top10/2025/A07_2025-Authentication_Failures/) — OWASP. Accessed 2026-11-26.
