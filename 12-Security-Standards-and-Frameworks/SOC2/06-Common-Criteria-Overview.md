---
title: Common Criteria Overview
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - common-criteria
  - governance
  - internal-control
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# Common Criteria Overview

> [!info]+ Key idea
>
> The Common Criteria apply to every SOC 2 engagement. They describe how an organization governs, communicates, assesses risk, monitors, and applies controls. The five categories add topic-specific goals on top of this foundation.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. The Common Criteria areas are explained in original words.

## Introduction

A SOC 2 examination never evaluates only technical controls. It also asks how the organization manages itself. Management quality determines whether controls stay effective over time. A firewall rule configured once can drift. A backup job can fail silently. An access review can be skipped. Governance is what keeps these activities alive.

The Common Criteria capture this management layer. They form the part of the Trust Services Criteria that applies to every engagement. No matter which categories a provider selects, the auditor evaluates the Common Criteria.

This note explains the Common Criteria as a set of management areas. The descriptions are paraphrases. Official text is not reproduced. Readers should consult the official AICPA & CIMA material for exact wording.

## The Five Areas

The Common Criteria are commonly described as five areas. Each area addresses a question about the control program.

The control environment asks whether the organization takes its obligations seriously. Communication and information ask whether the right information flows to the right people. Risk assessment asks whether the organization knows what could go wrong. Monitoring asks whether the organization checks that controls work. Control activities ask whether suitable controls are selected and applied.

The diagram below shows the areas as a cycle. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Control environment"] --> B["Communication and information"]
  B --> C["Risk assessment"]
  C --> D["Control activities"]
  D --> E["Monitoring"]
  E --> A
  E --> F["Deficiencies and remediation"]
  F --> C
