---
title: Security Testing Automation
aliases:
  - CI Security Automation
  - Automated Security Gates
tags:
  - application-security
  - ci-cd
  - automation
  - sarif
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Security Testing Automation

> [!info]+ Key idea
>
> Automated security testing makes checks repeatable and cheap: every commit can be scanned without a human scheduling it. The hard part is not running tools, it is designing gates that block real risk without drowning developers in false positives, and handling the artefacts produced safely.

## Why automate security testing

Manual testing is slow and inconsistent. Automation runs the same checks on every change, at a time when the developer still has the context to fix the issue. The goals are:

- Consistency: the same rules apply to every commit and every repository.
- Speed: feedback arrives in minutes, not weeks.
- Coverage: checks run on every branch, not only the release branch.
- Evidence: results are stored as artefacts that support audits and trends.

Automation belongs in CI/CD (continuous integration / continuous delivery). It complements, never replaces, manual review and penetration testing (see [[Application-Security-Testing]]).

> [!warning]+ Scope and safety
>
> All pipelines and commands here are for an authorized lab: a local or personal CI project with dummy credentials and test data. Never put real tokens in a workflow file, never point a DAST scan at a production or third-party system, and never weaken a real organisation's pipeline gates without change control. Take a snapshot of the lab environment first.

> [!note]+ Relationship to other notes
>
> [[Application-Security-Testing]] provides the strategy this note implements. [[Secrets-Detection]] explains secret scanning; [[Static-Application-Security-Testing]], [[Dynamic-Application-Security-Testing]], and [[Software-Composition-Analysis]] explain the tools. [[Supply-Chain-Security]] covers protecting the pipeline itself, and [[Software-Bill-of-Materials]] covers the SBOM artefact that can be attached to a build.

---

## Level 1: what a security pipeline does

A security-aware CI pipeline performs a familiar sequence with added checks:

1. Developer pushes code to a branch; a webhook starts the pipeline.
2. The runner checks out source, sets up the language runtime, and installs dependencies from a pinned lockfile.
3. Fast checks run first: secret scanning, SAST, SCA, and formatting/linting.
4. Tests run. For an application, a staging deployment is started in an isolated container and DAST is pointed at that local instance.
5. Results are converted to a common format (SARIF), published, and evaluated against gates.
6. If gates pass, the artefact is built, signed, and published with provenance. If gates fail, the pipeline stops and reports why.

The order matters: cheap, fast checks run before slow ones, so a developer learns about a hardcoded secret in seconds rather than after a ten-minute deployment.

## Level 1: the secure CI flow

```mermaid
flowchart TD
    A["Developer push / pull request"] --> B["Isolated runner checks out source"]
    B --> C["Install dependencies from pinned lockfile"]
    C --> D["Secret scan + SAST + SCA + license check"]
    D --> E{Fast gates pass?}
    E -->|no| X["Fail fast; report findings in PR"]
    E -->|yes| F["Build artefact in clean environment"]
    F --> G["Deploy to isolated staging container"]
    G --> H["DAST / IAST against local target only"]
    H --> I{Dynamic gates pass?}
    I -->|no| X
    I -->|yes| J["Generate SBOM + provenance"]
    J --> K["Sign artefact (Sigstore/cosign)"]
    K --> L["Publish to registry; attach reports as artefacts"]
    L --> M["Deploy using short-lived credentials"]
```

The diagram highlights three security properties: the pipeline uses an isolated runner and pinned inputs (left side), gates stop progress at two points, and publishing is signed and paired with an SBOM (right side). Notice that DAST targets a local staging container only, never a production or third-party host.

## Level 2: GitHub Actions example

The following lab workflow runs Python security tools and uploads SARIF. It uses only dummy values.

```yaml
# .github/workflows/lab-security.yml  (lab project only)
name: Lab Security Checks
on: [push, pull_request]

permissions:
  contents: read
  security-events: write

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install lab dependencies
        run: |
          python -m pip install --upgrade pip
          python -m pip install -r requirements.txt

      - name: Secret scan (gitleaks)
        uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: SAST (Bandit -> SARIF)
        run: |
          python -m pip install bandit
          bandit -r app -f sarif -o bandit.sarif || true

      - name: Dependency audit
        run: |
          python -m pip install pip-audit
          pip-audit -r requirements.txt

      - name: Upload SARIF
        uses: github/codeql-action/upload-sarif@v3
        with:
          sarif_file: bandit.sarif

      - name: Upload reports as artefacts
        uses: actions/upload-artifact@v4
        with:
          name: lab-security-reports
          path: |
            bandit.sarif
          retention-days: 14
```

Line by line explanation of the important parts:

- `on: [push, pull_request]` runs the workflow on every push and pull request, so checks are not limited to the main branch.
- `permissions:` grants only read access to repository contents and write access to security events, following least privilege. The default token is otherwise broader.
- `actions/checkout@v4` and `actions/setup-python@v5` fetch the code and install Python 3.11. In a hardened pipeline, pin these to a full commit SHA rather than a mutable major-version tag (see [[Supply-Chain-Security]]).
- `pip install -r requirements.txt` should use a lockfile with hashes in a real project; add `--require-hashes` when available.
- `gitleaks-action` scans for committed secrets and fails the job if it finds them. `${{ secrets.GITHUB_TOKEN }}` is the automatically provided short-lived token, not a hardcoded credential.
- `bandit -r app -f sarif -o bandit.sarif` runs static analysis on the `app` directory and writes SARIF. The trailing `|| true` prevents a finding from failing this step immediately; gating is handled deliberately below, and uploading still occurs. Remove it when you want Bandit findings to fail the build directly.
- `pip-audit -r requirements.txt` checks dependencies for known vulnerabilities and exits non-zero when it finds them, which fails the job by default.
- `upload-sarif` publishes Bandit results to the repository's code-scanning dashboard, where findings appear on pull requests.
- `upload-artifact` stores the report for 14 days so engineers and auditors can retrieve it. Set the shortest retention that meets your policy.

