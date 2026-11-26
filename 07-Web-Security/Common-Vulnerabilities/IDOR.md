---
title: Insecure Direct Object Reference
aliases:
  - IDOR
  - Direct Object Reference
tags:
  - web-security
  - access-control
  - api
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Insecure Direct Object Reference

> [!info]+ Key idea
>
> An insecure direct object reference (IDOR) occurs when an application exposes an internal object identifier and uses it without checking whether the requester is allowed to access that object. Changing the identifier then reaches someone else's data. The fix is an ownership check on every object lookup.

## 1. Definition and purpose

A direct object reference is a value that names a specific object in the application, such as a database record, a file, or an invoice. A sequential integer is a common example. An insecure direct object reference, shortened to IDOR, means the application trusts that value without authorization.

The term was popularised in earlier OWASP guidance. In the OWASP API Security Top 10 2023, the closely related category is API1 Broken Object Level Authorization, covered in [[BOLA-Web]]. In the OWASP Top 10 2025, it sits under A01 Broken Access Control, covered in [[Broken-Access-Control-Web]].

> [!note]+ Object identifier
>
>An object identifier is a value that distinguishes one record from another. It may be an integer, a universally unique identifier (UUID), or a random string. Obscurity from a random identifier helps against casual enumeration but does not replace an authorization check.

### A concrete example

A web mail application shows a message with a URL such as `/message?id=512`. Alice can read message 512, which is hers. If the server looks up message 512 by identifier alone, changing the value to 513 may show Bob's message. The identifier is a direct reference, and the missing ownership check makes it insecure.

## 2. Fundamentals: why identifiers leak access

An identifier is not a secret. It appears in URLs, request bodies, hidden form fields, and application logs. Users share links. Browsers record history. Referrer headers can carry URLs to other sites. Even a long random identifier can be captured once and replayed.

The only reliable defence is a check that the current user is allowed to use the object. That check must happen on the server, on every request, including requests that the interface never offers.

```mermaid
flowchart TD
  A["Request with object identifier"] --> B["Server parses identifier"]
  B --> C["Server queries object by identifier"]
  C --> D{"Owner equals current user?"}
  D -->|No| E["Return 404 or 403"]
  D -->|Yes| F["Return object data"]
```

The diagram shows the gate that is missing in a vulnerable application. The query may be written as `WHERE id = ? AND owner_id = ?`, which enforces the check at the data layer.

## 3. Technical internals: where references appear

### URLs and query strings

The classic location. A path such as `/users/42/profile` or a query parameter such as `?doc=88` is easy to change.

### Request bodies and forms

A hidden field with an object identifier is equally editable. An attacker uses browser developer tools or an intercepting proxy to change it.

### Headers and cookies

Some applications place a current object identifier in a header or cookie. These values are also under attacker control.

### Nested resources

An identifier may reference a child object, such as `/project/7/task/19`. The application must check both the project and the task belong to the user. Checking only the parent is a common partial fix.

### Bulk endpoints

An endpoint that accepts a list of identifiers, such as `POST /export` with `{ids: [1,2,3]}`, must check every identifier. A single unchecked value compromises the whole response.

## 4. Root cause and affected components

The root cause is using a client-supplied identifier as the sole lookup key. The developer assumes that because the interface produced the value, the user is entitled to it. The server forgets that every request can be crafted.

Affected components:

- Handlers that query by identifier alone.
- Data access code that lacks owner filters.
- Administrative tools built quickly on the same models.
- Export and report endpoints that bypass normal view logic.
- Cached responses keyed only by object identifier.
- Background jobs that accept identifiers from user input.

## 5. Prerequisites and impact

The attacker needs an authenticated account and a way to learn or guess identifiers. Sequential integers make guessing trivial. Random identifiers raise the effort but can be learned from a shared link or a log.

Impact is unauthorized read or write access to another user's data. Reading may expose personal information. Writing may change payment details, permissions, or content. In a multi-tenant system, an IDOR can cross tenant boundaries. See [[Multi-Tenant-Isolation-Failures]].

## 6. Request and response flow

Illustrative vulnerable request:

```http
GET /api/invoice/1043 HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer alice-token
```

