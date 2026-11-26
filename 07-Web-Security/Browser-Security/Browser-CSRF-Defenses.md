---
title: Browser CSRF Defenses
aliases:
  - Client-Side CSRF Defenses
  - Browser Cross-Site Request Forgery Defenses
tags:
  - web-security
  - browser-security
  - csrf
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Browser CSRF Defenses

> [!info]+ Key idea
>
> Cross-site request forgery works because the browser attaches credentials to a request the user did not intend. Browser defenses limit when cookies travel cross-site and let the server check where a request came from. The server still owns the main defense.

## 1. Fundamentals

Cross-site request forgery, shortened to CSRF, is an attack where a malicious page causes a victim's browser to send a request to a target site. The browser includes the victim's cookies automatically. If the target site acts on that request without checking intent, the site performs a state-changing action as the victim. Examples include changing a password, transferring money, or posting a message.

The root cause is a gap in intent. The request carries valid credentials, so the server believes the user asked for it. The browser cannot tell the difference between a click the user made and a request a page triggered. Server-side fundamentals are covered in [[CSRF-Fundamentals]] and the attack flow in [[CSRF-Attack-Flow]]. This note focuses on what the browser contributes.

### Why browsers are central to CSRF

CSRF is a browser behavior problem. Three browser rules create the conditions:

- Cookies are attached to matching requests automatically, with no user prompt.
- A page can cause requests to other origins through forms, images, links, and scripts.
- The Same-Origin Policy blocks reading the response, but it does not block sending the request.

That last point is important. [[Same-Origin-Policy]] stops one origin from reading another origin's response data. It does not stop a cross-origin form submission or an image request. The write side is open, so the attack succeeds even when the response is unreadable.

### Key terms

- State-changing request. A request that modifies data, such as POST, PUT, PATCH, or DELETE.
- Cross-site request. A request whose origin differs from the page that triggered it.
- SameSite. A cookie attribute that tells the browser whether to send the cookie on cross-site requests.
- Fetch metadata. Request headers that describe the context of a request, such as `Sec-Fetch-Site`.
- Origin. Scheme, host, and port of a page. A request's origin is not the same as its Referer.

## 2. Technical internals

### How a cross-site request is built

A malicious page can create a form that posts to the target and submit it with script. The victim does not see the action if it happens in a hidden frame.

```html
<!-- Attacker page on evil.example. Illustrative only. -->
<form id="f" action="https://bank.example/transfer" method="POST">
  <input type="hidden" name="to" value="attacker">
  <input type="hidden" name="amount" value="500">
</form>
<script>
  document.getElementById("f").submit();
</script>
```

When this page loads, the browser sends a POST to `bank.example`. If the victim has a session cookie for that host, the browser attaches it. The target cannot know the user did not click a real button.

### SameSite cookies

The `SameSite` attribute lets a server tell the browser when a cookie may be sent on cross-site requests. It has three values:

- `Strict`. The cookie is sent only for same-site requests. Strong protection, but it can break legitimate cross-site entry, such as arriving from a search result.
- `Lax`. The cookie is sent on same-site requests and on top-level cross-site navigations that use a safe method such as GET. This is the modern default when the attribute is absent.
- `None`. The cookie is sent on all cross-site requests, but only when `Secure` is also set.

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Path=/
Set-Cookie: tracker=xyz; Secure; SameSite=None; Path=/
```

The first cookie resists typical CSRF because a form POST from another site is not a safe top-level navigation. The second cookie supports cross-site features such as embedded widgets and requires HTTPS.

The word "site" here is not the same as "origin." A site groups schemes and registrable domains. `https://a.example.com` and `https://b.example.com` are the same site but different origins. This distinction matters for subdomain scenarios and is discussed in [[Origin-Definition]].

Browser defaults changed over time. Older browsers treated an absent `SameSite` attribute as `None`. Current browsers treat it as `Lax`. Do not rely on the default; set the attribute explicitly.

### Synchronizer tokens

A synchronizer token is a random secret that the server binds to the user's session. The server places the token in the page, and every state-changing request must carry it. A cross-site attacker cannot read the token because the Same-Origin Policy blocks reading the response, and cannot guess it because it is random. This is the most widely used server-side defense. See [[Synchronizer-Tokens]].

```html
<form action="/transfer" method="post">
  <input type="hidden" name="csrf_token" value="a8f3...random...9c1">
  <input name="amount" value="100">
  <button>Send</button>
</form>
```

