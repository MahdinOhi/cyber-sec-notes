---
title: Cybersecurity and Infrastructure Security Agency (CISA)
module: References and Resources
category: Useful Links
resource_type: organization-and-advisory
difficulty: beginner
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - cisa
  - advisories
  - kev
  - incident-response
  - critical-infrastructure
url: https://www.cisa.gov/
related_modules:
  - 03-Network-Security/
  - 08-Penetration-Testing/
  - 09-Digital-Forensics/
  - 12-Security-Standards-and-Frameworks/
  - 15-References-and-Resources/
---

# Cybersecurity and Infrastructure Security Agency (CISA)

> [!info]+ Key idea
>
> CISA is the United States federal agency that publishes cybersecurity alerts, industrial control system advisories, and the Known Exploited Vulnerabilities catalog. It is a primary source for checking whether a vulnerability is being exploited in the wild.

## 1. Purpose and Scope

The Cybersecurity and Infrastructure Security Agency, abbreviated CISA, is an agency of the United States Department of Homeland Security. Its official site states that it works to defend critical infrastructure and to improve cybersecurity across government and private organizations. For a learner, CISA matters because it converts threat reporting into short, actionable documents. A CISA alert tells a defender what happened, which products are affected, and what action to take.

The agency covers a wide remit. The verified home page lists topics such as cybersecurity best practices, cyber threats and response, critical infrastructure security and resilience, election security, industrial control systems, supply chain security, risk management, and partnerships. The same page lists resources and tools, services, programs, training, news, directives, and alerts. This breadth is useful because a single topic often touches several domains. A vulnerability in an industrial controller, for example, connects network security, operating system security, and incident response.

CISA is a primary source. Its advisories are written by the agency, often with partner organizations such as the Federal Bureau of Investigation or international counterparts. That makes them more reliable than a blog summary. A learner should still read the date and the product list carefully, because an advisory describes a specific moment in time.

> [!note]+ Source type
>
> CISA material is official government publication. It is not peer reviewed research. Alerts are operational guidance and may be updated as new facts arrive.

## 2. Record

| Field | Value |
|---|---|
| Name | Cybersecurity and Infrastructure Security Agency |
| Official URL | https://www.cisa.gov/ |
| Organization | United States Department of Homeland Security |
| Category | Organizations and Advisories |
| Purpose | Publish cybersecurity alerts, advisories, guidance, and exploited vulnerability data |
| Main features | Alerts and advisories, Known Exploited Vulnerabilities catalog, ICS advisories, directives, training, free tools |
| Access requirements | Public website. No account for reading. Some services require registration. |
| Free or paid status | Public information is free. This was observed on the official site, which describes no-cost cyber services. |
| API availability | The Known Exploited Vulnerabilities catalog is published as a JSON feed. No general advisory API was verified. |
| Practical use cases | Vulnerability triage, threat awareness, incident response planning, critical infrastructure study |
| Limitations | United States government focus. Alerts are not a full vulnerability database. No guaranteed machine readable feed for every page. |
| Related vault modules | `03-Network-Security/`, `08-Penetration-Testing/`, `09-Digital-Forensics/`, `12-Security-Standards-and-Frameworks/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The first feature is the alert and advisory stream. The home page displayed a Latest Operational Information section on the verification date. It contained an alert adding ten vulnerabilities to the Known Exploited Vulnerabilities catalog, several Industrial Control Systems advisories with identifiers such as ICSA-26-328-02, and an alert adding three more exploited vulnerabilities. This is operational information. It is written for defenders who must act quickly.

The second feature is the Known Exploited Vulnerabilities catalog, often shortened to KEV. The catalog lists vulnerabilities for which CISA has evidence of active exploitation. The distinction matters. A vulnerability may have a high severity score and still never appear in the catalog. Another vulnerability may have a moderate score but be used in real attacks. The KEV catalog captures the second case. Its dedicated page was checked at `https://www.cisa.gov/known-exploited-vulnerabilities-catalog` and returned HTTP 200.

The third feature is the machine readable feed. The JSON document at `https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json` returned HTTP 200 with content type `application/json` on the verification date. A learner can parse this feed with Python and compare its contents with a vulnerability list from `[[NIST-NVD]]`. A CSV feed path was tested and returned HTTP 404, so this note does not claim a CSV endpoint.

