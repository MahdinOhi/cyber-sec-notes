---
title: "Reconnaissance"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - enterprise-tactics
  - reconnaissance
  - TA0043
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Reconnaissance

> [!info]+ Key idea
>
> Reconnaissance is the adversary's effort to gather information for later operations. Most of it happens outside the network, so defenders must rely on exposed data, external telemetry, and careful reduction of what they publish.

## Introduction

Reconnaissance (TA0043) is the first Enterprise tactic in v20.1. The adversary is trying to gather information that can be used to plan future operations. The information may describe people, networks, hosts, or the organization itself.

This tactic matters because it shapes later choices. An attacker who learns which mail server, cloud provider, and administrator names an organization uses can prepare a more convincing phish and choose a plausible login endpoint. Defenders cannot observe every external search, but they can reduce useful exposure and monitor the visible parts.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is information. The adversary wants a map of the target before spending effort on access. Reconnaissance is not an intrusion in most cases. It is preparation that uses public sources, search engines, technical databases, and sometimes direct scanning. A defender should treat the output of reconnaissance as a list of things the adversary now knows, and ask whether each item should have been available.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0043, verified in the official v20.1 Enterprise tactics list. |
| Typical timing | Before initial access; it may repeat during an intrusion. |
| Visibility | Partly external; defenders see scanning, web requests, and leaked data. |

## Techniques and Mechanisms

Techniques in this tactic describe ways to collect information. Active scanning touches the target. Searching open sources does not. The distinction matters for detection: only active interactions can be seen in local logs.

Representative techniques follow.

