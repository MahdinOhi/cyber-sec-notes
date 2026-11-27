---
title: Annex A Overview
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Intermediate
tags:
  - iso-27001
  - annex-a
  - controls
  - themes
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
  - ISO/IEC 27002 control guidance public summaries
---

# Annex A Overview

> [!info]+ Key idea
>
> Annex A lists control topics that an organization may select through risk treatment. The topics are candidates, not an automatic checklist. The Statement of Applicability records which ones apply and why.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note describes control themes in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified. Control numbering is presented as widely used learning shorthand, not as a confirmed official structure.

---

## What Annex A is

An annex is a section added at the end of a document. In ISO/IEC 27001 the annex lists control topics that support the management system. The organization does not implement every topic by default. It selects topics through the risk treatment process described in clause 6 and executed in clause 8.

The result of selection is the Statement of Applicability, shortened to SoA. The SoA names applicable topics, explains why, states implementation status, and records reasons for exclusions. Auditors test the topics marked applicable.

> [!warning+] Common mistake
>
> Two errors appear often. The first is implementing every topic without a risk reason. The second is excluding topics without a recorded reason. Both weaken the risk-based logic.

## Themes A.5 through A.18

This category uses the theme grouping widely found in public learning material. The numbering runs from A.5 to A.18. A learner should treat the labels as a way to organize study. An implementer must check the official document for the edition in use.

| Theme | Short name | Main concern |
|---|---|---|
| A.5 | Information security policies | Rules and direction |
| A.6 | Information security organization | Roles, authority, coordination |
| A.7 | Human resource security | People through their employment lifecycle |
| A.8 | Asset management | Knowing and handling what has value |
| A.9 | Access control | Who can reach what |
| A.10 | Cryptography | Protection through encryption and keys |
| A.11 | Physical and environmental security | Facilities and equipment |
| A.12 | Operations security | Day-to-day handling and logging |
| A.13 | Communication security | Networks and information transfer |
| A.14 | Information systems acquisition | Secure build and change |
| A.15 | Supplier relationships | Third parties and contracts |
| A.16 | Incident management | Events, response, and learning |
| A.17 | Business continuity | Continuity and recovery |
| A.18 | Compliance | Legal, contractual, and policy adherence |

The table is a learning map. It is not a reproduction of official titles or control text.

```mermaid
flowchart TD
  R["Risk assessment"] --> T["Risk treatment decision"]
  T --> S["Select candidate control topics"]
  S --> SOA["Statement of Applicability"]
  SOA --> I["Implement applicable controls"]
  I --> E["Collect evidence"]
  E --> M["Monitor and audit"]
  M --> U["Update risk and SoA"]
  U --> R
```

The diagram shows how annex topics enter the system. Selection happens after risk evaluation. Evidence feeds monitoring. Monitoring feeds updated risk decisions. The loop prevents the annex from becoming a static checklist.

## Relationship to guidance

The requirements document states what the organization must demonstrate. The control guidance document explains how to think about each topic. This category keeps the roles separate.

When a note in this category describes implementation, it offers original examples. It does not quote a guidance document. When a note lists evidence, it suggests what an auditor might reasonably expect. It does not claim that a specific evidence format is required.

> [!important]+ Requirements versus guidance
>
> A topic becomes applicable because the risk treatment selected it. It does not become mandatory merely because a guidance text describes it. The SoA is the record that makes the decision official for that organization.

## Objective, risk, implementation, evidence, monitoring, gaps

Each theme note in this category follows a consistent teaching pattern. The pattern is a learning aid, not an official template.

1. Objective. What the theme is trying to achieve.
2. Risk. What goes wrong when the objective is not met.
3. Implementation. Practical actions in technical and organizational terms.
4. Evidence. Records that show the actions happened.
5. Monitoring. How to check that the theme keeps working.
6. Gaps. Common weaknesses and audit findings.

This consistency helps a reader compare themes. It also supports the audit questions that follow later in each note.

## How to select topics

Selection should follow a defensible sequence.

