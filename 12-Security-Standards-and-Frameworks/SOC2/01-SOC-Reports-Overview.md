---
title: SOC Reports Overview
module: Security Standards and Frameworks
category: SOC 2
difficulty: Beginner
tags:
  - soc-2
  - soc-reports
  - assurance
  - service-organizations
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST Cybersecurity Framework 2.0
---

# SOC Reports Overview

> [!info]+ Key idea
>
> A System and Organization Controls (SOC) report is an independent examination of a service organization's controls. A SOC 2 report evaluates controls against the Trust Services Categories. It lets a customer assess a provider without performing its own examination.

> [!warning]+ Verification limitation
>
> The official AICPA article paths used during research returned HTTP 404. I could not verify a specific Trust Services Criteria revision designation or publication year from primary sources. This note explains the criteria in original words. It cites only public AICPA & CIMA material. Treat any revision label as unverified.

## Introduction

A service organization is a company that provides a service to other companies. A cloud hosting provider, a payroll processor, and a software-as-a-service (SaaS) vendor are all service organizations. Their customers need to know whether the provider protects data and keeps services running. The customer could examine the provider itself. That approach is expensive and slow. It also requires deep access to the provider's systems.

A SOC report solves this problem. SOC stands for System and Organization Controls. A SOC report is a written report produced by an independent accounting firm. The firm examines the service organization's controls. It then states what it found. The customer reads the report and decides whether to trust the provider.

The American Institute of Certified Public Accountants (AICPA) developed the SOC reporting framework. The AICPA now operates with the Chartered Institute of Management Accountants (CIMA) under the AICPA & CIMA brand. The AICPA & CIMA publishes the criteria and the reporting standards. A licensed Certified Public Accountant (CPA) firm performs the examination. The service organization pays for the examination. The customer receives the report.

The key value is independence. The provider cannot simply write its own security claims. A third party checks the claims. That third party follows a defined set of criteria. The result carries more weight than a marketing statement.

## Why SOC Reports Exist

Modern businesses depend on outside providers. A company may store customer records with a cloud vendor. It may process payroll with a specialist firm. It may run its customer support through a hosted platform. Each provider holds data or runs processes that the company depends on.

This dependency creates a trust problem. The customer needs assurance. Assurance means a level of confidence backed by evidence. The customer wants answers to practical questions:

- Does the provider control access to customer data?
- Does the provider detect and respond to security events?
- Does the provider keep the service available?
- Does the provider handle data according to promises made in contracts?
- Does the provider monitor its own vendors?

A SOC report answers these questions in a structured way. The report describes the system, the criteria, the controls, and the auditor's opinion. It also describes tests and results. This structure makes different reports comparable.

The framework also protects the provider. A provider that has no report must answer every customer questionnaire from scratch. A single examination can serve many customers. This reduces repeated work for both sides.

> [!note]+ Assurance is not a guarantee
>
> A SOC report gives reasonable assurance, not absolute assurance. The auditor tests evidence and samples. The auditor does not examine every transaction. No report can prove that no breach will ever happen. See [[20-SOC-2-Limitations]].

## The SOC Report Family

The SOC family has three main report types. Each type serves a different purpose. The table below compares them at a high level.

| Report type | Full name | Main focus | Typical audience | Distribution |
|---|---|---|---|---|
| SOC 1 | System and Organization Controls 1 report on controls at a service organization relevant to user entities' internal control over financial reporting | Controls that affect financial statements | Company auditors and finance teams | Restricted |
| SOC 2 | System and Organization Controls 2 report on controls at a service organization relevant to security, availability, processing integrity, confidentiality, and privacy | Trust Services Categories | Customers, security teams, procurement | Restricted |
| SOC 3 | System and Organization Controls 3 Service Organization Trust report | Same criteria as SOC 2, presented as a general-use summary | Public, website visitors | Public |

SOC 1 reports exist because financial auditors need evidence. When a company outsources a financial process, its own auditor must understand the controls at the provider. A SOC 1 report provides that evidence. The report uses criteria from the accounting profession for internal control over financial reporting. It does not focus on security in the broad sense.

SOC 2 reports focus on the Trust Services Criteria (TSC). The TSC cover security, availability, processing integrity, confidentiality, and privacy. Security is the baseline category. The other four are optional categories selected based on the service and customer needs. A SaaS provider may choose security and availability. A healthcare data processor may also choose confidentiality and privacy.

