---
title: REST API Authorization
aliases:
  - REST Authorization
  - API Authorization
tags:
  - web-security
  - api
  - authorization
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# REST API Authorization

> [!info]+ Key idea
>
> REST API authorization decides whether an authenticated caller may perform a specific action on a specific resource. A valid token proves identity, not permission. Authorization must be checked on every request for the object, the function, and the property. Missing checks are the most common and most serious API security flaw.

## 1. Fundamentals: authorization after authentication

Authentication answers who the caller is. Authorization answers what the caller may do. These are separate decisions, and both must happen on every request. A user who is logged in is not automatically allowed to read every record or call every function.

Consider an order API. Alice logs in and receives a valid token. She requests `/orders/42`, which belongs to Bob. The server verifies her token, so authentication succeeds. Authorization then asks whether Alice may read order 42. The answer is no. Without that check, the API leaks Bob's order.

Authorization in REST has three dimensions.

1. Object level: may the caller access this specific object?
2. Function level: may the caller perform this operation at all?
3. Property level: may the caller read or change this field?

The three dimensions are covered in dedicated notes: [[API-Object-Level-Authorization]], [[API-Function-Level-Authorization]], and [[API-Property-Level-Authorization]]. This note gives the common model.

> [!note]+ Terminology
>
> Authorization is the decision to allow or deny an action. An object is a specific resource instance. A function is an operation such as creating a user. A property is a field on an object. A role is a named set of permissions. A permission is a specific allowed action. A policy is a rule that maps identity and context to a decision. Least privilege means granting only the permissions needed for a task.

### 1.1 Why authorization is the top API risk

The OWASP API Security Top 10 2023 ranks Broken Object Level Authorization at API1, Broken Object Property Level Authorization at API3, and Broken Function Level Authorization at API5. Three of the top five risks are authorization failures. This reflects how often APIs expose identifiers and let attackers change them.

The web application equivalent is covered in [[Broken-Access-Control-Web]] and [[IDOR]] in the common vulnerabilities chapter. The API version is more dangerous because APIs often return complete objects and are called directly by scripts.

### 1.2 Interface hiding is not authorization

A common mistake is to hide an administrative button in the user interface and assume the endpoint is protected. An attacker does not use the interface. They call the endpoint directly. Every endpoint must enforce its own authorization on the server. The note [[API-Function-Level-Authorization]] explains this in detail.

## 2. Architecture and technical internals

### 2.1 The authorization decision

A secure server builds a decision from trusted inputs.

```mermaid
flowchart TD
  A["Verified identity from token"] --> B["Requested operation"]
  C["Object identifier from path"] --> D["Load object from database"]
  B --> E["Policy evaluation"]
  D --> E
  A --> E
  E --> F{"Allowed?"}
  F -- "Yes" --> G["Perform action"]
  F -- "No" --> H["Return 403 or 404"]
```

The figure shows that the identity comes from the verified token, not from the request. The object is loaded from the database. The policy combines identity, operation, and object to reach a decision. A common error is to skip the policy step and use only the identity.

### 2.2 Centralised policy versus scattered checks

Scattered checks appear in each handler. They are easy to forget on a new endpoint. Centralised policy puts the rule in one place that all handlers call. Django REST Framework permissions and FastAPI dependencies are examples. Express.js middleware can serve the same role.

A good pattern is to combine three layers.

1. A query filter that limits results to objects the caller owns.
2. An object check on the specific instance for detail operations.
3. A function check on the operation for privileged actions.

The query filter stops enumeration at the list endpoint. The object check protects the detail endpoint. The function check protects administrative operations. Using only one layer leaves a gap.

### 2.3 Deny by default

A secure policy denies access unless a rule explicitly allows it. This is deny by default. An allow-by-default system grants access whenever no rule matches, which means a forgotten rule becomes a vulnerability. Express every required permission as an explicit rule and test that an ordinary user is denied.

### 2.4 Status codes and information leakage

A denied request returns 403 Forbidden or 404 Not Found. Returning 404 for a forbidden object avoids revealing whether the object exists. This is useful when object identifiers are sensitive. The server must still perform the authorization check internally. Returning 404 without a check does not protect data. The note [[API-Error-Handling]] explains the trade-off.

## 3. Security analysis

### 3.1 Attack surface

The authorization surface includes:

- Every object identifier in a path or body.
- Every list endpoint that filters results.
- Every administrative or privileged function.
- Every field that can be read or written.
- Nested resources that reference a parent object.
- Batch operations that accept many identifiers at once.

An attacker changes one identifier at a time and observes whether data changes. This is called insecure direct object reference at the web layer and broken object level authorization at the API layer. The note [[BOLA-Testing]] explains how to test it in a lab.

### 3.2 Root causes

Authorization failures come from four causes.

1. The developer checks that the caller is logged in but not that they own the object.
2. The developer trusts a client parameter for tenant or owner scope.
3. The developer protects an endpoint only in the user interface.
4. The developer applies a fix to one version but not to older versions.

The fixes are explicit object checks, identity from verified tokens, server-side function checks on every route, and consistent fixes across versions.

> [!warning]+ Common mistake
>
> A frequent mistake is to filter a list by owner but skip the check on the detail endpoint. An attacker calls `/orders/99` directly and reads another user's order. Test list and detail endpoints separately. A filter on one does not protect the other.

### 3.3 Impact

Authorization flaws expose private data, allow modification of other users' records, and enable privilege escalation. Because APIs return structured objects, one request can expose many fields. The note [[API1-2023-Broken-Object-Level-Authorization]] explains the impact in detail.

### 3.4 Detection and prevention

Detection includes logging all authorization decisions, alerting on many denied requests with changing identifiers, and monitoring calls to privileged functions by ordinary accounts. Prevention follows these steps.

1. Deny by default and allow explicitly.
2. Filter queries by owner or tenant from verified identity.
3. Check each object before returning or changing it.
4. Check each function against a role or permission.
5. Check each sensitive property separately.
6. Apply fixes to every live API version.
7. Add automated authorization tests for every endpoint.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Insecure authorization in FastAPI and the secure version

```python
# INSECURE: authentication only, no ownership check
from fastapi import FastAPI, Depends

app = FastAPI()

@app.get('/orders/{order_id}')
def get_order(order_id: int, user=Depends(require_user)):
    return lookup_order(order_id)
```

This handler verifies that the caller is logged in but returns any order. The secure version checks ownership and uses the same check on the list endpoint.

```python
# SECURE: object check plus query filter
from fastapi import FastAPI, Depends, HTTPException

app = FastAPI()

def owned_order(order_id, user):
    order = lookup_order(order_id)
    if order is None or order.owner_id != user.id:
        raise HTTPException(status_code=404, detail='not found')
    return order

@app.get('/orders/{order_id}')
def get_order_secure(order_id: int, user=Depends(require_user)):
    return owned_order(order_id, user)

@app.get('/orders')
def list_orders_secure(user=Depends(require_user)):
    return query_orders(owner_id=user.id)
```

The helper `owned_order` centralises the object check. The list endpoint filters by the authenticated user. Both return 404 for objects the caller does not own. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`.

### 4.2 Django REST Framework permissions and queryset

```python
from rest_framework.permissions import BasePermission
from rest_framework.viewsets import ModelViewSet

class IsOwner(BasePermission):
    def has_permission(self, request, view):
        return request.user.is_authenticated

    def has_object_permission(self, request, view, obj):
        return obj.owner_id == request.user.id

class OrderViewSet(ModelViewSet):
    serializer_class = OrderSerializer
    permission_classes = [IsOwner]

    def get_queryset(self):
        return Order.objects.filter(owner=self.request.user)
```

This example implements all three layers. The permission class checks authentication for all actions and ownership for objects. The queryset filters the list. An insecure alternative uses `AllowAny` or a queryset of all orders. A common error is to define only `has_object_permission` and leave the list exposed.

### 4.3 Express.js central policy middleware

```javascript
function authorize(action) {
  return (req, res, next) => {
    if (!req.user) return res.status(401).json({ error: 'unauthorized' });
    const allowed = req.user.permissions.includes(action);
    if (!allowed) return res.status(403).json({ error: 'forbidden' });
    next();
  };
}

