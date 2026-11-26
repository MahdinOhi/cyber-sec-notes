---
title: "API Schema Testing"
aliases:
  - Schema Testing
tags:
  - web-security
  - api-security
  - testing
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Schema Testing

> [!info]+ Key idea
>
> Schema testing compares what an API claims with what it actually returns and accepts. A response field that is not in the schema, or a request field the schema does not declare, is a finding. The test uses an OpenAPI document or a GraphQL SDL artifact as the expected contract.

## 1. Fundamentals

### Why schemas are testable contracts

A machine-readable schema declares paths, methods, parameters, request bodies, response codes, and data types. That makes it a test oracle. Instead of guessing whether a field should be present, a tester compares the response with the declaration. A mismatch is either a documentation defect or an implementation defect, and both matter.

Schemas also reveal what to test. Every declared parameter has a type and often a format. Every declared response has a shape. A generated test suite can cover the declared surface completely, which manual testing rarely achieves.

### Two directions

Response testing asks whether the API returns only declared fields and types. Extra fields are potential data exposure, which is API3 in the 2023 list. Request testing asks whether the API rejects undeclared fields and wrong types. Accepting an undeclared `role` field is mass assignment.

```mermaid
flowchart TD
  S["Load schema artifact"] --> R["Send valid requests"]
  R --> C["Compare responses with declared shapes"]
  C --> X["Extra or missing fields"]
  R --> I["Send undeclared request fields"]
  I --> A["Check whether rejected"]
```

The diagram shows two directions. A complete test covers both.

### Simple examples

1. A response includes `passwordHash` while the schema declares only `id` and `name`.
2. A request with `role: admin` is accepted although the schema does not declare `role`.
3. A field declared as an integer returns a string.
4. A new path appears in the running API but not in the schema file.
5. A deprecated path appears in the schema long after its sunset date.

> [!note]+ Related notes
>
> [[OpenAPI-Specifications]] explains the document format. [[OpenAPI-Based-Testing]] shows how to drive tests from it. This note focuses on comparing contract with behaviour.

### Terminology

| Term | Meaning |
|---|---|
| Contract | The declared shape of requests and responses. |
| Schema drift | A difference between the running API and the artifact. |
| Additional properties | Fields present beyond those declared. |
| Contract test | An automated comparison of behaviour with the contract. |

## 2. Technical Internals

### Checking response fields

A test sends a valid request for each operation and compares the response keys with the declared properties. A strict comparison flags undeclared keys. Some APIs intentionally return extra metadata such as request ids; add those to the schema rather than ignoring them in the test.

```python
import requests

doc = requests.get("http://127.0.0.1:8000/openapi.json", timeout=5).json()
declared = set(doc["components"]["schemas"]["User"]["properties"])

r = requests.get("http://127.0.0.1:8000/api/users/7", timeout=5)
actual = set(r.json().keys())
print("undeclared:", sorted(actual - declared))
print("missing:", sorted(declared - actual))
```

This script loads a local OpenAPI document and compares declared properties with a live response. Install `requests` first. A secure API prints no undeclared fields. Printed values are expected classes, not captured output. The schema keys depend on the document structure.

### Checking request fields

For each request body schema, send one request that adds a field not in the schema. A strict API rejects it with `400` or `422`. An API that silently ignores it is safe from mass assignment but harder to monitor; an API that accepts and stores it is vulnerable. Compare the stored object afterwards to distinguish ignore from accept.

```bash
curl -s -i -X PATCH "http://127.0.0.1:8000/api/users/me" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LAB_TOKEN" \
  -d '{"name":"Lab","role":"admin"}'
```

The body adds `role`, which an ordinary user should not set. These are illustrative lab outcomes, not captured output. Verify the stored role after the request.

### Drift detection

Fetch the schema artifact from every environment on a schedule and diff it with the approved version. A new path, a new request field, or a new response field triggers review. A path that disappeared may indicate a rollback. The diff is more reliable than a human reading release notes. See [[API-Inventory-and-Shadow-APIs]].

### GraphQL schema testing

For GraphQL, compare the generated SDL with the reviewed artifact. Then send documents that request sensitive field names and check field policy. A field that validates successfully for a low-privilege principal is a finding. See [[GraphQL-Schema]] and [[GraphQL-Authorization]].

## 3. Security Analysis

### Root causes found