SOC 3 reports use the same underlying criteria as SOC 2. The difference is distribution. A SOC 2 report is restricted. The provider shares it under a non-disclosure agreement. A SOC 3 report is a general-use report. The provider can post it on a public website. SOC 3 content is shorter and less detailed. It does not include the full system description or detailed test results.

> [!important]+ Three reports, two examination types
>
> SOC 2 and SOC 3 can each be issued as a Type 1 or a Type 2 report. Type 1 covers controls at a point in time. Type 2 covers controls over a period. See [[12-SOC-2-Type-I]], [[13-SOC-2-Type-II]], and [[05-SOC-1-SOC-2-and-SOC-3]].

## The Parties Involved

A SOC engagement involves several distinct roles. Clear names matter because the report uses precise terms.

The service organization is the provider being examined. It owns the system and the controls. It prepares the system description. It selects the categories in scope. It collects and provides evidence to the auditor.

The user entity is a customer that uses the service. The user entity relies on the report. It may need to perform its own controls for the arrangement to work. These are called Complementary User Entity Controls (CUECs). A CUEC might be "the customer must review access lists each quarter." If the customer ignores this duty, the provider's controls may not achieve the goal. See [[03-Service-Organizations-and-User-Entities]] and [[04-Subservice-Organizations-CUECs-and-CSOCs]].

A subservice organization is a vendor used by the service organization. A cloud infrastructure provider is a common example. Its controls may affect the provider's system. The report may describe those controls in one of two ways. The "carve-out" method describes them in detail. The "inclusive" method treats them as part of the provider's system. See [[04-Subservice-Organizations-CUECs-and-CSOCs]].

The auditor is an independent CPA firm. The firm plans the work, tests controls, and issues the report. The auditor must remain independent of the provider. Independence protects the credibility of the report.

The report recipient is the person or team that reads the report. This may be a security reviewer, a procurement officer, or an external auditor.

## Types of Engagements

The SOC framework defines two engagement types. The distinction is about time.

A Type 1 examination covers a point in time. The auditor evaluates whether controls are suitably designed. The auditor also checks whether the controls were placed in operation on the stated date. The report answers, "Do the designed controls address the risks, and were they in place on this date?" It does not test how the controls operated over time.

A Type 2 examination covers a period. The period is often three to twelve months. The auditor tests whether controls operated effectively throughout that period. The report answers, "Did the controls work over this interval?" A Type 2 report takes longer and costs more. It also carries more weight with customers.

> [!note]+ Common confusion
>
> A Type 2 report is not automatically "better" in every way. It provides operating evidence that a Type 1 cannot. A new provider may only have a Type 1 because it has not yet accumulated a period of operation. Both types are legitimate.

## The Trust Services Categories at a Glance

The Trust Services Criteria organize the evaluation. The criteria are grouped into the Common Criteria and five categories. The Common Criteria apply to every engagement. The five categories are:

- Security. The system is protected against unauthorized access, use, and modification. This category is required for every SOC 2 report.
- Availability. The system is available for operation and use as promised.
- Processing integrity. System processing is complete, valid, accurate, timely, and authorized.
- Confidentiality. Information designated as confidential is protected as promised.
- Privacy. Personal information is collected, used, retained, disclosed, and disposed of according to the entity's privacy notice and criteria.

Each category contains criteria and points of focus. Points of focus are guidance. They help the auditor interpret a criterion. They are not separate requirements. This note does not reproduce the official text. The categories are explained in original words in [[07-Security-Criterion]] through [[11-Privacy-Criterion]].

## The SOC 2 Examination Flow

The diagram below shows a typical SOC 2 examination from start to finish. The flow is an analytical summary for learning. It does not replicate an official AICPA process chart.

```mermaid
flowchart TD
  A["Service organization defines scope"] --> B["Select Trust Services Categories"]
  B --> C["Perform risk assessment"]
  C --> D["Design and implement controls"]
  D --> E["Operate controls and collect evidence"]
  E --> F["Readiness assessment and gap closure"]
  F --> G["Auditor plans the examination"]
  G --> H["Type 1 design test or Type 2 operating test"]
  H --> I["Auditor issues report and opinion"]
  I --> J["Customer reviews report and CUECs"]
  J --> K["Remediation and continuous monitoring"]
```

