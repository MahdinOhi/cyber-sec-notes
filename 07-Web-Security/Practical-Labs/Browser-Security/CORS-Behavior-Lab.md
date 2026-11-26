---
title: CORS Behavior Lab
aliases:
  - Browser CORS Behavior Laboratory
  - Preflight and Origin Behavior Lab
tags:
  - web-security
  - browser-security
  - cors
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# CORS Behavior Lab

> [!info]+ Key idea
>
> The browser decides whether JavaScript may read a cross-origin response. That decision depends on the request shape, the `Origin` header, and the response headers. In this lab you observe simple requests, preflight requests, credentialed requests, and unsafe origin reflection on pages you own.

This lab examines Cross-Origin Resource Sharing, shortened to CORS, from the browser side. The companion API lab in the API Security section examines server configuration. Here you focus on what the browser does. An origin is the scheme, host, and port of a document. Read [[CORS-Preflight-Requests]], [[CORS-Simple-Requests]], and [[Origin-Reflection-and-Null-Origin]] first.

## Title

CORS Behavior Lab: observing simple requests, preflight, credentials, and origin reflection across local origins.

## Objective

You will serve one API and two pages on different local ports. You will send requests that trigger and avoid preflight, include credentials, and test a server that reflects any origin. You will explain which requests reach the server and which responses the browser exposes to JavaScript.

## Difficulty

Intermediate. You need basic JavaScript `fetch` and the ability to read browser developer tools.

## Learning Outcomes

After this lab you can:

1. Define a simple request and list the conditions that make it simple.
2. Explain when a browser sends an `OPTIONS` preflight request.
3. Describe the role of `Access-Control-Request-Method` and `Access-Control-Request-Headers`.
4. Explain why credentials require an explicit origin.
5. Explain the risk of reflecting an arbitrary origin.
6. Explain what a `null` origin is and why allowlisting it is dangerous.
7. Distinguish a request being sent from a response being readable.
8. Use developer tools to verify each decision.

## Prerequisites

- Python 3.11+ with FastAPI and uvicorn.
- A modern browser with developer tools.
- `curl` for raw header inspection.
- A local machine with ports 8800, 8801, and 8802 free.
- Reading of [[Same-Origin-Policy-Overview]] is recommended.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the API and page servers |
| FastAPI | Sets CORS response headers in different modes |
| Browser | Enforces Same-Origin Policy and CORS |
| Developer tools | Shows the `Origin` and preflight exchange |
| `curl` | Shows raw headers without browser enforcement |

`fetch` is a browser JavaScript interface for making HTTP requests. Preflight is a preliminary `OPTIONS` request the browser sends before a request it considers non-simple.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- Chrome 120 or newer, or Firefox 121 or newer.
- curl 8.5 or newer.

## Lab Architecture

The API on port 8800 has three modes selected by a path prefix. Two pages on ports 8801 and 8802 call the API. Because ports differ, each page is a distinct origin.

```mermaid
flowchart TD
  A["Page JavaScript calls fetch"] --> B{"Simple request"}
  B -- yes --> C["Send request with Origin header"]
  B -- no --> D["Send OPTIONS preflight first"]
  D --> E{"Server approves"}
  E -- yes --> C
  E -- no --> F["No real request sent"]
  C --> G{"Response grants origin"}
  G -- yes --> H["JavaScript reads body"]
  G -- no --> I["Browser hides body from JavaScript"]
```

The diagram shows two separate decisions. Preflight decides whether the real request may be sent. The response header decides whether the result may be read. A request can be sent while its response is still hidden.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
```

Create the API file.

```python
# cors_behavior_api.py - local API with three response policies
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse, Response

app = FastAPI()

TRUSTED = "http://localhost:8801"

@app.get("/strict/simple")
def strict_simple(request: Request):
    r = JSONResponse({"mode": "strict", "value": "dummy strict data"})
    if request.headers.get("origin") == TRUSTED:
        r.headers["Access-Control-Allow-Origin"] = TRUSTED
        r.headers["Vary"] = "Origin"
    return r

