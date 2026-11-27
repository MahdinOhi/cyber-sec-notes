---
title: ATT and CK vs NIST CSF
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - cross-framework-mapping
  - mitre-attack
  - nist-csf
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/resources/versions/
  - https://www.nist.gov/cyberframework
---

# ATT and CK vs NIST CSF

This note maps MITRE ATT&CK to NIST Cybersecurity Framework version 2.0. It explains why the mapping is useful, where the two overlap, where they differ, and which items have no equivalent. Labels are analytical. The Meridian DataWorks example is fictional.

> [!info]+ Key idea
>
> ATT&CK describes adversary behavior: tactics, techniques, and procedures. NIST CSF 2.0 describes defensive outcomes. They complement each other. ATT&CK has no governance function, and CSF has no technique-level detail. Neither is a substitute for the other.

## Verified versions and official IDs

MITRE ATT&CK version 20.1, released 2026-10-13, is current, verified from the MITRE version history page on 2026-11-27. NIST CSF 2.0 is current, verified from the NIST page on the same date. ATT&CK identifiers mentioned in this note are official well-known identifiers, such as T1078 for Valid Accounts and T1566 for Phishing. Confirm every identifier against the current release before operational use.

> [!note]+ No official ATT&CK-to-CSF mapping asserted
>
> No MITRE-published mapping to CSF 2.0 was verified during research. Community crosswalks exist, but they are not official. Every relationship label in this note is analytical.

## Why this mapping is useful

1. Threat-informed defense. CSF says an organization should detect and respond. ATT&CK says which behaviors to look for.
2. Coverage analysis. A team can ask whether its CSF Detect outcomes address the techniques most relevant to its threat model.
3. Detection engineering. ATT&CK techniques guide the creation of detection rules that produce the evidence CSF outcomes need.
4. Executive communication. CSF Functions explain purpose. ATT&CK tactics explain the attacker's sequence.

Meridian uses CSF for its risk profile and ATT&CK for detection engineering. The mapping connects the two views.

## Structure of each framework

ATT&CK is a knowledge base of adversary behavior. Its Enterprise matrix organizes tactics, which are goals such as Initial Access or Credential Access. Tactics contain techniques and sub-techniques, each with an identifier. Procedures are real-world examples. Data sources and data components describe the telemetry that can reveal a technique. Mitigations describe defensive measures. STIX and TAXII provide machine-readable formats. See [[08-ATT-CK-Matrices-and-Structure]].

NIST CSF 2.0 has six Functions: Govern, Identify, Protect, Detect, Respond, and Recover. Categories and Subcategories add detail. Profiles and Tiers help organizations set targets and assess maturity.

> [!important]+ Different kinds of knowledge
>
> ATT&CK is a catalog of what attackers do. CSF is a catalog of what defenders should achieve. A technique is not a requirement, and an outcome is not a detection rule.

## Mapping diagram

```mermaid
flowchart TD
  ATK["MITRE ATT&CK v20.1"] --> TAC["Tactics"]
  ATK --> TECH["Techniques and sub-techniques"]
  ATK --> PROC["Procedures"]
  ATK --> DS["Data sources and components"]
  CSF["NIST CSF 2.0"] --> GV["Govern"]
  CSF --> ID["Identify"]
  CSF --> PR["Protect"]
  CSF --> DE["Detect"]
  CSF --> RS["Respond"]
  CSF --> RC["Recover"]
  TAC --> ID
  TECH --> DE
  DS --> DE
  TECH --> RS
  GV --> N1["No ATT&CK equivalent"]
  PR --> N2["No technique-level equivalent"]
  RC --> N3["No ATT&CK equivalent"]
```

The diagram shows that ATT&CK contributes mainly to Identify, Detect, and Respond. Govern and Recover have no behavioral counterpart.

A second diagram shows one technique feeding several Functions.

```mermaid
flowchart LR
  A["T1078 Valid Accounts"] --> B["Protect: access controls"]
  A --> C["Detect: authentication anomalies"]
  A --> D["Respond: account containment"]
```

One technique can inform prevention, detection, and response. A mapping cell that lists only one Function is incomplete.

## Overlapping areas

