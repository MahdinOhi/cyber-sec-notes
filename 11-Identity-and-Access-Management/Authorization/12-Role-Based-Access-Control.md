---
title: Role-Based Access Control
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - access-control-model
  - rbac
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Role-Based Access Control

> [!info]+ Key idea
>
> Role-based access control assigns permissions to roles and roles to users. It replaces many individual grants with a small set of job functions. RBAC is the most common authorization model in business applications.

## Introduction

Direct user-by-user grants become unmanageable as an organization grows. Role-based access control, shortened to RBAC, adds an indirection. Permissions attach to roles. Users are assigned to roles. Changing a role updates every user who holds it.

RBAC was formalized in research during the 1990s and standardized as ANSI INCITS 359. It maps naturally to job titles such as `nurse`, `accountant`, or `support-agent`.

> [!note+] RBAC vocabulary
>
> A role is a named set of permissions. A user-role assignment connects a subject to a role. A permission-role assignment connects a role to an action on an object. A session activates a subset of a user's roles.

## Core RBAC components

The standard model defines these elements.

- Users. The subjects that request access.
- Roles. Named collections of permissions.
- Permissions. Authorizations for actions on objects.
- Objects. The resources being protected.
- Operations. The actions that can be performed.
- User-role assignment. The link that gives a user a role.
- Permission-role assignment. The link that gives a role a permission.
- Sessions. Activated contexts in which a user holds roles.

A user may hold many roles. A role may contain many permissions. The relationship is many-to-many.

The diagram shows the structure.

```mermaid
flowchart TD
  U["User alice"] --> RA["User-role assignment"]
  RA --> R1["Role: reader"]
  RA --> R2["Role: approver"]
  R1 --> P1["Permission: document.read"]
  R2 --> P2["Permission: invoice.approve"]
  P1 --> O1["Object class: document"]
  P2 --> O2["Object class: invoice"]
  S["Session"] --> R1
  S --> R2
```

Explanation: the user reaches permissions through roles. The session activates roles for a login period. This indirection is what makes RBAC manageable.

## Variants of RBAC

### Core RBAC

Core RBAC covers users, roles, permissions, and sessions. It supports many-to-many assignments. It is the baseline.

### Hierarchical RBAC

Hierarchical RBAC adds role inheritance. A senior role inherits permissions from a junior role. For example, `manager` may inherit all `employee` permissions and add `approve`. Inheritance reduces duplication.

Inheritance can be limited. A restricted hierarchy may prevent a role from inheriting administrative permissions. Define inheritance carefully because it silently expands access.

### Constrained RBAC

Constrained RBAC adds separation of duties. Two forms appear in the standard.

- Static separation of duties forbids assigning a user two conflicting roles, such as `create-payment` and `approve-payment`.
- Dynamic separation of duties forbids activating both conflicting roles in the same session. A user may hold both but must choose one per session.

> [!warning+] Check role combinations
>
> A user with two harmless roles may gain a dangerous combined capability. Review role pairs during design and during access reviews.

## Role design

Good role design is the hardest part of RBAC.

1. Base roles on job functions, not on individuals. A role named after one person becomes a custom permission set.
2. Keep roles small and meaningful. A role with 80 permissions is really several roles.
3. Name roles consistently, such as `resource-action` or `function-level`.
4. Avoid role explosion. If every user needs a unique role, RBAC is not helping. Consider attributes instead.
5. Give each role an owner and a review schedule.
6. Document what each role is for.

### Role explosion

Role explosion happens when an organization creates hundreds of narrowly scoped roles. Teams do this to encode attributes such as tenant into role names, producing roles like `reader-north` and `reader-south`.

Role explosion is a signal that attributes would work better. Use RBAC for the broad function and ABAC for the context. See [[13-Attribute-Based-Access-Control]] and [[16-Access-Control-Model-Comparison]].

## Decision flow

The diagram shows how a request maps to a role-based decision. It still needs object-level checks.

