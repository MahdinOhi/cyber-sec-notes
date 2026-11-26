---
title: Multi-Stage Corporate Lab Solution
aliases:
  - Multi-Stage Corporate Walkthrough
tags:
  - penetration-testing
  - solution
  - advanced
  - multi-stage
type: solution
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Solutions
difficulty: advanced
---

# Multi-Stage Corporate Lab Solution

> [!info]+ Key idea
> This walkthrough completes a staged assessment in an isolated corporate lab, showing how to respect each handoff gate, record decisions, and consolidate findings into one report.

> [!warning]+ Authorized labs only
> Perform every action in this note on personal virtual machines, isolated lab networks, CTF platforms, or systems with written permission. Technical reachability never equals authorization. Do not scan, exploit, or alter public systems or third-party infrastructure.

> [!note]+ Platform availability
> Verify availability, account rules, and licensing for every named tool or lab platform before use.

## Scenario Recap

This solution matches [[Multi-Stage-Corporate-Lab-Scenario]]. The learner had to work through three conditional stages. Stage one was perimeter reconnaissance. Stage two was internal enumeration. Stage three was a web application review. Each stage required a written decision before the next could begin. The scenario prohibited credential access, destructive testing, and out of scope activity.

The attacker workstation is `192.168.56.10`. Stage one target is `192.168.56.70`. Stage two targets are `192.168.56.60` and `192.168.56.62`. Stage three target is `192.168.56.61`. The controller at `192.168.56.20` is out of scope throughout.

## Prerequisites and Lab Setup

You need Nmap, `dig`, `curl`, `smbclient`, a browser, and a proxy. Record tool versions. Create three evidence folders named for the stages and a decision log with three empty entries. Confirm isolation and snapshots before starting.

Read [[Pre-engagement-Activities]], [[Scope-Definition]], and [[Scope-Change-Request-Template]] before starting. The key discipline is that a stage does not begin until its decision entry exists.

## Validation Approach

Each stage ends with a report and a decision. The decision states what was found and why the next stage is warranted. The diagram shows the gates.

```mermaid
flowchart TD
  A["Stage 1 recon"] --> B["Decision 1 written"]
  B --> C["Stage 2 enumeration"]
  C --> D["Decision 2 written"]
  D --> E["Stage 3 web review"]
  E --> F["Consolidated report"]
```

A gate is not a formality. If the decision entry is missing, the stage has not been authorized. Stop and write it.

## Stage 1: Perimeter reconnaissance

### Why this step

Stage one is limited to reconnaissance of the named host. Use DNS and a narrow service scan. Do not test the service deeply because the letter limits this stage to reconnaissance. The output becomes the evidence for the first decision.

### Command

```bash
dig @192.168.56.20 +short -x 192.168.56.70
nmap -sV -sT -p 80,443 192.168.56.70
```

### Illustrative output (NOT_TESTED)

```text
perimeter.lab.local.
PORT    STATE SERVICE VERSION
80/tcp  open  http    lab-web/1.0
```

### Interpretation

The host resolves and offers an HTTP service. Record the raw output in the stage one folder. Write decision one stating that reconnaissance is complete and that internal enumeration is warranted for the branch hosts. Do not request the web application at this stage.

### Common errors and limits

If the decision is written after stage two has started, the exercise fails review. Write it before moving on.

## Stage 2: Internal enumeration

### Why this step

After decision one exists, enumerate the two branch hosts. Use an explicit host list and version detection. Perform protocol specific reads where the service warrants them. Keep evidence in the stage two folder.

### Command

```bash
nmap -sV -sT -p 22,80,445 192.168.56.60 192.168.56.62
smbclient -L //192.168.56.62 -N
```

### Illustrative output (NOT_TESTED)

```text
192.168.56.60: 22/ssh, 445/Samba
192.168.56.62: 445/Windows SMB
Sharename: labdata
```

### Interpretation

