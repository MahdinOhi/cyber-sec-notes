---
title: OWASP Dependency-Check
module: Security Standards and Frameworks
category: API Security and Projects
difficulty: Intermediate
tags:
  - owasp
  - dependency-check
  - sca
  - supply-chain
  - automation
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/www-project-dependency-check/
  - https://github.com/jeremylong/DependencyCheck
---

# OWASP Dependency-Check

> [!info]+ Key idea
>
> Dependency-Check is a software composition analysis tool. It inventories the libraries an application uses and reports publicly known vulnerabilities in those libraries.

## Introduction

OWASP Dependency-Check is a Software Composition Analysis (SCA) tool suite. The official project description says it identifies project dependencies and checks whether there are any known, publicly disclosed vulnerabilities. Modern applications are assembled from third-party packages. A typical web service may include hundreds of libraries. If one of them has a published vulnerability, the application inherits that risk even when its own code is correct.

Dependency-Check was created after the OWASP Top 10 2013 added a category for using components with known vulnerabilities. The project documentation references the paper "Unfortunate Reality of Insecure Libraries" by Jeff Williams and Arshan Dabirsiaghi, which explains why shipped libraries are often insecure.

The current relevance is higher than ever. In the OWASP Top 10 2025, the corresponding risk is [[07-A03-2025-Software-Supply-Chain-Failures]], which expands the older vulnerable-components category. Dependency-Check addresses one part of that risk: known vulnerable versions of identified components. It does not detect malicious code inserted into a build, and it does not verify the integrity of every transitive dependency by itself.

## Version and Project Status

The official OWASP project page lists version 13.0 as the latest release of Dependency-Check. The project is written in Java, licensed under the Apache License 2.0, and classified as a supply-chain project. It is an OWASP flagship project.

> [!important]+ Check the installed version
>
> Command flags, report schemas, and supported analyzers change between releases. Run `dependency-check.sh --version` and `dependency-check.sh --help` on your installed copy before building automation. This note describes the general design; verify exact flags locally.

## Architecture and How It Works

Dependency-Check follows a pipeline: analyze files, collect evidence, identify a component, look up vulnerabilities, and write a report.

```mermaid
flowchart TD
  A["Target files and build descriptors"] --> B["Analyzers"]
  B --> C["Evidence collected"]
  C --> D["CPE identification"]
  D --> E["CVE lookup from data sources"]
  E --> F["Report with findings"]
  F --> G["Suppress false positives"]
  G --> H["CI decision and remediation"]
```

The diagram shows the flow. The input is a set of files, such as JAR archives, package manifests, or lock files. Analyzers inspect those files and produce evidence. Evidence is used to identify a Common Platform Enumeration (CPE), which is a standardized identifier for a product and version. If a CPE is found, the tool looks up associated Common Vulnerabilities and Exposures (CVE) entries and writes them to a report. A suppression step removes findings that have been reviewed and accepted.

### Analyzers and Evidence

An analyzer is a component that understands a particular technology. The documentation states that the core engine contains a series of analyzers that inspect project dependencies and collect pieces of information about them. That information is called evidence.

Evidence may include a package name, a version string, a vendor string, a file name, or a hash. A single piece of evidence is weak; several agreeing pieces are strong. The tool combines evidence to identify a CPE with a confidence score.

### CPE and CVE

A Common Platform Enumeration (CPE) is a structured name for an IT product. A CPE can identify a vendor, product, and version. A Common Vulnerability and Exposure (CVE) entry is a publicly disclosed vulnerability record with an identifier such as CVE-2024-00000. Dependency-Check maps identified CPEs to CVE records from its data sources.

It is important to understand that the mapping is probabilistic. A wrong CPE produces a false positive or a false negative. This is why evidence quality and manual review matter.

### Data Sources

The documentation states that Dependency-Check automatically updates itself using National Vulnerability Database (NVD) data feeds hosted by the National Institute of Standards and Technology. It also uses third-party services and data sources for specific technologies, including the NPM Audit API, the OSS Index, RetireJS, and Bundler Audit.

