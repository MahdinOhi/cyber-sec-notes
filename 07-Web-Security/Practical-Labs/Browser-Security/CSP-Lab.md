---
title: CSP Lab
aliases:
  - Content Security Policy Laboratory
  - CSP Enforcement and Reporting Lab
tags:
  - web-security
  - browser-security
  - csp
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# CSP Lab

> [!info]+ Key idea
>
> Content Security Policy is a browser rule that limits which scripts and resources a page may load. It is a strong second line of defence against Cross-Site Scripting because it can stop an injected script from running. In this lab you serve a local page with and without a policy and watch the browser enforce it.

Content Security Policy, shortened to CSP, is an HTTP response header that tells a browser where a page may load resources from. A directive is one rule inside the policy, such as `script-src` for scripts. A source expression is a value in a directive, such as `'self'` or a nonce. Read [[Content-Security-Policy-Overview]], [[CSP-Directives]], and [[XSS-Defense-with-CSP]] before starting.

## Title

CSP Lab: testing script restrictions, nonces, hashes, and report-only mode on a local page.

## Objective

You will serve a page that contains an inline script. First you will allow the script and watch it run. Then you will add a strict policy that blocks it, add a nonce that allows one script, and switch to report-only mode to observe violations without breaking the page.

## Difficulty

Intermediate. You need basic HTML and JavaScript. The lab explains each directive as it appears.

## Learning Outcomes

After this lab you can:

1. Explain what CSP protects and what it does not protect.
2. Name the purpose of `default-src`, `script-src`, `object-src`, and `base-uri`.
3. Explain why `'unsafe-inline'` weakens a policy.
4. Use a nonce to allow one inline script.
5. Use a hash to allow a fixed inline script.
6. Explain strict-dynamic and why it changes host allowlists.
7. Use Content-Security-Policy-Report-Only to test safely.
8. Read a violation report and explain what it tells you.

## Prerequisites

- Python 3.11+ with FastAPI and uvicorn.
- A modern browser with developer tools.
- Basic knowledge of HTML script tags.
- Reading of [[CSP-Architecture]] and [[CSP-Nonces]] is helpful.
- A local machine with port 8700 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Serves the local page with custom headers |
| FastAPI | Sets response headers and returns HTML |
| uvicorn | Local HTTP server |
| Browser | Enforces the policy |
| Browser developer tools | Shows console blocks and network headers |

A nonce is a random value generated for one response. The browser allows an inline script only if its `nonce` attribute matches the nonce in the policy. Because the value changes per response, an attacker who injects markup cannot guess it.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- Chrome 120 or newer, or Firefox 121 or newer.

CSP behaviour differs slightly between browser versions. Use a current browser and note its version in your observations.

## Lab Architecture

One local FastAPI service serves an HTML page at three paths. Each path sets a different CSP header. The browser receives the header, builds the policy, and decides whether each resource is allowed. Violations appear in the console or in a report.

```mermaid
flowchart LR
  A["Browser requests page"] --> B["FastAPI sets CSP header"]
  B --> C["Browser parses policy"]
  C --> D{"Script matches a source"}
  D -- yes --> E["Script runs"]
  D -- no --> F["Script blocked and violation logged"]
```

The diagram shows that enforcement happens in the browser, not in the server. The server only sends the rule. A request made with `curl` will not enforce CSP, because `curl` does not run scripts.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27"
```

No database is needed. The service generates HTML strings in memory.

## Safety Requirements

> [!warning+] Local pages only
>
> Serve and open only `http://localhost:8700`. Do not inject script into a page you do not own. The inline script in this lab writes a dummy message and does nothing else.

- Use dummy content and no real user data.
- Keep the script harmless: it only changes text in the page.
- Do not reuse the nonce values from this lab elsewhere.
- Stop the server after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Start the service.
2. Open the page at `/no-policy`. Confirm the inline script runs and changes the page text.
3. Open `/blocked`. Confirm the script is blocked and read the console message.
4. Reload `/blocked` several times. Confirm the nonce changes and the allowed script still runs.
5. Open `/report-only`. Confirm the script runs but a violation is reported.
6. Inspect response headers with `curl`.
7. Modify the policy to add `object-src 'none'` and `base-uri 'none'`, then repeat.

## Commands and Code

The service file follows.

