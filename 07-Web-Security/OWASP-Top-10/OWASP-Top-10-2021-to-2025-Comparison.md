---
title: OWASP Top 10 2021 to 2025 Comparison
aliases:
  - OWASP Top 10 Changes
  - 2021 vs 2025 Top 10
tags:
  - web-security
  - owasp
  - risk-framework
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# OWASP Top 10 2021 to 2025 Comparison

This note maps the 2021 OWASP Top 10 to the 2025 release. It explains every rename, every move, the new category, and the consolidation of Server-Side Request Forgery (SSRF). Use it when an older article, a training course, or a client report uses 2021 names. The facts here are verified against the official OWASP 2025 introduction. The current edition is [[OWASP-Top-10-2025-Overview]].

> [!info]+ Key idea
>
> The 2025 edition keeps eight of the ten 2021 themes in some form, renames two, expands one into a broader supply chain category, folds SSRF into A01, and adds a new category for mishandled exceptional conditions. Always state which edition you are using when you report a finding.

## Fundamentals

### Why a comparison note is necessary

The OWASP Top 10 is revised every few years. Many tutorials, checklists, and scanner reports still use 2021 labels. A tester may read "A10:2021 SSRF" in an old report while a developer reads "A01:2025" in a new policy. Without a mapping, the same issue looks like two different problems. This note resolves that confusion.

Three kinds of change occurred between editions:

1. Rank changes, where a category kept its name but moved position.
2. Name changes, where the scope stayed similar but the label became more precise.
3. Structural changes, where categories merged, expanded, or appeared for the first time.

Understanding the type of change tells you how to translate a finding. A rank change only changes the number. A name change may change emphasis. A structural change may require rethinking where a weakness belongs.

### The two editions side by side

The table below is the authoritative mapping. Each 2021 category points to its 2025 destination.

| 2021 category | 2025 destination | Type of change |
|---|---|---|
| A01 Broken Access Control | A01 Broken Access Control | Same rank; SSRF added |
| A02 Cryptographic Failures | A04 Cryptographic Failures | Moved down two places |
| A03 Injection | A05 Injection | Moved down two places |
| A04 Insecure Design | A06 Insecure Design | Moved down two places |
| A05 Security Misconfiguration | A02 Security Misconfiguration | Moved up three places |
| A06 Vulnerable and Outdated Components | A03 Software Supply Chain Failures | Expanded and renamed |
| A07 Identification and Authentication Failures | A07 Authentication Failures | Renamed; same rank |
| A08 Software and Data Integrity Failures | A08 Software or Data Integrity Failures | Small name change; same rank |
| A09 Security Logging and Monitoring Failures | A09 Security Logging and Alerting Failures | Renamed; same rank |
| A10 Server-Side Request Forgery (SSRF) | A01 Broken Access Control | Consolidated; no standalone category |
| No 2021 category | A10 Mishandling of Exceptional Conditions | New in 2025 |

> [!important]+ Verified fact
>
> OWASP describes the 2025 release as having two new categories and one consolidation. A03:2025 Software Supply Chain Failures is an expansion of A06:2021 and is presented as a new, broader category. A10:2025 Mishandling of Exceptional Conditions is entirely new. The consolidation is SSRF into A01:2025.

## Technical internals

### What OWASP actually changed, in detail

The official introduction gives a category-by-category explanation. The points below reflect that source.

A01:2025 Broken Access Control maintains position one. It holds 40 CWEs, the cap used in this edition, and appears in about 3.73 percent of tested applications. The dashed line in OWASP's mapping figure shows SSRF rolling into this category. This makes sense at root-cause level: an SSRF attack often causes the server to access a resource it should not reach, which is an authorization failure.

A02:2025 Security Misconfiguration moved from fifth to second. OWASP reports 16 CWEs and about 3.00 percent prevalence. The reason is that more application behavior now comes from configuration, such as infrastructure as code, feature flags, and cloud settings. A single wrong setting can expose many systems.

A03:2025 Software Supply Chain Failures expands A06:2021 Vulnerable and Outdated Components. The new scope covers compromises across the full ecosystem: software dependencies, build systems, and distribution infrastructure. It has only five CWEs and low measured occurrence, which OWASP attributes to testing difficulty. Yet it received the highest average exploit and impact scores from CVEs and was overwhelmingly favored in the community survey.

A04:2025 Cryptographic Failures fell from second to fourth. It holds 32 CWEs and about 3.80 percent prevalence. The name itself did not change from 2021; only the rank did. The older 2017 name was Sensitive Data Exposure, which described a symptom rather than a cause.

