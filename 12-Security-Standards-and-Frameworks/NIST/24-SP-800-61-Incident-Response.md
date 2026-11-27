---
title: NIST SP 800-61 Incident Response
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - sp-800-61
  - incident-response
  - csf-profile
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/61/r3/final
---

# NIST SP 800-61 Incident Response

> [!info]+ Key idea
>
> NIST SP 800-61 Revision 3 is a Cybersecurity Framework 2.0 Community Profile that describes incident response recommendations across the full risk management lifecycle. It replaced the older Computer Security Incident Handling Guide, which was withdrawn in April 2025.

> [!important]+ Verified publication status
>
> The current final publication is SP 800-61 Revision 3, published April 2025. Its full title is *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile*. It supersedes SP 800-61 Revision 2 from August 2012, which CSRC marks as withdrawn on April 3, 2025. No later final revision was listed on the CSRC page accessed 2026-11-27.

## Introduction

Incident response is the organized approach to handling a security event that harms or threatens an organization. It includes preparation, detection, analysis, containment, recovery, and learning. A mature incident response capability reduces damage and shortens disruption.

NIST SP 800-61 has been a reference for incident response for many years. Revision 2, the *Computer Security Incident Handling Guide*, was published in 2012. It described a lifecycle of preparation, detection and analysis, containment, eradication, and recovery, followed by post-incident activity. Many teams still use that language.

Revision 3 changed both the title and the structure. It is now a Cybersecurity Framework 2.0 Community Profile. That means it organizes incident response recommendations around the six CSF 2.0 functions: Govern, Identify, Protect, Detect, Respond, and Recover. The change reflects a broader view. Incident response is not only a team that reacts to alerts. It is a capability that spans governance, risk management, and recovery.

This note explains Revision 3, preserves useful historical context from Revision 2 where relevant, and provides a practical workflow using synthetic data. The CSF functions are introduced in [[03-NIST-CSF-2.0-Overview]]. Digital forensic support is covered in [[26-SP-800-86-Forensics-in-IR]].

> [!warning]+ Historical guidance
>
> SP 800-61 Revision 2 is withdrawn. Do not cite it as the current NIST incident response guide. It remains useful for understanding the origin of common practices, but current work should reference Revision 3.

## What a Community Profile is

A Cybersecurity Framework Community Profile is a set of outcomes that a specific community considers important for a specific purpose. The CSF itself is broadly applicable. A profile selects and interprets outcomes for a narrower context.

SP 800-61 Revision 3 applies that idea to incident response. It maps incident response considerations to CSF 2.0 categories and subcategories. It encourages organizations to treat incident response as part of cybersecurity risk management rather than an isolated technical function.

The publication seeks to help organizations prepare for incident responses, reduce the number and impact of incidents, and improve the efficiency and effectiveness of detection, response, and recovery. It also encourages the use of online resources alongside the document because incident response guidance evolves quickly.

A profile is not a standard with fixed requirements. An organization adapts it to its size, sector, and risk environment. That flexibility is useful and also a limitation. Two organizations can both claim to use the profile while doing very different work.

## Core terminology

An event is any observable occurrence in a system or network. An event can be benign, such as a successful login, or harmful, such as a failed login attempt from an unknown source.

A security incident is an event or series of events that violates security policy or threatens the confidentiality, integrity, or availability of information. A single failed login is an event. A sustained credential stuffing campaign that leads to account takeover is an incident.

An incident response team, often shortened to CSIRT or CERT, is the group responsible for handling incidents. The team may be a dedicated group, a distributed set of responders, or a contracted service.

Indicators of compromise are observable artefacts that suggest malicious activity. An unusual IP address, a strange process name, or a modified file hash can be an indicator.

Containment limits the scope or impact of an incident. Eradication removes the cause. Recovery restores systems and data to a trusted state.

Lessons learned are the improvements identified after an incident. A post-incident review converts experience into better playbooks, controls, and training.

## Mapping incident response to CSF 2.0 functions

The table below is an analytical summary of how incident response activities relate to the CSF 2.0 functions. It is not a copy of the publication.

| CSF function | Incident response relevance |
|---|---|
| Govern | Establish incident response policy, roles, legal obligations, and communication authority |
| Identify | Maintain asset and data inventories, understand dependencies, and manage vulnerabilities |
| Protect | Deploy controls that reduce incident likelihood and limit blast radius |
| Detect | Monitor telemetry, detect anomalies, and triage alerts |
| Respond | Analyze, contain, eradicate, communicate, and coordinate during an incident |
| Recover | Restore services, validate integrity, and improve resilience |

The Governor function is new in CSF 2.0 compared with CSF 1.1. Its presence in incident response guidance is significant. It means that incident response needs executive accountability, documented authority, and clear decision rights before an incident occurs.

## The incident response workflow

