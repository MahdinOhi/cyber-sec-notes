---
title: CIS Controls History and Versions
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Beginner
tags:
  - cis-controls
  - version-history
  - standards-evolution
  - v8.1
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/v8-1
  - https://www.cisecurity.org/controls/v8
  - https://www.cisecurity.org/controls/v7-1
---

# CIS Controls History and Versions

This note traces the history of the CIS Controls from their origin in 2008 to version 8.1, the current release on 2026-11-27. It explains why the structure changed, what version 8.1 added, and how a team should handle migration and version claims.

> [!info]+ Key idea
>
> The CIS Controls grew from a community effort in 2008 into a prioritized set of 18 Controls. Version 8.1 is an iterative update to version 8 that adds alignment with NIST CSF 2.0, revised asset classes, and clearer safeguard descriptions.

## Origins in 2008

The CIS Controls were developed starting in 2008. The official FAQ describes an international grass-roots consortium. Companies, government agencies, institutions, and individuals took part. The group included cyber analysts, vulnerability finders, solution providers, users, consultants, policymakers, executives, academics, and auditors.

The motivation was practical. Security teams needed a short list of actions that stop real attacks. Large compliance documents were hard to use as a starting point. The consortium pooled first-hand experience from incidents and operations. Members agreed on actions that appeared to stop the majority of attacks they observed.

The early Controls were known as the SANS Critical Security Controls because the SANS Institute helped develop them. stewardship later moved to the Center for Internet Security. This history explains why older documents and training material may use different names for the same family of controls.

> [!note]+ Community process
>
> CIS states that the Controls are updated through an informal community process. Practitioners from government, industry, and academia contribute technical understanding. The result is reviewed and published by CIS. This is different from a formal standards body with published voting rules.

## Why version numbers matter

A version number tells the reader which safeguard set, mappings, and asset classes apply. Security notes, audit reports, and tools should state the version they use. A control that existed in version 7 may have moved or changed in version 8. A team that mixes versions can produce misleading evidence.

The main releases relevant to this module are:

- Version 6. A structure of 20 Critical Security Controls with numbered sub-controls.
- Version 7. A revision that refined the 20 Controls and added more sub-controls.
- Version 7.1. A maintenance release with updated mappings and supporting material.
- Version 8. A major restructuring to 18 Controls with safeguards and Implementation Groups.
- Version 8.1. The current iterative update to version 8.

The shift from 20 Controls to 18 is the most visible change. The older 20-control model grouped topics differently. For example, earlier versions separated wireless access control and boundary defense into their own Controls. Version 8 folded related topics into broader Controls such as Network Infrastructure Management and Network Monitoring and Defense.

### Comparison of major versions

| Version | Control count | Key structural feature | Status in 2026 |
|---|---:|---|---|
| v6 | 20 | Early sub-control numbering | Historical |
| v7 | 20 | Refined sub-controls and mappings | Historical |
| v7.1 | 20 | Maintenance release and guides | Historical |
| v8 | 18 | Safeguards plus Implementation Groups | Superseded by v8.1 |
| v8.1 | 18 | Updated mappings, asset classes, and glossary | Current |

Readers should treat version 8 and version 8.1 as closely related but not identical. The Control names and numbers stayed stable. Supporting details changed.

## What changed in version 8

Version 8 was a redesign rather than a small edit. The official material describes a few central ideas.

First, the Controls became more outcome focused. Each Control describes what an organization should achieve. The safeguards underneath describe the actions that produce the outcome. This made the list shorter and easier to remember.

Second, Implementation Groups were introduced. IG1, IG2, and IG3 let an organization choose a starting subset of safeguards. IG1 focuses on essential cyber hygiene. This solved a common problem: a small team could not tell which of hundreds of sub-controls to do first.

Third, asset classes were revised. Version 8 places more emphasis on hybrid environments. It covers end-user devices, servers, network devices, Internet of Things devices, and cloud assets. It also addresses the software supply chain and service providers.

Fourth, the structure supports better mapping. CIS published maps to NIST CSF, NIST SP 800-53, ISO 27001, PCI DSS, and other documents. The goal was coexistence with existing frameworks, not replacement.

## What changed in version 8.1

Version 8.1 is an iterative update to version 8. The official v8.1 page states that it includes updated alignment to evolving industry standards, revised asset classes and safeguard descriptions, and the addition of the Govern security function introduced in NIST CSF 2.0.

