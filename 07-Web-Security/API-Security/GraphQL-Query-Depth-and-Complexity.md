---
title: "GraphQL Query Depth and Complexity"
aliases:
  - GraphQL Query Depth
  - GraphQL Complexity Limits
tags:
  - web-security
  - api-security
  - graphql
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Query Depth and Complexity

> [!info]+ Key idea
>
> A small GraphQL document can request a very large amount of work by nesting fields or repeating them with aliases. Depth limits stop deep trees; complexity limits stop wide trees. Both run before any resolver executes.

## 1. Fundamentals

### Why a document is not a cost

In REST, one HTTP request usually maps to one handler and a predictable amount of work. In GraphQL, one document maps to a tree of fields. Each level can multiply the number of resolver calls. A query for a user's orders and each order's items can turn one request into hundreds of lookups. The HTTP request size bears no relation to the work performed.

This is an availability and cost problem. An attacker sends a small document that consumes a large share of CPU, database connections, and memory. Because the request looks ordinary to a gateway that counts bytes and requests, a standard rate limit does not stop it. This connects directly to [[API4-2023-Unrestricted-Resource-Consumption]].

### Depth and complexity defined

Depth is the longest path from a root field to a leaf in the document. A query `user { orders { items { name } } }` has depth four if the root counts as one. Depth control rejects documents deeper than a limit.

Complexity is an estimated cost calculated from the tree. A simple scheme assigns one point per field and multiplies by expected list sizes. A field declared to return up to 100 items contributes 100 times the cost of its subtree. A complexity limit rejects documents above a budget.

Depth and complexity are complementary. A depth limit alone allows a flat query with fifty aliases. A complexity limit alone allows deep nesting if the cost estimate does not account for multipliers. Most servers enforce both.

### Simple examples

1. A query nests `friends { friends { friends { ... } } }` twenty levels deep.
2. A query repeats an expensive field under fifty aliases.
3. A list field with no declared maximum returns every row, and the cost estimator assumes one.
4. A fragment spreads into a deeply nested pattern, bypassing a naive text-based depth check.
5. A batch of documents stays under rate limits while consuming large capacity.

> [!warning]+ Text checks are not enough
>
> Counting braces or lines in the raw document fails because fragments, variables, and inline spreads change the executed tree. Analyse the parsed document against the schema.

### Terminology

| Term | Meaning |
|---|---|
| Depth | Number of field levels from root to leaf. |
| Complexity score | An estimated cost computed from the parsed document. |
| Alias | A client-supplied name for a field result. |
| Fragment | A reusable selection set that can be spread into a query. |
| Cycle | A schema where types reference each other, allowing repeated nesting. |
| Budget | The maximum allowed complexity score for one operation. |

## 2. Technical Internals

### Computation algorithm

A typical estimator walks the parsed tree. It assigns a base cost to each field and multiplies by the expected cardinality of list fields. The expected cardinality comes from schema metadata or a configured default. It adds costs for aliases and counts fragment spreads as part of the tree. It returns a score before execution starts.

```python
# Local illustration of a simple complexity estimate
BASE_COST = 1
DEFAULT_LIST_SIZE = 10

def estimate(field_node, schema, multiplicity=1):
    cost = BASE_COST * multiplicity
    for child in field_node.selections:
        child_mult = multiplicity
        if is_list(field_node, schema):
            child_mult *= declared_max(field_node, schema, DEFAULT_LIST_SIZE)
        cost += estimate(child, schema, child_mult)
    return cost
```

This function depends on lab helpers `is_list` and `declared_max`. It multiplies child costs by list size. Expected behaviour is that a nested list query scores much higher than a flat one. The implementation must handle fragments and cycles, which this illustration omits for clarity.

### Depth checking

Depth checking walks the tree and records the maximum number of field levels. A limit might be ten for public clients and higher for trusted internal clients. The check must count through fragments, because a client can hide depth in a named fragment. It should also handle recursive types: a schema where `User` has a `friends: [User]` field permits arbitrary nesting unless the limit stops it.

```graphql
query Deep {
  user(id: 7) {
    friends {
      friends {
        friends {
          id
        }
      }
    }
  }
}
```

This document has depth five. A limit of four rejects it before any resolver runs. The error should be generic and the attempt should be logged.

### Where to enforce

Enforcement happens after parsing and validation, before execution. Some runtimes provide an analysis hook; others require a custom validation rule. A gateway with GraphQL parsing can also reject documents. Doing both is useful: the gateway stops gross abuse early, and the server applies precise budgets based on the schema.