The following diagram combines the classic operational sequence with the broader CSF view. Node labels are quoted and no semicolons are used.

```mermaid
flowchart TD
  A["Govern set policy and roles"] --> B["Identify assets and dependencies"]
  B --> C["Protect reduce exposure"]
  C --> D["Detect and alert"]
  D --> E["Triage and scope"]
  E --> F["Contain the incident"]
  F --> G["Eradicate root cause"]
  G --> H["Recover services"]
  H --> I["Post incident review"]
  I --> J["Update playbooks and controls"]
  J --> A
```

The loop shows why governance belongs in the workflow. Lessons learned should change policy and controls. If an incident ends with a report but no change, the organization is likely to repeat it.

## Preparation

Preparation determines whether a team can act quickly under stress. It includes writing a policy, defining roles, building playbooks, training staff, and establishing communication channels.

A policy should state who can declare an incident, who leads the response, and who communicates with external parties. Ambiguity here causes delays. Legal and regulatory notification obligations should be identified in advance.

Playbooks are scenario-specific procedures. A ransomware playbook differs from a phishing playbook. Each playbook should list decision points, required evidence, and escalation contacts. Synthetic contact data should be used in training.

Communication channels must exist outside the systems being attacked. If the organization relies on a single chat platform and that platform is unavailable, responders lose coordination. An alternate channel should be defined.

Training includes tabletop exercises and technical drills. A tabletop exercise walks through a scenario with discussion. A technical drill tests tools in a controlled lab. Both are useful.

## Detection and analysis

Detection depends on telemetry. Common sources include endpoint logs, network flow records, authentication logs, application logs, cloud audit trails, and security alerts. The quality of detection is limited by the quality and coverage of these sources.

Triage decides whether an alert deserves investigation. Analysts consider the asset involved, the behavior observed, the reputation of external indicators, and the presence of related alerts. A single alert rarely tells the whole story.

Scoping determines what has been affected. Analysts build a timeline, identify affected hosts or accounts, and look for lateral movement. Scoping is iterative. New evidence can expand the incident.

Analysis should be documented. Investigator notes, timeline entries, and evidence identifiers allow another analyst to review the conclusion. This discipline also supports later legal or regulatory needs.

> [!note]+ Forensic support
>
> When an incident may lead to legal action or regulatory reporting, evidence handling becomes critical. SP 800-86 provides older forensic guidance, described in [[26-SP-800-86-Forensics-in-IR]]. Consult legal counsel before collecting evidence in a real incident.

## Containment, eradication, and recovery

Containment stops the incident from spreading. Short-term containment might isolate a host from the network. Longer-term containment might disable a compromised account or block an external address. Containment decisions balance harm from the incident against harm from the response. Taking a critical server offline can cause significant business disruption.

Eradication removes the root cause. That might involve removing a malicious process, deleting a persistence mechanism, or patching the vulnerability that allowed entry. Eradication without root cause analysis leads to reinfection.

Recovery restores normal operations. Systems are rebuilt or restored from known-good backups. Accounts are reset. Controls are verified. Monitoring is heightened after recovery because attackers often return.

Validation matters. A restored system should be checked for the original indicators and for unexpected changes. A backup restored without validation may reintroduce the same weakness.

## Communication and coordination

Incident response is a communication intensive activity. Internal stakeholders include executives, legal counsel, human resources, public relations, IT staff, and business owners. External parties may include customers, regulators, law enforcement, suppliers, and incident response partners.

A communication plan should define who speaks for the organization, what information can be shared, and how approvals are obtained. Premature or inaccurate statements can cause legal and reputational harm.

Information sharing with other organizations can improve detection. Trusted groups and industry channels allow anonymized indicators to be exchanged. Sharing should follow organizational policy and protect sensitive data.

## Python incident triage example

The script below assigns a simple priority to synthetic alerts. It demonstrates structured triage, not automated response.

Purpose: show deterministic priority assignment from alert fields.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `triage.py`.

```python
# triage.py
# Illustrative incident alert triage. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import List

SEVERITY_WEIGHT = {"low": 1, "medium": 2, "high": 3, "critical": 4}
CRITICAL_ASSETS = {"payments-db", "identity-server"}

@dataclass
class Alert:
    alert_id: str
    severity: str
    asset: str
    sigma_count: int

def priority(alert: Alert) -> str:
    """Return a triage priority using deterministic rules."""
    if alert.severity not in SEVERITY_WEIGHT:
        raise ValueError("Unknown severity: " + alert.severity)
    score = SEVERITY_WEIGHT[alert.severity]
    if alert.asset in CRITICAL_ASSETS:
        score += 2
    if alert.sigma_count >= 3:
        score += 1
    if score >= 6:
        return "P1"
    if score >= 4:
        return "P2"
    return "P3"

if __name__ == "__main__":
    sample = [
        Alert("AL-001", "high", "payments-db", 2),
        Alert("AL-002", "medium", "workstation-17", 1),
        Alert("AL-003", "low", "web-proxy", 4),
    ]
    for alert in sample:
        print(alert.alert_id, priority(alert))
```

