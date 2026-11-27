---
title: Joiner Mover Leaver
module: Identity and Access Management
category: Identity Lifecycle
difficulty: Intermediate
tags:
  - identity-and-access-management
  - identity-lifecycle
  - jml
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.iso.org/standard/72132.html
  - https://csrc.nist.gov/publications/detail/sp/800-207/final
---

# Joiner Mover Leaver

> [!info]+ Key idea
>
> Joiner, mover, and leaver, abbreviated JML, describes the three stages of an identity's lifecycle. A secure organization grants access when a person joins, adjusts it when the person changes role, and removes it when the person leaves.

## Introduction

Access problems often occur at the edges of employment. A new employee waits days for access. An employee who changes role keeps old permissions. A former employee still has an active account weeks after leaving. These are JML failures.

JML is a model for managing identity and access across the lifecycle. It connects authoritative HR data to provisioning systems and access reviews. This note explains each stage and the controls that make it work. The hands-on practice is in [[JML-Workflow-Lab]]. Related notes include [[18-Account-Creation-and-Verification]], [[19-Provisioning-and-Role-Assignment]], [[21-Suspension-and-Deprovisioning]], and [[22-Reconciliation-and-Orphaned-Accounts]] within the lifecycle section.

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real personal data or credentials in notes or scripts.

## The Three Stages

### Joiner

A joiner is a person or entity that is new to the organization. For a person, the process begins when HR records a new hire. The organization must create an identity, proof it, create accounts, assign a credential, and grant initial access.

Joiner controls include:

- Create the identity from an authoritative HR record.
- Proof the identity to the required assurance level.
- Create accounts in target systems through provisioning.
- Assign a credential through a secure channel.
- Grant initial entitlements based on role.
- Require approval for high-impact access.
- Verify that the person can authenticate and reach the needed resources.

### Mover

A mover is an existing identity whose role or attributes change. A promotion, a transfer, or a department change are common triggers. The organization must add new access and remove old access.

Mover controls include:

- Detect the change from the authoritative source.
- Update attributes in all repositories.
- Grant entitlements required by the new role.
- Remove entitlements that belonged only to the old role.
- Review privileged access after the change.
- Log every change, as described in [[29-Identity-Audit-Trails]].

The mover stage is where privilege creep accumulates. Without explicit removal, people keep access from every role they have held. Access reviews help detect this, as described in [[25-Access-Review-and-Certification]].

### Leaver

A leaver is an identity that is leaving the organization. The process begins when HR records a termination date. The organization must suspend access at the right moment and deprovision accounts afterward.

Leaver controls include:

- Disable the account at the approved time.
- Revoke sessions and tokens immediately.
- Reset or revoke credentials.
- Remove entitlements across all systems.
- Transfer ownership of resources to another person.
- Retain records required by policy and law.
- Confirm that no orphaned accounts remain.

Suspension and deprovisioning are covered in [[21-Suspension-and-Deprovisioning]]. Orphaned accounts are covered in [[22-Reconciliation-and-Orphaned-Accounts]].

## A Mermaid Diagram of the JML Lifecycle

The following diagram shows the identity lifecycle and JML stages.

```mermaid
flowchart TD
    A["HR records new hire"] --> B["Joiner create identity"]
    B --> C["Proofing and credential binding"]
    C --> D["Provision accounts and entitlements"]
    D --> E["Active identity"]
    E --> F{"Role change"}
    F -->|Yes| G["Mover update attributes"]
    G --> H["Add new access"]
    H --> I["Remove old access"]
    I --> E
    F -->|No| J{"Departure recorded"}
    J -->|Yes| K["Leaver suspend account"]
    K --> L["Revoke sessions and tokens"]
    L --> M["Deprovision accounts"]
    M --> N["Confirm no orphaned accounts"]
```

The diagram shows that a mover returns to active status after access is adjusted. The leaver path ends with confirmation that no accounts remain. Each transition should be driven by an authoritative event and logged. The lab in [[JML-Workflow-Lab]] implements a simplified version of this flow.

## The JML Data Flow

