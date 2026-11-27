---
title: Separation of Duties and Least Privilege
module: Identity and Access Management
category: Governance
difficulty: Intermediate
tags:
  - identity-and-access-management
  - governance
  - least-privilege
  - sod
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
  - https://www.iso.org/standard/72132.html
---

# Separation of Duties and Least Privilege

> [!info]+ Key idea
>
> Least privilege gives an entity only the permissions it needs to do its job. Separation of duties prevents one entity from completing a sensitive task alone. Together they limit the damage from error, fraud, and compromise.

## Introduction

Two principles shape access design. Least privilege limits the scope of access. Separation of duties limits the concentration of power. An administrator who can create a vendor and approve payment to that vendor has too much power even if every action is technically authorized.

This note explains both principles, how they are implemented, and where conflicts arise. Related notes include [[24-Identity-Governance-and-Administration]], [[28-Access-Request-and-Approval-Workflows]], and [[27-Entitlement-Management]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials or personal data in notes or scripts.

## Least Privilege

Least privilege means granting the minimum permissions needed for a legitimate purpose, and no more. It applies to people, services, and processes.

### Implementing Least Privilege

- Start with no access and add only what is required.
- Scope permissions to specific resources and actions.
- Use time limits for elevated access.
- Remove access when it is no longer needed, as described in [[20-Access-Changes-and-Temporary-Access]].
- Prefer narrow roles over broad roles.
- Review access regularly, as described in [[25-Access-Review-and-Certification]].

Least privilege is easier to maintain for machine identities than for people because scopes can be explicit. A workload that reads one queue should have permission only for that queue. Workload scopes are discussed in [[03-Workload-and-Service-Identity]].

## Separation of Duties

Separation of duties, abbreviated SoD, divides a sensitive process among multiple people so no single person can complete it alone. Common examples include:

- The requester of access is not the approver.
- The person who creates a vendor is not the person who approves payment.
- The developer who writes code is not the only person who can deploy it.
- The administrator who manages logs is not the administrator whose actions are logged.

### SoD Rules

An SoD policy defines conflicting sets of entitlements. If a user holds two conflicting entitlements, a violation exists. Controls either prevent the combination at grant time or detect it during review.

- Static SoD prevents two roles from being assigned to the same person.
- Dynamic SoD prevents both roles from being active in the same session.

Detection after the fact is weaker than prevention, but both are useful.

## A Mermaid Diagram of SoD in a Workflow

The diagram shows a request requiring an independent approver.

```mermaid
flowchart TD
    R["Requester submits access need"] --> C["System checks requester identity"]
    C --> A["Assign independent approver"]
    A --> D{"Approver authority valid"}
    D -->|No| X["Reject and alert"]
    D -->|Yes| G["Grant scoped access"]
    G --> L["Log request approval and grant"]
```

The system prevents the requester from approving their own request. If no valid independent approver exists, the request is rejected. Logging the full chain supports audit.

## Benefits and Costs

Benefits include reduced fraud risk, fewer mistakes, and smaller impact from a compromised account. Costs include extra steps, slower processes, and the need for enough staff to separate roles. Small organizations often struggle to apply full SoD, so they use compensating controls such as more frequent review and external approval.

## Security Analysis

### Assets

Assets include role definitions, SoD rules, approval records, and entitlement assignments.

### Threats

- A single person accumulating conflicting entitlements over time.
- SoD rules that are incomplete or not enforced.
- Emergency procedures that bypass separation without review.
- Collusion between multiple people.
- Privileged accounts that can modify SoD policy.

### Trust Boundaries

The approval workflow is a control boundary. SoD policy itself is sensitive because changing it changes who can do what. Changes to SoD rules must be approved and logged.

### Mitigations

- Define SoD rules for sensitive processes.
- Enforce rules at grant time where possible.
- Detect violations during review.
- Review emergency access afterward.
- Protect SoD policy from unauthorized change.
- Apply least privilege to administrative accounts, covered in the Privileged Access Management module.

### Residual Risk

Collusion defeats separation of duties. Detection through monitoring and audit helps but cannot fully prevent it.

## Practical Example: Detecting an SoD Violation in Python

This example checks a synthetic user's entitlements against a conflict rule.

### Purpose

To show static SoD detection.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
conflicts = {frozenset({"create_vendor", "approve_payment"})}

def sod_violation(entitlements: set) -> bool:
    held = frozenset(entitlements)
    return any(rule <= held for rule in conflicts)

user_entitlements = {"create_vendor", "approve_payment", "read_reports"}
print(sod_violation(user_entitlements))
```

### Explanation

The conflict rule states that creating a vendor and approving payment must not be held together. The synthetic user holds both, so a violation is reported. Real systems maintain many such rules.

### Execution and Expected Output Format

Run with `python sod.py`. Illustrative output:

```text
True
```

### Error Handling

Treat an unrecognized entitlement as needing review rather than ignoring it.

### Security Considerations

Use entitlement names only. Do not include personal data.

### Limitations

This example checks static conflicts only. Dynamic SoD and session-level conflicts need richer logic.

### Testing

Assert that holding only one of the conflicting entitlements returns false.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Granting broad roles because they are convenient.
- Allowing requesters to approve their own access.
- Ignoring SoD violations found during review.
- Letting emergency access become permanent.
- Forgetting machine identities when applying least privilege.

## Summary

Least privilege limits permissions to the minimum required. Separation of duties prevents one entity from completing a sensitive task alone. Implemented together, they reduce fraud, error, and the impact of compromise. They require clear rules, enforcement at grant time, detection during review, and careful handling of emergency access.

## References

- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
- [RFC 7644: System for Cross-domain Identity Management Protocol](https://www.rfc-editor.org/rfc/rfc7644) — IETF. Accessed 2026-11-27.
