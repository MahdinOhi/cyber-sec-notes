---
title: Dependency Security
aliases:
  - Third-Party Dependency Security
  - Dependency Management
tags:
  - system-security
  - application-security
  - dependencies
  - supply-chain
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Dependency Security

> [!info]+ Key idea
>
> Dependency security is the practice of choosing, pinning, monitoring, and updating third-party packages so that the code you import cannot silently compromise your application. It combines an accurate inventory with version pinning, vulnerability scanning, and automated updates, and it is the practical counterpart to the analysis described in [[Software-Composition-Analysis]].

## Why dependencies are a security problem

When you import a package, you are trusting its code to run with your application's privileges. That trust is often extended to a large tree of packages you never chose directly. Three properties make this risky.

- Popularity creates leverage. A flaw in a widely used library affects every project that imports it, so attackers concentrate on such targets.
- Transitive dependencies are invisible unless you look. A vulnerability can arrive through a chain of packages.
- Dependencies change. A package that was safe last month may have a published critical vulnerability today, and a permissive version range can cause your next build to pull different code.

Dependency security answers three questions: what exactly do we have, is any of it known to be dangerous, and how quickly can we change it when the answer becomes yes.

## Direct and transitive dependencies

A direct dependency is a package you declare because your code uses it. A transitive dependency is pulled in by one of your direct dependencies. Both run in your process and both can be vulnerable.

The distinction matters operationally. When a vulnerability is reported in a transitive package, you cannot usually upgrade it in isolation; you upgrade the direct dependency that brought it in. To do that, you need the dependency graph described in [[Software-Composition-Analysis]]. A lock file plus a graph view tells you which top-level package to bump.

A related term is a dev dependency: a package used only at build or test time. These are still part of your supply chain, because build pipelines often run with credentials, and compromised build tooling can inject malicious code into artifacts. Include them in scans.

## Version specifications and pinning

Package manifests express version constraints. Understanding the common forms helps you reason about risk.

- An exact version such as `2.1.0` pins a single release.
- A caret range such as `^2.1.0` in npm allows updates that do not change the major version.
- A tilde range such as `~2.1.0` allows patch-level updates.
- A wildcard or open range such as `*` or `>=2.0` allows almost anything and is dangerous in an application because builds are not reproducible.

Pinning means fixing the exact version used. For applications, the usual approach is to declare a reasonable range in the manifest and commit a lock file that records the exact resolved versions and hashes. This gives you both flexibility when you deliberately update and reproducibility in every other build. See [[Software-Composition-Analysis]] for why lock files matter.

> [!warning]+ Reproducibility is a security control
>
> If two builds of the same commit can install different dependency versions, you cannot trust a security scan, an SBOM, or a test result. Commit the lock file and use a frozen-lockfile mode in CI where the package manager supports it.

A library intended for others to depend on has a different problem: pinning its dependencies too tightly can cause conflicts. That is a deliberate trade-off, but an application should favour reproducibility.

## The dependency security workflow

A practical loop has five steps.

1. Inventory: generate and commit a lock file, and produce an SBOM so you know exactly what is present. See [[Software-Bill-of-Materials]].
2. Detect: run SCA on every build and monitor advisories continuously. See [[Software-Composition-Analysis]].
3. Triage: decide which findings matter now, considering severity, whether a fix exists, exposure, and reachability.
4. Update: upgrade the direct dependency that resolves the issue, regenerate the lock file, and review the diff for breaking changes.
5. Verify: run tests, re-scan, and confirm the finding clears. Then deploy through the normal patch process, linking to Module 4 and Module 5.

The speed of this loop matters more than perfection. A team that can upgrade a vulnerable dependency within a day is safer than one with a perfect policy that takes a month.

## Tooling: pip-audit

`pip-audit` checks Python environments and requirement files against the Python advisory database. It is maintained as an official Python Packaging Authority tool.

Installation in a lab virtual environment:

```bash
python -m pip install pip-audit
```

Audit the current environment:

```bash
pip-audit
```

Audit a lock or requirements file:

```bash
pip-audit -r requirements.txt
```

What the flags do: `-r` reads requirements from a file instead of the installed environment. The tool prints a table with package, installed version, advisory identifier, fixed version, and a short description, then a summary. No elevated privileges are needed, but network access to the advisory database is required unless using an offline database option. Expected output on a clean environment is a message reporting zero vulnerabilities. Common errors include an unsupported requirement syntax or a network failure.

To remediate in the lab, upgrade the affected package with `python -m pip install --upgrade <package>`, regenerate any lock file, and re-run `pip-audit` to confirm the advisory is gone. Always run the project's test suite after an upgrade, because major version bumps can change behaviour.

> [!warning]+ Upgrade inside the lab
>
> Use a virtual environment so an upgrade affects only the project. Running `pip install --upgrade` globally on a shared machine can break unrelated tools.

