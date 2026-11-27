---
title: Multi-Tenant Access Checks
module: Identity and Access Management
category: Implementation
difficulty: Advanced
tags:
  - identity-and-access-management
  - multi-tenancy
  - authorization
  - isolation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/A01_2021-Broken_Access_Control/
  - https://csrc.nist.gov/pubs/sp/800/53/r5/final
---

# Multi-Tenant Access Checks

> [!info]+ Key idea
>
> In a multi-tenant system, authorization must include the tenant at every layer. A role assignment is scoped to a tenant, a session is scoped to a tenant, and every object lookup filters by tenant. A user who is an administrator in one tenant must have no power in another.

> [!warning+] Isolation boundary
> >
> Tenant isolation is a security boundary. A single query that omits the tenant predicate can expose another customer's data. Treat tenant checks as mandatory, not as defence in depth.

## Introduction

Multi-tenancy means that one application instance serves several customers. Each customer is a tenant, and data from one tenant must not be visible to another. Authorization in this environment has an extra dimension. A permission is meaningful only together with a tenant scope.

The common failure is to authenticate a user correctly and then look up a resource by identifier alone. If identifiers are sequential or guessable, an attacker can change one and read another tenant's record. This is the object reference problem described in the Authorization module under IDOR and BOLA. In a multi-tenant system the same bug is a tenant isolation failure.

A safe design applies the tenant check at several points. The assignment table records which tenant a role belongs to. The session records which tenant the user is operating in. The database query that loads an object includes the tenant predicate. The policy decision compares the tenant of the subject with the tenant of the object. Each layer is a barrier, and a mistake in one layer should be caught by another.

This note describes the checks and shows a compact Python implementation. All data is synthetic. Run examples in an isolated lab.

## Tenant Scoping of Roles

A role assignment must include a tenant identifier. Without it, a role granted by one customer applies everywhere.

| Without tenant scope | With tenant scope |
|---|---|
| Assignment stores user and role only | Assignment stores user, role, and tenant |
| A manager role grants power in every customer | A manager role grants power in one customer |
| Cross-tenant access depends on application care | The assignment relation itself enforces the boundary |

A role definition may be global, describing a function that exists in every tenant. The assignment is still tenant-scoped. A global role with a tenant-scoped assignment is the common pattern.

Tenant-specific roles are sometimes needed when a customer has a unique function. Treat these as exceptions with an owner inside that tenant and an expiry. A growing number of tenant-specific roles is a sign that the product should add a configuration feature instead.

## Session Tenant Context

A session must record the tenant in which the user is operating. A user who belongs to several tenants chooses one when signing in. Switching tenant creates a new session or updates the session context with a fresh check.

The active role set must be read from assignments for that tenant only. A role assigned in tenant A must never be active in tenant B. The activation check should reject a request whose tenant does not match the assignment.

The session tenant must not come from a request parameter. If a client can choose the tenant, an attacker can switch to a victim tenant and inherit any role the user holds there. Derive the tenant from the authenticated session or from a verified tenant membership claim.

## Object Lookup

Every query for a tenant-owned object must include the tenant predicate.

```sql
SELECT id, reference, amount
FROM invoice
WHERE id = :invoice_id
  AND tenant_id = :session_tenant_id;
```

A query without the predicate may return another tenant's object. Filtering in application code after the query is weaker because the object has already been read into memory and error handling may leak its existence.

Return the same response for a missing object and an object in another tenant. A distinct forbidden response tells an attacker that the identifier exists.

Indexes should support the tenant predicate. A query that filters by identifier and tenant uses a composite index on those columns.

## Policy Check

An ABAC policy can add a second layer of tenant enforcement. The example below compares three values.

```json
{
  "policy_id": "tenant-scope",
  "target": { "object_type": "project_record" },
  "rules": [
    {
      "id": "same-tenant",
      "effect": "permit",
      "condition": {
        "all_of": [
          "subject.tenant_id == object.tenant_id",
          "environment.tenant_id == object.tenant_id",
          "subject.status == active"
        ]
      }
    },
    {
      "id": "cross-tenant",
      "effect": "deny",
      "condition": "subject.tenant_id != object.tenant_id"
    }
  ],
  "combining_algorithm": "deny-overrides",
  "default": "deny"
}
```

Three tenant values must agree. A mismatch anywhere denies. The explicit deny rule ensures that a future permit rule cannot bypass the boundary.

