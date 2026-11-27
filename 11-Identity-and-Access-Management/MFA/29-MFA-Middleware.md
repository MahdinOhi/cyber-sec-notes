---
title: MFA Middleware
module: Identity and Access Management
category: Implementation
difficulty: Advanced
tags:
  - mfa
  - middleware
  - django
  - flask
  - enforcement
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# MFA Middleware

> [!info]+ Key idea
>
> Middleware enforces MFA policy for every request so no route can forget the check. It compares the session's achieved assurance with the requirement for the requested action and fails closed.

## Introduction

A check placed inside one view protects one route. A check placed in middleware protects every route that matches its scope. MFA enforcement belongs in middleware because omissions are easy and consequential.

The middleware has a simple job. It reads the server-side session, reads the requirement for the current request, compares them, and either allows the request or returns a step-up response. It must never perform the sensitive action itself.

Django provides `django-otp` middleware that makes verified devices available on the request. Applications add their own assurance policy layer. Flask has no built-in equivalent, so a `before_request` handler or decorator provides the same function.

This note covers both implementations, the failure modes, and testing. [[03-Step-Up-and-Adaptive-Authentication]] describes the policy inputs and [[30-Step-Up-Implementation]] the challenge flow.

## What Middleware Should Enforce

A well-scoped middleware enforces the following rules.

Every request to a protected route has an authenticated session.

The session's achieved AAL meets the minimum for the route.

The assurance is fresh according to the timeout for its level.

The challenge endpoints remain reachable so a low-assurance session can upgrade.

Failures produce a consistent response that the client can interpret.

Decisions are logged without secrets.

The middleware must not trust client-supplied AAL values. It derives assurance from server-side session state.

## Django Middleware

`django-otp` supplies `OTPMiddleware`, which attaches verified devices to the request. The application adds a policy middleware after authentication.

```python
import time
from django.http import JsonResponse

PROTECTED_PREFIXES = ("/api/admin/", "/api/export/")
AAL_TIMEOUTS = {1: 30 * 24 * 3600, 2: 24 * 3600, 3: 12 * 3600}

class AssuranceMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        path = request.path
        if any(path.startswith(prefix) for prefix in PROTECTED_PREFIXES):
            if not request.user.is_authenticated:
                return JsonResponse({"error": "authentication required"}, status=401)
            required = 2 if path.startswith("/api/admin/") else 3
            achieved = int(request.session.get("aal", 1))
            last = float(request.session.get("last_reauth", 0))
            fresh = (time.time() - last) <= AAL_TIMEOUTS.get(achieved, 0)
            if achieved < required or not fresh:
                return JsonResponse(
                    {"error": "step up required", "required_aal": required},
                    status=428,
                )
        return self.get_response(request)
```

Purpose: block requests to protected prefixes unless the session has sufficient fresh assurance.

Prerequisites: Django 5.x. Dependencies: none beyond Django.

Installation: add the class to `MIDDLEWARE` after `AuthenticationMiddleware` and after `django_otp.middleware.OTPMiddleware`.

Explanation: `PROTECTED_PREFIXES` scopes enforcement. `AAL_TIMEOUTS` mirrors the NIST guidance. The middleware returns `428 Precondition Required` so clients know to trigger step-up. Expected output is either the normal response or a JSON error.

Error handling: a missing session field is treated as insufficient assurance. Security considerations: keep challenge endpoints outside the protected prefixes, or allow them explicitly. Limitations: this example uses path prefixes; a production policy should use named routes or a policy table. Testing should assert that an AAL1 session receives 428, that a stale AAL2 session receives 428, and that an unauthenticated request receives 401.

## Flask Before-Request Handler

Flask applies a handler to every request. The example uses a policy table keyed by endpoint.

