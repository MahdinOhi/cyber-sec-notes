---
title: SP 800-53 Control Families
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - sp800-53
  - control-families
  - control-identifiers
  - oscal
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
  - https://github.com/usnistgov/oscal-content
---

# SP 800-53 Control Families

> [!info]+ Key idea
>
> NIST SP 800-53 Revision 5 organizes security and privacy controls into twenty families. Each control has a stable identifier such as AC-2, and enhancements add detail such as AC-2(1). The catalog states what controls exist, not which ones a system must use.

## What the catalog contains

NIST Special Publication 800-53 Revision 5 is titled Security and Privacy Controls for Information Systems and Organizations. The original final version was published in September 2020. An errata update followed in December 2020. NIST issued a minor release, Release 5.2.0, on 27 August 2025. A student should check which version a document cites.

The catalog provides a structured set of safeguards. It covers both security and privacy. This combination means one control list can support both disciplines without separate catalogs. It is used across federal systems and widely adopted elsewhere.

The catalog does not tell an organization which controls to implement. Baselines in SP 800-53B provide starting sets. Tailoring adapts them. Assessment procedures in SP 800-53A explain how to verify them.

> [!important]+ Version discipline
>
> A control identifier can exist in several revisions with different wording. Always record the catalog revision and release when citing a control.

## The twenty families

The table lists the family abbreviation and title. The abbreviations form the first part of every control identifier.

| Abbrev | Family title |
|---|---|
| AC | Access Control |
| AT | Awareness and Training |
| AU | Audit and Accountability |
| CA | Assessment, Authorization, and Monitoring |
| CM | Configuration Management |
| CP | Contingency Planning |
| IA | Identification and Authentication |
| IR | Incident Response |
| MA | Maintenance |
| MP | Media Protection |
| PE | Physical and Environmental Protection |
| PL | Planning |
| PM | Program Management |
| PS | Personnel Security |
| PT | Personally Identifiable Information Processing and Transparency |
| RA | Risk Assessment |
| SA | System and Services Acquisition |
| SC | System and Communications Protection |
| SI | System and Information Integrity |
| SR | Supply Chain Risk Management |

The family list reflects Revision 5. Earlier revisions had fewer families. Supply chain risk management and the privacy-focused family were added in recent revisions. A student reading older material may see a shorter list.

## Control identifiers

A control identifier has a family prefix and a number. Examples include AC-2, AU-6, and IR-4. The number does not imply importance or order of implementation. It is an identifier within the family.

An enhancement adds a number in parentheses. AC-2(1) is an enhancement of AC-2. Enhancements provide additional detail related to the base control. A control can have several enhancements.

Parameter assignments appear inside control statements. The catalog uses assignment statements where the organization must choose a value. A control may say that records are retained for an organization-defined period. The system plan must state the period.

Each control entry includes explanatory material. It typically contains a statement, a discussion, related controls, and references. The statement is the requirement. The discussion explains intent. Related controls point to connected safeguards.

## Functionality and assurance

The catalog addresses two perspectives. Functionality concerns what a control does. A control that requires access review describes a function. Assurance concerns confidence that the function works. Evidence, testing, and independent assessment provide assurance.

A plan that lists controls without evidence has functionality on paper but little assurance. This distinction explains why assessment is a separate publication.

## Catalog diagram

The diagram below shows the catalog hierarchy.

```mermaid
flowchart TD
  CAT["SP 800-53 Revision 5 catalog"] --> FAM["20 control families"]
  FAM["20 control families"] --> CTRL["Base controls"]
  CTRL["Base controls"] --> ENH["Control enhancements"]
  CTRL["Base controls"] --> PARAM["Assignment parameters"]
  CTRL["Base controls"] --> DISC["Discussion and related controls"]
  FAM["20 control families"] --> BASE["Baselines in SP 800-53B"]
  BASE["Baselines in SP 800-53B"] --> TAIL["Tailoring for a system"]
  CTRL["Base controls"] --> A5["Assessment procedures in SP 800-53A"]
  TAIL["Tailoring for a system"] --> SSP["System security plan"]
  A5["Assessment procedures in SP 800-53A"] --> EVID["Assessment evidence"]
```

The diagram shows one catalog feeding three uses. Baselines select starting controls. Assessment procedures verify them. Tailoring records the decisions for a system.

## Practical work: reading OSCAL control data in Python

NIST publishes the catalog in machine-readable form through the OSCAL content repository. The example below reads a local JSON file with the same structure and lists families.

### Purpose

The script demonstrates how to extract family identifiers and control counts from a catalog file.

### Prerequisites and dependencies

Use Python 3.9 or later. No packages are needed. Download the official OSCAL catalog JSON from the NIST repository if you want real data. For this lab, use a small synthetic file named `catalog_sample.json`.

