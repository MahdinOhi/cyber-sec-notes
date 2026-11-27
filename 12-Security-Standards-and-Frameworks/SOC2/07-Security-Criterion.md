---
title: Security Criterion
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - security
  - access-control
  - trust-services-criteria
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# Security Criterion

> [!info]+ Key idea
>
> The security criterion is the foundation of every SOC 2 report. It asks whether the system is protected against unauthorized access, use, and modification. Other categories depend on it.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. The criterion is explained here in original words.

## Introduction

Security is the only Trust Services Category that is mandatory in every SOC 2 engagement. The reason is simple. If a system cannot protect itself against unauthorized access, no other promise is reliable. Availability can be disrupted by an attacker. Processing can be altered. Confidential data can leak. Privacy commitments can fail.

The security criterion states a goal. It does not prescribe a tool. The organization decides how to reach the goal. The auditor decides whether the chosen controls are suitable and, in a Type 2 engagement, whether they operated effectively.

This note explains the security criterion in original words. It does not reproduce official text. It focuses on what the criterion means in practice.

## What the Criterion Means

The security criterion can be expressed in plain language. The system should be protected against unauthorized access, unauthorized use, and unauthorized modification. The word "unauthorized" is central. A system that allows only intended actions is secure in this sense.

Access means the ability to reach a resource. A user who logs in and reads a record has accessed it. Use means the ability to exercise a function. A user who runs an administrative command has used a function. Modification means the ability to change data or configuration. A user who edits a record has modified it.

Protection requires identification. The system must know who or what is requesting access. It must decide whether the request is allowed. It must record the decision. These functions map to identification, authentication, authorization, and logging.

- Identification answers "who are you?"
- Authentication answers "how do you prove it?"
- Authorization answers "what are you allowed to do?"
- Logging answers "what happened?"

> [!note]+ Security is a property of the system
>
> The criterion applies to the system in scope. A strong corporate network outside the boundary does not help if the system itself is weak. Scope matters. See [[16-SOC-2-Scope-and-System-Description]].

## Control Areas Under Security

A provider usually addresses the security criterion with several control families. The diagram below shows a practical grouping. It is an analytical illustration, not an official list.

```mermaid
flowchart TD
  A["Security criterion"] --> B["Identity and access management"]
  A --> C["Network and boundary protection"]
  A --> D["System and data protection"]
  A --> E["Detection and logging"]
  A --> F["Vulnerability and change management"]
  A --> G["Incident response"]
  B --> H["MFA and least privilege"]
  C --> I["Firewalls and segmentation"]
  D --> J["Encryption and key control"]
  E --> K["Central logs and alerts"]
  F --> L["Patch and review cycles"]
  G --> M["Runbooks and post-incident review"]
```

Read the diagram as a map of control families. Identity and access management controls who can act. Network controls limit paths. System and data controls protect information. Detection and logging reveal problems. Vulnerability and change management reduce weaknesses. Incident response handles failures. Together these families support the single security goal.

## Identity and Access Management

This family matters most. A provider must know its users and control their privileges.

User inventory is the starting point. The organization should maintain a list of accounts with owner, role, and status. The list should include service accounts and privileged accounts.

Onboarding should follow a defined process. A new user is requested, approved, created, and notified. The request record is evidence. See [[23-Access-Review-Evidence]].

Offboarding should be prompt. When a person leaves, accounts must be disabled. Access tokens and keys must be revoked. A delay creates risk. A ticket with a timestamp shows timeliness.

Least privilege means giving each user only the access needed for the job. Broad administrator rights are a common weakness. Roles should be defined and assigned deliberately.

Multi-factor authentication (MFA) requires two or more proofs of identity. A password plus a one-time code is a common example. MFA reduces the risk of stolen credentials. Administrative accounts should always use it.

Privileged access should be separated from daily work. An administrator may have a normal account and a separate privileged account. This reduces accidental exposure.

Access reviews confirm that permissions remain appropriate. Reviews happen on a schedule, such as each quarter. Reviewers should be independent of the accounts they review. See [[23-Access-Review-Evidence]].

## Network and Boundary Protection

The system boundary defines where controls apply. Network controls limit traffic between zones.

Firewalls filter traffic based on rules. Rules should be documented with a business reason. Unused rules should be removed. A rule review is a common control.

Segmentation divides the network into zones. A public web tier should not reach a database directly. Segmentation reduces movement after a compromise.

Remote access should be controlled. Virtual private network (VPN) access should require strong authentication. Administrative access should come from managed devices.

