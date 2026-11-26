---
title: Security Headers Lab
aliases:
  - HTTP Security Headers Lab
tags:
  - web-security
  - practical-lab
  - headers
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Security Headers Lab

> [!info]+ Key idea
>
> Security response headers tell the browser how to treat a page. In this lab you add headers one at a time on a local server and observe the browser's response. You will work with CSP, HSTS, frame options, referrer policy, and content type options.

## Title

Security Headers Lab. Local deployment and verification of common browser security headers.

## Objective

You will serve a local page with a set of security headers. You will verify each header with `curl`. You will then create a small test page that attempts an inline script, a frame, and an insecure resource. You will watch which actions the browser blocks. You will also try report-only mode so you can learn how to roll out a policy safely.

## Difficulty

Intermediate. You should know basic HTTP headers from [[HTTP-Headers-Lab]].

## Learning Outcomes

After finishing this lab, you can:

1. Send a Content Security Policy that blocks inline scripts.
2. Explain what `frame-ancestors 'none'` does.
3. Use `X-Content-Type-Options: nosniff`.
4. Set `Referrer-Policy` and observe its effect on outgoing links.
5. Compare enforcing CSP with report-only CSP.
6. Verify every header with a local request and label output as illustrative.

## Prerequisites

- Python 3.11 or newer.
- `curl` 8 or newer.
- A browser with console and devtools.
- Basic HTTP and HTML knowledge.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local header server. |
| `curl` | Verifies response headers. |
| Browser console | Shows blocked scripts and CSP violations. |
| Text editor | Edits the server and test page. |

## Software Versions

Use Python 3.11, `curl` 8.x, and a current browser.

```bash
python --version
curl --version
```

These commands print installed versions. CSP behavior may differ slightly between browsers, so record which browser you use.

## Lab Architecture

A local server serves a test page with headers. The browser enforces the headers. `curl` reads them directly. A report collector is optional and receives CSP violation reports.

```mermaid
flowchart LR
  S["Header server 127.0.0.1 8095"] --> P["Test page with script and frame"]
  P --> B["Browser enforcement"]
  S --> C["curl -I verification"]
  B --> L["Console violation messages"]
  B --> R["Optional report collector"]
```

The server is the only source of headers. The browser is the enforcer. `curl` shows what was sent, and the console shows what was enforced.

## Environment Setup

```python
# security_headers.py - local server on 127.0.0.1:8095.
from http.server import BaseHTTPRequestHandler, HTTPServer

PAGE = b"""<!doctype html><html><body>
<h1>Security header lab</h1>
<script>console.log("inline script ran");</script>
<a href="http://127.0.0.1:8096/next">local link</a>
</body></html>"""

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Security-Policy",
                         "default-src 'self'; script-src 'self'; "
                         "object-src 'none'; frame-ancestors 'none'")
        self.send_header("Strict-Transport-Security", "max-age=3600")
        self.send_header("X-Content-Type-Options", "nosniff")
        self.send_header("Referrer-Policy", "no-referrer")
        self.send_header("X-Frame-Options", "DENY")
        self.send_header("Content-Length", str(len(PAGE)))
        self.end_headers()
        self.wfile.write(PAGE)

HTTPServer(("127.0.0.1", 8095), Handler).serve_forever()
```

This server sends six security headers. The CSP blocks inline scripts because `script-src 'self'` omits `'unsafe-inline'`. `frame-ancestors 'none'` blocks framing. `X-Content-Type-Options` stops content sniffing. `Referrer-Policy: no-referrer` removes referrer data from the outgoing link.

```bash
python security_headers.py
```

Run it in one terminal.

## Safety Requirements

> [!warning]+ Authorized use only
>
> Apply headers only to your local server. A wrong HSTS policy on a real domain can lock users out for the duration of `max-age`.

- Use a short `max-age` for HSTS in the lab. Never use `preload`.
- Do not add HSTS for a public domain here.
- Keep every test page on loopback.
- Do not send violation reports to any external service.

## Step-by-Step Procedure

1. Start the server.
2. Verify headers with `curl -I`.
3. Open the page in a browser and view the console. Find the CSP message about the blocked inline script.
4. Remove `frame-ancestors 'none'` from the server, restart, and load the page in a local frame. Then restore it and confirm the frame is blocked.
5. Change `Referrer-Policy` to `no-referrer-when-downgrade` and inspect the `Referer` header the browser sends to a second local server. Restore `no-referrer`.
6. Change `Content-Security-Policy` to `Content-Security-Policy-Report-Only` with the same value. Reload and confirm the script now runs while a report is logged.
7. Add a `report-uri` pointing to a local collector and observe a report, if your browser supports it.
8. Restore the enforcing header and stop both servers.

## Commands and Code

```bash
curl -I http://127.0.0.1:8095/
```

This prints the response headers. Confirm all six security headers appear. The `-I` flag sends HEAD, which returns headers only.

```http
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; frame-ancestors 'none'
Strict-Transport-Security: max-age=3600
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
X-Frame-Options: DENY
```

