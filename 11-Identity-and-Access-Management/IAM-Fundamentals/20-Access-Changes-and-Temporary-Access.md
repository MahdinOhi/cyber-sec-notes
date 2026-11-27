---
title: Access Changes and Temporary Access
module: Identity and Access Management
category: Identity Lifecycle
difficulty: Intermediate
tags:
  - identity-and-access-management
  - identity-lifecycle
  - temporary-access
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
  - https://www.iso.org/standard/72132.html
---

# Access Changes and Temporary Access

> [!info]+ Key idea
>
> Access changes add or remove entitlements for an existing identity. Temporary access grants permissions for a limited time and expires automatically. Temporary access should be the default for short-term needs because forgotten permanent access becomes privilege creep.

## Introduction

People constantly need new access. A project starts, an incident occurs, or a person covers for a colleague. The organization must grant access quickly without leaving permanent permissions behind.

This note explains how access changes are requested and approved, and how temporary access is implemented with time limits and automatic expiry. Related notes include [[28-Access-Request-and-Approval-Workflows]], [[19-Provisioning-and-Role-Assignment]], and [[23-Dormant-Accounts-and-Certification]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials or tokens in notes or scripts.

## Types of Access Change

Access changes fall into several categories.

- Permanent change, such as a new role that requires new entitlements.
- Temporary change, such as access for a two-week project.
- Emergency change, granted quickly during an incident and reviewed afterward.
- Removal, such as revoking access when a project ends.

Each type needs a different control. Permanent changes should be rare and reviewed. Temporary changes should expire automatically. Emergency changes need strong logging and after-the-fact approval.

## Temporary Access Design

A temporary access grant should include:

- A clear requester and approver.
- A defined start and end time.
- A specific scope and resource.
- An owner who is accountable.
- Automatic expiry at the end time.
- An audit record of the grant and its removal.

The most important control is automatic expiry. Manual removal is unreliable because people forget. Just-in-time access, covered in the Privileged Access Management module, is a strong form of temporary access for administrative tasks.

## A Mermaid Diagram of Temporary Access

The diagram shows the lifecycle of a temporary grant.

```mermaid
flowchart TD
    R["Requester submits need"] --> A["Approver reviews"]
    A --> G["Grant scoped access with end time"]
    G --> U["Access used during window"]
    U --> E{"End time reached"}
    E -->|Yes| X["Automatic expiry removes access"]
    E -->|No| U
    X --> L["Log removal event"]
```

The grant automatically expires when the end time is reached. Logging the removal closes the loop and supports review. If an extension is needed, the requester should submit a new request rather than silently extending the grant.

## Security Analysis

### Assets

Assets include entitlement grants, approval records, and expiry configurations.

### Threats

- Temporary grants that never expire.
- Approval bypass for sensitive access.
- Scope that is broader than needed.
- Reuse of an emergency account after the incident.
- Missing audit records for changes.

### Trust Boundaries

The approval workflow is a control boundary. The system must verify the approver's authority. The connection to the target system that applies the grant is another boundary and must use protected credentials.

### Mitigations

- Enforce automatic expiry.
- Require approval for sensitive entitlements.
- Scope grants narrowly.
- Log grant, use, and removal.
- Review temporary grants that are extended repeatedly.
- Apply separation of duties so requester and approver differ, described in [[26-Separation-of-Duties-and-Least-Privilege]].

### Residual Risk

A temporary grant is still powerful during its window. Monitoring use during the window helps detect misuse. See [[16-Audit-and-Monitoring-Systems]].

## Practical Example: Expiring a Temporary Grant in Python

This example checks whether a synthetic temporary grant is still valid.

### Purpose

To show automatic expiry logic.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass
import time

@dataclass
class TemporaryGrant:
    identifier: str
    expires_at: int

def active(grant: TemporaryGrant, now: int | None = None) -> bool:
    current = now if now is not None else int(time.time())
    return current < grant.expires_at

grant = TemporaryGrant("grant-9001", 2000000000)
print(active(grant, now=1999999999))
print(active(grant, now=2000000001))
```

### Explanation

The function compares the current time to the expiry time. A grant is active only before its expiry. The synthetic times demonstrate both states without waiting.

### Execution and Expected Output Format

Run with `python temp.py`. Illustrative output:

```text
True
False
```

### Error Handling

Treat a missing or invalid expiry as expired. Never default a grant to permanent.

### Security Considerations

Do not store personal data or secrets in grant records.

### Limitations

This example checks expiry only. Real systems also check scope, approval, and revocation.

### Testing

Assert that a grant at its exact expiry time is inactive.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Granting permanent access for a short-term need.
- Relying on manual removal.
- Skipping approval for privileged access.
- Extending temporary grants indefinitely.
- Failing to log the removal event.

## Summary

Access changes add, remove, or temporarily grant entitlements. Temporary access should have a defined start and end time, narrow scope, an owner, approval, and automatic expiry. Automatic expiry prevents the privilege creep that results from forgotten grants. Logging and review complete the control set.

## References

- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
