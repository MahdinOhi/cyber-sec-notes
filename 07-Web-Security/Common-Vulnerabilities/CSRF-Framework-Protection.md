---
title: CSRF Framework Protection
aliases:
  - Framework CSRF Protection
  - CSRF Middleware
tags:
  - web-security
  - csrf
  - django
  - express
  - defense
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# CSRF Framework Protection

> [!info]+ Key idea
>
> Modern frameworks can add CSRF protection automatically. The developer must keep it enabled, render the token, and avoid exemptions. A single exempt route can defeat the protection for a whole feature.

## 1. Fundamentals

Framework protection means the framework generates, delivers, and validates CSRF tokens. The developer enables middleware and includes a token in forms. The middleware rejects a request that lacks a valid token. This is safer than a handwritten check because it is consistent.

Django enables CSRF protection by default. Express does not include it. A maintained middleware must be added. Spring Security and Rails include protection. Each framework has its own configuration.

### 1.1 What the developer still does

A framework cannot decide which endpoints change state. The developer must use safe methods. A token must be rendered into forms. The middleware must run in the right order. Exemptions must be justified.

Framework protection is not automatic safety. It is a tool that must be configured.

An exemption is a deliberate gap. It may be needed for a webhook or a public API. It should never be added to silence a failing test. Document the reason and review it periodically. An exemption on a settings form is a serious finding.

> [!warning]+ Lab scope only
>
> All examples here use localhost lab applications with dummy data. Do not test framework protection on any site you do not own or have written permission to assess.

## 2. Technical internals

### 2.1 Django middleware

Django includes `CsrfViewMiddleware`. It checks state-changing requests. A view that returns a template should use `RequestContext` so the token is available. The `{% csrf_token %}` tag renders a hidden field. The middleware compares it with the session token.

The middleware checks unsafe methods. GET, HEAD, OPTIONS, and TRACE are treated as safe. A view that changes state on GET is not protected. Keep GET side-effect free.

Django also checks the Origin header for HTTPS requests. This is an additional layer. The token check remains primary. A request with a wrong Origin is rejected even when a token is present.

```python
# Label: deliberately vulnerable Django exemption, lab use only.
from django.views.decorators.csrf import csrf_exempt

@csrf_exempt
def vulnerable_settings(request):
    update_dummy_settings(request.POST)
    return HttpResponse("ok")

# Label: secure Django view with default protection.
def safe_settings(request):
    update_dummy_settings(request.POST)
    return HttpResponse("ok")
```

The secure view relies on middleware. A missing token produces a 403.

### 2.2 Express middleware

Express requires an explicit choice. A common library is `csurf`, now archived, or a maintained successor. Use a library that is currently maintained.

An archived library may still work but will not receive fixes. Check the maintenance status before adopting one. If you inherit an archived library, plan a migration. A CSRF library is security-critical code. It should have an active maintainer.

The middleware must be registered before the routes it protects. In Express, order is defined by the sequence of `app.use` calls. A route defined before the middleware is unprotected.

```javascript
// Label: deliberately vulnerable Express route, lab use only.
app.post("/settings-vulnerable", (req, res) => {
  updateDummySettings(req.body);
  res.json({ ok: true });
});

// Label: secure Express route with token middleware.
app.use(csrfProtection);
app.post("/settings-safe", (req, res) => {
  updateDummySettings(req.body);
  res.json({ ok: true });
});
```

The middleware must run before the route. A token must be available to the page.

### 2.3 Flask-WTF

Flask-WTF provides CSRF protection for forms. It generates a token per form. It validates on submit. A form class includes a hidden field automatically.

```python
# Label: secure Flask-WTF form.
from flask_wtf import FlaskForm
from wtforms import StringField

class SettingsForm(FlaskForm):
    display_name = StringField()

# Label: secure Flask view using the form.
@app.route("/settings-safe", methods=["POST"])
def settings_safe():
    form = SettingsForm()
    if form.validate_on_submit():
        update_dummy_name(form.display_name.data)
        return "ok"
    return "invalid token", 400
```

`validate_on_submit` checks the token. A forged request is rejected.

Flask-WTF needs a secret key. The key signs the token. Use a strong random key from configuration. Do not commit it to source control. A weak key lets an attacker forge a token.

