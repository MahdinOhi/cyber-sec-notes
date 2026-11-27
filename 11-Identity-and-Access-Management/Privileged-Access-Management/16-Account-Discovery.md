---
title: Account Discovery
module: Identity and Access Management
category: Privileged Access Management
difficulty: Intermediate
tags:
  - privileged-access-management
  - account-discovery
  - inventory
  - workflows
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - CIS Controls v8
  - NIST SP 800-53 Rev. 5
---

# Account Discovery

> [!info]+ Key idea
>
> Account discovery is the workflow that finds privileged accounts across an environment and turns them into tracked inventory records. It is the first operational step in PAM because an account that is not discovered cannot be assigned an owner, placed in a vault, rotated, or monitored.

> [!warning]+ Authorized practice
>
> All accounts and hosts in this note are synthetic, such as `lab-host-02.example.invalid` and `lab-admin-07@example.invalid`. Scan only systems you own or are explicitly authorized to assess.

## Introduction

Account discovery answers a practical question: which accounts in this environment hold more power than an ordinary user? The answer is rarely obvious. Privileged accounts are created by directory administrators, installation scripts, cloud templates, application deployment tools, and urgent manual fixes. Some are documented; many are not.

Discovery is a workflow, not a single query. It begins with a plan that defines which systems are in scope, which sources will be queried, and what counts as privileged. It proceeds through collection, normalization, classification, and validation. It ends with inventory records that have owners and review dates. Findings without owners are not complete.

The workflow repeats. New systems appear, roles change, and accounts are created and deleted. A one-time discovery project produces a snapshot that is stale within weeks. Mature programs run discovery on a schedule and compare each run with the last; see `[[14-Discovery-Engine]]` for the engine architecture behind this workflow.

> [!important]+ Discovery is a means, not an end
>
> The goal is not a report. The goal is an inventory that drives onboarding, rotation, and monitoring. A discovery report that nobody acts on has no security value.

## Background: why manual inventories fail

Manual inventories fail for predictable reasons. The person who created the list changes roles. Systems are added after the list is published. A service account is created by a script that nobody reviews. A directory group gains a nested group whose members are invisible in a simple listing. Each of these gaps creates an account that is effectively unmanaged.

Manual inventories also use inconsistent definitions. One team lists domain administrators; another lists local administrators; a third lists cloud owners. When the lists are combined, duplicates and gaps appear. A normalized workflow with a shared schema avoids this.

Automation changes the economics of discovery. A scheduled query costs little and can cover many sources. The scarce resource is human validation: someone must decide whether a finding is legitimate, who owns it, and what risk level applies. Good tooling reduces the volume of low-value findings so that human attention goes to real decisions.

## Workflow steps

1. Define scope. List the directories, hosts, databases, cloud tenants, and applications in scope.
2. Define classification rules. Decide what counts as privileged in each source.
3. Collect. Query each source with a discovery account that has minimal read rights.
4. Normalize. Map results to a common schema with account, scope, category, and evidence.
5. Deduplicate. Merge the same identity seen through multiple sources.
6. Classify. Assign a category and risk level with supporting evidence.
7. Validate. Ask source owners to confirm fuzzy or high-risk findings.
8. Assign owners. Every finding gets a named owner or is escalated.
9. Publish. Write accepted findings to the approved inventory.
10. Compare. On the next run, report added, removed, and changed accounts.

Each step produces evidence. Scope documents show what was covered. Collection logs show what was queried. Validation records show who confirmed a finding. This evidence matters when an auditor asks how completeness was assured.

## Sources and what they reveal

| Source | Typical finding | Classification clue |
|---|---|---|
| Directory groups | Members of administrator groups | Group name and nested membership |
| Local host database | Local administrators, user identifier zero | Group membership or identifier |
| sudoers configuration | Users permitted elevated commands | Rule scope |
| Cloud identity platform | Owners and administrative roles | Role assignments |
| Database catalog | Database administrators | Role membership |
| Vault inventory | Accounts with stored credentials | Secret path and policy |
| Ticketing system | Accounts requested in the past | Request history |
| Deployment templates | Service accounts created by code | Template definitions |

Multiple sources are necessary because no single source sees everything. A directory query misses local accounts. A host query misses cloud roles. A vault query misses accounts whose credentials were never onboarded. Coverage should be reviewed explicitly.

## Classification and risk levels

Classification should be conservative. An account that might be privileged should be reported and reviewed rather than silently ignored. Evidence should accompany every finding, so the reviewer understands why it was flagged. A finding that says only "account is privileged" without evidence cannot be validated.

Risk levels help prioritize. Level one includes directory administrators, cloud owners, and root accounts. Level two includes local administrators, database administrators, and powerful service accounts. Level three includes narrower administrative roles. Higher levels get shorter review intervals and stronger controls.

Nested membership deserves special attention. A user may not be a direct member of an administrator group but may belong to a group that is nested inside it. Discovery tools should expand nested groups or at least flag their existence. This is a common source of missed privilege.

