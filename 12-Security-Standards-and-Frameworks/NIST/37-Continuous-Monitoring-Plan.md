---
title: NIST Continuous Monitoring Plan
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - continuous-monitoring
  - plan
  - metrics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/137/final
---

# NIST Continuous Monitoring Plan

> [!info]+ Key idea
>
> A continuous monitoring plan turns the ideas in SP 800-137 into an operating schedule. It names the metrics, data sources, owners, thresholds, reports, and escalation steps that keep risk visible between formal reviews.

## Introduction

A monitoring program does not start with a tool. It starts with a plan that says which signals matter, who reviews them, and what happens when a threshold is crossed.

This note presents a complete continuous monitoring plan for Northwind Labs, a fictional organization. All data is synthetic. The plan follows the concepts of SP 800-137, explained in [[28-SP-800-137-Continuous-Monitoring]], and supports the Monitor step of the Risk Management Framework in [[21-SP-800-37-RMF]].

The plan is an example to learn from, not a template to copy without thought. Every metric and threshold must reflect the organization's own risk tolerance.

> [!note]+ Plan ownership
>
> The plan should be owned by a security leader with authority to require reports. A plan owned by a tool administrator will focus on tool output rather than risk decisions.

## Plan scope and objectives

The plan covers three systems in scope for this exercise: Northwind Portal, the internal file service, and the corporate endpoint fleet. The objective is to maintain visibility into asset state, vulnerabilities, control effectiveness, and incident indicators.

The plan supports three decisions. The authorizing official uses it to maintain authorization. System owners use it to prioritize remediation. The security leadership team uses it to adjust strategy.

Exclusions are recorded. The development sandbox is excluded because it contains no production data. The customer analytics platform is covered by a separate plan.

## Roles and responsibilities

Clear responsibilities prevent the common failure where everyone assumes someone else is watching a metric.

| Role | Responsibility |
|---|---|
| Security program owner | Owns the plan and approves changes |
| Metric owner | Ensures a specific metric is collected and reviewed |
| Data collector operator | Maintains the collection job and reports failures |
| System owner | Remediates findings for a system in scope |
| Authorizing official | Reviews exception reports and accepts residual risk |
| Incident response lead | Receives escalation for incident indicators |

A metric owner is a named person. A team name is not sufficient because accountability becomes diffuse.

## Metrics catalogue

The following table defines the metrics for the fictional organization. Each metric has a purpose, source, frequency, threshold, and owner.

| ID | Metric | Data source | Frequency | Threshold | Owner |
|---|---|---|---|---|---|
| M-01 | Critical patch age on in-scope hosts | Patch management database | Daily | More than 14 days | Platform lead |
| M-02 | Endpoint protection coverage | Endpoint console | Daily | Below 98 percent | Endpoint lead |
| M-03 | Log forwarding coverage | Central log platform | Daily | Below 95 percent | SOC lead |
| M-04 | Privileged account review completion | Identity platform | Monthly | Below 100 percent | IAM lead |
| M-05 | High finding closure within target | Ticketing system | Weekly | Below 90 percent | Security program owner |
| M-06 | Backup restoration test completion | Backup console | Monthly | Below 100 percent | Infrastructure lead |
| M-07 | Multifactor authentication coverage | Identity platform | Weekly | Below 100 percent | IAM lead |
| M-08 | Unauthorized change alerts | Configuration database | Daily | More than 5 per week | Platform lead |

The thresholds are synthetic. A real organization should set them from risk appetite and regulatory obligations.

> [!warning]+ Choose metrics that can fail
>
> A threshold that is never crossed gives no information. If every metric is always green, the program is not measuring anything useful.

## Monitoring workflow

The plan defines a repeatable workflow. The diagram shows how data becomes action.

```mermaid
flowchart TD
  A["Collect data on schedule"] --> B["Validate collector health"]
  B --> C["Calculate metrics"]
  C --> D["Compare to thresholds"]
  D --> E{"Threshold crossed?"}
  E --> F["No action record trend"]
  E --> G["Open ticket and notify owner"]
  G --> H["Remediate within target"]
  H --> I["Verify and close"]
  I --> C
```

The diagram includes a decision node. A threshold crossing creates work. A normal result is recorded so that trends remain available. Collector health is checked before metrics are trusted.

## Collection and validation

Collection runs on a defined schedule. Daily jobs run each morning. Weekly and monthly jobs run on the first working day of the period.

Each collector writes a status record. A failed collector raises an alert to the data collector operator. A metric calculated from stale data is marked as invalid rather than reported as green.

