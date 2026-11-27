---
title: CSF Detect Function
module: Security Standards and Frameworks
category: NIST
difficulty: beginner
tags:
  - nist
  - cybersecurity-framework
  - detect
  - monitoring
  - log-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://doi.org/10.6028/NIST.CSWP.29
---

# CSF Detect Function

> [!info]+ Key idea
>
> Detect finds events and turns them into understanding. In CSF 2.0 it contains Continuous Monitoring and Adverse Event Analysis. Collection alone is not detection; an organization must analyse what it collects.

## What Detect does

Protect reduces the chance of a successful attack. Detect addresses the possibility that protection fails. It answers two questions. What is happening in our systems? What does it mean?

The function has two categories. Continuous Monitoring collects and examines data for unusual activity. Adverse Event Analysis investigates events and decides whether they warrant a response. The order matters. Analysis cannot happen without data, and data has little value without analysis.

Many organizations collect large volumes of logs and call this detection. A log pile is not detection. Detection exists when a person or system notices a pattern, evaluates it, and raises an alert that someone can act on.

> [!important]+ Detect connects to Respond
>
> A detected event becomes useful when it enters the response process. Detection and response must share definitions, severity levels, and communication paths.

## Categories in Detect

| Code | Category | Purpose in plain language |
|---|---|---|
| DE.CM | Continuous Monitoring | Collect and review data from systems, networks, users, and external sources |
| DE.AE | Adverse Event Analysis | Analyse events, correlate information, and decide on escalation |

These two categories replace the version 1.1 categories Continuous Monitoring, Anomalies and Events, and Security Continuous Monitoring. Version 2.0 simplifies the structure. It also places more emphasis on analysis.

## Continuous Monitoring in detail

Continuous Monitoring is the collection and examination of data over time. The word continuous does not mean every system is watched every millisecond. It means that monitoring operates as a regular capability, not a one-time exercise.

Sources of monitoring data include the following.

- Operating system and application logs.
- Authentication and authorization records.
- Network flow records and DNS queries.
- Endpoint process and file activity.
- Configuration and vulnerability scan results.
- Cloud control plane events.
- Physical access records.
- External threat intelligence and advisories.

A monitoring plan should state why each source is collected. A source with no use case wastes storage and analyst time. Retention should follow a rule. Short retention saves cost but can erase evidence of a slow attack. Long retention increases cost and exposure.

Collection must be reliable. A sensor that silently stops reporting creates a blind spot. Monitor the monitors. A health check should confirm that expected log sources are still sending data.

Baselines help identify normal behaviour. A baseline can describe typical login times, usual network destinations, or normal process trees. Anomaly detection compares current activity with the baseline. A baseline built on compromised data is useless, so establish it from a known clean state.

## Adverse Event Analysis in detail

An adverse event is an event with negative consequences or the potential for them. Analysis turns raw data into a decision.

Analysis typically follows several steps.

1. Triage. Decide whether the event is relevant and how urgent it is.
2. Enrichment. Add context such as user role, asset criticality, and known vulnerabilities.
3. Correlation. Connect related events across sources. A single failed login is common. Fifty failures across twenty accounts in one minute is different.
4. Classification. Decide whether the event is a false positive, a policy violation, or a suspected incident.
5. Escalation. Send significant events to the response process with the evidence collected so far.
6. Documentation. Record the decision and the reasoning.

False positives are a central challenge. A rule that fires on every legitimate action will be ignored. A rule that never fires provides no value. Tuning uses feedback from analysts to adjust thresholds and logic.

Severity should be consistent. A severity level must mean the same thing to the detection team and the response team. Define levels in writing with example scenarios.

## Framework architecture diagram

The diagram below shows how data becomes a response decision. It also shows the feedback loop that improves detection.

```mermaid
flowchart TD
  SRC["Log and telemetry sources"] --> COL["Collection and normalization"]
  COL["Collection and normalization"] --> STORE["Event store"]
  STORE["Event store"] --> BASE["Baseline comparison"]
  STORE["Event store"] --> RULE["Rule and analytics evaluation"]
  BASE["Baseline comparison"] --> ALERT["Candidate alerts"]
  RULE["Rule and analytics evaluation"] --> ALERT["Candidate alerts"]
  ALERT["Candidate alerts"] --> TRI["Triage and enrichment"]
  TRI["Triage and enrichment"] --> CLASS["Classification"]
  CLASS["Classification"] --> FP["False positive"]
  CLASS["Classification"] --> INC["Escalate to Respond"]
  FP["False positive"] --> TUNE["Detection tuning"]
  INC["Escalate to Respond"] --> TUNE["Detection tuning"]
  TUNE["Detection tuning"] --> RULE["Rule and analytics evaluation"]
```

