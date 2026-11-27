---
title: Clause 7 Support
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Intermediate
tags:
  - iso-27001
  - clause-7
  - support
  - competence
  - documented-information
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
---

# Clause 7 Support

> [!info]+ Key idea
>
> Clause 7 supplies the resources, competence, awareness, communication, and controlled documents that let the system run. It turns plans into work that people can actually perform.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. Requirements here are paraphrased for learning. No standard text is quoted and no edition or amendment is asserted as verified.

---

## Requirement in original words

The organization must determine and provide the resources needed to establish, implement, maintain, and improve the information security management system. It must ensure that people doing the work are competent, aware of the policy and their contribution, and able to communicate relevant information. It must control documented information.

This is a paraphrase. The official wording is copyrighted and is not reproduced. A real implementation must read the official document and record the edition used.

## Purpose of the clause

Clause 6 decides what to do. Clause 7 makes it possible to do it. A plan that assumes skills nobody has, documents nobody can find, or communication that never happens will fail.

Support has five parts: resources, competence, awareness, communication, and documented information. Each part addresses a different failure mode.

Resources answer whether the work can be funded and staffed. Competence answers whether people know how to do it. Awareness answers whether people understand why it matters. Communication answers whether information reaches the right people. Documented information answers whether the right version is available and obsolete versions cannot be used.

## Resources

Resources include people, budget, tools, time, and infrastructure. The organization decides what is needed and provides it. The decision should be visible in budget records and staffing plans.

Common resource needs include the following.

- Staff time for risk assessments, reviews, and audits.
- Tools for logging, vulnerability management, and evidence collection.
- Training budget.
- External expertise when internal skills are missing.
- Storage for records and retention of evidence.
- Facilities and equipment for physical controls.

> [!warning]+ Unfunded objectives are not plans
>
> An objective without allocated time or budget is a statement of hope. Clause 5 gives leaders authority; clause 7 makes the resource request concrete. Auditors sometimes test this by asking an owner what time they have for security work.

## Competence

Competence means the ability to perform a task. It can come from education, training, or experience. The organization must determine what competence is needed for roles that affect the system, ensure that people have it, and keep evidence.

A practical competence record contains the role, required skills, the person assigned, the demonstrated basis, a date, and any gap with a plan. A gap is not automatically a failure. An unmanaged gap is.

Competence is role-specific. A risk owner needs decision authority and understanding of risk criteria. An auditor needs audit method skills and independence. An administrator needs technical skill for the systems they configure. A general awareness course does not make someone a competent auditor.

Evidence includes certificates, course records, performance reviews, and records of experience. The organization decides what is adequate. It should apply the same standard consistently.

## Awareness

Awareness is different from competence. A person can be aware of policy without knowing how to configure a firewall. Awareness means staff understand the information security policy, their contribution to the system, and the consequences of not following procedures.

A good awareness program covers the following points.

- Why security matters for this organization.
- The main rules in the policy and acceptable use expectations.
- How to report an incident or a suspected problem.
- What happens when rules are broken.
- How individual work contributes to risk treatment.

Awareness should be understandable to a non-specialist. Technical training is separate. A short session with concrete examples often works better than a long slide deck.

## Communication

The organization must decide what to communicate, when, to whom, and how. Communication includes both internal and external flows.

Internal communication may include the policy, role assignments, incident reporting channels, risk results, and changes to procedures. External communication may include supplier expectations, regulatory reports, and customer commitments.

A communication plan typically states the following for each item: subject, audience, owner, timing, method, and evidence of delivery. Evidence can include an email record, a training attendance list, or an intranet read receipt.

Two-way communication matters. Staff need a way to raise concerns. An anonymous reporting channel is one option, but it must be managed and trusted. A mailbox nobody reads is worse than no channel.

## Documented information

Modern management system language uses documented information for both documents and records. Documents state what should happen. Records show what did happen.

Control of documented information includes the following activities.

- Creation with an approved author and purpose.
- Review and approval before use.
- Version control with clear status.
- Distribution to the right people.
- Access control where content is sensitive.
- Protection against accidental change or loss.
- Retention according to local rules.
- Disposal or archiving at the end of retention.
- Control of external documents, such as laws and supplier manuals.

