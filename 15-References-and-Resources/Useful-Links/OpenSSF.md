---
title: Open Source Security Foundation (OpenSSF)
module: References and Resources
category: Useful Links
resource_type: foundation
difficulty: intermediate
status: MAINTAINED
last_verified: 2026-11-27
tags:
  - openssf
  - supply-chain
  - scorecard
  - sigstore
  - slsa
  - open-source
url: https://openssf.org/
related_modules:
  - 02-System-Security/
  - 07-Web-Security/
  - 12-Security-Standards-and-Frameworks/
  - 14-Practical-Labs-and-CTFs/
  - 15-References-and-Resources/
---

# Open Source Security Foundation (OpenSSF)

> [!info]+ Key idea
>
> OpenSSF is a foundation that hosts technical projects for securing open source software. Its public project catalogue includes Scorecard, Sigstore, SLSA, and the Best Practices Badge.

## 1. Purpose and Scope

The Open Source Security Foundation, abbreviated OpenSSF, is a collaborative organization focused on improving the security of open source software. The home page returned HTTP 200 on 2026-11-27. The projects page also returned HTTP 200 and contains the authoritative catalogue of technical initiatives.

The projects page states that projects are OpenSSF Technical Initiatives that support the delivery of security tooling and best practices to secure critical open source software. It also states that the Technical Advisory Council oversees these initiatives and maintains a project lifecycle. This is useful governance detail. It means a project can move through stages such as sandbox, incubation, and graduation.

For a learner, OpenSSF is the entry point to software supply chain security. That subject appears in modern security curricula but is often taught through vendor marketing. OpenSSF publishes the tools and specifications directly.

> [!note]+ Terminology
>
> A software supply chain is the chain of components, build steps, and distribution paths that produce a finished program. Supply chain security aims to prevent tampering at any step.

## 2. Record

| Field | Value |
|---|---|
| Name | Open Source Security Foundation |
| Official URL | https://openssf.org/ |
| Organization | Open Source Security Foundation |
| Category | Organizations and Advisories |
| Purpose | Host projects and best practices that improve open source security |
| Main features | Project catalogue, Scorecard, Sigstore, SLSA, Best Practices Badge, SBOM tooling, malicious package database |
| Access requirements | Public website and public project repositories. No account for reading. |
| Free or paid status | Projects and documentation are open source and free to use. Membership and funding are separate. |
| API availability | Individual projects publish their own interfaces. A single foundation wide API was not verified. |
| Practical use cases | Supply chain study, dependency assessment, artifact signing practice, secure development labs |
| Limitations | Project maturity varies. Tool output needs interpretation. Not a vulnerability database for every ecosystem. |
| Related vault modules | `02-System-Security/`, `07-Web-Security/`, `12-Security-Standards-and-Frameworks/`, `14-Practical-Labs-and-CTFs/` |
| Last verified | 2026-11-27 |

## 3. Main Features and Content

The verified projects page listed many initiatives grouped under tabs. The graduated group included the Best Practices Badge, Sigstore, and SLSA. The Best Practices Badge is described as best practices for Free and Libre Open Source Software. Sigstore is described as a standard for signing, verifying, and protecting software. SLSA is described as safeguarding artifact integrity across a software supply chain.

The incubation group included gittuf, GUAC, OpenSSF Scorecard, OSPS Baseline, and the Repository Service for TUF. Scorecard is described as assessing open source projects for security risks through automated checks. gittuf is described as protecting Git repository contents from unauthorized or malicious changes. GUAC is described as providing directed, actionable insight into supply chain security.

The sandbox group included many newer projects. Examples observed included Ampel, bomctl, BOMHort, CVE Binary Tool, Darnit, Gemara, Malicious Packages, Minder, OpenBao, OpenSSF Model Signing, OpenVEX, OSS-CRS, Privateer, Protobom, SBOMit, Security Insights, and Zarf. Each has a short description on the official page. A learner should read that page rather than rely on a summary.

The page also lists affiliated projects Alpha-Omega and Core Toolchain Infrastructure, plus information about the project lifecycle. The displayed last updated date on the fetched page was 2025-03-20, even though project entries included 2026 assets. The site is clearly updated in parts.

```mermaid
flowchart TD
  A["Choose a dependency in a lab project"] --> B["Run a security assessment"]
  B --> C["Read the project's OpenSSF guidance"]
  C --> D["Check signing and provenance options"]
  D --> E["Record findings in a supply chain note"]
```

