---
title: Privilege and Entitlement
module: Identity and Access Management
category: Authorization
difficulty: Beginner
tags:
  - authorization
  - privilege
  - entitlement
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Privilege and Entitlement

> [!info]+ Key idea
>
> A privilege is an elevated capability to change state or bypass a normal restriction. An entitlement is a specific grant of access assigned to a subject in a specific system. Privilege describes the power; entitlement records who holds it.

## Introduction

Engineers use the words permission, privilege, and entitlement loosely. In governance work the differences matter. A careless grant can accumulate for years. A privilege that nobody reviews becomes a standing back door. This note defines the terms precisely, shows how grants move through their lifecycle, and explains why least privilege is a design rule rather than a slogan.

The four-part model from [[02-Subject-Object-Action-and-Permission]] still applies. This note focuses on the permission side and on how permissions are assigned to subjects over time.

## Definitions

Permission is the general term for an authorization rule. It may be positive, allowing an action, or negative, denying an action.

Privilege is a permission that grants elevated power. A privilege usually changes system state, exposes sensitive data, or bypasses a restriction that ordinary users face. Examples include creating a user, changing another user's role, exporting all records, and running a privileged command. Not every permission is a privilege. Reading your own profile is a permission but not a privilege.

Entitlement is an assigned permission. It connects a subject, a resource, and an action in a concrete system. Saying "Alice has the entitlement to approve invoices in the north tenant" is precise. Saying "Alice is an approver" is less precise because it does not say where.

Role is a named collection of permissions. A subject is assigned to a role, and the role carries the permissions. Roles reduce the number of individual grants. See [[12-Role-Based-Access-Control]].

Scope is the boundary within which a permission applies. Scope may be an entire system, a tenant, a folder, or a single record. A role with tenant scope is very different from the same role with global scope.

> [!note]+ Simple mapping
>
> Permission is the rule. Entitlement is the rule assigned to someone. Privilege is a rule with elevated power. Scope says where it counts.

## Historical background

Early mainframes had two levels: ordinary user and administrator. The administrator could do everything. As systems grew, that coarse split became dangerous. One administrator account held enough power to destroy the whole system.

Two ideas emerged. The first was least privilege, the rule that a subject should hold only the permissions needed for its current task. The second was separation of duties, the rule that sensitive operations require more than one person. Both ideas appear in NIST SP 800-53 and in common frameworks.

Role-based access control was formalized in the 1990s and later standardized as ANSI INCITS 359. It gave organizations a way to manage permissions at group level. Attribute-based access control followed, with NIST SP 800-162 describing the model and XACML providing a policy language. Each step made entitlements more expressive and harder to audit by hand.

## Types of privilege

Privileges can be grouped by what they affect.

- Data privileges read or change business data. Examples: view salary, edit invoice, delete customer.
- Administrative privileges change the authorization system itself. Examples: create user, grant role, change policy.
- Operational privileges change runtime state. Examples: restart service, deploy code, flush cache.
- Security privileges bypass controls. Examples: impersonate a user, disable logging, export audit trails.

Administrative and security privileges deserve the strongest controls. They let a holder change who holds other privileges.

Privileges can also be grouped by lifetime.

- Standing privileges are always active. They are convenient and risky.
- Just-in-time privileges are granted for a short window after approval. See `Privileged-Access-Management/` notes in this vault.
- Emergency privileges are held in a break-glass account for incidents. They need special monitoring.

## The entitlement lifecycle

An entitlement is born, changed, reviewed, and revoked. The lifecycle must be explicit. Ad hoc grants are the main cause of privilege creep.

```mermaid
flowchart TD
  A["Request submitted with business reason"] --> B["Approver reviews request"]
  B --> C{"Approved"}
  C -- No --> D["Request rejected and logged"]
  C -- Yes --> E["Grant entitlement with scope and expiry"]
  E --> F["Subject uses entitlement"]
  F --> G["Periodic access review"]
  G --> H{"Still required"}
  H -- Yes --> I["Renew with new expiry"]
  H -- No --> J["Revoke entitlement"]
  I --> F
  J --> K["Remove from policy and caches"]
```