Wireless and physical ports may matter for office systems. For a hosted service, the cloud provider may handle physical controls. That dependency may appear as a CSOC. See [[04-Subservice-Organizations-CUECs-and-CSOCs]].

## System and Data Protection

This family covers the information inside the system.

Encryption at rest protects stored data. Encryption in transit protects data moving across networks. Key management controls the keys used by encryption. Keys should be stored separately from data and rotated on a defined schedule.

Hardening reduces the attack surface. Default passwords should be changed. Unneeded services should be disabled. Configuration standards should be documented and checked.

Patch management fixes known weaknesses. The organization should define timeframes for critical and routine patches. Exception handling should be documented.

Malware protection may apply to endpoints and servers. Signature updates and scan results provide evidence.

Backups protect against loss. Backup verification is part of security as well as availability. A backup that cannot be restored is not useful. See [[26-Backup-Verification-Evidence]].

## Detection and Logging

A provider must be able to see what happens. Logging records events. Detection finds suspicious patterns.

Log sources should include authentication events, administrative actions, configuration changes, and application errors. Logs should include time, user, source, and action.

Central collection prevents tampering. Logs sent to a separate system are harder for an attacker to erase. Retention should follow policy and contract needs.

Alerts should be defined for high-value events. Examples include repeated failed logins, new administrator accounts, and unusual data exports. Alerts must reach a person who can act.

Review should be documented. A daily alert review with a ticket record shows operation. An alert with no response is noise.

## Vulnerability and Change Management

Weaknesses appear over time. Vulnerability management finds and fixes them.

Scanning identifies known weaknesses. Results should be ranked by severity. Critical items should be tracked to closure. False positives should be documented.

Penetration testing simulates an attack. It can reveal issues that scanners miss. The report and remediation plan are evidence. Testing must be authorized and scoped.

Change management prevents risky modification. Each change should have a request, a risk assessment, an approval, a test, and a deployment record. Emergency changes should still be reviewed afterward. See [[24-Change-Management-Evidence]].

## Incident Response

Incidents are events that harm or threaten the system. The organization should prepare, detect, respond, and learn.

A runbook describes how to handle common incidents. It names roles and escalation paths. A runbook that no one has used may still be useful, but training records strengthen it.

Detection may come from alerts, customer reports, or vendor notices. The time of discovery matters.

Response includes containment, eradication, and recovery. Records should show decisions and timestamps.

Post-incident review identifies improvements. Actions from the review should be tracked. See [[25-Incident-Response-Evidence]].

## How the Auditor Tests Security

In a Type 1 engagement, the auditor checks design. The auditor asks whether the controls, if operated, would address the security goal. The auditor reads policies, diagrams, and procedures. The auditor confirms that controls were in operation at the stated date.

In a Type 2 engagement, the auditor tests operation. The auditor selects samples. Examples include a sample of new users, a sample of access reviews, and a sample of change tickets. The auditor inspects evidence and interviews staff.

The auditor also tests the Common Criteria. Risk assessment and monitoring evidence are examined alongside security controls. See [[06-Common-Criteria-Overview]].

A sample is a subset, not the whole population. An exception in a sample does not prove total failure. The auditor evaluates the cause and effect. The report describes notable exceptions.

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. It selects the security category for its SOC 2 Type 2 examination.

Northstar maintains a user inventory in its identity platform. Each account has an owner and a role. New accounts require a ticket approved by a manager. Departures trigger an account disable ticket. The security lead reviews the review queue each quarter and records the result.

Northstar requires MFA for all administrative access. Firewalls separate the public portal from the database. Logs flow to a central collector with a 90-day retention setting. Alerts for failed logins reach an on-call mailbox.

A fictional scanner called Scanly reports vulnerabilities each month. Critical findings are tracked in a fictional tracker called TrackPoint. Changes require approval in TrackPoint before deployment.

Harbor Assurance Group, LLP is the fictional auditor. It selects ten new accounts, four access reviews, and twelve change tickets. It finds one access review completed late. The report notes the exception. Northstar documents a corrective action. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is treating security as a product. Tools help, but operation and evidence determine effectiveness.

The second mistake is ignoring service accounts. Non-human accounts often hold high privileges. They need owners and reviews.

The third mistake is using shared accounts. Shared credentials break accountability. Logs cannot identify a person.

The fourth mistake is collecting logs without reviewing them. Collection alone does not detect incidents.

The fifth mistake is skipping offboarding. Former staff accounts are a common risk.

The sixth mistake is assuming the security criterion covers confidentiality or privacy automatically. Those are separate categories. See [[10-Confidentiality-Criterion]] and [[11-Privacy-Criterion]].

