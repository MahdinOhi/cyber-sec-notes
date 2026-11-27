---
title: CIS Controls Introduction
module: Security Standards and Frameworks
category: CIS Controls
difficulty: Beginner
tags:
  - cis-controls
  - security-fundamentals
  - prioritized-controls
  - cyber-hygiene
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.cisecurity.org/controls/v8-1
  - https://www.cisecurity.org/controls
---

# CIS Controls Introduction

This note introduces the Center for Internet Security Critical Security Controls, usually shortened to CIS Controls. It explains what the Controls are, why they exist, how they are organized, and where they fit in a security program. The note uses CIS Controls version 8.1, verified as the current version on 2026-11-27.

> [!info]+ Key idea
>
> The CIS Controls are a short, prioritized list of defensive actions that stop the most common attacks. Version 8.1 contains 18 Controls made of individual safeguards, and it offers Implementation Groups so an organization can start with essential cyber hygiene.

## What the CIS Controls are

The CIS Controls are a recommended set of actions for cyber defense. The Center for Internet Security, a nonprofit organization, publishes them. Each Control describes a broad security outcome, such as knowing what assets you own or managing vulnerabilities. Under each Control sit smaller actions called safeguards. A safeguard describes one thing an organization should do.

The Controls are prescriptive. A prescriptive document tells the reader what to do, not only what to consider. This differs from a broad framework that describes outcomes without prescribing exact steps. The CIS website describes the Controls as prioritized, simplified best practices. The priority order matters. Controls listed earlier generally give a larger defensive return for a smaller implementation effort.

The official v8.1 title is CIS Critical Security Controls Version 8.1. Practitioners often shorten this to CIS Controls v8.1. This module uses that shorter form.

### The organization behind the Controls

The Center for Internet Security, often abbreviated CIS, is an independent nonprofit organization. Its stated mission is to create confidence in the connected world. The Controls were developed starting in 2008 by an international community of practitioners. Contributors included analysts, vulnerability researchers, solution providers, users, consultants, policymakers, executives, academics, and auditors.

The community updates the Controls through a consensus process. Volunteers bring first-hand experience from real incidents and operations. They identify defensive actions that stop attacks they observe. This origin explains a key property of the Controls: they are grounded in observed attack patterns rather than theory alone.

> [!note]+ Nonprofit and free use
>
> CIS states that the Controls are free for anyone to use for their own security. Vendor and consulting use has separate membership terms. Always check the current CIS terms before embedding the Controls in a commercial product.

## Why the Controls exist

Security teams face an overwhelming number of possible actions. A large organization may face thousands of individual requirements across multiple regulations. Small teams cannot do everything at once. They need a "must do, do first" list that gives the greatest risk reduction for the available effort.

The CIS Controls answer that need. They focus attention on a short list of high-value actions. CIS describes almost all successful cyber attacks as exploiting poor cyber hygiene, such as unpatched software and weak configuration management. The Controls treat hygiene as a foundation. An organization that masters the basics can then address risks unique to its business.

Three problems drive the design:

1. Attackers reuse the same paths. Many incidents begin with phishing, stolen credentials, unpatched software, or exposed services. Defenses that block these paths stop a large share of incidents.
2. Security teams have limited time and budget. Prioritization converts limited resources into measurable risk reduction.
3. Tools and environments change. The Controls describe outcomes and safeguards, not a single vendor product. A team can implement them with different technologies.

### What "critical" means in the name

The word "critical" signals priority, not secrecy or classification. The Controls are public. CIS provides a free download after a simple registration. The full text includes control descriptions, safeguards, implementation notes, and mappings to other frameworks.

> [!warning]+ Copyright boundary
>
> This vault explains the Controls in original words. It does not reproduce the full official text. Readers who need exact safeguard wording, identifiers, or mapping tables should download the official v8.1 document from CIS. Never assume a summary replaces the authoritative publication.

## The structure of version 8.1

Version 8.1 contains 18 Controls. Each Control covers one security domain. Each Control contains multiple safeguards. A safeguard is a single, actionable requirement. The structure forms a three-level hierarchy.

```mermaid
flowchart TD
  A["CIS Controls v8.1"] --> B["18 Controls"]
  B --> C["Control 1: Enterprise Asset Inventory"]
  B --> D["Control 2: Software Asset Inventory"]
  B --> E["Control 3: Data Protection"]
  B --> R["Control 18: Penetration Testing"]
  C --> S1["Safeguard group: inventory"]
  C --> S2["Safeguard group: track and correct"]
  D --> S3["Safeguard group: authorized software"]
  E --> S4["Safeguard group: classify and handle"]
```

