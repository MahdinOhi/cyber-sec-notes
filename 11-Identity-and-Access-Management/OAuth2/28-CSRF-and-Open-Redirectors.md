---
title: CSRF and Open Redirectors
module: Identity and Access Management
category: OAuth 2.0
difficulty: Intermediate
tags:
  - oauth-2.0
  - csrf
  - open-redirect
  - same-site
  - security
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# CSRF and Open Redirectors

> [!info]+ Key idea
>
> Cross-site request forgery makes a browser send a request the user did not intend. In OAuth, it can inject an authorization response into a victim's session. Open redirectors on the client domain turn the callback into a delivery point for stolen codes. State, exact redirect URI matching, and SameSite cookies address different parts of the problem.

## 1. Introduction

A browser automatically attaches cookies to requests. If a page on another site can cause the browser to send a request to a target application, the application sees the user's cookies and may treat the request as legitimate. That is cross-site request forgery (CSRF). The attack does not require reading the response; it only requires causing a state-changing request.

OAuth 2.0 introduces a special form. The client's callback endpoint is a public URL that accepts a GET request carrying a code. An attacker can make a victim's browser visit that URL. If the client does not verify that it started the transaction, it accepts the response. The result is login CSRF: the victim's session becomes associated with an identity the attacker chose.

Open redirectors make the problem worse. An open redirector is a URL on a trusted domain that forwards users to an arbitrary destination supplied in a query parameter. If an authorization server accepts such a URL as a redirect URI, it sends the authorization code to the trusted domain, which then forwards it to the attacker. The exact string matching required by RFC 9700 prevents the wildcard case, but the client must also ensure its callback path does not forward.

> [!warning]+ Coupled controls
>
> State protects the client callback from injected responses. Exact redirect URI matching protects the delivery destination. SameSite cookies protect the session from cross-site requests. None of the three replaces the others.

## 2. CSRF mechanics in OAuth

The classic flow proceeds as follows.

1. The victim signs in to the client and has a session cookie.
2. The attacker starts an authorization flow with the same client using an account they control.
3. The authorization server issues a code for the attacker's account and redirects to the callback URL.
4. The attacker causes the victim's browser to request that callback URL, for example with a link or an automatically loaded resource.
5. The victim's browser sends the session cookie with the request, because cookies are attached automatically.
6. The client exchanges the code and updates the victim's session to the attacker's identity.

State breaks step 6. The injected callback contains the attacker's state value, not the value stored in the victim's session. See [[20-State-Parameter]] and [[26-Authorization-Code-Injection]].

## 3. Open redirector mechanics

Suppose the client host has a path `/go?next=` that redirects to the value of `next`. An attacker registers that URL as a redirect URI, or exploits a wildcard registration. The authorization server appends a code to it. The `/go` handler forwards the browser to the attacker's host, and the code goes with it.

Even when the registered callback is exact, a callback handler that performs forwarding based on a query parameter can be abused if the authorization server preserves extra parameters. The safest design is a callback path whose only job is to process the OAuth response and which never redirects to a user-supplied destination.

```mermaid
flowchart TD
    A["Attacker starts flow with trusted client"] --> B["AS issues code for attacker account"]
    B --> C["Code sent to registered callback"]
    C --> D{"Callback forwards on user input"}
    D -->|"Yes"| E["Code delivered to attacker site"]
    D -->|"No"| F["Client validates state"]
    F --> G{"State matches session"}
    G -->|"No"| H["Reject response"]
    G -->|"Yes"| I["Exchange code safely"]
```

The diagram shows two distinct failure points. An open redirector leaks the code before validation. A missing state check accepts a code that arrived legitimately at the callback but belongs to another transaction.

## 4. Defences

### 4.1 State

Generate a random value per transaction, store it in the session, and compare it on the callback. Reject missing or mismatched values. This is the primary OAuth-specific defence.

### 4.2 Exact redirect URI matching

Register exact strings and never accept a user-supplied redirect URI at authorization time. The authorization server compares the entire string. See [[21-Redirect-URI-Validation]].

### 4.3 SameSite cookies

