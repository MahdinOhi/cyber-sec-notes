---
title: NIST CSF 2.0 Overview
module: Security Standards and Frameworks
category: NIST
difficulty: beginner
tags:
  - nist
  - cybersecurity-framework
  - csf-2.0
  - functions
  - profiles
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://doi.org/10.6028/NIST.CSWP.29
---

# NIST CSF 2.0 Overview

> [!info]+ Key idea
>
> The NIST Cybersecurity Framework 2.0 is a current, outcome-based guide for managing cybersecurity risk. It organizes work into six functions, supports Current and Target Profiles, and uses Tiers to describe how an organization applies the framework.

## What the framework is for

The Cybersecurity Framework, shortened to CSF, helps an organization manage cybersecurity risk. It does not prescribe a product. It does not define a single correct architecture. Instead, it describes outcomes that organizations can aim for and use to communicate with each other.

The framework serves several audiences at once. Senior leaders use it to understand risk in plain language. Security teams use it to organize work and find gaps. Procurement teams use it to ask vendors useful questions. Regulators use it as a reference point when they write rules. A single document serving all these audiences must stay high level. That is why the framework is a framework and not a control catalog.

The current version is 2.0, published in February 2024. It replaces version 1.1 from April 2018. Version 2.0 adds a sixth function called Govern. It also expands supply chain risk management and adds more implementation examples.

> [!important]+ Current version
>
> NIST Cybersecurity Framework 2.0 is the current version as of 2026-11-27. The official document is NIST Cybersecurity White Paper 29, available through the NIST Cybersecurity Framework website. Version 1.1 remains available in an official archive for historical study.

## Historical development

The framework began as a response to a national problem. Critical infrastructure operators needed a common language for cybersecurity risk. Executive Order 13636, issued in 2013, asked NIST to develop a voluntary framework. NIST ran workshops and drew on existing standards and best practices. Version 1.0 appeared in February 2014.

Version 1.0 organized work into five functions: Identify, Protect, Detect, Respond, and Recover. Version 1.1 followed in April 2018. It clarified language and improved the treatment of risk and supply chain topics. Both versions were widely adopted.

Version 2.0 kept the useful parts and addressed criticism. Many organizations had struggled to describe governance responsibilities using the old structure. Supply chain risk had become too important to stay in a single category. The framework also needed to work better for organizations that are not critical infrastructure. Version 2.0 therefore added Govern as a sixth function and broadened the audience statement.

The evolution matters when reading older material. A textbook written in 2017 describes five functions. That description was accurate then. It is incomplete now. Always check the version before studying or citing a framework diagram.

## Structure of CSF 2.0

The framework has several connected parts. Together they form a hierarchy from broad outcomes to specific guidance.

- Functions are the six high-level areas of cybersecurity work. They are Govern, Identify, Protect, Detect, Respond, and Recover.
- Categories sit inside each function. A category groups related outcomes. For example, the Asset Management category sits inside Identify.
- Subcategories state specific outcomes. A subcategory is the level at which profiles are usually written.
- Implementation Examples offer optional, illustrative actions. They are not requirements. They help a reader think about what an outcome could look like.
- Informative References point to other documents that provide guidance related to a subcategory. SP 800-53 is a common informative reference.
- Profiles record an organization's selected subcategories for a purpose. The framework describes Current Profiles and Target Profiles. Community Profiles are shared profiles developed for a sector or technology.
- Tiers describe how an organization uses the framework, from partial practices to adaptive practices.

The distinction between subcategories and implementation examples is important. A subcategory is part of the framework core. An implementation example is a suggestion. A team can achieve a subcategory in a way that is not listed. The framework does not require a specific technology.

## The six functions

The table below lists each function and its categories. Category codes are shown because profiles refer to them. The descriptions are paraphrased for learning, not copied from the standard.

