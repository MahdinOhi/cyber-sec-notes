---
title: "GraphQL Batching and Aliasing"
aliases:
  - GraphQL Batching
  - GraphQL Aliases
tags:
  - web-security
  - api-security
  - graphql
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Batching and Aliasing

> [!info]+ Key idea
>
> Aliasing lets a client request the same field many times in one document. Batching lets a client send many documents in one HTTP request. Both are legitimate GraphQL features, and both multiply work while hiding it from request-based security controls.

## 1. Fundamentals

### Aliasing

An alias gives a field a client-chosen name in the response:

```graphql
query {
  first: user(id: 7) { id name }
  second: user(id: 8) { id name }
  third: user(id: 9) { id name }
}
```

Three aliases produce three lookups in one document. This is useful for fetching several objects without three round trips. It is also useful to an attacker who wants to repeat an expensive field many times. A rate limit that counts fields by name sees one distinct field; a complexity estimator that walks the tree sees three.

### Batching

Batching places several operations in one HTTP request. A client may send a JSON array of GraphQL requests. The server executes each one and returns an array of responses. This reduces network round trips for mobile applications. It also lets an attacker place dozens of documents behind one HTTP request, defeating a counter that measures requests per second.

Some deployments also allow multiple operations in one document, selected by `operationName`. That is a different feature from HTTP batching, but it has the same effect: many operations behind one request.

### Simple examples

1. A document repeats a costly report field under one hundred aliases.
2. An HTTP batch carries fifty mutations in one POST request.
3. A document contains an authorized query and an unauthorised mutation; the client names only the query in `operationName`.
4. Batch limits are applied per document but not to the total across the array.
5. Aliases are used to probe many object identifiers in one request, speeding up enumeration.

> [!warning]+ Count operations, not HTTP requests
>
> A gateway that counts POST requests cannot see aliases or batch entries. Rate limits must operate on parsed operations or on a complexity score.

### Terminology

| Term | Meaning |
|---|---|
| Alias | A client-supplied response key for a field. |
| Batch | An array of GraphQL requests in one HTTP message. |
| Operation selection | Choosing which operation in a document to run via `operationName`. |
| Cost budget | The maximum total work allowed for one request. |

## 2. Technical Internals

### Aliases in the execution tree

Each alias is a separate node in the parsed tree. The runtime calls the resolver once for each alias. Caching may reduce backend calls when the arguments are identical, but the resolver work and result assembly still happen. An estimator must count each alias node. A naive de-duplication by field name undercounts the cost.

```graphql
query {
  a: search(term: "lab") { id }
  b: search(term: "lab") { id }
  c: search(term: "lab") { id }
}
```

If the server caches identical lookups, the database sees one call. The executor still builds three result trees. If the search term differs slightly on each alias, caching does not help and the database sees three calls.

### Batch handling

A batch-aware server applies authentication once to the HTTP request, then validates and budgets each entry. The total cost of the array must be within one overall limit. If each entry is allowed a full budget independently, an attacker can multiply the budget by the batch size.

```http
POST /graphql HTTP/1.1
Host: 127.0.0.1:8000
Content-Type: application/json

[
  {"query":"{ health }"},
  {"query":"{ health }"},
  {"query":"{ health }"}
]
```

This batch contains three operations. A secure server enforces a maximum batch size and a total complexity budget. Expected output is an array of three response objects. The example uses a harmless local field.

### Operation selection and logging

When a document contains several operations, `operationName` selects one. The attacker can label a mutation innocuously. Logs must record the executed root fields and types, not only the supplied name. Authorization must apply to the selected operation, not to the first one in the text. See [[GraphQL-Queries-and-Mutations]].

### Enforcement flow diagram

```mermaid
flowchart TD
  C["Client sends HTTP request"] --> B{"Batch size within limit?"}
  B -- "No" --> F["Return 400"]
  B -- "Yes" --> S["Parse each operation"]
  S --> X["Sum complexity across all entries"]
  X --> T{"Total within budget?"}
  T -- "No" --> F
  T -- "Yes" --> E["Execute operations"]
```

The diagram budgets the total before execution. Per-entry limits alone are insufficient.

## 3. Security Analysis

### Root causes

1. No alias counting in the complexity estimator.
2. No maximum batch size or total batch budget.
3. Rate limits keyed to HTTP requests.
4. Logs that trust `operationName`.
5. Authorization that inspects only one operation in a multi-operation document.
6. Enumeration made cheap by batching identifier probes.

### Prerequisites

The attacker needs a client that can send raw GraphQL documents and knowledge of the schema. Batch syntax is documented in many client libraries, so no special tooling is needed.

### Exploitation mechanism

The attacker builds a document or batch that maximises operations per HTTP request. Each operation repeats an expensive field or probes an identifier. A per-request limit stays satisfied while the total work grows. Aliases make the document small and hard to inspect by eye.

### Impact

Impact includes resource exhaustion, faster enumeration of object identifiers, and bypass of rate limits intended to protect paid or sensitive operations. A batch of mutations can also create many state changes before a detector fires.

### Detection and prevention

