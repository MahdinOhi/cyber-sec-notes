---
title: ABAC Policy Examples
module: Identity and Access Management
category: Implementation
difficulty: Intermediate
tags:
  - identity-and-access-management
  - abac
  - policy
  - xacml
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
---

# ABAC Policy Examples

> [!info]+ Key idea
>
> Complete policy examples show how targets, rules, conditions, effects, and combining algorithms work together. Each example below uses synthetic data and is written in a simplified JSON form for learning, not as executable XACML.

> [!note]+ Purpose
> >
> The examples illustrate decision structure. A production system would use a policy engine and validate policies against its own schema. XACML syntax is introduced in [[16-XACML-Concepts]].

## Introduction

Short policy fragments are easy to read but can hide interactions. This note presents complete synthetic policies and walks through decisions for each. The goal is to make the behaviour concrete: which requests match the target, which rules fire, and how the combining algorithm resolves them.

Each example follows the same structure. A target selects the requests the policy governs. Rules define permit and deny conditions. A combining algorithm resolves multiple results. A final default denies anything the policy does not explicitly permit.

Use the examples as templates for thinking, not as copyable production policy. A real deployment must validate attribute names against a registry, test every condition, and confirm that enforcement points understand any obligations.

## Example One: Departmental Record Access

A synthetic healthcare policy allows clinical staff to read patient records in their own department during working hours. It denies access to restricted records and to inactive staff.

```json
{
  "policy_id": "clinical-record-read",
  "target": {
    "action": "read",
    "object_type": "patient_record"
  },
  "rule_combining_algorithm": "deny-overrides",
  "rules": [
    {
      "id": "active-same-department-hours",
      "effect": "permit",
      "condition": {
        "all_of": [
          "subject.status == active",
          "subject.role contains clinician",
          "subject.department == object.department",
          "environment.hour >= 8",
          "environment.hour < 18"
        ]
      }
    },
    {
      "id": "restricted-record",
      "effect": "deny",
      "condition": "object.restricted == true"
    },
    {
      "id": "inactive-subject",
      "effect": "deny",
      "condition": "subject.status != active"
    }
  ],
  "default": "deny"
}
```

Walk through three requests. A clinician in cardiology reading a cardiology record at midday matches the permit rule; neither deny rule fires, so the decision is Permit. The same clinician reading a restricted cardiology record matches both the permit rule and the restricted deny rule; deny-overrides produces Deny. A request at 20:00 fails a condition in the permit rule; no rule produces Permit, so the default denies.

Notice that the inactive-subject deny rule is technically redundant because the permit rule requires active status. Keeping it is deliberate. It makes the prohibition explicit and survives a future edit that might relax the permit rule.

## Example Two: Financial Approval Threshold

A synthetic finance policy allows an analyst to approve payments below a threshold and requires a manager role above it.

```json
{
  "policy_id": "payment-approval",
  "target": {
    "action": "approve",
    "object_type": "payment"
  },
  "rule_combining_algorithm": "deny-overrides",
  "rules": [
    {
      "id": "analyst-small-payment",
      "effect": "permit",
      "condition": {
        "all_of": [
          "subject.role contains analyst",
          "object.amount <= 1000",
          "subject.id != object.creator_id"
        ]
      }
    },
    {
      "id": "manager-large-payment",
      "effect": "permit",
      "condition": {
        "all_of": [
          "subject.role contains manager",
          "subject.id != object.creator_id"
        ]
      }
    },
    {
      "id": "self-approval",
      "effect": "deny",
      "condition": "subject.id == object.creator_id"
    }
  ],
  "default": "deny"
}
```

The third condition in both permit rules and the explicit deny rule enforce separation of duties. A user who created a payment cannot approve it, regardless of role or amount. Under deny-overrides, the self-approval deny wins even if a permit rule also matches.

A payment of 800 created by another user is permitted for an analyst. A payment of 5000 is denied for an analyst because the first rule fails and the second requires a manager. The manager may approve any amount except their own.

## Example Three: Export Control

A synthetic policy restricts exports of financial reports. It permits export to an internal store from a managed corporate device with strong authentication, and denies external email destinations and high risk.

