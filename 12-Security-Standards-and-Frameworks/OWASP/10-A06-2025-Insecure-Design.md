---
title: A06 2025 Insecure Design
module: Security Standards and Frameworks
category: OWASP
difficulty: Advanced
tags:
  - owasp
  - top-10
  - secure-design
  - business-logic
  - threat-modeling
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/A06_2025-Insecure_Design/
  - https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html
  - https://owaspsamm.org/model/design/secure-architecture/
---

# A06:2025 Insecure Design

> [!info]+ Key idea
>
> Insecure design means missing or ineffective security controls. It is a design flaw, not a coding defect. A perfect implementation cannot fix a design that never included the control the attack requires.

## Position and Data

A06 slid from fourth in 2021 to sixth in 2025 as Security Misconfiguration and Software Supply Chain Failures overtook it. OWASP maps 39 Common Weakness Enumerations (CWEs) to it. The average incidence rate is 1.86% and the maximum is 22.18%. The data includes about 730,000 occurrences and 7,647 related common vulnerabilities and exposures (CVEs). The average weighted exploit score is 6.96 and the average impact score is 4.05.

Notable CWEs include CWE-256 Unprotected Storage of Credentials, CWE-269 Improper Privilege Management, CWE-434 Unrestricted Upload of File with Dangerous Type, CWE-501 Trust Boundary Violation, and CWE-522 Insufficiently Protected Credentials.

OWASP notes that the industry has improved in threat modeling and secure design since 2021. The lower rank is a relative change, not proof that design flaws are rare.

## Definition

Insecure design is a broad category representing missing or ineffective control design. OWASP is careful to distinguish design flaws from implementation defects.

An implementation defect is a mistake in code that was meant to implement a control. A parameterized query forgotten in one endpoint is an implementation defect. A design flaw is the absence of the control itself. A password recovery flow based on secret questions is a design flaw, because the answers cannot be trusted as evidence of identity.

The distinction matters for three reasons. Root causes differ. Timing differs, because design flaws arise before code. Remedies differ, because a design flaw needs a new control, not a patch to an existing one.

Business logic flaws belong here. A cinema booking system that allows a group discount up to fifteen attendees but never checks the limit in the aggregate flow is insecure by design. A retail site that allows a bot to buy all stock of a product in seconds has a design gap. These flaws pass ordinary tests because the code does exactly what it was told.

## Root Cause

The main root cause is a lack of business risk profiling. The team never decided what level of security design the system needed. Without that decision, no one knows which controls are required.

A second cause is treating security as a coding concern. Shift-left testing moves code analysis earlier, but it still starts at code. Requirements and design remain untouched. OWASP calls for moving beyond shift-left to pre-code activities.

A third cause is unclear failure states. A design may define the happy path and leave errors, retries, and partial failures undefined. An attacker then chooses the undefined path. A multi-step transaction that does not roll back on error is a classic example.

A fourth cause is trusting the client. When the server assumes that the browser enforced a limit, the design has a trust boundary violation. Client code can be modified by the attacker.

## Attack Surface

Design flaws appear wherever assumptions about behavior are not enforced.

- Credential recovery and account reset flows.
- Business limits such as discounts, quantities, and rate thresholds.
- Multi-step transactions and workflows.
- Tenant separation in multi-tenant systems.
- File upload features and the handling of file types.
- Client-side enforcement of server-side rules.
- State stored on the client and returned later.
- Hidden fields and parameters assumed to be immutable.
- Error and retry paths that are not specified.
- Integration points where one system trusts another without verification.

## Technical Mechanism

The diagram below contrasts a design that trusts client state with one that enforces rules on the server.

```mermaid
flowchart TD
  C["Client submits cart with price"] --> S1["Server trusts client price"]
  S1 --> L1["Financial loss"]
  C2["Client submits cart with item ids"] --> S2["Server loads prices from catalog"]
  S2 --> V2["Server validates quantity and discount"]
  V2 --> TX["Transaction with rollback"]
  TX --> OK["Consistent result"]
  R["Requirements define misuse cases"] --> V2
  T["Threat model of booking flow"] --> V2
```

