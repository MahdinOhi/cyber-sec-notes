---
title: API1 BOLA
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - api-security
  - bola
  - idor
  - authorization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/
  - https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
  - https://owasp.org/www-project-web-security-testing-guide/
---

# API1:2023 Broken Object Level Authorization

> [!info]+ Key idea
>
> Broken object level authorization, often called BOLA or IDOR, lets a caller access another user's record by changing an identifier. It is the top API risk because APIs expose identifiers by design and attackers can automate enumeration.

## Position and Description

API1 is the first risk in the OWASP API Security Top 10 2023. OWASP describes it as the most common and most impactful API vulnerability. APIs tend to expose endpoints that handle object identifiers, creating a wide attack surface for access control issues. Object level authorization checks should be considered in every function that accesses a data source using an identifier from the user.

In the web Top 10, the same weakness is part of [[05-A01-2025-Broken-Access-Control|A01 Broken Access Control]]. The API list gives it first place because API clients can change identifiers freely and can automate the attempt.

## Definition and Terminology

An object is a specific instance of a resource, such as an account, document, order, or message. An object identifier is the value that names it.

Broken object level authorization occurs when an application checks that a caller is authenticated but does not check whether the caller is allowed to access that specific object. The attacker changes the identifier and receives data or performs an action on someone else's object.

The older term insecure direct object reference (IDOR) describes the same pattern. BOLA is preferred in the API list because it names the missing control rather than the visible symptom.

Three levels of authorization should be distinguished. Object level asks whether the caller may access this record. Property level asks whether the caller may access this field; see [[19-API3-Broken-Object-Property-Level-Authorization|API3]]. Function level asks whether the caller may use this endpoint; see [[21-API5-Broken-Function-Level-Authorization|API5]].

## Root Cause

The root cause is trusting authentication as a substitute for authorization. A valid token proves identity. It says nothing about which records that identity owns.

Developers often build an endpoint around a query such as "read record with this identifier." The authenticated caller is available in the request context, but the query does not use it. The code assumes that only legitimate identifiers will be sent. An API caller sends anything.

A second cause is relying on unguessable identifiers. A universally unique identifier (UUID) is harder to guess than a sequential integer, but it is not a control. Identifiers leak through responses, logs, shared links, and error messages. Security must not depend on secrecy of the identifier.

A third cause is inconsistency across methods. A read endpoint may check ownership while the update and delete endpoints do not. Attackers usually try the methods that lack checks.

## Attack Surface

- Path parameters such as `/users/42`.
- Query parameters such as `?document_id=99`.
- Identifiers in request bodies, including create and update operations.
- Identifiers in headers and hidden fields.
- Bulk endpoints that accept a list of identifiers.
- Relations such as `/users/42/orders/7`, where both identifiers must be checked.
- Export and search endpoints that filter by account.
- Websocket messages and event streams carrying object identifiers.
- Caches and proxies that key responses only on the identifier.

## Technical Mechanism

The diagram below shows an attacker enumerating identifiers and the check that should stop them.

```mermaid
sequenceDiagram
  participant A as Attacker
  participant G as API gateway
  participant H as Object handler
  participant D as Data layer
  participant L as Log and alert
  A->>G: GET /orders/100 with valid token
  G->>H: Forward with subject
  H->>D: Query where id=100
  D-->>A: Another user's order
  A->>G: GET /orders/101 with valid token
  G->>H: Forward with subject
  H->>D: Query where id=101
  D-->>A: Another user's order
  L-->>G: No per-object deny events
  H->>D: Fixed query where id=? and owner=subject
  D-->>A: 404 for foreign objects
```

The first exchanges show missing ownership checks. The attacker receives foreign records. The log sees no denial because no check occurred. The final line shows the fix: the query includes the owner predicate tied to the authenticated subject.

## Vulnerable Local Example

The following Python script uses synthetic records and no HTTP framework.

