---
title: Allowed and Prohibited Activities
aliases:
  - Permitted and Prohibited Testing
  - Activity Rules
tags:
  - penetration-testing
  - rules-of-engagement
  - techniques
  - prohibitions
type: concept
category: Core Rules of Engagement
difficulty: intermediate
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Allowed and Prohibited Activities

> [!info]+ Key idea
>
> The rules document must separate what testers may do from what they may not do. Allowed activities are listed with their limits, and prohibited activities are named explicitly. A technique that is not listed is not allowed.

> [!warning]+ Authorization boundary
>
> Practice only in an isolated lab or on systems with written permission. Never perform destructive, denial of service, credential harvesting, or third party targeting activity outside an approved lab.

---

## Why an Activity List Matters

A scope list says where a tester may go. An activity list says what the tester may do there. Both are needed because a safe target can be harmed by an unsafe technique. An approved web server can be taken offline by a flood of requests. An approved database can be damaged by a careless write. An approved application can expose personal data when a tester captures too much. The target alone does not determine safety.

Activity lists also set expectations. The client knows what to prepare. If authenticated testing is allowed, the client provides accounts. If fuzzing is allowed, the client may restore a clean snapshot first. If social engineering is allowed, the client may brief a small group of staff. Without a list, each side guesses, and guessing produces surprises during the engagement.

The list has a second function as evidence. When a tester follows the list, the activity log can be compared with it line by line. Any action not on the list is a deviation. This makes review straightforward and keeps the tester honest. Professional testing relies on that kind of checkability.

---

## Fundamentals: What Belongs on Each List

### Allowed activities

Allowed activities are usually grouped by phase. The table below shows a typical set for a lab or a standard application assessment.

| Phase | Typical allowed activities | Common limits |
|---|---|---|
| Reconnaissance | Passive OSINT, DNS queries, certificate data | No contact with unlisted hosts |
| Enumeration | Port scanning, service version checks, banner reading | Slow timing and agreed hours |
| Vulnerability analysis | Authenticated and unauthenticated scanning, manual checks | No denial of service scripts |
| Exploitation validation | Controlled proof of concept against known weaknesses | No destructive payloads |
| Privilege analysis | Local inspection on approved systems | No provider layer access |
| Post-access assessment | Read only review of reachable data | No data copying or credential reuse |
| Evidence collection | Screenshots and minimal log excerpts | Classification and TLP labels |
| Cleanup | Removal of test artifacts on approved systems | Restore from snapshot |

Each entry should be written in plain language plus a precise limit. A line that says scanning is allowed is too broad. A line that says TCP service version scanning at a slow rate against listed hosts during the window is checkable.

### Prohibited activities

Prohibited activities name what must never happen. The list varies by engagement, but most documents include the following categories.

- Denial of service, distributed denial of service, and simulated denial of service without separate approval.
- Destructive payloads, file deletion, database modification, and anything that changes production data.
- Credential harvesting, password cracking against real accounts, and reuse of discovered credentials on other systems.
- Installation of persistent access mechanisms on systems that are not dedicated lab machines.
- Attacks against third parties, including providers, neighboring tenants, customers, and unrelated domains.
- Social engineering and physical testing without separate written authorization.
- Log deletion, monitoring evasion, and hiding test activity from defenders.
- Outbound exploitation from cloud resources where the provider forbids it.
- Any technique that creates risk to safety, such as attacking industrial control systems or medical devices.

The list should also include a catch-all statement: any activity not explicitly permitted is prohibited. This closes gaps when a new technique appears during the engagement.

### The relationship to scope

Scope and activity rules must be read together. An in-scope host permits only the activities on the allowed list. A permitted technique applies only to in-scope assets. A tester who checks one list and ignores the other will make mistakes. [[In-Scope-and-Out-of-Scope-Assets]] covers the asset side in detail.

---

## Core Theory: Why Limits Exist

### Harm to availability

The most immediate risk is loss of availability. Many tools can overwhelm a service without intending to. A high speed scan can exhaust connection tables. A fuzzer can crash a parser. A brute force tool can lock accounts. A crawler can generate expensive database queries. None of these require malice. They are side effects of intensity.

