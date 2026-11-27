---
title: API5 Broken Function Level Authorization
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - api-security
  - authorization
  - privileges
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/
  - https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
  - https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/
---

# API5:2023 Broken Function Level Authorization

> [!info]+ Key idea
>
> Broken function level authorization lets a normal user call administrative or privileged functions. Complex role hierarchies and unclear separation between regular and admin endpoints are the main causes.

## Position and Description

API5 is the fifth risk in the OWASP API Security Top 10 2023. OWASP states that complex access control policies with different hierarchies, groups, and roles, and an unclear separation between administrative and regular functions, tend to lead to authorization flaws. Attackers can gain access to other users' resources or administrative functions.

The risk maps to [[05-A01-2025-Broken-Access-Control|A01 Broken Access Control]] in the web Top 10, but it focuses on functions rather than records.

## Definition

Function level authorization asks whether a caller may invoke an endpoint at all. It is different from object level authorization, which asks whether the caller may access a specific record, and property level authorization, which asks about individual fields.

A privileged function may be administrative, such as creating a user or exporting all data. It may be a function reserved for a team role, such as approving an order. A function may also be restricted by state, such as cancelling an order only before shipment.

A common failure is hiding the endpoint in the user interface. The API route still exists and can be called directly. Another failure is relying on the HTTP method. A read may be public while a write to the same path is administrative; if the write route lacks a check, any caller can use it.

## Root Cause

The root cause is not having a single, explicit map from roles to functions.

Developers add endpoints incrementally. A new admin endpoint is created by copying a normal endpoint and changing the path. The role check in the original may be omitted. A mobile client may expose a function that the web client does not, and no one adds a check because the web interface never showed it.

A second cause is relying on obscurity. An endpoint with a name such as `/admin_export_v3` may be assumed safe because no link points to it. Attackers discover endpoints through documentation, error messages, and guessing.

A third cause is role confusion. A token may carry a role claim that the server treats as authoritative without checking against a current directory. A user whose role was revoked may continue to call privileged functions until the token expires.

## Attack Surface

- Administrative endpoints and console APIs.
- HTTP methods on shared paths, especially PUT, PATCH, and DELETE.
- Bulk operations and exports.
- Functions reached only through mobile or partner clients.
- Feature flags that expose new functions to some users.
- Internal APIs reachable from the internet.
- GraphQL mutations and fields with elevated privileges.
- Scheduled jobs and webhook endpoints with weak authentication.

## Technical Mechanism

The diagram below shows the decision a gateway or handler must make.

```mermaid
flowchart TD
  C["Request to /admin/export"] --> G["Gateway authenticates subject"]
  G --> P{"Policy allows function for role?"}
  P -->|"No"| D["Reject 403 and log"]
  P -->|"Yes"| O{"Object and property checks pass?"}
  O -->|"No"| D2["Reject 404 or 403"]
  O -->|"Yes"| OK["Execute function"]
  R["Central role map"] --> P
  L["Revocation check"] --> P
```

The function check comes first. A central role map and a revocation check feed the decision. Only after the function is allowed do object and property checks run.

## Vulnerable Local Example

Purpose: show missing function authorization in a local script. Prerequisites: Python 3.8. Dependencies: none. Code validation: `NOT_TESTED` unless run locally.

```python
ROLES = {"alice": "user", "bob": "admin"}

def admin_export(subject):
    return ["synthetic record 1", "synthetic record 2"]

def handle(action, subject):
    if action == "export":
        return admin_export(subject)
    return "unknown action"

print(handle("export", "alice"))
```

The handler lets a user with the role `user` perform an administrative export. The role is known but never checked.

Expected output format: the synthetic record list. Testing method: run with Alice and confirm the export succeeds.

## Secure Local Example

```python
ALLOWED = {"export": {"admin"}}

def handle(action, subject):
    required = ALLOWED.get(action)
    if required is None:
        raise ValueError("unknown action")
    if ROLES.get(subject) not in required:
        raise PermissionError("function not allowed")
    return admin_export(subject)
```

The central `ALLOWED` map defines which roles may call each function. An unknown action is rejected. A missing or wrong role is rejected.

Expected output format: records for Bob and a PermissionError for Alice. Testing method: call with both subjects and confirm only Bob succeeds.

## Detection and Testing

Review the route table. For every endpoint and HTTP method, record the required role. Flag any endpoint without a role assignment. Compare mobile and web route sets. Look for routes discovered only by scanning.

Test with two roles.

