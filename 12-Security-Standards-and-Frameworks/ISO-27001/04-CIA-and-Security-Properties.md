---
title: CIA and Security Properties
module: Security Standards and Frameworks
category: ISO/IEC 27001
difficulty: Beginner
tags:
  - iso-27001
  - cia
  - confidentiality
  - integrity
  - availability
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - ISO public information pages (automated fetch returned HTTP 403 on 2026-11-27)
  - NIST publications
---

# CIA and Security Properties

> [!info]+ Key idea
>
> Confidentiality, integrity, and availability are the three properties that information security work protects. Risk assessment asks how each property could be harmed and how much that harm would matter.

> [!important]+ Verification limit
>
> iso.org returned HTTP 403 on 2026-11-27. This note explains security properties in original words. It does not quote standard text or assert an unverified edition or amendment.

---

## Why properties matter

Security work needs a clear statement of what "safe" means. Without one, a team can protect the wrong thing. An organization might encrypt every database while leaving the backup restore process untested. Encryption helps confidentiality. It does nothing for availability if the only copy cannot be restored.

Security properties are the qualities we want information and systems to have. They turn a vague goal into specific questions. Instead of asking whether a system is secure, we ask whether unauthorized people can read it, whether unauthorized changes can be made, and whether legitimate users can access it when needed. These questions lead to different controls and different evidence.

The short form CIA is widely used. C stands for confidentiality. I stands for integrity. A stands for availability. The order is a convention, not a priority. Which property matters most depends on context. A hospital may put availability first for treatment records. A bank may put integrity first for ledger entries. A law firm may put confidentiality first for client files.

> [!note]+ CIA is a model, not a complete list
>
> Other properties matter in real systems. Authenticity, accountability, non-repudiation, and privacy are discussed later in this note. A good risk assessment names the properties it protects rather than assuming CIA covers everything.

## Confidentiality

Confidentiality means information is accessible only to those authorized to access it. The key word is authorized. Authorization is a decision made by someone with authority. It is not the same as "people who happen to know the password".

Confidentiality can fail in many ways. An attacker may steal credentials. A user may send a file to the wrong recipient. A server may expose a directory listing. A laptop may be lost. A log may record a secret in plain text. A cloud storage bucket may be public by mistake. Each failure has a different control.

Common controls for confidentiality include the following.

- Identification and authentication establish who is asking.
- Authorization rules decide what an identified party may see.
- Encryption protects data at rest and in transit so that raw storage or network capture is not enough.
- Data minimization reduces the amount of sensitive information collected and kept.
- Classification labels information so that handling rules can be applied.
- Physical controls restrict access to paper records and devices.
- Logging and monitoring detect attempted access.

Technical detail matters. Encryption at rest protects a stolen disk but not a legitimate user who queries the application. Transport encryption protects a network path but not a compromised endpoint. A control should be matched to the way confidentiality can actually fail.

## Integrity

Integrity means information is accurate, complete, and protected from unauthorized change. Integrity covers both deliberate tampering and accidental error. A typo in a payment amount and a malicious rewrite of the same field are both integrity failures.

Integrity has several dimensions. Data integrity asks whether stored values are correct. System integrity asks whether software and configuration have not been altered without authority. Process integrity asks whether a workflow follows its rules. Communication integrity asks whether a message arrived unchanged.

Common controls for integrity include the following.

- Access restrictions limit who can write, not only who can read.
- Validation rules reject values outside expected ranges.
- Hashing and digital signatures detect change. A hash is a fixed-length value computed from data. A small change in the data produces a different hash.
- Version control and audit trails reconstruct what changed and when.
- Separation of duties prevents one person from both creating and approving a change.
- Backups support recovery when integrity is lost.
- Input validation and output encoding protect applications from injected data.

> [!warning]+ Confidentiality controls do not guarantee integrity
>
> An encrypted database can still contain wrong values. Do not assume that a strong confidentiality control protects accuracy. Integrity needs its own controls and its own evidence.

## Availability

Availability means information and systems are accessible to authorized users when needed. Availability is about time as much as secrecy. A service that requires three days to restore may fail an availability objective even if no data was stolen.

Availability failures include hardware failure, software defects, denial of service, power loss, network outage, ransomware, accidental deletion, and dependency failure. A cloud service can be unavailable because of a provider incident even when the organization's own systems are healthy.

Common controls for availability include the following.

- Redundant components remove single points of failure.
- Backups and tested restore procedures recover lost data.
- Capacity planning prevents exhaustion under load.
- Monitoring detects degradation before users report it.
- Patch management removes defects that cause outages.
- Incident response reduces the time to recover.
- Business continuity and disaster recovery plans address major disruption.
- Service level agreements define expected availability with a provider.

