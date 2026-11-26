---
title: Synchronizer Tokens
aliases:
  - Synchronizer Token Pattern
  - CSRF Token Pattern
tags:
  - web-security
  - csrf
  - tokens
  - defense
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Synchronizer Tokens

> [!info]+ Key idea
>
> A synchronizer token is a random secret stored on the server and included in every state-changing request. An attacker cannot guess it and cannot read it from another origin. The server compares the submitted token with the stored one.

## 1. Fundamentals

The synchronizer token pattern is the most widely used CSRF defence. The server generates a random value for a session. It stores the value with the session. It renders the value into forms or sends it to the client. When a state-changing request arrives, the server compares the submitted value with the stored value. A mismatch rejects the request.

The token is an explicit intent signal. A cookie is sent automatically. A token must be read from the page and placed in the request by the application. An attacker on another site cannot do that.

### 1.2 Why a random value works

The token is unguessable. It is generated with a cryptographic random source. It is bound to the user's session. An attacker cannot guess it without reading the victim's page. The Same-Origin Policy prevents a hostile page from reading that page. See [[CSRF-Fundamentals]].

The token does not need to be secret from the user. The user's own browser reads it and sends it. It needs to be secret from other origins. This is why a token in a rendered page is acceptable. A token in a public URL is not.

### 1.3 A short history

The pattern appeared in early CSRF guidance. Frameworks adopted it because it is reliable. Django, Spring Security, and many others use variants. The pattern remains the reference defence in OWASP guidance.

### 1.1 Comparison with cookie-only designs

| Property | Synchronizer token | Cookie only |
|---|---|---|
| Intent signal | Explicit token | None |
| Server state | Required | Not required |
| Attacker guess | Impossible if random | Not applicable |
| XSS resistance | Weak | Weak |

Both designs rely on cookies for credentials. Only the token adds intent. XSS defeats both because script can make requests from the page.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy tokens. Do not test token handling on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 Token generation

A token must be random and unpredictable. Use a cryptographic random generator. Generate it at session creation. Store it in the session record on the server. Do not derive it from a user name, a timestamp, or a counter.

A token can be rotated after login and after privilege changes. Rotation limits the value of a leaked token.

Token length matters. A 128-bit value is enough. A short value can be guessed. Use a library function that returns a long random string. Do not truncate it to make the form look cleaner.

The token is not a password. It does not need a password policy. It does need randomness and secrecy across origins.

### 2.2 Token delivery

The token is usually rendered into a hidden form field. A script can read it from a meta tag or a cookie. The client sends it as a form field or a custom header. A header is convenient for single-page applications.

The token should not appear in a URL. URLs are logged and stored in history. A token in a query string can leak.

A header is useful when the client is JavaScript. The server reads a custom header such as `X-CSRF-Token`. A cross-site script cannot set that header without CORS permission. This adds a second barrier. A form field works for traditional pages.

A hidden field is rendered with the page. The browser submits it with the form. The attacker cannot read the page from another origin. The field is therefore unguessable to them.

### 2.3 Token validation

The server reads the token from the request. It reads the stored token from the session. It compares them in constant time where the language provides such a function. A mismatch produces a 403 response. The state change must not happen before the check.

A token can be sent in a header for an asynchronous request. The header name is custom. A cross-site script cannot set it without permission from CORS. This adds a barrier beyond the token itself. Keep the allowed origins narrow.

Validation must happen for every method that changes state. A route that checks POST but not PUT leaves a gap. List the methods explicitly in review.

### 2.4 Request and response flow

The server creates a token. The page includes it. The request carries it. The server compares.

```mermaid
flowchart TD
    A["Server generates random token"] --> B["Server stores token in session"]
    B --> C["Page renders token in form"]
    C --> D["User submits form with token"]
    D --> E["Server reads submitted and stored token"]
    E --> F{"Match?"}
    F -- "Yes" --> G["Action performed"]
    F -- "No" --> H["Request rejected"]
```

The comparison is the control point. No state change happens before it.

