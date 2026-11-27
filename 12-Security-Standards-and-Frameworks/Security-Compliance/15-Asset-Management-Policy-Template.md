---
title: Asset Management Policy Template
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - template
  - policy
  - asset-management
  - inventory
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - CIS Controls v8.1
  - NIST SP 800-53 Rev. 5
  - NIST Cybersecurity Framework 2.0
---

# Asset Management Policy Template

> [!info]+ Key idea
>
> An asset management policy requires a complete inventory of hardware, software, data, and services, each with an owner. You cannot protect, patch, or retire what you cannot see.

## Purpose of this policy

Asset management is the practice of knowing what the organization has, where it is, who owns it, and what state it is in. This policy sets the rules for that practice. It sits under the information security policy in [[11-Information-Security-Policy-Template]] and supports the data classification policy in [[16-Data-Classification-Policy-Template]] and the change management policy in [[19-Change-Management-Policy-Template]].

The policy exists because security work depends on a complete picture. Patching requires knowing which systems exist. Incident response requires knowing where data is stored. Cost control requires knowing which licences are in use. An inventory that is incomplete or stale fails all three.

CIS Controls v8.1 places inventory of enterprise assets and software at the start of its catalog, which reflects the practical truth: the first defensive control is knowing what you have. NIST Cybersecurity Framework 2.0 places asset management in the Identify function. The policy should not quote those documents; explain the rules in original words and cite the sources.

> [!note+] Asset versus data
>
> An asset is something of value: a server, a laptop, an application, a data set, a service, or a person with access. Data classification describes the sensitivity of information. This policy covers the inventory; the classification policy covers the labels.

## Scope and applicability

The policy applies to all assets owned, leased, or used by the organization. That includes physical devices, virtual machines, cloud resources, software, data sets, network components, identities with access, and services consumed from suppliers. It includes assets in offices, data centres, cloud accounts, and remote worker homes.

Include assets handled by suppliers where the organization is accountable. A managed service that runs a critical system is still an asset in scope, with an internal owner. [[09-Third-Party-Risk]] covers the supplier relationship.

Exclusions should be explicit and small. A personal device with no access to organizational data may be out of scope. A public website with no backend may be in scope for availability but not for data classification. State the rule so reviewers do not have to guess.

## Authority and references

Authority comes from the information security policy and the board-approved risk appetite. Supporting references include CIS Controls v8.1 inventory safeguards, NIST SP 800-53 Rev. 5 configuration and asset management controls, and NIST Cybersecurity Framework 2.0 Identify function. Where a contract or law requires an inventory of assets or data, the obligation register records the duty. [[03-Legal-Regulatory-and-Contractual-Requirements]] explains how to track it.

## Roles and responsibilities

| Role | Responsibility |
|---|---|
| CISO | Owns the policy and approves the inventory standard |
| Asset owner | Accountable for a named asset and its lifecycle |
| Custodian | Operates the asset and records changes |
| Procurement | Supplies purchase records at acquisition |
| Finance | Supplies the fixed asset register for reconciliation |
| Service desk | Records issued and returned devices |
| Security team | Runs discovery and reports gaps |
| Internal audit | Samples the inventory against reality |

Reconciliation across sources is a key control. Procurement knows what was bought, finance knows what was capitalized, the service desk knows what was issued, and discovery tools know what is connected. No single source is complete. The policy should require periodic comparison.

## What the inventory must contain

A useful asset record has a unique identifier, a description, a type, an owner, a location or environment, a custodian, a status such as active or retired, a criticality rating, a data class where relevant, and dates for acquisition and review. For software, include the version, licence entitlement, and support status. For cloud resources, include the account and region.

Criticality should be derived from the business impact analysis in [[10-Business-Continuity-and-Disaster-Recovery]], not guessed by the security team. A system that processing depends on is critical even if it is small. Link the asset record to the BIA by ID.

## Policy statements

1. All in-scope assets shall be recorded in the asset inventory before they are used for organizational work.
2. Each asset shall have a named owner and a named custodian.
3. Assets shall be classified by type, criticality, and the sensitivity of data they hold.
4. Discovery shall run on a defined schedule and differences from the inventory shall be investigated.
5. Changes to assets shall follow the change management process and update the inventory.
6. Software shall be recorded with version and licence information and reviewed for support status.
7. Assets shall be configured to the approved baseline for their type.
8. Assets no longer required shall be retired through a defined process that removes data and access.
9. Supplier-held assets and services shall be recorded with an internal owner.
10. Exceptions require CISO approval, a compensating control, and an expiry date.

## Full template

