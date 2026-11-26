---
title: "GraphQL Architecture"
aliases:
  - GraphQL Architecture
tags:
  - web-security
  - api-security
  - graphql
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Architecture

> [!info]+ Key idea
>
> GraphQL is an API style where the client describes the shape of the data it wants and the server executes that description against a schema. The architecture has a parser, a validator, an executor, and resolvers that fetch data. Each of these components is a security boundary.

## 1. Fundamentals

### What GraphQL is

GraphQL is a query language for APIs and a runtime for executing those queries. A client sends a document that names the fields it wants. The server checks the document against a schema, then runs functions called resolvers to produce each field. The response has the same shape as the request.

This differs from REST (Representational State Transfer), where the server defines fixed endpoints that return fixed shapes. In REST, the client calls `/api/users/7` and receives whatever the server decided to include. In GraphQL, the client calls one endpoint, usually `/graphql`, and asks for `id`, `name`, and `email` explicitly. If it wants the user's orders as well, it asks for those in the same request.

The model was published by Facebook in 2015 and later became an open specification maintained by the GraphQL Foundation. It is transport agnostic: HTTP (Hypertext Transfer Protocol) is common, but the same document can travel over WebSocket (a protocol that provides full-duplex communication over a single connection) or another channel.

### Why the architecture matters for security

A REST API has many endpoints, each with a small handler. A GraphQL API often has one endpoint and many fields. That concentration changes the security model in four ways:

1. The attack surface is described by the schema rather than by a route table. A sensitive field in the schema is reachable by any client that can send a document.
2. The client controls the shape of the work. One small HTTP request can ask for hundreds of fields and many nested objects.
3. Authorization decisions happen per field, not per endpoint. A mistake in one resolver exposes one field.
4. Errors are part of the response format, which makes accidental information disclosure easy.

Each of these is explored in later notes: [[GraphQL-Schema]], [[GraphQL-Queries-and-Mutations]], [[GraphQL-Resolvers]], [[GraphQL-Authorization]], [[GraphQL-Query-Depth-and-Complexity]], [[GraphQL-Input-Validation-and-Errors]], and [[GraphQL-Security-Testing]].

### Simple example

A local client sends:

```graphql
query {
  user(id: 7) {
    id
    name
    orders { id total }
  }
}
```

The server parses the document, validates that `user`, `id`, `name`, and `orders` exist in the schema, then executes resolvers. The `user` resolver loads a record. The `orders` resolver loads related records. The response nests them in one object.

> [!warning]+ One endpoint does not mean one set of permissions
>
> A single `/graphql` URL may expose hundreds of operations with very different privileges. Treat each field and each mutation as a separate function for authorization purposes.

### Terminology

| Term | Meaning |
|---|---|
| Schema | The type system that defines what clients may ask for. |
| Document | The text a client sends. |
| Operation | A query, mutation, or subscription inside a document. |
| Resolver | A function that produces the value of one field. |
| Execution context | The shared state for one request, including the authenticated principal. |
| Data loader | A batching helper that groups repeated lookups into one call. |
| Introspection | A built-in query that describes the schema. |

## 2. Technical Internals

### The execution pipeline

GraphQL execution has four stages:

1. Parse: convert the document text into an abstract syntax tree.
2. Validate: check the tree against the schema, including field names, argument types, and fragment rules.
3. Coerce variables: convert supplied variable values to the declared types.
4. Execute: walk the tree, calling resolvers and assembling the result.

Security controls attach at different stages. Size and depth limits attach before parsing or immediately after it. Validation rejects unknown fields. Authorization attaches at execution time, either in field resolvers or in a directive that wraps them. Complexity analysis often runs between validation and execution.

```mermaid
flowchart TD
  C["Client sends GraphQL document"] --> L["Enforce size and depth limits"]
  L --> P["Parse document to syntax tree"]
  P --> V["Validate against schema"]
  V --> X{"Valid document?"}
  X -- "No" --> E["Return errors"]
  X -- "Yes" --> Q["Compute complexity and cost"]
  Q --> A{"Within budget?"}
  A -- "No" --> E
  A -- "Yes" --> D["Execute resolvers with context"]
  D --> R["Assemble and return response"]
```