Data retention is defined. Raw collection records are kept for 90 days. Aggregated monthly results are kept for three years. These values are synthetic and should be set by organizational policy.

## Analysis and thresholds

Analysis compares each metric with its threshold. Results are classified as normal, warning, or breach.

A warning means the metric is close to the threshold. A breach means the threshold has been crossed. A breach requires a ticket and an owner.

Trends are reviewed monthly. A metric that is consistently near its threshold may indicate that the threshold is wrong or that the process needs improvement.

## Escalation and reporting

Escalation rules define who is notified and when.

A warning is reported to the metric owner in the weekly operations report. A breach is reported to the metric owner and the security program owner within one business day. A breach that persists for two reporting periods is escalated to the authorizing official.

Reports follow a schedule.

| Report | Audience | Frequency | Content |
|---|---|---|---|
| Operations dashboard | System owners and operations teams | Weekly | All metrics, trends, open breaches |
| Management summary | Security leadership | Monthly | Exceptions, closure rates, risk changes |
| Authorization package input | Authorizing official | Quarterly | Control effectiveness and accepted risk |
| Collector health report | Data collector operator | Daily | Failed or stale collectors |

Reports should show both the current value and the trend. A single value does not show direction.

## Python metrics pipeline example

The script below evaluates synthetic metric results against thresholds and assigns a status.

Purpose: demonstrate consistent classification of monitoring data.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `monitor_pipeline.py`.

```python
# monitor_pipeline.py
# Illustrative monitoring metric classification. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import Dict, List

@dataclass
class MetricResult:
    metric_id: str
    value: float
    threshold: float
    higher_is_breach: bool
    collector_ok: bool

def classify(result: MetricResult) -> str:
    """Return INVALID WARNING BREACH or NORMAL."""
    if not result.collector_ok:
        return "INVALID"
    if result.higher_is_breach:
        if result.value > result.threshold:
            return "BREACH"
        if result.value > result.threshold * 0.9:
            return "WARNING"
    else:
        if result.value < result.threshold:
            return "BREACH"
        if result.value < result.threshold * 1.1:
            return "WARNING"
    return "NORMAL"

def summarize(results: List[MetricResult]) -> Dict[str, int]:
    """Count results by classification."""
    counts: Dict[str, int] = {}
    for item in results:
        status = classify(item)
        counts[status] = counts.get(status, 0) + 1
    return counts

if __name__ == "__main__":
    sample = [
        MetricResult("M-01", 21, 14, True, True),
        MetricResult("M-02", 99.2, 98, False, True),
        MetricResult("M-03", 94, 95, False, False),
    ]
    for item in sample:
        print(item.metric_id, classify(item))
    print("Summary:", summarize(sample))
```

Explanation:

- `MetricResult` carries a value, a threshold, a direction flag, and collector health.
- `classify` returns INVALID when the collector failed. That prevents false green results.
- The direction flag handles both metric types. Patch age breaches when high. Coverage breaches when low.
- A warning band of ten percent is illustrative. A real organization should define it deliberately.

Execution: `python monitor_pipeline.py`.

Expected output format: one line per metric with a status, followed by a summary dictionary. The output is illustrative and was not executed.

Error handling: a negative threshold or missing collector flag should be rejected in a production version.

Security considerations: the script uses in-memory synthetic data. Real monitoring data may reveal internal weaknesses and should be access controlled.

Limitations: the script does not create tickets or send alerts. Those are separate workflow steps.

Testing method: test a value exactly at threshold, just inside the warning band, beyond the threshold, and with a failed collector.

## Plan maintenance

The plan is reviewed quarterly and after any significant incident. A review checks whether metrics still support decisions, whether owners are current, and whether thresholds remain appropriate.

Changes to the plan are approved by the security program owner. The change record should show the reason for the change and the effective date.

## Common mistakes

The first mistake is monitoring what is easy rather than what matters. A metric should connect to a decision.

The second mistake is reporting a metric from a failed collector as green. That is worse than no monitoring because it creates false confidence.

The third mistake is setting thresholds without an owner. A breach with no owner leads to no action.

The fourth mistake is producing reports that no one reads. Reports should be tied to a meeting or a decision point.

The fifth mistake is never retiring metrics. A metric that no longer matters consumes effort and obscures useful signals.

## Advanced considerations

### Near real-time decisions

Some organizations feed monitoring data directly into authorization decisions. That requires high confidence in data quality and a clear rule for what a breach means. See also [[30-SP-800-207-Zero-Trust]] for dynamic policy ideas.

### Automation and evidence

Automated collection should produce evidence that an assessor can reuse. Store the collection record, the calculated value, and the timestamp. This supports the control assessment process in [[23-SP-800-53A-Assessments]].

