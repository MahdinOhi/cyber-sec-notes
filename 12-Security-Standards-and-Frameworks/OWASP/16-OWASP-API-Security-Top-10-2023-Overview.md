---
title: OWASP API Security Top 10 2023 Overview
module: Security Standards and Frameworks
category: OWASP
difficulty: Beginner
tags:
  - owasp
  - api-security
  - top-10
  - 2023
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0x11-t10/
  - https://owasp.org/API-Security/editions/2023/en/0x03-introduction/
  - https://github.com/OWASP/API-Security
---

# OWASP API Security Top 10 2023 Overview

> [!info]+ Key idea
>
> The OWASP API Security Top 10 2023 is the current edition of the API-specific risk list. It names ten risks that differ from the web Top 10 because APIs expose object identifiers, machine-to-machine flows, and endpoints at a scale that browsers do not.

## Introduction

Application programming interfaces (APIs) are the connective tissue of modern software. A single web page may call dozens of APIs. Mobile applications, partner integrations, and automated clients call APIs directly. This changes the security problem.

A browser user sees an interface designed by the application. An API caller can send any request, in any order, at any rate. The attacker is not constrained by the user interface. Object identifiers are visible in responses. Endpoints are discoverable through documentation and error messages. Automation is trivial.

The OWASP API Security Top 10 addresses these differences. The current edition is 2023. The 2019 edition is historical. This note maps the ten risks and explains how they differ from the [[04-OWASP-Top-10-2025-Overview|OWASP Top 10 2025]].

## The Ten Risks

| Risk | Name | Short meaning |
|---|---|---|
| API1 | Broken Object Level Authorization | Object identifiers are not checked against the caller |
| API2 | Broken Authentication | Tokens and identity mechanisms are implemented badly |
| API3 | Broken Object Property Level Authorization | Fields can be read or changed without permission |
| API4 | Unrestricted Resource Consumption | Requests consume unlimited resources or paid services |
| API5 | Broken Function Level Authorization | Administrative functions are reachable by normal users |
| API6 | Unrestricted Access to Sensitive Business Flows | Business flows are automated without protection |
| API7 | Server Side Request Forgery | The server fetches an attacker-chosen address |
| API8 | Security Misconfiguration | Wrong settings in APIs and supporting systems |
| API9 | Improper Inventory Management | Endpoints and versions are not tracked |
| API10 | Unsafe Consumption of APIs | Third-party API data is trusted too much |

## How the API List Differs from the Web List

The two lists overlap but are not interchangeable. Several differences matter.

Object-level authorization is the first API risk. APIs expose identifiers by design. A typical endpoint such as `/accounts/42` invites a caller to try `/accounts/43`. The web Top 10 handles this under A01 Broken Access Control, but the API list gives it a dedicated top position.

The API list splits authorization into three risks. API1 covers objects, API3 covers properties, and API5 covers functions. The web list groups them into A01. A team using only the web list may forget one of the three.

Mass assignment and excessive data exposure were separate risks in the 2019 API list. The 2023 edition merged them into API3 because both come from the same root cause: missing authorization validation at the property level.

API4 covers resource consumption, including paid third-party services such as email, short message service, and biometric validation. The web list has no direct counterpart. A10:2025 Mishandling of Exceptional Conditions mentions resource exhaustion, but the API list treats the business cost explicitly.

API6 covers business flow abuse that is not necessarily an implementation bug. A ticket buying flow can be correct and still be harmful when automated. This is closer to [[10-A06-2025-Insecure-Design|A06 Insecure Design]].

API9 covers inventory. APIs expose more endpoints than traditional web applications, including old versions and debug endpoints. A02 Security Misconfiguration in the web list is only partly related.

## What Changed from API 2019 to 2023

The 2023 edition made four structural changes.

1. API3 combined Excessive Data Exposure and Mass Assignment into Broken Object Property Level Authorization.
2. API4 was renamed from Lack of Resources and Rate Limiting to Unrestricted Resource Consumption. The scope widened from availability to operational cost.
3. API6 changed from Mass Assignment to Unrestricted Access to Sensitive Business Flows. Mass Assignment moved into API3.
4. API8 changed from Injection to Security Misconfiguration. Injection was removed as a standalone API risk, though it can still occur; teams should apply [[09-A05-2025-Injection|A05 Injection]] to APIs.

API1, API2, API5, API7, API9, and API10 kept their themes with refined descriptions. API10 changed its name from Insufficient Logging and Monitoring to Unsafe Consumption of APIs, shifting attention to third-party trust.

