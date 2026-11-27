---
title: Approval Workflow
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - approval-workflow
  - separation-of-duties
  - governance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - CIS Controls v8
---

# Approval Workflow

> [!info]+ Key idea
>
> An approval workflow is a structured decision process that decides whether a privileged request is granted. A good workflow makes the requester, the approver, the reason, the scope, and the time window explicit and durable. It turns access from an informal favour into a reviewable decision.

> [!warning]+ Authorized practice
>
> Use synthetic identities such as `lab-requester-01@example.invalid` and `lab-approver-01@example.invalid` only. Never include real approver names, approval tokens, or production request records in notes.

## Introduction

Approval workflows answer a question that technology alone cannot: should this person receive this privilege at this time? A policy engine can check that a user belongs to a group and that a grant is within limits, but it cannot judge whether a maintenance task is justified. A human approver can make that judgement. The workflow is the mechanism that carries the request to the approver and records the decision.

Approval is not the same as authentication. Authentication answers who the requester is. Approval answers whether the request is appropriate. Both are needed. An approver who approves a request without verifying the requester's identity creates a serious weakness, which is why strong authentication is required at both stages.

Workflows also support separation of duties. The person who requests access should not be the person who approves it. This prevents a single compromised account from granting itself privilege. For the highest-risk requests, two approvers may be required. The cost is speed, so organizations apply deeper approval only where risk justifies it.

> [!note]+ Approval versus JIT
>
> Approval is the decision. Just-in-time access is the time-bounded grant that follows the decision. A workflow without expiry creates standing access; see `[[05-Just-in-Time-Access]]`.

## Background: from tickets to structured workflows

Approval began as informal communication. An engineer sent a message asking for access, and an administrator granted it. This was fast but left no reliable record. As environments grew, organizations used ticketing systems. A ticket captured the request and the decision, which helped audits but often lived outside the access control system. An administrator still had to make the change manually.

Modern PAM workflows integrate the decision with enforcement. A request enters a workflow, an approver decides, and the system automatically creates a time-bounded grant. The decision and the grant are linked, so an auditor can see that an approval produced a specific access change. This integration removes the manual step where mistakes and delays occurred.

The latest designs add risk-based routing. Low-risk requests are approved automatically by policy, while unusual requests go to a human. Requester history, target sensitivity, and current incidents influence the path. This keeps the workflow fast for routine work while preserving human judgement where it matters.

## Workflow states and roles

A request moves through several states. The table below lists the common states and the actor responsible.

| State | Meaning | Responsible actor |
|---|---|---|
| Draft | Requester is preparing the request | Requester |
| Submitted | Request is complete and queued | Requester |
| Validated | Required ticket or change record exists | Workflow engine |
| In review | Approver is evaluating | Approver |
| Approved | Decision is positive | Approver |
| Denied | Decision is negative | Approver |
| Granted | Time-bounded access is active | PAM system |
| Expired | Grant ended automatically | PAM system |
| Closed | Record retained for audit | Workflow engine |

Roles must be separate. The requester cannot approve their own request. An approver cannot grant access to themselves through a request they created. Where two approvers are required, they must be distinct people. The workflow engine should enforce these rules rather than relying on good intentions.

## Architecture of an approval workflow

The diagram below shows how a request becomes a grant.

```mermaid
flowchart TD
  R["Requester submits target, reason, and window"] --> V["Validate change record and requester role"]
  V --> Q{"Risk level"}
  Q -->|Low| A["Automatic policy approval"]
  Q -->|High| H["Assign to human approver"]
  H --> D{"Approver decision"}
  D -->|Deny| N["Notify requester and close"]
  D -->|Approve| G["Create JIT grant with scope and expiry"]
  A --> G
  G --> L["Write decision and grant to audit log"]
  G --> M["Notify requester that access is active"]
```

The risk decision is the branch point. Low-risk requests take an automatic path, which keeps routine work fast. High-risk requests go to a human. Both paths converge on the same grant creation, so enforcement is identical regardless of how approval was obtained. Denials are recorded and communicated, which matters because a silent denial leads users to seek workarounds.

## What makes a good request

A good request is specific. It names the target system, the privilege needed, the reason, and the time window. It links to a change record or incident where required. Vague requests such as "need admin access" cannot be evaluated meaningfully and should be rejected.

Requesters should be guided by a form that enforces required fields. Free-text reasons are useful but should not be the only structure. A set of categories, such as planned maintenance, incident response, or deployment, helps approvers compare requests and helps analysts detect patterns later.

Approvers need context. The workflow should show the requester's role, the target's sensitivity, existing grants, and any related alerts. An approver who sees only a reason string cannot make a good decision. Context must be presented without exposing secrets or unrelated personal data.

## Practical example: a synthetic approval record

