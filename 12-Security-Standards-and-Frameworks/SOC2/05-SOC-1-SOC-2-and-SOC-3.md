---
title: SOC 1, SOC 2, and SOC 3
module: Security Standards and Frameworks
category: SOC 2
difficulty: Beginner
tags:
  - soc-1
  - soc-2
  - soc-3
  - assurance-reports
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# SOC 1, SOC 2, and SOC 3

> [!info]+ Key idea
>
> SOC 1 addresses controls relevant to financial reporting. SOC 2 addresses the Trust Services Categories. SOC 3 presents the same criteria as SOC 2 in a public summary. The three reports share a family but serve different audiences.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Differences between report types are explained here in original words.

## Introduction

The SOC family contains several report types. New learners often treat them as interchangeable. They are not. Each type answers a different question and reaches a different audience.

A SOC 1 report helps a customer's financial auditor. It focuses on controls that affect financial statements. A SOC 2 report helps customers and security teams. It focuses on the Trust Services Categories. A SOC 3 report helps the general public. It gives a short summary of the same criteria used in SOC 2.

Choosing the wrong type wastes money and confuses customers. A SaaS vendor that buys a SOC 1 report cannot use it to answer security questionnaires. A provider that publishes only a SOC 3 report cannot give a customer detailed test results. Understanding the differences is a practical skill.

## The Common Foundation

All SOC reports share a structure. An independent CPA firm performs an examination. The firm follows professional standards. It evaluates controls at a service organization. It issues a written report with an opinion.

All SOC reports also share the two engagement types. A Type 1 examination covers control design at a point in time. A Type 2 examination covers control operation over a period. This distinction applies across the family. A SOC 1 Type 2 report exists, just as a SOC 2 Type 2 report exists.

The service organization prepares a description of its system. The auditor evaluates controls against the applicable criteria. The report states the auditor's conclusion. These common features make the family coherent.

## Detailed Comparison

The table below compares the three report types across several dimensions. It is an analytical summary for learning.

| Dimension | SOC 1 | SOC 2 | SOC 3 |
|---|---|---|---|
| Primary question | Do controls affect user entities' financial reporting? | Do controls meet the Trust Services Categories? | Does the service organization meet the Trust Services Criteria at a high level? |
| Governing basis | Criteria for internal control over financial reporting | Trust Services Criteria | Trust Services Criteria |
| Typical user | Customer financial auditors and finance staff | Customers, security teams, procurement teams | General public, prospective customers |
| Categories | Not applicable in the SOC 2 sense | Security plus selected categories | Same selection as SOC 2 |
| Level of detail | Detailed system description and tests | Detailed system description and tests for Type 2 | General-use summary with limited detail |
| Distribution | Restricted | Restricted | Public |
| Common delivery | Shared under non-disclosure agreement | Shared under non-disclosure agreement | Posted on a website |
| Type 1 available | Yes | Yes | Yes |
| Type 2 available | Yes | Yes | Yes |
| Includes CUECs | Yes | Yes | Generally not detailed |
| Includes detailed test results | Yes, for Type 2 | Yes, for Type 2 | No |
| Use for security due diligence | Poor fit | Strong fit | Limited fit |
| Use for financial statement audit | Strong fit | Poor fit | Poor fit |

Read the table as a decision aid. The governing basis drives everything else. A different basis produces a different audience and a different level of detail.

## SOC 1 in Depth

SOC 1 exists because of financial reporting. When a company outsources a process that affects its financial statements, its own auditor needs evidence. The auditor cannot ignore a process just because a vendor runs it.

Examples of SOC 1 engagements include the following:

- A payroll processor that calculates employee salaries.
- A cloud accounting platform that records transactions.
- A bank that processes customer transactions for a business.
- A claims processor that calculates insurance liabilities.

The report describes controls relevant to financial reporting. It does not provide broad security assurance. A payroll provider may have strong security controls, but a SOC 1 report will not fully describe them. The customer's security team needs a different report.

The audience for SOC 1 is narrow. The customer's external auditor reads it. Finance staff may also read it. Security teams rarely use it.

## SOC 2 in Depth

SOC 2 is the most widely requested report in technology procurement. It addresses the Trust Services Criteria. Security is always in scope. Availability, processing integrity, confidentiality, and privacy are selected when relevant.

