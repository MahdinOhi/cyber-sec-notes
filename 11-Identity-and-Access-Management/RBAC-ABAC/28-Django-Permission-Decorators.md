---
title: Django Permission Decorators
module: Identity and Access Management
category: Implementation
difficulty: Intermediate
tags:
  - identity-and-access-management
  - django
  - python
  - authorization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://docs.djangoproject.com/en/stable/topics/auth/default/
  - https://docs.djangoproject.com/en/stable/ref/contrib/auth/
---

# Django Permission Decorators

> [!info]+ Key idea
>
> Django provides `login_required`, `permission_required`, and `user_passes_test` decorators for view-level authorization. They check the authenticated user and the permissions granted through Django's user and group model. Object-level checks require additional code or Django REST Framework object permissions.

> [!warning]+ Decorator scope
> >
> A decorator protects one view. Every view that reaches a protected resource must carry the appropriate check. A single forgotten decorator leaves an open endpoint.

## Introduction

Django includes an authentication system with users, groups, and permissions. Permissions are named records with an application label and a codename, such as `billing.view_invoice`. Users may hold permissions directly or through groups. Groups are the closest Django equivalent to roles in RBAC, although Django's model is simpler than the formal RBAC model.

View decorators are the most direct way to enforce authorization in a Django view. `login_required` refuses anonymous users. `permission_required` checks a named permission. `user_passes_test` evaluates a callable against the user. Django REST Framework adds permission classes for application programming interfaces.

These tools enforce function-level authorization. They do not check object ownership. A user with the change permission on invoices can change every invoice unless the view also verifies that the invoice belongs to the user's scope. This is a common source of broken access control and is covered in the Authorization module of this vault under Insecure Direct Object References.

The examples in this note use synthetic model names and no real credentials. Run them in a local development project with a test database.

## Prerequisites and Installation

The examples require Python 3, Django, and optionally Django REST Framework. Install them in a virtual environment.

```bash
python -m venv .venv
. .venv/Scripts/activate
python -m pip install django djangorestframework
django-admin startproject iamlab
cd iamlab
python manage.py startapp billing
```

Add `billing` to `INSTALLED_APPS` in the project settings, then run migrations. The lab uses SQLite for simplicity. A production system uses a managed database and a separate secret store. Never place a real secret in settings committed to source control.

Define a model with a default permission set. Django creates add, change, delete, and view permissions for each model automatically.

```python
from django.db import models

class Invoice(models.Model):
    reference = models.CharField(max_length=40)
    amount = models.DecimalField(max_digits=12, decimal_places=2)
    owner = models.ForeignKey(
        "auth.User", on_delete=models.CASCADE, related_name="invoices")
    tenant_id = models.CharField(max_length=40)
```

The owner field supports object-level checks. The tenant field supports multi-tenant scoping. Both are needed because a function-level permission alone is too broad.

## Function-Level Authorization

The following view uses decorators to require authentication and a specific permission.

```python
from django.contrib.auth.decorators import login_required, permission_required
from django.shortcuts import get_object_or_404, HttpResponse

@login_required
@permission_required("billing.view_invoice", raise_exception=True)
def invoice_detail(request, invoice_id):
    invoice = get_object_or_404(Invoice, id=invoice_id)
    return HttpResponse(invoice.reference)
```

`login_required` redirects anonymous users to the login page. `permission_required` raises a permission error for authenticated users who lack the permission. The decorator order matters: `login_required` should run first so that anonymous users are redirected rather than receiving a permission error.

This view is still insecure for object-level access. Any user with `billing.view_invoice` can read any invoice by changing the identifier. Add an ownership check.

```python
@login_required
@permission_required("billing.view_invoice", raise_exception=True)
def invoice_detail(request, invoice_id):
    invoice = get_object_or_404(
        Invoice, id=invoice_id, owner=request.user,
        tenant_id=request.user.profile.tenant_id)
    return HttpResponse(invoice.reference)
```

The query itself enforces ownership and tenant scope. Filtering in the query is better than fetching the object and returning an error afterwards, because it avoids leaking information about whether the identifier exists. A missing object and a forbidden object both produce a not-found response.

## Custom Checks

`user_passes_test` supports checks that are not expressed as named permissions.

```python
from django.contrib.auth.decorators import user_passes_test

def is_active_with_mfa(user):
    return user.is_authenticated and user.is_active and \
        getattr(user.profile, "mfa_enrolled", False)

@user_passes_test(is_active_with_mfa)
def sensitive_report(request):
    return HttpResponse("report")
```

The callable returns a boolean. A false result redirects to the login page by default. Include `is_authenticated` in the callable because `user_passes_test` does not require a logged-in user automatically. Include an explicit active check because Django's permission checks do not always reject inactive accounts in custom code.

