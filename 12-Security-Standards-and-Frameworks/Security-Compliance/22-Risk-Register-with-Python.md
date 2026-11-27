---
title: Risk Register with Python
module: Security Standards and Frameworks
category: Security Compliance
difficulty: intermediate
tags:
  - risk-register
  - python
  - automation
  - risk
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - NIST SP 800-30 Rev. 1
  - NIST SP 800-39
  - NIST Cybersecurity Framework 2.0
---

# Risk Register with Python

> [!info]+ Key idea
>
> A risk register is a living record of risks, owners, scores, treatments, and reviews. Python can validate it, apply the organization's approved scoring method, and produce reports, but it cannot decide what the organization considers acceptable.

## What a risk register does

A risk register is the central record for the risk lifecycle described in [[21-Security-Risk-Assessment]]. It turns assessment results into tracked items with an owner, a status, a treatment, and a review date. A register that is only a list of scores is incomplete; the value comes from the fields that drive action.

The register serves four uses. It shows leadership the current exposure. It assigns work to owners. It records decisions such as acceptance and exceptions. It provides evidence that risk management is operating. Each use needs different views of the same data, which is why a machine-readable register is useful.

This note uses Python and the standard library so the examples run without installation. The data is fictional. The scoring method in the examples is illustrative: the organization's approved methodology always governs. [[23-Risk-Matrix-and-Scoring]] explains that scoring is a local decision.

> [!important]+ The script applies policy, it does not make policy
>
> Every threshold, weight, and band in a script must come from the approved method and be versioned with it. Do not treat a value in a teaching example as a requirement.

## Required fields

A useful risk record has a stable ID, a full statement, an objective, an owner, a deputy, likelihood and impact ratings with a basis, a current band, an inherent band, a residual band, a treatment decision, linked control IDs, linked obligation IDs, a status, a review date, and an acceptance record where applicable.

Keeping inherent and residual values separate is essential. Inherent risk is the exposure before controls; residual risk is what remains after controls. [[24-Inherent-and-Residual-Risk]] explains the difference. A register that stores only one score cannot show whether a treatment worked.

The basis for each rating should name evidence or expert judgment. A score with no basis cannot be challenged constructively. Store the basis as text with a date and a source reference.

## A register in JSON

The example below shows two fictional records. No real organization or data is represented.

```json
[
  {
    "id": "R-001",
    "statement": "A storage failure could stop the order service because it depends on one cluster",
    "objective": "Order processing availability",
    "owner": "platform-owner",
    "deputy": "platform-ops-lead",
    "likelihood": "medium",
    "impact": "high",
    "basis": "BIA FUNC-003 and 2026 outage record",
    "method_version": "RM-2.1",
    "inherent_band": "high",
    "residual_band": "medium",
    "treatment": "Add second storage target and test failover",
    "controls": ["CTL-031", "CTL-044"],
    "obligations": ["OBL-014"],
    "status": "treatment-in-progress",
    "review_due": "2027-02-15"
  },
  {
    "id": "R-002",
    "statement": "A reused administrator password could allow unauthorized access to customer records",
    "objective": "Customer data confidentiality",
    "owner": "identity-manager",
    "deputy": "identity-ops-lead",
    "likelihood": "low",
    "impact": "high",
    "basis": "Access review 2026-10 and control test result",
    "method_version": "RM-2.1",
    "inherent_band": "high",
    "residual_band": "low",
    "treatment": "Enforce second factor on administrative portal",
    "controls": ["CTL-021"],
    "obligations": [],
    "status": "monitoring",
    "review_due": "2027-05-15"
  }
]
```

Each record links to controls and obligations by ID. Those identifiers must resolve to the control library and the obligation register. A broken link is a data quality problem that a script can find.

The three scripts in this note form a small pipeline. The diagram shows how one register feeds each step and how the results reach decision makers.