> [!warning]+ Do not mix editions
>
> API6:2019 means Mass Assignment. API6:2023 means Unrestricted Access to Sensitive Business Flows. API8:2019 means Injection. API8:2023 means Security Misconfiguration. Always state the edition.

## API Architecture and Risk Points

The diagram below shows where the ten risks usually appear.

```mermaid
flowchart TD
  C["API client or attacker"] --> G["API gateway"]
  G --> AUTH["Authentication service"]
  G --> R["Router and function handlers"]
  R --> OBJ["Object data layer"]
  R --> F["Third-party integrations"]
  R --> Q["Queue and workers"]
  G --> RL["Rate limit and quota service"]
  INV["API inventory and documentation"] --> G
  LOG["Logging and alerting"] <--- R
  A1["API1 object checks"] --> OBJ
  A3["API3 property checks"] --> OBJ
  A5["API5 function checks"] --> R
  A4["API4 quotas"] --> RL
  A7["API7 destination checks"] --> F
  A10["API10 third-party trust"] --> F
  A9["API9 inventory"] --> INV
```

A client reaches an API gateway. The gateway authenticates, routes, and enforces quotas. Handlers use an object data layer, third-party integrations, and queues. Inventory and logging surround the system. The labeled arrows show where each risk belongs. API2 affects the authentication service. API8 affects configuration across all components. API6 affects the design of business flows.

## A Local API Example

The following Python script uses a small in-memory model to show three API risks: object authorization, property authorization, and function authorization.

Purpose: demonstrate layered API authorization gaps locally. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
RECORDS = {
    7: {"owner": "alice", "amount": 100, "internal_note": "synthetic"},
    8: {"owner": "bob", "amount": 200, "internal_note": "synthetic"}
}

def get_record(record_id, user):
    return RECORDS.get(record_id)

def patch_record(record_id, changes, user):
    RECORDS[record_id].update(changes)

def admin_export(user):
    return RECORDS
```

`get_record` ignores ownership, so any caller can read any record. `patch_record` accepts arbitrary fields, so a caller can change the owner or amount. `admin_export` has no role check. Together they illustrate API1, API3, and API5.

Expected output format: dictionary values returned to the caller. Security considerations: synthetic data only. Limitations: a real API uses HTTP, a router, and persistent storage. Testing method: call `get_record(8, "alice")` and confirm Bob's record is returned.

## Fixing the Example

```python
ALLOWED_FIELDS = {"amount"}

def get_record(record_id, user):
    row = RECORDS.get(record_id)
    if row is None or row["owner"] != user:
        return None
    return {k: v for k, v in row.items() if k != "internal_note"}

def patch_record(record_id, changes, user):
    row = RECORDS.get(record_id)
    if row is None or row["owner"] != user:
        raise PermissionError("not allowed")
    for key in changes:
        if key not in ALLOWED_FIELDS:
            raise ValueError("field not allowed")
    row.update({k: v for k, v in changes.items() if k in ALLOWED_FIELDS})

def admin_export(user, role):
    if role != "admin":
        raise PermissionError("admin only")
    return RECORDS
