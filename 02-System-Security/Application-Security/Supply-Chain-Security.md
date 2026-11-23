---
title: Supply Chain Security
aliases:
  - Software Supply Chain Security
  - CI/CD Security
tags:
  - application-security
  - supply-chain
  - ci-cd
  - slsa
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Supply Chain Security

> [!info]+ Key idea
>
> Modern software is assembled from third-party packages, build tools, and automated pipelines. Supply chain security protects every step from source code to running artefact, because a compromise anywhere in that chain can inject malicious code into a product that its developers never wrote.

## Why the supply chain matters

An application is rarely written entirely in-house. It imports open-source libraries, uses base container images, depends on build tools and CI services, and is delivered through package registries and deployment systems. Each dependency and each tool is a trust boundary.

An attacker does not need to break into your application server if they can poison one library it imports or compromise the build pipeline that packages it. High-profile incidents have shown this: attackers inserted malicious code into a legitimate vendor's build (the SolarWinds incident), published typosquatted packages with similar names to popular ones, and exploited dependency-confusion bugs where a package manager prefers a public registry over a private one.

> [!warning]+ Scope and safety
>
> All commands and examples are for an authorized lab: a local Git repository and CI runner you control, with dummy packages and credentials. Never publish a test package to a public registry, never exfiltrate tokens, and never alter a real build pipeline. Take a snapshot of the lab environment first.

> [!note]+ Relationship to other notes
>
> [[Software-Bill-of-Materials]] covers the inventory of components that a supply-chain programme produces. [[Dependency-Security]] and [[Software-Composition-Analysis]] cover finding known vulnerabilities in dependencies. [[Secrets-Detection]] and [[Security-Testing-Automation]] cover CI checks that gate builds. [[Cryptographic-Implementation]] explains the signing primitives used for artefacts.

---

## Level 1: what counts as the supply chain

The supply chain spans the whole path from idea to production:

1. Source code, including the organisation's own repositories and the third-party libraries it imports.
2. Dependencies, meaning open-source packages, base images, and their transitive dependencies.
3. Build system, including CI/CD runners, build scripts, and compilers.
4. Artefacts, meaning the compiled packages, container images, and installers produced.
5. Distribution, including package registries, container registries, and update mechanisms.
6. Consumption, meaning the systems that install and run the artefacts.

Every arrow between these stages is an opportunity for tampering. Security controls therefore focus on verifying integrity at each hand-off and limiting what a compromise at any single point can achieve.

## Level 2: common attacks

- Typosquatting: publishing a package with a name close to a popular one, such as `reqeusts` instead of `requests`, hoping for a typo.
- Dependency confusion: an attacker publishes a package with the same name as an internal package to a public registry; a misconfigured package manager fetches the public, malicious version. Scoped npm names and private index configuration help, as does reserving the public name.
- Compromised maintainer: stealing a maintainer's credentials and publishing a malicious version of a legitimate package.
- Malicious install scripts: npm `postinstall` or setup scripts that execute code at install time. Review and, where possible, disable with flags such as `npm install --ignore-scripts` in controlled builds.
- Build pipeline compromise: altering build scripts or CI configuration so the produced artefact contains malicious code while the source looks clean.
- Wrong registry or image: pulling a base image by an unpinned tag such as `latest`, which can change unexpectedly.

## Level 2: SLSA concepts

SLSA (Supply-chain Levels for Software Artifacts, pronounced "salsa") is a framework that defines increasing levels of build integrity. Its levels are a useful mental model:

| Level | Meaning |
|---|---|
| L0 | No supply-chain integrity controls. |
| L1 | Provenance exists: a record of where and how the artefact was built. |
| L2 | Provenance is authenticated, often by a hosted build platform, and cannot be easily forged. |
| L3 | Builds are isolated and hermetic: inputs are pinned, the build does not reach the network, and no single person can alter the process. |
| L4 | Builds are reproducible and require two-party review for changes, giving the strongest assurance. |

Provenance (a signed statement describing the source commit, build steps, and inputs) lets a consumer verify that an artefact came from the expected source and build process. Tools such as Sigstore/cosign can produce and verify signed attestations without managing long-lived signing keys manually.

## Level 2: the secure build pipeline

```mermaid
flowchart TD
    S["Developer commits to protected branch"] --> R["Required code review + signed commits"]
    R --> CI["Isolated CI runner, least-privilege token"]
    CI --> D["Dependency resolution from pinned lockfile"]
    D --> T["Run SAST, SCA, secret scan, tests"]
    T --> G{Quality gates pass?}
    G -->|no| F["Fail build; notify owner"]
    G -->|yes| B["Hermetic build in clean environment"]
    B --> A["Produce artefact + provenance"]
    A --> SG["Sign artefact (Sigstore/cosign)"]
    SG --> REG["Publish to registry with controlled access"]
    REG --> V["Consumer verifies signature and provenance before deploy"]
```

Each stage adds a check. Notice that signing happens after the build, not before: it attests to what was actually produced. The consumer verification step closes the loop, ensuring a tampered artefact is rejected at deployment.

## Level 2: CI/CD hardening

The pipeline itself is a high-value target because it often holds deployment credentials. Hardening measures include:

