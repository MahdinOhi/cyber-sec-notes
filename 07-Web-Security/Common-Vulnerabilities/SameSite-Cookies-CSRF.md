---
title: SameSite Cookies CSRF
aliases:
  - SameSite Cookie Attribute
  - SameSite CSRF Defense
tags:
  - web-security
  - csrf
  - cookies
  - browser
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# SameSite Cookies CSRF

> [!info]+ Key idea
>
> The SameSite cookie attribute tells the browser when to send a cookie with cross-site requests. It reduces CSRF exposure without changing application code. It is a supporting control, not a replacement for CSRF tokens.

## 1. Fundamentals

SameSite is an attribute of the `Set-Cookie` header. It controls whether the browser attaches a cookie when the request comes from another site. The browser compares the site of the request with the site of the target. A mismatch makes the request cross-site.

The attribute has three values. `Strict` sends the cookie only on same-site requests. `Lax` sends it on same-site requests and on top-level navigations from other sites. `None` sends it on all requests and requires the `Secure` attribute.

The value is written in the `Set-Cookie` header. It is not a JavaScript property. Script cannot read the SameSite value from `document.cookie`. Developer tools show it in the storage panel. Server configuration is the place to set it.

### 1.1 Why SameSite helps against CSRF

[[CSRF-Fundamentals]] works because the browser attaches credentials automatically. SameSite narrows when that happens. A cookie set to `Strict` is not sent when a hostile page triggers a request. The server sees an unauthenticated request and rejects it.

The control is browser-side. The server still sets the attribute. The browser enforces it.

### 1.2 A short history

SameSite was proposed as a CSRF mitigation and implemented across major browsers. Browsers later adopted a default of Lax for cookies without the attribute. This improved baseline safety. Sites that need cross-site cookies must set `SameSite=None; Secure` explicitly.

The change in default broke some legacy integrations. A site that relied on cross-site cookies without setting any attribute suddenly stopped working. The fix was to set the attribute explicitly. This history shows why configuration should never rely on defaults.

> [!warning]+ Lab scope only
>
> All examples here use a localhost lab with dummy cookies. Do not test cookie behaviour on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 How the browser decides

The browser determines the site of the request and the site of the target. A top-level navigation from another site is treated differently from a subrequest. An image, a script, or a fetch call is a subrequest. A link click is a top-level navigation.

`Strict` blocks both. `Lax` allows the cookie on top-level navigations using a safe method such as GET. It does not send the cookie on a cross-site POST. `None` allows all.

A top-level navigation is a load of a document in the main browsing context. A link click is the common example. An image or a script is not top-level. A form can be top-level if it targets the main frame. These distinctions explain why Lax is not complete protection.

Some browsers added a short grace period after a top-level navigation. A top-level POST within that window may carry a Lax cookie. The exact behaviour has changed over time. Treat it as a reason to avoid relying on Lax alone. A token does not depend on browser timing rules.

### 2.2 Site versus origin

Site is broader than origin. Two URLs are same-origin when scheme, host, and port match. They are same-site when the scheme and registrable domain match. A subdomain is same-site with its parent. The Same-Origin Policy governs reading responses. SameSite governs sending cookies.

A cookie set by a response from a cross-site subrequest can still be stored. SameSite controls sending, not storing. A third-party script cannot set a cookie for your domain unless the request goes to your domain. A server response controls the attributes.

### 2.3 Request and response flow

The server sets a cookie with SameSite. The browser stores it. A cross-site page triggers a request. The browser applies the rule before sending.

```mermaid
flowchart TD
    A["Server sets cookie with SameSite"] --> B["Browser stores rule"]
    B --> C["Cross-site page triggers request"]
    C --> D{"Request type and value"}
    D -- "Strict" --> E["Cookie withheld"]
    D -- "Lax and top-level GET" --> F["Cookie sent"]
    D -- "Lax and subrequest" --> E
    D -- "None and Secure" --> G["Cookie sent always"]
```

The decision happens in the browser. The application never sees a cookie that was withheld. A server that expects a session may see an anonymous request. This is why a Strict cookie can look like a logout to a user arriving from a link.

The diagram does not show the response. The Same-Origin Policy still applies. An attacker cannot read the response even when the cookie is sent. They can only cause the request. This keeps CSRF a write-only attack.

### 2.4 Cookie examples

