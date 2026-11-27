---
title: A03 2025 Software Supply Chain Failures
module: Security Standards and Frameworks
category: OWASP
difficulty: Advanced
tags:
  - owasp
  - top-10
  - supply-chain
  - sbom
  - ci-cd
status: reviewed
created: 2026-11-27
updated: 2026-11-27
sources:
  - https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/
  - https://owasp.org/www-project-dependency-track/
  - https://cheatsheetseries.owasp.org/cheatsheets/Vulnerable_Dependency_Management_Cheat_Sheet.html
---

# A03:2025 Software Supply Chain Failures

> [!info]+ Key idea
>
> Software supply chain failures are compromises in the process of building, distributing, or updating software. This category expands the 2021 vulnerable components category to cover dependencies, build systems, developer tools, and distribution infrastructure.

## Position and Data

A03 is one of the two new categories in the 2025 edition. It expands A06:2021 Vulnerable and Outdated Components. OWASP maps six Common Weakness Enumerations (CWEs) to it and reports the highest average incidence in the data at 5.72%. The maximum incidence is 9.56%. Only 11 related common vulnerabilities and exposures (CVEs) appear, because testing for supply chain compromise is difficult. The average weighted exploit score is 8.17 and the average weighted impact is 5.23, the highest in the list.

The category ranked first in the community survey, with half of respondents placing it at number one. OWASP notes that difficulty in testing explains the low CVE count. The risk is widely considered severe.

Notable CWEs include CWE-1104 Use of Unmaintained Third Party Components, CWE-1329 Reliance on Component That is Not Updateable, CWE-1357 Reliance on Insufficiently Trustworthy Component, and CWE-1395 Dependency on Vulnerable Third-Party Component.

## Why Supply Chain Became a Top Concern

The 2021 category covered vulnerable and outdated components. That framing was useful but narrow. It encouraged teams to run a scanner and patch what it found. Several developments made the narrow view inadequate.

Attackers realized that compromising one vendor can reach many victims at once. A single malicious package update can spread to thousands of applications. A compromised build tool can insert code into signed-looking releases. Developer machines hold tokens that can publish packages, so they became valuable targets. These attacks do not depend on the victim having a known vulnerable component; the component is new and trusted.

The community survey captured this shift. Half of respondents ranked supply chain failures first, even though the contributed data had few mapped CVEs. OWASP accepted the survey result because automated testing is not yet good at finding a compromised build or a malicious update. The category therefore shows how the Top 10 balances data with practitioner judgment.

## Definition and Scope

A software supply chain is the full path by which code reaches a running system. It includes developer workstations, integrated development environments (IDEs) and extensions, source repositories, build servers, continuous integration and continuous delivery (CI/CD) pipelines, artifact repositories, container registries, package managers, and distribution channels.

A supply chain failure is a breakdown or compromise anywhere along that path. The old category focused on a known vulnerability in a component. The new category also covers malicious changes, compromised vendors, tampered build outputs, unmaintained libraries, and weak access control in the pipeline.

Three terms need definition.

- A dependency is a component that the application uses. A direct dependency is declared by the project. A transitive dependency is pulled in by another dependency.
- A Software Bill of Materials (SBOM) is a machine-readable inventory of components and their relationships.
- Provenance is evidence about where an artifact came from and how it was built.

## Root Cause

The root cause is insufficient visibility and control over the chain that produces software.

Teams often track direct dependencies but not transitive ones. A package may pull in dozens of nested packages. A vulnerability in a nested package still runs in production. Without a full inventory, the team cannot know whether it is affected.

Teams also trust the build environment too much. A developer workstation with weak patching, a repository without branch protection, or a CI system that runs untrusted code can inject malicious content. If a single person can write code and promote it to production without oversight, separation of duties is missing.

Patching is often slow. Monthly or quarterly change windows leave systems exposed for days or weeks. Some components are unmaintained, so no patch exists. Some are not updateable because the design locked them in.

Finally, many organizations consume components from untrusted sources. A package downloaded from a website has no signature and no provenance. A compromised vendor can distribute malware through a trusted update channel.

## Attack Surface

The attack surface is the whole ecosystem, not just the deployed application.

- Direct and transitive dependencies in every language and runtime.
- Client-side JavaScript packages and build-time plugins.
- IDE extensions and developer tooling.
- Source repositories, including branch protection, secrets, and backups.
- Build servers and CI/CD configuration.
- Artifact repositories and container registries.
- Infrastructure as code templates and their modules.
- Signed or unsigned update mechanisms.
- Third-party integrations and software as a service (SaaS) connections.
- Container base images and their operating system packages.