1. Call every admin endpoint as a normal user and expect 403.
2. Change the HTTP method on a shared path and confirm the same authorization rule.
3. Try a revoked user and confirm denial before token expiry.
4. Call functions discovered through local documentation.
5. Try a GraphQL mutation as a normal user.
6. Confirm denials are logged.

## Mitigation and Controls

- Maintain a central map of functions to required roles.
- Deny by default for every endpoint and method.
- Separate administrative functions into their own routes with explicit checks.
- Check role and revocation on every request.
- Do not rely on hidden endpoints or interface controls.
- Apply the same policy to web, mobile, and partner clients.
- Log and alert on repeated function authorization failures.

## Why Function Authorization Fails

Function authorization looks simple. Decide which roles may call each endpoint and enforce it. In practice it fails because endpoint inventories grow faster than policy documents. A new route is added for a mobile client. A batch job exposes an internal function. A feature flag turns on an administrative feature for a subset of users. Each change is reasonable in isolation. Together they create a surface no one has reviewed.

The risk is amplified by API discovery. Attackers find endpoints through documentation, error messages, JavaScript bundles, and guessing. An endpoint that no one links to is not hidden. It is merely undocumented.

## Authorization Models Applied to Functions

Role-based access control is the common approach. Each function lists the roles that may call it. The policy should be a table or a decorator, not a chain of conditionals scattered through handlers. A central table can be reviewed as a whole. Scattered checks cannot.

Attribute-based access control adds conditions. A function may require not just an administrator role but also a specific department or a current approval. These conditions need to be evaluated against trusted data, not against claims in the request.

Relationship-based access control asks about the caller's relationship to a resource. A team lead may approve requests from their team. This is function authorization with a scope condition. It overlaps with object-level authorization and should be tested at both levels.

## Administrative Separation

Administrative functions should live in a separate area with its own policy. This makes review easier and allows additional controls such as step-up authentication and stricter logging. A single route that changes behavior based on a parameter is harder to reason about than two explicit routes.

Separation also applies to data. An administrative view may return more fields than a normal view. [[19-API3-Broken-Object-Property-Level-Authorization|API3]] covers that side. A complete authorization review checks function, object, and property for every endpoint.

## Revocation and Token Lifetime

A role check is only as current as the data behind it. If a token contains a role claim that was valid when issued, a revoked administrator may keep calling privileged functions until the token expires. Short-lived tokens reduce the window. A revocation list or an introspection call closes it.

The trade-off is performance. Checking a central policy on every request adds latency and a dependency. Many systems cache the decision briefly. The cache time becomes part of the risk decision. A long cache makes revocation slow; a short cache increases load. Record the choice and test it.

## HTTP Methods and Shared Paths

A single path may support several methods with different policies. A GET may be public while a DELETE is administrative. A tester must check every method, not just the documented one. Some frameworks automatically route OPTIONS and HEAD requests; those should also be reviewed.

A related problem is method override. A client may send a POST with a header that asks the framework to treat it as DELETE. If the policy is attached to the visible method rather than the effective method, the override bypasses it. Disable method override where it is not needed.

## CWEs and Verification Mapping

The relevant weaknesses include CWE-269 Improper Privilege Management, CWE-285 Improper Authorization, CWE-306 Missing Authentication for Critical Function, CWE-862 Missing Authorization, and CWE-863 Incorrect Authorization.

OWASP ASVS V4 Access Control gives verification requirements. [[27-ASVS|ASVS]] explains how to select a verification level. [[28-WSTG|WSTG]] gives authorization test procedures.

## Building a Route Permission Matrix

A route permission matrix is the most useful artifact for this risk. List every route, every method, and the required role or condition. Add a column for the owner of the route. Add a column for the last review date. Generate the route list from the router where possible so the matrix cannot drift silently.

Review the matrix against the identity system. A role that no longer exists should not appear. A route with no entry is a finding. A route marked public should be justified in writing.

Tests can be generated from the matrix. For each row, create a request with a caller that lacks the required role and assert rejection. This turns a static document into executable verification.

## Operational Considerations

Authorization failures should be logged. A single denial may be a mistake. Many denials across administrative routes suggest an attack. Alerting belongs in [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]].

Feature flags create temporary functions. A flag that exposes an admin tool to a test group must follow the same policy as a permanent route. Include flags in the matrix review. When a flag is retired, remove its route as well.

Finally, internal services need the same discipline. A function reachable only from the internal network is still callable by anything that compromises that network. Do not treat network location as authorization.

## A Worked Local Scenario

Imagine a local router with a normal report endpoint and an administrative export endpoint. A local application exposes a report endpoint and an administrative export. The user interface shows only the report. A tester calls the export path directly with a normal user token and receives the full dataset. The handler was copied from the report handler and the role check was dropped. A second tester changes the HTTP method on a shared path and finds that the write route has no check at all.

