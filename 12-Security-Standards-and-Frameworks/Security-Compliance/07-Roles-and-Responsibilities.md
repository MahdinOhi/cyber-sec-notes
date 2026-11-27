---
title: Roles and Responsibilities in Security Governance
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - roles
  - responsibilities
  - raci
  - ownership
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - NIST Cybersecurity Framework 2.0
  - ISACA COBIT
---

# Roles and Responsibilities in Security Governance

> [!info]+ Key idea
>
> Security fails when a task has no owner or two owners. Define each role by the decisions it makes, the artifacts it produces, and the escalation path it uses, then record the assignments in a matrix that survives staff changes.

## Why explicit roles matter

A control is only as reliable as the person responsible for it. A policy may say that access reviews happen quarterly, but if nobody is named, the review happens when someone remembers. A risk register may list an owner as "IT," which is not a person and cannot be held to a date. Explicit roles convert intentions into duties that can be assigned, measured, and escalated.

Roles also clarify authority. A service desk analyst may reset a password but may not approve an exception to the password standard. A control owner may implement a treatment but may not accept a risk above appetite. When authority is unclear, people either act beyond their remit or wait for permission they do not need. Both outcomes are slow and hard to defend later.

This note describes the common security roles and how they fit together. It builds on [[06-Security-Governance-Structure]] and supports [[08-Risk-Ownership-and-Appetite]]. The examples use a fictional organization so no real person is implied.

## The role catalog at a glance

The table below groups roles by the kind of work they do. A person may hold more than one role, but each role should have one named holder at any time.

| Group | Roles | Main output |
|---|---|---|
| Governing | Board, executive sponsor, steering committee | Direction, appetite, decisions |
| Leading | CISO, security manager, program manager | Program, strategy, reporting |
| Risk | Risk manager, risk owner, control owner | Register, treatments, assurance |
| Asset and data | Asset owner, data owner, system owner, custodian | Inventory, classification, protection |
| Operations | Identity administrator, operations analyst, incident commander | Daily controls, alerts, response |
| Assurance | Internal auditor, compliance analyst, privacy officer, legal counsel | Tests, evidence, legal interpretation |
| Support | Change manager, vendor manager, human resources, end users and their managers | Process inputs and adherence |

The groups are not a hierarchy of importance. A control owner in operations is as essential to the outcome as a board member. Governance works when each link performs its part.

## Governing roles

The board of directors, or an equivalent body, approves the risk appetite statement and receives material risk reporting. It does not manage controls. Its responsibility is to make sure the organization has a credible security program and an accountable executive. A board that only receives a slide deck once a year cannot tell whether the program is working.

The executive sponsor is a senior leader with authority across the business units that the program affects. The sponsor resolves conflicts between delivery deadlines and security requirements. When a launch is blocked by an open finding, the sponsor decides whether to delay, accept a controlled risk, or add a compensating control. This role must be senior enough that its decision is final.

The steering committee is a group, not a person, but it functions as a role in the matrix. It makes cross-functional decisions and records them. Its charter defines who attends and what it can decide. See [[06-Security-Governance-Structure]] for the forum design.

## Leading roles

The chief information security officer (CISO) owns the security program. Duties include maintaining the risk assessment process, publishing standards, reporting exposure, advising the sponsor, and ensuring that controls are operated. The CISO usually does not operate every control. The role is accountable for the program, not responsible for each task.

A security manager or program manager handles execution of the program: coordinating projects, tracking remediation, preparing committee papers, and maintaining the registers. In a small organization the CISO performs this work directly. In a larger one the distinction matters because the CISO needs time for leadership and external reporting.

A security architect designs controls for new systems and reviews designs that introduce new data flows. This role is technical and advisory. It should be involved early in projects, when changes are cheap, rather than at the end as a reviewer who can only say no.

## Risk roles

A risk manager maintains the methodology and the risk register. Duties include running assessment workshops, checking that scores follow the approved method, tracking treatment progress, and preparing risk reporting. The risk manager facilitates but does not own individual risks. This separation prevents the register from becoming a record of one person's opinions.

A risk owner is accountable for a specific risk. The owner is usually the manager whose objective the risk threatens, not a security specialist. This is deliberate. The person who owns the business outcome is the person best placed to decide what level of risk is acceptable and to resource the treatment. [[08-Risk-Ownership-and-Appetite]] explains the decision rights in detail.

