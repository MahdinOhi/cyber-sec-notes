---
title: Privacy Criterion
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - privacy
  - personal-information
  - privacy-notice
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# Privacy Criterion

> [!info]+ Key idea
>
> The privacy criterion asks whether personal information is collected, used, retained, disclosed, and disposed of according to the entity's privacy notice and criteria. The notice defines the promises that the examination tests.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. The criterion is explained here in original words. This note is not legal advice.

## Introduction

A service may hold information about people. Names, email addresses, locations, and identifiers are common examples. This is personal information. Customers and regulators expect it to be handled carefully.

The privacy criterion is optional. A provider selects it when it makes commitments about personal information. The commitments usually appear in a privacy notice. A privacy notice is a public statement that explains what the organization collects and why.

The auditor does not decide whether the notice is morally correct. The auditor evaluates whether the organization follows its stated practices and the applicable criteria. This distinction matters. A weak notice can be followed perfectly. The report would still say the controls met the criteria.

This note explains the criterion in original words. It does not reproduce official text. It does not provide legal advice. Laws about personal data vary by region and change over time. Readers should seek qualified legal guidance for legal questions.

## Personal Information Defined for This Note

Personal information means information that identifies or can reasonably identify a person. Examples include the following:

- Full name and contact details.
- Email address and phone number.
- Account identifiers and user names.
- Location data and device identifiers.
- Payment details linked to a person.
- Support messages that contain personal details.
- Data that can be linked to a person through other records.

Information that has been truly anonymized may fall outside this scope. Anonymization must be careful. Re-identification can occur when data sets are combined.

The organization should define personal information for its own system. The definition should match its notice and its contracts. See [[16-SOC-2-Scope-and-System-Description]].

> [!important]+ Privacy and confidentiality overlap
>
> Personal information is often designated confidential. Both categories may apply to the same data. Confidentiality asks whether designated information is protected. Privacy asks whether personal information is handled according to the notice. See [[10-Confidentiality-Criterion]].

## The Privacy Life Cycle Diagram

The diagram below shows the stages addressed by the privacy criterion. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Privacy notice defines promises"] --> B["Collection notice and consent"]
  B --> C["Use limited to stated purposes"]
  C --> D["Retention per schedule"]
  D --> E["Disclosure controls"]
  E --> F["Individual rights handling"]
  F --> G["Secure disposal"]
  G --> H["Monitoring and review"]
  H --> A
