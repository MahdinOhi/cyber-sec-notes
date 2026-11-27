---
title: "Resource Development"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - enterprise-tactics
  - resource-development
  - TA0042
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Resource Development

> [!info]+ Key idea
>
> Resource development is the adversary's preparation of infrastructure, accounts, and capabilities. Defenders can see parts of it through registration data, certificate records, and abuse reports, but much of it happens outside their systems.

## Introduction

Resource development (TA0042) covers the work an adversary does before an operation: acquiring infrastructure, establishing accounts, developing or obtaining capabilities, and staging them for use. It is a tactic about readiness rather than direct attack.

This tactic matters because it explains why an intrusion may use domains, certificates, and accounts that were created days or months earlier. A defender who only looks at the moment of access misses the preparation. Registration and transparency records can provide lead time if the organization has a process to review them.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is capability. The adversary wants infrastructure that will not be blocked, accounts that look legitimate, and software that can perform the intended actions. Each resource leaves traces somewhere: a domain registration, a certificate issuance, a service account creation, or a file uploaded to a staging host. The defender's task is to find the traces that are visible and to accept that many are not.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0042, verified in the official v20.1 Enterprise tactics list. |
| Typical timing | Before initial access, sometimes long before. |
| Visibility | Mixed; some registration and account activity is observable. |

## Techniques and Mechanisms

The techniques describe what an adversary prepares. Infrastructure and accounts support later communication and access. Capabilities support execution and evasion. Staging places those capabilities where they can be retrieved quickly.

Representative techniques follow.