| Function | Category code | Category name | Plain-language purpose |
|---|---|---|---|
| Govern | GV.OC | Organizational Context | Understand mission, stakeholders, and obligations |
| Govern | GV.RM | Risk Management Strategy | Set risk objectives, tolerance, and priorities |
| Govern | GV.RR | Roles, Responsibilities, and Authorities | Assign decision rights and accountability |
| Govern | GV.PO | Policy | Establish and maintain policy |
| Govern | GV.OV | Oversight | Review and improve risk governance |
| Govern | GV.SC | Cybersecurity Supply Chain Risk Management | Manage risk from suppliers and products |
| Identify | ID.AM | Asset Management | Know what assets exist and their importance |
| Identify | ID.RA | Risk Assessment | Identify and evaluate risk |
| Identify | ID.IM | Improvement | Improve cybersecurity risk management |
| Protect | PR.AA | Identity and Access Management | Manage identities and access |
| Protect | PR.AT | Awareness and Training | Build knowledge and skills |
| Protect | PR.DS | Data Security | Protect data at rest, in transit, and in use |
| Protect | PR.PS | Platform Security | Secure hardware, software, and services |
| Protect | PR.IR | Technology Resilience | Keep technology services available and recoverable |
| Detect | DE.CM | Continuous Monitoring | Watch for events and changes |
| Detect | DE.AE | Adverse Event Analysis | Analyse and understand detected events |
| Respond | RS.MA | Incident Management | Coordinate the response to incidents |
| Respond | RS.AN | Incident Analysis | Investigate and classify incidents |
| Respond | RS.CO | Incident Response Reporting and Communication | Report and communicate during response |
| Respond | RS.MI | Incident Mitigation | Contain and reduce incident impact |
| Recover | RC.RP | Incident Recovery Plan Execution | Restore affected services and data |
| Recover | RC.RC | Incident Recovery Communication | Coordinate communication during recovery |

Students should memorise the six function names and the purpose of each. Category codes are useful for work with profiles. Subcategory identifiers follow a pattern such as GV.OC-01 or PR.AA-05. A profile can select individual subcategories. It can also select an implementation example or an informative reference.

## Framework architecture diagram

The diagram below shows the framework as a set of layers. At the centre are the six functions. Around them sit the core elements and the tools that use them.

```mermaid
flowchart TD
  GV["Govern"] --> CORE["Framework Core"]
  ID["Identify"] --> CORE["Framework Core"]
  PR["Protect"] --> CORE["Framework Core"]
  DE["Detect"] --> CORE["Framework Core"]
  RS["Respond"] --> CORE["Framework Core"]
  RC["Recover"] --> CORE["Framework Core"]
  CORE["Framework Core"] --> CAT["Categories"]
  CAT["Categories"] --> SUB["Subcategories"]
  SUB["Subcategories"] --> EX["Implementation Examples"]
  SUB["Subcategories"] --> REF["Informative References"]
  SUB["Subcategories"] --> CUR["Current Profile"]
  SUB["Subcategories"] --> TGT["Target Profile"]
  CUR["Current Profile"] --> GAP["Gap Analysis"]
  TGT["Target Profile"] --> GAP["Gap Analysis"]
  GAP["Gap Analysis"] --> PLAN["Prioritized Action Plan"]
  TIER["Tiers"] --> USE["How the organization uses the framework"]
  USE["How the organization uses the framework"] --> CUR["Current Profile"]
```

The diagram has two paths. The vertical path on the left describes the core. Functions contain categories, categories contain subcategories, and subcategories have examples and references. The horizontal path at the bottom describes use. A Current Profile and a Target Profile are compared to find gaps. Gaps become an action plan. Tiers describe the organization's approach to using the framework, not the security of its systems.

> [!warning]+ Tiers are not a maturity score
>
> A Tier describes how the organization applies the framework. It does not state that the organization is secure at that level. Do not market a Tier 4 result as a security guarantee.

## What changed in version 2.0

The following changes matter most for study and practice.

