---
title: Access Request and Approval
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - access-request
  - approval
  - workflows
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - Microsoft Learn: Privileged Identity Management
---

# Access Request and Approval

> [!info]+ Key idea
>
> The access request and approval workflow is the front door to privileged access. It captures who wants what, why, and for how long, then obtains a decision before a grant is created. The workflow connects policy, human judgement, and automatic enforcement in one traceable process.

> [!warning]+ Authorized practice
>
> Use synthetic actors such as `lab-requester-02@example.invalid` and `lab-approver-02@example.invalid`. Never include real request records, approval tokens, or production target names in notes.

## Introduction

An access request is a structured ask for privilege. An approval is a decision on that ask. The workflow that connects them is one of the most visible parts of PAM because administrators interact with it directly. A well-designed workflow makes the secure path fast and the evidence complete. A poorly designed workflow pushes people toward workarounds.

The workflow covers only the decision. It does not create the underlying privilege permanently. When a request is approved, the system creates a time-bounded grant through just-in-time access; see `[[05-Just-in-Time-Access]]`. The approval workflow and the grant system must be linked so that an auditor can follow a decision to the access it produced.

Requests come in several forms. Planned maintenance is known in advance and can be reviewed calmly. Incident response is urgent and may need an expedited path with later review. Routine tasks may be approved automatically by policy. Each form needs a different route through the same workflow, but all produce the same type of evidence.

> [!note]+ Related notes
>
> `[[13-Approval-Workflow]]` explains approval as an architectural component, including states and roles. This note follows the operational flow from the requester's perspective. `[[20-Emergency-Access]]` covers the exceptional path when normal approval is unavailable.

## Background: why structured requests matter

Informal requests leave no reliable evidence. A message asking for administrator access may be deleted, forwarded, or remembered differently by each participant. When an incident occurs, investigators cannot tell whether access was authorized. Structured requests solve this by requiring specific fields and retaining the decision.

Structured requests also improve decisions. An approver who sees the target, the privilege, the reason, the time window, and the change record can evaluate the request. An approver who sees only a free-text sentence cannot. Forms with required fields and categories make this information consistent.

Automation has changed the workflow significantly. In the past, approval was followed by a manual group membership change. Today the approved request triggers a grant automatically. This removes delay and human error, but it also makes the link between decision and enforcement critical. If the wrong scope is granted, automation reproduces the mistake quickly and at scale.

## Workflow stages

1. Submission. The requester selects the target, the privilege, the reason category, the detail, and the time window.
2. Validation. The workflow checks the requester's identity, role, device state, and any required change record.
3. Routing. The workflow classifies risk and chooses an approval path.
4. Decision. An approver or an automatic policy rule approves or denies.
5. Notification. The requester learns the outcome.
6. Grant creation. On approval, a time-bounded grant is created with the exact approved scope.
7. Activation. The requester authenticates again and uses the privilege through the gateway.
8. Expiry. The grant ends automatically and removal is verified.
9. Retention. The complete request record is kept for audit.

Each stage should be timestamped. A timeline of submission, decision, grant, activation, and expiry is far more useful than a final status field.

## The request form

A good request form collects the minimum information needed for a decision. Too little information makes approval meaningless. Too much information discourages requesters and leads to copied text fields.

Required fields usually include the target system, the privilege or role, the reason category, a short reason detail, the requested start and duration, and a link to a change record or incident where required. Optional fields may include an alternate approver, a note about urgency, and a list of systems affected.

The form should show the requester's current grants. A person who already has an active grant for the same target should be guided to extend through a new request or to reuse the existing access. This prevents overlapping grants that accumulate into near-standing privilege.

## Routing and risk classification

Routing decides who approves. Low-risk requests to low-sensitivity targets may be approved automatically by policy. Medium-risk requests go to one approver. High-risk requests go to two approvers or to a designated role such as a security engineer.

Risk signals include the sensitivity of the target, the power of the privilege, the requester's history, the time of day, and whether an incident is open. A first-time request for a critical database at night is high risk. A repeated request for a lab web host during business hours is low risk.

Routing rules should be reviewed periodically. If almost everything is high risk, approvers become a bottleneck. If almost everything is automatic, the human control has little value. A balanced distribution keeps both speed and oversight.

## Architecture of the request flow

The diagram below shows the flow from submission to evidence.

```mermaid
flowchart TD
  R["Requester submits form"] --> I["Validate identity, role, and device"]
  I --> C["Validate change record or incident"]
  C --> K{"Classify risk"}
  K -->|Low| A["Automatic policy decision"]
  K -->|Higher| H["Route to named approver"]
  H --> D{"Decision"}
  D -->|Deny| N["Notify and retain denial"]
  D -->|Approve| G["Create scoped JIT grant"]
  A --> G
  G --> X["Requester activates with fresh authentication"]
  X --> T["Use through gateway and session manager"]
  T --> E["Expire grant and verify removal"]
  E --> L["Retain full record"]
  N --> L
```