```mermaid
flowchart TD
  A["Request arrives"] --> B["Identify subject from session"]
  B --> C["Load roles assigned to subject"]
  C --> D["Load permissions attached to those roles"]
  D --> E{"Required permission present"}
  E -- No --> F["Return 403"]
  E -- Yes --> G["Run object-level check"]
  G --> H{"Object belongs to subject scope"}
  H -- No --> F
  H -- Yes --> I["Allow request"]
```

Explanation: role permission checks enforce function-level authorization. The object-level check enforces record-level rules. RBAC alone does not provide object-level authorization. A user with `document.read` should still not read another tenant's document.

## Advantages and limitations

Advantages:

- Easy to understand and administer.
- Maps to job functions.
- Reduces the number of grants.
- Supports least privilege through small roles.
- Supports separation of duties with constraints.
- Widely supported by frameworks and products.

Limitations:

- Poor at fine-grained, context-dependent rules.
- Role explosion in complex organizations.
- Stale assignments without reviews.
- Inherited roles can grant unexpected access.
- No natural notion of time or location.

## Engineering example: Django groups

Django does not implement the full RBAC standard, but groups act as roles.

Purpose: define roles with custom permissions and assign them to a synthetic user.

Prerequisites: Django with the auth app and a migrated synthetic `Invoice` model.

Dependencies: Django. Install with `pip install "Django>=5.0,<6.0"`.

```python
# Synthetic RBAC setup, no real credentials
from django.contrib.auth.models import Group, Permission, User
from django.contrib.contenttypes.models import ContentType

ct = ContentType.objects.get_for_model(Invoice)

reader_perm = Permission.objects.get(
    content_type=ct, codename="view_invoice"
)
approver_perm = Permission.objects.get(
    content_type=ct, codename="approve_invoice"
)

readers, _ = Group.objects.get_or_create(name="invoice-readers")
readers.permissions.add(reader_perm)

approvers, _ = Group.objects.get_or_create(name="invoice-approvers")
approvers.permissions.add(reader_perm, approver_perm)

alice = User.objects.get(username="alice-lab")
alice.groups.add(readers)
```

Explanation: two roles are created. `invoice-approvers` includes the read permission through explicit assignment. In a hierarchical model, it could inherit from readers instead. The synthetic user `alice-lab` receives only the reader role.

Expected output: the group and permission rows exist in the lab database. `alice.has_perm("billing.approve_invoice")` returns `False`.

Common errors: granting the wrong content type permission; giving a user both creator and approver roles, which breaks separation of duties.

Security considerations: store groups and permissions in the database, not in code constants. Review group membership regularly.

Limitations: Django lacks dynamic separation of duties out of the box. Enforce it in business logic.

Testing: assert permissions for a reader, an approver, and a user with no role.

### Checking a permission in a view

```python
# Synthetic permission check with object scope
from django.core.exceptions import PermissionDenied


def approve(request, invoice_id):
    invoice = Invoice.objects.filter(
        pk=invoice_id, tenant_id=request.user.tenant_id
    ).first()
    if invoice is None:
        raise PermissionDenied("invoice not visible")
    if not request.user.has_perm("billing.approve_invoice"):
        raise PermissionDenied("missing role permission")
    if invoice.created_by_id == request.user.pk:
        raise PermissionDenied("creator cannot approve")
    invoice.approved = True
    invoice.save(update_fields=["approved"])
```

Explanation: the check combines role permission, tenant scope, and separation of duties. Purpose: show RBAC plus local constraints. Expected output: an approved invoice for an allowed approver; 403 otherwise.

## Engineering example: Express role middleware

```javascript
// Synthetic Express role check, no real secrets
function requireRole(role) {
  return function (req, res, next) {
    if (!req.ctx || !req.ctx.roles.includes(role)) {
      return res.status(403).json({ error: "denied" });
    }
    return next();
  };
}

app.post(
  "/api/invoices/:id/approve",
  requireRole("approver"),
  approveHandler
);
```

Explanation: middleware denies requests without the required role. `req.ctx.roles` must come from trusted storage. Purpose: function-level authorization.

Expected output: 403 when the role is missing; handler execution otherwise.

