---
title: CIS Documentation
module: References and Resources
category: Standards Documentation
resource_type: official-documentation
difficulty: Beginner to Intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - references
  - official-documentation
  - cis
  - hardening
  - benchmarks
url: https://www.cisecurity.org/
related_modules:
  - "02-System-Security"
  - "03-Network-Security"
  - "06-Operating-System-Security"
  - "11-Identity-and-Access-Management"
  - "12-Security-Standards-and-Frameworks"
  - "15-References-and-Resources"
---

# CIS Documentation

> [!info]+ Key idea
>
> The Center for Internet Security publishes the CIS Controls and CIS Benchmarks. This note explains both: a short prioritized list of defensive actions, and detailed configuration recommendations for specific products.

> [!important]+ Version note
>
> The vault records CIS Controls v8.1 as current. The general controls landing page at `https://www.cisecurity.org/controls/v8` was fetched successfully on 2026-11-27. A version-specific `v8.1` deep link returned a not-found response on the same date, so that deep link is not used here.

## Introduction

The Center for Internet Security (CIS) is a nonprofit organization that produces practical security guidance. Its two best-known products are the CIS Critical Security Controls and the CIS Benchmarks.

The CIS Controls are a prioritized set of defensive actions. They are written for an organization that needs to know what to do first. The list is divided into implementation groups so that a small team can start with a realistic subset. The CIS Benchmarks are different. Each benchmark gives detailed configuration settings for a specific product, such as an operating system, database, or cloud service.

A learner benefits from both. The Controls explain why an action matters. The Benchmarks show how to apply a setting. This note explains where to find them and how to use them without treating a benchmark as a universal rule.

## Reference record

| Field | Value |
|---|---|
| Official organization | Center for Internet Security |
| Documentation name | CIS Critical Security Controls and CIS Benchmarks |
| Official URL | https://www.cisecurity.org/ |
| Purpose | Provide prioritized defensive actions and product-specific secure configuration guidance |
| Main sections | CIS Controls, CIS Benchmarks, CIS SecureSuite, CIS Configuration Assessment Tool, implementation groups |
| Important technical topics | Asset inventory, software inventory, data protection, account management, access control, logging, hardening, cloud configuration |
| Version information | Controls are identified by major version and minor release; benchmarks are identified by product name, version, and release |
| Target audience | System administrators, security engineers, small organizations, students, auditors |
| Recommended starting point | Read the Controls landing page, then open one benchmark for a system you use in a lab |
| Related vault modules | `02-System-Security`, `03-Network-Security`, `06-Operating-System-Security`, `11-Identity-and-Access-Management`, `12-Security-Standards-and-Frameworks`, `15-References-and-Resources` |
| Known limitations | Some benchmark detail requires membership; a version-specific controls deep link failed verification; settings can break lab services |
| Last verified | 2026-11-27 |

## CIS Controls

### Purpose and structure

The CIS Controls are organized as a set of numbered controls. Each control has a short name, a statement of purpose, and a list of sub-controls. The sub-controls turn a broad goal into specific actions. For example, a control about asset management includes actions to discover devices, maintain an inventory, and track authorized devices.

Implementation groups divide the controls by difficulty and organizational capacity. Implementation Group 1 contains the most basic actions, suitable for a small organization or a learner. Implementation Group 2 adds more depth. Implementation Group 3 covers advanced practices. A beginner should not try to apply every sub-control at once. Starting with Group 1 builds momentum.

> [!note]+ Controls are not benchmarks
>
> A control states what should be true. A benchmark states how to configure a product. The Controls landing page and the Benchmarks catalogue are separate sections of the CIS site.

### Version information

The vault records CIS Controls v8.1 as current. The landing page at `https://www.cisecurity.org/controls/v8` was fetched successfully on 2026-11-27. The site presents the v8 family, which reorganized earlier control numbering. A learner who reads an old guide that cites v7 numbers should expect the structure to differ.

The version-specific address `https://www.cisecurity.org/controls/v8.1` returned HTTP 404 on the verification date. This is recorded as an observed limitation. When a deep link fails, use the stable landing page and follow the links on that page instead of guessing an address.

## CIS Benchmarks

### What a benchmark contains

A benchmark is a long document with recommendations for a specific technology. Each recommendation usually includes a title, a rationale, an impact statement, audit instructions, and a remediation procedure. The audit instructions tell you how to check the setting. The remediation procedure tells you how to change it.

The impact statement matters in a lab. Some recommendations disable services or restrict default behaviour. Applying a benchmark to a working virtual machine can break an application that depends on the old setting. A learner should snapshot a lab system before applying recommendations and change one setting at a time.

