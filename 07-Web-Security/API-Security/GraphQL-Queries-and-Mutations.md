---
title: "GraphQL Queries and Mutations"
aliases:
  - GraphQL Operations
tags:
  - web-security
  - api-security
  - graphql
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Queries and Mutations

> [!info]+ Key idea
>
> Queries read data and mutations change data in GraphQL. Both are sent to the same endpoint in a document the client writes. A mutation is a write function, so it needs the same authorization, validation, idempotency, and audit treatment as any other write endpoint.

## 1. Fundamentals

### The three operation types

A GraphQL document may contain a query, a mutation, or a subscription. A query reads data. A mutation changes state. A subscription opens a stream of events. This note covers the first two; [[GraphQL-Subscriptions]] covers the third.

The operation type is declared explicitly:

```graphql
query GetUser {
  user(id: 7) { id name }
}

mutation RenameUser {
  updateName(id: 7, name: "Lab User") { id name }
}
```

A document without an explicit keyword is a shorthand query. Attackers sometimes omit the keyword or rename an operation to hide its purpose in logs. Servers should record the resolved operation type, not just the client-supplied operation name.

### Why the distinction matters for security

REST separates reads and writes by HTTP method. GraphQL puts both in POST requests to one URL. A gateway that only counts POST requests cannot distinguish a harmless read from a destructive write. A rate limit applied uniformly may be too strict for reads and too loose for writes. An audit log that records only the URL cannot tell what changed.

The server knows the operation type after parsing. Every security control that depends on the type must be applied after parsing and before execution. A mutation that deletes data must have a privilege check, a validated identifier, a bounded input, and an audit record.

### Simple examples

1. A query asks for a list of users with nested orders. Each user triggers a lookup.
2. A mutation updates a profile with an input object that contains a `role` field the schema did not intend to accept.
3. A mutation deletes a document by identifier, and the resolver does not check the owner. This matches the OWASP API1 GraphQL example.
4. A document contains two operations, one query and one mutation, and the client claims the operation name of the query to hide the mutation.
5. A mutation is retried after a timeout and charges the account twice.

> [!warning]+ Operation names are labels, not controls
>
> `operationName` is a client-supplied hint used when a document contains several operations. It does not prove which operation ran. Log the executed root fields and their types.

### Terminology

| Term | Meaning |
|---|---|
| Root field | A field directly under `Query` or `Mutation`. |
| Alias | A client-supplied name for a field result. |
| Variable | A value passed separately from the document text. |
| Input object | A structured argument type used by many mutations. |
| Side effect | A change to server state. |
| Idempotency | The property that repeating an operation produces the same result. |

## 2. Technical Internals

### Query execution

Execution walks the selected field tree. For each field, the runtime calls a resolver with four inputs: the parent object, the arguments, the context, and metadata about the field. The result becomes the value of that field and the parent for child fields. A list field produces many parent values, and each child resolver runs once per item unless a data loader batches the work.

This model makes a query a tree of work. A query for `users { orders { items { name } } }` multiplies at every level. The server should estimate the size of that tree before running it. See [[GraphQL-Query-Depth-and-Complexity]].

```graphql
query Report {
  users(limit: 20) {
    id
    orders(limit: 10) {
      id
      items { name price }
    }
  }
}
```

This document can produce up to twenty users, two hundred orders, and an unbounded number of items. The schema must enforce limits at every list field, or the execution layer must enforce a total cost budget. Expected output is a nested JSON object. The security question is how much work produced it.

### Mutation execution

Mutations use the same tree walking, but root mutation fields execute in series rather than in parallel. That ordering is a specification rule. It matters because a client can place several mutations in one document and rely on the order. A billing mutation followed by a notification mutation will run in that order.

A mutation resolver typically performs four steps: authenticate from context, authorise the action, validate the input, and apply the change in a transaction. It then returns a result object that may itself contain fields with resolvers. A result field that leaks data is still possible after a successful mutation.

```python
# Local illustration of a mutation resolver with checks
def update_name(root, info, id, name):
    principal = info.context["principal"]
    user = database.get_user(id)
    if user is None or user.id != principal.id:
        raise PermissionError("not allowed")
    if not (1 <= len(name) <= 64):
        raise ValueError("invalid name")
    database.update_name(user.id, name)
    return user
```

