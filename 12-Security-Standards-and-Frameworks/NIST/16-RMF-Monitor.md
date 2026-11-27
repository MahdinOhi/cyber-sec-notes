---
title: RMF Monitor
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - rmf
  - monitor
  - continuous-monitoring
  - ongoing-authorization
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/37/r2/final
  - https://csrc.nist.gov/pubs/sp/800/137/final
---

# RMF Monitor

> [!info]+ Key idea
>
> Monitor keeps risk management current after authorization. It tracks control effectiveness, system changes, and new threats. Results feed back into earlier RMF steps and support ongoing authorization.

## Why Monitor closes the loop

An authorization is a decision about a system at a point in time. The system will change. Staff change roles. Software receives updates. New vulnerabilities appear. A control that worked last quarter can drift.

Monitor addresses this reality. It collects information about the system and its controls. It analyses the information for changes that affect risk. It reports to the authorizing official. It triggers reassessment or reauthorization when needed. Without that feedback, the RMF would end at authorization and drift would go unnoticed.

NIST SP 800-137 provides guidance on continuous monitoring. The RMF uses it to support ongoing authorization. Ongoing authorization means that the decision remains valid through monitoring rather than being repeated from scratch each year.

> [!important]+ Monitoring is more than log collection
>
> Log collection is one input. Continuous monitoring also includes control assessments, vulnerability scans, configuration reviews, incident data, and change reviews.

## Monitoring strategy

A monitoring strategy defines what is watched and why. It should include the following.

- Metrics and measures with definitions.
- Frequencies for collection and review.
- Owners for each activity.
- Thresholds that trigger action.
- Reporting paths to leadership.
- Links to the risk assessment.

Metrics should support decisions. A metric that nobody acts on should be removed. Common categories include control status, vulnerability status, configuration drift, incident trends, and POA&M age.

Frequency depends on risk. A high-impact system may need daily review of key indicators. A stable low-impact system may be reviewed monthly. Define the interval in the strategy. A high-frequency stream with no review capacity wastes effort.

## What to monitor

Several information sources support monitoring.

- Control assessment results.
- Configuration management records.
- Vulnerability scans and patch status.
- Incident and alert data.
- Change requests and deployment records.
- POA&M status.
- Common control provider reports.
- Threat intelligence.

Each source has a purpose. Vulnerability scans find technical weaknesses. Change records reveal boundary changes. Incident data shows whether controls work in practice. Threat intelligence shows what adversaries are doing.

Monitor the monitoring. A sensor that stops reporting creates a blind spot. A health check should confirm that expected sources are active.

## Change management

Change is the main reason to revisit risk. A change can affect the boundary, the impact level, the control set, or the residual risk.

Classify changes before acting. A minor change, such as a documentation update, may need no review. A major change, such as adding a new data store, may require recategorization. Define examples in the strategy.

Record the decision. A change review should state what changed, who reviewed it, and what RMF step must be revisited. Keep the record with the system artifacts.

Unplanned changes matter too. An emergency fix can bypass normal review. Require a follow-up review after the emergency ends.

## Ongoing authorization

Ongoing authorization uses monitoring to keep the authorization valid. It does not remove the authorizing official. It changes how the official receives information.

The official receives regular status reports. The reports show control effectiveness, open risks, and changes. If indicators stay within agreed limits, the authorization continues. If a threshold is crossed, the official is asked to make a new decision.

Define thresholds in advance. A threshold might be a critical vulnerability open beyond a set period, a high finding that remains unresolved, or a major boundary change. Clear thresholds prevent debate during an incident. They also make the decision defensible later.

## Diagram

The diagram below shows the monitoring loop.

```mermaid
flowchart TD
  AUTH["Authorization decision"] --> STRAT["Monitoring strategy"]
  STRAT["Monitoring strategy"] --> COL["Collect indicators"]
  COL["Collect indicators"] --> ANAL["Analyse against thresholds"]
  ANAL["Analyse against thresholds"] --> OK["Within limits"]
  ANAL["Analyse against thresholds"] --> BREACH["Threshold crossed"]
  OK["Within limits"] --> REPORT["Status report to official"]
  BREACH["Threshold crossed"] --> REASSESS["Reassess controls"]
  REASSESS["Reassess controls"] --> DEC["New risk decision"]
  DEC["New risk decision"] --> AUTH["Authorization decision"]
  BREACH["Threshold crossed"] --> CHANGE["Change review"]
  CHANGE["Change review"] --> CAT["Recategorize if needed"]
  CHANGE["Change review"] --> SEL["Reselect controls if needed"]
  REPORT["Status report to official"] --> AUTH["Authorization decision"]
```

