---
title: Attribute-Based Access Control
module: Identity and Access Management
category: Authorization
difficulty: Advanced
tags:
  - authorization
  - access-control-model
  - abac
  - xacml
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Attribute-Based Access Control

> [!info]+ Key idea
>
> Attribute-based access control decides access from properties of the subject, object, action, and environment. ABAC can express fine-grained rules such as "a manager may read a record in their own region during business hours".

## Introduction

Role-based access control answers many business needs. It struggles when the decision depends on context. If a rule says "approvers may approve invoices under 5,000 in their own tenant", a pure role model would need roles for every amount band and tenant.

Attribute-based access control, shortened to ABAC, evaluates rules over attributes. NIST SP 800-162 describes the model and its benefits. XACML provides a standard policy language.

> [!note+] ABAC in one sentence
>
> ABAC grants access when a boolean expression over subject, object, action, and environment attributes evaluates to true.

## Core components

ABAC uses the following elements.

- Subject attributes. Facts about the requester, such as role, department, clearance, tenant, and employment status.
- Object attributes. Facts about the resource, such as owner, classification, tenant, and state.
- Action attributes. Facts about the operation, such as action name and method.
- Environment attributes. Facts about the request, such as time, location, device posture, and risk score.
- Policy. Rules that combine attributes into a decision.
- Attribute sources. Authoritative stores that supply values.

NIST SP 800-162 uses the term attribute authority for a source that assigns attributes. The policy engine consumes attributes but should not invent them.

## Architecture

The XACML reference architecture maps well to ABAC. The diagram shows the flow.

```mermaid
flowchart TD
  A["Request arrives at PEP"] --> B["PEP builds decision request"]
  B --> C["PDP evaluates policy"]
  C --> D["PIP retrieves subject attributes"]
  C --> E["PIP retrieves object attributes"]
  C --> F["PIP retrieves environment attributes"]
  D --> C
  E --> C
  F --> C
  G["PAP publishes policy"] --> H["Policy repository"]
  H --> C
  C --> I["Permit or deny with obligations"]
  I --> B
  B --> J{"Decision"}
  J -- Permit --> K["Resource responds"]
  J -- Deny --> L["PEP returns 403"]
```

Explanation: the PDP may ask several information points during one evaluation. Policies come from the administration point through a repository. See [[06-Policy-Architecture-PDP-PEP]].

## Policy examples

A natural-language rule:

> A user may read a document if the user is in the same tenant as the document, and the user is either the owner or a member of the readers group, and the document is not archived.

In a compact expression language, the rule becomes:

```text
permit when:
  action == "document.read"
  AND subject.tenant == object.tenant
  AND object.archived == false
  AND (subject.id == object.owner OR "reader" in subject.roles)
```

This expression is illustrative, not executable code. It shows the structure of an ABAC rule.

### XACML-style rule

A simplified XACML rule uses a target and a condition. The example below is XML-like and deliberately small.

```xml
<Rule RuleId="read-in-tenant" Effect="Permit">
  <Target>
    <AnyOf>
      <AllOf>
        <Match MatchId="urn:oasis:names:tc:xacml:1.0:function:string-equal">
          <AttributeValue DataType="...#string">document.read</AttributeValue>
          <AttributeDesignator AttributeId="action-id" DataType="...#string"/>
        </Match>
      </AllOf>
    </AnyOf>
  </Target>
  <Condition FunctionId="urn:oasis:names:tc:xacml:1.0:function:and">
    <!-- tenant equality and role checks would appear here -->
  </Condition>
</Rule>
```

Explanation: the target limits the rule to the read action. The condition would evaluate tenant equality, archive state, and role membership. The sample is abbreviated to keep it readable. Do not paste abbreviated policy into production. Use a full, validated policy.

Expected output: a permit decision when all conditions hold.

Common errors: assuming an omitted condition means allow; mixing attribute namespaces; forgetting a deny override rule.

Security considerations: treat policy as code. Validate and test it before publication.

Limitations: XACML is verbose. Many teams choose a compact language such as Rego or ALFA.

## Attribute quality

ABAC is only as good as its attributes. Three properties matter.

1. Accuracy. The attribute must reflect reality. An employment status from a nightly sync may be a day stale.
2. Authority. The attribute must come from the system that owns it. Roles belong in the authorization store, not in a client header.
3. Consistency. Names and data types must match across systems. `tenant_id` and `tenant` are different fields.

