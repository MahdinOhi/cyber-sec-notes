---
title: RBAC System Lab
module: Identity and Access Management
category: Authorization
difficulty: Intermediate
tags:
  - authorization
  - lab
  - rbac
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# RBAC System Lab

> [!info]+ Key idea
>
> In this lab you build a small role-based access control system with synthetic users, roles, and permissions. You then prove with tests that each user can perform only the actions their roles allow.

> [!warning]+ Authorized practice
>
> Use only the isolated lab environment and synthetic identities described here. Do not connect this lab to a production directory, identity provider, or real user data.

## Lab Title

Role-Based Access Control System Lab

## Objective

By the end of this lab you will be able to:

1. Define roles and permissions in a small Python application.
2. Assign synthetic users to roles and evaluate decisions.
3. Demonstrate function-level and object-level checks.
4. Write unit tests that prove role behavior.
5. Explain why role design affects separation of duties.

## Difficulty

Intermediate. You need basic Python and familiarity with functions, classes, and unit tests.

## Estimated Duration

90 minutes. Allow extra time if you are new to Python testing.

## Prerequisites

- Python 3.11 or later installed.
- A local code editor.
- Completion of [[12-Role-Based-Access-Control]] and [[05-Access-Decision-Flow]].
- Reading of [[02-Subject-Object-Action-and-Permission]] for the four-part model.

## Environment

Use a local folder named `rbac-lab` in an isolated directory. The lab runs entirely on your machine. No network service is required.

```text
rbac-lab/
  rbac.py
  test_rbac.py
  README.txt
```

Each file is synthetic and created by you. No real credentials or personal data appear.

## Required Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.11+ | Runtime and test runner | Install from python.org |
| Text editor | Edit source files | Any local editor |
| Terminal | Run commands | Built into the operating system |

No third-party Python packages are needed. The standard library `unittest` module is sufficient.

## Setup Instructions

1. Create a directory named `rbac-lab` in a location you control.
2. Change into that directory.
3. Create an empty file named `rbac.py`.
4. Create an empty file named `test_rbac.py`.
5. Verify Python is available.

```bash
mkdir -p ~/rbac-lab
cd ~/rbac-lab
touch rbac.py test_rbac.py
python3 --version
```

Explanation: `mkdir -p` creates the lab directory. `cd` moves into it. `touch` creates empty files. `python3 --version` prints the installed version.

Expected output format: a line such as `Python 3.11.9`. The exact version depends on your environment. This output is illustrative, not captured evidence.

Common errors: using a Python version older than 3.11. If type hints or dataclasses fail, upgrade.

## Test Identities

All identities are synthetic. They represent no real person.

| User ID | Roles | Tenant | Purpose |
|---|---|---|---|
| usr-alice | reader | north | Peer reader |
| usr-bob | reader | north | Peer reader |
| usr-carol | approver | north | Approver role |
| usr-dave | admin | north | Administrative role |
| usr-erin | reader | south | Cross-tenant reader |

## Step-by-Step Procedure

1. Implement role storage and permission mapping in `rbac.py`.
2. Implement a decision function that checks role first and object scope second.
3. Add a helper that returns a reason for each decision.
4. Write unit tests in `test_rbac.py` for all subject types.
5. Run the tests and fix any failure.
6. Add a test that a new role cannot be used until mapped.
7. Draw the decision flow and explain each gate.

```mermaid
flowchart TD
  A["Request from test identity"] --> B["Load roles for user"]
  B --> C["Load required role for action"]
  C --> D{"Role present"}
  D -- No --> E["Return deny with reason"]
  D -- Yes --> F{"Object tenant matches user tenant"}
  F -- No --> E
  F -- Yes --> G{"Action allowed in current state"}
  G -- No --> E
  G -- Yes --> H["Return permit"]
```

Explanation of the diagram: each gate denies on failure. Role checks enforce function-level authorization. Tenant and state checks add object-level rules. See [[05-Access-Decision-Flow]].

## Commands and Code

### Role storage and decision function

Purpose: implement the core RBAC logic.

Prerequisites: Python 3.11 or later and the empty `rbac.py` file.

Dependencies: Python standard library only.

Installation: no extra packages.

```python
# rbac.py - synthetic RBAC system, no real credentials
from dataclasses import dataclass


ROLES = {
    "usr-alice": frozenset({"reader"}),
    "usr-bob": frozenset({"reader"}),
    "usr-carol": frozenset({"approver"}),
    "usr-dave": frozenset({"admin"}),
    "usr-erin": frozenset({"reader"}),
}

TENANTS = {
    "usr-alice": "north",
    "usr-bob": "north",
    "usr-carol": "north",
    "usr-dave": "north",
    "usr-erin": "south",
}

PERMISSION_FOR_ACTION = {
    "document.read": "reader",
    "invoice.approve": "approver",
    "user.create": "admin",
}


@dataclass(frozen=True)
class Decision:
    effect: str
    reason: str


def decide(user_id, action, object_tenant=None):
    """Return a Decision with a reason for every path."""
    roles = ROLES.get(user_id, frozenset())
    required = PERMISSION_FOR_ACTION.get(action)
    if required is None:
        return Decision("deny", "unknown-action")
    if required not in roles:
        return Decision("deny", "missing-role")
    if object_tenant is not None and TENANTS.get(user_id) != object_tenant:
        return Decision("deny", "tenant-mismatch")
    return Decision("permit", "role-and-scope-satisfied")
```

