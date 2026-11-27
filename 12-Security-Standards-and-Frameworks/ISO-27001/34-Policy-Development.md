---
title: Policy Development
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Intermediate
tags:
  - iso-27001
  - policies
  - documentation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Policy Development

> [!info]+ Key idea
>
> A policy is a short, approved statement of direction. Good policies are understood, used, and reviewed. Long policies become unreadable and are ignored.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains practice in original words. It does not reproduce copyrighted standard text, assert an edition, or identify an amendment as verified.

---

## Purpose of this note

This note complements [[15-A.5-Information-Security-Policies]] with a writing method and examples. It does not repeat the theme theory. It focuses on how to produce documents that people use.

## The document hierarchy

A clear hierarchy prevents duplication.

1. Top-level information security policy states direction and authority.
2. Topic policies state rules for specific areas.
3. Standards state required technical or configuration baselines.
4. Procedures state steps for recurring tasks.
5. Guidelines offer advice that is not mandatory.

Each level references the one above it. Rules should appear once. If a rule appears in three documents, the copies will drift.

> [!note+] Keep the top-level policy short
>
> A top-level policy of two or three pages is easier to communicate. Detailed rules belong lower in the hierarchy.

## Writing process

1. Decide the audience and purpose.
2. Gather inputs from clause 4 context, risk criteria, legal duties, and contracts.
3. Draft with the people who will follow the rule.
4. Review with legal and relevant functions.
5. Approve with the proper authority.
6. Publish in a controlled repository.
7. Communicate through awareness.
8. Review on a schedule and after change.

Step 3 matters. A policy written without the people who perform the work often contains rules that are impossible to follow. Their involvement also increases acceptance.

## Structure of a good policy

Use the following structure.

- Purpose. Why the policy exists.
- Scope. Who and what it covers.
- Statements. The rules and commitments.
- Roles. Who does what.
- Exceptions. How exceptions are requested and approved.
- Review. How often the policy is reviewed.
- Metadata. Owner, approver, version, effective date, review date.

Write in short sentences. Define technical terms at first use. Use active voice. Avoid vague words such as appropriate unless the document explains who decides what is appropriate.

## Example: access control policy outline

A fictional access control policy might contain the following statements in plain language.

- Access is granted only when a business need is documented and an authorized person approves it.
- Users receive unique identifiers. Shared accounts are prohibited except where approved with a compensating record.
- Privileged access requires separate approval and is logged.
- Multi-factor authentication is required for remote access and privileged systems.
- Access is reviewed at a defined frequency set by the risk process.
- Access is revoked on departure or role change within a defined time.
- Exceptions require approval from the system owner and an expiry date.

Each statement is testable. An auditor can request a record for each one.

## Common writing mistakes

- Copying a template without adapting names and duties.
- Including a publication year that has not been verified.
- Mixing policy and procedure in the same document.
- Using department names instead of roles.
- Stating a control that does not exist in practice.
- Omitting exception handling.
- Publishing without version control.

## Document control

A controlled document has an owner, an approver, a version, and a status. The current version must be easy to find. Obsolete versions must not be used by mistake.

A simple register can hold these fields: document identifier, title, owner, approver, version, effective date, review due, status, and location. A Python check can flag missing fields and overdue reviews.

## Python example: policy register checker

Purpose: find policy records with missing approval or overdue review.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`csv`, `datetime`, `pathlib`).

Installation: save data as `policy_register.csv` and script as `check_policy_register.py`.

```csv
doc_id,title,owner,approver,version,effective,review_due,status
POL-001,Information security policy,Security Manager,COO,1.2,2025-06-01,2026-12-01,current
POL-002,Access control policy,IT Lead,,3.0,2026-11-01,2027-11-01,current
POL-003,Backup procedure,Operations Lead,COO,2.1,2024-01-01,2026-01-01,current
POL-004,Old acceptable use policy,HR Manager,COO,1.0,2023-01-01,2024-01-01,obsolete
```

```python
import csv
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)
VALID_STATUS = {"current", "draft", "obsolete"}

with Path("policy_register.csv").open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

problems = []
for row in rows:
    did = row.get("doc_id", "?")
    status = (row.get("status") or "").strip().lower()
    if status not in VALID_STATUS:
        problems.append(f"{did}: unknown status")
    for field in ("title", "owner", "approver", "version", "effective"):
        if not (row.get(field) or "").strip():
            problems.append(f"{did}: missing {field}")
    if status != "current":
        continue
    try:
        due = date.fromisoformat(row.get("review_due", ""))
    except ValueError:
        problems.append(f"{did}: bad review date")
        continue
    if due < TODAY:
        problems.append(f"{did}: review overdue")

print("\n".join(problems) if problems else "policy register passes checks")
```

