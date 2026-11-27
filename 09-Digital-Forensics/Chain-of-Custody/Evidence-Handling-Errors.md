---
title: Evidence Handling Errors
aliases:
  - Handling Errors in Custody
  - Custody Error Correction
tags:
  - digital-forensics
  - chain-of-custody
  - errors
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Evidence Handling Errors

> [!info]+ Key idea
>
> A handling error is any step that departs from the documented procedure. Errors are common and often harmless, but they must be recorded and explained. Hiding an error weakens the chain more than the error itself.

## 1. Fundamentals: what counts as an error

A handling error is an action or omission that differs from the expected custody procedure. Examples include writing the wrong identifier, forgetting a transfer entry, using the wrong tool version, hashing the wrong file, and placing an item in the wrong location. An error is not the same as misconduct. Most errors are ordinary human mistakes.

Errors matter because the chain is a documentary proof. An unrecorded handover leaves a question. A wrong identifier breaks the link between records. A missing hash removes the integrity baseline. The examiner's job is to find errors, record them, and state their effect on conclusions.

A beginner example: an analyst signs out a drive but forgets to write the return time. The item is physically back in storage. The record shows it still with the analyst. This is a documentation error, not evidence of a problem with the item. The correct response is a note that states the actual return time and the source used to confirm it.

### Classes of errors

| Class | Example | Effect |
|---|---|---|
| Identification error | Wrong identifier on a form | Records cannot be grouped |
| Time error | Missing timezone or inverted times | Order cannot be established |
| Hash error | Wrong file hashed or typo in value | Verification fails |
| Transfer error | Missing sign-out or sign-in | Custody gap |
| Condition error | Conclusion written as observation | Record becomes biased |
| Tool error | Wrong version or setting | Result may not repeat |
| Storage error | Wrong location or unrecorded issue | Item hard to find |

## 2. Technical internals: detecting and correcting errors

Detection begins with review. A reviewer checks that identifiers are consistent, times are ordered, hashes have baselines, and every issue has a return. Automated checks can help but cannot replace reading the file.

Correction follows three rules. First, never overwrite the original entry. Keep it and add a new note that refers to it. Second, state the source of the correct value. A corrected time is stronger when it comes from a sign-out book or a system log. Third, state when the correction was written. A late correction is still useful if its date is clear.

An error note contains the item identifier, the original entry, the observed problem, the corrected value, the source, the time of the note, and the author role. It is appended to the record set. The original record remains unchanged.

### The error handling workflow

The diagram shows the path from detection to a closed note. Each step matters.

```mermaid
flowchart TD
  A["Detect possible error"] --> B["Preserve original entry"]
  B --> C["Gather supporting sources"]
  C --> D{"Cause understood"}
  D -->|No| E["Record uncertainty and escalate"]
  D -->|Yes| F["Write correction note"]
  F --> G["Update status if needed"]
  G --> H["Review effect on conclusions"]
```

The decision point is important. If the cause is not understood, the examiner should not invent a correction. The uncertainty is recorded and the item may be set aside pending review. See [[Chain-of-Custody-Failures]] for deeper gaps.

## 3. Forensic analysis: judging the effect of an error

An error is an observation about documentation. It shows that a record departed from procedure. It does not by itself show that evidence changed. Interpretation depends on other sources.

A corrected identifier may be supported by a photograph and a register. A corrected time may be supported by a sign-out book. A hash mismatch may be explained by a wrong path. Each correction should name its support. Without support, the correction is only a claim.

A matching hash supports integrity of the data after hashing. It does not prove authenticity or correct collection. It also does not repair a custody gap. An error in the transfer record is not fixed by a successful hash comparison. The two records answer different questions.

Alternative explanations should be listed when an error has more than one possible cause. A missing return entry may mean a forgotten form or an item that was never returned. A changed seal number may mean a reseal or an unrecorded opening. The examiner should gather sources before choosing.

### Worked scenario: hashing the wrong file

An analyst computes the hash of a working copy and gets a mismatch against the baseline. The analyst first checks the path and discovers that the file name was typed with an underscore instead of a hyphen. The intended file is hashed and matches.

The analyst writes a note. The note states the wrong path, the computed value, the correct path, and the matching value. It names the time and the analyst role. The original mismatch result is kept in the log. A reviewer can see both attempts and the explanation.

The report states that verification succeeded on the intended file. It does not claim that no error occurred. It does not claim authenticity or correct collection. The hash supports integrity of that file at that moment.

The lesson is that errors are normal and manageable when recorded. The danger is not the mistake; it is the unrecorded mistake that a later reader cannot interpret.

## 4. Practical implementation: checking custody records

The Python example below reads a CSV file of custody entries and reports duplicate identifiers, missing fields, and inverted times.

Objective: find common documentation errors before a case file is closed.

Dependencies: Python 3 and the standard library.

