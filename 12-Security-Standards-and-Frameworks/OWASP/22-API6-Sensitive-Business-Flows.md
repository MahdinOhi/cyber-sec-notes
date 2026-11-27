---
title: API6 Sensitive Business Flows
module: Security Standards and Frameworks
category: OWASP
difficulty: Advanced
tags:
  - owasp
  - api-security
  - business-logic
  - automation
  - abuse
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/
  - https://owasp.org/Top10/2025/A06_2025-Insecure_Design/
  - https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Cheat_Sheet.html
---

# API6:2023 Unrestricted Access to Sensitive Business Flows

> [!info]+ Key idea
>
> A sensitive business flow can be implemented correctly and still be harmful when automated. API6 covers abuse of legitimate functions such as buying tickets, posting comments, or claiming discounts.

## Position and Description

API6 is the sixth risk in the OWASP API Security Top 10 2023. OWASP states that APIs vulnerable to this risk expose a business flow without compensating for how the functionality could harm the business if used excessively in an automated manner. The risk does not necessarily come from an implementation bug.

In 2019, API6 was Mass Assignment. The 2023 edition moved mass assignment into API3 and renamed API6 to this abuse category.

The web Top 10 counterpart is [[10-A06-2025-Insecure-Design|A06 Insecure Design]]. Both categories deal with business logic, but API6 emphasizes automation and business harm.

## Definition

A business flow is a sequence of steps that achieves a business outcome. Examples include registering an account, reserving a seat, buying a product, redeeming a coupon, posting a review, and requesting a password reset.

A sensitive flow is one where excessive or automated use causes harm. Harm may be financial, reputational, or operational.

Abuse differs from a vulnerability in the usual sense. Every step may follow the rules. A scalper buys many tickets using many accounts. A competitor posts thousands of fake reviews. An attacker redeems a coupon repeatedly. The application behaves as designed; the design failed to consider the abuse case.

## Root Cause

The root cause is missing abuse cases in the design. The team wrote use cases but not misuse cases. It assumed that only humans would use the flow and that humans have natural limits.

APIs remove those limits. A script can act faster than a person, use many accounts, and retry indefinitely. A rate limit per request is not enough if the attacker spreads activity across accounts and addresses.

A second cause is treating each step independently. Each endpoint may be correct, while the sequence is abusive. A booking flow may allow fifteen seats per request and a thousand requests per account. The business limit exists in one place and not the other.

A third cause is focusing on identity rather than behavior. A valid account is not proof of legitimate intent. Accounts can be created in bulk.

## Attack Surface

- Ticketing and reservation flows.
- Checkout and payment flows with coupons or discounts.
- Review, comment, and rating endpoints.
- Registration and referral programs.
- Contests, loyalty programs, and giveaways.
- Password reset and email verification, which can be used for harassment.
- Search endpoints used for scraping.
- Inventory reservation that can be held without purchase.
- Any flow with a business limit that exists only in the interface.

## Technical Mechanism

The diagram below shows a normal flow and an automated abuse of the same flow.

```mermaid
flowchart TD
  U["Human buyer"] --> F["Booking flow"]
  F --> L["Business limit of fifteen seats"]
  L --> OK["Valid booking"]
  B["Bot operator"] --> M["Many accounts and sessions"]
  M --> F2["Same booking flow"]
  F2 --> X["Limit applied per request only"]
  X --> LOSS["Large financial loss"]
  DET["Behavioral detection and friction"] --> F2
  DOM["Domain rules across all tiers"] --> L
```

The human buyer follows the limit. The bot spreads requests across accounts and bypasses a per-request limit. The defenses are domain rules enforced across tiers and behavioral detection that adds friction.

## Vulnerable Local Example

Purpose: show a business flow without aggregate limits. Prerequisites: Python 3.8. Dependencies: none. Code validation: `NOT_TESTED` unless run locally.

