---
title: Secrets Management and Privileged Identity Governance
module: Identity and Access Management
category: Privileged Access Management
difficulty: Advanced
tags:
  - privileged-access-management
  - secrets-management
  - pig
  - governance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - HashiCorp Vault Documentation
  - Microsoft Learn: Privileged Identity Management
---

# Secrets Management and Privileged Identity Governance

> [!info]+ Key idea
>
> Secrets management protects non-human credentials, while Privileged Identity Governance, shortened to PIG, governs human privileged roles. Together they cover both kinds of powerful identity: software that needs a credential and people who need elevated rights.

> [!warning]+ Authorized practice
>
> Every identity and secret path in this note is synthetic, such as `svc-lab-app@example.invalid` and `lab/pam/apps/web01/db`. Never include real credentials, tokens, keys, or production role names in notes.

## Introduction

Two disciplines meet in this note. Secrets management deals with credentials used by software: passwords, tokens, keys, and certificates that applications need in order to function. Privileged Identity Governance deals with powerful roles assigned to people: who may hold them, under what conditions, for how long, and with what approval. Both are forms of privileged access control, but they use different mechanisms because their subjects are different.

A human administrator can authenticate interactively, answer a multi-factor challenge, and respond to an approval prompt. A service account cannot. Secrets management therefore relies on workload identity, short-lived credentials, and automated rotation. PIG relies on requests, approvals, time-bounded activation, and access review. Treating them as one problem leads to controls that fit neither subject well.

Organizations often have a vault but no governance for human roles, or a governance platform but hardcoded secrets in applications. A mature program covers both. This note explains each discipline and then shows how they connect through shared inventory, policy, and audit.

## Background: two converging histories

Secrets management grew out of application development. Developers needed a way to keep database passwords and application programming interface keys out of source code. Early solutions used environment variables or encrypted configuration files. Vaults appeared as a central service with encryption, access control, and audit. The concept expanded to dynamic secrets, where the vault issues a short-lived credential instead of storing a permanent one.

Privileged Identity Governance grew out of identity governance and administration. Organizations needed to control who held powerful directory or cloud roles. Manual group membership was replaced by request and approval workflows, time-bounded activation, and periodic reviews. Microsoft popularized the term with its Privileged Identity Management service, and similar capabilities exist in other platforms.

The two histories converge because modern systems blur the line between people and software. A deployment pipeline is software but may act on behalf of a person. A human administrator may use a script that needs a secret. A cloud role may be assumed by both a person and a workload. A unified inventory and a shared audit trail are needed to understand the whole picture.

## Secrets management fundamentals

A secret is a credential value that grants access. Secrets management is the practice of storing, distributing, rotating, and auditing these values through a controlled system. The core rules are simple to state and hard to implement consistently.

Secrets never appear in source code. Source control preserves history, so removing a value from the current version does not remove it from the repository. Secrets never appear in logs. Logging frameworks and debugging tools often print variables, so redaction and careful handling are required. Secrets are unique per workload, so one compromise does not affect every application. Secrets are short-lived where the target supports it. Secrets have owners who decide whether they are still needed.

The vault is the usual implementation. It authenticates callers, evaluates policy, issues credentials, and records everything. Workloads authenticate with platform-issued identities or certificates rather than a stored password. This removes the circular problem of needing one secret to fetch another.

> [!important]+ Workload identity first
>
> The best way to protect a secret is to avoid giving the workload a static credential at all. Use a managed identity or certificate issued by the platform. See `[[02-Administrative-Root-and-Service-Accounts]]`.

## Privileged Identity Governance fundamentals

PIG controls powerful human roles. Its core capabilities are eligibility, activation, approval, justification, time limits, and review.

Eligibility means a user is allowed to request a role but does not hold it permanently. Activation is the act of turning the role on for a bounded period. Approval may be required, often from a designated approver. Justification requires the user to state a reason. Time limits bound the activation. Review confirms that eligibility remains appropriate.