## Tooling: npm audit

`npm audit` checks a Node.js project's dependency tree against npm's advisory database and suggests fixes.

In a lab project directory:

```bash
npm audit
```

Behaviour: it reads `package-lock.json`, queries the advisory service, and prints a report grouped by severity with package names, advisory titles, the path of dependent packages, and fix availability. Exit codes reflect findings, which makes it usable in CI. No elevated privileges are required; network access is needed.

Apply suggested fixes in the lab:

```bash
npm audit fix
```

This upgrades packages within semver-compatible ranges and updates the lock file. Some fixes require a breaking change and need `npm audit fix --force`, which should be used carefully and only after reviewing the changes, because it can install major versions. Verify with `npm audit` again and run the test suite. An illustrative report line might show a moderate advisory in `example-lib` reachable through `web-framework`; the exact content is illustrative and depends on the project.

## Automated updates: Dependabot and Renovate

Scanning tells you about a problem; automation helps you fix it continuously.

- Dependabot is a GitHub service that monitors manifests and lock files and opens pull requests when a dependency has a security advisory or a newer version. It can group updates and be configured with schedules and ignore rules. Security updates are typically prioritised.

- Renovate is a similar tool from Mend that supports many hosting platforms and package ecosystems. It offers fine-grained scheduling, grouping, and auto-merge policies.

Both work by creating a small, reviewable change: one dependency upgraded, the lock file regenerated, and the CI results attached. This is much easier to review than a large manual upgrade. Security-focused configurations often auto-merge low-risk patch updates after checks pass, while requiring review for major versions.

> [!important]+ Automation does not remove judgement
>
> An automated pull request can still break the build or introduce a behavioural change. Require passing tests and a human review for meaningful upgrades. Configure auto-merge narrowly, if at all, and keep an audit trail.

## Dependency confusion and registry hygiene

A supply-chain attack relevant to dependency management is dependency confusion. It happens when a build tool resolves an internal package name from a public registry instead of a private one, allowing an attacker who published a package with that name to inject code.

Defences include:

- Use scoped or namespaced internal package names that cannot collide with public ones.
- Configure the package manager to use a private registry for internal scopes.
- Commit lock files with integrity hashes so substituted artifacts are detected.
- Use a proxy repository that controls which external packages are allowed.
- Monitor for unexpected new dependencies in review. See [[Code-Review]].

These are configuration and policy controls, discussed more broadly in [[Supply-Chain-Security]].

## Common mistakes

- Declaring loose version ranges in applications and omitting the lock file.
- Scanning only at release, so a new advisory during development goes unnoticed.
- Ignoring transitive dependencies and dev dependencies.
- Applying `audit fix --force` or equivalent without reviewing the diff.
- Leaving automated update pull requests unmerged for months, which defeats their purpose.
- Treating a severity score as the whole decision. Consider reachability and exposure, and prefer upgrading when feasible.
- Deleting a lock file to "fix" a merge conflict, silently changing every dependency version.

## Verification in the lab

A compact exercise: create a virtual environment and a small project with one deliberately outdated package that has a known advisory. Run `pip-audit` and record the advisory identifier. Add the package as a dependency of a second, direct dependency to see how a transitive finding is reported. Pin the fixed version, regenerate the lock file, re-run the audit, and confirm zero findings. Repeat the pattern with a small Node project using `npm audit` and `npm audit fix`. In both cases run the project's tests before and after. Keep all activity in the isolated lab environment with dummy data.

## Summary

Dependency security keeps imported code from becoming an entry point. Distinguish direct from transitive dependencies, commit lock files for reproducible builds, and avoid open version ranges in applications. The workflow is inventory, detect, triage, update, and verify. `pip-audit` and `npm audit` are accessible scanners with fix commands, while Dependabot and Renovate turn detection into continuous, reviewable update requests. Good registry hygiene and scoped names defend against dependency confusion. Automate the routine, but keep review and testing in the loop so that upgrades remain safe and auditable.

## References

- [pip-audit documentation](https://pip-audit.readthedocs.io/) — Python Packaging Authority, current. Accessed 2026-11-23.
- [npm audit documentation](https://docs.npmjs.com/cli/v11/commands/npm-audit) — npm, Inc., current. Accessed 2026-11-23.
- [GitHub Dependabot documentation](https://docs.github.com/en/code-security/dependabot) — GitHub, current. Accessed 2026-11-23.
- [Renovate documentation](https://docs.renovatebot.com/) — Mend / Renovate contributors, current. Accessed 2026-11-23.
- [OWASP Dependency-Check documentation](https://owasp.org/www-project-dependency-check/) — OWASP, current. Accessed 2026-11-23.
- [NIST SP 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST, 2022. Accessed 2026-11-23.
