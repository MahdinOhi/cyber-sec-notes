---
title: Availability Criterion
module: Security Standards and Frameworks
category: SOC 2
difficulty: Intermediate
tags:
  - soc-2
  - availability
  - reliability
  - business-continuity
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - AICPA & CIMA public materials
  - NIST SP 800-53 Rev. 5
---

# Availability Criterion

> [!info]+ Key idea
>
> The availability criterion asks whether the system is available for operation and use as promised or committed. The promise defines the target. Controls monitor performance, manage capacity, and recover from failure.

> [!warning]+ Verification limitation
>
> Official AICPA article paths returned HTTP 404 during research. No specific Trust Services Criteria revision or publication year is asserted as verified. The criterion is explained here in original words.

## Introduction

A service that cannot be reached has little value. A customer may depend on a hosted platform for daily work. An outage can stop that work. Availability is therefore a common reason to buy a SaaS product. It is also a common reason to request a SOC 2 report.

The availability criterion is optional. A provider selects it when the service includes a commitment about uptime or performance. The commitment may appear in a contract or a service level agreement (SLA). An SLA is a document that defines the expected level of service.

The criterion states a goal. The system should be available as promised. The auditor evaluates whether controls support that goal. The auditor also checks the monitoring and recovery processes.

This note explains availability in original words. It does not reproduce official criteria text.

## What Availability Means

Availability is a measurable property. It describes the degree to which a system is operational at a given time.

A common measure is uptime percentage. Uptime is the share of time the system works as expected. A 99.9 percent monthly target allows about 43 minutes of downtime per month. A 99.99 percent target allows about 4 minutes. These figures are arithmetic, not requirements. The provider and customer agree on the target.

Availability also includes performance. A system that responds in thirty seconds may be technically reachable but practically unusable. Response time may be part of the promise.

Availability includes data accessibility. A system that is online but returns corrupted data is not useful. This overlaps with processing integrity. See [[09-Processing-Integrity-Criterion]].

Availability has a boundary. The promise may cover the application but not the customer's internet connection. Clear scope prevents disputes. See [[16-SOC-2-Scope-and-System-Description]].

> [!note]+ Availability and security overlap
>
> A denial-of-service attack is both a security event and an availability event. A provider should address it in both control sets. The categories are not isolated silos.

## The Availability Control Diagram

The diagram below shows the practical areas that support availability. It is an analytical illustration for learning.

```mermaid
flowchart TD
  A["Availability commitment"] --> B["Capacity planning"]
  A --> C["Monitoring and alerting"]
  A --> D["Change and release control"]
  A --> E["Backup and recovery"]
  A --> F["Incident and failover"]
  A --> G["Vendor dependencies"]
  B --> H["Trend and load review"]
  C --> I["Uptime dashboard"]
  D --> J["Rollback plan"]
  E --> K["Restore test"]
  F --> L["Runbook and drill"]
  G --> M["SLA review of cloud provider"]
```

Read the diagram from the commitment downward. The promise drives the work. Capacity planning prevents overload. Monitoring detects degradation. Change control prevents self-inflicted outages. Backup and recovery restore lost state. Incident and failover handle failure. Vendor dependencies recognize outside reliance.

## Capacity Planning

Capacity planning ensures enough resources exist. Resources include compute, storage, memory, network bandwidth, and database connections.

The organization should understand normal load and peak load. Historical data helps. Growth forecasts help too. A provider that doubles its customer count without reviewing capacity risks failure.

A practical process includes these steps:

1. Collect usage metrics on a schedule.
2. Compare actual use with current capacity.
3. Forecast expected growth.
4. Identify thresholds that trigger action.
5. Record decisions in a capacity review.

Evidence includes dashboard exports and review minutes. The auditor may sample these records in a Type 2 engagement.

## Monitoring and Alerting

Monitoring provides visibility. A provider cannot manage what it cannot see.

Monitoring should cover the user-facing endpoint, application health, database health, and key background jobs. Synthetic checks can simulate a user request. Alerts should fire when thresholds are crossed.

Alert design matters. Too many alerts cause fatigue. Too few alerts miss real problems. Each alert should have a defined owner and response path.

Uptime reporting should match the SLA. The provider should define how downtime is measured. The measurement method should be documented. A dashboard that shows 99.99 percent while customers see outages will damage trust.

Retention of monitoring data matters. A report period of twelve months needs data across those months. A dashboard that only shows the last thirty days cannot support the full period.

## Change and Release Control

Many outages follow changes. A configuration edit, a schema migration, or a new release can break service. Change control reduces that risk.

A change record should include a request, a reason, a risk assessment, an approval, a test result, and a deployment note. The approver should be appropriate for the risk level.

