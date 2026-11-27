---
title: OSINT and Information Gathering — Issues Ledger
aliases:
  - OSINT Issues
tags:
  - osint
  - issues
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Issues Ledger

| Severity | Affected File | Description | Status |
|---|---|---|---|
| HIGH | Domain-wide | The `16-OSINT-and-Information-Gathering/` directory did not exist in the vault at the start of work. It was created from the supplied structure with ten module directories and ten `Labs/` directories. | FIXED |
| HIGH | Domain-wide | No commands or Python code were executed on live services during writing. All output is illustrative and code validation is `NOT_TESTED` unless a writer reports a controlled test. | OPEN |
| HIGH | Domain-wide | Respect privacy, rate limits and service terms. No harassment, doxxing, stalking, impersonation, credential collection, or private account access. Violations are out of scope. | OPEN |
| MEDIUM | `09-OSINT-Tools/` | Tool maintenance status, installation methods, API limits and paid tiers change often. Verify against official sources before relying on a tool. Historical tools must be labelled. | OPEN |
| MEDIUM | All lab notes | Target availability and licensing change. Use public, synthetic, owned or authorized targets and record scope in every lab. | OPEN |
| MEDIUM | Domain-wide | Reference URLs are curated from official sources. Several may be version-sensitive or change without notice. | OPEN |
| MEDIUM | Domain-wide | Mermaid diagrams required rendering validation. All 215 diagrams rendered successfully with mermaid-cli 12.2.0. | FIXED |
| MEDIUM | `05-IP-and-Network-OSINT/`, `10-Reporting-and-Operational-Security/` | Many notes sit below the 3000-word target (IP notes 1,673–3,235; reporting notes 2,784–3,029). Topics and five depth levels are present. Deepen in a later pass. | DEFERRED |
| MEDIUM | `09-OSINT-Tools/` | Tool notes are 2,514–2,667 words, below the 3000-word concept floor but within the tool-note target. Maintenance status is a dated observation, not a permanent verdict. | DEFERRED |
| MEDIUM | `16-OSINT-and-Information-Gathering/` | A writer overwrote the shared local validator with a hardcoded script. A uniquely named generic validator was restored and used for final validation. | FIXED |
| LOW | `02-Google-Dorking/cache-Operator.md`, `related-Operator.md` | These operators are described as unsupported based on their absence from current official Google documentation. No direct Google announcement was retrieved (web search returned HTTP 402). Verify before teaching them as active operators. | OPEN |
| LOW | `02-Google-Dorking/` | Several operator notes use a repeated case/casebook section structure. Content is topic-specific but formulaic; vary it in a later editorial pass. | DEFERRED |
| LOW | Domain-wide | Several writers noted time-sensitive claims (Google cache retirement, DuckDuckGo partner mix, API pricing, tool flags, DMARCbis status, Custom Search JSON API closure to new customers) that need rechecking against official sources. | OPEN |
| LOW | Domain-wide | Cross-domain references use path text to avoid broken links. Do not convert them to wiki links without verifying the target. | FIXED |

## Notes

- Severity: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`.
- Status: `OPEN`, `FIXED`, `FALSE_POSITIVE`, `DEFERRED`.
- Validation labels in `PROGRESS.md`: `PASSED`, `FAILED`, `NOT_TESTED`, `NOT_APPLICABLE`.
- Add new issues as found. Record both problem and correction when fixed.
