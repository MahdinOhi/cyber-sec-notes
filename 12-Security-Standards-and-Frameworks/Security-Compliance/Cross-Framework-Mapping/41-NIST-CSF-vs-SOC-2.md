---
title: NIST CSF vs SOC 2
module: Security Standards and Frameworks
category: Security Compliance
difficulty: Advanced
tags:
  - security-compliance
  - cross-framework-mapping
  - nist-csf
  - soc-2
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://www.nist.gov/cyberframework
  - https://www.aicpa-cima.com/
---

# NIST CSF vs SOC 2

This note maps NIST Cybersecurity Framework version 2.0 to SOC 2. It explains why the mapping is useful, where the documents overlap, where they differ, and which items have no equivalent. The relationship labels are analytical. The fictional Meridian DataWorks case is invented.

> [!info]+ Key idea
>
> NIST CSF 2.0 organizes risk outcomes. SOC 2 produces an attestation report against Trust Services Criteria. The Security criterion overlaps strongly with CSF outcomes, but report types, service commitments, and non-security criteria have no CSF equivalent.

## Source limitations

NIST CSF 2.0 is verified from the official NIST page on 2026-11-27. That page includes an Informative References section described as mappings. AICPA article paths returned HTTP 404 during research on the same date, so this note does not assert a Trust Services Criteria revision as verified. No official NIST-to-SOC 2 crosswalk was verified. Every row here is analytical.

## Why this mapping is useful

1. Structure for SOC 2 programs. Teams often use CSF Functions to organize the controls they will present in a SOC 2 examination.
2. Outcome language. CSF helps explain why a control exists to executives who do not read audit reports.
3. Reuse of assessments. A CSF gap assessment can feed the readiness work for a SOC 2 examination.
4. Customer conversations. A provider can show how its security program maps to both a widely known framework and an issued report.

Meridian used a CSF-based internal view and a SOC 2 Type II report for customers. The mapping connected them.

## Structure of each framework

NIST CSF 2.0 has six Functions: Govern, Identify, Protect, Detect, Respond, and Recover. Categories and Subcategories add detail. Profiles select outcomes for a context. Tiers describe maturity of risk management practice.

SOC 2 is an attestation engagement under AICPA standards. The Trust Services Criteria cover Security, Availability, Processing Integrity, Confidentiality, and Privacy. Security is the Common Criteria set. A Type I report covers a point in time. A Type II report covers a period. The examination covers a system and service commitments to users. Subservice organizations may be carved out or included.

## Mapping diagram

```mermaid
flowchart TD
  CSF["NIST CSF 2.0"] --> GV["Govern"]
  CSF --> ID["Identify"]
  CSF --> PR["Protect"]
  CSF --> DE["Detect"]
  CSF --> RS["Respond"]
  CSF --> RC["Recover"]
  CSF --> PROFILE["Profiles and Tiers"]
  SOC["SOC 2"] --> SEC["Security Common Criteria"]
  SOC --> AVAIL["Availability"]
  SOC --> PI["Processing Integrity"]
  SOC --> CONF["Confidentiality"]
  SOC --> PRIV["Privacy"]
  SOC --> TYPE["Type I and Type II"]
  GV --> SEC
  ID --> SEC
  PR --> SEC
  DE --> SEC
  RS --> SEC
  RC --> SEC
  PROFILE --> N1["No SOC 2 equivalent"]
  AVAIL --> N2["No direct CSF equivalent"]
  PI --> N3["No direct CSF equivalent"]
  PRIV --> N4["No direct CSF equivalent"]
  TYPE --> N5["No CSF equivalent"]
```

The diagram shows that all six CSF Functions contribute to the Security criterion. The other criteria and the report types sit outside that overlap.

A second diagram shows how one Function can serve several criteria.

```mermaid
flowchart LR
  A["CSF Protect outcomes"] --> B["Security criterion"]
  A --> C["Confidentiality criterion"]
  D["CSF Recover outcomes"] --> E["Availability criterion"]
```

One outcome can influence more than one criterion. The mapping must name which part applies.

## Overlapping themes

