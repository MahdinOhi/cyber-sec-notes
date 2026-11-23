---
title: Dependency Updates
aliases:
  - Updating Software Dependencies
  - Transitive Dependency Patching
  - Lock File Security
tags:
  - system-security
  - patch-management
  - dependencies
  - supply-chain
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Dependency Updates

> [!info]+ Key idea
>
> Modern applications are mostly other people's code. Dependency updates keep the libraries an application uses current, including the hidden ones deep in the dependency tree, and they are a core part of preventing supply-chain incidents.

## Direct and transitive dependencies

When an application uses a library, that library is a direct dependency. That library in turn uses other libraries, which are transitive dependencies (sometimes called indirect dependencies). A typical application may have dozens of direct dependencies and hundreds or thousands of transitive ones.

This matters for patching because a vulnerability can be anywhere in the tree. An application might not use a vulnerable library directly; it might be pulled in by something else. If the organisation only tracks the libraries developers explicitly chose, it will miss these hidden components. Log4Shell (see [[Why-Security-Patches-Matter]]) was dangerous partly because Log4j was often a transitive dependency that organisations did not know they had.

A dependency graph illustrates the problem:

```mermaid
flowchart TD
    A["Your application"] --> B["Direct dependency A"]
    A --> C["Direct dependency B"]
    B --> D["Transitive dependency X"]
    C --> D
    C --> E["Transitive dependency Y"]
    D --> F["Transitive dependency Z with a known CVE"]
```

The diagram shows that a vulnerable component Z can be several levels away from the application. Updating only direct dependencies A and B may not change Z if their own versions still pin it. Effective dependency patching must consider the whole resolved graph.

## Lock files and reproducibility

A lock file records the exact versions of every package in a resolved dependency tree. Examples include `package-lock.json` for Node.js, `yarn.lock` for Yarn, `Pipfile.lock` and `poetry.lock` for Python, and `go.sum` for Go.

Lock files serve two purposes:

- Reproducibility: everyone who installs the project gets the same versions, so builds behave the same way.
- Security visibility: the full dependency tree is recorded, which makes it possible to audit transitive dependencies.

The security tension is that a lock file freezes versions. If a vulnerable version is locked, every build keeps using it until someone updates the lock. This is why dependency updates are a deliberate activity: the team monitors for advisories, then updates the lock file in a controlled way and tests the result.

> [!important]+ A lock file is both a safety tool and a source of staleness
>
> It prevents surprise changes, which is good, but it also preserves known vulnerabilities until updated. The answer is not to delete the lock file; it is to update it regularly with automated tools and review the changes.

## Auditing dependencies

Two widely used commands check dependency trees for known vulnerabilities.

### pip-audit for Python

`pip-audit` checks installed Python packages or a requirements file against vulnerability databases.

```bash
# Install pip-audit in a lab environment (illustrative)
pip install pip-audit

# Audit the current environment (illustrative output)
pip-audit
# Found 2 known vulnerabilities in 1 package
# Name: requests
# Version: 2.30.0
# ID: PYSEC-2024-1
# Fix Versions: 2.32.0
```

Purpose: identify packages with known vulnerabilities and show the versions that fix them.

Syntax: `pip-audit [options]`

Useful options:

- `-r requirements.txt` audits a requirements file instead of the live environment.
- `--fix` rewrites the requirements file with fixed versions.
- `-f json` produces machine-readable output for automation.

Privileges: no root needed inside a virtual environment. Use a virtual environment to avoid affecting system packages.

Common errors: a package name that is not on the index, a network failure reaching the vulnerability service, or a warning about a package installed outside the environment. Verify the result by checking the advisory for the listed ID.

Verification: after updating, re-run `pip-audit` and confirm the vulnerability is gone. Run the application's tests to confirm the new version did not break behaviour.

### npm audit for Node.js

`npm audit` checks the dependency tree recorded in `package-lock.json`.

```bash
# Illustrative output
npm audit
# # npm audit report
# example-lib  <2.1.0
# Severity: high
# Depends on vulnerable versions of transitive-lib
# fix available via `npm audit fix`
# 2 vulnerabilities (1 moderate, 1 high) in 250 scanned packages
```

Purpose: report vulnerabilities in the resolved dependency tree and suggest fixes.

Useful forms:

- `npm audit --json` produces structured output for CI pipelines.
- `npm audit fix` updates to compatible versions automatically.
- `npm audit fix --force` allows breaking changes; review the result carefully.
- `npm outdated` lists packages with newer versions even if they are not vulnerable.

Privileges: no root needed. Errors include a missing lock file, a failed registry request, or a fix that cannot be applied without a breaking change. After fixing, re-run `npm audit` and the test suite.

> [!note]+ A clean audit is not proof of perfect security
>
> `npm audit` and `pip-audit` report known vulnerabilities, not every possible flaw. A clean result means no known issue in the database at that moment, not that the code is perfect. Combine them with software composition analysis and secure development practices from Module 7.

## Renovate and Dependabot

Automated dependency update tools solve the staleness problem by opening update proposals when a new version appears.

Dependabot is integrated with GitHub. It scans manifest and lock files and opens pull requests to update dependencies on a schedule. It can also alert on vulnerable dependencies.

