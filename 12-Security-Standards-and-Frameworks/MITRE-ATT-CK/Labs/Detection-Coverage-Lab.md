---
title: "Detection Coverage Lab"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Advanced
tags:
  - mitre-attack
  - lab
  - coverage
  - gaps
  - reporting
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://attack.mitre.org/detectionstrategies/
---
# Detection Coverage Lab

> [!info]+ Key idea
>
> Coverage has layers: mapped, implemented, tested, and actionable. A report that separates them shows where the work is needed and avoids claiming that a percentage proves security.

## Lab Title

Detection Coverage Lab

The title names the outcome, not the tool. A reader should be able to predict from the title what artifact the lab produces. In this lab the artifact is a layered coverage report with a gap register and a written limitation statement. Keep that artifact in view while you work; an exercise that produces no reviewable output teaches little. Write the artifact name at the top of your notes before you begin.

## Objective

Build a layered coverage report from a synthetic rule inventory and test results. Report four states: mapped, implemented, tested, and actionable. Identify gap types, assign owners, and produce a short report that states version, scope, evidence rules, and limitations. Finish by explaining why the report does not prove that the environment is secure.

Objectives are written as verbs so that completion is observable. After the lab you should be able to demonstrate a layered coverage report with a gap register and a written limitation statement without prompting. If you cannot explain a step to a colleague, treat that step as unfinished. Record your explanation in `run_notes.txt` before you move on. A clear objective also defines what the lab does not attempt: it does not certify an environment and it does not replace a real incident review.

## Difficulty

Advanced. The reader should understand detection engineering, rule metadata, and the difference between a rule and a tested rule. Read [[25-ATT-CK-Detection-Engineering]], [[31-Detection-Coverage-and-Gaps]], and [[35-Coverage-Report-Generation]] first.

Difficulty is a planning aid. If layered coverage measurement and gap classification is new to you, read the linked notes first and allow extra time. If you are experienced, use the review questions to test depth rather than speed. The lab does not measure how quickly you finish. It measures whether another person can review your result and follow the reasoning behind each field.

## Estimated Duration

120 to 150 minutes. Allow 25 minutes for setup, 40 minutes for the script, 30 minutes for analysis and gap classification, 20 minutes for the report, and 15 minutes for review and cleanup.

Time estimates assume a quiet lab and one participant. A peer review adds time but improves quality. If you work in a group, assign roles: one operator, one recorder, and one reviewer. Rotate the roles so that every person practices the reasoning rather than only the commands. Record the actual time you spent and note which step took longest; that is usually where the concept needs more study.

## Required Knowledge

Know that a technique tag on a rule is a claim, not evidence. Know that a synthetic test with a named rule version is stronger evidence. Know the four gap types: telemetry, logic, tuning, and response. Understand that an organizational coverage metric is a defined choice, not an official MITRE measure.

The linked notes are prerequisites because the lab assumes their vocabulary. If a term such as data component, mutable element, or confidence is unclear, pause and read the note again. layered coverage measurement and gap classification depends on precise language. A vague term produces a vague result, and a vague result cannot be reviewed. Write down any term you had to look up so that a later reader knows where the difficulty lay.

## Prerequisites

Python 3.9 or later, a text editor, and a lab folder named `attack-coverage-lab`. A copy of the official Enterprise v20.1 STIX bundle is optional for identifier validation. Use synthetic rule names and invented host names. Do not connect the lab to a production rule repository or SIEM.

Prerequisites exist to keep the lab isolated. A lab folder, a normal user account, and synthetic inputs are enough. Do not extend the exercise to a production system to make the result feel more realistic. The most useful result is a reproducible artifact, not a live finding. If a prerequisite is missing, stop and fix the lab environment instead of improvising with production data.

## Environment Setup

Create the lab folder with two CSV files. `rules.csv` has columns `technique_id`, `platform`, `implemented`, and `playbook`. `tests.csv` has columns `technique_id`, `passed`, and `rule_version`. Write a text file named `evidence_rule.txt` that states: a technique is tested only when a passing test names the current rule version. This rule is the policy that the script will apply.

Setup is part of the exercise. Record the exact file names, the source of any downloaded data, and the date. Those details make the result reproducible. A report that says only that data was downloaded cannot be checked later. `rules.csv`, `tests.csv`, `evidence_rule.txt`, and the generated `coverage_report.csv` are the inputs you will refer back to during verification. Keep them unchanged after the first run so that a difference in output has a clear cause.

## Tools

Python standard library modules `csv` and `pathlib`. A text editor. Optional: ATT&CK Navigator to view a layer produced from the report. Optional: the official STIX bundle to validate identifiers. No network calls are needed by the script.