A control owner is accountable for a specific control. Duties include ensuring the control is implemented, setting its baseline, arranging testing, and reporting failures. A control owner may own several controls, and a control may have a technical operator who performs the daily work. The owner is accountable; the operator is responsible.

> [!note]+ Owner versus operator
>
> Accountable means answering for the outcome. Responsible means doing the work. One person can be both, but writing both names makes escalation clearer when something fails.

## Asset and data roles

An asset owner is accountable for a system or asset. The owner decides what the asset is for, who may use it, and what happens when it is retired. Because the owner understands the business purpose, they can judge whether a proposed control breaks a required function. Asset owners approve many exceptions.

A data owner is accountable for a particular data set or data class. Duties include classification, approval of access, retention decisions, and response to requests from individuals. Data owners often sit in business functions rather than information technology. A customer records data owner might be the head of customer service.

A system owner or custodian operates the technical environment. The custodian implements backups, patching, monitoring, and configuration on behalf of the owner. In cloud environments the organization may not control the underlying hardware, but it still owns configuration and data. The role does not disappear because infrastructure is outsourced.

Data processors and service providers act on instructions from the organization. Their duties are set by contract. They do not decide the organization's classification or retention rules. [[09-Third-Party-Risk]] covers how to manage them.

## Operations roles

An identity and access administrator creates and removes accounts, assigns roles, and maintains groups. This role is powerful and needs checks: a second person should approve privileged grants, and all changes should be logged. A common separation is between the person who requests access, the manager who approves it, and the administrator who implements it.

A security operations analyst monitors alerts, investigates initial signals, and escalates events that meet defined criteria. The analyst does not decide to declare a major incident alone. The decision is governed by the incident policy and usually belongs to an incident commander.

An incident commander takes charge during a significant incident. Duties include forming the response team, making containment decisions, coordinating communications with legal and leadership, and recording the timeline. The commander has authority to act within the incident policy and to escalate decisions that exceed it. The role is temporary and assigned when an incident is declared.

A vulnerability manager runs scanning, triages findings, and tracks remediation against the approved timeframes. This role coordinates with system owners, who perform the actual patching. [[18-Vulnerability-Management-Policy-Template]] describes the policy side of this work.

## Assurance and support roles

An internal auditor tests controls independently and reports findings to leadership. The auditor does not design or operate the controls they test. This independence is the core value of the third line. An auditor may review evidence and interview staff, then issue a finding with a cause and a recommendation.

A compliance analyst maintains the obligation register, maps requirements to controls, and prepares examination evidence. The analyst works closely with legal counsel but does not give legal advice. A privacy officer focuses on personal data obligations and may be a separate role or part of compliance depending on the organization.

Legal counsel interprets laws and contracts and decides questions of applicability. Counsel also reviews notification decisions during incidents. Security staff should consult counsel early rather than presenting a finished plan for approval.

A change manager controls the change process, ensuring that changes are reviewed, approved, tested, and recorded. A vendor manager owns supplier relationships, including security due diligence and contract clauses. Human resources owns joiner, mover, and leaver processes and is a key input to access control. End users and their managers are responsible for following policy and reporting problems. A user who notices a suspicious message and reports it is performing a security control.

## Decision rights and RACI

A RACI matrix assigns four actions to each task: responsible, accountable, consulted, and informed. The value is in the discussion needed to fill it in. Organizations often discover that two people thought the same person was accountable, or that nobody was.

The following flow shows how an access request moves through roles. It illustrates why the matrix matters in daily work.

```mermaid
flowchart TD
  U["User requests access"] --> M["Manager approves business need"]
  M --> A["Identity administrator implements"]
  A --> O["Asset owner confirms classification"]
  O --> L["System logs the change"]
  L --> R["Quarterly review by control owner"]
  R --> X["Exception or removal decision"]
```

Each step has a named role. If the manager approval is missing, the administrator should not proceed. If the asset owner is unavailable, a deputy is named. The flow is recorded in a procedure, and the RACI matrix states who is accountable for the overall control.

