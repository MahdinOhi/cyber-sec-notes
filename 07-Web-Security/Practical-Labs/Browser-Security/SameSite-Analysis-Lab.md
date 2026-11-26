---
title: SameSite Analysis Lab
aliases:
  - SameSite Cookie Laboratory
  - Cookie Site Boundary Lab
tags:
  - web-security
  - browser-security
  - cookies
  - csrf
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# SameSite Analysis Lab

> [!info]+ Key idea
>
> The SameSite attribute tells a browser whether to send a cookie on cross-site requests. It is a strong defence against Cross-Site Request Forgery, but it depends on the difference between a site and an origin. In this lab you set cookies with Strict, Lax, and None and observe exactly when the browser sends them.

SameSite is an attribute of an HTTP cookie. A cookie is a small piece of state a server asks the browser to store and send back on later requests. The attribute has three values: `Strict`, `Lax`, and `None`. Read [[SameSite-Cookies-CSRF]], [[Cookie-Attributes]], and [[Browser-Cookie-Behavior-CSRF]] before starting.

## Title

SameSite Analysis Lab: measuring cookie attachment under Strict, Lax, and None across local sites.

## Objective

You will set three cookies from one local site, trigger requests from a different local site, and record which cookies the browser attaches. You will then relate the observations to Cross-Site Request Forgery defence and list known bypass conditions.

## Difficulty

Intermediate. You need basic HTML forms and an understanding of cookies. The lab explains the site boundary carefully.

## Learning Outcomes

After this lab you can:

1. Explain the difference between a site and an origin.
2. State how Strict, Lax, and None differ.
3. Explain why `SameSite=None` requires the `Secure` attribute.
4. Explain why modern browsers default cookies to Lax.
5. Describe how a top-level GET navigation interacts with Lax.
6. Explain what `HttpOnly` and `Secure` add.
7. List two conditions where SameSite does not stop Cross-Site Request Forgery.
8. Explain partitioned cookies at a high level.

## Prerequisites

- Python 3.11+ with FastAPI and uvicorn.
- A modern browser with developer tools and application storage inspection.
- `curl` for raw cookie header inspection.
- A machine where you can open both `http://localhost` and `http://127.0.0.1`.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs two local sites |
| FastAPI | Sets cookies and logs received cookies |
| Browser | Applies SameSite rules and sends or withholds cookies |
| Developer tools | Inspects stored cookies |
| `curl` | Shows raw `Set-Cookie` and `Cookie` headers |

`HttpOnly` is a cookie attribute that blocks JavaScript from reading the cookie. `Secure` is an attribute that limits the cookie to HTTPS connections, with a special trust exception for localhost in many browsers.

## Software Versions

- Python 3.11.8 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- Chrome 120 or newer, or Firefox 121 or newer.

Browser defaults changed over time. Use a current browser and record its version in your notes.

## Lab Architecture

Two local sites are used. Site A is `http://localhost:8900`, which sets cookies and logs requests. Site B is `http://127.0.0.1:8901`, which hosts a page that sends requests to Site A. Because the host strings differ, browsers treat these as cross-site for SameSite purposes even though both addresses are on the same machine.

```mermaid
flowchart LR
  A["Site B page on 127.0.0.1"] --> B["Top level GET form to localhost"]
  A --> C["Cross site fetch to localhost"]
  B --> D["Site A logs attached cookies"]
  C --> D
  D --> E["Compare Strict, Lax, None"]
```

The diagram shows two request shapes. A top-level navigation is a full page load, such as following a link. A `fetch` call is a background request. Lax cookies ride on the navigation but not on the background request. Strict cookies ride on neither when the request is cross-site.

> [!important]+ Site versus origin
>
> An origin is scheme, host, and port. A site is scheme plus registrable domain. Two ports on the same host are different origins but the same site. `localhost` and `127.0.0.1` are different hosts, so browsers treat them as different sites. This distinction is the reason the lab uses two host strings.

## Environment Setup

