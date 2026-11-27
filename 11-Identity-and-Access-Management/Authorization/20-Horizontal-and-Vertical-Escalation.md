---
title: Horizontal and Vertical Escalation
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - vulnerability
  - privilege-escalation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Horizontal and Vertical Escalation

> [!info]+ Key idea
>
> Horizontal escalation reaches resources belonging to a peer at the same privilege level. Vertical escalation reaches functions or data reserved for a higher role. Both are failures of authorization, and both need different tests.

## Introduction

Privilege escalation describes an attacker gaining access beyond what their identity should allow. Security engineers split escalation into two directions. The split helps testing because the defenses differ.

Horizontal escalation crosses boundaries between subjects at the same level. Vertical escalation crosses boundaries between privilege levels.

> [!warning+] Authorized practice only
>
> Demonstrate these issues only in a lab application or a system you own. Use synthetic identities. Never escalate privileges on a production system without written permission.

## Horizontal escalation

In horizontal escalation, a user accesses another user's data while keeping the same role. A classic example is changing an invoice identifier in a URL from 1041 to 1042 and seeing another customer's invoice.

The user does not become an administrator. The flaw is that object ownership was not checked.

Common causes:

- Fetching objects by identifier without ownership checks.
- Accepting a subject identifier from a request parameter.
- Session fixation or weak session handling that lets one user act as another.
- Sharing a weak identifier, such as a guessable reset link.

Defenses:

- Object-level authorization on every request.
- Scoped queries that include owner or tenant.
- Server-derived subject identifiers.
- Tests with two peer accounts.

See [[18-IDOR-and-BOLA]] and [[26-Resource-Ownership-Checks]].

### Example

```python
# Synthetic horizontal escalation test
def test_alice_cannot_read_bobs_invoice():
    # lab-alice and lab-bob are peer users in the same tenant
    response = client_as("lab-alice").get("/api/invoices/2002")
    assert response.status_code == 404
```

Explanation: invoice 2002 belongs to lab-bob. The test asserts that lab-alice receives 404. Purpose: prevent regressions in object-level checks.

Expected output: the assertion passes in a fixed system and fails in a vulnerable one.

## Vertical escalation

In vertical escalation, a user gains a higher level of access. A normal user reaches an administrator function or obtains a privileged token.

Common causes:

- Missing role checks on administrative routes.
- Mass assignment of a role field.
- Insecure direct object references to privileged objects.
- Weak separation between user and admin interfaces.
- Stale tokens that carry old roles after demotion.
- Default credentials on administrative panels.

Defenses:

- Function-level authorization on every handler.
- Server-controlled role assignment.
- Strict separation of duties.
- Short token lifetimes and revocation on role change.
- Tests with a low-privilege and a high-privilege account.

See [[19-Broken-Function-Level-Authorization]] and [[21-Mass-Assignment]].

### Example

```python
# Synthetic vertical escalation test
def test_reader_cannot_call_admin_route():
    response = client_as("lab-reader").post(
        "/api/admin/users", json={"username": "lab-new"}
    )
    assert response.status_code == 403
```

Explanation: the reader role must not create users. The test asserts a denial. Expected output: 403 in a fixed system.

## Comparison

| Aspect | Horizontal | Vertical |
|---|---|---|
| Direction | Peer to peer | Low to high privilege |
| Typical result | Data disclosure | Administrative control |
| Main check needed | Object ownership | Function role |
| Common identifier | CWE-639 | CWE-862, CWE-269 |
| Test accounts | Two peer users | Low and high role users |
| Typical fix | Scoped query | Role middleware |

## Escalation paths that combine both

Real attacks often chain the two. An attacker uses a horizontal flaw to read another user's record, then finds a role value inside that record, and then uses a mass assignment flaw to set their own role. This produces vertical escalation from a horizontal starting point.

The diagram shows such a chain.

```mermaid
flowchart TD
  A["Normal user signs in"] --> B["Horizontal flaw reveals peer profile"]
  B --> C["Profile exposes internal role identifier"]
  C --> D["Attacker sends update with role field"]
  D --> E{"Server binds client field"}
  E -- Yes --> F["Vertical escalation to admin"]
  E -- No --> G["Field ignored, escalation fails"]
  G --> H["Audit log records attempt"]
```

Explanation: each step depends on the previous one. Strong object checks break the chain early. A read-only serializer breaks it later. Defense in depth gives two chances to stop the attack.

## Root causes in design

1. Trusting the client to identify the subject or role.
2. Treating authentication as authorization.
3. Applying checks in the UI only.
4. Using a single broad role for many functions.
5. Allowing clients to set fields that represent authority.
6. Failing to revoke privileges after role changes.
7. Exposing internal identifiers and role names in responses.

> [!important]+ Do not expose authority fields unnecessarily
>
> If a response includes a full role object or internal identifiers, an attacker learns the values needed for escalation. Return the minimum data required.

