---
title: Compliance Risk Register Lab
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Intermediate
tags:
  - security-compliance
  - lab
  - risk-register
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://www.cisecurity.org/controls/v8-1
---

# Risk Register Lab

This lab builds and analyses a fictional risk register with Python. The data describes the fictional Meridian DataWorks organization. No real company or person is involved. The lab runs entirely on a local machine.

> [!info]+ Key idea
>
> A risk register is a structured list of risks with owners, scores, and linked controls. This lab turns a CSV file into inherent risk, residual risk, and a prioritized list. The numbers come from fictional data used only for learning.

## Lab Title

Build and analyse a risk register with Python.

## Objective

After this lab, the learner can:

1. Describe the fields of a risk register.
2. Compute inherent and residual risk scores from likelihood and impact.
3. Group risks by owner and by risk band.
4. Identify risks that exceed a target threshold.
5. Explain the limits of numeric risk scoring.

## Difficulty

Intermediate. The learner needs basic Python and comfort with CSV files.

## Estimated Duration

90 minutes.

## Required Knowledge

- What a risk is: an event that could harm an objective.
- Inherent risk: risk before controls are applied.
- Residual risk: risk after controls are applied.
- Likelihood: how probable the event is.
- Impact: how serious the consequence would be.
- Basic Python data types, lists, dictionaries, and functions.

Review [[21-Security-Risk-Assessment]] and [[23-Risk-Matrix-and-Scoring]] before starting.

## Prerequisites

- Python 3.8 or later installed.
- A text editor.
- A local working directory the learner can write to.
- No network access is required.
- No credentials are used. No secrets are created.

## Environment Setup

Create a working folder and confirm the Python version.

```bash
mkdir -p risk-lab
cd risk-lab
python --version
```

Purpose: prepare an isolated folder and confirm the interpreter. Prerequisites: a shell and Python. Dependencies: none. Expected output: a version string such as `Python 3.11.0`. Error handling: if `python` is not found, use `python3` or install Python from the official source. Security considerations: the folder is local and contains no secrets. Limitations: this lab does not use a virtual environment because no third-party packages are needed. Testing method: the version command must succeed before continuing.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.8+ | Run the analysis script | Official installer or package manager |
| Text editor | Create CSV and script files | Any local editor |
| Terminal | Run commands | Built into the operating system |

No commercial tool is needed. No account is created.

## Dataset or Sample Configuration

Create `risks.csv` with the following fictional content. Every row describes a fictional risk at Meridian DataWorks.

```csv
risk_id,description,likelihood,impact,control_status,owner,residual_likelihood,residual_impact
R-01,Former staff retain access after termination,4,3,Partial,Marcus Hale,2,2
R-02,Critical patch not applied to internet facing host,4,4,Partial,Leah Chen,2,2
R-03,Vendor fails to meet security obligations,3,4,Not implemented,Daniel Okafor,3,4
R-04,Backup restore fails during an incident,2,5,Implemented,Leah Chen,1,2
R-05,Sensitive data sent to wrong recipient,2,4,Partial,Priya Raman,1,3
R-06,Unapproved cloud resource created,3,3,Not implemented,Leah Chen,3,3
R-07,Phishing leads to credential theft,4,5,Partial,Priya Raman,3,3
R-08,Legacy system lacks MFA,5,4,Not implemented,Marcus Hale,5,4
```

Fictional data only. Scores use a 1 to 5 scale. The product gives 1 to 25. The same scale is used in [[33-Gap-Assessment-Case-Study]].

## Step-by-Step Procedure

1. Create the working folder as shown in Environment Setup.
2. Create `risks.csv` with the fictional rows above.
3. Create `risk_report.py` with the code in the next section.
4. Run the script with `python risk_report.py`.
5. Read the output and identify the highest inherent risk.
6. Identify risks whose residual score is still above the target.
7. Group risks by owner and note who has the most items.
8. Write a short paragraph explaining one scoring decision.
9. Change one score in the CSV and rerun the script.
10. Confirm that the ranking changes as expected.

## Commands and Code

Create `risk_report.py`.

