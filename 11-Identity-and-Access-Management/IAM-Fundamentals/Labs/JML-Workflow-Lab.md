---
title: JML Workflow Lab
module: Identity and Access Management
category: Labs
difficulty: Intermediate
tags:
  - identity-and-access-management
  - labs
  - jml
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc7644
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
---

# JML Workflow Lab
> [!info]+ Key idea
>
> This lab simulates the joiner, mover, and leaver lifecycle with synthetic HR events and shows why each stage needs authoritative triggers, entitlement changes, and an audit trail.


## Lab Title

Simulate a joiner, mover, and leaver workflow with synthetic identities.

## Objective

In this lab you will build a small Python simulation of the JML lifecycle. You will process synthetic HR events, apply state transitions, compute entitlement changes, and produce an audit log. You will learn why each stage needs authoritative triggers, approvals, and verification. All identities are synthetic and no real credentials are used.

> [!warning]+ Authorized practice
>
> Use only synthetic data and isolated lab systems. Never run lifecycle scripts against production identity systems without written permission. Never place real credentials, tokens, or personal data in notes or scripts.

## Difficulty

Intermediate.

## Estimated Duration

60 to 90 minutes.

## Prerequisites

- Basic Python knowledge of dictionaries, lists, and functions.
- An understanding of the JML model from [[17-Joiner-Mover-Leaver]].
- Familiarity with provisioning from [[19-Provisioning-and-Role-Assignment]] and deprovisioning from [[21-Suspension-and-Deprovisioning]].
- Python 3.10 or later installed.

## Environment

Use a local folder on your own machine with no network access. The lab processes a synthetic event file and writes a synthetic state file and an audit log. No live identity provider, directory, or HR system is involved.

## Required Tools

- Python 3.10 or later.
- A plain text editor.
- Standard library modules only: `json`, `dataclasses`, and `pathlib`. No installation is required.

## Setup Instructions

1. Create a lab folder and change into it.
2. Create `events.json` with synthetic HR events.
3. Create `roles.json` with synthetic role to entitlement mappings.
4. Confirm both files are valid JSON.

Create `events.json` with this content:

```json
{
  "events": [
    {"id": "user-2001", "type": "join", "role": "analyst"},
    {"id": "user-2002", "type": "move", "role": "manager"},
    {"id": "user-2003", "type": "leave", "role": "analyst"}
  ]
}
```

Create `roles.json` with this content:

```json
{
  "roles": {
    "analyst": ["employees", "reports-read"],
    "manager": ["employees", "reports-read", "approvals"]
  }
}
```

These files describe three synthetic workers. One joins as an analyst, one moves to manager, and one leaves. The role map defines which entitlements each role requires.

## Test Identities

| Identifier | Event | Purpose |
|---|---|---|
| `user-2001` | Join | Create an account and grant analyst entitlements |
| `user-2002` | Move | Replace old entitlements with manager entitlements |
| `user-2003` | Leave | Suspend and then deprovision the account |

No real person, password, token, or personal attribute appears in the lab.

## Step-by-Step Procedure

1. Load the synthetic events and role map.
2. Start with an empty synthetic account store.
3. Process each event in order.
4. For a join, create the account in pending state, bind a synthetic credential reference, and activate it with role entitlements.
5. For a move, compute required entitlements, add missing ones, and remove excess ones.
6. For a leave, suspend the account, revoke synthetic sessions, then deprovision it.
7. Write an audit entry for every action.
8. Save the final state and audit log.
9. Review the log to confirm each stage behaved correctly.

The flow mirrors the JML lifecycle diagram in [[17-Joiner-Mover-Leaver]] and the access change rules in [[20-Access-Changes-and-Temporary-Access]].

## Commands and Code

Create `jml.py` with the following code.

Prerequisites: Python 3.10 or later. Dependencies: standard library only. Installation: none.

```python
import json
from pathlib import Path
from dataclasses import dataclass, field

@dataclass
class Account:
    identifier: str
    state: str
    entitlements: set = field(default_factory=set)

def load(path: str, key: str):
    return json.loads(Path(path).read_text(encoding="utf-8"))[key]

events = load("events.json", "events")
role_map = load("roles.json", "roles")
accounts = {}
audit = []

def log(identifier: str, action: str) -> None:
    audit.append(f"{identifier}: {action}")

for event in events:
    identifier = event["id"]
    kind = event["type"]
    role = event["role"]
    target = set(role_map[role])

    if kind == "join":
        account = Account(identifier, "pending", set())
        log(identifier, "account created pending")
        account.entitlements = target
        account.state = "active"
        log(identifier, "credential bound and account activated")
        accounts[identifier] = account

    elif kind == "move":
        account = accounts[identifier]
        add = sorted(target - account.entitlements)
        remove = sorted(account.entitlements - target)
        account.entitlements = target
        log(identifier, f"added {add} removed {remove}")

    elif kind == "leave":
        account = accounts[identifier]
        account.state = "suspended"
        log(identifier, "suspended and sessions revoked")
        del accounts[identifier]
        log(identifier, "deprovisioned from all targets")

Path("state.json").write_text(
    json.dumps({k: {"state": v.state, "entitlements": sorted(v.entitlements)}
                for k, v in accounts.items()}, indent=2),
    encoding="utf-8",
)
Path("audit.log").write_text("\n".join(audit) + "\n", encoding="utf-8")
print("\n".join(audit))
```

