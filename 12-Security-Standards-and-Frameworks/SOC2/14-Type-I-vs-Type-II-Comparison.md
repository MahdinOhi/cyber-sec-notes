---
title: Type I versus Type II Comparison
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - type-1
  - type-2
  - comparison
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# Type I versus Type II Comparison

> [!info]+ Key idea
>
> Type 1 reports on design at one date. Type 2 reports on operation over a period. The choice affects cost, timeline, evidence, and the confidence a reader can place in the report.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. The comparison is written in original words.

## Introduction

People often ask which type is better. The honest answer depends on the question. If the question is "were controls designed properly," Type 1 answers it. If the question is "did controls keep working," Type 2 answers it.

This note compares the two engagement types across many dimensions. It also explains how to choose. The goal is a practical decision, not a claim that one type is universally superior.

Both types use the same Trust Services Criteria. Both cover a defined system. Both produce a report with an auditor's opinion. The difference is time and testing depth.

## The Core Difference

Type 1 is a point-in-time examination. The auditor evaluates design and confirms placement in operation at a specific date.

Type 2 is a period examination. The auditor evaluates design and tests operation across a defined interval.

A useful analogy is a smoke alarm. Type 1 asks whether the alarm was installed and wired correctly on inspection day. Type 2 asks whether it sounded correctly every time it was tested over six months. Both checks are useful. Only the second shows sustained behavior.

> [!note]+ Time is the key variable
>
> Everything else follows from this difference. Evidence, cost, timeline, sample size, and reader confidence all change when the examination moves from a date to a period.

## Detailed Comparison Table

The table below is the central reference. It compares the two types across twelve dimensions.

| Dimension | Type 1 | Type 2 |
|---|---|---|
| Time basis | Single as-of date | Defined period, commonly three to twelve months |
| Primary question | Are controls suitably designed and placed in operation? | Did controls operate effectively during the period? |
| Design evaluation | Yes | Yes |
| Placement in operation | Yes, at the as-of date | Yes, at or before the period |
| Operating effectiveness testing | No | Yes, through sampling |
| Evidence type | Policies, procedures, configurations, role assignments | Sampled records of actual operation across the period |
| Evidence volume | Moderate | High and continuous |
| Sampling | Limited to design artifacts and placement proof | Samples from populations across the period |
| Exceptions in report | Uncommon, focused on design gaps | Described when notable, with evaluation |
| Report detail | System description and design opinion | System description, opinion, and test results |
| Typical timeline | Shorter, often weeks | Longer, at least the chosen period |
| Typical cost | Lower | Higher |
| Customer confidence | Baseline assurance | Stronger assurance about operation |
| Best fit | New systems, first engagement, urgent need | Mature systems, customer demand, procurement review |
| Risk of stale content | Higher over time | Lower at issue, but still date-bound |
| Common follow-up | Move to Type 2 after operating history | Repeat annually with a new period |

Read the table column by column. The Type 1 column describes a design-focused engagement. The Type 2 column describes an operation-focused engagement. Neither column is a "lite" version of the other.

## What the Opinion Does Not Say

Neither type guarantees security. Neither type proves that no incident occurred. Neither type removes customer duties.

A Type 1 opinion says design was suitable at a date. It does not say the control ran every day. A Type 2 opinion says controls operated effectively during a past period. It does not promise future operation.

Both opinions depend on scope. A control outside the system boundary is not covered. Both depend on the criteria selected. A category not in scope is not evaluated. See [[20-SOC-2-Limitations]].

## The Decision Diagram

The diagram below shows a practical decision path. It is an analytical aid for learning.

```mermaid
flowchart TD
  A["Does a customer require Type 2?"] --> B["Yes: plan Type 2"]
  A --> C["No"]
  C --> D["Has the system operated long enough?"]
  D --> E["No: choose Type 1"]
  E --> F["Operate controls and collect evidence"]
  F --> B
  D --> G["Yes"]
  G --> H["Is evidence available across the period?"]
  H --> I["No: remediate evidence gaps first"]
  I --> B
  H --> B
```

Read the diagram from the top. A customer requirement settles the question quickly. Without one, check operating history. A new system starts with Type 1. After evidence accumulates, move to Type 2. If history exists but evidence is weak, fix evidence collection first.

