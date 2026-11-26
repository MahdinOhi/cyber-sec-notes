---
title: Internal Infrastructure Report Template
aliases:
  - Internal Network Assessment Report Template
tags:
  - penetration-testing
  - reporting
  - template
  - internal
type: template
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Internal Infrastructure Report Template

> [!info]+ Key idea
>
> This template structures a report for an assessment performed from inside the network boundary. It records internal reachability, privilege boundaries, and impact that assumes an existing foothold. The reusable text is generic; the example is fictional.

> [!warning]+ Authorization boundary
>
> Use only for internal networks you own or are authorized to assess. The example is fictional. Do not include real internal addresses, credentials, or data. Do not expand access beyond the agreed boundary.

---

## How to use this template

1. Copy the reusable structure into a new report file.
2. State the assumed starting position: what access the tester began with.
3. Record internal segments and hosts from the rules of engagement.
4. Insert one full finding per validated weakness.
5. Separate demonstrated access from potential impact. See `Post-Exploitation/Demonstrating-Access-vs-Impact.md`.
6. Write summaries last and review with [[Quality-Checklist]].

Internal testing context is in [[Internal-vs-External-Penetration-Testing]] in Module 01. Finding structure is in [[Vulnerability-Finding-Template]].

---

## Reusable report structure

```text
[TITLE] Internal Infrastructure Penetration Test Report
Client: [organization]
Engagement: [internal assessment]
Starting position: [unauthenticated internal / standard user / privileged]
Box model: [black / white / gray]
Report version: [draft / final]
Date: [YYYY-MM-DD]

EXECUTIVE SUMMARY
[Plain-language section. State the internal threat assumption, the
highest severity found, the organizational consequence, and top actions.
Name findings by identifier. State what was not tested.]

RESULTS AT A GLANCE
Total confirmed findings: [number]
Critical: [n]  High: [n]  Medium: [n]  Low: [n]
Highest severity: [band and finding ID]

SCOPE AND METHODOLOGY
Authorization: [request reference and approval date]
In-scope internal segments and hosts: [list]
Excluded segments and systems: [list]
Testing window: [dates and agreed constraints]
Starting access: [account type and network position]
Method: [internal host discovery, service enumeration, configuration
review, privilege boundary analysis, controlled validation of impact]
Standards: [NIST SP 800-115 and other standards actually used]
Verification: [how each candidate was reproduced safely]

INTERNAL ASSET AND REACHABILITY INVENTORY
| Asset | Segment | Role | Reachable from | Disposition |
[Keep this compact. Link relevant rows to findings.]

ACCESS AND PRIVILEGE SUMMARY
| Identity before | Action | Identity or access after | Finding ID |
[Use this to show privilege changes without exaggerating impact.]

TESTING LIMITATIONS
1. [Blocked segment, missing account, or control that limited testing.]
2. [Second limitation.]

FINDINGS
[Insert one full finding per validated weakness. State clearly whether
the effect was demonstrated or inferred.]

DEMONSTRATED IMPACT VS POTENTIAL IMPACT
 demonstrated: [what was observed]
 Not performed: [lateral movement or data extraction not performed]
 Potential: [plausible outcome clearly labelled as not demonstrated]

ROOT CAUSE THEMES
[Group findings by shared cause, such as missing network segmentation or
excessive privileges.]

PRIORITIZED REMEDIATION PLAN
| Rank | Finding ID | Severity | Reason | Suggested owner |

APPENDICES
A. Evidence index with identifiers and captions.
B. Tool classes used.
C. References with real sources and access dates.
```

---

## Section guidance

Starting position. An internal test always begins somewhere. State whether the tester was unauthenticated on the internal network, used a standard user account, or had privileged access. This frames every finding.

Reachability inventory. Record which assets were reachable from the starting position. Reachability is not compromise. Mark each row as reviewed or linked to a finding.

Access and privilege summary. A table is useful for showing identity changes. Name the identity before and after. Do not claim more than was demonstrated.

Demonstrated versus potential impact. This is the most important section in an internal report. A tester may demonstrate access to a host without extracting data or moving laterally. State that explicitly. See [[Technical-Impact]].

Findings. Internal findings often involve segmentation, management interfaces, excessive permissions, and credential exposure. Name the exact host and control. Scores must have vectors and labels. See [[CVSS-Scoring-in-Reports]].

Limitations. Internal tests are often limited by credentials, network access, or time. Record the consequence of each gap. See [[Testing-Limitations]].

Remediation. Recommend segmentation, least privilege, removal of default credentials, and monitoring. Verify each recommendation with a check that the client can repeat. See [[Remediation-in-Reports]].

---

## Fictional example — not a real report

The following excerpt shows the intended style. All values are fictional.