Rollback planning is important. Every significant change should have a way back. A rollback that is never tested may fail when needed.

Emergency changes happen. The process should allow them while still recording what occurred. A retrospective review after the emergency keeps evidence complete. See [[24-Change-Management-Evidence]].

## Backup and Recovery

Backup protects against data loss. Recovery proves the backup works.

The organization should define what is backed up and how often. It should define a recovery point objective (RPO) and a recovery time objective (RTO). RPO is the maximum acceptable data loss measured in time. RTO is the maximum acceptable outage duration. These are design choices, not universal values.

Backups should be stored separately from production data. Copies should be protected against deletion and encryption by ransomware. Access to backups should be limited.

Recovery testing should be scheduled. A test should restore data to a safe location and verify integrity. The result should be recorded. A backup that has never been restored is an assumption, not evidence. See [[26-Backup-Verification-Evidence]].

## Incident and Failover

Failure happens. The organization should be ready.

Failover moves service from a failed component to a healthy one. It may be automatic or manual. The design should be documented and tested.

Runbooks guide response. A runbook for a database outage should name the decision makers and the steps. Escalation contacts should be current.

Drills build confidence. A scheduled failover drill reveals hidden problems. The result and any lessons should be recorded.

Incident records should show detection time, response time, cause, and resolution. A post-incident review should produce tracked actions. See [[25-Incident-Response-Evidence]].

## Vendor Dependencies

A provider may rely on a cloud platform for infrastructure. That vendor's outage becomes the provider's outage. The relationship should be managed.

The provider should review the vendor's own availability commitments. It should monitor the vendor's status page. It should understand the vendor's compensation model, if any.

The SOC 2 report may treat the cloud vendor as a carve-out subservice organization. CSOCs may include the vendor's availability controls. The customer should read those disclosures. See [[04-Subservice-Organizations-CUECs-and-CSOCs]].

## How the Auditor Tests Availability

In a Type 1 engagement, the auditor evaluates design. The auditor reads the SLA, monitoring plan, capacity process, and recovery procedure. The auditor checks that these controls were in place at the stated date.

In a Type 2 engagement, the auditor samples operation. Examples include uptime reports, alert records, capacity reviews, change tickets, and restore test results. The auditor may trace an incident from detection to closure.

The auditor does not guarantee future uptime. The opinion covers control design and operation during the period. Future failure remains possible. See [[20-SOC-2-Limitations]].

## Practical Example With Fictional Data

Northstar Analytics, LLC is a fictional SaaS provider. Its customer contract promises 99.9 percent monthly availability. It selects the availability category.

Northstar uses a fictional monitoring tool called PulseView. PulseView checks the dashboard every minute. It records response time and error rate. Alerts go to an on-call mailbox. Monthly uptime reports are stored in a shared folder.

Northstar holds a quarterly capacity review. The review compares user growth with database size and server load. Each review produces minutes with a decision record.

Northstar runs a restore test each quarter. A fictional test script restores a copy of the customer database into an isolated environment. The result is recorded in TrackPoint, a fictional ticket system. One test in the sample fails because of a missing key. Northstar fixes the runbook and retests.

CloudPeak Hosting is the fictional cloud provider. Northstar carves it out. The report lists a CSOC for CloudPeak infrastructure availability. Northstar reviews CloudPeak's status history each year.

Harbor Assurance Group, LLP is the fictional auditor. It samples six monthly uptime reports, four capacity reviews, and four restore tests. It notes the failed restore test and the verified remediation. This example is fictional and for learning only.

## Common Mistakes and Misconceptions

The first mistake is promising a target the system cannot meet. A high number in a contract creates audit pressure. The target should be realistic.

The second mistake is measuring availability incorrectly. The method should be documented and consistent.

The third mistake is assuming backups equal recovery. Only a restore proves recovery.

The fourth mistake is ignoring change management. Many outages are self-inflicted.

The fifth mistake is excluding vendor dependencies from the discussion. Carve-out does not remove the risk.

The sixth mistake is treating an availability criterion as a guarantee of no outages. The report evaluates controls, not perfection.

## Relationship to Other Frameworks

NIST SP 800-53 Rev. 5 includes controls for contingency planning and system recovery. NIST Cybersecurity Framework 2.0 includes Recover and Protect functions. CISA offers guidance on resilience. These sources can help design availability controls. They are not official SOC 2 mappings.

## Limitations

This note explains the criterion in original words. It does not reproduce official text. It does not assert an unverified revision label. The fictional example uses invented companies and tools. Readers should confirm requirements from the official source and their auditor.

## Summary

