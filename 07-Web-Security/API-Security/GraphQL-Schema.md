---
title: "GraphQL Schema"
aliases:
  - GraphQL Schema
  - Schema Definition Language
tags:
  - web-security
  - api-security
  - graphql
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Schema

> [!info]+ Key idea
>
> The GraphQL schema is the contract between client and server. It lists every type, field, argument, and operation the server accepts. From a security view, the schema is the attack surface map: anything published in it can be requested by any client that can reach the endpoint.

## 1. Fundamentals

### What a schema is

A GraphQL schema is a collection of type definitions. It describes the data clients can ask for and the operations they can perform. A schema written in Schema Definition Language (SDL) is readable text:

```graphql
type User {
  id: ID!
  name: String!
  email: String
  role: String
}

type Query {
  user(id: ID!): User
  users(limit: Int = 20): [User!]!
}

type Mutation {
  updateName(id: ID!, name: String!): User
  deleteUser(id: ID!): Boolean
}
```

This block declares a `User` type with four fields, a `Query` type with two read operations, and a `Mutation` type with two write operations. The exclamation mark means non-null. A field without it may return null. SDL is not executable code; it is a description that a GraphQL runtime turns into behaviour by binding resolvers.

The schema matters because validation uses it. A client cannot ask for a field that is not declared. That sounds like protection, but it is not authorization. Every field a developer declares is a field an attacker may request. A field added for an internal tool is public unless the runtime blocks it.

### The type system in brief

GraphQL defines several kinds of type:

| Type kind | Purpose | Security relevance |
|---|---|---|
| Scalar | A leaf value such as `String`, `Int`, `ID`, `Boolean`, `Float` | Argument validation happens here |
| Object | A named collection of fields | Each field may have its own resolver and policy |
| Interface | A common set of fields implemented by several object types | A query may request interface fields on any implementing type |
| Union | One of several object types | The client cannot choose fields that are not on the returned type |
| Enum | A fixed set of values | Restricts input to a known list |
| Input | A structured argument object | The place where nested inputs can become very large |
| List | An ordered collection of another type | Multiplies work at execution time |
| Non-null | A wrapper that forbids null | Can turn one missing value into a whole-operation error |

A custom scalar deserves care. A scalar that accepts any string and passes it to a downstream system moves validation out of the schema and into the resolver. Defining a precise scalar, such as a validated email or a bounded string, puts the check in one place.

### Simple example of risk

A developer adds `passwordHash: String` to the `User` type for an administrative tool. The main GraphQL endpoint uses the same schema. Any client can now ask for `passwordHash` on any user they can reach. If object level authorization is weak, the hash leaks. If it is strong, an administrator can still leak it through a crafted query that the audit logs do not record. The field should not be in the public schema at all; the administrative tool should use a separate schema or a separate service.

> [!warning]+ A field in the schema is a field on the wire
>
> Do not assume the frontend will ignore a field. The client is attacker-controlled. Remove sensitive fields from the public schema instead of relying on callers not to ask for them.

### Terminology

| Term | Meaning |
|---|---|
| SDL | Schema Definition Language, the text format for type definitions. |
| Root type | `Query`, `Mutation`, or `Subscription`, the entry points of an operation. |
| Field | A named value on a type. |
| Argument | A named input to a field. |
| Directive | Metadata that changes how a field or type is processed. |
| Deprecation | Marking a field as old while keeping it available. |
| Schema registry | A store of schema versions used for comparison and governance. |

## 2. Technical Internals

### Building and validating a schema

A runtime builds an internal schema object from SDL or from code. It checks that every referenced type exists, that interfaces are implemented correctly, and that root types have fields. This is a build-time check, not a security check. A schema can be valid and still publish dangerous fields.

GraphQL.js and GraphQL Java expose a schema builder that accepts SDL. Strawberry and Graphene generate SDL from Python classes. In either case, the resulting schema is what clients see. A good practice is to print the generated SDL from the running service and store it as an artifact, so the reviewed contract matches what is deployed.

### Directives and where they help

A directive is declared with `@` and can annotate a type, field, or argument. Standard directives include `@deprecated`, `@include`, and `@skip`. Custom directives can implement policy. A common pattern is an `@auth(requires: ADMIN)` directive that wraps the field resolver and checks the principal before running it.

