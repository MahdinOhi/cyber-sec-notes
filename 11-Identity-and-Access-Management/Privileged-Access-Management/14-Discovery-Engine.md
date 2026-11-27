---
title: Discovery Engine
module: Identity and Access Management
category: Privileged Access Management
difficulty: Advanced
tags:
  - privileged-access-management
  - discovery
  - inventory
  - automation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - CIS Controls v8
  - NIST SP 800-53 Rev. 5
---

# Discovery Engine

> [!info]+ Key idea
>
> A discovery engine continuously finds privileged accounts, secrets, and systems across an environment and compares them with an approved inventory. Discovery is the foundation of PAM because an account that is not known cannot be governed, rotated, or monitored.

> [!warning]+ Authorized practice
>
> All targets and accounts in this note are synthetic, such as `lab-host-04.example.invalid` and `svc-lab-backup@example.invalid`. Scan only systems you own or are explicitly authorized to assess.

## Introduction

The first question in any PAM program is "what do we have?" Most organizations cannot answer it precisely. Accounts are created by scripts, by cloud templates, by application installers, and by administrators responding to urgent problems. Over time, the real privileged population diverges from the documented one. A discovery engine is the component that closes this gap.

A discovery engine queries many sources. It reads directory groups, local account databases, cloud role assignments, database privilege tables, configuration management data, and vault inventories. It may also examine configuration files for hardcoded secrets, though that is a related but distinct activity covered in `[[26-Secrets-Protection]]`. The engine normalizes what it finds into a common inventory with owners, categories, and risk levels.

Discovery is continuous rather than a one-time project. New virtual machines, containers, and service accounts appear constantly. A quarterly manual review cannot keep up. Automation runs on a schedule, compares results with the last run, and raises findings for new or changed privileged objects.

> [!important]+ Governing rule
>
> No privileged account should exist outside the inventory for long. A discovery finding that is not resolved is a known gap, not a minor administrative detail.

## Background: from spreadsheets to continuous discovery

Early PAM projects relied on spreadsheets. An administrator collected a list of privileged accounts, assigned owners, and tracked reviews manually. This worked for a small environment but failed as soon as systems changed faster than the spreadsheet could be updated.

The next step was scheduled scripts. A script queried a directory or a set of hosts and produced a report. This improved coverage but produced isolated reports that did not connect to each other. A directory report and a cloud report used different formats and different definitions of "privileged".

Modern discovery engines normalize across sources. They use a shared schema, deduplicate accounts that appear in several places, and track changes over time. They integrate with onboarding workflows so that a newly discovered privileged account can be assigned an owner and moved into a vault. This closes the loop between discovery and governance; see `[[16-Account-Discovery]]` and `[[17-Credential-Onboarding]]`.

## Source categories

| Source type | What it reveals | Typical access method |
|---|---|---|
| Directory services | Privileged groups and members | Directory query |
| Hosts and servers | Local administrators and sudoers | Agent or authenticated query |
| Cloud platforms | Roles, policies, and root accounts | Platform APIs |
| Databases | Administrative roles and users | Database query |
| Vaults | Stored secrets and their owners | Vault API |
| Configuration repositories | Hardcoded secrets | Repository scanning |
| Ticketing systems | Requested privileged access | System API |
| Containers and orchestration | Service identities in workloads | Platform API |

Each source has a different definition of privilege. A group in a directory may grant rights across many systems. A local administrator account grants rights on one host. A cloud role grants a set of actions on a set of resources. The engine must preserve this scope information, because a finding without scope is not actionable.

## Architecture of a discovery engine

The diagram below shows the flow from sources to findings.

```mermaid
flowchart TD
  S["Source adapters query systems"] --> N["Normalizer maps results to common schema"]
  N --> D["Deduplication merges repeated identities"]
  D --> C["Comparator checks against approved inventory"]
  C --> F["Finding generator creates gaps and changes"]
  F --> O["Owner assignment and onboarding queue"]
  F --> A["Alerting and dashboard"]
  O --> I["Approved inventory store"]
  I --> C
```

Source adapters isolate the rest of the engine from platform-specific details. The normalizer maps each result into a common schema with fields such as account name, system, scope, category, and evidence source. Deduplication merges the same identity seen through several sources. The comparator is the core logic: it checks whether each discovered privileged object is in the approved inventory and whether it has an owner.

The loop back from the inventory store to the comparator is important. When an owner is assigned and an account is onboarded, the inventory changes, and the next comparison should stop reporting the gap. Without this loop, findings never clear and teams learn to ignore them.

## Normalization and risk classification

Normalization answers a deceptively simple question: what counts as privileged? The engine applies a classification rule set. A member of a directory administrator group is privileged. An account with user identifier zero on a host is privileged. A cloud role with broad administrative actions is privileged. A service account with write access to a secret store is privileged.