The diagram shows the nesting. The top node is the Controls document. The second level holds the 18 Controls. The third level shows example safeguard themes inside a few Controls. The full document contains more safeguards than the diagram shows. Each real safeguard has a numeric identifier in the official publication. This module describes safeguard themes in original words and does not guess those identifiers.

### The 18 Controls at a glance

The table lists the official v8.1 Control names. The names come from the official CIS Controls list page.

| Number | Official Control name | Short purpose |
|---:|---|---|
| 1 | Inventory and Control of Enterprise Assets | Know every device you own |
| 2 | Inventory and Control of Software Assets | Know every program you run |
| 3 | Data Protection | Classify, handle, retain, and dispose of data |
| 4 | Secure Configuration of Enterprise Assets and Software | Build and maintain safe settings |
| 5 | Account Management | Create and manage identities |
| 6 | Access Control Management | Grant and revoke the right privileges |
| 7 | Continuous Vulnerability Management | Find and fix weaknesses repeatedly |
| 8 | Audit Log Management | Collect, alert on, review, and retain logs |
| 9 | Email and Web Browser Protections | Reduce email and browser threats |
| 10 | Malware Defenses | Stop malicious code from running |
| 11 | Data Recovery | Restore systems after damage or loss |
| 12 | Network Infrastructure Management | Manage network devices and services |
| 13 | Network Monitoring and Defense | Watch and defend network traffic |
| 14 | Security Awareness and Skills Training | Change behavior and build skills |
| 15 | Service Provider Management | Govern third parties that hold data or run platforms |
| 16 | Application Software Security | Build and buy safer software |
| 17 | Incident Response Management | Prepare, detect, and respond to attacks |
| 18 | Penetration Testing | Test defenses the way an attacker would |

### Implementation Groups

An Implementation Group, abbreviated IG, is a subset of safeguards chosen for a certain type of organization. CIS defines three groups.

- IG1 is essential cyber hygiene. It contains 56 safeguards. CIS describes it as an emerging minimum standard for all enterprises. It suits small to medium organizations with limited security expertise and low data sensitivity.
- IG2 adds safeguards for organizations with more resources and more complex environments. It addresses a broader range of threats and supports multiple departments or locations.
- IG3 adds safeguards for organizations with mature security programs. It addresses targeted attacks and sensitive data.

An organization should treat IG1 as a starting point, not a ceiling. The groups are guidance. A risk assessment may show that an IG1 organization needs selected IG2 safeguards because it holds sensitive data. See [[07-Implementation-Groups]] for a detailed treatment.

### Implementation workflow

Adopting the Controls is a cycle, not a one-time project. The diagram below shows a practical workflow derived from CIS guidance and common practice.

```mermaid
flowchart TD
  A["Choose an Implementation Group"] --> B["Inventory assets and software"]
  B --> C["Assess current safeguard status"]
  C --> D["Record gaps in a register"]
  D --> E["Prioritize by risk and effort"]
  E --> F["Implement selected safeguards"]
  F --> G["Collect evidence and verify"]
  G --> H["Monitor and repeat"]
  H --> C
```

The loop matters. Systems change, software changes, and attackers change. A single assessment becomes stale. The workflow repeats so that new assets and new weaknesses enter the register. See [[34-CIS-Implementation-Workflow]] for the full procedure.

## How the Controls relate to other standards

The Controls do not replace laws, regulations, or other frameworks. CIS maps the Controls to major frameworks so teams can reuse work. The officialFAQs name NIST Cybersecurity Framework, NIST SP 800-53, the ISO 27000 series, PCI DSS, HIPAA, NERC CIP, and FISMA.

The mapping idea is useful but limited. A safeguard may partially cover a requirement in another framework. Two documents may use the same word for different concepts. A team should read the official mapping documents and label interpretation clearly.

Version 8.1 added alignment with NIST Cybersecurity Framework 2.0. NIST CSF 2.0 introduced the Govern function. CIS updated its function mappings to match. This change matters when building a cross-framework matrix. See [[05-CIS-Controls-v8.1-Architecture]] for the architecture details.

> [!important]+ Compliance is not the same as security
>
> Meeting a control list creates evidence of defined actions. It does not prove that attacks will fail. A scanner can report a setting as correct while an attacker uses a different path. Use the Controls to reduce risk, then test the result.

## Tools and resources from CIS

CIS publishes several resources that support the Controls.

- CIS Controls download. The official package contains the PDF, Excel, change log, and Implementation Group files.
- CIS CSA. The CIS Controls Self Assessment tool helps teams measure implementation of the Controls.
- CIS-CAT Pro Assessor and CIS-CAT Lite. These tools assess conformance to CIS Benchmarks and show alignment with some Controls.
- CIS Benchmarks. Vendor-neutral configuration guides for specific products.
- CIS RAM. A risk assessment method published by CIS.
- CIS Controls Navigator. A tool for exploring mappings to other standards.
- OSCAL repository. Machine-readable serializations of the Controls on GitHub.

