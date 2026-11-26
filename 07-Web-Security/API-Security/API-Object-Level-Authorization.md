---
title: API Object-Level Authorization
aliases:
  - Object Level Authorization
  - BOLA in APIs
tags:
  - web-security
  - api
  - authorization
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Object-Level Authorization

> [!info]+ Key idea
>
> Object-level authorization checks whether the caller may access a specific object. An API that verifies identity but not ownership lets an attacker change an identifier and read or modify another user's record. This is the number one risk in the OWASP API Security Top 10 2023 and one of the most exploited API flaws.

## 1. Fundamentals: objects and identifiers

An object is a specific instance of a resource. A user record, an order, a document, and a payment are objects. An identifier names one object. REST APIs place identifiers in paths such as `/orders/42` or in bodies. The identifier is supplied by the client and is therefore untrusted.

Object-level authorization asks a simple question. Does this authenticated caller have the right to access this object? A token that proves the caller is Alice does not answer the question. The server must know that order 42 belongs to Alice.

When the check is missing, an attacker changes the identifier and receives another user's data. This is broken object level authorization (BOLA). At the web application layer the same flaw is called insecure direct object reference (IDOR), covered in [[IDOR]]. The API version is often more severe because APIs return structured objects and are called by scripts.

> [!note]+ Terminology
>
> An object is a specific resource instance. An identifier is a value that names an object. Ownership is the relationship between a caller and an object. BOLA means Broken Object Level Authorization. IDOR means Insecure Direct Object Reference. A direct object reference is a client-supplied identifier that names a server object. Horizontal escalation means accessing another user's object at the same privilege level.

### 1.1 Why it is the top API risk

The OWASP API Security Top 10 2023 ranks Broken Object Level Authorization at API1. The reason is practical. APIs expose identifiers by design. Developers often assume that a valid token is enough. Automated attackers can enumerate thousands of identifiers quickly. A single missing check exposes data across every user.

The note [[API1-2023-Broken-Object-Level-Authorization]] explains the category in the context of the full Top 10. This note explains how to recognise and prevent the flaw in REST endpoints.

### 1.2 Horizontal and vertical dimensions

Horizontal escalation means accessing a peer's object, such as another user's order. Vertical escalation means accessing an object reserved for a higher role, such as an administrative report. Both require object-level checks, but vertical cases also involve function-level authorization, covered in [[API-Function-Level-Authorization]].

## 2. Architecture and technical internals

### 2.1 The required decision

```mermaid
flowchart TD
  A["Request with object identifier"] --> B["Verify token and identity"]
  B --> C["Load object from database"]
  C --> D{"Object exists?"}
  D -- "No" --> E["Return 404"]
  D -- "Yes" --> F{"Caller owns or may access object?"}
  F -- "No" --> E
  F -- "Yes" --> G["Return or modify object"]
```

The figure shows that the ownership check happens after loading the object and before returning it. Returning 404 for both a missing object and a forbidden object avoids revealing whether the identifier exists. A common error is to return 403 for a forbidden object, which confirms that the object exists.

### 2.2 Three layers of defence

A strong implementation uses three layers.

1. Query filtering. The database query includes the owner condition, so a list or lookup returns only owned rows.
2. Object check. A detail handler verifies the specific object before returning it.
3. Central policy. A shared helper or permission class applies the same rule everywhere.

Using only one layer leaves gaps. A query filter protects lists but not a direct detail lookup. An object check in one handler may be forgotten in another. A central policy reduces inconsistency. The note [[REST-API-Authorization]] explains the broader model.

### 2.3 Identifier design

Sequential integers make enumeration easy. Random identifiers such as UUID version 4 values are harder to guess but are not authorization. If a UUID leaks through a log, a shared link, or a response, an attacker can use it. The server must still check ownership. Treat obscurity as a small extra layer, never as the main control.

### 2.4 Nested objects

A path such as `/users/42/orders/7` names both a parent and a child. The server must check that the caller owns the parent and that the child belongs to the parent. A common flaw is to check the parent but fetch the child by its own identifier without verifying the relationship. The note [[API-Endpoints-and-Resources]] explains nested resource design.

## 3. Security analysis

### 3.1 Attack surface

The object-level surface includes:

- Every identifier in a path, query, or body.
- List endpoints that accept a filter for owner or tenant.
- Detail endpoints for read, update, and delete.
- Nested resources with parent and child identifiers.
- Batch endpoints that accept many identifiers.
- Export and download endpoints.

