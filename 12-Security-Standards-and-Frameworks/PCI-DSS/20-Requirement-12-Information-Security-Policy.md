---
title: Requirement 12 — Information Security Policy
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - requirement-12
  - governance
  - incident-response
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI DSS v4.0.1 document library
---

# Requirement 12 — Information Security Policy

Requirement 12 provides the governance that holds the other eleven requirements together. It asks the organization to maintain a security policy, assign responsibility, train people, manage third parties, prepare for incidents, and review the program. This note explains the objective, the risk, the technical expectations, and the evidence that supports an assessment. Normative requirement text and testing procedure identifiers are not reproduced.

> [!info]+ Key idea
>
> A policy is not a document filed away. It is a managed program with owners, training, risk analysis, third-party governance, incident response, and regular review.

## Objective

The objective is to support information security with organizational policies and programs. The outcome is a working governance structure. Management sets direction, roles are assigned, staff understand their duties, suppliers are governed, incidents are prepared for, and the program is reviewed.

The requirement also connects to the flexibility mechanisms in version 4. Targeted risk analyses, customized approaches, and exception management need governance. Requirement 12 is where those decisions are owned and tracked.

## Risk addressed

Technical controls fail for organizational reasons. A firewall rule is added without approval. A contractor keeps access after a project. Nobody owns an alert. A breach is discovered late because no one knows who to call. A policy exists but nobody has read it. These are governance failures, not technology failures.

A lack of training creates predictable problems. Staff click phishing messages. Developers write unsafe code. Support agents copy account data into a spreadsheet. Training reduces these errors when it is relevant and repeated.

Third parties create risk outside direct control. A service provider with weak controls can expose data from many customers. A vendor with no incident notification clause may delay a breach report. Due diligence and contracts reduce that risk.

## What the requirement asks for in our own words

At a practical level the organization must do the following.

Publish an information security policy. State the direction, scope, and expectations. Review and update it on a defined cycle. Obtain management approval.

Assign roles and responsibilities. Name the person accountable for the program and the owners of specific areas. Document their duties.

Implement a risk assessment process. Identify threats and vulnerabilities, evaluate risk, and decide how to treat it. Repeat the process on a defined cycle and after significant changes.

Train personnel. Provide security awareness training at onboarding and on a recurring cycle. Provide role-specific training for developers, administrators, and support staff.

Manage third-party service providers. Perform due diligence before engagement, define security obligations in contracts, monitor compliance, and keep attestations current.

Prepare an incident response plan. Define roles, notification paths, evidence preservation, containment, and recovery. Test the plan on a defined cycle.

Document PCI DSS scope. Maintain the inventory, diagrams, and scope decisions as controlled records.

Govern exceptions. Record compensating controls, customized approaches, and targeted risk analyses with owners and review dates.

Report program status to management. Provide metrics, findings, and remediation status on a regular cadence.

## Technical components and interactions

```mermaid
flowchart TD
  A["Management direction"] --> B["Information security policy"]
  B --> C["Roles and responsibilities"]
  C --> D["Risk assessment"]
  D --> E["Control selection"]
  E --> F["Training and awareness"]
  E --> G["Third-party governance"]
  E --> H["Incident response plan"]
  E --> I["Scope and exception records"]
  F --> J["Program metrics"]
  G --> J
  H --> J
  I --> J
  J --> K["Management review"]
  K --> B
```

The diagram shows a governance loop. Management direction produces policy. Policy produces roles and risk work. Risk work drives controls and supporting programs. Metrics return to management. The loop is the difference between a static document and a managed program.

## Implementation guidance

1. Draft the policy with input from the teams that will follow it. Keep it readable. Avoid language nobody can act on.
2. Obtain management approval and publish it through a controlled channel.
3. Assign a program owner and area owners. Record their names and duties.
4. Build a risk register. Record assets, threats, vulnerabilities, likelihood, impact, treatment, and owner.
5. Set a risk review cycle and trigger a review after major changes.
6. Create a training plan with general and role-specific content. Record attendance and dates.
7. Build a service provider register with evidence, contract obligations, and review dates.
8. Write an incident response plan with contacts, steps, and decision points. Test it.
9. Maintain the scope record, exception register, and risk analyses in the same document system.
10. Report metrics to management on a defined cadence.

