---
title: Policy, Rule and Condition
module: Identity and Access Management
category: ABAC Fundamentals
difficulty: Intermediate
tags:
  - identity-and-access-management
  - attribute-based-access-control
  - policy-language
  - rules
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
---

# Policy, Rule and Condition

> [!info]+ Key idea
>
> In ABAC, a policy is a collection of rules, a rule has an effect such as permit or deny, and a condition is the expression that decides whether the rule applies. Targets select which policy or rule is relevant to a request. Combining algorithms resolve the results when several rules apply.

> [!note]+ XACML glossary
> >
> The XACML 3.0 specification defines a rule as a target, an effect, a condition, and optional obligations or advice. A policy is a set of rules with a rule-combining algorithm. A policy set is a set of policies or policy sets with a policy-combining algorithm.

## Introduction

Policy, rule, and condition are the three levels at which an ABAC decision is described. Understanding the levels prevents a common design error: writing a single enormous expression that mixes selection logic with decision logic. A well-structured policy separates the question of relevance from the question of outcome. The target answers whether a rule or policy applies to this request at all. The condition answers whether, among the requests that apply, the requested access is allowed.

Consider a synthetic medical records system. A policy may be titled "patient record access" and have a target that matches requests to read or write a patient record. That target excludes requests about appointment schedules or billing data. Inside the policy, a rule may permit access when the clinician belongs to the same department as the record. Another rule may deny access to restricted records regardless of department. Each rule has its own target and condition, and the policy names a combining algorithm that resolves conflicts between them.

This structure has practical benefits. A reviewer can read the policy target and immediately know what the policy governs. A tester can build cases that exercise each rule separately. When a rule changes, the impact is limited to requests matched by its target. A single monolithic expression offers none of these advantages and becomes impossible to reason about after a few additions.

The XACML standard gives precise names to these elements, and most ABAC implementations borrow the vocabulary even when they do not use XACML syntax. A target is a set of match expressions over subject, resource, action, and environment attributes. A condition is a Boolean expression that further refines applicability. An effect is the intended consequence of a satisfied rule, either Permit or Deny. Obligations are actions that the enforcement point must perform in conjunction with enforcement, while advice is information it may ignore.

## Targets

A target is the first filter applied to a request. It answers a simple question: is this rule, policy, or policy set intended to evaluate this request? XACML defines a target using combinations of AnyOf and AllOf elements, which correspond to logical OR and logical AND. A match compares an attribute value in the request with a value specified in the policy.

A typical policy target might require that the action is read and the resource type is patient record. If either part fails, the policy returns NotApplicable and is skipped. Importantly, a target that fails does not mean deny. It means this policy has nothing to say about the request. Another policy may still apply, and the final decision depends on the applicable policies and their combining algorithm.

This distinction is a frequent source of bugs. An administrator who expects a policy to deny all access to a resource may write a target that matches nothing for that resource, producing NotApplicable and possibly a permit from another policy. To deny a class of requests, write an explicit rule with effect Deny whose target matches them. Do not rely on absence.

Targets are also a performance mechanism. In a large policy repository, the decision point uses targets to select a small set of applicable policies before evaluating complex conditions. Well-designed targets make evaluation fast and predictable. Poorly designed targets that match everything force the engine to evaluate every policy on every request.

## Rules and Effects

A rule is the smallest unit of authorization decision. It has an optional target, a condition, an effect, and optional obligations or advice. The effect is almost always Permit or Deny. A rule whose condition evaluates to true produces its effect. A rule whose condition is false does not apply. A rule whose condition cannot be evaluated because an attribute is missing produces Indeterminate.

Indeterminate deserves careful attention. It is not the same as Deny. A rule that cannot be evaluated did not conclude that access should be refused; it concluded that it cannot decide. The policy-combining algorithm determines what happens with an Indeterminate result. A deny-overrides algorithm may treat certain Indeterminate results as Deny, while a permit-overrides algorithm may behave differently. Policy authors should understand these semantics before choosing an algorithm.

Rules should be narrow and named clearly. A rule called "allow departmental read" with a condition on two attributes is easy to test. A rule called "general access" with fifty conditions is not. If a rule has several unrelated reasons to permit, split it into several rules with a permit-overrides or first-applicable strategy, depending on the intended behaviour.

N negative rules deserve special care. A deny rule that is too broad can block legitimate work in ways that are hard to diagnose. Use precise targets and conditions for deny rules, and log which rule produced each denial so that an administrator can identify an over-broad rule quickly.