CIS describes three design principles for the revision.

1. Context. The update adds examples and explanations so safeguards have clearer scope and practical applicability.
2. Coexistence. The Controls align with other major frameworks where practical while keeping their unique features.
3. Consistency. The update preserves continuity for existing users, with little to no change expected.

### Specific v8.1 changes

The official page lists several concrete changes.

- NIST CSF function mappings were realigned to match CSF 2.0. CSF 2.0 added Govern alongside Identify, Protect, Detect, Respond, and Recover.
- New and expanded glossary definitions were added for reserved words such as plan, process, and sensitive data.
- Asset classes were revised and mapped to safeguards.
- Minor typographical errors in safeguard descriptions were fixed.
- A few short safeguard descriptions were clarified.

The download package includes a PDF, an Excel file, a change log, and Implementation Group files. Translations in French and Italian are listed. A team that needs exact wording should use the official download.

> [!important]+ Version claim discipline
>
> On 2026-11-27 the CIS website presents v8.1 as current and links v8 and v7.1 as previous versions. Do not describe v9 or any later release as current without checking the official site again.

## Mapping across versions

An organization migrating from v7.1 to v8.1 cannot simply keep the old numbers. The following table shows common topic shifts in original words. It is an analytical summary, not an official crosswalk.

| Topic in older versions | Where it sits in v8.1 |
|---|---|
| Inventory of devices and software | Controls 1 and 2 |
| Secure configurations | Control 4 |
| Vulnerability assessment and remediation | Control 7 |
| Administrative privilege control | Controls 5 and 6 |
| Audit log maintenance and analysis | Control 8 |
| Boundary defense and network device management | Controls 12 and 13 |
| Data protection and need-to-know | Controls 3 and 6 |
| Malware defenses | Control 10 |
| Data recovery | Control 11 |
| Awareness and skills | Control 14 |
| Application security | Control 16 |
| Incident response | Control 17 |
| Penetration testing and red team exercises | Control 18 |
| Service provider and supply chain topics | Control 15 |

This table helps a reader find a topic. It does not replace the official migration material. Some older sub-controls split across several v8.1 safeguards.

## A migration workflow

Teams that move between versions should follow a deliberate process. The diagram shows a practical sequence.

```mermaid
flowchart TD
  A["Record the current version"] --> B["Export the existing control register"]
  B --> C["Read the official change log"]
  C --> D["Map old topics to new Controls"]
  D --> E["Flag split and merged items"]
  E --> F["Reassess safeguard status"]
  F --> G["Update evidence references"]
  G --> H["Publish the new register"]
```

The diagram emphasizes two steps people often skip: reading the change log and flagging split items. A split item is one old sub-control that became several new safeguards. If a team marks all of them complete from one piece of evidence, the register will overstate coverage.

## Practical version tracking

A small script can keep a register honest about versions. The example below validates that every record names the expected version. It uses synthetic data.

```python
#!/usr/bin/env python3
"""Check that synthetic control records name the expected CIS version."""
from typing import List, Dict

EXPECTED = "v8.1"

def check_version(records: List[Dict[str, str]]) -> List[str]:
    problems = []
    for index, record in enumerate(records, start=1):
        actual = record.get("version", "<missing>")
        if actual != EXPECTED:
            problems.append(f"row {index}: expected {EXPECTED}, found {actual}")
    return problems

SAMPLE = [
    {"control": "1.1", "version": "v8.1"},
    {"control": "4.2", "version": "v8"},
    {"control": "7.3"},
]

if __name__ == "__main__":
    issues = check_version(SAMPLE)
    if issues:
        for issue in issues:
            print(issue)
    else:
        print("all records use the expected version")
```

Purpose. The script finds records that use a stale or missing version. Prerequisites. Python 3.8 or newer. Dependencies. None beyond the standard library. Installation. Save the file and run it. Explanation. `check_version` loops through a list of dictionaries. It compares the `version` field to a constant. Missing fields are reported as `<missing>`. Execution. Run `python3 version_check.py`. Expected output. Two lines: one for row 2 with `v8`, and one for row 3 with `<missing>`. Error handling. The example uses `.get` so a missing key does not crash the loop. Security considerations. No secrets or external calls. Limitations. The script checks a string only. It does not verify that a stated version is factually current. Validation. Change `EXPECTED` to `v8` and confirm row 2 stops appearing. Code status: NOT_TESTED.