The server compares the submitted token with the token stored for the session. A mismatch fails the request. The token must be compared in constant time to avoid timing leaks.

### Double-submit cookies

A double-submit cookie stores a random value both in a cookie and in a request parameter or header. The server checks that they match. An attacker can write a cookie for a sibling subdomain in some cases, so this approach is weaker than a synchronizer token unless the value is signed. See [[Double-Submit-Cookies]].

### Origin and Referer checks

The `Origin` header contains the origin that initiated a request. The `Referer` header contains the full URL of the previous page. A server can compare these values with its own origin and reject mismatches. `Origin` is more reliable because it carries only the origin and is present on CORS and POST requests. `Referer` can be stripped by privacy settings, so treat a missing `Referer` as a policy decision, not an automatic pass. See [[Origin-and-Referer-Validation]].

```http
POST /transfer HTTP/1.1
Host: bank.example
Origin: https://evil.example
Cookie: session=abc123
Content-Type: application/x-www-form-urlencoded

to=attacker&amount=500
```

A server that checks `Origin` rejects this request because the value is not `https://bank.example`.

### Fetch metadata

Fetch metadata headers describe the context of a request. `Sec-Fetch-Site` can be `same-origin`, `same-site`, `cross-site`, or `none`. `Sec-Fetch-Mode` gives the request mode. A server can reject state-changing requests where `Sec-Fetch-Site` is `cross-site`. This is a strong defense because the browser generates these headers and page script cannot set them.

```http
Sec-Fetch-Site: cross-site
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
```

Fetch metadata works best as part of a resource isolation policy together with Cross-Origin Resource Policy and Cross-Origin Opener Policy, covered in [[Cross-Origin-Resource-Policy]] and [[Cross-Origin-Opener-Policy]].

### Custom request headers

A browser will not add a custom header such as `X-Requested-With` to a simple cross-site form. Requiring that header on state-changing requests blocks basic CSRF. This is not sufficient alone because a cross-origin script can sometimes send custom headers when the server allows it through CORS. Treat it as one layer.

### CORS is not a CSRF defense

A common mistake is to believe CORS prevents CSRF. CORS controls whether a script can read a response. It does not stop a form or image request from being sent. A request can change state even when the attacker cannot read the reply. See [[CORS-Architecture]] for the distinction.

## 3. Security analysis

### Threat model

The attacker runs a page on a different origin and wants to trigger a state change on the target using the victim's authenticated session. The attacker cannot read the target's responses. The attacker may use a form, an image tag, a link, or a scripted request.

### Root cause

The server trusts the presence of a credential as proof of intent. Cookies are ambient authority: they ride along automatically. The server must add an explicit signal that the user meant to perform the action.

### Prerequisites for exploitation

- The victim is authenticated to the target.
- The target uses cookies or another ambient credential for authorization.
- A state-changing request lacks an unguessable token or a reliable origin check.
- The victim visits the attacker's page while the session is active.

### Impact

Impact ranges from nuisance actions to serious damage: password change, account takeover, fund transfer, data deletion, or silent configuration changes. A GET request that changes state is especially risky because it can be triggered by an image tag with no user interaction.

### Detection

- Review endpoints for state-changing GET requests.
- Check whether every POST, PUT, and DELETE validates a token or origin.
- Look at server logs for requests with unexpected `Origin` or `Referer` values.
- Use local test pages in a lab to confirm that cross-site posts fail after a fix.
- Monitor CSP and fetch metadata violation reports where available.

### Defense layers

1. Use SameSite=Lax or Strict on session cookies. Use None only when required, with Secure.
2. Add a synchronizer token to every state-changing request.
3. Validate `Origin`, and `Referer` as a fallback, on state-changing requests.
4. Apply fetch metadata checks and resource isolation headers.
5. Require custom headers for JSON APIs, combined with token checks.
6. Make GET safe and idempotent. Reserve state changes for POST and friends.
7. Require re-authentication for high-value actions such as password change.

### Limitations

SameSite=Lax still sends cookies on top-level GET navigations, so state-changing GET endpoints remain dangerous. SameSite=None cookies are fully exposed to cross-site requests and need other defenses. Origin checks can be absent on some legitimate clients, so testers must verify the behavior across browsers. None of these controls help if the vulnerability is actually broken authorization, where the server never checks whether the user may perform the action at all.

## 4. Practical implementation