```mermaid
flowchart TD
  C["Client sends document"] --> S["Size limit at edge"]
  S --> P["Parse document"]
  P --> D{"Depth within limit?"}
  D -- "No" --> F["Return 400"]
  D -- "Yes" --> X["Compute complexity score"]
  X --> B{"Score within budget?"}
  B -- "No" --> F
  B -- "Yes" --> E["Execute resolvers"]
```

The diagram places both gates before execution. This ordering is the whole point: a rejected document costs only parsing, not data access.

### Configuring budgets

Set budgets from measured normal traffic. Start in log-only mode, record the complexity of real documents, and choose a threshold above the legitimate maximum. A threshold set too low breaks mobile clients that request larger shapes. A threshold set too high leaves the API exposed. Review the value when the schema changes, because a new list field changes the cost of every query that includes it.

## 3. Security Analysis

### Root causes

1. No depth or complexity limit, so work is unbounded.
2. A limit applied to HTTP request size instead of the parsed tree.
3. A limit that ignores fragments or aliases.
4. A list field with no declared maximum, so the estimator underestimates cost.
5. A single limit for all clients, so a trusted partner and an anonymous user have the same budget.
6. Enforcement after execution, which is too late to protect resources.

### Prerequisites

The attacker needs a schema map and the ability to send arbitrary documents. Introspection provides the map. Without it, common field names and recursion in the schema are enough.

### Exploitation mechanism

The attacker constructs a document that maximises cost per byte. Aliases repeat an expensive field. Fragments make the tree hard to filter with text rules. Batching places many documents in one request. The attacker stays below HTTP request size limits and request rate limits while consuming large capacity.

### Impact

Impact includes slow responses for legitimate users, exhausted database connection pools, increased cloud cost, and a service that appears down. A persistent query abuse can be as damaging as a volumetric network attack with far fewer bytes.

### Detection and prevention

Log depth and complexity for every document with the principal and operation name. Alert on rejected documents and on a rising average complexity. Enforce size, depth, and complexity limits before execution. Declare list maxima in the schema. Apply different budgets to client tiers. See [[API-Rate-Limit-Testing]] and [[GraphQL-Security-Testing]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install strawberry-graphql fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service with a configurable depth limit of four and a complexity budget of one hundred. Expected output is a local startup line, which is illustrative.

### Sending a deep query

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ user(id: 7) { friends { friends { friends { id } } } } }"}'
```

The document has depth five. A server with a limit of four returns an error before executing resolvers. These are illustrative lab outcomes, not captured output.

### Sending an aliased query

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ a: expensiveReport users: expensiveReport c: expensiveReport }"}'
```

The same expensive field is requested under three aliases. A complexity estimator counts all three. A naive field-name counter would see one. Run this only against the local mock.

### A scripted measurement

```python
import requests

DOCS = {
    "shallow": "{ user(id: 7) { id name } }",
    "deep": "{ user(id: 7) { friends { friends { friends { id } } } } }",
}

for name, query in DOCS.items():
    r = requests.post("http://127.0.0.1:8000/graphql",
                      json={"query": query}, timeout=5)
    print(name, r.status_code, "errors" in r.json())
```

This script compares a shallow and a deep document against the local mock. Install `requests` first. A secure server rejects the deep one. Printed values are expected classes, not captured output.

## 5. Advanced Topics

### Cost-aware rate limiting

Instead of counting requests, count complexity points over a time window. A token bucket can consume points rather than tokens. This makes limits fair across clients with different document shapes. A batch of documents spends its total cost from the same bucket. See [[GraphQL-Batching-and-Aliasing]].

### Schema-driven cardinality

The accuracy of a complexity estimate depends on list size metadata. A schema directive can declare the maximum number of items a field returns. Resolvers must enforce that maximum; otherwise the estimate is fiction. When a field's maximum changes, the estimator and the resolver change together, and the pipeline verifies both.

### Trade-offs and false positives

A strict budget may reject legitimate reporting queries. Provide a separate endpoint or client tier with a higher budget for those cases, rather than weakening the default. Publish the budget in documentation so client developers can design within it. A rejection should include a stable error code that clients can handle.

> [!note]+ What was not tested
>
> The estimator and commands are lab illustrations written for this note. They were not executed. Limits depend on the configuration of the mock.

### Applied context

This section applies the ideas above to query depth and complexity. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses pre execution cost limits, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

### How this fails in production