This JSON record contains no secret and no real identity.

Purpose: show the fields an approval decision should capture.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "request_id": "PAM-REQ-LAB-0331",
  "requester": "lab-requester-01@example.invalid",
  "target": "lab-web-01.example.invalid",
  "privilege": "lab_web_restart_role",
  "reason_category": "planned_maintenance",
  "reason_detail": "Restart service after synthetic patch",
  "change_record": "CHG-LAB-1088",
  "requested_window_minutes": 60,
  "approver": "lab-approver-01@example.invalid",
  "decision": "approved",
  "decided_at": "2026-11-27T09:15:00Z",
  "grant_id": "PAM-GRANT-LAB-0915"
}
```

Explanation of the fields. `requester` and `approver` are distinct synthetic identities, which enforces separation of duties. `target`, `privilege`, and `requested_window_minutes` define the scope. `reason_category` supports analysis, while `reason_detail` gives the approver context. `change_record` links to change management. `decision`, `decided_at`, and `grant_id` connect the decision to the resulting access.

Execution. A lab validator can confirm that requester and approver differ and that a grant identifier exists when the decision is approved.

Expected output format. A validator should print violations such as `requester equals approver`. No captured output is shown. This example is NOT_TESTED.

Error handling. A missing grant identifier on an approved request must be treated as an inconsistency. Malformed JSON must be rejected.

Security considerations. The record contains identities and targets but no secrets. Limit read access to participants and auditors.

Limitations. The record describes a decision but cannot prove that the approver understood the context. Periodic review of sampled decisions is still needed.

Testing. Set the approver equal to the requester and confirm a violation. Remove the grant identifier and confirm a second violation.

## Practical example: validating a synthetic request in Python

This script applies simple workflow rules. It reads no secrets.

Purpose: show how separation of duties and required fields can be enforced automatically.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Validate a synthetic privileged access request."""
import json
import os
import sys

REQUIRED = ("requester", "target", "privilege", "reason_detail", "change_record")


def validate(request):
    """Return violations for a request dictionary."""
    problems = [field for field in REQUIRED if not str(request.get(field, "")).strip()]
    if request.get("requester") == request.get("approver"):
        problems.append("requester cannot approve own request")
    if request.get("decision") == "approved" and not request.get("grant_id"):
        problems.append("approved request lacks grant id")
    minutes = request.get("requested_window_minutes", 0)
    if not isinstance(minutes, int) or minutes <= 0 or minutes > 240:
        problems.append("invalid requested window")
    return problems


def main():
    path = os.environ.get("PAM_APPROVAL_REQUEST")
    if not path:
        print("Set PAM_APPROVAL_REQUEST to a synthetic JSON path")
        return 2
    with open(path, encoding="utf-8") as handle:
        request = json.load(handle)
    problems = validate(request)
    print(f"Violations: {len(problems)}")
    for problem in problems:
        print(problem)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script checks required fields, self-approval, consistency between approval and grant creation, and a bounded requested window. The maximum of 240 minutes is a synthetic policy value. In a real system these rules would be enforced by the workflow engine with data from authoritative sources.

Execution. Create a synthetic JSON request, set `PAM_APPROVAL_REQUEST`, and run `python3 approval_check.py`.

Expected output format. A count of violations followed by one line per violation. Exact values depend on the input, so no captured output is shown. This code is NOT_TESTED.

Error handling. A missing environment variable produces a message and exit code 2. Malformed JSON raises a parser error.

Security considerations. Approver identity must come from an authoritative directory, not from the request body. This example trusts its input for demonstration.

Limitations. The script does not verify the change record with the change system or check device health.

Testing. Create a complete request and confirm zero violations. Set the approver to the requester and confirm a violation.

## Security analysis

Assets. Request records, approval decisions, approver identities, and the link between decision and grant are the assets.

Threats. An attacker may forge an approval, approve their own request, reuse an old approval for a new grant, or social engineer an approver. A rushed approver may approve without reading the context. A workflow outage may create pressure to bypass the process.

Trust boundaries. Boundaries exist between requester and workflow, between workflow and approver, between workflow and PAM enforcement, and between workflow and audit storage. The approval decision crossing from approver to workflow must be authenticated and integrity protected.

STRIDE summary. Spoofing is addressed by strong authentication of requesters and approvers. Tampering with decisions is addressed by signed records. Repudiation is addressed by retaining the decision with timestamps. Information disclosure is addressed by limiting context to what the approver needs. Denial of service is addressed by clear escalation when approvers are unavailable. Elevation of privilege is addressed by separation of duties and bounded grants.

Residual risks. Approval fatigue can reduce scrutiny. A compromised approver can grant access to an attacker. These risks justify limits on how many approvals one person can handle and monitoring of approval patterns.

## Common mistakes

Mistake one: allowing self-approval. This removes the main purpose of a workflow.

Mistake two: approving without a time limit. The workflow then produces standing access.

Mistake three: vague reasons. Approvers cannot evaluate a request they do not understand.

Mistake four: approving for a different target or privilege than requested. The grant must match the approved scope exactly.

Mistake five: no escalation path. If an approver is unavailable, work stops and users look for alternatives. Define delegates.

## Advanced considerations

Risk-based routing uses signals to decide the approval path. Signals may include target sensitivity, requester history, time of day, and whether an incident is open. Low-risk requests can be approved automatically with a recorded policy decision, which is still an approval in the audit sense.

Delegation ensures continuity. An approver can nominate a delegate for a defined period. Delegation must be time-bounded and recorded, or it becomes a permanent shadow approval right.

Approval workflows integrate with change management and incident systems. A request without a valid change record can be rejected automatically. An incident-driven request can take an expedited path with later review. This connects to `[[20-Emergency-Access]]` and `[[18-Access-Request-and-Approval]]`.

At scale, approval analytics become valuable. Analysts look for approvers who approve everything quickly, requesters who ask repeatedly for the same target, and requests that are denied and then resubmitted with small changes. Each pattern may indicate a control weakness or malicious behaviour.

## A synthetic operational scenario

A lab operator requests access to restart a service. The workflow validates the change record and classifies the request as low risk because the target is a lab web host and the operator has performed this task before. Policy approves automatically and creates a sixty-minute grant. The decision record links the request to the grant.

A second request asks for database administrator rights on a different host. This is high risk because the target is sensitive and the requester has no history for it. The workflow assigns the request to two approvers. Both approve after reviewing the change record. A grant is created for ninety minutes.

Later, an analyst reviews approval patterns and notices that one approver approved dozens of requests within seconds. The analyst samples those decisions and finds that the approver had been using a default approval action. The workflow is adjusted to show more context and to require a short justification for high-risk approvals.

## Audit and compliance view

Auditors ask whether privileged grants require approval, whether requesters and approvers are separate, and whether decisions are retained. The approval record described earlier provides the evidence. NIST SP 800-53 AC-2 and AC-6, plus CIS Controls account management guidance, support this design.

A common finding is that approvals exist but are not linked to the actual grants. Without the link, an auditor cannot prove that an approved decision produced the access that was used. The `grant_id` field in the example exists to close that gap.


## Evolution of the control

The development of approval workflows mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on informal messages asking for administrative access. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, decisions had no reliable timestamp or approver identity. Second, access could be granted without any scope or time limit. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by ticketing systems that captured requests and decisions. The second generation added workflows that triggered the access change automatically, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with risk-based routing with automatic approval for low-risk tasks. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, requester and approver must be different people. Second, a decision must link to the grant it produced. Third, escalation prevents workarounds when approvers are absent. Together they explain why current guidance emphasizes structured, linked decisions instead of informal favours. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside approval workflows.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Ticket then manual change | Simple to adopt | No link to enforcement | Small teams |
| Approval plus JIT grant | Automatic enforcement | Needs reliable identity data | Standard PAM |
| Risk-based routing | Fast for routine work | Requires tuning | Large environments |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For approval workflows, the most common combination is ticket validation, risk routing, and an automatic time-bounded grant.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how approval workflows behaves across a complete task.

1. an operator submits a target, reason, and sixty-minute window
2. the workflow validates the change record
3. medium risk routes the request to one named approver
4. approval creates a grant with the exact requested scope
5. expiry is verified and the full timeline is retained

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for approval workflows rests on three questions. First, how do we know the requester and approver differ Second, how do we know the grant matched the approval Third, how do we know denials were retained A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include request records, approval decisions, grant identifiers, activation events, and expiry verification. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that approvals live in a ticket while grants are created manually with no link. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in approval workflows deployments.

- approvers can select their own delegate without a time limit
- every request is routed to the same approver
- denials produce no notification
- excepted requests are not marked for later review
- the requested window is ignored by the grant service

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

All example outputs described in this note are illustrative and were not captured from a running system.

## Key takeaways

1. Approval is a decision; JIT is the bounded grant that follows it.
2. Requesters and approvers must be distinct, with higher risk requiring more approval.
3. Good requests name the target, privilege, reason, and window.
4. Decisions must be linked to the grants they produce.
5. Automatic approval for low-risk requests keeps the workflow usable.
6. Delegation and escalation prevent workarounds when approvers are unavailable.

## References

- [NIST SP 800-53 Rev. 5: AC-2 and AC-6](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [Microsoft Learn: Privileged Identity Management approval](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-add-approvers) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Just-in-time VM access](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — National Institute of Standards and Technology. July 2025. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
