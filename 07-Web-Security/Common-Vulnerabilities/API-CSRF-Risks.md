---
title: API CSRF Risks
aliases:
  - CSRF in APIs
  - REST API CSRF
tags:
  - web-security
  - csrf
  - api
  - rest
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API CSRF Risks

> [!info]+ Key idea
>
> An API that authenticates with cookies can be vulnerable to CSRF just like a web page. Bearer tokens in headers reduce the risk because browsers do not attach them automatically. The authentication design decides whether CSRF protection is needed.

## 1. Fundamentals

Many application programming interfaces, often shortened to APIs, use cookie-based sessions. A browser calls the API from the same site. The browser attaches the session cookie. A hostile page can trigger a request to that API. If the API accepts the request without an intent signal, CSRF occurs.

Other APIs use bearer tokens. The client stores a token and sends it in an `Authorization` header. A browser does not attach this header automatically. A hostile page cannot read the token from another origin. This design removes the classic CSRF condition.

The trade-off is token theft. Script on the same origin can read a token in local storage. A Content Security Policy and Trusted Types reduce that risk. A cookie with HttpOnly cannot be read by script but needs CSRF protection. No option removes both risks. Understand the trade-off before choosing.

### 1.1 Why APIs are often overlooked

Developers may assume that an API is safe because it does not render HTML. CSRF does not need HTML. It needs a state-changing endpoint and an automatically sent credential. A JSON endpoint with a cookie session has both. See [[CSRF-Fundamentals]].

The response format is irrelevant. A JSON body is just a response. An XML response is just a response. The Same-Origin Policy limits reading them. It does not limit causing the request. The flaw lives in the request side.

### 1.2 A short history

Early APIs were often called from server-side clients. Cookies were less common. As single-page applications grew, APIs began to use cookie sessions for convenience. CSRF flaws followed. Modern guidance recommends explicit token handling or strict SameSite settings.

> [!warning]+ Lab scope only
>
> All examples here use localhost APIs with dummy data. Do not send forged requests to any API you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 Cookie-based API authentication

A browser logs in. The server sets a session cookie. Script calls the API with `fetch`. The request uses `credentials: include`. The browser attaches the cookie. A hostile page can also cause a request to that API. The token check becomes essential.

### 2.2 Bearer token authentication

The client stores a token in memory or local storage. It sends the token in a header. The browser does not attach the header automatically. A hostile page cannot read local storage across origins. This design stops classic CSRF. It introduces token theft risk through XSS. See `04-Cryptography/` for token concepts.

### 2.3 CORS does not stop the request

Cross-Origin Resource Sharing, shortened to CORS, controls whether script can read a response. A `fetch` request may be blocked from reading. The request can still reach the server. A simple form request is not subject to preflight. An API must not rely on CORS for CSRF protection.

A preflight is an OPTIONS request sent before some cross-origin requests. The server can reject it. That prevents the main request from being sent by script. But a form submission does not use preflight. A simple GET or POST can still reach the API. Treat CORS as read protection only.

### 2.4 Request and response flow

The attacker triggers a request to an API endpoint. The browser attaches a cookie. The server validates the session and acts.

```mermaid
flowchart TD
    A["Attacker page triggers API call"] --> B["Browser attaches session cookie"]
    B --> C["API validates session"]
    C --> D{"Token or Origin check?"}
    D -- "No" --> E["State change occurs"]
    D -- "Yes" --> F["Request rejected"]
```

The decision at step four is the control. A bearer-token API does not reach step two in the classic form.

The diagram assumes a browser client. A server-side client has no cookie jar from a victim. It sends its own credentials. CSRF is a browser problem. Threat models for machine clients focus on key storage and authorization instead.

### 2.5 Vulnerable and secure Express API code

```javascript
// Label: deliberately vulnerable Express API, lab use only.
app.post("/api/transfer", async (req, res) => {
  await moveDummyFunds(req.body.from, req.body.to);
  res.json({ ok: true });
});

// Label: secure Express API with a token and origin check.
app.post("/api/transfer-safe", checkOrigin, validateCsrf, async (req, res) => {
  await moveDummyFunds(req.body.from, req.body.to);
  res.json({ ok: true });
});
```

The secure route requires both an origin check and a token. The middleware runs before the handler.