Vulnerable server logic in pseudocode terms: find invoice where `id = 1043`, return it. No comparison with the token's user.

Illustrative corrected query:

```sql
SELECT id, amount FROM invoices WHERE id = %s AND owner_id = %s;
```

The first bound value is the requested identifier. The second is the authenticated user's identifier from the verified token. No row means denial. These examples are illustrative and use a lab host.

## 7. Detection

Testing in an authorized lab:

1. Create two dummy users and one object for each.
2. Log in as user one and request user two's object identifier.
3. Confirm a `404` or `403`.
4. Repeat for every endpoint that accepts an identifier, including delete and update.
5. Try a nested resource where the parent belongs to you and the child belongs to another user.
6. Send a bulk request with a list containing a foreign identifier and confirm it is excluded or rejected.
7. Check that random identifiers still enforce ownership, not just unpredictability.

Illustrative two-user test:

```python
# Illustrative only. Local lab.
import requests
headers = {"Authorization": "Bearer alice-lab-token"}
for obj_id in (1001, 1002, 1003):
    r = requests.get(f"http://127.0.0.1:3000/api/invoice/{obj_id}",
                     headers=headers)
    print(obj_id, r.status_code)
```

Only identifiers owned by Alice should return `200`. The tokens and identifiers are illustrative lab values.

## 8. Prevention and mitigation

### Prevention

- Scope every object query to the authenticated user or tenant.
- Prefer a central data access helper that adds the owner filter automatically.
- Use random identifiers to reduce casual enumeration, but never rely on them alone.
- Check nested objects at every level.
- Enforce checks in bulk and export endpoints.
- Deny by default and return a uniform response for missing or forbidden objects.
- Add automated two-user tests for each new endpoint.
- Log denials and alert on repeated access to foreign identifiers.

### Mitigation

Patch the query filter first, then purge cached responses that may contain foreign data, review access logs for past reads or writes, and notify affected users when required.

## 9. Practical implementation

### Vulnerable Express.js handler

```javascript
// VULNERABLE - lab demonstration only.
app.get("/api/invoice/:id", async (req, res) => {
  const invoice = await db.invoices.findById(req.params.id);
  res.json(invoice);
});

app.delete("/api/invoice/:id", async (req, res) => {
  await db.invoices.deleteById(req.params.id);
  res.sendStatus(204);
});
```

Both the read and the delete use the identifier alone. An attacker can delete another user's invoice.

### Corrected Express.js handlers

```javascript
// CORRECTED - owner scoped on read and delete.
app.get("/api/invoice/:id", async (req, res) => {
  const invoice = await db.invoices.findOne({
    where: { id: req.params.id, ownerId: req.session.userId }
  });
  if (!invoice) return res.status(404).json({ error: "not found" });
  res.json(invoice);
});

app.delete("/api/invoice/:id", async (req, res) => {
  const result = await db.invoices.destroy({
    where: { id: req.params.id, ownerId: req.session.userId }
  });
  if (!result) return res.status(404).json({ error: "not found" });
  res.sendStatus(204);
});
```

The owner condition is part of the query, so a foreign identifier returns no row. This closes both read and delete paths.

### Vulnerable Django view

```python
# VULNERABLE - lab demonstration only.
from django.http import JsonResponse

def invoice(request, invoice_id):
    obj = Invoice.objects.get(pk=invoice_id)
    return JsonResponse({"amount": str(obj.amount)})
```

### Corrected Django view

```python
# CORRECTED - ownership in the lookup.
from django.http import JsonResponse
from django.shortcuts import get_object_or_404

def invoice(request, invoice_id):
    obj = get_object_or_404(Invoice, pk=invoice_id, owner=request.user)
    return JsonResponse({"amount": str(obj.amount)})
```

A reusable helper can wrap this pattern:

```python
# CORRECTED - shared helper for owner-scoped lookups.
from django.shortcuts import get_object_or_404

def get_owned(model, request, **kwargs):
    return get_object_or_404(model, owner=request.user, **kwargs)
```

Using the helper in every handler reduces the chance that a new endpoint forgets the check.

## 10. Testing method