```http
Set-Cookie: session=dummy-session-id; Path=/; HttpOnly; Secure; SameSite=Strict
```

Strict gives the strongest CSRF protection. It can break legitimate flows. A user who follows a link to the site may appear logged out until they navigate again.

A Strict cookie is useful for an administrative application reached only from a bookmark or an internal portal. It is less suitable for a public site that depends on links from search engines. Choose the value based on the actual user journey.

```http
Set-Cookie: session=dummy-session-id; Path=/; HttpOnly; Secure; SameSite=Lax
```

Lax is a balanced default. It keeps the session on normal navigation. It blocks cross-site POST requests.

```http
Set-Cookie: session=dummy-session-id; Path=/; HttpOnly; Secure; SameSite=None
```

None is needed for third-party integrations. It requires `Secure`. It requires a strong CSRF token because SameSite no longer helps.

A value that is not recognised by an old browser may be ignored. The browser then applies its default. Set a value that the target browsers understand. Test with the versions you support. A configuration that works in one browser may behave differently in another.

### 2.5 Django and Express configuration

```python
# Label: Django session cookie configuration.
SESSION_COOKIE_SAMESITE = "Lax"
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
CSRF_COOKIE_SAMESITE = "Lax"
```

```javascript
// Label: Express session cookie configuration.
app.use(
  session({
    secret: process.env.SESSION_SECRET,
    cookie: { httpOnly: true, secure: true, sameSite: "lax" },
  })
);
```

Both frameworks accept a value for SameSite. Check the version-specific spelling. Some libraries use `lax` in lowercase. Others use `Lax`.

The CSRF cookie also needs a setting. If the token is read from `document.cookie` by script, a SameSite value still applies. A Lax value is usually fine. The token is sent as a header or a form field. The cookie's purpose is to carry the value to script, not to authenticate the request.

A common deployment uses a reverse proxy that terminates HTTPS. The application sees HTTP. Make sure the framework knows the original scheme. Otherwise it may not set the Secure flag. The `trust proxy` setting in Express is one example.

## 3. Security analysis

### 3.1 Root cause addressed

SameSite reduces the automatic sending of credentials. It does not prove intent. A Lax cookie is still sent on a top-level GET. An attacker can trigger such a navigation.

### 3.2 Affected component

The affected component is the browser cookie jar and the session configuration. The server sets the attribute. The browser enforces it.

### 3.3 Prerequisites

The browser must support SameSite. The cookie must have the attribute set. A `None` cookie must also be `Secure`.

### 3.4 Impact of correct use

A Strict or Lax cookie blocks many CSRF paths. It reduces the usefulness of a forged cross-site POST. It does not stop same-site attacks or XSS.

A same-site attack can come from a subdomain. If an attacker controls a sibling subdomain, the browser treats requests from it as same-site. The cookie is sent. A token is still required. This is a common oversight in large organizations with many subdomains.

A top-level GET with Lax can still perform an action if the application uses GET for changes. Keep GET side-effect free. A link can trigger a GET without any script. This is why method choice matters.

### 3.5 Limitations

Top-level navigations with Lax can still carry the cookie. A same-site subdomain can send requests. A browser without support ignores the attribute. These limits are why tokens remain necessary.

## 4. Prevention and mitigation

### 4.1 Primary use

Set `SameSite=Lax` for session cookies where possible. Use `Strict` when the flow allows it. Use `None` only when a third-party integration requires it. Always pair `None` with `Secure`.

### 4.2 Supporting controls

- Use CSRF tokens.
- Check the Origin header.
- Avoid GET side effects.
- Re-authenticate for sensitive actions.
- Monitor state changes.

### 4.3 Common mistakes

A common mistake is to treat SameSite as complete CSRF protection. Another is to set `None` without `Secure`. A third is to rely on the browser default. A fourth is to forget the token cookie.

A fifth mistake is to use Strict and then wonder why users appear logged out after following a link. A sixth is to configure SameSite in only one service of a multi-service application. Every service that sets a session cookie needs the setting. A seventh is to assume subdomains are trusted.

## 5. Practical implementation in the lab

### 5.1 Environment

Run a service on `127.0.0.1` that sets cookies with each SameSite value. Use a local browser with developer tools. Use dummy session values.

```http
Set-Cookie: session=dummy-session-id; Path=/; HttpOnly; Secure; SameSite=Lax
```

