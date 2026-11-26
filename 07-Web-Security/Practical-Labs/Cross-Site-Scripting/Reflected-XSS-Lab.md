---
title: Reflected Cross-Site Scripting Lab
aliases:
  - Reflected XSS Lab
  - Reflected XSS Exercise
tags:
  - web-security
  - lab
  - xss
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Reflected Cross-Site Scripting Lab

> [!info]+ Key idea
>
> Reflected cross-site scripting happens when a server copies a value from an HTTP request directly into theHTML it sends back. You will craft a link that makes the browser run attacker-chosen JavaScript, then stop it with output encoding and a content security policy.

## Title

Reflected Cross-Site Scripting Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local Flask application that reflects a query parameter into an HTML page without encoding. Send a crafted request that causes a script to run in the browser. Then change the application to encode the value for its output context and add a content security policy (CSP). Compare the two behaviours and record evidence of the fix.

Work only on `127.0.0.1`. Use the dummy name `lab-user` as the reflected value. Never place the crafted link on a public site, because reflected XSS needs a victim to open the link.

## Difficulty

Beginner to Intermediate

## Learning Outcomes

1. Explain how an untrusted query parameter becomes executable script in a reflected XSS flow.
2. Build and run a minimal vulnerable Flask endpoint inside a local container.
3. Craft a harmless proof-of-concept payload that calls `alert` in the browser.
4. Apply context-sensitive HTML encoding with the standard library.
5. Add a CSP response header and explain which inline scripts it blocks.
6. Verify the fix with both curl and browser developer tools.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Reflected-XSS]], [[XSS-Overview]], [[Context-Sensitive-Output-Encoding]], [[XSS-Defense-with-CSP]].

You do not need prior Flask experience. The lab supplies the full source. You only need to understand that a query parameter is data that arrives in the URL after a question mark.

## Required Tools

No extra tools beyond the common list. A browser is required because reflected XSS is observed in the document object model (DOM), not in the raw response alone.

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
  A["Attacker crafts link with script payload"] --> B["Victim browser sends GET request"]
  B --> C["Flask app reads query parameter"]
  C --> D["App inserts raw value into HTML"]
  D --> E["Response travels back to browser"]
  E --> F["Browser parses HTML and runs script"]
```

The diagram shows the reflected path. The attacker never touches the server directly. The victim browser carries the payload to the application and back. The server reflects, meaning it sends back a value it just received. The browser cannot tell that the value came from the attacker, so it treats the script as part of the trusted page. There is one container in this lab. The vulnerable and fixed code live in two files that you swap by rebuilding the image.

## Environment Setup

Create a folder for the lab and add the two source files and a compose file.

```bash
mkdir -p ~/xss-reflected-lab && cd ~/xss-reflected-lab
```

The compose file publishes the Flask container on `127.0.0.1:5000` only. The `127.0.0.1` prefix prevents other machines on your network from reaching the lab. Use a dummy secret string and a dummy user name in the source. The app keeps no real user data.

Start the stack and confirm it is reachable:

```bash
docker compose up --build -d
curl -i http://127.0.0.1:5000/?name=lab-user
```

The first run may take a few seconds while the base image is pulled. If port 5000 is busy, change the host side of the port mapping to `5001:5000` in the compose file and use that port everywhere below.

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the stack with `docker compose up --build -d` and confirm the home page loads.
2. Open `http://127.0.0.1:5000/?name=lab-user` in the browser. The page greets `lab-user`.
3. View the page source with `Ctrl+U`. Find the greeting. Confirm the parameter value appears inside a normal HTML element.
4. Send a harmless payload through curl to see the raw reflection: `curl -s 'http://127.0.0.1:5000/?name=<script>alert(1)</script>'`.
5. Open the same payload URL in the browser. A JavaScript alert box appears. This is the vulnerability.
6. Open developer tools, select the Console tab, and reload. Note any script error or execution record.
7. Replace `app.py` with the fixed version from the Commands and Code section. Add the CSP header.
8. Rebuild and restart with `docker compose up --build -d`. Repeat steps 4 and 5.
9. Confirm the payload now appears as visible text and no alert box appears.
10. Record screenshots of the before and after states in your lab notes.