```text
DOCUMENT: Asset Management Policy
ID: POL-005
TYPE: Policy
VERSION: <major.minor>
OWNER: IT Asset Manager
APPROVER: CISO
APPROVED DATE: <YYYY-MM-DD>
EFFECTIVE DATE: <YYYY-MM-DD>
REVIEW CYCLE: 12 months
NEXT REVIEW: <YYYY-MM-DD>
CLASSIFICATION: Internal

1. PURPOSE
   <State why a complete inventory matters.>

2. SCOPE
   <Hardware, software, data, cloud, identities, services, locations.>

3. AUTHORITY
   <Reference the information security policy and obligations.>

4. DEFINITIONS
   <Define asset, owner, custodian, criticality, and lifecycle.>

5. ROLES AND RESPONSIBILITIES
   <CISO, asset manager, owner, custodian, procurement, finance, audit.>

6. INVENTORY REQUIREMENTS
   <Required fields and identifiers.>

7. ASSET LIFECYCLE
   <Acquire, record, operate, change, retire.>

8. DISCOVERY AND RECONCILIATION
   <Schedule, sources, and gap handling.>

9. SOFTWARE AND LICENCES
   <Versions, support status, and approved sources.>

10. BASELINES
   <Reference the configuration standards by ID.>

11. RETIREMENT
   <Data removal, credential revocation, and disposal.>

12. EXCEPTIONS
   <Approver, compensating control, maximum duration.>

13. EVIDENCE
   <Inventory exports, discovery reports, tickets.>

14. ENFORCEMENT
   <Escalation and consequences.>

15. REVISION HISTORY
   <Version, date, author, change, approver.>
```

## The asset lifecycle

The diagram shows the lifecycle and the discovery feedback that keeps it honest.

```mermaid
flowchart TD
  A["Request and acquire"] --> B["Record in inventory with owner"]
  B --> C["Configure to approved baseline"]
  C --> D["Operate and change under control"]
  D --> E["Discover and reconcile"]
  E --> F["Investigate differences"]
  F --> D
  D --> G["Retire when no longer needed"]
  G --> H["Remove data and credentials"]
  H --> I["Mark retired with date"]
```

The reconciliation loop is the control that prevents an inventory from decaying. Discovery tools, purchase records, and network observations feed it. A difference is not immediately a failure; it may be an asset awaiting registration. The policy should require an investigation and a dated resolution.

## Retirement and disposal

Retirement is where leaks often occur. A decommissioned server may still hold data, a former employee's laptop may keep customer files, and a retired cloud service may retain keys. The retirement procedure should require data removal or secure destruction, credential revocation, licence cancellation, and a recorded completion. Keep a certificate of destruction where physical media is involved.

For cloud resources, take a snapshot if retention rules require it, then delete the resource and confirm deletion. Remove access paths such as API keys and firewall rules. Link the retirement ticket to the asset record so the status changes to retired with a date.

## Software and licence management

Software inventory covers installed applications, versions, and entitlements. It supports patching, vulnerability response, and cost control. An unsupported application may no longer receive security fixes, which is a risk decision that should be recorded in the risk register. The policy should require a review of support status at least annually.

Prohibit installation from unapproved sources. Approved channels give the organization a record of what was installed and a way to distribute updates. Browser extensions and container images are software too; include them where they can affect organizational data.

## Validating the inventory with Python

A simple script can check that inventory records contain the required fields. The example uses synthetic JSON data and the standard library.

```python
# Purpose: check required fields in a fictional asset inventory.
# Prerequisites: Python 3.9+ with standard library only.
# Dependencies: none. Input is a JSON array of asset objects.
# Validation status: NOT_TESTED (illustrative, not executed here).
import json
from pathlib import Path

REQUIRED = ("id", "type", "owner", "custodian", "status", "criticality", "review_due")

def load(path):
    # Record example: {"id": "AST-01", "type": "server", ...}
    return json.loads(Path(path).read_text(encoding="utf-8"))

def check(records):
    problems = []
    for item in records:
        ident = item.get("id", "<missing id>")
        for field in REQUIRED:
            if not item.get(field):
                problems.append(f"{ident}: missing {field}")
    return problems

if __name__ == "__main__":
    for issue in check(load("assets.json")):
        print(issue)
```

Save a JSON array as `assets.json` and run `python check_assets.py`. Expected output is one line per missing field and nothing when the file is complete. Error handling is simple: malformed JSON raises a Python exception, which is desirable because a broken inventory export should not be silently accepted. Security considerations: an inventory reveals the organization's systems, so restrict access and do not send it to external services. Testing method: remove the owner from one record in a copy and confirm the script reports it. Limitation: the script checks presence, not truth. An owner name can be present but wrong.

