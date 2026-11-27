---
title: CSF Gap Analysis Lab
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - csf
  - lab
  - gap-analysis
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
---

# CSF Gap Analysis Lab

> [!info]+ Key idea
>
> In this lab you compare a Current Profile with a Target Profile, calculate gaps, prioritize them, and produce an action plan. The exercise shows why a gap register needs owners and treatment decisions rather than only numbers.

## Lab Title

Running a Cybersecurity Framework 2.0 Gap Analysis and Building an Action Plan

## Objective

The objective of this lab is to turn two profiles into a prioritized action plan.

After completing this lab, you can:

1. Load current and target ratings from structured data.
2. Calculate gap scores consistently.
3. Apply a priority rule that considers dependencies.
4. Assign treatment decisions and owners.
5. Generate an action plan with dates.
6. Explain why a large gap is not always the highest priority.

## Difficulty

Intermediate. You should be comfortable with the previous two profile labs or equivalent material. You will edit JSON and run a Python script.

## Estimated Duration

120 to 150 minutes. The longer estimate allows for the prioritization discussion and review questions.

## Required Knowledge

You should understand:

- What a Current Profile and a Target Profile represent.
- The six CSF 2.0 functions.
- Basic arithmetic and sorting.
- The concept of an owner and a due date in a remediation plan.

Review [[34-CSF-Gap-Assessment]] before starting. The labs [[CSF-Current-Profile-Lab]] and [[CSF-Target-Profile-Lab]] supply the input data.

## Prerequisites

- Python 3.9 or later.
- A text editor.
- A local folder named `csf-gap-lab`.
- The current and target profile files from the earlier labs, or the synthetic data supplied below.
- No credentials, no network access, and no production data.

## Environment Setup

Create the folder and confirm Python works.

```bash
python --version
```

Create two files named `current.json` and `target.json` using the data below. Create a third file named `gap_analysis.py`.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.9 or later | Calculate gaps and generate plan | Install from python.org |
| Text editor | Edit JSON and Markdown | Any local editor |
| Terminal | Run the script | Built into the operating system |
| Spreadsheet optional | Review the action plan | Any local tool |

No third-party packages are used.

## Dataset or Sample Configuration

The following current ratings use synthetic data for Northwind Portal. Save as `current.json`.

```json
{
  "system": "Northwind Portal",
  "ratings": {
    "GV.RM-01": 2,
    "ID.AM-01": 1,
    "PR.AA-01": 2,
    "DE.CM-01": 1,
    "RS.MA-01": 1
  }
}
```

The following target ratings use the same outcome identifiers. Save as `target.json`.

```json
{
  "system": "Northwind Portal",
  "ratings": {
    "GV.RM-01": 3,
    "ID.AM-01": 3,
    "PR.AA-01": 3,
    "DE.CM-01": 4,
    "RS.MA-01": 3
  }
}
```

Priority metadata is also synthetic. Use this table when assigning treatment.

| Outcome | Priority | Dependency | Suggested owner |
|---|---|---|---|
| GV.RM-01 | Medium | None | Risk manager |
| ID.AM-01 | High | None | IT manager |
| PR.AA-01 | High | ID.AM-01 | IAM lead |
| DE.CM-01 | High | ID.AM-01 | SOC lead |
| RS.MA-01 | Medium | DE.CM-01 | IR lead |

A dependency means the outcome should not start until the prerequisite is reasonably complete. A dependency does not remove the gap.

## Step-by-Step Procedure

### Step 1. Load both profiles

Open both JSON files and confirm that the outcome identifiers match. A missing identifier in one file will be treated as an error by the script.

### Step 2. Calculate raw gaps

For each outcome, subtract the current rating from the target rating. Write the result in a table.

The expected raw gaps are GV.RM-01 = 1, ID.AM-01 = 2, PR.AA-01 = 1, DE.CM-01 = 3, and RS.MA-01 = 2.

### Step 3. Apply the priority rule

Sort outcomes by priority first and by gap size second. High priority comes before medium. Within a priority, the larger gap comes first.

### Step 4. Consider dependencies

Move any outcome whose dependency is not complete to a later phase. ID.AM-01 has no dependency and should be done first. PR.AA-01 and DE.CM-01 depend on it. RS.MA-01 depends on DE.CM-01.

### Step 5. Assign treatment and owner

Choose a treatment for each gap. Use remediate for all gaps in this exercise. Assign the suggested owner from the metadata table.

### Step 6. Set due dates

Set a due date of 2026-12-15 for phase one, 2027-01-31 for phase two, and 2027-03-31 for phase three. Put phase one in ID.AM-01.

### Step 7. Generate the action plan

Run the script to produce a Markdown action plan. Save the output as `action_plan.md`.

### Step 8. Review the plan for realism

Read your plan. Ask whether the dates are achievable with two major improvements funded this year. Adjust phase assignments and record the reason.

