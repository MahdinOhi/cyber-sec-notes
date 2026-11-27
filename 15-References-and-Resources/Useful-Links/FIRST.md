---
title: FIRST (Forum of Incident Response and Security Teams)
module: References and Resources
category: Useful Links
resource_type: standards-organization
difficulty: intermediate
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - first
  - cvss
  - epss
  - tlp
  - incident-response
  - standards
url: https://www.first.org/
related_modules:
  - 08-Penetration-Testing/
  - 12-Security-Standards-and-Frameworks/
  - 13-Security-Research-and-Case-Studies/
  - 15-References-and-Resources/
---

# FIRST (Forum of Incident Response and Security Teams)

> [!info]+ Key idea
>
> FIRST is the global forum of incident response teams. It owns standards that learners meet everywhere: CVSS for severity, EPSS for exploitation likelihood, and TLP for sharing labels.

## 1. Purpose and Scope

The Forum of Incident Response and Security Teams, abbreviated FIRST, is an international organization of computer security incident response teams. The official site states that FIRST brings together teams from government, commercial, and educational organizations. It aims to foster cooperation in incident prevention, stimulate rapid reaction to incidents, and promote information sharing. The site reported more than 800 members at verification time.

For a learner, FIRST matters because several familiar acronyms originate here. The Common Vulnerability Scoring System, abbreviated CVSS, is a standard for describing vulnerability severity. The Exploit Prediction Scoring System, abbreviated EPSS, estimates the likelihood that a vulnerability will be exploited. The Traffic Light Protocol, abbreviated TLP, labels how information may be shared. These three topics appear throughout security work and are owned or stewarded by FIRST special interest groups.

FIRST also publishes service frameworks for Computer Security Incident Response Teams, abbreviated CSIRT, and Product Security Incident Response Teams, abbreviated PSIRT. An Information Exchange Policy framework and a passive DNS exchange specification are also listed. This makes FIRST both a community and a standards publisher.

> [!note]+ Source type
>
> FIRST is a membership organization and standards body. Its specifications are consensus documents. They are not laws and not commercial products.

## 2. Record

| Field | Value |
|---|---|
| Name | Forum of Incident Response and Security Teams |
| Official URL | https://www.first.org/ |
| Organization | Forum of Incident Response and Security Teams, Inc. |
| Category | Organizations and Advisories |
| Purpose | Coordinate incident response teams and publish shared standards |
| Main features | CVSS v4.0 documentation, EPSS data, TLP, CSIRT and PSIRT frameworks, SIGs, training, events |
| Access requirements | Public pages for standards and data. Membership and some resources require application. |
| Free or paid status | Many standards and EPSS data are public. Membership has fees; this note does not quote a price. |
| API availability | EPSS data is published for download. A general FIRST API was not verified. |
| Practical use cases | Severity comparison, exploitation prioritisation, incident response process design |
| Limitations | Membership content is restricted. Standards require careful implementation. EPSS is a probability, not a fact about a single system. |
| Related vault modules | `08-Penetration-Testing/`, `12-Security-Standards-and-Frameworks/`, `13-Security-Research-and-Case-Studies/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The verified home page contained a detailed navigation tree. Under Initiatives, the CVSS Special Interest Group section listed a calculator, specification document, user guide, implementation guide, examples, and a frequently asked questions page for version 4.0, with archives for earlier versions. This is the authoritative place to check the current CVSS definition. `[[NIST-NVD]]` applies CVSS to real records, but FIRST owns the standard.

The EPSS section listed a purpose page, a data page, an explanation of how EPSS works, frequently asked questions, research material, and a Log4Shell use case. The EPSS page was checked separately and returned HTTP 200. The CVSS page was also checked and returned HTTP 200.

The TLP section listed use cases. TLP is a handling scheme, not a secrecy law. It tells a recipient what they may do with shared information. In a lab report, a learner can mark synthetic findings as TLP:CLEAR because they contain no sensitive data. Real incident reports must follow the organization's policy.

The Special Interest Groups cover a wide range. The observed list included Artificial Intelligence Security, Automation, Cyber Threat Intelligence, Detection Engineering and Threat Hunting, Digital Safety, DNS Abuse, Ethics for Incident Response, Industrial Control Systems, Malware Analysis, Metrics, PSIRT, Red Team, Security Operations Center, Threat Intel Coalition, and Vulnerability Coordination. This list shows that FIRST is active beyond the three famous standards.

The publications and standards area includes the CSIRT Services Framework, the PSIRT Services Framework, the Information Exchange Policy framework, and Passive DNS Exchange. These documents are useful for `12-Security-Standards-and-Frameworks/` because they describe process rather than tools.

```mermaid
flowchart TD
  A["New vulnerability record"] --> B["CVSS base score from FIRST standard"]
  B --> C["EPSS likelihood from FIRST data"]
  C --> D["CISA KEV exploitation evidence"]
  D --> E["Priority decision in the lab"]
