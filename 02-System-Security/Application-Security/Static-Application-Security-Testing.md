---
title: Static Application Security Testing
aliases:
  - SAST
  - Static Code Analysis
tags:
  - system-security
  - application-security
  - sast
  - testing
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Static Application Security Testing

> [!info]+ Key idea
>
> Static application security testing (SAST) analyses source code, bytecode, or binaries without running the application, looking for patterns that could become security flaws. It is a white-box technique that finds issues early, scales to whole codebases, and fits naturally into continuous integration, but it produces false positives and cannot decide whether a suspicious pattern is actually reachable or harmful in context.

## What SAST is and where it fits

Static analysis is the automated equivalent of a reviewer who reads every line. Instead of a human, a engine builds models of the code and applies rules. The input is source code or a compiled artifact; the output is a list of findings, each pointing to a file, line, rule, and severity.

SAST sits in the implementation and testing phases of [[Secure-Software-Development-Lifecycle]]. It is most effective when run in three places:

- In the developer's editor, for immediate feedback on the code being written.
- In continuous integration (CI) on every commit or pull request, so findings appear at review time.
- Periodically across the whole repository, to catch issues in code that predates the tool.

It complements [[Code-Review]] by handling breadth and repetition, leaving humans to judge intent. It complements [[Dynamic-Application-Security-Testing]] because it can see into code paths that a running test never reaches.

> [!note+] Static versus dynamic, in one sentence
>
> SAST reads the code without running it; DAST runs the application and attacks it from outside without seeing the code. IAST, described in [[Interactive-Application-Security-Testing]], sits between them by instrumenting the running application.

## How a SAST engine works

Modern SAST tools combine several analysis techniques. Understanding them explains both the power and the limits of the results.

### Pattern and rule matching

The simplest layer matches code against known unsafe patterns: a call to a dangerous function, a concatenation followed by a database execution, a configuration value set to an insecure default. Rules are written for specific languages and frameworks. This layer is fast and explainable but shallow.

### Abstract syntax trees

A parser converts source text into an abstract syntax tree (AST), a structured representation of the program's grammar. Rules can then match structures rather than raw text, so a rename of a variable does not break a rule. Semgrep, for example, expresses rules as code-like patterns that match syntax across many languages.

### Data flow analysis

Data flow analysis tracks where values come from and where they go. A tool builds a graph of assignments and calls, then asks whether a particular value can reach a particular location. This is how it recognises that a variable assigned from a request parameter is later used in a query.

### Taint analysis

Taint analysis is data flow with a security label. The engine marks certain sources as tainted (untrusted), such as HTTP request parameters, file contents, or environment variables. It follows the taint through assignments and function calls. If tainted data reaches a sensitive sink (a dangerous operation) without passing through a sanitiser (a validation or encoding function), the tool reports a potential vulnerability.

```mermaid
flowchart LR
    S["Source: HTTP parameter"] --> A["Assignment to variable"]
    A --> C["String concatenation"]
    C --> K["Sink: SQL execute"]
    S -.->|"taint tracked through transforms"| K
    V["Sanitiser: parameter binding"] -->|"clears taint"| OK["No finding"]
    C -.->|"no sanitiser applied"| K
```

In the diagram, the solid path from source to sink is what the engine looks for. The dotted annotations show the taint travelling with the value. If a recognised sanitiser appears on the path, the taint is cleared and no finding is produced. The hard part is that real programs have many paths, branches, and library calls, so the engine must approximate. That approximation is where false positives and false negatives come from.

### Control flow and interprocedural analysis

More advanced engines model the order in which statements execute and follow values across function and file boundaries. This reduces some false positives, because the tool can see that a value is validated in a caller before being used in a callee. It increases cost and complexity, and is why commercial tools often perform deeper analysis than lightweight linters.

### Compiled and binary analysis

Some SAST tools work on bytecode or binaries, which helps when source is unavailable or when the build step generates code. They trade precision for breadth and are less common in a learning lab than source-based tools.

