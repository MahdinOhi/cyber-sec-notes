---
title: Control Selection Lab
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - sp-800-53
  - lab
  - tailoring
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
---

# Control Selection Lab

> [!info]+ Key idea
>
> In this lab you start from a synthetic SP 800-53 baseline, tailor it for a fictional high-impact system, resolve organization-defined parameters, and record a rationale for every change.

## Lab Title

Selecting and Tailoring NIST SP 800-53 Revision 5 Controls for a Fictional System

## Objective

The objective of this lab is to produce a reviewed control selection record that can feed a system security plan.

After completing this lab, you can:

1. Start from a baseline appropriate to an impact level.
2. Apply scoping decisions with a written rationale.
3. Resolve organization-defined parameters.
4. Add controls when a specific threat requires them.
5. Validate a control selection file with Python.
6. Explain why tailoring is not the same as removing inconvenient controls.

## Difficulty

Intermediate. You should understand the Risk Management Framework and the idea of a control baseline. See [[21-SP-800-37-RMF]] and [[18-SP-800-53-Baselines-and-Tailoring]].

## Estimated Duration

120 to 150 minutes. Allow extra time for writing rationales and reviewing a partner's decisions.

## Required Knowledge

You should understand:

- What a control baseline is.
- What an organization-defined parameter is.
- The difference between a base control and a control enhancement.
- Why a high-impact system needs a stronger baseline.
- Basic JSON and Python syntax.

The control catalog is described in [[22-SP-800-53-Security-Controls]] and FIPS categorization in [[32-FIPS-199-and-FIPS-200]].

## Prerequisites

- Python 3.9 or later.
- A text editor.
- A local folder named `control-selection-lab`.
- No credentials, no network access, and no production data.
- The fictional system has already been categorized as high impact, as shown in [[36-System-Categorization-Example]].

## Environment Setup

Create the working folder and confirm Python works.

```bash
python --version
```

Create a file named `baseline.json` from the data below and a file named `selection_check.py`.

All work is local. The lab does not read the official catalog automatically. The control identifiers are used for teaching only.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.9 or later | Validate the selection | Install from python.org |
| Text editor | Edit JSON and Markdown | Any local editor |
| Terminal | Run the script | Built into the operating system |
| Browser optional | View the official catalog | Any browser |

No third-party packages are required.

## Dataset or Sample Configuration

The fictional system is Northwind Portal, categorized as high impact. The following synthetic baseline is a small teaching subset, not a complete high baseline. Save it as `baseline.json`.

```json
{
  "system": "Northwind Portal",
  "impact_level": "high",
  "baseline_source": "Illustrative subset of SP 800-53 Rev. 5",
  "controls": [
    {"control_id": "AC-2", "name": "Account Management", "action": "retain"},
    {"control_id": "AC-6", "name": "Least Privilege", "action": "retain"},
    {"control_id": "AU-2", "name": "Event Auditing", "action": "retain"},
    {"control_id": "CM-8", "name": "Information System Inventory", "action": "retain"},
    {"control_id": "IR-4", "name": "Incident Handling", "action": "retain"},
    {"control_id": "MP-7", "name": "Media Use", "action": "retain"},
    {"control_id": "SC-7", "name": "Boundary Protection", "action": "retain"},
    {"control_id": "SI-2", "name": "Flaw Remediation", "action": "retain"}
  ]
}
```

Tailoring decisions for this lab are synthetic.

- Remove MP-7 because the system has no removable media drives or portable media in scope. Record the rationale.
- Add SC-28, Protection of Information at Rest, because customer records are stored in the database.
- Add AC-2(1), automated account management, because the portal has many accounts and manual review has already failed.
- Set the organization-defined parameter for audit record retention to 365 days.
- Set the organization-defined parameter for session inactivity timeout to 15 minutes.

## Step-by-Step Procedure

### Step 1. Review the impact level

Confirm that the baseline in `baseline.json` matches a high-impact system. Write one sentence explaining why the baseline matters.

### Step 2. Apply scoping

Change the action for MP-7 to `remove` and add a `rationale` field. The rationale must name the condition that makes the control not applicable and state that residual risk remains acceptable.

### Step 3. Add controls

Add SC-28 and AC-2(1) to the control list. Set their action to `add` and write a rationale for each. AC-2(1) is an enhancement of AC-2 and should be recorded with its full identifier.

### Step 4. Resolve parameters

Add a `parameters` object to the file. Include `audit_retention_days` with value 365 and `session_timeout_minutes` with value 15. Add a short rationale for each value.

### Step 5. Write the rationale register

Create a Markdown file named `tailoring_rationale.md`. For every remove or add decision, write a paragraph naming the decision, the reason, the approver, and the review date.

