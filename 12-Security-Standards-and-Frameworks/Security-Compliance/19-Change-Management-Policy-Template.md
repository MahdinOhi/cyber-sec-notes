---
title: Change Management Policy Template
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - template
  - policy
  - change-management
  - configuration
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-53 Rev. 5
  - CIS Controls v8.1
  - NIST Cybersecurity Framework 2.0
---

# Change Management Policy Template

> [!info]+ Key idea
>
> A change management policy requires every significant change to a system to be requested, assessed, approved, tested, implemented, and verified. It prevents unauthorized changes from becoming hidden weaknesses.

## Purpose of this policy

Change management is the controlled process of modifying systems, configurations, and services. This policy sets the rules for that process. It sits under the information security policy in [[11-Information-Security-Policy-Template]] and supports the asset, baseline, and vulnerability policies in [[15-Asset-Management-Policy-Template]], [[05-Control-Objectives-and-Baselines]], and [[18-Vulnerability-Management-Policy-Template]].

The policy exists because change is a common cause of incidents. A firewall rule added for a test may never be removed. A patch may break an application. A new integration may expose data. Controlled change makes these events visible before they cause harm and provides a record when something goes wrong.

The goal is not to slow all work. Routine, low-risk changes should follow a light path. Significant or unusual changes need assessment and approval. The policy should define those paths clearly so teams do not bypass the process to meet a deadline.

> [!note]+ Standard change versus emergency change
>
> A standard change is pre-approved, repeatable, and low risk. An emergency change addresses an active incident or urgent vulnerability. Both are recorded; they differ in approval and timing.

## Scope and applicability

The policy applies to changes affecting in-scope systems and services. That includes configuration changes, software deployments, patches, network rules, access policy changes, infrastructure changes, and changes to supplier services. It includes changes made by staff, contractors, automation, and suppliers.

Changes to documents such as policies are governed by the document lifecycle in [[04-Policies-Standards-Procedures-and-Guidelines]], not by this policy. Changes to data as part of normal business work are not system changes. State the boundary to avoid confusion.

Emergency changes are in scope. A common failure is treating an emergency as an exemption from recording. The policy should require the record to be completed after the event, with the reason and the retrospective approval.

## Authority and references

Authority comes from the information security policy and the risk appetite. A regulator or contract may require specific change records; the obligation register records those duties. References include NIST SP 800-53 Rev. 5 configuration management controls, CIS Controls v8.1, and NIST Cybersecurity Framework 2.0. Summarize in original words and cite official sources.

## Roles and responsibilities

| Role | Responsibility |
|---|---|
| Change requester | Describes the change and its purpose |
| Change manager | Coordinates assessment, scheduling, and records |
| System owner | Approves changes affecting their system |
| Security reviewer | Assesses security impact and required tests |
| Implementer | Performs the change under the approved plan |
| Test owner | Verifies the change and the rollback |
| Risk owner | Accepts residual risk where impact cannot be removed |
| Internal audit | Samples changes for compliance |

Separation matters: the implementer should not approve their own significant change. For routine standard changes, a pre-approved template can allow the implementer to proceed within defined limits.

## The change lifecycle

The diagram shows the path from request to verified closure.

```mermaid
flowchart TD
  R["Request with purpose and scope"] --> T["Classify standard or emergency"]
  T --> A["Assess security and business impact"]
  A --> P["Approve or reject"]
  P --> I["Implement under the plan"]
  I --> V["Verify and test"]
  V --> S["Close with evidence"]
  S --> U["Update inventory and baseline"]
  U --> R
```

The last step is important. A change that alters a system should update the asset record and the baseline if needed. [[15-Asset-Management-Policy-Template]] explains why inventories decay; linking change closure to inventory update slows that decay.

## Policy statements

1. No significant change shall be made to an in-scope system without an approved change record.
2. Each change shall state its purpose, scope, systems affected, owner, and proposed time.
3. Changes shall be classified as standard, normal, or emergency using the defined criteria.
4. Security impact shall be assessed for every change, including effects on controls, baselines, data, and access.
5. An emergency change shall be recorded and retrospectively approved within a defined period.
6. Every change shall have an implementation plan and a rollback plan.
7. Changes shall be tested before and after implementation in a manner proportionate to risk.
8. Failed changes shall be rolled back or corrected and recorded with a cause.
9. Closure shall include verification evidence and updates to affected records.
10. Exceptions require CISO approval, a compensating control, and an expiry date.

## Full template

