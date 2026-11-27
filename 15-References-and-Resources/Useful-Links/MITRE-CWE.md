---
title: MITRE CWE (Common Weakness Enumeration)
module: References and Resources
category: Useful Links
resource_type: standards-organization
difficulty: intermediate
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - cwe
  - weaknesses
  - root-cause
  - secure-coding
  - mitre
url: https://cwe.mitre.org/
related_modules:
  - 04-Cryptography/
  - 07-Web-Security/
  - 08-Penetration-Testing/
  - 12-Security-Standards-and-Frameworks/
  - 15-References-and-Resources/
---

# MITRE CWE (Common Weakness Enumeration)

> [!info]+ Key idea
>
> CWE is a community developed list of software and hardware weakness types. It describes the root cause of a bug, while a CVE identifier names one specific instance of that bug in a product.

## 1. Purpose and Scope

Common Weakness Enumeration, abbreviated CWE, is a catalogue of weakness types. The official site states that knowing the weaknesses that result in vulnerabilities helps developers, designers, and architects remove them before deployment, when it is easier and cheaper. That sentence captures the purpose. CWE is not primarily a database of incidents. It is a vocabulary for causes.

The site is sponsored by the United States Department of Homeland Security Cybersecurity and Infrastructure Security Agency and managed by the Homeland Security Systems Engineering and Development Institute, which is operated by The MITRE Corporation. This governance statement appears in the site footer and was read during verification. A learner should cite MITRE as the site operator and CWE as the resource name.

The distinction from CVE is essential. A CVE record says that a named product has a specific problem. A CWE entry says what kind of mistake that problem represents. For example, an SQL injection flaw in one application and an SQL injection flaw in another application can share a CWE entry while having different CVE identifiers. The weakness is the pattern. The vulnerability is the instance.

> [!note]+ Terminology
>
> A root cause is the underlying mistake that makes a vulnerability possible. Root cause mapping is the practice of connecting a specific vulnerability to the general weakness that produced it.

## 2. Record

| Field | Value |
|---|---|
| Name | Common Weakness Enumeration |
| Official URL | https://cwe.mitre.org/ |
| Organization | The MITRE Corporation, sponsored by DHS CISA and managed through HSSEDI |
| Category | Organizations and Advisories |
| Purpose | Classify software and hardware weakness types and support root cause analysis |
| Main features | CWE list, views, top lists, root cause mapping guidance, REST API, downloads |
| Access requirements | Public website. No account for reading. |
| Free or paid status | Free public catalogue. Stated on the official site. |
| API availability | Confirmed. A REST API quick start link is published on the official site. |
| Practical use cases | Secure coding education, code review checklists, vulnerability root cause mapping |
| Limitations | Describes types, not specific incidents. Not a severity system. Not a patch source. |
| Related vault modules | `04-Cryptography/`, `07-Web-Security/`, `08-Penetration-Testing/`, `12-Security-Standards-and-Frameworks/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The verified home page showed a clear structure. The Learn section includes Basics, Root Cause Mapping with guidance, quick tips, and examples, plus contribution instructions, a frequently asked questions page, and a glossary. The Access Content section includes Top-N Lists, the CWE List, reports, visualizations, a release archive, downloads, and the REST API quick start. The Community section includes news, a blog, a podcast, the CWE Board, working groups, and email lists.

The page reported 956 total weaknesses at verification time. It also announced that CWE version 5.0 and Schema 8.0 were available, with a notice stating a release date of 28 October 2026 and breaking changes. The page footer showed a last update date of 22 October 2026. These are observed facts. A note that claims a different version should be re-checked.

The Top-N lists are useful for study. The page listed Top 25 Software, Top Hardware, and Top 10 KEV Weaknesses. The last list connects weakness types to the Known Exploited Vulnerabilities catalog described in `[[CISA]]`. That connection is valuable because it shows which broad mistakes most often lead to exploited bugs.

The REST API is the fourth feature. A quick start link is published from the official site. A learner can use it to retrieve weakness entries in a structured format for a local study index.

```mermaid
flowchart TD
  A["Observe a vulnerability"] --> B["Read the CVE description"]
  B --> C["Identify the failure pattern"]
  C --> D["Find the matching CWE entry"]
  D --> E["Read prevention guidance"]
  E --> F["Add a check to a code review list"]
