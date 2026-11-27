---
title: Access Review and Certification
module: Identity and Access Management
category: Governance
difficulty: Intermediate
tags:
  - identity-and-access-management
  - governance
  - access-review
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.iso.org/standard/72132.html
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
---

# Access Review and Certification

> [!info]+ Key idea
>
> An access review examines who has which permissions. Certification is the formal act of confirming that the access is still appropriate. Reviews find excessive access, and certification creates an accountable record of the decision.

## Introduction

Over time, access accumulates. People change roles, projects end, and temporary grants expire poorly. An access review is a periodic check that finds this excess. Certification turns the check into a signed decision by an owner.

This note explains how to plan and run reviews, the evidence to present, and what to do with the results. The hands-on practice is in [[Access-Review-Report-Lab]]. Related notes include [[23-Dormant-Accounts-and-Certification]], [[24-Identity-Governance-and-Administration]], and [[27-Entitlement-Management]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real personal data or credentials in notes or scripts.

## Why Reviews Matter

Access reviews control privilege creep. They also support compliance and detect governance failures such as orphaned accounts and unowned entitlements. A good review answers three questions for each entitlement.

- Is this access still needed for the person's current role?
- Is the access level appropriate, or is it broader than needed?
- Is there an accountable owner who confirms it?

## Types of Review

- Manager review. A manager reviews access for their team.
- Application owner review. The owner of an application reviews who can access it.
- Privileged access review. Administrators and service accounts are reviewed more frequently.
- Role review. The role definitions themselves are reviewed rather than individual accounts.
- Event-driven review. A role change or project end triggers a targeted review.

Different scopes catch different problems. A manager may know whether a person needs access, while an application owner knows whether an entitlement is sensitive.

## Evidence to Present

A reviewer needs context to decide. Useful evidence includes:

- The account identifier and display name.
- The entitlement name and its risk level.
- When the access was granted and why.
- Last use timestamp.
- The current role and department.
- The approver of the original grant.

Presenting only a list of names and entitlements leads to rubber stamping. Evidence helps reviewers make real decisions.

## The Review Process

1. Define scope and frequency.
2. Assign reviewers and set deadlines.
3. Generate a review report with evidence.
4. Reviewers confirm, revoke, or transfer each entitlement.
5. Require justification for keeping high-risk access.
6. Apply approved changes through provisioning.
7. Record decisions and produce a compliance report.
8. Track completion and escalate overdue reviews.

Certification decisions must be logged with the reviewer identity and timestamp, as described in [[29-Identity-Audit-Trails]].

## A Mermaid Diagram of Access Review

The diagram shows the review workflow.

```mermaid
flowchart TD
    S["Define review scope"] --> G["Generate evidence report"]
    G --> R["Reviewer decision"]
    R --> K{"Decision"}
    K -->|Approve| J["Record justification"]
    K -->|Revoke| V["Remove entitlement"]
    K -->|Transfer| T["Assign new owner"]
    J --> A["Log certification decision"]
    V --> A
    T --> A
    A --> C["Compliance report"]
```

Every decision produces a logged record and feeds the compliance report. Revocations are applied through provisioning so the change reaches target systems.

## Security Analysis

### Assets

Assets include review reports, certification records, and entitlement data.

### Threats

- Rubber-stamp approvals.
- Incomplete reviewer coverage.
- Stale evidence that misleads reviewers.
- Approved changes that are never applied.
- Exposure of personal data in review reports.

### Trust Boundaries

Reviewer identity must be authenticated. Evidence must come from trusted sources such as audit logs and authoritative repositories. The connection to provisioning is a boundary that applies the decision.

### Mitigations

- Provide rich evidence.
- Require justification for high-risk access.
- Sample reviews for quality checks.
- Validate that changes were applied.
- Restrict access to review reports.
- Escalate overdue campaigns.

### Residual Risk

A reviewer can still make a poor decision. Sampling and analytics help detect patterns such as a reviewer who approves everything instantly.

## Practical Example: A Synthetic Review Report in Python

This example builds a simple access review report and flags high-risk access lacking justification.

### Purpose

To show how a review tool identifies items needing attention.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class ReviewItem:
    identifier: str
    entitlement: str
    risk: str
    justified: bool

items = [
    ReviewItem("user-14001", "finance-readers", "low", True),
    ReviewItem("user-14002", "admins", "high", False),
]

def needs_attention(item: ReviewItem) -> bool:
    return item.risk == "high" and not item.justified

for item in items:
    if needs_attention(item):
        print(item.identifier, item.entitlement)
```

### Explanation

The function flags high-risk access without justification. The synthetic admin entitlement is flagged. A real report includes many more evidence fields.

### Execution and Expected Output Format

Run with `python review.py`. Illustrative output:

```text
user-14002 admins
```

### Error Handling

Treat a missing risk level as high rather than low. Fail safe.

### Security Considerations

Use identifiers rather than personal data in reports.

### Limitations

This example produces a small report. The full lab in [[Access-Review-Report-Lab]] builds a more complete tool.

### Testing

Assert that a justified high-risk item is not flagged.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Reviewing only a fraction of the population.
- Presenting evidence without context.
- Allowing approvals without justification.
- Failing to apply revocations.
- Keeping review reports longer than policy permits.

## Summary

Access reviews find excessive access, and certification records an accountable decision. A good review defines scope, presents evidence, requires justification for high-risk access, applies changes, and logs results. Combining reviews with reconciliation and governance keeps access appropriate over time.

## References

- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-137: Information Security Continuous Monitoring](https://csrc.nist.gov/publications/detail/sp/800-137/final) — NIST. Accessed 2026-11-27.
- [Microsoft Entra identity governance documentation](https://learn.microsoft.com/en-us/azure/active-directory/governance/) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