This scenario shows why the control must sit at the point where data crosses into the application. A control placed earlier in the chain does not help once the data has crossed. A control placed later cannot undo the action. The right position is the trust boundary, and the right form is a decision the server makes on every request.

A useful habit is to write the scenario down before writing code. Two paragraphs are enough. They force the team to name the asset, the actor, and the harm. They also give testers a concrete starting point. A threat model that stays abstract tends to produce generic controls; a threat model tied to a specific local flow produces checks that can be tested.

## Control Catalogue

The following controls form a practical catalogue. A team need not adopt every item at once, but each item should be considered and either implemented or explicitly deferred with an owner.

1. Central function policy Keep a table mapping each route and method to its required role.
2. Deny by default Reject any route without an explicit policy entry.
3. Administrative separation Put privileged functions in a distinct area with step-up authentication.
4. Current revocation Check role status on each request and keep token lifetimes short.
5. Method coverage Apply the policy to every HTTP method and disable unnecessary method overrides.
6. Failure logging Record denials and alert on repeated attempts across privileged routes.

Controls work best in layers. A gateway control stops volume. A handler control stops misuse. A data-layer control prevents a mistake in the handler from becoming a breach. A log and alert control makes the failure visible. No single layer is sufficient, because each layer can be misconfigured. This is the defense-in-depth principle applied to function authorization.

## Verification Checklist

Run the following checks in the local lab. Record the result and the command or request used. Evidence matters more than a verbal claim that a control exists.

1. Call every admin route as a normal user
2. Change the method on a shared path
3. Use a revoked account
4. Enumerate routes from local documentation
5. Call a GraphQL mutation as a normal user
6. Confirm denials are logged

Each check should have a pass criterion defined before it runs. A vague criterion such as "looks safe" produces inconsistent results. A precise criterion such as "response contains no field named role" can be automated. Where a check cannot be automated, state who performs it and how often.

Repeat the checks after any change to the affected code or configuration. Regression is common. A control that worked at release can be removed by a refactor that seems unrelated.

## Common Failure Modes

The following failure modes appear repeatedly in reviews.

- Hiding a route in the interface
- Copying a handler without its check
- Trusting a stale role claim
- Checking only the documented method
- Treating internal routes as trusted

Each failure mode has a process cause as well as a technical one. A field is exposed because no one defined an output contract. A limit is missing because no one wrote a misuse case. A check is skipped because a route was copied. The corresponding fixes are documentation, design review, and reusable components. Teams that fix only the code tend to see the same finding again in a different endpoint.

## Operating the Control

A control needs an owner and a review cycle. Assign the owner by component rather than by person where possible, so the responsibility survives staff changes. Review the control when the component changes and on a fixed schedule otherwise.

Monitor the control's behavior. Count how often it denies a request, how often it is bypassed, and how often it produces a false positive. A control that never denies anything may not be working. A control that denies everything may be broken in a different way. Both extremes deserve investigation.

Document exceptions. An exception is a deliberate decision to allow a request that the control would normally reject. It should name the reason, the scope, the owner, and an expiry date. An exception without an expiry is a permanent hole.

## Audit Questions

An auditor or reviewer can ask the following questions. They are answerable with evidence produced by a normal workflow.

1. Where is the policy for function authorization defined, and who approves changes to it?
2. How is the policy applied to every relevant request path?
3. What evidence shows that the control worked on the most recent release?
4. How are exceptions recorded and reviewed?
5. What happens when the control fails or is unavailable?
6. How are denials logged and turned into alerts?
7. When was the last test with an adversarial case, and what did it find?

Related notes: [[17-API1-BOLA|API1]], [[19-API3-Broken-Object-Property-Level-Authorization|API3]], [[05-A01-2025-Broken-Access-Control|A01]].

## Background and Evolution

Understanding function authorization is easier when we see how the risk entered the current guidance. Earlier versions of the Top 10 lists described symptoms. A scanner reported an exposed field, an oversized request, or an unexpected admin path. The teams that fixed only the symptom saw the finding return in a different place. The current categories describe root causes so that a fix applies across the whole application.

The change matters for reporting. A finding is no longer just a line item in a scan result. It is evidence that a decision was missing at a trust boundary. That shifts the remedy from a patch to a requirement, a design rule, or a reusable component. It also shifts ownership from the person who wrote the failing line to the team that owns the boundary.