A practical rule is simple. At any moment, there should be one current version of each document and a way to find it. Obsolete copies should be marked or removed. Shared folders with many final versions fail this test.

### Records as evidence

Records are special because they are sampled during audit. A good record has a date, an owner or performer, a scope, an outcome, and a reference to the control it supports. An undated screenshot of a setting is weak evidence. A dated configuration export with a reviewer name is stronger.

Records should be created as part of the work, not reconstructed later. Auditors can often tell the difference through timestamps and style.

## Technical interpretation

Support is where documents become systems. Useful technical choices include the following.

- Store documents in a controlled repository with version history.
- Use stable identifiers for documents and records.
- Export configuration evidence in a machine-readable format where possible.
- Automate awareness tracking through the learning system, but keep records exportable.
- Protect record integrity with access control and, where appropriate, hashes.
- Keep a retention schedule that maps record types to periods.

Automation reduces effort but can create false confidence. A training system that marks a course complete does not prove the learner understood it. A configuration export does not prove the setting stayed correct.

## Organizational interpretation

Support is a people problem. Staff resist documents they cannot use. A procedure written by a consultant in distant language will be ignored. Write procedures with the people who perform the work and test them with a new team member.

Communication fails when it is one-way. Create routines where staff can report that a procedure is impossible. Treat those reports as improvement input, not complaints.

## Workflow

A practical clause 7 workflow follows these steps.

1. List the roles that affect the system and the competence each requires.
2. Assess current staff against those requirements and record gaps.
3. Plan and deliver training; record completion.
4. Run awareness activities for all staff in scope.
5. Build a communication plan with owners and schedules.
6. Identify the documents and records the system needs.
7. Approve, version, and publish documents in a controlled repository.
8. Set retention rules and access controls.
9. Review competence, communication, and document control at planned intervals.

Integration with HR processes makes steps 1 through 4 reliable. A joiner, mover, leaver process can trigger training and access changes automatically.

## Example: onboarding a new analyst

A company hires a security analyst who will own the quarterly access review. Clause 7 work proceeds as follows.

Resources: management allocates a laptop, access to the ticketing system, and two days of training time.

Competence: the role requires understanding of access control, the company's identity system, and evidence standards. The analyst has general experience but no company-specific tool experience. A gap is recorded with a plan of one week of supervised practice.

Awareness: the analyst completes the general security awareness session and reads the policy.

Communication: the team lead explains the incident reporting channel and the escalation path. The communication plan records the date and method.

Documented information: the access review procedure is version 3.1, approved by the IT operations lead. The analyst reads the current version from the controlled repository. An older copy found in a shared folder is removed.

Evidence: the training record, the awareness record, the supervised practice note, and the read confirmation are stored with the analyst's identifier. Clause 8 later checks whether the analyst performs the review correctly.

## Evidence expected

An auditor looks for the following.

- A resource plan or budget record.
- A competence matrix with requirements and gaps.
- Training and awareness records.
- A communication plan and evidence of delivery.
- A document control register with versions and approvals.
- Retention rules.
- Evidence that obsolete documents are not in use.
- Records linked to the controls they support.

## Common audit findings

- Training is recorded for staff who left or changed role.
- Competence is assumed from job title with no assessment.
- The policy is published but staff cannot describe it.
- No incident reporting channel is communicated.
- Two current versions of a procedure exist.
- Records lack dates or owners.
- External documents such as laws are not tracked for updates.

## Related Annex A control themes

Clause 7 connects strongly to the following themes.

- A.5 Information security policies supplies the document layer. See [[15-A.5-Information-Security-Policies]].
- A.6 Information security organization supplies coordination and role structure. See [[16-A.6-Information-Security-Organization]].
- A.7 Human resource security covers screening, terms, onboarding, and offboarding. See [[17-A.7-Human-Resource-Security]].
- A.12 Operations security covers documentation of operating procedures. See [[22-A.12-Operations-Security]].
- A.18 Compliance helps track external duties. See [[28-A.18-Compliance]].

## Practical example: competence gap checker

The script below finds staff whose required training is overdue. It is a learning example using synthetic data.

Purpose: report missing or expired competence records for roles that affect the system.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`csv`, `datetime`, `pathlib`).

