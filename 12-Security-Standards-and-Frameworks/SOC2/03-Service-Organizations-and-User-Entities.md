---
title: Service Organizations and User Entities
module: Security Standards and Frameworks
category: SOC 2
difficulty: Beginner
tags:
  - soc-2
  - service-organization
  - user-entity
  - shared-responsibility
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST Cybersecurity Framework 2.0
---

# Service Organizations and User Entities

> [!info]+ Key idea
>
> A service organization provides a service. A user entity uses that service. A SOC 2 report describes controls at the service organization. It also lists duties that the user entity must perform. Security is shared between both parties.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Roles and responsibilities are explained here in original words.

## Introduction

A SOC 2 examination always involves at least two organizations. The first runs the system. The second uses the system. The report uses formal names for these parties. Understanding the names prevents confusion when reading a report.

A service organization is an entity that provides a service to another entity. The service may be infrastructure, software, data processing, or support. The service organization owns the system that the examination covers. It designs and operates the controls. It prepares the system description. It pays for the examination.

A user entity is an entity that uses the service. The user entity relies on the service for its own operations. It may store data in the system. It may depend on the system to perform a business process. The user entity reads the SOC 2 report to gain confidence in the provider.

The relationship is a service relationship, not a transfer of ownership. The user entity still owns its data. It still owns its risk decisions. The provider owns the system and its controls. Both sides have work to do.

## Why the Distinction Matters

A common error is to assume the report covers everything. It does not. A SOC 2 report covers the service organization's system within a defined boundary. Anything outside that boundary is not covered. The user entity must manage its own side of the arrangement.

The distinction also affects legal and contractual duties. A contract may state that the provider protects data at rest. It may also state that the customer must configure access correctly. If the customer ignores its duty, the provider's protection may not help. An attacker who uses a stolen valid credential may bypass many controls.

The report makes this explicit through Complementary User Entity Controls (CUECs). A CUEC is an action that the user entity must take for the provider's controls to work. CUECs appear in every SOC 2 report that has them. They are not optional suggestions. They are conditions of reliance. See [[04-Subservice-Organizations-CUECs-and-CSOCs]].

> [!important]+ Reliance is conditional
>
> A customer can rely on a SOC 2 report only when it performs the listed CUECs. Ignoring a CUEC breaks the chain of assurance. Assign every CUEC to a named owner.

## The System Boundary

The system boundary defines what the auditor examined. It is described in the system description. The boundary usually includes infrastructure, software, people, and procedures that deliver the service.

A service organization must draw the boundary carefully. A boundary that is too narrow excludes important components. A boundary that is too wide creates controls the organization cannot manage. The right boundary matches the service that customers buy.

Consider a hosted analytics platform. The boundary may include the application servers, the database, the customer-facing portal, and the operations team. It may exclude the provider's internal payroll system. It may also exclude a separate marketing website. Those systems do not affect the service.

The user entity should compare the boundary with the data flows it cares about. If customer data passes through a component outside the boundary, the report does not cover that path. The customer should ask the provider for clarification.

The diagram below shows a simplified relationship. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["User entity"] --> B["Contract and service level agreement"]
  B --> C["Service organization system boundary"]
  C --> D["Application and data stores"]
  C --> E["Operations and support staff"]
  C --> F["Subservice organization"]
  A --> G["CUECs assigned to customer owners"]
  G --> C
  F --> H["CSOCs or carve-out disclosure"]
  C --> I["SOC 2 report"]
  I --> A