> [!warning+] Attribute poisoning
>
> If a client can supply an attribute that a policy trusts, the policy is bypassed. See [[04-Security-Context-and-Access-Policy]] and [[21-Mass-Assignment]].

## Comparing ABAC and RBAC

| Aspect | RBAC | ABAC |
|---|---|---|
| Decision basis | Role membership | Attribute expression |
| Fine-grained rules | Weak | Strong |
| Administrative change | Assign or remove roles | Change attributes or policy |
| Context awareness | Low | High |
| Complexity | Low to moderate | Moderate to high |
| Audit difficulty | Easier | Harder |
| Typical use | Job-function access | Conditional, data-aware access |

Hybrid designs are common. Roles provide the broad function. Attributes refine the decision. For example, a role determines that a user is an approver, and an attribute limits the approval to their tenant and amount band.

## Decision flow with attributes

```mermaid
flowchart TD
  A["Subject requests action on object"] --> B["Collect trusted attributes"]
  B --> C["Evaluate policy expression"]
  C --> D{"Tenant matches"}
  D -- No --> E["Deny"]
  D -- Yes --> F{"Role or ownership satisfied"}
  F -- No --> E
  F -- Yes --> G{"Object state permits action"}
  G -- No --> E
  G -- Yes --> H{"Environment conditions satisfied"}
  H -- No --> E
  H -- Yes --> I["Permit"]
```

Explanation: each condition is a gate. Any failure denies the request. The order does not change the outcome but may change which audit reason is recorded.

## Advantages and limitations

Advantages:

- Fine-grained, flexible rules.
- Context awareness without role explosion.
- Central policy that reflects business language.
- Supports dynamic separation of duties through conditions.
- Works well for multi-tenant and partner access.

Limitations:

- More complex to design and test.
- Decisions depend on many data sources.
- Harder to explain to users.
- Performance needs careful design.
- Bad attributes cause bad decisions.

## Engineering example: Python ABAC evaluator

Purpose: implement a small, closed ABAC evaluator for a document read rule.

Prerequisites: Python 3.11 or later in a lab environment.

Dependencies: Python standard library.

Installation: place the module in the application package.

```python
# Synthetic ABAC evaluator, no real credentials
from dataclasses import dataclass
from datetime import datetime


@dataclass(frozen=True)
class AbacRequest:
    subject_id: str
    subject_roles: frozenset
    subject_tenant: str
    object_owner: str
    object_tenant: str
    object_archived: bool
    action: str
    hour: int


def evaluate(req: AbacRequest):
    """Return (decision, reason). Closed policy with explicit reasons."""
    if req.subject_tenant != req.object_tenant:
        return "deny", "tenant-mismatch"
    if req.object_archived:
        return "deny", "object-archived"
    if req.action != "document.read":
        return "deny", "action-not-covered"
    owner = req.subject_id == req.object_owner
    reader = "reader" in req.subject_roles
    if not (owner or reader):
        return "deny", "role-or-ownership-missing"
    if not (8 <= req.hour < 18):
        return "deny", "outside-business-hours"
    return "permit", "all-conditions-met"
```

Explanation: the function returns a reason with the decision. Reasons support audit and debugging. The policy is closed because every path returns a decision.

Expected output format: a tuple such as `("permit", "all-conditions-met")`.

Common errors: using a local time value that drifts between services; forgetting the archive check; allowing unknown actions.

Security considerations: the caller builds the request from trusted sources. The `hour` value should come from a synchronized server clock.

Limitations: no deny override rule set and no obligations. Add them when policy complexity grows.

Testing:

```python
# Synthetic unit tests for the ABAC evaluator
import unittest


class AbacTests(unittest.TestCase):
    def base(self, **overrides):
        values = dict(
            subject_id="usr-1",
            subject_roles=frozenset({"reader"}),
            subject_tenant="north",
            object_owner="usr-9",
            object_tenant="north",
            object_archived=False,
            action="document.read",
            hour=10,
        )
        values.update(overrides)
        return AbacRequest(**values)

    def test_allowed(self):
        self.assertEqual(evaluate(self.base()), ("permit", "all-conditions-met"))

    def test_cross_tenant(self):
        self.assertEqual(evaluate(self.base(object_tenant="south"))[0], "deny")

    def test_archived(self):
        self.assertEqual(evaluate(self.base(object_archived=True))[0], "deny")

    def test_outside_hours(self):
        self.assertEqual(evaluate(self.base(hour=22))[0], "deny")

    def test_unknown_action(self):
        self.assertEqual(evaluate(self.base(action="document.export"))[0], "deny")


if __name__ == "__main__":
    unittest.main()
```

