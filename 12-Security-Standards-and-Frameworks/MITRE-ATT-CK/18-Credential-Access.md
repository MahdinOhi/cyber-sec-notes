---
title: "Credential Access"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Intermediate
tags:
  - mitre-attack
  - enterprise-tactics
  - credential-access
  - TA0006
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Credential Access

> [!info]+ Key idea
>
> Credential access is the adversary's effort to steal account names and passwords. Common methods include dumping memory, reading password stores, guessing passwords, and capturing authentication traffic. Detection relies on sensitive object access and authentication anomalies.

## Introduction

Credential access (TA0006) is the tactic in which the adversary steals credentials. The stolen material may be a plaintext password, a hash, a ticket, a token, or a session cookie. Any of these can be reused to access systems without deploying malware.

This tactic matters because credentials turn an intrusion into a identity problem. After a password is stolen, the adversary may log in from a new location with a legitimate account. Detection based only on malicious files will not see that. Identity telemetry and sensitive file or memory access become the primary evidence.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is reusable authentication material. The adversary may read a password store, dump a process's memory, guess weak passwords, or intercept a network authentication. Each method touches a sensitive object or produces an unusual authentication pattern.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0006, verified in the official v20.1 Enterprise tactics list. |
| Core evidence | Sensitive memory access, password store reads, and authentication anomalies. |
| Reuse | Stolen credentials often support later valid account access. |

## Techniques and Mechanisms

Credential access techniques divide into extraction, guessing, and interception. Extraction reads material from a system. Guessing tries many passwords. Interception captures material in transit or at a fake prompt. Each group needs different telemetry.

Representative techniques follow.

