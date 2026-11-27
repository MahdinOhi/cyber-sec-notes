---
title: Control Inventory Lab
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Intermediate
tags:
  - security-compliance
  - lab
  - control-inventory
  - python
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/v8-1
  - https://www.nist.gov/cyberframework
---

# Control Inventory Lab

This lab builds a canonical control inventory and measures framework coverage with Python. The data describes the fictional Meridian DataWorks organization. No real organization is involved.

> [!info]+ Key idea
>
> A canonical control inventory lists each internal safeguard once and links it to external requirements. This lab loads fictional controls, counts them by theme and status, and reports which frameworks have linked requirements.

## Lab Title

Build and analyse a canonical control inventory with Python.

## Objective

After this lab, the learner can:

1. Describe a canonical control record.
2. Load control records from JSON.
3. Count controls by theme and by status.
4. Report framework coverage from mapping links.
5. Explain why one control can serve several frameworks without being equivalent to them.

## Difficulty

Intermediate. The learner needs basic Python and JSON familiarity.

## Estimated Duration

100 minutes.

## Required Knowledge

- A control is a specific safeguard.
- A canonical control is one internal statement used across frameworks.
- A mapping link points from a control to an external requirement.
- JSON is a text format for structured data.
- Review [[05-Control-Objectives-and-Baselines]] and [[32-Control-Mapping-Case-Study]] before starting.

## Prerequisites

- Python 3.8 or later.
- A text editor.
- A writable local folder.
- No network access and no credentials are needed.

## Environment Setup

```bash
mkdir -p control-lab
cd control-lab
python --version
```

Purpose: prepare an isolated folder and confirm Python. Prerequisites: shell and Python. Dependencies: none. Expected output: a Python version string. Error handling: use `python3` if `python` is not found. Security considerations: local fictional data only. Limitations: no virtual environment is needed because there are no third-party packages. Testing method: the version command must succeed.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3.8+ | Run the analysis | Official installer or package manager |
| Text editor | Create JSON and Python files | Any local editor |
| Terminal | Run commands | Built into the operating system |

## Dataset or Sample Configuration

Create `controls.json` with the following fictional data. Each object is one canonical control at Meridian DataWorks.

```json
{
  "controls": [
    {"id": "C-ACC-04", "title": "Leaver access removed in five days", "theme": "Identity", "status": "Implemented", "frameworks": ["CIS", "CSF", "SOC2", "ISO"]},
    {"id": "C-LOG-02", "title": "Security events retained and reviewable", "theme": "Logging", "status": "Implemented", "frameworks": ["CIS", "CSF", "SOC2", "PCI"]},
    {"id": "C-DAT-03", "title": "Data encrypted at rest", "theme": "Data", "status": "Implemented", "frameworks": ["CSF", "ISO", "PCI"]},
    {"id": "C-CHG-02", "title": "Changes approved before deployment", "theme": "Configuration", "status": "Partial", "frameworks": ["CIS", "CSF", "SOC2", "ISO", "PCI"]},
    {"id": "C-VEN-01", "title": "Vendors reviewed annually", "theme": "Vendors", "status": "Partial", "frameworks": ["CIS", "CSF", "ISO", "SOC2"]},
    {"id": "C-BCP-01", "title": "Backup restore tested quarterly", "theme": "Continuity", "status": "Implemented", "frameworks": ["CIS", "CSF", "ISO", "SOC2"]},
    {"id": "C-MFA-01", "title": "Administrators use MFA", "theme": "Identity", "status": "Implemented", "frameworks": ["CIS", "CSF", "SOC2", "PCI"]},
    {"id": "C-VM-01", "title": "Critical patches applied in 14 days", "theme": "Configuration", "status": "Not implemented", "frameworks": ["CIS", "CSF", "PCI"]}
  ]
}
```

Fictional data only. Framework names are short labels. Exact requirement identifiers are not shown because this lab is about inventory structure, not mapping detail.

## Step-by-Step Procedure

1. Create `control-lab` and change into it.
2. Create `controls.json` with the fictional records above.
3. Create `inventory_report.py` from the next section.
4. Run `python inventory_report.py`.
5. Count how many controls are in each theme.
6. Count how many controls are implemented.
7. Find frameworks with links to every control and frameworks with fewer links.
8. Change one `status` value and rerun the script.
9. Confirm the status counts change.
10. Restore the original file.

## Commands and Code

Create `inventory_report.py`.

