---
title: Access Control Model Comparison
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - access-control-model
  - comparison
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Access Control Model Comparison

> [!info]+ Key idea
>
> No single access control model fits every problem. DAC favors flexibility, MAC favors assurance, RBAC favors administration, ABAC favors context, ReBAC favors relationships, and capabilities favor least authority. Good systems combine them.

## Introduction

The previous notes described six models: discretionary access control, mandatory access control, role-based access control, attribute-based access control, relationship-based access control, and capability-based security. This note compares them and gives a practical selection guide.

> [!note]+ Models are tools
>
> A model is a way of structuring decisions. Real systems usually layer several models. For example, RBAC may decide the function, ABAC may add tenant and time conditions, and an operating system MAC layer may protect the files that hold the data.

## Quick comparison

| Model | Decision basis | Central control | Fine-grained | Delegation | Main strength | Main weakness |
|---|---|---|---|---|---|---|
| DAC | Owner ACL | Low | Moderate | Easy | Collaboration | Rights propagate freely |
| MAC | Labels and rules | High | High | Not allowed | Assurance | Complex to run |
| RBAC | Role membership | Moderate | Low to moderate | Admin only | Simple administration | Role explosion |
| ABAC | Attribute expression | High | High | Admin only | Context awareness | Complexity and data quality |
| ReBAC | Relationship graph | High | High | Easy | Sharing structures | Traversal and consistency |
| Capabilities | Unforgeable token | Moderate | High | Easy by passing token | Least authority | Revocation after copy |

## Detailed comparison

### Flexibility

DAC and ReBAC are the most flexible for end users. A user can grant access without administrator involvement. That flexibility is useful in collaboration tools and risky in regulated environments.

MAC is the least flexible. An administrator controls labels and policy. Users cannot override them. This rigidity is the point.

RBAC sits in the middle. Administrators assign roles. Users cannot change permissions but may hold several roles.

ABAC flexibility depends on attribute authorities. If users can change attributes, ABAC behaves like DAC. Keep attribute changes under control.

### Administrative cost

RBAC has the lowest day-to-day cost when roles are stable. Adding a user means assigning one or two roles.

DAC has low setup cost but high long-term cost. ACL entries accumulate on objects across the estate.

ABAC and ReBAC need a data platform. The policy or graph must be maintained, versioned, and monitored.

MAC has the highest cost. Labels, categories, and policy require specialist work.

### Assurance

MAC provides the strongest assurance because users cannot override policy. Formal models such as Bell-LaPadula and Biba give clear properties to verify.

ABAC can provide strong assurance when attribute sources are authoritative and policies are tested. Its assurance drops when attributes are stale or client supplied.

RBAC assurance depends on role design and separation of duties. Audits focus on role assignments.

DAC assurance is limited by the number of owners who configure ACLs correctly.

Capabilities give strong confinement when authority is narrow, but revocation can weaken assurance.

### Performance

ACL checks and role checks are fast because they are local. ABAC may involve several attribute lookups. ReBAC may traverse a graph. A central PDP adds a network call to every design that uses one.

Mitigations include caching with input hashes, short time-to-live values, and local evaluation of signed policy bundles. Current-state checks remain necessary for sensitive actions.

### Auditability

RBAC is easiest to audit. A report of user-role assignments explains most decisions.

DAC requires collecting ACLs from every object.

ABAC requires recording the attribute values and policy version used in each decision.

ReBAC requires the graph revision and the path that produced a decision.

Capabilities require token issuance, use, and revocation records.

### User experience

RBAC and DAC are familiar to users. ABAC can feel arbitrary when a request is denied for a condition the user cannot see, such as a risk score. Explain denials with reasons.

Capability URLs are convenient but opaque. Users may share them widely, which expands access unintentionally.

## Selection guide

The diagram below is a simplified decision tree. It is a thinking aid, not a substitute for requirements analysis.

```mermaid
flowchart TD
  A["What drives the decision"] --> B{"Need to enforce mandatory labels"}
  B -- Yes --> C["Use MAC"]
  B -- No --> D{"Are decisions mostly job function"}
  D -- Yes --> E["Use RBAC"]
  D -- No --> F{"Are relationships central"}
  F -- Yes --> G["Use ReBAC"]
  F -- No --> H{"Do conditions depend on context"}
  H -- Yes --> I["Use ABAC"]
  H -- No --> J{"Is authority delegated as a token"}
  J -- Yes --> K["Use capabilities"]
  J -- No --> L["Start with RBAC plus deny by default"]
```

Explanation: start with the simplest model that expresses the rule. Most business applications begin with RBAC and add ABAC conditions for tenant, state, and time. MAC is reserved for high-assurance needs.

## Layering models

A realistic enterprise design layers several models.

1. Operating system layer. MAC or hardened DAC protects files and processes.
2. Network layer. Firewalls and service mesh identities limit which services can talk.
3. Application layer. RBAC decides which function a user may call.
4. Data layer. ABAC conditions enforce tenant, owner, and classification rules on records.
5. Sharing layer. ReBAC manages folder and team sharing.
6. Token layer. Capabilities or sender-constrained tokens carry authority between services.

Each layer should deny by default. A failure in one layer should not grant access.