| ATT&CK area | CSF area | Label | Scope note |
|---|---|---|---|
| Reconnaissance and Discovery | Identify outcomes | Contextual link | ATT&CK describes attacker actions; CSF describes asset and risk knowledge |
| Initial Access techniques | Protect and Detect outcomes | Substantive overlap | Techniques are specific; outcomes are general |
| Credential Access such as T1078 | Protect identity outcomes and Detect outcomes | Substantive overlap | ATT&CK names behavior; CSF states the goal |
| Phishing such as T1566 | Protect awareness and Detect outcomes | Substantive overlap | Training outcome versus adversary procedure |
| Command and Execution techniques | Detect outcomes | Substantive overlap | ATT&CK supplies what to look for |
| Persistence techniques | Detect and Protect outcomes | Partial overlap | CSF does not enumerate persistence methods |
| Lateral Movement | Detect and Protect outcomes | Substantive overlap | Network and identity telemetry involved |
| Collection and Exfiltration | Detect and Protect data outcomes | Substantive overlap | CSF outcomes are broader |
| Impact techniques | Respond and Recover outcomes | Substantive overlap | ATT&CK is behavior; CSF is response capability |
| Data sources and components | Detect monitoring outcomes | Substantive overlap | ATT&CK is more precise about telemetry |

## Differing requirements

1. Purpose. ATT&CK is a knowledge base, not a set of requirements. CSF is a framework used to set targets and evaluate risk.
2. Granularity. ATT&CK techniques are specific behaviors. CSF Subcategories are outcomes.
3. Normative status. Neither is law, but CSF is often adopted in policy or contract. ATT&CK is generally used for analysis.
4. Governance. CSF 2.0 has a Govern Function. ATT&CK has no governance structure.
5. Recovery. CSF has a Recover Function. ATT&CK does not describe restoration processes.
6. Control design. CSF Protect outcomes cover safeguards that are not tied to a technique, such as policy or physical security. ATT&CK has no equivalent.
7. Change cadence. ATT&CK releases on a version schedule. CSF changes less frequently. A mapping must track both.

## Requirements with no equivalent

- CSF Govern Function outcomes have no ATT&CK equivalent.
- CSF Recover Function outcomes have no ATT&CK equivalent.
- CSF Profiles and Tiers have no ATT&CK equivalent.
- ATT&CK tactics such as Reconnaissance and Resource Development have no direct CSF requirement.
- ATT&CK procedures and software entries have no CSF equivalent.
- ATT&CK data source and data component identifiers have no CSF equivalent.
- ATT&CK mitigations have no one-to-one CSF Subcategory.
- The ATT&CK matrices for different platforms have no CSF equivalent.

> [!important]+ Analytical statement
>
> These findings are this note's analysis. Confirm with MITRE and NIST official material.

## Interpreting partial mappings

Use a scope note that says which slice of behavior is covered. Example: Meridian mapped Persistence techniques to Detect outcomes. The team had endpoint telemetry for common persistence mechanisms. ATT&CK also includes cloud and application persistence methods not covered by that telemetry. The label stayed partial and the scope note named the uncovered platforms.

The mapping from Govern to ATT&CK was recorded as no equivalent. That is honest. ATT&CK does not describe risk appetite or roles.

## Maintaining the mapping

- Pin ATT&CK to v20.1 and CSF to 2.0.
- Check the MITRE version history when a new ATT&CK release appears. Technique identifiers can be added, changed, or deprecated.
- Check NIST resources when CSF material changes.
- Update detection rules when techniques change. A mapping without a detection rule is theory.
- Set a recheck date. Meridian uses 2027-02-28 and sooner if either publisher releases an update.
- Record reviewer and reason for every row change.

## False equivalence traps

- Claiming that covering a CSF Detect outcome covers all ATT&CK techniques. It does not.
- Treating a technique as a requirement. ATT&CK does not mandate anything.
- Mapping a tactic to a Function and calling it equivalent. The abstraction levels differ.
- Using technique IDs from an older ATT&CK release without checking v20.1.
- Assuming a detection rule proves a CSF outcome. The rule must be tested.

## Fictional example

