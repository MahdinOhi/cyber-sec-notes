---
title: Incident Response Evidence
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - incident-response
  - forensics
  - evidence
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-61 Rev. 2
---

# Incident Response Evidence

> [!info]+ Key idea
>
> Incident response evidence shows that the organization detected, assessed, contained, and learned from security events. The record must show timelines, decisions, and actions, not just a final summary.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. Incident response practice is explained here in original words.

## Introduction

An incident is an event that harms or threatens a system. Incidents include malware, unauthorized access, outages, data leaks, and failed processing. A provider cannot prevent every incident. The organization can prepare and respond well.

A SOC 2 examination looks at incident response under security, availability, and other categories. The auditor wants to see that the organization has a plan and follows it. Evidence is the proof.

NIST SP 800-61 Rev. 2 is older US government guidance on incident response. It is presented here as established guidance, not as a current SOC 2 requirement.

This note explains incident evidence in original words. It includes a fictional Python example for timeline checks.

## Incident Response Stages

A practical incident response program has four stages.

Preparation includes policies, runbooks, training, and tools. Detection identifies that something happened. Containment and recovery limit harm and restore service. Post-incident activity captures lessons.

The diagram below shows the stages as a cycle. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Preparation"] --> B["Detection and analysis"]
  B --> C["Containment"]
  C --> D["Eradication and recovery"]
  D --> E["Post-incident review"]
  E --> F["Lessons and control updates"]
  F --> A
```

Read the diagram as a loop. Preparation makes response possible. Detection finds events. Containment limits them. Recovery restores normal operation. Review produces lessons. Lessons update controls. The loop repeats.

## Preparation Evidence

Preparation evidence shows readiness before an incident.

Useful records include the following:

- An approved incident response policy.
- Runbooks for common incident types.
- A current contact list with escalation paths.
- Training records for responders.
- Results of tabletop exercises or drills.
- Tool configurations for logging and alerting.

A runbook that has never been used is still useful. Training records strengthen it. A drill result shows that the team can follow it.

## Detection and Analysis Evidence

Detection evidence shows how the event was found.

Useful records include the following:

- Alert records from monitoring tools.
- Customer reports with timestamps.
- Vendor notifications.
- Log entries showing the event.
- The initial assessment and severity decision.

The time of discovery matters. The record should distinguish between when the event happened and when the organization noticed it.

Analysis should classify the event. A false positive is recorded and closed. A real incident opens a case.

## Containment and Recovery Evidence

Containment evidence shows what the team did to limit harm.

Useful records include the following:

- Actions taken, with times and decision makers.
- Isolation of affected systems.
- Credential revocations.
- Communication with customers where needed.
- Recovery steps and verification.
- Service restoration time.

Every significant action should have a timestamp. A timeline helps the auditor understand the response.

## Post-Incident Review

The review asks what happened and why. It should produce tracked actions.

Useful records include the following:

- Root cause statement.
- Timeline of events.
- Impact assessment.
- What worked and what failed.
- Corrective actions with owners and due dates.
- Verification that actions were completed.

A review without actions is weak. Actions without verification are unfinished. See [[19-SOC-2-Examination-and-Remediation]].

## Notification Duties

Some incidents require notification. Duties may come from contract or law. The organization should assess each incident against its duties.

The assessment record should state whether notification was required. If required, it should show who was notified and when. Legal questions should go to qualified counsel. A SOC 2 report does not settle legal duties. See [[20-SOC-2-Limitations]].

## Evidence Chain and Integrity

Incident records often include sensitive details. Access should be limited. A separate case folder with restricted permissions is common.

Preserve original logs. Do not edit source records. If a summary is created, link it to the original.

A hash value can support integrity. Record it at collection time. This matters if the record is later used in a dispute.

## Python Timeline Checker

The script below reads a fictional incident timeline and checks that required stages appear in order. It supports review preparation.

Purpose: find incident cases missing key stages.

Prerequisites: Python 3. Dependencies: standard library only. Installation: no third-party packages are needed.

```python
import csv
from collections import defaultdict

stages = defaultdict(set)

with open("fictional_incident_timeline.csv", newline="", encoding="utf-8") as handle:
    for row in csv.DictReader(handle):
        stages[row["incident_id"]].add(row["stage"])

required = {"detected", "contained", "recovered", "reviewed"}

for incident_id, present in sorted(stages.items()):
    missing = required - present
    if missing:
        print(f"{incident_id}: missing {', '.join(sorted(missing))}")