| Theme | CSF side | SOC 2 side | Label | Scope note |
|---|---|---|---|---|
| Governance and risk | Govern outcomes | Control environment and risk criteria | Substantive overlap | SOC 2 criteria are high level |
| Asset management | Identify outcomes | Security criterion asset area | Substantive overlap | CSF is more outcome-specific |
| Identity and access | Protect outcomes | Security criterion access area | Direct overlap at theme level | Detail differs |
| Awareness and training | Protect outcomes | Security criterion awareness area | Substantive overlap | SOC 2 tests operation |
| Data protection | Protect outcomes | Security and Confidentiality criteria | Partial overlap | CSF does not express confidentiality commitments |
| Monitoring | Detect outcomes | Security criterion monitoring area | Substantive overlap | SOC 2 expects defined review |
| Incident response | Respond outcomes | Security criterion incident area | Substantive overlap | Reporting duties differ |
| Recovery | Recover outcomes | Availability criterion | Partial overlap | SOC 2 includes service commitments |
| Supply chain | Govern outcomes | Security criterion vendor area | Substantive overlap | Subservice concepts differ |
| Configuration | Protect outcomes | Security criterion change area | Substantive overlap | CSF is outcome-based |

Labels and pairings are analytical.

## Differing requirements

1. Voluntary framework versus attestation. CSF is guidance. SOC 2 results in a report issued by an independent firm.
2. Profiles and Tiers. CSF Profiles and Tiers have no SOC 2 counterpart.
3. Non-security criteria. Availability, Processing Integrity, Confidentiality, and Privacy cover topics outside the CSF's security outcomes.
4. System and service commitments. SOC 2 evaluates controls against commitments made to users. CSF has no equivalent concept.
5. Report types and period. Type I and Type II impose different evidence expectations. CSF has no report types.
6. Subservice organizations. SOC 2 defines carve-out and inclusive methods. CSF addresses supply chain risk but has no report mechanism.
7. Evidence expectations. A SOC 2 examiner needs evidence covering the report period. A CSF assessment can be a snapshot.

## Requirements with no equivalent

- CSF Profiles have no SOC 2 equivalent.
- CSF Tiers have no SOC 2 equivalent.
- SOC 2 Type I and Type II report types have no CSF equivalent.
- SOC 2 service commitments and system description have no CSF equivalent.
- SOC 2 subservice organization treatment has no CSF equivalent.
- The Availability and Processing Integrity criteria have no direct CSF category. Recover and Identify outcomes overlap but do not cover service commitments.
- The Privacy criterion has no CSF equivalent. CSF 2.0 is cybersecurity focused.
- SOC 2 report restriction and distribution rules have no CSF equivalent.

> [!important]+ Analytical statement
>
> This list is this note's analysis. Confirm with the current NIST material and with the audit firm. No official crosswalk was verified.

## Interpreting partial mappings

Use a scope note that names the missing part. Example: Meridian mapped a Recover outcome to the SOC 2 Availability criterion. The recovery procedure matched. The criterion also expected the organization to meet contractual uptime commitments. That was not part of the recovery procedure. The label remained partial and the scope note named the commitments.

The Confidentiality criterion was partially covered by Protect data outcomes. The internal controls protected data at rest and in transit. The criterion also covered promises made to customers about handling their data. Those promises were in contracts, not in the control set.

## Maintaining the mapping

- Pin CSF to 2.0. Pin the Trust Services Criteria revision after manual verification.
- Consult the NIST Informative References when NIST updates them.
- Re-read AICPA material when the audit firm reports a change.
- Align the CSF profile with the SOC 2 system description. Differences need a written explanation.
- Set a recheck date. Meridian uses 2027-02-28 and sooner if either side changes.
- Record reviewer and reason for every change.

## False equivalence traps

- Claiming a CSF Profile is a SOC 2 report. It is not.
- Treating the Security criterion as covering all CSF Functions. The Functions overlap, but the report still tests specific criteria.
- Assuming a Type II report covers every CSF outcome. It does not.
- Using a mapping to assert compliance with a framework the organization never adopted.
- Ignoring non-security criteria because the security overlap looks complete.

## Fictional example