A policy that is too long will not be read. Split it into a short policy and detailed standards or procedures. The policy states direction. The standards state the rules. The procedures state how to perform the work. Each level has an owner and a review date. An assessor can then follow the chain from direction to practice.

Training should be measured by understanding, not attendance alone. A short quiz after training is useful. Role-specific training should use examples from the team's own work. A developer benefits more from a review of a real code flaw than from a generic slide deck.

## Policy hierarchy and document control

A workable governance structure has three levels. The top level is the policy, which states direction and is approved by management. The middle level is a set of standards, which state mandatory rules for areas such as access, cryptography, and acceptable use. The bottom level is procedures, which explain how to perform specific tasks. Each level should reference the one above it. An assessor can then trace a practice back to a decision.

Document control keeps the hierarchy current. Each document needs a title, an owner, a version, an approval date, a review date, and a change record. Store documents in a controlled repository rather than on a shared drive where anyone can overwrite them. When a document is updated, notify the people who follow it. Remove old copies from circulation. A policy that exists in three versions across the company creates confusion.

Review should be a real activity. Ask whether the policy still matches the environment. A company that moved to cloud hosting should update its language about data centers. A company that introduced a new payment channel should add it to scope. Record what changed and why. A review that produces no changes may be correct, but it should still be recorded with a date and a reviewer.

Publication matters as much as authorship. Staff should be able to find the current policy without asking. A link in the onboarding process and a short acknowledgment record are useful. An unread policy provides no direction.

## Risk assessment process

A risk assessment identifies what could go wrong and decides what to do about it. It begins with assets. List the systems and data that matter, using the scope inventory as a starting point. Identify threats to each asset and weaknesses that a threat could exploit. Consider both external attackers and errors by trusted people.

Evaluate likelihood and impact. Likelihood describes how plausible the event is given the current controls. Impact describes the harm if it occurs. A simple scale is enough. The goal is consistent decisions, not mathematical precision. Record the reasoning so that another person can follow it.

Choose a treatment for each significant risk. Avoid the risk by changing the design. Mitigate it with a control. Transfer part of it through a contract or insurance. Accept it explicitly when the cost of mitigation exceeds the harm. Acceptance should be approved by someone with authority and recorded with a date.

Review the register on a defined cycle and after significant changes. A new payment channel, a new provider, an acquisition, or a breach should trigger a review. Close items when the treatment is implemented and verified. A register with only open items and no closures looks static.

## Incident response lifecycle

An incident plan covers six stages. Preparation builds the team, contacts, tools, and training. Identification detects that something happened and decides whether it is an incident. Containment limits the damage. Eradication removes the cause. Recovery restores normal operation. Lessons learned improve the plan.

Preparation is the stage most often skipped. Keep an up-to-date contact list that includes internal roles, the acquirer, the payment brands, and any forensic provider. Define who has authority to isolate a system. Ensure that logs are available to the team. Rehearse the plan so that people know their roles.

Identification depends on monitoring. Requirement 10 supplies the events. Requirement 5 supplies malware alerts. Requirement 11 supplies test results. A plan that does not consume these sources will discover incidents late.

Containment should balance speed and evidence. Isolating a host stops damage but may lose volatile data. Train the team to preserve what is feasible before rebuilding. Eradication uses trusted images and patched systems. Recovery should verify that the environment is clean before payments resume.

Lessons learned close the loop. Record what happened, what worked, and what failed. Update the risk register, the controls, and the plan. A plan that never changes after an exercise is not a managed plan.

## Relevant systems

Governance touches every system in scope, but the artifacts live in specific places. Policy documents, risk registers, training platforms, contract repositories, vendor portals, incident ticketing systems, and document management systems are all relevant. The human resources system supports role changes and training records.

Service provider management systems are relevant because they hold attestations and scope statements. The scope inventory and diagrams should be stored in the same controlled repository as the policy so that version history is preserved.

## Evidence to collect

Useful evidence includes the approved policy with a review date, role descriptions, risk assessment records, training records with dates and attendance, service provider due diligence records, contracts with security obligations, current attestations, incident response plan, test records, scope records, exception register, and management review minutes.

