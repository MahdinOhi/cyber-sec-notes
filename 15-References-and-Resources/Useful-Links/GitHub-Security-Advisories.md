---
title: GitHub Advisory Database
module: References and Resources
category: Useful Links
resource_type: advisory-database
difficulty: beginner
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - github
  - advisories
  - ghsa
  - supply-chain
  - package-security
url: https://github.com/advisories
related_modules:
  - 07-Web-Security/
  - 12-Security-Standards-and-Frameworks/
  - 14-Practical-Labs-and-CTFs/
  - 15-References-and-Resources/
---

# GitHub Advisory Database

> [!info]+ Key idea
>
> The GitHub Advisory Database is a public catalogue of package vulnerabilities. It contains CVE records and GitHub originated advisories for open source ecosystems.

## 1. Purpose and Scope

The GitHub Advisory Database is hosted by GitHub at `https://github.com/advisories`. The fetched page described it as a security vulnerability database inclusive of CVEs and GitHub originated security advisories from the world of open source software. The page returned HTTP 200 on 2026-11-27.

The database is organised by package ecosystem. The filters observed included Composer, Erlang, GitHub Actions, Go, Maven, npm, NuGet, pip, Pub, RubyGems, Rust, and Swift. That list matters because a vulnerability in one ecosystem is not automatically relevant to another. A learner working with a Python lab must filter on pip, not npm.

The database separates reviewed advisories, unreviewed advisories, and malware advisories. That distinction is important. A reviewed advisory has passed a GitHub review process. An unreviewed advisory is imported data that has not received the same treatment. A malware advisory concerns a package published with malicious intent rather than a vulnerable but legitimate package.

> [!note]+ Identifier
>
> An advisory may have a CVE identifier, a GHSA identifier, or both. A GHSA identifier has a format such as `GHSA-jp3c-6v3g-mpxv`. Record both when a page shows both.

## 2. Record

| Field | Value |
|---|---|
| Name | GitHub Advisory Database |
| Official URL | https://github.com/advisories |
| Organization | GitHub, Inc. |
| Category | Organizations and Advisories |
| Purpose | Publish open source package advisories and malware notices |
| Main features | Ecosystem filters, severity filters, CWE filters, reviewed and unreviewed sets, malware advisories, GraphQL access |
| Access requirements | Public web access. No account for reading. Sign in is optional. |
| Free or paid status | Public database. The page showed a CC-BY-4.0 licence notice. |
| API availability | The page states advisories are available from the GraphQL API. No REST endpoint was verified here. |
| Practical use cases | Dependency audit practice, package vulnerability study, source comparison |
| Limitations | Ecosystem coverage varies. Unreviewed data needs caution. Not a general host vulnerability database. |
| Related vault modules | `07-Web-Security/`, `12-Security-Standards-and-Frameworks/`, `14-Practical-Labs-and-CTFs/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The page showed counts on the verification date. It displayed 38,076 GitHub reviewed advisories, 374,694 unreviewed advisories, and 127,951 malware advisories. Ecosystem counts were visible for the reviewed set, including 8,189 for npm, 7,263 for Maven, 6,951 for pip, 6,650 for Composer, 5,157 for Go, 1,642 for Rust, 1,242 for NuGet, 1,216 for RubyGems, 122 for Erlang, 64 for GitHub Actions, 64 for Swift, and 14 for Pub. These are observed values. They will change.

The filter controls are practical. A reader can filter by severity with Low, Moderate, High, and Critical options. A CWE filter is also present, and `[[MITRE-CWE]]` supplies the classification. Sorting options included Newest, Oldest, Recently updated, and Least recently updated.

The advisory list shows the title, severity, identifier, package, ecosystem, and publication date. Some entries display CVE identifiers and others display GHSA identifiers. Credit lines name the reporter. That visibility is useful for understanding how research is attributed.

The page also displayed a notice that advisories are available from the GraphQL API. This is an official statement on the site. A script that needs bulk access should read GitHub's API documentation before implementation.

```mermaid
flowchart TD
  A["List lab dependencies"] --> B["Choose the matching ecosystem"]
  B --> C["Filter advisories by package"]
  C --> D["Read severity and CWE"]
  D --> E["Compare with NVD and CVE record"]
  E --> F["Write a dependency note"]