## Conditions

A condition is an expression that evaluates to true, false, or indeterminate. It compares attributes using functions provided by the policy language. XACML defines functions for equality, numeric comparison, string manipulation, set operations, logical AND and OR, and date and time comparisons. Functions have defined argument and return types, so a policy can be checked for type consistency when it is written.

A condition may be as simple as comparing a subject attribute with an object attribute. It may also be complex, such as checking whether a value belongs to a set, whether one time is within a range, or whether a numeric threshold is exceeded. Higher-order functions handle attributes with multiple values, which XACML represents as bags. A policy must state whether any value or all values must satisfy a comparison.

Type consistency matters. Comparing a string department value with an integer clearance produces an error or an indeterminate result. Normalize values at ingestion and declare types in the attribute registry. A policy that relies on implicit conversion is fragile because different engines may convert differently.

Missing attributes are the other major concern. A condition that reads an attribute which is absent cannot produce true or false. The engine returns Indeterminate. Decide in advance whether the enforcement point treats Indeterminate as deny. A deny-biased enforcement point is the standard safe choice, and XACML 3.0 defines such a behaviour.

Conditions should be readable by humans. A policy is a security control that reviewers must approve. If the condition is a long nested expression, use named variables or helper functions where the language permits them. XACML provides VariableDefinition and VariableReference for this purpose.

## Combining Results

When several rules apply, the engine must produce one decision. The rule-combining algorithm defined on the policy does this. Common algorithms include deny-overrides, permit-overrides, first-applicable, only-one-applicable, deny-unless-permit, and permit-unless-deny. Ordered variants consider the sequence of rules rather than treating them as an unordered set.

Deny-overrides returns Deny if any applicable rule evaluates to Deny. It is the safest default for access control because a single explicit prohibition wins. Permit-overrides returns Permit if any applicable rule evaluates to Permit, which is useful when several independent reasons may justify access but can accidentally defeat a deny rule. First-applicable returns the effect of the first rule whose target and condition apply, which makes ordering significant and requires careful documentation.

At the policy-set level, a policy-combining algorithm performs the same function across policies. This two-level combination is powerful but creates opportunities for error. A deny rule inside a policy may be overridden at the policy-set level if the wrong algorithm is chosen. Trace one decision end to end when reviewing a policy set.

## Illustrative Policy Structure

The JSON below shows the structure in a readable form. It is not XACML and is not executable.

```json
{
  "policy_id": "record-access",
  "target": {
    "any_of": [
      { "action": "read", "object_type": "patient_record" },
      { "action": "write", "object_type": "patient_record" }
    ]
  },
  "rule_combining_algorithm": "deny-overrides",
  "rules": [
    {
      "id": "same-department",
      "effect": "permit",
      "condition": "subject.department == object.department"
    },
    {
      "id": "restricted-record",
      "effect": "deny",
      "condition": "object.restricted == true"
    },
    {
      "id": "inactive-subject",
      "effect": "deny",
      "condition": "subject.employment_status != active"
    }
  ]
}
```

The target matches read and write requests for patient records. Three rules follow. A clinician in the matching department is permitted unless one of the deny rules applies. A restricted record denies regardless of department, because the combining algorithm is deny-overrides. An inactive subject also denies. A reviewer can understand the policy without reading a complex nested expression.

## Obligations and Advice

XACML distinguishes obligations from advice. An obligation is an action that the enforcement point must perform in conjunction with enforcing the decision. If the enforcement point does not understand or cannot discharge an obligation, it must deny access. Advice is supplementary information that the enforcement point may ignore safely.

A practical obligation might require that every access to a restricted record be logged with an extra field, or that a warning banner be shown. A practical advice might suggest that the user complete additional training. The distinction matters for implementation. Treat obligations as mandatory and advice as optional.

Obligations are a common source of deployment failures. An enforcement point that ignores an obligation placed on a permit decision is effectively violating the policy. Confirm that every enforcement point understands the obligations attached to policies it enforces before deployment.

## Implementation Example

The example below evaluates a small rule set with a deny-overrides strategy. It is a lab model written in Python.

