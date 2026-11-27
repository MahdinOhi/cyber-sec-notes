---
title: "Platforms and Domains in ATT&CK"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - platforms
  - domains
  - enterprise
  - mobile
  - ics
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Platforms and Domains in ATT&CK

> [!info]+ Key idea
>
> ATT&CK separates behavior into domains and platforms. Choosing the right domain and platform decides which matrix, techniques, and analytics apply to a system.

## Introduction

A domain is a broad technology area with its own matrix. ATT&CK publishes Enterprise, Mobile, and Industrial Control System domains. A platform is a specific environment inside a domain, such as Windows, Linux, macOS, IaaS, Containers, or Network Devices.

Domain and platform filters prevent false comparisons. A technique that applies to a phone does not automatically apply to a programmable logic controller. A detection analytic written for Windows cannot be copied to Linux without checking the underlying telemetry.

This note is written for a reader who may meet the topic for the first time. It defines each new term at the point of use. It then moves from structure to mechanisms, from telemetry to detection, and from practice to limits. The same vocabulary is used throughout the vault so that notes connect cleanly.



## Background and Evolution

The Enterprise domain was the first public collection. It covers endpoints, servers, cloud services, container platforms, and network infrastructure. The Mobile domain covers Android and iOS devices. The Industrial Control System domain covers control equipment used in factories, energy systems, and transport.

Each domain has its own tactics and techniques. Some names are shared, but the procedures differ. A lateral movement technique on a Windows network looks very different from movement between engineering workstations in a control environment.

Platforms are attached to technique objects. When an analytic is published, it declares the platform it targets. A detection engineer must match a platform before adopting an analytic. A cloud control plane log cannot be replaced by an endpoint process log; they answer different questions.

In v20.1 the Enterprise matrix contains fifteen tactics. The older Defense Evasion column is represented by Stealth and Defense Impairment. The Mobile and ICS matrices have their own tactic sets and must not be merged with Enterprise.

The current catalog version is ATT&CK v20.1, released on 13 October 2026. The version is verified from the official version history page. Always record the version when you map a detection or write a report, because identifiers, names, and structure change between releases.

## Core Terminology

Read the table before the rest of the note. Each term is used precisely below.

| Term | Meaning |
| --- | --- |
| Domain | A top-level collection with its own matrix. |
| Platform | A specific technology environment inside a domain. |
| Enterprise | The domain for IT systems, cloud, containers, and network devices. |
| Mobile | The domain for Android and iOS devices. |
| ICS | The domain for industrial control systems. |
| IaaS | Infrastructure as a Service, a cloud model with rented virtual machines. |
| SaaS | Software as a Service, a cloud model with hosted applications. |
| ESXi | A hypervisor product used to run virtual machines. |
| Control plane | The management interface of a cloud or virtualized environment. |
| Platform filter | A view that shows only techniques relevant to one environment. |

Cloud platforms need careful language. IaaS analytics use virtual machine and control plane logs. SaaS analytics use identity provider and application audit logs. Both are Enterprise, but the evidence is different. A team that owns only SaaS applications should not spend its first week building Windows process telemetry.
Containers add another boundary. A container is a packaged unit of software with shared operating system resources. A pod is a group of containers managed together. Evidence from a pod does not always show what happened on the host. Container and host telemetry must be correlated for techniques such as escape to host (T1611).
Network devices include routers, switches, and firewalls. Their analytics often rely on configuration changes and flow records rather than process creation. A detection written for a server endpoint will not observe a change to a router access list.

## Architecture and Structure

Domains and platforms form a two-level filter. The diagram shows how a system maps into the catalog.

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
| Enterprise matrix | Covers Windows, Linux, macOS, cloud, containers, and network devices. |
| Mobile matrix | Covers Android and iOS behavior. |
| ICS matrix | Covers control system behavior. |
| Platform attribute | Marks which environments a technique applies to. |
| Domain attribute | Marks which collection an object belongs to. |
| Analytic platform | States where a detection analytic runs. |
| Data component platform | States where evidence can be collected. |
| Technique page | Shows platform-specific procedures and detection references. |
| Navigator filter | Highlights a subset of the matrix. |
| Gap record | Names a platform where telemetry is missing. |

Start a coverage exercise with an inventory of platforms. List every operating system, cloud service, container orchestrator, and network device family in scope. Map each platform to a domain. Only then choose techniques. This order prevents a team from producing a matrix that looks complete but ignores half of the estate.

## How It Works in Practice

Use the following steps to choose the right slice of ATT&CK for a system.

1. Inventory the system: Name the operating systems, cloud services, and devices in scope.
2. Choose a domain: Select Enterprise, Mobile, or ICS for each system.
3. Choose platforms: Filter the matrix to the platforms you actually operate.
4. Select tactics: List the goals relevant to the system's threat model.
5. Select techniques: Read only techniques that apply to the chosen platforms.
6. Find analytics: Choose analytics that declare the same platform.
7. Verify telemetry: Confirm that the required data components exist on that platform.
8. Record exclusions: Write down platforms you could not cover and why.

