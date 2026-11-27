---
title: CSF Recover Function
module: Security Standards and Frameworks
category: NIST
difficulty: beginner
tags:
  - nist
  - cybersecurity-framework
  - recover
  - resilience
  - backup
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://doi.org/10.6028/NIST.CSWP.29
---

# CSF Recover Function

> [!info]+ Key idea
>
> Recover restores services and data after an incident. In CSF 2.0 it contains Incident Recovery Plan Execution and Incident Recovery Communication. Recovery is a planned process, not an improvised return to service.

## What Recover does

Respond limits harm. Recover returns the organization to a working state. The two functions overlap in time. A team may begin restoring one service while still investigating another.

Recover answers two questions. How do we restore systems and data safely? How do we keep stakeholders informed during restoration?

The function has two categories in version 2.0. Incident Recovery Plan Execution covers the restoration work. Incident Recovery Communication covers the information flow. A good recovery plan includes both technical steps and communication steps. Recovery also differs from backup. A backup is a copy of data. Recovery is the verified return of a service that the business can rely on.

> [!important]+ Recovery is a business process
>
> The order in which services return is a business decision. It depends on mission priorities, not on which system is easiest to rebuild.

## Categories in Recover

| Code | Category | Purpose in plain language |
|---|---|---|
| RC.RP | Incident Recovery Plan Execution | Restore affected systems, data, and services using an approved plan |
| RC.RC | Incident Recovery Communication | Inform stakeholders during recovery and coordinate decisions |

Version 1.1 used Recovery Planning and Improvements. Version 2.0 renames and restructures these ideas. Use the current identifiers in new profiles.

## Incident Recovery Plan Execution

Execution begins when an authorized person decides that restoration can start. That decision depends on containment. A system that is still under attacker control should not be returned to service.

A recovery plan should contain several elements.

- A list of services with recovery priorities.
- Dependencies between services.
- Recovery time and recovery point objectives.
- Named owners for each restoration step.
- Procedures for rebuilding or restoring systems.
- Validation checks before a service returns.
- Criteria for declaring recovery complete.

Priorities come from Govern and Identify. A service that supports safety or revenue returns first. A reporting tool may return later. Write the order down. During an incident, people should not debate priority from memory.

Dependencies matter. Identity services often come before applications. Databases come before dependent APIs. A plan that restores systems in the wrong order wastes time.

Validation prevents a false recovery. A service is not restored because a process started. It is restored when it works correctly, with expected data and monitored controls. Define validation checks in advance.

Improvement belongs here as well. After a restoration, the team records what worked and what failed. A plan that was never tested is a hypothesis.

## Incident Recovery Communication

Communication during recovery keeps expectations realistic. Stakeholders need to know which services are back, which remain unavailable, and when the next update will arrive.

The communication plan should name the following.

- Who approves a service return announcement.
- Who informs internal teams.
- Who contacts customers and partners.
- How status is recorded and published.
- What to do when a restored service fails again.

A service can be restored and then fail. The communication plan should allow for a rollback message. An organization that declares victory too early loses trust when the service fails again.

Communication also supports coordination. A team restoring a database needs to know that another team is ready to restart the application. Status messages between teams are part of the recovery control.

## Framework architecture diagram

The diagram below shows recovery as a controlled process with decision points.

```mermaid
flowchart TD
  ST["Stabilized incident from Respond"] --> AUTH["Authorization to begin recovery"]
  AUTH["Authorization to begin recovery"] --> PLAN["Execute approved recovery plan"]
  PLAN["Execute approved recovery plan"] --> ORDER["Restore services in priority order"]
  ORDER["Restore services in priority order"] --> DEP["Check dependencies"]
  DEP["Check dependencies"] --> VAL["Validate restored service"]
  VAL["Validate restored service"] --> OK["Accept into service"]
  VAL["Validate restored service"] --> FAIL["Return to containment"]
  FAIL["Return to containment"] --> PLAN["Execute approved recovery plan"]
  OK["Accept into service"] --> COM["RC.RC Recovery communication"]
  COM["RC.RC Recovery communication"] --> STAKE["Stakeholders and customers"]
  OK["Accept into service"] --> LESS["Post-recovery review"]
  LESS["Post-recovery review"] --> PLAN["Execute approved recovery plan"]
```

Read the diagram from top to bottom. Recovery starts only after stabilization and authorization. Services return in priority order. Dependencies are checked. A restored service is validated. If validation fails, the service returns to containment. Successful restoration is communicated. Lessons update the plan.