```python
def match_target(target, context):
    if context.get("action") not in target.get("actions", []):
        return False
    if context.get("object_type") not in target.get("objects", []):
        return False
    return True

CONDITIONS = {
    "same_department": lambda c: c["subject"]["department"] == c["object"]["department"],
    "restricted": lambda c: c["object"].get("restricted", True) is True,
    "inactive": lambda c: c["subject"].get("status") != "active",
}

def evaluate_policy(policy, context):
    if not match_target(policy["target"], context):
        return "NotApplicable"
    effects = []
    for rule in policy["rules"]:
        try:
            if CONDITIONS[rule["condition"]](context):
                effects.append(rule["effect"])
        except KeyError:
            effects.append("Deny")
    if "Deny" in effects:
        return "Deny"
    if "Permit" in effects:
        return "Permit"
    return "Deny"
```

The target filter produces NotApplicable for unrelated requests. Each rule condition is evaluated from a registry of functions. A missing condition key is treated as Deny, which is fail-closed. The final combination implements deny-overrides with a default deny when no rule applies.

Illustrative use:

```python
policy = {
    "target": {"actions": ["read"], "objects": ["patient_record"]},
    "rules": [
        {"condition": "same_department", "effect": "Permit"},
        {"condition": "restricted", "effect": "Deny"},
    ],
}
context = {
    "action": "read", "object_type": "patient_record",
    "subject": {"department": "cardiology", "status": "active"},
    "object": {"department": "cardiology", "restricted": False},
}
print(evaluate_policy(policy, context))
```

The expected output is the string `Permit`. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

## Security Analysis

The most serious risk in this area is misunderstanding combining algorithms. A policy that appears to contain a strict deny may be overridden at another level. Trace complete decisions with synthetic requests before deployment.

A second risk is an over-broad target. A rule intended for one resource type may match others if the target is loose. Keep targets specific and test them independently.

A third risk is treating NotApplicable as Deny in the wrong place. A policy that matches nothing should not block other policies, but the final decision must be deny when no policy permits. The final default belongs at the enforcement point.

A fourth risk is ignoring obligations. Confirm enforcement support before attaching obligations to a policy.

A fifth risk is opaque conditions. A reviewer who cannot read a condition cannot approve it. Prefer small rules with clear names.

## Common Mistakes

A common mistake is writing one rule with many conditions instead of several focused rules. Focused rules produce better logs and easier tests.

Another is using permit-overrides in a policy that contains deny rules for high-risk cases. The deny rules become suggestions.

A third is omitting an explicit status check. Subject status should be a deny rule in most policies.

A fourth is relying on rule order without documenting that order. First-applicable is order-sensitive.

A fifth is deploying a policy without testing missing attributes. Include a case where each attribute is absent.

## Summary

> [!important]+ Key points to remember
> >
> Targets select applicable rules and policies. Conditions compare attributes and produce true, false, or indeterminate. Effects are permit or deny. Combining algorithms resolve multiple results, and deny-overrides is the safest default. Treat obligations as mandatory, advice as optional, and default to deny.

## Related Notes

- [[12-ABAC-Fundamentals]] — the overall ABAC model.
- [[16-XACML-Concepts]] — the standard policy language.
- [[19-Policy-Combining-Algorithms]] — combining algorithms in depth.
- [[20-Deny-Overrides-and-Permit-Overrides]] — the two most common algorithms.
- [[27-ABAC-Policy-Examples]] — complete policy examples.

## Policy Testing in Practice

A policy test suite is a decision table expressed as code. Each row names a case, supplies a context, and asserts the expected decision. Rows should cover the target, each rule, the interaction between rules, and missing attributes. Add a case where a rule's condition is false and no other rule applies. Add a case where two rules fire with opposite effects.

Run the suite whenever a policy changes. A policy that passes syntax validation but fails a decision test has not been deployed safely. Keep the tests under version control alongside the policy. If a production incident reveals an unexpected decision, add a regression test that reproduces it before fixing the policy.

## Targets as a Performance Tool

Targets are not only a correctness mechanism. In a large repository they are the main way the decision point avoids evaluating every policy. A target that matches broadly forces the engine to evaluate many policies for every request. A target that is precise selects a small applicable set.

Design targets around the natural boundaries of the policy. Include action and object type at minimum. Add subject or environment constraints only when they genuinely limit applicability. A target that repeats every condition from the rules produces long definitions and makes the policy hard to read. Keep the target as a filter and leave decision logic in conditions.

## Indeterminate in Detail

Indeterminate is a distinct result, not a synonym for deny. It means the engine could not evaluate the expression. Missing attributes are the usual cause. A type mismatch or an unsupported function may also produce it. XACML 3.0 distinguishes between different kinds of Indeterminate so that override algorithms can treat them appropriately.

