---
title: Identity Governance and Administration
module: Identity and Access Management
category: Governance
difficulty: Advanced
tags:
  - identity-and-access-management
  - governance
  - iga
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.iso.org/standard/72132.html
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
---

# Identity Governance and Administration

> [!info]+ Key idea
>
> Identity governance and administration, abbreviated IGA, combines the policies, processes, and tools that decide who should have access, grant it, review it, and prove compliance. IGA answers not only "what access exists" but "why it exists and who approved it."

## Introduction

Provisioning tools change accounts. Governance decides whether those changes are correct. Without governance, automation simply scales mistakes. IGA adds ownership, approval, review, and evidence to the identity lifecycle.

This note describes the governance model, the roles involved, and the processes that make access accountable. Related notes include [[25-Access-Review-and-Certification]], [[26-Separation-of-Duties-and-Least-Privilege]], [[27-Entitlement-Management]], and [[17-Joiner-Mover-Leaver]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real personal data or credentials in notes or scripts.

## What IGA Covers

IGA includes several connected functions.

- Policy definition. Rules state who may have which access under what conditions.
- Access request and approval. Users request access and authorized people approve it.
- Provisioning. Approved changes are applied to target systems.
- Access review and certification. Owners periodically confirm access.
- Separation of duties. Policies prevent conflicting access.
- Entitlement management. Permissions are cataloged and governed.
- Audit and reporting. Evidence supports compliance and investigation.

## Governance Roles

Clear roles prevent conflicts of interest.

- Identity owner. Accountable for an identity and its lifecycle.
- Application owner. Accountable for entitlements in an application.
- Manager. Approves access for their team members.
- Requester. Asks for access needed to do work.
- Certifier. Reviews and confirms access during campaigns.
- Governance administrator. Configures policy and workflows.
- Auditor. Independently reviews evidence.

Separation of duties requires that the requester is not the sole approver. This is discussed in [[26-Separation-of-Duties-and-Least-Privilege]].

## The Governance Process

A governed access change follows this flow.

1. A need arises and the requester submits a request.
2. The system identifies the required entitlement and its owner.
3. Policy determines which approvals are needed.
4. Approvers review and decide.
5. Provisioning applies the approved change.
6. The system logs the request, approvals, and change.
7. Periodic certification reviews the access later.

The flow creates an evidence trail. Each step is attributable, which supports audits and investigations. See [[28-Access-Request-and-Approval-Workflows]] and [[29-Identity-Audit-Trails]].

## A Mermaid Diagram of IGA

The diagram shows the governance loop.

```mermaid
flowchart TD
    P["Policy definition"] --> R["Access request"]
    R --> A["Approval workflow"]
    A --> PR["Provisioning change"]
    PR --> T["Target systems"]
    T --> RV["Access review and certification"]
    RV --> D{"Access still needed"}
    D -->|No| RE["Revoke access"]
    D -->|Yes| K["Keep with justification"]
    RE --> PR
    K --> AU["Audit evidence"]
    RV --> AU
```

Policy drives requests, approvals drive provisioning, and certification closes the loop by revoking or justifying access. All steps produce audit evidence.

## Governance vs Administration

The two words are often paired but mean different things.

- Administration is the execution of changes, such as creating an account or resetting a credential.
- Governance is the direction and oversight of changes, such as deciding who may create the account and proving it was appropriate.

Automation without governance is fast but uncontrolled. Governance without automation is controlled but slow. IGA combines both.

## Security Analysis

### Assets

Assets include policy definitions, approval records, entitlement catalogs, and audit evidence.

### Threats

- Policy that permits excessive access.
- Approval bypass through social engineering or misconfiguration.
- Rubber-stamp certifications.
- Ungoverned entitlements that are not in the catalog.
- Tampering with audit evidence.

### Trust Boundaries

The approval workflow is a control boundary. The system must verify that an approver is authorized and independent of the requester. Provisioning connectors are another boundary and need protected credentials.

### Mitigations

- Define policy with application owners.
- Enforce independent approval for sensitive access.
- Catalog all entitlements, described in [[27-Entitlement-Management]].
- Require justification during certification.
- Protect audit evidence with append-only storage.
- Review the governance process itself periodically.

### Residual Risk

Governance adds friction. If the process is too slow, people create workarounds. Designing efficient workflows reduces this risk.

## Practical Example: Checking Approval Independence in Python

This example verifies that a requester is not their own approver.

### Purpose

To enforce separation of duties in a synthetic workflow.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class AccessRequest:
    requester: str
    approver: str
    entitled: bool

def approval_valid(request: AccessRequest) -> bool:
    return request.approver != request.requester and request.entitled

request = AccessRequest("user-13001", "manager-13002", True)
print(approval_valid(request))
```

### Explanation

The function requires a different approver and a valid entitlement. A self-approval fails. Real workflows check the approver's authority as well.

### Execution and Expected Output Format

Run with `python iga.py`. Illustrative output:

```text
True
```

### Error Handling

Reject a request with a missing approver instead of defaulting to the requester.

### Security Considerations

Do not store personal data in workflow records. Use identifiers.

### Limitations

This example checks only independence. Real workflows evaluate policy and authority.

### Testing

Assert that a self-approved request returns false.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Treating administration tools as governance.
- Letting requesters approve their own access.
- Leaving entitlements out of the catalog.
- Allowing certifications without justification.
- Ignoring evidence retention requirements.

## Summary

Identity governance and administration provides the policies, roles, workflows, and evidence that make access accountable. Administration executes changes, while governance decides and proves that changes are appropriate. A governed loop of request, approval, provisioning, review, and revocation keeps access aligned with business need.

## References

- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [Microsoft Entra identity governance documentation](https://learn.microsoft.com/en-us/azure/active-directory/governance/) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-137: Information Security Continuous Monitoring](https://csrc.nist.gov/publications/detail/sp/800-137/final) — NIST. Accessed 2026-11-27.