```text
DOCUMENT: Change Management Policy
ID: POL-009
TYPE: Policy
VERSION: <major.minor>
OWNER: Change Manager
APPROVER: CISO
APPROVED DATE: <YYYY-MM-DD>
EFFECTIVE DATE: <YYYY-MM-DD>
REVIEW CYCLE: 12 months
NEXT REVIEW: <YYYY-MM-DD>
CLASSIFICATION: Internal

1. PURPOSE
   <State why controlled change matters.>

2. SCOPE
   <Systems, configurations, services, and excluded activities.>

3. AUTHORITY
   <Reference higher policy and external duties.>

4. DEFINITIONS
   <Define change, standard change, normal change, emergency change, and rollback.>

5. ROLES AND RESPONSIBILITIES
   <Requester, manager, owner, reviewer, implementer, tester, auditor.>

6. CHANGE CATEGORIES
   <Criteria for standard, normal, and emergency.>

7. ASSESSMENT
   <Security, availability, data, and dependency checks.>

8. APPROVAL
   <Who approves each category and what evidence is required.>

9. IMPLEMENTATION AND ROLLBACK
   <Plan, timing, and failure handling.>

10. VERIFICATION AND CLOSURE
   <Tests, evidence, and record updates.>

11. EMERGENCY CHANGES
   <Authority, record, and retrospective review.>

12. EXCEPTIONS
   <Approver, compensating control, and expiry.>

13. EVIDENCE
   <Tickets, approvals, test results, and closure notes.>

14. ENFORCEMENT
   <Escalation for unauthorized changes.>

15. REVISION HISTORY
   <Version, date, author, change, approver.>
```

## Change categories

Categories set the approval path. A clear table is more useful than a paragraph.

| Category | Characteristics | Approval path |
|---|---|---|
| Standard | Pre-approved, repeatable, low risk | Template with no new approval |
| Normal | Unique, moderate or high impact | Owner and security review |
| Emergency | Active incident or urgent exposure | Commander or delegate, with retrospective review |

Standard changes should be a small, reviewed list. Common examples include routine user access changes under the access policy, scheduled certificate renewal, and deployment of a previously approved patch to a test environment. Each standard change has a template and a rule that says when it no longer applies.

Emergency changes are not a free pass. The authority to make one belongs to the incident commander or a named delegate. The record must state the reason and the risk accepted. A review at the next committee meeting checks whether the emergency was justified.

## Security assessment

Every change should answer a short set of security questions. Does it alter a control or a baseline? Does it change what data is stored or where? Does it open a network path or add an account? Does it affect logging or monitoring? Does it introduce a new supplier or dependency? A yes to any question triggers a deeper review.

The assessment should be recorded with the reviewer and date. A reviewer who says "no security impact" without evidence is not useful. Where a change creates a new risk, the risk register should be updated. [[08-Risk-Ownership-and-Appetite]] explains acceptance decisions.

> [!warning]+ Watch for control drift
>
> A change that temporarily disables a control often becomes permanent. Require a restore step and a verification date in the change record.

## Rollback and verification

A rollback plan describes how to return to the previous state if the change fails. It should be tested where practical and must be realistic. "Restore from backup" is not enough if the restore takes longer than the outages the organization can tolerate. Include who authorizes a rollback.

Verification confirms the change did what was intended and did not break controls. Methods include automated tests, configuration exports, log checks, and a sample transaction. Record the method and result. Closure without verification is how drift enters the estate.

## Ownership, approval, version control, review, exceptions, enforcement

The change manager owns the policy and the CISO approves it. System owners and the service desk should be consulted because they live with the process. Use major dot minor versioning and review annually and after a change-related incident.

Exceptions require CISO approval, a compensating control such as increased monitoring, and an expiry. Enforcement focuses on unauthorized changes: a change found during discovery that has no record is a finding. Track repeat offenders by team, and fix the process if the rule is impractical.

## A fictional example

Northwind Example Ltd classifies operating system patch deployment as a standard change when the patch is on the approved list and the target is a non-critical server. A new web service release is a normal change requiring owner and security review. During an incident, the commander authorizes an emergency firewall rule change with a two-hour expiry. The change ticket records the reason, the authorizer, and the expiry. The rule is removed automatically and the removal is verified. At the next committee meeting, the emergency is reviewed and the team agrees to add a pre-approved emergency rule template to reduce future improvisation.

## Mapping and related documents

