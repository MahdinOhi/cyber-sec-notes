---
title: "Service-to-Service Authorization"
aliases:
  - Service Authorization
tags:
  - web-security
  - api-security
  - authorization
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Service-to-Service Authorization

> [!info]+ Key idea
>
> Service-to-service authorization decides which workload may call which operation on another workload. It complements authentication: a verified caller identity is useful only if a policy decides what that caller may do. A compromised service should be contained by policy, not trusted because it is inside the network.

## 1. Fundamentals

### What it decides

A service call carries a caller identity and a requested operation. Authorization compares them with a policy. A simple rule says that the orders service may call the payments service on port 8443. A richer rule adds the user context: the orders service may call payments only for a user who has a valid payment method. A mesh can enforce the first rule; the application must enforce the second.

This is a different decision from object level authorization. Workload policy answers which service may invoke a function. User policy answers which record the request may touch. Both apply to the same call.

### Why internal trust fails

Traditional networks treated everything inside the perimeter as trusted. That assumption fails when a single service is compromised. An attacker with a foothold can call internal services freely, reach a database, or trigger privileged operations. Authorization at each service limits the damage. This is the core idea of zero trust: never trust a caller solely because of network location.

### Simple examples

1. A mesh policy denies the frontend service direct access to the database service.
2. A reporting service may call orders with the `reports:read` scope but not with `orders:write`.
3. A webhook consumer verifies that the publisher identity is allowed for that topic.
4. A service presents a valid workload identity but a user assertion that lacks the required role.
5. A job uses its own identity to call a cleanup endpoint that no user may call.

> [!note]+ Related notes
>
> [[Microservice-Authentication]] covers how identities are established. [[Service-Meshes]] covers the infrastructure that enforces policy. This note focuses on the decision itself.

### Terminology

| Term | Meaning |
|---|---|
| Workload identity | A cryptographic identity for a service instance. |
| Policy decision point | The component that evaluates a rule. |
| Policy enforcement point | The component that allows or blocks the call. |
| Least privilege | Giving a caller only the permissions it needs. |
| Deny by default | Blocking a call unless a rule allows it. |

## 2. Technical Internals

### Where enforcement happens

A policy decision point evaluates rules; a policy enforcement point blocks or allows the call. In a service mesh, the destination sidecar is the enforcement point for workload rules. The application is the enforcement point for user and object rules. A gateway may enforce user scope for external calls. These layers answer different questions and should be documented together.

```mermaid
flowchart TD
  C["Calling service"] --> W["Workload policy at sidecar"]
  W --> D{"Caller allowed?"}
  D -- "No" --> F["Deny and log"]
  D -- "Yes" --> U["User scope policy at service"]
  U --> S{"Scope sufficient?"}
  S -- "No" --> F
  S -- "Yes" --> O["Object policy in handler"]
  O --> X{"Object permitted?"}
  X -- "No" --> F
  X -- "Yes" --> R["Operation performed"]
```

The diagram shows three decisions. A system with only the first is vulnerable to a caller that is allowed but has the wrong user context. A system with only the third trusts every internal caller.

### Policy representation

A rule can be expressed as a tuple: source identity, destination, operation, and optional conditions. Conditions may include user roles, tenant, time, or request attributes. A central policy service can evaluate complex conditions; a sidecar can evaluate simple ones. The important property is that policy is data, not scattered code.

```yaml
# Local illustration of a service authorization rule
rule:
  source: "workload://orders"
  destination: "workload://payments"
  operation: "charge"
  conditions:
    userScope: "payments:write"
    tenantMatch: true
  effect: ALLOW
```

This block allows the orders workload to request a charge only when the user scope permits it and the tenant matches. The identifiers are lab-only. Expected behaviour is that a call with a read-only scope is denied. Real systems use product-specific schemas.

### Deny by default in practice

Enabling deny by default at once breaks legitimate calls. A safe rollout has three phases. First, run in log-only mode and collect the set of observed caller, destination, and operation triples. Second, write rules for the observed legitimate calls and review them with service owners. Third, switch to enforcement and monitor denied calls. Any unexpected denial is either a missing rule or an attempted attack, and both are visible in the log.

### Policy for asynchronous messages

A message queue is also a service call. A consumer cannot see the original HTTP request, so the message must carry a signed context with the user identity and the publisher identity. The consumer authorises both. A shared queue where any workload may publish is dangerous; restrict publish rights by workload identity. See [[Service-Meshes]].

