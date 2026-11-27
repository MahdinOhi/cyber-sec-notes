---
title: Configuration Drift Lab
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - lab
  - configuration-drift
  - exceptions
  - baselines
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/v8-1
  - https://www.cisecurity.org/cis-benchmarks
---

# Configuration Drift Lab

> [!info]+ Key idea
>
> This lab creates a baseline, introduces synthetic drift, detects it, and records a proper exception. It shows why baselines need continuous comparison.

## Lab Title

Configuration Drift Lab: detect, classify, and govern deviations.

## Objective

By the end of this lab the learner can:

1. Define a machine-readable baseline.
2. Simulate drift in a synthetic state file.
3. Detect differences with a script.
4. Classify a deviation as a correction or an exception.
5. Write an exception record with owner, reason, and expiry.

## Difficulty

Intermediate. The learner needs basic Python and JSON skills.

## Estimated Duration

75 minutes.

## Required Knowledge

- Configuration baseline concepts from [[33-Configuration-Drift-and-Exceptions]].
- Control 4 and secure configuration from [[12-Control-04-Account-Management]].
- Basic JSON handling.

## Prerequisites

- A Linux or Windows lab host with Python 3.8 or newer.
- Synthetic state files supplied in this lab.
- No production configuration in scope.

## Environment Setup

1. Create a lab folder.

```bash
mkdir -p "$HOME/drift-lab"
cd "$HOME/drift-lab"
```

2. Create a synthetic baseline file.

```json
{
  "ssh_root_login": "no",
  "auditd": "running",
  "guest_account": "disabled",
  "firewall": "enabled"
}
```

3. Create a synthetic observed file that matches the baseline at first. Copy the same content into `observed.json`.

## Tools

| Tool | Purpose | Installation |
|---|---|---|
| Python 3 | Compare state files | Preinstalled |
| Text editor | Edit synthetic JSON | Any |
| `sha256sum` or PowerShell hash | Evidence integrity | Built in |

## Dataset or Sample Configuration

The baseline above has four rules. During the lab the learner changes two values in `observed.json`.

- Change `ssh_root_login` to `yes`. This represents unauthorized drift.
- Change `guest_account` to `enabled`. This represents drift with an approved exception.

The report should flag both, and the exception record should explain only the second.

## Step-by-Step Procedure

1. Run the drift detector with matching files. Confirm no drift.
2. Edit `observed.json` to introduce the two changes.
3. Re-run the detector.
4. Read the drift list.
5. Write a remediation ticket for the SSH change.
6. Write an exception record for the Guest account change.
7. Add a compensating control to the exception.
8. Re-run the detector and confirm the exception is referenced.
9. Store the report with a timestamp.
10. Restore the matching state and confirm no drift.

## Commands and Code

```python
#!/usr/bin/env python3
"""Detect drift between a synthetic baseline and observed state."""
import json
from datetime import datetime, timezone
from pathlib import Path

BASELINE = Path("baseline.json")
OBSERVED = Path("observed.json")
EXCEPTIONS = Path("exceptions.json")

def load(path):
    if not path.exists():
        return {}
    return json.loads(path.read_text(encoding="utf-8"))

def compare(expected, actual, exceptions):
    rows = []
    for key, want in expected.items():
        got = actual.get(key, "<missing>")
        if got == want:
            rows.append((key, want, got, "PASS", ""))
        elif key in exceptions:
            rows.append((key, want, got, "EXCEPTION", exceptions[key]))
        else:
            rows.append((key, want, got, "DRIFT", ""))
    return rows

if __name__ == "__main__":
    expected = load(BASELINE)
    actual = load(OBSERVED)
    exceptions = load(EXCEPTIONS)
    rows = compare(expected, actual, exceptions)
    stamp = datetime.now(timezone.utc).isoformat()
    lines = [f"generated {stamp}"]
    for key, want, got, state, note in rows:
        lines.append(f"{state:9} {key} expected={want} observed={got} note={note}")
    Path("drift-report.txt").write_text("\n".join(lines) + "\n", encoding="utf-8")
    print("\n".join(lines))
```

