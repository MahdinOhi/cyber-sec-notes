---
title: NIST Security Control Matrix
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - control-matrix
  - mapping
  - evidence
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
---

# NIST Security Control Matrix

> [!info]+ Key idea
>
> A security control matrix links each control to its source requirement, owner, implementation status, evidence, and assessment result. It turns a flat control list into a managed register that supports audits and risk decisions.

## Introduction

A control list tells an organization what it selected. It does not tell the organization who owns the control, whether it works, or where the evidence is. Those details matter during assessment and audit.

A security control matrix is the working artifact that carries those details. It is sometimes called a control traceability matrix or a control implementation matrix. The name varies. The purpose is constant: connect requirements to implementation and evidence.

This note explains how to build and maintain a matrix using NIST SP 800-53 controls and Cybersecurity Framework 2.0 outcomes. It uses synthetic data for a fictional organization. A related mapping exercise is described in [[38-Compliance-Mapping-Script]], and a control selection exercise is provided in [[Control-Selection-Lab]].

> [!note]+ The matrix is not the system security plan
>
> A system security plan describes controls in narrative form. A matrix records structured status and ownership. Both are needed. The matrix should point to the plan, not replace it.

## Why a matrix is needed

Auditors ask three questions about every control. Is it required? Is it implemented? Can you prove it?

A narrative document can answer the first question but often struggles with the other two. A matrix answers all three in a consistent format. It also shows gaps. A control with no owner, no evidence, and no assessment result stands out.

A matrix supports change management. When a requirement changes, the matrix shows which controls are affected. When a control fails assessment, the matrix shows which requirements depend on it.

A matrix also supports prioritization. A manager can filter controls by status, owner, or risk and decide where to invest.

## Required columns

A useful matrix has a compact set of columns. Too many columns make it hard to maintain. Too few make it useless.

| Column | Purpose |
|---|---|
| Control ID | Stable identifier from the catalog |
| Control name | Human-readable label |
| Source requirement | Law, contract, policy, or framework driver |
| CSF outcome | Related Cybersecurity Framework outcome |
| Owner | Person or team accountable for operation |
| Implementation status | Planned, partial, implemented, or not applicable |
| Evidence ID | Reference to stored proof |
| Assessment status | Not tested, satisfied, partial, or not satisfied |
| Residual risk | Risk remaining after the control |
| Review date | When the row was last verified |

The source requirement column is important. A control may be selected for several reasons. Recording the reason prevents a team from removing it later without understanding the consequence.

The evidence identifier should point to a controlled store. A row that says "evidence exists" without a reference is not useful.

The review date prevents stale rows from appearing current.

> [!warning]+ Avoid false equivalence in mapping
>
> A CSF outcome and a control are not the same thing. One control may support several outcomes. One outcome may require several controls. Record mappings as relationships, not identities.

## Building the matrix

The build process has five steps.

1. Define the scope. Name the system or organization covered by the matrix.
2. List the selected controls from the system security plan.
3. Add source requirements. Trace each control to a law, contract, policy, or risk decision.
4. Add operational detail. Assign owners, status, evidence identifiers, and review dates.
5. Add assessment results. Update the matrix after each assessment.

The matrix should be reviewed when any of the following occurs: a control changes, an assessment is completed, an incident reveals a weakness, a requirement changes, or an owner leaves the organization.

## The relationship map

The following diagram shows how requirements, controls, evidence, and risk connect. Node labels are quoted and the diagram contains no semicolons.

```mermaid
flowchart TD
  A["Source requirement"] --> B["Selected control"]
  B --> C["Owner assigned"]
  C --> D["Implementation evidence"]
  D --> E["Assessment procedure"]
  E --> F["Determination statement"]
  F --> G["Residual risk decision"]
  G --> H["Authorizing official review"]
```

The diagram is a traceability chain. An auditor can follow it in either direction. From a requirement, the auditor can find the control and its evidence. From a finding, the auditor can find the requirement at risk.

## Worked matrix excerpt

The following table uses synthetic identifiers for illustration. It is not an official mapping.

| Control ID | Control name | Source | CSF outcome | Owner | Implementation | Evidence | Assessment | Residual risk |
|---|---|---|---|---|---|---|---|---|
| AC-2 | Account Management | Contract clause 7.2 | PR.AA-01 | IAM lead | Implemented | EV-AC-2-01 | Satisfied | Low |
| AC-6 | Least Privilege | Internal policy | PR.AA-05 | Platform lead | Partial | EV-AC-6-01 | Partial | Moderate |
| AU-2 | Event Auditing | FISMA requirement | DE.CM-01 | SOC lead | Implemented | EV-AU-2-01 | Satisfied | Low |
| IR-4 | Incident Handling | Contract clause 7.5 | RS.MA-01 | IR lead | Implemented | EV-IR-4-01 | Partial | Moderate |
| CM-8 | Information System Inventory | Internal policy | ID.AM-01 | IT manager | Partial | EV-CM-8-01 | Not satisfied | High |