This function depends on lab `database` helpers and an `info` object from the GraphQL runtime. It checks the owner, validates the string length, and writes the change. Expected behaviour is that another user's identifier is rejected. Missing the ownership check would make it a BOLA mutation.

### Variables and coercion

Variables are passed in a separate JSON object and declared with types in the document. Coercion converts them before execution. A variable declared as `ID!` cannot be null. An enum variable must match a declared value. This is useful validation, but it is not business validation: a valid `ID` may still name another user's object, and a valid string may still be too long for the database.

```json
{
  "query": "mutation Update($id: ID!, $name: String!) { updateName(id: $id, name: $name) { id name } }",
  "operationName": "Update",
  "variables": {"id": "7", "name": "Lab User"}
}
```

This request pairs a document with variables. The variables are attacker-controlled even though they are separate. Validate them in the resolver or through a custom scalar.

### Execution flow diagram

```mermaid
flowchart TD
  C["Client sends document and variables"] --> P["Parse and identify operation type"]
  P --> Q{"Operation is mutation?"}
  Q -- "Yes" --> A["Apply write-specific rate limit"]
  Q -- "No" --> R["Apply read budget"]
  A --> V["Authorize root field"]
  R --> V
  V --> D{"Allowed?"}
  D -- "No" --> E["Return error"]
  D -- "Yes" --> X["Execute resolvers in transaction"]
  X --> L["Write audit record"]
  L --> O["Return shaped result"]
```

The diagram shows write-specific controls before execution. The audit record is part of the mutation path, not an optional extra.

## 3. Security Analysis

### Root causes

1. A mutation lacks a privilege check and any authenticated user can call it.
2. A mutation accepts a caller-supplied identifier without an ownership check.
3. An input object contains fields the caller should not set, recreating mass assignment.
4. A repeated mutation is not idempotent, so retries multiply effects.
5. A query has no cost bound, so one request consumes large capacity.
6. Errors from resolvers include internal messages.
7. Operation names are trusted for logging or policy.

### Prerequisites

The attacker needs the schema and a valid client identity. Mutations that require a role are still interesting: the attacker tries them with a low-privilege token. Query abuse needs no special identity when the endpoint is open.

### Exploitation mechanism

The attacker sends documents directly to the endpoint, bypassing the application frontend. For a mutation, the attacker changes an identifier or adds a field to the input object. For a query, the attacker adds aliases or nested levels. A document with several operations can hide a mutation among harmless reads if the logging is weak.

### Impact

Impacts include unauthorised state changes, deletion of other users' data, privilege escalation through input objects, duplicate financial transactions, and denial of service through expensive queries. The OWASP API1 example of deleting documents through a GraphQL mutation is a direct illustration of the object level variant.

### Detection and prevention