## Practical example: a synthetic discovery result

This JSON record shows a normalized finding with evidence. It contains no secret.

Purpose: define the fields a discovery workflow should produce.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "finding_id": "PAM-DISC-LAB-1004",
  "account": "lab-admin-07@example.invalid",
  "source": "lab-directory-01",
  "scope": "lab-domain",
  "category": "human_administrator",
  "risk_level": 1,
  "evidence": "direct member of LabDomainAdmins",
  "nested_membership_expanded": true,
  "owner": "unassigned",
  "validated": false,
  "discovered_at": "2026-11-27T06:15:00Z"
}
```

Explanation of the fields. `source` and `scope` identify where the finding came from and what it affects. `category` and `risk_level` support prioritization. `evidence` explains the classification. `nested_membership_expanded` records whether the tool followed nested groups. `owner` and `validated` show that the workflow is incomplete. `discovered_at` supports tracking over time.

Execution. A lab validator can confirm that every level-one finding has evidence and that no finding is published without validation.

Expected output format. A validator should print violations such as `finding: level 1 without evidence`. No captured output is shown. This example is NOT_TESTED.

Error handling. Missing evidence on a high-risk finding must block publication rather than defaulting to accepted.

Security considerations. Discovery records contain account names and scopes. Limit access and do not publish them broadly.

Limitations. The record captures one moment. Trend data requires retained history.

Testing. Remove the evidence field and confirm a finding. Set validated to true and confirm the record passes the publication check.

## Practical example: expanding synthetic group membership

This Python example expands nested group membership from a synthetic data structure. It contacts no real directory.

Purpose: show why nested groups matter in account discovery.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Expand nested group membership from a synthetic directory map."""
import os
import sys

GROUPS = {
    "LabDomainAdmins": ["lab-admin-07@example.invalid", "LabOpsTier2"],
    "LabOpsTier2": ["lab-admin-09@example.invalid", "LabServiceDesk"],
    "LabServiceDesk": ["lab-helpdesk-02@example.invalid"],
}


def expand(group, seen=None):
    """Return all users reachable from a group, following nested groups."""
    if seen is None:
        seen = set()
    users = []
    for member in GROUPS.get(group, []):
        if member in GROUPS:
            if member not in seen:
                seen.add(member)
                users.extend(expand(member, seen))
        else:
            users.append(member)
    return sorted(set(users))


if __name__ == "__main__":
    members = expand("LabDomainAdmins")
    print(f"Effective members: {len(members)}")
    for member in members:
        print(member)
```

Explanation of the code. `expand` walks group membership recursively. A member that names another group is followed; a member that looks like a user is added to the result. The `seen` set prevents infinite loops from circular group nesting. The output shows that a user in `LabServiceDesk` is effectively a domain administrator through two levels of nesting.

Execution. Run `python3 nested_groups.py` in the lab.

Expected output format. A count of effective members followed by one account name per line. With the synthetic data above, three names should appear. No captured output is shown. This code is NOT_TESTED.

Error handling. A group name that is not in the map produces no members. In a real implementation that should be a collection error, not a silent success.

Security considerations. The group map contains synthetic identities only. Never load a real directory export into a note or a shared script.

Limitations. The example uses an in-memory dictionary and ignores attributes such as group scope or domain boundaries. Real directory queries are more complex.

Testing. Add a fourth nested group and confirm the member count increases. Introduce a circular reference and confirm the script terminates.

## Security analysis

Assets. Discovery credentials, source configurations, normalized findings, and the approved inventory are the assets.

Threats. An attacker may disable a source adapter, alter classification rules, tamper with the inventory, or compromise the discovery account. A misconfigured adapter may report incomplete results that create false confidence.

Trust boundaries. Boundaries exist between the workflow and each source, between the workflow and the validator, and between the workflow and the inventory store. Discovery credentials need broad read access, which makes them valuable.

STRIDE summary. Spoofing is addressed by strong authentication of the discovery account. Tampering with rules is addressed by version control. Repudiation is addressed by retaining scan and validation records. Information disclosure is addressed by access control on findings. Denial of service is addressed by adapter health monitoring. Elevation of privilege is addressed by limiting discovery rights to reads.

Residual risks. Unmanaged systems remain invisible. An owner may validate a finding without understanding it. These risks justify multiple sources and periodic sampling of validations.

## Common mistakes

Mistake one: scanning directories only. Local accounts and cloud roles are missed.

Mistake two: ignoring nested groups. This is one of the most common sources of hidden privilege.

Mistake three: publishing findings without owners. An unowned finding is a gap that will not close.

Mistake four: using a highly privileged discovery account. Minimal read rights are sufficient and safer.

Mistake five: no comparison between runs. Without it, new accounts are buried in a full report rather than highlighted.

## Advanced considerations

