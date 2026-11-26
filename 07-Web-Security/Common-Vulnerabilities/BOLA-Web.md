---
title: Broken Object Level Authorization on the Web
aliases:
  - BOLA
  - Broken Object Level Authorization
tags:
  - web-security
  - api
  - access-control
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Broken Object Level Authorization on the Web

> [!info]+ Key idea
>
> Broken object level authorization (BOLA) means an application accepts a request for an object without checking that the caller may use that object. It is API1 in the OWASP API Security Top 10 2023 and the most common serious API flaw. The fix is an object-level authorization check on every endpoint that takes an object identifier.

## 1. Definition and purpose

BOLA is the API-focused name for a failure to check permissions on individual objects. An attacker replaces an object identifier in a request with one belonging to another user. If the server answers, authorization is broken.

The term appears as API1 in the OWASP API Security Top 10 2023. In the OWASP Top 10 2025, the same weakness is part of A01 Broken Access Control. [[IDOR]] covers the older web term. [[Broken-Access-Control-Web]] covers the broad category.

> [!note]+ Object level versus function level
>
>Object level authorization asks whether the user may act on this specific record. Function level authorization asks whether the user may call this endpoint at all. Both are needed. See API5 Broken Function Level Authorization in the API Security Top 10 2023.

### Why BOLA is ranked first for APIs

APIs expose many object identifiers by design. A client needs an identifier to display a record. Attackers can enumerate identifiers quickly, and requests from a valid token look ordinary. Automated scanners often miss the flaw because a single request is not obviously malicious. Only a cross-user test reveals it.

## 2. Fundamentals: the object authorization check

A secure object lookup has three parts.

1. Take the object identifier from the request.
2. Take the caller's identity from the verified token or session, never from the request body.
3. Query the object using both values, so a foreign object returns no row.

```mermaid
flowchart TD
  A["API request with object ID"] --> B["Verify token and extract user ID"]
  B --> C["Query object where ID and owner match"]
  C --> D{"Row found?"}
  D -->|No| E["Return 404"]
  D -->|Yes| F["Perform operation"]
  F --> G["Log user object and action"]
```

The diagram highlights that the user identifier comes from the token, not the request. If the request supplies `userId`, an attacker can change it. This is a related flaw called mass assignment, covered in [[Mass-Assignment]].

## 3. Technical internals: how BOLA appears in APIs

### REST paths

A path such as `/api/v1/users/42/documents/9` names two objects. The server must check both. Checking only the user in the path while ignoring the document allows a mismatch attack.

### Query parameters and bodies

Identifiers may appear in a query string, a JSON body, or a GraphQL variable. Every location needs the same check.

### HTTP methods

BOLA is not limited to `GET`. `PUT`, `PATCH`, `DELETE`, and `POST` actions on objects are equally exposed. Attackers often find write flaws more damaging because they can change data.

### Bulk and relationship endpoints

An endpoint that returns related objects, such as `/projects/7/members`, must confirm the caller belongs to project 7. A misplaced check on the member records alone may miss the parent.

### Identifier formats

Sequential integers are easy to enumerate. Random UUIDs slow enumeration but do not authorize. A leaked UUID in a shared link or a log is still enough.

### Caching

A response cache keyed only by object identifier can serve one user's data to another. Include the caller's identity in the cache key or avoid caching private responses.

## 4. Root cause and affected components

The root cause is treating authentication as sufficient. The API verifies the token, finds a valid user, and then queries objects by identifier alone. Authentication and object authorization are separate decisions.

Affected components:

- API controllers and route handlers.
- Data access layer queries lacking owner filters.
- Gateway policies that check only whether a token is present.
- GraphQL resolvers that fetch nodes by identifier. See [[GraphQL-Security-Issues]].
- Export, search, and reporting endpoints.
- Websocket message handlers that accept object identifiers. See [[WebSocket-Security-Issues]].

## 5. Prerequisites and impact

The attacker needs a valid token for any account and the ability to send crafted requests. They may need to learn object identifiers, which is easy with sequential values and possible with shared links for random ones.

Impact is unauthorized read, modification, or deletion of objects. In a financial application, that means another user's transactions. In a health application, it exposes sensitive records. In a multi-tenant platform, it crosses tenant boundaries and may cause a major breach.