Meridian's detection team used ATT&CK v20.1 to review its analytics platform. It selected techniques relevant to SaaS, including T1078 Valid Accounts and T1566 Phishing. It mapped the detections to CSF Protect and Detect outcomes. The scope notes said which telemetry supported each detection.

One row was corrected. The analyst mapped T1078 only to a Protect outcome. The reviewer noted that the team also had a detection for impossible travel and new admin grants. The mapping was expanded to Detect and Respond outcomes. The corrected mapping showed the full value of the detection work. This supported the fictional coverage discussion in [[31-Fictional-Organization-Case-Study]].

## Practical: coverage from detections

The script below reads fictional detection rules and counts ATT&CK techniques covered by CSF Function. It uses the standard library.

Purpose: show where detection work supports each CSF Function. Prerequisites: Python 3.8 or later and a JSON file. Dependencies: none. No secrets are used.

```python
# attack_csf.py
# Fictional data. NOT_TESTED unless executed locally.
import json
from collections import Counter


def coverage(rules):
    counts = Counter()
    for rule in rules:
        for function in rule.get("csf_functions", []):
            counts[function] += 1
    return counts


if __name__ == "__main__":
    with open("detections.json", encoding="utf-8") as handle:
        rules = json.load(handle)
    for function, count in sorted(coverage(rules).items()):
        print(f"{function}: {count}")
```

Example fictional file:

```json
[
  {"technique": "T1078", "csf_functions": ["Protect", "Detect", "Respond"]},
  {"technique": "T1566", "csf_functions": ["Protect", "Detect"]}
]
```

Expected output format: one line per Function with a count. With this file, Detect is 2, Protect is 2, and Respond is 1. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. Missing files raise `FileNotFoundError`. Security considerations: detection metadata is internal. Limitations: a count does not measure detection quality or coverage of all techniques. Testing method: add a rule with Govern and confirm a new line. Validation status: NOT_TESTED.

## Summary

ATT&CK v20.1 and NIST CSF 2.0 overlap in the Detect and Respond areas and partially in Identify and Protect. ATT&CK has no governance or recovery counterpart. CSF has no technique-level detail. Use official ATT&CK IDs and the NIST page as starting points, label analytical rows, and state the telemetry scope in each partial row. Related notes are [[48-ATT-CK-vs-CIS-Controls]] and [[49-Master-Cross-Framework-Matrix]].

### Detailed worked mapping rows

The table below expands the pair into rows with scope notes. ATT&CK identifiers are official well-known examples. Confirm every identifier against v20.1 before operational use. All labels are analytical.

| ATT&CK area | CSF 2.0 area | Label | Scope note |
|---|---|---|---|
| T1078 Valid Accounts | Protect identity outcomes | Substantive | Also maps to Detect and Respond |
| T1566 Phishing | Protect awareness outcomes | Substantive | Detection also applies |
| T1059 Command and Scripting | Detect monitoring outcomes | Substantive | Requires process telemetry |
| T1021 Remote Services | Protect boundary and Detect | Substantive | Network and identity data |
| Credential Access techniques | Protect identity outcomes | Substantive | CSF does not name techniques |
| Persistence techniques | Detect monitoring outcomes | Partial | Only common mechanisms covered |
| Defense Evasion techniques | Detect and Audit outcomes | Substantive | Log protection matters |
| Discovery techniques | Identify asset outcomes | Contextual | Different purpose |
| Lateral Movement | Detect monitoring outcomes | Substantive | Telemetry dependent |
| Exfiltration | Protect data and Detect | Substantive | CSF outcomes are broader |
| Impact techniques | Respond and Recover | Substantive | ATT&CK describes attack effect |
| Data sources and components | Detect monitoring outcomes | Substantive | ATT&CK is more precise |
| Reconnaissance tactic | No direct CSF outcome | Contextual | Related to Identify but not the same |
| Govern Function | No ATT&CK equivalent | No equivalent | No governance content |
| Profiles and Tiers | No ATT&CK equivalent | No equivalent | CSF constructs |

### What the official sources cover and what they do not

MITRE publishes ATT&CK with dated versions and official identifiers. NIST publishes CSF 2.0 and Informative References. Neither source verified during research provides an official ATT&CK-to-CSF crosswalk. Community work exists and can be a lead. It is not an official mapping.

