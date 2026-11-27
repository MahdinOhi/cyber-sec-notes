---
title: Incident Response Policy Template
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - template
  - policy
  - incident-response
  - notification
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-61 Rev. 2
  - NIST Cybersecurity Framework 2.0
  - CISA incident reporting resources
---

# Incident Response Policy Template

> [!info]+ Key idea
>
> An incident response policy defines what counts as an incident, who declares one, who leads, how decisions are escalated, and when outside parties must be told. It turns a chaotic moment into a set of known roles and steps.

## Purpose of this policy

An incident is an event that threatens the confidentiality, integrity, or availability of information or systems. This policy sets the rules for detecting, reporting, declaring, containing, investigating, and closing incidents. It sits under the information security policy in [[11-Information-Security-Policy-Template]] and connects to business continuity in [[10-Business-Continuity-and-Disaster-Recovery]].

The policy exists because incidents are time pressured and confusing. Without agreed rules, people argue about authority while harm continues. A good policy states who can declare an incident, who leads, what records to keep, and how to decide about notification. It does not describe every technical step; those belong in procedures and playbooks.

NIST SP 800-61 Rev. 2 is a well-known guide to incident handling. It presents a lifecycle of preparation, detection and analysis, containment, eradication, recovery, and post-incident activity. NIST Cybersecurity Framework 2.0 treats Respond and Recover as separate functions. Cite these sources; do not reproduce their text.

> [!note+] Incident versus event
>
> An event is any observable occurrence. An incident is an event that indicates a security violation or a threat of harm. Not every event is an incident, but every incident begins as an event.

## Scope and applicability

The policy applies to all systems, data, people, and suppliers in scope of the information security policy. It covers incidents discovered by staff, by monitoring, by external parties, or by a supplier. It applies whether the event happened on company systems or in a service the company uses.

Include events involving personal devices used for work and supplier systems handling organizational data. A breach at a supplier may require the organization to act; the contract should require notice. [[09-Third-Party-Risk]] covers the supplier side.

## Authority and references

Authority comes from the information security policy and the board-approved risk appetite. Legal duties drive the notification section: data protection law, sector rules, and contracts may all require notice. [[03-Legal-Regulatory-and-Contractual-Requirements]] explains how these duties are identified and recorded.

References include NIST SP 800-61 Rev. 2, NIST Cybersecurity Framework 2.0 Respond and Recover functions, CISA reporting guidance, the obligation register, and the continuity plan. Cite official sources and note where local law must be confirmed with counsel.

## Roles and responsibilities

| Role | Responsibility |
|---|---|
| Reporter | Notices and reports a suspected incident promptly |
| Security analyst | Performs triage and recommends declaration |
| Incident commander | Leads the response and makes containment decisions |
| Technical lead | Performs investigation and containment actions |
| Communications lead | Prepares internal and external statements |
| Legal counsel | Advises on notification duties and privilege |
| Continuity coordinator | Activates continuity plans when criteria are met |
| Executive sponsor | Owns material decisions and external escalation |
| Recorder | Maintains the timeline and decision log |

The incident commander role is temporary and assigned at declaration. The commander does not perform every task but owns the outcome and the pace. [[07-Roles-and-Responsibilities]] describes the general role model.

## Severity and declaration

Define severity levels so the response is proportionate. A common set is: low, limited impact and easily contained; medium, meaningful impact on a service or data set; high, material impact on customers, legal duties, or essential services. Each level states who declares, who leads, and the reporting cadence.

Declaration criteria should be observable. Examples include unauthorized access confirmed, malware on a production system, loss of a device holding confidential data, or an outage beyond a defined duration. A reporter does not need to be certain; reporting a suspected incident is always correct. The analyst decides whether it meets the criteria.

> [!important]+ Report early, classify later
>
> A missed notification deadline often begins with someone waiting for certainty. Make it safe to report early. The policy should state that a false alarm is acceptable and that a late report is not.

## Policy statements

1. Any person who suspects a security incident shall report it through the defined channel without delay.
2. Triage shall be performed by the security team and the result recorded with a time.
3. An incident commander shall be assigned when declaration criteria are met.
4. The response shall follow the documented lifecycle and maintain a timeline of facts and decisions.
5. Containment actions shall be proportionate and authorized, with legal review where necessary.
6. Evidence shall be preserved according to the evidence handling procedure.
7. Notification decisions shall be made using the obligation register and approved by legal counsel.
8. Suppliers shall be contacted through the named relationship owner under the contract.
9. The continuity plan shall be activated when its criteria are met.
10. An incident shall be closed only after recovery is verified and a review is scheduled.
11. A post-incident review shall produce findings with owners and due dates.
12. Exceptions require executive sponsor approval and shall be documented.