Each tool has one job. A text editor creates inputs, Python processes them, and a browser only displays a finished view. Keeping the roles separate makes errors easier to locate: a syntax error belongs to the editor stage, a logic error to the script stage, and a display error to the browser stage. Do not add a tool unless you can name the question it answers. Extra tooling in a lab usually adds setup time without adding evidence.

## Dataset or Sample Configuration

The synthetic inventory contains eight rules across three verified v20.1 techniques: T1059, T1003, and T1486. Some rules are implemented, some have passing tests, and one test names an older rule version. Playbook values are yes or no. At least one technique lacks telemetry because a required field is not collected. All names are invented and no secrets are present.

The dataset uses synthetic values on purpose. T1059, T1003, and T1486 are verified identifiers, while the hosts, accounts, and rules are invented. This separation lets you share the result without exposing real information. When you change the data for a second run, change only one field at a time so that you can explain the difference. A dataset that is too small will hide edge cases; a dataset that is too large will slow review. The size here is chosen for teaching, not for production measurement.

## Step-by-Step Procedure

1. Write the evidence rule in `evidence_rule.txt` before running anything.
2. Create `rules.csv` and `tests.csv` with the synthetic values described above.
3. Write a Python script that reads both files and groups records by technique identifier.
4. Compute four states. Mapped means a rule has the technique tag. Implemented means at least one rule is implemented. Tested means a passing test names the current rule version. Actionable means tested and a playbook exists.
5. Write `coverage_report.csv` with one row per technique and the four states.
6. Write a gap register entry for each false state. Name the gap type and an owner.
7. Validate each technique identifier against the official bundle if available.
8. Generate a Navigator layer from the report with colors for the four states.
9. Write a one-page report with version, scope, evidence rule, gap summary, and limitation statement.
10. Ask a reviewer whether the report supports a claim that the environment is secure. Record the answer.

The steps are ordered because later steps depend on earlier decisions. Skipping a written rule definition makes the report uninterpretable. Skipping peer review leaves assumptions unchallenged. Work in order and write a short note after each step that states what you decided and why. If you must leave the lab midway, note the last completed step so that you can resume without guessing which artifacts are final.

## Commands and Code

Sample `rules.csv`:

```csv
technique_id,platform,implemented,playbook
T1059,Windows,yes,yes
T1059,Linux,yes,no
T1003,Windows,yes,no
T1486,Windows,no,no
```

Sample `tests.csv`:

```csv
technique_id,passed,rule_version
T1059,yes,v1
T1059,yes,v2
T1003,yes,v1
```

Analysis script `build_coverage.py`:

```python
import csv
from pathlib import Path

CURRENT = "v2"

def read(name):
    with open(name, newline="", encoding="utf-8") as handle:
        return list(csv.DictReader(handle))

rules = read("rules.csv")
tests = read("tests.csv")
ids = sorted({r["technique_id"] for r in rules} | {t["technique_id"] for t in tests})
rows = []
for tid in ids:
    mapped = any(r["technique_id"] == tid for r in rules)
    implemented = any(r["technique_id"] == tid and r["implemented"] == "yes" for r in rules)
    tested = any(t["technique_id"] == tid and t["passed"] == "yes"
                 and t["rule_version"] == CURRENT for t in tests)
    playbook = any(r["technique_id"] == tid and r["playbook"] == "yes"
                   and implemented for r in rules)
    actionable = tested and playbook
    rows.append([tid, mapped, implemented, tested, actionable])

with open("coverage_report.csv", "w", newline="", encoding="utf-8") as out:
    writer = csv.writer(out)
    writer.writerow(["technique_id", "mapped", "implemented", "tested", "actionable"])
    writer.writerows(rows)

for row in rows:
    print(*row)
```

The script applies the evidence rule through the `CURRENT` value. A passing test for an older rule version does not count as tested. The report has one row per technique. Mark the output NOT_TESTED until you run it.

Code in this lab is deliberately small. Read it before running it and predict the output. Then run it and compare. A mismatch between prediction and result is a learning opportunity; investigate the inputs before changing the code. The code uses no secrets and makes no network calls. Keep a copy of the exact script you ran with the output, because a report is only reproducible when both are preserved together.

## Expected Results

The report should show that T1059 is mapped, implemented, tested, and actionable because it has a current passing test and a playbook. T1003 should be mapped and implemented but not tested because its passing test names the older version. T1486 should be mapped only. These exact states depend on the synthetic files you created. The important result is that four columns tell a different story than a single percentage.

Expected results are a target, not a script to copy. If your result differs, check the inputs and the evidence rule first. A difference may be correct if you chose a different but defensible mapping or threshold. Record the difference and the reason instead of forcing the output to match. A result that matches perfectly is still worth questioning: confirm that the script did not simply restate the input.

## Technical Explanation