## 6. Request and response flow

Illustrative vulnerable request:

```http
PATCH /api/v1/accounts/5501 HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer alice-lab-token
Content-Type: application/json

{"email": "attacker@example.test"}
```

If the server updates account 5501 using only the identifier, Bob's account is changed. Illustrative corrected query:

```sql
UPDATE accounts SET email = %s WHERE id = %s AND owner_id = %s;
```

The third bound value is the user identifier from the verified token. These examples use a lab host and dummy data.

## 7. Detection

Testing in an authorized lab:

1. Create two dummy accounts with objects.
2. Capture the identifier of a second account's object.
3. Call every endpoint that accepts the identifier: read, update, delete, export, and related lists.
4. Confirm denial in each case.
5. Try mismatched parent and child identifiers.
6. Repeat with a random object identifier to confirm authorization does not rely on obscurity.
7. Check cached responses by alternating users and confirming data does not leak.

Illustrative Python cross-user test:

```python
# Illustrative only. Local lab with two accounts.
import requests
a = {"Authorization": "Bearer alice-lab-token"}
for method in ("get", "patch", "delete"):
    r = getattr(requests, method)(
        "http://127.0.0.1:3000/api/v1/accounts/5502",
        headers=a, json={"email": "x@example.test"} if method == "patch" else None)
    print(method, r.status_code)
```

Expected results are `404` or `403` for all three. Values are illustrative lab data.

## 8. Prevention and mitigation

### Prevention

- Add object-level authorization to every endpoint that accepts an identifier.
- Put the owner or tenant condition in the database query.
- Centralize the check in a policy layer or repository helper.
- Derive the caller identity from the verified token.
- Validate nested and related objects at each level.
- Include identity in cache keys, or do not cache private responses.
- Write automated tests that use two users for every new endpoint.
- Log authorization denials with the object identifier and caller.

### Mitigation

Patch the query first, invalidate caches, review logs for cross-user access, and notify affected users. Rotate nothing unless tokens themselves were stolen; BOLA is an authorization flaw, not a token flaw.

## 9. Practical implementation

### Vulnerable Express.js API

```javascript
// VULNERABLE - lab demonstration only.
app.patch("/api/v1/accounts/:id", async (req, res) => {
  const account = await db.accounts.findByPk(req.params.id);
  await account.update(req.body);
  res.json(account);
});
```

The handler uses the identifier alone and applies every field from the request body.

### Corrected Express.js API

```javascript
// CORRECTED - owner-scoped update with an allowlist.
app.patch("/api/v1/accounts/:id", async (req, res) => {
  const account = await db.accounts.findOne({
    where: { id: req.params.id, ownerId: req.auth.userId }
  });
  if (!account) return res.status(404).json({ error: "not found" });
  const allowed = ["email", "displayName"];
  for (const key of allowed) {
    if (key in req.body) account[key] = req.body[key];
  }
  await account.save();
  res.json(account);
});
```

`req.auth.userId` comes from a verified token. The owner condition is in the query. The allowlist blocks privilege fields such as `role`. See [[Mass-Assignment]].

### Vulnerable Django REST Framework view

```python
# VULNERABLE - lab demonstration only.
from rest_framework.views import APIView
from rest_framework.response import Response

class AccountUpdate(APIView):
    def patch(self, request, account_id):
        account = Account.objects.get(pk=account_id)
        serializer = AccountSerializer(account, data=request.data, partial=True)
        serializer.is_valid(raise_exception=True)
        serializer.save()
        return Response(serializer.data)
```

### Corrected Django REST Framework view

```python
# CORRECTED - queryset scoped to the caller.
from rest_framework.generics import RetrieveUpdateDestroyAPIView
from rest_framework.permissions import IsAuthenticated

class AccountDetailView(RetrieveUpdateDestroyAPIView):
    serializer_class = AccountSerializer
    permission_classes = [IsAuthenticated]

    def get_queryset(self):
        return Account.objects.filter(owner=self.request.user)
```

`get_queryset` confines every operation, including delete, to objects owned by the caller. DRF enforces it for all actions on the view.

## 10. Testing method

