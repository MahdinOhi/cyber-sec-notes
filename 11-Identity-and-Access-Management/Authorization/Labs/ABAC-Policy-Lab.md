---
title: ABAC Policy Lab
module: Identity and Access Management
category: Authorization
difficulty: Advanced
tags:
  - authorization
  - lab
  - abac
  - policy
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# ABAC Policy Lab

> [!info]+ Key idea
>
> In this lab you build a small attribute-based policy evaluator. You will see how subject, object, action, and environment attributes combine into a decision, and how a stale or poisoned attribute changes the result.

> [!warning]+ Authorized practice
>
> Work only in the isolated lab with synthetic attributes. Never feed real employee data, real tokens, or production policy into this lab.

## Lab Title

Attribute-Based Access Control Policy Lab

## Objective

By the end of this lab you will be able to:

1. Build a typed decision request from trusted attributes.
2. Implement a closed ABAC policy with explicit reason codes.
3. Explain the roles of PEP, PDP, PIP, and PAP in a local setup.
4. Demonstrate the effect of stale and injected attributes.
5. Write unit tests for every policy branch.

## Difficulty

Advanced. You need Python functions, dataclasses, and unit tests. Familiarity with [[13-Attribute-Based-Access-Control]] helps.

## Estimated Duration

100 minutes.

## Prerequisites

- Python 3.11 or later.
- A local code editor.
- Reading of [[04-Security-Context-and-Access-Policy]] and [[06-Policy-Architecture-PDP-PEP]].
- Completion of [[12-Role-Based-Access-Control]] is helpful for comparison.

## Environment

Create a folder named `abac-lab` in an isolated directory.

```text
abac-lab/
  policy.py
  test_policy.py
```

All values are synthetic. No external service or network access is required.

## Required Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.11+ | Runtime and test runner | Install from python.org |
| Text editor | Edit source files | Any local editor |
| Terminal | Run commands | Built into the operating system |

No third-party packages are required.

## Setup Instructions

```bash
mkdir -p ~/abac-lab
cd ~/abac-lab
touch policy.py test_policy.py
python3 --version
```

Explanation: the commands create the lab folder and files, then print the Python version.

Expected output format: a line such as `Python 3.11.9`. This is illustrative, not captured evidence.

Common errors: running from the wrong directory when importing `policy`. Change into `abac-lab` first.

## Test Identities

| User ID | Tenant | Roles | Department | Employment |
|---|---|---|---|---|
| usr-alice | north | reader | finance | active |
| usr-bob | north | reader | finance | active |
| usr-carol | south | reader | finance | active |
| usr-dave | north | approver | finance | active |
| usr-erin | north | reader | finance | inactive |

Synthetic documents:

| Document | Tenant | Owner | Archived | Classification |
|---|---|---|---|---|
| doc-1 | north | usr-alice | false | internal |
| doc-2 | north | usr-bob | false | internal |
| doc-3 | south | usr-carol | false | internal |
| doc-4 | north | usr-alice | true | internal |

## Step-by-Step Procedure

1. Define a frozen dataclass for the decision request.
2. Define a frozen dataclass for the decision with a reason and version.
3. Implement a `PIP` function that returns current attributes from a synthetic dictionary.
4. Implement a `PDP` function that evaluates a closed policy.
5. Implement a `PEP` wrapper that builds the request from trusted values.
6. Write tests for every rule and conflict.
7. Inject a stale role and confirm the decision changes.
8. Inject a client-supplied attribute and confirm the safe PEP ignores it.

The diagram shows the local architecture.

```mermaid
flowchart TD
  A["Test caller acts as PEP"] --> B["PIP returns current attributes"]
  B --> C["PEP builds frozen decision request"]
  C --> D["PDP evaluates policy rules"]
  D --> E["Decision with reason and policy version"]
  E --> F{"Effect"}
  F -- Permit --> G["PEP returns allow"]
  F -- Deny --> H["PEP returns deny"]
  I["PAP holds versioned policy module"] --> D
```

Explanation: the test caller plays the role of policy enforcement point. The information point supplies attributes. The decision point evaluates rules. The administration point is the versioned policy module. See [[06-Policy-Architecture-PDP-PEP]].

## Commands and Code