## Relationship to Other Frameworks

NIST SP 800-53 Rev. 5 provides detailed control identifiers for access control, audit, and system protection. Those controls can help design the program. NIST Cybersecurity Framework 2.0 functions Protect, Detect, and Respond organize similar work. CIS Controls version 8.1 gives a prioritized baseline. These are aids. They do not replace the examination.

## Limitations

This note explains the criterion in original words. It does not reproduce official text. It does not assert an unverified revision label. The fictional example uses invented companies and tools. Readers should confirm requirements from the official source and their auditor.

## Summary

The security criterion is mandatory in every SOC 2 report. It asks whether the system is protected against unauthorized access, use, and modification. Practical coverage includes identity, network, data, logging, vulnerability, change, and incident controls. Auditors test design in Type 1 and operation in Type 2. Evidence must come from normal operations.

## Security Control Testing Examples

A Type 2 auditor selects samples from populations. Understanding a few common tests helps a provider prepare.

Access review test. The auditor asks for all quarterly reviews in the period. The auditor selects three. For each, the auditor checks the date, the reviewer, the account list, and the decisions. The auditor may trace a removal to a ticket. A late review becomes an exception.

Change management test. The auditor asks for a list of production changes. The auditor selects ten. For each, the auditor checks approval, test evidence, and deployment note. An approval dated after deployment is an exception unless the change was an emergency with a documented retrospective review.

Vulnerability test. The auditor asks for scan reports and remediation records. The auditor selects five high severity findings. The auditor checks that each was tracked to closure within the stated timeframe.

Incident test. The auditor asks for incident records. The auditor selects two. The auditor checks the timeline, the response, and the post-incident review. A case with no root cause is a gap.

Backup test. The auditor asks for restore results. The auditor checks that an integrity check was performed. A job status alone is not enough.

Configuration test. The auditor may inspect a setting directly. An export from the identity platform showing multi-factor enforcement is an example. The export should carry a date and a source.

Each test has the same shape. Define the population. Select a sample. Check attributes. Record the result. Evaluate exceptions. The provider can use the same shape for internal checks.

## Reading Security Exceptions

An exception is a deviation from the intended control. The word sounds serious. Many exceptions are minor.

A single late review is a minor exception. The control still worked in other periods. The cause may be a holiday or an absence. A remediation such as a calendar reminder is proportionate.

A control that never ran is a major exception. A policy may exist, but no record shows operation. The auditor may conclude the control did not operate effectively.

An exception with no root cause is concerning. It suggests the organization did not investigate. A clear cause and a verified fix reduce concern.

A repeated exception is also concerning. The same issue in several samples suggests a systemic weakness. A one-off issue suggests a local mistake.

The reader of a report should look at the exception section. The auditor's description includes context. The provider may add a management response. Both help.

The reader should also consider the criteria affected. An exception in a low-risk control matters less than one in a critical control. Judgment is required.

A provider should never hide an exception. Concealment destroys the value of the engagement. Honest reporting with remediation builds long-term trust. See [[19-SOC-2-Examination-and-Remediation]].

## Security Program Maturity

A security program develops over time. A new provider often starts with tools. A mature provider has processes and evidence. Understanding the stages helps a reader judge a report.

At the first stage, controls are informal. A developer has administrator access. Passwords are shared. There is no inventory of accounts. A report at this stage will have many findings.

At the second stage, controls are documented. Policies exist. Accounts have owners. Change approval is written down. Operation may be inconsistent. A Type 1 report is realistic. A Type 2 report may show exceptions.

At the third stage, controls are repeatable. Activities happen on a schedule. Records are retained. Monitoring finds gaps. A Type 2 report becomes practical.

At the fourth stage, controls are measured. Metrics show trends. Exceptions decline. Automation handles routine checks. A provider at this stage can support a strong Type 2 report.

A customer should not demand a stage the provider cannot reach. A recent Type 1 from an early-stage provider may be honest. A weak Type 2 from the same provider would be more concerning.

## Failure Modes in Security Controls

Security controls fail in predictable ways. Knowing the patterns helps a reader look in the right place.

Credential failure is common. A password is reused. A token is stolen. MFA is not enforced on an administrative account. The control exists but does not cover the right path.

Permission failure is common. A user changes roles and keeps old access. A service account has no owner. A privileged group grows over time. Access reviews find these issues when they are performed.

Change failure is common. A deployment skips approval. A configuration edit is made directly in production. A test result is not recorded. The system changes faster than the control.

Detection failure is common. Logs are collected but not reviewed. Alerts go to a mailbox no one watches. A customer reports an incident before the provider notices.

