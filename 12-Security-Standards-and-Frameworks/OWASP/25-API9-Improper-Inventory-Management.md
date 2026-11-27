---
title: API9 Improper Inventory Management
module: Security Standards and Frameworks
category: OWASP
difficulty: Intermediate
tags:
  - owasp
  - api-security
  - inventory
  - versioning
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/
  - https://owasp.org/API-Security/editions/2019/en/0xa9-improper-assets-management/
  - https://owasp.org/www-project-dependency-track/
---

# API9:2023 Improper Inventory Management

> [!info]+ Key idea
>
> Improper inventory management means an organization does not know which API hosts and versions it has deployed. Old versions, debug endpoints, and undocumented routes remain reachable and unpatched.

## Position and Description

API9 is the ninth risk in the OWASP API Security Top 10 2023. OWASP states that APIs tend to expose more endpoints than traditional web applications, making proper and updated documentation highly important. A proper inventory of hosts and deployed API versions is also important to mitigate issues such as deprecated API versions and exposed debug endpoints.

The 2019 edition called this risk Improper Assets Management. The 2023 name emphasizes inventory.

## Definition

An API inventory is a record of every API the organization exposes. It includes hosts, environments, versions, endpoints, owners, data classification, and authentication requirements.

Improper inventory management occurs when this record is missing, incomplete, or stale. The organization cannot answer basic questions. Which APIs are public? Which version is in production? Which endpoints handle sensitive data? Who owns an old version? Which services are deprecated but still running?

A related concept is the attack surface. An undocumented endpoint is part of the attack surface whether or not anyone remembers it.

## Root Cause

The root cause is treating documentation as a one-time project artifact.

APIs change quickly. A new version is deployed, but the old one is kept for compatibility. A partner API is added by one team and never registered centrally. A staging environment is exposed for a demonstration. A debug endpoint is added during development and never removed. Over time the deployed surface drifts away from the documented surface.

A second cause is decentralized ownership. In a large organization, many teams publish APIs. Without a central inventory, no one has a complete picture.

A third cause is ignoring the lifecycle. Deprecated versions need a retirement plan. An API that is no longer maintained still receives requests and still holds data. If it is not patched, it becomes the weakest path into the system.

## Attack Surface

- Current and previous API versions.
- Development, staging, and test environments exposed publicly.
- Debug and administration endpoints.
- Undocumented routes and internal services reachable from the internet.
- Beta and feature-flag endpoints.
- Partner and legacy integrations.
- Shadow APIs created without central registration.
- Old host names and subdomains.

## Technical Mechanism

The diagram below shows how deployed APIs diverge from documentation.

```mermaid
flowchart TD
  DOC["Official API catalog"] --> V1["Version 2 documented"]
  DEPLOY["Actual deployments"] --> V2["Version 2 current"]
  DEPLOY --> V3["Version 1 still running"]
  DEPLOY --> V4["Staging exposed"]
  DEPLOY --> V5["Debug endpoint enabled"]
  GAP["Inventory reconciliation"] --> DEPLOY
  GAP --> DOC
  RISK["Unpatched old version"] --> V3
  RISK2["Weak auth on staging"] --> V4
```

The catalog knows only the current version. Deployments include an old version, an exposed staging environment, and a debug endpoint. Reconciliation compares the two sets.

## A Local Inventory Example

Purpose: keep a small local API inventory and find gaps. Prerequisites: Python 3.8. Dependencies: none. Code validation: `NOT_TESTED` unless run locally.

```python
import json
from pathlib import Path

INV = Path("api_inventory.json")

SAMPLE = [
    {"host": "api.local.test", "version": "v2", "env": "prod", "auth": "oauth2"},
    {"host": "api.local.test", "version": "v1", "env": "prod", "auth": "none"}
]

def load():
    if not INV.exists():
        INV.write_text(json.dumps(SAMPLE, indent=2), encoding="utf-8")
    return json.loads(INV.read_text(encoding="utf-8"))

for item in load():
    if item["auth"] == "none" or item["env"] != "prod":
        print("REVIEW", item["host"], item["version"], item["env"])
```

The script flags records with no authentication and non-production environments. Expected output format: one REVIEW line for the old unauthenticated version. Limitations: the sample is synthetic and the script does not discover endpoints automatically. Testing method: run twice and confirm stable output.

