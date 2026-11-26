---
title: Open Redirects
aliases:
  - Unvalidated Redirect
  - Open Redirect Vulnerability
tags:
  - web-security
  - input-validation
  - phishing
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Open Redirects

> [!info]+ Key idea
>
> An open redirect occurs when an application sends a user to a destination taken from user input without validation. Attackers abuse the trusted site to send victims to a malicious page. The fix is to accept only relative paths or a strict allowlist of trusted destinations.

## 1. Definition and purpose

A redirect tells the browser to go to another address. Applications use redirects after login, after form submission, and when a resource has moved. An open redirect exists when the destination comes from a request parameter and is not restricted.

For example, a login page may accept `?next=https://evil.example` and send the user there after a successful login. The attacker can craft a link that appears to point to a trusted site but lands on a fake login page.

> [!note+] Why it matters
>
>An open redirect is often rated low on its own. It becomes serious when combined with phishing, token leakage, or OAuth flows. A redirect to a malicious site from a trusted domain gives the attacker credibility. See [[OAuth-Implementation-Mistakes]] for redirect URI abuse.

### Common locations

- Login and logout flows with a `next`, `return`, or `redirect` parameter.
- Password reset and email verification links.
- Multi-step forms that return to a previous page.
- Error handlers that redirect based on a referrer.
- Application programming interface (API) endpoints that return a URL.

## 2. Fundamentals: how a redirect works

The server sends a `3xx` status code with a `Location` header. The browser follows it.

```http
HTTP/1.1 302 Found
Location: https://example.test/dashboard
```

If the `Location` value is built from user input, the attacker controls where the browser goes. The browser trusts the header because it came from the site the user visited.

```mermaid
flowchart TD
  A["Attacker crafts link with external destination"] --> B["Victim clicks trusted domain link"]
  B --> C["Server builds Location from input"]
  C --> D["Browser follows to attacker site"]
  D --> E["Phishing page or token capture"]
```

The diagram shows why the trusted domain matters. The user sees a link to a site they know, then lands somewhere else.

## 3. Technical internals: bypass techniques

Attackers find many ways to smuggle an external address into a parameter.

- A full absolute uniform resource locator (URL): `https://evil.example`.
- Protocol-relative URL: `//evil.example`, which inherits the page scheme.
- Encoded characters: `%2f%2fevil.example`.
- Backslash tricks: `https:\\evil.example` in some parsers.
- Whitespace and control characters that a browser strips but a filter misses.
- Subdomain tricks: `https://trusted.example.evil.example`.
- Prefix checks that only verify the string starts with the trusted domain.
- Suffix tricks that rely on a naive string match.

A defence based on rejecting the word `http` is fragile. Use a structured approach: parse the value and compare its scheme, host, and path against rules.

## 4. Root cause and affected components

The root cause is treating a destination string as data rather than as a security-sensitive instruction. A redirect changes the user's context and may carry them across a trust boundary.

Affected components:

- Login and logout handlers.
- Middleware that stores a requested path for later redirect.
- Link generators and template helpers.
- OAuth and single sign-on (SSO) callback handlers.
- Error and maintenance pages.

## 5. Prerequisites and impact

The attacker needs a link that a victim will click and an endpoint that accepts a destination parameter. No account is necessarily required.

Impact is phishing credibility, credential theft when the destination mimics a login page, token leakage when fragments or query values are carried over, and abuse of OAuth flows. In some chains, an open redirect becomes account takeover.

## 6. Request and response flow

Illustrative vulnerable request:

```http
GET /login?next=https://evil.example/phish HTTP/1.1
Host: 127.0.0.1:3000
```

Illustrative vulnerable response:

```http
HTTP/1.1 302 Found
Location: https://evil.example/phish
```

Illustrative corrected response after login success:

```http
HTTP/1.1 302 Found
Location: /dashboard
```

These examples use a lab host and a dummy external name.

## 7. Detection

Testing in an authorized lab:

1. Identify every parameter that influences a redirect.
2. Supply a full external URL and observe the response.
3. Try protocol-relative and encoded forms.
4. Try a trusted domain as a subdomain of an attacker-like name.
5. Confirm that after the fix only local paths or allowlisted hosts are accepted.
6. Test login and logout flows, because they are the most common locations.
7. Confirm invalid destinations produce a safe default rather than an error that still redirects.

Illustrative Python check:

```python
# Illustrative only. Local lab target, no redirects followed.
import requests
payloads = ["https://evil.example", "//evil.example", "/%2f%2fevil.example"]
for p in payloads:
    r = requests.get("http://127.0.0.1:3000/login",
                     params={"next": p}, allow_redirects=False)
    print(p, "->", r.headers.get("Location"))
```

A secure application never returns an external host in `Location`. The external name is illustrative.

## 8. Prevention and mitigation

### Prevention

- Prefer relative paths that begin with a single `/` and no `//`.
- If absolute URLs are required, compare the parsed host against a strict allowlist.
- Validate the scheme, host, and path with a URL parser, not string matching.
- Reject userinfo in URLs and unusual schemes such as `javascript:`.
- Use an indirection map: the client sends a key, the server resolves it to a known path.
- Never copy query strings or fragments to the destination automatically.
- Apply the same validation to OAuth redirect URIs. See [[OAuth-Implementation-Mistakes]].
- Add tests for common bypass forms in continuous integration.

### Mitigation

If an open redirect is found, add validation at the redirect helper so all callers are fixed at once, and review logs for external redirects that may have been used in phishing.

## 9. Practical implementation

### Vulnerable Express.js login

```javascript
// VULNERABLE - lab demonstration only.
app.post("/login", (req, res) => {
  const user = checkCredentials(req.body.username, req.body.password);
  if (!user) return res.status(401).send("Invalid");
  res.redirect(req.body.next || "/dashboard");   // unvalidated
});
```

### Corrected Express.js login

```javascript
// CORRECTED - allow only local relative paths.
function safeRedirect(value) {
  if (!value) return "/dashboard";
  if (typeof value !== "string") return "/dashboard";
  if (!value.startsWith("/") || value.startsWith("//")) return "/dashboard";
  if (value.includes("\\")) return "/dashboard";
  return value;
}

app.post("/login", (req, res) => {
  const user = checkCredentials(req.body.username, req.body.password);
  if (!user) return res.status(401).send("Invalid");
  res.redirect(safeRedirect(req.body.next));
});
```

The helper accepts only a path with one leading slash. It rejects protocol-relative paths and backslashes. A production system should also parse the value and reject control characters.

### Vulnerable Django view

```python
# VULNERABLE - lab demonstration only.
from django.shortcuts import redirect

def login_view(request):
    # after successful authentication
    return redirect(request.GET.get("next", "/dashboard"))
```

### Corrected Django view

```python
# CORRECTED - use Django's url_has_allowed_host_and_scheme.
from django.shortcuts import redirect
from django.utils.http import url_has_allowed_host_and_scheme

def login_view(request):
    target = request.GET.get("next", "/dashboard")
    allowed_hosts = {request.get_host()}
    if not url_has_allowed_host_and_scheme(target, allowed_hosts=allowed_hosts,
                                            require_https=request.is_secure()):
        target = "/dashboard"
    return redirect(target)
```

Django's helper parses the value and checks scheme and host. The allowed host set is built from the current request host. In a deployment with several trusted hosts, list them explicitly in settings.

### Allowlist approach

```python
# CORRECTED - map keys to known destinations.
ALLOWED = {"home": "/dashboard", "settings": "/account/settings"}

def resolve_target(key):
    return ALLOWED.get(key, "/dashboard")
```

The client never supplies a raw address. This is the strongest design when the set of destinations is small.

## 10. Testing method

1. Run the local app with a dummy login.
2. Submit the payload list above as `next`.
3. Confirm none produces an external `Location` header.
4. Confirm a legitimate relative path still works.
5. Confirm encoded and protocol-relative forms are rejected.
6. Repeat for logout and password reset flows.
7. Add the payload list to continuous integration.

Illustrative command:

```bash
curl -s -i -X POST http://127.0.0.1:3000/login \
  -d "username=labuser&password=labpass&next=//evil.example" | head -n 12
```

The `Location` header must not contain `evil.example`. This targets only the lab host.

## 11. Advanced considerations

Redirects after login are common because users expect to return to their original page. Store the intended path in the session when the user first requests a protected page, rather than accepting it from a later query string. This removes the user-controlled parameter entirely.

Single-page applications may perform client-side redirects based on a parameter. The same validation rules apply in JavaScript. Never call `window.location` with unvalidated input.

Header injection can turn a redirect into response splitting if the value contains carriage returns. Modern frameworks reject such characters. See [[HTTP-Response-Splitting]].

