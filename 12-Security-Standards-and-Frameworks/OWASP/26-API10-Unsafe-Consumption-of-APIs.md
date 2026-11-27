---
title: API10 Unsafe Consumption of APIs
module: Security Standards and Frameworks
category: OWASP
difficulty: Advanced
tags:
  - owasp
  - api-security
  - third-party
  - trust
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0xaa-unsafe-consumption-of-apis/
  - https://owasp.org/API-Security/editions/2019/en/0xaa-insufficient-logging-monitoring/
  - https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html
---

# API10:2023 Unsafe Consumption of APIs

> [!info]+ Key idea
>
> Unsafe consumption of APIs happens when developers trust data from third-party services more than user input. Attackers target the integrated service instead of the target API.

## Position and Description

API10 is the tenth risk in the OWASP API Security Top 10 2023. OWASP states that developers tend to trust data received from third-party APIs more than user input and adopt weaker security standards. To compromise APIs, attackers go after integrated third-party services instead of the target API directly.

The 2019 edition used API10 for Insufficient Logging and Monitoring. The 2023 edition changed the meaning entirely. This is an important edition difference. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] from the web list covers logging for APIs.

## Definition

An application consumes an API when it calls another service and uses the response. The other service may be a payment provider, a social network, a data enrichment service, a software development kit (SDK), or an internal microservice.

Unsafe consumption means treating that response as trusted. The response may contain malicious content inserted by an attacker who compromised the provider. It may contain data that the provider accepted from a user and passed through. It may be stale or unexpected.

The principle is simple. Data from any external service is untrusted input, just like data from a browser.

## Root Cause

The root cause is a trust hierarchy that puts third-party data above user data.

Developers often validate user input carefully and then insert a provider response directly into a page, a query, or a shell command. They assume the provider is reputable and its output is clean. A compromise at the provider defeats that assumption.

A second cause is weak transport validation. A client may disable certificate validation to work with a test endpoint. That setting can reach production. An on-path attacker can then modify responses.

A third cause is unbounded trust in updates. A software development kit (SDK) that auto-updates can introduce malicious behavior. A callback endpoint that accepts any caller can be triggered by an attacker.

## Attack Surface

- Responses from third-party APIs rendered in pages or logs.
- Webhooks and callbacks received from external services.
- SDKs and libraries that make network calls.
- Data enrichment and analytics integrations.
- Authentication data from external identity providers.
- Redirect URLs returned by external services.
- Files downloaded from external storage.
- Certificate validation settings in HTTP clients.
- Rate and size limits on external responses.

## Technical Mechanism

The diagram below shows the indirect attack path.

```mermaid
flowchart TD
  A["Attacker cannot reach target API"] --> B["Compromises third-party service"]
  B --> C["Injects malicious response data"]
  C --> D["Target API consumes response"]
  D --> E1["Injected data reaches database query"]
  D --> E2["Injected data rendered in page"]
  D --> E3["Injected data used in redirect"]
  V["Validate and encode all external data"] --> D
  T["Strict TLS validation"] --> D
  L["Limit size and rate of responses"] --> D
```

The attacker uses the third party as a path into the target. Validation, transport checks, and limits break the path.

## Vulnerable Local Example

Purpose: show unsafe rendering of external data. Prerequisites: Python 3.8. Dependencies: none. Code validation: `NOT_TESTED` unless run locally.

```python
def render_profile(profile):
    return "<div>" + profile["display_name"] + "</div>"

def build_query(profile):
    return "SELECT * FROM users WHERE handle = '" + profile["handle"] + "'"

external = {"display_name": "<script>alert(1)</script>", "handle": "' OR '1'='1"}
print(render_profile(external))
print(build_query(external))
```

The external profile is inserted into HTML and into a query without handling. A compromised or careless provider can cause cross-site scripting or injection.

Expected output format: an HTML string with a script tag and a query string with an injected operator. Security considerations: synthetic data only. Testing method: run and confirm the injected text appears unchanged.

## Secure Local Example

```python
from html import escape

def render_profile(profile):
    return "<div>" + escape(profile["display_name"], quote=True) + "</div>"

def build_query(profile):
    template = "SELECT * FROM users WHERE handle = ?"
    return template, (profile["handle"],)

external = {"display_name": "<script>alert(1)</script>", "handle": "' OR '1'='1"}
print(render_profile(external))
print(build_query(external))
```

The response is encoded for HTML and passed as a query parameter. Expected output format: escaped HTML and a template with a parameter tuple. Testing method: confirm the script tag appears as text and the query contains a placeholder.

## Detection and Testing

Review every integration point. Ask how the response is validated, encoded, and limited. Check certificate validation settings. Check whether webhook signatures are verified.

Test locally with a simulated provider.

1. Return a script tag in a response field and confirm it is encoded.
2. Return a quote and operator and confirm parameterization.
3. Return an oversized response and confirm limits.
4. Return an unexpected type and confirm graceful rejection.
5. Present an invalid certificate and confirm rejection.
6. Send an unsigned webhook and confirm rejection.
7. Confirm redirects from a provider are validated.
8. Confirm external data is logged safely without injection.

