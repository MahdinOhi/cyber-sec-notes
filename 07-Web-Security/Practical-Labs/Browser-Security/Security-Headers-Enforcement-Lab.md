---
title: Security Headers Enforcement Lab
aliases:
  - HTTP Security Headers Laboratory
  - Response Header Hardening Lab
tags:
  - web-security
  - browser-security
  - headers
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Security Headers Lab

> [!info]+ Key idea
>
> Security response headers are small instructions that change how a browser handles a page. They can stop MIME sniffing, frame embedding, referrer leakage, and cross-origin data leaks. In this lab you serve the same page with a weak header set and a hardened set, then compare the browser behaviour.

A security header is an HTTP response header whose value triggers a browser protection. Unlike an application check, the browser enforces the rule. Read [[HTTP-Headers]], [[Strict-Transport-Security]], and [[X-Content-Type-Options]] first. The companion note [[HTTP-Headers-Lab]] covers general header analysis.

## Title

Security Headers Lab: comparing weak and hardened response header sets on a local page.

## Objective

You will serve a local page twice. The first version has missing or weak headers. The second version sets a hardened set. You will inspect raw headers, observe browser behaviour, and explain what each header adds.

## Difficulty

Beginner to intermediate. You need basic HTTP knowledge and a browser. Each header is explained when it appears.

## Learning Outcomes

After this lab you can:

1. Explain what MIME sniffing is and how `X-Content-Type-Options` stops it.
2. Explain the difference between `X-Frame-Options` and `frame-ancestors`.
3. State what HSTS does and why it needs HTTPS.
4. Choose a `Referrer-Policy` value and explain the trade-off.
5. Describe what `Permissions-Policy` restricts.
6. Explain the purpose of COOP, COEP, and CORP.
7. Explain why `Cache-Control: no-store` matters for sensitive pages.
8. Identify deprecated headers that should not be relied on.

## Prerequisites

- Python 3.11+ with FastAPI and uvicorn.
- A modern browser with developer tools.
- `curl` for raw header inspection.
- A local machine with port 9000 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Serves pages with chosen headers |
| FastAPI | Sets response headers precisely |
| uvicorn | Local HTTP server |
| Browser | Enforces the protections |
| `curl` | Shows raw response headers |

MIME sniffing is a browser behaviour where the content type is guessed from the bytes instead of trusted from the `Content-Type` header. A guessed type can turn an innocent upload into executable script.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- Chrome 120 or newer, or Firefox 121 or newer.
- curl 8.5 or newer.

## Lab Architecture

One service exposes two paths that return identical HTML. The weak path sets no security headers. The hardened path sets a full set. The browser receives the headers and changes its behaviour accordingly.

```mermaid
flowchart LR
  A["Browser requests page"] --> B{"Which path"}
  B -- weak --> C["No security headers"]
  B -- hardened --> D["Hardened header set"]
  C --> E["Sniffing and framing allowed"]
  D --> F["Restrictions applied by browser"]
```

The diagram reinforces that the browser is the enforcer. `curl` sees both header sets but does not apply any protection.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27"
```

No database is needed.

## Safety Requirements

> [!warning+] Local pages only
>
> Serve and open only `http://localhost:9000`. HSTS is inspected here but only takes effect over HTTPS in a real deployment. Do not send HSTS from a production site without understanding the long lifetime.

- Use dummy page content.
- Do not add these headers to a site you do not control.
- Stop the server after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Start the service.
2. Inspect headers for both paths with `curl`.
3. Open the weak page inside a frame from another local page and observe that it loads.
4. Open the hardened page inside a frame and observe that it is blocked.
5. Open a page with a link to a test target and inspect the `Referer` header sent to the target.
6. Compare the `Referer` header from the hardened page with `no-referrer`.
7. Use developer tools to confirm that each header is present.

## Commands and Code

The service follows.

```python
# headers_lab.py - weak and hardened header sets on identical pages
from fastapi import FastAPI
from fastapi.responses import HTMLResponse

app = FastAPI()

PAGE = """<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Headers Lab</title></head>
<body>
  <h1>Dummy page content</h1>
  <a href="/target">Link to a local target</a>
</body>
</html>"""

HARDENED = {
    # HSTS tells the browser to use HTTPS for this host in the future
    "Strict-Transport-Security": "max-age=31536000; includeSubDomains",
    # Stop MIME sniffing
    "X-Content-Type-Options": "nosniff",
    # Legacy frame protection, kept for older browsers
    "X-Frame-Options": "DENY",
    # Send only the origin in referrers, not the full path
    "Referrer-Policy": "origin-when-cross-origin",
    # Disable browser features the page does not use
    "Permissions-Policy": "geolocation=(), camera=(), microphone=()",
    # Isolate the browsing context from cross-origin windows
    "Cross-Origin-Opener-Policy": "same-origin",
    # Require cross-origin resources to opt in to being embedded
    "Cross-Origin-Embedder-Policy": "require-corp",
    # Mark this resource as same-origin only
    "Cross-Origin-Resource-Policy": "same-origin",
    # Do not store a sensitive response in caches
    "Cache-Control": "no-store",
}

@app.get("/weak", response_class=HTMLResponse)
def weak():
    # FLAW: only a basic content type, no security headers
    return HTMLResponse(PAGE)

@app.get("/hardened", response_class=HTMLResponse)
def hardened():
    # FIX: an explicit security header set
    return HTMLResponse(PAGE, headers=HARDENED)

@app.get("/target")
def target():
    return {"ok": True, "note": "dummy target"}


FRAME_PAGE = """<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Framer</title></head>
<body>
  <h1>Framer page</h1>
  <iframe src="http://localhost:9000/{path}" width="400" height="200"></iframe>
</body></html>"""

@app.get("/frame/{path}")
def frame(path: str):
    return HTMLResponse(FRAME_PAGE.format(path=path))
```

