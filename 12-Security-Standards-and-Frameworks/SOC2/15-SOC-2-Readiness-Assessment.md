---
title: SOC 2 Readiness Assessment
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - readiness
  - gap-analysis
  - examination
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# SOC 2 Readiness Assessment

> [!info]+ Key idea
>
> A readiness assessment finds gaps before the examination begins. It checks scope, risks, controls, policies, and evidence. It is preparation, not an audit, and it does not produce an audit opinion.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Readiness concepts are explained here in original words.

## Introduction

A SOC 2 examination works best when the organization is prepared. Many providers learn this the hard way. They start the audit, then discover that the risk register is missing, access reviews were skipped, or backup tests were never recorded. The auditor cannot create evidence. The report is delayed or qualified.

A readiness assessment prevents this outcome. It is a structured review performed before the engagement. A consultant, an internal team, or a firm may perform it. The goal is to find gaps and close them.

A readiness assessment is not a SOC 2 report. It does not carry an audit opinion. It does not satisfy a customer request by itself. It makes the real examination more likely to succeed.

This note explains readiness in original words. It does not reproduce official standards.

## What Readiness Covers

Readiness covers the same building blocks as the examination. The table below lists the main areas and the questions asked.

| Area | Readiness question |
|---|---|
| Scope | Is the system boundary clear and realistic? |
| Categories | Are the selected categories supported by promises and controls? |
| Risk assessment | Does a current risk register link risks to controls? |
| Control design | Do controls address the selected criteria? |
| Control operation | Are controls actually performed? |
| Policies | Are policies approved, current, and communicated? |
| Evidence | Do records exist with dates and owners across the period? |
| CUECs and CSOCs | Are shared duties identified and disclosed? |
| Subservice organizations | Are vendors identified and managed? |
| System description | Does the description match reality? |
| Remediation | Are known gaps tracked with owners and dates? |

Each question should produce a finding. A finding is a statement about what is present, what is missing, and what to do next.

## The Readiness Diagram

The diagram below shows a readiness cycle. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Define target report"] --> B["Review scope and categories"]
  B --> C["Assess risks"]
  C --> D["Evaluate control design"]
  D --> E["Check operation and evidence"]
  E --> F["Identify gaps"]
  F --> G["Assign owners and due dates"]
  G --> H["Remediate and verify"]
  H --> E
  H --> I["Ready for examination"]