The policy aligns with NIST SP 800-53 Rev. 5 configuration management controls and CIS Controls v8.1. It references the asset, baseline, vulnerability, and incident policies. [[18-Vulnerability-Management-Policy-Template]] uses the emergency path for urgent patches; [[17-Incident-Response-Policy-Template]] supplies the commander who authorizes emergency work.

## Implementation checklist

1. Define the three categories with examples.
2. Approve the list of standard changes.
3. Assign security reviewers by system type.
4. Add rollback and verification fields to the ticket template.
5. Set the retrospective review deadline for emergency changes.
6. Link closure to inventory and baseline updates.
7. Record approval and set the review date.

## Measuring effectiveness

Track the percentage of changes with complete records, the number of unauthorized changes found by discovery, the percentage of emergency changes reviewed on time, the rollback rate, and the count of changes closed without verification. A high rollback rate may mean testing is weak. A rising number of unauthorized changes suggests the process is too slow for real work.

## Common mistakes and limitations

- Treating every change as an emergency.
- Letting implementers approve their own normal changes.
- Omitting rollback plans.
- Closing before verification.
- Forgetting to update the inventory and baseline.
- Recording emergency changes late or not at all.

A change process cannot prevent a bad decision. It makes decisions visible and reversible. Keep it proportionate: a process that is slower than the work will be bypassed. [[01-Governance-Risk-and-Compliance]] connects change decisions to governance oversight.

## How change control developed

Change control grew out of maintenance engineering. Original system changes were documented so that a later engineer could understand what had been altered. Information technology teams adopted the idea and added approval when outages showed that untested changes were a major cause of disruption. The formal change advisory board became common in large operations.

Security later added its own questions to the same process. A change could alter a control, open a network path, or expose data, so a security reviewer joined the assessment. This is why a modern change record has both operational and security questions. The two are not competing; they examine the same action from different angles.

Current practice is moving toward automation for routine changes. Infrastructure as code and deployment pipelines make many changes repeatable and testable, which supports a standard path. The policy should recognize this: a well-tested automated deployment can be a standard change, while a one-off manual change to the same system may need review. The risk lies in the action, not in whether a human typed the commands.

## Change records as data

Structured change records make metrics possible. The fictional example below shows the fields a script could check.

```json
{
  "change_id": "CHG-0271",
  "category": "normal",
  "purpose": "Deploy an approved application release",
  "systems": ["AST-0142"],
  "requester": "app-release-manager",
  "owner_approved": true,
  "security_reviewer": "security-architect",
  "rollback_plan": true,
  "verification_method": "rescan-and-smoke-test",
  "emergency": false,
  "retrospective_due": null
}
```

A validator can list changes that are emergency and lack a retrospective date, normal changes without a security reviewer, or any change missing a rollback plan. Keep the file in the change system with an audit trail. Do not include secrets or production credentials in change records.

## Change windows and coordination

Change windows are agreed times when changes may be made. They reduce the chance that two teams alter the same system at once and ensure support staff are available. The policy should state who approves work outside a window. An emergency is one reason; a planned deployment with a global customer base may be another.

Coordination requires a calendar visible to all teams. A change that depends on another team's work should list that dependency and the contact. A surprising number of failures come from two changes that were individually safe but jointly broke a service. The assessment step should ask what else is changing in the same window.

## Automation and infrastructure as code

Automated deployment can strengthen change control when the pipeline is itself controlled. The pipeline definition should be versioned and reviewed. A change to the pipeline is a change to every deployment it performs, so it deserves a high level of scrutiny. Access to the pipeline should be limited and logged.

Where infrastructure is declared in code, the approved configuration becomes the baseline. Drift detection then compares running systems to the declared state. [[29-Configuration-Drift-and-Posture-Management]] covers this in more detail. The change policy should state that a deployment from an approved pipeline may follow the standard path, while a manual change to the same resource does not.

> [!note+] Automation is not approval
>
> A pipeline that deploys whatever a developer commits has removed the approval step, not automated it. Require review of the change before it enters the pipeline.

## Records and audit evidence

Keep the change request with its purpose and scope. Keep approvals with names and times. Keep the assessment that lists security and business impacts. Keep the implementation notes and the rollback plan. Keep verification results and closure evidence. Keep retrospective reviews for emergency changes. Keep the list of standard changes with their approval record.

An examiner may select one production change and ask for the whole chain. Any missing link becomes a finding. Sample changes across categories, not only standard ones, because emergencies are where records are weakest.

## Handling supplier changes

Suppliers make changes inside their own services, and the organization may not see them directly. A cloud provider can alter a default setting; a managed service can update its tooling. The contract should require notice of changes that affect the customer's configuration, data location, or security controls. The internal relationship owner receives the notice and decides whether an internal change record is needed. [[09-Third-Party-Risk]] covers the supplier process.

