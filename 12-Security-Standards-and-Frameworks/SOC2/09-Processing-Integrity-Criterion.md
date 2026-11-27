---
title: Processing Integrity Criterion
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - processing-integrity
  - data-quality
  - transactions
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# Processing Integrity Criterion

> [!info]+ Key idea
>
> The processing integrity criterion asks whether system processing is complete, valid, accurate, timely, and authorized. It matters most when a service performs calculations, transactions, or data transformations.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. The criterion is explained here in original words.

## Introduction

A service can be secure and available yet still produce wrong results. A billing platform may calculate the wrong invoice. A reporting tool may drop rows from a dataset. A claims processor may apply the wrong rule. These are processing integrity problems.

The processing integrity criterion is optional. A provider selects it when the service performs processing that customers rely on for correctness. It is especially relevant for financial, billing, and data-processing services. A simple content hosting service may not need it.

The criterion uses five qualities. Processing should be complete, valid, accurate, timely, and authorized. Each word has a distinct meaning. Understanding them turns an abstract goal into testable controls.

This note explains the criterion in original words. It does not reproduce official text.

## The Five Qualities

The five qualities form the core of the criterion. They are explained below in plain language.

Complete means nothing is missing. All required inputs were processed. All expected outputs were produced. No step was skipped.

Valid means the input follows the expected rules. A date field contains a real date. A customer number exists in the system. A file matches the agreed format.

Accurate means the result is correct. Calculations use the right values. Data is not corrupted. Totals reconcile.

Timely means the result arrives within the expected window. A nightly job that finishes at noon may be too late. Timeliness is defined by the service promise or business need.

Authorized means the processing was permitted. Only approved systems and people can trigger it. A batch job submitted by an unapproved account violates this quality.

> [!note]+ Why all five matter
>
> A result can be accurate but late. It can be timely but incomplete. Each quality covers a different failure. A control program should address all five.

## The Processing Integrity Diagram

The diagram below shows the qualities and the controls that support them. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Processing integrity"] --> B["Complete"]
  A --> C["Valid"]
  A --> D["Accurate"]
  A --> E["Timely"]
  A --> F["Authorized"]
  B --> G["Reconciliation and counts"]
  C --> H["Input validation"]
  D --> I["Calculation review and testing"]
  E --> J["Job scheduling and monitoring"]
  F --> K["Approval and access control"]
  G --> L["Exception queue"]
  H --> L
  I --> L
  J --> L
  K --> L
