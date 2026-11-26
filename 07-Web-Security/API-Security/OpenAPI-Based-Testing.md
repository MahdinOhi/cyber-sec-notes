---
title: "OpenAPI-Based Testing"
aliases:
  - OpenAPI Testing
tags:
  - web-security
  - api-security
  - testing
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OpenAPI-Based Testing

> [!info]+ Key idea
>
> An OpenAPI document is a machine-readable description of a REST API. A tester uses it as a source of truth to generate requests, check response shapes, and keep a test suite in sync with the API. The document is an input to testing, not a promise that the implementation matches it.

## 1. Fundamentals

### What OpenAPI provides

An OpenAPI document lists paths, operations, parameters, request bodies, response codes, and schemas for data types. Tools can read it to generate client code, documentation, and tests. For a security tester, it answers two questions: what should be tested, and what should the response look like.

The document may be served by the API at a path such as `/openapi.json`, or stored as a file in the repository. Fetching it from the running service is better because it reflects what is deployed. A file in a repository describes an intention that may differ from reality. Compare both when they are available.

### Simple examples

1. Every `path` and `method` in the document becomes one request in a generated suite.
2. A parameter declared with `maxLength: 64` produces a boundary test at 64 and 65 characters.
3. A response schema with required fields becomes a shape check.
4. A path present in the running API but absent from the document is a drift finding.
5. A schema declares `role` in a request body, which prompts a property level authorization test.

> [!note]+ Related notes
>
> [[OpenAPI-Specifications]] explains the document structure. [[API-Schema-Testing]] compares contract with behaviour. This note focuses on driving tests from the document.

### Terminology

| Term | Meaning |
|---|---|
| Path item | The operations defined for one URL path. |
| Operation | A method plus its parameters and responses. |
| Schema object | A definition of a data shape. |
| Reference | A pointer to a reusable component in the document. |
| Security scheme | The declared authentication method for an operation. |

## 2. Technical Internals

### Generating a test suite

A script loads the document, walks `paths`, and generates one request per operation. It fills required parameters with dummy values that satisfy the declared type. It selects a response example or schema. It then sends each request to a local mock and checks the status against the declared response codes.

```mermaid
flowchart TD
  O["Load OpenAPI document"] --> P["Walk paths and methods"]
  P --> V["Generate dummy values from schemas"]
  V --> X["Send requests to local mock"]
  X --> C["Compare status and shape"]
  C --> F["Record mismatches"]
```

The diagram shows generation as a pipeline. Because the document is structured, the pipeline is deterministic and repeatable.

### Reading the document in Python

```python
import requests

spec = requests.get("http://127.0.0.1:8000/openapi.json", timeout=5).json()

for path, item in spec.get("paths", {}).items():
    for method, operation in item.items():
        if method.lower() not in {"get", "post", "put", "patch", "delete"}:
            continue
        security = "auth" if operation.get("security") else "anonymous"
        print(method.upper(), path, security)
```

This script prints each documented operation with a note about its declared security requirement. Install `requests` first. Expected output is one line per operation. Printed values are illustrative expectations, not captured output. An operation with no `security` entry deserves a manual check because it may still be protected by global configuration.

### Generating boundary values

A schema object may declare `type`, `format`, `minimum`, `maximum`, `minLength`, `maxLength`, `enum`, and `required`. A generator reads these and produces valid, just-below, just-above, and wrong-type values. An enum produces one request per value, which can reveal a value that changes privilege. A `format: uri` field produces malformed URLs and non-HTTP schemes. See [[API-Input-Validation-Testing]].

### Checking declared security

An operation with a declared `security` requirement should reject a request with no credentials. A tester sends each operation anonymously and confirms a `401` or `403`. An operation whose documented scheme is an API key should reject a bearer token, and vice versa. A mismatch between documentation and behaviour is either a documentation error or a security gap.

## 3. Security Analysis

### Root causes found

1. An operation missing from the document, which escapes review and testing.
2. A declared security requirement that the implementation does not enforce.
3. A response schema that omits sensitive fields actually returned.
4. A request schema that omits fields the implementation accepts.
5. A stale document that describes an older version.

### Impact

Undocumented operations and schema gaps often carry weak controls because no review covered them. A response mismatch can be a data exposure. A request mismatch can be mass assignment. A stale document undermines every test generated from it.

### Prevention

Generate the document from code and publish it from the running service. Add a pipeline check that fails when the served document differs from the approved version. Generate tests from the served document so a new operation enters the suite automatically. See [[API9-2023-Improper-Inventory-Management]] and [[API-Schema-Testing]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock that serves `/openapi.json`. Expected output is a local startup line, which is illustrative. The document describes two paths and one schema.

### Fetching the document

```bash
curl -s "http://127.0.0.1:8000/openapi.json" | head -c 500
```

The command fetches the document and shows the first five hundred bytes. `head -c` limits output so the terminal stays readable. Expected output is the beginning of a JSON document. It is illustrative, not captured output.

### A generated negative request

```bash
curl -s -i "http://127.0.0.1:8000/api/orders"
```

If the document declares authentication for this path, the anonymous request should be rejected. A `200` is a finding. Run this only against the local mock.

### Tool support

OWASP ZAP can import an OpenAPI document and scan the declared endpoints. Postman can import the same document into a collection with example requests. Python is best for custom generation and assertions. Burp Suite Community can capture the generated requests for manual review. See [[API-Traffic-Inspection]].

## 5. Advanced Topics

### Differential testing across versions

Fetch the document from each deployed version and diff them. A field removed in the new version but present in the old one needs an explicit decision: is the old version still supported, and does it have the same security controls? Deprecated versions often keep weaker validation. See [[API-Versioning-Risks]].

### Generated authorization matrices

Combine the operation list with a set of test principals to build an authorization matrix automatically. Each operation is sent with each principal, and the expected decision comes from a policy file. See [[API-Authorization-Testing]]. The generator ensures a new operation cannot silently escape the matrix.

### Limitations

A document describes intended behaviour, not all behaviour. Undocumented routes, debug endpoints, and parser quirks are invisible to a document-driven suite. Pair this testing with [[API-Discovery]] and [[API-Fuzzing]].

> [!note]+ What was not tested
>
> The script and commands are lab illustrations written for this note. They were not executed. Document structure depends on the framework.

### Applied context

This section applies the ideas above to OpenAPI based testing. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses schema driven generation, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — OpenAPI Initiative. Accessed 2026-11-26.
- [Swagger/OpenAPI tooling](https://swagger.io/tools/) — SmartBear. Accessed 2026-11-26.
- [OWASP ZAP documentation — API scanning](https://www.zaproxy.org/docs/) — OWASP. Accessed 2026-11-26.
- [Postman documentation — Importing OpenAPI](https://learning.postman.com/docs/collections/importing-data-into-postman/) — Postman. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API9](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CWE-1059: Insufficient Technical Documentation](https://cwe.mitre.org/data/definitions/1059.html) — MITRE. Accessed 2026-11-26.
- [FastAPI — OpenAPI generation](https://fastapi.tiangolo.com/tutorial/metadata/) — FastAPI. Accessed 2026-11-26.
