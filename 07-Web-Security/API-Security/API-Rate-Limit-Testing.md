---
title: "API Rate Limit Testing"
aliases:
  - Rate Limit Testing
tags:
  - web-security
  - api-security
  - testing
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Rate Limit Testing

> [!info]+ Key idea
>
> Rate limit testing verifies that an API enforces its documented request quota, returns a clear `429` response, and cannot be bypassed by changing headers or keys. The tester measures the observed limit against the declared limit in a local lab.

## 1. Fundamentals

### What to verify

A rate limit has a declared behaviour: a number of requests per window, a burst allowance, and a response when the limit is reached. Testing checks four things: the limit is enforced, the response is `429` with `Retry-After`, the limit is keyed to a verified identity, and the limit applies to every route that should be protected.

A tester also checks the failure mode. If the limiter's backing store is unavailable, does the API fail open? A fail-open design gives an attacker a bypass during an incident. See [[Gateway-Rate-Limiting]].

### Simple examples

1. A key allowed one hundred requests per minute still works on request 101.
2. A `429` response has no `Retry-After`, so clients retry immediately.
3. Changing `X-API-Key` to a new value grants a fresh bucket without a valid key.
4. A login endpoint has no limit, allowing password guessing.
5. Ten gateway instances each enforce a limit, so the effective limit is ten times the documented value.

> [!warning]+ Keep load local
>
> Rate tests send many requests. Point them only at a loopback mock. Never load test a public or shared service without authorisation.

### Terminology

| Term | Meaning |
|---|---|
| Declared limit | The documented allowance for a client. |
| Observed limit | The number of requests that actually succeed. |
| Burst | A short-term allowance above the sustained rate. |
| Key rotation bypass | Changing a client-controlled value to get a fresh bucket. |

## 2. Technical Internals

### Measuring the limit

Send requests at a controlled rate and record status codes. Start below the declared limit to establish a baseline, then exceed it and observe the first rejection. Repeat with a second key to confirm independent buckets. Repeat with a modified header to see whether the key can be forged.

```bash
for i in $(seq 1 12); do
  curl -s -o /dev/null -w "%{http_code} " \
    "http://127.0.0.1:8080/api/ping" \
    -H "X-API-Key: lab-key"
done
```

The loop sends twelve local requests and prints status codes. `-o /dev/null` discards bodies and `-w` prints only the status. With a bucket capacity of five, the expected pattern is five `200` values then `429`, subject to refill timing. These are illustrative lab outcomes, not captured output.

### Checking Retry-After

```bash
curl -s -i "http://127.0.0.1:8080/api/ping" \
  -H "X-API-Key: lab-key" | grep -i "retry-after"
```

After the bucket is empty, a correct response includes a numeric or HTTP-date `Retry-After`. The `grep` filters for it. Run the earlier loop first to exhaust the bucket. The expected output is one header line, which is illustrative.

### Key identity tests

Send the same request with a valid key, a missing key, a random key, and a client-supplied identity header. A secure limiter rejects a missing or invalid key before counting. If a random key always gets a fresh bucket, the limit is not tied to a real client identity; that may be acceptable for anonymous traffic but must be documented.

```mermaid
flowchart TD
  C["Send repeated requests"] --> B["Record status codes"]
  B --> F["Find first 429"]
  F --> H{"Retry-After present?"}
  H -- "No" --> G["Finding: poor client guidance"]
  H -- "Yes" --> K["Change identity key"]
  K --> X{"New bucket granted?"}
  X -- "Yes" --> Y["Finding: key not verified"]
  X -- "No" --> P["Limit behaves correctly"]
```

The diagram shows the test as a sequence of checks. Each branch maps to a concrete finding.

### Distributed limit verification

A single-instance lab cannot prove distributed behaviour. A lab with two gateway instances sharing a store can. Send requests through each instance alternately and confirm the combined count respects one limit. If each instance grants a full bucket, the effective limit is multiplied. This is a common production defect.

## 3. Security Analysis

### Root causes found

1. Missing limits on authentication and paid endpoints.
2. Limits keyed to client-controlled headers.
3. Local counters in a multi-instance deployment.
4. Fail-open behaviour during store outages.
5. No `Retry-After`, causing retry storms.
6. Limits applied only to some routes or versions.

### Impact

A bypass enables credential guessing, object enumeration, resource exhaustion, and cost abuse. The technical impact depends on what the limited endpoint does.

### Prevention

Enforce limits with shared state at the edge and key them to verified identity. Apply stricter limits to anonymous traffic. Return `429` with `Retry-After`. Fail closed for authenticated clients. Include application-level bounds for page size and complexity. See [[API4-2023-Unrestricted-Resource-Consumption]] and [[Gateway-Rate-Limiting]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn gateway_mock:app --host 127.0.0.1 --port 8080
```

This starts a loopback gateway with a small bucket. Expected output is a local startup line, which is illustrative.

### A measurement script

```python
import requests

url = "http://127.0.0.1:8080/api/ping"
for i in range(12):
    r = requests.get(url, headers={"X-API-Key": "lab-key"}, timeout=5)
    print(i, r.status_code, r.headers.get("Retry-After"))
```

This script records status and retry hints for twelve local requests. Install `requests` first. Expected classes are `200` then `429` with a numeric hint. Printed values are expected classes, not captured output.

### Tool support

`curl` is enough for a small loop. Postman can run a collection repeatedly with a runner. Burp Suite Community can repeat a request and show status codes. OWASP ZAP can send a sequence. Python gives precise timing and structured results. See [[API-Security-Automation]] for pipeline integration.

### Reporting

Record the declared limit, the observed first-rejection request number, the response headers, and the result of key changes. Note any timing sensitivity, because refill rates make exact counts variable. Label all output as illustrative unless captured in your own lab.

## 5. Advanced Topics

### Cost-based quotas

A request count is a proxy for cost. A better quota deducts points based on complexity or on paid operations. GraphQL can count complexity points; a paid endpoint can count messages sent. Testing those quotas requires measuring the internal counter, which in a lab can be exposed through a debug header. Do not expose it in production.

### Temporal patterns

A fixed window allows a boundary burst. A tester sends the limit at the end of one window and again at the start of the next. The observed spike is a finding if the design claims a smooth rate. A sliding window or token bucket avoids it.

### Relationship to business flows

A rate limit protects capacity, but business abuse may stay below the limit and still harm the business. See [[API6-2023-Unrestricted-Access-to-Sensitive-Business-Flows]]. Report both controls separately.

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. Counts depend on timing and mock configuration.

### Applied context

This section applies the ideas above to API rate limit testing. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses quota enforcement and bypass, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [RFC 6585 — 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585) — IETF. 2012. Accessed 2026-11-26.
- [OWASP Rate Limiting Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Rate_Limiting_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API4](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP. 2023. Accessed 2026-11-26.
- [MDN — Retry-After](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Retry-After) — Mozilla. Accessed 2026-11-26.
- [Burp Suite documentation](https://portswigger.net/burp/documentation) — PortSwigger. Accessed 2026-11-26.
- [OWASP ZAP documentation](https://www.zaproxy.org/docs/) — OWASP. Accessed 2026-11-26.
- [CWE-770: Allocation of Resources Without Limits or Throttling](https://cwe.mitre.org/data/definitions/770.html) — MITRE. Accessed 2026-11-26.
- [Kong Gateway — Rate Limiting plugin](https://docs.konghq.com/hub/kong-inc/rate-limiting/) — Kong. Accessed 2026-11-26.