### Synthetic incident example

A fictional organization runs Windows laptops, Linux web servers, a managed Kubernetes cluster, and a SaaS mail system. The team first lists these four platform groups. Enterprise is the correct domain for all of them. For Windows laptops they study process creation and registry telemetry. For Linux servers they study audit events and shell history. For Kubernetes they study pod and cluster audit records. For SaaS mail they study identity and application audit logs. A technique such as T1611 is relevant to the cluster. A Windows registry analytic would be irrelevant to the SaaS system, so the team excludes it explicitly rather than counting it as covered.

The example is fictional. Names, addresses, and values are invented for teaching. It shows why the model is useful: each observed action maps to a technique, and each technique suggests both telemetry and a defensive response.

## Telemetry and Observability

Detection starts with evidence. A detection cannot exist without a sensor that records the relevant action. The items below describe the evidence this topic needs and the limits of each source.

Collect these sources before you write rules.

For 1, use Operating system events. Windows Event Logs, Sysmon, auditd, and unified logs provide host evidence. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 2, use Cloud audit logs. Control plane and identity provider logs record API calls and access changes. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 3, use Container audit. Kubernetes audit logs and runtime events record pod and cluster actions. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 4, use Network device configuration. Configuration diffs and flow records record boundary changes. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 5, use Mobile device telemetry. Device management and app logs record mobile-specific behavior. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

For 6, use Asset inventory. An inventory tells you which platforms exist and where telemetry should be collected. If this source is absent, the corresponding behavior is effectively invisible to that detection, so record the gap rather than assuming coverage.

## Detection Engineering

Platform choice drives detection design. An analytic is only useful when its platform matches an evidence source you control.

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

Approach 1 is Platform-matched analytics. Select analytics whose declared platform matches the system under review. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 2 is Cross-platform behavior chains. Correlate an endpoint action with a cloud API call when a technique spans both. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 3 is Inventory-driven gap checks. Compare the platform list with the collected data components. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 4 is Exclusion documentation. Record why a technique does not apply to a platform, so the exclusion is auditable. Treat the approach as a starting point; test it against benign activity before you enable alerting.

Approach 5 is Regular re-checks. Re-run the filter after an operating system or cloud migration. Treat the approach as a starting point; test it against benign activity before you enable alerting.

## Mitigations and Defensive Exercises

MITRE ATT&CK mitigations describe defensive options. They do not guarantee prevention. Combine them with detection and response, and measure the result.

The following mitigations apply to this topic.

Mitigation 1 is Standardized builds. Reduce platform variety where possible so that telemetry is consistent. State the owner and the verification method for each mitigation you adopt.

Mitigation 2 is Central log collection. Collect host, cloud, and network evidence into one queryable store. State the owner and the verification method for each mitigation you adopt.

Mitigation 3 is Configuration baselines. Define what normal looks like for each platform. State the owner and the verification method for each mitigation you adopt.

Mitigation 4 is Asset ownership. Assign an owner to every platform group. State the owner and the verification method for each mitigation you adopt.

Mitigation 5 is Coverage documentation. State which platforms are in scope for each detection. State the owner and the verification method for each mitigation you adopt.

Mitigation 6 is Migration planning. Update mappings when a platform is retired or added. State the owner and the verification method for each mitigation you adopt.

### Defensive exercises

1. Platform inventory: List the platforms in a lab network and assign a domain to each.
2. Filter a matrix: Use Navigator to show only Linux techniques and count the result.
3. Compare analytics: Read one Windows analytic and one Linux analytic for a technique and list the different evidence sources.
4. Find an irrelevant rule: Identify a detection that cannot work on one of your platforms and explain why.
5. Document an exclusion: Write a short record explaining why a technique is out of scope.

Run every exercise in an isolated lab with synthetic data. Do not test production systems. Write down what you expected, what you observed, and what you changed; that record becomes evidence of learning.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

Group technique objects by platform from a local Enterprise STIX bundle. This supports a platform-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official Enterprise STIX JSON file. No external package is required.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from collections import Counter
from pathlib import Path

bundle = json.loads(Path("enterprise-attack.json").read_text(encoding="utf-8"))
counts = Counter()
for obj in bundle["objects"]:
    if obj.get("type") != "attack-pattern":
        continue
    if obj.get("revoked") or obj.get("x_mitre_deprecated"):
        continue
    for platform in obj.get("x_mitre_platforms", []):
        counts[platform] += 1

for platform, total in counts.most_common():
    print(f"{platform}\t{total}")