```python
# csp_lab.py - local page with switchable Content Security Policy
import secrets
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse

app = FastAPI()

PAGE = """<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>CSP Lab</title></head>
<body>
  <h1>CSP Lab page</h1>
  <p id="dummy">Original dummy text</p>
  {script}
</body>
</html>"""

INJECTED = "<script>document.getElementById('dummy').textContent='SCRIPT RAN';</script>"

@app.get("/no-policy", response_class=HTMLResponse)
def no_policy():
    # FLAW: no policy at all, any inline script may run
    return PAGE.format(script=INJECTED)

@app.get("/blocked", response_class=HTMLResponse)
def blocked():
    # FIX: a strict policy with a per-response nonce
    nonce = secrets.token_urlsafe(16)
    allowed = f'<script nonce="{nonce}">console.log("allowed script");</script>'
    policy = (
        "default-src 'none'; "
        f"script-src 'nonce-{nonce}'; "
        "style-src 'self'; "
        "object-src 'none'; "
        "base-uri 'none'; "
        "frame-ancestors 'none'"
    )
    return HTMLResponse(
        PAGE.format(script=allowed + INJECTED),
        headers={"Content-Security-Policy": policy},
    )

@app.get("/report-only", response_class=HTMLResponse)
def report_only():
    policy = "default-src 'self'; script-src 'none'; report-uri /csp-report"
    return HTMLResponse(
        PAGE.format(script=INJECTED),
        headers={"Content-Security-Policy-Report-Only": policy},
    )

@app.post("/csp-report")
async def csp_report(request: Request):
    body = await request.json()
    # Print a short summary of the violation for the lab console
    report = body.get("csp-report", {})
    print("CSP violation:", report.get("violated-directive"), report.get("blocked-uri"))
    return {"received": True}
```

The `/no-policy` route returns a page with an inline script and no header. The `/blocked` route generates a fresh nonce with `secrets.token_urlsafe`, which produces a random value. The policy allows only a script whose `nonce` attribute matches. The injected script has no nonce, so the browser blocks it. The `/report-only` route sends the report-only header, so violations are logged but not enforced.

Note the extra directives. `object-src 'none'` blocks plug-in content. `base-uri 'none'` stops a page from changing the base Uniform Resource Locator (URL) used to resolve relative links. `frame-ancestors 'none'` blocks the page from being placed in a frame, which overlaps with clickjacking defence.

Start the service.

```bash
uvicorn csp_lab:app --host 127.0.0.1 --port 8700
```

Inspect headers with `curl`.

```bash
curl -s -I http://127.0.0.1:8700/blocked | grep -i content-security-policy
```

The `-I` flag requests headers only. The reply shows the policy with a fresh nonce each time.

## Expected Output

The following output is illustrative.

On `/no-policy` the page text becomes `SCRIPT RAN`. On `/blocked` the text stays `Original dummy text`, and the console shows a message similar to a CSP block for an inline script. The allowed script writes `allowed script` to the console. On `/report-only` the text becomes `SCRIPT RAN`, and the server console prints a violation summary.

The header inspection shows a line like this.

```http
content-security-policy: default-src 'none'; script-src 'nonce-AbC123...'; object-src 'none'
```

Because the nonce is random, your value will differ. That difference is expected and is part of the security property.

## Technical Explanation

CSP is delivered as an HTTP response header. The browser reads it when it loads the document and applies it to that document. A directive controls one resource class. `default-src` is the fallback for many classes. `script-src` controls JavaScript. `style-src` controls Cascading Style Sheets (CSS). `img-src` controls images. `object-src` controls plug-in content and is usually set to `'none'` in a modern policy.

A source expression such as `'self'` allows resources from the same origin. The word `'unsafe-inline'` allows inline code, which defeats much of the protection because injected script is usually inline. A nonce is a better choice. The server generates a new random nonce for each response and places the same value in the header and on the script tag. An attacker who injects HTML cannot know the value generated for that response.

A hash is another option. The server computes a cryptographic hash of the exact script text and places it in the policy. The browser hashes the inline script and compares. Any change to the script text breaks the match. Hashes are useful for static inline code and awkward for code that changes per user.

Strict-dynamic is a source expression used with a nonce or hash. When present, it lets a trusted script load other scripts dynamically, while host allowlists are ignored in supporting browsers. This helps applications that use script loaders. It requires care because any script that can run arbitrary code can then load more scripts.

Report-only mode uses a separate header named `Content-Security-Policy-Report-Only`. The browser evaluates the policy and sends violation reports but does not block anything. Teams use it to learn what a strict policy would break before enforcing it. A report contains the violated directive, the blocked resource, and the document address.

CSP is a defence in depth control. It does not fix the underlying output encoding bug that allowed the injection. It limits what the injected code can do. It also does not protect against a script that the server intentionally trusts with a nonce if that script itself is compromised.

## Security Analysis

CSP primarily mitigates Cross-Site Scripting, which is A05 Injection in the OWASP Top 10 2025 when the root cause is untrusted data placed in a page. A weak CSP is also an example of A02 Security Misconfiguration.

The threat actor injects markup into a page through a vulnerable field. The prerequisite is that the page reflects or stores input without correct encoding. The mechanism is an inline script tag or an event handler. The impact without CSP can be session theft, action forgery, or page defacement. With a strict nonce-based policy, the injected script does not run.

