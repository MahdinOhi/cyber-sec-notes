---
title: Evidence and Screenshots
aliases:
  - Report Evidence
  - Screenshot Standards
tags:
  - penetration-testing
  - reporting
  - evidence
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reporting
difficulty: beginner
---

# Evidence and Screenshots

> [!info]+ Key idea
>
> Evidence is the captured material that supports a finding. A screenshot, log line, captured response, or configuration excerpt is useful only when it is authentic, labeled, redacted, and tied to a specific finding and asset.

> [!warning]+ Authorization boundary
>
> Capture evidence only during authorized work. All examples here are fictional. Redact passwords, tokens, personal data, and third-party secrets before placing evidence in a report. Never fabricate a screenshot or paste invented command output.

---

## 1. What evidence is

Evidence is any recorded material that supports a claim in a report. Common types include screenshots, captured HTTP (Hypertext Transfer Protocol) requests and responses, command output, log excerpts, configuration snippets, and network captures. Evidence turns a statement from an opinion into a verifiable claim.

Evidence has three jobs in a report. It proves that the tester observed something. It lets a reviewer check the finding. It gives the client a record they can keep for remediation and audit. See [[Findings-Structure]].

A screenshot is a picture of a screen at a moment in time. It is useful for showing a user interface state, a tool result, or a response body. It is weaker than a raw log when the exact content matters, because a picture can be cropped or hard to read. Good reports use both: a screenshot for context and text output for precision.

Evidence must be tied to a finding identifier, an asset, and a timestamp. Without those three, a reviewer cannot tell where it came from. A simple naming convention such as `PT-2026-001-evidence-01.png` solves the identification problem. A caption supplies the asset and the timestamp. See [[Reproduction-Steps]].

> [!note]+ Terminology note
>
> Chain of custody means a documented record of how evidence was captured, stored, and handled. In most penetration tests a light version is enough: who captured it, when, from which asset, and whether it was altered. In legal or insurance contexts a stricter process may apply.

---

## 2. Depth level 1: fundamentals in practice

A beginner can follow four rules for evidence.

1. Capture at the moment of discovery. Do not rely on memory.
2. Name the file with the finding identifier and a sequence number.
3. Add a caption that states what the evidence shows, the asset, and the date.
4. Redact sensitive values before insertion into the report.

Imagine a fictional finding where a lab API returned another user's record. The tester captures the response in the proxy tool, saves it as `PT-2026-001-evidence-01.txt`, and takes a screenshot saved as `PT-2026-001-evidence-02.png`. The caption reads: "Captured 2026-11-11 from LAB-API-01. Response body shows the order record belonging to a different lab account. Values are fictional." That is good evidence at the fundamentals level.

A second example: a configuration weakness. The tester copies the relevant configuration lines into a text file, not a screenshot, because exact text matters. The caption names the file path on the asset and the date. Sensitive values are replaced with a placeholder.

A third example: a network finding. The tester saves the command output that shows the service response. The caption explains what the output means and what the tester did not check.

Beginners often capture too much. A screenshot of an entire desktop is hard to read and may reveal unrelated private information. Crop to the relevant window and blur anything sensitive. Capture the smallest amount of evidence that proves the point.

> [!important]+ Evidence must match the claim
>
> A screenshot of a scanner alert proves that the scanner produced an alert. It does not prove the vulnerability. Capture the behavior itself: the response, the file, the configuration, or the access. See [[Vulnerability-Description]].

---

## 3. Depth level 2: core theory and mechanisms

Evidence works as part of a verification chain.

```mermaid
flowchart TD
  A["Test action"] --> B["System response"]
  B --> C["Capture"]
  C --> D["Label and redact"]
  D --> E["Store with stable name"]
  E --> F["Insert into finding"]
  F --> G["Peer review"]
  G --> H["Retest comparison"]
```

The diagram shows the path from action to retest. The retest comparison at the end is often forgotten. Evidence from the original test gives the retester a target state to compare against. See [[Retesting-Reports]].