Layered reporting separates claims. Mapping shows that someone thought about a technique. Implementation shows that a rule exists. Testing shows that the rule fired on synthetic data. Actionable shows that an analyst has a playbook. A gap at any layer has a different owner: detection engineers fix logic, platform teams fix telemetry, and incident response teams fix playbooks. Mixing the layers hides responsibility.

Explanation connects the artifact back to the model. layered coverage measurement and gap classification is useful only when the reasoning behind each field is visible. Name the data component or the evidence rule that supports each claim. A reader who can follow that chain can review the work. A reader who cannot will trust a color or a number without understanding it. That is the same failure mode seen in real coverage reports, which is why the habit matters here.

## Verification

Verify the result in four ways. Check that every technique identifier is verified in the official catalog. Confirm that the older T1003 test is not counted as tested. Confirm that the report has no duplicate rows. Ask a peer to classify one false state into a gap type and check that the classification matches the evidence. Record the checks in `run_notes.txt`.

Verification is different from repetition. Running the same script twice proves determinism, not correctness. Correctness needs an independent check: inspect a raw record, ask a colleague, or compare with an official source. Keep the verification notes with the artifact so that a later reviewer can see what was checked. State explicitly which checks passed and which were not performed; silence about an unchecked item is easy to misread as success.

## Troubleshooting

A csv.KeyError means a column header is wrong. An empty report means both input files are empty or use different identifiers. Missing whitespace in a field value can cause comparisons to fail; strip values if needed. If all techniques appear actionable, check that the `CURRENT` value matches the test data. Do not change the evidence rule to make the report look better.

Troubleshoot from the input forward. Check the file name, then the file format, then the field names, then the logic. Changing the logic first hides input errors. Write down each attempted fix and its result. That record prevents repeated attempts and helps a colleague who inherits the lab. If a fix requires changing an official identifier or a rule definition, stop and review the assumption instead of applying a quick patch.

## Security Considerations

All inputs are synthetic. Do not place real rule names, host names, or account data in the lab files. The report is a teaching artifact and may be shared, so keep it free of internal detail. The script reads and writes local CSV only and needs no credentials.

Even a lab has boundaries. Synthetic data keeps the exercise safe, but the habits matter: use a normal account, avoid real secrets, and do not paste internal information into a hosted tool. These habits transfer to real work, where the same shortcuts cause real incidents. If you would not put a value in a public shared document, do not put it into a lab artifact that you may later share.

## Cleanup

Keep the report, inputs, and scripts together as a study artifact. Close the browser if you opened Navigator. Remove any temporary copies of the CSV files from shared folders. If you downloaded the bundle for validation, keep it read-only. Delete any generated layer that contains real names by mistake.

Cleanup is a control, not housekeeping. Leaving a script pointed at the wrong directory or a view containing real names creates a future error. Remove temporary artifacts, keep the reproducible set, and record where the final files live. A colleague should be able to rerun the lab from your notes. Delete any output you created only to test a failure case, because a failing artifact can be mistaken for a real result.

## Review Questions

1. Why is a rule tag weaker evidence than a passing test?
2. Which gap type applies to a missing data component?
3. Why should a test record name the rule version?
4. What is the difference between tested and actionable?
5. What claim does this report support, and what claim does it not support?

Use the questions aloud. Answering in a sentence reveals gaps that silent agreement hides. If an answer depends on a term you cannot define, return to the linked note. The purpose is not a perfect score. It is a clear statement of what you can and cannot claim from the lab. Write your shortest answer for each question at the end of `run_notes.txt` and compare it with the expected result section.

## References

- [MITRE ATT&CK](https://attack.mitre.org/) — official catalog. Accessed 2026-11-27.
- [MITRE ATT&CK Detection Strategies](https://attack.mitre.org/detectionstrategies/) — current detection guidance. Accessed 2026-11-27.
- [MITRE ATT&CK Enterprise Techniques](https://attack.mitre.org/techniques/enterprise/) — identifier verification. Accessed 2026-11-27.
- [MITRE ATT&CK Navigator](https://github.com/mitre-attack/attack-navigator) — layer visualization. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — v20.1 release date. Accessed 2026-11-27.
- [MITRE ATT&CK Data and Tools](https://attack.mitre.org/resources/attack-data-and-tools/) — official tooling list. Accessed 2026-11-27.
- [OASIS STIX 2.1](https://docs.oasis-open.org/cti/stix/v2.1/cs01/stix-v2.1-cs01.html) — data format reference. Accessed 2026-11-27.

References are the source of truth for identifiers and versions. The links above are official MITRE or standards sources and were accessed on 2026-11-27. When you quote a number from the lab, name the version and the source. An unattributed number will be wrong sooner or later. If a linked page has moved, search the official site for the current page rather than citing a copy hosted elsewhere.
