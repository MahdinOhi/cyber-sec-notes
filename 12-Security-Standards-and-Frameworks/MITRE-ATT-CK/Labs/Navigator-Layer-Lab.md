---
title: "Navigator Layer Lab"
module: Security Standards and Frameworks
category: MITRE ATT&CK
difficulty: Beginner
tags:
  - mitre-attack
  - lab
  - navigator
  - coverage
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://attack.mitre.org/
  - https://github.com/mitre-attack/attack-navigator
---
# Navigator Layer Lab

> [!info]+ Key idea
>
> A Navigator layer is a view of your evidence rules. Generate it from data, write comments that explain each color, and never read a green cell as proof of security.

## Lab Title

Navigator Layer Lab

The title names the outcome, not the tool. A reader should be able to predict from the title what artifact the lab produces. In this lab the artifact is a valid Navigator layer generated from a synthetic coverage inventory. Keep that artifact in view while you work; an exercise that produces no reviewable output teaches little. Write the artifact name at the top of your notes before you begin.

## Objective

Build a valid ATT&CK Navigator layer from a synthetic coverage inventory. Define a color scheme, generate the layer JSON with Python, validate the identifiers against the official v20.1 catalog, and interpret the result in a peer review. The lab shows that a layer is an annotation of analysis, not a security result.

Objectives are written as verbs so that completion is observable. After the lab you should be able to demonstrate a valid Navigator layer generated from a synthetic coverage inventory without prompting. If you cannot explain a step to a colleague, treat that step as unfinished. Record your explanation in `run_notes.txt` before you move on. A clear objective also defines what the lab does not attempt: it does not certify an environment and it does not replace a real incident review.

## Difficulty

Beginner to intermediate. No prior scripting experience is needed to understand the layer format. The Python step is short and fully explained.

Difficulty is a planning aid. If Navigator layer generation and interpretation is new to you, read the linked notes first and allow extra time. If you are experienced, use the review questions to test depth rather than speed. The lab does not measure how quickly you finish. It measures whether another person can review your result and follow the reasoning behind each field.

## Estimated Duration

60 to 90 minutes. Allow 20 minutes for the format, 25 minutes for generation, 20 minutes for validation, and 15 minutes for review and cleanup.

Time estimates assume a quiet lab and one participant. A peer review adds time but improves quality. If you work in a group, assign roles: one operator, one recorder, and one reviewer. Rotate the roles so that every person practices the reasoning rather than only the commands. Record the actual time you spent and note which step took longest; that is usually where the concept needs more study.

## Required Knowledge

Read [[08-ATT-CK-Matrices-and-Structure]], [[31-Detection-Coverage-and-Gaps]], and [[32-ATT-CK-Navigator-Usage]]. Know that a technique identifier is verified against the official catalog and that a layer colors cells according to rules you define.

The linked notes are prerequisites because the lab assumes their vocabulary. If a term such as data component, mutable element, or confidence is unclear, pause and read the note again. Navigator layer generation and interpretation depends on precise language. A vague term produces a vague result, and a vague result cannot be reviewed. Write down any term you had to look up so that a later reader knows where the difficulty lay.

## Prerequisites

Python 3.9 or later, a text editor, and a lab browser session for ATT&CK Navigator. Create a folder named `attack-navigator-lab`. Place a copy of the official Enterprise v20.1 STIX bundle in that folder if you want to run the identifier validation step. Use a normal user account and synthetic data only.

Prerequisites exist to keep the lab isolated. A lab folder, a normal user account, and synthetic inputs are enough. Do not extend the exercise to a production system to make the result feel more realistic. The most useful result is a reproducible artifact, not a live finding. If a prerequisite is missing, stop and fix the lab environment instead of improvising with production data.

## Environment Setup

Create `coverage_inventory.json` with six synthetic entries. Each entry names a technique identifier, a platform, a state, and a comment. The states are `tested`, `untested`, and `gap`. Define the color scheme in `run_notes.txt` before you generate anything: green for tested, yellow for untested, red for gap. This written definition prevents a reader from assuming that green means secure.

Setup is part of the exercise. Record the exact file names, the source of any downloaded data, and the date. Those details make the result reproducible. A report that says only that data was downloaded cannot be checked later. `coverage_inventory.json`, `run_notes.txt`, and the generated `lab_layer.json` are the inputs you will refer back to during verification. Keep them unchanged after the first run so that a difference in output has a clear cause.

## Tools

Python for the generator and validator. ATT&CK Navigator in a lab browser to open the layer. A JSON validator, which can be the `json.tool` module in Python. The official STIX bundle for identifier checks. No network calls are made by the scripts; the browser step uses the public Navigator site or a local instance.

