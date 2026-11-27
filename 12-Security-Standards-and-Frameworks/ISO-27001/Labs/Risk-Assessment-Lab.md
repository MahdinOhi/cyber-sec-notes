---
title: Risk Assessment Lab
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - lab
  - risk-assessment
  - criteria
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Risk Assessment Lab

> [!info]+ Key idea
>
> In this lab you apply approved criteria to a set of scenarios, decide treatment, and test whether your decisions are consistent. You use a qualitative method and record reasons.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This lab teaches a local method in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified. No scoring formula is presented as a requirement.

---

## Lab Title

Applying qualitative criteria and treatment decisions to a synthetic risk set

## Objective

By the end of this lab you can do the following.

1. Define plain-language impact and likelihood criteria before assessment.
2. Apply those criteria consistently to six scenarios.
3. Choose a treatment option and justify it.
4. Identify residual risk and name the accepting owner.
5. Detect inconsistency with a small Python checker.

## Difficulty

Advanced. You need the concepts from [[32-Risk-Evaluation-and-Treatment]] and comfort with basic Python.

## Estimated Duration

150 to 180 minutes. Criteria design takes about 30 minutes. Assessment takes about 60 minutes. Script work and review take about 60 minutes.

## Required Knowledge

Read these notes first.

- [[04-CIA-and-Security-Properties]] for the properties.
- [[31-Risk-Identification-and-Analysis]] for scenario construction.
- [[32-Risk-Evaluation-and-Treatment]] for evaluation and treatment.
- [[38-Risk-Register-Script]] for the register tool.

You also need the scope and asset ideas from [[29-ISMS-Scope-and-Context-Analysis]] and [[30-Asset-Inventory-for-ISMS]].

## Prerequisites

- Python 3.9 or newer.
- A text editor.
- A writable folder such as `D:\labs\iso27001-risk-assessment\`.
- The completed scenarios from the Risk Register Lab, or the sample data in this lab.
- Synthetic data only.

No network access is required. The lab runs entirely on your local machine.

## Environment Setup

Create the working folder and files.

```powershell
New-Item -ItemType Directory -Force -Path "D:\labs\iso27001-risk-assessment" | Out-Null
Set-Location "D:\labs\iso27001-risk-assessment"
New-Item -ItemType File -Force -Path "assessment.json" | Out-Null
New-Item -ItemType File -Force -Path "check_consistency.py" | Out-Null
python --version
```

Expected output shows the Python version. If Python is not recognized, install it and restart the terminal.

## Tools

| Tool | Role | Installation |
|---|---|---|
| Python 3.9+ | Runs the consistency checker | Install from the official Python site |
| Text editor | Writes criteria and scenarios | Any editor works |
| PowerShell | Runs commands | Built into Windows |

Standard library only: `json`, `collections`, `pathlib`.

## Dataset or Sample Configuration

Use the fictional Northwind Clinic. Define criteria before looking at results.

Impact criteria.

- Minor: localized inconvenience with quick recovery and no sensitive data exposed.
- Serious: key service degraded for a working day or a limited set of sensitive records exposed.
- Severe: essential service stopped for more than a day, many sensitive records exposed, or legal notification likely.

Likelihood criteria.

- Rare: no known history and strong controls in place.
- Possible: plausible in the sector or a related weakness exists.
- Likely: known weakness, recent incidents, or easy path observed.

Acceptance rule for this lab only: severe impact is never retained without management approval; serious impact with likely likelihood requires modification. This rule is a local exercise rule, not an ISO requirement.

Use these six scenarios.

| ID | Scenario | Impact | Likelihood | Property |
|---|---|---|---|---|
| S-01 | Stolen password exposes contact records | serious | possible | confidentiality |
| S-02 | Ransomware stops appointment service | severe | possible | availability |
| S-03 | Misaddressed email sends list to wrong clinic | serious | rare | confidentiality |
| S-04 | Paper forms read by visitor | minor | possible | confidentiality |
| S-05 | Cloud provider outage stops booking | severe | rare | availability |
| S-06 | Developer change alters appointment records | serious | possible | integrity |

## Step-by-Step Procedure

1. Write the impact and likelihood criteria in your own words in a file named `criteria.md`.
2. Read each scenario and identify the property harmed.
3. Assign impact using your criteria. Write a one-sentence reason.
4. Assign likelihood using your criteria. Write a one-sentence reason.
5. Decide whether the risk needs treatment under your acceptance rule.
6. Choose a treatment option for each scenario: modify, avoid, share, or retain.
7. Name a control topic where modification is chosen.
8. State residual risk in plain language.
9. Name the owner who accepts residual risk.
10. Write the six scenarios into `assessment.json`.
11. Create and run the consistency checker.
12. Review the reported inconsistencies and correct your reasoning or your data.
13. Complete the Verification checks.

The written reasons matter more than the categories. A category without a reason cannot be reviewed.

## Commands and Code

Create `assessment.json` with the following content. Some values are intentionally inconsistent for you to find.

```json
[
  {
    "scenario_id": "S-01",
    "property": "confidentiality",
    "impact": "serious",
    "likelihood": "possible",
    "treatment": "modify",
    "topic": "A.9",
    "owner": "Data Lead",
    "reason": "Password reuse is common in the sector"
  },
  {
    "scenario_id": "S-02",
    "property": "availability",
    "impact": "severe",
    "likelihood": "possible",
    "treatment": "retain",
    "topic": "",
    "owner": "",
    "reason": "Restore test has never succeeded"
  },
  {
    "scenario_id": "S-03",
    "property": "confidentiality",
    "impact": "serious",
    "likelihood": "rare",
    "treatment": "modify",
    "topic": "A.13",
    "owner": "Operations Lead",
    "reason": "No prior misaddressing reported"
  },
  {
    "scenario_id": "S-04",
    "property": "confidentiality",
    "impact": "minor",
    "likelihood": "possible",
    "treatment": "retain",
    "topic": "",
    "owner": "Office Manager",
    "reason": "Few paper records and short exposure window"
  },
  {
    "scenario_id": "S-05",
    "property": "availability",
    "impact": "severe",
    "likelihood": "rare",
    "treatment": "share",
    "topic": "A.15",
    "owner": "Operations Lead",
    "reason": "Provider has a service agreement"
  },
  {
    "scenario_id": "S-06",
    "property": "integrity",
    "impact": "serious",
    "likelihood": "possible",
    "treatment": "modify",
    "topic": "A.14",
    "owner": "Engineering Lead",
    "reason": "Recent changes had no peer review"
  }
]
```

Create the consistency checker as `check_consistency.py`.

```python
import json
from collections import Counter
from pathlib import Path

