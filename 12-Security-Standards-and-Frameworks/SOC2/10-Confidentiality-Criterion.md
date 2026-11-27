---
title: Confidentiality Criterion
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - confidentiality
  - encryption
  - data-protection
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# Confidentiality Criterion

> [!info]+ Key idea
>
> The confidentiality criterion asks whether information designated as confidential is protected as committed or promised. The organization must identify that information and apply controls that keep it protected throughout its life.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. The criterion is explained here in original words.

## Introduction

Not all information deserves the same protection. A public price list needs little protection. A customer database needs strong protection. Confidentiality is the property that keeps sensitive information from being disclosed to people who should not see it.

The confidentiality criterion is optional. A provider selects it when it promises to protect specific information. The promise may appear in a contract, a data processing agreement, or the system description. Without a promise, there is no benchmark to test.

Confidentiality differs from security. Security protects the system against unauthorized access in general. Confidentiality focuses on information that has been designated as confidential. The designation matters. A provider must know which information is covered.

Confidentiality also differs from privacy. Privacy concerns personal information and privacy notices. Confidentiality can cover trade secrets, contracts, and business plans. See [[11-Privacy-Criterion]].

This note explains the criterion in original words. It does not reproduce official text.

## What Counts as Confidential Information

Designation is the first step. The organization should define what it treats as confidential. A data classification scheme is a common tool.

A classification scheme may include levels such as public, internal, confidential, and restricted. Each level has handling rules. The rules define storage, transmission, access, and disposal.

Examples of confidential information include the following:

- Customer records and contact details.
- Contracts and pricing terms.
- Source code and design documents.
- Authentication secrets and keys.
- Internal financial forecasts.
- Support tickets that contain sensitive details.
- Backups of any of the above.

The list should be specific to the system in scope. A generic list may miss important data.

> [!note]+ Designation must be communicated
>
> Staff cannot protect information they do not recognize. Classification rules belong in policy and training. Labels on documents and data stores help.

## The Information Life Cycle

Confidentiality applies across the life cycle. The diagram below shows the stages and typical controls. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Identify and classify"] --> B["Store with protection"]
  B --> C["Transmit with protection"]
  C --> D["Limit access"]
  D --> E["Monitor and detect"]
  E --> F["Retain per policy"]
  F --> G["Dispose securely"]
  G --> A
