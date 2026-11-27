---
title: Deny by Default
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - engineering
  - secure-defaults
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Deny by Default

> [!info]+ Key idea
>
> Deny by default means access is refused unless an explicit rule allows it. An unknown action, a missing attribute, or an unavailable policy service must never become permission.

## Introduction

Default behavior decides what happens when the system does not know enough. A permissive default turns every mistake into a security hole. A restrictive default turns mistakes into outage or denial, which is safer.

Deny by default appears in access control lists, policy languages, firewalls, framework settings, and secure coding rules. It is one of the simplest and most valuable design decisions.

> [!important]+ The rule
>
> No matching rule means deny. Missing context means deny. Dependency failure means deny. Only an explicit allow grants access.

## Why permissive defaults are dangerous

Consider a router with a catch-all handler. A developer adds a new endpoint and forgets to add a permission check. With a permissive default, the endpoint is public. With a restrictive default, the endpoint denies everyone until a rule is added.

Permissive defaults also amplify other bugs:

- A role lookup that returns an empty list may be treated as "no restrictions".
- A policy engine that times out may be treated as "allow".
- An empty ACL may be interpreted as "everyone".
- A missing parameter may be interpreted as "all tenants".

Each case converts a technical failure into a data breach.

## Where to apply it

1. Access control lists. No matching entry denies.
2. Policy languages. A default deny rule sits at the top of the policy.
3. Framework permissions. The default permission class requires authentication.
4. Route mapping. Unmapped protected routes deny.
5. Data queries. Missing tenant context produces an empty result.
6. Service calls. A downstream service denies calls without verified identity.
7. Feature flags. A new feature is off until enabled.
8. Network controls. Firewalls deny unless a rule allows.

## Decision matrix

| Condition | Permissive default | Restrictive default |
|---|---|---|
| No rule matches | Allow | Deny |
| Attribute missing | Treat as unrestricted | Deny |
| Policy engine down | Fail open | Fail closed |
| Empty role list | No restrictions | Deny |
| Unknown action | Allow | Deny |
| New endpoint | Public | Protected |

## Failure flow

```mermaid
flowchart TD
  A["Request arrives"] --> B{"Rule matched"}
  B -- No --> C["Deny by default"]
  B -- Yes --> D{"Rule effect"}
  D -- Deny --> C
  D -- Permit --> E{"All required attributes present"}
  E -- No --> C
  E -- Yes --> F{"Dependencies healthy"}
  F -- No --> C
  F -- Yes --> G["Allow"]
```

Explanation: the request must clear every gate. Any unknown state denies. Purpose: make fail-closed behavior visible.

## Engineering examples

### Deny-by-default policy function

```python
# Synthetic closed policy, no real credentials
def decide(subject_roles, action, subject_tenant, object_tenant):
    """Return permit only for explicitly allowed combinations."""
    if subject_tenant != object_tenant:
        return "deny"
    allowed = {
        "document.read": {"reader", "owner"},
        "document.delete": {"owner"},
    }
    roles = allowed.get(action)
    if roles is None:
        # Unknown action: deny, do not infer permission.
        return "deny"
    return "permit" if set(subject_roles) & roles else "deny"
```

Explanation: the map is an allow list. An unknown action is denied. A missing role is denied.

Expected output: `permit` or `deny`.

Common errors: returning `permit` after the map lookup; treating an empty role set as admin.

Security considerations: log the reason for each denial path.

Testing: assert denial for unknown action, empty roles, cross tenant, and an allowed case.

### Deny-by-default DRF settings

```python
# Synthetic DRF settings, no real credentials
REST_FRAMEWORK = {
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
    ],
}
```

Explanation: every view requires authentication by default. Purpose: a new view is not accidentally public.

Expected output: anonymous requests receive 401 or 403.

Common errors: using `AllowAny` as the default; marking an entire viewset public to make testing easier.

Limitations: authentication is not authorization. Add object checks.

### Deny-by-default Express routing