```

The diagram shows three different signals. CVSS describes severity. EPSS estimates likelihood. KEV records observed exploitation. A learner should not collapse them into one number.

## 4. Why This Resource Is Useful

FIRST resolves a common confusion. Students often treat a CVSS score as a complete risk rating. Reading the official specification shows that CVSS has base, temporal, and environmental metrics and that context matters. That understanding improves every later vulnerability exercise.

EPSS adds a different lens. A probability of exploitation can help prioritise a large list. It cannot say whether your lab host is affected. Use it together with the inventory work in `[[NIST-NVD]]` and the exploitation evidence in `[[CISA]]`.

TLP is practical. Anyone who shares a report with a community needs a handling label. Learning TLP early prevents accidental disclosure of real incident material.

## 5. Practical Use in Authorized Work

1. Open the FIRST CVSS page and read the current version name.
2. Open a scored vulnerability in `[[NIST-NVD]]` and compare the vector with the specification.
3. Open the EPSS page and read how the score is produced.
4. Look up a known vulnerability in both EPSS and the KEV catalog.
5. Write three sentences explaining why the two signals can disagree.
6. Read the TLP use cases and label a synthetic lab report as TLP:CLEAR.
7. Record the source pages and the verification date in your note.
8. Link the note to `12-Security-Standards-and-Frameworks/`.

These steps are read only. In real incident response, use FIRST frameworks within your organization's policy and legal obligations.

## 6. Access Requirements and Cost

Public standards pages, calculators, and EPSS data are available without login. Membership in FIRST requires an application and carries fees, but this note does not state an amount because no price was confirmed on the checked pages. Some training and community resources are member oriented.

Automated retrieval of EPSS data should use the published download method. Avoid repeated polling. Cache the file locally and record the retrieval date.

## 7. API Availability

EPSS data is published for download from the official EPSS pages. A general purpose FIRST API was not verified during this check. This note does not invent an endpoint. A script that needs EPSS data should read the data page and use the documented distribution method.

> [!warning]+ Check the version
>
> The site lists CVSS v4.0 documentation and archives for v3.1, v3.0, and v2. A lab note must state which version produced a score.

## 8. Limitations and Cautions

CVSS is a measurement system. It is not a business risk model and not a prediction of attack. EPSS is a statistical estimate. It is not evidence that a specific host will be attacked. TLP is a sharing convention, not a legal barrier.

FIRST standards are consensus outputs. Implementation details vary between vendors. When a tool reports a score, check which version and which metrics it used.

Membership content is not public. Do not assume that a referenced framework PDF is freely available just because the framework name is public.

## 9. Reliability and Source Type

Primary source standards organization. Verification used direct fetches of the home page, the CVSS page, and the EPSS page. All returned HTTP 200. The member count and standards list were read from the official page.

## 10. Related Vault Modules and Notes

- `08-Penetration-Testing/` for authorized exercise framing.
- `12-Security-Standards-and-Frameworks/` for framework comparison.
- `13-Security-Research-and-Case-Studies/` for EPSS research context.
- `[[NIST-NVD]]` for applied CVSS scores.
- `[[CISA]]` for exploitation evidence.
- `[[CVE-Program]]` for identifiers.

## 11. Verification Record

The exact URL `https://www.first.org/` returned HTTP 200 on 2026-11-27 with title "FIRST - Improving Security Together". The page reported more than 800 members. The CVSS and EPSS pages returned HTTP 200. Status is `MAINTAINED`.