```

Ownership is checked on read and update. The internal note is filtered from responses. Only fields in the allow-list may change. The export function requires an admin role. Tests should assert all four properties.

## Using Both Lists

A practical program uses both documents.

1. Use the API Security Top 10 for API design reviews and API-specific test plans.
2. Use the web Top 10 for application-wide reporting and management metrics.
3. Map API findings to web categories for a single dashboard, but keep the original API label.
4. Apply [[09-A05-2025-Injection|A05]] to APIs even though injection is not a standalone API risk in 2023.
5. Apply [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] to APIs even though API10 changed meaning.

Avoid claiming that one list replaces the other. The API list is deeper on authorization and inventory. The web list is broader on cryptography, configuration, and error handling.

## Background and Evolution

The current OWASP guidance did not appear all at once. It grew from years of incident reports, scanner data, and practitioner surveys. Early editions of the Top 10 described visible symptoms such as cross-site scripting or an exposed error page. Later editions moved toward root causes. The change was deliberate. A root cause can be fixed once in a shared component. A symptom reappears in the next endpoint that someone writes.

The same movement is visible in API risk overview. A team that treats each finding as an isolated bug will fix the same class of problem repeatedly. A team that identifies the missing decision can add it to requirements, design, code, and tests. The result is a control that survives refactors and new features.

OWASP supports this with several resources. [[01-OWASP-Fundamentals|OWASP Fundamentals]] explains the organization and its projects. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places activities in each phase. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds boundaries. [[27-ASVS|ASVS]] states verification requirements. [[28-WSTG|WSTG]] gives procedures. [[29-Cheat-Sheet-Series|Cheat sheets]] show patterns. This note is one piece of that structure.

## Detailed Walkthrough

Work through the example slowly. an API-only product assessed with the web Top 10 alone A team tests an API product using only the web list. The report has no finding for object-level authorization, property-level changes, paid resource consumption, business flow abuse, or inventory drift. A reviewer adds the API list and finds all five in a short session. The two lists answer different questions.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes an assumption. The second identifies untrusted input. The third finds a control point. The fourth connects the technical weakness to evidence.

Now trace the secure path. The server establishes identity from a trusted mechanism. It loads a policy from a central source. It applies the policy to the action, the object, and the fields. It bounds the resources the request may use. It writes an event that records the decision. Each step is testable. A design that omits one step has a gap that code quality alone cannot close.

Notice that identity is not the same as permission. A valid identity answers who is calling. It does not answer what the caller may do, which fields may be read, how much may be consumed, or whether a flow may be repeated. These are separate decisions. Treating them as one decision is the most common design error in this area.

## A Matrix by Actor

Build a matrix before running tests. Rows are actors: anonymous caller, normal user, user from another tenant, privileged user, and machine client. Columns are decisions: identity, function, object, property, resource use, and behavior over time.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged functions. The other tenant row should fail object and property checks even when identity passes. The privileged row should pass function checks but still respect rules that bind the action to a specific owner. The machine row should be limited by scope and quota.

Write the expected result before the test runs. An expected result written afterwards tends to match whatever the application did. Record the request and response for each cell and keep the matrix in version control. A reviewer can then see which combinations were considered and which were ignored.

## Metrics and Monitoring

Every control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful but needs interpretation. A high ratio may mean a strong control or a broken client.

For API risk overview, useful measures include the number of policy decisions per request, denials by reason, the time to evaluate the policy, and the number of open exceptions. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Tie alerts to use cases rather than raw counts. A use case names the actor, the pattern, and the response. A single denial is usually noise. A sequence of denials across many objects from one identity is a signal. Tuning is expected; an alert that fires constantly will be ignored. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains the response chain.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. The work is small when it is part of the story. It becomes expensive when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether logging and alerting still describe the new behavior. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures the maturity of that loop.

## Key Terms

A trust boundary is a point where data passes between security domains. API risk overview matters most at these points. A control is a safeguard that prevents, detects, or responds to a threat. A policy is a rule that code enforces. A requirement states that a policy must exist. A test checks the policy. A finding is evidence that a policy was missing or ineffective. Residual risk is what remains after controls and is accepted explicitly by an owner.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests outperforms a sophisticated control that no one can explain. This note gives a definition, a root cause, a testable control, and evidence for API risk overview. Use [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place it in the larger map.

Related notes: [[17-API1-BOLA|API1]], [[04-OWASP-Top-10-2025-Overview|Top 10 overview]].

## Glossary

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. API risk overview matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on API risk overview.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for API risk overview: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[17-API1-BOLA|API1]], [[04-OWASP-Top-10-2025-Overview|Top 10 overview]].

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, the API Security Top 10 2023 is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of the API Security Top 10 2023 commonly produce the following observations.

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

Related notes: [[17-API1-BOLA|API1]], [[26-API10-Unsafe-Consumption-of-APIs|API10]].

## Common Mistakes

- Applying 2019 API labels to a 2023 report.
- Assuming that a valid token proves access to every object.
- Treating an API as trusted because it is internal.
- Ignoring old API versions that are still deployed.
- Forgetting that third-party API responses are untrusted input.
- Using the web list alone for an API-only product.

## Summary

The API Security Top 10 2023 is the current API risk list. Its top risks reflect API-specific realities: exposed object identifiers, granular authorization levels, automation, inventory sprawl, and third-party trust. Use it alongside the web Top 10 rather than instead of it.

## References

- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP API Security Top 10 2023 Introduction](https://owasp.org/API-Security/editions/2023/en/0x03-introduction/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP API Security Top 10 2023 Release Notes](https://owasp.org/API-Security/editions/2023/en/0x04-release-notes/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP API Security GitHub repository](https://github.com/OWASP/API-Security) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025](https://owasp.org/Top10/2025/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP Foundation. Accessed 2026-11-27.
