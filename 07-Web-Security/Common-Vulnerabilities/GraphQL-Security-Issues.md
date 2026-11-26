---
title: GraphQL Security Issues
aliases:
  - GraphQL Vulnerabilities
  - GraphQL API Security
tags:
  - web-security
  - graphql
  - api
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Security Issues

> [!info]+ Key idea
>
> GraphQL gives clients control over the shape of a query. That flexibility creates risks: deep or expensive queries, introspection leakage, and authorization that is easy to forget in a resolver. The fix is query limits, disabled or controlled introspection, and authorization at every resolver and field.

## 1. Definition and purpose

GraphQL is an API query language. A client sends a document that describes exactly which fields it wants. A server validates the document against a schema and resolves each field with a function called a resolver.

The flexibility helps clients but weakens assumptions that REST-based controls rely on. A request can ask for many objects in one call, nest fields deeply, and use aliases to repeat a field. Access control must be applied inside resolvers because the URL no longer identifies a single resource.

> [!note+] Related notes
>
>Object-level authorization is covered in [[BOLA-Web]]. Field-level authorization relates to [[Mass-Assignment]]. This note focuses on GraphQL-specific risks. Broader API depth is in `05-API-Security/` of this vault.

### Why it matters

A single GraphQL request can combine several operations. A developer may protect one resolver and forget another. An attacker can also craft a query that consumes large amounts of server time, causing denial of service.

## 2. Fundamentals: how a query is processed

A GraphQL server follows these steps.

1. Parse the query document into a syntax tree.
2. Validate it against the schema.
3. Apply operation rules such as depth and complexity limits.
4. Execute resolvers for each requested field.
5. Assemble and return the result.

```mermaid
flowchart TD
  A["GraphQL query document"] --> B["Parse"]
  B --> C["Validate against schema"]
  C --> D["Apply depth and complexity limits"]
  D --> E{"Limits exceeded?"}
  E -->|Yes| F["Reject"]
  E -->|No| G["Run resolvers with authorization"]
  G --> H["Return result"]
```

The diagram shows that limits and authorization belong before data is returned. A resolver that returns data before checking permission is the core failure.

## 3. Technical internals: common issues

### Missing resolver authorization

A resolver fetches an object by identifier without checking ownership. This is BOLA in GraphQL form. Check identity and ownership in every resolver that touches data.

### Field-level leakage

A schema may expose sensitive fields such as email or role. Even if the object is the user's own, a field may reveal data the client should not see. Apply field-level authorization or separate schemas.

### Deeply nested queries

A query can nest relationships many levels deep, causing a large number of resolver calls. Set a maximum depth and reject deeper documents.

### Query complexity and aliases

An alias lets a client request the same field many times under different names. A complexity score should account for aliases, lists, and pagination sizes. Cap the total cost.

### Introspection

Introspection lets a client ask the server for its full schema. This is useful in development but reveals internal structure in production. Disable it or restrict it to authenticated developers.

### Batching attacks

Some clients batch several queries into one request. Rate limiting per request then undercounts the work. Limit per operation or per complexity score.

### Injection through arguments

GraphQL arguments may reach databases or shell commands. Use parameterized queries as usual. Injection is covered in the injection section of this chapter.

### Error messages

Detailed errors may reveal schema details or stack traces. Return minimal errors in production. See [[Information-Disclosure]].

## 4. Root cause and affected components

The root cause is treating the schema as the security boundary. The schema describes what is possible, not what a given caller may do. Authorization belongs in execution.

Affected components:

- Schema design and exposed fields.
- Resolver functions and data loaders.
- Query validation and complexity analysis.
- Introspection configuration.
- Rate limiting and gateway configuration.
- Error formatting.

## 5. Prerequisites and impact

The attacker needs to send GraphQL requests, often with any valid token. No special access is required to send complex queries or introspection requests if they are enabled.

Impact includes unauthorized data access, privilege escalation through exposed mutations, and denial of service from expensive queries. A single mutation with a missing authorization check can change privileged state.

## 6. Request and response flow

Illustrative GraphQL request:

```http
POST /graphql HTTP/1.1
Host: 127.0.0.1:3000
Authorization: Bearer alice-lab-token
Content-Type: application/json

{"query":"{ invoice(id: 5502) { amount } }"}
```