```

The diagram shows root cause mapping. The learner moves from one incident to a reusable lesson. That is the main educational value of CWE.

## 4. Why This Resource Is Useful

CWE teaches prevention. A vulnerability database tells a defender what broke. CWE tells a developer which habit to fix. In `07-Web-Security/`, a student can study an injection flaw and then read the corresponding weakness entry to understand the common mistake behind many such flaws.

The resource also supports structured thinking. A code review checklist built from CWE entries is more consistent than one built from memory. A learner can map each review question to a weakness type and cite the source.

The version history matters. The site announced version 5.0 with breaking schema changes. A script that consumes CWE data should pin or detect the schema version. That is the same lesson learned in `[[CVE-Program]]` with CVE record versions.

## 5. Practical Use in Authorized Work

1. Open a published CVE record in `[[NIST-NVD]]` and find its weakness mapping.
2. Open the CWE entry for that identifier on the official site.
3. Read the description, the applicability section, and the prevention guidance.
4. Write a one sentence root cause statement in your own words.
5. Add one review question to a synthetic code review checklist in your lab notes.
6. Compare the weakness with a second vulnerability from a different vendor.
7. Record what is shared and what is different.
8. Cite both the CVE record and the CWE entry.

This workflow is read only and safe. In an authorized assessment, the same mapping helps explain findings without exposing exploit detail. Never use weakness data to build an attack against a system you do not own.

## 6. Access Requirements and Cost

The website is public. No login was required for the pages checked. Downloads and the API are available from the official site. Some materials such as working groups and mailing lists involve community participation, but reading the catalogue does not.

The site publishes terms of use. Automated clients should read those terms and keep request rates low. Bulk downloads should use the official download links rather than scraping the site.

## 7. API Availability

Confirmed by the presence of a REST API quick start link on the official home page. The API supports retrieval of weakness content in structured form. A script should read the current API documentation before implementation because the site announced a new schema version with breaking changes. This note does not state endpoint paths that were not verified.

> [!warning]+ Schema version
>
> CWE 5.0 and Schema 8.0 were announced as available on the verification date. Validate the schema version at runtime. Do not assume the old format.

## 8. Limitations and Cautions

CWE does not assign severity. It does not track incidents. It does not say whether a specific product is affected. For those questions use `[[CVE-Program]]`, `[[NIST-NVD]]`, and `[[CISA]]`.

A weakness can be described at several levels of abstraction. A very general entry is useful for education but weak for automated detection. A very specific entry is precise but may not travel across products. Choose the level that matches the task.

The catalogue changes. The site showed 956 weaknesses on the verification date. That number is a snapshot. Do not treat it as permanent.

## 9. Reliability and Source Type

Primary source for weakness definitions. Community developed taxonomy with government sponsorship. Verification used a direct fetch of the official home page. The page title, counts, version notices, and sponsorship statement were read directly.

## 10. Related Vault Modules and Notes

- `04-Cryptography/` for weaknesses in cryptographic implementation.
- `07-Web-Security/` for injection and session weaknesses.
- `08-Penetration-Testing/` for authorized finding classification.
- `12-Security-Standards-and-Frameworks/` for secure development standards.
- `[[CVE-Program]]` for vulnerability identifiers.
- `[[NIST-NVD]]` for scoring and affected products.
- `[[CISA]]` for exploited weakness lists.
- `[[MITRE-ATT-CK]]` for adversary behaviour rather than code defects.

## 11. Verification Record

The exact URL `https://cwe.mitre.org/` returned HTTP 200 on 2026-11-27. The page reported 956 total weaknesses and announced CWE 5.0 with Schema 8.0. The footer showed a page update date of 22 October 2026. Status is `MAINTAINED`.

## Worked Example

A student reads two vulnerability records. The first describes a web application that builds a database query from user input. The second describes a mobile application that writes a temporary file to a world readable directory. The products are unrelated. The student asks what the two issues have in common.