Classification should be conservative. It is better to report a few false positives than to miss a powerful account. A reviewed false positive is cheap; an unreported privileged account is a permanent risk. Findings should include the evidence that led to classification, so a reviewer can understand why something was flagged.

Risk levels help prioritize. Level one may include domain administrators and cloud owners. Level two may include local administrators and database administrators. Level three may include service accounts with limited scope. Owners and review frequencies differ by level.

## Practical example: a synthetic discovery record

This JSON record shows the normalized form of a discovered account. It contains no secret.

Purpose: define the fields an engine should produce for each finding.

Prerequisites: a lab directory and a JSON editor. No installation is needed.

Dependencies and installation: none.

```json
{
  "finding_id": "PAM-DISC-LAB-00812",
  "account": "svc-lab-backup@example.invalid",
  "source": "lab-directory-01",
  "scope": "lab-file-server-03",
  "category": "service_account",
  "risk_level": 2,
  "evidence": "member of LabBackupOperators and has logon-as-service right",
  "owner": "unassigned",
  "in_approved_inventory": false,
  "discovered_at": "2026-11-27T06:00:00Z"
}
```

Explanation of the fields. `source` records where the finding came from. `scope` records what the account can affect. `category` and `risk_level` support prioritization. `evidence` explains the classification so a reviewer can validate it. `owner` and `in_approved_inventory` show the gap. `discovered_at` supports trend analysis.

Execution. A lab validator can confirm that every finding with a risk level of one or two has an owner and an evidence string.

Expected output format. A validator should print violations such as `finding: high risk without owner`. No captured output is shown. This example is NOT_TESTED.

Error handling. Missing evidence must be treated as a finding rather than silently accepted, because an unclassified account cannot be reviewed properly.

Security considerations. Discovery records reveal account names and scopes. Limit access and avoid putting them in public repositories.

Limitations. The record is a snapshot. It does not show changes over time unless the engine stores history.

Testing. Remove the owner and confirm a validator reports a violation. Add an owner and confirm it clears.

## Practical example: comparing two synthetic scans

This Python script compares two synthetic discovery snapshots and reports changes. It contains no secrets.

Purpose: show how continuous discovery detects new and removed accounts.

Prerequisites: Python 3.10 or newer and a lab directory.

Dependencies and installation: uses only the standard library.

