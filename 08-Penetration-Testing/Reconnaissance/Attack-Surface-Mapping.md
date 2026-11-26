---
title: Attack Surface Mapping
aliases:
  - Attack Surface Map
  - External Attack Surface Mapping
tags:
  - penetration-testing
  - reconnaissance
  - attack-surface
  - methodology
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: intermediate
---

# Attack Surface Mapping

> [!info]+ Key idea
>
> Attack surface mapping turns collected reconnaissance data into a structured view of every in-scope point of interaction. The map drives enumeration priorities and gives the client a clear picture of their external exposure.

> [!warning]+ Authorization boundary
>
> Map only assets named in the scope. A discovered asset that is not clearly authorized is recorded as a lead and referred to the client. Do not probe it to confirm details.

---

## 1. Fundamentals

An attack surface is the set of points where an unauthorized person can interact with a system. Attack surface mapping is the process of recording those points in one structured view. In a penetration test, the map is the handoff between reconnaissance and enumeration.

The map has several layers. The first layer is the domain and address inventory. The second layer is the service layer, which lists what each host appears to offer. The third layer is the technology layer, which records products and versions where known. The fourth layer is the ownership layer, which links assets to teams or providers. A tester does not need every layer to be complete. The map states what is known and what is not.

Why is mapping important? Because a list of findings is hard to act on without structure. A map shows which assets are in scope, which are dependencies, and which lack evidence. It reveals gaps in coverage. It also prevents accidental testing of third-party systems.

The map is built from evidence collected in earlier notes. DNS gives names and addresses. Certificate logs give historical names. Search indexes give public paths. Code repositories give internal-looking hostnames. Technology fingerprinting gives product clues. [[Reconnaissance-Data-Correlation]] explains how to combine these sources.

A distinction matters here. Discovery finds assets. Mapping organises them. A tester can discover hundreds of names and still have a poor map if nothing is classified. The classification step is where analysis happens.

The output is a working document with a defined schema. [[Reconnaissance-Documentation]] explains how to keep it. The map is not a report. It is an internal artifact that supports decisions and evidence handling.

---

## 2. Core theory

Mapping follows a classification loop.

1. Take one candidate asset from the evidence store.
2. Check its scope status against the written authorization.
3. Assign a category, such as web, mail, cloud, or network.
4. Attach the supporting sources and dates.
5. Assign a confidence level.
6. Record gaps and contradictions.
7. Move to the next asset.

Scope status is the first gate. An asset is in scope, out of scope, a dependency, or unknown. Only in-scope assets proceed to enumeration. A dependency is recorded but not tested. An unknown asset is referred to the client for clarification.

Categories help prioritisation. A web application may be a higher priority than a parked domain. A mail gateway may have its own test constraints. A cloud endpoint may need provider permission. A tester uses categories to plan the next phase.

Confidence is explicit. A verified asset has a current authoritative answer. A historical asset has only past evidence. A lead has a single weak source. A map that mixes these levels misleads the reader. A tester labels each row.

Gaps are part of the map. A known name with no address is a gap. An address with no reverse name is a gap. A service with no technology clue is a gap. Recording gaps is more honest than silently omitting them. A gap often becomes a requirement for the next collection pass.

Contradictions are also part of the map. A header may name one product while a cookie names another. A certificate may exist for a name that does not resolve. A tester records both values. A contradiction is frequently the most useful row, because it points to a proxy, a migration, or a stale record.

```mermaid
flowchart TD
  A["Candidate asset"] --> B["Scope check"]
  B -->|In scope| C["Categorize"]
  B -->|Dependency| D["Record only"]
  B -->|Unknown| E["Refer to client"]
  C --> F["Attach sources"]
  F --> G["Assign confidence"]
  G --> H["Map row"]
  D --> H
  E --> H
```

The diagram shows the scope gate. Every candidate passes through it. A row can hold an asset, a dependency, or a referral. All three are useful.

