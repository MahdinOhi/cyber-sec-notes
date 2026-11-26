---
title: "GraphQL Input Validation and Errors"
aliases:
  - GraphQL Error Disclosure
tags:
  - web-security
  - api-security
  - graphql
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# GraphQL Input Validation and Errors

> [!info]+ Key idea
>
> GraphQL validates the shape of inputs against the schema, but it does not validate business rules. Resolvers must still bound strings, lists, URLs, and numbers. Error responses must inform legitimate clients without revealing stack traces, internal paths, or field names an attacker should not know.

## 1. Fundamentals

### Two kinds of validation

GraphQL performs syntactic and type validation. It checks that fields exist, arguments have the declared types, enums contain declared values, and required variables are present. This happens before execution and produces a predictable error format.

Business validation happens inside resolvers. It checks that a name is at most sixty-four characters, a list has at most one hundred identifiers, a URL points to an allowed host, a balance is non-negative, and the requested object belongs to the caller. No GraphQL runtime performs these checks automatically. A developer who assumes schema validation is sufficient leaves a gap.

### The error format

GraphQL responses may contain an `errors` array alongside `data`. Each error entry typically has a `message`, a `path` showing where the failure occurred, and an `extensions` object for stable codes. This format is helpful for debugging and dangerous when used carelessly. A raw exception message can reveal a SQL query, a file path, a library version, or an internal field name.

```json
{
  "data": {"user": null},
  "errors": [
    {
      "message": "internal_error",
      "path": ["user"],
      "extensions": {"code": "INTERNAL", "requestId": "lab-7c1"}
    }
  ]
}
```

This response tells the client that the `user` field failed and gives a request id for support. It reveals nothing about the implementation. The full exception belongs in the server log under the same request id.

### Simple examples

1. A `String` argument accepts a ten-megabyte value and exhausts memory.
2. A list of identifiers contains ten thousand entries and triggers a huge query.
3. A resolver raises an exception whose message includes the SQL statement.
4. An error suggests a close field name, helping an attacker map the schema.
5. A denied field returns an error explaining that the field is restricted, confirming it exists.

> [!warning]+ Error messages are an output channel
>
> Treat every error string as data sent to an untrusted party. If it contains internals, it is an information disclosure finding.

### Terminology

| Term | Meaning |
|---|---|
| Coercion | Converting a supplied value to the declared GraphQL type. |
| Custom scalar | A user-defined scalar that can enforce a validation rule. |
| Error path | The list of field names from the root to the failed field. |
| Extensions | A structured place for stable error codes and request ids. |
| Suggestion | A validation hint that names close valid fields. |

## 2. Technical Internals

### Custom scalars for reusable rules

A custom scalar places a validation rule in the schema so every resolver that uses it inherits the check. A bounded string scalar can reject values above a length. A URL scalar can require HTTPS and an allowed host list. An email scalar can check format without implementing a full parser.

```python
# Local illustration of a bounded string scalar
from strawberry.scalars import Scalar

class ShortString(Scalar):
    @staticmethod
    def serialize(value: str) -> str:
        return value

    @staticmethod
    def parse_value(value: str) -> str:
        if not isinstance(value, str) or len(value) > 64:
            raise ValueError("invalid short string")
        return value
```

This scalar depends on the Strawberry `Scalar` base. `parse_value` runs on input and rejects values longer than sixty-four characters. `serialize` handles output. Expected behaviour is that a long value produces a validation error before a resolver runs. The lab name is illustrative; production validators should be precise about Unicode length.

### Input object validation

Input objects can be nested, and nesting depth is itself a resource concern. A schema can limit nesting through a custom rule in validation middleware. Lists need an explicit maximum; GraphQL has no built-in length limit. A resolver should check the list length before using it, and a validation rule can reject oversized lists earlier.

```graphql
input SearchInput {
  term: ShortString!
  tags: [ShortString!]
  ids: [ID!]
}
```

This input type bounds individual strings but not list length. The resolver or a validation rule must add the list limit. Review every list argument in the schema with this question in mind.

### Error handling pipeline

A resolver raises an exception. Runtime middleware catches it, writes a detailed record to the internal log with a request id, and converts it into a safe response entry. The response entry contains a stable code and the request id. The path comes from the runtime and is safe to show because the field is already in the schema. Suggestions are disabled in production.

```mermaid
flowchart TD
  C["Resolver raises exception"] --> M["Middleware catches it"]
  M --> L["Write detailed internal log with request id"]
  L --> E["Map exception class to stable code"]
  E --> R["Return generic error with request id"]
```

The diagram separates the internal log from the client response. The two contain different levels of detail on purpose.

### Denied fields and null values