## Commands and Code

The following script loads both profiles, calculates gaps, applies priority, and prints an action plan.

Purpose: demonstrate deterministic gap calculation and plan generation from structured data.

Prerequisites: Python 3.9 or later and the two JSON files in the working folder.

Installation: save the code as `gap_analysis.py`. No packages are needed.

```python
# gap_analysis.py
# Illustrative CSF gap analysis. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

import json
from dataclasses import dataclass
from pathlib import Path
from typing import Dict, List

PRIORITY_RANK = {"High": 0, "Medium": 1, "Low": 2}

@dataclass
class Gap:
    outcome_id: str
    current: int
    target: int
    priority: str
    owner: str
    phase: int

META = {
    "GV.RM-01": ("Medium", "Risk manager", 3),
    "ID.AM-01": ("High", "IT manager", 1),
    "PR.AA-01": ("High", "IAM lead", 2),
    "DE.CM-01": ("High", "SOC lead", 2),
    "RS.MA-01": ("Medium", "IR lead", 3),
}

def load_ratings(path: str) -> Dict[str, int]:
    """Load a rating dictionary from a profile file."""
    data = json.loads(Path(path).read_text(encoding="utf-8"))
    ratings = data.get("ratings", {})
    if not isinstance(ratings, dict):
        raise ValueError("ratings must be an object")
    return ratings

def build_gaps(current: Dict[str, int], target: Dict[str, int]) -> List[Gap]:
    """Build a gap list for outcomes present in both profiles."""
    gaps: List[Gap] = []
    for outcome_id, target_value in target.items():
        if outcome_id not in current:
            raise ValueError("Missing current rating for " + outcome_id)
        if outcome_id not in META:
            raise ValueError("Missing metadata for " + outcome_id)
        priority, owner, phase = META[outcome_id]
        gaps.append(
            Gap(outcome_id, current[outcome_id], target_value, priority, owner, phase)
        )
    return gaps

def gap_size(gap: Gap) -> int:
    """Return target minus current rating."""
    return gap.target - gap.current

def action_plan(gaps: List[Gap]) -> List[str]:
    """Return Markdown lines describing the action plan."""
    lines = ["# Synthetic CSF Action Plan", ""]
    for gap in sorted(gaps, key=lambda g: (g.phase, PRIORITY_RANK[g.priority], -gap_size(g))):
        lines.append(
            "- " + gap.outcome_id + " gap " + str(gap_size(gap))
            + " phase " + str(gap.phase)
            + " owner " + gap.owner
        )
    return lines

if __name__ == "__main__":
    current = load_ratings("current.json")
    target = load_ratings("target.json")
    for line in action_plan(build_gaps(current, target)):
        print(line)
```

Explanation of the code:

- `PRIORITY_RANK` defines the priority order.
- `Gap` carries ratings, priority, owner, and phase.
- `META` holds synthetic priority, owner, and phase assignments. In a real program this would be a separate reviewed file.
- `load_ratings` validates that the ratings field is an object.
- `build_gaps` checks that every target outcome has a current rating and metadata. This catches mismatched profiles.
- `action_plan` sorts by phase, then priority, then gap size.
- The script prints Markdown lines so the output can be saved directly.

Execution:

```bash
python gap_analysis.py
```

Expected output format: a Markdown heading followed by one bullet per outcome with gap, phase, and owner. The output is illustrative and was not executed during writing.

Error handling: mismatched identifiers and malformed JSON raise exceptions. A production version should report all mismatches at once.

Security considerations: the script reads local JSON files only. No system is contacted.

Limitations: the phase assignments are manual. The script does not solve scheduling or resource constraints.

## Expected Results

The action plan should list ID.AM-01 in phase one because it has no dependency. PR.AA-01 and DE.CM-01 should appear in phase two. GV.RM-01 and RS.MA-01 should appear in phase three.

DE.CM-01 has the largest raw gap at 3. It does not appear first because of its dependency. This is the central lesson of the lab.

## Technical Explanation

Gap analysis converts two profiles into decisions. The arithmetic is simple. The judgment is not.

```mermaid
flowchart TD
  A["Current ratings"] --> B["Target ratings"]
  B --> C["Calculate gap"]
  C --> D["Apply priority"]
  D --> E["Check dependencies"]
  E --> F["Assign owner and phase"]
  F --> G["Action plan"]
```

The diagram shows that priority and dependency modify the raw gap. A naive sort by gap size would put DE.CM-01 first. Dependency analysis moves it later.

A gap register should also record treatment. Remediate is one option. Accept, transfer, and defer are others. Leadership, not the analyst, should approve accepted risk.

Action plans decay. Review them at least monthly and after any major change. The monitoring program in [[37-Continuous-Monitoring-Plan]] can supply updated evidence.

### Why dependencies change the plan