Recovery failure is common. A backup job succeeds but the restore fails. A runbook is outdated. A key is missing.

Each failure mode has a matching evidence question. Ask for the MFA setting. Ask for the access review. Ask for the change ticket. Ask for the alert record. Ask for the restore result.

## A Small Security Evidence Walkthrough

A fictional walkthrough shows how the pieces fit. Northstar Analytics, LLC selects security. Its auditor asks for evidence for five controls.

For MFA, the security lead exports the identity configuration. The export shows that all administrative roles require a second factor. The export has a date and a source name.

For access review, the lead provides four quarterly records. Each lists twelve accounts with decisions. One record shows a removal with a ticket number.

For change management, the lead provides twenty tickets. Nineteen have approval and test notes. One emergency ticket has a retrospective review from the next day.

For detection, the lead provides alert records. One alert was a false positive. It was closed with a note. Another led to an incident case.

For recovery, the lead provides restore results. One test failed. The record shows the fix and a successful retest.

The auditor samples rather than inspects everything. The evidence is natural. Dates line up. Exceptions are explained. This is what a prepared program looks like.

## Mapping Security Controls to Common Framework Sources

A provider often asks which controls to implement. Several public sources help. They are design aids, not official SOC 2 requirements.

NIST SP 800-53 Rev. 5 offers a detailed catalog. Access control, audit, and system protection families map naturally to security work. A provider can select relevant controls and adapt them.

NIST Cybersecurity Framework 2.0 organizes work into six functions. Govern covers roles and policy. Identify covers inventory and risk. Protect covers safeguards. Detect covers discovery. Respond covers action. Recover covers restoration. A provider can use these functions to structure a program.

CIS Controls version 8.1 gives a prioritized baseline. Inventory, account management, and logging are early priorities. These safeguards support security goals.

The mapping is analytical. An organization should not claim that using these sources creates automatic SOC 2 coverage. The examination still evaluates controls against the Trust Services Criteria. The mapping helps design and communication.

A useful practice is a crosswalk table. List the security controls in one column. List the supporting framework references in another. Note where no reference exists. The table helps staff understand why a control exists.

## Security in a Type 1 versus Type 2 Engagement

A Type 1 engagement asks whether security controls are suitably designed. The auditor reads policies, diagrams, and configurations. The auditor confirms placement in operation at the as-of date.

A Type 2 engagement asks whether the controls worked. The auditor samples records across the period. Access reviews, change tickets, alerts, and restore results are common samples.

The same control can produce different evidence in each engagement. A policy document supports Type 1. A policy plus a year of review records supports Type 2.

A provider should not assume that Type 1 findings disappear in Type 2. A design weakness found early should be fixed before the period begins. A clean Type 2 is easier when design is sound.

## A Final Reader Checklist

A reviewer of the security criterion should ask a short set of questions. Does the scope include the system that holds our data? Are administrative accounts protected by multi-factor authentication? Are access reviews performed and dated? Are changes approved before deployment? Are logs reviewed, not merely stored? Are alerts assigned to an owner? Are backups restored and verified? Are exceptions explained with a root cause?

Each question maps to evidence in the report. A missing answer is a topic for a follow-up question. The report is a starting point for due diligence, not the end of it.

## Connecting Security to the Other Categories

Security is the base, but it is not the whole report. A reader should understand how it connects to the other categories.

Availability depends on security. An attacker can cause an outage. A ransomware event can encrypt data. Security controls reduce that risk. Availability controls then handle what remains.

Processing integrity depends on security. Unauthorized modification changes results. Access control and change management protect correctness.

Confidentiality depends on security. Access control and encryption protect designated information. Without them, confidentiality promises cannot hold.

Privacy depends on security. Personal information needs protection from unauthorized disclosure. Security controls provide part of that protection.

This dependence is why security is mandatory. A report that omits it would undermine every other promise.

A provider should still test each category on its own terms. Strong security does not automatically satisfy availability monitoring. The categories have distinct criteria and evidence.

## The Role of the System Description

The security opinion covers the described system. A reader should compare the description with the service they use.

If a component is excluded, security controls there are not examined. A customer that relies on that component has a gap. Ask before signing.

If a vendor is carved out, its controls are not tested. Read the CSOCs and seek the vendor's report.

If a control is described in general terms, ask for detail. "Access is controlled" is not as useful as "MFA is enforced on administrative roles."

The description should also list CUECs. A customer that ignores them cannot rely on the opinion.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/publications/detail/sp/800-61/rev-2/final) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