```text
TITLE: Internal Infrastructure Penetration Test Report - Northwind Lab
Client: Northwind Labs (fictional)
Starting position: standard lab user on the internal lab network
Box model: gray
Report version: final 1.0
Date: 2026-11-14

EXECUTIVE SUMMARY
Northwind Labs commissioned an internal assessment of its lab network.
The tester began as a standard lab user. The assessment confirmed four
findings, with one rated High. The High finding allowed the standard
user to reach an administrative function on a lab host. This indicates
a segmentation gap that could let an ordinary account reach sensitive
management capabilities. The first action is to restrict the management
interface to an approved management network. Production systems were
not in scope.

RESULTS AT A GLANCE
Total confirmed findings: 4
Critical: 0  High: 1  Medium: 2  Low: 1
Highest severity: High, PT-2026-001

SCOPE AND METHODOLOGY
Authorization: request NL-2026-16, approved 2026-11-01.
In scope: LAB-NET-01 segments A and B; hosts LAB-WEB-01, LAB-LINUX-01,
LAB-DB-01.
Excluded: production network, finance systems, and all third-party
services.
Testing window: 2026-11-09 to 2026-11-13.
Starting access: one standard lab user account on segment A.
Method: internal host discovery, service enumeration, configuration
review, privilege boundary analysis, and controlled validation. No
lateral movement beyond the agreed hosts was performed.
Standards: NIST SP 800-115.
Verification: each candidate was reproduced with captured evidence.

INTERNAL ASSET AND REACHABILITY INVENTORY (excerpt)
| Asset | Segment | Role | Reachable from | Disposition |
|-------|---------|------|----------------|-------------|
| LAB-WEB-01 | A | web service | segment A | PT-2026-002 |
| LAB-LINUX-01 | A | utility host | segment A | PT-2026-001 |
| LAB-DB-01 | B | database host | segment A | Reviewed; no issue |

ACCESS AND PRIVILEGE SUMMARY
| Identity before | Action | After | Finding |
|-----------------|--------|-------|---------|
| standard lab user | reached management function on LAB-LINUX-01 | admin function reachable | PT-2026-001 |

TESTING LIMITATIONS
1. No account on segment B was provided. Consequence: host-level
   testing on LAB-DB-01 was limited to network reachability.
2. Production was excluded. Consequence: no conclusion about production
   segmentation is offered.

FINDINGS
[PT-2026-001: administrative function reachable from user segment.
 PT-2026-002: default configuration on a lab web service.
 PT-2026-003: excessive group permission on a lab host.
 PT-2026-004: verbose service banner.]

DEMONSTRATED IMPACT VS POTENTIAL IMPACT
Demonstrated: the lab user reached the administrative function on
LAB-LINUX-01 and saw its status page.
Not performed: no data extraction, persistence, or movement to hosts
outside the agreed list.
Potential: a real attacker with a standard account could attempt the
same path. This was not demonstrated beyond the lab host.

ROOT CAUSE THEMES
- Missing network segmentation affected PT-2026-001.
- Weak baseline configuration affected PT-2026-002 and PT-2026-003.

PRIORITIZED REMEDIATION PLAN
| Rank | Finding ID | Severity | Reason |
|------|------------|----------|--------|
| 1 | PT-2026-001 | High | Management function reachable from user segment |
| 2 | PT-2026-003 | Medium | Excessive local permission |
| 3 | PT-2026-002 | Medium | Insecure default configuration |
| 4 | PT-2026-004 | Low | Information disclosure only |

APPENDICES
A. Evidence index with captions and controlled storage.
B. Tool classes: network scanner, protocol client, evidence capture.
C. References: NIST SP 800-115, FIRST CVSS v4.0, OWASP WSTG.
   Accessed 2026-11-26.
```

Explain the example in the text: the demonstrated impact section separates what happened from what might happen. The access summary shows the privilege boundary without claiming lateral movement.

---

## Common mistakes

- Treating reachability as compromise.
- Claiming lateral movement that was not performed.
- Omitting the starting position.
- Testing hosts outside the agreed segment.
- Using real internal addresses in training material.
- Ignoring segmentation as a root cause.
- Hiding limitations about missing accounts.

---

## Customizing this template

Internal assessments vary with the starting position. An unauthenticated tester on the internal network sees different exposure than a standard user with credentials. State the starting position at the top of the report and repeat it in the scope section. Without it, a reader cannot judge why some systems were reachable.

The access and privilege summary is the most important addition in this template. It records the identity before an action and the identity or access after. This shows privilege boundary failures without implying that the tester extracted data. Keep the wording factual. "The standard lab user reached an administrative status page" is accurate. "The tester owned the network" is not.

Reachability is not impact. A host reachable from the tester network is an observation. A host where a weakness was confirmed is a finding. The inventory should mark the difference. A reviewer will check that no finding is based only on a ping or a port response. See [[Technical-Impact]].

## Walkthrough of the fictional excerpt

The fictional report begins with the standard-user starting position. The executive summary describes a segmentation gap that lets an ordinary account reach a management function. It says that production was not in scope. The results table lists one High, two Medium, and one Low finding.

The asset inventory shows three hosts with segment, role, reachable-from, and disposition columns. The access summary shows the identity before and after for the High finding. The limitations state that no segment B account was provided and that production was excluded. The demonstrated-impact section is explicit about what was done and not done: a status page was reached, but no data was extracted and no host outside the agreed list was touched.

The root cause theme names missing segmentation and a weak baseline. The priority table puts the management exposure first. The evidence index uses stable identifiers. A reviewer can see that the report does not claim more than the lab demonstrated. See [[Final-Report-Review]].

## Final reminder

Do not expand access during testing to make a report stronger. Stop at the point where the weakness is demonstrated. Restore any changed state and record the cleanup. Use path text for earlier phase notes such as `Post-Exploitation/Demonstrating-Access-vs-Impact.md` rather than duplicating them. See [[Quality-Checklist]] and [[Responsible-Disclosure]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [MITRE ATT&CK](https://attack.mitre.org/) — MITRE. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-26.
- [Exploit Prediction Scoring System](https://www.first.org/epss/) — FIRST. Accessed 2026-11-26.
