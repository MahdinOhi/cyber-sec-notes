---
title: Application Security Testing
aliases:
  - AppSec Test Strategy
  - Security Testing Programme
tags:
  - application-security
  - testing
  - sast
  - dast
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Application Security Testing

> [!info]+ Key idea
>
> No single testing method finds every flaw. A strong programme combines static analysis, dynamic analysis, software composition analysis, interactive testing, manual review, and penetration testing across the software lifecycle, then measures whether the combination actually reduces risk.

## Why a strategy is needed

Developers and managers often ask "which security scanner should we buy?". That question skips the real design problem. Different techniques see different things at different times: static analysis reads source code, dynamic analysis attacks a running application, composition analysis inspects dependencies, and a human reviewer understands intent and business logic. A strategy decides which method answers which question, when it runs, who acts on the result, and how success is measured.

The guiding idea is "shift left" (test as early as possible, when fixes are cheap) combined with "shift right" (keep testing in production-like environments, where real configuration matters). Neither replaces the other.

> [!warning]+ Scope and safety
>
> All testing described here is for an authorized lab: local repositories, isolated virtual machines, and containerised intentionally vulnerable applications such as OWASP Juice Shop. Take a snapshot first. Never scan or test systems you do not own or have written permission to assess. Use dummy credentials only.

> [!note]+ Relationship to other notes
>
> The individual methods are explained in depth in [[Static-Application-Security-Testing]], [[Dynamic-Application-Security-Testing]], [[Software-Composition-Analysis]], and [[Interactive-Application-Security-Testing]]. This note builds the strategy around them. [[Security-Testing-Automation]] puts the pipeline in CI. [[Supply-Chain-Security]] and [[Software-Bill-of-Materials]] provide the artefact context.

---

## Level 1: the six methods at a glance

| Method | What it examines | When it runs | Strength | Weakness |
|---|---|---|---|---|
| SAST (static application security testing) | Source code, without running it | On commit and in the IDE | Finds flaws early; points to exact lines | False positives; misses runtime/config issues |
| DAST (dynamic application security testing) | A running application from the outside | Against a test/staging deployment | Sees real behaviour and configuration | Needs a running app; cannot see source; limited coverage |
| SCA (software composition analysis) | Third-party dependencies | On commit and at build | Finds known vulnerable libraries fast | Cannot find flaws in your own code; needs good inventory |
| IAST (interactive application security testing) | Code execution inside the running app | During functional tests | Precise line-level findings at runtime | Requires an agent; language support varies |
| Manual code review | Code plus design intent | Before release and on critical changes | Finds logic and design flaws tools miss | Slow; depends on skill; not exhaustive |
| Penetration testing | The whole deployed system by a human expert | Periodic and before major releases | Finds chained, real-world attack paths | Point-in-time; expensive; not a substitute for continuous testing |

Each method answers a different question. SAST asks "does the code contain a dangerous pattern?". DAST asks "can I exploit the running application?". SCA asks "do any dependencies have known vulnerabilities?". Manual review asks "does this design make sense?". Penetration testing asks "can a skilled attacker combine weaknesses to reach a goal?".

## Level 1: defence in depth across the lifecycle

Tests are most effective when distributed across the secure SDLC ([[Secure-Software-Development-Lifecycle]]):

- Design: threat modelling ([[Threat-Modeling-for-Applications]]) identifies what could go wrong before code exists.
- Coding: developer IDE plugins and pre-commit hooks provide instant feedback.
- Commit/build: SAST, SCA, and secret scanning run automatically on every change.
- Test/staging: DAST and IAST exercise the running application with realistic data.
- Pre-release: manual review of critical code and a focused penetration test.
- Production: continuous monitoring, bug bounty reports, and periodic re-assessment.

A flaw found at design time may cost minutes to fix; the same flaw found in production may cost a breach. This is the economic argument for shifting left while keeping later checks.

## Level 2: the detection pipeline

The methods feed a common triage and remediation flow. Without that flow, more scanners simply create more noise.

```mermaid
flowchart TD
    subgraph Sources["Finding sources"]
        SAST["SAST on commit"]
        SCA["SCA on dependencies"]
        SEC["Secret scanning"]
        DAST["DAST on staging"]
        IAST["IAST during tests"]
        REV["Manual review"]
        PENT["Penetration test"]
    end
    SAST --> N["Normalise findings (SARIF)"]
    SCA --> N
    SEC --> N
    DAST --> N
    IAST --> N
    REV --> N
    PENT --> N
    N --> T["Triage: deduplicate, validate, score"]
    T --> Q{False positive?}
    Q -->|yes| W["Document suppression / tune rule"]
    Q -->|no| A["Assign owner and severity SLA"]
    A --> FIX["Developer remediates"]
    FIX --> RET["Retest to verify"]
    RET --> M["Metrics and trend reporting"]
```

The diagram shows why normalisation matters: seven sources produce findings in different formats, and a single triage step turns them into actionable work. The retest loop is essential: a finding is not closed until a test proves the fix. Suppressions must be documented and time-limited, not silent.

> [!tip]+ SARIF as a common language
>
> SARIF (Static Analysis Results Interchange Format) is a standard JSON format for static-analysis output. Many SAST and secret-scanning tools emit SARIF, which lets a single dashboard ingest and deduplicate results. See [[Security-Testing-Automation]] for how CI uploads SARIF to code-scanning systems.

## Level 2: coverage and what it means

Coverage can be measured in several ways, and confusing them leads to misleading reports:

- Code coverage: the percentage of source lines or branches exercised by tests. High code coverage does not mean high security coverage; a function can be executed without being tested for hostile input.
- Vulnerability-class coverage: which classes from OWASP Top 10, OWASP API Top 10, or CWE are covered by at least one test or rule. This is a better security measure.
- Asset coverage: the percentage of repositories, services, and deployments actually scanned. An excellent scanner applied to half the estate leaves half the risk.
- Requirement coverage: which security requirements from [[Security-Requirements]] and OWASP ASVS are verified by automated or manual tests.

OWASP ASVS (Application Security Verification Standard) is a useful coverage catalogue: its chapters list verification requirements across authentication, session management, access control, cryptography, error handling, data protection, and more. Mapping tests to ASVS chapters reveals gaps.

## Level 2: metrics that drive improvement

Useful metrics answer "is risk going down and is the process healthy?":

- Mean time to remediate (MTTR), split by severity. Falling MTTR means the team fixes faster.
- Open critical/high findings over time. The absolute backlog matters less than its trend.
- False-positive rate per tool. High rates waste developer time and erode trust.
- Scan coverage across repositories and environments. Track the unscanned fraction explicitly.
- Escape rate: vulnerabilities found in production that earlier testing should have caught. A rising escape rate means the pipeline is missing something.
- Reopen rate: findings that recur after being marked fixed. High values suggest weak retesting.

Avoid vanity metrics such as total findings (more findings can mean better detection, not worse security) or "number of scans run" without outcomes. Pair every metric with a decision it will inform.

## Level 3: common mistakes

- Treating a clean scan as proof of safety. Tools miss logic flaws and novel bugs.
- Running DAST only once before release, when there is no time to fix anything.
- Ignoring low-severity findings that chain into a serious attack path.
- Letting false positives accumulate until developers disable the tool.
- Scanning only the main branch and missing feature branches where code is first introduced.
- Failing to retest after a fix, so regressions go unnoticed.
- Measuring activity instead of outcomes.

## Level 4: building the strategy in the lab

A step-by-step plan for a small lab project:

1. Inventory the assets: list repositories, services, and deployed versions. You cannot test what you cannot see.
2. Choose the coverage framework: map OWASP ASVS chapters and the OWASP Top 10 categories to tests.
3. Implement SAST (for example Bandit or Semgrep) and SCA (for example pip-audit or OWASP Dependency-Check) in the local CI pipeline. See [[Security-Testing-Automation]].
4. Add secret scanning to catch committed credentials, as described in [[Secrets-Detection]].
5. Deploy the app to a local container and run DAST with OWASP ZAP against that isolated instance only.
6. Add IAST instrumentation during functional tests if the language and tool support it.
7. Schedule a manual review of authentication, authorization, and cryptography code using a checklist derived from this module.
8. Run a scoped penetration test against the lab app, practising the chained attack paths described in [[Threat-Modeling-for-Applications]].
9. Normalise all findings into a tracker with severity, owner, and due date.
10. Report the metrics above monthly and adjust the strategy based on escape rate and false-positive rate.

Verification that the strategy works: plant a known vulnerable function in the lab app (for example the SQL injection sample from [[SQL-Injection-Fundamentals]]) and confirm at least one method detects it; fix it and confirm the retest passes. This end-to-end exercise validates the pipeline rather than individual tools.

## Level 5: advanced considerations

- Risk-based orchestration. Run expensive manual tests only on high-risk changes; run cheap automated checks on everything. Risk signals include changes to authentication code, new dependencies, and internet-facing services.
- Attack surface management. Continuously discover deployed assets so testing coverage tracks the real estate rather than a stale list.
- Feedback to developers. Findings delivered in the developer's IDE or pull request, with a clear fix example, are far more likely to be fixed than tickets in a separate system.
- Bug bounty and responsible disclosure. External researchers extend testing reach; define scope, safe-harbour rules, and a triage process before launching one.
- Compliance alignment. Map evidence from the testing programme to standards such as ISO 27001, SOC 2, PCI DSS, and NIST SSDF ([[Supply-Chain-Security]]) so audits reuse the same artefacts.
- Tool evaluation. Before adopting a scanner, measure its detection and false-positive rates against a benchmark containing known vulnerabilities (for example OWASP Benchmark or a curated lab corpus). Choose on measured performance, not marketing claims.
- Regulated environments. Where a standard such as PCI DSS or FIPS applies, confirm that the testing tools and configurations satisfy the relevant requirement, and retain evidence of each scan and its outcome. Map testing evidence to the control framework early so an audit does not become a scramble to reconstruct history.
- Ownership. Every finding needs a named owner and a due date derived from severity. A tracker without ownership is a list of good intentions; the metric that matters is how quickly owned findings close.

---

## References

- [OWASP Application Security Verification Standard 4.0.3](https://owasp.org/www-project-application-security-verification-standard/) — OWASP, 2021. Accessed 2026-11-23.
- [OWASP Software Assurance Maturity Model (SAMM)](https://owasp.org/www-project-samm/) — OWASP, current version. Accessed 2026-11-23.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP, current version. Accessed 2026-11-23.
- [NIST Special Publication 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://doi.org/10.6028/NIST.SP.800-218) — NIST, February 2022. Accessed 2026-11-23.
- [SARIF specification](https://sarifweb.azurewebsites.net/) — SARIF technical working group (OASIS), version 2.1.0. Accessed 2026-11-23.
- [OWASP Benchmark Project](https://owasp.org/www-project-benchmark/) — OWASP, current version. Accessed 2026-11-23.
