---
title: Compliance Validation
module: Security Standards and Frameworks
category: PCI DSS
difficulty: Intermediate
tags:
  - pci-dss
  - saq
  - roc
  - aoc
  - qsa
  - asv
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - PCI SSC document library
  - PCI SSC assessor program listings
---

# Compliance Validation

Compliance validation is the process of producing evidence that an entity meets PCI DSS and submitting that evidence to the organization that manages the compliance program. This note explains the main validation paths, the artifacts they produce, and the roles of assessors and scanning vendors. It describes concepts in original words. Exact form fields, thresholds, and due dates belong to the payment brands and acquirers.

> [!info]+ Key idea
>
> Validation is a proof activity, not the security work itself. An entity either completes a self-assessment or undergoes an assessor-led report, and the result is accompanied by an attestation. An acquirer or payment brand decides which path applies.

## Who manages compliance

The PCI Security Standards Council writes standards and runs qualification programs. It does not usually decide that a particular merchant must submit a report. Payment brands manage compliance programs. Acquirers enforce those programs with their merchants. A service provider may validate directly with the brands and then provide evidence to customers.

This division explains several practical facts. A merchant who asks which form to submit should ask the acquirer, not a generic forum. A service provider that changes its scope should notify customers. An assessor can explain how to perform an assessment but cannot change the program rules. The official PCI SSC pages state that the decision about which entities must validate is at the discretion of organizations that manage compliance programs.

Program rules vary between brands. They may set different thresholds, submission dates, and documentation requirements. This note therefore avoids specific level thresholds. A reader should obtain the current rules from the acquirer and record them in the program register.

## The validation paths

Two main paths cover most entities.

A self-assessment is completed by the entity itself. The entity selects the appropriate questionnaire, answers the questions, documents evidence, and signs an attestation. Self-assessment does not mean that no evidence is needed. It means that no independent assessor performs the assessment. The organization is still responsible for accuracy.

An assessor-led assessment is performed by a Qualified Security Assessor, usually shortened to QSA. A QSA company is an independent security organization qualified by the PCI SSC. The assessor examines evidence, interviews personnel, performs technical checks, and produces a Report on Compliance, usually shortened to ROC. The report is accompanied by an Attestation of Compliance, shortened to AOC.

Some organizations use Internal Security Assessors. An ISA is trained and qualified by the PCI SSC to perform internal assessments for the employing organization under the applicable program rules. An ISA-led assessment is still an internal activity in many programs. The acquirer decides whether it is accepted.

External vulnerability scanning is a separate activity. An Approved Scanning Vendor, shortened to ASV, performs scans from outside the environment and produces a result that may need to show a passing status. Not every entity is required to submit scan results, and the applicable requirement and schedule belong to the program rules.

```mermaid
flowchart TD
  A["Entity that handles account data"] --> B{"Who decides validation"}
  B --> C["Acquirer or payment brand"]
  C --> D{"Validation path"}
  D --> E["Self-assessment questionnaire"]
  D --> F["QSA-led report on compliance"]
  E --> G["Attestation of compliance"]
  F --> G
  G --> H["Submit to acquirer or brand"]
  D --> I["External ASV scans where applicable"]
  I --> H
```

The diagram shows the decision path. The first decision belongs to the program manager, not to the entity alone. The second decision depends on program rules and scope. Both paths end with an attestation. Scanning is an additional artifact rather than a replacement for either path.

## Self-assessment questionnaires

A self-assessment questionnaire, shortened to SAQ, is a structured set of questions for a defined type of environment. The exact conditions for each SAQ belong to the official documents and the acquirer. The families below are commonly encountered, described here in general terms for learning.

| SAQ family | Typical environment described in general terms |
|---|---|
| SAQ A | Payment processing is fully outsourced and the merchant does not electronically store, process, or transmit account data on its own systems |
| SAQ A-EP | E-commerce where the merchant does not store account data but its website can affect the security of the payment page |
| SAQ B | Card-present environments using imprint machines or standalone terminals without a connection to a local area network |
| SAQ B-IP | Card-present environments using a validated point-of-interaction terminal connected over the internet protocol |
| SAQ C | Card-present environments where a connected point-of-sale system is part of the merchant network |
| SAQ C-VT | Card-not-present environments where payments are keyed into a virtual terminal through a web browser |
| SAQ D | Other merchants and service providers, including environments that do not fit a shorter form |