This is the header set from the server. Each line has a distinct job. `default-src` is the fallback for resource types that have no specific directive. See [[CSP-Directives]].

```html
<!-- save as frame_test.html and serve locally -->
<!doctype html><html><body>
<p>Frame test</p>
<iframe src="http://127.0.0.1:8095/"></iframe>
</body></html>
```

This page tries to frame the lab server. With `frame-ancestors 'none'`, the browser refuses to load the framed document. The console explains the violation. See [[Clickjacking-Defenses]].

```python
# Optional local report collector on 127.0.0.1:8096.
from http.server import BaseHTTPRequestHandler, HTTPServer

class Handler(BaseHTTPRequestHandler):
    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        report = self.rfile.read(length)
        print("CSP report:", report.decode(errors="replace"))
        self.send_response(204)
        self.end_headers()

HTTPServer(("127.0.0.1", 8096), Handler).serve_forever()
```

This collector prints CSP reports to the terminal. It is not a production reporting service. Keep it on loopback and delete any reports after the lab.

```http
Content-Security-Policy-Report-Only: default-src 'self'; script-src 'self'; report-uri http://127.0.0.1:8096/report
```

In report-only mode, the browser logs and sends violations but does not block the script. Use this mode when you first deploy a policy to find legitimate resources you forgot to allow. See [[CSP-Report-Only]].

## Expected Output

Illustrative header output from `curl -I`:

```text
HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; frame-ancestors 'none'
Strict-Transport-Security: max-age=3600
X-Content-Type-Options: nosniff
Referrer-Policy: no-referrer
X-Frame-Options: DENY
```

Illustrative console message:

```text
Refused to execute inline script because it violates the following
Content Security Policy directive: "script-src 'self'".
```

Browser wording varies by version. The important observation is that the inline script did not run.

## Technical Explanation

A security header is a response header that instructs the browser. Unlike request validation on a server, these instructions are enforced by the client after it receives the response.

CSP controls resource loading and script execution. `script-src 'self'` allows scripts from the page's own origin and blocks inline scripts. A nonce or hash can allow a specific inline script without `'unsafe-inline'`. `object-src 'none'` blocks legacy plugins. `frame-ancestors 'none'` controls embedding and is stronger than `X-Frame-Options` because it supports an allowlist. See [[CSP-Architecture]] and [[frame-ancestors]].

HSTS tells the browser to use HTTPS for a host in the future. On a plain HTTP localhost lab, it has no practical effect, but `curl` confirms the header is present. A real deployment needs HTTPS first. See [[HSTS]].

`X-Content-Type-Options: nosniff` stops the browser from guessing a content type that differs from the declared one. This prevents some content confusion attacks. See [[X-Content-Type-Options]].

`Referrer-Policy` controls the `Referer` header on outgoing links. `no-referrer` omits it entirely. Other values include `same-origin` and `strict-origin-when-cross-origin`. See [[Referrer-Policy]].

`X-Frame-Options: DENY` is the legacy framing control. When `frame-ancestors` is present, modern browsers ignore it. Keep both for older clients.

Report-only mode is the safe rollout path. It logs violations without breaking the page. After you fix all legitimate violations, switch to enforcement.

### Extended Header Behavior

CSP directives are grouped by resource type. `default-src` is the fallback. `script-src`, `style-src`, `img-src`, `connect-src`, `font-src`, `frame-src`, `worker-src`, and `object-src` control specific types. If a directive is absent, the browser uses `default-src`. If it is present, it overrides the fallback for that type. Inline scripts are controlled by `script-src`, or by `default-src` when `script-src` is absent. Setting `default-src 'self'` alone blocks inline scripts in current browsers because the value `'self'` does not include `'unsafe-inline'`. Adding an explicit `script-src 'self'` makes that intent clear and is easier to review.

Nonces and hashes let you keep specific inline scripts without allowing all of them. A nonce must be unpredictable and unique per response. A hash is a digest of the exact script text, so any edit changes the hash. Static sites often prefer hashes; dynamic applications often prefer nonces. See [[CSP-Nonces]] and [[CSP-Hashes]].

### Report-Only Mode in Practice

`Content-Security-Policy-Report-Only` applies the policy without blocking. The browser sends violation reports to the configured endpoint. This mode is the standard way to discover unknown resources before enforcement. Run it for at least one release cycle. Count violations by directive and host. Fix legitimate ones. Investigate violations that look like injected content, because they may be active attacks.

### HSTS Deployment Details

HSTS only takes effect when delivered over HTTPS. A site must therefore serve HTTPS correctly before setting the header. `max-age` counts seconds. A long value protects users across visits. `includeSubDomains` extends the rule and can break a subdomain that still uses HTTP. `preload` submits the domain to a browser list that ships with the software. Removal from that list takes months, so treat preload as permanent. See [[HSTS]].

### Framing Controls Compared

`X-Frame-Options: DENY` and `SAMEORIGIN` are simple and widely understood. `frame-ancestors` is part of CSP and supports an allowlist of multiple origins. When both are present, modern browsers use `frame-ancestors`. The legacy `ALLOW-FROM` value is not supported. Use `DENY` on pages that should never be framed and an explicit `frame-ancestors` list when partners need embedding. See [[frame-ancestors]].

