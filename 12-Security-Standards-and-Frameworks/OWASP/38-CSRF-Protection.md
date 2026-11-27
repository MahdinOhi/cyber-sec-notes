---
title: CSRF Protection
module: Security Standards and Frameworks
category: Practice and Labs
difficulty: Intermediate
tags:
  - owasp
  - csrf
  - browser-security
  - secure-code
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
  - https://owasp.org/www-community/attacks/csrf
---

# CSRF Protection

> [!info]+ Key idea
>
> Cross-site request forgery makes a browser send a state-changing request with the victim's cookies. The defence is to require a value that the attacker cannot read or guess.

## Introduction

A browser attaches cookies to requests based on the destination domain, not on who initiated the request. This is useful for normal browsing. It is also the root of cross-site request forgery (CSRF).

Suppose a user is logged in to a local banking application. The user then visits another page. That page can cause the browser to send a request to the banking application, and the browser will include the session cookie. If the banking application acts on the request without additional proof of intent, the action happens as if the user performed it.

> [!important]+ CSRF is a confused-deputy problem
>
> The application trusts the browser, and the browser acts on instructions from a page the user visited. The attacker never sees the cookie. This is why checking the cookie is not enough.

## Conditions Required for CSRF

A CSRF attack needs three conditions.

1. A state-changing action exists on the target application.
2. The application uses ambient credentials, such as a session cookie, to identify the user.
3. The attacker can predict or cause the request, including all required parameters.

If any condition fails, the attack is harder. A purely read-only endpoint is not a CSRF target. An application that requires a secret token in every state-changing request fails condition three. An application that uses a bearer token held in JavaScript memory does not send credentials automatically, though it has other risks.

## Common Misconceptions

- Checking the `Referer` header is not robust. Browsers and privacy tools may strip it, and some flows legitimately omit it.
- Using POST instead of GET reduces exposure but does not fix CSRF. A cross-site page can submit a form with POST.
- CORS does not prevent CSRF. Cross-origin resource sharing controls what a script can read, not what a browser can send. A simple form submission is not subject to a preflight.
- `SameSite` cookies help a lot but are not a complete defence in every flow. They should be combined with a token.
- A custom header alone works only if the attacker cannot send it. Browsers do block custom headers on simple cross-origin requests, but CORS misconfiguration can change that.

## Defence Strategies

### Synchronizer Token Pattern

The server generates a random token per session. It stores the token in the session and places it in the form or a response header. On a state-changing request, the server compares the submitted token with the stored token. An attacker page cannot read the token because of the same-origin policy.

This is the most widely used defence for server-rendered applications.

### Double-Submit Cookie

The server sets a random value in a cookie and requires the same value in a request header or body. The server compares the two. This avoids server-side token storage. It needs careful cookie scope and HTTPS, and it is weaker if an attacker can set a cookie for the target domain.

### Origin and Header Checks

A server can check the `Origin` or `Sec-Fetch-Site` header on state-changing requests. This is useful as an additional layer. Do not rely on it alone, because some legitimate clients omit these headers.

### User Interaction for Sensitive Actions

For high-risk actions such as changing an email address or transferring funds, require the current password or a second factor again. This is called re-authentication. It limits the impact of a CSRF flaw even if a token is missing.

```mermaid
flowchart TD
  A["User requests form"] --> B["Server creates random token"]
  B --> C["Token stored in session"]
  C --> D["Token placed in form"]
  D --> E["User submits form with token"]
  E --> F{"Token matches session?"}
  F -->|no| G["Reject request"]
  F -->|yes| H["Perform state change"]
  I["Attacker page sends request without token"] --> G
```

The diagram shows the token flow. The attacker can cause a request but cannot include the correct token. The server rejects it before performing the action.

## Vulnerable Implementation

Purpose: demonstrate a state-changing endpoint with no CSRF defence.
Prerequisites: Python 3.9 or later. Dependencies: Flask. Installation: `pip install flask` in a virtual environment.
Security considerations: run only on loopback with synthetic data.