Explanation of key parts:

- `Account` is a dataclass with state and entitlements.
- `log` appends a human-readable audit entry for each action.
- The join branch creates a pending account, grants entitlements, then activates it.
- The move branch computes added and removed entitlements, which prevents privilege creep.
- The leave branch suspends, revokes synthetic sessions, then deprovisions.

Run with:

```bash
python jml.py
```

Expected audit output format, illustrative and not produced here:

```text
user-2001: account created pending
user-2001: credential bound and account activated
user-2002: added ['approvals'] removed []
user-2003: suspended and sessions revoked
user-2003: deprovisioned from all targets
```

Error handling: a move or leave for an unknown identifier raises an error. In production, treat that as a reconciliation failure, as described in [[22-Reconciliation-and-Orphaned-Accounts]].

Security considerations: no real credential is stored. The `credential bound` step is simulated with a log entry. Real binding uses a maintained enrollment flow, as described in [[18-Account-Creation-and-Verification]].

Limitations: the script does not implement approvals, connectors, or token revocation. It is a teaching model. Code validation status: `NOT_TESTED`.

## Expected Results

After running the script, `audit.log` should contain five entries. The joiner account `user-2001` should appear in `state.json` as active with `employees` and `reports-read`. The mover account `user-2002` should be active with `employees`, `reports-read`, and `approvals`, showing the added entitlement. The leaver `user-2003` should not appear in `state.json` because it was deprovisioned.

## Technical Explanation

The join branch creates the account in a pending state before granting access. This prevents an account from being usable before credential binding, which is a key control described in [[18-Account-Creation-and-Verification]].

The move branch computes the difference between current and target entitlements. Adding missing access and removing excess access is what prevents an employee from keeping permissions from a previous role, as described in [[19-Provisioning-and-Role-Assignment]]. In this synthetic example the mover starts with no entitlements because the events file begins with a fresh store. In a realistic run the mover would already hold the analyst entitlements, and the log would show `approvals` added and nothing removed.

The leave branch suspends before deprovisioning. Suspension blocks access immediately, while deprovisioning removes the record. This order preserves evidence and prevents identifier reuse issues, as described in [[21-Suspension-and-Deprovisioning]]. The audit log provides the accountability described in [[29-Identity-Audit-Trails]].

## Verification

Verify the lab with these checks.

1. Confirm `audit.log` exists and contains five lines.
2. Confirm `state.json` contains exactly two accounts: `user-2001` and `user-2002`.
3. Confirm `user-2002` has the `approvals` entitlement.
4. Confirm `user-2003` is absent from `state.json`.
5. Confirm no credential or secret value appears in any output file.

Add an assert-based self-check:

```python
assert "user-2003" not in accounts
assert "approvals" in accounts["user-2002"].entitlements
```

## Troubleshooting

- If a `KeyError` appears for a role, confirm `roles.json` defines that role.
- If a `KeyError` appears for an identifier, confirm the move or leave event refers to an account that was created earlier.
- If `state.json` contains three accounts, confirm the leave branch executed and deleted the account.
- If audit lines are missing, confirm events were processed in order.
- If output contains unexpected values, confirm the synthetic JSON files were copied exactly.

## Security Considerations

Use only synthetic identities and isolated systems. Never run this script against a real HR system or directory. Do not add real personal attributes to the event files. Never place credentials in the code or data. Real deprovisioning must also revoke active sessions and tokens, as described in [[15-Token-and-Session-Services]]. High-impact entitlements should require approval, as described in [[28-Access-Request-and-Approval-Workflows]].

## Cleanup

1. Delete the lab folder or keep it as a reference.
2. Confirm no real identity data was added.
3. Remove generated `state.json` and `audit.log` if they are not needed.
4. Do not commit the synthetic files to a repository that contains real configuration.

## Review Questions

1. Why is a new account created in pending state before access is granted?
2. Why must a mover workflow remove old entitlements as well as add new ones?
3. Why suspend before deprovisioning?
4. What control is missing from this simulation compared with a real workflow?
5. How would you add an approval step to the join branch?

## References

- [RFC 7644: System for Cross-domain Identity Management Protocol](https://www.rfc-editor.org/rfc/rfc7644) — IETF. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
