---
title: "Confidence Rating Lab"
aliases:
  - Confidence Rating Practical
  - Rating Findings Lab
tags:
  - osint
  - reporting
  - lab
  - analysis
type: lab
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Confidence Rating Lab

> [!info]+ Key idea
>
> In this lab you apply a confidence rule set to a set of synthetic findings. You compare reliability, independence, and alternatives, then write the reason beside each level. The goal is consistent, defensible confidence, not impressive numbers.

This lab practises [[Confidence-Assessment]] and [[Source-Reliability-Reporting]]. It uses invented data only and contacts no network service. Do not rate claims about private individuals.

> [!warning]+ No fabricated certainty
>
> Do not use percentages. Do not raise a level because a claim supports a preferred answer. Every confidence level in this lab must have a written reason and at least one alternative considered.

## Objective

By the end of this lab you will be able to do five things. First, define a three-level confidence scale in writing. Second, apply a rule set to synthetic source data. Third, record at least two alternatives for each finding. Fourth, write a reason and a disconfirming condition for each level. Fifth, review the results for overconfidence and consistency.

The deliverable is a confidence register with reasons that another student can check.

## Difficulty

Beginner to intermediate. You need basic Python and careful reading. No API keys or live collection are needed.

Estimated time: 60 to 90 minutes.

## Prerequisites

Confirm the following.

1. Python 3.11 or newer with the standard library.
2. You have read [[Confidence-Assessment]], [[Source-Reliability-Reporting]], and [[Corroboration-Reporting]].
3. You have an access-controlled lab folder.
4. You understand the five evidence classes in [[Evidence-Records]].
5. You have a research question with an identifier from [[Research-Questions-Reporting]].

## Required Tools

| Tool | Purpose | Notes |
|---|---|---|
| Python 3 | Apply the rule set and export a register | Standard library only |
| A text editor | Write reasons and alternatives | Any editor works |
| A terminal | Run the script | Bash or PowerShell |
| SHA-256 tool | Hash the register | `sha256sum` or `Get-FileHash` |

All examples use synthetic values and no network access.

## Environment Setup

Create the lab folder.

```bash
mkdir -p ~/osint-lab/confidence-lab/{data,exports}
chmod 700 ~/osint-lab/confidence-lab
```

Activate a research virtual environment if you have one. Keep the folder outside personal cloud sync. Record the start time in UTC. See [[Investigator-OPSEC]].

## Scope and Authorization

Write a scope statement with four parts.

1. Target: synthetic findings about `osint-lab.example`.
2. Activity: rating confidence with a written rule set.
3. Forbidden activity: rating claims about private people, using percentages, and changing levels without a dated reason.
4. Stop condition: stop if a finding has no evidence, because it is not a finding.

> [!important+] Synthetic values
>
> Every source, claim, and rating below is invented for practice. Do not treat any printed level as a real assessment of a real system. The purpose is to train consistency.

## Procedure

1. Write definitions for high, moderate, and low confidence in your own words.
2. Write the rule set you will use. State the base level, the corroboration adjustment, and the alternatives adjustment.
3. Create at least four synthetic findings with source IDs and reliability levels.
4. For each finding, decide whether support is independent. Write why.
5. List at least two alternatives for each finding.
6. Apply the rule set in Python and record the level.
7. Write a reason sentence and a disconfirming condition for each finding.
8. Review the results for overconfidence and for inconsistent treatment of similar findings.
9. Export the register to JSON and hash the file.
10. Write a short note on one case where you changed a level and why.

Keep the original ratings. If you change one, add a dated revision instead of overwriting it. See [[Investigation-Planning-Reporting]].

## Commands and Code

### Define the scale and rule set

Objective: make the rule set explicit before applying it.

Dependencies: Python 3.11 or newer, standard library only.

```python
LEVELS = ["low", "moderate", "high"]

DEFINITIONS = {
    "high": "Reliable independent sources agree and no reasonable alternative fits",
    "moderate": "Sources agree but alternatives remain or corroboration is limited",
    "low": "One weak source supports the claim, or evidence is incomplete",
}

RULE_SET = [
    "Start from the weakest supporting source reliability",
    "Raise one level when two or more independent sources agree",
    "Do not raise for sources that share an origin",
    "Lower one level when a reasonable alternative fits equally well",
    "Cap at moderate when the claim depends on inference",
]

for level, meaning in DEFINITIONS.items():
    print(level, ":", meaning)
```

