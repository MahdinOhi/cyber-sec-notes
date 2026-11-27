---
title: Business Continuity and Disaster Recovery
module: Security Standards and Frameworks
category: Security Compliance
difficulty: beginner
tags:
  - business-continuity
  - disaster-recovery
  - bia
  - resilience
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-34 Rev. 1
  - NIST Cybersecurity Framework 2.0
  - CISA Resilience resources
---

# Business Continuity and Disaster Recovery

> [!info]+ Key idea
>
> Business continuity keeps essential services running during a disruption. Disaster recovery restores systems and data after one. Both start with a business impact analysis that states what the organization cannot afford to lose.

## Definitions that matter

Business continuity is the capability to continue delivering essential services during and after a disruptive event. It is about the business process, not just the technology. A company can keep its website running but still fail at continuity if staff cannot process orders.

Disaster recovery is the part of continuity that restores technology, data, and infrastructure after a disruption. It deals with backups, alternate sites, rebuild procedures, and restoration testing. Disaster recovery is a subset of continuity, not a synonym.

A business impact analysis (BIA) is the study that identifies essential functions, the consequences of their interruption, and the recovery targets they need. The BIA is the input to both plans. Without it, recovery targets are guesses.

NIST SP 800-34 Rev. 1 is a historical but still useful guide to contingency planning. It was published in 2010, so present it as established guidance rather than a current regulation. NIST Cybersecurity Framework 2.0 treats Recover as a distinct function, which reflects the same idea: recovery is planned work, not improvisation.

> [!note+] Continuity versus incident response
>
> Incident response manages the event: detect, contain, investigate. Continuity manages the service: keep it running or restore it. They overlap during a major event but have different objectives and plans.

## Why continuity is a security control

Security controls protect confidentiality, integrity, and availability. Continuity is the main control for availability over a long disruption. A backup that has never been restored is not a control; it is a hope. A failover site that has never been exercised may not work when needed.

Continuity also limits the impact of attacks. Ransomware that encrypts production data is far less damaging if a tested, isolated copy exists. A supply chain outage matters less if the organization can operate manually for a period. These are risk treatments, and they should appear in the risk register with owners and test dates. [[24-Inherent-and-Residual-Risk]] explains how a treatment changes residual risk.

Continuity is also an obligation. Contracts often promise uptime and recovery times. Regulators may require operational resilience. The obligation register in [[03-Legal-Regulatory-and-Contractual-Requirements]] should include these duties, with the continuity plan as the mapped control.

## The continuity lifecycle

Continuity is a repeating cycle of analysis, planning, testing, and improvement. The diagram shows the stages.

```mermaid
flowchart TD
  A["Business impact analysis"] --> B["Set recovery objectives"]
  B --> C["Choose recovery strategies"]
  C --> D["Write continuity and recovery plans"]
  D --> E["Train and test"]
  E --> F["Review results and findings"]
  F --> G["Update plans and objectives"]
  G --> A
```

The loop matters because systems and business processes change. A plan written two years ago may reference a service that no longer exists. Testing reveals this before a real event does. The arrow from review back to analysis is where improvement happens.

## Business impact analysis

A BIA follows a repeatable process.

1. Identify essential functions. List the services the organization must continue, such as order processing, payroll, or customer support.
2. Identify the resources each function needs: staff, systems, data, suppliers, facilities, and equipment.
3. Estimate the impact of interruption over time. Describe what happens after one hour, one day, and one week.
4. Set a maximum tolerable period of disruption for each function.
5. Derive recovery objectives from those limits.
6. Identify dependencies and single points of failure.
7. Record the results and obtain approval from the function owners.

Impact should be described in several dimensions: financial loss, legal or contractual consequence, safety, reputation, and customer harm. A function with low financial impact may still have high legal impact if a deadline is missed. Ask function owners, not only technologists. The owner understands the consequence of stopping work.

The BIA is a decision document. It should be approved by leadership because it sets priorities. A BIA produced by the technology team alone will reflect technical preference rather than business need.

## Recovery time and recovery point objectives

Two measures drive recovery design. Recovery time objective (RTO) is the maximum time a service may be unavailable before the impact becomes unacceptable. Recovery point objective (RPO) is the maximum age of data that may be lost when a service is restored.

| Measure | Question | Example |
|---|---|---|
| RTO | How quickly must the service return | Four hours for order processing |
| RPO | How much data may be lost | Fifteen minutes of transactions |
| Maximum tolerable period | How long can the business function be disrupted | Two working days before severe harm |

