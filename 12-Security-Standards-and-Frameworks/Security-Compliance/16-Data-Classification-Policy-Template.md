---
title: Data Classification Policy Template
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - template
  - policy
  - data-classification
  - data-handling
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - CIS Controls v8.1
  - NIST Cybersecurity Framework 2.0
---

# Data Classification Policy Template

> [!info]+ Key idea
>
> A data classification policy assigns sensitivity levels to information and states how each level must be handled. Classification turns a vague duty to protect data into controls that can be selected, tested, and audited.

## Purpose of this policy

Data classification is the act of labeling information by its sensitivity and the harm that would result from losing confidentiality, integrity, or availability. This policy sets the levels, the rules for assigning them, and the handling requirements for each level. It sits under the information security policy in [[11-Information-Security-Policy-Template]] and supports the asset management policy in [[15-Asset-Management-Policy-Template]].

Classification matters because not all information deserves the same protection. Treating every file as highly sensitive wastes effort and makes controls unworkable. Treating everything as public leaves important data exposed. A small set of levels lets the organization apply baselines, access rules, retention, and monitoring in a consistent way.

The policy should be short and usable. A data owner should be able to classify a new data set in a few minutes using clear questions. A technologist should be able to look at a label and know which controls apply. [[03-Legal-Regulatory-and-Contractual-Requirements]] explains how legal duties feed the classification decisions.

> [!note]+ Classification is about impact, not format
>
> A one-line note can be highly sensitive, and a large manual can be public. Classify by the harm of disclosure or alteration, not by size or file type.

## Scope and applicability

The policy applies to all information handled by the organization, in every format and location. That includes structured records in databases, documents, messages, images, logs, backups, and data held by suppliers. It covers information at rest, in transit, and in use.

It applies to all people and systems that create, store, process, or transmit organizational information. Data received from customers or partners is in scope even if the organization did not create it. The contract may set handling rules that are stricter than the internal levels; the legal register records those duties.

## Authority and references

Authority comes from the information security policy and the risk appetite statement. Legal and privacy duties are inputs to the levels. Supporting references include NIST SP 800-53 Rev. 5 classification and data protection controls, CIS Controls v8.1 data management guidance, and NIST Cybersecurity Framework 2.0 Identify function. Do not reproduce copyrighted standard text. Cite official sources.

## Roles and responsibilities

| Role | Responsibility |
|---|---|
| Data owner | Classifies data sets and approves access and retention |
| Information owner manager | Ensures staff apply handling rules |
| Security architect | Maps levels to technical controls |
| System owner | Implements labels and controls in systems |
| Privacy officer or legal counsel | Identifies legal handling duties |
| Users | Handle data according to its label and report errors |
| Internal audit | Samples classified data and tests controls |

The data owner role is crucial. It usually sits in the business function that creates the data, not in technology. A customer service lead owns customer records; a finance lead owns payroll data. The owner understands the harm of disclosure. [[07-Roles-and-Responsibilities]] explains the role model.

## Classification levels

A small set of levels works best. Four levels are common. The exact names are a local choice; the meaning should be clear.

| Level | Meaning | Example | Handling summary |
|---|---|---|---|
| Public | Disclosure causes no meaningful harm | Published brochures | May be shared freely, with integrity checks |
| Internal | Disclosure causes minor harm or embarrassment | Internal procedures | Restricted to staff and authorized partners |
| Confidential | Disclosure causes serious harm to customers, staff, or the organization | Customer records, contracts | Need-to-know access, encryption, logging |
| Restricted | Disclosure causes severe or legally significant harm | Authentication data, special category data | Strictly limited, strongest controls, explicit approval |

Some organizations add a separate level for personal data or for regulated data. This can help where law requires specific handling. Keep the total number small; more than five levels becomes hard to apply consistently.

Each level needs a definition that a non-specialist can use. Include examples and a question such as "who would be harmed if this became public?" Provide a decision path for borderline cases, usually escalation to the data owner with a record of the decision.

## Policy statements

1. All organizational information shall be assigned a classification level before it is stored in an approved system.
2. The data owner is accountable for the classification and shall review it when the content or purpose changes.
3. Information shall be labeled or marked in a way that is visible to authorized users and preserved in metadata where possible.
4. Handling, storage, transmission, sharing, retention, and disposal shall follow the requirements for the assigned level.
5. Information shall be stored only in systems approved for its classification level.
6. Access shall be granted on need-to-know and approved by the data owner or delegate.
7. Confidential and restricted information shall be encrypted at rest and in transit using approved methods.
8. Transfers to suppliers shall be allowed only under a contract that states the required handling.
9. Classification shall be reviewed at least annually and on change.
10. Exceptions require data owner and CISO approval, a compensating control, and an expiry.