```python
purchases = []

def buy_seats(account, quantity):
    if quantity > 15:
        raise ValueError("per-order limit")
    purchases.append((account, quantity))
    return "confirmed"

for account in ["bot1", "bot2", "bot3"]:
    buy_seats(account, 15)

print("Seats sold:", sum(q for _, q in purchases))
```

Each request passes the per-order limit. The attacker uses three accounts and buys forty-five seats. The business intended a much smaller total allocation.

Expected output format: `Seats sold: 45`. Testing method: run and confirm the total exceeds the intended business limit.

## Secure Local Example

```python
purchases = []
SEEN = {}
MAX_PER_ACCOUNT = 15

def buy_seats(account, quantity, account_age_days, challenge_passed):
    if quantity <= 0 or quantity > MAX_PER_ACCOUNT:
        raise ValueError("invalid quantity")
    total = sum(q for a, q in purchases if a == account) + quantity
    if total > MAX_PER_ACCOUNT:
        raise ValueError("account limit exceeded")
    if account_age_days < 1 and not challenge_passed:
        raise PermissionError("additional verification required")
    purchases.append((account, quantity))
    return "confirmed"
```

The secure version enforces an aggregate limit per account, considers account age, and requires a challenge for new accounts. Production should also apply device and network signals, velocity checks across accounts, and manual review for high-value flows.

Expected output format: a confirmation or an exception. Testing method: attempt repeated purchases from one account and confirm the aggregate limit stops the fourth request.

## Detection and Testing

Detection is mostly analytical. Map each sensitive flow and ask how an attacker could profit from automation. Look for limits that exist only in the client. Look for limits applied per request rather than per actor over time.

Test in a local lab with a script that simulates automation.

1. Repeat a flow rapidly from one account and observe where it stops.
2. Repeat the flow across many local accounts.
3. Change the order of steps and skip optional steps.
4. Reuse a coupon or referral code beyond its intended count.
5. Hold inventory without completing a purchase.
6. Confirm that new accounts face additional friction.
7. Confirm that anomalous velocity produces an alert.

## Mitigation and Controls

- Identify sensitive flows during design and write misuse cases.
- Enforce domain limits across all tiers, not only in the interface.
- Apply behavioral detection, velocity checks, and device signals.
- Add friction such as proof of humanity for suspicious activity.
- Use idempotency keys to prevent duplicate processing.
- Monitor business metrics, not only technical errors.
- Keep humans in the loop for high-value or irreversible actions.

## A Worked Local Scenario

Imagine a local booking service with a per-order seat limit and no aggregate limit. A booking flow limits each request to fifteen seats. A tester writes a loop that submits many requests from several local accounts. Every request follows the rule. The total number of seats reserved far exceeds what the business intended. No error occurred and no control fired. The design described a use case but not a misuse case.

This scenario shows why the control must sit at the point where data crosses into the application. A control placed earlier in the chain does not help once the data has crossed. A control placed later cannot undo the action. The right position is the trust boundary, and the right form is a decision the server makes on every request.

A useful habit is to write the scenario down before writing code. Two paragraphs are enough. They force the team to name the asset, the actor, and the harm. They also give testers a concrete starting point. A threat model that stays abstract tends to produce generic controls; a threat model tied to a specific local flow produces checks that can be tested.

## Control Catalogue

The following controls form a practical catalogue. A team need not adopt every item at once, but each item should be considered and either implemented or explicitly deferred with an owner.

1. Misuse cases Write an abuse story for every valuable business flow during design.
2. Aggregate domain limits Enforce limits per actor over time, not only per request.
3. Behavioral detection Use velocity, device, and account-age signals to add friction.
4. Human review Keep people in the loop for high-value or irreversible actions.
5. Business monitoring Alert on business metrics such as discount redemption and reservation rates.
6. Idempotency Prevent duplicate processing when clients retry.