JML depends on reliable data from authoritative sources. The HR system records hire, transfer, and termination events. A provisioning service consumes those events and updates target systems. A reconciliation process compares targets to the source and reports differences.

The steps are:

1. HR creates or changes a worker record.
2. An event or scheduled job notifies the identity governance system.
3. The governance system determines the required account and entitlement changes.
4. Approval workflows run where policy requires them.
5. Provisioning connectors apply changes to targets.
6. Audit records capture every action.
7. Reconciliation verifies the result.

This flow is described in [[14-Provisioning-and-Federation-Services]] and [[19-Provisioning-and-Role-Assignment]].

## Security Analysis

### Assets

Assets include identity records, account records, entitlements, and the HR data that drives the process.

### Threats

- Accounts that are never removed after departure.
- Old entitlements retained after a role change.
- Premature access grants before proofing completes.
- Unauthorized changes to HR records that trigger false events.
- Approval workflows that are bypassed.

### Trust Boundaries

The connection between HR and the governance system is a trust boundary. Changes to authoritative data must be authorized and logged. Connector credentials that apply changes are powerful and must be protected, as described in [[34-Secret-Management]].

### Mitigations

- Drive every change from an authoritative source.
- Require approval for privileged entitlements.
- Automate deprovisioning and verify completion.
- Reconcile on a schedule.
- Review dormant accounts, described in [[23-Dormant-Accounts-and-Certification]].
- Apply separation of duties so one person cannot request and approve their own access, described in [[26-Separation-of-Duties-and-Least-Privilege]].

### Residual Risk

A target system that does not support automation relies on manual action. Compensating controls include strict review and short certification intervals.

## Practical Example: A JML State Machine in Python

This example models the three JML stages with simple state transitions.

### Purpose

To show how an identity moves through lifecycle states using synthetic data.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class LifecycleRecord:
    identifier: str
    state: str

def transition(record: LifecycleRecord, event: str) -> LifecycleRecord:
    rules = {
        ("joiner", "proofed"): "active",
        ("active", "role_change"): "active",
        ("active", "departure"): "suspended",
        ("suspended", "deprovision"): "deprovisioned",
    }
    next_state = rules.get((record.state, event), record.state)
    return LifecycleRecord(record.identifier, next_state)

record = LifecycleRecord("user-7001", "joiner")
for event in ["proofed", "role_change", "departure", "deprovision"]:
    record = transition(record, event)
    print(record.state)
