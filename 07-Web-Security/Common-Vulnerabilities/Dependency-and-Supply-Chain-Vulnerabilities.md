---
title: Dependency and Supply Chain Vulnerabilities
aliases:
  - Software Supply Chain Failures
  - Dependency Vulnerabilities
tags:
  - web-security
  - supply-chain
  - dependencies
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
---

# Dependency and Supply Chain Vulnerabilities

> [!info]+ Key idea
>
> Modern web applications rely on hundreds of third-party packages. A flaw in one package, or a malicious update to one, compromises every application that uses it. In the OWASP Top 10 2025 this is A03 Software Supply Chain Failures, expanded from A06 Vulnerable and Outdated Components in 2021.

## 1. Definition and purpose

A dependency is a package of code that an application imports instead of writing itself. The supply chain is the full path from the package author to production: repositories, registries, build systems, and deployment tools.

A supply chain vulnerability exists when a dependency contains a flaw, is outdated, or is altered by an attacker before it reaches the application. The application may be perfectly written and still be compromised through a library.

> [!note+] Version note
>
>In the OWASP Top 10 2021 this was A06 Vulnerable and Outdated Components. In the 2025 release it becomes A03 Software Supply Chain Failures, expanded in scope and moved up to third place. This was checked against the official OWASP site on 2026-11-26.

### Why it matters

Applications share dependencies. A single vulnerable library can affect thousands of sites at once. Attackers monitor public advisories and scan for applications using the affected version. The time between disclosure and exploitation is often short.

## 2. Fundamentals: the chain of trust

A typical chain has several links.

1. Author writes code and publishes a package to a registry.
2. Registry stores the package and its metadata.
3. Build system downloads the package according to a manifest and a lock file.
4. Continuous integration runs tests and produces an artifact.
5. Deployment moves the artifact to production.

An attacker can compromise any link: steal an author's credentials, publish a malicious version, exploit a registry weakness, alter a build step, or replace an artifact.

```mermaid
flowchart TD
  A["Package author"] --> B["Public registry"]
  B --> C["Lock file and download"]
  C --> D["Build pipeline"]
  D --> E["Artifact"]
  E --> F["Production"]
  G["Attacker compromises any link"] --> B
  G --> D
```

The diagram shows why checking only the final application is insufficient. Trust must be verified at each link.

## 3. Technical internals: common failures

### Known vulnerable versions

A package version with a published vulnerability remains in use. Attackers use advisories to find targets. Scan manifests and lock files against a vulnerability database.

### Outdated dependencies

A package may have no known vulnerability yet but lacks current security fixes. Establish an update policy and track end-of-life dates.

### Dependency confusion

An internal package name collides with a public package. A build system that resolves the public name first installs attacker code. Use scoped names and private registries with explicit mapping.

### Typosquatting

An attacker publishes a package with a name similar to a popular one. A developer misspells the name and installs malicious code. Check names carefully and pin sources.

### Malicious updates

An attacker compromises a maintainer account and publishes a harmful version. Pin exact versions and review updates before adopting them.

### Compromised build pipeline

A build step with excess credentials can inject code into the artifact. Use isolated runners, least privilege, and signed artifacts.

### Lock file drift

A lock file that is not committed allows different builds to resolve different versions. Commit lock files and verify integrity hashes.

### Transitive dependencies

A package you trust may depend on another package that is vulnerable. Scan the full tree, not just direct dependencies.

## 4. Root cause and affected components

The root cause is trusting third-party code without verifying its identity or integrity. Convenience encourages automatic updates from public sources.

Affected components:

- Package manifests and lock files.
- Registries and mirrors.
- Build and continuous integration systems.
- Artifact repositories and deployment tools.
- Runtime images and base layers.
- Developer workstations.

## 5. Prerequisites and impact

The attacker needs a way to introduce or exploit a bad dependency. A published advisory is enough for known flaws. A compromised maintainer account enables malicious updates.

Impact can be severe: remote code execution, data theft, credential theft, and persistent backdoors in production. Because dependencies are shared, one event can affect many organisations.

## 6. Request and response flow

A supply chain attack may not involve a web request at all. The malicious code arrives during build and then runs inside the application. It may exfiltrate environment variables or add a hidden route.

Illustrative manifest entry:

```json
{
  "dependencies": {
    "some-library": "1.4.2"
  }
}
```

Illustrative hardened entry with an exact pinned version and integrity data from a lock file:

```json
{
  "dependencies": {
    "some-library": "1.4.3"
  }
}
```

