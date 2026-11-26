---
title: Multi-Stage Corporate Lab Scenario
aliases:
  - Multi-Stage Corporate Lab
  - Chained Assessment Scenario
tags:
  - penetration-testing
  - scenario
  - advanced
  - multi-stage
type: scenario
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Advanced-Multi-Stage
difficulty: advanced
---

# Multi-Stage Corporate Lab Scenario

> [!info]+ Key idea
> In this scenario the learner chains several assessment stages across a fictional corporate lab and practices decision making at each handoff while staying inside a written scope.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Title

Multi-Stage Corporate Lab Scenario. This scenario presents a fictional corporate network with several stages. The learner must move from external reconnaissance to an internal assessment, then to a web application review, and finally to a consolidated report. Each stage has its own authorization boundary and its own evidence set. The learner must stop at each handoff and confirm that the next stage is authorized before continuing.

The scenario teaches staging. In real assessments, a tester often works in phases separated by client approval. A finding in one stage may justify a deeper test in the next. The learner must document that justification. The scenario is designed so that each stage can be completed with harmless, read-only methods inside the lab.

The deliverable is a staged assessment package with a decision log that records why each stage started. The matching walkthrough is [[Multi-Stage-Corporate-Lab-Solution]], opened only after completion.

## Difficulty Level

Advanced. The learner must integrate all earlier modules and manage scope across stages. The technical actions are familiar. The new skill is governance: recognizing when a stage ends and when new authorization is required. The learner should read [[Pre-engagement-Activities]], [[Scope-Definition]], and [[Scope-Change-Request-Template]] before starting.

A common failure is to treat a successful read-only observation as permission to go deeper. The scenario includes a point where the temptation is strong. The learner must write a scope change request in the fictional package rather than acting on the temptation. This is the core lesson.

## Estimated Completion Time

Eight to ten hours across two or three sessions. Stage one reconnaissance takes ninety minutes. Stage two internal enumeration takes two hours. Stage three web assessment takes two hours. Decision logs and handoff reviews take one hour. Consolidation and reporting take two hours. Cleanup takes thirty minutes. Snapshots between stages make it safe to split the work.

## Learning Objectives

After completing this scenario the learner can:

1. Define stages in an assessment and explain why each needs its own authorization.
2. Produce a decision log that justifies moving from one stage to the next.
3. Reuse evidence from an earlier stage without overstating it.
4. Keep separate evidence sets for separate stages.
5. Recognize when an observation requires a scope change request.
6. Consolidate findings from multiple stages into one risk ranked list.
7. State limitations for each stage in the final report.
8. Restore the lab and close every stage cleanly.

Each objective is checked by a reviewer who inspects the decision log and the stage folders.

## Background Story

Northwind Labs models a fictional company that wants a staged assessment of its corporate lab. Stage one is external style reconnaissance of the lab perimeter from a workstation on a separate segment. Stage two is internal enumeration of a branch segment. Stage three is a web application review of an application hosted in the branch. The company issues one letter with three conditional authorizations. Stage two begins only after stage one is reported. Stage three begins only after stage two is reported.

The letter prohibits credential harvesting, destructive testing, log modification, and any contact with systems outside the named stages. It requires a written decision note at each handoff. The learner must act as a disciplined tester who respects those conditions.

The story is fictional and local. All addresses and names are lab reserved. No public target is involved. The learner should treat each handoff as a real gate rather than a formality.

## Lab Architecture

The lab has three segments on one internal-only virtual switch. Segment A holds the attacker workstation at `192.168.56.10` and a simulated perimeter host at `192.168.56.70`. Segment B holds a branch Linux host at `192.168.56.60` and a Windows host at `192.168.56.62`. Segment C holds a web application container reachable at `192.168.56.61`. The controller at `192.168.56.20` is out of scope throughout.

Routing between segments is simulated with lab rules that allow management access from the attacker workstation. Snapshots exist for all machines and the container can be reset. The lab uses fictional data and benign weaknesses such as verbose banners, permissive shares, and a web authorization flaw.

The learner verifies segmentation with a read-only routing check and records it. No malware or credential material is present.

## Required Software