Read the flow from left to right. The service organization starts with scope. Scope defines which system and which categories are examined. The risk assessment identifies what could go wrong. Controls are designed to address those risks. The controls must then operate in practice. Evidence is collected during operation. A readiness assessment finds gaps before the auditor arrives. The auditor performs either design tests or operating tests. The result is a written report. The customer then reviews the report and its own duties. Remediation and monitoring close the loop.

Notice that evidence collection starts before the audit. A provider that waits until the audit begins will struggle. Good evidence is a byproduct of normal operations. See [[18-SOC-2-Policy-and-Evidence-Collection]].

## What a SOC Report Contains

A SOC 2 report has several standard parts. Knowing these parts helps a reader navigate the document quickly.

The auditor's opinion is the opening section. The opinion states whether the controls were suitably designed and, for Type 2, whether they operated effectively. The opinion covers the criteria selected in scope.

The system description follows. It explains the service organization's system, boundary, infrastructure, software, people, and processes. It states the examination period or date. It also describes the categories in scope. See [[16-SOC-2-Scope-and-System-Description]].

The Complementary User Entity Controls section lists actions that customers must take. These are CUECs. The report would be misleading if the reader ignored them.

The Complementary Subservice Organization Controls section lists controls at vendors, when the carve-out method is used. These are CSOCs.

The tests of controls and results section appears in a Type 2 report. It lists the auditor's sample testing and the outcome. A Type 1 report does not contain operating test results.

Some reports include supplemental information. This might include a bridge letter between report periods. A bridge letter covers the gap between the end of one report and the start of another.

## Reading a SOC Report in Practice

A reviewer should follow a consistent sequence. First, read the opinion. If the opinion is qualified or adverse, stop and understand why. Second, confirm the report type and the period. A report dated two years ago may not describe the current system. Third, confirm the categories in scope. A report covering only security does not speak to availability or privacy.

Fourth, read the system description and compare it with the service you plan to buy. If your data is processed by a component outside the described boundary, the report may not cover it. Fifth, read the CUECs. Assign each CUEC to an owner in your own organization. Sixth, review the subservice organization treatment. If the provider carved out a critical vendor, ask how that vendor is monitored.

Seventh, review exceptions. A Type 2 report may note that some controls did not operate effectively at all times. An exception does not automatically mean failure. The auditor explains the nature and effect. The reader decides whether the residual risk is acceptable.

> [!tip]+ Practical review habit
>
> Keep a small checklist for every report you review. Record the report type, period, categories, CUECs, subservice approach, and exceptions. This turns a long document into a repeatable decision.

## A Fictional Example

Northstar Analytics, LLC is a fictional company. It runs a hosted analytics platform for small retailers. Northstar's customers upload sales data and view dashboards. The data includes customer names and email addresses.

Northstar decides to pursue a SOC 2 Type 2 report. It selects the security and availability categories. It does not select privacy because its contract states that it processes data only on customer instructions. It treats its cloud infrastructure provider, a fictional company called CloudPeak Hosting, as a carve-out subservice organization. The report lists CSOCs for CloudPeak. It also lists a CUEC requiring each customer to review its own user access list each quarter.

A fictional customer, Riverbend Retail, reviews the report. Riverbend assigns the quarterly access review to its IT manager. It asks Northstar for a bridge letter because six weeks have passed since the report period ended. This example shows how the parts of the report connect in a real decision.

## Common Misconceptions

Several misunderstandings appear often. Clearing them up improves learning.

A SOC 2 report is not a certification. No body awards a "SOC 2 certificate" in the way that ISO certification works. An independent firm issues a report with an opinion. The report is evidence of an examination. See [[05-SOC-1-SOC-2-and-SOC-3]].

A SOC 2 report does not cover every aspect of a company. It covers one defined system and selected categories. A report for a hosting platform does not cover the company's internal human resources system.

A SOC 2 report does not transfer risk away from the customer. The customer still owns its data and its duties. CUECs exist precisely because shared responsibility is real.

A SOC report is not the same as a penetration test. A penetration test attacks systems to find exploitable flaws. A SOC examination evaluates controls and evidence. Both can be useful, but they answer different questions.

## Relationship to Other Frameworks

SOC 2 sits inside a wider security and compliance landscape. The NIST Cybersecurity Framework 2.0 organizes security work into six functions: Govern, Identify, Protect, Detect, Respond, and Recover. Those functions can help a provider organize controls that map to the Trust Services Criteria. The mapping is an analytical aid. It is not an official equivalence.