## Full template

```text
DOCUMENT: Incident Response Policy
ID: POL-007
TYPE: Policy
VERSION: <major.minor>
OWNER: Security Operations Manager
APPROVER: CISO
APPROVED DATE: <YYYY-MM-DD>
EFFECTIVE DATE: <YYYY-MM-DD>
REVIEW CYCLE: 12 months
NEXT REVIEW: <YYYY-MM-DD>
CLASSIFICATION: Internal

1. PURPOSE
   <State what the policy achieves.>

2. SCOPE
   <Systems, data, people, suppliers, and locations covered.>

3. AUTHORITY
   <Reference higher policy, legal duties, and the obligation register.>

4. DEFINITIONS
   <Define event, incident, severity, declaration, containment, and recovery.>

5. ROLES AND RESPONSIBILITIES
   <Reporter, analyst, commander, technical lead, communications, legal,
   continuity, sponsor, recorder.>

6. REPORTING
   <Channels, what to report, and the rule that early reporting is safe.>

7. SEVERITY AND DECLARATION
   <Levels, criteria, who declares, and escalation.>

8. RESPONSE LIFECYCLE
   <Preparation, detection, containment, eradication, recovery, review.>

9. EVIDENCE HANDLING
   <Preservation, access control, and retention.>

10. NOTIFICATION
   <Decision process, obligation register, approvers, and deadlines.>

11. SUPPLIERS AND EXTERNAL PARTIES
   <Contract notice and coordination.>

12. CONTINUITY INTERFACE
   <Activation criteria and handover.>

13. CLOSURE AND REVIEW
   <Verification, findings, owners, and due dates.>

14. EXCEPTIONS
   <Approver and record requirements.>

15. EVIDENCE TO RETAIN
   <Timeline, decisions, tickets, notifications, and review record.>

16. REVISION HISTORY
   <Version, date, author, change, approver.>
```

## The incident lifecycle

The lifecycle is a loop because every incident should improve the next response.

```mermaid
flowchart TD
  P["Prepare plans, roles, and training"] --> D["Detect and report"]
  D --> T["Triage and declare"]
  T --> C["Contain the incident"]
  C --> E["Eradicate the cause"]
  E --> R["Recover and verify"]
  R --> L["Lessons learned"]
  L --> P
```

Containment comes before eradication for a reason. Stopping harm is more urgent than understanding the root cause. A responder who investigates at length while a compromised account remains active makes the wrong trade-off. Eradication follows once the situation is stable. Recovery then restores service with verification.

The final arrow is the one most often skipped. A review that produces no control changes has failed. Findings should enter the remediation tracker with owners and dates. [[27-Audit-Findings-and-Corrective-Actions]] describes the same discipline for audit findings.

## Evidence handling

Incident evidence has two uses: understanding what happened and supporting later legal or regulatory action. Preserve originals where practical and work on copies. Record who collected each item, when, from where, and with what tool. Record hashes where the items are digital. Limit access to the evidence store and keep a chain of custody.

Do not destroy logs during containment. A common mistake is to rebuild a compromised system before collecting evidence, which erases the timeline. Containment and preservation happen together: isolate the system, then capture what is needed.

Evidence handling in a regulated environment may have specific rules. Legal counsel should advise. The digital forensics material in this vault covers technical collection through path text in `09-Digital-Forensics/`; do not duplicate those procedures here.

## Notification decisions

Notification is a legal and contractual decision, not a technical one. The incident commander asks legal counsel to consult the obligation register and identify duties. The register states deadlines, triggers, recipients, and the authority who decides. Different obligations may have different clocks, and some start when the organization becomes aware rather than when the event began.

Record the reasoning even when no notification is required. "Assessed on 2026-11-27, no qualifying personal data involved, decision by legal counsel" is a defensible record. A decision with no record cannot be defended later. Where the facts are incomplete, send an initial notice with what is known and update it, if the rules allow. Waiting for certainty can miss a deadline.

## Communication

Internal communication should follow a schedule so teams are not interrupted by constant updates. External communication should have one voice: the communications lead with legal review. Technical staff should not post about an incident on public channels. A single coherent message reduces confusion and protects the organization's position.

Prepare templates in advance: an internal status update, a customer notice, a regulator notification, and a supplier request. Each should state what is known, what is not known, the action in progress, and the next update time. [[10-Business-Continuity-and-Disaster-Recovery]] uses the same approach for disruptions.

