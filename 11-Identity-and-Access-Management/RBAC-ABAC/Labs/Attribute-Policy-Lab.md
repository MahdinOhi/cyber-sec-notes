---
title: Attribute Policy Lab
module: Identity and Access Management
category: RBAC and ABAC Labs
difficulty: Intermediate
tags:
  - identity-and-access-management
  - lab
  - abac
  - policy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/162/upd2/final
  - https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
---

# Attribute Policy Lab

> [!info]+ Key idea
>
> This lab evaluates synthetic ABAC policies against synthetic requests. It demonstrates target matching, conditions, deny-overrides, missing attributes, and the difference between a role check and an attribute check.

> [!warning]+ Authorized practice
> >
> Use only the synthetic identities and policies in this lab. Do not connect the code to a real directory or production policy store.

## Lab Title

Attribute Policy Lab — evaluating subject, object, action, and environment attributes with a small Python engine.

## Objective

By the end of this lab you can build a request context, write rules as condition functions, apply a deny-overrides combining algorithm, explain why missing attributes deny, and compare RBAC and ABAC decisions for the same request.

## Difficulty

Intermediate. You should be comfortable with Python dictionaries and functions. Review [[12-ABAC-Fundamentals]] before starting.

## Estimated Duration

90 to 120 minutes.

## Prerequisites

- Completion of [[12-ABAC-Fundamentals]] and [[15-Policy-Rule-and-Condition]].
- Python 3.10 or later.
- A local working directory.

## Environment

Create a directory named `iam-abac-lab`. The lab uses no external services. All attribute values are synthetic and are defined directly in the script.

## Required Tools

- Python 3.10 or later.
- A text editor.
- A terminal.

## Setup Instructions

Create the directory and verify Python.

```bash
mkdir iam-abac-lab
cd iam-abac-lab
python --version
```

Create a file named `abac_lab.py` and add the code from the following sections.

## Test Identities

All identities are synthetic. No credentials are used.

| Subject ID | Department | Status | Role |
|---|---|---|---|
| s-8001 | cardiology | active | clinician |
| s-8002 | radiology | active | clinician |
| s-8003 | cardiology | inactive | clinician |

Objects are synthetic patient records with departments and a restricted flag.

## Step-by-Step Procedure

1. Define a request context builder that takes subject, object, action, and environment values.
2. Define condition functions for active status, same department, working hours, and restricted records.
3. Create a policy with a target, permit and deny rules, and deny-overrides.
4. Evaluate a request that should permit.
5. Evaluate a restricted record request that should deny.
6. Evaluate a request with a missing status attribute.
7. Change the combining algorithm to permit-overrides and observe the result for the restricted record.
8. Add a role requirement as a second check and compare with the RBAC decision.
9. Record a decision table of all cases.
10. Complete the verification checklist.

## Commands and Code

Part one defines helper functions for attributes. Each condition returns a boolean or raises a key error when data is missing.

```python
def is_active(c):
    return c["subject"]["status"] == "active"

def same_department(c):
    return c["subject"]["department"] == c["object"]["department"]

def working_hours(c):
    return 8 <= c["environment"]["hour"] < 18

def not_restricted(c):
    return c["object"].get("restricted", True) is False
```

Part two defines the engine. Target matching uses exact values. Rule evaluation converts errors into Indeterminate. Deny-overrides is implemented with a default deny.

```python
def target_matches(target, context):
    return all(context.get(k) == v for k, v in target.items())

def evaluate_rule(rule, context):
    try:
        applies = rule["condition"](context)
    except (KeyError, TypeError, ValueError):
        return "Indeterminate"
    return rule["effect"] if applies else "NotApplicable"

def deny_overrides(results):
    if "Deny" in results:
        return "Deny"
    if "Permit" in results:
        return "Permit"
    return "Deny"

def permit_overrides(results):
    if "Permit" in results:
        return "Permit"
    if "Deny" in results:
        return "Deny"
    return "Deny"

ALGORITHMS = {
    "deny-overrides": deny_overrides,
    "permit-overrides": permit_overrides,
}
```

Part three defines the policy. The permit rule requires four conditions. Two deny rules make prohibitions explicit.

```python
policy = {
    "id": "clinical-read",
    "target": {"action": "read", "object_type": "patient_record"},
    "algorithm": "deny-overrides",
    "rules": [
        {"id": "permit-clinical", "effect": "Permit",
         "condition": lambda c: is_active(c) and same_department(c)
         and working_hours(c) and not_restricted(c)},
        {"id": "deny-restricted", "effect": "Deny",
         "condition": lambda c: not not_restricted(c)},
        {"id": "deny-inactive", "effect": "Deny",
         "condition": lambda c: not is_active(c)},
    ],
}

def decide(policy, context):
    if not target_matches(policy["target"], context):
        return "NotApplicable"
    results = [evaluate_rule(rule, context) for rule in policy["rules"]]
    return ALGORITHMS[policy["algorithm"]](results)
```