- Govern became a full function. Governance topics had existed in version 1.1, but they were spread across other functions. Version 2.0 gives them a clear home.
- Supply chain risk gained emphasis. GV.SC sits inside Govern, and supply chain topics also appear elsewhere.
- The audience widened. Version 2.0 is written for all organizations, not only critical infrastructure operators.
- Implementation Examples were added throughout the core.
- Informative References were updated. NIST provides tools and mapping files to help teams use them.
- Profiles gained more support, including Community Profiles developed by the NIST National Cybersecurity Center of Excellence.

These changes reflect a shift in how cybersecurity is understood. Governance is not an optional extra. It sets the conditions for every other function. Supply chain risk is not a narrow procurement topic. It affects every function.

## How to use the framework in practice

The framework does not mandate a single method. The following workflow is a practical synthesis that many organizations adopt. It is described here as a working method, not as an official numbered NIST procedure.

1. Set the scope. Decide which part of the organization the profile covers. A profile for one service is easier to defend than a profile for an entire enterprise.
2. Gather context. Identify mission objectives, legal obligations, stakeholders, and risk tolerance. This information feeds Govern outcomes.
3. Build a Current Profile. For each selected subcategory, record what the organization does today and what evidence supports the rating.
4. Assess risk. Use a risk assessment method to identify threats, vulnerabilities, and consequences.
5. Build a Target Profile. Select the subcategories the organization wants to achieve, with a rationale.
6. Compare the profiles. Find gaps and estimate their importance.
7. Prioritize. Rank gaps using risk, legal obligation, cost, and dependencies.
8. Implement and track. Assign owners, dates, and evidence requirements.
9. Reassess. Refresh the Current Profile after changes or on a schedule.

This loop connects to the other NIST publications. Risk assessment guidance appears in SP 800-30. Control selection appears in SP 800-53 and SP 800-53B. Assessment appears in SP 800-53A. The Risk Management Framework provides a formal process for systems.

## Practical work: counting profile coverage in Python

The next example computes a simple coverage report from a synthetic Current Profile and Target Profile. It shows how function-level counts can support a gap discussion.

### Purpose

The script reads profile records and counts how many subcategories are marked as achieved in the current state and desired in the target state. It produces a function-level summary.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create a file named `profiles.json` in the same folder.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("profiles.json")

# Synthetic profile records for a lab exercise.
SAMPLE = [
    {"id": "GV.OC-01", "function": "GV", "current": 2, "target": 3},
    {"id": "GV.RM-01", "function": "GV", "current": 1, "target": 3},
    {"id": "ID.AM-01", "function": "ID", "current": 3, "target": 3},
    {"id": "ID.RA-01", "function": "ID", "current": 1, "target": 3},
    {"id": "PR.AA-01", "function": "PR", "current": 2, "target": 4},
    {"id": "DE.CM-01", "function": "DE", "current": 0, "target": 3}
]

FUNCTIONS = {
    "GV": "Govern", "ID": "Identify", "PR": "Protect",
    "DE": "Detect", "RS": "Respond", "RC": "Recover"
}

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def summarize(records):
    result = {}
    for rec in records:
        fn = rec["function"]
        row = result.setdefault(fn, {"current": 0, "target": 0, "gap": 0, "n": 0})
        row["current"] += rec["current"]
        row["target"] += rec["target"]
        row["gap"] += max(0, rec["target"] - rec["current"])
        row["n"] += 1
    return result

if __name__ == "__main__":
    rows = summarize(load(DATA))
    print(f"{'Function':<12}{'Items':<7}{'Current':<9}{'Target':<8}{'Gap'}")
    for code in ["GV", "ID", "PR", "DE", "RS", "RC"]:
        if code in rows:
            r = rows[code]
            print(f"{FUNCTIONS[code]:<12}{r['n']:<7}{r['current']:<9}{r['target']:<8}{r['gap']}")