The diagram places cheap rejection gates before expensive execution. A document that is too large or too deep never reaches a resolver. Complexity analysis sits between validation and execution because it needs the parsed tree and schema but should run before any data is fetched.

### Transport and server architecture

Most deployments accept `POST /graphql` with a JSON body containing `query`, `operationName`, and `variables`. Some also accept GET for simple queries, which places the document in the URL and creates logging risks. Subscriptions usually use WebSocket. A gateway may sit in front of the GraphQL server and apply rate limits, token validation, and response caching. The gateway cannot understand field level policy unless it parses the document.

The server framework handles the transport layer. GraphQL Java, GraphQL.js, Graphene for Python, and Strawberry for Python implement the specification. The application supplies the schema and the resolvers. Security code usually lives in middleware, directives, or a context object.

### The context object and identity

Every resolver receives a context object. The context is the right place to put the validated principal, the request id, and the data loader instances. The principal must be derived from the validated token before execution begins. A resolver that reads identity from a variable supplied by the client defeats the whole model. A local mock illustrates the correct shape:

```python
# Local illustration of context construction
def build_context(request):
    principal = verify_token(request.headers.get("Authorization", ""))
    return {
        "principal": principal,
        "request_id": request.headers.get("X-Request-Id", "lab"),
        "loaders": make_data_loaders(),
    }
```

This function depends on a lab `verify_token` function and a `make_data_loaders` helper. It returns a dictionary that every resolver receives. The key security property is that the principal comes from the verified token, not from the document. Expected output is a context containing an authenticated identity.

### Resolver tree and data sources

Execution walks the query tree top down. Each field resolver may call a database, an HTTP service, or a cache. A nested query can therefore produce many backend calls. The N plus one problem, covered in [[GraphQL-N-1-Problem]], arises when a list of items triggers one extra lookup per item. Data loaders batch those lookups into one call per tick of the event loop.

Because resolvers can call anything, they are also a place where server-side request forgery can occur if a resolver fetches a caller-supplied URL. See [[API7-2023-Server-Side-Request-Forgery]].

### Schema-first versus code-first

In a schema-first design, developers write a Schema Definition Language file and bind resolvers to it. In a code-first design, the schema is generated from typed code. Both can be secure. Schema-first makes the published contract easy to review; code-first keeps types and resolvers close together. The risk in code-first designs is that a new type automatically becomes part of the public schema without a review.

## 3. Security Analysis

### Attack surface

The attack surface is the schema plus the execution engine. An attacker can send any operation that validates against the schema, choose aliases and fragments, supply variables of the declared types, and nest fields to the allowed depth. Fields that exist only for internal use are still reachable. Inputs that are not used by the frontend are still accepted.

### Root causes of GraphQL security incidents

1. A field exists in the schema but has no field level authorization.
2. A query can be made arbitrarily deep or wide, consuming CPU and memory.
3. Errors include stack traces, internal field names, or database messages.
4. Introspection is enabled in production, publishing the entire type system.
5. Resolvers trust variable values without validation.
6. Batching lets many operations arrive in one HTTP request, defeating request counters.
7. A mutation is treated as a query because the client can rename the operation.
8. Data exposure through over-fetching: a resolver returns an object with extra fields that the schema does not declare, and a later schema change exposes them.

### Prerequisites

An attacker needs access to the GraphQL endpoint and knowledge of the schema. Introspection provides the schema directly when enabled. When it is disabled, attackers guess common field names, read frontend code, use error messages that suggest valid fields, or use a tool that validates candidate names against the server. See [[GraphQL-Introspection]].

### Exploitation examples

A deeply nested query requests friends of friends of friends and multiplies work at each level. An aliased query asks for the same expensive field under fifty names. A batch array carries twenty operations in one request. A mutation named `deleteDocument` receives an identifier belonging to another user, which is a form of BOLA. A field error reports an internal exception with a file path. Each of these maps to a note in this section.

### Impact

Impact ranges from information disclosure and unauthorised data modification to denial of service and full account takeover. Because a single endpoint carries many operations, one weak resolver can expose data that the rest of the API protects well.

### Detection and prevention