> [!important]+ Key takeaway
>
>A redirect destination is an instruction, not ordinary data. Accept only local paths or a strict parsed allowlist. Test the common bypass forms and apply validation in one shared helper so every route benefits.

## 12. Summary

Open redirects send users to attacker-chosen destinations from a trusted site. They enable phishing and OAuth abuse. The root cause is unvalidated destination input. Detect with absolute, protocol-relative, and encoded payloads in a lab. Prevent with relative-path rules, parsed allowlists, indirection keys, and shared validation helpers. Test login and logout flows in every release.

## Background and abuse history

Open redirects have been known since the early web. A login page that accepts a destination parameter is convenient, but it lets an attacker choose where the user lands. The issue was once listed in the OWASP Top 10 as a standalone category. It no longer appears as a top-level category, but it remains a common finding and a useful link in attack chains.

The main abuse is phishing credibility. A link to a trusted domain that redirects to a fake login page looks legitimate to many users. The same mechanism supports token leakage when a fragment or query value follows the redirect. In OAuth, a loose redirect URI can send an authorization code to the attacker.

Attackers have developed many bypasses. Protocol-relative URLs, encoded separators, backslashes, and trusted-domain-as-subdomain tricks all defeat naive string checks. A defence must parse the value and compare structured parts.

## Worked example in a local lab

A lab login page accepts a `next` parameter. A student supplies an external address and observes the `Location` header. The vulnerable version redirects outside the site. After the fix, the application accepts only a path with one leading slash and rejects everything else.

The student then tries protocol-relative and encoded forms. All are rejected. A legitimate relative path still works, confirming the fix does not break the intended workflow.

Illustrative payload comparison:

```python
# Illustrative only. Lab target.
import requests
for p in ["https://evil.example", "//evil.example", "/%2f%2fevil.example"]:
    r = requests.get("http://127.0.0.1:3000/login",
                     params={"next": p}, allow_redirects=False)
    print(p, "->", r.headers.get("Location"))
```

A secure application never returns an external host in Location.

## Safer design patterns

The strongest design removes the parameter entirely. When a user requests a protected page, store the intended path in the session. After login, redirect to that stored value. The client never supplies a destination, so there is nothing to validate.

When a destination must be supplied, use an indirection key. The client sends `target=settings`; the server looks it up in a map of known paths. This avoids all URL parsing issues because the attacker cannot introduce an arbitrary address.

If absolute URLs are unavoidable, parse them with a library and compare the host against a strict allowlist. Reject userinfo, unusual schemes, and control characters. Never use a substring check such as "starts with the trusted domain".

## Comparison with related issues

| Issue | Mechanism | Main control |
|---|---|---|
| Open redirect | Unvalidated destination | Relative paths or allowlist |
| Host header injection | Poisoned base URL | Configured canonical URL |
| Response splitting | CRLF in header | Reject control characters |
| Phishing | Deceptive link | User education and validation |

These issues often chain. A host header flaw can create an open redirect; a redirect can carry a token to an attacker.

## Common mistakes and misconceptions

- Rejecting only the word `http`, which misses protocol-relative forms.
- Checking that the value starts with the trusted domain, which allows subdomain tricks.
- Decoding after validation instead of before.
- Forgetting logout and password reset flows.
- Allowing a token or fragment to be copied to the destination.
- Relying on client-side checks for the destination.

## Defence in depth checklist

1. Prefer server-stored intended paths.
2. Use indirection keys for known destinations.
3. Accept only single-slash relative paths where possible.
4. Parse and compare host and scheme for absolute URLs.
5. Apply validation in one shared helper.
6. Test classic bypass forms in continuous integration.
7. Cover login, logout, and reset flows.
8. Never copy query strings or fragments to the destination.

## Deployment and operational notes

Prefer storing the intended path in the session when a user requests a protected page. After login, redirect to that stored value. The client supplies no destination, so there is nothing to validate.

When a destination must be supplied, use an indirection key. The client sends a key and the server resolves it to a known path. This avoids all parsing tricks.

Apply validation in one shared helper. A single function that rejects unsafe destinations covers every route that uses it. Code review then checks one place.

## Trade-offs and residual risk

Absolute URLs are sometimes needed for cross-domain flows. Parse them with a library and compare host and scheme against a strict allowlist. Never use a substring rule.

A fixed delay is not a defence for redirects. The user expects an immediate response. Correct validation is the right control.