```python
# risk_report.py
# Fictional data. NOT_TESTED unless executed locally.
import csv
from collections import Counter

TARGET = 10


def load(path):
    with open(path, newline="", encoding="utf-8") as handle:
        return list(csv.DictReader(handle))


def score(row, likelihood_key, impact_key):
    return int(row[likelihood_key]) * int(row[impact_key])


def analyze(rows):
    results = []
    for row in rows:
        inherent = score(row, "likelihood", "impact")
        residual = score(row, "residual_likelihood", "residual_impact")
        results.append({
            "id": row["risk_id"],
            "owner": row["owner"],
            "inherent": inherent,
            "residual": residual,
            "above_target": residual > TARGET,
        })
    return results


def report(results):
    ranked = sorted(results, key=lambda item: item["inherent"], reverse=True)
    print("Risk ID | Owner | Inherent | Residual | Above target")
    for item in ranked:
        print(f"{item['id']} | {item['owner']} | {item['inherent']} | "
              f"{item['residual']} | {item['above_target']}")
    by_owner = Counter(item["owner"] for item in results)
    print("")
    print("Risks by owner:")
    for owner, count in sorted(by_owner.items()):
        print(f"  {owner}: {count}")


if __name__ == "__main__":
    report(analyze(load("risks.csv")))
```

Purpose: compute inherent and residual scores, rank risks, and count items by owner. Prerequisites: Python 3.8 or later and the CSV file. Dependencies: none. Installation: install Python from the official source. No secrets are used. The CSV contains only fictional descriptions.

Run it:

```bash
python risk_report.py
```

Error handling: a missing file raises `FileNotFoundError`. A non-numeric score raises `ValueError`. A missing column raises `KeyError`. A production script should validate headers and values before computing. Security considerations: the CSV contains fictional names only. In a real program, a risk register may contain sensitive data and should be access controlled. Limitations: the script multiplies two numbers. It does not model uncertainty, dependencies, or risk appetite. Testing method: change R-01 likelihood from 4 to 1 and confirm its inherent score drops from 12 to 3. Validation status: NOT_TESTED.

## Expected Results

The output is a plain text table and an owner count. With the fictional CSV:

- R-07 has inherent 20 and residual 9.
- R-08 has inherent 20 and residual 20.
- R-02 has inherent 16 and residual 4.
- R-01 has inherent 12 and residual 4.
- R-03 has inherent 12 and residual 12.
- R-04 has inherent 10 and residual 2.
- R-05 has inherent 8 and residual 3.
- R-06 has inherent 9 and residual 9.

Two risks remain above the target of 10: R-03 and R-08. R-07 residual is 9, which is at the boundary. Leah Chen owns three risks, the most of any owner.

This output is illustrative and was not produced by execution. If a learner's output differs, check the CSV values and the column names.

## Technical Explanation

Multiplication combines likelihood and impact. A risk with likelihood 5 and impact 4 scores 20. A risk with likelihood 1 and impact 4 scores 4. Multiplication makes high values in both dimensions stand out. It also treats 1×20 and 4×5 as equal, which may not reflect reality. That is a known limitation of simple matrices.

Inherent scores describe the risk before controls. Residual scores describe the risk after controls. The gap between them shows the value of the control. R-04 moves from 10 to 2, a large reduction. R-03 does not move because the control is not implemented. That is exactly what the register should show.

Sorting by inherent risk puts the biggest raw exposures first. Sorting by residual risk puts the remaining exposure first. A program should look at both. A high inherent risk with low residual risk is well controlled. A moderate inherent risk with high residual risk is a problem.

Counting by owner finds concentration. One owner with many risks may be overloaded. The count is not a performance measure. It is a signal for review.

### Extended technical notes on scoring

The 5 by 5 matrix is a qualitative score presented as a number. That is useful and dangerous. It is useful because teams can discuss a score. It is dangerous because 12 and 10 look close, even when one is high and one is moderate. Always show the band beside the score.

Three alternative models exist. A qualitative model uses words only: low, medium, high. It avoids false precision but is hard to aggregate. A semi-quantitative model uses numbers with descriptions, like this lab. A quantitative model uses money, such as expected loss per year. Expected loss is likelihood per year multiplied by impact in money. A quantitative model needs data the fictional lab does not have.

Sensitivity analysis helps a team understand a score. Recompute the register with likelihood raised by one for all items. If the ranking changes dramatically, the scores are fragile. Meridian performed this check in 2026 and found that two items swapped priority. The team documented the uncertainty instead of pretending the order was exact.

### Uncertainty and confidence

Every score should carry a confidence value. Meridian uses high, medium, and low. High means the team has data and an agreed scale. Medium means the score depends on an assumption. Low means the score is a placeholder.

A low-confidence score is not an error. It is a statement about knowledge. The register should show it and schedule a review. A high-confidence score that is wrong is more dangerous, because nobody revisits it.

### A second analysis: expected loss

The function below computes a fictional expected loss. It uses the standard library.