A component runs with the privileges of the application. A flaw in a small parsing library can therefore lead to remote code execution in the application process. OWASP cites CVE-2017-5638 in Struts 2 and CVE-2021-44228, known as Log4Shell, as examples.

The 2025 background section cites recent incidents. The 2019 SolarWinds compromise affected about 18,000 organizations through a trusted vendor update. The 2025 Bybit theft was linked to a supply chain attack in wallet software that acted only under a specific condition. The Shai-Hulud npm worm in 2025 seeded malicious package versions, harvested credentials through install scripts, and used found npm tokens to propagate. These examples show that developers and build systems are now primary targets.

## Technical Mechanism

The diagram below shows a build pipeline and the points where an attacker can intervene.

```mermaid
flowchart TD
  DEV["Developer workstation"] --> REPO["Source repository"]
  EXT["Third-party package registry"] --> REPO
  REPO --> CI["CI/CD build server"]
  CI --> ART["Signed artifact with provenance"]
  ART --> REG["Artifact registry"]
  REG --> DEPLOY["Production deployment"]
  ATT1["Malicious dependency"] --> EXT
  ATT2["Stolen developer token"] --> REPO
  ATT3["Weak pipeline permission"] --> CI
  ATT4["Tampered update"] --> REG
  SBOM["SBOM generation"] --> CI
  SCAN["Vulnerability scanning"] --> ART
```

A developer commits code. Third-party packages enter the repository or the build. The CI server builds an artifact. The artifact is signed, scanned, and stored, then deployed. Attackers can enter through a malicious dependency, a stolen developer token, weak pipeline permissions, or a tampered update. SBOM generation and scanning provide visibility at the build stage.

The control points follow the chain. At the workstation, patching and multi-factor authentication matter. At the repository, branch protection and secret scanning matter. At the build server, least privilege and separation of duties matter. At the artifact stage, signing and provenance matter. At deployment, staged rollouts limit the damage if a trusted vendor is compromised.

## Software Bill of Materials in Detail

An SBOM is a structured inventory. It lists component names, versions, suppliers, hashes, and relationships. Two common formats are CycloneDX and SPDX. A useful SBOM includes transitive dependencies, because a nested package is still running code.

The value of an SBOM appears after a new advisory is published. Without one, a team must search every project manually to learn whether it uses the affected version. With one, a tool can match the advisory against stored inventories and produce a list of affected builds in minutes.

SBOMs also support provenance. When paired with a signed artifact, an SBOM states exactly what went into that artifact. A later investigation can determine whether a compromised version was present. This matters because rebuilding a project today may produce a different result than the original build.

Generating an SBOM is only the first step. It must be stored, searchable, and retained for the life of the application. A team should generate one for every release, not just at project start. The inventory script earlier in this note is a toy version of the same idea.

## CI/CD Threats

The build pipeline is a high-value target because it holds the authority to publish software. Common weaknesses include the following.

- A pipeline job runs with broad cloud credentials. A malicious dependency can then steal those credentials during install.
- A repository allows anyone to change build definitions. There is no review and no separation of duties.
- Secrets are stored as plain text in configuration files or passed as ordinary environment values to untrusted steps.
- Artifacts are rebuilt for each environment, so the deployed code is not the code that was reviewed.
- Logs are mutable, so an attacker can hide their activity.
- Build scripts pull tools from unpinned versions, so a compromised release enters automatically.

The defenses mirror the weaknesses. Use least privilege per job, protect branch and pipeline settings with review, use environment-scoped secrets, promote a single immutable artifact, keep tamper-evident logs, and pin tool versions with verification.

## A Local Dependency Inventory Example

The following Python script creates a synthetic dependency inventory and reports entries that are unmaintained or have a known issue. It uses only the standard library.

Purpose: demonstrate a minimal SBOM-style inventory and flag risky dependencies. Prerequisites: Python 3.8 or newer. Dependencies: none. Installation: none. Code validation: `NOT_TESTED` unless run locally.

```python
import json
from pathlib import Path

INV = Path("dependencies.json")

SAMPLE = [
    {"name": "synthetic-parser", "version": "1.2.0", "maintained": True, "advisory": None},
    {"name": "synthetic-render", "version": "0.9.1", "maintained": False, "advisory": None},
    {"name": "synthetic-http", "version": "2.0.3", "maintained": True, "advisory": "SYN-2026-001"}
]

def load():
    if not INV.exists():
        INV.write_text(json.dumps(SAMPLE, indent=2), encoding="utf-8")
    return json.loads(INV.read_text(encoding="utf-8"))

for item in load():
    if not item["maintained"] or item["advisory"]:
        print(f"REVIEW {item['name']} {item['version']}")
```

