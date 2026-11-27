---
title: "Discovery"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - enterprise-tactics
  - discovery
  - TA0007
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Discovery

> [!info]+ Key idea
>
> Discovery is the adversary's effort to learn the environment after access. It produces account lists, network maps, and host inventories. Detection works best by baselining normal enumeration and chaining it to later actions.

## Introduction

Discovery (TA0007) is the tactic in which the adversary tries to figure out the environment. The adversary asks questions that a new employee might ask: which accounts exist, which hosts are reachable, what software is installed, and which shares contain data.

This tactic matters because it precedes targeted action. A broad scan of accounts and hosts often comes immediately before lateral movement or collection. Discovery activity is also common in normal administration, so a rule that alerts on every query would be unusable. The practical answer is to look for volume, timing, and follow-on behavior.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is a map. The adversary wants to know where valuable systems and accounts live. Discovery methods include command line queries, API calls, and network scans. Most techniques in this tactic are dual-use, which makes behavioral context essential.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0007, verified in the official v20.1 Enterprise tactics list. |
| Core evidence | Command lines, directory queries, network scans, and API calls. |
| Challenge | High overlap with legitimate administration. |

## Techniques and Mechanisms

Discovery techniques group by what is enumerated. Account discovery names people and groups. Network discovery maps systems and services. Host discovery reveals operating system and software details. Each group has a different primary log source.

Representative techniques follow.