## Implementation Example

The example below combines assignment, activation, and object access checks. It is a lab model.

```python
class Assignment:
    def __init__(self, user_id, role_id, tenant_id):
        self.user_id = user_id
        self.role_id = role_id
        self.tenant_id = tenant_id

def roles_for(user_id, tenant_id, assignments):
    return {a.role_id for a in assignments
            if a.user_id == user_id and a.tenant_id == tenant_id}

def can_access(session, object_tenant, required_role, assignments):
    if session["tenant_id"] != object_tenant:
        return False, "object belongs to another tenant"
    roles = roles_for(session["user_id"], session["tenant_id"], assignments)
    if required_role not in roles:
        return False, "role not assigned in this tenant"
    if required_role not in session["active_roles"]:
        return False, "role not active in session"
    return True, "allowed"
```

The tenant check comes first. It is cheap and blocks cross-tenant requests before role evaluation. The role lookup is scoped to the session tenant. The active role check is also scoped by construction because the session belongs to one tenant.

Illustrative use:

```python
assignments = [Assignment("u-1", "reader", "tenant-a")]
session = {"user_id": "u-1", "tenant_id": "tenant-a",
           "active_roles": {"reader"}}
print(can_access(session, "tenant-b", "reader", assignments))
print(can_access(session, "tenant-a", "reader", assignments))
```

The expected output format is two tuples: `False object belongs to another tenant` followed by `True allowed`. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

## Security Analysis

The assets are tenant data, assignment data, and session context. The main threat is cross-tenant access through a missing predicate or a client-controlled tenant value.

A second threat is role leakage. A role assigned in one tenant but evaluated globally grants power in every tenant. Scope the assignment relation.

A third threat is cache poisoning. A permission cache keyed only by user and role can return a decision computed in one tenant for a request in another. Include the tenant in every cache key.

A fourth threat is information leakage through error messages or counts. A response that reveals how many records exist in another tenant is a disclosure even if the records are not returned.

A fifth threat is administrative impersonation. A support engineer who can switch tenant context without approval can access any customer. Restrict tenant switching to a separate, audited role with a business reason.

## Testing Tenant Isolation

A tenant isolation suite must include cases where the only difference is the tenant. Create two synthetic tenants with identical user identifiers and role names but different data. Assert that a request under tenant A cannot read tenant B's object even when the identifiers match.

Include the following cases. Same user and role, wrong tenant. Same object identifier in two tenants. Cross-tenant cache lookup. Tenant value supplied by a request header. Role assigned in one tenant and activated in another. Missing tenant in a session.

Run these tests on every release. Tenant regressions are common because new endpoints are added frequently.

## Common Mistakes

A common mistake is trusting a tenant identifier from a request header. Derive it from the validated session.

Another is applying the tenant predicate only in the top-level handler while a helper queries the database directly.

A third is caching decisions without the tenant in the key.

A fourth is allowing a user to hold roles globally. Assignments must be scoped.

A fifth is returning different errors for missing and forbidden objects.

## Summary

> [!important]+ Key points to remember
> >
> Scope assignments, sessions, queries, policies, and caches by tenant. Never accept a tenant value from the client. Use identical denial responses for missing and cross-tenant objects. Test isolation with synthetic tenants on every release.

## Related Notes

- [[03-Role-Assignment-and-Activation]] — assignment and activation mechanics.
- [[23-Hybrid-RBAC-ABAC]] — hybrid tenant policies.
- [[29-Express-Authorization-Middleware]] — enforcement in Express.
- [[31-Authorization-Unit-Tests]] — testing isolation.

## Detailed Request Walkthrough

A synthetic request arrives for invoice 4821. The session belongs to tenant A and user u-1. The middleware extracts the tenant from the server-side session, not from a header. It loads the invoice with a query that filters by identifier and tenant A. If the invoice belongs to tenant B, the query returns nothing and the middleware returns 404. If it belongs to tenant A, the middleware checks the owner and the required permission.

The decision context includes the tenant from the session, the tenant from the object, and the tenant from the assignment. All three must match. A policy rule denies when the subject tenant differs from the object tenant. The combining algorithm is deny-overrides, so the explicit deny cannot be defeated by a permit elsewhere.

The permission cache key includes tenant, user, active roles, action, and object type. A cache entry created for tenant A cannot be returned for tenant B. The audit log records all three tenant values so that an investigator can confirm the decision.

## Tenant Switching in Detail

