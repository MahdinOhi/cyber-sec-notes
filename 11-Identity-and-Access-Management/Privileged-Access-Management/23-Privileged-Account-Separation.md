---
title: Privileged Account Separation
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - separation-of-duties
  - account-separation
  - security
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - CIS Controls v8
---

# Privileged Account Separation

> [!info]+ Key idea
>
> Privileged account separation means using distinct identities for distinct roles, people, and duties. A standard account stays separate from an administrative account, one administrator's account stays separate from another's, and the duty to request access stays separate from the duty to approve it. Separation turns a single compromise into a limited event.

> [!warning]+ Authorized practice
>
> All identities in this note are synthetic, such as `lab-user-21@example.invalid` and `lab-admin-21@example.invalid`. Never include real account names, credentials, or approval records in notes.

## Introduction

Account separation applies several related ideas. The first is separating daily work from administration. A person uses a standard account for email, browsing, and document work, and a different account for privileged tasks. The second is separating people from one another. Each administrator has a personal account, so actions can be attributed. The third is separating duties. The person who requests a change is not the person who approves it.

These ideas are often discussed together but solve different problems. Separating daily work from administration reduces the chance that malicious content reaches a privileged context. Separating people preserves attribution. Separating duties prevents one actor from completing a sensitive operation alone.

The opposite of separation is sharing. A shared administrator password, a common service account used by several applications, and an approver who also requests access are all forms of concentration. Concentration amplifies mistakes, compromises, and abuse. Separation reduces the blast radius of each.

> [!note]+ Related notes
>
> `[[03-Shared-and-Break-Glass-Accounts]]` explains why shared accounts are risky. `[[22-Least-Privilege-for-Admin]]` covers the related principle of limiting rights. `[[13-Approval-Workflow]]` covers separation of duties in approvals.

## Background: from shared superuser to personal accounts

Early systems had one superuser password shared by a small group. This was simple, and it made attribution impossible. When something changed, nobody could say who did it. As systems multiplied, the shared superuser became a serious liability.

The first improvement was personal accounts with elevated rights. Each administrator had their own name, so logs could attribute actions. A further improvement was the dual-account model, in which a person has a standard account and a separate administrative account. The standard account is where email and browsing happen. The administrative account is used only from a hardened workstation for management tasks.

Modern PAM adds separation of duties at the decision layer. A requester cannot approve their own access. A person who creates a vault policy cannot deploy it alone. A custodian who releases an emergency credential cannot be the person who declared the emergency. Each split adds a step but removes a single point of failure.

## Dimensions of separation

| Dimension | Separated | Concentrated risk |
|---|---|---|
| Person | Each admin has a personal account | Shared account hides attribution |
| Role | Standard and admin accounts differ | Daily browsing reaches privilege |
| Duty | Requester and approver differ | Self-approval |
| System | Tier-zero credentials stay on tier zero | Credential theft from low tier |
| Function | Create, approve, and deploy policy are separate | Malicious policy change |
| Environment | Lab and production identities differ | Test activity affects production |

Each dimension should be examined during design. A strong design separates across several, not just one.

## Dual-account model

The dual-account model gives each administrator two accounts. The standard account has ordinary rights and is used for email, web browsing, chat, and document work. The administrative account has elevated rights and is used only for management tasks, ideally from a privileged access workstation.

The accounts should have different names and different credentials. Multi-factor authentication on the administrative account should be phishing resistant where possible. The administrative account should not be used to read email or open attachments. The standard account should not be granted elevated rights, because that would collapse the separation.

This model is sometimes resisted as inconvenient. The answer is to make the secure path convenient: provide a dedicated workstation, a single sign-on path to the administrative account, and clear guidance on when to switch.

## Person-to-person separation

Every administrator should have a unique account. Shared accounts should be routed through a broker that authenticates the individual before use; see `[[03-Shared-and-Break-Glass-Accounts]]`. Unique accounts support attribution, targeted revocation, and precise role assignment.

Attribution matters during incidents. If a configuration is changed at 02:00 and only one administrator had an active grant, the investigation has a clear starting point. With a shared account, the investigator must reconstruct who knew the password, which is slow and uncertain.

Targeted revocation matters during offboarding. When one person leaves, only their account needs to be disabled. A shared credential requires rotation that affects everyone; see `[[21-Credential-Revocation]]`.

## Separation of duties

Separation of duties prevents one actor from completing a sensitive operation alone. Common splits include requester and approver, policy author and policy deployer, and emergency declarant and credential custodian.

Separation of duties can be static or dynamic. Static separation assigns incompatible roles permanently, so a person can never hold both. Dynamic separation allows a person to hold both roles but prevents them from exercising both on the same request. Dynamic separation is more flexible but requires careful enforcement.

Embedding separation in the workflow is essential. If the system allows a user to select their own approver or to approve their own request, the control exists only on paper. The workflow must enforce distinct identities from authoritative data.

## Architecture of separated identities

