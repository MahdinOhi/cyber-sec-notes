---
title: Deny-Overrides and Permit-Overrides
module: Identity and Access Management
category: ABAC Architecture
difficulty: Advanced
tags:
  - identity-and-access-management
  - xacml
  - deny-overrides
  - permit-overrides
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
---

# Deny-Overrides and Permit-Overrides

> [!info]+ Key idea
>
> Deny-overrides gives any applicable deny result priority. Permit-overrides gives any applicable permit result priority. The two algorithms express opposite risk preferences, and choosing the wrong one can silently disable the rules an organization relies on.

> [!important]+ Recommendation
> >
> Use deny-overrides for policies that contain prohibitions. Use permit-overrides only when several independent reasons may justify access and no critical deny rule shares the same combination scope.

## Introduction

Two combining algorithms appear more often than any others in ABAC deployments. Deny-overrides and permit-overrides are mirror images, and the difference between them has large consequences. A team that treats the algorithm as a formatting detail may deploy a policy that behaves opposite to its intent.

Consider a synthetic records policy with two rules. The first permits clinicians to read records in their department. The second denies access to records marked restricted. Under deny-overrides, a restricted record is denied even if the clinician is in the matching department. Under permit-overrides, the clinician is permitted because the first rule produced Permit, and the deny rule loses.

Both behaviours are internally consistent. The question is which one the organization intended. If the restricted label exists to enforce a hard boundary, deny-overrides is correct. If the deny rule is only a default that should yield to an explicit permission, permit-overrides may be correct. Most security policies intend the first interpretation.

## Deny-Overrides Semantics

Deny-overrides examines all applicable results. If any result is Deny, the combined result is Deny. If no Deny exists and at least one Permit exists, the result is Permit. If all results are NotApplicable, the result is NotApplicable. Indeterminate results are handled with extended semantics defined by XACML 3.0, which distinguishes an indeterminate result caused by a potential deny from other cases.

The ordered variant processes results in a defined order. The final effect is still deny-biased, but obligations and advice may be selected differently. Standard deny-overrides treats results as an unordered set.

Deny-overrides supports the idea of an explicit prohibition. A rule that says exports to external email are denied remains effective regardless of how many permit rules exist. This is why it is the recommended default for access control policies.

The trade-off is availability. A deny rule written too broadly blocks legitimate work, and the algorithm gives it full effect. Teams using deny-overrides should invest in precise targets and thorough testing of deny rules.

## Permit-Overrides Semantics

Permit-overrides examines all applicable results. If any result is Permit, the combined result is Permit. If no Permit exists and at least one Deny exists, the result is Deny. If all results are NotApplicable, the result is NotApplicable.

Permit-overrides supports the idea of independent justifications. A user may read a document because they own it, because they are a department head, or because an approved delegation is active. Each justification is a separate permit rule, and any one is sufficient. The policy does not require the author to merge all three conditions into one expression.

The trade-off is security. A deny rule in the same combination scope can be defeated by a single permissive rule. A rule intended to block restricted records becomes ineffective if another rule permits access for a different reason. This is not a bug in the algorithm. It is the defined behaviour.

A safe pattern for using permit-overrides is to separate deny rules into a different policy and combine policies at a higher level with deny-overrides. The deny policy then cannot be overridden, while the permit rules still enjoy independent justification semantics.

## Side-by-Side Example

The JSON below shows a synthetic policy with three rules and is illustrative only.

```json
{
  "policy_id": "document-read",
  "target": { "action": "read", "object_type": "document" },
  "rules": [
    { "id": "owner", "effect": "permit",
      "condition": "subject.id == object.owner_id" },
    { "id": "department", "effect": "permit",
      "condition": "subject.department == object.department" },
    { "id": "restricted", "effect": "deny",
      "condition": "object.restricted == true" }
  ]
}
```

A subject who owns a restricted document produces Permit from the owner rule and Deny from the restricted rule. With deny-overrides the result is Deny. With permit-overrides the result is Permit.

A subject in the same department as a non-restricted document produces Permit from the department rule and Deny does not fire. Both algorithms return Permit.

A subject with no matching rule produces no effects. Both algorithms return NotApplicable, and the enforcement point should deny because no policy permitted the request.

## Decision Matrix

The table below makes the behaviour explicit for combinations of rule results.

