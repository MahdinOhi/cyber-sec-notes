---
title: Cookie Security Testing
aliases:
  - Session Cookie Testing
  - Cookie Attribute Testing
tags:
  - web-security
  - authentication
  - testing
  - cookies
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Cookie Security Testing

> [!info]+ Key idea
>
> Cookie security testing checks that session cookies carry the right attributes: HttpOnly, Secure, SameSite, a bounded path, and no unnecessary domain. Tests inspect real headers from a local application and confirm each property.

## 1. Fundamentals

### 1.1 What is tested

Cookies carry session identifiers in browsers. Their attributes decide how the browser protects them. Testing confirms that the application sets the right attributes and that the identifier is not exposed to scripts or sent across sites unnecessarily. See [[Secure-Cookie-Attributes]] and [[Cookie-Based-Sessions]].

### 1.2 Key attributes

- HttpOnly: prevents JavaScript from reading the cookie.
- Secure: sends the cookie only over HTTPS.
- SameSite: limits cross-site sending.
- Path and Domain: restrict where the cookie is sent.
- Max-Age or Expires: sets lifetime.
- Prefixes: `__Host-` and `__Secure-` add browser enforce

### 1.3 Simple example

A tester inspects `Set-Cookie` from a local login response and sees `HttpOnly` missing. Any script running on the page could read the session identifier. The fix is to add the attribute.

### 1.4 Terminology

- Set-Cookie: the response header that creates a cookie.
- Credentialed request: a request that includes cookies.
- SameSite Lax, Strict, None: the three SameSite modes.
- Host-only cookie: a cookie without a Domain attribute.

### 1.5 Safety boundary

Use a local application on `127.0.0.1`. Do not inspect cookies from real services.

## 2. Architecture and Technical Internals

### 2.1 Header inspection

```mermaid
flowchart LR
  A["Login Response"] --> B["Set-Cookie Header"]
  B --> C["Parse Attributes"]
  C --> D["Compare with Policy"]
  D --> E["Findings"]
```

The test reads the raw header and checks each attribute against a policy. Browser developer tools show the same information after processing.

### 2.2 Attribute policy

A session cookie should have HttpOnly, Secure in production, SameSite Lax or Strict, a path of `/` or an application path, no Domain unless subdomain sharing is needed, and a bounded lifetime. The `__Host-` prefix is a strong option for a host-only secure cookie.

### 2.3 SameSite behavior

Strict stops cross-site sending entirely. Lax allows top-level navigation. None allows cross-site sending and requires Secure. A session cookie should not use None unless the application has a specific cross-site need.

### 2.4 Transport consideration

On `127.0.0.1` the Secure attribute may prevent the cookie from being sent over plain HTTP. A local lab can still verify that the attribute is present in the header. Production must use HTTPS.

### 2.5 CORS interaction

A cross-origin request with credentials requires explicit CORS support. Cookies and CORS are separate controls; allowing credentials in CORS does not make SameSite unnecessary. See `06-Browser-Security/` in this vault.

## 3. Security Analysis

### 3.1 Root causes

Missing attributes come from framework defaults or manual header construction. A cookie shared across subdomains widens exposure. A long lifetime increases the value of a stolen cookie.

### 3.2 Impact

A cookie readable by JavaScript can be stolen by cross-site scripting. A cookie sent cross-site enables cross-site request forgery. A cookie without Secure can be observed on an unprotected network.

### 3.3 Detection

Parse the `Set-Cookie` header and compare with the policy. Attempt a cross-site request and observe whether the cookie is included. Attempt to read the cookie with script in a controlled page.

### 3.4 Prevention

Set all attributes explicitly. Use a prefix where possible. Rotate the identifier at login. Invalidate on logout.

### 3.5 Limitations

A local plain HTTP lab cannot test Secure behavior fully. Document that the attribute was verified in the header but not exercised over HTTPS.

## 4. Practical Implementation

### 4.1 Parsing a cookie header

```python
def parse_set_cookie(header):
    parts = [p.strip() for p in header.split(";")]
    name_value = parts[0].split("=", 1)
    attrs = {}
    for part in parts[1:]:
        if "=" in part:
            key, value = part.split("=", 1)
            attrs[key.lower()] = value
        else:
            attrs[part.lower()] = True
    return {"name": name_value[0], "value": name_value[1], "attributes": attrs}
```