1. Run a local API with two dummy accounts on `127.0.0.1`.
2. Obtain a token for user one.
3. Use user two's object identifier in read, update, and delete calls.
4. Confirm denial for each.
5. Try role fields in the body and confirm they are ignored.
6. Confirm a cached read from user one is never served to user two.
7. Add the same test to the continuous integration suite.

Illustrative command:

```bash
curl -s -o /dev/null -w "%{http_code}\n" -X PATCH \
  -H "Authorization: Bearer alice-lab-token" \
  -H "Content-Type: application/json" \
  -d '{"email":"x@example.test"}' \
  http://127.0.0.1:3000/api/v1/accounts/5502
```

Expect `404` or `403`. Do not test against any system you do not own.

## 11. Advanced considerations

BOLA in GraphQL requires resolver-level checks because the query shape is chosen by the client. A resolver that fetches a node by identifier must check ownership before returning fields. Nested fields may resolve other objects, so each resolver needs its own check. See [[GraphQL-Security-Issues]].

Microservice architectures multiply the problem. An edge gateway may authenticate a user but not know object ownership. The service that owns the data must enforce BOLA. Propagate a verified user identifier and scopes with each internal call.

Automated detection is improving but limited. Tools can fuzz identifiers across accounts if given two tokens. Build this into the test pipeline rather than relying on an annual scan.

> [!important]+ Key takeaway
>
>BOLA is a missing check, not a clever exploit. Verify the token, then scope the object query to that caller. Apply it to reads, writes, deletes, nested objects, and bulk endpoints. Test with two accounts for every new route.

## 12. Summary

BOLA is unauthorized action on an object, ranked API1 in the API Security Top 10 2023 and part of A01 in the Web Top 10 2025. The root cause is querying by identifier alone. Detect it by crossing two accounts across all identifier-accepting endpoints. Prevent it with owner-scoped queries, centralized policy, verified caller identity, and automated tests. Patch the data layer and caches during mitigation.

## Standards context

Broken Object Level Authorization is API1 in the OWASP API Security Top 10 2023. It is ranked first because APIs expose object identifiers by design and because requests from a valid token look legitimate. In the OWASP Top 10 2025 the same weakness is part of A01 Broken Access Control. [[IDOR]] describes the older web term for the same failure.

The API Security Top 10 also defines API5 Broken Function Level Authorization. That category concerns calling a privileged function rather than acting on another user's object. Both checks are required on a well-designed API. [[Horizontal-and-Vertical-Escalation]] in this section explains the two directions.

## Worked example in a local lab

A lab API exposes account records at `/api/v1/accounts/{id}`. A student uses an Alice token to patch a Bob account and change its email. The vulnerable handler finds the account by identifier and updates it. After the fix, the query includes `ownerId` from the verified token and the update returns 404.

The student then tries to add a `role` field to the request body. The corrected handler uses an allowlist of fields, so the role is ignored. This shows how BOLA and mass assignment often appear together.

Illustrative owner scope with an allowlist:

```javascript
// CORRECTED - owner scope plus field allowlist.
const allowed = ["email", "displayName"];
const updates = {};
for (const k of allowed) if (k in req.body) updates[k] = req.body[k];
await db.accounts.update(updates, {
  where: { id: req.params.id, ownerId: req.auth.userId }
});
```

Both controls are needed. The owner scope stops cross-user writes; the allowlist stops privilege fields.

## Service-to-service considerations

In a microservice architecture, an edge gateway may authenticate a user but not know object ownership. The service that owns the data must enforce authorization. Propagate a verified user identifier and scopes with each internal call.

A confused deputy problem arises when service A asks service B to perform an action using A's credentials rather than the user's. Service B then sees a trusted caller but no user context. Design internal calls to carry the original user identity and enforce checks at the data owner.

GraphQL resolvers need the same discipline. A resolver that fetches a node by identifier must check ownership before returning fields. Nested resolvers each need their own check. See [[GraphQL-Security-Issues]].

## Detection and automation

A practical detection script needs two tokens and a list of endpoints. For each endpoint that accepts an identifier, it sends a request with a foreign identifier and records the status. A 200 or a successful write is a finding. This method is cheap enough to run on every build.

Fuzzing identifiers across accounts is more thorough. Generate identifiers from a local test dataset and try each with both tokens. Combine this with field-level tests that add role and owner fields to request bodies.

## Common mistakes and misconceptions

