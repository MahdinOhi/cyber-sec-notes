---
title: Identity and Access Management — Issues Ledger
aliases:
  - IAM Issues
tags:
  - identity-and-access-management
  - issues
type: index
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Issues Ledger

| Severity | Affected File | Description | Status |
|---|---|---|---|
| CRITICAL | Domain-wide | Never store plaintext passwords, tokens, MFA secrets, or recovery codes in notes or scripts. Use synthetic identities and authorized lab systems only. | OPEN |
| HIGH | Domain-wide | No code was executed on live identity systems. All output is illustrative and code validation is `NOT_TESTED` unless a writer reports a controlled test. | OPEN |
| HIGH | `OAuth2/`, `OpenID-Connect/` | RFC 9700 (January 2025) deprecates the implicit grant and forbids the Resource Owner Password Credentials grant. Writers must present these as legacy and not as current recommendations. | FIXED |
| MEDIUM | `MFA/`, `Authentication/` | WebAuthn Level 3 became a W3C Recommendation on 25 August 2026. Do not describe Level 2 as the current Recommendation. | FIXED |
| MEDIUM | `Active-Directory/` | AD attack notes must stay within isolated lab domains and include detection, mitigation, and incident response. Do not test production domains. | OPEN |
| MEDIUM | `Integration/` | Distinguish protocols, architectures, products, models, and security disciplines. Do not present a product as a standard or a model as a protocol. | OPEN |
| LOW | Domain-wide | Reference URLs are curated from official sources. Some may be version-sensitive or require registration. | OPEN |
| MEDIUM | `IAM-Fundamentals/` | 38 of 39 notes are 877–2,157 words, below the 3,500–5,500 target. Only `01-Digital-Identity.md` reaches the target. Content is structurally complete with the required diagrams, code, and references. Expand in a later editorial pass if the floor is enforced. | DEFERRED |
| MEDIUM | `Authorization/` | 35 notes are 1,415–3,318 words, below the 3,500–5,500 target. Labs are 2,173–2,388 words. Topics, code, diagrams, and references are complete. Expand in a later editorial pass. | DEFERRED |
| MEDIUM | Domain-wide | Mermaid diagrams required rendering validation. All 517 diagrams rendered successfully with mermaid-cli 12.2.0. | FIXED |
| MEDIUM | `Integration/`, `SSO/`, `SAML/` | Final validation found and fixed three issues: a wrongly pathed SSO lab wiki link in three files, markdown bold in two SAML notes, and a state diagram with label-first transitions in `Integration/01-IAM-and-Authentication.md`. | FIXED |
| MEDIUM | `SSO/30-Excessive-Trust.md` | 3,485 words, about 15 words under the 3,500 target. Content is complete. | DEFERRED |
| LOW | `RBAC-ABAC/` | NIST SP 800-162 is noted as withdrawn in August 2019 and must not be presented as current guidance. XACML 3.0 namespace and date were verified directly. | FIXED |
| LOW | `Integration/` | ISO edition numbers (27001:2022, 27002:2022, 27005:2022, 27000:2018) and RFC 8693 were not fetched from primary sources. Spot-check before citation. | OPEN |
| MEDIUM | `IAM-Fundamentals/36-Continuous-and-Context-Aware-Access.md` | "Continuous Access Evaluation Profile" is explicitly flagged as a draft needing status verification. Do not present it as a final specification. | OPEN |
| LOW | Domain-wide | Cross-domain references use path text to avoid broken links. Do not convert them to wiki links without verifying the target. | FIXED |

## Notes

- Severity: `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`.
- Status: `OPEN`, `FIXED`, `FALSE_POSITIVE`, `DEFERRED`.
- Validation labels in `PROGRESS.md`: `PASSED`, `FAILED`, `NOT_TESTED`, `NOT_APPLICABLE`.
- Add new issues as found. Record both the problem and the correction when fixed.
