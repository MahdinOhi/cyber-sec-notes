---
title: CSRF Fundamentals
aliases:
  - Cross-Site Request Forgery Fundamentals
  - CSRF
tags:
  - web-security
  - csrf
  - browser
  - cookies
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# CSRF Fundamentals

> [!info]+ Key idea
>
> Cross-site request forgery makes a victim's browser send a state-changing request to a site where the victim is logged in. The browser attaches the session cookie automatically. The fix is to require a value the attacker cannot supply, such as a CSRF token, and to restrict cookie sending with SameSite.

## 1. Fundamentals

Cross-site request forgery, shortened to CSRF, is a vulnerability that tricks a browser into performing an unwanted action. The victim is logged in to a site. The attacker causes the browser to send a request to that site. The site sees a valid session cookie and performs the action. The victim may not know it happened.

The name describes the mechanism. The request is forged because it comes from another site. It is cross-site because the attacker's page initiates it. The browser is the confused deputy. It follows the attacker's instruction with the victim's credentials.

### 1.1 Why CSRF works

Web authentication often uses cookies. A cookie is a small piece of data the browser stores for a site. The browser sends the cookie with every request to that site. It does not ask whether the user meant to send the request. If a request changes state, such as transferring money or changing an email address, an attacker can trigger it.

A cookie has attributes. `HttpOnly` prevents script from reading it. `Secure` requires HTTPS. `SameSite` controls cross-site sending. None of these attributes proves intent. HttpOnly helps against XSS. Secure helps against network theft. SameSite helps against CSRF. Each solves a different problem.

A session identifier is a bearer credential. Whoever holds it can act as the user. The browser holds it automatically. This is why CSRF is possible even when the attacker never sees the cookie. The attacker uses the browser as a proxy.

The server sees a request with a valid session. It cannot tell whether the user clicked a button or a hostile page sent the request. This is the root cause.

### 1.2 What CSRF does not do

CSRF does not read responses from the target site. The Same-Origin Policy usually prevents that. The attacker can send a request but cannot see the result. This makes CSRF a write-only attack. It is still serious because many important actions are writes.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy data. Do not send forged requests to any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 The ambient authority problem

A cookie is ambient authority. It is present on every request without an explicit user action. A CSRF defence must add an explicit signal that the user intended the request. A token is such a signal. A SameSite cookie attribute limits when the cookie is sent.

### 2.2 Safe and unsafe methods

HTTP methods have intended meanings. GET should retrieve data without changing state. POST, PUT, PATCH, and DELETE should perform changes. A CSRF defence is weaker when a GET request changes state. An attacker can trigger a GET with an image tag or a link. Use safe methods correctly.

A GET can be triggered without a form. An image element with a crafted source sends a GET. A link can be clicked. A script can call `fetch`. A POST usually needs a form or script, which gives the application more chances to require a token. This is why safe method use is a supporting control.

A browser request carries several values. The method says what to do. The target identifies the resource. Headers describe the context. The cookie carries the session. A CSRF defence adds a value that is not sent automatically. The token must be read from the page and included by the form or script.

### 2.3 Request and response flow

The victim visits an attacker page. The page causes a request to the target. The browser attaches the cookie. The server processes the request.

```mermaid
flowchart TD
    A["Victim logged in to target site"] --> B["Victim visits attacker page"]
    B --> C["Attacker page triggers request"]
    C --> D["Browser attaches session cookie"]
    D --> E["Server sees valid session"]
    E --> F["State-changing action performed"]
    D -. "Missing intent signal" .-> G["No CSRF token checked"]
    G --> E
```

The missing intent signal is the flaw. A token or a strict cookie policy supplies it.

The response is not shown in the diagram. The Same-Origin Policy usually prevents the attacker page from reading it. This is why CSRF cannot steal data directly. It can only cause changes. The attacker may guess the outcome from timing or later effects.

### 2.4 Vulnerable and secure code in Django

Django includes CSRF protection by default. The example shows what happens when it is disabled and how to keep it.