A SOC 2 report describes the system and the controls. A Type 2 report also shows test results. This combination gives customers a practical basis for trust.

The report is restricted. Providers usually require a non-disclosure agreement before sharing it. The restriction exists because the report contains detailed system information. That information could help an attacker. See [[20-SOC-2-Limitations]].

A SOC 2 report does not replace a customer's own due diligence. The customer still reviews the scope, exceptions, and CUECs. See [[03-Service-Organizations-and-User-Entities]].

## SOC 3 in Depth

SOC 3 uses the same criteria as SOC 2. The difference is the form of the report. A SOC 3 report is a general-use report. The provider may publish it freely.

A SOC 3 report is shorter. It describes the system at a high level. It states the auditor's opinion. It does not include the detailed test results found in a Type 2 SOC 2 report. It typically does not list CUECs in detail.

SOC 3 is useful for marketing and initial screening. A prospective customer can read it before signing a non-disclosure agreement. It signals that the provider completed an examination. It does not replace the detailed report during serious evaluation.

> [!important]+ Same criteria, different packaging
>
> A SOC 3 report is not a weaker examination in principle. It uses the same criteria. It simply presents less detail to a public audience. The auditor's opinion still matters.

## Engagement Types Across the Family

The Type 1 and Type 2 distinction applies to each report type. The table below shows the combinations.

| Report | Type 1 meaning | Type 2 meaning |
|---|---|---|
| SOC 1 Type 1 | Controls relevant to financial reporting are designed and placed in operation at a date | Controls relevant to financial reporting operated effectively over a period |
| SOC 2 Type 1 | Trust Services controls are designed and placed in operation at a date | Trust Services controls operated effectively over a period |
| SOC 3 Type 1 | General-use opinion on design at a date | General-use opinion on operation over a period |

A new provider may start with a Type 1 report. After several months of operation, it can pursue Type 2. This sequence is common. See [[12-SOC-2-Type-I]], [[13-SOC-2-Type-II]], and [[14-Type-I-vs-Type-II-Comparison]].

## The Report Selection Diagram

The diagram below shows a practical selection path. It is an analytical aid for learning.

```mermaid
flowchart TD
  A["Why is a report needed?"] --> B["Financial statement reliance"]
  A --> C["Security and trust evaluation"]
  A --> D["Public marketing"]
  B --> E["Choose SOC 1"]
  C --> F["Need detailed evidence?"]
  F --> G["Yes: choose SOC 2"]
  F --> H["No: choose SOC 3"]
  D --> H
  G --> I["Type 1 or Type 2"]
  E --> I
  H --> I
```

Read the diagram from the top. The reason for the report drives the choice. Financial reliance leads to SOC 1. Security evaluation leads to SOC 2 when detail is required. Public marketing leads to SOC 3. The final step is the engagement type. Every branch ends with a Type 1 or Type 2 decision.

## A Fictional Example

Northstar Analytics, LLC is a fictional SaaS provider. It sells a dashboard to retailers. Its customers ask for security evidence. Northstar obtains a SOC 2 Type 2 report covering security and availability. It shares that report under a non-disclosure agreement.

Northstar also publishes a SOC 3 report on its website. The SOC 3 report gives a short summary. A prospective customer reads it during early research. Later, the customer requests the SOC 2 report for a detailed review.

Northstar uses a fictional payroll provider called LedgerWorks for its own payroll. LedgerWorks issues a SOC 1 report. Northstar's finance team reads it. The security team does not use it. This example shows how one company may consume all three report types for different purposes.

## What Customers Should Ask

A customer reviewing reports should ask focused questions.

Which report type is this? The title should answer this immediately.

What is the period or date? A stale report may not describe the current service.

Which categories are in scope for a SOC 2 report? Missing categories leave questions unanswered.

Is the opinion unmodified? A qualified opinion needs careful reading.

What exceptions appear in the test results? Exceptions are not always fatal. They need context.

Which CUECs apply to us? Assign each one to an owner.

Which subservice organizations are carved out? Ask for their reports when relevant.

Is there a bridge letter for the gap after the report period? A bridge letter reduces uncertainty.

## Common Mistakes and Misconceptions

The first mistake is asking a vendor for "a SOC" without naming the type. The request is too vague. Specify SOC 2 Type 2 with the categories you need.

The second mistake is treating SOC 3 as sufficient for procurement. It is a summary. Detailed review needs SOC 2.