Rate limits and timing controls manage this risk. A tester sets a maximum request rate and a maximum concurrency. A timing template in a scanner controls packet speed. A web testing tool can be limited to one request at a time. The limits are written into the rules so that they are part of permission, not a matter of tester convenience.

### Harm to confidentiality

Testing can expose data that the tester should not hold. A response body may contain personal information. An error message may reveal a secret. A directory listing may expose documents. The activity list controls how the tester reacts. It may permit recording that a sensitive response exists while prohibiting copying the response. It may permit capturing a screenshot with private details redacted. [[Data-Handling-and-Privacy]] and [[Credential-Handling]] explain the handling rules.

### Harm to integrity

Integrity harm means changing data or configuration. Some tests require writes, such as uploading a harmless test file to verify an upload control. The rules should permit this only on a dedicated test system or a restored snapshot. A tester must never assume that a change is harmless. A single UPDATE statement without a WHERE clause can alter an entire table. A test file with an unexpected extension can be executed by the server.

### Harm to third parties

Activity can cross from the client to other parties. A reflected attack can use a third party service. A phishing simulation can send mail through a provider and violate its terms. A scan of a shared host can affect other tenants. Provider policies often prohibit specific activities even when the client agrees. AWS, for example, prohibits denial of service, DNS zone walking, subdomain takeover, and request flooding. Microsoft prohibits accessing data you do not own, using credentials that are not your own, denial of service, and post-compromise actions beyond an initial proof of concept. A tester must check the current provider policy before finalizing the activity list.

---

## Technical Internals: Writing Testable Rules

### Turning intent into limits

An activity rule is useful only if it can be checked. The transformation from intent to limit follows a pattern.

1. Name the technique in standard terms.
2. Name the target category it applies to.
3. State the maximum intensity or rate.
4. State the time window.
5. State what evidence is captured.
6. State the stop condition if the technique causes an effect.

For example, the intent we want to check whether the login form can be bypassed becomes: controlled authentication tests using supplied test accounts, against the listed application only, during the agreed window, at no more than twenty requests per minute, recording only response codes and redacted screenshots, stopping immediately if the application becomes unresponsive.

### Illustrative activity matrix

The following matrix is fictional and uses reserved addresses.

```text
Activity                         Allowed  Limit
Passive DNS and certificate data Yes      listed domain only
TCP service version scanning     Yes      100 packets per second
Web path enumeration             Yes      20 requests per second
Automated vulnerability scan     Yes      approved profiles only
Denial of service                No       none
Credential stuffing              No       none
Destructive payload              No       none
Social engineering               No       separate authorization required
Physical entry                   No       separate authorization required
Third party integration testing  No       not in scope
```

A matrix is easier to review than a long paragraph. It also makes omissions visible. If a technique that the client expects is missing, the gap appears as a blank row.

### Tool configuration from the matrix

The matrix should drive tool settings. The illustrative command below is NOT_TESTED and stays inside a lab.

```bash
nmap -sV -T2 --max-rate 100 -iL lab-targets.txt --excludefile lab-excludes.txt -oN activity-scan.txt
```

The `-sV` flag requests service version detection, which appears as allowed in the matrix. The `-T2` flag selects a slow timing profile. The `--max-rate` flag caps packets per second at the matrix limit. The `-iL` flag loads approved targets, and `--excludefile` loads exclusions. The `-oN` flag saves output. Expected output is a text file listing observed services. Common errors include a rate value that the tool rejects and a stale target file. If a tool cannot honor a rate cap, do not use it in that engagement. Defensively, a bounded scan produces a clean signal for monitoring.

---

## Mermaid: Activity Authorization Flow

The diagram shows how a tester decides whether a proposed technique may be used. The checks are ordered so that a prohibited technique is rejected before any target is considered.