```python
# expected_loss.py
# Fictional data. NOT_TESTED unless executed locally.
EVENTS = [
    {"id": "R-08", "per_year": 1.0, "loss": 250000},
    {"id": "R-07", "per_year": 0.5, "loss": 400000},
]


def expected(items):
    return {row["id"]: round(row["per_year"] * row["loss"])
            for row in items}


if __name__ == "__main__":
    print(expected(EVENTS))
```

Purpose: show a quantitative alternative to the matrix. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. The values are fictional. Expected output format: a dictionary of risk identifiers to expected loss. With the values above, R-08 is 250000 and R-07 is 200000. This output is illustrative and was not produced by execution. Error handling: a missing key raises `KeyError`. Security considerations: fictional financial data only. Limitations: the frequency and loss values are invented. A real model needs evidence and expert review. Testing method: change `per_year` to 2.0 and confirm the value doubles. Validation status: NOT_TESTED.

### Common analysis mistakes

- Treating the score as a probability. It is not.
- Comparing scores from different scales.
- Letting a stakeholder lower an impact because the fix is cheap.
- Ignoring a risk because it has no control yet.
- Never rescoring after remediation.

### Connecting the register to the case

The fictional register in this lab matches the one described in [[31-Fictional-Organization-Case-Study]]. R-08 became the legacy MFA waiver finding. R-02 became the change approval finding. The lab data is a teaching slice of the same fictional organization. No real data is used.

## Verification

1. Confirm the script runs without error.
2. Confirm that every risk ID appears exactly once in the table.
3. Manually compute R-08: 5 × 4 = 20 inherent, 5 × 4 = 20 residual.
4. Confirm the script prints 20 for both values.
5. Confirm that the above-target flag is true for R-03 and R-08.
6. Confirm that the owner count totals 8.
7. Change one CSV score, rerun, and confirm the ranking changes.
8. Restore the original CSV before finishing.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `FileNotFoundError` | CSV not in the working folder | Run the script from the folder containing `risks.csv` |
| `ValueError` on a score | Empty or non-numeric field | Check the CSV rows for missing values |
| `KeyError` | Column name does not match | Compare header names with the script exactly |
| Only one row printed | CSV has one data line | Check that all rows were copied |
| All residual scores equal inherent | Residual columns hold the same values | Edit the fictional residual columns |

## Security Considerations

This lab uses fictional data only. No personal data, credentials, or secrets are present. In a real risk register:

- Restrict access. Risk records can reveal weaknesses.
- Keep an audit trail of score changes.
- Do not publish registers outside the authorized group.
- Store the file in a controlled location.
- Apply retention rules when the register is superseded.

Do not put real customer data in a learning lab. Do not test on a production system.

## Cleanup

1. Keep the folder if the learner wants to reuse it.
2. Otherwise delete `risk-lab` and its files.
3. Confirm no files were written outside the folder.
4. Restore any changed CSV values before archiving.

No system configuration was changed. No network service was used.

## Review Questions

1. What is the difference between inherent and residual risk?
2. Why does the script rank by inherent risk but flag residual risk?
3. What does a large gap between the two scores suggest?
4. Why is multiplication a limited scoring method?
5. What does counting risks by owner reveal?
6. Why should a risk register have an audit trail of changes?
7. What would change if the target were 15 instead of 10?
8. Why is fictional data used in this lab?

### Further practice

Recreate the register with three additional fictional risks. Give one a likelihood of 5 and an impact of 5. Give one a likelihood of 1 and an impact of 5. Give one a likelihood of 5 and an impact of 1. All three score differently: 25, 5, and 5. Yet they are not equivalent risks. The first is severe, the second is unlikely but severe, and the third is frequent but minor. Discuss how a written description helps a reader distinguish them. This exercise shows why a number alone is never a complete risk statement.

Then add a confidence field to each row. Mark one score low because no data supports it. Rerun the analysis and decide whether a low-confidence score changes the order. Record the decision in a short paragraph. That is the kind of judgment a real risk register requires.

### Final reflection

Write two sentences about what the register does not tell you. It does not tell you whether the score is correct. It does not tell you who will act. A register is a conversation starter, not a decision. The decision belongs to a person with authority and evidence. That distinction is the most important lesson in this lab.

### Optional extension

Add a `confidence` column to `risks.csv` and update the script to print it beside the band. Confirm that a low-confidence high risk is still visible in the ranked list. Do not let a confidence flag hide a score. It should inform the reader, not reorder the table silently.

### Final note

Keep `risks.csv` and `risk_report.py` together so the analysis can be reproduced.

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [NIST SP 800-30](https://csrc.nist.gov/publications/detail/sp/800-30/rev-1/final) — NIST. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
