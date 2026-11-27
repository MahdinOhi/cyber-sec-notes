---
title: Frameworks Standards Guidelines and Publications
module: Security Standards and Frameworks
category: NIST
difficulty: beginner
tags:
  - nist
  - terminology
  - frameworks
  - controls
  - compliance
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/
  - https://www.nist.gov/cyberframework
---

# Frameworks Standards Guidelines and Publications

> [!info]+ Key idea
>
> A framework organizes outcomes, a standard states requirements, a guideline explains a method, and a control is a specific safeguard. Confusing these terms causes false claims about compliance and weak security decisions.

## Why vocabulary matters in security work

Security teams use words such as framework, standard, control, baseline, and profile every day. People often use them as synonyms. This habit hides important differences. A framework can guide an organization without requiring any specific action. A standard can require a specific action. A control can be implemented in many ways. A baseline is a starting set of controls. A profile describes a state at a point in time.

Consider a practical example. An organization says it is compliant with the NIST Cybersecurity Framework. That sentence is problematic. The Cybersecurity Framework is a framework of outcomes. It does not define a certification, and it does not state a single pass or fail threshold. The organization can use the framework to describe its current state and its target state. It can then show progress. It cannot claim that the framework declares it secure.

Now consider a federal information system. Law and policy can require FIPS 199 categorization and a set of controls from SP 800-53. Those documents carry a different weight. An authorizing official makes a formal decision about the system. The vocabulary tells us what kind of claim is being made.

This note defines the terms used throughout this module. It also explains how documents relate to one another and where mappings are useful but limited.

## The core vocabulary

### Framework

A framework is a structured way to organize work. It groups topics into categories and describes desired outcomes. The NIST Cybersecurity Framework 2.0 is the main example in this category. It organizes cybersecurity work into six functions: Govern, Identify, Protect, Detect, Respond, and Recover. Each function contains categories and subcategories. The framework helps an organization answer questions such as "what should we be doing about supply chain risk?" and "how do we describe our current capability?"

A framework is not a law. It becomes a requirement only when an authority adopts it. A regulator can reference a framework in a rule. A contract can require its use. Until then, it is a tool.

### Standard

A standard is an agreed specification. In the NIST context, a Federal Information Processing Standard states requirements for federal agencies. Standards can specify an algorithm, a format, or a process. FIPS 197 specifies the Advanced Encryption Standard. FIPS 199 specifies how federal systems are categorized by impact level.

The word standard is also used in a wider sense. ISO and IEC publications are called international standards even though they are voluntary unless adopted. This is one reason to read the publisher and the scope before assuming legal force.

### Guideline

A guideline gives advice. It explains a method or a recommended approach. Most NIST Special Publications are guidelines. SP 800-30 explains how to conduct a risk assessment. It does not create a legal duty by itself. Guidelines are valuable because they capture expert practice in a repeatable form.

### Control

A control is a specific safeguard or countermeasure. It is an action, a device, a procedure, or a configuration that reduces risk. Requiring multi-factor authentication is a control. Reviewing access rights every quarter is a control. Recording audit events is a control.

Controls are the bridge between abstract outcomes and daily work. A framework subcategory states an outcome. A control describes what an organization does. Evidence shows that the control operates.

### Control catalog

A catalog is a collection of controls with a consistent structure. SP 800-53 Revision 5 is a catalog of security and privacy controls. It assigns identifiers such as AC-2 and AU-6. It groups controls into families. A catalog does not tell you which controls you must implement. Selection comes later.

### Baseline

A baseline is a starting set of controls chosen for a given context. SP 800-53B defines low-impact, moderate-impact, and high-impact baselines for federal systems. It also defines a privacy baseline. A baseline reduces the work of selection. It is not a final answer. Every system needs tailoring.

### Profile

A profile is a description of a desired or observed state. In the Cybersecurity Framework, a Current Profile records which subcategories an organization currently achieves. A Target Profile records what the organization wants to achieve. A Community Profile is a shared profile for a sector or technology. Profiles connect outcomes to business needs and risk tolerance.

