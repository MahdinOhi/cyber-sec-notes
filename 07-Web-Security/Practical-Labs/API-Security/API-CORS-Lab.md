---
title: API CORS Lab
aliases:
  - REST CORS Configuration Lab
  - Cross Origin API Policy Lab
tags:
  - web-security
  - api-security
  - cors
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API CORS Lab

> [!info]+ Key idea
>
> Cross-Origin Resource Sharing (CORS) is a browser rule that decides which websites may read an API's responses. A wildcard policy on a credentialed API lets any site read user data. In this lab you configure a local API two ways and watch the browser allow or block a cross-origin read.

CORS is a mechanism defined by the World Wide Web Consortium (W3C). It lets a server say which origins may use its resources from a browser. An origin is the combination of scheme, host, and port, for example `http://localhost:8401`. Read [[CORS-Overview]], [[Access-Control-Allow-Origin]], and [[Secure-CORS-Configuration]] before starting.

## Title

API CORS Lab: comparing wildcard and allowlist cross-origin policies on a local REST API.

## Objective

You will run one local API and one local web page on different ports. You will configure the API with a permissive policy, observe that the page can read data, then switch to an allowlist and observe that an untrusted page is blocked. You will explain what the browser enforces and what it does not.

## Difficulty

Intermediate. You need basic Hypertext Transfer Protocol (HTTP) knowledge and a browser. The lab explains preflight requests in detail.

## Learning Outcomes

After this lab you can:

1. Define an origin and explain the Same-Origin Policy.
2. Explain what `Access-Control-Allow-Origin` controls.
3. Explain why wildcard origin cannot be combined with credentials.
4. Describe a preflight `OPTIONS` request and list the headers it uses.
5. Configure an origin allowlist in FastAPI.
6. Use `Vary: Origin` correctly with a dynamic allowlist.
7. Explain that CORS protects browsers, not servers or non-browser clients.
8. Test a cross-origin read from a page you own.

## Prerequisites

- Python 3.11+ with FastAPI and uvicorn installed.
- A modern browser with developer tools.
- `curl` for raw header inspection.
- Two free local ports, 8400 and 8401.
- Reading of [[Same-Origin-Policy-Overview]] is recommended.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs both local servers |
| FastAPI and CORSMiddleware | Sets cross-origin response headers |
| `curl` | Inspects raw headers and preflight replies |
| Browser | Enforces the CORS rules you configure |
| Browser developer tools | Shows console errors and network headers |

Same-Origin Policy is a browser security rule that blocks a page from reading responses from a different origin unless the response grants permission. CORS is the permission mechanism that relaxes that rule in a controlled way.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- Chrome 120 or newer, or Firefox 121 or newer.
- curl 8.5 or newer.

## Lab Architecture

The API listens on `http://localhost:8400`. Two pages listen on `http://localhost:8401` and `http://localhost:8402`. Because the port differs, each page has a different origin from the API. The browser sends the page's origin in an `Origin` header, and the API replies with an `Access-Control-Allow-Origin` header.

```mermaid
flowchart LR
  T["Trusted page on port 8401"] --> A["API on port 8400"]
  U["Untrusted page on port 8402"] --> A
  A --> H{"Allow origin list"}
  H -- trusted --> P["Browser allows response read"]
  H -- untrusted --> B["Browser blocks response read"]
```

The diagram shows that the server makes a policy decision and the browser enforces it. Both pages can send a request, but only the trusted one can read the response. A blocked request still reaches the server, which is why CORS is not an authorization control.

## Environment Setup

1. Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
```

2. Create the API file with a mode switch between a vulnerable and a secure policy. You will edit the constant to change behaviour.

```python
# cors_api.py - local API with switchable CORS policy
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

MODE = "vulnerable"  # change to "secure" for the second half

if MODE == "vulnerable":
    # FLAW: any origin may read responses, and credentials are allowed
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["*"],
        allow_credentials=True,
        allow_methods=["*"],
        allow_headers=["*"],
    )
else:
    # FIX: explicit allowlist and explicit methods and headers
    app.add_middleware(
        CORSMiddleware,
        allow_origins=["http://localhost:8401"],
        allow_credentials=True,
        allow_methods=["GET", "POST"],
        allow_headers=["Content-Type", "Authorization"],
    )

@app.get("/profile")
def profile():
    # Dummy record only
    return {"user": "alice", "email": "alice@example.test", "balance": 42}
```

The vulnerable configuration uses a wildcard origin with credentials. Most browsers reject that combination, so the practical effect depends on the exact header mix. The secure configuration names one origin, two methods, and two headers. `allow_credentials` permits the browser to include cookies or authorization headers in a cross-origin request.

3. Create two simple pages. Save this as `trusted.html`.

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Trusted CORS Test Page</title></head>
<body>
  <h1>Trusted page on port 8401</h1>
  <button id="load">Read API profile</button>
  <pre id="out"></pre>
  <script>
    document.getElementById("load").addEventListener("click", async () => {
      const r = await fetch("http://localhost:8400/profile", { credentials: "include" });
      document.getElementById("out").textContent = JSON.stringify(await r.json(), null, 2);
    });
  </script>
</body>
</html>
```

