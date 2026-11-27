---
title: NIST Publication Status Register
module: Security Standards and Frameworks
category: NIST
difficulty: intermediate
tags:
  - nist
  - publication-status
  - register
  - versions
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://csrc.nist.gov/publications
---

# NIST Publication Status Register

> [!info]+ Key idea
>
> This register records the current final revision and verification status of the NIST publications used in this domain. It exists because NIST revises and withdraws publications, and a security program that cites an obsolete revision can fail an audit.

> [!important]+ Verification basis
>
> Every status in this register was checked against NIST Computer Security Resource Center publication pages on 2026-11-27. Drafts and future revisions are not recorded as current. Where a page marked a publication as withdrawn or superseded, that fact is recorded.

## Introduction

Standards change. A publication that was current when a policy was written may be superseded years later. In the NIST ecosystem, revisions and minor releases are common. Some publications are withdrawn outright.

A publication status register is a small control that prevents a large problem. It gives authors, assessors, and implementers one place to confirm which revision is authoritative. It also records the date of verification so that readers know how fresh the information is.

This register covers the publications referenced by the notes in this NIST domain. It is a learning artifact, not an official NIST record. The official source is always the CSRC publication page.

## Status terminology

The following terms are used consistently in this register.

Final means that NIST has published the document as a completed publication. A final publication may later be superseded.

Superseded means that a newer publication replaces an older one. The older document may still be available for historical reference but is not the current guidance.

Withdrawn means that NIST has formally removed the publication from current status. A withdrawn document should not be cited as current guidance.

Minor release means a small update to a final publication. NIST uses releases such as 5.2.0 to distribute corrections and small changes without issuing a new revision.

Historical means that the publication is old and should be presented as background. Historical guidance may still be educational. It should not be treated as current authoritative practice.

> [!warning]+ Never invent revisions
>
> Do not guess a revision number from memory. Confirm it on the official publication page. If a revision cannot be verified, state the limitation rather than asserting a value.

## Verified register

The table below records the state of each publication on 2026-11-27.

| Publication | Current final revision | Published | Status | Important notes |
|---|---|---|---|---|
| NIST CSF | 2.0 | 2024 | Final, current | Six functions including Govern |
| SP 800-30 | Rev. 1 | September 2012 | Final, current | Supersedes SP 800-30 from 2002 |
| SP 800-37 | Rev. 2 | December 2018 | Final, current | Supersedes Rev. 1 and CSWP 3 |
| SP 800-53 | Rev. 5, updates as of Dec. 10 2020 | September 2020 | Final, current | Release 5.2.0 issued August 27, 2025 |
| SP 800-53A | Rev. 5 | January 2022 | Final, current | Supersedes Rev. 4; Release 5.2.0 issued August 27, 2025 |
| SP 800-61 | Rev. 3 | April 2025 | Final, current | Rev. 2 withdrawn April 3, 2025 |
| SP 800-63 | SP 800-63-4 | July 2025 | Final, current | Supersedes 800-63-3; parts A, B, and C at revision 4 |
| SP 800-86 | No revision | August 2006 | Final, historical | Present as historical guidance |
| SP 800-115 | No revision | September 2008 | Final, current | Supersedes SP 800-42 from 2003 |
| SP 800-137 | No revision | September 2011 | Final, current | Related part SP 800-137A listed |
| SP 800-171 | Rev. 3 | May 2024 | Final, current | Rev. 2 withdrawn; companion 171A Rev. 3 |
| SP 800-207 | No revision | August 2020 | Final, current | Related part SP 800-207A listed |
| SP 800-218 | Version 1.1 | February 2022 | Final, current | Supersedes CSWP 13 from 2020; part 218A listed |
| FIPS 199 | No revision | February 2004 | Final, current | Categorization standard |
| FIPS 200 | No revision | March 2006 | Final, current | Supersedes SP 800-26 |

## Significant changes to track