```

Read the diagram as a loop. The control environment sets the tone. Communication carries objectives and duties. Risk assessment identifies what needs attention. Control activities address the risks. Monitoring checks the result. Deficiencies feed back into risk assessment. This loop shows why governance is continuous rather than a one-time project.

## Area One: Control Environment

The control environment is the foundation. It includes integrity, ethical values, commitment to competence, governance structure, and assignment of authority.

A strong control environment starts with leadership. Managers must show that controls matter. If leaders bypass rules, staff will follow. If leaders fund the program and review results, staff will take it seriously.

Roles must be clear. Someone must own the control program. Someone must own each control. Someone must report problems. Someone must approve remediation. Vague ownership is a common weakness.

Competence matters. People who operate controls need the right skills. A security analyst who cannot read a log cannot review it meaningfully. Training records support this area.

The organization should define what it expects. A code of conduct and a security policy express expectations. Policies alone are not enough. They must be communicated and enforced. See [[18-SOC-2-Policy-and-Evidence-Collection]].

In a fictional example, Northstar Analytics, LLC names a security lead who owns the control program. The chief executive reviews a quarterly control report. Each control has a named owner. These facts show a functioning control environment.

## Area Two: Communication and Information

This area addresses information flow. An organization must produce or obtain information that supports its controls. It must communicate responsibilities. It must provide channels for reporting problems.

Internal communication includes policy publication, training, and team meetings. Staff should know which policies apply to them. They should know how to report a suspected incident. They should know who to ask when a control is unclear.

External communication includes commitments to customers. A service level agreement is a form of communication. The system description is another. The privacy notice is a third. The organization should ensure that external statements match what it actually does.

Information quality matters. A control report that no one trusts will not drive action. The organization should define how information is generated, checked, and retained.

A whistleblower or concern channel is a practical mechanism. Staff and partners need a safe way to raise issues. The channel should be documented and monitored.

In the fictional Northstar example, security policies live in a central knowledge base. New hires acknowledge them during onboarding. A shared mailbox receives incident reports. The operations team publishes a monthly uptime summary. These are concrete communication controls.

## Area Three: Risk Assessment

Risk assessment turns uncertainty into decisions. The organization sets objectives. It identifies risks that could block those objectives. It analyzes likelihood and impact. It chooses responses.

Objectives come from the selected categories. If availability is in scope, the objective may be to keep the service available as promised. Risks then include hardware failure, software defects, and configuration errors.

Identification should be systematic. Workshops, architecture reviews, incident history, and threat intelligence all help. A risk register records the results. The register should list the risk, its owner, its analysis, and the chosen response.

Analysis need not be complex. A simple scale for likelihood and impact can work. The key is consistency. The same scale should be used across risks.

Responses include reducing risk, accepting risk, avoiding risk, and sharing risk. Reducing risk means applying controls. Accepting risk means acknowledging it and monitoring. Avoiding risk means changing the plan. Sharing risk means transferring part of it, as with insurance or a vendor.

Risk assessment is not a one-time event. New features, new vendors, and incidents change the risk picture. The organization should reassess on a schedule and after major changes. See [[17-SOC-2-Risk-Assessment-and-Control-Design]].

> [!important]+ Link to evidence
>
> An auditor will ask for the risk register and the review records. A register created one week before the audit is weak evidence. A register with dated review history is stronger.

## Area Four: Control Activities

Control activities are the policies and procedures that address risk. This area covers selection and deployment.

Selection means choosing controls that fit the risk. A control that does not address the risk is wasted effort. A control that addresses the wrong risk creates false comfort.

Deployment means putting controls into practice. Policies must be approved. Procedures must be written. Systems must be configured. People must be trained.

Control activities include a wide range of mechanisms:

- Approval and authorization of changes.
- Segregation of duties so that one person cannot complete a risky act alone.
- Reconciliation and comparison of records.
- Physical controls over equipment.
- Logical access controls over systems.
- Review of performance and exceptions.

Segregation of duties deserves attention. If one person can create a vendor, approve a payment, and erase the log, the control environment is weak. Splitting these duties reduces risk.

Control activities should be documented. The control matrix is the common tool. It links criteria, risks, controls, owners, and evidence. See [[21-SOC-2-Control-Matrix]].

## Area Five: Monitoring

Monitoring checks whether controls work. It turns a static design into a living program. Without monitoring, drift goes unnoticed.

Monitoring activities include the following:

- Continuous checks, such as alerts for failed backups.
- Separate evaluations, such as internal audits.
- Deficiency tracking and remediation.
- Management review of control reports.
- Trend analysis over several periods.

Continuous checks operate during normal work. A monitoring dashboard that shows backup status is an example. Separate evaluations are periodic and independent. An internal audit team or a designated reviewer performs them.

Deficiencies must be tracked. A deficiency is a gap between the intended control and actual performance. The organization should record the gap, assess its severity, assign an owner, and set a due date. Remediation should be verified, not assumed.

Monitoring evidence includes meeting minutes, dashboard exports, ticket records, and remediation logs. The auditor samples these records in a Type 2 engagement. See [[19-SOC-2-Examination-and-Remediation]].

## How Common Criteria Relate to the Five Categories

The Common Criteria and the categories are not separate programs. They work together.

The Common Criteria describe the management system. The categories describe the objectives for specific topics. The management system produces controls. Those controls address both management goals and topic goals.

For example, risk assessment is a Common Criterion area. The availability category adds risks about uptime. The security category adds risks about unauthorized access. One risk register can cover both. One control program can address both. The auditor evaluates whether the program covers all selected criteria.

This overlap is efficient. It also creates a trap. A provider may build a strong management system and assume the categories are covered. They are not automatic. Topic-specific controls are still required. See [[07-Security-Criterion]] through [[11-Privacy-Criterion]].

## Practical Example With Fictional Data

Northstar Analytics, LLC prepares for a SOC 2 Type 2 examination. It selects security and availability.

For the control environment, Northstar records that its chief executive approves the control matrix each year. Each control has an owner.

For communication, Northstar publishes policies in a central knowledge base. New hires acknowledge them. A shared mailbox receives incident reports.

For risk assessment, Northstar holds a risk workshop twice a year. It records twelve risks in a register. Each risk has an owner and a response.

For control activities, Northstar implements change approval, access review, and backup verification. Each activity has a procedure.

For monitoring, Northstar holds a monthly control meeting. The meeting produces minutes. Failed checks open tickets in a fictional tracker called TrackPoint. Tickets are closed after verification.

Harbor Assurance Group, LLP is the fictional auditor. It samples four months of meeting minutes and tickets. This example shows how management areas become testable evidence.

## Common Mistakes and Misconceptions

The first mistake is treating Common Criteria as paperwork. Documents matter, but operation matters more. An empty meeting template is not evidence of monitoring.

The second mistake is separating governance from technical work. The same people often handle both. The audit does not require separate departments. It requires clear duties.

The third mistake is copying risk language without analysis. A register full of generic risks does not help. Risks should describe the actual system.

The fourth mistake is ignoring remediation. Finding a gap is only useful if it gets fixed and verified.

The fifth mistake is asserting an unverified revision label. This vault avoids that claim.

## Relationship to Other Frameworks

The Common Criteria resemble internal control structures used in accounting and governance. NIST SP 800-53 Rev. 5 can supply specific controls. NIST Cybersecurity Framework 2.0 can organize the program around Govern, Identify, Protect, Detect, Respond, and Recover. CIS Controls version 8.1 can provide a prioritized baseline. These sources help build the program. They do not replace the SOC 2 examination.

## Limitations

This note is an original-language explanation. It does not reproduce official criteria text. It does not assert an unverified edition or publication year. The fictional example is invented. Readers should confirm exact requirements from the official source and from their auditor.

## Summary

The Common Criteria apply to every SOC 2 engagement. They cover control environment, communication and information, risk assessment, control activities, and monitoring. These areas form a continuous loop. They support the five topic categories without replacing them. Evidence must show real operation over time.

## Common Criteria in a Type 2 Engagement

A Type 1 engagement evaluates design. A Type 2 engagement evaluates operation. The Common Criteria appear in both, but the evidence differs.

For the control environment, a Type 2 reviewer looks for evidence of leadership involvement across the period. Meeting minutes with dates are useful. A single approval memo is not enough to show ongoing oversight.

For communication and information, the reviewer looks for records of ongoing communication. Policy acknowledgements from new hires, training sessions, and concern channel activity all help. A policy that was published once and never mentioned again looks weak.

For risk assessment, the reviewer checks review history. A register with two or three dated reviews is stronger than a register with one. A change in the risk picture should lead to an update.

For control activities, the reviewer samples operation. The sample may include access approvals, change tickets, and reconciliation records. Each record should fall inside the period.

For monitoring, the reviewer checks that issues were found and closed. Deficiency records with verification notes are important. A meeting minutes file with no action items suggests a shallow program.

The auditor often combines Common Criteria evidence with category evidence. One document may support both. An access review, for example, supports monitoring and security. That overlap is normal.

A provider should design evidence with this pattern in mind. Each recurring activity should leave a dated record. Each record should name an owner. Each gap should lead to a tracked action.

## Designing Evidence for Governance Controls

Governance controls produce softer evidence than technical controls. A firewall setting can be exported. A management review is harder to capture. The following practices help.

Write meeting minutes with consistent fields. Include the date, the attendees, the topics, the decisions, and the actions with owners. A template makes this easy. A reviewer can then sample minutes quickly.

Use a shared calendar for recurring reviews. The calendar entry shows the schedule. The linked document shows performance. Both together are stronger than either alone.

Record decisions, not just attendance. An attendance list shows that people met. A decision record shows that they governed.

Keep a deficiency log. Each entry should name the issue, the source, the owner, and the due date. Verification should be a separate field with its own date.

Preserve versions. A policy with revision history shows review. A file with no history cannot prove it changed.

Avoid retroactive edits. If a record is corrected, note the correction and the reason. Clean records build trust.

These practices apply to small organizations as well. The audit does not require a large team. It requires that work happens and leaves a trace.

## A Worked Governance Program for a Small Provider

The Common Criteria can look abstract. A worked example makes them concrete. The following program belongs to a fictional provider with twelve employees.

### Control Environment

The provider names a security lead. The lead owns the control program. The chief executive reviews a control report each quarter. Each control has a named owner. Roles are written in a one-page document. A code of conduct is published in the knowledge base.

These facts produce evidence. The role document has a date. The quarterly report has minutes. The code of conduct has an acknowledgement record. The auditor can sample each.

### Communication and Information

Policies live in a central knowledge base. New hires read them during onboarding. The onboarding checklist records completion. A shared mailbox receives incident reports. A monthly operations note summarizes service health.

The concern channel is documented. Staff know they can raise a problem without retaliation. Two fictional concerns were raised and closed last year. Both have records.

### Risk Assessment

The security lead runs a risk workshop twice a year. Participants include operations, support, and management. The workshop produces a register with fourteen risks. Each risk has a likelihood, an impact, a response, and an owner.

The register is reviewed after major changes. A new feature that uploads customer files triggered an update. The update record shows the date and the new risk.

### Control Activities

The provider selects controls for each risk. MFA addresses stolen credentials. Change approval addresses risky deployment. Restore testing addresses data loss. Access review addresses permission drift.

Each control has a procedure. The procedure names the action, the frequency, and the record produced. The control matrix links all of it.

### Monitoring

A control meeting happens monthly. The agenda covers open actions, recent incidents, and evidence gaps. Minutes record decisions. A deficiency log tracks issues to closure.

One deficiency involved late access reviews. The owner added a calendar reminder. The next two reviews were on time. The verification note closed the item.

### What the Auditor Sees

The auditor sees a coherent program. The same names appear across documents. Dates line up. Issues are explained. Nothing is hidden.

This example is fictional. A real program will differ. The pattern still holds. Governance means clear duties, communication, risk work, controls, and monitoring.

## Limitations of Governance Evidence

Governance evidence can be weak when it is created only for the audit. A minute template filled in at year end lacks context. A risk register written in one sitting looks different from one with review history.

A provider should build governance into normal work. Meetings should happen because decisions are needed. Reviews should happen because risks change. Records should be a byproduct.

Monitoring also has limits. A dashboard may show green while a control is ineffective. A meeting may happen without meaningful challenge. Auditors use interviews to test this. A reviewer should do the same.

## Common Mistakes in Governance Programs

A governance program can look strong on paper and fail in practice. Several patterns appear often.

The first pattern is meeting without decisions. A team gathers weekly and records attendance. No actions come out of the meeting. The minutes show activity but not governance. A reader should look for decisions and owners.

The second pattern is a risk register that never changes. The organization holds a workshop once. New features and vendors arrive. The register stays still. The auditor sees a stale document.

The third pattern is policy without communication. A policy is approved and stored. Staff never read it. An acknowledgement record would help. Training would help more.

The fourth pattern is monitoring without follow-through. A dashboard flags a failed backup. The alert is ignored. The issue stays open for months. Monitoring only works when someone acts.

The fifth pattern is ownership in name only. A control has an owner listed in a document. That person cannot describe the control. The auditor will notice during an interview.

The sixth pattern is copied language. A provider downloads a policy template and changes the company name. The text does not match the system. The mismatch appears during walkthroughs.

Each pattern has a practical fix. Require decisions in minutes. Review risks after change. Track acknowledgements. Assign alert owners. Confirm owners understand their controls. Write policies from the actual system.

These fixes are not complicated. They require discipline over time. That discipline is the real subject of the Common Criteria.

## How Governance Supports the Five Categories

The categories do not operate alone. Each depends on the management layer.

Security depends on governance because access rules need approval and review. A technical tool will drift without an owner.

Availability depends on governance because capacity and recovery need planning. A monitoring alert needs a person who can act.

Processing integrity depends on governance because validation rules change. A change to a rule needs review.

Confidentiality depends on governance because classification decisions need an owner. Data moves into new stores over time.

Privacy depends on governance because the notice must match practice. New features need privacy review.

A provider that ignores governance will struggle in every category. A provider that builds governance well can reuse it across categories. This is why the Common Criteria apply to every engagement.

## Governance Metrics That Help

Metrics make governance visible. A small set is enough.

Track the percentage of controls with a named owner. A low value means accountability gaps.

Track the on-time rate for recurring activities. A falling rate shows workload or scheduling problems.

Track the number of open deficiencies. A rising count may mean slow remediation.

Track the age of the oldest open deficiency. An old item may need escalation.

Track policy review completion. A stale policy is a governance weakness.

Track training completion. A low rate suggests poor communication.

These metrics are internal tools. They are not required outputs of a SOC 2 engagement. They help management run the program. They also produce natural evidence of oversight.

## Internal Audit and the Common Criteria

An internal audit function can strengthen governance. It performs independent checks before the external auditor arrives.

An internal audit may test a sample of controls. It may interview owners. It may check that evidence matches policy. The result is a report to management.

The external examiner may use internal audit work. The extent depends on the engagement. A provider should not assume internal work replaces external testing.

A small provider may not have a dedicated auditor. A peer review can serve a similar purpose. A manager from another team can check evidence. Independence matters more than title.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
