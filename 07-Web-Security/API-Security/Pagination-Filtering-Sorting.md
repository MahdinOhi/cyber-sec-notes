---
title: Pagination Filtering and Sorting
aliases:
  - API Pagination
  - Filtering and Sorting
tags:
  - web-security
  - api
  - design
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Pagination Filtering and Sorting

> [!info]+ Key idea
>
> Pagination splits large result sets into pages. Filtering selects rows, and sorting orders them. These features are useful but attacker-controlled. An unbounded limit can return an entire database, and an arbitrary sort field can trigger expensive queries or leak data through error messages. Every parameter needs validation and hard server-side limits.

## 1. Fundamentals: controlling result sets

An API endpoint that returns a collection can produce thousands or millions of records. Returning all of them in one response wastes bandwidth, memory, and time. Pagination divides the result into smaller pages. A client asks for a page number or a cursor and receives a bounded set of items.

Filtering lets a client narrow the result. A request might ask for orders with status `open`. Sorting lets a client order the result by date or total. Together these features make collections usable.

Security matters because these parameters come from the client. The client can set the page size, choose a filter value, and name a sort field. A careless server treats them as trusted. That leads to resource exhaustion, injection, and information disclosure.

> [!note]+ Terminology
>
> Pagination is the division of a result into pages. A page is one bounded subset. A limit or page size is the number of items in a page. An offset is the number of rows to skip. A cursor is an opaque marker that points to a position in the result. A filter is a condition that selects rows. A sort key is the field used to order rows.

### 1.1 Pagination styles

| Style | Example | Strength | Weakness |
|---|---|---|---|
| Offset and limit | `?offset=40&limit=20` | Simple, random page access | Slow on large offsets, mutable data shifts |
| Page number | `?page=3&size=20` | Familiar | Same issues as offset |
| Cursor or keyset | `?cursor=abc&limit=20` | Stable, fast on large sets | No random access, cursor must be opaque |
| Link-based | Response includes next link | Client follows server links | Requires careful link authorization |

Cursor pagination is preferred for large or frequently changing datasets. A cursor encodes the last seen position. The server uses it to fetch the next page without skipping rows. Because a cursor is opaque, the client cannot easily construct one for another user's data.

### 1.2 Why limits must be server-side

A client can omit a limit or send a large one. The server must enforce a maximum regardless. If the client asks for one million rows, the server should clamp the value to a safe maximum or reject the request. Relying on the client to behave is not a control. The note [[API-Request-Limits]] explains the broader limit strategy.

## 2. Architecture and technical internals

### 2.1 Request parameters

A typical collection request looks like this.

```http
GET /api/v1/orders?status=open&sort=-created_at&limit=20&cursor=abc123 HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer dummy-token
```

The parameters carry meaning. `status` selects rows. `sort=-created_at` orders by creation time descending. `limit` sets page size. `cursor` marks the position. Each one is untrusted input.

- `status` must be checked against allowed values.
- `sort` must be mapped to an allowlist of database columns.
- `limit` must be an integer within a small range.
- `cursor` must be decoded and verified, never used as raw SQL.

A common error is to place the sort field directly into an SQL string. An attacker can then inject SQL through the parameter. The note [[SQL-Injection]] explains the attack in detail.

### 2.2 Safe query construction

```mermaid
flowchart TD
  A["Query parameters arrive"] --> B["Validate each parameter"]
  B --> C["Map sort key through allowlist"]
  C --> D["Clamp limit to maximum"]
  D --> E["Decode and verify cursor"]
  E --> F["Build parameterised query"]
  F --> G["Apply tenant and owner filter"]
  G --> H["Return bounded result"]
```

The figure shows that tenant and owner filters are applied in the query, not after fetching rows. This is critical. If the server fetches all rows and then filters in application code, a bug can leak data. The database query itself must include the ownership condition.

### 2.3 Cursor design

A safe cursor is opaque and signed or encrypted. It may contain the last sort value and an identifier. The server verifies it before use. A simple base64 encoding of a row identifier is not enough, because the attacker can decode and modify it. A signed cursor uses a keyed hash so that tampering is detected.

A cursor must also bind to the caller and the filter. Otherwise an attacker can take a cursor from one query and reuse it in another. Include a user or tenant identifier in the signed data.

### 2.4 Response metadata