The lock file carries the resolved version and integrity hash. These examples are illustrative lab data.

## 7. Detection

Testing in an authorized lab:

1. Generate a dependency tree for the project.
2. Run a dependency scanner against the lock file.
3. Review advisories for each direct and transitive dependency.
4. Check that lock files are committed and unchanged between builds.
5. Verify that packages come from expected registries.
6. Confirm build runners have minimal credentials.
7. Confirm artifacts are signed or verified before deployment.

Illustrative commands:

```bash
npm audit --omit=dev
pip-audit -r requirements.txt
```

`npm audit` checks a Node.js lock file against advisories. `pip-audit` checks Python requirements. Install them in the lab environment. A clean result is illustrative; real output depends on the project. Label any captured output as illustrative if reused in notes.

## 8. Prevention and mitigation

### Prevention

- Pin exact versions and commit lock files with integrity hashes.
- Scan dependencies on every build and fail on high-severity findings.
- Use private registries and scoped names for internal packages.
- Verify package signatures and provenance where the registry supports it.
- Limit build runner permissions and isolate builds from production secrets.
- Produce a software bill of materials (SBOM) for each release.
- Review updates before merging automated dependency pull requests.
- Remove unused dependencies to shrink the attack surface.
- Monitor advisories for dependencies you use.

### Mitigation

If a malicious or vulnerable dependency is found, remove or upgrade it, rebuild and redeploy all artifacts, rotate credentials that may have leaked, and review logs for suspicious behaviour.

## 9. Practical implementation

### Vulnerable manifest practice

```json
{
  "dependencies": {
    "web-helper": "*"
  }
}
```

A wildcard allows any version, so builds are not reproducible and a malicious new version is accepted automatically.

### Corrected manifest practice

```json
{
  "dependencies": {
    "web-helper": "2.1.0"
  }
}
```

The exact version is pinned. The lock file records the resolved version and integrity hash for every transitive dependency.

### Python requirements

```text
# CORRECTED - pinned versions in requirements.txt.
Django==5.2.0
requests==2.32.3
argon2-cffi==23.1.0
```

Generate hashes with a tool such as `pip-compile --generate-hashes` and verify them at install time. Inside a lab:

```bash
pip install --require-hashes -r requirements.txt
```

This fails if a downloaded package does not match the recorded hash.

### Continuous integration check outline

```yaml
# CORRECTED - illustrative pipeline step.
steps:
  - name: Audit dependencies
    run: npm audit --audit-level=high
  - name: Build artifact
    run: npm ci
```

`npm ci` installs exactly from the lock file. The audit step fails on high-severity findings. Adapt the commands to the project and run only in your lab pipeline.

## 10. Testing method

1. Create a local project with a few dummy dependencies.
2. Generate the lock file and confirm it is committed.
3. Run the scanner and review its report format.
4. Introduce a known vulnerable dummy version in the lab and confirm the scan flags it.
5. Confirm a build fails when the audit finds a high-severity issue.
6. Confirm `npm ci` or `pip install --require-hashes` uses exact versions.
7. Generate a simple SBOM and confirm it lists the dependencies.

Illustrative lock check:

```bash
grep -c '"resolved"' package-lock.json
```

This counts resolved entries in a Node.js lock file. It targets the local lab project.

## 11. Advanced considerations

Software bill of materials formats such as SPDX and CycloneDX describe the components in a release. They help responders determine exposure when a new advisory appears. Generate one per build and store it with the artifact.

Provenance systems record who built an artifact and from which source commit. Sigstore and similar projects provide verifiable signatures without managing long-lived keys. Verify provenance before deployment for high-value systems.

Dependency updates need balance. Updating too slowly leaves known flaws. Updating automatically risks adopting a malicious release. A common pattern applies security patches quickly through an automated pipeline and reviews major version changes manually.

> [!important]+ Key takeaway
>
>Your application includes everything it imports. Pin versions, commit lock files, scan every build, verify sources and provenance, and keep build credentials minimal. A03 in 2025 expanded the older outdated-components category because the whole delivery chain is now in scope.

## 12. Summary

Dependency and supply chain vulnerabilities arise from flawed, outdated, or altered third-party code. They are OWASP Top 10 2025 A03, expanded from A06 in 2021. Attack paths include known flaws, typosquatting, dependency confusion, malicious updates, and compromised builds. Detect with scanners and lock file review. Prevent with pinning, integrity checks, private registries, minimal build privileges, SBOMs, and provenance verification.

## Background and naming changes