Several variants exist for point-to-point encryption and for service providers. The important skill is not memorizing letters. It is matching the architecture to the eligibility conditions. A merchant with a hosted payment page may not qualify for the shortest form if its own site can influence the payment flow. A merchant with a connected point-of-sale system should not use a form intended for standalone terminals.

Selecting the wrong SAQ is a common finding. The error is usually caused by an optimistic reading of the words outsourced or hosted. The acquirer can reject the submission, and the entity may have to repeat the work. A safe method is to write a short architecture description, compare it with the official eligibility conditions, and ask the acquirer when the answer is unclear.

## The Attestation of Compliance

The Attestation of Compliance, shortened to AOC, is a signed document that states what was validated, for whom, under which standard version, and on what date. It is the artifact that most people ask for. A service provider gives an AOC to customers. A merchant submits an AOC to an acquirer.

Reading an AOC requires attention to detail. Check the entity name, the standard version, the assessment date, the validation path, and the scope statement. An AOC for a parent company may not cover a subsidiary. An AOC for one service line may not cover the platform that a customer uses. An AOC that is close to expiry should be refreshed. A copied signature page without the supporting scope statement is not enough.

An AOC is a statement about an assessment, not a guarantee that no breach will occur. It also has a finite life. The renewal cycle is set by the program. Organizations should track the expiry date and begin the next cycle early enough to avoid a gap.

## The Report on Compliance

A QSA-led assessment produces a Report on Compliance. The report records the scope, the requirements tested, the results, and any compensating controls. The assessor selects samples and documents evidence. The entity provides artifacts and access to personnel and systems.

Preparation makes a large difference. A clean scope document, an up-to-date inventory, and a control register reduce fieldwork. An assessor who has to reconstruct the environment from interviews will take longer and may find inconsistencies. The internal testing program described in [[06-Requirements-and-Testing-Procedures]] is the best preparation.

The report may identify items that are not in place. A finding does not necessarily prevent an AOC, because programs define how remediation and interim validation are handled. The organization should agree a plan with the assessor and acquirer rather than hiding the issue. Attempting to influence a sample by preparing only a few systems is both ineffective and damaging to trust.

## Approved Scanning Vendors

An ASV is a company qualified by the PCI SSC to perform external vulnerability scanning. The scan checks systems that are visible from outside the environment. The result may need to show no high-severity findings, according to the program's rules. Internal scans are separate and are usually performed by the organization.

ASV scanning has limits. An external scan sees only what is exposed. It cannot inspect configuration inside a private network. It may produce false positives that need review. A passing external scan does not mean that internal systems are patched. The standard also expects internal scanning and remediation, which are covered in Requirement 11.

A good scanning process keeps an inventory of external addresses, schedules scans at the required frequency, reviews findings, remediates, and re-scans to show completion. Disputes about a finding should be documented with a reason. The final scan report and the remediation record together form the evidence.

## The submission package

A submission is more than a single file. A merchant typically sends the completed questionnaire or report, the attestation, and any scan results the program requires. The package should use the template currently published by the brand or acquirer. An older template may be rejected even when the underlying work is sound.

Before submitting, check four things. Confirm that the entity name and merchant identifier match the acquirer's records. Confirm that the standard version and assessment period are correct. Confirm that the scope statement matches the current environment. Confirm that every signature and date is present. A missing signature is a surprisingly common cause of delay.

Keep a complete copy of the package with the evidence register. An acquirer may ask follow-up questions months later. A service provider may need to demonstrate its status to several customers. A single well-organized folder with a dated inventory of contents is more useful than a collection of emails.

## Service provider validation in detail

Service providers are a critical part of the payment chain. A gateway, hosting platform, managed security provider, or call center may handle data for hundreds of merchants. A failure at the provider can affect all of them. Validation gives customers a way to check the provider's controls without performing an assessment themselves.

A service provider first determines scope. The platform, management systems, support tools, and backup storage are usually part of it. The provider then selects its validation path according to brand program rules. Larger providers commonly undergo a QSA-led assessment and receive a report and attestation. The attestation is distributed to customers and may be published through a portal.

Customers should do more than collect the document. Read the scope statement and compare it with the services actually purchased. Check the date. Ask whether any sub-service providers are used and how they are validated. Review the contract for security obligations, incident notification, and evidence rights. Monitor the provider over time through reviews and security reports. A service provider relationship is governed, not trusted blindly. Requirement 12 covers the governance side, and [[19-Requirement-11-Test-Security]] covers the testing side.

## Breach response and forensic investigation