@app.get("/strict/custom")
def strict_custom(request: Request):
    r = JSONResponse({"mode": "strict", "value": "dummy strict data"})
    origin = request.headers.get("origin", "")
    if origin == TRUSTED:
        r.headers["Access-Control-Allow-Origin"] = origin
        r.headers["Access-Control-Allow-Headers"] = "X-Lab-Header"
        r.headers["Access-Control-Allow-Methods"] = "GET, OPTIONS"
        r.headers["Vary"] = "Origin"
    return r

@app.options("/strict/custom")
def strict_preflight(request: Request):
    origin = request.headers.get("origin", "")
    # FIX: respond to preflight only for the trusted origin
    if origin != TRUSTED:
        return Response(status_code=403)
    return Response(
        status_code=204,
        headers={
            "Access-Control-Allow-Origin": origin,
            "Access-Control-Allow-Headers": "X-Lab-Header",
            "Access-Control-Allow-Methods": "GET, OPTIONS",
            "Vary": "Origin",
        },
    )

@app.get("/reflect/simple")
def reflect_simple(request: Request):
    # FLAW: reflect any origin, which grants every site read access
    origin = request.headers.get("origin", "")
    r = JSONResponse({"mode": "reflect", "value": "dummy sensitive-ish data"})
    if origin:
        r.headers["Access-Control-Allow-Origin"] = origin
        r.headers["Access-Control-Allow-Credentials"] = "true"
        r.headers["Vary"] = "Origin"
    return r

@app.get("/wildcard/simple")
def wildcard_simple():
    # FLAW for credentialed pages: wildcard origin
    r = JSONResponse({"mode": "wildcard", "value": "dummy data"})
    r.headers["Access-Control-Allow-Origin"] = "*"
    return r
```

The strict routes grant only the trusted origin. The reflect route copies whatever origin the caller sends, which is unsafe. The wildcard route uses `*` and cannot be combined with credentials in a browser.

Create a page that calls all three. Save as `client.html`.

```html
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>CORS Behavior Client</title></head>
<body>
  <h1>CORS behavior client</h1>
  <button id="simple">Simple GET</button>
  <button id="custom">Custom header GET (preflight)</button>
  <button id="reflect">Reflecting API</button>
  <button id="wildcard">Wildcard API with credentials</button>
  <pre id="out"></pre>
  <script>
    const out = document.getElementById("out");
    async function call(url, options, label) {
      try {
        const r = await fetch(url, options);
        out.textContent += label + " status " + r.status + " body " + await r.text() + "\n";
      } catch (e) {
        out.textContent += label + " blocked: " + e.message + "\n";
      }
    }
    document.getElementById("simple").onclick = () =>
      call("http://localhost:8800/strict/simple", {}, "simple");
    document.getElementById("custom").onclick = () =>
      call("http://localhost:8800/strict/custom", { headers: { "X-Lab-Header": "1" } }, "custom");
    document.getElementById("reflect").onclick = () =>
      call("http://localhost:8800/reflect/simple", { credentials: "include" }, "reflect");
    document.getElementById("wildcard").onclick = () =>
      call("http://localhost:8800/wildcard/simple", { credentials: "include" }, "wildcard");
  </script>
</body>
</html>
```

Serve the page from both 8801 and 8802 so you have a trusted and an untrusted origin.

```bash
python3 -m http.server 8801 --bind 127.0.0.1
python3 -m http.server 8802 --bind 127.0.0.1
```

Start the API.

```bash
uvicorn cors_behavior_api:app --host 127.0.0.1 --port 8800
```

## Safety Requirements

> [!warning+] Local origins only
>
> All origins are localhost on your machine. Do not send crafted origin headers to a public API. Do not store real cookies in the browser profile used for this lab.

- Use dummy values only.
- Keep ports local and stop all three servers afterwards.
- Use a fresh browser profile if you want to avoid real cookies being sent to localhost.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Open `http://localhost:8801/client.html`. Click each button and record the output.
2. Open `http://localhost:8802/client.html`. Repeat and compare.
3. In developer tools, open the Network tab and click the custom-header button. Observe the `OPTIONS` request and its headers.
4. Use `curl` to send the same preflight from the untrusted origin and observe the 403.
5. Note that the reflecting endpoint allows the untrusted origin to read data.
6. Note that the wildcard endpoint is rejected when credentials are included.
7. Explain each result using the concepts in the Technical Explanation.