The `load` function creates a synthetic file on first run. The loop flags any dependency that is unmaintained or has an advisory identifier. Expected output format is one line per flagged component with name and version. Error handling is minimal; a missing key raises an exception. Security considerations: store the inventory in a controlled location, since it reveals the technology stack. Limitations: the sample data is invented and the script does not contact any advisory source. Testing method: run twice; the second run should produce the same two REVIEW lines.

## A Local CI Hardening Example

The second example shows pipeline settings that enforce integrity.

```yaml
pipeline:
  require_two_reviewers: true
  protect_default_branch: true
  secrets_from_environment: true
build:
  sign_artifacts: true
  generate_sbom: true
  sbom_format: "CycloneDX"
  immutable_artifacts: true
deploy:
  staged_rollout: true
  verify_signature: true
```

Two reviewers and branch protection enforce separation of duties. Secrets come from the environment, not from files. The build signs artifacts, generates a CycloneDX SBOM, and treats artifacts as immutable. Deployment verifies signatures and uses staged rollouts.

Expected output is a pipeline decision, not printed text. Limitations: real runners need specific plugin configuration. Testing method: check that each setting maps to a control point in the diagram.

## Patching and Maintenance

A patch process needs both speed and evidence. OWASP recommends a risk-based, timely approach rather than a fixed monthly window for critical issues. A severe vulnerability with a public exploit should be patched or virtually patched immediately. A low-severity issue in an internal tool can wait for the next cycle.

Testing compatibility is part of the process. A team that refuses to upgrade because something might break is accumulating risk. The fix is a local test suite that gives confidence in the upgrade. If a component cannot be patched, consider a virtual patch: a rule in a firewall or web application firewall that blocks the known attack pattern while the underlying issue remains.

Unmaintained components need a decision. If no security patches are released, the team should migrate to an alternative. If migration is not possible, isolate the component, restrict its inputs, and document the accepted risk. Leaving it in place without a decision is the worst option.

## Trusted Sources and Signing

A signature is a cryptographic proof that an artifact came from a known publisher and was not changed. Package managers such as npm and Maven can verify signatures for many packages. Container registries can store signed images. Build systems can sign their outputs. A verifier checks the signature against a trusted key before using the artifact.

Signing solves one part of the problem. It does not prove that the publisher was honest or that the published code is safe. A compromised vendor can sign malicious code with its legitimate key. That is why OWASP also recommends provenance, review, and staged rollouts. Provenance records where and how an artifact was built. A verifier can check that the artifact came from the expected repository and build system.

For a higher-risk organization, an internal known-good repository is worthwhile. The organization vets packages once and serves them internally. Developers cannot accidentally fetch a typosquatted package from a public registry. Typosquatting is the practice of publishing a package with a name similar to a popular one, hoping for a typing mistake.

Pinned versions matter too. A build that always fetches the latest version can change without any commit to the project. Pin the version and the hash. Update deliberately through a reviewed change.

## Incident Patterns

Supply chain incidents follow a few repeatable shapes. Recognizing the shape helps a team respond.

In a vendor compromise, an attacker breaks into a supplier and inserts malicious code into a legitimate release. Customers install it because they trust the supplier. SolarWinds is the canonical example. The defense is provenance, signing, and behavioral monitoring that notices unexpected outbound connections from a trusted component.

In a package typosquat, an attacker publishes a similarly named package. A developer installs the wrong name. The defense is an internal repository and careful review of new dependencies.

In a malicious update script, a package runs code during installation. The code reads environment variables and sends them to an external server. The defense is to review install scripts, restrict network access from build jobs, and keep credentials out of environment variables visible to install steps.

In a self-propagating worm, malware uses found credentials to publish more malicious versions. Shai-Hulud in 2025 followed this pattern. The defense is short-lived tokens, multi-factor authentication for publishing, and rapid revocation capability.

A response plan should assume that a trusted component may become malicious. Keep the SBOM so affected builds can be found. Keep the ability to rebuild from a known-good commit. Keep staged rollouts so a malicious update can be stopped before reaching all systems.

## Metrics and Evidence

