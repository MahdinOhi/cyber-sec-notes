---
title: "GraphQL Security Testing"
aliases:
  - GraphQL Testing
tags:
  - web-security
  - api-security
  - graphql
  - testing
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Security Testing

> [!info]+ Key idea
>
> Testing a GraphQL API means testing the schema, the document, and each resolver. A single HTTP endpoint hides many operations, so tests must enumerate fields, check authorization per field, measure complexity, and verify that errors stay generic. Use a local mock API only.

## 1. Fundamentals

### What is different from REST testing

A REST test walks a list of URLs and methods. A GraphQL test walks a type system. The tester first obtains the schema through introspection or an exported SDL artifact. Then they generate documents that exercise each query, mutation, and subscription field. Variables are manipulated like REST parameters. Aliases and batching add dimensions that REST does not have.

The same three authorization questions apply: operation level, object level, and property level. Tests must use at least two accounts and at least two objects, one owned by each, because the object decision cannot be tested with a single account.

### A test plan in six parts

1. Map the schema and classify fields by sensitivity.
2. Check introspection and explorer exposure in the production configuration.
3. Test operation level authorization with a low-privilege token.
4. Test object level authorization with two accounts and two objects.
5. Test property level authorization by requesting sensitive fields.
6. Test resource controls with depth, alias, and batch probes.

Each part produces evidence: the document sent, the status code, and a redacted response. Never record real personal data in a test report.

> [!warning]+ Authorised labs only
>
> Every technique in this note is for a local mock API or an explicitly authorised environment. Do not send test documents to a system you do not own.

### Terminology

| Term | Meaning |
|---|---|
| Test matrix | A table of principals against operations and fields. |
| Schema artifact | An exported SDL file used when introspection is disabled. |
| Negative test | A request that should be denied. |
| Redaction | Removing secrets and personal data from recorded output. |

## 2. Technical Internals

### Building the test matrix

Read the schema and list every root query, mutation, and subscription. For each, record the required role and the expected behaviour for anonymous, low-privilege, and high-privilege principals. Then list fields that return or change sensitive values and record the field policy for each. A matrix with empty cells reveals missing decisions before any request is sent.

```mermaid
flowchart TD
  S["Obtain schema artifact"] --> M["Build principal by operation matrix"]
  M --> N["Generate negative test documents"]
  N --> X["Send documents to local mock"]
  X --> C["Compare results with expected decisions"]
  C --> F["Record mismatches as findings"]
```

The diagram shows the test as a comparison between expected decisions and observed results. Automation makes the comparison repeatable when the schema changes.

### Generating documents from SDL

A script can parse the SDL and create a minimal document for each field. For a field that returns an object, request its scalar subfields. For a field that takes arguments, supply dummy values and one value that names another user's object. The generated documents feed a test runner that sends them with each test principal. See [[API-Schema-Testing]] for the REST equivalent and [[OpenAPI-Based-Testing]] for schema-driven generation.

### Tool support

