---
title: Secure Output Encoding Lab
aliases:
  - Secure Output Encoding Lab
tags:
  - web-security
  - lab
  - secure-coding
  - output-encoding
  - xss
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Secure Output Encoding Lab

> [!info]+ Key idea
>
> Output encoding turns dangerous characters into safe text at the moment data leaves the application for a browser. This lab shows how one hostile string becomes executable script in an unsafe page and stays inert when encoded for the correct context.

## Title

Secure Output Encoding Lab: Stopping Cross-Site Scripting at the Response Boundary. This lab builds a local Flask service that reflects user input into HTML. The reader compares an unsafe response with a response that uses context-aware encoding and a Content Security Policy.

## Objective

The reader will build two HTML-rendering endpoints. The first inserts user text directly into a page. The second encodes the text for the exact context where it appears and adds a Content Security Policy (a browser rule that limits which scripts may run). The reader will send the same payloads to both endpoints. At the end, the reader will explain why encoding must match context and why validation alone cannot stop this issue.

## Difficulty

Beginner to intermediate. The reader needs basic HTML and Python knowledge. No browser exploit experience is required.

## Learning Outcomes

After this lab, the reader can:

1. Define output encoding and name the moment when it must happen.
2. Explain cross-site scripting (XSS, a flaw where attacker script runs in another user's browser).
3. Distinguish HTML body context, attribute context, and JavaScript context.
4. Send a reflected XSS payload with `curl` and a browser.
5. Use Jinja2 autoescaping correctly.
6. Apply explicit escaping for attribute and URL contexts.
7. Add a Content Security Policy header as a second layer of defense.
8. Map the flaw to A05 Injection in the OWASP Top 10 2025 release.

## Prerequisites

The reader should know the following ideas:

- HTML tags, attributes, and the Document Object Model (the browser's tree of page elements).
- Basic JavaScript syntax.
- HTTP response headers.
- Basic Python and Flask routes.

Review [[XSS-Overview]], [[Context-Sensitive-Output-Encoding]], and [[Input-Validation-and-Output-Encoding]] before this lab. See also [[Content-Security-Policy-Overview]] for the browser side.

## Required Tools

| Tool | Purpose | Why it is safe here |
|---|---|---|
| Docker Engine 24+ | Runs the lab app | Isolated container, loopback only |
| Python 3.11+ | Runs the app and tests | No external calls |
| Flask 3.0+ | Renders HTML templates | Local render only |
| `curl` 8+ | Sends raw requests | Targets `127.0.0.1` |
| A modern browser | Opens the local page | Opens localhost only |
| Browser developer tools | Inspects DOM, console, headers | Reads local page data |

Use a lab virtual machine. Take a snapshot before you start. Do not install tooling on a production host.

## Software Versions

The lab was designed with these versions:

- Docker Engine 24.0.7 or newer.
- Python 3.11.8.
- Flask 3.0.3.
- `curl` 8.6.0.
- Chromium 120 or newer for developer tools.

Browser developer tools change layout between releases. The checks in this lab use stable features only.

## Lab Architecture

The lab has a Flask app with two routes and one template file. The test client sends a query parameter. The app renders a page. The browser parses the page. The diagram shows the path.

```mermaid
flowchart LR
  C["Test client or browser"] --> Q["Query parameter msg"]
  Q --> F["Flask route reads msg"]
  F --> B{"Encoding applied"}
  B -->|"No"| U["Unsafe template writes raw text"]
  B -->|"Yes"| S["Safe template encodes and adds CSP"]
  U --> D["Browser DOM executes script"]
  S --> E["Browser shows inert text"]
  D --> L["Console may show alert"]
  E --> N["Console shows no script run"]
```

The difference happens at the response boundary. In the unsafe path, the browser receives `<script>` as markup. In the safe path, the browser receives `&lt;script&gt;` as text. The characters change, so the parser treats them differently.

## Environment Setup

Perform these steps in a lab virtual machine.

1. Create a working directory.

```bash
mkdir -p ~/labs/output-encoding && cd ~/labs/output-encoding
```

This command creates and enters a dedicated folder. Keeping labs separate prevents file collisions.

2. Create a `Dockerfile`.

```dockerfile
FROM python:3.11-slim
WORKDIR /app
RUN pip install --no-cache-dir Flask==3.0.3
COPY app.py /app/app.py
COPY templates /app/templates
EXPOSE 5000
CMD ["python", "/app/app.py"]
```

The `FROM` line selects a Python base image. The `RUN` line installs Flask at a pinned version. The two `COPY` lines add the app and its templates. The `EXPOSE` line documents the port. The `CMD` line starts the service.

3. Create the templates directory and the app file. Then build and run.

```bash
mkdir -p templates
docker build -t sec-encoding-lab .
docker run -d --name encoding-lab -p 127.0.0.1:5000:5000 sec-encoding-lab
```

The port mapping binds to loopback only. Other machines cannot reach this service.

4. Confirm the service responds.

```bash
curl -s -o /dev/null -w "%{http_code}\n" "http://127.0.0.1:5000/unsafe?msg=hello"
```

The `-o /dev/null` flag discards the body. The `-w` flag prints only the status code. Expected output is `200`.

## Safety Requirements

> [!warning]+ Authorized lab only
>
> Send payloads only to `127.0.0.1`. Never test these payloads on a public site. Use dummy text and invented names.

- The alert payload used here only calls `alert(1)` in your own browser. It does not steal data or contact another host.
- Keep the container bound to loopback.
- Use a dedicated browser profile or a fresh container so lab data is isolated.
- Take a snapshot before the first hostile request.
- Remove the container and image during cleanup.

## Step-by-Step Procedure

1. Start the container and confirm `/unsafe` returns status 200.
2. Open the app and templates. Find the unsafe template that uses the `safe` filter. That filter disables escaping.
3. Send a benign value such as `hello`. Confirm both endpoints show the text.
4. Send a script payload to `/unsafe`. Open the URL in the browser. Confirm the alert dialog appears.
5. Send the same payload to `/safe`. Confirm no alert appears and the page shows literal text.
6. View the page source in the browser. Compare the raw HTML from both endpoints. Write down the exact difference.
7. Send an attribute payload into the `title` parameter on both endpoints. Observe the difference.
8. Add the Content Security Policy header to the safe route. Reload. Confirm the console reports a blocked script if one were injected.
9. Explain in your notebook why each context needs a different encoding rule.
10. Complete Verification, then Cleanup.

## Commands and Code

The vulnerable app comes first. Save it as `app.py`.

```python
from flask import Flask, request, render_template_string

app = Flask(__name__)

@app.get("/unsafe")
def unsafe():
    msg = request.args.get("msg", "")
    template = "<html><body><h1>Unsafe</h1><p>" + msg + "</p></body></html>"
    return render_template_string(template)

@app.get("/health")
def health():
    return {"status": "ok"}

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

The `/unsafe` route concatenates the `msg` parameter into a template string. Flask then parses that string as a template and returns HTML. Because the input is part of the template source, any HTML or script the attacker sends becomes part of the page. This is the flaw.

The secure replacement follows. Add this route to the same file.

```python
from flask import make_response
from markupsafe import escape

@app.get("/safe")
def safe():
    msg = request.args.get("msg", "")
    title = request.args.get("title", "safe demo")
    safe_msg = escape(msg)
    safe_title = escape(title, quote=True)
    body = (
        "<html><body>"
        f"<h1 title=\"{safe_title}\">Safe</h1>"
        f"<p>{safe_msg}</p>"
        "</body></html>"
    )
    response = make_response(body)
    response.headers["Content-Security-Policy"] = "default-src 'self'; script-src 'none'"
    response.headers["X-Content-Type-Options"] = "nosniff"
    return response
```

The `escape` function from MarkupSafe converts `<` to `&lt;`, `>` to `&gt;`, and quotes to entity codes. The `quote=True` flag is important for attribute context. An attribute value is often wrapped in double quotes. Without escaping the double quote, an attacker could close the attribute and add a new one. The `make_response` call lets us set headers. The Content Security Policy header sets `script-src 'none'`. That directive tells the browser to run no script at all on this page. The `X-Content-Type-Options: nosniff` header stops the browser from guessing a different content type. Both headers are defense in depth.

For comparison, here is a template-based version that uses Jinja2 autoescaping. Save as `templates/safe.html`.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Safe template demo</title>
</head>
<body>
  <h1>Safe template</h1>
  <p>{{ msg }}</p>
  <a href="{{ url }}">Link</a>
</body>
</html>
```

Jinja2 escapes `{{ msg }}` automatically in HTML body context. This is the default in Flask. Autoescaping is safer than manual escaping because it cannot be forgotten. Notice the `href` attribute. Jinja2 does not validate that the URL is safe. A value like `javascript:alert(1)` in `url` still creates a dangerous link. URL context needs an allowlist of schemes such as `http` and `https`. This point is a common misconception.

The test commands follow. Send a script payload to the unsafe endpoint.

```bash
curl -s "http://127.0.0.1:5000/unsafe?msg=%3Cscript%3Ealert(1)%3C%2Fscript%3E"
```

The encoded payload decodes to `<script>alert(1)</script>`. The response body contains that text as live markup. Opening the same URL in a browser triggers the alert.

Send the payload to the safe endpoint.

```bash
curl -s "http://127.0.0.1:5000/safe?msg=%3Cscript%3Ealert(1)%3C%2Fscript%3E"
```

The response body contains `&lt;script&gt;alert(1)&lt;/script&gt;`. The browser displays this as text. No script runs.

Send an attribute payload.

```bash
curl -s "http://127.0.0.1:5000/safe?title=x%22%20onload%3Dalert(1)"
```

The decoded value is `x" onload=alert(1)`. Without escaping, that value would add an `onload` attribute. With `quote=True`, the double quote becomes `&quot;`. The attribute stays one string.

Inspect the response headers.

```bash
curl -s -I "http://127.0.0.1:5000/safe?msg=test"
```

The `-I` flag requests headers only. Confirm the `Content-Security-Policy` and `X-Content-Type-Options` headers appear.

## Expected Output

The following output is illustrative. It was not captured from a live run.

Unsafe response body:

```html
<html><body><h1>Unsafe</h1><p><script>alert(1)</script></p></body></html>
```

Safe response body:

```html
<html><body><h1 title="safe demo"><p>&lt;script&gt;alert(1)&lt;/script&gt;</p></body></html>
```

Safe response headers, abbreviated:

```http
HTTP/1.1 200 OK
Content-Security-Policy: default-src 'self'; script-src 'none'
X-Content-Type-Options: nosniff
Content-Type: text/html; charset=utf-8
```

The browser console for the safe page shows no script execution. If a script tag were present, the console would show a message that the Content Security Policy blocked it. The exact wording differs by browser version.

## Technical Explanation

Cross-site scripting happens when untrusted data reaches a browser as code. There are three common forms. Reflected XSS arrives in the request and appears in the response immediately. Stored XSS is saved in a database and shown later to other users. DOM-based XSS happens entirely in the browser when JavaScript writes untrusted data into a dangerous sink. This lab demonstrates reflected XSS. The defense ideas apply to all three forms.

The browser parses HTML before it runs script. When it sees `<script>`, it switches into script mode. Characters such as `<` and `>` are structural in that mode. Encoding replaces those characters with named entities such as `&lt;`. The parser reads an entity as text, not as a tag. The rendered page looks the same to a reader, but the parser never enters script mode. This is the core mechanism.

Context matters because parsers have several modes. In HTML body context, the parser looks for tags. In attribute context, it looks for the closing quote. In JavaScript context, it looks for string terminators and operators. In URL context, it interprets a scheme such as `javascript:` as executable. A single encoding function cannot be correct in every context. The right defense is context-sensitive output encoding. That phrase means choosing the encoding that matches the place where data lands.

A common mistake is to encode on input. Some developers escape all input when it arrives. That approach breaks data. A name such as `O'Brien` becomes `O&#39;Brien` in the database. Later it may be encoded again and shown as `O&amp;#39;Brien`. Encoding must happen on output, at the boundary where the data leaves for a specific consumer. Store raw data. Encode at each exit.

Autoescaping in Jinja2 applies HTML body encoding to every `{{ value }}` by default. This is a secure default. It removes the chance that a developer forgets. The `|safe` filter disables it. Use `|safe` only for content that your application generated and fully trusts. Never apply it to user text.

Attribute context needs extra care. Jinja2 autoescaping escapes quotes when the template uses quotes around the attribute. Manual escaping with `escape(value, quote=True)` does the same. Without this step, an attacker can terminate the attribute. Event handler attributes such as `onload` and `onerror` then become possible.

URL context is different again. Encoding does not make `javascript:alert(1)` safe. The scheme itself is the problem. The correct control is an allowlist of schemes. Permit `http`, `https`, and relative paths. Reject everything else. This rule is validation, not encoding. It shows that encoding and validation are complementary controls.

Content Security Policy adds a browser-enforced layer. The policy is delivered as a response header. The `default-src 'self'` directive permits resources only from the same origin. The `script-src 'none'` directive blocks all scripts. A policy with `script-src 'self'` permits same-origin scripts but blocks inline scripts. Nonces and hashes can permit specific inline scripts without allowing all inline code. This lab uses the strictest policy because the page needs no script.

The OWASP Top 10 2025 release places XSS inside A05 Injection. That category absorbed the older Cross-Site Scripting category from 2021. Readers may see older material that labels XSS as A03:2021. Both labels refer to the same class of flaw.

DOM-based XSS deserves a note here. In a DOM-based flaw the server never sees the hostile value. JavaScript reads data from `location.hash`, `document.referrer`, or a form field and writes it to a sink such as `innerHTML`. The server cannot encode data it never receives. The fix lives in the browser code. Use `textContent` instead of `innerHTML` when you insert text. Use `createElement` and `setAttribute` rather than building markup strings. Trusted Types can enforce this rule across an application. See [[Trusted-Types-and-Sanitization]] for that defense.

Encoding libraries exist for every major framework. The right habit is to call the library rather than write your own entity table. Hand-written encoders miss characters. They also break when a new context appears. A library is tested against the parser it protects. Still check which contexts the library covers. A function named `escape` may handle HTML body but not URLs or JavaScript strings. Read the documentation before you trust it.

## Security Analysis

The threat model has an unauthenticated client who controls the `msg` and `title` parameters. The asset is the browser session of any user who views the page. In a real application, that session could carry a cookie. Script running in the page could read data that the browser exposes to that origin.

The attack surface is every place where data leaves the application for a browser. This lab uses HTML body and attribute contexts. Other contexts include JavaScript string literals, CSS values, and URLs. Each needs its own rule.

The root cause of the found issue is concatenation of untrusted data into markup. The prerequisite is a response that reflects input without encoding. The mechanism is parser confusion. The attacker supplies characters that the parser treats as structure. The impact in this lab is an alert dialog. In a real application the impact could include session theft, defacement, or actions performed as the user.

Detection starts with a benign probe. Send a string with a unique marker and angle brackets. Search the response for the raw marker inside a tag. If it appears raw, encoding is missing. Automated scanners use this method. Manual testers use the browser view-source feature.

Prevention uses three controls. First, rely on framework autoescaping. Second, apply context-specific encoding when you build markup by hand. Third, add a Content Security Policy. The third control limits impact when the first two fail.

Mitigation after discovery follows a clear order. Replace string concatenation with templates or encoding functions. Add the security headers. Add regression tests that send the payload. Deploy. Confirm that the payload is shown as text. Confirm the console shows no script execution.

Limitations matter. The Content Security Policy in this lab blocks all scripts. Many real applications need scripts. Those applications need a tuned policy. A policy with `unsafe-inline` defeats much of the benefit. This lab also uses a reflected case only. Stored XSS needs the same encoding at the output step, plus safe storage. See [[XSS-Defense-with-CSP]] and [[Trusted-Types-and-Sanitization]].

Residual risk remains. A future template might use `|safe`. A new endpoint might forget the header. Regular code review and automated scanning catch these regressions.

## Verification

Perform these checks before finishing.

1. Send `msg=hello` to `/safe`. Confirm the word appears as text.
2. Send the script payload to `/safe`. Confirm the page shows literal characters and no alert appears.
3. Open view-source in the browser. Confirm angle brackets are encoded as entities.
4. Send the attribute payload. Confirm the `title` attribute contains no extra attribute.
5. Inspect headers with `curl -I`. Confirm both security headers are present.
6. Temporarily remove the Content Security Policy header in a local copy. Confirm the page still shows encoded text. This proves encoding works without the header. Restore the file.
7. Check the browser console. Confirm there are no uncaught script errors or blocked resource messages on the safe page.

Record the raw HTML from both endpoints in your notebook. Highlight the exact character changes.

> [!note]+ Evidence quality
>
> Output printed in this note is illustrative and was not captured from a live run. Record your own observed HTML and label it as captured.

## Troubleshooting

Problem: The alert fires even on `/safe`.
Solution: The response is still built by concatenation. Check that you call `escape` on both values and that you use `make_response` for the safe route.

Problem: The page shows `&lt;` as visible text instead of `<`.
Solution: That is correct behavior for encoded output. The browser renders the entity as the character `<` in the page text. If you literally see the entity string, the value was encoded twice. Remove the first encoding.

Problem: The `title` attribute breaks the layout.
Solution: Confirm `escape(title, quote=True)`. Without `quote=True`, the double quote is not encoded.

Problem: The Content Security Policy header is missing.
Solution: Flask may cache an older module. Restart the container. Confirm the route returns `make_response` and not a plain string.

## Cleanup

Run these commands when the lab is complete.

```bash
docker stop encoding-lab
docker rm encoding-lab
docker rmi sec-encoding-lab
rm -rf ~/labs/output-encoding
```

These commands stop and remove the container, delete the image, and remove the working directory. If you used a virtual machine, revert to the snapshot. Close the browser tabs that point to the lab. Confirm no container remains with `docker ps -a`.

## Review Questions

1. What is output encoding, and at what moment must it happen?
2. Why does replacing `<` with `&lt;` stop a script tag from running?
3. Name three output contexts and state why one encoding function cannot serve all three.
4. Why is input encoding a poor defense? Give an example of the damage it causes.
5. What does `script-src 'none'` tell the browser?
6. Why must URL context use an allowlist instead of encoding?
7. Which OWASP Top 10 2025 category covers XSS? What was its label in 2021?
8. How does stored XSS differ from reflected XSS, and which defense step is shared?

## References

- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) — Mozilla. Accessed 2026-11-26.
- [Jinja2 Documentation: Autoescaping](https://jinja.palletsprojects.com/en/stable/templates/#autoescaping) — Pallets Projects. Accessed 2026-11-26.
- [MarkupSafe Documentation](https://markupsafe.palletsprojects.com/en/stable/) — Pallets Projects. Accessed 2026-11-26.
- [Flask Documentation: make_response](https://flask.palletsprojects.com/en/stable/api/#flask.make_response) — Pallets Projects. Accessed 2026-11-26.
- [OWASP Top 10 2025: A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. Accessed 2026-11-26.
- [WHATWG HTML Living Standard: Text](https://html.spec.whatwg.org/multipage/text-level-semantics.html) — WHATWG. Accessed 2026-11-26.