```

### Explanation of the code

The `summarize` function groups records by function prefix. It adds current values, target values, and positive gaps. It counts the number of selected subcategories. The rating scale is synthetic. The Cybersecurity Framework does not define numeric ratings, so a team must define its own scale and document it.

### Execution

Run `python csf_coverage.py`. To use real data, create `profiles.json` with records that contain `id`, `function`, `current`, and `target`.

### Expected output format

Illustrative output, not tested here:

```text
Function    Items   Current   Target   Gap
Govern      2       3         6        3
Identify    2       4         6        2
Protect     1       2         4        2
Detect      1       0         3        3
```

### Error handling and security considerations

The script assumes all records contain the expected fields. A malformed file will raise a Python exception. Add validation before using real data. Use synthetic ratings in a lab. Do not store staff names or internal system details in a public exercise file.

### Limitations and testing method

Counting points is not the same as understanding risk. A one-point gap in a critical area can matter more than a five-point gap elsewhere. The script supports a discussion; it does not make the decision. To test it, add a record where current exceeds target and confirm that its gap is zero. Code validation status: NOT_TESTED in this environment.

## Deeper look at the core hierarchy

The framework core is easy to draw and easy to misunderstand. A student can memorise the six function names in an hour. The real work begins when a team decides which subcategories belong in a profile and what evidence supports a rating.

Start with the function. A function is a broad area of responsibility. Govern answers who decides and why. Identify answers what exists and what could go wrong. Protect answers what safeguards are applied before an incident. Detect answers how events are noticed and understood. Respond answers what happens during an incident. Recover answers how services return to normal. These questions are deliberately simple. They help a leader orient quickly.

Move to the category. A category groups outcomes that belong together. The category level helps teams divide work. One team may own Asset Management. Another may own Continuous Monitoring. Without categories, every subcategory would compete for attention independently.

Move to the subcategory. A subcategory is a statement of an outcome. It is the smallest unit that a profile normally selects. A team should read a subcategory and ask two questions. What would success look like in our environment? What evidence would convince an independent reviewer? If the team cannot answer both questions, the subcategory is not ready for a profile.

Implementation examples sit one level below. They are optional and illustrative. They exist because an outcome can feel abstract. An example gives a reader a concrete starting point. A team must resist the habit of treating examples as a checklist. Two organizations can achieve the same outcome in completely different ways.

Informative references sit beside the subcategories. A reference points to a document with more detail. SP 800-53 is a frequent reference because it contains controls that support many outcomes. Other references include incident response guidance and control standards from other bodies. A reference is not part of the profile requirement. It is a pointer for people who need depth.

The practical consequence is that a profile is a carefully selected subset, not a full copy of the framework. An organization writes a profile for a scope and a purpose. A profile for a small cloud service may select fifty subcategories. A profile for a national infrastructure sector may select far more. Both are valid when the scope is stated.

## Informative references in practice

NIST provides mapping files and a web tool for informative references. A team can filter references by publication, function, or category. This capability is useful for three tasks.

First, it helps a team that already uses SP 800-53. The team can see which controls support a chosen subcategory. The team then reuses existing evidence instead of collecting it twice.

Second, it helps a team that wants to adopt a new framework. The team can identify which current controls already support the new outcomes. This reduces the perceived cost of adoption.

Third, it supports gap analysis. If a subcategory has no current control and no informative reference, the team knows it must design something new.

Each use has a caution. A reference relationship is an analytical interpretation. A control can partially support an outcome. The mapping does not measure how well the control works. The assessor must still examine operation.

## Operational considerations for framework users

Successful framework programs share several habits.

- They state the scope of every profile in one sentence at the top of the document.
- They define a rating scale in writing before collecting ratings.
- They attach evidence to every rating above the lowest level.
- They review the Current Profile on a fixed schedule and after major changes.
- They keep the Target Profile stable for a planning period. Constant changes make progress impossible to measure.
- They record why a subcategory was excluded from scope.

The last habit is often neglected. An exclusion is a decision. A future reader needs to know who made it and why. Without that record, a new team may assume the outcome was forgotten.

Framework work also fails when it becomes detached from operations. A profile that lives only in a presentation has little value. Connect each selected subcategory to a control owner, a risk register entry, or a project. The connection turns language into action.

## Self-check on interpretation

A useful exercise is to read one subcategory and explain it to a non-technical colleague. If the explanation requires five jargon terms, keep practising. The framework is designed for communication. A team that cannot explain its profile is using it as paperwork rather than a tool.

## Worked example of a gap statement

A good gap statement is short and specific.

> Detect: the organization collects authentication logs on 60 percent of servers. The target state requires collection on all production servers with alerting on repeated failures. The gap affects incident identification and evidence quality.

This statement names the current state, the target state, and the consequence. It does not say "Detect is weak". A vague statement cannot be assigned to an owner.

## Common mistakes and misconceptions

- Treating the framework as a certification scheme.
- Assuming five functions are current.
- Confusing a Tier with a security score.
- Treating implementation examples as mandatory.
- Building a Current Profile from memory rather than evidence.
- Comparing profiles without explaining the rating scale.
- Ignoring Govern because it feels administrative.

## The framework in the wider security ecosystem

The Cybersecurity Framework is one tool among several. It does not replace a risk assessment method, a control catalog, an incident response plan, or an access control system. Each of those artifacts answers a different question, and a mature program keeps them connected.

A risk assessment answers what can go wrong and how likely it is. The framework answers what outcomes the organization wants to manage. A team can use risk assessment results to decide which outcomes deserve attention first. In the other direction, the framework can remind a risk team of areas it has not examined, such as governance or recovery communication.

A control catalog answers what safeguards exist. SP 800-53 contains a large set of security and privacy controls. The framework does not contain that level of detail. When a team selects a Target Profile outcome, it can look for supporting controls in the catalog. The team then tailors those controls for the system.

An incident response plan answers what to do during an event. The Respond and Recover functions describe outcomes such as analysis, communication, and restoration. The plan turns those outcomes into roles, steps, and contact lists. Evidence from exercises helps the team rate the related subcategories.

A security awareness program answers how staff learn their responsibilities. The Awareness and Training category supports this work. The framework does not supply training content. It states that training is an outcome worth managing.

This ecosystem view prevents a common error. Teams sometimes treat the framework as a complete security program and stop there. The framework is a map. A map is not the territory, and a map does not build a road. Implementation still requires engineering, policy, People processes, and measurement.

> [!note]+ Connect documents, do not replace them
>
> Use the framework to organize and communicate. Use specialist documents to design and verify. Keep a short note in each artifact that points to the others.

## How the framework relates to other NIST work

The framework and SP 800-53 serve different purposes. The framework states outcomes. SP 800-53 provides controls that can help achieve outcomes. NIST publishes mappings, but these are not exact equivalences. The Risk Management Framework provides a process for categorizing a system, selecting controls, assessing them, authorizing operation, and monitoring. The framework can describe the broader context in which that process runs.

Later notes develop each area. [[04-CSF-Govern-Function]] through [[09-CSF-Recover-Function]] explain the functions. [[10-CSF-Profiles-and-Tiers]] explains the profile and Tier concepts. [[11-CSF-Current-and-Target-Profile-Exercise]] provides a full gap analysis. [[12-NIST-RMF-Overview]] explains the system process. [[17-SP-800-53-Control-Families]] explains the catalog.

## Self-check questions

1. Name all six functions in order.
2. What is the difference between a subcategory and an implementation example?
3. What does a Community Profile provide?
4. Why is a Tier not a maturity score for security?
5. How does a Current Profile differ from a Target Profile?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST Cybersecurity Framework 2.0 document, CSWP 29](https://doi.org/10.6028/NIST.CSWP.29) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Profiles](https://www.nist.gov/cyberframework/profiles) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Informative References](https://www.nist.gov/cyberframework/informative-references) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Quick Start Guides](https://www.nist.gov/cyberframework/quick-start-guides) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Tool](https://csrc.nist.gov/Projects/cybersecurity-framework/Filters) — NIST. Accessed 2026-11-27.
- [CSF 1.1 Archive](https://www.nist.gov/cyberframework/csf-11-archive) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