Validation is not the same as incident response. A PCI Forensic Investigator is a qualified professional who investigates suspected payment card breaches. The investigation may be required by a payment brand after a suspected compromise. Its purpose is to determine what happened, which data was affected, and how the compromise occurred.

An organization should not wait for a breach to build a response plan. The plan should name a coordinator, define how to preserve evidence, list the parties to notify, and include a communication path to the acquirer and the payment brands. Requirement 12 addresses incident response planning and testing. Requirement 10 addresses the logs that make investigation possible. An environment without reliable logs turns a breach into a long and uncertain investigation.

After an incident, the organization should update its risk assessment and controls. A breach is strong evidence that a previous assumption was wrong. The scope may change, a provider may be replaced, and new monitoring may be added. Keeping the validation package current with those changes prevents a mismatch at the next assessment.

## Questions readers often ask

Does self-assessment mean the organization is not really assessed? No. The entity performs the assessment and signs the attestation. Accuracy remains its responsibility. The acquirer may ask for supporting evidence.

Can one AOC cover several locations? Only if the scope statement includes them. An attestation for a single site does not automatically cover a second site added later. Check the named entities and the scope description.

Is a passing ASV scan enough to prove vulnerability management? No. It covers externally visible systems. Internal scanning, remediation, and re-testing are separate activities.

How soon should a service provider AOC be renewed? The program sets the cycle, and the expiry date is printed on the document. Start the request before the expiry so that customers never see a gap.

Who decides whether an ISA assessment is acceptable? The organization managing the compliance program, usually the acquirer or payment brand. An ISA qualification does not by itself change a program rule.

## Practical example: a synthetic validation register

Purpose: track validation artifacts and expiry dates in a small register. Prerequisites: Python 3.8 or later. Installation: no third-party packages. Dependencies: the standard library. All entries are invented.

```python
from datetime import date

TODAY = date(2026, 11, 27)
ARTIFACTS = [
    {"name": "Merchant SAQ AOC", "expires": date(2027, 3, 31)},
    {"name": "Gateway service provider AOC", "expires": date(2026, 12, 15)},
    {"name": "ASV scan result", "expires": date(2026, 12, 31)}
]

def days_left(item):
    return (item["expires"] - TODAY).days

def report(items):
    for item in items:
        remaining = days_left(item)
        flag = "RENEW SOON" if remaining < 60 else "current"
        print(f"{item['name']:34s} {remaining:4d} days {flag}")

if __name__ == "__main__":
    report(ARTIFACTS)
```

Explanation: the register holds artifact names and dates. The function subtracts a fixed reference date and prints the remaining days. A synthetic threshold of sixty days marks items for renewal. In a live program, the reference date would be the current date and the threshold would come from policy.

Execution: save as `validation_register.py` and run `python validation_register.py`. Expected output format: one line per artifact with a padded name, a number of days, and a status phrase. Error handling: a malformed date would raise an error, so a production script should validate input. Security considerations: the script uses only invented names and dates. Limitations: it does not read a calendar system and does not submit anything. Testing method: change one synthetic expiry to a date within the threshold and confirm that the flag changes. Code validation status: NOT_TESTED.

## Continuous compliance

An annual submission is a snapshot. A breach can happen the day after a successful assessment. A continuous program keeps controls operating between submissions. It monitors configuration, reviews access, scans for vulnerabilities, and tracks evidence freshness. The assessment then confirms a program that already works.

A continuous program needs ownership. A compliance coordinator maintains the register and chases missing evidence. System owners produce artifacts as part of routine work. Management receives a short report with trends, such as overdue reviews or recurring findings. Exceptions are recorded with an expiry date so that they do not become permanent.

Metrics help but can mislead. A count of closed tickets says little if the tickets are trivial. A percentage of passing scans says little if the scan is unauthenticated. Choose metrics that reflect outcomes, such as the time to remediate a critical vulnerability, the number of accounts removed in an access review, and the number of segmentation tests completed on schedule.

## Common findings and remediation

Common findings include an expired AOC from a service provider, a SAQ that does not match the architecture, an ASV scan that is not passing, missing evidence for a requirement, and a scope statement that conflicts with the network diagram. Another pattern is a service provider list that has not been reviewed, so a vendor with expired evidence remains in use.

Remediation starts with the register. Record the artifact, the owner, the due date, and the action. Request current attestations from suppliers. Re-select the SAQ if the architecture changed. Fix scan findings and re-scan. Update the scope document after the fix. Close items only when the replacement artifact is received and checked.

## Related notes