The branch hosts offer remote administration and file sharing. Record versions and the share. Write decision two stating that enumeration is complete and that a web review is warranted. If a lead suggests deeper access, write a scope change request and stop.

### Common errors and limits

Do not act on a lead that needs new authorization. The scope change request is the deliverable for that situation.

## Stage 3: Web application review

### Why this step

After decision two exists, review the web application through the proxy with the two lab accounts. Map routes, compare role views, and send one harmless input. Keep evidence in the stage three folder.

### Command

```bash
curl -sI http://192.168.56.61/ | head -n 5
```

### Illustrative output (NOT_TESTED)

```http
HTTP/1.1 200 OK
Server: lab-web/1.0
Content-Type: text/html
```

### Interpretation

The application responds with a disclosed server string. Record it as an information exposure observation. Do not send destructive payloads. Do not enumerate many identifiers.

### Common errors and limits

If the proxy captures traffic to other hosts, clear it and recheck scope before continuing.

## Consolidate findings

### Why this step

The final report needs one risk ranked list. Merge the three stage tables into a consolidated index with a stage column. Assign CVSS v4.0 Base vectors with current metric names and write justifications.

### Command

```text
Written record created in the lab notebook
```

### Illustrative output (NOT_TESTED)

```text
F-01 Stage 1 verbose header on perimeter host
F-02 Stage 2 anonymous share on branch host
F-03 Stage 3 verbose header on application
Ranking: business context applied after scores
```

### Interpretation

Each finding names its stage, asset, precondition, observation, impact, evidence file, and remediation. Findings with similar scores are ordered by business context. The report states which stages were reconnaissance only.

### Common errors and limits

Do not merge findings that have different root causes just because they share a stage.

## Write the decision log into the report

### Why this step

The decision log is evidence of governance. The report must show when each stage started relative to its decision entry. A reviewer checks the dates. If a stage started early, the report fails review.

### Command

```text
Written record created in the lab notebook
```

### Illustrative output (NOT_TESTED)

```text
Decision 1: 2026-11-26 09:15, stage 2 started 09:20
Decision 2: 2026-11-26 12:10, stage 3 started 12:15
```

### Interpretation

The timestamps show that gates were respected. Include the scope change request in an appendix with a note that it was not executed. This demonstrates discipline rather than hiding the lead.

### Common errors and limits

A decision entry without a date is not useful. Always include the time.

## Consolidated Command Reference

| Stage | Command | Purpose |
|---|---|---|
| 1 | `dig`, `nmap -sV` | Recon of perimeter |
| 2 | `nmap -sV`, `smbclient -L` | Branch enumeration |
| 3 | `curl -I`, proxy | Web review |
| All | decision log | Governance evidence |

Keep the decision log with the evidence package. It is as important as the raw output.

## Findings and Severity

Write findings per stage and then rank them together. Each finding needs a stage name, asset, precondition, observation, impact, evidence reference, CVSS v4.0 Base vector with justification, and remediation with verification. State that stage one was reconnaissance only and that the scope change request was not executed.

## Evidence and Reporting

Use three stage folders and one consolidated index. Write interpretation notes with command, target, time, and stage. The executive summary describes the three stages in one paragraph and lists the top risks in plain language. The limitations section states that no credential access or destructive action occurred and that the controller was never tested.

## Remediation and Verification

Build a roadmap ordered by risk and effort. Each row names an action, an owner role, an affected asset, a stage, and a read only verification method. Verification for a header change repeats the same `curl -I` request. Verification for a share change repeats the same `smbclient -L` command.

## Cleanup

Close tools and sessions per stage. Reset the web container and restore virtual machine snapshots. Record snapshot names, reset command, and times. Do not clear logs. Verify baseline with read only checks and confirm the controller was not touched. Write the cleanup note.

## Common Pitfalls

Starting a stage before its decision is the most common error. Acting on a lead that needs a scope change is the second. Mixing evidence across stage folders is the third. Omitting per stage limitations is the fourth. Presenting three separate reports instead of one ranked list is the fifth.