Technique 1 is Acquire Infrastructure (T1583). The adversary buys or registers domains, servers, or cloud services. Many providers publish new-domain and certificate records. A defender can monitor for names that imitate the organization. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Compromise Infrastructure (T1584). Instead of buying infrastructure, the adversary takes over someone else's system or account. This makes reputation-based defenses weaker because the resource has a benign history. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Establish Accounts (T1585). The adversary creates accounts that will be used later for phishing, login attempts, or cloud access. Creation may happen on public services or inside the target if access already exists. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Develop Capabilities (T1587). The adversary builds malware, scripts, or exploit code. This happens outside the target and is usually invisible to defenders until the capability is used. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Obtain Capabilities (T1588). The adversary buys, steals, or downloads existing tools. Reused tools make behavior-based detection more valuable than tool-specific indicators. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Stage Capabilities (T1608). The adversary places payloads or scripts where they can be downloaded during the operation. Web logs and file creation events may reveal staging if it touches owned systems. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Adversary plan"] --> B["Acquire or compromise infrastructure"]
A["Adversary plan"] --> C["Establish accounts"]
A["Adversary plan"] --> D["Develop or obtain capability"]
B["Acquire or compromise infrastructure"] --> E["Stage capability on a reachable host"]
C["Establish accounts"] --> E["Stage capability on a reachable host"]
D["Develop or obtain capability"] --> E["Stage capability on a reachable host"]
E["Stage capability on a reachable host"] --> F["Initial access and execution"]
G["Certificate and domain records"] --> H["Detection strategy"]
H["Detection strategy"] --> I["Brand and lookalike alert"]
```

The diagram shows several preparation paths converging on staged capability. Defensive visibility is strongest at the edges: public registration records and any staging that touches owned infrastructure. The internal capability development step is usually invisible, so detection must focus on how the capability behaves when used.

### Synthetic incident walkthrough

A fictional company receives a certificate transparency notice for a domain that closely resembles its own. The security team maps the observation to acquired infrastructure (T1583). They check whether employees have received messages from that domain and find two reported phishes. The team requests takedown from the registrar, adds the domain to a watch list, and briefs staff. They record that the domain existed before the first message, showing how preparation created lead time that was not used until an external notice arrived.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Certificate transparency logs. Show newly issued certificates for lookalike domains. A useful source when an organization monitors its brand. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Domain registration and DNS records. Show new domains and name servers. Privacy services limit detail, but timing and naming patterns remain useful. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Abuse mailbox and user reports. Often the first internal evidence of a prepared account or message campaign. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is Cloud and identity audit logs. Show creation of accounts and service principals inside owned environments. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Web server logs. Show uploads of staged files to a compromised or attacker-controlled site. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Threat intelligence reporting. Describes infrastructure associated with known activity; verify identifiers and dates before acting. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Lookalike domain monitoring. Alert on new certificates and registrations that resemble brand names. Tune to reduce false positives from legitimate partners. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Account creation review. Review new accounts and service principals, especially those created outside normal provisioning workflows. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Staging file detection. Look for newly written executable or script files in web-accessible directories. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Infrastructure reputation checks. Treat newly created domains and repurposed hosts as higher risk in access decisions. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Report correlation. Link user reports of suspicious messages to newly observed domains and accounts. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Use the workflow after every change to a sensor or a log pipeline. A detection that worked last quarter may fail after an operating system upgrade or a new cloud account.

## Mitigations

Defensive measures for this tactic follow.

Measure 1 is Brand monitoring. Track lookalike domains and certificates with a documented process. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Provisioning control. Require approved workflows for account creation and service principals. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Web directory hardening. Prevent writes to web-accessible paths and alert on changes. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Multifactor authentication. Reduce the value of accounts created for later login attempts. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Threat intelligence sharing. Share observed infrastructure with trusted peers and sector groups. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Takedown process. Prepare contacts and evidence templates for registrar and provider reports. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Resource development precedes initial access. Acquired domains and accounts support phishing (T1566) and external remote services (T1133). Staged capabilities support execution (T1059) and defense evasion. Discovering preparation can change the priority of later detections. If a lookalike domain appears, the team should expect targeted messages and check mail controls before an incident occurs.

| Related tactic | Why the link matters |
| --- | --- |
| Initial Access | Prepared domains and accounts are used to deliver the first foothold. |
| Execution | Staged scripts and binaries are executed after access. |
| Command and Control | Acquired infrastructure often becomes the beacon destination. |
| Defense Evasion | Obtained capabilities may be chosen specifically to avoid known detections. |

## Defensive Exercises

1. Monitor a new domain: Set up a watch for a lookalike certificate and record what is observed.
2. Audit account creation: List accounts created in a week and identify any outside the normal process.
3. Find a staged file: In a lab web server, place a benign file and confirm the detection fires.
4. Write a takedown packet: Prepare the evidence a registrar would need for an abuse report.
5. Review a report: Read a public threat report and separate preparation techniques from access techniques.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Resource Development (TA0042) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "resource-development"
bundle = json.loads(Path("enterprise-attack-20.1.json").read_text(encoding="utf-8"))
rows = []
for obj in bundle["objects"]:
    if obj.get("type") != "attack-pattern":
        continue
    if obj.get("revoked") or obj.get("x_mitre_deprecated"):
        continue
    phases = [p.get("phase_name") for p in obj.get("kill_chain_phases", [])
              if p.get("kill_chain_name") == "mitre-attack"]
    if PHASE not in phases:
        continue
    tid = next((r.get("external_id") for r in obj.get("external_references", [])
                if r.get("source_name") == "mitre-attack"), None)
    if tid:
        rows.append((tid, obj["name"]))

for tid, name in sorted(rows)[:12]:
    print(f"{tid}\t{name}")
print(f"shown: {min(len(rows), 12)} of {len(rows)}")
```

### How the code works

The script filters the bundle for active technique objects, then keeps only those whose kill chain phases include the chosen short name. The public identifier comes from the MITRE external reference. Sorting makes the output stable. The final line shows how many techniques the tactic contains in that file; quote it only with the version named.

### Execution

Save the code as `list_''' + short.replace('-','_') + '''.py`, place the official JSON file beside it, and run `python list_''' + short.replace('-','_') + '''.py`.

### Expected output format

Tab-separated technique identifiers and names, followed by a count line. The exact rows depend on the release file you used.

### Error handling

FileNotFoundError means the bundle is not in the working folder. JSONDecodeError means the download is incomplete. An empty list means the phase name does not match any technique; check the spelling against the official tactic page.

### Security considerations

The script reads a public local file and prints public metadata. It performs no network operations and stores no credentials.

### Limitations