| Task | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Access grant | Identity administrator | Asset owner | User manager | Control owner |
| Risk acceptance | Risk manager | Executive sponsor | CISO, legal | Steering committee |
| Control test | Internal auditor | Audit lead | Control owner | CISO |
| Incident declaration | Security analyst | Incident commander | Legal counsel | Leadership |

A rule for RACI matrices: one accountable role per row. If two names appear, split the task into two rows. If no name appears, the task is not owned.

## Separation of duties

Separation of duties means that no single person can perform and conceal an unauthorized action. It applies especially to access grants, payments, changes, and log management. A common pattern requires a requester, an approver, and an implementer to be three different people. In small teams this is not always possible, so compensating measures are used, such as after-the-fact review by a manager.

Separation should be applied in proportion to risk. Requiring three approvals for a low-risk change slows work without reducing exposure. Identify the actions where a single person could cause serious harm and separate those. Document the compensating measure where full separation is not possible.

> [!warning]+ Do not confuse rotation with separation
>
> Rotating staff through a role does not separate duties. It gives more people the same power. Separation requires different people for different steps of one action.

## Roles as machine-readable data

Role assignments become more useful when stored as data. The fictional YAML below links a control to its owner, operator, and approver.

```yaml
control:
  id: CTL-021
  objective: "Administrative access requires a second factor"
  accountable: ciso
  responsible: identity-manager
  consulted: [asset-owner, legal-counsel]
  informed: [steering-committee]
  operator: identity-administrator
  deputy: identity-operations-lead
```

A script can check that every control has an accountable role and a deputy, and that the roles are defined in a role catalog. It can also produce a report of controls owned by a person who is leaving. This is a practical use of structured role data during staff changes.

## A fictional assignment in practice

In Northwind Example Ltd, the customer database is an asset owned by the head of customer service. The data is classified confidential by the data owner, who is the same person in this small organization. The system custodian is the platform team. The control owner for database access is the identity manager. The identity administrator implements grants. The service desk lead is the deputy.

When an engineer needs temporary access to investigate a fault, the engineer's manager requests it, the asset owner approves the scope and duration, and the identity administrator implements a time-limited grant. The change is logged. At the end of the period the access is removed automatically. The quarterly review is performed by the control owner, and the internal auditor samples the result once a year.

This works because each role knows its limit. The administrator cannot approve their own access. The asset owner cannot implement it. The auditor cannot change the record. When a gap appears, the steering committee assigns it rather than letting staff improvise.

## Common mistakes and limitations

- Listing departments instead of named roles in a register.
- Assigning accountability to a committee, which cannot answer for an outcome.
- Giving the CISO accountability for every risk, which removes business ownership.
- Creating roles without authority to perform the duties.
- Letting the implementer approve their own work.
- Failing to name deputies, so controls stop during leave.
- Never reviewing role assignments after staff changes.
- Treating a RACI matrix as a one-time document rather than a living record.

Roles are a model, not a perfect description of real work. People improvise, and small organizations combine roles out of necessity. The test is whether a critical task would still be performed correctly if the usual person were absent. If not, the assignment needs a deputy and a written procedure.

## Role descriptions and onboarding

A role list is not enough. Each role needs a short written description that a new holder can read on the first day. The description should state the purpose of the role, the decisions it can make, the records it must produce, the forums it attends, the escalation contacts, and the limits of its authority. One page is usually sufficient. Longer documents are not read.

Onboarding should connect the person to the registers they will maintain. A new control owner should be shown their controls, the evidence currently on file, the last test result, and any open findings. A new risk owner should be walked through their risks and the appetite thresholds. This turns an abstract assignment into an understood duty.

Role descriptions should be reviewed with the role holder. The person who performs the work often knows that a stated duty is impossible because a system does not provide the needed record. That feedback improves the description and may reveal a control gap. Record the review date so the document does not silently age.

## Accountability in cross-functional work

Most security work crosses teams. Patching requires a system owner and a change manager. Incident response requires technical staff, legal counsel, and communications. Access review requires a manager, an administrator, and an asset owner. Cross-functional work is where accountability most often disappears, because each participant assumes another is leading.

The fix is to name one accountable role for the whole activity, even when many teams contribute. That role does not perform every step but owns the outcome and chases missing inputs. In the RACI model this is the single accountable entry. If the activity is too large for one person, break it into subactivities, each with its own accountable role.