## Limitations and research notes

Version research has limits. CIS provides the full document through a registration download. Automated fetches can see the public summary pages but not always the document text. This module therefore explains concepts in original words and avoids quoting the full text. It also avoids assigning numeric safeguard identifiers that have not been verified from the official document.

A second limit concerns dates. A framework can release a new version at any time. The claim "v8.1 is current" is tied to the verification date 2026-11-27. A reader in a later period should recheck the official version page.

A third limit concerns mappings. Mappings between versions are analytical. CIS publishes official migration and mapping material. Use that material when accuracy matters, such as an audit.

## Common mistakes

- Copying sub-control numbers from version 7 into a v8.1 report.
- Claiming that version 8.1 changed all 18 Control numbers. It did not.
- Assuming translations have identical wording to the English release.
- Treating a summary note as a substitute for the official change log.
- Forgetting to update evidence references after migration.

## Related notes

Read [[01-CIS-Controls-Introduction]] for the purpose of the Controls. Read [[05-CIS-Controls-v8.1-Architecture]] for the v8.1 structure. Read [[06-Safeguards-and-Asset-Types]] for safeguards and asset classes. Read [[07-Implementation-Groups]] for IG1, IG2, and IG3. Read [[08-CIS-Controls-Assessment]] for measurement.

## Practical study of version differences

### Reading a change log like an implementer

A change log is not merely a list of edits. For an implementer it is a map of work that must be redone. When a safeguard description is clarified, evidence that once seemed adequate may no longer satisfy the new wording. When an asset class is revised, a scope statement may need widening. When a function mapping changes, a cross-framework matrix must be updated.

A useful change review answers four questions for every entry. Does the wording change the action required? Does it change the assets in scope? Does it change the evidence needed? Does it change a mapping used in reporting? If the answer to any question is yes, the register entry should be reopened.

Version 8.1 provides a good example. The realignment of NIST Cybersecurity Framework function mappings to CSF 2.0 did not change safeguard actions. It did change the labels used in cross-framework reports. A team that reports to leadership using functions had to revise its dashboard even though technical work was unchanged.

### Legacy labels in older material

Older training material uses labels that no longer match official Control names. Examples include wireless access control, boundary defense, and account monitoring as standalone topics. A reader may find a note or a tool report that refers to a Control number with a different name.

The safe response is to check the official version page and the official Control list. Do not assume that a number always means the same thing across versions. In this module, files that carry legacy labels include a naming note so the reader can find the official Control by number.

### Migrating evidence

Evidence migration is more work than register migration. A scan report from the old version may reference sub-control identifiers that no longer exist. A mapping table may point to a requirement that moved. A reviewer can still use the report as historical evidence, but it should not be presented as current.

A practical approach keeps three records per item.

1. The original evidence with its version label.
2. The mapping to the new safeguard theme.
3. A note stating whether the evidence still satisfies the current requirement.

This approach preserves history without claiming false continuity.

### A worked migration example

A synthetic organization used version 7.1. It had a spreadsheet of sub-controls with a column for status. It also had a folder of scan reports named after sub-control numbers.

The team first exported the spreadsheet. It then used the public topic comparison to find candidate new Controls. For each old sub-control, it wrote one of three labels: direct match, split, or merged. Direct matches were easy. Split items became several new safeguards, each needing its own owner. Merged items were mapped to one new Control with several evidence sources.

The team then re-scanned a sample of systems because the old reports could not prove current state. Finally, it wrote a short memo explaining that version 8.1 was current and that 56 IG1 safeguards were in scope. The memo became the scope statement for the new register.

### Maintaining version discipline over time

Version discipline is a habit, not a one-time task. A simple policy helps.

- Record the version in every report and register.
- Check the official version page quarterly.
- Read the change log before upgrading tools.
- Keep old evidence clearly labeled.
- Never reuse a version string as a status label.

A tool that stores its own version field can help. The Python example in this note showed a simple version check. In a real program, that check would run before any report is published.

## References

- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 7.1](https://www.cisecurity.org/controls/v7-1) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls FAQ](https://www.cisecurity.org/controls/cis-controls-faq) — Center for Internet Security. Accessed 2026-11-27.
- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls resources](https://www.cisecurity.org/controls/resources) — Center for Internet Security. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