The diagram does not show a separate step for authentication. Authentication happens earlier. The token is bound to the session that authentication created. If the session expires, the token is no longer valid. The request is rejected for both reasons.

A rejected request must not partially change state. Validate before any write. A handler that writes first and checks later is still vulnerable.

### 2.5 Django implementation

Django implements this pattern in middleware.

```python
# Label: Django form template with the token.
# <form method="post" action="/transfer-safe">
#   {% csrf_token %}
#   <input name="to" value="dummy-account" />
#   <input name="amount" value="1" />
# </form>

# Label: secure Django view relying on middleware.
from django.http import HttpResponse

def safe_transfer(request):
    if request.method == "POST":
        move_dummy_funds(request.POST["to"], request.POST["amount"])
    return HttpResponse("ok")
```

The `{% csrf_token %}` tag renders a hidden field. The middleware compares it with the session value. A missing field produces a 403.

### 2.6 Express implementation

```javascript
// Label: token middleware using a session-stored secret.
const crypto = require("crypto");

function issueToken(req, res, next) {
  if (!req.session.csrfToken) {
    req.session.csrfToken = crypto.randomBytes(32).toString("hex");
  }
  res.locals.csrfToken = req.session.csrfToken;
  next();
}

// Label: validation middleware for state-changing routes.
function validateCsrf(req, res, next) {
  const submitted = req.body._csrf || req.get("X-CSRF-Token");
  const expected = req.session.csrfToken;
  if (!submitted || !expected || submitted !== expected) {
    return res.status(403).json({ error: "invalid CSRF token" });
  }
  next();
}

app.use(issueToken);
app.post("/transfer-safe", validateCsrf, async (req, res) => {
  await moveDummyFunds(req.body.to, req.body.amount);
  res.json({ ok: true });
});
```

The token is generated once per session. It is available to templates through `res.locals`. The validation middleware runs before the handler. A missing token is rejected.

The `issueToken` middleware creates a token only when one is absent. A token that already exists is reused. This keeps multiple tabs working. A new token on every page load would break a tab that holds an older form.

The `validateCsrf` middleware accepts the token from either a form field or a header. Supporting both is useful for mixed applications. The server must not accept the token from a query string.

A library is usually better than a handwritten middleware. Maintained libraries handle token generation, delivery, and validation. They also cover edge cases such as multiple tabs. Write your own only when no library fits the framework.

### 2.7 Python Flask example

```python
# Label: deliberately vulnerable Flask view, lab use only.
@app.route("/transfer-vulnerable", methods=["POST"])
def vulnerable_transfer():
    move_dummy_funds(request.form["to"], request.form["amount"])
    return "ok"

# Label: secure Flask view with a session token.
import secrets

@app.route("/transfer-safe", methods=["POST"])
def safe_transfer():
    submitted = request.form.get("_csrf", "")
    expected = session.get("csrf_token", "")
    if not secrets.compare_digest(submitted, expected):
        return "forbidden", 403
    move_dummy_funds(request.form["to"], request.form["amount"])
    return "ok"
```

`compare_digest` performs a constant-time comparison. It reduces timing leakage. The session must be configured with a secure cookie.

Both handlers use the same session object. Flask signs the session cookie by default. The token lives inside that signed cookie. A user cannot change it without invalidating the signature. This is a form of server-backed trust even though the value is stored on the client.

The vulnerable handler has no check. A forged POST is accepted. The secure handler returns 403 when the token is missing. The difference is a few lines of code. Those lines are the entire CSRF defence for the endpoint.

## 3. Security analysis

### 3.1 Root cause addressed

The token supplies proof of intent. An attacker can send a cookie but cannot read or guess the token. This breaks the CSRF chain.

### 3.2 Affected component

The affected components are session management, form rendering, and request validation. Every state-changing route must be covered.

### 3.3 Prerequisites

The token must be random and secret. It must be checked on every state-changing request. The session must be secure.

### 3.4 Impact of correct use

A correct token rejects forged requests. It does not stop XSS. XSS can read the token from the page. Fix XSS first.

### 3.5 Limitations