A paginated response usually includes metadata such as total count, next cursor, and page size. The total count can be expensive to compute on large tables. It can also leak information about a tenant's data volume. Consider omitting an exact count when it is not needed. A `next` link must be generated only for pages the caller is allowed to see.

## 3. Security analysis

### 3.1 Attack surface

The surface includes every query parameter that controls a collection.

- A limit with no maximum, allowing a full table dump.
- An offset so large that the database scans millions of rows.
- A sort field that is concatenated into SQL or an object path.
- A filter value that is injected into a query.
- A cursor that can be modified to point at another user's rows.
- A filter that lets the caller choose a tenant or owner identifier.

### 3.2 Root causes

Failures come from four causes.

1. The server trusts client parameters for scope and size.
2. The server builds queries by string concatenation.
3. The server applies ownership filtering after the query instead of inside it.
4. The server exposes internal column names through sort errors.

The fixes are strict validation, parameterised queries, ownership in the database query, and generic errors. The note [[API-Input-Validation]] explains validation rules.

> [!warning]+ Tenant selection risk
>
> A filter such as `?tenant_id=5` lets the client choose the data scope. Unless the server verifies that the authenticated user belongs to tenant 5, this is a multi-tenant isolation failure. Bind tenant scope to the token, not to a query parameter. The note [[Multi-Tenant-Isolation-Failures]] explains the pattern.

### 3.3 Impact

An unbounded limit can exhaust memory and bandwidth, producing denial of service. An injectable sort field can expose or modify data. A mutable cursor can enumerate other users' records. A tenant filter can cross tenant boundaries. These are not theoretical. They appear regularly in API assessments.

### 3.4 Detection and prevention

Detection includes alerting on unusually large limits, repeated deep offsets, and sort fields that do not match the allowlist. Prevention follows these steps.

1. Set a hard maximum page size and clamp or reject larger values.
2. Validate every filter against allowed values and types.
3. Map sort keys through an allowlist to known columns.
4. Use parameterised queries for all values.
5. Sign cursors and bind them to caller and filter.
6. Include ownership and tenant conditions in the database query.
7. Avoid exact totals when they are costly or sensitive.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 Vulnerable sorting in FastAPI and the secure version

```python
# INSECURE: sort field concatenated into SQL
from fastapi import FastAPI

app = FastAPI()

@app.get('/orders')
def list_orders(sort: str = 'id', limit: int = 1000000):
    sql = f"SELECT * FROM orders ORDER BY {sort} LIMIT {limit}"
    return run(sql)
```

This code trusts both the sort field and the limit. An attacker can inject SQL through `sort` and exhaust the database with a huge `limit`. The secure version uses an allowlist and a bounded limit.

```python
# SECURE: allowlist, bounded limit, parameterised owner filter
from fastapi import FastAPI, HTTPException, Depends

app = FastAPI()
SORT_MAP = {'date': 'created_at', 'total': 'total'}
MAX_LIMIT = 100

@app.get('/orders')
def list_orders_secure(sort: str = 'date', limit: int = 20,
                       user=Depends(require_user)):
    if sort not in SORT_MAP:
        raise HTTPException(status_code=400, detail='invalid sort')
    limit = max(1, min(limit, MAX_LIMIT))
    column = SORT_MAP[sort]
    return query(f"SELECT id, total FROM orders WHERE owner_id = ? ORDER BY {column} LIMIT ?",
                 (user.id, limit))
```

The sort key is mapped through a dictionary to a known column name. The limit is clamped to 100. The owner filter uses a parameter and is part of the query. Only safe columns are selected. Install FastAPI and Uvicorn locally and bind to `127.0.0.1`. A common error is to forget that column names cannot be parameters in most database drivers, so the allowlist is the correct control.

### 4.2 Django REST Framework pagination with a cap

```python
from rest_framework.pagination import PageNumberPagination

class SafePagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = 'page_size'
    max_page_size = 100

    def get_queryset(self, queryset, request, view=None):
        queryset = queryset.filter(owner=request.user)
        return super().get_queryset(queryset, request, view)
```

This pagination class caps the page size at 100 and filters the queryset to the authenticated user. An insecure alternative omits `max_page_size`, letting a client request an enormous page. A common error is to filter by owner only after pagination, which produces wrong counts and possible leakage.

