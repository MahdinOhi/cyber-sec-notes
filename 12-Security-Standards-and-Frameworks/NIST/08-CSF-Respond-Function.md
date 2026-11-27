---
title: CSF Respond Function
module: Security Standards and Frameworks
category: NIST
difficulty: beginner
tags:
  - nist
  - cybersecurity-framework
  - respond
  - incident-response
  - communication
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://doi.org/10.6028/NIST.CSWP.29
---

# CSF Respond Function

> [!info]+ Key idea
>
> Respond covers what an organization does after an event is detected. In CSF 2.0 it includes incident management, analysis, reporting and communication, and mitigation. Good response depends on prepared people, clear authority, and accurate records.

## What Respond does

Detect produces an alert. Respond turns that alert into controlled action. The function answered four questions in version 2.0. Who coordinates the work? What happened and how serious is it? Who needs to be told? How do we limit the harm?

Response is not improvisation. A team that meets an incident for the first time during the incident will lose time. Preparation happens before the event. It includes plans, roles, contact lists, tools, training, and exercises. Those preparation activities appear in several functions. Govern sets authority. Identify provides asset context. Protect supplies logging and access controls. Detect supplies alerts.

> [!important]+ Response is a team activity
>
> A single analyst can detect an event. Response usually involves system owners, communications staff, legal advisers, and leadership. Define who does what before an incident occurs.

## Categories in Respond

| Code | Category | Purpose in plain language |
|---|---|---|
| RS.MA | Incident Management | Coordinate response activities and maintain an incident record |
| RS.AN | Incident Analysis | Investigate the event and determine scope and impact |
| RS.CO | Incident Response Reporting and Communication | Share information internally and externally |
| RS.MI | Incident Mitigation | Contain, isolate, and reduce the impact of the incident |

Version 1.1 used four related categories with different names. Version 2.0 reorganizes them. The current identifiers are the ones to use in new profiles.

## Incident Management

Incident Management is the coordination layer. It makes sure that work is assigned, tracked, and closed. A response without coordination becomes a set of uncoordinated actions that may make the situation worse.

An incident record should include several items.

- A unique identifier and the time the event was declared.
- The declaration authority and the severity.
- The systems, data, and people involved.
- A timeline of actions and decisions.
- Owners for each active task.
- Links to evidence and analysis notes.
- The current status and the next scheduled update.

Severity should be defined in advance. A useful definition connects severity to impact and urgency. A minor incident may affect one user. A major incident may affect a critical service or expose sensitive data. The severity determines who is notified and how often updates occur.

Coordination also means managing handoffs. Incidents do not respect working hours. A shift change must transfer context. A written timeline and a short verbal briefing work well.

## Incident Analysis

Analysis answers what happened. It starts with the alert and expands into a full picture. Analysts examine logs, configurations, file changes, and process activity. They build a timeline.

A timeline is the backbone of analysis. It orders events and shows cause and effect. An analyst records both observed facts and interpretations. These must be separated. A log showing a connection is an observation. A claim that the connection was attacker controlled is an interpretation that needs support.

Scope is a key question. Which systems are affected? Which accounts were used? What data was accessed? Scope grows as evidence arrives. An initial scope of one host can expand to a domain. Record how the scope changed and why.

Root cause analysis comes later. It asks why the incident was possible. A patch that was never applied is an immediate cause. A patch process without ownership is a root cause. Findings from root cause analysis feed Improvement in Identify and Govern oversight.

Analysis has limits. Evidence may be missing. Logs may be overwritten. A conclusion should state its confidence. A phrase such as "no evidence of access" is different from "no access occurred".

## Reporting and Communication

Communication is a control. Poor communication can cause harm even when technical response is excellent.

Internal communication keeps stakeholders informed. Leadership needs impact and status. System owners need technical detail. Legal staff need facts that may affect obligations. Human resources may need information when staff are involved.

External communication follows rules. Regulators, customers, partners, and law enforcement may need notification. The requirements depend on law, contract, and policy. Legal review is essential. Do not guess at notification deadlines.

A communication plan should name the following.

- Who is authorized to speak publicly.
- Who approves external statements.
- Which facts are confirmed and which are provisional.
- How often updates are issued.
- Where the current statement is stored.

Accuracy matters more than speed. A statement based on an early assumption can be wrong. Mark early information as preliminary and update it.

## Incident Mitigation

Mitigation reduces harm. Actions include isolating a host, disabling an account, blocking an address, revoking a token, and stopping a process. Each action has a side effect. Isolation can stop an attack and also stop a business service. The decision requires authority and context.

Containment can be short term or long term. Short term containment stops immediate harm. Long term containment makes the environment safe while recovery proceeds. A temporary rule should have an expiry and an owner.

Evidence must be preserved before destructive action. If a host is rebuilt, logs and memory captures may be lost. The response plan should state what to collect first. This requirement connects to digital forensics practice in another domain.