## Ownership, approval, version control, review, exceptions, enforcement

The security operations manager owns this policy and the CISO approves it. Legal counsel must review the notification section. Use major dot minor versioning and review annually, after a major incident, or when a new notification duty appears in the obligation register. Test the policy with a tabletop exercise each year.

Exceptions to incident reporting or handling are rare and require executive sponsor approval. Enforcement focuses on reporting: failure to report a known or suspected incident is a serious matter because it prevents the organization from meeting its duties. A false alarm is not.

## A fictional example

Northwind Example Ltd receives a report from an employee who clicked a link and entered credentials. The analyst triages within fifteen minutes and declares a medium incident. An incident commander is assigned. The account is isolated and log evidence is captured before the workspace is rebuilt. Legal counsel checks the obligation register and finds that no personal data was accessed, so no external notice is needed; the reasoning is recorded. The service desk forces a credential reset for the user's other accounts. A review finds that the mail filter missed the message and that the reporting channel was not on the employee's bookmarks bar. Both are fixed with owners and dates. A tabletop exercise later uses the same scenario to test the revised process.

## Mapping and related documents

The policy aligns with NIST SP 800-61 Rev. 2 and the Respond and Recover functions of NIST Cybersecurity Framework 2.0. It references the acceptable use policy for reporting duties, the continuity plan for service restoration, the vendor policy for supplier notice, and the obligation register for legal deadlines. [[03-Legal-Regulatory-and-Contractual-Requirements]] covers the register.

## Implementation checklist

1. Define severity levels and declaration criteria with named authorities.
2. Confirm the reporting channel is staffed at all hours.
3. Assign primary and deputy incident commanders.
4. Build the notification decision table from the obligation register.
5. Prepare communication templates with legal review.
6. Create evidence handling procedures with retention rules.
7. Schedule a tabletop exercise and record the results.
8. Record approval and set the review date.

## Measuring effectiveness

Track time from detection to triage, time from declaration to containment, the number of reports that were late, the number of notification decisions with a complete record, and the percentage of review findings closed on time. A fall in time to containment after training is evidence of improvement. Report trends, not single events.

## Common mistakes and limitations

- Requiring certainty before reporting.
- Letting the technical lead also approve the notification decision.
- Rebuilding systems before preserving evidence.
- Guessing at legal deadlines instead of consulting the register.
- Closing an incident without a review.
- Treating the policy as a document rather than a practiced routine.

A policy cannot predict every incident. Novel events will not fit the severity levels neatly. The value is a prepared team with known authority and a habit of recording decisions. [[01-Governance-Risk-and-Compliance]] links incident lessons back to governance.

## How incident response practice developed

Incident response became a formal discipline when organizations realized that technical skill alone was not enough. Early computer security teams focused on preventing incidents and had little plan for what to do when prevention failed. A breach often led to ad hoc work: whoever noticed the problem tried to fix it, with no record and no coordination. This produced slow containment and destroyed evidence.

The field matured through three changes. First, teams created playbooks for common scenarios, so responders did not have to design a process during a crisis. Second, organizations established an incident command structure with a single lead, borrowed from emergency management. Third, regulation began to impose notification deadlines, which meant a legal decision had to be built into the response. These three changes are reflected in the policy described here: documented steps, a named commander, and a notification path.

Current practice emphasizes preparation and learning as much as response. A tabletop exercise can reveal a missing contact or an unclear authority before a real event. A post-incident review that changes a control prevents repetition. When a policy review proposes only a new tool, ask whether the gaps were really about process.

## Detection and triage

Triage is the first decision: is this an event worth escalating? A useful triage record captures the source of the report, the time, the systems involved, the initial evidence, and the analyst's conclusion. Keep it even when the answer is no. A series of dismissed reports about the same system may reveal a real problem in aggregate.

Sources of detection include monitoring alerts, user reports, supplier notices, external researchers, and threat intelligence. User reports are often the earliest signal of phishing, so the reporting channel must be easy to find. An alert that fires but is never triaged is not a detection control. Measure the time from alert to triage and investigate long delays.

Triage should not require a final judgment about impact. The purpose is to decide whether to declare and who should lead. Uncertainty is normal. Record what is known and what is unknown, then escalate if the lower bound could meet declaration criteria.

## Containment decisions

Containment stops harm, but it can also disrupt service. The incident commander weighs these effects with input from the system owner and legal counsel. Common actions include disabling an account, isolating a host from the network, blocking an external address, or pausing a service. Each action should be recorded with the time, the person who authorized it, and the expected effect.