This header is a lab example. Use a local HTTPS certificate so `Secure` is accepted.

### 5.2 Observing the rules

In your own lab, trigger requests from a second local page. Inspect the network tab. Confirm which requests carry the cookie. Compare Strict, Lax, and None. Record the results.

### 5.3 Verification checklist

1. Confirm the session cookie has SameSite.
2. Confirm Lax or Strict is used unless None is required.
3. Confirm None is paired with Secure.
4. Confirm tokens are still required.
5. Confirm GET requests have no side effects.

### 5.4 Recording evidence

Record the browser version and the cookie attributes. Note the source page of each request and whether the cookie was attached. State that observations are illustrative if you did not capture them. A precise record helps when choosing a production setting.

### 5.5 Troubleshooting the lab

- If Secure blocks the cookie, enable local HTTPS.
- If the cookie is missing on navigation, check Strict.
- If a cross-site POST succeeds, check the token requirement.

## 6. Advanced topics

### 6.1 Lax and top-level POST

Browsers have changed how Lax treats top-level POST requests. Some reject them after a short window. Behaviour differs across versions. Do not depend on this detail. Require a token for POST.

### 6.2 SameSite and single sign-on

A cross-site single sign-on flow needs a cookie to return to the service provider. A Strict cookie breaks the flow. Lax usually works for a top-level GET callback. A `None` cookie may be needed for an iframe flow. Document the reason.

### 6.3 Choosing a value for an application

Start with Lax. It keeps normal navigation working and blocks most cross-site POST attacks. Move to Strict when the application does not need to receive users from other sites. Use None only for a documented third-party flow. Record the reason in the configuration.

A mixed application may need different cookies for different purposes. The session cookie can be Strict while an analytics cookie is None. Keep the session as restrictive as possible. Do not widen it to solve an integration problem that can be solved another way.

### 6.4 Relationship to other notes

Cookie basics are in [[Browser-Cookie-Behavior-CSRF]]. The attack flow is in [[CSRF-Attack-Flow]]. Tokens are in [[Synchronizer-Tokens]] and [[Double-Submit-Cookies]].

### 6.5 Secure development practices

Set the attribute explicitly. Review it after framework upgrades. Add browser tests. Keep tokens even when SameSite is present.

### 6.6 Defense in depth summary

SameSite is a supporting control. Tokens are primary. Origin checks and safe methods help. Only an intent signal removes the root cause.

SameSite belongs to the browser security family in the OWASP Top 10 2025 context. See [[CSRF-Fundamentals]] for the base flaw and [[Browser-Cookie-Behavior-CSRF]] for cookie mechanics. Tokens are in [[Synchronizer-Tokens]].

### 6.7 Decision table

The browser's decision depends on three things. The first is the value of the attribute. The second is whether the request is same-site or cross-site. The third is whether the request is a top-level navigation.

| SameSite value | Same-site request | Cross-site top-level GET | Cross-site subrequest |
|---|---|---|---|
| Strict | Sent | Not sent | Not sent |
| Lax | Sent | Sent | Not sent |
| None | Sent | Sent | Sent |

The table is a simplification. Recent browser rules add details around a short window after navigation. Use it as a mental model, not a specification. Test the exact browsers you support.

### 6.8 Registrable domains and public suffixes

The browser uses a public suffix list to find the registrable domain. A host such as `app.example.co.uk` has a registrable domain of `example.co.uk`. A site on `example.co.uk` is same-site with it. A site on `other.co.uk` is not.

This matters for hosted platforms. Two customers on different subdomains of a shared platform may be same-site. A SameSite cookie does not protect them from each other. Use tokens for tenant isolation.

### 6.9 Interaction with CORS

CORS controls whether script can read a response. SameSite controls whether a cookie is sent. They are independent. A fetch request with credentials can be blocked by CORS even when the cookie would be sent. A form submission is not blocked by CORS but may omit the cookie under Lax.

When a cross-site integration uses `credentials: include`, the server must send the right CORS headers. A `None` cookie is usually needed. Review both policies together.

### 6.10 Detection engineering

Log the Cookie header presence on state-changing requests. Alert when a request from an unexpected origin has a session. Alert when a cookie is set with `None` without `Secure`. Alert when the SameSite attribute is absent.

Browser tests are the most reliable check. Run them in each supported browser. Confirm the attachment rules with a second local site. Record the results.

