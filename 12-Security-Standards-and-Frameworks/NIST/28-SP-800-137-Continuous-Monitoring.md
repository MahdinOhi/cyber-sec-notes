---
title: NIST SP 800-137 Continuous Monitoring
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - sp-800-137
  - continuous-monitoring
  - iscm
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/137/final
---

# NIST SP 800-137 Continuous Monitoring

> [!info]+ Key idea
>
> NIST SP 800-137 defines Information Security Continuous Monitoring, a program that collects and analyzes security-related data to maintain an accurate view of risk over time. It turns a point-in-time authorization into an ongoing process.

> [!important]+ Verified publication status
>
> The current final publication is SP 800-137, published September 2011. No revision was listed on NIST CSRC accessed 2026-11-27. CSRC lists a related part, SP 800-137A. The publication remains the current final version despite its age.

## Introduction

A security assessment is a snapshot. It describes the state of a system at a particular time. Systems change constantly. New patches are applied, users join and leave, configurations drift, and threats evolve. A snapshot decays.

Information Security Continuous Monitoring, commonly shortened to ISCM, addresses that decay. It is the process of maintaining ongoing awareness of information security, vulnerabilities, and threats to support organizational risk management decisions.

SP 800-137, titled *Information Security Continuous Monitoring (ISCM) for Federal Information Systems and Organizations*, was published in September 2011. Its purpose is to assist organizations in developing a strategy and implementing a program that provides visibility into assets, threats, vulnerabilities, and control effectiveness.

The publication gives ongoing assurance that implemented controls remain aligned with organizational risk tolerance. It also provides the information needed to respond when controls become inadequate.

This note explains the ISCM concepts and process. A concrete monitoring plan for a fictional organization is provided in [[37-Continuous-Monitoring-Plan]]. The RMF Monitor step is described in [[16-RMF-Monitor]] and [[21-SP-800-37-RMF]].

## Why continuous monitoring matters

Authorization based on a single assessment creates a false sense of safety. A system can be authorized in January and materially changed by March. Without monitoring, the authorizing official does not know that the basis of the decision has changed.

Continuous monitoring solves four problems. It detects control failure between formal reviews. It identifies configuration drift before an incident. It supplies evidence for recurring authorization decisions. It gives managers trend data that supports investment decisions.

Monitoring also reduces cost. A small amount of automated collection performed regularly is cheaper than a large manual review performed rarely.

> [!note]+ Monitoring is not the same as logging
>
> Logging records events. Monitoring analyzes events against defined expectations and triggers action. Collecting logs without review does not provide assurance.

## The ISCM process

The publication describes a cycle of strategy development, implementation, analysis, and response.

```mermaid
flowchart TD
  A["Develop ISCM strategy"] --> B["Define metrics and frequency"]
  B --> C["Deploy collection capabilities"]
  C --> D["Collect and aggregate data"]
  D --> E["Analyze against thresholds"]
  E --> F["Report to decision makers"]
  F --> G["Respond and remediate"]
  G --> H["Update strategy"]
  H --> A
```

The diagram shows that response leads back to strategy. When monitoring reveals a repeated problem, the organization should change its monitoring approach or its controls. A program that only reports and never adapts is incomplete.

### Developing the strategy

Strategy development establishes what will be monitored, why, and how often. It begins with organizational risk tolerance and the objectives of the security program.

The strategy defines the metrics, data sources, collection methods, analysis methods, reporting format, and decision thresholds. It assigns owners. It also defines how results flow to authorizing officials.

A key design decision is scope. Monitoring everything is impossible. The organization prioritizes assets, controls, and metrics that matter most to risk decisions.

### Implementing the program

Implementation deploys the tools and procedures that collect data. Sources may include vulnerability scanners, configuration management databases, endpoint agents, log platforms, identity systems, and ticketing systems.

Automation is important. Manual collection is slow and error prone. Automated collection produces consistent data at defined intervals. Automation must be maintained. A collector that silently fails creates false assurance.

### Analyzing and reporting

Analysis compares collected data against thresholds. A threshold is a defined value that triggers attention. For example, a system may require that critical patches be applied within fourteen days. A metric reports the number of days since detection.

Reporting should be tailored to the audience. Executives need trends and exceptions. System owners need detailed findings. Assessors need evidence records.

Reports should show both current status and trend. A single value rarely tells whether a program is improving.

### Responding

Monitoring must lead to action. A threshold breach should create a ticket, an alert, or an escalation. The response may be remediation, risk acceptance, or a change to the control.

Response also includes verifying that remediation worked. Closing the loop requires retesting or a follow-up metric check.

## Metrics tiers

SP 800-137 discusses metrics at three levels. Aligning metrics with the right level prevents confusion.