The form class renders a hidden field when the template includes it. A custom form that omits the field will fail validation. This is a useful signal. A test that submits without a token confirms the check.

### 2.4 Request and response flow

The framework generates a token. The page renders it. The middleware validates it. The handler runs only after validation.

```mermaid
flowchart TD
    A["Framework generates token"] --> B["Page renders hidden field"]
    B --> C["User submits form"]
    C --> D["Middleware validates token"]
    D --> E{"Valid?"}
    E -- "Yes" --> F["Handler changes state"]
    E -- "No" --> G["403 response"]
```

The middleware is the gate. A handler should never be reached with an invalid token.

The diagram omits cookie handling. The framework also sets a cookie with the session. The session stores the token. The browser sends the session cookie with the request. The middleware reads the session and the submitted token. Both are needed.

A 403 response should be generic. It should not explain why the token failed. Detailed errors help an attacker tune a payload. Log the reason on the server instead.

### 2.5 Configuration checklist

- Confirm middleware is enabled.
- Confirm tokens are rendered in forms.
- Confirm the secret key is strong.
- Confirm exemptions are justified.
- Confirm cookies have SameSite.
- Confirm error pages are covered.

## 3. Security analysis

### 3.1 Root cause addressed

The framework check requires an intent signal. It removes the need for each developer to write a check.

### 3.2 Affected component

The affected component is application configuration and template rendering. A mistake in either can disable the protection.

### 3.3 Prerequisites

The middleware must be active. The token must be present. The framework version must be patched.

### 3.4 Impact of correct use

Forged cross-site requests are rejected. The protection applies across the application. This reduces the chance of a missed endpoint.

### 3.5 Limitations

Exemptions create gaps. XSS can read tokens. An API with bearer tokens may not need framework CSRF protection. A framework default can change between versions.

## 4. Prevention and mitigation

### 4.1 Primary rules

- Keep protection enabled.
- Render tokens in every form.
- Avoid exemptions.
- Test a request without a token.
- Keep libraries patched.

### 4.2 Secondary controls

- Set SameSite cookies.
- Check the Origin header.
- Use safe HTTP methods.
- Log token failures.

### 4.3 Common mistakes

A common mistake is to disable protection globally to fix a failing test. Another is to forget the token in an AJAX request. A third is to use an archived library without a replacement plan. A fourth is to exempt an entire view class.

A fifth mistake is to render a form without the token field. A sixth is to use a cached page that holds an old token. A seventh is to assume that a framework default will survive an upgrade. Each mistake leaves a gap that a forged request can use.

## 5. Practical implementation in the lab

### 5.1 Environment

Run Django and Express on distinct localhost ports. Use dummy settings. Record framework versions.

```bash
python3 manage.py check
```

This command checks the Django project configuration. Run it in the lab. It reports configuration problems before a server starts.

### 5.2 Testing the middleware

In your own lab, submit a state-changing form with and without a token. Confirm the first succeeds and the second returns 403. Repeat for each framework. Record the status codes.

### 5.3 Verification checklist

1. Confirm middleware is active.
2. Confirm every form renders a token.
3. Confirm AJAX requests include the token header.
4. Confirm exemptions are documented.
5. Confirm cookies use SameSite.

### 5.4 Troubleshooting the lab

- If the token is rejected, check the template context.
- If all requests succeed, check middleware registration.
- If AJAX fails, check the header name.

## 6. Advanced topics

### 6.1 AJAX and single-page applications

A framework form token may not fit a single-page application. Many frameworks support a header token. The page reads the token from a cookie or a meta tag. The client sends it with each request. Confirm the library supports this pattern.

### 6.2 Upgrades and defaults

Framework defaults change. A version upgrade may alter CSRF behaviour. Read release notes. Add a test that omits a token so a regression is caught.

### 6.3 Secret management

The framework uses a secret to sign tokens. A weak secret makes forgery possible. Generate it with a cryptographic random source. Store it in a secret manager or an environment variable. Rotate it on a schedule. A rotation invalidates existing tokens, so plan for active sessions.

A secret in source control is exposed. Scan the repository for keys. Remove any key that was committed. A committed key must be treated as compromised even if the repository is private.