## Commands and Code

Send a raw preflight request.

```bash
curl -s -i -X OPTIONS \
  -H "Origin: http://localhost:8802" \
  -H "Access-Control-Request-Method: GET" \
  -H "Access-Control-Request-Headers: x-lab-header" \
  http://127.0.0.1:8800/strict/custom
```

This request simulates a browser asking permission from the untrusted origin. The server returns 403 because the origin is not trusted.

Send a raw request to the reflecting endpoint.

```bash
curl -s -i -H "Origin: http://localhost:8802" \
  http://127.0.0.1:8800/reflect/simple
```

The reply echoes the untrusted origin in `Access-Control-Allow-Origin`, so a browser would allow that page to read the body.

## Expected Output

The following output is illustrative. Browser messages vary between versions.

From the trusted page, all four buttons return a body. The custom-header button shows two entries in the Network tab: an `OPTIONS` reply with status 204, then the `GET` reply with status 200.

From the untrusted page, the simple button shows a CORS block, because the strict route does not grant that origin. The custom button shows a failed preflight. The reflect button succeeds, which demonstrates why reflecting arbitrary origins is dangerous. The wildcard button with credentials shows an error because the specification forbids wildcard with credentials.

The raw preflight from the untrusted origin returns status 403 with no allow headers.

## Technical Explanation

The Same-Origin Policy blocks a page from reading a response from another origin. CORS is the server-side opt-in that permits it. The browser adds an `Origin` header to cross-origin requests. The server replies with `Access-Control-Allow-Origin` if it wants that origin to read the response.

A simple request uses GET, HEAD, or POST and only a small set of safe headers such as `Accept` and `Content-Type` with certain values. A request that sets a custom header such as `X-Lab-Header`, or uses a method such as PUT or DELETE, is not simple. The browser sends a preflight `OPTIONS` request first. The preflight includes the intended method in `Access-Control-Request-Method` and the intended headers in `Access-Control-Request-Headers`. The server responds with what it allows. Only then does the browser send the real request.

Preflight exists because a state-changing cross-origin request might otherwise be sent to a server that never agreed to it. The browser refuses to send the real request when preflight fails. This is different from a simple request, which is sent anyway; only the response is hidden.

Credentials are cookies, HTTP authentication values, and client certificates. A browser sends them cross-origin only when the page requests `credentials: "include"` and the server replies with `Access-Control-Allow-Credentials: true`. When credentials are present, the allowed origin must be explicit. The literal `*` is not permitted. Echoing a checked origin is the correct pattern.

Reflecting every origin is dangerous because it grants every site read access to credentialed responses. An attacker page can then call the API and read the victim's data. The server still receives a valid cookie from the browser, so application-level authentication succeeds. This is why an allowlist must be explicit.

A `null` origin appears in special cases such as sandboxed documents or local files. Allowlisting `null` is dangerous because conditions under which a page receives it can be created by an attacker. Treat it as untrusted.

## Security Analysis

A bad CORS decision is a client-side data exposure problem. It maps to A02 Security Misconfiguration in the OWASP Top 10 2025. It can also enable attacks that lead to A01 Broken Access Control findings, because the server believes the request is legitimate.

The threat actor controls a page the victim visits. The prerequisite is that the victim's browser holds credentials for the API. The mechanism is a `fetch` call. The impact is reading authenticated data across origins.

Detection includes checking response headers for arbitrary reflection, wildcard with credentials, and `null` origins in the allowlist. Browser testing from two origins, as you did here, is the most reliable method. Code review should find any place where an origin header is copied into a response without a comparison.

Prevention is an explicit allowlist, narrow methods and headers, and `Vary: Origin` when reflecting a checked origin. Avoid credentials when a bearer token in memory will do. Do not treat CORS as authorization. Combine it with the server-side controls in [[API-CORS-Lab]].

