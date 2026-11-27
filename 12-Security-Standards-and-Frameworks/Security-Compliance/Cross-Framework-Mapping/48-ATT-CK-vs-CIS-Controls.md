---
title: ATT and CK vs CIS Controls
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - cross-framework-mapping
  - mitre-attack
  - cis-controls
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/resources/versions/
  - https://www.cisecurity.org/controls/v8-1
---

# ATT and CK vs CIS Controls

This note maps MITRE ATT&CK version 20.1 to CIS Controls version 8.1. It explains why the mapping helps, where the documents overlap, where they differ, and which elements have no equivalent. Labels are analytical. The fictional Meridian DataWorks example is invented.

> [!info]+ Key idea
>
> ATT&CK describes how attackers behave. CIS Controls v8.1 describes what defenders should do. The two overlap in detection, logging, access, and vulnerability management. ATT&CK has no Implementation Groups, and CIS has no technique identifiers.

## Verified versions and official IDs

ATT&CK v20.1, released 2026-10-13, is current, verified from the MITRE version history page on 2026-11-27. CIS Controls v8.1 is current, verified from the official CIS page on the same date. The CIS page states that v8.1 realigned its mappings to NIST CSF 2.0 and points to mapping resources. This note mentions well-known official ATT&CK identifiers such as T1078 Valid Accounts and T1566 Phishing. Confirm them against the current release before operational use.

> [!note]+ Official mapping status
>
> No CIS-published ATT&CK mapping was verified during research. Every relationship label here is analytical. Check CIS resources before formal use.

## Why this mapping is useful

1. Threat-informed implementation. CIS tells a team which safeguards to build. ATT&CK tells the team which behaviors those safeguards should stop or reveal.
2. Safeguard validation. A control can be checked against the techniques it should affect. A gap in technique coverage often means a safeguard is incomplete.
3. Detection engineering. ATT&CK techniques guide the telemetry requirements that make CIS logging and monitoring safeguards useful.
4. Prioritization support. CIS already prioritizes safeguards. ATT&CK can refine priorities with threat relevance.

Meridian uses CIS as its implementation checklist and ATT&CK for detection work. The mapping connects the two.

## Structure of each framework

ATT&CK is a knowledge base organized into tactics, techniques, sub-techniques, procedures, data sources, data components, and mitigations. Enterprise tactics include Reconnaissance, Resource Development, Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Credential Access, Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, and Impact.

CIS Controls v8.1 has 18 Controls with safeguards and three Implementation Groups, IG1, IG2, and IG3. IG1 is essential cyber hygiene. Controls cover inventory, data protection, secure configuration, account management, access control, continuous vulnerability management, audit logging, email and browser protection, malware defense, data recovery, network management and monitoring, security awareness, service provider management, application security, incident response, and penetration testing. Exact safeguard identifiers must be read from the official document.

## Mapping diagram

```mermaid
flowchart TD
  ATK["MITRE ATT&CK v20.1"] --> TAC["Tactics and techniques"]
  ATK --> DS["Data sources and components"]
  CIS["CIS Controls v8.1"] --> SAF["18 Controls and safeguards"]
  CIS --> IG["Implementation Groups"]
  TAC --> SAF
  DS --> SAF
  IG --> N1["No ATT&CK equivalent"]
  TAC --> N2["No CIS technique identifiers"]
```

The diagram shows that techniques and data sources relate to safeguards. Implementation Groups and technique identifiers are unmatched.

A second diagram shows one technique and several safeguards.

```mermaid
flowchart LR
  A["T1078 Valid Accounts"] --> B["Account management safeguards"]
  A --> C["Access control safeguards"]
  A --> D["Audit log safeguards"]
  A --> E["Incident response safeguards"]
```

One technique can touch several Controls. A one-to-one mapping would lose most of the value.

## Overlapping areas

