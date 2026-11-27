---
title: "Initial Access"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - enterprise-tactics
  - initial-access
  - TA0001
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Initial Access

> [!info]+ Key idea
>
> Initial access is the moment an adversary gets a first foothold. The most common paths are phishing, exploitation of exposed services, and abuse of valid accounts. Defense combines exposure reduction, identity controls, and careful log review.

## Introduction

Initial access (TA0001) is the tactic in which the adversary tries to get into the network. The entrance can be a user who opens a malicious message, an exposed application with a flaw, a remote service with weak authentication, or a legitimate account that the adversary already controls.

This tactic is important because later techniques depend on the foothold. A phishing-derived session may start with user-level access. An exploited service may start with the privileges of the application. A valid account may already have broad rights. The response to an initial access alert must therefore preserve evidence about how the access happened, because that determines the scope of the incident.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is entry. The adversary does not yet need persistence or high privilege. A single successful login or one executed payload is enough. Defenders should ask three questions for every technique in this tactic: what boundary is crossed, what evidence records the crossing, and what control could have prevented it.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0001, verified in the official v20.1 Enterprise tactics list. |
| Typical boundary | User, application, remote service, or supply chain. |
| Key evidence | Mail, authentication, web, and endpoint process logs. |

## Techniques and Mechanisms

Initial access techniques differ by the boundary they cross. User-focused techniques rely on interaction. Service-focused techniques rely on exposed software. Identity-focused techniques rely on credentials that already work. Each group needs a different detection approach.

Representative techniques follow.