Tokens do not protect read endpoints. They require server-side state. They can break caching if embedded in cached pages. They require careful handling in single-page applications.

A token is not a defence against replay by the legitimate user. A user can submit the same form twice. Use idempotency keys for operations that must not repeat. This is a different problem from CSRF.

## 4. Prevention and mitigation

### 4.1 Primary rules

- Generate with a cryptographic random source.
- Bind to the session.
- Send in a field or header, never a URL.
- Check before any state change.
- Use constant-time comparison.
- Cover every state-changing route.

### 4.2 Secondary controls

- Set SameSite on cookies.
- Check the Origin header.
- Rotate tokens after login.
- Log rejected token attempts.

### 4.3 Common mistakes

A common mistake is a token that never changes across sessions. Another is to accept a token from a query parameter. A third is to skip the check on one route. A fourth is to store a token in a cookie and treat that as proof.

A fifth mistake is to generate a token from a predictable value. A sixth is to compare tokens with a plain equality check when timing matters. A seventh is to render a token into a page that a shared cache stores. Each mistake weakens a control that is otherwise strong.

## 5. Practical implementation in the lab

### 5.1 Environment

Run Flask on `127.0.0.1` with a session and dummy accounts. Use a local browser. Record the framework version.

```python
# Label: local lab token generation call.
session["csrf_token"] = secrets.token_urlsafe(32)
```

This line creates a fresh token. Use a cryptographic source. Print only in the lab.

### 5.2 Testing the token

In your own lab, submit the form with and without a token. Confirm the first succeeds and the second returns 403. Record both responses.

### 5.3 Verification checklist

1. Confirm the token is random.
2. Confirm it is stored in the session.
3. Confirm it is checked on every state-changing route.
4. Confirm comparison is constant time.
5. Confirm GET has no side effects.

### 5.4 Recording evidence

Record the request with and without a token. Note the status code and the body. State that output is illustrative if you did not capture it. Note whether the token was in a field or a header. A precise record supports a remediation report.

### 5.5 Troubleshooting the lab

- If the token is rejected, check the field name.
- If all requests succeed, check the middleware order.
- If the token appears in URLs, fix the form method.

## 6. Advanced topics

### 6.1 Per-request tokens

A token can be generated for each request rather than each session. This limits the value of a leaked token. It complicates multiple tabs. Most applications use per-session tokens.

### 6.2 Token rotation

Rotate the token after login. A token issued before authentication should not work after it. This prevents login CSRF and part of session fixation.

### 6.3 Stateless applications

A stateless application has no session store. The synchronizer pattern then needs adaptation. The token can be derived from a signed value that the client cannot forge. A JWT can carry a CSRF claim. The server verifies the signature before reading the claim.

This works only when the token is bound to a credential that the attacker cannot read. A bearer token in local storage can be read by script. A cookie with HttpOnly cannot. Design the binding carefully. See `04-Cryptography/` for signature concepts.

### 6.4 Relationship to other notes

This pattern is the main control for [[CSRF-Fundamentals]]. An alternative is in [[Double-Submit-Cookies]]. Framework support is in [[CSRF-Framework-Protection]].

### 6.5 Secure development practices

Use the framework implementation. Add tests that omit tokens. Review every state-changing route. Avoid cached pages with tokens.

### 6.6 Defense in depth summary

Tokens are primary. SameSite and Origin checks support them. Only the token removes the root cause.

The synchronizer token pattern belongs to the CSRF defence family in the OWASP Top 10 2025 context. See [[CSRF-Framework-Protection]] for framework support and [[Origin-and-Referer-Validation]] for supporting checks.

### 6.7 Token storage trade-offs

Storing the token in the session is the classic pattern. It requires server state. It works with server-side sessions. It does not work well with stateless authentication unless the token is included in the signed state.

Some applications store the token in a cookie and in a form field. This is the double-submit pattern. It avoids server state but has different risks. See [[Double-Submit-Cookies]]. The synchronizer pattern is stronger because the attacker cannot write to the session.

### 6.8 Constant-time comparison