The student searches the CWE list for the first issue and finds an entry about improper neutralization of special elements used in a query. For the second issue, the student finds an entry about incorrect permission assignment. The two entries are different. The common pattern is that both are design or implementation mistakes that can be fixed before deployment. That is the point of the taxonomy.

The student then writes root cause statements. For the first issue, the statement is that untrusted input was treated as code. For the second, the statement is that a resource was given broader access than needed. Each statement is generic and can be applied to another product. That is the value of CWE. It turns one incident into a reusable lesson.

The final note lists the vulnerability identifiers, the CWE identifiers, and the two root cause statements. It cites the CVE records for the incidents and the CWE entries for the categories. The note does not claim that CWE assessed severity.

A second example uses the Top-N lists. The student opens a list, chooses one entry, and reads the description. The student then finds a CVE record that maps to the same weakness. That connects a broad ranking to a concrete incident.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| CWE | Weakness taxonomy | Root cause and prevention | No incidents or severity |
| `[[CVE-Program]]` | Identifier authority | Naming one vulnerability | No cause classification |
| `[[NIST-NVD]]` | Enriched database | Scores and affected versions | Brief descriptions |
| `[[MITRE-ATT-CK]]` | Behaviour knowledge base | Adversary techniques | Not code defects |

The table shows the boundary between a defect and a behaviour. CWE describes what a developer did wrong. ATT&CK describes what an adversary did next.

## Common Mistakes and Misconceptions

1. Treating a CWE identifier as a vulnerability identifier. A weakness entry is a category. A CVE record is an instance.
2. Using CWE for severity. The catalogue does not rank incidents. Use CVSS material from `[[FIRST]]`.
3. Assuming one CWE entry per vulnerability. A record may map to several related weaknesses. Record what the source actually states.
4. Ignoring version notices. A schema change can affect a script that consumes CWE data. Check the current release before parsing.

## Practice Exercises

1. Choose one Top-N weakness entry. Write a plain English definition without using the official wording.
2. Find a CVE record that maps to that weakness. Explain the link in two sentences.
3. Compare one software weakness with one hardware weakness. State what is different about the fix.
4. Add one CWE based question to a synthetic code review checklist.

## Maintenance Checklist

- Confirm the current CWE version on the official home page.
- Check whether a schema change affects any local script.
- Record the total weakness count as a snapshot, not a permanent value.
- Keep citations to CWE for categories and to NVD for incidents.

## Glossary and Citation Practice

A weakness is a mistake in design, implementation, or architecture that can lead to a vulnerability. A vulnerability is an instance of that mistake in a specific product. One weakness can produce many vulnerabilities. One vulnerability can involve several weaknesses.

Root cause mapping is the process of tracing a vulnerability back to the weakness that produced it. The CWE site publishes guidance, quick tips, and examples for this task. A learner should read those pages before attempting a mapping exercise. The goal is a reusable lesson, not a label.

A view is a selected subset of weakness entries organised for a purpose. Views help a reader avoid the full catalogue when a narrow task is needed. The site lists views for software development and hardware design.

A chain is a relationship where one weakness leads to another. Chains matter because fixing the later weakness may not remove the earlier cause. A study note should state where the chain begins.

A composite combines several weaknesses that occur together. A learner should not collapse a composite into a single entry when writing a report. Record what the source page states.

Citation practice is simple. Cite CWE for the category and the definition. Cite `[[CVE-Program]]` for the incident identifier. Cite `[[NIST-NVD]]` for scores and affected products. When a note says that a weakness caused a vulnerability, that is the learner's analysis and should be worded as such.

## References

- [CWE home page](https://cwe.mitre.org/) — The MITRE Corporation. Accessed 2026-11-27.
- [CWE data index](https://cwe.mitre.org/data/index.html) — The MITRE Corporation. Accessed 2026-11-27.
- [CWE definition example](https://cwe.mitre.org/data/definitions/79.html) — The MITRE Corporation. Accessed 2026-11-27.
- [CISA home page](https://www.cisa.gov/) — Cybersecurity and Infrastructure Security Agency, sponsor information. Accessed 2026-11-27.