```python
# Label: deliberately vulnerable Django view, lab use only.
from django.http import HttpResponse
from django.views.decorators.csrf import csrf_exempt

@csrf_exempt
def vulnerable_transfer(request):
    if request.method == "POST":
        # Mistake: no CSRF token check.
        do_transfer(request.POST["to"], request.POST["amount"])
    return HttpResponse("ok")

# Label: secure Django view with default middleware protection.
def safe_transfer(request):
    if request.method == "POST":
        # CsrfViewMiddleware validates the token before this runs.
        do_transfer(request.POST["to"], request.POST["amount"])
    return HttpResponse("ok")
```

The vulnerable view uses `csrf_exempt`, which disables the check. The secure view relies on the middleware. The template must include the token with the `{% csrf_token %}` tag.

Search for `csrf_exempt` during review. Each use needs a clear reason. APIs that use bearer tokens may be exempt because they do not rely on cookies. A browser-facing form should never be exempt. A single exempt view can undo the protection for a whole feature.

### 2.5 Express.js example

Express does not include CSRF protection by default. A token middleware is needed.

```javascript
// Label: deliberately vulnerable Express route, lab use only.
app.post("/transfer-vulnerable", async (req, res) => {
  await doTransfer(req.body.to, req.body.amount);
  res.json({ ok: true });
});

// Label: secure Express route with a token check.
app.post("/transfer-safe", csrfProtection, async (req, res) => {
  await doTransfer(req.body.to, req.body.amount);
  res.json({ ok: true });
});
```

`csrfProtection` stands for a maintained middleware that validates a token. See [[CSRF-Framework-Protection]]. Do not write a token system from scratch when a library exists.

Middleware must run before the route handler. If it runs after, the state change may happen before the check. Confirm the order in your application. A test that omits the token proves the middleware is active.

### 2.6 Browser cookie behaviour

The browser stores cookies with attributes. The `SameSite` attribute controls cross-site sending. See [[Browser-Cookie-Behavior-CSRF]] and [[SameSite-Cookies-CSRF]]. A cookie without SameSite is sent on cross-site requests. This is the classic condition for CSRF.

## 3. Security analysis

### 3.1 Root cause

The root cause is relying on ambient credentials without an intent signal. The server treats the presence of a cookie as proof of user intent. It is not.

### 3.2 Affected component

The affected components are state-changing endpoints and session cookies. Login forms are less relevant because the attacker does not know the victim's password. Password change, email change, transfer, and settings endpoints are common targets.

### 3.3 Prerequisites

The victim must be authenticated. The browser must send the cookie with the forged request. The endpoint must not require a token or another unguessable value.

### 3.4 Impact

The impact includes unauthorized state changes. An attacker can change an email address, add a user, transfer funds, or modify settings. The victim sees the change later. The server logs show a valid session, which complicates investigation.

An email change can lead to account takeover. The attacker changes the victim's email to one they control. Then they use the password reset flow. The reset link goes to the attacker. This chain makes a simple CSRF flaw severe.

A settings change can weaken other defences. An attacker may disable two-factor authentication or add an API key. Review every state-changing endpoint for what an attacker gains, not just what the form does.

### 3.5 Detection

Code review finds state-changing endpoints without token checks. Dynamic testing sends a request without a token and sees whether it succeeds. Browser developer tools show how cookies are sent. Monitoring can look for unusual request patterns.

## 4. Prevention and mitigation

### 4.1 Primary controls

Use CSRF tokens on all state-changing requests. Set `SameSite=Lax` or `Strict` on session cookies. Check the Origin header as an additional layer. See [[Synchronizer-Tokens]] and [[Origin-and-Referer-Validation]].

### 4.2 Secondary controls

- Use POST for state changes.
- Require re-authentication for sensitive actions.
- Log and alert on unusual changes.
- Avoid GET side effects.
- Keep frameworks patched.

### 4.3 Common mistakes

A common mistake is to rely on a secret cookie alone. The browser still sends it. Another is to check only the referrer. It can be absent. A third is to protect the login form but forget the settings page.

A fourth mistake is to accept a token from a GET parameter. Tokens in URLs appear in logs and history. A fifth is to use a token that never changes. A sixth is to treat a same-site request as trusted without a token. Same-site subdomains may be controlled by an attacker.

## 5. Practical implementation in the lab