ALLOWED = {
    "minor", "serious", "severe", "rare", "possible", "likely",
    "confidentiality", "integrity", "availability",
    "modify", "avoid", "share", "retain"
}

data = json.loads(Path("assessment.json").read_text(encoding="utf-8"))
problems = []

for item in data:
    sid = item.get("scenario_id", "?")
    for key in ("impact", "likelihood", "property", "treatment"):
        value = (item.get(key) or "").strip().lower()
        if value not in ALLOWED:
            problems.append(f"{sid}: unknown {key} {value!r}")
    if not (item.get("reason") or "").strip():
        problems.append(f"{sid}: no reason recorded")

    impact = (item.get("impact") or "").strip().lower()
    treatment = (item.get("treatment") or "").strip().lower()
    likelihood = (item.get("likelihood") or "").strip().lower()

    if impact == "severe" and treatment == "retain":
        problems.append(f"{sid}: severe risk retained without management approval")
    if impact == "serious" and likelihood == "likely" and treatment not in {"modify", "avoid"}:
        problems.append(f"{sid}: serious likely risk not modified or avoided")
    if treatment == "modify" and not (item.get("topic") or "").strip():
        problems.append(f"{sid}: modification has no control topic")
    if not (item.get("owner") or "").strip():
        problems.append(f"{sid}: no owner")

counts = Counter((r.get("treatment") or "?").strip() for r in data)
for problem in problems:
    print(problem)