Limitations: CORS is enforced only by browsers. Non-browser clients ignore it. It also does not stop a request from reaching the server, so state-changing endpoints need CSRF defences as described in the Common Vulnerabilities chapter.

A wildcard origin without credentials is acceptable for a public read-only endpoint. The danger appears when the response is user-specific or credentialed. In the lab the wildcard route returns dummy data, so it is safe. In a real service that route would let any site read whatever the response contains. Review each route for the sensitivity of its data before choosing a source expression.

Caching interacts with CORS in a subtle way. A shared proxy may cache a response that includes an allow-origin value. If the response does not carry `Vary: Origin`, the proxy could serve a response approved for one origin to a different origin. Adding `Vary: Origin` tells caches to keep separate variants. You saw that header in the strict routes of this lab. It is a small addition that prevents a serious cross-site leak.

The `null` origin deserves a final note. A sandboxed iframe without `allow-same-origin`, a document loaded from a local file, or a data address can produce `Origin: null`. An allowlist that includes the string `null` grants access to all of those contexts. Treat it as untrusted. If an application genuinely needs such access, prefer a different mechanism such as a signed message channel rather than widening the CORS policy.

## Verification

1. From port 8801, confirm the strict simple request returns a body.
2. From port 8802, confirm the strict simple request is blocked in the console.
3. In the Network tab, confirm the custom header request produces an `OPTIONS` then a `GET`.
4. Confirm the reflecting endpoint allows port 8802 to read data, proving the flaw.
5. Confirm the wildcard endpoint fails with credentials.

```python
# verify_cors_behavior.py - raw header checks for the three policies
import httpx

base = "http://127.0.0.1:8800"
trusted = {"Origin": "http://localhost:8801"}
foreign = {"Origin": "http://localhost:8802"}

s = httpx.get(f"{base}/strict/simple", headers=trusted)
assert s.headers.get("access-control-allow-origin") == "http://localhost:8801"
f = httpx.get(f"{base}/strict/simple", headers=foreign)
assert "access-control-allow-origin" not in f.headers
r = httpx.get(f"{base}/reflect/simple", headers=foreign)
assert r.headers.get("access-control-allow-origin") == "http://localhost:8802"
print("All CORS behavior assertions passed")
```

Run `python3 verify_cors_behavior.py`. The expected line is `All CORS behavior assertions passed`. Note that `httpx` shows raw headers and does not enforce the browser policy, so you must still check the browser console.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| All requests blocked from trusted page | Origin string mismatch | Use exactly `http://localhost:8801` |
| No preflight seen | Header name is considered simple | Use a custom header such as `X-Lab-Header` |
| Preflight returns 403 | Origin not in allowlist | Open the page on port 8801 |
| Credentials error with wildcard | Expected browser rejection | Echo an explicit origin instead |
| Page shows cached old result | Browser cache | Disable cache in developer tools |

## Cleanup

Stop the API and both page servers with Ctrl+C. Deactivate the virtual environment. Clear the browser cache for localhost. Restore your VM snapshot if you used one.

## Review Questions

1. What three parts make up an origin?
2. List two conditions that make a request simple.
3. Why does a browser send a preflight request?
4. What do the two `Access-Control-Request-*` headers contain?
5. Why can wildcard origin not be used with credentials?
6. Why is reflecting any origin unsafe?
7. Why is allowing `null` origin dangerous?

## References

- [MDN Web Docs: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) — Mozilla. Accessed 2026-11-26.
- [MDN Web Docs: Preflight request](https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request) — Mozilla. Accessed 2026-11-26.
- [W3C: Cross-Origin Resource Sharing Standard](https://www.w3.org/TR/cors/) — W3C. Accessed 2026-11-26.
- [OWASP Cross-Origin Resource Sharing Misconfiguration Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Origin_Resource_Sharing_Misconfiguration_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6454: The Web Origin Concept](https://www.rfc-editor.org/rfc/rfc6454) — IETF. Accessed 2026-11-26.
- [FastAPI Documentation: CORS Middleware](https://fastapi.tiangolo.com/tutorial/cors/) — FastAPI project. Accessed 2026-11-26.
