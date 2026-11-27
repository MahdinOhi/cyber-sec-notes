---
title: Policy Combining Algorithms
module: Identity and Access Management
category: ABAC Architecture
difficulty: Advanced
tags:
  - identity-and-access-management
  - xacml
  - combining-algorithms
  - policy-evaluation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
---

# Policy Combining Algorithms

> [!info]+ Key idea
>
> A combining algorithm turns several rule or policy results into one decision. XACML 3.0 defines standard algorithms such as deny-overrides, permit-overrides, first-applicable, only-one-applicable, deny-unless-permit, and permit-unless-deny. The choice is a security decision, not a syntax detail.

> [!note]+ Two levels
> >
> A rule-combining algorithm is named on a policy. A policy-combining algorithm is named on a policy set. A decision may therefore be combined twice before it reaches the enforcement point.

## Introduction

A single request may match several rules, and several policies may apply at once. The engine needs a deterministic way to produce one decision. A combining algorithm provides that way. Without it, the result would depend on evaluation order or implementation details, which is unacceptable for security.

The XACML 3.0 specification defines a set of standard algorithms and assigns each a normative identifier. Implementations may define their own, but standard algorithms are preferred because their behaviour is precisely specified and portable across products.

Choosing an algorithm is a risk decision. Deny-overrides favours security: any applicable deny wins. Permit-overrides favours availability: any applicable permit wins. First-applicable favours predictability through ordering. Only-one-applicable favours clarity by requiring that exactly one policy applies. The right choice depends on how policies are structured and where the organization wants errors to land.

This note explains the standard algorithms and the situations where each is useful. [[20-Deny-Overrides-and-Permit-Overrides]] compares the two most common in greater detail.

## Result Values

Before examining algorithms, it helps to list the values they combine. A rule or policy may produce Permit, Deny, Indeterminate, or NotApplicable.

Permit means the rule's condition evaluated to true and its effect is Permit. Deny means the condition evaluated to true and its effect is Deny. NotApplicable means the target did not match or the condition evaluated to false. Indeterminate means the engine could not reach a conclusion, usually because an attribute was missing or an expression failed.

XACML 3.0 also defines extended Indeterminate values that distinguish "Indeterminate because of a deny condition" from other cases. This distinction matters to override algorithms because an Indeterminate result may contain a potential deny.

NotApplicable is often misunderstood. It does not mean deny. It means this rule has no opinion. If every applicable policy returns NotApplicable, the final decision depends on the implementation and should be deny at the enforcement point.

## Deny-Overrides

Deny-overrides returns Deny if any applicable rule or policy produces Deny. If no Deny is present and at least one Permit is present, the result is Permit. If all results are NotApplicable, the result is NotApplicable. Indeterminate results are handled according to the specification's extended semantics.

The ordered variant evaluates results in a defined order but still gives deny priority. The difference matters for obligations and advice, which may be selected differently.

Deny-overrides is the safest default for access control. A single explicit prohibition wins, so a carefully written deny rule cannot be defeated by a broad permit rule elsewhere. This is why it is recommended for policies that contain high-risk exceptions.

The weakness is that a mistakenly broad deny rule can block legitimate work. Since deny wins, the mistake has immediate impact. Good testing and precise targets are essential.

## Permit-Overrides

Permit-overrides returns Permit if any applicable rule or policy produces Permit. If no Permit is present and at least one Deny is present, the result is Deny. If all results are NotApplicable, the result is NotApplicable.

This algorithm is useful when several independent policies may justify access. For example, a user may read a record because they own it, because they are the department head, or because an emergency override is active. Each condition is a separate permit rule, and any one is sufficient.

The weakness is significant. A broad permit rule defeats every deny rule in the same policy or policy set. A deny rule that says restricted records must never be exported becomes ineffective if another rule permits exports for a different reason. Teams that choose permit-overrides for convenience often discover later that their deny rules never fired.

Permit-overrides should be used only when the policy contains no critical deny rules, or when those deny rules are placed in a separate policy combined at a higher level with deny-overrides.

## First-Applicable

First-applicable returns the effect of the first rule or policy whose target and condition apply. Ordering is significant. This makes the algorithm predictable for humans who read the policy from top to bottom.

First-applicable is useful for policies that express priority. A specific rule may be placed before a general rule. An emergency rule may be placed before normal rules. The reader can see the priority directly.

The weakness is that reordering rules changes security behaviour. A policy edited by inserting a new rule at the top may silently change every decision. Version control and tests are essential. In large policies, the order becomes hard to maintain.

