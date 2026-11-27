---
title: Access Review Report Lab
module: Identity and Access Management
category: Labs
difficulty: Intermediate
tags:
  - identity-and-access-management
  - labs
  - access-review
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.iso.org/standard/72132.html
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
---

# Access Review Report Lab
> [!info]+ Key idea
>
> This lab turns synthetic entitlement and usage data into an access review report that prioritizes high-risk, dormant access and records certification decisions.


## Lab Title

Generate an access review report from synthetic entitlement and usage data.

## Objective

In this lab you will build a Python tool that combines synthetic entitlement records with usage signals to produce an access review report. You will learn how a review identifies high-risk access that needs justification and how certification decisions create an audit record. All identities and entitlements are synthetic. No real credentials or personal data are used.

> [!warning]+ Authorized practice
>
> Use only synthetic data and isolated lab systems. Never run review tooling against production identity systems without written permission. Never place real credentials, tokens, or personal data in notes or scripts.

## Difficulty

Intermediate.

## Estimated Duration

60 to 90 minutes.

## Prerequisites

- Basic Python knowledge of lists, dictionaries, and the `csv` module.
- An understanding of access review from [[25-Access-Review-and-Certification]] and governance from [[24-Identity-Governance-and-Administration]].
- Familiarity with least privilege from [[26-Separation-of-Duties-and-Least-Privilege]].
- Python 3.10 or later installed.

## Environment

Use a local folder with no network access. The lab reads two synthetic CSV files and writes a text report and a synthetic certification log. No live directory, identity provider, or application is involved.

## Required Tools

- Python 3.10 or later.
- A plain text editor.
- Standard library modules only: `csv`, `dataclasses`, and `pathlib`. No installation is required.

## Setup Instructions

1. Create a lab folder and change into it.
2. Create `entitlements.csv` with synthetic grants.
3. Create `usage.csv` with synthetic last-used signals.
4. Confirm both files have the exact headers shown below.

Create `entitlements.csv` with this content:

```text
identifier,entitlement,risk
user-3001,reports-read,low
user-3002,admins,high
user-3003,billing-write,medium
user-3004,admins,high
```

Create `usage.csv` with this content:

```text
identifier,days_since_use
user-3001,5
user-3002,120
user-3003,30
user-3004,10
```

These files describe four synthetic grants. Two are high-risk admin entitlements. One high-risk grant is also dormant because it has not been used for 120 days. This is the item the review should prioritize.

## Test Identities

| Identifier | Entitlement | Signal | Purpose |
|---|---|---|---|
| `user-3001` | `reports-read` | Recently used | Normal low-risk access |
| `user-3002` | `admins` | Dormant 120 days | High-risk and dormant |
| `user-3003` | `billing-write` | Used recently | Medium-risk access |
| `user-3004` | `admins` | Used recently | High-risk but active |

No real person, password, token, or personal attribute appears in the lab.

## Step-by-Step Procedure

1. Read the two CSV files into dictionaries.
2. Join the records on the identifier field.
3. Compute a finding for each grant based on risk and usage.
4. Flag high-risk grants that lack recent use.
5. Produce a review report with a recommended action for each grant.
6. Record a synthetic certification decision for each item.
7. Save the report and certification log.
8. Review the output and confirm the dormant admin grant is prioritized.

The procedure follows the review workflow in [[25-Access-Review-and-Certification]] and the dormant account logic in [[23-Dormant-Accounts-and-Certification]].

## Commands and Code

Create `review.py` with the following code.

Prerequisites: Python 3.10 or later. Dependencies: standard library only. Installation: none.

```python
import csv
from pathlib import Path
from dataclasses import dataclass

DORMANT_DAYS = 90

@dataclass
class Grant:
    identifier: str
    entitlement: str
    risk: str
    days_since_use: int

def read_csv(path: str) -> list:
    with open(path, newline="", encoding="utf-8") as handle:
        return list(csv.DictReader(handle))

def build_grants(items: list, usage: dict) -> list:
    grants = []
    for row in items:
        grants.append(Grant(
            row["identifier"],
            row["entitlement"],
            row["risk"],
            usage.get(row["identifier"], 10**9),
        ))
    return grants

def recommend(grant: Grant) -> str:
    if grant.risk == "high" and grant.days_since_use > DORMANT_DAYS:
        return "REVOKE - high risk and dormant"
    if grant.risk == "high":
        return "JUSTIFY - high risk requires approval"
    if grant.days_since_use > DORMANT_DAYS:
        return "REVIEW - dormant"
    return "KEEP"

usage = {r["identifier"]: int(r["days_since_use"]) for r in read_csv("usage.csv")}
grants = build_grants(read_csv("entitlements.csv"), usage)

lines = ["ACCESS REVIEW REPORT"]
for grant in grants:
    lines.append(f"{grant.identifier} {grant.entitlement}: {recommend(grant)}")

Path("review-report.txt").write_text("\n".join(lines) + "\n", encoding="utf-8")
Path("certification.log").write_text("\n".join(
    f"{g.identifier} {g.entitlement}: pending decision" for g in grants
) + "\n", encoding="utf-8")
print("\n".join(lines))
```