Explanation:

- `SEVERITY_WEIGHT` converts severity words into numbers. The scale is defined in one place.
- `CRITICAL_ASSETS` holds synthetic asset names that raise priority. A real organization should derive this from its asset inventory.
- `priority` adds points for critical assets and repeated alerts. It validates severity before scoring.
- The sample produces different priorities from different inputs. No real systems are named.

Execution: `python triage.py`.

Expected output format: one line per alert containing the identifier and a priority of P1, P2, or P3. The output is illustrative and was not executed.

Error handling: an unknown severity raises `ValueError`. A production script should also validate the asset name and the count.

Security considerations: the script makes no network calls and uses no credentials. It must not be used to take automated action against systems.

Limitations: the scoring rules are illustrative and not derived from NIST guidance. They do not replace analyst judgment.

Testing method: verify a critical alert with many correlated signals returns P1 and a low severity alert on a normal asset returns P3.

## Common mistakes

The first mistake is treating incident response as a tool purchase. Tools support a process. Without defined roles and playbooks, tools produce unmanaged alerts.

The second mistake is skipping documentation during an incident. Responders under pressure often rely on memory. Notes taken during the event are more accurate than notes written days later.

The third mistake is restoring from backups without eradicating the entry point. The attacker returns through the same path.

The fourth mistake is communicating externally without coordination. Notification obligations differ by jurisdiction and contract. Legal review is essential.

The fifth mistake is holding a lessons learned meeting and then taking no action. Improvement requires assigned owners and tracked milestones.

## Advanced considerations

### Measuring the capability

Useful measures include mean time to detect, mean time to contain, and the percentage of incidents handled under the documented playbook. Metrics should drive improvement, not individual blame.

### Threat intelligence integration

Indicators from trusted sources can improve triage. They should be validated before use because stale indicators create false positives. Intelligence should be stored with a confidence rating and an expiration date.

### Cloud incidents

Cloud environments change the evidence model. Logs may be centralized in a provider service. Snapshots may be ephemeral. Incident plans should identify which evidence sources are available and how long they are retained.

### Relation to risk management

Revision 3 places incident response inside the CSF 2.0 risk management cycle. Results from incidents should update risk assessments, as described in [[20-SP-800-30-Risk-Assessments]], and inform control selection in [[22-SP-800-53-Security-Controls]].

## Transition from the withdrawn Revision 2

Many incident response procedures were written against SP 800-61 Revision 2. That publication was withdrawn on April 3, 2025. Revision 3 was finalized the same month. The two documents are different enough that a simple version swap is not sufficient.

Revision 2 was a guide. It described a lifecycle that moved from preparation through detection and analysis, containment, eradication, recovery, and post-incident activity. It gave practical advice on building a CSIRT and on handling incidents. It was organized around the work of a response team.

Revision 3 is a Community Profile. It maps recommendations to the six functions of the Cybersecurity Framework 2.0. It places incident response inside cybersecurity risk management. The audience is broader than a response team. Executives, risk managers, privacy staff, and business owners all have roles.

An organization updating its procedures should do three things. First, compare the old procedure with the CSF functions to find missing governance and recovery content. Second, confirm that roles and communication authority are documented. Third, check whether online implementation resources published by NIST contain more current detail than the document itself.

Do not delete useful material from Revision 2 simply because it is withdrawn. A well-tested containment procedure is still valuable. Rebase it on current guidance and cite the current publication.

## Incident lifecycle in detail

The operational part of incident response follows a sequence. Each stage has decision points.

Preparation includes policy, roles, playbooks, training, and tools. A useful policy names who can declare an incident and who communicates externally. A playbook should fit on a few pages and list concrete steps. Training should include both discussion exercises and technical drills.

Detection converts telemetry into a decision. Analysts triage alerts, correlate signals, and decide whether an incident exists. Detection quality depends on log coverage and on the relevance of alert rules.

Analysis establishes scope. Analysts build a timeline and identify affected assets and accounts. They consider whether the incident is part of a larger campaign. Analysis should remain open to alternative explanations.

Containment limits harm. Short-term containment might isolate a host. Long-term containment might rebuild a service. The decision should weigh business impact against the risk of continued access.

Eradication removes the root cause. If a stolen credential was used, the credential must be revoked. If a vulnerable service was the entry point, it must be patched. Eradication without root cause analysis leads to recurrence.

Recovery restores service. Systems are rebuilt from known-good sources. Controls are verified. Monitoring is heightened after recovery because attackers often attempt to return.

