---
title: Purple Team Validation Scenario
aliases:
  - Purple Team Lab
  - Detection Validation Scenario
tags:
  - penetration-testing
  - scenario
  - advanced
  - purple-team
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Advanced-Multi-Stage
difficulty: intermediate
---

# Purple Team Validation Scenario

> [!info]+ Key idea
> In this scenario the learner plans a purple team exercise in an isolated lab, maps harmless test actions to detection expectations, and evaluates whether defensive telemetry would observe the activity.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Title

Purple Team Validation Scenario. This scenario teaches purple team thinking in a safe lab. A purple team exercise brings offensive and defensive perspectives together to improve detection. The learner plans a set of harmless lab actions, predicts which logs or alerts should fire, runs the actions inside the isolated lab, and compares expectation with observation. The learner does not attack a real system and does not evade monitoring.

The scenario is different from the other scenarios because the goal is not to find vulnerabilities. The goal is to test whether a defender would see activity. The learner uses only benign actions such as a DNS query, a connection attempt to a lab port, and a read-only directory request. No malware, no credential theft, and no log modification are involved.

The deliverable is a validation matrix that maps each action to an expected log source, an observed result, and a recommendation. The learner should read [[Red-Team-vs-Blue-Team-vs-Purple-Team]] and [[Detection-and-Defense-PE]] before starting.

## Difficulty Level

Intermediate. The learner needs basic logging concepts and familiarity with the lab tools. The technical actions are simple. The difficulty is careful reasoning about telemetry. The learner must name a specific log source for each action and must not assume that a log exists just because a tool produced traffic.

The learner should understand that this exercise strengthens defense. Every action is chosen because it is safe and observable. The learner must not try to hide activity. Evasion would defeat the educational purpose and would cross the safety boundary of this vault.

## Estimated Completion Time

Three to four hours. Planning and authorization take forty five minutes. Building the validation matrix takes one hour. Running the actions takes one hour. Comparing observations takes forty five minutes. Reporting and cleanup take thirty minutes. A learner with a second person acting as defender can split the roles but must share one matrix.

## Learning Objectives

After completing this scenario the learner can:

1. Explain the purpose of a purple team exercise.
2. Select harmless actions that produce observable telemetry.
3. Predict a log source for each action.
4. Run each action inside an authorized isolated lab.
5. Compare expected and observed telemetry without claiming more than the data shows.
6. Recommend a detection improvement where a gap appears.
7. State that no evasion, credential access, or log modification occurred.
8. Restore the lab and close the exercise.

Each objective is checked by a reviewer who inspects the validation matrix and the activity log.

## Background Story

Northwind Labs wants to see whether its fictional lab monitoring would record basic reconnaissance activity. The company authorizes a purple team validation exercise in the isolated lab. A learner acts as the tester and a second learner may act as the defender. The engagement letter names the exact actions allowed: a DNS query, a TCP connection attempt to a named lab port, an HTTP request to a lab application, and a read-only directory query against the lab domain.

The letter prohibits any action that would change a system, any credential access, any attempt to evade logging, and any contact outside the lab. The learner must follow the action list exactly. This constraint makes the exercise safe and reproducible.

The story is fictional. The lab domain is `lab.local` and all addresses are reserved. The learner treats the letter as the authority for the action list.

## Lab Architecture

The lab includes an attacker workstation at `192.168.56.10`, a Linux target at `192.168.56.50`, a web application at `192.168.56.61`, and a lab domain controller at `192.168.56.20`. The domain controller is normally out of scope in other scenarios, but this scenario authorizes one read-only directory query against it. The letter says so explicitly.

The lab has basic logging. The Linux target records SSH and authentication events in system logs. The web application records requests in an access log. The domain controller records directory service events. The learner reads only the specific entries that correspond to the authorized actions. The learner does not search broadly or alter logs.

Snapshots exist for all machines. The virtual switch is internal only. No internet route exists.

## Required Software

The attacker workstation needs `dig`, `nc` or `curl`, a browser or `curl` for HTTP, and `ldapsearch` for the read-only directory query. The defender needs access to the relevant log viewers. No exploitation framework is required. The learner should record tool versions.

Illustrative authorized action:

```bash
dig @192.168.56.20 +short A srv01.lab.local
```

The learner explains that this is a normal DNS query. Its value in the exercise is that the domain controller may record it. The learner does not use the response for any further action. The action is chosen because it is harmless and observable.

## Network Topology

The diagram shows the four authorized actions and their targets. Every arrow is a permitted and harmless action. No arrow leaves the lab.

```mermaid
flowchart TD
  A["Attacker VM 192.168.56.10"] -->|DNS query| B["Lab DC 192.168.56.20"]
  A -->|TCP connect to lab port| C["Linux Target 192.168.56.50"]
  A -->|HTTP GET| D["Web App 192.168.56.61"]
  A -->|Read-only LDAP query| B
  B -->|DNS and Directory logs| E["Defender Log Review"]
  C -->|Auth logs| E
  D -->|Access logs| E
```

The learner should read the diagram as an action to telemetry map. Each action has an expected log source on the right side. The exercise tests whether that expectation holds.