| Tier | Audience | Example metric |
|---|---|---|
| Strategic | Senior leadership | Percentage of systems with current authorization |
| Mission and business process | Process owners | Number of critical services with unresolved high findings |
| System | System owners and operations | Percentage of hosts with current patches |

Strategic metrics summarize the posture of the enterprise. They support policy and investment decisions. Mission metrics connect security to service delivery. System metrics drive day-to-day remediation.

The same metric can be useful at more than one tier if it is aggregated correctly. An organization should define aggregation rules before reporting. Adding percentages across systems without weighting can mislead.

## Metrics design

Good metrics are specific, measurable, repeatable, and tied to a decision. The following table shows synthetic examples.

| Metric | Definition | Frequency | Threshold |
|---|---|---|---|
| Patch age | Days since a critical patch was published on an affected host | Daily | More than 14 days |
| Account review | Percentage of privileged accounts reviewed in the current quarter | Monthly | Below 100 percent |
| Log coverage | Percentage of in-scope systems sending logs to the central platform | Daily | Below 95 percent |
| Finding closure | Percentage of high findings closed within the target window | Weekly | Below 90 percent |
| Backup test | Percentage of critical systems with a successful restore test in 90 days | Monthly | Below 100 percent |

Each metric has an owner and a data source. A metric without an owner will not be acted upon. A metric without a defined source cannot be reproduced.

> [!warning]+ Avoid vanity metrics
>
> A metric that always shows green provides no value. Choose metrics that can fail and that trigger a real decision.

## Python metrics aggregation example

The script below aggregates synthetic system metrics into a coverage percentage and flags threshold breaches.

Purpose: demonstrate consistent aggregation of monitoring data.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `iscm_metrics.py`.

```python
# iscm_metrics.py
# Illustrative ISCM metric aggregation. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import Dict, List

@dataclass
class SystemMetric:
    system: str
    sending_logs: bool
    patch_age_days: int

def coverage(metrics: List[SystemMetric]) -> float:
    """Return the percentage of systems sending logs."""
    if not metrics:
        raise ValueError("No metrics supplied")
    sending = sum(1 for m in metrics if m.sending_logs)
    return round(100 * sending / len(metrics), 1)

def breaches(metrics: List[SystemMetric], max_patch_age: int = 14) -> List[str]:
    """Return names of systems outside the patch threshold."""
    return [m.system for m in metrics if m.patch_age_days > max_patch_age]

if __name__ == "__main__":
    sample = [
        SystemMetric("web-01", True, 5),
        SystemMetric("web-02", True, 21),
        SystemMetric("db-01", False, 3),
        SystemMetric("file-01", True, 9),
    ]
    print("Log coverage percent:", coverage(sample))
    print("Patch breaches:", breaches(sample))
```

Explanation:

- `SystemMetric` records one system's log status and patch age.
- `coverage` computes a percentage. It raises an error for an empty list, which prevents division by zero.
- `breaches` returns systems exceeding the defined patch threshold. The default is fourteen days for this fictional organization.
- The sample produces a coverage percentage below one hundred and one patch breach.

Execution: `python iscm_metrics.py`.

Expected output format: a coverage line followed by a list of system names. The output is illustrative and was not executed.

Error handling: empty input raises `ValueError`. Negative patch ages should be rejected in a production version.

Security considerations: the script uses in-memory synthetic values and contacts no systems.

Limitations: the script does not weight systems by importance. A critical system and a test system count equally.

Testing method: test an empty list, a list with all systems compliant, and a list with several breaches.

## Common mistakes

The first mistake is collecting data without analyzing it. Dashboards that no one reviews do not reduce risk.

The second mistake is ignoring ownership. A metric with no owner will not be remediated when it fails.

The third mistake is setting thresholds too loosely. A threshold that is never crossed is not useful.

The fourth mistake is assuming that automated collection is always correct. Collectors fail. They should be monitored themselves.

The fifth mistake is treating monitoring as separate from authorization. Monitoring results should feed the authorization decision directly.

## Advanced considerations

### Near real-time risk management

SP 800-37 Revision 2 promotes near real-time risk management. Continuous monitoring supplies the data that makes it possible. The organization defines triggers that require a new authorization review.

### Automation and integration

Modern programs integrate scanners, configuration databases, identity platforms, and ticketing systems. Integration reduces manual work but increases the importance of data quality. A field that changes meaning between two systems can corrupt trend data.

### Reporting to authorizing officials

An authorizing official needs concise evidence that the system remains within acceptable risk. A monitoring report should state current status, trend, exceptions, and the actions taken. It should avoid raw tool output without interpretation.

### Privacy considerations

Monitoring can collect personal data. Access to monitoring data should be restricted, retention periods should be defined, and collection should be limited to what is needed.

## Designing a monitoring strategy

