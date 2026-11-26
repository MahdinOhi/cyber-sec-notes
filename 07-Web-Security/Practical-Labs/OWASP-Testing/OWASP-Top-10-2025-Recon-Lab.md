---
title: OWASP Top 10 2025 Recon Lab
aliases:
  - OWASP 2025 Reconnaissance Laboratory
  - Web Application Mapping Lab
tags:
  - web-security
  - owasp
  - reconnaissance
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OWASP Top 10 2025 Recon Lab

> [!info]+ Key idea
>
> Reconnaissance turns an unknown target into a list of testable surfaces. In this lab you map a local application using only information a normal client can see, then organise your findings against the verified OWASP Top 10 2025 categories. Every target is your own localhost service with dummy data.

Reconnaissance is the systematic collection of information before testing. The OWASP Web Security Testing Guide, shortened to WSTG, treats it as a first phase. This lab follows the official OWASP Top 10 2025 release, not the older 2021 list. Read [[OWASP-Top-10-2025-Overview]], [[OWASP-WSTG]], and [[OWASP-Top-10-2021-to-2025-Comparison]] first.

## Title

OWASP Top 10 2025 Recon Lab: mapping a local application and planning tests against the 2025 categories.

## Objective

You will discover endpoints, technologies, parameters, and error behaviour on a local service. You will produce a test plan that maps each observation to the correct OWASP Top 10 2025 category. You will then harden the service so the same information is no longer leaked.

## Difficulty

Beginner to intermediate. You need basic HTTP and `curl` skills. Each discovery technique is explained.

## Learning Outcomes

After this lab you can:

1. List the ten verified OWASP Top 10 2025 categories in order.
2. Explain why Server-Side Request Forgery is inside A01:2025 and is not a standalone 2025 category.
3. Enumerate endpoints from an OpenAPI document and a sitemap.
4. Identify technologies from response headers and error pages.
5. Discover parameters by reading forms and query strings.
6. Map observations to categories without using outdated 2021 names.
7. Write a test plan with scope, method, and stop conditions.
8. Apply hardening that removes needless information disclosure.

## Prerequisites

- Python 3.11+ with FastAPI and uvicorn.
- `curl`, a browser, and a text editor.
- Basic understanding of HTTP methods and status codes.
- Reading of [[Web-Attack-Surface]] and [[Information-Disclosure]] is helpful.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local target application |
| FastAPI | Serves routes and an OpenAPI document |
| `curl` | Fetches pages, headers, and errors |
| Browser developer tools | Shows forms, scripts, and network requests |
| Text editor | Records the test plan |

OpenAPI is a specification format for describing APIs. FastAPI generates an OpenAPI document automatically. A sitemap is a file that lists pages a site wants crawlers to find.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- curl 8.5 or newer.
- OWASP Top 10 2025, released in 2025.

Always state the standard edition you used. The 2021 and 2025 lists differ in both names and order.

## Lab Architecture

One local service exposes a web page, an API, an OpenAPI document, a sitemap, and an error route. You will inspect it as an external client would. The secure version removes verbose errors and restricts the documentation routes.

```mermaid
flowchart LR
  A["Recon client"] --> B["Local target on 127.0.0.1:9400"]
  B --> C["Headers and error pages"]
  B --> D["OpenAPI and sitemap"]
  B --> E["Forms and query parameters"]
  C --> F["Test plan mapped to 2025 categories"]
  D --> F
  E --> F
```

The diagram shows that reconnaissance produces inputs for a plan. The plan is the deliverable, not the act of browsing.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27"
```

Create the target service.

```python
# recon_target.py - local dummy application with switchable disclosure
import traceback
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse, JSONResponse, PlainTextResponse

app = FastAPI(title="Dummy Recon Target", version="1.0")
MODE = "vulnerable"  # change to "secure" for hardening

PAGE = """<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>Dummy</title></head>
<body>
  <h1>Dummy recon target</h1>
  <form method="get" action="/search">
    <input name="q" placeholder="dummy query">
    <button type="submit">Search</button>
  </form>
  <!-- dev note: admin panel is at /internal/admin -->
</body></html>"""

@app.get("/", response_class=HTMLResponse)
def index():
    return PAGE

@app.get("/search")
def search(q: str = ""):
    return {"query": q, "results": ["dummy-result-one", "dummy-result-two"]}

@app.get("/internal/admin")
def admin():
    # Dummy panel, no real access
    return {"note": "dummy admin endpoint"}

@app.get("/sitemap.xml", response_class=PlainTextResponse)
def sitemap():
    return """<?xml version="1.0"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url><loc>http://127.0.0.1:9400/</loc></url>
  <url><loc>http://127.0.0.1:9400/search</loc></url>
</urlset>"""

