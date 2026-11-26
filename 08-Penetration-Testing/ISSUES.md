---
title: Penetration Testing — Issues Ledger
aliases:
  - Penetration Testing Issues
tags:
  - penetration-testing
  - issues
type: index
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Issues Ledger

A structured record of technical issues found during research, writing, and validation.

| Priority | Affected File | Description | Status |
|---|---|---|---|
| HIGH | Domain-wide | No commands or code executed on live systems during writing. All output is labelled illustrative and PROGRESS.md records code validation as `NOT_TESTED`. | OPEN |
| HIGH | Domain-wide | Tool versions, command options, and platform availability change often. Verify each against installed versions before use. | OPEN |
| HIGH | `Exploitation/` | Five notes claimed A03:2025 Injection and one claimed A07:2025 Identification and Authentication Failures. Corrected to the verified names A05:2025 Injection and A07:2025 Authentication Failures. | FIXED |
| MEDIUM | `Module 10: Practice Scenarios` | Availability, licensing, and free versus paid status of named platforms must be checked before a lab is relied on. Some writers verified Nmap, Juice Shop, DVWA, Greenbone, PortSwigger Academy and enum4linux-ng terms live; the rest are flagged in-note. | OPEN |
| MEDIUM | `Reporting/Remediation-in-Reports.md` | Duplicate basename with `Vulnerability-Analysis/Remediation-Recommendations.md` made 57 wiki links ambiguous. The Reporting note was renamed and its inbound links and tracker row updated. | FIXED |
| MEDIUM | 15 scenario notes in `Practice-Scenarios/` | References appeared as `### References` instead of `## References`. Converted in all 15 files. | FIXED |
| MEDIUM | `CVSS-v4.0.md`, `CVSS-Metric-Groups-and-Calculation.md` | CVSS v4.0 facts verified from FIRST on 2026-11-26: Base, BT, BE and BTE nomenclature; Attack Requirements metric; passive and active User Interaction; Scope retired; separate Vulnerable and Subsequent System impacts; Threat group; retired RL and RC; Supplemental metrics. | FIXED |
| MEDIUM | `CISA-KEV-Catalog.md` | KEV catalog verified from CISA on 2026-11-26. Entry count changes daily. Notes must say "check the live catalog" rather than quote a fixed count. | FIXED |
| MEDIUM | Domain-wide | Mermaid diagrams required rendering validation. All 327 diagrams rendered successfully with mermaid-cli 12.2.0. | FIXED |
| LOW | `Methodology/` | 30 notes range 1,332–3,530 words (average 1,821), below the 3,000–5,000 target. All five depth levels and required topics are present. Deepen in a later editorial pass. | DEFERRED |
| LOW | `Reporting/` templates | Six of nine templates sit just below the 1,500-word floor (1,512–1,548). Content is complete. | DEFERRED |
| LOW | Domain-wide | Reference URLs are curated from primary sources. Several writers live-checked URLs and replaced dead ones; CISA and NVD return HTTP 403 to automated clients and FIRST PTES timed out. | OPEN |
| LOW | Domain-wide | Cross-domain links use path text to avoid broken links. Do not convert them to wiki links without verifying the target. | FIXED |

## Notes

- Priorities: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`.
- Status values: `OPEN`, `FIXED`, `FALSE_POSITIVE`, `DEFERRED`.
- Add new issues as found. Record both the problem and the correction when fixed.
- Validation labels in `PROGRESS.md`: `PASSED`, `FAILED`, `NOT_TESTED`, `NOT_APPLICABLE`.
