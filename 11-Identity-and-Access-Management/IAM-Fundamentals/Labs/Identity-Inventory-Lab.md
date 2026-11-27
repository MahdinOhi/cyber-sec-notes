---
title: Identity Inventory Lab
module: Identity and Access Management
category: Labs
difficulty: Intermediate
tags:
  - identity-and-access-management
  - labs
  - inventory
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.rfc-editor.org/rfc/rfc7643
  - https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
---

# Identity Inventory Lab
> [!info]+ Key idea
>
> An identity inventory combines synthetic repository extracts into one view and reports governance gaps such as orphaned accounts and unowned machine identities.


## Lab Title

Build an identity inventory from synthetic repository extracts and report governance gaps.

## Objective

In this lab you will build a small Python tool that reads synthetic identity records from JSON files, combines them into a single inventory, and reports governance gaps. You will learn how an inventory answers the question "which identities exist and what access do they hold." You will also practice finding orphaned accounts, unowned accounts, and long-lived machine credentials. All data is synthetic. No real identity data or credentials appear anywhere in this lab.

> [!warning]+ Authorized practice
>
> Use only synthetic data and isolated lab systems. Never run inventory scripts against production identity systems without written permission. Never place real credentials, tokens, or personal data in notes or scripts.

## Difficulty

Intermediate.

## Estimated Duration

60 to 90 minutes.

## Prerequisites

- Basic Python knowledge, including functions, dictionaries, and the standard library.
- An understanding of identity records from [[01-Digital-Identity]] and repositories from [[08-Identity-Repositories]].
- Familiarity with reconciliation from [[22-Reconciliation-and-Orphaned-Accounts]].
- Python 3.10 or later installed.

## Environment

Use a local directory on your own machine. The lab needs no network access and no live identity system. Create a working folder such as `iam-inventory-lab`. Place the synthetic JSON files and your Python script in this folder. The script reads files only and writes a text report. It does not connect to any service.

## Required Tools

- Python 3.10 or later.
- A plain text editor.
- No third-party packages are required because the lab uses the standard library `json`, `dataclasses`, and `pathlib` modules.

## Setup Instructions

1. Create the lab folder and change into it.
2. Create a file named `source.json` with the authoritative synthetic identities.
3. Create a file named `target.json` with synthetic accounts from a pretend target system.
4. Confirm both files are valid JSON before writing the script.

Create `source.json` with this content:

```json
{
  "identities": [
    {"id": "user-1001", "state": "active", "kind": "human", "owner": "manager-a"},
    {"id": "user-1002", "state": "active", "kind": "human", "owner": "manager-a"},
    {"id": "svc-1003", "state": "active", "kind": "machine", "owner": "team-data"}
  ]
}
```

Create `target.json` with this content:

```json
{
  "accounts": [
    {"id": "user-1001", "state": "active", "credential": "passkey"},
    {"id": "user-1004", "state": "active", "credential": "static_secret"},
    {"id": "svc-1003", "state": "suspended", "credential": "static_secret"}
  ]
}
```

The two files intentionally disagree. Account `user-1004` is orphaned. Identity `user-1002` is missing from the target. Service account `svc-1003` has a state mismatch and a static secret. These are synthetic findings for practice.

## Test Identities

All identities in this lab are synthetic.

| Identifier | Kind | Purpose |
|---|---|---|
| `user-1001` | Human | Matching account with safe credential |
| `user-1002` | Human | Missing from target |
| `svc-1003` | Machine | State mismatch and static secret |
| `user-1004` | Human | Orphaned account in target |

No password, token, key, or real personal data is used. The credential values are category labels only.

## Step-by-Step Procedure

1. Read both JSON files with the `json` module.
2. Build dictionaries keyed by identifier for fast lookup.
3. Compare the two sets to find orphaned and missing identifiers.
4. Compare lifecycle states for identifiers present in both.
5. Flag machine accounts that use a static secret.
6. Build a report that lists each finding with a severity.
7. Print the report and save it to `inventory-report.txt`.
8. Review the findings and decide which require remediation.

The procedure models the reconciliation flow described in [[22-Reconciliation-and-Orphaned-Accounts]] and the machine identity guidance in [[30-Service-Accounts-and-Workload-Identity]].

## Commands and Code

Create `inventory.py` with the following code. The purpose is to combine two synthetic repository extracts and produce a governance report.

Prerequisites: Python 3.10 or later. Dependencies: standard library only. Installation: none beyond Python.

```python
import json
from pathlib import Path
from dataclasses import dataclass

@dataclass
class Finding:
    identifier: str
    issue: str
    severity: str

def load(path: str, key: str) -> dict:
    data = json.loads(Path(path).read_text(encoding="utf-8"))
    return {item["id"]: item for item in data[key]}

def analyze(source: dict, target: dict) -> list:
    findings = []
    for identifier in sorted(set(target) - set(source)):
        findings.append(Finding(identifier, "orphaned account", "high"))
    for identifier in sorted(set(source) - set(target)):
        findings.append(Finding(identifier, "missing account", "medium"))
    for identifier in sorted(set(source) & set(target)):
        if source[identifier]["state"] != target[identifier]["state"]:
            findings.append(Finding(identifier, "state mismatch", "medium"))
        if (source[identifier].get("kind") == "machine"
                and target[identifier].get("credential") == "static_secret"):
            findings.append(Finding(identifier, "static machine secret", "high"))
    return findings

source = load("source.json", "identities")
target = load("target.json", "accounts")
report = analyze(source, target)

lines = ["IDENTITY INVENTORY REPORT"]
for finding in report:
    lines.append(f"{finding.severity.upper()}: {finding.identifier} - {finding.issue}")
if not report:
    lines.append("No findings.")

Path("inventory-report.txt").write_text("\n".join(lines) + "\n", encoding="utf-8")
print("\n".join(lines))
```

