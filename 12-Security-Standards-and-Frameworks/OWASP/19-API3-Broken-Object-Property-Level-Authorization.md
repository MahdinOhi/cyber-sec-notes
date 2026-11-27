---
title: API3 Broken Object Property Level Authorization
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - api-security
  - mass-assignment
  - data-exposure
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/
  - https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html
  - https://owasp.org/API-Security/editions/2019/en/0xa3-excessive-data-exposure/
---

# API3:2023 Broken Object Property Level Authorization

> [!info]+ Key idea
>
> Broken object property level authorization lets a caller read or change fields they should not. The 2023 category merges excessive data exposure and mass assignment because both come from the same root cause.

## Position and Description

API3 is the third risk in the OWASP API Security Top 10 2023. OWASP states that the category combines API3:2019 Excessive Data Exposure and API6:2019 Mass Assignment. It focuses on the root cause: lack of or improper authorization validation at the object property level. This leads to information exposure or manipulation by unauthorized parties.

In 2019 the two issues were separate. The 2023 edition merged them because both are failures to decide which fields a caller may see or set.

## Definition and Terminology

Excessive data exposure happens when an API returns more fields than the caller needs. A client may receive a password hash, an internal note, a social security number, or a hidden flag. The browser may hide the field, but the caller can inspect the response. Hiding data in the user interface is not a control.

Mass assignment happens when an application binds request fields directly to an object. If an attacker adds a field such as `is_admin` or `price`, the framework may set it. The developer never intended that field to be writable through the API.

Property level authorization asks a precise question. For each field of an object, may this caller read it, and may this caller write it? The answer may depend on the caller's role, ownership, and the object's state.

A data transfer object (DTO) is a structure that defines exactly which fields cross an API boundary. DTOs are a common control for this risk.

## Root Cause

The root cause is returning or binding whole objects instead of explicit field sets.

Developers often serialize a database model directly to a response. The model contains all columns, including internal ones. Adding a column automatically adds it to API responses. No one reviews the change because it looks like a schema change, not an API change.

The same pattern appears on input. A framework binds the request body to a model instance. Any field in the body becomes a field on the object. A write to a database then persists it.

A second cause is client-side filtering. A team may assume that because the user interface does not display a field, the field is safe to return. An API caller is not a browser.

A third cause is inconsistent role rules. A field may be readable by administrators and writable only by owners. If the rule is expressed once in the user interface and not in the API, the API fails.

## Attack Surface

- Response bodies that serialize internal models.
- GraphQL resolvers that expose all fields of a type.
- Update endpoints that accept arbitrary fields.
- Bulk import and export endpoints.
- Search endpoints that return full objects.
- Debug and admin endpoints that reveal extra fields.
- Websocket events that carry object snapshots.
- Client-side state that echoes server-side fields.

## Technical Mechanism

The diagram below shows the two halves of API3.

```mermaid
flowchart TD
  DB["Database model with all fields"] --> SER["Direct serialization"]
  SER --> RESP["Response with internal fields"]
  RESP --> LEAK["Excessive data exposure"]
  REQ["Request body with extra fields"] --> BIND["Direct model binding"]
  BIND --> SAVE["Persist attacker-chosen field"]
  SAVE --> ESC["Privilege or price change"]
  DTO["Explicit output DTO"] --> SAFE["Only allowed fields returned"]
  ALLOW["Explicit input allow-list"] --> SAFE2["Only allowed fields written"]
```

The upper path serializes everything and binds everything. The lower path uses an output data transfer object and an input allow-list.

## Vulnerable Local Example

The following Python script models a user object with internal fields and an unrestricted update.

Purpose: demonstrate excessive exposure and mass assignment locally. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
USERS = {
    "alice": {"name": "Alice", "role": "user", "password_hash": "synthetic-hash"}
}

def get_user(username):
    return USERS[username]

def update_user(username, changes):
    USERS[username].update(changes)

print(get_user("alice"))
update_user("alice", {"role": "admin", "password_hash": "chosen"})
print(get_user("alice"))
```

`get_user` returns the password hash. `update_user` lets the caller set any field, including role. An attacker can become an administrator.

Expected output format: two dictionaries showing the leaked hash and changed role. Security considerations: synthetic data only. Limitations: no HTTP layer or persistence. Testing method: run the script and confirm the role changed to admin.

## Secure Local Example

```python
PUBLIC_FIELDS = {"name"}
WRITABLE_FIELDS = {"name"}