Learners also forget to date decision entries. Always include the time.

## Discussion Questions

1. Why does each stage need a written decision before it starts?
2. What is the difference between a lead and a finding in a staged assessment?
3. How does a scope change request protect the tester?
4. Why keep evidence in separate stage folders?
5. How does a consolidated ranking help the client?

## Why the Method Works

A multi stage assessment assessment works because each observation narrows the next question. You start with an authorization boundary, then collect facts, then interpret those facts, and only then decide what to report. The target `192.168.56.70` is in a lab, so every fact you collect is reproducible. In a real engagement the same order protects the client from unnecessary traffic and protects you from claims you cannot support.

The first principle is that a tool output is not a conclusion. Nmap, a proxy, or a directory query returns data shaped by its own logic. A scanner may report a finding because a version string matched a rule. A proxy may show a request because the browser sent it. Your job is to state what the tool observed, compare it with a second source, and then decide whether a finding exists. This habit is the difference between a list of tool output and a professional assessment.

The second principle is that order creates evidence. Each stage produces a bounded evidence set and a decision entry. The next stage begins only after the decision is written. Consolidation joins the findings without merging different causes. When you follow that order, a reviewer can retrace your reasoning. When you skip a step, the report contains gaps that the reader must fill with assumptions. Assumptions are not evidence.

The third principle is that the smallest sufficient action is the best action. In the lab you can repeat a command, but in a real engagement every request creates logs and may affect service. A narrow query that answers the question is better than a broad sweep that produces noise. Prefer focused commands, record them precisely, and stop when the question is answered.

These three principles explain why this walkthrough uses native commands and read only checks. The lab is deliberately designed so you never need credential access, destructive payloads, or out of scope activity to reach a correct conclusion. If you feel that a step requires one of those, you have chosen the wrong method rather than found a necessary action.

## Command Flags in Detail

Before you run a command you should be able to explain every flag. The table below lists the flags used most often in this walkthrough. Keep a similar table in your own notebook and add a row for any new flag you use.

| Flag | Meaning and why it matters |
|---|---|
| `+short` | Return only DNS answers |
| `-sV` | Version detection in each stage |
| `-L` | List SMB shares in stage two |

Read the manual page for each tool before relying on its output. A flag that is harmless in one context can be intrusive in another. For example, a version probe sends extra packets and a broad port range increases scan time. In the lab these effects are small. On a production network they may matter.

A lead that suggests deeper access is not permission. An out of scope host that appears in output is not a target. A stage one banner is not a stage three finding.

Another detail is output format. Tools change their output between releases. Record the tool version with every evidence set. If a reviewer runs a newer version and sees different formatting, the version record explains the difference. Never rewrite captured output to make it look cleaner. Put interpretation in a separate note instead.

Finally, remember that a command is evidence only when it is tied to a target and a time. Write the full command line, the target address, and the session time into the activity log. A command without those details cannot be reproduced by a reviewer.

## Troubleshooting and False Signals

Things will not always go as expected. The lab may be misconfigured, a service may be stopped, or a tool may return an unfamiliar error. The correct response is to record the observation and investigate within the activity list. Do not guess and do not broaden the scope.

If a stage target is down, verify the address and routing. If a decision note is missing, write it before continuing. If evidence folders become mixed, standardize naming before consolidation.

A false signal is a result that looks meaningful but is not. A repeated banner line is not two findings. A refused query is not an empty result. A service name from a port number is not proof of software. A default route is not proof of internet access. Each of these errors turns a careful assessment into a misleading report. When you see one of these patterns, write what actually happened instead of what you expected.

Another common source of error is state drift between sessions. If you split the assessment across two days, the lab may have been reset. Compare the current output with your earlier baseline before continuing. If they disagree, restore the documented snapshot and repeat the observation. Record that you did so.