Several recent changes affect how notes in this domain should be read.

SP 800-61 changed dramatically. Revision 2 was the *Computer Security Incident Handling Guide*. Revision 3 is a Cybersecurity Framework 2.0 Community Profile. The title, structure, and intent differ. A team that expects the older lifecycle must understand that it is now historical.

SP 800-171 moved from Revision 2 to Revision 3 in May 2024. Revision 2 was withdrawn. Contract requirements may still name Revision 2. The contract determines what applies to a specific agreement.

SP 800-63 moved from Revision 3 to Revision 4 in July 2025. Revision 4 reframes identity assurance and adds new topics. Do not carry old assurance level assumptions into a Revision 4 design.

SP 800-53 and SP 800-53A received minor release 5.2.0 in August 2025. The final revision numbers remain 5. The release adds and updates specific controls and procedures. Check the CSRC planning note for the exact changes.

SP 800-53A Revision 5 replaced Revision 4. Earlier material that references Revision 4 should be marked as historical.

## The status lifecycle

Publications move through a lifecycle. Understanding it prevents an error where a draft is treated as final.

```mermaid
flowchart TD
  A["Initial draft"] --> B["Public comment draft"]
  B --> C["Final publication"]
  C --> D["Update or minor release"]
  D --> C
  C --> E["Superseded by newer revision"]
  E --> F["Historical reference"]
  C --> G["Withdrawn"]
```

The diagram shows that a final publication can follow several paths. Some receive updates. Some are superseded. Some are withdrawn. A draft should never be implemented as if it were final guidance.

## How to verify a publication

Verification is a short procedure. Follow it whenever a status claim is challenged.

1. Open the NIST CSRC publication page for the publication.
2. Read the heading and revision label at the top of the page.
3. Read the Date Published field.
4. Read the Supersedes field and any Withdrawn notice.
5. Read the Document History section for final dates.
6. Check for planning notes that announce minor releases.
7. Record the access date in the register.

> [!note]+ CSRC page behaviour
>
> Some automated fetches of CSRC pages return a frame warning message followed by the page content. The underlying publication details are still present. Read past the warning rather than assuming the page failed.

## JSON register example

The following structure can be used in a local register file. It contains synthetic identifiers and verified publication facts.

```json
{
  "verified_on": "2026-11-27",
  "source": "https://csrc.nist.gov/publications",
  "publications": [
    {
      "id": "SP 800-30",
      "revision": "Rev. 1",
      "published": "2012-09",
      "status": "final-current"
    },
    {
      "id": "SP 800-61",
      "revision": "Rev. 3",
      "published": "2025-04",
      "status": "final-current",
      "note": "Rev. 2 withdrawn 2025-04-03"
    },
    {
      "id": "SP 800-86",
      "revision": "none",
      "published": "2006-08",
      "status": "historical"
    }
  ]
}
```

Explanation of the structure:

- `verified_on` records when the facts were checked. This field prevents stale information from appearing current.
- `source` points to the official publication library.
- Each publication record carries an identifier, revision, publication month, status, and an optional note.

This is an illustrative file, not an official NIST data source.

## Python register validation example

The script below checks that every register entry has the required fields and a recognized status.

Purpose: demonstrate validation of a status register before publication.

Prerequisites: Python 3.9 or later. No third-party packages.

Installation: save as `validate_register.py`.

