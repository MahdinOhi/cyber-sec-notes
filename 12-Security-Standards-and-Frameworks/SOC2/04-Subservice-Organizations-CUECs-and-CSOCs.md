---
title: Subservice Organizations, CUECs, and CSOCs
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - subservice-organization
  - cuec
  - csoc
  - third-party-risk
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# Subservice Organizations, CUECs, and CSOCs

> [!info]+ Key idea
>
> A subservice organization is a vendor used by the service organization. Complementary user entity controls are duties of customers. Complementary subservice organization controls are duties of vendors. All three shape what a SOC 2 report does and does not cover.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. The treatment of vendors and shared duties is explained in original words.

## Introduction

A service organization rarely runs every component itself. It may rent computing infrastructure from a cloud provider. It may use a specialist firm to send email. It may use a payment processor to collect fees. These outside providers are part of the service delivery chain.

In SOC 2 terms, an outside provider used by the service organization is a subservice organization. Its controls can affect the system under examination. The report must address that fact. The way the report addresses it is called the treatment method.

Two other terms describe duties that sit outside the service organization's direct control. Complementary User Entity Controls (CUECs) are actions expected of customers. Complementary Subservice Organization Controls (CSOCs) are actions expected of vendors. Both appear in reports because the service organization's controls may depend on them.

This note explains the three concepts together. They are often confused. Separating them makes report review much clearer.

## Subservice Organizations Defined

A subservice organization provides a service that the service organization uses to deliver its own service. The relationship is a chain. The customer relies on the service organization. The service organization relies on the subservice organization.

Common examples include the following:

- Cloud infrastructure providers that host servers and databases.
- Email delivery providers that send notifications.
- Identity providers that handle login.
- Backup vendors that store copies of data.
- Monitoring providers that collect logs and alerts.
- Payment processors that handle billing.
- Support desk platforms that track tickets.

A subservice organization may be in scope only for part of the system. The service organization decides which functions depend on it. The report should describe the relationship clearly.

The chain matters because risk travels along it. If the cloud provider has an outage, the service may go down. If the email provider is compromised, notifications may leak. The auditor must understand these dependencies.

## Treatment Methods

The report can treat a subservice organization in one of two ways. The choice is called the treatment method.

The inclusive method treats the subservice organization's controls as part of the service organization's system. The report describes those controls as if they belong to the system under examination. The auditor may test them directly. This method works when the service organization can obtain enough evidence from the vendor.

The carve-out method excludes the subservice organization's controls from the system description. The report instead lists CSOCs. These are controls at the vendor that the service organization relies on. The auditor does not test those controls in this engagement. The reader must look elsewhere for assurance about them.

The two methods differ in evidence and reliance. The table below compares them.

| Aspect | Inclusive method | Carve-out method |
|---|---|---|
| System description | Includes vendor controls as part of the system | Excludes vendor controls from the system |
| Auditor testing | May test selected vendor controls | Does not test vendor controls |
| Report content | Describes control design and operation within the system | Lists CSOCs that the vendor should perform |
| Evidence need | High, because vendor evidence must be obtained | Lower for the service organization's auditor |
| Dependence on vendor report | Lower | Higher, because readers may seek the vendor's own report |
| Best fit | Close vendor with accessible evidence | Large vendor with its own SOC report |
| Risk to reader | Lower direct visibility gap | Higher visibility gap if vendor is not monitored |

Neither method is universally correct. The right choice depends on the relationship. A deeply integrated vendor may fit the inclusive method. A large cloud provider with its own report usually fits the carve-out method.

> [!important]+ Carve-out is not an exclusion of risk
>
> Carving out a vendor does not remove the dependency. It changes how the report describes it. The service organization still needs a process to monitor that vendor. See [[15-SOC-2-Readiness-Assessment]].

## CUECs and CSOCs Compared

CUECs and CSOCs are similar in form but different in owner. Both describe controls performed by another party. Both are conditions for the service organization's controls to work.

The table below compares them directly.