Mitigation should be measured. Did the action stop the activity? Did it introduce a new problem? Record the result in the incident timeline.

## Framework architecture diagram

The diagram below shows the flow from an alert to closure. It includes the feedback path to improvement.

```mermaid
flowchart TD
  AL["Alert from Detect"] --> DEC["Declare incident and set severity"]
  DEC["Declare incident and set severity"] --> MG["RS.MA Coordinate and record"]
  MG["RS.MA Coordinate and record"] --> AN["RS.AN Investigate and build timeline"]
  AN["RS.AN Investigate and build timeline"] --> SCOPE["Determine scope and impact"]
  SCOPE["Determine scope and impact"] --> COM["RS.CO Notify and communicate"]
  SCOPE["Determine scope and impact"] --> MIT["RS.MI Contain and mitigate"]
  COM["RS.CO Notify and communicate"] --> REC["Recover function"]
  MIT["RS.MI Contain and mitigate"] --> REC["Recover function"]
  REC["Recover function"] --> CLOSE["Close incident"]
  CLOSE["Close incident"] --> LESS["Lessons and root cause"]
  LESS["Lessons and root cause"] --> GV["Govern oversight"]
  LESS["Lessons and root cause"] --> IDIM["Identify improvement"]
```

Read the diagram from top to bottom. An alert becomes a declared incident. Coordination starts immediately. Investigation determines scope. Communication and mitigation proceed in parallel. Both feed Recover. Closure produces lessons that return to Govern and Identify.

## Practical work: a simple incident timeline in Python

The example below builds a timeline from synthetic incident actions and checks for gaps in reporting.

### Purpose

The script demonstrates how response records can be validated. It does not manage real incidents.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `incident_actions.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path
from datetime import datetime

DATA = Path("incident_actions.json")

SAMPLE = [
    {"time": "2026-11-27T09:05:00", "actor": "analyst", "action": "alert received"},
    {"time": "2026-11-27T09:20:00", "actor": "lead", "action": "incident declared"},
    {"time": "2026-11-27T10:00:00", "actor": "lead", "action": "leadership notified"},
    {"time": "2026-11-27T11:30:00", "actor": "engineer", "action": "host isolated"}
]

MAX_GAP_MINUTES = 60

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def timeline(actions):
    parsed = []
    for item in actions:
        try:
            stamp = datetime.fromisoformat(item["time"])
        except (KeyError, ValueError):
            stamp = None
        parsed.append((stamp, item))
    parsed.sort(key=lambda pair: pair[0] if pair[0] else datetime.min)
    return parsed

def gaps(rows):
    found = []
    previous = None
    for stamp, item in rows:
        if stamp is None:
            continue
        if previous is not None:
            minutes = (stamp - previous).total_seconds() / 60
            if minutes > MAX_GAP_MINUTES:
                found.append((previous, stamp, minutes))
        previous = stamp
    return found

if __name__ == "__main__":
    rows = timeline(load(DATA))
    for stamp, item in rows:
        label = stamp.isoformat() if stamp else "invalid time"
        print(f"{label}  {item.get('actor','unknown')}: {item.get('action','unknown')}")
    for start, end, minutes in gaps(rows):
        print(f"GAP {minutes:.0f} minutes between {start.time()} and {end.time()}")
```

### Explanation of the code

The `timeline` function parses ISO timestamps and sorts actions. An invalid timestamp is kept but sorted first. The `gaps` function reports periods longer than one hour with no recorded action. Long gaps often mean missing notes, not inactivity.

### Execution

Run `python incident_timeline.py`. Replace the sample list with a JSON file when using lab data.

### Expected output format

Illustrative output, not tested here:

```text
2026-11-27T09:05:00  analyst: alert received
2026-11-27T09:20:00  lead: incident declared
2026-11-27T10:00:00  lead: leadership notified
2026-11-27T11:30:00  engineer: host isolated
GAP 90 minutes between 10:00:00 and 11:30:00
```

### Error handling and security considerations

Bad timestamps are labelled rather than dropped. The script reads local synthetic data. Do not store real incident details in a public exercise file. Incident records often contain sensitive information.

### Limitations and testing method

The script does not judge whether actions were correct. It only finds gaps. It does not validate time zones. To test it, add two actions ten minutes apart and confirm no gap. Add a four-hour gap and confirm the message. Code validation status: NOT_TESTED in this environment.

## Deep theory: the incident lifecycle

Response is often described as a lifecycle with preparation, detection, containment, eradication, recovery, and lessons learned. The CSF Respond and Recover functions map to the middle and later stages. Preparation belongs to Govern, Protect, and Detect.

Preparation sets the conditions. It includes plans, roles, contact lists, legal guidance, and exercises. An untested plan may contain wrong phone numbers or unclear authority. Exercises reveal these defects.

