---
title: CSF Current Profile Lab
module: Security Standards and Frameworks
category: NIST
difficulty: beginner
tags:
  - nist
  - csf
  - lab
  - profile
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
---

# CSF Current Profile Lab

> [!info]+ Key idea
>
> In this lab you build a Cybersecurity Framework 2.0 Current Profile for a fictional organization using synthetic evidence. You will practice rating outcomes, recording rationale, and checking your work for consistency.

## Lab Title

Building a NIST Cybersecurity Framework 2.0 Current Profile from Synthetic Evidence

## Objective

The objective of this lab is to produce a defensible Current Profile for a fictional system. A Current Profile describes the outcomes an organization achieves today.

After completing this lab, you can:

1. Define the scope of a profile assessment.
2. Map evidence to CSF 2.0 outcomes.
3. Apply a consistent local rating scale.
4. Record rationale for every rating.
5. Validate a profile file with a Python script.
6. Explain why a Current Profile is not a certification.

## Difficulty

Beginner. You need no prior experience with the Cybersecurity Framework. You should be comfortable reading a table and running a Python script from a terminal.

## Estimated Duration

90 to 120 minutes. The longer estimate allows time for careful rationale writing and for the review questions.

## Required Knowledge

Before starting, you should understand:

- The purpose of a cybersecurity framework.
- The six CSF 2.0 functions: Govern, Identify, Protect, Detect, Respond, and Recover.
- The difference between an outcome and a control.
- Basic Python data structures such as lists and dictionaries.

The CSF functions are explained in [[03-NIST-CSF-2.0-Overview]]. A broader profile discussion is in [[10-CSF-Profiles-and-Tiers]].

## Prerequisites

- A computer with Python 3.9 or later installed.
- A text editor for Markdown and JSON files.
- A folder for lab files, preferably outside any production repository.
- No cloud account, no credentials, and no network access are required.
- Authorization is not an issue because all data is synthetic and local.

## Environment Setup

Create a working folder named `csf-current-lab`. Inside it create two files: `evidence.csv` and `profile_check.py`.

Use a terminal to confirm Python is available.

```bash
python --version
```

The expected output is a version string such as `Python 3.11.0`. If the command fails, install Python from the official Python website before continuing.

Keep all work local. Do not connect the lab to a real organization's data.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.9 or later | Run the validation script | Install from python.org |
| Text editor | Edit CSV and Markdown | Any local editor |
| Terminal | Run commands | Built into the operating system |
| Browser optional | Read the official CSF page | Any browser |

No third-party Python packages are used. No account is required.

## Dataset or Sample Configuration

The lab uses a synthetic organization named Northwind Labs. The scope is a single system named Northwind Portal.

The following CSV file is the evidence register. Save it as `evidence.csv`.

```csv
evidence_id,outcome_id,description,source
EV-001,ID.AM-01,Asset inventory export dated 2026-10-01,Configuration database
EV-002,ID.AM-01,Interview note confirming quarterly inventory review,System owner
EV-003,PR.AA-01,Identity policy requiring multifactor authentication,Policy document
EV-004,PR.AA-01,Configuration export showing MFA enabled for administrators,Identity platform
EV-005,DE.CM-01,Log forwarding report showing 82 percent coverage,Log platform
EV-006,DE.CM-01,Interview note describing manual log review,Security operations
EV-007,RS.MA-01,Incident response plan version 2.1,Document store
EV-008,RS.MA-01,Tabletop exercise report from 2026-06-12,Exercise record
EV-009,GV.RM-01,Risk management policy approved 2026-03-15,Policy document
EV-010,GV.RM-01,Risk register last updated 2025-11-20,Risk register
```

Explanation of the data:

- `evidence_id` is a stable reference used in the profile.
- `outcome_id` is a synthetic label in the style of CSF outcomes. It is used for exercise purposes.
- `description` states what the evidence shows.
- `source` records where the evidence came from.

The rating scale for this lab is synthetic and defined here.

| Rating | Label | Meaning in this lab |
|---|---|---|
| 0 | Not established | No evidence found |
| 1 | Initial | One weak source or ad hoc activity |
| 2 | Developing | Multiple sources but incomplete coverage |
| 3 | Managed | Consistent practice with evidence |
| 4 | Optimized | Measured and continuously improved |

## Step-by-Step Procedure

Follow these steps in order. Record your work in a Markdown file named `current_profile.md`.

### Step 1. Write the scope statement

Write a short scope statement that names the system, the evidence period, and the exclusions. Use Northwind Portal as the system. Set the evidence period to 2026-09-01 through 2026-10-31. State that the corporate email system is excluded.

### Step 2. Group evidence by outcome

Read `evidence.csv` and group rows by `outcome_id`. You should find five outcomes: ID.AM-01, PR.AA-01, DE.CM-01, RS.MA-01, and GV.RM-01.

