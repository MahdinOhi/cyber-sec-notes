---
title: SameSite Cookie Lab
aliases:
  - SameSite Cookie Lab
  - SameSite CSRF Lab
tags:
  - web-security
  - lab
  - csrf
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# SameSite Cookie Lab

> [!info]+ Key idea
>
> The SameSite cookie attribute tells the browser when to send a cookie with cross-site requests. You will compare Strict, Lax, and None values against a cross-site POST and a top-level GET link, then observe how modern browsers treat cookies without the attribute.

## Title

SameSite Cookie Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local server that sets session cookies with different SameSite values. Use a hostile page on another port to attempt a cross-site POST and a cross-site top-level GET link. Record which values send the cookie in each case. Finish with a secure default that combines Lax with a CSRF token.

Use only the dummy session `lab-user`. Keep the browser profile clean between tests so cached cookies do not mix results.

## Difficulty

Intermediate

## Learning Outcomes

1. Define a site in the cookie sense and compare it with an origin.
2. Set `SameSite=Strict`, `Lax`, and `None` on a session cookie.
3. Observe which mode sends the cookie on a cross-site POST.
4. Explain why Lax cookies ride top-level safe navigations.
5. State why `SameSite=None` requires `Secure`.
6. Choose a safe default and explain why a token is still needed.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[SameSite-Cookies-CSRF]], [[Browser-Cookie-Behavior-CSRF]], [[CSRF-Fundamentals]], [[Secure-Cookie-Attributes]].

You should know that a cookie has attributes such as `Path`, `Domain`, `HttpOnly`, and `Secure`. SameSite is one more attribute in the same header.

## Required Tools

Use browser developer tools to inspect the `Set-Cookie` header and the request cookies. A current browser is required because default behaviour for cookies without SameSite changed over time.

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
  A["Request to bank origin"] --> B{"Is request same-site"}
  B -->|Yes| C["Send cookie for Strict Lax and None"]
  B -->|No| D{"Is it top-level safe navigation"}
  D -->|Yes| E["Lax sends cookie"]
  D -->|No| F["Lax withholds cookie"]
  B -->|No| G["None sends cookie when Secure"]
```

The decision tree runs in the browser. It is not a server check. The server only sets the attribute. The browser evaluates the same-site relationship between the request and the current page before adding the cookie.

## Environment Setup

Create the lab folder with two services on different ports.

```bash
mkdir -p ~/samesite-lab/site ~/samesite-lab/hostile && cd ~/samesite-lab
docker compose up --build -d
curl -s -D - -o /dev/null 'http://127.0.0.1:5000/login?mode=Lax'
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start both services. Confirm the bank sets a cookie with the mode from the query string.
2. Set mode to `Strict`. Log in at the bank. Open the hostile page and attempt the cross-site POST. Check the Network tab for cookie presence.
3. Click the hostile top-level GET link. Confirm the cookie is absent with Strict.
4. Change the cookie to `Lax` by logging in again in a clean profile. Repeat the POST and the GET link. Record the difference.
5. Change to `None`. Add `Secure` and switch the lab to HTTPS with a local self-signed certificate, or note that a plain HTTP localhost setup may treat `Secure` specially. Record what the browser shows.
6. Log in with no SameSite attribute at all. Confirm the browser applies a default, usually Lax, and record the console warning.
7. Add a CSRF token to the bank transfer route and confirm it blocks the forged POST even when a cookie is sent.
8. Write a table in your notes with rows for Strict, Lax, None, and absent, and columns for cross-site POST and top-level GET.

## Commands and Code

The bank sets a cookie based on a query value.

```python
from flask import Flask, request, make_response

app = Flask(__name__)

@app.get("/login")
def login():
    mode = request.args.get("mode", "Lax")
    resp = make_response("logged in")
    resp.set_cookie("session", "lab-user-session", samesite=mode, httponly=True)
    return resp

@app.post("/transfer")
def transfer():
    sid = request.cookies.get("session")
    token = request.form.get("csrf_token")
    if not sid:
        return "no cookie sent", 401
    if token != "lab-token":
        return "no valid token", 403
    return "transfer accepted"
```

For mode `None`, add `secure=True` in a real HTTPS setup. On localhost browsers may allow a `Secure` cookie over HTTP, but do not rely on that in production.

The hostile page sends both a form POST and a link.

```html
<!doctype html><html><body>
  <form id="f" method="post" action="http://127.0.0.1:5000/transfer">
    <input type="hidden" name="amount" value="10">
    <input type="hidden" name="csrf_token" value="lab-token">
  </form>
  <script>document.getElementById("f").submit();</script>
  <a href="http://127.0.0.1:5000/transfer?amount=1">top-level GET link</a>
</body></html>
```

The hostile form includes a guessed token value so that the cookie behaviour is the only difference under test. The fixed server uses a random per-session token instead, as in the previous lab.

Inspect the cookie with curl.

```bash
curl -s -D - -o /dev/null 'http://127.0.0.1:5000/login?mode=Strict'
curl -s -D - -o /dev/null 'http://127.0.0.1:5000/login?mode=Lax'
```