The diagram shows two possible outcomes. When indicators stay within limits, the authorization continues. When a threshold is crossed, reassessment or change review begins. Both paths return to the authorizing official.

## Practical work: detecting stale monitoring data in Python

The example below checks synthetic control records for stale assessments and unresolved high findings.

### Purpose

The script reports controls that need attention in the next monitoring cycle.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create `monitoring.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path
from datetime import date, datetime

DATA = Path("monitoring.json")
STALE_DAYS = 180

SAMPLE = [
    {"control": "AC-2", "last_assessed": "2026-10-01", "high_open": 0},
    {"control": "AU-6", "last_assessed": "2025-09-01", "high_open": 1},
    {"control": "IR-4", "last_assessed": "2026-01-15", "high_open": 2}
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def review(records, today):
    flags = []
    for rec in records:
        try:
            assessed = datetime.strptime(rec["last_assessed"], "%Y-%m-%d").date()
        except (KeyError, ValueError, TypeError):
            flags.append((rec.get("control", "unknown"), "bad assessment date"))
            continue
        if (today - assessed).days > STALE_DAYS:
            flags.append((rec["control"], "assessment stale"))
        if rec.get("high_open", 0) > 0:
            flags.append((rec["control"], "open high finding"))
    return flags

if __name__ == "__main__":
    issues = review(load(DATA), date(2026, 11, 27))
    for control, reason in issues:
        print(f"{control}: {reason}")
```

### Explanation of the code

The script reads each record and checks the assessment date. A date older than 180 days is stale. Any open high finding is flagged. Bad dates are reported rather than crashing the script.

### Execution

Run `python monitor_check.py`. Replace the sample with `monitoring.json` for lab work.

### Expected output format

Illustrative output, not tested here:

```text
AU-6: assessment stale
AU-6: open high finding
IR-4: open high finding
```

### Error handling and security considerations

The script handles a bad date. It reads local synthetic data. Monitoring records describe weaknesses. Store them in a controlled location.

### Limitations and testing method

The script does not judge whether a control works. It only finds data that needs review. To test it, set all high_open values to zero and confirm those flags disappear. Code validation status: NOT_TESTED in this environment.

## Monitoring strategy in depth

A monitoring strategy is a management document. It connects system activity to risk decisions.

Start with purpose. State that the strategy supports ongoing authorization and risk management. Name the system and the boundary. Name the authorizing official and the reporting cadence.

Define the information streams. For each stream, state what it shows, who collects it, how often, and where it is stored. A stream without a collector will stop.

Define analysis. Collection alone has no value. State who reviews each stream and what questions they ask. A question might be whether a critical vulnerability has exceeded its remediation window.

Define thresholds. A threshold turns information into a decision. Good thresholds are specific and measurable. A poor threshold says that risk should be low. A good threshold says that no critical vulnerability may remain open for more than fifteen days.

Define escalation. A threshold breach must reach someone who can act. Name the role and the time limit. State what information must accompany the escalation.

Define review. The strategy itself needs review. Technology and threats change. A strategy that is never reviewed will describe obsolete sources.

## Metrics design

A useful metric has a clear definition. Write the numerator, the denominator, the period, and the source. A metric such as patch compliance needs to say which systems, which patches, and what time window.

Avoid metrics that can be gamed. Counting closed tickets is easy. A team can close tickets without fixing systems. Pair the count with a technical check.

Use leading and lagging indicators. A lagging indicator shows what happened, such as an incident count. A leading indicator shows risk building, such as a rising number of overdue patches. Leading indicators allow action before harm.

Keep the set small. Ten well-chosen metrics are better than fifty ignored ones. Review the set each year and remove metrics that do not lead to decisions.

State the target for each metric. A metric without a target cannot tell you whether performance is acceptable. Targets should come from risk tolerance in Govern.

Show trends. A single value has little meaning. A six-month trend shows direction. A sudden change deserves investigation.

## Change classification

Changes drive much of monitoring work. Classify them early.

A documentation change may need no RMF action. A configuration change may need a control reassessment. A boundary change may need recategorization. A change in data types may need a new privacy review.

Create a short checklist for change review. Ask whether the change affects the boundary, the information types, the impact levels, the control set, or the authorization terms. If the answer to any question is yes, record the required RMF step.

Emergency changes need a follow-up. An urgent fix may be necessary to restore service. It still needs review after the event. Record the emergency change in the monitoring log and schedule the review.

Unauthorized changes are a finding. A deployment that bypasses change control indicates a process gap. Treat it as a risk item, not only as a technical issue.

## Reporting and governance

Monitoring reports serve several audiences.

The authorizing official needs status against thresholds, significant changes, and open high risks. A short report with clear decisions is best.