```graphql
directive @auth(requires: Role = USER) on FIELD_DEFINITION

enum Role {
  USER
  MANAGER
  ADMIN
}

type Mutation {
  promoteUser(id: ID!): User @auth(requires: ADMIN)
}
```

This block declares a custom directive with a default role and applies it to one mutation. The directive definition does not enforce anything by itself. The runtime must register a directive implementation that performs the check. A directive that is declared but not implemented is a silent failure, so tests must prove that an unauthorised caller is rejected.

### Input types and validation

Input objects group arguments. They can be nested, and nesting depth multiplies the work of validation and coercion. A schema can bound inputs with non-null constraints, enums, and custom scalars. A list argument can be limited by a custom scalar or by a rule in the execution layer, because GraphQL itself has no built-in maximum list length.

```graphql
input OrderFilter {
  status: StatusEnum
  createdAfter: DateTime
  customerIds: [ID!!]!
}
```

This input restricts `status` to an enum and uses non-null wrappers. It still allows an arbitrarily long `customerIds` list. The schema author must add a limit in the resolver or in validation middleware. See [[GraphQL-Input-Validation-and-Errors]].

### Schema execution flow diagram

```mermaid
flowchart TD
  S["Schema definition"] --> B["Runtime builds internal schema"]
  B --> V["Build-time validation"]
  V --> P["Publish contract to clients"]
  C["Client sends document"] --> Q["Validator checks against schema"]
  Q --> D{"Field and argument valid?"}
  D -- "No" --> E["Return validation error"]
  D -- "Yes" --> X["Executor calls resolvers"]
  X --> A["Field policy checks principal"]
  A --> R["Return shaped response"]
```

The diagram separates build-time checks from request-time checks. Build-time validation proves the schema is well formed. Request-time validation proves the document fits the schema. Neither proves the caller is allowed to see a field, which is the job of field policy.

### Schema versioning and deprecation

GraphQL has no URL version by default. Teams evolve a single schema by adding fields and marking old ones deprecated. A deprecated field remains callable until it is removed. That is convenient for clients but dangerous when the old field has weaker controls. A field should be removed when its deprecation date arrives, and the registry should enforce the date. Adding a new root field that duplicates an old one with better controls does not fix the old field.

## 3. Security Analysis

### Attack surface from the schema

The schema tells an attacker exactly which fields and arguments exist. With introspection enabled, the entire type system is available in one request. Without it, error messages and client code still reveal much of the surface. Because a single endpoint hosts all operations, the schema is effectively the API route table, argument list, and response model combined.

### Root causes

1. Sensitive fields are published in the public schema.
2. A field is added by code generation without review.
3. Custom directives are declared but not enforced.
4. Deprecated fields are never removed.
5. Input types allow unbounded lists or deeply nested structures.
6. The public and administrative schemas are the same.
7. The deployed schema differs from the reviewed one.

### Prerequisites and exploitation

An attacker obtains the schema, then searches for fields that look useful: `role`, `email`, `passwordHash`, `apiKey`, `internalId`, `admin`, `debug`, `export`. For each candidate, the attacker sends a small query and observes whether data returns. Mutations are tested with dummy identifiers. A field that returns a different error for an existing versus a missing identifier can be used for enumeration.

### Impact

Impact includes disclosure of sensitive fields, access to administrative operations, unauthorised state changes, and resource exhaustion through unbounded inputs. The impact of one field can be large if it returns a list of objects with nested sensitive fields.

### Detection and prevention

Prevention starts with schema review. Every new field needs a stated purpose, an owner, and an authorization decision. Generate the deployed SDL as an artifact and diff it against the previous version in the pipeline. Alert on new root fields, new sensitive field names, and fields that remain deprecated past their date. Automated tests call every field with a low-privilege principal and assert denial where required. See [[GraphQL-Security-Testing]] and [[API-Schema-Testing]].

> [!important]+ Review the generated schema, not only the source
>
> Code-first frameworks generate a schema from types. A base class change can publish a new field everywhere. Review the generated SDL from the running service.

## 4. Practical Implementation

### Local lab schema

