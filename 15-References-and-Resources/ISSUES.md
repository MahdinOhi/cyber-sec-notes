---
title: References and Resources — Issues Ledger
aliases:
  - References Issues
tags:
  - references
  - issues
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Issues Ledger

| Severity | Affected File | Description | Status |
|---|---|---|---|
| CRITICAL | Domain-wide | Never invent books, courses, papers, URLs, DOI values, or publication dates. Never provide pirated books or papers. Never copy copyrighted content into the vault. | OPEN |
| HIGH | Domain-wide | Mark a resource `ACTIVE` only after checking its URL and metadata. Record the verification date. Unchecked resources stay `UNVERIFIED`. | OPEN |
| HIGH | Domain-wide | Web search returned HTTP 402 during research. Writers must use direct official page fetches where possible and mark claims as unverified when a fetch fails. | OPEN |
| MEDIUM | `Documentation/ISO-Standards-Information.md`, `Documentation/MySQL-Documentation.md` | `iso.org` and all deep ISO links returned HTTP 403. `dev.mysql.com` and `mysql.com` returned HTTP 403. Both notes are `UNVERIFIED`; no edition, version, or URL metadata was invented. Several other documentation URLs redirected and the redirects were recorded. | OPEN |
| MEDIUM | `Documentation/RFC-Index.md` and 16 RFC notes | All 16 RFC info pages were fetched from the RFC Editor on 2026-11-27. Status and obsoletes/updates relationships verified: RFC 9846 obsoletes 8446 and is the current TLS 1.3 specification; RFC 9700 is BCP 240, not a Standards Track RFC; RFC 793 is obsoleted by 9293; RFC 9110 is Internet Standard STD 97. The four Python script guides passed `py_compile` syntax checks but were not executed. | FIXED |
| MEDIUM | `Research-Papers/` | Distinguish peer-reviewed work from preprints. Do not invent DOI values. Prefer open-access versions from official repositories. | OPEN |
| MEDIUM | Domain-wide | Course prices, durations, and access models change often. Record `not verified` when a provider page does not state a value. | OPEN |
| MEDIUM | `Courses/` | 17 of 18 official course URLs fetched successfully on 2026-11-27. `freeCodeCamp` returned no content twice and is `UNVERIFIED`. Prices, lab counts, and certificate rules were recorded only when the fetched page showed them; all others are `not verified`. Verified prices and counts are dated snapshots. | OPEN |
| MEDIUM | `Research-Papers/` | 11 of 12 papers were verified via Crossref DOI records or arXiv API. `Paper-StackGuard.md` has all bibliographic fields `not verified` and status `UNVERIFIED` because Crossref queries and official USENIX URLs failed. No DOI invented. Four script guides are `NOT_TESTED`. | OPEN |
| MEDIUM | `Websites/` | 19 of 20 unique site addresses fetched successfully. ACM (`acm.org`, `dl.acm.org`) returned HTTP 403 and is `UNVERIFIED`. CISA blog URL returned 404 and is `REVIEW_REQUIRED` with the verified advisories URL used instead. IEEE and BleepingComputer root pages failed but section URLs worked. | OPEN |
| MEDIUM | `Books/` | 14 book notes have URLs verified from official publisher or author pages on 2026-11-27; four are marked `OUTDATED`. 19 notes have `UNVERIFIED` bibliographic fields because publisher pages returned HTTP 403/404 or were JavaScript-rendered. No bibliographic metadata was invented. No pirated links or copyrighted text were added. | OPEN |
| MEDIUM | `Cheat-Sheets/Python-Local-Network-Scanner.md` and seven other script guides | All eight cheat-sheet scripts are `NOT_TESTED`. No script or command was executed. Flags and syntax need a lab check. Verified URLs include NIST SP 800-86/101, RFC 3227/1035/4180/9110, Sleuth Kit, Volatility 3, Python hashlib, Wireshark, tcpdump, OWASP Secure Headers, plaso, dnspython, Microsoft Learn, and GNU Bash. RFC Editor timed out, NIST CFReDS returned HTTP 525, one man7 page returned 404. | OPEN |
| MEDIUM | Domain-wide | Mermaid diagrams required render validation where used. Writers rendered several sets with mermaid-cli 12.2.0; all diagrams passed structural grammar checks. Master indexes, course learning guides, and RFC notes were verified. | FIXED |
| MEDIUM | `Documentation/Detect-Duplicate-Links.md`, `Useful-Links/Python-URL-Checker.md`, `Useful-Links/Broken-Link-Report.md`, `Useful-Links/Resource-Metadata-Validator.md` | Four resource-management scripts were written with complete code and `NOT_TESTED` status. Four documentation automation scripts and four research automation scripts also passed `py_compile` syntax checks but were not executed. | OPEN |
| LOW | Domain-wide | A writer overwrote the shared `validate-refs.ps1` with a hardcoded script. A uniquely named generic validator was restored and used for final validation: 280/280 clean. | FIXED |
| LOW | Domain-wide | API rates and service terms limit automated metadata lookup. Do not hardcode API keys. Respect robots.txt and rate limits. | OPEN |

## Notes

- Severity: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`.
- Status values for resources: `ACTIVE`, `MAINTAINED`, `OUTDATED`, `ARCHIVED`, `BROKEN`, `UNVERIFIED`, `REVIEW_REQUIRED`.
- Add new issues as found. Record both the problem and the correction when fixed.