### 5.1 Environment

Run Django on `127.0.0.1` with two dummy users. Use a local browser. Record the framework version. Use only dummy balances and addresses.

```bash
python3 manage.py runserver 127.0.0.1:8000
```

This command starts the local development server bound to the loopback address. Run it in the lab. Record the Django version.

### 5.2 Testing the protection

In your own lab, submit a state-changing form without a token. Confirm the server rejects it. Submit it with a token. Confirm it succeeds. Record both responses.

### 5.3 Verification checklist

1. Confirm CSRF middleware is enabled.
2. Confirm every state-changing form includes a token.
3. Confirm cookies use SameSite.
4. Confirm no GET request changes state.

### 5.4 Recording evidence

Record the framework version and the exact requests you sent. Note the status code with and without a token. State that output is illustrative if you did not capture it. Note any SameSite behaviour you observed. A precise record supports a remediation report.

### 5.5 Troubleshooting the lab

- If the token is rejected, check the template tag.
- If a POST succeeds without a token, check the view for `csrf_exempt`.
- If cookies are missing, check the browser settings.

## 6. Advanced topics

### 6.1 CSRF and XSS

XSS can defeat CSRF protection by reading a token from the page. See [[XSS-Overview]]. Fix XSS first. Then rely on CSRF tokens. The two flaws compound.

### 6.2 Login CSRF

An attacker can log a victim into an account the attacker controls. The victim then writes data into that account. This is login CSRF. Protect the login endpoint as well.

### 6.3 Custom request headers

Many applications add a custom header such as `X-Requested-With` to browser requests. A cross-site form cannot set custom headers. A script cannot set them without CORS permission. This makes the header a useful signal. It is not a complete defence because a permissive CORS policy can allow it.

Use the header as a supporting control. A CSRF token remains primary. Check the header on state-changing requests. Combine it with an Origin check.

### 6.4 Relationship to other notes

The attack flow is in [[CSRF-Attack-Flow]]. Cookie behaviour is in [[Browser-Cookie-Behavior-CSRF]]. API risks are in [[API-CSRF-Risks]].

### 6.5 Secure development practices

Enable framework protection by default. Add tests that omit tokens. Review every state-changing endpoint. Train developers not to exempt views.

### 6.6 Defense in depth summary

Tokens are the primary control. SameSite cookies and Origin checks support them. Only a required unguessable value removes the root cause.

CSRF is part of the browser security family in the OWASP Top 10 2025 context. See [[CSRF-Attack-Flow]] for the detailed flow and [[SameSite-Cookies-CSRF]] for cookie controls. The API view is in [[API-CSRF-Risks]].

### 6.7 The confused deputy in detail

The term confused deputy comes from access control. A deputy has authority and acts on behalf of another. If the deputy cannot tell who gave an instruction, it can be tricked into misusing its authority. The browser is the deputy in CSRF. It holds the cookie and sends it with requests. It cannot tell whether the request came from a user click or a hostile script.

The server is also part of the problem. It receives the cookie and treats it as proof of identity. It should also ask for proof of intent. A token supplies that proof. SameSite reduces the deputy's ability to send the cookie across sites.

### 6.8 State-changing actions

Any action that changes server state is a candidate. Common examples include profile updates, password changes, email changes, fund transfers, order placement, and permission changes. Creating a resource is also a change. Deleting a resource is a change.

Read-only requests are less interesting to an attacker because the Same-Origin Policy hides the response. But a read request with side effects is dangerous. A GET that logs a user out or records a view can be triggered. Keep GET side-effect free.

### 6.9 Historical context

CSRF was recognised in the early 2000s. Researchers showed that a form on one site could submit to another. Early defences checked the referrer header. That header can be missing or stripped. Token patterns became the standard. SameSite cookies were added later as a browser-level defence. Modern guidance combines several controls.

### 6.10 Detection engineering

Log the Origin header on state-changing requests. Alert when a request with a session cookie comes from an unexpected origin. Alert on a high rate of failed token checks. These signals can indicate an attack. Keep logs sanitized.

### 6.11 Testing matrix

Use a small matrix when testing your own application.