| ATT&CK area | CIS side | Label | Scope note |
|---|---|---|---|
| Initial Access techniques | Email and browser protections, network monitoring | Substantive overlap | CIS safeguards are prescriptive |
| Valid Accounts such as T1078 | Account and access Controls | Substantive overlap | ATT&CK names behavior, CIS sets process |
| Phishing such as T1566 | Security awareness and email Controls | Substantive overlap | Training versus adversary procedure |
| Execution and Persistence | Endpoint and configuration Controls | Partial overlap | CIS does not enumerate techniques |
| Privilege Escalation | Account management Controls | Partial overlap | ATT&CK is more specific |
| Defense Evasion | Audit log and malware defense Controls | Substantive overlap | Telemetry matters |
| Credential Access | Account and access Controls | Substantive overlap | CIS includes MFA and credential guidance |
| Discovery and Lateral Movement | Network monitoring and boundary Controls | Substantive overlap | ATT&CK supplies behavior detail |
| Collection and Exfiltration | Data protection and network Controls | Substantive overlap | CIS focuses on safeguards |
| Impact | Data recovery and incident response Controls | Substantive overlap | Recovery versus attack effect |
| Data sources and components | Audit log Control | Substantive overlap | ATT&CK is more precise about telemetry |
| Penetration testing procedures | Control 18 theme | Contextual link | Emulation is not the same as a test program |

## Differing requirements

1. Normative status. CIS is a prioritized set of recommended safeguards. ATT&CK is descriptive knowledge about adversary behavior.
2. Implementation Groups. IG1, IG2, and IG3 have no ATT&CK counterpart.
3. Technique identifiers. ATT&CK uses stable technique identifiers. CIS uses safeguard identifiers from a different scheme.
4. Governance themes. CIS v8.1 includes a Governance-oriented function through its mappings and design. ATT&CK has no governance content.
5. Recovery. CIS has a data recovery Control. ATT&CK Impact techniques describe destruction, not restoration.
6. Awareness and training. CIS has a security awareness Control. ATT&CK has no training program.
7. Version cadence. ATT&CK publishes dated releases. CIS publishes Controls versions. A mapping must pin both.

## Requirements with no equivalent

- CIS Implementation Groups have no ATT&CK equivalent.
- CIS safeguard identifiers and priority order have no ATT&CK equivalent.
- CIS Benchmarks and their assessment tools have no ATT&CK equivalent.
- CIS security awareness and service provider Controls have no direct technique-level equivalent.
- ATT&CK tactics such as Reconnaissance and Resource Development have no direct CIS Control.
- ATT&CK procedures, groups, and software entries have no CIS equivalent.
- ATT&CK data source identifiers have no CIS equivalent.
- ATT&CK mitigations have no one-to-one CIS safeguard.

> [!important]+ Analytical statement
>
> These findings are this note's analysis. Confirm with official MITRE and CIS material.

## Interpreting partial mappings

Partial rows need a scope note that names the uncovered techniques. Example: Meridian mapped Execution techniques to endpoint and configuration safeguards. The team had application control and EDR. ATT&CK also includes scripting and container techniques that the controls did not address. The label stayed partial and the scope note named those techniques.

For Defense Evasion, the mapping was substantive because the audit log Control covered collection and retention. The uncovered part was specific evasion behaviors such as log clearing, which required an alerting rule. The scope note named the rule.

## Maintaining the mapping

- Pin ATT&CK to v20.1 and CIS to v8.1.
- Check MITRE version history when a new ATT&CK release appears. Technique identifiers can change.
- Check CIS resources when v8.1 is updated or mappings are revised.
- Update detection rules when techniques change.
- Set a recheck date. Meridian uses 2027-02-28 and sooner if either publisher changes.
- Record reviewer and reason for every row change.

## False equivalence traps

- Treating a CIS Control as covering all techniques in a tactic. Tactics contain many techniques.
- Claiming IG1 equals a basic ATT&CK coverage level. They are different concepts.
- Using an old ATT&CK technique identifier without checking v20.1.
- Assuming a CIS safeguard satisfies a technique completely. Techniques have many procedures.
- Reporting a mapping as a detection coverage assessment. Coverage needs tested rules.

## Fictional example

Meridian's detection team reviewed CIS safeguards against techniques relevant to its SaaS platform. It mapped T1078 Valid Accounts to account management, access control, and audit logging safeguards. The label was substantive overlap. The scope note said that the team had detections for new admin grants and impossible travel.