## Engineering defenses

### Central decision helper

```python
# Synthetic authorization helper, no real credentials
def can(user, action, obj=None):
    """Return True only when role and object scope both allow the action."""
    role_map = {
        "invoice.read": {"reader", "admin"},
        "user.create": {"admin"},
    }
    allowed_roles = role_map.get(action)
    if not allowed_roles or not (set(user.roles) & allowed_roles):
        return False
    if obj is not None:
        if getattr(obj, "tenant_id", None) != user.tenant_id:
            return False
        if action == "invoice.read":
            return obj.owner_id == user.pk or "admin" in user.roles
    return True
```

Explanation: the helper checks role first, then object scope when an object is supplied. An unknown action denies. Purpose: one place to enforce both directions.

Expected output format: a boolean.

Common errors: calling the helper with `obj=None` for object actions; allowing unknown actions by default.

Security considerations: read roles from current server state. Log denials with reason.

Limitations: the role map is static. A policy engine is better for complex rules.

Testing: assert denied cross-tenant reads and denied user creation by a reader.

### Separation of duties

For sensitive processes, require two different subjects. A payment creator cannot approve the same payment. Enforce this in the decision helper, not only in a workflow document.

```python
# Synthetic separation-of-duties check
def can_approve(user, invoice):
    return (
        can(user, "invoice.approve", invoice)
        and invoice.created_by_id != user.pk
    )
```

Explanation: the function combines role authorization with a conflict rule. Expected output: `True` only for a distinct approver.

## Verification strategy

1. Build a matrix of test subjects: anonymous, low privilege, peer, high privilege, cross tenant.
2. Build a matrix of endpoints and actions.
3. For each cell, record the expected decision.
4. Automate requests and compare status codes.
5. Repeat after every policy or role change.

See [[30-Authorization-Testing]].

## Detection

Signals include a low-privilege subject calling admin routes, a user accessing many peer objects, role fields appearing in request bodies, and role changes followed by unusual activity. Log the subject, action, object, and decision reason. Alert on repeated denials. See [[31-Authorization-Audit-Logging]].

## Summary

Horizontal escalation reaches peer data through missing object checks. Vertical escalation reaches higher functions through missing role checks or client-controlled authority fields. Test them with different account pairs. Enforce both in a central helper, scope queries, keep role assignment server-side, revoke stale privileges, and avoid exposing authority identifiers. Chain attacks are common, so use layered defenses.

## Standards Mapping

CWE-639 covers horizontal object bypass. CWE-862 and CWE-269 cover missing authorization and improper privilege management. OWASP places escalation within A01 and the API risks API1 and API5.

## Attack Chains

Escalation often chains several small weaknesses. A horizontal read exposes an internal role identifier. A mass assignment flaw lets the attacker set that role. A vertical function then becomes available. Each step is small; the chain is severe.

Break chains early. Object-level checks prevent the first step. Allow-list serializers prevent the second. Function-level checks prevent the third. One strong control anywhere in the chain stops the attack.

## Testing Matrix in Detail

Build a matrix with rows for subjects and columns for actions. Add a second dimension for object ownership. Test anonymous, peer, owner, cross-tenant, low role, and high role.

Record expected status codes before running. A test that accepts a range of statuses can hide a real flaw.

> [!important+] Test with two peer accounts
>
> A single user cannot reveal horizontal escalation. You need at least two subjects at the same level with different objects.

## Detection Signals

Monitor for low-privilege subjects calling administrative routes, subjects accessing many peer objects, role fields in request bodies, and role changes followed by unusual activity. Log the reason for each denial.

## Common Mistakes and Misconceptions

Mistake one: testing only as an administrator.

Mistake two: assuming roles alone prevent horizontal access.

Mistake three: exposing role identifiers in responses.

Mistake four: forgetting to revoke privileges after demotion.

Mistake five: ignoring combinations of harmless roles.

## Review Questions

1. What distinguishes horizontal from vertical escalation?
2. How can a horizontal flaw lead to vertical escalation?
3. Why test with two peer accounts?
4. Which detection signals matter?
5. Why review role combinations?

## Additional Practical Example: Conflict Pair Check

```python
# Synthetic conflict pair check, no real credentials
CONFLICTS = {frozenset({"create-payment", "approve-payment"})}


def conflicts(roles):
    assigned = frozenset(roles)
    return any(pair <= assigned for pair in CONFLICTS)
```

Explanation: the function detects a forbidden role pair.

Expected output: a boolean.

Testing: assert a single role passes and the pair fails.

## References

- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
- [OWASP API Security Top 10: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [OWASP API Security Top 10: API5 Broken Function Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/) — OWASP. 2023. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
- [CWE-269: Improper Privilege Management](https://cwe.mitre.org/data/definitions/269.html) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