## Cost and Timeline Considerations

Type 1 costs less because the auditor performs fewer procedures. The organization still needs preparation. Scope, risk assessment, and control documentation take time.

Type 2 costs more because the auditor samples across a period. The organization also spends more on evidence management. The period itself sets a floor on the timeline. A twelve-month period cannot produce a report in three months.

A common path is Type 1 followed by Type 2. The Type 1 work creates the design foundation. The operating period then produces the evidence. This path is common for new providers. See [[12-SOC-2-Type-I]] and [[13-SOC-2-Type-II]].

## Evidence Discipline

Evidence discipline is the main operational difference. Type 1 needs artifacts. Type 2 needs a history of artifacts.

A Type 2 provider should collect evidence as work happens. This includes tickets, approvals, review records, and test results. Each record should have a date and an owner. A central register helps. See [[22-SOC-2-Evidence-Register]].

Evidence gaps are hard to repair. An auditor cannot invent a record that was never created. A provider that discovers gaps should disclose them. A clean explanation is better than a missing record.

> [!warning]+ Do not backdate records
>
> Creating records after the fact and dating them earlier is dishonest. It destroys credibility. Record the actual date and explain the gap.

## Reader Perspective

A customer reads the two reports differently.

With Type 1, the customer checks the as-of date. The customer asks whether the design covers the risks that matter. The customer also reads CUECs and subservice disclosures.

With Type 2, the customer does all of the above plus exception review. The customer checks the period. The customer looks for repeated exceptions. A single exception with a clear fix is different from a pattern.

A customer may accept Type 1 for a small vendor. A customer with strict procurement rules may require Type 2. The requirement usually comes from the customer's own risk policy.

## A Fictional Comparison

Northstar Analytics, LLC is a fictional SaaS provider. It completed a Type 1 report when it was eight months old. The as-of date was a specific day. The report described security and availability controls. It listed CUECs and carved out a fictional cloud vendor.

Twelve months later, Northstar completed a Type 2 report. The period covered twelve months. The auditor sampled access reviews, change tickets, restore tests, and vendor reviews. One exception involved an emergency change documented late. The report described the exception and the remediation.

Riverbend Retail is a fictional customer. It accepted the Type 1 report as an early baseline. It required the Type 2 report before signing a larger contract. The exception did not block the decision because the explanation was clear. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is calling Type 1 a "SOC 2 lite." It is a distinct engagement type.

The second mistake is assuming Type 2 covers a longer list of categories. Category selection is independent of type.

The third mistake is treating a Type 2 report as current after the period ends. A bridge letter may be needed.

The fourth mistake is comparing reports only by opinion wording. Scope and period matter more.

The fifth mistake is choosing a period that excludes normal operations. Representative evidence matters.

The sixth mistake is asserting an unverified criteria edition. This vault avoids that claim.

## Relationship to Readiness Trackers

Two practical notes support the choice. [[27-Type-I-Readiness-Tracker]] focuses on design and placement tasks. [[28-Type-II-Readiness-Tracker]] focuses on evidence and operation across a period. Both are fictional templates for learning. See also [[15-SOC-2-Readiness-Assessment]].

## Limitations

This note is an original-language comparison. It does not reproduce official standards. It does not assert an unverified revision label. The fictional example uses invented companies. Readers should confirm engagement details from their auditor.

## Summary

Type 1 examines design at a date. Type 2 examines operation across a period. Type 2 requires continuous evidence and costs more. Type 1 is faster and fits new systems. Neither type guarantees security. The choice should follow the customer's question and the system's operating history.

## Cost and Effort Model

The two engagements differ in effort. Understanding the difference helps planning.

Type 1 effort concentrates before the as-of date. The team defines scope, assesses risk, designs controls, and implements them. The auditor then evaluates design. The work is intense but short.

Type 2 effort spreads across the period. The team performs recurring activities and collects evidence. The auditor samples after the period ends. The work is slower but broader.

A provider should budget for evidence management in Type 2. A register, a retention plan, and a monthly review are needed. These costs are often underestimated.

A provider should also budget for remediation. Findings are normal. Fixing them takes time. Verification takes more time.