Explanation: the function splits a `Set-Cookie` header into its name, value, and attributes. Dependency is the Python standard library. Expected output is a dictionary. A common error is to treat attribute values as case sensitive.

### 4.2 Checking the policy

```python
def check_policy(parsed, require_secure=True):
    attrs = parsed["attributes"]
    problems = []
    if "httponly" not in attrs:
        problems.append("missing HttpOnly")
    if require_secure and "secure" not in attrs:
        problems.append("missing Secure")
    if attrs.get("samesite", "").lower() not in ("lax", "strict"):
        problems.append("SameSite not Lax or Strict")
    if "domain" in attrs:
        problems.append("Domain present without need")
    return problems
```

Explanation: the function returns a list of policy violations. Expected output is an empty list for a good cookie. A common error is to ignore SameSite value case.

### 4.3 Vulnerable and corrected cookie setting

Here is a vulnerable response.

```python
# Vulnerable: no protection attributes.
response.set_cookie("sessionid", session_id)
```

Here is the corrected response.

```python
# Corrected: attributes are explicit.
response.set_cookie(
    "sessionid",
    session_id,
    httponly=True,
    secure=True,
    samesite="Lax",
    path="/",
)
```

### 4.4 Lab verification checklist

1. Confirm HttpOnly is present.
2. Confirm Secure is present in the header.
3. Confirm SameSite is Lax or Strict.
4. Confirm the path is bounded.
5. Confirm no unnecessary Domain.
6. Confirm script cannot read the cookie.
7. Confirm logout clears the cookie and the server record.

## 5. Advanced Practice and Enterprise Considerations

### 5.1 Cookie prefixes

The `__Host-` prefix requires Secure, a path of `/`, and no Domain. The `__Secure-` prefix requires Secure. Browsers enforce these rules, so they are a strong defense against subdomain interference.

### 5.2 Multiple cookies

An application may set a session cookie and a preference cookie. Only the session cookie needs the full policy. Test each cookie separately so a permissive preference cookie is not confused with the session cookie.

### 5.3 Framework defaults

Modern frameworks set good defaults. A tester should confirm rather than assume. A custom middleware or proxy may overwrite attributes.

### 5.4 Standards context

RFC 6265 defines cookies. OWASP provides a Session Management Cheat Sheet. These sources support the attribute policy.

## 6. Worked Examples and Deeper Analysis

### 6.1 Missing HttpOnly

A page loads a third-party script that reads `document.cookie`. The session identifier is present and is sent to an attacker. The fix is HttpOnly, which removes the cookie from script access.

### 6.2 SameSite None without need

A session cookie uses SameSite None to support an old cross-site integration. A cross-site request includes the cookie, enabling cross-site request forgery. The fix is Lax or Strict, with a separate explicit mechanism for the integration.

### 6.3 Overly broad Domain

A cookie is set with `Domain=example.local`, so every subdomain receives it. A less trusted subdomain can read or send it. The fix is a host-only cookie unless sharing is required.

### 6.4 Testing locally

1. Log in and capture the `Set-Cookie` header.
2. Parse attributes with the function.
3. Check the policy and list gaps.
4. Attempt to read the cookie with script in a controlled page.
5. Confirm logout clears both the client and server state.

Record observed results and mark untested steps.

### 6.5 Common errors

- Assuming framework defaults. Fix: verify headers.
- Using SameSite None by default. Fix: use Lax or Strict.
- Sharing across subdomains unnecessarily. Fix: host-only.
- Missing Secure in production. Fix: require HTTPS.

## 7. Test Case Checklist

1. HttpOnly present.
2. Secure present in production configuration.
3. SameSite Lax or Strict.
4. Path bounded.
5. Domain absent unless needed.
6. Lifetime bounded.
7. Prefix used where appropriate.
8. Identifier rotates at login.
9. Logout invalidates server state.

## 8. Final Notes

Cookie attributes are small details with large consequences. Inspect the actual header, compare against a written policy, and fix gaps at the point where the cookie is created.

## 9. Extended Discussion

### 9.1 Host-only versus domain cookies

A host-only cookie is sent only to the exact host that set it. A domain cookie is sent to all matching subdomains. Host-only is safer by default. Choose a domain cookie only when a genuine subdomain sharing requirement exists.

### 9.2 Secure in local labs