```python
from flask import jsonify, request, session
import time

AAL_TIMEOUTS = {1: 30 * 24 * 3600, 2: 24 * 3600, 3: 12 * 3600}
REQUIREMENTS = {
    "admin.list_users": 2,
    "export.create": 3,
}

@app.before_request
def enforce_assurance():
    required = REQUIREMENTS.get(request.endpoint)
    if required is None:
        return None
    if not session.get("user_id"):
        return jsonify({"error": "authentication required"}), 401
    achieved = int(session.get("aal", 1))
    last = float(session.get("last_reauth", 0))
    if achieved < required or (time.time() - last) > AAL_TIMEOUTS[achieved]:
        return jsonify({"error": "step up required"}), 428
    return None
```

Purpose: enforce AAL per endpoint in Flask.

Prerequisites: Flask 3.x and a session implementation. Dependencies: Flask.

Installation: `python3 -m pip install Flask`.

Explanation: `request.endpoint` names the view function, which is more stable than a URL string. Missing requirements allow the request, so the policy table must be complete. Expected output is `None` to continue or a JSON error tuple.

Error handling: fail closed on missing fields. Security considerations: set secure cookie attributes and keep session state server-side where possible. Limitations: the example omits risk signals and audit logging. Testing should assert each endpoint requirement and the timeout behaviour.

## Challenge Endpoints and Exemptions

If middleware protects everything, the user can never upgrade. Define an explicit allowlist for challenge endpoints. Keep that list small and review it.

A challenge endpoint must still require the current primary session. It should not be reachable anonymously. After success, it raises the session AAL and rotates the session key.

Do not exempt static files or health checks from authentication policy without a clear reason. A health endpoint that reveals user data is a common oversight.

## Failure Modes

Failing open is the worst middleware bug. A policy service outage must not allow the request. Keep a local copy of the policy and deny if neither source is available.

Stale assurance is another bug. Compare timestamps, not only levels.

Incomplete coverage occurs when a new route is added outside the protected prefix. Enumerate routes in a test and assert each has a requirement.

Client trust occurs when the middleware reads an AAL value from a header or cookie. Derive it from server state.

Session fixation occurs when assurance is raised without rotating the session key. Call `cycle_key()` in Django or rebuild the session in Flask.

## Logging

Log the subject, endpoint, required AAL, achieved AAL, outcome, and time. Do not log codes or keys. Alert on a high rate of 428 responses, which may indicate an attack or a broken challenge flow.

Aggregate metrics show whether policy is too strict. A route that generates many step-ups for legitimate users may need a different requirement, but change the policy deliberately.

## Comparison of Approaches

| Approach | Scope | Strength | Weakness |
|---|---|---|---|
| View decorator | One view | Simple | Easy to forget |
| URL prefix middleware | Group of routes | Broad coverage | Prefix mistakes |
| Policy table | Named endpoints | Explicit and auditable | Requires maintenance |
| Framework permissions | Integrated with auth | Familiar | May not express AAL |

Use a policy table with middleware where possible. It gives both breadth and precision.

## Testing

A lab validation plan should assert the following. Each protected endpoint has a requirement. An unauthenticated request is denied. A low-AAL request receives 428. A fresh sufficient session proceeds. A stale session receives 428. A challenge endpoint is reachable from a low-AAL session. Successful step-up rotates the session key. No code or secret appears in logs. A missing policy entry fails closed.

## Common Mistakes

Protecting only the HTML view and forgetting the API is a frequent mistake.

Allowing a header to set the AAL is a critical flaw.

Raising assurance without rotating the session key enables fixation.

Exempting too many paths creates gaps.

Accepting a token or assertion without validating its context is a broader error that applies here too. [[04-Authentication-Assurance-Levels]] explains assurance claims.

## Middleware Architecture Deep Dive

Middleware is the right enforcement point because it sees every request. A view-level check protects one route and is easy to forget. A middleware check protects a scope and is easy to audit. The key is to define the scope precisely so that enforcement does not block the challenge endpoints that allow a user to upgrade.

Separate three concerns. The policy store maps an action or endpoint to a required AAL. The session store holds the achieved AAL and timestamp. The enforcement component compares them. Keeping the policy in a table or object makes it reviewable.