## Only-One-Applicable

Only-one-applicable applies to policies and policy sets, not rules. It requires exactly one applicable policy. If none applies, the result is NotApplicable. If more than one applies, the result is Indeterminate.

This algorithm is a design check as much as a decision mechanism. It detects overlapping policies that should probably be separated or constrained. If a system returns Indeterminate for many requests, the policy layout is ambiguous.

It is useful when policies represent mutually exclusive cases, such as different rules for different record types. A request that matches two record type policies indicates a labelling error.

## Deny-Unless-Permit and Permit-Unless-Deny

Deny-unless-permit returns Permit if any applicable rule produces Permit. Otherwise it returns Deny, regardless of Deny or Indeterminate results. It is a terse way to express that only explicit permits are allowed.

Permit-unless-deny returns Deny if any applicable rule produces Deny. Otherwise it returns Permit, regardless of Permit or Indeterminate results. It is permissive and should be used with care.

These algorithms ignore some results by design, which makes them compact but surprising. Document their use clearly in policy comments and tests.

## Combining Across Levels

A request may be evaluated against a policy set containing several policies. Each policy combines its rules with a rule-combining algorithm. The policy set then combines the policy decisions with a policy-combining algorithm.

This two-level structure means that a deny produced inside a policy can be overridden at the set level if the set uses permit-overrides. An administrator who reads only the policy may believe the deny is absolute. Always trace both levels when reviewing a decision.

A safe pattern is to use deny-overrides at both levels for high-risk policies. Another safe pattern is to place all deny rules in one policy at the top level and combine policies with deny-overrides. Permit rules can then be grouped freely in other policies.

## Illustrative Comparison

The table below summarises the behaviour of the main algorithms for a case where one rule permits and another denies.

| Algorithm | Result when one rule permits and one denies |
|---|---|
| Deny-overrides | Deny |
| Permit-overrides | Permit |
| First-applicable | Depends on rule order |
| Only-one-applicable | Not applicable to rules; Indeterminate if two policies apply |
| Deny-unless-permit | Permit |
| Permit-unless-deny | Deny |

The table shows why algorithm choice is a security decision. The same two rules produce opposite results under different algorithms.

## Security Analysis

The main risk is selecting an algorithm without understanding its consequences. A permit-overrides algorithm can silently disable deny rules. A first-applicable algorithm can change behaviour when rules are reordered. A permit-unless-deny algorithm permits everything that is not explicitly denied.

A second risk is failing to trace both levels. A deny at rule level may be overridden at policy set level.

A third risk is mishandling Indeterminate results. Missing attributes should not produce a permit unless that behaviour is explicitly intended and tested.

A fourth risk is assuming that an algorithm controls obligations. Obligations are collected separately and depend on which rules contributed to the result.

## Common Mistakes

A common mistake is using permit-overrides in a policy that contains critical deny rules. Another is reordering rules under first-applicable without tests. A third is assuming NotApplicable means deny. A fourth is ignoring the policy set level. A fifth is writing a policy without documenting why the algorithm was chosen.

## Summary

> [!important]+ Key points to remember
> >
> Combining algorithms resolve multiple results into one decision. Deny-overrides is the safest general choice. Permit-overrides can defeat deny rules. First-applicable is order-sensitive. Only-one-applicable detects overlap. Trace combination at both rule and policy set levels.

## Related Notes

- [[15-Policy-Rule-and-Condition]] — rules and effects.
- [[16-XACML-Concepts]] — the standard that defines the algorithms.
- [[20-Deny-Overrides-and-Permit-Overrides]] — detailed comparison.
- [[21-Default-Deny]] — the final enforcement behaviour.

## Extended Indeterminate in Combining

XACML 3.0 distinguishes Indeterminate values that carry a deny bias from those that carry a permit bias. This matters because an override algorithm may preserve a potential deny even when the rule did not conclude Deny. A policy author who treats Indeterminate as a single value may mispredict the result of a deny-overrides algorithm.

In a teaching implementation, mapping every Indeterminate to deny at the enforcement point is safe and understandable. In a conformant engine, understand the specification's treatment before choosing an algorithm. Test with missing attributes under each algorithm used in a deployment. A test suite that only uses complete contexts will not reveal the difference.

## Interaction with Obligations