Three mechanisms make evidence reliable. The first is authenticity. Evidence must be captured from the real target during the real test. The second is context. A caption gives the asset, date, and meaning. The third is integrity. A hash can show that the file was not changed after capture. A hash is a fixed-length value calculated from the file contents.

Evidence also supports different audiences. An executive may look at one screenshot in a summary. An engineer needs the raw response. An auditor may need the timestamp and the chain of custody. The report can include a short evidence appendix with the full set while the finding shows only the key item.

There is a tension between evidence value and privacy. More detail is more convincing but more likely to contain sensitive data. The rule is to redact values while keeping meaning. Replace a token with `[redacted]` and keep the structure. Replace a customer name with `[fictional lab user]`. The evidence still proves the behavior.

> [!note]+ Label untested or illustrative material
>
> In this vault, any output that was not actually captured is labeled illustrative. In a client report, never label real evidence as illustrative. If something was not captured, say "not captured" and do not show a made-up example.

---

## 4. Depth level 3: technical internals

Several technical details improve evidence quality.

Text over images for exact content. When the exact text matters, save it as text. A captured response in a text file can be searched and compared. Use a screenshot only for visual context. Both must be captioned.

Timestamps. Record the date and time with the time zone. If the client requires synchronized clocks, note the source. A timestamp without a zone is ambiguous across regions.

Asset identity. Name the asset exactly as in the scope section. If the evidence came from a lab host, say so. A finding about production must not be supported by evidence from a lab host. See [[Scope-and-Methodology-Report]].

Redaction method. Remove secrets, personal data, and third-party identifiers. Common values to redact include session cookies, authorization headers, API keys, passwords, private keys, names, email addresses, and account numbers. Keep the request structure visible so the evidence still teaches the reader something.

Hashing. A cryptographic hash such as SHA-256 (Secure Hash Algorithm 256-bit) can be recorded for each evidence file. The hash changes if the file changes. This is useful when a report may be reviewed later. Record the hash value and the tool used, and do not claim a hash was computed if it was not.

Storage. Keep original evidence in an access-controlled folder separate from the report draft. Insert copies into the report. If the original contains sensitive data, keep it encrypted and limit access. See [[Data-Handling-and-Privacy]] in Module 02.

Proof of concept artifacts. A harmless proof of concept file, such as a script that prints a marker, can be evidence. It must be safe and non-destructive. Store it with the finding and describe what it does. See [[Proof-of-Concept]].

> [!warning]+ Never fabricate output
>
> Do not paste example output and present it as captured. Do not invent a hash. If you did not run a command, say so. This rule applies to notes, reports, and training material alike.

---

## 5. Depth level 4: practical implementation

A tester can manage evidence with a short naming convention and a manifest. The following fictional example is labeled illustrative and contains no real data.

```text
EVIDENCE MANIFEST - Fictional example only

Finding: PT-2026-001
Asset: LAB-API-01
Captured: 2026-11-11, lab time zone

PT-2026-001-evidence-01.txt
  Captured HTTP response showing one order record belonging to a
  different lab user. All values are fictional.

PT-2026-001-evidence-02.png
  Screenshot of the proxy tool request and response panes. Shows the
  modified identifier and the returned record. No personal data.

PT-2026-001-poc-01.py
  Harmless proof script that prints a marker from the lab response.
  Does not modify data or access other systems.
```

The objective is a clear inventory that a reviewer can follow. There are no code dependencies. To use the format, create one manifest per finding and keep the files together. Expected result: a reviewer can locate every item referenced in the report. A common error is to reference a file that was never saved. Limitation: a manifest does not verify authenticity; hashing and peer review do that. Defensive relevance: a complete manifest makes retest comparison straightforward.

A small script can generate a manifest with hashes from real files.

```python
# Purpose: list evidence files with SHA-256 hashes for a finding.
# Environment: local evidence folder. Status: NOT_TESTED.

from pathlib import Path
import hashlib

folder = Path("evidence/PT-2026-001")
for path in sorted(folder.iterdir()):
    if path.is_file():
        digest = hashlib.sha256(path.read_bytes()).hexdigest()
        print(f"{path.name}\t{digest}")
```

