---
title: Operating System Security — Issues Ledger
aliases:
  - OS Security Issues
tags:
  - operating-system-security
  - issues
type: index
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Issues Ledger

A structured record of technical issues discovered during writing and validation.

| Severity | Affected File | Description | Status |
|---|---|---|---|
| MEDIUM | `LEARNING-PLAN.md` | Initial headline note count was 347; exact inventory in `PROGRESS.md` totals 344. Plan updated to match the tracker. | FIXED |
| LOW | `PROGRESS.md` | Per-chapter summary initially used estimated counts. Corrected to exact counts from the row inventory. All 344 rows now show COMPLETED with date 2026-11-25. | FIXED |
| MEDIUM | `Windows-Security/Executive-Subsystem.md`, `Windows-Security/Windows-Security-Summary.md` | Three `[[I/O-Manager]]` links pointed to a note named `I-O-Manager.md`. Replaced with the correct target. | FIXED |
| LOW | `Windows-Security/Security-Baselines-Windows.md` | `[[NIST SP 800-53 Rev. 5]]` targeted a note in another domain. Replaced with plain text and a path reference. | FIXED |
| LOW | `Process-Security/Suspicious-Process-Behavior.md` | `[[MITRE ATT&CK T1059]]` targeted a nonexistent note. Replaced with a reference pointer. | FIXED |
| MEDIUM | `Memory-Protection/ASLR-Verification-Lab.md` | Duplicate basename with `Practical-Labs/Memory-Protection/ASLR-Verification-Lab.md` made seven wiki links ambiguous. The concept note is now `ASLR-Verification.md`; six links and the plan/tracker entries were updated. | FIXED |
| MEDIUM | Domain-wide | Mermaid diagrams required validation with a renderer. All 336 diagrams extracted from the 344 notes rendered successfully with mermaid-cli 12.2.0. | FIXED |
| MEDIUM | Domain-wide | No commands or code executed on live systems during writing. All output is labelled illustrative; no live transcripts were fabricated. | OPEN |
| MEDIUM | Domain-wide | Version-sensitive behaviour (kernel versions, Windows builds, Secure Boot PCR assignments, tool releases, Sysmon schema, event IDs) must be verified on target systems. | OPEN |
| LOW | `Windows-Security/` | 51 of 53 notes are 1,085–2,529 words, below the 2,500-word concept target (chapter average 1,537). Required topics and five depth levels are present. Deepen in a later editorial pass. | DEFERRED |
| LOW | `Practical-Labs/` | Word counts range 1,677–2,750 (average 2,026). 25 labs are below the 2,000-word lab target. All 18 required sections are present in every lab. | DEFERRED |
| LOW | Domain-wide | Reference URLs were curated from primary sources but not individually re-fetched this session. A few may be version-sensitive or return HTTP 403 to automated clients. | OPEN |

## Notes

- Status values: `OPEN`, `FIXED`, `FALSE_POSITIVE`, `DEFERRED`.
- Severity values: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`.
- Record new issues here as they are found; do not silently change technically incorrect notes.