1. Returning storage entities directly, so new columns appear automatically.
2. Binding request bodies to models without an allowlist.
3. A schema that is maintained by hand and drifts from code.
4. Deprecated paths that remain in the artifact and in the service.
5. A generated schema that publishes internal types.

### Impact

Undeclared response fields can expose secrets. Accepted undeclared request fields can change roles, prices, or ownership. Schema drift means the security review covered a contract that is not deployed. Each is a real finding with a different remedy.

### Prevention

Generate schemas from code and publish them from the running service. Use DTOs that declare only public fields. Reject unknown request fields. Diff artifacts in the pipeline. Assign an owner to every schema change. See [[API3-2023-Broken-Object-Property-Level-Authorization]] and [[API9-2023-Improper-Inventory-Management]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback mock that publishes `/openapi.json` and has one endpoint returning an extra field deliberately. Expected output is a local startup line, which is illustrative.

### Running the comparison

Use the Python script above. A secure variant of the mock declares all returned fields; the vulnerable variant omits one. The difference in output is the finding. Record the exact field name and the request that revealed it.

### Tool support

Postman can compare a response body against a schema in a test script. OWASP ZAP can import an OpenAPI document and scan the declared endpoints. Burp Suite Community can replay requests for manual comparison. Python is best for exact key comparisons. See [[OpenAPI-Based-Testing]].

### Reporting

Record the artifact version, the environment, the operation, the expected shape, and the observed difference. State whether the issue is a documentation defect or an implementation defect. If a secret appeared in a response, treat it as exposed and recommend rotation.

## 5. Advanced Topics

### Contract tests in continuous integration

A contract test runs on every build. It fetches the schema from a test instance and compares the shape of a canned response. A new field fails the build until it is added to the schema and reviewed. This prevents silent exposure when a database column is added.

### Semantic versus structural checks

Structural checks compare keys and types. Semantic checks compare constraints such as a maximum length or an enum's allowed values. A field declared as a string that returns a twenty-megabyte value is structurally valid but semantically wrong. Include bound checks from [[API-Input-Validation-Testing]] in the suite.

### Relationship to fuzzing

Schema tests prove declared behaviour. Fuzzing explores undeclared behaviour and parser edge cases. A mature suite runs both. See [[API-Fuzzing]].

> [!note]+ What was not tested
>
> The script and commands are lab illustrations written for this note. They were not executed. Schema paths and keys depend on the framework.

### Applied context

This section applies the ideas above to API schema testing. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses contract versus behavior, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

### Relationship to adjacent controls

A useful exercise is to take one request and list every control that touches it, in order. Transport security protects the bytes. The gateway authenticates and counts. The application validates, authorises, and executes. The database scopes the query. The response is filtered, logged, and cached according to policy. Each control answers a different question.

A defect in one control can make another irrelevant. If identity can be forged, authorization cannot help. If a response is cached without identity in the key, field policy cannot help. Understanding the order tells you which fix has priority.

Keep this ordered list for your own system. Update it when architecture changes. A reviewer who can see the whole chain will notice when a new path skips a step.

### Practice exercise

Choose one feature in a local application you control and map it using the questions in this note. List the principals, the objects, the request values, and the decisions. Draw the request path. Mark each place where a check happens. The gaps in the drawing are candidate findings.

For each gap, write the smallest request that would prove it. Run it in the lab. Record the result with secrets redacted. Then decide which layer should own the fix and why. This is the same workflow used in a real assessment, scaled to a safe environment.

Repeat the exercise with a different feature. Repetition is what moves the material from something you recognise to something you can apply without prompting.

## References

- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — OpenAPI Initiative. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API3](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [Pact contract testing documentation](https://docs.pact.io/) — Pact Foundation. Accessed 2026-11-26.
- [Swagger/OpenAPI tooling](https://swagger.io/tools/) — SmartBear. Accessed 2026-11-26.
- [OWASP ZAP — OpenAPI support](https://www.zaproxy.org/docs/) — OWASP. Accessed 2026-11-26.
- [CWE-213: Exposure of Sensitive Information Due to Incompatible Policies](https://cwe.mitre.org/data/definitions/213.html) — MITRE. Accessed 2026-11-26.
- [GraphQL specification — Schema](https://spec.graphql.org/October2021/#sec-Schema) — GraphQL Foundation. Accessed 2026-11-26.