### 6.4 Error handling

A failed token check should return a generic 403. The page should not say which part failed. Server logs can hold the detail. Include a correlation identifier so support can find the event. Do not include the token itself in logs.

A generic error also avoids information leakage about the framework version. Different frameworks format errors differently. A consistent response hides that detail.

### 6.5 Relationship to other notes

The token patterns are in [[Synchronizer-Tokens]] and [[Double-Submit-Cookies]]. The base flaw is in [[CSRF-Fundamentals]]. API cases are in [[API-CSRF-Risks]].

### 6.6 Secure development practices

Enable protection in project templates. Add lint rules for exemptions. Add regression tests. Review configuration during upgrades.

### 6.7 Defense in depth summary

Framework tokens are primary. SameSite and Origin checks support them. Only a required token removes the root cause.

Framework protection belongs to the CSRF defence family in the OWASP Top 10 2025 context. See [[CSRF-Fundamentals]] for the base flaw and [[Synchronizer-Tokens]] for the token pattern.

### 6.8 What to look for in review

Review each state-changing route. Check whether the framework middleware covers it. Check whether the form includes a token. Check whether an AJAX request sends a header. Check whether an exemption applies. A route that writes data without a check is a finding.

Review the project configuration too. Middleware must be registered. The secret key must be strong and protected. The session cookie must use SameSite. Debug mode must not reach production. These settings are easy to overlook.

### 6.9 Testing across frameworks

A simple test works everywhere. Submit a state-changing request without a token. The expected result is a 403. Submit with a valid token. The expected result is success. Repeat for each method that changes state. This test catches an exemption or a missing middleware.

Add the test to continuous integration. A new route that forgets the token will fail the test. This is more reliable than a checklist alone.

### 6.10 Framework comparison

| Framework | Protection | Default |
|---|---|---|
| Django | CsrfViewMiddleware | Enabled |
| Flask | Flask-WTF extension | Opt-in |
| Express | Middleware library | Opt-in |
| Rails | Request forgery protection | Enabled |
| Spring Security | CSRF filter | Enabled |

The table shows a general pattern. Some frameworks protect by default. Others require an explicit choice. Know which category your framework belongs to.

### 6.11 Detection engineering

Log 403 responses from CSRF validation. Alert on a burst from one source. Alert when an exempt route changes state. Alert when a form template lacks a token field. These signals catch both attacks and configuration drift.

### 6.12 Testing matrix

Use a small matrix when testing your own application.

| Test | Expected secure result |
|---|---|
| Form with token | Action succeeds |
| Form without token | 403 |
| AJAX with token header | Action succeeds |
| Exempt API route | Documented reason |
| Expired session | Rejected |
| Debug mode in production | Disabled |

Record each result. A secure deployment rejects the negative cases.

### 6.13 Remediation workflow

Enable middleware. Render tokens in forms. Add token headers for AJAX. Remove unnecessary exemptions. Set SameSite. Add regression tests. Review after upgrades.

## 7. Summary

Framework CSRF protection reduces repetitive work. Keep it enabled, render tokens, and avoid exemptions. Add tests that omit tokens. Test only in a local lab.

> [!important]+ Key takeaway
>
> A framework check only helps when it runs. Verify the middleware and the token field on every release.

## 8. Review and Response

### 8.1 Configuration audit

Check the project settings for CSRF middleware. Confirm it is registered. Confirm debug mode is off. Confirm the secret key is strong and not in source control. Confirm the session cookie uses SameSite. Confirm templates render the token. Each item is a separate possible failure.

### 8.2 Exemption audit

List every exemption. For each, write the reason. A webhook or a bearer-token endpoint may qualify. A browser-facing form does not. Remove an exemption that has no clear reason. A single exempt settings route can undo the protection for the whole feature.

### 8.3 Token delivery audit

Confirm that every form renders a hidden token field. Confirm that asynchronous requests send the token header. Confirm the header name matches the middleware. A mismatched name is a common cause of a failing test. Test both paths in a browser.

### 8.4 Response sequence

When a flaw is reported, locate the missing check. Enable middleware or remove the exemption. Add the token to the form or header. Add a regression test that omits it. Set SameSite. Deploy. Review the rest of the application for the same pattern.