## Detection and Testing

Detection compares what is deployed with what is documented.

1. Enumerate local subdomains and hosts in a lab environment.
2. Compare deployed routes with the official catalog.
3. Check each environment for authentication requirements.
4. Identify deprecated versions still accepting requests.
5. Look for debug and documentation endpoints.
6. Confirm that each API has an owner.
7. Confirm that deprecated versions have a retirement date.

Automated discovery helps, but it cannot determine ownership or data sensitivity. A manual review is still needed.

## Mitigation and Controls

- Maintain a central inventory of all APIs, versions, hosts, environments, and owners.
- Require registration before an API is deployed.
- Document authentication, data classification, and rate limits.
- Retire deprecated versions on a defined schedule.
- Restrict non-production environments to authorized networks.
- Remove debug endpoints from production builds.
- Monitor for new hosts and routes.
- Reconcile the inventory regularly.

## A Worked Local Scenario

Imagine an organization with a documented version two API and several forgotten deployments. A local catalog lists version two of an API. A tester finds version one still running on the same host with no authentication. A staging deployment is reachable from the internet. A debug route responds with configuration data. The organization cannot answer who owns these endpoints or when they were deployed. The documented surface is only a fraction of the real surface.

This scenario shows why the control must sit at the point where data crosses into the application. A control placed earlier in the chain does not help once the data has crossed. A control placed later cannot undo the action. The right position is the trust boundary, and the right form is a decision the server makes on every request.

A useful habit is to write the scenario down before writing code. Two paragraphs are enough. They force the team to name the asset, the actor, and the harm. They also give testers a concrete starting point. A threat model that stays abstract tends to produce generic controls; a threat model tied to a specific local flow produces checks that can be tested.

## Control Catalogue

The following controls form a practical catalogue. A team need not adopt every item at once, but each item should be considered and either implemented or explicitly deferred with an owner.

1. Central inventory Record every host, version, environment, owner, and authentication method.
2. Registration gate Require an inventory entry before a deployment is allowed.
3. Lifecycle policy Set retirement dates for deprecated versions and enforce them.
4. Environment isolation Restrict non-production deployments to authorized networks.
5. Debug removal Exclude debug endpoints from production builds.
6. Continuous reconciliation Compare discovered hosts with the catalog on a schedule.

Controls work best in layers. A gateway control stops volume. A handler control stops misuse. A data-layer control prevents a mistake in the handler from becoming a breach. A log and alert control makes the failure visible. No single layer is sufficient, because each layer can be misconfigured. This is the defense-in-depth principle applied to API inventory.

## Verification Checklist

Run the following checks in the local lab. Record the result and the command or request used. Evidence matters more than a verbal claim that a control exists.

1. Enumerate local hosts
2. Compare routes with the catalog
3. Check authentication for each environment
4. Identify deprecated versions
5. Look for debug routes
6. Confirm every API has an owner
7. Confirm retirement dates

Each check should have a pass criterion defined before it runs. A vague criterion such as "looks safe" produces inconsistent results. A precise criterion such as "response contains no field named role" can be automated. Where a check cannot be automated, state who performs it and how often.

Repeat the checks after any change to the affected code or configuration. Regression is common. A control that worked at release can be removed by a refactor that seems unrelated.

## Common Failure Modes

The following failure modes appear repeatedly in reviews.

- Documenting only the current version
- Leaving staging exposed
- Keeping old versions indefinitely
- Assuming documentation reflects reality
- Ignoring feature-flag routes

Each failure mode has a process cause as well as a technical one. A field is exposed because no one defined an output contract. A limit is missing because no one wrote a misuse case. A check is skipped because a route was copied. The corresponding fixes are documentation, design review, and reusable components. Teams that fix only the code tend to see the same finding again in a different endpoint.

## Operating the Control

A control needs an owner and a review cycle. Assign the owner by component rather than by person where possible, so the responsibility survives staff changes. Review the control when the component changes and on a fixed schedule otherwise.

Monitor the control's behavior. Count how often it denies a request, how often it is bypassed, and how often it produces a false positive. A control that never denies anything may not be working. A control that denies everything may be broken in a different way. Both extremes deserve investigation.