## 3. Security Analysis

### Root causes

1. Allow-by-default internal policy.
2. Authorization based on network address or shared secret.
3. A user identity header that any workload can set.
4. A policy that ignores tenant, so a valid service can cross tenant boundaries.
5. Rules that accumulate and are never reviewed.
6. Enforcement only at the caller, which a compromised caller can skip.

### Prerequisites

An attacker needs control of a workload or a credential. That may come from a vulnerable endpoint, a dependency, or a leaked key. Policy determines whether the compromise stays contained.

### Exploitation mechanism

The attacker calls internal services from the compromised workload. If policy allows it, the attacker reaches data or operations beyond the service's role. The attacker may add a user identity header to escalate privileges in downstream services. A tenant mismatch is exploited by reusing a valid user context from another tenant.

### Impact

Impact includes lateral movement, cross-tenant data access, unauthorised privileged operations, and fraud through internal payment or account endpoints. Strong authorization turns a broad compromise into a contained one.

### Detection and prevention

Enforce at the destination with deny by default. Authenticate both workload and user. Include tenant in policy conditions. Review rules on a schedule and remove unused ones. Log allowed and denied decisions with both identities. Alert on denied calls from workloads that rarely make them. See [[Distributed-Tracing]] for correlating decisions across hops.

## 4. Practical Implementation

### Local lab setup

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn payments_mock:app --host 127.0.0.1 --port 9002
```

This starts a loopback service with a local policy file. Expected output is a startup line, which is illustrative. Identities and rules are dummy.

### Testing an unauthorised caller

```bash
curl -s -i --cert lab-catalog.pem --key lab-catalog.key \
  "https://127.0.0.1:9002/api/charge"
```

The certificate identifies a workload that should not call the charge endpoint. A secure service denies the request. These are illustrative lab outcomes, not captured output. Generate certificates locally.

### Testing a scope failure

```bash
curl -s -i --cert lab-orders.pem --key lab-orders.key \
  -H "X-Lab-Assertion: $READ_ONLY_ASSERTION" \
  "https://127.0.0.1:9002/api/charge"
```

The workload is allowed but the user scope is read-only. A secure service denies the operation. Run this only against the local mock.

### A verification script

```python
import requests

r = requests.post("https://127.0.0.1:9002/api/charge",
                  cert=("lab-orders.pem", "lab-orders.key"),
                  headers={"X-Lab-Assertion": "<read-only>"},
                  verify="lab-ca.pem", timeout=5)
print(r.status_code)
```

This script checks that a read-only scope cannot perform a charge. Install `requests` first. A secure result is `403`. Printed values are expected classes, not captured output.

## 5. Advanced Topics

### Central policy engines

A central engine evaluates rules for many services. It offers consistency and an auditable rule set. The cost is a network call per decision, which teams reduce with local caches and short refresh intervals. A cached decision must expire quickly when a role is revoked. The engine itself is high value and needs strict authorization on its management interface.

### Relationship to API categories

Service authorization is a distributed form of [[API5-2023-Broken-Function-Level-Authorization]]: a workload calling a function it should not. Cross-tenant access through a valid service is a form of [[API1-2023-Broken-Object-Level-Authorization]]. Reporting both the architectural gap and the concrete API category helps a reader connect the layers.

### Trade-offs

Fine-grained rules are safer but harder to maintain. A practical compromise is a small set of workload roles with narrow operations, plus tenant and scope conditions where the data demands them. Document each rule with an owner and a reason. A rule nobody can explain is a candidate for removal.

> [!note]+ What was not tested
>
> The YAML and commands are lab illustrations written for this note. They were not executed. Policy schemas differ between products.

### Applied context

This section applies the ideas above to service to service authorization. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses workload call policy, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [NIST SP 800-207 — Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST. 2020. Accessed 2026-11-26.
- [Istio documentation — Authorization policy](https://istio.io/latest/docs/concepts/security/#authorization) — Istio. Accessed 2026-11-26.
- [SPIFFE documentation](https://spiffe.io/docs/latest/) — SPIFFE. Accessed 2026-11-26.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-26.
- [CWE-862: Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-26.
- [Google Cloud — Service-to-service authentication](https://cloud.google.com/docs/authentication) — Google Cloud. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023 — API5](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/) — OWASP. 2023. Accessed 2026-11-26.
- [Linkerd documentation — Authorization policy](https://linkerd.io/2/features/authorization-policy/) — Linkerd. Accessed 2026-11-26.