Log the operation type, root fields, variables with secrets redacted, principal, and outcome. Alert on mutations from principals that rarely use them and on rejected authorization attempts. Prevent with root field authorization, field level policy, strict input types, idempotency keys on state-changing operations, query budgets, and generic errors. See [[GraphQL-Authorization]], [[GraphQL-Input-Validation-and-Errors]], and [[GraphQL-Batching-and-Aliasing]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install strawberry-graphql fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service with a query and two mutations over dummy records. The expected startup line is illustrative.

### Testing a mutation with curl

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LAB_TOKEN" \
  -d '{"query":"mutation { updateName(id: 7, name: \"Lab User\") { id name } }"}'
```

The `-d` body contains a mutation document. A corrected resolver checks the owner and returns the updated user for the right principal. A vulnerable resolver accepts any identifier. These are illustrative lab outcomes, not captured output.

### Testing overposting in an input object

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LAB_TOKEN" \
  -d '{"query":"mutation ($in: UserInput!) { updateUser(input: $in) { id role } }","variables":{"in":{"name":"Lab","role":"admin"}}}'
```

The variables include a `role` field that an ordinary user should not set. If the input type declares `role`, validation passes and the resolver must reject it. If the input type does not declare it, validation rejects the request. Both outcomes are secure; silently binding it is not.

### A Python check for idempotency

```python
import requests

BASE = "http://127.0.0.1:8000/graphql"
DOC = ("mutation ($key: String!) { createOrder(idempotencyKey: $key) { id } }")

for _ in range(2):
    r = requests.post(BASE, json={"query": DOC,
                                  "variables": {"key": "lab-key-1"}},
                      timeout=5)
    print(r.status_code, r.json().get("data"))
```

This script sends the same mutation twice with one key. Install `requests` first. A correct implementation returns the same order identifier both times. The printed values are expected classes, not captured output. Use only dummy orders in the lab.

### Framework support

GraphQL runtimes do not enforce business authorization automatically. Strawberry and Graphene support context and extensions that can wrap resolvers. GraphQL.js supports middleware and field directives. The pattern is to wrap root mutation fields with a policy check and to use a transaction helper inside the resolver.

## 5. Advanced Topics

### Idempotency and retries

Network clients retry after timeouts. Without an idempotency key, a retry can create a second order or charge twice. A mutation that is naturally idempotent, such as setting a name to a fixed value, is safe. A mutation that appends, increments, or sends needs a key stored server-side with a unique constraint. The key should be scoped to the principal and expire after a defined period.

### Batching and multiple operations

A document may contain several operations, and an HTTP batch may contain several documents. Both multiply the effect of one request. See [[GraphQL-Batching-and-Aliasing]]. Rate limits should count root fields or complexity points rather than HTTP requests. A mutation inside a batch still executes in order relative to other mutations in the same document.

### Auditing writes

An audit record for a mutation should contain the principal, root field, target identifier, old and new values for sensitive fields, the outcome, and a request id. It must not contain secrets. The record supports incident response and dispute resolution. Because GraphQL returns shaped results, the same mutation may be called from many clients; the audit record is the only reliable history.

### Choosing GraphQL for writes

Some teams use GraphQL for reads and REST or gRPC for high-value writes. That choice reduces the attack surface for mutations and lets existing transaction and audit infrastructure handle state changes. It is a legitimate design. The security requirements in this note still apply to any write operation exposed through GraphQL.

> [!note]+ What was not tested
>
> The resolvers and commands are lab illustrations written for this note. They were not executed. Response shapes depend on the installed GraphQL library.

### Worked example: a safe profile update mutation

A full example shows how the controls fit together. Consider a mutation `updateProfile(input: ProfileInput!): Profile`. The input type declares `displayName`, `bio`, and `avatarUrl`. It does not declare `role`, `ownerId`, `balance`, or `isVerified`. The resolver takes the principal from `info.context`, never from the input. It checks that the target profile is the principal's own profile. It validates the display name length, the bio length, and the avatar URL against an allowlist of image hosts. It starts a transaction, applies the changes, writes an audit record with the old and new display name, and returns a `Profile` object whose fields are authorized individually.

Now compare a flawed version. The input type includes `role` because an administrator screen reuses it. The resolver reads a `userId` argument from the document. It trims the display name but imposes no maximum length. It accepts any avatar URL, which the frontend later renders as an image and which a browser may follow as a request. It writes no audit record. This single mutation now has a property level authorization flaw, an object level flaw, a resource issue, an unsafe consumption issue, and an audit gap. Reviewing the SDL alone would reveal the first two problems; reviewing the resolver reveals the rest. This is why both reviews are necessary.

The safe version also handles retries. If the network fails after the write but before the response, the client may retry. Setting a display name to a fixed value is idempotent, so a retry is harmless. Appending to a bio is not. A mutation that appends needs an idempotency key or a version number so the second attempt is ignored.

### Query shape and data exposure

A query may ask for a field that returns a whole domain object. The resolver may have loaded every column from the database and handed the object to GraphQL. GraphQL returns only the requested fields, which feels safe. However, a field on that object that exists in the schema can be requested by any client. If a future developer adds an internal field to the type, it becomes public without a change to the query. The safe pattern is to build a dedicated result object containing only fields intended for the public schema, rather than returning a storage entity. This is the same DTO principle used in REST and described in [[API3-2023-Broken-Object-Property-Level-Authorization]].

### Logging operation identity accurately

Clients can label an operation anything they like. A document whose true effect is a deletion can name itself `GetReport`. A logging system that trusts `operationName` will record a harmless name. The server should derive identity from the parsed document: the operation type, the root field names, and the set of top-level fields. Log the client label separately as untrusted metadata. An alert rule that watches for delete root fields will then work regardless of what the client calls the operation.

### Choosing where to enforce limits

Read budgets and write limits can be applied in the gateway or in the GraphQL server. The gateway sees the request size and the HTTP method but not the parsed operation unless it has a GraphQL-aware parser. The server sees everything. A practical split is to enforce size and connection limits at the gateway, and operation and field limits in the server. Document the split so that no team assumes the other layer performs a check.

### Applied context

This section applies the ideas above to GraphQL queries and mutations. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses operation level behavior, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

Consider how this topic appears in an ordinary development task. A developer adds a small feature, runs it locally, and sees it work. The security question is what happens when a caller does something the developer did not intend. Build that unintended call in the lab: use a different principal, a different identifier, a larger value, or a field the user interface never sends. The mock exists so this question can be answered without risk.

Observe both the response and the server state. A denial is only meaningful if the positive control succeeded with the same setup. Confirm the positive control first. Then change one thing at a time so the cause of each difference is clear. A test that changes five values at once produces a result nobody can interpret.

After the behaviour is understood, write it down as a pair of cases: one expected to succeed and one expected to fail. Those two cases become the seed of an automated regression test. The effort of writing them is small compared with the cost of rediscovering the same defect later.

### What the client controls

A browser or mobile application is a convenient place to validate input, but it is not a trusted place. Every value it sends can be changed in transit. The server must treat each value as hostile even when it came from a well designed screen. This is why the same rule is often written twice: once to give the user a good experience and once to protect the API.

The distinction becomes important when two values are easy to confuse. A user identifier in the URL and a user identifier in a token are not equivalent. Only the token, after verification, is a trusted statement about who is calling. A value in a request body is a claim, not a fact.

Write the trust boundary explicitly in design documents. State which values are verified and where. A reviewer can then check the implementation against the statement. Without it, two teams can each assume the other validated a value, and the gap survives until an incident reveals it.

### Common mistakes in review

One recurring mistake is to test only the happy path. A request that succeeds with the right principal proves that the feature works. It says nothing about what happens with the wrong principal, the wrong object, or the wrong value. A security test is mostly a collection of negative cases.

Another mistake is to treat a status code as the whole result. A `200` response may hide a side effect, and a `403` may confirm that an object exists. Check the stored state and compare responses with a known missing case. Response differences are information even when access is denied.

A third mistake is to trust the labels in a request. An operation name, a client identifier, or a role claim that the client can set is a claim, not a verified fact. Derive security decisions from verified context. A reviewer who asks 'who chose this value' for each security relevant input will find most of the defects before they reach production.

### Operational checklist

Use these questions when a change touches this area. What new request values did the change introduce? Where are they validated? Which new operation or field became reachable? Who is allowed to use it? What happens when the value is missing, too large, or of the wrong type? Is the failure recorded with enough context to investigate?

Then ask about removal. When a version, route, or field is retired, is it removed from the running service and not only from the documentation? Is the sunset date enforced? Does a monitor report traffic to the retired path? Retirement is where many controls quietly expire, because attention moves to the new version.

Answer the questions in writing for significant changes. A short note attached to the change request is enough. The value is that a future reviewer can see the reasoning instead of reconstructing it.

## References

- [GraphQL specification — Queries and Mutations](https://spec.graphql.org/October2021/#sec-Query) — GraphQL Foundation. Accessed 2026-11-26.
- [GraphQL documentation — Queries and Mutations](https://graphql.org/learn/queries/) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API1 example with GraphQL mutation](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Strawberry GraphQL — Mutations](https://strawberry.rocks/docs/general/mutations) — Strawberry maintainers. Accessed 2026-11-26.
- [GraphQL over HTTP — Mutations and GET requests](https://graphql.org/learn/serving-over-http/) — GraphQL Foundation. Accessed 2026-11-26.
- [Stripe documentation — Idempotent requests](https://docs.stripe.com/api/idempotent_requests) — Stripe. Accessed 2026-11-26.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-26.