A secure resolver checks that invoice 5502 belongs to Alice before returning the amount. Illustrative corrected resolver logic in words: fetch invoice, compare owner identifier with caller, return not found on mismatch. These examples are illustrative lab data.

## 7. Detection

Testing in an authorized lab:

1. Send an introspection query and confirm it is disabled or restricted.
2. Request another user's object by identifier through each query and mutation.
3. Request sensitive fields and confirm authorization.
4. Build a deeply nested query and confirm rejection.
5. Use aliases to repeat an expensive field and confirm the complexity limit fires.
6. Batch several operations and confirm rate limits still apply.
7. Trigger an error and confirm no stack trace appears.

Illustrative depth probe:

```bash
curl -s -X POST http://127.0.0.1:3000/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ a { b { c { d { e { f } } } } } }"}' | head -c 300
```

The response should be an error about depth or an unknown field. This targets only the lab host.

## 8. Prevention and mitigation

### Prevention

- Authorize every resolver and every sensitive field.
- Disable introspection in production or restrict it to trusted operators.
- Enforce maximum query depth and a complexity budget.
- Cap list sizes and pagination limits.
- Count rate limits per operation or complexity, not per HTTP request.
- Use parameterized queries in resolvers.
- Keep production errors minimal.
- Use a maintained GraphQL server with security features enabled.
- Add two-user resolver tests in continuous integration.

### Mitigation

If a flaw is found, patch the resolver, disable introspection, tighten limits, invalidate any changed data from a trusted source, and review logs for expensive or cross-user queries.

## 9. Practical implementation

### Vulnerable JavaScript resolver

```javascript
// VULNERABLE - lab demonstration only.
const resolvers = {
  Query: {
    invoice: (_, { id }) => db.invoices.findById(id)
  },
  Mutation: {
    deleteInvoice: (_, { id }) => db.invoices.destroy({ where: { id } })
  }
};
```

Both resolvers use the identifier alone. An attacker can read or delete another user's invoice.

### Corrected JavaScript resolver

```javascript
// CORRECTED - caller identity and owner scope on every resolver.
function requireUser(context) {
  if (!context.user) throw new Error("Unauthorized");
  return context.user;
}

const resolvers = {
  Query: {
    invoice: (_, { id }, context) => {
      const user = requireUser(context);
      return db.invoices.findOne({ where: { id, ownerId: user.id } });
    }
  },
  Mutation: {
    deleteInvoice: (_, { id }, context) => {
      const user = requireUser(context);
      return db.invoices.destroy({ where: { id, ownerId: user.id } })
             .then(count => count === 1);
    }
  }
};
```

`context.user` comes from verified authentication. The owner condition is part of the query.

### Vulnerable Python Strawberry resolver

```python
# VULNERABLE - lab demonstration only.
import strawberry

@strawberry.type
class Query:
    @strawberry.field
    def invoice(self, id: int) -> str:
        return get_invoice(id).amount
```

### Corrected Python Strawberry resolver

```python
# CORRECTED - authorization and scoped lookup.
import strawberry
from graphql import GraphQLError

@strawberry.type
class Query:
    @strawberry.field
    def invoice(self, info, id: int) -> str:
        user = info.context.get("user")
        if not user:
            raise GraphQLError("Unauthorized")
        obj = get_owned_invoice(user.id, id)
        if not obj:
            raise GraphQLError("Not found")
        return str(obj.amount)
```

The user comes from request context. The lookup enforces ownership.

### Apollo Server limits outline

```javascript
// CORRECTED - disable introspection and cap work in production.
const server = new ApolloServer({
  typeDefs,
  resolvers,
  introspection: false,
  plugins: [depthLimitPlugin(6), costLimitPlugin(1000)]
});
```

The plugin names are illustrative; choose maintained plugins for the framework in use. Depth and cost limits should be tuned with realistic queries.

## 10. Testing method

1. Run the local GraphQL server with two dummy users.
2. Query user two's object with user one's token and confirm denial.
3. Request sensitive fields and confirm authorization.
4. Send an introspection query and confirm rejection.
5. Build nested queries and confirm depth rejection.
6. Use aliases to repeat a field and confirm cost limits.
7. Confirm errors are minimal.