1. Identify the risk and the property it threatens.
2. Consider treatment options: modify, avoid, share, or retain.
3. If modification is chosen, identify candidate control topics.
4. Decide whether each candidate is applicable and why.
5. Record the decision in the SoA with status and owner.
6. Implement and verify the selected controls.
7. Keep exclusions with reasons.

A topic may be partially applicable. Record the part that applies and the part that does not. A blanket yes or no can hide a gap.

## Control classes

Controls can be grouped by how they work.

- Preventive controls stop an unwanted event, such as access rules.
- Detective controls reveal an event, such as log monitoring.
- Corrective controls restore state, such as recovery from backup.
- Deterrent controls discourage action, such as warnings and visible policy.
- Administrative controls rely on rules and people, such as approval steps.
- Technical controls rely on systems, such as encryption.

A resilient design uses more than one class. If a preventive control fails, a detective control should reveal it. If harm occurs, a corrective control should restore service.

## Common implementation patterns

Several patterns appear across themes.

- Assign a named owner for each control.
- Write a short procedure that a new person can follow.
- Produce evidence as part of the work, not later.
- Keep identifiers that link controls to risks and evidence.
- Review the control at a planned frequency.
- Test recovery and failure paths, not only happy paths.
- Record exceptions and decisions.

These patterns are good practice. They are not presented as mandatory wording from a standard.

## Practical example: control topic catalogue

The script below validates a small control catalogue. It is a learning example.

Purpose: find control records missing an owner, risk link, or evidence type.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`json`, `pathlib`).

Installation: save data as `control_catalogue.json` and script as `check_catalogue.py`.

```json
[
  {"topic": "A.5", "title": "Policies", "owner": "Security Manager", "risk_ids": ["R-001"], "evidence_type": "approved policy"},
  {"topic": "A.9", "title": "Access control", "owner": "IT Operations Lead", "risk_ids": ["R-004"], "evidence_type": "access review"},
  {"topic": "A.11", "title": "Physical security", "owner": "", "risk_ids": [], "evidence_type": ""}
]
```

```python
import json
from pathlib import Path

controls = json.loads(Path("control_catalogue.json").read_text(encoding="utf-8"))
problems = []
for item in controls:
    topic = item.get("topic", "?")
    if not (item.get("owner") or "").strip():
        problems.append(f"{topic}: no owner")
    if not item.get("risk_ids"):
        problems.append(f"{topic}: no linked risk")
    if not (item.get("evidence_type") or "").strip():
        problems.append(f"{topic}: no evidence type")

print("\n".join(problems) if problems else "catalogue passes basic checks")
```

Explanation: the script checks each record for an owner, at least one linked risk, and a named evidence type. The sample flags the A.11 record on all three checks. These are local data quality rules.

Execution: run `python check_catalogue.py` from the folder containing both files.

Expected output format: one problem per line, or a single success line.

Error handling: malformed JSON raises `json.JSONDecodeError`. Missing keys produce empty values and are reported.

Security considerations: the catalogue may reveal control coverage gaps. Restrict access.

Limitations: the script cannot judge whether a control is suitable. Code validation: `NOT_TESTED` in this vault.

Testing method: add an owner, risk, and evidence type to A.11 and confirm no problems remain.

## Audit perspective on Annex A

An auditor working through the annex asks the following questions.

- Which topics are marked applicable in the SoA?
- Is the justification consistent with the risk assessment?
- Are exclusions recorded with reasons?
- Is each applicable topic implemented?
- Is there evidence of operation across time?
- Did monitoring or audit find gaps?
- Were gaps corrected and verified?

An auditor also checks that the annex is not treated in isolation. A topic with perfect evidence but no linked risk may indicate paperwork for its own sake.

## Advanced implementation patterns

Control selection rarely happens one topic at a time in practice. Teams implement bundles of controls that work together. Understanding these bundles helps a learner see why themes overlap.

A typical bundle for protecting a customer database spans four themes. Asset management identifies the database and classifies it. Access control limits who can read or write. Cryptography protects the data at rest and in transit. Operations security logs access and tests restore. No single theme covers the whole outcome. An auditor who samples only one will miss half the story.