```

### Explanation

The transition function applies a rule table. An unknown event leaves the state unchanged, which is a safe default. The synthetic record moves from joiner to deprovisioned.

### Execution and Expected Output Format

Run with `python jml.py`. Illustrative output:

```text
active
active
suspended
deprovisioned
```

### Error Handling

Log and alert on an unknown event rather than silently ignoring it in production.

### Security Considerations

Do not store personal attributes in this record. Use identifiers only.

### Limitations

Real lifecycle systems have more states and approval gates. This is a teaching model.

### Testing

Assert that a departure event from active returns suspended.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Granting access before proofing completes.
- Failing to remove old entitlements on a role change.
- Delaying deprovisioning after departure.
- Depending on manual steps for critical transitions.
- Ignoring service accounts and machine identities in JML.

## Designing JML Controls

A JML process is only as strong as its weakest transition. The following design rules make each stage reliable.

### Authoritative Triggers

Every transition should begin with an event from a system of record. For people this is usually the human resources system. For machine identities it is a deployment or retirement event from an orchestration platform. A transition triggered by an email or a manual ticket is weaker because it can be forged or forgotten.

The authoritative system must protect its own data. An attacker who can change a termination date or a role record can drive the entire JML process. Changes to authoritative data should require approval and be logged, as described in [[29-Identity-Audit-Trails]].

### Approval Gates

Not every change needs the same level of approval. Routine entitlement changes based on a documented role can be automatic. High-impact changes, such as administrative access or access to regulated data, should require an independent approver. The workflow must prevent the requester from approving their own change, as described in [[26-Separation-of-Duties-and-Least-Privilege]].

Approval gates add delay. Designers should place them only where the risk justifies the friction. Excessive approval causes people to seek workarounds, which is worse than a controlled automatic change.

### Scope of Target Systems

A JML process covers every system where the identity has an account. This includes directories, cloud tenants, applications, databases, collaboration tools, and service accounts. Maintaining this list is itself a governance task. An unknown system is a blind spot where leaver access survives. The inventory lab in [[Identity-Inventory-Lab]] demonstrates how to build the list from repository extracts.

### Verification

After a transition, verify the result. Verification means reading the target system again and confirming the expected state. A provisioning connector that reports success but leaves an account active is a failure. Reconciliation, described in [[22-Reconciliation-and-Orphaned-Accounts]], performs this verification at scale.

## JML for Machine Identities

The same three stages apply to machine identities, but the mechanics differ.

A machine joiner appears when a workload is deployed. The platform creates an identity and issues a credential. No person performs proofing; trust comes from platform attestation. The workload receives only the permissions its configuration requires.

A machine mover occurs when a workload changes configuration, moves to a different environment, or is re-deployed with a different role. The old credentials and permissions must be removed. A common failure is a deployment that changes role while the old service account remains valid. Short-lived credentials reduce this risk because they expire naturally. See [[32-Short-Lived-Credentials-and-Workload-Federation]].

A machine leaver occurs when a workload is retired. The identity should be disabled, credentials revoked, and permissions removed. Because workloads change quickly, manual cleanup is impractical. Automation must drive the process, and inventory must include every machine identity. Machine identity governance is covered in [[30-Service-Accounts-and-Workload-Identity]] and [[31-Kubernetes-and-Cloud-Workload-Identity]].

## Common JML Failures and Their Causes

The following table summarizes frequent failures and their usual causes.

| Failure | Typical cause | Control |
|---|---|---|
| New user waits for access | Manual steps or missing authoritative event | Automate creation from HR data |
| Leaver keeps access | Target system not in inventory | Maintain complete target list and reconcile |
| Role change keeps old permissions | Mover workflow only adds access | Compute both additions and removals |
| Dormant account persists | No periodic review | Run certification, see [[23-Dormant-Accounts-and-Certification]] |
| Service account has no owner | Created outside governance | Require owner at creation |
| Temporary grant becomes permanent | No expiry | Enforce automatic expiry, see [[20-Access-Changes-and-Temporary-Access]] |

Each failure has a specific control. Treating them as a single "process problem" hides the real cause and leads to ineffective fixes.

## Measuring JML Performance

Organizations should measure the process with a few clear indicators.

- Median time from hire event to usable access.
- Median time from departure event to confirmed suspension.
- Percentage of leavers fully deprovisioned within the target window.
- Count of orphaned accounts discovered by reconciliation.
- Percentage of accounts with an assigned owner.
- Count of access changes made outside the governed workflow.

Tracking these indicators reveals whether the process works in practice. A low deprovisioning rate is a direct security risk and should be treated as an incident, not a routine metric.

## Relationship to Other Processes

JML does not operate alone. It depends on provisioning to apply changes, described in [[19-Provisioning-and-Role-Assignment]]. It depends on access review to catch errors that automation misses, described in [[25-Access-Review-and-Certification]]. It depends on audit trails to prove what happened, described in [[29-Identity-Audit-Trails]]. It depends on entitlement management to define what a role means, described in [[27-Entitlement-Management]].

In Zero Trust, JML also feeds continuous evaluation. When a person leaves, the risk signals used by the policy engine must change. Access that was previously allowed should be revoked immediately. This connection is described in [[35-Zero-Trust-Identity-Principles]] and [[36-Continuous-and-Context-Aware-Access]].

## Summary

JML manages identity and access from joiner through mover to leaver. Each stage needs authoritative triggers, automated provisioning, approvals where appropriate, and thorough logging. The mover stage is where privilege creep grows, and the leaver stage is where orphaned accounts appear. Automating and reconciling these transitions keeps access accurate over time.

## References

- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [RFC 7644: System for Cross-domain Identity Management Protocol](https://www.rfc-editor.org/rfc/rfc7644) — IETF. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [Microsoft Entra identity governance documentation](https://learn.microsoft.com/en-us/azure/active-directory/governance/) — Microsoft. Accessed 2026-11-27.