A detection rule is not an ATT&CK requirement. ATT&CK describes behavior. It does not mandate a control or a threshold. CSF does not specify a technique. The mapping joins two different kinds of knowledge.

### Five false equivalence scenarios for this pair

1. "Covering a CSF Detect outcome covers all ATT&CK techniques." It does not.
2. "A technique is a requirement." ATT&CK does not mandate anything.
3. "A tactic equals a Function." Abstraction levels differ.
4. "An old technique identifier is still valid." Check v20.1.
5. "A detection rule proves a CSF outcome." The rule must be tested and owned.

### Maintenance triggers for this pair

- MITRE publishes a new ATT&CK release.
- NIST updates CSF material.
- A technique is deprecated or an identifier changes.
- A detection rule changes.
- A threat report shows a technique relevant to the organization.

The threat report trigger is specific to this pair. ATT&CK coverage should reflect the threats the organization actually faces, not every technique in the matrix.

### A fictional review dialogue

Reviewer: "You mapped T1078 only to Protect." Mapper: "It is an account behavior, so access controls apply." Reviewer: "Do we have a detection for new admin grants?" Mapper: "Yes, added in April." Reviewer: "Then map it to Detect and Respond too. One technique can inform three Functions." The reviewer then asked about Govern. "Write no equivalent. ATT&CK has no governance layer."

### Detailed practical: technique version pinning

The script below checks that fictional detection rules pin an ATT&CK version. It uses the standard library.

```python
# technique_pin.py
# Fictional data. NOT_TESTED unless executed locally.
rules = [
    {"id": "DET-01", "technique": "T1078", "attack_version": "v20.1"},
    {"id": "DET-02", "technique": "T1566", "attack_version": ""},
]


def check(items):
    return [item["id"] for item in items if not item.get("attack_version")]


if __name__ == "__main__":
    print(check(rules))
```

Purpose: prevent detection rules from losing their version context. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. Expected output format: a list of rule identifiers. With the values above, `DET-02` appears. This output is illustrative and was not produced by execution. Error handling: a missing key is handled by `get`. Security considerations: detection metadata is internal. Limitations: the script does not verify that the technique exists in v20.1. Testing method: add a version to DET-02 and confirm an empty list. Validation status: NOT_TESTED.

### Background: behavior and outcome

ATT&CK and CSF answer different questions about the same problem. ATT&CK asks what an adversary does. CSF asks what a defender should achieve. A detection engineer uses ATT&CK to decide what to look for. A risk manager uses CSF to decide which outcomes matter.

A mapping is useful because the two views should inform each other. If a threat report shows a technique that is common in the organization's sector, the risk manager can check whether the related Detect outcome is in the target profile. The detection engineer can check whether telemetry exists for that technique. Neither check replaces the other.

### Worked example: phishing end to end

Meridian mapped phishing across three Functions. Training and email filtering mapped to Protect as substantive overlap. A reported-message workflow mapped to Detect as substantive overlap. Account containment mapped to Respond as substantive overlap. The technique T1566 was recorded on all three rows.

The team then asked what telemetry each row needed. Training needed completion records. Email filtering needed message logs. Detection needed user reports. Containment needed identity logs. The mapping turned a single technique into a complete defensive story. That is the practical value of the pair.

### Worked example: Govern revisited

A reviewer asked why Govern had no ATT&CK row. The answer was that ATT&CK has no concepts for risk appetite, roles, or policy. The row was no equivalent. The reviewer accepted it. The matrix now tells a reader that governance work must be sourced elsewhere.

### Common questions

"Does ATT&CK tell us what to prioritize?" It describes behavior. Prioritization comes from threat intelligence and risk assessment. The CSF profile can express the priority as an outcome.

"Is a technique a control?" No. It is a behavior. A mitigation is closer to a control, but ATT&CK mitigations are advisory.

"What about version drift?" ATT&CK releases change technique identifiers. Pinned versions keep a mapping interpretable.

### Operational use

Meridian's detection engineering backlog is tagged with technique identifiers and CSF Functions. A report shows which Functions receive detection support. The report is used in readiness reviews. It is not an audit opinion and is labeled as internal.