The `SameSite` cookie attribute tells the browser whether to send a cookie on cross-site requests. `Lax` sends cookies on top-level navigations but not on most subrequests. `Strict` is stronger but can break legitimate flows that return from another site. For an OAuth callback reached by a top-level navigation, `Lax` is usually the compatible choice; the application must still check state.

### 4.4 Framework CSRF tokens

Django, Spring Security, Rails, and other frameworks provide CSRF tokens for form submissions. These protect state-changing endpoints such as profile updates. They do not replace state on the OAuth callback, because the callback is a different endpoint with different semantics.

### 4.5 Referrer and origin checks

Checking the `Referer` or `Origin` header can add defence in depth, but these headers may be stripped by privacy features or proxies. Do not rely on them as the primary control. For browser-only clients, an allowlist of expected origins is useful when the header is present.

## 5. Security analysis

| Threat | Mechanism | Primary control |
|---|---|---|
| Login CSRF via callback injection | Cross-site GET to callback with attacker's code | Random single-use state |
| Code leakage via open redirector | Callback forwards to external URL | Exact redirect URI, non-forwarding callback |
| Session riding on state-changing endpoints | Cross-site POST with session cookie | Framework CSRF token |
| Cross-subdomain cookie abuse | Cookie shared across subdomains | Cookie scoping, SameSite, state |
| Referrer-based leakage | Code in URL copied to third party | Referrer-Policy, short-lived code |

Residual risk: a state value in a URL can leak through referrer headers when the callback page loads third-party resources. Set `Referrer-Policy: no-referrer` or `strict-origin-when-cross-origin` on the callback response, and avoid third-party scripts on that page.

## 6. Practical implementation

### 6.1 Django callback with framework and OAuth protections

```python
import os
import secrets
from django.http import HttpResponse, HttpResponseBadRequest
from django.views.decorators.csrf import csrf_protect
from authlib.integrations.django_client import OAuth

oauth = OAuth()
oauth.register(
    name="lab_as",
    client_id=os.environ["OAUTH_CLIENT_ID"],
    client_secret=os.environ.get("OAUTH_CLIENT_SECRET"),
    server_metadata_url=os.environ["OAUTH_METADATA_URL"],
)


def login(request):
    state = secrets.token_urlsafe(32)
    request.session["oauth_state"] = state
    return oauth.lab_as.authorize_redirect(
        request, os.environ["OAUTH_REDIRECT_URI"], state=state
    )


def callback(request):
    expected = request.session.pop("oauth_state", None)
    received = request.GET.get("state")
    if not expected or not received or not secrets.compare_digest(expected, received):
        return HttpResponseBadRequest("Invalid state")
    token = oauth.lab_as.authorize_access_token(request)
    request.session["token"] = token
    response = HttpResponse("Authorization complete")
    response["Referrer-Policy"] = "no-referrer"
    return response


@csrf_protect
def update_profile(request):
    if request.method != "POST":
        return HttpResponseBadRequest("POST required")
    return HttpResponse("Profile updated")
```

Explanation: the callback checks state before exchanging the code. The response sets a restrictive Referrer-Policy so the code in the callback URL is not sent to third parties. The profile update endpoint uses Django's CSRF protection, which is separate from OAuth state.

Prerequisites: Python 3.10+, Django 5.x, Authlib 1.x. Install with `pip install django authlib`. Configure `SESSION_COOKIE_SECURE`, `SESSION_COOKIE_HTTPONLY`, and `SESSION_COOKIE_SAMESITE = "Lax"`. This code is `NOT_TESTED` here.

### 6.2 Redirect allowlist for application URLs

When an application must support a "return to" URL after login, validate it against an allowlist instead of forwarding anything.

```python
from urllib.parse import urlparse

ALLOWED_HOSTS = {"app.example.test"}


def safe_return_url(candidate: str | None) -> str:
    if not candidate:
        return "/dashboard"
    parsed = urlparse(candidate)
    if parsed.scheme not in ("https", "") or parsed.netloc not in ALLOWED_HOSTS:
        return "/dashboard"
    if parsed.path.startswith("/oauth/"):
        return "/dashboard"
    return candidate
```