The vulnerable route accepts any POST. A hostile page can call it with credentials. The server sees a valid session. It performs the transfer. The response is hidden by the Same-Origin Policy. The damage is already done.

The secure route demonstrates defense in depth. The origin check filters obvious cross-site traffic. The token check proves intent. A request must pass both. Losing one layer still leaves the other.

### 2.6 Django REST Framework example

```python
# Label: secure Django REST Framework view.
from rest_framework.decorators import api_view
from rest_framework.response import Response

@api_view(["POST"])
def api_transfer(request):
    # SessionAuthentication enforces CSRF for unsafe methods.
    move_dummy_funds(request.data["from"], request.data["to"])
    return Response({"ok": True})
```

Django REST Framework's session authentication enforces CSRF. Token authentication does not need it. Know which authentication class applies to each view.

A view can have several authentication classes. The first that succeeds determines the user. If token auth succeeds, session CSRF checks may not apply. Review the order. A mixed configuration can create a gap that is hard to see.

Test each endpoint with a cookie and with a header. Confirm the expected behaviour. Add the test to the suite. This catches a change in authentication order.

### 2.7 Graph and mutation endpoints

GraphQL endpoints often accept mutations over POST. A cookie-authenticated GraphQL API is vulnerable to CSRF. Protect the endpoint with a token. A query endpoint that only reads is less interesting. A mutation that changes data is a target. See [[GraphQL-Security-Issues]].

## 3. Security analysis

### 3.1 Root cause

The root cause is an API that accepts ambient credentials for state changes. The transport format does not matter. JSON is not a defence.

### 3.2 Affected component

The affected component is API authentication and request middleware. Any state-changing endpoint with cookie auth is in scope.

### 3.3 Prerequisites

The victim must be authenticated. The API must accept a cross-site request. The cookie must be sent. No token check may exist.

A bearer-token API changes the prerequisites. The attacker cannot cause the header to be added. The cookie may still be sent if the API uses both mechanisms. Review mixed authentication carefully. The credential that actually authorizes the request decides the risk.

### 3.4 Impact

The impact includes unauthorized changes. An attacker can create records, change settings, or perform transactions. The API response is hidden by the Same-Origin Policy. The change still happens.

### 3.5 Detection

Review authentication classes. Test a state-changing request without a token. Check SameSite settings. Monitor cross-origin requests with cookies.

## 4. Prevention and mitigation

### 4.1 Primary controls

Use bearer tokens with headers where possible. If cookies are used, require CSRF tokens. Set SameSite on cookies. Check the Origin header.

### 4.2 Secondary controls

- Use safe HTTP methods.
- Validate content types.
- Re-authenticate for sensitive actions.
- Log rejected requests.
- Keep libraries patched.

### 4.3 Common mistakes

A common mistake is to assume CORS prevents CSRF. Another is to use session cookies without tokens. A third is to place a bearer token in local storage on a site with XSS. A fourth is to forget GraphQL mutations.

A fifth mistake is to apply protection only to JSON routes. A form-encoded endpoint can be called cross-site too. A sixth is to exempt an internal API that is reachable from the browser. A seventh is to log tokens in request logs. Sanitize logs before storage.

## 5. Practical implementation in the lab

### 5.1 Environment

Run an Express API on `127.0.0.1`. Use dummy accounts. Record the framework version. Use a local browser for cookie tests.

```bash
curl -s -X POST "http://127.0.0.1:3000/api/transfer" \
  -H "Content-Type: application/json" \
  -d '{"from":"dummy-a","to":"dummy-b"}'
```

Explain the command. It sends a JSON POST to the lab API. The body contains dummy accounts. Illustrative output is `{"ok":true}`. It was not captured from a live service.

### 5.2 Testing the boundary

In your own lab, send the request with and without a token header. Confirm the first succeeds and the second is rejected. Record both status codes.

### 5.3 Verification checklist

1. Confirm the authentication mode.
2. Confirm cookie APIs require tokens.
3. Confirm SameSite is set.
4. Confirm Origin checks run.
5. Confirm GraphQL mutations are covered.

### 5.4 Recording evidence

Record the authentication scheme, the request headers, and the status code. State that output is illustrative if you did not capture it. Note whether a token or cookie was present. A precise record supports a remediation report.

### 5.5 Troubleshooting the lab