## Ownership, approval, version control, review, exceptions, enforcement

The IT asset manager owns the policy and the CISO approves it. Procurement and finance should be consulted because they hold source data. Use major dot minor versioning and review annually or after a major acquisition or restructuring. The review should compare the inventory with at least two independent sources.

Exceptions are approved by the CISO with a compensating control, such as increased discovery frequency for an unmanaged environment, and an expiry. Enforcement is mainly through process: an asset without an owner should not be connected to the network, and a change ticket should not close without updating the inventory.

## A fictional example

Northwind Example Ltd discovers a cloud storage bucket that no one claims. The weekly discovery report flags it. The security team traces it to a project that ended six months ago. The asset is assigned temporarily to the project's former manager for cleanup, data is removed under retention rules, and the bucket is deleted. The inventory is updated with a retired date. The finding is recorded, and the project closure checklist is changed to include cloud resource cleanup. This is the lifecycle closing a gap.

## Mapping and related documents

The policy aligns with CIS Controls v8.1 inventory safeguards and NIST SP 800-53 Rev. 5 asset management controls. It references the change, data classification, and vulnerability policies. [[18-Vulnerability-Management-Policy-Template]] depends on the inventory to define scan scope. [[05-Control-Objectives-and-Baselines]] uses asset types to apply baselines.

## Implementation checklist

1. Agree the required inventory fields with security, procurement, and finance.
2. Assign owners to all existing assets before enforcing the rule.
3. Configure discovery on a defined schedule.
4. Define the investigation path for differences.
5. Add inventory checks to the change process.
6. Publish retirement and disposal procedures.
7. Record approval and set the review date.

## Measuring effectiveness

Track the percentage of assets with a named owner, the percentage of software with a current support status, the number of unclaimed items found by discovery, the average age of a discrepancy, and the percentage of retired assets with a completion date. Report these with a trend. A high number of unclaimed items after a discovery run is a finding, not a failure of the tool.

## Common mistakes and limitations

- Treating the fixed asset register as a complete security inventory.
- Ignoring software, cloud resources, and identities.
- Assigning ownership to a department instead of a role.
- Letting discovery reports accumulate without investigation.
- Omitting retirement from the lifecycle.
- Copying inventory data to an unmanaged spreadsheet.

An inventory is a snapshot of a moving picture. It will never be perfect. Its value is that gaps are visible and resolved quickly. Combine it with change control so new assets are recorded at birth rather than found later.

## Why inventories decay

An asset inventory decays for predictable reasons. People buy equipment through a team budget and never inform the asset manager. A developer creates a cloud resource for a test and leaves it running. A supplier adds a service to a contract without updating the internal record. A device is moved between sites and its location field is not changed. Each gap is small, but together they produce a picture that cannot be trusted.

The response is not a once-a-year cleanup. It is a set of triggers that update the inventory at the moment of change. Purchase orders create a record. Provisioning scripts create cloud records automatically. The service desk updates location and holder on issue and return. Project closure removes project resources. Discovery then catches what the triggers missed.

Assign a named owner for reconciliation. A report that everyone receives is a report nobody acts on. The owner investigates differences, assigns them to someone, and records the resolution. Report the age of open differences as a metric, because a fresh discrepancy is easy to fix while a six-month-old one usually hides a process gap.

## Classifying assets by criticality and data

Two labels do most of the work in an inventory. Criticality says how important the asset is to essential functions. Data class says how sensitive the information it holds is. Together they decide the baseline, the monitoring level, the patch timeframe, and the recovery target.

Derive criticality from the business impact analysis. A small service that processes orders is more critical than a large file server holding old documents. Ask the function owner, not the engineer. Record the BIA reference in the asset record so the decision can be revisited when the BIA changes.

Data class comes from the classification policy. An asset that holds confidential data needs stronger controls than one holding public data. Where an asset holds several classes, record the highest and note the separation controls. The classification should drive the baseline choice described in [[05-Control-Objectives-and-Baselines]].

## Cloud and virtual assets

Cloud resources differ from physical assets in three ways. They can be created in seconds, they have no physical location you can walk to, and they disappear when deleted. This makes discovery harder but also makes automation easier. Use the provider's inventory or tagging API as the primary source, and require tags for owner, environment, data class, and cost centre at creation.

A resource without an owner tag should be flagged and, after a defined grace period, removed. This is a strong rule but practical: temporary test resources are exactly the ones that linger. Provide a simple way to request an extension. Include cloud identities and access keys in the inventory as assets with owners.