Purpose: demonstrate BOLA in a local script. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
ORDERS = {
    100: {"owner": "alice", "total": 40},
    101: {"owner": "bob", "total": 90}
}

def get_order(order_id, subject):
    return ORDERS.get(order_id)

def list_orders(subject):
    return [row for row in ORDERS.values()]

for order_id in (100, 101):
    print(order_id, get_order(order_id, "alice"))
```

`get_order` accepts a subject but ignores it. An authenticated Alice receives Bob's order. `list_orders` ignores the subject and returns every order.

Expected output format: two dictionaries including Bob's order. Security considerations: synthetic data only. Limitations: no router or token validation is present. Testing method: run the script and confirm Alice sees Bob's total.

## Secure Local Example

```python
def get_order(order_id, subject):
    row = ORDERS.get(order_id)
    if row is None or row["owner"] != subject:
        return None
    return row

def list_orders(subject):
    return [row for row in ORDERS.values() if row["owner"] == subject]
```

Both functions now bind the query to the subject. A web layer should translate None into 404 so the endpoint does not confirm that the object exists. The list endpoint filters by owner.

Expected output format: Alice's order only, and a None result for order 101. Limitations: production should enforce ownership in the data layer or with row-level security so a future query cannot omit it. Testing method: run with Alice and Bob and confirm each sees only their own data.

## Detection and Testing

Detection starts with a review of every endpoint that accepts an identifier. Ask whether the handler uses the authenticated subject in the lookup. Ask whether all methods are covered. Ask whether nested identifiers are all checked.

Automated scanners often miss BOLA because they cannot tell whose data a response contains. Test with two accounts.

1. Create an object with Alice and note its identifier.
2. Log in as Bob and request that identifier. Expect 404 and no data in the body.
3. Repeat for update, delete, and any bulk endpoint.
4. Request a nested resource whose parent belongs to Alice.
5. Try a sequential scan of identifiers and confirm rate limits and alerts.
6. Replay a request with the identifier moved from the path to the body.
7. Check that error bodies do not contain object fields.

Use a local environment only. [[33-Juice-Shop-and-WebGoat|Juice Shop]] provides safe exercises.

## Mitigation and Controls

- Implement a centralized authorization layer and call it from every object handler.
- Enforce record ownership in the data model or with row-level security.
- Deny by default.
- Use 404 rather than 403 for foreign objects to prevent enumeration.
- Check every identifier, including nested and bulk identifiers.
- Log authorization failures and alert on enumeration patterns.
- Rate limit object access.
- Do not rely on unguessable identifiers as a control.
- Include object authorization in unit and integration tests with two users.

## Background and Evolution

The current OWASP guidance did not appear all at once. It grew from years of incident reports, scanner data, and practitioner surveys. Early editions of the Top 10 described visible symptoms such as cross-site scripting or an exposed error page. Later editions moved toward root causes. The change was deliberate. A root cause can be fixed once in a shared component. A symptom reappears in the next endpoint that someone writes.

The same movement is visible in object level authorization. A team that treats each finding as an isolated bug will fix the same class of problem repeatedly. A team that identifies the missing decision can add it to requirements, design, code, and tests. The result is a control that survives refactors and new features.

OWASP supports this with several resources. [[01-OWASP-Fundamentals|OWASP Fundamentals]] explains the organization and its projects. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places activities in each phase. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds boundaries. [[27-ASVS|ASVS]] states verification requirements. [[28-WSTG|WSTG]] gives procedures. [[29-Cheat-Sheet-Series|Cheat sheets]] show patterns. This note is one piece of that structure.

## Detailed Walkthrough

Work through the example slowly. a local order endpoint that looks up records by identifier A tester logs in as Alice, reads order 100, then requests order 101 and receives Bob's order. The request body is changed to move the identifier from the path to a parameter and the same result appears. No denial is logged because no ownership check ran. The application verified identity but not ownership.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes an assumption. The second identifies untrusted input. The third finds a control point. The fourth connects the technical weakness to evidence.

Now trace the secure path. The server establishes identity from a trusted mechanism. It loads a policy from a central source. It applies the policy to the action, the object, and the fields. It bounds the resources the request may use. It writes an event that records the decision. Each step is testable. A design that omits one step has a gap that code quality alone cannot close.

Notice that identity is not the same as permission. A valid identity answers who is calling. It does not answer what the caller may do, which fields may be read, how much may be consumed, or whether a flow may be repeated. These are separate decisions. Treating them as one decision is the most common design error in this area.

## A Matrix by Actor

Build a matrix before running tests. Rows are actors: anonymous caller, normal user, user from another tenant, privileged user, and machine client. Columns are decisions: identity, function, object, property, resource use, and behavior over time.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged functions. The other tenant row should fail object and property checks even when identity passes. The privileged row should pass function checks but still respect rules that bind the action to a specific owner. The machine row should be limited by scope and quota.

Write the expected result before the test runs. An expected result written afterwards tends to match whatever the application did. Record the request and response for each cell and keep the matrix in version control. A reviewer can then see which combinations were considered and which were ignored.

## Metrics and Monitoring

Every control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful but needs interpretation. A high ratio may mean a strong control or a broken client.

For object level authorization, useful measures include the number of policy decisions per request, denials by reason, the time to evaluate the policy, and the number of open exceptions. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Tie alerts to use cases rather than raw counts. A use case names the actor, the pattern, and the response. A single denial is usually noise. A sequence of denials across many objects from one identity is a signal. Tuning is expected; an alert that fires constantly will be ignored. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains the response chain.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. The work is small when it is part of the story. It becomes expensive when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether logging and alerting still describe the new behavior. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures the maturity of that loop.

## Key Terms

A trust boundary is a point where data passes between security domains. object level authorization matters most at these points. A control is a safeguard that prevents, detects, or responds to a threat. A policy is a rule that code enforces. A requirement states that a policy must exist. A test checks the policy. A finding is evidence that a policy was missing or ineffective. Residual risk is what remains after controls and is accepted explicitly by an owner.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests outperforms a sophisticated control that no one can explain. This note gives a definition, a root cause, a testable control, and evidence for object level authorization. Use [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place it in the larger map.

Related notes: [[05-A01-2025-Broken-Access-Control|A01]], [[19-API3-Broken-Object-Property-Level-Authorization|API3]], [[21-API5-Broken-Function-Level-Authorization|API5]].

## Glossary

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. object level authorization matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on object level authorization.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for object level authorization: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[05-A01-2025-Broken-Access-Control|A01]], [[19-API3-Broken-Object-Property-Level-Authorization|API3]], [[21-API5-Broken-Function-Level-Authorization|API5]].

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, object level authorization is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of object level authorization commonly produce the following observations.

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

Related notes: [[19-API3-Broken-Object-Property-Level-Authorization|API3]], [[21-API5-Broken-Function-Level-Authorization|API5]].

## Common Mistakes

- Checking authentication and assuming it covers ownership.
- Forgetting update and delete.
- Returning different errors for missing and forbidden objects.
- Trusting an identifier from a client-side cache.
- Believing a UUID makes the endpoint safe.
- Checking only the parent object in a nested route.

## Relationship to Other Notes

API1 maps to [[05-A01-2025-Broken-Access-Control|A01]] in the web Top 10. It combines with [[19-API3-Broken-Object-Property-Level-Authorization|API3]] when a caller can reach another user's object and change a sensitive field. It differs from [[21-API5-Broken-Function-Level-Authorization|API5]], which concerns functions rather than records.

## Summary

BOLA is the top API risk because identifiers are exposed and automation is easy. The control is a server-side ownership check in every handler that accepts an identifier, backed by logging, rate limits, and multi-user tests.

## References

- [OWASP API Security Top 10 2023: API1 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide: Authorization Testing](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/05-Authorization_Testing/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [CWE-639 Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html) — MITRE. Accessed 2026-11-27.