For a teaching implementation, treating Indeterminate as deny at the enforcement point is the safe approach. In a full XACML deployment, understand how the chosen combining algorithm handles each Indeterminate value. A policy author who assumes all Indeterminate results become deny may be surprised when a deny-unless-permit algorithm behaves differently.

## Rule Granularity

Focused rules produce better logs. A rule that carries a single condition and a single effect can be named clearly, and the audit record can say exactly which rule fired. A rule that combines five unrelated conditions produces a generic reason that helps nobody.

When several independent reasons may justify access, use several permit rules rather than one rule with a long OR expression. Choose the combining algorithm deliberately. When several conditions must all hold, a single rule with an AND expression is appropriate because all conditions are part of the same justification.

Deny rules should be even more focused. A broad deny rule can block legitimate work. Give each prohibition its own rule with a precise target and condition. Log which deny rule fired so that an over-broad rule can be identified quickly.

## Documentation of Policy Intent

A policy is a security control that humans must approve. Include a short description that states the intent in plain language. Record the author, the approver, the version, and the date. Note the combining algorithm and explain why it was chosen. List the attributes the policy reads and point to their registry entries.

This documentation is not separate from the policy in a mature system. It travels with the policy version and appears in decision logs. An incident responder can then read the intent alongside the decision and judge whether the policy behaved as expected.


## Target Design Patterns

A target usually includes the action and the object type. These are available in the request without extra attribute retrieval. Additional target fields may include a tenant identifier or a resource category. Adding too many fields makes the target a second copy of the conditions and reduces clarity.

Use targets to separate independent policy families. One policy may govern read access to records, another write access, and a third export. Each target selects a distinct request set. When a request matches two policies, the policy-combining algorithm resolves the result. Design the families so that unintended overlap is rare, and test for overlap explicitly.

## Condition Composition

Conditions combine predicates with logical operators. An AND expression requires every predicate to be true. An OR expression requires at least one. Nested expressions are possible but should be limited. A condition with several levels of nesting is hard to review and easy to change incorrectly.

Where the language supports variables or named subexpressions, use them. A named predicate such as `business_hours` is clearer than a repeated comparison of hour values. A reviewer can understand the policy without parsing every comparison, and a change to the definition applies everywhere.

Type conversions should be explicit and performed at ingestion where possible. A condition that converts a string to an integer at evaluation time produces different results if the string is malformed. Validate at the source and keep conditions simple.

## Effects and Prohibitions

An effect is either Permit or Deny. There is no third effect in the basic model. This simplicity is useful because a reviewer knows what a rule will do. Complex outcomes are expressed through obligations and advice rather than through new effect values.

Prohibitions should be explicit. A policy that relies on the absence of a permit rule to block access can be weakened by a later policy that adds a permit. An explicit deny rule with a precise target survives such changes. This is why most secure policies contain both permit and deny rules.

## Obligations in Practice

An obligation might require the enforcement point to record an extra field, notify a user, or restrict what happens after access. The specification requires a conforming enforcement point to deny unless it can discharge all obligations attached to the decision. This makes obligations a real control rather than a suggestion.

Before adding an obligation, inventory the enforcement points and confirm support. An obligation that one enforcement point ignores creates inconsistent behaviour. Where support is partial, place the obligation in a policy enforced only by capable points.

Advice is optional and can be ignored safely. Use it for guidance that does not affect security, such as recommending training. Do not use advice for anything that must happen.

## Versioning and Change Control

Policies should be versioned, and each decision should record the version used. This supports incident investigation and compliance. A change to a policy should follow an approval path, with a test run before publication.

Publication should be atomic. An enforcement point should not see a partially updated policy set. Use a repository that publishes whole versions and switches references in one step. Local caches should validate their version against the repository.

## Reviewing a Policy Set

A policy set review starts with a diagram of the structure. List each policy, its target, and its combining algorithm. List each rule with its effect and a plain-language description of its condition. Trace three synthetic requests end to end: one that should permit, one that should deny, and one that matches nothing.

Check that the final default is deny. Check that prohibitions cannot be overridden at a higher level. Check that missing attributes deny. Confirm that obligations are supported. Record the outcome with the policy version so that the next review can compare.

## References

- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [NIST Role Based Access Control project](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Archived project; updated 4 March 2026. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