```bash
python -m venv .venv
.venv\Scripts\activate
pip install strawberry-graphql fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service with the SDL shown earlier. Expected output is a local startup line, which is illustrative. All users are dummy records.

### Querying a dangerous field

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ user(id: 7) { id name role passwordHash } }"}'
```

The request asks for four fields including two that should not be public. Against a schema that publishes them, the response includes their values. Against a reviewed schema, validation fails with a field error. These are illustrative lab outcomes, not captured output.

### A schema diff check

```python
import requests

QUERY = """
query {
  __type(name: "User") {
    fields { name }
  }
}
"""
r = requests.post("http://127.0.0.1:8000/graphql",
                  json={"query": QUERY}, timeout=5)
fields = [f["name"] for f in r.json()["data"]["__type"]["fields"]]
forbidden = {"passwordHash", "apiKey"}
print("leaks:", sorted(forbidden.intersection(fields)))
```

This script asks the local mock which fields the `User` type exposes and intersects them with a small denylist. Install `requests` first. A safe schema prints an empty list. Printed output is an expected class, not captured output. If introspection is disabled, use the generated SDL artifact instead of this query.

### SDL review checklist

A review asks: which fields return secrets, which fields change state, which arguments control data selection, which lists lack bounds, which deprecated fields remain, and which directives are declared but not implemented. Each answer needs a name and a decision. A field with no clear purpose is removed.

## 5. Advanced Topics

### Schema registries and contract governance

A registry stores every published schema version with its owner and change history. Continuous integration fetches the candidate schema and compares it with the last approved version. Breaking changes are flagged. Security-sensitive changes, such as a new root mutation or a new field on a type that contains personal data, require an explicit approval. This process turns schema evolution into a reviewable activity instead of an implicit side effect of code changes.

### Separate public and administrative graphs

One strong design publishes a public schema for customers and a separate schema for internal administration, each with its own endpoint, identity provider, and network reachability. The two may share domain objects but not field definitions. This prevents the accidental publication of an administrative field. A gateway can enforce different authentication requirements on the two endpoints.

### Federation considerations

In a federated graph, each subgraph owns part of the schema. A type extension in one subgraph can add fields that another service must resolve. A field added by a subgraph becomes visible in the composed supergraph, so review must happen at composition time as well as in each service. The router must carry the authenticated context to every subgraph, and each subgraph must apply its own field policy. See [[GraphQL-Authorization]] and [[Service-Meshes]].

### Relationship to introspection

[[GraphQL-Introspection]] covers the built-in queries that describe the schema. A schema that is minimal and reviewed is less dangerous when introspection is enabled. A schema with sensitive fields must hide introspection in production, but hiding it does not remove the fields. The schema design is the primary control.

> [!note]+ What was not tested
>
> The SDL, script, and commands are lab illustrations written for this note. They were not executed. Field names and responses depend on the mock schema.

### Worked example: adding a field safely

Imagine a team needs to show an account balance in a mobile screen. The tempting change is to add `balance: Float` to the existing `User` type. That makes the field available on every query that returns a user, including queries from other clients and queries nested inside unrelated operations. A safer design adds a dedicated type such as `AccountSummary` with an explicit root field `myAccount: AccountSummary` that always resolves to the authenticated principal. There is no identifier argument, so an attacker cannot name another account. The field policy requires the `account:read` scope.

The comparison shows three principles. First, prefer a field that derives its target from the context over a field that accepts a caller-supplied identifier. Second, put a sensitive value on a narrow type rather than a widely reused one. Third, attach a declared authorization requirement that can be tested. If the product later needs to show another user's balance to an administrator, add a separate field with its own policy instead of adding an identifier argument to the original field.

This pattern also helps with audit logging. A request for `myAccount` is clearly a read of one's own data. A request for `account(id: ...)` could be anything, and the log must include the identifier and the decision to make sense later.

### Common schema anti-patterns

Several patterns appear repeatedly in reviews. A generic `data: JSON` scalar that returns an untyped object defeats validation and hides sensitive fields from the schema diff. A root field named `debug`, `internal`, or `admin` that is "only used by the operations team" is reachable by everyone. An enum that lists internal states gives an attacker a vocabulary for probing. A mutation that accepts a whole input object with fields such as `role` and `ownerId` recreates mass assignment inside GraphQL. A list field with no page size or cursor lets a client request every row.

