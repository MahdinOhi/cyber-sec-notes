---
title: Security Headers Lab
module: Security Standards and Frameworks
category: OWASP
difficulty: Beginner to Intermediate
tags:
  - owasp
  - lab
  - http-headers
  - csp
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html
  - https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html
---

# Security Headers Lab

> [!info]+ Key idea
>
> This lab adds security response headers to a local Flask application in two stages: report-only observation, then enforcement. A verification script confirms what the server actually sends.

## Lab Title

Security Headers Lab

## Objective

By the end of this lab, the learner can identify missing security headers, add them centrally to a Flask application, roll out a content security policy in report-only mode, verify the result with a Python script, and explain the limits of header-based defences.

## Difficulty

Beginner to Intermediate. The learner needs basic Python and HTTP knowledge. No exploit payloads are used.

## Estimated Duration

60 to 90 minutes. Setup takes 10 minutes. Observation takes 20 minutes. Configuration takes 30 minutes. Verification and review take 30 minutes.

## Required Knowledge

- The role of HTTP response headers.
- The meaning of a content security policy directive. See [[39-Security-Headers-and-CSP]].
- Basic Flask routing.

## Prerequisites

1. Python 3.9 or later.
2. A virtual environment.
3. Flask and requests installed with `pip install flask requests`.
4. A browser with developer tools.
5. Optional: ZAP for a passive scan, as described in [[32-ZAP]].

## Environment Setup

```bash
mkdir -p headers-lab && cd headers-lab
python -m venv .venv
.\.venv\Scripts\activate
pip install flask requests
```

Explanation: the commands create an isolated environment and install the two dependencies. On Linux or macOS, activate with `source .venv/bin/activate`.

Create `app.py` with the vulnerable version below and run it with `python app.py`. The application binds to loopback only.

## Tools

| Tool | Purpose | Notes |
|---|---|---|
| Flask | Local application | Bind to 127.0.0.1 |
| requests | Verification client | Standard in this lab |
| Browser | Inspect headers and console | Dedicated profile recommended |
| ZAP | Optional passive observation | Scope must be local |

## Dataset or Sample Configuration

The application serves a page with no user data. The only dynamic value is a harmless marker supplied by the verification script. No accounts, tokens, or personal data are used.

A local record keeps the two stages distinct.

```yaml
stages:
  - name: baseline
    headers: none
  - name: report-only
    csp_mode: report-only
  - name: enforced
    csp_mode: enforced
```

Explanation: the stages are applied in order. Do not skip the report-only stage in a real deployment.

## Step-by-Step Procedure

1. Start the vulnerable application with no added headers.
2. Use the browser developer tools to inspect the response headers. Record which headers are absent.
3. Run the verification script and save the baseline output.
4. Add the report-only content security policy header. Restart the application.
5. Browse the page and check the browser console for violation messages.
6. Add the remaining security headers and switch to the enforcing policy.
7. Restart and run the verification script again.
8. Compare the two JSON outputs.
9. Optionally run a passive ZAP scan and confirm which headers it observes.
10. Complete cleanup.

## Commands and Code

Purpose: show a Flask response with no defensive headers.
Prerequisites: Python 3.9 or later and Flask. Installation: shown in Environment Setup.

```python
from flask import Flask, request

app = Flask(__name__)

@app.get("/")
def index():
    return "<html><body>Local headers lab</body></html>"

@app.get("/search")
def search():
    term = request.args.get("term", "")
    return "<html><body>Search: " + term + "</body></html>"

if __name__ == "__main__":
    app.run(host="127.0.0.1", port=5000)
```

Explanation: the application adds no headers beyond Flask defaults. The search endpoint deliberately concatenates input so that the encoding check has something to detect. Do not expose this application beyond loopback. Code status: NOT_TESTED.

### Report-Only Stage

Add the following to the application before the routes.

```python
@app.after_request
def add_report_only_policy(response):
    response.headers["Content-Security-Policy-Report-Only"] = (
        "default-src 'self'; script-src 'self'; object-src 'none'; report-uri /csp-report"
    )
    return response

@app.post("/csp-report")
def csp_report():
    return "", 204
```

Explanation: the browser evaluates the policy and sends violation reports to the local endpoint without blocking content. Check the console for messages. In a real application, store reports with a timestamp and a document URL.

### Enforced Stage

Replace the report-only function with the following.