The fourth feature is guidance and training. The home page lists Secure by Design material, ransomware resources, cyber guidance for small businesses, and a services catalog. These are useful for structured study because they translate broad policy into checklists.

```mermaid
flowchart TD
  A["Read a CISA alert"] --> B["Extract affected product and version"]
  B --> C["Find the CVE identifier"]
  C --> D["Check NVD for scoring detail"]
  D --> E["Check KEV for active exploitation"]
  E --> F["Write a lab note with sources"]
```

The diagram shows a practical reading order. The alert gives context. The National Vulnerability Database gives scoring detail. The KEV catalog adds exploitation evidence. The final step keeps the learner honest about where each fact came from.

## 4. Why This Resource Is Useful

A student can read about vulnerability scoring in `12-Security-Standards-and-Frameworks/`. That theory becomes clear only when real records are compared. CISA provides the real operational layer. The KEV catalog answers the question that scoring alone cannot answer: is this being used now?

The second reason is timeliness. The home page showed news items dated November 2026 and operational information dated November 24 and 25, 2026. A resource that is updated this frequently is suitable for current awareness. The learner can subscribe to updates and build a weekly reading habit.

The third reason is trust. Because CISA is an official agency, its documents can be cited in a lab report with confidence. The reader should still separate three layers: the observed fact, the agency assessment, and the reader's own conclusion.

## 5. Practical Use in Authorized Work

1. Open the CISA home page and read the latest operational information.
2. Select one alert that mentions a product present in your isolated lab.
3. Record the affected product, version, and CVE identifier in a study note.
4. Open `[[NIST-NVD]]` and search the identifier for the formal description and scoring.
5. Open the KEV catalog page and search the identifier to see whether exploitation is recorded.
6. If exploitation is recorded, read the required action and note the due date stated by CISA.
7. Write a short mitigation plan for the lab system only. Do not apply it to systems you do not own.
8. Add the note to `08-Penetration-Testing/` or `03-Network-Security/` with a link back to this resource.

This workflow is deliberately read only. It teaches triage without touching a real target. In an authorized engagement, the same steps support scoping and remediation planning. Written permission and a defined test boundary are required before any active step.

## 6. Access Requirements and Cost

Reading alerts, advisories, the catalog, and guidance requires a browser and an internet connection. No account is needed for the pages checked. Some CISA programs and services require registration or participation agreements. The site describes free resources and no-cost cyber services. Paid training is not part of the public pages checked for this note.

The JSON feed is publicly retrievable. The check used a normal browser user agent and a direct GET request. Automated clients should use a low request rate and should not poll the feed repeatedly. A daily read is sufficient for learning.

## 7. API Availability

No general public advisory API was verified. The JSON KEV feed is the confirmed machine readable endpoint. It returns a structured document with a catalog version, date released, count, and a list of vulnerability entries. Fields commonly used in study work include the CVE identifier, vendor, product, date added, due date, and required action. Field names should be read from the feed itself rather than assumed.

> [!warning]+ Do not invent fields
>
> Always inspect the live JSON before writing a parser. A feed schema can change. If a field is missing, record that in the note instead of guessing a replacement.

## 8. Limitations and Cautions

CISA is a United States government agency. Its directives apply to federal entities, not to private learners. A due date in the KEV catalog is an instruction for covered organizations. It is a useful signal for everyone else, but it is not a universal deadline.

The KEV catalog is evidence of known exploitation. Absence from the catalog does not mean a vulnerability is harmless. Many vulnerabilities are exploited privately or in narrow campaigns and never appear. The catalog also does not replace a full vulnerability database. Use `[[NIST-NVD]]` for breadth and CISA for confirmed exploitation.

Advisories can be updated. The page checked on 2026-11-27 showed a mix of alerts and ICS advisories. A later reader may see different items. That is expected. Cite the specific advisory identifier and date, not just the home page.

## 9. Reliability and Source Type

Primary source. Official government publisher. The agency operates the site and issues the documents. The verification used direct fetches of the home page, the catalog page, the advisories page, the resources page, and the JSON feed. All returned HTTP 200. One tested CSV path returned HTTP 404 and is therefore not documented as available.