```

Read the diagram in two layers. The top layer shows the five qualities. The middle layer shows typical control families. The bottom layer shows that exceptions from all families flow into one queue. A single exception process is practical. It also gives the auditor a clear place to sample.

## Input Validation

Processing starts with input. Bad input produces bad output. Validation checks input before it enters the processing chain.

Validation may check format, range, completeness, and business rules. A file upload may need a specific column order. A number may need to fall within a range. A customer identifier may need to exist in a master list.

Validation should be automated where possible. Automated checks are consistent and fast. Manual review may be needed for unusual cases.

Rejected input should be recorded. The record should include the reason and the handling action. Silent rejection is dangerous. A customer may think data was processed when it was not.

Validation rules should be version controlled. A change to a rule can change results. The change should be tested and approved. See [[24-Change-Management-Evidence]].

## Reconciliation and Completeness

Reconciliation compares two independent records. The goal is to find differences.

A provider may compare the number of input records with the number of processed records. It may compare total amounts before and after processing. It may compare its output with a customer's expected summary.

A difference should open an exception. The exception should be investigated and resolved. The resolution should be recorded.

Completeness checks often use control totals. A control total is a summary value computed before processing and compared after. A row count and a sum of amounts are common examples.

Reconciliation should be performed by someone independent of the processing. Independence reduces the chance that an error is overlooked.

## Accuracy and Calculation Control

Accuracy depends on correct logic and correct data. The organization should test its calculations.

Unit tests check small pieces of code. Integration tests check that components work together. Regression tests confirm that a change did not break earlier behavior. These are software engineering practices. They become audit evidence when results are retained.

A calculation review may be performed by a second person. This is common in finance. The reviewer checks the method and the result.

Reference data must be controlled. Tax rates, exchange rates, and fee tables are examples. Changes to reference data should be approved and logged.

Known errors should be tracked. If a defect affects past output, the provider should assess the impact and notify customers where required.

## Timeliness and Job Control

Many processing systems run on a schedule. A nightly batch may load data, calculate results, and publish reports.

Job control confirms that each step ran. Scheduling tools can record start time, end time, and status. A failed job should alert an owner.

Dependencies matter. A report job must wait for the load job. If the load fails, the report should not run on stale data. Dependency rules should be documented.

Missed windows should be recorded. A job that finishes late may still be correct, but the delay may breach a promise. The record supports later review.

Retention of job logs matters. A Type 2 report needs evidence across the period. Logs from only the most recent run are insufficient.

## Authorization of Processing

Authorized processing means the right people and systems trigger work. Access control supports this goal.

Batch jobs should run under service accounts with limited rights. Human administrators should not submit production jobs casually. Approval records strengthen the control.

Production data should be separated from test data. A test job that touches production records is a serious risk. Access to production should be restricted and logged.

Changes to processing logic follow change management. A developer should not deploy directly to production without review.

The auditor may sample job submissions and change records. The sample shows whether authorization worked in practice.

## Exception Handling

Exceptions are the bridge between controls and improvement. An exception queue records processing problems.

Each exception should have an identifier, a detection time, a category, an owner, a status, and a resolution time. The record should show how the issue was fixed.

Aging exceptions need attention. An item open for months may indicate a weak process. Management review should include an aging report.

Trend analysis helps. If validation failures rise, the input format may have changed. If calculation errors cluster, a recent change may be the cause.

> [!important]+ Exception records are evidence
>
> A clean exception queue with no entries can mean either perfect processing or poor detection. Auditors often ask how exceptions are found. The detection controls matter as much as the queue.

## How the Auditor Tests Processing Integrity

In a Type 1 engagement, the auditor evaluates design. The auditor reads process maps, validation rules, reconciliation procedures, and change controls. The auditor checks that the controls were in place at the stated date.

In a Type 2 engagement, the auditor samples operation. Examples include reconciliation records, validation failure logs, job run histories, and exception resolutions. The auditor may trace a sample transaction from input to output.

The auditor also considers the risk assessment. A provider that ignores processing risk weakens the program. See [[17-SOC-2-Risk-Assessment-and-Control-Design]].

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. Its main product is a sales dashboard. It selects processing integrity because customers rely on the dashboard for monthly sales totals.

Customer files arrive each night. A fictional validation tool called GateCheck checks column names, date formats, and numeric ranges. Rejected rows go to an exception queue in TrackPoint, a fictional ticket system. The data team reviews the queue each morning.

After loading, a fictional job called Totals runs. It compares the row count and the sales sum with a control total supplied by the customer. A difference opens a TrackPoint ticket.

Northstar holds a fictional monthly reconciliation meeting. The data lead compares dashboard totals with a separate reporting query. Meeting minutes record the result and any actions.

Harbor Assurance Group, LLP is the fictional auditor. It samples twelve nights of validation logs, six reconciliation records, and ten exception tickets. It finds one ticket that lacked a resolution note. Northstar updates its procedure and trains the team. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is selecting processing integrity without a real processing commitment. If the service only stores files, the category may not fit.

The second mistake is treating accuracy as the only quality. Completeness, validity, timeliness, and authorization also matter.

The third mistake is silent failure. Rejected data must be visible to someone.

The fourth mistake is relying only on automated checks. Automation is good, but someone must own the exceptions.

The fifth mistake is ignoring reference data. A wrong rate can corrupt every calculation.

The sixth mistake is assuming the security criterion covers processing. Security protects against unauthorized acts. Processing integrity addresses correctness. See [[07-Security-Criterion]].

## Relationship to Other Frameworks

NIST SP 800-53 Rev. 5 includes controls for information system monitoring and data integrity. CIS Controls version 8.1 includes data management safeguards. These can help design validation and reconciliation controls. They are not official SOC 2 mappings.

## Limitations

This note explains the criterion in original words. It does not reproduce official text. It does not assert an unverified revision label. The fictional example uses invented companies and tools. Readers should confirm requirements from the official source and their auditor.

## Summary

Processing integrity asks whether processing is complete, valid, accurate, timely, and authorized. It applies when customers rely on correct results. Controls include validation, reconciliation, calculation testing, job control, authorization, and exception handling. Auditors test design in Type 1 and sampled operation in Type 2. Exceptions must be visible and resolved.

## Designing Processing Controls

Processing controls should be designed from the failure modes, not from a tool list. A provider should walk through one transaction from input to output and ask where it could go wrong.

Input may be missing. A validation rule catches this. Input may be malformed. A format check catches this. Input may be unauthorized. An access rule catches this.

Transformation may use the wrong logic. A code review and a unit test help. Transformation may use the wrong reference data. A controlled rate table helps. Transformation may run twice. An idempotency key helps.

Output may be incomplete. A reconciliation catches this. Output may be late. A job monitor catches this. Output may be altered after production. An integrity check catches this.

Each question should produce a control and a record. A control that leaves no record cannot be tested. A record that does not show a date cannot be placed in the period.

A useful design tool is a transaction flow diagram. Draw the steps. Mark each control. Name the record each produces. The diagram becomes part of the system description. See [[16-SOC-2-Scope-and-System-Description]].

## Processing Integrity in Different Services

The category applies differently to different services. A reader should not expect the same controls everywhere.

A billing service calculates amounts. Its controls focus on rates, rounding, and reconciliation. Tax rules and discount logic deserve attention.

A data reporting service transforms records. Its controls focus on completeness and validity. Row counts and checksums matter.

A file storage service moves bytes. It may not calculate anything. Processing integrity may be out of scope. The service description should say so.

A workflow service routes requests. Its controls focus on authorization and timeliness. A request sent to the wrong approver is a processing failure.

A machine learning service produces predictions. Processing integrity may be difficult to test. The provider should define what accuracy means for the service.

A customer should judge relevance. A report that includes processing integrity is useful only when the service performs the kind of processing the customer relies on.

## Testing Processing Controls

An auditor samples processing records. The test design follows the control frequency.

A nightly reconciliation is a frequent control. The auditor may select ten nights across the period. For each, the auditor checks that the reconciliation ran and that differences were resolved.

A monthly validation review is less frequent. The auditor may select four months. For each, the auditor checks the log and the exception handling.

A quarterly reference data review is infrequent. The auditor may select two quarters. Each should show approval of changes.

The auditor may also trace a single transaction end to end. This is called a walkthrough. It confirms that the documented process matches practice.

A provider can prepare by performing the same checks internally. A monthly self-review catches gaps early. It also produces evidence of monitoring.

## Common Exceptions

Processing exceptions often involve missing records. A reconciliation ran but the log was not retained. A validation failure was closed without a reason. A job completed but the result was not checked.

These exceptions are usually fixable. The fix is a template change or a retention setting. The root cause is often unclear expectations.

More serious exceptions involve repeated errors. A calculation was wrong for several months. The provider should assess the impact and notify affected customers. A SOC 2 report does not remove the duty to communicate.

## A Full Processing Case Study

Northstar Analytics, LLC is a fictional provider. Its dashboard receives sales files from retailers. It loads them, calculates totals, and publishes a view.

At 01:00 each night, a fictional job called LoadIngest reads the customer file. Before loading, a tool called GateCheck verifies column names, date formats, and numeric ranges. Invalid rows go to a fictional ticket system called TrackPoint. Valid rows enter the database.

At 02:00, a job called Totals calculates sums by store and by day. It writes results to a reporting table. A reconciliation job compares the row count and the sum with a control total supplied by the customer. A difference opens a TrackPoint ticket.

At 03:00, a check confirms that both jobs finished. If either failed, an alert goes to the on-call mailbox. The operations lead reviews the alert and follows a runbook.

Each morning, the data lead reviews the exception queue. Tickets are assigned and closed with a reason. A monthly meeting reviews trends.

Harbor Assurance Group, LLP is the fictional auditor. It selects twelve nights of validation logs, six reconciliations, and ten exception tickets. One reconciliation ticket lacks a resolution note. Northstar adds the note and trains the team.

The point of the example is the chain. Each step has a control. Each control has a record. Each record has a date and an owner. That is what makes the category testable.

## Reference Data and Change Risk

Reference data can undermine accuracy. A tax rate, a fee table, or an exchange rate is used across many calculations. A wrong value spreads widely.

The provider should control reference data like code. Changes need a request, an approval, and a test. The change should be versioned. The old value should remain available for historical results.

A reader should ask how reference data is managed. A spreadsheet edited by one person is weak. A controlled table with history is stronger.

Change management supports this control. See [[24-Change-Management-Evidence]]. A change to a calculation is also a change to processing. The same approval path should apply.

## Timeliness in Practice

Timeliness is often forgotten. A result that arrives late may be useless.

The provider should define the expected window. A nightly job may need to finish before business hours. A report may need to be ready by a stated time.

Job monitoring should check both success and timing. A job that finishes at noon is a failure if the target was 06:00.

A missed window should be recorded. The record should name the cause. A late result may still be correct, but the delay matters to the customer.

## Reading the Report

A customer reviewing processing integrity should ask three questions. Does the service perform processing we rely on? Is the category in scope? Are exceptions explained?

If the service only stores files, the category may not matter. If it calculates amounts, the category is central. The answer should drive the review.

## Authorization of Processing

Processing should be triggered only by approved people and systems. A provider should control who can start a job.

Batch jobs should run under service accounts. Those accounts should have limited rights. Human administrators should not submit production jobs casually.

Approval records strengthen the control. A nightly job may be pre-approved by its design. A one-time data correction should require a specific approval.

Production data should be separated from test data. A test job touching production records is a serious risk. Access to production should be logged.

The auditor may sample job submissions and change records. The sample shows whether authorization worked in practice.

## Exception Management

Exceptions are the bridge between controls and improvement. An exception queue records processing problems.

Each exception should have an identifier, a detection time, a category, an owner, a status, and a resolution time. The record should show how the issue was fixed.

Aging exceptions need attention. An item open for months signals a weak process. Management review should include an aging report.

Trend analysis helps. A rise in validation failures may mean the input format changed. A cluster of calculation errors may point to a recent change.

A clean queue can mean perfect processing or poor detection. Auditors often ask how exceptions are found. The detection controls matter as much as the queue.

## Comparing With Processing Integrity in Other Frameworks

NIST SP 800-53 Rev. 5 includes controls for system monitoring and data integrity. CIS Controls version 8.1 includes data management safeguards. These sources help design validation and reconciliation controls.

The mapping is analytical. A provider may use them to build a program. The SOC 2 examination still evaluates the controls against the Trust Services Criteria.

## Final Review Checklist

A reviewer should confirm the following. The category is in scope because the service performs processing the customer relies on. The system description explains the processing steps. Validation and reconciliation controls are named. Exception handling is described. Exceptions in the report are explained. Vendor dependencies are disclosed.

A short memo recording these answers supports the decision. It also gives a baseline for the next report.

## Questions Readers Ask

Is processing integrity relevant to our service? It is relevant when the service performs calculations or transformations the customer relies on.

Does security cover correctness? No. Security protects against unauthorized acts. Processing integrity addresses correctness.

Does availability cover correctness? No. Availability addresses timeliness and reachability.

Are validation rules controlled? They should be. A rule change is a change.

Are exceptions visible? They should be. Silent rejection is a failure mode.

Does the report assert a criteria edition from memory? No. Read the report's basis.

## More Processing Questions

Does the provider validate input before processing? Check the validation log.

Are rejected records visible? Check the exception queue.

Are reconciliation differences resolved? Check the tickets.

Are reference data changes approved? Check the change record.

Are jobs monitored for timing? Check the job history.

Are exceptions reviewed by management? Check the minutes.

## Summary Revisited

Processing integrity asks whether processing is complete, valid, accurate, timely, and authorized. Controls include validation, reconciliation, calculation testing, job control, authorization, and exception handling. Auditors test design and operation. Exceptions must be visible and resolved.

## Extended FAQ

Does the category apply to a storage-only service? Often not. The service must perform processing the customer relies on. Read the system description.

Can accuracy be tested by an auditor? The auditor tests controls over accuracy. The auditor does not recalculate every result.

What is a control total? A summary value computed before processing and compared after. Row counts and sums are common.

Why does timeliness matter? A correct result delivered late may be useless.

Who owns exceptions? A named owner should handle each one.

Can a vendor cause processing failures? Yes. A carve-out disclosure may point to that risk.

Does the report assert a criteria edition? No. Read the report's basis.

## More on Exception Detection

Detection is part of the control. A validation rule that silently rejects data fails even if it is correct. The rejection must be visible.

A provider should review rejected records daily. A queue that grows unnoticed is a failure.

An auditor may ask how a reviewer finds exceptions. The answer should name a tool or report.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [Center for Internet Security](https://www.cisecurity.org/controls/v8-1) — CIS. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