Explanation of key parts:

- `load` reads a JSON file and returns a dictionary keyed by identifier.
- `analyze` computes orphaned, missing, state mismatch, and static secret findings.
- The severity field lets a team prioritize remediation.
- The report is written to a file for later review.

Run the script with:

```bash
python inventory.py
```

Expected output format, illustrative and not produced here:

```text
IDENTITY INVENTORY REPORT
HIGH: user-1004 - orphaned account
MEDIUM: user-1002 - missing account
HIGH: svc-1003 - static machine secret
MEDIUM: svc-1003 - state mismatch
```

Error handling: if a JSON file is missing or invalid, the script raises an exception. In production, catch the error and stop with a clear message. Treat an unreadable repository as a failure, never as an empty result.

Security considerations: the script stores only category labels such as `static_secret`. It never stores secret values. Keep the JSON extracts synthetic.

Limitations: this tool compares identifiers and a few fields. A production inventory uses authoritative sources, connectors, and a full attribute comparison. See [[08-Identity-Repositories]] and [[14-Provisioning-and-Federation-Services]].

Code validation status: `NOT_TESTED`. The code was reviewed for syntax and logic but not executed in this environment.

## Expected Results

After running the script you should see four findings. An orphaned account `user-1004` appears with high severity. A missing account `user-1002` appears with medium severity. Service account `svc-1003` appears with both a state mismatch and a static machine secret finding. The file `inventory-report.txt` should contain the same lines.

## Technical Explanation

The inventory combines data from two synthetic repositories. The comparison uses set differences to find orphaned and missing identifiers, which is the core of reconciliation described in [[22-Reconciliation-and-Orphaned-Accounts]]. Intersection finds identifiers present in both, where state and credential type are compared.

Finding an orphaned account matters because it represents access that no authoritative identity governs. Finding a missing account matters because the person cannot reach a needed resource. A state mismatch can mean deprovisioning did not complete, as described in [[21-Suspension-and-Deprovisioning]]. A static machine secret is risky because it can leak and stay valid, as described in [[34-Secret-Management]].

The severity labels help prioritize. Orphaned accounts and static secrets are high because they can grant immediate unauthorized access. Missing accounts and state mismatches are medium because they cause operational or delayed security problems.

## Verification

Verify the lab result with these checks.

1. Confirm `inventory-report.txt` exists and contains four finding lines.
2. Confirm `user-1004` is reported as orphaned.
3. Confirm `user-1002` is reported as missing.
4. Confirm `svc-1003` appears twice, once for state mismatch and once for static secret.
5. Confirm no secret value appears in any output.

Add a simple assert-based self-check to the script:

```python
assert any(f.identifier == "user-1004" and f.issue == "orphaned account" for f in report)
assert any(f.identifier == "svc-1003" and "static" in f.issue for f in report)
```

## Troubleshooting

- If the script reports a `FileNotFoundError`, confirm the JSON files are in the same folder as the script.
- If the script reports a `JSONDecodeError`, check for missing commas or quotes in the JSON files.
- If no findings appear, confirm the synthetic data was copied exactly.
- If a finding is missing a field, check that each record includes `id` and `state`.
- If output contains unexpected text, confirm no other process modified the report file.

## Security Considerations

This lab uses synthetic data only. Do not point the script at a real directory, cloud tenant, or identity provider. Do not add real user attributes or credentials to the JSON files. Keep secret values out of reports because reports are often shared widely. The finding about static machine secrets demonstrates why vaults and short-lived credentials are preferred, as described in [[34-Secret-Management]] and [[32-Short-Lived-Credentials-and-Workload-Federation]].

## Cleanup

1. Delete the lab folder when you are finished, or keep it as a reference.
2. Confirm no real identity data was copied into the folder.
3. Remove the generated `inventory-report.txt` if you do not need it.
4. Do not upload the synthetic files to a public repository that also contains real configuration.

## Review Questions

1. What is the difference between an orphaned account and a missing account?
2. Why does a state mismatch matter after a departure event?
3. Why is a static secret on a machine account a high-severity finding?
4. What authoritative source should drive the `source.json` data in a real organization?
5. How would you extend the tool to compare group memberships?

## References

- [RFC 7643: SCIM Core Schema](https://www.rfc-editor.org/rfc/rfc7643) — IETF. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5: Access Control](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [ISO/IEC 27001 Information security management](https://www.iso.org/standard/72132.html) — ISO. Accessed 2026-11-27.
- [NIST SP 800-63-4: Digital Identity Guidelines](https://pages.nist.gov/800-63-4/) — NIST. July 2025. Accessed 2026-11-27.
- [NIST SP 800-137: Information Security Continuous Monitoring](https://csrc.nist.gov/publications/detail/sp/800-137/final) — NIST. Accessed 2026-11-27.
