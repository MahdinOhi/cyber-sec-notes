---
title: Multi-Tenant Isolation Failures
aliases:
  - Tenant Isolation Failure
  - Cross-Tenant Data Leakage
tags:
  - web-security
  - access-control
  - cloud
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Multi-Tenant Isolation Failures

> [!info]+ Key idea
>
> In a multi-tenant system, several customers share the same application and infrastructure. Isolation failures let one tenant see or change another tenant's data. The fix is a tenant filter on every query, derived from the verified identity, plus separate storage where the risk demands it.

## 1. Definition and purpose

Multi-tenancy means one software instance serves many customers, called tenants. Each tenant has its own users and data. Isolation is the set of controls that keeps those datasets separate.

A multi-tenant isolation failure occurs when a request from tenant A reaches tenant B's data. The cause is usually a query that filters by object identifier but not by tenant, or a cached response shared across tenants.

> [!note+] Related categories
>
>Cross-tenant access is an object-level authorization failure, described in [[BOLA-Web]] and [[IDOR]]. When the tenant boundary uses a client-supplied field, it overlaps with [[Mass-Assignment]]. This note focuses on the architectural controls that keep tenants apart.

### Why isolation is hard

A single application often has hundreds of queries. If each developer must remember to add a tenant filter, one forgotten query exposes data. Caches, background jobs, search indexes, and exports add more places where data can cross.

## 2. Fundamentals: tenancy models

There are three common models.

1. Shared database, shared schema: all tenants use the same tables. A `tenant_id` column separates rows. This is cheap and common.
2. Shared database, separate schemas: each tenant has its own schema or database within one server.
3. Separate databases or accounts: each tenant has isolated storage. This is strongest and most expensive.

```mermaid
flowchart TD
  A["Request with verified tenant ID"] --> B["Application query"]
  B --> C{"Tenant filter applied?"}
  C -->|No| D["Cross-tenant data returned"]
  C -->|Yes| E["Tenant rows only"]
  E --> F["Cache key includes tenant?"]
  F -->|No| G["Possible cache leak"]
  F -->|Yes| H["Response safe"]
```

The diagram shows two common gaps: the query filter and the cache key. Both are required.

## 3. Technical internals: where isolation breaks

### Missing tenant filter

A query such as `SELECT * FROM invoices WHERE id = 55` ignores the tenant. Adding `AND tenant_id = current_tenant` fixes it. The tenant value must come from the verified session or token.

### Client-supplied tenant identifier

If the application reads `tenant_id` from the request body or a header, an attacker can change it to another tenant. Never trust a client-supplied tenant value for authorization.

### Shared caches

A cache key based only on an object identifier can serve tenant A's response to tenant B. Include the tenant identifier in every cache key, or disable caching for tenant-scoped data.

### Background jobs and queues

A job may process an object identifier without tenant context. If it queries globally, it can move or expose cross-tenant data. Carry the tenant identifier with the job.

### Search indexes

A search index that does not store tenant as a filter attribute may return documents from other tenants. Apply the filter at query time in the index, not after retrieval.

### File storage

Object storage buckets shared by tenants need per-object access checks. A predictable file path can expose another tenant's uploads. See [[Unsafe-File-Uploads]] in the broader vault context.

### Exports and reports

A report generator that queries by date range alone may include all tenants. Scope every report to the current tenant.

## 4. Root cause and affected components

The root cause is treating the tenant identifier as optional metadata instead of a mandatory scope on every data access. The system relies on developers to add the filter consistently.

Affected components:

- Data access layer and object-relational mapping models.
- Session and token design, where tenant must be an authoritative claim.
- Cache and search index configuration.
- Background workers and scheduled tasks.
- File storage paths and access control.
- Export and reporting code.

## 5. Prerequisites and impact

The attacker needs an account in one tenant and the ability to supply object identifiers. They may also need a tenant identifier if the application exposes one. No special network access is required.

Impact is a cross-tenant data breach. It can expose personal data, financial records, and secrets belonging to other customers. For a software as a service (SaaS) provider, this is among the most serious incidents because it affects many customers at once and damages trust.

## 6. Request and response flow

Illustrative vulnerable query:

```sql
SELECT id, amount FROM invoices WHERE id = 55;
```

Illustrative corrected query:

```sql
SELECT id, amount FROM invoices WHERE id = 55 AND tenant_id = %s;
```

The bound value is the tenant identifier from the verified token. An illustrative request:

```http
GET /api/invoices/55 HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer tenant-a-token
```

The server must scope the query to tenant A regardless of any tenant field in the request body. These examples are illustrative.

## 7. Detection

Testing in an authorized lab:

1. Create two tenants with separate dummy objects.
2. Log in as a user in tenant A and request tenant B's object identifiers.
3. Confirm denial for every data type: records, files, search results, and exports.
4. Send a tenant identifier in the request body and confirm the server ignores it.
5. Alternate users from two tenants and confirm cached responses do not leak.
6. Enqueue a background job with a foreign object and confirm it is rejected.
7. Search for a term present only in tenant B's data and confirm tenant A cannot find it.

Illustrative cross-tenant test:

```python
# Illustrative only. Local lab with two tenants.
import requests
a = {"Authorization": "Bearer tenant-a-lab-token"}
r = requests.get("http://127.0.0.1:3000/api/invoices/9901", headers=a)
print(r.status_code)
# Expect 404. Object 9901 belongs to tenant B.
```

The token and identifier are illustrative lab data.

## 8. Prevention and mitigation

### Prevention

- Put a tenant filter on every query that touches tenant data.
- Derive the tenant identifier from a verified token or server session.
- Use a shared repository or model scope that applies the tenant filter automatically.
- Include tenant in every cache key and search query.
- Carry tenant context into background jobs and messages.
- Keep tenant uploads under separate prefixes and check access on download.
- Scope reports and exports to the current tenant.
- Add automated two-tenant tests for each new endpoint.
- Consider separate databases for high-risk tenants.

### Mitigation

Patch the filter first, purge caches and search results, audit access logs for cross-tenant reads, and notify affected customers. Preserve evidence for incident response.

## 9. Practical implementation

### Vulnerable Express.js handler

```javascript
// VULNERABLE - lab demonstration only.
app.get("/api/invoices/:id", async (req, res) => {
  const invoice = await db.invoices.findByPk(req.params.id);
  res.json(invoice);
});
```

### Corrected Express.js handler

```javascript
// CORRECTED - tenant scope from verified token.
app.get("/api/invoices/:id", async (req, res) => {
  const invoice = await db.invoices.findOne({
    where: { id: req.params.id, tenantId: req.auth.tenantId }
  });
  if (!invoice) return res.status(404).send("not found");
  res.json(invoice);
});
```

`req.auth.tenantId` must be populated during token verification. A repository helper can enforce this pattern:

```javascript
// CORRECTED - central scoped finder.
async function findForTenant(model, tenantId, where) {
  return model.findOne({ where: { ...where, tenantId } });
}
```

Using the helper in every handler reduces omissions.

### Vulnerable Django REST Framework view

```python
# VULNERABLE - lab demonstration only.
class InvoiceView(RetrieveAPIView):
    serializer_class = InvoiceSerializer
    queryset = Invoice.objects.all()
```

### Corrected Django REST Framework view

```python
# CORRECTED - tenant filter from request.
class InvoiceView(RetrieveAPIView):
    serializer_class = InvoiceSerializer

    def get_queryset(self):
        tenant = self.request.auth["tenant_id"]
        return Invoice.objects.filter(tenant_id=tenant)
```

The tenant value comes from the verified credential, not the query string.

### Tenant-aware cache key

```javascript
// CORRECTED - include tenant in the cache key.
function cacheKey(tenantId, objectId) {
  return `invoice:${tenantId}:${objectId}`;
}
```

A key without the tenant identifier is a cross-tenant leak waiting to happen.

## 10. Testing method

1. Start the local app with two tenants and dummy invoices.
2. Run the cross-tenant request above.
3. Confirm every object type denies foreign identifiers.
4. Send a body field `tenant_id` pointing to the other tenant and confirm it is ignored.
5. Alternate tenants on a cached route and confirm no leak.
6. Run a search from tenant A for a term unique to tenant B and expect no results.
7. Add the suite to continuous integration.

