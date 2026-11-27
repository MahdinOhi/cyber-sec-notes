---
title: Just-in-Time Access
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - just-in-time
  - standing-privilege
  - zero-standing-privilege
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - Microsoft Learn: Just-in-time VM access
  - NIST SP 800-53 Rev. 5
---

# Just-in-Time Access

> [!info]+ Key idea
>
> Just-in-time access, shortened to JIT, grants privileged rights only when they are needed and only for a bounded period. The account is ordinary or inactive the rest of the time. This removes standing privilege, which is access that stays on whether or not anyone is using it.

> [!warning]+ Authorized practice
>
> Use only synthetic identities such as `lab-jit-requester@example.invalid` in an isolated lab. Never include real credentials, approval tokens, or production role assignments in notes or examples.

## Introduction

Standing privilege is the traditional way to administer systems. An engineer is added to an administrator group and stays there until someone removes them. In practice, removal often never happens. The engineer changes teams, goes on leave, or leaves the organization, and the entitlement remains. Over years, many accounts accumulate powerful rights. This is the environment an attacker hopes to find.

Just-in-time access reverses the default. The engineer has no administrative right at rest. When a task requires it, the engineer requests access, states a reason, and receives a grant that expires after a short window. When the window closes, the right disappears automatically. If the engineer's account is compromised on a Tuesday evening, the attacker finds an ordinary account.

JIT is not a single product. It is a pattern implemented by PAM platforms, cloud role assumption, privileged access workstations, and ticketing integrations. What makes a control JIT is the combination of a request, an approval or policy decision, a bounded grant, and automatic expiry. A time limit without a decision is merely a scheduled permission. A decision without expiry is simply an approval step.

> [!important]+ Zero standing privilege
>
> Zero standing privilege is the goal state in which no human account holds administrative rights at rest. Every elevation is requested, approved, time-bound, and logged. Most organizations reach this goal gradually, starting with the most powerful accounts.

## Why JIT matters

The security value of JIT comes from reducing exposure time. A stolen credential is useful only while it unlocks something. If administrative rights exist for thirty minutes after approval, a stolen ordinary credential gives the attacker nothing. If the attacker steals the session itself during the window, the damage is still bounded by the window and by the narrowness of the grant.

JIT also improves accountability. Every grant has a requester, an approver, a reason, and a timestamp. Investigators can correlate an administrative action with a specific approved task. This is a sharp contrast with standing group membership, where an action is attributed to an account that many people may have used.

Operations benefit as well. Because grants expire, the environment naturally cleans itself. There is no need for a yearly campaign to remove old administrator rights, because the rights never became permanent. Review effort shifts from removing entitlements to examining whether past grants were appropriate.

## Models of just-in-time access

JIT appears in several forms. The table below describes the common models and when each is useful.

| Model | Trigger | Grant duration | Best use |
|---|---|---|---|
| Time-bound | Approved window chosen by requester | Minutes to hours | Planned maintenance |
| Approval-bound | Decision by an approver | Short, fixed window | Sensitive changes |
| Task-bound | Linked to a ticket or change record | Until the task closes | Change-controlled environments |
| Risk-bound | Detected condition or incident | Short, adaptive window | Incident response |
| Schedule-bound | Pre-approved recurring window | Fixed daily or weekly slot | Routine batch operations |

These models combine in practice. A request may be linked to a change record, require an approver, and last for two hours. The design principle is that every dimension of the grant is explicit rather than assumed.

## Architecture of a JIT grant

The diagram below shows how a request becomes a temporary grant and then expires.

```mermaid
flowchart TD
  R["Requester submits task and reason"] --> T["Validate ticket or change record"]
  T --> P["Policy engine checks eligibility"]
  P --> A["Approver reviews and decides"]
  A --> G["Create temporary grant with start and end time"]
  G --> N["Notify requester and monitoring"]
  N --> U["Requester uses privilege through gateway"]
  U --> L["Record commands and decisions"]
  G --> X["Scheduler expires grant"]
  X --> V["Verify removal and log result"]
```

The flow has two enforcement points. The first is the approval decision, which answers whether the grant should exist. The second is the expiry job, which answers whether the grant ended. Both must be reliable. A system that grants access but fails to expire it has become a standing privilege generator. For that reason, expiry is verified by a separate check that confirms removal and records the result.

Notice that the ticket validation step comes before policy evaluation. If the organization requires a change record for privileged work, a request without one should fail early. This is a policy decision, not a clerical detail, because it prevents undocumented changes.

## The JIT lifecycle step by step