> [!important]+ Avoid contradictory layers
>
> If one layer allows an action and another denies it, the result must be deny. Document the precedence rule. Deny overrides is the safe choice.

## Common mistakes

1. Using RBAC alone for object-level authorization. A role does not identify which record belongs to the user. See [[18-IDOR-and-BOLA]].
2. Encoding tenant in role names. This causes role explosion. Use an attribute instead.
3. Treating a capability URL as private forever. URLs leak. Add expiry.
4. Letting clients supply attributes. This creates attribute poisoning.
5. Assuming hiding a UI element enforces a model. It does not. See [[25-Permission-Middleware]].
6. Copying a policy from another system without validating attribute names.
7. Choosing MAC for a problem that needs collaboration. Users will create workarounds.

## Practical example: hybrid decision function

Purpose: combine RBAC, ABAC, and object ownership in one closed decision function.

Prerequisites: Python 3.11 or later in a lab.

Dependencies: Python standard library.

```python
# Synthetic hybrid evaluator, no real credentials
from dataclasses import dataclass


@dataclass(frozen=True)
class HybridRequest:
    roles: frozenset
    subject_tenant: str
    object_tenant: str
    object_owner: str
    subject_id: str
    action: str
    archived: bool


def decide(req: HybridRequest) -> str:
    """RBAC for function, ABAC for tenant and state, ownership for record."""
    required = {
        "document.read": "reader",
        "document.delete": "admin",
    }
    role = required.get(req.action)
    if role is None:
        return "deny"
    if role not in req.roles:
        return "deny"
    if req.subject_tenant != req.object_tenant:
        return "deny"
    if req.archived and req.action != "document.read":
        return "deny"
    if req.action == "document.read":
        owner = req.subject_id == req.object_owner
        return "permit" if owner or "reader" in req.roles else "deny"
    return "permit"
```

Explanation: the required role map enforces function-level authorization. Tenant and archive checks add ABAC conditions. The read branch adds ownership. Every unknown path denies.

Expected output format: `permit` or `deny`.

Common errors: allowing unknown actions; checking tenant after the decision; using roles from a client.

Security considerations: build the request from a trusted security context. Log the reason in production.

Limitations: no relationship traversal and no revocation check.

Testing: write cases for each action, a cross-tenant request, an archived object, and an unknown action. Assert exact outcomes.

## Summary

DAC optimizes collaboration, MAC optimizes assurance, RBAC optimizes administration, ABAC optimizes context, ReBAC optimizes relationships, and capabilities optimize least authority. Choose the simplest model that expresses the rule, then layer models where risks differ. Deny by default at every layer and define precedence for conflicting results. Watch for role explosion, attribute poisoning, stale capabilities, and the false sense of security from UI hiding. Test the combined decision with synthetic cases.

## Layering in Practice

A layered design assigns each model to the layer where it fits best. The operating system uses MAC or hardened DAC to protect files. The network limits which services communicate. The application uses RBAC for functions and ABAC for record conditions. A sharing layer uses ReBAC. Tokens carry narrow capabilities between services.

Each layer denies by default. If one layer has a bug, another still protects the data. This is defense in depth applied to authorization.

> [!important+] Define precedence
>
> If an upper layer allows and a lower layer denies, the result must be deny. Document this rule and test it.

## Selection Questions in Detail

Ask who owns the policy. If business analysts own rules, choose a declarative language. If developers own rules, a code-level helper is practical.

Ask how often rules change. Frequent change favors an external engine with versioning. Rare change favors local code.

Ask what the data looks like. If relationships drive access, ReBAC fits. If conditions drive access, ABAC fits. If job functions drive access, RBAC fits.

Ask about audit. Regulated environments need decision records with policy versions and reasons. Choose a design that can produce them.

## Cost of Complexity

Every additional model adds concepts that operators must understand. A system with RBAC, ABAC, ReBAC, and capabilities can be correct but hard to troubleshoot. Keep the model set minimal. Add a model only when a concrete requirement cannot be met by the existing one.

## Common Mistakes and Misconceptions

Mistake one: choosing the most powerful model by default.

Mistake two: layering models with contradictory precedence.

Mistake three: using role names to encode tenant or location.

Mistake four: assuming a platform model covers business rules.

Mistake five: skipping tests for the combined decision.

## Review Questions

1. Which model fits job-function access?
2. Which model fits conditional context rules?
3. Which model fits nested team sharing?
4. Why is deny overrides important across layers?
5. Why should the model set stay minimal?

## Additional Practical Example: Layer Evaluator

```python
# Synthetic layered decision, no real credentials
def layered_decide(rbac_result, abac_result, mac_result):
    results = [rbac_result, abac_result, mac_result]
    if "deny" in results:
        return "deny"
    return "permit" if all(r == "permit" for r in results) else "deny"
```

Explanation: any layer can deny. Purpose: enforce deny precedence across models.

Expected output: `permit` or `deny`.

Testing: assert deny wins in each single-layer failure case.

## References

- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [NIST SP 800-162: Guide to Attribute Based Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) — NIST. Accessed 2026-11-27.
- [NIST RBAC resources](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Accessed 2026-11-27.
- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [Google Zanzibar paper](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/) — Google Research. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) — OWASP. Accessed 2026-11-27.
