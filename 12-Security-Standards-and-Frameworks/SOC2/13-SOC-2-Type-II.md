---
title: SOC 2 Type II
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - type-2
  - examination
  - operating-effectiveness
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# SOC 2 Type II

> [!info]+ Key idea
>
> A SOC 2 Type II report evaluates whether controls operated effectively over a period. The auditor samples evidence across that period. This operating evidence is what most customers want.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Engagement concepts are explained here in original words.

## Introduction

A Type 1 report says controls were designed well on one date. A customer may still ask, "Did they keep working?" A Type 2 report answers that question.

A Type 2 examination covers a period. Common periods are three, six, or twelve months. The auditor tests whether controls operated effectively during that interval. The result is reported with an opinion and test descriptions.

Type 2 is the most requested report in technology procurement. It costs more and takes longer. It also carries more weight because it includes operating evidence.

This note explains Type 2 in original words. It does not reproduce official standards.

## What Type 2 Covers

Type 2 covers both design and operation. The auditor first checks that controls are suitable. The auditor then tests whether they worked over the period.

The period is stated in the report. It has a start date and an end date. The reader should note both. A report ending twelve months ago may not describe the current system.

Operating effectiveness means the control performed as intended throughout the period. A control that worked most of the time may have exceptions. The auditor evaluates the nature and effect of those exceptions.

The auditor uses sampling. Sampling means examining a subset of items rather than every item. A sample might include ten access reviews or twenty change tickets. The sample must be representative of the period.

> [!important]+ Sampling creates limits
>
> A sample cannot prove that every item was correct. The auditor's conclusion is based on evidence and judgment. See [[20-SOC-2-Limitations]].

## The Type 2 Examination Flow

The diagram below shows a typical Type 2 timeline. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Choose period length"] --> B["Operate controls daily"]
  B --> C["Collect evidence continuously"]
  C --> D["Perform internal monitoring"]
  D --> E["Period ends"]
  E --> F["Auditor selects samples"]
  F --> G["Auditor tests operation"]
  G --> H["Auditor evaluates exceptions"]
  H --> I["Type 2 report issued"]
  I --> J["Next period begins"]