A second bundle supports incident readiness. Organization theme roles name the incident lead. Incident management defines the response. Communication security preserves network evidence. Human resource security ensures the on-call list reflects current staff. Business continuity supports recovery. Compliance theme registers the notification duty.

These bundles show why a control tracker should allow many-to-many links. One control can support several risks. One risk can require several controls. A spreadsheet with a single column for control can encode only a narrow version of that reality.

### Technical deep dive: control dependency mapping

A dependency map records which controls rely on others. A multi-factor authentication control depends on the identity system, which depends on the asset inventory, which depends on ownership records. If the inventory is stale, the authentication control may cover the wrong accounts.

A useful dependency record has the following fields: control identifier, prerequisites, consumers, failure effect, and a test that reveals breakage. Keep it short. A dependency graph that becomes unreadable is not useful.

You can model dependencies in a simple JSON structure. The example below is synthetic and uses standard Python.

```bash
mkdir -p D:/labs/iso27001-deps
cd D:/labs/iso27001-deps
```

```json
[
  {"control": "C-01", "depends_on": ["C-08"], "fails_if": "asset inventory stale"},
  {"control": "C-08", "depends_on": [], "fails_if": "no owner assigned"},
  {"control": "C-05", "depends_on": ["C-01"], "fails_if": "identity group empty"}
]
```

```python
import json
from pathlib import Path

records = json.loads(Path("deps.json").read_text(encoding="utf-8"))
known = {r["control"] for r in records}
for r in records:
    for dep in r.get("depends_on", []):
        if dep not in known:
            print(f"{r['control']}: unknown dependency {dep}")
        if not r.get("fails_if"):
            print(f"{r['control']}: no failure condition")
print(f"checked {len(records)} controls")
```

Purpose: find controls whose prerequisites are not tracked. Prerequisites: Python 3.9 and the JSON file. Explanation: the script checks that each dependency refers to a known control and that a failure condition is stated. Expected output is one line per problem and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: dependency data reveals control structure, so restrict it. Limitations: the script cannot judge whether a dependency is real. Code validation: `NOT_TESTED`. Testing method: add an unknown dependency and confirm it is reported.

### Trade-offs and failure modes

Every control theme has failure modes that are not visible in a document review.

- A control can exist on paper but not in operation.
- A control can operate but produce no usable evidence.
- A control can produce evidence that is later discovered to be inaccurate.
- A control can be effective for one asset and irrelevant for another.
- A control can be selected for a risk that no longer exists.

These failures explain why clause 9 requires evaluation rather than assumption. They also explain why the Statement of Applicability needs review dates. A control that was appropriate last year may be obsolete today.

Another trade-off is proportionality. A small organization that implements fourteen themes with full formality may exhaust its capacity. The result is weak operation everywhere. A better approach is to select fewer controls, operate them well, and record why the rest do not apply.

> [!important]+ Scope of this note
>
> This overview teaches how themes relate. It does not replace the individual theme notes. Each note there covers objective, risk, implementation, evidence, monitoring, and gaps for one theme.

## Advanced audit questions

An auditor who understands control bundles asks better questions.

1. Pick a high risk. Show every selected control that treats it.
2. Pick an applicable topic. Show the risk that made it applicable.
3. Show a control that was excluded and explain why.
4. Show a control that depends on another and what happens if the prerequisite fails.
5. Show evidence from two different time periods for one control.
6. Show a finding that led to a change in control selection.

A team that can answer all six has a working risk-based system. A team that can answer only the first three has a document set.

## Where to go next

The theme notes follow: [[15-A.5-Information-Security-Policies]] through [[28-A.18-Compliance]]. For the decision record, read [[33-Statement-of-Applicability]]. For the practice of tracking controls, read [[39-Control-Tracker-and-Evidence-Register]].

## Summary

Annex A lists control topics that become applicable through risk treatment and the Statement of Applicability. The themes A.5 through A.18 organize the topics for study. Requirements state what must be shown; guidance explains how. Selection must be justified, implemented, evidenced, monitored, and improved. Edition details and official numbering remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify control guidance document manually. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