### Additional operational detail

Meridian's detection program uses this pair for quarterly coverage reviews. The team lists the techniques relevant to its sector from a fictional threat report. For each technique, it finds the detections that cover it. Then it maps those detections to CSF Functions. The result answers two questions: are we looking for the right behavior, and does that work support a stated outcome?

The fictional 2026 review found that Respond had the fewest mapped detections. The team added a containment detection for compromised accounts. That addition was recorded in the backlog with a technique identifier and a CSF Function. The mapping turned a gap into a task.

### Ten questions to ask about a row

1. Which ATT&CK technique and version are meant?
2. Which CSF Function and Category are meant?
3. Is the technique identifier confirmed in v20.1?
4. Is the CSF version pinned to 2.0?
5. Is the label the weakest honest label?
6. Is there a scope note naming the telemetry?
7. Is there a tested detection, not only a mapping?
8. Does the detection have an owner?
9. Is the row marked analytical?
10. When was it last reviewed?

The seventh question is the one that separates this pair from the others. A mapping without a detection is a theory. It can still be useful for planning. It must not be reported as coverage.

### A note on tactics

A tactic describes a goal, such as Credential Access. A Function describes a defensive outcome, such as Protect. A tactic does not map to a Function in a clean way. Several Functions can help against one tactic. Meridian maps at technique level and uses tactics only for grouping in reports.

### A note on mitigations

ATT&CK mitigations are defensive ideas. A CSF outcome can be similar. Neither is a full control. A mitigation does not include an owner, a test, or evidence. A CSF outcome does not include a technique. The mapping joins them for discussion.

### Closing interpretation

The pair is strongest in Detect and Respond. Govern and Recover have no ATT&CK counterpart. ATT&CK has no governance or policy content. CSF has no technique-level detail. Use the pair to align detection work with risk outcomes. Do not use it to claim coverage that has not been tested.

### Quick reference and final checks

Use ATT&CK v20.1 to describe adversary behavior. Use CSF 2.0 to describe defensive outcomes. Pin both versions. Use official technique identifiers and confirm them against the current release. No MITRE-published mapping to CSF 2.0 was verified, so all rows are analytical.

Five checks catch most errors. First, confirm that Govern and Recover have no ATT&CK equivalent. Second, confirm that Profiles and Tiers have no ATT&CK equivalent. Third, confirm that a mapping row is backed by a tested detection before it is reported as coverage. Fourth, confirm that telemetry is named in the scope note. Fifth, confirm that no technique is described as a requirement.

The strongest overlap is in Detect and Respond, with partial coverage of Identify and Protect. The clearest gaps are governance, recovery, and technique-level detail. A detection team can use the pair to explain its work to a risk audience. A risk team can use it to check whether a target profile reflects relevant threats.

### A note on tactics and functions

A tactic is an attacker goal. A Function is a defensive outcome. Mapping a tactic directly to a Function produces a weak claim. One tactic can require several Functions. Meridian maps at technique level and groups by tactic only in summaries. That keeps the mapping precise where it is used.

### A note on version changes

ATT&CK releases can add, change, or retire techniques. A detection that cites a retired identifier is confusing. Meridian stores the ATT&CK version with each rule. A quarterly review checks whether any rule needs an identifier update. The same review checks the CSF Function tags.

### One last check

Confirm that each row names the telemetry needed for the technique. A mapping without telemetry is a topic list. A mapping with telemetry is a detection plan. That is the practical difference between the two.

### A note on reports

A coverage report from this pair should be labeled internal. It is not an audit opinion and not a certificate. Meridian's fictional quarterly report carried that label on every page. The report listed techniques, Functions, detections, and owners. It did not list a percentage.

### Closing sentence

An honest pair separates a mapped technique from a tested detection. The first is a plan. The second is coverage. Report both, and label each.

### Reminder

ATT&CK v20.1 and CSF 2.0 were verified from official pages. No official crosswalk was verified. Every row is analytical.

## References

- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — MITRE. Accessed 2026-11-27. ATT&CK v20.1 release date confirmed.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [MITRE ATT&CK official site](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST Computer Security Resource Center. Accessed 2026-11-27.