### Step 6. Validate the selection

Run the validation script. Fix any problems and run it again.

### Step 7. Compare with a peer

If working with a partner, compare decisions. Focus on whether the rationales are specific enough to survive review.

## Commands and Code

The following script validates a control selection file.

Purpose: check that every removed or added control has a rationale and that required parameters are resolved.

Prerequisites: Python 3.9 or later and a file named `selection.json` in the working folder.

Installation: save as `selection_check.py`. No packages are needed.

```python
# selection_check.py
# Illustrative control selection validation. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

import json
from pathlib import Path
from typing import Dict, List

VALID_ACTIONS = {"retain", "remove", "add"}
REQUIRED_PARAMS = {"audit_retention_days", "session_timeout_minutes"}

SAMPLE: Dict[str, object] = {
    "system": "Northwind Portal",
    "impact_level": "high",
    "controls": [
        {"control_id": "AC-2", "action": "retain"},
        {"control_id": "MP-7", "action": "remove", "rationale": ""},
        {"control_id": "SC-28", "action": "add", "rationale": "Customer records are stored at rest"}
    ],
    "parameters": {
        "audit_retention_days": 365,
        "session_timeout_minutes": 15
    }
}

def validate(selection: Dict[str, object]) -> List[str]:
    """Return a list of problems in a control selection record."""
    problems: List[str] = []
    if selection.get("impact_level") not in {"low", "moderate", "high"}:
        problems.append("Invalid impact level")
    controls = selection.get("controls", [])
    if not isinstance(controls, list):
        return ["controls is not a list"]
    seen = set()
    for index, item in enumerate(controls):
        label = "Control " + str(index)
        control_id = item.get("control_id")
        if control_id in seen:
            problems.append(label + " is a duplicate")
        seen.add(control_id)
        if item.get("action") not in VALID_ACTIONS:
            problems.append(label + " has an invalid action")
        if item.get("action") in {"remove", "add"} and not str(item.get("rationale", "")).strip():
            problems.append(label + " has no rationale")
    params = selection.get("parameters", {})
    for key in REQUIRED_PARAMS:
        if key not in params:
            problems.append("Parameter " + key + " is unresolved")
    return problems

def load(path: str) -> Dict[str, object]:
    """Load a selection from a JSON file."""
    return json.loads(Path(path).read_text(encoding="utf-8"))

if __name__ == "__main__":
    for problem in validate(SAMPLE):
        print("PROBLEM:", problem)
```

Explanation of the code:

- `VALID_ACTIONS` defines the allowed tailoring actions.
- `REQUIRED_PARAMS` lists parameters that must be resolved before implementation.
- `validate` checks impact level, duplicate identifiers, action values, rationale presence, and parameter resolution.
- The sample includes one removed control with no rationale so you can see the error path.
- `load` lets you validate your own file. Replace `validate(SAMPLE)` with `validate(load("selection.json"))`.

Execution:

```bash
python selection_check.py
```

Expected output format: one line per problem beginning with `PROBLEM:`. The sample should report a missing rationale for the removed control. The output is illustrative and was not executed during writing.

Error handling: malformed JSON and missing files raise standard Python exceptions.

Security considerations: the script reads a local file and performs no active testing.

Limitations: the script checks structure. It cannot judge whether a rationale is convincing or whether a control is actually applicable.

## Expected Results

A complete selection file has nine control records: the eight baseline controls with MP-7 marked remove, plus SC-28 and AC-2(1) marked add. Wait carefully: the baseline has eight controls. Removing MP-7 leaves seven retained. Adding two controls gives nine total records. The parameters object contains both required keys.

The validation script should print no problem lines after you add the missing rationale.

Your rationale register should contain three decision paragraphs: the removal of MP-7, the addition of SC-28, and the addition of AC-2(1).

## Technical Explanation

Control selection is a tailoring process, not a copying exercise.

```mermaid
flowchart TD
  A["Impact level"] --> B["Initial baseline"]
  B --> C["Scoping decisions"]
  C --> D["Parameter resolution"]
  D --> E["Add controls for specific threats"]
  E --> F["Rationale and approval"]
  F --> G["System security plan input"]
```

The diagram shows that the baseline is a starting point. Every departure from it needs a decision and a reason. An assessor will ask why MP-7 was removed and whether the absence of removable media is documented.

Organization-defined parameters are part of the control. A control with an unset parameter is incomplete. The values chosen must be realistic. A 15-minute timeout may be appropriate for a portal handling customer data. A different system may need a different value.

Enhancements such as AC-2(1) apply only with their base control. The selection record should keep the full identifier so that no ambiguity exists.

### Why parameter values matter

A control with an unresolved parameter is not implementable. An assessor cannot test a rule that says a timeout must be "appropriate." The organization must choose a number.

