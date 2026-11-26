---
title: Authorization Letter Template
aliases:
  - Written Permission Template
  - Permission Letter Form
tags:
  - penetration-testing
  - rules-of-engagement
  - template
  - authorization
type: template
category: Reusable Templates
difficulty: beginner
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Authorization Letter Template

> [!info]+ Key idea
>
> Use this template to record written permission before testing. Fill every field with exact names, dates, and asset references. An unsigned or incomplete letter is not authorization.

> [!warning]+ Authorization boundary
>
> The fictional example below contains no real private data. It is not permission to test anything. Technical access never equals authorization.

---

## How to Use This Template

Copy the reusable text into a new document. Replace every field that is shown in angle brackets. Do not leave example values in a signed letter. Attach the scope annex and refer to it by identifier and version. Have the letter signed by a person with authority over the assets. [[Authorization-and-Written-Permission]] explains the authority chain.

A letter is valid only when it is complete. Check the dates, the tester names, the signatory, and the scope reference before starting work. A letter that says all systems is not a scope. A letter with a blank signature line is a draft. [[Rules-of-Engagement-Documentation]] covers version control.

---

## Reusable Text

```text
AUTHORIZATION LETTER FOR SECURITY TESTING

Document identifier: <unique identifier>
Version: <version number>
Date issued: <date>
Status: DRAFT / APPROVED  (circle or mark one)

1. PARTIES
Client organization: <legal name>
Client address: <address>
Testing organization: <legal name>
Test lead: <name>
Authorized testers: <names or named team>

2. AUTHORITY
Signatory name: <name>
Signatory title: <title>
Confirmation of authority: <role, delegation record, or basis>
The signatory confirms that they have authority to permit testing
of the assets listed in the referenced scope annex.

3. PERMISSION GRANT
The client authorizes the named testers to perform security testing
on the assets listed in scope annex <identifier> version <version>,
subject to the rules of engagement document <identifier> version <version>.

4. EFFECTIVE PERIOD
Start date and time: <date and time with time zone>
End date and time: <date and time with time zone>
Activity outside this period is not authorized.

5. SCOPE REFERENCE
Scope annex: <identifier> version <version>
In-scope assets are listed there. Anything not listed is out of scope.
Exclusions in the annex take precedence over inclusions.

6. PERMITTED ACTIVITIES
The activities permitted are those listed in the rules of engagement
document <identifier> version <version>. No other activity is permitted.

7. PROHIBITED ACTIVITIES
Denial of service, destructive activity, credential harvesting,
third-party testing, and any activity not explicitly permitted are
prohibited unless separately authorized in writing.

8. REVOCATION
Permission may be withdrawn at any time by a named client contact.
On withdrawal, all testing stops immediately. Work resumes only with
written confirmation from the signatory or their delegate.

9. ACKNOWLEDGEMENT
The tester confirms that technical access does not grant permission
and that any expansion of scope requires a written change request.

10. SIGNATURES
Client signatory: ______________________  Date: __________
Test lead:         ______________________  Date: __________
```

---

## Field Guidance

Each field has a purpose. Understanding the purpose prevents a careless entry.

### Document identifier and version

A unique identifier lets everyone refer to the same letter. A version shows which text is current. A new signature is required when the permission changes. [[Rules-of-Engagement-Documentation]] covers version control.

### Parties

Use legal names, not department nicknames. A legal name identifies the party that can bind the organization. A department name does not. The tester names every person who may act. A team name alone is not enough if the team changes members.

### Authority

Record why the signatory can permit the test. A title is a useful clue but not proof. A delegation record or a published list of signatories is stronger. [[Authorization-and-Written-Permission]] explains the chain of delegated rights.

### Effective period

State both dates and times with a named time zone. An end time that passes without renewal ends the permission. A tester who continues past it is acting without authority. [[Testing-Windows-and-Scheduling]] covers time precision.

### Scope reference

The letter does not need to repeat the whole asset list. It references a scope annex by identifier and version. This prevents two lists from drifting apart. [[Scope-Definition-Template]] provides the annex form.

### Permitted and prohibited activities

The letter points to the rules document rather than listing every technique. This keeps the agreement consistent. The catch all prohibition closes gaps. [[Allowed-and-Prohibited-Activities]] explains the activity matrix.

### Revocation

A stop instruction ends permission immediately. The letter states who can withdraw it. [[Emergency-Stop-Procedures]] covers the stop sequence.

### Acknowledgement

The tester acknowledges that access is not permission. This sentence is a professional commitment. [[Technical-Access-vs-Authorization]] explains the reason.

---

## Mermaid: Letter Validation

The diagram shows the checks before a letter is accepted.

```mermaid
flowchart TD
  A["Letter received"] --> B{"All fields filled"}
  B -->|No| C["Return for completion"]
  B -->|Yes| D{"Signatory has authority"}
  D -->|No| C
  D -->|Yes| E{"Dates cover the planned work"}
  E -->|No| C
  E -->|Yes| F{"Testers are named"}
  F -->|No| C
  F -->|Yes| G{"Scope annex attached and versioned"}
  G -->|No| C
  G -->|Yes| H["Accept and store"]
```

Every negative branch returns the letter. A tester never fills in a missing field on the client's behalf.

---

## Fictional Example

The following example is fictional. It contains no real private data and grants no permission to anyone.