Where a supplier change alters the organization's systems, it follows the normal change path with the supplier as implementer. The internal owner remains accountable. A supplier that makes unauthorized changes to a customer system is a serious contract issue and a security event; the incident policy may apply.

## Change and the risk register

A change that introduces a new exposure should update the risk register. The assessment step asks whether the change creates, removes, or alters a risk. If it creates one, the register needs a new entry with an owner and a treatment before closure. If it removes one, the risk score should be updated and the evidence linked. This keeps the register aligned with the live environment.

A common gap is a change that disables a control temporarily. The risk register should reflect the temporary state, and the change record should specify when the control returns. If the restore is missed, the risk remains open and the change should be flagged. [[24-Inherent-and-Residual-Risk]] explains how control state affects residual risk.

## Communication and training

Change control depends on people knowing when to raise a request. Train staff on the three categories and give examples from their own work. A developer needs to know that a new dependency is a change; a facilities manager needs to know that moving a server is a change. A short guide with examples prevents the common excuse that nobody realized the rule applied.

Publish the change calendar and the names of the approvers. A requester should know where to submit the request and what happens next. Communicate planned changes to affected users in advance where disruption is expected. A user who understands why a service will be unavailable is less likely to raise a false alarm.

## Change records and evidence quality

An auditor testing change management usually samples a small set of changes and asks for the record. A good record answers five questions: what was changed and why, who approved it, what could have gone wrong, how it was verified, and what records were updated. Anything missing becomes a finding. Keep the record in one place rather than spreading it across a ticket, an email, and a chat message. Link supporting artifacts by ID.

Evidence should be dated and attributable. A verification note written after the event without a tester name is weak. A screenshot with no timestamp does not prove the state at closure. Automate where possible: a configuration export produced by a script with a timestamp is stronger than a manual note. [[26-Audit-Evidence-Quality]] explains what makes evidence usable.

Sampling should cover all categories. A program that only shows standard changes hides the emergency path, which is where records are weakest. Select a few emergency changes from the past year and confirm each had a reason, an authorizer, a retrospective review, and a completed record. Fix the gaps before an external examiner finds them.

## Delegation and thresholds

The change manager cannot approve every change personally. Delegation keeps work moving. Define who may approve each category and the conditions under which they may do so. A system owner approves changes to their system, a security reviewer approves changes affecting controls, and a higher authority approves changes that alter risk appetite or a legal duty. Record the delegation with a date and a scope.

Thresholds should be stated in terms of impact, not personality. An emergency may be declared when an active incident is in progress or when an urgent vulnerability is being exploited. A normal change becomes standard when it is on the pre-approved list and the target matches the template. Where a request exceeds a threshold, it escalates automatically. This removes the argument about whether a change is important enough to follow the full path.

Review delegated authority each year. A delegation that survived three reorganizations may name a role that no longer exists. Check that delegates have the access needed to assess the change and that they understand the criteria. A delegate who approves everything without reading is a control failure, not a convenience.

## Measuring the change process

A change process should be measured for both speed and safety. Useful measures are the percentage of changes with complete records, the time from request to approval by category, the rollback rate, the number of changes closed without verification, and the count of unauthorized changes discovered by other controls. A very fast process with a high rollback rate may be skipping tests. A slow process that people bypass is worse than a fast one with good records.

Review the measures with the steering committee each quarter. Look for a category that dominates the numbers. If most changes are classified as emergency, investigate whether the criteria are too loose or the normal path is too slow. If verification is often missing, make it a required field that cannot be blank at closure. Automation can enforce this, but the rule must be agreed first.

A final point concerns records for failed changes. A change that is rolled back still happened, and the record should say so. Mark the status as failed or rolled back, keep the verification result that led to the decision, and record the cause. Deleting the ticket hides useful information about which systems are fragile. Review failed changes each quarter with the same attention as incidents; a repeated failure pattern is a signal that the underlying design needs work.

## Summary

A change management policy requires requests, classification, assessment, approval, implementation, rollback, and verified closure. Define standard, normal, and emergency paths. Record emergency decisions and review them. Update inventory and baselines when a change closes.

> [!success]+ Key takeaways
>
> Classify changes and match approval to risk. Require rollback and verification. Record emergencies and review them later. Link change closure to inventory and baseline updates.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA Resources and Tools](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [ISO official site](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 during research; edition claims require manual verification. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