Parameter values should be consistent with policy and with the system's risk. A short timeout reduces the window for session misuse but may frustrate users. A long timeout improves usability but increases exposure on shared devices.

Record who chose each value. A parameter chosen by a developer without review may not reflect organizational risk tolerance.

Review parameters when the system changes. A portal that moves from corporate devices to personal devices may need a shorter timeout.

### Linking selection to the system security plan

The selection record feeds the system security plan. The plan describes each selected control in narrative form and references the evidence that will be collected.

A selection that is not reflected in the plan creates an audit finding. The assessor will ask why a control appears in one artifact and not the other.

The plan should also record inherited controls. If the organization provides identity services centrally, the portal inherits part of the account management capability. The plan should name the provider and the evidence source.

Tailoring rationales belong in the plan or in a linked record. An assessor reviewing an inherited or removed control will ask for the reason. See [[35-Security-Control-Matrix]] for a structured way to record it.

### Handling disagreement about scoping

A team member may argue that a control is not applicable. Ask for the condition that makes it irrelevant. A statement that the control is difficult is not a scoping reason.

If the control protects against a threat that the system faces, keep it. If the system genuinely lacks the feature, document that fact. An assessor will ask for the evidence that the feature is absent.

Disagreement should be recorded in the rationale register with the names of the people involved. A decision that was debated is more defensible than one that was assumed.

### Keeping selection current

A control selection is valid for the system as it existed on the review date. A new feature, a new data type, or a new connection can invalidate a tailoring decision.

Tie selection review to change management. When a significant change is proposed, ask whether the impact level, the baseline, and the tailoring decisions still hold.

Record the review date on each tailoring decision. An old review date signals that the decision needs attention.

### Reviewing an inherited control

An inherited control is operated by another provider. The system does not implement it directly. The selection record should still name it and identify the provider.

Verify inheritance rather than assuming it. Ask the provider for evidence that the control operates. Confirm that the evidence covers the system in scope. A statement that the control exists somewhere in the organization is not enough.

If the provider cannot supply evidence, treat the control as a gap. Record it in the Plan of Action and Milestones. See [[40-Example-Security-Assessment-Report]] for an example of how findings are written.

### What to keep from this lab

Keep the baseline file, the finished selection file, and the tailoring rationale. These three artifacts show the decision chain. An assessor can trace each selected control back to the impact level and forward to its rationale.

Add the selection to the matrix in [[35-Security-Control-Matrix]] when you are ready to track implementation and evidence.

### Final check on rationale

Before you finish, read each rationale as if you were an assessor who was not present. Ask whether it names a reason and states that risk remains acceptable. A rationale that says only not applicable will be challenged.

Confirm that the removed control still appears in the file with action remove. Deleting the row entirely hides the decision.

### Why selection needs a date

A control selection is valid for the system as it existed when it was made. Record the date and keep the baseline file beside the selection file. A reviewer who reads the record later can then see which controls came from the baseline and which were added by tailoring. If the system changes, create a new selection rather than editing the old one. History is part of the evidence.

## Verification

Check your work against the following list.

1. The impact level is high.
2. MP-7 has action remove and a non-empty rationale.
3. SC-28 and AC-2(1) have action add and a rationale.
4. Both required parameters are present with numeric values.
5. No control identifier appears twice.
6. The validation script prints no problems.
7. The rationale register has three decision paragraphs with approver and date.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Duplicate control warning | AC-2(1) copied with base identifier | Use the full enhancement identifier |
| Rationale warning | Empty field on a remove or add | Write a specific reason |
| Parameter warning | Key misspelled | Check exact spelling of required keys |
| Impact level warning | Value capitalized differently | Use lowercase as defined |
| JSON error | Missing comma between objects | Check the reported line |

## Security Considerations

All identifiers and decisions are synthetic. Do not use a real system security plan in a training lab. Real control selections can reveal security gaps.

The lab performs no active testing. It does not read or change system settings. That makes it safe to run on any local machine.

## Cleanup

Delete the `control-selection-lab` folder when finished. No system settings changed. If you keep the files, store them outside a shared repository.

## Review Questions

1. Why does a high-impact system start from a stronger baseline?
2. What is the difference between scoping and adding a control?
3. Why must a removed control have a rationale?
4. What is an organization-defined parameter and why must it be resolved?
5. Why is AC-2(1) written with its full identifier?
6. Who should approve tailoring decisions?
7. What does the validation script fail to judge?

## References

- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53B, Control Overlays](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST FIPS 199, Standards for Security Categorization](https://csrc.nist.gov/pubs/fips/199/final) — NIST CSRC. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST CSRC. Accessed 2026-11-27.