1. Start the local app on `127.0.0.1` with two dummy users.
2. Capture one object identifier from each user's session.
3. Cross-request every read, update, and delete endpoint.
4. Confirm denial for foreign objects.
5. Confirm the response for a foreign object and a missing object looks the same.
6. Test a bulk export with a mixed identifier list.
7. Run the same suite in continuous integration.

Illustrative command:

```bash
curl -s -o /dev/null -w "%{http_code}\n" \
  -H "Authorization: Bearer alice-lab-token" \
  http://127.0.0.1:3000/api/invoice/1002
```

Expect `404` or `403`. The values are illustrative lab data.

## 11. Advanced considerations

IDOR versus BOLA is mostly a naming difference. IDOR is the older web term; Broken Object Level Authorization is the API Security Top 10 2023 term. Both describe the same failure: acting on an object without checking permission. Use [[BOLA-Web]] for the API-focused treatment.

Authorization should survive identifier randomisation. A universally unique identifier stops bulk scanning but a leaked link still grants access. Always pair random identifiers with ownership checks.

Server-side rendering frameworks sometimes provide automatic scoping through querying relative to the current user. Django's request.user filters and Rails scopes are examples. Use these patterns consistently rather than writing raw lookups.

> [!important]+ Key takeaway
>
>An identifier is a name, not a permission. Check ownership on every object access, including reads, writes, deletes, nested objects, and bulk endpoints. Put the condition in the query. Test with two accounts for every new route.

## 12. Summary

IDOR occurs when a client-supplied object identifier is used without an authorization check. It appears in URLs, bodies, headers, and bulk endpoints. Detect it by crossing two dummy accounts across every identifier-accepting route. Prevent it with owner-scoped queries, central helpers, random identifiers, and continuous tests. Patch the data layer first during mitigation.

## Background and terminology

Insecure direct object reference was named in early OWASP guidance. It described applications that exposed an internal object key and used it without authorization. The classic example was a URL with a sequential number that named a database record. Changing the number revealed another user's data.

The term remains widely used even though the API Security Top 10 2023 uses Broken Object Level Authorization for the same class. Both names describe a missing check on a specific object. [[BOLA-Web]] covers the API-focused view. In the Web Top 10 2025, the issue is part of A01 Broken Access Control.

Understanding the history helps avoid a common misconception. Random identifiers are often presented as the fix. They are not. A random identifier makes enumeration harder, but a value leaked through a shared link or a log is still enough. Authorization is the control.

## Worked example in a local lab

A lab application exposes invoices through `/api/invoice/{id}`. A student creates two accounts with one invoice each. Using the first account's token, the student requests the second account's identifier. The vulnerable handler returns the invoice. The student also deletes it, showing that write paths are affected too.

After the fix, both read and delete queries include the owner from the verified token. The student repeats the test and receives 404. A second test uses a random identifier obtained from a shared link in the lab and confirms that ownership is still required.

Illustrative owner-scoped query:

```sql
SELECT id, amount FROM invoices WHERE id = %s AND owner_id = %s;
```

The first bound value is the request identifier; the second is the authenticated user. A query that returns no row is treated as not found.

## Where references appear

Object identifiers appear in more places than URLs. Hidden form fields, JSON bodies, headers, cookies, and GraphQL variables all carry them. Each location is equally editable by a client. A defence that checks only path parameters misses the other locations.

Nested resources need special care. A request such as `/project/7/task/19` names two objects. The application must confirm that the caller belongs to project 7 and that task 19 belongs to that project. Checking only the task record can be bypassed with a mismatched pair.

Bulk endpoints are another blind spot. A request that exports a list of identifiers must check every one. A single unchecked value can leak data. The safest approach applies the owner filter in the query itself, so unauthorised rows never appear.

## Detection strategy

Start by enumerating every endpoint that accepts an identifier. Then use two accounts and cross every identifier with both users. Cover read, update, delete, and list actions. Record the status codes and response bodies. A 200 with foreign data confirms the flaw.

Include a test with a random identifier to prove that authorization does not rely on obscurity. Include a test with a mismatched parent and child to cover nested resources. Add these checks to continuous integration so new routes are covered automatically.

## Common mistakes and misconceptions

