---
title: Acquisition Errors
aliases:
  - Forensic Acquisition Errors
  - Collection Mistakes
tags:
  - digital-forensics
  - evidence-collection
  - errors
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Collection Concepts and Workflows
---

# Acquisition Errors

An acquisition error is a mistake or failure during the collection of digital evidence. Errors can change evidence, miss evidence, or make the record unreliable.

> [!info]+ Key idea
>
> Expect errors, design checks that catch them, and record every failure honestly. A documented error is recoverable; a hidden one destroys confidence.

Acquisition errors relate to [[Evidence-Handling-Errors]] and [[Chain-of-Custody-Failures]]. This note focuses on errors during collection rather than later custody.

```mermaid
flowchart TD
  CHECK["Check identity settings and hashes"] --> SYMPTOM{"Error observed"}
  SYMPTOM -->|Yes| STOP["Stop using affected copy"]
  STOP --> RECORD["Preserve error record"]
  RECORD --> CAUSE["Determine possible causes"]
  CAUSE --> REACQ["Reacquire if possible"]
  SYMPTOM -->|No| CONTINUE["Continue with verification"]
```

The diagram shows that an error stops the workflow until it is recorded and assessed. Continuing past an error hides the problem.

---

## Fundamentals

### Why errors happen

Acquisition is technical and time-pressured. Errors arise from:

- Rushing to preserve volatile data.
- Unfamiliar hardware or interfaces.
- Wrong device selection.
- Tool settings that are not understood.
- Poor labeling.
- Environment problems such as unstable power or network loss.

### Categories of errors

Errors fall into groups:

- Selection errors: imaging the wrong device or the wrong volume.
- Modification errors: writing to original evidence.
- Verification errors: hash mismatch or wrong algorithm recorded.
- Completeness errors: missing partitions, bad sectors, or an incomplete export.
- Documentation errors: wrong time, timezone, identifier, or tool version.
- Transfer errors: corrupted or misplaced files.

### Consequences

An error can:

- Change the original evidence.
- Produce an incomplete copy.
- Break the chain of custody.
- Create doubt about findings.
- Require reacquisition that may no longer be possible.

See [[Evidence-Integrity]] and [[Forensic-Acquisition-Verification]].

### The error response

When an error is suspected:

1. Stop using the affected copy.
2. Preserve the error record.
3. Determine whether the original changed.
4. Reacquire if possible.
5. Document the event and its effect.

Never hide an error or silently replace a file.

---

## Technical internals

### Wrong device selection

A common error is choosing the wrong disk. Multiple devices with similar size and model can be connected at once. Prevent this by:

- Recording serial numbers and device paths before acquisition.
- Matching the label to the physical device.
- Verifying the device identifier in the tool output.

Operating systems may name devices differently after a reboot. Record the identifier at the moment of collection. [[Evidence-Identification]] covers identification practice.

### Accidental writes

Writes can occur through:

- Mounting a file system without write protection.
- Automatic repair tools.
- A tool that writes temporary files to the source.
- A live system that changes state during collection.

Use write blockers and verify them. See [[Write-Blockers]]. A hash mismatch after acquisition is a sign of possible writes.

### Hash mismatches

A hash mismatch may mean:

- The source changed.
- The image is corrupted.
- The wrong algorithm was used.
- The wrong device was hashed.
- The device has unreadable sectors.

Investigate each possibility before concluding. [[Hash-Verification]] explains hash checks.

### Incomplete acquisition

Incomplete acquisition happens when:

- Partitions are missed.
- Bad sectors prevent a full read.
- A capture filter excludes relevant traffic.
- A cloud export has pagination limits.
- A memory capture fails partway.

Record what was missed. Do not present an incomplete copy as complete. [[Acquisition-Errors]] in practice requires a completeness check for each method.

### Clock and timezone errors

A wrong timezone or unsynchronized clock corrupts timelines. Record UTC and the original timezone for every source. See [[Timezones]] and [[Clock-Synchronization]] by path text.

---

## Forensic analysis

### Observable evidence of errors

Observable signs include tool error messages, hash mismatches, missing files, unexpected device names, and timestamps that do not fit. These are observations.

### Artifacts of the error itself

The error may create artifacts: a partial image file, a log entry, a temporary file, or a failed transfer record. Preserve these as evidence of what happened.