Purpose. The script compares two JSON state files and applies an exception map. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. `load` returns an empty dictionary for a missing file. `compare` marks each key as PASS, EXCEPTION, or DRIFT. Execution. Run `python3 drift_detect.py`. Expected output. Four lines with states. Error handling. Invalid JSON raises an error. Security considerations. Synthetic data only. Limitations. The script does not validate exception quality. Validation. Restore matching state and confirm all rows show PASS. Code status: NOT_TESTED.

Create an exception record.

```json
{
  "guest_account": "approved for lab legacy service until 2026-12-27, compensating control: isolated network and daily log review"
}
```

## Expected Results

After introducing drift, the report should look like this.

```text
generated 2026-11-27T10:00:00+00:00
DRIFT     ssh_root_login expected=no observed=yes note=
PASS      auditd expected=running observed=running note=
EXCEPTION guest_account expected=disabled observed=enabled note=approved for lab legacy service...
PASS      firewall expected=enabled observed=enabled note=
```

The `auditd` row should show PASS when values match. The exact output depends on the edits made in the lab.

## Technical Explanation

The lab separates two kinds of difference. An unauthorized difference needs correction. An approved difference needs governance. Treating them the same causes teams to either ignore real drift or fight approved changes.

The exception map in the script is deliberately simple. A production system should store structured fields: owner, reason, compensating control, approver, and review date. The string in this lab holds all fields for teaching purposes.

Drift detection is only useful when the baseline is machine-readable. A baseline in a PDF cannot be compared automatically. This is why configuration as code matters in cloud and container environments.

The lab supports Control 4 and the assessment practice in [[08-CIS-Controls-Assessment]].

## Verification

1. Confirm the first run reports four PASS rows.
2. Confirm the second run reports one DRIFT, one EXCEPTION, and two PASS rows.
3. Confirm the report contains a UTC timestamp.
4. Confirm the exception note names a compensating control.
5. Restore the baseline and confirm no drift remains.

## Troubleshooting

- If Python reports a JSON error, check for trailing commas.
- If a key shows `<missing>`, check spelling in `observed.json`.
- If all rows show DRIFT, the files may use different capitalization.
- If the exception is ignored, check the key name in `exceptions.json`.
- If the timestamp is absent, the script may have failed before writing. Check the terminal output.

## Security Considerations

- Use synthetic state files only.
- Do not store real credentials in baseline files.
- An exception must include a compensating control. Accepting risk alone is not enough.
- Review exceptions on a schedule. Remove expired ones.

## Cleanup

1. Delete the lab folder.

```bash
rm -rf "$HOME/drift-lab"
```

2. Remove any exception records created for the exercise.
3. Confirm no synthetic baseline files remain in shared locations.

## Review Questions

1. What is configuration drift?
2. Why should a baseline be machine-readable?
3. What is the difference between a correction and an exception?
4. What fields should a complete exception record have?
5. Why is a compensating control required?
6. How does this lab support Control 4?

### Extended practice

### Adding a structured exception

Replace the string exception with a structured record.

```json
{
  "guest_account": {
    "reason": "legacy lab service requires it",
    "compensating_control": "isolated network and daily log review",
    "approver": "lab-owner",
    "review_due": "2026-12-27"
  }
}
```

Modify the script to print the reason and review date. Explain why a structured record is better than a free-text note.

### Adding an expiry check

```python
#!/usr/bin/env python3
"""Find synthetic exceptions past their review date."""
import json
from pathlib import Path

TODAY = "2026-11-27"
data = json.loads(Path("exceptions.json").read_text(encoding="utf-8"))
for key, value in data.items():
    due = value.get("review_due", "9999-12-31")
    if due <= TODAY:
        print(f"overdue exception: {key}")
```

Explain why overdue exceptions should be escalated. Explain the difference between an expired exception and a resolved exception.

### Discussion prompts

1. What is the difference between drift and an approved change?
2. Why should a baseline be version controlled?
3. What makes a compensating control credible?
4. How would drift detection work in a cloud environment?
5. Why should exceptions be reviewed rather than forgotten?

### Connection to the module

This lab demonstrates the maintenance half of Control 4. A baseline without drift detection decays. A drift detector without exception governance creates endless tickets. Both parts are needed.

## References

- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [Python json documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [Ansible documentation](https://docs.ansible.com/) — Red Hat. Accessed 2026-11-27.
- [Python csv documentation](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