### Requirement

A requirement is a statement of what must be done. Requirements come from law, regulation, contract, policy, or a standard. A requirement is different from a recommendation. A recommendation says what is advisable. A requirement creates an obligation. When writing documentation, keep these two in separate sections.

### Assessment

An assessment is a systematic examination of evidence to determine whether controls are implemented and effective. SP 800-53A explains assessment methods. An assessment produces findings. Findings feed a risk decision.

## Normative language

Standards and requirements use careful language. The following words carry specific meaning.

| Word or phrase | Meaning | Practical effect |
|---|---|---|
| must or shall | Mandatory | Failure is a violation |
| should | Recommended | Deviation needs a reason |
| may | Permitted | Optional choice |
| can | Capability | Describes possibility, not obligation |
| is designed to | Intent | Does not guarantee behaviour |

When reading a NIST publication, look for these words. A sentence that says a control "should" be applied is not the same as a sentence that says a control "shall" be applied. When writing your own policy, use the same discipline. Do not use "must" for a suggestion.

> [!note]+ Copyright boundary
>
> NIST publications are generally free to use, but good practice is to explain requirements in your own words. Do not reproduce whole control catalogs or framework tables. Use official summaries and cite the source.

## How the document types fit together

The diagram below shows a layered view. Outcomes sit at the top. Controls and baselines sit in the middle. Implementation and evidence sit at the bottom. Guidance documents support each layer.

```mermaid
flowchart TD
  O["Outcomes in a framework"] --> C["Control objectives"]
  C["Control objectives"] --> CAT["Control catalog SP 800-53"]
  CAT["Control catalog SP 800-53"] --> B["Baselines SP 800-53B"]
  B["Baselines SP 800-53B"] --> T["Tailored control set"]
  T["Tailored control set"] --> IM["Implemented safeguards"]
  IM["Implemented safeguards"] --> EV["Evidence from operation"]
  EV["Evidence from operation"] --> A["Assessment SP 800-53A"]
  A["Assessment SP 800-53A"] --> R["Risk decision in RMF"]
  G["Guidance SP 800-30"] --> R["Risk decision in RMF"]
  F["Framework profiles"] --> O["Outcomes in a framework"]
  R["Risk decision in RMF"] --> F["Framework profiles"]
```

Read the diagram in two directions. The downward path is implementation. Outcomes become objectives, objectives become controls, controls become a tailored set, and the tailored set becomes working safeguards. The upward path is assurance. Evidence flows into assessment, assessment flows into a risk decision, and the decision updates the profile. This loop is the reason frameworks and control catalogs are complementary rather than competing.

## Comparing the artifacts

The table below summarizes the differences that matter most in study and audit work.

| Artifact | Answers the question | Example | Can you be certified against it |
|---|---|---|---|
| Framework | What outcomes should we manage | CSF 2.0 | No single certification exists |
| Federal standard | What is mandatory for federal agencies | FIPS 199 | Compliance is determined by designated authorities |
| Guideline | How should we perform a task | SP 800-30 | No |
| Control catalog | What safeguards exist | SP 800-53 | No |
| Baseline | Where should we start | SP 800-53B low baseline | No |
| Profile | Where are we and where do we want to be | Current and Target Profiles | No |
| Assessment method | How do we verify controls | SP 800-53A | Assessors can be independent, but the method is not a certificate |

The final column surprises many students. A framework is not a certificate. An assessor can be accredited, and a system can be authorized, but the framework itself does not award a badge. Organizations that sell certification against a framework should be examined carefully.

## Mandatory, adopted, and voluntary

A useful three-part model separates the source of an obligation from the text of a document.

- Mandatory. The document binds an organization directly. FIPS standards bind federal agencies in the covered area.
- Adopted. The document becomes binding through an external instrument. A contract can require SP 800-53 Rev. 5. A regulator can require a control baseline. An internal policy can make a guideline mandatory for employees.
- Voluntary. The document offers guidance with no obligation. Most NIST Special Publications sit here until adopted.

