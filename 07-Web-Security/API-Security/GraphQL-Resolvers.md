---
title: "GraphQL Resolvers"
aliases:
  - GraphQL Resolvers
tags:
  - web-security
  - api-security
  - graphql
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Resolvers

> [!info]+ Key idea
>
> A resolver is the function that produces the value of one GraphQL field. Resolvers are where schema meets data and where most field level security decisions happen. A resolver that trusts its arguments or forgets a policy check exposes data even when the schema is well designed.

## 1. Fundamentals

### What a resolver does

When GraphQL executes a document, it calls a function for each selected field. That function is the resolver. It receives the parent value, the arguments, the context, and metadata about the field. It returns a value, a promise of a value, or a list of values. Child resolvers then receive that value as their parent.

A resolver is the smallest unit of GraphQL behaviour. A query for `user { name orders { total } }` calls three resolvers: one for `user`, one for `name`, and one for `orders` repeated for each user. The `user` resolver loads a record. The `name` resolver may simply read an attribute. The `orders` resolver queries a related table.

Resolvers are the security boundary between the schema and the data. A field in the schema is reachable; a resolver decides what happens when it is reached. Authorization, input validation, data scoping, and error handling all live here or in code that wraps here.

### Default resolvers

Many runtimes provide a default resolver that reads a property of the parent object with the field name. A type with a `name` attribute needs no explicit resolver for `name`. This convenience has a security cost: a backend object with extra attributes can leak them when a new field is added to the schema and a developer assumes a resolver is required. The default resolver reads whatever is on the parent.

A safe pattern is to return dedicated result objects containing only public attributes. This is the DTO principle again; see [[API3-2023-Broken-Object-Property-Level-Authorization]].

### Simple examples

1. A `user` resolver accepts an identifier and returns the matching row without checking the owner.
2. An `email` field resolver returns the email for any user object passed to it, with no field policy.
3. A resolver reads the user identity from a variable supplied by the client.
4. A resolver calls an external URL taken from an argument, creating SSRF.
5. A resolver raises an exception whose message includes a database query.

> [!warning]+ Resolvers run for every client
>
> A resolver written for an internal tool is still reachable through the public endpoint if its field is in the public schema. Keep internal resolvers in a separate schema or apply a mandatory policy wrapper.

### Terminology

| Term | Meaning |
|---|---|
| Parent value | The object returned by the resolver of the field above. |
| Info object | Runtime metadata about the current field, operation, and schema. |
| Context | Request-scoped state, including the validated principal. |
| Data loader | A helper that batches and caches lookups within one request. |
| Field middleware | Code that runs before or after a resolver for every field. |
| Directive implementation | Code that gives a custom directive its behaviour. |

## 2. Technical Internals

### Resolver signature and context

A typical Python resolver has this shape:

```python
def resolve_user(parent, info, id):
    principal = info.context["principal"]
    row = database.get_user(id)
    if row is None or row.owner_id != principal.id:
        raise PermissionError("not found")
    return PublicUser(id=row.id, name=row.name)
```

The `parent` is the root value for a top-level field. `info` carries the context and schema metadata. `id` is the validated argument. The function depends on lab `database` and `PublicUser`. Expected behaviour is that another user's identifier is rejected. This is the object level decision placed directly in the resolver.

A better design uses a policy layer instead of an inline comparison:

```python
def resolve_user(parent, info, id):
    principal = info.context["principal"]
    policy.require(principal, "user:read", resource_id=id)
    return PublicUser.from_row(database.get_user(id))
```

The `policy.require` call centralises the decision. It depends on a lab `policy` object. Changing the rule affects every resolver that calls it, and tests can target the policy directly.

### Where to apply authorization

There are three places:

1. Root field wrapper: a policy check applied before the root resolver runs. This stops unauthorised operations early.
2. Field middleware: a check applied to every field. This is thorough but can be costly.
3. Inside the resolver: an explicit check where the data is accessed.

A layered design uses the first for coarse privilege checks and the third for object level checks. Field middleware is useful for sensitive field types, for example any field returning a secret. A custom directive can attach the requirement to the schema so it is visible in the SDL. See [[GraphQL-Authorization]].