On a plain HTTP localhost server, a Secure cookie may not be stored or sent by the browser. The attribute can still be verified in the header. To exercise Secure behavior locally, run a local TLS server with a test certificate.

### 9.3 SameSite and single sign-on

Cross-site single sign-on may require SameSite None on certain cookies. If so, pair it with Secure and strong CSRF defenses. Document the exception and test it explicitly.

### 9.4 Reporting

A finding should quote the `Set-Cookie` header, name the missing attribute, and explain the resulting risk. Suggest a concrete change to the cookie configuration.

## 10. Deep Dive

### 10.1 Capturing real headers

Use a local HTTP client that keeps cookies, then log in and inspect the raw `Set-Cookie` header. Browser developer tools show the processed result, which can hide the original value. A tester should rely on the raw header for attribute checks and the browser view for behavioral checks.

### 10.2 Attribute interpretation

HttpOnly blocks script access but does not protect against network theft. Secure blocks transmission over plain HTTP but does not protect a compromised endpoint. SameSite limits cross-site sending but does not stop cross-site scripting. Each attribute addresses one path, so all are needed.

### 10.3 SameSite behavior testing

With a local page on one port and a test page on another, attempt a cross-site request that includes the cookie. Compare behavior for Lax, Strict, and None. Confirm that None without Secure is rejected by the browser. Record what was observed in the local setup.

### 10.4 Prefix enforcement

Rename the session cookie to begin with `__Host-` and set the required attributes. Confirm the browser accepts it. Remove the Secure attribute and confirm the browser rejects it. This demonstrates that the browser enforces the prefix.

### 10.5 Domain scoping

Set a cookie with a Domain attribute covering multiple local host names if the lab supports it. Confirm which host receives it. A host-only cookie is the safer default. A tester should confirm that the production configuration does not share a session cookie across unrelated subdomains.

### 10.6 Lifetime and rotation

A session cookie may be a session cookie with no expiry, which ends when the browser closes. Alternatively it may have a bounded lifetime. Confirm the choice matches policy. Confirm that the attributes survive identifier rotation at login.

### 10.7 Interaction with logout

Logout must both clear the client cookie and invalidate the server record. A tester can replay the saved cookie value after logout. If it still works, the server-side state was not removed. See [[Session-Lifecycle-Testing]].

### 10.8 Testing locally

1. Log in and capture the raw header.
2. Parse attributes with the helper function.
3. Check the policy and list gaps.
4. Test script access in a controlled page.
5. Replay a logged-out cookie.

Record observed results and mark untested steps.

### 10.9 Common errors

- Assuming framework defaults. Fix: inspect the header.
- Using None without need. Fix: Lax or Strict.
- Sharing across subdomains. Fix: host-only.

### 10.10 Reporting

A finding should quote the header, name the missing attribute, and explain the risk. Suggest a concrete configuration change.

## 11. Extended Material

### 11.1 The raw header is the source of truth

Browser developer tools show cookies after the browser has processed attributes. A tester should inspect the raw `Set-Cookie` header from the response. This reveals the exact values the server sent. A proxy may rewrite attributes, so testing through the same path users take is important.

### 11.2 Attribute interactions

Attributes are not independent in effect. Secure is required for SameSite None. A prefix requires a specific combination. A tester should change one attribute at a time and observe how the browser behaves. This reveals which combination the application actually sends.

### 11.3 HttpOnly effectiveness

With HttpOnly, `document.cookie` does not include the session cookie. A tester can check this in a controlled local page. Confirm that the cookie is still sent with requests, because HttpOnly protects confidentiality from scripts, not transport.

### 11.4 SameSite behavior in practice

Use two local origins on different ports. Attempt a top-level navigation and a subresource request with credentials. Compare behavior for Lax and Strict. Confirm that None requires Secure. Record what the browser does rather than assuming.

### 11.5 Domain and path scoping

A cookie with a broad Domain is sent to many hosts. A host-only cookie is safer. A tester should confirm which local hosts receive the cookie. Path scoping is weaker than Domain but still limits where the browser sends the cookie.

### 11.6 Lifetime and deletion

A session cookie with no expiry ends with the browser session. A persistent cookie survives restart. A tester should confirm the intended choice. Logout must clear the cookie and invalidate the server record. Replay the saved value after logout.

### 11.7 Prefix enforcement

A cookie named with `__Host-` must be Secure, path `/`, and host-only. A tester can verify that the browser accepts a correct prefix and rejects an incorrect one. This demonstrates browser enforcement.