Production differs from the lab in three ways: many clients, long lived credentials, and independent teams. A rule that works for one client may break another. A credential created for a migration may remain valid for years. A service added by one team may not be visible to another. Each difference widens the gap between what the design says and what runs.

Mitigate the gap with automation at creation time. Require an owner, a purpose, and a retirement date when an endpoint or credential is created. Generate tests from the deployed artifact so a new operation enters the suite automatically. Compare observed traffic with the declared inventory on a schedule.

Accept that some drift will happen. The goal is a short gap between deployment and detection, not a perfect static state. A drift that is found and corrected in a day is very different from one that survives for a year.

### Verification and regression tests

Write the expected decision before you send the request. If you decide afterwards, any response can be rationalised. A small policy file that lists principal, operation, object, and expected decision gives the test a clear oracle. Keep that file under review alongside the code.

Use two layers of testing. A fast unit level test checks the policy function directly. A slower integration test sends real requests through the running service and confirms the decision is actually enforced. The first catches logic errors; the second catches wiring errors. Skipping either leaves a common failure mode untested.

When a defect is found, add its exact request to the suite before fixing it. Watch it fail, then fix the code and watch it pass. This sequence proves the test detects the defect. A test added after the fix may pass for the wrong reason.

### Connecting the five depth levels

Beginners often want a rule to memorise. This subject rewards a different approach. Learn the definition, then learn where the decision happens, then learn how it fails, then practise the fix, and finally learn how the same idea behaves across services. Each level makes the next one easier.

The internals are the hinge. Without them, the security analysis looks like a list of unrelated attacks. With them, each attack is a specific decision that was skipped at a specific point. That is a much smaller thing to remember and much easier to recognise in code.

Use the advanced section as a map for later study. It points to identity systems, policy engines, distributed tracing, and automation. Those topics are easier once the single service case is understood.

### Questions for a threat model

Start with the assets. What data or capability does this feature expose? Who should never see it? Then list the entry points: routes, fields, methods, messages, and jobs. For each entry point, identify the principal and the object it can reach.

Follow the data backwards from the most sensitive field to every resolver or handler that can produce it. Each path needs a decision. A policy applied only at the first path leaves the others open. This backwards walk is more reliable than reading handlers in file order.

Finish with the failure cases. If a dependency is unavailable, does the system deny or allow? If a limit store cannot be reached, does the limit fail open? If a certificate expires, does the connection stop? Secure defaults in failure cases are a hallmark of a resilient design.

### Evidence and reporting

Keep raw evidence inside the authorised environment. A report is a summary with redacted snippets. This protects secrets and personal data and keeps the report readable. A reviewer who needs full detail can open the evidence by its identifier in the system that holds it.

Label anything you did not observe as illustrative. A status code you expect is not a status code you captured. Recording that distinction builds trust in the report. It also prevents a reader from treating a lab example as proof about a production system.

Write the root cause in one sentence. 'The handler did not compare the object owner with the authenticated principal' is useful. 'Access control was weak' is not. A precise root cause points to the fix and helps the reader recognise the same defect elsewhere.

### Change management

Security regressions are cheap to prevent and expensive to find. The cheapest prevention is a gate in the pipeline that fails when a declared expectation is violated. The next cheapest is a reviewer who asks the same four questions on every change. The most expensive is an incident response team discovering the gap months later.

Keep the expectations in a small, readable file. If the file grows large, split it by domain rather than removing detail. A test that cannot be read cannot be trusted. A reviewer should be able to see that the new endpoint has a decision without searching through code.

Track the age of exceptions. A temporary exception with no expiry becomes permanent. An exception that expires forces a fresh decision, which is exactly what a changing system needs.

## References

- [GraphQL specification — Selection sets](https://spec.graphql.org/October2021/#sec-Selection-Sets) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [GraphQL Java — Max query depth and complexity](https://www.graphql-java.com/documentation/advanced/security/) — GraphQL Java. Accessed 2026-11-26.
- [Apollo Router — Query cost and limits](https://www.apollographql.com/docs/graphos/routing/security/) — Apollo. Accessed 2026-11-26.
- [CWE-770: Allocation of Resources Without Limits or Throttling](https://cwe.mitre.org/data/definitions/770.html) — MITRE. Accessed 2026-11-26.
- [PortSwigger — GraphQL security testing](https://portswigger.net/web-security/graphql) — PortSwigger. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP. 2023. Accessed 2026-11-26.
- [GraphQL over HTTP specification](https://graphql.org/learn/serving-over-http/) — GraphQL Foundation. Accessed 2026-11-26.