The map is iterative. New evidence may change a category or a confidence level. A historical asset may become verified when a new DNS answer appears. A dependency may become in scope when the client extends the authorization. A tester keeps versioned copies of the map.

---

## 3. Technical internals

A map row has a defined set of fields. The field design determines whether the map is useful later.

A minimal row holds an identifier, a name, a type, a value, a source, a date, a scope status, a category, a confidence level, and a note. The identifier is stable so that later references do not break. The name is the exact observed string. The type is the record or asset type. The value is the answer or observation. The source names the system that published it. The date records the observation. The scope status records authorization. The category supports planning. The confidence level records strength. The note holds gaps and contradictions.

Normalization makes rows comparable. Names are lowercased. A trailing dot is handled consistently. Addresses are written in a canonical form. Duplicate rows are merged while retaining all sources. A tester never deletes a source when merging.

Evidence linking is essential. Each row points to a raw observation in the evidence store. The raw observation may be a saved DNS response, a certificate record, or a page metadata line. A reviewer can then verify the row without repeating the collection.

Relationships between rows matter. A CNAME links one name to another. An address may host several names. A certificate may cover several names. A tester records relationships as edges in the map. A simple table can hold them with a "related to" column. A graph view helps for large scopes.

A map can be expressed as a Mermaid diagram for reporting. A flowchart shows categories and relationships. A tester keeps the diagram small and readable. A large map is split into several diagrams. Each diagram is explained in text.

Prioritisation uses the map. An in-scope asset with high confidence and a service category is ready for enumeration. A historical asset needs verification first. A dependency needs permission. A lead needs more sources. A tester records the next action per row.

```mermaid
flowchart TD
  A["Domain inventory"] --> B["Map row"]
  C["Certificate data"] --> B
  D["Search results"] --> B
  E["Technology clues"] --> B
  B --> F["Prioritized enumeration list"]
```

The diagram shows four inputs joining one row structure. The output is a prioritized list. A tester does not call the map a finding list. It is a planning artifact.

---

## 4. Practical implementation

Use a domain you own. The workflow builds a small map from collected evidence.

1. Gather the evidence tables from earlier exercises.
2. Normalize names and merge duplicate rows.
3. Check each name against the scope statement.
4. Assign a category and a confidence level.
5. Link each row to its raw evidence.
6. Record gaps and contradictions.
7. Sort the rows by readiness for enumeration.

```bash
# Verify a candidate before adding it to the map.
dig www.lab.example.test A +noall +answer

# Read headers to assign a service category.
curl -sS -I https://www.lab.example.test
```

The first command verifies a name on the owned domain. The second reads headers from the owned host. Both are read-only. The second is active and creates a log entry, so it stays in the lab.

Expected output includes an address answer and a set of response headers. A tester records the exact values and the observation time. A tester does not guess values from a tutorial.

Interpretation follows the schema. A name with an address and a header is a verified web asset. A name with only a certificate entry is a historical lead. A name that resolves to a shared provider address is a dependency candidate.

Common errors include merging rows without keeping sources, skipping the scope check, and hiding contradictions. Record all three rather than simplifying the map.

Limitations include incomplete public data and stale evidence. A map is a view at a point in time. A tester records the date of the map.

Defensive relevance is strong. An organisation can build the same map for its own estate and compare it with the official asset register. Differences reveal shadow assets. A tester can recommend continuous mapping as a remediation.

---

## 5. Advanced practice

Enterprise mapping uses a database rather than a spreadsheet. The team stores rows with stable identifiers and relationships. A scheduled job refreshes DNS and certificate data. A diff highlights new, changed, and removed assets. A tester reviews the diff before each engagement.

External attack surface management is the operational form of this work. A service continuously discovers assets and assigns risk based on exposure and known weaknesses. A penetration tester can use such a service as a source, then verify every item manually. A tester does not treat a service rating as a finding.

Prioritisation combines readiness and relevance. An asset that is in scope, verified, and exposes a service is ready. An asset in a high risk category may be tested first. A tester agrees the priority order with the client. Risk rating itself belongs to `05-Vulnerability-Analysis/`.