Explanation of key parts:

- `read_csv` loads a CSV file using `csv.DictReader`.
- `build_grants` joins entitlement rows with usage data keyed by identifier.
- `recommend` applies rules: high risk and dormant should be revoked, high risk needs justification, dormant needs review, and the rest can be kept.
- Missing usage data defaults to a very large value so the grant is treated as dormant, which is the safe choice.

Run with:

```bash
python review.py
```

Expected report format, illustrative and not produced here:

```text
ACCESS REVIEW REPORT
user-3001 reports-read: KEEP
user-3002 admins: REVOKE - high risk and dormant
user-3003 billing-write: KEEP
user-3004 admins: JUSTIFY - high risk requires approval
```

Error handling: if a CSV file is missing or has unexpected headers, the script raises an error. In production, validate headers before processing and stop with a clear message.

Security considerations: the report uses identifiers only. It contains no personal attributes or secrets. Real certification logs must record the reviewer identity and timestamp, as described in [[29-Identity-Audit-Trails]].

Limitations: this example uses simple rules. Real reviews consider role, owner, and resource sensitivity, as described in [[27-Entitlement-Management]]. Code validation status: `NOT_TESTED`.

## Expected Results

After running the script, `review-report.txt` should contain four lines. The dormant admin grant for `user-3002` should be marked `REVOKE`. The active admin grant for `user-3004` should be marked `JUSTIFY`. The low-risk and medium-risk recently used grants should be marked `KEEP`. The `certification.log` file should contain one pending decision line per grant.

## Technical Explanation

Access review combines two kinds of data. The entitlement file states what access exists. The usage file states whether the access appears active. Combining them lets a reviewer prioritize. A high-risk entitlement that is also dormant is the strongest candidate for removal because it grants power and shows no legitimate use.

The default of a very large value for missing usage data reflects a safe design. When evidence is missing, the system should surface the item for review rather than assume it is healthy. This matches the fail-closed principle in [[13-PDP-PEP-PIP-PAP]] and the review evidence guidance in [[25-Access-Review-and-Certification]].

The certification log is intentionally pending because a human reviewer must decide. Automation proposes actions, but accountability requires a person to confirm. That separation is described in [[24-Identity-Governance-and-Administration]]. Revocations must be applied through provisioning, as described in [[19-Provisioning-and-Role-Assignment]].

## Verification

Verify the lab with these checks.

1. Confirm `review-report.txt` exists with four recommendation lines.
2. Confirm `user-3002` is marked `REVOKE`.
3. Confirm `user-3004` is marked `JUSTIFY`.
4. Confirm `certification.log` contains four pending decision lines.
5. Confirm no secret value appears in any output.

Add an assert-based self-check:

```python
recommendations = {g.identifier: recommend(g) for g in grants}
assert recommendations["user-3002"].startswith("REVOKE")
assert recommendations["user-3004"].startswith("JUSTIFY")
```

## Troubleshooting

- If the script reports a missing header, confirm the CSV first line matches exactly.
- If all grants are dormant, confirm `usage.csv` contains matching identifiers.
- If `user-3002` is not revoked, confirm its risk is `high` and days since use is greater than 90.
- If output lines are out of order, confirm the entitlement file order.
- If a value error occurs, confirm days since use contains integers only.

## Security Considerations

Use only synthetic identities and entitlements. Do not connect the script to a real directory or review system. Do not include personal data in the CSV files. Reports often circulate widely, so keep them free of secrets and sensitive attributes. Applying revocations in a real environment requires an approved workflow, as described in [[28-Access-Request-and-Approval-Workflows]].

## Cleanup

1. Delete the lab folder or keep it as a reference.
2. Confirm no real identity data was added.
3. Remove generated report and log files if they are not needed.
4. Do not commit the synthetic files to a repository containing real configuration.

## Review Questions

1. Why is a high-risk dormant entitlement the highest priority?
2. Why does missing usage data default to a dormant finding?
3. Why is the certification decision left to a human?
4. What additional evidence would improve this review?
5. How would you apply the recommended revocations safely?

## References

- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-137: Information Security Continuous Monitoring](https://csrc.nist.gov/publications/detail/sp/800-137/final) — NIST. Accessed 2026-11-27.
- [Microsoft Entra identity governance documentation](https://learn.microsoft.com/en-us/azure/active-directory/governance/) — Microsoft. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
