---
title: Evidence Collection
aliases:
  - Evidence Handling
  - PT Evidence Collection
tags:
  - penetration-testing
  - methodology
  - lifecycle
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Methodology
difficulty: intermediate
---

# Evidence Collection

> [!info]+ Key idea
>
> Evidence is the proof that makes a finding credible. A tester captures the minimum reliable evidence for each observation, keeps it organized and intact, and records context such as time and scope. Without evidence, a finding is only an opinion.

> [!warning]+ Authorization boundary
>
> Capture only what the rules of engagement allow. Do not copy real personal data, secrets, or third-party content into evidence files. Store evidence securely and follow the client's retention and destruction rules.

---

## 1. Definition and purpose

Evidence is recorded material that supports a finding. In penetration testing it includes command output, screenshots, request and response pairs, logs, configuration snippets, and timestamps.

The purpose is credibility and reproducibility. A reader should be able to see what the tester saw and repeat the steps. Evidence also protects the tester: it shows that actions stayed inside scope.

> [!note+] Related work
>
> Detailed evidence templates and a reporting workflow are in Module 09 (`Reporting/`). Rules for evidence management during an engagement are in Module 02 (`Rules-of-Engagement/`). This note explains evidence as a lifecycle phase.

---

## 2. Why this phase exists

Findings are easy to forget or misstate. A tester may run dozens of commands and later misremember the exact output. Evidence fixes the record at the moment of observation.

The phase also supports review. A senior tester can check whether a finding is proven. A client can verify the result. A retester can compare before and after.

A third reason is dispute handling. If a client questions a finding, evidence resolves the question. If an action is misattributed, timestamps and logs show what happened.

---

## 3. Types of evidence

A tester collects several types:

- Command output with the exact command and timestamp.
- Screenshots of a browser or application state.
- Raw request and response pairs from an intercepting proxy.
- Log excerpts from the target system.
- Configuration snippets showing the insecure setting.
- Network captures in a lab, stored carefully because they may contain sensitive data.
- A short screen recording for complex steps, if allowed.

Each type has strengths. Command output is precise. Screenshots show context. Request pairs prove the input. The tester chooses the minimum set that proves the point.

```mermaid
flowchart TD
  A["Observation during test"] --> B["Choose minimal evidence type"]
  B --> C["Capture with timestamp and context"]
  C --> D["Store in organized evidence set"]
  D --> E["Link to finding"]
  E --> F["Review for sensitive data"]
  F --> G["Include in report or appendix"]
```

The diagram ends with a review step for sensitive data. This prevents accidental exposure in a report.

---

## 4. Inputs, outputs, and decision points

Inputs: observations from all technical phases, the rules of engagement, and an evidence storage location.
Outputs: an evidence set linked to findings, with context and integrity notes.
Decision points:

- What is the minimum evidence that proves the finding?
- Is the evidence allowed by the rules?
- Does it contain sensitive data?
- How long must it be retained?
- How is integrity maintained?

Dependencies: a consistent capture method and a secure storage location. Completion: every finding has linked evidence and no sensitive data is exposed.

---

## 5. Depth level 1: fundamentals in practice

A beginner can build a simple evidence record.

Scenario: a lab test shows that an application returns an error with a stack trace.

Step 1, capture the output with context:

```bash
# Purpose: record a lab response with a timestamp for evidence.
{
  echo "Timestamp: $(date -u +%Y-%m-%dT%H:%M:%SZ)"
  echo "Command: curl -s -i http://192.168.200.10/debug"
  curl -s -i http://192.168.200.10/debug
} | tee evidence/debug_response.txt
```

Objective: produce a single file with context and output. Structure: a timestamp, the command, and the response. Expected output: a text file. Interpretation: the file proves what was observed. Common errors: missing directory causes a write error. Limitation: the output may contain internal paths, which may be sensitive. Defensive relevance: applications should not expose stack traces.

Step 2, review the file and remove any real personal data before including it in a report.

Step 3, link the file to the finding in a simple index:

```yaml
finding: debug_information_disclosure
evidence:
  - file: evidence/debug_response.txt
    captured: 2026-11-26
    scope: lab host only
    sensitivity_review: passed
```

Expected output: an index entry. Limitation: illustrative example. Defensive relevance: traceability supports review.

---

## 6. Depth level 2: core theory

Several ideas support evidence collection.