Detection and declaration form the boundary between Detect and Respond. An alert is not yet an incident. A person or system declares an incident when the evidence suggests harm or a credible threat. Declaration triggers the process.

Containment stops growth. It may be followed by eradication, which removes the cause. Eradication can include removing an account, rebuilding a host, or patching a vulnerability. The two steps are different. Containment limits harm; eradication removes the source.

Recovery restores service. It belongs to the Recover function but starts during Respond. A system cannot be returned to service until it is safe.

Lessons learned closes the cycle. Findings change controls, training, and monitoring. A response that produces no changes will meet the same problem again.

## Severity and escalation in depth

Severity is a decision rule. It should be simple enough to apply under stress. A common model uses impact and urgency. Impact asks how much harm occurred or could occur. Urgency asks how quickly action is needed.

A minor incident may be handled by a team lead. A major incident triggers a leadership bridge and legal notification. The rule should name the thresholds. A rule that says "escalate if serious" is not usable.

Escalation must be two-way. A responder can escalate an incident. Leadership can also ask for an escalation when business impact becomes clear. Record who made the decision.

Over-escalation causes fatigue. Under-escalation causes delay. Review severity decisions after each incident. If most incidents are declared major, the threshold is wrong.

## Communication under pressure

Incident communication has three audiences. Technical teams need facts and tasks. Leadership needs impact and decisions. External parties need accurate, approved statements.

Write for each audience separately. A single message that tries to serve all three will be too detailed for leaders and too vague for engineers.

Use a standard update structure. State what happened, what is known, what is unknown, what is being done, and when the next update will come. This structure reduces speculation.

Record approvals. An external statement should be approved by the authorized person. Keep a copy with a timestamp. This protects the organization and helps later review.

## Operational considerations for Respond

A response program needs a regular rhythm.

- Review contact lists monthly.
- Exercise the plan at least once a year.
- Review severity decisions after each incident.
- Update communication templates after lessons learned.
- Check that evidence collection tools are available.
- Track the age of open incident records.

Measures include time to declare, time to contain, time to notify, and the number of repeated incidents. Trends matter more than absolute values because environments differ.

## Classification and scoping in depth

The first hours of an incident are uncertain. Analysts work with partial data. A structured classification method keeps the team from jumping to conclusions.

Start by stating what is observed. A log entry, a file hash, or an alert is an observation. It is either present or not present. Next state what the observation suggests. This is an inference. It may be wrong. Finally state what is not known. Listing unknowns prevents a team from treating silence as proof.

Update the classification as evidence arrives. An incident that starts as a policy violation can become a confirmed compromise. Record the change and the evidence that caused it. This audit trail supports later review.

Scope grows in layers. The first layer is the affected host or account. The second layer is the network segment or service. The third layer is the organization. Each layer requires different evidence. Credential reuse can expand scope quickly. A token seen on one host may be valid everywhere.

Containment decisions depend on scope. If scope is uncertain, a broader action may be safer. If the affected service is critical, a narrower action may be preferred. Record the reasoning so that a reviewer understands the trade-off.

## Metrics and reporting

Useful response measures include the following.

- Time from alert to declaration.
- Time from declaration to containment.
- Time to first external notification.
- Number of incidents by severity and cause.
- Percentage of incidents with a completed lessons record.
- Age of open incident records.

These measures support different questions. Speed measures test the process. Cause counts test prevention. Lessons completion tests improvement. Open age tests discipline.

Report trends rather than single values. A single fast response may be luck. A steady improvement over six months shows a working process.

Avoid measures that reward hiding incidents. If team performance is judged only by the number of incidents, staff may avoid declaring them. Measure the quality of handling instead.

## Coordination with external parties

Incidents rarely stay inside one organization. A supplier may be the source. A customer may be affected. A managed service provider may operate the affected system. Coordination with external parties needs the same discipline as internal work.

Start with the contract. It may name notification duties, evidence sharing rules, and escalation contacts. Find these before the incident. A contract reviewed during a crisis is a contract that will be misread.

Share the minimum useful information. An external partner needs facts relevant to their role. They do not need the full incident record. Apply the same minimization used in monitoring.

Use a single point of contact for each external party. Multiple informal contacts create conflicting statements. Record what was shared and when.

Suppliers can provide logs and expertise. They can also create risk if their access is broad. Response plans should state how supplier access is suspended and restored.

## Worked example

A fictional organization detects unusual activity on a file server. An analyst declares a minor incident. The lead opens a record and assigns investigation. Logs show that a contractor account accessed a folder outside its normal scope. The severity is raised because sensitive data may be involved.

The response team isolates the server after preserving logs. Communication notifies the privacy lead and legal adviser. The account is disabled. Analysis finds that the contractor reused credentials from another service. The server is rebuilt and returned to service through Recover.

