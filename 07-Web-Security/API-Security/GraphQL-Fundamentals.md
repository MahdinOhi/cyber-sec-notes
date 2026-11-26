---
title: GraphQL Fundamentals
aliases:
  - GraphQL
tags:
  - web-security
  - api
  - graphql
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Fundamentals

> [!info]+ Key idea
>
> GraphQL is a query language for APIs that lets a client request exactly the fields it needs in one request. A single endpoint replaces many REST endpoints. This flexibility creates security work that REST frameworks often handle for us. Authorization must be applied per field, and query cost must be bounded to stop denial of service.

## 1. Fundamentals: what GraphQL is

GraphQL is a query language and runtime for APIs. Facebook developed it and released it publicly in 2015. The GraphQL Foundation now maintains it as an open specification. A client sends a document that describes the data it wants. The server validates the document against a schema and returns a JSON object that mirrors the shape of the query.

The main difference from REST is the number of endpoints. A REST API has many paths, such as `/users`, `/users/42`, and `/orders`. A GraphQL API usually exposes one path, such as `/graphql`, and the client states what it wants in the request body. The server resolves the request by calling functions called resolvers, which fetch data from databases or other services.

A second difference is field selection. In REST the server decides which fields a response contains. In GraphQL the client chooses. If the client needs only a user's name and email, it asks for those two fields. This reduces bandwidth and round trips. It also means the server must decide whether the client is allowed to see each field.

> [!note]+ Terminology
>
> A schema defines the types and operations that a GraphQL service supports. A query reads data. A mutation changes data. A subscription streams data over time. A resolver is a function that produces the value for a field. A field is a named piece of data in a type. An argument is a value passed to a field.

### 1.1 A simple query

```graphql
query {
  user(id: 42) {
    name
    email
  }
}
```

This document asks for the name and email of user 42. The response has the same shape.

```json
{
  "data": {
    "user": {
      "name": "Alice",
      "email": "alice@example.local"
    }
  }
}
```

The JSON response is illustrative, derived from the query shape. It is not captured output. The important observation is that the client chose the fields. If the client adds a field such as `passwordHash`, the server must refuse it through authorization. Field selection is a trust boundary.

### 1.2 Why GraphQL became popular

GraphQL solves real problems in client applications. A mobile app can fetch a complex screen in one request instead of five REST calls. Changes to the client do not require new server endpoints, as long as the schema already contains the needed fields. Strong typing gives developers autocomplete and early errors.

The security trade-off is that the attack surface moves from endpoints to fields and relationships. An attacker can craft a deeply nested query that forces the server to do a large amount of work. The note [[GraphQL-Query-Depth-and-Complexity]] explains this risk in detail.

## 2. Architecture and technical internals

### 2.1 The schema and type system

A GraphQL schema is a collection of type definitions. The Query type lists read operations. The Mutation type lists write operations. The Subscription type lists streaming operations. Custom types describe the objects that fields return.

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  role: String!
}

type Query {
  user(id: ID!): User
  users(limit: Int = 10): [User!]!
}

type Mutation {
  updateUser(id: ID!, name: String): User
}
```

This schema defines a `User` with four fields, two queries, and one mutation. The exclamation mark means the value cannot be null. The server validates every incoming document against this schema before running it. A query that asks for a field that does not exist is rejected. This validation is useful but it is not authorization. A valid query can still ask for a field that the caller should not see.

### 2.2 Execution flow

A GraphQL request passes through several stages.

```mermaid
flowchart TD
  A["Client sends GraphQL document"] --> B["Parse document into syntax tree"]
  B --> C["Validate document against schema"]
  C --> D["Apply depth and complexity limits"]
  D --> E["Authenticate and authorize fields"]
  E --> F["Resolvers fetch data"]
  F --> G["Server shapes JSON response"]
  G --> H["Response returns to client"]
