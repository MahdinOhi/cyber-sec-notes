---
title: "API Input Validation Testing"
aliases:
  - Input Validation Testing
tags:
  - web-security
  - api-security
  - testing
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Input Validation Testing

> [!info]+ Key idea
>
> Input validation testing checks whether an API rejects malformed, oversized, and unexpected values before using them. The tester sends boundary values, wrong types, unknown fields, and dangerous strings to a local mock, then looks for unhandled errors or state changes.

## 1. Fundamentals

### What to test

Validation has two layers. Schema validation checks types and required fields. Business validation checks length, range, format, and allowed values. A test covers both. The tester sends a value that is syntactically valid but violates a business rule, such as a negative amount or a string longer than the documented maximum.

Unknown fields deserve special attention. A handler that binds all request fields onto a model may accept `role` or `ownerId` even though the client never sends them. This is mass assignment, part of API3 in the 2023 list. See [[API3-2023-Broken-Object-Property-Level-Authorization]].

### Test categories

1. Type mismatches: a string where a number is expected.
2. Boundary values: zero, negative, maximum, and one above maximum.
3. Length: empty string, very long string, and Unicode edge cases.
4. Structure: nested objects and lists that are too deep or too long.
5. Unknown fields: fields not declared in the schema.
6. Format: URLs, emails, dates, and identifiers that are malformed.
7. Dangerous content: strings that would be dangerous in HTML, SQL, a shell, or a URL.

> [!warning]+ Local lab only
>
> Send malformed and dangerous strings only to a mock API bound to `127.0.0.1`. Never send injection payloads to a system you do not own.

### Terminology

| Term | Meaning |
|---|---|
| Boundary value | A value at the edge of an allowed range. |
| Overposting | Sending a field the client should not control. |
| Type confusion | Supplying a value of a different type than expected. |
| Fail closed | Rejecting a request when validation cannot complete. |

## 2. Technical Internals

### Designing the test set

For each parameter, read the schema or documentation and write down the expected rule. Then create one value that satisfies the rule, one just below it, one just above it, and one clearly wrong. Add a value of a different JSON type. Add a field that is not in the schema. This small set catches most validation defects without a large fuzzing campaign.

```mermaid
flowchart TD
  S["Read parameter rules from schema"] --> V["Build valid and invalid values"]
  V --> X["Send each to local mock"]
  X --> R["Compare response with expectation"]
  R --> F["Flag accepted invalid values"]
```

The diagram shows validation testing as a comparison against declared rules. Without a written rule, a tester cannot decide whether a response is correct.

### Overposting test

```bash
curl -s -i -X PATCH "http://127.0.0.1:8000/api/users/me" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LAB_TOKEN" \
  -d '{"name":"Lab","role":"admin","ownerId":"other"}'
```

The body includes two fields an ordinary user should not set. A secure API rejects or ignores them. A vulnerable one changes the stored role or owner. Verify the stored object after the request. These are illustrative lab outcomes, not captured output.

### Boundary test

```bash
curl -s -i "http://127.0.0.1:8000/api/users?limit=0"
curl -s -i "http://127.0.0.1:8000/api/users?limit=1000000"
```

The first value is below the minimum and the second above the maximum. A secure API returns `400` for both. A vulnerable one may return an error or a huge response. See [[API-Request-Limits]].

### A Python check

```python
import requests

BASE = "http://127.0.0.1:8000/api/orders"
CASES = [
    {"quantity": 0},
    {"quantity": -1},
    {"quantity": "many"},
    {"quantity": 1, "debug": True},
]

for body in CASES:
    r = requests.post(BASE, json=body,
                      headers={"Authorization": "Bearer <lab-token>"},
                      timeout=5)
    print(body, r.status_code)
```

This script sends four invalid bodies to the local mock. Install `requests` first. A secure API rejects each with a client error. Printed values are expected classes, not captured output.

## 3. Security Analysis

### Root causes found

1. Trusting schema coercion as business validation.
2. Binding request fields directly onto storage models.
3. No maximum on strings, lists, or numbers.
4. Validation after the expensive operation instead of before.
5. Different validation rules across API versions.

### Impact

Impacts include mass assignment and privilege escalation, injection at downstream sinks, denial of service through oversized inputs, and data corruption through out-of-range values. A validation gap often combines with another category to produce a serious finding.

### Detection and prevention

Log rejected field names and validation reasons without logging secrets. Alert when a client sends many unknown fields. Prevent with allowlists, strict schemas, bounded scalars, and validation before work. Return a consistent `400` or `422` with a stable code. See [[API-Input-Validation]] and [[GraphQL-Input-Validation-and-Errors]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock with a strict Pydantic model on one endpoint and a deliberately permissive model on another. Expected output is a local startup line, which is illustrative.

### Comparing endpoints

Send the overposting body to both endpoints. The strict one returns `422` and the permissive one accepts `role`. Record the response and the stored state. This side-by-side comparison is a good teaching example because the difference is one model declaration.

### Tool support

Burp Suite Community can send one request and vary a parameter manually. OWASP ZAP has fuzzing features that use a file of values. Postman can pre-request scripts that generate boundary values. Python is best for structured cases. See [[API-Fuzzing]] for a broader automated approach.

### Recording results

Use a table with parameter, supplied value, expected response, observed response, and state change. Mark a case as a finding only when an invalid value is accepted or causes an unhandled error. A rejected value with a verbose message is an information disclosure finding instead.

## 5. Advanced Topics

### Content-type confusion

A handler may validate JSON but accept form data or XML on the same route. A tester changes the `Content-Type` and repeats invalid values. A secure API accepts only the declared content type. This is especially relevant when a gateway and an application parse bodies differently.

### Validation across versions

An older API version may have looser validation. Test each version separately and report differences. Shared middleware is the durable fix, because it applies rules to every version. See [[API-Versioning-Risks]].

### Relationship to fuzzing

Manual boundary tests are precise and fast. Fuzzing explores a larger space and finds unexpected parser behaviour. Use both: manual tests prove known rules; fuzzing finds rules nobody wrote down. See [[API-Fuzzing]] and [[API-Schema-Testing]].

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. Responses depend on the mock configuration.

### Applied context

This section applies the ideas above to API input validation testing. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses boundary and overposting cases, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API3](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
- [Pydantic documentation — Validation](https://docs.pydantic.dev/latest/concepts/validation/) — Pydantic. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Input Validation Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/) — OWASP. Accessed 2026-11-26.
- [CWE-20: Improper Input Validation](https://cwe.mitre.org/data/definitions/20.html) — MITRE. Accessed 2026-11-26.
- [OWASP ZAP fuzzing documentation](https://www.zaproxy.org/docs/desktop/addons/fuzzer/) — OWASP. Accessed 2026-11-26.
- [FastAPI request body validation](https://fastapi.tiangolo.com/tutorial/body/) — FastAPI. Accessed 2026-11-26.