Security considerations: do not add object-level checks here. Keep them in the handler where the object is loaded.

Limitations: role names in code must match role names in the store. A typo can deny all users or allow the wrong set. Use constants.

Testing: assert 403 for a reader and handler execution for an approver.

## Auditing RBAC

Review activities should include:

- Users with more than one privileged role.
- Roles with no members and roles with excessive members.
- Permissions assigned directly to users outside roles.
- Roles that have not been used in 90 days.
- Inherited permissions that exceed the parent role's intent.

Log role assignments and removals with an actor and timestamp. See [[31-Authorization-Audit-Logging]].

## Summary

RBAC assigns permissions to roles and roles to users. Core RBAC supports many-to-many assignments. Hierarchical RBAC adds inheritance. Constrained RBAC adds separation of duties. Design roles around job functions, keep them small, and watch for role explosion. Combine role checks with object-level and tenant checks, because RBAC alone does not protect individual records. Audit role combinations and review assignments on a schedule.

## Standards Background

ANSI INCITS 359 defines core RBAC, hierarchical RBAC, and constrained RBAC. It also defines the concept of a role as a job function and separates the user-role assignment from the permission-role assignment. NIST published guidance that maps RBAC to federal systems and describes its benefits and limits.

The standard is deliberately abstract. It does not prescribe database tables or API shapes. Applications implement the model in whatever form fits their stack. Django groups, DRF permission classes, and cloud provider roles are all approximations.

## Role Engineering

Role engineering is the process of discovering and defining roles. Two approaches exist. Top-down engineering derives roles from job descriptions and business processes. Bottom-up engineering derives roles from observed permission usage. Most organizations use both.

A practical role engineering sequence:

1. Inventory existing permissions.
2. Group permissions by business function.
3. Map job titles to the groups.
4. Check for conflicting permission pairs.
5. Pilot the roles with a small group.
6. Migrate users and remove direct grants.

> [!important+] Remove direct grants after migration
>
> If users keep old direct grants alongside new roles, the roles do not actually constrain access.

## Role Hierarchy Risks

Inheritance saves duplicate assignments but silently expands access. A role high in a hierarchy inherits everything below it. Review the effective permission set of each role, not only the permissions assigned directly.

Restricted hierarchies limit which roles may be inherited. Use them when administrative permissions must not flow into operational roles.

## Common Mistakes and Misconceptions

Mistake one: naming roles after people instead of functions.

Mistake two: creating a role for every tenant or every record. Use attributes instead.

Mistake three: skipping separation of duties checks on role pairs.

Mistake four: leaving direct user grants in place after a role migration.

Mistake five: treating a role as permanent. Business functions change.

## Review Questions

1. What are the three variants of RBAC in INCITS 359?
2. Why does inheritance expand access?
3. What is role explosion?
4. How do static and dynamic separation of duties differ?
5. Why must direct grants be removed after migration?

## Additional Practical Example: Effective Permissions

```python
# Synthetic inherited role calculation, no real credentials
HIERARCHY = {"manager": frozenset({"employee"}),
             "employee": frozenset({"viewer"})}


def effective_roles(role):
    seen = set()
    stack = [role]
    while stack:
        current = stack.pop()
        if current in seen:
            continue
        seen.add(current)
        stack.extend(HIERARCHY.get(current, ()))
    return frozenset(seen)
```

Explanation: the function walks the hierarchy and returns all inherited roles. Purpose: review effective access.

Expected output: a frozenset of role names.

Testing: assert that a manager includes employee and viewer.

## References

- [ANSI INCITS 359-2012: Role-Based Access Control](https://webstore.ansi.org/standards/incits/incits3592012) — ANSI. Accessed 2026-11-27.
- [NIST RBAC resources](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [Django permissions and authorization](https://docs.djangoproject.com/en/5.2/topics/auth/default/#permissions-and-authorization) — Django Software Foundation. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [CWE-269: Improper Privilege Management](https://cwe.mitre.org/data/definitions/269.html) — MITRE. Accessed 2026-11-27.