### Step 3. Rate each outcome

Apply the rating scale to each outcome.

- ID.AM-01 has an inventory export and an interview note confirming review. Rate it 3.
- PR.AA-01 has a policy and a configuration export. Rate it 3.
- DE.CM-01 has a report showing 82 percent coverage and a note describing manual review. Rate it 2.
- RS.MA-01 has a plan and a tabletop exercise report. Rate it 3.
- GV.RM-01 has a policy but a stale risk register. Rate it 2.

### Step 4. Write rationale

For each rating, write one or two sentences. Name the evidence identifiers. Explain why the rating is not higher.

Example rationale for DE.CM-01: "Evidence EV-005 shows 82 percent log forwarding coverage and EV-006 describes manual review. Coverage is incomplete and the process is not consistent, so the outcome is developing rather than managed."

### Step 5. Build the profile JSON

Create a file named `current_profile.json` with one record per outcome. Each record should contain the outcome identifier, the rating, the evidence identifiers, and the rationale.

### Step 6. Validate the profile

Run the validation script against your JSON file. Fix any reported problems and run it again.

### Step 7. Review consistency

Read your rationales again. Ask whether two outcomes with the same rating have similar evidence strength. If not, adjust the ratings or explain the difference.

## Commands and Code

The following Python script validates a Current Profile file.

Purpose: check that every outcome has a valid rating, at least one evidence reference, and a non-empty rationale.

Prerequisites: Python 3.9 or later and a file named `current_profile.json` in the same folder.

Installation: save the code as `profile_check.py`. No packages are needed.

```python
# profile_check.py
# Illustrative Current Profile validation. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

import json
from pathlib import Path
from typing import Dict, List

VALID_RATINGS = {0, 1, 2, 3, 4}

SAMPLE: Dict[str, object] = {
    "system": "Northwind Portal",
    "evidence_period": "2026-09-01 to 2026-10-31",
    "outcomes": [
        {
            "outcome_id": "ID.AM-01",
            "rating": 3,
            "evidence_ids": ["EV-001", "EV-002"],
            "rationale": "Inventory export and interview note confirm a repeatable review"
        },
        {
            "outcome_id": "DE.CM-01",
            "rating": 2,
            "evidence_ids": ["EV-005", "EV-006"],
            "rationale": "Coverage is incomplete and review is manual"
        },
        {
            "outcome_id": "GV.RM-01",
            "rating": 2,
            "evidence_ids": [],
            "rationale": ""
        }
    ]
}

def validate(profile: Dict[str, object]) -> List[str]:
    """Return a list of problems in a Current Profile."""
    problems: List[str] = []
    if not profile.get("system"):
        problems.append("Missing system name")
    outcomes = profile.get("outcomes", [])
    if not isinstance(outcomes, list):
        return ["outcomes is not a list"]
    for index, item in enumerate(outcomes):
        label = "Outcome " + str(index)
        if item.get("rating") not in VALID_RATINGS:
            problems.append(label + " has an invalid rating")
        if not item.get("evidence_ids"):
            problems.append(label + " has no evidence")
        if not str(item.get("rationale", "")).strip():
            problems.append(label + " has no rationale")
    return problems

def load(path: str) -> Dict[str, object]:
    """Load a profile from a JSON file."""
    return json.loads(Path(path).read_text(encoding="utf-8"))

if __name__ == "__main__":
    for problem in validate(SAMPLE):
        print("PROBLEM:", problem)
```

Explanation of the code:

- `VALID_RATINGS` defines the synthetic scale. A rating outside 0 to 4 is rejected.
- `validate` checks the system name, the type of the outcomes list, and each outcome.
- The sample includes a complete outcome, a developing outcome, and a broken outcome. The broken one should produce three problems.
- `load` is provided so you can run the script against your own file. Replace `validate(SAMPLE)` with `validate(load("current_profile.json"))`.

Execution:

```bash
python profile_check.py
```

Expected output format: one line per problem beginning with `PROBLEM:`. With the embedded sample you should see three problems for the third outcome. The output is illustrative and was not executed during writing.

Error handling: malformed JSON raises `json.JSONDecodeError`. A missing file raises `FileNotFoundError`.

Security considerations: the script reads a local file only. Do not put real organizational data in a training lab.

Limitations: the script cannot judge whether a rating is correct. It checks structure only.

## Expected Results

A correct profile has five outcomes. Four outcomes have complete fields. GV.RM-01 is flagged with an empty rationale if you copied the broken sample record. After you repair the record, the script should print no problem lines.

Your `current_profile.md` should contain a scope statement and five ratings with rationale. Each rationale should name at least one evidence identifier.

## Technical Explanation

