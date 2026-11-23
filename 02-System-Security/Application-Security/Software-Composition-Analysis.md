---
title: Software Composition Analysis
aliases:
  - SCA
  - Dependency Scanning
tags:
  - system-security
  - application-security
  - sca
  - supply-chain
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Software Composition Analysis

> [!info]+ Key idea
>
> Software composition analysis (SCA) is the practice of identifying every third-party component in a codebase and checking those components for known vulnerabilities, outdated versions, and licence problems. It exists because modern applications are mostly other people's code, so the security of a product depends on dependencies the development team did not write.

## Why the supply chain dominates modern applications

A typical application today contains far more third-party code than first-party code. A developer imports a web framework, an HTTP client, a serialisation library, a logging package, a testing tool, and dozens of smaller utilities. Each of those packages imports others. The result is a dependency graph (a network of packages where each node depends on others) that can contain hundreds or thousands of components.

This creates a security reality: a flaw in a component you never opened can compromise your application. Because attackers know this, they actively target popular libraries. A single vulnerability in a widely used package can affect thousands of downstream products at once. The 2021 Log4Shell incident, involving a remote code execution flaw in the Apache Log4j logging library, illustrated this vividly: organisations were affected by a library they had not written and often did not know they had.

SCA is the discipline of knowing what you ship and keeping it current. It is distinct from [[Static-Application-Security-Testing]], which examines code your team wrote, and from [[Secrets-Detection]], which looks for leaked credentials. The broader context is [[Supply-Chain-Security]] and [[Software-Bill-of-Materials]].

## What SCA actually does

An SCA tool performs four jobs.

1. Inventory: discover which components are present, including direct dependencies and transitive ones (dependencies of dependencies).
2. Matching: compare each component against vulnerability databases using identifiers such as package name and version, or cryptographic hashes.
3. Assessment: report matches with severity, affected version ranges, and available fixes.
4. Policy: apply rules, such as "fail the build on critical vulnerabilities with a known fix" or "block licences that are incompatible with our distribution."

The output is usually a list of findings grouped by dependency, with the path that pulled the component in and a recommended upgrade.

## Dependency graphs and transitive dependencies

A dependency graph is the map of which package requires which. Suppose your application imports `web-framework`, which imports `template-engine`, which imports `markup-parser`. If `markup-parser` has a critical flaw, your application is affected even though you never imported it directly.

```mermaid
flowchart TD
    APP["Your Application"] --> A["web-framework 2.1"]
    APP --> B["auth-client 1.4"]
    A --> C["template-engine 3.0"]
    A --> D["http-utils 0.9"]
    B --> D
    C --> E["markup-parser 1.2 - vulnerable"]
    D --> F["encoding-lib 4.1"]
```

The diagram shows why naive scanning fails. If you check only the two direct dependencies, you miss `markup-parser`. SCA resolves the full graph. It also reveals that `http-utils` is shared by two parents, so upgrading it fixes two paths. When a vulnerability is reported, the graph tells you which direct dependency to upgrade to remove the transitive one.

Key terms:

- Direct dependency: a package your code imports explicitly.
- Transitive dependency: a package pulled in by one of your dependencies.
- Dependency confusion: an attack where a malicious package with a name similar to an internal one is published to a public registry, and a build tool accidentally fetches it. Defences include scoped internal names and private registry configuration.

## Lock files and reproducible builds

A package manifest (such as `pyproject.toml`, `package.json`, or `requirements.txt`) declares the ranges of versions a project accepts. A lock file (such as `poetry.lock`, `package-lock.json`, or `yarn.lock`) records the exact versions, and often the hashes, that were actually resolved.

Lock files matter for security for three reasons:

- Reproducibility: every build and every developer gets the same versions, so a scanner result corresponds to what actually ships.
- Integrity: recorded hashes let the package manager detect tampering or a substituted artifact.
- Auditability: the lock file is the input an SCA tool uses to build an accurate dependency graph.

Without a lock file, an attacker who compromises a package version or a registry can cause your next build to silently include malicious code. This is a supply-chain attack path, discussed further in [[Dependency-Security]].

> [!warning]+ Commit the lock file
>
> For applications, the lock file belongs in version control. A common mistake is to gitignore it, which makes builds non-reproducible and SCA results unreliable. Libraries have different conventions, but an application should always lock its dependencies.

## Vulnerability feeds and identifiers

SCA tools compare components against public and commercial databases.

- The National Vulnerability Database (NVD) provides CVE records (public vulnerability identifiers) with severity scores and affected product ranges expressed in CPE (Common Platform Enumeration) names. See [[CVE]], [[CVSS]], and [[CPE]] in Module 5.
- The GitHub Advisory Database and the OSV (Open Source Vulnerabilities) database aggregate advisories from many ecosystems and are often faster to update for package-specific issues.
- Language ecosystem feeds, such as the Python advisory database and npm advisories, provide machine-readable data tailored to package managers.
- Commercial vendors add curated data, exploitability information, and reachability analysis.

Matching is not always exact. A vulnerability may be reported against the wrong package name, a version range may be ambiguous, or a fix may exist only in a fork. This is why findings need triage. A high-severity advisory in a component your code never calls may be lower practical risk than a medium one in a hot path, though the safer default is to upgrade when possible.

> [!note]+ Reachability
>
> Some advanced SCA tools perform reachability analysis: they check whether your code actually calls the vulnerable function. If not, the finding may be deprioritised. This is useful but imperfect; conservative teams still upgrade, because call graphs change as code evolves.

## Licence risk