The first path trusts a price supplied by the client. The attacker changes it and the business loses money. The second path treats client input as item identifiers only. The server loads prices, validates limits, and executes a transaction with rollback. Requirements and threat modeling feed the secure path.

Three secure design activities appear in the diagram and in OWASP guidance.

Gather requirements and manage resources. Collect business and protection requirements together. Consider confidentiality, integrity, availability, and authenticity. Account for exposure and tenant segregation. Budget for design, build, testing, and operation.

Create a secure design. A culture and method that evaluates threats continuously. Integrate threat modeling into refinement. Define correct flows and failure states. Document assumptions and how to validate them.

Have a secure development lifecycle. Use secure patterns, a paved road, secure components, tooling, threat modeling, and post-mortems. Involve security specialists throughout.

## Vulnerable Local Example

The following Python script models a discount rule with a design flaw. It uses synthetic values.

Purpose: show a business logic design flaw. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
PRICE = 100
DISCOUNT_THRESHOLD = 15

def price_order(quantity, unit_price):
    if quantity >= DISCOUNT_THRESHOLD:
        return quantity * unit_price * 0.8
    return quantity * unit_price

print(price_order(14, PRICE))
print(price_order(600, 1))
```

The function trusts the caller for both quantity and unit price. An attacker calls it with a large quantity and a unit price of one, then receives a discount. The code computes exactly what it was asked. The flaw is that the design allowed external control of business-critical values.

Expected output format: two numbers, the first a normal price and the second a discounted synthetic price. Security considerations: the example uses invented prices. Limitations: a real order system has a catalog and a payment step. Testing method: call the function with a large quantity and a low price and confirm the discount applies.

## Secure Local Example

The corrected design keeps business values on the server and defines limits at each tier.

```python
CATALOG = {"seat": 100}
DISCOUNT_THRESHOLD = 15
MAX_PER_ORDER = 15

def price_order(quantity, item_id, customer_tier):
    if not isinstance(quantity, int) or quantity <= 0:
        raise ValueError("invalid quantity")
    if quantity > MAX_PER_ORDER:
        raise ValueError("quantity exceeds order limit")
    unit_price = CATALOG[item_id]
    if customer_tier != "group":
        return quantity * unit_price
    if quantity >= DISCOUNT_THRESHOLD:
        return quantity * unit_price * 0.8
    return quantity * unit_price