## Worked Example

A learner has a list of ten vulnerabilities from a lab inventory. The list includes a CVSS score for each entry. The learner needs to decide which three to study first. A quick answer would sort by score. That would ignore two other signals.

The learner opens FIRST and reads the CVSS documentation. They note that a base score describes intrinsic severity and that temporal and environmental metrics modify the picture. They write down which version produced each score. Then they open the EPSS page and read how the probability is produced. They compare one high score with a low exploitation probability and one moderate score with a high probability. The difference makes sense once they separate severity from likelihood.

They then check `[[CISA]]` for exploitation evidence. One vulnerability appears in the catalog. That entry moves to the top of the study list even though its score is not the highest. The final note records three columns: score, probability, and exploitation evidence. The learner writes a sentence explaining why the ordering is defensible.

A second example uses TLP. The learner writes a synthetic incident note about a lab machine. They mark it as TLP:CLEAR because it contains no real personal data. They then imagine the same note with a real internal hostname and explain why the label would change. That exercise teaches handling before the learner joins a real team.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| FIRST | Standards organization | CVSS, EPSS, TLP definitions | Not incident data |
| `[[NIST-NVD]]` | Enriched database | Applied CVSS scores | Version details vary |
| `[[CISA]]` | Government advisory | Exploitation evidence | Selects a subset |
| `[[CERT-CC]]` | Coordination centre | Disclosure practice | Not scoring |

The table shows that a standard and its application are different things. FIRST defines the measurement. NVD applies it to records.

## Common Mistakes and Misconceptions

1. Treating CVSS as a risk score. It does not include asset value or threat context.
2. Treating EPSS as a fact about an organization. It is a probability derived from broad observation.
3. Assuming TLP is a legal restriction. It is a sharing convention that must be combined with policy.
4. Quoting a score without its version. A v3.1 score and a v4.0 score are not directly comparable.

## Practice Exercises

1. Write a definition of CVSS in your own words. Do not use the words "risk score".
2. Explain why a high severity score can have a low exploitation probability.
3. Label a synthetic lab report with TLP and justify the choice.
4. Find one FIRST framework document and state which team role it supports.

## Maintenance Checklist

- Confirm the current CVSS version on the official page.
- Re-read EPSS documentation before changing a data script.
- Record which standard version produced each score in a note.
- Keep FIRST citations for definitions and NVD citations for applied scores.

## Glossary and Citation Practice

A CSIRT is a Computer Security Incident Response Team. It coordinates the response to security incidents inside an organization or a region. FIRST publishes a services framework that describes CSIRT functions. A learner can use it to understand what a response team does before studying a real case.

A PSIRT is a Product Security Incident Response Team. It handles vulnerabilities in products sold by a vendor. The distinction matters because a CSIRT often deals with active incidents while a PSIRT often deals with coordinated disclosure.

A SIG is a Special Interest Group. FIRST operates many of them, including groups for CVSS, EPSS, CTI, ICS, malware analysis, and red team work. A learner should read the group pages to see who maintains a standard.

EPSS is the Exploit Prediction Scoring System. It estimates the probability that a vulnerability will be exploited in the near term. It uses historical and current signals. It does not describe severity and it does not make a claim about a specific host.

CVSS is the Common Vulnerability Scoring System. It describes severity through base, temporal, and environmental metrics. FIRST owns the specification. NVD applies it to real records.

TLP is the Traffic Light Protocol. It labels sharing permission. A learner who writes a synthetic lab report can use the clear label. A real incident report must follow organizational policy and law.

Citation practice follows the source. Cite FIRST for definitions and specifications. Cite `[[NIST-NVD]]` for applied scores. Cite `[[CISA]]` for exploitation evidence. Do not mix them in one sentence without separate citations.

## References

- [FIRST home page](https://www.first.org/) — Forum of Incident Response and Security Teams. Accessed 2026-11-27.
- [FIRST CVSS](https://www.first.org/cvss/) — FIRST. Accessed 2026-11-27.
- [FIRST EPSS](https://www.first.org/epss/) — FIRST. Accessed 2026-11-27.
- [NVD developers](https://nvd.nist.gov/developers) — NIST, applied scoring context. Accessed 2026-11-27.
