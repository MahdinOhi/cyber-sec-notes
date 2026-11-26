---
title: "API Inventory and Shadow APIs"
aliases:
  - Shadow APIs
  - API Inventory
tags:
  - web-security
  - api-security
  - governance
type: architecture
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# API Inventory and Shadow APIs

> [!info]+ Key idea
>
> A shadow API is an endpoint that runs but is missing from the official inventory. Platforms and gateway logs reveal what actually exists. Comparing that reality with the declared inventory is how organisations find forgotten versions, debug endpoints, and unowned services.

## 1. Fundamentals

### Why endpoints go missing

APIs are created in many ways: a deployment pipeline, a developer running a local service on a reachable host, a feature flag that exposes a new route, a partner integration, an acquired system, or a serverless function with a generated address. Only some of these paths register the endpoint centrally. The difference accumulates as shadow APIs.

A shadow API is not necessarily insecure by design. The problem is that nobody applies the standard controls to it. It may lack token validation, logging, rate limits, or patches. A scanner that reads the inventory misses it. An attacker who finds it has an unguarded path.

### Categories of unknown endpoints

| Category | Meaning |
|---|---|
| Shadow | Deployed but never registered. |
| Zombie | Deprecated but still reachable. |
| Orphan | Owner left or project ended. |
| Temporary | Created for a test and never removed. |
| Partner | Operated by another organisation on the organisation's behalf. |

Each category needs a different fix. Shadow endpoints need registration, zombies need removal, orphans need reassignment, temporary endpoints need expiry, and partner endpoints need contractual inventory requirements.

### Simple examples

1. A developer exposes a debug route on a production host during an incident and never removes it.
2. A version 1 endpoint remains reachable after version 3 becomes the standard.
3. A serverless function with a public URL is created outside the standard pipeline.
4. A mobile application calls an endpoint that the developer portal does not list.
5. A staging host uses a production credential and is reachable from the internet.

> [!note]+ Related OWASP category
>
> OWASP API Security Top 10 2023 places this problem in API9 Improper Inventory Management. See [[API9-2023-Improper-Inventory-Management]] for the category and [[API-Discovery]] for testing methods.

### Terminology

| Term | Meaning |
|---|---|
| Declared inventory | The set of endpoints the organisation says it runs. |
| Observed inventory | The set of endpoints discovered from traffic and infrastructure. |
| Drift | A difference between the two. |
| Sunset date | The date a version stops serving traffic. |
| Attack surface management | Continuous discovery and remediation of exposed assets. |

## 2. Technical Internals

### Inventory architecture

An inventory system has four parts. Collectors gather data from deployment manifests, gateway routes, DNS, certificates, source code, and traffic. A normaliser converts each source into a common record with host, path, method, environment, owner, and version. A comparator finds endpoints observed but not declared, and entries declared but not observed. A workflow assigns each difference to an owner with a due date.

```mermaid
flowchart TD
  D["Deployment manifests"] --> C["Collector"]
  G["Gateway routes"] --> C
  S["Source code scan"] --> C
  N["Observed traffic"] --> C
  C --> X["Normalised inventory records"]
  X --> Y["Compare declared with observed"]
  Y --> F["Create findings for drift"]
```

The diagram treats inventory as a pipeline. A static document cannot detect drift because it never sees observed reality.

### Discovery signals

Certificate transparency records reveal hostnames for which certificates were issued. DNS data reveals subdomains. Gateway logs reveal paths and methods actually used. Source scanning reveals route declarations. Client applications reveal addresses they call. Network traffic reveals endpoints that no documentation mentions. Each source has blind spots, so combining them matters.

### Data model

A useful record includes the host, base path, version, environment, owner, data classification, authentication method, first seen, last seen, and sunset date. The last-seen field detects zombie endpoints: an entry with no traffic for months is a retirement candidate. The owner field makes a finding actionable. Data classification determines how urgently a drift finding must be resolved.

### Automation workflow

When a new endpoint is observed, the system checks whether it has an owner tag from the deployment pipeline. If not, it creates a finding. The owner has a defined time to register or remove the endpoint. If the time expires, a gateway rule can quarantine the host. Quarantine is a strong control but needs a safe exception path for legitimate services.

## 3. Security Analysis

### Root causes

1. Deployment paths that bypass registration.
2. No sunset enforcement for deprecated versions.
3. Non-production environments exposed publicly.
4. No owner recorded at creation.
5. Discovery run once rather than continuously.
6. Partner and acquired systems outside the standard pipeline.

### Prerequisites

An attacker needs a way to discover the endpoint. Naming patterns, certificates, and client applications are common sources. A shadow endpoint does not need to be hidden; it only needs to be absent from the defender's list.

