---
title: CIS Benchmarks Architecture
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Intermediate
tags:
  - cis-benchmarks
  - hardening
  - configuration
  - consensus
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/cis-benchmarks
  - https://www.cisecurity.org/controls/cis-controls-faq
---

# CIS Benchmarks Architecture

This note explains CIS Benchmarks: what they are, how they are built, and how they differ from CIS Controls. It covers benchmark structure, profiles, levels, assessment tools, and limitations.

> [!info]+ Key idea
>
> CIS Benchmarks are vendor-neutral configuration guides for specific products. The CIS Controls say what to achieve. The Benchmarks say how to harden a particular operating system, application, or device.

## What a CIS Benchmark is

A CIS Benchmark is a consensus-developed guide for securely configuring a specific product. CIS describes more than 100 vendor-neutral configuration guides. Topics include operating systems, middleware, applications, network devices, and cloud platforms.

Each Benchmark contains recommendations. A recommendation describes a setting and explains why it matters. Many recommendations include audit procedures and remediation steps. The exact format varies by Benchmark version.

Benchmarks are developed by communities of experts using a consensus process. Volunteers propose settings, test them, and discuss trade-offs. CIS publishes the result.

> [!important]+ Copyright boundary
>
> Benchmarks are published by CIS under specific terms. This vault explains the model in original words. It does not reproduce full recommendation text. Use the official Benchmark documents for exact settings.

## Controls versus Benchmarks

The distinction is fundamental.

| Property | CIS Controls | CIS Benchmarks |
|---|---|---|
| Question answered | What should we do? | How do we configure this product? |
| Scope | Organization-wide outcomes | One product or platform |
| Structure | 18 Controls and safeguards | Recommendations and profiles |
| Versioning used here | v8.1 | Per-product version |
| Main assessment tool | CIS CSAT | CIS-CAT Lite or Pro |
| Customization | Implementation Groups | Levels and profiles |

The two are complementary. A Benchmark helps implement several Controls at once. Control 4 is the most obvious link, because it covers secure configuration. Benchmarks also support Controls 5, 6, 7, 8, and others.

The CIS FAQ states that some CIS Controls are integrated into CIS-CAT to show alignment between Controls and Benchmark settings. That alignment is useful but not perfect. A Benchmark setting may support a safeguard partially.

## Architecture of a Benchmark

A Benchmark has several layers.

1. Product scope. The exact product, version, and platform.
2. Profiles. Recommended settings for common roles, such as a server or workstation.
3. Recommendations. Individual settings with rationale and audit steps.
4. Levels. Grading that marks a recommendation as Level 1 or Level 2.
5. Assessment guidance. Instructions or tooling to check the setting.

```mermaid
flowchart TD
  A["Product and version"] --> B["Profiles"]
  B --> C["Level 1 recommendations"]
  B --> D["Level 2 recommendations"]
  C --> E["Audit procedure"]
  D --> E
  E --> F["Assessment tool"]
  F --> G["Score and gap report"]
  G --> H["Remediation"]
  H --> B
```

The diagram shows the flow from product scope to remediation. The loop back to profiles reflects the need to re-evaluate after changes.

### Profiles

A profile is a subset of recommendations for a typical use. Common profiles include the following.

- Server profile. Settings for a machine that provides services.
- Workstation profile. Settings for a user desktop or laptop.
- Tiered profiles for specialized products.

A profile helps because not every setting fits every role. A server may not need a screen lock. A workstation may not need a service hardening rule.

### Levels

Level 1 recommendations are practical and low impact. They are intended to be usable with minimal disruption. Level 2 recommendations are stricter. They may reduce functionality or require more planning.

A team should start with Level 1. After testing, it can move selected Level 2 items into its standard. See [[28-Level-1-and-Level-2-Recommendations]].

## Assessment tools

CIS provides tools to check Benchmark conformance.

- CIS-CAT Lite is a free assessment tool for a limited set of Benchmarks.
- CIS-CAT Pro Assessor is a fuller tool for CIS members.
- CIS SecureSuite membership adds access to more resources.
- CIS Hardened Images are virtual images hardened to Benchmarks, available through cloud marketplaces.

A tool produces a score and a gap list. The score is useful for tracking. The gap list is what engineers act on.

> [!note]+ A score is not security
>
> A high Benchmark score means settings match a guide. It does not prove the system resists attacks. Pair Benchmark work with vulnerability management and testing.

## Benchmark lifecycle

A Benchmark follows a lifecycle similar to any other standard.

1. Community identifies a need for a product.
2. Volunteers draft recommendations.
3. The community tests and debates settings.
4. CIS publishes a version.
5. Users apply profiles and levels.
6. Assessors measure conformance.
7. The community updates the Benchmark as the product changes.