```text
AUTHORIZATION LETTER FOR SECURITY TESTING

Document identifier: LAB-AUTH-2026-001
Version: 1.0
Date issued: 2026-11-26
Status: APPROVED

1. PARTIES
Client organization: Fictional Lab Organization
Client address: Fictional training address
Testing organization: Fictional Security Training Team
Test lead: Named training instructor
Authorized testers: Two named lab participants

2. AUTHORITY
Signatory name: Named lab owner
Signatory title: Lab owner
Confirmation of authority: Owner of the isolated lab environment

3. PERMISSION GRANT
The client authorizes the named testers to perform security testing
on the assets listed in scope annex LAB-SCOPE-1.2 version 1.2,
subject to rules of engagement document LAB-ROE-2.1 version 2.1.

4. EFFECTIVE PERIOD
Start: 2026-11-28 09:00 Europe/London
End:   2026-12-05 17:00 Europe/London

5. SCOPE REFERENCE
Scope annex: LAB-SCOPE-1.2 version 1.2

6. PERMITTED ACTIVITIES
As listed in LAB-ROE-2.1 version 2.1.

7. PROHIBITED ACTIVITIES
As listed in LAB-ROE-2.1 version 2.1.

8. REVOCATION
Any named contact may withdraw permission. Testing stops immediately.

9. ACKNOWLEDGEMENT
Technical access does not grant permission. Scope changes require
a written change request.

10. SIGNATURES
Client signatory: Fictional signature    Date: 2026-11-26
Test lead:        Fictional signature    Date: 2026-11-26
```

The example shows the structure with invented values. Replace every value before using the template. [[Sample-Rules-of-Engagement-Document]] shows how the letter fits into the full document set.

---

## Common Errors

- Leaving the status as draft while testing begins.
- Naming a team instead of individual testers.
- Using a title without confirming authority.
- Omitting the time zone from the effective period.
- Referring to a scope annex that does not exist.
- Using a scope description inside the letter instead of a versioned annex.
- Forgetting the revocation clause.
- Treating a fictional example as a real permission.

---

## Lab Practice

1. Copy the reusable text into a local document.
2. Fill it with your own lab details using only private addresses from `192.168.56.0/24`.
3. Do not use any real name, address, or contact detail.
4. Assign a signatory role to yourself and record it.
5. Check every field with the validation diagram.
6. Sign and date the letter.
7. Store it with the scope annex and rules document.
8. Review it before each lab session.

### Troubleshooting

- A field is unknown. Leave the letter unsigned until it is known.
- The signatory cannot be confirmed. Ask for a delegation record.
- The dates do not match the rules document. Resolve the conflict in writing.
- A tester changes mid engagement. Amend the letter with a new version.
- Permission is withdrawn. Stop work and record the time.

---

## Storage and Handling

The signed letter is stored in the approved engagement repository. It may reveal internal names and addresses, so it carries a FIRST TLP label. Amber is a common choice. The label appears in the header and footer of each page. Access is limited to the test team and the named client contacts. [[Data-Handling-and-Privacy]] covers the handling rules.

A field copy may be useful for a physical test or a remote session. The field copy contains only the identifier, the dates, the scope reference, and an emergency contact. It is tracked, used, and returned or destroyed at the end. [[Physical-Testing-Authorization]] covers the field case.

### Retention

The contract states how long the letter is retained. Privacy rules may require deletion of contact details earlier. A legal hold overrides the deletion date. The document register records the retention date and the status. [[Evidence-Management-ROE]] covers holds.

---

## Review Checklist for the Signatory

A signatory should confirm five points before signing. The tester can prepare the answers.

1. The assets in the referenced annex belong to the organization.
2. The named testers are acceptable to the organization.
3. The dates and times match the agreed schedule.
4. The techniques in the rules document are acceptable.
5. The revocation and contact arrangements are understood.

A signatory who cannot answer these questions should not sign. The tester supports the review by providing the documents in a readable form. A signature given without understanding is not informed consent. [[Authorization-and-Written-Permission]] explains why informed consent matters.

## Summary

An authorization letter records written permission with named parties, a signatory, testers, dates, and a scope reference. Use the reusable text and fill every field. Check authority, dates, names, and the annex before accepting it. A fictional example shows the structure without real data. Related forms are in [[Scope-Definition-Template]] and [[Rules-of-Engagement-Template]].

## Related Notes

- [[Authorization-and-Written-Permission]]
- [[Scope-Definition-Template]]
- [[Rules-of-Engagement-Template]]
- [[Sample-Rules-of-Engagement-Document]]
- [[Scope-Change-Request-Template]]

## References

- [Technical Guide to Information Security Testing and Assessment, NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. September 2008. Accessed 2026-11-26.
- [Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Version 4.2. Accessed 2026-11-26.
- [Traffic Light Protocol version 2.0](https://www.first.org/tlp/) — FIRST. August 2022. Accessed 2026-11-26.
- [18 U.S.C. Section 1030 — Computer Fraud and Abuse Act](https://www.law.cornell.edu/uscode/text/18/1030) — Cornell LII. Accessed 2026-11-26.
- [Computer Misuse Act 1990](https://www.legislation.gov.uk/ukpga/1990/18/contents) — UK Legislation. Accessed 2026-11-26.
- [NIST SP 800-53 Revision 5 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final) — NIST. Accessed 2026-11-26.