Discovery feeds onboarding. Once a finding is validated and owned, the credential can be moved into a vault through `[[17-Credential-Onboarding]]`. The inventory then records the vault path, and rotation can begin; see `[[09-Password-Rotation]]`.

Secret discovery is a related workflow that searches repositories and file systems for credential patterns. It is distinct from account discovery but often produces the same kind of finding. Output must be handled carefully because the finding may contain a live secret; see `[[26-Secrets-Protection]]`.

Cloud discovery uses platform APIs and should run frequently because resources change quickly. Cloud providers publish official documentation for listing roles and assignments. Combining cloud findings with on-premises findings in one inventory is essential for hybrid environments.

At scale, discovery becomes a graph problem. Accounts, groups, systems, applications, and secrets form connections. Graph queries answer questions such as which accounts can reach a critical host through any chain of group memberships.

## A synthetic operational scenario

A lab discovery run queries a directory, two hosts, and a cloud platform. It finds a service account that is a member of a group nested inside a domain administrator group. The finding is classified as level one because nested membership was expanded. The tool records evidence and assigns the finding to the infrastructure team.

The team validates the finding and confirms the service account is needed for a legacy backup job. They assign an owner, move the credential into the vault, and restrict the account to a narrow backup role. The next discovery run still reports the account but now shows an owner and a vault path, so the finding is considered governed rather than open.

A second run later reports that the account was removed from the nested group. The team confirms the backup job was decommissioned and retires the credential. The closed loop from finding to governance to retirement is the workflow in action.

## Audit and compliance view

Auditors ask how the organization maintains a complete list of privileged accounts. A scheduled discovery workflow with retained history, evidence, owner assignment, and validation provides a defensible answer. CIS Controls account management and NIST SP 800-53 AC-2 support this practice.

A common finding is that discovery coverage is incomplete. The source table in this note exists to prompt an explicit coverage review.


## Evolution of the control

The development of account discovery mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on an administrator walking through a list of known servers. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, local and cloud accounts were never included. Second, nested group membership was missed entirely. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by scheduled directory reports with a consistent format. The second generation added multi-source collection with a common schema and evidence, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with continuous comparison that highlights added and removed accounts. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, multiple sources are needed for coverage. Second, evidence makes a classification reviewable. Third, a finding is not complete until it has an owner. Together they explain why current guidance emphasizes continuous, evidence-backed discovery instead of one-time manual lists. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside account discovery.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Directory report | Authoritative for groups | Misses local accounts | Identity hierarchies |
| Host scan | Finds local administrators | Needs credentials on every host | Server inventories |
| Cloud API list | Tracks fast-changing roles | Requires platform permissions | Cloud tenants |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For account discovery, the most common combination is a directory report, a host scan, and a cloud list merged into one inventory.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how account discovery behaves across a complete task.

1. the workflow defines which directories, hosts, and clouds are in scope
2. adapters collect results with minimal read rights
3. nested groups are expanded and findings are normalized
4. a new privileged service account is flagged with evidence
5. an owner claims the finding and the next run shows it as governed

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for account discovery rests on three questions. First, how do we know coverage included every source Second, how do we know nested membership was followed Third, how do we know the finding was resolved rather than ignored A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include scope documents, collection logs, normalized findings, validation records, and run-to-run comparisons. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that findings are produced but never assigned to an owner. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in account discovery deployments.

- a source adapter is disabled and nobody notices
- classification rules are changed without review
- a shared discovery account has write rights
- the report is published but not linked to onboarding
- removed accounts are not compared with the previous run

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

## Discovery source diagram

```mermaid
flowchart TD
  A["Directory query"] --> N["Normalizer"]
  B["Host scan"] --> N
  C["Cloud API scan"] --> N
  N --> D["Deduplication and classification"]
  D --> I["Approved inventory"]
  D --> F["Findings with evidence"]
  F --> O["Owner assignment queue"]
  O --> I
```
The diagram shows three sources feeding a shared normalizer. Deduplication and classification produce both the inventory and the findings queue. The loop from owner assignment back to the inventory is what allows a finding to clear on the next comparison, so discovery drives governance rather than only reporting.


## Review questions

1. Why is a single directory query insufficient for account discovery?
2. How does expanding nested group membership change a risk classification?
3. What evidence should accompany a privileged account finding?
4. Why must every finding receive an owner before publication?
5. What does comparing two discovery runs reveal that a single report cannot?

All example outputs described in this note are illustrative and were not captured from a running system.

## Key takeaways

1. Account discovery is the first operational step in PAM.
2. Use multiple sources because none sees every privileged account.
3. Normalize findings and include evidence for classification.
4. Expand nested group membership to reveal hidden privilege.
5. Assign an owner to every finding before publishing it.
6. Compare runs so new and removed accounts stand out.

## References

- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-2 Account Management](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Learn: Discover privileged accounts](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-discover) — Microsoft. Accessed 2026-11-27.
- [Microsoft Learn: Azure Resource Graph overview](https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview) — Microsoft. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 1 Enterprise Asset Inventory](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