```

Read the diagram as a loop. The organization defines its target report. It reviews scope and categories. It checks risks and design. It checks operation and evidence. Gaps are recorded and assigned. Remediation is verified. The loop repeats until readiness is achieved. Only then does the examination begin.

## Step One: Define the Target

Readiness starts with a clear target. The organization should answer four questions.

Which report type is needed? Type 1 or Type 2 changes the evidence requirement.

Which categories are in scope? Security is mandatory. Others follow promises.

What system boundary applies? The boundary should match the service customers buy.

What is the target date or period? A Type 1 needs an as-of date. A Type 2 needs a period.

A vague target produces vague readiness work. Write the answers in a short document. See [[16-SOC-2-Scope-and-System-Description]].

## Step Two: Review Scope and System Description

The reviewer reads the draft system description. The description should name the system, the boundary, the infrastructure, the software, the people, and the processes.

The reviewer checks for omissions. A component that processes customer data but sits outside the boundary is a problem. A vendor that delivers a critical service must be addressed.

The reviewer compares the description with architecture diagrams and data flows. A mismatch indicates a scope issue. Scope errors are expensive to fix later because the opinion follows the description.

## Step Three: Assess Risks

The reviewer checks the risk register. A good register lists risks with owners, analysis, and responses.

The reviewer asks whether the risks are specific to the system. Generic risks are weak. A risk should name a real failure mode, such as "a failed nightly load produces incomplete customer totals."

The reviewer asks whether each selected category has risks. A report with availability in scope but no availability risks is incomplete.

The reviewer checks the review history. A register reviewed twice a year with dated minutes is stronger than a register created last week. See [[17-SOC-2-Risk-Assessment-and-Control-Design]].

## Step Four: Evaluate Control Design

The reviewer maps criteria to controls. A control matrix is the usual tool. It should link each criterion to a risk, a control, an owner, and evidence.

The reviewer checks whether the control actually addresses the risk. A policy that says "we value security" does not address unauthorized access. A configuration that enforces MFA does.

The reviewer checks whether every control has an owner. Unowned controls decay.

The reviewer checks whether policies support the controls. Policies should be approved and current. See [[21-SOC-2-Control-Matrix]].

## Step Five: Check Operation and Evidence

This step matters most for Type 2. The reviewer checks whether controls ran and left records.

Examples of checks include the following:

- Select five new users and confirm approval records.
- Select three access reviews and confirm dated results.
- Select five change tickets and confirm approvals.
- Select two restore tests and confirm results.
- Select three incidents and confirm post-incident reviews.
- Select one vendor review and confirm the report was read.

Each check is a mini-audit. The result shows whether the control works in practice. A gap here is more serious than a documentation issue.

> [!important]+ Evidence must be natural
>
> Evidence created only for the audit is easy to spot. It lacks the context of normal work. Real evidence carries timestamps, owners, and related records.

## Step Six: Identify and Track Gaps

Every gap becomes a tracker item. The tracker should include a description, a severity, an owner, a due date, a status, and verification notes.

Severity may use simple levels such as high, medium, and low. A high severity gap blocks the examination. A low severity gap may be accepted with a plan.

The tracker should be reviewed regularly. A fictional weekly readiness meeting works well. Meeting minutes show progress.

Verification is essential. A gap is closed only when evidence proves the fix. A status of "done" without verification is not enough. See [[19-SOC-2-Examination-and-Remediation]].

## Step Seven: Prepare the Evidence Register

An evidence register is a catalog of proof. Each entry names the control, the evidence type, the location, the owner, and the coverage dates.

The register helps two purposes. It guides the auditor to the right records. It also shows gaps in coverage. A control with evidence only for three months of a twelve-month period is a gap.

The register should use synthetic or fictional data in learning materials. Real systems need real records. See [[22-SOC-2-Evidence-Register]].

## Step Eight: Dry Run the Examination

A dry run simulates the audit. The reviewer selects samples and requests evidence. The organization responds as it would to the auditor.

A dry run reveals practical problems. Evidence may be stored in an inaccessible location. A control owner may be on leave. A ticket system may not export records. These issues are easier to fix before the real audit.

The dry run should produce a final gap list. The organization then works through it.

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It targets a SOC 2 Type 2 report with a twelve-month period. It hires a fictional consultancy called ClearPath Review for readiness.

ClearPath reviews Northstar's scope. It finds that a legacy reporting server still processes customer data but is missing from the system description. This becomes a high severity gap. Northstar either brings the server into scope or decommissions it. It chooses decommissioning.

ClearPath checks the risk register. It finds no availability risks despite availability in scope. Northstar adds six availability risks with owners.

ClearPath samples five change tickets. One lacks a test result. Northstar updates its change procedure and trains the team.

ClearPath checks backup evidence. Northstar has restore results for three quarters but not the fourth. Northstar runs a restore test and records it.

After eight weeks, ClearPath confirms the gaps are closed with verification notes. Northstar begins the real examination. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is treating readiness as a paperwork exercise. Operation matters more than documents.

The second mistake is starting the examination too early. A qualified report can be worse than a delayed one.

The third mistake is ignoring scope. A scope error can invalidate the whole effort.

The fourth mistake is closing gaps without verification. The gap returns later.

The fifth mistake is copying another company's register. Controls must fit the system.

The sixth mistake is presenting readiness as a SOC 2 report. It is not. See [[20-SOC-2-Limitations]].

## Relationship to Trackers and Labs

Two fictional trackers support readiness work. [[27-Type-I-Readiness-Tracker]] covers design readiness. [[28-Type-II-Readiness-Tracker]] covers operating evidence readiness. The [[SOC-2-Readiness-Lab]] provides a hands-on exercise using fictional data.

## Limitations

This note explains readiness in original words. It does not reproduce official standards. It does not assert an unverified revision label. The fictional example uses invented companies. Readers should confirm readiness needs with their auditor.

## Summary

A readiness assessment finds gaps before the examination. It reviews scope, categories, risks, controls, policies, and evidence. Gaps become tracked items with owners and due dates. Verification closes them. A dry run simulates the audit. Readiness is preparation, not an opinion.

## Readiness Workstream Details

A readiness engagement usually has five workstreams. Each produces a deliverable.

Scope workstream. The deliverable is an approved boundary statement. It names the system, the categories, and the exclusions. It also names the target report type.

Risk workstream. The deliverable is a risk register with owners and responses. It covers all selected categories.

Control workstream. The deliverable is a control matrix. It links criteria, risks, controls, owners, and evidence.

Evidence workstream. The deliverable is an evidence register. It names sources, locations, and coverage dates.

Description workstream. The deliverable is a draft system description. It includes CUECs and vendor treatment.

A readiness report collects findings from all five. Each finding should have an owner and a due date.

## Readiness Deliverables in Practice

A fictional readiness review shows the output. ClearPath Review is a fictional consultancy. It works with Northstar Analytics, LLC.

ClearPath delivers a scope memo. The memo recommends excluding a legacy server that does not process customer data.

ClearPath delivers a risk register review. It recommends adding six availability risks.

ClearPath delivers a control matrix review. It recommends merging two duplicate access controls.

ClearPath delivers an evidence gap list. It recommends extending log retention from thirty days to 180 days.

ClearPath delivers a dry run report. It notes that one control owner could not explain the control. Northstar schedules training.

All findings are tracked in a fictional tracker. Verification closes each one. The engagement starts only after blocking items are closed.

## Questions a Readiness Review Should Ask

What promise does the service make? The answer drives category selection.

Where does customer data go? The answer drives the boundary.

Who owns each control? The answer drives accountability.

What record proves each control ran? The answer drives evidence.

How are vendors monitored? The answer drives CSOC quality.

What happens when a control fails? The answer drives remediation.

When did the last review occur? The answer drives recency.

## Extended Readiness Questions

What is the target report? The answer sets the evidence bar.

Who is the audience? The answer sets the categories.

Where does customer data live? The answer sets the boundary.

Which controls have owners? The answer sets accountability.

Which records exist today? The answer sets readiness.

Which records cannot be recreated? The answer sets urgency.

What did last year's report say? The answer sets a baseline.

What changed since then? The answer sets new risk.

Which vendors matter most? The answer sets vendor work.

When can the period start? The answer sets the schedule.

Each question should have a written answer. A readiness assessment that leaves questions unanswered is incomplete.

## Readiness for Type 1 versus Type 2

Readiness work differs by target.

For Type 1, readiness focuses on design. The reviewer checks the scope draft, the risk register, the control matrix, and policy approvals. The reviewer confirms that controls were placed in operation. A dry run walkthrough is valuable.

For Type 2, readiness focuses on operation. The reviewer checks evidence coverage across the period. The reviewer checks retention settings. The reviewer samples records. The reviewer looks for gaps that cannot be repaired.

A provider that targets Type 2 should also check consistency. A control that changed mid-period needs documentation. A control owner who left needs a replacement.

A provider that targets Type 1 should not ignore operation entirely. A control that has never run will be hard to place in operation.

## Severity and Blocking

Not all gaps are equal. A readiness report should classify them.

A blocking gap prevents the examination. Examples include a missing system description, an absent risk register, and no named control owners.

A high gap could become an exception. Examples include missing evidence for part of the period and a vendor review never performed.

A low gap is a quality issue. Examples include a policy with an unclear title and a meeting minutes template.

The provider should close blocking gaps first. High gaps come next. Low gaps can be tracked into the engagement.

Severity is a judgment. The reviewer should explain the reason for each classification.

## A Longer Readiness Scenario

Northstar Analytics, LLC is a fictional SaaS provider. It targets a Type 2 report. ClearPath Review is the fictional readiness firm.

Week one. ClearPath reads the prior Type 1 report. It notes two design findings. Both are closed.

Week two. ClearPath reviews scope. It finds a legacy reporting server that holds customer data. The server is not in the description. Northstar decommissions it and records the date.

Week three. ClearPath reviews risks. Availability risks are missing. Northstar adds six risks with owners.

Week four. ClearPath reviews the control matrix. Two controls have no owner. Owners are assigned.

Week five. ClearPath samples evidence. Access reviews exist for two quarters only. Northstar performs the missing review and records it.

Week six. ClearPath checks retention. Logs are kept for thirty days. Northstar extends retention to 180 days.

Week seven. ClearPath runs a dry run. A control owner cannot explain the restore procedure. Training is scheduled.

Week eight. All blocking gaps are verified closed. The engagement begins.

The scenario shows that readiness is work. It is not a document.

## Readiness Deliverables in Detail

A readiness engagement should produce documents that the provider can use. The following list is practical.

Scope memo. States the proposed system boundary and categories. Names exclusions and reasons.

Risk register review. Lists missing or weak risks. Names owners and responses.

Control matrix review. Lists controls with no risk link, no owner, or no evidence.

Evidence gap list. Names each control and the dates without records.

Vendor review. Lists vendors, treatment methods, and report status.

System description draft. Written in plain language. Ready for auditor review.

Dry run report. Lists walkthrough findings with owners.

Remediation tracker. Lists every gap with severity, owner, due date, and verification.

Each deliverable should be version controlled. A final package helps the auditor start quickly.

## How to Verify a Gap Closure

Verification is a separate step. A provider should not close a gap on an owner's statement.

For a policy gap, check the approved document and the date.

For an owner gap, check the role document and ask the person.

For an evidence gap, open the record and check the date.

For a configuration gap, export the setting and check the source.

For a training gap, check the completion record.

For a vendor gap, read the report and the review memo.

Record the verifier and the date. A closed item without verification may reopen later.

## Common Readiness Mistakes

Starting too late is the most common mistake. A gap found after the period starts cannot be repaired honestly.

Ignoring scope is another. A boundary error affects everything else.

Treating readiness as the audit is a third. Readiness has no opinion.

Copying another provider's work is a fourth. Controls must fit the system.

Forgetting vendors is a fifth. A carved-out vendor still matters.

Closing gaps without verification is a sixth. The gap returns.

## Questions for the Readiness Reviewer

A reviewer should ask direct questions. The answers should be short and documented.

Does the service promise match the selected categories?

Does the boundary include every component that touches customer data?

Does each selected category have risks in the register?

Does each risk have a response and an owner?

Does each control state an action and a frequency?

Does each control have named evidence?

Does evidence exist for the whole period?

Are vendors identified with a treatment method?

Are CUECs listed and clear?

Is the system description free of marketing language?

Are known gaps tracked with dates?

The reviewer should not accept vague answers. "We handle that" is not a record. "The security lead reviews access each quarter and records it in TrackPoint" is an answer.

## Readiness and Governance

Readiness is a governance activity. Management should receive progress reports. A weekly meeting works.

The report should show the number of open gaps by severity. It should show overdue items. It should show newly discovered gaps.

A sponsor should resolve conflicts. A control owner may disagree with a finding. The sponsor decides.

At the end, management should approve the decision to start the engagement. The approval should be recorded. It shows that the provider chose to proceed with eyes open.

## Readiness and the Auditor

A readiness firm and the auditor have different roles. The readiness firm helps the provider. The auditor issues an independent opinion.

A provider should not ask the readiness firm to write the audit report. Independence matters. The auditor must reach its own conclusions.

The readiness output can be shared with the auditor. A gap list helps planning. The auditor may use it as background. The auditor still performs its own work.

A provider should be honest about open gaps. An auditor that discovers a hidden gap will lose trust. Disclosure is cheaper than discovery.

## Final Readiness Checklist

Scope approved. Categories selected. Risks registered. Controls mapped. Owners named. Policies approved. Evidence retained. Vendors reviewed. CUECs listed. Description drafted. Dry run complete. Blocking gaps verified closed. Management approval recorded.

If any item is missing, readiness is incomplete.

## Summary Revisited

Readiness finds gaps before the examination. It covers scope, risks, controls, policies, and evidence. Gaps get owners and due dates. Verification closes them. A dry run tests the plan. Readiness is preparation, not an opinion.

## More Readiness Questions

Is the target report clear? Write it down.

Are blocking gaps closed? Check verification.

Is evidence coverage complete? Check dates.

Are vendors reviewed? Check the register.

Is management approving the start? Check the minutes.

## Extended FAQ

Who performs readiness? A consultant or an internal team. The auditor should remain independent.

Does readiness produce an opinion? No. It produces findings.

Can readiness work be shared with the auditor? Yes, as background.

When should readiness start? Early enough to close gaps before the period.

What is the most common gap? Evidence coverage across a period.

What is the most serious gap? A scope error.

Does readiness guarantee a clean report? No.

## More on the Dry Run

A dry run simulates the audit. The reviewer selects samples. The provider responds with records.

The exercise reveals practical problems. A file may be in an old location. A control owner may be unavailable. A tool may not export history.

Each problem should become a tracker item. Verification closes it.

## More on Verification

Verification is the last step of readiness. A gap is closed only when a reviewer checks evidence.

The reviewer should name the evidence and the date. A note that says "fixed" is not enough.

A verified gap should stay in the tracker as a record. It may be useful during the engagement.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
