---
title: National Vulnerability Database (NVD)
module: References and Resources
category: Useful Links
resource_type: vulnerability-database
difficulty: beginner
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - nvd
  - nist
  - cve
  - cvss
  - cpe
  - api
url: https://nvd.nist.gov/
related_modules:
  - 03-Network-Security/
  - 07-Web-Security/
  - 08-Penetration-Testing/
  - 12-Security-Standards-and-Frameworks/
  - 15-References-and-Resources/
---

# National Vulnerability Database (NVD)

> [!info]+ Key idea
>
> The National Vulnerability Database is a NIST operated searchable repository of vulnerability records. It adds scoring, references, and product identifiers to the identifier records published by the CVE Program.

## 1. Purpose and Scope

The National Vulnerability Database, abbreviated NVD, is operated by the National Institute of Standards and Technology, abbreviated NIST. Its official home page appeared as "NVD - Home" during verification. The site is a public service that collects vulnerability information, enriches it, and makes it searchable through a web interface and a REST application programming interface, abbreviated API.

The key idea is enrichment. A CVE record supplies a stable identifier and a description. The NVD takes that record and adds analysis. The added material includes severity scores, weakness classifications, affected product names expressed as Common Platform Enumeration, abbreviated CPE, and links to advisories and patches. A learner who understands this split will not confuse the two sources.

NVD is a secondary source in the sense that it republishes and analyses records created by CVE Numbering Authorities. It is still an authoritative source for the enriched data it produces. For citation purposes, use NVD when quoting a score or a CPE name, and use `[[CVE-Program]]` when discussing how the identifier was assigned.

> [!note]+ Terminology
>
> A vulnerability is a weakness in software or hardware that can be exploited. A weakness is the underlying cause, classified in `[[MITRE-CWE]]`. An exposure is an instance of that weakness in a specific product.

## 2. Record

| Field | Value |
|---|---|
| Name | National Vulnerability Database |
| Official URL | https://nvd.nist.gov/ |
| Organization | National Institute of Standards and Technology, United States Department of Commerce |
| Category | Organizations and Advisories |
| Purpose | Searchable vulnerability records with scoring and product identifiers |
| Main features | Web search, CVE detail pages, CPE search, CWE mappings, CVSS scores, REST APIs |
| Access requirements | Public web access. No account for reading or API use. |
| Free or paid status | Free public service. Observable from the official site. |
| API availability | Confirmed. REST API 2.0 for CVEs with a public JSON endpoint. |
| Practical use cases | Vulnerability research, scoring comparison, lab inventory checks, automation practice |
| Limitations | Enrichment lags publication. Scores are analysis, not proof of exploitability. Rate limits apply to anonymous API use. |
| Related vault modules | `03-Network-Security/`, `07-Web-Security/`, `08-Penetration-Testing/`, `12-Security-Standards-and-Frameworks/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The web search interface is the starting point. The verified page at `https://nvd.nist.gov/vuln/search` accepts a CVE identifier, a keyword, or a product name. A detail page shows the description, the published and modified dates, the severity, the CWE mapping, the CPE configuration, and reference links. This layout teaches the learner to separate facts from analysis.

The scoring material is the second feature. NVD publishes Common Vulnerability Scoring System, abbreviated CVSS, results. The Forum of Incident Response and Security Teams, abbreviated FIRST, owns the standard at `[[FIRST]]`. NVD applies it to real records. A learner can compare a base score with a temporal or environmental view and see why context changes the number.

The third feature is CPE. A Common Platform Enumeration name is a structured identifier for a product and version. It allows an automated tool to match an installed product to a vulnerability record. In a lab, a learner can write a small inventory of installed packages and compare them with a CPE list.

The fourth feature is the API. The documentation index at `https://nvd.nist.gov/developers` returned HTTP 200. The CVE API endpoint was tested with a real identifier. The request to `https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2021-44228` returned HTTP 200 and content type `application/json`. The observed response began with `resultsPerPage`, `startIndex`, `totalResults`, `format` set to `NVD_CVE`, `version` set to `2.0`, and a UTC timestamp. This is a confirmed endpoint, not an assumed one.