A monitoring strategy begins with decisions, not data. Ask what the organization must decide and then identify the information needed for those decisions.

The authorizing official needs to know whether the system remains within acceptable risk. That requires evidence about control effectiveness and significant changes. The system owner needs to know what to fix. That requires detailed findings with owners. Leadership needs to know whether the program is improving. That requires trends.

Once decisions are clear, select metrics that can change. A metric that never changes cannot inform a decision. Avoid metrics that merely count activity, such as the number of reports produced.

Define each metric before collection starts. Record its name, purpose, formula, data source, owner, frequency, threshold, and escalation path. A metric without a formula will be calculated differently by different people.

Define the reporting audience. A metric useful to an operations team may be too detailed for leadership. Aggregation rules should be documented so that numbers mean the same thing at each level.

Review the strategy when systems change. A new cloud service may introduce evidence sources that the strategy does not cover. An old metric may no longer matter. Retiring a metric is as important as adding one.

## Data sources and collector health

Monitoring depends on collectors. A collector is any process that obtains data from a source. It may be an agent, an API call, a database query, or a scheduled export.

Collectors fail. Credentials expire. APIs change. Disk fills. A failed collector that reports nothing is dangerous because the absence of data can be mistaken for good news.

Every collector should emit a health record. The record states whether the last run succeeded, when it ran, and how many records it produced. A metric calculated from stale data should be marked invalid.

Sources should be ranked by reliability. Directly exported configuration data is usually stronger than a manual status report. Interview-based status is useful but should be corroborated.

Access to monitoring data should be controlled. Logs and configuration records can contain personal data or sensitive internal detail. Retention periods should be defined.

Automation reduces effort but increases the need for maintenance. Assign an owner to each collector. Review collector health daily.

## From metric to decision

A metric produces a value. A threshold turns the value into a signal. A decision rule turns the signal into action.

Define thresholds deliberately. A threshold that is too tight creates noise. A threshold that is too loose never fires. Use historical data and risk appetite to choose a value.

Define a warning band. A warning tells an owner to pay attention before a breach occurs. A breach requires action and escalation.

Define escalation. A breach should create a ticket. A persistent breach should reach leadership. A breach involving a critical control may require immediate risk review.

Record the action taken. A monitoring record that shows a breach but no response creates audit questions. The record should show who acted, when, and what changed.

Verify the fix. A metric should return to an acceptable range after remediation. If it does not, the remediation did not work.

Trends matter as much as current values. A metric that is slowly worsening may deserve attention before it crosses a threshold.

## Questions a reviewer is likely to ask

A reviewer examining a continuous monitoring program will ask the following questions.

Which decisions does the program support? The answer should name real decisions.

How are metrics defined and approved? The answer should show written definitions.

How does the program detect collector failure? The answer should describe health records and alerts.

What happens when a threshold is crossed? The answer should name an owner and an escalation path.

How are breaches verified as closed? The answer should reference retest evidence.

How does monitoring feed the authorization decision? The answer should show a report delivered to the authorizing official.

A program that answers these questions is operating. One that only produces dashboards is collecting data without managing risk.

## Building and operating a metrics program

A program becomes real when the metrics are operated on a schedule. The following sequence is synthetic but realistic.

### Establish the baseline

Before setting thresholds, collect data for several weeks. A threshold chosen without a baseline is a guess. The baseline shows normal variation and reveals data quality problems.

During the baseline period, check collector health daily. Fix sources that produce inconsistent values. Do not set a threshold on a metric whose data source is unreliable.

### Approve definitions

Write a definition sheet for each metric. Include the name, purpose, formula, source, frequency, owner, threshold, and escalation path. Have the metric owner and the security program owner approve it.

Approval prevents a later dispute about what the metric means. It also creates a change control point.

### Operate the collection cycle

Run daily jobs at a fixed time. Record success or failure for each collector. Calculate metrics only from successful collections. Mark invalid results clearly.

Weekly jobs should run after the daily jobs on the first working day. Monthly jobs should run after month end. The schedule should be published so that owners know when to expect reports.

### Review exceptions

A breach creates a ticket. The ticket should name the metric, the value, the threshold, and the owner. The owner investigates and records the cause. The cause may be a real control failure or a change in the environment.

A warning should be reviewed but does not require a ticket unless it persists. Persistent warnings often indicate that a threshold is wrong.

### Report trends

A monthly report shows values over time. A metric that is close to its threshold for several months deserves attention even if it has not breached.

Trends help leadership distinguish a one-time problem from a structural one. A structural problem may require investment rather than a reminder.

### Review and retire

Review the metric set quarterly. Ask whether each metric still supports a decision. Retire metrics that no longer do. Add metrics when new risks appear.

Record every change. A metric definition without a change history is difficult to interpret over time.

### Connect to authorization