This page uses `fetch` to call the API. The `credentials: "include"` option tells the browser to send cookies if any exist. Save a second copy as `untrusted.html` with the heading changed to `Untrusted page on port 8402`.

4. Serve the pages with Python's built-in HTTP server.

```bash
python3 -m http.server 8401 --directory ~/websec-lab/rest-api
python3 -m http.server 8402 --directory ~/websec-lab/rest-api
```

The `--directory` flag sets the folder served. Both servers are bound to all local interfaces by default, so keep them on a machine you control. For stricter isolation use `--bind 127.0.0.1`.

## Safety Requirements

> [!warning+] Local origins only
>
> All origins in this lab are `localhost` on your own machine. Do not configure a real API with a wildcard origin, and never test against a site you do not own.

- Use the reserved test domain `example.test` in the dummy record.
- Keep pages and API on localhost.
- Do not store real cookies or tokens in the browser profile used for this lab.
- Stop all three servers after the lab.
- Take a VM snapshot first if you use a virtual machine.

## Step-by-Step Procedure

1. Start the API in vulnerable mode on port 8400.
2. Start both page servers on 8401 and 8402.
3. Open `http://localhost:8401/trusted.html` and click the button. Record the result.
4. Open `http://localhost:8402/untrusted.html` and click. Record the result.
5. Use browser developer tools to inspect the `Origin` and `Access-Control-Allow-Origin` headers.
6. Send a manual preflight request with `curl`.
7. Change `MODE` to `secure`, restart the API, and repeat steps 3 to 6.
8. Explain which requests were blocked and why.

## Commands and Code

Start the API.

```bash
uvicorn cors_api:app --host 127.0.0.1 --port 8400
```

Inspect a simple request with an explicit origin header.

```bash
curl -s -i -H "Origin: http://localhost:8402" http://127.0.0.1:8400/profile
```

Inspect a preflight request. A preflight is an `OPTIONS` request the browser sends before a request that uses certain methods or headers.

```bash
curl -s -i -X OPTIONS \
  -H "Origin: http://localhost:8402" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: content-type" \
  http://127.0.0.1:8400/profile
```

The `Access-Control-Request-Method` header names the method the page wants to use. The `Access-Control-Request-Headers` header lists the non-simple headers it wants to send. The server should reply with the allowed origin, methods, and headers.

A robust server sets `Vary: Origin` when it reflects an origin from a list. The `Vary` header tells caches that the response differs by origin, so a response approved for one site is not reused for another.

```python
# vary_example.py - how an explicit allowlist sets Vary correctly
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()
ALLOWED = {"http://localhost:8401"}

@app.get("/data")
def data(request: Request):
    origin = request.headers.get("origin", "")
    response = JSONResponse({"ok": True})
    if origin in ALLOWED:
        response.headers["Access-Control-Allow-Origin"] = origin
        response.headers["Vary"] = "Origin"
    return response
```

This snippet shows the underlying header logic that middleware performs for you. Setting `Vary: Origin` prevents a cache from serving a response with one site's permission to a different site.

## Expected Output

The following output is illustrative. Actual browser behaviour varies with the exact header combination, so focus on the pattern.

In vulnerable mode, a raw `curl` reply typically shows a wildcard.

```http
HTTP/1.1 200 OK
access-control-allow-origin: *
```

In secure mode, a request from the trusted origin shows that origin echoed back.

```http
HTTP/1.1 200 OK
access-control-allow-origin: http://localhost:8401
vary: Origin
```

A request from the untrusted origin in secure mode has no `Access-Control-Allow-Origin` header. The browser console shows a message similar to a CORS policy block. The request may still appear in the Network tab, because the server received it; the browser simply refused to expose the response to the page.

## Technical Explanation

The Same-Origin Policy is the browser's default rule. A document from one origin cannot read a response from another origin. This prevents a malicious page from reading your email or bank data using your cookies. CORS is a controlled exception. A server opts in by sending `Access-Control-Allow-Origin`.

An origin is a triple: scheme, host, and port. `http://localhost:8400` and `http://localhost:8401` are different origins because the port differs. `http` and `https` are different schemes, so they are different origins even on the same host.

A simple request uses a safe method such as GET or POST with only simple headers. A request that sets a custom header such as `Authorization`, or uses a method such as PUT or DELETE, triggers preflight. The browser first sends `OPTIONS` with the intended method and headers. If the server approves, the browser sends the real request. Preflight exists so a page cannot cause side effects on a server that has not opted in.

Credentials include cookies and HTTP authentication. A browser will not send credentials on a cross-origin request unless the page requests it and the server replies with `Access-Control-Allow-Credentials: true`. The specification forbids the literal wildcard `*` when credentials are used. The server must echo a specific origin instead. That restriction exists because a wildcard plus credentials would let any site read authenticated data.