The flow has two separate authentication points. The requester is authenticated at submission and again at activation. This prevents a situation where an approval is granted while an attacker controls the requester's workstation. The grant is created only after a positive decision, and the record is retained for both approvals and denials.

## Practical example: a synthetic request record

This JSON record contains no secret.

Purpose: show the complete evidence chain from request to expiry.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "request_id": "PAM-REQ-LAB-0512",
  "requester": "lab-requester-02@example.invalid",
  "target": "lab-web-02.example.invalid",
  "role": "lab_web_maintenance_role",
  "reason_category": "planned_maintenance",
  "reason_detail": "Apply synthetic configuration change",
  "change_record": "CHG-LAB-1204",
  "risk": "medium",
  "approver": "lab-approver-02@example.invalid",
  "decision": "approved",
  "grant_id": "PAM-GRANT-LAB-0512",
  "activated_at": "2026-11-27T11:05:00Z",
  "expired_at": "2026-11-27T12:05:00Z",
  "removal_verified": true
}
```

Explanation of the fields. `risk` explains why one approver was required. `decision` and `approver` record the human judgement. `grant_id` links the decision to the access. `activated_at` and `expired_at` show the actual window, which may differ from the requested one. `removal_verified` confirms expiry rather than assuming it.

Execution. A lab validator can confirm that every approved request has a grant identifier and that every expired grant has verified removal.

Expected output format. A validator should print violations such as `request: approved without grant`. No captured output is shown. This example is NOT_TESTED.

Error handling. Missing removal verification on an expired grant must be a finding. Malformed JSON must be rejected.

Security considerations. The record contains identities and targets but no secrets. Limit access to participants and auditors.

Limitations. The record cannot prove that the requester understood the reason field or that the approver read the context.

Testing. Remove the grant identifier and confirm a finding. Set removal verification to false and confirm a second finding.

## Practical example: computing request metrics in Python

This script summarizes synthetic request records. It reads no secrets.

Purpose: show how workflow data can reveal bottlenecks and risky patterns.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Summarize synthetic privileged access requests."""
import csv
import os
import sys
from collections import Counter


def summarize(path):
    """Return counts of decisions and risk levels from a synthetic CSV."""
    decisions = Counter()
    risks = Counter()
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            decisions[row.get("decision", "unknown")] += 1
            risks[row.get("risk", "unknown")] += 1
    return decisions, risks


def main():
    path = os.environ.get("PAM_REQUEST_RECORDS")
    if not path:
        print("Set PAM_REQUEST_RECORDS to a synthetic CSV path")
        return 2
    decisions, risks = summarize(path)
    print("Decisions:")
    for key, count in sorted(decisions.items()):
        print(f"{key}: {count}")
    print("Risk levels:")
    for key, count in sorted(risks.items()):
        print(f"{key}: {count}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script counts decisions and risk levels using the standard library counter. These simple metrics are useful for workflow tuning. A very high denial rate may mean requesters do not understand the rules. A very high approval rate may mean approvers are rubber-stamping.

Execution. Create a synthetic CSV with columns `decision` and `risk`, set `PAM_REQUEST_RECORDS`, and run `python3 request_metrics.py`.

Expected output format. A section of decision counts and a section of risk counts. Exact values depend on the input, so no captured output is shown. This code is NOT_TESTED.

Error handling. A missing environment variable produces a message and exit code 2. Missing fields are counted as unknown rather than dropped.

Security considerations. The input file contains request metadata. Store it access controlled and do not include real identities.

Limitations. Counts alone do not prove appropriateness. Sampling individual decisions is still needed.

Testing. Create three rows with two approvals and one denial. Confirm the counts match.

## Security analysis

Assets. Request records, approver identities, decision records, grant identifiers, and the link between them are the assets.

Threats. An attacker may submit a misleading request, compromise an approver, approve their own request, or reuse an old approval. A rushed approver may approve without reading. A workflow outage may create pressure to bypass.

Trust boundaries. Boundaries exist between requester and workflow, between workflow and approver, between workflow and grant system, and between workflow and audit storage. Decisions crossing from approver to workflow must be authenticated.

STRIDE summary. Spoofing is addressed by authentication at submission and activation. Tampering with decisions is addressed by signed records. Repudiation is addressed by retaining the decision with timestamp and approver. Information disclosure is addressed by limiting context. Denial of service is addressed by delegation and escalation. Elevation of privilege is addressed by separation of duties and exact scope matching.

Residual risks. Approval fatigue reduces scrutiny. A compromised approver can authorize an attacker. These risks justify approval limits, sampling, and behaviour monitoring.

## Common mistakes

Mistake one: allowing self-approval. This removes the control entirely.

Mistake two: vague reason fields. Approvers need enough context to decide.

Mistake three: granting a broader scope than was approved. Automation must use the exact approved values.

Mistake four: no notification on denial. Silent denials lead to workarounds.

Mistake five: no verification of grant removal. A grant that never expires becomes standing access.

## Advanced considerations

Expedited paths are necessary for incidents. An expedited request may be approved by one approver with mandatory post-incident review. The record should show that the expedited path was used and why. Without this marker, expedited requests look like normal ones in reports.

Integration with change management prevents undocumented changes. A request without a valid change record is rejected automatically. Integration with the incident system allows an incident identifier to serve as justification.

Approval delegation ensures continuity. A named approver can nominate a delegate for a bounded period. Delegation must be recorded, or it becomes a permanent invisible right.

At scale, workflow metrics guide improvement. Long approval times indicate a staffing problem. Repeated denials for the same requester indicate a training problem. Repeated requests for the same target indicate a possible standing need that should be reviewed rather than re-requested daily.

## A synthetic operational scenario

A lab operator needs to apply a configuration change to a web host. They submit a request with the target, the maintenance role, a planned maintenance category, a change record, and a sixty-minute window. The workflow validates the change record and classifies the request as medium risk. It routes to one approver.

The approver sees the target sensitivity, the operator's role, and the change record. They approve. The workflow creates a grant for exactly the maintenance role on that one host for sixty minutes. The operator authenticates again, connects through the gateway, and performs the change. The session is recorded.

At the end of the window, the grant expires and a verification job confirms removal. The request record now contains the full timeline. A reviewer later samples the record and confirms that the reason matched the recorded session.

## Audit and compliance view

Auditors ask whether privileged grants require approval, whether requesters and approvers are separate, and whether decisions link to grants. The request record provides the evidence. NIST SP 800-53 AC-2 and AC-6, and CIS Controls account management guidance, support this workflow.

A common finding is that approvals are recorded in a ticketing system while grants are created manually, with no link between them. The grant identifier field exists to close that gap.


## Evolution of the control

The development of access request and approval mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on an engineer asking an administrator for access in a message. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, no reliable record of who asked or who decided. Second, grants had no defined scope or expiry. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by tickets that stored the request and the decision. The second generation added workflows that created the grant automatically after approval, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with risk-based routing with validation against change and incident records. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, requester and approver must be distinct. Second, the grant must match the approved scope exactly. Third, a denial must be communicated or people will work around it. Together they explain why current guidance emphasizes structured, linked decisions instead of informal access grants. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside access request and approval.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Ticket plus manual change | Easy to introduce | No enforcement link | Small teams |
| Workflow plus JIT | Automatic and bounded | Depends on accurate identity data | Standard PAM |
| Risk-based routing | Balanced speed and control | Needs tuning over time | Large environments |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For access request and approval, the most common combination is change record validation, one-approver routing, and anexact time-bounded grant.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how access request and approval behaves across a complete task.

1. an operator submits target, role, reason, window, and change record
2. the workflow validates identity, device, and change record
3. medium risk routes the request to a named approver
4. the grant is created with the exact approved values
5. expiry is verified and the timeline is retained for review

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for access request and approval rests on three questions. First, how do we know the approver was a different person Second, how do we know the grant matched the request Third, how do we know the grant ended on time A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include request forms, validation results, approval decisions, grant identifiers, activation events, and expiry checks. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that approvals and grants live in different systems with no shared identifier. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in access request and approval deployments.

- the form allows a blank reason
- an approver can approve their own request
- the grant service widens the approved scope
- denials are silent
- expiry is assumed rather than verified

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.


## Review questions

1. Why must the requester and the approver be different identities?
2. Which fields make a privileged access request evaluable by an approver?
3. Why should the grant use exactly the values that were approved?
4. What is the risk of not notifying a requester when a request is denied?
5. Why is verification of grant removal part of the workflow?

All example outputs described in this note are illustrative and were not captured from a running system.

## Key takeaways

1. A structured request captures who, what, why, and for how long.
2. Validate identity and change records before routing.
3. Route by risk so routine work stays fast and sensitive work gets scrutiny.
4. Create the grant with exactly the approved scope.
5. Authenticate again at activation, not only at submission.
6. Retain the full timeline and verify grant removal.

## References

- [NIST SP 800-53 Rev. 5: AC-2 and AC-6](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Learn: Privileged Identity Management overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Approve or deny requests in Privileged Identity Management](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-my-approvals) — Microsoft. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — National Institute of Standards and Technology. July 2025. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-27.