### Exploitation mechanism

The attacker enumerates hosts and paths, then tests the found endpoints for weak controls. A debug route may expose configuration. An old version may lack an authorization fix. A staging host may accept weak credentials. Because the endpoint is unmonitored, the attack can continue for a long time.

### Impact

Impact includes data exposure, unauthorised administrative access, bypass of controls applied to the documented API, and long-lived undetected compromise. A forgotten endpoint with production data can be more dangerous than the main API.

### Detection and prevention

Run continuous discovery and compare with the declared inventory. Assign owners at creation. Enforce sunset dates at the gateway. Remove debug routes from production builds. Restrict non-production hosts to internal networks. Monitor traffic to undeclared paths. See [[Gateway-Rate-Limiting]] for quarantine rules and [[API8-2023-Security-Misconfiguration]] for configuration baselines.

## 4. Practical Implementation

### Local lab setup

Run two local mock services to represent a declared version 2 and a shadow version 1.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install fastapi uvicorn requests
uvicorn declared_api:app --host 127.0.0.1 --port 8000
uvicorn shadow_api:app --host 127.0.0.1 --port 8001
```

Run each command in a separate terminal. Expected output is two local startup lines, which are illustrative. All data is dummy.

### Probing for versions

```bash
for p in /api/v1/health /api/v2/health /api/v3/health; do
  curl -s -o /dev/null -w "$p %{http_code}\n" \
    "http://127.0.0.1:8000$p"
done
```

The loop probes three version paths. `-o /dev/null` discards bodies and `-w` prints the status. In the lab, version 1 also exists on port 8001 but the declared inventory lists only version 2. These are illustrative outcomes, not captured output.

### A discovery comparison script

```python
import requests

DECLARED = {"http://127.0.0.1:8000/api/v2/health"}
PROBED = {
    "http://127.0.0.1:8000/api/v1/health",
    "http://127.0.0.1:8000/api/v2/health",
    "http://127.0.0.1:8001/api/v1/health",
}

for url in PROBED:
    r = requests.get(url, timeout=5)
    if r.status_code == 200 and url not in DECLARED:
        print("shadow:", url)
```

This script flags responding endpoints that are not in the declared set. Install `requests` first. A `200` on an undeclared host is a finding. Printed lines are expected classes, not captured output. Keep the target local.

### Exporting gateway routes

A real inventory pulls routes from the gateway configuration. Export the route table on a schedule and diff it with the declared list. A new route that appears without a registration entry is a drift finding. A route that disappeared may indicate a failed deployment.

## 5. Advanced Topics

### Serverless and ephemeral endpoints

A function may exist briefly with a generated address. Registration must happen at creation time in the pipeline. A platform tag that marks every registered function allows the gateway to reject untagged invocations. Traffic logs then confirm that no untagged function served external requests.

### Acquisition and third parties

An acquired service may not use the organisation's pipeline. Require an endpoint list as part of integration, then verify it with external discovery. Place the service behind a gateway that applies the baseline until it is modernised. Treat the provided list as a claim, not as proof.

### Measurement

Track coverage, freshness, staleness, and sunset compliance as described in [[API9-2023-Improper-Inventory-Management]]. Trends show whether the process works. A single clean scan is not enough because new endpoints appear with every deployment.

> [!note]+ What was not tested
>
> The commands and script are lab illustrations written for this note. They were not executed. Paths and statuses depend on the mock configuration.

### Applied context

This section applies the ideas above to API inventory and shadow APIs. In practice the difference between a secure and an insecure implementation is usually one decision made in the right place. The lab comparison uses declared versus observed endpoints, because the contrast makes the decision visible. Work through the case slowly and name each value that crosses a trust boundary. The goal is not to memorise a payload but to recognise the shape of the defect when you meet it in real code.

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

- [OWASP API Security Top 10 2023 — API9](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/) — OWASP. 2023. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP. 2023. Accessed 2026-11-26.
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html) — OpenAPI Initiative. Accessed 2026-11-26.
- [Certificate Transparency documentation](https://certificate.transparency.dev/) — Certificate Transparency project. Accessed 2026-11-26.
- [Google Cloud — API inventory and discovery](https://cloud.google.com/apigee/docs/api-platform/security/secure-apis) — Google Cloud. Accessed 2026-11-26.
- [CWE-1059: Insufficient Technical Documentation](https://cwe.mitre.org/data/definitions/1059.html) — MITRE. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide — Information Gathering](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/) — OWASP. Accessed 2026-11-26.
- [NIST SP 800-207 — Zero Trust Architecture](https://doi.org/10.6028/NIST.SP.800-207) — NIST. 2020. Accessed 2026-11-26.