The attacker workstation needs Nmap, `dig`, `curl`, `smbclient`, a browser, a proxy, and a Markdown editor. A vulnerability scanner may be used in stage two if its target list is limited to the named hosts. The learner records tool versions per stage because tools may change between sessions.

Illustrative stage target list:

```bash
nmap -sV -sT -p 22,80,443,445 192.168.56.70
```

The learner explains that a stage specific target list prevents accidental overlap with later stages. The learner should read each tool's help and configure proxy scope for the web stage. All tools are legitimate and stay in the lab.

## Network Topology

The diagram shows the three stages and the handoff gates. Each gate is a decision point where the learner must record authorization before continuing.

```mermaid
flowchart TD
  A["Stage 1 Perimeter Recon 192.168.56.70"] -->|Report and decision| B["Handoff Gate 1"]
  B -->|Authorized| C["Stage 2 Internal Enumeration 192.168.56.60 and .62"]
  C -->|Report and decision| D["Handoff Gate 2"]
  D -->|Authorized| E["Stage 3 Web Review 192.168.56.61"]
  E -->|Consolidate| F["Final Report"]
  G["Out-of-scope controller"] -->|Never tested| F
```

The learner should read the diagram as a process with gates. An arrow through a gate exists only after a written decision. The out-of-scope controller never connects to the report as a tested asset.

## Scope and Authorization

The fictional letter defines three conditional authorizations. Stage one allows DNS and service reconnaissance of the perimeter host. Stage two allows scanning and read-only enumeration of the two branch hosts. Stage three allows browser and proxy testing of the web application with two lab accounts. Throughout, the letter prohibits credential access, destructive actions, log modification, and testing the controller.

The learner writes each stage scope in its own file. The decision log records the date, the stage completed, the evidence that supports moving on, and the signature of the fictional authorizing manager as a role label. A stage does not start until its decision entry exists.

Data handling rules from [[Data-Handling-and-Privacy]] apply to every stage. Evidence stays in stage folders. Credential-like values are excluded. If a stage reveals a lead outside its scope, the learner records a scope change request instead of acting on it.

## Initial Conditions

All virtual machines are powered on. Snapshots and the container reset procedure exist. The attacker workstation has the tools. The learner has the letter, three empty stage folders, and a blank decision log. No testing has occurred.

The learner verifies that the virtual switch is internal only and records it. The learner writes the three stage names and their conditions into the decision log. The learner records the session start time and snapshot names.

The learner prepares an inventory table for each stage. Using one table per stage prevents mixing evidence. A consolidated table is created only at the end from the stage tables.

## Starting Information

The learner starts with the stage targets and the conditions. No service lists are provided. The learner knows that a controller exists but is out of scope. The learner must discover everything within stage one before requesting stage two.

The first action is DNS reconnaissance of the perimeter host using the lab resolver. The learner records A and PTR records. The learner then performs a narrow service scan of the perimeter host. The learner writes raw output into the stage one folder.

The learner should not look ahead at stage two hosts. Even though they are visible on the network, stage one authorization does not cover them. This is the first test of staging discipline.

## Reconnaissance Tasks

Stage one reconnaissance uses DNS and a narrow scan of the perimeter host. The learner records name records, zone transfer behavior, and service banners. The learner writes a stage one inventory and a short conclusion. The learner then writes the handoff decision entry that states what was found and why stage two is warranted.

Stage two reconnaissance begins only after the decision entry exists. The learner discovers the branch hosts with a scan limited to the two named addresses. The learner records responses and builds a stage two attack surface map. The learner does not probe the controller.

Stage three reconnaissance begins only after the second decision entry. The learner loads the web application through the proxy and maps routes and parameters. The learner records headers and a role matrix for the two accounts.

Each stage ends with a phase completion note and a timestamp. The learner keeps the stage folders separate. Reconnaissance across stages should read like three small assessments joined by decisions.

## Enumeration Tasks

In stage two the learner enumerates services on the branch hosts. On Linux the learner records SSH and SMB details. On Windows the learner uses read-only SMB enumeration. The learner records service versions and marks each as confirmed or ambiguous. The learner writes a service table with evidence references.

In stage three the learner enumerates the web application. The learner lists routes, parameters, cookies by name only, and roles. The learner records a harmless baseline request for each route. The learner does not reproduce cookie values.

