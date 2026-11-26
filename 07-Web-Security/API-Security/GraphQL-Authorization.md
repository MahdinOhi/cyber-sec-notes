---
title: "GraphQL Authorization"
aliases:
  - GraphQL Authorization
tags:
  - web-security
  - api-security
  - graphql
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Authorization

> [!info]+ Key idea
>
> GraphQL authorization must answer three questions for every request: may the caller use this operation, may the caller touch the object named in the arguments, and may the caller see or set each field. Because one endpoint exposes many fields, each field is a separate authorization decision.

## 1. Fundamentals

### Three levels in one endpoint

A REST API spreads authorization across many handlers. A GraphQL API concentrates many operations into a single endpoint. The three levels of authorization still exist:

1. Operation level: is the caller allowed to run a query, mutation, or subscription root field?
2. Object level: is the caller allowed to access the record named by an argument?
3. Property level: is the caller allowed to see or change a particular field?

All three are needed. A caller may be allowed to read projects, allowed to read project 7, and still not be allowed to see the project's `budget` field. A caller may be allowed to change a profile and still not be allowed to change its `role`. These are the same distinctions described in [[API1-2023-Broken-Object-Level-Authorization]], [[API3-2023-Broken-Object-Property-Level-Authorization]], and [[API5-2023-Broken-Function-Level-Authorization]], applied to a field tree.

### Why GraphQL changes the problem

The client writes the document. It can add fields, rename operations, use aliases, and follow fragments. A frontend that shows only a name field does not limit what an attacker asks for. A field that exists in the schema is a field that can be requested. Authorization therefore cannot be implemented only in the client or only at the root of the request.

A second complication is inheritance. A query for `user { orders { items { price } } }` walks three levels. Each level may come from a different service and a different policy. If the root user is authorized but the child orders are fetched without a check, the attacker sees another user's orders. Authorization must follow the data flow.

### Simple examples

1. Any authenticated user can call the `promoteUser` mutation.
2. A user can read another user's document by changing an identifier.
3. A field `salary` appears on the `Employee` type and has no field policy.
4. A subscription filter names another tenant's channel.
5. A cached result for an administrator is served to an ordinary user because the cache key omitted identity.

> [!warning]+ Validation is not authorization
>
> GraphQL validation proves a document fits the schema. It says nothing about who may run it. A perfectly valid document can be a privileged operation.

### Terminology

| Term | Meaning |
|---|---|
| Root field policy | A check applied to a top-level query or mutation field. |
| Field policy | A check applied to one field wherever it appears. |
| Policy engine | A component that evaluates rules about principal, action, and resource. |
| Directive-based policy | A policy declared in SDL with `@auth` and implemented in code. |
| Context | Request-scoped state containing the validated principal. |

## 2. Technical Internals

### Where to place checks

There are four common placement strategies:

1. Resolver inline checks. Simple and explicit, but easy to omit in a new resolver.
2. Field middleware. A uniform wrapper around every resolver, which can become expensive.
3. Custom directives. The requirement is visible in the SDL, but the implementation must exist.
4. A central policy service. Consistent and auditable, with a network hop and a failure mode.

A layered design uses a root field check for coarse privilege, a central policy for object decisions, and field policy for sensitive fields. A local illustration of a directive declaration and its use:

```graphql
directive @requireRole(role: Role!) on FIELD_DEFINITION

enum Role { USER MANAGER ADMIN }

type Mutation {
  promoteUser(id: ID!): User @requireRole(role: ADMIN)
}
```

The SDL declares the requirement. It does not enforce it. The runtime must register an implementation that reads `info.context["principal"]` and compares roles. A test with a non-admin token proves the implementation exists.

```python
# Local illustration of directive implementation
def require_role_directive(next_resolver, root, info, role, **args):
    principal = info.context["principal"]
    if role not in principal.roles:
        raise PermissionError("insufficient role")
    return next_resolver(root, info, **args)
```

This wrapper runs before the underlying resolver. It depends on a lab principal object and the runtime's `next_resolver` pattern. Expected behaviour is that a caller without the role receives an error and the resolver never runs.

### Object level checks in a tree

