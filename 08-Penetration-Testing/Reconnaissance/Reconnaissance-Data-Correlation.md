---
title: Reconnaissance Data Correlation
aliases:
  - Recon Correlation
  - OSINT Data Fusion
tags:
  - penetration-testing
  - reconnaissance
  - analysis
  - methodology
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: intermediate
---

# Reconnaissance Data Correlation

> [!info]+ Key idea
>
> Correlation joins observations from independent sources into a single claim with a stated confidence. It turns a list of facts into a reliable picture and exposes conflicts that need investigation.

> [!warning]+ Authorization boundary
>
> Correlate data from owned assets, authorized targets, or lab datasets. A correlation that points to an out-of-scope asset produces a referral, not a test. Never use correlation to justify expanding scope.

---

## 1. Fundamentals

Correlation is the act of linking observations that describe the same thing. A subdomain from a certificate log and an address from DNS may describe the same host. A cookie name from a response and a technology named in a job advert may describe the same product. A tester joins them and states what the combined evidence supports.

Why correlate? Because one source is rarely enough. A search result may be stale. A certificate may exist for a name that no longer resolves. A header may be changed by a proxy. When two independent sources agree, the claim is stronger. When they disagree, the conflict often points to a migration or a configuration mistake.

The output of correlation is a claim with a confidence level. A claim states the fact, the sources, the date, and the confidence. A claim does not hide a conflict. A tester records both values when sources disagree.

Independence is the key idea. Two copies of the same indexed page are not independent. A DNS answer and a certificate log entry are independent because different operators published them. A tester notes which sources are independent before raising confidence.

Correlation also reveals relationships. A name may link to an address, a certificate, a provider, and a team. Those links form a graph. [[Attack-Surface-Mapping]] uses the graph to organise the inventory. [[Reconnaissance-Documentation]] stores the evidence behind each link.

A beginner should learn one habit first. Never overwrite a source with another source. Keep both values. A conflict is data. A tester resolves it in writing with an explanation.

---

## 2. Core theory

Correlation follows a five step method.

1. Normalize observations into comparable fields.
2. Group observations that share a key, such as a name or an address.
3. Check whether the sources are independent.
4. Score the claim using a simple confidence scale.
5. Record conflicts as separate observations.

Normalization makes joining possible. Names are lowercased. A trailing dot is handled consistently. Addresses are written in a canonical form. Dates include a time zone. Without normalization, the same host may appear as two rows.

Grouping uses a key. A name is the most common key. An address is useful when names differ. A certificate fingerprint is useful for grouping names covered by one certificate. A tester records the key used for each group.

Independence is judged by the operator of the source. DNS data comes from a name server operator. Certificate data comes from a log and a certificate authority. Search data comes from an index operator. Two sources operated by the same service are not independent even if they show different fields.

A simple confidence scale works well. Level one means a single unverified lead. Level two means one authoritative source. Level three means two independent authoritative sources. Level four means three or more independent sources with consistent values. A claim states its level.

Conflicts are scored separately. A conflict between two authoritative sources is important. A conflict between an authoritative source and a derived source is less important. A tester records which source is stronger and why.

```mermaid
flowchart TD
  A["Normalized observations"] --> B["Group by key"]
  B --> C["Check source independence"]
  C --> D{"Values agree?"}
  D -->|Yes| E["Raise confidence"]
  D -->|No| F["Record conflict"]
  E --> G["Claim"]
  F --> G
```

The diagram shows the scoring path. Agreement raises confidence. Disagreement creates a conflict note. Both end in a claim.

Time adds a dimension. Two sources may agree about a name but disagree about a value because they observed it at different times. A tester records the observation time beside each value. A recent authoritative answer usually outweighs an older derived answer for current state. An older answer remains valid as history.

---

## 3. Technical internals

A join key must be stable. A fully qualified domain name is stable when normalization is consistent. An IPv4 address is stable. An IPv6 address should be written in canonical form. A certificate fingerprint is stable because it is derived from the certificate bytes. A tester records the key format in the evidence store.

A claim has a defined structure. It holds a subject, a predicate, an object, a source list, an observation time, a confidence level, and a conflict list. A example subject is a hostname. A predicate is a relation such as resolves to. An object is an address. A source list names the systems that published the evidence.

Conflict resolution follows a rule. An authoritative current source outranks a derived source. A recent source outranks an older source for present state claims. A direct observation outranks an inference. A tester writes the rule beside the decision. A reviewer can then agree or disagree.

Historical claims need different handling. A name that appeared in a certificate log and no longer resolves is a historical lead. A tester states that the certificate was issued at a date. A tester does not state that the host is currently live. A claim about the past and a claim about the present can both be true.

Wildcard answers create a special correlation problem. Many names may resolve to the same address because of a wildcard. A tester detects the wildcard first. Correlated names that share the wildcard address are flagged. A tester does not treat them as independent confirmations of each other.

Shared infrastructure also matters. A name on a content delivery network and another name on the same address do not prove common ownership. A tester records the provider. A tester does not join two names into an ownership claim without stronger evidence.

Evidence graphs help. A tester can draw a graph with names, addresses, certificates, and providers as nodes. Edges represent observed relationships. A graph reveals clusters. A cluster of names around one certificate may represent a service family. A tester labels inferred edges differently from observed ones.

```mermaid
flowchart TD
  A["Certificate name"] --> B["DNS address"]
  B --> C["Provider"]
  A --> D["Web cookie name"]
  D --> E["Technology clue"]
  C --> F["Correlated claim"]
  E --> F
```

The diagram shows a small evidence graph. Observed edges join a certificate name, an address, a provider, and a cookie. A tester states which edges are observed.

---

## 4. Practical implementation

