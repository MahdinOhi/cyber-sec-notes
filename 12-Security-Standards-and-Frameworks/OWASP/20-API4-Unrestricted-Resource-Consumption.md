---
title: API4 Unrestricted Resource Consumption
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - api-security
  - rate-limiting
  - dos
  - quotas
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/
  - https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html
  - https://owasp.org/API-Security/editions/2019/en/0xa4-lack-of-resources-and-rate-limiting/
---

# API4:2023 Unrestricted Resource Consumption

> [!info]+ Key idea
>
> Unrestricted resource consumption happens when an API lets a request use unlimited resources or trigger unlimited paid services. The impact is not only denial of service; it can also be a large operational bill.

## Position and Description

API4 is the fourth risk in the OWASP API Security Top 10 2023. OWASP states that satisfying API requests requires resources such as network bandwidth, central processing unit (CPU), memory, and storage. Other resources, such as email, short message service, phone calls, and biometric validation, are available through integrations and may be paid per request. Successful attacks can lead to denial of service or increased operational cost.

The 2019 edition called this risk Lack of Resources and Rate Limiting. The 2023 name widens the scope from availability to cost.

## Definition and Terminology

A resource is any limited capacity that a request consumes. Examples include processing time, memory, database connections, storage, bandwidth, and external service calls.

Rate limiting caps the number of requests a caller may make in a period. Throttling slows requests that exceed a threshold. A quota caps total usage over a longer period, such as a monthly allowance. A timeout ends a request that runs too long. A payload size limit caps request body size.

Idempotency is a property where repeating a request has the same effect as making it once. Idempotency keys help prevent duplicate processing when a client retries.

## Root Cause

The root cause is treating every request as if it were cheap and well-behaved.

Developers often design for the happy path. They do not ask what happens when a caller sends a huge body, a deeply nested JSON document, a query that scans a whole table, or ten thousand requests per second. An API client can do all of these without a browser to slow it down.

A second cause is ignoring the cost of side effects. An endpoint that sends an email or a text message may be cheap for the caller to invoke and expensive for the operator. Without limits, an attacker can drain a prepaid balance.

A third cause is unbounded graph queries. GraphQL clients can request deeply nested relationships. A single query can expand into thousands of database reads.

## Attack Surface

- Request body size and nesting depth.
- Uploaded file size and number of files.
- Pagination parameters with unlimited page size.
- Search and filter parameters that allow full table scans.
- GraphQL query depth and complexity.
- Authentication endpoints that are expensive to evaluate.
- Endpoints that send email, messages, or calls.
- Endpoints that invoke paid third-party services.
- Concurrent request limits and connection pools.
- Regex evaluation on user-controlled patterns.
- Batch and bulk endpoints.

## Technical Mechanism

The diagram below shows a request passing through resource controls.

```mermaid
flowchart TD
  C["API client"] --> GW["API gateway"]
  GW --> L1["Body size and depth limit"]
  L1 --> L2["Rate limit per identity"]
  L2 --> L3["Quota for paid operations"]
  L3 --> H["Handler with timeout"]
  H --> DB["Database with indexes and limits"]
  H --> EXT["External service with budget check"]
  EXT --> LOG["Cost and usage logging"]
```

Each gate can reject or shape a request. A body limit stops large payloads. A rate limit stops bursts. A quota stops cumulative abuse. A handler timeout prevents long-running code. Database limits prevent expensive queries. A budget check prevents unbounded external spending. Logging makes usage visible.

## Vulnerable Local Example

The following Python script models an endpoint that sends a message without limits.

Purpose: demonstrate unlimited resource use locally. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
sent = []

def send_message(address, body):
    sent.append((address, body))
    return "queued"

def handle(request):
    for _ in range(request.get("count", 1)):
        send_message(request["address"], request["body"])
    return "done"

handle({"address": "synthetic@example.test", "body": "hello", "count": 10000})
print("Messages queued:", len(sent))
```

The handler accepts a caller-supplied count and sends that many messages. A single request can create enormous cost.

Expected output format: `Messages queued: 10000`. Security considerations: no real messages are sent; the list is synthetic. Limitations: no HTTP layer or external provider. Testing method: run with a large count and confirm the loop runs, demonstrating the flaw.

## Secure Local Example

```python
import time

sent = []
WINDOW = 60
LIMIT = 5
events = {}