## Commands and Code

The vulnerable file `app_vulnerable.py` builds HTML with an f-string and inserts the `name` parameter unmodified.

```python
from flask import Flask, request

app = Flask(__name__)

@app.get("/")
def index():
    name = request.args.get("name", "guest")
    return f"<html><body><h1>Hello {name}</h1></body></html>"
```

`request.args.get` reads the query parameter. The f-string places the value between `h1` tags. The browser parses the returned string as HTML. A value that contains `<script>` becomes a real script element. This is the root cause.

The fixed file `app.py` encodes the value for HTML text context and sets a CSP header.

```python
from flask import Flask, request, make_response
from html import escape

app = Flask(__name__)

@app.get("/")
def index():
    name = request.args.get("name", "guest")
    safe_name = escape(name)
    body = f"<html><body><h1>Hello {safe_name}</h1></body></html>"
    response = make_response(body)
    response.headers["Content-Security-Policy"] = "default-src 'self'"
    return response
```

`escape` from the Python standard library converts `<` to `&lt;`, `>` to `&gt;`, and `&` to `&amp;`. The browser then displays those characters as text and never creates a script element. The CSP header adds a second layer by blocking inline script execution. `default-src 'self'` allows resources only from the same origin and blocks inline scripts because no `'unsafe-inline'` token is present.

The compose file keeps the service local.

```yaml
services:
  web:
    build: .
    ports:
      - "127.0.0.1:5000:5000"
```

A minimal `Dockerfile` copies the fixed file into the image.

```text
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir flask==3.0.3
COPY app.py .
CMD ["python", "app.py"]
```

To test the vulnerable version, copy `app_vulnerable.py` over `app.py` before the build. Keep both files so you can switch back and forth.

The curl checks show the raw difference.

```bash
curl -s 'http://127.0.0.1:5000/?name=<script>alert(1)</script>'
curl -s -D - -o /dev/null 'http://127.0.0.1:5000/?name=lab-user'
```

The first command prints the response body. The second prints only response headers so you can inspect the CSP header. `-D -` sends headers to standard output and `-o /dev/null` discards the body.

## Expected Output

The output below is illustrative. It shows the shape of a response you should see. It was not captured from a live run of this lab.

Vulnerable body after the first curl command:

```html
<html><body><h1>Hello <script>alert(1)</script></h1></body></html>
```

The browser parses the script element and shows an alert box with `1`.

Fixed body after the second build:

```html
<html><body><h1>Hello &lt;script&gt;alert(1)&lt;/script&gt;</h1></body></html>
```

The browser shows the literal text `<script>alert(1)</script>` on the page and runs nothing.

Header check with the fixed app:

```http
HTTP/1.1 200 OK
Content-Security-Policy: default-src 'self'
Content-Type: text/html; charset=utf-8
```

If you see the raw script tags in the body and an alert box, you are still running the vulnerable file. Rebuild the image after swapping files.

## Technical Explanation

Reflected XSS is also called non-persistent XSS. The malicious value is not stored in a database. It travels in the request and comes back in the immediate response. An attacker therefore needs the victim to send the request. A common delivery method is a link in a message or a form that auto-submits.

The browser builds a document object model from the response bytes. The HTML parser sees `<` followed by letters and starts a tag. It then sees `script` and creates a script element. The JavaScript engine runs the text between the tags. There is no check that the text originated with a trusted party. Origin is a property of the response, and the response came from your lab application, so the browser grants the script the same rights as the rest of the page.

The fix works at two layers. Output encoding changes the data before it reaches the parser. In HTML text context, encoding `<` and `>` removes the ability to open a tag. The browser still receives the same characters visually because the HTML parser decodes the entities back into text before rendering. Context matters. A value placed inside an attribute needs different encoding than a value placed inside a script block. A value used as a URL needs URL encoding. A single encoding function does not fit every context.

