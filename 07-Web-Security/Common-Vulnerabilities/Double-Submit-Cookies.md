---
title: Double Submit Cookies
aliases:
  - Double Submit Cookie Pattern
  - CSRF Double Submit
tags:
  - web-security
  - csrf
  - cookies
  - defense
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Double Submit Cookies

> [!info]+ Key idea
>
> The double-submit pattern stores a random token in a cookie and sends the same value in a form field or header. The server compares the two. It avoids server-side token state, but it needs careful configuration to stay secure.

## 1. Fundamentals

The double-submit cookie pattern is an alternative to the synchronizer token. The server sets a cookie with a random value. The application also places that value in each state-changing request. The server compares the cookie value with the request value. A match is required.

The pattern is stateless. The server does not store a token per session. This makes it attractive for services that use stateless authentication. It is also easier to deploy across several servers.

### 1.1 Why the comparison helps

A cookie is sent automatically. A form field or header is not. An attacker on another site can cause the cookie to be sent. They cannot read the cookie value because of the Same-Origin Policy. They therefore cannot place the same value in the request. The comparison fails.

The pattern depends on the attacker being unable to write a cookie for the target site. A subdomain or an insecure cookie scope can break that assumption. See [[Browser-Cookie-Behavior-CSRF]].

This assumption is stronger than it looks. Many organizations host several applications under one registrable domain. A weakness in any one of them can set cookies for the parent. Review the whole domain before adopting the basic pattern.

### 1.2 A short history

The pattern appeared as a scalable CSRF defence. Frameworks adopted it for stateless applications. Security researchers later showed weaknesses when an attacker can set cookies. Hardened variants sign the cookie value. The basic pattern is still used widely. A signed variant adds a cryptographic signature to the cookie value. It is recommended when the application shares a registrable domain with other services.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy tokens. Do not test cookie behaviour on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 Token creation and delivery

The server generates a random value. It sets it in a cookie. The cookie should be scoped to the site. The value is also rendered into the page. Script reads it and places it in a header. Or the server renders it into a hidden form field.

The cookie and the request value must be identical. The server compares them after decoding. A mismatch rejects the request.

The token cookie is not the session cookie. The session cookie should stay HttpOnly. The token cookie is readable so script can copy its value. Keeping the two separate limits what an XSS flaw can reach. An attacker who reads the token still cannot read the session cookie.

The server must not accept a token supplied only in the cookie. That would be the same as no check. Both copies must be present and equal.

### 2.2 Cookie scope matters

The cookie must not be settable by a subdomain. A broad `Domain` attribute allows a sibling subdomain to overwrite it. An attacker who controls such a subdomain can set a known value in both places. The defence then fails.

Use a host-only cookie. Set `Secure`. Consider a cookie prefix. See [[SameSite-Cookies-CSRF]].

### 2.3 Request and response flow

The server sets a token cookie. The page reads it. The request carries a matching field. The server compares.

```mermaid
flowchart TD
    A["Server sets random token cookie"] --> B["Page reads token value"]
    B --> C["Request carries token in field or header"]
    C --> D["Browser also sends token cookie"]
    D --> E["Server compares the two values"]
    E --> F{"Match?"}
    F -- "Yes" --> G["Action performed"]
    F -- "No" --> H["Request rejected"]
```

Both values travel with the request. The attacker can control only one of them.

The diagram assumes the cookie cannot be forged. If a subdomain can set it, the attacker controls both. This is the main weakness of the basic pattern. The signed variant restores the assumption by making forgery impossible.

### 2.4 Vulnerable and secure code in Express

```javascript
// Label: deliberately vulnerable route with no comparison, lab use only.
app.post("/transfer-vulnerable", async (req, res) => {
  await moveDummyFunds(req.body.to, req.body.amount);
  res.json({ ok: true });
});

// Label: secure double-submit validation.
const crypto = require("crypto");

app.get("/token", (req, res) => {
  const token = crypto.randomBytes(32).toString("hex");
  res.cookie("csrf_token", token, {
    httpOnly: false,
    secure: true,
    sameSite: "lax",
    path: "/",
  });
  res.json({ token: token });
});

app.post("/transfer-safe", (req, res) => {
  const cookieToken = req.cookies.csrf_token;
  const sentToken = req.get("X-CSRF-Token");
  if (!cookieToken || !sentToken || cookieToken !== sentToken) {
    return res.status(403).json({ error: "invalid CSRF token" });
  }
  return moveDummyFunds(req.body.to, req.body.amount).then(() =>
    res.json({ ok: true })
  );
});
```

