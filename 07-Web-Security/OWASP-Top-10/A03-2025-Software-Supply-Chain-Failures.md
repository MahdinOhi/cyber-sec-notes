---
title: A03 2025 Software Supply Chain Failures
aliases:
  - A03 Software Supply Chain Failures
  - Software Supply Chain Failures
tags:
  - web-security
  - owasp
  - supply-chain
  - dependencies
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# A03:2025 Software Supply Chain Failures

Software Supply Chain Failures is one of the two new categories in the 2025 OWASP Top 10. It expands A06:2021 Vulnerable and Outdated Components. The new scope covers compromises across dependencies, build systems, and distribution infrastructure. OWASP reports only five Common Weakness Enumerations (CWEs) and low measured occurrence, but the highest average exploit and impact scores from CVEs. This note explains why, and how to defend the chain.

> [!info]+ Key idea
>
> Modern applications are assembled, not written from scratch. A supply chain failure occurs when a dependency, build step, or distribution path is compromised. In 2025 this is a top-tier risk because one poisoned component can affect thousands of systems at once.

## Fundamentals

### What the software supply chain is

The software supply chain is the full path that turns source code into running software. It includes:

1. Dependencies such as libraries, frameworks, and operating system packages.
2. The tools that build the code, such as compilers and package managers.
3. The build system itself, including scripts and continuous integration runners.
4. The artifacts produced, such as container images and packages.
5. The distribution infrastructure, such as registries and update servers.
6. The consumer who installs and runs the artifact.

A failure at any point can inject malicious behavior or expose a known weakness. A vulnerable library is the simplest case. A compromised build runner is the deepest case.

> [!important]+ Verified fact
>
> A03:2025 is an expansion of A06:2021 Vulnerable and Outdated Components, not a minor rename. OWASP broadened the scope to include compromises in the entire ecosystem of dependencies, build systems, and distribution infrastructure. See [[OWASP-Top-10-2021-to-2025-Comparison]].

### Why the category is hard to measure

OWASP notes that A03 has few occurrences in the collected data. It attributes this to challenges in testing. Automated application scanners are good at finding a missing header or a SQL injection pattern. They are poor at proving that a build pipeline was tampered with or that a transitive dependency came from a compromised maintainer account. The community survey strongly favored this category, and it holds the highest average exploit and impact scores from CVEs. Low detection count does not mean low danger.

### Key terms

- SBOM (Software Bill of Materials, a list of components in a software artifact).
- Provenance (verifiable evidence of where and how an artifact was built).
- SLSA (Supply-chain Levels for Software Artifacts, a framework for build integrity).
- Lockfile (a file that pins exact dependency versions and hashes).
- Typosquatting (publishing a malicious package with a name similar to a popular one).
- Dependency confusion (tricking a build into fetching an internal package from a public registry).
- Transitive dependency (a dependency of a dependency).

## Technical internals

### Where compromise enters

The diagram below traces a build and marks the points where an attacker can interfere.

```mermaid
flowchart TD
  Dev["Developer workstation"] --> Src["Source repository"]
  Src --> CI["Continuous integration runner"]
  Reg["Public package registry"] --> Dep["Dependency resolution"]
  Dep --> CI
  CI --> Build["Build and test"]
  Build --> Artifact["Signed artifact"]
  Artifact --> Store["Artifact registry"]
  Store --> Deploy["Production deployment"]
  Dev --> Risk1["Malicious commit or stolen token"]
  Reg --> Risk2["Typosquatting or compromised package"]
  CI --> Risk3["Poisoned runner or script"]
  Store --> Risk4["Tampered update or image"]
```

Each risk arrow is a real attack path. A stolen developer token can push a malicious commit. A typosquatted package can be installed by a mistyped name. A poisoned runner can alter code after review. A tampered image can replace a trusted artifact at distribution time. Defenses must cover all four points.

### Vulnerable components versus supply chain compromise

A vulnerable component has a known weakness, often tracked as a CVE. The fix is to upgrade or patch. A supply chain compromise is different. The component may look legitimate and pass tests while carrying malicious code. The fix requires verifying origin and integrity, not only checking version numbers.

A03:2025 covers both. The older A06:2021 focused mainly on known vulnerable and outdated components. The 2025 expansion adds build and distribution concerns. This is why a simple dependency scanner is necessary but not sufficient.

### Lockfiles and hashes