The diagram below shows how separate accounts and duties converge on a controlled session.

```mermaid
flowchart TD
  S["Administrator standard account"] --> D["Daily work: email and browsing"]
  A["Administrator privileged account"] --> MFA["Phishing-resistant MFA"]
  MFA --> W["Privileged access workstation"]
  W --> G["Gateway checks identity and grant"]
  R["Separate approver identity"] --> P["Approval decision"]
  P --> G
  G --> V["Vault releases credential to gateway"]
  V --> T["Target system"]
  G --> L["Audit log attributes action to privileged account"]
```

The standard account never reaches the target. The privileged account reaches it only through a workstation, a gateway, and an approval decision from a separate identity. The audit log attributes the action to the privileged account, which is linked to one person.

## Practical example: a synthetic separation policy

This JSON document expresses separation rules for a lab environment. It contains no secret.

Purpose: define which role pairs are incompatible and which controls apply.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "policy_id": "PAM-SEP-LAB-0066",
  "dual_account_required": true,
  "standard_account_suffix": "-std",
  "admin_account_suffix": "-adm",
  "incompatible_role_pairs": [
    ["lab_request_role", "lab_approve_role"],
    ["lab_policy_author", "lab_policy_deployer"],
    ["lab_emergency_declarant", "lab_custodian"]
  ],
  "enforce_dynamic_separation": true,
  "require_privileged_workstation": true,
  "audit_attribution": "personal_admin_account"
}
```

Explanation of the fields. `dual_account_required` mandates separate daily and administrative accounts. The two suffix fields define a naming convention. `incompatible_role_pairs` lists roles that must not be exercised by the same person on the same operation. `enforce_dynamic_separation` applies the rule per request rather than permanently blocking role assignment. `require_privileged_workstation` adds an environment control. `audit_attribution` states that actions are recorded against personal accounts.

Execution. A lab validator can confirm that each pair contains two distinct roles and that dual accounts are required.

Expected output format. A validator should print violations such as `incompatible pair has identical roles`. No captured output is shown. This example is NOT_TESTED.

Error handling. An empty pair list must be reported as a configuration gap. Malformed JSON must be rejected.

Security considerations. The policy file contains no secrets but reveals control design. Limit read access.

Limitations. The document describes intent. Enforcement depends on the workflow and directory.

Testing. Add a pair with identical roles and confirm a violation. Set dual accounts to false and confirm a second violation.

## Practical example: detecting shared-account patterns in Python

This script flags synthetic accounts that appear to be shared. It reads no secrets.

Purpose: find generic names and accounts without a personal owner.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Flag synthetic accounts that look shared rather than personal."""
import csv
import os
import sys

GENERIC_TOKENS = ("admin", "service", "shared", "generic", "root")


def review(path):
    """Return findings for accounts lacking personal attribution."""
    findings = []
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            account = row.get("account", "unknown").lower()
            owner = row.get("owner", "").strip()
            if not owner:
                findings.append((row.get("account", "unknown"), "no owner"))
            elif any(token in account for token in GENERIC_TOKENS) and owner == "team":
                findings.append((row.get("account", "unknown"), "generic account with team owner"))
    return findings


def main():
    path = os.environ.get("PAM_ACCOUNT_LIST")
    if not path:
        print("Set PAM_ACCOUNT_LIST to a synthetic CSV path")
        return 2
    findings = review(path)
    print(f"Findings: {len(findings)}")
    for account, reason in findings:
        print(f"{account}: {reason}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script flags accounts with no owner and generic accounts whose owner is a team rather than a person. A team-owned privileged account is a common form of sharing, because several people may use it.

Execution. Create a synthetic CSV with columns `account` and `owner`, set `PAM_ACCOUNT_LIST`, and run `python3 separation_check.py`.

Expected output format. A count of findings followed by one line per finding. Exact counts depend on the input, so no captured output is shown. This code is NOT_TESTED.

Error handling. A missing environment variable produces a message and exit code 2. Missing fields yield findings.

Security considerations. The input contains account names and owners. Store it access controlled.

Limitations. A personal-looking name does not prove individual use. Correlation with authentication records is needed.

Testing. Create a generic account with a team owner and a personal account with a person owner. Confirm one finding.

## Security analysis

Assets. Account identities, role assignments, approval records, and the mapping between accounts and people are the assets.

Threats. An attacker exploits a shared account to hide activity, self-approves a request, or uses a daily account that has accumulated elevated rights. An insider uses a colleague's account when that person is absent.

Trust boundaries. Boundaries exist between standard and privileged accounts, between requester and approver, between workstation and gateway, and between accounts and people. Each boundary must be enforced technically.

STRIDE summary. Spoofing is addressed by unique accounts and strong authentication. Tampering with role assignments is addressed by change control. Repudiation is addressed by attributing actions to personal accounts. Information disclosure is addressed by keeping high-tier credentials off low-tier machines. Denial of service is addressed by delegation when an approver is unavailable. Elevation of privilege is addressed by incompatible role rules and tiering.

Residual risks. A person may share their own credentials voluntarily. A compromised privileged account still provides access. These risks justify monitoring and user education.

## Common mistakes

Mistake one: granting elevated rights to the standard account. This collapses the dual-account model.

Mistake two: using one administrative account for a whole team. Attribution is lost.

Mistake three: allowing self-approval. This removes separation of duties.

Mistake four: letting high-tier credentials touch low-tier machines. This defeats tiering; see `[[22-Least-Privilege-for-Admin]]`.

Mistake five: separating accounts but not environments. Administrative work from a general workstation still exposes the credential to browsing risk.

## Advanced considerations

Dynamic separation of duties is more flexible than static rules. A person may hold both roles for different operations but cannot exercise both on the same request. This supports small teams while preserving the control where it matters.

Service accounts also need separation. One workload should not use another workload's identity, and a deployment pipeline should not use a production administrator account. Managed identities per workload give clean separation without static secrets; see `[[27-Service-Account-Governance]]`.

Cloud platforms support role separation through role assignments and conditional access. A user may be eligible for a role but must activate it through approval. The activation record ties the action to a person.

At scale, separation is monitored with analytics. A request approved by the same person who submitted it, or two roles exercised by one account in quick succession, are strong signals. These checks depend on authoritative identity data.

## A synthetic operational scenario

A lab administrator has two accounts: `lab-user-21@example.invalid` for daily work and `lab-admin-21@example.invalid` for administration. The standard account is used on a general laptop. The administrative account can authenticate only from a privileged access workstation and only through the gateway.

The administrator needs to restart a service. They activate a short grant through a request approved by `lab-approver-21@example.invalid`, a different person. They sign in with the administrative account from the privileged workstation. The gateway fetches the credential from the vault and opens the session. The audit log attributes the restart command to the administrative account, which maps to one person.

Later, an alert shows an attempt to use the administrative account from the general laptop. The workstation restriction denies it. The attempt is recorded because it may indicate that the administrator's credentials were phished.

## Audit and compliance view

Auditors ask whether privileged accounts are personal, whether daily and administrative roles are separate, and whether requesters and approvers are distinct. Separation policy, account inventory, and approval records provide the evidence. NIST SP 800-53 AC-2 and AC-6 and CIS Controls account management guidance support the design.

A common finding is that separation exists in policy but the workflow permits self-approval. The incompatible role pairs in the policy example exist to make this testable.


## Evolution of the control

The development of privileged account separation mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on one shared administrator password used by a whole team. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, actions could not be attributed to a person. Second, revocation required changing a credential for everyone. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by personal accounts with unique names. The second generation added a standard account paired with a separate administrative account, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with workflow-enforced separation of requester and approver plus tier boundaries. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, unique accounts are the basis of attribution. Second, separation must be enforced, not only documented. Third, service accounts need separation too. Together they explain why current guidance emphasizes distinct identities and distinct duties instead of shared team credentials. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside privileged account separation.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Unique personal account | Clear attribution | More accounts to manage | All administrators |
| Dual account model | Keeps browsing away from privilege | Requires a second workstation path | Sensitive roles |
| Separation of duties | Prevents unilateral action | Slower without delegation | Sensitive changes |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For privileged account separation, the most common combination is dual accounts, unique names, and a workflow that blocks self-approval.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how privileged account separation behaves across a complete task.

1. an operator uses a standard account on a general laptop
2. they switch to a personal administrative account on a privileged workstation
3. a different person approves the requested grant
4. the audit log records the action against the personal administrative account
5. an attempt to use the administrative account from the general laptop is denied

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for privileged account separation rests on three questions. First, how do we know each privileged action maps to one person Second, how do we know requester and approver differ Third, how do we know daily and administrative accounts are separate A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include account inventory, separation policy, approval records, workstation events, and session logs. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that self-approval is possible because the workflow trusts a field in the request. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in privileged account separation deployments.

- the standard account is granted elevated rights for convenience
- one administrative account is used by several engineers
- approvers are allowed to choose themselves
- service accounts are shared across applications
- a high-tier account is accepted on a low-tier host

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

All example outputs described in this note are illustrative and were not captured from a running system.

## Key takeaways

1. Separate daily work from administration with two accounts per person.
2. Give every administrator a unique account so actions can be attributed.
3. Separate requester and approver duties in the workflow.
4. Separate policy authoring from policy deployment.
5. Enforce tier boundaries so high-tier credentials stay off low-tier machines.
6. Apply separation to service accounts through per-workload identities.

## References

- [NIST SP 800-53 Rev. 5: AC-2, AC-6](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [Microsoft Learn: Privileged access security](https://learn.microsoft.com/en-us/security/privileged-access-workstations/privileged-access-overview) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Privileged Identity Management approval](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-add-approvers) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — National Institute of Standards and Technology. July 2025. Accessed 2026-11-27.
