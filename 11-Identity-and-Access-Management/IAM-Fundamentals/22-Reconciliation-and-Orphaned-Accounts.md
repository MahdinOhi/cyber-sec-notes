---
title: Reconciliation and Orphaned Accounts
module: Identity and Access Management
category: Identity Lifecycle
difficulty: Intermediate
tags:
  - identity-and-access-management
  - identity-lifecycle
  - reconciliation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.iso.org/standard/72132.html
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
---

# Reconciliation and Orphaned Accounts

> [!info]+ Key idea
>
> Reconciliation compares target systems with an authoritative source to find differences. An orphaned account is an account in a target system that has no matching identity in the source. Orphaned accounts are a common cause of unauthorized access.

## Introduction

Provisioning pushes changes to target systems, but systems drift. A connector fails, an administrator creates a local account, or a deprovisioning step misses a target. Reconciliation finds these differences by comparing what should exist with what does exist.

This note explains how reconciliation works, what orphaned accounts are, and how to remediate them. Related notes include [[08-Identity-Repositories]], [[21-Suspension-and-Deprovisioning]], and [[23-Dormant-Accounts-and-Certification]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real personal data or credentials in notes or scripts.

## What Reconciliation Compares

Reconciliation compares an authoritative source against each target system.

- Existence. Does every source identity have an account in the target?
- Extra accounts. Does every target account have a source identity?
- State. Do lifecycle states match?
- Attributes. Do attribute values match?
- Entitlements. Do group memberships and roles match?
- Ownership. Does every account have an owner?

A target account with no source identity is orphaned. A source identity with no target account is missing access. Both are problems, but orphaned accounts are more dangerous because they represent access that no one governed.

## Causes of Orphaned Accounts

Common causes include:

- A deprovisioning process that missed a system.
- A local account created outside the governed process.
- An account whose source record was deleted rather than marked as departed.
- A merged organization with unmanaged legacy accounts.
- A service account with no owner and no source record.

## The Reconciliation Process

A reconciliation run follows these steps.

1. Read the authoritative source.
2. Read each target system, often through a connector.
3. Compare records using a stable identifier.
4. Classify differences into orphaned, missing, changed, and unowned.
5. Produce a drift report.
6. Route findings to remediation workflows.
7. Apply approved corrections.
8. Log the run and its outcome.

Reconciliation can be scheduled daily or run on demand. Frequent runs shorten the window in which drift can be exploited.

## A Mermaid Diagram of Reconciliation

The diagram shows source and targets feeding a comparison.

```mermaid
flowchart TD
    SRC["Authoritative source"] --> CMP["Reconciliation comparison"]
    T1["Target directory"] --> CMP
    T2["Target cloud tenant"] --> CMP
    T3["Target application"] --> CMP
    CMP --> REPORT["Drift report"]
    REPORT --> ORPH["Orphaned accounts"]
    REPORT --> MISS["Missing accounts"]
    REPORT --> CHG["Changed attributes"]
    ORPH --> FIX["Remediation workflow"]
    MISS --> FIX
    CHG --> FIX
```

The comparison reads all targets and produces a drift report. Findings feed a remediation workflow. The full inventory of targets is itself a prerequisite, built in [[Identity-Inventory-Lab]].

## Security Analysis

### Assets

Assets include source data, target records, and drift reports.

### Threats

- Orphaned accounts that retain access after departure.
- Drift reports that reveal sensitive identity data.
- A reconciliation connector with excessive access.
- Unremediated findings that accumulate over time.
- False positives that cause valid accounts to be removed.

### Trust Boundaries

Each connector crossing into a target is a trust boundary. Connector credentials must be protected and scoped. Drift reports should be handled as sensitive because they describe the entire identity population.

### Mitigations

- Run reconciliation on a schedule.
- Maintain a complete target inventory.
- Use stable identifiers for matching.
- Review orphaned accounts before automatic removal.
- Require an owner for every account.
- Log reconciliation and remediation actions, described in [[29-Identity-Audit-Trails]].

### Residual Risk

A target that cannot be queried cannot be reconciled. Such systems need manual review or compensating controls.

## Practical Example: Finding Orphaned Accounts in Python

This example compares synthetic source and target identifiers.

### Purpose

To show the core reconciliation calculation.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
# Synthetic identifiers only.
source = {"user-11001", "user-11002", "svc-11003"}
target = {"user-11001", "user-11002", "svc-99999"}

def reconcile(source: set, target: set) -> dict:
    return {
        "orphaned": sorted(target - source),
        "missing": sorted(source - target),
    }

print(reconcile(source, target))
```

### Explanation

The function reports accounts in the target that are not in the source, and source identities missing from the target. The synthetic service account `svc-99999` is orphaned. Machine identities must be included in reconciliation, as described in [[30-Service-Accounts-and-Workload-Identity]].

### Execution and Expected Output Format

Run with `python recon.py`. Illustrative output:

```text
{'orphaned': ['svc-99999'], 'missing': ['svc-11003']}
```

### Error Handling

Treat a target that cannot be read as a reconciliation failure, not as an empty set.

### Security Considerations

Report identifiers only. Do not print full attributes that contain personal data.

### Limitations

This example compares identifiers only. Real reconciliation compares states and attributes too.

### Testing

Assert that identical sets produce an empty report.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Reconciling only a subset of target systems.
- Deleting orphaned accounts without investigation.
- Using names as matching keys instead of stable identifiers.
- Ignoring repeated findings.
- Excluding service accounts from the comparison.

## Summary

Reconciliation compares authoritative source data with target systems to find orphaned accounts, missing accounts, and attribute drift. Orphaned accounts are dangerous because they carry ungoverned access. Regular reconciliation with a complete target inventory and a remediation workflow keeps identity data accurate across the enterprise.

## References

- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [RFC 7644: SCIM Protocol](https://www.rfc-editor.org/rfc/rfc7644) — IETF. Accessed 2026-11-27.
- [Microsoft Entra identity governance documentation](https://learn.microsoft.com/en-us/azure/active-directory/governance/) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-137: Information Security Continuous Monitoring](https://csrc.nist.gov/publications/detail/sp/800-137/final) — NIST. Accessed 2026-11-27.