An attacker collects one valid identifier, then increments or varies it. A response that changes indicates a missing check. The note [[BOLA-Testing]] explains the lab procedure.

### 3.2 Root causes

Object-level failures come from four causes.

1. The handler checks authentication but not ownership.
2. The query omits the owner condition.
3. The server trusts a client parameter for owner or tenant.
4. A new endpoint is added without the standard check.

The fixes are explicit ownership checks in every handler, owner conditions in every query, identity from verified tokens, and a central policy that new endpoints must call.

> [!warning]+ Common mistake
>
> A frequent mistake is to fix the detail endpoint and forget the update and delete endpoints. An attacker who can read only their own order may still be able to delete another user's order. Apply the same check to every operation on the object.

### 3.3 Impact

A successful object-level attack exposes private records, allows modification of another user's data, and can cause financial loss. Because APIs often return complete objects, one request may leak many fields. When the object is an administrative record, the flaw becomes vertical escalation.

### 3.4 Detection and prevention

Detection includes logging access to objects with caller and owner identifiers, alerting on many requests with varying identifiers, and monitoring 404 rates. Prevention follows these steps.

1. Deny by default when ownership cannot be established.
2. Filter queries by verified owner or tenant.
3. Check each object before read, update, or delete.
4. Verify nested relationships.
5. Use a shared helper or permission class.
6. Apply fixes to every version.
7. Add tests with two accounts as described in [[API-Authorization-Testing]].

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure object access in FastAPI and the secure version

```python
# INSECURE: any authenticated caller can read any document
@app.get('/documents/{doc_id}')
def get_document(doc_id: int, user=Depends(require_user)):
    return fetch_document(doc_id)
```

The handler authenticates but does not check ownership. The secure version uses a shared helper.

```python
# SECURE: shared ownership check
from fastapi import HTTPException

def owned_document(doc_id, user):
    doc = fetch_document(doc_id)
    if doc is None or doc.owner_id != user.id:
        raise HTTPException(status_code=404, detail='not found')
    return doc

@app.get('/documents/{doc_id}')
def get_document_secure(doc_id: int, user=Depends(require_user)):
    return owned_document(doc_id, user)

@app.put('/documents/{doc_id}')
def update_document_secure(doc_id: int, data: DocumentUpdate, user=Depends(require_user)):
    doc = owned_document(doc_id, user)
    return save_document(doc, data)

@app.delete('/documents/{doc_id}')
def delete_document_secure(doc_id: int, user=Depends(require_user)):
    doc = owned_document(doc_id, user)
    return remove_document(doc)
```

The helper is used by read, update, and delete. A common error is to apply it to only one operation. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. Illustrative response for a forbidden object is status 404 with `{"detail":"not found"}`. This output is not captured evidence.

### 4.2 Django REST Framework object permissions

```python
from rest_framework.permissions import BasePermission
from rest_framework.viewsets import ModelViewSet

class IsOwner(BasePermission):
    def has_object_permission(self, request, view, obj):
        return obj.owner_id == request.user.id

class DocumentViewSet(ModelViewSet):
    serializer_class = DocumentSerializer
    permission_classes = [IsOwner]

    def get_queryset(self):
        return Document.objects.filter(owner=self.request.user)
```

The permission checks the object and the queryset filters the list. Django REST Framework calls `has_object_permission` only for detail views, so the queryset is essential for list views. A common error is to define the permission but leave the queryset as `Document.objects.all()`.

### 4.3 Express.js ownership middleware

```javascript
async function requireOwnedDocument(req, res, next) {
  const doc = await fetchDocument(req.params.id);
  if (!doc || doc.ownerId !== req.user.id) {
    return res.status(404).json({ error: 'not found' });
  }
  req.document = doc;
  next();
}

app.get('/documents/:id', requireUser, requireOwnedDocument, (req, res) => {
  res.json(req.document);
});

app.delete('/documents/:id', requireUser, requireOwnedDocument, async (req, res) => {
  await removeDocument(req.document.id);
  res.status(204).end();
});
```

The middleware loads the document and checks ownership, then attaches it to the request. Both handlers use the same middleware. An insecure alternative fetches the document directly in each handler without a check. Install with `npm install express`. Illustrative output for a forbidden delete is status 404. This output is not captured evidence.

## 5. Advanced topics

### 5.1 Object-level checks in microservices