Automation supports collection but not judgement. A script can populate rows. A human assigns confidence, resolves contradictions, and applies the scope. [[Reconnaissance-Automation]] describes the pipeline. A tester never lets a script decide scope.

Correlation raises confidence. A row backed by DNS, a certificate, and a public page is strong. A row backed by one guessed name is weak. [[Reconnaissance-Data-Correlation]] explains the scoring. A tester records the number of independent sources per row.

Trade-offs involve completeness and clarity. A very detailed map is hard to read. A very small map hides important assets. A tester keeps a master table with all fields and a short summary diagram for discussion. The two views serve different audiences.

> [!important]+ Map rule
>
> Every row needs a source and a scope status. A row without either is a lead, not an asset.

---

## Guided lab exercise

The objective is to build an attack surface map for a domain you own. Prerequisites are the evidence tables from earlier exercises and a spreadsheet or simple database. No new tools are required.

Follow these steps. First, collect all evidence tables in one place. Second, normalize names and merge duplicates while keeping every source. Third, check each name against the owned scope statement. Fourth, assign a category such as web, mail, or cloud. Fifth, assign a confidence level. Sixth, link each row to its raw evidence. Seventh, write a note for each gap or contradiction. Eighth, sort rows into a prioritized enumeration list.

Expected observations include duplicate names from several sources, a few historical leads, and at least one contradiction. Those outcomes are normal. A map with no gaps usually means the tester did not record gaps.

Interpretation is explicit. State how many rows are verified. State how many are historical. State how many are referred out of scope. Explain the sorting rule. Do not claim the map is complete.

Cleanup is read-only. Keep the map as evidence for the engagement. Delete no source references. Restore nothing.

## Depth checkpoints

At the fundamentals level, the reader should be able to define an attack surface and name its layers. At the core theory level, the reader should be able to describe the classification loop and the scope gate. At the internals level, the reader should be able to design a map row. At the practical level, the reader should be able to build a small map from evidence tables. At the advanced level, the reader should be able to manage a live map and prioritize enumeration.

## Field reference

### What this note is for

attack surface mapping supports one part of reconnaissance: turn scattered evidence into one structured view of in-scope assets. The tester applies it to assets named in the authorization and no others. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are DNS answers, certificate records, search results, and technology clues. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, collect the evidence tables from earlier exercises. Second, normalize names and merge duplicate rows. Third, check each row against the scope statement. Fourth, assign a category and a confidence level. Fifth, link each row to its raw evidence. Sixth, sort rows into a prioritized enumeration list. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a name, a category, a scope status, a confidence level, and a source. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a missing source blocks a row, a contradictory value creates a conflict note, a duplicate merge can lose provenance, and an unknown scope status creates a referral. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. private assets, stale evidence, and inferred ownership that the client has not confirmed. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. compare the map with the official asset register and investigate every unknown entry. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does attack surface mapping answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Reconnaissance-Documentation]] for the evidence schema and [[Reconnaissance-Data-Correlation]] for confidence.

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: a missing source blocks a row

The observed event is a missing source blocks a row. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: a contradictory value creates a conflict note

The observed event is a contradictory value creates a conflict note. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: a duplicate merge can lose provenance

The observed event is a duplicate merge can lose provenance. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: an unknown scope status creates a referral

The observed event is an unknown scope status creates a referral. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Skipping the scope gate.
- Merging rows without keeping sources.
- Hiding contradictions to make the map look clean.
- Treating the map as a vulnerability report.
- Letting a tool assign confidence without review.

## Defensive perspective

Build and maintain an external asset map. Compare it with the official inventory. Investigate unknown assets. Remove stale records and retire forgotten services. Monitor for new certificates and aliases. A map kept current is a practical defence against shadow infrastructure.

## References

- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
- [ATT&CK Tactic: Reconnaissance](https://attack.mitre.org/tactics/TA0043/) — MITRE ATT&CK. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