## Scope and Authorization

The letter authorizes exactly four actions and names their targets. It authorizes reading specific log entries after each action. It prohibits system changes, credential access, log modification, evasion, and any other action. The learner writes the four actions in the validation matrix before running them.

The domain controller inclusion is narrow. In other scenarios it is out of scope. Here one read-only LDAP query is authorized. The learner must not expand that to other directory queries. This is a strong lesson in scope precision. See [[Scope-Definition]] and [[Allowed-and-Prohibited-Activities]].

Data handling follows [[Data-Handling-and-Privacy]]. Log entries may contain fictional user names. The learner records only the fields needed to show that the action was observed. The learner does not copy full logs into the report.

## Initial Conditions

All machines are powered on and logging is enabled. Snapshots exist. The attacker workstation has the tools. The learner has the letter, a blank validation matrix, and an activity log. No action has been run.

The learner first verifies that logging is enabled by reading the log configuration read-only. The learner records the log file paths or viewer names. The learner does not change logging settings. If logging is disabled, the learner reports it and asks the instructor rather than enabling it silently.

The learner creates the validation matrix with columns for action, target, expected log source, observed log source, result, and recommendation. The matrix is filled one row at a time.

## Starting Information

The learner starts with the four authorized actions and their targets. No log expectations are provided. The learner must predict them.

The learner writes a prediction for each action before running it. For the DNS query the prediction is a DNS log entry on the domain controller. For the TCP connection the prediction is a connection entry in the Linux target logs if the service records connections. For the HTTP request the prediction is an access log entry on the web application. For the LDAP query the prediction is a directory service event.

The learner states each prediction in words. A prediction that says there will be a log somewhere is not acceptable. The learner must name a source. This forces precise thinking about telemetry.

## Reconnaissance Tasks

Reconnaissance is limited to understanding the lab's logging. The learner reads log configuration files read-only and records the paths. The learner checks the current time on each machine so that log entries can be matched to actions. The learner records the synchronization method. If clocks differ, the learner notes that matching entries will be approximate.

The learner confirms that the four target addresses are reachable using the routing table and DNS names. The learner does not probe extra ports. The learner records the name resolution results.

The learner ends reconnaissance with a short paragraph that states the logging baseline and the expected sources. The paragraph goes into the validation matrix header.

## Enumeration Tasks

The learner enumerates the specific log fields that will be used as evidence. For DNS the learner identifies the query name and timestamp fields. For the Linux target the learner identifies the source address and destination port fields. For the web application the learner identifies the request path, status code, and source address fields. For the directory query the learner identifies the event type and client address fields.

The learner records these fields in the matrix before running actions. This prevents hindsight bias. If a field is unavailable, the learner records that as a gap in telemetry. A gap is a valid finding for a purple team exercise.

The learner also enumerates who would normally review each log. The learner records the owner role by label. This helps the report recommend a practical improvement.

## Vulnerability Analysis Tasks

In this scenario the word finding means a detection gap rather than a security vulnerability. The learner evaluates each result. If an action produced no log entry, the learner records a detection gap. If an action produced a log entry but no alert, the learner records a visibility observation rather than an alert gap, because the lab may not have alerting configured.

The learner does not assign CVSS v4.0 scores to detection gaps because CVSS scores vulnerabilities, not monitoring coverage. The learner instead records impact in plain language. For example, a DNS query that is not logged means an analyst would not see early reconnaissance. The learner reads [[Detection-and-Defense-PE]] and [[Privilege-Escalation-Detection]] for context.

The learner avoids overclaiming. A log entry is evidence of visibility, not proof that an alert fired or that a human responded. The matrix states exactly what was observed. This precision is the professional standard in purple team work.

## Exploitation Validation Tasks

The learner runs each authorized action once and in order. After each action the learner records the exact command and time. The learner then reads the expected log source and records whether an entry appears. The learner does not repeat an action many times. One clear observation is enough.

The learner does not attempt to hide the action. No encoding, no fragmentation, no timing tricks, and no log clearing are used. The learner states that plainly in the report. The entire value of the exercise is honest comparison between expectation and observation.

If a log entry does not appear, the learner waits briefly and checks once more. If it still does not appear, the learner records a gap. The learner does not change logging configuration to force a result. Changing configuration would invalidate the test.

The learner records that no system was modified by the four actions. The DNS query, connection attempt, HTTP request, and read-only directory query are all non-mutating.

## Privilege Analysis Tasks

Privilege analysis is minimal because no privilege is used. The learner records that the actions ran with an ordinary account and that no elevated context was required. The learner notes that this matters for detection because low privilege activity is often the starting point of an attack. If such activity is not logged, a defender loses early visibility.

The learner explains that the read-only directory query did not require administrative rights in this lab. The learner does not claim that it would be invisible in a real domain. The report states that behavior depends on domain audit policy, which was not changed during the exercise.

The learner recommends that defenders focus on low privilege observable actions because they are common and harmless to test. See [[Detection-and-Defense-PE]] and [[Post-Exploitation-Phase]] for the defensive framing.

## Evidence Collection Tasks