Combining algorithms determine which obligations are returned. An obligation attached to a rule that did not contribute to the final decision is not returned. An enforcement point that relies on an obligation must therefore ensure that the rule carrying it wins under the chosen algorithm. This is a frequent deployment mistake.

Ordered variants give more control over obligation selection. When several rules contribute, an ordered algorithm can select obligations from the first applicable rule. Use an ordered variant only when that behaviour is required and document the ordering as part of the policy.

## Algorithm Choice by Policy Type

A policy that expresses prohibitions should use deny-overrides. A policy that expresses independent justifications and contains no prohibitions may use permit-overrides. A policy that expresses priority by sequence should use first-applicable with strict change control. A policy set that expects exactly one applicable policy should use only-one-applicable as a design check.

Write the reason for the choice in the policy metadata. A reviewer who sees only an algorithm identifier cannot judge whether it matches intent. A short sentence describing the risk preference is enough.

## Two-Level Analysis Example

Consider a policy set with two policies. The first policy governs record access and contains a permit rule and a deny rule combined with deny-overrides. The second policy governs an emergency override and contains a single permit rule. The policy set uses permit-overrides. A request that matches the deny rule in the first policy and the permit rule in the second produces Deny inside the first policy and Permit in the second. The policy set returns Permit.

The deny was overridden at the top level. To make the prohibition absolute, either change the policy set to deny-overrides or move the deny rule into a dedicated policy combined with deny-overrides at the top level. Trace this pattern in every deployment that uses different algorithms at different levels.

## Testing Matrix

For each policy, build a test that produces each possible combination of rule results. Test permit only, deny only, both, neither, and missing attributes. Assert the expected effect. Repeat at the policy set level with two policies whose effects differ. This small matrix catches the majority of combining errors.

Keep the tests in version control with the policies. Run them in continuous integration. When an incident reveals an unexpected result, add a case that reproduces it before changing the algorithm.


## Extended Indeterminate in Combining

XACML 3.0 distinguishes Indeterminate values that carry a deny bias from those that carry a permit bias. This matters because an override algorithm may preserve a potential deny even when the rule did not conclude Deny. A policy author who treats Indeterminate as a single value may mispredict the result of a deny-overrides algorithm.

In a teaching implementation, mapping every Indeterminate to deny at the enforcement point is safe and understandable. In a conformant engine, understand the specification's treatment before choosing an algorithm. Test with missing attributes under each algorithm used in a deployment. A test suite that only uses complete contexts will not reveal the difference.

## Interaction with Obligations

Combining algorithms determine which obligations are returned. An obligation attached to a rule that did not contribute to the final decision is not returned. An enforcement point that relies on an obligation must therefore ensure that the rule carrying it wins under the chosen algorithm. This is a frequent deployment mistake.

Ordered variants give more control over obligation selection. When several rules contribute, an ordered algorithm can select obligations from the first applicable rule. Use an ordered variant only when that behaviour is required and document the ordering as part of the policy.

## Algorithm Choice by Policy Type

A policy that expresses prohibitions should use deny-overrides. A policy that expresses independent justifications and contains no prohibitions may use permit-overrides. A policy that expresses priority by sequence should use first-applicable with strict change control. A policy set that expects exactly one applicable policy should use only-one-applicable as a design check.

Write the reason for the choice in the policy metadata. A reviewer who sees only an algorithm identifier cannot judge whether it matches intent. A short sentence describing the risk preference is enough.

## Two-Level Analysis Example

Consider a policy set with two policies. The first policy governs record access and contains a permit rule and a deny rule combined with deny-overrides. The second policy governs an emergency override and contains a single permit rule. The policy set uses permit-overrides. A request that matches the deny rule in the first policy and the permit rule in the second produces Deny inside the first policy and Permit in the second. The policy set returns Permit.

The deny was overridden at the top level. To make the prohibition absolute, either change the policy set to deny-overrides or move the deny rule into a dedicated policy combined with deny-overrides at the top level. Trace this pattern in every deployment that uses different algorithms at different levels.

## Testing Matrix

For each policy, build a test that produces each possible combination of rule results. Test permit only, deny only, both, neither, and missing attributes. Assert the expected effect. Repeat at the policy set level with two policies whose effects differ. Keep the tests in version control with the policies and run them in continuous integration. When an incident reveals an unexpected result, add a case that reproduces it before changing the algorithm.


## Full Worked Example

Consider a policy with four rules. Rule one permits reading a record when the subject is in the same department. Rule two permits reading when the subject is a designated auditor. Rule three denies reading a restricted record. Rule four denies reading when the subject is inactive. The rule-combining algorithm is deny-overrides.