Evidence should show the program operating over time. A policy with one approval date is weak. A policy with several review dates and records of changes is stronger. A risk register with treatment decisions and review dates shows a living process. An incident test report with findings and improvements shows that the plan works.

## How testing works conceptually

An assessor examines the policy and supporting documents, interviews the program owner, samples training and provider records, reviews the incident plan and a test record, and checks that exceptions have owners. Exact testing procedure identifiers are not reproduced here.

Internal testing should ask whether a team can find the current policy and explain their role. If the answer requires a search through email, the publication process needs work. A short survey after each training cycle reveals gaps. A tabletop incident exercise reveals missing contacts and unclear decisions.

## Common findings

Common findings include a policy that has not been reviewed, no named program owner, a risk register that is never updated, training with no records for new staff, a service provider with an expired attestation, a contract with no security obligations, an incident plan that has never been tested, and exceptions with no owner or expiry.

Another pattern is a policy that describes controls the organization does not perform. A third is a risk assessment produced only for the assessor. A fourth is management review minutes that contain no security topic.

## Remediation

Remediate by updating the policy and recording approval. Assign owners to every area. Refresh the risk register and set a review cycle. Close training gaps. Request current attestations and amend contracts when they expire. Test the incident plan and record improvements. Add owners and dates to exceptions. Start management reporting if it does not exist.

Process fixes should be durable. Put review dates in a calendar with an owner. Link training completion to the onboarding workflow. Link vendor renewal to evidence refresh. A program that depends on one person remembering tasks will fail when that person leaves.

## Practical example: validating policy metadata

Purpose: check synthetic policy metadata for required fields and review dates. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. All values are invented.

```python
from datetime import date

TODAY = date(2026, 11, 27)
POLICY = {
    "title": "Information Security Policy",
    "owner": "security-program-owner",
    "approved": "2026-01-15",
    "last_review": "2026-01-15",
    "next_review": "2027-01-15"
}

def validate(record):
    required = ("title", "owner", "approved", "last_review", "next_review")
    for key in required:
        if not record.get(key):
            print(f"missing field: {key}")
    next_review = date.fromisoformat(record["next_review"])
    if next_review < TODAY:
        print("policy review overdue")

if __name__ == "__main__":
    validate(POLICY)
```

Explanation: the script checks that required metadata fields are present and that the next review date has not passed. In a real program the record would come from a document management system. The script does not evaluate the content of the policy.

Execution: save as `policy_metadata.py` and run `python policy_metadata.py`. Expected output format: no output when the metadata is complete and current, or one line per problem. Error handling: a malformed date raises an error, so a production version should validate input. Security considerations: the data is invented and no secrets are used. Limitations: metadata validation is not policy review. Testing method: change the synthetic next review date to a past date and confirm that an overdue warning appears. Code validation status: NOT_TESTED.

## Operational considerations

Governance works when it produces decisions. A risk register with hundreds of entries and no treatment decisions is a list, not a risk process. A management report with only green status indicators may hide problems. Include open exceptions, overdue reviews, and unresolved findings. A short honest report is more useful than a long optimistic one.

Incident response should include the payment environment explicitly. The plan should name who contacts the acquirer and the payment brands, who preserves logs, and who decides to isolate a system. Requirement 10 supplies the logs. Requirement 5 supplies malware alerts. A plan that ignores those inputs will be slow.

Third-party governance is a recurring workload. A vendor register with renewal dates prevents expiring attestations. A due diligence template keeps reviews consistent. A contract addendum can define notification and evidence rights. Review critical providers on a defined cycle rather than only at onboarding.

## Third-party governance program

A third-party program has four stages. Due diligence happens before engagement. Contracting defines expectations. Monitoring checks that expectations are met. Exit planning prepares for the end of the relationship. Skipping any stage creates risk.

Due diligence asks what data the provider will handle, which controls it uses, and what evidence it can show. Request the current attestation and read the scope statement. Ask about subcontractors. Ask how incidents are reported. Ask for a sample of a security report where available. Record the decision, including any residual risk.

Contracting turns expectations into obligations. Define the data the provider may store, the retention limits, the security controls, the notification timeline, and the right to request evidence. Include requirements for returning or destroying data at the end. A provider that changes its scope should notify the customer. The contract cannot replace monitoring, but it gives the customer a basis for action.