| Rule results | Deny-overrides | Permit-overrides |
|---|---|---|
| Permit only | Permit | Permit |
| Deny only | Deny | Deny |
| Permit and Deny | Deny | Permit |
| NotApplicable only | NotApplicable | NotApplicable |
| Indeterminate and Permit | Depends on extended semantics | Permit |
| Indeterminate and Deny | Deny | Depends on extended semantics |

The Indeterminate rows show why policy authors must understand the extended semantics in the specification. A missing attribute should not accidentally produce a permit.

## Effects on Obligations and Advice

Combining algorithms do more than select an effect. They also determine which obligations and advice are returned. Under deny-overrides, obligations attached to a deny rule that produced the final result are returned. Under permit-overrides, obligations attached to the winning permit rule are returned.

An enforcement point must discharge every returned obligation. If an obligation is attached to a rule that did not win, it is not returned. This means that a team relying on an obligation to enforce a behaviour must ensure the rule carrying it wins under the chosen algorithm.

Ordered variants exist partly to make obligation selection more predictable. When several rules contribute, the ordered algorithm can select obligations from the first applicable rule rather than from all applicable rules.

## Multi-Level Interaction

A policy combines its rules with one algorithm. A policy set combines its policies with another. If a policy contains deny rules with deny-overrides, but the policy set uses permit-overrides, another policy that permits the request can override the deny.

This is one of the most common deployment errors. An administrator reviews a policy, sees a deny rule, and assumes the prohibition is absolute. The higher level tells a different story.

A reliable design uses deny-overrides at both levels for any policy containing prohibitions. Where independent justifications are needed, place them in policies that contain only permit rules and combine those policies with deny-overrides. Deny rules live in their own policy at the top level.

## Testing the Algorithms

Testing should cover every row of the decision matrix. Build synthetic contexts that cause each combination: permit only, deny only, both, neither, and missing attributes. Assert the expected decision for each algorithm under test.

Include a two-level test. Place a deny rule in one policy and a permit rule in another, combine the policies with each algorithm, and confirm the result. This catches the multi-level override error.

Include an obligation test. Attach an obligation to the rule expected to win and confirm that the enforcement point receives it. Attach one to a losing rule and confirm that it is not returned.

Tests should run in continuous integration so that a policy edit cannot change behaviour silently. [[31-Authorization-Unit-Tests]] develops this topic.

## Security Analysis

The central risk is algorithm mismatch with intent. A policy that reads like a set of prohibitions but uses permit-overrides does not enforce those prohibitions. Review the algorithm choice alongside the rule list.

A second risk is Indeterminate handling. Missing attributes must not produce permit by accident. Use a deny-biased enforcement point and test missing attribute cases.

A third risk is obscured obligations. A control implemented as an obligation may not be returned if its rule loses combination. Trace the result end to end.

A fourth risk is policy set override. Always inspect the higher level.

## Common Mistakes

A common mistake is choosing permit-overrides because it seems more flexible. Flexibility is not useful when it disables security rules.

Another is placing permit and deny rules in the same policy with permit-overrides and expecting the deny to win.

A third is ignoring Indeterminate results.

A fourth is reviewing only one combination level.

A fifth is omitting tests for algorithm behaviour after a policy change.

## Summary

> [!important]+ Key points to remember
> >
> Deny-overrides gives any deny priority and is the safe default. Permit-overrides gives any permit priority and can defeat deny rules in the same scope. Check both combination levels, understand Indeterminate handling, and test the full decision matrix.

## Related Notes

- [[19-Policy-Combining-Algorithms]] — all standard algorithms.
- [[21-Default-Deny]] — enforcement behaviour when nothing permits.
- [[15-Policy-Rule-and-Condition]] — rules and effects.
- [[31-Authorization-Unit-Tests]] — testing decision logic.

## Why the Distinction Persists

Both algorithms remain in widespread use because they express legitimate and opposite needs. Security policy usually contains prohibitions, so deny-overrides is the natural default. Business policy often contains several independent reasons to allow an action, so permit-overrides is convenient. Confusion arises when a policy mixes the two concerns without recognising that the algorithm decides which concern wins.

A useful design rule is to separate the concerns into different policies. Put prohibitions in a deny policy. Put independent justifications in permit policies. Combine all policies with deny-overrides. The result is flexible for permits and strict for denials. This pattern is easier to explain than a mixed policy with a carefully chosen algorithm.

## Documenting the Choice

Policy metadata should state the algorithm and the reason. For deny-overrides, the reason may be that explicit prohibitions must win. For permit-overrides, the reason may be that several independent approvals are acceptable and no prohibition shares the scope. A reviewer can then check whether the reason still holds.