A user who belongs to several tenants chooses one at sign-in. Switching creates a new session or updates the session context with a fresh check. The active role set is recomputed from assignments for the new tenant. Carrying roles across a switch is a serious defect because a user who is an administrator in one tenant would become an administrator in another.

Tenant switching performed by support staff needs a separate role, a business reason, an expiry, and detailed logging. Every action during the session should be logged with the tenant and the reason. After the session, a reviewer samples the actions. This is the same break-glass discipline used for other privileged operations.

## Database Layer Defence

Where the database supports row-level security, set a session variable for the tenant and define a policy that restricts visible rows. Test it with two synthetic tenants and a query that omits the tenant predicate. The correct result is an empty set for the calling tenant. This defence does not replace application filters, but it prevents a forgotten predicate from becoming a data breach.

Indexes should support the tenant predicate. A composite index on tenant and identifier makes the common lookup fast. A query that filters by identifier alone is a sign of a defect and should be flagged in code review.

## Audit and Monitoring

Log the tenant on every decision and administrative change. Monitor for requests whose session tenant and object tenant differ, because these indicate either a bug or probing. Alert on a sudden increase in cross-tenant denials. Review exception reports for users who hold roles in many tenants.

Retain audit records long enough to answer questions about past access. An incident responder may need to know which tenant context a user was operating in at a specific time. Without tenant in the log, that question cannot be answered.

## Final Reminders

Tenant identity must appear in assignments, sessions, queries, policies, cache keys, and logs. Never accept it from the client. Use identical denial responses for missing and cross-tenant objects. Recompute roles on tenant switch. Test isolation on every release with synthetic tenants. These practices are the difference between a multi-tenant application and a shared database with leakage.


## Architecture of Tenant Isolation

Tenant isolation is not one check. It is a property that must hold at each layer of the application. The data model includes a tenant identifier on every tenant-owned row. The assignment model scopes every role grant to a tenant. The session model records the tenant in which the user is operating. The query layer filters by that tenant. The policy layer compares subject, object, and environment tenant identifiers. The cache layer includes the tenant in every key. The audit layer records all tenant values.

A weakness in any layer can be exploited. A query that filters only by object identifier allows cross-tenant reads. An assignment without a tenant scope grants role authority in every customer. A session that accepts a tenant value from a header lets the caller choose a victim. A cache key without the tenant returns a decision computed for another customer. A log without the tenant prevents investigation. Each of these defects is independent, so each needs its own control.

## Preventing Identifier-Based Attacks

Object identifiers are often sequential or guessable. An attacker who can change an identifier in a request may reach another tenant's record. The defence is not to make identifiers unpredictable, although random identifiers help. The defence is to require the tenant in the query and to return the same response for a missing object and a forbidden object.

A distinct forbidden response tells the attacker that the identifier exists. A not-found response for both cases removes that signal. Keep the response body identical as well as the status code. Timing differences can also leak existence, so avoid performing extra work only for forbidden objects.

## Administrative Access Across Tenants

Support staff may legitimately need to work in several tenants. Their access must be more restricted and more visible than ordinary user access. Use a separate support role with a short activation window, a business reason, and a ticket identifier. Every action taken in a tenant during the session is logged with all three tenant values. After the session, a reviewer samples the actions against the ticket.

A support engineer should not be able to switch tenants simply by changing a request parameter. Switching is a privileged operation with its own approval. The active role set is recomputed for the new tenant. Roles from the previous tenant are removed from the session.

## Policy Design for Tenant Boundaries

An ABAC policy should include an explicit deny rule for cross-tenant requests. Relying on the absence of a permit is fragile because another policy may add one. The deny rule compares the subject tenant with the object tenant and with the environment tenant. The combining algorithm should be deny-overrides at both the policy and policy set levels.

Attribute sources for tenant values must be authoritative. The subject tenant comes from the validated session, which obtained it from tenant membership data. The object tenant comes from the resource metadata. The environment tenant comes from the session context, not from a request header. A client-supplied tenant value is a claim and must never influence a decision.

## Monitoring and Incident Response

Log the tenant on every decision and administrative change. Monitor for requests where the session tenant differs from the object tenant. A low rate of such events is normal when users make mistakes or explore identifiers. A sudden increase may indicate probing. Alert on the change rather than on the absolute count.