## Mitigation and Controls

- Treat every external response as untrusted input.
- Validate schema, types, and ranges.
- Encode output for the destination context.
- Use parameterized queries for any data reaching a database.
- Verify webhook signatures and authenticate callbacks.
- Enforce strict TLS certificate validation.
- Limit response size, rate, and timeout.
- Validate redirect destinations.
- Prefer vetted SDKs from trusted sources and pin versions.
- Log external data safely, encoding control characters.

## A Worked Local Scenario

Imagine a local application that consumes a simulated provider profile and renders it in a page and a query. A local integration receives a profile from a simulated provider. The display name contains a script tag and the handle contains a quote and operator. The application inserts both directly into a page and a query. No user input was involved. The attacker compromised the provider instead of the target application, which is exactly the path this risk describes.

This scenario shows why the control must sit at the point where data crosses into the application. A control placed earlier in the chain does not help once the data has crossed. A control placed later cannot undo the action. The right position is the trust boundary, and the right form is a decision the server makes on every request.

A useful habit is to write the scenario down before writing code. Two paragraphs are enough. They force the team to name the asset, the actor, and the harm. They also give testers a concrete starting point. A threat model that stays abstract tends to produce generic controls; a threat model tied to a specific local flow produces checks that can be tested.

## Control Catalogue

The following controls form a practical catalogue. A team need not adopt every item at once, but each item should be considered and either implemented or explicitly deferred with an owner.

1. Untrusted-by-default Treat every external response as untrusted input.
2. Schema validation Check types, ranges, and required fields before use.
3. Contextual encoding Encode output for HTML, attributes, URLs, and scripts as appropriate.
4. Parameterized queries Never concatenate external values into queries.
5. Webhook signatures Verify authenticity of callbacks before processing them.
6. Transport validation Keep certificate validation enabled and pin trusted endpoints.

Controls work best in layers. A gateway control stops volume. A handler control stops misuse. A data-layer control prevents a mistake in the handler from becoming a breach. A log and alert control makes the failure visible. No single layer is sufficient, because each layer can be misconfigured. This is the defense-in-depth principle applied to third-party API consumption.

## Verification Checklist

Run the following checks in the local lab. Record the result and the command or request used. Evidence matters more than a verbal claim that a control exists.

1. Return a script tag in a field
2. Return a quote and operator
3. Return an oversized response
4. Return an unexpected type
5. Present an invalid certificate
6. Send an unsigned webhook
7. Validate provider redirects
8. Confirm safe logging

Each check should have a pass criterion defined before it runs. A vague criterion such as "looks safe" produces inconsistent results. A precise criterion such as "response contains no field named role" can be automated. Where a check cannot be automated, state who performs it and how often.

Repeat the checks after any change to the affected code or configuration. Regression is common. A control that worked at release can be removed by a refactor that seems unrelated.

## Common Failure Modes

The following failure modes appear repeatedly in reviews.

- Trusting a well-known provider
- Disabling certificate validation
- Accepting unsigned webhooks
- Inserting external data into queries
- Ignoring response limits

Each failure mode has a process cause as well as a technical one. A field is exposed because no one defined an output contract. A limit is missing because no one wrote a misuse case. A check is skipped because a route was copied. The corresponding fixes are documentation, design review, and reusable components. Teams that fix only the code tend to see the same finding again in a different endpoint.

## Operating the Control

A control needs an owner and a review cycle. Assign the owner by component rather than by person where possible, so the responsibility survives staff changes. Review the control when the component changes and on a fixed schedule otherwise.

Monitor the control's behavior. Count how often it denies a request, how often it is bypassed, and how often it produces a false positive. A control that never denies anything may not be working. A control that denies everything may be broken in a different way. Both extremes deserve investigation.

Document exceptions. An exception is a deliberate decision to allow a request that the control would normally reject. It should name the reason, the scope, the owner, and an expiry date. An exception without an expiry is a permanent hole.

## Audit Questions

An auditor or reviewer can ask the following questions. They are answerable with evidence produced by a normal workflow.

1. Where is the policy for third-party API consumption defined, and who approves changes to it?
2. How is the policy applied to every relevant request path?
3. What evidence shows that the control worked on the most recent release?
4. How are exceptions recorded and reviewed?
5. What happens when the control fails or is unavailable?
6. How are denials logged and turned into alerts?
7. When was the last test with an adversarial case, and what did it find?

Related notes: [[09-A05-2025-Injection|A05]], [[12-A08-2025-Software-or-Data-Integrity-Failures|A08]], [[23-API7-Server-Side-Request-Forgery|API7]].

## Background and Evolution

Understanding third-party API consumption is easier when we see how the risk entered the current guidance. Earlier versions of the Top 10 lists described symptoms. A scanner reported an exposed field, an oversized request, or an unexpected admin path. The teams that fixed only the symptom saw the finding return in a different place. The current categories describe root causes so that a fix applies across the whole application.