Technique 1 is Phishing (T1566). The adversary sends a message with a malicious link or attachment. Evidence includes mail gateway records, URL clicks, attachment detonation results, and user reports. Execution often follows immediately. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Exploit Public-Facing Application (T1190). The adversary targets a flaw in an internet-facing service. Web logs may show unusual request patterns, errors, and follow-on commands. Patch status and vulnerability scanning reduce the opportunity. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Valid Accounts (T1078). The adversary uses a legitimate username and password. The login looks normal unless location, device, timing, or behavior is unusual. This technique also appears in later tactics. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is External Remote Services (T1133). The adversary uses VPN, remote desktop, or similar services to enter. Brute force, impossible travel, and new device fingerprints are useful signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Supply Chain Compromise (T1195). The adversary compromises a software update or a trusted provider. Detection is difficult because the delivered software may be signed. Behavior after installation becomes the key evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Trusted Relationship (T1199). The adversary uses access granted to a partner or managed service provider. Review third-party accounts and their activity as part of normal monitoring. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Adversary chooses an entry path"] --> B["Phishing message"]
A["Adversary chooses an entry path"] --> C["Exposed application"]
A["Adversary chooses an entry path"] --> D["Valid account"]
B["Phishing message"] --> E["User interaction"]
C["Exposed application"] --> F["Exploit succeeds"]
D["Valid account"] --> G["Login accepted"]
E["User interaction"] --> H["First foothold"]
F["Exploit succeeds"] --> H["First foothold"]
G["Login accepted"] --> H["First foothold"]
I["Mail and auth telemetry"] --> J["Detection strategy"]
J["Detection strategy"] --> K["Behavior-chain alert"]
```

The diagram shows three entry paths converging on the first foothold. Defensive telemetry differs by path. Mail and endpoint data cover phishing. Web logs cover exploitation. Identity logs cover valid accounts. A coverage review should name all three rather than reporting one strong control as complete coverage.

### Synthetic incident walkthrough

A fictional company detects a login to a cloud mailbox from a device the user has never used. The login occurs two minutes after a reported message containing a link. The analyst maps the message to phishing (T1566) and the login to valid accounts (T1078). The endpoint shows no malware because the adversary used a stolen session. The response revokes the session, resets credentials, and reviews mail forwarding rules. The lesson is that a foothold based on a valid account can bypass endpoint controls, so identity telemetry must be treated as first-class evidence.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Mail gateway and message logs. Show delivery, links, attachments, and clicks. User reports add context that automated filtering misses. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Identity provider logs. Show login source, device, user agent, and failures. Essential for valid account and remote service techniques. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Web application logs. Show requests, errors, and parameters for exposed services. Correlate with process execution on the server. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is Endpoint process telemetry. Shows what ran after a user opened a file or link. Required to confirm phishing execution. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Remote access logs. Show VPN and remote desktop sessions, including source address and session duration. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Vulnerability and patch records. Show whether an exposed application had a known flaw at the time of the event. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Impossible travel and new device alerts. Compare login geography and device fingerprints with a user's baseline. Tune for corporate VPNs and travel. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Mail click correlation. Link a click event to the subsequent login or process start on the same endpoint. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Exploit pattern detection. Look for unusual request sequences and error bursts on public applications, then check for child processes on the server. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Brute force thresholds. Count failed logins per account and source over a short window. Include distributed patterns where possible. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Third-party account review. Monitor sessions and configuration changes made by partner accounts. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Multifactor authentication. Adds a barrier to stolen passwords and many remote service attacks. Prefer phishing-resistant methods where feasible. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Patch management. Reduces the window for exploitation of public-facing applications. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Mail filtering and attachment sandboxing. Blocks many phishing deliveries before user interaction. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Exposure reduction. Remove unnecessary internet-facing services and restrict administrative ports. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Privileged account separation. Limit what a successfully phished account can access. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is User reporting. A clear, blame-free reporting path turns staff into a detection source. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Initial access leads into execution, persistence, and privilege escalation. A phishing foothold often leads to a script interpreter (T1059) and later persistence through a scheduled task (T1053). An exploited service may lead directly to a web shell and lateral movement (T1021). A valid account may already satisfy the persistence tactic. Mapping the entry path early helps an incident responder predict the next steps.

| Related tactic | Why the link matters |
| --- | --- |
| Execution | Most footholds are followed by command or script execution. |
| Persistence | An adversary usually creates a way to return. |
| Credential Access | Phishing and remote access often aim at credentials. |
| Resource Development | Lookalike infrastructure from earlier preparation becomes active here. |

## Defensive Exercises

1. Trace a phishing click: In a lab, click a benign link and confirm the mail and endpoint events correlate.
2. Test a login alert: Use synthetic identity events to check impossible travel detection.
3. Review an exposed service: List internet-facing applications and record their patch status.
4. Check third-party access: Review one partner account's recent sessions.
5. Write a containment step: Describe what you would revoke first for each entry path.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Initial Access (TA0001) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "initial-access"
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



Write one sentence that names the behavior and the reason it matters. Initial access is the moment an adversary gets a first foothold. The most common paths are phishing, exploitation of exposed services, and abuse of valid accounts. Defense combines exposure reduction, identity controls, and careful log review. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For mail gateway and message logs, record the following: Show delivery, links, attachments, and clicks. User reports add context that automated filtering misses. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For identity provider logs, record the following: Show login source, device, user agent, and failures. Essential for valid account and remote service techniques. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For web application logs, record the following: Show requests, errors, and parameters for exposed services. Correlate with process execution on the server. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For endpoint process telemetry, record the following: Shows what ran after a user opened a file or link. Required to confirm phishing execution. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For remote access logs, record the following: Show VPN and remote desktop sessions, including source address and session duration. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For vulnerability and patch records, record the following: Show whether an exposed application had a known flaw at the time of the event. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Impossible travel and new device alerts: Compare login geography and device fingerprints with a user's baseline. Tune for corporate VPNs and travel. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Mail click correlation: Link a click event to the subsequent login or process start on the same endpoint. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Exploit pattern detection: Look for unusual request sequences and error bursts on public applications, then check for child processes on the server. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Brute force thresholds: Count failed logins per account and source over a short window. Include distributed patterns where possible. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Third-party account review: Monitor sessions and configuration changes made by partner accounts. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

A foothold based on valid credentials is harder to detect than one based on malware. The adversary uses the same authentication protocol as the user. Behavioral context such as device, location, time, and resource access becomes the main signal. A program that monitors only for malicious files will miss this path entirely.

Supply chain and trusted relationship cases cross organizational boundaries. The compromised update or partner account originates outside the monitored environment. Detection must rely on behavior after the trusted code or connection arrives. This is slower and less certain than blocking at the perimeter.

Initial access alerts need careful scoping. A single phish that was blocked is not an incident. A single successful login from a new device may be a travel event. Investigators should collect context before declaring a compromise, and should preserve the evidence that supports the decision.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Multifactor authentication | A dated record showing: Adds a barrier to stolen passwords and many remote service attacks. Prefer phishing-resistant methods where feasible. |
| Patch management | A dated record showing: Reduces the window for exploitation of public-facing applications. |
| Mail filtering and attachment sandboxing | A dated record showing: Blocks many phishing deliveries before user interaction. |
| Exposure reduction | A dated record showing: Remove unnecessary internet-facing services and restrict administrative ports. |
| Privileged account separation | A dated record showing: Limit what a successfully phished account can access. |
| User reporting | A dated record showing: A clear, blame-free reporting path turns staff into a detection source. |



Review point 1: watch for Phishing filters are not perfect. A message can bypass automated controls. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Exploitation may leave little logs. Some services log poorly by default. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Valid accounts look legitimate. Behavioral signals are required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Supply chain trust hides origin. Signed software may still be malicious. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for MFA can be bypassed. Session theft and fatigue techniques exist. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for A foothold is not the whole incident. Scope requires later-tactic analysis. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Phishing filters are not perfect. A message can bypass automated controls. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Exploitation may leave little logs. Some services log poorly by default. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Valid accounts look legitimate. Behavioral signals are required. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Supply chain trust hides origin. Signed software may still be malicious. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: MFA can be bypassed. Session theft and fatigue techniques exist. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: A foothold is not the whole incident. Scope requires later-tactic analysis. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[11-Reconnaissance]] [[12-Resource-Development]] [[14-Execution]] [[15-Persistence]] [[18-Credential-Access]] [[31-Detection-Coverage-and-Gaps]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Initial access is the first foothold. Cover phishing, exposed applications, and valid accounts with different telemetry. Preserve evidence about the entry path, because it determines the scope of the response.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.