Log operation count, alias count, batch size, total complexity, and principal. Alert on documents with many aliases and on batches near the maximum. Enforce a maximum alias count, a maximum batch size, and a total complexity budget. Count rate limit tokens per operation rather than per request. See [[GraphQL-Query-Depth-and-Complexity]] and [[Gateway-Rate-Limiting]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install strawberry-graphql fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service with a batch limit of five and an alias limit of ten. Expected output is a local startup line, which is illustrative.

### Testing aliasing

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ a: health b: health c: health d: health e: health f: health }"}'
```

The document uses six aliases. A server with a limit of ten allows it; a lower limit rejects it. These are illustrative lab outcomes, not captured output.

### Testing batch size

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '[{"query":"{ health }"},{"query":"{ health }"},{"query":"{ health }"},{"query":"{ health }"},{"query":"{ health }"},{"query":"{ health }"}]'
```

The array contains six operations. A secure server returns an error for exceeding the batch limit. The target is the local mock only.

### A Python probe

```python
import requests

doc = " ".join(f"a{i}: health" for i in range(20))
r = requests.post("http://127.0.0.1:8000/graphql",
                  json={"query": "{" + doc + "}"}, timeout=5)
print(r.status_code, "errors" in r.json())
```

This script builds twenty aliases and sends them to the local mock. Install `requests` first. A server that enforces an alias limit returns an error. Printed values are expected classes, not captured output.

## 5. Advanced Topics

### Fair budgeting across clients

Different clients have different needs. A mobile application may batch aggressively to save battery, while a third-party integration may send single documents. Assign budgets per client identity and document them. A shared budget across a client's concurrent requests prevents a distributed bypass where many connections each stay just under the limit.

### Caching and aliases

A response cache keyed only by operation name will collide when aliases change the response shape. Include the full document and variables in the key, or disable caching for documents with aliases. Automatic Persisted Queries hash the full document, which naturally handles aliases.

### Relationship to other controls

Aliasing and batching amplify the problems in [[GraphQL-N-1-Problem]] and [[GraphQL-Query-Depth-and-Complexity]]. They also affect [[API4-2023-Unrestricted-Resource-Consumption]] because they multiply cost per HTTP request. A complete defence applies limits at the edge, in validation, and in the rate limiter.

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. Limits depend on the mock configuration.

### Applied context

This section applies the ideas above to batching and aliasing. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses multiplied operations per request, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

### Questions for a threat model

Who can call this operation, and how is that identity established? What values does the caller supply, and which of those values name a server side object? Which of those objects can be shared, inherited, or delegated? What happens if the caller supplies an identifier for an object owned by someone else? What happens if the caller repeats the operation many times?

Where does the request cross a trust boundary, and which component makes the decision at that boundary? Can the decision be reached through another route, another method, another version, or another hostname? Is the decision recorded, and can an investigator reconstruct it later?

Answer these questions for a new feature before implementation. The answers become a small design record. During review, compare the record with the code. A mismatch is a finding that is much cheaper to fix at design time than after release.

### Evidence and reporting

A finding is only useful if another engineer can reproduce it. Record the exact request, the principal role, the expected decision, the observed decision, and the state change. Redact tokens and personal data before saving. Give the evidence an identifier so the report can refer to it without repeating sensitive values.

Distinguish a confirmed defect from an observation. An undocumented endpoint is an observation until you show what happens when it is called. A verbose error is an observation until you show which internal detail it reveals. A report that mixes observations with confirmed defects loses credibility.

Include the fix and a regression test in the finding. The fix names the layer where the decision belongs. The test proves the wrong case fails. A report without these two items leaves the reader to do the hardest part of the work again.

### Change management

Most defects arrive through ordinary changes. A new field, a new route, a new client, or a new dependency changes the attack surface without anyone deciding that security should change. Attach a short security question to each change: does this add a request value, a reachable object, a new principal, or a new outbound call?

If the answer is yes, name the decision that covers it. A decision with no owner is a gap. Add the case to the test suite before the change lands. A generated suite does this automatically; a manual suite needs a reviewer to remember.

Review the removal side too. When a credential, version, or route is retired, confirm that it stopped serving traffic. A retirement that only changes documentation leaves the old path live. This is one of the most common sources of long lived exposure.

### Relationship to adjacent controls

This topic does not stand alone. Authentication establishes the principal; authorization uses it. Validation shapes the input; error handling shapes the output. Rate limiting bounds the volume; logging records the decision. A gateway applies some checks, a service applies others, and a mesh applies a third set. Each is a piece of one request path.

When a control fails, check the adjacent ones before assuming the whole design is wrong. A missing ownership check is not fixed by a better token. A verbose error is not fixed by a stricter schema. Naming the exact failed control keeps the remedy small and testable.

Use the links in this note to follow the request into the next layer. Reading two or three adjacent notes in sequence builds a mental model that no single note can provide. The model is the goal, not a collection of definitions.

## References

- [GraphQL specification — Aliases](https://spec.graphql.org/October2021/#sec-Aliases) — GraphQL Foundation. Accessed 2026-11-26.
- [GraphQL over HTTP — Batching](https://graphql.org/learn/serving-over-http/) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Apollo Router — Security and limits](https://www.apollographql.com/docs/graphos/routing/security/) — Apollo. Accessed 2026-11-26.
- [PortSwigger — GraphQL security testing](https://portswigger.net/web-security/graphql) — PortSwigger. Accessed 2026-11-26.
- [CWE-770: Allocation of Resources Without Limits or Throttling](https://cwe.mitre.org/data/definitions/770.html) — MITRE. Accessed 2026-11-26.
- [GraphQL Java — Instrumentation](https://www.graphql-java.com/documentation/instrumentation/) — GraphQL Java. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP. 2023. Accessed 2026-11-26.