### 4.3 Express.js with Zod validation for query parameters

```javascript
const { z } = require('zod');

const ListQuery = z.object({
  status: z.enum(['open', 'closed']).optional(),
  sort: z.enum(['date', 'total']).default('date'),
  limit: z.coerce.number().int().min(1).max(100).default(20),
  cursor: z.string().max(200).optional()
}).strict();

app.get('/orders', requireUser, (req, res) => {
  const q = ListQuery.parse(req.query);
  const rows = queryOrders({
    owner: req.user.id,
    status: q.status,
    sort: SORT_MAP[q.sort],
    limit: q.limit,
    cursor: q.cursor
  });
  res.json({ data: rows });
});
```

The schema restricts status and sort to enumerated values and bounds the limit. The `.strict()` setting rejects unknown parameters. The owner comes from `req.user`, not the query. Install with `npm install express zod`. Illustrative response is a JSON object with a `data` array of at most 20 orders. This output is not captured evidence.

## 5. Advanced topics

### 5.1 Keyset pagination at scale

Offset pagination becomes slow for deep pages because the database must scan skipped rows. Keyset pagination uses the last sort value as a cursor and an index to jump directly. The security benefit is that a client cannot request an arbitrary deep offset that forces a full scan. The cost is that the cursor must be signed and bound to the caller.

### 5.2 Filtering languages

Some APIs expose a flexible filter language, such as `?filter=total>100`. A parser is then required. A parser increases complexity and attack surface. If a filter language is needed, use a maintained library, limit expression length, and map field names through an allowlist. Never pass the expression to a database as raw text.

### 5.3 GraphQL connections

GraphQL uses connections with `first`, `after`, `last`, and `before` arguments. The note [[GraphQL-Queries-and-Mutations]] explains the model. Limits must be enforced here too. A request for `first: 1000000` can exhaust resources. The note [[GraphQL-Query-Depth-and-Complexity]] explains query cost control.

### 5.4 Research and current practice

Research on API availability highlights deep pagination and unbounded filters as common causes of denial of service. Automated fuzzing tools send extreme parameter values and measure response size and latency. The note [[API-Fuzzing]] explains the technique. A documented maximum in the OpenAPI Specification, covered in [[OpenAPI-Specifications]], helps testers check enforcement.

> [!important]+ Key takeaway
>
> Pagination, filtering, and sorting are client-controlled and therefore untrusted. Enforce a hard maximum page size, validate filters against allowed values, map sort keys through an allowlist, use parameterised queries, and put ownership in the database query. Prefer signed cursors for large datasets. Never let a query parameter choose the tenant or owner.

## 6. Summary

Pagination splits collections into pages, filtering selects rows, and sorting orders them. Offset and cursor styles each have trade-offs. The security risks are unbounded limits, injected sort fields, mutable cursors, and tenant selection through query parameters. Controls include hard limits, allowlists, parameterised queries, signed cursors bound to the caller, and ownership conditions inside the database query. FastAPI, Django REST Framework, and Express.js examples show secure implementations.

## 7. Extended analysis: testing collection controls

Collection endpoints deserve a dedicated test pass because their parameters have a direct effect on cost and scope. A test plan treats each parameter as a potential control that can fail. The plan is repeatable and works for REST and for GraphQL connections. The note [[GraphQL-Queries-and-Mutations]] explains how connections map limit arguments to the same ideas.

The first test is the limit boundary. Send a request with no limit and confirm that the server applies a default. Send a limit of one, a limit equal to the documented maximum, and a limit above the maximum. The server should clamp or reject the last case. A server that returns more rows than the documented maximum is a finding. A server that returns an entire table when the parameter is missing is a serious finding. The note [[API-Request-Limits]] explains why the cap must be server-side.

The second test is the offset boundary. A very large offset can force a database scan. A server should reject offsets above a threshold or switch to cursor pagination. Compare response time for a small offset and a large offset. A large difference indicates that an attacker can cause expensive work with a single request. A signed cursor avoids this class of problem because the client cannot choose an arbitrary position.

The third test is filtering scope. Send a filter that names another tenant or owner. The server must not honour it unless the caller is entitled. A request such as `/orders?owner_id=99` should either be rejected or interpreted only within the caller's permitted scope. The note [[Multi-Tenant-Isolation-Failures]] explains the pattern. A common error is adding the owner filter to the query string and then trusting it in the database query.