Each tool has one job. A text editor creates inputs, Python processes them, and a browser only displays a finished view. Keeping the roles separate makes errors easier to locate: a syntax error belongs to the editor stage, a logic error to the script stage, and a display error to the browser stage. Do not add a tool unless you can name the question it answers. Extra tooling in a lab usually adds setup time without adding evidence.

## Dataset or Sample Configuration

The synthetic inventory covers six verified v20.1 techniques: T1059, T1003, T1070, T1560, T1041, and T1486. Two are marked tested, two untested, and two gaps. Comments name evidence or a missing data component. For example, the T1003 entry states that sensitive process handle telemetry is missing. All host and rule names in the inventory are invented.

The dataset uses synthetic values on purpose. T1059, T1003, T1070, T1560, T1041, and T1486 are verified identifiers, while the hosts, accounts, and rules are invented. This separation lets you share the result without exposing real information. When you change the data for a second run, change only one field at a time so that you can explain the difference. A dataset that is too small will hide edge cases; a dataset that is too large will slow review. The size here is chosen for teaching, not for production measurement.

## Step-by-Step Procedure

1. Write the color scheme in `run_notes.txt` and state what each color means.
2. Create `coverage_inventory.json` with six entries. Use only verified technique identifiers.
3. Write a Python generator that reads the inventory and emits `lab_layer.json` in Navigator layer format.
4. Set the layer name, description, domain, version reference, default color, and technique entries.
5. Add a comment to every colored entry. The comment must name evidence or the gap reason.
6. Validate the JSON syntax with `python -m json.tool lab_layer.json`.
7. Validate every technique identifier against the local v20.1 bundle.
8. Open the layer in Navigator and confirm that the entries appear in the expected cells.
9. Ask a reviewer to read the layer without explanation and describe what green means. Compare with your written definition.
10. Record the review result and any changes in `run_notes.txt`.

The steps are ordered because later steps depend on earlier decisions. Skipping a written rule definition makes the report uninterpretable. Skipping peer review leaves assumptions unchallenged. Work in order and write a short note after each step that states what you decided and why. If you must leave the lab midway, note the last completed step so that you can resume without guessing which artifacts are final.

## Commands and Code

Sample `coverage_inventory.json`:

```json
{
  "catalog_version": "20.1",
  "entries": [
    {"technique_id": "T1059", "state": "tested", "comment": "Rule LAB-0007 passed a synthetic test on 2026-11-27"},
    {"technique_id": "T1003", "state": "gap", "comment": "Missing sensitive process handle telemetry"},
    {"technique_id": "T1070", "state": "untested", "comment": "Rule exists but no passing test"},
    {"technique_id": "T1560", "state": "tested", "comment": "Archive creation rule passed a synthetic test"},
    {"technique_id": "T1041", "state": "gap", "comment": "No flow record with process attribution"},
    {"technique_id": "T1486", "state": "untested", "comment": "Rule deployed but not replayed"}
  ]
}
```

Generator `build_layer.py`:

```python
import json
from pathlib import Path

COLORS = {"tested": "#8ec843", "untested": "#ffe766", "gap": "#ff6666"}
source = json.loads(Path("coverage_inventory.json").read_text(encoding="utf-8"))
entries = []
for item in source["entries"]:
    entries.append({
        "techniqueID": item["technique_id"],
        "color": COLORS[item["state"]],
        "comment": item["comment"]
    })
layer = {
    "name": "Lab coverage layer 2026-11-27",
    "versions": {"attack": "20", "navigator": "5.1.0", "layer": "4.5"},
    "domain": "enterprise-attack",
    "description": "Green tested, yellow untested, red gap. Synthetic data only.",
    "defaultColor": "#ff6666",
    "techniques": entries
}
Path("lab_layer.json").write_text(json.dumps(layer, indent=2) + "\n", encoding="utf-8")
print("wrote lab_layer.json")
```

The generator maps each state to a color and copies the comment. It writes a new file and prints a status line. The Navigator version values are illustrative; check the deployed tool before using a layer outside the lab. Run `python -m json.tool lab_layer.json` to check syntax. Mark all output NOT_TESTED until you execute it.

Code in this lab is deliberately small. Read it before running it and predict the output. Then run it and compare. A mismatch between prediction and result is a learning opportunity; investigate the inputs before changing the code. The code uses no secrets and makes no network calls. Keep a copy of the exact script you ran with the output, because a report is only reproducible when both are preserved together.

## Expected Results

You should have a valid `lab_layer.json` with six technique entries. Navigator should display two green cells, two yellow cells, and two red cells when the sample inventory is used. Each colored cell should show its comment. The validator should print a status line. If a reviewer interprets green as secure, the written color definition has failed and should be rewritten in plain language.

