---
title: "BOLA Testing"
aliases:
  - BOLA Testing
  - IDOR Testing
tags:
  - web-security
  - api-security
  - testing
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# BOLA Testing

> [!info]+ Key idea
>
> BOLA testing proves whether an API checks that a caller owns the object named in a request. The method is simple: authenticate as user A, request an object owned by user B, and observe whether the API denies it. Repeat for every action on every endpoint that accepts an identifier.

## 1. Fundamentals

### What a BOLA test looks for

Broken Object Level Authorization happens when an endpoint accepts an object identifier and fails to verify the caller's right to that object. The tester changes the identifier to one owned by another principal. A successful response is the finding. A denial means the check held.

BOLA is the top API risk in the 2023 list, so this test deserves care. It differs from function level testing because the endpoint is legitimate for the caller; only the object is wrong.

### The four-cell pattern

Two users and two objects give four cells. A accesses A's object, A accesses B's object, B accesses B's object, and B accesses A's object. The diagonal cells should succeed; the off-diagonal cells should fail. A missing diagonal control means the test setup is wrong. A successful off-diagonal cell is a finding.

```mermaid
flowchart TD
  A["User A"] --> AO["Own object: expect allow"]
  A --> BO["B object: expect deny"]
  C["User B"] --> BO2["Own object: expect allow"]
  C --> AO2["A object: expect deny"]
```

The diagram shows the four cases. Every endpoint that accepts an identifier needs this pattern for each action: read, update, and delete.

### Simple examples

1. `GET /api/orders/7` with Bob's token returns Alice's order.
2. `PATCH /api/users/9` with Alice's token changes Bob's profile.
3. A GraphQL mutation `deleteDocument(id: "doc-88")` deletes another user's document.
4. A UUID is guessed from a shared link and works with a different account.
5. A `403` for an existing object and a `404` for a missing one reveal existence even though access is denied.

> [!warning]+ Use a local lab
>
> Create two dummy users and their objects on `127.0.0.1`. Do not test object access on a system you do not own.

### Terminology

| Term | Meaning |
|---|---|
| Object identifier | The value naming a record in the request. |
| Cross-account request | A request using one principal for another's object. |
| Enumeration oracle | A response difference that reveals object existence. |
| Tenant boundary | The isolation between customers of a shared service. |

## 2. Technical Internals

### Where identifiers hide

Attackers and testers look in the path, the query string, headers, and the body. A handler may check the path identifier and accept a different identifier in the body. GraphQL carries identifiers in variables. A file download may use a document key in the URL fragment or a header. Cover all locations in the test matrix.

### Response interpretation

A `200` with the other user's data is a clear finding. A `200` with an empty body may still mean a state change; verify the object afterwards. A `403` confirms the object exists. A `404` may be a correct denial or a missing object. To distinguish, compare a known missing identifier with a known existing one owned by the other user. A consistent difference is an oracle and a separate finding.

```bash
# Positive control
curl -s -i "http://127.0.0.1:8000/api/orders/7" \
  -H "Authorization: Bearer $ALICE_TOKEN"

# Cross-account test
curl -s -i "http://127.0.0.1:8000/api/orders/7" \
  -H "Authorization: Bearer $BOB_TOKEN"
```

The first request must return Alice's order. The second is the actual BOLA test. These are illustrative lab outcomes, not captured output.

### Sequential identifiers and UUIDs

Sequential integers make enumeration easy, but unpredictable identifiers are not a fix. A UUID may leak in a link, a log, a notification, or a related object. The test should use an identifier the tester obtained through a legitimate path for the other user, such as a shared link in the lab. The point is to prove the authorization decision, not to prove the identifier can be guessed.

### Test script

```python
import requests

BASE = "http://127.0.0.1:8000"
TOKENS = {"alice": "<lab-alice>", "bob": "<lab-bob>"}

for owner, path in [("alice", "/api/orders/7"), ("bob", "/api/orders/8")]:
    for caller in ["alice", "bob"]:
        r = requests.get(BASE + path,
                         headers={"Authorization": f"Bearer {TOKENS[caller]}"},
                         timeout=5)
        print(owner, path, caller, r.status_code)
```

This script runs the four-cell pattern for two orders. Install `requests` first. Expected statuses are `200` for the owner and a client error for the other caller. Printed values are expected classes, not captured output.

## 3. Security Analysis

### Root causes

1. A repository lookup by identifier with no owner filter.
2. Ownership compared to a client-supplied user field instead of the token subject.
3. A check on the parent object but not on a child endpoint.
4. A GraphQL mutation with no ownership check.
5. A list endpoint that filters by owner while a detail endpoint does not.

### Impact

Impact includes disclosure, modification, and deletion of another user's data. In some cases an object is a session, a reset token, or an API key, which leads to account takeover. Cross-tenant access is the most severe business case.

### Detection and mitigation

Log the principal, object identifier, action, and decision. Alert on a principal accessing many identifiers in sequence. Prevent with scoped queries that include the owner or tenant, central policy checks, and automated tests that block deployment when a cross-account case succeeds. See [[API1-2023-Broken-Object-Level-Authorization]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock with two users, two orders, and a detail endpoint. Expected output is a local startup line, which is illustrative. Use dummy orders only.

### Testing update and delete

```bash
curl -s -i -X PATCH "http://127.0.0.1:8000/api/orders/7" \
  -H "Authorization: Bearer $BOB_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"destination":"attacker@lab.local"}'
```

A secure API denies the change. A vulnerable one modifies Alice's order. Verify the state afterwards with Alice's token. These are illustrative lab outcomes, not captured output.

### GraphQL variant

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $BOB_TOKEN" \
  -d '{"query":"mutation { deleteDocument(id: \"doc-alice\") }"}'
```

This mutation targets Alice's document with Bob's token. The OWASP API1 page uses a similar GraphQL deletion example. Run the command only against the local mock.

### Tool support

Burp Suite Community can replay a captured request with a second token. OWASP ZAP can automate repeated requests with an input value from a file. Postman collections can store the four-cell pattern with token variables. Python is best for a full matrix across many endpoints.

## 5. Advanced Topics

### Relationship graphs

Team-owned and delegated objects complicate the test. A document may be accessible to every member of a team. The four-cell pattern still works but the expectation changes based on membership. Create two users in the same team and one outside it. The test proves the policy matches the design rather than a simple owner comparison. See [[GraphQL-Authorization]].

### Tenant isolation testing

In a multi-tenant product, the object's tenant must match the principal's tenant. Test with users in different tenants and objects in each. A user who can cross tenant boundaries is a critical finding. Include audit logging in the evidence.

### Continuous regression testing

BOLA tests are cheap and deterministic, so they belong in continuous integration. A small suite with two accounts and a few objects runs on every change. A new endpoint that accepts an identifier and lacks the check fails the build. See [[API-Authorization-Testing]] and [[API-Security-Automation]].

> [!note]+ What was not tested
>
> The commands and scripts are lab illustrations written for this note. They were not executed. Statuses depend on the mock configuration.

### Applied context

This section applies the ideas above to BOLA testing. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses cross account object access, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [OWASP API Security Top 10 2023 — API1](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP Authorization Testing Automation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Testing_Automation_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Insecure Direct Object References](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/04-Testing_for_Insecure_Direct_Object_References) — OWASP. Accessed 2026-11-26.
- [CWE-639: Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-26.
- [PortSwigger — Access control vulnerabilities and privilege escalation](https://portswigger.net/web-security/access-control) — PortSwigger. Accessed 2026-11-26.
- [Burp Suite documentation](https://portswigger.net/burp/documentation) — PortSwigger. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