Give the authorizing official a quarterly summary. It should show current status, trends, exceptions, and actions taken. It should not contain raw tool output.

The official uses the summary to decide whether the system remains within acceptable risk. If monitoring shows repeated failure of a critical control, the authorization should be reconsidered.

### Common operational failure modes

Collectors stop running. Thresholds are never reviewed. Reports go unread. Owners leave without a replacement. Data is collected but never validated. Each failure has a fix, but only if someone watches the program itself. Assign an owner for program health, not just for individual metrics.

## Checklist for a monitoring review

A periodic review should be structured. The following checklist is a practical tool for a fictional program.

### Scope and decisions

Confirm that the plan still names the systems in scope. Confirm that the decisions the program supports have not changed. If leadership now needs different information, the metric set should change.

### Metric definitions

Read each definition. Check that the formula is unambiguous. Check that the data source still exists. Check that the owner is still in the organization.

### Thresholds

Review each threshold against recent history. A threshold that has never been crossed may be too loose. One that is crossed weekly may be too tight. Record the reason for any change.

### Collector health

Review the collector health report for the last quarter. Look for repeated failures. A collector that fails often should be redesigned or retired.

### Data quality

Compare a sample of calculated values with the source data. A metric that cannot be reproduced is not reliable. Check timestamp normalization across systems.

### Reports and actions

Confirm that reports were delivered on schedule. Review a sample of breaches and confirm that each had an owner, an action, and a verification step. A breach with no action is a process failure.

### Authorization linkage

Confirm that the authorizing official received the quarterly summary. Confirm that monitoring results were considered in any authorization decision.

### Privacy and retention

Confirm that collection still follows privacy rules. Check that retention periods are enforced. Remove fields that are no longer needed.

### Change record

Record every decision from the review. Note the date and the reviewer. A review that produces no record will not inform the next one.

## Study path and next steps

Read the RMF Monitor step in [[16-RMF-Monitor]] and the framework note in [[21-SP-800-37-RMF]] first. Profiles and Tiers in [[10-CSF-Profiles-and-Tiers]] provide another view of maturity. A concrete plan is in [[37-Continuous-Monitoring-Plan]]. Dynamic policy in [[30-SP-800-207-Zero-Trust]] depends on current state data.

A useful self-check is to define a metric with all required parts. Name, purpose, formula, source, frequency, owner, threshold, and escalation path should all be present. A metric missing an owner will not be acted on.

A second check is to explain why a failed collector must not be reported as green. The answer should mention false assurance.

A third check is to explain the difference between a log and a monitoring program. Logging records events. Monitoring analyzes events against expectations and triggers action.

Finally, explain how monitoring feeds an authorization decision. The answer should describe a report of control effectiveness and exceptions delivered to the authorizing official.

## Checklist before a program starts

Use this checklist when a monitoring program is proposed.

Confirm each metric supports a named decision. Confirm the formula is written. Confirm the data source exists and is accessible. Confirm the owner is a named person. Confirm the threshold has a rationale. Confirm the escalation path leads to someone who can act.

Confirm collector health will be reported. Confirm that invalid results will not be shown as green. Confirm the reporting schedule matches a real meeting or decision point. Confirm retention and privacy rules are approved.

A program that fails any of these checks will produce data without managing risk. Fix the design before deploying tools.

## One-page recap

Continuous monitoring maintains awareness of risk over time. A point-in-time assessment decays as systems change.

The program has four activities. Develop a strategy. Implement collection. Analyze and report. Respond and update the strategy.

Metrics exist at three tiers. Strategic metrics serve leadership. Mission metrics serve process owners. System metrics serve operations. Every metric needs a formula, a source, an owner, a frequency, a threshold, and an escalation path.

Collector health matters. A failed collector must not be reported as green. Invalid results should be marked invalid.

Monitoring feeds authorization. The authorizing official needs current evidence of control effectiveness and exceptions.

The publication is from 2011. It remains current as a final publication. Its ideas support the Monitor step of the Risk Management Framework.

## Summary

SP 800-137 defines Information Security Continuous Monitoring as an ongoing program for visibility into assets, threats, vulnerabilities, and control effectiveness. It describes strategy, implementation, analysis, reporting, and response, and it organizes metrics at strategic, mission, and system tiers. Continuous monitoring links the RMF Monitor step to real risk decisions.

## References

- [NIST SP 800-137, Information Security Continuous Monitoring (ISCM) for Federal Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/137/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-137A, ISCM for Federal Information Systems and Organizations](https://csrc.nist.gov/pubs/sp/800/137/a/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST CSRC Continuous Monitoring topic](https://csrc.nist.gov/topics/security-and-privacy/risk-management/continuous-monitoring) — NIST CSRC. Accessed 2026-11-27.