- Checking only that a token is valid.
- Using the object identifier as the only query condition.
- Trusting a user or tenant field from the request body.
- Checking reads but not writes or deletes.
- Forgetting nested objects and related lists.
- Relying on a gateway for fine-grained object checks.

## Defence in depth checklist

1. Authorize every object operation at the data owner.
2. Derive caller identity from a verified token.
3. Scope queries by owner and tenant.
4. Apply field allowlists to updates.
5. Cover nested and bulk endpoints.
6. Include identity in cache keys.
7. Add two-account tests to continuous integration.
8. Log denials with object identifier and caller.

## Deployment and operational notes

The service that owns the data must enforce authorization. In a microservice architecture, an edge gateway rarely knows object ownership. Propagate a verified user identifier and scopes with each internal call and check at the data layer.

Cache keys must include the caller identity. A response cached under an object identifier alone can be served to another user. Either include identity in the key or disable caching for private responses.

Automated detection is practical with two tokens. Fuzz identifiers across accounts on every build. Combine identifier tests with field tests that add role and owner fields to request bodies.

## Trade-offs and residual risk

An opaque identifier hides objects from casual scanning but a leaked link is still enough. Keep the authorization check. The cost of a database lookup per request is small compared with a cross-user breach.

Strict object checks can break administrative tools that legitimately act across users. Give those tools a separate privileged path with its own authorization and audit trail rather than weakening the user-facing check.

## Review checklist

1. Authorize every object operation at the data owner.
2. Derive caller identity from a verified token.
3. Scope queries by owner and tenant.
4. Apply field allowlists to updates.
5. Cover nested and bulk endpoints.
6. Include identity in cache keys.
7. Add two-account tests to continuous integration.
8. Log denials with object and caller.

## Deployment and operational notes

Enforce authorization in the service that owns the data. A gateway can authenticate a token but rarely knows object ownership. Pass a verified user identity with every internal call and check it at the data layer.

Field allowlists belong beside the owner filter. A request may target the right object and still try to change a privileged field. Both controls appear in the same handler and should be tested together.

Caches need identity in the key. A response cached under an object identifier alone is a cross-user leak. Where caching is not needed, set no-store on private responses.

## Trade-offs and residual risk

Administrative tools may legitimately act across users. Give them a separate path with strong authentication and an audit trail. Do not relax the normal user check to accommodate them.

Automated fuzzing across accounts is useful but not complete. It finds identifier-based failures and misses subtle field-level rules. Combine it with manual review of the schema.

## Worked observation

Use two tokens in the lab and a list of endpoints. For each identifier-accepting route, send a foreign identifier and record status. Then add a role field to a valid update and confirm it is ignored. This covers both object and property authorization in one pass.

## Review checklist

1. Authorize at the data owner.
2. Derive identity from verified tokens.
3. Scope queries by owner and tenant.
4. Apply field allowlists.
5. Cover nested and bulk endpoints.
6. Include identity in cache keys.
7. Add two-account tests to continuous integration.

## Final operational reminder

Run the two-token fuzz on every build. It is cheap and catches the most common object-level failures. Pair it with a field-level test that adds privileged properties to a valid update, because identifier checks alone do not stop mass assignment.

## Final note

Repeat the two-token fuzz after each schema change. Adding a new field or a new relationship often creates a resolver or handler without an ownership check. The fuzz is cheap enough to run on every build.

## Final verification note

Verify that the policy layer also covers administrative tools. A tool that legitimately acts across users needs a separate privileged path with its own audit trail. Do not weaken the normal user check to accommodate it.

Keep the two-token fuzz result in the release record so a future regression is visible as a change rather than a surprise.

Review any new endpoint that accepts an identifier before it ships. Ask whether the owner condition appears in the query, not just in the interface.

## References

- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [Django REST Framework permissions documentation](https://www.django-rest-framework.org/api-guide/permissions/) — Django REST Framework project. Accessed 2026-11-26.
- [Sequelize model querying documentation](https://sequelize.org/docs/v6/core-concepts/model-querying-finders/) — Sequelize project. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: Access control](https://portswigger.net/web-security/access-control) — PortSwigger. Accessed 2026-11-26.
- [OWASP API Security Project](https://owasp.org/API-Security/) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
