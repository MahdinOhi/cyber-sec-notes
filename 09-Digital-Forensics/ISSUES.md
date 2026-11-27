---
title: Digital Forensics — Issues Ledger
aliases:
  - Digital Forensics Issues
tags:
  - digital-forensics
  - issues
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Issues Ledger

A structured record of issues found during research, writing, and validation.

| Severity | Affected File | Description | Status |
|---|---|---|---|
| CRITICAL | Domain-wide | Never analyze original evidence. Every practical workflow must use a verified working copy and record hashes, tools, versions, timezones, and transfers. | OPEN |
| HIGH | Domain-wide | No commands or code executed on live evidence or lab systems during writing. All output is labelled illustrative and code validation is `NOT_TESTED`. | OPEN |
| HIGH | `LEARNING-PLAN.md`, `Forensics-Fundamentals/` | NIST SP 800-86 (August 2006) and SP 800-101 Rev. 1 (May 2014) are old but still published as final. Presented as historical guidance with modern-device limits. Verified 2026-11-27. | FIXED |
| HIGH | `Memory-Forensics/` | Volatility plugin names differ between Volatility 2 and 3. Verified Volatility 3 names are used and readers are warned not to assume cross-version availability. Verified from official docs 2026-11-27. | FIXED |
| MEDIUM | `Memory-Forensics/Memory-Acquisition-Workflow.md` | Duplicate basename with `Evidence-Collection/Memory-Acquisition.md` made 13 wiki links ambiguous. The memory note was renamed, 10 inbound links and the tracker row updated. | FIXED |
| MEDIUM | `File-System-Analysis/Journaling.md` | The topic was skipped at a writer boundary. Written centrally with ext4 JBD2 and NTFS `$LogFile` internals, read-only workflow, Python superblock parser, and References. | FIXED |
| MEDIUM | All lab notes | Dataset availability, licensing, and usage conditions change. Record source and license in every lab and flag unverified terms. | OPEN |
| MEDIUM | `Forensics-Tools/` | Maintained tools are distinguished from historical tools. Rekall and md5deep are labelled historical, not current recommendations. | FIXED |
| MEDIUM | Domain-wide | Mermaid diagrams required rendering validation. All 378 diagrams rendered successfully with mermaid-cli 12.2.0. | FIXED |
| MEDIUM | Domain-wide | Reference URLs are curated from primary sources. Several writers live-checked URLs and replaced dead ones; some vendor pages return non-2xx to automated clients. | OPEN |
| LOW | `Log-Analysis/` | 10 concept notes are 1,281–2,061 words and 6 labs are 1,220–1,791 words, below the word targets. Topics and the 31-section lab contract are complete. Deepen in a later pass. | DEFERRED |
| LOW | `Memory-Forensics/`, `File-System-Analysis/` | A few notes sit below the word target (Memory minimum 2,406; File-System minimum 2,162). All required topics are present. | DEFERRED |
| MEDIUM | Domain-wide | Gap-filling pass added 16 new notes for topics absent from the first build: BLAKE2/BLAKE3, Guymager, ewf-tools, AVML and DumpIt, Arkime, DoH/DoT, virtual disk formats, swap space, NTFS `$Secure`/Recycle Bin, data runs and reparse points, Time Machine, OSAC/INTERPOL guidance, hash utilities, timeline utilities, metadata parsers, and evidence classification. No existing note was overwritten. | FIXED |
| MEDIUM | All 60 labs | The expanded lab contract requires 31 H2 sections. The first build had 26. Added `## Objective`, `## Prerequisites`, `## Safety Requirements`, `## Verification` and `## Troubleshooting` with category-specific content to all 60 labs. | FIXED |
| LOW | `Forensics-Tools/`, `Disk-Forensics/` | Several new tool notes rely on official pages that were fetched, but DumpIt, Guymager upstream, INTERPOL and ENFSI pages could not be verified. Those passages are labelled unverified. | OPEN |
| LOW | Domain-wide | Cross-domain links use path text to avoid broken links. Do not convert them to wiki links without verifying the target. | FIXED |

## Notes

- Severity values: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`.
- Status values: `OPEN`, `FIXED`, `FALSE_POSITIVE`, `DEFERRED`.
- Validation labels in `PROGRESS.md`: `PASSED`, `FAILED`, `NOT_TESTED`, `NOT_APPLICABLE`.
- Add new issues as found. Record both problem and correction when fixed.