Expected results are a target, not a script to copy. If your result differs, check the inputs and the evidence rule first. A difference may be correct if you chose a different but defensible mapping or threshold. Record the difference and the reason instead of forcing the output to match. A result that matches perfectly is still worth questioning: confirm that the script did not simply restate the input.

## Technical Explanation

The layer is separate from the catalog. Navigator reads the layer and places each technique entry on the matrix using the catalog version. If the version does not match, a technique may appear in an unexpected place or not at all. The comment field carries the reasoning. A layer with colors but no comments is a picture; a layer with comments is a review artifact.

Explanation connects the artifact back to the model. Navigator layer generation and interpretation is useful only when the reasoning behind each field is visible. Name the data component or the evidence rule that supports each claim. A reader who can follow that chain can review the work. A reader who cannot will trust a color or a number without understanding it. That is the same failure mode seen in real coverage reports, which is why the habit matters here.

## Verification

Verify the layer in four ways. Check JSON syntax with the validator. Check that every technique identifier exists in the official bundle. Open the layer and count the colored cells. Ask a peer to explain the meaning of one cell using only the comment. If any check fails, correct the inventory or the generator and rebuild the layer rather than editing the output by hand.

Verification is different from repetition. Running the same script twice proves determinism, not correctness. Correctness needs an independent check: inspect a raw record, ask a colleague, or compare with an official source. Keep the verification notes with the artifact so that a later reviewer can see what was checked. State explicitly which checks passed and which were not performed; silence about an unchecked item is easy to misread as success.

## Troubleshooting

A parse error usually means a trailing comma in the inventory or a missing quote. A cell that does not appear may use an identifier that is revoked or belong to a different domain. An unexpected color means the state value does not match a key in the color map. If Navigator rejects the file, compare the version fields with the documentation of the Navigator instance you are using.

Troubleshoot from the input forward. Check the file name, then the file format, then the field names, then the logic. Changing the logic first hides input errors. Write down each attempted fix and its result. That record prevents repeated attempts and helps a colleague who inherits the lab. If a fix requires changing an official identifier or a rule definition, stop and review the assumption instead of applying a quick patch.

## Security Considerations

Use synthetic comments and invented rule names. Do not paste real host names, accounts, or customer data into a hosted Navigator instance. A layer may be shared widely, so treat it as a public artifact. The generator reads and writes local files only and needs no credentials.

Even a lab has boundaries. Synthetic data keeps the exercise safe, but the habits matter: use a normal account, avoid real secrets, and do not paste internal information into a hosted tool. These habits transfer to real work, where the same shortcuts cause real incidents. If you would not put a value in a public shared document, do not put it into a lab artifact that you may later share.

## Cleanup

Close the Navigator tab. Keep the inventory, generator, and layer together in the lab folder so that the result is reproducible. Delete any local copies of the layer that were pasted into a browser text box. If the generator was run in a shared folder, remove it to avoid confusion with other labs.

Cleanup is a control, not housekeeping. Leaving a script pointed at the wrong directory or a view containing real names creates a future error. Remove temporary artifacts, keep the reproducible set, and record where the final files live. A colleague should be able to rerun the lab from your notes. Delete any output you created only to test a failure case, because a failing artifact can be mistaken for a real result.

## Review Questions

1. Why must the color scheme be written down?
2. What does a red cell tell a reader that a green cell does not?
3. How does a version mismatch affect a layer?
4. Why should a layer be generated from data instead of colored by hand?
5. Does a green cell prove that the environment is secure? Explain.

Use the questions aloud. Answering in a sentence reveals gaps that silent agreement hides. If an answer depends on a term you cannot define, return to the linked note. The purpose is not a perfect score. It is a clear statement of what you can and cannot claim from the lab. Write your shortest answer for each question at the end of `run_notes.txt` and compare it with the expected result section.

## References

- [MITRE ATT&CK Navigator Repository](https://github.com/mitre-attack/attack-navigator) — official tool source. Accessed 2026-11-27.
- [MITRE ATT&CK Matrices](https://attack.mitre.org/matrices/enterprise/) — official matrix layout. Accessed 2026-11-27.
- [MITRE ATT&CK Version History](https://attack.mitre.org/resources/versions/) — v20.1 release date. Accessed 2026-11-27.
- [MITRE ATT&CK STIX Data](https://github.com/mitre-attack/attack-stix-data) — official identifiers. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — official catalog. Accessed 2026-11-27.
- [OASIS STIX 2.1](https://docs.oasis-open.org/cti/stix/v2.1/cs01/stix-v2.1-cs01.html) — related data model. Accessed 2026-11-27.

References are the source of truth for identifiers and versions. The links above are official MITRE or standards sources and were accessed on 2026-11-27. When you quote a number from the lab, name the version and the source. An unattributed number will be wrong sooner or later. If a linked page has moved, search the official site for the current page rather than citing a copy hosted elsewhere.