app.get('/orders/:id', requireUser, authorize('order:read'), async (req, res) => {
  const order = await fetchOrder(req.params.id);
  if (!order || order.ownerId !== req.user.id) {
    return res.status(404).json({ error: 'not found' });
  }
  res.json(order);
});
```

The `authorize` middleware checks a permission from the verified user object. The handler then checks object ownership. An insecure alternative omits both checks and returns any order. Install with `npm install express`. Illustrative response for a forbidden action is a 403 with `{"error":"forbidden"}`. This output is not captured evidence.

## 5. Advanced topics

### 5.1 Policy engines and attribute-based access control

Large systems use a policy engine with a declarative language. A policy can consider the user role, the object owner, the time, and the request context. This is attribute-based access control. The benefit is consistent decisions across services. The cost is a new component and a policy language to learn. The note [[Service-to-Service-Authorization]] explains how policies travel between services.

### 5.2 Multi-tenant isolation

A multi-tenant API must ensure that data from one organisation never appears to another. Bind tenant scope to the token, not to a query parameter. Include the tenant condition in every database query. The note [[Multi-Tenant-Isolation-Failures]] explains the pattern. A single missing tenant filter can expose an entire organisation.

### 5.3 Authorization in GraphQL

GraphQL resolvers must authorize each field, because a client can request nested fields that a top-level check does not cover. The note [[GraphQL-Authorization]] explains the model. A gateway cannot easily authorize fields because it does not understand the query semantics. Field-level checks belong in resolvers.

### 5.4 Research and current practice

Research on API authorization shows that automated testing finds many flaws that manual review misses. A tester logs in as two users and replays each request with the other user's identifiers. Any response that differs reveals a missing check. The note [[API-Authorization-Testing]] describes the method. The OWASP API Security Top 10 2023 devotes three categories to authorization, which shows its importance.

> [!important]+ Key takeaway
>
> Authorization is a separate decision from authentication. Deny by default. Check the object, the function, and the property on every request. Use verified identity for owner and tenant scope. Filter queries at the database, check instances in handlers, and guard privileged functions with explicit permissions. Apply fixes to every version and test with two user accounts.

## 6. Summary

REST API authorization decides whether an authenticated caller may perform an action on a resource. It has three dimensions: object, function, and property. Missing checks are the most serious API risk and occupy three of the top five categories in the OWASP API Security Top 10 2023. Secure design denies by default, filters queries by verified owner, checks each object, guards privileged functions, and checks sensitive fields. FastAPI, Django REST Framework, and Express.js examples show the layers working together.

## 7. Testing authorization systematically

A reliable test plan uses two accounts with different permissions. For each endpoint, call it as user A with an object owned by user B and expect a denial. Then call privileged endpoints as a normal user and expect 403. Then try to set a protected field such as `role` and expect it to be ignored or rejected. Repeat for every deployed version.

Record the results in a table with columns for endpoint, action, expected result, and observed result. Any cell where observed differs from expected is a finding. The note [[BOLA-Testing]] gives a step-by-step procedure in a local lab. Automated tests should run on every change so that a new endpoint cannot be merged without authorization checks.

## 8. Extended analysis: building an authorization matrix

An authorization matrix is the most useful artefact in an API security review. It lists every operation and states who may perform it. Without it, checks are scattered and gaps are invisible. Building the matrix forces the team to answer questions that code often leaves implicit.

Start with rows for operations rather than paths. An operation is a meaningful action such as reading an order, updating an order, deleting an order, or exporting all orders. Multiple paths may implement the same operation. For each row, list the required authentication, the required permission, the object ownership rule, and the field restrictions. A row with an empty cell is a candidate finding.

| Operation | Auth | Permission | Object rule | Field rule |
|---|---|---|---|---|
| List own orders | Required | order:read | Filter by owner id | Public response model |
| Read one order | Required | order:read | Owner must match | Public response model |
| Update one order | Required | order:write | Owner must match | Writable fields only |
| Delete one order | Required | order:delete | Owner must match | Not applicable |
| Export all orders | Required | order:export | None, admin only | Admin response model |

This illustrative matrix shows how the four decisions differ by operation. The export row has no object rule because it operates globally, but it has a strict permission. The update row has a field rule that prevents a client from changing the owner. The note [[API-Function-Level-Authorization]] explains why the permission column matters, and [[API-Property-Level-Authorization]] explains the field column.

The matrix becomes a test plan. For each row, call the operation as an unauthenticated client, as an authenticated owner, as an authenticated non-owner, and as an administrator. Record the expected and observed status. A mismatch is a finding. A test that skips the non-owner case will miss the most common API flaw. The note [[BOLA-Testing]] describes a local procedure.

```bash
for role in none owner other admin; do
  echo "$role"
  curl -s -o /dev/null -w "%{http_code}\n" -H "Authorization: Bearer token-$role" http://127.0.0.1:8000/orders/42