Escalation paths should be written for the moments when a participant does not respond. A control owner waiting three weeks for an approval should know where to go. The path usually runs from the participant's manager to the executive sponsor. Publishing the path makes escalation normal rather than personal.

## Outsourced and shared roles

Outsourcing does not remove roles; it moves them. When an organization uses a managed service provider for monitoring, the provider's analysts become operators, but the organization still owns the risk and the control. A named internal role must remain accountable for the control and for reviewing the provider's output. Without this, the organization cannot answer an examiner who asks who owns the control.

Shared services create a similar pattern. A group that serves several business units needs a clear agreement about who is accountable for each control. The agreement should state which unit owns the data, which owns the system, and which monitors the control. Review it when a unit joins or leaves.

Contractors and temporary staff can hold roles, but their assignments should have end dates. A contractor who implements a control should hand over the evidence and the access before leaving. The leaver process in human resources should trigger a role review, not just an account disablement. [[09-Third-Party-Risk]] covers supplier arrangements in depth.

## Role review cadence and evidence

Role assignments should be reviewed on three triggers: a staff change, an organizational change, and a scheduled annual review. The review checks that every control and risk still has an owner, that deputies are current, and that no one holds conflicting duties. The result is a dated record, which is itself governance evidence.

A useful report lists controls whose accountable role is vacant, exceptions approved by a role that no longer exists, and risks whose owner has changed without a handover. These are common after restructuring. Catching them early prevents a long period during which nobody is responsible.

Evidence of role governance includes role descriptions with review dates, assignment records, RACI matrices with versions, minutes showing decision authority, and training completion. An examiner may sample one control and ask who owned it at a past date, so historical assignments should be retained. Version control on the assignment record is enough.

## Roles in an incident timeline

An incident shows the role map under pressure. A security operations analyst detects an event and performs initial triage. The analyst checks the criteria in the incident policy and escalates. The incident commander assumes control, assigns a technical lead, a communications lead, and a recorder. Legal counsel advises on notification duties from the obligation register. The system owner decides whether a service can be isolated without causing unacceptable harm. The executive sponsor is informed when the incident may become material. After containment, the control owner updates affected controls and the risk owner revises residual risk. The internal auditor later tests the response against the policy.

This sequence works only if each person has practiced the role. Tabletop exercises are the simplest way to practice without real harm. Walk through a fictional scenario, ask each role holder what they would do, and note where authority was unclear. Fix the gaps in the role descriptions and the incident procedure, not in a verbal debrief that nobody records.

## Roles in small organizations

Small organizations cannot always fill every role described here. A single person may own several controls, and the CISO may also perform operations. This is acceptable if the limits are explicit. The key rule is that nobody should audit their own work. When the security team is one person, independent testing can come from an external auditor or from a manager outside the function.

Combine roles carefully. Pairing a risk manager with a control owner can bias the register toward the controls that person operates. Pairing an identity administrator with an approver removes separation of duties. Pairing a CISO with an incident commander is common and reasonable, provided someone else records the timeline and reviews the decision. Write the combination down and name a compensating check. As the team grows, split the combinations that cause the most friction.

Small teams also depend more on deputies. A single-person function on holiday can stop all security decisions. Name a deputy for each critical role and give that person access to the registers and the authority to act. Test the arrangement once a year with a short scenario. A deputy who cannot find the risk register is not yet a deputy.

## Summary

Define roles by decisions and outputs, not by job titles alone. Separate governing, leading, risk, asset, operations, and assurance duties. Give every control one accountable owner and a named deputy. Use a RACI matrix to make authority visible, and apply separation of duties where one person could cause serious harm.

> [!success]+ Key takeaways
>
> One accountable owner per control and risk. Name a deputy for each. Separate request, approval, and implementation. Store role assignments as data so staff changes can be checked. Review the matrix when the organization changes.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-39, Managing Information Security Risk](https://csrc.nist.gov/pubs/sp/800/39/final) — NIST. Accessed 2026-11-27.
- [ISACA COBIT resources](https://www.isaca.org/resources/cobit) — ISACA. Accessed 2026-11-27.
- [CISA Cybersecurity Careers and Resources](https://www.cisa.gov/cybersecurity-careers) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