A cleaner approach for reusable logic is a custom decorator that combines authentication, permission, and context checks. Keep it small and apply it consistently.

## Django REST Framework

Application programming interfaces should use permission classes rather than view decorators.

```python
from rest_framework.permissions import BasePermission, IsAuthenticated
from rest_framework.decorators import permission_classes
from rest_framework.response import Response

class IsTenantMember(BasePermission):
    def has_object_permission(self, request, view, obj):
        return obj.tenant_id == request.user.profile.tenant_id

@permission_classes([IsAuthenticated, IsTenantMember])
def invoice_view(request, invoice_id):
    return Response({"ok": True})
```

`IsAuthenticated` handles the identity check. `IsTenantMember` compares the object's tenant with the user's tenant. In a class-based view, also override `get_queryset` to filter by tenant so that object lookup cannot reach another tenant's records.

Django REST Framework also provides `DjangoModelPermissions`, which maps HTTP methods to Django model permissions, and `DjangoObjectPermissions`, which adds object-level checks when a backend supports them. Use these where they fit, but verify that the mapping matches the intended business action. GET maps to view, POST to add, PUT and PATCH to change, and DELETE to delete. If approve is a separate business action, define a custom permission rather than overloading change.

## Groups as Roles

Django groups can approximate roles. Create a group for each job function, assign the appropriate model permissions to it, and place users in the group.

```python
from django.contrib.auth.models import Group, Permission
from django.contrib.contenttypes.models import ContentType

ct = ContentType.objects.get_for_model(Invoice)
perm = Permission.objects.get(
    content_type=ct, codename="view_invoice")
group, _ = Group.objects.get_or_create(name="Invoice Reader")
group.permissions.add(perm)
user.groups.add(group)
```

The group is the role. The user-group relation is the assignment. The permission-group relation is the permission mapping. This matches core RBAC for function-level access.

Groups do not support hierarchy, constraints, or expiry. If the design needs separation of duties or time-bounded assignments, build those checks in application code or use a dedicated authorization service. Do not assume that Django groups provide the full RBAC standard.

## Security Considerations

Never rely on template hiding as authorization. A button that is hidden from a user does not prevent the request. Enforce on the server.

Use `raise_exception=True` where appropriate so that an authorization failure returns a clear error rather than a redirect that may be mistaken for success.

Filter querysets by tenant and owner. Object lookup by identifier alone is the classic broken access control pattern.

Keep permission names stable. They appear in database rows and audit records. Change labels, not codenames, when wording improves.

Test every view. A decorator applied to one handler does not protect other handlers in the same module. Add a test that attempts direct access without the expected permission and asserts denial.

## Common Errors

A missing `login_required` on a view that uses `request.user` may raise an attribute error for anonymous users. Include the authentication check.

A `permission_required` decorator placed below another decorator may not run as expected. Keep decorator order explicit and test it.

A queryset that filters by owner but not tenant still permits cross-tenant access where owners can overlap. Include both.

A custom check that forgets `is_authenticated` may allow anonymous users if the callable returns true for an anonymous object.

## Limitations

Django's built-in permissions are model-level. Instance-level and contextual rules require custom code, a hybrid model, or an external policy engine. The decorators do not evaluate environment attributes such as time or device posture. Add those checks in middleware or in a policy evaluator when needed.

## Summary

> [!important]+ Key points to remember
> >
> Use `login_required` and `permission_required` for function-level checks, and object queries or framework object permissions for instance-level checks. Approximate roles with groups. Filter by owner and tenant. Test every endpoint directly, because a decorator protects only the view it decorates.

## Related Notes

- [[01-RBAC-Fundamentals]] — the RBAC model behind groups and permissions.
- [[29-Express-Authorization-Middleware]] — the equivalent in another framework.
- [[31-Authorization-Unit-Tests]] — testing authorization paths.
- [[32-Multi-Tenant-Access-Checks]] — tenant scoping in depth.

## Comprehensive View Test Matrix

A robust Django view test suite considers four dimensions: authentication, permission, ownership, and tenant. For a view that reads an invoice, the matrix includes an anonymous request, an authenticated user without the view permission, an authenticated user with the permission but not the owner, an owner in another tenant, and a fully authorised request. Assert the exact status or response for each.

Use Django's test client and create synthetic users and groups in a test database. Avoid using the development database so that test data cannot leak into a demo. Django creates a separate database for tests by default. Confirm that fact before running destructive tests.

Test class-based views and function-based views separately. A mixin applied to one view does not protect another. A URL configuration change can move a handler out of a protected path. An endpoint inventory test that enumerates URL patterns and asserts that protected ones require authentication is a useful safeguard in a large project.

## Object-Level Authorization in Depth