RTO and RPO are not technical defaults. They come from the BIA and must be affordable. A fifteen-minute RPO usually requires synchronous replication, which costs more than nightly backups. If the business cannot justify the cost, the objective should change through an approved decision. Recording an impossible objective creates a plan that fails on paper.

> [!important]+ Objectives are per service, not per company
>
> A payroll system may allow a one-day RTO, while a checkout service allows fifteen minutes. One recovery target for everything will over-spend in some places and under-protect others.

## Recovery strategies

Strategies are ways to meet the objectives. Common options include backups with restore procedures, standby systems that can be activated, replication to a second location, and manual workarounds for a period.

The familiar hot, warm, and cold site labels describe how ready an alternate environment is.

| Strategy | Readiness | Cost | Typical use |
|---|---|---|---|
| Hot site | Near real time, systems running | High | Critical services with short RTO |
| Warm site | Systems available, data restored on activation | Medium | Services with moderate RTO |
| Cold site | Space and power only | Low | Long RTO, low-frequency events |
| Cloud failover | Capacity on demand with prepared images | Variable | Services with elastic demand |

Backups alone are not a strategy unless restoration is tested and the backup is isolated from the failure. Ransomware can encrypt backups that remain reachable from the production network. An immutable or offline copy is often needed. Record the isolation method and test it.

Manual workarounds deserve attention. A process that can continue on paper for a day may meet the RTO more cheaply than a technical failover. The BIA should identify such processes and the threshold beyond which they no longer work.

## Plan contents

A continuity plan and a disaster recovery plan should be short enough to use under stress. Each should include an activation checklist, contact list with deputies, roles and decision authority, step-by-step recovery procedures, dependencies, and the location of the records needed to execute the steps.

The recovery procedure should state the expected time for each step and what to do if a step fails. A plan that says "restore from backup" is not useful at 3 a.m. during an outage. Specify which backup, which system, which command or console, and how to verify the restore worked.

Plans must be available when the normal systems are down. A plan stored only on the file server that has failed is inaccessible. Keep an offline copy with the response team and a copy in a separate environment. Control access because the plan contains sensitive details about systems and weaknesses.

## Roles and activation

Activation authority should be clear. An incident commander may activate the continuity plan when defined criteria are met, such as an outage exceeding a time threshold or a site becoming unavailable. The decision is recorded with a time and a name. A plan that can be activated by anyone will be activated inconsistently.

During activation, roles include the continuity coordinator, the recovery lead for each system, a communications lead, a supplier liaison, and a recorder. The continuity coordinator owns the overall process, not every technical step. System owners perform their recovery steps and report completion. Legal and communications handle external statements. See [[07-Roles-and-Responsibilities]] for the general role model.

Deactivation is also a decision. Service must be handed back from the alternate arrangement to normal operation with a recorded verification. Many incidents have a messy tail because nobody decided when the plan was over.

## Testing and exercises

Testing is what makes a plan credible. Different test types build different confidence.

| Test type | What it does | Value |
|---|---|---|
| Checklist review | Reads the plan and checks contacts and steps | Finds stale information cheaply |
| Tabletop exercise | Walks through a scenario with role holders | Finds decision and communication gaps |
| Technical test | Restores a system or fails over in a lab | Proves the procedure works |
| Full simulation | Exercises the whole plan in a controlled window | Highest confidence, highest cost |

A technical restore test is the minimum for a critical system. It should produce a record: date, tester, system, RTO achieved, RPO achieved, and any problems. Compare the achieved values with the objectives. A restore that took twice the RTO means the plan or the objective must change.

Tests often reveal that documentation is wrong. That is a successful test. The failure would be discovering the same problem during a real outage. Record findings and assign owners, and track them like audit findings in [[27-Audit-Findings-and-Corrective-Actions]].

## Dependency mapping

Recovery fails when a dependency is forgotten. A restored application may need a database, a directory service, a certificate, a licence server, a network route, and a supplier API. Map these dependencies and test them in order. The order matters: an application restored before its authentication service is useless.

Dependencies also reveal concentration risk. Ten services depending on one identity provider mean that provider's outage is a common cause of failure. The BIA should identify such shared dependencies and consider a workaround. [[09-Third-Party-Risk]] covers supplier dependencies in more detail.

## Relationship to incident response