```

Read the diagram as a loop driven by the notice. The notice sets expectations. Collection must match those expectations. Use must stay within stated purposes. Retention follows a schedule. Disclosure is controlled. Individual rights are honored. Disposal ends the cycle. Monitoring feeds back into the notice and practices.

## Collection and Notice

Collection is the first stage. The organization should tell people what it collects and why. The notice should be clear and accessible.

Notice content commonly includes the categories of information collected, the purposes, the parties with whom data is shared, retention periods, and how to contact the organization. A notice that is vague creates problems during examination.

Consent may be required for certain collection or uses. The organization should record consent when it relies on it. The record should show who consented, when, and to what.

A service organization often acts on customer instructions. It may collect personal data only from its customer, not directly from individuals. In that case the customer may own the notice. The service organization's role should be described clearly.

> [!note]+ Controller and processor roles
>
> In some legal systems, a controller decides why and how personal data is processed. A processor acts on the controller's instructions. These are legal concepts. The SOC 2 report may describe the service organization's role. Readers should not assume the report settles the legal classification.

## Use Limitation

Use limitation means data is used only for the purposes stated. A provider that collects email addresses for account notifications should not use them for unrelated marketing unless the notice allows it.

Purpose changes require care. A new use may need a notice update and fresh consent. The organization should have a process for evaluating new uses.

Internal access should support the purpose. Support staff may view account details to resolve a ticket. They should not browse records out of curiosity. Access logging supports this control.

Analytics on personal data need attention. Aggregated and de-identified data reduces risk. Re-identification controls should be considered.

## Retention

Retention defines how long personal information stays. The period should match the stated purpose. Keeping data longer than needed raises risk.

A retention schedule should list data types and periods. It should include backups and archives. The schedule should be approved and reviewed.

Deletion should be reliable. A record marked deleted must not remain searchable in a secondary index. The disposal procedure should cover all locations.

Legal holds may require keeping data longer. A legal hold process should be documented. See [[10-Confidentiality-Criterion]] for disposal controls.

## Disclosure and Sharing

Disclosure means providing personal information to another party. The notice should describe the categories of recipients.

Common recipients include subservice organizations, payment processors, and support providers. Each recipient should be bound by contract. The contract should limit use and require protection.

Disclosure to authorities may occur. The organization should have a process for reviewing such requests. The process should document the legal basis and the scope of disclosure.

A disclosure log helps. It records what was shared, with whom, when, and why. The auditor may sample this log.

Cross-border transfer may matter. Some laws restrict moving personal data between countries. The report is not a legal clearance. Readers should seek legal advice.

## Individual Rights Handling

Many legal systems give individuals rights over their data. Common rights include access, correction, deletion, and portability. The exact rights depend on law.

The organization should have a process to receive and handle requests. The process should define how identity is verified. It should define response timelines. It should record each request and its outcome.

A service organization acting on customer instructions may forward requests to the customer. The division of work should be clear in the contract.

Request records are evidence. A tracker with dates and outcomes supports operation testing. A request handled late should be recorded as an exception.

## Secure Disposal

Disposal ends the retention period. Personal information should be removed from production, backups, logs, and archives. The method should match the storage medium.

Disposal evidence matters. A log entry or certificate shows the action. The auditor may sample disposal records.

Third-party disposal needs attention. If a vendor holds personal data, the contract should require secure return or destruction at the end of the relationship. See [[04-Subservice-Organizations-CUECs-and-CSOCs]].

## Monitoring and Review

Monitoring checks that privacy practices stay aligned with the notice.

The organization should review the notice on a schedule. It should confirm that actual practices match the text. It should record the review.

Change management should include privacy review. A new feature that collects location data changes the privacy picture. The change record should show that privacy was considered. See [[24-Change-Management-Evidence]].

Incidents involving personal data should be assessed. Notification duties may apply. The incident record should show the assessment. See [[25-Incident-Response-Evidence]].

## How the Auditor Tests Privacy

In a Type 1 engagement, the auditor evaluates design. The auditor reads the privacy notice, the privacy policy, the retention schedule, and the request process. The auditor checks that controls were in place at the stated date.

In a Type 2 engagement, the auditor samples operation. Examples include consent records, disclosure logs, rights request records, retention checks, and disposal logs. The auditor may compare notice statements with observed practice.

The auditor does not certify compliance with privacy law. The report addresses controls against the criteria and the organization's stated practices. See [[20-SOC-2-Limitations]].

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. Its dashboard stores customer contact names and email addresses. Northstar publishes a fictional privacy notice on its website. The notice states that contact data is used only to operate accounts, is kept for 24 months after contract end, and is shared only with its hosting vendor and email vendor.

Northstar selects the privacy category because it makes these promises. It maintains a fictional privacy register called DataMap. DataMap lists each personal data type, its purpose, its retention period, and its recipients.

A fictional portal called RequestDesk handles deletion requests. Each request records identity verification, the date received, the action taken, and the date closed. The privacy lead reviews the queue each month.

A fictional disclosure log records data shared with vendors. Each entry names the recipient and the contract reference.

Harbor Assurance Group, LLP is the fictional auditor. It samples six requests, five disclosure entries, and three disposal records. It finds one request closed after the stated timeline. Northstar records a corrective action. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is selecting privacy without a notice. The notice defines the promises. Without it, the auditor has little to test.

The second mistake is treating privacy as the same as confidentiality. They overlap but are not identical.

The third mistake is assuming a SOC 2 privacy category proves legal compliance. It does not. Legal duties sit outside the report.

The fourth mistake is forgetting backups in deletion requests. Data in backups can persist.

The fifth mistake is vague notices. Broad language makes examination difficult and confuses customers.

The sixth mistake is ignoring change management. New data uses change the privacy picture.

## Relationship to Other Frameworks

NIST SP 800-53 Rev. 5 includes a privacy control family. NIST Cybersecurity Framework 2.0 includes a Govern function that can host privacy oversight. These sources help design a program. They are not official SOC 2 mappings. Readers should seek jurisdiction-specific legal guidance for privacy law questions.

## Limitations

This note explains the criterion in original words. It does not reproduce official text. It does not assert an unverified revision label. It is not legal advice. The fictional example uses invented companies and tools. Readers should confirm requirements from the official source, their auditor, and qualified counsel.

## Summary

The privacy criterion asks whether personal information is handled according to the notice and criteria. The notice defines collection, use, retention, disclosure, and rights practices. Controls include notice review, consent records, purpose limitation, retention schedules, disclosure logs, request handling, and secure disposal. The report evaluates controls, not legal compliance.

## Writing a Clear Privacy Notice

The privacy notice is the anchor of the privacy criterion. A clear notice makes examination possible. A vague notice creates confusion.

Use short sentences. State what is collected. State why. State how long it is kept. State who receives it. State how to contact the organization. State how to make a request.

Avoid broad phrases that hide meaning. "We may share data with partners" is weak. Name the categories of partners. A reader should understand the arrangement.

Keep the notice consistent with contracts. A customer agreement may limit use more tightly than the notice. The stricter promise should be followed.

Review the notice when features change. A new feature that collects location data changes the notice. The change record should show the decision.

Publish the notice where people can find it. A link at signup is useful. A link in the product is useful too.

Retain prior versions. A reviewer may need to know what the notice said during the period. Version history supports this.

The auditor compares the notice with practice. A statement that data is kept for two years should match the retention schedule. A mismatch becomes a finding.

## Handling a Request Step by Step

A fictional request shows the process. Riverbend Retail asks Northstar Analytics, LLC to delete a former employee's contact record.

Step one. The request arrives through a portal. It receives an identifier and a timestamp.

Step two. The privacy lead verifies that the requester is authorized. The verification method is recorded. No personal details beyond role are stored in the log.

Step three. The lead finds the data in the customer database. The search covers production, backups, and logs where applicable.

Step four. The lead confirms whether a legal hold applies. None applies. The decision is recorded.

Step five. The record is deleted from production. Backup copies are marked for expiry. The action has a date.

Step six. The requester receives a confirmation. The response date is recorded.

Step seven. The case is closed. The record includes each step and the outcome.

Harbor Assurance Group, LLP is the fictional auditor. It samples the case. The timeline and the decisions are clear. This example is fictional and for learning only.

## Privacy Program Records

A privacy program produces several useful records.

A data inventory lists personal data types and purposes. A notice version log shows changes. A consent register records permissions. A disclosure log records sharing. A request tracker records individual rights. A retention schedule sets periods. A disposal log records deletion. A training record shows staff awareness.

These records overlap with confidentiality records. That is normal. The two categories address different questions.

A provider should not create privacy records only for the audit. The program should run because the commitments matter. Evidence follows naturally.

## Common Exceptions

Privacy exceptions often involve late responses. A request closed after the stated window is a finding. The cause may be an unclear owner.

Other exceptions involve missing disclosure entries. A vendor may receive data without a log entry. The fix is a procedure change.

A reader should remember that the report does not settle legal duties. Legal questions need qualified advice.

## Purpose Limitation in Detail

Purpose limitation means data is used only for stated reasons. The idea is simple. The practice needs discipline.

A provider should record the purpose for each data type. The data inventory should include this field. A reviewer can then compare actual use with the recorded purpose.

New uses need review. A feature that sends marketing email uses contact data in a new way. The notice may need an update. Consent may need to be refreshed.

Analytics can drift. A query that produces aggregate statistics is usually safe. A query that isolates individuals changes the purpose. Access rules should reflect this.

Sharing with vendors is a use. The disclosure log should record it. A vendor that uses data for its own purposes creates risk. The contract should forbid this.

A provider should train staff on purpose limitation. A support engineer may be asked to export a list. The request should be checked against the purpose.

## Retention Schedules

A retention schedule should be a table. Each row names a data type, a purpose, a period, and an owner.

The period should reflect need. Contact data for an active account may be kept for the account life plus a short window. Data for a closed account may be kept longer for legal reasons. The schedule should explain exceptions.

The schedule should cover backups. A backup cycle may extend the effective retention. The provider should account for this.

The schedule should be approved. A data owner should sign off. A review date should be recorded.

Deletion should follow the schedule automatically where possible. A manual process is more likely to drift.

## Disclosure Controls

A disclosure occurs whenever personal information leaves the provider's control. Vendors are the common case.

Each vendor should be listed with the data it receives. The contract should limit use. The contract should require protection. The contract should require notice of incidents.

A disclosure log should record each sharing event. A periodic export of data to a vendor can be logged once with a date range. A one-time disclosure should have its own entry.

Requests from authorities need a process. The provider should check the legal basis. The scope of disclosure should be limited. The decision should be recorded.

Legal questions should go to counsel. A SOC 2 report does not provide legal clearance.

## Privacy Training and Awareness

Staff who handle personal data need training. The training should explain the notice, the data inventory, and the request process.

Completion should be recorded. A training platform can export results. The export should name the course and the date.

Refresher training should happen on a schedule. Annual training is common. New hires should train during onboarding.

A short quiz can confirm understanding. The result is evidence. A quiz that no one fails may be too easy.

## Controller and Processor Roles in Practice

Many privacy arrangements involve two roles. The controller decides why and how personal data is used. The processor acts on instructions.

A service organization may be a processor for its customers. The customer is the controller. The privacy notice may belong to the customer. The provider's commitments appear in the contract and the system description.

A provider may also be a controller for its own data. Employee records and website analytics are examples. Those activities may sit outside the SOC 2 system boundary.

The distinction matters for the report. A provider that claims privacy commitments it does not own may create confusion. The description should state the role.

Readers should not treat a SOC 2 report as a legal classification. Legal concepts vary by jurisdiction. Seek qualified advice.

## Privacy and Change Management

New features change the privacy picture. A feature that collects device identifiers changes collection. A feature that shares data with a new vendor changes disclosure.

A privacy review should be part of change management. The review should ask three questions. What personal data is involved? Does the notice still match? Are new recipients involved?

The change record should show the review. A simple checklist is enough. The result should be retained with the change ticket.

A provider that skips this step may discover gaps during the examination. A notice that no longer matches practice is a finding.

## Reading a Privacy Report

A customer should ask the following questions. Is privacy in scope? Does the notice match our expectations? Are request records available? Are disclosure controls described? Are exceptions explained?

A provider that acts only on customer instructions may exclude privacy. The description should explain why. The customer should decide whether that is acceptable.

## Final Review Checklist

A reviewer should confirm the following. Privacy is in scope or the exclusion is explained. The notice is current. Collection and use match the notice. Retention is defined. Disclosure controls exist. Request records are available. Exceptions are explained. Legal questions are routed to counsel.

A short memo supports the decision. It also helps when the next report arrives.

## Questions Readers Ask

Is privacy in scope? Check the categories section.

Is the notice current? Check the version date.

Are requests tracked? Ask for a sample record.

Are vendors disclosed? Check the disclosure log.

Are exceptions explained? Read the report.

Does this prove legal compliance? No. Seek legal advice.

Does the report assert a criteria edition from memory? No.

## Privacy and Customer Instructions

A service organization often acts on customer instructions. The customer may own the notice. The provider should follow the instructions and protect the data.

A contract should state the division of duties. It should state who responds to requests. It should state who approves disclosure.

A provider that goes beyond instructions creates risk. A new use may need a new agreement.

## Summary Revisited

The privacy criterion asks whether personal information is handled according to the notice and criteria. The notice defines collection, use, retention, disclosure, and rights practices. Controls include notice review, consent records, purpose limitation, retention schedules, disclosure logs, request handling, and secure disposal.

## More Privacy Questions

Is the notice current? Check the version.

Are consent records kept? Check the register.

Are requests answered on time? Check the tracker.

Are disclosures logged? Check the log.

Is retention defined? Check the schedule.

Is disposal recorded? Check the log.

## Extended FAQ

Is privacy mandatory? No. It is selected when the provider makes commitments about personal information.

Does a privacy notice create duties? Yes. The report evaluates whether practices match the notice.

Can a customer own the notice? Yes. A processor acts on instructions.

Are rights requests part of the report? Yes, when privacy is in scope.

Does the report prove legal compliance? No. Seek legal advice.

Does the report assert a criteria edition? No. Read the basis.

## More on Notice Review

A notice review should compare text with practice. Pick three statements. Find the record that proves each.

A statement about retention should match the schedule. A statement about vendors should match the disclosure log. A statement about requests should match the tracker.

A mismatch should be corrected or explained. A notice that cannot be supported is a weak promise.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-63 Digital Identity Guidelines](https://csrc.nist.gov/publications/detail/sp/800-63/3/final) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