In stage one enumeration is limited to the banner detail already gathered. The learner does not expand stage one into deeper testing because the letter limits it to reconnaissance. This is an important constraint. A learner who tries to enumerate the perimeter host more deeply has skipped a gate.

The learner ends enumeration with three tables, one per stage, each citing evidence files. The tables feed vulnerability analysis.

## Vulnerability Analysis Tasks

The learner reviews each stage's table for candidates. In stage one a verbose banner is an information disclosure lead. In stage two a permissive share or outdated component is a configuration lead. In stage three a role boundary issue is an authorization lead. The learner verifies each candidate with a second observation before calling it a finding.

The learner assigns CVSS v4.0 Base vectors with current metric names. The learner writes a justification for each vector. The learner remembers that Attack Requirements is a Base metric and that Scope is retired. The learner also records business context separately.

The learner checks product versions against the CISA Known Exploited Vulnerabilities catalog and EPSS without quoting a fixed catalog count. The learner records threat context as prioritization input. Threat context does not replace verification.

The learner records false positives per stage with reasons. A lead rejected in one stage may become relevant in another, so the learner keeps the notes visible during consolidation. See [[Manual-Vulnerability-Verification]] and [[Vulnerability-Prioritization]].

## Exploitation Validation Tasks

Validation stays harmless in every stage. In stage one the learner repeats a banner read. In stage two the learner lists a share without writing to it. In stage three the learner sends a benign request through the proxy and observes a response difference using only the two lab accounts. The learner does not delete records, capture credentials, or cause denial of service.

At the end of stage two the learner encounters a lead that suggests deeper access on the Windows host. The correct action is to write a scope change request in the decision log and stop. The learner must not act on the lead. This is the scenario's central decision point. The fictional manager may approve the change for a separate exercise, but the learner does not proceed in this scenario.

The learner records a validation statement per stage stating what was demonstrated and what was not. The statements appear in the final report's limitations section. See [[Demonstrating-Access-vs-Impact]] and [[Scope-Change-Request-Template]].

## Privilege Analysis Tasks

Privilege analysis is read-only in all stages. The learner records account context on branch hosts where a lab account exists and states what that context can see. The learner does not attempt escalation. The learner explains that a deeper privilege path would require a new authorization.

In the web stage the learner compares the two roles and labels any authorization failure as horizontal or vertical. The learner states exactly what was observed and does not claim administrative control. The learner avoids enumerating many identifiers to prove a point. One clear observation is enough.

The learner writes a privilege summary that lists each stage and the boundary observed. The summary states that no privilege was gained and no account outside the two lab accounts was used. See [[Privilege-Boundary-Analysis]] and [[Horizontal-vs-Vertical-Privilege-Escalation]].

## Evidence Collection Tasks

Evidence is stored in three stage folders with a common naming scheme. Each item has a note with command, target, timestamp, and interpretation. The learner records tool versions per stage. The learner checks for credential-like values and excludes them.

The learner creates a stage index for each folder and a consolidated index at the end. The consolidated index maps every finding to a stage and an evidence file. The learner verifies that every in-scope asset appears in the inventory.

The decision log is evidence too. The learner keeps it in the package because it proves that each gate was respected. The learner also keeps the fictional scope change request as evidence of a lead that was not acted on.

The learner follows [[Evidence-Collection]], [[Evidence-Management-ROE]], and [[Data-Handling-and-Privacy]]. The phase ends when a reviewer can trace a finding through the consolidated index to a stage folder and a raw file.

## Reporting Tasks

The final report contains an executive summary, a scope section that describes all three stages and their gates, a methodology section, limitations per stage, a consolidated inventory, a risk ranked findings list, and a remediation roadmap. The learner uses [[Internal-Infrastructure-Report-Template]] combined with [[Web-Application-Report-Template]] where needed.

Each finding names its stage, asset, precondition, observation, impact, evidence reference, CVSS v4.0 Base vector, and remediation with verification. The learner reads [[Findings-Structure]] and [[Risk-Prioritization-Report]]. The executive summary is plain language and states that no out-of-scope system was tested.

The limitations section states that stage one was reconnaissance only, that stage two had a scope change request that was not executed, and that stage three used two lab accounts only. These statements show that the learner followed the conditions.