### Supported and unsupported conclusions

An examiner can state that a hash mismatch occurred and that reacquisition was performed. The examiner cannot claim the mismatch was harmless without evidence. State uncertainty.

### Alternative explanations

A mismatch may be a tool problem rather than evidence change. A missing partition may be intentional configuration. Offer alternatives and test them.

### Reliability and correlation

Reliability depends on catching errors early and recording them. Correlate the error record with tool logs and hashes. [[Digital-Evidence-Audit-Trails]] helps trace what happened.

---

## Practical implementation

The following examples are illustrative and were not executed. Validation status: `NOT_TESTED`.

### Checking for read errors during imaging

```bash
# Image a disposable test device to a raw file and display errors on stderr.
dd if=/dev/sdb of=/evidence/IMG-TEST.raw bs=4M conv=noerror,sync 2>/evidence/img-errors.log
```

Purpose: capture a disk while recording read errors. Installation: GNU `dd`. Privileges: elevated rights. Options: `noerror` continues after errors; `sync` pads blocks so offsets stay aligned. Expected output: an image file and an error log. Interpretation: any lines in the error log mean the image is incomplete. Limitation: `conv=noerror,sync` can hide the location of bad blocks; record them separately. Forensic relevance: never use on evidence without a write blocker.

### Comparing hashes

```bash
# Compare a source hash with an image hash saved in a manifest.
sha256sum -c /evidence/IMG-TEST.raw.sha256
```

Purpose: detect mismatch. Expected output: `OK` or `FAILED`. Interpretation: `FAILED` means the copy is not identical; stop and investigate. Limitation: the manifest may describe the wrong device.

### Validating device identity

```bash
# Print device identity before imaging.
udevadm info --query=all --name=/dev/sdb | grep -E 'ID_SERIAL|ID_MODEL'
```

Purpose: confirm the correct device. Installation: systemd `udevadm`. Expected output: serial and model values. Interpretation: compare with the evidence label. Limitation: device paths can change; recheck before each operation.

### Error record excerpt

```yaml
error_id: "ERR-20261127-001"
stage: "imaging"
symptom: "SHA-256 mismatch between source and image"
possible_causes:
  - "wrong device selected"
  - "source modified before collection"
  - "tool error"
action: "stopped, preserved logs, reacquired from verified copy"
original_modified: "unknown at time of writing"
verification_status: "failed then reacquired"
```

---

## Advanced

### Automating completeness checks

```python
"""
Objective: flag a hash mismatch from a verification manifest result.
Dependencies: Python 3.11+ standard library.
Installation: none required.
Validation status: NOT_TESTED. Illustrative example.
"""
result = "FAILED"
if result == "OK":
    print("PASS: hashes match")
else:
    print("STOP: mismatch, investigate before proceeding")
```

Limitations: this illustrates the decision, not real hash computation.

### Error detection across methods

Different methods have different failure modes:

- Disk: bad sectors, wrong device, write artifacts.
- Memory: capture failure, driver issues, symbol mismatch.
- Network: dropped packets, filter mistakes, clock errors.
- Mobile: lock state, encryption, tool limits.
- Cloud: pagination, retention expiry, permission errors.
- Remote: connection loss, command errors, agent changes.

Record the method-specific check used for each.

### Cascading errors

One error can cause another. A wrong identifier can lead to a wrong label, which leads to a wrong manifest. Trace the chain back to the first error and record it.

### Anti-forensic indicators

An adversary may cause errors deliberately by corrupting file systems or changing device identifiers. Ordinary failure is more common. Record observations and avoid claiming intent without support.

### Cross-source correlation

Detect errors by comparing sources. If a disk image lacks a partition shown in the device listing, investigate. [[Evidence-Preservation-Strategy]] explains how checks fit into a wider plan.

---

## Summary

Acquisition errors are inevitable; unchecked errors are not. Verify device identity, use write protection, compare hashes, and check completeness. Stop, record, and reacquire when an error appears. Never hide a failure.

## Error Case Studies and Prevention

Case studies make error patterns concrete. Each below includes an observation, a likely cause, a response, and a prevention step.

### Case study one: wrong disk imaged

