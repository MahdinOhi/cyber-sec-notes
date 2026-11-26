---
title: "GraphQL N-1 Problem"
aliases:
  - GraphQL N Plus One
tags:
  - web-security
  - api-security
  - graphql
  - performance
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL N-1 Problem

> [!info]+ Key idea
>
> The N plus one problem occurs when a resolver for a list of N items makes one extra backend call per item. One GraphQL document can therefore produce N+1 database queries. It is a performance defect with direct security consequences for availability and cost.

## 1. Fundamentals

### What the problem is

Imagine a query for twenty users with each user's orders. The top-level resolver fetches the users in one query. The `orders` field resolver then runs once for each user. If that resolver queries the database using the user's identifier, the server performs one query for users plus twenty queries for orders. The total is twenty-one. With a list of a thousand users, the total is one thousand and one.

The name describes the count: one initial query plus N follow-up queries. It is not a GraphQL bug. It is a consequence of resolving fields independently on a tree.

### Why it matters for security

A slow query caused by N+1 lookups consumes a worker thread and database connections for a long time. An attacker can construct a document with a large list field and nested child fields to multiply the effect. Under repeated requests, connection pools fill and legitimate users see timeouts. This is [[API4-2023-Unrestricted-Resource-Consumption]] expressed through the query language.

Cost is the second concern. Database queries and service calls may be metered. A document that looks like one request may spend hundreds of units of a partner API budget.

### Simple examples

1. `users { orders { id } }` with twenty users and twenty order queries.
2. `posts { comments { author { name } } }` with three levels of per-item lookups.
3. A resolver that calls an external HTTP service once per item.
4. A data loader that is recreated for each item, so it never batches anything.
5. A cache that is shared between principals and returns one user's data to another.

> [!warning]+ Batching reduces calls, not authorization
>
> A data loader that groups twenty lookups into one database call still needs to apply twenty authorization decisions. Do not skip checks because the call was batched.

### Terminology

| Term | Meaning |
|---|---|
| Data loader | A helper that collects keys during one execution tick and resolves them in one batch. |
| Batching | Combining several lookups into one backend call. |
| Caching | Reusing a result for a repeated key within one request. |
| Request scope | State that exists only for one GraphQL request. |
| Cardinality | The number of items a list field returns. |

## 2. Technical Internals

### Where the extra calls come from

GraphQL executes child resolvers with the parent value. If the parent is a user object containing only an identifier, the `orders` resolver must fetch orders using that identifier. Doing this inside the resolver for each parent produces N calls. A data loader changes the pattern by collecting all identifiers first and issuing one query with an `IN` clause.

```python
# Vulnerable local mock resolver pattern - DO NOT USE
def resolve_orders(parent, info):
    return database.get_orders_for_user(parent.id)   # one query per user
```

This function depends on a lab `database`. It is called once per user in a list. Expected behaviour is one query per user. That is the defect.

```python
# Corrected local mock with a per-request data loader
def resolve_orders(parent, info):
    return info.context["loaders"].orders.load(parent.id)
```

The loader collects identifiers from all parent objects during the same execution tick and issues one query. It depends on a loader stored in the request context. Expected behaviour is one query for all users in that tick. Note that the loader must be created per request; a global loader would mix cache entries across principals.

### Execution tick and batching

A data loader batches calls that occur in the same asynchronous tick. Resolvers at the same depth usually run together, so their keys collect into one batch. Resolvers at different depths cannot batch with each other, which is why a deeply nested query may still need several batches. Understanding this helps when interpreting logs: a well-batched query may show a handful of calls rather than one.

```mermaid
flowchart TD
  Q["Query requests users with orders"] --> U["Top-level resolver loads users once"]
  U --> L["Child resolver calls data loader per user"]
  L --> B["Loader collects all user IDs"]
  B --> D["One database query with IN clause"]
  D --> M["Loader distributes results to each parent"]
  M --> O["Response assembled"]
```

The diagram shows the loader as the point where many calls become one. The authorization decision remains per item and is applied when results are distributed.

### Measuring the problem

Instrument the database layer to count queries per GraphQL request. Add the count to the request log with a request id. A query that returns twenty users and issues twenty-one calls has a ratio that stands out. Alert on a high query count per request or on a high ratio of calls to returned items. Field level timing shows which resolver is responsible.

