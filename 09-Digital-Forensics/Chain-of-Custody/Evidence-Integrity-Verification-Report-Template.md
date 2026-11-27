---
title: Evidence Integrity Verification Report Template
aliases:
  - Verification Report Template
  - Hash Verification Report
tags:
  - digital-forensics
  - chain-of-custody
  - template
type: template
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Integrity Verification Report Template

> [!info]+ Key idea
>
> Use this report to record a hash comparison between a current value and a recorded baseline. State the item, algorithm, both values, the result, the time, and the tool. Say that a match supports integrity; do not say that it proves authenticity or correct collection.

## 1. Purpose and when to use it

A verification report documents one integrity check or a batch of checks. Use it after acquisition, before examination, after a transfer, and during long-term storage reviews. It is the record that makes a hash value useful to a reviewer.

The report does not replace the hash baseline. The baseline lives in the collection or acquisition record. The report points to it. If the baseline cannot be found, write that verification could not be performed. Do not invent a value.

Use a separate report for each verification session. A batch report may cover several files if each row names the file and its baseline. See [[Hash-Verification]] and [[Cryptographic-Hashing]].

## 2. How to use the template

1. Identify the item and the file or files to verify.
2. Read the baseline from a protected record.
3. Note the algorithm recorded with the baseline.
4. Compute the current value with a named tool and version.
5. Normalize case and whitespace before comparing.
6. Record the result for each file.
7. Investigate any mismatch before writing a conclusion.
8. Keep the report in the case file with the custody documents.

Write the result carefully. "The current value matched the baseline" supports integrity. "The evidence is authentic" is not supported by a hash. Keep the two kinds of statement separate.

## 3. Field guide

| Field | What to write | Common mistake |
|---|---|---|
| Report number | Sequential report code | No reference number |
| Evidence identifier | Item code from the register | Writing a file name only |
| File name or path | Exact file verified | Vague description |
| Algorithm | Name from the baseline record | Omitting the algorithm |
| Baseline value | Value copied from the record | Using a placeholder |
| Baseline source | Record number and date | No source |
| Current value | Value computed now | Copying the baseline by habit |
| Result | Match or mismatch | Assuming a match |
| Tool and version | Software used | No version |
| Time UTC | Time of comparison | Local time without zone |
| Operator | Role that performed the check | Leaving blank |
| Scope | Whole image or single export | Overstating coverage |
| Mismatch note | Investigation and explanation | Claiming tampering first |

## 4. Reusable template text

Copy the header and repeat the result block for each file.

```text
EVIDENCE INTEGRITY VERIFICATION REPORT

Report number: [SEQUENTIAL REPORT NUMBER]
Case reference: [CASE REFERENCE]
Evidence identifier: [ITEM ID]
Verification time UTC: [YYYY-MM-DDTHH:MM:SSZ]
Clock source: [SERVER CLOCK / LAB CLOCK / OTHER]
Operator role: [ROLE OR NAME]
Tool and version: [TOOL NAME AND VERSION]
Scope of check: [WHOLE IMAGE / SINGLE EXPORT / NAMED FILE SET]

FILE RESULT BLOCK

File name or path: [EXACT NAME OR PATH]
Algorithm: [ALGORITHM NAME]
Baseline value: [VALUE FROM RECORD]
Baseline source: [RECORD NUMBER AND DATE]
Current value: [COMPUTED VALUE]
Result: [MATCH / MISMATCH / NOT VERIFIED]
Explanation if mismatch: [NONE / SUPPORTED EXPLANATION]
Note: [SHORT OBSERVATION / NONE]

Add one block per file. Keep the report with the case file.
```

The closing statement below can be copied at the end of the report.

```text
CLOSING STATEMENT

A matching value supports integrity of the named data between the baseline
computation and the verification time. It does not establish authenticity
or prove correct collection. Statements about source and collection are
made in the collection record and the transfer records.
```

## 5. Clearly marked fictional example

The example below is entirely fictional. All values are illustrative placeholders, not real hash values.

```text
EVIDENCE INTEGRITY VERIFICATION REPORT

Report number: VERIFY-EX2026-0107
Case reference: EX2026
Evidence identifier: EX2026-EV-0107
Verification time UTC: 2026-11-28T09:15:00Z
Clock source: Repository server clock
Operator role: Analyst 1 (fictional role)
Tool and version: training_hasher v1.0
Scope of check: WHOLE IMAGE

FILE RESULT BLOCK

File name or path: /repository/case_ex2026/images/EX2026-EV-0107-IMG.raw
Algorithm: SHA-256
Baseline value: ILLUSTRATIVE-SHA256-BASELINE-0107
Baseline source: COLLECT-EX2026-0107 dated 2026-11-27
Current value: ILLUSTRATIVE-SHA256-BASELINE-0107
Result: MATCH
Explanation if mismatch: NONE
Note: Value normalized to lowercase before comparison

CLOSING STATEMENT

A matching value supports integrity of the named data between the baseline
computation and the verification time. It does not establish authenticity
or prove correct collection. Statements about source and collection are
made in the collection record and the transfer records.
```