An examiner images the second of two identical-looking disks. Observation: the image contains different files than expected. Cause: the device path was not matched to the physical label. Response: stop, preserve the incorrect image with its own identifier, recheck serial numbers, and reacquire the correct disk. Prevention: record serial numbers and device paths before imaging and recheck them at the moment of capture. See [[Evidence-Identification]].

### Case study two: write blocker left in write mode

An examiner images a disk through a blocker whose mode was not checked. Observation: the source hash differs after acquisition. Cause: the blocker was in writable mode or was bypassed by an adapter. Response: stop, document the change, and seek another source. Prevention: validate the exact configuration on disposable media and record the mode before connecting evidence. See [[Hardware-Write-Blockers]].

### Case study three: capture filter excludes key traffic

A network capture uses a filter that excludes port 22. Observation: no SSH traffic appears in the file. Cause: the filter was chosen to avoid capturing management traffic. Response: state that SSH was excluded and seek the data from another source. Prevention: define the filter from the scope and record it. See [[Network-Evidence-Acquisition]].

### Case study four: incomplete cloud export

An examiner exports audit logs but reads only the first page of results. Observation: the file covers a short part of the window. Cause: pagination was not handled. Response: retrieve remaining pages or record the gap. Prevention: verify event count and time range inside the export before closing the collection.

### Case study five: wrong timezone in the record

An examiner records a file timestamp as local time but labels it UTC. Observation: the timeline conflicts with network logs. Cause: timezone was not converted. Response: correct the record with a dated entry and recheck all times. Prevention: write all times in UTC and record original timezones separately. See [[Timezones]].

### Root cause analysis

For each error, ask what control should have caught it. Wrong disk points to identification. Hash mismatch points to write protection. Missing traffic points to scope and filters. Incomplete export points to tool limits. Wrong timezone points to time discipline. Fixing the control prevents a class of errors, not just one instance. Record the root cause in the case notes.

### Prevention checklist

Before acquisition: confirm identifier, serial number, tool version, mode, filter, timezone, and authorization. During acquisition: watch for error messages and unusual durations. After acquisition: compare hashes, check file size and time range, and verify the record. A checklist does not guarantee success, but it makes omissions visible.

### Reporting errors

Report an error plainly: what happened, when it was detected, what was affected, what was done, and what uncertainty remains. Do not hide an error to make the case look clean. A disclosed error with a sound response is far stronger than a hidden one discovered later. See [[Evidence-Collection-Documentation]].

## Key Terms and Guided Review

### Glossary

Bad sector is a storage block that cannot be read. Read errors during imaging may indicate bad sectors or a connection problem.

Capture filter is a rule that selects which frames are saved. A filter that excludes relevant traffic causes a completeness error.

Checksum is a value used to detect corruption. It is not always cryptographic and should not replace a hash.

Completeness error is a failure to collect all intended data. It may come from bad sectors, pagination, or filters.

Device path is the operating system name for a device, such as `/dev/sdb`. Paths can change, so identifiers must be verified.

Error record is a written account of what happened, when, what was affected, and what was done.

Hash mismatch is a difference between source and image hashes. It is a signal to stop, not to proceed.

Hot-swap is connecting a device while power is on. It can cause errors if unsupported by the interface.

Identifier mismatch is a confusion between evidence items. It is prevented by recording serial numbers and labels.

Known-answer test is a tool validation using data with an expected result. It detects tool errors before case work.

Pagination is provider-limited paging of results. Ignoring it causes incomplete cloud exports.

Read error is a failure reported during acquisition. Record it and assess its effect on completeness.

Root cause is the underlying control that failed, such as identification or write protection. Fixing it prevents a class of errors.

Timezone error is a wrong or missing timezone label. It corrupts timelines and correlation.

Write blocker bypass is a configuration where writes reach evidence despite a blocker. It is prevented by validation.

### Guided review questions

Question one: what is the first action when an error is suspected? Guidance: stop using the affected copy so the error is not compounded.

Question two: why record an error instead of quietly fixing it? Guidance: a documented error with a sound response is defensible; a hidden error discovered later destroys confidence.

Question three: what possible causes should be considered for a hash mismatch? Guidance: wrong device, source change, tool error, wrong algorithm, or bad sectors. Investigate each.

Question four: how can a wrong-device error be prevented? Guidance: record serial numbers and device paths before imaging and recheck at the moment of capture.

Question five: why treat a missing cloud export page as an error? Guidance: because the export is incomplete for the requested window. Retrieve the remaining pages or state the gap.