Useful metrics measure visibility and speed. What share of builds have an SBOM? What share of artifacts are signed and verified? How long does it take to determine whether a newly published advisory affects a deployed application? What share of dependencies are maintained? How many exceptions to the patch policy are open?

Evidence comes from the tools. Store SBOMs next to artifacts. Store signature verification results in deployment logs. Record patch decisions with dates and owners. Keep copies of advisory notifications and the triage outcome. An auditor can then see that the process works rather than trusting a statement.

Avoid metrics that reward the wrong behavior. Counting vulnerabilities found encourages broad scanning without fixing. Counting scan passes encourages disabling rules. Measure time to remediate and coverage of inventory instead.

## Detection

Detection starts with inventory. Generate an SBOM for every build. Include transitive dependencies. Store SBOMs with the artifact so a later advisory can be matched against a historical build.

Monitor advisory sources such as the National Vulnerability Database (NVD), Common Vulnerabilities and Exposures, Open Source Vulnerabilities, and vendor registries. Software composition analysis tools compare the inventory against those sources. [[31-Dependency-Check|Dependency-Check]] and [[41-Dependency-Scanning|dependency scanning]] cover this in detail.

Watch for signals of compromise in the pipeline. Unexpected new dependencies, install scripts that run network commands, sudden changes to build configuration, and artifacts that differ from their source commit all deserve investigation. Tamper-evident logs help reconstruct what happened.

Detection also covers unmaintained components. A library with no release for several years may still work, but no one will patch it. Track maintenance status and plan migration.

## Testing in a Local Lab

Keep all tests local.

1. Build a small local project with one direct dependency that has a transitive dependency.
2. Generate an SBOM and confirm both entries appear.
3. Introduce a synthetic advisory into the local inventory and confirm the script flags it.
4. Check that the pipeline requires two reviewers for a change to build settings.
5. Confirm secrets are read from environment variables and not present in tracked files.
6. Sign a local artifact and verify the signature before deployment.
7. Perform a staged rollout to a local container and confirm the previous version can be restored.

Record evidence at each step. Evidence is what turns a control into an auditable fact.

## Mitigation and Controls

OWASP recommends a patch management process and a change management process.

Patch management should centrally generate SBOMs, track transitive dependencies, remove unused components, continuously inventory versions, monitor advisory sources, obtain components only from official sources over secure links, prefer signed packages, choose versions deliberately, monitor for unmaintained components, update developer tooling, and use staged rollouts.

Change management should track CI/CD settings, code repositories, sandbox areas, developer IDEs, SBOM tooling, logging systems, third-party integrations, artifact repositories, and container registries.

Hardening should include the following.

- Enable multi-factor authentication and least privilege on the code repository.
- Do not check secrets into source control. Protect branches and keep backups.
- Patch and monitor developer workstations.
- Enforce separation of duties and access control in the build server.
- Sign builds and use environment-scoped secrets and tamper-evident logs.
- Ensure integrity through provenance, signing, and time stamping.
- Promote artifacts rather than rebuilding for each environment.
- Manage infrastructure as code through pull requests and version control.

## CWEs and Mapped Controls

| CWE | Weakness | Primary control |
|---|---|---|
| CWE-447 | Use of obsolete function | Upgrade or replace deprecated APIs |
| CWE-1035 | Using components with known vulnerabilities | Continuous vulnerability scanning |
| CWE-1104 | Unmaintained third-party components | Maintenance tracking and migration plan |
| CWE-1329 | Component that is not updateable | Design for replaceability |
| CWE-1357 | Insufficiently trustworthy component | Trusted sources and provenance checks |
| CWE-1395 | Vulnerable third-party component | Patch management and SBOM |

These weaknesses map to ASVS V15 Secure Coding and Architecture and to NIST Special Publication 800-218.

## Separation of Duties

Separation of duties means that no single person can move code from a workstation to production without another person's involvement. It is a control against both malicious insiders and honest mistakes. In a supply chain context, it applies to repository changes, pipeline configuration, artifact promotion, and production deployment.

A practical implementation uses branch protection, required reviews, and distinct roles. A developer can open a change but cannot merge it into the default branch alone. A build system can produce artifacts but cannot deploy them to production without an approved promotion step. An operator can deploy but cannot alter the build definition.

This model sometimes feels slow. The cost is small compared with a compromised release. Automation preserves speed: once a change passes review and automated gates, promotion can proceed without meetings. The human decision is concentrated where it matters, at the point of trust.

## Key Takeaways

The following points are worth keeping after the detail has faded.