A dependency is a prerequisite relationship. It does not mean the dependent gap is unimportant. It means work on that gap will be less effective until the prerequisite exists.

In this lab, asset inventory supports both authentication and monitoring. An organization cannot enforce policy on assets it does not know about. It cannot measure log coverage without a list of systems that should be logging. Starting the dependent work earlier often produces results that must be redone.

Dependencies should be documented with a reason. A reviewer may challenge a dependency that exists only because a team prefers a certain order.

Dependencies can also create risk. A high-priority gap that waits on a prerequisite remains open. The risk should be accepted explicitly during the wait, not ignored.

### Communicating the plan

An action plan is a communication tool. Each entry should be understandable by someone who did not attend the analysis.

A good entry names the outcome, the gap, the owner, the phase, and the due date. It should also name the treatment. A reader should not have to infer whether the gap will be remediated or accepted.

Reports should show both the plan and the exceptions. A gap moved to a later phase should have a reason. A gap accepted without remediation should have an approver.

Review the plan at a recurring meeting. A plan that is never discussed will drift. The monitoring program in [[37-Continuous-Monitoring-Plan]] can supply evidence for those reviews.

### Handling disagreement about priorities

Stakeholders may disagree about which gap should be first. The gap score alone will not settle the argument. Return to risk. Ask what harm the gap causes and how quickly that harm could occur.

A dependency can change the answer. A high-priority gap that waits for a prerequisite remains open. Record the accepted risk during the wait.

If disagreement persists, escalate to the authorizing official. The decision belongs to leadership. The analyst's job is to present the evidence and the options clearly.

### Tracking the plan after approval

An approved plan is not the end of the work. Review it at a recurring meeting. Confirm that each phase started on time and that owners are still in their roles.

When a gap is closed, update the Current Profile. A gap register that shows closed items but a profile that still shows low ratings is inconsistent.

If a gap is reopened after remediation, record why. A fix that does not hold indicates a design problem, not a scheduling problem.

### Handling uncertainty in gap scores

A gap score is a difference between two ratings. Both ratings depend on evidence and judgment. A difference of one point may be meaningful for one outcome and trivial for another.

Do not treat a gap of 3 as automatically three times as important as a gap of 1. The scale is ordinal. It tells you order, not magnitude.

Record uncertainty in the action plan. If the current rating was based on weak evidence, say so. The first action may be to gather better evidence rather than to implement a control.

### What to keep from this lab

Keep the two profile files and the generated action plan. They form a small assessment package. A reviewer can trace each action back to a current rating, a target rating, and a priority decision.

Add the action plan to the risk register described in [[20-SP-800-30-Risk-Assessments]]. A gap that affects a high-impact system deserves impact and likelihood analysis.

### Final check on ownership

Before you finish, confirm that every bullet in the action plan names a person. A gap with no owner is an observation. A gap with an owner and a due date is work.

Confirm also that at least one action is assigned to phase one. A plan with no immediate action is unlikely to start.

### Why the gap register needs a date

Both profiles describe points in time. The gap register inherits that limitation. Add a generation date and keep the two profile files with it. A reviewer who reads the plan months later should be able to tell which evidence produced each gap. If a profile is refreshed, generate a new register rather than editing the old one.

## Verification

Check your work against the following list.

1. Both profile files contain the same five outcome identifiers.
2. Raw gaps match the expected values.
3. The action plan contains five bullets.
4. ID.AM-01 is in phase one.
5. DE.CM-01 has gap 3 but is not first in the plan.
6. Every bullet names an owner.
7. You can explain why dependency changes the order.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Missing current rating error | Outcome present in target only | Add it to current.json |
| Missing metadata error | Outcome not in META | Add a metadata record with a reviewed rationale |
| Rating treated as text | Quotes around numbers | Remove quotes |
| Output order unexpected | Priority or phase values changed | Check the META table |
| JSON decode error | Trailing comma | Fix the file near the reported line |

## Security Considerations

The profiles describe security weaknesses. Treat them as sensitive even though they are synthetic in this lab. Do not publish a real gap register to a wide audience.

No active testing occurs. The script performs local arithmetic only. That makes the lab safe for a beginner environment.

## Cleanup

Remove the `csf-gap-lab` folder when finished. No services were started and no system settings were changed. Keep the action plan only if you want it for study.

## Review Questions

1. Why is raw gap size not enough to set priority?
2. What is the effect of a dependency on the action plan?
3. Why is ID.AM-01 scheduled before PR.AA-01?
4. What treatments other than remediate might leadership choose?
5. Who should approve an accepted gap?
6. How often should an action plan be reviewed?
7. What does the script fail to consider about resources?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 publication](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf) — NIST. Accessed 2026-11-27.
- [NIST CSF Profiles](https://www.nist.gov/cyberframework/profiles) — NIST. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5, Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
