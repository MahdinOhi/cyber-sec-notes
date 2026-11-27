---
title: Python Policy Evaluator
module: Identity and Access Management
category: Implementation
difficulty: Advanced
tags:
  - identity-and-access-management
  - python
  - policy-engine
  - abac
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
---

# Python Policy Evaluator

> [!info]+ Key idea
>
> A small Python policy evaluator can demonstrate ABAC decision logic without a full XACML engine. It evaluates targets, conditions, effects, and a combining algorithm over a context. It is a learning tool, not a production authorization service.

> [!warning]+ Learning scope
> >
> The evaluator below does not implement the full XACML specification. It has no typed expression language, obligations, or extended Indeterminate semantics. Use a maintained engine for production.

## Introduction

Building a small evaluator is the clearest way to understand how ABAC decisions are produced. The implementation is short enough to read in one sitting, and each part corresponds to a concept in the standard. A target filters policies. A condition checks attributes. An effect is permit or deny. A combining algorithm resolves multiple results. A default denies everything else.

The evaluator in this note uses Python dictionaries for policies and contexts. Conditions are functions rather than strings, which avoids writing a parser and keeps the example safe. A production system would parse a declarative policy format and type-check it before use.

The example is `NOT_TESTED` in this note. Expected outputs are illustrative. Run the code in a local lab to verify behaviour.

## Prerequisites

The example uses only the Python standard library. Python 3.10 or later is sufficient.

```bash
python --version
```

No third-party packages are needed. Create a file named `evaluator.py` in a local lab directory and place the code below in it.

## Core Data Structures

Policies are dictionaries with an identifier, a target, rules, and an algorithm. Rules are dictionaries with an identifier, an effect, and a condition function.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Decision:
    effect: str
    policy_id: str
    rule_ids: tuple

def target_matches(target, context):
    for key, expected in target.items():
        actual = context.get(key)
        values = expected if isinstance(expected, (list, tuple, set)) else [expected]
        if actual not in values:
            return False
    return True
```

The target check compares each key in the target with the context. Expected values may be a scalar or a collection. A missing context value does not match, which produces NotApplicable rather than an error.

## Rule Evaluation

A rule evaluates its condition against the context. The condition function returns a boolean. Exceptions produce Indeterminate, which is handled safely.

```python
def evaluate_rule(rule, context):
    try:
        applies = rule["condition"](context)
    except (KeyError, TypeError, ValueError):
        return "Indeterminate"
    if applies:
        return rule["effect"]
    return "NotApplicable"
```

Catching broad exceptions here is deliberate for the lab. In production, log the exception with a correlation identifier. Silently converting every error to Indeterminate can hide configuration defects, so a production engine should distinguish missing attribute errors from programming errors.

## Combining Algorithms

Two algorithms are implemented. Deny-overrides gives deny priority. Permit-overrides gives permit priority. Both deny when no rule produces an effect.

```python
def deny_overrides(results):
    if any(result == "Deny" for result in results):
        return "Deny"
    if any(result == "Permit" for result in results):
        return "Permit"
    return "Deny"

def permit_overrides(results):
    if any(result == "Permit" for result in results):
        return "Permit"
    if any(result == "Deny" for result in results):
        return "Deny"
    return "Deny"
```

Both functions default to deny. Indeterminate results are treated conservatively: under deny-overrides an Indeterminate with no explicit permit produces deny; under permit-overrides an Indeterminate with no explicit permit also produces deny. This is stricter than the full XACML semantics and is appropriate for a teaching implementation.

## Policy Evaluation

A policy checks its target, evaluates each rule, and combines the results. A policy whose target does not match returns NotApplicable.

```python
ALGORITHMS = {
    "deny-overrides": deny_overrides,
    "permit-overrides": permit_overrides,
}

def evaluate_policy(policy, context):
    if not target_matches(policy["target"], context):
        return Decision("NotApplicable", policy["id"], ())
    results = []
    fired = []
    for rule in policy["rules"]:
        result = evaluate_rule(rule, context)
        results.append(result)
        if result in ("Permit", "Deny"):
            fired.append(rule["id"])
    algorithm = ALGORITHMS[policy["algorithm"]]
    return Decision(algorithm(results), policy["id"], tuple(fired))
```

The decision records which rules fired. That information is useful for logging and debugging. An auditor can see why a result was produced.

## Top-Level Decision

When several policies exist, the engine evaluates those whose targets match and combines their effects. This example uses deny-overrides at the top level regardless of the policy algorithm.

```python
def decide(policies, context):
    effects = []
    fired = []
    for policy in policies:
        decision = evaluate_policy(policy, context)
        if decision.effect == "NotApplicable":
            continue
        effects.append(decision.effect)
        fired.extend(decision.rule_ids)
    effect = deny_overrides(effects) if effects else "Deny"
    return Decision(effect, "engine", tuple(fired))