1. The requester identifies the target system, the task, and the reason.
2. The request system checks that a valid change record or incident exists.
3. The policy engine evaluates eligibility, such as role, training, and device health.
4. An approver reviews the request. For low-risk tasks, policy may approve automatically.
5. The system creates a grant with a start time, an end time, and a narrow scope.
6. The requester authenticates again at the moment of use.
7. The gateway allows the session and records commands.
8. At the end time, the scheduler removes the grant.
9. A verification job confirms removal and writes the result.
10. The grant record is retained for audit and later review.

> [!note]+ Re-authentication matters
>
> Approval proves that a decision was made. It does not prove that the same person is sitting at the keyboard when the grant is used. Require a fresh authentication proof at activation.

## Practical example: validating a JIT request in Python

This example checks a synthetic JIT request against simple rules: an approver must exist, the window must be bounded, and the reason must not be empty.

Purpose: show the smallest useful validation logic for a JIT request.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library, so no installation step is required.

```python
#!/usr/bin/env python3
"""Validate a synthetic just-in-time access request."""
import json
import os
import sys
from datetime import datetime, timedelta

MAX_WINDOW_HOURS = 4


def validate(request, now):
    """Return a list of violation strings for a JIT request dictionary."""
    problems = []
    if not request.get("requester", "").strip():
        problems.append("missing requester")
    if not request.get("reason", "").strip():
        problems.append("missing reason")
    approvers = request.get("approvers", [])
    if len(set(approvers)) < 1:
        problems.append("missing approver")
    if request.get("requester") in approvers:
        problems.append("requester cannot self-approve")
    for field in ("start", "end"):
        try:
            datetime.fromisoformat(request.get(field, ""))
        except (TypeError, ValueError):
            problems.append(f"invalid {field} timestamp")
    if not problems:
        start = datetime.fromisoformat(request["start"])
        end = datetime.fromisoformat(request["end"])
        if end <= start:
            problems.append("end must follow start")
        elif end - start > timedelta(hours=MAX_WINDOW_HOURS):
            problems.append("window exceeds maximum")
        elif end < now:
            problems.append("window already expired")
    return problems


def main():
    path = os.environ.get("PAM_JIT_REQUEST")
    if not path:
        print("Set PAM_JIT_REQUEST to a synthetic JSON path")
        return 2
    with open(path, encoding="utf-8") as handle:
        request = json.load(handle)
    problems = validate(request, datetime(2026, 11, 27, 9, 0))
    print(f"Violations: {len(problems)}")
    for problem in problems:
        print(problem)
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. `validate` checks identity, reason, approval, timestamps, window order, maximum length, and expiry. Self-approval is rejected to preserve separation of duties. The maximum window of four hours is a synthetic policy value; a real organization chooses its own limit based on risk. The `main` function uses a fixed current time so the result is deterministic in a lab.

Execution. Create a JSON file with synthetic fields `requester`, `reason`, `approvers`, `start`, and `end`, set `PAM_JIT_REQUEST`, and run `python3 jit_validate.py`.

Expected output format. A count of violations followed by one line per violation. Exact counts depend on the input, so no captured output is shown. This code is NOT_TESTED; treat any displayed result as illustrative.

Error handling. A missing environment variable produces a message and exit code 2. Malformed JSON raises a parser error. Missing fields are reported as violations rather than crashing.

Security considerations. The approver list must come from an authoritative source, not from the request itself. This example trusts the input file for demonstration; a production system would resolve approvers from the directory and verify that the approver's decision was signed.

Limitations. The script does not check device health, ticket validity, or role eligibility. It validates shape, not truth. It also does not expire grants; that is the job of the scheduler described in the architecture section.

Testing. Create one valid request and confirm zero violations. Change the end time to six hours later and confirm the window violation. Set the requester as the approver and confirm the self-approval violation.

## Security analysis

Assets. The request record, the approval decision, the temporary grant, and the expiry evidence are the assets.

Threats. An attacker may forge an approval, reuse an expired grant, extend a window repeatedly, or request many small grants to approximate standing access. An approver may approve without reading the request. A scheduler failure may leave grants active.

Trust boundaries. Boundaries exist between the requester and the request system, between the request system and the approver, between the policy engine and the target, and between the scheduler and the directory. Each boundary must verify identity and integrity.

STRIDE summary. Spoofing is addressed by strong authentication at request and activation. Tampering with approval is addressed by signed decisions and append-only records. Repudiation is addressed by retaining request and decision history. Information disclosure is addressed by limiting who can see reasons and target details. Denial of service is addressed by designing a safe fallback for scheduler outages. Elevation of privilege is controlled by eligibility checks and narrow scope.

Residual risks. Repeated short grants can create near-continuous privilege. Approval fatigue can make approvers rubber-stamp requests. A compromised approver can grant access to an attacker. Programs address these with anomaly detection, approval limits, and periodic review of grant patterns.

## Common mistakes

Mistake one: calling a control JIT when the grant never expires. Without expiry, it is simply an approval workflow on top of standing access.

Mistake two: allowing self-approval. This removes separation of duties and makes phishing far more effective.

Mistake three: making the window so long that it covers the whole working day. The goal is a short window tied to a task, not a daily login session.

Mistake four: forgetting non-interactive systems. Service accounts also need short-lived credentials, though they use managed identities or dynamic secrets rather than approval prompts; see `[[15-Secrets-Management-and-PIG]]`.

Mistake five: no monitoring of grants. Every grant should be visible to the security team in near real time, not only in a monthly report.

## Advanced considerations

Cloud platforms implement JIT natively. Just-in-time virtual machine access opens a management port only for an approved source address and time window. Role assumption issues temporary credentials that expire automatically. Both are documented by the providers; Microsoft Learn and the cloud provider documentation are listed in the references.

JIT pairs naturally with just-enough-administration. JIT limits when access exists; JEA limits what it can do. Combining them gives a grant that is both short and narrow. A mature design also uses device health and risk signals: a request from an unmanaged or non-compliant device is denied even if an approver agrees. This is a Zero Trust pattern, described in NIST SP 800-207.

Emergency access is the deliberate exception to JIT. When the normal approval path is unavailable, a tested break-glass procedure takes over. It must still produce evidence; see `[[20-Emergency-Access]]` and `[[03-Shared-and-Break-Glass-Accounts]]`.

At large scale, JIT decisions become automated. Low-risk requests are approved by policy, high-risk requests go to a human, and unusual patterns trigger investigation. The audit data from grants becomes a rich source for detecting insider misuse.

## Background: from standing access to ephemeral grants

For most of computing history, administrative rights were permanent. An operator was added to an administrator group and remained there. This was acceptable when systems were few and changes were rare. As environments grew, the number of privileged accounts grew with them. Reviews found the same pattern repeatedly: engineers who had changed roles kept old rights, service accounts outlived their applications, and nobody knew the full list of privileged accounts.

The first response was periodic access review. Once a quarter, managers confirmed that each administrator still needed their rights. This helped, but it was slow and error prone. A compromised account remained powerful for months between reviews. It also created a large administrative burden, so reviews were often rushed.

Just-in-time access appeared as a better answer. Instead of reviewing who holds standing privilege, remove the standing privilege. Microsoft popularized the term with its Just Enough Administration and privileged identity management features, and cloud providers added native temporary role assumption. The shift is from "who is allowed to be an administrator" to "who may become an administrator, when, and for how long".

This history explains why JIT and JEA are usually deployed together. Removing standing access is only safe if the remaining elevation path is narrow enough to do the work. Conversely, narrowing commands is less useful if the narrow role is active all the time. The two patterns are complementary halves of one design.

## Operational considerations

JIT changes how help desk and operations teams work. A request that once took seconds now requires an approval. If the process is slow or confusing, people will look for workarounds. Good implementations invest in a simple request experience, clear approval notifications, and automatic approval for low-risk tasks. The goal is to make the secure path the easiest path.

Time zone handling deserves attention. A grant window measured in local time can be ambiguous across regions. Store times in a standard format with an explicit offset, and display them in the requester's local time. A window that ends at 17:00 in one region may be midnight in another, which matters when an approver reviews an overnight request.

Expiry must be independent of the requester. If a user can extend their own window repeatedly, the control becomes standing access in small pieces. Never allow self-extension. Require a new request with a new reason, and treat repeated extensions as a behaviour worth investigating.

Monitoring should include the approvals themselves. A sudden rise in grants, an approver who approves everything in seconds, or a requester who asks for the same target every day are all signals. These patterns are easier to see because JIT produces structured data for every grant, unlike static group membership.

## Practical example: scheduling and verifying expiry

The following Python example checks whether a synthetic grant should be expired and prints the verification result. It performs no real directory changes.

Purpose: show the expiry half of JIT, which is as important as the grant half.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library, so no installation step is required.

```python
#!/usr/bin/env python3
"""Simulate expiry checks for synthetic JIT grants."""
import csv
import os
import sys
from datetime import datetime