The script includes sub-techniques in the count and shows only the first twelve rows. It does not filter by platform or associate techniques with detection strategies.

### Testing method

Change PHASE to a nonsense value and confirm the script prints zero rows. Then restore the real value and confirm rows appear. Mark the result NOT_TESTED until executed.

## Worked Detection Design



This section turns the ideas above into a repeatable design exercise. It uses synthetic data and it does not assume any particular security product. Work through the four parts in order; skipping the evidence step is the fastest way to build a rule that cannot fire.



### 1. State the hypothesis



Write one sentence that names the behavior and the reason it matters. Resource development is the adversary's preparation of infrastructure, accounts, and capabilities. Defenders can see parts of it through registration data, certificate records, and abuse reports, but much of it happens outside their systems. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For certificate transparency logs, record the following: Show newly issued certificates for lookalike domains. A useful source when an organization monitors its brand. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For domain registration and dns records, record the following: Show new domains and name servers. Privacy services limit detail, but timing and naming patterns remain useful. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For abuse mailbox and user reports, record the following: Often the first internal evidence of a prepared account or message campaign. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For cloud and identity audit logs, record the following: Show creation of accounts and service principals inside owned environments. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For web server logs, record the following: Show uploads of staged files to a compromised or attacker-controlled site. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For threat intelligence reporting, record the following: Describes infrastructure associated with known activity; verify identifiers and dates before acting. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Lookalike domain monitoring: Alert on new certificates and registrations that resemble brand names. Tune to reduce false positives from legitimate partners. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Account creation review: Review new accounts and service principals, especially those created outside normal provisioning workflows. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Staging file detection: Look for newly written executable or script files in web-accessible directories. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Infrastructure reputation checks: Treat newly created domains and repurposed hosts as higher risk in access decisions. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Report correlation: Link user reports of suspicious messages to newly observed domains and accounts. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Preparation and use are separated in time. A domain registered today may be used next month. A detection program that only correlates events within a short window will miss the link. Keep a long-lived indicator store for observed preparation and revisit it during incident response.

Compromised infrastructure complicates reputation defenses. A host with a long benign history may be taken over and used for staging. A binary decision based on age or reputation will fail. Combine reputation with behavior and with the context of the connection.

Not all preparation is malicious. Security teams register defensive domains and create service accounts for legitimate projects. A monitoring process must maintain an approved list so that its own work does not generate constant alerts.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Brand monitoring | A dated record showing: Track lookalike domains and certificates with a documented process. |
| Provisioning control | A dated record showing: Require approved workflows for account creation and service principals. |
| Web directory hardening | A dated record showing: Prevent writes to web-accessible paths and alert on changes. |
| Multifactor authentication | A dated record showing: Reduce the value of accounts created for later login attempts. |
| Threat intelligence sharing | A dated record showing: Share observed infrastructure with trusted peers and sector groups. |
| Takedown process | A dated record showing: Prepare contacts and evidence templates for registrar and provider reports. |



Review point 1: watch for Much preparation is external. Development and purchase may never touch owned systems. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Registration data is often private. Whois privacy reduces attribution value. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Infrastructure is reused. A single domain may support many unrelated operations. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Lookalike alerts can be noisy. Legitimate brands and partners can resemble each other. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Takedown is not removal. A domain can be re-registered or moved to another provider. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Preparation is not an attack. Observation alone does not prove intent to target your organization. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Much preparation is external. Development and purchase may never touch owned systems. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Registration data is often private. Whois privacy reduces attribution value. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Infrastructure is reused. A single domain may support many unrelated operations. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Lookalike alerts can be noisy. Legitimate brands and partners can resemble each other. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Takedown is not removal. A domain can be re-registered or moved to another provider. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: Preparation is not an attack. Observation alone does not prove intent to target your organization. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[01-Introduction-to-ATT-CK]] [[11-Reconnaissance]] [[13-Initial-Access]] [[22-Command-and-Control]] [[29-Network-and-DNS-Telemetry]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Resource development is the adversary's preparation. Look for visible signals such as new certificates, new accounts, and staged files. Treat those signals as leads, not proof, and use them to strengthen detections for the techniques that follow.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.