```python
import secrets

NONCE = secrets.token_urlsafe(16)

@app.after_request
def add_headers(response):
    response.headers["Content-Security-Policy"] = (
        "default-src 'self'; "
        f"script-src 'self' 'nonce-{NONCE}'; "
        "style-src 'self'; "
        "object-src 'none'; "
        "base-uri 'self'; "
        "frame-ancestors 'none'"
    )
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
    response.headers["Cache-Control"] = "no-store"
    return response
```

Explanation: `after_request` applies headers to every response, including errors. The nonce is generated once for this simple lab. A real application must generate a fresh nonce for each response. HSTS is omitted because the lab uses plain HTTP. Code status: NOT_TESTED.

### Verification Script

```python
import requests

BASE = "http://127.0.0.1:5000"
REQUIRED = (
    "Content-Security-Policy",
    "X-Content-Type-Options",
    "Referrer-Policy",
    "Cache-Control",
)

response = requests.get(BASE, timeout=5)
print(f"status: {response.status_code}")
for header in REQUIRED:
    value = response.headers.get(header)
    print(f"{header}: {'present' if value else 'MISSING'}")

marker = "<lab-marker>"
encoded = requests.get(f"{BASE}/search", params={"term": marker}, timeout=5)
print(f"raw marker present: {marker in encoded.text}")
```

Explanation: the script checks that each header is present and that the harmless marker is not rendered raw. It does not judge whether the policy values are correct.

Expected output format: a status line, four header lines, and one marker line. In the baseline stage all headers are missing and the raw marker is present. In the enforced stage headers are present and the raw marker is absent. This note does not print results because it was not executed. Code status: NOT_TESTED.

## Expected Results

- Baseline: all four required headers are missing. The raw marker appears in the response.
- Report-only: the browser reports violations but the page still loads.
- Enforced: all four headers appear on every response. The raw marker is absent because the template code has been corrected to use escaping.
- The browser console shows no blocking errors for same-origin content.

If the raw marker persists after enforcement, update the search route to use a template with `{{ term }}` instead of concatenation. Headers do not fix output encoding.

### Comparing the Two Outputs

Save the baseline and enforced verification outputs as separate files. Compare them field by field. The expected changes are four headers from missing to present, and the marker from raw to encoded. Any other change should be explained before you conclude the lab.

The comparison is the evidence that the configuration change had the intended effect. A report that says "headers added" without the before state is weaker evidence.

## Technical Explanation

Headers are applied by the server and interpreted by the browser. A content security policy restricts resource loading. `frame-ancestors 'none'` prevents framing. `nosniff` stops content type guessing. `no-store` prevents caching of sensitive responses.

```mermaid
flowchart TD
  A["Server response"] --> B["Browser reads headers"]
  B --> C{"Policy allows resource?"}
  C -->|no| D["Block and report"]
  C -->|yes| E["Load resource"]
  F["Report-only header"] --> G["Report but do not block"]
```

The diagram shows the two modes. Report-only sends observations without enforcement. This is why it is the safe rollout path.

### Reading a Violation Report

A violation report names the directive that was violated and the resource that was blocked. In a lab, most reports will come from expected local resources if the policy is too narrow. Read them as configuration feedback, not as attack evidence.

Group reports by directive. A cluster under `script-src` usually means inline scripts or a third-party script that is not allowed. A cluster under `img-src` usually means images from another origin or data URLs. Fix the root cause rather than adding a broad allowance.

### Why the Marker Still Appears

Headers cannot change how a template renders data. In the baseline version, the search route concatenates a request value into HTML. A content security policy may block a script, but it does not escape markup. This is why the lab requires you to change the route to a template as well as adding headers.

The two controls are complementary. Output encoding prevents injected markup from becoming active. The policy limits what can execute if encoding fails. Neither replaces the other. See [[36-Input-Validation-and-Output-Encoding]].

### Applying Headers Centrally

An `after_request` handler applies headers to all responses produced by Flask. This is better than adding headers to each route, because a new route will inherit the setting automatically. If a reverse proxy serves static files, add the same headers there too.

Choose one component to own each header. Duplicated headers with different values create inconsistent behaviour across browsers.

## Verification

The lab is complete when the following hold.

1. The baseline output records missing headers.
2. The report-only stage produced no broken page and produced console messages.
3. The enforced output records all four headers.
4. The harmless marker is not present in the raw response body.
5. The explanation states that headers are defence in depth and do not fix output encoding.
6. The application is stopped and the environment is cleaned up.

## Troubleshooting