Read the diagram left to right. Sources feed collection and normalization. The event store supports both baseline comparison and rule evaluation. Candidate alerts enter triage. Analysts classify each alert as a false positive or a suspected incident. Both outcomes feed tuning, which changes the rules. This loop is how a detection program improves.

## Practical work: analysing failed logins in Python

The example below reads a synthetic login log and reports concentrated failures. It demonstrates the analysis step without a security information and event management system.

### Purpose

The script counts failed login attempts by account and source address, then flags accounts with many failures.

### Prerequisites and dependencies

Use Python 3.9 or later. No third-party packages are needed. Create a file named `auth_events.json` in a lab folder.

### Complete code

```python
import json
from pathlib import Path
from collections import Counter, defaultdict

DATA = Path("auth_events.json")

SAMPLE = [
    {"user": "alice", "src": "192.0.2.10", "result": "success", "hour": 9},
    {"user": "bob", "src": "192.0.2.77", "result": "fail", "hour": 9},
    {"user": "bob", "src": "192.0.2.77", "result": "fail", "hour": 9},
    {"user": "bob", "src": "192.0.2.77", "result": "fail", "hour": 9},
    {"user": "carol", "src": "198.51.100.4", "result": "fail", "hour": 10}
]

THRESHOLD = 3

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def analyse(events):
    per_user = Counter()
    per_source = defaultdict(set)
    for ev in events:
        if ev.get("result") == "fail":
            per_user[ev["user"]] += 1
            per_source[ev["user"]].add(ev["src"])
    flags = []
    for user, count in per_user.items():
        if count >= THRESHOLD:
            flags.append((user, count, len(per_source[user])))
    return flags

if __name__ == "__main__":
    hits = analyse(load(DATA))
    if not hits:
        print("No accounts exceeded the threshold")
    else:
        print("user, failures, distinct sources")
        for user, count, sources in hits:
            print(f"{user}, {count}, {sources}")
```

### Explanation of the code

`Counter` counts failures per account. `defaultdict(set)` records the distinct source addresses for each account. The threshold is a local value. The script reports failures and source diversity. Many failures from one address differ from failures spread across many addresses.

### Execution

Run `python detect_failures.py`. Replace the synthetic list with an `auth_events.json` file for a lab exercise.

### Expected output format

Illustrative output, not tested here:

```text
user, failures, distinct sources
bob, 3, 1
```

### Error handling and security considerations

The script assumes each event has the expected fields. Add validation before using real data. Use synthetic addresses from documentation ranges. Do not copy real credentials or personal data into the exercise file.

### Limitations and testing method

The script does not consider time windows, successful logins after failures, or service accounts. It is a teaching example, not a production detector. To test it, lower the threshold to two and confirm more accounts appear. Add failures from two addresses and confirm the source count changes. Code validation status: NOT_TESTED in this environment.

## Deep theory: monitoring architecture

A monitoring architecture has three layers. The first layer generates events. Applications, operating systems, network devices, and cloud services produce records. The quality of this layer determines everything above it. If an application does not log authorization failures, no analytics can find them.

The second layer moves and normalizes events. Agents collect records and forward them to a central store. Normalization converts different formats into a common shape. A common shape lets an analyst compare a Windows event with a cloud audit record.

The third layer analyses and presents events. Rules, statistical models, and baselines produce alerts. A case management system lets analysts work the alerts and record decisions.

Each layer has failure modes. At the source layer, logging can be disabled or incomplete. At the transport layer, network problems or agent failures create gaps. At the analysis layer, rules become stale as systems change. Monitor each layer for health.

Retention and privacy cut across all layers. Logs contain personal data. A retention rule balances investigation needs against privacy obligations. Access to logs should be restricted. A log store that everyone can read becomes a source of information leakage.

## Event analysis in depth

Analysis is a cognitive task supported by tools. An analyst starts with a hypothesis and tests it with evidence. The process resembles a lightweight investigation.

Correlation is the core technique. It links events that share an attribute, such as a user, a host, or a session identifier. Time is important. Events close together in time are more likely related. A long gap weakens the link.

Enrichment adds meaning. A username becomes a person with a role. An address becomes a device in a location. A host becomes a critical asset with a known owner. Enrichment lets the analyst judge impact.

Context prevents mistakes. A login from a new country may be a traveller or a compromised account. A large file transfer may be a backup or exfiltration. The analyst needs business context to decide. This is why Detect depends on Identify and Govern.

Documentation supports learning. Record what was observed, what was inferred, and what was assumed. Separate these three. An analyst who writes a conclusion without evidence makes it hard for a reviewer to check the work.

## Detection tuning and false positives

