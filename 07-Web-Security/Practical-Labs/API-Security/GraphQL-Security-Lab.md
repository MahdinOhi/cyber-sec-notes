---
title: GraphQL Security Lab
aliases:
  - GraphQL Query Limits Laboratory
  - GraphQL Hardening Lab
tags:
  - web-security
  - api-security
  - graphql
  - lab
type: lab
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Security Lab

> [!info]+ Key idea
>
> GraphQL gives clients great flexibility, and that flexibility is also the attack surface. A single request can ask for deeply nested data, repeat a costly field with aliases, or read the whole schema through introspection. This lab adds depth limits, complexity budgets, pagination caps, and resolver authorization to a local GraphQL service.

GraphQL is a query language for APIs in which the client describes the shape of the response it wants. A schema defines the types and fields that are available. A resolver is the function that fetches the value of a field. Because one request can expand into many resolver calls, GraphQL needs resource controls that REST APIs do not. Read [[GraphQL-Security-Issues]], [[GraphQL-Query-Depth-and-Complexity]], and [[GraphQL-Batching-and-Aliasing]] first.

## Title

GraphQL Security Lab: enforcing query depth, complexity, pagination, introspection, and authorization limits on a local service.

## Objective

You will run a small local GraphQL service in two modes. In the first mode a deeply nested query and an aliased query succeed without limit. In the second mode the same queries are rejected. You will explain each control and map the unrestricted version to API4:2023.

## Difficulty

Intermediate to advanced. You need basic Python and a little GraphQL syntax. The lab explains each query line by line.

## Learning Outcomes

After this lab you can:

1. Write a simple GraphQL query with fields, arguments, and aliases.
2. Explain why deep nesting is expensive on the server.
3. Explain how aliasing multiplies resolver calls in one request.
4. Implement a maximum depth validation rule.
5. Implement a complexity budget that counts requested fields.
6. Disable introspection for a production-like mode.
7. Cap pagination arguments and authorize inside resolvers.
8. Map unrestricted resource consumption to the correct API Security Top 10 2023 category.

## Prerequisites

- Python 3.11+ with a virtual environment.
- The `graphql-core` and `httpx` packages.
- Basic familiarity with JSON.
- Reading of [[GraphQL-Fundamentals]] and [[GraphQL-Schema]] is helpful.
- A local machine with port 8500 free.

## Required Tools

| Tool | Purpose |
|---|---|
| Python 3.11+ | Runs the local GraphQL service |
| graphql-core | Parses, validates, and executes queries |
| `httpx` | Sends queries over HTTP |
| FastAPI and uvicorn | Serves the HTTP endpoint |
| Browser or `curl` | Sends manual queries |

`graphql-core` is a reference implementation of the GraphQL specification in Python. A validation rule is a check that runs after parsing and before execution.

## Software Versions

- Python 3.11.8 or newer.
- graphql-core 3.2 or newer.
- FastAPI 0.110 or newer.
- uvicorn 0.27 or newer.
- httpx 0.27 or newer.

Check the installed version with `python3 -c "import graphql; print(graphql.version)"`. Validation rule interfaces are stable in 3.2 but confirm with the documentation if you use a different release.

## Lab Architecture

One HTTP endpoint accepts GraphQL queries. Two modes share the same schema. The vulnerable mode places no limit on depth, complexity, or introspection. The secure mode runs validation rules before execution and caps arguments inside resolvers.

```mermaid
flowchart TD
  A["HTTP POST with GraphQL query"] --> B["Parse to AST"]
  B --> C{"Validation rules"}
  C -- "depth ok and budget ok" --> D["Execute resolvers"]
  C -- "limit exceeded" --> E["Return errors without executing"]
  D --> F["Return JSON data"]
```

The abstract syntax tree, shortened to AST, is a tree representation of the query text. Validation walks that tree before any resolver runs. Rejecting a query at this stage costs little. Executing it and then failing would already have consumed resources.

## Environment Setup

1. Activate the virtual environment and install packages.