The diagram shows a safe study path. The learner works on a lab project, not a production system. Findings stay in notes.

## 4. Why This Resource Is Useful

OpenSSF converts supply chain ideas into tools. A student can read about integrity in `12-Security-Standards-and-Frameworks/` and then visit the projects page to see real implementations. That connection between theory and tooling is valuable.

The maturity labels are useful too. A learner can see that some ideas are graduated while others are sandbox experiments. That teaches caution about adopting immature tooling.

The source is primary. Specifications and tools are published by the foundation that maintains them. That makes it a better citation than a blog post that explains the same idea.

## 5. Practical Use in Authorized Work

1. Open the projects page and read the category descriptions.
2. Choose one graduated project and one sandbox project.
3. Read each official project page linked from the catalogue.
4. Write a short comparison of purpose and maturity.
5. In a lab repository, list the dependencies of a synthetic project.
6. Describe how one OpenSSF tool could assess those dependencies. Do not run tools against third party systems.
7. Record the URLs and the verification date.
8. Link the note to `12-Security-Standards-and-Frameworks/` or `14-Practical-Labs-and-CTFs/`.

Any tooling should be used only on repositories you own or are authorised to analyse. Package scanning of public projects can still generate load. Keep it low and respectful.

## 6. Access Requirements and Cost

The website and project documentation are public. Most projects are open source and can be cloned from their repositories. No account is needed for reading. Some project services may require a token for automation. The foundation page does not impose a single access model, so each project page must be checked separately.

This note does not quote membership fees or sponsorship amounts because those were not verified on the checked pages.

## 7. API Availability

There is no single foundation wide API verified for this note. Individual projects publish their own interfaces. A learner should read the documentation of the specific project before writing code. Do not assume that a tool with a command line interface also has a stable public API.

> [!warning]+ Maturity matters
>
> Sandbox projects may change or disappear. Cite the project stage shown on the official page and the verification date.

## 8. Limitations and Cautions

OpenSSF is not a vulnerability database. For package advisories, use `[[GitHub-Security-Advisories]]` or `[[NIST-NVD]]`. OpenSSF tools assess posture and integrity. They do not replace patch management.

Automated checks produce signals, not truth. A Scorecard style result needs human interpretation. A low score may reflect missing metadata rather than malicious behaviour.

The project list changes. The catalogue showed many entries on the verification date. Re-check before citing a specific stage.

## 9. Reliability and Source Type

Primary source foundation documentation. Verification used direct fetches of the home page and the projects page. Both returned HTTP 200. Project descriptions and maturity groups were read from the official catalogue.

## 10. Related Vault Modules and Notes

- `02-System-Security/` for build host considerations.
- `07-Web-Security/` for dependency risk in web projects.
- `12-Security-Standards-and-Frameworks/` for supply chain standards.
- `14-Practical-Labs-and-CTFs/` for safe practice projects.
- `[[GitHub-Security-Advisories]]` for package advisories.
- `[[NIST-NVD]]` for scored vulnerability records.
- `[[FIRST]]` for CVSS context.

## 11. Verification Record

The exact URL `https://openssf.org/` returned HTTP 200 on 2026-11-27. The projects page at `https://openssf.org/projects/` returned HTTP 200 and displayed the project catalogue with maturity tabs. Status is `MAINTAINED`.

## Worked Example

A learner builds a small lab application with ten dependencies. The goal is to understand supply chain risk without changing any real system. The learner opens the OpenSSF projects page and reads the maturity tabs. They choose one graduated project and one sandbox project. The graduated project is Sigstore. The sandbox project is bomctl.

The learner writes a comparison. Sigstore is described as a standard for signing, verifying, and protecting software. bomctl is described as a bridge between software bill of materials generation and analysis. Both address integrity, but at different points in the lifecycle. One concerns proof of origin. The other concerns a description of components.

Next the learner lists the ten dependencies of the lab application. For each one, they write what evidence would be needed to trust it. Evidence might include a maintainer identity, a build record, or a component list. They map each type of evidence to an OpenSSF project. That is a study exercise, not a tool run.

The final note cites the project catalogue for the descriptions and the lab inventory for the observations. The learner adds a sentence stating that a score or a badge is a signal, not a guarantee. That phrasing prevents an overclaim.

A second example uses the maturity labels. The learner checks the current stage of a project before recommending it. They record the stage and the date. If the stage changes later, the note tells the reader what was true when checked.