### Privacy

Monitoring may collect data about people. Limit collection to what is needed, define retention, and restrict access. Privacy review should be part of plan approval.

## Plan governance and change control

A monitoring plan is a controlled document. Changes to it should be reviewed because they affect what the organization sees.

The security program owner approves the plan. Metric owners propose changes to their metrics. Data collector operators propose changes to collection methods. System owners may request that a metric be added when a new risk appears.

A change record should state the reason, the affected metric or threshold, the approver, and the effective date. A threshold change deserves particular scrutiny. Lowering a threshold may create noise. Raising it may hide risk.

The plan should be reviewed quarterly. The review asks whether each metric still supports a decision, whether owners are current, and whether thresholds remain appropriate.

Retiring a metric is a valid change. A metric that no longer drives action consumes effort and dilutes attention. Record the reason for retirement.

The plan should reference the risk assessment in [[20-SP-800-30-Risk-Assessments]]. If the risk environment changes, the metrics should change with it.

## Data quality and collector operations

Monitoring data can be wrong. A plan should assume that collectors fail and define how failures are detected.

Each collector should emit a status record. The record states the last successful run, the number of records produced, and any error. A metric calculated from a failed or stale collector is marked invalid.

Invalid results should never be reported as green. They should appear in the collector health report with a clear explanation.

Data sources should be documented. A metric that says "patch age" should name the system that supplies patch dates. Without that, two people may calculate different values.

Normalization matters. Different systems may define a critical patch differently. The plan should define the term before aggregation.

Retention should be defined. Raw records may be kept for a short period. Aggregated results may be kept longer for trend analysis. Privacy review should cover any metric that involves personal data.

Access to monitoring data should be restricted. The data reveals weaknesses and may contain sensitive detail.

## From report to risk decision

A report is useful only if it changes a decision. The plan should define how reports are consumed.

The weekly operations report drives remediation. System owners review their breaches and confirm actions.

The monthly management summary drives resource decisions. Leadership looks for recurring problems and trends. A metric that breaches repeatedly may indicate a need for investment rather than another reminder.

The quarterly authorization input supports the authorizing official. It should summarize control effectiveness, exceptions, and accepted risk. Raw tool output does not belong in this report.

If a breach persists, the risk assessment should be updated. Residual risk changes when a control fails for an extended period. The risk register should reflect that change.

If a metric consistently shows healthy results, review whether the threshold is too loose. A threshold that is never crossed does not protect the organization.

## Questions reviewers ask about a monitoring plan

A reviewer examining a monitoring program will ask the following questions.

Which decisions do the metrics support? The answer should name decisions, not just list metrics.

Who owns each metric? The answer should name a person.

How is collector failure detected? The answer should describe health records.

What happens when a threshold is breached? The answer should name an escalation path.

How are breaches verified as closed? The answer should reference retest evidence.

How does the program feed authorization? The answer should show a report delivered to the authorizing official.

When was the plan last reviewed? The answer should be a recent date.

A program that answers these questions is operating. One that only produces a dashboard is collecting data without managing risk.

## Checklist before the plan is approved

Confirm that each metric supports a decision. Confirm that each metric has a formula, source, owner, threshold, and escalation path. Confirm collector health reporting is included. Confirm that invalid results are marked invalid. Confirm that reports match a real decision point. Confirm that privacy and retention rules are approved. Confirm that the authorizing official receives a quarterly summary.

The sample thresholds in this note are synthetic. A real plan should derive thresholds from measured baselines and from the risk tolerance of leadership. Copying another organization's numbers without analysis creates a plan that looks complete but does not manage risk.

A plan is a promise to look at specific signals on a specific schedule. If nobody reviews the resulting reports, the promise is not kept. Tie every report to a meeting or a decision.

A closing warning: monitoring cannot replace assessment. Metrics show trends and exceptions. They do not provide the depth of a full control assessment with independent determination statements. Use both. A plan that claims monitoring alone is sufficient will fail when an assessor asks for evidence.

One more practical point: a metric that leads to no decision should be retired. Every report should answer a question that someone is prepared to act on. Removing a stale metric is a sign of maturity, not of reduced effort.

## Summary

A continuous monitoring plan defines scope, roles, metrics, thresholds, collection, analysis, reporting, and escalation. It turns SP 800-137 concepts into an operating schedule. Effective plans use metrics that can fail, validate collector health, assign named owners, and connect breaches to action.

## References

- [NIST SP 800-137, Information Security Continuous Monitoring](https://csrc.nist.gov/pubs/sp/800/137/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