```python
#!/usr/bin/env python3
"""Compare two synthetic discovery snapshots by account name."""
import json
import os
import sys


def load(path):
    """Return a set of account names from a synthetic snapshot."""
    with open(path, encoding="utf-8") as handle:
        data = json.load(handle)
    return {item["account"] for item in data}


def main():
    old_path = os.environ.get("PAM_SCAN_OLD")
    new_path = os.environ.get("PAM_SCAN_NEW")
    if not old_path or not new_path:
        print("Set PAM_SCAN_OLD and PAM_SCAN_NEW")
        return 2
    old, new = load(old_path), load(new_path)
    added = sorted(new - old)
    removed = sorted(old - new)
    print(f"Added: {len(added)}")
    for name in added:
        print(f"+ {name}")
    print(f"Removed: {len(removed)}")
    for name in removed:
        print(f"- {name}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Explanation of the code. `load` reads a JSON list and extracts account names into a set. `main` computes set differences to find accounts that appeared or disappeared. Seeing both is useful: an added account may be unauthorized, while a removed account may indicate a misconfigured adapter or a deleted service that still has credentials elsewhere.

Execution. Create two synthetic JSON snapshots, set the environment variables, and run `python3 discovery_diff.py`.

Expected output format. Counts of added and removed accounts followed by signed name lines. Exact values depend on the inputs, so no captured output is shown. This code is NOT_TESTED.

Error handling. Missing environment variables produce a message and exit code 2. A missing `account` field raises a key error, which should become a data quality finding in production.

Security considerations. Snapshot files contain account names and scopes and must be access controlled.

Limitations. Comparing names alone misses changes in rights or scope. A mature engine compares the full normalized record.

Testing. Create two snapshots where one has an extra synthetic account. Confirm one added account. Swap them and confirm one removed account.

## Security analysis

Assets. Discovery credentials, source adapters, normalized records, and the approved inventory are the assets.

Threats. An attacker may disable an adapter to hide new accounts, tamper with the inventory, or exploit the discovery account's broad read rights. A misconfigured adapter may produce incomplete results that create false confidence.

Trust boundaries. Boundaries exist between the engine and each source, between the engine and the inventory store, and between the engine and the alerting system. Discovery credentials are powerful because they often need read access across many systems.

STRIDE summary. Spoofing is addressed by strong authentication of the engine. Tampering with inventory is addressed by change control and version history. Repudiation is addressed by retaining scan results and timestamps. Information disclosure is addressed by access control on findings. Denial of service is addressed by monitoring adapter health. Elevation of privilege is addressed by giving the engine only the read rights it needs.

Residual risks. Discovery cannot find an account in a system it cannot query. Shadow information technology and unmanaged devices remain blind spots. These risks justify multiple sources and periodic manual validation.

## Common mistakes

Mistake one: treating discovery as a one-time inventory exercise. Environments change continuously.

Mistake two: ignoring scope. An account name without a system or resource is not enough to act on.

Mistake three: using an over-privileged discovery account. The engine should read only what it needs; see `[[22-Least-Privilege-for-Admin]]`.

Mistake four: flooding teams with low-value findings. Risk classification and deduplication keep the queue usable.

Mistake five: no link to onboarding. Finding an account without assigning an owner leaves the gap open; see `[[17-Credential-Onboarding]]`.

## Advanced considerations

Discovery integrates with onboarding. A new privileged account can automatically create an onboarding task with an owner assignment and a review due date. When the account is moved into a vault, the inventory records the credential path. This turns discovery into the entry point of the lifecycle described in `[[01-Privileged-Account-Fundamentals]]`.

Secret scanning is a related capability. It searches repositories and storage for patterns that look like credentials. This is distinct from account discovery but often runs in the same platform. The output must be handled carefully because the finding itself may contain a secret; see `[[26-Secrets-Protection]]`.

Cloud discovery uses platform APIs to enumerate roles, policies, service principals, and access keys. New resources appear quickly, so scans should run frequently. Cloud providers publish official documentation for these APIs; the references list relevant sources.

At scale, discovery data becomes a graph. Accounts connect to systems, systems connect to applications, and applications connect to secrets. A graph makes it possible to answer questions such as which service accounts can reach a critical database through nested group membership.

## A synthetic operational scenario

A lab discovery engine runs at 06:00 and queries a directory, three hosts, and a cloud platform. It finds a new service account that belongs to a backup operator group on a file server. The normalized record shows category `service_account`, risk level two, and no owner. The engine creates a finding and assigns it to the infrastructure team.

The team confirms the account is needed for a synthetic backup job, assigns an owner, and moves the credential into the vault. The inventory now records the owner and the vault path. The next scan compares against the updated inventory and the finding clears. A week later, the account is removed from the group. The next scan reports a removal, and the team confirms that the service has been decommissioned.

The important idea is the closed loop. Discovery produces findings, governance resolves them, and the next scan verifies the resolution.

## Audit and compliance view

Auditors ask how the organization knows the full set of privileged accounts. A discovery engine that runs on a schedule, retains scan history, and links findings to owners provides a strong answer. CIS Controls account management guidance and NIST SP 800-53 AC-2 support this practice.

A common finding is that discovery covers directories but not local accounts or cloud roles. The source table in this note exists to prompt a complete review of coverage.


## Evolution of the control

The development of the discovery engine mirrors the wider move in privileged access management from static secrets to controlled, observable actions. Early environments relied on spreadsheets assembled by hand every quarter. This was workable while systems were few and administrators were trusted, but two weaknesses became clear over time. First, new accounts appeared between reviews and stayed hidden. Second, different teams used different definitions of privilege. Both weaknesses made incidents hard to reconstruct and access hard to revoke.

The first generation of controls addressed the visibility problem by scheduled scripts that queried one directory at a time. The second generation added normalized inventories with a shared schema and evidence, which gave defenders a decision point before privilege was used. Modern implementations combine these layers with continuous multi-source scanning linked to onboarding and review. The result is a control that is both preventive and evidentiary: it changes what can happen and records what did happen.

Three lessons follow from this history. First, coverage determines what can be found. Second, evidence lets a reviewer validate a classification. Third, findings must close through governance, not just be reported. Together they explain why current guidance emphasizes continuous normalized discovery instead of periodic manual lists. A reader who understands this progression can evaluate a product claim by asking which generation of control it actually implements.

A useful mental model is to separate the decision from the enforcement. The decision answers whether access is appropriate; the enforcement makes sure the answer is applied at the right place. When these are split across systems, a shared correlation identifier keeps them connected. When they are combined in one component, that component becomes a high-value target and must be hardened accordingly. Neither arrangement is automatically better, but every design should state where each function lives and how failure is handled.

## Control comparison matrix

Different environments implement similar controls in different ways. The table below compares the approaches most often encountered alongside the discovery engine.

| Approach | Strength | Limitation | Suitable when |
|---|---|---|---|
| Directory query | Fast and authoritative for groups | Misses local and cloud accounts | Identity sources |
| Host agent | Sees local accounts | Needs deployment on every host | Server fleets |
| Cloud API scan | Covers fast-changing resources | Depends on API permissions | Cloud tenants |

No single approach is sufficient in every environment. A design that relies on one row of the table inherits that row's limitation. Mature programs combine a preventive control with an evidentiary one, so that a failure of the first does not leave investigators blind. For the discovery engine, the most common combination is directory, host, and cloud sources feeding one normalized inventory.

A second consideration is operational cost. A control that is correct but slow will be bypassed. Measure how long the approach takes in normal work, and compare that with the time an administrator is willing to spend. Where the secure path is slower, invest in automation or a better user experience before adding more policy. A control that people avoid provides no assurance, however elegant its design.

## Worked lab scenario

The following scenario uses only synthetic identities and an isolated lab. It shows how the discovery engine behaves across a complete task.

1. the engine queries a directory, hosts, and a cloud platform on a schedule
2. results are normalized with scope and evidence
3. nested groups are expanded to reveal indirect members
4. a new service account with no owner becomes a finding
5. the owner assigns the account and the next scan shows it as governed

Several details are worth noting. The first step establishes context before any privileged action occurs, which is what makes later attribution possible. The middle steps show the control doing work: a decision is made, an action is limited, and evidence is written as a byproduct of normal operation rather than as a separate task. The final step confirms that the state returns to normal, because a control that leaves privilege active after the task is only partially effective.

If any step in this scenario is removed, the design weakens in a predictable way. Removing the context step leaves actions unattributed. Removing the decision step turns the mechanism into a formality. Removing the evidence step prevents investigation. Removing the cleanup step produces standing privilege. Use this reasoning when reviewing a proposed design: identify which step is missing rather than arguing about the product in the abstract.

## Assurance and evidence

Assurance for the discovery engine rests on three questions. First, how do we know every source was queried successfully Second, how do we know nested membership was expanded Third, how do we know findings actually closed A control that answers only one of these is incomplete even if it is technically sound.

The evidence that answers these questions should be retained in a form that survives tampering and can be searched later. Typical artifacts include scan schedules, adapter health records, normalized findings, validation records, and inventory history. These artifacts should be correlated by a common identifier, because an investigator rarely looks at one record in isolation. A decision without the action it authorized, or an action without the decision that permitted it, leaves a gap that undermines confidence.

Auditors commonly find that discovery covers directories but not local accounts or cloud roles. This is usually a design issue rather than a tooling issue: the organization implemented the visible part of the control but not the part that proves it worked. Official guidance from NIST SP 800-53, the CIS Controls, and the relevant platform documentation supports the full evidence chain described here. A lab program that produces the complete chain demonstrates the control in a form that can be reviewed without access to production systems.

## Operational pitfalls

Beyond the common mistakes already discussed, several operational pitfalls appear repeatedly in the discovery engine deployments.

- an adapter fails silently and produces an empty result
- risk levels are assigned without evidence
- findings are published without an owner
- the inventory is not fed back into the next comparison
- discovery credentials are given more rights than reads require

Each pitfall has the same underlying cause: the control is treated as a configuration task rather than as a continuing process. Systems change, people change roles, and integrations drift. A control that was correct at deployment can be wrong six months later. Schedule a periodic check that compares the deployed state with the approved design, and treat a mismatch as a finding rather than as a minor discrepancy. Keep the check small enough that it actually runs; a perfect review that nobody performs is worse than a simple review that does.

All example outputs described in this note are illustrative and were not captured from a running system.

## Key takeaways

1. Discovery is the foundation of PAM because unknown accounts cannot be governed.
2. Run discovery continuously across directories, hosts, cloud platforms, databases, and vaults.
3. Normalize findings into a common schema that preserves scope and evidence.
4. Classify risk conservatively and prioritize high-risk findings.
5. Link findings to owner assignment and onboarding so gaps can close.
6. Retain history so changes over time are visible.

## References

- [CIS Controls v8: Control 5 Account Management](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: AC-2 Account Management](https://csrc.nist.gov/pubs/sp/800/53/r5/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Microsoft Learn: Discover privileged accounts](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-discover) — Microsoft. Accessed 2026-11-27.
- [HashiCorp Vault Documentation](https://developer.hashicorp.com/vault/docs) — HashiCorp. Accessed 2026-11-27.
- [Microsoft Learn: Azure Resource Graph overview](https://learn.microsoft.com/en-us/azure/governance/resource-graph/overview) — Microsoft. Accessed 2026-11-27.
- [MITRE ATT&CK: Valid Accounts T1078](https://attack.mitre.org/techniques/T1078/) — MITRE. Accessed 2026-11-27.
- [NIST SP 800-207: Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8: Control 1 Enterprise Asset Inventory](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