```mermaid
flowchart TD
  R["Risk register with method version"] --> V["Validate fields and references"]
  V --> B["Apply the approved band mapping"]
  B --> S["Summarize counts and gaps"]
  S --> C["Steering committee decision"]
  C --> U["Update owners and treatments"]
  U --> R
```

Validation must come before scoring, and scoring before reporting. A report built from unvalidated data may look correct while hiding a broken reference or a stale review date. The loop back to the register is where decisions change owners and treatments. [[21-Security-Risk-Assessment]] describes the human process that supplies the inputs.

## Validating the register

The first script checks completeness and reference integrity. It uses only the standard library and a date of 2026-11-27 for illustration.

```python
# Purpose: validate fictional risk register records.
# Prerequisites: Python 3.9+ with standard library only.
# Dependencies: none. Input file is a JSON array of risk records.
# Validation status: NOT_TESTED (illustrative, not executed here).
import json
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
REQUIRED = (
    "id", "statement", "owner", "deputy", "likelihood", "impact",
    "basis", "method_version", "inherent_band", "residual_band",
    "treatment", "status", "review_due",
)

def load(path):
    # Read the UTF-8 JSON array of risk records.
    return json.loads(Path(path).read_text(encoding="utf-8"))

def validate(records, known_controls, known_obligations):
    problems = []
    for risk in records:
        ident = risk.get("id", "<missing id>")
        for field in REQUIRED:
            if not risk.get(field):
                problems.append(f"{ident}: missing {field}")
        for cid in risk.get("controls", []):
            if cid not in known_controls:
                problems.append(f"{ident}: unknown control {cid}")
        for oid in risk.get("obligations", []):
            if oid not in known_obligations:
                problems.append(f"{ident}: unknown obligation {oid}")
        due = risk.get("review_due")
        if due and date.fromisoformat(due) < TODAY:
            problems.append(f"{ident}: review date is past due")
    return problems

if __name__ == "__main__":
    risks = load("risks.json")
    controls = {"CTL-021", "CTL-031", "CTL-044"}
    obligations = {"OBL-014"}
    for line in validate(risks, controls, obligations):
        print(line)
```

Purpose: catch records that cannot be governed. Prerequisites and dependencies are stated above; no installation is needed. Execution: save the JSON array as `risks.json` and run `python validate_risks.py`. Expected output is one line per problem and nothing when the register is clean. Error handling is deliberately simple: a bad date raises a Python exception so the data error is visible. Security considerations: a risk register is sensitive, so restrict file permissions and avoid printing full statements in shared logs. Testing method: remove the owner from one record and add an unknown control ID, then confirm two problem lines. Limitation: the script checks structure, not truth. An owner name can be present but wrong.

## Applying the approved scoring method

The second script applies a local band mapping. The mapping is illustrative; replace it with the organization's approved method and record the version.

```python
# Purpose: apply a locally approved band mapping to fictional risks.
# Prerequisites: Python 3.9+ with standard library only.
# Dependencies: none. Input file is a JSON array of risk records.
# Validation status: NOT_TESTED (illustrative, not executed here).
import json
from pathlib import Path

METHOD_VERSION = "RM-2.1"
BANDS = {
    ("low", "low"): "low",
    ("low", "medium"): "low",
    ("medium", "low"): "low",
    ("medium", "medium"): "medium",
    ("high", "low"): "medium",
    ("low", "high"): "medium",
    ("medium", "high"): "high",
    ("high", "medium"): "high",
    ("high", "high"): "high",
}

def apply(records):
    results = []
    for item in records:
        if item.get("method_version") != METHOD_VERSION:
            results.append((item["id"], "method-mismatch"))
            continue
        key = (item.get("likelihood"), item.get("impact"))
        results.append((item["id"], BANDS.get(key, "undefined")))
    return results

if __name__ == "__main__":
    risks = json.loads(Path("risks.json").read_text(encoding="utf-8"))
    for ident, band in apply(risks):
        print(f"{ident}: {band}")
```