done
```

This loop sends the same request with four different token values against a local service. The tokens are placeholders and will produce different behaviour only if the test server implements those roles. The `-o /dev/null` flag discards the body and `-w` prints the status. Illustrative outcomes are 401, 200, 404, and 200. This output is not captured evidence. Verify against the running service.

The matrix also reveals inconsistencies. If two operations share the same permission but have different object rules, the reason should be documented. If the same object is returned by two endpoints with different field rules, one of them is likely wrong. A single serializer per object removes the inconsistency. The note [[API-Output-Filtering]] explains how to enforce it.

Keep the matrix under version control and update it in the same change as the code. An operation added without a matrix row should fail review. This discipline is simple and prevents the drift that attackers exploit.

## 9. Final note on consistency

The most common authorization gap is not a broken check. It is a missing one on an endpoint that was added later. A shared policy helper reduces the chance but cannot help a handler that never calls it. A route inventory plus a test that exercises each operation as a non-owner is the reliable control. Keep the matrix and the tests in the same repository so they change together.

Authorization decisions should also be logged. A denial is more useful as a signal than a success. The note [[API-Logging]] explains which fields to record. A sudden rise in denials from one identity often precedes a successful attack, because an attacker probes before exploiting.

## Closing analysis

Authorization is the decision that an API gets wrong most often. The reason is not ignorance of the concept. It is the number of places where the decision must be made. An object check, a function check, and a property check are three separate decisions, and each appears on many endpoints. A design that centralises these decisions in shared helpers reduces the count but does not eliminate the need to call them.

A final review asks four questions of every operation. Who is the caller, from a verified source? Which object is involved, and is it owned by the caller? Which function is being invoked, and is it permitted? Which fields are read or written, and are they allowed? A blank answer is a finding. An answer that depends on a client-supplied header is also a finding.

The operational side matters just as much. Log each decision with the caller and the endpoint. Alert on denials that vary an identifier or target privileged functions. The note [[API-Logging]] explains the fields. A service that logs only successful requests cannot detect authorization probing, which is usually the first stage of an attack.

## Final deep dive: common authorization mistakes

A review of real API failures shows a small set of repeated mistakes. The first is treating authentication as authorization. A developer verifies the token and considers the request trusted. Every identifier then becomes accessible. The second mistake is trusting a parameter for scope. A `tenant_id` in the query string is treated as the tenant to query instead of a value to compare against the token. The third mistake is applying a check in one handler but not in the others that operate on the same object.

A fourth mistake is confusing existence with permission. A handler may check that an object exists and assume that this makes it safe to return. Existence is a fact about the database. Permission is a fact about the caller. These are different questions and need different checks. A fifth mistake is returning detailed denials. A response that says "this object belongs to another user" confirms that the object exists. A generic 404 avoids that leak.

The fix for all five mistakes is disciplined structure. Derive identity from verified credentials. Build queries from that identity. Check objects through a shared helper. Check functions through a shared permission layer. Check fields through a shared serializer. Return uniform denials. Each shared component is small, but together they make the decision consistent across every endpoint.

Testing must use two accounts. A single account cannot reveal an ownership flaw because every object it accesses is its own. The second account supplies the negative case. For each endpoint, call it as user B with an object owned by user A. Record the status and the response fields. Repeat with a privileged function as a normal user. Repeat with a protected field in a write request. The note [[API-Authorization-Testing]] describes the whole procedure.

A final operational consideration is drift. A new endpoint added after the initial review may not call the shared helpers. A route inventory plus a test that iterates over it catches the gap. The test should be part of the build, not a one-time exercise. An endpoint that accepts an identifier but has no ownership check should fail the build. This automated gate is what keeps a correct design correct over time.

## References

- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) - OWASP. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/2023/en/1-broken-object-level-authorization/) - OWASP. 2023. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) - Django Software Foundation. Accessed 2026-11-26.
- [FastAPI dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/) - FastAPI project. Accessed 2026-11-26.
- [NIST Special Publication 800-162: Guide to Attribute Based Access Control](https://csrc.nist.gov/pubs/sp/800/162/final) - National Institute of Standards and Technology. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide: Testing Authorization](https://owasp.org/www-project-web-security-testing-guide/) - OWASP. Accessed 2026-11-26.
- [Express.js middleware documentation](https://expressjs.com/en/guide/using-middleware.html) - Express.js project. Accessed 2026-11-26.
