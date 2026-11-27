---
title: Level 1 and Level 2 Recommendations
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-benchmarks
  - level-1
  - level-2
  - hardening-levels
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/cis-benchmarks
  - https://www.cisecurity.org/controls/v8-1
---

# Level 1 and Level 2 Recommendations

This note explains the two grading levels used in CIS Benchmarks. It describes how to choose a level, how to test a change, and how to document exceptions. Version 8.1 of the CIS Controls is current on 2026-11-27.

> [!info]+ Key idea
>
> Level 1 Benchmark recommendations are practical and low impact. Level 2 recommendations are stricter and may reduce functionality. Start with Level 1, then adopt selected Level 2 items after testing.

## Why levels exist

A Benchmark contains many recommendations. Some are safe to apply almost everywhere. Others change behavior in ways that can break applications. If a guide treated every setting as equal, teams would either apply everything and break systems or ignore the guide.

Levels solve this. They separate recommendations by operational impact. A team can make a deliberate choice about how far to go.

> [!important]+ No standard text here
>
> This note describes levels in original words. It does not reproduce Benchmark recommendations. Use official Benchmark documents for exact settings and rationale.

## Level 1

Level 1 recommendations are designed to be practical. CIS describes them as minimal and suitable for most environments. They usually have low operational impact.

Typical Level 1 themes include the following.

- Changing default passwords.
- Disabling unnecessary services.
- Setting basic password and lockout rules.
- Enabling audit logging.
- Restricting remote access to known users.
- Applying basic file permission rules.

A team can often apply Level 1 without a long testing cycle. Still, a lab pilot is wise.

## Level 2

Level 2 recommendations are stricter. They may reduce functionality or require careful planning.

Typical Level 2 themes include the following.

- Tightening permission sets further.
- Removing more services and components.
- Enforcing advanced authentication rules.
- Applying detailed audit policies.
- Restricting legacy protocols.
- Configuring advanced network settings.

Level 2 is not automatically better. A setting that blocks a required business process creates workarounds. Workarounds can weaken security more than the original setting.

## Comparison

| Property | Level 1 | Level 2 |
|---|---|---|
| Operational impact | Low | Moderate to high |
| Testing effort | Small | Larger |
| Typical first step | Yes | Later |
| Suitability | Most systems | Selected systems |
| Failure risk | Lower | Higher |
| Example theme | Disable unused service | Remove service package |

The table generalizes across Benchmarks. Each product guide defines its own levels.

## Choosing a level

A practical decision process follows.

1. Identify the product and version.
2. Choose the matching Benchmark.
3. Select the profile that matches the role.
4. Apply Level 1 in a lab.
5. Test business functions.
6. Deploy Level 1 broadly.
7. Select Level 2 items by risk.
8. Test each Level 2 item individually.
9. Document approved exceptions.
10. Review after product upgrades.

Step 8 matters. Applying Level 2 as a single batch makes it hard to identify which setting caused a problem.

```mermaid
flowchart TD
  A["Select Benchmark and profile"] --> B["Apply Level 1 in lab"]
  B --> C{"Business functions pass?"}
  C -->|"no"| D["Investigate and adjust"]
  C -->|"yes"| E["Deploy Level 1"]
  E --> F["Choose Level 2 candidates"]
  F --> G["Test each candidate"]
  G --> H{"Acceptable?"}
  H -->|"no"| I["Record exception"]
  H -->|"yes"| J["Deploy and monitor"]
  I --> J
  J --> F
```

The diagram shows an iterative approach. Exceptions are recorded rather than ignored.

## Relating levels to Implementation Groups

Implementation Groups and Benchmark levels are different ideas. IG1, IG2, and IG3 select safeguards for an organization. Level 1 and Level 2 grade settings inside a Benchmark.

A useful correlation exists. IG1 organizations often start with Level 1 Benchmark settings. Mature organizations may adopt selected Level 2 settings. This correlation is analytical, not an official rule.

## Practical decision script

The following Python example helps track level decisions for synthetic settings.