## Full template

```text
DOCUMENT: Data Classification Policy
ID: POL-006
TYPE: Policy
VERSION: <major.minor>
OWNER: Chief Information Security Officer
APPROVER: <board or executive>
APPROVED DATE: <YYYY-MM-DD>
EFFECTIVE DATE: <YYYY-MM-DD>
REVIEW CYCLE: 12 months
NEXT REVIEW: <YYYY-MM-DD>
CLASSIFICATION: Internal

1. PURPOSE
   <State why classification matters.>

2. SCOPE
   <All information, all formats, all locations, including supplier-held data.>

3. AUTHORITY
   <Reference the information security policy and legal duties.>

4. DEFINITIONS
   <Define data owner, classification level, label, and handling requirement.>

5. ROLES AND RESPONSIBILITIES
   <Owner, manager, architect, system owner, legal, users, audit.>

6. CLASSIFICATION LEVELS
   <Names, definitions, examples, and decision questions.>

7. CLASSIFICATION PROCESS
   <Assign, record, label, review, and escalate borderline cases.>

8. HANDLING REQUIREMENTS
   <Table of level -> storage, access, transmission, sharing, retention, disposal.>

9. SYSTEM APPROVAL
   <Which systems may hold which levels.>

10. SUPPLIERS AND TRANSFERS
   <Contract requirements and notification.>

11. EXCEPTIONS
   <Approvers, compensating control, maximum duration.>

12. EVIDENCE
   <Classification records, labels, access approvals, transfer records.>

13. ENFORCEMENT
   <Escalation and consequences.>

14. REVISION HISTORY
   <Version, date, author, change, approver.>
```

## Handling requirements table

The handling table is the most used part of the policy. It should be a real table, not a paragraph, so a reader can find a level quickly.

| Requirement | Public | Internal | Confidential | Restricted |
|---|---|---|---|---|
| Storage | Approved repositories | Internal systems only | Encrypted, access controlled | Encrypted, strictly limited |
| Access | Anyone | Staff and authorized partners | Named need-to-know | Named need-to-know plus approval |
| Transmission | Any approved channel | Internal channels | Encrypted channel | Encrypted channel with verification |
| Sharing | Freely | Within organization | Approved recipients only | Explicit owner approval |
| Retention | As set by records rules | As set by records rules | Defined schedule | Defined schedule plus legal hold |
| Disposal | Standard deletion | Standard deletion | Secure deletion | Secure deletion with record |

Keep the table stable. Technical methods that implement it belong in standards. When a method changes, the table does not need to change.

## The classification workflow

The workflow shows how data receives and keeps a label.

```mermaid
flowchart TD
  N["New data set identified"] --> O["Data owner assigned"]
  O --> Q["Apply decision questions"]
  Q --> L["Assign classification level"]
  L --> M["Record label in metadata or register"]
  M --> C["Select approved system and controls"]
  C --> U["Operate and share under rules"]
  U --> R["Annual or change-triggered review"]
  R --> L
```

The loop back to level assignment is important. Data can become more or less sensitive over time. A product plan becomes public after launch; a customer list grows to include sensitive fields. A review that never changes the level is not doing its job.

## Labeling and metadata

A label should travel with the data. In documents, use a visible footer or header. In databases, store the classification in a metadata field or a tagged column. In object storage, use tags. In email, use a subject prefix where supported. The goal is that a person or system can see the level without asking.

Automated labeling helps but is not perfect. Content scanning can flag likely sensitive data, such as identity numbers, but it produces both false positives and false negatives. Treat it as a prompt for review by an owner, not as a decision. Record the rule set and its version.

> [!warning]+ Labels are not controls
>
> Marking a file confidential does not protect it. The label selects the controls. A mislabeled file is a governance failure, but an unlabeled protected file may still be safe. Check both.

## Suppliers and data transfers

Data sent to a supplier remains the organization's data. The contract should state the classification, permitted purpose, storage location, access rules, notification duties, and return or destruction at exit. [[09-Third-Party-Risk]] covers the supplier process. The classification policy requires that a transfer record exist before data leaves.