Technique 1 is OS Credential Dumping (T1003). The adversary reads credential material from memory or a database such as the Security Account Manager. Handle access to sensitive processes and registry hives is the key evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Brute Force (T1110). The adversary tries many passwords or keys. Failed login counts, timing, and source distribution are the main signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Unsecured Credentials (T1552). The adversary reads credentials stored in plain text, configuration files, or scripts. File access events and repository scanning help detect and prevent this. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is Credentials from Password Stores (T1555). The adversary opens a password manager or browser credential store. Process access to browser profile paths is a useful signal. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Steal or Forge Kerberos Tickets (T1558). The adversary obtains or forges tickets in a Windows domain. Domain controller events and unusual ticket requests provide evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Steal Web Session Cookie (T1539). The adversary copies a session cookie to reuse a web login without a password. Browser artifact access and token use from a new device are signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Foothold on a host"] --> B["Access sensitive object"]
B["Access sensitive object"] --> C["Credential material obtained"]
C["Credential material obtained"] --> D["Login from a new context"]
E["File and memory telemetry"] --> F["Detection strategy"]
F["Detection strategy"] --> G["Sensitive access alert"]
H["Identity telemetry"] --> I["Unusual login alert"]
```

The diagram shows two detection paths. The first watches the host for access to sensitive objects. The second watches identity systems for reuse of the stolen material. Using both paths is important because an adversary may evade one but not the other.

### Synthetic incident walkthrough

A fictional company alerts when a process opens a sensitive registry hive on a workstation and then a login occurs from that account on a server it has never accessed. The events map to credential dumping (T1003) and valid accounts (T1078). The responder disables the account, captures memory for analysis, and reviews other hosts for the same process. The detection worked because the team correlated host-level sensitive access with identity-level behavior instead of waiting for malware.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Process handle and memory access. Shows a process opening a sensitive process or memory region. Required for many dumping techniques. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Registry and file access. Shows reads of credential hives, configuration files, and browser stores. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Authentication events. Shows failures, successes, and ticket requests across domain and cloud identity. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is Browser and token artifacts. Shows access to cookie and token stores on endpoints. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Network authentication traffic. Shows NTLM or Kerberos exchanges from unusual hosts. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is Password policy and vault records. Shows whether weak or reused credentials are possible. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Sensitive object monitoring. Alert when a non-approved process accesses a credential store or sensitive process. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Failure threshold analysis. Detect many failed logins and distributed guessing across accounts. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Impossible context detection. Flag logins from a new device, location, or user agent. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Ticket anomaly detection. Look for unusual ticket requests and forged attributes. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Post-access review. After any credential alert, review what the account did next. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Credential protection. Enable solutions that guard credential material in memory. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Multifactor authentication. Reduces the value of a stolen password. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Password policy and rotation. Reduce weak and reused passwords. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Privileged account separation. Limit the impact of a compromised administrative account. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Secrets management. Remove plaintext credentials from scripts and configuration files. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Session revocation. Prepare to revoke tokens and cookies quickly. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Credential access often follows privilege escalation and precedes lateral movement. Stolen credentials enable valid account access (T1078) and remote services (T1021). Tickets and tokens support alternate authentication material use (T1550). A credential alert should be treated as a potential precursor to broader movement until the analyst proves otherwise.

| Related tactic | Why the link matters |
| --- | --- |
| Privilege Escalation | Elevated rights are often needed to read credential material. |
| Lateral Movement | Stolen credentials are the most common ticket to other hosts. |
| Collection | Credentials may be the target data itself. |
| Defense Evasion | Session reuse avoids malware-based detection. |

## Defensive Exercises

1. Inspect a sensitive access: Review a lab event where a process opens a protected object.
2. Count failed logins: Build a threshold from a week of benign authentication events.
3. Check browser store access: Identify which processes legitimately read browser profile files.
4. Review ticket requests: Find unusual Kerberos requests in a synthetic log set.
5. Write a post-access step: Add one follow-up check to your credential alert playbook.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Credential Access (TA0006) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "credential-access"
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



Write one sentence that names the behavior and the reason it matters. Credential access is the adversary's effort to steal account names and passwords. Common methods include dumping memory, reading password stores, guessing passwords, and capturing authentication traffic. Detection relies on sensitive object access and authentication anomalies. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For process handle and memory access, record the following: Shows a process opening a sensitive process or memory region. Required for many dumping techniques. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For registry and file access, record the following: Shows reads of credential hives, configuration files, and browser stores. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For authentication events, record the following: Shows failures, successes, and ticket requests across domain and cloud identity. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For browser and token artifacts, record the following: Shows access to cookie and token stores on endpoints. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For network authentication traffic, record the following: Shows NTLM or Kerberos exchanges from unusual hosts. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For password policy and vault records, record the following: Shows whether weak or reused credentials are possible. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Sensitive object monitoring: Alert when a non-approved process accesses a credential store or sensitive process. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Failure threshold analysis: Detect many failed logins and distributed guessing across accounts. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Impossible context detection: Flag logins from a new device, location, or user agent. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Ticket anomaly detection: Look for unusual ticket requests and forged attributes. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Post-access review: After any credential alert, review what the account did next. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Credential theft is a data problem and an identity problem at the same time. The host shows how the material was taken. The identity system shows how it was used. A team that owns only one of these sources will have an incomplete picture and may mis-scope the incident.

Session cookies and tokens weaken the value of password rotation. If an adversary holds a valid session, resetting the password may not end the access. Response playbooks must include token and session revocation for the affected identity provider.

Credential alerts have a high false positive potential. Administrators run tools that touch sensitive objects. Detect the combination of sensitive access and unusual follow-on behavior instead of blocking the tool by name.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Credential protection | A dated record showing: Enable solutions that guard credential material in memory. |
| Multifactor authentication | A dated record showing: Reduces the value of a stolen password. |
| Password policy and rotation | A dated record showing: Reduce weak and reused passwords. |
| Privileged account separation | A dated record showing: Limit the impact of a compromised administrative account. |
| Secrets management | A dated record showing: Remove plaintext credentials from scripts and configuration files. |
| Session revocation | A dated record showing: Prepare to revoke tokens and cookies quickly. |



Review point 1: watch for Not every password guess is an attack. Users mistype passwords routinely. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Legitimate tools access credential stores. Baselines are required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Token theft bypasses password change. Session revocation is needed. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Offline attacks leave no login logs. Prevention through password strength matters. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Cloud credentials differ from local ones. Separate identity telemetry is required. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for A stolen credential may be old. Verify whether the account is still valid. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Not every password guess is an attack. Users mistype passwords routinely. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Legitimate tools access credential stores. Baselines are required. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Token theft bypasses password change. Session revocation is needed. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Offline attacks leave no login logs. Prevention through password strength matters. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Cloud credentials differ from local ones. Separate identity telemetry is required. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: A stolen credential may be old. Verify whether the account is still valid. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[16-Privilege-Escalation]] [[20-Lateral-Movement]] [[27-Windows-Event-Logs-and-Sysmon]] [[28-Linux-Audit-Logs]] [[31-Detection-Coverage-and-Gaps]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Credential access turns a foothold into reusable identity. Watch sensitive objects on hosts and unusual behavior in identity systems. Correlate the two, and prepare response steps that revoke sessions as well as passwords.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Mitigations](https://attack.mitre.org/mitigations/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.