The definitions are written before any rating. This prevents a level from being chosen to match a preferred answer. See [[Confidence-Assessment]].

### Apply the rule set

```python
RANK = {"unknown": 0, "low": 0, "moderate": 1, "high": 2}

def base_from(reliabilities: list[str]) -> str:
    return LEVELS[min(RANK.get(level, 0) for level in reliabilities)]

def rate(reliabilities, independent_agreement, alternatives_fit, inferred=False):
    idx = LEVELS.index(base_from(reliabilities))
    if independent_agreement:
        idx = min(idx + 1, len(LEVELS) - 1)
    if alternatives_fit:
        idx = max(idx - 1, 0)
    if inferred:
        idx = min(idx, LEVELS.index("moderate"))
    return LEVELS[idx]
```

Key functions: `base_from` uses the weakest source, which is a conservative choice. `rate` applies the two adjustments and an inference cap. `min` and `max` keep the value inside the scale. The function does not judge independence; a human supplies that decision. See [[Source-Reliability-Reporting]] for how reliability is assigned.

Input: reliability levels and flags. Output: a confidence word. Code validation for this example is NOT_TESTED in this environment.

### Build the register

```python
cases = [
    {
        "finding_id": "F-001",
        "statement": "A lab host name appears in two independent public sources",
        "reliabilities": ["high", "high"],
        "independent": True,
        "alternatives_fit": True,
        "inferred": False,
        "alternatives": ["stale certificate", "historical use"],
        "reason": "Independent agreement, but sources show records rather than live service",
        "disconfirming": "A current response from the host would support current service",
    },
    {
        "finding_id": "F-002",
        "statement": "A blog post describes the lab host as old",
        "reliabilities": ["low"],
        "independent": False,
        "alternatives_fit": True,
        "inferred": False,
        "alternatives": ["the writer copied a log entry", "the writer guessed"],
        "reason": "One low reliability source with no independent support",
        "disconfirming": "A dated first-hand record would raise confidence",
    },
    {
        "finding_id": "F-003",
        "statement": "The lab host is likely a legacy test system",
        "reliabilities": ["high", "high"],
        "independent": True,
        "alternatives_fit": True,
        "inferred": True,
        "alternatives": ["current service with unusual name", "stale certificate"],
        "reason": "Interpretation depends on inference and alternatives fit",
        "disconfirming": "Evidence of current production use would refute this",
    },
    {
        "finding_id": "F-004",
        "statement": "Two pages repeat the same certificate entry",
        "reliabilities": ["high", "high"],
        "independent": False,
        "alternatives_fit": False,
        "inferred": False,
        "alternatives": ["both quote one log entry"],
        "reason": "Shared origin, so the second page is not corroboration",
        "disconfirming": "Proof of a second origin would raise confidence",
    },
]
```

F-004 is the key teaching case. Two pages look like two sources, but they share an origin. The rule set must not raise confidence. See [[Corroboration-Reporting]].

### Rate, export, and hash

```python
import json
from pathlib import Path

results = []
for case in cases:
    level = rate(case["reliabilities"], case["independent"],
                 case["alternatives_fit"], case["inferred"])
    results.append({
        "finding_id": case["finding_id"],
        "statement": case["statement"],
        "confidence": level,
        "reason": case["reason"],
        "alternatives": case["alternatives"],
        "disconfirming": case["disconfirming"],
    })

work = Path.home() / "osint-lab" / "confidence-lab" / "exports"
work.mkdir(parents=True, exist_ok=True)
path = work / "confidence.json"
path.write_text(json.dumps(results, indent=2, sort_keys=True), encoding="utf-8")
for result in results:
    print(result["finding_id"], result["confidence"], "-", result["reason"])
print("wrote", path.name)
```

Key functions: the loop applies the rule set to each case, `json.dumps` writes a stable register, and the print shows a compact review. All statements are synthetic.

```bash
sha256sum ~/osint-lab/confidence-lab/exports/confidence.json
```

Record the digest and UTC time. PowerShell users can use `Get-FileHash -Algorithm SHA256`. See [[Hashing-Collected-Files]].

### Review for overconfidence