### Policy and decision types

Purpose: define typed inputs and outputs so a decision is reproducible.

Prerequisites: Python 3.11 or later.

Dependencies: Python standard library.

Installation: no extra packages.

```python
# policy.py - synthetic ABAC lab, no real credentials
from dataclasses import dataclass

POLICY_VERSION = "abac-lab-1"


@dataclass(frozen=True)
class DecisionRequest:
    subject_id: str
    subject_tenant: str
    roles: frozenset
    department: str
    employment_active: bool
    action: str
    object_id: str
    object_tenant: str
    object_owner: str
    object_archived: bool
    classification: str
    hour: int


@dataclass(frozen=True)
class Decision:
    effect: str
    reason: str
    policy_version: str
```

Explanation: frozen dataclasses prevent mutation after creation. Purpose: ensure the policy sees stable inputs.

Expected output format: instances that print their fields.

### Policy information point

```python
# Synthetic attribute source, no real data
ATTRIBUTES = {
    "usr-alice": {"tenant": "north", "roles": frozenset({"reader"}),
                  "department": "finance", "active": True},
    "usr-bob": {"tenant": "north", "roles": frozenset({"reader"}),
                "department": "finance", "active": True},
    "usr-carol": {"tenant": "south", "roles": frozenset({"reader"}),
                  "department": "finance", "active": True},
    "usr-dave": {"tenant": "north", "roles": frozenset({"approver"}),
                 "department": "finance", "active": True},
    "usr-erin": {"tenant": "north", "roles": frozenset({"reader"}),
                 "department": "finance", "active": False},
}

DOCUMENTS = {
    "doc-1": {"tenant": "north", "owner": "usr-alice",
              "archived": False, "classification": "internal"},
    "doc-2": {"tenant": "north", "owner": "usr-bob",
              "archived": False, "classification": "internal"},
    "doc-3": {"tenant": "south", "owner": "usr-carol",
              "archived": False, "classification": "internal"},
    "doc-4": {"tenant": "north", "owner": "usr-alice",
              "archived": True, "classification": "internal"},
}


def pip_subject(subject_id):
    return ATTRIBUTES.get(subject_id)


def pip_object(object_id):
    return DOCUMENTS.get(object_id)
```

Explanation: the PIP returns current attributes from synthetic dictionaries. In production this would read an authoritative store.

Common errors: accepting attributes from the caller instead of the PIP; returning a default attribute set for unknown subjects.

### Decision point

```python
# Synthetic ABAC policy, no real credentials
def pdp_evaluate(req: DecisionRequest) -> Decision:
    def result(effect, reason):
        return Decision(effect, reason, POLICY_VERSION)

    subject = pip_subject(req.subject_id)
    obj = pip_object(req.object_id)

    if subject is None or obj is None:
        return result("deny", "unknown-subject-or-object")
    if not req.employment_active:
        return result("deny", "inactive-subject")
    if req.subject_tenant != req.object_tenant:
        return result("deny", "tenant-mismatch")
    if req.action not in ("document.read", "document.delete"):
        return result("deny", "action-not-covered")
    if req.object_archived and req.action != "document.read":
        return result("deny", "archived-object")
    if req.action == "document.read":
        owner = req.subject_id == req.object_owner
        if owner or "reader" in req.roles:
            return result("permit", "reader-or-owner-in-tenant")
        return result("deny", "no-read-relationship")
    if "admin" in req.roles:
        return result("permit", "admin-delete")
    return result("deny", "admin-required")
```

Explanation: every path returns a decision with a reason and a version. The tenant rule applies to all actions. Inactive subjects are denied. Archived objects cannot be deleted.

Expected output format: a `Decision` object.

Common errors: returning permit at the end; checking tenant after role; forgetting the active flag.

Security considerations: attributes come from the PIP, not from the caller. See [[04-Security-Context-and-Access-Policy]].

### Enforcement point

