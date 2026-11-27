---
title: Compliance Report Lab
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - lab
  - reporting
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://www.aicpa-cima.com/
---

# Compliance Report Lab

This lab generates a compliance report from fictional control, finding, and evidence data. The learner writes a Python script that produces a Markdown report and checks it. The data describes the fictional Meridian DataWorks organization.

> [!info]+ Key idea
>
> A report is only as good as its definitions. This lab computes pass rate, coverage, and overdue counts from one source of truth. It also shows why a number without a denominator can mislead.

## Lab Title

Generate a compliance report from structured data with Python.

## Objective

After this lab, the learner can:

1. Load control, finding, and evidence data from JSON.
2. Compute pass rate and evidence coverage.
3. Count open and overdue findings.
4. Render a Markdown report with definitions.
5. Explain why a report is internal data and not an external assurance product.

## Difficulty

Advanced. The learner needs Python file handling and comfort with structured data.

## Estimated Duration

110 minutes.

## Required Knowledge

- Pass rate is passing tests divided by total tests.
- Coverage is tested assets divided by in-scope assets.
- An overdue finding is open and past its due date.
- A report should state its audience, source, and definitions.
- Review [[30-Compliance-Dashboards-and-Reporting]] before starting.

## Prerequisites

- Python 3.8 or later.
- A writable local folder.
- A text editor.
- No network access and no credentials are needed.

## Environment Setup

```bash
mkdir -p report-lab
cd report-lab
python --version
```

Purpose: prepare an isolated folder and confirm Python. Prerequisites: shell and Python. Dependencies: none. Expected output: a Python version string. Error handling: use `python3` if needed. Security considerations: local fictional data only. Limitations: the lab writes a plain text Markdown file. Testing method: confirm the version command succeeds.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.8+ | Compute and render the report | Official installer or package manager |
| Text editor | Create JSON and Python files | Any local editor |
| Terminal | Run commands | Built into the operating system |

## Dataset or Sample Configuration

Create `controls.json`:

```json
{
  "controls": [
    {"id": "C-01", "status": "Pass", "tested": true},
    {"id": "C-02", "status": "Fail", "tested": true},
    {"id": "C-03", "status": "Pass", "tested": true},
    {"id": "C-04", "status": "Untested", "tested": false},
    {"id": "C-05", "status": "Pass", "tested": true}
  ],
  "in_scope": 6
}
```

Create `findings.json`:

```json
{
  "findings": [
    {"id": "F-2026-03", "status": "Open", "due": "2026-03-31", "severity": "Medium"},
    {"id": "F-2026-05", "status": "Closed", "due": "2026-06-30", "severity": "High"},
    {"id": "F-2026-09", "status": "Open", "due": "2026-06-30", "severity": "Low"},
    {"id": "F-2026-11", "status": "Open", "due": "2026-12-20", "severity": "High"}
  ]
}
```

Create `evidence.json`:

```json
{
  "items": [
    {"id": "EV-01", "current": true},
    {"id": "EV-02", "current": true},
    {"id": "EV-03", "current": false}
  ],
  "required": 4
}
```

Fictional data only. The report date is fixed at 2026-11-27 for repeatability.

## Step-by-Step Procedure

1. Create `report-lab` and change into it.
2. Create the three JSON files above.
3. Create `make_report.py` from the next section.
4. Run `python make_report.py`.
5. Open `compliance_report.md` and read it.
6. Check each computed value against a manual calculation.
7. Change one control status and rerun.
8. Confirm the pass rate changes.
9. Add a sentence explaining the change under a narrative heading.
10. Restore the original data.

## Commands and Code

Create `make_report.py`.