The third mistake is assuming SOC 1 proves security. It does not. It addresses financial reporting controls.

The fourth mistake is claiming a SOC 2 certificate. The framework issues reports with opinions. It does not issue certificates in the way certification programs do. See [[20-SOC-2-Limitations]].

The fifth mistake is ignoring the period. A Type 2 report covering six months is different from one covering twelve months. Both can be valid. The reader should know which one was issued.

The sixth mistake is asserting an unverified criteria edition. This vault avoids that claim.

## Relationship to Other Frameworks

SOC reports complement other frameworks. NIST SP 800-53 Rev. 5 can help design controls that a SOC 2 examination later tests. NIST Cybersecurity Framework 2.0 can organize the security program. ISO/IEC 27001 can provide a management system structure. None of these replaces a SOC report. They support the control work that the report evaluates.

## Questions Readers Ask About Report Types

Does a SOC 2 report satisfy a financial auditor? Usually not. The financial auditor needs controls relevant to financial reporting. A SOC 1 report addresses that need. A SOC 2 report may support related security questions, but it is not a substitute.

Does a SOC 1 report prove the service is secure? No. It covers controls relevant to financial reporting. Security controls may be described, but the criteria are different. A customer should request SOC 2 for security evidence.

Can a provider issue a SOC 3 report without a SOC 2 engagement? A SOC 3 engagement is its own examination. The provider does not need to hold a separate restricted report. The criteria are shared. The output differs in detail.

Is a Type 2 report always better? It gives operating evidence. That is stronger for most customers. A new provider may only have Type 1. A recent Type 1 may be more relevant than an old Type 2.

Can categories be added after the period starts? Scope is set before fieldwork. A change during the period creates complexity. The provider should decide early and document the decision.

What happens when a customer needs a category the provider excluded? The customer should raise the gap. The provider may add the category in the next engagement. Until then, the report does not support that promise.

How should a provider handle mixed customer needs? Select categories that reflect actual commitments. Do not select a category merely because one customer asked. The auditor will test whatever is in scope.

These questions show why report selection is a governance decision. It belongs with management, not with a sales team. A written decision record protects everyone.

## Limitations

This note explains report types in original words. It does not reproduce official standards. It does not assert an unverified revision label. The fictional organizations are invented. Readers should confirm report details with the official AICPA & CIMA material and with the auditor.

## Summary

SOC 1 serves financial reporting. SOC 2 serves security and trust evaluation. SOC 3 serves public communication. All three can be Type 1 or Type 2. SOC 2 and SOC 3 use the Trust Services Criteria. SOC 1 uses financial reporting criteria. Choose the type based on the question that needs an answer. Always read the period, scope, opinion, and exceptions.

## A Decision Framework for Report Selection

A provider should choose a report by writing down the question it needs to answer. The question drives the type. Several common questions follow.

Does a customer's financial auditor need evidence about a process we run? The answer points to SOC 1. A payroll processor or accounting platform fits this case. The report supports the customer's financial statement work.

Does a customer's security team need evidence about how we protect data? The answer points to SOC 2. A SaaS platform or hosted service fits this case. The report supports security review and procurement.

Do we need a public statement that we completed an examination? The answer points to SOC 3. The report supports marketing and early screening. It does not replace the detailed report.

Do we need both financial and security evidence? A provider may need two reports. One covers the financial process. The other covers the technology service. Trying to make one report serve both purposes usually weakens both.

Once the type is chosen, the engagement type follows. A new system may only support Type 1. A mature system can support Type 2. A customer may require Type 2. The requirement should be confirmed before paying for an engagement.

Category selection comes next for SOC 2 and SOC 3. Read the contracts. Read the privacy notice. List every promise about uptime, accuracy, secrecy, or personal data. Each promise suggests a category. Excluding a promised category creates risk.

The final step is a written decision record. The record states the report type, the engagement type, the categories, and the reason. It gives the auditor a clear starting point. It also protects the provider from later confusion about what was requested.

## Comparing Two Reports Side by Side

A customer often compares reports from two vendors. A structured comparison avoids mistakes.

Start with the basics. Record the report type, the as-of date or period, and the categories. A Type 2 report with twelve months of coverage usually gives more information than a Type 1 report. A report with more categories is not automatically better. Relevance matters more than count.