The `Set-Cookie` header shows the attribute. The Dockerfile is a standard `text` block with Flask.

## Expected Output

The output below is illustrative and was not captured from a live run. Browsers may vary in how they treat localhost and `Secure`.

For `SameSite=Strict`, a cross-site POST and a top-level GET link both omit the cookie. The bank returns `no cookie sent`.

For `SameSite=Lax`, the cross-site POST omits the cookie but the top-level GET link includes it. The POST returns `no cookie sent`.

For `SameSite=None; Secure`, both requests include the cookie when the browser accepts the setup. The token check then decides the result.

With no SameSite attribute, the browser applies Lax by default and logs a warning about the missing attribute.

## Technical Explanation

SameSite is defined in the cookie specification maintained by the IETF HTTP working group. It changes the browser's cookie-sending decision. A site in this context is the registrable domain plus the scheme, not the full origin. Ports do not affect the site. Subdomains of the same registrable domain are same-site.

`Strict` sends the cookie only for same-site requests. It gives the strongest CSRF protection but can break flows where a user arrives from an external link and expects to be logged in.

`Lax` sends the cookie for same-site requests and for top-level navigations that use a safe method. Safe methods include GET and HEAD. A link click from another site is a top-level safe navigation, so the cookie rides along. A POST form or a script-initiated fetch from another site does not. This is why Lax is a good default for most session cookies.

`None` disables the restriction. It exists for legitimate cross-site features such as single sign-on. It requires the `Secure` attribute, which limits the cookie to HTTPS. A cookie with `None` and no `Secure` is rejected by current browsers.

Browsers now apply Lax by default to cookies with no SameSite attribute. That changed the baseline compared with older tutorials. Some browsers also treat a cookie set without the attribute as Lax but with a two-minute grace period for top-level POSTs. Do not rely on that behaviour. Set the attribute explicitly.

SameSite is not a complete CSRF defence. Top-level GET navigation still carries a Lax cookie, so any state change performed by GET remains exposed. Subdomain compromise can also produce same-site requests. Use a token on state-changing endpoints as the primary control and SameSite as a strong second layer.

## Security Analysis

The root cause addressed is automatic cookie attachment on cross-site requests.

Prerequisites for the control are browser support and a session cookie that carries the attribute. The server cannot observe the SameSite decision directly except through whether the cookie arrived.

Impact of Strict is strong but usability cost is high. Impact of Lax is good against cross-site POST and script requests. Impact of None is no CSRF protection from the cookie attribute at all.

Detection uses the browser Network tab. Check whether a request from a hostile origin carries the session cookie. Also inspect the `Set-Cookie` header for the explicit attribute and the console for warnings about missing SameSite.

Prevention guidance has four parts. Set `SameSite=Lax` on session cookies unless there is a documented cross-site need. Add `HttpOnly` to block script access and `Secure` on HTTPS deployments. Keep tokens on all state-changing endpoints. Never change state on GET.

Limitations include the site definition, which treats sibling subdomains as same-site. An attacker who controls a subdomain may bypass Lax. Cross-site top-level GET still carries the cookie. Browser grace periods and localhost exceptions vary, so test in the browser you support. A cookie marked None with Secure is exposed to cross-site requests by design and needs a token.

## Verification

Build a results table from the browser Network tab. For each mode, record whether the cookie was present on the hostile POST and on the top-level GET link. Compare with the expected behaviour in the diagrams.

Confirm the `Set-Cookie` header with curl for each mode. Confirm no browser warning appears when the attribute is set explicitly.

Confirm the token check still works. Set the cookie to `None` so it is present on a forged POST, then confirm a random wrong token returns 403. That proves the token protects the case where SameSite does not.

Finally, confirm a normal same-site login and transfer still work with the chosen default. Usability is part of verification.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `None` cookie rejected | Missing `Secure` attribute. | Add `secure=True` and serve over HTTPS. |
| Strict breaks login after external link | Cookie withheld on cross-site navigation. | Use Lax for session cookies and keep tokens. |
| Cookie still present on cross-site POST | Old cookie without the attribute is cached. | Clear site data and log in again. |
| No warning in console | Browser does not warn for localhost. | Inspect the `Set-Cookie` header directly. |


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

1. How does a site differ from an origin in the SameSite rules?
2. Why does Lax send the cookie on a link click but not on a cross-site POST?
3. Why does `SameSite=None` require the `Secure` attribute?
4. What is the current browser default when SameSite is not set?
5. Why is a token still needed when the cookie is Lax?

## References

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-Site Request Forgery](https://owasp.org/www-community/attacks/csrf) — OWASP. Accessed 2026-11-26.
- [SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cross-site request forgery](https://portswigger.net/web-security/csrf) — PortSwigger. Accessed 2026-11-26.
- [CSRF protection](https://flask-wtf.readthedocs.io/en/stable/csrf.html) — Flask-WTF documentation. Accessed 2026-11-26.
- [Sec-Fetch-Site header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Site) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Cookies: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — IETF HTTP Working Group. Accessed 2026-11-26.
- [Django CSRF protection](https://docs.djangoproject.com/en/5.1/ref/csrf/) — Django Software Foundation. Accessed 2026-11-26.
