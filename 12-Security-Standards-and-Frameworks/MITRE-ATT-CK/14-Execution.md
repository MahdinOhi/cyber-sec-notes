---
title: "Execution"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - enterprise-tactics
  - execution
  - TA0002
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/resources/versions/
---
# Execution

> [!info]+ Key idea
>
> Execution is the adversary's use of code on a system. Command interpreters, scripts, native APIs, and user actions all qualify. Detection depends on process telemetry with command lines and parent-child relationships.

## Introduction

Execution (TA0002) is the tactic in which the adversary runs malicious code or instructions on a system. The code may be a script, a command shell line, a legitimate administrative utility used for a harmful purpose, or a payload loaded into memory.

This tactic matters because almost every later behavior requires execution. Discovery commands, credential dumping, lateral movement tools, and ransomware all begin as executed code. A defender with good process telemetry can reconstruct a large part of an intrusion; a defender without it is left with scattered alerts.

This vault organizes Enterprise tactics into fourteen study notes. ATT&CK v20.1 itself publishes fifteen Enterprise tactics. The official v20.1 matrix separates the older Defense Evasion area into two columns named Stealth (TA0005) and Defense Impairment (TA0112). The note at `17-Defense-Evasion.md` covers both columns so that the full official set is studied. Every technique identifier in this note was checked against the official v20.1 STIX release.

## Tactical Objective

The objective is to make the system perform work for the adversary. The work may be simple, such as listing users, or complex, such as loading a DLL into another process. Execution often appears immediately after initial access and repeatedly during the intrusion. Treat each execution event as a question: what ran, who launched it, what did it touch, and what did it connect to.

A tactic answers the question why an adversary performs an action. It does not name a tool or a command. The same technique can support several tactics, so a single event can appear in more than one column of the matrix. Keep the objective in mind when you triage an alert: the objective explains what the adversary is trying to achieve next.

| Attribute | Description |
| --- | --- |
| Tactic identifier | TA0002, verified in the official v20.1 Enterprise tactics list. |
| Core evidence | Process creation, command line, parent process, and module load. |
| Common enablers | Script interpreters, administrative utilities, and user interaction. |

## Techniques and Mechanisms

Execution techniques vary by how code is started. Some rely on an interpreter. Some rely on a service or scheduled task. Some rely on a user opening a file. Detection should cover the common layer of process creation and then add technique-specific signals.

Representative techniques follow.

Technique 1 is Command and Scripting Interpreter (T1059). The adversary uses a shell or scripting engine such as PowerShell, Bash, or Python. The command line and script block content are high-value evidence. Legitimate administration creates many benign matches, so context is essential. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 2 is Windows Management Instrumentation (T1047). The adversary uses WMI to run code, often remotely. Event logs and process lineage that includes WmiPrvSE are useful signals. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 3 is Scheduled Task/Job (T1053). The adversary creates a task to run code at a later time. This technique serves both execution and persistence. Creation events and task definitions are the evidence. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 4 is User Execution (T1204). The adversary relies on a user to open a file or link. Process trees beginning from a mail client or browser are especially important. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 5 is Native API (T1106). The adversary calls operating system functions directly to avoid higher-level tooling. EDR telemetry that records API behavior and module loads is needed. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

Technique 6 is Trusted Developer Utilities Proxy Execution (T1127). The adversary uses a trusted build utility to run code. The parent process appears legitimate, so signature-based trust is misleading. Use the identifier to locate the official page and read the procedures, data components, and mitigations there. Do not rely on a memory of the name alone; names change between releases.

### Attack progression diagram

```mermaid
flowchart TD
A["Initial foothold"] --> B["Interpreter or utility starts"]
B["Interpreter or utility starts"] --> C["Command line and script content"]
C["Command line and script content"] --> D["Follow-on process or network action"]
E["Process creation telemetry"] --> F["Detection strategy"]
F["Detection strategy"] --> G["Parent-child rule"]
G["Parent-child rule"] --> H["Alert with full command line"]
```

The diagram shows the execution chain. The strongest detections use several links at once: an unusual interpreter, a suspicious command line, and a follow-on action. A single link is often benign. The bottom path shows how process telemetry becomes an alert through a strategy and an analytic.

### Synthetic incident walkthrough

A fictional company sees a mail client start a scripting interpreter with a long encoded command line. The interpreter then reads a file from a temporary directory and opens an HTTPS connection. An analyst maps the event to user execution (T1204), scripting interpreter (T1059), and application layer protocol (T1071). The detection did not fire on the interpreter alone because administrators use it daily. It fired on the combination of parent process, encoded arguments, and follow-on network activity.

## Telemetry

Detection of this tactic depends on several evidence sources. In v20.1, data sources are deprecated in favor of data components referenced by analytics. The names below describe the kind of evidence to collect, not a product.

Prioritize these evidence sources.

