---
title: ISMS Scope and Context Analysis
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Intermediate
tags:
  - iso-27001
  - scope
  - context
  - implementation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# ISMS Scope and Context Analysis

> [!info]+ Key idea
>
> Scope defines where the system applies. Context explains why. Both must be written down, approved, and used in risk criteria. A weak boundary creates blind spots that no later control can fix.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains the work in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified.

---

## Purpose of this note

This note turns the idea of scope and context into a practical exercise. It complements [[07-Clause-4-Context-of-the-Organization]] by giving a worked method and example records. It does not repeat that note's theory.

The audience is a learner who must produce a scope statement and a context register for a fictional organization. The example uses synthetic data only.

## Why scope work comes first

Every later record depends on the boundary. Assets inside the scope enter the inventory. Risks inside the scope enter assessment. Controls apply to systems in the scope. Audit samples come from the scope.

If the boundary is wrong, the whole system is wrong in a way that is hard to detect from inside. A risk register can look complete while omitting an entire service. Scope work should therefore happen before asset collection.

> [!warning]+ Exclusions are decisions, not omissions
>
> If a system is excluded, say so and give a reason. Silence is not an exclusion. A reader cannot tell whether the system was considered.

## Inputs to collect

Collect the following material before drafting.

- An organization chart and a list of locations.
- A system and service inventory, even if incomplete.
- Data flow descriptions showing where information goes.
- Contracts with customers and suppliers.
- Applicable legal and regulatory duties.
- Existing policies and procedures.
- Recent incidents and audit findings.
- Interviews with business owners.

The goal is a first draft that can be corrected. Do not wait for perfect information.

## Method

### Step 1: List candidate boundaries

Write down possible units, locations, systems, and processes. Mark each as in, out, or undecided. Undecided items need a decision.

### Step 2: Test each boundary

Apply three questions to each candidate.

1. Does it handle information that matters to the organization's objectives?
2. Does an interested party require its inclusion?
3. Would excluding it leave a risk unmanaged?

If any answer is yes, inclusion is likely. If all are no, an exclusion may be reasonable.

### Step 3: Identify interfaces

For every in-scope element that exchanges information with an out-of-scope element, record the interface. Interfaces matter because risk crosses boundaries. A link to an out-of-scope accounting service may still expose customer data.

### Step 4: Build the context register

Record internal issues, external issues, and interested party needs. Each needs an identifier, description, source, owner, date, and effect on the system.

### Step 5: Translate into criteria

Turn context into risk criteria. If a contract requires confidentiality, disclosure becomes high impact. If a provider is a single point of failure, availability becomes significant. Record the link from each need to a criterion.

### Step 6: Approve and maintain

Top management approves the scope. The context register is reviewed on a schedule and after major change.

```mermaid
flowchart TD
  A["Collect organization inputs"] --> B["List candidate boundaries"]
  B --> C["Test each boundary"]
  C --> D["Record interfaces"]
  D --> E["Build context register"]
  E --> F["Translate needs into risk criteria"]
  F --> G["Approve scope"]
  G --> H["Review after change"]
  H --> B
```

The diagram shows an iterative loop. Review sends the work back to candidate boundaries because change can alter the right answer.

## Worked example: Northwind Clinic

Northwind Clinic is a fictional small healthcare provider with two offices and one cloud hosting provider. It stores appointment and patient contact records. It has no own data centre.

Candidate boundaries are listed. The appointment system is in. The corporate marketing site is out because it holds no patient data. The accounting service is out but has an interface because appointment data feeds invoicing. The cloud provider is in as a supplier dependency, with its data centre handled through supplier assurance.

External issues include health data law, patient expectations, and reliance on one cloud provider. Internal issues include a small IT team, paper forms in one office, and inconsistent onboarding. Interested parties include patients, a regulator, staff, and the cloud provider.

The scope statement names both offices, the appointment system, the cloud environment, and all staff who support the service. It excludes the marketing site and the accounting service with reasons. It records two interfaces.

Risk criteria follow. Disclosure of patient data is high impact because of law and trust. Loss of appointment availability is high impact because care depends on it. These criteria later drive the risk assessment.

## Scope statement template

A scope statement can be short. Use the following structure.

1. Purpose of the system.
2. Organizational units included.
3. Locations included.
4. Systems and information included.
5. Exclusions with reasons.
6. Interfaces to out-of-scope elements.
7. Approval, version, and date.

Avoid listing every device. Keep the statement at the level where a reader can decide inclusion. Detailed inventories belong in a separate register.

## Context register template

Use the following fields for each issue or need.

- Identifier.
- Category, such as internal issue, external issue, or interested party need.
- Description.
- Source, such as a law name, contract, or interview.
- Owner.
- Date recorded.
- Effect on the system.
- Linked risk criterion.

## Practical example: scope and context validator

The script below checks a context register for missing fields and stale entries. It is a learning example using synthetic data.

Purpose: find context records that need attention before risk criteria are approved.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`csv`, `datetime`, `pathlib`).