```json
{
  "policy_id": "financial-export",
  "target": {
    "action": "export",
    "object_type": "financial_report"
  },
  "rule_combining_algorithm": "deny-overrides",
  "rules": [
    {
      "id": "controlled-export",
      "effect": "permit",
      "condition": {
        "all_of": [
          "subject.role contains analyst",
          "environment.network == corporate",
          "environment.device_managed == true",
          "environment.authentication_strength == mfa",
          "action.destination == internal_store",
          "action.record_count <= 1000"
        ]
      }
    },
    {
      "id": "external-destination",
      "effect": "deny",
      "condition": "action.destination != internal_store"
    },
    {
      "id": "high-risk",
      "effect": "deny",
      "condition": "environment.risk_score > 70"
    }
  ],
  "obligations": [
    { "id": "log-export", "action": "write_detailed_audit_record" }
  ],
  "default": "deny"
}
```

The external-destination deny is broad by design. It ensures that a future permit rule cannot accidentally allow exports to email or personal storage. The obligation requires a detailed audit record. The enforcement point must understand and discharge that obligation or deny the request.

A request from a managed corporate device with multi-factor authentication exporting five hundred records to the internal store and with a risk score of 20 is permitted. The same request to external email is denied. A request with a risk score of 85 is denied.

## Example Four: Multi-Tenant Boundary

A synthetic policy enforces tenant separation as a condition in addition to tenant-scoped roles.

```json
{
  "policy_id": "tenant-resource-access",
  "target": {
    "action": "read",
    "object_type": "project_record"
  },
  "rule_combining_algorithm": "deny-overrides",
  "rules": [
    {
      "id": "same-tenant",
      "effect": "permit",
      "condition": {
        "all_of": [
          "subject.tenant_id == object.tenant_id",
          "subject.tenant_id == environment.tenant_id",
          "subject.status == active"
        ]
      }
    },
    {
      "id": "cross-tenant",
      "effect": "deny",
      "condition": "subject.tenant_id != object.tenant_id"
    }
  ],
  "default": "deny"
}
```

Three tenant values must agree. The subject belongs to a tenant, the object belongs to a tenant, and the request is being processed in a tenant context. A mismatch anywhere denies. This defence in depth is described in [[32-Multi-Tenant-Access-Checks]].

## Testing the Examples

Each example should be accompanied by a decision table. A decision table lists a set of synthetic contexts and the expected result. The table below shows a small set for the clinical record policy.

| Case | Status | Role | Department match | Restricted | Hour | Expected |
|---|---|---|---|---|---|---|
| 1 | active | clinician | yes | no | 11 | Permit |
| 2 | active | clinician | yes | yes | 11 | Deny |
| 3 | active | clinician | no | no | 11 | Deny |
| 4 | active | clinician | yes | no | 20 | Deny |
| 5 | inactive | clinician | yes | no | 11 | Deny |
| 6 | active | auditor | yes | no | 11 | Deny |

Six cases cover the main paths. A full suite adds missing attributes and malformed values. [[31-Authorization-Unit-Tests]] explains how to automate these checks.

## Common Patterns

Several patterns recur across the examples.

An explicit deny rule for a high-risk case is more durable than relying on the absence of a permit. It survives future edits that add new permit rules.

A subject status check should appear in every policy. Terminated accounts must not pass on other attributes.

Separation rules belong in policies as explicit deny conditions when the decision depends on relationships between subject and object, such as creator and approver.

Environment conditions should be verified by trusted components. A policy cannot fix a fabricated attribute.

Deny-overrides is the default algorithm in all four examples because each contains prohibitions that must win.

## Summary

> [!important]+ Key points to remember
> >
> Complete policies combine a target, permit and deny rules, a combining algorithm, and a default deny. Use explicit deny rules for high-risk cases. Check subject status everywhere. Pair every example with a decision table and test missing attributes.

## Related Notes

- [[15-Policy-Rule-and-Condition]] — the building blocks.
- [[20-Deny-Overrides-and-Permit-Overrides]] — why deny-overrides is used here.
- [[21-Default-Deny]] — the final default.
- [[30-Python-Policy-Evaluator]] — evaluating rules in code.

## Extending the Examples

The four examples in this note can be extended to cover more requirements. Each extension should add a condition and a corresponding test case. The discipline of adding a test with every condition prevents accidental weakening of the policy.

The clinical record policy can gain a condition that requires the subject to be assigned to the patient's care team. This adds a relationship between subject and object that neither department nor classification captures. The test table gains a case where departments match but the care team does not.

The payment approval policy can gain a threshold based on the subject's approval level rather than a fixed amount. This moves the limit from the object to the subject. The test table gains a case where two subjects with different levels approve the same payment, one permitted and one denied.

The export policy can gain an obligation requiring a copy of the export manifest to be stored. Confirm that every enforcement point understands the obligation before enabling it. A policy with an obligation that an enforcement point ignores is not enforced as written.

