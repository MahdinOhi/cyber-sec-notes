---
title: Policy Engines
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - policy-engine
  - xacml
  - opa
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Policy Engines

> [!info]+ Key idea
>
> A policy engine evaluates rules against a decision request and returns an answer. It turns policy from prose into executable logic. Choose an engine whose language, performance, and audit features match the problem.

## Introduction

Writing authorization rules as prose is easy. Enforcing them consistently is hard. A policy engine is software that takes a request and a set of rules and produces a decision. It may run as a library inside an application or as a network service.

Policy engines range from small Python helpers to full standards-based systems. This note explains what an engine does, how it evaluates rules, what combining algorithms are, and how to choose one. [[06-Policy-Architecture-PDP-PEP]] shows where an engine sits in the architecture.

> [!note]+ Engine versus framework
>
> A framework such as Django permissions provides storage and helpers. A policy engine evaluates arbitrary rules against arbitrary input. Some products do both.

## What a policy engine does

A policy engine performs four jobs.

1. Parse rules into an internal representation.
2. Match a decision request against rule targets.
3. Evaluate conditions using attributes from the request and from information points.
4. Combine matching rule results into one decision.

The input is a structured decision request. The output is a decision, often with obligations or advice. Standard XACML decisions are `permit`, `deny`, `not-applicable`, and `indeterminate`.

Engines differ in expressiveness. Simple engines support role checks. Rich engines support arithmetic, set operations, time comparisons, and external data lookups. More expressiveness adds power and risk. A complex rule is harder to test and easier to get wrong.

## Rule structure

A typical rule has a target and a condition.

- The target says which requests the rule applies to. Example: action is `invoice.approve`.
- The condition says whether the rule permits or denies. Example: subject tenant equals object tenant and subject role is `approver`.
- The effect is the outcome when the condition is true: permit or deny.

Rules are grouped into policies. Policies are grouped into policy sets. A policy set may apply different combining algorithms at each level.

### Combining algorithms

When several rules match, the engine must combine them. XACML defines several algorithms. Common ones include:

| Algorithm | Behavior | Typical use |
|---|---|---|
| Deny overrides | Any deny produces deny | Security-critical policies |
| Permit overrides | Any permit produces permit | permissive feature flags |
| First applicable | First matching rule wins | Ordered exception lists |
| Only one applicable | Decision defined only if exactly one rule applies | Strict validation |
| Ordered deny overrides | Deny overrides in a fixed order | Deterministic audits |

Deny overrides is the safest default. It ensures that a specific denial cannot be cancelled by a broad allowance.

> [!warning]+ Permit overrides can hide mistakes
>
> A permissive algorithm means one bad rule can open access. Use it only when the rule set is small and fully reviewed.

## Evaluation flow

The diagram shows the internal flow of an engine.

```mermaid
flowchart TD
  A["Decision request"] --> B["Validate request schema"]
  B --> C{"Schema valid"}
  C -- No --> D["Return indeterminate"]
  C -- Yes --> E["Find policies whose target matches"]
  E --> F["Evaluate each matching rule condition"]
  F --> G["Collect rule effects"]
  G --> H["Apply combining algorithm"]
  H --> I{"Final decision"}
  I -- Permit --> J["Return permit with obligations"]
  I -- Deny --> K["Return deny"]
  I -- Not applicable --> K
  I -- Indeterminate --> K
```

Explanation: an invalid request produces `indeterminate`, which the enforcement point treats as deny. No matching policy produces `not-applicable`, also treated as deny. Only an explicit permit allows the request. This closed behavior is essential.

## Engine families

### Standards-based engines

XACML is the OASIS standard for access control policy. It defines the request and response format, the policy structure, combining algorithms, and a reference architecture. It is precise and verbose. It fits large enterprises that need formal policy exchange between products.

ALFA is a compact language that compiles to XACML. It keeps the standard semantics with less XML.

### General-purpose policy engines

Open Policy Agent, often shortened to OPA, uses the Rego language. It evaluates structured input against rules and returns structured output. It is widely used in cloud-native systems, Kubernetes admission control, and application authorization.

Rego supports data documents as well as policy rules. That lets a policy join request attributes with a small local dataset. Use this carefully. Large or sensitive datasets belong in a dedicated information point, not duplicated into policy data.

