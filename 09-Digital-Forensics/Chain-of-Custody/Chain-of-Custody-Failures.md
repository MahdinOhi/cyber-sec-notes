---
title: Chain of Custody Failures
aliases:
  - Custody Failures
  - Breaks in Chain of Custody
tags:
  - digital-forensics
  - chain-of-custody
  - failures
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Chain of Custody Failures

> [!info]+ Key idea
>
> A chain of custody fails when the records no longer show continuous, accountable control of an item. A gap does not prove that evidence was altered, but it removes the documentation that would show it was not.

## 1. Fundamentals: what a failure is

A chain of custody failure is a break in the documentary proof of custody. The item may be perfectly preserved. The failure lies in the records. Common forms are an unrecorded handover, a missing transfer entry, an item with no identifier, a hash with no baseline, and a record set that cannot be linked to one item.

Failures are graded by effect. A minor failure is a late entry that can be explained by another source. A serious failure is a period during which no one is named as custodian. A severe failure is evidence of deliberate manipulation of records. The examiner describes the failure rather than labelling it in moral terms.

A beginner example: an item is issued to an analyst on Monday and recorded back in storage on Friday. No entry covers Tuesday to Thursday. The reviewer cannot tell who held the item during those days. The chain has a gap. The gap does not prove that anything happened. It means the records cannot answer the question.

### Failure versus error

An error is a mistake in a record that can often be corrected with a supporting source. A failure is a break that remains after correction, or a pattern of errors that undermines the chain. See [[Evidence-Handling-Errors]] for correction practice. This note focuses on breaks that resist simple repair.

## 2. Technical internals: how chains break

The diagram shows the points where a chain most often breaks. Each arrow represents a transition that needs a record.

```mermaid
flowchart TD
  A["Collection"] --> B{"Identifier assigned"}
  B -->|No| X["Break: anonymous item"]
  B -->|Yes| C["Transfer to storage"]
  C --> D{"Signed entry"}
  D -->|No| Y["Break: unrecorded handover"]
  D -->|Yes| E["Examination issue"]
  E --> F{"Issue and return entries"}
  F -->|No| Z["Break: open custody period"]
  F -->|Yes| G["Final disposition"]
```

The three breaks are the most common in practice. An anonymous item cannot be linked to records. An unrecorded handover leaves a period with no named custodian. An open custody period leaves the item apparently with the last analyst.

### A taxonomy of failures

| Failure | Observable sign | Effect on conclusions |
|---|---|---|
| No identifier | Records describe several similar items | Cannot link findings to one item |
| Duplicate identifier | Two items share a code | Records may be mixed |
| Missing transfer | Issue without return | Custody gap |
| Unrecorded access | Activity in tool logs with no access entry | Unknown handler |
| Hash without baseline | Current value but no recorded earlier value | No integrity comparison |
| Seal change without note | Different seal number at return | Container history unclear |
| Late entries | Times written after the event | Reduced weight |
| Overwritten records | Original value no longer visible | Audit trail broken |

### Detecting failures

Detection uses comparison. Compare the register with the storage cards. Compare the access log with the examination records. Compare transfer entries in pairs. Compare seal numbers at issue and return. Compare each hash with a baseline. A mismatch or absence is a finding to investigate.

Automated tools help with volume but not with judgement. A script can find an issue without a return. It cannot decide whether the physical item was actually returned. A person must gather the supporting sources.

## 3. Forensic analysis: consequences and limits

A failure affects the weight of evidence. In a legal setting, a serious gap may lead to exclusion of the item or a challenge to its reliability. In an incident response setting, a gap may leave a finding unsupported. The exact rule depends on the jurisdiction and the organization.

A chain failure does not prove that evidence was altered. This is important. An examiner should not claim tampering merely because a form is missing. The supported statement is that the records do not show custody for a period. Alternative explanations include a lost form, an item returned without a signature, and a record filed in another case.

A matching hash supports integrity of the bits after hashing. It does not repair a custody gap. A hash says nothing about who held the item. It does not prove authenticity or correct collection. A report should not use a hash match to dismiss a transfer failure.

### Worked scenario: the missing week

A training case collects a drive on 2026-11-02. The storage card shows acceptance that day. The next entry is an issue to an analyst on 2026-11-09. The intervening week has no entries. The case report describes the drive as continuously stored.

A reviewer finds the gap and asks for sources. The room badge log shows no entries for that room during the week. The seal log shows seal `SEAL-0080` recorded as intact on 2026-11-09. The storage custodian provides a sign-out book page listing the drive as on shelf A throughout the week.

The reviewer writes a note. The note states that the storage card has no entries for that week, that supporting records indicate the item remained on shelf A, and that the gap cannot be closed by a contemporaneous storage entry. The report is revised to say that the item was held in storage according to supporting records, with the gap disclosed.

Alternative explanations were considered. The item could have been removed without a record. It could have been moved to another room and returned. The badge log and seal record support the storage explanation but do not prove it absolutely. The reviewer states this limit.