## Comparison with Related Resources

| Resource | Source type | Best for | Limitation |
|---|---|---|---|
| OpenSSF | Foundation and project catalogue | Supply chain tools and practices | Maturity varies by project |
| `[[GitHub-Security-Advisories]]` | Package advisory database | Known package vulnerabilities | Not build integrity |
| `[[NIST-NVD]]` | National database | Scores and CPE names | Not supply chain tooling |
| `[[CVE-Program]]` | Identifier authority | Naming vulnerabilities | No tooling |

The table separates a known vulnerability from a tool that prevents tampering. Both matter. A dependency can be free of known advisories and still arrive through an untrusted path.

## Common Mistakes and Misconceptions

1. Treating a badge as a security guarantee. A badge shows that some practices were followed at a point in time. It does not prove the absence of defects.
2. Adopting a sandbox project as if it were stable. Sandbox projects can change or disappear. Check the maturity label.
3. Assuming one tool covers the whole supply chain. Signing, component lists, and repository protection solve different problems.
4. Skipping the original project page. The catalogue gives summaries. The project page gives scope and status.

## Practice Exercises

1. Choose one graduated and one sandbox project. Write a table comparing purpose, maturity, and intended user.
2. Read the OpenSSF project lifecycle link. State the stages in your own words.
3. List three dependencies of a lab project. For each, name one integrity question you would ask.
4. Explain why an advisory and a signature answer different questions.

## Glossary and Source Notes

A software bill of materials, abbreviated SBOM, is a structured list of components in a product. Several OpenSSF projects produce, transform, or analyse SBOM data. A learner should read the catalogue description before assuming what a tool does.

A provenance record describes where an artifact came from and how it was built. Sigstore and SLSA address this area. The exact claims are on their project pages.

A malicious package is a package published with harmful intent. The Malicious Packages project records reports of such packages. That is different from a legitimate package with a vulnerability.

A signed artifact carries cryptographic evidence of origin. Verification checks that evidence. Verification does not mean the code is safe. It means the artifact matches the signature.

Citation practice follows the source. Cite the OpenSSF catalogue for project descriptions and maturity. Cite `[[GitHub-Security-Advisories]]` for package advisories. Do not quote a project stage without the verification date.

## Maintenance Checklist

- Re-check the project catalogue when a maturity label matters.
- Do not quote a project description from memory. Use the official page.
- Record the verification date with any stage claim.
- Keep supply chain notes separate from vulnerability notes.

## Frequently Asked Questions

What is the difference between a project and a Technical Initiative? The projects page states that projects are OpenSSF Technical Initiatives. The Technical Advisory Council oversees them and maintains a lifecycle. In a note, treat the two terms as referring to the same set unless a page says otherwise.

Why does maturity matter? A graduated project has passed through a review process. A sandbox project is still exploring its approach. A learner who adopts a sandbox tool too early may build notes around an interface that changes. Record the stage with the verification date.

Does a Scorecard result prove a project is safe? No. The catalogue describes Scorecard as an automated assessment of security risks. Automated checks produce signals. A human must interpret them in context.

Is SLSA a tool? The catalogue describes it as safeguarding artifact integrity across a software supply chain. That is a standard and a set of practices. A learner should read the project page before calling it a product.

What does the Best Practices Badge show? It shows that a project follows a defined set of practices for Free and Libre Open Source Software. It does not show an absence of vulnerabilities. Use `[[GitHub-Security-Advisories]]` for known advisories.

Can a learner use these tools without a cloud account? Many projects are local command line tools. Individual project pages state requirements. Do not assume a hosted service is needed.

How should a note cite an OpenSSF project? Cite the project page from the catalogue for purpose and stage. Cite the verification date. Keep the claim narrow: what the official description says, rather than what the tool might do.

## References

- [OpenSSF home page](https://openssf.org/) — Open Source Security Foundation. Accessed 2026-11-27.
- [OpenSSF projects](https://openssf.org/projects/) — Open Source Security Foundation. Accessed 2026-11-27.
- [OpenSSF project lifecycle](https://github.com/ossf/tac/blob/main/process/project-lifecycle.md) — OpenSSF Technical Advisory Council. Listed on the official projects page. Direct fetch returned HTTP 504 on 2026-11-27, so the target is UNVERIFIED. Accessed 2026-11-27.
- [GitHub Advisory Database](https://github.com/advisories) — GitHub, advisory comparison source. Accessed 2026-11-27.