The engagement fee is only part of the cost. Internal staff time is larger. A small team should plan accordingly.

## Decision Scenarios

A new startup sells to a large retailer. The retailer requires a SOC 2 report. The startup is six months old. It chooses Type 1 first. It sets a Type 2 target for the following year.

A mature platform loses a customer because a competitor has a Type 2 report. It already has evidence across a year. It chooses Type 2.

A provider sells to two markets. One asks for financial assurance. The other asks for security assurance. It plans a SOC 1 and a SOC 2 engagement in parallel.

A provider changed platforms three months ago. Its old report describes the previous system. It chooses a short Type 2 period for the new platform.

Each scenario shows that the choice follows the question. There is no universal answer.

## Common Comparison Errors

Comparing only the opinion is an error. Scope and period matter more.

Comparing category counts is an error. Relevance matters.

Assuming Type 2 is current forever is an error. It covers a past period.

Treating an exception as failure is an error. Context matters.

Assuming the criteria edition is an error. The report states its basis.

## Worked Timeline for Both Types

A fictional timeline shows the difference in practice.

Northstar Analytics, LLC begins design work in April. It approves scope in May. It completes a risk workshop in June. It builds the control matrix in July. Policies are approved in August. Controls are implemented in September.

The as-of date is set for October 1. The auditor evaluates design and placement. A Type 1 report is issued in November.

The Type 2 period begins on October 1 and runs for twelve months. Evidence is collected monthly. The auditor samples after September 30 of the next year. A Type 2 report is issued in December.

Total elapsed time from start to Type 2 is about twenty months. This is realistic for a small provider. A customer that needs faster evidence may accept Type 1 first.

## Evidence Differences by Type

Type 1 evidence describes design. It includes approved policies, a risk register, a control matrix, configuration exports, and a named owner list.

Type 2 evidence describes operation. It includes dated tickets, review records, alert logs, restore results, and meeting minutes.

A record can serve both. A configuration export shows design at a date. A series of exports across months shows operation.

A provider should name both kinds in the evidence register. The register should state which engagement each record supports.

## What Changes Between Periods

A provider may change controls between Type 2 periods. A new tool may replace an old one. A new vendor may enter the chain.

A change should be recorded with a date. The system description should reflect it. The auditor should know which controls operated for which part of the period.

A major change may justify a shorter period. A reader should understand why.

## Choosing What to Tell Customers

A provider should describe its report accurately. A short summary page is useful.

State the report type. State the period or as-of date. State the categories. State whether vendors were carved out. State that the report is restricted.

Avoid the word certified. A SOC engagement produces a report. It does not award a certificate.

Avoid implying coverage that is absent. A report with security only should not be presented as privacy evidence.

Offer the full report under a clear request process. A customer that cannot see the detail cannot make a decision.

Answer questions about exceptions honestly. A clear explanation is better than silence.

## Final Comparison Checklist

Before choosing, a provider should answer these questions. Who needs the report? What question are they asking? How mature is the system? Does evidence exist across a period? What is the deadline? What do contracts promise? What can the team sustain?

The answers point to a type. A written record prevents drift.

## Extended Questions and Answers

Does a Type 1 report have any value after a Type 2 report is issued? Yes. It documents the design state at a specific date. It can show how controls evolved. A customer comparing two years may find the design history useful.

Can a provider skip Type 1 and go straight to Type 2? Yes, if the system has operated long enough and evidence exists. Type 1 is not a formal prerequisite. It is a common first step because it is faster.

Can both reports cover the same date? No. A Type 2 covers a period. The period ends on a date. A Type 1 covers a single as-of date. The concepts are different.

Does a Type 2 report test every control? No. The auditor selects samples based on risk. Some controls may not be tested in detail. The report describes what was tested.

Are subservice organizations treated differently by type? The treatment method is independent of type. Both can use carve-out or inclusive. The evidence of vendor monitoring differs. A Type 2 reviewer looks for review records during the period.

Do CUECs differ by type? They should not. CUECs follow the system and its promises. A provider should not add or remove them casually between engagements.

Can a customer rely on a Type 1 report for two years? It is possible but unwise. The system will change. Ask for a newer report.