```mermaid
flowchart TD
  A["CVE identifier from an alert"] --> B["NVD web search"]
  B --> C["Read description and CWE"]
  C --> D["Read CVSS score and CPE names"]
  D --> E["Optional API lookup for automation"]
  E --> F["Record source and date in a note"]
```

The diagram shows the study path. Start with the human readable page. Move to the API only after the meaning is clear. Always end with a citation.

## 4. Why This Resource Is Useful

NVD turns a bare identifier into a usable record. A student who sees `CVE-2021-44228` in a news article learns from NVD which product is affected, how severe the issue is, and where the original advisories are. That is the difference between recognition and understanding.

The site also teaches data literacy. The published date may differ from the modified date. A score may be recalculated. A CPE range may be revised. The learner sees that security data is maintained, not fixed. That habit transfers to every other reference in this folder.

The API makes the resource useful for automation practice. The script guides in `[[Python-URL-Checker]]` and `[[Resource-Metadata-Validator]]` show how to handle structured output and errors. NVD can be the next step once those basics are understood.

## 5. Practical Use in Authorized Work

1. Take a CVE identifier from a verified CISA alert.
2. Search it in the NVD web interface and read the description.
3. Record the CWE identifier and open `[[MITRE-CWE]]` for the root cause.
4. Record the CVSS base score and vector string.
5. Note the CPE names that identify affected versions.
6. Compare the CPE names with a synthetic inventory from your own lab.
7. Repeat the lookup once through the REST API and save the JSON in a study folder.
8. Write a short conclusion that states which facts came from NVD and which came from the CVE record.

All steps are read only. Do not use the result to target a system. An authorized engagement requires scope, rules of engagement, and written permission. In a lab, the same workflow supports patch prioritisation exercises.

## 6. Access Requirements and Cost

A browser is sufficient for the web interface. The API requires an HTTP client such as `curl`, Python standard library `urllib`, or the `requests` package. No key was required for the endpoint tested. Anonymous API use is rate limited. The published limits should be read on the official developers page before bulk use. This note does not state a number because no specific limit was confirmed during verification.

Automated clients should identify themselves, cache results, and avoid parallel bursts. A learner doing a single record lookup per minute is well within responsible use.

## 7. API Availability

Confirmed. The endpoint family is documented on the NVD developers site. The successful test used a single CVE identifier and returned JSON. Response fields observed include `resultsPerPage`, `startIndex`, `totalResults`, `format`, `version`, `timestamp`, and a `vulnerabilities` array. Each entry contains a `cve` object. Scripts should read field names from the returned document and should handle missing fields gracefully.

> [!warning]+ Verify response shape
>
> The example response was captured on 2026-11-27. Do not hardcode assumptions about nested fields. Print the parsed structure first, then write the parser.

## 8. Limitations and Cautions

NVD enrichment is not instantaneous. A newly published CVE record may appear in the CVE Program before NVD has added a score or CPE configuration. Absence of a score in NVD is not evidence of low risk.

CVSS is a measurement framework, not a prediction of attack. A high score does not mean a vulnerability is exploited. Use `[[CISA]]` and its Known Exploited Vulnerabilities catalog for exploitation evidence. Use `[[FIRST]]` for the scoring specification itself.

The web interface and API may change. Status `MAINTAINED` reflects the checks made on 2026-11-27. Re-check before relying on an endpoint in a script that will run unattended.

## 9. Reliability and Source Type

Official government database with secondary analysis of CVE records. Verification used direct fetches of the home page, the search page, the developers page, and a live API call for a known identifier. All returned HTTP 200. The API response was observed, not fabricated.

## 10. Related Vault Modules and Notes