def allow(identity):
    now = time.monotonic()
    recent = [t for t in events.get(identity, []) if now - t < WINDOW]
    if len(recent) >= LIMIT:
        return False
    events[identity] = recent + [now]
    return True

def handle(request, identity):
    if not allow(identity):
        raise PermissionError("rate limit exceeded")
    count = request.get("count", 1)
    if not isinstance(count, int) or count < 1 or count > 3:
        raise ValueError("invalid count")
    if len(request.get("body", "")) > 500:
        raise ValueError("body too large")
    for _ in range(count):
        sent.append((request["address"], request["body"]))
    return "done"
```

The secure handler applies a rate limit, validates the count as an integer in a small range, and caps body size. Production should enforce these controls at the gateway as well as in the handler, and should use a shared store for rate state.

Expected output format: `done` for an allowed request and exceptions for abuse. Testing method: call the handler six times quickly and confirm the sixth is rejected.

## Detection and Testing

Review every endpoint for the resources it consumes. Ask what the maximum legitimate request looks like. Ask what a paid side effect costs and who can trigger it.

Test locally with the following cases.

1. Send a body larger than the limit and confirm rejection.
2. Send deeply nested JSON and confirm the parser rejects it.
3. Request a page size of one million and confirm capping.
4. Send a GraphQL query with excessive depth and confirm rejection.
5. Exceed the rate limit and confirm throttling with a clear response.
6. Trigger a paid operation repeatedly and confirm the quota stops it.
7. Confirm that expensive handlers have timeouts.
8. Check that usage and cost are logged.

Include headers that communicate limits to clients, such as rate limit remaining and retry information.

## Mitigation and Controls

- Define and enforce maximum request size, field length, and nesting depth.
- Apply rate limits per identity and per endpoint.
- Apply quotas to paid operations and check the remaining budget before acting.
- Use timeouts on handlers, database queries, and external calls.
- Use indexes and query limits to prevent full scans.
- Limit GraphQL depth and complexity.
- Require idempotency keys for operations that must not repeat.
- Log usage and cost, and alert on anomalies.
- Use staged rollouts and capacity testing.

## Why This Risk Changed in 2023

The 2019 edition named this risk Lack of Resources and Rate Limiting. The 2023 name, Unrestricted Resource Consumption, signals a broader concern. Availability is still part of it, but cost is now explicit. Many APIs trigger services that are billed per use. A single automated caller can create a bill far larger than the value of the account that created it.

This shift reflects how APIs are built today. A checkout may call a payment provider, a tax service, a shipping calculator, an email service, and a fraud score. Each call has a price and a latency. An attacker does not need to break any of them. Repeating a legitimate flow is enough.

## Technical Resource Classes

Four classes of resources deserve separate limits.

Processing resources include CPU time, memory, and threads. A request that triggers a complex calculation or a large sort consumes them. An attacker can send many such requests concurrently. Timeouts and concurrency caps are the controls.

Storage resources include disk space, database rows, and object storage. Unbounded uploads and unbounded record creation exhaust them. Size limits, quotas, and retention policies are the controls.

Network resources include bandwidth and connections. A large response or many open connections consume them. Response size caps and connection limits are the controls.

External paid resources include messages, calls, identity checks, and third-party data lookups. A budget check before the call is the control. A quota per account prevents a single identity from exhausting the budget.

## Rate Limiting Design

A rate limit needs an identity, a window, and a decision. The identity may be an authenticated subject, an API key, an address, or a device identifier. Using only an address is weak because addresses are shared and can be rotated. Using only an account is weak because accounts can be created in bulk. A layered identity is better.

The window may be fixed or sliding. A fixed window resets at a known time and can be gamed by sending bursts at the boundary. A sliding window is smoother and harder to game. A token bucket allows a burst up to a capacity and refills at a steady rate. Most gateways implement one of these.

The decision should be visible to clients. Headers that state the limit, the remaining allowance, and the retry time let well-behaved clients slow down. A generic rejection with no guidance causes retries that make the problem worse.

Rate state must be shared across instances. A per-process counter is useless when traffic is spread across ten servers. A central store such as a cache with atomic counters is the usual answer.

## Quotas and Budgets

A rate limit controls short-term intensity. A quota controls cumulative use. A monthly allowance for paid operations is a quota. A budget check is a quota applied to money.

Budgets need alerts. An account that suddenly consumes ten times its normal allowance deserves review. A dashboard that shows cost by endpoint helps teams find expensive flows. Business monitoring is as important as technical monitoring here.

Idempotency keys reduce accidental duplication. If a client retries a request after a timeout, the server can recognize the key and return the original result instead of performing the operation again. This protects both resources and data.

## GraphQL and Query Complexity

GraphQL clients choose the shape of a response. A deeply nested query can expand into thousands of database reads. Depth limiting caps how many levels a query may request. Complexity analysis assigns a cost to each field and rejects queries above a threshold. Both are needed because a wide but shallow query can also be expensive.

Pagination should be mandatory for list fields. A client that can request all records will eventually do so. A default page size and a hard maximum keep reads bounded. Cursors are preferable to offsets for large datasets because offsets become slower as they grow.

## CWEs and Verification Mapping

The relevant weaknesses include CWE-400 Uncontrolled Resource Consumption, CWE-404 Improper Resource Shutdown or Release, CWE-770 Allocation of Resources Without Limits or Throttling, and CWE-799 Improper Control of Interaction Frequency.

OWASP ASVS covers these concerns in V12 Secure Communication and V14 Data Protection, while the OWASP Denial of Service Cheat Sheet gives implementation guidance. [[27-ASVS|ASVS]] and [[29-Cheat-Sheet-Series|Cheat Sheet Series]] collect these references.

## Testing Checklist

1. Determine the maximum legitimate request size for every endpoint.
2. Send a payload above that limit and confirm rejection before parsing.
3. Send a deeply nested structure and confirm the parser stops it.
4. Request an unbounded list and confirm pagination is enforced.
5. Exceed the rate limit and confirm a clear response with retry guidance.
6. Spread requests across identities and confirm layered controls.
7. Trigger a paid operation beyond quota and confirm it stops.
8. Confirm timeouts on handlers and external calls.
9. Confirm idempotency keys prevent duplicate processing.
10. Confirm usage and cost are logged and alerted.

## Operational Considerations

Limits are not static. A new client may need a higher allowance. A seasonal campaign may increase traffic. Changes to limits should be reviewed and recorded. A limit that is silently raised becomes a control that no one knows about.

Error handling on limit breaches matters. A request rejected by a limit should not be logged as a server error. It should be a distinct event with the identity and the limit name. That makes analysis possible.

Finally, capacity testing should include abusive patterns, not just expected load. A performance test that sends only well-formed requests tells little about resilience. Include oversized bodies, deep nesting, and high-frequency authentication attempts in a local test plan.

## A Worked Local Scenario

Imagine a local API that sends a synthetic notification for each request and calls a simulated paid service. A local endpoint accepts a count parameter and queues that many notifications. A tester sends a count of ten thousand and the queue fills. The application still returns success. In a real deployment each notification would cost money. A second tester sends a deeply nested JSON body. The parser spends several seconds before rejecting it. Both failures are legitimate requests used at illegitimate scale.

This scenario shows why the control must sit at the point where data crosses into the application. A control placed earlier in the chain does not help once the data has crossed. A control placed later cannot undo the action. The right position is the trust boundary, and the right form is a decision the server makes on every request.

A useful habit is to write the scenario down before writing code. Two paragraphs are enough. They force the team to name the asset, the actor, and the harm. They also give testers a concrete starting point. A threat model that stays abstract tends to produce generic controls; a threat model tied to a specific local flow produces checks that can be tested.

## Control Catalogue

The following controls form a practical catalogue. A team need not adopt every item at once, but each item should be considered and either implemented or explicitly deferred with an owner.

1. Body and depth limits Reject oversized or deeply nested payloads before parsing.
2. Rate limits Cap request intensity per identity with a sliding window or token bucket.
3. Quotas and budgets Cap cumulative use of paid operations and check the remaining budget before acting.
4. Timeouts Bound handler, database, and external call duration.
5. Pagination caps Require a maximum page size and prefer cursor-based paging.
6. Idempotency keys Let clients retry safely without repeating side effects.

Controls work best in layers. A gateway control stops volume. A handler control stops misuse. A data-layer control prevents a mistake in the handler from becoming a breach. A log and alert control makes the failure visible. No single layer is sufficient, because each layer can be misconfigured. This is the defense-in-depth principle applied to resource consumption.

## Verification Checklist

Run the following checks in the local lab. Record the result and the command or request used. Evidence matters more than a verbal claim that a control exists.

1. Send a body above the limit
2. Send a deeply nested structure
3. Request an unbounded list
4. Exceed the rate limit and check the response headers
5. Spread requests across identities
6. Trigger a paid operation beyond quota
7. Confirm timeouts
8. Confirm usage is logged

Each check should have a pass criterion defined before it runs. A vague criterion such as "looks safe" produces inconsistent results. A precise criterion such as "response contains no field named role" can be automated. Where a check cannot be automated, state who performs it and how often.

Repeat the checks after any change to the affected code or configuration. Regression is common. A control that worked at release can be removed by a refactor that seems unrelated.

## Common Failure Modes

The following failure modes appear repeatedly in reviews.

- Relying only on a gateway limit
- Allowing client-controlled page size
- Ignoring the cost of external calls
- Using per-process rate state
- Returning no guidance on rejection

Each failure mode has a process cause as well as a technical one. A field is exposed because no one defined an output contract. A limit is missing because no one wrote a misuse case. A check is skipped because a route was copied. The corresponding fixes are documentation, design review, and reusable components. Teams that fix only the code tend to see the same finding again in a different endpoint.

## Operating the Control

A control needs an owner and a review cycle. Assign the owner by component rather than by person where possible, so the responsibility survives staff changes. Review the control when the component changes and on a fixed schedule otherwise.

Monitor the control's behavior. Count how often it denies a request, how often it is bypassed, and how often it produces a false positive. A control that never denies anything may not be working. A control that denies everything may be broken in a different way. Both extremes deserve investigation.

Document exceptions. An exception is a deliberate decision to allow a request that the control would normally reject. It should name the reason, the scope, the owner, and an expiry date. An exception without an expiry is a permanent hole.

## Audit Questions

An auditor or reviewer can ask the following questions. They are answerable with evidence produced by a normal workflow.

1. Where is the policy for resource consumption defined, and who approves changes to it?
2. How is the policy applied to every relevant request path?
3. What evidence shows that the control worked on the most recent release?
4. How are exceptions recorded and reviewed?
5. What happens when the control fails or is unavailable?
6. How are denials logged and turned into alerts?
7. When was the last test with an adversarial case, and what did it find?

Related notes: [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]], [[06-A02-2025-Security-Misconfiguration|A02]], [[22-API6-Sensitive-Business-Flows|API6]].

## Background and Evolution

Understanding resource consumption is easier when we see how the risk entered the current guidance. Earlier versions of the Top 10 lists described symptoms. A scanner reported an exposed field, an oversized request, or an unexpected admin path. The teams that fixed only the symptom saw the finding return in a different place. The current categories describe root causes so that a fix applies across the whole application.

The change matters for reporting. A finding is no longer just a line item in a scan result. It is evidence that a decision was missing at a trust boundary. That shifts the remedy from a patch to a requirement, a design rule, or a reusable component. It also shifts ownership from the person who wrote the failing line to the team that owns the boundary.

The OWASP resources work together here. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places the decision in requirements and design. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds the boundary. [[27-ASVS|ASVS]] states the verification requirement. [[28-WSTG|WSTG]] gives the test procedure. [[29-Cheat-Sheet-Series|Cheat sheets]] show an implementation pattern. A note about resource consumption is therefore one view of a larger program, not a standalone checklist.

## Detailed Walkthrough

Work through the scenario slowly. a local API that sends a synthetic notification for each request and calls a simulated paid service A local endpoint accepts a count parameter and queues that many notifications. A tester sends a count of ten thousand and the queue fills. The application still returns success. In a real deployment each notification would cost money. A second tester sends a deeply nested JSON body. The parser spends several seconds before rejecting it. Both failures are legitimate requests used at illegitimate scale.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes assumptions. The second identifies untrusted input. The third finds the control point. The fourth connects the technical flaw to evidence an auditor can examine.

Now trace the secure path. The server receives a request and establishes identity from a trusted mechanism. It loads the relevant policy from a central source. It applies the policy to the action, the object, and the fields. It performs the operation with bounded resources. It writes an event that records the decision. Each of these steps is testable. A design that omits one of them has a gap that no amount of code quality closes.

Notice that the identity check alone is not enough. A valid identity answers who is calling. It does not answer what the caller may do, which fields the caller may see, how much the caller may consume, or whether the flow may be automated. Those are separate decisions. Treating them as one decision is the most common design error in this area.

## Test Matrix by Actor

A test matrix makes coverage visible. Build rows for each actor and columns for each decision. Actors include an anonymous caller, a normal user, a user from another tenant, a privileged user, and a machine client. Decisions include identity, function, object, property, resource, and behavior.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged function checks. The other tenant row should fail object and property checks even when identity and function pass. The privileged row should pass function checks but still respect object and property rules where policy requires it. The machine client row should be limited by scope and quota.

Fill the matrix with expected results before running tests. An expected result written after the test tends to match whatever the application did. Record the actual request and response for each cell. Keep the matrix in version control beside the code so a reviewer can see which combinations were considered.

## Metrics and Monitoring

A control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful, but it must be interpreted carefully. A high ratio may mean a strong control or a broken client.

For resource consumption, useful metrics include the number of policy decisions per request, the number of denied requests by reason, the time taken to evaluate the policy, and the number of exceptions in force. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Alerts should be tied to use cases, not to raw counts. A use case names the actor, the pattern, and the response. For example, repeated denied privileged calls from one identity triggers an alert to the security team. A single denial does not. Tuning is normal; an alert that fires constantly will be ignored.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. This sounds heavy, but the work is small when it is part of the story. It becomes expensive only when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a new path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether the change alters logging or alerting. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures how well the organization performs this loop.

## Discussion Questions

1. Which asset does resource consumption protect, and who is accountable for it?
2. Which assumption in the scenario would be hardest to verify in a real system?
3. What evidence would convince a reviewer that the control works today?
4. If the control were unavailable, would the system fail open or fail closed?
5. Which layer of defense would you add first with a small team, and why?

Related notes: [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]], [[06-A02-2025-Security-Misconfiguration|A02]], [[22-API6-Sensitive-Business-Flows|API6]].

## Key Terms

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. resource consumption matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on resource consumption.

The first is that a finding proves negligence. It usually proves that a decision was not visible to the team. A clearer process would have surfaced the decision earlier.

The second is that a standard tool will find the issue. Tools find patterns they have been taught. Root causes that depend on business context often need a human test. A scanner result is a lead, not a verdict.

The third is that documentation is the same as enforcement. A written rule that no code checks is a statement of intent. It is useful, but it is not a control.

The fourth is that fixing one endpoint fixes the category. A category is a class of root causes. A fix belongs in a shared component or policy so that other endpoints inherit it.

The fifth is that severity is fixed. The same weakness in a personal lab and a payment system has different consequences. Risk depends on the asset and the exposure.

## Practice Exercises

Use a local environment for all exercises. Do not scan a system you do not own.

1. Write a one-page threat model for the local scenario described earlier. Name the asset, the actor, the boundary, and the control.
2. Implement one preventive, one detective, and one corrective control for the same scenario.
3. Write three tests: one that passes, one that fails because the control is missing, and one that fails because the control is misconfigured.
4. Introduce a deliberate regression and confirm that a test catches it.
5. Write an exception record for a case where the control must be bypassed. Include an expiry date.
6. Explain the control to a colleague who has not read this note. If they cannot describe the boundary, the explanation needs work.

## Closing Perspective

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for resource consumption: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]], [[06-A02-2025-Security-Misconfiguration|A02]], [[22-API6-Sensitive-Business-Flows|API6]].

## Common Mistakes

- Relying only on a gateway rate limit while the handler remains unbounded.
- Allowing client-controlled page size without a cap.
- Forgetting that a cheap request can trigger an expensive third-party call.
- Ignoring GraphQL complexity.
- Using per-process rate state in a multi-instance deployment.
- Returning no guidance when a limit is hit.

## Relationship to Other Notes

API4 relates to [[14-A10-2025-Mishandling-of-Exceptional-Conditions|A10]] through resource exhaustion on error paths and to [[06-A02-2025-Security-Misconfiguration|A02]] through timeout and gateway settings. It has no direct counterpart in the web Top 10 except the resource exhaustion example in A10:2025.

## Summary

API4 covers both availability and cost. The controls are size limits, rate limits, quotas, timeouts, query caps, idempotency, and usage logging. Every endpoint should have a defined maximum legitimate request.

## References

- [OWASP API Security Top 10 2023: API4 Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP Denial of Service Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP API Security Top 10 2019: Lack of Resources and Rate Limiting](https://owasp.org/API-Security/editions/2019/en/0xa4-lack-of-resources-and-rate-limiting/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [CWE-770 Allocation of Resources Without Limits or Throttling](https://cwe.mitre.org/data/definitions/770.html) — MITRE. Accessed 2026-11-27.