## Practical work: validating a restore record in Python

The example below checks synthetic restore records for missing validation and evidence.

### Purpose

The script demonstrates a control check. It reports restore tasks that lack a validation result.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `restore_records.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("restore_records.json")

SAMPLE = [
    {"service": "identity", "priority": 1, "restored": True, "validated": True, "evidence": "test-01.log"},
    {"service": "portal", "priority": 2, "restored": True, "validated": False, "evidence": None},
    {"service": "reporting", "priority": 3, "restored": False, "validated": False, "evidence": None}
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def check(records):
    issues = []
    for item in records:
        if item.get("restored") and not item.get("validated"):
            issues.append((item.get("service", "unknown"), "restored without validation"))
        if item.get("validated") and not item.get("evidence"):
            issues.append((item.get("service", "unknown"), "validation without evidence"))
    return issues

if __name__ == "__main__":
    problems = check(load(DATA))
    if not problems:
        print("Restore records are complete")
    else:
        print("Recovery review required:")
        for service, reason in problems:
            print(f"- {service}: {reason}")
```

### Explanation of the code

The `check` function applies two rules. A restored service must be validated. A validated service must have evidence. The script does not judge whether validation was adequate.

### Execution

Run `python restore_check.py`. Replace the sample with a JSON file for a lab exercise.

### Expected output format

Illustrative output, not tested here:

```text
Recovery review required:
- portal: restored without validation
```

### Error handling and security considerations

The script assumes expected fields. Add validation for real use. It reads local synthetic data only. Do not store real incident evidence paths in a public exercise file.

### Limitations and testing method

The script cannot check that a backup was clean before restoration. It cannot confirm that a service works. To test it, add a validated service with no evidence and confirm the flag. Code validation status: NOT_TESTED in this environment.

## Deep theory: recovery objectives

Recovery time objective, shortened to RTO, states how quickly a service must return. Recovery point objective, shortened to RPO, states how much recent data may be lost. Both come from business impact analysis in Govern and Identify.

RTO and RPO drive design. A short RTO needs redundant systems or a warm standby. A short RPO needs frequent backups or continuous replication. A long RTO and RPO allow cheaper designs. The mistake is setting ambitious objectives without funding the architecture that can meet them.

A plan should state current measured capability beside each objective. A service with an RTO of four hours and a measured restore time of two days has a gap. The gap belongs in the risk register. An honest gap is more useful than an optimistic plan.

Testing provides the measurement. A restore test should use a realistic data set and a documented procedure. It should include the people who would perform the real work. A test run by one expert does not show that the team can do it under pressure.

## Recovery planning in depth

A recovery plan is a document that people can follow under stress. It is not a goal statement. The difference shows up during an incident.

Begin with scope. State which services the plan covers and which are out of scope. A plan that claims to cover everything usually covers nothing well. Link each service to its owner and its business function.

Write procedures at the level of action. A step such as "restore the database" is too vague. A useful step names the backup set, the location, the account used, the command or console path, and the expected result. It also says what to do if the step fails.

Include decision points. A recovery procedure sometimes reaches a branch. The backup may be unavailable. The restored data may fail a consistency check. The plan should say who decides what happens next.

Keep contact information current. A plan with retired phone numbers is worse than no plan. Review contacts monthly. Store the plan where people can reach it when the normal collaboration system is unavailable.

Exercise the plan. A tabletop exercise reads through the steps and asks participants what they would do. A technical exercise performs actual restoration in a lab. Both are valuable. The tabletop finds unclear decisions. The technical exercise finds broken commands and missing access.

Maintain version history. After an incident or exercise, update the plan. Record the change and the reason. A plan that changes without history makes it hard to understand why a step exists.

## Backup architecture in depth

Recovery depends on backups. A backup strategy has several design choices.

Frequency determines RPO. A nightly backup can lose up to a day of work. An hourly backup reduces that window. Continuous replication reduces it further. Each option costs more.

Location determines resilience. A backup on the same storage array as production is lost with the array. A copy in another building or region survives a local failure. A copy that is logically isolated survives an attacker who has administrative access to production.

Immutability prevents deletion. Some storage systems allow a backup to be locked for a period. Even an administrator with credentials cannot delete it during the lock period. This control matters in ransomware incidents.

Access separation matters as much as storage. Backup credentials should not be the same credentials used for daily administration. An attacker who steals a daily account should not reach the backup store.

