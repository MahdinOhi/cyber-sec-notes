---
title: API8 Security Misconfiguration
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - api-security
  - configuration
  - hardening
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/
  - https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/
  - https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html
---

# API8:2023 Security Misconfiguration

> [!info]+ Key idea
>
> API security misconfiguration covers wrong settings in APIs and the systems that support them. APIs are highly configurable, and a missed setting can expose data or enable attacks.

## Position and Description

API8 is the eighth risk in the OWASP API Security Top 10 2023. OWASP states that APIs and supporting systems typically contain complex configurations meant to make APIs customizable. Software and DevOps engineers can miss these configurations or fail to follow security best practices, opening the door to attacks.

In 2019, API8 was Injection. The 2023 edition replaced it with Security Misconfiguration. Injection is still possible in APIs; teams should apply [[09-A05-2025-Injection|A05 Injection]] from the web list.

The web counterpart is [[06-A02-2025-Security-Misconfiguration|A02 Security Misconfiguration]], which rose to second place in 2025.

## Definition

API misconfiguration is an incorrect or weak setting in an API, a gateway, a framework, or a supporting service. It includes missing hardening, enabled debug features, permissive cross-origin resource sharing (CORS), verbose errors, and exposed documentation or administration interfaces.

APIs have specific configuration surfaces. A gateway may route internal endpoints to the internet. A framework may expose an interactive documentation page in production. A CORS policy may allow any origin to read responses. A server may advertise its version.

## Root Cause

The root cause is the absence of a repeatable hardened baseline for API infrastructure.

APIs are often assembled from many components: a gateway, a router, an identity service, a cache, a database, and a documentation generator. Each has settings. A team that configures them manually will produce variation.

A second cause is defaults. Framework defaults favor convenience. Interactive documentation, stack traces, and permissive CORS help developers. They are dangerous in production.

A third cause is exposure of internal endpoints. A health check, metrics endpoint, or debug console may be useful internally and reachable publicly because a route pattern is too broad.

## Attack Surface

- API gateways and reverse proxies.
- CORS policies and preflight handling.
- Interactive API documentation and schema endpoints.
- Debug modes and verbose error pages.
- Server version banners.
- Rate limit and timeout settings.
- Cloud storage and database permissions.
- Container privileges and network policies.
- Default accounts and unchanged credentials.
- HTTP security headers and cookie attributes.

## Technical Mechanism

The diagram below shows a deployment with two configuration paths.

```mermaid
flowchart TD
  CODE["API code"] --> DEV["Development deployment"]
  CODE --> PROD["Production deployment"]
  DEV --> DOC["Interactive docs enabled"]
  DEV --> CORS1["CORS allows any origin"]
  DOC --> EXP["Schema and endpoints exposed"]
  CORS1 --> XSS["Cross-origin data theft"]
  PROD --> BASE["Hardened baseline"]
  BASE --> CORS2["CORS allow-list"]
  BASE --> ERR["Generic error responses"]
  BASE --> HDR["Security headers present"]
  VERIFY["Automated config check"] --> BASE
```

Development settings expose documentation and allow any origin. The production baseline restricts CORS, returns generic errors, and sends security headers. An automated check verifies the baseline.

## Vulnerable Local Configuration

Purpose: show insecure API settings. Prerequisites: a text editor. Dependencies: none. Code validation: `NOT_TESTED` because it is illustrative.

```yaml
api:
  debug: true
  interactive_docs: true
  expose_schema: true
cors:
  allow_origin: "*"
  allow_credentials: true
errors:
  include_stack_trace: true
headers:
  Content-Security-Policy: ""
  X-Content-Type-Options: ""
server:
  send_version: true
```

A wildcard CORS origin combined with credentials is especially dangerous. It lets a malicious site read authenticated responses. Stack traces reveal internals. Missing headers remove browser protections.

## Secure Local Configuration

```yaml
api:
  debug: false
  interactive_docs: false
  expose_schema: false
cors:
  allow_origin: "https://app.example.test"
  allow_credentials: true
errors:
  include_stack_trace: false
headers:
  Content-Security-Policy: "default-src 'self'"
  X-Content-Type-Options: "nosniff"
server:
  send_version: false
```