The lesson is that supporting records can reduce the effect of a gap but cannot erase it. Honest disclosure is stronger than a silent assumption.

## 4. Practical implementation: finding open custody periods

The Python example below reads a CSV of custody events and lists items with an issue and no matching return.

Objective: find open custody periods that need review.

Dependencies: Python 3 and the standard library.

```python
import csv

def open_periods(path):
    state = {}
    with open(path, newline="", encoding="utf-8") as handle:
        for row in csv.DictReader(handle):
            item = row["evidence_id"]
            action = row["action"].strip().lower()
            if action in ("issue", "signed_out"):
                state[item] = row["time_utc"]
            elif action in ("return", "signed_in"):
                state.pop(item, None)
    return state

if __name__ == "__main__":
    open_items = open_periods("custody_events.csv")
    if not open_items:
        print("No open custody periods found")
    for item, since in sorted(open_items.items()):
        print(f"Open: {item} since {since}")
```

Code structure: `open_periods` keeps a dictionary of item identifier to issue time. An issue sets the value. A return removes it. At the end, any remaining entry is an open period. The main block prints them.

Execution: save as `find_gaps.py` and run `python find_gaps.py` with a CSV containing `evidence_id`, `action`, and `time_utc`. Expected output is a list of open items or a clean message. Interpretation: each open item needs a human check of the sign-out book and storage records.

Error handling: a missing column raises `KeyError`. Limitation: the script assumes actions are in chronological order and uses exact action words. It does not detect a return recorded before an issue. Validation status: NOT_TESTED.

Evidence integrity implication: the script reads records only. It does not modify custody data. A clean result does not prove that records are complete.

## 5. Advanced practice: failures in complex cases

Large cases have more handovers and therefore more opportunities for gaps. A central register with enforced issue and return entries reduces risk. Alerts can flag an item open beyond a threshold. The alert is a prompt for review, not proof of a failure.

Cross-site cases add handovers between organizations. Each site may keep its own records. A reviewer must combine them under the item identifier. If the identifiers differ between sites, the link must be documented. A shared case reference helps.

Encrypted and cloud evidence create different failure modes. A key that is not recorded may leave an item inaccessible. A cloud export with no provider log may leave the source unclear. These are failures of documentation even when the bits are intact.

Research topics include automated reconciliation of custody records across systems and the reliability of audit logs. These tools help detect failures early. They do not replace the rule that every hand must be recorded.

## Further depth: responding to a failure

When a failure is found, the first step is to preserve what exists. Do not delete a form or rewrite a register. The damaged record is still evidence about what happened.

The second step is to gather supporting sources. Look for sign-out books, badge logs, seal registers, tool logs, photographs, and witness statements role by role. Write down what each source shows. Separate what it proves from what it suggests.

The third step is to write a failure note. Name the gap, the period, the item, and the sources reviewed. State the conclusion that the sources support. State the uncertainty that remains. Avoid language that assigns blame.

The fourth step is to assess the effect on findings. If the failure concerns an item that was never examined, the effect may be small. If it concerns the examined working copy's parent, the effect may be larger. Say which findings are affected.

The fifth step is to change the procedure if needed. A failure that came from a missing field should lead to a form change. A failure that came from an unlogged action should lead to an access rule. Record the change so a reviewer can see that the lesson was applied.

## Failure patterns in detail

The following patterns appear in many case reviews. Read them as descriptions of records, not as accusations about people.

1. Anonymous item. A container has no readable identifier. No record can be linked to it. The review cannot say what the item is. Fix: assign a new identifier with a note that describes how identity was established.
2. Split chain. Two identifiers refer to the same physical item because a label was copied wrongly. The records form two partial chains. Fix: link them with a note and keep both codes visible.
3. Open period. An issue has no return. The item appears to remain with the last analyst. Fix: find a sign-out entry or state that the gap remains.
4. Silent reseal. The seal number changes without a break note. The container history is unclear. Fix: find the reseal record or write that the reason is unknown.
5. Missing baseline. A verification report has a current value but no recorded baseline. No comparison is possible. Fix: state that verification was not performed rather than inventing a baseline.
6. Late cluster. Many entries were written on the same day although they describe different dates. The records may still be accurate, but they were not contemporaneous. Fix: mark them as late and name the sources used.
7. Silent edit. A record changed with no audit entry. The earlier value may be lost. Fix: recover it from an audit log if one exists and state the limitation.
8. Cross-site identifier mismatch. Two sites use different codes for one item. Fix: record the mapping with a dated note.
9. Unlogged derived copy. A report cites a file with no identifier or hash. Fix: record the derivation and hash the file if it still exists.
10. Missing final record. The item's status is not closed. Fix: locate the return or disposal entry or state that the chain remains open.

## Worked scenario: the split chain

A training case holds two drives. Drive A is labelled `EX2026-EV-0110`. Drive B is labelled `EX2026-EV-0111`. A transfer form for drive B accidentally uses the code for drive A. From that moment, two chains exist. One chain has too many entries; the other has too few.