Installation: save data as `competence.csv` and script as `check_competence.py`.

```csv
person_id,role,required_course,completion_date,expiry_date
P-001,Access review owner,Access control basics,2026-09-01,2027-09-01
P-002,Internal auditor,Audit method,,
P-003,Backup operator,Recovery procedures,2025-01-10,2026-01-10
```

```python
import csv
from datetime import date
from pathlib import Path

TODAY = date(2026, 11, 27)

with Path("competence.csv").open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

problems = []
for row in rows:
    pid = row.get("person_id", "?")
    complete = (row.get("completion_date") or "").strip()
    expiry = (row.get("expiry_date") or "").strip()
    if not complete:
        problems.append(f"{pid}: no completion record")
        continue
    try:
        expiry_date = date.fromisoformat(expiry)
    except ValueError:
        problems.append(f"{pid}: bad expiry date")
        continue
    if expiry_date < TODAY:
        problems.append(f"{pid}: competence expired")

print("\n".join(problems) if problems else "competence records are current")
```

Explanation: the script reports people with no completion record, an invalid expiry date, or an expired competence. The date is fixed for the exercise. In production use the current date.

Execution: run `python check_competence.py` from the folder containing both files.

Expected output format: one problem per line, or a single success line. The sample reports `P-002` and `P-003`.

Error handling: a missing file raises `FileNotFoundError`. Invalid dates become reported problems.

Security considerations: the file contains personnel information. Apply privacy rules and restrict access.

Limitations: a completion record does not prove competence. Observe performance as well. Code validation: `NOT_TESTED` in this vault.

Testing method: add a valid completion and expiry date to `P-002` and confirm the finding disappears.

## Advanced support design

Support works when the right information reaches the right person at the moment of need. A policy stored in an obscure folder is not support. A procedure written for a different tool is not support.

A useful test is the new-person test. Give a new team member the procedure for a recurring task and ask them to perform it. Where they hesitate, the procedure needs work. Where they need access they do not have, the support process needs work.

### Competence matrix depth

A competence matrix should state the basis for claiming competence. A course completion is one basis. A supervised task is another. Prior experience is a third. Record which applies.

Purpose: find roles with no competence basis.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `competence.json` and script as `check_competence_roles.py`.

```json
[
  {"role": "Risk owner", "person": "Operations Director", "basis": "experience"},
  {"role": "Internal auditor", "person": "", "basis": ""}
]
```

```python
import json
from pathlib import Path

items = json.loads(Path("competence.json").read_text(encoding="utf-8"))
VALID = {"training", "experience", "supervised practice", "external qualification"}
for item in items:
    role = item.get("role", "?")
    if not (item.get("person") or "").strip():
        print(f"{role}: no person")
    if (item.get("basis") or "").strip() not in VALID:
        print(f"{role}: no competence basis")
print(f"checked {len(items)} roles")
```

Explanation: the script requires a named person and a controlled competence basis. Expected output is one line per gap and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: competence records are personal data; restrict them. Limitations: the script does not judge actual ability. Code validation: `NOT_TESTED`. Testing method: complete the second row and confirm findings clear.

## Document control depth

A controlled document has a single current version. A practical rule is to store the current version in one place and link to it from elsewhere. Copies in email or personal folders should be discouraged.

Retention should be defined by record type. A training record may be kept for the duration of employment plus a period. An access review record may be kept for a defined review cycle. The periods are local decisions.

## Where to go next

Read [[11-Clause-8-Operation]] for execution, [[17-A.7-Human-Resource-Security]] for people controls, and [[35-Evidence-Collection-for-ISMS]] for evidence practice. For general policy templates use path text `12-Security-Standards-and-Frameworks/Security-Compliance/11-Information-Security-Policy-Template.md`.

## Summary

Clause 7 provides resources, competence, awareness, communication, and controlled documented information. The clause turns plans into executable work. Evidence must show that people are capable and informed and that documents are current. Common findings include unfunded objectives, assumed competence, uncontrolled versions, and records without dates or owners. Edition details remain unverified because iso.org returned HTTP 403 on 2026-11-27.

## References

- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [IAF home page](https://www.iaf.nu/) — International Accreditation Forum. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
