---
title: Authorization Security
aliases:
  - Access Control Security
  - IDOR and BOLA Prevention
tags:
  - system-security
  - application-security
  - authorization
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Authorization Security

> [!info]+ Key idea
>
> Authorization decides what an authenticated identity is allowed to do. Secure authorization denies by default, checks every request at the server, and verifies ownership of the specific object being accessed, because a valid session alone does not grant the right to read or change another user's data.

> [!warning]+ Authorized-lab scope
>
> Every example here is for a local lab with dummy users such as `labuser` and `admin_lab` on an isolated network. Never test access-control techniques against a system you do not own or have written permission to test.

## Authentication versus authorization

These two concepts are easily confused, and conflating them causes serious flaws. Authentication answers "who are you?" Authorization answers "may you do this?" A person can prove their identity and still not be allowed to view a particular record.

A familiar analogy: authentication is showing your ID at the building entrance; authorization is the rule that your badge opens only certain rooms. Showing ID at the door does not grant access to the server room. In software, a valid session cookie proves the caller is a logged-in user, but it says nothing about whether that user owns the invoice they are requesting.

Authorization is the most common source of serious application flaws. OWASP's Top 10 2021 places Broken Access Control at A01, the top category, and notes its prevalence in tested applications. See [[Authentication-Security]] for the identity side.

## Access control models

An access control model is the rule system for deciding permissions.

### Role-based access control

Role-based access control (RBAC) grants permissions to roles and assigns roles to users. A user inherits the permissions of their roles. For example, the role `editor` may create and edit notes, while `viewer` may only read them. RBAC is simple to administer and widely used.

Good RBAC practice:

- Define roles around job functions, not individuals.
- Grant the minimum permissions each role needs, applying least privilege from [[Security-Principles]].
- Make the default deny: a route with no declared role requirement should not be public.
- Review role assignments periodically and revoke them when they are no longer needed.

### Attribute-based access control

Attribute-based access control (ABAC) makes decisions by evaluating attributes of the subject, the object, the action, and the context. A rule might say "allow read if the note owner equals the requester and the request comes from an approved network during working hours." ABAC is more flexible than RBAC and can express fine-grained conditions, at the cost of more complex policy that is harder to test.

### Ownership and object-level checks

Both models need an object-level check for user-owned data. A role such as `user` says the caller may read notes in general; it does not say which notes. Ownership checks compare the object's owner with the authenticated identity. This is where IDOR and BOLA arise.

## Horizontal and vertical escalation

Access-control flaws are often described by the direction of the privilege change.

- Horizontal escalation: a user accesses resources belonging to another user at the same privilege level. If `labuser` can read `otheruser`'s note by changing an identifier, that is horizontal escalation. This is the classic IDOR pattern.

- Vertical escalation: a user gains privileges of a higher role. If `labuser` can reach an administrative function by guessing a URL or tampering with a role parameter, that is vertical escalation.

Both occur for the same underlying reason: the application relies on something the attacker controls (an identifier, a hidden field, an unguarded URL) instead of a server-side decision.

```mermaid
flowchart TD
    A["Request arrives with session"] --> B{"Is the caller authenticated?"}
    B -->|"No"| R["Reject: 401"]
    B -->|"Yes"| C{"Is the role permitted for this action?"}
    C -->|"No"| F["Reject: 403"]
    C -->|"Yes"| D{"Does the caller own or may they access this object?"}
    D -->|"No"| G["Reject: 404 or 403, no data returned"]
    D -->|"Yes"| E["Perform action and log it"]
```

The diagram shows three distinct checks. Skipping any one creates a different flaw: skipping authentication is missing access control; skipping the role check allows vertical escalation; skipping the ownership check allows horizontal escalation. Note the recommendation to return a not-found response for failed ownership checks where appropriate, so an attacker cannot distinguish "exists but not yours" from "does not exist."

## IDOR and BOLA explained

An insecure direct object reference (IDOR) occurs when an application exposes an identifier for an object and relies on the caller to supply it without verifying that the caller is entitled to that object. Broken object-level authorisation (BOLA) is the modern term used in the OWASP API Security Top 10 for the same class in APIs.

Why it happens: developers often check that a session exists, then look up the record by the identifier in the request. The lookup succeeds because the identifier is valid, so the data is returned. The missing step is comparing the record's owner with the session's identity.