Temporary containment is often safer than a permanent fix during an incident. The goal is stability, not elegance. A host can be isolated first and rebuilt later. An account can be disabled before the full scope of its use is known. Document what was done so that recovery can reverse it cleanly.

Some containment actions require legal review, such as monitoring a user's activity or accessing data across jurisdictions. The policy should require counsel for those cases. An action that solves a security problem but creates a legal one is not a success.

## Closure criteria and the review

An incident should close only when recovery is verified and the record is complete. Verification means the affected service works as expected, the cause is removed or controlled, and no active malicious access remains. The timeline should include the key facts and decisions with times. Any notification decisions should be recorded with the approver.

The review asks what happened, what worked, what failed, and what will change. Findings should address controls, processes, and training, not blame individuals. A review that ends with "be more careful" has produced no control. Assign each finding an owner and a due date, and track it like any other remediation item. Where a finding changes a risk score, update the risk register. [[24-Inherent-and-Residual-Risk]] explains that link.

## Records to retain

Keep the incident ticket with the timeline, the triage record, the declaration decision, the commander assignment, containment authorizations, evidence handling records, notification decisions and copies of notices, communications, recovery verification, and the review report with findings. Restrict access because the record may contain sensitive details about systems and people. Retain it according to the records management rules and any legal hold.

A regulator or customer may ask for a reconstruction months later. The timeline is the answer. Record times in a consistent timezone and note when facts were corrected, because early entries may be wrong.

## Training and exercises

A policy is only as good as the people who can execute it. Train reporters to recognize and report suspicious events. Train analysts on triage and declaration criteria. Train commanders on decision making and communication, not on technical recovery, because their job is coordination. Give deputies the same training so an absence does not stop the response.

Exercises should escalate in complexity. Start with a checklist review, then a tabletop walkthrough, then a technical test in a lab. A tabletop gives each role holder a scenario and asks what they would do, what record they would create, and whom they would contact. Record the gaps and assign owners. Include legal and communications in the exercise; a technical-only exercise misses the notification path.

Schedule at least one exercise a year and after major changes to systems or obligations. An exercise after a new notification duty is added to the register is especially valuable, because it tests the decision path with the new deadline.

## The policy and the pressured moment

The value of an incident policy appears under pressure. A responder at 3 a.m. should not have to decide who is in charge or whether a notification is required. The policy gives a short, known path: report, triage, declare, assign a commander, record decisions, consult the obligation register. Playbooks for specific scenarios sit beneath the policy and give the technical steps. A policy that contains every technical detail will not be read when it matters; a policy that states authority and limits will be.

Keep a printed or offline copy available. If the incident affects the system that holds the policy, responders need another source. Include the reporting channel, the commander contact list with deputies, the notification decision table, and the continuity trigger. Review the copy when contacts change. A contact list with a person who left six months ago is a common and avoidable failure.

After a real incident, compare what happened with the policy. Where responders improvised, ask whether the policy was unclear or the scenario was genuinely novel. Update the document and the playbooks so the next response starts from better instructions. [[24-Inherent-and-Residual-Risk]] explains how the incident should also update the risk register.

## Near misses and continuous improvement

A near miss is an event that could have become an incident but did not. A malicious message that a user reported before anyone clicked, a failed login burst that was blocked, or a lost device that was recovered quickly are examples. Record near misses and review them with the same seriousness as incidents. They are cheap evidence about where controls work and where luck is doing the work.

A high number of near misses in one area may mean detection is improving, or that an attack is underway. Look at the trend and the context before deciding. The review should ask what would have happened if the control had failed. That question often identifies a risk that needs treatment before a real incident occurs. Update the risk register through [[21-Security-Risk-Assessment]] where a new exposure is found.

Near miss records should be short. A line describing what happened, what stopped it, and whether any action is needed is enough. A heavy reporting requirement discourages people from raising them.

## Summary

An incident response policy defines reporting, declaration, roles, lifecycle, evidence, notification, and closure. Make early reporting safe, separate technical action from legal decisions, and turn every review into owned findings. Practice the policy with exercises.

> [!success]+ Key takeaways
>
> Report early and classify later. Assign an incident commander at declaration. Preserve evidence before rebuilding. Decide notification from the obligation register with legal counsel. Close only after verification and a review.

## References

- [NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA Incident Reporting resources](https://www.cisa.gov/report) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [CISA Resources and Tools](https://www.cisa.gov/resources-tools) — CISA. Accessed 2026-11-27.