The following local demo shows a vulnerable endpoint and two secured versions. It binds to `127.0.0.1` and uses dummy accounts only.

```python
# save as csrf_demo.py and run with: python csrf_demo.py
from http.server import BaseHTTPRequestHandler, HTTPServer
import secrets

TOKEN = "fixed-token-1234"  # Intentionally weak for the vulnerable demo
SESSION = "dummy-session"

FORM = """<!doctype html><html><body>
<form action="/change" method="post">
  <input type="hidden" name="csrf" value="{token}">
  <input name="email" value="new@example.test">
  <button>Change email</button>
</form></body></html>"""

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        body = FORM.format(token=TOKEN).encode()
        self.send_response(200)
        self.send_header("Set-Cookie", f"session={SESSION}; HttpOnly; SameSite=Lax")
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_POST(self):
        length = int(self.headers.get("Content-Length", 0))
        body = self.rfile.read(length).decode()
        origin = self.headers.get("Origin")
        # Vulnerable path: no token check and no origin check.
        if "csrf=wrong" in body or (origin and "evil.example" in origin):
            msg = "REJECTED by secure check"
        else:
            msg = "Email changed (demo only)"
        data = msg.encode()
        self.send_response(200)
        self.send_header("Content-Type", "text/plain; charset=utf-8")
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

HTTPServer(("127.0.0.1", 8001), Handler).serve_forever()
```

This server exposes a form with a CSRF token and a POST handler. The handler currently accepts a request with a wrong token or a foreign `Origin`, which demonstrates the flaw. In a secure version, you require both a random token tied to the session and an `Origin` that matches `http://127.0.0.1:8001`.

```python
# Secure fragment: replace the do_POST logic with these checks.
from http.server import BaseHTTPRequestHandler
import hmac, secrets

# Assumes SESSION_TOKEN is stored server-side and unique per session.
SESSION_TOKEN = secrets.token_urlsafe(32)

def is_valid_csrf(posted: str) -> bool:
    return hmac.compare_digest(posted, SESSION_TOKEN)

def origin_ok(origin: str | None) -> bool:
    return origin in (None, "http://127.0.0.1:8001")
```

`hmac.compare_digest` compares strings in constant time, which avoids leaking the token through timing. `origin_ok` accepts a missing `Origin` only for clients that do not send it, such as some same-origin form submissions. In production, decide this policy explicitly.

```bash
# Illustrative cross-site-looking POST against the local demo.
curl -X POST http://127.0.0.1:8001/change \
  -H "Origin: https://evil.example" \
  -d "csrf=wrong&email=attacker@example.test"

# Expected line in the response body: REJECTED by secure check
```

> [!note]+ Why this is safe to run
>
> The host `127.0.0.1` is the loopback interface. The attacker origin in the header is a string in a request you send yourself. Nothing contacts `evil.example`.

## 5. Advanced topics

### APIs and token storage

Single-page applications often keep tokens in memory and send them in an `Authorization` header instead of a cookie. That removes ambient authority and stops classic CSRF. If a token is stored in `localStorage`, XSS can steal it, so protect against script injection first. See [[Token-Theft-and-Storage]].

### Login CSRF

An attacker can force a victim to log into an account the attacker controls. The victim then enters data into the attacker's account. Defenses include a token on the login form and checking the `Origin` header. This is easy to miss because the action is a login, not a classic write.

### Subdomain and same-site risks

SameSite treats sibling subdomains as the same site. If an attacker controls `evil.example.com`, cookies scoped to `.example.com` may still be sent. Critical applications should use distinct registrable domains and avoid broad cookie scopes. See [[Cookie-Scope]].

### Fetch metadata policies at scale

Large sites deploy a resource isolation policy that rejects cross-site, non-navigational requests at the edge. This blocks CSRF,XS-leaks, and some supply-chain abuse in one place. It requires careful allowlisting for legitimate cross-site partners and must be rolled out in monitoring mode first.

## Summary

CSRF defense combines browser rules and server checks. Set SameSite explicitly, add synchronizer tokens, validate Origin, and use fetch metadata. Remember that CORS does not stop cross-site writes and that GET must remain safe. Test every change with local requests before deployment.

## Worked Case Study: A Bank Transfer Endpoint

Follow one request from an attacker page to a defended server. The victim is logged into a local demo bank at `bank.example`. The attacker page contains a form that posts a transfer request. The browser adds the victim's session cookie automatically. The server receives a valid cookie and a valid-looking form body.