```python
import csv
from datetime import datetime

REQUIRED = ["evidence_id", "action", "time_utc", "custodian"]

def check_records(path):
    seen = set()
    problems = []
    previous = None
    with open(path, newline="", encoding="utf-8") as handle:
        for line, row in enumerate(csv.DictReader(handle), start=2):
            identifier = row.get("evidence_id", "").strip()
            if identifier and identifier in seen:
                problems.append(f"line {line}: identifier appears more than once")
            seen.add(identifier)
            for field in REQUIRED:
                if not row.get(field, "").strip():
                    problems.append(f"line {line}: missing {field}")
            try:
                current = datetime.fromisoformat(
                    row["time_utc"].replace("Z", "+00:00"))
            except (KeyError, ValueError):
                problems.append(f"line {line}: bad time")
                continue
            if previous and current < previous:
                problems.append(f"line {line}: time precedes earlier entry")
            previous = current
    return problems

if __name__ == "__main__":
    found = check_records("custody_entries.csv")
    print("No basic errors found" if not found else "\n".join(found))
```

Code structure: `check_records` tracks identifiers in a set, checks required fields, and converts times. It compares each time with the previous one. The main block prints either a clean message or a list of problems.

Execution: save as `check_custody.py` and run `python check_custody.py` with a CSV in the working directory. Expected output is one message or one line per problem. Interpretation: each line points to a record a human must inspect.

Error handling: a missing file raises `FileNotFoundError`. Limitation: the script does not check signatures or hash values and assumes a single ordered log. Validation status: NOT_TESTED.

Evidence integrity implication: the check reads records only. Run it on a copy of the register. A clean result does not prove the records are accurate.

## 5. Advanced practice: errors at scale

Large systems detect errors automatically. Required fields are enforced at entry. Duplicate identifiers are rejected. Times are checked against the previous event. Hashes are compared on a schedule. The system writes an audit event for every correction, so a silent edit is visible.

Automation introduces its own errors. A misconfigured rule may reject valid entries. A clock synchronization failure may make times appear inverted. The team should record configuration changes and review alerts rather than accepting them blindly.

Cross-domain errors occur when an item is referenced from another module. A memory image may be analysed in `06-Memory-Forensics/` and a capture in `07-Network-Forensics/`. If the identifier is typed incorrectly in either place, the findings separate from their source. Use path text for those domains and keep the identifier in this chain.

Research topics include anomaly detection in custody logs and automated record reconciliation. These tools find patterns but do not decide what an error means. The examiner still writes the explanation.

## Further depth: writing an error note

Start with the original entry. Quote it exactly, including the wrong value. Do not paraphrase it into something cleaner.

State the problem in one sentence. "The identifier on this form does not match the register" is clear. Avoid a sentence that assigns blame.

State the source you used. Name the photograph, the sign-out book, the system log, or the second custodian. A correction without a source is a guess.

State the corrected value and the time of the note. Keep the note separate from the original record. Link them with the item identifier.

Finally, state the effect on conclusions. Many errors have no effect on the findings. Say so explicitly. A report that says "this documentation error does not affect the examined working copy" is stronger than one that ignores the error. A matching hash supports that statement about the working copy; it does not prove authenticity or correct collection.

## Error patterns in detail

Errors repeat across cases. Recognizing a pattern helps an examiner look in the right place. The patterns below are described in general terms. Each has a detection method and a correction method.

1. Wrong identifier on a form. Detection: compare the label, the form, and the register at intake. Correction: keep the wrong entry, write a note that names the correct identifier, and cite the photograph that resolves the conflict. Effect: records may be split until the note links them.
2. Missing timezone. Detection: scan time fields for a `Z` suffix or an offset. Correction: find the source clock setting and write a note with the original text and the interpreted time. Effect: ordering with other systems may remain uncertain.
3. Inverted times. Detection: sort events for one item and look for a return before an issue. Correction: check the sign-out book and the system clock. Effect: a real custody sequence may be unrecoverable if no source exists.
4. Wrong file hashed. Detection: compare the path in the verification record with the path in the collection record. Correction: hash the intended file and keep both results. Effect: a mismatch is explained by a path error, not a changed item.
5. Placeholder left in a hash field. Detection: look for words such as placeholder or illustrative in records. Correction: copy the real value from the tool log with a dated note. Effect: verification becomes possible only after the correction.
6. Conclusion written in a condition field. Detection: read condition entries for words such as suspicious or tampered. Correction: add the observed facts in a note and move the interpretation to the analysis with support. Effect: the record becomes less biased.
7. Seal number changed without a note. Detection: compare seal numbers at issue and return. Correction: find the reseal record or write that the reason is unknown. Effect: container history remains doubtful.
8. Unlogged access. Detection: compare tool logs with access entries. Correction: write a late note with the date it was made. Effect: attribution remains weak because the note is not contemporaneous.
9. Overwritten record. Detection: check audit trails for edit events. Correction: recover the old value from the audit log and link it. Effect: the original record is lost, but the audit copy may survive.
10. Duplicate identifier. Detection: search the register for repeated codes. Correction: assign a fresh code to one item and link the two records with notes. Effect: files that were merged can be separated again.