A lockfile records the exact version and integrity hash of every dependency. Without one, a build may fetch a newer version that was published after review. With one, the build reproduces the same tree. Package managers such as npm, pip, and Go modules support lockfiles or checksum databases. Verify that the lockfile is committed and that builds run in a mode that refuses to modify it.

Hashes protect against a registry serving different bytes for the same version. When the package manager compares the downloaded archive to the recorded hash, a mismatch fails the build. This is a simple and strong control.

### Signing and provenance

Signing adds a cryptographic link between an artifact and its builder. Provenance records the build inputs, steps, and environment. A consumer can verify that an artifact came from the expected repository and build system. SLSA defines levels of increasing assurance, from basic provenance to hermetic, reproducible builds.

Reproducible builds produce identical bytes from the same source. They make tampering visible because an independent builder can compare outputs. Achieving reproducibility takes effort but gives strong evidence.

## Security analysis

### Threat model

The attacker may be a malicious maintainer, a credential thief, or a compromised build service. Prerequisites vary. Typosquatting needs only a developer typo. Dependency confusion needs an internal package name that exists publicly. A build runner attack needs access to the continuous integration environment. A registry attack needs control of a distribution channel.

The attack surface is broad because modern applications have hundreds of transitive dependencies. A direct dependency may be trusted while a deep transitive one is not.

### Impact

- Remote code execution through a compromised library.
- Theft of secrets exposed during the build.
- Injection of malicious code that passes review because it enters after review.
- Distribution of poisoned updates to many consumers.
- Loss of trust and costly incident response across an ecosystem.

### Detection

1. Generate and review an SBOM for every release.
2. Scan dependencies for known CVEs with tools such as OWASP Dependency-Check, npm audit, or pip-audit.
3. Check that lockfiles are committed and unchanged in builds.
4. Monitor registry namespaces for typosquats of your package names.
5. Verify signatures and provenance before deployment.
6. Review continuous integration scripts and runner permissions.
7. Alert on unexpected new dependencies in a pull request.

> [!warning]+ Safety boundary
>
> Use dummy packages and local registries in a lab. Do not install untrusted packages on a production host. Never publish a test package to a public registry.

### Prevention principles

1. Minimize dependencies and remove unused ones.
2. Pin versions and commit lockfiles with integrity hashes.
3. Verify signatures and provenance for critical artifacts.
4. Use least privilege in build pipelines and protect runner credentials.
5. Separate build from deployment credentials.
6. Use private registries with controlled upstream sources.
7. Enable automated CVE scanning on every change.
8. Maintain an SBOM and a response plan for newly disclosed vulnerabilities.

## Practical implementation

### Checking dependencies locally

The commands below use a local project. They do not contact public hosts beyond the configured registry in your lab.

```bash
python -m pip install --require-hashes -r requirements.txt
npm ci --ignore-scripts
npm audit --audit-level=high
```

Purpose and dependencies: the first command installs Python packages only when their hashes match the requirements file. `--require-hashes` enforces integrity. The second installs Node dependencies exactly from `package-lock.json`; `--ignore-scripts` blocks lifecycle scripts during a lab install. The third reports high-severity advisories. Prerequisites are Python 3.11 and Node.js 20 in a local project. Expected output is a clean install or a hash mismatch error, plus an audit summary. Security implication: exact installs prevent silent upgrades, and audits reveal known CVEs. A common error is using `npm install` instead of `npm ci`, which can change the lockfile. Verify by checking that the lockfile is unchanged after install.

### A vulnerable build script and a hardened one

```bash
# Vulnerable illustrative build step for a local lab only.
npm install some-package@latest
curl -sS https://example.invalid/setup.sh | bash
docker build -t myapp:latest .
```

```bash
# Hardened alternative with pinning and a mutable tag avoided.
npm ci --ignore-scripts
# The script below must be reviewed and stored in the repository.
bash ./scripts/setup.sh
docker build -t myapp@sha256:LOCAL_DIGEST_HERE .
```

Explain the difference. The vulnerable version uses `@latest`, which can pull a newly published malicious version. It pipes a remote script straight into a shell, which executes unreviewed code. It tags an image with `latest`, which is mutable. The hardened version installs from the lockfile, runs a reviewed local script, and references an image digest. Prerequisites are a local repository with the script committed. Expected output is a reproducible build. The security implication is that every input to the build must be reviewable and immutable. A common error is assuming a public URL is trustworthy. Verify by rebuilding twice and comparing image digests.

### Generating a simple SBOM