A team usually combines these. For example, an organization might use CIS-CAT to check server settings and CIS CSAT to track safeguard status. Neither removes the need for human judgment.

## A first practical example

The following Python example builds a tiny control status register from synthetic data. It reads a JSON file, counts implemented safeguards, and flags controls below a target. The example does not connect to any real system.

```python
#!/usr/bin/env python3
"""Summarize a synthetic CIS control status register."""
import json
from pathlib import Path

REGISTER = Path("synthetic_cis_register.json")
TARGET = 0.80

def load_register(path):
    with path.open("r", encoding="utf-8") as handle:
        return json.load(handle)

def summarize(records):
    rows = []
    for item in records:
        total = item["safeguards_total"]
        done = item["safeguards_implemented"]
        ratio = done / total if total else 0.0
        rows.append((item["control"], done, total, ratio))
    return rows

def main():
    records = load_register(REGISTER)
    for control, done, total, ratio in summarize(records):
        state = "BELOW TARGET" if ratio < TARGET else "ON TARGET"
        print(f"{control:>2} {done}/{total} {ratio:6.1%} {state}")

if __name__ == "__main__":
    main()
```

The register uses synthetic values only.

```json
[
  {"control": 1, "safeguards_total": 5, "safeguards_implemented": 4},
  {"control": 2, "safeguards_total": 4, "safeguards_implemented": 2},
  {"control": 7, "safeguards_total": 6, "safeguards_implemented": 6}
]
```

Purpose. The script turns a list of control records into a readable coverage report. Prerequisites. Python 3.8 or newer. Dependencies. Only the Python standard library. Installation. No install step. Explanation. The loader reads JSON. The summarizer divides implemented safeguards by total safeguards. The main function formats each row and labels it against a threshold. Execution. Save the files in one folder and run `python3 summarize.py`. Expected output. Lines such as ` 1 4/5  80.0% ON TARGET` and ` 2 2/4  50.0% BELOW TARGET`. Error handling. The example assumes well-formed input. Production code should validate keys and handle missing files. Security considerations. The script prints only counts. It contains no credentials. Limitations. The safeguard counts above are synthetic and not official counts. Validation. Change one value, rerun, and confirm the label changes. Code status: NOT_TESTED.

## Common misunderstandings

- "The Controls are a certification." They are guidance. Some schemes assess implementation, but the Controls themselves are not a certificate.
- "IG1 is only for tiny companies." CIS describes IG1 as a foundation for every enterprise. Large organizations can still start there.
- "More controls mean more security." Implementation quality matters more than the number of checkmarks.
- "Benchmarks and Controls are the same." Benchmarks harden a specific product. Controls describe organizational outcomes. See [[27-CIS-Benchmarks-Architecture]].
- "The list never changes." CIS updates it. Version 8.1 is current on the date of this note.

## Where to go next

Read [[02-CIS-Controls-History-and-Versions]] for the evolution of the Controls. Read [[03-Security-Control-Fundamentals]] for control types. Read [[04-Risks-Threats-Vulnerabilities-and-Controls]] for the risk vocabulary. Read [[06-Safeguards-and-Asset-Types]] for the building blocks. The 18 individual Controls start at [[09-Control-01-Asset-Inventory]].

## Detailed operational practice

### How the prioritization actually works

It is tempting to read the Controls as a checklist where every line has equal value. That reading misses the main design idea. The Controls are ordered by defensive leverage. Leverage means the amount of risk reduction gained for a unit of effort.

Inventory has high leverage because it unlocks many other activities. Once an organization knows its devices, it can patch them, configure them, monitor them, and recover them. Without inventory, each later activity starts with a discovery exercise. The same logic applies to software inventory. A vulnerability feed only becomes actionable when it can be matched to installed versions.

The middle Controls have high leverage because they interrupt common attack paths. Email filtering, malware defense, and patching address the most frequent ways attackers get in. The later Controls build organizational capability. Training, provider management, incident response, and testing do not block a single attack. They change the organization so that many attacks are less likely to succeed and less damaging when they do.

A practical implication follows. An organization that implements Control 18 first, with penetration testing, will produce a report full of findings from Controls 1 through 8. It will then have to go back and do the foundational work. Starting at the beginning is slower to show dramatic results but cheaper overall.

### Reading a safeguard as a work item

A safeguard becomes useful when a team can turn it into a work item with five fields: scope, owner, action, evidence, and review date. This section explains each field with a concrete example drawn from the inventory theme.