```python
# validate_register.py
# Illustrative status register validation. Synthetic data only.
# Code validation: NOT_TESTED (not executed).

from typing import Dict, List

VALID_STATUS = {"final-current", "historical", "superseded", "withdrawn", "draft"}
REQUIRED = {"id", "revision", "published", "status"}

SAMPLE: Dict[str, object] = {
    "verified_on": "2026-11-27",
    "publications": [
        {"id": "SP 800-30", "revision": "Rev. 1", "published": "2012-09", "status": "final-current"},
        {"id": "SP 800-86", "revision": "none", "published": "2006-08", "status": "historical"},
        {"id": "SP 800-99", "revision": "Rev. 1", "published": "2020-01", "status": "maybe"},
    ],
}

def validate(record: Dict[str, object]) -> List[str]:
    """Return a list of problems in a register record."""
    problems: List[str] = []
    if not record.get("verified_on"):
        problems.append("Missing verified_on date")
    publications = record.get("publications", [])
    if not isinstance(publications, list):
        problems.append(" publications is not a list")
        return problems
    for index, item in enumerate(publications):
        for field in REQUIRED:
            if field not in item:
                problems.append("Entry " + str(index) + " missing " + field)
        if item.get("status") not in VALID_STATUS:
            problems.append("Entry " + str(index) + " has unknown status")
    return problems

if __name__ == "__main__":
    for problem in validate(SAMPLE):
        print(problem)
```

Explanation:

- `VALID_STATUS` defines the allowed status values.
- `REQUIRED` lists the fields every publication entry must have.
- `validate` checks the top-level date, the type of the publications list, and each entry.
- The sample contains one invalid status so that the error path is visible.

Execution: `python validate_register.py`.

Expected output format: one line per problem. The sample should report an unknown status for the third entry. The output is illustrative and was not executed.

Error handling: the function returns problems instead of raising so that several issues can be reported together. A production script should also validate date formats.

Security considerations: the script uses in-memory synthetic data.

Limitations: the script checks structure, not factual correctness. Only a human reading the official page can verify a status.

Testing method: test an empty register, a complete valid register, and a register with several missing fields.

## Maintenance

A register is useful only if it is maintained. Review it quarterly and whenever a major NIST publication is released. Record the review date. Keep a short change note that explains what changed and why.

When a change occurs, update the affected note as well as the register. A register that disagrees with the notes creates confusion.

## Why registers fail

A status register fails in predictable ways.

It fails when it has no verification date. A reader cannot tell whether the information is current.

It fails when it records a revision without a source. A claim that cannot be traced to an official page is an assertion.

It fails when it treats a draft as final. Drafts change. A design based on a draft may not survive final publication.

It fails when it omits supersession. Knowing that a publication is final is not enough. A reader also needs to know what replaced it.

It fails when it is not maintained. A register that was correct in 2024 may be wrong in 2026.

The fix is discipline. Record the source, the access date, and the reason for each status. Review on a schedule. Keep the register short enough that someone will actually read it.

## Verification workflow in detail

Verification is a short but careful procedure.

Open the official CSRC page for the publication. Confirm the heading includes the expected revision label.

Read the Date Published field. Write down the month and year. Do not rely on a date from a secondary article.

Read the Supersedes field. It names the earlier publication. If the field is absent, say so rather than assuming there is none.

Look for a withdrawal notice. CSRC displays withdrawal notices prominently near the title. A withdrawn document should be marked as such.

Read the full abstract. It often states the purpose and scope more clearly than a third-party summary.

Read the Document History. It lists draft and final dates. The final date confirms when the publication became current.

Check for planning notes. NIST uses these to announce minor releases, implementation resources, and translations. A planning note may materially change the status.

Record the result. Include the access date in the register.

If a page cannot be fetched, state that limitation. Do not fill the gap from memory.

## Recording supersession accurately

Supersession is often misunderstood. The following rules help.

A superseded publication is not necessarily withdrawn. Some pages mark an older document as superseded but do not use the word withdrawn. The practical effect is the same for current work. Use the newer publication.

A minor release does not create a new revision. SP 800-53 Revision 5 with Release 5.2.0 is still Revision 5. Record both pieces of information.

A changed title can indicate a changed scope. SP 800-61 Revision 2 was a handling guide. Revision 3 is a Community Profile. A register should note the title change because it affects how the publication is used.

A companion publication is not a replacement. SP 800-53 and SP 800-53A serve different purposes. SP 800-171 and SP 800-171A are another pair.