- Use short-lived credentials via OIDC (OpenID Connect) federation instead of long-lived static secrets stored in the CI system.
- Require protected branches and at least one approving review before code reaches the build branch.
- Pin third-party CI actions to a commit SHA rather than a mutable tag, so a compromised tag cannot silently change.
- Do not expose secrets to builds triggered by untrusted forks; restrict secret scope to needed environments.
- Run builds in isolated, ephemeral runners and avoid privileged containers.
- Pin dependencies with lockfiles and verify hashes; mirror or proxy public registries so you can control what is pulled.
- Scan infrastructure-as-code and container images for misconfiguration.
- Log and monitor all pipeline activity as security events ([[Logging-Security]]).

## Level 2: package manager risks in practice

For Python and npm labs:

```bash
# Pin and verify dependencies in a lab project
python -m pip install --require-hashes -r requirements.txt   # hashes must match
npm ci                 # installs exact versions from package-lock.json
npm audit              # reports known vulnerable dependencies
```

- `--require-hashes` makes pip refuse a package whose hash does not match the lockfile, blocking a substituted malicious artefact.
- `npm ci` installs strictly from the lockfile and fails if it is out of sync, unlike `npm install` which can update versions.
- `npm audit` reports known vulnerabilities; it is a signal, not a complete answer (see [[Software-Composition-Analysis]]).

> [!tip]+ Lock everything
>
> A lockfile records exact versions and hashes of the full dependency tree. Commit it, generate it in a clean environment, and refuse builds where the lockfile does not match the manifest. This single practice prevents a large class of "the package changed underneath us" attacks.

## Level 3: detection and impact

Indicators of a supply-chain problem include a new dependency appearing without review, a package version that does not match its lockfile hash, a build that reaches the network unexpectedly, an artefact whose signature fails verification, and unusual CI pipeline activity such as a new workflow file added by a pull request.

Impact can be very large: malicious code signed by your pipeline is trusted by every downstream consumer, which is why supply-chain incidents are difficult to contain and expensive to remediate.

> [!warning]+ Common supply-chain mistakes
>
> Pulling base images by `latest` means the build input can change without any commit. Using mutable tags for CI actions means the pipeline code can change under you. Storing deployment credentials as long-lived static secrets means one leaked log line grants persistent access. Committing a lockfile but regenerating it automatically on every build defeats the purpose of pinning. And scanning dependencies only for known CVEs misses a malicious package that has no CVE yet; review and provenance checks are needed alongside scanning.

Dependency review in pull requests is a cheap, high-value control. Most hosted Git platforms can display a summary of added, removed, and updated dependencies in a pull request. Require a reviewer to look at that summary, paying attention to new packages from unfamiliar publishers and to version jumps that skip many releases. Combine it with a policy that new dependencies need a short justification: what the package does, who maintains it, and whether a smaller existing dependency could serve. This human step catches typosquatting and dependency confusion that automated vulnerability scanners cannot see, because a brand-new malicious package has no vulnerability record.

## Level 4: verifying controls in the lab

1. Build a small local project with a lockfile. Delete the lockfile and confirm `pip install --require-hashes` fails, proving the check works.
2. Add a deliberately wrong hash to a lab requirements file and confirm pip rejects the download.
3. Configure a CI job that runs a secret scanner on a test commit containing a dummy token string and confirm the job fails; see [[Secrets-Detection]].
4. Sign a lab artefact with cosign using a local test key and verify the signature; then alter the artefact and confirm verification fails.
5. Produce provenance with a build tool that supports it and confirm it records the expected source commit.
6. Confirm the CI deployment token is short-lived or scoped, and that a fork-triggered build cannot access secrets.

## Level 5: advanced considerations

- Hermetic and reproducible builds. A hermetic build uses only pinned, local inputs and no network, so it cannot silently fetch a different dependency. A reproducible build produces byte-identical output from the same inputs, allowing independent verification.
- Two-person review for critical changes. Require approval from a second engineer for changes to build definitions and dependency manifests, as SLSA L4 suggests.
- Vendoring and internal mirrors. Hosting approved packages internally reduces exposure to public registry compromise but adds the burden of updating them.
- Policy enforcement. Admission controllers and registry policies can require a valid signature and expected provenance before an artefact is allowed to run (software supply-chain policy).
- Vet new dependencies. Before adding a package, inspect its maintainer reputation, release history, and transitive dependencies. Limit the total number of dependencies to reduce attack surface.
- Incident response. If a dependency is compromised, an accurate SBOM ([[Software-Bill-of-Materials]]) tells you which products are affected and where to patch. Without one, response is slow and error-prone.

---

## References

- [SLSA: Supply-chain Levels for Software Artifacts](https://slsa.dev/spec/v1.0/) — OpenSSF / SLSA community, version 1.0. Accessed 2026-11-23.
- [NIST Special Publication 800-161r1: Cybersecurity Supply Chain Risk Management Practices](https://doi.org/10.6028/NIST.SP.800-161r1) — NIST, May 2022. Accessed 2026-11-23.
- [NIST Special Publication 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://doi.org/10.6028/NIST.SP.800-218) — NIST, February 2022. Accessed 2026-11-23.
- [OWASP Software Component Verification Standard](https://owasp.org/www-project-software-component-verification-standard/) — OWASP, current version. Accessed 2026-11-23.
- [Sigstore documentation](https://docs.sigstore.dev/) — Sigstore / OpenSSF, current version. Accessed 2026-11-23.
- [GitHub Docs: Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions) — GitHub, current version. Accessed 2026-11-23.