### 8.5 Upgrade discipline

Framework defaults change between versions. Read release notes for security changes. Run the omit-token test after every upgrade. A check that passed before may not apply to a new route type. Treat the upgrade as a review trigger.

### 8.6 Residual risk

XSS can read a token from a page. An archived library may stop receiving fixes. A cached page can hold an old token. Review these neighbouring risks. Framework protection is strong when configured and maintained. It is not self-sustaining.

## 9. Deployment Checklist

1. Confirm the CSRF middleware is registered in the project.
2. Confirm the middleware order places validation before route handlers.
3. Confirm the secret key is strong and stored outside source control.
4. Confirm debug mode is disabled in production.
5. Confirm every form renders the token field.
6. Confirm asynchronous requests send the token header.
7. Confirm the header name matches the middleware configuration.
8. Confirm every exemption has a written reason.
9. Confirm no browser-facing form is exempt.
10. Confirm the session cookie uses Secure, HttpOnly, and SameSite.
11. Confirm a regression test omits the token on every state-changing route.
12. Confirm a test exercises the deployed path through any proxy.
13. Confirm error responses are generic and logged privately.
14. Confirm the library is maintained and has an upgrade plan.
15. Confirm release notes are read after a framework upgrade.
16. Confirm the omit-token test runs in continuous integration.
17. Confirm the lab records the framework version and both status codes.
18. Confirm any cached page with a token is not served from a shared cache.
19. Confirm review covers APIs and non-HTML endpoints as well as pages.
20. Confirm the team knows which framework defaults apply.

## 10. Extended Notes

### 10.1 Reading the framework source

A team should understand what the middleware actually checks. Read the documentation and the relevant source. Confirm which methods are protected. Confirm how the token is bound to the session. Confirm how a missing token is handled. This knowledge prevents incorrect assumptions.

### 10.2 Mixed rendering paths

An application may render pages with a template engine and also return client-side rendered views. Both paths need the token available. A template renders a hidden field. A single-page application reads a header value. Test both paths. A gap in one is enough.

### 10.3 Third-party integrations

A widget or an embedded form may post to your application. It may be exempt from the token check. Treat each exemption as a risk decision. Validate the origin and the payload. Limit what the integration can change. Review the integration after updates.

### 10.4 Reporting a finding

A report should identify the route and the missing check. It should name the middleware or setting that failed. It should recommend enabling protection rather than adding a filter. It should include a regression test that omits the token. A precise report leads to a durable fix.

## 11. Final Notes

### 11.1 Practical deployment sequence

Start by confirming the middleware is active. Add the token field to every form. Add the token header to every asynchronous request. Remove unjustified exemptions. Set SameSite on the session cookie. Add the omit-token test to continuous integration. Deploy to staging and run the full test set. Deploy to production and watch the rejection logs. This sequence is short and repeatable.

### 11.2 Common failure signals

A 403 on every form usually means the template is not rendering the token. A successful forged POST usually means the middleware is not registered or a view is exempt. A failing asynchronous request usually means the header name is wrong. A working development build that fails in production usually means a proxy stripped a header. Each signal points to a specific fix.

### 11.3 Maintenance

Read release notes after every framework upgrade. Run the omit-token test immediately. Review the exemption list. Confirm the secret key is still protected. A framework feature that changes defaults can silently weaken protection. Treat an upgrade as a review event, not a routine step.

## References

- [Django CSRF protection](https://docs.djangoproject.com/en/5.1/ref/csrf/) — Django Software Foundation. Version: 5.1. Accessed 2026-11-26.
- [Flask-WTF CSRF documentation](https://flask-wtf.readthedocs.io/en/latest/csrf/) — Flask-WTF project. Version: current. Accessed 2026-11-26.
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — OWASP. Version: current. Accessed 2026-11-26.
- [PortSwigger CSRF](https://portswigger.net/web-security/csrf) — PortSwigger. Version: current. Accessed 2026-11-26.
- [Express middleware documentation](https://expressjs.com/en/guide/using-middleware.html) — Express project. Version: current. Accessed 2026-11-26.
- [MDN: SameSite cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie/SameSite) — Mozilla. Version: current. Accessed 2026-11-26.