A related part extends a publication. SP 800-63A, 63B, and 63C are volumes of the SP 800-63 suite. Record the suite version and the volume versions.

Contracts may name an older revision. The register records what is current. A specific agreement determines what is required for that engagement.

## Questions a reviewer is likely to ask

A reviewer examining a publication status claim will ask the following questions.

Which official page was used? The answer should be a CSRC URL.

When was it checked? The answer should be a date.

Is the publication final, draft, superseded, or withdrawn? The answer should use one term.

What replaced it, if anything? The answer should name the newer publication.

Are there minor releases or planning notes? The answer should mention them.

Does a contract require a different version? The answer should distinguish current status from contractual requirement.

A register that answers these questions is useful. One that only lists titles and revision numbers is not.

## Register in practice: three change cases

A register proves its value when a change occurs. The following synthetic cases show how to respond.

### Case one: a withdrawn publication

A policy written in 2024 cites SP 800-61 Revision 2. A quarterly review finds that CSRC marks Revision 2 as withdrawn and points to Revision 3.

The action has four parts. Update the register to record the withdrawal date. Read the Revision 3 title and abstract because the scope changed. Identify which policy sections assume the old lifecycle. Rewrite those sections and record the change.

Do not simply replace the revision number in the citation. A version swap without a scope review leaves the policy describing the wrong model.

### Case two: a minor release

A control inventory references SP 800-53 Revision 5. CSRC announces Release 5.2.0 with new controls and changes to existing discussions.

The action is to record the release in the register with its date. Review the list of changes. Determine whether the new controls affect the system's selection. Update the inventory if a control is added. Do not change the revision label to 6.

The register should make clear that a release is not a revision. That distinction prevents an auditor from asking why the catalog does not match a supposed Revision 6.

### Case three: a contract naming an older version

A contract requires SP 800-171 Revision 2 even though Revision 3 is current. The register should show Revision 3 as current and record the contract exception separately.

The action is to document the contractual requirement in the project file. Implementation follows the contract. The register is not changed to say that Revision 2 is current.

This case shows why a register records status and obligations in separate fields. Confusing them produces incorrect claims in audits.

### Maintaining the change log

Each case should produce a short change log entry. Record the date, the publication, the change, the reason, and the person who made the update.

The log should be short. It is not a history of every edit. It records changes that affect status claims.

A reader should be able to answer why the register says what it says. The change log provides that answer.

## Automation for status verification

A register can be checked by a small script. Automation does not replace reading the official page, but it catches stale dates and missing fields.

A useful verifier checks the following conditions. Every entry has an identifier, a revision label, a publication date, and a status. The verification date is present and not older than an agreed threshold. Every status value comes from the approved vocabulary. Every superseded entry names a replacement. Every withdrawn entry records a withdrawal date.

The verifier should also check that the register covers all publications referenced by the notes in the domain. A new note that cites a publication not in the register should be flagged. This prevents the register from silently falling behind.

Output should be a short list of problems. Each problem should name the entry and the field. A report that says only failed is not useful.

Automation can also fetch a page and check for key phrases such as a revision label or a withdrawal notice. That is a heuristic. Page layouts change. A human should confirm any result that affects a status claim.

> [!warning]+ Do not automate belief
>
> A script can confirm that a register says Revision 3. It cannot confirm that Revision 3 is actually current. Only an official source can do that.

A practical schedule is a quarterly human review plus a monthly automated check. The automated check catches missing dates. The human review reads the official pages.

Store the verifier with the register. When the schema changes, change the verifier at the same time. A validator that does not match the schema gives false confidence.

Finally, record the source URL for every entry. A register without URLs forces a reader to search. Search results are less reliable than the official page.

## Study path and next steps