Detection relies on query logging: record the operation name, depth, complexity score, field names, principal, and outcome. Alert on rejected queries and on queries that repeat a field many times. Prevention combines a schema that contains only necessary fields, field level authorization, depth and complexity limits, disabled introspection in production, strict input validation, and generic errors. See [[GraphQL-Security-Testing]] for a test workflow.

## 4. Practical Implementation

### Running a local GraphQL mock

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn strawberry-graphql requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This sets up a loopback GraphQL server with a small schema for users and orders. The expected Uvicorn startup line is illustrative. All records are dummy data stored in memory.

### A minimal schema

```python
# Local Strawberry GraphQL schema illustration
import strawberry

@strawberry.type
class User:
    id: int
    name: str

@strawberry.type
class Query:
    @strawberry.field
    def user(self, id: int) -> User:
        return build_user_from_lab_db(id)

schema = strawberry.Schema(query=Query)
```

This code defines a `User` type and a `Query` type with one field. The `@strawberry.field` decorator publishes the field in the schema. The `build_user_from_lab_db` helper is a lab function. The expected behaviour is that a query for `user(id: 7)` returns a dummy user. No security controls are present in this minimal example; they are added as middleware and field policy in later notes.

### Sending a document with curl

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"query { user(id: 7) { id name } }"}'
```

The `-X POST` sets the method, `-H` declares JSON, and `-d` supplies the document. A successful response is a JSON object with a `data` key. These are illustrative expectations, not captured output. Run the command in your own lab to record the real response.

### A Python client check

```python
import requests

QUERY = "query { user(id: 7) { id name } }"
r = requests.post("http://127.0.0.1:8000/graphql",
                  json={"query": QUERY}, timeout=5)
