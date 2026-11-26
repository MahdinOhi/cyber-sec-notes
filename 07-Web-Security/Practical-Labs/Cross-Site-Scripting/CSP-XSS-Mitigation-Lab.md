---
title: Content Security Policy XSS Mitigation Lab
aliases:
  - CSP XSS Mitigation Lab
  - CSP Lab
tags:
  - web-security
  - lab
  - xss
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Content Security Policy XSS Mitigation Lab

> [!info]+ Key idea
>
> A content security policy tells the browser which sources may load scripts and whether inline scripts are allowed. You will start with no policy, watch an injected script run, add a strict policy that blocks it, and test a report-only policy that records violations without enforcing them.

## Title

Content Security Policy XSS Mitigation Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Run a local page with an injected inline script and no CSP. Add a strict CSP that blocks inline script while keeping the application usable by moving its own script to a same-origin file. Then switch to report-only mode and observe how violations are reported without being blocked.

Keep all resources on `127.0.0.1`. Do not add a `report-uri` that points outside the lab. Use the browser console as the report sink.

## Difficulty

Intermediate

## Learning Outcomes

1. State what the `default-src` and `script-src` directives control.
2. Explain why `'unsafe-inline'` defeats the main XSS benefit of CSP.
3. Block an injected inline script with a strict policy.
4. Move application JavaScript to a same-origin file so the strict policy still works.
5. Use `Content-Security-Policy-Report-Only` to collect violations safely.
6. Explain nonce and hash approaches for cases where inline script is unavoidable.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[XSS-Defense-with-CSP]], [[XSS-Overview]], [[Trusted-Types-and-Sanitization]].

You should know that a response header is a name and value sent before the body. CSP is delivered as a response header in this lab, though a `meta` element can also carry it.

## Required Tools

Browser developer tools are required to read the console messages. Use curl to confirm the exact header string before you open the page.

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
  A["Browser requests page"] --> B["Server sends CSP header"]
  B --> C["Browser builds policy"]
  C --> D["Parser meets inline script"]
  D --> E{"Policy allows inline script"}
  E -->|No| F["Browser blocks script and logs violation"]
  E -->|Yes| G["Browser runs script"]
```

The decision happens in the browser after it receives the header. The server does not block anything. It only declares a policy. The browser compares each resource load against that policy and refuses loads that do not match. The diamond shows the decision point at the inline script.

## Environment Setup

Create the lab folder with a Python server that can switch modes.

```bash
mkdir -p ~/xss-csp-lab && cd ~/xss-csp-lab
```

The server reads a mode argument from the command line. Modes are `none`, `strict`, and `report`. The compose file sets the mode through an environment variable so you can change it with a rebuild.

```bash
docker compose up --build -d
curl -s -D - -o /dev/null 'http://127.0.0.1:5000/'
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the app in `none` mode. Open the page and confirm the inline proof script shows a banner on the page.
2. Use curl to confirm no CSP header is present.
3. Switch the environment variable to `strict`, rebuild, and restart.
4. Reload the page. Confirm the injected inline script no longer runs and the console shows a CSP violation message.
5. Confirm the application's own local JavaScript file still loads and its behaviour still works.
6. Use curl to confirm the header text exactly matches `default-src 'self'` with no `'unsafe-inline'` token.
7. Switch to `report` mode and rebuild. Confirm the injected script now runs and the console shows a report-only violation message.
8. Explain in your notes why report-only is useful before a full rollout.
9. Test a nonce variant in a scratch page: give the application script a nonce and confirm it runs while the injected script without the nonce is blocked.

## Commands and Code

The server builds the response and selects the header.

```python
import os
from flask import Flask, make_response

app = Flask(__name__)
MODE = os.environ.get("CSP_MODE", "none")

PAGE = """<!doctype html><html><body>
  <h1 id="status">CSP lab</h1>
  <script src="/app.js"></script>
  <script>document.getElementById('status').textContent = 'INJECTED RAN';</script>
</body></html>"""

@app.get("/")
def index():
    resp = make_response(PAGE)
    if MODE == "strict":
        resp.headers["Content-Security-Policy"] = "default-src 'self'"
    elif MODE == "report":
        resp.headers["Content-Security-Policy-Report-Only"] = "default-src 'self'"
    return resp

@app.get("/app.js")
def app_js():
    return make_response("document.title = 'lab';",
                         200, {"Content-Type": "application/javascript"})
```

The page holds two scripts. The first is a same-origin file and is allowed by `default-src 'self'`. The second is inline and is blocked by the strict policy. The inline script stands in for an injected XSS payload.

The compose file sets the mode.

```yaml
services:
  web:
    build: .
    environment:
      - CSP_MODE=strict
    ports:
      - "127.0.0.1:5000:5000"
```

The Dockerfile is the standard minimal image.

```text
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir flask==3.0.3
COPY app.py .
CMD ["python", "app.py"]
```

A nonce variant uses a fresh random value per response.

```python
import secrets
nonce = secrets.token_urlsafe(16)
policy = f"default-src 'self'; script-src 'self' 'nonce-{nonce}'"
page = f"<script nonce="{nonce}">...</script>"
```

`secrets.token_urlsafe` produces a random value. The nonce must be new for every response and must never be predictable. A hash variant uses a digest of the script body instead, which works for static inline scripts but is awkward for pages that change often.