The origin is an explicit allow-list. Errors are generic. Headers are set. Documentation is not exposed in production. A real deployment should also enforce TLS and HSTS.

Expected output format: a configuration decision, not printed text. Testing method: compare each key with the vulnerable version and confirm the secure value.

## Detection and Testing

Review the running configuration, not just the source. A setting can be changed at deployment.

1. Check whether interactive documentation is reachable in production.
2. Send a request with an Origin header and inspect the CORS response.
3. Trigger an error and look for stack traces.
4. Inspect response headers and cookie attributes.
5. Check whether the server advertises a version.
6. Try internal paths such as health, metrics, and debug.
7. Confirm that default accounts do not work.
8. Confirm that configuration checks run automatically.

Keep all tests local.

## Mitigation and Controls

- Define a hardened baseline for every API component.
- Automate deployment from version-controlled configuration.
- Disable debug, interactive documentation, and schema exposure in production.
- Use an explicit CORS allow-list.
- Centralize error handling and return generic messages.
- Send security headers and set secure cookie attributes.
- Remove version banners.
- Restrict internal endpoints with network controls.
- Verify settings automatically and alert on drift.

## A Worked Local Scenario

Imagine a local API gateway with development settings accidentally applied to production. A local gateway allows any origin with credentials. Interactive documentation is reachable at the production address. An error returns a stack trace with a library version. A tester reads the documentation to enumerate every route, then uses the permissive cross-origin policy to reason about cross-site reads. Every finding is a setting, not a line of business logic.

This scenario shows why the control must sit at the point where data crosses into the application. A control placed earlier in the chain does not help once the data has crossed. A control placed later cannot undo the action. The right position is the trust boundary, and the right form is a decision the server makes on every request.

A useful habit is to write the scenario down before writing code. Two paragraphs are enough. They force the team to name the asset, the actor, and the harm. They also give testers a concrete starting point. A threat model that stays abstract tends to produce generic controls; a threat model tied to a specific local flow produces checks that can be tested.

## Control Catalogue

The following controls form a practical catalogue. A team need not adopt every item at once, but each item should be considered and either implemented or explicitly deferred with an owner.

1. Hardened baseline Define secure values for every component and store them in version control.
2. Automated deployment Apply the same baseline to all environments with different credentials only.
3. CORS allow-list Permit named origins and never combine a wildcard with credentials.
4. Generic errors Return a reference identifier to users and keep detail in the server log.
5. Header policy Send security headers and set secure cookie attributes.
6. Drift verification Check running settings against the baseline and alert on differences.

Controls work best in layers. A gateway control stops volume. A handler control stops misuse. A data-layer control prevents a mistake in the handler from becoming a breach. A log and alert control makes the failure visible. No single layer is sufficient, because each layer can be misconfigured. This is the defense-in-depth principle applied to API misconfiguration.

## Verification Checklist

Run the following checks in the local lab. Record the result and the command or request used. Evidence matters more than a verbal claim that a control exists.

1. Check documentation reachability
2. Send an Origin header and inspect CORS
3. Trigger an error
4. Inspect headers and cookies
5. Check internal paths
6. Try default accounts
7. Confirm automated checks

Each check should have a pass criterion defined before it runs. A vague criterion such as "looks safe" produces inconsistent results. A precise criterion such as "response contains no field named role" can be automated. Where a check cannot be automated, state who performs it and how often.

Repeat the checks after any change to the affected code or configuration. Regression is common. A control that worked at release can be removed by a refactor that seems unrelated.

## Common Failure Modes

The following failure modes appear repeatedly in reviews.

- Wildcard CORS with credentials
- Documentation left enabled
- Hardening the app but not the gateway
- Trusting source settings over running settings
- Exposing health endpoints

Each failure mode has a process cause as well as a technical one. A field is exposed because no one defined an output contract. A limit is missing because no one wrote a misuse case. A check is skipped because a route was copied. The corresponding fixes are documentation, design review, and reusable components. Teams that fix only the code tend to see the same finding again in a different endpoint.