After an incident, reconstruct the request chain using the correlation identifier. Confirm which tenant values were used at each layer. If a cross-tenant read occurred, find the layer that failed. A single missing predicate may explain the whole incident. Fix it and add a regression test that isolates the same condition.

## Final Checklist

Confirm that assignments include the tenant. Confirm that sessions include the tenant. Confirm that every object query filters by tenant. Confirm that the decision compares three tenant values. Confirm that cache keys include the tenant. Confirm that logs record the tenant. Confirm that tenant switching recomputes roles. Confirm that support access is separately authorised and logged. Confirm that tests use two synthetic tenants with identical identifiers. These nine checks cover the practical isolation boundary.


## Additional Review Notes

A reviewer should trace one request across every layer and write down where the tenant appears. The list should include the assignment, the session, the query, the policy context, the cache key, and the audit log. A missing entry is a finding. Repeat the trace for a tenant switch and for an administrative support session. These two flows expose different defects.

Check that denial responses are identical for a missing object and a cross-tenant object. Check that the tenant value never comes from a request parameter or header. Check that active roles are recomputed on tenant switch. Check that the policy contains an explicit cross-tenant deny rule. Check that tests use two synthetic tenants with identical identifiers so that the boundary is isolated.

## Closing Perspective

Tenant isolation is a promise that a shared system behaves like separate systems. Like any promise, it holds only where it is enforced. There is no single place to enforce it. The work is to make the tenant unavoidable at each layer, so that a mistake in one layer is caught by the next.


## Additional Test Cases

A comprehensive tenant test suite includes several specific cases. A user with a role in tenant A requests an object in tenant B and is denied. A user with no roles in either tenant requests an object in tenant A and is denied. A user with roles in both tenants switches context and receives the roles for the new tenant only. A client-supplied tenant header is ignored. A cache entry created in tenant A is not used for tenant B. An administrative support session records the tenant and reason in the audit log.

Each case should use two tenants with identical identifiers and role names. This isolates the tenant as the only difference. A test where the tenants also differ in user names or object types may pass for the wrong reason. Keep the fixtures minimal and reset them between tests.

## Handling Legacy Data

Legacy rows may lack a tenant identifier. A migration must assign them to a tenant explicitly. A default tenant for all missing values is dangerous because it may expose older records to the wrong customer. Use a mapping table built from business data, validate it, and flag any row that cannot be assigned. Until a row has a tenant, it should be inaccessible rather than broadly accessible.

Backup and export operations must preserve tenant attributes. A backup that strips tenant columns cannot be restored safely. An export that omits the tenant label may be imported into the wrong customer. Test these operations as part of tenant isolation.

## Final Operational Rule

Treat tenant identity as a required field everywhere. A schema column that is nullable eventually contains null. A function parameter that is optional eventually receives none. A log field that can be omitted eventually is omitted. Make the tenant mandatory in the data model, the function signatures, the decision context, and the audit record. This single rule prevents most isolation defects.


## Working Example of an Isolation Test

Create two tenants with the same user identifier and the same object identifier. Assign the read role to the user in tenant A only. Call the decision function with the user, the object, and tenant A and assert Permit. Call it again with tenant B and assert Deny. The only difference is the tenant value, so the test isolates the boundary.

Add a cache between the calls. If the cache key omits the tenant, the second call returns the cached permit and the test fails. Add the tenant to the key and confirm that the test passes. This is the most common tenant defect in practice, and a two-line test catches it.


## Closing Note

Tenant isolation is a chain of checks with no weak links. Scope the assignment, the session, the query, the policy, the cache, and the log. Test with two tenants whose identifiers are identical except for the tenant. A missing check at any layer becomes a cross-tenant exposure.


## Additional Practice Note

Write a test that calls the decision function with the same user and object but with the tenant changed from A to B, and then changes it back to A. Assert Deny, Permit, Deny. The third call catches a cache that retains a denial or a permit across tenant switches. Tenant correctness must hold in both directions.


## Closing Reminder

Tenant identity must be mandatory in the assignment, the session, the query, the policy, the cache key, and the audit log. A nullable field eventually contains null. An optional parameter eventually receives none. Make the tenant unavoidable and test isolation with two synthetic tenants whose identifiers differ only by tenant.


## One Last Check

Run the three-call test with tenant A, tenant B, then tenant A again. Assert Deny, Permit, Deny. The final call catches a cache or session context that retained the previous tenant. A boundary must hold in both directions and after a switch.

## References

- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. 2021. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