print(f"{len(data)} scenarios, {len(problems)} consistency problems")
print("treatments: " + ", ".join(f"{k}={v}" for k, v in sorted(counts.items())))
```

Run it.

```powershell
python check_consistency.py
```

Explanation of the code: the script checks controlled values and requires a reason and an owner. It then applies the two local acceptance rules from this lab. It flags a severe retained risk without approval and a serious likely risk that is not modified or avoided. It also requires a control topic for modification. These rules are exercise choices, not ISO requirements.

Expected output with the sample data: S-02 is flagged for severe retained risk without approval and no owner. Other rows should pass if your criteria match.

Expected output format: one problem per line, a count line, then a treatment count line.

Error handling: malformed JSON raises `json.JSONDecodeError`. Missing keys produce empty values and reported problems.

Security considerations: assessment data reveals weaknesses. Use fictional data only.

Limitations: the checker enforces your local rules. It cannot judge whether the rules are sensible or whether impact is realistic.

## Expected Results

You should observe the following.

- A criteria file with plain-language definitions.
- Six scenarios with properties, impacts, likelihoods, and reasons.
- Treatment decisions that satisfy your acceptance rule.
- A checker run with at least one reported problem, then a clean run.
- A short paragraph naming who accepts residual risk for S-02.

Your decisions may differ from another learner's. Consistency with your own criteria is the test.

## Technical Explanation

Assessment is judgment under defined rules. The rules must come first. If you choose criteria after seeing results, you can make any risk look acceptable. That is why this lab asks you to write criteria before assessment.

Qualitative scales need written reasons. A reason is a small piece of evidence. It lets another person review your thinking. It also helps next year, when the same scenario comes up again.

Treatment options have different effects. Modification reduces risk with a control. Avoidance removes the activity. Sharing transfers some consequence but leaves oversight duties. Retention requires authority and a record. A severe risk retained without approval is a signal that the decision was made by default.

Residual risk is what remains after treatment. It should be judged against the same criteria. If it is still above the acceptance threshold, more treatment or explicit leadership acceptance is needed. The organization's risk owners make that call.

> [!important]+ Keep the method honest
>
> The checker does not multiply numbers. It enforces the rules you wrote. If you add a scoring model later, document it locally and never call it an ISO requirement.

## Verification

Complete all of the following checks.

1. Run `python check_consistency.py` and confirm a clean output.
2. Confirm the criteria file predates the scenario decisions in your notes.
3. Confirm each scenario has a written reason.
4. Confirm each modified scenario names a control topic.
5. Confirm no severe risk is retained without a named approver.
6. Confirm each scenario has an owner.
7. Explain aloud the difference between residual risk and accepted risk.
8. Confirm all data is fictional.

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `JSONDecodeError` | Syntax error in JSON | Check near the reported line |
| Unknown value reported | Different spelling or capitalization | Use the controlled list |
| Severe retained problem | Treatment set to retain | Change treatment or add named approval |
| No owner reported | Empty owner field | Assign a named role |
| No modification topic | Topic left blank | Add the chosen annex theme label |
| All decisions look the same | Criteria too broad | Refine criteria definitions |

## Security Considerations

- Use synthetic scenarios only.
- Do not record real incident details in a learning file.
- A real assessment register is sensitive and should be restricted.
- The script makes no network calls.
- Keep criteria and results together so decisions can be reconstructed.

## Cleanup

Keep your files as a learning record. To reset the lab, remove only the files you created.

```powershell
Remove-Item -Path "D:\labs\iso27001-risk-assessment\assessment.json" -ErrorAction SilentlyContinue
Remove-Item -Path "D:\labs\iso27001-risk-assessment\check_consistency.py" -ErrorAction SilentlyContinue
Remove-Item -Path "D:\labs\iso27001-risk-assessment\criteria.md" -ErrorAction SilentlyContinue
```

### Extended Practice

Change the acceptance rule and rerun the assessment. Add a rule that serious impact with rare likelihood may be retained with a named approver. Update S-03 accordingly and confirm the checker still passes.

This exercise shows that criteria drive outcomes. The same scenario can lead to a different decision under a different rule. That is why criteria must be approved before assessment and reviewed only through a controlled change.

### Optional sensitivity check

A sensitivity check asks which decision changes if one input changes. Add the following block to the checker.

```python
changed = 0
for item in data:
    if (item.get("impact") or "").strip().lower() == "serious" and \
       (item.get("likelihood") or "").strip().lower() == "rare":
        print(f"{item.get('scenario_id')}: decision depends on rare likelihood")
        changed += 1
print(f"{changed} scenarios sensitive to likelihood")
```

Explanation: the block prints scenarios whose decision depends on a rare likelihood. Expected output is one line per such scenario and a count. Error handling: missing keys produce empty strings. Security considerations: assessment data is sensitive; restrict output. Limitations: the check does not recompute decisions. Code validation: `NOT_TESTED`. Testing method: change S-03 likelihood to possible and confirm the line disappears.

### Criteria calibration exercise

Assessment consistency improves with calibration. Take two scenarios with the same impact and likelihood but different properties. Write a short explanation of why the treatment decision is the same or different. If the decision differs, name the reason. The reason should come from criteria or context, not from personal preference.

Repeat with two scenarios that have different impact levels but the same treatment. Ask whether the criteria justify the similarity. This exercise reveals hidden assumptions.

### Documenting the decision package

A decision package should let a reviewer reconstruct the assessment. Keep the criteria file, the scenario list, the reasons, and the checker output together with dates. Add a short note naming who approved the criteria and who accepted residual risk.

A reviewer should be able to answer four questions from the package. What was the rule? What was observed? What was decided? Who decided? If any answer is missing, add it before management review.

### Criteria approval record

Write a short approval record for your criteria. Include the approver, the date, the scope of the assessment, and a note that criteria were set before scenarios were assessed. This record is what makes the assessment defensible later.

Add a sentence describing how a change to criteria would be handled. A controlled change records the reason and the approver. An informal change makes past decisions incomparable with current ones.

### Reflection on authority

Write two sentences explaining why the assessment team cannot accept residual risk on behalf of the business. The team supplies analysis. The owner holds authority and accepts the consequence. A clear separation prevents hidden decisions.

Note one situation where you would escalate rather than decide. A severe risk with no control option is a good example. Escalation is a decision to involve authority, not a failure of analysis.

Keep the criteria file, the scenario file, and the checker output together. A reviewer who has all three can reconstruct the assessment. Separating them makes the reasoning hard to follow.

### Discussion prompts

Discuss why a severe risk retained without approval is a concern. Retention keeps exposure. Without authority, nobody has accepted it. It is unmanaged rather than accepted.

Discuss why residual risk should be written in plain language. A label such as medium does not tell a leader what could still happen. A description supports a meaningful decision.

## Review Questions

1. Why are criteria defined before scenarios are assessed?
2. What makes a qualitative reason useful?
3. What is the difference between modify and share?
4. Why is a severe retained risk a concern?
5. What is residual risk?
6. Who accepts residual risk in a real organization?
7. Why does the checker not compute a score?
8. How would you keep criteria consistent across years?

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify risk guidance manually. Accessed 2026-11-27.
- [NIST Risk Management Framework information](https://csrc.nist.gov/projects/risk-management) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
