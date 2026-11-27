---
title: Credential Onboarding
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - onboarding
  - credential-vault
  - workflows
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - HashiCorp Vault Documentation
  - NIST SP 800-53 Rev. 5
---

# Credential Onboarding

> [!info]+ Key idea
>
> Credential onboarding moves a discovered privileged credential into managed control. It assigns an owner, defines how the credential may be used, stores it in a vault, and connects it to rotation and monitoring. A credential is not governed until onboarding is complete.

> [!warning]+ Authorized practice
>
> All credentials, paths, and accounts in this note are synthetic, such as `lab/pam/targets/web01/admin` and `svc-lab-backup@example.invalid`. Never enter a real secret into a note, script, ticket, or chat message.

## Introduction

Discovery finds a privileged account. Onboarding makes it manageable. The two workflows are consecutive: a finding without onboarding remains an unowned risk, and onboarding without discovery is incomplete by construction. This note describes the steps that turn a raw credential into a governed object.

Onboarding begins with a decision about whether the credential is needed at all. Many discovered accounts are obsolete. A service was decommissioned, a script was retired, or an administrator left. The safest action is removal rather than onboarding. Only credentials with a current purpose and a named owner should move forward.

For credentials that are needed, onboarding performs several tasks. It assigns an owner and a purpose. It classifies the credential by risk and by human or machine use. It moves the secret into a vault so that it is no longer stored in a configuration file or a person's notes. It defines which session managers or workloads may retrieve it. It sets a rotation schedule. It records all of this in the inventory. When these tasks are done, the credential can participate in access requests, rotation, and monitoring.

## Background: why onboarding is a distinct workflow

Early PAM projects often treated onboarding as a simple import. An administrator copied a password into a vault and considered the work complete. This produced vaults full of secrets with no owners, no purpose, and no rotation. The vault became a protected storage area rather than a control system.

The lesson was that onboarding is a governance workflow, not a data migration. The important decisions are about ownership, purpose, scope, and lifecycle. Moving the value is only one step. A credential with no owner cannot be reviewed. A credential with no purpose cannot be judged necessary. A credential with no scope can be retrieved by any system that can reach the vault.

Modern PAM platforms reflect this. Onboarding tasks include approval, metadata collection, policy assignment, and validation. The credential is placed in a path that encodes its purpose, and policies bind that path to allowed callers. The inventory records the link so discovery can recognize the account as governed on the next run.

## Workflow steps

1. Review the discovery finding and decide whether the credential is still needed.
2. Assign a named owner and a business purpose.
3. Classify the credential as human, machine, or shared, and assign a risk level.
4. Determine the current locations where the secret is stored.
5. Generate or capture a strong credential without exposing it in tickets or notes.
6. Store the value in the vault at a structured path.
7. Define policies that bind the secret to allowed callers and targets.
8. Set rotation parameters and a review due date.
9. Update consumers to retrieve the secret from the vault.
10. Remove the old copies and verify that no consumer still uses them.
11. Publish the onboarding record to the inventory.
12. Confirm on the next discovery run that the finding shows as governed.

Steps nine and ten are where most onboarding projects fail. A secret may be in the vault while applications still read it from a configuration file. Until the old copies are removed, the vault is not the single source of truth, and rotation will not reach all consumers.

## Classification decisions

Human credentials are used interactively. They should be reachable only through a session manager that authenticates the individual and records the session. The vault should release the credential to the manager, not to the user. Machine credentials are used by workloads. They should be bound to a workload identity and, where possible, replaced with dynamic secrets. Shared credentials are the least desirable case. They should be routed through a broker that authenticates the individual before use; see `[[03-Shared-and-Break-Glass-Accounts]]`.

Risk level determines rotation frequency, review interval, and approval requirements. High-risk credentials get short rotation intervals and strict retrieval policies. Low-risk credentials may have longer intervals, but they still need an owner and a purpose.

Secret path structure matters. A clear hierarchy such as environment, platform, application, and purpose makes policies readable. A poor structure leads to broad wildcards, which weaken access control. Paths should not contain the secret value or personally identifying information.

## Architecture of onboarding

The diagram below shows how a finding becomes a governed credential.

```mermaid
flowchart TD
  F["Discovery finding"] --> D{"Credential still needed"}
  D -->|No| R["Retire account and remove credential"]
  D -->|Yes| O["Assign owner and purpose"]
  O --> C["Classify human, machine, or shared"]
  C --> V["Store strong value in vault path"]
  V --> P["Define caller and target policies"]
  P --> S["Set rotation and review schedule"]
  S --> U["Update consumers to use vault"]
  U --> X["Remove old copies and verify"]
  X --> I["Publish governed record to inventory"]
```

The decision point early in the flow prevents unnecessary work. The verification step near the end prevents a half-onboarded credential. The loop to the inventory is what makes the credential visible as governed on the next discovery run.