- If headers are missing after enforcement, check that `after_request` is registered before the first request and that you restarted the process.
- If the browser blocks local scripts, review the `script-src` directive.
- If the console shows no violations in report-only mode, the page may already comply; that is a valid result.
- If the verification script prints a connection error, confirm the application is running on port 5000.
- If the marker appears raw, fix the template rather than changing the policy.
- If HSTS cannot be added over HTTP, that is expected; test it in a separate HTTPS lab.
- If the browser caches an older policy, open a fresh profile or clear the site data.

### Understanding Rollback

A strict policy can break a page. Keep the previous configuration ready so that you can restore it quickly. In this lab, restarting the application with the earlier version is enough. In a deployment, keep the report-only header available as a fallback while you diagnose.

Document the rollback step before you start. A team that changes a policy without a rollback plan will make rushed decisions under pressure.

### Extending the Header Set

Once the four required headers work, add two more. A `Permissions-Policy` header can disable browser features your application does not use. A `Cross-Origin-Opener-Policy` header can isolate the page from other windows. Add one at a time and check that the application still works after each change.

Record the reason for each header in the lab journal. A header added without a reason is likely to be removed or misconfigured later. The most maintainable configuration is a short list with a note beside each entry.

### Comparing with a Scanner

If ZAP is available, run a passive scan against the application after the enforced stage. The scanner should observe the headers you added. If it reports a different value, check whether the request passed through a proxy or a different server. This comparison teaches that tooling and direct inspection can disagree, and that both are useful.

## Security Considerations

Use only a local application and synthetic values. Do not install a lab certificate in a normal browser profile. Do not set a long HSTS duration in a lab, because browsers remember it. Do not treat a header as a replacement for secure code.

A nonce must be random per response. Reusing a nonce allows an attacker who learns it from one response to use it in another. Keep the policy in source control and review changes like code.

### Limits of This Lab

The lab uses plain HTTP, so HSTS is deliberately omitted. A production HTTPS service should include it with a short initial duration. The lab also uses one page and one search route, so it cannot reveal headers missing from other handlers. Use the testing matrix described earlier when you move to a larger application.

The content security policy here is intentionally small. A real application with third-party scripts, styles, and analytics needs a longer policy and a longer report-only period. Do not copy the lab policy into production unchanged.

### Connecting to the Standard

Missing security headers are a common configuration finding. An ASVS configuration requirement and a WSTG configuration test both cover this area. Keeping the lab evidence linked to those references makes the exercise useful beyond the classroom. See [[27-ASVS]] and [[28-WSTG]].

## Cleanup

1. Stop the Flask process.
2. Delete `app.py` and the verification script.
3. Remove the virtual environment.
4. Reset any browser console filters or proxy settings you changed.
5. Confirm no service is listening on port 5000.

### Before You Finish

Confirm that the enforced version of the application is the one you tested last. Check that the verification output file contains four present headers and no raw marker. If either is wrong, restart with the corrected configuration before deleting files.

### What You Should Be Able to Explain

Explain why a report-only policy is a measurement tool rather than a protection. Explain why a nonce must change for every response. Explain why headers do not replace output encoding. These three points separate a correct deployment from a configuration that merely looks secure.

### Where This Leads

Headers are one layer in browser security. The next topics are cross-site scripting prevention and cross-site request forgery protection, covered in [[36-Input-Validation-and-Output-Encoding]] and [[38-CSRF-Protection]]. The full guidance lives in [[39-Security-Headers-and-CSP]].

### Final Reflection

Security headers are unusual because a single line of configuration can change browser behaviour across every page. That power is also why they need careful rollout. A policy applied without observation can break a working application, and a broken application is a security problem of its own.

Notice the separation of concerns in this lab. Headers restricted what the browser would execute. Template escaping controlled how data was rendered. Neither control replaced the other. Good security design is usually a stack of small controls that cover each other's gaps.

Keep the two verification outputs as a record of the change. When you later review a production configuration, the same before-and-after method will show whether a deployment preserved the intended headers.

### One More Check

Before closing the note, load the page once more in the lab browser and confirm it still renders correctly. A secure configuration that breaks the application will be removed. Keeping the application working is part of the task. Record that final observation in your journal with the enforced configuration name so that the result is clearly tied to a specific version.

## Review Questions

1. Why begin with a report-only policy?
2. What does `frame-ancestors 'none'` prevent?
3. Why is `nosniff` useful for uploaded files?
4. Why must a nonce be different for every response?
5. Which vulnerability does a content security policy reduce, and which does it not fix?

## References

- [OWASP HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [MDN Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP) — MDN. Accessed 2026-11-27.
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