### 11.8 Reporting

A finding should quote the header, name the missing attribute, and explain the risk. Suggest a concrete configuration change. Avoid claiming an exploit that was not demonstrated in the lab.

### 11.9 Testing locally

1. Capture the raw header after login.
2. Parse attributes and check policy.
3. Test script access in a controlled page.
4. Test cross-origin behavior.
5. Replay a logged-out cookie.

Record observed results and mark untested steps.

### 11.11 Final checklist and reflection

1. Inspect the raw Set-Cookie header.
2. Require HttpOnly and Secure.
3. Use SameSite Lax or Strict unless a documented exception exists.
4. Keep the path bounded and the domain host-only where possible.
5. Use a prefix where the platform supports it.
6. Confirm attributes survive rotation.
7. Confirm logout clears the cookie and the server record.
8. Record observed behavior honestly.

A final reflection: cookie attributes are small strings with large effects. They decide whether a script can read a session identifier, whether a cross-site request carries it, and which hosts receive it. A tester who checks the raw header and compares it with a written policy will find the important gaps quickly.

### 11.12 Additional study questions

1. Why inspect the raw header instead of the browser view? The raw header shows exactly what the server sent.
2. Why is HttpOnly not enough on its own? It does not protect the cookie in transit.
3. Why does SameSite None require Secure? The browser enforces this combination.
4. Why prefer a host-only cookie? It limits the set of hosts that receive the credential.
5. Why invalidate server state on logout? Replaying the cookie must fail.

A student should also test a `__Host-` prefixed cookie locally and observe the browser enforcing its requirements. This makes the prefix rule concrete.

### 11.13 Final reflection

Cookie attributes decide who can read a session identifier and which requests carry it. A written policy plus a header parser makes testing straightforward.

### 11.14 Final comparison table

| Attribute | Protects against | Gap if missing |
|---|---|---|
| HttpOnly | Script access | Cross-site scripting theft |
| Secure | Network observation | Plaintext transmission |
| SameSite | Cross-site sending | Cross-site request forgery |
| Host-only | Subdomain access | Broad exposure |
| Bounded path | Unrelated routes | Wider sending |

Each attribute addresses one path. All are needed for a session cookie.

### 11.15 Last reminder

Inspect the raw header on every release. A framework upgrade or a proxy change can silently drop an attribute.

### 11.16 Additional worked scenario

A tester logs in and captures the raw header. They parse it and compare each attribute with a written policy. One attribute is missing, so they patch the server configuration and capture a new header. This direct loop is the fastest way to fix cookie issues.

A second scenario tests SameSite. The tester creates a local page on a different port and attempts a request that would include the cookie. They repeat with the policy set to Strict and then to Lax. Observing the difference makes the attribute concrete.

A third scenario tests a prefixed cookie. The tester sets `__Host-session` with the required attributes and confirms the browser accepts it. They remove Secure and confirm the browser rejects it. This demonstrates browser enforcement of the prefix.

### 11.17 Closing thought

Cookie testing is quick and high value. A few header inspections find issues that would otherwise persist for years.

### 11.18 Final note

A single permissive cookie can undo a strong session design. Inspect every cookie the application sets, not just the one that looks like the session.

### 11.19 Closing remark

Cookie testing is fast and repeatable. Make it part of every release check so a configuration change cannot silently weaken the session.

### 11.20 Final thought

A five-minute header check can prevent a long-lived session flaw. Make it part of routine review.

### 11.21 Final reminder

Inspect the cookie after every authentication step, not only at login. Rotation and refresh can drop an attribute that was set correctly at first.

### 11.22 Final note

Write the desired attribute policy down before testing. A written policy turns a header inspection into a clear pass or fail decision.

### 11.23 Final thought

A cookie without HttpOnly is readable by any script on the page. That single attribute prevents an entire class of session theft.

### 11.24 One more point

Test with a real browser as well as curl. The browser applies prefix and SameSite rules that a raw HTTP client does not.

## Summary

Cookie security testing verifies HttpOnly, Secure, SameSite, path, domain, and lifetime on session cookies. Inspect raw headers from a local application, compare with a policy, and fix gaps at the source.

## References

- [RFC 6265: HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265) — IETF, April 2011. Accessed 2026-11-26.
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) — Mozilla. Accessed 2026-11-26.
