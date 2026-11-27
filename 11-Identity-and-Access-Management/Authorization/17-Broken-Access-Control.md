---
title: Broken Access Control
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - vulnerability
  - owasp
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Broken Access Control

> [!info]+ Key idea
>
> Broken access control happens when a system fails to enforce who may do what. It includes missing checks, object reference flaws, privilege escalation, and forced browsing. OWASP ranks it as the top web application risk.

## Introduction

Broken access control is an umbrella term. It covers every way an application can let a subject perform an action or reach a resource that policy forbids. OWASP Top 10 places Broken Access Control at A01 in the 2021 edition. The category includes common weaknesses such as insecure direct object references, missing function-level checks, and elevation of privilege.

> [!warning+] Authorized practice only
>
> All examples in this note assume an isolated lab or an application you own. Never test access control on a production system without written permission. Use synthetic identities and data.

## Why it is so common

Access control decisions appear in many places: routes, controllers, services, templates, queries, and external services. A developer must remember to check at every point. One forgotten check creates a vulnerability.

Several factors make the problem worse.

1. Frameworks often provide authentication helpers but not complete authorization.
2. UI hiding creates the illusion of protection.
3. Endpoints multiply as features grow.
4. Automated tests often cover happy paths only.
5. Authorization logic is spread across layers instead of centralized.

> [!important]+ Hiding UI elements is not a security control
>
> Removing a button, menu item, or link only changes what a normal user sees. An attacker can send the underlying request directly with a browser proxy, a script, or a curl command. The server must enforce the decision. Treat the UI as a convenience layer, not a boundary.

A concrete example makes this clear. If the admin page hides the "delete user" button for normal users, the endpoint `/api/users/{id}` with method DELETE may still exist. An attacker who guesses the path and sends the request will succeed unless the server checks the permission. Hiding the button does nothing to stop that request.

## Categories of broken access control

### Missing authentication or authorization

A route lacks any check. Any caller, including an anonymous one, can use it. This is CWE-862, Missing Authorization.

### Object-level flaws

The server checks that a user is logged in but does not verify that the user owns the object in the request. Changing an identifier exposes another user's data. This is insecure direct object reference, or IDOR, also called broken object level authorization in APIs. See [[18-IDOR-and-BOLA]].

### Function-level flaws

The server protects the normal endpoint but not an administrative variant. A user can call an export, debug, or admin function directly. See [[19-Broken-Function-Level-Authorization]].

### Privilege escalation

The attacker gains rights beyond their role. Horizontal escalation reaches another user's data. Vertical escalation reaches administrator functions. See [[20-Horizontal-and-Vertical-Escalation]].

### Mass assignment

The attacker sets fields that the application should control, such as `role` or `tenant_id`. See [[21-Mass-Assignment]].

### Tenant isolation failures

A multi-tenant application leaks data across tenants. See [[22-Tenant-Isolation-Failures]].

### Insecure defaults

Permissions are too broad out of the box. See [[24-Insecure-Default-Permissions]].

## Common attack patterns

1. Identifier tampering. Change an integer or unique identifier in the URL or body.
2. Forced browsing. Request known or guessed paths directly.
3. Method tampering. Change GET to PUT or DELETE, or add an alternate verb.
4. Parameter pollution. Supply a parameter twice or in a different location.
5. Role or attribute injection. Add a field such as `is_admin=true` to a request body.
6. Path traversal. Use `../` sequences to reach files outside the intended directory.
7. Metadata manipulation. Replace a token or header with one from another user.

> [!note+] Enumeration
>
> Attackers often enumerate identifiers first. Sequential integers make enumeration easy. Unique identifiers raise the cost but are not a security control by themselves. Authorization must still run.

## A typical vulnerable flow

The diagram shows a request that skips the ownership check.

```mermaid
flowchart TD
  A["Attacker logs in as alice"] --> B["Server creates valid session"]
  B --> C["Attacker requests document 2002 belonging to bob"]
  C --> D["Server checks session is valid"]
  D --> E{"Session valid"}
  E -- Yes --> F["Server fetches document by id"]
  F --> G["Server returns document without checking owner"]
  G --> H["Data leaked"]
  E -- No --> I["Return 401"]
```

Explanation: the session check answers the authentication question. The missing ownership check is the authorization failure. A correct flow adds a gate between fetch and response. See [[05-Access-Decision-Flow]].

## Root causes

Broken access control usually comes from one of these design errors.

1. Trusting client identity claims. Attributes from the request are treated as facts.
2. Checking only at the edge. Gateway checks do not know object ownership.
3. Inconsistent enforcement. Some handlers check, others do not.
4. Fetch before check. The object is loaded and then a partial check runs.
5. Default allow. Unknown actions or missing rules result in access.
6. Caching decisions too long. Revoked rights remain effective.
7. Relying on obscurity. Unique identifiers or hidden buttons stand in for checks.

## Detection and testing

### Manual verification

For each protected endpoint, test with at least these subjects:

- Anonymous caller.
- Authenticated low-privilege user.
- Authenticated user from another tenant.
- Authenticated owner of the object.
- Administrator or privileged role.

Record the expected and actual status codes. A mismatch is a finding.

### Automated tests

Write unit tests that call the decision function directly and integration tests that call endpoints. Keep cases synthetic.

```python
# Synthetic access control regression tests
import unittest


class AccessControlTests(unittest.TestCase):
    def test_cross_tenant_read_denied(self):
        # alice is in tenant north, document belongs to tenant south
        decision = decide(
            subject_tenant="north",
            object_tenant="south",
            role="reader",
            action="document.read",
        )
        self.assertEqual(decision, "deny")

    def test_unknown_action_denied(self):
        decision = decide(
            subject_tenant="north",
            object_tenant="north",
            role="reader",
            action="document.export",
        )
        self.assertEqual(decision, "deny")

    def test_anonymous_denied(self):
        decision = decide(
            subject_tenant=None,
            object_tenant="north",
            role="anonymous",
            action="document.read",
        )
        self.assertEqual(decision, "deny")
```