Meridian built a CSF current profile in early 2026. It then mapped that profile to the Trust Services Criteria for its SOC 2 readiness work. The mapping showed strong overlap for Govern, Identify, Protect, Detect, Respond, and Recover against the Security criterion. It also showed that Availability and Confidentiality needed separate artifacts.

One row was corrected. The analyst had mapped the CSF Recover outcomes to Availability as a direct overlap. The reviewer pointed out that Meridian's contractual uptime commitment was a separate obligation. The label changed to partial. The scope note made the gap visible before the examination. The auditor later asked about that commitment, and the team had a documented answer.

## Practical: criterion coverage from a profile

The script below reads a fictional CSF profile and counts which Trust Services Criteria have at least one mapped outcome. It uses the standard library.

Purpose: show where separate work is needed for non-security criteria. Prerequisites: Python 3.8 or later and a JSON file. Dependencies: none. No secrets are used.

```python
# criterion_coverage.py
# Fictional data. NOT_TESTED unless executed locally.
import json
from collections import Counter


def criterion_counts(rows):
    counts = Counter()
    for row in rows:
        for criterion in row.get("criteria", []):
            counts[criterion] += 1
    return counts


if __name__ == "__main__":
    with open("csf_soc2.json", encoding="utf-8") as handle:
        rows = json.load(handle)
    for name, count in sorted(criterion_counts(rows).items()):
        print(f"{name}: {count}")
```

Expected output format: one line per criterion with a count. This output is illustrative and was not produced by execution. Error handling: invalid JSON raises `JSONDecodeError`. Missing files raise `FileNotFoundError`. Security considerations: internal fictional data only. Limitations: a count does not show depth of coverage. Testing method: add a row mapped to `Privacy` and confirm a new line. Validation status: NOT_TESTED.

## Summary

NIST CSF 2.0 and SOC 2 overlap through the Security criterion. They differ in purpose, profiles and tiers, non-security criteria, service commitments, and report types. Use NIST Informative References where relevant, verify AICPA material manually, label all other rows analytical, and name missing parts in partial mappings. Related notes are [[39-ISO-27001-vs-NIST-CSF]], [[40-ISO-27001-vs-SOC-2]], and [[49-Master-Cross-Framework-Matrix]].

### Detailed worked mapping rows

The table below expands the pair into rows with scope notes. Labels are analytical. SOC 2 criterion names are used because the revision requires manual verification.

| CSF 2.0 area | SOC 2 side | Label | Scope note |
|---|---|---|---|
| Govern risk outcomes | Control environment and risk criteria | Substantive | SOC 2 criteria are high level |
| Govern supply chain | Vendor criteria | Substantive | Subservice methods differ |
| Identify asset outcomes | Security asset criteria | Substantive | CSF is more outcome-specific |
| Protect identity outcomes | Security access criteria | Direct at theme level | Detail differs |
| Protect awareness outcomes | Security awareness criteria | Substantive | SOC 2 tests operation |
| Protect data outcomes | Confidentiality criterion | Partial | Customer commitments are separate |
| Detect monitoring outcomes | Security monitoring criteria | Substantive | Review expectations differ |
| Respond incident outcomes | Security incident criteria | Substantive | Reporting duties differ |
| Recover outcomes | Availability criterion | Partial | Service commitments not covered |
| No CSF category | Processing Integrity criterion | No equivalent | No direct outcome set |
| No CSF category | Privacy criterion | No equivalent | CSF is cybersecurity focused |
| Profiles | No equivalent | No equivalent | SOC 2 has no profile construct |
| Tiers | No equivalent | No equivalent | SOC 2 has no maturity scale |
| No CSF equivalent | Type I and Type II reports | No equivalent | No report types in CSF |

### What the official sources cover and what they do not

NIST provides Informative References on the CSF page. Those references are not a SOC 2 crosswalk. The AICPA article paths returned HTTP 404 during research, so no criteria revision is asserted.

No official NIST-to-SOC 2 mapping was verified. Community crosswalks exist and can be useful as leads. A lead is not an official source. Every row in this note is analytical.

### Five false equivalence scenarios for this pair