Container images and serverless functions also belong. They may be short-lived, but the images they are built from persist and can carry vulnerabilities. Record the source image and its version.

## Asset data as structured records

Structured records make inventories useful to scripts and auditors. The fictional JSON below shows one record with the fields from the policy template.

```json
{
  "id": "AST-0142",
  "type": "virtual-server",
  "description": "Fictional order processing node",
  "owner": "order-service-owner",
  "custodian": "platform-team",
  "environment": "production",
  "region": "fictional-region-1",
  "criticality": "high",
  "data_class": "confidential",
  "bia_ref": "FUNC-003",
  "status": "active",
  "baseline": "BASE-LINUX-03",
  "acquired": "2026-02-11",
  "review_due": "2027-02-11"
}
```

A validator can check required fields, confirm that the baseline ID exists in the baseline library, and list assets whose review date has passed. Keep the file under version control or in a configuration management database with an audit trail. Do not include passwords, keys, or secret values in the asset record; reference their store by ID instead.

## Disposal and evidence

Disposal evidence matters for both security and regulation. For physical media, record the method, the date, the person who witnessed it, and a certificate where one is issued. For electronic data, record the deletion job, the time it ran, and a verification that the data is no longer accessible. Keep the record with the retired asset entry.

A common mistake is to delete the files but leave the backups. Retention rules may require backups for a period, so the data cannot vanish instantly. Record when the backup will age out and confirm it. The asset is not fully retired until both the live system and its copies are handled.

## The link to incident response

During an incident, the inventory answers the first hard questions. Which systems hold this data? Who owns them? Which are critical to service? Which share an identity provider or a storage account? A good inventory shortens containment because responders do not have to discover the estate while under pressure. [[17-Incident-Response-Policy-Template]] covers the response process; this policy supplies the map it uses.

Keep an offline copy of the critical asset list with the incident team. If the attacker has access to the system that holds the inventory, responders need another source. The copy should include owners, contact methods, criticality, and location, but no secrets. Review it when the incident plan is tested.

## Records to retain

Keep the inventory with version history. Keep discovery reports with dates and the resolution of each difference. Keep acquisition and change tickets that created or altered assets. Keep baseline assignment records. Keep retirement and disposal certificates. Keep the annual review decision and the approval record. These allow an examiner to trace one asset from acquisition through operation to disposal.

## The inventory as an audit and incident input

Two situations test an inventory: an audit and an incident. An auditor may select a system from the inventory and ask for its owner, classification, baseline, and last review. An incident responder may ask which systems hold a particular data set or share a dependency. Both tests fail when the inventory is a list of names with little context. Include the fields that answer these questions before an examiner asks.

Maintain a short offline extract for incident use. It should list critical assets, owners, contact methods, environments, and dependencies, but no secrets. Store it with the incident team and review it when the incident plan is exercised. If the live inventory is compromised during an attack, responders still need a map. [[17-Incident-Response-Policy-Template]] uses that map to make containment decisions quickly.

Auditors also sample the reverse direction: pick a system in production and see whether it appears in the inventory. A discovery tool that finds an unregistered asset is a finding with an owner. Record how the gap was closed. Over time the count of unregistered discoveries should fall, which is a better measure of inventory health than the number of rows.

## Software bills of materials

A software bill of materials, often shortened to SBOM, is a list of the components that make up an application. It supports vulnerability response because an organization can quickly see which applications contain a newly affected library. The policy should require an SBOM for applications the organization builds or deploys, stored with the application record and refreshed on each release. The format and tooling are implementation choices described in a standard.

An SBOM is only useful if it is current. Generate it in the build pipeline so it reflects what was actually shipped. Compare it with deployed versions during a vulnerability event. A list from an old release can mislead responders into thinking an application is unaffected. Record the build identifier with the SBOM so the two can be matched. [[18-Vulnerability-Management-Policy-Template]] uses this information during triage.

Third-party applications may come with an SBOM from the supplier. Store it with the supplier record and confirm it covers the version in use. A supplier that cannot provide one should record the gap, and the risk should be considered during reassessment under [[09-Third-Party-Risk]].

## Summary

An asset management policy requires a complete inventory with owners and lifecycles. Reconcile multiple sources through discovery, tie criticality to business impact, control changes, and retire assets with data and credential cleanup. Validate the records and measure coverage.

> [!success]+ Key takeaways
>
> Inventory hardware, software, data, cloud, and identities. Give every asset an owner and custodian. Reconcile discovery with purchase and finance records. Remove data and credentials at retirement.

## References

- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA Resources and Tools](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [ISO official site](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 during research; edition claims require manual verification. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