Benchmarks cover operating systems, server software, databases, network devices, and cloud services. The catalogue at `https://www.cisecurity.org/cis-benchmarks` was fetched successfully on 2026-11-27. Some full benchmark documents require a free account or membership. The site states the access conditions on the download page.

### Using a benchmark safely

A benchmark is a set of recommendations, not a universal truth. A setting that is correct for a public web server may be wrong for an isolated lab. The rationale and impact sections explain the intended context. Read them before changing anything.

> [!warning]+ Lab safety
>
> Apply benchmark settings only in an isolated lab or on a system you own. Take a snapshot first. Do not apply a server benchmark to a production system without a tested change plan.

## Important technical topics

### Asset and software inventory

The first CIS controls concern knowing what exists. An organization cannot protect systems it has not identified. In a lab, this translates to a simple habit: keep a list of virtual machines, their roles, and their current versions. This supports `02-System-Security`.

### Data protection

Controls about data inventory and data protection connect to classification and handling. A learner should connect this topic to privacy work in `11-Identity-and-Access-Management` and to the high-level management guidance in `[[ISO-Standards-Information]]`.

### Account and access management

Controls about accounts and access control are the most practical for beginners. They include inventorying accounts, removing unnecessary accounts, using unique identifiers, and reviewing privileges. These actions are visible in both Windows and Linux labs. Microsoft Learn and Linux documentation, described in `Microsoft-Learn-Documentation` and `Linux-Documentation`, give the product-specific commands.

### Logging and monitoring

Controls about audit logs require a learner to know where logs live and what to record. This topic connects to `09-Digital-Forensics` and to the log analysis work in the system security modules. A benchmark for an operating system usually gives exact audit policy settings.

### Hardening

Hardening means reducing the attack surface by removing unnecessary services, closing ports, and applying secure defaults. Benchmarks are the main CIS resource for hardening. Their recommendations are precise, but they must be matched to the system's role.

## Navigating the CIS site

The following diagram shows the path from a learning goal to a safe lab change.

```mermaid
flowchart TD
  A["Choose a security goal"] --> B["Read the relevant CIS Control"]
  B --> C["Check the implementation group"]
  C --> D["Find the matching benchmark"]
  D --> E["Read rationale and impact"]
  E --> F["Snapshot the lab system"]
  F --> G["Apply one recommendation"]
  G --> H["Verify with the audit step"]
  H --> I["Document the result"]
```

The diagram includes a snapshot step because benchmark changes can break a lab. It also includes verification because CIS recommendations include audit instructions. A learner who applies a setting without checking it has not confirmed the change worked.

A practical sequence for a Windows lab looks like this. Open the Controls landing page and read the control about secure configuration. Open the Benchmarks catalogue. Find the benchmark for the Windows version used in your lab. Read the rationale for one recommendation about audit policy. Snapshot the virtual machine. Apply the setting. Verify it with the audit instructions.

```text
https://www.cisecurity.org/
https://www.cisecurity.org/controls/v8
https://www.cisecurity.org/cis-benchmarks
```

## Important pages for practical implementation

| Page | What it gives you | When to use it |
|---|---|---|
| `https://www.cisecurity.org/` | Organization home and navigation | Starting a CIS research task |
| `https://www.cisecurity.org/controls/v8` | CIS Controls landing page | Learning the prioritized actions |
| `https://www.cisecurity.org/cis-benchmarks` | Benchmark catalogue | Finding a product-specific guide |
| CIS SecureSuite information | Membership and tooling details | Deciding whether full documents are needed |
| CIS Configuration Assessment Tool information | Assessment tooling description | Planning a measurement exercise |

## Comparison with other frameworks

| Source | Form | Best use | Access |
|---|---|---|---|
| CIS Controls | Prioritized actions | Deciding what to do first | Free landing pages |
| CIS Benchmarks | Product configuration detail | Hardening a specific system | Some documents require membership |
| NIST SP 800 series | Detailed technical guidance | Understanding risk and control rationale | Free |
| ISO/IEC 27001 | Certifiable management system requirements | Governance and audit programs | Paid |
| MITRE ATT&CK | Adversary behaviour | Threat and detection mapping | Free |

The table shows why these sources complement each other. CIS answers "what now?" NIST answers "why and how deeply?" ISO answers "what must an audited management system include?" ATT&CK answers "what do attackers do?" A clear study plan uses each for its strength.

## Reliability and limitations

