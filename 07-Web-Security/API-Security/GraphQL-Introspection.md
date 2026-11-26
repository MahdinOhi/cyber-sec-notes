---
title: "GraphQL Introspection"
aliases:
  - GraphQL Introspection
tags:
  - web-security
  - api-security
  - graphql
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Introspection

> [!info]+ Key idea
>
> Introspection is a built-in GraphQL feature that lets a client ask the server to describe its own schema. It is valuable for developers and valuable to attackers. Disabling it in production reduces discovery, but it does not remove insecure fields from the schema.

## 1. Fundamentals

### What introspection reveals

A GraphQL server can answer questions about its schema using reserved fields that begin with two underscores. The most common are `__schema` and `__type`. A client can list all types, all fields on a type, argument names and types, enum values, and deprecation reasons.

```graphql
query Introspect {
  __schema {
    queryType { name }
    mutationType { name }
    types { name kind }
  }
}
```

This document asks for the root types and the names of all types in the schema. A more targeted query asks for the fields of one type:

```graphql
query UserFields {
  __type(name: "User") {
    fields { name type { kind name ofType { name } } }
  }
}
```

The response lists every field the client may request. An attacker reads it like a map of the API.

### Why the feature exists

GraphQL was designed so that clients and tooling can discover the contract at runtime. Development tools use introspection to provide autocomplete and documentation. Client code generators use it to build typed models. This is a genuine productivity benefit during development.

The same feature in production gives an attacker a complete and accurate map without guessing. In REST, discovery requires wordlists and pattern recognition. In GraphQL, one request returns the whole surface. That difference is why introspection is a standard hardening item.

> [!warning]+ Disabling introspection is not authorization
>
> A field that is hidden from introspection still works if the client knows its name. Names leak through frontend code, error messages, documentation, and mobile binaries. The field must be removed or protected by policy.

### Simple examples

1. A production API answers `__schema` and reveals an internal `adminDelete` mutation.
2. An attacker lists enum values to learn valid roles and states.
3. A field named `passwordHash` appears in the introspection result for `User`.
4. An organisation disables introspection, but a build artifact contains the full SDL.
5. A GraphQL explorer page is publicly reachable and queries introspection from the browser.

### Terminology

| Term | Meaning |
|---|---|
| Introspection query | A document using `__schema` or `__type` to read schema metadata. |
| Reserved field | A field beginning with `__` that the runtime provides. |
| GraphQL explorer | An interactive browser tool that uses introspection for documentation. |
| Schema leakage | Publishing schema details to parties who do not need them. |

## 2. Technical Internals

### How introspection is implemented

Introspection is implemented as ordinary fields on the schema. The runtime resolves them from the internal schema object. There is no separate protocol. When introspection is disabled, the runtime rejects any document that selects a reserved field, usually with a validation error.

Different runtimes use different configuration points. Strawberry and GraphQL.js accept a flag at schema construction. GraphQL Java has a configuration option. Some gateways can block documents containing `__schema` or `__type` by inspecting the request body.

```python
# Local illustration of disabling introspection
schema = strawberry.Schema(query=Query, mutation=Mutation)

# Serve with introspection disabled in production configuration
graphql_app = GraphQLRouter(schema, introspection=False)
```

This block depends on a lab `GraphQLRouter` and the `Query` and `Mutation` types. The `introspection=False` setting rejects reserved fields. Expected behaviour is that an introspection document returns an error while ordinary documents still work. The setting belongs in production configuration, not in a value derived from a request header.

### Blocking at the gateway

A gateway can reject documents that contain reserved field names. This is a second layer, useful when the GraphQL server cannot be reconfigured quickly. It must handle aliases and fragments, because an attacker can write `x: __schema`. A naive substring filter for `__schema` will also match a string literal in a variable, creating false positives. Parse the document if the gateway supports it. See [[GraphQL-Query-Depth-and-Complexity]] for the related problem of analysing documents at the edge.

### Discovery flow diagram