What is a bridge letter? A short auditor statement about the gap after a report period. It is not a new examination.

Does a longer period always cost more? Usually, because more samples are needed. The exact fee depends on the engagement.

Does a Type 2 opinion guarantee that controls will work next year? No. It covers a past period. Future failure remains possible.

Can a provider choose a period that excludes a bad month? That would be misleading. The period should represent normal operations.

What happens if controls change mid-period? The change is recorded. The auditor evaluates both the old and new control. The report should explain.

Is a clean report better than one with explained exceptions? Not automatically. A clean report may have narrow scope. Context matters more than perfection.

How should a customer document its decision? Use a short memo with the report type, period, categories, exceptions, CUECs, and subservice treatment. Record the reasoning.

Does this note assert a criteria edition? No. Official article paths returned 404 during research. The report itself states the basis.

## Common Customer Requirements

Different customers ask for different things. A large enterprise may require a twelve-month Type 2 with specific categories. A smaller customer may accept a Type 1. A regulated customer may require additional evidence.

A provider should maintain a matrix of customer requirements. It should note the report type, the categories, and the deadline. This helps planning.

A customer should make its requirement explicit. "We need a SOC 2" is vague. "We need a SOC 2 Type 2 covering security and availability for the last twelve months" is clear.

A provider should not promise a report date it cannot meet. The period sets a floor. A missing evidence record cannot be created honestly after the fact.

## Transition Risks

Moving from Type 1 to Type 2 introduces risk. The design may look good but fail in practice. The provider should test operation internally during the first months.

A monthly evidence review helps. It finds gaps while they can still be addressed. A gap found after the period ends cannot be repaired honestly.

Control owners need to understand their duties. Training helps. A walkthrough helps more.

A provider should also watch for drift. A control that worked in month one may slip by month six. Monitoring catches this.

## Final Thoughts

The two types are complementary. Type 1 answers a design question. Type 2 answers an operating question. A mature assurance program may use both over time.

A reader should never treat either as a guarantee. Both are structured answers to defined questions. The value lies in the quality of evidence and the honesty of the report.

## A Final Decision Worksheet

A provider can use a short worksheet to decide. Answer each line with a word or phrase.

Report needed by: name the customer and the date.
Question asked: design or operation.
System age: months of operation.
Evidence state: complete, partial, or absent.
Categories required: list them.
Customer requirement: Type 1 or Type 2.
Budget: estimated internal effort.
Decision: chosen type and period.
Reason: one sentence.
Next review date: when to reassess.

The worksheet is not a standard. It is a practical aid. It makes the decision visible and revisable.

## What Not to Compare

Do not compare reports by page count. Detail varies by engagement.

Do not compare by vendor size. A small provider can have a strong report.

Do not compare by the number of exceptions alone. Read the context.

Do compare by relevance to your data and promises.

## Extended Comparison of Evidence

The evidence difference is the most practical distinction. A design review asks for a small set of artifacts. An operating review asks for a stream of records.

An access control shows the difference clearly. For Type 1, the provider shows the policy and the role definition. For Type 2, the provider shows several quarterly reviews with dates and decisions.

A change control shows it too. For Type 1, the provider shows the change procedure. For Type 2, the provider shows sampled tickets with approvals and test results.

A backup control shows it as well. For Type 1, the provider shows the backup policy and job configuration. For Type 2, the provider shows job results and restore tests across the period.

A monitoring control shows it best. For Type 1, the provider shows the alert design. For Type 2, the provider shows alerts and responses over time.

A provider that understands this difference can prepare efficiently. A provider that does not may collect the wrong records.

## Summary Revisited

Type 1 examines design at a date. Type 2 examines operation over a period. The choice follows the customer's question and the system's history. Neither type guarantees security.

## Summary Revisited

Type 1 examines design at a date. Type 2 examines operation over a period. Type 2 requires continuous evidence and costs more. Type 1 is faster and fits new systems. Neither type guarantees security. The choice follows the customer's question and system history.

## More Comparison Questions

Which type does our customer need? Ask directly.

Do we have evidence across a period? Check the register.

Can we meet the deadline? Check the period length.

Do contracts promise categories? Check the scope.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