### Code-level engines

Many applications implement a small engine in their own language. A Python function that checks roles and tenant is a policy engine in the functional sense. This is acceptable when rules are simple and centralized.

The risk with code-level engines is scattering decisions across handlers. Keep them in one module, give them typed inputs, and write unit tests.

### Cloud provider engines

Cloud platforms provide policy languages such as AWS Identity and Access Management policy syntax and Azure role-based access control. These are engines with platform-specific semantics. Do not assume rules port directly between them.

## Choosing an engine

Ask these questions before choosing.

1. Who writes policy? Administrators prefer declarative languages. Developers may prefer code.
2. How often does policy change? Frequent change favors a paper-based external engine with versioning.
3. What decisions are needed? Simple role checks need little machinery. Conditional rules need an expressive engine.
4. What is the latency budget? A local library is fast. A network service adds a call.
5. Is audit reproducibility required? Standards-based engines provide clear decision records.
6. What skills exist in the team? An unfamiliar language raises the chance of policy bugs.

> [!important]+ Start simple
>
> Use the smallest engine that enforces the rule correctly. A well-tested Python helper is better than a complex engine nobody understands.

## Engineering example: a small Python engine

Purpose: implement a closed, testable policy evaluator with deny precedence.

Prerequisites: Python 3.11 or later in a lab environment.

Dependencies: Python standard library only.

Installation: no extra packages. Save the module in the application package.

```python
# Synthetic policy engine, no real credentials
from dataclasses import dataclass


@dataclass(frozen=True)
class DecisionRequest:
    subject_tenant: str
    subject_roles: frozenset
    action: str
    object_tenant: str
    object_owner: str
    subject_id: str


def evaluate(req: DecisionRequest) -> str:
    """Return 'permit' or 'deny'. Deny overrides are applied first."""
    if req.subject_tenant != req.object_tenant:
        return "deny"

    if req.action == "invoice.delete":
        return "permit" if "admin" in req.subject_roles else "deny"

    if req.action == "invoice.read":
        owner = req.subject_id == req.object_owner
        reader = "reader" in req.subject_roles
        return "permit" if owner or reader else "deny"

    # Unknown actions are denied by default.
    return "deny"
```

Explanation: the request is frozen so rules cannot mutate inputs. The tenant condition applies to every action. Delete requires an admin role. Read allows the owner or a reader. Any unknown action is denied.

Expected output format: the string `permit` or `deny`.

Common errors: returning `permit` at the end as a catch-all; comparing roles from a client-supplied list; omitting the tenant check on one branch.

Security considerations: the caller must build `DecisionRequest` from trusted context only. Log the request fields and the decision, excluding secrets.

Limitations: no obligations, no time conditions, and no external attributes. Add them as separate rules with tests.

Testing with the built-in test framework:

```python
# Synthetic unit tests for the policy engine
import unittest


class PolicyEngineTests(unittest.TestCase):
    def base(self, **overrides):
        values = dict(
            subject_tenant="north",
            subject_roles=frozenset({"reader"}),
            action="invoice.read",
            object_tenant="north",
            object_owner="usr-9",
            subject_id="usr-1",
        )
        values.update(overrides)
        return DecisionRequest(**values)

    def test_reader_in_tenant_allowed(self):
        self.assertEqual(evaluate(self.base()), "permit")

    def test_cross_tenant_denied(self):
        self.assertEqual(evaluate(self.base(object_tenant="south")), "deny")

    def test_delete_requires_admin(self):
        self.assertEqual(evaluate(self.base(action="invoice.delete")), "deny")
        req = self.base(action="invoice.delete", subject_roles=frozenset({"admin"}))
        self.assertEqual(evaluate(req), "permit")

    def test_unknown_action_denied(self):
        self.assertEqual(evaluate(self.base(action="invoice.export")), "deny")


if __name__ == "__main__":
    unittest.main()
```

Explanation: each test covers one rule branch. The `base` helper reduces repetition and keeps synthetic values in one place. Expected output: four passing tests.

## Engineering example: OPA evaluation

Purpose: show a network-style policy evaluation with Rego.

Prerequisites: OPA installed locally in a lab.

Dependencies and installation: download the OPA binary from the official release page and place it on the path.