Illustrative object probe:

```bash
curl -s -X POST http://127.0.0.1:3000/graphql \
  -H "Authorization: Bearer alice-lab-token" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ invoice(id: 5502) { amount } }"}'
```

Expect an error or null rather than another user's data.

## 11. Advanced considerations

Persisted queries reduce abuse. Instead of accepting arbitrary documents, the server stores approved queries and clients send an identifier. This removes most deep-query risk and makes authorization review easier.

Data loaders batch database calls but can hide authorization mistakes. Ensure each loader key is scoped to the current user, or perform authorization before loading.

Federated GraphQL introduces more trust boundaries. Each subservice must authorize its own fields. Never assume the gateway checked permissions for a field resolved downstream.

> [!important]+ Key takeaway
>
>The schema describes what can be asked, not what a caller may see. Authorize in every resolver, limit depth and complexity, disable introspection in production, and count rate limits per operation. Test with two users.

## 12. Summary

GraphQL risks include missing resolver authorization, field leakage, deep and expensive queries, introspection exposure, batching abuse, and injection. Detect with crafted queries in a lab. Prevent with resolver-level checks, depth and cost limits, disabled introspection, minimal errors, and two-user tests. Patch resolvers and tighten limits during mitigation.

## Background and query flexibility

GraphQL was released publicly in 2015 and standardised later. Its central idea is that the client describes the shape of the response. This improves efficiency for complex frontends but moves power to the requester. A single document can traverse many relationships and repeat fields with aliases.

REST APIs rely on the URL to identify a resource, which makes authorization middleware straightforward. GraphQL uses one endpoint for many operations, so the URL no longer tells the server what is happening. Authorization must happen inside resolvers, and every field must be considered.

Introspection is a useful development feature that describes the schema. In production it can reveal internal types and fields. Disabling it does not fix authorization, but it reduces the information available to an attacker.

## Worked example in a local lab

A lab GraphQL server has a query that returns an invoice by identifier without ownership checks. A student uses an Alice token to request Bob's invoice and receives it. After the fix, the resolver reads the user from context and scopes the lookup.

The student then builds a deeply nested query and an aliased query that repeats an expensive field. The vulnerable server answers both. After adding depth and cost limits, both are rejected with a clear error.

Illustrative resolver gate:

```python
# CORRECTED - context user and owner scope.
def invoice(info, id):
    user = info.context.get("user")
    if not user:
        raise GraphQLError("Unauthorized")
    obj = get_owned_invoice(user.id, id)
    if not obj:
        raise GraphQLError("Not found")
    return obj
```

The data layer enforces ownership. An error avoids confirming that the object exists.

## Query cost and denial of service

Depth limits cap how many levels of relationships a document may request. Complexity budgets account for list sizes and aliases. Pagination limits stop a client from requesting huge pages. Together these controls prevent a small request from consuming large server resources.

Rate limiting should count operations or complexity rather than HTTP requests. Batching several operations into one request can otherwise bypass a per-request limit.

Persisted queries reduce risk further. The server stores approved documents and the client sends an identifier. This removes arbitrary document execution and makes review easier.

## Federation and microservices

A federated graph spreads resolvers across services. Each subservice must authorize its own fields. Never assume the gateway checked permission for a field resolved downstream. Propagate verified user context with every internal call.

Data loaders improve performance by batching lookups. They can hide authorization mistakes if keys are not scoped to the current user. Scope loader keys or authorize before loading.

## Comparison with REST

| Property | REST | GraphQL |
|---|---|---|
| Endpoint | Many URLs | One endpoint |
| Authorization point | Middleware by route | Resolver by field |
| Overfetching | Common | Controlled by client |
| Query cost | Usually predictable | Must be limited |

The table shows why familiar REST controls do not transfer automatically.

## Common mistakes and misconceptions

- Authorizing only the top-level resolver.
- Exposing sensitive fields in the schema.
- Leaving introspection enabled in production.
- Ignoring aliases in complexity calculations.
- Counting rate limits per HTTP request.
- Returning detailed errors with stack traces.

## Defence in depth checklist

1. Authorize every resolver and sensitive field.
2. Disable or restrict introspection in production.
3. Enforce depth, complexity, and pagination limits.
4. Count rate limits per operation.
5. Use parameterized queries in resolvers.
6. Keep production errors minimal.
7. Use a maintained server with security features.
8. Test with two users and crafted documents in the lab.