Incident response and continuity meet during a major event. Response contains the attack; continuity keeps the service available. Both need a shared timeline and a clear handover. The incident commander should decide when continuity criteria are met, and the continuity coordinator should report service status back to the incident team.

After the event, the two plans should be updated together. If the response needed a network isolation step that broke the failover, both plans change. If the continuity test revealed a monitoring gap, the detection controls change. Treating them as separate documents with separate reviews misses these connections.

## A BIA scoring script

The BIA often needs priorities across many functions. The Python example below ranks fictional functions using locally chosen weights. It is illustrative; the weights are not a universal rule.

```python
# Purpose: rank fictional business functions for continuity planning.
# Prerequisites: Python 3.9+ with standard library only.
# Dependencies: none. Input is a JSON array with 1-5 impact ratings.
# Validation status: NOT_TESTED (illustrative, not executed here).
import json
from pathlib import Path

WEIGHTS = {"financial": 0.3, "legal": 0.3, "safety": 0.2, "customer": 0.2}

def load(path):
    # Record example: {"id": "F-01", "financial": 5, "legal": 2, ...}
    return json.loads(Path(path).read_text(encoding="utf-8"))

def score(function):
    return round(sum(float(function[k]) * w for k, w in WEIGHTS.items()), 2)

if __name__ == "__main__":
    for item in sorted(load("functions.json"), key=score, reverse=True):
        print(f"{item['id']}: {score(item)}")
```

Save a JSON array such as `{"id": "F-01", "financial": 5, "legal": 2, "safety": 1, "customer": 4}` as `functions.json`, then run `python rank_functions.py`. Expected output is one line per function in descending priority. A missing key raises a Python exception so incomplete data is visible. Security considerations: BIA data can reveal which services are critical, so restrict access. Testing method: add two records with known scores and confirm the order. Limitation: the weights are a local governance decision and the numeric output does not replace discussion with function owners.

## A fictional example

Northwind Example Ltd runs an order service and an internal expense tool. The BIA gives the order service an RTO of four hours and an RPO of fifteen minutes. The expense tool gets one day and one day. The company chooses a warm standby for the order service and nightly backups for the expense tool.

A test restore of the order service takes seven hours because a directory dependency was missing. The test is recorded as a failure with an owner. The team adds the directory service to the recovery sequence and retests; the second test achieves three and a half hours. The plan is updated. The RPO is verified by checking that transaction logs are replicated every five minutes. A quarter later, a storage failure triggers the plan. The service returns in under four hours, and only a few minutes of transactions are lost. The prior test made the real recovery possible.

## Common mistakes and limitations

- Writing a plan without a BIA.
- Setting objectives that the budget cannot meet.
- Treating backup existence as proof of recovery.
- Storing the only copy of the plan on a system that may fail.
- Leaving activation authority unclear.
- Never testing dependencies.
- Reviewing the plan only after an incident.
- Confusing a successful test with a guarantee for every failure mode.

Continuity has limits. A plan covers scenarios that were imagined. A novel event may combine failures in ways no test covered. The value is a prepared team that can adapt quickly, not a guarantee of uninterrupted service. Where law or contract sets a recovery duty, the approved plan and test evidence are the response; see [[03-Legal-Regulatory-and-Contractual-Requirements]].

## Backup design for recovery

Backups are the foundation of most recovery plans, but a backup is only useful if it can be restored. Design starts with the RPO. If the organization can lose one day of data, nightly backups may be enough. If it can lose fifteen minutes, backups alone cannot meet the target because the restore of a large volume takes too long; replication or snapshots are needed.

The backup set should include the data, the configuration needed to rebuild the system, and the evidence that the backup succeeded. Many teams back up data but not the configuration of the platform, then discover that rebuilding takes days. Record the backup location, retention, encryption, and access path. Keep at least one copy isolated from the production environment so that an attacker who compromises production cannot reach it.

Restoration should be tested against a real workload, not just a file listing. A backup that restores but produces an unusable database has failed. Include application-level checks in the test: can users log in, does a sample transaction complete, and is data consistent? Record the result. See the CIS Controls v8.1 data recovery guidance through the control catalog for the broader practice.

## People and facilities in continuity

A plan that assumes everyone can work from the usual office is fragile. Continuity must consider staff availability, skills, and facilities. If a site is unavailable, where do people work? If a key engineer is unavailable, who has the skills to restore the system? If suppliers cannot deliver, what can be done locally?