Testing is essential. A backup that has never been restored is a hypothesis. A failover that has never been exercised is a diagram. Availability evidence must show real tests with dates, results, and responsible people.

## Relationships and trade-offs

The three properties interact. Sometimes they support each other. Sometimes they conflict.

Encryption supports confidentiality but can harm availability if keys are lost. Strict access control supports confidentiality but can delay legitimate users during an incident. Frequent log collection supports integrity and detection but can consume storage and reduce performance. Aggressive patching supports integrity and availability but can introduce change risk.

A management system handles these trade-offs through risk decisions. The organization states which property matters for each asset and records the decision. It does not try to maximize all three at any cost. This is why risk criteria must be approved by people who understand the business.

| Situation | Primary property | Typical controls |
|---|---|---|
| Customer personal data store | Confidentiality | Encryption, access control, data minimization |
| Financial ledger | Integrity | Validation, signatures, separation of duties, audit trail |
| Emergency service scheduling | Availability | Redundancy, backups, tested recovery, monitoring |
| Public website content | Integrity and availability | Change control, caching, DDoS protection |
| Source code repository | Integrity and confidentiality | Access control, signed commits, backup |

The table is illustrative. A real assessment must consider the specific asset and the threat environment, not copy a row.

## Other security properties

CIA is a foundation, not a boundary. A mature assessment often names additional properties.

Authenticity asks whether a person, system, or record is what it claims to be. A signed message has authenticity if the signature verifies under the expected key. Authenticity supports access decisions.

Accountability asks whether actions can be attributed to an actor. Logs, unique identifiers, and approval records support accountability. Shared accounts weaken it.

Non-repudiation asks whether an actor can credibly deny an action. Digital signatures and tamper-evident logs support it. In practice, non-repudiation is a legal and technical claim, not a property that any single tool fully guarantees.

Privacy asks whether personal data is handled according to commitments and law. Privacy overlaps confidentiality but is not identical. A company may keep data confidential and still process it unfairly. Privacy also includes purpose limitation, accuracy, and the rights of individuals.

Safety asks whether a failure can cause physical harm. In industrial systems, availability and integrity can be safety properties. A delayed control signal can injure someone. Security decisions in such environments require domain expertise.

## Properties in risk assessment

Risk assessment uses properties to make impact concrete. Instead of asking how bad an event is, ask which property is harmed and by how much.

A simple method works as follows.

1. Identify the asset and the properties that matter for it. Record why.
2. Identify a threat that could harm a property.
3. Identify a vulnerability that makes the harm possible.
4. Estimate the impact if the harm occurs, using a defined scale.
5. Estimate how likely the event is, using a defined scale.
6. Decide whether the resulting risk is acceptable.

The scales are local rules. The vault does not present any numeric formula as an ISO requirement. A scoring formula may help an organization make consistent decisions, but the standard does not mandate one. What matters is that criteria are defined, approved, applied consistently, and recorded. See [[31-Risk-Identification-and-Analysis]].

> [!important]+ No mandatory scoring formula
>
> Some training materials present a fixed multiplication of likelihood and impact as if the standard requires it. That is not a verified requirement. An organization may choose a qualitative scale, a numeric scale, or a scenario-based method, provided the method is documented and applied consistently.

## Technical example: a property impact worksheet

The script below reads a small CSV of risk scenarios and reports which security properties appear. It helps a beginner check that an assessment covers more than one property.

Purpose: summarize coverage of confidentiality, integrity, and availability in a risk register.

Prerequisites: Python 3.9 or newer. No third-party packages.

Dependencies: standard library only (`csv`, `collections`, `pathlib`).

Installation: save the data as `property_impacts.csv` and the script as `summarize_properties.py`.

```csv
risk_id,scenario,property
R-001,Unauthorized export of client list,confidentiality
R-002,Accidental overwrite of billing record,integrity
R-003,Ransomware encrypts file server,availability
R-004,Backup restore not tested,availability
R-005,Shared account hides actor,accountability
```

```python
import csv
from collections import Counter
from pathlib import Path

ALLOWED = {"confidentiality", "integrity", "availability"}
EXTRA_OK = {"authenticity", "accountability", "non-repudiation", "privacy", "safety"}

with Path("property_impacts.csv").open(newline="", encoding="utf-8") as handle:
    rows = list(csv.DictReader(handle))

counts = Counter()
unknown = []
for row in rows:
    prop = (row.get("property") or "").strip().lower()
    if prop in ALLOWED or prop in EXTRA_OK:
        counts[prop] += 1
    else:
        unknown.append((row.get("risk_id", "?"), prop))

for prop in sorted(counts):
    print(f"{prop}: {counts[prop]}")
missing_core = [p for p in ALLOWED if counts[p] == 0]
if missing_core:
    print("core properties absent: " + ", ".join(sorted(missing_core)))
for risk_id, prop in unknown:
    print(f"{risk_id}: unrecognized property {prop!r}")
```