A05:2025 Injection fell from third to fifth but remains heavily tested, with 38 CWEs and the greatest number of associated CVEs. OWASP notes that the category spans high-frequency, low-impact issues such as XSS and low-frequency, high-impact issues such as SQL injection. XSS was folded into Injection in 2021 and remains there in 2025. The detailed mechanics are covered in [[A05-2025-Injection]].

A06:2025 Insecure Design fell from fourth to sixth as Misconfiguration and Supply Chain Failures overtook it. OWASP notes measurable industry improvement in threat modeling and secure design since the category was introduced in 2021.

A07:2025 Authentication Failures stays at seventh. The 2021 name was Identification and Authentication Failures. OWASP shortened it to reflect the 36 CWEs more accurately. Standardized authentication frameworks appear to be reducing occurrences.

A08:2025 Software or Data Integrity Failures stays at eighth. The 2021 name used "and" instead of "or". The category covers failures to verify the integrity of software, code, and data artifacts at a level below the broader supply chain category. See [[A08-2025-Software-or-Data-Integrity-Failures]].

A09:2025 Security Logging and Alerting Failures stays at ninth. The 2021 name was Security Logging and Monitoring Failures. OWASP changed "Monitoring" to "Alerting" to emphasize that logs must trigger action. Great logging with no alerting is of little value during an incident.

A10:2025 Mishandling of Exceptional Conditions is new. It contains 24 CWEs about improper error handling, logical errors, failing open, and other abnormal conditions. It was promoted from the community survey. The category is explained in [[A10-2025-Mishandling-of-Exceptional-Conditions]].

### Why the ranks moved

Rank reflects prevalence in contributed data plus survey promotion, not a simple count of bugs. Security Misconfiguration rose because configuration now drives more behavior. Cryptographic Failures and Injection fell relative to newer priorities, not because they became harmless. Insecure Design fell partly because teams improved. A03 rose because the community flagged supply chain risk that automated testing undercounts.

The diagram below shows the three structural changes visually.

```mermaid
flowchart LR
  A6["A06:2021 Vulnerable and Outdated Components"] --> A3["A03:2025 Software Supply Chain Failures"]
  A10["A10:2021 SSRF"] --> A1["A01:2025 Broken Access Control"]
  NEW["No 2021 category"] --> A10new["A10:2025 Mishandling of Exceptional Conditions"]
  A7["A07:2021 Identification and Authentication Failures"] --> A7new["A07:2025 Authentication Failures"]
  A9["A09:2021 Security Logging and Monitoring Failures"] --> A9new["A09:2025 Security Logging and Alerting Failures"]
```

Read the diagram as a translation table. Arrows on the left show expansion and consolidation. Arrows on the right show renames. The top arrow shows an entirely new destination with no 2021 ancestor.

### Prevalence data comparison

OWASP reported per-category prevalence for several 2025 categories. The table below collects the verified figures. A dash means the introduction did not state a figure in the section used for this note.

| 2025 category | Prevalence in contributed data | CWEs |
|---|---:|---:|
| A01 Broken Access Control | 3.73 percent | 40 |
| A02 Security Misconfiguration | 3.00 percent | 16 |
| A03 Software Supply Chain Failures | Low, hard to test | 5 |
| A04 Cryptographic Failures | 3.80 percent | 32 |
| A05 Injection | Not stated in summary | 38 |
| A09 Security Logging and Alerting Failures | Underrepresented | 5 |
| A10 Mishandling of Exceptional Conditions | Survey-driven | 24 |

Do not compare these numbers to 2021 percentages without reading both methodologies. OWASP changed how it collected data, moving from roughly 400 CWEs in 2021 to 589 in 2025. It also changed how it requested application counts. The organization states that the ranking is data-informed, not blindly data-driven.

## Security analysis

### How to translate an old finding

When you inherit a 2021 report, follow this procedure.

1. Identify the 2021 category number and name in the old report.
2. Find that row in the mapping table above.
3. Check whether the change was a rank change, a rename, or a structural change.
4. Re-read the technical finding. If it concerns SSRF, map to A01:2025 rather than a separate category.
5. If it concerns an outdated library, decide whether the root cause is a known vulnerable component or a broader build and distribution compromise. Both belong to A03:2025.
6. Rewrite the report with the phrase "OWASP Top 10 2025" and the new category name.
7. Keep the original 2021 label in a note field for audit history.