When an object is assembled from several services, each service must enforce its part. A gateway cannot check ownership of a record it does not understand. The note [[Service-to-Service-Authorization]] explains how services pass verified identity. A signed internal token can carry the caller identity, but each service still checks its own data.

### 5.2 Caching and object checks

A cached response must not bypass the ownership check. If a cache key contains only the object identifier, one user's response may be served to another. Include the identity in the cache key or disable caching for private objects. The note [[HTTP-Caching-and-Conditional-Requests]] explains caching rules.

### 5.3 Batch endpoints

An endpoint that accepts an array of identifiers must check each object. A secure implementation iterates the list and returns partial results only for objects the caller owns. It should not reveal which identifiers were denied. The note [[API-Request-Limits]] explains why batch size also needs a limit.

### 5.4 Research and current practice

Researchers find object-level flaws by replaying requests with identifiers from another account. Automated tools compare responses for two users. The note [[BOLA-Testing]] describes a local procedure. Because the flaw is a logic error, scanners that look only for injection patterns miss it. Manual or scripted authorization testing is required.

> [!important]+ Key takeaway
>
> Object-level authorization checks ownership on every object access. A valid token proves identity, not ownership. Filter queries by verified owner, check each object for read, update, and delete, verify nested relationships, and use a shared helper so no endpoint forgets. Return 404 for forbidden objects and test with two accounts.

## 6. Summary

Object-level authorization is the top API Security Top 10 2023 risk. It fails when an API authenticates a caller but does not check whether that caller owns the requested object. Attackers change identifiers to reach other users' data. The defence combines query filtering, per-object checks, and a central policy applied to every operation and version. FastAPI, Django REST Framework, and Express.js examples show shared ownership checks.

## 7. Writing an object-level test

A reliable test creates two users in a local environment. User A creates an object and records its identifier. User B, with a valid token, calls every endpoint that accepts that identifier. Read, update, delete, and nested operations must all return a denial without revealing the object. Repeat with an identifier that does not exist and confirm the response is the same.

Record results in a table with a row for each endpoint and each operation. Any response that contains user A's data is a finding. Add the test to the continuous integration pipeline so that future endpoints are covered automatically. The note [[BOLA-Testing]] provides a step-by-step lab procedure.

## 7. Extended analysis: object checks in complex systems

Simple object checks are straightforward. Complex systems create situations where the check is easy to misplace. This section examines four such situations and the rule that resolves each one.

The first situation is a flat endpoint that accepts a global identifier. A service may expose `/documents/{id}` without a parent path. The server must load the document, discover its owner, and compare with the authenticated caller. There is no early signal from the path. A common error is to check that the user is authenticated and assume that is enough. The shared helper pattern in the implementation section solves this.

The second situation is a nested endpoint. A path such as `/projects/{projectId}/documents/{docId}` names two objects. The server must verify that the project belongs to the caller and that the document belongs to that project. Checking only the document's owner may miss a case where a document was reassigned. The rule is to verify every relationship in the path. The note [[API-Endpoints-and-Resources]] explains how hierarchy design affects this.

The third situation is a search or list endpoint with a filter. A query parameter that names an owner or tenant must not be trusted for scope. The rule is to intersect the filter with the caller's permitted scope. If the caller asks for another owner, the result is empty or the request is denied. The note [[Multi-Tenant-Isolation-Failures]] explains the pattern.

The fourth situation is a reference in a body. A request to create a task may include a `project_id`. The server must verify that the caller owns that project before creating the task. Otherwise an attacker can attach objects to another tenant's resources. A common error is validating that the identifier exists but not that the caller may use it. Existence is not authorization.

| Situation | Check required | Common error |
|---|---|---|
| Flat detail path | Load object and compare owner | Authentication only |
| Nested path | Verify parent and child relationship | Checking only the child |
| List with filter | Intersect filter with caller scope | Trusting the filter value |
| Reference in body | Verify the referenced object is usable | Checking existence only |

```mermaid
flowchart TD
  A["Request with identifier"] --> B["Verify identity from token"]
  B --> C["Load referenced object"]
  C --> D["Compare owner or relationship"]
  D --> E{"Allowed?"}
  E -- "No" --> F["Return 404 without detail"]
  E -- "Yes" --> G["Perform action"]
```

The figure applies to all four situations. The difference is only where the referenced object comes from. A shared policy function that takes an object and a user reduces duplication. Every handler calls it before reading or changing data.

Caching deserves a final warning. A response cached under a key that contains only the object identifier can be served to the wrong user. Include the identity in the cache key or disable caching for private objects. The note [[HTTP-Caching-and-Conditional-Requests]] explains cache semantics.

