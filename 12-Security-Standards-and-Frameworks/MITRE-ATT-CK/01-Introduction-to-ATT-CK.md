---
title: "Introduction to MITRE ATT&CK"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - fundamentals
  - adversary-behavior
  - threat-model
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Introduction to MITRE ATT&CK

> [!info]+ Key idea
>
> MITRE ATT&CK is a public knowledge base that describes what adversaries do before, during, and after an intrusion. It helps defenders name behavior, choose telemetry, and discuss detection without claiming that a named technique makes an environment safe.

## Introduction

MITRE ATT&CK is a curated catalog of real adversary behavior. ATT&CK stands for Adversarial Tactics, Techniques, and Common Knowledge. The catalog is maintained by The MITRE Corporation, a nonprofit organization that works on systems engineering and security research. The Enterprise collection covers traditional IT environments such as Windows, Linux, macOS, cloud, containers, and network devices.

The main purpose of ATT&CK is to give defenders a shared language. Before a common catalog existed, two teams could describe the same intrusion in completely different words. A shared vocabulary makes threat reports, detection rules, purple team exercises, and gap reviews easier to compare. ATT&CK does not tell an organization what to buy. It tells the organization what behavior is possible and what evidence could reveal it.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.

This note introduces the model. Later notes in this domain explain the history, the object structure, the matrices, the data model, the tactics, and the automation. Read this note first if you are new to the domain.

## Background and Evolution

The first public ATT&CK release appeared in 2018. It grew out of MITRE work on adversary behavior and on ways to describe lateral movement. Early releases focused on enterprise systems. Later releases added mobile and industrial control system collections, plus information about groups, software, campaigns, and mitigations.

The catalog follows a major.minor version scheme. A major release usually adds new content. A minor release usually corrects data. The verified current release is v20.1, published on 13 October 2026. In that release the official Enterprise matrix contains fifteen tactics. Older study material often lists fourteen. The difference comes from a reorganization of the older Defense Evasion area into Stealth and Defense Impairment.

ATT&CK is freely available. MITRE publishes the website, the STIX data files, and tools that consume the data. Anyone can read a technique page without a license. The MITRE trademark rules still apply when a third party uses the name in a product or publication.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Tactic | The adversary's goal for an action, such as gaining initial access or stealing data. |
| Technique | A general method used to reach a tactic, such as phishing or credential dumping. |
| Sub-technique | A more specific variant of a technique, identified by a decimal suffix. |
| Procedure | A concrete, observed use of a technique by a real adversary. |
| Matrix | A grid that places techniques under tactics for a platform or domain. |
| Data component | A specific property or event that a sensor can record. |
| Detection strategy | A high-level approach for detecting a technique. |
| Analytic | Platform-specific detection logic that implements part of a strategy. |
| Mitigation | A defensive option that reduces the chance or impact of a technique. |
| STIX | Structured Threat Information Expression, a JSON format for exchanging cyber threat information. |

The distinction between tactic and technique matters in daily work. A firewall block is not a tactic. It is a control. Gaining a foothold in the network is a tactic. Phishing is a technique that can serve that tactic. When you write a report, keep the goal separate from the method so that a reader can see both.
A sub-technique narrows a technique without creating a new top-level idea. For example, command and scripting interpreters appear on many platforms. Specific interpreters become sub-techniques. This structure lets a team measure coverage at a coarse level and then dig into the details when needed.
A procedure is the most concrete layer. It comes from incident reports, threat research, or red team exercises. Procedures change quickly because adversaries adapt. Techniques change more slowly. This is why detection engineering should start from behavior rather than from one tool or one indicator.

## Architecture and Structure