A reviewer notices that `EX2026-EV-0110` has two issue entries on the same day with different seals. The reviewer reads both forms and sees that one describes drive B by its serial number. The physical labels and the collection photographs confirm the mapping.

The reviewer writes a note. The note states that a transfer form used the wrong identifier, that the physical labels support the correct mapping, and that both records are retained. The case index is updated to link the two codes. The hash baselines were computed from the correct images, so no reimaging is needed.

The effect on conclusions is assessed. Findings tied to each image remain linked to the correct item because the image files carried the right identifiers. The transfer history for drive B was incomplete for one period. The report states that limitation. A matching hash supports integrity of each image; it did not detect the swapped form.

## Additional worked examples

Example one concerns an item with two labels. A sealed bag carried `EX2026-EV-0120` on the outside and `EX2026-EV-0121` on a card inside. The collection record named `0120`. The analyst who opened the bag recorded findings under `0121`. A reviewer found two partial chains. The collection photograph showed both labels. A note linked the codes and stated that the outer code was the register identifier. Findings were reassigned to `0120` with the explanation attached.

Example two concerns a disposed item that reappears in a report. The disposition record closed the item. A later report cited the image as if it were still held. The reviewer checked the storage record and found no issue after disposition. The report was corrected. The image still existed in the repository, but the physical item was gone. The report was changed to name the stored image rather than the physical item. A matching hash supported integrity of the image. It did not make the physical item still available.

Example three concerns a cross-site identifier mismatch. Site A used `EX2026-EV-0122`. Site B used a local code with no case reference. The transfer record named both. A reviewer at headquarters searched by the case code and found only one side. The examiner added a mapping note to the case index. Both codes remained visible. Future reviews could follow the item across sites.

Example four concerns a late cluster. Eight transfer entries were all dated the day the case file was closed, although they described a two-week period. The entries were accurate according to the sign-out book. The reviewer marked them as late and stated the source. The chain was usable, but the record did not show contemporaneous custody. The report described this limitation.

Example five concerns an unlogged export. An analyst exported files to a folder outside the case structure. The access log recorded a read but no export. The reviewer found the folder and compared file hashes with the derived evidence record. Two matched; one had no derivation record. The report cited only the two supported files. The third was left out until it could be linked.

Each example shows that a failure is a question about records. The answer may be ordinary. The examiner must write it down. A matching hash supports integrity of bits. It does not prove authenticity, correct collection, or continuous custody. See [[Evidence-Handling-Errors]] for correction practice.

## Review questions

1. Name three ways a chain can break.
2. Why does a gap not prove that evidence changed?
3. What sources can reduce the effect of a gap without erasing it?
4. Why should a reviewer avoid assigning blame in a failure note?
5. What change to procedure might follow a repeated failure?

A good answer to the fifth question names a concrete change, such as a required seal field or an alert for an open issue. Recording the change matters as much as making it.

## Final note on disclosure

A failure that is disclosed can be evaluated. A failure that is hidden becomes a challenge to the whole file. Write the gap, the period, and the sources you reviewed. State what the sources support and what remains uncertain. Avoid a conclusion that goes beyond the records.

A reviewer reads the chain to decide whether to rely on an item. Give that reviewer the facts. A matching hash supports integrity of the data. It does not prove authenticity or correct collection. It does not close a gap in custody. Disclosure is the strongest response to a failure.

## Common misconceptions

| Misconception | Correction |
|---|---|
| A gap proves tampering | It shows missing documentation; other explanations exist. |
| A hash match erases a gap | A hash covers bits; the gap concerns custody. |
| Supporting records close the gap completely | They reduce the effect but may not replace a contemporaneous entry. |
| Only serious cases need full records | Every case needs continuous documentation. |
| Automation prevents failures | It changes where failures occur. |

## Review questions

1. Give three examples of a chain-of-custody failure.
2. Why does a gap not prove that evidence was altered?
3. What sources can reduce the effect of a gap?
4. Why can a hash match not repair a transfer failure?
5. What should a failure note contain?

## Summary

A failure is a break in documentary control, not proof of altered evidence. Detect failures by comparing records and sources. Preserve the original records, gather support, and write a failure note that states both the supported conclusion and the remaining uncertainty. A matching hash supports integrity; it does not prove authenticity or correct collection. Disclose failures openly and improve the procedure.

## References

- [ISO/IEC 27037:2012: Guidelines for identification, collection, acquisition and preservation of digital evidence](https://www.iso.org/standard/44381.html) — ISO/IEC. 2012. Accessed 2026-11-27.
- [NIST SP 800-86: Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final) — NIST. September 2006. Accessed 2026-11-27.
- [Python documentation: csv — CSV File Reading and Writing](https://docs.python.org/3/library/csv.html) — Python Software Foundation. Accessed 2026-11-27.
- [NIST FIPS 180-4: Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/final) — NIST. August 2015. Accessed 2026-11-27.