The middleware must not trust client input. An AAL value in a header, cookie, or request body is untrusted. Derive it from the server-side session record. If the session backend is unavailable, deny the request.

For Django, `django-otp` supplies `OTPMiddleware`, which attaches verified devices to the request. The application policy middleware runs after it. For Flask, a `before_request` handler reads `request.endpoint` and consults the policy table.

### Scope Definition

Path prefixes are convenient but fragile. A new route under a different prefix may escape enforcement. A policy table keyed by endpoint name is more precise. Combine both: a prefix rule for broad coverage and a table for explicit requirements.

Build a test that enumerates all registered routes and asserts each has a requirement or an explicit exemption. Static assets and health checks may be exempt, but they must not expose user data. A health endpoint that returns account counts is a data leak.

Challenge endpoints need an exemption from the requirement they satisfy. Keep the exemption list small and require an authenticated session even there. A challenge endpoint that works anonymously is a denial-of-service vector.

### Failure Behaviour

Fail closed on every error. A missing session field, an unavailable policy store, a parsing error, or an exception in evaluation must deny the request. Return a consistent response that the client can interpret, such as HTTP 428 with a step-up hint.

A high rate of 428 responses is a useful metric. It may indicate an attack, a broken challenge flow, or a policy that is too strict. Aggregate by endpoint and account.

Do not perform any part of the sensitive action before enforcement passes. A middleware that sets a flag but lets the view proceed is not enforcement. The view should assume that the middleware has already denied insufficient requests.

### Session Rotation

When assurance increases, rotate the session identifier. In Django call `cycle_key()`. In Flask clear and rebuild the session with only non-security data. Without rotation, an attacker who fixed the identifier before authentication shares the upgraded session.

Set the AAL and timestamp in the same update. A level without a timestamp cannot be checked for freshness. Use the timeout table from NIST as the starting point: roughly 30 days at AAL1, 24 hours at AAL2, and 12 hours at AAL3.

### Logging and Audit

Log the subject, endpoint, required AAL, achieved AAL, outcome, and time. Do not log codes, keys, or challenges. Include a decision reason such as insufficient level, stale assurance, or unauthenticated.

Audit changes to the policy table. A change that lowers a requirement is security-relevant and should be reviewed. Version the policy in source control.

### Worked Scenarios with Synthetic Identities

Scenario one: `ada.lovelace@example.test` requests a bulk export with an AAL1 session. The middleware finds a requirement of AAL2, compares, and returns 428. The export view never runs.

Scenario two: `grace.hopper@example.test` has an AAL2 session from twelve hours ago. The inactivity timeout is one hour. The middleware denies the request despite the level being sufficient.

Scenario three: An attacker sends a request with a forged `X-AAL: 3` header. The middleware ignores it because it reads server-side session state. The request is denied.

### Comparison of Enforcement Points

| Point | Coverage | Precision | Maintenance |
|---|---|---|---|
| View decorator | One route | High | High effort |
| Prefix middleware | Route group | Medium | Low effort |
| Endpoint policy table | Named routes | High | Medium effort |
| Framework permission system | Integrated | Medium | Familiar |

A policy table with middleware gives the best balance. Add route enumeration tests to prevent gaps.

### Validation Checklist

A lab plan should assert the following. Each protected endpoint has a requirement. An unauthenticated request is denied. A low-AAL request receives 428. A stale session receives 428. A sufficient session proceeds. A challenge endpoint is reachable from a low-AAL session. Successful step-up rotates the session key. A client-supplied AAL header is ignored. No secret appears in logs. A missing policy entry fails closed.

## Complete Policy Engine Design

A policy engine turns the abstract idea of assurance into a concrete decision. It needs three inputs: the action being requested, the session's achieved assurance, and the time since that assurance was established. It produces one of three outputs: allow, require step-up, or deny.

Represent requirements as data. A dictionary mapping endpoint names to minimum AAL values is enough for a small application. A larger system may use a table with action, minimum AAL, required authenticator properties, and freshness override. Store it in version control and review changes like code.

