---
title: "Tactics, Techniques, and Procedures"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - tactics
  - techniques
  - procedures
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Tactics, Techniques, and Procedures

> [!info]+ Key idea
>
> Tactics state why, techniques state what, and procedures state how a specific adversary did it. Keeping these layers separate prevents a detection team from confusing a goal with a tool.

## Introduction

The tactic, technique, procedure structure is the core of ATT&CK. A tactic is a short goal such as discovery or exfiltration. A technique is a method that serves the goal. A procedure is a documented, real-world use of that technique.

This structure supports detection engineering because each layer answers a different question. The tactic tells an analyst what the adversary may do next. The technique tells the engineer which behavior to look for. The procedure provides concrete examples for testing.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

Military and intelligence traditions use the phrase tactics, techniques, and procedures to describe levels of adversary behavior. ATT&CK adopted the phrase and gave each level a precise role. Tactics are stable because goals change slowly. Techniques change more often. Procedures change fastest.

The Enterprise matrix places techniques in columns under tactics. A technique can appear under more than one tactic. Valid Accounts (T1078), for example, can support initial access, persistence, privilege escalation, and defense-related goals. This is not an error. It reflects the fact that one method can serve several goals.

Sub-techniques were added to handle detail without exploding the top-level list. A sub-technique identifier uses a decimal suffix, such as T1059.001 for a specific command shell variant. The top level remains useful for reporting, and the sub-technique level supports precise detection work.

In v20.1 the official Enterprise matrix has fifteen tactics. The older Defense Evasion column is represented by Stealth (TA0005) and Defense Impairment (TA0112). This vault uses fourteen study notes and covers both columns in the Defense Evasion note.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Tactic | A goal an adversary tries to achieve. |
| Technique | A general method used to achieve a goal. |
| Sub-technique | A specific variant under a technique. |
| Procedure | An observed instance of a technique used by an actor. |
| Tactic identifier | A TA number for a tactic. |
| Technique identifier | A T number for a technique or sub-technique. |
| Kill chain phase | The tactic name attached to a technique object in STIX data. |
| Behavior chain | Several techniques used in sequence. |
| Emulation | A controlled lab exercise that reproduces a procedure. |
| Procedure example | A short description of an observed action on a technique page. |

A kill chain phase in STIX data is the machine-readable link between a technique and a tactic. When a parser reads a technique object, it uses these phases to place the technique in a matrix. A technique with two phases appears in two columns.
A behavior chain is a sequence of techniques. Defenders favor behavior chains because they reduce false positives. A single PowerShell command may be normal administration. A PowerShell command followed by a credential file read and an unusual outbound connection is much less likely to be normal.
Emulation is not the same as malware execution. A safe emulation reproduces the behavior with benign scripts in an isolated lab. The goal is to test telemetry and analytics, not to deploy a real payload.

## Architecture and Structure

The three layers form a hierarchy. The diagram shows how a single observed action can be described at each level.

```mermaid
flowchart TD
A["Adversary behavior in the real world"] --> B["Tactics answer why"]
B["Tactics answer why"] --> C["Techniques answer what"]
C["Techniques answer what"] --> D["Sub-techniques answer how"]
D["Sub-techniques answer how"] --> E["Procedures answer who did it and when"]
E["Procedures answer who did it and when"] --> F["Data components record observable evidence"]
F["Data components record observable evidence"] --> G["Detection strategies describe an approach"]
G["Detection strategies describe an approach"] --> H["Analytics hold platform-specific logic"]
H["Analytics hold platform-specific logic"] --> I["Detections and alerts in the SOC"]
A["Adversary behavior in the real world"] --> J["Groups, software and campaigns add context"]
J["Groups, software and campaigns add context"] --> I["Detections and alerts in the SOC"]
K["Mitigations describe defensive options"] --> C["Techniques answer what"]
```

The diagram reads from top to bottom. Adversary behavior is the raw material. Tactics, techniques, sub-techniques, and procedures organize that behavior at increasing levels of detail. Data components and detection strategies describe what a defender can observe and how to look for it. Groups, software, and campaigns supply attribution context. Mitigations connect the same techniques to defensive options. No single box is complete on its own; each box answers a different question.

| Component | Responsibility |
| --- | --- |
| Tactic layer | Fifteen official Enterprise goals in v20.1. |
| Technique layer | Several hundred methods across Enterprise platforms. |
| Sub-technique layer | Variants that share a method but differ in execution. |
| Procedure layer | Observed examples from reporting and exercises. |
| Matrix view | Techniques arranged under tactics. |
| Detail view | One technique with procedures, data, and mitigations. |
| Detection view | Strategies and analytics linked to the technique. |
| Attribution view | Groups and software linked to procedures. |
| Navigation view | Layers that highlight selected techniques. |
| Automation view | STIX objects consumed by scripts. |

