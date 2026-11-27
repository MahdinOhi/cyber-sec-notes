---
title: Policy-Based Authorization
module: Identity and Access Management
category: Authorization
difficulty: Advanced
tags:
  - authorization
  - engineering
  - policy-as-code
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Policy-Based Authorization

> [!info]+ Key idea
>
> Policy-based authorization moves rules out of scattered handlers into a single, versioned policy that is evaluated against a decision request. The application enforces the result, while the policy stays readable, testable, and auditable.

## Introduction

Inline checks are easy to write and hard to govern. A rule buried in a handler cannot be reviewed by a policy owner or replayed by an auditor. Policy-based authorization treats rules as data. The application builds a decision request, evaluates the policy, and enforces the answer.

This note focuses on engineering patterns. [[06-Policy-Architecture-PDP-PEP]] explains the architecture, and [[08-Policy-Engines]] compares engines.

> [!note+] Policy as code
>
> Policy as code means rules live in versioned files, go through review, and are tested like software. It does not mean the rules must be written in a general-purpose programming language.

## The decision contract

A policy-based system has a stable contract between application and policy.

Input: a decision request with subject, action, object, and context.
Output: a decision, a reason, and the policy version.

```json
{
  "request": {
    "subject": {"id": "usr-1", "tenant": "north", "roles": ["reader"]},
    "action": "document.read",
    "object": {"id": "doc-9", "tenant": "north", "archived": false},
    "context": {"hour": 10}
  },
  "response": {
    "decision": "permit",
    "reason": "reader-in-tenant",
    "policyVersion": "doc-policy-4"
  }
}
```

Explanation: the reason and version make decisions explainable. Purpose: support audit and debugging.

The application must build the input from trusted sources. See [[04-Security-Context-and-Access-Policy]].

## Implementation levels

1. Embedded policy function. A Python function evaluates rules inside the process. Fast and simple.
2. Local policy file. Rules load from a versioned file at startup. Changes need a reload.
3. Local engine with signed bundles. A library such as Open Policy Agent evaluates rules distributed from a control plane.
4. Remote decision service. The application calls a policy decision point over the network.

Choose the lowest level that meets governance needs. Many teams start with level one or two and move up when policy ownership changes.

## Engineering example: versioned Python policy module

Purpose: implement a policy module with an explicit version and reasons.

Prerequisites: Python 3.11 or later in a lab.

Dependencies: Python standard library.

```python
# Synthetic policy module, no real credentials
from dataclasses import dataclass

POLICY_VERSION = "doc-policy-4"


@dataclass(frozen=True)
class DecisionRequest:
    subject_id: str
    subject_tenant: str
    roles: frozenset
    action: str
    object_tenant: str
    object_archived: bool
    hour: int


@dataclass(frozen=True)
class Decision:
    effect: str
    reason: str
    policy_version: str


def evaluate(req: DecisionRequest) -> Decision:
    def result(effect, reason):
        return Decision(effect, reason, POLICY_VERSION)

    if req.subject_tenant != req.object_tenant:
        return result("deny", "tenant-mismatch")
    if req.action not in ("document.read", "document.delete"):
        return result("deny", "action-not-covered")
    if req.object_archived:
        return result("deny", "archived-object")
    if req.action == "document.read":
        if "reader" in req.roles:
            return result("permit", "reader-in-tenant")
        return result("deny", "no-read-role")
    if "admin" in req.roles:
        return result("permit", "admin-delete")
    return result("deny", "admin-required")
```

Explanation: every branch returns a decision with a reason and version. Purpose: make decisions reproducible.

Expected output format: a `Decision` object.

Common errors: returning bare booleans; omitting the version; allowing unknown actions.

Security considerations: build the request from trusted context. Log the decision.

Limitations: no external attributes and no obligations.

Testing: cover each branch with synthetic requests. Assert exact reasons.

### Integrating with Django

```python
# Synthetic Django integration, no real credentials
from django.http import JsonResponse


def document_view(request, document_id):
    doc = Document.objects.filter(
        pk=document_id, tenant_id=request.user.tenant_id
    ).first()
    if doc is None:
        return JsonResponse({"error": "not found"}, status=404)

    decision = evaluate(
        DecisionRequest(
            subject_id=str(request.user.pk),
            subject_tenant=request.user.tenant_id,
            roles=frozenset(request.user.roles),
            action="document.read",
            object_tenant=doc.tenant_id,
            object_archived=doc.archived,
            hour=server_hour(),
        )
    )
    if decision.effect != "permit":
        return JsonResponse({"error": "forbidden"}, status=403)
    return JsonResponse({"id": doc.pk, "title": doc.title})
```

Explanation: the view builds the request from server values and enforces the decision. Purpose: keep policy out of business logic.

Expected output: 404, 403, or 200 as appropriate.

Common errors: passing `request.GET` values into the request; ignoring `decision.effect`.

## Engineering example: Rego policy

Purpose: express the same rules in a declarative language.

Prerequisites: Open Policy Agent installed in a lab.

Dependencies and installation: download OPA from the official release page.