The excerpt shows why a matrix is more useful than a score. AC-6 is implemented but only partially assessed. CM-8 has a high residual risk because the assessment found a problem.

## Python matrix generator example

The script below builds a matrix from synthetic control records and reports rows that lack evidence.

Purpose: demonstrate consistent generation of a control matrix from structured data.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `control_matrix.py`.

```python
# control_matrix.py
# Illustrative control matrix generation. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from dataclasses import dataclass
from typing import List

@dataclass
class ControlRow:
    control_id: str
    owner: str
    implemented: bool
    evidence_id: str
    assessment: str

VALID_ASSESSMENT = {"Not tested", "Satisfied", "Partial", "Not satisfied"}

def missing_evidence(rows: List[ControlRow]) -> List[str]:
    """Return identifiers of controls lacking evidence."""
    return [row.control_id for row in rows if not row.evidence_id]

def needs_attention(rows: List[ControlRow]) -> List[str]:
    """Return controls that are partial, unimplemented, or not satisfied."""
    return [
        row.control_id for row in rows
        if not row.implemented or row.assessment in {"Partial", "Not satisfied"}
    ]

if __name__ == "__main__":
    sample = [
        ControlRow("AC-2", "IAM lead", True, "EV-001", "Satisfied"),
        ControlRow("AC-6", "Platform lead", True, "EV-002", "Partial"),
        ControlRow("AU-2", "SOC lead", True, "", "Not tested"),
        ControlRow("CM-8", "IT manager", False, "EV-004", "Not satisfied"),
    ]
    print("Missing evidence:", missing_evidence(sample))
    print("Needs attention:", needs_attention(sample))
```

Explanation:

- `ControlRow` captures the columns needed for this example. A real matrix has more fields.
- `missing_evidence` finds rows where the evidence identifier is empty.
- `needs_attention` finds rows that are not implemented or have a weak assessment result.
- The sample includes one row in each problem category.

Execution: `python control_matrix.py`.

Expected output format: two lists of control identifiers. The output is illustrative and was not executed.

Error handling: a production version should validate assessment values against `VALID_ASSESSMENT` and reject unknown owners.

Security considerations: the script uses in-memory synthetic data. Real matrices may expose internal weaknesses and should be access controlled.

Limitations: the script does not evaluate evidence quality. A referenced but empty document will not be detected.

Testing method: test empty input, a fully clean matrix, and a matrix with several problem rows.

## Common mistakes

The first mistake is recording implementation status without evidence. A claim that a control is implemented is not proof.

The second mistake is assigning a team rather than a person as owner. Teams diffuse accountability. A named individual should coordinate even if a team does the work.

The third mistake is using stale review dates. A matrix reviewed two years ago describes an organization that no longer exists.

The fourth mistake is treating mapping columns as exact equivalences. Framework outcomes and controls overlap in complex ways.

The fifth mistake is allowing the matrix to diverge from the system security plan. Both artifacts must be updated together.

## Advanced considerations

### Automation sources

A matrix can be populated from multiple systems. Configuration management databases supply asset data. Identity platforms supply account data. Assessment tools supply findings. Automation reduces copying errors, but each source needs an owner and a data quality check.

### OSCAL alignment

Open Security Controls Assessment Language formats can carry control implementation information and assessment results. A matrix can be generated from OSCAL data. See [[22-SP-800-53-Security-Controls]] for the catalog structure.

### Residual risk decisions

Residual risk should not be filled in automatically. It is a judgment. A control may be fully implemented and still leave significant risk if the threat is strong. The authorizing official should review high residual risk entries.

### Continuous updates

A static matrix decays. Link it to the monitoring program described in [[28-SP-800-137-Continuous-Monitoring]] so that status changes are reflected between formal reviews.

## Traceability in practice

Traceability means that every requirement can be followed to an implementation and every control can be followed back to a reason. The matrix is the tool that makes this possible.

A trace starts with a source requirement. The requirement may come from a law, a contract, a policy, or a risk decision. The matrix records the source so that a reader knows why the control exists.