```mermaid
flowchart TD
  A["Proposed technique"] --> B{"On prohibited list"}
  B -->|Yes| C["Do not perform"]
  B -->|No| D{"On allowed list"}
  D -->|No| C
  D -->|Yes| E{"Target in scope"}
  E -->|No| C
  E -->|Yes| F{"Intensity within limits"}
  F -->|No| C
  F -->|Yes| G{"Window active"}
  G -->|No| C
  G -->|Yes| H{"Provider rules allow it"}
  H -->|No| C
  H -->|Yes| I["Perform and log"]
  I --> J{"Unexpected impact"}
  J -->|Yes| K["Stop and report"]
  J -->|No| L["Continue"]
```

The catch-all rule is represented by the second decision. If a technique is not on the allowed list, the answer is no even when it is not on the prohibited list. This prevents a gap from becoming permission.

---

## Historical Context and Standards

Activity lists became detailed after several well known failure patterns. Aggressive scans caused outages at organizations that had granted permission. Web fuzzers deleted data through unintended requests. Password tools locked real user accounts. Phishing simulations reached employees who had not been briefed. Each pattern produced a new clause in professional documents.

Standards and providers codified the lessons. NIST SP 800-115 discusses the benefits and limitations of different technical techniques and recommends choosing them according to the objective and the constraints. OWASP WSTG describes test activities in a structured way and expects them to be agreed before testing. FIRST TLP version 2.0 added handling labels for the information produced. Cloud providers published explicit prohibited activity lists that sit above customer permission.

### Comparison of activity control styles

| Style | How it works | Strength | Weakness |
|---|---|---|---|
| Narrative prose | Paragraph describing allowed work | Flexible | Hard to check |
| Allow list | Explicit list of permitted techniques | Clear and auditable | Must be updated for new techniques |
| Deny list | Explicit list of prohibited techniques | Captures known dangers | Misses unlisted dangers |
| Matrix | Technique rows with limits | Best balance | Needs careful maintenance |
| Framework based | Reference to a standard test method | Efficient for experts | Not readable by all clients |

A matrix plus a catch-all rule is the strongest practical choice. It names what is allowed, names what is forbidden, and closes the gap between them.

---

## Legal and Regulatory Context for Prohibitions

Prohibitions are not arbitrary. Many reflect laws that apply regardless of what the client wants. Understanding the reason helps a tester refuse an unsafe request with confidence.

Computer misuse statutes are the clearest example. Access without authorization, exceeding authorized access, and impairing a protected system are offenses in many jurisdictions. A denial of service attack is harmful even when the target is the client's own system, because it can affect customers and shared infrastructure. A tester who argues that the client said yes may still face legal consequences if the method was prohibited by law or by a provider.

Privacy law shapes the confidentiality prohibitions. Rules about personal data limit collection, storage, and transfer. A test that captures a full database extract may breach those rules even if the tester only wanted to prove access. The minimum necessary principle applies: collect the smallest amount of data that supports the finding. Sector rules add more duties for health data, payment card data, and financial records. The activity list should name which data classes are in scope and which handling rules apply.

Contract and provider terms form the third layer. A client cannot authorize an action that its own contract with a provider forbids. This is why activity lists are checked against provider policies at planning time and again before any simulated event. AWS requires a simulated event form at least two weeks in advance for activities such as phishing, malware testing, and command and control hosting. Microsoft prohibits post-compromise actions beyond an initial proof of concept. These are hard boundaries, not preferences.

### The duty to refuse

A tester has a professional duty to refuse an activity that is outside the agreed limits or unlawful. Refusal is not a failure of service. It is the correct response to a request that cannot be fulfilled safely. The professional response states that the activity requires a written change and explains which rule prevents it. If the client insists, the tester can offer a safe alternative, such as testing a restored copy in an isolated environment. Never proceed informally while waiting for a decision.

---

## Detailed Activity Examples

The following examples show how an activity rule becomes a concrete test step. They use reserved addresses and contain no real data.

### Example one: service enumeration

The matrix permits service version scanning at a maximum of one hundred packets per second against two lab hosts. The tester writes the two addresses into a target file, sets the rate cap, disables scripts that could crash services, and runs the scan during the window. The output is saved. The activity log records the command, the rate, the excluded address, and the window check. This is a complete, checkable event.

### Example two: web path discovery