Burp Suite Community can intercept and replay GraphQL requests; its GraphQL-aware features help parse documents. OWASP ZAP can scan a local endpoint and includes GraphQL support in some releases. Postman collections can store documents and variables for each principal. `curl` is enough for targeted checks. Python with `requests` is best for generating many documents and comparing results.

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LOW_PRIV_TOKEN" \
  -d '{"query":"mutation { promoteUser(id: \"9\") { id role } }"}'
```

This command sends a privileged mutation with a low-privilege token to a local mock. The `-H` flags set content type and identity, and `-d` carries the document. Expected output is a denial. The result is illustrative, not captured.

### A Python matrix runner

```python
import requests

BASE = "http://127.0.0.1:8000/graphql"
PRINCIPALS = {
    "anonymous": {},
    "user": {"Authorization": "Bearer <lab-user>"},
    "admin": {"Authorization": "Bearer <lab-admin>"},
}
DOCS = {
    "read_profile": "{ me { id name } }",
    "promote": "mutation { promoteUser(id: \"9\") { id role } }",
}

for pname, headers in PRINCIPALS.items():
    for opname, query in DOCS.items():
        r = requests.post(BASE, json={"query": query},
                          headers=headers, timeout=5)
        print(pname, opname, r.status_code, "errors" in r.json())
```

This script sends two documents with three principals to the loopback mock. Install `requests` first. Expected classes are success for authorized pairs and denial for others. The printed lines are expected classes, not captured output. Store only redacted results.

## 3. Security Analysis

### Findings to look for

- Introspection enabled in a production-like configuration.
- A root field callable by a principal that should be denied.
- An object accessible by changing an identifier.
- A sensitive field readable without a field policy.
- Depth, alias, and batch limits missing or too high.
- Error responses containing stack traces, paths, or field suggestions.
- Subscription filters that name another principal's channel.
- CORS and transport settings that weaken token handling.

### Evidence quality

A good finding records the exact document, the principal role, the redacted response, and the expected decision. It explains the root cause in terms of resolver or policy, not only the symptom. It names the fix and a regression test. A report that says "GraphQL is insecure" is not useful; a report that says "the `salary` field has no field policy and is readable by any authenticated user" is actionable.

### Limitations

Automated scanning finds only what the schema reveals. A field that exists but is not in the exported artifact may be missed. Authorization bugs need two accounts and business context, which tools cannot infer. Complexity limits require measurement of normal traffic. Manual review and automated tests complement each other.

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn strawberry-graphql requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service with two roles, one sensitive field, and a depth limit. Expected output is a local startup line, which is illustrative. All records are dummy.

### Checking introspection

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ __schema { queryType { name } } }"}'
```

A hardened production configuration returns an error. The lab may enable it for schema export; record that difference in the report. These are illustrative outcomes, not captured output.

### Checking an alias burst

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ a: health b: health c: health d: health e: health f: health }"}'
```

A server with an alias limit rejects the document. Run this against the local mock only.

### Recording results safely

Use a table with columns for operation, principal, expected decision, observed decision, and evidence id. Redact tokens and personal data. Store the raw evidence in the lab, not in a shared document. The report refers to evidence ids so a reviewer can inspect the details in the authorised system.

## 5. Advanced Topics

### Continuous testing in the pipeline

Add the matrix runner to continuous integration. When the schema changes, the generated document set changes, and new fields enter the suite automatically. A new field with no expected decision is flagged. This is the most reliable way to prevent authorization regressions in a fast-moving GraphQL service.

### Fuzzing GraphQL inputs

Send random values of the declared types to each field, plus boundary values such as empty strings, very long strings, zero, negative numbers, and empty lists. Watch for unhandled exceptions and generic errors that change shape. Keep the fuzzing rate modest in the lab to avoid overwhelming the mock. See [[API-Fuzzing]].

### Relationship to other testing notes

This note focuses on GraphQL. [[API-Authorization-Testing]] and [[BOLA-Testing]] cover the general two-account method. [[API-Security-Automation]] covers pipeline integration. [[API-Traffic-Inspection]] covers capture and replay with proxies.

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. Results depend on the mock configuration.

### Applied context

This section applies the ideas above to GraphQL security testing. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses schema driven test matrices, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [PortSwigger — GraphQL security testing](https://portswigger.net/web-security/graphql) — PortSwigger. Accessed 2026-11-26.
- [GraphQL specification — Introspection](https://spec.graphql.org/October2021/#sec-Introspection) — GraphQL Foundation. Accessed 2026-11-26.
- [Burp Suite documentation](https://portswigger.net/burp/documentation) — PortSwigger. Accessed 2026-11-26.
- [OWASP ZAP documentation](https://www.zaproxy.org/docs/) — OWASP. Accessed 2026-11-26.
- [Postman documentation — Scripting](https://learning.postman.com/docs/writing-scripts/intro-to-scripts/) — Postman. Accessed 2026-11-26.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-26.