```python
OVERCONFIDENT = ["clearly", "definitely", "proven", "obviously"]
for result in results:
    hits = [w for w in OVERCONFIDENT if w in result["statement"].lower()]
    print(result["finding_id"], hits or "no overconfidence words")
```

This simple check flags language that often hides certainty. A human must still read the reasons. Limit: the check cannot detect an unjustified level expressed in calm words.

## Expected Output

Produce five artefacts.

1. A written definition of high, moderate, and low confidence.
2. A written rule set with five rules.
3. The `confidence.json` register with four rated findings.
4. A digest of the register recorded in your notebook.
5. A short note on one case where you changed a level and why.

A rated finding should follow this shape. Values are illustrative structure only.

| Field | Content |
|---|---|
| Finding ID | Stable identifier such as F-001 |
| Statement | Short answer to a question |
| Confidence | High, moderate, or low |
| Reason | Why that level |
| Alternatives | At least two plausible explanations |
| Disconfirming | Evidence that would change the level |

All statements and levels in this lab are synthetic. Any printed level is an output of the example rule set on invented data, not a real assessment. Code validation is NOT_TESTED in this environment.

## Interpretation

F-001 should be moderate. Two independent sources agree, but a reasonable alternative fits, so the raise and the lower adjustment cancel. This is a common and healthy result. See [[Confidence-Assessment]].

F-002 should be low. One low-reliability source with no independent support cannot carry a stronger level. The alternatives are plausible. Do not raise it because the statement sounds reasonable.

F-003 should be capped at moderate because it is an assessment, not a direct observation. Even with strong sources, an interpretation cannot claim high confidence when alternatives fit. See [[Analytical-Assessments]].

F-004 should stay at the base level. Two pages that quote one log entry share an origin. Counting them as independent would inflate confidence. This is the most important case in the lab. See [[Corroboration-Reporting]].

A confidence level is meaningful only with its reason. If two students apply the same rule set but disagree, the reasons show where they differ. That is a productive disagreement, not a failure. See [[Findings-Writing]].

## Limitations

The rule set is a teaching tool. It is not an official analytical standard and it does not produce truth. It makes reasoning visible and consistent. A professional organisation may use a different scale. See the Admiralty code reference and the analytic standards in the reference list.

The synthetic cases are simple. Real evidence is messier, and independence can be hard to trace. A rule set cannot tell whether two providers share an upstream dataset. A human must investigate that. See [[Source-Reliability-Reporting]].

No percentages are used. A percentage would imply a precision that the evidence does not support. See [[Confidence-Assessment]].

Privacy remains a limit. Do not apply this exercise to claims about private people. See [[Privacy-Protection-OSINT]].

The four cases are also simpler than real work. Independence is clear-cut in the examples, while real providers often share upstream data in ways that are hard to trace. Record independence as unknown when you cannot establish it, and do not let the rule set raise confidence on an unknown value. Write that choice in the reason field so a reviewer can see it.

## Cleanup

1. Delete the register and script outputs if no longer needed, or archive them in the access-controlled folder.
2. Confirm the recorded digest matches if you keep the file.
3. Remove the folder from any sync service if you added it by mistake.
4. Close the research profile if you opened one.
5. Record which case was hardest to rate and why.
6. Do not share the register containing personal data of any kind.

## Review Questions

1. Why did you define the scale before rating any finding?
2. Why was F-004 not raised for having two supporting pages?
3. Why was F-003 capped at moderate?
4. What alternative did you consider for F-001, and how did it affect the level?
5. Why did you avoid percentages?
6. What does the disconfirming condition add to the record?
7. What would you change in the rule set for a real report?

## References

- [Admiralty code](https://en.wikipedia.org/wiki/Admiralty_code) — Wikipedia. Accessed 2026-11-27.
- [FM 2-22.3 — Human Intelligence Collector Operations](https://irp.fas.org/doddir/army/fm2-22-3.pdf) — US Army. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final) — NIST. Accessed 2026-11-27.
- [Google Search Central documentation](https://developers.google.com/search/docs) — Google. Accessed 2026-11-27.
- [Python 3 documentation — json](https://docs.python.org/3/library/json.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — pathlib](https://docs.python.org/3/library/pathlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [Python 3 documentation — hashlib](https://docs.python.org/3/library/hashlib.html) — Python Software Foundation. Accessed 2026-11-27.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-27.