```javascript
// Synthetic Express default denial, no real secrets
function requireMappedPermission(req, res, next) {
  const permission = PERMISSION_FOR[`${req.method} ${req.route?.path}`];
  if (!permission) {
    return res.status(403).json({ error: "no permission mapping" });
  }
  if (!req.ctx.roles.includes(permission)) {
    return res.status(403).json({ error: "permission denied" });
  }
  return next();
}

app.use("/api/admin", requireMappedPermission, adminRouter);

// Explicitly public routes are declared separately and kept minimal.
app.get("/api/health", healthHandler);
```

Explanation: unmapped admin routes are denied. Purpose: protect new admin endpoints by default.

Expected output: 403 for unmapped or unauthorized routes.

Common errors: placing public routes under the protected prefix; adding a wildcard allow rule.

## Fail closed under dependency failure

A policy decision point may be unavailable. The enforcement point must deny.

```python
# Synthetic fail-closed decision call, no real credentials
def remote_decision(request):
    try:
        return pdp_client.decide(request, timeout=0.2)
    except (TimeoutError, ConnectionError):
        audit.error("pdp unavailable action=%s", request.action)
        return Decision(effect="deny", reason="pdp-unavailable",
                        policy_version="unknown")
```

Explanation: a dependency failure returns a denial and logs an alert condition. Purpose: avoid fail-open shortcuts.

Expected output: a deny decision when the PDP is unavailable.

Common errors: catching the exception and returning an allow; retrying so long that the request hangs.

Security considerations: alert operators. A PDP outage is an availability incident, not a reason to bypass policy.

## Tradeoffs

Deny by default can cause outages when rules are incomplete. Manage this with:

1. Canary rollout of new rules.
2. Clear error messages for internal developers.
3. A small, reviewed set of explicit public routes.
4. Monitoring of denial rates after deployment.
5. Break-glass access with strong logging.

> [!note+] Security versus availability
>
> Deny by default favors confidentiality and integrity. Teams must plan operations so that legitimate users are not blocked. The fix is better rules, not a permissive default.

## Testing

1. Assert that an unknown action denies.
2. Assert that an unmapped route denies.
3. Assert that missing attributes deny.
4. Assert that a dependency failure denies.
5. Assert that a new view without explicit permissions denies anonymous access.
6. Keep a test that lists all intentional public routes.

See [[30-Authorization-Testing]].

## Summary

Deny by default means no rule, missing context, or dependency failure results in denial. Apply it to ACLs, policies, framework settings, route mapping, queries, and service calls. Permissive defaults convert mistakes into breaches. Handle partial systems with canary rollouts, explicit public route lists, and monitoring. Test every failure path.

## Deny by Default in Different Layers

Network controls deny unused ports. Firewalls deny traffic without a rule. Web frameworks require authentication unless a view is public. Policy engines deny when no rule matches. Databases can use default-deny views.

The same principle appears at every layer. Consistency makes behavior predictable. A system with deny defaults in most layers but allow defaults in one has a weak link.

## Exceptions and Break Glass

Emergency access is a legitimate exception. Implement it with a separate path, strong authentication, time limits, and full logging. A break-glass account should alert when used.

> [!warning+] An exception without expiry becomes a standing privilege
>
> Require an expiry and a reason for every exception. Review them on a schedule.

## Measuring Default Safety

A useful metric is the ratio of explicit allows to implicit decisions. A high number of implicit allows suggests permissive defaults. Track it during code review.

## Common Mistakes and Misconceptions

Mistake one: using a default allow for convenience during development and forgetting to change it.

Mistake two: treating a missing attribute as unrestricted.

Mistake three: failing open when a dependency is unavailable.

Mistake four: marking a whole router public to make a test pass.

## Review Questions

1. Where should deny by default apply?
2. How should break-glass access work?
3. What metric suggests permissive defaults?
4. What should happen when a policy service fails?

## Additional Practical Example: Config Assertion

```python
# Synthetic default check, no real credentials
def is_closed(settings):
    return settings.get("default_permission") == "deny"
```

Explanation: the function asserts a closed default.

Expected output: a boolean.

Testing: assert an open default fails the check.

## References

- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP Secure Coding Practices](https://owasp.org/www-project-secure-coding-practices-quick-reference-guide/) — OWASP. Accessed 2026-11-27.
- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
- [CWE-732: Incorrect Permission Assignment for Critical Resource](https://cwe.mitre.org/data/definitions/732.html) — MITRE. Accessed 2026-11-27.