The cookie is readable by script because the client must copy it into a header. The session cookie stays HttpOnly. The two cookies have different purposes. The token cookie is not a credential.

The `res.cookie` call sets SameSite to Lax. It does not set a Domain attribute, so the cookie is host-only. The path is `/` so every page can read it. These settings are part of the defence.

The validation route reads both values. A missing value produces a 403. The comparison uses plain equality in this example. A production handler should use a constant-time comparison. The lab code stays short to show the pattern.

### 2.5 Flask implementation

```python
# Label: secure Flask double-submit pattern.
import secrets

@app.route("/token")
def token_endpoint():
    value = secrets.token_urlsafe(32)
    response = make_json_response({"token": value})
    response.set_cookie(
        "csrf_token",
        value,
        httponly=False,
        secure=True,
        samesite="Lax",
        path="/",
    )
    return response

@app.route("/transfer-safe", methods=["POST"])
def transfer_safe():
    cookie_value = request.cookies.get("csrf_token", "")
    header_value = request.headers.get("X-CSRF-Token", "")
    if not secrets.compare_digest(cookie_value, header_value):
        return "forbidden", 403
    move_dummy_funds(request.form["to"], request.form["amount"])
    return "ok"
```

`compare_digest` avoids timing leakage. An empty value is rejected because both must be present.

### 2.6 Signed double-submit variant

A stronger variant signs the token. The cookie contains a value plus a signature. The server verifies the signature before comparing. An attacker who can set a cookie value cannot forge the signature. This closes the subdomain weakness. Use a library for signing.

The payload can include an expiry time. The server checks it during validation. This limits replay. A signed token can also include a session identifier. That binds the token to the user. The comparison then proves both values and identity.

Signing is not encryption. Do not put secrets in the payload. The value is visible to the browser and to script. Keep the secret key on the server and rotate it carefully.

## 3. Security analysis

### 3.1 Root cause addressed

The pattern requires the attacker to know a value they cannot read. The comparison supplies the intent signal.

### 3.2 Affected component

The affected components are the token cookie, the token delivery endpoint, and the validation middleware. Every state-changing route must validate.

### 3.3 Prerequisites

The cookie must be host-only and secure. The token must be random. The comparison must be constant time. The server must reject a missing token.

### 3.4 Impact of correct use

A correct implementation rejects forged requests. It avoids per-session server state. It scales well across services.

### 3.5 Limitations

A subdomain that can set cookies can defeat the basic pattern. XSS can read the token. A token that is not rotated can be reused. The signed variant addresses the cookie-write risk.

## 4. Prevention and mitigation

### 4.1 Primary rules

- Use a random token.
- Use a host-only cookie with Secure and SameSite.
- Compare cookie and header in constant time.
- Reject missing values.
- Cover every state-changing route.

### 4.2 Secondary controls

- Use the signed variant when cookie writing is possible.
- Rotate tokens after login.
- Check the Origin header.
- Keep GET side-effect free.

### 4.3 Common mistakes

A common mistake is a broad Domain attribute. Another is to set HttpOnly on the token cookie when script must read it. A third is to compare with plain equality. A fourth is to accept the cookie as proof by itself.

A fifth mistake is to generate a new token on every request and break multiple tabs. A sixth is to cache the token endpoint response. A seventh is to use a short token that can be guessed. Each weakens the pattern.

## 5. Practical implementation in the lab

### 5.1 Environment

Run Express on `127.0.0.1` with a cookie parser. Use dummy accounts and tokens. Record library versions.

```bash
npm install cookie-parser
```

This command installs a cookie parsing library. Run it in the lab project. Record the version.

### 5.2 Testing the comparison

In your own lab, request a token. Submit a transfer with the matching header. Confirm success. Submit without the header. Confirm a 403. Record both.