```python
# Synthetic PEP that builds a request from trusted values, no real secrets
def pep_request(subject_id, action, object_id, hour, client_attributes=None):
    """Build a decision request. Ignore client-supplied attributes."""
    subject = pip_subject(subject_id)
    obj = pip_object(object_id)
    if subject is None or obj is None:
        # Fail closed when attributes are unavailable.
        return Decision("deny", "attribute-lookup-failed", POLICY_VERSION)
    req = DecisionRequest(
        subject_id=subject_id,
        subject_tenant=subject["tenant"],
        roles=subject["roles"],
        department=subject["department"],
        employment_active=subject["active"],
        action=action,
        object_id=object_id,
        object_tenant=obj["tenant"],
        object_owner=obj["owner"],
        object_archived=obj["archived"],
        classification=obj["classification"],
        hour=hour,
    )
    return pdp_evaluate(req)
```

Explanation: the PEP ignores `client_attributes`. This defends against attribute poisoning.

Expected output format: a decision.

Common errors: merging `client_attributes` into the request; using local time from the caller.

### Unit tests

```python
# test_policy.py - synthetic tests, no real credentials
import unittest
from policy import pep_request, pdp_evaluate, DecisionRequest, Decision


class AbacTests(unittest.TestCase):
    def test_owner_can_read(self):
        self.assertEqual(
            pep_request("usr-alice", "document.read", "doc-1", 10).effect,
            "permit",
        )

    def test_cross_tenant_denied(self):
        self.assertEqual(
            pep_request("usr-carol", "document.read", "doc-1", 10).reason,
            "tenant-mismatch",
        )

    def test_inactive_subject_denied(self):
        self.assertEqual(
            pep_request("usr-erin", "document.read", "doc-1", 10).reason,
            "inactive-subject",
        )

    def test_archived_delete_denied(self):
        self.assertEqual(
            pep_request("usr-alice", "document.delete", "doc-4", 10).reason,
            "archived-object",
        )

    def test_delete_requires_admin(self):
        self.assertEqual(
            pep_request("usr-alice", "document.delete", "doc-1", 10).reason,
            "admin-required",
        )

    def test_client_attribute_injection_ignored(self):
        injected = {"roles": frozenset({"admin"}), "tenant": "south"}
        decision = pep_request(
            "usr-alice", "document.delete", "doc-1", 10, injected
        )
        self.assertEqual(decision.reason, "admin-required")

    def test_unknown_object_fails_closed(self):
        self.assertEqual(
            pep_request("usr-alice", "document.read", "doc-99", 10).reason,
            "attribute-lookup-failed",
        )


if __name__ == "__main__":
    unittest.main()
```

Explanation: the tests cover tenant, active status, archive state, role requirements, injection, and missing objects.

Expected output format: seven passing tests.

### Running the tests

```bash
cd ~/abac-lab
python3 -m unittest -v
```

Purpose: run the suite.

## Expected Results

- Seven tests pass.
- The owner reads a document in the same tenant.
- A cross-tenant read is denied with reason `tenant-mismatch`.
- An inactive reader is denied with reason `inactive-subject`.
- Deleting an archived object is denied.
- A reader cannot delete a document.
- A crafted client attribute does not change the decision.
- An unknown object fails closed.

## Technical Explanation

ABAC evaluates a boolean expression over attributes. The policy in this lab checks six conditions in a fixed order. The order does not change allow or deny, but it determines the reason code recorded in logs.

The PIP separates attribute retrieval from policy. That separation lets you change an attribute source without editing rules. It also creates a clear trust boundary. Anything that comes from the caller is not an attribute; it is an input that must be validated.

The PEP builds the request. In this lab it deliberately ignores `client_attributes`. A real system would build the request from a verified session or token and current store values. If the client could set `roles`, every rule would be meaningless.

The decision includes a policy version. A log with the version lets an auditor reproduce a past decision even after the policy changes.

This lab uses a local function as the decision point. A larger system might replace `pdp_evaluate` with a policy engine call. The request and response contract would stay the same. See [[08-Policy-Engines]] and [[28-Policy-Based-Authorization]].

## Verification

1. Run the suite and confirm seven passing tests.
2. Change `usr-erin` to active in `ATTRIBUTES` and rerun. The inactive test should fail.
3. Restore the value.
4. Add `admin` to `usr-alice` roles and confirm the delete test changes. Restore it.
5. Confirm no test contains a real name or real credential.
6. Confirm `pep_request` does not merge client attributes into the request.