```python
#!/usr/bin/env python3
"""Track synthetic Benchmark level decisions."""
from typing import Dict, List

SETTINGS: List[Dict[str, object]] = [
    {"id": "syn-1", "level": 1, "approved": True},
    {"id": "syn-2", "level": 2, "approved": False, "reason": "breaks reporting agent"},
    {"id": "syn-3", "level": 2, "approved": True},
]

def summary(records):
    counts = {"level1": 0, "level2": 0, "exceptions": 0}
    for record in records:
        key = "level1" if record["level"] == 1 else "level2"
        if record["approved"]:
            counts[key] += 1
        else:
            counts["exceptions"] += 1
    return counts

if __name__ == "__main__":
    print(summary(SETTINGS))
```

Purpose. The script summarizes which synthetic settings are approved and which need exceptions. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. The function increments counters based on level and approval. Execution. Save as `level_summary.py` and run `python3 level_summary.py`. Expected output. `{'level1': 1, 'level2': 1, 'exceptions': 1}`. Error handling. The example assumes complete records. Security considerations. Synthetic data only. Limitations. The script does not judge whether an exception is justified. Validation. Approve syn-2 and confirm the exception count drops. Code status: NOT_TESTED.

## Exception handling

An exception is an approved deviation from a baseline. It should include the following.

- The setting and Benchmark version.
- The affected systems.
- The business reason.
- The compensating control.
- The approver.
- The review date.

An exception without a review date becomes permanent. A good program reviews exceptions quarterly.

> [!warning]+ Compensating controls need proof
>
> If a setting cannot be applied, name the alternative safeguard and verify it. "We accept the risk" is not a compensating control.

## Verification and monitoring

Verification asks whether applied settings persist. Use the assessment tool that matches the Benchmark. Store the report with a timestamp and scope.

Monitoring should watch four signals.

1. Level 1 compliance drops after a change.
2. A Level 2 setting is silently reverted.
3. Exception count grows.
4. Product version changes, invalidating the baseline.

## Common mistakes

- Applying Level 2 without a lab test.
- Treating levels as Implementation Groups.
- Ignoring exception expiry.
- Using a Benchmark for the wrong product version.
- Reporting a score without the scope.

## Limitations

Levels are guidance from the Benchmark authors. A specific environment may need a different split. The labels do not measure risk directly. A Level 1 setting could be more important than a Level 2 setting in a given threat model.

## Related notes

Read [[27-CIS-Benchmarks-Architecture]] for Benchmark structure. Read [[29-Linux-Benchmark-Hardening]] and [[30-Windows-Benchmark-Hardening]] for platform examples. Read [[33-Configuration-Drift-and-Exceptions]] for exceptions. Read [[12-Control-04-Account-Management]] for the linked Control.

## Level selection in practice

### Building a level decision record

A decision record prevents repeated arguments. It captures the setting, the chosen level, the test result, and the approver.

A synthetic record follows.

```json
{
  "setting": "synthetic-remote-login-restriction",
  "benchmark_level": 2,
  "test_result": "passed with lab application",
  "business_impact": "none observed",
  "approver": "system-owner",
  "review_due": "2027-02-27"
}
```

Values are illustrative. Use real records for actual work.

### When Level 2 is worth the effort

Level 2 settings often help in high-risk environments. A public-facing server, a system holding regulated data, and a jump host are good candidates. An isolated lab machine may not justify the effort.

The decision should consider the likelihood that the setting will be bypassed. A strict rule that users routinely work around gives less protection than a moderate rule that holds.

### Incremental adoption

A team can adopt Level 2 one setting at a time. Each setting gets a test window and a review. After a successful month, keep it. If problems appear, revert and document the exception.

Incremental adoption produces a stable baseline. A big-bang adoption produces a wave of tickets and exceptions.

### Levels and automation

A Benchmark level is a label in a document. An automated check must encode the same rule. A mismatch between the document and the check produces false results.

A useful practice is to store the rule identifier in the check script. When the Benchmark version changes, the team can find every check that needs review.

### Measuring adoption

Useful metrics include the following.

- Percentage of hosts meeting the chosen Level 1 profile.
- Number of Level 2 settings adopted.
- Number of Level 2 exceptions.
- Time from test to decision.
- Number of settings reverted after deployment.

A high revert rate suggests insufficient testing.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [CIS-CAT Lite](https://learn.cisecurity.org/cis-cat-lite) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [Implementation Group 1](https://www.cisecurity.org/controls/implementation-groups/ig1) — Center for Internet Security. Accessed 2026-11-27.
- [CIS-CAT Pro Assessor](https://www.cisecurity.org/cybersecurity-tools/cis-cat-pro) — Center for Internet Security. Accessed 2026-11-27.