Post-incident activity converts experience into improvement. The team reviews what happened, what worked, and what should change. Actions from the review need owners and dates.

## Metrics and continuous improvement

A mature program measures its capability. Useful measures include the time from event to detection, the time from detection to containment, and the proportion of incidents handled under a documented playbook.

Metrics should not be used to blame individuals. Their purpose is to find process weaknesses. Slow detection may indicate a logging gap rather than an analyst problem.

Improvement actions should be tracked like other remediation work. A playbook update with no owner will not be completed. A training gap with no scheduled exercise will persist.

Metrics should be reviewed alongside the risk register in [[20-SP-800-30-Risk-Assessments]]. An incident that reveals a high residual risk should change the control set.

## Questions reviewers ask about incident response

An assessor examining an incident response capability will usually ask the following questions.

Who can declare an incident? The answer should name a role and describe delegation.

How are external notifications approved? The answer should identify legal review and decision authority.

Which playbooks exist, and when were they exercised? The answer should name the playbooks and the exercise dates.

How is evidence from an incident stored? The answer should describe a controlled location and access rules.

How are lessons learned tracked? The answer should show actions with owners and due dates.

How does incident knowledge change the risk assessment? The answer should reference a real update.

A capability that answers these questions demonstrates that incident response is a managed program rather than an ad hoc reaction.

## A sample incident walkthrough

A walkthrough shows how the pieces fit together. The following scenario is entirely synthetic.

Northwind Labs detects that an attacker has used stolen credentials to access a customer portal account. The alert comes from an unusual login location followed by a bulk export of invoices.

Detection and triage. The alert is rated high because the account has privileged access and the export volume is abnormal. The analyst checks related alerts and finds three failed logins from the same location in the previous hour. An incident is declared.

Scoping. The analyst builds a timeline. The first suspicious login occurred fourteen hours before detection. The attacker created a second account and modified a report configuration. The affected assets are the portal, the customer database, and the log collector.

Containment. The team disables both accounts and blocks the source address. The portal remains available because the accounts were limited to a reporting role. The decision to avoid taking the service offline is documented.

Eradication. The team reviews how the credentials were obtained. Evidence suggests phishing. The team resets credentials for the affected users and enforces multifactor authentication for that role. The report configuration is restored from a known-good copy.

Recovery. The export job is rerun and validated. Monitoring is heightened for seven days. No further suspicious activity is observed.

Communication. Legal counsel is informed because customer invoice data was accessed. The communication lead prepares a statement. The organization follows its notification obligations.

Lessons learned. The review identifies three actions. Add encryption export alerts to the detection rule set. Reduce the time to enforce multifactor authentication for privileged roles. Update the phishing playbook with the observed technique. Each action receives an owner and a due date.

Risk update. The risk assessment in [[20-SP-800-30-Risk-Assessments]] is updated. The likelihood of credential compromise is raised. Control selection is revisited in [[22-SP-800-53-Security-Controls]].

This walkthrough shows why the CSF functions are useful. Govern set the authority to declare and communicate. Identify supplied the asset and account data. Protect limited the damage. Detect found the activity. Respond contained it. Recover restored service.

## Study path and next steps

Read the Cybersecurity Framework overview in [[03-NIST-CSF-2.0-Overview]] first. SP 800-61 Revision 3 is a CSF Community Profile. Without the Framework context, the structure of the publication is hard to understand.

The Respond function in [[08-CSF-Respond-Function]] and the Recover function in [[09-CSF-Recover-Function]] provide the outcome view. Forensic support is explained in [[26-SP-800-86-Forensics-in-IR]]. Technical testing and validation are covered in [[27-SP-800-115-Security-Testing]].

A useful self-check is to take the synthetic scenario in this note and map each event to a CSF function. Detection and triage belong to Detect. Containment and communication belong to Respond. Restoration belongs to Recover. Policy and authority belong to Govern.

A second check is to explain why Revision 3 is not just a new edition of the old incident handling guide. The answer should mention the Community Profile structure and the broader audience.

A third check is to name three items that a communication plan must define before an incident occurs. The answer should include decision authority, external contacts, and an alternate channel.

Finally, explain why lessons learned need owners. A review without assigned actions does not improve the capability.

## Summary

SP 800-61 Revision 3 is the current NIST incident response publication. It is a CSF 2.0 Community Profile that embeds incident response in cybersecurity risk management. It supersedes the withdrawn Revision 2 guide. A mature capability requires governance, asset knowledge, protective controls, detection, coordinated response, recovery, and continuous improvement through lessons learned.

## References

- [NIST SP 800-61 Rev. 3, Incident Response Recommendations and Considerations for Cybersecurity Risk Management](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2, Computer Security Incident Handling Guide (withdrawn)](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Incident Response project](https://csrc.nist.gov/projects/incident-response) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