Explanation: only HTTPS URLs on an allowed host are accepted. A relative URL with no host is allowed. Paths under `/oauth/` are excluded so that an attacker cannot create a loop through the callback handler. This helper protects application navigation, not the OAuth `redirect_uri` parameter; that value must still be fixed at registration.

### 6.3 Express session cookies

```javascript
import session from "express-session";

app.use(
  session({
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
      secure: true,
      httpOnly: true,
      sameSite: "lax",
      maxAge: 3600000,
    },
  })
);
```

Explanation: `secure` requires HTTPS, `httpOnly` blocks script access, `sameSite: "lax"` limits cross-site sending, and `maxAge` bounds the session. Dependencies: `express-session`. Install with `npm install express-session`. This is `NOT_TESTED` here.

## 7. Advanced considerations

### 7.1 Login CSRF versus session riding

Session riding is the classic CSRF where an attacker causes a state change in a logged-in session. Login CSRF is different: the attacker causes the victim to log in as the attacker. Both are possible in an OAuth client. Framework CSRF tokens address session riding on form endpoints. State addresses login CSRF on the callback.

### 7.2 Silent authorization

A client may start a silent authorization request in an iframe to renew a session. These requests still need state, and the callback page must not be framed by arbitrary sites. Set `Content-Security-Policy: frame-ancestors` on the callback to allow only expected origins. If the provider requires third-party cookies for silent renewal, check current browser behaviour, because it changes frequently.

### 7.3 SameSite and cross-site login

`SameSite=Strict` can prevent the session cookie from being sent when the user returns from the authorization server via a top-level navigation, breaking the login flow. Use `Lax` unless the flow is same-site. Test with the browsers the application supports.

### 7.4 Open redirector discovery

Review every endpoint that redirects based on input. Common examples are `next`, `return_to`, `redirect`, and `url` parameters. Check that each value is validated against an allowlist. Scan the registered redirect URIs for paths on those endpoints. A redirect URI that points to a redirector is a finding even if the current handler is safe, because future code changes can break it.

### 7.5 Current guidance

RFC 9700 requires exact redirect URI matching and recommends state for authorization requests. It also notes that PKCE helps mitigate code injection. The combination of state, exact matching, and PKCE is the current baseline. See [[30-RFC-9700-OAuth-Security-BCP]].

## 8. Common mistakes and misconceptions

- Relying on SameSite cookies instead of state.
- Using `SameSite=Strict` and wondering why the callback loses the session.
- Treating a framework CSRF token as sufficient for the OAuth callback.
- Registering a redirect URI that points to a general-purpose redirector path.
- Accepting `redirect_uri` from a login link.
- Checking the `Referer` header as the only defence.
- Leaving third-party analytics scripts on the callback page.

## 9. Summary

CSRF in OAuth injects responses into a victim's session; open redirectors leak codes to attacker-controlled sites. Use random single-use state on every authorization request, exact redirect URI matching at both client and server, a callback path that never forwards, SameSite cookies with a compatible policy, and a restrictive Referrer-Policy. Keep application return URLs on an allowlist and keep framework CSRF tokens for form endpoints.

## 9. Background: browser security model

To understand CSRF, a learner needs one browser fact. Cookies are attached to requests based on the destination, not on who caused the request. If a page at `evil.example.net` contains an image tag pointing to `app.example.test/oauth/callback?code=...`, the browser sends that request with the user's cookies for `app.example.test`. The application cannot tell from the cookie alone whether the user clicked a link or a remote page triggered the request.

The SameSite attribute was added to give applications some control. `SameSite=Lax` stops cookies from being sent on most cross-site subrequests, but still sends them on top-level navigations. An OAuth callback is a top-level navigation, so Lax is compatible but not a complete defence. `SameSite=Strict` breaks many login flows. Framework CSRF tokens solve the general problem for form posts by requiring a value the attacker cannot read. OAuth state is the equivalent for the authorization callback.

Open redirectors have a similar history. Applications often implement a `next` parameter to improve user experience after login. Over time, security researchers found that these parameters were being used to phish users and to launder OAuth codes. The fix is an allowlist of destinations and, for OAuth, exact redirect URI registration.

> [!note]+ Current guidance
>
> RFC 9700 requires exact redirect URI string matching and recommends state. Modern browser defaults already set `SameSite=Lax` for cookies without an explicit attribute, but applications should set it explicitly and test the login flow.