Document exceptions. An exception is a deliberate decision to allow a request that the control would normally reject. It should name the reason, the scope, the owner, and an expiry date. An exception without an expiry is a permanent hole.

## Audit Questions

An auditor or reviewer can ask the following questions. They are answerable with evidence produced by a normal workflow.

1. Where is the policy for API inventory defined, and who approves changes to it?
2. How is the policy applied to every relevant request path?
3. What evidence shows that the control worked on the most recent release?
4. How are exceptions recorded and reviewed?
5. What happens when the control fails or is unavailable?
6. How are denials logged and turned into alerts?
7. When was the last test with an adversarial case, and what did it find?

Related notes: [[06-A02-2025-Security-Misconfiguration|A02]], [[07-A03-2025-Software-Supply-Chain-Failures|A03]].

## Background and Evolution

Understanding API inventory is easier when we see how the risk entered the current guidance. Earlier versions of the Top 10 lists described symptoms. A scanner reported an exposed field, an oversized request, or an unexpected admin path. The teams that fixed only the symptom saw the finding return in a different place. The current categories describe root causes so that a fix applies across the whole application.

The change matters for reporting. A finding is no longer just a line item in a scan result. It is evidence that a decision was missing at a trust boundary. That shifts the remedy from a patch to a requirement, a design rule, or a reusable component. It also shifts ownership from the person who wrote the failing line to the team that owns the boundary.

The OWASP resources work together here. [[02-Secure-Development-Lifecycle|The secure development lifecycle]] places the decision in requirements and design. [[03-Threat-Modeling-with-OWASP|Threat modeling]] finds the boundary. [[27-ASVS|ASVS]] states the verification requirement. [[28-WSTG|WSTG]] gives the test procedure. [[29-Cheat-Sheet-Series|Cheat sheets]] show an implementation pattern. A note about API inventory is therefore one view of a larger program, not a standalone checklist.

## Detailed Walkthrough

Work through the scenario slowly. an organization with a documented version two API and several forgotten deployments A local catalog lists version two of an API. A tester finds version one still running on the same host with no authentication. A staging deployment is reachable from the internet. A debug route responds with configuration data. The organization cannot answer who owns these endpoints or when they were deployed. The documented surface is only a fraction of the real surface.

Ask four questions at each step. What does the application assume? What does the caller control? Which component makes the decision? What record exists after the decision? The first question exposes assumptions. The second identifies untrusted input. The third finds the control point. The fourth connects the technical flaw to evidence an auditor can examine.

Now trace the secure path. The server receives a request and establishes identity from a trusted mechanism. It loads the relevant policy from a central source. It applies the policy to the action, the object, and the fields. It performs the operation with bounded resources. It writes an event that records the decision. Each of these steps is testable. A design that omits one of them has a gap that no amount of code quality closes.

Notice that the identity check alone is not enough. A valid identity answers who is calling. It does not answer what the caller may do, which fields the caller may see, how much the caller may consume, or whether the flow may be automated. Those are separate decisions. Treating them as one decision is the most common design error in this area.

## Test Matrix by Actor

A test matrix makes coverage visible. Build rows for each actor and columns for each decision. Actors include an anonymous caller, a normal user, a user from another tenant, a privileged user, and a machine client. Decisions include identity, function, object, property, resource, and behavior.

The anonymous row should fail every decision except those explicitly public. The normal user row should pass identity and their own object checks but fail privileged function checks. The other tenant row should fail object and property checks even when identity and function pass. The privileged row should pass function checks but still respect object and property rules where policy requires it. The machine client row should be limited by scope and quota.

Fill the matrix with expected results before running tests. An expected result written after the test tends to match whatever the application did. Record the actual request and response for each cell. Keep the matrix in version control beside the code so a reviewer can see which combinations were considered.

## Metrics and Monitoring

A control produces signals. Denials show that a boundary is active. Repeated denials from one identity show an attack or a misconfiguration. The ratio of denials to allowed requests is useful, but it must be interpreted carefully. A high ratio may mean a strong control or a broken client.

For API inventory, useful metrics include the number of policy decisions per request, the number of denied requests by reason, the time taken to evaluate the policy, and the number of exceptions in force. A sudden change in any of them deserves review. A policy that stops being evaluated is a silent failure.