Source 1 is Process creation. Records the executable, command line, parent, and user. The most important source for this tactic. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 2 is Script block and command logging. Shows the content passed to a scripting engine. Without it, encoded commands remain opaque. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 3 is Module and library load. Shows DLL or shared object loads that indicate injection or side loading. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 4 is Scheduled job records. Show task creation and the command that will run. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 5 is Network connection with process attribution. Shows which process initiated an outbound connection. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

Source 6 is File creation in temporary paths. Shows dropped scripts and payloads that are executed shortly after creation. Ask three questions during a coverage review: is the source collected, how long is it retained, and can an analyst query it quickly. A source that fails any question is a gap.

## Detection

Detection approaches for this tactic include the following.

Approach 1 is Parent-child correlation. Alert when an unusual parent starts an interpreter, such as a mail client or office application. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 2 is Encoded command detection. Look for long encoded arguments and decode them in a safe sandbox for review. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 3 is Rare utility monitoring. Build a baseline of interpreter usage per host and flag rare combinations. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 4 is Temporal chaining. Correlate a newly written file with its execution within a short window. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

Approach 5 is Memory and module checks. Detect code executing from writable memory or unexpected modules. Write the approach as a detection strategy first, then create platform analytics. Record the mutable elements that an operator will tune.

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

Measure 1 is Application control. Restrict which executables and scripts may run, especially on servers. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 2 is Script logging and transparency. Enable script block logging and capture full command lines. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 3 is Least privilege. Limit the damage that user-level execution can cause. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 4 is Document macro controls. Reduce user execution paths from email attachments. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 5 is Endpoint monitoring. Deploy telemetry that records process lineage and module loads. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

Measure 6 is Administration separation. Use dedicated administrative hosts so that daily browsing does not occur on privileged systems. Pair each measure with a test that proves it still works. A policy that exists only in a document is not a control.

## Related Techniques

Execution connects initial access to nearly every other tactic. A script may perform discovery (T1087), dump credentials (T1003), or move laterally (T1021). A scheduled task also provides persistence (T1053). Because execution is central, a gap in process telemetry weakens coverage across the whole matrix.

| Related tactic | Why the link matters |
| --- | --- |
| Persistence | Scheduled tasks and startup scripts persist by executing again. |
| Defense Evasion | Trusted utilities and native APIs hide the execution. |
| Credential Access | Credential dumping tools must execute to read memory. |
| Command and Control | Implants execute to establish the beacon. |

## Defensive Exercises

1. Inspect process trees: Start a benign shell from a document in a lab and verify the tree is recorded.
2. Decode a command: Safely decode an encoded command in an isolated script and describe the result.
3. Baseline interpreters: Count interpreter use per host for a week and identify outliers.
4. Test application control: Attempt to run an unapproved binary on a lab host and confirm the block.
5. Write a chain rule: Combine file creation, execution, and network connection into one analytic.

All exercises use a local lab and synthetic data. Record your observations in a table with columns for technique, data component, detection result, and tuning action.

## Practical Implementation

The example below uses synthetic data only. It does not touch a real system and it contains no secrets.

### Purpose

List active Enterprise techniques for the Execution (TA0002) tactic from a local ATT&CK v20.1 STIX bundle. This supports a tactic-scoped coverage review.

### Prerequisites and dependencies

Python 3.9 or later and the official `enterprise-attack-20.1.json` file in the same folder. No third-party package is needed. Use a lab folder and a normal user account.

### Complete code

The following block is complete. Copy it into a file before you run it.