The tenant policy can gain a condition that the request's tenant matches the session tenant as well as the object tenant. This closes a gap where a subject and object belong to the same tenant but the request is processed in another tenant's context.

## Building a Test Harness

Create a single function that takes a policy and a context and returns the decision. Then write a table of cases with a name, a context, and an expected result. Run the table in a loop and report failures with the case name. This harness is small, but it provides strong regression protection.

Store the harness next to the policies in version control. When a policy is edited, run the harness. When a new case is discovered in an incident, add it to the table before changing the policy. The table then becomes the specification of intended behaviour.

## Reviewing the Examples with an Auditor

An auditor does not need to read policy syntax. Show the decision table and explain the cases in plain language. Show the explicit deny rules and the combining algorithm. Show a decision log entry that demonstrates a deny winning over a permit. This evidence is more persuasive than a policy document alone.

Also show the attribute registry entries for every attribute the policy reads. The auditor will ask where values come from and who can change them. A policy is only as trustworthy as its data, and an audit should cover both.


## Extending the Examples

The four examples in this note can be extended to cover more requirements. Each extension should add a condition and a corresponding test case. The discipline of adding a test with every condition prevents accidental weakening of the policy.

The clinical record policy can gain a condition that requires the subject to be assigned to the patient's care team. This adds a relationship between subject and object that neither department nor classification captures. The test table gains a case where departments match but the care team does not.

The payment approval policy can gain a threshold based on the subject's approval level rather than a fixed amount. This moves the limit from the object to the subject. The test table gains a case where two subjects with different levels approve the same payment, one permitted and one denied.

The export policy can gain an obligation requiring a copy of the export manifest to be stored. Confirm that every enforcement point understands the obligation before enabling it. A policy with an obligation that an enforcement point ignores is not enforced as written.

The tenant policy can gain a condition that the request's tenant matches the session tenant as well as the object tenant. This closes a gap where a subject and object belong to the same tenant but the request is processed in another tenant's context.

## Building a Test Harness

Create a single function that takes a policy and a context and returns the decision. Then write a table of cases with a name, a context, and an expected result. Run the table in a loop and report failures with the case name. This harness is small, but it provides strong regression protection.

Store the harness next to the policies in version control. When a policy is edited, run the harness. When a new case is discovered in an incident, add it to the table before changing the policy. The table then becomes the specification of intended behaviour.

## Reviewing the Examples with an Auditor

An auditor does not need to read policy syntax. Show the decision table and explain the cases in plain language. Show the explicit deny rules and the combining algorithm. Show a decision log entry that demonstrates a deny winning over a permit. This evidence is more persuasive than a policy document alone.

Also show the attribute registry entries for every attribute the policy reads. The auditor will ask where values come from and who can change them. A policy is only as trustworthy as its data, and an audit should cover both.


## Extending the Examples

The four examples in this note can be extended to cover more requirements. Each extension should add a condition and a corresponding test case. The discipline of adding a test with every condition prevents accidental weakening of the policy.

The clinical record policy can gain a condition that requires the subject to be assigned to the patient's care team. This adds a relationship between subject and object that neither department nor classification captures. The test table gains a case where departments match but the care team does not.

The payment approval policy can gain a threshold based on the subject's approval level rather than a fixed amount. This moves the limit from the object to the subject. The test table gains a case where two subjects with different levels approve the same payment, one permitted and one denied.

The export policy can gain an obligation requiring a copy of the export manifest to be stored. Confirm that every enforcement point understands the obligation before enabling it. A policy with an obligation that an enforcement point ignores is not enforced as written.

The tenant policy can gain a condition that the request's tenant matches the session tenant as well as the object tenant. This closes a gap where a subject and object belong to the same tenant but the request is processed in another tenant's context.

## Building a Test Harness

Create a single function that takes a policy and a context and returns the decision. Then write a table of cases with a name, a context, and an expected result. Run the table in a loop and report failures with the case name. This harness is small, but it provides strong regression protection.

Store the harness next to the policies in version control. When a policy is edited, run the harness. When a new case is discovered in an incident, add it to the table before changing the policy. The table then becomes the specification of intended behaviour.

## Reviewing the Examples with an Auditor

An auditor does not need to read policy syntax. Show the decision table and explain the cases in plain language. Show the explicit deny rules and the combining algorithm. Show a decision log entry that demonstrates a deny winning over a permit. This evidence is more persuasive than a policy document alone.