```mermaid
flowchart TD
  C["Attacker sends introspection query"] --> G{"Gateway blocks reserved fields?"}
  G -- "Yes" --> F["Return error"]
  G -- "No" --> S["GraphQL runtime handles query"]
  S --> I{"Introspection enabled?"}
  I -- "No" --> F
  I -- "Yes" --> M["Return full schema"]
  M --> A["Attacker maps fields and mutations"]
```

The diagram shows two gates. Either gate stops the direct mapping. Neither gate stops an attacker who already knows a field name from another source.

### What remains visible without introspection

Error messages are a partial substitute. A validator that says "field `emial` not found, did you mean `email`?" gives an attacker a hint. Some runtimes suggest several valid names. A field with a type mismatch may reveal the expected type. Frontend applications send documents in network requests that a proxy can capture. Mobile binaries contain query strings. Public repositories may hold schema files. Documentation sites often publish the full API. Disabling introspection reduces convenience for attackers but does not make the schema secret.

## 3. Security Analysis

### Root cause

The root cause is publishing a discovery mechanism in an environment where the whole schema should not be public. The secondary issue is a schema that contains sensitive fields in the first place. Introspection amplifies a schema design problem; it does not create it.

### Prerequisites

An attacker needs access to the GraphQL endpoint and the ability to send a document. No authentication is required on many public GraphQL endpoints. If introspection is disabled, the attacker needs another source of field names.

### Exploitation mechanism

The attacker sends an introspection document and parses the result into a list of types, fields, arguments, and mutations. Sensitive names are flagged. The attacker then sends targeted documents to test authorization on each candidate. Because the schema is complete, no guessing is needed. Deprecation reasons may even reveal why a powerful field still exists.

### Impact

Introspection itself does not expose data. It exposes the map. The impact comes from what the attacker does next: finding an unauthorised mutation, a sensitive field, or a dangerous argument. In a report, describe introspection as an information disclosure that increases the success rate of other attacks unless the schema itself is clean.

### Detection and prevention

Disable introspection in production configuration. Block reserved fields at the gateway as a second layer. Remove internal fields from the public schema. Add a test that sends an introspection query in the production configuration and asserts an error. Monitor for repeated introspection attempts. See [[GraphQL-Schema]] and [[GraphQL-Security-Testing]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install strawberry-graphql fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service that can run with introspection enabled or disabled through a lab configuration value. Expected output is a local startup line, which is illustrative.

### Sending an introspection query

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ __schema { queryType { name } } }"}'
```

With introspection enabled, the response contains a `data` object naming the query type. With it disabled, the response contains an error about an unknown or restricted field. These are illustrative lab outcomes, not captured output.

### A verification script

```python
import requests

DOC = "{ __schema { types { name } } }"

r = requests.post("http://127.0.0.1:8000/graphql",
                  json={"query": DOC}, timeout=5)