One row was corrected. The analyst mapped Phishing only to the awareness Control. The reviewer pointed to the email protection Control and the detection rules for reported messages. The mapping was expanded. The corrected row showed that training alone was not the whole defense. This aligns with the fictional control catalog in [[32-Control-Mapping-Case-Study]].

## Practical: safeguard to technique count

The script below reads fictional mapping rows and counts techniques linked to each CIS Control theme. It uses the standard library.

Purpose: show which safeguards carry the most threat coverage. Prerequisites: Python 3.8 or later and a JSON file. Dependencies: none. No secrets are used.

```python
# cis_attack.py
# Fictional data. NOT_TESTED unless executed locally.
import json
from collections import Counter


def techniques_per_control(rows):
    counts = Counter()
    for row in rows:
        if row.get("label") in {"Direct overlap", "Substantive overlap",
                                "Partial overlap"}:
            counts[row["cis_control"]] += len(row.get("techniques", []))
    return counts


if __name__ == "__main__":
    with open("cis_attack.json", encoding="utf-8") as handle:
        rows = json.load(handle)
    for control, count in sorted(techniques_per_control(rows).items()):
        print(f"{control}: {count}")
```

Expected output format: one line per CIS Control theme with a technique count. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. Missing files raise `FileNotFoundError`. Security considerations: internal fictional data only. Limitations: a count is not a measure of detection strength. Testing method: add a technique to a row and confirm the count rises. Validation status: NOT_TESTED.

## Summary

ATT&CK v20.1 and CIS Controls v8.1 overlap across detection, logging, access, and recovery themes. Implementation Groups, safeguard identifiers, and Benchmarks have no ATT&CK equivalent. Techniques, procedures, and data source identifiers have no CIS equivalent. Pin versions, use official technique IDs, label analytical rows, and name uncovered techniques in partial rows. Related notes are [[47-ATT-CK-vs-NIST-CSF]] and [[49-Master-Cross-Framework-Matrix]].

### Detailed worked mapping rows

The table below expands the pair into rows with scope notes. ATT&CK identifiers are official well-known examples. Confirm them against v20.1. All labels are analytical.

| ATT&CK area | CIS v8.1 side | Label | Scope note |
|---|---|---|---|
| T1566 Phishing | Awareness and email protection themes | Substantive | Training plus email controls |
| T1078 Valid Accounts | Account and access themes | Substantive | Also touches logging and response |
| T1059 Command and Scripting | Endpoint and configuration themes | Partial | CIS does not name scripting techniques |
| Persistence techniques | Endpoint and log themes | Partial | Cloud methods not covered locally |
| Privilege Escalation | Account management themes | Partial | ATT&CK is more specific |
| Defense Evasion | Audit log and malware themes | Substantive | Telemetry matters |
| Credential Access | Account and access themes | Substantive | MFA and credential controls |
| Discovery | Network monitoring themes | Substantive | Different purpose |
| Lateral Movement | Boundary and monitoring themes | Substantive | Network and identity data |
| Exfiltration | Data protection and network themes | Substantive | CIS focuses on safeguards |
| Impact | Recovery and incident themes | Substantive | Recovery versus attack effect |
| Data sources | Audit log theme | Substantive | ATT&CK is more precise about telemetry |
| Reconnaissance tactic | No direct CIS Control | Contextual | Related to Identify activities |
| Implementation Groups | No ATT&CK equivalent | No equivalent | Adoption subsets |
| CIS Benchmarks | No ATT&CK equivalent | No equivalent | Separate configuration program |

### What the official sources cover and what they do not

CIS states that v8.1 realigned mappings to NIST CSF 2.0 and points to mapping resources. It does not publish an ATT&CK crosswalk that was verified here. MITRE publishes ATT&CK and its version history. ATT&CK does not prescribe safeguards.

A mapping from a security vendor may claim to connect the two. Treat it as a lead. A lead is not an official source. Meridian labels all rows analytical.

### Five false equivalence scenarios for this pair

1. "A CIS Control covers all techniques in a tactic." Tactics contain many techniques.
2. "IG1 equals a basic ATT&CK coverage level." Different concepts.
3. "An old technique identifier is fine." Check v20.1.
4. "A safeguard satisfies a technique completely." Techniques have many procedures.
5. "A mapping is a detection coverage assessment." Coverage needs tested rules.