### 6.11 Testing matrix

Use a small matrix when testing your own cookies.

| Scenario | Expected result |
|---|---|
| Same-site GET with Lax | Cookie sent |
| Cross-site top-level GET with Lax | Cookie sent |
| Cross-site POST with Lax | Cookie not sent |
| Any cross-site with Strict | Cookie not sent |
| Any cross-site with None | Cookie sent |
| None without Secure | Cookie rejected |

Record the network request details. A secure result matches the expected column.

### 6.12 Remediation workflow

Set SameSite explicitly on the session cookie. Choose Lax unless the flow needs more. Use Strict for high-value applications when possible. Use None only for a documented integration. Add `Secure`. Keep tokens. Add regression tests.

## 7. Summary

SameSite limits when browsers send cookies with cross-site requests. Lax is a balanced default. Strict is strongest. None requires Secure and a token. Test only in a local lab.

> [!important]+ Key takeaway
>
> SameSite reduces exposure but does not prove intent. Keep CSRF tokens on every state-changing endpoint.

## 8. Review and Response

### 8.1 Value selection

Choose Lax for most session cookies. Choose Strict when users rarely arrive from external links. Choose None only for a documented third-party flow. Pair None with Secure. Record the reason in configuration. A choice without a reason tends to drift.

### 8.2 Supporting controls

SameSite reduces exposure but does not prove intent. Keep tokens on every state-changing endpoint. Add an Origin check. Keep GET side-effect free. Re-authenticate for sensitive changes. The combination is stronger than any single control.

### 8.3 Response sequence

When a CSRF flaw is reported, set SameSite on the session cookie first. Then add or verify the token. Add a browser test that triggers a cross-site request. Confirm the request lacks the cookie or lacks a valid token. Review other cookies with the same scope.

### 8.4 Residual risk

A same-site subdomain can still send requests with the cookie. A top-level Lax navigation can carry it. A browser without support ignores the attribute. These gaps are why SameSite is a supporting control. Only a token removes the root cause.

## 9. Deployment Checklist

1. Confirm the session cookie sets SameSite explicitly.
2. Confirm the chosen value matches the application's navigation needs.
3. Confirm a SameSite value of None is always paired with Secure.
4. Confirm the value is spelled correctly for the framework version.
5. Confirm the CSRF token cookie also has an explicit value.
6. Confirm tests run in every supported browser.
7. Confirm a cross-site subrequest lacks the session cookie under Lax.
8. Confirm a top-level navigation behaves as expected under the chosen value.
9. Confirm no integration depends on a browser default.
10. Confirm tokens remain required on all state-changing routes.
11. Confirm the reason for a None setting is documented.
12. Confirm the lab records the attributes and browser version.
13. Confirm review happens after a browser or framework upgrade.

## 10. Extended Notes

### 10.1 Interaction with subdomains

A registrable domain can contain many subdomains. A browser treats them as same-site. A cookie scoped to the parent domain is sent among them. A weakness in one subdomain can affect another. Keep the session cookie host-only. Do not assume a sibling is trustworthy.

### 10.2 Interaction with single sign-on

A cross-site single sign-on flow needs a callback that receives the user. A Strict session cookie may block the callback. Lax usually permits a top-level GET. An iframe flow may need None. Document the choice and protect the callback with a token or state value.

### 10.3 Browser defaults

Browsers now treat an unmarked cookie as Lax in many cases. This default is helpful but not stable across versions. Set the attribute explicitly. A default that changes silently can break an integration or weaken a defence. Explicit configuration makes behaviour predictable.

### 10.4 Reporting a finding

A report should name the cookie and its attributes. It should explain which cross-site path carries it. It should recommend an explicit SameSite value plus a token. It should note that SameSite alone is not complete. Clear reasoning prevents a partial fix.

## References

- [MDN: SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — Mozilla. Version: current. Accessed 2026-11-26.
- [IETF draft: Cookies HTTP State Management Mechanism](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis) — IETF. Version: current. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [Google: SameSite cookie recipes](https://web.dev/articles/samesite-cookie-recipes) — Google. Version: current. Accessed 2026-11-26.
- [Django session settings](https://docs.djangoproject.com/en/5.1/ref/settings/#sessions) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [PortSwigger CSRF](https://portswigger.net/web-security/csrf) — PortSwigger. Version: current. Accessed 2026-11-26.
