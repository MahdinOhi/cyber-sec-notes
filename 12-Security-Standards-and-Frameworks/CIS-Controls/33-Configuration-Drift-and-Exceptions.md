---
title: Configuration Drift and Exceptions
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - configuration-drift
  - exceptions
  - compensating-controls
  - baselines
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/v8-1
  - https://www.cisecurity.org/cis-benchmarks
---

# Configuration Drift and Exceptions

This note explains why secure settings change, how to detect drift, and how to manage exceptions without weakening the program. It applies to CIS Controls v8.1 and CIS Benchmarks.

> [!info]+ Key idea
>
> A baseline is only useful if systems stay on it. Drift is the difference between the approved baseline and the current state. Exceptions are approved deviations with an owner, a reason, and an expiry date.

## What drift is

Configuration drift is any difference between the approved baseline and the observed state. Drift may be harmless or dangerous.

Common causes include the following.

- A user changes a setting to solve a problem.
- An application installer rewrites a configuration file.
- A configuration management tool pushes a different value.
- A product upgrade changes defaults.
- An administrator makes an emergency change and forgets to revert it.
- A new system is deployed from an outdated image.

Drift matters because a one-time hardening project will decay. Control 4 asks organizations to maintain secure configuration, not only establish it.

```mermaid
flowchart TD
  A["Approved baseline"] --> B["Deploy"]
  B --> C["Observe current state"]
  C --> D["Compare"]
  D --> E{"Difference?"}
  E -->|"no"| F["Record compliant"]
  E -->|"yes"| G["Classify cause"]
  G --> H{"Approved exception?"}
  H -->|"yes"| I["Keep with expiry"]
  H -->|"no"| J["Open correction ticket"]
  J --> B
  I --> C
  F --> C
```

The diagram shows the decision point. A difference is either an approved exception or a change to correct.

## Detecting drift

Detection needs three things.

1. A machine-readable baseline.
2. A collector that reads current state.
3. A comparison step that reports differences.

A baseline stored only in a PDF cannot be compared automatically. Convert the relevant settings into structured data.

### Collection methods

- Agent-based configuration management reports.
- Periodic scripts on each host.
- Cloud provider configuration rules.
- CIS-CAT assessments for Benchmarks.
- File integrity monitoring for critical files.

Use more than one method where possible. An agent can be disabled. A cloud rule can be misconfigured.

## Practical drift detector

The following Python script compares expected settings with observed settings using synthetic data.

```python
#!/usr/bin/env python3
"""Detect synthetic configuration drift between baseline and observed state."""
from typing import Dict, List

BASELINE: Dict[str, str] = {
    "ssh_root_login": "no",
    "auditd": "running",
    "guest_account": "disabled",
}

OBSERVED: Dict[str, str] = {
    "ssh_root_login": "yes",
    "auditd": "running",
    "guest_account": "disabled",
}

def drift(expected, actual):
    return [
        (key, expected[key], actual.get(key, "<missing>"))
        for key in expected
        if actual.get(key) != expected[key]
    ]

if __name__ == "__main__":
    rows = drift(BASELINE, OBSERVED)
    for key, want, got in rows:
        print(f"DRIFT {key}: expected {want}, found {got}")
    if not rows:
        print("no drift")
```

Purpose. The script produces a simple drift list. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. The function compares each baseline key with the observed value. Missing keys are reported. Execution. Save as `drift.py` and run `python3 drift.py`. Expected output. `DRIFT ssh_root_login: expected no, found yes`. Error handling. The example assumes dictionary inputs. Security considerations. Synthetic data only. Limitations. Real state collection is harder than a dictionary. The script does not decide whether drift is acceptable. Validation. Change the observed root login value to `no` and confirm no drift. Code status: NOT_TESTED.

## Exceptions

An exception is an approved deviation from the baseline. Exceptions are normal. A program that allows none will drive deviations underground.

### Required fields

An exception record should include the following.

- Unique identifier.
- Setting and baseline version.
- Affected systems or asset classes.
- Business reason.
- Compensating control.
- Approver.
- Approval date.
- Review date.
- Status: active, expired, or closed.

> [!warning]+ An exception is not a fix
>
> An exception accepts risk. It does not remove the weakness. Record the residual risk and review it.

### Compensating controls

A compensating control is an alternative safeguard when the original cannot be applied. It must address the same risk.

Examples include the following.

- A legacy application cannot run with a strict permission setting. Restrict network access to the application and monitor it closely.
- A device cannot support modern authentication. Isolate it on a dedicated network and log all access.
- A database setting cannot be changed. Add stricter application-layer checks and review logs daily.

A statement such as "business requirement" is not a compensating control. Name the alternative and verify it.

## Exception workflow

1. Identify the deviation.
2. Assess the risk.
3. Propose a compensating control.
4. Seek approval from the risk owner.
5. Set a review date.
6. Implement the compensating control.
7. Verify it works.
8. Review on schedule.
9. Close the exception when the baseline is met.

A common failure is step 8. Quarterly review keeps exceptions honest.

## Common mistakes

- Allowing exceptions with no expiry.
- Approving exceptions without a compensating control.
- Treating a temporary change as permanent.
- Correcting drift without finding its cause.
- Ignoring drift in cloud templates.

## Limitations

Drift detection produces false positives. A planned change may appear as drift until the baseline is updated. Keep baseline changes and observed changes in separate records so the cause is clear.

## Related notes

Read [[12-Control-04-Account-Management]], [[27-CIS-Benchmarks-Architecture]], [[28-Level-1-and-Level-2-Recommendations]], and [[34-CIS-Implementation-Workflow]]. For practice see `CIS-Controls/Labs/Configuration-Drift-Lab.md`.

## Detailed drift governance

### Classifying drift causes

A drift finding should be classified before action. Common categories follow.

- Unauthorized change. A person or process changed a setting without approval.
- Approved change with stale baseline. The baseline was not updated after an approved change.
- Tool conflict. Two management systems write different values.
- Product upgrade. The product changed defaults or moved the setting.
- Collection error. The tool misread the state.

Each category has a different fix. Treating a stale baseline as an incident wastes effort. Treating an unauthorized change as a stale baseline misses a security issue.

### Drift detection cadence

Critical settings deserve daily checks. Less critical settings can be checked weekly. A cloud environment may need continuous checks because resources appear and disappear quickly.

The detector itself needs monitoring. A collector that fails produces no findings. Track the number of systems reporting state and alert on a drop.

### Exception review workflow

A review meeting should answer four questions for each exception. Is the reason still valid? Is the compensating control working? Has the system changed? Can the baseline now be met?

A synthetic exception record follows.

```json
{
  "id": "synthetic-exception-001",
  "setting": "legacy-protocol-enabled",
  "reason": "lab device does not support modern protocol",
  "compensating_control": "isolated network and daily log review",
  "approver": "risk-owner",
  "review_due": "2026-12-27"
}
```

Values are synthetic. Use real records for production work.

### Closing the loop

When an exception is closed, update the baseline verification. Confirm that the setting now matches. Remove the exception from the active list but keep the history for audit.

### Advanced failure modes

Drift can be hidden by reporting design. A report that averages across assets can show compliance while a subset is wrong. Always report per asset class and per site.

Another failure mode is baseline sprawl. If every team creates its own baseline, there is no organization-wide standard. Keep a central standard with approved variations.

## References

- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [Ansible documentation](https://docs.ansible.com/) — Red Hat. Accessed 2026-11-27.
- [NIST SP 800-53 Revision 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [Python json documentation](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