Cross-border transfers may add legal conditions. The legal register records the duty and the classification record references it. A system that cannot enforce the location rule should not hold the data. Where local law requires data to remain in a country, the policy states that as a hard limit that appetite cannot override.

## Ownership, approval, version control, review, exceptions, enforcement

The CISO owns the policy because it sets organization-wide rules. Legal counsel and the privacy officer review it because classification often reflects legal duties. The approver is usually the board or an executive. Use major dot minor versioning and review annually and after a change in law or a data-related incident.

Exceptions are approved by the data owner and the CISO, state the data set and the reason, require a compensating control, and expire. Enforcement is mostly through system design: a system approved for internal data should block confidential data. Where technical enforcement is unavailable, review and approval fill the gap.

## A fictional example

Northwind Example Ltd defines four levels. A product team creates a data set of customer email addresses for a newsletter. The data owner classifies it confidential because disclosure would harm customer trust. The team proposes storing it in a general analytics tool approved only for internal data. The security architect blocks the transfer and suggests an approved repository with encryption and named access. The data owner agrees, records the classification in the repository metadata, and approves three users. A quarterly review finds one user who left the project; access is removed. The decision and removal are recorded.

## Mapping and related documents

The policy aligns with NIST SP 800-53 Rev. 5 data protection and classification controls and with CIS Controls v8.1 data management. It references the asset, access, acceptable use, and vendor policies. [[13-Password-Policy-Template]] protects access to classified data, and [[10-Business-Continuity-and-Disaster-Recovery]] sets recovery targets that depend on data value.

## Implementation checklist

1. Choose level names and write plain-language definitions.
2. Build the handling table with input from legal and engineering.
3. Assign owners to existing high-value data sets.
4. Add classification fields to the asset and data registers.
5. Decide which systems are approved for each level.
6. Add a transfer check to the supplier process.
7. Train data owners and record acknowledgement.
8. Record approval and set the review date.

## Measuring effectiveness

Track the percentage of known data sets with an owner and a level, the number of transfers lacking a record, the count of mislabeled samples found during review, and the age of the oldest unreviewed classification. Report these with a trend. A small number of mislabels is expected; a growing number means the process is not keeping up with new data.

## Common mistakes and limitations

- Using too many levels.
- Classifying by file size or format.
- Leaving data unlabeled because labeling is inconvenient.
- Assuming a label protects the data.
- Allowing transfers without a record.
- Never reviewing a classification after the data changes.
- Treating public data as unworthy of integrity protection.

Classification is a decision aid, not a guarantee. A misclassified data set can still be exposed. Combine it with technical controls, access review, and monitoring. [[02-Security-vs-Compliance]] explains why a documented label is not the same as protection.

## How classification decisions are made

Classifying a data set is a small decision process. Start by naming the data and its purpose. Identify who would be harmed if it were disclosed, altered, or unavailable. Consider the people concerned, the organization itself, and any third party such as a customer or partner. Ask whether law or contract sets a special handling duty. Then choose the lowest level that still addresses the harm. Choosing a higher level "to be safe" is tempting but creates controls that people will bypass.

Record the decision with the data set, the level, the owner, the reasoning, and the date. A one-sentence reason is enough. This record is valuable years later when someone asks why a data set was treated a certain way. It also makes reviews faster: the reviewer checks whether the original reasoning still holds.

Borderline cases should go to the data owner with a short note, not to a committee. A committee deciding every classification becomes a bottleneck and loses the context the owner has. Keep a small log of borderline decisions so similar cases are handled consistently. Over time the log becomes a practical guide.

## Personal data and special categories

Personal data often needs a specific marking because law treats it differently. A policy can define a flag such as "personal data" alongside the impact level. A data set may be internal in impact but still personal, which triggers duties such as access, correction, and deletion requests. The privacy notice and the obligation register describe those duties; the classification record should reference them.

Special categories, such as health information or biometric data, usually receive stronger protection. The policy should state that such data is at least confidential and requires explicit owner approval for use. Where local law sets a different rule, the legal register governs. The organization should not invent a legal category; it should record the duty it has identified.

## Derived data and aggregation

Derived data inherits sensitivity from its source. A report built from customer records is usually as sensitive as the records, especially if it identifies individuals. Aggregation can reduce sensitivity when the result no longer identifies anyone, but the rule should be tested, not assumed. A small group of customers in a region may still be identifiable from an "anonymous" summary.