```

The figure shows that validation and authorization are separate steps. A document can be syntactically valid and still be forbidden. Depth and complexity limits belong before resolvers run, because a huge query can exhaust resources before any authorization decision matters. The note [[GraphQL-Resolvers]] explains resolver behaviour.

### 2.3 Transport and request format

GraphQL is usually sent over HTTP POST with a JSON body. The body has a `query` field and an optional `variables` field.

```json
{
  "query": "query GetUser($id: ID!) { user(id: $id) { name email } }",
  "variables": { "id": "42" }
}
```

This request uses variables instead of embedding values in the query string. Variables help prevent injection and allow query caching. The server parses the JSON, extracts the document, and validates it. A common error is string-concatenating user input into the query text. That practice creates GraphQL injection. The note [[GraphQL-Input-Validation-and-Errors]] explains safe handling.

GraphQL can also be sent over GET, which places the query in the URL. GET requests are cacheable but limited in length. POST is preferred for complex queries. Either way the server must enforce the same controls.

### 2.4 Resolvers and the N+1 problem

Each field has a resolver. A resolver for `user` may query a database. A resolver for `posts` inside a user may query again for each user. A query that returns ten users with their posts can trigger eleven database calls. This is the N+1 problem, covered in [[GraphQL-N-1-Problem]]. Batching and caching reduce the cost. The security connection is availability. A query that triggers thousands of database calls is a denial of service vector even without malicious intent.

## 3. Security analysis

### 3.1 Attack surface

The GraphQL attack surface is different from REST.

- The schema, which advertises every type and field.
- Introspection, which lets a client ask the server for the schema at runtime.
- Query depth, which can create expensive nested requests.
- Query batching and aliases, which can repeat a field many times in one request.
- Resolvers, which may fetch data without checking permissions.
- Error messages, which can leak internal detail.

Introspection is covered in [[GraphQL-Introspection]]. Batching and aliasing are covered in [[GraphQL-Batching-and-Aliasing]]. Authorization is covered in [[GraphQL-Authorization]].

### 3.2 Root causes

GraphQL failures come from a few recurring causes.

1. The developer applies authorization at the top-level resolver only. A nested field bypasses the check.
2. The server exposes introspection in production, giving an attacker a complete map.
3. The server does not limit query depth or complexity, allowing resource exhaustion.
4. Errors include stack traces or resolver names, revealing internal structure.
5. Resolvers build database queries from strings instead of parameters.

Each cause has a specific control. Authorization must be applied at the field level. Introspection should be disabled or restricted in production. Limits must run before execution. Errors must be generic. Database access must use parameters.

> [!warning]+ Common mistake
>
> A frequent mistake is to think that a single GraphQL endpoint has a smaller attack surface than many REST endpoints. The opposite can be true. One endpoint exposes every field in the schema, and a client can combine fields in ways the developer never tested. Every field is a potential authorization decision.

### 3.3 Impact

A GraphQL flaw can expose private fields, enumerate objects through nested relationships, exhaust database capacity, or leak internal structure through errors. Because one request can do the work of many REST calls, a single malicious document can cause large damage.

### 3.4 Detection and prevention

Detection includes logging query text after normalising variables, alerting on deep or repeated queries, and monitoring resolver latency. Prevention follows a checklist.

1. Disable introspection in production or restrict it to authenticated administrators.
2. Enforce maximum query depth, complexity, and alias count.
3. Apply authorization at every field that returns protected data.
4. Use variables and parameterised queries in resolvers.
5. Return generic errors and log details privately.
6. Limit request body size and response size.
7. Test the schema with automated authorization checks.

## 4. Practical implementation

All examples use localhost. Illustrative output is labelled.

### 4.1 A vulnerable resolver and a secure resolver in Python

This example uses Strawberry, a Python GraphQL library that uses type hints.

```python
# INSECURE: no field-level authorization
import strawberry

@strawberry.type
class Query:
    @strawberry.field
    def user(self, id: int) -> str:
        return fetch_user_email(id)
```

The vulnerable resolver returns an email for any identifier, with no check on the caller. An attacker can enumerate identifiers and collect emails. The secure version adds a context object with the authenticated user and checks ownership.

```python
# SECURE: field-level authorization from trusted context
import strawberry
from graphql import GraphQLError

@strawberry.type
class Query:
    @strawberry.field
    def user(self, info: strawberry.Info, id: int) -> str:
        caller = info.context["user"]
        if caller is None:
            raise GraphQLError("unauthorized")
        if not owns_user(caller.id, id):
            raise GraphQLError("not found")
        return fetch_user_email(id)
```

The secure resolver reads the caller from `info.context`, which is populated by authentication middleware. It does not trust arguments from the client for identity. A common error is to put the caller identifier in a query variable and trust it. That would let the attacker choose another user. Install the libraries with `pip install strawberry-graphql` inside a local virtual environment.

### 4.2 Express.js with GraphQL and depth limiting

```javascript
const express = require('express');
const { graphqlHTTP } = require('express-graphql');
const { buildSchema, validate, parse, GraphQLSchema } = require('graphql');
const depthLimit = require('graphql-depth-limit');