| Aspect | CUEC | CSOC |
|---|---|---|
| Full name | Complementary User Entity Control | Complementary Subservice Organization Control |
| Who performs it | The customer, also called the user entity | The vendor, also called the subservice organization |
| Where it appears | In the service organization's report | In the service organization's report when carve-out is used |
| Typical example | Customer reviews its user access list quarterly | Vendor restricts physical access to its data center |
| Who relies on it | The service organization relies on the customer | The service organization relies on the vendor |
| Reader action | Assign an owner and track completion | Ask for the vendor's own report or evidence |
| Effect if ignored | Provider controls may not achieve their goal | Provider controls may not achieve their goal |

Both concepts exist because control objectives can span organizations. A SOC 2 report would be misleading if it ignored these dependencies. Listing them makes the boundary honest.

## How CUECs Arise

CUECs arise during risk assessment. The service organization asks what must be true for its controls to work. Some answers point to customer behavior.

A provider may enforce strong authentication on its own portal. The customer must still choose strong credentials and protect them. A provider may log all administrative actions. The customer must still review those logs. A provider may offer encrypted backup storage. The customer must still decide what to back up and test restoration.

Each dependency becomes a candidate CUEC. The provider writes it as a clear action. A good CUEC includes an action, a frequency, and a responsible role. A poor CUEC is vague.

The provider should validate CUECs with real customers. A CUEC that no customer can perform is useless. A CUEC that duplicates the provider's own control is noise.

## How CSOCs Arise

CSOCs arise when the service organization carves out a vendor. The auditor asks which vendor controls support the service. The service organization lists them.

A cloud provider may be relied on for physical security of data centers. It may be relied on for hypervisor isolation. It may be relied on for network segmentation. Each of these becomes a CSOC.

The report lists CSOCs so that readers understand the dependency. The reader can then seek separate assurance, such as the vendor's own SOC report. This is a common practice in procurement. A customer may ask for both the provider's report and the cloud vendor's report.

## The Dependency Chain Diagram

The diagram below shows how assurance flows through the chain. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Customer user entity"] --> B["Service organization"]
  B --> C["Subservice organization"]
  A --> D["CUEC performed by customer"]
  D --> B
  C --> E["CSOC performed by vendor"]
  E --> B
  B --> F["SOC 2 report"]
  F --> A
  C --> G["Vendor own SOC report"]
  G --> A
