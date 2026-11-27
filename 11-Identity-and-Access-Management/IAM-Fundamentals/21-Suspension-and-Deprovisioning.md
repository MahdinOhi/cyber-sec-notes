---
title: Suspension and Deprovisioning
module: Identity and Access Management
category: Identity Lifecycle
difficulty: Intermediate
tags:
  - identity-and-access-management
  - identity-lifecycle
  - deprovisioning
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
  - https://www.iso.org/standard/72132.html
---

# Suspension and Deprovisioning

> [!info]+ Key idea
>
> Suspension blocks access immediately while keeping the account record. Deprovisioning removes or disables the account permanently. Leavers need both: suspend first to stop access quickly, then deprovision to clean up safely.

## Introduction

When a person leaves or an account is compromised, the first priority is to stop access. Deleting the account immediately is risky because it may destroy evidence or break ownership of resources. The safer sequence is to suspend first and deprovision later.

This note explains the difference, the steps for each, and the checks that confirm completion. Related notes include [[17-Joiner-Mover-Leaver]], [[22-Reconciliation-and-Orphaned-Accounts]], and [[18-Account-Creation-and-Verification]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials or personal data in notes or scripts.

## Suspension

Suspension places an account in a state where it cannot be used. The record remains intact.

Suspension should:

- Disable authentication immediately.
- Revoke active sessions and tokens.
- Block new token issuance.
- Preserve the account record and its attributes.
- Log the suspension with actor and reason.

Suspension is reversible. If a termination date changes, the account can be reactivated with controlled approval. This reversibility is useful during disputes or mistaken events.

### Immediate Revocation

Disabling an account does not always stop existing sessions. Tokens issued before suspension may remain valid until they expire. A complete suspension revokes sessions and refresh tokens and, where possible, blocks tokens by subject. Short token lifetimes limit the window, as described in [[15-Token-and-Session-Services]].

## Deprovisioning

Deprovisioning is the permanent removal of an account or its access. It happens after suspension and after any retention period.

Deprovisioning should:

- Remove entitlements across all target systems.
- Transfer ownership of files, mailboxes, and resources to another owner.
- Remove or disable the account record according to policy.
- Retain audit records for the required period.
- Confirm that no orphaned accounts remain.

Some organizations disable accounts rather than delete them, so that identifiers are not reused and history is preserved. In that case the account is kept but permanently blocked.

## A Mermaid Diagram of the Leaver Path

The diagram shows suspend first, then deprovision.

```mermaid
flowchart TD
    L["Departure event recorded"] --> S["Suspend account"]
    S --> R["Revoke sessions and tokens"]
    R --> V["Verify no active access"]
    V --> T["Transfer resource ownership"]
    T --> D["Deprovision across targets"]
    D --> C["Reconcile for orphaned accounts"]
    C --> K["Retain audit records"]
```

Suspension and revocation happen first. Ownership transfer protects business continuity. Deprovisioning removes access across systems, and reconciliation confirms the result.

## Security Analysis

### Assets

Assets include account records, entitlements, sessions, tokens, and owned resources.

### Threats

- Access that continues after suspension because sessions were not revoked.
- Orphaned accounts left in systems that were not covered.
- Destruction of evidence by immediate deletion.
- Loss of resource ownership when an account is deleted.
- Reuse of an identifier that transfers old access.

### Trust Boundaries

The connection to each target system is a trust boundary. Deprovisioning connectors must be authenticated and their actions logged. The authoritative departure event must itself be protected from tampering.

### Mitigations

- Suspend before deprovisioning.
- Revoke sessions and refresh tokens.
- Maintain a complete list of target systems.
- Transfer ownership before removing the account.
- Reconcile after changes, as described in [[22-Reconciliation-and-Orphaned-Accounts]].
- Keep identifiers unique and never reuse them, as described in [[01-Digital-Identity]].

### Residual Risk

Unknown systems create orphaned accounts. A maintained inventory of all identity targets reduces this risk; see [[Identity-Inventory-Lab]].

## Practical Example: Checking Suspension Effects in Python

This example models an account and shows that suspension blocks authentication while preserving the record.

### Purpose

To illustrate the difference between suspend and deprovision.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class Account:
    identifier: str
    state: str

def can_authenticate(account: Account) -> bool:
    return account.state == "active"

account = Account("user-10001", "active")
print(can_authenticate(account))
account.state = "suspended"
print(can_authenticate(account))
print(account.identifier)
```

### Explanation

Suspension changes the state and blocks authentication. The identifier remains, which shows that the record is preserved. A deprovision step would remove the record entirely.

### Execution and Expected Output Format

Run with `python suspend.py`. Illustrative output:

```text
True
False
user-10001
```

### Error Handling

Treat an unknown state as non-authenticating. Fail closed.

### Security Considerations

Do not store credentials in the account record. Use a vault reference, described in [[34-Secret-Management]].

### Limitations

This example does not model session revocation or token invalidation.

### Testing

Assert that a suspended account cannot authenticate.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Deleting accounts before suspending them.
- Forgetting to revoke sessions and tokens.
- Missing target systems during deprovisioning.
- Reusing identifiers of departed users.
- Discarding audit records too early.

## Summary

Suspension blocks access immediately while preserving the account record and evidence. Deprovisioning permanently removes access and transfers resource ownership. The correct order is suspend, revoke sessions, transfer ownership, deprovision, and reconcile. Completing both stages prevents orphaned accounts and reduces residual access.

## References

- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [RFC 7644: SCIM Protocol](https://www.rfc-editor.org/rfc/rfc7644) — IETF. Accessed 2026-11-27.
- [Microsoft Entra identity governance documentation](https://learn.microsoft.com/en-us/azure/active-directory/governance/) — Microsoft. Accessed 2026-11-27.
- [RFC 7644: System for Cross-domain Identity Management Protocol](https://www.rfc-editor.org/rfc/rfc7644) — IETF. Accessed 2026-11-27.
