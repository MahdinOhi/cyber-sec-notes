---
title: Risk Identification and Analysis
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Advanced
tags:
  - iso-27001
  - risk
  - assets
  - threats
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
  - ISO/IEC 27005 risk guidance public summaries
---

# Risk Identification and Analysis

> [!info]+ Key idea
>
> Risk identification finds what could harm the assets in scope. Analysis considers likelihood and consequence. The output is a reasoned estimate, not a calculated truth.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains a general risk method in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified. No scoring formula is presented as an ISO requirement.

---

## Purpose of this note

This note gives a practical method for identifying and analyzing information security risk inside an ISMS. It complements [[09-Clause-6-Planning]] and [[04-CIA-and-Security-Properties]]. It deliberately avoids claiming that a particular risk method is mandated.

General risk management guidance exists as a separate document in the ISO family. This note treats it as guidance, not as certification criteria. Requirements inside the ISMS ask the organization to assess risk; they do not prescribe one numerical technique.

## Terminology

A risk is the effect of uncertainty on objectives. In information security, the uncertainty usually concerns a threat exploiting a vulnerability and harming an asset.

An asset is something with value, such as information, a system, or a service. A threat is a possible cause of harm, such as an attacker, an error, or a natural event. A vulnerability is a weakness that makes harm possible. An impact is the harm that occurs. Likelihood is how often the event is expected to occur.

These terms overlap with vocabulary documents in the standards family. This note uses them in the plain sense described here.

## Step 1: Define criteria before identification

Criteria decide what counts as significant. They must be approved before the assessment so results cannot be shaped to fit a preferred answer.

Criteria cover the following.

- Which properties matter for each asset: confidentiality, integrity, availability, or others.
- How impact levels are described, such as minor, serious, and severe.
- How likelihood levels are described, such as rare, possible, and likely.
- What level of risk is acceptable.
- Who may accept risk above that level.

A qualitative scale is enough. Define each level in words tied to business effect. For example, serious impact might mean that a key service is unavailable for a working day or that a significant set of customer records is exposed.

> [!important]+ No mandatory formula
>
> Multiplying a likelihood number by an impact number is a common local technique. It is not an ISO requirement. A qualitative matrix, a scenario method, or a numeric method are all acceptable if defined, recorded, and applied consistently.

## Step 2: Identify assets

Use the inventory from [[30-Asset-Inventory-for-ISMS]]. Filter to in-scope assets. For each, ask which properties matter and why. A public marketing page may care about integrity and availability more than confidentiality. A patient database cares about all three.

Record the reason. A reason makes later review faster and exposes mistaken assumptions.

## Step 3: Identify threats

Threats can be grouped for completeness.

- Deliberate actions by outsiders, such as intrusion or fraud.
- Deliberate actions by insiders, such as misuse of access.
- Accidental actions, such as deletion or misconfiguration.
- Technical failures, such as hardware or software defects.
- Natural events, such as fire or flood.
- Supplier failures, such as an outage or a breach at a provider.
- Legal or contractual failures, such as a missed notification.

A threat should be specific enough to guide control selection. "Cyberattack" is too broad. "Credential stuffing against the customer portal" is useful.

## Step 4: Identify vulnerabilities

A vulnerability is a weakness in a control, process, or design. Examples include missing multi-factor authentication, untested restore, unclear ownership, unpatched software, and shared accounts.

Vulnerabilities are not always technical. An organizational weakness can be more important than a missing patch. Record both kinds.

## Step 5: Combine into scenarios

A risk scenario links an asset, a threat, a vulnerability, and an impact. A useful sentence form is: because of weakness X, threat Y could harm property Z of asset A, causing impact I.

Example: because privileged accounts do not require multi-factor authentication, a stolen password could be used to alter the appointment database, harming integrity and causing incorrect appointments.

Scenarios keep assessment concrete. A register that lists threats without assets is hard to evaluate.

## Step 6: Analyze

Analysis considers likelihood and consequence using the approved criteria. Record the reasoning, not only the level. Useful evidence includes incident history, vulnerability scan results, control test results, and expert judgment.

Ask three questions for each scenario.

1. How could this happen in practice?
2. What controls currently reduce it?
3. What would the harm look like?

Uncertainty should be stated. If evidence is weak, say so. A confident-looking level with no basis is worse than a cautious level with a reason.

## Step 7: Record