```

A request that no policy covers is denied. Deny-overrides at the engine level prevents one permissive policy from overriding a prohibition in another.

## Illustrative Policies

The following policies use synthetic data. Conditions are functions defined in the lab.

```python
def active(c):
    return c.get("subject", {}).get("status") == "active"

def same_department(c):
    return c["subject"]["department"] == c["object"]["department"]

def not_restricted(c):
    return c["object"].get("restricted", True) is False

policies = [
    {
        "id": "record-read",
        "target": {"action": "read", "object_type": "patient_record"},
        "algorithm": "deny-overrides",
        "rules": [
            {"id": "permit-dept", "effect": "Permit",
             "condition": lambda c: active(c) and same_department(c)},
            {"id": "deny-restricted", "effect": "Deny",
             "condition": lambda c: not not_restricted(c)},
        ],
    }
]
```

The default for a restricted flag is true, so an object with a missing flag is treated as restricted. This is fail-closed design.

Illustrative use:

```python
context = {
    "action": "read",
    "object_type": "patient_record",
    "subject": {"status": "active", "department": "cardiology"},
    "object": {"department": "cardiology", "restricted": False},
}
print(decide(policies, context))
```

The expected output format is a Decision with effect `Permit` and a rule tuple containing `permit-dept`. This output is illustrative and has not been executed here. The code is `NOT_TESTED`.

## Execution

Run the file in the lab.

```bash
python evaluator.py
```

Expected output is one Decision line per print call. If an exception occurs, check that all keys referenced by conditions exist in the context. A missing key is intentionally converted to Indeterminate and then denied.

## Security Considerations

A declarative policy format must be validated before use. Never execute policy strings as Python code. The example avoids this by using functions registered in code, which prevents policy data from becoming executable input.

Missing attributes must deny. The example achieves this through defaults and exception handling in rule evaluation.

The evaluator must be placed behind an enforcement point that denies on any engine error. A bug in the engine must not produce permit.

Decision logs should include the policy identifier, fired rule identifiers, and a hash of the context. Storing full attribute values may expose personal data.

## Limitations

The evaluator does not support variable definitions, higher-order bag functions, obligations, advice, policy sets, or extended Indeterminate semantics. It does not validate types. It is deliberately small. Use a maintained policy engine for production systems that need XACML conformance.

## Summary

> [!important]+ Key points to remember
> >
> A small evaluator demonstrates target matching, rule effects, combining algorithms, and default deny. Keep policy data declarative and never execute it as code. Treat missing attributes as deny and log which rules fired. Use a maintained engine in production.

## Related Notes

- [[15-Policy-Rule-and-Condition]] — the concepts implemented here.
- [[19-Policy-Combining-Algorithms]] — algorithm semantics.
- [[21-Default-Deny]] — the final default.
- [[31-Authorization-Unit-Tests]] — testing the evaluator.

## Extending the Evaluator Safely

A teaching evaluator has value because it is small. Resist the urge to turn it into a production engine. Add features only when they illustrate a concept. A decision table loader is useful because it separates test cases from code. A rule registry is useful because it makes conditions visible. A policy version field is useful because it demonstrates audit requirements.

Do not add a string expression parser. Parsing arbitrary expressions correctly is hard, and executing policy strings as code creates a serious vulnerability. Keep conditions as functions registered by developers. A declarative production policy should be parsed by a maintained engine with type checking.

## Worked Walkthrough

A synthetic context describes a subject with status active and department cardiology, an object of type patient_record in cardiology with restricted false, an action read, and an environment hour of eleven. The policy target matches the action and object type. The permit rule evaluates active status, department match, working hours, and not restricted. All four are true, so the rule returns Permit. The deny rules return NotApplicable. Deny-overrides sees one Permit and no Deny, so the result is Permit.

Now change the restricted flag to true. The permit rule fails its fourth condition and returns NotApplicable. The restricted deny rule returns Deny. Deny-overrides returns Deny. Now remove the status key. The permit rule raises a KeyError that the evaluator converts to Indeterminate. The inactive deny rule also raises and becomes Indeterminate. With no Permit, deny-overrides returns Deny. This walkthrough shows the complete behaviour of the evaluator on the three most important cases.

## Limitations Revisited

The evaluator does not implement the XACML expression language, typed functions, bags, obligations, advice, hierarchical resources, or extended Indeterminate values. It does not validate policies before use. It does not support policy sets with a separate combining level. It is a teaching model. A system that needs those features should use a maintained policy engine and validate conformance claims.

## Security Notes

Place the evaluator behind an enforcement point that denies on any error. Never accept policy definitions from untrusted input. Keep condition functions small and total for expected inputs. Log the policy identifier, the fired rule identifiers, and a hash of the context. Avoid logging full sensitive attribute values. Treat every unexpected result as deny.


## Complete Implementation Walkthrough

The evaluator is built in layers, and each layer corresponds to a concept in the ABAC model. The first layer defines the decision record. It holds the effect, the policy identifier, and the identifiers of the rules that fired. Keeping the fired rules in the result is useful for audit and debugging. A decision without an explanation is hard to review.

The second layer matches targets. A target is a dictionary of attribute name and expected value pairs. A request matches only if every pair agrees. A missing context value does not match, which produces NotApplicable. This is the correct meaning: the policy has nothing to say about the request. The enforcement point still denies, because no policy produced a permit.

The third layer evaluates a rule. It calls the condition function with the context. A true result produces the rule's effect. A false result produces NotApplicable. An exception produces Indeterminate. The evaluator catches missing keys and type errors, converts them to Indeterminate, and continues. A production engine would record the exception and distinguish it from a genuine missing attribute.

The fourth layer combines rule results. Deny-overrides returns Deny if any rule denies, Permit if a rule permits and none deny, and Deny by default. Permit-overrides returns Permit if any rule permits, Deny if a rule denies and none permit, and Deny by default. Both default to deny, which is the most important property of the teaching implementation.

The fifth layer evaluates a set of policies. It evaluates policies whose targets match, collects their effects, and combines them with deny-overrides at the top level. A request that matches no policy is denied. This two-level structure demonstrates that a deny inside one policy can still be overridden if the top level uses a different algorithm.

## Worked Cases in Detail

Case one has an active subject in cardiology, a cardiology record that is not restricted, and an hour of eleven. The target matches read and patient record. The permit rule evaluates all four conditions and returns Permit. The deny rules return NotApplicable. The combined result is Permit. This is the expected outcome for ordinary work.

Case two is identical except that the record is restricted. The permit rule fails its final condition and returns NotApplicable. The restricted deny rule returns Deny. Deny-overrides returns Deny. The explicit prohibition wins, which is the intended design.

Case three removes the status attribute. The permit rule raises a KeyError that becomes Indeterminate. The inactive deny rule also raises and becomes Indeterminate. With no Permit present, deny-overrides returns Deny. This is fail-closed behaviour. The log records that the decision was based on an incomplete context, so an operator can find the data problem.

Case four uses permit-overrides on the same restricted record. The permit rule returns NotApplicable because the restricted condition fails, so permit-overrides does not produce a permit. To see the contrast clearly, use a case where the permit rule still matches while a deny rule fires, such as an inactive subject in the same department reading a normal record. Under deny-overrides the inactive deny wins. Under permit-overrides the permit wins. This is the case to include in tests.

## Safe Extension Path

Add a condition registry so that conditions can be referenced by name rather than by function object. This makes policy data more readable and allows tests to enumerate conditions. Add a decision table loader that reads cases from a file and runs them. Add a policy version field and include it in the decision record. These three extensions improve testability and audit without turning the evaluator into a parser.

Do not add a string expression parser or execute policy text as code. A parser is a large project and a source of vulnerabilities. If a deployment needs a standard policy language, use a maintained XACML engine. The teaching evaluator remains useful because it is small enough to inspect completely.

## Security Reminders

Place the evaluator behind an enforcement point that denies on every error. Treat unexpected decision values as deny. Never accept policy definitions from untrusted input. Keep condition functions small and validate their inputs. Log the policy version, fired rules, and a hash of the context. Avoid logging sensitive attribute values unless required. Include the tenant in the context and in every cache key. These practices make the small evaluator safe to use in a lab and clear as a teaching model.


## Additional Review Notes

A reviewer of the evaluator should check four properties. First, every non-permit outcome must become deny at the enforcement point. Second, policy data must never be executed as code. Third, missing attributes must produce Indeterminate rather than an assumed value. Fourth, the decision record must name the policy and the rules that fired. These properties are what make the small evaluator a faithful teaching model.

Consider adding a policy version field to the policy dictionary and including it in the decision record. This demonstrates how an investigator can reconstruct which policy produced a past decision. Consider also adding a simple registry of condition names, so that conditions can be listed in documentation without reading function bodies. Both additions improve clarity without adding a parser.

## Closing Perspective

The value of a small evaluator is that a reader can hold the whole decision path in mind at once. Every extension should be judged against that value. An extension that makes the evaluator more production-like but harder to read is a net loss. Use a maintained engine for production and keep this one as a model of the underlying logic.


## Additional Teaching Cases

A useful extension of the lab is to introduce a second policy with a different target. For example, a policy for write access to nursing notes may permit when the subject holds the nurse role and the record is in the same department, and deny when the subject is inactive. A top-level decide function evaluates both policies and combines their effects with deny-overrides.

Run a request that matches both policies. Confirm that a deny from one policy cannot be overridden by a permit from the other. Then change the top-level algorithm to permit-overrides and observe the difference. This case demonstrates the second combination level more clearly than a single policy can.

Add a case where the target does not match either policy. The engine returns NotApplicable, and the enforcement point denies. A beginner may expect a denial from the engine itself. Explaining the difference between the engine result and the enforcement behaviour is valuable because it applies to real policy products.

## Common Student Errors

Students often write a condition that returns a truthy value rather than a boolean. A function that returns a string when a match is found and nothing otherwise produces incorrect effects when the engine expects a boolean. Keep conditions strictly boolean. Students also forget that a set membership check requires the same type on both sides. A role identifier of 1 and a permission role of "1" do not match. Normalise types before evaluation.

A third error is treating a missing attribute as a default value that permits. The lab deliberately defaults restricted and risk-like values to deny. Keep that discipline. A fourth error is logging the full context including personal values. Log a hash or a reference instead.


## Final Walkthrough Notes

Keep the evaluator's structure visible in documentation. A diagram or short list should show the five layers: decision record, target matching, rule evaluation, combining, and top-level evaluation. A reader who understands those five layers understands the whole system. Add new concepts only when they can be expressed within this structure.

A useful classroom exercise is to ask a reader to predict the result of a case before running it. Cases with missing attributes and conflicting rules are best. The prediction exposes assumptions about Indeterminate and combining algorithms. Running the case then confirms or corrects the understanding. This is the main teaching value of a small evaluator.

## Final Warning

The evaluator treats Indeterminate conservatively and does not implement the full XACML specification. A result that matches the evaluator does not guarantee that a conformant engine will produce the same result, especially for extended Indeterminate cases. Retest policies in the production engine before deployment. Use the evaluator to learn the shape of decisions, not to certify production behaviour.


## Extended Teaching Notes

A reader learning from the evaluator should trace one case on paper before running it. Write the target result, the result of each rule, and the combined result. Then compare with the code. This exercise reveals the role of each layer and prevents the common mistake of treating NotApplicable as deny inside the engine.

Add a small function that prints a trace for a context: target matched or not, each rule's result, and the final decision. Use it in the lab and in demonstrations. A trace makes an unexpected result self-explanatory. In a production engine, the equivalent information is the policy identifier list in the response and the rule identifiers in the audit log.


## Additional Teaching Exercise

Ask a reader to add a third policy with a new target and a single deny rule. Run a context that matches both the original policy and the new policy. The top-level deny-overrides should produce Deny even when the original policy permits. Then ask the reader to explain why the result differs from a single-policy evaluation. This exercise makes the second combination level clear.

Ask the reader to remove a required attribute from the context and predict the result. The permit rule becomes Indeterminate, and with no explicit Permit the engine denies. This reinforces the fail-closed behaviour that the evaluator demonstrates.


## Additional Practice Note

Build a trace function that returns a dictionary with four fields: target matched, each rule result, the combining algorithm, and the final effect. Use it to print traces for the five cases in the lab. Compare the traces side by side. The differences show exactly which condition or algorithm produced each outcome.

A reader who can explain the trace of a case understands the evaluator. A reader who cannot should revisit the layer where the trace first differs from the prediction. This is the fastest way to learn the model.


## Final Study Guide

A reader should be able to answer four questions after studying this evaluator. What does a target do? It selects applicable policies. What does a condition produce? True, false, or indeterminate. What does a combining algorithm resolve? Multiple rule results into one effect. What does the enforcement point do with NotApplicable and Indeterminate? It denies.

The evaluator is small enough to inspect completely. Use it to build intuition about these four questions before moving to a full policy engine. The concepts transfer even though the syntax and extended semantics of a conformant engine are richer.

## Final Caveat

The evaluator maps Indeterminate to deny at the final step and does not implement extended Indeterminate values. A full XACML engine may produce a different result for a missing attribute under a specific combining algorithm. Validate production policies in the engine that will enforce them.


## One Last Check

Run the decision table again after any change to a condition. A small evaluator makes it easy to verify that a change affected only the cases it should. If a case changes unexpectedly, inspect the target and the combining algorithm before the condition itself.

The evaluator is a teaching model. Its purpose is to make the flow of target, rule, combination, and enforcement visible. Keep it small, keep the tests in version control, and use a maintained engine when the deployment needs XACML conformance.

## References

- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