### 5.3 Verification checklist

1. Confirm the token is random.
2. Confirm the cookie is host-only.
3. Confirm Secure and SameSite are set.
4. Confirm the comparison is constant time.
5. Confirm every state-changing route validates.

### 5.4 Recording evidence

Record the token value shape, the cookie attributes, and the status codes. State that output is illustrative if you did not capture it. Note whether the token was sent in a header or a form field. A precise record supports a later review.

### 5.5 Troubleshooting the lab

- If the header is missing, check the client code.
- If the cookie is not sent, check the path and Secure.
- If the token changes, check the endpoint logic.

## 6. Advanced topics

### 6.1 Signed tokens

A signed token contains a payload and a signature. The server verifies the signature with a secret it keeps. An attacker cannot create a valid pair. This variant is recommended when a subdomain can set cookies.

### 6.2 Multiple tabs

A token endpoint that generates a new token on every call can break multiple tabs. A tab holding an old token sends a value that no longer matches. Return a stable token for the session or accept recent tokens.

### 6.3 Deployment patterns

A single-page application can fetch the token once at startup. It stores the value in memory. It adds a header to each state-changing request. A page reload fetches a new token. This keeps the token out of URLs.

A traditional web application renders the token into a hidden field. The form submits it. The browser also sends the cookie. No script is required. This is simpler but less flexible.

A mixed application can support both. The validation middleware reads a header first, then a form field. Accept both only when they are equal to the cookie. Never accept a token from a query parameter.

### 6.4 Relationship to other notes

Compare with [[Synchronizer-Tokens]]. Cookie rules are in [[Browser-Cookie-Behavior-CSRF]]. Framework support is in [[CSRF-Framework-Protection]].

### 6.5 Secure development practices

Use a maintained library. Add tests that omit the header. Review cookie scope. Rotate tokens after login.

### 6.6 Defense in depth summary

The comparison is primary. Cookie scope and Origin checks support it. Only an unguessable matched value removes the root cause.

### 6.7 Threat model detail

The pattern assumes three things. The attacker cannot read the token cookie. The attacker cannot write a token cookie for the target. The server compares before acting. If any assumption fails, the defence weakens.

A hostile subdomain can write a cookie with a broad Domain attribute. It can set a token value it knows. It can then cause a request that sends the same value in a header. The server sees a match. The signed variant prevents this.

An XSS flaw can read the token cookie because it is not HttpOnly. Script can send the value anywhere. This is why XSS must be fixed independently. No CSRF pattern survives a serious XSS flaw.

### 6.8 Cookie attribute choices

The token cookie is readable by script. It cannot be HttpOnly. It should still be Secure and SameSite. A SameSite value of Lax limits cross-site sending. The cookie is needed by the site's own script, so Strict also works in many cases.

Use a path of `/` so that all application pages can read it. Do not use a Domain attribute unless needed. A prefix such as `__Host-` enforces host-only scope and Secure. Check browser support.

### 6.9 Comparison with synchronizer tokens

| Property | Double submit | Synchronizer |
|---|---|---|
| Server token store | Not needed | Needed |
| Cookie writable by subdomain | Risk | Lower risk |
| Stateless scaling | Easy | Harder |
| XSS resistance | Weak | Weak |

Choose the pattern that fits the architecture. A stateless service may prefer double submit. A traditional session application may prefer the synchronizer pattern.

### 6.10 Detection engineering

Log rejected token comparisons. Alert on a burst of mismatches. Alert when a token cookie is set with a broad Domain. Alert when a token appears in a URL. Browser tests confirm that the header and cookie match on legitimate requests.

### 6.11 Testing matrix

Use a small matrix when testing your own implementation.

| Test | Expected secure result |
|---|---|
| Matching cookie and header | Action succeeds |
| Missing header | 403 |
| Missing cookie | 403 |
| Mismatched values | 403 |
| Token in query string | Not accepted |
| Broad Domain cookie | Flagged in review |

Record each status code. A secure implementation rejects the negative cases.

### 6.12 Remediation workflow