## Operating the Control

A control needs an owner and a review cycle. Assign the owner by component rather than by person where possible, so the responsibility survives staff changes. Review the control when the component changes and on a fixed schedule otherwise.

Monitor the control's behavior. Count how often it denies a request, how often it is bypassed, and how often it produces a false positive. A control that never denies anything may not be working. A control that denies everything may be broken in a different way. Both extremes deserve investigation.

Document exceptions. An exception is a deliberate decision to allow a request that the control would normally reject. It should name the reason, the scope, the owner, and an expiry date. An exception without an expiry is a permanent hole.

## Audit Questions

An auditor or reviewer can ask the following questions. They are answerable with evidence produced by a normal workflow.

1. Where is the policy for API misconfiguration defined, and who approves changes to it?
2. How is the policy applied to every relevant request path?
3. What evidence shows that the control worked on the most recent release?
4. How are exceptions recorded and reviewed?
5. What happens when the control fails or is unavailable?
6. How are denials logged and turned into alerts?
7. When was the last test with an adversarial case, and what did it find?

Related notes: [[06-A02-2025-Security-Misconfiguration|A02]], [[11-A07-2025-Authentication-Failures|A07]], [[23-API7-Server-Side-Request-Forgery|API7]].

## Background and Evolution

Understanding API misconfiguration is easier when we see how the risk entered the current guidance. Earlier versions of the Top 10 lists described symptoms. A scanner reported an exposed field, an oversized request, or an unexpected admin path. The teams that fixed only the symptom saw the finding return in a different place. The current categories describe root causes so that a fix applies across the whole application.

The change matters for reporting. A finding is no longer just a line item in a scan result. It is evidence that a decision was missing at a trust boundary. That shifts the remedy from a patch to a requirement, a design rule, or a reusable component. It also shifts ownership from the person who wrote the failing line to the team that owns the boundary.

The OWASP resources work together here. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places the decision in requirements and design. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds the boundary. [[27-ASVS|ASVS]] states the verification requirement. [[28-WSTG|WSTG]] gives the test procedure. [[29-Cheat-Sheet-Series|Cheat sheets]] show an implementation pattern. A note about API misconfiguration is therefore one view of a larger program, not a standalone checklist.

## Detailed Walkthrough

Work through the scenario slowly. a local API gateway with development settings accidentally applied to production A local gateway allows any origin with credentials. Interactive documentation is reachable at the production address. An error returns a stack trace with a library version. A tester reads the documentation to enumerate every route, then uses the permissive cross-origin policy to reason about cross-site reads. Every finding is a setting, not a line of business logic.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes assumptions. The second identifies untrusted input. The third finds the control point. The fourth connects the technical flaw to evidence an auditor can examine.

Now trace the secure path. The server receives a request and establishes identity from a trusted mechanism. It loads the relevant policy from a central source. It applies the policy to the action, the object, and the fields. It performs the operation with bounded resources. It writes an event that records the decision. Each of these steps is testable. A design that omits one of them has a gap that no amount of code quality closes.

Notice that the identity check alone is not enough. A valid identity answers who is calling. It does not answer what the caller may do, which fields the caller may see, how much the caller may consume, or whether the flow may be automated. Those are separate decisions. Treating them as one decision is the most common design error in this area.

## Test Matrix by Actor

A test matrix makes coverage visible. Build rows for each actor and columns for each decision. Actors include an anonymous caller, a normal user, a user from another tenant, a privileged user, and a machine client. Decisions include identity, function, object, property, resource, and behavior.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged function checks. The other tenant row should fail object and property checks even when identity and function pass. The privileged row should pass function checks but still respect object and property rules where policy requires it. The machine client row should be limited by scope and quota.

Fill the matrix with expected results before running tests. An expected result written after the test tends to match whatever the application did. Record the actual request and response for each cell. Keep the matrix in version control beside the code so a reviewer can see which combinations were considered.

## Metrics and Monitoring

A control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful, but it must be interpreted carefully. A high ratio may mean a strong control or a broken client.