A risk record contains an identifier, asset, threat, vulnerability, property, impact level, likelihood level, evaluation result, current controls, owner, treatment decision, and date. See [[32-Risk-Evaluation-and-Treatment]] for the decision step.

## Worked example

Northwind Clinic assesses its appointment database. The asset is in scope and restricted. Confidentiality and availability matter because of law and patient care.

Scenario one: a stolen staff password could expose patient contact records because multi-factor authentication is not enabled. Current controls are password policy and logging. Impact is serious because of legal duties. Likelihood is possible because password reuse is common. The risk exceeds the acceptance threshold.

Scenario two: a ransomware event could encrypt the database because restore tests have never been performed. Current controls are daily backups. Impact is severe because appointments stop. Likelihood is possible. The risk exceeds the threshold.

Scenario three: a paper form in the second office could be read by a visitor because there is no clear desk rule. Impact is minor. Likelihood is possible. The risk is below the threshold and may be accepted with a recorded decision.

Each scenario links to an asset and a property. Each has a reason.

## Python example: risk register builder

This script creates a risk register from scenario records and produces a simple summary by level. It uses no scoring formula; it counts declared levels from qualitative input.

Purpose: build a risk register with validation and a coverage summary.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`json`, `pathlib`, `collections`).

Installation: save data as `risks.json` and script as `risk_register_build.py`.

```json
[
  {
    "risk_id": "R-001",
    "asset_id": "A-001",
    "property": "confidentiality",
    "threat": "Stolen staff password",
    "vulnerability": "No multi-factor authentication",
    "impact": "serious",
    "likelihood": "possible",
    "owner": "Data Lead",
    "treatment": "modify"
  },
  {
    "risk_id": "R-002",
    "asset_id": "A-001",
    "property": "availability",
    "threat": "Ransomware encryption",
    "vulnerability": "Restore never tested",
    "impact": "severe",
    "likelihood": "possible",
    "owner": "Operations Lead",
    "treatment": ""
  }
]
```

```python
import json
from collections import Counter
from pathlib import Path

LEVELS = {"minor", "serious", "severe"}
LIKELIHOODS = {"rare", "possible", "likely"}
PROPERTIES = {"confidentiality", "integrity", "availability"}
TREATMENTS = {"modify", "avoid", "share", "retain", ""}


def load(path):
    return json.loads(Path(path).read_text(encoding="utf-8"))


def check(records):
    problems = []
    ids = set()
    for item in records:
        rid = item.get("risk_id", "?")
        if rid in ids:
            problems.append((rid, "duplicate identifier"))
        ids.add(rid)
        for field in ("asset_id", "threat", "vulnerability", "owner", "treatment"):
            if not (item.get(field) or "").strip() and field != "treatment":
                problems.append((rid, "missing " + field))
        if (item.get("impact") or "").strip().lower() not in LEVELS:
            problems.append((rid, "unknown impact level"))
        if (item.get("likelihood") or "").strip().lower() not in LIKELIHOODS:
            problems.append((rid, "unknown likelihood"))
        if (item.get("property") or "").strip().lower() not in PROPERTIES:
            problems.append((rid, "unknown property"))
        if (item.get("treatment") or "").strip().lower() not in TREATMENTS:
            problems.append((rid, "unknown treatment"))
    return problems


def summarize(records):
    impact = Counter(r.get("impact") for r in records)
    likelihood = Counter(r.get("likelihood") for r in records)
    properties = Counter(r.get("property") for r in records)
    return impact, likelihood, properties


if __name__ == "__main__":
    risks = load("risks.json")
    issues = check(risks)
    for rid, reason in issues:
        print(f"{rid}: {reason}")
    impact, likelihood, properties = summarize(risks)
    print(f"{len(risks)} risks, {len(issues)} data issues")
    print("impact: " + ", ".join(f"{k}={v}" for k, v in sorted(impact.items())))
    print("likelihood: " + ", ".join(f"{k}={v}" for k, v in sorted(likelihood.items())))
    print("properties: " + ", ".join(f"{k}={v}" for k, v in sorted(properties.items())))
```

Explanation: `check` validates identifiers, required fields, controlled values, and treatment. `summarize` counts declared qualitative levels. The script does not compute a score or rank risks. That decision stays with the people applying the approved criteria.

Execution: run `python risk_register_build.py` from the folder containing `risks.json`.