ATT&CK is a set of connected objects, not a simple list. The model links behavior to evidence and to defensive options. The diagram below shows the main layers.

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
| Matrices | Organize tactics and techniques for a domain such as Enterprise. |
| Tactics | State the why of a technique. |
| Techniques and sub-techniques | State the what and the how of adversary behavior. |
| Procedures | Record specific observed uses of a technique. |
| Data components | Describe the evidence needed to see a behavior. |
| Detection strategies | Group analytics into a coherent detection approach. |
| Analytics | Give platform-specific logic and mutable elements. |
| Mitigations | Describe defensive options linked to techniques. |
| Groups and software | Add attribution context to observed behavior. |
| Campaigns | Connect related activity over time. |

Each object has an identifier. Tactic identifiers start with TA, technique identifiers with T, mitigation identifiers with M, group identifiers with G, software identifiers with S, detection strategies with DET, and analytics with AN. In v20.1, data sources are deprecated, and detection guidance is expressed through detection strategies and analytics that reference data components. Always use the identifier in notes and tickets. Names can be renamed in a later release; identifiers are more stable, though even they can be revoked when content moves.

## How It Works in Practice

A defender uses ATT&CK in a repeating loop. The steps below show a practical first pass.

1. Define a question: Decide what you want to learn, for example: can we see credential dumping on Linux?
2. Pick the domain: Choose Enterprise, Mobile, or ICS. This note focuses on Enterprise.
3. Find the tactic: State the adversary goal in one sentence.
4. Find the techniques: Select a small set of technique identifiers that match the behavior.
5. List evidence: Read the analytic references and name the data components required.
6. Check sensors: Compare the required components with what the environment actually collects.
7. Design detection: Write a detection strategy and at least one platform analytic.
8. Review limits: Record what the detection cannot see and add it to a gap list.

### Synthetic incident example

A fictional company named Northstar Labs finds an alert on a Linux server. An unknown process read `/etc/shadow` and then opened an outbound HTTPS connection. An analyst maps the local account enumeration to T1087 and the credential file access to a credential access technique such as T1003. The outbound connection maps to T1071. The analyst does not stop at the mapping. She asks which data components would prove the sequence: process execution with command line, file access events, and network connection records. She discovers that file access auditing is disabled on that server. The gap is more important than the alert, because the same gap would hide a future intrusion.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Process creation. Shows the parent process, child process, command line, and user context for execution and scripting behavior. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use File access and creation. Shows reads of sensitive files, drops of new binaries, and changes to configuration files. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Authentication logs. Shows logon attempts, failures, and privilege changes across local and domain systems. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Network flow and DNS. Shows destinations, volumes, timing, and name resolution patterns for command and control. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Registry and configuration change. On Windows, shows persistence and defense changes; on Linux, check shell startup files and service definitions. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Cloud control plane logs. Shows identity, API calls, and resource changes in cloud environments. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

ATT&CK does not supply a finished detection rule. It supplies the behavior model and references to detection guidance. A detection engineer converts that guidance into rules for a specific platform.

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