```python
from flask import Flask, request

app = Flask(__name__)
app.secret_key = "lab-only-key"
PROFILE = {"email": "learner@example.test"}

@app.post("/profile/email")
def change_email_vulnerable():
    new_email = request.form.get("email", "")
    if not new_email:
        return "missing email", 400
    PROFILE["email"] = new_email
    return "email updated"
```

Vulnerable version explanation: the endpoint changes state using only the session cookie for identity. A cross-origin form can submit this request. There is no token, no origin check, and no re-authentication. Code status: NOT_TESTED.

```html
<form action="http://localhost:5000/profile/email" method="post">
  <input type="hidden" name="email" value="attacker@example.test">
  <input type="submit" value="Click">
</form>
```

Explanation: this is the shape of a hostile page. It does not need JavaScript. When a logged-in user clicks, the browser sends the session cookie with the request. The example uses a synthetic address and stays in a lab.

## Corrected Implementation

Purpose: implement the synchronizer token pattern in Flask.
Prerequisites: Python 3.9 or later. Dependencies: Flask. Installation: `pip install flask`.

```python
import hmac
import os
import secrets

from flask import Flask, request, session, render_template_string

app = Flask(__name__)
app.secret_key = os.environ["LAB_SECRET_KEY"]
app.config.update(
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
)

FORM = """
<form method="post" action="/profile/email">
  <input type="hidden" name="csrf_token" value="{{ token }}">
  <input type="email" name="email">
  <button type="submit">Update</button>
</form>
"""

@app.get("/profile/form")
def profile_form():
    token = session.get("csrf_token") or secrets.token_urlsafe(32)
    session["csrf_token"] = token
    return render_template_string(FORM, token=token)

@app.post("/profile/email")
def change_email_corrected():
    submitted = request.form.get("csrf_token", "")
    expected = session.get("csrf_token", "")
    if not expected or not hmac.compare_digest(submitted, expected):
        return "invalid token", 403
    new_email = request.form.get("email", "")
    if not new_email or len(new_email) > 254:
        return "invalid email", 400
    PROFILE["email"] = new_email
    return "email updated"
```

Explanation of the corrections:

- A random token is created when the form is requested and stored in the server-side session.
- The token is placed in a hidden field. An attacker on another origin cannot read it.
- `hmac.compare_digest` compares the token in constant time.
- A missing or mismatched token causes a 403 response before any state change.
- `SameSite=Lax` adds a browser-layer defence.
- Email validation is separate from CSRF protection. Both controls are needed.

Expected output format: an HTML form with a hidden token; a 403 response for bad tokens; `email updated` for a valid submission. Error handling: a missing `LAB_SECRET_KEY` raises `KeyError` at startup. Limitations: this example does not rotate the token after use. For very sensitive actions, rotate it and require re-authentication. Code status: NOT_TESTED.

> [!warning]+ Do not place tokens in URLs
>
> A token in a query string leaks through browser history, logs, and referrer headers. Put it in a form field or a custom request header.

## Single-Page Application Pattern

A single-page application often sends JSON rather than form data. A common pattern is to set a double-submit cookie and require a custom header.

```javascript
const token = readCsrfCookie();
await fetch("/api/profile/email", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "X-CSRF-Token": token
  },
  credentials: "include",
  body: JSON.stringify({ email: newEmail })
});
```

Explanation: the browser sends the session cookie because `credentials` is included. The application reads the CSRF cookie and echoes it in a custom header. A cross-origin page cannot set that header without CORS permission and cannot read the cookie value from another origin.

The server must validate that the cookie value and the header value match, and that the token has the expected format. Set the cookie with `Secure`, `HttpOnly` is not possible here because JavaScript must read it, and `SameSite=Lax` or `Strict`. Using a non-`HttpOnly` CSRF cookie is an accepted trade-off; keep it separate from the session cookie.

## Verification Script

