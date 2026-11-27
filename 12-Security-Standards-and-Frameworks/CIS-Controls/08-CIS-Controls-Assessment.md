---
title: CIS Controls Assessment
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - assessment
  - measurement
  - cis-csat
  - evidence
  - maturity
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/cis-controls-faq
  - https://cas.docs.cisecurity.org/en/latest/
  - https://github.com/CISecurity/CISControls_OSCAL
---

# CIS Controls Assessment

This note explains how to assess implementation of the CIS Controls. It covers assessment models, evidence, scoring, tools, and common failure modes. It uses CIS Controls v8.1 as the current version on 2026-11-27.

> [!info]+ Key idea
>
> Assessment turns a safeguard list into a measured result. A useful assessment states scope, method, evidence, and residual gaps. A number without those fields is not meaningful.

## Why assessment matters

Implementing a control and proving it are different tasks. A team may believe a safeguard is complete because a ticket was closed. An assessor may find that the setting applies to only half the assets. Assessment closes that gap.

Assessment serves several purposes.

- Internal improvement. A baseline shows where to invest next.
- Management reporting. Leaders need a clear view of risk.
- Customer evidence. A customer may ask how controls are implemented.
- Regulatory support. Controls evidence can support other frameworks.
- Verification after change. A new deployment may alter previous settings.

Each purpose needs a slightly different report. An internal working report can be technical. A leadership report should summarize outcomes and uncertainty.

## Assessment models

Several models can be used to describe maturity. A model gives consistent labels to varying states.

### A four-state model

A simple model uses four states.

1. Not implemented. No evidence exists.
2. Partially implemented. Some in-scope assets or classes are covered.
3. Implemented. All in-scope items are covered.
4. Verified. Implementation has been independently checked.

The distinction between implemented and verified is important. Self-reporting often stops at implemented. Verification adds an independent check.

### A percentage model

Some tools compute a percentage of implemented safeguards. A percentage is easy to read but easy to misuse. A team can reach 90 percent while missing the safeguards that block the most common attacks. Always pair a percentage with the list of missing items.

> [!note]+ Weighting
>
> Not all safeguards have equal value. A simple average treats them as equal. A risk-weighted view gives more attention to safeguards on common attack paths.

## What CIS provides

CIS publishes tools and specifications that support consistent assessment.

- CIS CSAT is the CIS Controls Self Assessment Tool. It helps an organization assess implementation of the Controls.
- The CIS Controls Assessment Specification, abbreviated CAS, was released in 2020. It defines what should be measured so that tools measure safeguards in a uniform way.
- CIS-CAT Lite and CIS-CAT Pro Assessor assess conformance to CIS Benchmarks and show alignment with some Controls.
- The CIS Controls OSCAL repository provides machine-readable serializations. OSCAL stands for Open Security Controls Assessment Language.

A key distinction: CSAT measures Controls implementation. CIS-CAT measures Benchmark conformance. They are complementary.

## Evidence design

Evidence is the record that a safeguard was performed. Good evidence is specific and repeatable.

### Properties of strong evidence

1. Dated. The record shows when the state was observed.
2. Scoped. The record names the systems or data covered.
3. Attributable. The record names who or what produced it.
4. Reproducible. Another person can collect the same evidence.
5. Tamper resistant. The record cannot be silently changed.

A configuration export with a timestamp, host list, and tool version is strong. A handwritten note saying "done" is weak.

### Evidence types

| Type | Example | Strength |
|---|---|---|
| Policy document | Approved access control policy | Shows intent only |
| Configuration export | Firewall rule set with timestamp | Shows a technical state |
| Log sample | Authentication logs for one week | Shows operation over time |
| Ticket record | Change request with approval | Shows process |
| Test result | Restore test report | Shows capability |
| Interview note | Analyst describes alert triage | Supporting, not primary |

Use at least one technical or test artifact for each technical safeguard. Policies alone do not prove implementation.

## Assessment workflow

The diagram shows a practical workflow.

```mermaid
flowchart TD
  A["Define scope and group"] --> B["Build safeguard register"]
  B --> C["Map each safeguard to evidence"]
  C --> D["Collect artifacts"]
  D --> E["Score each safeguard"]
  E --> F["Review gaps with owners"]
  F --> G["Write the report"]
  G --> H["Schedule reassessment"]
  H --> B
```

The loop at the end is essential. An assessment is a snapshot. Without a repeat schedule, the snapshot becomes misleading.

## Practical scoring script

The following Python script scores safeguards from synthetic evidence records. It reports partial coverage explicitly.

```python
#!/usr/bin/env python3
"""Score synthetic CIS safeguard evidence records."""
from typing import Dict, List

RECORDS: List[Dict[str, object]] = [
    {"theme": "inventory", "scope_total": 5, "scope_covered": 5, "verified": True},
    {"theme": "logging", "scope_total": 8, "scope_covered": 5, "verified": False},
    {"theme": "recovery", "scope_total": 3, "scope_covered": 0, "verified": False},
]

def status(record):
    covered = int(record["scope_covered"])
    total = int(record["scope_total"])
    if covered == 0:
        return "not implemented"
    if covered < total:
        return "partially implemented"
    return "verified" if record["verified"] else "implemented"

if __name__ == "__main__":
    for record in RECORDS:
        ratio = int(record["scope_covered"]) / int(record["scope_total"])
        print(f"{record['theme']:>10} {ratio:6.1%} {status(record)}")
```