Minimum sufficient evidence. Capture enough to prove the finding, no more. Extra data increases risk and clutter.

Integrity. Evidence should not be altered after capture. A tester can store a hash, a fixed-length value derived from the file, to detect changes.

Chain of custody. A record of who captured, stored, and accessed evidence. In professional engagements this may be formal.

Context. Evidence without context is hard to interpret. Record the date, time, target, account, and command.

Reproducibility. Steps should be clear enough for another tester to repeat. Vague screenshots are weak evidence.

Sensitivity review. Evidence may contain personal data, credentials, or secrets. The tester reviews before including it in a report.

---

## 7. Depth level 3: technical internals

Several internals matter.

Timestamps. Coordinated Universal Time (UTC) is preferred because it avoids timezone ambiguity. The format `2026-11-26T10:30:00Z` is clear.

Hashes. A cryptographic hash function produces a fixed-length value from a file. If the file changes, the hash changes. A tester can record a SHA-256 hash to show integrity.

```bash
# Purpose: record a hash of an evidence file to detect changes.
sha256sum evidence/debug_response.txt
```

Expected output: a hash and file name. Interpretation: keep the hash with the evidence index. Limitation: a hash proves integrity of the stored file, not that the capture was honest. Defensive relevance: hash-based monitoring detects tampering.

Screenshots. Include the address bar or terminal prompt so the target is identifiable. Avoid capturing unrelated personal information.

Request and response pairs. An intercepting proxy stores the exact input and output. A tester exports the relevant pair, not the entire session.

Logs. A log excerpt should include the timestamp and the event. The tester records the log source and any gaps.

Storage. Evidence is stored in a controlled location with access limits. Sensitive lab data is deleted after retention expires.

---

## 8. Depth level 4: practical implementation in a lab

Exercise: build an evidence set for a lab finding.

Step 1, create a folder structure:

```text
evidence/
  finding_01/
    command_output.txt
    screenshot.png
    index.yaml
```

Step 2, capture one command output with a timestamp as shown above.

Step 3, take a screenshot that shows the lab application state and the relevant response.

Step 4, write the index with source, scope, and sensitivity review.

Step 5, compute a hash for each file and add it to the index.

Step 6, verify that no real personal data appears in any file.

> [!important]+ Output honesty
>
> The example structure is illustrative. Use your own lab evidence and record real hashes. Mark untested examples honestly.

---

## 9. Depth level 5: advanced practice

At an advanced level, evidence management is automated.

A note-taking tool or a script captures commands and outputs into a structured store. Each item gets a unique identifier linked to a finding. This reduces manual errors.

Chain of custody becomes formal in legal or regulatory engagements. Each transfer of evidence is recorded. Access is limited to named people.

Video evidence is used for complex chains. A tester records a short clip with narration, then stores it securely. The clip is reviewed for sensitive data.

Retention and destruction follow the contract. Some clients require immediate deletion; others require long-term storage. The tester follows the rule and records completion.

Evidence supports retesting. A before-and-after pair proves a fix. See [[Retesting-and-Remediation-Verification]].

---

## 10. Common mistakes, decision points, and completion criteria

Common mistakes:

- Capturing evidence after leaving the test environment.
- Storing a whole proxy session instead of the relevant pair.
- Including real personal data in a report.
- Forgetting timestamps and scope.
- Altering evidence after capture.
- Losing the link between evidence and finding.

Decision points:

- What is the minimum sufficient evidence?
- Is capture allowed?
- Is the data sensitive?
- What is the retention period?

Completion criteria for this note:

1. Define evidence and its purpose.
2. Name four evidence types.
3. Build a small evidence set in a lab.
4. Explain the sensitivity review step.

---

## 11. Connection to Module 01

This note is phase 8 of [[Penetration-Testing-Lifecycle]]. It draws from every technical phase and feeds [[Reporting-in-Penetration-Testing]] and [[Retesting-and-Remediation-Verification]]. It relates to [[Professional-Ethics-and-Legal-Responsibilities]]. Detailed templates are in Module 09 (`Reporting/`).

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [NIST FIPS 180-4, Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST. Accessed 2026-11-26.
- [Penetration Testing Execution Standard](https://www.pentest-standard.org/) — PTES contributors. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [CREST Penetration Testing Guide](https://www.crest-approved.org/resources/guides/) — CREST. Accessed 2026-11-26.