This procedure prevents the most common error: reporting SSRF as A10:2025, which does not exist. A10:2025 is Mishandling of Exceptional Conditions.

### Risks of getting the mapping wrong

Incorrect mapping has practical costs. A developer may apply the wrong control. A dashboard may show a trend that is really a category rename. A client may question a finding because the label does not match their policy. In legal or contractual settings, a mislabeled category can weaken a report.

> [!warning]+ Common mistake
>
> Do not write "A10:2025 SSRF". In 2025, SSRF is inside A01 Broken Access Control. The number A10 now refers to Mishandling of Exceptional Conditions. Also avoid "A07:2025 Identification and Authentication Failures" and "A09:2025 Security Logging and Monitoring Failures", because both names changed.

### Overlap still exists

OWASP openly states that ten categories cannot fully separate root causes from symptoms. Injection includes both XSS and SQL injection. Broken Access Control now includes SSRF. Software Supply Chain Failures and Software or Data Integrity Failures sit at different levels but can touch the same incident. Map to the most specific root cause you can defend, and record the secondary category if useful.

## Practical implementation

### A translation table in Python

The script below converts 2021 labels to 2025 labels for a local report exercise. It uses only the standard library. Use it with dummy findings.

```python
# Illustrative 2021 to 2025 category translator for a lab report.
MAPPING_2021_TO_2025 = {
    "A01": "A01:2025 Broken Access Control (now includes SSRF)",
    "A02": "A04:2025 Cryptographic Failures",
    "A03": "A05:2025 Injection",
    "A04": "A06:2025 Insecure Design",
    "A05": "A02:2025 Security Misconfiguration",
    "A06": "A03:2025 Software Supply Chain Failures",
    "A07": "A07:2025 Authentication Failures",
    "A08": "A08:2025 Software or Data Integrity Failures",
    "A09": "A09:2025 Security Logging and Alerting Failures",
    "A10": "A01:2025 Broken Access Control (SSRF consolidated)",
}

def translate(code: str) -> str:
    return MAPPING_2021_TO_2025.get(code.upper(), "Unknown 2021 label")

for old in ["A05", "A10", "A07"]:
    print(old, "->", translate(old))
```

Purpose and dependencies: the dictionary encodes the verified mapping. The `translate` function accepts a 2021 label such as `A10` and returns the 2025 destination. Python 3.11 or newer is sufficient. Expected output is three translation lines. Security implication: the A10 row shows the SSRF consolidation explicitly, which guards against the most common mistake. A common error is treating `A10` as still valid in 2025. Verify by running the script and confirming that `A10` returns an A01 string.

### Reporting format example

A clear finding entry uses both editions during transition. The text below is illustrative, not captured evidence.

```text
Finding: Invoice identifier can be changed to read another tenant's record.
CWE: CWE-639 Authorization Bypass Through User-Controlled Key
OWASP Top 10 2025: A01 Broken Access Control
Legacy label: A01:2021 Broken Access Control (unchanged)
Note: No SSRF involved; do not confuse with the former A10:2021 category.
```

Explain the format: the CWE gives technical precision, the 2025 category gives current context, and the legacy label preserves history. The note field prevents a reader from assuming SSRF. Keep evidence separate from interpretation and label all sample output as illustrative.

## Advanced topics

### Using both editions in a mature program

Large organizations often run multi-year remediation programs. Their dashboards may use 2021 labels for historical comparison. The clean approach is to keep a stable internal identifier for each finding and store both edition labels as metadata. When the dashboard updates, trends remain comparable because the internal identifier never changes.

Map controls, not just bugs. A control such as "authorize every object access against the session owner" addresses A01:2025 and, historically, A04:2017 and A01:2021. Tracking controls rather than categories reduces churn. This is one reason OWASP provides ASVS and SAMM alongside the Top 10.

### Supply chain as a program problem

A03:2025 is broader than a dependency scanner. Mature programs maintain a software bill of materials, verify signatures, pin and hash dependencies, isolate builds, and track provenance. They also monitor the distribution path, because a compromised package registry or update server can poison many consumers at once. Testing is hard, which is why the category has few CWEs but high impact scores. Treat a low scan count as a gap in testing, not as proof of safety.

### Exceptional conditions as a design concern

A10:2025 rewards secure design thinking. Failing open means that an error leaves a system more permissive than before. Examples include granting access when an authorization service times out, skipping validation when a parser throws, or exposing a stack trace that reveals internal paths. Prevent these by defaulting to deny, bounding error paths, testing abnormal inputs, and keeping error responses generic. Connect this work to [[A06-2025-Insecure-Design]] and [[A09-2025-Security-Logging-and-Alerting-Failures]].