Explanation: `decide` stands for the centralized decision function used by the application. The tests cover tenant mismatch, unknown action, and anonymous access. Purpose: prevent regressions when policy changes.

Expected output: three passing tests.

Common errors: testing only the happy path; using real data in tests; asserting only that a status is not 200 rather than the exact code.

Security considerations: keep test credentials synthetic and never commit real tokens.

Limitations: unit tests do not catch a route that forgets to call the decision function. Add integration tests that enumerate registered routes.

### Detection in production

Signals include a high rate of 403 responses from one subject, access to many object identifiers in a short time, and calls to administrative endpoints by non-administrators. Log the decision reason, the policy version, and the subject identifier. See [[31-Authorization-Audit-Logging]].

## Mitigation strategy

Use layered defenses.

1. Deny by default. No rule means no access. See [[29-Deny-by-Default]].
2. Centralize decisions in one tested module.
3. Enforce function-level checks in middleware.
4. Enforce object-level checks in handlers or data queries.
5. Derive tenant and role from server-side context.
6. Add tenant filters to every query that touches tenant data.
7. Test all subject types against all endpoints.
8. Log denials with reasons.
9. Review permissions on a schedule.
10. Keep tokens short-lived and revoke on role change.

> [!important+] Defense in depth
>
> Middleware, handler checks, and query filters each catch different mistakes. Use more than one. If middleware is omitted on a new route, the query filter still protects the data.

## Engineering example: safe Django REST Framework view

```python
# Synthetic DRF view with layered checks, no real credentials
from rest_framework.exceptions import NotFound, PermissionDenied


class DocumentViewSet:
    def get_queryset(self):
        # Data-layer filter: never exposes another tenant's rows.
        return Document.objects.filter(tenant_id=self.request.user.tenant_id)

    def retrieve(self, request, pk=None):
        doc = self.get_queryset().filter(pk=pk).first()
        if doc is None:
            raise NotFound()
        if doc.owner_id != request.user.pk and not request.user.groups.filter(
            name="readers"
        ).exists():
            raise PermissionDenied()
        return serialize(doc)
```

Explanation: `get_queryset` scopes every list and retrieve operation by tenant. `retrieve` adds an ownership or group check. A missing object returns 404. A visible but unauthorized object returns 403.

Expected output: 200 for allowed subjects, 404 for missing or cross-tenant objects, 403 for in-tenant unauthorized users.

Common errors: using `Document.objects.all()` in the queryset; checking ownership in the serializer after data is returned.

Limitations: this view does not protect custom actions. Add permission classes for them. See [[25-Permission-Middleware]].

## Summary

Broken access control is a family of failures where the server does not enforce who may do what. It includes missing checks, object references, function-level gaps, escalation, mass assignment, tenant leaks, and insecure defaults. Hiding UI elements is not enforcement because an attacker can call endpoints directly. Prevent it with deny by default, centralized decisions, layered checks, server-derived context, tests across subject types, and detailed denial logs.

## Standards Mapping

OWASP Top 10 A01 covers broken access control in web applications. OWASP API Security Top 10 separates object-level and function-level failures. CWE provides identifiers such as CWE-862 for missing authorization and CWE-639 for user-controlled keys. NIST SP 800-53 family AC describes the controls that prevent these failures.

The mapping helps teams translate a finding into a control. A CWE-639 finding calls for object-level checks. A CWE-862 finding calls for function-level checks.

## Threat Modeling View

Use STRIDE to place access control failures. Spoofing attacks authentication. Tampering can change identifiers or role fields. Repudiation follows from weak audit logs. Information disclosure is the typical result of object-level flaws. Denial of service may follow from expensive privileged operations. Elevation of privilege is the result of function-level flaws.

Draw trust boundaries around the server, the data store, and downstream services. At each boundary, ask which identity is used and which decision is enforced. See [[23-Confused-Deputy]].

## Review Process

A practical review asks these questions for every endpoint.

1. What is the business action?
2. Which role may call it?
3. Which objects may that role touch?
4. Where is the tenant condition?
5. What happens when the role store fails?
6. Is the decision logged with a reason?

An endpoint that cannot answer all six is a finding.

## Common Mistakes and Misconceptions

Mistake one: relying on unique identifiers to hide objects.

Mistake two: treating a valid token as a permission.

Mistake three: checking only the most common action.

Mistake four: ignoring export and bulk endpoints.

Mistake five: assuming a gateway check covers object ownership.

## Review Questions

1. Why is broken access control ranked highly by OWASP?
2. Which STRIDE categories relate to authorization?
3. What is the difference between CWE-862 and CWE-639?
4. Why do bulk endpoints need checks?
5. Why must decisions be logged with reasons?

## Additional Practical Example: Route Checklist Test

```python
# Synthetic route checklist, no real credentials
def check_route(route):
    problems = []
    if not route.required_permission:
        problems.append("no function-level check")
    if route.touches_objects and not route.object_check:
        problems.append("no object-level check")
    if route.touches_tenant_data and not route.tenant_filter:
        problems.append("no tenant filter")
    return problems
```

Explanation: the function reports missing checks for one route.

Expected output: a list of problem strings.

Testing: assert a fully protected route returns an empty list.

## References

- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP Access Control Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Access_Control_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP REST Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/REST_Security_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-27.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