```rego
package authz.document

default decision := {"effect": "deny", "reason": "no-matching-rule"}

decision := {"effect": "deny", "reason": "tenant-mismatch"} if {
  input.subject.tenant != input.object.tenant
}

decision := {"effect": "permit", "reason": "reader-in-tenant"} if {
  input.subject.tenant == input.object.tenant
  input.action == "document.read"
  input.object.archived == false
  "reader" in input.subject.roles
}

decision := {"effect": "deny", "reason": "admin-required"} if {
  input.action == "document.delete"
  "admin" not in input.subject.roles
}
```

Explanation: the default denies everything. Each rule sets a decision object with a reason. Purpose: show explicit reasons in a policy language.

Expected output: a JSON object with `effect` and `reason`.

Common errors: forgetting the default; overlapping rules without a conflict rule.

Security considerations: embed the policy version in the bundle metadata, not in the rule itself.

Limitations: no obligations in this example.

## Obligations and advice

A decision may include obligations that the enforcement point must carry out.

- Log the decision with full detail.
- Require step-up authentication before the action.
- Mask certain fields in the response.

Advice is optional guidance. The enforcement point may ignore advice. Distinguish the two clearly in the contract. A missed obligation can be a security failure.

```python
# Synthetic obligation handling, no real credentials
def enforce(decision, handler):
    if decision.effect != "permit":
        return deny_response(decision.reason)
    if "full-audit" in decision.obligations:
        audit.info("sensitive action policy=%s", decision.policy_version)
    return handler()
```

Explanation: the enforcement point performs the obligation before running the handler. Expected output: a denial or the handler response.

## Policy lifecycle

1. Author the policy in a versioned repository.
2. Review it with the policy owner and a security reviewer.
3. Run policy unit tests with synthetic inputs.
4. Publish a signed bundle or versioned module.
5. Deploy to enforcement points.
6. Record the policy version in decision logs.
7. Roll back if needed.

> [!important]+ Never publish unreviewed policy
>
> A single permissive rule can affect every request. Treat policy changes like production code changes.

## Testing policy

Use synthetic cases that cover every rule and every conflict.

```python
# Synthetic policy tests
import unittest


class PolicyTests(unittest.TestCase):
    def base(self, **overrides):
        values = dict(
            subject_id="usr-1", subject_tenant="north",
            roles=frozenset({"reader"}), action="document.read",
            object_tenant="north", object_archived=False, hour=10,
        )
        values.update(overrides)
        return DecisionRequest(**values)

    def test_reader_permitted(self):
        self.assertEqual(evaluate(self.base()).effect, "permit")

    def test_tenant_mismatch_denied(self):
        self.assertEqual(evaluate(self.base(object_tenant="south")).reason,
                         "tenant-mismatch")

    def test_unknown_action_denied(self):
        self.assertEqual(evaluate(self.base(action="document.export")).effect,
                         "deny")


if __name__ == "__main__":
    unittest.main()
```

Expected output: three passing tests. See [[30-Authorization-Testing]].

## Summary

Policy-based authorization moves rules into a versioned decision function or engine. Define a stable request and response contract that includes reasons and a policy version. Start with the simplest implementation that meets governance needs. Handle obligations explicitly. Manage policy as code with review, tests, signed bundles, and rollback. Log the version so past decisions can be reproduced.

## Migration from Inline Checks

Moving to policy-based authorization does not require a rewrite. A practical migration starts by extracting one domain. Define the request and response contract, replace a few inline checks with calls to the decision function, and add tests. Then expand to other domains.

Keep the contract stable during migration. If the policy function returns a decision with a reason and version from the start, later engine changes do not affect callers.

## Policy Ownership

Define who may change policy. A policy change is a security change even though it may look like configuration. Require review and a test run. Record the author in version control.

> [!important+] Treat policy denials as availability events
>
> A policy change that denies legitimate users is an incident. Monitor denial rates and roll back quickly.

## Decision Reproducibility

An auditor may ask why a request was allowed months ago. Reproducing the answer needs the request inputs, the decision, the reason, and the policy version. Keep all four in the log. Do not log secrets or unnecessary personal data.

## Common Mistakes and Misconceptions

Mistake one: changing policy directly in production.

Mistake two: omitting the policy version from logs.

Mistake three: ignoring obligations.

Mistake four: mixing business logic into policy.

## Review Questions

1. What is the decision contract?
2. How would you migrate one domain to policy-based authorization?
3. Why record the policy version?
4. What is an obligation?

## Additional Practical Example: Decision Log Record

```python
# Synthetic decision log builder, no real credentials
def log_record(request, decision):
    return {
        "subject": request.subject_id,
        "action": request.action,
        "object": request.object_id,
        "effect": decision.effect,
        "reason": decision.reason,
        "policy_version": decision.policy_version,
    }
```

Explanation: the record captures inputs and outcome.

Testing: assert all six fields are present.

## References

- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs/latest/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [Open Policy Agent Rego policy language](https://www.openpolicyagent.org/docs/latest/policy-language/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [NIST SP 800-162: Guide to Attribute Based Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