The OWASP Top 10 2021 category was A06 Vulnerable and Outdated Components. The 2025 release expands it into A03 Software Supply Chain Failures. The rename recognises that the problem is not only a known bug in a library. It includes the whole path from author to production. This was checked on 2026-11-26.

High-profile incidents showed how an attacker could compromise a build tool or a maintainer account and distribute malicious code to many victims at once. The trust placed in automatic updates became a weakness. Organizations began to require provenance, signed artifacts, and a record of components.

A software bill of materials, often shortened to SBOM, lists the components in a release. Formats include SPDX and CycloneDX. When a new advisory appears, an SBOM lets a responder determine exposure quickly.

## Worked example in a local lab

A lab Node.js project uses a wildcard dependency version. A student shows that two clean installs can resolve different versions. After pinning versions and committing the lock file, both installs produce the same tree.

The student then runs a dependency scanner and reviews the report format. A deliberately vulnerable dummy version in the lab is flagged. The pipeline is configured to fail on high-severity findings, and `npm ci` is used so the build matches the lock file exactly.

Illustrative pinned manifest:

```json
{
  "dependencies": {
    "web-helper": "2.1.0"
  }
}
```

The lock file records integrity hashes for every resolved package.

## Attack variants explained

Dependency confusion occurs when an internal package name also exists in a public registry. A build system that resolves public names first installs the attacker's package. Scoped names and explicit private registry mapping prevent this.

Typosquatting relies on a developer misspelling a popular package name. Checking names carefully and limiting allowed registries reduces the risk. Automated pull requests should be reviewed before merge.

A malicious update follows a maintainer compromise. Pinning exact versions and reviewing changes before adoption limits the window. Provenance systems such as Sigstore help verify that an artifact came from the expected source.

## Build pipeline hardening

Build runners should have minimal credentials. A runner with production deployment keys can turn a compromised dependency into a full breach. Isolate builds, use short-lived credentials, and produce signed artifacts.

Container base images are dependencies too. Scan them, run containers as non-root users, and keep them patched. A vulnerable base layer affects every service built from it.

## Comparison with other categories

| Category | Focus | Example |
|---|---|---|
| A02 Misconfiguration | Unsafe settings | Debug mode |
| A03 Supply chain | Third-party code and delivery | Malicious update |
| A05 Injection | Untrusted input into interpreters | SQL injection |
| A08 Integrity failures | Data tampering | Unsigned update |

The boundaries overlap. Classify by where the untrusted element entered the system.

## Common mistakes and misconceptions

- Using wildcard versions in a manifest.
- Not committing lock files.
- Scanning only direct dependencies.
- Trusting every public registry by default.
- Giving build runners production credentials.
- Ignoring transitive packages.

## Defence in depth checklist

1. Pin exact versions and commit lock files.
2. Scan the full dependency tree on every build.
3. Use scoped names and private registries for internal packages.
4. Verify package signatures and provenance.
5. Limit build runner permissions.
6. Generate an SBOM per release.
7. Remove unused dependencies.
8. Rotate credentials if a malicious package was installed.

## Deployment and operational notes

Treat the lock file as a security artifact. Commit it, review changes to it, and use an install command that respects it. A manifest with wildcard versions makes builds non-reproducible and accepts malicious new releases automatically.

Scan the full dependency tree, not only direct packages. A trusted library may depend on a vulnerable one. Generate a bill of materials per release so a responder can answer exposure questions quickly.

Build runners should have minimal credentials. A runner with production keys turns a compromised dependency into a full breach. Use short-lived credentials and signed artifacts.

## Trade-offs and residual risk

Automatic updates reduce exposure to known flaws but may adopt a malicious release. Apply security patches quickly through an automated pipeline and review major version changes manually. This balances speed and caution.

Private registries and scoped names cost administrative effort. They prevent dependency confusion, which is a real and damaging attack. The effort is justified for internal packages.

## Worked observation

Install the same project twice with and without a committed lock file. Compare the resolved versions. With a lock file the trees match. Then introduce a deliberately vulnerable dummy version in the lab and confirm the scanner flags it and the pipeline fails.

## Review checklist

1. Pin exact versions and commit lock files.
2. Scan the full tree on every build.
3. Use scoped names and private registries.
4. Verify signatures and provenance.
5. Limit build runner permissions.
6. Generate an SBOM per release.
7. Remove unused dependencies.
8. Rotate credentials if a malicious package was installed.

## Detailed review notes

