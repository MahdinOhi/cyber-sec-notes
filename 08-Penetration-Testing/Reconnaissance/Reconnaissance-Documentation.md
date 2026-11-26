---
title: Reconnaissance Documentation
aliases:
  - Recon Evidence Management
  - Reconnaissance Notes
tags:
  - penetration-testing
  - reconnaissance
  - documentation
  - evidence
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: beginner
---

# Reconnaissance Documentation

> [!info]+ Key idea
>
> Reconnaissance documentation records what was observed, where it came from, when it was seen, and how strongly it is supported. Good documentation makes every finding auditable and every gap visible.

> [!warning]+ Authorization boundary
>
> Store only data the engagement needs. Follow the client's data handling rules. Never put credentials, personal contact details, or copied secret values into reconnaissance notes.

---

## 1. Fundamentals

Documentation is the evidence record of the reconnaissance phase. It is not the final report. It is the working set of notes that lets a reviewer reconstruct what happened.

A good record answers six questions for every item. What was observed? Which source published it? When was it observed? Which mode was used to collect it? How strong is the evidence? What is the scope status? A record that answers only the first question is a note. A record that answers all six is evidence.

Why does this matter? Because reconnaissance produces a large volume of small facts. A tester may collect hundreds of names, records, and headers. Without structure, the facts become unusable. With structure, a tester can sort, filter, and verify them. A reviewer can also check a claim without repeating the work.

Documentation also protects the tester. The rules of engagement require an activity log. A record of which source was contacted at which time shows that active steps stayed inside the test window. A record of errors shows that a negative result was not a guess. `02-Rules-of-Engagement/Testing-Activity-Log-Template.md` provides a related template.

The main artifacts are an observation table, a raw evidence store, a run log, and a summary map. The observation table holds normalized fields. The raw store holds original responses. The run log holds activity metadata. The summary map holds the current view. [[Attack-Surface-Mapping]] explains the map.

A tester writes notes as they work, not at the end. Memory is unreliable. A fact recorded minutes after collection is more accurate than one recorded days later. A tester develops the habit of writing before moving to the next step.

---

## 2. Core theory

Documentation follows a layered model.

1. Raw layer. Original responses are stored unchanged.
2. Field layer. Parsed values are stored with a reference to the raw layer.
3. Claim layer. A tester writes a short statement that interprets the fields.
4. Map layer. Claims are placed in the attack surface map.
5. Report layer. Verified claims become findings or context in the final report.

Each layer has a purpose. The raw layer supports verification. The field layer supports sorting. The claim layer supports reasoning. The map layer supports planning. The report layer supports the client. A tester never jumps from raw data to a report claim without the middle layers.

Confidence is a field in the claim layer. A simple scale works. Level one is a single unverified lead. Level two is one authoritative source. Level three is two independent authoritative sources. A claim states its level. A reader can then decide how much weight to give it.

Provenance is the record of origin. A claim that says a name exists must name the source. A claim that says a technology is in use must name the signals. A claim without provenance is an assertion. A tester avoids assertions.

Time is a field at every layer. A raw response has a capture time. A field has an observation time. A claim has a written time. A map has a version date. These timestamps make change detection possible.

Data minimization limits each layer. A tester stores the smallest raw response that supports a claim. A tester does not store entire pages when one line is relevant. A tester does not copy personal data into any layer.

```mermaid
flowchart TD
  A["Raw response"] --> B["Parsed field"]
  B --> C["Claim with confidence"]
  C --> D["Attack surface map"]
  D --> E["Report context"]
  E --> F["Review and correction"]
  F --> C
```

The diagram shows review feeding back to a claim. A reviewer may lower confidence or ask for verification. A tester updates the claim rather than deleting the history.

---

## 3. Technical internals

A raw evidence file needs a stable name. A tester uses a pattern that includes the date, the source, and the target. A file name such as a date followed by a source label followed by the domain is readable. A tester avoids spaces and special characters. A raw file is never edited after storage. A correction is written as a new observation.

A field row has a defined schema. Useful fields include an identifier, a target, a field name, a value, a source, a mode, a timestamp, a confidence, and a raw reference. The identifier stays stable across runs. The raw reference points to the stored response. A tester can then reconstruct the row.

A claim is written in one or two sentences. It states the fact, the source, and the confidence. A claim does not include speculation. A separate note holds the speculation as a lead. A tester labels a lead clearly.

Normalization rules are documented. A tester records how names are lowercased, how trailing dots are handled, and how addresses are written. A reviewer can then reproduce the same normalized form. A tester keeps the original form in a field.

Change history matters. A tester keeps earlier versions of the map. A change log records what changed and why. A new DNS answer may promote a historical lead to a verified asset. A contradictory header may lower confidence. A tester writes the reason beside the change.

Storage security is part of documentation. The evidence store contains a map of client exposure. A tester stores it in an approved location with access limited to the team. A tester does not place it in a public repository. A tester follows the client's retention rules and deletes data when the engagement ends.

Internal links help navigation. A note such as [[DNS-Reconnaissance]] can be referenced from a claim about DNS. [[Reconnaissance-Data-Correlation]] can be referenced when confidence is scored. A tester uses path text for other domains, such as `05-Vulnerability-Analysis/`.

```mermaid
flowchart TD
  A["Observation table"] --> B["Evidence store"]
  C["Run log"] --> B
  D["Claim notes"] --> B
  B --> E["Versioned map"]
  E --> F["Report"]
```

The diagram shows three inputs to one store. The map is versioned. The report draws from the map, not directly from raw files.

---

## 4. Practical implementation

Use a domain you own. The workflow records one observation correctly.