This register supports every other note in the NIST domain. Use it before citing a revision. The publications it tracks are explained in [[20-SP-800-30-Risk-Assessments]], [[21-SP-800-37-RMF]], [[22-SP-800-53-Security-Controls]], [[23-SP-800-53A-Assessments]], [[24-SP-800-61-Incident-Response]], [[25-SP-800-63-Digital-Identity]], [[26-SP-800-86-Forensics-in-IR]], [[27-SP-800-115-Security-Testing]], [[28-SP-800-137-Continuous-Monitoring]], [[29-SP-800-171-CUI]], [[30-SP-800-207-Zero-Trust]], [[31-SP-800-218-SSDF]], and [[32-FIPS-199-and-FIPS-200]].

A useful self-check is to choose one publication and verify its status on CSRC without looking at the register. Record the title, revision, date, and any supersession note. Compare your result with the register.

A second check is to explain the difference between a superseded publication and a withdrawn one. Both are unsuitable as current guidance. The terminology differs.

A third check is to explain why a minor release is not a new revision. The answer should use SP 800-53 Release 5.2.0 as an example.

Finally, explain why a contract may require an older revision and how the register should record that fact without claiming the older revision is current.

## Checklist for a quarterly review

Use this checklist for each quarterly register review.

Confirm the verification date is current. Confirm every entry has a source URL. Confirm every status value is from the approved vocabulary. Confirm superseded and withdrawn entries name a replacement or a withdrawal date. Confirm minor releases are recorded without changing the revision label.

Confirm that all publications cited in the domain notes appear in the register. Confirm the change log records the reason for each update. Confirm the verifier script still matches the schema.

If any check fails, correct the register before using it to answer a status question. A register that is nearly correct is still dangerous because it looks authoritative.

## One-page recap

A publication status register records the current revision, date, and status of each NIST publication in use. It prevents accidental citation of obsolete guidance.

Verify each entry on CSRC. Record the access date. Note supersession, withdrawal, and minor releases.

Recent changes matter. SP 800-61 Revision 3 replaced the withdrawn Revision 2. SP 800-171 Revision 3 replaced Revision 2. SP 800-63-4 replaced Revision 3. SP 800-53A Revision 5 replaced Revision 4. Release 5.2.0 is a minor release of both SP 800-53 and SP 800-53A.

SP 800-86 is historical. Present it as background, not current authority.

A contract may require an older revision. Record that obligation separately from the current status.

All status claims in this register are dated 2026-11-27. Reverify them before using the register for a decision at a later date.

The register is intentionally compact. Detail belongs in the individual publication notes and, above all, in the official documents. A register that grows into a copy of every publication defeats its purpose.

A closing warning: status is not the same as applicability. A publication can be current and still not apply to a given system or contract. Read the scope section of each publication and the terms of each agreement before declaring that a requirement is in force. The register answers one question only.

One more practical point: share the register with everyone who writes NIST-based documentation. A register that only one person knows about cannot prevent outdated citations. Link it from the other notes in this domain and mention it in review checklists.

## Summary

This status register records the verified revision and status of the NIST publications used in this domain as of 2026-11-27. The most consequential changes are the new SP 800-61 Revision 3 profile, SP 800-171 Revision 3, SP 800-63-4, SP 800-53A Revision 5, and the 5.2.0 minor releases. SP 800-86 is explicitly historical. Always verify against CSRC before citing a revision.

## References

- [NIST CSRC Publications](https://csrc.nist.gov/publications) — NIST Computer Security Resource Center. Accessed 2026-11-27.
- [NIST CSRC Final Publications](https://csrc.nist.gov/publications/final-pubs) — NIST CSRC. Accessed 2026-11-27.
- [NIST CSRC Draft Publications](https://csrc.nist.gov/publications/draft-pubs) — NIST CSRC. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — NIST. Accessed 2026-11-27.
- [NIST SP 800-53 Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-53A Rev. 5](https://csrc.nist.gov/pubs/sp/800/53/a/r5/final) — NIST CSRC. Accessed 2026-11-27.
- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — NIST CSRC. Accessed 2026-11-27.