The following script tests a local endpoint with and without a token. It uses `requests`.

Purpose: verify that a state-changing endpoint rejects a missing CSRF token.
Prerequisites: Python 3.9 or later, a local application, and a virtual environment. Dependencies: `requests`. Installation: `pip install requests`.
Security considerations: send only synthetic values to a local lab target.

```python
import re
import requests

BASE = "http://127.0.0.1:5000"

session = requests.Session()
form = session.get(f"{BASE}/profile/form", timeout=5)
match = re.search(r'name="csrf_token" value="([^"]+)"', form.text)

if not match:
    print("no token found in form")
else:
    token = match.group(1)
    without = session.post(
        f"{BASE}/profile/email",
        data={"email": "changed@example.test"},
        allow_redirects=False,
        timeout=5,
    )
    with_token = session.post(
        f"{BASE}/profile/email",
        data={"csrf_token": token, "email": "changed@example.test"},
        allow_redirects=False,
        timeout=5,
    )
    print(f"without token: {without.status_code}")
    print(f"with token: {with_token.status_code}")
```

Explanation: the script creates a session so that cookies persist. It fetches the form and extracts the token with a small regular expression. It then submits twice, once without and once with the token.

Expected output format: two status lines. The first should be 403; the second should be a success status. This note does not print results because it was not executed. Error handling: connection errors raise exceptions from `requests`. Limitations: the regular expression is tied to the sample template. A real test tool should parse HTML properly. Code status: NOT_TESTED.

Testing method: run the script against the vulnerable version and the corrected version. The vulnerable version accepts both requests. The corrected version rejects the first.

## Common Mistakes

1. Generating a token but never verifying it on the server.
2. Accepting a token from a cookie only, without a matching value in the request body or header.
3. Using a predictable token such as a timestamp or a counter.
4. Placing tokens in URLs or logs.
5. Exempting all API routes from CSRF protection, even those that use cookies.
6. Forgetting that `SameSite=None` cookies need `Secure` and are sent in more cross-site contexts.
7. Treating CORS configuration as a CSRF defence.

## Mapping to Standards

| Control | ASVS area | WSTG area | Risk |
|---|---|---|---|
| Synchronizer token | Session management | Session management tests | CSRF |
| Constant-time comparison | Authentication | Session tests | Token guessing |
| SameSite cookies | Session management | Session tests | Cross-site request |
| Re-authentication | Authentication | Authentication tests | Sensitive state change |

## Token Lifecycle and Rotation

A token has a lifecycle just like a session identifier.

1. Generation uses a cryptographically secure random source. The token must be at least 128 bits of entropy.
2. Storage in the session keeps it server-side and tied to the authenticated user.
3. Delivery places it in a form field or a response header that the legitimate page can read.
4. Verification happens before any state change. Use constant-time comparison.
5. Rotation after sensitive actions limits the value of a leaked token.
6. Expiry matches the session lifetime, so an old token cannot outlive the session.

A pre-login token deserves special attention. Some applications generate a token for anonymous forms and keep it after login. If the session identifier rotates at login and the token is stored in the new session, the token remains valid. If the token is tied to the old session, it may be lost. Test this flow explicitly; see [[35-Secure-Authentication-Example]].

> [!tip]+ One token per session is usually enough
>
> Generating a new token for every form adds complexity and can break browser navigation with multiple tabs. A single per-session token, rotated on sensitive actions, is simpler and effective.

## Framework Implementations

Most mature frameworks provide CSRF protection. Use the built-in feature rather than writing your own.

### Django

Django includes CSRF middleware. Add `{% csrf_token %}` inside forms and keep the middleware enabled. For AJAX requests, read the `csrftoken` cookie and send it in the `X-CSRFToken` header. Django rejects requests with a missing or invalid token. Do not add views to the exempt list without a clear reason and a documented alternative control.

### Express

