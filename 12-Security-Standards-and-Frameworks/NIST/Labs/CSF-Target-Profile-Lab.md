---
title: CSF Target Profile Lab
module: Security Standards and Frameworks
category: NIST
difficulty: beginner
tags:
  - nist
  - csf
  - lab
  - target-profile
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
---

# CSF Target Profile Lab

> [!info]+ Key idea
>
> In this lab you build a Cybersecurity Framework 2.0 Target Profile for a fictional organization. A Target Profile states the outcomes leadership wants to achieve, based on risk, obligations, and resources.

## Lab Title

Building a NIST Cybersecurity Framework 2.0 Target Profile with Stakeholder Input

## Objective

The objective of this lab is to produce a Target Profile that reflects a stated risk appetite and can be approved by leadership.

After completing this lab, you can:

1. Gather target inputs from different stakeholders.
2. Translate obligations into outcome ratings.
3. Distinguish a target from a wish list.
4. Record rationale that connects a target to a reason.
5. Validate a target profile with Python.
6. Explain who should approve a Target Profile.

## Difficulty

Beginner. You need no prior framework experience. You should be able to edit a JSON file and run a Python script.

## Estimated Duration

90 to 120 minutes. Allow extra time if you want to compare your target ratings with a partner.

## Required Knowledge

You should understand:

- The six CSF 2.0 functions.
- The idea of a CSF Profile.
- The difference between current state and target state.
- Basic risk concepts such as likelihood and impact.

Review [[03-NIST-CSF-2.0-Overview]] and [[10-CSF-Profiles-and-Tiers]] before starting. The Current Profile lab, [[CSF-Current-Profile-Lab]], is a useful predecessor but is not required.

## Prerequisites

- Python 3.9 or later.
- A text editor.
- A local working folder named `csf-target-lab`.
- No credentials, no network access, and no production data.

## Environment Setup

Create the working folder. Confirm Python works with the following command.

```bash
python --version
```

Create an empty file named `stakeholder_notes.md` and a file named `target_check.py`. You will fill them in during the lab.

All work is local and uses synthetic data.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.9 or later | Validate the profile | Install from python.org |
| Text editor | Write notes and JSON | Any local editor |
| Terminal | Run the script | Built into the operating system |
| Spreadsheet optional | Compare ratings | Any local tool |

No third-party packages are needed.

## Dataset or Sample Configuration

Northwind Labs is the fictional organization. It operates Northwind Portal, an internet-facing customer service.

The following synthetic stakeholder notes are the input data. Copy them into `stakeholder_notes.md`.

```text
Stakeholder: Chief Risk Officer
Statement: We will not accept high residual risk for customer data.
Implication: Target ratings for Protect and Detect outcomes should be at least 3.

Stakeholder: General Counsel
Statement: Contract clause 7.4 requires audit records for administrative actions.
Implication: Audit-related outcomes must be fully implemented.

Stakeholder: Chief Financial Officer
Statement: We can fund two major improvements this year.
Implication: Not every outcome can have a target of 4.

Stakeholder: Head of Operations
Statement: A one-hour portal outage is tolerable. A one-day outage is not.
Implication: Availability targets can be moderate for this system.

Stakeholder: Head of Customer Experience
Statement: Login must remain simple. Extra steps cause customers to abandon.
Implication: Authentication targets must consider usability.
```

The rating scale for this lab is the same synthetic scale used in the Current Profile lab.

| Rating | Label | Meaning in this lab |
|---|---|---|
| 0 | Not established | No target set |
| 1 | Initial | Minimal improvement desired |
| 2 | Developing | Defined and partially consistent practice desired |
| 3 | Managed | Consistent, evidence-based practice desired |
| 4 | Optimized | Measured and continuously improved practice desired |

## Step-by-Step Procedure

### Step 1. Identify the decisions the target must support

Write a short paragraph naming three decisions the Target Profile will inform. Use these examples: annual budget allocation, authorization acceptance, and contract reporting.

### Step 2. Translate statements into outcome targets

For each stakeholder statement, choose one or more outcome identifiers. Use synthetic identifiers in the same style as the Current Profile lab: ID.AM-01, PR.AA-01, DE.CM-01, RS.MA-01, and GV.RM-01.

Set target ratings as follows.

- GV.RM-01 target 3 because the risk officer requires active risk management.
- ID.AM-01 target 3 because inventory supports many other outcomes.
- PR.AA-01 target 3 because authentication must balance security and usability.
- DE.CM-01 target 4 because contract and counsel require strong audit capability.
- RS.MA-01 target 3 because incident playbooks must be exercised.

### Step 3. Check resource realism

The finance officer said only two major improvements can be funded. Review your targets and identify which two require the most work. Write a note explaining why those two are chosen.

