---
title: Secrets Detection
aliases:
  - Secret Scanning
  - Hardcoded Credential Detection
tags:
  - system-security
  - application-security
  - secrets
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# Secrets Detection

> [!info]+ Key idea
>
> Secrets detection finds credentials that were accidentally committed to source code or configuration: API keys, tokens, private keys, and passwords. It combines pattern matching, entropy analysis, and file checks, and it is only half the job, because detection must be paired with immediate rotation of anything that was exposed.

> [!warning]+ Authorized-lab scope
>
> Use only dummy credentials in examples, such as `P@ssw0rd-Lab-Only` and obviously fake keys. Never paste a real token into a note, a test fixture, or a commit. If you ever discover a real secret in a repository, treat it as compromised and rotate it; deleting the commit is not enough.

## Why hardcoded secrets are dangerous

A secret is a value that grants access: an API key, an access token, a database password, a private key, or a session signing key. When it is written into source code, several bad things follow.

- Everyone with repository access has the credential, including people who should not, and every clone and backup carries a copy.
- The secret is exposed in logs, error messages, and build artifacts derived from the code.
- Removing it from the current version does not remove it from history, so anyone who cloned earlier still has it.
- Rotation becomes painful because you must find every place the value is embedded before changing it.

Attackers actively scan public repositories for leaked keys. Automated bots can find and use a committed credential within minutes of a push. This is why secret scanning is one of the highest-value automated checks a team can adopt, and why detection without rotation is inadequate.

The proper design is to keep secrets outside code entirely, injecting them at runtime from a secret manager or protected environment configuration. That side is covered in [[Secrets-Management]] in Module 3; this note focuses on finding and responding to leaks.

## What detection looks for

Secret scanners use several signals, usually in combination.

### Pattern and signature detection

Many secret formats have a recognisable prefix or structure. Cloud provider keys, token formats, and private-key headers have distinctive strings. A scanner keeps a catalogue of regular expressions and checks files for matches. For example, a private key block begins with a recognisable header line, and many vendor keys start with a fixed prefix followed by a long alphanumeric body.

Pattern detection is precise when a format is known, but it misses secrets that do not follow a published format, such as an ordinary password assigned to a variable.

### Entropy analysis

Entropy, in this context, is a measure of how random-looking a string is. A human-chosen password like `summer2026` has low entropy; a 40-character random token has high entropy. A scanner can compute the Shannon entropy of string values and flag those above a threshold, especially when they appear assigned to variables with suggestive names such as `api_key`, `token`, or `password`.

Entropy detection finds previously unknown secret formats, which is its strength, but it produces more false positives: a long hash, a base64-encoded asset, or a commit identifier can look random without being a credential.

### Keyword and context rules

Scanners look for assignment patterns and variable names associated with secrets. Combining a suggestive name with a high-entropy value is a strong signal. Context rules also include known file names such as `.env`, credential files, and key files.

### File and metadata checks

Some secrets are files rather than lines: private key files, keystore files, and configuration files with known sensitive names. Scanners check for these directly, sometimes using hashes of known sensitive files.

### Git history scanning

Because deleting a secret from the current version leaves it in history, effective scanning examines every commit, not just the working tree. This is slower but necessary for a full audit. Pre-commit hooks and push protection cover new commits; a separate full-history scan covers the past.

```mermaid
flowchart TD
    A["Source and config files"] --> B["Pattern rules"]
    A --> C["Entropy analysis"]
    A --> D["Filename and context rules"]
    B --> E["Candidate findings"]
    C --> E
    D --> E
    E --> F{"Confirm: is it a real secret?"}
    F -->|"Yes"| G["Rotate first, then remove and purge"]
    F -->|"No"| H["Baseline or suppress with reason"]
    I["Git history"] --> J["Historical scan"]
    J --> E
```

The diagram shows that multiple detectors feed a candidate list, which must be confirmed. The confirmation step is essential: scanners produce noise, and the cost of ignoring a real secret is high while the cost of rotating a false positive is modest. The response order, rotate before removing, is the key operational point.

## Tool concepts: GitLeaks and trufflehog

Two widely used open-source tools illustrate the category. Both are introduced conceptually here; procedures belong in labs.

### GitLeaks

GitLeaks is an open-source secret scanner written in Go. It scans Git repositories, files, and directories using a rule catalogue of regular expressions and keywords. It can run as a command-line tool, in CI, or as a pre-commit hook. Concepts to know:

- Rules define what to match, with an identifier, a pattern, and keywords that must be present nearby.
- A baseline file records known acceptable findings so they are not reported repeatedly; useful for legacy repositories.
- Exit codes indicate whether findings were found, which lets CI fail a build.
- Docker images and GitHub Actions integrations exist for pipeline use.

A typical lab command scans the current repository:

```bash
gitleaks detect --source . --report-format json --report-path gitleaks-report.json
```

Purpose and behaviour: `detect` scans repository content including history; `--source` sets the target; `--report-format` and `--report-path` write results to a file for review. No elevated privileges are required. Expected output is a summary with the number of findings and a JSON file listing file, line, rule identifier, and the matched secret (which should be a dummy value in the lab). Common errors include a missing Git repository when history scanning is requested. Verify by creating a commit with an obvious dummy secret and confirming a finding appears.