Django's model permissions are global. They answer whether a user may change any object of a type. They do not answer whether the user may change this object. Object-level checks must be written explicitly or provided by a backend that supports them.

Filtering in the queryset is the safest approach. A query that includes owner and tenant returns only objects the user may see. A missing object and a forbidden object both produce a not-found response, which avoids leaking existence. Fetching an object and then comparing its owner is weaker because it reads data before deciding and may produce a different error that reveals existence.

For write operations, use the same filtered lookup. A user who can view an invoice by ownership must also be limited to updating invoices they own. A separate permission for approve should be checked in addition, so that ownership alone does not grant approval authority.

## Token and Session Considerations

Django's session cookie identifies a server-side session. Protect it with secure and HTTP-only flags in production. When using Django REST Framework with tokens, validate the token fully before deriving permissions. A decoded token is not a validated token. Confirm signature, issuer, audience, and expiry where the token format provides them.

Permissions cached on a user object may become stale after a group change. If the application caches the user between requests, invalidate the cache when group membership changes. A user removed from a privileged group should lose access immediately, not after a cache expires.

## Production Checklist

Before deployment, confirm the following. Every sensitive view has an authentication check. Every sensitive view has the appropriate permission check. Every object lookup filters by owner and tenant. Permission codenames are stable and documented. Custom checks include authenticated and active status. Integration tests cover denial paths. No template hiding is used as the only control. Session cookies are configured securely. Token validation is complete where tokens are used. These checks are short and catch the failures seen most often in Django applications.


## Comprehensive View Test Matrix

A robust Django view test suite considers four dimensions: authentication, permission, ownership, and tenant. For a view that reads an invoice, the matrix includes an anonymous request, an authenticated user without the view permission, an authenticated user with the permission but not the owner, an owner in another tenant, and a fully authorised request. Assert the exact status or response for each.

Use Django's test client and create synthetic users and groups in a test database. Avoid using the development database so that test data cannot leak into a demo. Django creates a separate database for tests by default. Confirm that fact before running destructive tests.

Test class-based views and function-based views separately. A mixin applied to one view does not protect another. A URL configuration change can move a handler out of a protected path. An endpoint inventory test that enumerates URL patterns and asserts that protected ones require authentication is a useful safeguard in a large project.

## Object-Level Authorization in Depth

Django's model permissions are global. They answer whether a user may change any object of a type. They do not answer whether the user may change this object. Object-level checks must be written explicitly or provided by a backend that supports them.

Filtering in the queryset is the safest approach. A query that includes owner and tenant returns only objects the user may see. A missing object and a forbidden object both produce a not-found response, which avoids leaking existence. Fetching an object and then comparing its owner is weaker because it reads data before deciding and may produce a different error that reveals existence.

For write operations, use the same filtered lookup. A user who can view an invoice by ownership must also be limited to updating invoices they own. A separate permission for approve should be checked in addition, so that ownership alone does not grant approval authority.

## Token and Session Considerations

Django's session cookie identifies a server-side session. Protect it with secure and HTTP-only flags in production. When using Django REST Framework with tokens, validate the token fully before deriving permissions. A decoded token is not a validated token. Confirm signature, issuer, audience, and expiry where the token format provides them.

Permissions cached on a user object may become stale after a group change. If the application caches the user between requests, invalidate the cache when group membership changes. A user removed from a privileged group should lose access immediately, not after a cache expires.

## Production Checklist

Before deployment, confirm the following. Every sensitive view has an authentication check. Every sensitive view has the appropriate permission check. Every object lookup filters by owner and tenant. Permission codenames are stable and documented. Custom checks include authenticated and active status. Integration tests cover denial paths. No template hiding is used as the only control. Session cookies are configured securely. Token validation is complete where tokens are used. These checks are short and catch the failures seen most often in Django applications.


## Comprehensive View Test Matrix

A robust Django view test suite considers four dimensions: authentication, permission, ownership, and tenant. For a view that reads an invoice, the matrix includes an anonymous request, an authenticated user without the view permission, an authenticated user with the permission but not the owner, an owner in another tenant, and a fully authorised request. Assert the exact status or response for each.

Use Django's test client and create synthetic users and groups in a test database. Avoid using the development database so that test data cannot leak into a demo. Django creates a separate database for tests by default. Confirm that fact before running destructive tests.

Test class-based views and function-based views separately. A mixin applied to one view does not protect another. A URL configuration change can move a handler out of a protected path. An endpoint inventory test that enumerates URL patterns and asserts that protected ones require authentication is a useful safeguard in a large project.

## Object-Level Authorization in Depth

Django's model permissions are global. They answer whether a user may change any object of a type. They do not answer whether the user may change this object. Object-level checks must be written explicitly or provided by a backend that supports them.