- If the token is rejected, check the header name.
- If the request succeeds without a token, check middleware order.
- If CORS is blocking, check the allowed origins.

## 6. Advanced topics

### 6.1 Token storage trade-offs

A bearer token in memory is safer against theft but disappears on reload. A token in local storage survives reloads but is readable by XSS. A cookie with HttpOnly is safer against XSS but needs CSRF protection. Choose based on the threat model.

### 6.2 Microservice boundaries

An API gateway may authenticate a request and pass it to internal services. CSRF protection should be applied at the edge where the browser request arrives. Internal services can trust the gateway. Do not repeat token logic inconsistently across services.

### 6.3 Mobile and desktop clients

A native client can store a token in a secure store. It sends the token in a header. It is not subject to browser CSRF in the same way. A hostile web page cannot cause the native client to send its token. This is a major advantage of bearer tokens.

A native client may use an embedded browser for login. The login flow can set cookies. Protect the callback endpoint. A token exchange that uses a cookie session can be vulnerable. Keep the exchange short and require a PKCE verifier where applicable.

### 6.4 API gateways

A gateway can centralize CSRF checks. It can verify a token for every state-changing route. It can also enforce Origin rules. This reduces the chance that one service forgets. Configure the gateway with a clear list of safe methods.

A gateway must not strip the headers needed for validation. Test the deployed path, not only the service in isolation. A proxy that removes Origin can silently weaken the check.

### 6.6 Relationship to other notes

The base flaw is in [[CSRF-Fundamentals]]. Framework support is in [[CSRF-Framework-Protection]]. GraphQL risks are in [[GraphQL-Security-Issues]]. The API Security Top 10 2023 is covered in the OWASP module of this chapter's plan.

### 6.7 Secure development practices

Set authentication explicitly per endpoint. Add tests that omit tokens. Review GraphQL mutations. Keep CORS narrow. Monitor cross-origin requests.

### 6.8 Defense in depth summary

Bearer tokens or CSRF tokens are primary. SameSite and Origin checks support them. Only an intent signal removes the root cause.

API CSRF belongs to the CSRF family in the OWASP Top 10 2025 context. See [[CSRF-Framework-Protection]] for middleware and [[Origin-and-Referer-Validation]] for header checks. GraphQL-specific controls are in [[GraphQL-Security-Issues]].

### 6.9 Authentication decision matrix

The CSRF risk depends on where the credential comes from.

| Credential | Sent automatically | CSRF risk | XSS risk |
|---|---|---|---|
| Session cookie | Yes | High if no token | HttpOnly reduces reading |
| Bearer in header | No | Low | High if stored in JS |
| API key in header | No | Low | High if stored in JS |
| mTLS certificate | Yes at transport | Low | Not readable by script |

A cookie session needs a token. A bearer header avoids classic CSRF but needs careful storage. Mutual TLS is strong but harder to deploy in a browser. Choose the design that fits the client.

### 6.10 Content type checks

Some APIs accept form data, JSON, and text. A cross-site form can send certain content types. A JSON request usually needs script. A strict content type check can reduce the attack surface. Reject unexpected types on state-changing routes.

This is a supporting control. A script on a hostile page can still set a JSON content type with `fetch`. The browser may add a preflight. A permissive CORS policy can let it through. Keep the token check.

### 6.11 Stateless APIs and the OWASP API Top 10

The OWASP API Security Top 10 2023 covers API-specific risks. Broken authentication and broken function level authorization are relevant. CSRF appears when the API uses browser cookies. An API designed only for machine clients has a different threat model.

Read the API Security Top 10 2023 category names carefully. API1 is broken object level authorization. API2 is broken authentication. API5 is broken function level authorization. These are distinct from CSRF. Do not conflate them.

### 6.12 Detection engineering

Log the authentication scheme per request. Alert when a cookie-authenticated state change has no token. Alert on cross-origin requests with credentials. Alert when an unexpected content type reaches a mutation endpoint. These rules catch both attacks and configuration errors.

### 6.13 Testing matrix

Use a small matrix when testing your own API.

| Test | Cookie API | Bearer API |
|---|---|---|
| Missing token | Rejected | Not applicable |
| Cross-origin with cookie | Rejected | Not applicable |
| Request without Authorization | Not applicable | Rejected |
| GraphQL mutation without token | Rejected | Not applicable |
| GET with side effect | No change | No change |