```python
# inventory_report.py
# Fictional data. NOT_TESTED unless executed locally.
import json
from collections import Counter


def load(path):
    with open(path, encoding="utf-8") as handle:
        return json.load(handle)["controls"]


def theme_counts(controls):
    return Counter(item["theme"] for item in controls)


def status_counts(controls):
    return Counter(item["status"] for item in controls)


def framework_counts(controls):
    counts = Counter()
    for item in controls:
        for framework in item["frameworks"]:
            counts[framework] += 1
    return counts


def report(controls):
    print("Total controls:", len(controls))
    print("By theme:")
    for key, value in sorted(theme_counts(controls).items()):
        print(f"  {key}: {value}")
    print("By status:")
    for key, value in sorted(status_counts(controls).items()):
        print(f"  {key}: {value}")
    print("Framework links:")
    for key, value in sorted(framework_counts(controls).items()):
        print(f"  {key}: {value}")


if __name__ == "__main__":
    report(load("controls.json"))
```

Purpose: load a canonical inventory and compute three summaries. Prerequisites: Python 3.8 or later and `controls.json`. Dependencies: none. Installation: install Python from the official source. No secrets are used.

Run it:

```bash
python inventory_report.py
```

Error handling: invalid JSON raises `JSONDecodeError`. A missing file raises `FileNotFoundError`. A missing key raises `KeyError`. A production version should validate the schema before use. Security considerations: a real control inventory can reveal weak areas. Restrict access. Limitations: the script counts links, not control quality. Testing method: change `C-VM-01` status to `Implemented` and confirm the status counts change. Validation status: NOT_TESTED.

## Expected Results

With the fictional file:

- Total controls: 8.
- By theme: Configuration 2, Continuity 1, Data 1, Identity 2, Logging 1, Vendors 1.
- By status: Implemented 5, Partial 2, Not implemented 1.
- Framework links: CIS 7, CSF 8, SOC2 6, ISO 5, PCI 5.

These values are illustrative and were not produced by execution. The counts show that all controls link to CSF, while ISO has five links. That is a property of the fictional data, not a statement about the real frameworks.

## Technical Explanation

A canonical inventory solves duplication. Without it, the same safeguard appears once for CIS, once for ISO, and once for SOC 2. Each copy drifts. With one record, an update happens once and all links inherit the change.

The `frameworks` list is a navigation aid. It does not say that the requirement in each framework is identical. It says that this internal control is relevant to each one. Relationship labels and scope notes live in the mapping records described in [[35-Mapping-Principles-and-Limitations]].

Counting by theme finds balance. If one theme has many controls and another has none, the program may be skewed. Counting by status finds work. Counting framework links finds coverage. A framework with few links may be poorly mapped or genuinely out of scope. The counts cannot tell which. A human must decide.

Sorting the output makes it repeatable. A report that changes order between runs is hard to compare. `sorted()` on dictionary items gives stable alphabetical order.

### Extended technical notes on inventory design

A control inventory becomes stale when it is treated as a list. It stays useful when treated as a record of decisions. Each field answers a question that someone will ask later.

- Why does this control exist? The title and theme answer that.
- Who answers for it? The owner field.
- How do we know it works? The test method and evidence requirement.
- Which obligations does it serve? The framework links.
- Is it still in operation? The status field.

Meridian's first inventory had no owner field. During the first audit, three controls could not be tested because nobody knew who operated them. The owner field was added and every record was reassigned. That single change had more effect than any script.

### Status vocabulary

Status values must be mutually exclusive. Meridian uses four: Implemented, Partial, Not implemented, and Retired. Retired means the control is no longer used and the reason is recorded. A retired control must not be silently deleted. An auditor may ask what replaced it.

Avoid status names such as "mostly done" or "in progress." They describe work, not control operation. A control either operates for the full population or it does not. Partial operation needs a scope note listing the uncovered part.

### Extending the script with validation

The function below validates fictional records before analysis. It uses the standard library.

```python
# validate_controls.py
# Fictional data. NOT_TESTED unless executed locally.
ALLOWED = {"Implemented", "Partial", "Not implemented", "Retired"}


def validate(rows):
    issues = []
    for row in rows:
        identifier = row.get("id", "NO_ID")
        if row.get("status") not in ALLOWED:
            issues.append(f"{identifier}: invalid status")
        if not row.get("owner"):
            issues.append(f"{identifier}: missing owner")
        if not row.get("frameworks"):
            issues.append(f"{identifier}: no framework links")
    return issues


if __name__ == "__main__":
    rows = [
        {"id": "C-01", "status": "Implemented", "owner": "Leah Chen",
         "frameworks": ["CIS"]},
        {"id": "C-02", "status": "Mostly done", "owner": "",
         "frameworks": []},
    ]
    print(validate(rows))
```

Purpose: stop invalid records from entering the report. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. Expected output format: a list of issues. With the values above, C-02 produces three issues. This output is illustrative and was not produced by execution. Error handling: missing keys are handled by `get`. Security considerations: internal fictional data only. Limitations: the script cannot judge whether an owner is qualified. Testing method: change C-02 status to `Partial` and confirm one fewer issue. Validation status: NOT_TESTED.