```python
import json
from pathlib import Path

PHASE = "execution"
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



Write one sentence that names the behavior and the reason it matters. Execution is the adversary's use of code on a system. Command interpreters, scripts, native APIs, and user actions all qualify. Detection depends on process telemetry with command lines and parent-child relationships. A hypothesis is not a claim that the behavior is happening now. It is a statement of what would be worth detecting if it did happen. Share the sentence with a colleague and ask whether they read the same behavior from it.



### 2. Map the evidence



1. For process creation, record the following: Records the executable, command line, parent, and user. The most important source for this tactic. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

2. For script block and command logging, record the following: Shows the content passed to a scripting engine. Without it, encoded commands remain opaque. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

3. For module and library load, record the following: Shows DLL or shared object loads that indicate injection or side loading. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

4. For scheduled job records, record the following: Show task creation and the command that will run. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

5. For network connection with process attribution, record the following: Shows which process initiated an outbound connection. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.

6. For file creation in temporary paths, record the following: Shows dropped scripts and payloads that are executed shortly after creation. Before you write a query, open one real event from the lab and confirm that the fields exist. If a field is absent, change the collection plan instead of weakening the detection.



### 3. Define the alert



1. Parent-child correlation: Alert when an unusual parent starts an interpreter, such as a mail client or office application. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

2. Encoded command detection: Look for long encoded arguments and decode them in a safe sandbox for review. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

3. Rare utility monitoring: Build a baseline of interpreter usage per host and flag rare combinations. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

4. Temporal chaining: Correlate a newly written file with its execution within a short window. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.

5. Memory and module checks: Detect code executing from writable memory or unexpected modules. Write the rule so a reader can see which field triggers the alert and which value an operator may tune.



### 4. Tune and measure



Run the rule against benign activity before you enable alerting. Count how many benign events match, and record the reason for each match. Adjust the mutable elements, not the underlying behavior description. Then replay the synthetic incident from this note and confirm that the rule produces an alert. Record both results in a test file with the date and the catalog version.



A rule that passes a lab test is not finished. If it runs in production, watch the false positive rate for two weeks. A high rate means the hypothesis was too broad or the local tuning values were wrong. A zero rate can be worse: it may mean the rule never sees the evidence it needs. Use the checklist below to decide which case you have.

## Advanced Analysis and Operational Challenges

Interpreters are dual-use. The same PowerShell or Bash engine that an administrator needs is also an adversary tool. A rule that blocks all scripting will fail operationally. A rule that looks for unusual parent processes, encoded arguments, and rare command patterns is more sustainable.

Command line data has privacy implications because it may contain passwords or personal information passed as arguments. A logging program should define collection scope, masking rules, and retention. This is a policy decision that belongs to the organization, not to ATT&CK.

Execution in memory can bypass file-centric monitoring. A defender who relies only on file creation events will miss reflective loading and direct API use. Endpoint telemetry that captures module loads and memory behavior is needed for those cases.

## Review Checklist and Evidence



Use this checklist during a peer review. Each row names a check and the evidence that should exist. A check without evidence is an assertion, not a result.



| Check | Evidence to keep |
| --- | --- |
| Application control | A dated record showing: Restrict which executables and scripts may run, especially on servers. |
| Script logging and transparency | A dated record showing: Enable script block logging and capture full command lines. |
| Least privilege | A dated record showing: Limit the damage that user-level execution can cause. |
| Document macro controls | A dated record showing: Reduce user execution paths from email attachments. |
| Endpoint monitoring | A dated record showing: Deploy telemetry that records process lineage and module loads. |
| Administration separation | A dated record showing: Use dedicated administrative hosts so that daily browsing does not occur on privileged systems. |



Review point 1: watch for Process logs can be disabled. An adversary with privilege may stop collection. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 2: watch for Command lines can be misleading. Arguments may be encoded or spoofed. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 3: watch for Legitimate tools dominate. Most interpreter use is benign. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 4: watch for Memory execution leaves few file artifacts. File monitoring alone is insufficient. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 5: watch for Cloud execution differs. Serverless and management APIs have different evidence. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.

Review point 6: watch for A blocked command is not a blocked intrusion. An adversary may try another path. Keep a short note that states whether the limit applies here and what decision followed. A reviewer who sees the note can distinguish a deliberate exception from an oversight.



Close the review by naming three artifacts: the detection strategy or rule, the synthetic test result, and the mitigation evidence. Store them together. When the catalog version changes, repeat the review against the same three artifacts so that differences are easy to see.

## Limits and Misconceptions

Common mistakes follow.

Limit 1: Process logs can be disabled. An adversary with privilege may stop collection. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 2: Command lines can be misleading. Arguments may be encoded or spoofed. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 3: Legitimate tools dominate. Most interpreter use is benign. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 4: Memory execution leaves few file artifacts. File monitoring alone is insufficient. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 5: Cloud execution differs. Serverless and management APIs have different evidence. State the limit in the detection documentation so that a future reader does not over-claim.

Limit 6: A blocked command is not a blocked intrusion. An adversary may try another path. State the limit in the detection documentation so that a future reader does not over-claim.

> [!warning]+ Coverage is not security
>
> A mapped tactic does not mean the environment is safe. ATT&CK describes behavior, not risk, and it is not a complete framework. A coverage report proves only that a technique was considered. Validate controls, test telemetry, and review incidents before you claim protection.

## Relationship to Other Notes

Related notes in this domain: [[13-Initial-Access]] [[15-Persistence]] [[17-Defense-Evasion]] [[26-Endpoint-and-Process-Telemetry]] [[27-Windows-Event-Logs-and-Sysmon]].

External domains are referenced by path text, for example `05-Linux-and-Ethical-Hacking-Tools/` for command examples and `10-Malware-Analysis/` for sample behavior. Do not duplicate those explanations here.

## Summary

Execution is the work an adversary performs on a system. Process creation with command line and parent context is the foundation of detection. Combine several weak signals into a behavior chain, and treat legitimate tool use as a tuning problem rather than a reason to stop monitoring.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Tactics](https://attack.mitre.org/tactics/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Analytics](https://attack.mitre.org/analytics/) — MITRE or project documentation. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE or project documentation. Accessed 2026-11-27.