The availability criterion asks whether the system is available as promised. The promise comes from contracts and SLAs. Controls include capacity planning, monitoring, change control, backup, recovery, and vendor management. Auditors test design in Type 1 and sampled operation in Type 2. Uptime reporting must match the documented method.

## Service Level Agreements in Detail

An availability commitment usually appears in a service level agreement. The agreement should be clear enough to measure.

The agreement should name the service. A customer may buy a dashboard but not a batch export. The availability promise should cover what was bought.

It should define the measurement window. A monthly window is common. An annual window can hide a bad month. The window should match how the provider reports.

It should define downtime. A total outage is easy to identify. Degraded performance is harder. The agreement should state whether slow response counts.

It should define exclusions. Planned maintenance is often excluded. The provider should define notice requirements. An exclusion that is too broad makes the promise meaningless.

It should state the remedy. Service credits are common. A remedy does not restore lost work. The customer should understand the practical limits.

It should name the reporting method. A dashboard export or a monthly report works. The method should be retained so the auditor can sample it.

The provider should compare its internal measurement with the contract. A dashboard that shows a different number will cause disputes. Consistency matters more than a perfect score.

A provider should not promise a level the architecture cannot meet. A high number in a sales document creates pressure. The target should reflect design, monitoring, and recovery capability.

## An Availability Incident Case Study

Northstar Analytics, LLC is a fictional SaaS provider. Its dashboard uses a primary database and a read replica. Its contract promises 99.9 percent monthly availability.

At 03:10 on a fictional Tuesday, monitoring shows rising error rates. An alert reaches the on-call mailbox. The operations lead, a fictional person named Alex Morgan, acknowledges it at 03:13. He checks the dashboard and sees that the primary database is rejecting connections.

Alex declares an incident. He opens a record in a fictional ticket system called TrackPoint. He records the time and the observed symptom. He follows the database runbook. The runbook says to promote the read replica when the primary fails.

Alex promotes the replica at 03:34. The dashboard recovers at 03:38. He records each step with a timestamp. He confirms that no customer data was lost by comparing row counts.

By 09:00, the team publishes a short incident note. It states the cause, the duration, and the recovery action. The customer, a fictional retailer called Riverbend Retail, receives it.

The post-incident review finds that the failover step had been tested once, a year earlier. The runbook was correct but unfamiliar. The corrective action is a quarterly failover drill. The action has an owner and a due date.

Harbor Assurance Group, LLP is the fictional auditor. It samples the incident record, the alert, the runbook, and the drill results. The record shows detection, response, recovery, and learning. This example is fictional and for learning only.

## Designing for Availability

Availability starts with design. Controls added later can help, but they cannot fix a fragile architecture.

Redundancy is the first idea. A single server is a single point of failure. Two servers in different locations reduce that risk. A database replica supports recovery. A load balancer distributes traffic.

Capacity is the second idea. A system that runs at full capacity has no margin. Growth forecasts should inform upgrades. A review should compare current load with available headroom.

Dependency is the third idea. A service that depends on one vendor inherits that vendor's availability. The provider should identify each dependency and its commitment.

Change safety is the fourth idea. Many outages follow changes. Staged rollouts, health checks, and rollback plans reduce risk. A change that can be reversed is safer.

Observation is the fifth idea. Monitoring should cover the user experience, not only server health. A synthetic check that logs in and loads a dashboard can detect problems that a ping cannot.

Recovery is the sixth idea. A provider should know how to restore service. A runbook should be written and rehearsed. A rehearsal often reveals an outdated step.

These design choices become controls when they are documented, owned, and measured. An undocumented redundancy is a lucky feature. A documented and tested redundancy is a control.

## Availability Metrics and Their Limits

Providers report several availability metrics. Each has limits.

Uptime percentage is common. It measures the share of time the service worked. It does not show how often brief failures occurred.

Mean time to detect measures how long an outage lasted before the provider noticed. A low value shows good monitoring. A high value suggests alert problems.

Mean time to recover measures how long restoration took. A low value shows effective response. It does not show how often outages happened.

Error rate measures the share of failed requests. A service can be reachable but return errors. Error rate captures that.

Response time measures speed. A slow service may be unusable even when available. A promise should define acceptable response time.

A metric should have a documented calculation. Two providers may measure the same service differently. A reader should ask how the number was produced.

Metrics also need context. A 99.9 percent result with ten short outages may feel worse than one with a single long outage. Customer experience matters more than the number alone.

## More Availability Failure Scenarios

A configuration change closes a port. The dashboard becomes unreachable. Monitoring catches it. The team rolls back. The record shows detection, decision, and recovery. The control worked.