1. "A CSF Profile is a SOC 2 report." It is not. A report is issued by an examiner.
2. "The Security criterion covers all CSF Functions." The Functions overlap but are not identical.
3. "A Type II report covers every CSF outcome." It covers the criteria and period in the report.
4. "Non-security criteria are outside security work." They can depend on security controls but are separate obligations.
5. "CSF maturity Tiers can be read from a SOC 2 report." No Tier is expressed in a SOC 2 report.

### Maintenance triggers for this pair

- NIST updates CSF material.
- AICPA guidance changes after manual verification.
- The SOC 2 system description changes.
- The internal Target Profile changes.
- A SOC 2 exception appears in a mapped area.
- A new service commitment is added to a customer contract.

The contract trigger matters. A new uptime promise changes the Availability analysis without changing any security control.

### A fictional review dialogue

Reviewer: "You mapped Recover to Availability as substantive." Mapper: "Both concern restoration." Reviewer: "Does our recovery procedure cover the 99.9 percent uptime promise?" Mapper: "No, that is in the customer contract." Reviewer: "Partial. Name the promise." The reviewer then asked about Processing Integrity. The mapper had mapped it to Protect configuration outcomes. "That is a contextual link, not a substantive overlap. The intents are different."

### Detailed practical: commitment tracking

The script below lists fictional service commitments that have no CSF mapping. It uses the standard library.

```python
# commitments.py
# Fictional data. NOT_TESTED unless executed locally.
commitments = [
    {"name": "uptime", "mapped": False},
    {"name": "data residency", "mapped": False},
    {"name": "incident notification", "mapped": True},
]


def unmapped(items):
    return [item["name"] for item in items if not item["mapped"]]


if __name__ == "__main__":
    print(unmapped(commitments))
```

Purpose: keep SOC 2 commitments visible when they have no CSF outcome. Prerequisites: Python 3.8 or later. Dependencies: none. No secrets. Expected output format: a list of commitment names. With the values above, `uptime` and `data residency` appear. This output is illustrative and was not produced by execution. Error handling: a missing `mapped` key raises `KeyError`. Security considerations: internal fictional data only. Limitations: the list is a teaching sample. Testing method: set `mapped` to true for uptime and confirm it disappears. Validation status: NOT_TESTED.

### Background: outcome framework and attestation criteria

NIST CSF 2.0 and the SOC 2 Trust Services Criteria both describe security in terms of outcomes. That makes them look similar. They are used differently. A CSF profile is an internal selection of outcomes. A SOC 2 report is an external product issued after an examination.

The CSF is designed for any organization. SOC 2 is designed for service organizations that provide services to user entities. The criteria include concepts such as service commitments and subservice organizations. Those concepts have no CSF counterpart because the CSF does not model a service relationship.

### Worked example: incident response

Meridian's incident work has four facets. Detection comes from centralized logging. Escalation follows a documented runbook. A timeline is recorded in the ticket system. Customers are notified under contract. Detection and escalation map to the Security criterion as substantive overlap. The timeline maps to a Respond outcome as substantive overlap. Customer notification maps to a service commitment and to the Availability criterion in some engagements.

The team wrote four rows. The customer notification row was no equivalent to a single CSF outcome. The scope note named the contract clause. The report criterion was tracked separately. A single "incident response maps to Respond" row would have hidden the commitment.

### Worked example: processing integrity

Processing Integrity has no direct CSF category. Meridian mapped it to Protect configuration outcomes as a contextual link only. The team documented that a contextual link means "related topic, not the same obligation." A reader who needs assurance about processing integrity must look at the SOC 2 report, not the CSF profile.

### Common questions

"Can we use a CSF profile as a SOC 2 readiness tool?" Yes, as an internal organizing tool. It is not a substitute for the examination.

"Does a Type II report cover the whole window?" It covers the criteria and controls described in the report. It does not cover every CSF outcome.

"What if a service commitment changes mid-period?" The system description and the report may need to reflect the change. The mapping should be reviewed.

### Operational use

Meridian's readiness team uses CSF Functions to organize controls. The auditor uses the criteria. The mapping is a bridge. It is reviewed before each examination so that a new commitment does not sit outside the view.

### Additional operational detail