```python
# make_report.py
# Fictional data. NOT_TESTED unless executed locally.
import json
from collections import Counter
from datetime import date

REPORT_DATE = date(2026, 11, 27)


def load(path):
    with open(path, encoding="utf-8") as handle:
        return json.load(handle)


def metrics(control_data, finding_data, evidence_data):
    controls = control_data["controls"]
    findings = finding_data["findings"]
    evidence = evidence_data["items"]
    status = Counter(item["status"] for item in controls)
    tested = sum(1 for item in controls if item["tested"])
    passing = status.get("Pass", 0)
    open_findings = [f for f in findings if f["status"] == "Open"]
    overdue = [f for f in open_findings
               if date.fromisoformat(f["due"]) < REPORT_DATE]
    current = sum(1 for item in evidence if item["current"])
    return {
        "status": status,
        "tested": tested,
        "in_scope": control_data["in_scope"],
        "pass_rate": round(passing / tested, 3) if tested else 0,
        "coverage": round(tested / control_data["in_scope"], 3)
                    if control_data["in_scope"] else 0,
        "open": len(open_findings),
        "overdue": len(overdue),
        "evidence_freshness": round(current / evidence_data["required"], 3)
                              if evidence_data["required"] else 0,
    }


def render(data):
    lines = ["# Internal Compliance Report", ""]
    lines.append(f"Report date: {REPORT_DATE.isoformat()}")
    lines.append("")
    lines.append("This is an internal report. It is not an external report.")
    lines.append("")
    lines.append("## Definitions")
    lines.append("")
    lines.append("Pass rate is passing tests divided by tested controls. "
                 "Coverage is tested controls divided by in-scope controls. "
                 "Evidence freshness is current items divided by required items.")
    lines.append("")
    lines.append("| Metric | Value |")
    lines.append("|---|---:|")
    lines.append(f"| Pass rate | {data['pass_rate']} |")
    lines.append(f"| Coverage | {data['coverage']} |")
    lines.append(f"| Tested controls | {data['tested']} |")
    lines.append(f"| In-scope controls | {data['in_scope']} |")
    lines.append(f"| Open findings | {data['open']} |")
    lines.append(f"| Overdue findings | {data['overdue']} |")
    lines.append(f"| Evidence freshness | {data['evidence_freshness']} |")
    return "\n".join(lines)


if __name__ == "__main__":
    values = metrics(load("controls.json"), load("findings.json"),
                     load("evidence.json"))
    with open("compliance_report.md", "w", encoding="utf-8") as handle:
        handle.write(render(values))
    print("Report written")
```

Purpose: compute metrics from three JSON files and write a Markdown report. Prerequisites: Python 3.8 or later and the three JSON files. Dependencies: none. Installation: install Python from the official source. No secrets are used.

Run it:

```bash
python make_report.py
```

Expected output format: the terminal prints `Report written`. The file `compliance_report.md` contains a heading, a definitions paragraph, and a metric table. This output is illustrative and was not produced by execution. Error handling: a missing file raises `FileNotFoundError`. Invalid JSON raises `JSONDecodeError`. An invalid date raises `ValueError`. A production version should validate all inputs. Security considerations: the report is internal. Restrict distribution. Limitations: the script has no trend, no population context, and no narrative generation. Testing method: change `C-02` to `Pass` and confirm the pass rate rises from 0.75 to 1.0. Validation status: NOT_TESTED.

## Expected Results

With the fictional data:

- Tested controls: 4 of 5. Coverage: 4 divided by 6, or 0.667.
- Passing controls: 3 of 4. Pass rate: 0.75.
- Open findings: 3.
- Overdue findings: 2, because F-2026-03 and F-2026-09 are open and past 2026-11-27.
- Evidence freshness: 2 of 3 required, or 0.5.

The report must state that it is internal. It must include definitions. These values are illustrative and were not produced by execution.

## Technical Explanation

Pass rate and coverage answer different questions. Pass rate says how many tested controls passed. Coverage says how much of the scope was tested. A report that shows only pass rate can be made to look good by testing fewer controls. Showing both numbers prevents that. This is the same rule used in [[28-Continuous-Control-Monitoring]].

The denominator for pass rate is tested controls, not in-scope controls. That choice is a definition, and the report states it. A reader who assumes the denominator is in-scope controls would read 0.75 as 3 of 6. Definitions remove the ambiguity.

Open findings exclude closed ones. Overdue findings are a subset of open ones with a due date before the report date. Counting overdue across all findings would include closed items and overstate the problem. This distinction matters in [[27-Audit-Findings-and-Corrective-Actions]].

Evidence freshness uses the required count from the evidence file, not the item count. That is a deliberate mismatch in the fictional data. It shows why definitions must name the denominator.

Rendering to a separate file matters. A report should be reproducible. Running the script twice with the same data must produce the same file. The fixed report date supports that. A live date would change the output every day.

> [!warning+] Internal report, not external assurance
>
> Only an authorized external party can issue a SOC 2 report, a certificate, or a ROC. This script produces internal data. Do not rename or distribute it as an external report.

### Extended notes on report design

A report is a product with a consumer. The consumer in this lab is a program manager who wants to know what to do this week. That is why the report shows overdue findings and evidence freshness. A board report would show risk against appetite instead.

Design the report backwards from the decision. Write the decision first. Then list the numbers needed to make it. Then delete every number that does not support the decision. This is the fastest way to reduce a report from twenty tiles to five.

### Trend support

A single report shows a state. A trend shows direction. The script below adds fictional prior values and computes a change. It uses the standard library.

```python
# trend.py
# Fictional data. NOT_TESTED unless executed locally.
current = {"pass_rate": 0.75, "coverage": 0.667}
previous = {"pass_rate": 0.80, "coverage": 0.600}


def change(now, before):
    return {key: round(now[key] - before[key], 3) for key in now}


if __name__ == "__main__":
    print(change(current, previous))
```