The diagram shows a closed loop. Revocation must reach enforcement points, including caches. A grant that is revoked in a database but remains in a token or a cached policy decision is still effective. This is a common audit failure.

Lifecycle stages in detail:

1. Request. The requester states a business reason. The system records who asked and when.
2. Approval. An approver with authority checks the reason. Separation of duties requires that the approver cannot approve their own request.
3. Grant. The system records the subject, the role or permission, the scope, and an expiry. Automate this step to avoid copy errors.
4. Use. Every use should be logged for sensitive privileges.
5. Review. A manager or data owner recertifies the entitlement on a schedule.
6. Renewal or revocation. Renewal extends the expiry. Revocation removes the grant and invalidates caches.
7. Deprovisioning. When a subject leaves, all entitlements are removed. See `IAM-Fundamentals/` lifecycle notes in this vault.

## Least privilege and separation of duties

Least privilege means giving a subject the minimum permissions needed to do its job, for the shortest practical time. It reduces blast radius. If an account is compromised, the attacker inherits only the permissions that account held.

Applying least privilege usually reveals that broad roles are too broad. A role named `admin` often contains dozens of permissions that most holders never use. Splitting it into smaller functional roles takes work but reduces risk.

Separation of duties prevents one person from completing a sensitive end-to-end process alone. A payment system may require one person to create a payment and another to approve it. The technical control must enforce this, not just the policy document. If the same account can create and approve, the control fails.

> [!warning]+ Conflict of interest in role design
>
> Check role combinations, not only individual roles. Two harmless roles together may create a dangerous capability. This is a classic audit finding and a common requirement in regulations.

## Privilege creep and entitlement drift

Privilege creep happens when subjects keep entitlements they no longer need. It grows slowly. A user moves teams, keeps old roles, and gains new ones. After several moves, the user holds a wide set of permissions.

Entitlement drift happens when the recorded state differs from the effective state. Causes include manual database edits, stale tokens, cached decisions, and orphaned accounts.

Detection methods:

- Compare entitlements with current job roles. Flag outliers.
- Find subjects with privileged roles who have not used them in 90 days.
- Find entitlements with no owner or no expiry.
- Reconcile the authorization store with the identity provider and the HR system.
- Log privilege use and alert on unusual patterns.

A simple report query can surface stale grants. The example below is synthetic and runs against a lab table.

```sql
-- Synthetic entitlement inventory query
SELECT s.display_name,
       e.permission_name,
       e.scope,
       e.granted_on,
       e.expires_on
FROM entitlement e
JOIN subject s ON s.id = e.subject_id
WHERE e.revoked_on IS NULL
  AND e.expires_on < CURRENT_DATE
ORDER BY e.expires_on;
```

Purpose: list entitlements that have passed their expiry but were not revoked.

Prerequisites: a lab database with `subject` and `entitlement` tables. Dependencies: none beyond the database client. Installation: create the synthetic tables in an isolated lab schema.

Explanation: the `revoked_on IS NULL` filter selects active grants. The `expires_on < CURRENT_DATE` filter finds expired grants. The result should be empty in a healthy system.

Expected output format: columns for display name, permission, scope, grant date, and expiry date. Common errors: storing dates as text, which breaks comparison, and forgetting soft-deleted subjects. Security considerations: the query reads sensitive governance data, so restrict it to auditors. Limitations: the query does not detect entitlements that are still within expiry but no longer needed. Testing: insert a synthetic expired grant and confirm the query returns it.

## Representing entitlements

A machine-readable record helps automation. A minimal entitlement record includes the subject identifier, permission, scope, grantor, grant time, expiry, and status.