Controls work best in layers. A gateway control stops volume. A handler control stops misuse. A data-layer control prevents a mistake in the handler from becoming a breach. A log and alert control makes the failure visible. No single layer is sufficient, because each layer can be misconfigured. This is the defense-in-depth principle applied to business flow abuse.

## Verification Checklist

Run the following checks in the local lab. Record the result and the command or request used. Evidence matters more than a verbal claim that a control exists.

1. Repeat a flow rapidly from one account
2. Repeat it across many accounts
3. Skip optional steps
4. Reuse a coupon beyond its count
5. Hold inventory without purchase
6. Confirm new accounts face friction
7. Confirm velocity alerts

Each check should have a pass criterion defined before it runs. A vague criterion such as "looks safe" produces inconsistent results. A precise criterion such as "response contains no field named role" can be automated. Where a check cannot be automated, state who performs it and how often.

Repeat the checks after any change to the affected code or configuration. Regression is common. A control that worked at release can be removed by a refactor that seems unrelated.

## Common Failure Modes

The following failure modes appear repeatedly in reviews.

- Treating a valid account as honest
- Applying limits per request only
- Relying on interface rules
- Ignoring business metrics
- Blocking all automation indiscriminately

Each failure mode has a process cause as well as a technical one. A field is exposed because no one defined an output contract. A limit is missing because no one wrote a misuse case. A check is skipped because a route was copied. The corresponding fixes are documentation, design review, and reusable components. Teams that fix only the code tend to see the same finding again in a different endpoint.

## Operating the Control

A control needs an owner and a review cycle. Assign the owner by component rather than by person where possible, so the responsibility survives staff changes. Review the control when the component changes and on a fixed schedule otherwise.

Monitor the control's behavior. Count how often it denies a request, how often it is bypassed, and how often it produces a false positive. A control that never denies anything may not be working. A control that denies everything may be broken in a different way. Both extremes deserve investigation.

Document exceptions. An exception is a deliberate decision to allow a request that the control would normally reject. It should name the reason, the scope, the owner, and an expiry date. An exception without an expiry is a permanent hole.

## Audit Questions

An auditor or reviewer can ask the following questions. They are answerable with evidence produced by a normal workflow.

1. Where is the policy for business flow abuse defined, and who approves changes to it?
2. How is the policy applied to every relevant request path?
3. What evidence shows that the control worked on the most recent release?
4. How are exceptions recorded and reviewed?
5. What happens when the control fails or is unavailable?
6. How are denials logged and turned into alerts?
7. When was the last test with an adversarial case, and what did it find?

Related notes: [[10-A06-2025-Insecure-Design|A06]], [[20-API4-Unrestricted-Resource-Consumption|API4]].

## Background and Evolution

Understanding business flow abuse is easier when we see how the risk entered the current guidance. Earlier versions of the Top 10 lists described symptoms. A scanner reported an exposed field, an oversized request, or an unexpected admin path. The teams that fixed only the symptom saw the finding return in a different place. The current categories describe root causes so that a fix applies across the whole application.

The change matters for reporting. A finding is no longer just a line item in a scan result. It is evidence that a decision was missing at a trust boundary. That shifts the remedy from a patch to a requirement, a design rule, or a reusable component. It also shifts ownership from the person who wrote the failing line to the team that owns the boundary.

The OWASP resources work together here. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places the decision in requirements and design. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds the boundary. [[27-ASVS|ASVS]] states the verification requirement. [[28-WSTG|WSTG]] gives the test procedure. [[29-Cheat-Sheet-Series|Cheat sheets]] show an implementation pattern. A note about business flow abuse is therefore one view of a larger program, not a standalone checklist.

## Detailed Walkthrough

Work through the scenario slowly. a local booking service with a per-order seat limit and no aggregate limit A booking flow limits each request to fifteen seats. A tester writes a loop that submits many requests from several local accounts. Every request follows the rule. The total number of seats reserved far exceeds what the business intended. No error occurred and no control fired. The design described a use case but not a misuse case.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes assumptions. The second identifies untrusted input. The third finds the control point. The fourth connects the technical flaw to evidence an auditor can examine.