### Execution and batching diagram

```mermaid
flowchart TD
  E["Executor selects a field"] --> M["Field middleware runs"]
  M --> A{"Policy allows field?"}
  A -- "No" --> X["Return null and add error"]
  A -- "Yes" --> R["Resolver runs"]
  R --> D["Data loader batches lookup"]
  D --> B["Backend service or database"]
  B --> V["Resolver validates result shape"]
  V --> O["Field value returned"]
```

The diagram places policy before the resolver and validation after the backend call. The second check matters because a backend may return more than expected. Data loaders reduce call count but do not change authorization; each item still needs its own decision.

### Error handling in resolvers

A resolver should raise typed errors that the runtime converts into safe response entries. Never include a raw database message or a stack trace. Include a stable code and a request id so support can find the internal log. The internal log may contain the exception with its details. A local illustration:

```python
class SafeError(Exception):
    code = "INTERNAL"

def resolve_order(parent, info, id):
    try:
        return load_order(id)
    except Exception:
        info.context["logger"].exception("order load failed")
        raise SafeError()
```

The `SafeError` has a generic code. The `logger.exception` call writes details to the server log. Expected output to the client is a generic error; expected output to the log is a full traceback. The lab `load_order` function is illustrative.

## 3. Security Analysis

### Root causes

1. A resolver omits an ownership or privilege check.
2. A resolver trusts a client-supplied identity value.
3. A default resolver exposes an attribute of a backend object.
4. A resolver fetches a caller-supplied URL or runs a command.
5. A resolver returns raw exceptions or raw backend objects.
6. A resolver performs one backend call per item without batching, enabling resource exhaustion.
7. A field policy is declared in SDL but not implemented in code.

### Prerequisites

The attacker needs a reachable field and a document that selects it. Schema knowledge comes from introspection or from client code. Arguments are visible in the schema and can be manipulated freely.

### Exploitation mechanism

The attacker crafts a document that selects a sensitive field and supplies arguments that name another user's object or an unsafe destination. If a field policy is missing, the resolver returns the data. If an error includes internals, the attacker learns field names and implementation details for later requests.

### Impact

Impact includes unauthorised reads and writes, privilege escalation, SSRF, information disclosure through errors, and denial of service through unbatched lookups. Because resolvers are numerous, one weak resolver can undo strong controls elsewhere.

### Detection and prevention