Expected output format: issue lines, a count line, then three summary lines. With the sample data, R-002 is flagged for an empty treatment.

Error handling: malformed JSON raises `json.JSONDecodeError`. Missing keys produce empty values and are reported.

Security considerations: risk registers describe weaknesses. Store them with restricted access. Use synthetic data for learning.

Limitations: the script cannot judge whether an impact level is correct. It enforces shape only. Code validation: `NOT_TESTED` in this vault.

Testing method: add a treatment value of `modify` to R-002 and confirm the issue disappears.

## Common mistakes

- Listing threats without assets.
- Using technical jargon in impact descriptions.
- Choosing criteria after seeing results.
- Treating a score as a decision.
- Recording likelihood with no evidence.
- Omitting organizational vulnerabilities.
- Reusing last year's register without change review.

## Advanced identification techniques

A list of threats alone is not an assessment. Structured techniques produce better scenarios.

Workshops bring asset owners and technical staff together. The owner explains what matters; the technician explains how it could fail. A facilitator records scenarios in the standard sentence form. Workshops are useful at the start of a cycle.

Data-driven triggers use existing records. Incident reports, vulnerability scans, audit findings, and near misses all point to real weaknesses. A repeated event is stronger evidence than imagination.

Scenario analysis asks what would have to be true for a serious harm to occur. This works well for low-likelihood, high-impact events where historical data is absent.

### Threat completeness check

A register often overweights technical threats and underweights organizational ones. A simple check counts threats by category.

Purpose: find risk categories with no scenarios.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `threats.json` and script as `check_categories.py`.

```json
[
  {"risk_id": "R-001", "category": "deliberate external"},
  {"risk_id": "R-002", "category": "deliberate external"},
  {"risk_id": "R-003", "category": "accidental"},
  {"risk_id": "R-004", "category": "supplier"}
]
```

```python
import json
from collections import Counter
from pathlib import Path

EXPECTED = {"deliberate external", "deliberate internal", "accidental",
            "technical failure", "natural", "supplier", "legal"}

items = json.loads(Path("threats.json").read_text(encoding="utf-8"))
counts = Counter((r.get("category") or "?").strip() for r in items)
for category in sorted(EXPECTED - set(counts)):
    print(f"no scenario for: {category}")
for category, count in sorted(counts.items()):
    print(f"{category}: {count}")
print(f"checked {len(items)} risks")
```

Explanation: the script reports expected categories with no scenario. The category list is a local completeness aid, not a standard requirement. Expected output is one line per missing category, counts, and a total. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: risk data is sensitive. Limitations: a category with one scenario may still be weak. Code validation: `NOT_TESTED`. Testing method: add a legal category risk and confirm the missing line disappears.

## Evidence for likelihood

Likelihood estimates need a basis. Possible bases include incident history, control test results, vulnerability data, threat intelligence for the sector, and expert judgment. Record which basis was used.

Expert judgment is acceptable when data is missing. It should be attributed to a named person or group. A likelihood with no basis is a guess presented as analysis.

Impact estimates need a business basis. Ask what the loss would mean in operational terms. Financial numbers help but are not always available. A description of disrupted service or exposed records is enough.

## Consistency across scenarios

Two scenarios with similar facts should reach similar levels. A consistency review compares them side by side. If one stolen-password scenario is serious and another is severe, ask what differs. The difference should be in the data or the exposure, not in who assessed it.

A useful technique is to assess scenarios in one session using the same criteria. Changing criteria mid-session invites inconsistency.

## Failure modes

- Threats listed without assets.
- Criteria chosen after results.
- No reason for a level.
- Organizational vulnerabilities omitted.
- Likelihood based on optimism.
- Register copied from last year without change review.

## Where to go next

Read [[32-Risk-Evaluation-and-Treatment]] for decisions, [[04-CIA-and-Security-Properties]] for properties, and [[38-Risk-Register-Script]] for a fuller register tool. Practice in [[Risk-Assessment-Lab]].

## Summary

Risk identification links assets, threats, vulnerabilities, and impacts in concrete scenarios. Analysis uses approved qualitative criteria and records reasoning. No scoring formula is mandated. A Python register builder can enforce data shape and summarize declared levels. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify risk guidance document manually. Accessed 2026-11-27.
- [NIST Risk Management Framework information](https://csrc.nist.gov/projects/risk-management) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