Run with `python apply_bands.py` after saving `risks.json`. Expected output is one line per risk showing its band. A record using a different method version is reported as `method-mismatch` rather than silently scored, and an undefined combination is reported as `undefined`. This behavior is intentional: it prevents mixing results from different methods. Security considerations mirror the first script. Testing method: confirm all nine defined combinations and one invalid combination. Limitation: the mapping is a governance choice. The script cannot judge the likelihood or impact inputs and does not replace a risk workshop.

## Producing a leadership view

A third short script counts risks by band and lists those needing a decision. This is the report a steering committee needs.

```python
# Purpose: summarize fictional risk bands for leadership reporting.
# Prerequisites: Python 3.9+ with standard library only.
# Dependencies: none. Input file is a JSON array of risk records.
# Validation status: NOT_TESTED (illustrative, not executed here).
import json
from collections import Counter
from pathlib import Path

APPETITE_LIMIT = "high"  # illustrative local threshold

def summarize(records):
    counts = Counter(item.get("residual_band", "unknown") for item in records)
    attention = [
        item["id"] for item in records
        if item.get("residual_band", "low") == APPETITE_LIMIT
    ]
    return counts, attention

if __name__ == "__main__":
    risks = json.loads(Path("risks.json").read_text(encoding="utf-8"))
    counts, attention = summarize(risks)
    for band in ("high", "medium", "low"):
        print(f"{band}: {counts.get(band, 0)}")
    print(f"Require decision: {', '.join(attention) or 'none'}")
```

Run with `python summarize_risks.py`. Expected output is three count lines and a list of risk IDs requiring a decision. The threshold is illustrative and must be replaced with the approved appetite rule. Error handling is light so data problems surface. Security considerations: the summary may be shared widely, so confirm it does not reveal sensitive statements; this version prints only IDs and counts. Testing method: use a register with one high, two medium, and one low risk and confirm the counts. Limitation: the script reports stored bands without checking that they were calculated correctly. Run the validation and band scripts first.

## Data model choices

JSON is convenient for teaching and for small registers. Larger programs may use CSV for spreadsheets, a database, or a dedicated GRC tool. The principles stay the same: stable identifiers, versioned method, linked records, and a change history. If a database is used, keep the scoring method in a versioned table rather than in application code, so a change can be approved and audited.

Store the register under access control and back it up. Keep a history of changes with author and date. A register that can be edited without a trace cannot support an audit. [[26-Audit-Evidence-Quality]] explains what makes records usable as evidence.

## Ownership and governance of the script

A script that produces risk numbers becomes part of governance. Assign an owner, version it, and review it when the method changes. Record which method version each script release supports. Do not let a developer change a threshold without approval. Keep the code in a repository with review before merge.

> [!warning]+ Never present illustrative code as the approved method
>
> The bands and thresholds in this note are teaching examples. An organization must use its own approved methodology. Label any report produced by such a script with the method version.

## Common mistakes and limitations

- Storing only one risk score.
- Letting scripts use a method nobody approved.
- Scoring records from different method versions together.
- Ignoring broken control and obligation references.
- Treating a clean validation as proof the risks are real.
- Printing full risk statements to shared logs.
- Never updating review dates.

Automation reduces clerical errors and makes reports fast. It does not replace judgment. A script cannot decide whether a threat is plausible or whether a treatment is worth its cost. [[21-Security-Risk-Assessment]] covers the human process that supplies the inputs.

## Why registers fail in practice

A register usually fails for boring reasons. Nobody reviews the dates, so old risks remain. Owners leave and their rows keep the old name. Controls listed in the register no longer exist because a system was retired. Scores are copied from a previous year without new evidence. None of these are technical problems, and no script can fix the underlying governance failure. The scripts in this note make the problems visible; people must resolve them.