The model explains why the same document can have different status in two organizations. SP 800-53 is voluntary guidance for a private startup. It is a contract requirement for a federal contractor. The text is identical. The obligation comes from elsewhere.

## Informative references and mappings

The Cybersecurity Framework uses the term informative reference for a document that provides guidance related to a subcategory. NIST publishes mappings that show how subcategories relate to other resources, including SP 800-53. The official CSRC page for SP 800-53 Rev. 5 also points to mapping files for the Cybersecurity Framework and the Privacy Framework.

A mapping has three important limits.

1. Mappings are not one-to-one. One control can support several outcomes. One outcome can require several controls.
2. Mappings are interpretations. A relationship table reflects the judgement of the people who built it.
3. Mappings age. A new revision of a catalog can change identifiers and wording.

NIST itself warns that mapping and crosswalk information should not be treated as proof of equivalence. This warning is important in cross-framework work. A team can reuse a mapping as a starting point. The team must still analyse scope and intent.

> [!warning]+ Avoid false equivalence
>
> Never write that two requirements are identical because a mapping table links them. State which parts overlap, which differ, and which have no counterpart.

## Practical work: classifying requirements in Python

The example below reads a small set of requirement records and classifies each one as mandatory, adopted, or voluntary. It also reports requirements that are poorly worded because they use "should" where an obligation was intended.

### Purpose

The script teaches precise language. It also produces a simple inventory that can support a control matrix.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Create a working folder and save the script there.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("requirements.json")

# Synthetic records for a lab exercise.
SAMPLE = [
    {
        "id": "R-01",
        "text": "The system shall record successful and failed logon events.",
        "source": "contract clause 4.2",
        "basis": "adopted"
    },
    {
        "id": "R-02",
        "text": "The organization should review access rights quarterly.",
        "source": "internal security policy draft",
        "basis": "voluntary"
    },
    {
        "id": "R-03",
        "text": "Federal systems must categorize information by impact level.",
        "source": "FIPS 199",
        "basis": "mandatory"
    }
]

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def classify(text):
    lowered = text.lower()
    if "shall" in lowered or "must" in lowered:
        return "obligation"
    if "should" in lowered:
        return "recommendation"
    return "unclear"

def analyse(records):
    rows = []
    for rec in records:
        strength = classify(rec["text"])
        flag = ""
        if rec["basis"] == "adopted" and strength != "obligation":
            flag = "adopted requirement uses non-mandatory language"
        rows.append((rec["id"], rec["basis"], strength, flag))
    return rows

if __name__ == "__main__":
    rows = analyse(load(DATA))
    print(f"{'ID':<6}{'Basis':<12}{'Language':<15}Flag")
    for rid, basis, strength, flag in rows:
        print(f"{rid:<6}{basis:<12}{strength:<15}{flag}")