Record the status codes. A secure API rejects the negative cases.

### 6.14 Remediation workflow

Document the authentication mode per endpoint. Add token checks for cookie APIs. Set SameSite. Add Origin checks. Keep CORS narrow. Add tests that omit credentials. Review GraphQL mutations.

## 7. Summary

APIs with cookie authentication are vulnerable to CSRF. Bearer tokens in headers avoid the classic condition. Use tokens, SameSite, and Origin checks for cookie APIs. Test only in a local lab.

> [!important]+ Key takeaway
>
> CORS protects reading, not sending. A JSON API still needs CSRF protection when it uses cookies.

## 8. Review and Response

### 8.1 Authentication audit

List each endpoint and its authentication class. Mark cookie-based endpoints as requiring CSRF protection. Mark bearer-token endpoints as relying on header transport. Confirm that mixed classes do not create a gap. The first class that succeeds decides the behaviour.

### 8.2 GraphQL mutations

List every mutation. Confirm each is protected when cookie authentication is used. A query-only endpoint is less interesting. A mutation changes state. Treat it like any other state-changing route. Add a test that omits the token.

### 8.3 Response sequence

When a flaw is reported, add token validation for the endpoint. Set SameSite. Add an Origin check. Keep CORS narrow. Add a regression test. Review other cookie-authenticated endpoints. Close the finding when a forged request is rejected.

### 8.4 Residual risk

A bearer token in local storage can be stolen by XSS. A permissive CORS policy can allow custom headers. An internal API may be reachable from the browser. Review these cases. The credential transport decides the CSRF risk, but other flaws can reintroduce it.

## 9. Deployment Checklist

1. Confirm the authentication scheme is documented for every endpoint.
2. Confirm cookie-authenticated endpoints require CSRF tokens.
3. Confirm bearer-token endpoints never rely on automatically sent headers.
4. Confirm mixed authentication classes are reviewed for gaps.
5. Confirm CORS allowed origins are narrow and explicit.
6. Confirm a CORS preflight is not treated as a CSRF control.
7. Confirm GraphQL mutations are protected like any other write.
8. Confirm unexpected content types are rejected on write routes.
9. Confirm tokens are not logged in request logs.
10. Confirm a regression test omits the token on each cookie endpoint.
11. Confirm a test sends a cross-origin request with credentials.
12. Confirm SameSite is set on session cookies.
13. Confirm an Origin check is applied at the edge.
14. Confirm gateway configuration does not strip required headers.
15. Confirm internal services trust the gateway only after validation.
16. Confirm token storage matches the threat model.
17. Confirm the lab records authentication mode, headers, and status codes.
18. Confirm the OWASP API Security Top 10 2023 names are used correctly.

## 10. Extended Notes

### 10.1 Machine clients versus browsers

A machine client stores its own credentials. It does not inherit a victim's cookie jar. Classic CSRF does not apply to it. Key storage and authorization are the concerns. A browser client using the same API may still be exposed. Document which clients exist for each endpoint.

### 10.2 Header transport and XSS

A bearer token in a header avoids automatic sending. It may be stored in local storage where script can read it. An XSS flaw then steals it. A cookie with HttpOnly resists theft but needs CSRF protection. Choose based on the dominant risk and add the matching defence.

### 10.3 API inventory

Maintain a list of every endpoint with method, authentication, and state effect. Mark each as safe or state-changing. Mark the credential transport. The inventory makes review possible. It also shows which endpoints need a token test.

### 10.4 Reporting a finding

A report should name the endpoint and the authentication class. It should explain why the credential is sent automatically. It should recommend a token or a change of transport. It should avoid conflating CSRF with object level authorization. Precise terminology matters.

## References

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) — OWASP. Version: 2023. Accessed 2026-11-26.
- [MDN: Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) — Mozilla. Version: current. Accessed 2026-11-26.
- [Django REST Framework: Authentication](https://www.django-rest-framework.org/api-guide/authentication/) — Django REST Framework project. Version: current. Accessed 2026-11-26.
- [Express CORS middleware](https://github.com/expressjs/cors) — Express project. Version: current. Accessed 2026-11-26.
- [PortSwigger CSRF](https://portswigger.net/web-security/csrf) — PortSwigger. Version: current. Accessed 2026-11-26.