The hardened set uses `DENY` for `X-Frame-Options`, which blocks all framing. In modern deployments `Content-Security-Policy: frame-ancestors 'none'` is preferred, as described in [[frame-ancestors]]. Both can be sent for compatibility.

`Permissions-Policy` lists powerful features and disables them with empty parentheses. A page that needs geolocation can allow its own origin instead. `Cross-Origin-Opener-Policy` separates the browsing context group so another origin cannot keep a handle to the window. `Cross-Origin-Embedder-Policy` with `require-corp` requires embedded resources to carry `Cross-Origin-Resource-Policy`. These three headers together enable stronger isolation, which is covered in [[Browser-Isolation-Lab]].

Start the service.

```bash
uvicorn headers_lab:app --host 127.0.0.1 --port 9000
```

Inspect both header sets.

```bash
curl -s -I http://127.0.0.1:9000/weak
curl -s -I http://127.0.0.1:9000/hardened
```

The `-I` flag shows headers only. Compare the two replies line by line.

## Expected Output

The following output is illustrative.

The weak reply contains only a content type and a content length. The hardened reply contains the full set.

```http
HTTP/1.1 200 OK
content-type: text/html; charset=utf-8
strict-transport-security: max-age=31536000; includeSubDomains
x-content-type-options: nosniff
x-frame-options: DENY
referrer-policy: origin-when-cross-origin
permissions-policy: geolocation=(), camera=(), microphone=()
cross-origin-opener-policy: same-origin
cross-origin-embedder-policy: require-corp
cross-origin-resource-policy: same-origin
cache-control: no-store
```

Opening `/frame/weak` shows the page inside the iframe. Opening `/frame/hardened` shows an empty frame because the browser refuses to embed it.

## Technical Explanation

`X-Content-Type-Options: nosniff` tells the browser to trust the declared `Content-Type` and not guess. This stops a file served as text from being interpreted as script. It is a small header with high value and belongs on every response.

Framing controls stop clickjacking. `X-Frame-Options` is the older header with values `DENY` and `SAMEORIGIN`. The newer CSP directive `frame-ancestors` is more flexible and is checked during navigation. When both are present, modern browsers give priority to `frame-ancestors`.

HSTS, or HTTP Strict Transport Security, tells a browser to use HTTPS only for a host for a chosen time. The `max-age` value is in seconds. `includeSubDomains` extends the rule to subdomains. A browser ignores the header on plain HTTP, so the first connection must be HTTPS for the protection to begin. A wrong `max-age` can lock users out of a site that cannot serve HTTPS, so deploy carefully.

`Referrer-Policy` controls how much of the referring address is sent in the `Referer` header when a user follows a link. The full URL can leak paths and identifiers to third parties. `origin-when-cross-origin` sends only the scheme, host, and port for cross-site links. `no-referrer` sends nothing. `strict-origin-when-cross-origin` is a common default that also downgrades on HTTPS to HTTP transitions.

`Permissions-Policy` lets a page disable browser features such as geolocation, camera, and microphone for itself and for embedded frames. Disabling unused features reduces the impact of injected script.

COOP, COEP, and CORP stand for Cross-Origin Opener Policy, Cross-Origin Embedder Policy, and Cross-Origin Resource Policy. COOP prevents other origins from obtaining a window reference to the page. COEP requires embedded resources to opt in. CORP marks a resource as same-origin only or shared with a defined set. Together they enable cross-origin isolation, which some browser features require.

`Cache-Control: no-store` tells caches not to keep a copy. It belongs on pages with sensitive data such as account settings. Static assets should use a different caching policy for performance.

Some headers are deprecated. `X-XSS-Protection` triggered an older browser filter that could introduce vulnerabilities and should not be relied on. `Expect-CT` has been superseded. Use CSP and HSTS instead.

Header deployment is easier when you separate defaults from exceptions. A good baseline sets security headers on every response at the reverse proxy or framework level. A route that genuinely needs an exception, such as a page embedded by a partner, should override the baseline explicitly and document why. Without a baseline, each new route starts unprotected. With a baseline, the risk is concentrated in a small number of reviewed exceptions.

`X-Content-Type-Options: nosniff` deserves special attention on file downloads. If a server lets a user upload a file and serves it as `text/plain`, a browser without nosniff may sniff the bytes and execute them as script. The header stops that guess. It is most effective when combined with a correct `Content-Type`, a `Content-Disposition: attachment` for untrusted downloads, and storage outside the web root.