The review identifies two lessons. Contractor accounts lacked multi-factor authentication, and access reviews were overdue. Both become tracked improvements. The severity rule is updated because the initial rating was too low.

## Evidence handling in response

Response and investigation often run together. The team needs to act quickly and also preserve facts. These goals can conflict. A decision to isolate a host can destroy volatile data. A decision to collect a full memory image can delay containment.

A simple rule helps. Collect what is volatile first, then contain. Volatile data includes running processes, network connections, and memory. It disappears when a system powers off. Disk data remains. Record what was collected, by whom, with which tool, and at what time.

Integrity matters. A hash value allows a reviewer to confirm that evidence did not change. Record the hash at collection. Store the original copy separately from working copies. Analysts examine copies, not originals.

Chain of custody records every transfer. Each handoff should include a person, a time, and a reason. This discipline matters even when a case will not go to court. It makes the analysis reproducible.

Not every incident needs forensic collection. A simple misconfiguration can be fixed without imaging a disk. The response plan should define when deep collection is required. Severity and data sensitivity often drive the decision.

## Roles and coordination models

Small organizations combine roles. Large organizations use a formal structure. Both can work when responsibilities are clear.

A common structure includes an incident lead, a technical lead, a communications lead, and a scribe. The incident lead owns decisions and severity. The technical lead directs investigation and mitigation. The communications lead manages internal and external messages. The scribe maintains the timeline. The scribe is valuable because the lead cannot both decide and record everything.

A technical advisory group can support the lead. It may include system owners, security engineers, privacy staff, and legal advisers. The group meets as needed. It does not replace the lead.

Authority must be explicit. Who may isolate a production service? Who may disable an executive account? Who may notify a regulator? These questions should have named answers before the incident. A search for an answer during an incident costs time.

Exercises test the structure. A tabletop exercise walks through a scenario without changing systems. A technical exercise tests tools and evidence collection. Both reveal different problems.

## Legal and regulatory notification

Notification duties depend on jurisdiction, sector, contract, and the type of data involved. A response plan should not try to list every rule. It should state how to find the rule and who makes the call.

Keep a decision record. It should show what was known at the time, which rule was considered, who approved notification, and when the notice was sent. Later facts may change the picture. The record protects the organization from hindsight criticism.

Notification deadlines are time sensitive. A team that waits for perfect facts may miss the deadline. Partial notification with a clear statement of what is unknown can be appropriate. Legal advice is essential.

Law enforcement involvement also needs a rule. Some incidents require reporting. Others benefit from assistance. Contact should go through an authorized person.

## Final perspective

Respond is the function where preparation pays off. A calm, recorded, coordinated response is the result of earlier work in governance, inventory, protection, and detection. A student should remember three habits. Declare incidents with a defined severity. Preserve evidence before destructive action. Turn every lesson into a tracked change.

## Common mistakes and misconceptions

- Treating incident response as improvisation.
- Declaring severity without a written rule.
- Taking destructive action before preserving evidence.
- Communicating assumptions as facts.
- Closing an incident without lessons learned.
- Forgetting that mitigation can disrupt business services.

## Links to later notes

Recovery continues in [[09-CSF-Recover-Function]]. NIST incident response guidance is developed in [[24-SP-800-61-Incident-Response]]. Governance of escalation appears in [[04-CSF-Govern-Function]]. Control evidence appears in [[19-SP-800-53A-Assessments]].

## Closing perspective

The quality of a response is mostly decided before the incident. Clear severity rules, named authority, contact lists, and evidence procedures make action possible under pressure. A team that practises will work calmly. A team that has not practised will debate basics while time passes. Record decisions, preserve evidence, and close every incident with a change that can be checked.

## Study note on severity and escalation

Severity is a decision rule that must work when people are stressed. Write definitions with concrete examples. A minor incident affects one user and has a known fix. A major incident affects a critical service or exposes sensitive data. A severe incident threatens safety, legal obligations, or continued operation. Include a rule for uncertainty. When impact is unclear, start higher and reduce after evidence arrives. Record who changed the level and why. Escalation should be possible in both directions. A responder may raise severity as scope grows. Leadership may raise it when business impact becomes clear. Both paths need the same written record. Review severity decisions after each incident. If most incidents are declared major, the thresholds are wrong. If serious events are declared minor, the team is minimizing risk. Either finding should change the rule. A severity scale that is never reviewed becomes decoration.

## Self-check questions

1. Name the four categories in the Respond function.
2. Why should severity be defined before an incident?
3. What is the difference between containment and eradication?
4. Why must observations and interpretations be separated in analysis?
5. Who should approve external statements?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 document, CSWP 29](https://doi.org/10.6028/NIST.CSWP.29) — NIST. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Informative References](https://www.nist.gov/cyberframework/informative-references) — NIST. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