CSP is the second layer. The `default-src 'self'` directive tells the browser to load scripts, styles, images, and other resources only from the page's own origin. Inline scripts are blocked unless the policy includes `'unsafe-inline'` or a nonce or hash. The proof-of-concept script in this lab is inline, so CSP stops it even if encoding fails. Defence in depth means that one control covers a mistake in the other.

Flask itself does not encode template values by mistake. The vulnerable code avoids the template engine and concatenates strings by hand. Most frameworks encode by default when you use their template language correctly. The lab removes that safety net so you can see the underlying mechanism.

## Security Analysis

The root cause is the mixing of untrusted data and code in the same response string. The server treats the query parameter as trusted content. The browser has no way to know the difference.

The attack needs three conditions. The application must accept input from an untrusted source. It must place that input into a response without safe encoding for the output context. A victim must load the response in a browser. If any condition is absent, reflected XSS does not occur.

Impact in a real application includes session cookie theft when cookies lack the `HttpOnly` attribute, forced actions performed with the victim's credentials, defacement, and delivery of further payloads. Script running in the page origin can read the document and send data to an attacker-controlled server. It cannot read cookies marked `HttpOnly`. That is why `HttpOnly` is a useful compensating control, though not a fix for XSS.

Detection starts with a controlled probe. Send a value that contains a distinctive marker and search the response for it unencoded. A browser alert confirms execution. Automated scanners use the same idea with smaller markers. In this lab you did both.

Prevention has four parts. Prefer framework templates that encode by default. Apply context-sensitive encoding at the output boundary. Add a strict CSP as a second layer. Mark session cookies `HttpOnly` to limit what script can steal. Input validation helps but is not a complete defence because valid-looking text can still be dangerous in some contexts.

Limitations matter. A CSP with `'unsafe-inline'` does not block the payload. Encoding done on input instead of output can fail when the same value is later used in a different context. A single encoding layer can be double-decoded by an intermediate proxy. Always encode at the final output boundary.

## Verification

Verify the vulnerable state before you change the code. Open the crafted URL in the browser and confirm the alert box appears. Open developer tools and confirm a script element exists under the `h1` node in the Elements tab.

Verify the fixed state after rebuild. Run the curl command and confirm the body contains `&lt;script&gt;` rather than `<script>`. Open the same URL in the browser and confirm no alert appears. Check that the visible text still reads `<script>alert(1)</script>`. In developer tools, inspect the Network tab and confirm the `Content-Security-Policy` header is present.

For a stronger check, run a second payload that tries to load an external script from a data URL. CSP should block it and the console should show a refusal message. Do not point the test at any external host. Use a `data:` value that you write yourself.

Finally, confirm you did not break normal use. Request `?name=lab-user` and confirm the greeting still renders. A fix that removes the feature is not a correct fix.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No alert in browser but script tags in body | A CSP from an earlier build is still active. | Rebuild after copying the vulnerable file and hard reload. |
| Alert appears after the fix | The old image is still running. | Run `docker compose down` then `docker compose up --build -d`. |
| `escape` produced double-encoded text | You encoded twice. | Encode once at the output boundary only. |
| CSP header missing | The response was built as a plain string, not a response object. | Use `make_response` and set the header on it. |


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

1. Why does the reflected payload run in the victim browser but not in a curl response?
2. What exact characters does `html.escape` change, and why does that stop tag creation?
3. Why is output encoding applied at the response boundary instead of at input time?
4. What does `default-src 'self'` block, and what does it allow?
5. Which cookie attribute limits the damage of a successful XSS, and why is it not a full fix?

## References

- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting (XSS)](https://owasp.org/www-community/attacks/xss/) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — World Wide Web Consortium. Accessed 2026-11-26.
- [DOM based XSS](https://owasp.org/www-community/attacks/DOM_Based_XSS) — OWASP. Accessed 2026-11-26.
- [Trusted Types](https://web.dev/articles/trusted-types) — Google Chrome Developers. Accessed 2026-11-26.
- [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) — PortSwigger. Accessed 2026-11-26.