Represent session assurance as a small immutable object. Include the AAL, the factor categories used, the authentication timestamp, and whether a non-exportable key was used. Derive it from server-side session state on every request. Do not let the client supply any part of it.

The comparison is deterministic. If achieved AAL is below required, step up. If the timestamp is older than the timeout for the achieved level, reauthenticate. If the policy requires phishing resistance and the session did not use an origin-bound method, step up with an appropriate authenticator.

Risk signals may raise the requirement but must not replace a factor. A new device might raise the requirement from AAL1 to AAL2. It does not create assurance on its own. NIST states this explicitly. [[03-Step-Up-and-Adaptive-Authentication]] covers the signal model.

## Django Middleware Details

`OTPMiddleware` from `django-otp` sets `request.otp_device` when a verified device is present in the session. The application middleware should read that alongside its own session fields. Order matters: authentication middleware runs first, then OTP middleware, then the assurance policy middleware. A policy middleware placed before authentication would see anonymous users for every request.

The example policy uses path prefixes. A production system should prefer named URLs or a route table. Path prefixes can match unrelated routes, for example an API route that happens to begin with `/api/admin/`. A test that enumerates `django.urls.get_resolver().url_patterns` can assert that every route has an explicit requirement or exemption.

Django sessions can be stored in the database, cache, or signed cookies. For assurance values, server-side storage is preferred. A signed cookie is readable by the client, so a plaintext AAL field could be inspected and might encourage client-side tampering attempts. The signature prevents modification, but exposing security state is unnecessary.

When the policy denies a request, return a structured response. HTTP 428 with a JSON body naming the required AAL lets the client start the correct challenge flow. A generic 403 would force the client to guess.

## Flask Before-Request Details

Flask's `before_request` handler runs before each view. It can read `request.endpoint`, which is the name of the view function. This is more stable than a URL string because routes can have parameters and multiple rules can point to one endpoint.

A missing entry in the policy table is the dangerous case. The example returns `None`, which allows the request. A safer production design fails closed for any endpoint inside a protected namespace. Use an explicit allowlist for public endpoints. This avoids a new route being unprotected by default.

Flask's default client-side session stores data in a signed cookie. Assurance fields are therefore readable by the client. The signature protects integrity, but the values are exposed. For high-assurance applications use a server-side session extension. The example sets secure cookie attributes, which is necessary but not sufficient.

Session rotation in Flask is done by clearing and rebuilding the session. Preserve only the user identifier and non-security preferences. Copying all old values would copy the stale AAL and defeat the upgrade.

## Logging and Monitoring

Log one decision event per denied request. Include the subject, endpoint, required AAL, achieved AAL, timestamp, and reason. Do not log request bodies, codes, or tokens. A high rate of denials by one account may indicate an attack. A high rate across all accounts may indicate a policy error.

Monitor policy changes. A change that lowers a requirement should trigger review. Store the policy in version control with a change log. Security-relevant configuration deserves the same scrutiny as code.

## Validation Checklist

A lab plan should assert the following. Each protected endpoint has a requirement. An unauthenticated request is denied. A low-AAL request receives 428. A stale session receives 428. A sufficient session proceeds. A challenge endpoint is reachable from a low-AAL session. Successful step-up rotates the session key. A client-supplied AAL header is ignored. A missing policy entry fails closed. No secret appears in logs. Every denial produces an audit event.

## Final Review Notes

Middleware is the right enforcement point because it covers every request. Define requirements as data, derive assurance from server-side session state, compare level and freshness, and fail closed. A client-supplied AAL value is untrusted.

Keep challenge endpoints reachable but tightly controlled. Exempt them from the requirement they satisfy, require an authenticated session, and rate limit them. A challenge endpoint that works anonymously is a denial-of-service vector.

Rotate the session identifier when assurance increases. Set the AAL and timestamp in the same update. Apply timeouts for the new level. A level without a timestamp cannot be checked for freshness.