Also show the attribute registry entries for every attribute the policy reads. The auditor will ask where values come from and who can change them. A policy is only as trustworthy as its data, and an audit should cover both.


## Common Mistakes When Copying Examples

A policy example is a teaching tool. Copying it into production without adaptation is unsafe. The first mistake is keeping the synthetic attribute names without registering them. A policy that reads an attribute nobody supplies produces Indeterminate and denies. The second is reusing a combining algorithm without checking the actual deny rules. The third is omitting the status check for a new subject type. The fourth is failing to test missing values.

A fifth mistake is treating the example's default deny as automatic. A production engine may return NotApplicable and expect the enforcement point to deny. Confirm that behaviour in the target product. A sixth is adding obligations without checking enforcement support. Each of these mistakes turns a correct teaching example into an unsafe deployment.

## Converting Examples into Production Policy

Start from the closest example and adapt it in small steps. After each change, run the decision table and inspect the differences. Add a test case for every new condition. Register every new attribute with a source and owner. Confirm that the combining algorithm still matches the deny rules. Have a business owner confirm the plain-language summary. Then publish a new policy version.

This process is deliberately slow. Policy errors affect many users and resources, and a careful review is cheaper than an incident.


## Final Checklist

For each example policy, confirm the following. The target matches only the intended requests. Permit and deny rules are separate and focused. The combining algorithm makes prohibitions absolute. A status check is present. Missing attributes deny. The decision table covers boundaries and absent values. Obligations are supported by every enforcement point. The plain-language summary matches the formal rule. These checks turn a teaching example into a deployable policy.


## Additional Example: Record Retention

A synthetic policy governs deletion of archived records. It permits deletion when the subject holds the records manager role, the record has passed its retention date, and the request occurs during a maintenance window. It denies deletion when the record is under legal hold or when the subject is inactive.

The target matches the delete action and the archived record type. The permit rule requires three conditions. Two deny rules make the prohibitions explicit. Deny-overrides ensures that a legal hold cannot be defeated by a maintenance window.

A decision table covers six cases: normal deletion, record not yet expired, outside the maintenance window, legal hold, inactive subject, and missing retention date. The last case denies because the missing value produces Indeterminate. This example shows the same structure as the earlier ones with a different domain, which is the point: the pattern transfers.

## Comparing the Five Examples

All five examples share a structure. A target limits the policy to a class of requests. A permit rule expresses the positive conditions. One or more deny rules express hard prohibitions. Deny-overrides preserves the prohibitions. A default denies anything not covered. Subject status is checked explicitly. This is a reusable template.

The examples differ in which attribute categories they use. Departmental access uses subject and object attributes. Approval thresholds use subject, object, and relationship attributes. Export control uses environment and action attributes. Tenant access uses all four. Retention uses object and environment attributes. A policy that uses all four is not necessarily better; it uses what the rule needs.


## One Last Practical Point

A policy example is a starting point, not a deployable artifact. Register the attributes, write the decision table, confirm the combining algorithm, check obligations, and test missing values. Only then publish a version. The short checklist prevents nearly every mistake made when examples are copied into production.


## Additional Practice Case

Create a sixth policy for access to a shared calendar. Permit read access when the subject is active and the calendar belongs to the subject's team. Deny access when the calendar is marked private and the subject is not the owner. Use deny-overrides. Write a decision table with six cases: team member reading a normal calendar, team member reading a private calendar, owner reading a private calendar, inactive subject, wrong team, and missing team attribute. Predict each result before running the evaluator.

This exercise reinforces the pattern across a new domain. The target selects the action and object type. The permit rule requires two conditions. The deny rule expresses a hard exception. Missing data denies. A reviewer can read the table without understanding policy syntax.


## Additional Practice Note

Write a plain-language summary for each of the five example policies and place it beside the formal rule. Ask a manager who has not seen the policy to confirm that the summary matches the intended business rule. A disagreement between the summary and the rule is a defect to fix before deployment. This exercise catches errors that syntax validation cannot detect.


## Closing Reminder

Every example in this note follows the same pattern: a narrow target, focused rules, an explicit prohibition, deny-overrides, and a default denial. Reuse the pattern, not the exact attribute names. Register the attributes, write the decision table, test missing values, and publish a version. A policy is ready only when a reviewer can explain it in one sentence and the tests agree.

The five examples also show that no single attribute category carries the whole rule. Departmental access uses subject and object values. Approval thresholds add the relationship between creator and approver. Export control relies on environment and action values. Tenant access uses all four. Choose the categories the rule needs and keep the registry aligned.

## References

- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