Express does not include CSRF protection by default. A maintained middleware package can implement token validation. Configure it to ignore truly stateless API routes that use bearer tokens, but keep it enabled for cookie-authenticated routes. Ensure the cookie parser and session configuration are correct before adding the middleware.

### Spring Security

Spring Security provides CSRF protection by default for applications that use cookie-based sessions. It stores a token and expects it in a form field or header. It is commonly disabled only for stateless services that do not rely on ambient credentials. Disabling it globally in a browser application is a frequent and serious mistake.

### Ruby on Rails

Rails includes CSRF protection through `protect_from_forgery`. Keep it enabled and use the generated form helpers, which insert the token automatically. Be cautious with `skip_forgery_protection` on API controllers that still use cookies.

## Origin and Fetch Metadata Checks

Modern browsers provide headers that describe the context of a request.

- The `Origin` header names the origin that initiated a request. For a same-origin form submission it usually matches the application origin.
- The `Sec-Fetch-Site` header indicates whether the request is same-origin, same-site, cross-site, or from a user navigation.
- The `Sec-Fetch-Mode` header describes the request mode, such as navigate or cors.

A server can reject state-changing requests whose `Sec-Fetch-Site` is `cross-site`. This is a useful extra layer. It is not a replacement for tokens because older browsers may not send fetch metadata headers and some legitimate flows can be cross-site.

When implementing an origin check, compare against a configured allowlist of expected origins. Do not trust the `Host` header alone, and do not compare origins with a loose string prefix. An origin such as `https://example.test.evil.test` must never match `https://example.test`.

```python
ALLOWED_ORIGINS = {"http://localhost:5000"}

def origin_allowed(headers) -> bool:
    origin = headers.get("Origin")
    return origin is None or origin in ALLOWED_ORIGINS
```

Explanation: this helper accepts a missing origin, because some clients omit it, and accepts only an exact match otherwise. In a high-security application you may reject missing origins on state-changing routes. Code status: NOT_TESTED.

## CSRF and XSS

Cross-site scripting and CSRF are different problems, but they interact.

An XSS flaw can defeat a CSRF token, because script running on the legitimate origin can read the token and send it. This is why XSS prevention matters even when CSRF protection is strong. Conversely, a CSRF flaw does not require XSS at all. A plain HTML form on another page is enough.

`HttpOnly` session cookies limit what XSS can do with the session identifier, but a script on the origin can still perform actions by sending requests with the cookie attached. This is another reason to fix XSS rather than relying on cookie flags.

## Review Checklist

Use this checklist during code review.

1. List every endpoint that changes state.
2. Confirm that each endpoint uses cookie-based authentication, bearer tokens, or both.
3. For cookie-authenticated endpoints, confirm token validation before state changes.
4. Confirm the token is random, stored server-side or in a signed double-submit cookie, and compared in constant time.
5. Confirm tokens are not placed in URLs or logs.
6. Confirm `SameSite` cookie settings.
7. Confirm that sensitive actions require re-authentication.
8. Confirm that CORS configuration does not allow an attacker to read tokens.
9. Add a regression test that submits a request without a token.

## Testing with a Proxy

A proxy makes CSRF testing concrete. Use [[32-ZAP]] or a browser developer tool on a local application.

1. Log in and submit a legitimate form through the proxy.
2. Find the POST request and copy it.
3. Remove the token parameter and replay the request. The server must reject it.
4. Replace the token with a random value and replay. The server must reject it.
5. Change the `Origin` header to a synthetic foreign origin and replay. A strict server must reject it.
6. Replay the original request. It must still succeed, which proves that the session is intact.

Record the status codes from each replay. This is the evidence that the control is active rather than merely present in the template.

> [!warning]+ Do not replay destructive actions
>
> Choose a harmless state change in a lab, such as updating a display name. Do not replay requests that delete data or send messages, even in a shared test environment.

## Multiple Tabs and AJAX

A per-session token works well with multiple tabs because all tabs share the same token. When the user updates a form in one tab and another tab has an older page, both still send the same valid token. This is simpler than per-form tokens.