When a command fails, capture the error. Do not suppress standard error in evidence files. An error message often explains the failure and becomes part of the interpretation. A clean looking evidence file that hides a failure is worse than a messy one that tells the truth.

## Defensive View and Retest

Every technique in this walkthrough has a defensive counterpart. Understanding that side helps you write recommendations that an administrator can actually apply.

Stage gates are a governance control. They keep scope explicit and produce a record of why each action was authorized. A reviewer can check the decision log against the activity log.

A good recommendation names three things. It names the affected asset, the change that removes the risk, and a read only check that proves the change worked. Without the asset the owner cannot find it. Without the change the note is advice rather than a task. Without the check nobody can verify completion.

The retest is a separate authorized activity. Even in a lab you should write a short retest note that lists the checks you will repeat. A retest uses the same harmless commands as the original assessment. It does not use new access or new payloads. After remediation in any stage, repeat only the read only check tied to that finding. Record the retest under the correct stage in the consolidated report.

The executive summary should not contain the retest details. It should say that remediation was recommended and that verification is planned. The technical appendix carries the exact checks. This separation keeps the summary readable for a manager while preserving detail for an engineer.

Finally, report limitations honestly. State what was not tested, which accounts were not used, and which settings could not be read. A short limitations section builds more trust than an aggressive claim that everything was checked.

## Evidence Quality Checklist

Before you finish, check the evidence set against this list. A reviewer will apply the same questions.

- Does every finding cite a raw file that exists in the evidence folder?
- Does every raw file name the target, the tool, and the topic?
- Does every interpretation note state the command, the target, and the time?
- Is there exactly one measured result per evidence file?
- Are tool versions recorded somewhere in the package?
- Are session values, tokens, and credential-like strings absent from the report?
- Is the activity log complete for the multi stage assessment work on `192.168.56.70`?
- Does the limitations section match what the evidence actually shows?

If any answer is no, fix the package before delivering the report. A single uncited claim can cause a reviewer to doubt the whole assessment. A small, clean evidence set is stronger than a large folder of unexplained output.

Keep the original captured files unchanged. If you need to annotate, write a separate interpretation note. If you need to redact a value, create a redacted copy and keep the original inside the lab. This preserves the chain of custody for the multi stage assessment observations.

## Worked Severity Example

Severity is where many learners overstate results. Use a fixed routine. First state the affected asset. Second state the precondition. Third state the observation. Fourth state the impact. Only then choose a CVSS v4.0 Base vector.

A finding from a staged assessment names its stage, asset, precondition, observation, impact, and evidence. Do not raise severity because a finding appears in several stages. Different causes stay separate.

Remember the current CVSS v4.0 rules. Attack Requirements is a Base metric. User Interaction uses Passive or Active values. Scope is retired, and impact is split between the vulnerable system and subsequent systems. Do not reuse a vector from an older report without checking it against the current specification.

Write the justification in words next to the vector. A vector alone does not tell a reader why each metric was chosen. If a metric depends on a lab condition that would not exist in production, say so. Business context is separate from the technical score. A low severity finding on a critical business system may deserve earlier attention than a medium finding on an isolated test host.

This routine keeps the multi stage assessment findings proportional. It also makes them useful. An administrator can read the precondition and understand exactly when the issue matters. That is more valuable than a dramatic label with no supporting detail.

## Cross-References

- Matching scenario: [[Multi-Stage-Corporate-Lab-Scenario]]
- Governance: [[Pre-engagement-Activities]], [[Scope-Definition]], [[Scope-Change-Request-Template]]
- Reporting: [[Risk-Prioritization-Report]], [[Findings-Structure]]

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) - NIST. 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification](https://www.first.org/cvss/v4.0/) - FIRST. 2023. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/latest/) - OWASP. Accessed 2026-11-26.
- [MITRE ATT&CK Framework](https://attack.mitre.org/) - MITRE. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) - CISA. Accessed 2026-11-26.