```json
{
  "subject_id": "usr-10021",
  "permission": "invoice.approve",
  "scope": "tenant:north",
  "grantor_id": "usr-10007",
  "granted_on": "2026-10-01",
  "expires_on": "2026-12-31",
  "status": "active"
}
```

Explanation: the `scope` field uses a simple `type:value` pattern. Real systems often use a structured object. The synthetic identifiers contain no personal data. Purpose: show the fields an access review needs. Expected output: a record that a policy engine or review tool can consume. Security considerations: do not place secrets or personal data in entitlement records. Limitations: this flat form does not capture role hierarchy or conditions.

## Engineering guidance

Centralize entitlement checks. A single helper reads current entitlements and produces a decision. Call it from middleware and from service code.

### Django example

Django stores model permissions and lets you assign them to users or groups. Custom permissions support business actions such as `approve_invoice`.

```python
# Synthetic Django model and check, no real credentials
from django.db import models


class Invoice(models.Model):
    tenant_id = models.CharField(max_length=64)
    amount = models.DecimalField(max_digits=12, decimal_places=2)
    approved = models.BooleanField(default=False)

    class Meta:
        permissions = [
            ("approve_invoice", "Can approve invoice"),
        ]


def can_approve(user, invoice):
    """Require both the permission and matching tenant scope."""
    if user.has_perm("billing.approve_invoice") is False:
        return False
    return user.tenant_id == invoice.tenant_id
```

Explanation: `has_perm` checks the assigned permission. The tenant comparison enforces scope. Purpose: show that a permission alone is not enough; scope must also match. Prerequisites: Django auth app and a migrated synthetic `Invoice` model. Expected output: `True` for a user in the same tenant with the permission; `False` otherwise. Common errors: granting the permission globally without scope, or trusting a tenant value sent by the client. Limitations: this check does not enforce separation of duties; add a rule that the approver is not the creator. Testing: write unit tests for same-tenant, cross-tenant, and missing-permission cases.

### Express example

An Express middleware can check entitlements before a handler runs. The check must read from a trusted store, not from request headers.

```javascript
// Synthetic Express middleware, no real secrets
function requirePermission(permission) {
  return async function (req, res, next) {
    const subjectId = req.session && req.session.subjectId;
    if (!subjectId) {
      return res.status(401).json({ error: "authentication required" });
    }
    const granted = await entitlementStore.has(subjectId, permission, req.tenant.id);
    if (!granted) {
      return res.status(403).json({ error: "permission denied" });
    }
    return next();
  };
}

app.delete("/api/invoices/:id", requirePermission("invoice.delete"), deleteInvoice);
```

Explanation: the factory returns middleware for a named permission. `req.tenant.id` must be set by earlier trusted middleware, never by the client. Purpose: enforce function-level authorization before the handler. Prerequisites: Express installed and an entitlement store with a `has` method. Installation: `npm install express`. Expected output: 401 for anonymous requests, 403 for denied subjects, handler execution for allowed subjects. Security considerations: log denials with subject, permission, scope, and request identifier. Limitations: object-level checks still belong in the handler or data layer. Testing: use a test HTTP client to assert each status code with synthetic subjects.

## Threats and detection

Attackers target entitlements in several ways.

1. Privilege escalation. The attacker gains a privilege beyond their role. Defense: strict role design and function-level checks.
2. Entitlement injection. The attacker sends a field such as `role=admin` in a request body. Defense: server-derived attributes and serializers with read-only fields. See [[21-Mass-Assignment]].
3. Stale grant. The attacker uses a role that should have been revoked. Defense: short-lived tokens, cache invalidation, and reviews.
4. Orphaned entitlement. A deleted user still has a grant. Defense: reconcile and deprovision.

Detection signals include a subject accessing resources outside its normal pattern, a spike in denied requests, and privileged actions at unusual hours. Audit logs should record the decision input, not just the outcome. See [[31-Authorization-Audit-Logging]].

## Summary