## Practical example: a synthetic onboarding record

This JSON record contains no secret and describes the metadata of an onboarded credential.

Purpose: show the fields needed to manage a credential after onboarding.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "onboarding_id": "PAM-ONB-LAB-0207",
  "finding_id": "PAM-DISC-LAB-1004",
  "secret_path": "lab/pam/targets/web01/admin",
  "owner": "lab-infra-team@example.invalid",
  "purpose": "Emergency maintenance of synthetic web host",
  "credential_type": "shared",
  "risk_level": 1,
  "allowed_callers": ["lab-session-manager-01"],
  "allowed_targets": ["lab-web-01.example.invalid"],
  "rotation_days": 7,
  "review_due": "2026-12-27",
  "old_locations_removed": false
}
```

Explanation of the fields. `finding_id` links the record to discovery. `secret_path` names the vault location without revealing a value. `owner` and `purpose` provide accountability. `credential_type` is shared, which means access must be brokered. `allowed_callers` names the session manager rather than a person. `rotation_days` and `review_due` set the lifecycle. `old_locations_removed` is false, which means onboarding is not complete.

Execution. A lab validator can confirm that high-risk credentials have a short rotation interval and that old locations are removed before the record is marked complete.

Expected output format. A validator should print violations such as `old_locations_removed: false`. No captured output is shown. This example is NOT_TESTED.

Error handling. A missing owner must block completion. A missing secret path must be treated as a configuration error.

Security considerations. The record contains no secret. Do not add a value field to it under any circumstance.

Limitations. The record describes intent. It cannot prove that consumers actually read from the vault.

Testing. Set `old_locations_removed` to true and confirm the violation clears. Remove the owner and confirm a new violation.

## Practical example: checking onboarding completeness in Python

This script checks synthetic onboarding records for incomplete work. It reads no secrets.

Purpose: prevent credentials from being marked managed before the workflow is finished.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Check synthetic onboarding records for incomplete work."""
import csv
import os
import sys


def review(path):
    """Return findings for incomplete onboarding records."""
    findings = []
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            record_id = row.get("onboarding_id", "unknown")
            if not row.get("owner", "").strip():
                findings.append((record_id, "no owner"))
            if not row.get("secret_path", "").strip():
                findings.append((record_id, "no vault path"))
            if row.get("old_locations_removed", "").lower() != "yes":
                findings.append((record_id, "old copies remain"))
            if not row.get("review_due", "").strip():
                findings.append((record_id, "no review date"))
    return findings


def main():
    path = os.environ.get("PAM_ONBOARDING_RECORDS")
    if not path:
        print("Set PAM_ONBOARDING_RECORDS to a synthetic CSV path")
        return 2
    findings = review(path)
    print(f"Findings: {len(findings)}")
    for record_id, reason in findings:
        print(f"{record_id}: {reason}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. The script checks four conditions that define a complete onboarding: an owner, a vault path, removal of old copies, and a review date. It intentionally does not check the secret value, because the file must never contain one.

Execution. Create a synthetic CSV with the matching columns, set `PAM_ONBOARDING_RECORDS`, and run `python3 onboarding_check.py`.

Expected output format. A count of findings followed by one line per finding. Exact counts depend on the input, so no captured output is shown. This code is NOT_TESTED.

Error handling. A missing environment variable produces a message and exit code 2. Missing columns yield empty values and therefore findings, which is a safe failure mode.

Security considerations. The input file contains metadata only. Store it access controlled.

Limitations. The script trusts flags. It cannot verify that old copies were truly removed from all systems.

Testing. Create a complete row and confirm zero findings. Change old copies to not removed and confirm one finding.

## Security analysis

Assets. The credential value, the vault path, ownership metadata, caller policies, and onboarding records are the assets.

Threats. An attacker may intercept the credential during migration, read an old copy that was not removed, or edit onboarding metadata to weaken policy. A careless administrator may paste a secret into a ticket.

Trust boundaries. Boundaries exist between the source location and the vault, between the vault and the consumer, and between the onboarding workflow and the inventory. The migration step is the highest risk because the secret exists in two places at once.

STRIDE summary. Spoofing is addressed by strong authentication of the onboarding operator. Tampering with metadata is addressed by change control. Repudiation is addressed by retaining onboarding records. Information disclosure is addressed by never placing secrets in tickets or notes and by removing old copies. Denial of service is addressed by planning consumer updates. Elevation of privilege is addressed by narrow caller policies.

Residual risks. Old copies may survive in backups or personal notes. A consumer may cache a value indefinitely. These risks justify a documented removal checklist and a verification step.

## Common mistakes

Mistake one: onboarding obsolete credentials. Remove them instead; unnecessary credentials are pure risk.

Mistake two: leaving a copy in a configuration file. Rotation will not reach it, and it remains a theft target.

Mistake three: releasing a credential directly to a human user. Interactive use should go through a session manager; see `[[07-Privileged-Session-and-Credential-Vault]]`.

Mistake four: no owner. Nobody will review or rotate the credential later.

Mistake five: broad caller policies. A secret intended for one target must not be readable by every system in the vault.

## Advanced considerations

Dynamic secrets change onboarding. Instead of moving a static value, the organization onboards a secret engine configuration that can issue credentials on demand. The workflow then defines the role, the permissions, and the lease, rather than a value. This removes the migration risk because there is no secret to copy; see `[[08-Credential-Vault-Architecture]]`.

Certificate-based credentials require a different onboarding flow. The private key is generated in a protected location, and the vault may hold only the issuance capability. The workflow records the issuing authority, the allowed identities, and the lifetime.

Onboarding integrates with rotation. Once the vault holds the credential and consumers use it, rotation can run automatically; see `[[09-Password-Rotation]]`. It also integrates with access requests, because the inventory now knows which credential supports which target; see `[[18-Access-Request-and-Approval]]`.

At scale, onboarding is automated through templates. A service account created by a deployment pipeline carries metadata that creates an onboarding task automatically. This reduces the gap between discovery and governance to minutes rather than weeks.

## A synthetic operational scenario

A lab discovery run finds a service account whose password is stored in a configuration file on an application server. The onboarding workflow confirms the account is still used by a synthetic backup job. An owner is assigned. A strong new value is generated with a maintained library and stored in the vault at a structured path. Policies allow only the backup workload identity to read it.

The application is updated to read the credential from the vault at start-up. The old configuration entry is removed. A verification step confirms the job still runs. The onboarding record is marked complete with a rotation interval of seven days and a review date. On the next discovery run, the finding shows as governed because the inventory contains the owner and vault path.

If the old configuration entry had not been removed, the next rotation would break the job while the old copy remained valid. This is why the removal step is treated as mandatory rather than optional.

## Audit and compliance view

Auditors ask whether privileged credentials are stored in a controlled system, whether each has an owner, and whether old copies are removed. Onboarding records provide the evidence. NIST SP 800-53 AC-2 and IA-5, plus HashiCorp Vault documentation, support this design.

A common finding is that the vault contains secrets that nobody owns. The completeness checker in this note exists to prevent that state.


## Evolution of the control

The development of credential onboarding mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on passwords copied into a vault without any metadata. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, nobody knew which applications still used an old copy. Second, secrets had no owner, purpose, or rotation schedule. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by structured vault paths with an owner field. The second generation added policies that bind a secret to specific callers and targets, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with automated consumer updates and verification that old copies are gone. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, onboarding is governance, not data migration. Second, a secret is not managed until old copies are removed. Third, unnecessary credentials should be retired rather than onboarded. Together they explain why current guidance emphasizes governed credential with a lifecycle instead of unlabelled vault entries. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside credential onboarding.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Import existing value | Fast | Inherits unknown exposure | Stable systems |
| Generate new value | Clean start | Requires consumer updates | Applications under control |
| Dynamic secret role | No static value | Needs capable target | Databases and clouds |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For credential onboarding, the most common combination is a new strong value in the vault plus updated consumers and verified cleanup.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how credential onboarding behaves across a complete task.

1. a finding is reviewed and the credential is confirmed necessary
2. an owner, purpose, and risk level are assigned
3. a strong value is generated and stored at a structured path
4. policies bind it to the workload identity and one target
5. old configuration entries are removed and the record is completed

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for credential onboarding rests on three questions. First, how do we know every old copy was removed Second, how do we know the new value is actually used Third, how do we know rotation can reach the credential A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include onboarding records, owner assignments, policy documents, consumer update logs, and verification results. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that the vault holds a secret while applications still read the old configuration file. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in credential onboarding deployments.

- obsolete credentials are onboarded instead of retired
- a secret value is pasted into a ticket during migration
- caller policies allow every workload in the vault
- the review date is left blank
- the credential path contains a personal name

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

All example outputs described in this note are illustrative and were not captured from a running system.

## Key takeaways

1. Onboarding turns a discovered credential into a governed object.
2. Decide first whether the credential is needed; retire obsolete accounts.
3. Assign an owner, purpose, classification, and risk level before moving the value.
4. Store the secret in a vault and bind it to allowed callers and targets.
5. Update consumers and remove old copies before marking onboarding complete.
6. Dynamic secrets replace migration with issuance and remove the static value entirely.

## References

- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [HashiCorp Vault: Dynamic Secrets](https://developer.hashicorp.com/vault/docs/concepts/dynamic-secrets) — HashiCorp. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-2 and IA-5](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [Microsoft Learn: Privileged Identity Management overview](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-configure) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Credential Access Tactic](https://attack.mitre.org/tactics/TA0006/) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-57 Part 1 Rev. 5: Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