Use field middleware or policy wrappers so a missing check is obvious. Generate a list of all resolvers and mark each with its authorization requirement. Test every resolver with a low-privilege principal and with an identifier owned by another user. Log policy decisions with field name, principal, and outcome. See [[GraphQL-Authorization]] and [[GraphQL-Security-Testing]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install strawberry-graphql fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service with resolvers for users and orders over dummy records. Expected output is a local startup line, which is illustrative.

### Testing a resolver directly

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ALICE_TOKEN" \
  -d '{"query":"{ user(id: 9) { id name email } }"}'
```

The request asks Alice's token for a user owned by Bob. A secure resolver returns an error or null. A vulnerable resolver returns Bob's record. These are illustrative lab outcomes, not captured output.

### A two-account test script

```python
import requests

QUERY = "query ($id: ID!) { user(id: $id) { id name email } }"

alice = {"Authorization": "Bearer <lab-alice>"}
bob = {"Authorization": "Bearer <lab-bob>"}

for label, headers in [("alice", alice), ("bob", bob)]:
    r = requests.post("http://127.0.0.1:8000/graphql",
                      json={"query": QUERY, "variables": {"id": "9"}},
                      headers=headers, timeout=5)
    print(label, r.status_code, "errors" in r.json())
```

This script sends the same document with two tokens. Install `requests` first. The expected secure result is that only the owner receives data. Printed values are expected classes, not captured output. Keep the target local.

### Framework support

Strawberry supports extensions that wrap field execution. GraphQL.js supports field resolvers and middleware. Graphene supports context and custom permissions. In each case, the framework gives a hook; the developer must implement the policy and test it.

## 5. Advanced Topics

### Central policy versus inline checks

Inline checks are easy to write and easy to forget. Central policies are harder to set up and easier to audit. A mature design stores rules as data: resource type, action, and required attributes. A resolver calls the policy with the principal and the resource. The policy returns allow or deny with a reason code. Tests exercise the policy once and the resolvers lightly. The trade-off is an extra call per field, which teams reduce by batching policy decisions or caching them in the request context.

### Resolvers and federated services

In a federated graph, a subgraph resolver may run on a different service from the router that authenticated the request. The context must carry a verified service identity and the original principal claims. The subgraph must not accept a client-supplied principal. A compromised or misconfigured subgraph can otherwise trust a forged context. See [[Service-to-Service-Authorization]].

### Observability for resolvers

Record timing and error counts per field. A resolver that becomes slow often indicates a data loader regression or a new expensive lookup. A resolver with a high error rate may be under attack. Field level metrics give a precision that endpoint level metrics cannot provide on a single-endpoint API.

### Relationship to data loaders

Data loaders batch lookups, which helps performance and reduces resource use. They do not change security. A batched lookup for ten identifiers must still apply ten authorization decisions. A loader keyed only by identifier can also cache a result across principals if it is shared outside a request. Loaders belong in the per-request context. See [[GraphQL-N-1-Problem]].

> [!note]+ What was not tested
>
> The resolver code and commands are lab illustrations written for this note. They were not executed. Error shapes depend on the GraphQL runtime.

### Worked example: a resolver chain with two defects

Consider a document requesting `project(id: 3) { name owner { email apiKey } }`. The `project` resolver loads a row from the database using the supplied identifier. It does not check whether the principal belongs to the project's tenant. That is an object level defect. The `owner` resolver loads a user object. The `apiKey` field uses the default resolver, which reads the attribute from the user object. No field policy applies. That is a property level defect.

The result is that any authenticated user who knows project 3 can retrieve the owner's API key. Each defect is small and each is fixed separately. The project resolver needs a tenant comparison against the principal. The `apiKey` field should not exist in the public schema; if it must exist for an administrative graph, a field policy must deny it for ordinary principals. Fixing only the project resolver still leaves the key reachable through another path, such as a `user(id:)` query. Fixing only the field policy still lets an attacker read project names across tenants.

This example shows why resolver reviews follow the data, not the file. Start at a sensitive field and walk backwards to every resolver that can produce a parent value for it. Each upstream resolver is a path to the field. A field with many upstream paths needs policy at the field itself, because relying on every upstream resolver is fragile.

### Input validation inside resolvers

GraphQL coerces arguments to the declared type, but coercion is not business validation. A `String` argument may be ten megabytes. A `List` of identifiers may contain ten thousand entries. A URL may be syntactically valid and point to a metadata address. A date may be valid but far in the future. The resolver must apply the rules that matter to the operation.

A practical pattern declares a small validation helper used by every resolver that takes a list: check the length, check each item's type and bounds, and return a typed error on failure. For URLs, call the same validator used by other features in the application, so the rules stay consistent. For money values, use a decimal type and reject negative amounts where the business does not allow them. These checks are ordinary application code; their security value comes from being applied uniformly.

### Resolver error taxonomy

A resolver should distinguish three error classes. A client error means the request was malformed or disallowed, such as an invalid identifier or a forbidden action. A system error means an internal failure, such as a database outage. A business error means the operation cannot proceed under current state, such as an insufficient balance. Each class maps to a stable code in the response and a log level internally. Client and business errors are expected and should not page anyone. System errors are unexpected and should alert.

Mixing the classes causes two problems. A system error returned with a detailed message leaks internals. A client error logged at a high severity buries real incidents. A small taxonomy agreed across resolvers improves both security and operations.

### Governance of resolver changes

A new resolver often accompanies a new field. The schema review catches the field; the code review catches the resolver. Keep the two in the same change so reviewers see them together. The review asks four questions: what identity does the resolver use, what data does it load, who may see the result, and what happens on failure. A resolver that cannot answer one of these is not ready. Automated tests then prove the answers with two accounts and one forbidden identifier.

### Applied context

This section applies the ideas above to GraphQL resolvers. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses field level data access, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

The fastest way to learn this material is to make the failure visible. On the local mock, create the smallest possible version of the feature this note discusses. Give it one endpoint, one record, and two identities. Exercise the normal path first so the baseline is clear. Then introduce the single change that breaks the assumption: a different identity, a different object, an unexpected field, or a value beyond the allowed range.

Watch what the server does. Does it reject the request before doing work, or after? Does the error describe the internal reason? Does the state change anyway? Each answer maps to a control described in this note. When an answer surprises you, trace the request through the layers discussed in the internals section and find the decision that was missing.

Finish by correcting the mock and rerunning both cases. The corrected behaviour should be obvious from the pair of results. Keeping this small lab alongside the notes turns abstract guidance into something you can reason about from memory.

### What the client controls

The most common conceptual error in API security is treating the client as a partner in enforcement. A client can cooperate, but it cannot be relied upon. It can be replaced by a script that sends the same request with different values. Those values are the raw material of most API attacks.

Make a habit of marking every request value that the caller can influence. Path segments, query parameters, headers, cookies, and body fields all qualify. Even a value the frontend never displays qualifies, because an attacker can add it. The server side check must exist for each value that influences a security decision.

This principle explains why the controls in this note belong on the server even when they feel redundant. A duplicate server side check is cheap. A missing one can expose data to every user at once.

### Common mistakes in review

Teams often assume that a control applied at one layer covers the whole request path. A gateway can reject an anonymous request but cannot judge object ownership. An application can check ownership but may forget a rate limit. A database can scope a query but cannot decide whether an external callback came from the expected sender. Each layer sees only part of the picture.

Write down which layer makes which decision. A gap in that document is a gap in the design. When a new feature arrives, add its decisions to the same document before code is written. This takes minutes and prevents the long debugging sessions that follow a missing check.

The final common mistake is treating documentation as a control. Documentation helps reviewers and testers, but it does not stop a request. Only enforcement points stop requests. Keep the documentation accurate so reviewers know what to expect, then verify by sending the request.

### Operational checklist

For day to day operation, watch a few concrete signals. A rise in rejected requests from one principal may mean probing. A rise in successful requests from a principal that rarely uses a feature may mean a stolen credential. A change in average request size or shape may mean a new client or a new attack. An unexpected destination in outbound logs may mean a server side request forgery attempt.

Keep a small set of dashboards that show these signals with identity and request id. A dashboard that shows only total traffic will miss all of them. Link the dashboard to the log records so an analyst can move from a signal to the individual decision quickly.

Review the thresholds after a month of baseline data. A threshold chosen before data exists is a guess. Record why each value was chosen so a future operator can tell whether it is still appropriate.

### How this fails in production

The most dangerous production failure is a control that exists but does not run on every path. A check placed in one handler misses a sibling handler. A middleware configured for one route group misses another. A gateway rule applied to one hostname misses an old hostname that still resolves. Attackers find these gaps by comparing behaviour across paths.

Prevent them by placing the decision in a shared component that every path must pass through, and by testing from outside the application. An internal unit test proves the function works; an external request proves the function is wired in. Both are needed.

After a fix, verify the paths that were not changed. A correction to one version should be checked against every version. A rule added at the edge should be checked against a direct backend address. This habit catches the bypasses that are otherwise discovered by an attacker.

## References

- [GraphQL specification — Resolvers](https://spec.graphql.org/October2021/#sec-Value-Resolution) — GraphQL Foundation. Accessed 2026-11-26.
- [GraphQL documentation — Resolvers](https://graphql.org/learn/execution/) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Strawberry GraphQL — Extensions](https://strawberry.rocks/docs/general/extensions) — Strawberry maintainers. Accessed 2026-11-26.
- [GraphQL Java — Data Fetching](https://www.graphql-java.com/documentation/data-fetching/) — GraphQL Java. Accessed 2026-11-26.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-26.
- [PortSwigger — GraphQL security testing](https://portswigger.net/web-security/graphql) — PortSwigger. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. 2023. Accessed 2026-11-26.