### Self-Check Questions

1. Which directive blocks inline scripts? `script-src` without `'unsafe-inline'`.
2. What does report-only mode change? It logs without blocking.
3. Why must HSTS be delivered over HTTPS? Browsers ignore it over HTTP.
4. Which framing control supports multiple partners? `frame-ancestors`.
5. What does `nosniff` prevent? Content type guessing.

### Building a Baseline

Save a copy of the response headers from your local server. Add a column noting what each header does and what breaks if you remove it. This baseline becomes a checklist for future deployments. Re-run the lab after any server or framework upgrade because defaults change.

## Security Analysis

Security headers reduce a page's attack surface but do not fix application bugs.

- CSP can stop an injected inline script, but a script from an allowed origin still runs.
- HSTS prevents downgrade after the first trusted HTTPS visit, not on the first visit.
- `nosniff` does not fix a server that declares the wrong content type.
- `Referrer-Policy` does not remove sensitive data from URLs.
- `frame-ancestors` does not prevent a user from navigating to a fake site.

The correct mental model is defense in depth. Use these headers together with output encoding, CSRF tokens, safe cookies, and authorization checks. See [[Browser-XSS-Defenses]] and [[Browser-CSRF-Defenses]].

### Further Practice

Add a nonce to the CSP and attach the matching attribute to one inline script. Confirm that the script runs and that a second inline script without the nonce is blocked. Add a `report-uri` pointing to the local collector and confirm a report arrives. Add `Cross-Origin-Opener-Policy: same-origin` and confirm that an opener reference is unavailable from a second local page. These three exercises cover nonce use, reporting, and isolation.

### Header Inventory Exercise

List every response header from your local server and classify it as representation, caching, negotiation, security, or server metadata. Mark the ones you did not write yourself. A Python server adds `Server` and `Date` by default. A reverse proxy adds its own headers too. Knowing which layer set a header prevents incorrect conclusions during a review.

### Rollout Checklist

Inventory resources. Add a report-only policy. Fix legitimate violations. Add cookie attributes. Add HSTS after HTTPS works. Switch CSP to enforcement. Keep reporting active. Recheck after each framework upgrade. This sequence is the operational version of the lab steps. Keep it in your project notes so a future deployment does not skip the inventory phase.

### Common Errors

Mixing `upgrade-insecure-requests` with `block-all-mixed-content` confuses intent. Using `'unsafe-inline'` because one legacy script needs it weakens the whole policy. Setting HSTS with `includeSubDomains` before checking every subdomain can break users. Assuming `X-Frame-Options` still applies when `frame-ancestors` is present leads to wrong conclusions. Each of these is easy to test locally.

### Self-Check

State which directive blocks inline scripts. State what report-only mode changes. State why HSTS needs HTTPS first. State which framing control supports an allowlist. State one thing headers do not fix. Keep the answers with your evidence.

### Final Review

Restate the enforcement model in one paragraph. The server sends instructions. The browser applies them when it builds the page. `curl` proves the instructions were sent. The console proves what the browser did with them. The two views differ because a header can be present but ignored, or absent because a proxy stripped it. Use both views in every header review. Keep the header baseline and the console messages together as one piece of evidence.

## Verification

You completed the lab when:

1. `curl -I` shows all six security headers.
2. The browser console reports that the inline script was blocked.
3. A local frame failed to load the lab page while `frame-ancestors 'none'` was active.
4. Changing `Referrer-Policy` changed the `Referer` header seen by the second server.
5. Report-only mode let the script run while logging a violation.
6. All headers and reports stayed on localhost.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Inline script still runs | Header missing or policy has `'unsafe-inline'` | Check the exact CSP string. |
| Frame loads unexpectedly | Cache served an older response | Hard reload and check headers again. |
| No CSP report | Browser dropped `report-uri` or collector is down | Use report-only and confirm the collector is listening. |
| HSTS warning in browser | Served over HTTP | Expected in the lab; verify with `curl` only. |
| `Referer` still present | Policy not changed or link is same-origin | Inspect both pages and the header. |

## Cleanup

1. Stop both local servers with Ctrl+C.
2. Delete any report files or collector output.
3. Remove the local frame test page if you no longer need it.
4. Confirm no listener remains on ports 8095 and 8096.
5. Restore the enforcing CSP in your notes so you remember the correct policy.

## Review Questions

1. Which CSP directive blocks inline scripts?
2. What does `frame-ancestors 'none'` prevent?
3. Why should HSTS use a short `max-age` in a lab?
4. What does `nosniff` tell the browser?
5. How does `no-referrer` change an outgoing request?
6. Why deploy CSP in report-only mode first?
7. Name one thing security headers do not fix.

## References

- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/) — World Wide Web Consortium. Accessed 2026-11-26.
- [Security Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Strict-Transport-Security](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [X-Frame-Options](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Frame-Options) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
