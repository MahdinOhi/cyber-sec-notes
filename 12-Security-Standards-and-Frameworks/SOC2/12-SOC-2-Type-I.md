---
title: SOC 2 Type I
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - type-1
  - examination
  - control-design
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - ISACA assurance guidance
---

# SOC 2 Type I

> [!info]+ Key idea
>
> A SOC 2 Type I report evaluates control design at a specific date. It asks whether controls are suitably designed and were placed in operation. It does not test operation over a period.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Engagement concepts are explained here in original words.

## Introduction

A new service organization often needs evidence quickly. It may be selling to customers who ask for a SOC 2 report. The company has designed controls but has not operated them for long. A Type 1 examination fits this situation.

A Type 1 report answers two questions. First, are the controls suitably designed to address the selected criteria? Second, were the controls placed in operation at a stated date? The report does not answer whether the controls worked over time.

The date is called the as-of date. The opinion refers to that date. A reader should always note it. A report with an old as-of date may not describe the current system.

This note explains Type 1 in original words. It does not reproduce official standards.

## What Type 1 Covers

Type 1 covers design and placement in operation. These terms need careful explanation.

Suitability of design means the control, if performed as described, would address the risk or criterion. The auditor evaluates the logic of the control. A control that does not address the risk is not suitable.

Placement in operation means the control exists and is being used at the as-of date. A written policy that no one follows may not qualify. A control that was announced but not deployed may not qualify.

Type 1 does not measure effectiveness over time. It does not include operating test results. A Type 1 report says little about whether the control ran every day for six months.

> [!important]+ Design is not effectiveness
>
> A well-designed control can still fail in operation. Type 1 cannot reveal that. See [[13-SOC-2-Type-II]] for the operating examination.

## The Type 1 Examination Flow

The diagram below shows a typical Type 1 path. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Define scope and categories"] --> B["Assess risks"]
  B --> C["Design controls"]
  C --> D["Implement controls"]
  D --> E["Reach the as-of date"]
  E --> F["Prepare system description"]
  F --> G["Auditor evaluates design"]
  G --> H["Auditor confirms placement in operation"]
  H --> I["Type 1 report issued"]
  I --> J["Plan Type 2 period"]