Illustrative cache check:

```bash
curl -s -H "Authorization: Bearer tenant-a-lab-token" \
  http://127.0.0.1:3000/api/invoices/9901
curl -s -H "Authorization: Bearer tenant-b-lab-token" \
  http://127.0.0.1:3000/api/invoices/9901
```

The second call should succeed because the object belongs to tenant B. The first should be denied.

## 11. Advanced considerations

Database row-level security can enforce tenant isolation inside the database. A policy uses the current database role or a session variable to restrict rows. This protects against application bugs, but it must be configured carefully and tested.

Tenant identifiers should be opaque and stable. Exposing a sequential tenant number makes enumeration easy. A UUID or random string is better. Even so, the identifier is not a secret; the filter is the control.

Migration between shared and separate storage is a major decision. Move high-value tenants to dedicated databases when the contract or regulation demands it. The application must still apply authorization checks because separate storage raises cost without removing logic bugs.

> [!important]+ Key takeaway
>
>Shared infrastructure does not mean shared data. Derive the tenant from the verified identity and filter every query, cache key, search, job, and file path by it. Test with two tenants in every release.

## 12. Summary

Multi-tenant isolation failures let one customer reach another's data. Causes include missing tenant filters, client-supplied tenant values, shared caches, and unscoped jobs. Detect with two-tenant tests across records, files, search, and exports. Prevent with authoritative tenant claims, automatic query scopes, tenant-aware caches, and separate storage where needed. Mitigate by patching filters and purging caches.

## Background and tenancy models

Multi-tenancy became central to software as a service. One application serves many customers, and the provider wants to avoid running a separate stack for each. The cost saving is real, but the risk is that data crosses between customers.

Three models are common. A shared database with shared schema uses a tenant column on each row. A shared database with separate schemas gives each tenant its own tables. Separate databases give each tenant isolated storage. The first is cheapest and most common; the third is strongest.

A tenant failure is different from a single-user object failure because it affects an entire customer. A bug that exposes one invoice is serious; a bug that exposes every record for a tenant is a breach affecting a customer organisation.

## Worked example in a local lab

A lab application uses a shared table with a tenant column. A student logs in as a tenant A user and requests an invoice belonging to tenant B. The vulnerable query filters by identifier only and returns the row. After the fix, the query includes the tenant from the verified token and the row is not found.

The student then checks a cached response. In the vulnerable version the cache key omits the tenant, so tenant A can receive tenant B's page. After adding the tenant to the key, the leak stops.

Illustrative tenant-aware finder:

```javascript
// CORRECTED - tenant comes from verified token.
async function findInvoice(id, tenantId) {
  return db.invoices.findOne({ where: { id, tenantId } });
}
```

Every handler should use a helper like this rather than writing raw lookups.

## Caches, indexes, and jobs

A cache key without tenant is a direct cross-tenant path. Include the tenant identifier in every key or disable caching for tenant-scoped responses. Search indexes need the same filter at query time, not after retrieval.

Background jobs often lose tenant context. A job that receives only an object identifier may query globally. Carry the tenant identifier with the job and scope the query. The same applies to scheduled reports and exports.

File storage needs separate prefixes or per-object checks. A predictable path under a shared bucket can expose an upload from another tenant. Treat storage policy as part of the isolation design.

## Database-level enforcement

Row-level security can enforce tenant isolation inside the database. A policy uses a session variable or database role to restrict rows. This protects against application bugs and is a strong last line of defence for high-value systems.

Application checks are still required. Database policy configuration is easy to get wrong and varies between systems. The safest design applies the filter in the application and again in the database.

## Testing strategy

Create two tenants with objects in the lab. Cross every identifier from tenant A with tenant B's token. Cover records, files, search, exports, and background jobs. Alternate users to test cache keys. Add the suite to continuous integration.

## Common mistakes and misconceptions

- Reading the tenant from a request body or header.
- Depending on an unguessable tenant identifier for isolation.
- Forgetting tenant in cache keys and search queries.
- Losing tenant context in background jobs.
- Scoping only the main table and not related records.
- Assuming a shared schema is inherently insecure; the issue is missing filters.