```

Explanation: the script groups timeline rows by incident and checks for four stages. It prints incidents with missing stages. Output is plain text lines.

Expected output format: `INC-004: missing reviewed`. This code is NOT_TESTED and output is illustrative.

Error handling: a missing file raises a file error. A missing column produces an empty value. A production version should validate the header.

Security considerations: the sample file is fictional. Real incident data may contain sensitive information and should be handled under policy.

Limitations: the script checks stage names only. It cannot judge whether actions were effective. Human review is required.

Testing method: create one complete incident and one missing a review stage. Confirm the script flags only the incomplete one.

## How the Auditor Tests Incidents

In a Type 1 engagement, the auditor reads the incident policy and runbooks. The auditor checks that the plan was in place at the as-of date.

In a Type 2 engagement, the auditor samples incidents across the period. If no real incidents occurred, the auditor may examine drills instead. The auditor checks timelines, decisions, and reviews.

Common exceptions include a missing root cause, an unsigned review, and corrective actions without verification.

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It selects security and availability. Its fictional security lead, Jordan Lee, owns incident response.

A fictional alert from PulseView fires at 02:14 on a Tuesday. It shows repeated failed logins followed by a successful administrative login from an unusual location. Jordan is paged. He isolates the affected account and revokes its tokens at 02:31. He confirms that no customer data was exported. Service continues normally.

The case is recorded in TrackPoint, a fictional ticket system. The timeline lists detection, containment, recovery, and review. The review finds that an administrator had reused a password. The corrective action is to enforce MFA on all administrative accounts and verify it within two weeks.

Harbor Assurance Group, LLP is the fictional auditor. It samples three incidents and one drill. It notes that one case lacked a signed review. Jordan signs it and adds a verification note. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is recording only the outcome. The timeline matters.

The second mistake is skipping false positives. They show that detection works.

The third mistake is having no root cause. The same incident may recur.

The fourth mistake is ignoring notification assessment. Duties may apply.

The fifth mistake is treating a drill as a real incident. Label it clearly.

The sixth mistake is editing original logs. Preserve source records.

## Relationship to Other Concepts

Incident response supports security. See [[07-Security-Criterion]].

It supports availability. See [[08-Availability-Criterion]].

Evidence storage is covered in [[22-SOC-2-Evidence-Register]].

## Limitations

This note explains incident evidence in original words. It does not reproduce official standards. It does not assert an unverified revision label. NIST SP 800-61 Rev. 2 is older guidance. The Python example is NOT_TESTED. The fictional example uses invented companies and data. Readers should confirm needs with their auditor and counsel.

## Summary

Incident response evidence shows preparation, detection, containment, recovery, and review. Records must include timelines, decisions, and actions. False positives are useful evidence too. Post-incident actions need owners and verification. Auditors sample incidents and drills across the period.

## More Preparation Evidence

Preparation evidence shows readiness before an event. An approved policy is useful. Runbooks for common events help. A current contact list helps. Training records help. Drill results help most.

A runbook for credential compromise should name the steps. Revoke tokens. Disable accounts. Review logs. Notify owners. Record each step.

A contact list should include internal and external contacts. It should have a date. A stale list is a gap.

## More Detection Evidence

Detection evidence shows how an event was found. An alert record is useful. A customer report with a timestamp helps. A vendor notice helps.

Record both the event time and the discovery time. The gap shows detection speed.

False positives are useful evidence. They show that monitoring works. Close them with a note.

## More Response Evidence

Response evidence shows actions and decisions. Each action should have a time and an owner.

Containment should be recorded. Eradication should be recorded. Recovery should be recorded.

A decision not to act should also be recorded. The reason matters.

## More Review Evidence

A review should name the root cause. It should list actions with owners and dates. It should verify completion.

An action without verification is unfinished. A review without actions is weak.

## More Auditor Tests

The auditor samples incidents. Checks timelines. Checks runbooks. Checks reviews. Checks verification.

If no real incidents occurred, the auditor may examine drills. Label them clearly.

## Summary Revisited

Incident response evidence shows preparation, detection, containment, recovery, and review. Records need timelines, decisions, and actions. False positives are useful. Actions need owners and verification.

## More Runbook Details

A runbook should answer four questions. What happened? Who acts? What are the steps? When to escalate?

A runbook for credential compromise should list token revocation and account disable steps.

A runbook for an outage should list failover steps. It should name the decision maker.

A runbook should be reviewed after use. A step that failed should be corrected.

## More Timeline Fields

A timeline should name the event. It should name the discovery. It should name each action with a time. It should name the decision maker.

A gap between event and discovery matters. It shows detection speed.

A gap between discovery and action matters. It shows response speed.

## More Review Fields

A review should name the root cause. It should list actions with owners and dates. It should verify completion.

An action without verification is unfinished. A review without actions is weak.

## More Notification Notes

Some events need notification. Duties come from contract or law. The assessment should be recorded. Legal questions need counsel.

## Extended Practical Scenario

Northstar Analytics, LLC is a fictional SaaS provider. It selects security and availability. Its security lead, Jordan Lee, owns incident response.

A fictional alert from PulseView fires at 02:14 on a Tuesday. It shows repeated failed logins followed by a successful administrative login from an unusual location. Jordan is paged and acknowledges at 02:21. He isolates the account and revokes its tokens at 02:31. He confirms that no customer data was exported by reviewing access logs.

The case is recorded in TrackPoint, a fictional ticket system. The timeline lists detection, containment, recovery, and review with timestamps. The review finds that an administrator had reused a password. The corrective action is to enforce multi-factor authentication on all administrative accounts and verify it within two weeks.

Harbor Assurance Group, LLP is the fictional auditor. It samples three incidents and one drill. It notes that one case lacked a signed review. Jordan signs it and adds a verification note.

This example is fictional and for learning only. It shows why records matter. A response that is not recorded cannot be tested. A lesson that is not tracked will be forgotten.

## More Detection Details

Detection evidence should name the source. An alert from a monitoring tool is clear. A customer report with a timestamp is also useful. A vendor notice may be the first signal.

Record both the event time and the discovery time. The gap shows how quickly the organization noticed. A long gap may point to monitoring weaknesses.

False positives deserve records too. A closed false positive shows that alerting works. It also prevents the same event from being investigated twice.

## More Review Details

A post-incident review should name the root cause. It should list actions with owners and dates. It should verify completion.

A review that blames a person without changing a process is weak. A durable fix changes a control.

## Extended Script Explanation

The timeline checker from this note groups fictional timeline rows by incident. It checks for four stages. Detected. Contained. Recovered. Reviewed.

An incident missing a stage is flagged. The flag does not mean the stage never happened. It may mean the record is incomplete. A reviewer should check the source.

The script uses a set for each incident. A set removes duplicate stage names. That is useful when a timeline has several containment actions.

A production version should validate the header. It should check date order. It should report clear errors. The sample uses fictional data. No real incident details appear.

Testing method: create one complete incident with four stages. Create one missing the review stage. Confirm only the incomplete one prints. The sample code is NOT_TESTED and output is illustrative.

## More Framework Notes

NIST SP 800-61 Rev. 2 is older guidance. Present it as historical. NIST SP 800-53 Rev. 5 includes incident response controls. NIST CSF 2.0 includes Respond and Recover functions. These sources help design a program. They are not official SOC 2 mappings.

## Final Note

A response that is not recorded cannot be tested. A lesson that is not tracked will be forgotten.

## Extended Review Questions and Answers

Should a false positive be recorded? Yes. It shows that detection works.

Who owns an incident? A named responder. A shared queue is weaker.

When is a case closed? After recovery and a review with actions.

Should notification be assessed? Yes. Duties may apply. Seek counsel for legal questions.

Can a drill substitute for a real incident? It can show readiness. Label it clearly.

Does a SOC 2 report prove no incident occurred? No. It reports on controls.

## More on Evidence Storage

Store incident records in a controlled folder. Limit access. Preserve original logs. Do not edit source records.

A summary may be created. Link it to the original.

A hash can support integrity. Record it at collection time.

## Final Checklist

Policy approved. Runbooks written. Contacts current. Training recorded. Alerts retained. Timelines complete. Reviews signed. Actions verified. Notifications assessed.

## More on Drills

A drill simulates an incident. It tests the runbook and the contact list. It reveals gaps before a real event.

A drill should have a scenario. It should have a recorder. It should produce a result and actions.

A drill is not a real incident. Label it clearly. An auditor may accept a drill when no real incident occurred.

## More on Timelines

A timeline should be ordered. Each entry should have a time. Each should name an action and an actor.

A gap in the timeline raises questions. A four-hour gap between discovery and action needs an explanation.

## More on Notification Assessment

Some events require notice. The duty may come from contract or law. The provider should assess each event. The assessment should be recorded.

Legal questions need counsel. A SOC 2 report does not settle them.

## Final Note

Incident evidence is built during response. It cannot be rebuilt later with the same credibility.

## More on Preparation Records

Preparation evidence is often overlooked. A policy alone is weak. Combine it with runbooks, a contact list, training records, and drill results.

A runbook should be versioned. A change to a step should be recorded. A reviewer can then see what procedure was in use at the time of an event.

A contact list should name roles and escalation paths. A date shows freshness.

## More on Containment Records

Containment actions should be recorded as they happen. A decision to isolate a system should name the time and the person.

A decision not to act should also be recorded. The reason matters.

Recovery should be verified. A service declared restored should be checked. Record the check.

## Final Checklist

Policy. Runbooks. Contacts. Training. Alerts. Timeline. Decisions. Review. Actions. Verification. Notification assessment.

## Extended Scenario Continued

After the fictional credential incident, Northstar updates its runbook. The new step requires checking administrative login locations each morning. The change is recorded in TrackPoint, a fictional tracker. The security lead trains two responders.

A month later, a similar alert fires. The responder follows the updated runbook. The account is isolated in twelve minutes. The timeline shows the improvement.

Harbor Assurance Group, LLP is the fictional auditor. It compares the two cases. The second shows a shorter response. The record supports the value of review.

## More on Evidence Quality

A timeline built from source logs is strong. A timeline typed from memory is weak. Link each decision to a record.

A review signed by a senior owner carries weight. An unsigned review is a gap.

A verification note should name the evidence that proves the fix.

## Final Summary

Incident response evidence shows preparation, detection, containment, recovery, and review. Records need timelines, decisions, and actions. False positives are useful. Actions need owners and verification. A response that is not recorded cannot be tested.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Historical US government incident response guidance. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