Explanation: the dictionaries hold synthetic role and tenant assignments. `PERMISSION_FOR_ACTION` is the function-level map. An unmapped action denies. The decision function checks the role first, then tenant scope. Every path returns a reason.

Expected output format: a `Decision` object such as `Decision(effect='permit', reason='role-and-scope-satisfied')`.

Common errors: returning `permit` for an unknown action; skipping the tenant check; using roles supplied by a caller.

Security considerations: in a real system, roles come from an authoritative store and are refreshed after changes. See [[03-Privilege-and-Entitlement]].

Limitations: this model has no role inheritance and no separation of duties. Add them as an extension.

### Unit tests

```python
# test_rbac.py - synthetic tests, no real credentials
import unittest
from rbac import Decision, decide


class RbacTests(unittest.TestCase):
    def test_reader_can_read(self):
        self.assertEqual(
            decide("usr-alice", "document.read", "north"),
            Decision("permit", "role-and-scope-satisfied"),
        )

    def test_reader_cannot_approve(self):
        self.assertEqual(
            decide("usr-alice", "invoice.approve", "north").reason,
            "missing-role",
        )

    def test_approver_can_approve(self):
        self.assertEqual(
            decide("usr-carol", "invoice.approve", "north").effect,
            "permit",
        )

    def test_admin_can_create_user(self):
        self.assertEqual(decide("usr-dave", "user.create").effect, "permit")

    def test_cross_tenant_denied(self):
        self.assertEqual(
            decide("usr-erin", "document.read", "north").reason,
            "tenant-mismatch",
        )

    def test_unknown_action_denied(self):
        self.assertEqual(
            decide("usr-alice", "document.export").reason,
            "unknown-action",
        )

    def test_unknown_user_denied(self):
        self.assertEqual(
            decide("usr-unknown", "document.read", "north").reason,
            "missing-role",
        )


if __name__ == "__main__":
    unittest.main()
```

Explanation: each test isolates one rule. The tests cover allow and deny paths, cross tenant, unknown action, and an unknown user.

Expected output format: a test runner summary such as `Ran 7 tests ... OK`. The exact text depends on the runner. Treat any shown output as illustrative.

Error handling: if a test fails, read the reason in the assertion. A `missing-role` failure means the role map is wrong. A `tenant-mismatch` failure means the tenant dictionary is wrong.

### Running the tests

```bash
cd ~/rbac-lab
python3 -m unittest -v
```

Purpose: run all tests with verbose output.

Expected output format: one line per test with a status, followed by a summary.

## Expected Results

- All seven tests pass.
- A reader can read an object in the same tenant.
- A reader cannot approve an invoice.
- An approver can approve an invoice.
- An admin can create a user.
- A cross-tenant read is denied.
- An unknown action is denied.
- An unknown user is denied.

If any result differs, the decision function or test data is wrong. Fix the code, not the test expectation.

## Technical Explanation

RBAC inserts roles between users and permissions. The role map reduces the number of assignments. With five users and three actions, direct assignment would need up to fifteen links. With roles, the system stores five role assignments and three permission mappings.

Function-level authorization comes from `PERMISSION_FOR_ACTION`. A request to an unmapped action is denied. This is the deny-by-default rule from [[29-Deny-by-Default]].

Object-level authorization comes from the tenant comparison. A role alone does not tell the system which record belongs to the user. The tenant check closes that gap. In a production system, the query would also include the tenant condition.

The decision function is pure. It reads only its arguments and the synthetic dictionaries. That makes it easy to test. A production system can use the same pattern with an authoritative store behind it.

Separation of duties is not implemented in this lab. To add it, give a user two roles and require that the approver is not the creator. See [[20-Horizontal-and-Vertical-Escalation]].

## Verification

Confirm the following before you finish:

1. Run `python3 -m unittest -v` and see seven passing tests.
2. Open `rbac.py` and confirm every branch in `decide` returns a `Decision`.
3. Confirm no test uses a real name, real identifier, or real credential.
4. Confirm an unmapped action denies.
5. Change one role assignment, rerun tests, and observe which test fails. Restore it afterward.