> [!important]+ Pin actions in real pipelines
>
> Using `@v4` tags in the lab is convenient but mutable: a compromised tag could change the action's code. Production pipelines should pin `uses:` to a full 40-character commit SHA and update deliberately. This is the same dependency-provenance discipline described in [[Supply-Chain-Security]].

## Level 2: gating strategy

A gate is a rule that decides whether the pipeline continues. Good gates are strict about what matters and tolerant of noise:

- Block the build on: detected secrets, critical/high vulnerabilities with known fixes, and SAST findings in critical code paths (authentication, authorization, cryptography, deserialisation).
- Warn but do not block on: low-severity findings, new dependency licenses under review, and stylistic issues.
- Baseline existing findings: when introducing a scanner to a legacy project, record the current set and block only on new findings, then work the baseline down over time. This avoids paralysing development on day one.
- Use severity thresholds and exception paths: a documented, time-limited suppression with owner approval is better than a silently disabled rule. Track expiring suppressions as technical debt.

> [!tip]+ Gating principle
>
> A gate that always passes is theatre; a gate that blocks on every low-severity warning will be disabled. Tune with measured false-positive rates (see [[Application-Security-Testing]]) and revisit thresholds quarterly.

## Level 2: false-positive management

False positives (findings that are not real problems) erode trust. Manage them explicitly:

1. Validate each new rule against a small codebase with known-good and known-bad examples before enabling it as a gate.
2. Deduplicate findings across tools using SARIF and a common tracker.
3. Suppress with justification: record why an item is a false positive, who approved it, and an expiry date. Many scanners support inline annotations such as `# nosec` for Bandit; require a linked ticket in the comment.
4. Tune rules rather than disabling whole tools: narrow the path scope or raise the confidence threshold.
5. Measure the false-positive rate per tool and drop tools whose rate stays high after tuning. Store metrics in the reporting step.

## Level 2: reporting and artefact handling

- Reporting: upload SARIF to code scanning so findings appear in pull requests, and publish a summary with counts by severity. Trend charts over time reveal whether risk is falling.
- Artefact handling: attach raw reports, the SBOM from [[Software-Bill-of-Materials]], and build provenance to the pipeline run. Set retention deliberately, restrict download permissions, and never place secrets in artefacts. Secret scanners must run before artefact upload so a token is not archived.
- Notifications: send gate failures to the pull request author and the owning team channel, not to a general list that nobody watches.
- Audit trail: keep an immutable record of which commit passed which gates with which tool versions, so an incident can later establish what was tested.

## Level 3: pipeline risks

The pipeline itself is an attack surface:

- A malicious pull request could alter the workflow file to exfiltrate secrets. Protect workflow files with code review and restrict secret access on fork-triggered runs.
- Third-party actions are code; pin them and review updates.
- runners that persist between jobs can leak files or credentials. Use ephemeral runners.
- Overly broad cloud credentials in a pipeline turn a compromised build into a cloud breach. Use OIDC short-lived credentials and narrow roles.
- Logs can leak secrets if a command echoes an environment variable. Mask secrets and scan logs.

## Level 4: verification in the lab

1. Commit a dummy secret string such as `lab_dummy_token_12345` to a test branch and confirm gitleaks fails the pipeline; remove it and confirm the pipeline passes.
2. Add a known vulnerable line (for example `os.system(user_input)`) and confirm Bandit reports it and the gate behaves as configured.
3. Update a dependency to a version with a known vulnerability in the lab and confirm pip-audit fails the build.
4. Confirm the SARIF file uploads and the finding appears in the code-scanning view.
5. Download the stored artefact and confirm it contains the reports and SBOM but no secrets.
6. Change the gate threshold and confirm a previously warning-only finding now blocks, proving the gate is enforced.

## Level 5: advanced considerations

- Merge queues and required checks. Configure the repository so a pull request cannot merge until all security checks pass, and use a merge queue to avoid races between concurrent updates.
- Policy as code. Enforce rules such as "no image without a signature" using admission controllers or registry policies, extending verification to deployment time.
- Continuous DAST. Run dynamic scans against a stable staging environment on a schedule, in addition to per-build scans, to catch configuration drift.
- Attack-path testing. Automate a small set of abuse cases derived from [[Threat-Modeling-for-Applications]] so that logic flaws are checked alongside pattern-based findings.
- Performance. Cache dependencies between runs to keep pipelines fast, but clear caches when a dependency vulnerability is announced so a poisoned cache cannot persist.
- Governance. Track tool versions, rule sets, and gate thresholds as configuration in version control, so a change to what counts as "passing" is itself reviewed.

---

## References

- [GitHub Docs: About code scanning](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning) — GitHub, current version. Accessed 2026-11-23.
- [GitHub Docs: Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions) — GitHub, current version. Accessed 2026-11-23.
- [SARIF specification (OASIS)](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html) — OASIS SARIF Technical Committee, version 2.1.0. Accessed 2026-11-23.
- [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/) — OWASP, current version. Accessed 2026-11-23.
- [NIST Special Publication 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://doi.org/10.6028/NIST.SP.800-218) — NIST, February 2022. Accessed 2026-11-23.
- [gitleaks documentation](https://github.com/gitleaks/gitleaks) — gitleaks project, current version. Accessed 2026-11-23.