CIS is a respected primary source for its own guidance. The Controls are widely adopted because they are short and actionable. The Benchmarks are detailed but slow to apply. A learner should not assume that a benchmark recommendation is appropriate for every context. The impact section exists for a reason.

Access is a practical limitation. Some benchmark documents require an account or membership. This vault does not reproduce benchmark text and does not link to unauthorized copies. It points to the official catalogue where the access conditions are stated.

The observed deep-link failure is another limitation. It is recorded rather than hidden. If a learner finds that a newer version-specific path works, the note should be updated with a new verification date.

## Recommended starting point

Read the CIS Controls landing page and focus on the first few controls. Then open the Benchmarks catalogue and choose one product you already use in a lab. Read a single recommendation with its rationale and impact. Apply it in a snapshot-protected virtual machine and verify it with the audit step.

After that, connect the experience to `12-Security-Standards-and-Frameworks`. Compare the control you applied with the equivalent NIST control family and ATT&CK mitigation. That comparison is where framework study becomes real understanding.

## Related vault notes

- [[NIST-Publications]] — detailed control and risk guidance.
- [[MITRE-Documentation]] — adversary behaviour that motivates the controls.
- [[ISO-Standards-Information]] — the formal management system standard family.
- [[00-Documentation-Index]] — the entry point for this folder.

Use path text for modules outside this domain. Write `06-Operating-System-Security/` as a folder reference rather than an Obsidian wiki link.

## Common mistakes when using CIS material

The first mistake is applying a benchmark without reading the rationale and impact sections. A recommendation exists because it reduces a specific risk. If that risk does not apply to your lab, the setting may add complexity without benefit. The impact section warns about services or features that may stop working. Reading two short paragraphs before a change saves a long troubleshooting session.

The second mistake is treating Implementation Group 1 as a complete program. It is a starting point. It covers the most essential actions, but it does not address every risk. A learner who finishes Group 1 has built a useful foundation, not a finished security program. The higher groups exist for a reason.

The third mistake is mixing versions. Controls from an older edition use different numbering. A benchmark written for one operating system release may not match a different release. Always check the product version and the benchmark version before using a recommendation. If a guide quotes a control number, verify that number on the current landing page.

The fourth mistake is confusing a benchmark with a law or a contract requirement. A benchmark is a recommendation from a nonprofit organization. It becomes mandatory only when an organization adopts it or a contract references it. This distinction matters in governance discussions, where people sometimes speak as if every benchmark setting were legally required.

The fifth mistake is skipping the audit step. CIS recommendations include a way to check whether the setting is applied. Without that check, a learner cannot know whether the change worked. A screenshot, a command result, or a configuration export gives evidence. Keep that evidence in your lab notes.

## Building a study routine with CIS resources

A simple weekly routine makes CIS material usable. On the first day, pick one control from the appropriate implementation group and write one sentence about what it protects. On the second day, find the matching benchmark recommendation for a product in your lab. Take a snapshot of the system before any change. On the third day, apply one recommendation and verify it with the audit instructions. On the fourth day, record what broke and what worked. On the fifth day, connect the experience to a vault module.

This routine is deliberately small. It avoids the common failure of reading a hundred-page benchmark without changing anything. One verified setting is worth more than an unread catalogue. Over several weeks, the routine builds a habit of evidence-based configuration work.

For system security study, begin with inventory controls. List every lab virtual machine, its role, and its current version. For access control study, list every account and remove the ones you do not use. For logging study, confirm where audit events are stored and whether your lab collects them. Each exercise is visible, measurable, and safe in an isolated environment.

## Questions learners ask

Does following a CIS Benchmark make a system secure? It reduces risk, but it does not guarantee security. A benchmark addresses configuration. It cannot fix a flawed application design, a weak password policy, or an unpatched software flaw outside its scope. Treat it as one layer of work.

Should every recommendation be applied? No. Read the rationale and the impact, then decide whether the risk applies to the system. A lab that runs a single application may not need every server setting. A public-facing service needs more care. Document the decisions you make and the reasons for them.

Can a beginner use CIS material without a security background? Yes, if they start with the Controls and one simple benchmark. The language is more direct than a formal standard. Product-specific terms may require the platform documentation in this folder. Use `Linux-Documentation` or `Microsoft-Learn-Documentation` when a command is unfamiliar.

Where should results be recorded? Keep a short table in your lab notes with the product, the recommendation, the setting before the change, the setting after the change, and the date. That table becomes evidence of what you did and a record you can repeat later.

## References

- [CIS home page](https://www.cisecurity.org/) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls v8 landing page](https://www.cisecurity.org/controls/v8) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Benchmarks catalogue](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