Approach 1 is Behavior chaining. Correlate several small events, such as a shell command followed by a sensitive file read and an outbound connection. A single event is often benign; the chain is suspicious. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Baseline deviation. Compare a process or account with its normal pattern. A new parent-child relationship or a rare destination can be a strong signal. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Known suspicious command lines. Match command patterns associated with a technique. Keep these rules narrow and version them, because adversaries change syntax quickly. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Data component validation. For each technique, verify that every required data component is collected. Missing telemetry is a detection gap, not a clean result. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Purple team testing. Run a safe emulation in a lab, confirm which alerts fire, and record the ones that do not. Test the sensor as well as the rule. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Asset and account inventory. Know what systems and identities exist so that anomalous behavior can be recognized. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Least privilege. Reduce the number of accounts that can perform sensitive actions. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Application control. Limit which binaries and scripts may run on endpoints. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Centralized logging. Collect logs off-host so that an adversary cannot erase all evidence locally. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Patch and configuration management. Remove common exploitation paths and reduce drift. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Incident response planning. Prepare playbooks that map observed techniques to containment steps. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Name the layers: Take a threat report and highlight every tactic, technique, and procedure. Do not use a vendor name as a technique.
2. Build a small matrix: List five techniques under two tactics and add one data component for each.
3. Find a gap: Pick one technique and check whether your lab collects the evidence needed to detect it.
4. Write a detection strategy: Describe the approach in plain language before writing any query.
5. Review a version change: Compare one technique page in two ATT&CK releases and record what changed.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Load the official Enterprise ATT&CK STIX data and print a short list of technique identifiers and names. This gives a verifiable local index instead of relying on memory.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack.json` file from the MITRE ATT&CK STIX data repository. No third-party package is required. Download the file from the official repository into a local folder. Store no credentials in the script.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

DATA = Path(__file__).parent / "enterprise-attack.json"
bundle = json.loads(DATA.read_text(encoding="utf-8"))

rows = []
for obj in bundle["objects"]:
    if obj.get("type") != "attack-pattern":
        continue
    if obj.get("revoked") or obj.get("x_mitre_deprecated"):
        continue
    ext = obj.get("external_references", [])
    tid = next((r.get("external_id") for r in ext
                if r.get("source_name") == "mitre-attack"), None)
    if tid:
        rows.append((tid, obj["name"]))

for tid, name in sorted(rows)[:10]:
    print(f"{tid}\t{name}")
print(f"techniques listed: {len(rows)}")
```

### How the code works

The script reads the STIX bundle as JSON. It keeps only `attack-pattern` objects that are neither revoked nor deprecated. The MITRE external reference holds the public identifier. Sorting the identifiers gives stable output. The printed count is a property of the local file, so it must not be quoted as a universal fact without naming the file version.

### Execution

Save the file as `list_attack_techniques.py` next to `enterprise-attack.json`, then run `python list_attack_techniques.py` from a lab folder.

### Expected output format

Tab-separated lines with an identifier and a name, followed by a count line. The exact lines depend on the downloaded release. Treat the output as illustrative until you run the script yourself.

### Error handling

If the file is missing, Python raises FileNotFoundError. If the JSON is truncated, json.loads raises JSONDecodeError. Check the file path and re-download the bundle. If no rows print, confirm that the file is the Enterprise collection and not an empty placeholder.

### Security considerations

The script reads a local public file and prints public identifiers. It makes no network calls and stores no secrets. Run it on a lab workstation with a normal user account.

### Limitations

The script lists top-level and sub-technique identifiers together. It does not resolve tactics, platforms, or analytics. It also does not check that the file is v20.1; verify the version from the official version history page before you use the count in a report.

### Testing method

Run the script twice. The two outputs must be identical. Then change the slice from `[:10]` to `[-10:]` and confirm that different identifiers print. Mark the result NOT_TESTED until you have executed it.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. MITRE ATT&CK is a public knowledge base that describes what adversaries do before, during, and after an intrusion. It helps defenders name behavior, choose telemetry, and discuss detection without claiming that a named technique makes an environment safe. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For process creation, record the following: Shows the parent process, child process, command line, and user context for execution and scripting behavior. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For file access and creation, record the following: Shows reads of sensitive files, drops of new binaries, and changes to configuration files. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For authentication logs, record the following: Shows logon attempts, failures, and privilege changes across local and domain systems. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For network flow and dns, record the following: Shows destinations, volumes, timing, and name resolution patterns for command and control. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For registry and configuration change, record the following: On Windows, shows persistence and defense changes; on Linux, check shell startup files and service definitions. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For cloud control plane logs, record the following: Shows identity, API calls, and resource changes in cloud environments. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Behavior chaining: Correlate several small events, such as a shell command followed by a sensitive file read and an outbound connection. A single event is often benign; the chain is suspicious. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Baseline deviation: Compare a process or account with its normal pattern. A new parent-child relationship or a rare destination can be a strong signal. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Known suspicious command lines: Match command patterns associated with a technique. Keep these rules narrow and version them, because adversaries change syntax quickly. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Data component validation: For each technique, verify that every required data component is collected. Missing telemetry is a detection gap, not a clean result. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Purple team testing: Run a safe emulation in a lab, confirm which alerts fire, and record the ones that do not. Test the sensor as well as the rule. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