```

The diagram shows a dependency study workflow. The learner starts from their own lab inventory. That keeps the exercise relevant and safe.

## 4. Why This Resource Is Useful

Package vulnerabilities are a major part of modern web security. A student in `07-Web-Security/` can take a dependency from a lab project and find its advisory in one search. That is far more practical than reading a generic list of vulnerabilities.

The database also teaches source comparison. A GitHub advisory, a CVE record, and a national database entry can disagree on scope or description. Comparing them builds judgement. The learner learns to cite what each source actually says.

The malware category is useful for supply chain study. It shows that a package can be harmful by design, not merely buggy. That idea connects directly to `[[OpenSSF]]`.

## 5. Practical Use in Authorized Work

1. Create a synthetic project in your lab with a small list of dependencies.
2. Note the package names and versions.
3. Open the Advisory Database and select the matching ecosystems.
4. Search one package and read any advisory.
5. Record the severity, the identifier, and the CWE.
6. Open the matching CVE record in `[[CVE-Program]]` if one exists.
7. Compare the two descriptions and note differences.
8. Write a short dependency note with both URLs and the verification date.

Read only analysis is sufficient. Do not install or execute a package flagged as malicious. If a lab exercise requires a vulnerable component, use an intentionally vulnerable image inside an isolated network.

## 6. Access Requirements and Cost

The database is public and can be browsed without signing in. Sign in is needed for some GitHub features. The page displayed a CC-BY-4.0 licence notice for advisory data. That does not grant permission to scrape aggressively. Use documented API access for bulk needs.

Automated access should respect GitHub's published rate limits and terms. This note does not quote a numeric limit because none was verified on the checked page.

## 7. API Availability

The advisory page states that advisories are available from the GraphQL API. That is a confirmed statement from the official site. This note does not invent a REST endpoint or an authentication model. A learner should read the current GitHub API documentation before writing a client.

> [!warning]+ Reviewed versus unreviewed
>
> Treat unreviewed advisories as leads, not confirmed facts. Record the category shown on the page when citing an entry.

## 8. Limitations and Cautions

The database covers packages, not operating systems or network devices. For those, use `[[MSRC]]`, `[[CISA]]`, or `[[NIST-NVD]]`.

Coverage is uneven across ecosystems. A small ecosystem may have few entries. That does not mean its packages are safer.

Counts change constantly. The numbers in this note are a snapshot from 2026-11-27. Cite the advisory identifier rather than the count in a report.

## 9. Reliability and Source Type

Vendor operated public advisory database with reviewed and unreviewed tiers. Verification used a direct fetch of the official page. The description, filters, counts, and GraphQL notice were read from the page.

## 10. Related Vault Modules and Notes

- `07-Web-Security/` for application dependency risk.
- `12-Security-Standards-and-Frameworks/` for severity and CWE context.
- `14-Practical-Labs-and-CTFs/` for isolated practice.
- `[[MITRE-CWE]]` for weakness classification.
- `[[CVE-Program]]` for identifiers.
- `[[NIST-NVD]]` for scored records.
- `[[OpenSSF]]` for supply chain tooling.

## 11. Verification Record

The exact URL `https://github.com/advisories` returned HTTP 200 on 2026-11-27. The page title was "GitHub Advisory Database · GitHub". It described the database, displayed ecosystem and severity filters, and showed advisory counts. Status is `MAINTAINED`.

## Worked Example

A learner has a synthetic project with five declared dependencies. The goal is to understand package advisories without installing anything untrusted. The learner writes down each package name and ecosystem. One uses npm, one uses pip, and one uses Maven.

The learner opens the Advisory Database and filters by ecosystem. They search the npm package and find a reviewed advisory. The advisory gives a severity, a GHSA identifier, and a CVE identifier. The learner records all three. They then open the matching CVE record in `[[CVE-Program]]` and note that the description is shorter.

Next the learner filters on pip. They find an unreviewed advisory. They mark it as a lead rather than a confirmed fact. That distinction is important because the database separates reviewed and unreviewed data. The learner writes a sentence explaining why they will not treat the unreviewed entry as verified.