## Worked scenario: a time without a zone

An examiner writes the collection time as `2026-11-27 09:15` with no zone. The laboratory uses local time in winter. A reviewer compares this with a server log recorded in UTC and sees a one-hour difference.

The reviewer checks the laboratory clock setting and confirms the local offset on that date. A note records the original text, the offset, and the UTC equivalent. The report states the conversion and says that the original entry lacked a zone. The reviewer does not silently replace the original text.

Alternative explanations were considered. The clock may have been wrong. The server log may have used a different convention. The note says that the offset was confirmed from the laboratory setting, so the conversion is supported. It does not claim that the clock was correct.

A matching hash supports integrity of the data. It does not supply a timezone or prove that the recorded time is accurate. Time handling is a separate discipline. See [[Evidence-Identification-CoC]] for identifier checks and [[Evidence-Handling-Errors]] for related correction practice.

## Additional worked examples

Example one concerns a correction that changed the meaning of a record. A storage card said the item was on shelf A. A movement note written later said the item moved to shelf B. A reviewer read the card and concluded the item was on shelf A, because the movement note was filed in another folder. The case index did not list the note. The examiner added the note to the index and wrote a short explanation. The conclusion changed. The report was revised to name shelf B. A hash of the stored image supported integrity of the data. It did not show the physical location. Only the movement note did.

Example two concerns a tool that renamed a derived file. The examination record named the original output `artifacts.csv`. The tool created `artifacts (1).csv` on a second run because the first file still existed. The report cited the second file. The examiner wrote a note that listed both names, the times, and the tool version. Both files were kept. A reviewer can now see why two similar files exist. Without the note, one would appear to be an unexplained duplicate.

Example three concerns a hash copied from a screenshot. The operator read a character as `0` where the value was `O`. The comparison failed. The operator recomputed the value from the tool's text output rather than the image. The match then succeeded. The operator recorded the failed attempt and the source used to resolve it. This example shows why text output is preferable to a screenshot for a value that must be copied exactly.

Example four concerns a clock change during a case. The laboratory clock was adjusted for daylight saving. Entries written before the change used local time; entries after it used UTC. A reviewer sorted the entries and saw an inversion. The configuration record supplied the change time. The reviewer normalized all times to UTC in a note and kept the original text. The conclusion about order was supported, but the report stated that the original entries used two conventions.

Example five concerns a partial manifest. A folder contained nine files. The manifest listed eight because one file was added after generation. A reviewer assumed full coverage. The examiner added a new manifest and compared the two. The added file appeared as a new entry. The report stated that the first manifest was a snapshot and that the second covered the full set. A matching hash for the eight files supported their integrity. It did not support a claim about the ninth file.

These examples share one lesson. An error is manageable when it is visible. The record must show what happened, what source resolved it, and what effect remains. A matching hash is useful in many of these cases, but it never replaces the documentary explanation. See [[Chain-of-Custody-Documentation]] for the document set that holds these notes.

## Review questions

1. What is the difference between an error and a custody failure?
2. Name three rules for writing a correction note.
3. Why should an explained mismatch remain in the case file?
4. What should a report say about the effect of a documentation error?
5. How does a hash help in an error investigation, and what can it not show?

A good answer to the last question says that a hash can identify the wrong file or confirm the intended file. It cannot prove authenticity or correct collection. The correction note supplies the explanation.

## Final note on discipline

An examiner who reports errors openly is more credible than one who reports none. Errors happen in every case. The question is whether they are visible and explained. A chain with a few recorded errors and clear corrections is stronger than a chain that appears perfect but cannot be checked against supporting sources.

When you finish a case file, read the correction notes in order. Each should name the original entry, the source used, and the effect on conclusions. If one of those parts is missing, add it. A matching hash supports integrity of the data. It does not prove authenticity or correct collection. The notes carry the rest.

## Common misconceptions

| Misconception | Correction |
|---|---|
| An error means the evidence was altered | Most errors are documentation mistakes. |
| Correcting means overwriting the wrong entry | Keep the original and append a sourced note. |
| A hash match fixes a custody gap | A hash covers bits; a gap concerns custody. |
| Unrecorded actions are harmless if honest | They leave a question a reviewer cannot answer. |
| Automation removes errors | Automation changes which errors appear. |

## Summary

Detect errors by reviewing records against sources. Preserve the original entry, gather support, and append a correction note. State the effect on conclusions. A matching hash supports integrity after hashing; it does not prove authenticity or correct collection. Record errors openly because an explained error is far stronger than a hidden one.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [Python documentation: csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