The fifth check proves that tests actually exercise the role data.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `ModuleNotFoundError: rbac` | Running tests from the wrong directory | Change into `rbac-lab` |
| All tests fail with `missing-role` | Role dictionary keys do not match | Check user identifiers |
| Cross-tenant test permits | Tenant comparison omitted | Restore the tenant check |
| Unknown action permits | Catch-all returns permit | Return deny at the end |
| Dataclass error | Python older than 3.11 | Upgrade Python |

If output differs from the expected format, check the Python version and editor encoding.

## Security Considerations

- Use synthetic user identifiers only.
- Do not connect the lab to a real directory or identity provider.
- Do not store passwords in the lab files.
- In production, roles must come from an authoritative store and be revocable.
- Log every decision with subject, action, object, and reason. See [[31-Authorization-Audit-Logging]].
- Review role combinations for separation of duties.
- Keep the deny-by-default rule in every branch.

## Cleanup

1. Delete the `rbac-lab` directory when you finish.
2. If you want to keep the code, confirm it contains no real data.
3. Remove any temporary test output files.
4. Do not copy lab identities into another environment.

```bash
cd ~
rm -rf ~/rbac-lab
```

Explanation: the command removes the lab directory. Run it only when you are done.

## Review Questions

1. Why does `decide` return a reason as well as an effect?
2. What would happen if an unknown action returned `permit`?
3. Why is a role check insufficient for object-level authorization?
4. How would you add role inheritance without changing the test interface?
5. How would you enforce that a user cannot approve their own invoice?
6. Which test would catch a new role that is not mapped to an action?
7. Why must roles come from a trusted store in production?

### Extension: Adding Separation of Duties

Extend the lab by giving one synthetic user two roles. Add a role pair conflict rule that prevents a user who created an invoice from approving it. The extension teaches that role assignment alone does not enforce business constraints.

Steps for the extension:

1. Add a synthetic invoice object with a `created_by` field set to `usr-alice`.
2. Give `usr-alice` both `reader` and `approver` roles in the role dictionary.
3. Add a check in the decision function that denies approval when `created_by` equals the subject.
4. Write a test for the denial and a test for a distinct approver.
5. Confirm that the role check passes but the conflict rule denies.

This extension mirrors a real audit finding. Two harmless roles can combine into a prohibited capability. See [[20-Horizontal-and-Vertical-Escalation]].

### Extension: Auditing Decisions

Add a reason field to every decision and print a structured line for each test case. Use a dictionary with `subject`, `action`, `object`, `effect`, and `reason`. Do not include any credential value.

```python
# Synthetic audit line for the extended lab
import json


def emit(subject, action, decision):
    print(json.dumps({
        "subject": subject, "action": action,
        "effect": decision.effect, "reason": decision.reason,
    }, separators=(",", ":")))
```

Explanation: the helper writes one compact JSON line per decision. Purpose: make decisions reproducible in logs.

Expected output: one JSON object per call.

Security considerations: keep the log free of secrets. Restrict access to log files. See [[31-Authorization-Audit-Logging]].

### Discussion Questions with Guidance

Question one asks why roles are preferable to direct grants. Guidance: role changes apply to every holder at once, which reduces the chance of an orphaned grant.

Question two asks what would happen if the role map were missing an entry. Guidance: with deny by default, a new action is unavailable until mapped. That is safer than an accidental public action.

Question three asks how the lab would change with role inheritance. Guidance: add a parent map and compute the effective role set before checking. Then add a test that the inherited role grants access.

Question four asks where production roles should come from. Guidance: an authoritative store such as a directory or application database, refreshed after changes. Never from client input.

### What This Lab Does Not Cover

The lab does not cover role hierarchy, dynamic separation of duties, external policy engines, or token-based role propagation. It also does not cover role lifecycle governance such as request and approval workflows. Those topics belong in `IAM-Fundamentals/` and `Privileged-Access-Management/` notes in this vault.

The lab uses a dictionary as a store. A database would add persistence, transactions, and concurrency. The decision logic would remain the same.

### Self-Assessment

Before finishing, explain aloud: how a role differs from a permission, why a role check is not an object check, why deny by default is safer, and how a test can catch a missing role mapping. If any explanation is unclear, revisit the corresponding section of [[12-Role-Based-Access-Control]].

## References

- [ANSI INCITS 359-2012: Role-Based Access Control](https://webstore.ansi.org/standards/incits/incits3592012) — ANSI. Accessed 2026-11-27.
- [NIST RBAC resources](https://csrc.nist.gov/projects/role-based-access-control) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5: Access Control family](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Authorization_Cheat_Sheet.md) — OWASP. Accessed 2026-11-27.
- [Python unittest documentation](https://docs.python.org/3/library/unittest.html) — Python Software Foundation. Accessed 2026-11-27.
- [Django permissions documentation](https://docs.djangoproject.com/en/5.2/topics/auth/default/#permissions-and-authorization) — Django Software Foundation. Accessed 2026-11-27.
- [Django REST Framework permissions](https://www.django-rest-framework.org/api-guide/permissions/) — DRF. Accessed 2026-11-27.