### Keeping current

OWASP publishes corrections through its GitHub repository. Recheck edition names when you write a report months after reading a note. The introduction is the authoritative source for what changed and why. Cite it directly in your reports rather than repeating a secondary summary.

## Summary

The 2025 edition preserves most 2021 themes, renames A07 and A09, expands A06 into A03 Software Supply Chain Failures, folds SSRF into A01, adds A10 Mishandling of Exceptional Conditions, and changes several ranks. The biggest practical traps are calling SSRF "A10:2025" and using the old A07 or A09 names. Map to the root cause, state the edition, and keep historical labels as metadata.


## Review questions with worked answers

Question one. Where did A10:2021 SSRF go? Into A01:2025 Broken Access Control. The official introduction shows it with a dashed line in the mapping figure.

Question two. What is the new 2025 category? A10 Mishandling of Exceptional Conditions. It has no 2021 ancestor and contains 24 CWEs.

Question three. Which two categories were renamed? A07 changed from Identification and Authentication Failures to Authentication Failures. A09 changed from Security Logging and Monitoring Failures to Security Logging and Alerting Failures.

Question four. Which category expanded? A06:2021 Vulnerable and Outdated Components became A03:2025 Software Supply Chain Failures with a broader scope that includes build systems and distribution.

Question five. Which category moved from fifth to second? Security Misconfiguration.

Question six. Did Cryptographic Failures keep its name? Yes. It moved from second to fourth. The older 2017 name was Sensitive Data Exposure.

## Extended scenario: translating an old report

A client provides a 2021 report with five findings. The first is A10 SSRF on an image fetch feature. Translate it to A01:2025 Broken Access Control and keep the old label as history. The second is A06 outdated libraries. Determine whether the root cause is a known vulnerable version or a broader build compromise. Both map to A03:2025, but the evidence may differ. The third is A07 authentication. Use the new short name. The fourth is A09 logging. Use Alerting instead of Monitoring. The fifth is A05 misconfiguration. It becomes A02:2025.

Write a short mapping table in the new report so the client can follow the translation. State that the names come from the official OWASP introduction. Do not silently change the category without explanation.

## Extended scenario: dashboards and trends

A dashboard uses 2021 labels for three years of findings. To adopt 2025 labels, keep a stable internal identifier per finding and store both edition labels as metadata. When the dashboard changes, trends remain comparable because the internal identifier never changes. A chart that joins on category name alone will show artificial jumps where a rename occurred.

Pay particular attention to SSRF. A series that disappears from A10 and reappears in A01 is not a real change in risk. The same is true for misconfiguration moving from A05 to A02. Explain these mappings in a note beside the chart.

## Extended scenario: teaching the difference between new and expanded

A10:2025 is genuinely new: it groups CWEs that had no dedicated Top 10 home. A03:2025 is an expansion of an existing category with a new name and broader scope. OWASP describes the release as having two new categories and one consolidation. Treat A03 as one of the new, broader categories and A10 as the entirely new one. The consolidation is SSRF into A01.

When a learner asks why A03 has few CWEs but high impact, explain the testing gap. Automated scanners find vulnerable component versions but rarely detect a compromised build runner or a tampered update. The community survey promoted the category because practitioners see it in real work.

## Final notes

Keep the mapping table close at hand when reading older material. The biggest traps are calling SSRF A10:2025 and using the old A07 or A09 names. State the edition in every report, preserve historical labels as metadata, and cite the official introduction for the verified names.

## References

- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Home](https://owasp.org/Top10/2025/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2021 A10 Server-Side Request Forgery](https://owasp.org/Top10/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/) — OWASP. 2021. Accessed 2026-11-26.
- [OWASP Top 10:2021 A06 Vulnerable and Outdated Components](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/) — OWASP. 2021. Accessed 2026-11-26.
- [OWASP Top 10:2021 A07 Identification and Authentication Failures](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/) — OWASP. 2021. Accessed 2026-11-26.
- [OWASP Top 10:2021 A09 Security Logging and Monitoring Failures](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/) — OWASP. 2021. Accessed 2026-11-26.
- [OWASP Top 10 GitHub Repository](https://github.com/OWASP/Top10) — OWASP. Accessed 2026-11-26.
- [MITRE CWE](https://cwe.mitre.org/) — MITRE. Accessed 2026-11-26.