CORS protects browser users. It does not protect the server from a script, `curl`, or a mobile application, because those clients do not enforce it. Any authorization or rate limit must still exist at the server. This is why CORS is a browser policy, not an access control mechanism.

Another subtlety is the difference between a blocked read and a blocked send. For simple requests, the browser sends the request to the server and only blocks the response from reaching JavaScript. The server may still perform a side effect such as writing a record. That is why state-changing routes need CSRF defences even when CORS looks strict. The related controls are described in the Cross-Site Request Forgery notes of the Common Vulnerabilities chapter.

A dynamic allowlist also needs care with caching. If a shared cache stores a response that contains `Access-Control-Allow-Origin` for one origin, and the `Vary: Origin` header is missing, the same response may be served to a different origin. Adding `Vary: Origin` tells the cache to keep separate copies for each origin value. FastAPI's middleware adds this header when you configure an explicit origin list, but you should verify it in the raw response as you did in this lab.

## Security Analysis

A permissive CORS policy is a client-side data exposure risk. It maps to A02 Security Misconfiguration in the OWASP Top 10 2025 when it comes from a bad default. It can also enable cross-site data theft that involves A01 Broken Access Control. The older browser attack family is covered in [[CORS-Behavior-Lab]].

The threat actor controls a web page the victim visits. The prerequisite is that the victim's browser holds a credential for the API, such as a cookie. The mechanism is a `fetch` call from the attacker's page. The impact is reading authenticated responses, which can include personal data.

Detection starts with header review. Send a request with a foreign `Origin` and inspect the reply. A wildcard with credentials is a strong signal of a problem. Reflecting any origin without a check is another. Automated scanners can check headers but may not understand which origins are legitimate.

Prevention is an explicit allowlist. List only the origins that need browser access. Keep the method and header lists narrow. Add `Vary: Origin` when you reflect an origin. Avoid `allow_credentials` when the API uses bearer tokens in JavaScript, because a token in memory does not need cookie credentials. Do not use CORS as a substitute for authorization.

Limitations: the wildcard without credentials is fine for a public read-only API with no user data. The problem arises when the response is user-specific or credentialed. Also note that DNS rebinding and browser plugin behaviour are outside this lab.

## Verification

1. In secure mode, confirm the browser console shows a CORS block for port 8402.
2. Confirm the trusted page on port 8401 prints the dummy profile.
3. Confirm the secure reply for an allowed origin contains an exact origin, not `*`.
4. Run an assertion script on raw headers.

```python
# verify_cors.py - checks the policy returned by the local API
import httpx

base = "http://127.0.0.1:8400"
trusted = {"Origin": "http://localhost:8401"}
foreign = {"Origin": "http://localhost:8402"}

r = httpx.get(f"{base}/profile", headers=trusted)
assert r.headers.get("access-control-allow-origin") == "http://localhost:8401"
assert "vary" in r.headers

f = httpx.get(f"{base}/profile", headers=foreign)
assert "access-control-allow-origin" not in f.headers
print("All CORS assertions passed")
```

Run `python3 verify_cors.py`. The expected line is `All CORS assertions passed`. If it fails, confirm that FastAPI restarted after you changed `MODE`.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Blocked even on trusted page | Origin string mismatch | Use exactly `http://localhost:8401`, no trailing slash |
| Wildcard still appears | Old process still running | Restart uvicorn after editing `MODE` |
| Credentials error in console | Wildcard with credentials | Echo a specific origin instead |
| Preflight returns 405 | OPTIONS not handled | CORSMiddleware handles it only when added before routes |
| Page shows `null` origin | Opened from `file://` | Use the HTTP page servers |

## Cleanup

Stop the API and both page servers with Ctrl+C. Deactivate the virtual environment. No database files were created. Clear the browser cache for localhost if you changed policies repeatedly. Restore your VM snapshot if you used one.

## Review Questions

1. What three parts make up an origin?
2. Why does a browser send a preflight request?
3. Why can `Access-Control-Allow-Origin: *` not be used with credentials?
4. Does CORS stop `curl` from reading a response? Explain.
5. What does the `Vary: Origin` header prevent?
6. Which OWASP Top 10 2025 category fits a misconfigured CORS policy?
7. Why must authorization still exist at the server?

## References

- [MDN Web Docs: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — Mozilla. Accessed 2026-11-26.
- [W3C: Cross-Origin Resource Sharing Standard](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Origin_Resource_Sharing_Misconfiguration_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [FastAPI Documentation: CORS Middleware](https://fastapi.tiangolo.com/tutorial/cors/) — FastAPI project. Accessed 2026-11-26.
- [RFC 6454: The Web Origin Concept](https://www.rfc-editor.org/rfc/rfc6454) — IETF. Accessed 2026-11-26.
- [OWASP Top 10 2025: A02 Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) — OWASP. 2025 release. Accessed 2026-11-26.
- [MDN Web Docs: Vary header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Vary) — Mozilla. Accessed 2026-11-26.