### Maintenance triggers for this pair

- MITRE publishes a new ATT&CK release.
- CIS updates the Controls or mapping resources.
- A technique identifier is deprecated.
- A detection rule changes.
- A threat report raises the relevance of a technique.
- The CIS Implementation Group changes.

The group change trigger matters. Moving from IG1 to IG2 adds safeguards. New safeguards can change which techniques are covered.

### A fictional review dialogue

Reviewer: "You mapped Phishing only to the awareness Control." Mapper: "Training addresses phishing." Reviewer: "What about the email protection Control and the reported-message detection?" Mapper: "Those exist too." Reviewer: "Expand the row. Phishing is not solved by training alone." The reviewer then asked about IG1. "No equivalent is correct. Do not try to invent an ATT&CK tier."

### Detailed practical: technique to safeguard count

The script below counts fictional techniques linked to each CIS theme. It uses the standard library.

```python
# safeguard_count.py
# Fictional data. NOT_TESTED unless executed locally.
rows = [
    {"control": "Control 6", "techniques": ["T1078"]},
    {"control": "Control 14", "techniques": ["T1566"]},
    {"control": "Control 8", "techniques": ["T1078", "T1059"]},
]


def counts(items):
    result = {}
    for item in items:
        result[item["control"]] = len(item["techniques"])
    return result


if __name__ == "__main__":
    print(counts(rows))
```

Purpose: show where threat coverage concentrates. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. Expected output format: a dictionary of counts. With the values above, Control 8 has 2. This output is illustrative and was not produced by execution. Error handling: an empty technique list counts as zero. Security considerations: internal fictional data only. Limitations: a count is not a measure of detection quality. Testing method: add a technique to a row and confirm the count rises. Validation status: NOT_TESTED.

### Background: adversary behavior and defensive priorities

ATT&CK and CIS Controls are often used together in security operations. CIS gives a prioritized work list. ATT&CK gives a map of attacker behavior. The combination supports a question that neither answers alone: which of our safeguards stop or reveal the techniques most relevant to us?

The answer is not a simple coverage percentage. A safeguard can affect a technique indirectly. A technique can require several safeguards. A detection rule can reveal a behavior that no safeguard prevents. A mapping should represent those relationships with labels and scope notes, not with a single score.

### Worked example: valid accounts end to end

Meridian mapped T1078 Valid Accounts across four CIS themes. Account management and access control themes were substantive overlaps. The audit log theme was substantive because telemetry supported detection. The incident response theme was substantive because containment was documented.

The team then checked the implementation groups. The relevant safeguards were in IG1 and IG2. Because Meridian had adopted IG1 plus selected IG2 safeguards, the mapping was valid. A change to IG adoption would require a recheck. That trigger is specific to this pair.

### Worked example: reconnaissance revisited

Reconnaissance has no direct CIS safeguard. The team recorded a contextual link to asset and exposure management work. The row explains that the relationship is thematic, not a requirement match. A reader who wants a control for reconnaissance must look at protective safeguards that reduce exposed information.

### Common questions

"Does CIS cover every ATT&CK technique?" No. ATT&CK is broader than any control list.

"Can we score coverage as a percentage?" Only with a clearly defined method. A percentage without a population is meaningless. Meridian counts techniques with at least one tested detection rather than techniques with a mapping row.

"What about CIS Benchmarks?" They are configuration guides, separate from the Controls. They have no ATT&CK equivalent.

### Operational use

Meridian's detection backlog uses CIS theme tags to find owners. A detection for a technique is assigned to the team that owns the related CIS safeguard. That makes ownership concrete. The mapping is reviewed when a new ATT&CK release changes technique identifiers.

### Additional operational detail

Meridian uses this pair when assigning detection engineering work. Each detection rule has a technique identifier and a CIS theme. The theme determines the owner. That simple rule removed a recurring problem: detectors were written for behaviors that nobody owned. After the mapping was introduced, every detection had a team and a review date.

The fictional 2026 backlog had eleven rules. Four belonged to the audit log theme. Three belonged to account and access themes. Two belonged to endpoint configuration. One belonged to network monitoring. One belonged to incident response. The distribution was reviewed in the quarterly meeting. The team noted that malware defense had no detection rules. That was a real gap in the fictional program.