```

Read the timeline from left to right. The organization chooses a period. Controls operate during that period. Evidence is collected as work happens. Internal monitoring finds gaps early. When the period ends, the auditor samples and tests. Exceptions are evaluated. The report is issued. Then the next period begins. Continuous operation is the core idea.

## Choosing the Period

The period length matters. A longer period gives more evidence. It also delays the report.

A three-month period may be enough for a first report. A twelve-month period is common for mature programs. Some customers prefer twelve months because it covers seasonal patterns.

The period should include normal operations. A period dominated by a system migration may not be representative. The organization should plan accordingly.

Changing the period between engagements should be disclosed. A reader may ask why the period shortened.

## Evidence Across the Period

Type 2 evidence must span the period. Evidence from only the final week is weak.

Evidence types include the following:

- Access review records with dates.
- Onboarding and offboarding tickets.
- Change approvals and deployment notes.
- Incident records and post-incident reviews.
- Backup and restore test results.
- Monitoring alerts and responses.
- Vendor review records.
- Risk register review minutes.
- Training completion records.
- Reconciliation and exception logs.

Each record should show when the activity happened. A record without a date cannot support a period test.

Evidence should be complete. A gap of six weeks in monitoring records may create an exception. The auditor will ask why.

> [!note]+ Evidence retention
>
> Retain evidence from the start of the period. Do not wait until the audit begins. See [[22-SOC-2-Evidence-Register]].

Oops, that callout has a typo: `> [!note+]` should be `> [!note]+`. Let me fix that after writing, or just remember. Actually let me fix it now in the same file via edit after write. I'll note it.

Actually I wrote `[!note+]` — need to correct. Let me continue and fix with an edit.

## Sampling and Testing

The auditor selects samples from populations. A population is the full set of items during the period. Examples include all access reviews or all production changes.

The auditor tests each selected item. The test may inspect a document, observe a process, or interview staff. The result is recorded as a workpaper.

Attributes are checked. For a change ticket, the auditor may check approval, testing, and deployment evidence. One missing attribute may be an exception.

The auditor also considers the control frequency. A daily control needs more samples than an annual control. A monthly control may need several samples across the period.

The reader will not see the auditor's workpapers. The report describes the tests and results at a summary level.

## Exceptions and Deviations

An exception is a case where the control did not operate as designed. Exceptions are common. They do not automatically lead to an adverse opinion.

The auditor evaluates severity. A single late access review is different from a control that never ran. The auditor considers the cause, the frequency, and the effect on the criteria.

The report describes notable exceptions. A reader should read that section carefully. An exception with a clear root cause and remediation is less concerning than an unexplained one.

> [!warning]+ Do not hide exceptions
>
> A provider should disclose known issues to the auditor. Concealing evidence damages credibility and can invalidate the report.

## The Auditor's Opinion

The auditor concludes whether controls were suitably designed and operated effectively during the period. The opinion refers to the selected criteria and the system description.

A clean opinion supports both claims. A qualified opinion indicates a limitation or a deficiency. An adverse opinion means the controls did not meet the criteria.

The report includes test results. Each control may be listed with a description and an outcome. This level of detail is the main difference from SOC 3.

The report also lists CUECs and subservice organization treatment. These sections remain important. See [[04-Subservice-Organizations-CUECs-and-CSOCs]].

## Compared With Type 1

The table below is a short comparison. The full comparison is in [[14-Type-I-vs-Type-II-Comparison]].

| Aspect | Type 1 | Type 2 |
|---|---|---|
| Time covered | One date | A defined period |
| Testing | Design and placement | Design, placement, and operation |
| Evidence | Artifacts | Sampled records across the period |
| Exceptions | Few or none described | Described when notable |
| Preparation | Shorter | Requires disciplined operations |
| Customer confidence | Baseline | Stronger |

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It completed a Type 1 report. It now pursues a Type 2 report with a twelve-month period.

Northstar selects security and availability. Each control has an owner. Evidence is collected in a fictional repository called Evault. Access reviews occur each quarter. Changes are approved in a fictional tracker called TrackPoint. Restore tests run each quarter. Vendor reviews happen each year.

Harbor Assurance Group, LLP is the fictional auditor. It selects eight access reviews, twenty change tickets, four restore tests, and two vendor reviews. It finds one change ticket with approval recorded after deployment. The report notes the exception.

Northstar investigates. The cause was an emergency deployment during a fictional outage. The change was reviewed the next day. Northstar updates its emergency procedure to require same-day documentation. The remediation is tracked in TrackPoint.

Riverbend Retail is a fictional customer. It reads the report and accepts the exception because the explanation is clear. It asks for the emergency procedure as supporting detail. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is starting evidence collection at the end of the period. The auditor will find gaps.

The second mistake is treating a Type 2 report as a guarantee. It covers a past period. Future failure remains possible.

The third mistake is assuming a longer period is always better. A period with poor evidence is worse than a shorter clean period.

The fourth mistake is ignoring exception explanations. A reader should evaluate the cause and the fix.

The fifth mistake is omitting a category from scope and claiming coverage elsewhere. Scope controls the opinion.

The sixth mistake is asserting an unverified criteria edition. This vault avoids that claim.

## Relationship to Readiness Work

A Type 2 examination needs disciplined operations. A readiness assessment should confirm that evidence collection works. See [[15-SOC-2-Readiness-Assessment]] and [[28-Type-II-Readiness-Tracker]].

Remediation after findings is covered in [[19-SOC-2-Examination-and-Remediation]]. Evidence handling is covered in [[18-SOC-2-Policy-and-Evidence-Collection]].

## Limitations

This note explains Type 2 in original words. It does not reproduce official standards. It does not assert an unverified revision label. The fictional example uses invented companies and tools. Readers should confirm engagement details from their auditor.

## Summary

A SOC 2 Type 2 report evaluates control operation over a period. The auditor samples evidence and evaluates exceptions. The report includes an opinion and test results. Evidence must span the whole period. Type 2 carries more weight than Type 1 because it shows operation, not just design.

## A Detailed Type 2 Work Program

A provider should run an internal program before the period starts. The program has three phases.

Before the period. Confirm scope and categories. Close Type 1 findings. Set the period length. Configure retention on all evidence sources. Publish procedures. Assign owners. Build the evidence register.

During the period. Perform each recurring activity on schedule. Add records to the register as they are created. Review coverage monthly. Log misses with reasons. Remediate gaps and verify fixes.

After the period. Confirm that every scheduled activity has evidence. Review exceptions and their explanations. Prepare a clean handoff to the auditor.

The program is not the examination. It is preparation. It prevents the scramble that produces weak evidence.

## Sampling in Detail

An auditor defines a population before selecting a sample. A population might be all production changes in the period. The population should be complete. A provider should be able to produce a full list.

The auditor then selects items. Selection may be random or targeted. A targeted selection might focus on high-risk changes.

Each item is tested against attributes. A change ticket might be checked for approval, test evidence, and deployment note. A missing attribute is a deviation.

The auditor evaluates deviations in context. One late review is different from a control that never ran. The cause and the effect matter.

A provider can prepare by performing its own sample checks. A monthly internal check catches gaps early. The record also shows monitoring.

## Period Length Revisited

A three-month period is common for a first report. It produces evidence quickly. It may miss seasonal patterns.

A six-month period balances speed and coverage. It is useful for providers with moderate maturity.

A twelve-month period covers a full cycle. It is common for mature providers. It also shows how the program handles change.

The period should be stated clearly in the report. A customer should check it before relying on the report.

## Evidence Across the Period

Evidence must span the period. A provider should check this before the auditor arrives.

Monthly controls need monthly records. A monthly control with six records in a twelve-month period has a gap. The gap needs an explanation.

Quarterly controls need quarterly records. A missed quarter should be logged with a reason.

Annual controls need at least one record inside the period. The date matters.

A record should name the source system. An export from a tool is clearer than a typed summary.

A record should be attributable. A name or role should appear.

A record should be retained. A short retention setting can destroy evidence mid-period.

A register makes these checks simple. See [[22-SOC-2-Evidence-Register]].

## Exceptions in Type 2 Reports

Exceptions are expected. A report with no exceptions is possible but not required.

A late review is a common exception. The control still operated, but not on schedule. A calendar reminder is a proportionate fix.

A missing approval is more serious. It suggests the control was bypassed. The root cause may be an unclear procedure.

A failed test with no retest is serious. It suggests the issue was never resolved.

A repeated exception signals a systemic problem. The auditor may question the design.

A reader should evaluate the explanation. A clear cause and verified fix reduce concern. An unexplained exception warrants questions.

## Reading Test Results

A Type 2 report lists tests and outcomes. The reader should not skip this section.

Each test should name the control. It should describe the procedure. It should state the result.

A pass means the sampled items met the attributes. It does not prove every item passed.

An exception should include context. The reader should look for the cause and the remediation.

A reader should also compare the test list with the categories in scope. A category with no tests is a gap.

## A Full Type 2 Calendar

A twelve-month engagement can be pictured as a calendar. Each month carries predictable work.

Month one. Confirm scope. Reassess risk. Close design gaps. Configure retention. Open the evidence register.

Months two through eleven. Perform recurring controls. Review evidence coverage monthly. Log any missed activity with a reason. Remediate and verify.

Month four, eight, and twelve. Perform quarterly activities such as access reviews and restore tests.

Month six. Review the risk register. Check vendor reports. Review policies.

Month twelve. Close the period. Confirm completeness. Prepare the handoff package.

After the period. Support the auditor with samples. Review the draft report. Plan remediation.

This calendar is illustrative. A real program should follow its own procedure. The point is that work is distributed. A provider that waits until month twelve will have gaps.

## Governance During the Period

Management should receive a control report each month. The report should show scheduled activities, completed activities, and open gaps.

A short meeting works. The agenda covers exceptions, incidents, and evidence. Decisions are recorded.

A rising number of missed activities is a signal. It may mean the team is overloaded. The sponsor should act.

A control owner who changes role needs a replacement. The register should record the handoff.

These practices support the Common Criteria. They also make the auditor's work easier.

## Questions to Ask About a Type 2 Report

What period does it cover? The answer sets the time boundary.

Which categories are in scope? The answer sets the topic boundary.

Does the system description match the service we use? The answer sets relevance.

Are exceptions described? The answer shows where controls slipped.

Are the explanations clear? The answer shows whether root causes were found.

Are CUECs listed and assigned? The answer shows shared duties.

Are vendors carved out? The answer shows where to look next.

Is a bridge letter available? The answer covers the gap after the period.

## Misconceptions About Type 2

A Type 2 report is not a guarantee. It reports on a past period.

A Type 2 report does not cover the whole company. It covers one system.

A Type 2 report does not remove customer duties. CUECs still apply.

A longer period is not automatically better. Evidence quality matters.

An exception is not automatic failure. Context matters.

A Type 2 report does not assert a criteria edition from memory. The report states its basis.

## How the Period Affects Evidence Design

A shorter period concentrates evidence. A longer period spreads it. The design should match.

For a three-month period, a monthly control needs three records. A quarterly control needs one. The auditor may sample most items. Gaps are hard to hide.

For a twelve-month period, a monthly control needs twelve records. The auditor samples a subset. The provider should still retain all records. A missing record may be selected.

Retention should be configured before the period begins. A thirty-day log setting cannot support a year. This is a common preventable failure.

A provider should test the export process early. A tool that cannot export historical records will cause problems later.

## Management Review of Exceptions

Exceptions should reach management. A monthly report should list them with owners and due dates.

A repeated exception deserves escalation. The sponsor should decide whether the control needs redesign.

A closed exception should show verification. The evidence should be dated after the fix.

A report to the board or owner may be appropriate. It shows oversight of the control program.

## Reading the Opinion Carefully

The opinion refers to the criteria and the system description. A reader should check both.

A qualified opinion may limit scope. It may mention a specific gap. The reader should understand what was excluded from the conclusion.

An adverse opinion means the controls did not meet the criteria. A customer should treat this seriously.

The report may include an emphasis paragraph. It draws attention to a matter without changing the opinion. Read it.

## Extended Questions and Answers

Does a Type 2 report require a Type 1 first? No. It is common but not required.

Can the period be shortened after planning? Yes, but disclose it. A shorter period may weaken confidence.

Can the period include a system migration? Yes, but the description should explain it. The auditor evaluates both states.

Are all controls tested? No. The auditor samples based on risk.

Are exceptions always bad? No. A clear cause and verified fix reduce concern.

Can a customer ask for the auditor's workpapers? Usually not. The report summarizes the tests.

Does a Type 2 report cover future operation? No. It reports on a past period.

Is a bridge letter a new report? No. It is a short statement about a gap.

Does a Type 2 report cover privacy law compliance? No. It evaluates controls against criteria.

Does the report assert a criteria edition from memory? No. Read the report's own statement.

## A Practical Review Memo Template

A customer can record a Type 2 review in a short memo. Include the provider name, the report type, the period, the categories, the opinion, the exceptions, the CUECs, the vendor treatment, the bridge letter status, and the decision. Add the reviewer and the date.

The memo supports later reviews. It also shows a reasoned decision if a problem occurs.

## Summary Revisited

A Type 2 report answers an operating question over a period. It requires evidence across the whole interval. The auditor samples records and evaluates exceptions. The report carries more weight than Type 1 because it shows operation.

## Common Final Questions

What if the system changed mid-period? The description and tests should explain.

What if a control failed once? The exception should be evaluated in context.

What if no incidents occurred? The provider may show drills instead.

What if evidence is missing? The provider should say so. A fabricated record is not acceptable.

## Summary Revisited

A SOC 2 Type 2 report evaluates control operation over a period. The auditor samples evidence and evaluates exceptions. The report includes an opinion and test results. Evidence must span the whole period. Type 2 carries more weight than Type 1 because it shows operation.

## More Type 2 Questions

Is the period stated? Check the report.

Are samples described? Check the test section.

Are exceptions explained? Check the cause and fix.

Are CUECs listed? Check the section.

Are vendors disclosed? Check the treatment.

## Extended FAQ

Can a Type 2 period start before design is fixed? It can, but findings are likely. Close design gaps first.

How many samples will the auditor take? It depends on the control and risk. The report describes the tests.

Are all exceptions reported? Notable ones are described. The auditor evaluates significance.

Can a provider remediate during the period? Yes. The record should show the old and new state.

Does a Type 2 report cover future periods? No.

Is a bridge letter a new report? No.

## More on Period Completeness

A completeness check should compare the tracker with the register. Every scheduled activity should have an entry.

A missing entry needs a reason. A late activity should carry its actual date.

A provider should review the check with management. The review shows oversight.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