Purpose: show direction beside a value. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. Expected output format: a dictionary of changes. With the values above, pass rate is -0.05 and coverage is 0.067. This output is illustrative and was not produced by execution. Error handling: a missing key raises `KeyError`. Security considerations: internal fictional data only. Limitations: a change has no explanation. The narrative supplies it. Testing method: set previous pass rate to 0.75 and confirm zero change. Validation status: NOT_TESTED.

### Narrative rules

A good narrative has three sentences. Sentence one states what changed. Sentence two states why. Sentence three states what happens next.

Example from the fictional case: "Pass rate fell from 0.80 to 0.75. A new cloud account entered scope and its controls were not fully tested. Coverage rises to 0.667 and the account will be tested by 2026-12-15." That is complete and short.

A narrative must not invent a cause. If the reason is unknown, say so. "The cause is under review" is acceptable. A confident wrong explanation is worse than an honest gap.

### Distribution control

A generated file is easy to copy. That is a risk for internal reports. Meridian adds a footer line with the classification and the intended audience. The file name includes the date. A report from a previous month can be identified without opening it.

Never overwrite a published report. Generate a new file with a new date. An overwritten report destroys the record of what management saw at the time. That matters when a decision is reviewed later.

### Limits of automated reporting

The script does not decide what is important. A high finding that is close to closure may matter more than a low count. The manager reads the narrative and the overdue list and makes that judgment. Automation handles arithmetic, not priority.

The script also does not verify input accuracy. A wrong status in `controls.json` produces a wrong report. That is why the lab includes a manual verification procedure. Automation speeds up a trusted process. It does not create trust.

## Verification

1. Confirm `python make_report.py` prints `Report written`.
2. Open `compliance_report.md`.
3. Confirm the internal warning sentence appears.
4. Confirm the definitions paragraph appears.
5. Manually compute 3 of 4 and confirm pass rate 0.75.
6. Manually compute 4 of 6 and confirm coverage 0.667.
7. Confirm open findings is 3 and overdue is 2.
8. Change one status, rerun, and confirm the value changes.
9. Restore the original data.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `FileNotFoundError` | Wrong working folder | Run from `report-lab` |
| `JSONDecodeError` | Trailing comma in JSON | Fix the syntax in an editor |
| `ValueError` on a date | Date not in ISO format | Use `YYYY-MM-DD` |
| `ZeroDivisionError` | Denominator is zero | The script guards this; check edited files |
| `compliance_report.md` unchanged | Script failed before write | Read the terminal error first |

## Security Considerations

The lab uses fictional data only. No personal data or credentials are used. In a real report generator:

- Restrict read access to the source data.
- Validate that the report recipient is authorized.
- Do not embed secrets in the script.
- Keep a copy of the exact input files with each report.
- Store the report where it cannot be silently edited.
- Apply retention rules when the period closes.

Do not share an internal report outside the authorized group. Do not claim it is an auditor's report.

## Cleanup

1. Restore the three JSON files to their original content.
2. Keep or delete `compliance_report.md` as needed.
3. Delete `report-lab` if it is no longer needed.
4. Confirm no files were written outside the folder.

No system configuration changed. No network calls were made.

## Review Questions

1. Why show pass rate and coverage together?
2. What is the denominator for each metric in this lab?
3. Why does the overdue count exclude closed findings?
4. Why is the report date fixed rather than live?
5. Why must the report state that it is internal?
6. What would a reader conclude if definitions were omitted?
7. How would you add a trend line to this report?
8. Why should exact input files be kept with each report?

### Further practice

Add two fictional findings with the same condition but different identifiers. Confirm that the open count rises by two. Then decide whether those should be one finding or two. The correct answer for a real program is to group by root cause. The script cannot do that. This exercise shows the limit of automation in reporting.

Change `in_scope` in `controls.json` from 6 to 8 and rerun. Coverage falls while pass rate stays the same. Write one sentence explaining the change for a reader who only looks at pass rate. That sentence is the narrative skill described in [[30-Compliance-Dashboards-and-Reporting]].

Finally, rename the output file to include the report date. Confirm that a later run does not overwrite it. Explain why preserving old reports matters when management decisions are reviewed months later.

### Final reflection

Write two sentences about what the report does not do. It does not decide priority. It does not issue an opinion. It presents defined numbers from one source of truth. The manager adds the judgment. That division of labor is why the report includes definitions and a narrative box. A report without either is a collection of numbers that readers will interpret for themselves.

### Optional extension

Add a `severity` field to each fictional finding and print a count by severity beside the overdue count. Confirm that the report states the definition of each severity label. A label without a definition is a source of argument, not a source of information.

### Final note

Keep the three input files with the generated report so a reader can reproduce the numbers.

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