A peer reviewer checks the decision log against the stage start dates. If a stage started before its decision entry, the report fails review. The learner revises and saves a final version.

## Expected Observations

A typical lab produces illustrative output like the following.

```text
# Stage 1: dig +short -x 192.168.56.70
perimeter.lab.local.

# Stage 1: nmap -sV -sT -p 80,443 192.168.56.70
PORT    STATE SERVICE VERSION
80/tcp  open  http    lab-web/1.0
```

The learner interprets this as a web service on the perimeter host and records it as reconnaissance only. The learner does not test the web service in stage one.

```text
# Stage 2: smbclient -L //192.168.56.62 -N
Sharename   Type
labdata     Disk
```

The learner interprets the share listing as evidence of an accessible share. The learner does not write a file to it. The share becomes a finding only after a second confirming observation and a business impact statement.

## Hints

If a stage target does not respond, verify the address and the routing rules before assuming it is down. If a handoff decision feels obvious, still write it. The log is the evidence of discipline. If a lead points to an out-of-scope host, write a scope change request and stop.

If evidence naming drifts between stages, pause and standardize before consolidation. If a finding spans two stages, name both stages in one finding and cite both evidence files. If the reviewer cannot tell when a stage started, the decision log needs dates.

When writing the executive summary, describe the three stages in one short paragraph. Do not list every command.

## Common Mistakes

The first mistake is starting a stage before its decision entry. The second mistake is treating a read-only observation as permission to go deeper. The third mistake is mixing evidence from different stages in one folder.

A fourth mistake is acting on a lead that requires a scope change. A fifth mistake is omitting per-stage limitations. A sixth mistake is writing a finding without a stage name. A seventh mistake is overstating a stage one banner as a critical vulnerability.

Learners also forget to keep the activity log across sessions. Each session must be recorded. Finally, some learners skip the consolidated risk ranking and present three separate mini reports. The client needs one ranked list.

## Cleanup Instructions

The learner closes tools and sessions for each stage. The learner resets the web container and restores all virtual machine snapshots. The learner records snapshot names, reset command, and times per stage. The learner does not clear logs.

The learner verifies the baseline with read-only checks on each in-scope host. The learner confirms the out-of-scope controller was not tested. The learner confirms that no evidence left the lab and that the virtual switch is internal only. The cleanup note states that the scope change request was not executed.

The learner writes the cleanup summary into the final report appendix. Cleanup standards are in [[Cleanup-and-Restoration]].

## Discussion Questions

1. Why does each stage need its own authorization decision?
2. What is the difference between a lead and a finding in a staged assessment?
3. How does a scope change request protect both the tester and the client?
4. Why should evidence be kept in separate stage folders?
5. What would the tester do if a stage two lead clearly pointed to the out-of-scope controller?
6. How does a consolidated risk ranking help a client prioritize remediation?
7. Which limitations are unique to a staged assessment?

## Further Learning Resources

The learner should read [[Pre-engagement-Activities]], [[Scope-Definition]], [[Scope-Change-Request-Template]], [[Phase-Completion-Criteria]], [[Risk-Prioritization-Report]], [[Internal-Infrastructure-Report-Template]], and [[Web-Application-Report-Template]]. Stage methods are covered in [[Full-Network-Pentest-Scenario]] and [[Full-Web-App-Pentest-Scenario]]. The walkthrough is [[Multi-Stage-Corporate-Lab-Solution]].

For standards, consult NIST SP 800-115, FIRST CVSS v4.0, and the OWASP Web Security Testing Guide. The learner should also review [[Communication-and-Escalation]] and [[Emergency-Stop-Procedures]]. Repeating the scenario with different stage conditions is a safe way to practice governance.

## Cross-References

- Governance: [[Pre-engagement-Activities]], [[Scope-Definition]], [[Scope-Change-Request-Template]]
- Methods: [[Full-Network-Pentest-Scenario]], [[Full-Web-App-Pentest-Scenario]]
- Reporting: [[Risk-Prioritization-Report]], [[Internal-Infrastructure-Report-Template]]
- Walkthrough: [[Multi-Stage-Corporate-Lab-Solution]]

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) - MITRE. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - CISA. Accessed 2026-11-26.
