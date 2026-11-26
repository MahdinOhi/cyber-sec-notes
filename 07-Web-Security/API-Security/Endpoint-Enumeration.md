---
title: "Endpoint Enumeration"
aliases:
  - Endpoint Enumeration
tags:
  - web-security
  - api-security
  - testing
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Endpoint Enumeration

> [!info]+ Key idea
>
> Endpoint enumeration maps the methods, parameters, and versions of a known API. It turns a hostname into a list of testable operations. The work relies on schemas, response differences, and careful observation, all inside an authorised local lab.

## 1. Fundamentals

### What enumeration adds to discovery

Discovery finds that an API exists and where it lives. Enumeration answers finer questions. Which HTTP methods does a path accept? Which query parameters change behaviour? Which versions are live? Which administrative paths exist? Which fields does a GraphQL operation accept? The output is a matrix of requests ready for authorization and input testing.

Enumeration is not brute force for its own sake. A good tester derives candidates from the application's naming conventions and from any published schema. Random wordlists are a last resort.

### Simple examples

1. A path returns `200` for `GET` and `405` for `DELETE`, showing the method set.
2. A response changes when `?format=xml` is added, revealing a alternate serializer.
3. An error for a missing field names the expected parameter.
4. A `404` for an unknown identifier and a `403` for an existing one of another user reveals object existence.
5. GraphQL introspection lists every field and argument.

> [!warning]+ Authorised scope only
>
> Enumeration sends many requests. Keep every target local or within an explicitly authorised scope. Do not enumerate a public system you do not own.

### Terminology

| Term | Meaning |
|---|---|
| Method probing | Testing which HTTP methods a path accepts. |
| Verb tampering | Using an unexpected method to bypass a control. |
| Status oracle | A response difference that reveals information. |
| Parameter discovery | Finding the inputs a handler accepts. |

## 2. Technical Internals

### Method probing

Send each standard method to a path and compare statuses. A `405 Method Not Allowed` means the path exists but the method is not accepted. A `404` may mean the path does not exist. A `200` or `201` means the method is active and needs authorization testing. A difference between methods is often where a control is missing: a developer may protect `GET` and forget `DELETE`.

```bash
for m in GET POST PUT PATCH DELETE OPTIONS; do
  curl -s -o /dev/null -w "$m %{http_code}\n" -X "$m" \
    "http://127.0.0.1:8000/api/users/7"
done
```

The loop sends six methods to one local path. `-X` selects the method and `-w` prints the status. Expected output is a status per method. These are illustrative lab outcomes, not captured output. A `200` on `DELETE` with an ordinary user token would be a finding.

### Parameter discovery

Parameters appear in the path, the query string, headers, and the body. Remove or rename one at a time and observe the response. An error that lists expected fields is a useful source. A schema artifact is better: it declares every parameter and type. See [[OpenAPI-Based-Testing]].

```bash
curl -s -i "http://127.0.0.1:8000/api/users?limit=1&offset=0&include=orders"
```

This request uses three query parameters against the local mock. Compare it with a request that omits `include`. A changed response shape reveals that the parameter is active. Do not use real personal data in the lab.

### Response oracles

A status code, response length, response time, or header can reveal whether an object exists. A `404` for one identifier and `403` for another suggests that the second object exists. A slightly longer response time for a valid identifier can be measured. These oracles make enumeration efficient. They are also a security weakness in the API, because they leak object existence. See [[Endpoint-Enumeration]] findings in [[BOLA-Testing]].

```mermaid
flowchart TD
  C["Known host and base path"] --> M["Probe methods"]
  M --> P["Probe parameters"]
  P --> V["Probe versions"]
  V --> R["Record response differences"]
  R --> T["Matrix of testable operations"]
```

The diagram shows enumeration as progressive refinement. Each step narrows what the later authorization tests must cover.

### GraphQL enumeration

For GraphQL, enumerate fields rather than paths. Introspection lists them when enabled. Otherwise, send candidate field names and read validation errors. Some runtimes suggest close names, which accelerates discovery. Record root fields and sensitive fields separately. See [[GraphQL-Introspection]].

## 3. Security Analysis

### Root causes that enumeration exploits

1. Verbose errors that list expected parameters or field names.
2. Different status codes for existing and missing objects.
3. Administrative paths reachable without a separate entry point.
4. Methods accepted that no client uses.
5. Deprecated versions still live.

### Impact of enumeration findings

Enumeration itself is a mapping activity. The findings become serious when combined with a missing control: an undocumented administrative method is a function level authorization issue, and a status oracle is an information disclosure. Report the combination, not only the map.

### Prevention

Return uniform errors for missing and forbidden objects. Remove unused methods. Document every endpoint in a maintained schema. Retire old versions. Remove verbose validation messages from production. See [[API8-2023-Security-Misconfiguration]] and [[API9-2023-Improper-Inventory-Management]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock with one path that accepts three methods and one undocumented query parameter. Expected output is a local startup line, which is illustrative.

### A method probe script

```python
import requests

url = "http://127.0.0.1:8000/api/users/7"
for method in ["GET", "POST", "PUT", "PATCH", "DELETE"]:
    r = requests.request(method, url, timeout=5)
    print(method, r.status_code)
```

This script probes five methods against the local mock. Install `requests` first. Expected classes are `200` for allowed methods and `405` for others. Printed values are illustrative.

### Recording a matrix

Use columns for path, method, anonymous status, user status, and admin status. Fill the matrix during enumeration, then complete it during authorization testing. A cell with an unexpected status is a candidate finding. Store redacted evidence only.

### Tool support

Burp Suite Community and OWASP ZAP can capture and replay method probes. Postman can store each request in a collection with variables for tokens. `curl` is sufficient for small matrices. Python is best for repeating probes across many paths. See [[API-Security-Automation]].

## 5. Advanced Topics

### Automated schema-driven enumeration

When an OpenAPI document exists, generate one request per path and method with valid dummy parameters. This covers the documented surface exactly. Then probe for undocumented paths using patterns derived from the documented ones, such as replacing `users` with `admins`. The combination catches both documented and shadow endpoints.

### Rate-aware enumeration

Enumeration can trigger rate limits. A tester should slow probes or use a lab with generous limits. In a real engagement, rate limits are themselves a finding if they are too strict for legitimate clients; document that separately. A testing tool that ignores `429` responses produces noisy results.

### Relationship to discovery and authorization

[[API-Discovery]] finds hosts and base paths. This note refines them into operations. [[API-Authorization-Testing]] then checks whether each operation is reachable by the wrong principal. The three steps form a linear workflow.

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. Statuses depend on the mock configuration.

### Applied context

This section applies the ideas above to endpoint enumeration. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses methods, parameters, and versions, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [OWASP Web Security Testing Guide — Testing HTTP Methods](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/03-Testing_for_HTTP_Methods_and_XST) — OWASP. Accessed 2026-11-26.
- [RFC 9110 — HTTP Semantics, method definitions](https://www.rfc-editor.org/rfc/rfc9110) — IETF. 2022. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API9](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/) — OWASP. 2023. Accessed 2026-11-26.
- [PortSwigger — HTTP methods](https://portswigger.net/web-security/http-methods) — PortSwigger. Accessed 2026-11-26.
- [OWASP ZAP documentation](https://www.zaproxy.org/docs/) — OWASP. Accessed 2026-11-26.
- [Postman documentation — Collections](https://learning.postman.com/docs/collections/overview/) — Postman. Accessed 2026-11-26.
- [CWE-204: Observable Response Discrepancy](https://cwe.mitre.org/data/definitions/204.html) — MITRE. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API5](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