```

Read the diagram as a loop. Identification starts the cycle. Storage and transmission protect the data in place and in motion. Access control limits who can reach it. Monitoring detects misuse. Retention defines how long data stays. Disposal removes it safely. The loop returns to identification because new data keeps entering the system.

## Identify and Classify

The organization should maintain a data inventory. The inventory lists data types, locations, owners, and classification levels.

Discovery tools can help find data in databases and file stores. Manual review may be needed for unstructured data. The inventory should be reviewed on a schedule.

Each data type should have an owner. The owner decides the classification and the handling rules. The owner also approves exceptions.

Classification changes should be recorded. A file that becomes confidential needs a reason and a date.

## Storage Protection

Storage controls protect data at rest. Encryption is the most common mechanism.

Encryption at rest converts data into a form that cannot be read without a key. Full disk encryption, database encryption, and file-level encryption are common approaches.

Key management is critical. Keys should be stored separately from encrypted data. Access to keys should be restricted. Rotation should follow a defined schedule. Loss of a key can make data unrecoverable.

Backups need the same protection as production data. A backup that is not encrypted can leak information. Backup media should be tracked and securely disposed. See [[26-Backup-Verification-Evidence]].

Access to storage should be limited. Database roles and file permissions enforce this limit. Privileged accounts should be monitored.

## Transmission Protection

Transmission controls protect data in motion. Transport Layer Security (TLS) is the standard mechanism.

TLS should be enabled for customer-facing services and internal connections that cross untrusted networks. Old protocol versions should be disabled. Certificate validity should be monitored.

File transfers need attention. A provider may exchange data with customers through a secure portal or a managed file transfer service. Email attachments are a weak channel for confidential data.

Logging must avoid leaking secrets. Logs should not contain passwords, tokens, or full sensitive records. This is a common mistake.

## Access Control and Need to Know

Access should follow the need-to-know principle. A person receives access only when the job requires it.

Roles should map to data classification. A support engineer may need to view account metadata but not payment details. A data analyst may need aggregated data but not raw identifiers.

Access requests require approval. The approver should be the data owner or a delegate. The record should show the decision.

Access reviews confirm that permissions remain appropriate. Reviews should cover privileged accounts and service accounts. See [[23-Access-Review-Evidence]].

Temporary access should expire. A contractor who needs access for a project should lose it at project end. Expiry dates reduce cleanup work.

## Monitoring and Detection

Monitoring detects misuse of confidential information.

Audit logs should record reads and exports of sensitive data. A large export may indicate a problem. Alerts can flag unusual volume or unusual time.

Data loss prevention (DLP) tools can detect sensitive data leaving the environment. DLP is helpful but not complete. It should be combined with access control and training.

Alerts need owners. A notification that no one reads has no value. The response path should be documented and tested.

## Retention and Disposal

Retention defines how long data stays. A retention schedule should be documented. It should reflect contract, law, and business need.

Data held too long increases exposure. Data deleted too early may break obligations. The schedule should be approved by the data owner.

Disposal should be secure. Deleting a file may not remove all copies. Backups, replicas, and caches also hold data. The disposal procedure should list these locations.

Disposal evidence matters. A certificate of destruction or a log entry shows that the action occurred. The auditor may sample disposal records.

## How the Auditor Tests Confidentiality

In a Type 1 engagement, the auditor evaluates design. The auditor reads the classification policy, encryption design, key management procedure, and disposal procedure. The auditor checks that controls were in place at the stated date.

In a Type 2 engagement, the auditor samples operation. Examples include access approvals, encryption configuration exports, key rotation records, alert records, and disposal logs. The auditor may inspect a data inventory and trace a classification decision.

The auditor also checks that the promise matches the system description. A promise to encrypt all data is contradicted by unencrypted archives. See [[16-SOC-2-Scope-and-System-Description]].

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. Its contract promises to protect customer sales data as confidential. It selects the confidentiality category.

Northstar maintains a fictional data inventory called DataMap. DataMap lists customer names, email addresses, and sales totals as confidential. The data lead reviews DataMap each quarter.

Storage uses encryption at rest. Keys sit in a fictional key service called KeyVault with rotation every 90 days. Customer connections use TLS. Old protocol versions are disabled.

A fictional DLP tool called GuardLine flags large exports. Alerts go to the on-call mailbox. TrackPoint, a fictional ticket system, records each alert and its disposition.

Northstar retains customer data for 24 months after contract end. A disposal job removes production copies and marks backup copies for expiry. A disposal log records the action.

Harbor Assurance Group, LLP is the fictional auditor. It samples eight access approvals, four key rotation records, six DLP alerts, and three disposal logs. It finds one alert closed without a note. Northstar updates its procedure. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is assuming security controls automatically satisfy confidentiality. Designation and life cycle controls are still needed.

The second mistake is forgetting backups and logs. Confidential data often appears in both.

The third mistake is logging sensitive values. Logs are frequently shared widely. A secret in a log can spread quickly.

The fourth mistake is weak key management. Encryption without key control gives limited protection.

The fifth mistake is keeping data forever. Retention without disposal creates risk.

The sixth mistake is confusing confidentiality with privacy. Confidentiality protects designated information. Privacy addresses personal information and notices. Both may apply to the same data. See [[11-Privacy-Criterion]].

## Relationship to Other Frameworks

NIST SP 800-53 Rev. 5 includes controls for data at rest, transmission protection, and media disposal. NIST Cybersecurity Framework 2.0 Protect function covers data security. These sources help design controls. They are not official SOC 2 mappings.

## Limitations

This note explains the criterion in original words. It does not reproduce official text. It does not assert an unverified revision label. The fictional example uses invented companies and tools. Readers should confirm requirements from the official source and their auditor.

## Summary

The confidentiality criterion asks whether designated confidential information is protected as promised. The organization must classify data, protect storage and transmission, limit access, monitor misuse, and dispose securely. Evidence comes from normal operations. Auditors test design in Type 1 and sampled operation in Type 2.

## A Classification Scheme Example

A classification scheme makes confidentiality concrete. The following fictional scheme belongs to a small provider.

Public. Information intended for anyone. A marketing page is public. No special handling applies.

Internal. Information for staff. An internal team note is internal. It should not be shared outside the company.

Confidential. Information that would harm the company or customers if disclosed. A customer contract is confidential. Access is limited to people with a need.

Restricted. Highly sensitive information. Authentication keys and personal data exports are restricted. Access requires approval and logging.

Each level has handling rules. The rules cover storage, transmission, sharing, and disposal. A label on a document helps people apply the rules.

The scheme should be reviewed when new data types appear. A new analytics feature may create a new category of derived data. The owner should classify it.

Classification is not a one-time event. A file may become more sensitive when combined with another. A provider should watch for this.

The auditor may ask how the provider identifies confidential information. A data inventory with classifications is a clear answer. A policy without an inventory is weaker.

## Where Confidential Data Hides

Confidential information often appears in unexpected places. A provider should search beyond the primary database.

Logs may contain fragments of sensitive data. An error message may include a full record. A debug trace may include a token. Log hygiene matters.

Backups hold copies of everything. A backup without encryption undermines storage controls. See [[26-Backup-Verification-Evidence]].

Tickets may contain pasted customer data. Support staff often copy records into tickets. Ticket access should be restricted.

Exports and spreadsheets may live on staff machines. A controlled export process reduces this risk.

Email may carry attachments. A secure portal is better. A policy should discourage sensitive attachments.

Development and test environments may hold production copies. A de-identification process reduces exposure. Test data should be reviewed.

Vendor systems may hold copies. A CSOC or contract term should address them. See [[04-Subservice-Organizations-CUECs-and-CSOCs]].

A periodic discovery exercise helps. The provider searches known stores and reviews the results. The exercise produces a record and a list of actions.

## Encryption and Key Management

Encryption is a common confidentiality control. Its value depends on key management.

Keys should be generated with a strong random process. They should be stored in a dedicated service. They should not sit next to the data they protect.

Access to keys should be limited. A small number of administrators is better than a broad group. Key access should be logged.

Rotation should follow a schedule. A ninety-day cycle is common in fictional examples. The right interval depends on the system.

Revocation should be possible. If a key is exposed, the provider must be able to replace it. A tested revocation path is stronger than an untested one.

Backup copies of keys matter. A lost key may make data unrecoverable. The provider should plan for this carefully.

The auditor may sample rotation records. A record should show the date, the key, and the person or service that performed the rotation.

## Common Exceptions

Confidentiality exceptions often involve unencrypted copies. A spreadsheet stored outside the controlled system is a common finding. A log that contains sensitive values is another.

The fix may be technical or procedural. A configuration change prevents future logs. A training session changes behavior. Both should be recorded.

A reader should ask whether the exception affected customer data. A control gap with no exposed data is different from one with exposure. Context matters.

## Data Discovery and Inventory

A provider cannot protect what it cannot find. A data inventory is the starting point.

Start with known stores. List databases, file shares, object stores, and backup locations. Add systems that receive exports. Add vendor platforms that hold copies.

For each store, list the data types and classification. List the owner. List the access group. List the retention setting.

Use discovery tools where available. A scanner can find patterns that look like personal data or keys. Review the results. False positives are common.

Walk through the data flow. A customer file enters through a portal. It lands in a staging area. It moves to a database. A copy goes to a reporting store. Logs record the activity. Each step is a place where confidentiality applies.

Review the inventory on a schedule. A new feature may create a new store. A retired store may remain online. Both matter.

The inventory supports the auditor. It shows that the provider knows its information. It also reveals gaps that need work.

## Transmission Controls

Data in motion needs protection. Transport Layer Security is the common mechanism.

A provider should use current protocol versions. Old versions should be disabled. Certificates should be valid and monitored for expiry.

Internal traffic matters too. A service may cross a network zone that the provider does not fully control. Encryption reduces exposure.

File transfers deserve attention. A secure portal is better than email. A managed transfer service can provide logs.

Application programming interface (API) calls may carry sensitive data. Authentication and encryption should apply. Tokens should not appear in URLs or logs.

A provider should test its configuration. A scanner can identify weak protocols. The result should be retained as evidence.

## Access to Confidential Information

Access should follow the need-to-know principle. A support engineer may need account metadata but not full records. A data analyst may need aggregates but not raw identifiers.

Roles should be defined. Each role should list the data it can reach. Assignment should require approval.

Privileged access deserves more control. A database administrator can reach everything. That access should be limited and logged.

Temporary access should expire. A project account should close when the project ends. An expiry date is better than a reminder.

Access reviews confirm that permissions remain appropriate. See [[23-Access-Review-Evidence]]. A review should cover confidential stores.

## Disposal in Detail

Disposal should cover all copies. Production is only one location.

Backups may hold data for months. The retention setting should be documented. A disposal request should mark backup copies for expiry.

Logs may contain fragments. A retention setting limits exposure. A log that keeps sensitive values for a year is a risk.

Caches and derived stores may hold copies. The disposal procedure should name them.

A vendor may hold data. The contract should require return or destruction. A disposal certificate supports the record.

The disposal log should name the data, the date, the method, and the person. An auditor may sample it.

## Confidentiality Promises in Contracts

A provider should read its contracts before selecting confidentiality. The promise may be broad or narrow.

A broad promise covers all non-public information. A narrow promise covers a named list of data types. The scope of the promise should match the system description.

A promise may require specific mechanisms. Encryption at rest may be named. Key rotation may be named. The auditor will test what was promised.

A promise may include notification duties. A provider should have a process to assess and notify. See [[25-Incident-Response-Evidence]].

A mismatch is a problem. A contract that promises encryption while the system description says data is stored in plaintext cannot both be true. The customer should raise it.

## Monitoring Confidentiality

Monitoring detects misuse of confidential information.

Audit logs should record reads and exports of sensitive data. A large export may indicate a problem. Alerts can flag unusual volume or unusual time.

Data loss prevention tools can detect sensitive data leaving the environment. They are helpful but not complete. Access control and training remain necessary.

Alerts need owners. A notification no one reads has no value. The response path should be documented and tested.

The auditor may sample alert records. A closed alert with a reason is stronger than an open one with no note.

## Common Questions From Customers

Does confidentiality cover our data in backups? It should, if backups are in scope. Ask how backups are protected.

Does it cover data held by vendors? Only if the treatment method includes it. A carve-out means separate assurance.

Does it cover our staff's access? Customer staff are user entities. Their duties appear as CUECs.

Does it prove no leak occurred? No. It reports on controls in a period. See [[20-SOC-2-Limitations]].

## Final Review Checklist

A reviewer should confirm the following. Confidentiality is in scope. The designated information matches what the customer considers sensitive. Protection covers storage, transmission, access, and disposal. Vendors are addressed. Exceptions are explained. Backups are protected.

A short memo with these answers makes the review repeatable. It also shows that the customer did not assume confidentiality was automatic.

## Questions Readers Ask

Is confidentiality in scope? Check the report.

What information is designated confidential? Check the data inventory.

Does it cover backups? It should if backups are in scope.

Does it cover vendors? Only through the treatment method.

Are keys managed separately? Ask how.

Is disposal documented? Ask for a disposal log.

Does this prove no leak occurred? No. It reports on controls.

Does the report assert a criteria edition from memory? No. Read the basis.

## More on Designation

Designation is a management decision. A provider should not wait for the auditor to ask. The data inventory should exist before the period starts.

A customer can help. It can mark data as confidential in the contract. It can state handling rules. Clear instructions reduce ambiguity.

A provider should review designation when data moves. A new store may hold the same data. The classification should follow.

## Summary Revisited

The confidentiality criterion asks whether designated information is protected as promised. The organization must classify data, protect storage and transmission, limit access, monitor misuse, and dispose securely. Evidence comes from normal operations. Auditors test design and operation.

## More Confidentiality Questions

Is data classified? Check the inventory.

Are keys rotated? Check the record.

Are logs free of secrets? Check a sample.

Are exports controlled? Check the approval.

Are backups encrypted? Check the configuration.

Is disposal recorded? Check the log.

## Extended FAQ

Is confidentiality mandatory? No. It is selected when promises support it.

Does confidentiality cover all data? It covers information designated as confidential.

Who designates information? The organization. The data owner usually decides.

Does encryption alone satisfy the criterion? No. Access, monitoring, and disposal also matter.

Are logs a risk? Yes. They may contain sensitive values.

Do vendors matter? Yes. Their treatment appears in the report.

Does the report assert a criteria edition? No. Read the basis.

## More on Data Movement

Data moves through many paths. A file upload enters a portal. A job copies it to a store. A report reads it. A log records the activity. A backup holds a copy.

Each path is a place where confidentiality can fail. The provider should map the paths. The map supports classification and control design.

A reviewer should follow one record through the map. Ask where it is encrypted. Ask who can read it. Ask how long it stays. Ask how it is removed.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-63 Digital Identity Guidelines](https://csrc.nist.gov/publications/detail/sp/800-63/3/final) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
