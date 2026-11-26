---
title: Context-Sensitive Output Encoding Lab
aliases:
  - Output Encoding Lab
  - Context Encoding Exercise
tags:
  - web-security
  - lab
  - xss
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Context-Sensitive Output Encoding Lab

> [!info]+ Key idea
>
> One encoding function cannot protect every output context. You will place the same dummy value into HTML text, an attribute, a URL, and a script block, watch which encodings break, and apply the correct encoder for each context.

## Title

Context-Sensitive Output Encoding Lab. This is a hands-on lab in Chapter 7 of the Web Security course. You will build a small local application, reproduce a security flaw against it, and then apply the matching fix.

## Objective

Build a local page generator that inserts a fixed test string into four different contexts. Demonstrate that a single HTML entity encoder leaves gaps in attribute, URL, and script contexts. Apply a dedicated encoder for each context and confirm that no context creates executable markup or code.

Use the dummy value `lab-user' onmouseover=alert(1)`. It contains a quote and an equals sign so you can see how the surrounding syntax changes. All output stays on localhost.

## Difficulty

Intermediate

## Learning Outcomes

1. List the four output contexts and the characters that are special in each.
2. Show why HTML entity encoding alone fails in a quoted attribute.
3. Apply URL percent encoding to a value placed in a link.
4. Use JSON serialisation for a value placed inside a script block.
5. Verify each context in the browser and in the raw response.
6. Explain why encoding belongs at the output boundary.

## Prerequisites

You should be comfortable with the following before you start.

- Basic HTML, HTTP requests and responses, and the client-server model.
- Python syntax at the level of functions, dictionaries, and f-strings.
- Running commands in a terminal on Linux, macOS, or Windows.
- The idea of a trust boundary, where data moves from one component to another.

Related concepts: [[Context-Sensitive-Output-Encoding]], [[XSS-Overview]], [[Dangerous-JavaScript-APIs]].

You should know that a URL query uses percent encoding, such as `%20` for a space. You should also know that a JSON string uses quotes and backslash escapes.

## Required Tools

Use Python's `html`, `urllib.parse`, and `json` modules. No third-party package is required. A browser is needed to observe handler execution in the attribute context.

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
  A["One untrusted value"] --> B["HTML text context"]
  A --> C["Quoted attribute context"]
  A --> D["URL context"]
  A --> E["Script data context"]
  B --> F["Encode angle brackets and ampersand"]
  C --> G["Encode quotes and angle brackets"]
  D --> H["Percent encode reserved characters"]
  E --> I["Serialize as JSON string"]
```

The same input reaches four sinks. Each sink has its own parser and its own set of special characters. The correct encoder is the one that matches the parser at that point in the response. Using the wrong encoder either leaves a gap or corrupts the value.

## Environment Setup

Create the lab folder.

```bash
mkdir -p ~/xss-encoding-lab && cd ~/xss-encoding-lab
```

The app is a single Flask file with two routes. One route builds the page with one shared encoder. The other route uses context-specific encoders. You select which one runs with a query flag.

```bash
docker compose up --build -d
curl -s 'http://127.0.0.1:5000/?mode=vulnerable' | head -30
```

## Safety Requirements


> [!warning]+ Authorized lab only
>
> Every target in this lab runs on `127.0.0.1` or on a private Docker bridge network. All data is dummy data created by you. Do not point any command in this lab at a public website, a shared server, or a system you do not own. Do not reuse these payloads outside the isolated lab.

The lab is safe when you keep three rules. First, bind every service to localhost or to an internal Docker network. Second, use only fictional users, tokens, and secrets. Third, tear down the environment when you finish. The vulnerable code exists to teach the attack mechanism. It must never be copied into a real application.

Keep a snapshot of the lab virtual machine before you start. If you run the lab in containers only, a snapshot is not required because you can rebuild the containers from the compose file. Never attach the lab network to a real corporate network.


## Step-by-Step Procedure

1. Start the app and request the `vulnerable` mode in the browser.
2. Inspect the four output locations. Find the attribute where the test string breaks out of its quotes and creates an `onmouseover` handler.
3. Hover over that element. Confirm the alert fires.
4. Inspect the URL context. Confirm the raw quote and space appear where a percent-encoded value should be.
5. Request the `fixed` mode. Inspect the same four locations in the page source.
6. Confirm the attribute no longer has an extra handler, the URL is percent encoded, and the script block holds a valid JSON string.
7. Hover over the element again and confirm no alert.
8. Click the link and confirm it stays on the local page.
9. Compare the response bodies from the two modes with curl and record the differences.

## Commands and Code

The vulnerable generator uses one encoder everywhere.

```python
from flask import Flask, request, make_response
from html import escape