Next, compare scope. One vendor may include the full application stack. Another may carve out the hosting provider. The second report does not provide less assurance in principle. It shifts where the reader must look.

Next, compare exceptions. A clean report is attractive. A report with one explained exception may be more credible than a report that seems too neat. Read the cause and the remediation. Look for repeated issues.

Next, compare CUECs. A vendor with many CUECs may be asking the customer to do a great deal. The customer should confirm it can meet each one. An unmet CUEC weakens the report's value.

Next, compare the age of the reports. A recent report with a short period may be more useful than an old report with a long period. Ask for a bridge letter when the gap is material.

Finally, document the comparison. A short table is enough. Record the decision and the reasons. If a later incident occurs, the organization can show that it made a reasoned choice.

## Operational Guidance for Each Report Type

### SOC 1 in a Mixed Environment

A technology provider may need SOC 1 even when its main product is software. The trigger is financial reporting. If the service calculates amounts that appear in a customer's financial statements, the customer's auditor may ask for SOC 1 evidence.

A billing platform is a clear example. The platform calculates invoices and records payments. Those numbers feed the customer's revenue accounts. A SOC 1 report describes the controls over those calculations. A SOC 2 report describes the security of the platform. Both can be useful. Neither replaces the other.

The provider should keep the scopes separate. A single system description should not try to cover both purposes. The control sets overlap, but the criteria differ. Mixing them confuses readers and auditors.

A practical approach is two parallel workstreams. The finance team leads SOC 1. The security team leads SOC 2. They share evidence where possible. Access control evidence can support both. Change management evidence can support both. The mapping should be explicit.

### Building a SOC 2 Evidence Package

A SOC 2 evidence package is more than a folder of files. It is a structured response to a defined question.

Start with the report. The report states the opinion, the scope, and the categories. Add a one-page cover note that explains the period and the subservice treatment. Add the CUEC list as a separate document.

If the customer asks for supporting detail, provide it deliberately. A bridge letter may cover the gap after the period. A remediation summary may explain an exception. Do not send raw internal data without review.

The provider should also prepare for questions. Common questions concern scope changes, carve-out vendors, and exceptions. Short written answers avoid confusion. They also create a consistent message for all customers.

The package should be version controlled. A customer that receives two different copies will lose confidence. Keep one canonical set and record who received it.

### Publishing a SOC 3 Summary

A SOC 3 report is public. The provider should treat publication as a communication exercise.

The summary should state what the report covers. It should name the categories without implying extra coverage. It should state the period in plain language. It should avoid a certificate claim.

The website page can include a short explanation of the SOC family. This helps visitors understand the difference between SOC 1, SOC 2, and SOC 3. It also reduces misuse of the report.

The provider should link to the official source for the criteria. This vault does not assert a revision label. The website should not either. State that the engagement used the basis named in the report.

### Maintaining a Report Calendar

Reports age. A provider should maintain a calendar for the full cycle.

Record the start and end of each period. Record the expected issue date. Record the next readiness review. Record the bridge letter date if one is planned.

Set reminders three months before the period ends. This gives time to check evidence coverage. A gap found early can be addressed honestly.

Set a reminder to review the system description. A major change may require a new scope. The calendar should capture the change date.

Customers also benefit from a calendar. A customer can record when each provider's report expires. It can then request the next report on time.

## Report Types and the System Boundary

A report type does not change the need for a clear boundary. Each type covers a defined system. A reader should always check what the system is.

A SOC 1 boundary may follow a financial process. It may include the systems that calculate and record amounts. It may exclude the company's general security tools.

A SOC 2 boundary follows the service that customers buy. It includes the components that deliver and protect that service. It may exclude internal systems with no customer impact.

A SOC 3 boundary should match the related SOC 2 engagement. A provider should not describe a broader system in the public summary than the examination covered.

A mismatch between boundary and promise is a warning. A customer that stores data in an excluded component has no coverage for that data. Ask before signing.

## Common Questions About Distribution

Who may receive a SOC 2 report? The provider decides under its non-disclosure terms. Customers, prospective customers, and their advisers are common recipients.

Can a customer share the report with its auditor? Usually yes, if the auditor is bound by confidentiality. The provider's terms should be checked.

Why is SOC 3 public? It is designed for general use. It contains less detail. It supports communication without exposing sensitive system information.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