### Ten questions to ask about a row

1. Which ATT&CK technique and version are meant?
2. Which CIS Control or theme is meant?
3. Is the technique identifier confirmed in v20.1?
4. Is CIS pinned to v8.1?
5. Is the label the weakest honest label?
6. Is there a scope note naming the telemetry?
7. Is there a tested detection, not only a mapping?
8. Does the CIS theme have a named owner?
9. Is the row marked analytical?
10. When was it last reviewed?

The eighth question is specific to this pair. A CIS theme without an owner cannot receive a detection task. Meridian assigns owners before mapping techniques.

### A note on implementation groups

IG adoption decides which safeguards exist. A detection that depends on a safeguard in IG2 will not work in an IG1-only organization. The mapping row must say which group is needed. The fictional program adopted IG1 plus selected IG2 safeguards. The mapping recorded that scope. A change to IG adoption requires a recheck.

### A note on benchmarks

CIS Benchmarks are separate configuration guides. They can support detection by making configuration deviations visible. They are not part of the Controls and have no ATT&CK equivalent. Meridian keeps them in a separate register.

### Closing interpretation

The pair is strongest for detection and response work. Implementation Groups, safeguard identifiers, and Benchmarks have no ATT&CK equivalent. Techniques, procedures, and data components have no CIS equivalent. Use the pair to assign and prioritize detection work. Do not use it to claim that a safeguard stops a technique without a test.

### Quick reference and final checks

Use ATT&CK v20.1 for adversary behavior. Use CIS Controls v8.1 for prioritized safeguards. Pin both versions. Use official technique identifiers. No CIS-published ATT&CK mapping was verified, so all rows are analytical.

Five checks catch most errors. First, confirm that Implementation Groups have no ATT&CK equivalent. Second, confirm that CIS Benchmarks have no ATT&CK equivalent. Third, confirm that a row is backed by a tested detection before it is reported as coverage. Fourth, confirm that the CIS theme has a named owner. Fifth, confirm that no technique is described as a safeguard.

The strongest overlap is in account, access, audit, endpoint, and incident themes. The clearest gaps are implementation groups, benchmarks, technique identifiers, and adversary tactics with no defensive counterpart. A detection team can use the pair to assign work to the right CIS owner.

### A note on ownership

A detection rule without an owner is noise. Meridian assigns each rule to the team that owns the related CIS safeguard. The mapping supplies that link. The fictional review in [[31-Fictional-Organization-Case-Study]] found one theme with no detections at all. That was recorded as a gap rather than hidden.

### A note on updates

A new ATT&CK release can change technique identifiers. A new CIS release can change safeguard wording. Either event triggers a mapping review. Meridian also reviews after a threat report raises the relevance of a technique. That third trigger keeps the mapping tied to real threats rather than to a static matrix.

### One last check

Confirm that each row names the CIS owner. A detection assigned to a theme with no owner will not be maintained. The mapping is a responsibility tool as much as a translation tool. That fact is easy to forget in a technical review.

### A note on coverage claims

A technique with a mapping row is not a technique with a working detection. Meridian's fictional report distinguished "mapped" from "detected" with two separate columns. The distinction prevented the team from claiming coverage for techniques that had only a discussion. It is a small discipline with a large effect on trust.

### Closing paragraph

An honest pair names the owner beside every technique. It separates mapped from detected. It records the ATT&CK version and the CIS version on the same line. It lists the themes with no detections as openly as the themes with many. Those habits turn a mapping into a work tool rather than a slide. Meridian's fictional quarterly review used exactly that format, and the team could act on the result without another meeting.

### Reminder

ATT&CK v20.1 and CIS Controls v8.1 were verified from official pages. No CIS-published ATT&CK mapping was verified. Every row is analytical and needs a version tag.

### Last line

A technique without a tested detection is a plan, not coverage.

## References

- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE. Accessed 2026-11-27. ATT&CK v20.1 release date confirmed.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27. Official mapping resources referenced.
- [MITRE ATT&CK official site](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST Computer Security Resource Center. Accessed 2026-11-27.