The objective is integrity tracking, not decoration. The dependency is the Python standard library. Run it in a folder containing an `evidence/PT-2026-001` directory. Expected output is one line per file with a hash. A common error is to run it before all evidence is saved, producing an incomplete manifest. Limitation: a hash proves the file did not change, not that it was captured honestly. Security implication: store evidence access-controlled and never publish hashes as proof of authenticity by themselves.

> [!note]+ Validation label
>
> The script is marked NOT_TESTED because it was not executed for this note. If you compute a hash in a real engagement, record the real value.

---

## 6. Depth level 5: advanced practice

Mature evidence handling follows formal practices.

Evidence tiers. Tier one is a short caption in the finding. Tier two is a full artifact in an appendix. Tier three is the original file in a controlled repository. Reports reference all tiers by identifier.

Annotation. A screenshot can include arrows or boxes that highlight the relevant area. The annotation must not obscure or alter the underlying content. Keep an unannotated original.

Consistency with reproduction steps. The evidence should show the same steps described in the reproduction section. If the steps say step three changes an identifier, the evidence should show the changed identifier. This alignment is a common review check. See [[Reproduction-Steps]].

Retest evidence. A retest should capture new evidence, not reuse the original. The retest report shows the original and the new state side by side or by reference. See [[Retest-Report-Template]].

Legal readiness. If a report may be used in a dispute, evidence handling may need stricter controls: write-once storage, synchronized timestamps, and signed manifests. Agree this with the client before testing, not after.

Tool output interpretation. A captured tool result must be explained. State what each important line means and what it does not mean. A raw block without interpretation is not evidence in the reporting sense. See [[Technical-Impact]].

> [!important]+ Evidence is a promise of truth
>
> Every artifact in a report says: this really happened, here is the proof, and here is what it means. If any part of that promise is false, the report loses credibility. Guard it carefully.

---

## 7. Common mistakes and how to avoid them

- Pasting invented output. Fix: capture real output or mark it illustrative in training material.
- Screenshots with no caption. Fix: add asset, date, and meaning.
- Unredacted secrets or personal data. Fix: redact before inserting.
- Evidence that shows only a scanner alert. Fix: capture the behavior.
- Inconsistent file names. Fix: use finding identifier plus sequence.
- Reusing old evidence in a retest. Fix: capture fresh evidence.
- Forgetting to explain output. Fix: add a short interpretation.

---

## 8. How this note connects to the rest of Module 09

This note supports [[Findings-Structure]], [[Reproduction-Steps]], [[Proof-of-Concept]], [[Technical-Impact]], [[Quality-Checklist]], and [[Retesting-Reports]]. Earlier collection practice is in [[Evidence-Collection]] in Module 01 and `Post-Exploitation/Evidence-Collection-PE.md`.

---

## 9. Worked example: preparing evidence for a finding

The following fictional scenario shows how a tester handles evidence from capture to report. All values are fictional.

A tester verifies an API authorization issue on LAB-API-01. The proxy tool holds the request and response. The tester saves the response as text because exact content matters. The file is named PT-2026-001-evidence-01.txt. The tester then takes a screenshot of the proxy view showing the modified identifier and the returned record, and names it PT-2026-001-evidence-02.png.

The tester redacts both artifacts. The session token becomes `[lab token]`. The customer name in the fictional record becomes `[fictional lab user]`. The request structure remains visible, so a reviewer can still see which parameter changed. The tester keeps an unredacted copy in the controlled evidence folder and inserts only the redacted copies into the report draft.

Each artifact gets a caption. The text file caption says: "Captured 2026-11-11 from LAB-API-01. Response body shows one order record belonging to a different lab account. Values are fictional." The screenshot caption says: "Same date and asset. Proxy view shows the changed order identifier and the response pane." Both captions state the date, asset, and meaning.

The tester creates a manifest that lists each file, its type, its caption, and a SHA-256 (Secure Hash Algorithm 256-bit) hash. The hash is computed from the file bytes. The manifest is stored with the finding. A reviewer can later confirm that the file in the report matches the captured file.