The fix is a review rhythm with named responsibilities. The risk manager checks structure monthly. Owners confirm their rows quarterly. The steering committee reviews risks above appetite monthly and the whole register quarterly. Each review records a date and a decision. A register with a visible review history is trusted; one with no history becomes a file people avoid.

Another failure is over-detail. A register with hundreds of low-value risks drowns the material ones. Keep the register focused on risks that need a decision or an owner. Detailed technical weaknesses belong in the vulnerability tracker, linked by ID. The register should summarize the exposure, not duplicate every finding.

## Designing identifiers and links

Stable identifiers are the foundation of automation. Use a simple scheme such as R-001 for risks, CTL-021 for controls, OBL-014 for obligations, and AST-0142 for assets. Never reuse an identifier after a record is retired. A retired row should keep its ID with a status so historical reports remain readable.

Links should be one direction from the child to the parent where possible. A risk points to controls and obligations; it does not need those documents to point back. A script can then build the reverse view by scanning all risks. This avoids inconsistent duplicate relationships.

Where a risk has an acceptance decision, link it by ID to the acceptance record in [[08-Risk-Ownership-and-Appetite]]. Where it has a compensating control, link to that control and confirm the control is monitored. A link that exists only in a comment will be missed by automation.

## Exporting from a spreadsheet

Many programs start with a spreadsheet. A CSV export can be read by Python with the standard library. Keep column names stable and avoid merged cells, which break exports. Use ISO dates in the form 2026-11-27 so string comparison works. Store ratings as the exact words defined in the approved method, not as free text such as "quite high."

Before running analysis, verify the export contains every expected column and that ratings use the allowed vocabulary. A single misspelled rating can produce an undefined band. The validation script in this note catches missing fields and unknown references; extend it to check the rating vocabulary against the method version.

> [!note+] Spreadsheets are fine as an input
>
> The problem is not the file format but the lack of history and validation. A spreadsheet with stable columns, access control, and versioned exports is better than a tool nobody maintains.

## Testing the scripts

Each script should have a small test file with known inputs and expected outputs. The examples in this note include a testing method for each. Run the tests whenever the script or the method changes. Keep the test data fictional and separate from the live register.

A simple test approach is a shell script or a Python file that imports the functions and asserts results. For example, assert that the band mapping returns high for a high likelihood and high impact, and undefined for an unknown pair. This catches accidental changes to the mapping. Record the method version in the test file so a mismatch is visible.

## Records and evidence from automation

Automation produces its own evidence. Keep the input register version used for each report, the script version, the method version, and the output with a timestamp. An examiner who sees a report should be able to reproduce it. Store these artifacts with restricted access because they reveal the organization's risk picture.

A useful naming scheme includes the date and method version, such as `risk-summary-2026-11-27-RM-2-1.json`. Avoid overwriting prior outputs. Retain them according to the records management rules so a past decision can be reconstructed.

## A fictional workflow

Northwind Example Ltd keeps its register as JSON in a restricted repository. The risk manager runs the validation script each Monday. One Monday it reports that R-003 has a review date in the past and that its control ID no longer exists in the control library. The manager checks the change log and finds the control was replaced during a system upgrade. The risk row is updated with the new control ID, the rating basis is refreshed from the latest test result, and a new review date is set. The change is committed with a note explaining the update.

At the monthly committee, the summary script shows three high residual risks. Two are in treatment and one has an acceptance decision awaiting the sponsor. The committee records the decision, and the acceptance record is linked to the risk ID. This workflow is ordinary and unremarkable, which is what a healthy program looks like.

## Privacy and access considerations

A risk register describes weaknesses, so it is itself a sensitive asset. Restrict read access to people who need it. Do not attach it to broad distribution lists. When producing summaries for wider audiences, print only identifiers and bands, as the summary script does. Avoid exposing full statements, control details, or the names of individuals in widely shared reports.

If the register contains personal data, such as the names of people involved in an incident, apply the classification rules from [[16-Data-Classification-Policy-Template]]. Do not send the register to external services for analysis unless the transfer is approved. Local scripts using the standard library avoid that issue entirely.