@app.get("/debug/error")
def debug_error():
    # FLAW: returns a raw traceback with local file paths
    if MODE == "vulnerable":
        try:
            raise RuntimeError("dummy failure for recon practice")
        except Exception:
            return PlainTextResponse(traceback.format_exc(), status_code=500)
    return JSONResponse(status_code=500, content={"detail": "Internal error"})

@app.get("/health")
def health():
    return {"status": "ok", "version": "1.0-dummy"}
```

Start the service.

```bash
uvicorn recon_target:app --host 127.0.0.1 --port 9400
```

## Safety Requirements

> [!warning+] Own target only
>
> Every request in this lab goes to `127.0.0.1:9400`. Do not enumerate a real website with these steps. Reconnaissance against a system you do not own can be unlawful and is outside the scope of this vault.

- Use dummy pages and dummy data only.
- Keep the target on loopback.
- Do not use a public wordlist or scanner against any external host.
- Stop the service when you finish.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Fetch the root page and save its HTML.
2. Inspect headers with `curl -I`.
3. Fetch `/sitemap.xml` and `/openapi.json`.
4. Read the HTML source for comments and form fields.
5. Request `/debug/error` and record what it reveals.
6. Request `/internal/admin` and note that an undocumented path exists.
7. Build a table mapping each observation to a 2025 category.
8. Switch `MODE` to `secure`, restart, and repeat step 5.
9. Restrict documentation routes and re-run the mapping.

## Commands and Code

Fetch the page and headers.

```bash
curl -s http://127.0.0.1:9400/ > recon-page.html
curl -s -I http://127.0.0.1:9400/
```

Fetch the machine-readable documents.

```bash
curl -s http://127.0.0.1:9400/openapi.json | python3 -m json.tool
curl -s http://127.0.0.1:9400/sitemap.xml
```

Request the error route.

```bash
curl -s -i http://127.0.0.1:9400/debug/error
```

Search the saved HTML for comments and inputs.

```bash
grep -n "<!--\|<input\|<form" recon-page.html
```

This grep command finds HTML comments, input fields, and forms. Each is a source of parameters or hidden paths.

A hardened version of the documentation route disables the generated schema outside development.

```python
# hardening_example.py - disable API docs in production-like mode
from fastapi import FastAPI

app = FastAPI(docs_url=None, redoc_url=None, openapi_url=None)

@app.get("/public")
def public():
    return {"note": "dummy public data"}
```

Passing `None` to `docs_url`, `redoc_url`, and `openapi_url` removes the generated documentation endpoints. If you need documentation for partners, publish it through a separate authenticated channel.

## Expected Output

The following output is illustrative. It shows the shape of what you should observe.

The header inspection shows a server header from the framework, which reveals the technology. The OpenAPI document lists every route, including `/debug/error` and `/internal/admin`. The HTML comment reveals an admin path. The error route returns a traceback containing a local file name and the string `dummy failure for recon practice`.

```text
Traceback (most recent call last):
  File "/home/lab/recon_target.py", line ...