Monitoring includes reviewing current attestations, checking service reports, and following up on incidents. Set a review date for each provider. Critical providers deserve more frequent review. Maintain a single register so that an expiring attestation is visible.

Exit planning matters because data often remains with a provider after a contract ends. Define how data will be returned and destroyed. Revoke access promptly. Update the scope inventory. A provider that is no longer used should not remain in the register as active.

## Questions readers often ask

Does a small organization need a formal policy? Yes, scaled to its size. A short document with clear owners and review dates can be enough. The outcome is managed security, not a particular document length.

Who owns the incident response plan? A named manager with authority to coordinate. The plan should identify technical and business contacts. Test the plan so that people know their roles.

Does training need to be online? No. The format is a choice. Keep a record of the content, date, and attendees. Role-specific sessions are often more effective than generic ones.

How does this requirement connect to the customized approach? The decisions, evidence, and reviews for a customized approach need governance. Requirement 12 is where the organization owns and maintains them.

## Limitations and trade-offs

This note does not quote normative requirement text or testing procedure identifiers. The metadata fields and dates in the example are synthetic. The current standard decides what the policy program must include and how often it must be reviewed.

Governance can become paperwork. A program that produces documents nobody uses fails its purpose. Keep records short, tie them to decisions, and review them for usefulness. The goal is that people know what to do and that management knows the state of the program.

Governance also sets the tone for the rest of the program. When management asks for evidence and follows up on overdue items, teams treat controls as real work. When management never asks, controls decay. A short standing agenda item at a regular meeting is enough to keep the program visible.

The metadata example is synthetic. The fields are a useful structure, not a required template. The script checks dates and presence of fields only. It cannot judge whether a policy is suitable for the organization. A real program should use the current standard and the expectations of the managing payment brand when defining its governance records. Governance records should be easy to produce. If a risk review requires a week of preparation, it will be delayed. A short template kept up to date during normal work is better than a large report assembled under deadline.

The same principle applies to the incident plan. A concise plan with current contacts is more useful than a detailed document nobody has read. Short, scheduled exercises keep it familiar. After each exercise, make one improvement. A series of small improvements over a year is more valuable than a complete rewrite that sits unused. Store the exercise report with the risk register so that lessons feed the next assessment. A governance record that never changes is a warning sign. A record with dated improvements shows that management is paying attention. Keep the current version of the plan where responders can find it quickly.

## A short case study

A fictional service provider prepares for an assessment. The compliance coordinator finds a policy that was approved two years ago and never reviewed. The incident plan names a person who left the company. The vendor register contains a gateway provider whose attestation expired four months ago. The risk register lists twenty items, none with a treatment decision. The coordinator has work to do.

The policy is revised with input from the payment team and approved by management. A review date is set. The incident plan is updated with new contacts and tested in a tabletop exercise. The exercise reveals that nobody knows who contacts the acquirer. That gap is fixed. A current attestation is requested from the gateway provider and filed in the register. The risk register is reworked so that each significant item has an owner, a treatment, and a review date.

At the assessment, the evidence shows a program that found its own weaknesses. The documents are not perfect. The point is that they are current, owned, and used. Management receives a short quarterly report with open exceptions and overdue reviews. The assessor sees governance in operation rather than a collection of files.

## Governance metrics

A small set of metrics tells management whether the program is healthy. Track the percentage of documents current with review. Track open exceptions and their age. Track overdue access reviews and scans. Track the number of incidents and the time to close them. Track training completion for new staff. Each metric should have a definition so that it is measured the same way each period.

Do not use a single composite score. A score can hide a serious gap behind a high average. Show the underlying numbers with short explanations. A rising number of overdue items is a signal even when the overall status is green. Management should see where attention is needed.

## Related requirements and notes

Every other requirement depends on governance. See [[06-Requirements-and-Testing-Procedures]], [[08-Compensating-Controls-and-Customized-Approach]], and [[07-Compliance-Validation]]. Governance concepts are developed further in the Security Compliance domain at `12-Security-Standards-and-Frameworks/Security-Compliance/`.

## References

- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Glossary](https://www.pcisecuritystandards.org/glossary/) — PCI Security Standards Council. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [CISA Incident Response Planning](https://www.cisa.gov/resources-tools/resources/incident-response-planning) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