```

Read the flow in order. The organization defines scope first. It assesses risk and designs controls. It implements them. At the as-of date, the auditor evaluates design and confirms operation. The report is then issued. The last step is planning a Type 2 period. That sequence is common.

## Prerequisites for Type 1

A Type 1 examination is not possible without preparation. The following prerequisites matter.

The system must be defined. The organization needs a clear boundary and a description of components.

The categories must be selected. Security is mandatory. Other categories are chosen based on promises.

A risk assessment must exist. The auditor will look for the link between risks and controls.

Controls must be documented. Policies, procedures, and configurations form the design evidence.

Controls must be implemented. The auditor checks that they were placed in operation at the as-of date.

A control matrix helps. It maps criteria to risks, controls, and owners. See [[21-SOC-2-Control-Matrix]].

Some evidence must exist. Even a Type 1 examination needs proof of placement. Examples include an approved policy, a configured system setting, and a named control owner.

## The Role of the System Description

The system description is central to Type 1. It describes the system, the boundary, the infrastructure, the software, the people, and the processes. It states the as-of date and the selected categories.

The auditor does not simply accept the description. The auditor evaluates whether it is fairly presented. A description that omits a key component can lead to a modified opinion.

The description should match reality. A company that claims a control exists but cannot show it will have a problem. The description should also disclose CUECs and subservice organizations. See [[16-SOC-2-Scope-and-System-Description]].

## Evidence in a Type 1 Examination

Type 1 evidence differs from Type 2 evidence. Type 1 focuses on design artifacts and proof of placement.

Typical evidence includes the following:

- Approved policies with dates and approvers.
- Procedure documents with version control.
- Architecture and data flow diagrams.
- Configuration exports showing settings.
- Risk register with owners and responses.
- Control matrix with criteria mapping.
- Training records showing staff awareness.
- Named control owners and role descriptions.
- Records showing the control began operating before the as-of date.

The auditor samples these items. The auditor may interview staff to confirm that the described control reflects reality.

> [!note]+ Minimal operating records
>
> A Type 1 examination may include a small amount of operating evidence. That evidence supports placement in operation. It is not a full operating test.

## The Auditor's Opinion

The auditor issues an opinion on the system description and control design. The opinion states whether the controls were suitably designed and placed in operation as of the stated date.

A clean opinion supports the design claim. A qualified opinion means something is missing or inconsistent. An adverse opinion means the design did not meet the criteria.

The report also identifies the criteria used. Readers should note the criteria statement. This vault does not assert an unverified revision label. The report itself is the source for the engagement basis.

The report may include CUECs and subservice organization disclosures. These sections matter as much as the opinion. See [[04-Subservice-Organizations-CUECs-and-CSOCs]].

## Compared With Type 2

The table below gives a short comparison. A full comparison appears in [[14-Type-I-vs-Type-II-Comparison]].

| Aspect | Type 1 | Type 2 |
|---|---|---|
| Time covered | A single date | A period, often three to twelve months |
| Main question | Are controls designed and placed in operation? | Did controls operate effectively? |
| Evidence | Design artifacts and placement records | Samples of operation across the period |
| Duration | Shorter | Longer |
| Customer weight | Moderate | Higher |
| Best use | New systems or first engagement | Mature systems with operating history |

## Benefits and Limits

Type 1 offers real benefits. It can be completed sooner. It gives customers a baseline. It forces the organization to define scope, risks, and controls clearly. It also creates a foundation for Type 2.

Type 1 has clear limits. It cannot show sustained operation. A customer that needs operating assurance will ask for Type 2. A Type 1 report should never be presented as proof that controls worked all year.

The report also inherits the limits of any examination. Sampling, judgment, and scope boundaries apply. See [[20-SOC-2-Limitations]].

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It launched its dashboard eight months ago. A large retailer, Riverbend Retail, asks for a SOC 2 report. Northstar is not ready for a full operating period. It chooses Type 1.

Northstar selects security and availability. Its fictional security lead, Jordan Lee, prepares a risk register with fourteen risks. The control matrix maps each selected criterion to a control and an owner. Policies are approved and published in a central knowledge base.

The as-of date is set. Harbor Assurance Group, LLP is the fictional auditor. The auditor reviews the policies, configuration exports, and risk register. The auditor interviews Jordan Lee and a system administrator. The auditor confirms that controls were placed in operation.

The report is issued with a clean opinion. It lists four CUECs. It carves out CloudPeak Hosting, a fictional cloud vendor. Riverbend accepts the report as a baseline. It asks Northstar to provide a Type 2 report within twelve months. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is calling Type 1 a "mini Type 2." It is a different examination with a different question.

The second mistake is skipping the risk assessment. Design cannot be evaluated without knowing the risks.

The third mistake is writing policies without implementing them. Placement in operation requires reality.

The fourth mistake is ignoring the as-of date. A reader must check it.

The fifth mistake is claiming Type 1 proves ongoing effectiveness. It does not.

The sixth mistake is reusing a Type 1 report after major system changes. A new platform may invalidate the description.

## Relationship to Readiness Work

A readiness assessment often precedes Type 1. It identifies gaps in scope, risk, controls, and evidence. The assessment is not the examination. It is preparation. See [[15-SOC-2-Readiness-Assessment]].

A fictional tracker can help. [[27-Type-I-Readiness-Tracker]] describes a practical tracking structure. See also [[19-SOC-2-Examination-and-Remediation]] for remediation after findings.

## Limitations

This note explains Type 1 in original words. It does not reproduce official standards. It does not assert an unverified revision label. The fictional example uses invented companies and people. Readers should confirm engagement details from their auditor.

## Summary

A SOC 2 Type 1 report evaluates control design at a specific date. It confirms that controls are suitably designed and placed in operation. It does not test operation over time. It requires scope, risk assessment, documented controls, and proof of placement. It is useful for new systems and as a step toward Type 2.

## A Detailed Type 1 Work Program

A provider can run an internal work program before the auditor arrives. The program mirrors the engagement without claiming to be one.

Step one. Confirm the engagement agreement. Write down the report type, the target date, and the categories. Confirm that the customer's requirement matches.

Step two. Freeze the scope draft. Name the system, the boundary, the components, and the exclusions. Compare it with the architecture diagram.

Step three. Complete the risk register. Confirm that each selected category has risks. Assign an owner and a response to each.

Step four. Complete the control matrix. Confirm that every criterion has a control. Confirm that every control has an owner and named evidence.

Step five. Approve policies. Check the approval date and the approver. Publish them where staff can find them.

Step six. Implement technical controls. Export configurations. The export should carry a date and a source name.

Step seven. Confirm placement in operation. A control that exists only in a document is not ready. Find one real instance of each control.

Step eight. Draft the system description. Include CUECs and subservice treatment.

Step nine. Run a walkthrough with a peer. Ask the control owners to explain their controls. Note any mismatch.

Step ten. Close gaps. Verify each closure with evidence.

This program produces a readiness state. It does not produce an opinion. Only the auditor can issue the report.

## Common Type 1 Findings

Type 1 findings usually concern design rather than operation. Several patterns appear often.

A missing risk link is common. A control exists but no risk explains why. The auditor may ask what the control addresses.

A missing owner is common. A policy names a team rather than a person or role. The team may not know who acts.

A scope mismatch is common. The system description includes a component that is not examined. Or it excludes a component that handles customer data.

A stale policy is common. The approval date is old. No review record exists.

A placement gap is common. A control is described but had not started by the as-of date. A planned control is not an operating control.

Each finding has a practical fix. Add the risk link. Name an owner. Correct the description. Review the policy. Deploy the control and record the date.

## Reading a Type 1 Report

A reader should follow a short sequence.

Read the opinion first. Note whether it is clean or qualified.

Read the as-of date. A report based on a date far in the past may not be useful.

Read the categories. Confirm that the ones you need are present.

Read the system description. Compare it with the service you plan to buy.

Read the CUECs. Assign each to an owner.

Read the subservice disclosures. Note any carve-out.

Ask about the next report. A provider should have a plan for Type 2.

## Transitioning to Type 2

A Type 1 report is often a step. The next engagement tests operation over a period.

The transition needs planning. Start evidence collection immediately. Do not wait until the period ends. A record created at the last minute lacks context.

Keep the control set stable. Frequent changes make sampling difficult. Necessary changes should be recorded.

Review the Type 1 findings. Any design gap should be closed before the period begins.

Set the period length with the customer in mind. A customer that requires twelve months should be told early.

A bridge letter may cover the gap between Type 1 and the next report. It is limited. It is not a substitute.

## Detailed Type 1 Evidence Examples

A provider often asks what "proof of placement" looks like. The following fictional examples help.

Policy approval. A document named Access Policy shows version 1.2. It has an approval date, an approver name, and a review date. The approver is the chief executive. The date is before the as-of date.

Configuration export. A file from the identity platform lists administrative roles. Each role shows that a second factor is required. The export names the source system and the export time.

Risk register. A spreadsheet lists fourteen risks. Each has an owner, a likelihood, an impact, and a response. Two review dates appear in the header.

Control matrix. A table links criteria to controls. One row links the MFA control to a security criterion. It names the owner and the configuration export.

Training record. A platform export shows that eight of nine staff completed security training before the as-of date. The ninth is scheduled. The provider notes this in the readiness tracker.

System description. A document names the application, database, portal, and operations team. It states the as-of date. It lists four CUECs and one carved-out vendor.

Walkthrough note. A peer reviewer records that the control owner explained the backup procedure. The note includes the date and the questions asked.

Each item is simple. Together they show a control system that exists. That is what Type 1 tests.

## Why the As-of Date Matters

The as-of date is not a formality. It defines the boundary of the opinion.

A control implemented after the as-of date is not covered. A provider cannot assume it counts. The next engagement will cover it.

A control retired before the as-of date is not covered. The description should not list it.

A policy reviewed after the as-of date does not support the earlier date. The record should show the state at the date.

A customer should compare the as-of date with the date they need evidence. A gap should be raised. A bridge letter may help, but it is limited.

## A Type 1 Decision Scenario

Riverbend Retail is a fictional customer. It asks Northstar Analytics, LLC for SOC 2 evidence. Northstar is eight months old. It has a Type 1 report with an as-of date six weeks ago.

Riverbend's security team reads the report. The categories are security and availability. The team needs confidentiality for customer contact data. The report does not cover it.

Riverbend asks Northstar to add confidentiality in the next engagement. It also asks how contact data is protected in the meantime. Northstar provides a written explanation and an encryption configuration export.

Riverbend accepts the Type 1 as a baseline. It sets a condition that a Type 2 with confidentiality must arrive within twelve months. This decision is recorded in a memo.

The scenario shows how a reader can use a limited report honestly. The report did not need to cover everything. The gap was identified and managed.

## Questions to Ask About a Type 1 Report

What is the as-of date? The answer sets the time boundary.

Which categories are in scope? The answer sets the topic boundary.

What system does the description cover? The answer sets the component boundary.

Were any controls planned but not implemented? The answer affects placement.

Are CUECs listed? The answer affects the customer's duties.

Are subservice organizations disclosed? The answer affects the dependency chain.

What is the plan for Type 2? The answer shows whether operating evidence is coming.

## Common Misconceptions Revisited

A Type 1 report is not a short Type 2. The tests differ.

A clean Type 1 opinion does not mean controls worked all year. It means they were designed and placed in operation.

A Type 1 report is not a certification. It is a report with an opinion.

A Type 1 report does not remove the customer's own duties. CUECs still apply.

A Type 1 report does not assert a criteria edition from memory. The report states its basis.

## Governance Around Type 1

Management should treat Type 1 as a project. A project needs a sponsor, a manager, and a schedule.

The sponsor is usually an executive. The sponsor approves scope and resolves disputes. The manager is often the compliance lead. The manager tracks tasks and evidence.

A weekly status meeting works. The meeting reviews the tracker. It closes blockers. It records decisions. Minutes become evidence of oversight.

Control owners should attend when their tasks are due. A control owner who does not understand the control will struggle in the walkthrough.

The auditor should receive a single point of contact. Multiple contacts can send conflicting information. A coordinator prevents this.

At the end, management should review the final report. The review should record acceptance and any follow-up actions. This closes the project and starts the operating phase.

## Limitations of Type 1 Evidence

Type 1 evidence has clear limits. A configuration export shows a setting at a moment. It does not show that the setting stayed.

A policy approval shows intent. It does not show that staff followed the policy.

A risk register shows analysis. It does not show that responses worked.

A customer should treat Type 1 as a baseline. The operating story comes from Type 2. A provider should not overstate what the report proves.

## Comparing Type 1 With Readiness Work

A readiness assessment and a Type 1 examination are different. A readiness assessment is performed by a consultant or an internal team. It produces findings and recommendations. It does not produce an opinion.

A Type 1 examination is performed by an independent CPA firm. It produces a report with an opinion. The report is restricted.

A provider can use readiness work to prepare for Type 1. The readiness tracker lists tasks. The Type 1 work program confirms them. The sequence is practical.

A customer should not confuse the two. A readiness letter is not a SOC 2 report. It describes preparation.

## Limitations of the Date Approach

A point-in-time view has value and limits. It shows design at a moment. It does not show the path leading to that moment or the path after.

A control may have been implemented the day before the as-of date. It still counts as placed in operation. A customer may want more history.

A control may have been weak for months before the date and fixed just in time. The Type 1 opinion does not describe that history.

These limits are not flaws. They are the defined scope of the engagement. A customer that needs history should request Type 2.

## Questions Readers Ask

Is a Type 1 report enough for a security review? It can be a baseline. It does not show operation.

Can a Type 1 report be shared publicly? It is restricted. Use SOC 3 for public communication.

Does a Type 1 report name exceptions? Design gaps may be described. Operating exceptions are not tested.

Does a Type 1 report include CUECs? Yes, when they apply.

Does a Type 1 report cover vendors? Yes, through treatment disclosure.

Does it assert a criteria edition from memory? No. The report states its basis.

## Summary Revisited

A Type 1 report answers a design question at a date. It requires scope, risk, controls, and placement. It is faster than Type 2. It gives a baseline. It does not show sustained operation.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