### Step 4. Write rationale for each target

For each outcome, write one or two sentences naming the stakeholder input and the reason for the rating. Do not write "because it is important." Name the specific driver.

### Step 5. Build the target JSON

Create `target_profile.json` with one record per outcome. Each record should contain the outcome identifier, the target rating, the driver, and the rationale.

### Step 6. Validate the file

Run the validation script. Fix any problems and run it again.

### Step 7. Compare with a Current Profile

If you completed the Current Profile lab, subtract current ratings from target ratings. Note which outcomes have the largest difference. These are candidates for a gap assessment, described in [[34-CSF-Gap-Assessment]].

## Commands and Code

The following script validates a Target Profile file.

Purpose: check that every outcome has a valid target, a named driver, and a rationale.

Prerequisites: Python 3.9 or later and a file named `target_profile.json` in the working folder.

Installation: save as `target_check.py`. No packages are needed.

```python
# target_check.py
# Illustrative Target Profile validation. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

import json
from pathlib import Path
from typing import Dict, List

VALID_TARGETS = {0, 1, 2, 3, 4}

SAMPLE: Dict[str, object] = {
    "system": "Northwind Portal",
    "approved_by": "Pending",
    "outcomes": [
        {
            "outcome_id": "GV.RM-01",
            "target": 3,
            "driver": "Chief Risk Officer",
            "rationale": "High residual risk is not acceptable for customer data"
        },
        {
            "outcome_id": "DE.CM-01",
            "target": 4,
            "driver": "General Counsel",
            "rationale": "Contract clause 7.4 requires audit records for administrative actions"
        },
        {
            "outcome_id": "PR.AA-01",
            "target": 3,
            "driver": "",
            "rationale": ""
        }
    ]
}

def validate(profile: Dict[str, object]) -> List[str]:
    """Return a list of problems in a Target Profile."""
    problems: List[str] = []
    if not profile.get("system"):
        problems.append("Missing system name")
    if str(profile.get("approved_by", "")).strip().lower() == "pending":
        problems.append("Target Profile is not approved")
    outcomes = profile.get("outcomes", [])
    if not isinstance(outcomes, list):
        return ["outcomes is not a list"]
    for index, item in enumerate(outcomes):
        label = "Outcome " + str(index)
        if item.get("target") not in VALID_TARGETS:
            problems.append(label + " has an invalid target")
        if not str(item.get("driver", "")).strip():
            problems.append(label + " has no driver")
        if not str(item.get("rationale", "")).strip():
            problems.append(label + " has no rationale")
    return problems

def load(path: str) -> Dict[str, object]:
    """Load a Target Profile from a JSON file."""
    return json.loads(Path(path).read_text(encoding="utf-8"))

if __name__ == "__main__":
    for problem in validate(SAMPLE):
        print("PROBLEM:", problem)
```

Explanation of the code:

- `VALID_TARGETS` defines the synthetic scale.
- `validate` checks approval status, rating validity, driver, and rationale.
- The sample includes an unapproved profile and one incomplete outcome so you can see the error path.
- `load` lets you validate your own file. Replace `validate(SAMPLE)` with `validate(load("target_profile.json"))`.

Execution:

```bash
python target_check.py
```

Expected output format: one line per problem beginning with `PROBLEM:`. The sample should produce an approval warning and two problems for the third outcome. The output is illustrative and was not executed during writing.

Error handling: malformed JSON and missing files raise standard Python exceptions. A production tool should report them clearly.

Security considerations: the script reads a local file and performs no network operations.

Limitations: the script cannot judge whether a target is realistic. That requires leadership judgment.

## Expected Results

Your final profile should contain five outcome records. Each record should have a target rating from 0 to 4, a named driver, and a rationale. The `approved_by` field should contain a name rather than "Pending".

The validation script should print no problem lines after you complete the work.

Your notes should identify two outcomes that require the most effort. DE.CM-01 is likely one of them because the target is 4 and the current rating in the earlier lab was 2.

## Technical Explanation

A Target Profile is a governance artifact. It should be approved by someone who can commit resources.

```mermaid
flowchart TD
  A["Risk appetite"] --> B["Legal and contract duties"]
  B --> C["Resource limits"]
  C --> D["Stakeholder statements"]
  D --> E["Select outcome targets"]
  E --> F["Record rationale"]
  F --> G["Leadership approval"]
```

The diagram shows that targets come from several inputs. A target based only on security preference ignores the business. A target based only on cost ignores risk.

A Target Profile is not a promise that outcomes will be achieved immediately. It defines the desired state. A separate action plan closes the gap.

Targets should be reviewed when risk appetite changes. A new contract, a major incident, or a change in the threat environment can make a previously acceptable target too low.