app = Flask(__name__)
VALUE = "lab-user' onmouseover=alert(1)"

@app.get("/")
def index():
    mode = request.args.get("mode", "vulnerable")
    if mode == "vulnerable":
        text = escape(VALUE)
        attr = VALUE
        url = "/search?q=" + VALUE
        script = "const name = '" + VALUE + "';"
    else:
        text = escape(VALUE)
        attr = escape(VALUE, quote=True)
        url = "/search?q=" + quote(VALUE, safe="")
        script = "const name = " + json.dumps(VALUE) + ";"
    html = f"""<html><body>
      <p id="text">{text}</p>
      <div id="attr" title="{attr}">hover me</div>
      <a id="link" href="{url}">local link</a>
      <script>{script}</script>
    </body></html>"""
    resp = make_response(html)
    resp.headers["Content-Security-Policy"] = "default-src 'self'"
    return resp
```

In vulnerable mode, `attr` is raw. The single quote in the value closes the `title` attribute and the rest becomes a new `onmouseover` attribute. The URL is raw, so a space and quote appear where the browser expects an encoded path. The script uses single quotes, so the test string closes the JavaScript string and leaves trailing code.

The fixed mode uses three dedicated transformations. `escape(value, quote=True)` encodes both double and single quotes for the attribute. `urllib.parse.quote(value, safe="")` percent encodes every reserved character for the URL. `json.dumps` produces a correctly escaped JavaScript string literal.

Add these imports at the top of the file.

```python
import json
from urllib.parse import quote
```

The Dockerfile is the same minimal image used in earlier labs.

```text
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir flask==3.0.3
COPY app.py .
CMD ["python", "app.py"]
```

Use curl to compare raw bodies.

```bash
curl -s 'http://127.0.0.1:5000/?mode=vulnerable' > vuln.html
curl -s 'http://127.0.0.1:5000/?mode=fixed' > fixed.html
diff -u vuln.html fixed.html
```

`diff` highlights exactly which characters changed in each context.

## Expected Output

The output below is illustrative and was not captured from a live run.

Vulnerable attribute fragment:

```html
<div id="attr" title="lab-user' onmouseover=alert(1)">hover me</div>
```

With double quotes around the attribute, the single quote does not break out. To see the break, change the source to use single quotes around `title`. The lab source uses double quotes for safety, so the visible failure in this build is in the script context instead.

Vulnerable script fragment:

```javascript
const name = 'lab-user' onmouseover=alert(1)';
```

This is a JavaScript syntax error and can be extended into code execution with a crafted value.

Fixed attribute fragment:

```html
<div id="attr" title="lab-user&#x27; onmouseover=alert(1)">hover me</div>
```

Fixed URL fragment:

```html
<a id="link" href="/search?q=lab-user%27%20onmouseover%3Dalert%281%29">local link</a>
```

Fixed script fragment:

```javascript
const name = "lab-user' onmouseover=alert(1)";
```

The JSON string is valid and the trailing characters stay inside the quotes.

## Technical Explanation

An output context is the parser state that surrounds an inserted value. The browser uses different parsers for HTML text, attribute values, URLs, and JavaScript. Each parser treats a different set of characters as syntax.

In HTML text context, the parser looks for `<` to start a tag and `&` to start an entity. Encoding those two characters is enough to keep the value as text. In a quoted attribute, the parser also looks for the quote character that closes the attribute. Both `"` and `'` must be encoded, depending on which quote delimits the value. An unencoded quote lets the attacker append a new attribute such as an event handler.

In a URL context, the browser resolves reserved characters such as space, quote, and `&`. Percent encoding converts them into `%NN` sequences that travel as data. A value inserted into a query string must be encoded for the query component. A value inserted into a path segment has a slightly different set of allowed characters.