SCA is not only about vulnerabilities. Dependencies carry licences, and some licences impose obligations that conflict with how you distribute your software.

- Permissive licences such as MIT and Apache-2.0 generally allow use with attribution and, for Apache-2.0, a patent grant. They are usually acceptable with proper notices.
- Copyleft licences such as GPL require derivative works to be distributed under the same licence. Linking such a component into a proprietary product can create legal obligations.
- Weak or unknown licences are a risk because the terms are unclear or absent.

SCA tools detect licence identifiers from package metadata and flag those that violate policy. A licence finding is a legal and business decision, not purely technical, so the output should go to the appropriate owner.

> [!important]+ Do not treat licence detection as legal advice
>
> SCA licence data is often imperfect: metadata can be wrong or missing. Use it to trigger review by someone qualified, not as a final legal determination.

## Tool examples

Several tools illustrate the category. They are introduced conceptually here and exercised in labs; see [[Application-Security-Testing]] and the application security labs in Module 8 for procedures.

- OWASP Dependency-Check scans project dependencies and matches them against NVD and other feeds. It is open source and supports multiple ecosystems.
- OSV Scanner queries the OSV database and supports lock files and source scans; it is fast and suited to CI.
- Trivy is a container and filesystem scanner that also finds vulnerable dependencies and misconfigurations.
- `pip-audit` checks Python environments against the Python advisory database and can fix vulnerable packages automatically in a lab. See [[Dependency-Security]].
- `npm audit` checks a Node.js project's dependency tree using npm's advisory feed and suggests fixes.
- GitHub Dependabot and Renovate combine detection with automated update pull requests; see [[Dependency-Security]].

A typical command using OSV Scanner in a lab repository:

```bash
osv-scanner --lockfile=package-lock.json
```

Purpose and behaviour: `--lockfile` tells the tool to read the exact dependency set from the lock file rather than guessing from source files. It queries the advisory database and prints findings with package, version, advisory ID, and severity. No elevated privileges are needed. Expected output is a table or JSON list; a clean result prints nothing or a zero-finding summary. Common errors include an unsupported lock file format or network failure reaching the advisory service. Verify by introducing a deliberately old lab dependency and confirming a finding appears.

## Integrating SCA into the lifecycle

- At implementation: warn developers when they add a package with known issues; many editors and registries show advisories at install time.
- In continuous integration: scan on every build using the lock file, fail on high-severity findings with a fix available, and archive a report.
- At release: generate a software bill of materials so you can answer quickly what was shipped when a new advisory appears. See [[Software-Bill-of-Materials]].
- In operations: monitor advisories continuously, because a component that was clean at release may become vulnerable later. Feed results into the patch process in Module 4 and vulnerability management in Module 5.

A mature programme shortens the time between an advisory being published and the dependency being upgraded. That interval, often called remediation time, is a useful metric.

## Common mistakes

- Scanning only direct dependencies and ignoring transitive ones.
- Ignoring lock files, so results do not match deployed code.
- Treating every advisory as equally urgent, causing alert fatigue.
- Never triaging, so a long list of false or irrelevant findings paralyses the team.
- Failing to track licences until a distribution review discovers a problem late.
- Assuming a fix always exists. Sometimes the only options are to replace the component or apply a compensating control.
- Scanning once, then forgetting that new advisories appear continuously.

## Limitations

SCA cannot find flaws in your own code, cannot detect vulnerabilities that have not been published, and cannot always tell whether a vulnerable function is reachable. Its database coverage varies by ecosystem, and matching depends on accurate metadata. It also cannot judge the security of a package's build process, which is the concern of [[Supply-Chain-Security]]. Despite these limits, it is one of the highest-value automated checks because it addresses a risk that no amount of careful first-party coding removes.

## Verification in the lab

A short exercise: create a lab project with a lock file containing one intentionally outdated package with a known advisory. Run an SCA tool and confirm it reports the package and the advisory identifier. Inspect the dependency graph to find which direct dependency pulled it in. Upgrade that dependency in the lab, regenerate the lock file, and re-run the scan to confirm the finding clears. Export the result as a simple SBOM in CycloneDX or SPDX format and check that it lists the same versions. Keep the whole exercise inside the isolated lab repository.

## Summary

SCA inventories every first- and third-party component, resolves the full dependency graph, matches components against vulnerability feeds, and checks licence obligations. Lock files make results reproducible and builds resistant to substitution. Findings need triage because advisories can be inaccurate and reachability varies. Open-source tools such as OWASP Dependency-Check, OSV Scanner, and Trivy, alongside ecosystem tools such as `pip-audit` and `npm audit`, make SCA accessible in CI. Used continuously with SBOM generation, SCA shortens the time from advisory publication to remediation and covers a risk that secure coding alone cannot address.

## References

- [OWASP Dependency-Check documentation](https://owasp.org/www-project-dependency-check/) — OWASP, current. Accessed 2026-11-23.
- [OSV: Open Source Vulnerabilities — documentation](https://osv.dev/docs/) — Google / OSV contributors, current. Accessed 2026-11-23.
- [NVD: National Vulnerability Database](https://nvd.nist.gov/) — National Institute of Standards and Technology, current. Accessed 2026-11-23.
- [CycloneDX SBOM standard](https://cyclonedx.org/) — OWASP CycloneDX, current. Accessed 2026-11-23.
- [SPDX specification](https://spdx.dev/specifications/) — SPDX, current. Accessed 2026-11-23.
- [NIST SP 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST, 2022. Accessed 2026-11-23.