> [!warning]+ Initial update can be slow
>
> The official documentation warns that the initial data download may take ten minutes or more. It also states that running the tool at least once every seven days downloads only a small JSON file to keep the local copy current. Plan for this in CI: warm the cache before relying on scan results.

## Installation and Basic Use

Dependency-Check runs on a machine with a Java runtime. The command-line distribution provides shell scripts for Linux and macOS and a batch script for Windows. Plugins exist for Maven, Gradle, Ant, Jenkins, and other build systems.

The following commands are illustrative. Run them only against a local project or an authorized lab repository.

```bash
dependency-check.sh --version
dependency-check.sh --help
```

Explanation: the first command prints the installed version. The second lists supported flags. Use them before running a scan, because flag names vary between releases.

```bash
dependency-check.sh \
  --project "local-lab-app" \
  --scan "./target" \
  --format HTML \
  --format JSON \
  --out "./reports/dependency-check"
```

Explanation of each part:

- `--project` sets a human-readable name for the report. Use a synthetic name in a lab.
- `--scan` names the path to inspect. Point it at build output or a dependency directory in your own project.
- `--format` selects an output format. Repeating it produces multiple reports. Common formats include HTML, JSON, and XML.
- `--out` names the directory for generated reports.

Expected output format: one or more report files in the output directory, plus console progress messages during NVD updates. This note does not print invented findings. The HTML report lists dependencies, identified CPEs, and vulnerabilities with severity. The JSON report is structured for automation.

Error handling: a failed data update may leave the report with stale data. Check the console messages and the scan info section of the report for the data timestamp. Limitations: a scan is a point-in-time check. A new CVE published after the scan will not appear until data is refreshed and the scan is repeated.

> [!tip]+ Warm the cache in CI
>
> Run the tool on a schedule with a persistent cache directory. Developer builds then use cached NVD data and finish quickly. Do not disable updates permanently, or findings will age.

## Build Tool Integration

Dependency-Check can run inside a build. The following Maven configuration is a minimal illustrative example. Place it in your project's `pom.xml` in a local lab only.

```xml
<plugin>
  <groupId>org.owasp</groupId>
  <artifactId>dependency-check-maven</artifactId>
  <version>REPLACE_WITH_INSTALLED_VERSION</version>
  <executions>
    <execution>
      <goals>
        <goal>check</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <failBuildOnCVSS>7</failBuildOnCVSS>
  </configuration>
</plugin>
```

Explanation: the `check` goal runs the analysis during the build. The `failBuildOnCVSS` setting causes the build to fail when a vulnerability score reaches the given threshold. The version placeholder is intentional; select a version that matches your installed toolchain and verify it against official release notes.

Security considerations: a build that fails on every low-severity finding will be bypassed. Choose a threshold that the team can act on, and maintain a suppression file for reviewed false positives. Limitations: build plugins depend on the build tool and its network access. Offline builds need a pre-populated data cache.

A CI stage might look like this in YAML.

```yaml
sca-job:
  stage: verify
  script:
    - dependency-check.sh --project local-lab --scan ./target --format JSON --out ./reports
    - python scripts/parse_dependency_report.py ./reports/dependency-check-report.json
  artifacts:
    paths:
      - ./reports/
```

Explanation: the first command produces a JSON report. The second runs a local parser described below. The artifacts block preserves the report for review. Use a protected environment for any registry credentials; never place them in the YAML. Code status: NOT_TESTED.

## Practical Use: Parsing a Report with Python

The following script reads a JSON report and prints a short line for each dependency with findings. It uses synthetic data and the standard library.

Purpose: extract vulnerability identifiers and severities from a Dependency-Check JSON report.
Prerequisites: Python 3.9 or later and a JSON report produced by the installed tool. Dependencies: standard library only. Installation: none.

Synthetic sample of the part of the report structure that the script uses:

```json
{
  "projectName": "local-lab-app",
  "dependencies": [
    {
      "fileName": "sample-library-1.0.jar",
      "vulnerabilities": [
        {"name": "CVE-2026-00001", "severity": "HIGH"},
        {"name": "CVE-2026-00002", "severity": "LOW"}
      ]
    },
    {
      "fileName": "clean-library-2.3.jar",
      "vulnerabilities": []
    }
  ]
}
```

```python
import json
from pathlib import Path

def summarize(path: Path) -> None:
    data = json.loads(path.read_text(encoding="utf-8"))
    for dependency in data.get("dependencies", []):
        findings = dependency.get("vulnerabilities", [])
        if not findings:
            continue
        name = dependency.get("fileName", "unknown")
        identifiers = ", ".join(item.get("name", "?") for item in findings)
        severities = ", ".join(item.get("severity", "?") for item in findings)
        print(f"{name}: {identifiers} [{severities}]")

if __name__ == "__main__":
    summarize(Path("dependency-check-report.json"))
```

Explanation: `json.loads` parses the local report. The script skips dependencies with no findings, then prints the file name, the vulnerability identifiers, and their severities. The sample CVE identifiers are synthetic and must not be treated as real records.

Expected output format: one line per affected dependency, such as `sample-library-1.0.jar: CVE-2026-00001, CVE-2026-00002 [HIGH, LOW]`. This note does not claim that the script was executed. Error handling: invalid JSON raises `json.JSONDecodeError`; a missing file raises `FileNotFoundError`. Limitations: the script does not sort by severity, does not apply suppressions, and does not check the data timestamp. Extend it before using it as a build gate.

Testing method: save the synthetic JSON above as `dependency-check-report.json`, run the script, and confirm that only the dependency with findings is printed. Code status: NOT_TESTED in this environment.

## Interpreting Results

A report is a starting point, not a verdict. Review each finding with four questions.

1. Is the CPE correct? A wrong product identification produces a false positive.
2. Is the vulnerable version actually used? A library may be present in a build artifact but never loaded.
3. Is the vulnerable code path reachable? A vulnerability in an unused function may not be exploitable in your application.
4. Is there a fix or a compensating control? Upgrade, remove the dependency, or apply a control that limits exposure.

Record the answer for each finding. A suppression without a reason is a hidden risk. A good suppression file entry includes the component, the CVE, the reviewer, the date, and the justification.

> [!important]+ Severity is context
>
> A critical score in a library you do not call is less urgent than a moderate score in a login path. Combine the published severity with reachability and data sensitivity. See `08-Penetration-Testing/Vulnerability-Analysis/` for severity reasoning; use path text for that cross-domain reference.

## False Positives, False Negatives, and Limits

Dependency-Check has known limits that a responsible team must document.

- Identification depends on evidence. Missing or ambiguous evidence can produce a wrong CPE.
- Public vulnerability data is incomplete. Not every flaw has a CVE record.
- The tool checks known vulnerable versions. It does not find zero-day flaws or malicious changes introduced in your build pipeline.
- Some technology-specific data sources need network access and may have rate limits.
- Transitive dependencies can be missed if the build descriptor does not expose them.
-reports reflect the data snapshot at scan time.

These limits connect to [[07-A03-2025-Software-Supply-Chain-Failures]]. Dependency scanning addresses one slice of supply-chain risk. A complete program also needs provenance, integrity checks, build hardening, and vendor review. See [[30-SAMM]] for the process view.

## Security and Operational Considerations

Run scans in a controlled environment. The tool downloads vulnerability data over the network, so the build agent needs outbound access. Do not store registry credentials in plain text. Use environment variables or a secret store.

Be careful with report distribution. A JSON or HTML report can reveal internal package names and file paths. Treat it as internal documentation. Redact it before sharing externally.

Schedule scans on a regular cadence as well as on code changes. A dependency that was safe last week may have a published CVE today. This is why a nightly scan matters even when no code changed.

## Data Management and Update Strategy

The quality of a scan depends on the quality of the data behind it. The official documentation warns that the first download of NVD data may take ten minutes or more. It also states that running the tool at least once every seven days keeps the local copy current with a small JSON download. This behaviour has practical consequences.