Explanation: the script checks required fields and controlled status values. It only applies the review date rule to current documents because obsolete ones are kept for history. The sample flags POL-002 for no approver and POL-003 for an overdue review.

Execution: run `python check_policy_register.py` from the folder containing both files.

Expected output format: one problem per line, or a single success line.

Error handling: invalid dates become reported problems. A missing file raises `FileNotFoundError`.

Security considerations: the register reveals governance structure. Restrict access.

Limitations: the script checks metadata, not content quality. Code validation: `NOT_TESTED` in this vault.

Testing method: add an approver to POL-002 and confirm the finding disappears.

## Communication

Approval is not communication. A policy that sits in a repository is not understood.

Useful communication methods include the following.

- A short awareness session with concrete examples.
- A read confirmation tracked in the learning system.
- A summary in onboarding material.
- A section in the team handbook.
- A short reminder after revision.

Record what was communicated, to whom, when, and which version. This links clause 7 evidence to the policy.

## Review triggers

Review the policy on a schedule and after major change. Triggers include the following.

- A major incident.
- A new law or contract duty.
- A new system or supplier.
- A reorganization.
- A repeated audit finding.
- A change in risk criteria.

A review should either confirm the document or revise it. Record the decision with a date and an approver.

## Writing for real readers

A policy is read by people who are not security specialists. Write the first paragraph so a new employee understands why the document exists. Avoid formal language that hides the point.

Use examples. For a rule about sensitive information, show a concrete case. A short example is easier to remember than a definition. Keep examples fictional and generic.

Define terms at first use. An acronym that appears without explanation makes a reader stop. Write the full phrase and the short form together.

Short sentences help. One idea per sentence reduces misreading. A sentence with three conditions can be read two ways. Break it into three.

### Readability check

A simple check estimates sentence length and flags long ones.

Purpose: find policy sentences that are hard to read.

Prerequisites: Python 3.9. No third-party packages.

Installation: save your policy text as `policy.txt` and the script as `readability.py`.

```python
import re
from pathlib import Path

text = Path("policy.txt").read_text(encoding="utf-8")
sentences = re.split(r"(?<=[.!?])\s+", text)
for index, sentence in enumerate(sentences, start=1):
    words = re.findall(r"\b[\w'-]+\b", sentence)
    if len(words) > 30:
        print(f"sentence {index}: {len(words)} words")
print(f"checked {len(sentences)} sentences")
```

Explanation: the script splits text on sentence endings and flags sentences over thirty words. The threshold is a local writing aid. Expected output is one line per long sentence and a count. Error handling: abbreviations can confuse the splitter; review manually. Security considerations: policy text is usually internal; handle accordingly. Limitations: the script does not judge clarity. Code validation: `NOT_TESTED`. Testing method: write one long sentence and confirm it is flagged.

## Review mechanics

A review should produce one of three outcomes: confirm unchanged, revise, or withdraw. Record which. A review that produces no record is hard to prove.

Reviewers should check the document against current risk and legal duties. A policy that was correct last year may conflict with a new contract. Check the links to other documents as well. A procedure referenced by the policy may have been retired.

Withdrawal matters. A document that is no longer needed should be marked withdrawn and removed from the current set. Keeping it available invites use.

## Approval authority

Approval should sit with someone who can enforce the policy. A team lead may approve a procedure. A top-level policy usually needs top management. Record the approver explicitly.

Approval is not the same as authorship. The author writes; the approver accepts accountability. Keeping both names helps an auditor understand the document.

## Failure modes

- Template copied without adaptation.
- Unverified edition year inserted.
- Policy and procedure mixed.
- Department named instead of a role.
- Stated control not performed.
- Exception process omitted.
- Published without version control.

## Where to go next

Read [[15-A.5-Information-Security-Policies]] for the theme, [[08-Clause-5-Leadership]] for approval, and [[35-Evidence-Collection-for-ISMS]] for records. For general templates use path text `12-Security-Standards-and-Frameworks/Security-Compliance/04-Policies-Standards-Procedures-and-Guidelines.md`.

## Summary

Policy development follows a hierarchy from direction to procedure. Write short, approved, testable statements with the people who follow them. Control versions and communicate the current document. A Python checker can catch metadata gaps. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO standards catalogue search](https://www.iso.org/search.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Verify policy guidance manually. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
