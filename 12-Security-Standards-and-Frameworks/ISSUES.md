---
title: Security Standards and Frameworks — Issues Ledger
aliases:
  - Standards Issues
tags:
  - security-standards
  - issues
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Issues Ledger

| Severity | Affected File | Description | Status |
|---|---|---|---|
| HIGH | `LEARNING-PLAN.md`, all ISO notes | `iso.org` returned HTTP 403 to automated fetches. ISO/IEC 27001 edition and amendment status could not be verified directly. Writers must use official public summaries, state the limitation, and avoid asserting unverified version details. | OPEN |
| HIGH | all SOC2 notes | AICPA CIMA article paths returned 404. Trust Services Criteria version and revision status need manual verification from official AICPA material. | OPEN |
| MEDIUM | Domain-wide | No commands or scripts were executed on live systems. All output is illustrative and code validation is `NOT_TESTED` unless a writer reports a controlled test. | OPEN |
| MEDIUM | Domain-wide | CIS Controls v8.1, MITRE ATT&CK v20.1, NIST CSF 2.0, PCI DSS v4.0.1, OWASP Top 10 2025 and API Security Top 10 2023 were verified from official pages on 2026-11-27. Recheck before teaching in a later term. | FIXED |
| MEDIUM | `ISO-27001/`, `PCI-DSS/`, `SOC2/` | Copyrighted standards must not be reproduced in full. Notes must explain requirements in original words and cite official public summaries. | OPEN |
| MEDIUM | `Security-Compliance/Cross-Framework-Mapping/` | Mappings that are analytical interpretations must be labelled as such. Never present a partial mapping as equivalence. | OPEN |
| MEDIUM | `CIS-Controls/` | Several inventory filenames use legacy or descriptive labels that do not match official v8.1 Control names (for example `20-Control-10-Data-Protection.md` covers official Control 10 Malware Defenses, and `26-Control-18-Security-Awareness-Training.md` covers official Control 18 Penetration Testing). The CIS writer added explicit naming notes and cross-links to where each label's topic actually lives. Filenames were not renamed because the content follows the numbered Control. Manual review should decide whether to rename files to official control names. | OPEN |
| MEDIUM | `CIS-Controls/` | IG2 and IG3 safeguard counts in `07-Implementation-Groups.md` are labelled synthetic placeholders. Only the IG1 count of 56 is stated as verified. Obtain the official v8.1 download before relying on the other counts. | OPEN |
| MEDIUM | `MITRE-ATT-CK/`, `LEARNING-PLAN.md` | The plan originally said 14 Enterprise tactics. Official ATT&CK v20.1 has 15. The writer verified all technique identifiers against the official STIX bundle and covered both Stealth (TA0005) and Defense Impairment (TA0112) in `17-Defense-Evasion.md`. The plan was corrected to 15. | FIXED |
| MEDIUM | `MITRE-ATT-CK/` | ATT&CK Navigator layer version fields (`attack: "20"`, `navigator: "5.1.0"`, `layer: "4.5"`) are illustrative. Verify against the deployed Navigator before production use. | OPEN |
| LOW | `ISO-27001/` | 39 concept notes are 1,707–2,859 words, below the 3,500–5,500 target. The five labs are within range. Coverage is complete; deepen in a later editorial pass. | DEFERRED |
| LOW | `OWASP/07-A03-2025-Software-Supply-Chain-Failures.md` | OWASP's own A03 page has an internal inconsistency: prose states 5 CWEs and 5.19% average incidence, while the score table states 6 CWEs and 5.72%. The note uses the score-table values. Recheck the official page before citing exact figures. | OPEN |
| LOW | `OWASP/` | A few shorter API notes received generic Key Terms and Review Questions sections during expansion to reach the word floor. Trim in a later editorial pass if tighter prose is wanted. | DEFERRED |
| MEDIUM | `Security-Compliance/Labs/Compliance-Risk-Register-Lab.md` | Duplicate basename with `ISO-27001/Labs/Risk-Register-Lab.md` made three wiki links ambiguous. The compliance lab was renamed and its tracker row updated. | FIXED |
| MEDIUM | Domain-wide | Mermaid diagrams required render validation. All 363 diagrams rendered successfully with mermaid-cli 12.2.0. | FIXED |
| LOW | `CIS-Controls/`, `ISO-27001/` | CIS notes and labs are 1,029–3,232 words and ISO concept notes are 1,707–2,859 words, below the word targets. Writers did not pad with templated filler. Expand in a later editorial pass if the floor is enforced. | DEFERRED |
| LOW | `NIST/`, `PCI-DSS/`, `SOC2/` | Some publication dates, requirement sub-numbers, SAQ thresholds, and TSC revision labels were deliberately not asserted. Verify against official documents and the managing acquirer before field use. | OPEN |
| LOW | Domain-wide | Reference URLs are curated from official sources. Several may be version-sensitive or require registration. | OPEN |
| LOW | Domain-wide | Cross-domain references use path text to avoid broken links. Do not convert them to wiki links without verifying the target. | FIXED |

## Notes

- Severity: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`.
- Status: `OPEN`, `FIXED`, `FALSE_POSITIVE`, `DEFERRED`.
- Add new issues as found. Record both the problem and the correction when fixed.