In a developer workstation, run a warm-up scan once and keep the data directory between runs. In continuous integration, mount a persistent cache so that every job does not repeat the initial download. If your CI workers are ephemeral, schedule a dedicated warm-up job that populates a shared cache.

Check the data timestamp in every report. A report produced from a week-old snapshot can miss a newly published CVE. This is not a flaw in the tool; it is a property of point-in-time scanning. Record the timestamp in your evidence so that a reviewer knows what the scan could have seen.

> [!warning]+ Stale data looks identical to clean data
>
> A report with zero findings may mean "no known vulnerabilities" or "the update failed". Always inspect scan metadata before trusting an empty result. This is one of the most common false assurances in automated scanning.

The third-party data sources also have lifecycle rules. Technology-specific analyzers may call external services with their own rate limits and availability. A scan can complete with partial data if a source is unavailable. Read the log output for warnings about failed sources.

## Suppression Workflow

A suppression is a documented decision not to act on a finding. Suppressions are necessary because automated identification is imperfect. They are also dangerous, because a suppression can hide a real problem if it is applied carelessly.

A sound suppression workflow has five steps.

1. A reviewer confirms the CPE and the affected version.
2. The reviewer checks whether the vulnerable code path is reachable in this application.
3. The reviewer decides whether to upgrade, mitigate, or accept the risk.
4. The decision is written into a suppression file with a reason, a reviewer, and a date.
5. The suppression is reviewed periodically, especially after an upgrade.

The last step is often forgotten. A suppression written for version 1.0 of a library may be meaningless after an upgrade to version 2.0. When the component changes, the suppression must be re-evaluated.

| Suppression field | Purpose |
|---|---|
| Component or CPE | Identifies what is suppressed |
| CVE identifier | Identifies the specific finding |
| Reason | Records why the risk is accepted or the finding is false |
| Reviewer and date | Creates accountability |
| Expiry or review date | Forces periodic reassessment |

Do not suppress a finding simply because it is old. Age does not reduce exploitability. Do not suppress a finding because a fix would be inconvenient. That is a risk acceptance decision and needs an owner.

## Integrating SCA into Secure Development

Dependency scanning belongs in several places in the lifecycle, not only at release. The following table shows where it fits.

| Stage | Activity | Outcome |
|---|---|---|
| Selection | Review a proposed library before adoption | Avoid known-bad components early |
| Development | Run a local scan before committing a dependency change | Fast feedback for the developer |
| Build | Run a scan with a severity gate in CI | Prevent a high-risk release |
| Operations | Run scheduled scans on deployed inventories | Catch newly published CVEs |
| Incident response | Query the inventory when a new CVE is announced | Rapid impact assessment |

Notice that the last row depends on inventory. If you do not know which libraries are deployed, you cannot answer "are we affected?" quickly. Dependency-Check reports are therefore useful outside development, as input to an application inventory.

This pattern connects to [[30-SAMM]]. A team that scans only when someone remembers has a low-maturity Security Testing practice. A team that scans on every build and on a schedule has a repeatable capability.

## Worked Review Example

Consider a finding that reports a high-severity CVE in a JSON parsing library. The review proceeds as follows.

First, confirm identification. The report names a CPE with a vendor, product, and version. Check the manifest in your project and confirm that the version matches. If the report identified a different product with a similar name, the finding is a false positive.

Second, confirm presence. A library can appear in a build artifact without being loaded at runtime. Check the dependency tree or the deployed package list. If the library was removed in a later build, the finding applies to the old artifact only.

Third, confirm reachability. If the vulnerable function is a parser for a format your application never accepts, an attacker cannot trigger it through your interface. Record that reasoning. Reachability is context-specific evidence, not a guess.

Fourth, decide. If the library is present and reachable, upgrade to a fixed version and rerun the scan. If no fix exists, apply a compensating control such as strict input limits or removing the feature. If neither is possible, accept the risk with an owner and a review date.