| Endpoint | Missing token | Valid token | Cross-site Origin |
|---|---|---|---|
| Transfer | Rejected | Succeeds | Rejected |
| Email change | Rejected | Succeeds | Rejected |
| Profile update | Rejected | Succeeds | Rejected |
| GET settings | No state change | Not applicable | Not applicable |

Record the status code for each case. A secure endpoint rejects a missing token and a cross-site origin.

### 6.12 Remediation workflow

Enable framework CSRF middleware. Add tokens to every state-changing form. Set SameSite on cookies. Add an Origin check. Audit GET endpoints for side effects. Add regression tests that omit tokens. Review sensitive actions for re-authentication.

## 7. Summary

CSRF uses the victim's ambient credentials to perform unwanted actions. The server mistakes a cookie for intent. Use tokens, SameSite cookies, and safe HTTP methods. Test only in a local lab.

> [!important]+ Key takeaway
>
> A cookie proves that a browser has credentials. It does not prove that the user intended the request.

## 8. Review and Response

### 8.1 Endpoint inventory

List every endpoint that changes state. Include form handlers, application programming interfaces, and administrative actions. Include endpoints that create or delete records. A single missing check can expose a sensitive action. Review the inventory after each release.

### 8.2 Authentication dependency

CSRF depends on the credential being sent automatically. A bearer token in a header changes the risk. Document the authentication scheme for each endpoint. A mixed application can have both cookie and token endpoints. Each needs a different review.

### 8.3 Response sequence

When a flaw is reported, confirm the state change in a lab. Add the framework token check. Set SameSite on the session cookie. Add an Origin check. Write a regression test that omits the token. Review other state-changing endpoints for the same gap. Close the finding when the test rejects the request.

### 8.4 Common misconceptions

A web application firewall is not a CSRF fix. It may match known payload shapes but misses novel requests. CORS does not stop a request. It only limits reading the response. A referrer check can be absent. Only an unguessable intent signal addresses the root cause.

## 9. Deployment Checklist

1. Confirm a list of all state-changing endpoints exists and is current.
2. Confirm every endpoint on the list requires an intent signal.
3. Confirm no GET request changes server state.
4. Confirm the session cookie uses Secure, HttpOnly, and SameSite.
5. Confirm the CSRF library is maintained and configured.
6. Confirm a regression test omits the token on every protected route.
7. Confirm a test sends a request from a different local origin.
8. Confirm error responses are generic and do not explain the failure.
9. Confirm sensitive actions require re-authentication.
10. Confirm login and password change endpoints are protected.
11. Confirm monitoring alerts on repeated token failures.
12. Confirm the lab records the framework version and both responses.
13. Confirm the distinction between credentials and intent is documented.

## 10. Extended Notes

### 10.1 Authorization versus intent

Authorization answers whether the authenticated user may perform an action. Intent answers whether the user meant to perform it now. A request can pass authorization and still be forged. A CSRF token addresses intent. An access control check cannot replace it. Review both in every state-changing handler.

### 10.2 Safe methods in practice

A method is safe when it does not change server state. GET and HEAD should be safe. A logout implemented as a GET is a common violation. A view counter that writes to a database is another. Move these writes to POST or accept that they are CSRF-reachable. The shape of the endpoint decides the risk.

### 10.3 Session lifetime

A short session reduces the window for a forged request. It also affects usability. Choose a lifetime that fits the application. Pair it with idle timeout and re-authentication for sensitive actions. A long-lived session needs stronger monitoring.

### 10.4 Reporting a finding

A report should state the endpoint, the missing control, and the impact. It should show a request that proves the issue in a lab. It should avoid real data. It should recommend a token and SameSite rather than a firewall rule. Clear reports lead to correct fixes.

## References

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery](https://owasp.org/www-community/attacks/csrf) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger CSRF](https://portswigger.net/web-security/csrf) — PortSwigger. Version: current. Accessed 2026-11-26.
- [Django CSRF protection](https://docs.djangoproject.com/en/5.1/ref/csrf/) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [MDN: Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) — Mozilla. Version: current. Accessed 2026-11-26.
- [RFC 9110: HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Version: 2022. Accessed 2026-11-26.