def get_user(username):
    row = USERS.get(username)
    if row is None:
        return None
    return {k: v for k, v in row.items() if k in PUBLIC_FIELDS}

def update_user(username, changes):
    row = USERS.get(username)
    if row is None:
        raise KeyError("unknown user")
    for key in changes:
        if key not in WRITABLE_FIELDS:
            raise ValueError("field not writable")
    row.update({k: v for k, v in changes.items() if k in WRITABLE_FIELDS})
```

The output is filtered to public fields. The input is limited to writable fields. Role and password hash can only change through a separate, authorized flow.

Expected output format: a dictionary with only the name, and a ValueError when role is submitted. Testing method: attempt to set role and confirm rejection.

## Detection and Testing

Review every response model. Ask whether each field is needed by a legitimate client. Review every update handler. Ask whether each accepted field is intended to be writable through that endpoint.

Test with two roles. A normal user should not see internal fields and should not set privileged fields. An administrator may see more fields, but should still not set a password hash directly.

1. Inspect a local response for fields not shown in the interface.
2. Send an update body with an extra privileged field and confirm rejection.
3. Send an update with a nested object and confirm nested fields are checked.
4. Query a GraphQL endpoint for all fields and confirm sensitive types are blocked.
5. Confirm that adding a database column does not automatically expose it.
6. Confirm error messages do not echo hidden fields.

## Mitigation and Controls

- Define explicit output structures and never serialize internal models directly.
- Define explicit input allow-lists and reject unknown fields.
- Apply property-level authorization based on role, ownership, and state.
- Use separate endpoints for privileged changes such as role assignment.
- Do not rely on client-side hiding.
- Add automated tests that assert response shape.
- Review schema changes for API exposure side effects.

## Why This Risk Was Merged in 2023

The 2019 API list treated excessive data exposure and mass assignment as two separate risks. The 2023 team merged them after recognizing that both arise from the same decision: the application does not decide, per property, what a caller may see or change. Excessive data exposure is the read side of that decision. Mass assignment is the write side. A team that fixes one without the other leaves half the risk in place.

Consider a user profile object with ten fields. A public profile page needs three of them. An administrative page needs all ten. A naive implementation returns all ten to every caller and relies on the browser to hide seven. The same object is then bound on update, so a crafted request can set the seven hidden fields. One design mistake produces both weaknesses. The merged category directs the team to fix the field-level policy once.

The merge also changes reporting. A finding that an old report labeled API3:2019 Excessive Data Exposure and a finding labeled API6:2019 Mass Assignment both become API3:2023. A trend report must translate before comparing counts.

## Excessive Data Exposure in Detail

Excessive data exposure is not the same as broken access control. In API1 the attacker reaches an object they should not reach at all. In API3 the attacker reaches an object they are allowed to see, but receives fields they should not see. The distinction matters for testing. A test for API1 uses two users. A test for API3 uses one user and inspects the shape of the response.

Common sources of exposed fields include database models serialized directly, nested objects included for convenience, debug fields that were left in the model, and audit metadata such as creation timestamps and internal identifiers. A field is sensitive if its disclosure harms the user or the organization. Password hashes, security answers, internal notes, and personal identifiers are obvious examples. Less obvious examples include account balances in a shared view and feature flags that reveal product plans.

The correct control is an explicit output structure. Define the fields that each endpoint returns. Build the response from that definition instead of from the storage model. When a new column is added to the database, it should not appear in API responses until someone adds it to the output definition. This is a small amount of extra code that pays for itself in reviewability.

GraphQL deserves special attention. A resolver may return a full domain object, and the schema may expose every field. Field-level authorization must be applied in the resolver or through schema directives. A client can ask for any field the schema allows, so hiding a field in the example query does not protect it.

## Mass Assignment in Detail

Mass assignment happens when a framework maps request fields to object properties automatically. The convenience is real. A developer can write one line and have a dozen fields populated. The danger is that the request controls which fields are populated.

A typical attack adds a field that the user interface never sends. Examples include an administrator flag, a price, an owner identifier, a balance, a status, and a relation to another object. If the framework binds the field and the application persists the object, the attacker has changed a value that should be server-controlled.

Several defenses work together. An input allow-list names the fields an endpoint accepts. An output allow-list names the fields it returns. A separate, privileged endpoint handles sensitive changes such as role assignment. The data layer can reject writes to protected columns. Tests assert that an unexpected field is rejected rather than silently ignored.

Nested structures need the same treatment. A request may contain a nested object whose fields are bound recursively. A check that only examines top-level fields misses the nested ones. Reviewers should follow every level of the structure.

## Field-Level Authorization Rules

A field policy has three parts. The first part is visibility: may the caller read this field? The second is writability: may the caller set this field? The third is state: does the answer change after an action, such as an order moving from draft to paid?

Roles and ownership usually drive the answer. An owner may read a document's content. A member of the same team may read a summary. A stranger may read nothing. An administrator may read all fields but may not change a financial total. These rules should be expressed in one place, such as a policy table, and applied consistently.

State matters in business flows. A draft order may allow changing an address. A paid order may allow only a cancellation request. If the same endpoint accepts address changes in both states, the design has a property-level flaw that no amount of input validation fixes.

## CWEs and Verification Mapping

The relevant weaknesses include CWE-213 Exposure of Sensitive Information Due to Incompatible Policies, CWE-215 Insertion of Sensitive Information Into Debugging Code, CWE-359 Exposure of Private Personal Information, CWE-563 Assignment to Variable without Use, and CWE-915 Improperly Controlled Modification of Dynamically-Determined Object Attributes.

OWASP ASVS covers these concerns in V2 Authentication, V3 Session Management, V4 Access Control, and V5 Input Validation and Encoding. [[27-ASVS|ASVS]] gives the full requirement structure. [[28-WSTG|WSTG]] gives test cases for parameter manipulation and data exposure.

## Building a Response Shape Test

A response shape test is a small but powerful regression control. It defines the expected keys of a response and fails if a new key appears. When a developer adds a field to the database model, the test fails until someone consciously updates the expected shape. That forces a review decision.

The test should run for each role. An administrator may have a larger expected set than a normal user. A test that checks only the normal user misses administrative leakage, and a test that checks only the administrator misses normal-user leakage.

Write tests that assert both directions. Assert that allowed fields are present. Assert that forbidden fields are absent. A test that only checks presence does not catch an added sensitive field.

## Operational Considerations

Response shapes change over time. A mobile client may rely on a field that the web client does not need. Versioned endpoints can carry different shapes. The inventory in [[25-API9-Improper-Inventory-Management|API9]] helps track which clients use which fields.

Logging should not become a back door for the same data. A debug log that records full response bodies reintroduces the exposure in a different store. [[13-A09-2025-Security-Logging-and-Alerting-Failures|A09]] explains how to log safely.

Finally, documentation should list which fields are public. A consumer who knows the contract is less likely to depend on an internal field. Documentation is not a control, but it makes drift visible.

## A Worked Local Scenario

Imagine a local profile service that returns a database model directly and binds update bodies to the same model. A local profile endpoint returns a model with nine fields. The public view needs three. A tester reads the response and finds an internal note and a role field. The same endpoint accepts a patch body. The tester adds a role field set to administrator and observes that the value is persisted. No access control check fired, because the caller was authorized to update their own profile. The flaw is not the object; it is the field policy.

This scenario shows why the control must sit at the point where data crosses into the application. A control placed earlier in the chain does not help once the data has crossed. A control placed later cannot undo the action. The right position is the trust boundary, and the right form is a decision the server makes on every request.

A useful habit is to write the scenario down before writing code. Two paragraphs are enough. They force the team to name the asset, the actor, and the harm. They also give testers a concrete starting point. A threat model that stays abstract tends to produce generic controls; a threat model tied to a specific local flow produces checks that can be tested.

## Control Catalogue

The following controls form a practical catalogue. A team need not adopt every item at once, but each item should be considered and either implemented or explicitly deferred with an owner.

1. Explicit output structures Define the exact response keys for each endpoint and role instead of serializing storage models.
2. Explicit input allow-lists Accept only named fields and reject unknown fields with a clear error.
3. Privileged change endpoints Move role, price, and ownership changes into separate endpoints with their own authorization.
4. Nested field checks Apply the allow-list at every level of a nested request structure.
5. Response shape tests Assert that forbidden keys are absent for every role in automated tests.
6. Safe logging Exclude full response bodies from logs so exposure does not move into the log store.

Controls work best in layers. A gateway control stops volume. A handler control stops misuse. A data-layer control prevents a mistake in the handler from becoming a breach. A log and alert control makes the failure visible. No single layer is sufficient, because each layer can be misconfigured. This is the defense-in-depth principle applied to object property authorization.

## Verification Checklist

Run the following checks in the local lab. Record the result and the command or request used. Evidence matters more than a verbal claim that a control exists.

1. Read a response as a normal user and list every key
2. Compare the keys with the published contract
3. Add an unexpected field to an update and confirm rejection
4. Repeat the update with a nested object
5. Check the same endpoint as an administrator
6. Confirm a new database column does not appear until added to the output definition

Each check should have a pass criterion defined before it runs. A vague criterion such as "looks safe" produces inconsistent results. A precise criterion such as "response contains no field named role" can be automated. Where a check cannot be automated, state who performs it and how often.

Repeat the checks after any change to the affected code or configuration. Regression is common. A control that worked at release can be removed by a refactor that seems unrelated.

## Common Failure Modes

The following failure modes appear repeatedly in reviews.

- Returning a whole model because it is quick
- Trusting the browser to hide fields
- Checking only top-level field names
- Allowing a client to set a role
- Logging full responses for debugging

Each failure mode has a process cause as well as a technical one. A field is exposed because no one defined an output contract. A limit is missing because no one wrote a misuse case. A check is skipped because a route was copied. The corresponding fixes are documentation, design review, and reusable components. Teams that fix only the code tend to see the same finding again in a different endpoint.

## Operating the Control

A control needs an owner and a review cycle. Assign the owner by component rather than by person where possible, so the responsibility survives staff changes. Review the control when the component changes and on a fixed schedule otherwise.

Monitor the control's behavior. Count how often it denies a request, how often it is bypassed, and how often it produces a false positive. A control that never denies anything may not be working. A control that denies everything may be broken in a different way. Both extremes deserve investigation.

Document exceptions. An exception is a deliberate decision to allow a request that the control would normally reject. It should name the reason, the scope, the owner, and an expiry date. An exception without an expiry is a permanent hole.

## Audit Questions

An auditor or reviewer can ask the following questions. They are answerable with evidence produced by a normal workflow.

1. Where is the policy for object property authorization defined, and who approves changes to it?
2. How is the policy applied to every relevant request path?
3. What evidence shows that the control worked on the most recent release?
4. How are exceptions recorded and reviewed?
5. What happens when the control fails or is unavailable?
6. How are denials logged and turned into alerts?
7. When was the last test with an adversarial case, and what did it find?

Related notes: [[17-API1-BOLA|API1]], [[21-API5-Broken-Function-Level-Authorization|API5]], [[05-A01-2025-Broken-Access-Control|A01]].

## Background and Evolution

Understanding object property authorization is easier when we see how the risk entered the current guidance. Earlier versions of the Top 10 lists described symptoms. A scanner reported an exposed field, an oversized request, or an unexpected admin path. The teams that fixed only the symptom saw the finding return in a different place. The current categories describe root causes so that a fix applies across the whole application.

The change matters for reporting. A finding is no longer just a line item in a scan result. It is evidence that a decision was missing at a trust boundary. That shifts the remedy from a patch to a requirement, a design rule, or a reusable component. It also shifts ownership from the person who wrote the failing line to the team that owns the boundary.

The OWASP resources work together here. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places the decision in requirements and design. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds the boundary. [[27-ASVS|ASVS]] states the verification requirement. [[28-WSTG|WSTG]] gives the test procedure. [[29-Cheat-Sheet-Series|Cheat sheets]] show an implementation pattern. A note about object property authorization is therefore one view of a larger program, not a standalone checklist.

## Detailed Walkthrough

Work through the scenario slowly. a local profile service that returns a database model directly and binds update bodies to the same model A local profile endpoint returns a model with nine fields. The public view needs three. A tester reads the response and finds an internal note and a role field. The same endpoint accepts a patch body. The tester adds a role field set to administrator and observes that the value is persisted. No access control check fired, because the caller was authorized to update their own profile. The flaw is not the object; it is the field policy.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes assumptions. The second identifies untrusted input. The third finds the control point. The fourth connects the technical flaw to evidence an auditor can examine.

Now trace the secure path. The server receives a request and establishes identity from a trusted mechanism. It loads the relevant policy from a central source. It applies the policy to the action, the object, and the fields. It performs the operation with bounded resources. It writes an event that records the decision. Each of these steps is testable. A design that omits one of them has a gap that no amount of code quality closes.

Notice that the identity check alone is not enough. A valid identity answers who is calling. It does not answer what the caller may do, which fields the caller may see, how much the caller may consume, or whether the flow may be automated. Those are separate decisions. Treating them as one decision is the most common design error in this area.

## Test Matrix by Actor

A test matrix makes coverage visible. Build rows for each actor and columns for each decision. Actors include an anonymous caller, a normal user, a user from another tenant, a privileged user, and a machine client. Decisions include identity, function, object, property, resource, and behavior.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged function checks. The other tenant row should fail object and property checks even when identity and function pass. The privileged row should pass function checks but still respect object and property rules where policy requires it. The machine client row should be limited by scope and quota.

Fill the matrix with expected results before running tests. An expected result written after the test tends to match whatever the application did. Record the actual request and response for each cell. Keep the matrix in version control beside the code so a reviewer can see which combinations were considered.

## Metrics and Monitoring

A control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful, but it must be interpreted carefully. A high ratio may mean a strong control or a broken client.

For object property authorization, useful metrics include the number of policy decisions per request, the number of denied requests by reason, the time taken to evaluate the policy, and the number of exceptions in force. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Alerts should be tied to use cases, not to raw counts. A use case names the actor, the pattern, and the response. For example, repeated denied privileged calls from one identity triggers an alert to the security team. A single denial does not. Tuning is normal; an alert that fires constantly will be ignored.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. This sounds heavy, but the work is small when it is part of the story. It becomes expensive only when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a new path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether the change alters logging or alerting. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures how well the organization performs this loop.

## Discussion Questions

1. Which asset does object property authorization protect, and who is accountable for it?
2. Which assumption in the scenario would be hardest to verify in a real system?
3. What evidence would convince a reviewer that the control works today?
4. If the control were unavailable, would the system fail open or fail closed?
5. Which layer of defense would you add first with a small team, and why?

Related notes: [[17-API1-BOLA|API1]], [[21-API5-Broken-Function-Level-Authorization|API5]], [[05-A01-2025-Broken-Access-Control|A01]].

## Key Terms

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. object property authorization matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on object property authorization.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for object property authorization: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[17-API1-BOLA|API1]], [[21-API5-Broken-Function-Level-Authorization|API5]], [[05-A01-2025-Broken-Access-Control|A01]].

## Common Mistakes

- Returning a whole object because it is convenient.
- Assuming the browser hides fields from an attacker.
- Binding request bodies directly to database models.
- Checking only top-level fields in nested structures.
- Forgetting GraphQL field-level access control.

## Relationship to Other Notes

API3 maps to [[05-A01-2025-Broken-Access-Control|A01]] in the web list and to [[12-A08-2025-Software-or-Data-Integrity-Failures|A08]] for mass assignment through object attributes. It depends on [[17-API1-BOLA|API1]] being fixed first, because property checks are meaningless if an attacker can reach any object.

## Summary

API3 covers what a caller may read and write at the field level. The fix is explicit output structures, explicit input allow-lists, and property-level authorization rules tested with multiple roles.

## References

- [OWASP API Security Top 10 2023: API3 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP API Security Top 10 2019: Excessive Data Exposure](https://owasp.org/API-Security/editions/2019/en/0xa3-excessive-data-exposure/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP API Security Top 10 2019: Mass Assignment](https://owasp.org/API-Security/editions/2019/en/0xa6-mass-assignment/) — OWASP API Security Project. Accessed 2026-11-27.
- [CWE-915 Improperly Controlled Modification of Dynamically-Determined Object Attributes](https://cwe.mitre.org/data/definitions/915.html) — MITRE. Accessed 2026-11-27.