## Deployment and operational notes

Authorization belongs in resolvers and field-level rules. A single endpoint means the URL cannot identify the operation. Every resolver that touches data needs a check, and sensitive fields need their own guard.

Depth and cost limits should be tuned with realistic queries. Too strict breaks legitimate clients; too loose permits denial of service. Measure a representative workload before choosing values.

Rate limits should count operations or complexity. Batching several operations into one request otherwise bypasses a per-request limit.

## Trade-offs and residual risk

Persisted queries remove arbitrary documents but require a registration step. They are worthwhile for high-value APIs and unnecessary for small internal tools. Choose based on exposure.

Federated graphs multiply the places where authorization can be forgotten. Each subservice must enforce its own checks. Propagate verified user context with every internal call.

## Worked observation

Use two dummy users and request the other user's object through each query and mutation. Then build a deeply nested query and an aliased query. Record which requests succeed. After adding resolver checks and limits, all abusive requests should be rejected.

## Review checklist

1. Authorize every resolver and sensitive field.
2. Disable or restrict introspection in production.
3. Enforce depth, complexity, and pagination limits.
4. Count rate limits per operation.
5. Use parameterized queries.
6. Keep errors minimal.
7. Use a maintained server with security features.
8. Test with two users and crafted documents.

## Detailed review notes

GraphQL moves control of the response shape to the client. This is useful for complex frontends because one request can gather exactly the fields needed. It also means the endpoint URL no longer identifies an operation. Authorization cannot be attached to a URL alone. It must be decided inside resolvers, where the server knows which object and which field are being requested.

A resolver that fetches an object by identifier without an ownership check is the GraphQL version of broken object level authorization. Every resolver that touches data needs the check, including nested resolvers that fetch related objects. A top-level check is not enough because a client can traverse relationships to reach data the top-level object does not own. Field-level rules add another layer for sensitive attributes such as email addresses or roles.

Query cost is the other major concern. A document can nest relationships many levels deep and repeat fields with aliases. A small request can therefore cause a large number of resolver calls. Depth limits cap the nesting. Complexity budgets account for aliases, list sizes, and pagination. Rate limits should count operations or complexity rather than HTTP requests, because batching can place several operations in one request.

Introspection describes the schema to a client. It is valuable during development and risky in production because it reveals internal types and fields. Disable it or restrict it to authenticated operators. This does not fix authorization, but it raises the effort required to map the API.

Error responses should be minimal. A detailed error can reveal schema structure, internal paths, or a stack trace. Return a short message and keep details in private logs. The same principle applies to REST APIs, but GraphQL servers often produce verbose errors by default.

Persisted queries reduce risk for high-value APIs. The server stores approved documents and the client sends an identifier. Arbitrary documents are no longer accepted, which removes most deep-query risk and makes authorization review easier. The trade-off is a registration step for every client change.

Federated graphs spread resolvers across services. Each subservice must enforce its own checks and propagate verified user context with internal calls. Never assume the gateway checked a field permission downstream. Data loaders also need care because they can hide authorization mistakes when keys are not scoped to the current user.

## Final note

Re-measure query cost after a schema change. Adding a field can increase the cost of existing documents, and a new relationship can create a path to deep nesting that the previous limits did not anticipate.

## Final verification note

Run the two-user resolver test after the final schema update. A new field often arrives with a resolver that fetches data without an ownership check. The test is the cheapest way to catch that omission before release.

Keep the depth and cost values in configuration so they can be adjusted with evidence. Record the representative workload used to choose them.

Re-check introspection after a deployment change.

## References

- [GraphQL specification](https://spec.graphql.org/) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) — OWASP. 2023. Accessed 2026-11-26.
- [Apollo Server security documentation](https://www.apollographql.com/docs/apollo-server/security/) — Apollo GraphQL. Accessed 2026-11-26.
- [Strawberry GraphQL documentation](https://strawberry.rocks/docs) — Strawberry project. Accessed 2026-11-26.
- [PortSwigger Web Security Academy: GraphQL attacks](https://portswigger.net/web-security/graphql) — PortSwigger. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