Filtering in the queryset is the safest approach. A query that includes owner and tenant returns only objects the user may see. A missing object and a forbidden object both produce a not-found response, which avoids leaking existence. Fetching an object and then comparing its owner is weaker because it reads data before deciding and may produce a different error that reveals existence.

For write operations, use the same filtered lookup. A user who can view an invoice by ownership must also be limited to updating invoices they own. A separate permission for approve should be checked in addition, so that ownership alone does not grant approval authority.

## Token and Session Considerations

Django's session cookie identifies a server-side session. Protect it with secure and HTTP-only flags in production. When using Django REST Framework with tokens, validate the token fully before deriving permissions. A decoded token is not a validated token. Confirm signature, issuer, audience, and expiry where the token format provides them.

Permissions cached on a user object may become stale after a group change. If the application caches the user between requests, invalidate the cache when group membership changes. A user removed from a privileged group should lose access immediately, not after a cache expires.

## Production Checklist

Before deployment, confirm the following. Every sensitive view has an authentication check. Every sensitive view has the appropriate permission check. Every object lookup filters by owner and tenant. Permission codenames are stable and documented. Custom checks include authenticated and active status. Integration tests cover denial paths. No template hiding is used as the only control. Session cookies are configured securely. Token validation is complete where tokens are used. These checks are short and catch the failures seen most often in Django applications.


## Troubleshooting Authorization Issues

If a user is denied unexpectedly, check four things in order. First, confirm the user is authenticated and active. Second, confirm the user holds the required permission directly or through a group. Third, confirm the object lookup includes the owner and tenant filters; a missing filter often causes the opposite problem, but an over-restrictive filter causes false denials. Fourth, check whether a cached permission set is stale.

If a user is allowed unexpectedly, check whether a view lacks a decorator, whether a custom check returns true for anonymous users, and whether a direct database write created a group membership that bypassed the approval workflow. Use the endpoint inventory to find unprotected views.

Add a regression test for every authorization bug found. The test should fail before the fix and pass after it. Name it after the failure mode so that future developers understand why it exists.


## Final Checklist

Confirm that every sensitive view authenticates and checks a permission. Confirm that object queries filter by owner and tenant. Confirm that custom checks include authenticated and active status. Confirm that groups are used as roles with documented owners. Confirm that REST framework permission classes cover object-level checks. Confirm that tests assert denial paths with exact status codes. Confirm that session cookies are configured securely. Confirm that token validation is complete where tokens are used.


## Additional Example: REST Framework Object Permissions

A class-based view lists invoices for the current tenant. Overriding `get_queryset` filters by tenant and owner before any object is retrieved. A permission class checks that the user is authenticated and holds the view permission. Object-level checks are unnecessary when the queryset already restricts results, but a retrieve view that looks up by identifier still needs a filtered query.

A write view uses a separate change permission. Ownership is enforced by the same filtered query. An approve action should not be implemented as a change to the invoice, because change would also allow editing amounts. Define a custom permission for approve and a dedicated endpoint. This matches the business rule that approval is separate from editing.

## Practical Guidance for Teams

Create a small set of shared decorators and permission classes rather than writing checks in each view. Name them after the business action. Document which checks each one performs. Review them once and apply them consistently. A shared helper that is correct and widely used is safer than many individual checks that vary slightly.

Keep the endpoint inventory current. When a new view is added, confirm which shared helper it uses. A review that finds a view without a shared check should treat it as a defect. The inventory makes this review fast.


## One Last Practical Point

A decorator protects one view. Keep an inventory of endpoints and the checks each one requires. Review the inventory when a new view is added. A single unprotected view is enough to expose the data that every other view protects.


## Closing Note

Django provides the building blocks for function-level authorization, but object-level and tenant checks remain the application's responsibility. Filter queries by owner and tenant, test denial paths, and keep an inventory of protected endpoints. A decorator is only as strong as the set of views that use it.


## Additional Practice Note

Write a test that enumerates every URL pattern in the project and asserts that each sensitive path requires authentication. Run it after adding a new view. A view that forgets its decorator is then caught automatically rather than during a review or an incident.


## Closing Reminder

Django's decorators protect views, not objects. Always filter by owner and tenant in the query, keep an endpoint inventory, and test denial paths with exact status codes. A group can approximate a role, but it does not provide hierarchy, constraints, or expiry. Add those in application logic when the design needs them.

## References

- [Django permissions and authorization documentation](https://docs.djangoproject.com/en/stable/topics/auth/default/) — Django Software Foundation. Accessed 2026-11-27.
- [Django contrib.auth reference](https://docs.djangoproject.com/en/stable/ref/contrib/auth/) — Django Software Foundation. Accessed 2026-11-27.
- [Django REST Framework permissions guide](https://www.django-rest-framework.org/api-guide/permissions/) — Django REST Framework. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