Part four builds contexts and runs cases.

```python
def context(status="active", department="cardiology",
            restricted=False, hour=11, include_status=True):
    subject = {"department": department}
    if include_status:
        subject["status"] = status
    return {
        "action": "read",
        "object_type": "patient_record",
        "subject": subject,
        "object": {"department": "cardiology", "restricted": restricted},
        "environment": {"hour": hour},
    }

cases = [
    ("normal", context()),
    ("restricted", context(restricted=True)),
    ("different department", context(department="radiology")),
    ("outside hours", context(hour=20)),
    ("inactive", context(status="inactive")),
    ("missing status", context(include_status=False)),
]
for name, ctx in cases:
    print(name, decide(policy, ctx))
```

Part five changes the algorithm for the restricted case.

```python
permissive = dict(policy)
permissive["algorithm"] = "permit-overrides"
print("restricted under permit-overrides:",
      decide(permissive, context(restricted=True)))
```

Part six adds a role requirement as a hybrid check.

```python
def hybrid_decision(ctx, granted_roles):
    role_ok = "clinician" in granted_roles
    return role_ok and decide(policy, ctx) == "Permit"

print("hybrid with role:", hybrid_decision(context(), {"clinician"}))
print("hybrid without role:", hybrid_decision(context(), set()))
```

## Expected Results

The expected decisions are as follows. The output is illustrative and has not been executed in this note.

- normal: Permit
- restricted: Deny
- different department: Deny
- outside hours: Deny
- inactive: Deny
- missing status: Deny
- restricted under permit-overrides: Permit
- hybrid with role: True
- hybrid without role: False

The restricted case is the most important. The same policy produces opposite results under the two algorithms. That difference shows why algorithm choice is a security decision.

## Technical Explanation

Target matching filters requests before rules are evaluated. A request for a different action or object type returns NotApplicable. In a full engine, NotApplicable becomes deny at the enforcement point because no policy permitted the request.

Rule evaluation converts a missing attribute into Indeterminate. The missing status case produces Indeterminate from the permit rule and from the inactive deny rule. Under deny-overrides with no explicit Permit, the result is Deny. This is fail-closed behaviour.

The restricted case shows the power of the combining algorithm. Under deny-overrides, the explicit deny rule wins. Under permit-overrides, the permit rule wins because it also matched. A team that intended restricted records to be absolutely blocked must not use permit-overrides in the same policy.

The hybrid check demonstrates that role and attributes are conjunctive in a safe design. A subject must hold the role and satisfy the attribute policy. Treating them as alternatives would weaken the model.

## Verification

Confirm the following.

- The normal case permits.
- Every other case under deny-overrides denies.
- The restricted case flips to Permit under permit-overrides.
- The hybrid check denies when the role is absent.
- No real data appears in the script.
- Missing attributes deny rather than permit.

## Troubleshooting

If every case denies, check that the object department and subject department use the same spelling and case. If the restricted case permits under deny-overrides, check that the deny condition is correct; `not not_restricted` is true when the object is restricted. If a missing status case raises an exception, check that the condition catches KeyError. If the algorithm change has no effect, confirm that the copy of the policy uses the new algorithm value.

## Security Considerations

Attributes must come from trusted sources in a real system. This lab defines them in code, which is safe for learning but not for production. A request must never supply its own department or status. Use deny-overrides when the policy contains prohibitions. Include an explicit status check in every policy. Treat missing attributes as deny. Test both permit and deny paths before deployment.

## Cleanup

Delete the lab directory when finished.

```bash
cd ..
Remove-Item -Recurse -Force iam-abac-lab
```

## Review Questions

1. Why does a missing status attribute produce Deny rather than an error response?
2. What is the effect of changing the algorithm to permit-overrides?
3. Why are explicit deny rules more durable than relying on the absence of a permit?
4. How does the hybrid check differ from a pure attribute decision?
5. Why must attributes come from trusted sources?
6. What would happen if a request supplied its own department value?

### Extended Observation

Add a new condition that requires the environment network to equal `corporate`. Run the normal case with `corporate` and again with `guest`. Confirm that the second case denies. Then add a missing network value and confirm that it also denies. This exercise shows how environment attributes extend a policy without creating new roles.

Next, change the subject department in the context to a value with different capitalisation, such as `Cardiology`. Observe that the strict comparison denies. In a real system, values would be normalised at ingestion. This demonstrates why attribute vocabularies must be controlled and why a policy should not fix data problems.

### Discussion Points

Consider which of the four attribute categories each condition in the policy uses. Subject status and department are subject attributes. The restricted flag is an object attribute. The action and object type are action attributes. The hour is an environment attribute. A well-structured policy uses all four categories clearly. Consider also what would happen if the client supplied the hour. A client could choose a value inside the allowed window, so the value must come from a trusted clock.