Generate a random token. Scope the cookie narrowly. Add validation middleware. Use constant-time comparison. Rotate after login. Add regression tests. Consider signing the token.

## 7. Summary

The double-submit pattern compares a token in a cookie with a token in the request. It avoids server state. Keep the cookie host-only and consider signing. Test only in a local lab.

> [!important]+ Key takeaway
>
> The pattern fails if an attacker can write the cookie. Scope the cookie narrowly or sign the token.

## 8. Review and Response

### 8.1 Threat model check

Write down the three assumptions. The attacker cannot read the token cookie. The attacker cannot write a cookie for the target. The server compares before acting. Review the domain for each assumption. A shared registrable domain may break the second one.

### 8.2 Choosing the variant

Use the basic pattern when the cookie is host-only and no sibling can set it. Use the signed variant when a sibling subdomain exists. Signing closes the cookie-write gap. The cost is a secret key and a verification step. Both are small compared with the risk.

### 8.3 Response sequence

When a flaw is reported, check the cookie scope first. Narrow it. Then check the comparison. Use a constant-time function. Add a regression test that omits the header. Rotate tokens after login. Review other routes for the same comparison.

### 8.4 Residual risk

XSS can read the token cookie. A new token on every call can break multiple tabs. A cached token endpoint can serve stale values. Keep the endpoint uncached. Accept a stable token per session. Treat the pattern as one layer, not a complete defence.

## 9. Deployment Checklist

1. Confirm the token cookie is host-only.
2. Confirm the token cookie uses Secure and SameSite.
3. Confirm no sibling subdomain can set a cookie for the target host.
4. Confirm the signed variant is used when cookie writing is possible.
5. Confirm the token is random and long enough.
6. Confirm the token is compared with a constant-time function.
7. Confirm both the cookie and the header or field must be present.
8. Confirm the session cookie remains HttpOnly and separate.
9. Confirm tokens do not appear in URLs.
10. Confirm token endpoints are not cached.
11. Confirm multiple tabs work with the token strategy.
12. Confirm a regression test omits the header on every route.
13. Confirm the lab records cookie attributes and status codes.

## 10. Extended Notes

### 10.1 Cookie writes from sibling hosts

A browser lets a host set a cookie for a parent domain when the Domain attribute allows it. A sibling subdomain can therefore overwrite a token cookie. An attacker who controls a sibling can set a known value. They can then match it in the request. The signed variant prevents this.

### 10.2 Why signing works

A signature is produced with a secret the attacker does not have. A changed payload produces a different signature. The server verifies before comparing. An attacker who can write the cookie cannot produce a valid pair. This restores the assumption the pattern needs.

### 10.3 Multiple tabs and tokens

A token that changes on every page load breaks forms opened earlier. A stable token per session avoids this. A short rotation window can support both goals. Decide the strategy before deployment. Test with two tabs open at once.

### 10.4 Reporting a finding

A report should check the cookie scope first. It should note whether a sibling can write the cookie. It should recommend narrowing the scope or signing the value. It should also require a comparison on every write route. A token cookie alone is not evidence of protection.

## 11. Final Notes

### 11.1 When to choose another pattern

Use the synchronizer pattern instead when the application already has server-side sessions and when a sibling subdomain can set cookies. The synchronizer pattern keeps the secret in the session where an attacker cannot write it. The double-submit pattern is best for stateless designs with tight cookie scope. Choose deliberately.

### 11.2 Review trigger

Review the pattern when a new subdomain is introduced, when the domain changes, or when authentication moves from cookies to headers. Each change alters the assumptions. A configuration that was safe before may not be safe after.

## References

- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger CSRF tokens](https://portswigger.net/web-security/csrf/tokens) — PortSwigger. Version: current. Accessed 2026-11-26.
- [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Version: current. Accessed 2026-11-26.
- [Express cookie-parser](https://github.com/expressjs/cookie-parser) — Express project. Version: current. Accessed 2026-11-26.
- [Python secrets module](https://docs.python.org/3/library/secrets.html) — Python Software Foundation. Version: 3.x. Accessed 2026-11-26.
- [Django CSRF protection](https://docs.djangoproject.com/en/5.1/ref/csrf/) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