These capabilities implement zero standing privilege for human roles. The user is ordinary at rest and becomes powerful only for an approved task. This reduces the value of a stolen account. It also produces structured evidence for every activation.

PIG differs from a simple approval workflow because it manages the whole lifecycle of eligibility, including assignment, activation, expiry, and review. A workflow decides one request; PIG governs the role over time. The two are connected: the workflow is the decision mechanism that PIG uses.

## Comparison of the two disciplines

| Dimension | Secrets management | Privileged Identity Governance |
|---|---|---|
| Subject | Software and workloads | Human administrators |
| Authentication | Workload identity or certificate | Interactive MFA |
| Access pattern | Automatic at run time | Request and activation |
| Lifetime | Seconds to hours, often dynamic | Minutes to hours |
| Rotation | Automated and frequent | Not applicable to a role |
| Enforcement point | Vault and target | Identity platform and PAM |
| Main evidence | Retrieval and lease logs | Activation and approval records |
| Main risk | Hardcoded secret in code or logs | Standing role and approval fatigue |

The table shows why one tool rarely covers both. A vault is optimized for machine callers and automatic issuance. A PIG platform is optimized for human requests and decisions. A complete program uses both and correlates their logs.

## Architecture: one environment, two paths

The diagram below shows how secrets management and PIG converge at the target and the audit store.

```mermaid
flowchart TD
  H["Human administrator"] --> P["PIG eligibility and activation"]
  P --> A["Approval and justification"]
  A --> G["Temporary role assignment"]
  G --> T["Target system"]
  W["Workload or service"] --> I["Platform-issued identity"]
  I --> V["Vault policy evaluation"]
  V --> D["Dynamic or stored credential"]
  D --> T
  G --> L["Central audit store"]
  P --> L
  V --> L
  D --> L
```

The human path begins with eligibility and activation, produces a temporary role, and reaches the target. The workload path begins with a platform identity, produces a dynamic credential, and reaches the same target. Both paths write to a central audit store. The convergence is deliberate: investigators need one place to correlate a human activation with a workload credential use.

Notice that the human path does not fetch a secret from the vault, and the workload path does not go through approval. Each follows the mechanism appropriate to its subject. Forcing both through one path would weaken one of them.

## Practical example: a unified inventory record

This JSON record describes both a human privileged role and a workload credential in one synthetic inventory. It contains no secret.