The fourth test is sorting. Try a field name that is not in the allowlist. Try a field name that includes SQL syntax. Try a sort key that references a related table. All should be rejected. A verbose error that lists valid column names is itself a finding. The note [[SQL-Injection]] explains why column names need special handling, since most database drivers cannot bind them as parameters.

```bash
curl -s -o /dev/null -w "none %{http_code} %{size_download}\n" "http://127.0.0.1:8000/orders"
curl -s -o /dev/null -w "huge %{http_code} %{size_download}\n" "http://127.0.0.1:8000/orders?limit=999999"
curl -s -o /dev/null -w "other %{http_code} %{size_download}\n" "http://127.0.0.1:8000/orders?owner_id=99"
curl -s -o /dev/null -w "sort %{http_code} %{size_download}\n" "http://127.0.0.1:8000/orders?sort=password_hash"
```

These commands call a local service and print status and response size. The `-o /dev/null` flag discards the body, and `-w` formats the output with a label. The `size_download` value shows whether a limit is respected because a large body indicates a large result. Illustrative output is a 200 with a bounded size for the first, a 400 or clamped 200 with a bounded size for the second, a denial for the third, and a 400 for the fourth. This output is not captured evidence. Verify against the running service.

| Parameter | Test value | Expected control |
|---|---|---|
| limit | Missing, 0, 1, maximum, above maximum | Safe default and hard cap |
| offset or cursor | Very large or modified cursor | Reject or signed cursor |
| owner or tenant | Another account's identifier | Ignore or deny |
| sort | Unknown field and SQL-like text | Allowlist mapping |
| filter | Unexpected value and wildcards | Enumeration validation |

A fifth consideration is response metadata. A total count is useful to clients but can be expensive to compute and can reveal information about a tenant. If a count is returned, confirm that it is scoped to the caller. Confirm that a `next` link does not reveal an object identifier that the caller cannot access. The note [[API-Output-Filtering]] explains how metadata fields can leak.

Detection is the final part of the pass. Log the normalised path and the values of limit and sort after validation. Alert on repeated requests with rejected values and on responses that exceed the expected size. A client that sends thousands of different filter values may be scraping data. The note [[API-Logging]] explains the log schema.

> [!important]+ Key takeaway
>
> Collection controls are client-controlled and therefore untrusted. Test limit boundaries, offset cost, scope filters, sort allowlists, and response metadata. A parameter that changes data volume or data scope is a security control, not just a feature.

## 8. Closing considerations

A collection endpoint is often the busiest route in an API, so small inefficiencies become large costs. A limit that is one order of magnitude too high may be harmless for one request and damaging at scale. Review the default and maximum with production traffic data. A default that works for a desktop client may be too small for a batch job, and a batch job should use a dedicated endpoint with its own controls.

Cursor stability matters for correctness as well as security. If rows are inserted while a client pages through a result, an offset-based client may see duplicates or miss records. A cursor based on an indexed sort key avoids this. The cursor must be signed so that a client cannot jump to an arbitrary position. The note [[Rate-Limiting-APIs]] explains how repeated listing calls can also be limited.

Finally, remember that filtering is not authorization. A filter value that names another tenant is a request to cross a boundary, not a statement of permission. Bind scope to verified identity and deny mismatches. This single rule prevents a large class of multi-tenant breaches.

## References

- [Microsoft REST API Guidelines: Pagination](https://github.com/microsoft/api-guidelines/blob/vNext/Guidelines.md#pagination) - Microsoft. Accessed 2026-11-26.
- [GraphQL connections specification](https://relay.dev/graphql/connections.htm) - Meta Platforms. Accessed 2026-11-26.
- [Django REST Framework pagination](https://www.django-rest-framework.org/api-guide/pagination/) - Django Software Foundation. Accessed 2026-11-26.
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [Zod documentation](https://zod.dev/) - Zod project. Accessed 2026-11-26.
- [FastAPI query parameters documentation](https://fastapi.tiangolo.com/tutorial/query-params/) - FastAPI project. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API4 Unrestricted Resource Consumption](https://owasp.org/API-Security/2023/en/4-unrestricted-resource-consumption/) - OWASP. 2023. Accessed 2026-11-26.