Privilege is elevated power. Entitlement is the recorded grant that gives a subject that power in a scope. Manage entitlements through a full lifecycle: request, approval, grant with expiry, monitored use, review, and revocation that reaches every cache and token. Apply least privilege, enforce separation of duties, and check role combinations. Detect drift with regular reports. Centralize checks in code and test them with synthetic subjects.

## Governance Context

Entitlements are the unit of access governance. An access review does not ask whether a person is trustworthy. It asks whether a recorded entitlement is still needed. That shift makes reviews repeatable.

A governance program usually maintains three records. The identity record says who the subject is. The entitlement record says what the subject holds. The decision log says how the entitlement was used. Reconciliation compares these records across systems.

Common governance failures include entitlements with no owner, entitlements with no expiry, entitlements granted by an unrecorded approver, and entitlements that remain after a role change. Each failure can be detected with a report if the data is recorded consistently.

> [!important]+ Every grant needs an owner
>
> An entitlement without an owner will never be reviewed. Require an owner and an expiry at grant time.

## Privileged versus Non-Privileged Access

Not all entitlements deserve the same treatment. Classify them.

- Read-only access to non-sensitive data needs basic review.
- Write access to business data needs regular review.
- Administrative access needs frequent review and usage logging.
- Security-control access, such as disabling logs, needs the strongest controls.

The classification drives expiry length, approval requirements, and monitoring. A single policy for all entitlements is either too weak for privileged access or too heavy for routine access.

## Entitlement Reconciliation

Reconciliation compares the authorization store with authoritative sources. A typical cycle:

1. Export entitlements from the application.
2. Export user status from the identity provider or directory.
3. Compare identifiers using a canonical mapping.
4. Flag entitlements belonging to disabled or deleted subjects.
5. Flag entitlements whose approver no longer holds an approver role.
6. Create remediation tickets for each flag.

```python
# Synthetic reconciliation check, no real credentials
def find_orphans(entitlements, active_subject_ids):
    return [
        e for e in entitlements
        if e["subject_id"] not in active_subject_ids
        and e["status"] == "active"
    ]
```

Explanation: the function returns active entitlements whose subject is no longer active. Purpose: detect orphaned grants.

Expected output format: a list of dictionaries. Common errors: comparing identifiers from different systems without a mapping.

Security considerations: keep exports in a restricted location. Do not email them.

Limitations: the check does not find entitlements that are still valid but no longer needed. Pair it with manager reviews.

## Common Mistakes and Misconceptions

Mistake one: granting a broad role "just in case". This creates standing privilege that nobody uses and nobody removes.

Mistake two: treating a group as permanent. Group purpose changes. Review the group's permission set as well as its members.

Mistake three: assuming expiry removes the risk. Expiry must reach enforcement points. Tokens and caches may keep the old decision.

Mistake four: allowing an approver to approve their own request. This defeats separation of duties.

Mistake five: recording only successful grants. Denied requests matter for detection of repeated attempts.

## Review Questions

1. What is the difference between a permission and an entitlement?
2. Name three types of privileged access and the controls each deserves.
3. Why must revocation reach caches and tokens?
4. What does reconciliation compare?
5. Why does an entitlement need an owner?
6. How would you detect privilege creep after several team moves?
7. Why is an expired-but-active grant a finding?

## References

- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [NIST SP 800-162: Guide to Attribute Based Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) — NIST. Accessed 2026-11-27.
- [ANSI INCITS 359-2012: Role-Based Access Control](https://webstore.ansi.org/standards/incits/incits3592012) — ANSI. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Django permissions documentation](https://docs.djangoproject.com/en/5.2/topics/auth/default/#permissions-and-authorization) — Django Software Foundation. Accessed 2026-11-27.
- [Express middleware guide](https://expressjs.com/en/guide/using-middleware.html) — OpenJS Foundation. Accessed 2026-11-27.
- [CWE-269: Improper Privilege Management](https://cwe.mitre.org/data/definitions/269.html) — MITRE. Accessed 2026-11-27.
