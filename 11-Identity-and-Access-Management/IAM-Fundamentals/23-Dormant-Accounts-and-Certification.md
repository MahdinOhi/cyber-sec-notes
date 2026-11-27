---
title: Dormant Accounts and Certification
module: Identity and Access Management
category: Identity Lifecycle
difficulty: Intermediate
tags:
  - identity-and-access-management
  - identity-lifecycle
  - dormant-accounts
  - certification
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.iso.org/standard/72132.html
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
---

# Dormant Accounts and Certification

> [!info]+ Key idea
>
> A dormant account is an account that has not been used for a long time. Dormant accounts are risky because no one notices if an attacker uses them. Certification is the process of confirming that each account and its access are still needed.

## Introduction

Accounts do not always disappear when they are no longer needed. A contractor leaves, a project ends, or a service is retired, and the account remains. Because no one uses it, no one notices when an attacker does. Dormant accounts are a common foothold.

Certification addresses this by requiring a human owner to confirm that access is still appropriate. This note explains how to detect dormant accounts and how to run a certification campaign. Related notes include [[25-Access-Review-and-Certification]], [[22-Reconciliation-and-Orphaned-Accounts]], and [[21-Suspension-and-Deprovisioning]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real personal data or credentials in notes or scripts.

## What Makes an Account Dormant

An account is dormant when it has not been used for a defined period. The threshold depends on the environment. Ninety days without interactive sign-in is common for user accounts, while service accounts may have different patterns.

Signals of dormancy include:

- No successful interactive sign-in within the threshold.
- No token issuance or API use for machine identities.
- No recent credential use.
- No resource access.
- No owner response during certification.

A machine identity may be quiet because a scheduled job runs monthly. Treating it as dormant without understanding its purpose can break a service. Dormant detection should therefore feed review, not automatic deletion.

## Risks of Dormant Accounts

Dormant accounts are attractive to attackers because:

- They are less likely to be monitored closely.
- Password reset or recovery controls may be weaker.
- They often retain access from old roles.
- Their compromise may go unnoticed for a long time.

For privileged dormant accounts the risk is severe. An unused administrator account with a weak password is a direct path to broad access.

## Certification

Certification is a formal review in which an owner confirms that an identity and its entitlements are still appropriate. A campaign is a scheduled certification event.

A campaign usually follows these steps.

1. Define scope, such as a department or a set of applications.
2. Assign reviewers, usually managers or application owners.
3. Present each account with its entitlements and usage data.
4. Reviewer confirms, revokes, or transfers each entitlement.
5. Apply the approved changes through provisioning.
6. Record decisions in the audit trail.
7. Track completion and exceptions.

Certification is described further in [[25-Access-Review-and-Certification]]. Governance ownership is covered in [[24-Identity-Governance-and-Administration]].

## A Mermaid Diagram of Dormant Review

The diagram shows how dormancy detection feeds certification.

```mermaid
flowchart TD
    A["Usage signals from audit logs"] --> B["Detect accounts beyond threshold"]
    B --> C["Dormant candidates"]
    C --> D["Certification campaign"]
    D --> E["Owner decision"]
    E -->|Keep| F["Document justification"]
    E -->|Revoke| G["Remove entitlements"]
    E -->|Transfer| H["Assign new owner"]
    G --> I["Log decision"]
    F --> I
    H --> I
```

Usage signals produce a candidate list. Certification lets an owner decide. A kept account needs a documented justification, which makes the decision auditable. Removing access and logging the result complete the process.

## Security Analysis

### Assets

Assets include account records, usage data, and certification decisions.

### Threats

- Undetected misuse of a dormant account.
- Reviewers approving access without reading it, known as rubber stamping.
- Stale usage data that misclassifies active accounts.
- Missing reviewers when owners leave.
- Decisions that are not applied to target systems.

### Trust Boundaries

Usage data must come from a trusted audit source, described in [[16-Audit-and-Monitoring-Systems]]. Reviewer identity must be authenticated so decisions are attributable.

### Mitigations

- Define clear dormancy thresholds per account type.
- Require justification for keeping a dormant privileged account.
- Rotate reviewers to avoid rubber stamping.
- Validate that approved changes were applied.
- Escalate incomplete campaigns.
- Log all decisions.

### Residual Risk

A reviewer may approve access incorrectly. Sampling and analytics can detect suspicious approval patterns.

## Practical Example: Finding Dormant Accounts in Python

This example uses synthetic last-seen timestamps to identify dormant accounts.

### Purpose

To show dormancy detection logic.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class AccountUsage:
    identifier: str
    days_since_use: int

def dormant(accounts: list, threshold: int = 90) -> list:
    return [a.identifier for a in accounts if a.days_since_use > threshold]

accounts = [
    AccountUsage("user-12001", 5),
    AccountUsage("user-12002", 120),
    AccountUsage("svc-12003", 200),
]
print(dormant(accounts))
```

### Explanation

The function returns identifiers whose last use exceeds the threshold. The synthetic results include a user and a service account. Service accounts need a different policy because their usage patterns differ.

### Execution and Expected Output Format

Run with `python dormant.py`. Illustrative output:

```text
['user-12002', 'svc-12003']
```

### Error Handling

Treat missing usage data as unknown, not dormant, and route it to manual review.

### Security Considerations

Do not print personal attributes. Use identifiers only.

### Limitations

This example uses a single threshold. Real detection considers account type and expected behavior.

### Testing

Assert that an account exactly at the threshold is not dormant.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Automatically deleting dormant accounts without review.
- Applying one threshold to all account types.
- Ignoring privileged dormant accounts.
- Allowing rubber-stamp approvals.
- Failing to apply approved changes.

## Summary

Dormant accounts are accounts unused for a long period. They are risky because misuse can go unnoticed. Certification requires owners to confirm that accounts and entitlements remain appropriate. Combining usage-based detection with a documented certification campaign keeps stale access from accumulating.

## References

- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-137: Information Security Continuous Monitoring](https://csrc.nist.gov/publications/detail/sp/800-137/final) — NIST. Accessed 2026-11-27.
- [Microsoft Entra identity governance documentation](https://learn.microsoft.com/en-us/azure/active-directory/governance/) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