### Linking inventory to evidence

An inventory record should name the evidence requirement. In the fictional data, that field is implicit in the title. A mature inventory stores an evidence identifier or a pattern. When a control passes its test, the evidence record links back to the control. That creates a two-way trail.

Meridian's Compass tool (fictional) uses the control identifier as the join key. The control inventory, the evidence register, the finding tracker, and the risk register all use the same identifier. A reader can follow one identifier through four documents. That is the practical value of a canonical catalog.

### Coverage interpretation

A framework link count is not a compliance score. Eight controls linked to CSF does not mean the organization meets every CSF outcome. It means eight internal controls were tagged as relevant. The real coverage question needs the mapping records described in [[32-Control-Mapping-Case-Study]].

Similarly, a control with five framework links may serve five obligations poorly. The link says relevant, not sufficient. Keep the word "link" in reports. Do not replace it with "covers."

### Maintenance exercises

1. Add a new fictional control with a valid schema and confirm the counts change.
2. Retire a control and confirm it still appears if the script counts all statuses.
3. Remove an owner and confirm the validation script reports it.
4. Add a framework link and confirm the framework count rises.
5. Change a theme name to a different case and observe the split in counts.

Each exercise shows a way an inventory can drift. Regular validation catches all five.

## Verification

1. Confirm the script runs without error.
2. Confirm the total is 8.
3. Manually count the `Identity` theme entries: `C-ACC-04` and `C-MFA-01`, so 2.
4. Confirm the script prints 2 for Identity.
5. Manually count `CSF` links in the JSON: all eight controls list CSF.
6. Confirm the script prints 8 for CSF.
7. Change one status and confirm the count moves by one.
8. Restore the original file.

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `JSONDecodeError` | Trailing comma or missing brace | Validate the JSON in an editor |
| `FileNotFoundError` | Wrong working folder | Run from the folder with `controls.json` |
| `KeyError: 'controls'` | Wrong top-level key | Check that the file starts with `{"controls": ...}` |
| `KeyError: 'theme'` | A record is missing a field | Add the missing field to all records |
| Counts look low | Records share a theme name with different case | Use consistent capitalization |

## Security Considerations

The lab uses fictional data only. No personal data or secrets are present. In a real inventory:

- Limit who can edit control records.
- Keep a change history.
- Do not expose unimplemented controls to customers.
- Store mapping details separately if contracts restrict sharing.
- Review access when staff change roles.

Do not use a production GRC export in a learning lab.

## Cleanup

1. Delete `control-lab` if it is no longer needed, or keep it for review.
2. Confirm no files were written outside the folder.
3. Restore any edited JSON values.
4. No system configuration changed.

## Review Questions

1. What problem does a canonical inventory solve?
2. Why is a framework link not an equivalence claim?
3. What does counting by theme reveal?
4. What does a low framework link count mean, and why can the script not explain it?
5. Why is stable sort order useful in a report?
6. Why should a real inventory have a change history?
7. How would the script change if a control linked to the same framework twice?
8. Where do relationship labels and scope notes live in this design?

### Further practice

Add three fictional controls to the inventory. The first should be implemented and link to four frameworks. The second should be partial and link to one framework. The third should be retired and link to none. Rerun the script and explain what each addition does to the counts.

Then write one paragraph answering this question: if a control is retired, should its framework links be deleted? The correct answer is that the links stay in the change history so that an auditor can understand what changed. This exercise connects the inventory to the mapping discipline in [[35-Mapping-Principles-and-Limitations]].

Finally, sort the output by status rather than by theme. A count by status tells a different story from a count by theme. A program with many partial controls in one theme may need a focused owner, while a program with many partial controls across themes may need a process fix.

### Final reflection

Write two sentences about what the inventory does not prove. It does not prove that a control operates. It does not prove that a framework link is an equivalence claim. The inventory is a map of intent and ownership. Testing and evidence supply the proof. A team that confuses the map for the territory will fail an audit. See [[26-Audit-Evidence-Quality]] for the evidence side.

### Optional extension

Add an `evidence_id` field to each fictional control and update the report to count controls with evidence links. Compare that number with the implemented count. A gap between the two means a control is claimed as implemented without a stated evidence requirement. That is a common inventory defect and a useful thing to find before an audit.

### Final note

A count is a question, not an answer. Ask why a theme or a framework has an unusual count before changing the inventory to make the number look better. That discipline matters more than the script.

### Reminder

All inventory records in this lab are fictional. Replace them with your own authorized, synthetic records for further practice.

### Last line

The script reports counts. The analyst supplies the meaning.

### Closing reminder

Keep the owner field filled and the framework versions recorded. A clean inventory is a maintenance habit, not a one-time deliverable.

## References

- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