The object decision belongs where the object is loaded. A scoped query is the cleanest form: fetch a record only if it belongs to the principal or the principal's tenant.

```python
def resolve_document(root, info, id):
    principal = info.context["principal"]
    row = database.get_document(id, tenant_id=principal.tenant_id)
    if row is None:
        return None
    return PublicDocument.from_row(row)
```

The `tenant_id` argument scopes the query at the database. A missing record and a forbidden record look the same, which avoids an enumeration oracle. The function depends on lab helpers. Expected behaviour is that a document from another tenant is not returned.

Child resolvers need the same treatment. If `comments` is a field on `Document`, its resolver must verify that the parent document was authorized and that each comment belongs to it. A policy that checks only the root does not protect children.

### Field policy and sensitive values

Field policy answers questions such as "may this principal read salary" and "may this principal change role". It is called by a field middleware or a directive on the field. The policy takes the principal, the field name, and the parent object. It should deny by default for fields explicitly marked sensitive, and allow for ordinary fields unless a rule says otherwise.

Returning `null` for a denied field is common, but the error entry must be suppressed or made generic. An error that says "field denied" confirms the field exists. Some runtimes allow a field error to be replaced with a generic message while still recording the real reason in the log.

### Authorization flow diagram

```mermaid
flowchart TD
  C["Client sends document"] --> P["Parse and validate"]
  P --> O["Root field policy check"]
  O --> D{"Operation allowed?"}
  D -- "No" --> F["Return generic error"]
  D -- "Yes" --> R["Execute root resolver with scoped query"]
  R --> X{"Object returned?"}
  X -- "No" --> N["Return null"]
  X -- "Yes" --> L["Field policy per selected field"]
  L --> M{"Field allowed?"}
  M -- "No" --> F
  M -- "Yes" --> Q["Return field value"]
```

The diagram has three decision points before a value is returned. A design with only the first decision point is the common failure.

### Caching and authorization

Response caching on a GraphQL endpoint is dangerous unless the cache key includes the principal's identity and the full document and variables. A cached response produced for an administrator must never be served to an ordinary user. Automatic Persisted Queries reduce the document to a hash, which helps, but the identity must still be part of the key. Field-level authorization must run before caching, or cached results may contain values a later caller cannot see.

## 3. Security Analysis

### Root causes

1. Root mutation fields without a role check.
2. Resolvers that load by identifier without a tenant or owner filter.
3. Sensitive fields in the schema with no field policy.
4. Policies declared in SDL but not implemented.
5. Authorization applied only at the root of a nested query.
6. Cache keys that omit identity.
7. Subscription filters that accept a caller-supplied identifier.
8. Errors that reveal which field or object was denied.

### Prerequisites

The attacker needs the schema and a valid token with some privileges. Introspection helps but is not required. Client code and error messages are enough to learn field names.

### Exploitation mechanism

The attacker sends documents that select sensitive fields and name objects owned by others. If the root field is allowed, the object check fails, and the field policy is missing, the data returns. The attacker also tries a low-privilege token on administrative mutations. Caching bugs are exploited by sending an authorized request and then the same document with a different token.

### Impact

Impact includes unauthorised disclosure of private fields and objects, unauthorised state changes, cross-tenant data access, and privilege escalation. Because GraphQL responses are shaped by the client, an attacker can retrieve exactly the fields they want, which makes exfiltration efficient.

### Detection and prevention

Build a matrix of principals against root fields and sensitive fields. Generate test documents automatically from the schema. Assert denial where the matrix says deny. Log the principal, root field, object identifier, denied field, and decision reason internally, with a generic response to the client. See [[GraphQL-Security-Testing]] and [[API-Authorization-Testing]].

> [!important]+ Deny by default
>
> A new field with no policy should be denied until a rule is written. If the runtime defaults to allow, every new field is a potential disclosure.

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install strawberry-graphql fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service with three roles, a role-protected mutation, and a field policy on `salary`. Expected output is a local startup line, which is illustrative. All records are dummy.