- [[03-PCI-SSC-and-Related-Standards]] for the assessor and product programs.
- [[05-Scope-and-Applicability]] for deciding what is assessed.
- [[06-Requirements-and-Testing-Procedures]] for the evidence behind validation.
- [[28-SAQ-ROC-and-AOC]] and [[29-QSA-and-ASV]] for deeper practice.

## Validation at different scales

A small shop and a global service provider use the same standard but very different processes. The shop may have one payment channel, a short self-assessment, and a handful of artifacts. Its main risk is selecting the wrong form and forgetting the annual cycle. A simple calendar reminder and a folder of current documents are enough.

A large enterprise has many channels, regions, and suppliers. It needs a program office that owns the register, a mapping of entities to assessments, and a schedule that staggers renewals. A single enterprise may submit several attestations for different legal entities. The program office must keep the scope statements straight so that an artifact is not used where it does not apply.

The middle case is a growing business that has just added a second payment channel. This is the point where scope changes fastest. A new e-commerce site may introduce a new SAQ family. A new hosting provider adds a service provider to monitor. A new connected point-of-sale system changes the network boundary. The validation path should be reviewed whenever the payment architecture changes, not only when the annual date arrives.

Across all scales, the same principle holds. Validation is the output of a control program. If the program is weak, the validation exercise becomes expensive and late. If the program is healthy, validation is a formal confirmation of work already done.

## Building the evidence binder

An assessment binder should be organized so that a reviewer can find an artifact without asking. A useful structure has one section per requirement. Each section contains the result, the scope of evidence, a short list of artifacts, and a note on any exception. A table of contents links requirement numbers to pages. The binder should include the scope document and the network diagrams at the front, because every later section depends on them.

Each artifact should be labelled. A label includes the requirement, the artifact type, the system or process covered, and the date. A file named `firewall-export-2026-11-20.pdf` is more useful than `export-final-v2.pdf`. A short note that explains how the artifact was produced helps the assessor. If a sample was selected, say how it was selected.

The binder is a view, not a store. The authoritative records should live in the systems that create them. Copying a record into a binder freezes it at a point in time, which is exactly what an assessment needs, but the live record continues to change. Keep both. The binder supports the assessment. The live records support the program.

After the assessment, update the binder with the final report and the attestation. Record the assessment date and the next due date. Note any findings and their closure dates. The next cycle then starts from a known baseline rather than from an empty folder.

## Questions readers often ask

SAQ eligibility, merchant levels, submission due dates, and scan frequencies are program rules that vary by payment brand and acquirer. This note describes the concepts without asserting specific thresholds. The current standard and the managing acquirer are the sources of truth.

The SAQ families listed here are described in general terms. The official instructions define the eligibility conditions in precise language, and variants exist for specific technologies. A reader must not choose a form from a summary. Read the current instructions and confirm with the acquirer before submitting. The illustrative dates and thresholds in the code example are synthetic and are not program requirements. The description of validation paths is also general. A service provider may have obligations that differ from a merchant, and a brand may require an artifact that another brand does not. Confirm the exact submission requirements with the organization that manages the program before planning the cycle. An acquirer can also change requirements between cycles. Keep the current program rules in the same register as the attestations, and record the date you received them. A submission built on last year's rules may be rejected even when the security work is sound.

A final habit is to keep a short history of each validation cycle. Record the date, the artifact submitted, the assessor or vendor involved, and any follow-up questions. A history shows whether validation is improving. It also helps a new coordinator understand the program without reconstructing past conversations. The history and the current package belong in the same folder.

## References

- [PCI Data Security Standard](https://www.pcisecuritystandards.org/standards/pci-dss/) — PCI Security Standards Council. Accessed 2026-11-27.
- [Qualified Security Assessors](https://www.pcisecuritystandards.org/assessors_and_solutions/qualified_security_assessors) — PCI Security Standards Council. Accessed 2026-11-27.
- [Approved Scanning Vendors](https://www.pcisecuritystandards.org/assessors_and_solutions/approved_scanning_vendors) — PCI Security Standards Council. Accessed 2026-11-27.
- [Internal Security Assessors](https://www.pcisecuritystandards.org/program_training_and_qualification/internal_security_assessor_certification/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC Document Library](https://www.pcisecuritystandards.org/document_library/) — PCI Security Standards Council. Accessed 2026-11-27.
- [PCI SSC FAQs](https://www.pcisecuritystandards.org/faqs/) — PCI Security Standards Council. Accessed 2026-11-27.