First, software supply chain failures is a root cause, not a single bug. A fix that applies only to the code that produced a finding will not protect the next feature. A fix that changes a policy, a shared component, or a design rule protects every path that uses it.

Second, every decision has a location. The server makes it at a trust boundary. A client cannot be trusted with a security decision, because the attacker controls the client. This rule explains why the mechanisms in this note belong in server-side code and configuration.

Third, a control without evidence is an assertion. Requirements, threat models, test matrices, and alert rules are the records that show a control exists. Reviewers and auditors work from records, not from confidence.

Fourth, detection and response are part of the design. A preventive control can fail. A log that records the failure and an alert that triggers a response turn a silent failure into a visible event. This is why the logging category and this topic often appear together in a review.

Fifth, risk depends on context. The same weakness in a local lab exercise and in a payment service has different consequences. Use the category guidance to structure thinking, then apply the organization's own data classification and exposure to set priority.

## Common Audit Findings

Reviews of software supply chain failures commonly produce the following observations.

A policy exists in a document but not in code. The team can describe the rule but cannot show where it is enforced. The remedy is to express the rule in a shared component.

A control covers one environment but not another. Development and staging are hardened while production drifts, or the reverse. The remedy is automated deployment from one baseline.

A test checks the happy path only. The negative case that matters most is never exercised. The remedy is a matrix with explicit expected results for each actor.

An exception has no owner or expiry. What began as a temporary workaround becomes permanent. The remedy is an exception register with review dates.

An alert exists but no playbook explains the response. The alert arrives and is ignored. The remedy is a use case with an action.

Each observation is process-level. Technical fixes alone will not prevent recurrence.

## Review Questions

1. What asset does this note help protect, and where does its data cross a trust boundary?
2. Which decision must the server make at that boundary?
3. What happens if the decision code fails or is unavailable?
4. What record proves that the decision was made correctly on the last release?
5. Which test would catch a regression introduced by a harmless-looking refactor?
6. How would an attacker automate an attack against this boundary?
7. What would you change first with a one-week budget and a two-person team?

## How to Practise

Use a local application and synthetic data. Start by drawing the relevant part of the architecture. Mark the boundary. Write the policy in one sentence. Implement the smallest control that enforces it. Write a test that fails without the control. Add a log event for the decision. Run the test after a deliberate regression.

Repeat the exercise with a second actor who has different permissions. Most controls that look correct with one actor fail with two. This is the cheapest way to find the gap before an attacker does.

Keep the artifacts in version control with the code. A note in a chat message disappears. A requirement, a test, and a log event survive.

Related notes: [[12-A08-2025-Software-or-Data-Integrity-Failures|A08]], [[31-Dependency-Check|Dependency-Check]].

## Common Mistakes

- Tracking only direct dependencies and ignoring transitive ones.
- Scanning once instead of continuously.
- Downloading packages from unofficial websites.
- Giving every pipeline job broad credentials.
- Rebuilding separately for each environment instead of promoting one signed artifact.
- Rolling out to all systems at once when a vendor may be compromised.
- Assuming a small CVE count means low risk.

## Relationship to Other Notes

A03 expands the old vulnerable components category and overlaps with [[12-A08-2025-Software-or-Data-Integrity-Failures|A08]], which covers integrity checks at a lower level. It connects to [[02-Secure-Development-Lifecycle|the secure development lifecycle]] through build gates and to [[15-Top-10-2021-to-2025-Comparison|the comparison note]] through the category rename.

## Summary

Software supply chain failures are now a top concern. The category covers dependencies, build systems, distribution, and developer tooling. The core defenses are a complete SBOM, continuous advisory monitoring, trusted sources, signed artifacts, separation of duties, and staged rollouts.

## References

- [OWASP Top 10 2025: A03 Software Supply Chain Failures](https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/) — OWASP Top 10 Team. Accessed 2026-11-27.
- [OWASP Dependency-Track](https://owasp.org/www-project-dependency-track/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP CycloneDX](https://owasp.org/www-project-cyclonedx/) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Vulnerable Dependency Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerable_Dependency_Management_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [OWASP Dependency Graph SBOM Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Dependency_Graph_SBOM_Cheat_Sheet.html) — OWASP Foundation. Accessed 2026-11-27.
- [NIST Special Publication 800-218 Secure Software Development Framework](https://csrc.nist.gov/publications/detail/sp/800-218/final) — NIST. Accessed 2026-11-27.
- [National Vulnerability Database](https://nvd.nist.gov) — NIST. Accessed 2026-11-27.