## Expected Output

The output below is illustrative and was not captured from a live run.

In `none` mode, curl shows no CSP header and the page heading reads `INJECTED RAN`.

In `strict` mode, the header is:

```http
HTTP/1.1 200 OK
Content-Security-Policy: default-src 'self'
```

The heading stays `CSP lab` because the inline script was blocked. The console shows a message similar to: Refused to execute inline script because it violates the Content Security Policy directive.

In `report` mode, the header is:

```http
HTTP/1.1 200 OK
Content-Security-Policy-Report-Only: default-src 'self'
```

The heading reads `INJECTED RAN` and the console shows a report-only violation. No enforcement occurs.

## Technical Explanation

CSP is a browser control declared by the server. The `default-src` directive is a fallback for many resource types when a more specific directive is absent. `script-src` controls JavaScript sources. If `script-src` is missing, `default-src` supplies the value. That is why a single `default-src 'self'` line has a strong effect.

The source expression `'self'` means the origin of the protected page, matching scheme, host, and port. Inline scripts are not part of `'self'` because they have no separate origin. To allow inline script you must add `'unsafe-inline'`, a nonce, or a hash. Adding `'unsafe-inline'` removes the main XSS benefit of CSP, because an injected inline script becomes allowed too.

A nonce is a random token generated per response. The server places the same token in the header and on a legitimate script element. The browser runs a script only when the two match. An attacker who injects a script cannot guess the token before the response is built. A hash is a digest of the exact script text. The browser computes the digest of an inline script and compares it with the policy. Hashes suit static scripts and break when the script text changes.

Report-only mode uses a different header name. The browser evaluates the policy and reports violations but does not block anything. This lets a team discover which legitimate resources would break before enforcement. A `report-uri` or `report-to` directive sends reports to a collector. In this lab the console is the collector so nothing leaves localhost.

CSP is defence in depth. It limits what injected script can do, but it does not remove the injection. A policy that allows a broad script source such as a content delivery network can still be abused if that source hosts attacker-controlled content. Output encoding remains the primary fix.

## Security Analysis

The root cause CSP addresses is browser trust in inline script. When a page allows inline script, an XSS payload fits naturally into that allowance. A strict policy shrinks the executable surface.

Prerequisites for the mitigation are that the response carries the header, the browser supports the directives, and the application has no critical inline script that the policy blocks. Existing inline handlers such as `onclick` attributes are also blocked unless `'unsafe-inline'` is present.

Impact of a correct policy is large. It can stop reflected, stored, and DOM XSS payloads that rely on inline execution. It can also stop loading of external script from attacker hosts. Impact of a weak policy is small. A policy that includes `'unsafe-inline'` or `script-src *` is close to no policy for XSS purposes.

Detection and tuning use report-only mode. Deploy the header in report-only, watch the console or a collector, and fix legitimate violations. Then switch to enforcement. Keep a monitoring period after rollout because new pages can appear.

Prevention guidance has four parts. Start with `default-src 'self'`. Add specific directives only when needed. Use nonces or hashes for unavoidable inline script. Keep `object-src 'none'` and `base-uri 'self'` where possible to close related gaps.

Limitations include older browsers that ignore newer directives, pages that rely heavily on inline handlers, and third-party widgets that require broad script sources. CSP does not protect data that leaks through CSS or navigations unless those directives are also set. It does not replace encoding, safe DOM APIs, or cookie flags.

## Verification

Verify each mode with curl and the browser. In `none` mode confirm no header and visible injected text. In `strict` mode confirm the header, a console violation message, and no injected text. Confirm the same-origin script still runs by checking the page title in developer tools.

Verify report-only mode by confirming the injected text reappears and a report-only message appears in the console. This contrast is the key learning point.

Test the nonce variant in a scratch page. Confirm a script with the correct nonce runs and a script without it is blocked. Change the nonce in the header and confirm the legitimate script stops running. That proves the policy compares exact values.

Finally, check that the policy has no `'unsafe-inline'` token in strict mode. A single token changes the whole result.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Page is blank after strict mode | Your own inline script was blocked. | Move it to a same-origin file or give it a nonce. |
| Injected script still runs in strict mode | Your policy includes `'unsafe-inline'`. | Remove the token. |
| No console message in report-only mode | Browser cached the previous response. | Hard reload and clear site data. |
| External script blocked | Source is not `'self'`. | Host the file on the same origin in the lab. |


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

1. What does `'self'` mean in a CSP source list?
2. Why does `'unsafe-inline'` weaken the XSS protection of CSP?
3. How does a nonce let a legitimate inline script run while blocking injected script?
4. What is the difference between the two CSP headers used in this lab?
5. Why should CSP be a second layer rather than the only fix for XSS?

## References

- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting (XSS)](https://owasp.org/www-community/attacks/xss/) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — World Wide Web Consortium. Accessed 2026-11-26.
- [DOM based XSS](https://owasp.org/www-community/attacks/DOM_Based_XSS) — OWASP. Accessed 2026-11-26.
- [Trusted Types](https://web.dev/articles/trusted-types) — Google Chrome Developers. Accessed 2026-11-26.
- [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) — PortSwigger. Accessed 2026-11-26.