### Negotiating targets

Targets often reveal conflicting priorities. The risk officer wants strong controls. The finance officer wants limited spending. The customer experience lead wants a simple login. A Target Profile is the place where those preferences become explicit.

Negotiation works best when each stakeholder states the harm they are trying to avoid. Harm from account takeover is different from harm from customer abandonment. Once harms are named, the group can compare them.

A target of 4 is not automatically better than a target of 3. A high target may require measurement and continuous improvement that the organization cannot sustain. An unrealistic target creates a gap register that nobody believes.

Write a short note for any target that was reduced from an initial proposal. The note should name the constraint and the person who accepted it. This prevents later disagreement about why the target is low.

### Approval and change control

A Target Profile should be approved before it drives work. Approval means that leadership accepts the direction and the resource implications.

Approval should be recorded with a name and a date. A profile labelled approved without an approver is not approved.

Change control matters because targets drive budgets. If a target changes, the action plan built from it must be reviewed. A change in one outcome may change the priority of several gaps.

Review targets after major incidents. An incident can show that a previously acceptable target no longer reflects risk. It can also show that a target was unrealistically low.

### Comparing targets with peer organizations

Do not copy another organization's Target Profile. Different risk appetites and different service contexts produce different targets. A small internal tool and a public payment service should not have the same outcome targets.

Peer comparison can still be useful. It reveals outcomes that your team has not considered. If every peer includes a recovery objective that your profile lacks, ask why. The answer may reveal a genuine gap or a legitimate difference in scope.

Record the reason for each difference from a peer. A profile with reasoned differences is defensible. A profile copied without thought is not.

### Targets and resource planning

A Target Profile is a statement of intent. It becomes a plan only when resources are assigned. Leadership should confirm that the two most expensive targets can be funded.

If they cannot, revise the target and record why. A target that nobody expects to achieve is worse than a lower target that is achieved. Review targets when budgets change.

### Explaining a target to a skeptic

A stakeholder may ask why the organization does not simply target the maximum rating for every outcome. The answer has three parts. Resources are limited. A high target requires measurement and continuous improvement that may not be sustainable. A target that nobody believes will not drive real work.

Avoid defending a target with framework language alone. Describe the harm the target reduces and the cost of achieving it. A conversation about harm and cost is more productive than a conversation about numbers.

If a target cannot be justified in plain language, revisit it. The ability to explain a decision is a test of whether the group actually made one.

### Continuing the exercise

The Target Profile produced here is an input to the gap analysis in [[CSF-Gap-Analysis-Lab]]. Keep the file. The next lab compares it with a Current Profile and produces an action plan.

### Final check on authority

A Target Profile without an approver is a draft. Before you finish, confirm that the `approved_by` field names a person who can commit resources. If it does not, the profile is not ready to drive work.

### Why the profile needs a date

A Target Profile describes a desired state at a point in time. Budgets, threats, and contracts change. A profile without a date is impossible to interpret later. Add the date to your file and record who approved it. If you repeat this lab next year, compare the two profiles rather than overwriting the old one.

## Verification

Check your work against the following list.

1. The profile contains five outcome records.
2. Every target is an integer from 0 to 4.
3. Every outcome names a driver.
4. Every outcome has a rationale of at least one sentence.
5. The approval field contains a name.
6. The validation script prints no problems.
7. You can explain why DE.CM-01 is set to 4 and PR.AA-01 is set to 3.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Approval warning appears | Field still says Pending | Replace with a synthetic approver name |
| Driver problem appears | Empty string in the field | Add the stakeholder name |
| Target flagged invalid | Value stored as text | Remove quotes |
| No output at all | You are validating the embedded sample after fixing it | Check which variable is passed to validate |
| JSON error | Trailing comma | Remove the extra comma |

## Security Considerations

The stakeholder notes are synthetic. Do not copy real executive statements into a training lab. Real governance documents can be confidential.

The script performs no active testing. It does not contact systems or services. Keep the lab folder local and do not upload it.

## Cleanup

Delete the `csf-target-lab` folder when you no longer need it. No services were started and no system configuration changed. If you kept files for study, store them outside any shared repository.

## Review Questions

1. Who should approve a Target Profile and why?
2. Why is a Target Profile not the same as an action plan?
3. How did the finance officer's statement affect your targets?
4. Why might DE.CM-01 have a higher target than PR.AA-01?
5. What is the risk of setting every target to 4?
6. What should happen to a target after a major incident?
7. What does the validation script fail to check?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 publication](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) — NIST. Accessed 2026-11-27.
- [NIST CSF Profiles](https://www.nist.gov/cyberframework/profiles) — NIST. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST CSRC. Accessed 2026-11-27.