A modern application is mostly third-party code. The project's own source may be a small fraction of what runs in production. This means the security of the application depends on packages maintained by people the organization has never met. The trust placed in those packages is usually implicit and automatic, which is exactly what an attacker exploits.

The older name for this category, vulnerable and outdated components, focused on known bugs in libraries. The 2025 name, software supply chain failures, is broader. It includes the entire path from an author publishing code to a production artifact running. An attacker can compromise the author's account, publish a malicious version, exploit a registry, alter a build step, or replace an artifact. Each link deserves attention.

Reproducible builds are the foundation. A manifest with wildcard or range versions produces different results at different times. A committed lock file with integrity hashes makes the build deterministic. Use an install command that respects the lock file exactly. Review changes to the lock file as carefully as changes to application code, because a dependency bump can introduce a vulnerability.

Scanning should cover the full tree. A direct dependency may be safe while a transitive one is vulnerable. Run a scanner on every build and fail on high-severity findings. Generate a bill of materials for each release so that when a new advisory appears, the response team can answer the question of exposure quickly. Formats such as SPDX and CycloneDX exist for this purpose.

Registry trust matters. Internal packages should use scoped names and a private registry with explicit mapping, so a public package with the same name cannot be installed by mistake. This prevents dependency confusion. Typosquatting is reduced by reviewing names and limiting the registries a build may contact.

Build runners must have minimal credentials. A runner that holds production deployment keys turns a compromised dependency into a full breach. Use isolated runners, short-lived credentials, and signed artifacts. Verify provenance before deployment for high-value systems. Provenance systems record who built an artifact and from which source commit.

Updates require balance. Waiting too long leaves known flaws in place. Updating automatically risks adopting a malicious release. A practical pattern applies security patches quickly through a tested pipeline and reviews major version changes manually. Remove unused dependencies as well, because every unused package is unnecessary attack surface.

## Detailed review notes

An application is the sum of its dependencies. A vulnerability in a package is a vulnerability in the application, even though the flawed code was never written by the project team. The supply chain includes the author, the registry, the manifest, the lock file, the build system, the artifact store, and the deployment step. An attacker can target any of them.

Known vulnerabilities in packages are the most common finding. A scanner compares the resolved versions against a database of advisories. Run it on every build and fail on high-severity results. Scan the full tree, because a transitive dependency is just as much a part of the running system as a direct one.

Reproducibility is the next requirement. A lock file with integrity hashes makes the resolution deterministic. Use an install command that respects it rather than one that may update versions. Review changes to the lock file as carefully as application changes. A dependency bump can introduce a vulnerability just as easily as a code change can.

Registry trust prevents a different class of attack. Internal packages should have scoped names and an explicit private registry so that a public package with the same name cannot be installed. This is the dependency confusion attack. Typosquatting is reduced by checking names carefully and limiting the registries a build may contact.

A malicious update follows a maintainer compromise. Pinning versions and reviewing changes before adoption limits the window. Provenance systems can verify that an artifact came from the expected source and build. Sign artifacts and verify them before deployment for high-value systems.

Build runners need minimal credentials. A runner holding production keys turns a compromised dependency into a full breach. Isolate builds, use short-lived credentials, and keep secrets out of images. Container base images are dependencies too; scan them and run containers as non-root users.

An SBOM lists the components in a release. When a new advisory appears, the response team can determine exposure quickly instead of inspecting source. Generate one per build and store it with the artifact. Remove unused dependencies to reduce the surface that must be tracked.

## References

- [OWASP Top 10 2025: A03 Software Supply Chain Failures](https://owasp.org/Top10/2025/A03_2025-Software_Supply_Chain_Failures/) — OWASP. 2025. Accessed 2026-11-26.
- [OWASP Top 10 2021: A06 Vulnerable and Outdated Components](https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/) — OWASP. 2021. Accessed 2026-11-26.
- [npm audit documentation](https://docs.npmjs.com/cli/v11/commands/npm-audit) — npm. Accessed 2026-11-26.
- [pip-audit documentation](https://pip-audit.readthedocs.io/) — Python Packaging Authority. Accessed 2026-11-26.
- [SLSA framework](https://slsa.dev/) — SLSA project. Accessed 2026-11-26.
- [SPDX specification](https://spdx.dev/specifications/) — SPDX project. Accessed 2026-11-26.
- [CycloneDX specification](https://cyclonedx.org/specification/overview/) — OWASP CycloneDX. Accessed 2026-11-26.
- [Sigstore documentation](https://docs.sigstore.dev/) — Sigstore project. Accessed 2026-11-26.