The matrix permits path enumeration at twenty requests per second. The tester configures the tool with a single thread and a delay, limits it to the approved base URL, and blocks redirects. During the run the tool reports a path that redirects to an unlisted host. The tester stops the tool, records the redirect as evidence, and does not follow it. The activity remains inside the boundary even though the discovery was interesting.

### Example three: authentication validation

The matrix permits authentication tests using supplied test accounts. The tester receives two accounts created for the exercise and uses only those. A password found in a configuration file is not used, because credential reuse is prohibited. The tester records that the configuration exposed a password and reports it without printing the value. This separates demonstrating a weakness from exploiting it beyond the allowance.

### Example four: validation of a known weakness

The matrix permits a controlled proof of concept against a known weakness on a restored snapshot. The tester confirms the snapshot exists, runs the smallest possible validation, and records the result. The tester does not install persistent access or move to another system. The snapshot is restored after the test. The activity demonstrates impact without expanding access.

---

## Operational Checklist for Each Tool Run

A short checklist keeps the activity list active during the engagement.

1. Identify the technique by its name in the matrix.
2. Confirm the matrix says allowed and note the limits.
3. Confirm that every target is in scope.
4. Set the rate or concurrency limit in the tool.
5. Disable scripts and features that are prohibited.
6. Confirm that redirects and links cannot leave scope.
7. Confirm that the window is active.
8. Start the activity log entry with the tool settings.
9. Run the tool and observe the result.
10. Stop immediately if an unexpected effect appears.
11. Save output with the correct classification and TLP label.

The checklist is short enough to use under pressure. It converts a document into behavior. In a lab, following it on every exercise builds the habit that client work requires.

---

## Review and Improvement

After the engagement, compare the activity log with the matrix. Every logged action should have a matching row. Every matrix row should have either a logged action or a note explaining why it was not performed. Gaps in either direction are reviewed. An action without a row is a deviation that must be reported. A row without an action may mean the plan was overly ambitious.

The review also asks which limits were close to being exceeded. If a rate cap was reached repeatedly, the plan may need a longer window. If a script was disabled often, the team may need a pre-approved tool profile. If a discovery tempted the tester to leave scope, the team may need a clearer change request process. These observations improve the next engagement.

### Lessons for the lab

A lab is the best place to practice activity discipline because mistakes have no external cost. Set a matrix, configure tools to match it, and deliberately test a boundary by attempting an action that the matrix prohibits in a safe way. For example, confirm that the tool refuses to scan the excluded address rather than relying on willpower. Then record what happened. This teaches that controls should be built into the setup, not left to memory.

---

## Worked Scenarios

### Scenario one: the default script

A vulnerability scanner has a script that checks a service for a denial of service condition. The script is enabled by default. The activity matrix prohibits denial of service. The tester disables the script before the scan and records the change. Had the tester left it enabled, a single scan would have breached the rules.

### Scenario two: the discovered credential

During a lab test, the tester finds a configuration file with a password. The activity list prohibits credential reuse on other systems. The tester records that a credential was exposed and does not attempt to log in anywhere with it. The finding is reported without the password value. [[Credential-Handling]] covers this case.

### Scenario three: the phishing request

The client asks for a phishing simulation. The activity matrix says social engineering requires separate authorization. The tester stops and requests the separate document. The campaign does not start until the document, the target group, and the provider approval are in place. [[Social-Engineering-Authorization]] explains the process.

### Scenario four: the cloud outbound test

A tester wants to run an outbound test from a cloud instance. The provider lists that service as prohibited for outbound testing. The tester moves the test to an approved service in the lab. The client's broader permission does not override the provider rule.

---

## Five Depth Levels Applied to Activities

1. Fundamentals. An activity list names permitted and prohibited techniques. Anything not permitted is prohibited.
2. Core theory. Limits exist to prevent harm to availability, confidentiality, integrity, and third parties. Intensity matters as much as technique.
3. Technical internals. Rules are written as techniques, target categories, rate caps, evidence rules, and stop conditions, then translated into tool configuration.
4. Practical implementation. Review the matrix before each tool run, configure limits, log the setting, and stop on unexpected impact.
5. Advanced practice. Programs maintain approved technique catalogs with pre-tested safe configurations and automatic enforcement in tool pipelines.