## 10. Related Vault Modules and Notes

- `03-Network-Security/` for perimeter and monitoring context.
- `08-Penetration-Testing/` for authorized vulnerability validation.
- `09-Digital-Forensics/` for incident artifacts.
- `12-Security-Standards-and-Frameworks/` for scoring and compliance context.
- `[[NIST-NVD]]` for full vulnerability records.
- `[[CVE-Program]]` for identifier governance.
- `[[FIRST]]` for CVSS and EPSS background.

## 11. Verification Record

The exact URL `https://www.cisa.gov/` returned HTTP 200 on 2026-11-27. The title reported by the fetch was "Home Page | CISA". The page showed current news and operational information. The catalog page and JSON feed also returned HTTP 200. The status is `MAINTAINED` because the site showed recent dated updates on the verification date.

## Worked Example

Imagine a learner who sees an alert about a vulnerable remote access product. The alert names a vendor and a version range but gives no CVE identifier. The learner opens CISA and reads the Latest Operational Information section. The alert mentions affected products and a remediation action. The next step is to search the product name in the NVD interface. That search produces one or more CVE identifiers. The learner then checks each identifier in the KEV catalog. If an identifier appears there, the learner records the date added and the required action.

The final study note should contain four things. First, the CISA alert title and date. Second, the CVE identifier from NVD. Third, the KEV status with the date checked. Fourth, a sentence explaining what the learner cannot conclude. CISA does not prove that a specific lab host is vulnerable. NVD does not prove that exploitation is happening. Each source answers one part of the question.

A second example uses the JSON feed. A learner downloads the feed once, saves it with the retrieval date, and parses the list of catalog entries. The learner counts entries added in a chosen month. That is a safe data exercise. It teaches JSON structure and date handling without touching a target. The result belongs in a note that cites the feed URL and the retrieval time.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| CISA | Government advisory and exploitation catalog | Current operational guidance | United States scope |
| `[[NIST-NVD]]` | National vulnerability database | Scores and product names | No exploitation evidence |
| `[[CVE-Program]]` | Identifier authority | Stable naming | No scoring |
| `[[FIRST]]` | Standards body | CVSS and EPSS definitions | No specific incidents |

The table shows why all four resources belong in the same study workflow. A learner who uses only one of them will form a narrow view. CISA adds the operational layer. NVD adds structured scoring. The CVE Program adds naming. FIRST explains the meaning of the scores.

## Common Mistakes and Misconceptions

1. Reading a due date as a universal deadline. CISA directives bind covered entities. A personal learner can use the date as a signal but not as a legal obligation.
2. Equating absence from the KEV catalog with safety. Many vulnerabilities are exploited without appearing in the catalog. Absence means no evidence was recorded, not that no attack occurred.
3. Copying an advisory summary without the identifier. A note without an exact identifier cannot be verified later. Always record the CVE or advisory number.
4. Treating a JSON feed as a permanent schema. The feed can change. A parser should read field names from the document and fail clearly when a field is missing.

## Practice Exercises

1. Open the CISA home page and choose one current alert. Write a five line summary that includes the affected product, the identifier, and the action.
2. Download the KEV JSON feed once. List three fields that appear in each entry and explain what each field means in your own words.
3. Compare one KEV entry with the matching NVD record. Write a sentence that states which facts appear in both sources.
4. Explain why a high CVSS score and a KEV listing are different signals. Use no more than four sentences.

## Maintenance Checklist

- Re-check the home page and the catalog page at a regular interval.
- Confirm that the JSON feed still returns `application/json`.
- Record the advisory identifiers that were visible on the check date.
- Do not claim a CSV feed unless a fresh fetch confirms it.
- Update the related module list when a new advisory topic appears.

## References

- [CISA home page](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency. Accessed 2026-11-27.
- [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — CISA. Accessed 2026-11-27.
- [KEV JSON feed](https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json) — CISA. Accessed 2026-11-27.
- [Cybersecurity advisories](https://www.cisa.gov/news-events/cybersecurity-advisories) — CISA. Accessed 2026-11-27.
- [Resources and tools](https://www.cisa.gov/resources-tools/resources) — CISA. Accessed 2026-11-27.