Integrity checking catches silent corruption. A backup can complete successfully and still contain unusable data. Checksums and periodic test restores provide confidence.

Retention balances recovery needs against storage cost and policy. A short retention window limits the ability to recover from a slow attack that went undetected for weeks. A long window increases cost and may conflict with data rules.

Encryption protects backups at rest and in transit. Key management must survive the incident. A backup encrypted with a key that exists only on the failed system cannot be restored.

## Validation and acceptance

A service returns to production only after validation. Validation has several layers.

Technical validation checks that the service starts and responds. A health endpoint or a test transaction is useful. A process that is running is not sufficient.

Data validation checks that the restored data is complete and consistent. Compare record counts, checksums, or application-level invariants. A database that starts with missing recent transactions is a partial recovery.

Security validation checks that controls are active. Confirm logging, access control, and monitoring on the restored system. A restored service with logging disabled is a new risk.

Business validation confirms that the service meets the need. A system owner should accept the restoration. Acceptance is a decision, not a technical check.

Record each validation result with a time and an owner. These records support later assessment. They also help the team learn which checks are meaningful.

A failed validation should trigger a defined action. The service remains in containment. The team investigates. The incident record is updated. Rushing a failed service into production creates a second incident.

## Operational considerations

A recovery program needs an operating rhythm.

- Review objectives and measured capability each quarter.
- Test at least one critical restore each quarter.
- Test the full plan once a year.
- Review contacts monthly.
- Update the plan after every incident.
- Track open recovery gaps in the risk register.

Measures include the percentage of critical services with a current restore test, the gap between measured restore time and RTO, and the number of plans reviewed on schedule. Each measure should have a target and an owner.

A common failure is testing only the easy system. A small internal tool restores quickly. A complex database with dependencies does not. Test the difficult services because they determine real capability.

## Final perspective

Recover turns planning into resilience. A student should remember three habits. Set objectives from business impact. Test restoration with realistic conditions. Communicate clearly during the process. These habits make recovery predictable when everything else is not. Recovery also closes the framework loop. Lessons from restoration change governance, improve asset records, and strengthen protection. A team that treats recovery as a separate activity loses that learning.

## Communication during recovery

Recovery communication serves three purposes. It tells stakeholders what is working. It coordinates teams that depend on each other. It records decisions that may be reviewed later.

Internal status updates should be short and structured. State the services restored, the services pending, the current blocker, and the next update time. Avoid technical detail that leaders do not need. Keep a separate technical channel for engineers.

External messages need approval. Customers and partners may be waiting for service. A message that says a service is restored when it is only partially working causes damage. Use precise language such as "core functions are available and a final validation is pending".

When a restored service fails again, communicate quickly. A rollback message should explain what happened and when the next attempt will occur. Silence is worse than bad news.

Records of communication matter. Keep copies of status updates with timestamps. After the incident, these records show what stakeholders knew at each point. They also reveal whether the communication rhythm worked.

## Dependencies and sequencing

Systems depend on one another. A sequencing error can extend an incident by hours. Build a dependency map before the incident.

Start with identity. Most applications need authentication. If identity is unavailable, users cannot reach the service even if the application is running. Identity itself may depend on a database and a network service.

Next come data stores. An application restored before its database will fail. A database restored before the storage layer is ready will fail. Map these relationships.

Then come supporting services. DNS, time synchronization, logging, and monitoring are often overlooked. A restored application with no time synchronization can produce incorrect timestamps. A restored service with no logging cannot be monitored.

Finally come business applications. Restore them in priority order. High priority services return first. Lower priority services can wait.

The map should also note shared dependencies. Two services that appear independent may use the same key store. A failure in that store affects both.

## Testing program design

A testing program has several levels.

Component tests check one restore. A database administrator restores a backup into a lab and validates the data. These tests happen often and are cheap.

Service tests check a full service. The team restores data, starts the application, and runs a validation transaction. These tests are less frequent and more realistic.

Plan exercises check coordination. Participants follow the written plan and make decisions. A facilitator introduces problems such as an unavailable contact or a failed restore.

Full exercises simulate an incident across teams. They are expensive but reveal problems that smaller tests miss.

Each level finds different defects. A program that only runs component tests will not know whether the plan works. A program that only runs full exercises will not find routine restore failures.

Record results consistently. Note the date, scope, participants, steps that failed, and actions taken. Track actions to closure. An exercise that produces no tracked changes is a missed opportunity.