Alerts should be tied to use cases, not to raw counts. A use case names the actor, the pattern, and the response. For example, repeated denied privileged calls from one identity triggers an alert to the security team. A single denial does not. Tuning is normal; an alert that fires constantly will be ignored.

## Integration with the Secure Lifecycle

Put the control into the definition of done. A story that changes a trust boundary must update the policy, the threat model, the test matrix, and the documentation. This sounds heavy, but the work is small when it is part of the story. It becomes expensive only when deferred to a release review.

Code review should use the matrix as a checklist. A reviewer asks whether the change adds a new path that the matrix does not cover. A tester asks whether an existing row still produces the expected result. An operator asks whether the change alters logging or alerting. Three short questions catch most regressions.

Incident review closes the loop. If an incident shows that a decision was missing, the fix belongs in the policy and the matrix, not only in the offending handler. Otherwise the same gap appears in the next feature. [[30-SAMM|SAMM]] measures how well the organization performs this loop.

## Discussion Questions

1. Which asset does API inventory protect, and who is accountable for it?
2. Which assumption in the scenario would be hardest to verify in a real system?
3. What evidence would convince a reviewer that the control works today?
4. If the control were unavailable, would the system fail open or fail closed?
5. Which layer of defense would you add first with a small team, and why?

Related notes: [[06-A02-2025-Security-Misconfiguration|A02]], [[07-A03-2025-Software-Supply-Chain-Failures|A03]].

## Key Terms

The following terms appear throughout this note and the related OWASP material.

A trust boundary is a point where data passes from one security domain to another. API inventory matters most at these points.

A control is a safeguard that prevents, detects, or responds to a threat. A preventive control stops an action. A detective control records or alerts. A corrective control restores state. A complete design uses all three.

A policy is a rule that a system enforces. A requirement is a statement that a policy must exist. A test is a procedure that checks the policy. Confusing these three leads to documents that describe goals without enforcement.

A finding is evidence that a policy was missing or ineffective. A vulnerability is a weakness that can be exploited. Not every finding is a vulnerability, and not every vulnerability has been found.

Residual risk is what remains after controls are applied. It should be accepted explicitly by an owner, not ignored.

## Common Misconceptions

Several misconceptions slow down work on API inventory.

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

Security work rewards clarity more than complexity. A small control that everyone understands and tests will outperform a sophisticated control that no one can explain. The notes in this domain aim to give you that clarity for API inventory: a definition, a root cause, a testable control, and evidence that the control works.

Continue with [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] and [[16-OWASP-API-Security-Top-10-2023-Overview|the API overview]] to place this topic in the larger map. Use [[27-ASVS|ASVS]] when you need formal verification requirements and [[28-WSTG|WSTG]] when you need test steps.

Related notes: [[06-A02-2025-Security-Misconfiguration|A02]], [[07-A03-2025-Software-Supply-Chain-Failures|A03]].

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, API inventory is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of API inventory commonly produce the following observations.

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

Related notes: [[06-A02-2025-Security-Misconfiguration|A02]], [[07-A03-2025-Software-Supply-Chain-Failures|A03]].

## Common Mistakes

- Documenting only the current version.
- Leaving staging exposed for convenience.
- Keeping old versions indefinitely.
- Assuming documentation reflects reality.
- Ignoring endpoints created by feature flags.

## Relationship to Other Notes

API9 maps to [[06-A02-2025-Security-Misconfiguration|A02]] through exposed environments and to [[07-A03-2025-Software-Supply-Chain-Failures|A03]] through unmaintained components. It connects to [[04-OWASP-Top-10-2025-Overview|the Top 10 overview]] because retired versions often carry older weaknesses.

## Summary

You cannot secure APIs you do not know exist. Maintain a central inventory, register every API, retire old versions, restrict non-production environments, and reconcile regularly.

## References

- [OWASP API Security Top 10 2023: API9 Improper Inventory Management](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP API Security Top 10 2019: Improper Assets Management](https://owasp.org/API-Security/editions/2019/en/0xa9-improper-assets-management/) — OWASP API Security Project. Accessed 2026-11-27.
- [OWASP Dependency-Track](https://owasp.org/www-project-dependency-track/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Top 10 2025: A02 Security Misconfiguration](https://owasp.org/Top10/2025/A02_2025-Security_Misconfiguration/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP Foundation. Accessed 2026-11-27.