The Center for Internet Security Controls version 8.1 offers a prioritized set of safeguards. Those safeguards can support the security category. ISO/IEC 27001 describes an information security management system. Its structure can overlap with SOC 2 work. None of these frameworks replaces a SOC 2 examination. They help build the controls that the examination later evaluates. See [[17-SOC-2-Risk-Assessment-and-Control-Design]].

> [!important]+ Copyright and accuracy note
>
> This module explains criteria in original words. It does not reproduce official standard text. AICPA & CIMA public material is cited where available. Specific article paths returned 404 during research, so version and year claims are not asserted.

## Limitations of This Note

This note gives an overview. It cannot substitute for the official standards or for professional advice. An examination always depends on the specific system, scope, and criteria. The fictional example is for learning only. It does not represent any real company. Readers should confirm current requirements with the official AICPA & CIMA site. See [[20-SOC-2-Limitations]] for a deeper discussion.

## Summary

A SOC report is independent assurance about a service organization's controls. SOC 1 addresses financial reporting controls. SOC 2 addresses the Trust Services Categories. SOC 3 presents the same criteria in a public summary. Type 1 covers design at a point in time. Type 2 covers operation over a period. The examination follows a repeatable flow from scope through evidence to opinion. Customers must read the opinion, scope, CUECs, and exceptions with care. The framework is useful, but it has clear boundaries.

## How Reports Are Used in Procurement

A customer rarely buys a service from a report alone. The report is one input among several. Procurement teams use it beside security questionnaires, contract review, and technical tests. Knowing where the report fits prevents over-reliance.

A typical procurement flow begins with a shortlist. The customer sends a request for evidence. The provider may share a SOC 3 report first. The customer reads it for a quick signal. If the service handles sensitive data, the customer asks for the SOC 2 report under a non-disclosure agreement.

The security team then reviews the opinion, the period, and the categories. It compares the system description with the architecture of the service it plans to use. It lists every CUEC and assigns an owner. It checks subservice organizations and asks for their reports when the dependency is important.

Finance and legal teams may read other parts of the package. Finance looks for SOC 1 evidence when the service affects financial reporting. Legal reviews contract terms about data protection and notification. These reviews run in parallel with the security review.

The final decision is a risk decision. A report with no exceptions may still be rejected when the scope is narrow. A report with a minor exception may be accepted when the explanation is clear. This is why a reviewer must read beyond the opinion.

A useful artifact is a report review memo. The memo records the report type, the period, the categories, the exceptions, the CUECs, and the decision. It gives the organization an audit trail for later reviews. When the next report arrives, the reviewer can compare it with the earlier memo. Trends become visible.

A provider can make this process smoother. Publish a short summary page that states the report type, the period, and the categories. Offer a clear path to request the full report. Answer questions about CUECs during onboarding. These steps reduce friction without weakening the evidence.

## Evolution of Service Organization Reporting

SOC reporting grew out of accounting practice. Auditors needed evidence about processes that companies moved outside their own walls. The first reports focused on financial reporting. Over time, technology services became common. Customers began asking about security and availability as well.

The SOC family reflects that expansion. SOC 1 retained the financial focus. SOC 2 added the Trust Services Categories. SOC 3 made a general-use summary available to a wider audience. The family now supports several questions with one consistent structure.

The reporting model also matured. Early engagements emphasized design. Later engagements added operating evidence across a period. This change gave customers stronger information. It also raised the bar for evidence discipline inside service organizations.

The criteria themselves developed over time. This vault does not assert a particular revision label or publication year. Official article paths returned HTTP 404 during research. Readers should check the official AICPA & CIMA site for the current criteria. The report states the basis used for the engagement. That statement is the reliable source.

The growth of cloud services changed the model further. A provider rarely owns every component. Subservice organizations became central to the discussion. Carve-out reporting and CSOCs developed to describe those dependencies honestly.

The trend continues. Customers want more frequent evidence. Some ask for continuous monitoring data beside the annual report. A SOC report remains a formal examination. It does not replace monitoring. It sits inside a broader assurance program.

Understanding this history helps a reader stay skeptical. A report is a mature tool with clear limits. It is not a marketing badge. It is a structured answer to a defined question. The value comes from the quality of that answer and the care of the reader.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Specific article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