Each anti-pattern has a direct correction. Replace the generic scalar with typed fields. Move internal operations to a separate endpoint. Keep internal states out of public enums. Build a dedicated input type containing only the fields a caller may set. Require pagination arguments with a server-enforced maximum. These corrections are small, and each one removes a class of findings.

### Testing the contract in continuous integration

A pipeline job fetches the generated SDL from a running test instance and compares it with an approved baseline. The job fails when a new root field appears without an owner annotation, when a field name matches a sensitive pattern, when a list field lacks a pagination argument, or when a deprecated field remains after its date. The check is mechanical, so it catches changes that a reviewer might overlook in a large diff.

A second job sends documents that request known sensitive field names and verifies that either validation rejects them or the field policy denies them. This catches the case where a field exists correctly for an authorized role but is reachable by an ordinary user. Together, the SDL diff and the behavioural tests cover both the contract and its enforcement.

### Who owns the schema

Because the schema is the public contract, it needs an owner beyond the individual developer adding a field. A small schema review board or a rotating reviewer can approve changes that touch root fields, input types with money or role fields, and any field on a type containing personal data. The review is fast when the checklist is short and the diff tool highlights the relevant lines. The goal is not bureaucracy; it is to make a dangerous publication require a deliberate act.

The same owner tracks deprecation. A field marked deprecated should have a removal date recorded in the registry. When that date passes, the pipeline fails until the field is removed or the date is renewed with a written reason. Without this discipline, deprecation becomes a permanent state and the schema grows without bound. A smaller schema is easier to review, easier to test, and harder to abuse.

### Applied context

This section applies the ideas above to the GraphQL schema. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses type and field exposure, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

Consider how this topic appears in an ordinary development task. A developer adds a small feature, runs it locally, and sees it work. The security question is what happens when a caller does something the developer did not intend. Build that unintended call in the lab: use a different principal, a different identifier, a larger value, or a field the user interface never sends. The mock exists so this question can be answered without risk.

Observe both the response and the server state. A denial is only meaningful if the positive control succeeded with the same setup. Confirm the positive control first. Then change one thing at a time so the cause of each difference is clear. A test that changes five values at once produces a result nobody can interpret.

After the behaviour is understood, write it down as a pair of cases: one expected to succeed and one expected to fail. Those two cases become the seed of an automated regression test. The effort of writing them is small compared with the cost of rediscovering the same defect later.

### What the client controls

A browser or mobile application is a convenient place to validate input, but it is not a trusted place. Every value it sends can be changed in transit. The server must treat each value as hostile even when it came from a well designed screen. This is why the same rule is often written twice: once to give the user a good experience and once to protect the API.

The distinction becomes important when two values are easy to confuse. A user identifier in the URL and a user identifier in a token are not equivalent. Only the token, after verification, is a trusted statement about who is calling. A value in a request body is a claim, not a fact.

Write the trust boundary explicitly in design documents. State which values are verified and where. A reviewer can then check the implementation against the statement. Without it, two teams can each assume the other validated a value, and the gap survives until an incident reveals it.

## References

- [GraphQL specification — Schema](https://spec.graphql.org/October2021/#sec-Schema) — GraphQL Foundation. Accessed 2026-11-26.
- [GraphQL documentation — Schemas and Types](https://graphql.org/learn/schema/) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Strawberry GraphQL — Schema](https://strawberry.rocks/docs/types/schema) — Strawberry maintainers. Accessed 2026-11-26.
- [Apollo Federation — Composing schemas](https://www.apollographql.com/docs/federation/federation-spec/) — Apollo. Accessed 2026-11-26.
- [GraphQL Java — Schema generation](https://www.graphql-java.com/documentation/schema/) — GraphQL Java. Accessed 2026-11-26.
- [CWE-200: Exposure of Sensitive Information to an Unauthorized Actor](https://cwe.mitre.org/data/definitions/200.html) — MITRE. Accessed 2026-11-26.
- [PortSwigger — GraphQL security testing](https://portswigger.net/web-security/graphql) — PortSwigger. Accessed 2026-11-26.
