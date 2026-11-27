---
title: Credential Revocation
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - revocation
  - leaver
  - workflows
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - HashiCorp Vault Documentation
---

# Credential Revocation

> [!info]+ Key idea
>
> Credential revocation ends a privileged credential's usefulness: it disables the account, invalidates tokens and certificates, removes group membership, and retires stored secrets. Revocation must be complete, prompt, and verified, because a credential that still works after the decision to revoke it is a live risk.

> [!warning]+ Authorized practice
>
> All identities and paths in this note are synthetic, such as `svc-lab-oldbackup@example.invalid` and `lab/pam/targets/retired01/admin`. Never include real credentials, tokens, or production account names in notes.

## Introduction

Access creation receives most of the attention in IAM. Revocation is less visible but equally important. A privileged account that should have been removed months ago is a ready-made path for an attacker. A token that remains valid after a role ends defeats just-in-time access. A secret that still sits in a vault after an application is retired invites misuse.

Revocation happens in several situations. A person leaves the organization or changes role. A service or application is decommissioned. A credential is suspected compromised. A grant window expires. A break-glass credential is used and must be rotated. A policy review finds an account that is no longer needed. Each situation requires a slightly different revocation action.

Revocation is not a single button press. A privileged identity may exist in a directory, a local host database, a cloud platform, a database, a vault, and several client caches. All of these must be addressed. A common failure is revoking the directory account while a local service account with the same name continues to work on a host.

> [!important]+ Revocation is verified, not assumed
>
> A revocation is complete only when a check confirms that the credential no longer authenticates and that no dependent system still accepts it. A ticket marked closed without verification is not evidence.

## Background: why revocation fails

Revocation fails for structural reasons. Systems are distributed, and no single inventory covers all of them. Automation creates accounts that nobody remembers. A person who owns an account leaves before the revocation task is completed. A token issued before revocation remains valid until it expires. A cached credential continues to work on an offline system.

Another failure is timing. When an administrator leaves, access should end immediately, not at the next review cycle. Organizations with manual processes often take days. During that gap, the former administrator's account may still be used. PAM reduces the gap by tying access to grants that expire automatically and by integrating with the human resources system.

The move toward short-lived credentials has simplified part of the problem. A dynamic secret expires on its own, so there is no permanent value to revoke. A just-in-time grant disappears at the end of its window. Revocation is still needed for static credentials, long-lived roles, and system ownership changes.

## Revocation types

| Type | Trigger | Action |
|---|---|---|
| Grant expiry | Time window ends | Remove temporary role or membership |
| Offboarding | Person leaves | Disable account, revoke sessions and tokens |
| Role change | Person changes job | Remove old entitlements |
| Decommissioning | Service retired | Delete account and stored secret |
| Compromise | Suspected exposure | Disable, rotate, terminate sessions |
| After-use | Break-glass session ends | Rotate and revoke the emergency credential |
| Review finding | Account no longer needed | Disable then delete after checks |

Each type needs a defined owner and target time. Compromise response is fastest, often measured in minutes. Decommissioning may follow a planned schedule. Review findings should have a deadline and escalation.

## Architecture of revocation

The diagram below shows how a revocation decision reaches all the places where a credential exists.

```mermaid
flowchart TD
  T["Revocation trigger"] --> D["Decision and approval where required"]
  D --> I["Authoritative inventory lookup"]
  I --> A["Disable account in directory"]
  I --> H["Remove local accounts and keys"]
  I --> C["Revoke cloud roles and tokens"]
  I --> V["Delete or rotate stored secrets"]
  I --> S["Terminate active sessions"]
  A --> X["Verify authentication fails"]
  H --> X
  C --> X
  V --> X
  S --> X
  X --> L["Record result and close task"]
```

The inventory lookup is the critical step. Without a complete list of where the identity exists, revocation is partial. The diagram shows five parallel targets: directory, local hosts, cloud platforms, vault, and active sessions. The verification step collects results from all five. Only then is the task closed.

Terminating sessions deserves emphasis. Disabling an account does not always end an existing session. A token or cookie issued before revocation may remain valid. A compromise response must terminate sessions and revoke tokens in addition to disabling the account.

## Workflow steps

1. Identify the trigger and classify the revocation type.
2. Find the identity in the authoritative inventory.
3. Determine all systems where the credential exists.
4. Obtain approval where policy requires it, especially for service accounts.
5. Disable the account before deleting it, so a mistake can be reversed.
6. Remove entitlements, group memberships, and local accounts.
7. Revoke tokens, certificates, and active sessions.
8. Delete or rotate stored secrets in the vault.
9. Verify that authentication fails and that no dependent service is broken.
10. Record the result and close the task.
11. Confirm on the next discovery run that the account no longer appears.

Delete should follow disable, not replace it. During a short disable period, the team can catch a dependency that was missed. After verification, deletion removes the account record entirely.