CHECK_TIME = datetime(2026, 11, 27, 14, 0)


def evaluate(path):
    """Read grant records and report those requiring expiry action."""
    actions = []
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            grant_id = row["grant_id"]
            try:
                end = datetime.fromisoformat(row["end_time"])
            except ValueError:
                actions.append((grant_id, "invalid end time"))
                continue
            if end <= CHECK_TIME and row["removed"].lower() != "yes":
                actions.append((grant_id, "expired but still active"))
            elif end > CHECK_TIME and row["removed"].lower() == "yes":
                actions.append((grant_id, "removed before expiry"))
    return actions


def main():
    path = os.environ.get("PAM_JIT_GRANTS")
    if not path:
        print("Set PAM_JIT_GRANTS to a synthetic CSV path")
        return 2
    actions = evaluate(path)
    print(f"Expiry findings: {len(actions)}")
    for grant_id, reason in actions:
        print(f"{grant_id}: {reason}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script reads a comma-separated values file of grant records. It flags two problems: a grant whose end time has passed but has not been removed, and a grant removed before its end time, which may indicate an incorrect change. `CHECK_TIME` is fixed so the lab result is deterministic. The script does not modify any system.

Execution. Create a synthetic CSV with columns `grant_id`, `end_time`, and `removed`, set `PAM_JIT_GRANTS`, and run `python3 jit_expiry.py`.

Expected output format. A count of findings followed by one line per finding in the form `grant_id: reason`. Exact numbers depend on the input, so no captured output is shown. This code is NOT_TESTED; treat displayed results as illustrative.

Error handling. A missing environment variable produces a message and exit code 2. A malformed timestamp is reported as a finding. A missing column raises a key error, which should be handled in production.

Security considerations. Grant records reveal administrative activity and should be access controlled. Do not include reasons containing sensitive project details in a shared report.

Limitations. The script trusts the `removed` flag. A mature implementation queries the directory or cloud platform directly to confirm that the right is gone. It also does not check whether the expiry job itself ran on time.

Testing. Create three synthetic rows: an active grant with a future end time, an expired grant still marked active, and a grant removed early. Confirm two findings. Change the early grant to a future end time and confirm the finding clears.

## Integration with other controls

JIT does not replace authentication. A grant is useful only if the person activating it proves identity at that moment. Phishing-resistant multi-factor authentication is preferred for administrative activation; the MFA folder of this vault covers the available methods and their strengths.

JIT also depends on accurate identity data. If a person's role is wrong in the directory, policy may grant the wrong capability. This connects JIT to identity governance and lifecycle management, described in the IAM Fundamentals folder at `11-Identity-and-Access-Management/IAM-Fundamentals/`.

Device health is another input. A request from a managed, compliant privileged access workstation can be approved automatically, while a request from an unknown device goes to a human or is denied. This is a Zero Trust decision: identity, device, and context are all evaluated rather than trusting the network location.

Finally, JIT produces the data needed for detection. Security information and event management systems can correlate grants with sign-ins, alerts, and changes. A grant followed by unusual command activity is a strong signal. Note `[[25-Command-Auditing]]` describes the command-level evidence.

## A synthetic operational scenario

Consider a lab database administrator who must apply a security patch to one production-like database in the lab. The account has no standing administrative role. The administrator opens a request, attaches the change record, and asks for a two-hour grant scoped to that one database. Policy confirms the change record is approved and the administrator is trained. An approver accepts.

At activation, the administrator authenticates with a hardware security key and connects through the gateway. The grant permits only the patching role on the named database. Commands are recorded. After ninety minutes the work finishes and the administrator ends the session. At two hours the grant expires, and a verification job confirms that the role assignment is gone. A weekly review samples grants and confirms that reasons match the recorded changes.

Contrast this with a standing-role design. The same administrator would hold the patching role permanently. A phished credential would give an attacker the same power at any time. The JIT design limits both the window and the scope, and it leaves a reviewable trail.

## Audit and compliance view

Auditors value JIT because it produces structured evidence. For each grant they can see the requester, the approver, the reason, the scope, the start and end times, and the recorded activity. This maps naturally to least privilege and account management controls in NIST SP 800-53 and the CIS Controls.

A common audit finding is that JIT exists on paper but grants are never removed. When this happens, the organization has built an approval layer on top of standing access. Auditors test this by sampling grants after their end time and confirming removal. The expiry verification job described earlier exists precisely to make this test pass reliably.

## Key takeaways

1. JIT grants privilege for a bounded window and removes it automatically.
2. Zero standing privilege is the goal state, approached gradually.
3. A real JIT control includes a request, a decision, a narrow grant, activation authentication, and verified expiry.
4. Time-bound, approval-bound, task-bound, risk-bound, and schedule-bound models can be combined.
5. Self-approval and missing expiry are the two most common design failures.
6. JIT and JEA are complementary: one controls when, the other controls how much.

## References

- [Microsoft Learn: Just-in-time VM access](https://learn.microsoft.com/en-us/azure/defender-for-cloud/just-in-time-access-usage) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-6 Least Privilege](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Learn: Privileged Identity Management overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure) — Microsoft. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [MITRE ATT&CK: Privilege Escalation Tactic](https://attack.mitre.org/tactics/TA0004/) — MITRE. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