## Worked observation

Submit absolute, protocol-relative, and encoded destinations to login and logout in the lab. Record the Location header. After the fix, no external host should appear. Confirm a legitimate relative path still works.

## Review checklist

1. Prefer server-stored intended paths.
2. Use indirection keys for known destinations.
3. Accept only single-slash relative paths.
4. Parse and compare absolute URLs strictly.
5. Validate in a shared helper.
6. Test bypass forms in continuous integration.
7. Cover login, logout, and reset.

## Detailed review notes

An open redirect exists when an application sends a user to a destination taken from input without validating it. The attacker crafts a link that appears to point to a trusted site but lands on a page they control. The trusted domain gives the link credibility, which is why the flaw is useful for phishing even when it is rated low on its own.

The classic location is a login page with a next or return parameter. After authentication, the application redirects to the supplied value. If the value can be an absolute address, the user leaves the site. Other locations include logout, password reset, and multi-step forms that try to return to a previous page.

Attackers have many bypass techniques. A protocol-relative address begins with two slashes and inherits the page scheme. Encoded separators hide the same structure. Backslashes confuse some parsers. A trusted domain can appear as a subdomain of an attacker-controlled name. A defence based on searching for a word in the string will miss these forms.

The strongest design removes the parameter. When a user requests a protected page, store the intended path in the session and redirect to it after login. The client supplies no destination. Where a destination must be supplied, use an indirection key that the server resolves to a known path.

If an absolute address is unavoidable, parse it with a library and compare the scheme, host, and path against a strict allowlist. Reject user information in the address and unusual schemes. Never use a substring comparison. Apply the validation in one shared helper so every route uses it.

OAuth flows need the same care. A loosely validated redirect URI can send an authorization code to an attacker. Register exact addresses and compare them precisely. See OAuth Implementation Mistakes for the wider set of checks.

Testing submits absolute, protocol-relative, and encoded values to each redirect endpoint and inspects the Location header. A secure application never returns an external host. Confirm that a legitimate relative path still works, so the fix does not break the intended workflow.

## Detailed final review

An open redirect turns a trusted link into a route to an attacker-controlled page. The credibility of the trusted domain is the asset being abused. The flaw is rated low in isolation but becomes serious when combined with phishing, token leakage, or OAuth flows.

Destinations come from many parameters. Login pages use next or return. Logout flows use a target. Password reset and verification flows often carry a path. Multi-step forms try to bring the user back to an earlier page. Each of these is a candidate and must be tested.

Bypass techniques defeat naive checks. A protocol-relative address starts with two slashes. Encoded separators hide that structure. Backslashes confuse some parsers. A trusted name can appear as part of a larger attacker-controlled host. A filter that searches for a word in the string will fail. Parse the value and compare structured parts.

The strongest design removes the parameter. Store the intended path in the session when a user requests a protected page, then redirect to the stored value after login. The browser never supplies a destination. Where that is impractical, use an indirection key resolved to a known path on the server.

If an absolute address is required, parse it with a library. Compare the scheme and host exactly against an allowlist. Reject user information, unusual schemes, and control characters. Implement the rule once in a shared helper so every route uses the same logic.

OAuth redirect URIs need exact registration and comparison. A loose match can send an authorization code to an attacker. Register full addresses and compare them byte for byte. See OAuth Implementation Mistakes for the rest of the flow.

Testing submits absolute, protocol-relative, encoded, and subdomain-style values to each redirect endpoint. Inspect the Location header. No external host should appear. Confirm that a legitimate relative path still works so the fix does not break normal navigation.

## References

- [OWASP Unvalidated Redirects and Forwards Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Open Redirect attack description](https://owasp.org/www-community/attacks/Unvalidated_Redirects_and_Forwards_Cheat_Sheet) — OWASP. Accessed 2026-11-26.
- [Django url_has_allowed_host_and_scheme documentation](https://docs.djangoproject.com/en/5.2/ref/utils/#django.utils.http.url_has_allowed_host_and_scheme) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Express.js res.redirect documentation](https://expressjs.com/en/api.html#res.redirect) — Express.js project. Accessed 2026-11-26.
- [RFC 7231: HTTP/1.1 Semantics and Content, redirects](https://www.rfc-editor.org/rfc/rfc7231) — IETF. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Open redirects](https://portswigger.net/web-security/all-labs#open-redirects) — PortSwigger. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