```bash
cd ~/websec-lab/rest-api
source .venv/bin/activate
pip install "graphql-core>=3.2" "fastapi>=0.110" "uvicorn>=0.27" "httpx>=0.27"
```

2. No database is needed. Resolvers return small dummy lists held in Python.

## Safety Requirements

> [!warning+] Keep queries local
>
> Send all queries to `127.0.0.1:8500`. Do not send crafted GraphQL queries to any public endpoint. A deeply nested query against a system you do not own is a denial-of-service attempt.

- Use only dummy users and dummy posts.
- Keep burst sizes modest and depth under twenty during tests.
- Stop the service after the lab.
- Take a VM snapshot first if you use a virtual machine.

## Step-by-Step Procedure

1. Start the service in vulnerable mode.
2. Send a normal query and record that it works.
3. Send an introspection query and record that the schema is exposed.
4. Send a nested query with depth above the intended limit and record that it succeeds.
5. Send an aliased query that repeats the expensive field twenty times and record that it succeeds.
6. Restart in secure mode and repeat steps 2 to 5. Record rejections.
7. Test pagination caps and per-field authorization.
8. Explain why each control matters.

## Commands and Code

The service file defines the schema and both modes.

```python
# graphql_lab.py - local GraphQL service with switchable hardening
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from graphql import (
    build_schema, graphql, parse, validate, specified_rules,
    ValidationRule, GraphQLError, visit,
)

MODE = "vulnerable"  # change to "secure" for the second half
MAX_DEPTH = 4
MAX_FIELDS = 12

schema = build_schema("""
  type Post { id: ID!, title: String!, body: String! }
  type User { id: ID!, name: String!, posts: [Post!]! }
  type Query {
    users(limit: Int = 10): [User!]!
    user(id: ID!): User
  }
""")

DUMMY_USERS = [
    {"id": "1", "name": "Alice", "role": "user",
     "posts": [{"id": "10", "title": "Hello", "body": "dummy one"}]},
    {"id": "2", "name": "Bob", "role": "admin",
     "posts": [{"id": "11", "title": "Secret", "body": "dummy two"}]},
]

def resolve_users(_root, info, limit=10):
    # FIX: pagination is capped inside the resolver
    safe_limit = min(max(limit, 1), 5) if MODE == "secure" else limit
    return DUMMY_USERS[:safe_limit]

def resolve_user(_root, info, id):
    for u in DUMMY_USERS:
        if u["id"] == str(id):
            # FIX: authorization inside the resolver
            if MODE == "secure" and u["role"] == "admin":
                raise GraphQLError("Not authorized for this user")
            return u
    return None

def resolve_posts(user, info):
    return user["posts"]

schema.get_type("Query").fields["users"].resolve = resolve_users
schema.get_type("Query").fields["user"].resolve = resolve_user
schema.get_type("User").fields["posts"].resolve = resolve_posts

class DepthLimitRule(ValidationRule):
    def __init__(self, context, max_depth=MAX_DEPTH):
        super().__init__(context)
        self.max_depth = max_depth
        self.depth = 0

    def enter_selection_set(self, node, *_args):
        self.depth += 1
        if self.depth > self.max_depth:
            self.report_error(GraphQLError(
                f"Query exceeds maximum depth of {self.max_depth}"))

    def leave_selection_set(self, node, *_args):
        self.depth -= 1

class NoIntrospectionRule(ValidationRule):
    def enter_field(self, node, *_args):
        if node.name.value.startswith("__"):
            self.report_error(GraphQLError("Introspection is disabled"))

def count_fields(document):
    total = 0
    class Counter:
        def enter_field(self, node, *_args):
            nonlocal total
            total += 1
    visit(document, Counter())
    return total

def complexity_rule_factory(budget=MAX_FIELDS):
    class ComplexityRule(ValidationRule):
        def __init__(self, context):
            super().__init__(context)
            doc = context.document
            if count_fields(doc) > budget:
                self.report_error(GraphQLError(
                    f"Query exceeds complexity budget of {budget}"))
    return ComplexityRule

def run_query(query, variables=None):
    document = parse(query)
    rules = list(specified_rules)
    if MODE == "secure":
        rules = [DepthLimitRule, NoIntrospectionRule, complexity_rule_factory()]
    errors = validate(schema, document, rules)
    if errors:
        return {"errors": [e.formatted for e in errors]}
    result = graphql(schema, query, variable_values=variables)
    payload = {}
    if result.data is not None:
        payload["data"] = result.data
    if result.errors:
        payload["errors"] = [e.formatted for e in result.errors]
    return payload

app = FastAPI()

@app.post("/graphql")
async def endpoint(request: Request):
    body = await request.json()
    return JSONResponse(run_query(body.get("query", ""), body.get("variables")))
```