## When to move beyond a file

A JSON file works until the team needs multiple simultaneous editors, approval workflows, or rich history. At that point a database or GRC tool is justified. Keep the data model from this note when migrating: stable IDs, versioned method, linked records, inherent and residual values, and dated reviews. A tool that cannot represent those fields will force the program back into spreadsheets.

Migration should preserve history. Export the old register with its change log, map fields carefully, and run both systems in parallel for one cycle. Compare reports to confirm nothing was lost. Record the migration as a change under [[19-Change-Management-Policy-Template]] because it affects evidence and decision records.

## Reading a CSV export safely

Many registers begin life as a spreadsheet. Python's standard library includes a CSV reader that needs no installation. Use it with a fixed header rather than guessing columns. Keep dates in ISO form and ratings as exact words from the approved method. Trim whitespace on every field, because a trailing space makes a rating look invalid and produces an undefined band. After reading, apply the same validation as for JSON: required fields, known references, and review dates.

A CSV file has no type information, so a missing value becomes an empty string. Treat an empty required field as a problem rather than a default. Do not silently fill a missing owner with a team name. The purpose of validation is to surface the gap. Add a check that counts duplicate IDs, which spreadsheets allow and databases would reject.

Where a spreadsheet is the master copy, protect it with access control and keep versioned exports. A CSV export with a date in its filename is a simple evidence artifact. Record who exported it and why. [[26-Audit-Evidence-Quality]] explains why a dated, attributable export is stronger than a live view with no history.

## Governance of automated reports

A script that produces a steering committee report is part of the governance system. Give it an owner, a repository, and a review path. Record which method version it supports. When the method changes, update the script, run the tests, and publish the new version with a date. An old script quietly producing bands from an old mapping is a serious error because the numbers look authoritative.

Keep generated reports immutable. Write a new file for each run rather than overwriting the last one. Include the input version, script version, method version, and generation time in the output header. If a decision was made from a report, an examiner may ask what the report said at that time. A dated artifact answers the question.

Limit what a report contains. Leadership needs IDs and bands; they rarely need full risk statements in a widely distributed file. The summary script in this note prints only identifiers and counts. Extend it carefully. A report that reveals sensitive details about specific systems should stay in the restricted repository.

## A note on testing coverage

The scripts in this note apply rules, so the tests should cover the rules. Build a small fixture with one record for each band, one with an unknown likelihood, one with a missing owner, one with a past review date, and one with an unknown control ID. Run all three scripts against it whenever code or method changes. Assert the exact output lines, not just that the script ran. A test that only checks for no exception will miss a wrong band mapping.

Keep the fixture in the repository with a clear name such as `fixture_register.json` and a note that it contains synthetic data only. Never run the scripts against production data during a test. Where the organization extends the method with new levels, add fixture rows for them before changing the mapping. This is a small discipline that prevents a silent error in a report that leaders rely on.

A register is never finished. Each review adds a date and a decision, and each decision should be traceable to the evidence available at the time. Keep that history deliberately rather than cleaning it up. A tidy register with no history looks good and tells an examiner very little.

## Summary

A risk register tracks risks with owners, scores, treatments, and reviews. Python can validate records, apply the approved local scoring method, and summarize for leadership. Keep inherent and residual values separate, version the method, and label outputs with that version.

> [!success]+ Key takeaways
>
> Use stable IDs and link controls and obligations. Store inherent and residual separately. Version the scoring method with the code. Validate references and review dates. Report only with the approved method version.

## References

- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST SP 800-39, Managing Information Security Risk](https://csrc.nist.gov/pubs/sp/800/39/final) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CISA Risk Management resources](https://www.cisa.gov/resources-tools) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [Python documentation](https://docs.python.org/3/) — Python Software Foundation. Accessed 2026-11-27.