```rego
package authz

default allow := false

deny if {
  input.subject.tenant != input.object.tenant
}

allow if {
  not deny
  input.action == "invoice.read"
  "reader" in input.subject.roles
}
```

Explanation: the `deny` rule fires on a tenant mismatch. The `allow` rule requires no deny and a reader role. Why write deny separately? It makes the security rule explicit and easy to test.

Command to evaluate with synthetic input:

```bash
# Synthetic input file for local evaluation
cat > /tmp/lab-input.json <<'EOF'
{
  "action": "invoice.read",
  "subject": {"id": "usr-1", "tenant": "north", "roles": ["reader"]},
  "object": {"id": "inv-1", "tenant": "north"}
}
EOF
opa eval --data policy.rego --input /tmp/lab-input.json 'data.authz.allow'
```

Purpose: evaluate the policy against a synthetic request. Expected output format: a JSON array with a boolean result. Common errors: incorrect package path in the query; input file with a client-supplied role.

Security considerations: the enforcement point builds the input. Never accept a full decision request from a client.

Limitations: this local command is for learning. Production uses a running OPA instance and a controlled policy distribution pipeline.

## Summary

A policy engine parses rules, matches requests, evaluates conditions, and combines results into a decision. Use deny overrides for security rules and treat `not-applicable` and `indeterminate` as deny. Choose between standards-based, general-purpose, code-level, and cloud engines based on authors, change frequency, latency, audit needs, and team skills. Start with the smallest engine that works. Keep policy inputs trusted, version policies, and test every rule branch with synthetic data.

## Evaluation Semantics in Detail

An engine first matches rule targets, then evaluates conditions. A target is a quick filter on action or resource type. A condition is a full expression over attributes. Separating targets from conditions improves performance because many rules can be discarded without evaluating expressions.

When several rules match, the combining algorithm decides the result. Deny overrides is the safest choice. First applicable is efficient but sensitive to rule order. Permit overrides is convenient for optional features but dangerous for security policy.

`Not-applicable` and `indeterminate` deserve special handling. `Not-applicable` means the engine found no rule for the request. `Indeterminate` means evaluation failed. Both should be treated as deny by the enforcement point.

## Expressiveness Tradeoffs

A more expressive engine can evaluate arithmetic, sets, time, and external data. Each added feature increases the chance of a policy bug. A rule with nested conditions is harder to review than a simple role check.

Choose expressiveness to match the problem. If the rule is "admin may delete", use a role check. If the rule involves tenant, state, amount, and time, use an expressive engine.

> [!note+] Keep policy small
>
> A short rule that a reviewer can understand is safer than a clever rule that compresses many conditions.

## Engine Selection Examples

| Scenario | Suitable engine | Reason |
|---|---|---|
| Web application with job roles | Framework permissions | Simple and local |
| Multi-service tenant rules | Rego with signed bundles | Shared policy, local evaluation |
| Regulated cross-organization exchange | XACML | Standard request and response model |
| Cloud platform resources | Provider policy language | Native integration |

## Common Mistakes and Misconceptions

Mistake one: embedding secrets in policy files. Policies are widely copied. Keep secrets in a vault.

Mistake two: allowing policy to call arbitrary external APIs. This creates latency and a new attack surface.

Mistake three: using permit overrides for a security rule.

Mistake four: deploying policy without tests. A single typo can change many decisions.

Mistake five: omitting the default deny rule.

Mistake six: treating engine output as final without checking obligations.

## Review Questions

1. What is the difference between a rule target and a condition?
2. When is deny overrides preferable to first applicable?
3. How should an enforcement point handle `not-applicable`?
4. Why does expressiveness increase risk?
5. Name two scenarios where a standards-based engine fits.
6. Why should policy files never contain secrets?

## Additional Practical Example: Conflict Resolution

```python
# Synthetic conflict resolution, no real credentials
def combine(effects):
    if "deny" in effects:
        return "deny"
    if "permit" in effects:
        return "permit"
    return "deny"
```

Explanation: deny wins over permit. No matching effect denies.

Expected output: `permit` or `deny`.

Testing: assert deny wins for mixed effects and no effects produce deny.

## References

- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs/latest/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [Open Policy Agent Rego policy language](https://www.openpolicyagent.org/docs/latest/policy-language/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [NIST SP 800-162: Guide to Attribute Based Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