- Using sequential identifiers and assuming nobody will change them.
- Believing a UUID removes the need for an ownership check.
- Checking ownership only in the read handler and forgetting delete.
- Trusting a `userId` field in the request body.
- Checking the parent object but not the child.
- Returning a distinct error that confirms the object exists.

## Defence in depth checklist

1. Scope every object query to the authenticated owner.
2. Use a shared helper that adds the filter automatically.
3. Use random identifiers to reduce casual enumeration.
4. Check nested objects at each level.
5. Apply the same rule to bulk and export endpoints.
6. Return a uniform not-found response.
7. Test with two accounts in continuous integration.
8. Log and alert on repeated access to foreign identifiers.

## Deployment and operational notes

A shared repository helper is the most reliable way to keep ownership filters consistent. Handlers call a finder that adds the owner condition automatically. A new route that uses the finder is protected without a separate decision.

Tests should enumerate every endpoint that accepts an identifier. Include read, update, delete, and list actions. Cross two dummy accounts and record status codes. Add nested and bulk cases, which are often missed.

A foreign identifier should return the same response as a missing one. A distinct error confirms that the object exists and helps an attacker map the system. Uniform denial is a simple improvement.

## Trade-offs and residual risk

Returning 404 instead of 403 hides existence but may complicate debugging. Log the real reason privately and keep the response uniform. Support teams can use the correlation identifier to look up details.

Universally unique identifiers slow enumeration but cost storage and complicate links. They are useful as a secondary measure. Never present them as the fix for a missing authorization check.

## Review checklist

1. Scope every object query to the owner.
2. Use a shared finder helper.
3. Check nested objects at each level.
4. Apply the rule to bulk and export endpoints.
5. Ignore client-supplied owner fields.
6. Return uniform not-found responses.
7. Test with two accounts in continuous integration.
8. Alert on repeated foreign identifier access.

## Deployment and operational notes

Build ownership into the data access layer rather than each handler. A finder that always adds the owner condition makes the secure path the easy path. New developers then follow the pattern without a separate decision.

Tests should cover the whole lifecycle of an object. Create, read, update, delete, and export each need a cross-user check. A handler that is missed in one method becomes a finding later.

Uniform denial avoids confirming existence. Return the same response for a foreign object and a missing object. Log the true reason privately with a correlation identifier.

## Trade-offs and residual risk

A shared owner filter can complicate legitimate cross-user features such as sharing. Add a separate, explicit sharing model with its own authorization rather than weakening the base filter. Record sharing decisions in the same way as permissions.

Random identifiers reduce casual scanning but cost storage and complicate links. Use them as a secondary measure only. The ownership check remains the control.

## Worked observation

In a lab, compare two versions of the same endpoint. The first queries by identifier alone; the second adds the owner. Send a foreign identifier to both. The first returns data and the second returns not found. This single observation captures the whole vulnerability and its fix.

## Review checklist

1. Use an owner-scoped finder everywhere.
2. Cover all methods and bulk endpoints.
3. Check nested objects at each level.
4. Ignore client-supplied owner fields.
5. Return uniform not-found responses.
6. Test with two accounts in continuous integration.
7. Alert on repeated foreign identifier access.

## Final operational reminder

Keep the owner condition in one shared finder and require every handler to use it. A new endpoint that bypasses the helper is the most likely source of a future finding. Add a test that enumerates routes and asserts they use the scoped data path.

## Final note

Add a route enumeration check to the release suite. It should list every path that accepts an identifier and assert that each one calls the scoped finder. This catches new handlers that bypass the shared helper.

## Final verification note

Run the cross-user sweep once more after the final code freeze. Include every endpoint that accepts an identifier, and confirm that a foreign value returns the same response as a missing one. Keep the script in the repository so the next change can be checked with the same method.

## References

- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Access control vulnerabilities](https://portswigger.net/web-security/access-control) — PortSwigger. Accessed 2026-11-26.
- [Django QuerySet documentation](https://docs.djangoproject.com/en/5.2/ref/models/querysets/) — Django Software Foundation. 2025. Accessed 2026-11-26.
- [Sequelize querying documentation](https://sequelize.org/docs/v6/core-concepts/model-querying-finders/) — Sequelize project. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