## Practical example: a synthetic revocation record

This JSON record contains no secret.

Purpose: show the evidence a completed revocation should produce.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "revocation_id": "PAM-REV-LAB-0319",
  "identity": "svc-lab-oldbackup@example.invalid",
  "type": "decommissioning",
  "trigger": "backup_job_retired",
  "owner": "lab-infra-team@example.invalid",
  "systems": [
    "lab-directory-01",
    "lab-file-server-03",
    "lab-cloud-01",
    "lab-vault-01"
  ],
  "sessions_terminated": true,
  "tokens_revoked": true,
  "secret_deleted": true,
  "verification": "authentication_failed_all_targets",
  "closed_at": "2026-11-27T16:30:00Z"
}
```

Explanation of the fields. `type` and `trigger` explain why the revocation happened. `owner` provides accountability. `systems` lists every place the identity existed. The three boolean fields record the parallel actions. `verification` states the expected result rather than merely claiming success. `closed_at` records when the task finished.

Execution. A lab validator can confirm that all discovered systems appear in the list and that verification is recorded.

Expected output format. A validator should print violations such as `secret_deleted: false`. No captured output is shown. This example is NOT_TESTED.

Error handling. Missing verification must block closure. A system missing from the list must trigger a discovery recheck.

Security considerations. The record contains identities and system names but no secrets. Limit access to administrators and auditors.

Limitations. The record cannot prove that every system was found. Discovery coverage determines that.

Testing. Remove one system from the list and confirm a finding. Set verification to an empty string and confirm a second finding.

## Practical example: checking revocation completeness in Python

This script checks synthetic revocation records for missing actions. It reads no secrets.

Purpose: prevent a revocation task from closing before all actions are recorded.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Check synthetic revocation records for missing actions."""
import csv
import os
import sys

REQUIRED_FLAGS = ("account_disabled", "sessions_terminated", "tokens_revoked", "verified")


def review(path):
    """Return findings for incomplete revocation records."""
    findings = []
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            revocation_id = row.get("revocation_id", "unknown")
            for flag in REQUIRED_FLAGS:
                if row.get(flag, "").lower() != "yes":
                    findings.append((revocation_id, flag))
            if not row.get("systems", "").strip():
                findings.append((revocation_id, "no systems listed"))
    return findings


def main():
    path = os.environ.get("PAM_REVOCATION_RECORDS")
    if not path:
        print("Set PAM_REVOCATION_RECORDS to a synthetic CSV path")
        return 2
    findings = review(path)
    print(f"Findings: {len(findings)}")
    for revocation_id, flag in findings:
        print(f"{revocation_id}: {flag}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script requires four flags and at least one listed system. Each flag corresponds to a distinct action that is easy to forget. The checker deliberately does not examine any secret value.

Execution. Create a synthetic CSV with matching columns, set `PAM_REVOCATION_RECORDS`, and run `python3 revocation_check.py`.

Expected output format. A count of findings followed by one line per finding. Exact counts depend on the input, so no captured output is shown. This code is NOT_TESTED.

Error handling. A missing environment variable produces a message and exit code 2. Missing columns yield empty values and therefore findings.

Security considerations. The input file contains metadata only. Store it access controlled.

Limitations. The script trusts flags. It cannot verify that authentication truly fails at each target.

Testing. Create a complete row and confirm zero findings. Set tokens revoked to no and confirm one finding.

## Security analysis

Assets. The identity record, its entitlements, tokens, certificates, stored secrets, and the revocation evidence are the assets.

Threats. An attacker may use a token issued before revocation, exploit a forgotten local account, or reactivate a disabled account through a stale automation template. A script may recreate the account after deletion.

Trust boundaries. Boundaries exist between the revocation workflow and each system, between the workflow and the vault, and between the workflow and the inventory. Each target must confirm the action.

STRIDE summary. Spoofing is reduced by disabling the account and revoking tokens. Tampering with the revocation record is addressed by append-only storage. Repudiation is addressed by retaining the result and owner. Information disclosure is addressed by deleting stored secrets. Denial of service is a risk if revocation removes a credential still in use, which is why dependencies are checked. Elevation of privilege is addressed by removing entitlements across all systems.

Residual risks. An unmanaged system may still accept the credential. Cached credentials may work offline. These risks justify discovery coverage and a post-revocation scan.

## Common mistakes

Mistake one: disabling without terminating sessions. Existing sessions continue until they end naturally.

Mistake two: deleting immediately. Without a disable period, a missed dependency causes an outage with no quick recovery.

Mistake three: revoking the directory account but forgetting local accounts. Local administrator accounts are a common leftover; see `[[02-Administrative-Root-and-Service-Accounts]]`.

Mistake four: forgetting the vault. A retired service may still have a stored secret that can be read by another workload; see `[[08-Credential-Vault-Architecture]]`.

Mistake five: closing the task without verification. This is how partial revocations become permanent gaps.

## Advanced considerations

Certificates require explicit revocation. Disabling an account does not necessarily invalidate a certificate that a target trusts. Certificate revocation lists or online status protocols must be updated, and targets must check them. Short certificate lifetimes reduce the window in which this matters.

Cloud platforms issue temporary credentials through role assumption. Revoking a role may not invalidate credentials already issued. Tokens must be revoked individually or allowed to expire. Cloud providers publish official documentation for this behaviour.

Automation templates are a common source of reappearing accounts. A deployment template that creates a service account will recreate it after deletion unless the template is changed. Revocation workflows should search infrastructure-as-code repositories for the identity; see `[[27-Service-Account-Governance]]`.

At scale, revocation is orchestrated. A single decision fans out to many systems through connectors, and each connector reports success or failure. A dashboard shows which actions are pending, so a partial revocation cannot be mistaken for a complete one.

## A synthetic operational scenario

A lab backup service is retired. The discovery engine still reports `svc-lab-oldbackup@example.invalid` as a privileged account. The revocation workflow classifies the request as decommissioning and assigns it to the infrastructure team.

The team finds the identity in a directory, a local account on a file server, a cloud role assignment, and a vault secret path. They disable the directory account first. They remove the local account, revoke the cloud role, terminate two active sessions, revoke issued tokens, and delete the stored secret. A verification step attempts authentication at each target and confirms failure. The task closes only after all four flags in the checker are set.

The next discovery run still reports the account for one cycle because the directory retains a tombstone record. The team confirms it is a tombstone and not an active account, and the finding clears on the following run.

## Audit and compliance view

Auditors ask whether access ends promptly when people leave or services retire, and whether revocation is verified. A record with trigger, systems, actions, verification, and owner provides the evidence. NIST SP 800-53 AC-2 and CIS Controls account management guidance support this workflow.

A common finding is that leaver revocation is fast for directory accounts but slow for local and cloud accounts. The systems list in the record exists to make that gap visible.


## Evolution of the control

The development of credential revocation mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on deleting a user account and assuming access had ended. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, local accounts and tokens survived the deletion. Second, there was no evidence that anything had actually stopped working. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by checklists of systems where an account might exist. The second generation added orchestrated revocation with a connector for each system, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with inventory-driven fan-out plus verification that authentication fails everywhere. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, disable before deleting so a missed dependency is recoverable. Second, sessions and tokens must be revoked separately. Third, verification, not a closed ticket, defines completion. Together they explain why current guidance emphasizes verified multi-system revocation instead of single-system deletion. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside credential revocation.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Directory disable | Fast and reversible | Leaves local and cloud access | Human leavers |
| Token revocation | Ends issued access | Different across platforms | Incident response |
| Secret deletion | Removes stored value | Does not end existing sessions | Service retirement |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For credential revocation, the most common combination is directory disable, session termination, token revocation, and secret deletion with verification.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how credential revocation behaves across a complete task.

1. a service is retired and a revocation task is created
2. the inventory lists directory, local, cloud, and vault locations
3. the account is disabled before any deletion
4. sessions and tokens are revoked and the stored secret is deleted
5. authentication is tested at each target and the task closes

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for credential revocation rests on three questions. First, how do we know all locations were identified Second, how do we know existing sessions ended Third, how do we know the credential no longer authenticates A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include revocation records, system lists, action flags, verification results, and post-revocation scans. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that access ends in the directory but local accounts remain for months. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in credential revocation deployments.

- a token issued before revocation is still accepted
- a deployment template recreates the account
- the vault secret is forgotten
- verification is marked complete without testing
- the account is deleted before dependencies are checked

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.


## Review questions

1. Why is disabling an account preferred over immediate deletion?
2. Which locations must be checked before a revocation is called complete?
3. Why is terminating sessions separate from disabling the account?
4. How can a deployment template cause a revoked account to reappear?
5. What proof should exist before a revocation task is closed?
6. Why do certificates require explicit revocation steps?

All example outputs described in this note are illustrative and were not captured from a running system.

## Key takeaways

1. Revocation ends a credential's usefulness across every system where it exists.
2. Disable first, then delete after verification and dependency checks.
3. Terminate sessions and revoke tokens; disabling alone is not enough.
4. Use the inventory to find all locations, including local accounts and vault secrets.
5. Verify that authentication fails before closing the task.
6. Check automation templates so the account does not reappear.

## References

- [NIST SP 800-53 Rev. 5: AC-2 Account Management](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [Microsoft Learn: Revoke user access in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access) — Microsoft. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — National Institute of Standards and Technology. July 2025. Accessed 2026-11-27.
- [NIST SP 800-57 Part 1 Rev. 5: Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-27.
- [Microsoft Learn: Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) — Microsoft. Accessed 2026-11-27.