Renovate is a similar tool from Mend that supports many ecosystems and offers fine-grained configuration: group related updates, schedule them, auto-merge low-risk ones, and require review for major version changes.

Both tools implement the same idea:

1. Read the project's dependency files.
2. Check registries and advisories for newer or fixed versions.
3. Open a change proposal with the updated files.
4. Run automated tests as a gate.
5. A human reviews and merges, or automation merges low-risk updates.

The benefit is that dependency updates happen continuously in small increments instead of in a large, painful annual effort. The control is the test suite and review: an update that breaks the build is caught before merge.

```mermaid
flowchart LR
    A["Scheduled check by Renovate or Dependabot"] --> B["New version or security fix found"]
    B --> C["Open update proposal with lock file change"]
    C --> D["Automated tests and vulnerability scan"]
    D --> E{"Checks pass?"}
    E -->|"Yes"| F["Review and merge"]
    E -->|"No"| G["Keep proposal open and notify owner"]
```

Reading the flow: the tool proposes a change, automated checks act as the test gate, and a human or policy decides whether to merge. This is the patch lifecycle adapted to source code.

## Applying dependency updates safely

A safe dependency update process follows these steps:

1. Identify the vulnerable package and the fixed version using an audit tool or advisory.
2. Determine whether the package is direct or transitive, and which parent dependency pulls it in.
3. Update the manifest and lock file, preferably through the automated tool so the whole graph is resolved correctly.
4. Run the full test suite, including integration tests.
5. Check for breaking changes between versions.
6. Re-run the vulnerability audit to confirm the fix.
7. Deploy the rebuilt application through the normal [[Application-Updates]] process.

> [!warning]+ Do not only edit the top-level version
>
> In many ecosystems, changing a direct dependency's version is not enough to change a transitive one that another package pins. The lock file must be regenerated so the resolved graph is updated consistently. Verify with the audit command afterward.

## Risks specific to dependency patching

- Supply-chain trust: a compromised package update can introduce malicious code. Verify package signatures where available and prefer established registries.
- Breaking changes: a major version update can change APIs. Automated tools usually separate major from patch updates for this reason.
- Abandoned packages: a transitive dependency with no maintainer may never be fixed, requiring replacement or a compensating control.
- False confidence: a clean audit result does not cover unmaintained code or vulnerabilities not yet published.
- Build reproducibility: an update that changes the lock file must be committed, or different environments will use different versions.

## Verification

After a dependency update:

- Re-run `pip-audit` or `npm audit` and confirm the specific finding is gone.
- Confirm the lock file records the new version.
- Run the application's test suite.
- Scan the built artifact if the organisation uses container or artifact scanning.

```bash
# Confirm the resolved version in a Node project (illustrative)
npm ls example-lib
# app@1.0.0 /srv/labapp
# └── example-lib@2.1.0
```

`npm ls <package>` prints the resolved dependency tree for a package, confirming which version is actually installed after the update.

## Software bills of materials

A Software Bill of Materials (SBOM) is a formal inventory of the components that make up a software product, including versions and relationships. It is the dependency equivalent of the asset inventory: you cannot respond quickly to a vulnerability such as Log4Shell if you cannot answer "which of our applications contain that library?"

Common SBOM formats include SPDX (Software Package Data Exchange) and CycloneDX. Tools can generate an SBOM from a lock file or from a built container image, and vulnerability scanners can consume an SBOM to report affected components. This connects Module 4 to the software composition analysis material in Module 7.

An SBOM helps in three ways:

- When a new advisory is published, search the SBOMs to find affected applications in minutes instead of weeks.
- When a supplier cannot tell you what is in their product, an SBOM obtained from the build process provides the answer.
- When an exception is recorded for an unfixable dependency, the SBOM documents exactly which component is affected.

An SBOM is only useful if it is kept current, so generate it as part of the build pipeline rather than manually. Treat the SBOM as evidence for [[Patch-Compliance]] and for supply-chain assurance.

## Summary

Dependency updates extend patch management into the libraries an application uses. Transitive dependencies can hide vulnerabilities several levels deep, so the resolved tree must be audited, not just the direct list. Lock files make builds reproducible but freeze versions until deliberately updated. Tools such as pip-audit and npm audit find known vulnerabilities, while Renovate and Dependabot propose continuous updates gated by tests. The process ends with a fresh audit, a passing test suite, and deployment through the normal application patch cycle.

## References

- [pip-audit project on GitHub](https://github.com/pypa/pip-audit) — Python Packaging Authority / pip-audit contributors, current. Accessed 2026-11-23.
- [npm documentation: npm audit](https://docs.npmjs.com/cli/v10/commands/npm-audit) — npm, current. Accessed 2026-11-23.
- [Renovate documentation](https://docs.renovatebot.com/) — Mend / Renovate contributors, current. Accessed 2026-11-23.
- [GitHub Docs: About Dependabot alerts](https://docs.github.com/en/code-security/dependabot/dependabot-alerts/about-dependabot-alerts) — GitHub, current. Accessed 2026-11-23.
- [OWASP Dependency-Check project](https://owasp.org/www-project-dependency-check/) — OWASP, current. Accessed 2026-11-23.