---

## Practical Implementation in an Authorized Lab

### Exercise: build and apply an activity matrix

1. Create an isolated lab network using `192.168.56.0/24`.
2. Write a matrix with four allowed activities and four prohibited ones.
3. Add the catch-all rule that unlisted activities are prohibited.
4. Configure a scanner with a rate cap matching the matrix.
5. Disable any script that could crash a service.
6. Run the scan against the two lab hosts.
7. Record the configured rate and the disabled scripts in the activity log.
8. Review the output to confirm that only expected services were probed.
9. Write a short note on what would have happened without the limits.

### Troubleshooting

- A tool ignores its rate cap. Stop using it in the lab until the setting is verified.
- A script appears with a dangerous default. Disable it and document the change.
- A client asks for a technique that is not listed. Request an amendment before acting.
- A technique causes a service to slow down. Invoke the stop condition immediately.
- A log entry cannot be matched to the matrix. Record the discrepancy and correct the log.

---

## Advanced Practice: Approved Technique Catalogs

Mature teams maintain a catalog of techniques that have been reviewed for safety. Each entry names the tool, the exact command profile, the preconditions, the maximum intensity, and the expected impact. Testers select entries from the catalog rather than inventing commands during an engagement. This reduces variation and makes review faster.

The catalog is version controlled. A new tool or a new version of an existing tool is tested in the lab before it is added. The review asks whether the tool has hidden features that perform prohibited actions, whether it respects exclusions, and whether it can be limited to the agreed rate. Tools that fail any check are excluded from use. AWS explicitly places this responsibility on the customer, stating that the customer must validate that a tool does not perform denial of service before using it against AWS assets.

Automation enforces the catalog. A pipeline reads the activity matrix and generates tool configurations. A validation step compares the generated configuration with the matrix and rejects any mismatch. Testers still perform a manual check, because a correct configuration can be pointed at the wrong target. The combination of automation and human review is the strongest control.

---

## Defensive Relevance and Detection

An activity list helps defenders interpret what they see. A slow scan with a known rate is expected. A flood of requests is not. When the tester shares the matrix with the security team, the team can write detection rules that distinguish the two. This turns the test into a measurement of monitoring quality.

The tester must not hide activity from monitoring. Log clearing and evasion are prohibited in most documents and are unlawful in many situations. The point of the test is to observe how defenses respond. A quiet test may be comfortable, but it gives the client little value. Detection and remediation belong in the exercise. [[Incident-Handling-During-Testing]] explains what to do if an alert fires unexpectedly.

---

## Common Mistakes and Misconceptions

- Assuming that all techniques in a tool are safe because the tool is popular.
- Treating a deny list as complete. Unlisted techniques remain prohibited under the catch-all rule.
- Omitting rate limits from the activity list.
- Allowing destructive payloads on a system that has no snapshot.
- Assuming that provider rules are the same as last year.
- Using a found credential on another system to prove impact.
- Running a phishing campaign under a general testing authorization.
- Failing to record the actual tool settings in the activity log.

---

## Summary

Allowed and prohibited activities form the behavioral boundary of an engagement. Write them as a matrix with techniques, target categories, intensity limits, evidence rules, and stop conditions. Add a catch-all rule so that unlisted techniques are prohibited. Translate the matrix into tool configuration and verify it before each run. Respect provider rules even when the client's permission is broader. The reusable rules document is [[Rules-of-Engagement-Template]].

## Related Notes

- [[Testing-Boundaries]]
- [[Denial-of-Service-Restrictions]]
- [[Cloud-Provider-Restrictions]]
- [[Credential-Handling]]
- [[Rules-of-Engagement-Template]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [AWS Customer Support Policy for Penetration Testing](https://aws.amazon.com/security/penetration-testing/) — Amazon Web Services. Accessed 2026-11-26.
- [Microsoft Security Testing Rules of Engagement](https://www.microsoft.com/en-us/msrc/pentest-rules-of-engagement) — Microsoft. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