Attackers find these by creating an object, noting its identifier, and changing it to neighbouring values or values observed elsewhere. Sequential integers make enumeration trivial, but random identifiers are not a fix; they only slow discovery. The real fix is the authorisation check.

> [!important]+ Random IDs are not access control
>
> Using a hard-to-guess token adds a layer of obscurity and can be useful for sharing links, but it does not replace an ownership check. If the token leaks through a log, a referrer, or a shared screenshot, the data is exposed. Always check entitlement server-side.

## Deny by default and complete mediation

Two principles from [[Secure-Design]] are especially important here.

Deny by default means a new route, endpoint, or method is inaccessible until someone explicitly grants access. The dangerous alternative is a framework setting or custom middleware that allows everything unless a rule says otherwise; one forgotten rule then creates a public administrative endpoint.

Complete mediation means every access to every protected resource is checked every time. Common violations:

- Checking authorisation in the client or in the user interface by hiding a button, while the underlying API accepts the call from anyone.
- Checking at login and caching the result, so a revoked role remains effective until logout.
- Checking reads but not writes, or checking the first step of a multi-step workflow but not subsequent steps.
- Checking the object in one endpoint but forgetting the export, download, or search endpoint that exposes the same data.

A good practice is to centralise authorisation in one policy layer through which all requests pass, then add object-level checks in the data access layer. Centralisation reduces the chance of a forgotten check, while object-level checks handle ownership.

## Worked example 1: IDOR in Python

Scenario: a lab function returns an invoice by ID for an authenticated user.

Vulnerable code:

```python
# VULNERABLE - lab demonstration only
def get_invoice(invoice_id, session):
    if not session.get("user_id"):
        raise PermissionError("not logged in")
    invoice = db.query("SELECT * FROM invoices WHERE id = ?", (invoice_id,))
    return invoice
```

Why it is vulnerable, line by line:

- `session.get("user_id")` checks only that some user is logged in. It does not compare that user with the invoice owner.
- `db.query(...)` uses a parameterised query, so SQL injection is not the issue. The identifier is handled safely, but the ownership decision is missing.
- `return invoice` returns whatever was found, so any authenticated user can read any invoice by changing `invoice_id`. This is horizontal escalation.

In an authorised lab, an attacker would create an invoice, note its ID, then decrement the ID and observe that another user's invoice is returned. This confirms the flaw without touching real data.

Corrected code:

```python
# CORRECTED - ownership included in the query
def get_invoice(invoice_id, session):
    user_id = session.get("user_id")
    if not user_id:
        raise PermissionError("not logged in")
    invoice = db.query(
        "SELECT * FROM invoices WHERE id = ? AND owner_id = ?",
        (invoice_id, user_id),
    )
    if invoice is None:
        raise LookupError("not found")   # generic: do not reveal that the ID exists
    return invoice
```

Line by line:

- `user_id` comes from the server-side session, never from the request, so the caller cannot choose an identity.
- The query includes `AND owner_id = ?`, moving the authorisation decision into the data access itself. A record belonging to someone else cannot be returned even if the code above forgets a check.
- `if invoice is None` handles the absent case with a generic error, avoiding an oracle that reveals whether an identifier exists.

How to test the fix:

```python
# pytest style, lab only
def test_owner_can_read():
    assert get_invoice(1, {"user_id": "labuser"}) is not None

def test_other_user_cannot_read():
    try:
        get_invoice(1, {"user_id": "otheruser"})
        assert False, "should have been denied"
    except LookupError:
        pass
```

The first test proves the legitimate flow still works; the second proves a different user is denied. Both would fail or behave incorrectly against the vulnerable version.

## Worked example 2: Django role and ownership checks

Vulnerable view:

```python
# VULNERABLE - lab demonstration only
@login_required
def admin_export(request):
    role = request.POST.get("role", "user")
    if role == "admin":
        return export_all_users()
    return HttpResponseForbidden()
```

Why it is vulnerable: the role is taken from the request body. Any authenticated user can add `role=admin` and obtain an export of all users. This is vertical escalation caused by trusting client-supplied authorisation data.

Corrected view:

```python
# CORRECTED - role from server-side state, framework decorator
from django.contrib.auth.decorators import login_required, user_passes_test

def is_admin(user):
    return user.is_authenticated and user.groups.filter(name="admins").exists()

@login_required
@user_passes_test(is_admin)
def admin_export(request):
    audit_log("admin_export", actor=request.user.username)
    return export_all_users()
```

Line by line:

- `is_admin` derives the role from server-side group membership, not from any request value.
- `@login_required` ensures there is an authenticated identity.
- `@user_passes_test(is_admin)` performs the role check before the view body runs, a centralised pattern that is hard to forget.
- `audit_log` records the sensitive action with the actor, supporting accountability; see [[Logging-Security]].

For object-level ownership in Django, use a queryset filtered by the owner and return 404 for anything else:

```python
# CORRECTED - object-level ownership with get_object_or_404
from django.shortcuts import get_object_or_404

@login_required
def view_invoice(request, invoice_id):
    invoice = get_object_or_404(Invoice, id=invoice_id, owner=request.user)
    return render(request, "invoice.html", {"invoice": invoice})
```

The extra `owner=request.user` argument ensures the record must belong to the caller. How to test: with Django's test client, create two dummy users and one invoice owned by the first; log in as the second and assert a 404 response. Then log in as the owner and assert a 200. Also POST `role=admin` to the export endpoint as an ordinary user and assert it is refused. These tests fail against the vulnerable versions.

> [!note+] Framework helpers are not magic
>
> Django's `login_required` and `user_passes_test` only check what you tell them. If a view forgets the decorator, or a query forgets the owner filter, the flaw returns. Centralise checks where possible and keep negative tests for every protected endpoint.

## API-specific considerations

APIs deserve special attention because identifiers are exposed in URLs and clients are not trusted. OWASP's API Security Top 10 lists BOLA as the top API risk. Practical rules:

- Treat every identifier in a request as untrusted and check entitlement against the authenticated principal.
- Use the same enforcement for list, detail, update, delete, export, and search endpoints; search often leaks data that detail endpoints protect.
- Do not rely on obscurity of UUIDs as the control.
- Apply rate limits to repeated access failures to slow enumeration.
- Ensure that bulk endpoints cannot be used to retrieve objects the caller does not own.

For deeper API patterns, the planned `[[API-Security-Fundamentals]]` note and the `07-Web-Security/` domain are the next stops; the latter is currently an empty path.

## Common mistakes

- Confusing authentication with authorization and stopping after the session check.
- Trusting a role, owner, or tenant identifier from the request body, a hidden field, or a header.
- Checking only reads, or only the main endpoint, leaving exports and secondary routes open.
- Using fail-open defaults so a new route is public until someone remembers to protect it.
- Returning distinct responses for "not found" and "not yours," enabling enumeration.
- Assuming random identifiers fix access control.
- Forgetting that revocation must take effect immediately on the next request.

## Limitations and verification

Authorization checks cannot protect against a compromised privileged account, and they cannot judge business rules that were never expressed as policy. They also depend on correct identity from [[Authentication-Security]]; if the identity can be forged, every downstream decision is wrong.

A practical lab verification routine: list every endpoint that touches user-owned data; for each, write a test with two dummy users asserting that the second cannot read or modify the first's object; confirm administrative endpoints reject ordinary users even when a role parameter is supplied; confirm a revoked role loses access on the next request; and confirm responses for missing and unauthorised objects are indistinguishable. Record the results as evidence.

## Summary

Authorization decides what an authenticated identity may do and is the most common source of serious application flaws. RBAC grants permissions through roles, ABAC evaluates attributes and context, and both require object-level ownership checks for user data. Horizontal escalation lets a user reach a peer's data (IDOR or BOLA); vertical escalation lets a user reach higher privileges. Deny by default and complete mediation prevent forgotten checks. The corrected examples derive identity from the server-side session, filter records by owner, take roles from server-side state, and use generic errors. Back every protection with a negative test using two dummy users.

## References

- [OWASP Top 10:2021 — A01:2021 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP, 2021. Accessed 2026-11-23.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [OWASP API Security Top 10 2023 — API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP, 2023. Accessed 2026-11-23.
- [Django Documentation: Authentication and authorization](https://docs.djangoproject.com/en/stable/topics/auth/) — Django Software Foundation, current. Accessed 2026-11-23.