Expected output: five passing tests. See [[30-Authorization-Testing]].

## Engineering example: Rego policy

```rego
package authz.document

default allow := false

allow if {
  input.action == "document.read"
  input.subject.tenant == input.object.tenant
  input.object.archived == false
  input.hour >= 8
  input.hour < 18
  "reader" in input.subject.roles
}

allow if {
  input.action == "document.read"
  input.subject.tenant == input.object.tenant
  input.object.archived == false
  input.hour >= 8
  input.hour < 18
  input.object.owner == input.subject.id
}
```

Explanation: the first rule covers readers, the second covers owners. Both enforce tenant, archive, and time conditions. The default denies everything else.

Expected output: `allow` is true or false for a given input.

Common errors: duplicating conditions incorrectly across rules; omitting the default denial.

Limitations: no obligations and no external attribute lookup in this example.

## Summary

ABAC decides from attributes of the subject, object, action, and environment. It handles fine-grained and context-aware rules without role explosion. NIST SP 800-162 defines the model and XACML provides a standard language. Attribute accuracy, authority, and consistency determine decision quality. Hybrid RBAC plus ABAC designs are common. Keep policies closed, return reasons for audit, test every condition, and guard against attribute poisoning.

## Standards Background

NIST SP 800-162 describes ABAC and lists its benefits, including fine-grained rules and centralized control. XACML provides a standard policy language and request format. ALFA offers a compact syntax that compiles to XACML.

The standards separate policy from attribute sources. This separation is what lets an organization change a rule without changing the data store, or change a store without rewriting policy.

## Attribute Authorities

An attribute authority is the system that assigns and maintains an attribute. Examples include a directory for department, a human resources system for employment status, and an application database for record ownership.

Each attribute needs one authority. When two systems claim the same attribute, define precedence. Without precedence, decisions become dependent on which system answered first.

> [!warning+] Never let a subject assign its own authority attributes
>
> If a user can set their own department or clearance, every ABAC rule becomes optional.

## Combining Rules

ABAC policies often contain several rules that match the same request. Use a documented combining algorithm. Deny overrides is the safest default for security rules. First applicable is acceptable for clearly ordered exception lists.

Conditions should be simple enough to test individually. A rule with ten conditions has many branches. Split it into several rules with explicit reasons.

## Performance Considerations

Each attribute lookup adds latency. Cache attributes with a short time-to-live and include the subject identifier in the key. Invalidate on change. For sensitive actions, bypass the cache and read current state.

## Common Mistakes and Misconceptions

Mistake one: duplicating attributes into policy data without a refresh path.

Mistake two: using a single policy for unrelated domains.

Mistake three: omitting a default deny rule.

Mistake four: letting clients supply attributes.

Mistake five: assuming ABAC eliminates the need for object-level checks in queries.

## Review Questions

1. What is an attribute authority?
2. Why must each attribute have one authority?
3. Which combining algorithm is safest?
4. Why should conditions be split into small rules?
5. When should a cache be bypassed?

## Additional Practical Example: Reason Codes

```python
# Synthetic ABAC reason mapping, no real credentials
REASONS = {
    "tenant-mismatch": "subject and object tenants differ",
    "inactive": "subject is not active",
    "state": "object state forbids action",
}


def explain(reason):
    return REASONS.get(reason, "policy did not allow the request")
```

Explanation: reason codes map to short explanations for internal logs.

Expected output: a string.

Security considerations: do not return detailed reasons to untrusted clients.

## References

- [NIST SP 800-162: Guide to Attribute Based Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) — NIST. Accessed 2026-11-27.
- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [Open Policy Agent Rego policy language](https://www.openpolicyagent.org/docs/latest/policy-language/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [CWE-807: Reliance on Untrusted Inputs in a Security Decision](https://cwe.mitre.org/data/definitions/807.html) — MITRE. Accessed 2026-11-27.