ATT&CK works best as an index into evidence. A team that stops at mapping produces a colored matrix without improving detection. A team that uses the mapping to ask about sensors finds concrete gaps. The difference is operational, not academic.

At scale, mapping must be automated. Threat intelligence reports change faster than a manual spreadsheet can follow. Scripts can extract candidate technique identifiers from text, but a human must confirm each one. Automated extraction is a search aid, not an analytical conclusion.

ATT&CK is used by red teams, blue teams, threat intelligence analysts, auditors, and educators. Each group uses a different slice of the same catalog. A red team may select a chain of techniques for an emulation. A blue team may select data components. An auditor may ask for evidence that a detection exists. These uses are compatible only when everyone states which version and which domain they mean.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Asset and account inventory | A dated record showing: Know what systems and identities exist so that anomalous behavior can be recognized. |
| Least privilege | A dated record showing: Reduce the number of accounts that can perform sensitive actions. |
| Application control | A dated record showing: Limit which binaries and scripts may run on endpoints. |
| Centralized logging | A dated record showing: Collect logs off-host so that an adversary cannot erase all evidence locally. |
| Patch and configuration management | A dated record showing: Remove common exploitation paths and reduce drift. |
| Incident response planning | A dated record showing: Prepare playbooks that map observed techniques to containment steps. |



Review point 1: watch for ATT&CK is not a complete framework. It does not cover every possible behavior, and it does not prescribe a control program. Use it with a risk framework and a control framework. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Coverage does not prove security. A marked technique means that someone considered it. It does not prove that a sensor works, that an alert was tuned, or that an analyst responded. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Techniques are not malware. A technique is a behavior class. Many tools can implement the same technique, and one tool can implement several techniques. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for The catalog lags new behavior. Adversaries invent new procedures between releases. A missing technique is not proof that a behavior is harmless. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Versions change. Identifiers can be revoked or renamed. Always record the version used for a mapping. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Attribution is uncertain. Group and software mappings reflect public reporting. Treat them as hypotheses with confidence levels, not as legal conclusions. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: ATT&CK is not a complete framework. It does not cover every possible behavior, and it does not prescribe a control program. Use it with a risk framework and a control framework. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Coverage does not prove security. A marked technique means that someone considered it. It does not prove that a sensor works, that an alert was tuned, or that an analyst responded. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Techniques are not malware. A technique is a behavior class. Many tools can implement the same technique, and one tool can implement several techniques. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: The catalog lags new behavior. Adversaries invent new procedures between releases. A missing technique is not proof that a behavior is harmless. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Versions change. Identifiers can be revoked or renamed. Always record the version used for a mapping. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Attribution is uncertain. Group and software mappings reflect public reporting. Treat them as hypotheses with confidence levels, not as legal conclusions. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[02-MITRE-and-ATT-CK-History]] [[03-Tactics-Techniques-and-Procedures]] [[05-Data-Sources-and-Data-Components]] [[06-Detection-Strategies-and-Mitigations]] [[08-ATT-CK-Matrices-and-Structure]] [[10-STIX-and-TAXII]] [[36-ATT-CK-Limitations]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

ATT&CK gives defenders a shared vocabulary for adversary behavior. Use it to name what happened, to identify the evidence that would reveal it, and to record gaps. Keep it separate from control frameworks and never treat coverage as proof of security.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Get Started](https://attack.mitre.org/resources/get-started/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data Repository](https://github.com/mitre-attack/attack-stix-data) — MITRE or project documentation. Accessed 2026-11-27.