Explanation: the script counts occurrences of each property. It recognizes the three core properties and a small set of extras. It reports core properties that never appear, which may indicate a narrow assessment. Unrecognized values are listed for review rather than silently ignored.

Execution: run `python summarize_properties.py` from the folder containing the CSV.

Expected output format: one `property: count` line per property present, then optional warning lines.

Error handling: a missing file raises `FileNotFoundError`. Blank property values become unrecognized entries.

Security considerations: scenario text may describe sensitive systems. Keep the CSV restricted.

Limitations: counting mentions does not measure risk or quality. A register can mention all three properties and still be poor. Code validation: `NOT_TESTED` in this vault.

Testing method: remove all availability rows and confirm the script reports that availability is absent.

## Audit perspective

An auditor testing property coverage asks the following kinds of questions.

- Does the risk assessment identify the properties that matter for key assets?
- Are impact criteria defined in terms of properties and business effect?
- Do selected controls address the property that the risk threatens?
- Is evidence available for each selected control?
- When a property was harmed in an incident, did the incident lead to a risk update?

A common finding is a register that lists assets and threats but never states what property is at risk. The consequence is control selection by habit rather than by need.

## Advanced property analysis

Properties can conflict, and the conflict should be decided explicitly. A backup strategy illustrates this. Encrypting backups supports confidentiality. Holding many copies supports availability. Deleting old copies promptly supports privacy and reduces exposure. A single rule cannot maximize all three.

A useful technique is to write a property statement for each critical asset. The statement names the primary property and any secondary property. It gives a reason. It also names what happens if the primary property fails. This statement becomes an input to risk criteria.

### Conflict detection example

Purpose: find assets whose property statements are missing or contradictory.

Prerequisites: Python 3.9. No third-party packages.

Installation: save data as `properties.json` and script as `check_properties.py`.

```json
[
  {"asset": "Patient database", "primary": "confidentiality", "secondary": "availability"},
  {"asset": "Public website", "primary": "availability", "secondary": "integrity"},
  {"asset": "Backup archive", "primary": "", "secondary": ""}
]
```

```python
import json
from pathlib import Path

items = json.loads(Path("properties.json").read_text(encoding="utf-8"))
for item in items:
    name = item.get("asset", "?")
    primary = (item.get("primary") or "").strip()
    secondary = (item.get("secondary") or "").strip()
    if not primary:
        print(f"{name}: no primary property")
    if primary and primary == secondary:
        print(f"{name}: primary and secondary are the same")
print(f"checked {len(items)} assets")
```

Explanation: the script flags missing primary properties and duplicate primary and secondary values. Expected output is one line per issue and a count. Error handling: malformed JSON raises `json.JSONDecodeError`. Security considerations: asset names may be sensitive. Limitations: the script does not judge whether a property choice is correct. Code validation: `NOT_TESTED`. Testing method: complete the backup archive row and confirm findings clear.

## Properties in incident review

Incidents reveal which properties were actually at risk. An event that was classified as a confidentiality issue may turn out to be an availability issue. Reviewing the property helps choose the right control.

A repeated integrity failure often points to process design. A repeated availability failure often points to capacity or dependency. A repeated confidentiality failure often points to access or handling. Matching the pattern to the property makes corrective action more targeted.

## Where to go next

Read [[03-ISMS-Fundamentals]] for the system context. Read [[31-Risk-Identification-and-Analysis]] for asset and threat identification. Read [[19-A.9-Access-Control]] for confidentiality controls, [[22-A.12-Operations-Security]] for integrity and availability controls, and [[27-A.17-Business-Continuity]] for continuity. For cryptography background, use path text `04-Cryptography/Cryptography-Fundamentals/` rather than duplicating theory here.

## Summary

CIA names the three core properties that security protects. Confidentiality limits access to authorized parties. Integrity keeps information accurate and complete. Availability keeps systems usable when needed. Other properties such as authenticity, accountability, and privacy may be added. Risk assessment should state which properties matter and choose controls accordingly. No scoring formula is mandated by the standard.

## References

- [ISO/IEC 27001 standard page](https://www.iso.org/standard/27001) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Edition not verified. Accessed 2026-11-27.
- [ISO information security management overview](https://www.iso.org/iso-27001-information-security.html) — ISO. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NIST Risk Management Framework information](https://csrc.nist.gov/projects/risk-management) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [ISO home page](https://www.iso.org/) — International Organization for Standardization. Automated fetch returned HTTP 403 on 2026-11-27. Accessed 2026-11-27.
- [IEC home page](https://www.iec.ch/) — International Electrotechnical Commission. Accessed 2026-11-27.