When the finding is written, the evidence field references the identifiers rather than pasting the whole response. The reproduction steps reference the same evidence. The executive summary uses one redacted screenshot. The technical appendix holds the full text capture. Different audiences see the right level of detail without duplicating sensitive material.

During the retest, the tester creates new artifacts with a retest prefix. The original evidence stays as the baseline. The retest report compares the two. No original artifact is edited.

---

## 10. Evidence quality checks

A reviewer should open every artifact and ask the following questions.

Does the file exist and open? A broken path is a blocker. A file that requires a tool the client does not have is weak evidence. Prefer plain text and common image formats.

Does it show the claim? A scanner alert shows that a scanner produced an alert. It does not show that the weakness is real. Look for the behavior: the unexpected response, the changed file, the access gained, or the observed failure.

Is it labeled? The caption should name the asset, the date, and the meaning. Without those, a reviewer cannot place the artifact in the engagement.

Is it redacted? Search for tokens, cookies, passwords, keys, names, addresses, and account numbers. Check images as well as text. A screenshot can reveal a notification bar or a tab title with sensitive information.

Is it consistent with the steps? If reproduction step three says the identifier was changed, the evidence should show the changed identifier. Inconsistency suggests that the artifact came from a different test.

Is it authentic? A hash can show that a file was not changed after capture. It cannot prove that the capture was honest. The reviewer must trust the process and ask questions when something looks wrong.

Is it necessary? Remove artifacts that add no information. A large bundle of screenshots makes review harder. Keep the smallest set that supports the finding.

Is it stored correctly? Original evidence belongs in an access-controlled folder separate from the report draft. Copies in the report are redacted. Access is revoked after delivery. See [[Data-Handling-and-Privacy]] in Module 02.

Never fabricate an artifact. If a capture was not made, write "not captured." In training notes, label illustrative material. In a client report, an invented screenshot is a serious failure. See [[Quality-Checklist]].

---

## 11. Quick reference for evidence

Use a simple naming rule and never break it. The finding identifier comes first, then the word evidence, then a two-digit sequence. Retest artifacts use a retest prefix. A reviewer can then find an artifact from a finding reference without searching.

A caption has three parts. State the asset. State the date. State what the artifact shows. Add a sentence about redaction if values were removed. A caption without those parts is not a caption; it is a label.

Keep the original separate from the copy. The original lives in an access-controlled evidence folder. The report contains a redacted copy. Do not edit the original to make it look cleaner. If an annotation is needed, keep the unannotated original as well.

Use text when exact content matters. A captured response in a text file can be searched and compared. A screenshot is best for visual context. Use both when both add value. Never paste invented output into a report or a note. In training material, label illustrative text. In a client report, state what was actually captured.

A reviewer should be able to answer three questions from the evidence index alone. Which artifact supports which finding? When was it captured? Was it redacted? If any answer is missing, the index is incomplete. See [[Quality-Checklist]].

---

## Final reminder

Evidence is a promise of truth. Every artifact in a report says that something happened, here is the proof, and here is what it means. If any part of that promise is false, the report loses credibility. Capture at the moment of discovery, name artifacts consistently, caption them with asset and date, redact sensitive values, and keep the original separate from the copy.

A reviewer should be able to open each artifact and answer three questions without help. Which finding does it support? When and where was it captured? Was anything redacted? If the answer to any question is unclear, the evidence package needs work. See [[Quality-Checklist]] and [[Final-Report-Review]].

---

## References

- [NIST Special Publication 800-115, Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST, 2008. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Accessed 2026-11-26.
- [NIST FIPS 180-4, Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) — NIST. Accessed 2026-11-26.
- [CVSS v4.0 Specification Document, version 1.2](https://www.first.org/cvss/v4.0/specification-document) — FIRST. Accessed 2026-11-26.
- [Wireshark Documentation](https://www.wireshark.org/docs/) — Wireshark. Accessed 2026-11-26.
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) — OWASP, 2023. Accessed 2026-11-26.