### trufflehog

trufflehog is another open-source scanner with a different emphasis. It detects secrets using detectors for many providers and, importantly, can verify whether a found credential is still valid by making a safe check against the provider where possible. Concepts:

- Detectors are provider-specific and general patterns.
- Verification distinguishes an active credential from a revoked or fake one, which helps triage. Results are marked as verified or unknown.
- It can scan Git history, files, S3 buckets, and other sources.
- It supports a no-verification mode for offline labs.

A typical lab command:

```bash
trufflehog filesystem . --no-verification
```

Purpose: scan the current directory tree without contacting providers; `--no-verification` keeps the exercise fully local and appropriate for a lab with dummy secrets. Expected output lists findings with source, detector name, and the redacted or dummy value. Verify by planting a clearly fake key and confirming detection.

> [!important+] Do not verify real credentials casually
>
> Verification against a live provider can consume rate limits or register activity on a compromised key. In a lab with dummy values it is harmless, but in an incident, follow the organisation's response procedure and prioritise rotation.

## Pre-commit hooks and CI

Detection is most valuable before a secret enters history.

- A pre-commit hook runs locally before each commit and blocks the commit if a candidate secret is found. This is the earliest and cheapest control. The `pre-commit` framework can install GitLeaks or similar tools with a small configuration file.

- A server-side hook or push protection on the hosting platform provides a second barrier that a developer cannot skip by disabling a local hook.

- A CI job scans on every push and pull request, catching secrets that arrive through other paths and covering branches that bypass local checks.

- A scheduled full-history scan audits legacy repositories and verifies that past remediation was complete.

Defence in depth applies: use at least one local hook and one server-side or CI check. No single layer catches everything, because developers can skip local hooks and tools differ in rule coverage.

> [!warning]+ Hooks are not a substitute for rotation
>
> A hook only prevents new commits. Anything already in history remains exposed until the credential is rotated. Scan history once, rotate what you find, then enforce hooks going forward.

## Response: remediation and rotation

When a real secret is found, follow this order.

1. Treat the credential as compromised immediately. Assume it was seen by an attacker, regardless of repository visibility.
2. Rotate or revoke it at the provider first. This stops further use and is the step that actually reduces risk.
3. Update every consumer of the old secret to use the new one, preferably by moving it into a secret manager rather than a new hardcoded value.
4. Remove the secret from the current code and, if required, purge it from Git history using a history-rewriting tool. Coordinate this with teammates because rewriting history changes commit identifiers.
5. Review access logs at the provider for signs the old credential was used.
6. Add a detection rule or hook so the same format is caught next time.
7. Record the incident and the lesson in the team's log.

Deleting the line or rewriting history without rotating is the classic mistake. The old value remains valid and may already be in an attacker's hands.

## Common mistakes

- Scanning only the working tree and missing history.
- Treating every high-entropy string as a secret, producing alert fatigue, or treating every finding as noise, missing a real one.
- Committing a "fixed" version that simply moves the secret to another file.
- Rotating the secret but leaving the old value in a backup, a wiki, or a ticket.
- Disabling a noisy rule globally instead of tuning it.
- Assuming private repositories are safe from automated scanning.

## Limitations

Secret detection is probabilistic for unknown formats and dependent on rule coverage for known ones. It cannot tell whether a hardcoded value is a production credential or a harmless example without context. It also cannot protect secrets that were never committed but are exposed through logs, memory dumps, or endpoints. That is why it sits alongside [[Logging-Security]], [[Secrets-Management]], and the broader [[Supply-Chain-Security]] rather than replacing them.

## Verification in the lab

A short exercise: create a local Git repository, add a file with a dummy key such as `LAB_API_KEY = "lab-only-AAAAAAAAAAAAAAAAAAAAAAAA"`, and commit it. Run GitLeaks and trufflehog in no-verification mode and confirm both report the file. Configure a pre-commit hook and attempt a second dummy-secret commit; confirm it is blocked. Then remove the value from the code, record that in a real incident you would rotate first, and re-run the scanners to confirm a clean result (using a baseline if historical findings remain). Keep every value obviously fake.

## Summary

Secrets detection finds credentials committed to code by combining pattern rules, entropy analysis, keyword context, file checks, and history scanning. GitLeaks and trufflehog are accessible open-source examples with different emphases, the latter adding optional validity verification. Place detection in pre-commit hooks, CI, and scheduled history scans for defence in depth. The response order is non-negotiable: rotate first, then remove, then purge history, then review logs and tune rules. Detection without rotation leaves the exposed credential usable.

## References

- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — OWASP, current. Accessed 2026-11-23.
- [GitLeaks documentation](https://github.com/gitleaks/gitleaks) — Gitleaks contributors, current. Accessed 2026-11-23.
- [trufflehog documentation](https://github.com/trufflesecurity/trufflehog) — Truffle Security, current. Accessed 2026-11-23.
- [OWASP Top 10:2021 — A07:2021 Identification and Authentication Failures](https://owasp.org/Top10/A07_2021-Identification_and_Authentication_Failures/) — OWASP, 2021. Accessed 2026-11-23.
- [NIST SP 800-218: Secure Software Development Framework (SSDF) Version 1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — NIST, 2022. Accessed 2026-11-23.