Detection of a weak policy is straightforward. Fetch the page and read the header. Look for `'unsafe-inline'`, a wildcard source, a missing `object-src`, or no header at all. Browser console messages identify which directive blocked a resource.

Prevention starts with a strict baseline policy. Use `default-src 'none'` and add only what the page needs. Prefer nonces over host allowlists for scripts. Set `object-src 'none'` and `base-uri 'none'`. Add `frame-ancestors` to control embedding. Deploy in report-only mode first, review reports, then enforce.

Limitations deserve emphasis. Older browsers may not support every source expression. A policy that relies on `unsafe-inline` for compatibility offers little protection. CSP also does not stop data exfiltration through allowed image domains unless you restrict `img-src` and use `connect-src`. A complete policy covers outbound connections as well as script loading.

Nonce discipline is essential. A nonce must be unpredictable and must change for every response. If a template reuses a nonce across users, an attacker who sees one response can craft an allowed script for another. The nonce must also be placed only on scripts you trust. A common mistake is to add the nonce to every script tag in a shared layout, including one that reflects user input. That turns the nonce into a rubber stamp for injected code. Generate the value with a cryptographically secure random function, as `secrets.token_urlsafe` does.

Hashes solve a different problem. They work well for a fixed inline script that never changes. The hash must cover the exact bytes of the script, including whitespace. A template engine that reformats the script will break the hash. Teams often prefer nonces for dynamic applications and hashes for static pages.

Report-only mode is a learning tool, not a permanent state. A policy that is only reported never blocks anything. Some teams leave report-only deployed for months and forget to enforce it. Track reports, fix the legitimate violations, and set a date for enforcement. Also note that report-only and enforced headers can both be sent; a browser applies each independently. That is useful during migration because you can enforce a loose policy while testing a stricter one.

Finally, CSP is evaluated per document. A frame receives its own policy from its own response. An inherited policy does not automatically protect a frame from another origin. Each response in an application should carry the header, especially routes that return HTML.

## Verification

Confirm the three behaviours.

```bash
# 1. Confirm the header exists and contains a nonce
curl -s -I http://127.0.0.1:8700/blocked | grep -i "content-security-policy"

# 2. Confirm report-only uses the separate header
curl -s -I http://127.0.0.1:8700/report-only | grep -i "report-only"
```

Then open each page in the browser and assert the following.

1. `/no-policy` text becomes `SCRIPT RAN`.
2. `/blocked` text remains `Original dummy text`.
3. `/report-only` text becomes `SCRIPT RAN` and the server console prints a violation.

You can automate a header check.

```python
# verify_csp.py - confirms the enforced header is present
import httpx

r = httpx.get("http://127.0.0.1:8700/blocked")
policy = r.headers.get("content-security-policy", "")
assert "default-src 'none'" in policy
assert "script-src 'nonce-" in policy
assert "object-src 'none'" in policy
assert "base-uri 'none'" in policy
assert "unsafe-inline" not in policy
print("All CSP header assertions passed")
```

Run `python3 verify_csp.py`. The expected line is `All CSP header assertions passed`. The browser enforcement check must still be done manually because `httpx` does not execute scripts.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No header visible | Wrong route or service not restarted | Confirm the URL and restart uvicorn |
| Injected script runs on `/blocked` | Nonce missing from script tag | Match the attribute to the header value |
| All styles blocked | `style-src` not allowed | Add `'self'` for local styles |
| No report received | Browser has not sent it yet | Reload the page and watch the server console |
| Nonce appears unchanged | Browser cached the response | Disable cache in developer tools |

## Cleanup

Stop uvicorn with Ctrl+C. Deactivate the virtual environment. No database files were created. Clear the browser cache for localhost if you changed policies repeatedly. Restore your VM snapshot if you used one.

## Review Questions

1. What is a CSP directive?
2. Why is `'unsafe-inline'` weak?
3. How does a nonce stop an injected script?
4. What is the difference between a nonce and a hash?
5. What does report-only mode do?
6. Why set `object-src 'none'` and `base-uri 'none'`?
7. Name one thing CSP does not fix.

## References

- [MDN Web Docs: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) — Mozilla. Accessed 2026-11-26.
- [W3C: Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — W3C. Accessed 2026-11-26.
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Google Web Fundamentals: Strict CSP](https://web.dev/articles/strict-csp) — Google. Accessed 2026-11-26.
- [FastAPI Documentation: Response Headers](https://fastapi.tiangolo.com/advanced/response-headers/) — FastAPI project. Accessed 2026-11-26.
- [OWASP Top 10 2025: A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP. 2025 release. Accessed 2026-11-26.