For API misconfiguration, useful metrics include the number of policy decisions per request, the number of denied requests by reason, the time taken to evaluate the policy, and the number of exceptions in force. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Alerts should be tied to use cases, not to raw counts. A use case names the actor, the pattern, and the response. For example, repeated denied privileged calls from one identity triggers an alert to the security team. A single denial does not. Tuning is normal; an alert that fires constantly will be ignored.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. This sounds heavy, but the work is small when it is part of the story. It becomes expensive only when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a new path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether the change alters logging or alerting. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures how well the organization performs this loop.

## Discussion Questions

1. Which asset does API misconfiguration protect, and who is accountable for it?
2. Which assumption in the scenario would be hardest to verify in a real system?
3. What evidence would convince a reviewer that the control works today?
4. If the control were unavailable, would the system fail open or fail closed?
5. Which layer of defense would you add first with a small team, and why?

Related notes: [[06-A02-2025-Security-Misconfiguration|A02]], [[11-A07-2025-Authentication-Failures|A07]], [[23-API7-Server-Side-Request-Forgery|API7]].

## Key Terms

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. API misconfiguration matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on API misconfiguration.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for API misconfiguration: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[06-A02-2025-Security-Misconfiguration|A02]], [[11-A07-2025-Authentication-Failures|A07]], [[23-API7-Server-Side-Request-Forgery|API7]].

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, API misconfiguration is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of API misconfiguration commonly produce the following observations.

A policy exists in a document but not in code. The team can describe the rule but cannot show where it is enforced. The remedy is to express the rule in a shared component.

A control covers one environment but not another. Development and staging are hardened while production drifts, or the reverse. The remedy is automated deployment from one baseline.

A test checks the happy path only. The negative case that matters most is never exercised. The remedy is a matrix with explicit expected results for each actor.

An exception has no owner or expiry. What began as a temporary workaround becomes permanent. The remedy is an exception register with review dates.

An alert exists but no playbook explains the response. The alert arrives and is ignored. The remedy is a use case with an action.

Each observation is process-level. Technical fixes alone will not prevent recurrence.

## Review Questions

1. What asset does this note help protect, and where does its data cross a trust boundary?
2. Which decision must the server make at that boundary?
3. What happens if the decision code fails or is unavailable?
4. What record proves that the decision was made correctly on the last release?
5. Which test would catch a regression introduced by a harmless-looking refactor?
6. How would an attacker automate an attack against this boundary?
7. What would you change first with a one-week budget and a two-person team?

## How to Practise

Use a local application and synthetic data. Start by drawing the relevant part of the architecture. Mark the boundary. Write the policy in one sentence. Implement the smallest control that enforces it. Write a test that fails without the control. Add a log event for the decision. Run the test after a deliberate regression.

Repeat the exercise with a second actor who has different permissions. Most controls that look correct with one actor fail with two. This is the cheapest way to find the gap before an attacker does.

Keep the artifacts in version control with the code. A note in a chat message disappears. A requirement, a test, and a log event survive.

Related notes: [[06-A02-2025-Security-Misconfiguration|A02]], [[11-A07-2025-Authentication-Failures|A07]].

## Common Mistakes

- Using a wildcard CORS origin with credentials.
- Leaving documentation enabled in production.
- Hardening the application but not the gateway.
- Assuming a setting in source code matches the running value.
- Exposing health and metrics endpoints publicly.

## Relationship to Other Notes

API8 maps to [[06-A02-2025-Security-Misconfiguration|A02]]. It overlaps with [[11-A07-2025-Authentication-Failures|A07]] through cookie attributes and with [[23-API7-Server-Side-Request-Forgery|API7]] through outbound proxy configuration.

## Summary

API misconfiguration is controlled by a version-controlled hardened baseline, automated deployment, explicit CORS, generic errors, security headers, and automated verification.

## References

- [OWASP API Security Top 10 2023: API8 Security Misconfiguration](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025: A02 Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP API Security Top 10 2023 home](https://owasp.org/API-Security/editions/2023/en/0x00-header/) — OWASP API Security Project. Accessed 2026-11-27.