AJAX requests need the token in a header. The page can read it from a `meta` element that the server renders, or from a non-`HttpOnly` cookie. The first option is better because the token is not automatically sent by the browser.

WebSockets are a different case. They begin with an HTTP upgrade request, and browsers do not send custom headers on that request. Applications commonly use a token in the connection URL or a short-lived ticket. Treat the upgrade as a security boundary and validate the session at that point.

## Limitations

CSRF protection has boundaries.

- It does not protect endpoints that use bearer tokens held outside cookies, because the browser does not attach them automatically.
- It does not stop an attacker who has a valid session and can read tokens through XSS.
- It does not enforce authorization. A user with a valid token can still request another user's object.
- It can break legitimate cross-site integrations. Need a cross-site POST from a partner? Use a documented exception with a signed request and a narrow allowlist.
- It relies on correct deployment. A reverse proxy that strips custom headers can break header-based validation.

## Measuring the Control

A CSRF defence can be measured with a short matrix. Run the checks against a local application and record the result for each state-changing endpoint.

| Check | Expected result |
|---|---|
| Request without token | Rejected before state change |
| Request with random token | Rejected |
| Request with valid token | Accepted |
| Request with valid token and foreign Origin | Rejected if origin checks are enabled |
| Replay of a used token | Accepted or rejected depending on rotation policy |
| Cross-site GET that changes state | Not possible by design |

If a state-changing endpoint uses GET, fix that first. A GET request is expected to be safe and repeatable. Making it change state violates that expectation and creates additional problems for caching and prefetching.

## CSRF in APIs and Mobile Clients

CSRF is a browser problem. A native mobile client or a command-line tool does not automatically attach cookies from a visited page in the same way. If your API is used only by such clients with bearer tokens in headers, CSRF risk is lower. The risk returns when the same API is also used by a browser with cookie authentication.

This is why a shared API needs a clear policy. Document which authentication modes are supported and apply token protection to all cookie-authenticated state changes. Do not exempt an endpoint because "it is only used by the mobile app" unless you can prove that a browser cannot reach it.

> [!note]+ Verify before you assert
>
> The note above describes a design review question, not a claim about a specific product. Verify token storage and cookie use in your own client before deciding that CSRF does not apply.

## Explaining the Risk Clearly

CSRF is often misunderstood because the attacker never sees the session cookie. Explain it as a request that the browser sends on the user's behalf. The application sees a valid cookie and cannot tell who caused the request.

A concrete example helps. A logged-in user visits a page that contains a form targeting the application. The form submits automatically or after a click. The browser attaches the cookie. If the application has no token check, the change happens. No password is stolen and no cookie is read; the trust is simply misplaced.

This explanation also clarifies why `HttpOnly` cookies do not solve CSRF. `HttpOnly` prevents script from reading the cookie, but the browser still sends it. The token must be an additional value that the attacker cannot supply.

## Final Checklist

A CSRF review can be short and decisive.

- List every state-changing endpoint and its authentication mode.
- Confirm that cookie-authenticated endpoints require a token.
- Confirm that the token is random and verified in constant time.
- Confirm that tokens are not placed in URLs or logs.
- Confirm that `SameSite` is set on session cookies.
- Confirm that sensitive actions require re-authentication.
- Add a replay test that omits the token.

If all seven checks pass, the control is likely sound. If one fails, fix it before reporting success.

## Summary

CSRF works because browsers send cookies automatically. Break the chain by requiring a value that only the legitimate page can supply. Combine a token with `SameSite` cookies and re-authentication for sensitive actions.

## References

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP CSRF Attack Description](https://owasp.org/www-community/attacks/csrf) — OWASP. Accessed 2026-11-27.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/) — OWASP. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-27.
- [MDN SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — MDN. Accessed 2026-11-27.
- [Python hmac documentation](https://docs.python.org/3/library/hmac.html) — Python Software Foundation. Accessed 2026-11-27.