Review the choice whenever rules are added. A policy that originally contained only permit rules may later gain a deny rule. If the algorithm remains permit-overrides, the new deny rule will not do what the author expected. Treat the addition of a deny rule as a trigger to revisit the algorithm.

## Audit Implications

An auditor asking whether prohibitions are enforced needs evidence beyond the policy text. Provide decision logs that show a request matching both a permit and a deny rule resulting in Deny. Provide the test matrix that covers the same case. Evidence that the algorithm behaves as documented is stronger than a statement of intent.

Where permit-overrides is used, show that no critical deny rule shares the combination scope. Document the scope and the policies included. A reviewer can then confirm that the risk has been consciously accepted.

## Final Guidance

Default to deny-overrides. Use permit-overrides deliberately and narrowly. Trace results through both combination levels. Test with missing attributes. Confirm that obligations from the intended rules are returned. These four practices prevent nearly every problem caused by the two algorithms.


## Why the Distinction Persists

Both algorithms remain in widespread use because they express legitimate and opposite needs. Security policy usually contains prohibitions, so deny-overrides is the natural default. Business policy often contains several independent reasons to allow an action, so permit-overrides is convenient. Confusion arises when a policy mixes the two concerns without recognising that the algorithm decides which concern wins.

A useful design rule is to separate the concerns into different policies. Put prohibitions in a deny policy. Put independent justifications in permit policies. Combine all policies with deny-overrides. The result is flexible for permits and strict for denials. This pattern is easier to explain than a mixed policy with a carefully chosen algorithm.

## Documenting the Choice

Policy metadata should state the algorithm and the reason. For deny-overrides, the reason may be that explicit prohibitions must win. For permit-overrides, the reason may be that several independent approvals are acceptable and no prohibition shares the scope. A reviewer can then check whether the reason still holds.

Review the choice whenever rules are added. A policy that originally contained only permit rules may later gain a deny rule. If the algorithm remains permit-overrides, the new deny rule will not do what the author expected. Treat the addition of a deny rule as a trigger to revisit the algorithm.

## Audit Implications

An auditor asking whether prohibitions are enforced needs evidence beyond the policy text. Provide decision logs that show a request matching both a permit and a deny rule resulting in Deny. Provide the test matrix that covers the same case. Evidence that the algorithm behaves as documented is stronger than a statement of intent.

Where permit-overrides is used, show that no critical deny rule shares the combination scope. Document the scope and the policies included. A reviewer can then confirm that the risk has been consciously accepted.

## Final Guidance

Default to deny-overrides. Use permit-overrides deliberately and narrowly. Trace results through both combination levels. Test with missing attributes. Confirm that obligations from the intended rules are returned. These four practices prevent nearly every problem caused by the two algorithms.


## Full Worked Example

A synthetic expense policy contains three rules. Rule one permits an employee to submit an expense below a limit. Rule two permits a manager to submit any expense. Rule three denies an expense submitted by the same person who approves it. The policy uses deny-overrides.

An employee submitting a small expense that they do not approve produces Permit. A manager submitting a large expense produces Permit. The same manager submitting an expense they also approve produces Permit from rule two and Deny from rule three. Deny-overrides returns Deny. This is the intended separation rule.

If the algorithm were permit-overrides, the third case would return Permit because rule two still fires. The separation rule would be silently disabled. A reviewer reading only the rule list would not notice, because the deny rule is present and correctly written. The algorithm is the deciding factor.

The remedy is not to remove the permit rule. The remedy is to keep deny-overrides in any policy that contains a prohibition, or to split the rules into separate policies combined with deny-overrides. This example is small enough to remember and general enough to apply to most policy designs.


## Extended Indeterminate Differences

The two override algorithms treat Indeterminate results differently. Under deny-overrides, an Indeterminate result that carries a potential deny is preserved as a denial when no permit wins. Under permit-overrides, an Indeterminate result is less protective because a permit from another rule wins. A policy author who assumes Indeterminate always becomes deny may be surprised.

To avoid surprises, keep policies simple enough that missing attributes are rare. Document required attributes and verify at ingestion that they are present for all relevant subjects and objects. Test each policy with every required attribute removed, one at a time. The cases show exactly which conditions become Indeterminate and what the algorithm does with them.

## Operational Experience

Teams often begin with permit-overrides because it makes new features work without careful rule design. As the policy grows, a deny rule is added to handle an exception, and the team expects it to win. It does not. The incident that follows is a useful lesson: algorithm choice should be made when the policy is created, not discovered after a failure.