## 3. Security Analysis

### Root causes

1. No batching layer, so every child lookup is a separate call.
2. A data loader created globally instead of per request, causing cross-principal cache leakage.
3. No limit on list cardinality, so N can be very large.
4. A resolver that calls an expensive external service per item.
5. Missing authorization per item because the loader was treated as a trusted shortcut.

### Prerequisites

The attacker needs a schema with list fields and nested relations, plus the ability to send arbitrary documents. Such schemas are common.

### Exploitation mechanism

The attacker constructs a query with the largest list the schema allows and nests child fields. Aliases repeat the pattern. Batching sends many such documents at once. The server spends far more backend capacity than the HTTP request size suggests.

### Impact

Impact includes slow responses, exhausted connection pools, higher infrastructure cost, and denial of service. A cross-principal data loader cache adds a direct data disclosure risk: one user's result is served to another user with the same identifier.

### Detection and prevention

Count backend calls per request and per field. Set cardinality limits on list fields. Use per-request data loaders. Apply authorization per item. Include query count in rate limiting so a costly document consumes more budget. See [[GraphQL-Query-Depth-and-Complexity]] and [[GraphQL-Batching-and-Aliasing]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install strawberry-graphql fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service with a mock database that counts queries. Expected output is a local startup line, which is illustrative.

### A query that triggers the problem

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ users(limit: 20) { id orders { id } } }"}'
```

The document asks for twenty users and their orders. In the vulnerable mode the mock logs twenty-one queries. In the batched mode it logs two. These are illustrative lab outcomes, not captured output.

### A scripted comparison

```python
import requests

DOC = "{ users(limit: 20) { id orders { id } } }"

for mode in ["unbatched", "batched"]:
    r = requests.post("http://127.0.0.1:8000/graphql",
                      json={"query": DOC},
                      headers={"X-Lab-Mode": mode}, timeout=5)
    print(mode, "errors" in r.json())