```

The caller supplies a quantity, an item identifier, and a tier. The server looks up the price from a catalog it controls. An order limit prevents bulk abuse. Tier determines whether a discount applies. Invalid values raise errors.

Expected output format: a computed price or a ValueError. Limitations: a real system needs idempotency keys, database transactions, and server-side tier lookup from an identity service. Testing method: call with quantity 600 and confirm a ValueError rather than a discounted price.

## Detection

Design flaws are hard for scanners to find. Detection relies on human analysis and negative testing.

Threat modeling is the primary detection activity. Walk each critical flow and ask what an attacker can change. Look for business rules that exist only in the client. Look for undefined failure states. Look for values the server accepts without lookup.

Code review should focus on trust boundaries. A reviewer asks where each value came from and whether the server validated it. Values derived from requests are untrusted. Values loaded from a server-controlled store are trusted, provided the store is protected.

Testing should include misuse cases. For each use case, write at least one misuse case. A test that sends 600 seats should fail. A test that interrupts a transaction midway should leave no partial effect. A test that replays a request should not double-apply a discount.

## Testing in a Local Lab

1. Try to exceed every documented business limit through the API.
2. Change a price or tier value in the request and confirm the server ignores it.
3. Interrupt a multi-step operation and confirm rollback.
4. Submit a file with a dangerous extension and a misleading content type.
5. Attempt to access another tenant's data by changing an identifier.
6. Replay a successful request and confirm it is not processed twice.
7. Send malformed values and confirm consistent failure.
8. Confirm that client-side checks are repeated on the server.

[[03-Threat-Modeling-with-OWASP|Threat modeling]] provides the structure for choosing these cases. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] shows where to record the requirements.

## Mitigation and Controls

OWASP recommends the following.

- Establish and use a secure development lifecycle with application security professionals.
- Establish a library of secure design patterns or paved-road components.
- Use threat modeling for authentication, access control, business logic, and key flows.
- Use threat modeling as an educational tool.
- Integrate security language and controls into user stories.
- Integrate plausibility checks at every tier, from front end to back end.
- Write unit and integration tests that validate all critical flows against the threat model. Compile use cases and misuse cases.
- Segregate tier layers on the system and network layers.
- Segregate tenants robustly at all tiers.

Knowledge-based authentication is explicitly rejected. It should be replaced with a more secure design. [[11-A07-2025-Authentication-Failures|A07]] covers modern recovery guidance.

## CWEs and Mapped Controls

| CWE | Weakness | Primary control |
|---|---|---|
| CWE-256 | Unprotected storage of credentials | Secure credential store and design review |
| CWE-269 | Improper privilege management | Central authorization model |
| CWE-434 | Unrestricted upload of dangerous type | Server-side type validation and isolated storage |
| CWE-501 | Trust boundary violation | Validate every crossing |
| CWE-522 | Insufficiently protected credentials | Strong storage and transport controls |
| CWE-602 | Client-side enforcement of server-side security | Move decisions to the server |
| CWE-841 | Improper enforcement of behavioral workflow | State machine with validated transitions |

These weaknesses map to ASVS V1 Architecture, Design and Threat Modeling; see [[27-ASVS|ASVS]].

## Background and Evolution

The current OWASP guidance did not appear all at once. It grew from years of incident reports, scanner data, and practitioner surveys. Early editions of the Top 10 described visible symptoms such as cross-site scripting or an exposed error page. Later editions moved toward root causes. The change was deliberate. A root cause can be fixed once in a shared component. A symptom reappears in the next endpoint that someone writes.

The same movement is visible in insecure design. A team that treats each finding as an isolated bug will fix the same class of problem repeatedly. A team that identifies the missing decision can add it to requirements, design, code, and tests. The result is a control that survives refactors and new features.

OWASP supports this with several resources. [[01-OWASP-Fundamentals|OWASP Fundamentals]] explains the organization and its projects. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places activities in each phase. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds boundaries. [[27-ASVS|ASVS]] states verification requirements. [[28-WSTG|WSTG]] gives procedures. [[29-Cheat-Sheet-Series|Cheat sheets]] show patterns. This note is one piece of that structure.

## Detailed Walkthrough

Work through the example slowly. a local booking flow with a per-request limit but no aggregate rule A tester submits a booking request with fifteen seats and it succeeds. The tester then repeats the request from several local accounts. Every individual request is valid. The total number of reserved seats is far beyond what the business intended. No error occurred because the design never defined a misuse case for bulk booking.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes an assumption. The second identifies untrusted input. The third finds a control point. The fourth connects the technical weakness to evidence.

Now trace the secure path. The server establishes identity from a trusted mechanism. It loads a policy from a central source. It applies the policy to the action, the object, and the fields. It bounds the resources the request may use. It writes an event that records the decision. Each step is testable. A design that omits one step has a gap that code quality alone cannot close.

Notice that identity is not the same as permission. A valid identity answers who is calling. It does not answer what the caller may do, which fields may be read, how much may be consumed, or whether a flow may be repeated. These are separate decisions. Treating them as one decision is the most common design error in this area.

## A Matrix by Actor

Build a matrix before running tests. Rows are actors: anonymous caller, normal user, user from another tenant, privileged user, and machine client. Columns are decisions: identity, function, object, property, resource use, and behavior over time.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged functions. The other tenant row should fail object and property checks even when identity passes. The privileged row should pass function checks but still respect rules that bind the action to a specific owner. The machine row should be limited by scope and quota.

Write the expected result before the test runs. An expected result written afterwards tends to match whatever the application did. Record the request and response for each cell and keep the matrix in version control. A reviewer can then see which combinations were considered and which were ignored.

## Metrics and Monitoring

Every control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful but needs interpretation. A high ratio may mean a strong control or a broken client.

For insecure design, useful measures include the number of policy decisions per request, denials by reason, the time to evaluate the policy, and the number of open exceptions. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Tie alerts to use cases rather than raw counts. A use case names the actor, the pattern, and the response. A single denial is usually noise. A sequence of denials across many objects from one identity is a signal. Tuning is expected; an alert that fires constantly will be ignored. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains the response chain.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. The work is small when it is part of the story. It becomes expensive when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether logging and alerting still describe the new behavior. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures the maturity of that loop.

## Key Terms

A trust boundary is a point where data passes between security domains. insecure design matters most at these points. A control is a safeguard that prevents, detects, or responds to a threat. A policy is a rule that code enforces. A requirement states that a policy must exist. A test checks the policy. A finding is evidence that a policy was missing or ineffective. Residual risk is what remains after controls and is accepted explicitly by an owner.

## Common Misconceptions

A finding does not prove negligence. It usually proves that a decision was not visible to the team. A standard tool will not find every issue, because tools find patterns they have been taught. Documentation is not enforcement. Fixing one endpoint does not fix a category; the fix belongs in a shared policy. Severity is not fixed: the same weakness in a lab and in a payment system has different consequences.

## Practice Exercises

1. Write a one-page threat model for the local scenario. Name the asset, actor, boundary, and control.
2. Implement one preventive, one detective, and one corrective control for the same scenario.
3. Write three tests: one that passes, one that fails because the control is missing, and one that fails because the control is misconfigured.
4. Introduce a deliberate regression and confirm a test catches it.
5. Write an exception record with an owner and an expiry date.
6. Explain the control to a colleague who has not read this note.

## Closing Perspective

Security work rewards clarity more than complexity. A small control that everyone understands and tests outperforms a sophisticated control that no one can explain. This note gives a definition, a root cause, a testable control, and evidence for insecure design. Use [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place it in the larger map.

Related notes: [[03-Threat-Modeling-with-OWASP|Threat modeling]], [[22-API6-Sensitive-Business-Flows|API6]], [[02-Secure-Development-Lifecycle|SDLC]].

## Glossary

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. insecure design matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on insecure design.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for insecure design: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[03-Threat-Modeling-with-OWASP|Threat modeling]], [[22-API6-Sensitive-Business-Flows|API6]], [[02-Secure-Development-Lifecycle|SDLC]].

## Common Mistakes

- Adding a scanner and calling the design secure.
- Defining only happy paths in specifications.
- Assuming a limit in the user interface is enforced elsewhere.
- Letting the client supply prices, roles, or workflow state.
- Skipping threat modeling because the feature seems small.
- Treating business logic flaws as product decisions rather than security issues.
- Failing to roll back partial transactions.

## Relationship to Other Notes

A06 connects to [[22-API6-Sensitive-Business-Flows|API6]], which covers automated abuse of business flows. It connects to [[01-OWASP-Fundamentals|OWASP Fundamentals]] through the architecture and trust boundary discussion, and to [[03-Threat-Modeling-with-OWASP|threat modeling]] as its main technique.

## Summary

Insecure design is a missing control, not a broken one. It is detected by threat modeling and misuse-case testing, not by scanners. The remedy is secure requirements, threat models, paved-road patterns, server-side enforcement, and tested failure states.

## References

- [OWASP Top 10 2025: A06 Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Secure Product Design Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Product_Design_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP SAMM Secure Architecture](https://owaspsamm.org/model/design/secure-architecture/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP SAMM Threat Assessment](https://owaspsamm.org/model/design/threat-assessment/) — OWASP Foundation. Accessed 2026-11-27.
- [The Threat Modeling Manifesto](https://threatmodelingmanifesto.org/) — Threat Modeling Manifesto contributors. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard V1](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
- [NIST Guidelines on Minimum Standards for Developer Verification of Software](https://www.nist.gov/publications/guidelines-minimum-standards-developer-verification-software) — NIST. Accessed 2026-11-27.