RuntimeError: dummy failure for recon practice
```

After switching to secure mode, the error route returns only a short message.

```json
{"detail":"Internal error"}
```

After disabling documentation, `/openapi.json` returns 404.

## Technical Explanation

Reconnaissance has two forms. Passive reconnaissance uses information that does not require direct interaction with the target, such as public records. Active reconnaissance sends requests to the target and observes replies. This lab is active reconnaissance against a local service.

The verified OWASP Top 10 2025 categories are A01 Broken Access Control, A02 Security Misconfiguration, A03 Software Supply Chain Failures, A04 Cryptographic Failures, A05 Injection, A06 Insecure Design, A07 Authentication Failures, A08 Software or Data Integrity Failures, A09 Security Logging and Alerting Failures, and A10 Mishandling of Exceptional Conditions.

The 2025 release introduced important changes. Server-Side Request Forgery was A10:2021 and is now folded into A01:2025. A07 changed from Identification and Authentication Failures to Authentication Failures. A09 changed from Security Logging and Monitoring Failures to Security Logging and Alerting Failures. A03 expanded the older Vulnerable and Outdated Components category into Software Supply Chain Failures. A10 is new. A02 moved from fifth to second place.

Mapping reconnaissance observations to categories is a reasoning exercise. A verbose traceback is A10 Mishandling of Exceptional Conditions and also A02 Security Misconfiguration. An exposed admin path relates to A01 Broken Access Control when the path lacks authorization. An exposed OpenAPI document is not itself a vulnerability, but it accelerates discovery for A01 and A05 tests. Technology identification supports A03 tests when it reveals an outdated component.

A test plan turns observations into work. State the scope, the target addresses, the permitted techniques, the tools, and the stop conditions. A stop condition might be a limit on request rate or a rule to avoid state-changing requests until approval is granted. Record what you will not test as well as what you will.

## Security Analysis

Information disclosure is not always severe on its own. Its value is that it reduces the effort of an attack. An error trace can reveal a framework version that has a known vulnerability. A comment can reveal a route that developers believed was hidden. An OpenAPI document can give a complete list of parameters to fuzz.

The threat actor is an unauthenticated visitor in most reconnaissance steps. The prerequisite is access to the application. The mechanism is reading responses that the server should have kept minimal. The impact is faster discovery of a real weakness.

Detection of excessive disclosure uses the same techniques as reconnaissance. Review responses in staging. Search source control history for secrets. Check that generated documentation is disabled where it is not needed.

Prevention includes several habits. Return generic error messages to clients and log details server-side. Remove comments that describe internal routes before release. Disable framework documentation in production or protect it with authentication. Keep a current inventory of deployed components so you can respond when a supply chain advisory appears.

Limitations: hiding information is not a security control by itself. A strong application should not rely on attackers failing to find a route. Authorization and validation must still work when the route is known.

Passive sources can add context without touching the target. Public documentation, archived pages, and certificate transparency records may reveal old subdomains or endpoints. In a lab you can simulate this by reading the local project files, but in an authorized engagement you would use only sources permitted by scope. Always write down which sources you used so the client can reproduce your work.

Fingerprinting means identifying the technologies behind a service. Response headers often name the framework. Cookie names, error page layouts, and static file paths also give clues. In this lab the server header points to the framework and the error trace names a Python file. Fingerprinting is not a finding; it guides later tests such as checking whether a component is outdated.

The Web Security Testing Guide organises work into categories such as information gathering, configuration and deployment management testing, identity management testing, authentication testing, authorization testing, session management testing, input validation testing, and error handling testing. Your reconnaissance notes feed all of them. Keeping a single inventory prevents repeated discovery work.

A good deliverable has four parts. First, a scope statement with the exact addresses and the rules of engagement. Second, an inventory of hosts, routes, parameters, and technologies. Third, the test plan that maps observations to categories. Fourth, a list of items you deliberately did not test and why. The fourth part protects both the tester and the owner.

Stop conditions belong in the plan. Agree on a maximum request rate, a list of forbidden actions such as changing production data, and a contact for unexpected discoveries. In this lab the stop condition is simple: everything stays on loopback with dummy data. In a real engagement these rules are written down before the first request.

Category mapping needs care with dates. If you read an older article that calls Server-Side Request Forgery A10, it refers to the 2021 list. In the 2025 list that behavior belongs to A01 Broken Access Control. Record the edition beside every category label in your notes. A finding without an edition is ambiguous and may be challenged during review. The same care applies to the renamed A07 and A09 categories.

## Verification

1. Confirm the openapi document exists in vulnerable mode and disappears after hardening.
2. Confirm the HTML comment reveals `/internal/admin`.
3. Confirm the error route stops returning a traceback in secure mode.
4. Assert the category names in your notes.

```python
# verify_recon.py - confirms hardened disclosure behaviour
import httpx

base = "http://127.0.0.1:9400"
docs = httpx.get(f"{base}/openapi.json")
err = httpx.get(f"{base}/debug/error")
assert err.status_code == 500
assert "Traceback" not in err.text
assert "RuntimeError" not in err.text
print("Secure disclosure assertions passed")
assert docs.status_code == 404
print("Documentation disabled assertion passed")
```

Run the first block with `MODE = "secure"`. The second block requires `docs_url=None` in the application. Note the two separate print lines: if the first passes and the second fails, you hardened errors but left documentation exposed.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `openapi.json` still returns 200 | App not restarted | Stop and restart uvicorn |
| Error route still shows traceback | Wrong module loaded | Confirm `MODE = "secure"` |
| Empty page source | Browser caches the page | Disable cache and reload |
| Grep finds no comment | Comment removed by a framework | Read the raw response with `curl` |
| 404 on root | Wrong port | Use 9400 |

## Cleanup

Stop uvicorn with Ctrl+C. Delete `recon-page.html` if you no longer need it. Deactivate the virtual environment. Restore your VM snapshot if you used one.

## Review Questions

1. Name all ten OWASP Top 10 2025 categories in order.
2. Which 2021 category was folded into A01:2025?
3. What changed in the A07 name between 2021 and 2025?
4. What is the difference between passive and active reconnaissance?
5. Why is an OpenAPI document not automatically a vulnerability?
6. What should a test plan include?
7. Why is hiding information not a substitute for authorization?

## References

- [OWASP Top 10 2025](https://owasp.org/Top10/2025/) — OWASP. 2025 release. Accessed 2026-11-26.
- [OWASP Top 10 2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025 release. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-26.
- [FastAPI Documentation: OpenAPI and docs URLs](https://fastapi.tiangolo.com/tutorial/metadata/) — FastAPI project. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-26.