Activate the virtual environment.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "fastapi>=0.110" "uvicorn>=0.27"
```

Create Site A.

```python
# samesite_site_a.py - sets cookies and logs what the browser sends back
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse, HTMLResponse

app = FastAPI()

@app.get("/set", response_class=HTMLResponse)
def set_cookies():
    r = HTMLResponse("<h1>Site A cookies set</h1><a href='/inspect'>inspect</a>")
    # Three cookies with different SameSite values
    r.set_cookie("lab_strict", "S", samesite="strict", httponly=True, secure=False)
    r.set_cookie("lab_lax", "L", samesite="lax", httponly=True, secure=False)
    r.set_cookie("lab_none", "N", samesite="none", httponly=True, secure=True)
    return r

@app.get("/inspect")
def inspect(request: Request):
    return {"cookie_header": request.headers.get("cookie", "<none>")}

@app.post("/transfer")
def transfer(request: Request):
    # Dummy action that records which cookies arrived
    return {"cookie_header": request.headers.get("cookie", "<none>")}
```

The `/set` route sends three `Set-Cookie` headers. The `/inspect` and `/transfer` routes echo the `Cookie` header so you can see what the browser attached. The `lab_none` cookie uses `secure=True`, which is required when `samesite="none"`.

Create Site B.

```python
# samesite_site_b.py - cross-site page that triggers requests to Site A
from fastapi import FastAPI
from fastapi.responses import HTMLResponse

app = FastAPI()

PAGE = """<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Site B</title></head>
<body>
  <h1>Site B on 127.0.0.1</h1>
  <form id="f" method="post" action="http://localhost:8900/transfer">
    <input type="hidden" name="amount" value="1">
    <button type="submit">Top-level POST to Site A</button>
  </form>
  <button id="fetchBtn">Background fetch to Site A</button>
  <pre id="out"></pre>
  <script>
    document.getElementById("fetchBtn").onclick = async () => {
      const r = await fetch("http://localhost:8900/inspect", { credentials: "include" });
      document.getElementById("out").textContent = await r.text();
    };
  </script>
</body>
</html>"""

@app.get("/")
def index():
    return HTMLResponse(PAGE)
```

This page submits a form and makes a background request. Both carry the browser's cookies for Site A if the SameSite rules allow it.

Start both sites.

```bash
uvicorn samesite_site_a:app --host 127.0.0.1 --port 8900
uvicorn samesite_site_b:app --host 127.0.0.1 --port 8901
```

Open `http://localhost:8900/set` first so the cookies are stored for the `localhost` site. Then open `http://127.0.0.1:8901/`.

## Safety Requirements

> [!warning+] Dummy cookies only
>
> The cookies in this lab hold single letters. Do not set SameSite cookies on a real account, and do not use a browser profile that holds real sessions for localhost.

- Use only dummy cookie values.
- Use a fresh browser profile if possible.
- Do not send these requests to a public host.
- Stop both servers after the lab.
- Take a VM snapshot first if you use one.

## Step-by-Step Procedure

1. Open `http://localhost:8900/set` to store the three cookies.
2. In developer tools, inspect the cookies and record their SameSite and Secure flags.
3. Open `http://localhost:8900/inspect` directly. All three cookies should appear.
4. From Site B, click the background fetch button. Record which cookies appear in the response.
5. From Site B, submit the top-level POST form. Record which cookies appear.
6. Change `lab_lax` to `strict` and repeat steps 4 and 5.
7. Use `curl` to inspect the raw `Set-Cookie` headers.

## Commands and Code

Inspect raw headers.

```bash
curl -s -I http://localhost:8900/set | grep -i set-cookie
```

The reply shows the three attributes. This command does not store cookies, so it is safe for quick inspection.

A corrected server configuration for a session cookie uses all recommended attributes.