const schema = buildSchema(`
  type Query { user(id: ID!): User }
  type User { id: ID!, name: String!, email: String! }
`);

const app = express();

app.use('/graphql', graphqlHTTP((req) => ({
  schema,
  graphiql: false,
  validationRules: [depthLimit(5)],
  context: { user: req.user },
  rootValue: {
    user: ({ id }) => {
      if (!req.user) throw new Error('unauthorized');
      if (!ownsUser(req.user.id, id)) throw new Error('not found');
      return fetchUser(id);
    }
  }
})));

app.listen(4000, '127.0.0.1');
```

This code disables GraphiQL, which is the interactive explorer and a form of introspection. It applies a depth limit of five through `graphql-depth-limit`. It passes a trusted user in the context and checks ownership in the resolver. The server listens on the loopback address. Install dependencies with `npm install express express-graphql graphql graphql-depth-limit`. An insecure alternative would enable GraphiQL in production and omit the depth rule. The secure version avoids both.

### 4.3 A curl test against the local service

```bash
curl -s -X POST http://127.0.0.1:4000/graphql \
  -H "Content-Type: application/json" \
  -d "{\"query\":\"{ user(id: 42) { name email } }\"}"
```

This command sends a GraphQL document to the local server. The `-s` flag silences progress output. The `-H` flag sets the content type. The `-d` flag carries the JSON body. Without a valid authenticated context, the illustrative response contains an error such as `{"errors":[{"message":"unauthorized"}]}`. This output is illustrative and not captured evidence. Verify the actual response against the running service.

## 5. Advanced topics

### 5.1 GraphQL in federated systems

Large organisations use federation, where multiple services each own part of a single schema. A gateway combines them. The note [[GraphQL-Architecture]] explains the architecture. Federation complicates authorization because a field may be resolved in a different service from the one that authenticated the caller. Trust between services must be explicit. Mutual TLS and signed internal tokens are common controls, covered in [[Mutual-TLS]] and [[Microservice-Authentication]].

### 5.2 Persisted queries

One defence against expensive or unexpected documents is persisted queries. The client sends an identifier instead of the query text. The server looks up an approved document and executes only that. This turns GraphQL into something closer to a fixed set of operations. It reduces attack surface and improves caching. The cost is flexibility. The note [[API-Security-Automation]] explains how schema and query tests fit into a build pipeline.

### 5.3 Subscriptions and streams

Subscriptions deliver data over a persistent connection, usually WebSocket. Authorization must be checked when the subscription starts and again for each event if permissions can change. Revocation is harder because the connection stays open. The note [[GraphQL-Subscriptions]] explains the model and its risks.

### 5.4 Research and current practice

The GraphQL Foundation publishes a security guidance page that emphasises depth limiting, authorization, and error handling. Researchers have demonstrated that alias-based amplification can multiply the cost of a query without increasing its depth. This is why depth limits alone are not enough. Complexity analysis must account for aliases and list sizes. The note [[GraphQL-Batching-and-Aliasing]] covers this topic.

> [!important]+ Key takeaway
>
> GraphQL gives clients precise control over the response shape. That power shifts security work to the server. Validate documents against the schema, limit depth and complexity, apply authorization at every field, use variables and parameterised resolvers, and return generic errors. A single endpoint can expose a large surface, so treat each field as a separate decision point.

## 6. Summary

GraphQL is a typed query language that lets a client request exact fields from one endpoint. A schema defines queries, mutations, subscriptions, and types. Resolvers fetch values. The execution pipeline parses, validates, limits cost, authorizes, and resolves. Security risks include field-level authorization gaps, exposed introspection, expensive nested queries, alias amplification, and verbose errors. Defences include field authorization from trusted context, disabled production introspection, depth and complexity limits, persisted queries, and generic errors. Examples in Python and Express.js show the controls in practice.

## 7. Extended analysis: executing and hardening a query

A GraphQL document is not a request for a fixed response. It is a program that the server executes. The server walks the selection set, calls a resolver for each field, and combines the results. Understanding this execution model explains why GraphQL security is different from REST security. In REST, an endpoint has a known response shape. In GraphQL, the client constructs the shape, and every field is a potential decision point.

Execution begins after parsing and validation. The validator checks that fields exist, arguments have the right types, and fragments are well formed. It does not check whether the caller may see a field. That check belongs in the resolver or in a directive applied to the field. A common mistake is to authorize only the top-level field. A client can request nested fields that the top-level resolver never sees, so each nested resolver must make its own decision. The note [[GraphQL-Authorization]] explains the pattern in detail.

The cost of a query is tied to its shape. A field that returns a list causes its child fields to resolve once per item. Ten users with five posts each can produce fifty resolver calls. Aliases can repeat the same field many times under different names, and fragments can hide repetition from a simple depth check. A query can therefore be shallow but expensive. Complexity analysis assigns a weight to fields and multiplies by list sizes. The note [[GraphQL-Query-Depth-and-Complexity]] explains the scoring. A depth limit alone is not enough.

The following commands exercise a local GraphQL service. They assume a server on the loopback address with introspection disabled and a depth limit enabled.

```bash
curl -s -X POST http://127.0.0.1:4000/graphql -H "Content-Type: application/json" -d '{"query":"{ user(id: 42) { name email } }"}'
curl -s -X POST http://127.0.0.1:4000/graphql -H "Content-Type: application/json" -d '{"query":"{ __schema { types { name } } }"}'
curl -s -X POST http://127.0.0.1:4000/graphql -H "Content-Type: application/json" -d '{"query":"{ a: user(id: 42) { name } b: user(id: 42) { name } }"}'
```

The first command asks for two fields. The second attempts introspection, which should be rejected or return an error when disabled. The third uses aliases to request the same field twice. The `-s` flag silences progress output, `-X` selects POST, and `-d` supplies the JSON body. Illustrative outcomes are a data object for the first query, an error for introspection, and a data object with both aliases for the third. These outcomes are not captured evidence. Verify them against the running service.

A useful exercise is to increase the level of nesting until the server rejects the query. The rejection should happen before resolvers run. If latency grows instead, the limit is applied too late. Another exercise is to send the same field under many aliases and observe whether the complexity score counts them. A service that counts only distinct fields is vulnerable to alias amplification. The note [[GraphQL-Batching-and-Aliasing]] covers the technique.

Error handling deserves equal care. A GraphQL response uses an `errors` array. A verbose error may reveal resolver names, file paths, or database messages. A secure server returns a short message and logs detail privately. Validation errors are an exception because the client needs to know what to fix, but even these should not expose internal schema details beyond declared fields. The note [[GraphQL-Input-Validation-and-Errors]] explains the balance.

| Control | Applied at | What it stops |
|---|---|---|
| Schema validation | Before execution | Unknown fields and wrong argument types |
| Depth limit | Before execution | Deeply nested queries |
| Complexity limit | Before execution | Alias and list amplification |
| Field authorization | Each resolver | Unauthorized data access |
| Variable usage | Client and server | Injection through query text |
| Introspection restriction | Server configuration | Schema mapping by attackers |
| Generic errors | Exception handler | Internal detail disclosure |

Defence in depth applies here as elsewhere. A depth limit does not authorize a field. A field check does not bound resource use. Persisted queries, described in the advanced section, add another layer by allowing only pre-approved documents. A team should choose the combination that fits its clients and then test each control in a local environment. The note [[GraphQL-Security-Testing]] explains a structured test approach.

A final consideration is operational visibility. GraphQL requests to a single endpoint are hard to distinguish in access logs. Log the operation name and a normalised query shape, not the full document with variables. A random operation name can be treated as suspicious. Rate limits should be based on complexity rather than request count. The note [[API-Logging]] explains the log fields that support detection.

## References

- [GraphQL specification - GraphQL Foundation](https://spec.graphql.org/) - GraphQL Foundation. Accessed 2026-11-26.
- [GraphQL Security - GraphQL Foundation](https://graphql.org/learn/security/) - GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) - OWASP. Accessed 2026-11-26.
- [Strawberry GraphQL documentation](https://strawberry.rocks/) - Strawberry project. Accessed 2026-11-26.
- [express-graphql documentation](https://github.com/graphql/express-graphql) - GraphQL project. Accessed 2026-11-26.
- [graphql-depth-limit](https://github.com/stems/graphql-depth-limit) - GraphQL community. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/) - OWASP. 2023. Accessed 2026-11-26.
- [GraphQL over HTTP - GraphQL Foundation](https://graphql.org/learn/serving-over-http/) - GraphQL Foundation. Accessed 2026-11-26.