- `03-Network-Security/` for exposed service context.
- `07-Web-Security/` for application vulnerabilities.
- `08-Penetration-Testing/` for authorized validation.
- `12-Security-Standards-and-Frameworks/` for CVSS and risk context.
- `[[CISA]]` for exploitation evidence.
- `[[CVE-Program]]` for identifier governance.
- `[[MITRE-CWE]]` for root cause classification.
- `[[FIRST]]` for CVSS and EPSS.

## 11. Verification Record

The exact URL `https://nvd.nist.gov/` returned HTTP 200 on 2026-11-27 with title "NVD - Home". The search page, developers page, and one CVE API endpoint also returned HTTP 200. The API content type was `application/json`. Status is `MAINTAINED`.

## Worked Example

A learner reads an alert that mentions a deprecated logging library. The alert gives no identifier. The learner opens the NVD search page and searches the library name. Three records appear. The first has a published date from an earlier year and a moderate score. The second has a recent modified date and a high score. The third is marked as rejected. The learner records all three states instead of choosing one at random.

The next step is to open the second record. The learner writes down the CVE identifier, the description, the published date, the modified date, the CVSS vector, and the CPE names. The CPE names are compared with a synthetic software inventory from the lab. If one installed version falls inside an affected range, the learner marks the lab asset as in scope. That is a study conclusion, not a production finding.

The final note separates three layers. The CVE Program supplied the identifier. NVD supplied the score and product names. The learner supplied the comparison with a lab inventory. Each layer has its own citation. That structure prevents a reader from assuming that NVD made a statement about the lab.

A second exercise uses the API. The learner requests one known identifier and prints only the top level keys. Before writing a parser, the learner confirms the `format` and `version` values from the response. That habit prevents a script from breaking when the response shape changes.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| NVD | Government database with analysis | Scores, CPE names, references | Enrichment can lag publication |
| `[[CVE-Program]]` | Identifier authority | Stable record and assigner data | No severity scoring |
| `[[CISA]]` | Government advisories | Exploitation evidence | Not a full database |
| `[[GitHub-Security-Advisories]]` | Package advisory database | Ecosystem packages | Not host or network products |

The table shows that NVD sits in the middle of a chain. It takes identifiers from one source and adds analysis. It does not replace the advisory or the exploitation signal.

## Common Mistakes and Misconceptions

1. Treating a score as a risk rating. A CVSS base score describes technical severity. Business risk also depends on exposure, asset value, and existing controls.
2. Ignoring the modified date. A record can be revised after publication. A note that records only the published date may quote an old analysis.
3. Assuming a CPE name matches an installed product exactly. Product naming varies. A manual check is needed before making a claim.
4. Hardcoding nested JSON paths. Response structures change. Print and inspect the document before writing a parser.

## Practice Exercises

1. Choose a CVE identifier from a current alert. Record its published date and modified date. Explain why the two may differ.
2. Find one CPE name in a NVD record. Explain which part identifies the vendor, the product, and the version.
3. Compare a NVD score with the same score described in a vendor advisory. Note any difference in wording.
4. Use an HTTP client to request one record through the API. List the top level keys without interpreting them.

## Maintenance Checklist

- Confirm that the developers page still describes the API version in use.
- Re-test one API request before changing a parser.
- Record the retrieval date with any saved JSON.
- Do not quote a rate limit that was not read on the official page.
- Keep citations to NVD for scores and to the CVE Program for identifiers.

## References

- [NVD home page](https://nvd.nist.gov/) — National Institute of Standards and Technology. Accessed 2026-11-27.
- [NVD vulnerability search](https://nvd.nist.gov/vuln/search) — NIST. Accessed 2026-11-27.
- [NVD developers](https://nvd.nist.gov/developers) — NIST. Accessed 2026-11-27.
- [NVD CVE API 2.0 example](https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2021-44228) — NIST. Accessed 2026-11-27.
- [FIRST CVSS](https://www.first.org/cvss/) — Forum of Incident Response and Security Teams. Accessed 2026-11-27.