Cross-training addresses the skills problem. At least two people should be able to perform each critical recovery step. This is a form of separation that also improves resilience. The deputy named in the role assignments should be the person who practices the recovery task, not just a name in a document.

Facility plans cover power, network, and physical access at the alternate site. A warm site with no network connectivity is not ready. Test the practical details: badges, internet access, phone lines, and the availability of spare equipment. These unglamorous items cause many failed activations.

## Communication during activation

During a disruption, stakeholders ask for information faster than the team can produce it. Prepare templates in advance: an internal status message, a customer notice, a regulator notification, and a supplier request. Each template should state what is known, what is not known, the current action, and the next update time. Avoid speculation. An honest "we are investigating and will update at 14:00" is better than a confident guess that is later reversed.

Communication duties should be assigned. The communications lead collects verified facts from the recovery leads and issues updates on a schedule. Legal counsel reviews external statements where an obligation may be affected. Technical staff should not post about the incident on public channels unless authorized. A single voice prevents conflicting information.

The obligation register in [[03-Legal-Regulatory-and-Contractual-Requirements]] provides the deadlines. A continuity event may trigger notification duties even when no attack occurred, such as a prolonged outage covered by a contract. Check the register during activation, not after.

## Measuring continuity readiness

Readiness is measured with a small set of measures. Report the percentage of critical functions with an approved BIA, the percentage with a tested recovery procedure, the achieved versus target RTO and RPO for recent tests, the age of the oldest plan review, and the count of open findings from tests. These show both coverage and quality.

A plan that has never been tested should not be reported as ready, even if the document is complete. Use a status such as "documented, untested." Leadership should know the difference. Trends matter: a rising number of overdue tests is a warning even when no incident has occurred.

Review the measures in the same forums as other risk metrics. Continuity competes with other work for budget, and a test that finds a problem can look like a failure. Leadership should reward the discovery, because it is cheaper than a real outage. [[30-Compliance-Dashboards-and-Reporting]] covers reporting design.

## Plan maintenance and change

Continuity plans age faster than policies because the systems they describe change often. Tie plan updates to the change process: when a critical system is replaced or a new dependency is added, the recovery procedure must be reviewed. The change ticket should ask whether the BIA, RTO, RPO, or recovery steps are affected. This makes maintenance part of normal work instead of an annual scramble.

Keep a version history with dates, authors, and reasons. Store the current version where responders can find it and archive older versions for audit. A dated copy is useful after an incident when a reviewer asks what the plan said at the time. Review the plan at least annually even when no change occurred, and record the review decision.

## Exercises and organizational learning

A continuity plan is a hypothesis until it is exercised. A tabletop exercise gathers role holders and walks through a fictional scenario, asking each person what they would do, what record they would create, and whom they would contact. It reveals gaps in authority and communication cheaply. A technical test restores a real system and measures the achieved recovery time and point against the objectives. Both are needed; one tests coordination, the other tests mechanics.

Alternate the scenario each exercise. Repeating the same failure teaches people to answer the known questions. Introduce a twist, such as an unavailable key person, a supplier that cannot respond, or a dependency that was assumed to be available. Record the surprises. A surprise is the most valuable output of an exercise because it points to an assumption that was wrong.

After the exercise, assign findings with owners and dates, exactly as for audit findings in [[27-Audit-Findings-and-Corrective-Actions]]. Track closure. An exercise that produces a list of issues nobody fixes wastes the effort. Report the trend of achieved recovery times across exercises; improvement shows the plan is maturing. Where an objective is repeatedly missed, the honest response is to revise the objective or invest in the strategy, not to report a pass.

## Summary

Continuity keeps essential services running; disaster recovery restores systems and data. A BIA identifies essential functions and derives RTO and RPO from impact. Choose strategies that meet the objectives, write usable plans, assign activation authority, and test with records. Update both plans after incidents and tests.

> [!success]+ Key takeaways
>
> Analyze the business before choosing technology. Set per-service objectives and prove them with restore tests. Map dependencies and test in order. Keep plans available offline. Treat tests that find errors as successful.

## References

- [NIST SP 800-34 Rev. 1, Contingency Planning Guide](https://csrc.nist.gov/pubs/sp/800/34/r1/final) — National Institute of Standards and Technology. Historical guidance published 2010. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA Resilience resources](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [CISA Backup and Recovery guidance](https://www.cisa.gov/news-events/cybersecurity-advisories) — CISA. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [ISO official site](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 during research; edition claims require manual verification. Accessed 2026-11-27.