Detection comes from logs. Record the caller, the object identifier, and the decision. A client that varies the identifier rapidly is enumerating. The note [[BOLA-Testing]] explains how to generate this pattern in a lab and confirm that the server denies it.

## 8. Final note on consistency

Object-level checks fail at scale because they are duplicated. A new handler added during a sprint may call the database directly and skip the shared helper. A route inventory plus a scripted two-account test catches this. The script creates an object as user A and calls every identifier-bearing endpoint as user B. Any response containing user A's data is a finding. The note [[BOLA-Testing]] gives a step-by-step procedure.

A second operational point is the response for a denied request. Returning 404 for both a missing object and a forbidden object avoids revealing existence. The server must still perform the check before returning that response. A shortcut that returns 404 without checking does not protect anything and creates a false sense of security.

The final point is that identifiers are not secrets. A random identifier reduces casual enumeration but leaks through links, logs, and responses. Authorization must stand on its own. A team that relies on identifier secrecy will fail when one identifier becomes public.

## Closing analysis

Object-level authorization is a simple question asked in many places. Does this caller own or have access to this object? The question must be asked before every read, update, delete, and reference. A check that protects only the detail endpoint leaves the update and delete endpoints open. A check that protects the object but not the nested relationship leaves a path through the parent.

A final review uses two accounts and a route inventory. User A creates an object. User B calls every endpoint that accepts its identifier. Every response must be a denial without revealing the object. The same test repeats for a missing identifier to confirm that the responses are indistinguishable. The note [[BOLA-Testing]] gives the lab procedure.

Operationally, log the caller, the object, and the decision. A client that varies identifiers rapidly is enumerating. This signal is invisible if only successful requests are logged. The note [[API-Logging]] explains the fields. Because this flaw is the top API risk in the OWASP API Security Top 10 2023, a dedicated test for it belongs in every release pipeline.

## Final deep dive: side channels in object access

Object-level authorization can fail even when a check exists. A side channel is a difference in behaviour that reveals information without returning the object. Response status is the most obvious. A server that returns 403 for a forbidden object and 404 for a missing object confirms that the object exists. A uniform 404 removes that signal. Timing is another. A lookup that runs a full query for an owned object but returns immediately for a forbidden one lets an attacker distinguish the cases by latency.

Error detail is a third side channel. A validation message that names a field of another user's object reveals structure. A log identifier that changes between the two cases can be observed if it is returned to the client. A response header that reports a different duration is a fourth channel. A careful implementation makes the denial path as similar as possible to the missing path, while still performing the real check internally.

Pagination metadata is a subtle channel. A list endpoint that reports a total count scoped to all objects rather than owned objects leaks the size of another user's collection. A filter that returns an empty list for a denied owner is indistinguishable from a filter with no matches, which is desirable. The note [[Pagination-Filtering-Sorting]] explains how to scope metadata.

A fourth category is write side channels. An update request to a forbidden object may return a generic error, but a subsequent read of the caller's own object may show that nothing changed. That is the correct behaviour. An insecure implementation may partially apply the change before the authorization check and then return an error. The stored state then reveals that the object existed. A secure handler checks authorization before any mutation.

The test for side channels compares responses for three cases: a missing object, a forbidden object, and an owned object. Status codes, bodies, and headers for the first two should be identical. Timing should be close, though exact equality is hard to guarantee. A difference in duration large enough to measure reliably is a finding. The note [[BOLA-Testing]] explains how to collect the evidence in a local lab.

Detection complements testing. Log the caller, the object identifier, and the decision for every access. A client that varies an identifier across many values is enumerating regardless of whether each response is a denial. The note [[API-Logging]] explains which fields support this signal. Because this flaw is ranked first in the OWASP API Security Top 10 2023, it deserves dedicated monitoring.

## References

- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/2023/en/1-broken-object-level-authorization/) - OWASP. 2023. Accessed 2026-11-26.
- [OWASP Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) - Django Software Foundation. Accessed 2026-11-26.
- [FastAPI dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/) - FastAPI project. Accessed 2026-11-26.
- [Express.js middleware documentation](https://expressjs.com/en/guide/using-middleware.html) - Express.js project. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Testing for Insecure Direct Object References](https://owasp.org/www-project-web-security-testing-guide/) - OWASP. Accessed 2026-11-26.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) - MITRE. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) - OWASP. 2023. Accessed 2026-11-26.