```

### How the code works

The script reads the `x_mitre_platforms` field from each active technique object and counts occurrences. A technique can belong to several platforms, so column totals will exceed the number of techniques. Use the result as an index, not as a coverage score.

### Execution

Run `python platform_counts.py` in the same folder as the official JSON file.

### Expected output format

Tab-separated platform names and counts, ordered from most to least. The exact numbers depend on the release you downloaded.

### Error handling

KeyError occurs only if the file is not a STIX bundle. Missing output means the selected file has no platform attributes. Check the file name.

### Security considerations

The script reads a public local file and prints public metadata. No network access or credentials are involved.

### Limitations

The count includes top-level techniques and sub-techniques. It does not verify that your organization owns any of the platforms.

### Testing method

Run the script against a small handcrafted bundle with two known platforms and confirm the counts. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. ATT&CK separates behavior into domains and platforms. Choosing the right domain and platform decides which matrix, techniques, and analytics apply to a system. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For operating system events, record the following: Windows Event Logs, Sysmon, auditd, and unified logs provide host evidence. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For cloud audit logs, record the following: Control plane and identity provider logs record API calls and access changes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For container audit, record the following: Kubernetes audit logs and runtime events record pod and cluster actions. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For network device configuration, record the following: Configuration diffs and flow records record boundary changes. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For mobile device telemetry, record the following: Device management and app logs record mobile-specific behavior. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For asset inventory, record the following: An inventory tells you which platforms exist and where telemetry should be collected. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Platform-matched analytics: Select analytics whose declared platform matches the system under review. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Cross-platform behavior chains: Correlate an endpoint action with a cloud API call when a technique spans both. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Inventory-driven gap checks: Compare the platform list with the collected data components. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Exclusion documentation: Record why a technique does not apply to a platform, so the exclusion is auditable. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Regular re-checks: Re-run the filter after an operating system or cloud migration. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Hybrid environments are the norm. An identity may exist in a cloud directory while the endpoint is managed locally. A single intrusion can move between them. A platform-scoped mapping is still useful, but the analysis must include cross-boundary behavior chains. Record the boundary in the note so that another analyst knows where the evidence switches source.

ICS environments add safety constraints. A detection that requires an agent on a control device may be unacceptable. Passive network monitoring may be the only option. A mapping that assumes endpoint telemetry in ICS will overstate coverage. Always state the collection method before you claim a technique is covered.

Mobile platforms add privacy constraints. Device logs may contain personal data. A detection program must define retention and access rules before it collects such evidence. ATT&CK names the behavior; it does not resolve the legal or policy questions.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Standardized builds | A dated record showing: Reduce platform variety where possible so that telemetry is consistent. |
| Central log collection | A dated record showing: Collect host, cloud, and network evidence into one queryable store. |
| Configuration baselines | A dated record showing: Define what normal looks like for each platform. |
| Asset ownership | A dated record showing: Assign an owner to every platform group. |
| Coverage documentation | A dated record showing: State which platforms are in scope for each detection. |
| Migration planning | A dated record showing: Update mappings when a platform is retired or added. |



Review point 1: watch for Domains are not interchangeable. A technique in Mobile does not transfer automatically to Enterprise. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Platform lists are metadata. They do not prove that a sensor exists in your environment. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Hybrid chains cross filters. A single incident may span several platforms. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Cloud evidence is shared. Control plane logs may not show host-level detail. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Safety limits collection. ICS and mobile environments restrict what can be monitored. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Counts are not coverage. A platform with many techniques is not more important by default. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Keep these limits in view when you use the model.

Limit 1: Domains are not interchangeable. A technique in Mobile does not transfer automatically to Enterprise. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 2: Platform lists are metadata. They do not prove that a sensor exists in your environment. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 3: Hybrid chains cross filters. A single incident may span several platforms. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 4: Cloud evidence is shared. Control plane logs may not show host-level detail. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 5: Safety limits collection. ICS and mobile environments restrict what can be monitored. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

Limit 6: Counts are not coverage. A platform with many techniques is not more important by default. A mature program states these limits openly instead of presenting a coverage percentage as proof of security.

> [!warning]+ Coverage is not security
>
> ATT&CK is a knowledge base of adversary behavior. It is not a complete framework, it does not prescribe controls, and it does not certify an organization. High coverage of known techniques can coexist with a serious breach through an unknown technique, a misconfigured tool, or a supply chain failure. ATT&CK coverage must be read alongside risk management, control testing, and incident response evidence.

## Relationship to Other Notes

Related notes in this domain: [[03-Tactics-Techniques-and-Procedures]] [[08-ATT-CK-Matrices-and-Structure]] [[26-Endpoint-and-Process-Telemetry]] [[29-Network-and-DNS-Telemetry]] [[36-ATT-CK-Limitations]].

For topics outside this domain, use the vault path text rather than an internal link. For example, host log collection belongs with `06-Operating-System-Security/`, and incident handling practice belongs with `08-Penetration-Testing/` or `09-Digital-Forensics/` depending on the exercise.

## Summary

Choose the domain first, then the platform, then the techniques and analytics. A coverage claim is only meaningful when it names the platforms and evidence sources it covers.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — MITRE or project documentation. Accessed 2026-11-27.