The OWASP resources work together here. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places the decision in requirements and design. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds the boundary. [[27-ASVS|ASVS]] states the verification requirement. [[28-WSTG|WSTG]] gives the test procedure. [[29-Cheat-Sheet-Series|Cheat sheets]] show an implementation pattern. A note about function authorization is therefore one view of a larger program, not a standalone checklist.

## Detailed Walkthrough

Work through the scenario slowly. a local router with a normal report endpoint and an administrative export endpoint A local application exposes a report endpoint and an administrative export. The user interface shows only the report. A tester calls the export path directly with a normal user token and receives the full dataset. The handler was copied from the report handler and the role check was dropped. A second tester changes the HTTP method on a shared path and finds that the write route has no check at all.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes assumptions. The second identifies untrusted input. The third finds the control point. The fourth connects the technical flaw to evidence an auditor can examine.

Now trace the secure path. The server receives a request and establishes identity from a trusted mechanism. It loads the relevant policy from a central source. It applies the policy to the action, the object, and the fields. It performs the operation with bounded resources. It writes an event that records the decision. Each of these steps is testable. A design that omits one of them has a gap that no amount of code quality closes.

Notice that the identity check alone is not enough. A valid identity answers who is calling. It does not answer what the caller may do, which fields the caller may see, how much the caller may consume, or whether the flow may be automated. Those are separate decisions. Treating them as one decision is the most common design error in this area.

## Test Matrix by Actor

A test matrix makes coverage visible. Build rows for each actor and columns for each decision. Actors include an anonymous caller, a normal user, a user from another tenant, a privileged user, and a machine client. Decisions include identity, function, object, property, resource, and behavior.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged function checks. The other tenant row should fail object and property checks even when identity and function pass. The privileged row should pass function checks but still respect object and property rules where policy requires it. The machine client row should be limited by scope and quota.

Fill the matrix with expected results before running tests. An expected result written after the test tends to match whatever the application did. Record the actual request and response for each cell. Keep the matrix in version control beside the code so a reviewer can see which combinations were considered.

## Metrics and Monitoring

A control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful, but it must be interpreted carefully. A high ratio may mean a strong control or a broken client.

For function authorization, useful metrics include the number of policy decisions per request, the number of denied requests by reason, the time taken to evaluate the policy, and the number of exceptions in force. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Alerts should be tied to use cases, not to raw counts. A use case names the actor, the pattern, and the response. For example, repeated denied privileged calls from one identity triggers an alert to the security team. A single denial does not. Tuning is normal; an alert that fires constantly will be ignored.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. This sounds heavy, but the work is small when it is part of the story. It becomes expensive only when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a new path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether the change alters logging or alerting. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures how well the organization performs this loop.

## Discussion Questions

1. Which asset does function authorization protect, and who is accountable for it?
2. Which assumption in the scenario would be hardest to verify in a real system?
3. What evidence would convince a reviewer that the control works today?
4. If the control were unavailable, would the system fail open or fail closed?
5. Which layer of defense would you add first with a small team, and why?

Related notes: [[17-API1-BOLA|API1]], [[19-API3-Broken-Object-Property-Level-Authorization|API3]], [[05-A01-2025-Broken-Access-Control|A01]].

## Key Terms

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. function authorization matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on function authorization.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for function authorization: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[17-API1-BOLA|API1]], [[19-API3-Broken-Object-Property-Level-Authorization|API3]], [[05-A01-2025-Broken-Access-Control|A01]].

## Common Mistakes

- Checking object ownership but forgetting the function check.
- Assuming an undocumented endpoint is safe.
- Copying an endpoint without copying its role check.
- Letting a role claim remain valid after revocation.
- Treating read methods as harmless when they expose admin data.

## Relationship to Other Notes

API5 maps to [[05-A01-2025-Broken-Access-Control|A01]] and sits beside [[17-API1-BOLA|API1]] and [[19-API3-Broken-Object-Property-Level-Authorization|API3]]. A complete authorization test covers all three levels.

## Summary

Function level authorization ensures only the right roles can invoke an endpoint. Use a central role map, deny by default, cover every method, check revocation, and test with multiple roles.

## References

- [OWASP API Security Top 10 2023: API5 Broken Function Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa5-broken-function-level-authorization/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025: A01 Broken Access Control](https://owasp.org/Top10/2025/A01_2025-Broken_Access_Control/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [CWE-862 Missing Authorization](https://cwe.mitre.org/data/definitions/862.html) — MITRE. Accessed 2026-11-27.
- [OWASP Application Security Verification Standard V4 Access Control](https://owasp.org/www-project-application-security-verification-standard/) — OWASP Foundation. Accessed 2026-11-27.