```python
# secure_cookie_example.py - a hardened session cookie
from fastapi import FastAPI
from fastapi.responses import JSONResponse

app = FastAPI()

@app.post("/login")
def login():
    r = JSONResponse({"ok": True})
    r.set_cookie(
        "session_id",
        "dummy-value-only",
        httponly=True,   # JavaScript cannot read it
        secure=True,     # HTTPS only, with localhost trust exception
        samesite="lax",  # blocks cross-site background requests
        max_age=1800,    # lifetime in seconds
        path="/",
    )
    return r
```

This example uses `HttpOnly`, `Secure`, `SameSite=Lax`, a path, and a maximum age. For an API that is called only with bearer tokens, cookies may not be needed at all.

## Expected Output

The following output is illustrative. Browser behaviour varies with version and with the trust exception for localhost.

A direct request to `/inspect` from Site A shows all three cookies.

```json
{"cookie_header":"lab_strict=S; lab_lax=L; lab_none=N"}
```

The background fetch from Site B typically shows only the `None` cookie.

```json
{"cookie_header":"lab_none=N"}
```

The top-level POST from Site B typically shows the `Lax` and `None` cookies, because Lax allows top-level navigation.

```json
{"cookie_header":"lab_lax=L; lab_none=N"}
```

If your browser treats the two host strings as same-site, the Strict cookie may also appear. Record that observation rather than forcing it to match. The lesson is to measure the actual browser behaviour.

## Technical Explanation

SameSite is applied by the browser when it decides which cookies to attach to a request. The decision uses the site of the requesting context and the site of the target. A cross-site request comes from a different site.

`Strict` is the strongest setting. The browser sends the cookie only for requests from the same site. This includes navigation from an external link, which means a user clicking a link from another site arrives without their session. That can be inconvenient, so many applications choose Lax.

`Lax` allows the cookie on same-site requests and on top-level cross-site navigations using a safe method such as GET. It does not send the cookie on background requests such as `fetch` or an image load. This blocks the common Cross-Site Request Forgery pattern where a hidden form posts to a site, because a POST navigation is not a safe method under the default Lax rule. Note that a top-level GET form submission is treated more leniently by some browsers, which is why Lax is not a complete defence.

`None` disables the restriction. The browser sends the cookie on cross-site requests. Modern specifications require `Secure` with `None`. A cookie marked `Secure` is sent only over HTTPS, with a trust exception for localhost that many browsers implement to support local development.

Most browsers now default cookies to Lax when no SameSite attribute is present. This changed after earlier abuse of the old default. Because defaults vary with browser and context, set the attribute explicitly.

Cross-site request forgery is an attack where a malicious page causes a victim's browser to send a state-changing request to a site where the victim is logged in. SameSite Lax blocks the background and cross-site POST variants. It does not block all variants. Method override through a query parameter, top-level GET navigation to an endpoint that changes state, and same-site subdomains all remain possible. Token-based CSRF defence is still required.

Partitioned cookies are a newer design also called Chips, for Cookies Having Independent Partitioned State. A partitioned cookie is keyed by the top-level site as well as the server host, so a third-party service gets a separate jar per site. This limits cross-site tracking. This lab does not implement partitioning because browser support and syntax continue to evolve; see the References for current documentation.

## Security Analysis

SameSite is a strong defence against a large class of Cross-Site Request Forgery. A missing or `None` attribute on a session cookie maps to A01 Broken Access Control concerns when combined with state-changing GET or POST routes. It also relates to A02 Security Misconfiguration in the OWASP Top 10 2025 when it is an accidental default.

The threat actor controls a page the victim visits. The prerequisite is a logged-in victim and a state-changing endpoint that relies only on cookies for authentication. The mechanism is a form, a link, or a background request. The impact can be an unauthorized transfer, a settings change, or an account action.

Detection uses browser storage inspection and raw header review. Look for session cookies without SameSite, or with `None` but no `Secure`. Test from a second site as you did here.