1. Query a record type for the owned domain.
2. Save the raw response with a dated file name.
3. Write one field row with source, mode, and timestamp.
4. Write one claim with a confidence level.
5. Add the claim to the map with a scope status.
6. Record the activity in a run log.
7. Review the record and check that all six questions are answered.

```bash
# Save a raw DNS response with a dated file name.
dig lab.example.test A +noall +answer > 2026-11-26_dns_lab-example-test.txt

# Read the saved file for review.
type 2026-11-26_dns_lab-example-test.txt
```

The first command writes a raw response to a file on Windows. The second displays it for review. Both target an owned domain. A tester on Linux would use `cat` instead of `type`. The file name includes the date, the source, and the target.

Expected output is the answer section of the DNS response. A tester does not edit the file. A tester records the resolver used in the field row, because the raw file does not show it.

Interpretation follows the claim format. A claim states that the name resolved to an address on that date through that resolver, with a confidence level. A claim does not state that the host is live. A claim does not state ownership.

Common errors include missing timestamps, edited raw files, copied values without a source, and claims that go beyond the evidence. Record each error as a correction rather than rewriting history.

Limitations include incomplete source coverage and the need for human judgement. Documentation records what happened. It does not guarantee completeness.

Defensive relevance is indirect but important. A tester who documents well can hand the client a clean inventory. The client can use it to remediate. A tester who documents poorly leaves the client with guesses.

---

## 5. Advanced practice

Enterprise documentation uses a shared workspace. The test team writes observations into a common store. Each entry has an owner and a review status. A second tester reviews claims before they reach the map. This peer review catches overstatements early.

Templates reduce variation. A tester keeps a claim template with fields for fact, source, date, mode, confidence, and scope. A tester fills the template rather than writing free form. [[Attack-Surface-Mapping]] defines the map schema that consumes the claims.

Version control helps. A tester stores structured files in a private repository with commit history. A change to a claim becomes a commit with a message. A reviewer can see who changed what and when. The repository stays private and contains no credentials.

Automation feeds documentation. A pipeline writes raw responses and field rows. A human writes claims. [[Reconnaissance-Automation]] describes the pipeline. A tester never lets a script write a claim, because a script cannot judge independence or scope.

Reporting draws from the map. A finding in the final report points to the claim and the raw evidence. A reviewer can trace the path. `09-Reporting/` covers the report structure. A tester does not copy raw evidence into the report body.

Trade-offs involve detail and time. A very detailed store takes longer to maintain. A very small store loses traceability. A tester chooses a level that supports review. The six questions are the minimum.

> [!important]+ Audit rule
>
> Every claim must be traceable to a raw response. If that trace is missing, the claim is a lead and is labelled as such.

---

## Guided lab exercise

The objective is to document one observation to audit standard. Prerequisites are an owned domain and a DNS query tool. No other tools are needed.

Follow these steps. First, query an address record. Second, save the raw response to a dated file. Third, write a field row with identifier, target, field name, value, source, mode, timestamp, confidence, and raw reference. Fourth, write a claim in two sentences. Fifth, add the claim to a small map with a scope status. Sixth, write a run log entry with the start time, end time, and request count. Seventh, review the six questions and answer them in writing.

Expected observations include an address answer and a saved file. The field row and the claim should agree. The run log should show one request. All outcomes are normal.

Interpretation stays narrow. State the fact and its source. State the confidence. State the scope status. Do not claim reachability or ownership. Do not edit the raw file.

Cleanup is read-only. Keep the evidence file and the map row. Delete nothing until the engagement retention rule applies. Restore nothing.

## Depth checkpoints

At the fundamentals level, the reader should be able to name the six questions. At the core theory level, the reader should be able to describe the five layers. At the internals level, the reader should be able to design a field row. At the practical level, the reader should be able to document one observation to audit standard. At the advanced level, the reader should be able to run a peer reviewed shared store.

## Field reference

### What this note is for

reconnaissance documentation supports one part of reconnaissance: record what was observed, where it came from, and how strongly it is supported. The tester applies it to evidence generated during an authorized engagement. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are raw tool responses, parsed field rows, run logs, and the summary map. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, capture a raw response with a dated file name. Second, write a field row with source and mode. Third, write a claim with a confidence level. Fourth, add the claim to the map with a scope status. Fifth, record the activity in a run log. Sixth, review the six questions before closing the entry. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as an identifier, a value, a source, a timestamp, a confidence, and a raw reference. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. an edited raw file breaks audit, a missing source blocks review, a copied value lacks provenance, and a claim beyond the evidence misleads. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. incomplete source coverage and the need for human interpretation. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. hand the client a clean inventory that can be verified and remediated. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does reconnaissance documentation answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Attack-Surface-Mapping]] and [[Reconnaissance-Data-Correlation]].

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: an edited raw file breaks audit

The observed event is an edited raw file breaks audit. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: a missing source blocks review

The observed event is a missing source blocks review. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: a copied value lacks provenance

The observed event is a copied value lacks provenance. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: a claim beyond the evidence misleads

The observed event is a claim beyond the evidence misleads. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Editing a raw response after storage.
- Writing a claim without a source.
- Omitting the mode or the timestamp.
- Copying personal data into notes.
- Treating a lead as a verified claim.

## Defensive perspective

A client who receives a well documented inventory can act on it. Each row has a source and a date. The client can verify and remediate. A tester who documents carefully also protects the client by avoiding unnecessary collection of personal data.

## References

- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [ATT&CK Tactic: Reconnaissance](https://attack.mitre.org/tactics/TA0043/) — MITRE ATT&CK. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [BIND 9 Administrator Reference Manual, dig documentation](https://downloads.isc.org/isc/bind9/cur/9.20/doc/arm/html/tools.html) — Internet Systems Consortium. Current stable branch. Accessed 2026-11-26.