The risk executive function needs a cross-system view. It looks for concentrations of risk and repeated weaknesses.

System owners need detailed findings and owners. They act on the items.

Technical teams need raw indicators and evidence locations. They investigate and fix.

Write four short reports rather than one long one. Each audience gets what it needs.

Reports should state what was not observed. A source that failed to report is a gap. A reader should not assume silence means safety.

Keep a decision log. When a threshold is crossed and a decision is made, record it. The log shows why the authorization continued or changed.

## Worked example

A fictional scheduling system has an authorization with two conditions. The first requires closing a logging gap within sixty days. The second requires a restore test before the next quarter.

The monitoring strategy defines five indicators. These are critical vulnerability age, configuration drift count, open high findings, POA&M age, and common control status reports.

Each month, the security lead collects the indicators. Critical vulnerabilities are checked against a fifteen-day threshold. Configuration drift is compared with the approved baseline. Open high findings are reviewed with owners.

In month two, a scan finds a critical vulnerability in a library. The remediation window is fifteen days. On day sixteen, the threshold is crossed. The lead escalates to the authorizing official with the affected asset, the exposure, and the planned fix.

The official reviews the information. Because the service can be patched within two days, the authorization continues with a condition. The condition is recorded in the decision log.

The restore test is completed before the next quarter. Evidence is stored. The condition is closed in the POA&M.

## Operational rhythm

A monitoring program needs regular activity.

- Daily: review critical alerts and sensor health for high-impact systems.
- Weekly: review open high findings.
- Monthly: collect and review indicators.
- Monthly: review the POA&M with owners.
- Quarterly: review thresholds and metrics.
- Annually: review the monitoring strategy.

Measures include the percentage of indicators reported on time, the number of threshold breaches, and the average age of open high findings. A rise in reported breaches can mean better detection rather than worse security. Interpret with care.

## Final perspective

Monitor turns a one-time authorization into a continuing decision. A student should remember three ideas. Information must be analysed. Thresholds must be defined before they are crossed. Reports must reach a person who can decide.

## Common control monitoring

A system can inherit controls from a provider. Monitoring must cover that inheritance.

The provider should publish regular status reports. These reports state whether the common controls operate and whether any changes affect dependent systems. A system owner cannot assume that inheritance means safety.

Dependent systems should confirm that the provider's evidence reaches their package. A control marked inherited but with no evidence is a gap.

Provider incidents need a notification path. A compromise of a shared identity service can affect every system that relies on it. Define the contact and the expected response time.

Review provider changes. A new feature can change the scope of a control. A migration can move data to a new region. These changes may affect privacy and authorization terms.

## Incident data as monitoring input

Incidents provide the most direct evidence of control behaviour. A control that failed during an incident needs attention. A control that worked is also useful evidence.

Feed incident findings into the risk assessment. A repeated incident type suggests a weak control or an unaddressed threat. A near miss can reveal a gap before harm occurs.

Review incidents with the system owner and the authorizing official when severity is high. An incident can cross a monitoring threshold and require a new decision.

Avoid blame in incident review. The goal is to learn. A team that fears blame will not report near misses. Governance sets the reporting culture.

## Threat intelligence integration

Threat intelligence describes adversary behaviour and emerging risks. It helps monitoring stay relevant.

Use intelligence to adjust priorities. A new exploited vulnerability in a product you use deserves immediate attention. A campaign targeting your sector may justify a temporary increase in monitoring.

Do not treat intelligence as a list of absolute facts. Reports vary in quality. Record the source and the confidence. Corroborate important claims.

Translate intelligence into action. A report that leads to no change in monitoring or controls has not helped. Record the decision.

## Automation and tooling

Automation helps collect indicators and detect thresholds. It also introduces risk.

Automated collection should be logged. A reviewer must know where a value came from. A number with no source is not evidence.

Automated alerts need tuning. A tool that alerts on every minor change will be ignored. Thresholds should reflect risk tolerance.

Automation should not make decisions that require authority. A tool can flag a threshold breach. A person must decide whether to change authorization.

Validate the tool itself. A monitoring platform can be compromised or misconfigured. Include it in the system inventory and assess its controls.

## System retirement

Monitoring ends when a system is retired. Retirement needs its own review.

Confirm that data is preserved or destroyed according to policy. Confirm that credentials are revoked. Confirm that the system is removed from the inventory. Confirm that the authorizing official closes the authorization.

Archive the records. A retired system may still be referenced in an audit or investigation. Keep the plan, assessment report, and decision record in an archive with a retention rule.

Common controls may still apply to shared infrastructure. Coordinate with providers before retiring a system that contributes to a common control.

## Configuration drift

