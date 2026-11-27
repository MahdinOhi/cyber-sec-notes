---
title: Provisioning and Role Assignment
module: Identity and Access Management
category: Identity Lifecycle
difficulty: Intermediate
tags:
  - identity-and-access-management
  - identity-lifecycle
  - provisioning
  - roles
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc7644
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
---

# Provisioning and Role Assignment

> [!info]+ Key idea
>
> Provisioning creates accounts in target systems, and role assignment decides which entitlements those accounts receive. Doing both together from authoritative data keeps access aligned with a person's current job.

## Introduction

An identity is not useful until accounts exist in the systems the person needs. Provisioning automates account creation and update across directories, cloud platforms, and applications. Role assignment maps a person's job to a set of entitlements.

This note explains how provisioning and role assignment work together in the mover and joiner stages. Related notes include [[14-Provisioning-and-Federation-Services]], [[17-Joiner-Mover-Leaver]], and [[28-Access-Request-and-Approval-Workflows]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials or personal data in notes or scripts.

## Provisioning Targets

Provisioning sends changes to many target systems.

- Directories create user entries and group memberships.
- Cloud platforms create users and assign roles.
- Applications create local accounts.
- Collaboration tools create mailboxes and team memberships.
- Databases create login roles.

Each target has its own data model. A provisioning engine uses connectors to translate from the authoritative source to the target. The System for Cross-domain Identity Management, defined in RFC 7643 and RFC 7644, standardizes this exchange for many applications.

## Role Assignment Models

Organizations map identities to entitlements in several ways.

- Direct assignment grants permissions to a specific account. This is simple but does not scale and causes privilege creep.
- Group-based assignment grants permissions to a group and adds users to the group. This is easier to manage.
- Role-based assignment maps a job role to a bundle of entitlements. When a person's role changes, the bundle changes.
- Attribute-based assignment grants access when attributes satisfy policy, as covered in the RBAC and ABAC module.

Roles should be derived from authoritative attributes such as job title and department. When a person moves, the new role recomputes the entitlements and the old ones are removed.

## The Assignment Process

A typical assignment flow follows these steps.

1. The authoritative source provides the person's role and attributes.
2. The governance system computes the entitlements required for that role.
3. The system compares the computed set with the current set.
4. The system adds missing entitlements and removes excess ones.
5. High-impact entitlements require approval through a workflow.
6. Provisioning connectors apply the changes.
7. The system logs each change.

This flow is central to the mover stage. Without the removal step, a person keeps access from previous roles.

## A Mermaid Diagram of Role-Based Provisioning

The diagram shows how a role drives entitlements across targets.

```mermaid
flowchart TD
    HR["Authoritative HR role data"] --> GOV["Governance engine"]
    GOV --> MAP["Role to entitlement mapping"]
    MAP --> DIFF["Compare with current access"]
    DIFF --> ADD["Add required entitlements"]
    DIFF --> REM["Remove excess entitlements"]
    ADD --> CONN["Provisioning connectors"]
    REM --> CONN
    CONN --> DIR["Directory"]
    CONN --> CLOUD["Cloud platform"]
    CONN --> APP["Application"]
```

The mapping turns a role into entitlements. The comparison step is important because it both adds and removes access. Connectors apply the result to each target.

## Security Analysis

### Assets

Assets include role definitions, entitlement mappings, connector credentials, and account records.

### Threats

- Excessive entitlements mapped to a role.
- Failure to remove old entitlements after a role change.
- Unauthorized changes to role definitions.
- Compromised connector credentials that alter many accounts.
- Orphaned accounts in systems that do not support provisioning.

### Trust Boundaries

The mapping between role and entitlement is a policy decision and must be controlled. Connector credentials are powerful and must be stored in a vault, as described in [[34-Secret-Management]].

### Mitigations

- Derive roles from authoritative attributes.
- Require approval for high-impact entitlements.
- Review role definitions regularly.
- Use least privilege in role design.
- Reconcile targets on a schedule, as described in [[22-Reconciliation-and-Orphaned-Accounts]].
- Log every provisioning action, as described in [[29-Identity-Audit-Trails]].

### Residual Risk

A role that is too broad grants excess access to everyone holding it. Periodic review of role definitions is essential.

## Practical Example: Computing a Role Difference in Python

This example computes entitlements to add and remove from a synthetic role change.

### Purpose

To show the add-and-remove logic that prevents privilege creep.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
# Synthetic data only.
current = {"employees", "finance-readers", "old-project"}
target = {"employees", "finance-readers", "analytics-readers"}

def differences(current: set, target: set) -> dict:
    return {
        "add": sorted(target - current),
        "remove": sorted(current - target),
    }

print(differences(current, target))
```

### Explanation

The function compares current and target entitlement sets. The result lists what to add and what to remove. The old project entitlement is removed, which is how privilege creep is prevented.

### Execution and Expected Output Format

Run with `python roles.py`. Illustrative output:

```text
{'add': ['analytics-readers'], 'remove': ['old-project']}
```

### Error Handling

Treat an empty target set as an error rather than removing all access, because it likely indicates a data problem.

### Security Considerations

Do not include personal attributes in the sets. Use entitlement names only.

### Limitations

This example does not model approvals or connector failures.

### Testing

Assert that identical sets produce empty add and remove lists.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Granting entitlements directly to individuals.
- Forgetting the removal step on a role change.
- Mapping roles to excessive default access.
- Hardcoding connector credentials.
- Letting role definitions change without review.

## Summary

Provisioning creates accounts and role assignment grants entitlements. Roles should derive from authoritative attributes, and changes should both add required access and remove excess access. High-impact entitlements need approval, connectors need protected credentials, and all changes must be logged and reconciled.

## References

- [RFC 7644: SCIM Protocol](https://www.rfc-editor.org/rfc/rfc7644) — IETF. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [Microsoft Entra identity governance documentation](https://learn.microsoft.com/en-us/azure/active-directory/governance/) — Microsoft. Accessed 2026-11-27.
- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