> [!note]+ Upgrade carefully
>
> Upgrading a dependency can change behaviour and introduce new dependencies. Run your functional tests and the scan again after an upgrade. A scan that is clean but a broken application is not a successful remediation.

## Advanced Topics

Large organizations need more than a single scan. They maintain a central inventory, aggregate reports, and track remediation across teams. A practical approach is to publish JSON reports to a shared store, parse them into a database, and produce a dashboard of findings by severity and age. The parser shown earlier is the first step toward that system.

Another advanced topic is policy. Instead of a single CVSS gate, define policies by ecosystem, by severity, and by whether a fix is available. A policy might fail the build only for high-severity findings that have a known fix, while tracking the rest as warnings. This reduces pressure to suppress findings that cannot be fixed.

False negative analysis also matters. Take a sample of components that the tool reports as clean and verify their versions against an independent source. If the identification confidence is low, improve the evidence by adding build descriptors or metadata to the scan target.

## Common Operational Mistakes

The following mistakes appear often in teams adopting SCA.

1. Scanning only the application code and not the build output. Many analyzers work best on packaged artifacts and manifests.
2. Running the tool with updates disabled forever. This produces reports that look clean but are based on old data.
3. Failing the build on every finding. Teams respond by disabling the check entirely.
4. Treating a suppression as permanent. Components and their risk context change.
5. Ignoring transitive dependencies. A direct dependency may be safe while a nested one is vulnerable.
6. Publishing reports without redaction. Reports can reveal internal paths and package names.
7. Assuming that a clean report proves supply-chain security. The tool covers known vulnerable versions, not malicious build changes.

Each mistake has a simple countermeasure: verify the target path, refresh data, gate on actionable thresholds, review suppressions, inspect the full dependency tree, restrict report access, and combine SCA with other assurance activities.

## Working with Large Codebases

Large repositories produce large reports. Split scans by deployable artifact rather than scanning the whole repository in one job. A monorepo with ten services should produce ten reports, each tied to the artifact that ships. This makes ownership clear and prevents one team's findings from hiding another team's.

Aggregate the reports afterwards for a portfolio view. A central dashboard can show findings by severity, by team, and by age. Keep the raw reports available, because an aggregate number cannot explain why a finding was accepted.

Scan container images as well as build output. An image may contain packages installed by the base image rather than by the application manifest. Those packages never appear in a source scan. This is a common blind spot in containerized deployments.

## Explaining Findings to Stakeholders

A technical report is not useful to a manager who must decide whether to fund an upgrade. Translate the finding into a short business statement. Name the component, the exposure, and the action. Avoid a raw score as the only message.

A score describes a property of the vulnerability record. It does not describe your exposure. A high score in an unused library is a smaller problem than a moderate score in a login path. Explain reachability in plain language and say what evidence supports it.

> [!tip]+ Lead with the decision
>
> State the requested action first, then the evidence. A reviewer who sees the decision immediately can ask better questions than one who reads a score and wonders what to do.

## Summary

Dependency-Check turns an invisible risk into a visible report. It works best when data is fresh, findings are reviewed with reachability in mind, and suppressions are documented. It is one part of supply-chain assurance, not the whole program.

## References

- [OWASP Dependency-Check Project](https://owasp.org/www-project-dependency-check/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Dependency-Check GitHub Repository](https://github.com/jeremylong/DependencyCheck) — OWASP and project maintainers. Accessed 2026-11-27.
- [OWASP Dependency-Check Documentation](https://jeremylong.github.io/DependencyCheck/) — Project documentation. Accessed 2026-11-27.
- [NVD Data Feeds](https://nvd.nist.gov/developers/vulnerabilities) — NIST. Accessed 2026-11-27.
- [MITRE CVE](https://cve.mitre.org/) — MITRE Corporation. Accessed 2026-11-27.
- [NIST Common Platform Enumeration](https://nvd.nist.gov/products/cpe) — NIST. Accessed 2026-11-27.
- [OWASP Top 10 2025](https://owasp.org/www-project-top-ten/) — OWASP. Accessed 2026-11-27.