These checks prove that tests read the same attribute source as the policy.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: policy` | Wrong working directory | Change into `abac-lab` |
| Injection test fails | Client attributes are merged | Remove the merge in `pep_request` |
| Cross-tenant test permits | Tenant condition omitted | Restore the tenant check |
| Inactive test permits | Active flag not checked | Restore the employment check |
| Frozen instance error | Code mutates request fields | Build a new request instead |

## Security Considerations

- Keep all attributes synthetic.
- Never accept roles, tenant, or active status from a client.
- Fail closed when attribute lookup fails.
- Record reason and policy version in logs.
- Use a current-state lookup for sensitive actions; cached attributes can be stale.
- Do not log the full request if it contains personal data.
- Treat policy changes as code changes with review and tests.

## Cleanup

```bash
cd ~
rm -rf ~/abac-lab
```

Explanation: remove the lab directory when finished. Only run this when you no longer need the files.

## Review Questions

1. Why does the PEP ignore client-supplied attributes?
2. What is the difference between a PIP and a policy repository?
3. Why does each decision include a reason code?
4. What would happen if an unknown action returned permit?
5. How would you add a business-hours rule using the existing `hour` field?
6. Why is a frozen request useful for testing?
7. How would caching attributes affect the inactive-subject rule?

### Extension: Business Hours Rule

Add a rule that denies sensitive actions outside business hours. The request already carries an `hour` field. Insert the check after the tenant condition and before the role condition.

1. Add a constant defining the allowed hour range.
2. Add a branch that returns a reason of `outside-hours`.
3. Add a test with hour 22 and an admin role.
4. Confirm the denial reason is `outside-hours`, not `admin-required`.

This extension shows that condition order changes the reason code but not the final decision. See [[04-Security-Context-and-Access-Policy]].

### Extension: Deny Override

Add a rule that denies an action for archived objects even when the subject is an admin. Currently the policy denies archived writes for everyone. Move the archive check before the role check so the reason is consistent for all subjects.

Then add a second deny rule for a synthetic classification label of `restricted`. Apply a deny-overrides combination: if any deny condition matches, deny regardless of permit rules.

```python
# Synthetic deny override helper for the extended lab
def combine(effects):
    if "deny" in effects:
        return "deny"
    if "permit" in effects:
        return "permit"
    return "deny"
```

Explanation: deny wins, and no effect denies. Purpose: make conflict handling explicit.

Expected output: `permit` or `deny`.

### Observability Extension

Emit a decision event for every test case with subject, action, object, effect, reason, and policy version. Confirm that two different synthetic subjects produce different events. See [[31-Authorization-Audit-Logging]].

### Discussion Questions with Guidance

Question one asks why the PEP ignores client attributes. Guidance: attributes are authority inputs; a client that can set them can grant itself permission.

Question two asks how a stale role affects a decision. Guidance: a cached reader role may keep access after removal. Use short caches or current-state reads.

Question three asks why the decision includes a version. Guidance: audit can reproduce a past decision after policy changes.

### What This Lab Does Not Cover

The lab does not implement a full XACML engine, obligations, or distributed policy distribution. It also does not show a real attribute authority. Those topics belong in [[08-Policy-Engines]] and [[06-Policy-Architecture-PDP-PEP]].

The in-memory dictionaries do not model transactions or concurrency. A production system needs authoritative stores and careful cache invalidation.

### Self-Assessment

Explain aloud how subject, object, action, and environment attributes combine, why attribute authority matters, and why fail closed is safer than fail open. Revisit [[13-Attribute-Based-Access-Control]] if any point is unclear.

## References

- [NIST SP 800-162: Guide to Attribute Based Access Control](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf) — NIST. Accessed 2026-11-27.
- [OASIS XACML 3.0 Core specification](https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html) — OASIS. Accessed 2026-11-27.
- [Open Policy Agent documentation](https://www.openpolicyagent.org/docs/latest/) — Cloud Native Computing Foundation. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Python dataclasses documentation](https://docs.python.org/3/library/dataclasses.html) — Python Software Foundation. Accessed 2026-11-27.
- [CWE-807: Reliance on Untrusted Inputs in a Security Decision](https://cwe.mitre.org/data/definitions/807.html) — MITRE. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