```

This script sends the same document in two lab modes and prints whether errors occurred. Install `requests` first. A real lab exposes the query count through a debug header or a local log; do not expose it in production. The printed values are expected classes, not captured output.

### Framework support

GraphQL.js commonly uses the DataLoader library. GraphQL Java has batch loaders with a similar API. Strawberry and Graphene can use a per-request loader stored in context. In each case the loader is scoped to one request and keys include the principal where results are user-specific.

## 5. Advanced Topics

### Cross-request caching

A loader cache that lives longer than one request can serve stale data and leak across principals. A shared cache is safe only when the key includes the identity and the data is public. A common compromise is a short-lived shared cache for reference data that has no user-specific content. Record the key design in the review.

### Federation and remote data loaders

In a federated graph, a loader may batch calls to another subgraph. The same principle applies: collect keys, issue one call, distribute results. The remote call carries a service identity, and the receiving subgraph applies its own field policy. See [[Service-to-Service-Authorization]].

### Trade-offs

Batching improves performance but adds a layer of indirection that can hide authorization mistakes. Instrument both the loader and the resolver. A test that checks an unauthorized identifier through the loader proves the decision was not skipped. Performance work should never be allowed to remove a security check.

> [!note]+ What was not tested
>
> The resolvers and commands are lab illustrations written for this note. They were not executed. Query counts depend on the mock implementation.

### Applied context

This section applies the ideas above to the N plus one problem. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses backend call amplification, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

### Verification and regression tests

Verification answers a narrow question: does the deployed system make the decision the design requires? It is not the same as validation of the design itself. A system can correctly enforce a bad rule. Keep a human review of the expected decisions so a bad rule is caught before it is encoded.

Automate the repetitive part. Generate cases from the schema, run them with each test principal, and compare the observed decision with the expected one. Put the results in a short report that names any mismatch. A generated suite covers every operation, which a manual suite rarely does.

Keep a record of skipped checks. A check that could not run because of a missing test fixture is a known gap, not a pass. Visibility of gaps is what makes an automated programme trustworthy over time.

### Connecting the five depth levels

A good study session follows the order of this note. Read the overview, then draw the request flow from the internals section on paper. Add the decision points. For each decision, write one way it could be wrong. Then read the security analysis and compare your list with the one in the text.

Next, run the local example and confirm at least one failure and one success case. Finally, read the advanced section and note which ideas depend on infrastructure beyond one service. That structure turns passive reading into an active exercise.

Repeating the exercise for several notes builds a consistent mental model. The same request path appears again and again with different controls attached. Recognising that path is the goal.

### Questions for a threat model

Ask what the attacker learns from each response. A status code can confirm that an object exists. An error can reveal a field name or a library version. A timing difference can reveal whether a record was found. Even a correct denial can be an information leak if it differs from a missing object case.

Ask what the attacker can repeat. A single allowed action may be harmless; the same action repeated a million times may not. Identify operations that cost money, send messages, reserve stock, or write audit records, and give them separate budgets.

Ask what happens after a compromise. If one service or credential is taken, which other services can be reached? The answer should be small. If it is large, the policy needs tightening. This question turns a theoretical design review into a practical containment exercise.

### Evidence and reporting

A good report supports three readers. A developer needs enough detail to reproduce and fix the issue. A reviewer needs the expected decision and the observed one side by side. A manager needs the impact in business terms. Write a short entry that serves all three without repeating itself.

State the scope and the environment at the top. A finding found on a local mock is evidence about the mock, even when the same code runs in production. If you did not test production, say so. Extrapolation is legitimate only when it is labelled as such.

Close the loop after remediation. Rerun the exact evidence and record the new result. Attach it to the finding. A closed finding with before and after evidence is far more valuable than a finding marked fixed by assertion.

### Change management

Treat the deployed configuration and the deployed schema as production artifacts. They deserve the same review and version history as code. A change made through a management console should be exported and diffed so the declared state remains accurate. A change that cannot be exported is a blind spot.

Before a release, compare the candidate state with the approved state. Unexpected additions are either a mistake or an unreviewed feature. Both should stop the release until a human explains them. This check is mechanical and fast.

After a release, verify from outside. Send a request that should be denied and confirm that it is. A successful external check is stronger evidence than a configuration dump, because it proves the whole path is wired correctly.

### Relationship to adjacent controls

Controls overlap by design. A rate limit helps with credential guessing and also with object enumeration. A generic error prevents disclosure and also removes a discovery oracle. A scoped query prevents cross tenant access and also reduces accidental over fetching. Recognising the overlap helps you choose a fix that solves more than one finding.

Overlap is not redundancy. Two controls that address different failure modes are both needed. A rate limit that fails open and a scoped query that is missing are independent problems. Removing one because the other exists creates a single point of failure.

When you document a finding, name both the primary control and the adjacent controls that support it. This guides a remedy that is robust rather than minimal in the wrong way.

### Practice exercise

To test your understanding, answer these without looking back. What is the trust boundary in this topic? Which values cross it? Which decision should happen there? What is the smallest request that shows the decision is missing? Where would you put a regression test? If any answer is unclear, the corresponding section of the note is the place to revisit.

Then do the practical part. A clear explanation that has never been tested in a lab is fragile. Running one positive and one negative case anchors the idea. Keep the output, redacted, as evidence for your own notes.

End by writing a three sentence summary in your own words. If the summary is accurate and short, you understand the topic well enough to explain it to someone else, which is the standard this vault aims for.

## References

- [GraphQL documentation — Execution](https://graphql.org/learn/execution/) — GraphQL Foundation. Accessed 2026-11-26.
- [DataLoader documentation](https://github.com/graphql/dataloader) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [GraphQL Java — Batch loading](https://www.graphql-java.com/documentation/batch-loading/) — GraphQL Java. Accessed 2026-11-26.
- [CWE-770: Allocation of Resources Without Limits or Throttling](https://cwe.mitre.org/data/definitions/770.html) — MITRE. Accessed 2026-11-26.
- [PortSwigger — GraphQL security testing](https://portswigger.net/web-security/graphql) — PortSwigger. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP. 2023. Accessed 2026-11-26.
- [Strawberry GraphQL — Context](https://strawberry.rocks/docs/general/context) — Strawberry maintainers. Accessed 2026-11-26.