```python
# Illustrative SBOM generator for a local lab, not a production tool.
import json
from datetime import datetime, timezone

components = [
    {"name": "demo-lib", "version": "1.4.2", "hash": "sha256:LOCAL_HASH"},
    {"name": "demo-framework", "version": "3.1.0", "hash": "sha256:LOCAL_HASH"},
]

sbom = {
    "bomFormat": "CycloneDX",
    "specVersion": "1.5",
    "generatedAt": datetime.now(timezone.utc).isoformat(),
    "components": components,
}

with open("sbom.json", "w", encoding="utf-8") as fh:
    json.dump(sbom, fh, indent=2)
print("wrote sbom.json")
```

Purpose: the script writes a minimal CycloneDX-style inventory for demonstration. `components` lists dummy packages with placeholder hashes. The output file is `sbom.json`. Dependencies are Python 3.11 standard library only. Security implication: an inventory lets you answer quickly whether a newly disclosed CVE affects a release. A common error is treating this toy script as a compliant SBOM generator; use a maintained tool such as CycloneDX or Syft in real work. Verify by opening the JSON and checking the component list.

## Advanced topics

### Dependency confusion and namespace defense

Dependency confusion exploits the order in which a package manager searches registries. If an internal package name also exists in a public registry, a misconfigured build may fetch the public one. Defenses include using scoped names, configuring a single source per namespace, and disabling fallback to public registries for internal packages. Monitor your namespace for unexpected publications.

### Typosquatting and maintainer takeover

Attackers publish packages with names that differ by one character from popular ones. They also compromise maintainer accounts and publish a malicious version of a real package. Defenses include reviewing new dependencies, checking package age and reputation, pinning exact versions, and delaying upgrades until a version has been vetted. Automated checks can flag a dependency whose name is similar to a popular package.

### Build pipeline isolation

A strong pipeline runs builds in ephemeral, network-restricted runners. Secrets are injected only for the steps that need them and are scoped narrowly. Build and deployment credentials are separate. Pull requests from forks run without secrets. These measures limit what a compromised script can reach.

### Relationship to other categories

A03 overlaps with A02 when a build setting is wrong, with A08 when an update is not verified for integrity, and with A10 when a build fails open and ships an artifact anyway. Map to A03 when the root cause lies in dependencies, build systems, or distribution. Detailed integrity mechanics are in [[A08-2025-Software-or-Data-Integrity-Failures]].

## Summary

A03:2025 Software Supply Chain Failures expands the older vulnerable-components category to cover the whole path from dependency to distribution. It is hard to test but highly impactful. Defenses include minimal dependencies, pinned versions with hashes, committed lockfiles, SBOMs, signature and provenance checks, isolated builds, and least-privilege pipelines.


## Review questions with worked answers

Question one. What did A03:2025 expand? A06:2021 Vulnerable and Outdated Components. The new scope covers dependencies, build systems, and distribution infrastructure.

Question two. Why does the category have few CWEs but high impact? OWASP attributes low measured occurrence to testing difficulty. The CVE exploit and impact scores averaged highest for this category.

Question three. What is an SBOM? A Software Bill of Materials, an inventory of the components in an artifact. It lets you answer quickly whether a newly disclosed vulnerability affects a release.

Question four. What is dependency confusion? Tricking a build into fetching an internal package from a public registry with the same name. Defense uses scoped names and a single source per namespace.

Question five. What is typosquatting? Publishing a malicious package whose name is similar to a popular one. Defense includes review of new dependencies and exact version pinning.

Question six. Is a dependency scanner sufficient? No. It finds known vulnerable versions but does not prove build integrity or detect a compromised maintainer.

## Extended scenario: a build pipeline compromise

A continuous integration runner executes a script fetched from a remote address at build time. The script changes the compiled artifact. Review processes do not see the change because it happens after approval. The supply chain is compromised even though every source commit was clean.

The fix removes unreviewed inputs. Store build scripts in the repository. Run builds in ephemeral runners with no long-lived credentials. Separate build and deployment credentials. Pin dependencies with hashes and commit the lockfile. Sign the artifact and record provenance so consumers can verify origin. Add a reproducible build check so an independent builder can compare bytes.

```python
# Illustrative provenance record for a local lab.
import json, hashlib

artifact = b"LOCAL_DUMMY_ARTIFACT"
record = {
    "artifact_sha256": hashlib.sha256(artifact).hexdigest(),
    "source": "local-lab-repo",
    "builder": "lab-ci-v1",
    "inputs": ["requirements.txt", "build.sh"],
}
print(json.dumps(record, indent=2))
```