The final note has a table with columns for package, ecosystem, advisory identifier, severity, and review status. Each row cites the advisory page. The learner adds a paragraph stating that a dependency list from a lab is an observation and needs no external citation.

A second example looks at malware advisories. The learner reads one entry and explains how a malicious package differs from a vulnerable package. That connects the database to supply chain study in `[[OpenSSF]]`.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| GitHub Advisories | Package advisory database | Ecosystem specific advisories | Ecosystem coverage varies |
| `[[NIST-NVD]]` | National database | Scores and product records | Less package focused |
| `[[CVE-Program]]` | Identifier authority | Naming | No package remediation |
| `[[OpenSSF]]` | Foundation | Tooling and practice | Not an advisory database |

The table shows why a package audit needs a package source. A national database may not describe an npm package at all.

## Common Mistakes and Misconceptions

1. Treating unreviewed advisories as confirmed. They are imported leads. Record the category.
2. Ignoring the ecosystem filter. A package name can exist in several ecosystems. A match in the wrong one is meaningless.
3. Assuming a GHSA identifier is a CVE identifier. Some advisories have both. Record what the page shows.
4. Quoting a count as permanent. The database grows daily. Cite the identifier instead.

## Glossary and Source Notes

An advisory is a notice about a security problem in a package. A reviewed advisory has passed a review step. An unreviewed advisory has not. A malware advisory concerns a package that is harmful by design.

An ecosystem is a package manager community such as npm, pip, Maven, or Go. The filter matters because names overlap across ecosystems.

A GHSA identifier is an advisory identifier used by GitHub. A CVE identifier is the common vulnerability name. When both appear, record both.

The page displayed a CC-BY-4.0 licence notice. That describes reuse terms for advisory data. It does not remove the need to follow API terms. The GraphQL API is mentioned on the page. Read GitHub's documentation before writing a client.

Citation practice follows the claim. Cite the advisory page for package facts. Cite `[[CVE-Program]]` for identifiers. Cite `[[MITRE-CWE]]` for weakness categories.

## Practice Exercises

1. Choose one package from a synthetic project. Find its advisory and record the identifiers.
2. Compare a reviewed advisory with an unreviewed one. State the difference in wording.
3. Explain why a malware advisory is not the same as a vulnerability advisory.
4. Write four lines describing a safe dependency audit in a lab.

## Maintenance Checklist

- Re-check the advisory page when a package matters to a lab.
- Record the review status with every citation.
- Do not install a flagged package to investigate it.
- Read the current API documentation before automation.

## Frequently Asked Questions

Why are there three advisory groups? The database separates reviewed advisories, unreviewed advisories, and malware advisories. Each group has a different trust level. A learner should record the group with every citation.

What happens if a package name appears in two ecosystems? Names overlap. The ecosystem filter is essential. A match in npm says nothing about a similarly named pip package.

Is a GHSA identifier always paired with a CVE identifier? Not always. Some entries show a GHSA identifier only. Record what the page shows. Do not invent a CVE identifier for an entry that lacks one.

Can the database be used as a blocklist? It is an advisory source, not a blocklist. An advisory describes a known problem. A decision to block a package depends on your environment and policy.

What does the licence notice mean? The page displayed a CC-BY-4.0 notice for advisory data. That describes reuse terms. It does not remove API terms or rate limits.

How does this source relate to NVD? NVD covers products broadly. The Advisory Database focuses on open source packages. Use both when a package has a CVE identifier.

What is the safest first exercise? Read one advisory for a dependency in a synthetic project. Do not install the package. Write a note with the identifier, severity, and review status.

## References

- [GitHub Advisory Database](https://github.com/advisories) — GitHub, Inc. Accessed 2026-11-27.
- [GitHub security documentation](https://docs.github.com/en/code-security/security-advisories) — GitHub, Inc. Redirected to the current documentation location during checking. Accessed 2026-11-27.
- [MITRE CWE](https://cwe.mitre.org/) — The MITRE Corporation, classification source. Accessed 2026-11-27.