body = r.json()
print("errors" in body, "data" in body)
```

This script checks whether the local mock answers introspection. Install `requests` first. A hardened production configuration prints `True False`, meaning errors are present and no data is returned. Printed values are expected classes, not captured output.

### Build-time schema export

A better operational approach exports the SDL at build time from the code, stores it as an artifact, and uses that artifact for tooling. Developers get documentation without a runtime introspection endpoint. The pipeline can diff the artifact against the previous version. This pattern gives the productivity benefit without exposing the map in production.

## 5. Advanced Topics

### Partial introspection for partners

Some platforms want partners to discover a subset of the schema. A custom introspection layer can filter types and fields before returning them. This is complex to maintain and easy to bypass through error messages. A simpler approach is to publish a curated SDL document out of band and keep runtime introspection off.

### Introspection in federated graphs

A federated router may expose a composed supergraph that includes fields from several subgraphs. If introspection is enabled at the router, it publishes the entire composed schema, including internal fields that individual teams considered private. Disable introspection at the router in production and review the composed schema artifact for sensitive fields.

### Relationship to schema design

[[GraphQL-Schema]] argues that the schema is the attack surface. Introspection is the tool that publishes that surface to everyone. A minimal, reviewed schema makes introspection less dangerous; a hostile schema makes disabling introspection insufficient. Teams should do both: keep the schema clean and turn the discovery feature off in production.

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. Error messages depend on the GraphQL runtime and configuration.

### Reading an introspection result like an attacker

A full introspection response is large, but the useful parts are easy to extract. An attacker first looks at the root `queryType`, `mutationType`, and `subscriptionType`. The names of root fields show the main capabilities. A root mutation called `deleteAll`, `exportUsers`, `promote`, or `impersonate` deserves immediate attention. Next, the attacker reads each type's fields and looks for names associated with secrets: password, token, key, secret, hash, salt, internal, admin, role, and scope. Arguments are equally interesting. A field that accepts `url`, `path`, `command`, or `template` may lead to server-side request forgery, path traversal, command injection, or template injection.

The attacker also reads enum values. An enum of roles tells them which string to try in a mutation. An enum of states tells them which transitions exist. Deprecation reasons can be surprisingly informative; a field deprecated because it "bypasses the new checks" is an obvious target. Descriptions, if the schema includes them, often explain business rules in plain language.

For the defender, this exercise is a useful review technique. Export the schema, run the same search for sensitive names and dangerous argument names, and decide field by field whether each one belongs in the public graph. The review is far easier with the generated SDL than with source code scattered across services.

### Why disabling introspection can fail in practice

Teams sometimes set the configuration flag and consider the work finished. Several failure modes remain. A staging instance may keep introspection enabled and use production data. A separate GraphQL explorer route may expose a schema browser that performs introspection on the client's behalf. A gateway may rewrite requests and strip the flag. A federation router may have its own setting separate from each subgraph. A build artifact containing the SDL may be served from a static path. An error message may suggest field names even when the reserved fields are blocked.

Verify the effective behaviour from outside the network perimeter in the production configuration. Send the introspection document to every hostname you know, including staging, mobile backends, and partner gateways. Add the same request to a scheduled scan so a new deployment cannot silently re-enable it. Record the result as a test rather than a configuration claim.

### Error-based discovery

When reserved fields are blocked, an attacker can still learn names from validation errors. Many runtimes include a suggestion when a field name is close to a valid one. A document asking for `passwrodHash` may return a message suggesting `passwordHash`. Repeating this with guessed names reconstructs part of the schema. Some frameworks expose a query that lists valid fields in the error body for debugging. A production configuration should return a minimal message such as "field not found" without suggestions, and log the detailed validation error internally.

This is the same principle as generic error handling in REST: the client gets enough information to fix a legitimate mistake, and the attacker does not get a free map. The threshold differs by product. A developer-facing API may tolerate suggestions; a consumer API with personal data should not.

### Introspection and authorization testing

A tester can use introspection to build the authorization test matrix automatically. For each root query and mutation, generate a document that requests the field with a dummy argument. Send it with a low-privilege token and record which fields reject the request. For each type with sensitive fields, generate a document that requests those fields on a reachable object. This converts introspection from an attacker advantage into a tester advantage. The same tooling works with an exported SDL file when introspection is disabled. See [[GraphQL-Security-Testing]] and [[API-Authorization-Testing]].

### Applied context

This section applies the ideas above to GraphQL introspection. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses schema discovery controls, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

## References

- [GraphQL specification — Introspection](https://spec.graphql.org/October2021/#sec-Introspection) — GraphQL Foundation. Accessed 2026-11-26.
- [GraphQL documentation — Introspection](https://graphql.org/learn/introspection/) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [GraphQL Java — Schema and introspection configuration](https://www.graphql-java.com/documentation/schema/) — GraphQL Java. Accessed 2026-11-26.
- [Apollo Server — Disabling introspection](https://www.apollographql.com/docs/apollo-server/security/authentication#disabling-introspection) — Apollo. Accessed 2026-11-26.
- [PortSwigger — GraphQL security testing](https://portswigger.net/web-security/graphql) — PortSwigger. Accessed 2026-11-26.
- [CWE-200: Exposure of Sensitive Information to an Unauthorized Actor](https://cwe.mitre.org/data/definitions/200.html) — MITRE. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API9](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/) — OWASP. 2023. Accessed 2026-11-26.