## Defence in depth checklist

1. Derive tenant from a verified token.
2. Apply tenant filters to every query.
3. Include tenant in cache keys and search queries.
4. Carry tenant context into jobs and messages.
5. Separate file storage prefixes or check access per object.
6. Scope reports and exports.
7. Consider row-level security for high-value tenants.
8. Test with two tenants in every release.

## Deployment and operational notes

Derive the tenant from a verified token, never from a request field. This one decision prevents a large class of cross-tenant attacks. Use a shared data access helper that adds the filter automatically.

Carry tenant context into caches, search indexes, background jobs, and file paths. A filter in the main query is not enough if a side channel ignores it.

For high-value tenants, consider separate databases or row-level security. These add cost but reduce the impact of an application bug.

## Trade-offs and residual risk

Sharing infrastructure lowers cost but raises the consequence of a filter mistake. Separate storage reduces blast radius but complicates operations. Choose based on the sensitivity of the data and the contract with customers.

A tenant identifier is not a secret. Use random values to slow enumeration but keep the filter as the control.

## Worked observation

Create two tenants in the lab and cross identifiers in both directions. Cover records, files, search, and exports. Alternate users to test cache keys. After adding tenant filters everywhere, all cross-tenant requests should be denied.

## Review checklist

1. Derive tenant from verified tokens.
2. Apply tenant filters to every query.
3. Include tenant in cache keys and searches.
4. Carry tenant into jobs and messages.
5. Separate file storage prefixes.
6. Scope reports and exports.
7. Consider row-level security.
8. Test with two tenants in every release.

## Detailed review notes

Multi-tenancy lets one application serve many customers from shared infrastructure. The cost saving is significant, but every query must remember that rows from other tenants exist. A single query that filters by identifier alone becomes a cross-tenant data leak. Because the mistake is repeated across many handlers, it is one of the most damaging flaws in a shared platform.

Three models are common. A shared table with a tenant column is cheapest and most common. Separate schemas within a database give each tenant its own tables. Separate databases give the strongest isolation. The model does not remove the need for checks; even separate databases require correct routing and authorization.

The tenant identifier must come from a verified token or server session. Reading it from a request body or header lets the caller choose the tenant. This is a direct path to cross-tenant access. Use a shared data access helper that adds the tenant condition automatically so developers do not have to remember it.

Side channels are easy to overlook. A cache keyed only by object identifier can serve one tenant's response to another. A search index that does not filter by tenant returns foreign documents. A background job that receives only an object identifier may query globally. A file path under a shared bucket can expose another tenant's upload. Each needs the tenant context carried with it.

Reports and exports deserve special attention. A report generator that filters by date alone will include every tenant. Scope every report to the current tenant and test it as carefully as the main interface.

Database row-level security can enforce isolation inside the database using a session variable or role. This protects against application bugs and is valuable for high-value tenants. Configure and test it carefully, because a mistake in the policy can deny legitimate access or expose data.

Testing requires two tenants with separate objects. Cross identifiers in both directions and cover records, files, search, exports, and jobs. Alternate users to test cache keys. Add the suite to continuous integration so a new endpoint cannot ship without a tenant filter.

## Final verification note

Repeat the two-tenant sweep after any schema migration. A new table may be added without a tenant column or without the filter in its queries. The sweep is the fastest way to find that gap.

Add new tables to the tenant filter checklist as the schema grows. A table added without the filter is the most likely source of a future cross-tenant finding.

Re-run the two-tenant sweep after each migration.

## References

- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
- [Microsoft Azure: Multi-tenant SaaS database tenancy patterns](https://learn.microsoft.com/en-us/azure/architecture/multitenant-tenant-patterns/) — Microsoft. Accessed 2026-11-26.
- [PostgreSQL Row Security Policies documentation](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) — PostgreSQL Global Development Group. Accessed 2026-11-26.
- [Django REST Framework authentication documentation](https://www.django-rest-framework.org/api-guide/authentication/) — Django REST Framework project. Accessed 2026-11-26.
- [Sequelize documentation](https://sequelize.org/docs/v6/) — Sequelize project. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