Technique 1 is Active Scanning (T1595). The adversary probes IP ranges or services to find reachable systems. Port scans, vulnerability scans, and web crawlers are common forms. A defender can observe repeated connection attempts, unusual user agents, and requests for nonexistent paths. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Search Open Websites/Domains (T1593). The adversary uses public websites and search engines to find names, documents, and relationships. This activity usually leaves no trace in internal logs, so reduction of public exposure is the main defense. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Phishing for Information (T1598). The adversary sends messages that request information rather than malware. A reply or a filled form confirms an address and may reveal internal structure. Reported messages and mail gateway logs are the main evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Gather Victim Identity Information (T1589). The adversary collects names, roles, and contact details of staff. Public profiles and leaked datasets are common sources. Defenders can monitor for impersonation and review what identity data is published. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Gather Victim Network Information (T1590). The adversary learns network ranges, domains, and DNS records. Some of this is public. Unexpected queries against internal-facing names can indicate that a list is being built. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Gather Victim Host Information (T1592). The adversary collects operating system and software details from public records, job postings, or error pages. Removing version banners and verbose errors reduces the value of this step. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Public sources and leaked data"] --> B["Identity and network details"]
B["Identity and network details"] --> C["Active scanning of reachable systems"]
C["Active scanning of reachable systems"] --> D["Target list for initial access"]
E["Web logs and firewall logs"] --> F["Detection strategy"]
F["Detection strategy"] --> G["Alert on scanning patterns"]
```

The diagram separates passive and active collection. Passive sources are difficult to observe. Active scanning touches systems and therefore produces evidence. The defensive path at the bottom uses that evidence to build an alert. Treat this as a model, not a guarantee: a patient adversary may scan slowly enough to blend into normal traffic.

### Synthetic incident walkthrough

A fictional company notices a spike in requests for nonexistent paths on its public website. The requests arrive from many addresses and use a consistent user agent string. The web logs also show repeated lookups of old subdomains. An analyst maps the activity to active scanning (T1595) and search of victim-owned websites. The team does not retaliate. It checks which of those subdomains still resolve, Removes stale DNS records, and adds a rate-based alert for path enumeration. The incident is recorded as reconnaissance, not as a breach.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Web server access logs. Show request paths, user agents, source addresses, and timing. Useful for detecting crawlers and path enumeration. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is DNS query logs. Show which names external parties attempt to resolve. Repeated NXDOMAIN responses can indicate subdomain discovery. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Firewall and perimeter flow records. Show connection attempts to unused ports and address ranges. Summarized flows are enough for many scanning patterns. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is Mail gateway reports. Show inbound information-request messages and user reports of suspicious contact. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is External attack surface inventory. Shows what the organization exposes publicly; compare it with what the adversary could reasonably see. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Threat intelligence feeds. Report known scanning infrastructure and campaigns targeting a sector. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Rate and pattern detection. Look for repeated requests to many paths or ports from one source or a coordinated set of sources. Tune against normal crawler traffic. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Honeypot or decoy assets. Place a low-value system with no legitimate users. Any interaction with it is suspicious and gives a high-confidence signal. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is User-agent and header correlation. Group requests by unusual headers and user agents. Combine with timing rather than blocking a single value. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Public exposure review. Periodically search for published staff lists, documents, and stale DNS records, then remove what is not needed. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Reporting workflow. Give staff a simple way to report information-request messages so phishing for information becomes visible. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Reduce public detail. Remove version banners, verbose error pages, and unnecessary staff directories. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is DNS hygiene. Retire stale records and avoid descriptive names that reveal internal structure. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Rate limiting. Limit how quickly an external source can request many paths. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Decoy infrastructure. Use monitored honeypots to learn about scanning sources. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Awareness training. Teach staff how to recognize and report requests for sensitive information. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Third-party monitoring. Use a reputable external surface monitoring service if local visibility is limited. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Reconnaissance leads directly into initial access. Information about identities supports phishing (T1566) and valid account abuse (T1078). Information about exposed services supports exploitation of public-facing applications (T1190). Findings also shape resource development, because an adversary may register domains that resemble the target's names. A defender who sees reconnaissance can anticipate which techniques are likely next and prioritize those detections.

| Related tactic | Why the link matters |
| --- | --- |
| Initial Access | Collected identities and services make phishing and exploitation more credible. |
| Resource Development | Target names and brands are used to acquire lookalike infrastructure. |
| Discovery | Internal discovery repeats external reconnaissance after access is gained. |
| Credential Access | Public staff data helps password guessing and targeted credential attacks. |

## Defensive Exercises

1. Review public exposure: List the staff names, domains, and software versions visible to an outsider.
2. Analyze one scan: Take a week of web logs and identify repeated path patterns.
3. Check decoy hits: Determine whether any decoy asset received traffic and what it requested.
4. Measure reporting: Count information-request messages reported by staff in a month.
5. Write an exposure note: Record one item you removed and how it reduces reconnaissance value.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Reconnaissance (TA0043) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "reconnaissance"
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



Write one sentence that names the behavior and the reason it matters. Reconnaissance is the adversary's effort to gather information for later operations. Most of it happens outside the network, so defenders must rely on exposed data, external telemetry, and careful reduction of what they publish. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For web server access logs, record the following: Show request paths, user agents, source addresses, and timing. Useful for detecting crawlers and path enumeration. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For dns query logs, record the following: Show which names external parties attempt to resolve. Repeated NXDOMAIN responses can indicate subdomain discovery. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For firewall and perimeter flow records, record the following: Show connection attempts to unused ports and address ranges. Summarized flows are enough for many scanning patterns. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For mail gateway reports, record the following: Show inbound information-request messages and user reports of suspicious contact. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For external attack surface inventory, record the following: Shows what the organization exposes publicly; compare it with what the adversary could reasonably see. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For threat intelligence feeds, record the following: Report known scanning infrastructure and campaigns targeting a sector. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Rate and pattern detection: Look for repeated requests to many paths or ports from one source or a coordinated set of sources. Tune against normal crawler traffic. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Honeypot or decoy assets: Place a low-value system with no legitimate users. Any interaction with it is suspicious and gives a high-confidence signal. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. User-agent and header correlation: Group requests by unusual headers and user agents. Combine with timing rather than blocking a single value. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Public exposure review: Periodically search for published staff lists, documents, and stale DNS records, then remove what is not needed. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Reporting workflow: Give staff a simple way to report information-request messages so phishing for information becomes visible. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Reconnaissance rarely produces a single decisive alert. A defender often sees many weak signals. Correlation across web, DNS, and mail sources is more useful than any one log line. A coverage report for this tactic should therefore describe which weak signals are collected and how long they are retained.

External threat intelligence can add context, but it can also distract. A feed that lists every scanner on the internet will produce noise. Prefer sources that describe activity relevant to your sector and that include enough detail to compare with local logs.

Privacy limits matter when monitoring staff-related reconnaissance. A program that collects public information about employees should have a documented purpose and retention period. ATT&CK names the behavior; it does not resolve the policy questions.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Reduce public detail | A dated record showing: Remove version banners, verbose error pages, and unnecessary staff directories. |
| DNS hygiene | A dated record showing: Retire stale records and avoid descriptive names that reveal internal structure. |
| Rate limiting | A dated record showing: Limit how quickly an external source can request many paths. |
| Decoy infrastructure | A dated record showing: Use monitored honeypots to learn about scanning sources. |
| Awareness training | A dated record showing: Teach staff how to recognize and report requests for sensitive information. |
| Third-party monitoring | A dated record showing: Use a reputable external surface monitoring service if local visibility is limited. |



Review point 1: watch for Not all reconnaissance is visible. Search engine queries and public profile views leave no local evidence. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Scanning can be slow. Low-rate collection may stay below simple thresholds. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Shared infrastructure is noisy. Cloud and scanner addresses may host benign traffic too. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Public data cannot be un-published instantly. Removal takes time and copies may persist. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Decoys can be discovered. Once known, a honeypot loses much of its value. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for A scan is not an intrusion. Treat it as preparation, not proof of compromise. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Not all reconnaissance is visible. Search engine queries and public profile views leave no local evidence. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Scanning can be slow. Low-rate collection may stay below simple thresholds. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Shared infrastructure is noisy. Cloud and scanner addresses may host benign traffic too. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Public data cannot be un-published instantly. Removal takes time and copies may persist. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Decoys can be discovered. Once known, a honeypot loses much of its value. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: A scan is not an intrusion. Treat it as preparation, not proof of compromise. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[01-Introduction-to-ATT-CK]] [[12-Resource-Development]] [[13-Initial-Access]] [[29-Network-and-DNS-Telemetry]] [[31-Detection-Coverage-and-Gaps]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Reconnaissance is preparation. Defenders reduce what is exposed, monitor the active parts that touch their systems, and use the findings to anticipate later tactics. Absence of evidence here is not evidence of safety.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.