```

Read the diagram as a triangle of reliance. The customer uses the service organization. The service organization uses the vendor. The customer performs a CUEC that supports the provider. The vendor performs a CSOC that supports the provider. The provider issues a report to the customer. The vendor may issue its own report directly to the customer. That second report fills the gap created by carve-out.

The diagram shows why a single report is rarely the whole story. Assurance is layered. A careful reader follows each layer.

## Due Diligence on Subservice Organizations

The service organization should manage its vendors before the audit. Vendor management is a normal business process. It becomes evidence when done consistently.

A practical vendor process includes these steps:

1. Identify each vendor that affects the system in scope.
2. Classify the vendor by the service it provides and the data it touches.
3. Review the vendor's own assurance report or equivalent evidence.
4. Check the report period and the categories in scope.
5. Read the vendor's exceptions and CUECs.
6. Negotiate contract terms for security and notification.
7. Monitor the vendor during the relationship.
8. Reassess at a defined frequency, such as once a year.

Each step produces a record. A register of vendors with review dates is useful evidence. See [[22-SOC-2-Evidence-Register]].

> [!note]+ Report age matters
>
> A vendor report covering a period that ended eighteen months ago may not describe the current vendor environment. Ask for a bridge letter or a newer report.

## Monitoring the Vendor Relationship

A signed contract is not enough. The service organization should monitor the vendor continuously.

Monitoring may include the following activities:

- Reviewing uptime and incident reports.
- Tracking security advisories from the vendor.
- Reviewing the vendor's status page during incidents.
- Confirming that subcontractors are controlled.
- Checking that data is returned or destroyed at contract end.
- Re-reading new assurance reports when issued.

Monitoring records help two audiences. The auditor sees that the service organization manages dependencies. The customer sees that carve-out does not mean neglect.

## A Fictional Example

Northstar Analytics, LLC is a fictional SaaS provider. It runs a dashboard for retailers. CloudPeak Hosting is a fictional cloud provider. PayStream Billing is a fictional billing vendor.

Northstar identifies CloudPeak as a subservice organization in the system boundary. CloudPeak hosts servers and databases. Northstar uses the carve-out method. The report lists CSOCs for CloudPeak, including physical access control and hypervisor isolation. Northstar maintains a vendor register with an annual review of CloudPeak's own report.

PayStream processes credit card fees. Northstar decides that PayStream sits outside the system boundary because Northstar's dashboard does not depend on it for service delivery. The contract with customers mentions billing separately. The system description explains this choice.

Riverbend Retail is a fictional customer. It reads Northstar's report and notes the carve-out. It asks for CloudPeak's report and receives it. Riverbend also records its own CUECs from Northstar's report. This example shows how the three concepts interact in practice.

## Selecting the Treatment Method

The choice between inclusive and carve-out should be deliberate. The following questions help.

Does the service organization have access to vendor evidence? If yes, the inclusive method may be practical. If no, carve-out is more realistic.

Does the vendor already publish its own report? If yes, carve-out lets readers use that report. If no, inclusive treatment may give more assurance.

Is the vendor deeply integrated into the service? Deep integration favors inclusive treatment. A simple external service favors carve-out.

Will the auditor test vendor controls directly? This depends on engagement planning. The service organization should agree the approach with the auditor early.

Changing the method between periods is possible. The change should be disclosed and explained. A reader should notice such a change and ask why.

## Common Mistakes and Misconceptions

The first mistake is treating carve-out as "not our problem." It is only a reporting treatment. The dependency remains.

The second mistake is listing CSOCs for a vendor whose controls were actually tested. That creates confusion. The report must match the method used.

The third mistake is vague CUECs. "Customer should use care" is not actionable. Write specific duties.

The fourth mistake is forgetting subcontractors. A vendor may use another vendor. The chain can extend further. The service organization should understand the chain at least one level down.

The fifth mistake is assuming the customer will read the subservice disclosures. Many customers do not. The provider should explain them during onboarding.

The sixth mistake is asserting an unverified criteria revision. This vault avoids that claim. See [[20-SOC-2-Limitations]].

## Relationship to Other Frameworks

NIST SP 800-53 Rev. 5 includes a family for supply chain protection. NIST Cybersecurity Framework 2.0 includes a Govern function that covers supplier risk. These sources can help design a vendor management program. They are not official SOC 2 mappings. The SOC 2 report still follows its own criteria and reporting rules.

## Contract Terms That Support the Arrangement

A contract does not create audit evidence by itself. It does shape the relationship that produces evidence. Several terms matter for a subservice arrangement.

The scope of service should be clear. It should state which functions the vendor performs. It should state which data the vendor touches. Ambiguity here makes treatment decisions difficult.

Security obligations should be explicit. The contract can require encryption, access control, and logging. It can require notice of a significant incident within a stated window. It can require annual assurance evidence.

Audit rights matter. The provider may need the right to request evidence from the vendor. The vendor may prefer to share its own report. Both approaches work when expectations are clear.

Subcontractor rules deserve attention. The vendor may use another party. The contract can require notice of new subcontractors. It can require equivalent protection.

Termination and return of data should be defined. The provider needs to know how data comes back and how copies are destroyed. A disposal record supports confidentiality and privacy.

Service levels should match the provider's own promises. If the provider promises high availability to customers, the vendor should offer a comparable commitment. A mismatch creates unmanaged risk.

The provider should keep a contract register. It should list each vendor, the key terms, the renewal date, and the review owner. A renewal is a natural time to reassess the arrangement.

## Common Treatment Mistakes

Several mistakes appear often in reporting.

The first is choosing carve-out because it is easier. Ease is not a reason. The method should follow the nature of the relationship and the evidence available.

The second is listing CSOCs that no one monitors. A CSOC is a dependency, not a solved problem. The provider should know how each CSOC is assured.

The third is omitting a vendor entirely. A vendor that handles customer data should appear somewhere in the discussion. Silence is worse than a clear carve-out.

The fourth is mixing CUECs and CSOCs. They have different owners. A report that blurs them confuses readers.

The fifth is failing to update after a vendor change. A new vendor may change the treatment method. The system description should follow.

## Limitations

This note explains roles and methods in original words. It does not reproduce official standards. It does not assert an unverified revision label. The fictional companies are invented. Readers should confirm treatment methods in the actual report and discuss questions with the auditor.

## Summary

A subservice organization is a vendor used by the provider. The report treats it with either the inclusive or the carve-out method. CUECs are duties of customers. CSOCs are duties of vendors. Both arise because control objectives span organizations. Vendor due diligence and monitoring turn a contractual relationship into evidence. A careful reader follows the whole dependency chain.

## Reviewing a Vendor Assurance Report

A vendor report is only useful when the reader checks it. A provider that carves out a cloud vendor should review that vendor's report each year. The review follows a short checklist.

First, confirm the report type and the period. A SOC 2 Type 2 report covering twelve months is stronger than a short summary. A stale report leaves a gap. Ask for a bridge letter when the gap matters.

Second, confirm the categories in scope. A hosting vendor should usually cover security and availability. A vendor that stores personal data may also cover confidentiality or privacy. A missing category is not automatically a problem. It should match the service the provider uses.

Third, read the subservice disclosures. The vendor may have carved out its own vendors. The chain can extend further. A provider should understand at least one level down.

Fourth, read the exceptions. An exception with a clear cause and fix is different from a repeated failure. Note any exception that affects the service the provider buys.

Fifth, read the CUECs. The provider may be the vendor's customer. Those CUECs become duties that the provider must perform. They should be assigned to owners.

Sixth, record the review. A short memo with a date and a conclusion is enough. The memo becomes evidence of vendor oversight. The auditor may sample it.

Seventh, track the next review date. A calendar entry prevents drift. Annual reviews are easy to forget because they happen rarely.

## Mapping a Dependency Chain

A dependency map shows how services rely on one another. It is a practical tool for scope work and vendor management.

Start with the examined system. List every outside service it needs to deliver the promised service. Include infrastructure, identity, email, monitoring, billing, and support. Exclude services that do not affect the system.

For each outside service, record the following:

- Vendor name and service provided.
- Data or function involved.
- Treatment method in the report.
- Report type and period, if available.
- Contract owner.
- Review date.
- Criticality, high or low.

Criticality helps prioritize. A vendor that hosts production data is high. A vendor that sends marketing email may be low. High criticality vendors need deeper review and more frequent monitoring.

The map also reveals concentration risk. Several services may depend on one cloud provider. An outage at that provider affects all of them. The provider should document how it handles that risk.

The map should be updated when vendors change. A new vendor may introduce a new CSOC. A retired vendor should be removed with a date. Version control helps the auditor see the history.

A simple spreadsheet is enough. The tool is less important than completeness. A provider that cannot list its vendors will struggle during fieldwork.

## Questions to Ask About Subservice Organizations

A customer should ask direct questions when a report uses carve-out. The answers reveal whether the dependency is managed.

Which vendors are carved out? The report should list them. A missing vendor may sit outside the boundary. Ask why.

What does each vendor do? A hosting vendor and a billing vendor carry different risk. Understanding the function helps assess importance.

Does the vendor publish its own report? A current report is useful. Ask for the type, period, and categories.

How does the provider monitor the vendor? A review record is evidence. A contract alone is not.

Are CSOCs assigned to owners? The provider should know who is responsible for each stated CSOC. An unowned CSOC is a weak point.

Has the vendor changed recently? A new vendor may not have been reviewed. A change should trigger reassessment.

What happens if the vendor fails? A fallback plan reduces impact. Ask whether one exists and when it was tested.

## The Chain in a Type 1 and Type 2 Report

The treatment method does not depend on the engagement type. Both Type 1 and Type 2 reports can use carve-out. Both can use the inclusive method.

In a Type 1 engagement, the auditor checks whether the vendor relationship is described. The auditor does not test operation across a period. CSOC disclosure still matters.

In a Type 2 engagement, the auditor checks whether the provider monitored the vendor during the period. A vendor review record is evidence. Its date must fall inside the period.

A provider that changes method between periods should explain the change. A reader may otherwise assume the vendor changed. Clarity protects comparability.

## Final Review Checklist

A reader should finish a dependency review with a short list of answers. Which vendors are in the chain? Which are carved out? Which CSOCs are stated? Does each vendor have a current report? Are CUECs assigned? Are exceptions explained? Are changes since the period known?

A memo with these answers is useful. It gives a baseline for the next report. It also shows that the customer did not treat carve-out as a dismissal of risk.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