A normal string comparison can return early when characters differ. The time taken may leak information about the expected value. A remote attacker can measure time over many requests. A constant-time comparison always examines every character. Python provides `secrets.compare_digest`. Node.js provides `crypto.timingSafeEqual` with equal-length buffers. Use these functions.

Timing leakage is a subtle risk. It is still worth avoiding. The cost of a constant-time comparison is negligible.

### 6.9 Caching and tokens

A page that contains a token should not be cached by a shared proxy. A cached token could be served to another user. Set `Cache-Control: no-store` on pages that carry tokens. Do not place tokens in a URL. Do not include them in a public cache key.

A single-page application can fetch the token from an endpoint at startup. That endpoint must also be protected from caching. Keep token delivery explicit.

### 6.10 Detection engineering

Log rejected token attempts. Alert on a burst of rejections from one source. Alert when a state-changing request has no token field. Alert when a token appears in a URL in access logs. These signals catch both attacks and implementation mistakes.

### 6.11 Testing matrix

Use a small matrix when testing your own tokens.

| Test | Expected secure result |
|---|---|
| Valid token, valid session | Action succeeds |
| Missing token | 403 |
| Token from another session | 403 |
| Token in URL | Not accepted |
| Token after login rotation | Old token rejected |
| Constant-time comparison | Used in code |

Record each status code. A secure implementation rejects every invalid case.

### 6.12 Remediation workflow

Enable the framework token feature. Render tokens in forms. Add validation middleware for state-changing routes. Set no-store headers. Add regression tests. Rotate tokens after login. Review routes for exemptions.

## 7. Summary

A synchronizer token is a random session-bound secret included in every state-changing request. The server compares it before acting. Use a framework implementation when possible. Test only in a local lab.

> [!important]+ Key takeaway
>
> A cookie proves credentials. A token proves intent. A CSRF defence needs both to be safe.

## 8. Review and Response

### 8.1 Coverage check

List every state-changing route and confirm a token check on each. A route added later can miss the middleware. Add a test that omits the token for every route in the list. A failing test catches a new route that forgot the check.

### 8.2 Token lifecycle

Generate with a cryptographic source. Store with the session. Rotate after login. Expire with the session. Do not reuse across users. Do not place in a URL. Clear cached pages that contain a token. Each rule removes a specific weakness.

### 8.3 Response sequence

When a token flaw is reported, check generation, delivery, and validation. Fix the weakest point. Add a regression test. Set SameSite. Add an Origin check. Review other routes for the same pattern. Close the finding when a forged request is rejected.

### 8.4 Residual risk

XSS can read the token from a rendered page. A shared cache can serve a token to another user. A stateless application needs a different binding design. Review these cases. A token is strong only when the attacker cannot read or guess it.

## 9. Deployment Checklist

1. Confirm tokens come from a cryptographic random source.
2. Confirm tokens are long enough to resist guessing.
3. Confirm tokens are stored with the session.
4. Confirm tokens are rendered into forms or sent through a header.
5. Confirm tokens never appear in URLs.
6. Confirm validation runs before any state change.
7. Confirm comparison uses a constant-time function.
8. Confirm missing and mismatched tokens are rejected.
9. Confirm tokens rotate after login and privilege changes.
10. Confirm cached pages with tokens are not stored by shared caches.
11. Confirm a regression test omits the token on every route.
12. Confirm stateless designs use a signed binding rather than no state.
13. Confirm the lab records the value shape and both status codes.

## References

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [Django CSRF protection](https://docs.djangoproject.com/en/5.1/ref/csrf/) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [Flask-WTF CSRF documentation](https://flask-wtf.readthedocs.io/en/latest/csrf/) — Flask-WTF project. Version: current. Accessed 2026-11-26.
- [PortSwigger CSRF tokens](https://portswigger.net/web-security/csrf/tokens) — PortSwigger. Version: current. Accessed 2026-11-26.
- [Python secrets module](https://docs.python.org/3/library/secrets.html) — Python Software Foundation. Version: 3.x. Accessed 2026-11-26.
- [Express session middleware](https://github.com/expressjs/session) — Express project. Version: current. Accessed 2026-11-26.