Scope states which asset classes the item covers. For an inventory safeguard, scope might name laptops, servers, and cloud instances, and explicitly exclude mobile devices for the first phase. Stating exclusions prevents later disagreement.

Owner names a person or team accountable for the outcome. The owner does not have to do all the work. A security architect may own the outcome while operations staff run the scans. Accountability without a named owner is a common failure.

Action describes what will be done. For inventory, the action might be to deploy discovery agents, query cloud APIs, and publish a monthly delta report. Each of these is a separate task, but all serve one safeguard.

Evidence is the stored proof. For inventory, evidence includes the discovery configuration, the resulting register, and the delta report. Evidence should be dated and scoped.

Review date sets when the item will be checked again. Inventory changes continuously, so a quarterly review is reasonable. A policy document may need only an annual review.

### A small program example

Consider a synthetic organization with 60 staff, one office, two cloud accounts, and no dedicated security team. It decides to follow IG1. The table shows how it translates the first phase into work items.

| Safeguard theme | Work item | Evidence | Review |
|---|---|---|---|
| Enterprise asset inventory | Deploy agent and query cloud APIs | Register and delta report | Monthly |
| Software inventory | Collect package lists weekly | Software CSV | Monthly |
| Data protection | Tag sensitive files in lab share | Data map | Quarterly |
| Account management | Review local admins | Account export | Quarterly |
| Secure configuration | Apply baseline to lab hosts | Config report | Monthly |
| Vulnerability management | Run authenticated scan | Scan report | Monthly |
| Audit logs | Forward system logs | Forwarder config | Monthly |
| Recovery | Restore test of lab share | Test report | Quarterly |

This program is deliberately small. It does not cover every Control. It establishes a base that can be expanded. The organization records that it selected IG1 and that it plans to add selected safeguards from higher groups next year.

### What evidence actually proves

Evidence has a hierarchy of strength. A policy states intent. A configuration export states a technical state at a moment. A time series of exports states that the state persisted. A test proves capability. An independent review reduces the chance of self-deception.

A team should match evidence strength to the claim. Claiming that a policy exists needs only the document. Claiming that a control works needs a test. Claiming that a control works continuously needs monitoring data.

This distinction matters in external reporting. A customer asking about encryption wants proof that encryption is enabled on the relevant stores. A policy saying that encryption is required is not enough. The same principle applies to every Control.

### Common program failure modes

Programs fail in predictable ways. Recognizing the pattern helps a team correct course early.

- The documentation trap. The team writes excellent policies and procedures but collects no technical evidence. Assessors find intent without implementation.
- The tool trap. The team buys a product and assumes the Control is implemented. The product covers one asset class and one technique.
- The percentage trap. The team reports 90 percent completion and hides the ten missing safeguards. Those ten may be the ones that stop the most common attacks.
- The snapshot trap. The team assesses once and never repeats. The environment changes and the report goes stale.
- The scope trap. The team reports a safeguard as complete for servers while cloud workloads remain uncovered.

Each failure mode has a simple countermeasure. Pair documents with technical artifacts. Define scope before reporting status. Publish gaps beside percentages. Schedule reassessment. Report status per asset class.

### Automation and its limits

Automation makes Controls repeatable. It can collect inventories, compare configurations, and generate reports. It cannot decide what matters. A scanner may rank a finding as high severity because of a numeric score. A human decides that the affected system is isolated and low value.

A good rule is to automate collection and comparison, but keep judgment with people. Automated systems can also fail silently. A collector that stops reporting produces a quiet dashboard. Health checks on the collection pipeline are themselves part of the program.

### How this note connects to the rest of the module

The next note explains how the Controls evolved and why version 8.1 looks the way it does. The following notes define control types and risk vocabulary. Together those foundations make the 18 individual Controls easier to understand. The assessment note explains how to measure results. The benchmark notes explain how to harden specific products. The labs give hands-on practice with inventories, hardening, and drift.

## References

- [CIS Critical Security Controls](https://www.cisecurity.org/controls) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls Version 8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [The 18 CIS Critical Security Controls](https://www.cisecurity.org/controls/cis-controls-list) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls FAQ](https://www.cisecurity.org/controls/cis-controls-faq) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Implementation Group 1](https://www.cisecurity.org/controls/implementation-groups/ig1) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Community Defense Model v2.0](https://www.cisecurity.org/insights/white-papers/cis-community-defense-model-2-0) — Center for Internet Security. Accessed 2026-11-27.
- [CIS Controls OSCAL repository](https://github.com/CISecurity/CISControls_OSCAL) — Center for Internet Security. Accessed 2026-11-27.