```

Read the diagram in layers. The user entity enters through a contract. The contract leads to the provider's system boundary. Inside the boundary sit the application, data stores, and staff. A subservice organization sits nearby and is disclosed. The user entity performs CUECs that support the provider's controls. The auditor issues a report about the system. The user entity then reads that report.

The arrows from the user entity to CUECs and back to the system show shared responsibility. The arrow from the report back to the user entity shows the flow of assurance.

## Responsibilities of the Service Organization

The service organization carries the main burden of the examination. Its duties include the following.

It defines the scope. Scope includes the system boundary and the selected Trust Services Categories. The choice must reflect real services and promises.

It performs a risk assessment. The assessment identifies risks that could affect the selected categories. The provider decides how to respond to each risk.

It designs controls. Controls may be technical, procedural, or managerial. They must address the identified risks.

It operates controls. A control that exists on paper but never runs has no value. Operation produces evidence.

It collects evidence. Evidence may include tickets, logs, approvals, and review records. Evidence must be retained in a form the auditor can inspect.

It prepares the system description. The description must be accurate. It must not omit components that matter to users.

It discloses CUECs and subservice organizations. Honest disclosure protects both the provider and the customer.

It cooperates with the auditor. The auditor needs access to people and records. Delays can extend the examination.

## Responsibilities of the User Entity

The user entity also has duties. These duties are part of normal service ownership.

It reads the report before relying on it. Reviewing the opinion, scope, period, and exceptions is essential.

It assigns CUECs to owners. Each CUEC should have a person, a schedule, and a record of completion.

It configures the service correctly. Strong provider controls cannot compensate for a customer that leaves administrative access open.

It manages its own users. This includes onboarding, offboarding, and periodic access review. See [[23-Access-Review-Evidence]].

It monitors the provider. A report is a snapshot. The customer should track changes in scope or control posture.

It raises concerns. If a promised service level is not met, the customer should follow the escalation path.

It handles personal data lawfully. The provider's privacy or confidentiality controls do not remove the customer's duties.

## Complementary User Entity Controls in Depth

CUECs deserve closer study because they are often overlooked. A CUEC is written in the report as an action expected of the user entity. It may refer to a control that only the customer can perform.

Typical CUECs include the following activities:

- Reviewing user access lists on a defined schedule.
- Notifying the provider promptly when an employee leaves.
- Configuring multi-factor authentication for privileged accounts.
- Keeping backup copies of data when the provider does not offer them.
- Validating the accuracy of data submitted to the service.
- Reviewing reports produced by the service for unusual activity.
- Managing encryption keys when the customer holds them.
- Ensuring that only authorized people receive service credentials.

Each CUEC should be testable. A vague statement such as "the customer should use the service securely" is not useful. A good CUEC names an action and a frequency.

The provider should derive CUECs from risk analysis. If a risk depends on customer behavior, the response belongs with the customer. The provider should not hide behind CUECs. It should still design controls for the part it owns.

The customer should maintain a CUEC register. The register maps each CUEC to an owner and evidence. Evidence might include a review record or a ticket. This turns a report paragraph into managed work. See [[22-SOC-2-Evidence-Register]].

> [!warning]+ Shared responsibility failure mode
>
> Many incidents involve a gap between the two parties. The provider assumed the customer would act. The customer assumed the provider would act. Clear CUECs and named owners close that gap.

## Contract Promises and Criteria Selection

The contract shapes the examination. A provider should not select categories that contradict its contracts. Nor should it omit categories that its contracts promise.

Suppose a contract promises that the service will be available 99.9 percent of the time. That promise is an availability commitment. The provider should include the availability category. If the provider excludes it, the report will not support the promise.

Suppose a contract states that the provider processes personal data only on documented instructions. The provider may decide that the privacy category is not in scope. The decision should be explicit. The system description should explain the reasoning.

Suppose a contract promises accurate invoice calculations. Processing integrity becomes relevant. The auditor will test how the provider prevents and detects processing errors.

A customer should read the report and the contract together. The report may cover a category that the contract does not mention. The contract may promise something the report does not cover. Both observations matter during procurement.

## A Fictional Example

Northstar Analytics, LLC is a fictional SaaS provider. It sells a hosted dashboard to retailers. Riverbend Retail is a fictional customer.

Northstar's system boundary includes the dashboard application, its database, the customer portal, and the operations team. It excludes Northstar's internal accounting system. The SOC 2 report selects security and availability. It lists four CUECs:

- Each customer reviews its user list each quarter.
- Each customer notifies Northstar within one business day of a staff departure.
- Each customer enables multi-factor authentication for its own administrators.
- Each customer validates the sales files it uploads.

Riverbend assigns these CUECs to four owners. The IT manager owns the quarterly review. The human resources lead owns departure notices. The security analyst owns multi-factor settings. The data team owns upload validation. Each owner stores evidence in a shared folder.

CloudPeak Hosting is a fictional subservice organization. It provides the underlying cloud infrastructure. Northstar uses the carve-out method. The report lists CSOCs for CloudPeak. Riverbend asks Northstar how CloudPeak is monitored. This question is normal and appropriate.

## Onboarding a New User Entity

The relationship starts at onboarding. A structured onboarding reduces later failures. The steps below are a practical pattern, not an official requirement.

1. Confirm the contract and the promised service levels.
2. Provide the current SOC 2 report to the customer.
3. Walk the customer through the CUECs.
4. Record a named owner for each CUEC.
5. Set the schedules for customer reviews.
6. Confirm the customer's access configuration.
7. Record how the customer will report incidents.
8. Schedule a first review after three months.

Each step produces a record. Those records become evidence if a later examination asks how the provider supports customers.

## Common Mistakes and Misconceptions

The first mistake is assuming the provider owns the customer's access decisions. It does not. The provider may enforce multi-factor authentication, but the customer must enroll users correctly.

The second mistake is treating CUECs as boilerplate. CUECs should reflect real dependencies. Copying them without thought creates gaps.

The third mistake is reading only the opinion. The opinion is important, but scope and CUECs determine relevance.

The fourth mistake is assuming a report covers a successor system. If the provider migrates to a new platform, the old report may no longer describe the service. A bridge letter or new report is needed.

The fifth mistake is ignoring subservice organizations. A provider may rely on a cloud vendor for critical functions. The treatment of that vendor belongs in the report.

## Relationship to Other Concepts

The service organization and user entity relationship is a form of governance. NIST Cybersecurity Framework 2.0 includes a Govern function. That function covers roles, responsibilities, and oversight. It helps both parties clarify duties. It is not an official mapping to SOC 2.

Third-party risk management also applies. The user entity should treat the provider as a supplier. It should monitor performance and incidents. See [[04-Subservice-Organizations-CUECs-and-CSOCs]] for the next layer of the chain.

## Governance of the Relationship

The provider and customer relationship needs ongoing governance. A report is a static document. The service changes over time. Governance keeps the arrangement aligned with the report.

A good governance structure has three layers. The operational layer handles daily work. This includes onboarding, support, and incident contact. The control layer handles periodic work. This includes access reviews and vendor monitoring. The oversight layer handles decisions. This includes scope changes and risk acceptance.

Each layer should have a named contact on both sides. The customer should know who to call for an incident. The provider should know who to call for a scope question. A contact list that is never updated is a common failure.

A quarterly meeting works well. The agenda can cover service performance, open CUECs, changes, and incidents. Minutes record decisions. The minutes become evidence for both organizations.

Escalation matters. A customer that finds a problem needs a path to a decision maker. The contract should describe the path. The provider should confirm that contacts are current.

When the provider issues a new report, governance resumes. The customer should repeat the review steps. It should compare the new report with the previous one. Changes in scope or exceptions deserve attention.

Governance also supports the Common Criteria. Communication and information are explicit areas. A structured relationship produces natural evidence of both.

## Restricted Distribution and Handling

A SOC 2 report is restricted. The provider usually requires a non-disclosure agreement. Restrictions exist because the report contains detailed system information.

The customer should treat the report as sensitive. Store it in a controlled location. Limit access to people who need it. Do not post it on a public website. Do not attach it to a public ticket.

The customer may need to share parts of the report internally. Security, procurement, and legal teams often need access. Each team should receive the minimum needed. A summary memo can reduce broad distribution.

The provider should label the report clearly. A cover page can state the restriction. A request process can record who received a copy. This protects the provider and shows care.

SOC 3 exists for public communication. A provider that wants a public statement should use SOC 3. Publishing a SOC 2 report by mistake can expose detail that was never meant for public view.

## Limitations

This note explains roles in original words. It does not reproduce official standards. It does not assert an unverified criteria revision. The fictional example uses invented companies and people. Readers should verify engagement details in the actual report and contract. See [[20-SOC-2-Limitations]].

## Summary

A service organization runs the examined system. A user entity consumes the service. The report covers the provider's controls inside a defined boundary. CUECs describe what the customer must do. Shared responsibility is real and must be managed. Contracts drive category selection. A good review reads the opinion, scope, CUECs, and subservice disclosures together.

## Contractual and Operational Scenarios

The division of duties becomes concrete when something goes wrong. Three fictional scenarios show why clear roles matter.

In the first scenario, a customer administrator leaves the company. The provider disables the account within one hour because the customer sent a departure notice. The customer had agreed to notify the provider within one business day. No access gap occurred. The CUEC worked because the customer assigned an owner and acted.

In the second scenario, the same customer forgets to send the notice. The account stays active for three weeks. Logs show no misuse, but the gap is real. The provider's offboarding control could not fire without input. During review, the customer accepts the finding and assigns the duty to its human resources lead. The CUEC was correctly written. It was simply not performed.

In the third scenario, the provider changes its platform. The new platform requires customers to configure their own multi-factor settings. The old report described a provider-controlled setting. The customer assumed the old arrangement continued. The gap appears during the next review. The provider should have explained the change and updated CUECs.

These scenarios show a pattern. A control that spans two organizations needs two owners. One owner inside the provider and one inside the customer. A single owner creates a gap.

A contract can reduce ambiguity. It can name the notice window, the escalation path, and the evidence each party keeps. It can state who owns encryption keys. It can state who tests restoration. Clear language helps both the auditor and the customer.

The system description should reflect the contract. A mismatch between the two is a warning sign. The customer should raise it before signing. The provider should correct the description before the next examination.

## Building a CUEC Register

A CUEC register turns report paragraphs into managed work. The customer owns the register. The provider can help by supplying a clear list at onboarding.

A useful register has the following columns:

- CUEC identifier.
- Source report and section.
- Action required.
- Frequency.
- Customer owner.
- Evidence expected.
- Evidence location.
- Next due date.
- Status.
- Notes.

Each row should be specific. "Review access each quarter" is actionable. "Use the service responsibly" is not. If a CUEC is vague, the customer should ask the provider to clarify it.

The register should be reviewed on the same rhythm as the CUEC frequency. A quarterly CUEC needs a quarterly review. The review should confirm that evidence exists, not merely that a task was scheduled.

The customer's own auditors may read the register. It shows that the customer understood its duties. That matters when the customer uses the provider's report as evidence for its own controls.

Provider-side tracking also helps. A provider can record which customers acknowledged each CUEC during onboarding. The acknowledgment is not proof of performance. It shows that communication occurred.

Over time, the register reveals patterns. Several customers may struggle with the same CUEC. That is a signal for the provider. The control may be too hard to perform. The provider can offer a tool or a clearer procedure.

## Shared Responsibility in Practice

Shared responsibility is easy to state and hard to manage. The following habits make it work.

Write responsibilities into role descriptions. A customer should not rely on memory. The person who owns a CUEC should see it in their duties.

Use a single source of truth for contacts. Both organizations should know who to call. A stale contact list causes delays during incidents.

Review the arrangement after a personnel change. A new manager may not know the agreed duties. Re-onboarding the relationship is as important as onboarding a user.

Record exceptions to the arrangement. If a customer cannot perform a CUEC, say so. Agree on an alternative control. Document the decision.

Test the escalation path occasionally. A fictional drill can confirm that the right person responds. A response that works on paper may fail in practice.

Keep the contract and the report together. A reviewer should be able to see both. A promise in one place and a caveat in the other creates confusion.

## Other Reports in the Family

A user entity may encounter other SOC reports. A SOC 1 report addresses financial reporting controls. A SOC 3 report gives a public summary. A service organization may hold several reports for different services.

The user entity should request the report that matches the service it buys. A report for a different product is not useful. The system description names the service.

A user entity may also ask for a bridge letter. This covers the period after the report ended. It is not a new report. It is a short statement about changes known to the auditor.

## Final Review Checklist

Before relying on a report, a user entity should confirm the following items. The list is practical, not official.

The report is the type the customer requested. The period or as-of date is current enough. The categories match the promises that matter. The system description matches the service being bought. CUECs have named owners. Subservice disclosures are understood. Exceptions have explanations. Any bridge letter is current.

A short memo recording these checks is useful. It shows that the decision was reasoned. It also helps when the next report arrives.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