A Current Profile is a structured self-assessment. Its value comes from the connection between an outcome rating and the evidence behind it.

```mermaid
flowchart TD
  A["Evidence register"] --> B["Group by outcome"]
  B --> C["Apply rating scale"]
  C --> D["Write rationale"]
  D --> E["Validate structure"]
  E --> F["Current Profile"]
```

The diagram shows that evidence drives the rating, not the other way around. A common error is to choose a desired rating and then search for evidence to support it. That reverses the logic and produces an unreliable profile.

The rating scale in this lab is local. CSF 2.0 does not prescribe this exact scale. An organization must define and publish its scale so that different assessors apply it consistently.

A Current Profile describes a point in time. Evidence ages. A profile built today may be wrong in six months. Record the evidence period so that readers know the time frame.

### Calibrating ratings across assessors

Two people reading the same evidence may assign different ratings. Calibration reduces that problem. Before rating a full profile, the team should rate one outcome together and discuss the result. If one person says 2 and another says 3, ask what evidence each considered. The disagreement usually reveals an unstated rule.

Write the rule down. For example, a rating of 3 requires both a document and an artefact showing current operation. A rating of 2 requires a document or an artefact but not both. Once written, apply the rule to every outcome.

Calibration should be repeated when a new assessor joins the team. A scale that exists only in one person's head is not a scale.

### How a profile supports later work

A Current Profile is an input, not a final product. It is used to build a Target Profile and then a gap assessment. The labs [[CSF-Target-Profile-Lab]] and [[CSF-Gap-Analysis-Lab]] continue this exercise.

The profile also supports risk assessment. A low rating on an outcome that protects customer data may indicate a high risk. See [[20-SP-800-30-Risk-Assessments]] for the method that assigns impact and likelihood.

Finally, the profile supports monitoring. Each rating should have a review date. When evidence changes, the rating should change. A profile that is never updated becomes misleading.

### Recording evidence limitations

Not every outcome has perfect evidence. The profile should say so. If an outcome is rated 1 because only one weak source exists, write that explicitly. A reader should understand what would be needed to raise the rating.

Limitations also include time. Evidence collected in September does not describe October. Record the collection dates and note any gaps.

A profile that hides uncertainty is less useful than one that states it. Leaders can act on a known limitation. They cannot act on a hidden one.

### Working with incomplete evidence

A profile rarely has perfect evidence for every outcome. When evidence is missing, do not invent a rating. Record the outcome as not established, and describe what evidence would be needed. A profile with honest gaps is more useful than one with confident guesses.

Discuss missing evidence with the scope owner. Sometimes the evidence exists but sits in a system the team cannot access. Sometimes the outcome genuinely is not practiced. These are different problems and lead to different actions.

Record the date of the evidence search. A reader should know that a rating of 0 means no evidence was found during a specific period, not that the outcome was proven absent forever.

## Verification

Check your work against the following list.

1. The profile file contains exactly five outcome records.
2. Every rating is an integer from 0 to 4.
3. Every record has at least one evidence identifier.
4. Every record has a non-empty rationale.
5. The scope statement names the system and the evidence period.
6. The validation script prints no problems after you repair the sample.
7. You can explain why DE.CM-01 and GV.RM-01 are rated 2 rather than 3.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Python command not found | Python is not installed or not on the path | Install Python and reopen the terminal |
| JSON decode error | Missing comma or quote | Check the file near the reported line |
| No problem lines appear | You are validating the wrong file | Confirm the path passed to `load` |
| Rating flagged as invalid | Rating stored as a string instead of a number | Remove quotes around the number |
| Rationale flagged as empty | Field contains only spaces | Write a real sentence |

## Security Considerations

All data in this lab is synthetic. Do not use real evidence from an employer or client without written permission. Real evidence may contain personal data, credentials, or internal weaknesses.

Keep the lab folder local. Do not upload profile data to a public service. If you store the lab in version control, confirm that the repository is private.

The validation script does not execute commands against systems. It reads a local file. That keeps the lab safe.

## Cleanup

When you finish, keep your files for study or remove them. To remove the lab, delete the `csf-current-lab` folder. No other system changes were made.

If you used a virtual environment, deactivate it before closing the terminal. No services were started and no network configuration was changed.

## Review Questions

1. Why must a Current Profile include an evidence period?
2. What is the difference between a CSF outcome and a security control?
3. Why is DE.CM-01 rated 2 rather than 3 in the sample?
4. What does the validation script check, and what does it not check?
5. Why should a Current Profile not be described as a certification?
6. How would you change the profile if the asset inventory review stopped happening?
7. What risk does a rating without rationale create?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 publication](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) — NIST. Accessed 2026-11-27.
- [NIST CSF Profiles](https://www.nist.gov/cyberframework/profiles) — NIST. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