In a script context, the JavaScript parser reads string literal delimiters, backslashes, and line terminators. JSON string serialisation produces a literal that the JavaScript parser accepts because JSON string syntax is a subset of JavaScript string syntax for these cases. A `</script>` sequence inside the data still ends the script element in HTML, so a robust fix also escapes the slash or uses an external data attribute.

The general rule is to encode at the last moment, for the exact context, with a library that implements that context. Encoding on input fails because the same value may later appear in several contexts. Double encoding can corrupt data. A single generic encoder fails because it does not know the syntax of the destination parser.

CSP is a safety net. A strict policy can block inline script even if the script context encoding is wrong. It does not repair a broken attribute or URL, so context-specific encoding remains the primary control.

## Security Analysis

The root cause is applying one transformation to values that reach several parsers. The failure is not a missing encoder. It is the wrong encoder for a context.

Prerequisites for exploitation are an insertion point, a value the attacker can influence, and a context where special characters change the meaning of the response. The attacker does not need the value to look malicious. A single quote is ordinary text in most systems and dangerous in a quoted attribute.

Impact includes event handler injection, attribute-based script execution, script literal breakout, and open redirects when the URL context is a navigation target. A URL context that accepts `javascript:` as a scheme can execute script directly, which is why scheme allowlists are also required.

Detection means inspecting every insertion point in a response and asking which parser reads it. Send a probe that contains all likely special characters and look for unencoded occurrences. For attributes, check both quote styles. For script data, check for literal delimiters and closing script tags.

Prevention has four parts. Use framework templates that choose encoding for you. When you must build markup by hand, call the encoder that matches the context. Encode at output, not at input. Add a strict CSP as a second layer and keep session cookies `HttpOnly`.

Limitations include rich text fields, where encoding is not acceptable because markup is the intended product. Those fields need a sanitising library with an allowlist. Another limitation is client-side templates that insert values into the DOM later; they need safe DOM APIs rather than server encoders. Finally, an encoder that escapes only some characters can still be bypassed, so prefer maintained implementations over hand-written replacements.

## Verification

Verify the vulnerable mode by inspecting the raw response with curl and the rendered page in the browser. Confirm the script context shows a broken or attacker-controlled literal. If you change the attribute quotes to single quotes, confirm the handler attribute appears and fires on hover.

Verify the fixed mode with three checks. First, confirm the raw body contains encoded entities in the text and attribute contexts, percent sequences in the URL, and a valid JSON literal in the script block. Second, hover over the element and confirm no alert. Third, click the link and confirm it resolves on the local origin.

Add a parser check. Paste the script block value into a JavaScript console as a literal and confirm it evaluates to the original string. That proves the encoding preserved the data while removing the code meaning.

Finally, confirm the benign value `lab-user` still renders in all four contexts. Correct encoding must not damage ordinary data.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Attribute still breaks out | The encoder did not include the quote used in the template. | Use `escape(value, quote=True)` and match the delimiter style. |
| URL shows `+` instead of `%20` | You used form encoding instead of URL component encoding. | Use `urllib.parse.quote` for path and query components. |
| Script block still breaks | You concatenated strings instead of serialising. | Use `json.dumps` and also escape `</` for HTML parsers. |
| Visible text shows entities literally | The value was encoded twice. | Encode once at the output boundary. |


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

1. Which characters are special in HTML text, in a quoted attribute, and in a URL?
2. Why does `escape` need `quote=True` for attribute values?
3. Why is JSON serialisation appropriate for a value inside a script block?
4. What is meant by encoding at the output boundary?
5. Give one case where encoding is not suitable and a sanitiser is required instead.

## References

- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting (XSS)](https://owasp.org/www-community/attacks/xss/) — OWASP. Accessed 2026-11-26.
- [Cross-site scripting](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — MDN Web Docs, Mozilla. Accessed 2026-11-26.
- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — World Wide Web Consortium. Accessed 2026-11-26.
- [DOM based XSS](https://owasp.org/www-community/attacks/DOM_Based_XSS) — OWASP. Accessed 2026-11-26.
- [Trusted Types](https://web.dev/articles/trusted-types) — Google Chrome Developers. Accessed 2026-11-26.
- [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) — PortSwigger. Accessed 2026-11-26.