Test route coverage by enumerating endpoints and asserting each has a requirement or an explicit exemption. New routes should fail the test until policy is updated. This is the main advantage of a policy table over scattered checks.

Log decisions with subject, endpoint, required and achieved AAL, outcome, and reason. Do not log codes or tokens. A high rate of denials is a metric that can indicate an attack or a broken flow.

## Review and Validation Summary

Middleware enforcement is what makes MFA policy reliable. Define requirements as data, derive assurance from server-side state, compare level and freshness, and fail closed. Keep challenge endpoints reachable but controlled. Rotate the session key on upgrade.

A release gate should enumerate routes and assert coverage, test low-AAL and stale sessions, test that client headers are ignored, test that a missing policy entry fails closed, and scan logs for secrets. These checks prevent the gaps that view-level checks allow.

## Additional Implementation Notes

Consider a request that matches two rules with different requirements. Define a resolution rule, such as the highest requirement wins. An undefined rule order can let a request pass with the weaker level. Write the resolution in policy and test it.

Consider an endpoint that is exempt from policy but calls another service that requires assurance. The exemption does not propagate. Keep enforcement at the boundary that owns the sensitive action.

Consider a background task that performs a sensitive operation. Middleware only sees HTTP requests. Tasks need their own assurance check or must be triggered only by a request that already passed. Do not let a scheduled job become a bypass.

## Last Review Point

Enforcement belongs at the boundary that sees every request. Keep requirements in data, derive assurance from server state, fail closed, and rotate the session on upgrade. Enumerate routes in tests so a new endpoint cannot silently escape policy. Challenge endpoints are the only deliberate exemptions and must stay authenticated and rate limited.

## Additional Review Material

Consider the case where a reverse proxy strips or adds headers. A middleware that reads a header for assurance is already unsafe, but a proxy that rewrites the URL can also break prefix matching. Test the policy against the production routing topology.

Consider the case where an endpoint is added by a plugin after startup. A static route enumeration test will miss it. Use framework signals or a startup assertion that checks the final URL map. Fail deployment if an unmapped protected namespace appears.

Consider the case where the policy store is a remote service. A network delay on every request harms performance. Cache the policy locally with a short expiry and a signed version, and fail closed if neither the cache nor the service is available.

Consider the case where an attacker requests a protected endpoint thousands of times. Each denial produces a log event. Rate limit logging or sample repeated denials to avoid overwhelming the log pipeline while keeping the first events for investigation.

## Closing Summary Extension

A final deployment point: run the policy tests in continuous integration. A new route that lacks a requirement should break the build. This is the practical advantage of keeping requirements in data. A scattered set of view decorators cannot be checked automatically and will eventually produce a gap.

## Final Validation Note

Before closing the review, confirm that denial responses do not reveal which requirement failed. A message naming the required AAL is acceptable; a message listing the user's current factors is not. Keep detailed reasons in the audit log. A consistent response shape also makes client-side step-up handling simpler and less error-prone.

## Summary

MFA middleware enforces assurance policy for every request. Use `django-otp` middleware plus an application policy layer in Django, and a `before_request` handler in Flask. Compare server-side AAL and freshness with a per-endpoint requirement, keep challenge endpoints explicitly reachable, rotate the session key after step-up, and fail closed. Continue with [[30-Step-Up-Implementation]] and [[31-MFA-Status-Management]].

## References

- [Django documentation: Middleware](https://docs.djangoproject.com/en/stable/topics/http/middleware/) — Django Software Foundation. Accessed 2026-11-27.
- [django-otp documentation](https://django-otp.readthedocs.io/) — django-otp contributors. Accessed 2026-11-27.
- [Flask documentation: before_request](https://flask.palletsprojects.com/en/stable/api/#flask.Flask.before_request) — Pallets. Accessed 2026-11-27.
- [NIST Special Publication 800-63B, Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html) — NIST. 2025. Accessed 2026-11-27.
- [RFC 9110: HTTP Semantics, section 15.5.20](https://www.rfc-editor.org/rfc/rfc9110) — IETF. Accessed 2026-11-27.
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