Explain the code. The record binds an artifact digest to a source and builder. Dependencies are Python 3.11 standard library. Expected output is a JSON record. Security implication: provenance lets a consumer verify where an artifact came from. A common error is recording only the digest without the build environment. Verify by changing one input and confirming the digest changes.

## Extended scenario: responding to a CVE disclosure

A vulnerability is announced in a widely used library. The team needs to know whether any release is affected. An SBOM for each release makes the answer fast. Without one, someone must inspect lockfiles and transitive dependencies manually. Maintain SBOMs as release artifacts and keep them for the support window.

After identifying affected releases, upgrade to a fixed version and rebuild. Verify the fix with a dependency check in continuous integration. Record the decision if a fix is unavailable and add a compensating control. Reassess when a patch appears.

## Extended scenario: internal package namespaces

An organisation hosts internal packages in a private registry. A package name also exists publicly. A misconfigured build fetches the public one, which contains malicious code. Configure the package manager with a single source per namespace and disable fallback for internal scopes. Reserve the namespace publicly where possible. Monitor for new public packages that resemble internal names.

## Extended scenario: mapping to other categories

A compromised dependency that delivers an unsigned update touches both A03 and A08. Choose A03 when the root cause lies in dependency selection, build, or distribution. Choose A08 when the root cause is a missing integrity check on a specific artifact. A misconfigured registry that allows anyone to publish is A02 when it is a deployment setting. Explain the boundary in the report.

## Final notes

Supply chain defense is a program problem with technical controls. Minimize dependencies, pin and hash them, keep lockfiles, generate SBOMs, verify signatures and provenance, isolate builds, and monitor namespaces. Low scan counts reflect testing gaps, not safety.


## Closing review points

Supply chain risk resists simple scanning because the weakness may lie in how software was built or distributed. Keep an SBOM for every release, pin and hash dependencies, commit lockfiles, sign artifacts, verify provenance, and isolate builds. Review the pipeline itself as part of the application's attack surface.

When reporting, distinguish a known vulnerable library from a compromised build. Both map to A03:2025 Software Supply Chain Failures, but the evidence differs. A CVE identifier supports the first. Provenance gaps and unreviewed build inputs support the second. A missing signature check on a delivered artifact may map to A08 instead. Explain the choice.


## Final verification note

A03:2025 is broader than a dependency scanner. It covers the whole path from dependency selection to build to distribution. When you write a finding, state which point in that path failed. A known CVE in a library is the simplest case. A poisoned build runner or an unsigned artifact is the deeper case. Both belong here, and both need different fixes.

Keep an SBOM for each release, pin and hash dependencies, commit lockfiles, verify signatures and provenance, and isolate builds. Record the access date for the OWASP introduction that verifies the category name and its expansion from A06:2021. Pair this note with A08 when the issue is a specific integrity check rather than the supply path.


## Final note on category scope

A03:2025 Software Supply Chain Failures expands A06:2021 Vulnerable and Outdated Components. The expanded scope includes compromises across dependencies, build systems, and distribution infrastructure. OWASP reports the fewest occurrences in the data but the highest average exploit and impact scores from CVEs. The community survey strongly favored the category.

When you write a report, name the point in the chain that failed. A vulnerable version in a lockfile is one point. A build runner with a remote unreviewed script is another. A tampered artifact in a registry is a third. Each needs a different control and a different verification step. Keep the distinction clear so remediation is targeted. Record the access date for the official OWASP introduction that verifies the category name and the expansion.

## References

- [OWASP Top 10:2025 A03 Software Supply Chain Failures](https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10:2025 Introduction](https://owasp.org/Top10/2025/0x00_2025-Introduction/) — OWASP. 2025. Accessed 2026-11-26.
- [SLSA — Supply-chain Levels for Software Artifacts](https://slsa.dev/) — OpenSSF. Accessed 2026-11-26.
- [CycloneDX SBOM Standard](https://cyclonedx.org/) — OWASP Foundation. Accessed 2026-11-26.
- [npm documentation: npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci) — npm. Accessed 2026-11-26.
- [pip documentation: --require-hashes](https://pip.pypa.io/en/stable/cli/pip_install/#require-hashes) — Python Packaging Authority. Accessed 2026-11-26.
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) — OWASP. Accessed 2026-11-26.
- [CWE-1104: Use of Unmaintained Third Party Components](https://cwe.mitre.org/data/definitions/1104.html) — MITRE. Accessed 2026-11-26.