From the requirement, the reader moves to one or more controls. A single requirement may need several controls because no single control covers it fully. Several requirements may depend on one control. The matrix records both directions.

From the control, the reader moves to an owner and an implementation statement. The owner is accountable for operation. The implementation statement explains how the control works in this system.

From the implementation, the reader moves to evidence. Evidence should have an identifier and a location. The identifier makes it possible to reference evidence without copying it into the matrix.

From evidence, the reader moves to an assessment result. The result should name the method used and the determination reached.

The trace ends with a residual risk decision. That decision belongs to the authorizing official. The matrix records it so that the decision is not lost.

A matrix that supports these traces will answer audit questions quickly. A matrix that omits any link forces a reviewer to search elsewhere.

## Maintaining the matrix

A matrix decays quickly if it is not maintained. The following practices keep it useful.

Assign a maintainer. One person should be responsible for updating the matrix when a change occurs.

Tie updates to events. A completed assessment, a new contract clause, an incident, or a control change should trigger a review of affected rows.

Use controlled vocabularies. Status words, assessment results, and severity labels should come from a defined list. Free text creates inconsistent data.

Record review dates. A row with an old review date should be treated as suspect.

Validate references. Periodically confirm that evidence identifiers still resolve to existing artefacts. A dangling reference is worse than an empty one.

Keep versions. When the matrix changes significantly, save the previous version. A reviewer may ask what the state was at the time of an authorization decision.

Review ownership when people leave. A matrix full of former employees is a sign that maintenance has stopped.

## Matrix versus other artifacts

The matrix is one of several related artifacts. Confusion between them causes duplicated effort.

The system security plan is a narrative description. It explains the system and how controls operate. The matrix is structured data. It should point to the plan for narrative detail.

The risk register records risks, impact, likelihood, and treatment. The matrix records controls. A control may address several risks. A risk may require several controls. Link them by identifier.

The assessment report records findings and evidence. The matrix records the aggregated assessment status. The report should remain the detailed source.

The gap assessment compares profiles. The matrix shows how gaps are implemented after a decision is made. See [[34-CSF-Gap-Assessment]].

The JSON inventory is a machine-readable form of the matrix. A large program may maintain the inventory as data and generate the matrix from it. See [[39-JSON-Control-Inventory]].

Automation can copy fields between these artifacts. It cannot decide whether a narrative is convincing or whether a residual risk is acceptable.

## Questions reviewers ask about a control matrix

A reviewer examining a control matrix will ask the following questions.

Where did this requirement come from? The answer should name a source.

Who owns the control? The answer should name a person.

What evidence supports implementation? The answer should provide an identifier that resolves.

When was the row last reviewed? The answer should be a recent date.

How does the assessment result affect residual risk? The answer should show a connection.

Why is this control marked not applicable? The answer should include a rationale.

Does the matrix agree with the system security plan? The answer should confirm consistency.

A matrix that answers these questions supports an audit. One that does not will require explanation at every step.

## Checklist before an audit request

Confirm that every control in the matrix appears in the system security plan. Confirm that every owner is a named person. Confirm that every evidence identifier resolves to a stored artefact. Confirm that every assessment result has a date. Confirm that not-applicable controls have a rationale.

Confirm that source requirements are named. Confirm that mapping columns describe relationships rather than identities. Confirm that residual risk entries have been reviewed by the authorizing official. Confirm the matrix version matches the authorization package.

A matrix that fails these checks will generate questions during assessment. Correcting the data now is faster than answering questions later.

A matrix is a living record. It should change when a control changes, when an assessment completes, when an owner leaves, or when a requirement is added. A matrix that is never updated describes an organization that no longer exists.

Keep the matrix concise. Add a column only when a decision depends on it. A matrix with forty columns will not be maintained, and an unmaintained matrix is worse than no matrix because it appears authoritative.

A closing warning: a matrix can become a substitute for thinking. A fully populated table with stale dates and unverified evidence is worse than an honest, smaller matrix. The value comes from accurate entries that people maintain, not from the number of columns.

One more practical point: generate the matrix from structured data where possible. Manual copying between a system security plan, an inventory, and a matrix creates drift. A single source of truth with several views is easier to maintain.

## Summary

A security control matrix connects requirements, controls, owners, evidence, assessment results, and residual risk. It supports traceability, audit readiness, and prioritization. A useful matrix has a compact set of columns, named owners, evidence references, review dates, and a clear mapping approach that avoids false equivalence.

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5, Assessing Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST OSCAL](https://pages.nist.gov/OSCAL/) — NIST. Accessed 2026-11-27.