```

### Explanation of the code

The `classify` function looks for the words shall, must, and should. It returns a simple language category. The `analyse` function compares the stated basis with the language. If a requirement is adopted but uses recommendation language, the script raises a flag. This is a common documentation defect. The output is a fixed-width table, which is easy to read in a terminal.

### Execution

Run `python classify_requirements.py`. To use real records, create `requirements.json` with the same field names. Keep the file under version control.

### Expected output format

Illustrative output, not tested here:

```text
ID    Basis       Language       Flag
R-01  adopted     obligation
R-02  voluntary   recommendation
R-03  mandatory   obligation
```

If R-02 were marked adopted, the flag column would explain the mismatch.

### Error handling and security considerations

The script assumes each record has the expected fields. A missing field will raise a Python exception. In production, add a validation step before analysis. Do not put personal data or confidential contract text into a local exercise file. Use synthetic wording.

### Limitations and testing method

The classifier uses simple word matching. It cannot detect an obligation hidden in a noun phrase. It does not assess whether a requirement is technically sound. To test it, add a record with the word "may" and confirm the result is `unclear`. Add an adopted record with "should" and confirm that a flag appears. Code validation status: NOT_TESTED in this environment.

## A worked example of careful wording

The difference between weak and strong wording is best seen in a before and after example.

Weak wording:

> The organization should consider restricting administrator privileges where appropriate.

Strong wording:

> The organization shall assign administrator privileges only to named accounts that have a documented approval. Access shall be reviewed every 90 days.

The second version states who, what, and when. It can be assessed. The first version cannot be assessed because the words consider and where appropriate leave unlimited discretion. When translating a framework outcome into policy, aim for the second form. Keep the framework language in the framework note. Write the policy language separately.

## Common mistakes and misconceptions

- Calling the Cybersecurity Framework a standard. It is a framework of outcomes.
- Claiming that a control catalog tells you which controls to implement. It does not. Selection and tailoring come later.
- Treating a baseline as a fixed answer. Baselines are starting points.
- Using advisory language in a policy that is meant to be mandatory.
- Assuming a mapping proves equivalence. It does not.
- Copying full tables from standards into personal notes. Explain them instead.

## Advanced considerations

Large organizations maintain a requirements register that links law, policy, framework outcomes, controls, and evidence. This is sometimes called a control matrix or a traceability matrix. Its value is not the spreadsheet. Its value is the explicit chain from a reason to a safeguard to proof of operation. A good matrix records the source version. A weak matrix records only a control identifier.

Another advanced topic is scope. A requirement can apply to an organization, a mission process, a system, or a component. Confusing these scopes creates audit findings. FIPS 199 categorization applies to information and information systems. A privacy baseline can apply across systems regardless of impact level. Framework profiles can be written for a whole enterprise or for one service. State the scope on every artifact.

These topics continue in [[03-NIST-CSF-2.0-Overview]], [[12-NIST-RMF-Overview]], and [[18-SP-800-53-Baselines-and-Tailoring]]. Related vocabulary from another framework is developed in [[05-CIS-Controls-v8.1-Architecture]] and [[01-ISO-and-IEC-Standardization]].

## Historical development of the vocabulary

The terms in this note were not defined in a single document. They grew out of different communities. Standards language came from engineering and metrology. Control language came from military and government security practice. Framework language came from risk management and executive reporting. Each community brought its own assumptions.

Engineering standards began as agreements about measurement and interfaces. A bolt with a given thread size must fit a nut made by another manufacturer. The standard states a requirement that both parties can verify. This tradition values precision and repeatability. When NIST writes a FIPS, it follows this tradition. The document states what must be true and leaves little room for interpretation.

Security control practice developed from the need to protect classified and sensitive information. Early control lists were checklists of actions. Over time, practitioners noticed that a checklist alone does not show whether a control works. This insight produced the idea of assessment. A control can be present in a policy document and still fail in operation. Assessment separates the design of a control from its behaviour.

Framework language became popular when senior leaders needed a compact way to discuss cybersecurity risk. A long control catalog is not useful in a board meeting. A framework reduces complexity by grouping outcomes into a small number of functions. The risk is that simplification can hide detail. A framework is therefore a communication tool, not a complete engineering specification.

Understanding this history helps a student choose the right artifact for an audience. Use a framework to communicate with leaders. Use a control catalog to plan engineering work. Use a standard to state what is mandatory. Use an assessment method to verify results.

## Normative language in more detail

The table earlier in this note introduced the words must, should, and may. A deeper look shows why these words cause so much trouble in practice.

A mandatory statement creates an obligation that can be audited. It needs a clear subject. The sentence "multi-factor authentication is required" does not say who is protected or which systems are in scope. The sentence "all interactive logons to production servers shall use multi-factor authentication" is much better. It names the population and the boundary.

A recommendation allows a deviation. The deviation should still be recorded. A team that decides not to follow a recommendation should write down the reason. This is the idea behind a tailored baseline. Removing or changing a control is acceptable when the rationale is explicit and an authority accepts the residual risk.

A capability statement such as "the tool can export logs" says nothing about whether the organization uses that capability. Marketing material often blurs this distinction. A product data sheet is not evidence of a control. The control exists only when the feature is enabled, configured, monitored, and used.

The word "compliant" also needs care. An organization is compliant with a requirement, not with a concept. Say "the system meets the baseline defined in SP 800-53B for a moderate-impact system as tailored and approved on this date." That sentence can be checked. Say "the system is NIST compliant" and the sentence means almost nothing.

> [!important]+ Write claims that can be checked
>
> A compliance claim should name the authority, the version, the scope, and the date. If any of these are missing, rewrite the claim.

## Detailed comparison of document roles

The following comparison extends the earlier table with practical detail.

- A framework defines outcomes. It rarely specifies a technology. It supports gap analysis and conversation. Its weakness is that two people can interpret an outcome differently.
- A standard defines a specification. It supports interoperability or mandatory behaviour. Its weakness is that it can become outdated when technology changes.
- A guideline defines a method. It supports consistent work by experts. Its weakness is that it is not binding unless adopted.
- A control catalog defines safeguards. It supports selection and assignment of responsibility. Its weakness is that it can encourage checklist thinking.
- A baseline defines a starting set. It supports rapid selection. Its weakness is that it reflects generic assumptions.
- A profile defines a state. It supports prioritization. Its weakness is that it captures a moment and must be refreshed.

No single artifact covers all needs. A mature program uses all of them and keeps the boundaries clear.

## Worked example: from outcome to evidence

This example shows how the vocabulary works in a single chain. The framework outcome concerns managing access with accounts and permissions. The chain is written in original words, not copied standard text.

1. Framework outcome. The organization grants access based on job duties and reviews it on a defined schedule.
2. Requirement. All privileged access shall be approved by the system owner before it is granted. Approval records shall be retained for the life of the account.
3. Control. The identity team uses an approval workflow tied to the ticketing system. Access is automatically revoked when the ticket closes without renewal.
4. Implementation. A group membership rule in the directory service maps job roles to privileged groups.
5. Evidence. The ticket export, the directory change log, and a quarterly review sign-off are stored in the evidence register.
6. Assessment. The assessor examines a sample of tickets, interviews the system owner, and tests whether a closed ticket removes access.
7. Risk decision. The authorizing official accepts the result or requires a plan of action for gaps.

Every step uses a different artifact. The outcome comes from the framework. The requirement comes from policy. The control comes from the catalog after tailoring. Evidence comes from operations. The assessment method comes from SP 800-53A. The decision comes from the Risk Management Framework.

## Operational considerations for teams

Teams that use these documents successfully establish a small set of rules.

- Keep a document register with exact versions and access dates.
- Assign an owner to each requirement. An unowned requirement will not be implemented consistently.
- Record the source of every control in a control matrix. Source means the requirement that justifies the control, not the tool that implements it.
- Separate design evidence from operating evidence. A policy proves design. A log proves operation.
- Mark every mapping as analytical. Add the date and the author.
- Review the register when a publication receives a revision or minor release.

These rules are simple but demanding. They require discipline over several years. The reward is that an assessor can follow the chain from a business need to a working safeguard without guesswork.

## Self-check questions

1. Give one example each of a framework, a standard, a guideline, and a control.
2. Why is a baseline different from a catalog?
3. What does the word shall communicate in a requirement?
4. Why are mapping tables not proof of equivalence?
5. How can a voluntary guideline become a mandatory requirement?

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [CSF 2.0 Informative References](https://www.nist.gov/cyberframework/informative-references) — NIST. Accessed 2026-11-27.
- [Computer Security Resource Center](https://csrc.nist.gov/) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53B Control Baselines](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST. Accessed 2026-11-27.
- [FIPS 199](https://csrc.nist.gov/pubs/fips/199/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-30 Rev. 1](https://csrc.nist.gov/pubs/sp/800/30/r1/final) — NIST. Accessed 2026-11-27.