## Metrics and assurance

Recovery measures should connect to objectives. Useful measures include the following.

- Measured restore time for each critical service.
- Measured data loss in a restore test.
- Percentage of critical services tested within the last quarter.
- Number of plan steps that failed during testing.
- Age of open recovery improvement items.
- Percentage of restored services that passed validation on the first attempt.

Compare measured restore time with RTO. Compare measured data loss with RPO. A gap is a risk that should be accepted or reduced. Record the acceptance authority.

Assurance also examines the quality of evidence. A restore test with no record is not useful evidence. A record with no owner or date is weak. Assessors look for consistency over time.

Do not use the number of tests as the only measure. A team can run many easy tests and avoid the difficult services. Track which services were tested, not just how many tests occurred.

## Common failures in recovery

Several patterns appear again and again.

The first pattern is the untested plan. The document is complete and confident. The first exercise reveals missing access, wrong commands, and unclear decisions. The remedy is regular testing.

The second pattern is shared fate. Production and backup use the same credentials, the same storage, or the same region. A single failure removes both. The remedy is isolation and separation.

The third pattern is incomplete validation. A service starts but data is missing. Users discover the gap later. The remedy is data-level checks before acceptance.

The fourth pattern is an unclear authority. Nobody is sure who may declare recovery complete. The service stays down longer than necessary. The remedy is a named decision maker in the plan.

The fifth pattern is stale documentation. Contact lists, commands, and locations change. The plan does not. The remedy is a review cycle and a version history.

The sixth pattern is a forgotten dependency. Identity, DNS, time, or logging is restored last. The application cannot work properly. The remedy is a dependency map.

## Worked example

A fictional organization experiences a ransomware event. Respond contains the spread. Recovery begins after leadership authorizes restoration.

The plan lists identity first, then the customer portal, then internal reporting. Identity is rebuilt from a trusted image. Its restore is validated by a test login and a group membership check. The portal follows. Its database is restored from a backup taken before the incident. A validation query confirms record counts.

Internal reporting returns last. During the work, the communications lead issues two updates. The first says identity and portal are restored and reporting is pending. The second confirms all services are back.

The review finds that the portal restore took longer than expected because credentials were stored in the runbook. The team moves credentials to a managed vault and adds a step to verify access before restoration. The plan is updated.

## Common mistakes and misconceptions

- Returning a service before containment is complete.
- Restoring systems in technical order rather than business order.
- Treating a running process as a restored service.
- Skipping validation because the incident is urgent.
- Ignoring communication during recovery.
- Never testing a recovery plan.

## Links to later notes

Response continues in [[08-CSF-Respond-Function]]. Continuity concepts appear in [[10-Business-Continuity-and-Disaster-Recovery]]. Control selection for resilience appears in [[17-SP-800-53-Control-Families]].

## Evidence that supports Recover

Assessors expect recovery plans, objective statements, test records, validation results, communication logs, and post-incident reviews. A plan alone is design evidence. Test records and validation results are operating evidence. Both are needed.

A strong evidence set shows a timeline of improvement. A test from last year found a broken command. The change record shows the fix. A later test shows the step passed. This chain demonstrates that the program learns.

## Relationship to the other functions

Recover receives a stabilized situation from Respond. It depends on asset information from Identify to know what to restore and why. It depends on protection from Protect so that restored systems are not immediately exposed. It depends on monitoring from Detect to confirm that restored services behave normally.

The relationship is circular. Recovery findings feed Improvement in Identify and Oversight in Govern. That is why the framework is drawn as a set of interacting functions rather than a one-way pipeline. A student who memorises the functions as a straight line will miss this feedback.

## Closing perspective

Recovery is the test of earlier planning. Assets, backups, dependencies, and communication all have to be right at the same time. A plan that exists only on paper will fail at the first missing credential or unclear decision. Test the difficult services, not the easy ones. Measure what happened against the objectives. Then change the plan so the next restoration is faster and safer.

## Self-check questions

1. Name the two categories in the Recover function.
2. Who sets recovery priorities?
3. What is the difference between RTO and RPO?
4. Why must a restored service be validated?
5. Why is communication part of recovery?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 document, CSWP 29](https://doi.org/10.6028/NIST.CSWP.29) — NIST. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Profiles](https://www.nist.gov/cyberframework/profiles) — NIST. Accessed 2026-11-27.