Question six: why fix the control rather than the symptom? Guidance: a control fix prevents a whole class of errors. Fixing one symptom leaves the cause in place.

Question seven: what belongs in an error report? Guidance: the event, detection time, affected items, response, root cause, and remaining uncertainty.

## Extended Error Prevention and Response Workflow

The following workflow expands the error guidance into a lab routine. Use it before, during, and after acquisition.

1. Before acquisition, read the authorization and list every item in scope. An error often begins with an item that was never in scope but looked similar to one that was.

2. Assign identifiers and record serial numbers. Check each physical item against its label. Two devices with the same model are not interchangeable.

3. Verify the tool version and settings against the method plan. A tool upgraded since the last case may have changed defaults. Record what you actually used.

4. Validate write protection on disposable media. Record the result. An unvalidated blocker is a source of silent errors.

5. Set the correct timezone on the collector and record the source timezone. A timezone error can corrupt every later timeline entry.

6. Define capture filters and export windows from the scope, not from habit. Record them. A reused filter from an earlier case is a common cause of missing data.

7. During acquisition, watch the tool output rather than walking away. Error messages, low packet counts, and unusually short run times are all signals.

8. Save error output to a log file with the case identifier. Do not rely on the terminal scroll buffer. A log that is not saved cannot be reviewed.

9. If a hash mismatch appears, stop. Do not re-image over the same output file. Preserve the failed image with its own identifier so the failure can be examined.

10. List possible causes before choosing one. Wrong device, tool error, source change, bad sectors, and wrong algorithm are all plausible. Test the cheap explanations first.

11. If the wrong device was selected, preserve the incorrect image as a process record and reacquire the correct device. Do not delete the incorrect image silently.

12. If a blocker failed, stop using that configuration and validate it again on test media. Do not switch to writable mode to finish the job.

13. If a capture filter excluded traffic, state the exclusion and seek the data elsewhere. Do not describe the capture as complete.

14. If a cloud export was paginated, retrieve remaining pages or record the gap. State the event count and time range observed in the file.

15. If a timezone was wrong, add a dated correction entry and recheck every affected time. Do not overwrite the original entry.

16. After acquisition, compare hashes, check file sizes, verify time ranges, and review the record. A quick review catches most errors before analysis begins.

17. Write an error report for any significant failure. Include the event, detection time, affected items, possible causes, action taken, and remaining uncertainty. Attach logs where available.

18. Perform a root cause review. Ask which control should have caught the error and update the procedure. A fix that addresses only the symptom leaves the same failure available for the next case.

19. At case close, confirm that every error has a record and that every affected item has a clear status. An item with an unresolved error must not be presented as verified.

Errors are not a sign of poor practice; hidden errors are. A lab that records failures and responds to them produces work that can withstand review. A lab that pretends nothing went wrong produces work that collapses under the first question about a missing hash or a shortened capture.

### Closing note

A final point about learning from errors: each failure should change the lab procedure, not just the single case. If an error was caused by a missing identifier check, add the check to the intake routine. If a hash mismatch resulted from an unvalidated blocker, require validation before every acquisition. The value of an error record is not the record itself; it is the procedure change that prevents a repeat. See [[Evidence-Preservation-Strategy]] for the wider plan.

### Final review prompts

Before closing a case with errors, ask four questions. First, is every error recorded with a time and an affected item? Second, was any affected item presented as verified despite an unresolved failure? Third, did the response preserve a record of the failed attempt rather than silently replacing it? Fourth, did the lab procedure change as a result? A yes to the first three and a concrete change for the fourth show that the error was handled as a learning event. A no to any question means the case record needs attention before it is final.

## References

- [NIST SP 800-86 Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Accessed 2026-11-27.
- [SWGDE Best Practices for Computer Forensics](https://www.swgde.org/) — Scientific Working Group on Digital Evidence. Accessed 2026-11-27.
- [dd(1) coreutils manual](https://www.gnu.org/software/coreutils/manual/html_node/dd-invocation.html) — GNU Project. Accessed 2026-11-27.
- [NIST CFReDS](https://www.cfreds.nist.gov/) — NIST. Accessed 2026-11-27.
- [Digital Corpora](https://digitalcorpora.org/) — Digital Corpora Project. Accessed 2026-11-27.