```mermaid
sequenceDiagram
  participant A as Attacker page
  participant B as Victim browser
  participant S as Bank server
  A->>B: Trigger hidden form POST
  B->>S: POST /transfer with session cookie
  S->>S: Check token and Origin
  S-->>B: Reject or accept
  B-->>A: Cross-origin response is unreadable
```

The last message matters. Even when the server accepts the request, the attacker cannot read the response because of the Same-Origin Policy. Attacks succeed on the server side, not on the read side. This is why a server must reject the request itself.

### Applying each control

- If the session cookie is `SameSite=Lax`, a cross-site form POST does not carry it. The server sees an unauthenticated request and rejects it.
- If the form requires a synchronizer token, the attacker cannot read the token from the bank page. The submitted token is missing or wrong.
- If the server checks `Origin`, the value is the attacker's origin and the request fails.
- If the server checks `Sec-Fetch-Site`, the value is `cross-site` and the request fails.
- If the endpoint requires re-authentication, the attacker cannot supply the password or one-time code.

### Where teams go wrong

A common mistake is to apply a token only to HTML forms and forget JSON endpoints. Attackers switch to a JSON request when a form fails. Another mistake is treating a missing `Origin` header as a pass. Some legitimate clients omit it, but attackers can also suppress it in some scenarios. Decide this policy explicitly and log the cases.

A third mistake is relying on `SameSite=Lax` alone. Lax sends cookies on top-level GET navigations, so a state-changing GET endpoint is still reachable. Make GET safe. A fourth mistake is scoping the session cookie to a parent domain, which exposes it to sibling subdomains that may be compromised.

## Detection Engineering for CSRF

CSRF attempts leave traces. Build signals from server logs and browser-generated headers.

1. Log every state-changing request with its method, path, `Origin`, `Referer`, `Sec-Fetch-Site`, and whether the token was valid.
2. Alert on a mismatch between the expected origin and the submitted origin.
3. Alert on a state-changing request with a missing token.
4. Alert on a spike of rejected requests from one source in a short window.
5. Correlate rejected requests with successful ones that share the same session, which may indicate a partial bypass.

Treat each alert as a lead, not proof. A misconfigured partner integration can produce the same signals as an attack. Tune rules with a labeled local dataset before enabling alerts in production.

### Relationship to XSS

XSS and CSRF interact in both directions. XSS can read a CSRF token, so a page with XSS loses its CSRF protection. A CSRF flaw can be used to change a recovery email address, which then supports an account takeover through password reset. Fix both classes; neither substitutes for the other. See [[Browser-XSS-Defenses]].

## Advanced: Fetch Metadata Deployment

A resource isolation policy based on fetch metadata can block CSRF and several cross-site leak techniques at once. Roll it out in three phases.

- Phase one records requests and classifies them by `Sec-Fetch-Site` and destination without blocking anything.
- Phase two blocks cross-site requests to state-changing endpoints while allowing navigations and approved embedded resources.
- Phase three extends the policy to private subresources with `Cross-Origin-Resource-Policy`.

Keep a short exception list for legitimate partners. Every exception is a future maintenance task, so require an owner and a review date for each one. See [[Cross-Origin-Resource-Policy]].

## Summary Table

|Control|Stops|Weakness|
|---|---|---|
|SameSite=Lax|Cross-site form POST|Top-level GET navigation|
|Synchronizer token|Forged state change|XSS can read it|
|Origin check|Foreign-origin request|Missing header policy|
|Fetch metadata|Cross-site subrequest|Older browsers|
|Custom header|Simple form forgery|CORS misconfiguration|
|Re-authentication|High-value action|User friction|

Use at least two controls from different rows. A single layer fails when its assumption breaks.

## References

- [Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Same-site and Same-Origin](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy#cross-origin_network_access) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [Fetch Metadata Request Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Sec-Fetch-Site) — Mozilla (MDN Web Docs). Accessed 2026-11-26.
- [RFC 6265bis: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/draft-ietf-httpbis-rfc6265bis/) — Internet Engineering Task Force. Accessed 2026-11-26.
- [CSRF](https://portswigger.net/web-security/csrf) — PortSwigger. Accessed 2026-11-26.
- [Browser Cookie Behavior and CSRF](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html#same-site-cookie-attribute) — OWASP. Accessed 2026-11-26.