When you write a detection, work from the technique down to the procedure. When you write a report, work from the procedure up to the tactic. The direction matters. Starting from a tactic and guessing a technique leads to vague detection. Starting from a procedure and naming every possible tactic leads to an unreadable report.

## How It Works in Practice

A practical classification workflow follows.

1. Write one sentence: Describe the observed behavior without using a tool name.
2. Name the goal: Choose the tactic that best matches the goal.
3. Choose a technique: Search the official matrix for a method that matches.
4. Check alternatives: Look for a second plausible technique and explain why you rejected it.
5. Add a sub-technique: Use one only when the detail is verified.
6. Record confidence: State high, medium, or low confidence with a reason.
7. Add evidence: Name the data component that supports the classification.
8. Review after new information: Change the mapping when a log source adds detail.

### Synthetic incident example

A fictional incident shows why the layers matter. A help desk account opens an email attachment. A macro starts a scripting interpreter. The interpreter queries local groups, then copies a document archive to a temporary folder and uploads it to an unknown website. The analyst records four actions. The goal of the first action is execution (T1059). The group query is discovery (T1069). The archive step is collection (T1560). The upload is exfiltration over a web service (T1567). A procedure note adds that the archive used a built-in utility and the upload used an HTTPS POST. The detection engineer turns those details into a behavior chain rather than a single indicator.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Command line and script block. Reveals the interpreter and the commands it ran. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Process lineage. Shows the parent-child chain from email client to script interpreter. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Directory and group queries. Shows discovery of accounts and permissions. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use File creation in temporary paths. Shows staging of collected data. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Outbound web requests. Shows upload destinations and timing. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Identity context. Shows which account performed each step and whether it was privileged. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Each layer supports a different detection style. Tactics support hypothesis building. Techniques support rule design. Procedures support test cases.

```mermaid
flowchart TD
A["Choose a technique or tactic"] --> B["List required data components"]
B["List required data components"] --> C["Check sensor coverage per platform"]
C["Check sensor coverage per platform"] --> D["Write a detection strategy"]
D["Write a detection strategy"] --> E["Implement platform analytics"]
E["Implement platform analytics"] --> F["Test with synthetic events"]
F["Test with synthetic events"] --> G["Tune mutable elements and thresholds"]
G["Tune mutable elements and thresholds"] --> H["Deploy and measure true positives"]
H["Deploy and measure true positives"] --> I["Record gaps in a Navigator layer"]
I["Record gaps in a Navigator layer"] --> A["Choose a technique or tactic"]
```

The loop starts with a technique and ends with a gap list. The loop repeats because sensors, adversaries, and business systems all change. Record every assumption in the analytics so that a later analyst can tune it.

Common detection approaches for this topic follow.

Approach 1 is Tactic-level hypothesis. Ask what an adversary would want next and monitor for the corresponding class of behavior. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Technique-level rule. Implement analytics that match the behavior described by the technique. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Procedure-level test. Create a synthetic event that mimics the observed procedure and confirm the rule fires. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Multi-technique correlation. Link steps across tactics to catch low-signal actions that are harmless alone. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Confidence labels. Attach a confidence value to a mapping so that a reader knows how much weight to give it. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is User training. Reduce the chance that the first procedure succeeds. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Macro controls. Limit execution of embedded scripts from untrusted documents. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Privilege separation. Reduce what a compromised account can discover and collect. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Data loss controls. Make unusual uploads visible or blocked. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Endpoint telemetry. Record process lineage so the chain can be reconstructed. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Playbook mapping. Link each mapped technique to a response action. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Layer labeling: Label ten sentences from a threat report as tactic, technique, or procedure.
2. Dual-tactic technique: Find one technique that appears under two tactics and explain why.
3. Sub-technique check: Compare a technique page with its sub-techniques and note the difference in specificity.
4. Build a chain: Write a four-step behavior chain with a data component for each step.
5. Confidence review: Re-label a mapping after adding a new log source.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Store a small technique classification record in a structured format. A lab tool can validate the record and feed a coverage report.

### Prerequisites and dependencies

A text editor and a JSON validator. Use synthetic identifiers and values only. The example identifiers must be checked against the official v20.1 catalog before reuse.

### Complete code

The following block is complete. Copy it into a file before you run it.