Now trace the secure path. The server receives a request and establishes identity from a trusted mechanism. It loads the relevant policy from a central source. It applies the policy to the action, the object, and the fields. It performs the operation with bounded resources. It writes an event that records the decision. Each of these steps is testable. A design that omits one of them has a gap that no amount of code quality closes.

Notice that the identity check alone is not enough. A valid identity answers who is calling. It does not answer what the caller may do, which fields the caller may see, how much the caller may consume, or whether the flow may be automated. Those are separate decisions. Treating them as one decision is the most common design error in this area.

## Test Matrix by Actor

A test matrix makes coverage visible. Build rows for each actor and columns for each decision. Actors include an anonymous caller, a normal user, a user from another tenant, a privileged user, and a machine client. Decisions include identity, function, object, property, resource, and behavior.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged function checks. The other tenant row should fail object and property checks even when identity and function pass. The privileged row should pass function checks but still respect object and property rules where policy requires it. The machine client row should be limited by scope and quota.

Fill the matrix with expected results before running tests. An expected result written after the test tends to match whatever the application did. Record the actual request and response for each cell. Keep the matrix in version control beside the code so a reviewer can see which combinations were considered.

## Metrics and Monitoring

A control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful, but it must be interpreted carefully. A high ratio may mean a strong control or a broken client.

For business flow abuse, useful metrics include the number of policy decisions per request, the number of denied requests by reason, the time taken to evaluate the policy, and the number of exceptions in force. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Alerts should be tied to use cases, not to raw counts. A use case names the actor, the pattern, and the response. For example, repeated denied privileged calls from one identity triggers an alert to the security team. A single denial does not. Tuning is normal; an alert that fires constantly will be ignored.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. This sounds heavy, but the work is small when it is part of the story. It becomes expensive only when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a new path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether the change alters logging or alerting. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures how well the organization performs this loop.

## Discussion Questions

1. Which asset does business flow abuse protect, and who is accountable for it?
2. Which assumption in the scenario would be hardest to verify in a real system?
3. What evidence would convince a reviewer that the control works today?
4. If the control were unavailable, would the system fail open or fail closed?
5. Which layer of defense would you add first with a small team, and why?

Related notes: [[10-A06-2025-Insecure-Design|A06]], [[20-API4-Unrestricted-Resource-Consumption|API4]].

## Key Terms

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. business flow abuse matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on business flow abuse.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for business flow abuse: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[10-A06-2025-Insecure-Design|A06]], [[20-API4-Unrestricted-Resource-Consumption|API4]].

## Common Mistakes

- Treating a valid account as proof of legitimate intent.
- Applying limits per request only.
- Assuming the user interface enforces the rule.
- Ignoring business metrics in monitoring.
- Blocking all automation, which hurts legitimate integrations.

## Relationship to Other Notes

API6 maps to [[10-A06-2025-Insecure-Design|A06]] and [[20-API4-Unrestricted-Resource-Consumption|API4]]. API4 focuses on technical resources and cost; API6 focuses on business harm from legitimate functions.

## Summary

API6 covers abuse that is not an implementation bug. The controls are misuse cases, aggregate domain limits across tiers, behavioral detection, friction for suspicious actors, and monitoring of business outcomes.

## References

- [OWASP API Security Top 10 2023: API6 Unrestricted Access to Sensitive Business Flows](https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP Top 10 2025: A06 Insecure Design](https://owasp.org/Top10/2025/A06_2025-Insecure_Design/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Business Logic Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Business_Logic_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — OWASP Foundation. Accessed 2026-11-27.
- [CWE-799 Improper Control of Interaction Frequency](https://cwe.mitre.org/data/definitions/799.html) — MITRE. Accessed 2026-11-27.