When field policy denies a field, the runtime may return `null` and add an error. A generic message is best. An error that says the field is forbidden reveals that the field exists and that a policy applies. In a schema that is already public through introspection or client code, this may be acceptable; in a schema where introspection is disabled, it is a disclosure. Suppress the error when the field name itself is sensitive.

## 3. Security Analysis

### Root causes

1. Relying on schema type validation for business rules.
2. No maximum length on strings or maximum size on lists.
3. Raw exceptions returned to clients.
4. Validation suggestions enabled in production.
5. Detailed errors for denied fields.
6. Errors logged without a correlation id, making investigation impossible.
7. Logging sensitive values in error messages.

### Prerequisites

An attacker only needs to send a document with unusual values or one that causes a resolver to fail. Malformed input is trivial to produce.

### Exploitation mechanism

The attacker sends oversized values to consume memory, lists of identifiers to probe many objects at once, and inputs designed to trigger exceptions. The returned error messages reveal implementation details that support later attacks. A repeated error pattern can also be used to enumerate valid fields and values through suggestions.

### Impact

Impacts include denial of service, information disclosure, faster enumeration, and leakage of secrets into log aggregation systems. An error that includes a database connection string is as serious as a configuration file exposure.

### Detection and prevention

Define a stable error taxonomy and verify that every exception maps to a safe response. Add tests that intentionally cause failures and assert that responses contain no stack traces or internal paths. Disable validation suggestions in production. Bound all strings and lists with custom scalars or validation rules. Log details internally with a request id and rotate any secret that reaches a log. See [[API-Error-Handling]] and [[GraphQL-Security-Testing]].

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install strawberry-graphql fastapi uvicorn requests
uvicorn mock_api:app --host 127.0.0.1 --port 8000
```

This starts a loopback GraphQL service with one bounded scalar and a generic error handler. Expected output is a local startup line, which is illustrative.

### Sending an oversized value

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"query ($t: ShortString!) { search(term: $t) { id } }","variables":{"t":"AAAAAAAA...(long)"}}'
```

A long value is rejected during variable coercion. A vulnerable API accepts it and processes it. These are illustrative lab outcomes, not captured output. Replace the placeholder with a locally generated string.

### Triggering an error

```bash
curl -s -i -X POST "http://127.0.0.1:8000/graphql" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ brokenField }"}'
```

The vulnerable mode returns a raw exception message. The hardened mode returns a generic code and a request id. Do not place real secrets in the mock exception.

### A verification script

```python
import requests

r = requests.post("http://127.0.0.1:8000/graphql",
                  json={"query": "{ brokenField }"}, timeout=5)
text = r.text.lower()
print("traceback" in text, "requestid" in text.replace("_", ""))
```

This script checks that a local error response contains no traceback and does contain a request id. Install `requests` first. A hardened response shows `False True`. Printed values are expected classes, not captured output.

## 5. Advanced Topics

### Structured error codes for clients

Clients need to distinguish a validation error from a business error from a system error. A stable code in `extensions` gives them that ability without exposing internals. Publish the code list in documentation. A code should describe the condition, not the implementation. `INSUFFICIENT_BALANCE` is good; `ORA-01722` is not.

### Error budgets and alerting

Track the rate of system errors per field. A sudden rise often means a bad deployment or an attack. Client errors are expected and should not alert. A request id in both the log and the response lets support find the exact event without asking the customer for sensitive data.

### Relationship to other categories

Excessive data exposure through errors is related to [[API10-2023-Unsafe-Consumption-of-APIs]] when a backend service returns a verbose message that the GraphQL layer forwards. Sanitise errors at every hop, not only at the public boundary. Resource exhaustion through oversized inputs connects to [[API4-2023-Unrestricted-Resource-Consumption]].

> [!note]+ What was not tested
>
> The scalar, commands, and script are lab illustrations written for this note. They were not executed. Error formats depend on the runtime.

### Applied context

This section applies the ideas above to GraphQL input validation and errors. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses business validation and safe errors, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

## References

- [GraphQL specification — Errors](https://spec.graphql.org/October2021/#sec-Errors) — GraphQL Foundation. Accessed 2026-11-26.
- [GraphQL documentation — Validation](https://graphql.org/learn/validation/) — GraphQL Foundation. Accessed 2026-11-26.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [Strawberry GraphQL — Custom scalars](https://strawberry.rocks/docs/types/scalars) — Strawberry maintainers. Accessed 2026-11-26.
- [MDN — Error handling best practices](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch) — Mozilla. Accessed 2026-11-26.
- [OWASP Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-209: Generation of Error Message Containing Sensitive Information](https://cwe.mitre.org/data/definitions/209.html) — MITRE. Accessed 2026-11-26.
- [PortSwigger — GraphQL security testing](https://portswigger.net/web-security/graphql) — PortSwigger. Accessed 2026-11-26.