```json
{
  "case_id": "SYNTH-2026-011",
  "catalog_version": "20.1",
  "steps": [
    {
      "observation": "script interpreter started from a mail attachment",
      "tactic": "execution",
      "technique_id": "T1059",
      "confidence": "high",
      "evidence_component": "Process Creation"
    },
    {
      "observation": "local group membership queried",
      "tactic": "discovery",
      "technique_id": "T1069",
      "confidence": "medium",
      "evidence_component": "Command"
    }
  ]
}
```

### How the code works

Each step records an observation, a tactic, a technique identifier, a confidence value, and the evidence component. The catalog version is stored once at the top. A parser can check every technique identifier against the official bundle and reject a record that uses an unknown value.

### Execution

Save the content as `classification.json` in a lab folder and validate it with `python -m json.tool classification.json`.

### Expected output format

A formatted copy of the JSON on standard output when the file is valid. A parse error with a line number when it is not.

### Error handling

A trailing comma causes a parse error. A missing field causes a validation error in a stricter tool. Fix the JSON before adding more steps.

### Security considerations

The record contains synthetic incident details. Do not put real usernames, customer data, or secrets into a mapping file that is shared with a team.

### Limitations

The schema is illustrative and not an official MITRE format. It does not represent every field that a real case management system needs.

### Testing method

Add a third step with a deliberately invalid identifier and confirm that your validator rejects it. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Tactics state why, techniques state what, and procedures state how a specific adversary did it. Keeping these layers separate prevents a detection team from confusing a goal with a tool. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For command line and script block, record the following: Reveals the interpreter and the commands it ran. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For process lineage, record the following: Shows the parent-child chain from email client to script interpreter. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For directory and group queries, record the following: Shows discovery of accounts and permissions. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For file creation in temporary paths, record the following: Shows staging of collected data. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For outbound web requests, record the following: Shows upload destinations and timing. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For identity context, record the following: Shows which account performed each step and whether it was privileged. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Tactic-level hypothesis: Ask what an adversary would want next and monitor for the corresponding class of behavior. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Technique-level rule: Implement analytics that match the behavior described by the technique. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Procedure-level test: Create a synthetic event that mimics the observed procedure and confirm the rule fires. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Multi-technique correlation: Link steps across tactics to catch low-signal actions that are harmless alone. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Confidence labels: Attach a confidence value to a mapping so that a reader knows how much weight to give it. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Procedure knowledge decays quickly. An adversary may use the same technique with a different command next month. Detection that depends only on the exact command string will fail. Detection that depends on the underlying behavior and the required data components is more durable.

Analysts often disagree about the correct tactic for an action. This is useful disagreement. It reveals that the action serves several goals. Record the primary tactic and list the secondary tactics. A coverage report can then show both views without hiding the ambiguity.

Attribution adds risk. A procedure in public reporting may be linked to a named group. That link is a claim with a source and a confidence level. It is not proof that the same group is in your environment. Use group names to find relevant procedures, not to assign blame.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| User training | A dated record showing: Reduce the chance that the first procedure succeeds. |
| Macro controls | A dated record showing: Limit execution of embedded scripts from untrusted documents. |
| Privilege separation | A dated record showing: Reduce what a compromised account can discover and collect. |
| Data loss controls | A dated record showing: Make unusual uploads visible or blocked. |
| Endpoint telemetry | A dated record showing: Record process lineage so the chain can be reconstructed. |
| Playbook mapping | A dated record showing: Link each mapped technique to a response action. |



Review point 1: watch for A technique is not a single command. The same behavior can appear in many tools and scripts. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Multiple tactics can be correct. Do not force a technique into only one column when reporting. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Sub-techniques can be uncertain. Use one only when the evidence supports the detail. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Procedures are samples. A published example does not list every variant. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Mapping is interpretation. ATT&CK does not decide which technique fits your incident. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Coverage is not outcome. A well-mapped incident can still end in a breach. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: A technique is not a single command. The same behavior can appear in many tools and scripts. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Multiple tactics can be correct. Do not force a technique into only one column when reporting. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Sub-techniques can be uncertain. Use one only when the evidence supports the detail. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Procedures are samples. A published example does not list every variant. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Mapping is interpretation. ATT&CK does not decide which technique fits your incident. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Coverage is not outcome. A well-mapped incident can still end in a breach. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[01-Introduction-to-ATT-CK]] [[04-Platforms-and-Domains]] [[07-Groups-Software-and-Campaigns]] [[09-Technique-Identifiers-and-Relationships]] [[33-Technique-Mapping-Workflow]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Tactics answer why, techniques answer what, and procedures answer how. Use the layers in both directions: procedures upward for reporting, techniques downward for detection. Record confidence and evidence with every mapping.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Get Started](https://attack.mitre.org/resources/get-started/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.