Product vendors change defaults between versions. A Benchmark for one operating system release may not fit another. Always match the Benchmark version to the product version.

## Practical model

The following Python example represents a synthetic Benchmark profile and computes a Level 1 score.

```python
#!/usr/bin/env python3
"""Compute a synthetic Level 1 Benchmark score."""
from typing import Dict, List

RECOMMENDATIONS: List[Dict[str, object]] = [
    {"id": "synthetic-r1", "level": 1, "pass": True},
    {"id": "synthetic-r2", "level": 1, "pass": False},
    {"id": "synthetic-r3", "level": 2, "pass": True},
]

def level_one(records):
    return [r for r in records if r["level"] == 1]

def score(records):
    selected = level_one(records)
    passed = sum(1 for r in selected if r["pass"])
    return passed, len(selected)

if __name__ == "__main__":
    passed, total = score(RECOMMENDATIONS)
    print(f"level1={passed}/{total} ({passed / total:.0%})")
```

Purpose. The script demonstrates a profile filter and a score. Prerequisites. Python 3.8 or newer. Dependencies. Standard library only. Installation. None. Explanation. `level_one` filters Level 1 items. `score` counts passing items and divides by the total. Execution. Save as `benchmark_score.py` and run `python3 benchmark_score.py`. Expected output. `level1=1/2 (50%)`. Error handling. A zero total would divide by zero. Production code should check. Security considerations. Synthetic data only. Limitations. Real Benchmark scoring has product-specific rules. Do not use this script as an assessment tool. Validation. Change r2 to pass and confirm the score reaches 100 percent. Code status: NOT_TESTED.

## Limitations

Benchmarks have known limits.

- They are product specific and change with product versions.
- Strict settings can break applications.
- They do not address every threat.
- A score can be gamed by excluding systems.
- Some products lack a Benchmark.

A team should treat a Benchmark as a baseline, not a destination. Control 4 also requires maintaining configuration, which means handling drift.

## Common mistakes

- Applying a workstation profile to a server.
- Moving straight to Level 2 without testing.
- Ignoring the product version.
- Reporting a Benchmark score as a Controls score.
- Never revisiting the baseline after an upgrade.

## Related notes

Read [[12-Control-04-Account-Management]] for the Control that Benchmarks most directly support. Read [[28-Level-1-and-Level-2-Recommendations]] for levels. Read [[29-Linux-Benchmark-Hardening]] and [[30-Windows-Benchmark-Hardening]] for platform practice. Read [[33-Configuration-Drift-and-Exceptions]] for maintenance.

## Benchmark operations in detail

### Selecting the right document

A Benchmark is tied to a product and often to a major version. Using the wrong guide produces settings that do not exist or that break the product. The selection step should be recorded in the register with the document name and date.

A synthetic selection record follows.

```json
{
  "product": "synthetic-server-os",
  "version": "9.x",
  "benchmark_version": "synthetic-v1",
  "profile": "server",
  "levels": [1],
  "owner": "platform-team"
}
```

Values are illustrative. Use real document identifiers in practice.

### Reading a recommendation

A Benchmark recommendation usually has a title, a rationale, an audit procedure, and a remediation procedure. The rationale explains the risk. The audit procedure explains how to check. The remediation procedure explains how to fix.

A team should read the rationale before applying the setting. A recommendation that does not address a real risk in the environment may not be worth the operational cost. Record the decision.

### Benchmarks and change management

Every setting change should pass through change management. The change record should name the Benchmark recommendation, the test result, and the approver. A change that fails testing becomes an exception with a compensating control.

### Combining Benchmarks

A system may need several Benchmarks. A database server needs an operating system guide and a database guide. The two guides may make conflicting recommendations. Resolve conflicts with a written internal standard.

### Benchmarks versus risk

A Benchmark treats all products of a type similarly. Risk is environment specific. A public web server and an isolated lab server need different priorities. Use the Benchmark as a baseline, then apply risk judgment above it.

### Reporting

A useful Benchmark report names the product version, the profile, the levels, the assessed population, and the date. A score without these fields is hard to interpret. Store the report with the evidence record for the related Control safeguards.

## References

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Benchmarks overview](https://www.cisecurity.org/cybersecurity-tools/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls FAQ](https://www.cisecurity.org/controls/cis-controls-faq) — Center for Internet Security. Accessed 2026-11-27.
- [CIS-CAT Lite](https://learn.cisecurity.org/cis-cat-lite) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Hardened Images](https://www.cisecurity.org/cis-hardened-images) — Center for Internet Security. Accessed 2026-11-27.
- [CIS SecureSuite](https://www.cisecurity.org/cis-securesuite) — Center for Internet Security. Accessed 2026-11-27.