## 10. Worked attack walkthrough

The following lab uses synthetic accounts and an isolated client and authorization server.

Setup: a client registers `https://app.example.test/oauth/callback` correctly. For the first test, temporarily remove the state check.

Step 1: the attacker signs in as their own synthetic user and completes an authorization flow up to the callback, capturing the URL with the code.

Step 2: in a different browser profile representing the victim, visit the captured URL. With state removed, the client exchanges the code and the victim's session now belongs to the attacker's identity. This is login CSRF.

Step 3: restore the state check and repeat with a fresh code. The victim profile has no matching stored state, so the client rejects the callback. No token request occurs.

Step 4: add a redirector path on the client host, for example `/go?next=`, and register it as an additional redirect URI in a second test client. Obtain a code for that client and observe that the redirector forwards it to an external destination. Remove the registration and confirm that the authorization server now rejects the request.

Record status codes and whether a session was created. Do not record token values. These are `NOT_TESTED` procedures here; a related exercise is in [[PKCE-Flow-Lab]].

## 11. Logging and detection

Log failed callback attempts with a reason category, a hash of the state value, the client identifier, and a coarse network location. Do not log the code. A sudden increase in state mismatches suggests automated injection attempts.

Log every registration change to redirect URIs, including who made the change. A new URI pointing to a redirector path should trigger review. Combine this with periodic scans of application routes that redirect based on query parameters.

Set `Referrer-Policy: no-referrer` on the callback page so that a code in the URL is not leaked to third parties when the page loads external resources. A code is short lived and single use, but leakage still provides a race window.

## 12. Validation checklist for reviewers

1. Does every authorization request carry a fresh random state?
2. Is state stored server-side, bound to the session, and removed on use?
3. Is a missing state value rejected?
4. Is the redirect URI a fixed configured value?
5. Is the callback path dedicated and free of redirects based on input?
6. Are all `next` and return URLs validated against an allowlist?
7. Are session cookies marked Secure, HttpOnly, and SameSite=Lax or stricter?
8. Do form endpoints use the framework's CSRF token?
9. Is Referrer-Policy set on the callback response?
10. Are failed callbacks logged without token values?
11. Are redirect URI registrations reviewed and monitored?
12. Is the client free of third-party scripts on the callback page?

A "no" on items 2, 3, or 5 should block deployment.

## 13. Relationship to the token lifecycle

CSRF and redirect controls act before a token exists. They decide whether the authorization code is delivered to the right place and accepted by the right transaction. Once the code is exchanged, later controls such as audience validation and sender constraint take over.

```mermaid
flowchart TD
    A["Client creates state and fixed redirect URI"] --> B["Authorization request"]
    B --> C["AS validates exact redirect and issues code"]
    C --> D["Callback with code and state"]
    D --> E{"State matches session"}
    E -->|"No"| F["Reject before token request"]
    E -->|"Yes"| G["Exchange code with PKCE"]
    G --> H["Token issued and validated"]
```

Related controls are in [[20-State-Parameter]], [[21-Redirect-URI-Validation]], [[26-Authorization-Code-Injection]], and [[30-RFC-9700-OAuth-Security-BCP]].

## 14. Referrer and history leakage

An authorization code arrives in a URL. Browsers record visited URLs in history, and they send a referrer when a page loads resources from another origin. If the callback page loads a third-party script, image, or font, the full callback URL may be sent to that third party as the referrer. The code is short lived and single use, but a fast attacker can still exchange it before it is consumed.

Set `Referrer-Policy: no-referrer` or `strict-origin-when-cross-origin` on the callback response. Do not load third-party resources on the callback page; the page should immediately validate state and redirect to a clean application route. Use a POST-based callback only if the authorization server supports form_post, and still check state.

The implicit grant was especially exposed to this problem because the access token itself was in the fragment. RFC 9700 states that the implicit grant SHOULD NOT be used. With the authorization code grant, the leaked value is a short-lived code that also requires a verifier and client authentication to exchange. See [[19-Legacy-Grant-Types-and-Status]].

## 15. Redirector inventory procedure