Second fictional block showing a mismatch with a supported explanation:

```text
FILE RESULT BLOCK

File name or path: /repository/case_ex2026/work/EX2026-EV-0107-WC.raw
Algorithm: SHA-256
Baseline value: ILLUSTRATIVE-SHA256-BASELINE-0107
Baseline source: COLLECT-EX2026-0107 dated 2026-11-27
Current value: ILLUSTRATIVE-SHA256-DIFFERENT-0107
Result: MISMATCH
Explanation if mismatch: The path pointed to a stale working copy created
before the tool upgrade. The correct working copy was hashed with the same
algorithm and matched the baseline. See correction note NOTE-EX2026-014.
Note: Original mismatch retained in the log
```

The second block shows that a mismatch can be explained without changing the evidence. Both the problem and the explanation remain visible.

## 6. Validation checks

Before filing the report, confirm that:

1. The identifier matches the item in the case file.
2. The algorithm matches the baseline record.
3. The baseline value is copied from a protected source.
4. The current value was computed, not copied.
5. Case and whitespace were normalized.
6. The scope of the check is stated.
7. Any mismatch has an investigation note.
8. The closing statement avoids claims about authenticity.

A matching hash supports integrity after hashing. It does not prove authenticity or correct collection. The report should say this in its own words.

## 7. Common mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Using a placeholder as a baseline | No real comparison is possible | Copy the real recorded value |
| Comparing different algorithms | Result is invalid | Use the recorded algorithm |
| Deleting a mismatch | Hides a decision | Keep it with the explanation |
| Writing "authentic" | Overclaims the hash | Use the closing statement |
| Omitting the tool version | Result is hard to repeat | Record name and version |

## 8. Related templates

- [[Evidence-Intake-Form-Template]] for the baseline recorded at intake.
- [[Chain-of-Custody-Log-Template]] for the time of this check.
- [[Evidence-Access-Log-Template]] for the access event that records the hash action.
- [[Hash-Verification]] for the verification method.

## Review in practice

A verification report is reviewed by repeating the calculation. A second person computes the current value from the named file with the named algorithm. The two results should agree. If they differ, the report records both and explains the difference. This practice catches transcription errors.

Check the baseline source. A value copied from a protected record is strong. A value copied from a note written at the same time is weaker. If the source cannot be found, write that verification could not be performed. Do not invent a baseline.

Check the scope. A report that says "the case was verified" is too broad. It should name the files or images covered. A whole-image hash covers that image. An export hash covers only the export. State exactly what was checked.

A batch verification produces one block per file. Keep all blocks. A file that could not be read should appear with `NOT VERIFIED` and a reason. Removing it would imply complete coverage that did not happen.

A matching value supports integrity between the baseline computation and the verification time. It does not establish authenticity or prove correct collection. The closing statement is part of the report, not an optional flourish.

## Quick reference

| Check | Why it matters |
|---|---|
| Algorithm matches baseline | Different algorithms are not comparable |
| Value copied from protected record | A guessed baseline is not a baseline |
| Case normalized | Uppercase and lowercase hex are equivalent |
| Scope named | A file hash is not a whole-image hash |
| Failure recorded | Partial coverage must be visible |

Copy the closing statement into every report. It prevents a reader from turning an integrity result into an authenticity claim. A matching value supports integrity between two computations. It does not establish authenticity or prove correct collection.

## References

- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
- [NIST SP 800-107 Rev. 1: Recommendation for Applications Using Approved Hash Algorithms](https://csrc.nist.gov/pubs/sp/800/107/r1/final) — NIST. February 2012. Accessed 2026-11-27.
- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST SP 800-107 Rev. 1: Recommendation for Applications Using Approved Hash Algorithms](https://csrc.nist.gov/pubs/sp/800/107/r1/final) — NIST. February 2012. Accessed 2026-11-27.
- [NIST SP 800-101 Rev. 1: Guidelines on Mobile Device Forensics](https://csrc.nist.gov/pubs/sp/800/101/r1/final) — NIST. May 2014. Accessed 2026-11-27.