Tuning is the process of improving detection rules using feedback. A rule with a high false positive rate wastes analyst time and causes alert fatigue. A rule with a narrow scope misses variation.

Start tuning with measurement. Count how many alerts a rule produces and how many are useful. A rule that produces thousands of alerts with one true positive is a candidate for change.

Adjust carefully. Raising a threshold reduces volume but can miss real events. Adding conditions can improve precision. A rule that requires both a failed login and a subsequent privilege change is more precise than a rule that only checks failures.

Test changes before deployment. Run a new rule against historical data. Compare the results with known incidents. Record the expected volume.

Review after changes to systems. A new application can change normal behaviour. A network redesign can change expected destinations. A rule tuned last year may be wrong today.

## Operational considerations for Detect

A detection program needs a operating rhythm.

- Review sensor health daily.
- Review high-severity alerts as they arrive.
- Review rule performance weekly.
- Compare detection coverage with the risk assessment monthly.
- Revisit retention and privacy rules each year.

Measures should include alert volume, true positive rate, time to triage, and coverage of critical assets. A rising true positive rate can mean better rules or more activity. Read measures together.

## Baselines and anomaly analysis

A baseline is a description of normal behaviour. It is not a rule that forbids anything. It is a reference point for comparison. Baselines can be simple or complex.

A simple baseline counts events. A system that usually produces ten logins an hour producing five hundred is interesting. A simple baseline is easy to explain and easy to maintain.

A statistical baseline tracks distributions. Login times, request sizes, and destination countries all have patterns. A value far from the pattern can be flagged. Statistical methods need enough clean data and regular refresh.

A behavioural baseline models relationships. A user who usually works from one device and connects to three services behaves differently when they connect from a new device to forty services. Relationship models are powerful but harder to explain to an analyst.

All baselines share two requirements. They must be built from a trusted period, and they must be refreshed. A baseline built during an incident will treat attacker behaviour as normal. A baseline never refreshed will treat legitimate growth as suspicious.

Anomaly analysis does not prove an incident. It produces a candidate for investigation. The analyst must add context. This distinction protects against false accusations and wasted effort.

## Final perspective

Detect is a function of disciplined attention. It requires reliable data, thoughtful analysis, and constant tuning. A beginner should focus on three habits: know why each data source exists, write down how decisions were made, and treat every alert as feedback for improvement. These habits turn a collection of tools into a capability.

## Worked example

A fictional organization monitors a customer portal. Logs from the application, the database, and the identity provider feed a central store. A rule flags more than five failed logins from one account in ten minutes.

One morning the rule fires for a support account. An analyst enriches the event and sees that the account belongs to a contractor. The source address is new. The account then succeeds and reads forty customer records. The analyst classifies this as a suspected incident and escalates.

The response team confirms that the contractor reused a password. Access is revoked. The incident review finds that the contractor account lacked multi-factor authentication. That lesson becomes an improvement item for Protect. The detection rule is kept because the alert was useful.

This example shows the loop. Detection produced an alert. Analysis produced a decision. Response acted. Improvement changed a control.

## Telemetry sources in depth

Each telemetry source answers a different question. A good detection program chooses sources deliberately.

Authentication records answer who tried to access a system and whether the attempt succeeded. They support detection of credential stuffing, password spraying, and impossible travel. They also support normal operations such as troubleshooting access problems.

Endpoint process records answer what programs ran on a device. They support detection of suspicious command lines, unusual parent-child process relationships, and execution from unexpected locations. Endpoint data is powerful but voluminous. Sampling or filtering is often necessary.

Network flow records answer which systems communicated. They support detection of connections to known malicious addresses, unusual outbound volumes, and lateral movement. Flow records are smaller than full packet captures and easier to retain.

DNS records answer which names systems resolved. DNS is a common channel for command and control and for data exfiltration. A sudden increase in rare domain lookups can be significant.

Cloud control plane records answer who changed the environment. Creating a new user, widening a security group, or exporting a snapshot can be an early sign of compromise. Cloud logs are essential when infrastructure is ephemeral.

Application logs answer what the business logic did. They can reveal privilege misuse, unusual transaction patterns, and errors that indicate probing. Application logs require careful design because developers control what is recorded.

Physical access records answer who entered a facility. They matter for insider risk and for incidents that involve equipment. They also support investigations when a system change cannot be explained remotely.

No single source is sufficient. An attacker who avoids one source may appear in another. Coverage should be reviewed against the risk assessment. Critical assets deserve richer telemetry.

## Alert lifecycle and case management

An alert begins as a technical observation. It becomes a case when an analyst decides it needs work. Case management keeps the work organized.

A case should record the following.

- A unique identifier and creation time.
- The rule or source that produced the alert.
- The assets and identities involved.
- The analyst's observations and evidence links.
- The classification and severity.
- Actions taken and their results.
- The final disposition and the reasoning.