A practical habit is to write the deny rules first and choose the algorithm that makes them absolute. Then add permit rules with confidence. This ordering produces policies that fail in the safe direction. It also makes reviews shorter, because the reviewer starts with the prohibitions.


## Final Checklist

Default to deny-overrides for any policy containing a prohibition. Use permit-overrides only when all rules in the combination scope are permits or independent justifications. Trace results through both the policy and policy set levels. Test the case where a permit and a deny both fire. Test missing attributes under the chosen algorithm. Confirm that obligations from the winning rule are returned. Document the reason for the choice and revisit it when rules are added.

## Closing Perspective

The two algorithms are mirror images, and the difference is not cosmetic. A policy that reads like a set of rules can produce opposite outcomes depending on one identifier. Treat that identifier as part of the security design. A reviewer who ignores it may approve a policy that does not do what the rule text suggests. A test that exercises the conflicting case makes the behaviour visible to everyone.


## Detailed Case Analysis

A synthetic policy governs access to a research dataset. Rule one permits researchers to read the dataset. Rule two permits auditors to read the dataset. Rule three denies access when the subject is in the restricted group. Rule four denies access when the data has not been approved for release.

Under deny-overrides, a researcher in the restricted group reading an approved dataset is denied by rule three. An auditor reading an unapproved dataset is denied by rule four. A researcher not in the restricted group reading an approved dataset is permitted. These outcomes match the intent of a policy that treats membership in the restricted group and release approval as hard conditions.

Under permit-overrides, the same first two cases would be permitted, because rule one or rule two still fires. The deny rules would be ineffective. The only way to preserve the intent with permit-overrides is to place the deny rules in a separate policy and combine policies with deny-overrides.

This example makes the abstract distinction concrete. A reviewer reading only the rules sees a sensible policy. The algorithm determines whether the prohibitions mean anything. Include the conflicting case in tests so that everyone can see the result.

## Interaction with Missing Attributes

Suppose the restricted group attribute is missing for a subject. Rule three becomes Indeterminate. Under deny-overrides with an extended Indeterminate carrying a potential deny, the engine may preserve the denial. Under permit-overrides, rule one still produces Permit and the result is Permit. The same missing data has opposite effects under the two algorithms.

This is why attribute quality and algorithm choice are linked. A policy with strict deny rules should run under deny-overrides, and its required attributes should be verified at ingestion. A missing value should not silently open access because a different rule happened to permit. Test the missing-attribute case under each algorithm used in a deployment.


## Summary of Decision Differences

The two algorithms differ whenever at least one permit and one deny rule apply to the same request. Deny-overrides returns Deny. Permit-overrides returns Permit. When only one kind of result is present, both algorithms agree. This simple fact explains why a policy can pass tests for ordinary cases and still fail on a conflict case. Include the conflict case in every test suite.

The extended Indeterminate rules add a second difference. A missing attribute that makes a deny rule indeterminate may still block access under deny-overrides, while a permit from another rule may win under permit-overrides. Test missing attributes under the algorithm actually deployed. Assumptions based on a different engine or a simplified model can be wrong.

## Choosing for a Specific Policy

Write the policy's purpose in one sentence. If the sentence contains a word such as must not, never, or prohibited, the policy contains a prohibition and should use deny-overrides. If the sentence contains only independent reasons to allow, permit-overrides may be acceptable. A sentence that mixes both concerns should be split into two policies. This is a quick test that works for most designs.


## One Last Practical Point

A policy that contains a prohibition should use deny-overrides. This one sentence prevents most mistakes in algorithm selection. When a team needs independent justifications, put them in a separate permit-only policy and combine policies with deny-overrides. The structure is easy to explain and easy to test.


## Closing Example

A payment policy permits a manager to approve and denies self-approval. Under deny-overrides, a manager who created the payment is denied. Under permit-overrides, the same request is permitted. Write this case into the test table and run it after every change. The result should never be a surprise.


## Final Note

Write the conflicting case into every test suite. A policy that contains both permit and deny rules must be tested with a request that fires both. The result should be deliberate, documented, and stable across policy changes. A team that tests only ordinary cases will discover the algorithm's behaviour during an incident rather than during review.


## Closing Reminder

A prohibition is only as strong as the algorithm that carries it. Test the conflict case and keep deny-overrides for policies that must refuse.

## References

- [XACML Version 3.0 Core Specification, Appendix C](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — NIST. September 2020, errata 10 December 2020. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