Technique 1 is Account Discovery (T1087). The adversary lists local or domain accounts. Commands that enumerate users are common. Baseline which accounts normally run these queries and from which hosts. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Permission Groups Discovery (T1069). The adversary lists groups and their members to find privileged accounts. Directory audit logs and command lines provide evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is System Network Configuration Discovery (T1016). The adversary reads IP configuration and routing information. Network configuration commands on an unusual host can be a signal. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Network Service Discovery (T1046). The adversary scans for open ports and services. Flow records and firewall logs can reveal a scan from an internal host. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Process Discovery (T1057). The adversary lists running processes to find security tools or useful software. Process enumeration commands are frequent in early intrusion activity. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Network Share Discovery (T1135). The adversary lists shared folders to find data. SMB or NFS enumeration from a workstation that rarely uses shares is a useful signal. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Foothold"] --> B["Account and group queries"]
A["Foothold"] --> C["Host and network enumeration"]
B["Account and group queries"] --> D["Target account selected"]
C["Host and network enumeration"] --> E["Target host selected"]
D["Target account selected"] --> F["Lateral movement or collection"]
E["Target host selected"] --> F["Lateral movement or collection"]
G["Command and flow telemetry"] --> H["Baseline comparison"]
H["Baseline comparison"] --> I["Behavior-chain alert"]
```

The diagram shows enumeration feeding targeted action. The strongest detection does not alert on a single query. It alerts when unusual enumeration is followed by a login to a host or access to a share. The baseline at the bottom is what makes unusual measurable.

### Synthetic incident walkthrough

A fictional company sees a workstation run several account and group enumeration commands within ten seconds, followed by an SMB connection to a file server it had never contacted. The events map to account discovery (T1087), permission groups discovery (T1069), and network share discovery (T1135). The analyst notes that the workstation's user is in finance and has no administrative role. The chain is suspicious even though each command is a normal Windows utility. The team adds a rule that requires enumeration plus a first-time share connection.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Command line telemetry. Shows the enumeration commands and their arguments. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Directory audit logs. Show group and account queries in a domain or cloud identity. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Network flow records. Show internal scans and first-time connections to hosts. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is File share access logs. Show enumeration of shares and subsequent file access. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Process discovery events. Show listing of processes and services on a host. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Asset inventory. Provides the baseline of what should exist and which hosts are important. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Volume and sequence baseline. Count enumeration commands per host and compare with a normal week. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is First-time connection alert. Flag a host connecting to a share or service it has never used. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Enumeration-to-action chain. Require a later sensitive action before alerting. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Internal scan detection. Identify one source contacting many ports or hosts in a short window. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Privileged query review. Review enumeration performed by accounts with elevated rights from unusual hosts. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Network segmentation. Limit which hosts can be discovered and reached. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Least privilege. Reduce what an account can enumerate through directory services. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Logging of directory queries. Enable audit policies that record enumeration. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Baseline documentation. Record normal administrative enumeration patterns. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Endpoint telemetry. Capture command lines for all hosts. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Decoy accounts and hosts. Place monitored objects that should never be enumerated. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Discovery usually follows execution and precedes lateral movement or collection. It also overlaps with reconnaissance, which happens before access. After a foothold, discovery is the internal equivalent of external reconnaissance. A defender who sees discovery should expect targeting of the systems and accounts that were enumerated.

| Related tactic | Why the link matters |
| --- | --- |
| Reconnaissance | External information gathering precedes access. |
| Lateral Movement | Discovered hosts become targets. |
| Collection | Discovered shares and repositories hold data. |
| Credential Access | Discovered accounts become targets for credential theft. |

## Defensive Exercises

1. Baseline a host: Count discovery commands on a lab host for a day.
2. Run a benign scan: Scan a lab subnet and verify the flow record.
3. Find a first-time connection: Identify a host's first SMB connection in a log set.
4. Query a decoy: Touch a decoy account and confirm the alert.
5. Write a chain rule: Combine enumeration with a first-time connection.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Discovery (TA0007) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "discovery"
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



Write one sentence that names the behavior and the reason it matters. Discovery is the adversary's effort to learn the environment after access. It produces account lists, network maps, and host inventories. Detection works best by baselining normal enumeration and chaining it to later actions. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For command line telemetry, record the following: Shows the enumeration commands and their arguments. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For directory audit logs, record the following: Show group and account queries in a domain or cloud identity. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For network flow records, record the following: Show internal scans and first-time connections to hosts. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For file share access logs, record the following: Show enumeration of shares and subsequent file access. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For process discovery events, record the following: Show listing of processes and services on a host. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For asset inventory, record the following: Provides the baseline of what should exist and which hosts are important. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Volume and sequence baseline: Count enumeration commands per host and compare with a normal week. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. First-time connection alert: Flag a host connecting to a share or service it has never used. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Enumeration-to-action chain: Require a later sensitive action before alerting. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Internal scan detection: Identify one source contacting many ports or hosts in a short window. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Privileged query review: Review enumeration performed by accounts with elevated rights from unusual hosts. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Discovery is noisy because administrators do it constantly. A rule that fires on every listing of users will be ignored. A better approach models each host and account: which commands does it normally run, which hosts does it contact, and which shares does it use. Deviations from that local model carry more signal.

Cloud discovery uses APIs rather than shell commands. Enumerating roles, storage buckets, or identities creates control plane events. A mapping that covers only endpoint commands will miss a cloud-focused adversary. Include identity and cloud logs in the baseline.

Decoy objects are useful here. A fake account with no legitimate users should never be enumerated. Any query that touches it is high confidence. Keep decoys realistic enough that they are found by an adversary but isolated enough that they cannot be used for real access.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Network segmentation | A dated record showing: Limit which hosts can be discovered and reached. |
| Least privilege | A dated record showing: Reduce what an account can enumerate through directory services. |
| Logging of directory queries | A dated record showing: Enable audit policies that record enumeration. |
| Baseline documentation | A dated record showing: Record normal administrative enumeration patterns. |
| Endpoint telemetry | A dated record showing: Capture command lines for all hosts. |
| Decoy accounts and hosts | A dated record showing: Place monitored objects that should never be enumerated. |



Review point 1: watch for Enumeration is often legitimate. Baselines are required to avoid noise. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Cloud and host logs differ. Both are needed for hybrid environments. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Scans can be slow. Low-rate discovery evades simple thresholds. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Decoys can be identified. Repeated use reduces their value. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Inventory may be stale. A baseline based on old data creates false results. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for Discovery is not targeting. Enumeration alone does not prove what the adversary chose. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Enumeration is often legitimate. Baselines are required to avoid noise. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Cloud and host logs differ. Both are needed for hybrid environments. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Scans can be slow. Low-rate discovery evades simple thresholds. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Decoys can be identified. Repeated use reduces their value. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Inventory may be stale. A baseline based on old data creates false results. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: Discovery is not targeting. Enumeration alone does not prove what the adversary chose. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[11-Reconnaissance]] [[14-Execution]] [[20-Lateral-Movement]] [[21-Collection]] [[29-Network-and-DNS-Telemetry]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Discovery maps the environment from inside. Because it overlaps with normal administration, use local baselines and behavior chains. Alert when enumeration is followed by a first-time connection or sensitive access.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.