A reviewer should inventory forwarding endpoints as part of OAuth hardening.

1. Search the application routes for parameters named `next`, `return`, `return_to`, `redirect`, `redirect_uri`, `url`, and `target`.
2. For each route, inspect how the value is validated. An allowlist of exact paths or hosts is acceptable; a suffix or prefix check is not.
3. Check whether any registered OAuth redirect URI points at one of these routes. Remove it if so.
4. Confirm that the callback route itself performs no forwarding based on request parameters.
5. Confirm that internal forwarding cannot reach an external host through a protocol-relative URL such as `//evil.example.net`.
6. Add a regression test that attempts to forward to an external host and asserts a safe fallback.

Record the route, parameter, validation method, and finding status. This is a code review procedure; no live external system is involved.

## 16. Testing checklist

Use an isolated client and authorization server with synthetic accounts.

1. Start a flow, copy the callback URL, and open it in a browser profile with no pending state. Expect rejection.
2. Visit the callback with an unknown state value. Expect rejection.
3. Visit the callback with no state value. Expect rejection.
4. Confirm that `SameSite=Lax` does not break the legitimate login flow.
5. Attempt a cross-site form POST to a profile update endpoint. Expect the framework CSRF token to reject it.
6. Attempt to use a redirector path as the OAuth redirect URI. Expect rejection by the server.
7. Supply an external host in an application `next` parameter. Expect a safe fallback.
8. Inspect the callback response headers for a restrictive Referrer-Policy.

Record status codes and reason categories only. These are `NOT_TESTED` procedures here.

## 17. Subdomain and cookie scope considerations

Cookies are scoped by domain and path. A cookie set for `example.test` is sent to every subdomain unless the application restricts it. If an attacker finds a cross-site scripting issue or an open redirector on a subdomain, that location can influence a request that carries the main application's session cookie. Scope cookies as narrowly as possible, using a host-only cookie for the exact application hostname.

Do not place the OAuth callback on a different subdomain from the application session unless the flow is designed for it. Cross-subdomain callbacks complicate both cookie scope and SameSite behaviour. A callback on the same host as the session keeps the browser's cookie rules simple and reduces the number of places that handle codes.

> [!note]+ Development environments
>
> Local development often uses `localhost` with several ports. Ports are not part of cookie scoping, so two applications on different ports share cookies. Use separate hostnames such as `app.dev.test` and `other.dev.test` to isolate sessions during testing.

## 18. Threat model of the callback

Spoofing: an attacker injects a response into a victim session. State prevents it. Tampering: a modified state is rejected. Repudiation: failed callbacks are logged with state digests. Information disclosure: a code in a URL can leak through referrers; use a restrictive policy and avoid third-party scripts. Denial of service: rate limit callbacks and expire pending transactions. Elevation of privilege: an open redirector on the client host can leak a code; exact registration and a dedicated callback path prevent it.

## 19. Decision record

```yaml
state: random_single_use
cookie_samesite: lax
cookie_secure: true
cookie_httponly: true
callback_path: dedicated_no_forwarding
return_url_policy: allowlist
referrer_policy: no-referrer
framework_csrf: enabled_on_forms
```

Explanation: the record makes the policy reviewable. See [[30-RFC-9700-OAuth-Security-BCP]].

## 20. Migration to hardened callbacks

Add state first. Then set cookie attributes explicitly and test the login flow, because Strict can break it. Inventory forwarding endpoints and add allowlists. Confirm no registered redirect URI points at a forwarder. Set Referrer-Policy on the callback response and remove third-party scripts from that page.

## References

- [RFC 9700 — OAuth 2.0 Security Best Current Practice (BCP 240)](https://www.rfc-editor.org/rfc/rfc9700) — IETF. January 2025. Accessed 2026-11-27.
- [RFC 6749 — The OAuth 2.0 Authorization Framework, Sections 3.1.2.3 and 10.12](https://www.rfc-editor.org/rfc/rfc6749) — IETF. Accessed 2026-11-27.
- [OWASP — Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [OWASP — Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [MDN — SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — MDN Web Docs. Accessed 2026-11-27.
- [MDN — Referrer-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy) — MDN Web Docs. Accessed 2026-11-27.