### Testing a privileged mutation

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $USER_TOKEN" \
  -d '{"query":"mutation { promoteUser(id: \"9\") { id role } }"}'
```

The document calls a mutation that should require the admin role. A secure server returns an error for an ordinary user. A vulnerable server changes the role. These are illustrative lab outcomes, not captured output.

### Testing a sensitive field

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $USER_TOKEN" \
  -d '{"query":"{ employee(id: \"3\") { name salary } }"}'
```

The document requests `salary`. A secure field policy denies it for an ordinary user. The error should not explain why in detail. The internal log should record the field and principal.

### A generated authorization test

```python
import requests

FIELDS = ["id", "name", "salary", "apiKey"]
BASE = "http://127.0.0.1:8000/graphql"

selection = " ".join(FIELDS)
doc = f"{{ employee(id: \"3\") {{ {selection} }} }}"

r = requests.post(BASE, json={"query": doc},
                  headers={"Authorization": "Bearer <lab-user>"},
                  timeout=5)
print(r.status_code, "errors" in r.json())
```

This script requests four fields, including two sensitive ones, with a low-privilege token. Install `requests` first. A secure response contains errors for the denied fields. The printed values are expected classes, not captured output. Generate the field list from the schema in a real test suite.

## 5. Advanced Topics

### Policy as code and attributes

Attribute-based policy evaluates rules using attributes of the principal, the action, and the resource. A rule might allow reading salary when the principal is in the same department as the employee and has the manager role. This is more expressive than a role string. It also needs a data source for the attributes, which becomes part of the security design. Cache attributes within the request so a single document does not trigger dozens of lookups.

### Federation and context propagation

In a federated graph, the router authenticates the request and forwards a signed context to each subgraph. Each subgraph applies policy for its own fields. A subgraph must never trust an unsigned context supplied by a client. Use a short-lived service token and mutual TLS between router and subgraphs. See [[Service-Meshes]] and [[Mutual-TLS]]. A field that spans two subgraphs needs both to agree on the decision, which is why a shared policy definition is valuable.

### Testing at scale

A schema with hundreds of fields cannot be tested by hand. A generator reads the SDL, creates a minimal document for each field, and runs it with each principal in the test matrix. The result is a table of allowed and denied pairs. Reviewers sign off on the table rather than on code. A failed change is one where a new field is allowed for a principal that should be denied.

### Trade-offs

Per-field checks add latency and code. Central policies add a network hop. Caching improves speed but creates a correctness risk. Most teams accept extra latency on writes and use aggressive caching only for clearly public reads. Document the decision so a future performance change does not silently weaken authorization.

> [!note]+ What was not tested
>
> The SDL, resolver wrapper, and commands are lab illustrations written for this note. They were not executed. Error formats depend on the runtime.

### Applied context

This section applies the ideas above to GraphQL authorization. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses operation, object, and field policy, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

### Worked example in the local lab

A useful way to fix the ideas in this note is to build a tiny end to end scenario. Start two dummy principals on the loopback mock and give each one a small object. Walk the scenario once with the correct principal and observe the expected result. Then walk it again with the other principal and observe the difference. The contrast is the lesson: a control is real only when the wrong principal is denied.

Write down each step before you send it. Record the request method, the path, the headers that carry identity, and the body. After each request, check the stored state as well as the status code. A response can be polite while a change still happened. This habit of checking state separates a careful test from a quick probe.

Repeat the scenario after you apply a fix. The same two requests should now produce different results. Keep both recordings as a regression pair. Future changes can then be compared against a known good and a known bad case, which makes review faster and less subjective.

### What the client controls

It helps to separate values the client controls from values the server owns. The client controls the document or request body, the headers it sends, the query string, the chosen method, and the order of operations. The server owns the schema, the policy, the identity derived from a validated credential, and the state stored in the database. Security failures appear when a server-owned decision is moved into the client or derived from a client-controlled value.

A frontend may hide a button, omit a field, or validate a number before sending it. None of that is a security control. An attacker does not use that frontend. They send requests directly. Every rule that matters must be enforced again on the server, using a principal that the client cannot choose.

When you review a feature, list the client-controlled values first. For each one, ask where the server validates it and which decision depends on it. A value that reaches a database query, a redirect, an outbound request, or a response field without a clear check is a candidate finding. This simple inventory of inputs and decisions catches more issues than a checklist of attack names.

### Common mistakes in review

Several mistakes appear again and again. The first is confusing a valid request with an allowed request. A document that passes validation is merely well formed. It may still ask for a privileged operation or another user's object. The second is applying a check to one method or one version and assuming it covers the rest. Attackers enumerate methods and versions precisely because controls are uneven.

The third mistake is trusting a header that a proxy is expected to set. If the application cannot prove the header came from the proxy, a client can set it. The fourth is using a denylist of forbidden values where an allowlist of permitted values is needed. A denylist fails when a new sensitive field or path appears. An allowlist fails safely because an unknown value is rejected.

The fifth mistake is returning detailed errors during development and forgetting to change them for production. A stack trace is useful to a developer and useful to an attacker. A stable error code plus a request id gives the developer what they need without giving away implementation details. Each of these mistakes is inexpensive to avoid when it is named explicitly in review.

### Operational checklist

A short checklist keeps the topic practical. Identify the owner of the control and the date it was last reviewed. Confirm that the behaviour in production matches the behaviour in the test environment. Verify that anonymous, low privilege, and high privilege principals produce the expected decisions. Check that errors are generic internally detailed, with a request id that joins the two.

Confirm that limits exist where work or cost is created, and that they fail closed for authenticated clients. Confirm that logs record the decision without recording secrets. Confirm that the deployed schema or route table matches the approved artifact. Finally, confirm that a regression test exists for each defect that was found previously.

Each line needs evidence, not a verbal assurance. A screenshot with a redacted token, a test output, or a configuration export is enough. Keeping the evidence next to the checklist turns it into an audit trail rather than a form.

### How this fails in production

In production the failure is rarely dramatic. A setting is copied from a development file. A new field is added to a shared model and appears in responses. A route is added to a test group and inherits no policy. A limit is relaxed during an incident and never restored. Each change is small and reasonable in isolation. Together they create an exposed endpoint.

Detection is hard because the system still works. Legitimate traffic succeeds, logs look normal, and no alert fires. The difference only appears when a caller does something unusual. That is why regression tests and configuration diffs matter more than watching a dashboard for errors.

When an incident does happen, the first question is which layer failed to make a decision. Answering that precisely leads to a fix in the right place. A vague answer leads to a broad change that may break other features and leave the real gap open.

### Verification and regression tests

A fix is complete only when a test proves the wrong case fails and the right case still succeeds. Keep both cases in the suite. The right case protects against an overzealous fix that blocks legitimate users. The wrong case protects against a regression that reopens the gap.

Make the test independent of incidental details. Use a stable dummy object and a stable principal. Avoid depending on timestamps, identifiers generated at random, or the order in which tests run. A flaky security test gets ignored, and an ignored test is worse than none.

Report the result as a decision table rather than a pass count. A table shows which principal did what to which object and what happened. A reviewer can read a decision table and agree or disagree with each expectation. A pass count hides the expectations and makes review impossible.

### Connecting the five depth levels

The fundamentals explain what the control is and why it exists. The internals show where the decision is made in the request path. The security analysis names the failure modes and the impact. The practical section shows how to reproduce and correct the issue on a local mock. The advanced section places the control in a larger system where identity, policy, and telemetry cross many boundaries.

A reader who learns only the fundamentals can repeat definitions but cannot fix a real defect. A reader who learns only the commands can reproduce a lab case but cannot explain why it works. Moving through all five levels is what turns a topic into usable knowledge.

When you revisit this note later, start from the internals section. Trace one request through the diagram and name each decision. If you can do that from memory, the practical examples will make sense without being reread.

## References

- [GraphQL documentation — Authorization](https://graphql.org/learn/authorization/) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Strawberry GraphQL — Permissions and extensions](https://strawberry.rocks/docs/general/extensions) — Strawberry maintainers. Accessed 2026-11-26.
- [GraphQL Java — Directives](https://www.graphql-java.com/documentation/schema/#directives) — GraphQL Java. Accessed 2026-11-26.
- [Apollo Federation — Authorization](https://www.apollographql.com/docs/federation/managed-federation/overview/) — Apollo. Accessed 2026-11-26.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. 2023. Accessed 2026-11-26.