Disposition matters for learning. Common dispositions include true positive, false positive, benign activity, and duplicate. A true positive can still be closed quickly if the control worked. Record that outcome because it shows value.

Case management also supports handoff. Incidents often cross shifts. A new analyst needs to know what has already been checked. A case with clear notes prevents repeated work.

Metrics from cases drive tuning. If a rule produces many duplicates, it needs deduplication. If analysts often reclassify a rule as benign, its logic is wrong. Review these patterns weekly.

## Detection engineering practice

Detection engineering applies software engineering habits to detection rules. Rules are treated as code with version control, review, and testing.

A rule should state its intent. The intent explains what behaviour the rule tries to find and why it matters. A rule without intent is hard to tune because nobody knows what it was for.

Rules should be tested. A unit test can confirm that a rule fires on a known example. A regression test can confirm that a change did not break previous behaviour. Historical data can estimate alert volume before deployment.

Rules should be versioned. When a rule changes, record the old logic, the new logic, the reason, and the author. If an alert was missed during a window, the version history helps explain why.

Rules should have an owner. An unowned rule becomes stale. The owner reviews performance and decides when to retire it.

Documentation should include a sample alert and the expected analyst response. This short guide reduces triage time for new analysts.

> [!note]+ Detection is a product
>
> Treat detection rules as a product with users, feedback, and releases. This mindset improves quality more than any single tool.

## Operational measurement in Detect

Useful measures include the following.

- Sensor coverage: the fraction of critical assets sending expected telemetry.
- Alert volume: the number of alerts per rule per period.
- True positive rate: the fraction of alerts that become cases.
- Time to triage: how long an alert waits before an analyst reviews it.
- Time to escalate: how long a true positive takes to reach response.
- Rule freshness: how many rules were reviewed recently.

Read these measures together. Low alert volume can mean excellent tuning or a broken sensor. A high true positive rate can mean good rules or overly strict triage. Trends are more informative than single values.

A review meeting should end with decisions. Change a rule. Add a source. Retire a metric. If no decision comes out of the review, the meeting has no value.

## Privacy and legal considerations

Monitoring collects data about people. That creates obligations. A detection program should be designed with privacy in mind rather than adjusted after deployment.

Start with purpose. State what each data source is for. Collecting everything because it might help later is difficult to defend. Purpose limits scope and makes retention decisions easier.

Apply minimization. If an analyst needs the timestamp and account name but not the full message content, store less. If a field is rarely used, review whether it is needed.

Restrict access. Log stores often contain secrets, personal data, and internal structure. Access should be granted by role and reviewed. Export of logs should be controlled.

Set retention. Different data types need different periods. Security investigations may need months of history. Personal data rules may require earlier deletion. Record the rule and enforce it.

Document cross-border transfers. A global organization may send logs between regions. Legal rules can restrict this. The monitoring plan should name where data is stored and who can reach it.

These considerations connect to Govern. Risk tolerance and legal obligations shape monitoring. Privacy controls in SP 800-53 provide additional detail.

## Common mistakes and misconceptions

- Treating log collection as detection.
- Ignoring sensor health.
- Using severity levels without definitions.
- Leaving rules untuned for years.
- Recording conclusions without evidence.
- Assuming that a baseline built during an incident is normal.

## Links to later notes

Incident handling continues in [[08-CSF-Respond-Function]] and [[24-SP-800-61-Incident-Response]]. Control assessment appears in [[19-SP-800-53A-Assessments]]. Detection coverage from another framework is described in [[25-ATT-CK-Detection-Engineering]].

## Evidence that supports Detect

Assessors look for a monitoring plan, a list of data sources, sample alerts, case records, tuning records, and sensor health reports. The plan should explain why each source is collected. The alerts should show that analysis occurs. The case records should show consistent classification. The tuning records should show that feedback changes rules. Evidence that only shows tool installation is weak.

## Closing perspective

Detection is a capability built from small disciplines. Reliable sources, clear baselines, tested rules, and honest case notes matter more than a large tool purchase. An analyst who records what was observed and what was inferred gives the next analyst something to trust. A rule that is tuned with feedback stays useful. These habits turn a stream of events into understanding.

## Self-check questions

1. Name the two categories in the Detect function.
2. Why is a log pile not detection?
3. What are the three layers of a monitoring architecture?
4. How does enrichment help an analyst?
5. Why must false positives be measured?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 document, CSWP 29](https://doi.org/10.6028/NIST.CSWP.29) — NIST. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-137](https://csrc.nist.gov/pubs/sp/800/137/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Informative References](https://www.nist.gov/cyberframework/informative-references) — NIST. Accessed 2026-11-27.