### Complete code

```python
import json
from pathlib import Path

DATA = Path("catalog_sample.json")

SAMPLE = {
    "catalog": {
        "groups": [
            {"id": "ac", "title": "Access Control", "controls": [{"id": "ac-1"}, {"id": "ac-2"}]},
            {"id": "at", "title": "Awareness and Training", "controls": [{"id": "at-1"}, {"id": "at-2"}]}
        ]
    }
}

def load(path):
    if path.exists():
        return json.loads(path.read_text(encoding="utf-8"))
    return SAMPLE

def list_families(data):
    rows = []
    for group in data["catalog"]["groups"]:
        rows.append((group["id"].upper(), group["title"], len(group.get("controls", []))))
    return rows

if __name__ == "__main__":
    for abbrev, title, count in list_families(load(DATA)):
        print(f"{abbrev:<5} {title:<45} {count}")
```

### Explanation of the code

The script reads a catalog structure with groups and controls. It prints the abbreviation, title, and number of base controls. A real catalog file has more fields, but the structure is the same.

### Execution

Run `python list_families.py`. To use official data, place the OSCAL JSON file in the folder under the expected name.

### Expected output format

Illustrative output, not tested here:

```text
AC    Access Control                                 2
AT    Awareness and Training                         2
```

### Error handling and security considerations

The script assumes a valid structure. Add validation for real use. Download catalog data only from the official NIST repository. Record the source and retrieval date.

### Limitations and testing method

The count includes base controls only. Enhancements are nested and are not counted here. To test it, add a group with one control and confirm the count. Code validation status: NOT_TESTED in this environment.

## Family-by-family orientation

A student does not need to memorize every control. A working understanding of each family is useful.

Access Control covers who may use system resources and under what conditions. It includes account management, least privilege, and remote access.

Awareness and Training covers how personnel learn their security responsibilities. It includes training content and records.

Audit and Accountability covers recording and reviewing events. It supports detection and investigation.

Assessment, Authorization, and Monitoring covers the RMF steps that evaluate controls and maintain authorization.

Configuration Management covers baselines, changes, and settings. It keeps systems aligned with approved states.

Contingency Planning covers continuity and recovery. It supports the Recover function.

Identification and Authentication covers proving identity and managing credentials.

Incident Response covers handling events from detection through lessons learned.

Maintenance covers repairs and maintenance activities, including remote maintenance.

Media Protection covers storage, handling, and disposal of media.

Physical and Environmental Protection covers facilities, equipment, and environmental risks.

Planning covers security plans and related planning documents.

Program Management covers organization-level management of the security program.

Personnel Security covers screening, onboarding, and departure.

PII Processing and Transparency covers privacy controls for personal data.

Risk Assessment covers identifying and evaluating risk.

System and Services Acquisition covers security in purchasing and development.

System and Communications Protection covers boundaries, network controls, and cryptography.

System and Information Integrity covers flaws, malicious code, and information accuracy.

Supply Chain Risk Management covers risk from suppliers and products.

This orientation helps a student find the right family when analysing a requirement. A question about access belongs in AC. A question about logging belongs in AU. A question about providers belongs in SR.

## Identifier anatomy in depth

An identifier is more than a label. It carries meaning about scope.

The family prefix groups related controls. AC controls concern access. AU controls concern audit.

The number distinguishes controls inside the family. AC-2 is account management. AC-3 is access enforcement. The numbers are stable within a revision, but they can be reused in a different revision with changed wording.

An enhancement is subordinate to a base control. AC-2(1) cannot be selected without understanding AC-2. In practice, enhancements are often selected as part of tailoring. A baseline may include some enhancements and not others.

A parameter assignment is not part of the identifier. It is a value chosen by the organization. Record parameters separately so a reviewer can see them.

Control identifiers should never be invented. If a note needs to describe a safeguard and the identifier is uncertain, describe it in words. Check the official catalog before adding an identifier.

## Catalog change management

A catalog changes through revisions, updates, and minor releases. Each change type has a different effect.

A full revision can reorganize controls and add families. A revision requires a migration plan for existing system documentation.

An errata update corrects errors. It usually does not change control meaning. A team should still record it.

A minor release can add controls and enhancements. Release 5.2.0 in August 2025 added items such as SA-24 and SI-02(07) and revised SI-07(12). A team using those identifiers must confirm the release.

Change management means tracking which catalog version each system plan uses. A program with mixed versions cannot compare results. Set a target version and migrate plans deliberately.

## Machine-readable formats

NIST provides OSCAL content for the catalog. OSCAL supports catalogs, profiles, component definitions, system security plans, and assessment results.

Machine-readable data helps automate several tasks. A team can generate a baseline from a catalog. It can compare a system plan with a profile. It can validate that every selected control exists.