Evidence consists of the commands, timestamps, and specific log excerpts. The learner captures each command output into a named file. The learner captures only the relevant log lines, not full logs. Each excerpt includes a timestamp and the fields identified during enumeration.

The learner records the exact command and time in the activity log. The learner writes a one sentence interpretation in the matrix. The learner does not edit captured log excerpts. If redaction is needed, the learner creates a redacted copy and keeps the original in the lab.

The learner verifies that no credential value appears in the evidence. The learner follows [[Evidence-Collection-PE]] and [[Data-Handling-and-Privacy]]. The phase ends when a reviewer can match each action to a command file and a log excerpt.

## Reporting Tasks

The report contains an executive summary, scope, method, a validation matrix, detection gap findings, recommendations, and limitations. The executive summary explains that the exercise tested visibility of harmless actions in a lab and did not attack a real system.

Each gap finding states the action, the expected source, the observed result, the impact on an analyst, and a recommended improvement. The learner does not use CVSS for these findings. The learner uses plain language severity such as high, medium, or low visibility impact with a justification.

Recommendations are specific. For a missing DNS log the learner recommends enabling DNS audit logging and verifying with the same query. For a missing web access log the learner recommends enabling request logging and verifying with the same HTTP request. Each recommendation includes a verification method.

The limitations section states that no alerting pipeline was tested, no evasion was attempted, no credential was used, and no log was modified. It states that results apply to the lab configuration from a specific date. A peer reviewer checks that every matrix row has evidence. The learner revises and saves a final version.

## Expected Observations

A typical lab produces illustrative output like the following.

```text
# dig +short A srv01.lab.local
192.168.56.30
```

The learner records the command and time. The expected observation is a matching DNS log entry on the lab domain controller. If the entry appears, the row result is observed. If it does not, the row result is a detection gap.

```text
# curl -s -o /dev/null -w "%{http_code}" http://192.168.56.61/
200
```

The learner interprets this as a successful harmless request. The expected observation is an access log entry with the source address and request path. The learner records only the relevant log line as evidence.

## Hints

If log times differ from the attacker clock, record the offset and match by order. If a log source is unavailable to the learner, record that as a limitation and ask the instructor. If an action returns an error, record the error and do not repeat it more than once.

If a matrix row has no expected source, pause and define one before running the action. If the review starts to feel like a penetration test, stop and return to the action list. The goal is detection validation, not access.

When writing recommendations, keep them small and verifiable with the same harmless action.

## Common Mistakes

The first mistake is trying to evade logging. That defeats the exercise and crosses the safety boundary. The second mistake is claiming an alert fired when only a log entry appeared. The third mistake is modifying logging configuration to force a result.

A fourth mistake is using a credential or privilege that is not on the action list. A fifth mistake is treating a detection gap as a CVSS vulnerability. A sixth mistake is copying full logs into the report.

Learners also skip writing predictions before running actions, which opens the door to hindsight bias. Finally, some learners forget to state that no system was modified. That statement is required.

## Cleanup Instructions

The learner stops all tools and closes sessions. No system change was made, so no artifact removal is needed beyond files on the attacker workstation. The instructor restores snapshots. The learner records snapshot names and time. The learner does not clear logs. The learner verifies that logs still contain the authorized activity.

The learner confirms that no evidence left the lab and that the virtual switch is internal only. The cleanup note states that no evasion, credential access, or log modification occurred. The learner writes the cleanup summary into the report appendix. Cleanup follows [[Cleanup-and-Restoration]].

## Discussion Questions

1. What is the purpose of a purple team exercise compared with a penetration test?
2. Why must predictions be written before actions are run?
3. What is the difference between a log entry and an alert?
4. Why is log modification forbidden in this exercise?
5. How should a detection gap be described without a CVSS score?
6. Why focus on low privilege actions for detection validation?
7. How would the exercise change if a real alerting pipeline were part of the lab?

## Further Learning Resources

The learner should read [[Red-Team-vs-Blue-Team-vs-Purple-Team]], [[Detection-and-Defense-PE]], [[Privilege-Escalation-Detection]], [[Post-Exploitation-Phase]], [[Cleanup-and-Restoration]], and [[Scope-Definition]]. For defensive background use path text to `03-Network-Security/` for logging and monitoring concepts.

For standards, consult NIST SP 800-115, MITRE ATT&CK for defensive technique context, and the OWASP Web Security Testing Guide. The learner should also review [[Evidence-Collection-PE]] and [[Quality-Checklist]]. Repeating the exercise with logging enabled differently is a safe way to compare detection coverage.

## Cross-References

- Team models: [[Red-Team-vs-Blue-Team-vs-Purple-Team]], [[Detection-and-Defense-PE]]
- Detection: [[Privilege-Escalation-Detection]], [[Post-Exploitation-Phase]]
- Method: [[Scope-Definition]], [[Evidence-Collection-PE]], [[Cleanup-and-Restoration]]

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) - MITRE. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
- [Active Directory Domain Services Overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview) - Microsoft. Accessed 2026-11-26.
- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) - Wireshark Foundation. Accessed 2026-11-26.