A subject in the same department reading a normal record produces one permit and no deny. The result is Permit. The same subject reading a restricted record produces one permit and one deny. Deny-overrides returns Deny. An inactive auditor reading a normal record produces one permit from rule two and one deny from rule four. Deny-overrides returns Deny. An unrelated subject reading a normal record produces NotApplicable from all rules. The engine returns NotApplicable, and the enforcement point denies because no policy produced a permit.

Now place this policy in a policy set with an emergency policy that permits all reads during a declared incident. If the policy set uses permit-overrides, the emergency permit overrides the restricted deny whenever an incident flag is set. That may be intended, but it must be deliberate. If it is not intended, the policy set must use deny-overrides and the emergency policy must express its exceptions as narrower deny rules rather than a broad permit.

This example shows why algorithm choice cannot be made in isolation. It depends on the rules, the policies, and the intended behaviour during exceptional circumstances. Write the intended behaviour down and test it with synthetic requests before deployment.


## Historical Context and Interoperability

Combining algorithms were introduced because policies are written by different authors for different purposes. A privacy policy may be written by a data owner while a custodian writes an operational policy. Both must be combined into one decision. Without a defined algorithm, the result would depend on the order in which policies were loaded, which is unacceptable.

XACML 2.0 and 3.0 define overlapping sets of algorithms, including legacy variants. A product that supports both versions may interpret an identifier differently. Always specify the algorithm identifier from the version in use and validate policies in the target engine. A policy that moves between engines should be retested, because an algorithm with the same name may have different extended Indeterminate behaviour.

Custom combining algorithms are possible but should be avoided unless no standard algorithm expresses the requirement. A custom algorithm is hard to review, hard to port, and easy to get wrong. If a requirement cannot be expressed with a standard algorithm, reconsider the policy structure first.

## Reviewing Algorithm Configuration

A policy review should list every rule-combining and policy-combining algorithm in use, with a one-line reason for each. Trace at least three requests through the structure: one that permits, one that denies, and one that matches nothing. Confirm that the traced results match the intended behaviour. A review that does not trace requests is reading configuration, not verifying behaviour.

Add a check for mixed algorithms at different levels. A deny-biased policy inside a permit-biased policy set deserves scrutiny. Document whether the override is intentional. If it is not, restructure the policies.


## Final Checklist

List every combining algorithm in use at both levels. Record the reason for each choice. Trace at least three requests through the full structure. Test permit only, deny only, both, neither, and missing attributes. Confirm that obligations from the intended rules are returned. Confirm that a deny in one policy cannot be overridden unless that is explicitly intended. Review the choices when rules are added. These steps turn a complex topic into a repeatable review.

## Closing Perspective

A combining algorithm is a risk preference expressed in code. Deny-overrides prefers safety. Permit-overrides prefers availability and flexibility. First-applicable prefers documented priority. Only-one-applicable prefers unambiguous structure. There is no universally correct choice, but there is a correct choice for each policy given its content. Make it deliberately and document it.


## Practical Configuration Review

A practical configuration review takes a written list of the decisions the system must produce and proves each one against the deployed policy. Begin with the simplest case: a request that should be permitted. Confirm that at least one applicable rule produces Permit and that no deny rule fires. Then take a request that should be denied by a prohibition. Confirm that the deny rule fires and that the algorithm preserves it.

The third case is the one most often skipped: a request where both a permit and a deny rule fire. The expected result should be written down before the review, and the algorithm should be checked against it. The fourth case is a request that matches nothing. Confirm that the engine returns NotApplicable and that the enforcement point denies.

Document the four cases with the policy version and the algorithm identifiers. Keep the document with the policy. A reviewer can then verify a new version by rerunning the same four cases. This is a small procedure that catches most configuration mistakes.


## One Last Practical Point

Keep a written list of every algorithm identifier used in a deployment with a one-sentence reason. Review the list whenever a policy is added or changed. A list is small, but it prevents the most common structural mistake: adding a deny rule to a policy whose algorithm gives permit priority.


## Closing Note

A combining algorithm is part of the security design. Record it, test it, and revisit it whenever the policy changes. A review that ignores the algorithm has not verified the policy.


## Final Note

Record the algorithm identifier and a one-sentence reason in the policy metadata. A reviewer can then verify intent without reverse-engineering the rule results.

## References

- [XACML Version 3.0 Core Specification, Appendix C](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