print(r.status_code)
print("errors" in r.json())
```

This script sends the document to the loopback server and checks for an `errors` key. Install `requests` first. An expected result is status `200` and no errors for a valid document. Printed values are illustrative classes, not captured output.

## 5. Advanced Topics

### Gateway-aware GraphQL security

A general API gateway cannot authorise individual fields without parsing the document. Some gateways add a GraphQL-aware policy layer that can inspect operation names and field paths. This enables rate limits per field and blocking of introspection at the edge. The deeper alternative is to enforce everything in the GraphQL server, where the schema and context are available. A layered design uses the gateway for coarse limits and the server for precise policy.

### Federation and distributed schemas

GraphQL federation splits one logical graph across several services. A gateway composes subgraphs into a supergraph and routes each field to the owning service. Security becomes harder because the context and policy must travel with the request. A field authorised at the gateway may be fetched from a service that trusts the gateway completely. That trust must be enforced with authenticated service identity and tight network policy. See [[Service-to-Service-Authorization]] and [[Service-Meshes]].

### Caching and persistence

Responses can be cached only when the result is public or when the cache key includes the identity and the full document variables. Automatic Persisted Queries replace a document with a hash, reducing request size and limiting clients to known documents. This is a security benefit because an attacker can no longer send arbitrary documents, but it does not remove the need for field authorization.

### Operational trade-offs

GraphQL gives clients flexibility, which is useful for mobile applications with varying screen sizes. That flexibility is also the source of resource risk. Teams that need strict control may prefer REST for high-risk operations such as payments and use GraphQL for read-heavy views. Mixing the two is legitimate and often safer than forcing every operation into one style.

> [!note]+ Unverified items
>
> The code and commands are lab illustrations written for this note. They were not executed. Package versions and response shapes depend on the installed libraries.

### Tracing a request through every component

A concrete trace helps explain why security controls cannot live in only one place. A client posts a document to `/graphql`. The transport layer reads a bearer token and validates it, producing a principal. The size limit rejects documents above a threshold. The parser builds a tree. The validator checks field names and argument types against the schema. A complexity analyser walks the tree and calculates a score from field counts and list sizes. If the score is above the budget, the request is rejected before execution.

Execution begins. Each field resolver receives the parent value, the arguments, the context, and information about the current field. The top-level resolver loads a user record. A child resolver loads orders for that user. A data loader groups repeated lookups. Each resolver that touches sensitive data asks the authorization layer whether the principal may read the field. If a resolver calls an external service, the outbound call is subject to the same validation and timeouts as any other integration.

The response builder collects field values into a tree that mirrors the request. If a resolver raised an error, the error is formatted according to the configured policy. A generic error with a path and a correlation id is safe. A raw exception with a stack trace is not. Finally, the response passes through the gateway, which may apply caching rules and logging. Every arrow in this sequence is a place where a decision is made, and each decision needs an owner.

### What the client controls and what it does not

A useful mental model divides the request into client-controlled and server-owned parts. The client controls the document text, operation name, variables, aliases, fragments, and headers. It does not control the schema, the resolvers, the context construction, or the authorization policy. Security bugs appear when the boundary moves in the wrong direction: a resolver reads identity from a variable, a field is added to the schema for convenience, or an error includes internal state.

The design goal is to keep the boundary sharp. The schema is the contract and should be reviewed like code. The context is built from verified inputs before execution. Resolvers never trust arguments for security decisions. Errors reveal operation paths but not implementation details. When a team follows these four rules, the flexible query model remains manageable. When a team breaks them, GraphQL becomes a way to expose internal objects directly.

### Operational visibility

Because all operations share one endpoint, request counts alone tell little. Monitor by operation name, root field, depth, and complexity. Record which resolvers were slow and which data sources were called. A dashboard that shows only HTTP status codes will miss a costly query that returns `200`. See [[GraphQL-N-1-Problem]] for a concrete example of a query that looks harmless at the HTTP layer and expensive at the data layer.

A practical logging record contains a request id, the authenticated subject, the resolved operation type and name, the root fields, the computed depth and complexity, and the outcome. It does not contain variable values that may hold personal data or secrets. With these fields, an investigator can reconstruct which documents a client sent without exposing the data itself. A separate audit record covers mutations with business impact. Together they support both security investigation and product debugging.

### Applied context

This section applies the ideas above to GraphQL architecture. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses the parse, validate, and execute pipeline, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

A useful way to fix the ideas in this note is to build a tiny end to end scenario. Start two dummy principals on the loopback mock and give each one a small object. Walk the scenario once with the correct principal and observe the expected result. Then walk it again with the other principal and observe the difference. The contrast is the lesson: a control is real only when the wrong principal is denied.

Write down each step before you send it. Record the request method, the path, the headers that carry identity, and the body. After each request, check the stored state as well as the status code. A response can be polite while a change still happened. This habit of checking state separates a careful test from a quick probe.

Repeat the scenario after you apply a fix. The same two requests should now produce different results. Keep both recordings as a regression pair. Future changes can then be compared against a known good and a known bad case, which makes review faster and less subjective.

### What the client controls

It helps to separate values the client controls from values the server owns. The client controls the document or request body, the headers it sends, the query string, the chosen method, and the order of operations. The server owns the schema, the policy, the identity derived from a validated credential, and the state stored in the database. Security failures appear when a server-owned decision is moved into the client or derived from a client-controlled value.

A frontend may hide a button, omit a field, or validate a number before sending it. None of that is a security control. An attacker does not use that frontend. They send requests directly. Every rule that matters must be enforced again on the server, using a principal that the client cannot choose.

When you review a feature, list the client-controlled values first. For each one, ask where the server validates it and which decision depends on it. A value that reaches a database query, a redirect, an outbound request, or a response field without a clear check is a candidate finding. This simple inventory of inputs and decisions catches more issues than a checklist of attack names.

## References

- [GraphQL specification](https://spec.graphql.org/) — GraphQL Foundation. Accessed 2026-11-26.
- [GraphQL documentation — Introduction](https://graphql.org/learn/) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Strawberry GraphQL documentation](https://strawberry.rocks/docs) — Strawberry maintainers. Accessed 2026-11-26.
- [GraphQL over HTTP specification](https://graphql.org/learn/serving-over-http/) — GraphQL Foundation. Accessed 2026-11-26.
- [Apollo Federation documentation](https://www.apollographql.com/docs/federation/) — Apollo. Accessed 2026-11-26.
- [PortSwigger — GraphQL security testing](https://portswigger.net/web-security/graphql) — PortSwigger. Accessed 2026-11-26.
- [CWE-668: Exposure of Resource to Wrong Sphere](https://cwe.mitre.org/data/definitions/668.html) — MITRE. Accessed 2026-11-26.