In vulnerable mode the rule list is the default specification rules only. Those rules check correctness, not cost. In secure mode three extra rules are added. `DepthLimitRule` counts nested selection sets. `NoIntrospectionRule` rejects any field whose name begins with the reserved double underscore prefix. `ComplexityRule` counts every field occurrence, including aliases.

Start the service.

```bash
uvicorn graphql_lab:app --host 127.0.0.1 --port 8500
```

Send a normal query.

```bash
curl -s -X POST http://127.0.0.1:8500/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ users(limit:2) { name posts { title } } }"}'
```

Send an introspection query.

```bash
curl -s -X POST http://127.0.0.1:8500/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ __schema { queryType { name } } }"}'
```

Send a deeply nested query. The `posts` field is repeated at increasing depth in this small schema only to a point, so the lab also uses a wide aliased query to show cost growth.

```bash
curl -s -X POST http://127.0.0.1:8500/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ a:users(limit:5){name posts{title}} b:users(limit:5){name posts{title}} c:users(limit:5){name posts{title}} }"}'
```

An alias is a client-chosen name followed by a colon and a field. Here `a`, `b`, and `c` are aliases for the same `users` field. The server executes the resolver three times in one request. An attacker can add dozens of aliases to multiply work.

## Expected Output

The following output is illustrative. It shows the expected shape, not captured data.

In vulnerable mode the normal query returns dummy data.

```json
{"data":{"users":[{"name":"Alice","posts":[{"title":"Hello"}]},{"name":"Bob","posts":[{"title":"Secret"}]}]}}
```

The introspection query returns the query type name, revealing part of the schema. In secure mode the same query returns an error without data.

```json
{"errors":[{"message":"Introspection is disabled"}]}
```

The aliased query in vulnerable mode returns three copies of the list. In secure mode a single error is returned before execution.

```json
{"errors":[{"message":"Query exceeds complexity budget of 12"}]}
```

The capped pagination query in secure mode returns at most five users even if `limit: 100` is requested. The admin user query returns an authorization error.

## Technical Explanation

GraphQL executes one request by walking the query tree. Every field may call a resolver, and every resolver may read a database or call another service. A client controls the shape of that tree. That is the source of the resource risk.

Depth is the number of nested selection sets. A query such as `users { posts { comments { author } } }` has four levels. If each level returns many objects, the total work grows roughly as the product of the list sizes. A depth limit rejects queries beyond a fixed number of levels. The validation rule increments a counter when it enters a selection set and decrements it when it leaves.

Complexity is the total number of fields requested, counted with aliases. A query with twenty aliases for an expensive field costs twenty resolver calls. A complexity budget rejects a query when the count exceeds a threshold. The budget is a coarse but effective control because it is computed before execution.

Introspection is a GraphQL feature that lets a client ask the server for its own schema. It is valuable during development and for legitimate tooling. In a production API it gives an attacker a complete map of fields and types, which speeds up reconnaissance. Disabling it is common. Note that hiding the schema is not authorization; a guessed field still reaches the resolver.

Pagination caps limit the number of objects returned per list field. Without a cap, a client can request `limit: 1000000` and force a huge response. The resolver clamps the argument to a maximum before using it. Authorization inside the resolver is the final gate. A field-level check is better than relying on the client to avoid a field.