Purpose: show how correlated inventory data supports governance of both subjects.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "resource_id": "PAM-RES-LAB-0442",
  "target": "lab-db-01.example.invalid",
  "human_path": {
    "role": "lab_db_breakfix_role",
    "eligible_users": [
      "lab-admin-02@example.invalid",
      "lab-admin-03@example.invalid"
    ],
    "require_approval": true,
    "max_activation_minutes": 90,
    "require_justification": true
  },
  "machine_path": {
    "workload": "svc-lab-backup@example.invalid",
    "identity_type": "managed_identity",
    "secret_path": "lab/pam/apps/backup/db",
    "lease_seconds": 3600,
    "rotation": "dynamic"
  },
  "review_owner": "lab-security@example.invalid",
  "review_due": "2026-12-27"
}
```

Explanation of the fields. The `human_path` object defines eligibility, approval, activation limit, and justification for a human role. The `machine_path` object defines a workload identity, a secret path, a lease, and dynamic rotation. Both paths lead to the same target. `review_owner` and `review_due` make the record part of a periodic review process.

Execution. A lab validator can confirm that the eligible user list does not contain the workload identity and that both paths have a time limit.

Expected output format. A validator should print violations such as `human_path: no activation limit`. No captured output is shown. This example is NOT_TESTED.

Error handling. A missing review owner must be reported as a finding. Malformed JSON must be rejected.

Security considerations. The record reveals role names and workload identities but no secrets. Limit read access.

Limitations. The record is a policy description, not enforcement. It cannot prove that activation or issuance actually followed the rules.

Testing. Remove the activation limit and confirm a finding. Add the workload identity to the eligible users list and confirm a second finding.

## Practical example: checking review status in Python

This script checks synthetic inventory records for overdue reviews. It reads no secrets.

Purpose: show how governance data can be validated automatically.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Find overdue reviews in a synthetic PAM inventory."""
import csv
import os
import sys
from datetime import date

TODAY = date(2026, 11, 27)


def review_findings(path):
    """Return resource identifiers whose review date has passed."""
    findings = []
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            if not row.get("review_owner", "").strip():
                findings.append((row["resource_id"], "no review owner"))
                continue
            try:
                due = date.fromisoformat(row["review_due"])
            except ValueError:
                findings.append((row["resource_id"], "invalid review date"))
                continue
            if due < TODAY:
                findings.append((row["resource_id"], "review overdue"))
    return findings


def main():
    path = os.environ.get("PAM_UNIFIED_INVENTORY")
    if not path:
        print("Set PAM_UNIFIED_INVENTORY to a synthetic CSV path")
        return 2
    findings = review_findings(path)
    print(f"Findings: {len(findings)}")
    for resource_id, reason in findings:
        print(f"{resource_id}: {reason}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script checks two conditions: every resource needs a review owner, and the review date must be valid and not in the past. Both conditions support the governance requirement that every privileged object has an accountable owner.

Execution. Create a synthetic CSV with columns `resource_id`, `review_owner`, and `review_due`, set `PAM_UNIFIED_INVENTORY`, and run `python3 review_check.py`.

Expected output format. A count of findings followed by one line per finding. Exact counts depend on the input, so no captured output is shown. This code is NOT_TESTED.

Error handling. A missing environment variable produces a message and exit code 2. Malformed dates are reported as findings.

Security considerations. The inventory file contains identities and targets but no secrets. Store it access controlled.

Limitations. The script checks metadata only. It cannot decide whether a role remains appropriate.

Testing. Create three synthetic rows: a clean record, one without an owner, and one overdue. Confirm two findings.

## Security analysis

Assets. Secret values, role definitions, workload identities, approval records, and the unified inventory are the assets.

Threats. An attacker may steal a hardcoded secret, request a role under a false pretext, approve their own activation, or exploit a workload identity with excessive scope. A forgotten secret or role remains valid indefinitely.

Trust boundaries. Boundaries exist between workloads and the vault, between humans and the PIG platform, between both and the target, and between all of them and the audit store. Each boundary requires authentication and integrity protection.

STRIDE summary. Spoofing is addressed by workload identity and interactive MFA. Tampering with role definitions is addressed by change control. Repudiation is addressed by activation and retrieval records. Information disclosure is addressed by keeping secrets out of code and logs. Denial of service is addressed by redundant vault and identity services. Elevation of privilege is addressed by eligibility, approval, and narrow scopes.

Residual risks. A workload with a valid credential can leak it. A human with an approved role can misuse it. These risks justify short lifetimes, behaviour monitoring, and periodic review; see `[[25-Command-Auditing]]` and `[[27-Service-Account-Governance]]`.

## Common mistakes

Mistake one: applying human approval to service accounts. Workloads cannot respond to prompts; use platform identity instead.

Mistake two: storing a long-lived secret for a workload when a managed identity is available. This creates a permanent credential that must be protected and rotated.

Mistake three: giving a human permanent eligibility without review. Eligibility is still a privileged state and must be revisited.

Mistake four: separate audit stores for secrets and roles. Correlation becomes manual and investigations slow down.

Mistake five: no owner for a secret or role. Nobody then dares to remove it when it is no longer needed.

## Advanced considerations

Dynamic secret engines and PIG activation are both forms of short-lived privilege. One applies to credentials; the other applies to roles. A mature design uses the shortest feasible lifetime for each and aligns them so that a human activation and any workload credential it triggers expire around the same time.

Access reviews query the unified inventory and ask owners to confirm each privileged object. Review evidence should include the decision, the reviewer, and the timestamp. Findings that are not resolved should escalate rather than being carried forward indefinitely.

Cloud platforms provide native tools for both disciplines. Managed identities and short-lived role credentials cover workloads. Privileged identity management services cover human roles. Integrating these with the vault and the PAM gateway gives a consistent policy layer across on-premises and cloud systems; Microsoft Learn documentation is listed in the references.

At scale, correlation becomes the main challenge. A single investigation may involve a human activation, a workload credential issuance, several sessions, and changes in a directory. A shared session or correlation identifier across systems makes this tractable.

## A synthetic operational scenario

A lab application needs to write to a database during a deployment. The deployment is initiated by a human administrator who activates a temporary deployment role through PIG. The deployment pipeline runs under a managed identity and requests a dynamic database credential from the vault. The credential is valid for one hour. The human role is valid for ninety minutes. Both actions write to the central audit store with the same change record.

After the deployment, the credential expires automatically and the human role ends. A reviewer later compares the activation record with the credential issuance and confirms that the times align. If the credential had outlived the human role, that would be a finding, because the workload could continue using privileged access after the person's authorization ended.

## Audit and compliance view

Auditors ask how the organization controls both human privileged roles and machine credentials. A program that maintains a unified inventory, enforces approval and activation for people, uses short-lived credentials for workloads, and writes all events to a central store provides a coherent answer. NIST SP 800-53 access control and audit families, CIS Controls account management, and HashiCorp Vault documentation support the design.


## Evolution of the control

The development of secrets management and privileged identity governance mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on hardcoded application passwords and permanent administrator groups. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, machine credentials had no owner or lifetime. Second, human roles stayed active after the task ended. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by vaults for application secrets and group reviews for administrators. The second generation added request and activation for people, workload identity for software, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with dynamic issuance, eligibility, and a shared audit store for both paths. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, people and software need different authentication mechanisms. Second, one inventory and one audit store make correlation possible. Third, short lifetimes reduce the value of any stolen credential. Together they explain why current guidance emphasizes separate paths with shared evidence instead of one mechanism for every subject. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside secrets management and privileged identity governance.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Static secret in vault | Widely supported | Still a long-lived value | Legacy applications |
| Dynamic secret | No permanent credential | Needs a capable target | Databases and clouds |
| PIG activation | Human decision and time limit | Not usable by software | Administrative roles |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For secrets management and privileged identity governance, the most common combination is managed identities for workloads and eligibility plus activation for people.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how secrets management and privileged identity governance behaves across a complete task.

1. a human activates a temporary deployment role with approval
2. the pipeline authenticates with a platform identity
3. the vault issues a database credential with a one-hour lease
4. both paths write to the central audit store with a change record
5. the role ends and the credential expires at their planned times

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for secrets management and privileged identity governance rests on three questions. First, how do we know the workload never used a static password Second, how do we know the human role was approved Third, how do we know both events can be correlated A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include activation records, approval decisions, workload identity logs, lease records, and inventory review evidence. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that the vault and the identity platform keep separate audit stores. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in secrets management and privileged identity governance deployments.

- a service account is sent through an approval workflow
- a workload credential outlives the human authorization behind it
- eligibility is never reviewed
- secret paths have no owner
- the two systems use different identifiers for the same change

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

All example outputs described in this note are illustrative and were not captured from a running system.

## Key takeaways

1. Secrets management governs non-human credentials; PIG governs human privileged roles.
2. Use workload identity or certificates for software, not interactive approval.
3. Use eligibility, approval, justification, and time limits for human roles.
4. Maintain a unified inventory with owners and review dates for both.
5. Send both paths to one audit store so events can be correlated.
6. Align lifetimes so a workload credential does not outlive the human authorization behind it.

## References

- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [HashiCorp Vault: Dynamic Secrets](https://developer.hashicorp.com/vault/docs/concepts/dynamic-secrets) — HashiCorp. Accessed 2026-11-27.
- [Microsoft Learn: Privileged Identity Management overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-2, AC-6, AU-12](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — National Institute of Standards and Technology. July 2025. Accessed 2026-11-27.