Automation needs provenance. Record the repository path, tag, and retrieval date. A file without provenance may be old or modified.

Do not edit official catalog data in place. Keep a copy and record changes. A modified catalog needs a clear reason and an owner.

## Common mistakes expanded

A frequent error is treating the catalog as a checklist of equal items. Controls differ in importance by system. Tailoring exists for that reason.

Another error is assuming that a control title describes everything. The statement and discussion matter. A control about audit can include review and reporting requirements.

A third error is ignoring related controls. A safeguard often depends on another. A control about access enforcement relates to account management and audit.

A fourth error is copying control text into many documents. This creates version drift. Link to a controlled catalog and explain the control in your own words instead.

## Relationship to the Cybersecurity Framework

The Cybersecurity Framework states outcomes. SP 800-53 states controls. NIST publishes mappings between them. These relationships help a team find controls that support a chosen outcome.

A mapping is not an equivalence. One control can support several outcomes. One outcome can require several controls. The relationship is a network.

Use the framework to decide what matters. Use the catalog to decide what to implement. Use baselines to start. Use tailoring to fit the system.

A profile that lists framework subcategories is not a control plan. A control plan that lists SP 800-53 identifiers is not a profile. Keep the two artifacts distinct and link them.

## Control selection workflow

A practical workflow connects the catalog to a system.

1. Record impact levels from categorization.
2. Choose the matching baseline from SP 800-53B.
3. Review each control for applicability.
4. Set parameter values.
5. Add controls for risks the baseline misses.
6. Record compensating controls where needed.
7. Document the result in the system security plan.
8. Assign owners and evidence requirements.

Each step needs a record. A decision that is not recorded cannot be reviewed. The system security plan holds the record.

Review the workflow after a catalog update. New controls may affect the baseline. A migration plan should list the changes and the systems affected.

## Parameters in depth

Assignment parameters are a important part of control selection. They turn a general statement into an organization-specific rule.

Common parameter types include time intervals, named roles, approved tools, retention periods, and lists of events. A time interval might state how often access is reviewed. A named role might state who approves an exception.

Choose values that fit risk tolerance. A high-impact system may need shorter review intervals. A low-impact system may use longer ones. The value should be defensible.

Record the source of each value. A value derived from policy is different from one chosen informally. A reviewer wants to know which.

Review parameters after incidents. An incident may show that an interval is too long. The update becomes an improvement item.

## Evidence considerations

Controls need evidence of operation. Evidence types vary by family.

Access control evidence includes account lists, review records, and configuration exports. Audit evidence includes log settings and sample records. Configuration evidence includes baselines and drift reports. Incident evidence includes case records and exercise reports.

Evidence should have a date, a scope, and an owner. A file without these fields is hard to use in assessment.

Store evidence in a controlled register. The register describes the system in detail and may reveal weaknesses. Limit access.

## Historical evolution

The catalog has changed substantially over time. Revision 4 contained a smaller set of families and separate privacy controls in an appendix. Revision 5 integrated security and privacy into one catalog. It added the Supply Chain Risk Management family and the PII Processing and Transparency family. It removed some markers that earlier revisions printed beside controls. Baselines moved to a separate publication.

This history explains why older system plans look different. A plan built against Revision 4 may list priority markers and baseline tags. A plan built against Revision 5 points to SP 800-53B for baselines.

Migration is a real task. An organization cannot simply relabel old identifiers. It must compare the old and new control sets, identify additions and removals, and update parameters. NIST provides comparison workbooks to help.

## Family interactions

Families are not isolated. A safeguard often spans several.

Access control depends on identification and authentication. A permission decision is only as good as the identity it uses.

Audit and accountability depends on configuration management. Logging must be enabled and kept enabled.

Incident response depends on audit data and access control. Without logs, investigation is weak. Without least privilege, incidents spread.

Contingency planning depends on configuration management and media protection. A backup is part of the configuration and must be protected.

Supply chain risk management depends on system and services acquisition. Requirements for suppliers must appear in contracts.

Program management supports every family. A security program without management structure will not sustain controls.

Recognizing these interactions prevents a narrow checklist mindset. A team should ask what a control depends on and what depends on it.

## Study strategies

A student can learn the catalog in layers.

First, learn the twenty abbreviations and titles. This takes repeated short review.

Second, learn one representative control from each family. A concrete example makes the family memorable.

Third, learn how identifiers and enhancements work. Practise reading an identifier without looking it up.

Fourth, learn the relationship to baselines and assessment. This turns the catalog from a list into a system.

Avoid trying to memorize all controls. Professional practitioners look them up. The skill is knowing where to look and how to apply what you find.

## Final perspective