Installation: save data as `context.csv` and script as `check_context.py`.

```csv
id,category,description,source,owner,date,criterion
CX-001,external,Health data law,statute,Legal Lead,2026-10-01,Disclosure impact
CX-002,internal,Paper forms in second office,interview,,2026-09-01,
CX-003,party need,Patient confidentiality expectation,patient survey,Operations Lead,2026-11-01,Disclosure impact
```

```python
import csv
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
MAX_AGE = 365

with Path("context.csv").open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

issues = []
for row in rows:
    cid = row.get("id", "?")
    for field in ("description", "source", "owner", "criterion"):
        if not (row.get(field) or "").strip():
            issues.append(f"{cid}: missing {field}")
    try:
        recorded = date.fromisoformat(row.get("date", ""))
    except ValueError:
        issues.append(f"{cid}: bad date")
        continue
    if (TODAY - recorded).days > MAX_AGE:
        issues.append(f"{cid}: older than {MAX_AGE} days")

print("\n".join(issues) if issues else "context register passes checks")
```

Explanation: the script requires a description, source, owner, and linked criterion. It flags records older than one year. The sample flags CX-002 for no owner and no criterion.

Execution: run `python check_context.py` from the folder containing both files.

Expected output format: one issue per line, or a single success line.

Error handling: invalid dates become reported issues. A missing file raises `FileNotFoundError`.

Security considerations: context records can describe sensitive processes. Restrict access.

Limitations: the script checks shape only. It cannot judge whether a criterion is appropriate. Code validation: `NOT_TESTED` in this vault.

Testing method: add an owner and criterion to CX-002 and confirm the findings disappear.

## Common mistakes

- Copying an organization chart as the scope without identifying systems.
- Listing every device instead of boundaries.
- Treating a supplier's data centre as automatically in scope.
- Forgetting interfaces to excluded systems.
- Writing criteria after the risk assessment to justify results.
- Never revisiting the scope after change.

## Validation checklist

- Can a reader decide whether any named system is in scope?
- Are all exclusions justified?
- Are interfaces recorded?
- Does each issue have an owner and a source?
- Does each party need link to a criterion or objective?
- Is the scope approved and dated?
- Is a review scheduled?

## Advanced scope questions

Scope decisions become difficult at boundaries. The following questions help resolve common disputes.

Does a shared service belong in scope? If the service processes in-scope information, treat it as a dependency and record the interface. You do not need to include the provider's internal operations. You do need to manage the risk that the provider creates.

Does a remote worker's home office belong in scope? The information and devices do. The physical location of a home is usually recorded as a working location rather than a controlled facility. State the rule for devices and data in the scope document.

Does a discontinued system belong in scope? If it still holds information, yes, until disposal is recorded. A retired system with live data is a blind spot.

Does a department with no information systems belong in scope? Include it if its people make security decisions or handle information. Exclude it with a reason if it does neither.

### Scope review triggers

Review the scope when any of the following occurs.

- A new product or service is launched.
- An acquisition or merger completes.
- A critical supplier changes.
- A major incident reveals an unmanaged system.
- A new law or contract changes duties.
- An audit finds a system outside the stated boundary.
- A significant technology change alters data flows.

Record the trigger and the decision. A scope change should update the asset inventory and risk assessment in the same review cycle.

## Context quality check

A context register is useful when each record can be challenged. Ask the following of each entry.

- What is the source of this claim?
- Who owns the response if it changes?
- Which decision does it influence?
- When was it last confirmed?
- Would a new employee understand the wording?

If a record fails these questions, rewrite it. A vague issue such as "technology is changing" has no owner and no decision. A specific issue such as "the legacy build server cannot receive patches" is actionable.

## Worked interface record

An interface record should name both sides. The following example is synthetic.

| Field | Value |
|---|---|
| Interface identifier | IF-002 |
| In-scope element | Appointment database |
| Out-of-scope element | Accounting service |
| Data crossing | Appointment identifiers and invoice amounts |
| Protection | Approved encrypted transfer with confirmation |
| Owner | Operations Lead |
| Review date | 2026-11-01 |
| Risk link | R-007 |

This record prevents a reader from assuming the accounting service was forgotten. It also gives the risk assessment a place to address the transfer.

## Failure modes

- Scope written as a single sentence.
- Exclusions with no reason.
- Interfaces not recorded.
- Context owner missing.
- Party needs not linked to criteria.
- Review scheduled but never performed.
- Scope changed without updating the inventory.

## Where to go next

Read [[07-Clause-4-Context-of-the-Organization]] for the requirement, [[30-Asset-Inventory-for-ISMS]] for the next step, and [[31-Risk-Identification-and-Analysis]] for criteria use. Practice in the lab [[ISMS-Scope-Lab]].

## Summary

Scope and context analysis defines boundaries and explains why the system exists. Collect inputs, test boundaries, record interfaces, build a register, and translate needs into criteria. Approve and review the result. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify implementation guidance manually. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