Purpose. The script converts coverage counts into honest states. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. `status` first checks zero coverage, then partial coverage, then full coverage with verification. Execution. Save as `score.py` and run `python3 score.py`. Expected output. `inventory 100.0% verified`, `logging  62.5% partially implemented`, `recovery   0.0% not implemented`. Error handling. Division by zero would fail on a record with total zero. Production code should validate. Security considerations. Synthetic data only. Limitations. The script does not judge evidence quality. A high coverage count can still be wrong. Validation. Add a record with full coverage and `verified` false, then confirm it reports implemented. Code status: NOT_TESTED.

## Reporting results

A report should answer several questions.

1. What version of the Controls was assessed?
2. Which Implementation Group was selected?
3. What scope was in scope?
4. What method was used?
5. What evidence was collected?
6. Which safeguards are complete, partial, or missing?
7. What residual risk remains?
8. When will the next assessment occur?

A report that omits scope is hard to interpret. "Control 4 implemented" means little without knowing whether it covers servers, desktops, and cloud workloads.

### Visualizing coverage

A simple table often works better than a chart.

| Control | Status | Gaps | Next action |
|---|---|---|---|
| 1 | Verified | None | Reassess quarterly |
| 2 | Partial | Cloud workloads | Add discovery source |
| 7 | Implemented | Not verified | Independent check |
| 8 | Partial | Network devices | Configure forwarding |

The table is synthetic. It shows how to pair a status with a concrete next action.

## Advanced assessment topics

### Sampling

An assessor may sample assets instead of checking all of them. Sampling is valid if it is representative and documented. A sample drawn only from headquarters will miss remote sites. Record the sampling method.

### Continuous assessment

Point-in-time assessment is being replaced by continuous control monitoring. Tools collect configuration and log data on a schedule. The register updates automatically. This reduces staleness but increases tool complexity.

### Mapping to other frameworks

A safeguard may support several frameworks. Store one evidence artifact and link it to several requirements. Avoid duplicating the artifact. Label the mapping as official or analytical. Official mappings come from CIS or the other standards body. Analytical mappings are interpretations.

### Assessor independence

Self-assessment is useful for improvement. External assessment is stronger for assurance. An external assessor should have access to raw evidence, not only a summary. Independence reduces the risk of optimistic scoring.

## Common mistakes

- Scoring a safeguard as complete from a policy alone.
- Ignoring partial scope.
- Reporting a percentage without the gap list.
- Treating a tool output as proof of effectiveness.
- Skipping the reassessment schedule.
- Mixing CIS Controls scores with Benchmark scores.

## Limitations

This note describes general assessment practice and public CIS resources. The official CAS document defines the authoritative measurement model. This vault does not reproduce it. The Python script uses synthetic data and does not implement CAS.

## Related notes

Read [[06-Safeguards-and-Asset-Types]] for scope and evidence. Read [[07-Implementation-Groups]] for group selection. Read [[33-Configuration-Drift-and-Exceptions]] for drift. Read [[34-CIS-Implementation-Workflow]] for the workflow.

## Assessment in depth

### Designing an assessment question set

A good assessment starts with questions that can be answered with evidence. Weak questions invite opinions. The table shows a transformation.

| Weak question | Better question | Evidence |
|---|---|---|
| Do we manage assets? | Can we list active assets with owner and last seen? | Register export |
| Are logs reviewed? | Were alerts reviewed on each workday in the last month? | Review log |
| Is data protected? | Are classified stores encrypted and access logged? | Config and log sample |
| Is recovery ready? | Did the last restore meet RTO and RPO? | Restore test report |

Each better question names an observable state. An assessor can answer it by reading an artifact.

### Sampling and coverage

An assessor may not check every asset. Sampling is acceptable when it is representative and documented. A sample drawn from one office or one platform is not representative. A sample should cover each asset class and each location.

Coverage should be reported separately from conformance. Coverage says what portion of the population was examined. Conformance says what portion of the examined items passed. A report with 100 percent conformance on a 5 percent sample is not a strong result.

### Evidence chain and tamper resistance

An evidence chain records how an artifact was collected and handled. It includes the collector, the time, the method, and any transfers. A hash can prove that a file was not changed after collection.

A practical chain for a configuration export follows.

1. The analyst records the host list and tool version.
2. The analyst exports the configuration to a file.
3. The analyst computes a hash and writes the time.
4. The file is stored in a controlled folder.
5. The register links to the file and the hash.

This process is more work than a screenshot. It also survives challenge.

### Interpreting a low score

A low score is useful only if it points to action. When a result is low, ask three questions. Is scope correct? Is evidence current? Is the gap real?

A low score caused by missing evidence is different from a low score caused by a missing control. The first is a documentation problem. The second is a security problem. Both need work, but the urgency differs.

### Reporting to different audiences

An engineer wants a gap list with host names and settings. A manager wants a trend and the top three risks. A customer wants assurance that requirements are met. One report rarely serves all three.

A layered report works best. The main body summarizes scope, method, and results. An appendix holds the gap list and evidence links. A short executive section names the most important gaps and proposed actions.

### Continuous assessment

Point-in-time assessment is giving way to continuous monitoring. Tools evaluate settings on a schedule and update the register. The benefit is freshness. The cost is complexity and false alerts.

A hybrid model is common. Automated checks run daily. A formal assessment runs quarterly with human review. The automated results feed the formal report. This reduces the effort of evidence collection without removing judgment.

## References

- [CIS Controls FAQ](https://www.cisecurity.org/controls/cis-controls-faq) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Assessment Specification](https://cas.docs.cisecurity.org/en/latest/) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls OSCAL repository](https://github.com/CISecurity/CISControls_OSCAL) — Center for Internet Security. Accessed 2026-11-27.
- [CIS CSAT](https://csat.cisecurity.org/) — Center for Internet Security. Accessed 2026-11-27.
- [CIS-CAT Pro Assessor](https://www.cisecurity.org/cybersecurity-tools/cis-cat-pro) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