The catalog is the technical heart of the NIST control family. It provides a common vocabulary for safeguards. A student should leave this note able to name the families, read an identifier, and explain what the catalog does not decide.

## Control statements explained

A control entry has several parts. Understanding them helps a student read the catalog accurately.

The statement is the requirement. It uses careful language and assignment statements. It is the part that a system plan addresses.

The discussion explains why the control exists and how it is used. It is guidance, not an additional requirement.

Related controls point to other entries. These links help a team avoid gaps. A control rarely stands alone.

References point to other publications. They provide background and deeper detail.

The catalog also provides a structure for enhancements. An enhancement narrows or strengthens the base control. Selecting an enhancement adds a specific expectation.

## Using the catalog in policy

Policy should not be a copy of the catalog. A policy states organizational rules. The catalog supplies raw material.

Translate a control into a policy with a named owner, a scope, and a requirement that people can follow. "The organization shall review privileged access every ninety days" is a policy statement. The catalog control is the source.

Keep the trace. A policy register should note which controls each policy supports. A reviewer can then see why the policy exists.

Do not promise more in policy than the system can deliver. An unachievable policy creates routine exceptions. Exceptions weaken the control.

## Common control identification

Some controls are inherited. The catalog does not mark inheritance for a particular organization. That decision belongs to the system plan.

Identify a common control by asking whether another provider operates it for several systems. An enterprise identity service is a typical case. Record the provider and the scope.

Inheritance does not remove the need for evidence. The provider's assessment report supports the system. A system owner should confirm that the evidence covers the system.

Hybrid controls combine provider and system elements. Record both. An assessor will examine each part.

## Relationship to SP 800-53A

SP 800-53A provides assessment procedures aligned to the catalog. Each procedure relates to a control. The assessor selects relevant procedures and tailors them.

A control without an assessment procedure would be hard to verify. The two publications are designed to be used together. SP 800-53 says what the safeguard is. SP 800-53A shows how to examine it.

The catalog also supports OSCAL profiles and system plans. Machine-readable data helps connect selection to assessment without manual copying.

## Practical orientation exercise

A short exercise builds familiarity. Pick one family and list three real safeguards you have seen in a lab or workplace. Match each safeguard to a control title in the catalog. Write the identifier only after checking the official source.

Next, choose one safeguard and write a parameter value for it. State where the value came from. Add one piece of evidence that would prove the safeguard operates.

Repeat with a different family. The exercise turns a long list into a working map.

## Common mistakes and misconceptions

- Inventing control identifiers.
- Assuming the number in an identifier shows importance.
- Treating the catalog as a mandatory control set.
- Ignoring enhancements.
- Citing a revision without stating it.
- Copying full control text instead of explaining it.

## Links to later notes

Baselines and tailoring appear in [[18-SP-800-53-Baselines-and-Tailoring]]. Assessment appears in [[19-SP-800-53A-Assessments]]. The formal publication is described in [[22-SP-800-53-Security-Controls]].

## Evidence that supports catalog use

An assessor expects to see a catalog version record, a selected control list, tailoring rationale, parameter values, and evidence links. A team that cannot state its catalog version will struggle to explain its selection.

Keep a short register of catalog sources. Record the publication, revision, release, retrieval date, and file location. Update it when a new release appears. A decision to migrate should be recorded with the reasons.

## Closing perspective

The catalog is a shared vocabulary for safeguards. Twenty families cover the full range of security and privacy work. Identifiers let teams refer to the same control without ambiguity. Enhancements and parameters add precision. The catalog does not select, implement, or assess controls. Those decisions belong to the RMF and to the people accountable for the system.

## Study note on identifiers

Identifiers are the working language of the catalog. Learn to read them without looking them up. The prefix names the family. The number names the control inside that family. A parenthesized number names an enhancement of the base control. AC-2(1) belongs to AC-2, which belongs to Access Control. This structure helps when a control is referenced in a plan, a report, or a script. It also helps to know what an identifier does not tell you. It does not state the parameter values chosen for your system. It does not state whether the control is implemented. It does not state the catalog revision. Those facts belong in the system plan. Never guess an identifier. A wrong identifier in an assessment report can send a team to examine the wrong safeguard.

## Self-check questions

1. How many families are in Revision 5?
2. What does AC-2(1) mean?
3. What is an assignment parameter?
4. What is the difference between functionality and assurance?
5. Which publication provides baselines?

## References

- [NIST SP 800-53 Rev. 5 with updates](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-27.
- [OSCAL content repository](https://github.com/usnistgov/oscal-content) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53B](https://csrc.nist.gov/pubs/sp/800/53/b/upd1/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST. Accessed 2026-11-27.
- [NIST SP 800-37 Rev. 2](https://csrc.nist.gov/pubs/sp/800/37/r2/final) — NIST. Accessed 2026-11-27.