Use a domain you own. The workflow correlates three sources into one claim.

1. Collect a DNS answer for a name.
2. Collect a certificate log entry for the same name.
3. Collect a header from the owned host.
4. Normalize the name and the observed values.
5. Group the three observations.
6. Check independence and assign a confidence level.
7. Write a claim with a source list and a date.

```bash
# DNS observation for an owned name.
dig www.lab.example.test A +noall +answer

# Certificate index observation for the owned suffix.
curl -sS "https://crt.sh/?q=www.lab.example.test&output=json"

# Header observation from the owned host.
curl -sS -I https://www.lab.example.test
```

The first command reads an address. The second reads certificate records. The third reads headers from the owned host. Each creates an observation. The third is active and stays in the lab.

Expected output includes an address, a set of certificate records, and a header block. A tester stores each raw response. A tester extracts only the fields needed for the claim.

Interpretation follows the scoring rule. A name confirmed by DNS and a certificate has at least level three confidence for existence. A product clue from a single cookie has level one or two. A tester does not mix the two claims.

Common errors include joining sources that are not independent, ignoring a wildcard, and overwriting a conflicting value. Record each error and correct the claim with a new version.

Limitations include incomplete source coverage and derived data. A tester states that correlation increases confidence but does not prove completeness.

Defensive relevance is clear. An organisation can correlate its own DNS, certificate, and web data to find shadow assets. A mismatch often reveals a forgotten service. A tester can recommend continuous correlation as a remediation.

---

## 5. Advanced practice

Enterprise correlation uses a data model. Sources are registered with an operator name, a type, and a freshness window. Observations are stored with a key and a timestamp. A rule engine groups observations and scores claims. A human reviews any claim with a conflict. [[Reconnaissance-Automation]] describes the pipeline side.

Dependency separation matters. A name that resolves to a provider endpoint is a dependency. Correlating it with another tenant's name on the same address is invalid. A tester records provider addresses as shared infrastructure and excludes them from ownership joins.

Graph analysis reveals clusters. A cluster of subdomains, certificates, and addresses that share keys often represents one service. A tester labels the cluster and records the observed edges. A tester does not infer a team owner unless public evidence supports it.

Change over time is a correlation dimension. A name that appeared in three certificates over two years and resolves today is a stable service. A name that appeared once and does not resolve is historical. A tester writes time aware claims.

Confidence calibration improves with review. A tester can compare claims with later findings. If many level three claims fail verification, the scoring rule is too generous. A tester adjusts the rule and records the change.

Trade-offs involve automation and judgement. A script can group and score, but it cannot judge independence in unusual cases. A tester reviews all high impact claims manually. A tester allows the script to flag conflicts only.

> [!important]+ Correlation rule
>
> Agreement raises confidence. It does not prove ownership or reachability. State exactly what the sources support.

---

## Guided lab exercise

The objective is to correlate three observations for a domain you own. Prerequisites are the domain, a DNS tool, a certificate index, and a web host. Store all raw responses.

Follow these steps. First, query an address record for a name. Second, query a certificate index for the same name. Third, request headers from the owned host. Fourth, normalize the name across all three. Fifth, list the operator behind each source. Sixth, score the claim using the four level scale. Seventh, write a claim with a source list and a date. Eighth, write a second claim at a lower confidence for the technology clue.

Expected observations include a matching DNS address, a certificate entry, and a header set. The certificate may be older than the DNS answer. That is normal. A cookie may provide a weak technology clue.

Interpretation stays within the sources. State which sources are independent. State the confidence level. State any conflict. Do not claim ownership.

Cleanup is read-only. Delete the lab folder after the claims are stored. Restore nothing.

## Depth checkpoints

At the fundamentals level, the reader should be able to define correlation and independence. At the core theory level, the reader should be able to describe the five step method. At the internals level, the reader should be able to design a claim structure. At the practical level, the reader should be able to correlate three sources for an owned name. At the advanced level, the reader should be able to manage a source catalogue and review conflicts.

## Field reference

### What this note is for

reconnaissance data correlation supports one part of reconnaissance: join independent observations into a claim with a stated confidence. The tester applies it to observations collected from owned assets or authorized targets. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are DNS answers, certificate logs, search indexes, and HTTP responses. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, normalize observations into comparable fields. Second, group observations that share a key. Third, check whether the sources are independent. Fourth, score the claim on a simple scale. Fifth, record conflicts as separate observations. Sixth, promote verified claims into the map. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a subject, a relation, an object, a source list, and a confidence level. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. derived copies are not independent, a wildcard creates false agreement, a shared address breaks ownership joins, and a missing timestamp prevents comparison. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. incomplete source coverage and the judgement needed to assess independence. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. correlate your own DNS, certificate, and web data and investigate mismatches. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does reconnaissance data correlation answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Attack-Surface-Mapping]] and [[Reconnaissance-Documentation]].

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: derived copies are not independent

The observed event is derived copies are not independent. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: a wildcard creates false agreement

The observed event is a wildcard creates false agreement. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: a shared address breaks ownership joins

The observed event is a shared address breaks ownership joins. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: a missing timestamp prevents comparison

The observed event is a missing timestamp prevents comparison. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Treating derived copies as independent sources.
- Overwriting a conflicting value.
- Joining names that share a wildcard address.
- Claiming ownership from a shared address.
- Ignoring observation times.

## Defensive perspective

Correlate your own DNS, certificate, and web data. Investigate mismatches. Identify shadow assets. Label inferred relationships clearly. A correlated inventory is more reliable than a single source list and supports faster incident response.

## References

- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
- [ATT&CK Tactic: Reconnaissance](https://attack.mitre.org/tactics/TA0043/) — MITRE ATT&CK. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