Drift is movement away from an approved baseline. It happens through normal work as often as through error. An engineer adds a package to solve a problem. A service is changed during an outage. A new tool is installed for a project.

Drift matters because the baseline was assessed. A system that drifts may no longer match the system security plan. Controls described in the plan may no longer operate.

Detect drift by comparing the current state with the approved configuration. Automated tools make this practical. A scheduled comparison produces a list of differences.

Classify each difference. Some are harmless, such as a new log file. Some are significant, such as an open port or a disabled control. Define classification rules in the monitoring strategy.

Remediate or approve. A difference that is acceptable should be recorded as a baseline change. A difference that is not acceptable should be corrected. Both need an owner.

Track drift trends. Repeated drift in one area may indicate a process problem. A team that cannot keep a baseline stable needs a better change process.

## Vulnerability management connection

Vulnerability management supplies a key monitoring stream. It covers discovery, assessment, remediation, and verification.

Discovery finds vulnerabilities through scanning, vendor advisories, and threat intelligence. A scanner sees known issues. It does not find every weakness.

Assessment estimates risk. A critical vulnerability on an internet-facing system is different from the same issue on an isolated test host. Use asset criticality from Identify.

Remediation applies a fix. A patch, a configuration change, or a compensating control can reduce risk. Record the chosen treatment.

Verification confirms the fix. A rescan or a configuration check provides evidence. A ticket closed without verification is not proof.

Set remediation windows by severity. Define them in policy. Measure compliance with the windows. An exception needs approval and a risk record.

## Evidence and records

Monitoring produces records that support later assessment.

Keep indicator values with dates and sources. A trend line is more useful than a single snapshot.

Keep threshold decisions. When a threshold was crossed, record what was decided and by whom.

Keep change reviews. A change review that records the RMF step to revisit helps the next assessment.

Keep provider reports. A common control provider's status reports are part of the system's evidence.

Organize records by control and by date. An assessor should be able to find the history of a control quickly.

## Assigned responsibilities

Monitoring fails when ownership is vague. Assign responsibilities explicitly.

The system owner ensures that monitoring occurs and that findings are addressed. The security team collects and analyses indicators. Control owners act on findings in their area. The authorizing official receives reports and makes decisions when thresholds are crossed. The risk executive function aggregates information across systems.

Record these assignments in the monitoring strategy. Review them after staff changes. An activity with no owner should be removed or assigned.

## Common mistakes and misconceptions

- Equating monitoring with log collection.
- Collecting metrics that nobody uses.
- Setting thresholds after an incident.
- Ignoring emergency changes.
- Treating ongoing authorization as no authorization.
- Allowing common control reports to go unread.

## Links to later notes

The publication is described in [[28-SP-800-137-Continuous-Monitoring]]. The preceding step is [[15-RMF-Assess-and-Authorize]]. Control assessment methods appear in [[19-SP-800-53A-Assessments]].

## Relationship to the Cybersecurity Framework

Monitoring supports several framework functions. Detect depends on monitoring data. Respond uses alerts and incident records. Recover uses status information during restoration. Govern uses trend reports for oversight. Identify uses changes to update inventory and risk.

A framework profile can be refreshed using monitoring evidence. A Current Profile rating should not be based on memory when current records exist. This connection keeps the framework and the RMF aligned.

## Final perspective

The monitoring step is the bridge between a decision and reality. A system changes constantly. Without monitoring, the authorization describes a system that no longer exists. With monitoring, the organization knows when to continue, when to fix, and when to decide again.

## Closing perspective

Authorization describes a system at a moment. Monitoring keeps the description true. Indicators need owners, thresholds need prior agreement, and reports need to reach a person who can decide. An organization that treats monitoring as log collection will miss drift. An organization that analyses and acts will know when to continue and when to decide again.

## Study note on thresholds

A threshold is a commitment made in advance. It says what will happen when a condition is reached. Without a threshold, every abnormal result becomes a debate. Write thresholds in measurable terms. A critical vulnerability open beyond fifteen days is measurable. Risk is too high is not. Set the time window to match the system. A fast-changing service needs shorter windows than a stable internal tool. Include the response in the threshold definition. State who is notified and what decision is required. A threshold that produces an alert but no decision has no value. Review thresholds after an incident. If the incident was visible in the indicators but no action followed, the threshold or the escalation path was wrong. Change it and record the reason.

## Self-check questions

1. Which publication provides continuous monitoring guidance?
2. What is ongoing authorization?
3. Why should thresholds be defined in advance?
4. How do emergency changes affect monitoring?
5. What does a stale assessment indicate?

## References

- [NIST SP 800-137](https://csrc.nist.gov/pubs/sp/800/137/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST. Accessed 2026-11-27.