A certificate expires. Browsers reject the service. No alert was configured for expiry. The provider learns from customers. The corrective action is a certificate inventory with expiry alerts.

A database fills its disk. Writes fail. Capacity reviews were scheduled quarterly but skipped for two quarters. The finding points to monitoring and scheduling.

A cloud vendor has a regional outage. The provider's service follows. The report carved out the vendor. The customer reads the vendor's own report. Both reports are needed.

A backup restore fails because a key is missing. The test record captures the failure. The fix stores the key in a separate service. A retest passes.

Each scenario shows a different control. The pattern is the same. Detect, respond, record, learn.

## Capacity Planning in Detail

Capacity planning is a recurring control. It should be documented and repeatable.

Start with a baseline. Record current CPU, memory, storage, and connection counts. Record the time of measurement. Note any unusual conditions.

Collect trends. A single snapshot is not enough. Monthly data over a year shows growth patterns. A dashboard export can serve as evidence.

Forecast. If user counts grow steadily, resource needs will grow. The forecast should state the assumptions. A sudden marketing campaign may break the forecast.

Set thresholds. A threshold is a level that triggers action. Disk usage above 70 percent may trigger a review. Response time above a target may trigger investigation.

Record decisions. Each review should produce minutes. The minutes should name any action and its owner. A review with no decisions looks shallow.

Review after incidents. An outage often reveals a capacity assumption that was wrong. Update the baseline and the thresholds.

Capacity evidence is useful in both engagement types. A Type 1 review checks the design of the process. A Type 2 review samples multiple reviews across the period.

## Monitoring Design

Monitoring should answer three questions. Is the service reachable? Is it performing? Are failures being handled?

Reachability checks simulate a user request. A check that only pings a server may miss an application failure. A login check is stronger.

Performance checks measure response time and error rate. Both matter. A fast service that returns errors is not available in a useful sense.

Failure handling checks look at alerts and tickets. An alert with no ticket may have been ignored. A ticket with no resolution may be stale.

Alert routing should be explicit. A notification to a distribution list may be missed. A named on-call owner is stronger.

Retention should cover the period. A dashboard that keeps only thirty days cannot support a twelve-month engagement. Export monthly reports.

## Vendor Availability and Bridge Communication

A provider should communicate availability information clearly. A monthly status note is useful. It should state the measured uptime, the method, and any incidents. It should use the same definitions as the contract.

When an incident occurs, a short notice helps. The notice should state what happened, when, and what was done. It should not speculate about causes before investigation. A later update can add the root cause.

Customers should know how to escalate. A support ticket may not be fast enough during an outage. A dedicated incident contact is better.

A bridge letter may be requested when the report period ended some time ago. It is a short auditor statement. It does not replace a new report. It reduces uncertainty for a limited interval.

A reader should not treat a service status page as audit evidence. A status page reflects the provider's own reporting. It is useful operational information. The report provides independent assurance.

## Final Reader Checklist

A reviewer should confirm the following. The period is recent enough. The availability category is in scope. The commitment in the contract matches the report's description. Monitoring records span the period. Restore tests have results. Vendor dependencies are disclosed. Exceptions have explanations.

These checks turn a long document into a decision. They also show why availability is more than a percentage.

## Maintenance Windows and Planned Downtime

Planned maintenance is a normal part of operations. It should be managed like any other change.

A provider should schedule maintenance in a low-use window. Customers should receive notice. The notice should state the expected duration.

The maintenance record should include the reason, the approver, the start and end times, and the result. A rollback plan should exist.

Planned downtime may be excluded from an uptime calculation. The contract should say so. Notice requirements should be clear.

A provider should not use maintenance as a catch-all exclusion. Repeated unplanned outages labeled as maintenance will damage trust.

## Recovery Objectives in Practice

Recovery point objective and recovery time objective are design choices. They should reflect real commitments.

An RPO of one hour requires frequent backups. An RPO of twenty-four hours allows a nightly cycle. The provider should choose a value it can meet.

An RTO of one hour requires fast failover. An RTO of one day allows manual rebuilding. The architecture should match the target.

A restore test should measure both. Record the data age at restore and the time to recovery. Compare the result with the objectives.

A missed objective is a finding. The response should address the cause. A test that shows a gap is more useful than a test that is never performed.

## References

- [AICPA & CIMA](https://www.aicpa-cima.com/) — AICPA & CIMA. Article paths returned HTTP 404 during research on 2026-11-27. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA](https://www.cisa.gov/) — CISA. Accessed 2026-11-27.
- [ISACA](https://www.isaca.org/) — ISACA. Accessed 2026-11-27.
- [The Institute of Internal Auditors](https://www.theiia.org/) — IIA. Accessed 2026-11-27.