Meridian's readiness process uses the pair in a specific order. First the team writes a current profile. Then it maps each outcome to the criteria in the SOC 2 engagement. Then it checks which criteria have no profile outcome. Those are the areas that need separate work. In the fictional 2026 engagement, the unmapped criteria were Processing Integrity and Privacy. The team created separate control records for both rather than stretching the profile.

The pair also supports the observation window. A Type II report covers months. The profile is a snapshot. Meridian uses monitoring data to show that outcomes held throughout the window. The mapping tells the examiner where to find that data. It does not create the data.

### Ten questions to ask about a row

1. Which CSF Function and Category are meant?
2. Which Trust Services Criterion is meant?
3. Is the criteria revision pinned or verified?
4. Is the direction stated?
5. Is the label the weakest honest label?
6. Is there a scope note?
7. Does the criterion include a service commitment?
8. Is there monitoring data covering the full window?
9. Is the row marked analytical?
10. When was it last reviewed?

The eighth question is specific to this pair. A control that passed at the start of the window may have failed later. The mapping link is static. The evidence must cover the period.

### A note on tiers and maturity

CSF Tiers describe how mature an organization's risk management practice is. A SOC 2 report does not assign a maturity level. A provider cannot say its report proves Tier 3. That claim would be a false equivalence. Meridian keeps its Tier assessment in an internal document and does not attach it to the report.

### A note on distribution

The SOC 2 report has a defined distribution. The CSF profile is internal. A mapping document that cites both must carry the same restriction as the report. Meridian labels the mapping internal and requires approval before sharing it with a customer.

### Closing interpretation

The pair is strongest across the Security criterion and weakest everywhere else. Profiles, Tiers, report types, service commitments, and non-security criteria have no cross-equivalent. Those five gaps explain most of the work that remains after a SOC 2 examination. A good mapping makes that work visible early.

### Quick reference and final checks

Use CSF for internal risk outcomes and profiles. Use SOC 2 for an external attestation about a service organization. Pin CSF to 2.0. Verify the criteria revision manually. Use NIST Informative References only as orientation. No official NIST-to-SOC 2 crosswalk was verified, so all rows are analytical.

Five checks catch most errors. First, confirm that type I and type II report types have no CSF equivalent. Second, confirm that Profiles and Tiers have no SOC 2 equivalent. Third, confirm that Processing Integrity and Privacy have no direct CSF category. Fourth, confirm that service commitments are listed separately. Fifth, confirm that monitoring evidence covers the whole report window.

The strongest overlap is the Security criterion against all six Functions. The weakest areas are the non-security criteria and the report constructs. A provider that publishes a profile should label it internal. A provider that issues a report should respect its distribution rule. Confusing the two undermines both.

### A note on service organizations

SOC 2 is designed for organizations that provide services to user entities. The criteria therefore include concepts that the CSF does not model. Subservice organizations can be carved out or included. User entities rely on the report. None of those relationships exists in the CSF. That is why the mapping needs a no-equivalent row for each.

### A note on readiness

Meridian used a current profile to organize its readiness work. The profile was not shared with customers. The issued report was. The mapping explained to staff why both documents existed. That internal explanation prevented a common error: sending the profile to a customer as if it were assurance.

### One last check

Confirm that every report-related row says which product is being discussed. A SOC 2 report is an examiner's product. A CSF profile is an internal product. A mapping that mixes them in one cell creates a false equivalence even when the labels look careful. Meridian's fictional review caught one such cell in the 2026 readiness pack and rewrote it.

### A note on evidence windows

A Type II report covers a window. A profile can be updated at any time. When the two are compared, the profile must be the version that existed during the window. A newer profile applied to an old report changes the meaning of the comparison. Keep both dates on the comparison page.

### Closing sentence

An honest pair keeps the profile internal and the report restricted. Neither document becomes the other through a mapping row. The mapping only tells a reader where to look next.

## References

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27. Informative References section described as mappings.
- [AICPA CIMA](https://www.aicpa-cima.com/) — AICPA CIMA. Article paths returned HTTP 404 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [ISO 27001 official page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Manual verification required. Accessed 2026-11-27.
- [CIS Controls v8.1](https://www.cisecurity.org/controls/v8-1) — Center for Internet Security. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST Computer Security Resource Center. Accessed 2026-11-27.
