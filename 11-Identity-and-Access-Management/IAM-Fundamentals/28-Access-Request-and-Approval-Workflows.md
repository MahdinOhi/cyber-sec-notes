---
title: Access Request and Approval Workflows
module: Identity and Access Management
category: Governance
difficulty: Intermediate
tags:
  - identity-and-access-management
  - governance
  - approval
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
  - https://www.iso.org/standard/72132.html
---

# Access Request and Approval Workflows

> [!info]+ Key idea
>
> An access request lets a user ask for an entitlement. An approval workflow routes that request to people authorized to grant it and records the decision. A good workflow balances speed with control and enforces separation of duties.

## Introduction

Access does not appear by magic. Most changes begin with a request. A person needs a new tool, a broader role, or temporary elevated access. The workflow that handles the request decides whether the change is legitimate.

This note explains how to design request and approval workflows, what data they should capture, and how they connect to provisioning. Related notes include [[24-Identity-Governance-and-Administration]], [[26-Separation-of-Duties-and-Least-Privilege]], and [[27-Entitlement-Management]].

> [!warning]+ Authorized practice
>
> Use synthetic identities and isolated lab systems. Never place real credentials or personal data in notes or scripts.

## Request Contents

A useful request captures:

- The requester's identity.
- The requested entitlement.
- A business justification.
- The duration needed.
- The resource or project involved.
- Any prior approval, such as a manager's agreement.

Requiring a justification encourages the requester to think about necessity and gives the approver context.

## Approval Routing

The workflow decides who approves. Common routing rules include:

- The requester's manager approves routine access.
- The application owner approves sensitive entitlements.
- A security team approves privileged access.
- Two approvers are required for high-risk access.
- The requester cannot approve their own request, as described in [[26-Separation-of-Duties-and-Least-Privilege]].

Routing should be automatic and based on policy, not chosen by the requester. An attacker who can choose their own approver defeats the control.

## Workflow States

A request moves through states.

1. Submitted.
2. Awaiting manager approval.
3. Awaiting owner approval.
4. Approved or rejected.
5. Provisioning in progress.
6. Completed or failed.

Each transition is logged with actor and timestamp. A failed provisioning step should alert the governance team because approval without implementation leaves the user without access and the audit trail inconsistent.

## A Mermaid Diagram of the Workflow

The diagram shows a request with conditional approval.

```mermaid
flowchart TD
    S["User submits request"] --> V["Validate requester and entitlement"]
    V --> R{"Risk level"}
    R -->|Low| M["Manager approves"]
    R -->|High| O["Owner and security approve"]
    M --> P["Provision entitlement"]
    O --> P
    P --> C["Log completion"]
    V -->|Invalid| X["Reject request"]
```

Requests are validated, then routed by risk. Low-risk access needs one approver, while high-risk access needs two. Provisioning applies the entitlement, and completion is logged.

## Security Analysis

### Assets

Assets include request records, approval decisions, and workflow configuration.

### Threats

- Approval bypass through misconfiguration.
- A requester selecting their own approver.
- Rubber-stamp approvals.
- Social engineering of approvers.
- Approved changes that are never applied.
- Workflow records containing sensitive personal data.

### Trust Boundaries

The approval step is a control boundary. The system must authenticate the approver and verify their authority. Provisioning connectors are another boundary requiring protected credentials, as described in [[34-Secret-Management]].

### Mitigations

- Route approvals automatically by policy.
- Enforce independent approval for sensitive access.
- Require justification and duration.
- Log every decision.
- Validate that provisioning completed.
- Expire temporary grants automatically, described in [[20-Access-Changes-and-Temporary-Access]].

### Residual Risk

An approver can still be deceived. Training and anomaly detection help. Monitoring approval patterns can reveal rubber stamping.

## Practical Example: Routing a Request in Python

This example routes a synthetic request based on risk.

### Purpose

To show automatic approval routing.

### Prerequisites and Dependencies

Python 3.10 or later with no external packages.

### Code

```python
from dataclasses import dataclass

@dataclass
class Request:
    requester: str
    entitlement: str
    risk: str

def approvers_for(request: Request) -> list:
    if request.risk == "high":
        return ["application-owner", "security-team"]
    return ["manager"]

request = Request("user-15001", "admins", "high")
print(approvers_for(request))
```

### Explanation

The function returns two approvers for a high-risk request and one for a low-risk request. Routing is determined by policy, not by the requester.

### Execution and Expected Output Format

Run with `python workflow.py`. Illustrative output:

```text
['application-owner', 'security-team']
```

### Error Handling

Reject a request with an unknown risk level rather than defaulting to low.

### Security Considerations

Do not include personal data in request records. Use identifiers.

### Limitations

This example only routes. Real workflows enforce state transitions, timeouts, and notifications.

### Testing

Assert that a low-risk request returns one approver.

Code validation status: `NOT_TESTED`.

## Common Mistakes

- Letting requesters choose approvers.
- Skipping justification.
- Granting permanent access for temporary needs.
- Failing to log decisions.
- Not verifying that provisioning succeeded.

## Summary

Access request and approval workflows turn a need into a governed change. Requests should capture justification and duration, and routing should follow policy with independent approvers for sensitive access. Every step is logged, and provisioning completes the change. Good workflows reduce both unauthorized access and user friction.

## References

- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [Microsoft Entra identity governance documentation](https://learn.microsoft.com/en-us/azure/active-directory/governance/) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/publications/detail/sp/800-207/final) — NIST. Accessed 2026-11-27.
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — OWASP. Accessed 2026-11-27.