Referrer policy has three levels of detail worth remembering. A full URL can contain a path, a query string, and an identifier. `same-origin` keeps the full URL for same-site links and sends nothing elsewhere. `origin-when-cross-origin` sends only the origin across sites. `no-referrer` sends nothing at all. Choose the least detail that still supports analytics. A page with reset tokens or search terms in the URL should never send a full referrer.

Isolation headers need staging. COEP with `require-corp` blocks cross-origin images, fonts, and frames that lack CORP. Test with a staging deployment and read the console before enforcing. The related lab [[Browser-Isolation-Lab]] walks through that process step by step.

Many scanners report missing headers as low severity. Treat that as a starting point rather than a conclusion. A missing header on a page that handles money or personal data can enable a serious attack chain. Combine the scanner result with knowledge of what the page does.

Header names are case-insensitive in HTTP, so a comparison in a script should use a case-insensitive method. The values are generally case-sensitive for tokens such as `nosniff` and `DENY`. When you write a verification script, look up headers through a dictionary provided by the HTTP library rather than parsing raw text yourself.

Proxies can add, remove, or rewrite headers. A local framework may set a header that the production proxy later strips. Verify the final response as it reaches the browser, not only the response produced by the application. The `curl` inspection in this lab shows the final headers for a local deployment; repeat the same inspection in staging before release so the deployed configuration matches your expectation.

## Security Analysis

Missing security headers are configuration weaknesses. In the OWASP Top 10 2025 they map mostly to A02 Security Misconfiguration. Missing framing protection can contribute to clickjacking findings under A01 Broken Access Control because the attack causes an authenticated user to act without consent.

The threat actor hosts a page or controls a resource that the victim loads. The prerequisite varies by header. Clickjacking needs the victim to interact with a framed page. MIME sniffing needs a server that serves attacker-influenced content with a vague content type. Referrer leakage needs a link to a third party.

Detection is easy. Fetch the response and list the headers. Compare against a baseline for your application. Browser developer tools show which protections are active.

Prevention is to set a baseline set of headers at the proxy or application framework so every response inherits them. Review exceptions explicitly. Use CSP `frame-ancestors` for framing, HSTS for transport, and `nosniff` for content types. Add isolation headers only after you understand the effect on embedded resources.

Limitations matter. A header is only a hint the browser may honour; old browsers may ignore it. HSTS on localhost is not enforced the same way as on HTTPS. COEP can break third-party embeds if their resources lack CORP headers, so test in report-only style where possible by first observing violations.

## Verification

1. Confirm the weak reply has no `x-content-type-options`.
2. Confirm the hardened reply has every header in `HARDENED`.
3. Confirm the framed weak page loads and the framed hardened page does not.
4. Assert the header set in code.

```python
# verify_headers.py - confirms the hardened set is present
import httpx

required = [
    "strict-transport-security", "x-content-type-options", "x-frame-options",
    "referrer-policy", "permissions-policy", "cross-origin-opener-policy",
    "cross-origin-embedder-policy", "cross-origin-resource-policy", "cache-control",
]
weak = httpx.get("http://127.0.0.1:9000/weak")
strong = httpx.get("http://127.0.0.1:9000/hardened")
assert "x-content-type-options" not in weak.headers
for name in required:
    assert name in strong.headers, name
assert strong.headers["cache-control"] == "no-store"
print("All security header assertions passed")
```

Run `python3 verify_headers.py`. The expected line is `All security header assertions passed`. The framing check must be done in the browser because `httpx` does not enforce `X-Frame-Options`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| HSTS not enforced | Page served over HTTP | Expected for localhost; deploy over HTTPS |
| Frame still loads | Browser cached weak response | Disable cache and reload |
| Embedded resource blocked | COEP requires CORP | Test without COEP first, then add CORP |
| Header missing | Response built without the dict | Pass `headers=HARDENED` |
| `Referer` still full | Policy set on the wrong response | Set it on the page that contains the link |

## Cleanup

Stop uvicorn with Ctrl+C. Deactivate the virtual environment. Clear the browser cache for localhost. Restore your VM snapshot if you used one.

## Review Questions

1. What does `nosniff` prevent?
2. Which is newer, `X-Frame-Options` or `frame-ancestors`?
3. Why does HSTS not take effect on the first plain HTTP visit?
4. What does `origin-when-cross-origin` send as a referrer?
5. What do COOP, COEP, and CORP stand for?
6. Why is `X-XSS-Protection` not recommended?
7. Which OWASP Top 10 2025 category fits most missing-header issues?

## References

- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/) — OWASP. Accessed 2026-11-26.
- [MDN Web Docs: HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy) — Mozilla. Accessed 2026-11-26.
- [W3C: Permissions Policy](https://www.w3.org/TR/permissions-policy-1/) — W3C. Accessed 2026-11-26.
- [MDN Web Docs: Cross-Origin-Opener-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cross-Origin-Opener-Policy) — Mozilla. Accessed 2026-11-26.
- [OWASP Top 10 2025: A02 Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) — OWASP. 2025 release. Accessed 2026-11-26.