Prevention is layered. Set `SameSite=Lax` or `Strict` on session cookies. Add `HttpOnly` and `Secure`. Keep state-changing endpoints on POST, PUT, or DELETE. Add a synchronizer token or origin check as described in the Cross-Site Request Forgery notes of the Common Vulnerabilities chapter. Do not rely on SameSite alone.

Limitations include same-site subdomain attacks, top-level navigation behaviour, and browsers that do not implement the newest rules. Third-party cookie deprecation is also changing how `None` cookies behave. A compromised or vulnerable subdomain on the same registrable domain is still same-site, so its pages can send requests with your Lax cookies. That is why SameSite is a layer and not a complete Cross-Site Request Forgery solution.

A subtle case is the top-level GET form. Under the default Lax behaviour many browsers send the cookie on a top-level cross-site GET navigation, including a form submitted with method GET. If an application changes state through a GET parameter, SameSite will not protect it. The rule is to keep state-changing operations on POST, PUT, PATCH, or DELETE and to reject a GET request that tries to change state. Combine that with a token or an origin check.

Third-party cookie restrictions are changing the value of `SameSite=None`. Some browsers block third-party cookies by default or limit their lifetime. A session that relied on a cross-site cookie may stop working. Partitioned cookies address this by giving each top-level site a separate jar. When designing a new feature, prefer same-site flows and first-party cookies where possible.

## Verification

1. Confirm the direct `/inspect` request shows three cookies.
2. Confirm the background fetch from Site B omits Strict and Lax cookies.
3. Confirm the top-level POST includes the Lax cookie.
4. Inspect raw headers for `Secure` on the `None` cookie.

```python
# verify_samesite.py - checks the Set-Cookie attributes
import httpx

r = httpx.get("http://localhost:8900/set")
values = r.headers.get_list("set-cookie")
strict = next(v for v in values if v.startswith("lab_strict="))
lax = next(v for v in values if v.startswith("lab_lax="))
none = next(v for v in values if v.startswith("lab_none="))
assert "samesite=strict" in strict.lower()
assert "samesite=lax" in lax.lower()
assert "samesite=none" in none.lower()
assert "secure" in none.lower()
print("All SameSite attribute assertions passed")
```

Run `python3 verify_samesite.py`. The expected line is `All SameSite attribute assertions passed`. Browser attachment behaviour must be checked manually.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No cookies stored | Opened Site A over `127.0.0.1` not `localhost` | Use the exact host `localhost` for Site A |
| None cookie rejected | `Secure` missing | Add `secure=True` |
| Strict cookie appears cross-site | Browser treats hosts as same-site | Record the behaviour; try a different host pair |
| Cookie not sent at all | Browser blocks third-party cookies | Allow local cookies for the profile |
| Header list empty | `curl` does not store cookies | Inspect in the browser instead |

## Cleanup

Stop both uvicorn processes with Ctrl+C. Clear cookies for `localhost` and `127.0.0.1` in your browser profile. Deactivate the virtual environment. Restore your VM snapshot if you used one.

## Review Questions

1. Give one sentence each for Strict, Lax, and None.
2. Why do ports not change the site of a document?
3. Why must `SameSite=None` be paired with `Secure`?
4. What does `HttpOnly` protect against?
5. Why is Lax a partial rather than complete CSRF defence?
6. What does a partitioned cookie do?
7. Why should you set SameSite explicitly instead of relying on the default?

## References

- [MDN Web Docs: SameSite cookie attribute](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — Mozilla. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [RFC 6265bis: Cookies HTTP State Management Mechanism](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis) — IETF. Accessed 2026-11-26.
- [Google Developers: SameSite Cookies Explained](https://web.dev/articles/samesite-cookies-explained) — Google. Accessed 2026-11-26.
- [FastAPI Documentation: Response Cookies](https://fastapi.tiangolo.com/advanced/response-cookies/) — FastAPI project. Accessed 2026-11-26.
- [Chrome Developers: CHIPS partitioned cookies](https://developer.chrome.com/docs/privacy-sandbox/chips/) — Google Chrome Developers. Accessed 2026-11-26.