State in the policy that derived data keeps the source classification until the data owner approves a change. Record the approval. Automated pipelines should carry classification metadata from source to output wherever possible. A pipeline that drops labels silently creates unmanaged sensitive data.

## A classification record in JSON

The example below shows a fictional record. It contains no personal data.

```json
{
  "dataset_id": "DSET-0091",
  "name": "Fictional customer contact list",
  "owner": "head-of-customer-service",
  "level": "confidential",
  "flags": ["personal-data"],
  "systems": ["crm-primary", "reporting-approved"],
  "legal_refs": ["OBL-014"],
  "reason": "Disclosure would harm customer trust and breach contract terms",
  "classified": "2026-03-02",
  "review_due": "2027-03-02"
}
```

A script can list records whose review date has passed, whose level is confidential but whose systems are not approved for that level, or whose legal references are missing. Keep the record under version control with an approval trail. Do not put the data itself in this file. [[22-Risk-Register-with-Python]] shows a similar validation pattern applied to risk records.

## Handling at end of life

Data does not stop existing when a project ends. The classification policy should require a disposal decision for every data set: delete under the retention schedule, archive with the same level, or transfer to another owner. A data set with no owner and no disposal date becomes an orphan that nobody protects. Tie this decision to project closure and to the asset retirement process in [[15-Asset-Management-Policy-Template]].

Backups complicate disposal. Data may persist in a backup after live copies are deleted. Record the backup expiration date and confirm that the data is gone when the backup ages out. Where a legal hold applies, record it and do not delete. The hold should have an owner and a review date.

## Training and communication

Classification works when people recognize it in daily work. Train staff on the four levels with examples drawn from their own function. A finance example and a support example teach more than an abstract definition. Include a short exercise where staff classify three fictional items and explain their reasoning. Managers should reinforce the rule when they review data sharing.

Provide a quick reference card with the handling table and the escalation contact. A user who is unsure should know whom to ask and should receive an answer quickly. A slow answer encourages guessing. Record the questions received; repeated questions reveal where the definitions are unclear and should trigger a policy update.

## Classification in systems and pipelines

A policy is only useful when the level follows the data into systems. Where a platform supports metadata tags, write the classification at creation and carry it into copies, exports, and backups. A report generated from a confidential data set should inherit that level unless an owner approves a reduction. Pipelines that drop metadata silently create unclassified copies that nobody protects correctly.

Where a system cannot store a label, keep the classification in the data register and link it to the asset by ID. Add a check to the change process so a new export path is reviewed. A surprising amount of sensitive data ends up in spreadsheets because a report was created without carrying its label. [[19-Change-Management-Policy-Template]] provides the review point.

Automated discovery can help find likely sensitive data, such as identity numbers or payment fields. Treat results as prompts for an owner to classify, not as final decisions. Record the rule set version and the outcome of each review. An unmanaged scan that silently relabels data is worse than no scan, because it changes the record without accountability.

## Classification and retention

Retention rules should be written for each classification level and data category. A confidential data set kept longer than necessary increases exposure without adding value. The classification record should state the retention period and the authority that set it. Where a legal hold applies, record the hold and suspend deletion until it is released with a dated decision.

Deletion should be verifiable. A job that reports success but leaves copies in exports and archives is not complete. Include live systems, backups where the retention rule requires it, and supplier copies in the deletion plan. Record the date and the person who confirmed completion. [[20-Vendor-Management-Policy-Template]] covers supplier exit, and [[15-Asset-Management-Policy-Template]] covers retirement of the systems that held the data.

A data set that no longer has a business owner should be deleted rather than left unmanaged. The policy should state that an owner is required for continued storage. This rule prevents the slow accumulation of unclassified, unprotected information that nobody remembers creating.

Data shared with partners deserves a final check. Before a transfer, confirm the recipient's classification and the handling terms in the contract. The label should not be dropped at the boundary. Where a partner uses different level names, record the mapping once in the data register rather than deciding each time. This prevents both under-protection and unnecessary restrictions.

## Summary

A data classification policy sets sensitivity levels and handling rules. Assign levels by impact, label data so the level travels with it, select approved systems, and control transfers to suppliers. Review levels on change and keep one authoritative handling table.

> [!success]+ Key takeaways
>
> Use a small set of impact-based levels. Give every data set an owner. Make the label travel with the data. Store each level only in approved systems. Record transfers and review classifications.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA Resources and Tools](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [ISO official site](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 during research; edition claims require manual verification. Accessed 2026-11-27.