The rules run after parsing and before execution. That ordering is important. Rejecting a bad query costs a small parse and validation step. Executing it first would consume the resources you are trying to protect.

## Security Analysis

The main weakness is unrestricted resource consumption, API4:2023. Exposed introspection also relates to API8 Security Misconfiguration and to API9 Improper Inventory Management because it reveals the API surface. Missing resolver authorization relates to API1 and API5.

The threat actor is any client that can reach the endpoint. GraphQL is often served through a single route, so a web proxy that only inspects paths cannot see the difference between a cheap and an expensive query. The prerequisite is knowing the schema, which introspection may provide. The impact is denial of service, high infrastructure cost, and unauthorized data access.

Detection includes logging query complexity scores and depth for every request. A sudden shift toward deep or aliased queries is a signal. Rate limiting by cost rather than by request count is more effective for GraphQL. See [[API-Rate-Limiting-Lab]] for the general technique.

Prevention layers several controls. Set a depth limit and a complexity budget. Disable introspection in production. Cap list arguments. Authorize in resolvers. Add a global timeout so a slow query cannot hold a worker forever. Apply cost-based rate limits at the gateway.

Limitations: the depth rule in this lab is a teaching implementation. Production systems often use maintained libraries such as `graphql-depth-limit` for Node.js or framework-specific extensions. Also, a complexity budget based only on field count ignores the cost of a single expensive resolver; assign weights to costly fields for a better model.

## Verification

Use a script that runs both modes and asserts the secure behaviour.

```python
# verify_graphql.py - asserts secure mode rejects expensive queries
import httpx

url = "http://127.0.0.1:8500/graphql"

def q(query):
    return httpx.post(url, json={"query": query}).json()

normal = q("{ users(limit:100) { name } }")
assert "data" in normal
assert len(normal["data"]["users"]) <= 5

intro = q("{ __schema { queryType { name } } }")
assert "errors" in intro

aliases = " ".join(f"a{i}:users(limit:5){{name}}" for i in range(8))
heavy = q("{ " + aliases + " }")
assert "errors" in heavy

admin = q('{ user(id:"2") { name } }')
assert "errors" in admin
print("All GraphQL assertions passed")
```

Set `MODE = "secure"`, restart the service, then run `python3 verify_graphql.py`. The expected line is `All GraphQL assertions passed`. Run the vulnerable mode first to confirm the same queries succeed, which proves the controls are doing the work.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `TypeError` on validation rule | graphql-core version mismatch | Install 3.2 or newer |
| Introspection still works | Service not restarted | Restart uvicorn after changing `MODE` |
| Every query rejected as complex | Budget too low | Raise `MAX_FIELDS` for normal queries |
| Depth rule never fires | No nesting beyond four levels | Add deeper fields to the test schema |
| 422 on POST | Missing JSON body | Include `Content-Type: application/json` |

## Cleanup

Stop the uvicorn process with Ctrl+C. Deactivate the virtual environment. No database files were created. Restore your VM snapshot if you used one.

## Review Questions

1. Why is a GraphQL request potentially more expensive than a REST request?
2. What is an alias, and how does it multiply work?
3. Why run validation rules before execution?
4. Why disable introspection in production?
5. What does a complexity budget count in this lab?
6. Why should pagination be capped inside the resolver?
7. Which API Security Top 10 2023 category covers unrestricted resource consumption?

## References

- [GraphQL Specification](https://spec.graphql.org/October2021/) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023: API4 Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP. 2023 edition. Accessed 2026-11-26.
- [graphql-core Documentation](https://graphql-core-3.readthedocs.io/en/latest/) — graphql-core project. Accessed 2026-11-26.
- [FastAPI Documentation: Request Body](https://fastapi.tiangolo.com/tutorial/body/) — FastAPI project. Accessed 2026-11-26.
- [GraphQL Security: Query Depth and Complexity](https://www.apollographql.com/docs/router/configuration/overview/) — Apollo Graph. Accessed 2026-11-26.