Now consider the missing status case. The engine returns Indeterminate, and the enforcement point denies. A teammate suggests treating a missing status as active to reduce support tickets. Discuss why that is unsafe. A terminated account whose attribute failed to synchronise would still have access. The correct fix is to improve the data feed, not to relax the policy.

### Further Practice

Add a second policy with a different target, such as write access to a nursing note. Give it a permit rule requiring the clinician role and a deny rule for inactive subjects. Add a top-level decision function that evaluates both policies and combines their effects with deny-overrides. Run a case that matches both policies to confirm that a deny in one cannot be overridden by a permit in the other.

Register every attribute used by both policies in a small registry dictionary with a name, type, source, and owner. Write a validation function that checks that every context used in tests contains all required attributes. This is a simple form of the governance described in the attribute sources note.


### Final Reflection

The policy in this lab is short, but it exercises the main ideas: targets, conditions, explicit deny rules, combining algorithms, and fail-closed handling of missing attributes. A production policy has more conditions and more attributes, but the same structure. When a decision surprises you, decompose it the way this lab did: check the target, then each rule, then the combining result, then the attribute sources.


### Extra Practice: Decision Logging

Extend the decide function so that it returns both the effect and the identifiers of the rules that fired. Print the result for each case in the table. Confirm that the normal case names the permit rule and that the restricted case names the deny rule. This is the information an investigator needs when a decision is questioned.

Add a policy version identifier and include it in the result. Change the version and rerun the table to confirm that results are unchanged. A version change with changed results would indicate that the policy itself changed, which should be caught by tests before deployment.


### Extra Practice: Two Policies and a Policy Set

Create a second policy for a different action, such as write access to a nursing note. Give it a permit rule requiring an active nurse in the same department and a deny rule for inactive subjects. Write a top-level function that evaluates both policies and combines their effects with deny-overrides. Run a case whose context matches both policies and confirm that a deny from either policy wins.

Now change the top-level algorithm to permit-overrides and rerun the same case. The result should change. Record the two outcomes and explain why. This small exercise makes the two-level combination concrete and connects the lab to the combining algorithms notes.


### Final Reflection on Missing Data

The missing status case in this lab is the most important one. A real system will occasionally lack an attribute. The correct behaviour is Indeterminate at the engine and deny at the enforcement point. A policy that assumes every value exists will produce false permits when a source fails. Add missing-value cases to every decision table.


### Additional Practice

Add a fourth policy condition that requires the subject to hold the clinician role. Treat the role as an additional attribute in the context. Run a case where every attribute condition holds but the role is absent and confirm denial. Then run a case where the role is present but a condition fails and confirm denial. The two cases demonstrate that role and attributes are conjunctive in a safe hybrid design.


### Additional Practice Note

Introduce a subject attribute with two values, such as two departments. Write a condition that requires any value to match the object department and test it with one matching and one non-matching value. Then change the condition to require all values to match and observe the different result. Multi-valued attributes are common in real directories, and the difference between any and all is a frequent source of policy errors.


### Final Lab Note

A policy decision is only as good as the context it receives. In this lab the context was written by hand, which makes every value known. In a real system the context is assembled from several sources, and the hardest problems are missing, stale, or unverified values. Keep the lab's habit of testing missing values when moving to a real deployment.

The difference between deny-overrides and permit-overrides observed in this lab is the most important result. The same rules and the same context produced opposite decisions under different algorithms. Record the chosen algorithm in the policy and test the conflicting case. A reviewer who ignores the algorithm has not reviewed the policy.


### Final Exercises

Create a decision table with eight rows for the policy used in this lab. Cover the normal permit, each deny rule, a missing attribute, an out-of-range hour, a department mismatch, and a case with two failures at once. Predict every result before running the code. Compare predictions with outputs and explain any difference.

Next, add an explicit subject role condition to the permit rule. Re-run the table and add two rows: one with all attribute conditions satisfied but no role, and one with the role but a failed condition. Confirm that both deny. This is the conjunctive pattern used in hybrid systems.

Finally, change the combining algorithm to permit-overrides and re-run the restricted record case where both rules fire. Record the flipped result and explain why. This single observation is the clearest evidence that algorithm choice belongs in the security design.

## References

- [SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://csrc.nist.gov/pubs/sp/800/162/upd2/final) — NIST. January 2014, updated 2 August 2019. Accessed 2026-11-27.
- [XACML Version 3.0 Core Specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS Standard. 22 January 2013. Accessed 2026-11-27.
- [[30-Python-Policy-Evaluator]] — the evaluator pattern used in this lab.
- [INCITS 359-2012 summary on the NIST RBAC project](https://csrc.nist.gov/projects/role-based-access-control) — NIST/INCITS. 29 May 2012. Accessed 2026-11-27.
- [OWASP Cheat Sheet Series: Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [RFC 3198, Terminology for Policy-Based Management](https://www.rfc-editor.org/rfc/rfc3198) — IETF. November 2001. Accessed 2026-11-27.