## False positives, false negatives, and triage

A false positive is a finding that is not a real flaw. A false negative is a real flaw the tool missed. Both are inevitable.

Common causes of false positives:

- The tool cannot see that a value is validated by a helper function it does not understand.
- A dangerous sink is used with data that is actually constant or internally generated.
- A framework provides implicit protection the rule set does not know about.
- Test code or dead code is scanned as if it were production.

Common causes of false negatives:

- The taint passes through a custom wrapper the tool does not model.
- The flaw is a logic or authorisation issue with no recognisable pattern.
- The vulnerability lives in a dependency rather than in first-party code; that is the job of [[Software-Composition-Analysis]].
- The code is generated at runtime or relies on reflection.

Triage is the process of deciding what to do with each finding. A practical triage workflow:

1. Confirm reachability: can an attacker actually control the source and reach the sink? Trace the path in the code.
2. Confirm impact: if the path is real, what would the attacker gain?
3. Classify: true positive, false positive, or needs more information.
4. Act: fix true positives, suppress false positives with a reason and an expiry, and investigate unknowns.
5. Tune: add a rule, a sanitiser annotation, or a path exclusion so the same false positive does not recur.

> [!important]+ Never suppress blindly
>
> Suppressing a finding without understanding it is how real vulnerabilities survive. Require a short justification and a named owner for every suppression, and review suppressions periodically. This mirrors the exception guidance for gates in [[Secure-Software-Development-Lifecycle]].

## Tool examples: Bandit for Python

Bandit is an open-source SAST tool maintained under the PyCQA organisation that scans Python code for common security issues. It parses code into an AST and runs plugins that look for problematic calls and patterns.

Installation in a lab virtual environment:

```bash
python -m pip install bandit
```

Run it against a lab directory:

```bash
bandit -r ./lab_app -f txt
```

What the flags do: `-r` recurses into the directory; `-f txt` selects the plain-text report format (other options include JSON and HTML for CI). No elevated privileges are needed. Expected output is a list of findings with issue IDs, severity, confidence, file, line, and a short description, followed by a metrics summary. An illustrative excerpt:

```text
>> Issue: [B602:subprocess_popen_with_shell_equals_true] subprocess call with shell=True identified
   Severity: High   Confidence: High
   Location: lab_app/net.py:12
```

That excerpt is illustrative; exact formatting varies by version. Bandit's issue IDs begin with B (for example B105 for a hardcoded password string). In an authorised lab, scanning deliberately vulnerable code should produce findings that you then fix and re-scan until the count drops.

Limitations: Bandit is Python-specific, designed for speed, and its rules cover common patterns rather than deep interprocedural analysis. It can report test credentials as hardcoded passwords, which is a typical false positive requiring triage.

## Tool examples: Semgrep

Semgrep is an open-source static analysis tool that matches code patterns expressed in a syntax similar to the language being analysed. It supports many languages and is useful for both security rules and organisation-specific conventions.

Installation:

```bash
python -m pip install semgrep
```

Run a rule pack against a lab repository:

```bash
semgrep --config p/python ./lab_app
```

What this does: `--config p/python` selects Semgrep's maintained Python rule pack from its registry; the trailing path is the target. The tool prints findings with rule IDs, severity, file, line, and the matched code snippet. No special privileges are required. An illustrative result might flag `subprocess` with `shell=True` or a Django query built from string formatting.

A custom rule can encode a local convention. For example, a rule can match any use of a dangerous function in the project. This is valuable for enforcing the patterns discussed in [[Secure-Coding]] after a review finds them repeatedly.

Limitations: pattern rules are only as good as their author. They may miss semantically equivalent code written differently and may flag safe uses. Treat Semgrep results as candidates for triage, not verdicts.

## Continuous integration integration

The value of SAST multiplies when it runs automatically. A typical pipeline stage:

```mermaid
flowchart LR
    C["Developer commits"] --> CI["CI job checks out code"]
    CI --> D["Install dependencies in clean environment"]
    D --> S["Run SAST and secret scan"]
    S --> G{"Findings above threshold?"}
    G -->|"Yes"| F["Fail build and report to author"]
    G -->|"No"| T["Continue to tests and build"]
```

Key design decisions for the pipeline:

- Run on pull requests so findings appear during review, not after merge.
- Set a threshold that fails the build for high-severity, high-confidence findings, while reporting lower ones as warnings. Starting too strict creates alert fatigue and encourages suppression.
- Keep findings stable by scanning the whole repository consistently, or use baseline comparison to report only new issues in a diff.
- Store reports as build artifacts so reviewers can inspect them.
- Combine with dependency and secret scanning; SAST does not detect either. See [[Dependency-Security]] and [[Secrets-Detection]].
- Ensure the scanner environment matches the project language version; a mismatch can break parsing.

> [!warning]+ Pipeline security
>
> Scanning untrusted code in CI means executing tooling in the presence of that code. Keep the runner isolated, use pinned tool versions, and do not expose production credentials to the job. This is a supply-chain concern developed further in [[Supply-Chain-Security]].

## Evaluating a SAST tool

When choosing or tuning a tool, consider:

- Language and framework coverage for the codebase.
- Depth of analysis: pattern matching versus taint and interprocedural analysis.
- Rule quality and how quickly the rules are updated.
- False-positive rate on your own code, which is the only rate that matters.
- Integration with editor, CI, and issue tracking.
- Speed, because slow scans are skipped.
- Explainability: can a developer see the path from source to sink and understand the finding?
- Extensibility for custom rules that encode local lessons.

No single tool wins on all axes. Many teams run a fast linter locally and a deeper engine in CI.

## Common mistakes

- Running SAST once and treating the repository as clean forever.
- Fixing every finding in severity order without triage, wasting time on false positives.
- Disabling rules globally instead of suppressing specific false positives.
- Assuming a clean scan means no security bugs. Logic and design flaws are invisible to SAST.
- Scanning only first-party code and ignoring dependencies.
- Letting scanner output become noise nobody reads; tune until findings are actionable.

## Verification in the lab

A simple, effective exercise: create a local Git repository with a file containing a command-injection pattern and a hardcoded password. Run Bandit, record the findings. Fix the code using the patterns in [[Secure-Coding]] and [[Secrets-Detection]], then re-run and confirm the findings disappear. Repeat with Semgrep and a custom rule that encodes one specific pattern learned from [[Code-Review]]. This demonstrates both detection and the feedback loop that makes SAST useful.

## Summary

SAST finds security flaws by analysing code without running it. Engines combine pattern matching, abstract syntax trees, data flow, taint tracking, and control-flow analysis to follow untrusted sources toward dangerous sinks. Because the analysis approximates real behaviour, false positives and false negatives are unavoidable and must be handled by structured triage with justified suppressions. Bandit and Semgrep are accessible lab-ready examples, each with distinct strengths. Integrated into CI with sensible thresholds, SAST gives developers early, repeatable feedback, but it must be combined with review, dynamic testing, and dependency analysis because it cannot see logic flaws or third-party code.

## References

- [OWASP Static Analysis Security Testing (SAST)](https://owasp.org/www-community/Source_Code_Analysis_Tools) — OWASP, current. Accessed 2026-11-23.
- [Bandit documentation](https://bandit.readthedocs.io/) — PyCQA / OpenStack, current. Accessed 2026-11-23.
- [Semgrep documentation](https://semgrep.dev/docs/) — Semgrep Inc., current. Accessed 2026-11-23.
- [OWASP Code Review Guide 2.1](https://owasp.org/www-project-code-review-guide/) — OWASP, 2017. Accessed 2026-11-23.
- [NIST SP 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST, 2022. Accessed 2026-11-23.