The change matters for reporting. A finding is no longer just a line item in a scan result. It is evidence that a decision was missing at a trust boundary. That shifts the remedy from a patch to a requirement, a design rule, or a reusable component. It also shifts ownership from the person who wrote the failing line to the team that owns the boundary.

The OWASP resources work together here. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places the decision in requirements and design. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds the boundary. [[27-ASVS|ASVS]] states the verification requirement. [[28-WSTG|WSTG]] gives the test procedure. [[29-Cheat-Sheet-Series|Cheat sheets]] show an implementation pattern. A note about third-party API consumption is therefore one view of a larger program, not a standalone checklist.

## Detailed Walkthrough

Work through the scenario slowly. a local application that consumes a simulated provider profile and renders it in a page and a query A local integration receives a profile from a simulated provider. The display name contains a script tag and the handle contains a quote and operator. The application inserts both directly into a page and a query. No user input was involved. The attacker compromised the provider instead of the target application, which is exactly the path this risk describes.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes assumptions. The second identifies untrusted input. The third finds the control point. The fourth connects the technical flaw to evidence an auditor can examine.

Now trace the secure path. The server receives a request and establishes identity from a trusted mechanism. It loads the relevant policy from a central source. It applies the policy to the action, the object, and the fields. It performs the operation with bounded resources. It writes an event that records the decision. Each of these steps is testable. A design that omits one of them has a gap that no amount of code quality closes.

Notice that the identity check alone is not enough. A valid identity answers who is calling. It does not answer what the caller may do, which fields the caller may see, how much the caller may consume, or whether the flow may be automated. Those are separate decisions. Treating them as one decision is the most common design error in this area.

## Test Matrix by Actor

A test matrix makes coverage visible. Build rows for each actor and columns for each decision. Actors include an anonymous caller, a normal user, a user from another tenant, a privileged user, and a machine client. Decisions include identity, function, object, property, resource, and behavior.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged function checks. The other tenant row should fail object and property checks even when identity and function pass. The privileged row should pass function checks but still respect object and property rules where policy requires it. The machine client row should be limited by scope and quota.

Fill the matrix with expected results before running tests. An expected result written after the test tends to match whatever the application did. Record the actual request and response for each cell. Keep the matrix in version control beside the code so a reviewer can see which combinations were considered.

## Metrics and Monitoring

A control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful, but it must be interpreted carefully. A high ratio may mean a strong control or a broken client.

For third-party API consumption, useful metrics include the number of policy decisions per request, the number of denied requests by reason, the time taken to evaluate the policy, and the number of exceptions in force. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Alerts should be tied to use cases, not to raw counts. A use case names the actor, the pattern, and the response. For example, repeated denied privileged calls from one identity triggers an alert to the security team. A single denial does not. Tuning is normal; an alert that fires constantly will be ignored.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. This sounds heavy, but the work is small when it is part of the story. It becomes expensive only when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a new path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether the change alters logging or alerting. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures how well the organization performs this loop.

## Discussion Questions

1. Which asset does third-party API consumption protect, and who is accountable for it?
2. Which assumption in the scenario would be hardest to verify in a real system?
3. What evidence would convince a reviewer that the control works today?
4. If the control were unavailable, would the system fail open or fail closed?
5. Which layer of defense would you add first with a small team, and why?

Related notes: [[09-A05-2025-Injection|A05]], [[12-A08-2025-Software-or-Data-Integrity-Failures|A08]], [[23-API7-Server-Side-Request-Forgery|API7]].

## Key Terms

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. third-party API consumption matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on third-party API consumption.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for third-party API consumption: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[09-A05-2025-Injection|A05]], [[12-A08-2025-Software-or-Data-Integrity-Failures|A08]], [[23-API7-Server-Side-Request-Forgery|API7]].

## Common Mistakes

- Trusting a provider because it is well known.
- Disabling certificate validation in production.
- Accepting unsigned webhooks.
- Inserting external data into queries or pages without handling.
- Ignoring response size and timeout limits.
- Assuming an SDK is safe because it is official.

## Relationship to Other Notes

API10 maps to [[09-A05-2025-Injection|A05]] when external data reaches an interpreter and to [[12-A08-2025-Software-or-Data-Integrity-Failures|A08]] for trust in external artifacts. It differs from [[23-API7-Server-Side-Request-Forgery|API7]], where the attacker chooses the destination; in API10 the application chooses the destination but trusts the content.

## Summary

Third-party API data is untrusted input. Validate it, encode it for each context, verify webhooks, enforce TLS, and limit response size and rate.

## References

- [OWASP API Security Top 10 2023: API10 Unsafe Consumption of APIs](https://owasp.org/API-Security/editions/2023/en/0xaa-unsafe-consumption-of-apis/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP API Security Top 10 2019: Insufficient Logging and Monitoring](https://owasp.org/API-Security/editions/2019/en/0xaa-insufficient-logging-monitoring/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025: A05 Injection](https://owasp.org/Top10/2025/A05_2025-Injection/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Transport Layer Protection Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Protection_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
