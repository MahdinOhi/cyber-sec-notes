---
title: amass and subfinder
aliases:
  - OWASP Amass
  - Subfinder Tool
tags:
  - penetration-testing
  - reconnaissance
  - subdomains
  - tools
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Tools and Techniques
difficulty: intermediate
---

# amass and subfinder

> [!info]+ Key idea
>
> `amass` and `subfinder` automate subdomain discovery from many public sources. A tester treats their output as candidates and verifies every name with DNS before calling it an asset.

> [!warning]+ Authorization boundary
>
> Use owned domains or targets in the written scope. Configure sources that need API keys with an assessment account. Respect rate limits. Do not probe discovered hosts outside the scope.

---

## 1. Fundamentals

`amass` is an open source tool maintained by OWASP. It maps external attack surfaces by collecting data from many sources. Its enumeration mode gathers subdomains from certificates, search engines, public datasets, DNS, and other feeds. Its intelligence mode can store results in a database and show relationships. A tester uses it to build a candidate list quickly.

`subfinder` is an open source tool maintained by ProjectDiscovery. It focuses on passive subdomain discovery through many data sources. It is fast and produces a simple list of names. A tester uses it when breadth is needed without a full infrastructure graph.

Both tools automate work described in [[Subdomain-Discovery]]. Neither tool replaces verification. A name in a certificate may no longer resolve. A name from a data source may be historical. A tester verifies with `dig` and records the source.

Installation differs. `amass` is distributed as a binary and can also be installed with a Go toolchain. `subfinder` is distributed as a binary and can also be installed with Go. A tester verifies the version and reads the official documentation before use. A tester uses a lab virtual machine to keep tool configuration separate from daily work.

Neither tool requires elevated privileges for passive collection. Some modules may send direct DNS queries. A tester configures those modes only with authorization. Full tool internals belong to `05-Linux-and-Ethical-Hacking-Tools/`. This note covers reconnaissance application and interpretation.

---

## 2. Core theory

Both tools follow a source and pipeline model.

1. A source module queries a data provider.
2. The tool collects names and normalizes them.
3. The tool resolves or filters candidates where configured.
4. The tool writes output to a file or database.

`amass` supports multiple modes. An enumeration mode collects names and related data. An intelligence mode stores data in a graph like structure. A tester may combine them. A tester reads the official documentation for the current command names, because the project has changed syntax across versions.

`subfinder` emphasizes passive sources. It reads source configurations, queries providers, and writes a list. Several sources require an application programming interface key. A tester uses keys issued to an assessment account. A tester stores keys outside the evidence store.

Source independence matters. A name found by many tools from one index is not strongly confirmed. A name found through a certificate log, a public dataset, and DNS is stronger. [[Reconnaissance-Data-Correlation]] explains the scoring.

Output formats matter. A simple text list is easy to verify. A structured format carries source information. A tester prefers structured output so that each name has provenance. A tester stores raw output as evidence.

Wildcards create a known failure mode. If the target zone uses a wildcard, tools may report many names that all resolve to the same address. A tester runs the random label probe before trusting results. [[Subdomain-Discovery]] covers the probe.

```mermaid
flowchart TD
  A["In-scope domain"] --> B["Source modules"]
  B --> C["Name normalization"]
  C --> D["Optional resolution"]
  D --> E["Structured output"]
  E --> F["DNS verification"]
  F --> G["Verified inventory"]
```

The diagram shows the pipeline. Verification happens after the tool output. A tester never treats the tool list as final.

---

## 3. Technical internals

A source module implements one provider. It may query a certificate log, a public dataset, a search index, or a DNS service. Some providers require authentication. A tester configures keys through an environment variable or a configuration file. A tester never places keys in the evidence store.

Normalization removes duplicates and standardizes names. A tool may lowercase names and remove trailing dots. A tester records the normalization rule. A tester keeps the original raw output for review.

Resolution modules query DNS. A tester understands that a direct query to an authoritative server is active. A tester disables or limits those modules during a passive only window. A tester reads the tool's source list to know which modules make direct queries.

Rate limiting is built into mature tools. A tester still sets conservative values. A tester reviews error output for rate limit messages. A tester stops a run that produces repeated errors. A tester does not increase concurrency to work around a limit.

Output can include related data such as addresses, aliases, and source tags. A tester stores those fields. A tester writes a claim for each verified name with the tool source and the verification source. A tester records both.

Scopes need care. A tool may discover names under sibling domains. A tester filters by the exact in-scope suffix. A name outside the suffix is a lead for referral, not a target. A tester records it separately.

```mermaid
flowchart TD
  A["Tool output name"] --> B{"In exact scope?"}
  B -->|No| C["Refer as lead"]
  B -->|Yes| D["DNS verification"]
  D --> E{"Wildcard address?"}
  E -->|Yes| F["Flag as artefact"]
  E -->|No| G["Verified asset"]
```

The diagram shows filtering after tool output. A tester applies scope before verification.

---

## 4. Practical implementation

Purpose: discover candidate subdomains for an owned domain. Installation: download a signed release or install with Go from the official repository. Privileges: none for passive use. Syntax: both tools take a domain and output options. A tester reads `amass --help` and `subfinder -h` for the installed version.

Important options include a domain argument, an output file, a source selection, a rate or concurrency setting, and a structured output format. A tester uses a small source set for a first pass. A tester adds sources only when a requirement needs more coverage.

```bash
# Discover candidates with subfinder on an owned domain.
subfinder -d lab.example.test -o subfinder_lab.txt

# Discover candidates with amass on an owned domain.
amass enum -d lab.example.test -o amass_lab.txt

# Verify each candidate with a DNS query.
dig staging.lab.example.test A +noall +answer
```

The commands target an owned domain. The first two produce candidate lists. The third verifies one candidate. Replace placeholders with an owned suffix. Store API keys outside the evidence files.

Expected output is a list of names. The list may include historical names. It may include wildcard artefacts. A tester does not paste the list into a report as assets. A tester verifies each name.

Interpretation follows the verification rule. A name with a current DNS answer is verified. A name without one is a historical lead. A name that matches the wildcard address is an artefact. A tester records the tool source and the verification source.

Common errors include a missing API key, a rate limit message, an empty result because the suffix was wrong, and a parse error in output. A tester records the exact error and reviews configuration.

Limitations include source coverage and private data. A tool cannot find a name that no source knows. A tester states that the candidate list reflects public sources at that time.

Defensive relevance is strong. An organisation can run the same tools on its own domains. It can retire unknown names and monitor new ones. A tester can recommend this as a remediation.

---

## 5. Advanced practice

Enterprise use combines both tools. A tester runs `subfinder` for a fast broad pass and `amass` for richer relationship data. The outputs are merged and de-duplicated. A tester keeps source tags so that independence can be judged. [[Reconnaissance-Automation]] describes the pipeline.

API key governance matters. A tester uses an assessment account for each provider. Keys are stored in a secret manager or environment variable. A tester rotates keys after the engagement. A tester records which sources were enabled.

Resolution mode needs authorization. A tester separates passive runs from active runs. A passive run produces candidates. An active run verifies them. The activity log records the mode. [[Passive-vs-Active-Reconnaissance]] explains the boundary.

Correlation improves results. A name found by a tool and confirmed in a certificate log is stronger. A name found only by one tool is a lead. [[Reconnaissance-Data-Correlation]] explains scoring. A tester records source independence.

Trade-offs involve speed and depth. A fast run with few sources is quiet and cheap. A deep run with many sources finds more but takes longer and may hit limits. A tester agrees the depth with the client.

> [!important]+ Verification rule
>
> A tool output name is a candidate. A DNS answer or an authoritative source turns it into an asset.

---

## Guided lab exercise

The objective is to discover and verify subdomains for a domain you own. Prerequisites are the two tools, the domain, and a DNS query tool. Store raw output in a lab folder.

Follow these steps. First, run `subfinder` for the owned domain and save the output. Second, run `amass` for the same domain and save the output. Third, probe a random label for wildcard behaviour. Fourth, merge the two lists and remove duplicates while keeping source tags. Fifth, verify each name with DNS. Sixth, filter names that match the wildcard address. Seventh, write an inventory with name, source, answer, and status. Eighth, mark out-of-scope names as referrals.

Expected observations include overlapping names, historical names, and possible wildcard artefacts. A source may require a key and produce an error without it. All outcomes are normal.

Interpretation stays within evidence. State how many names each tool produced. State how many were verified. Explain the wildcard filtering. Do not claim the list is complete.

Cleanup is read-only for external systems. Delete API keys from the environment after the run. Keep the inventory as evidence. Restore nothing.

## Tool comparison table

| Aspect | amass | subfinder |
|---|---|---|
| Maintainer | OWASP | ProjectDiscovery |
| Focus | Attack surface mapping and relationships | Fast passive subdomain discovery |
| Output | Structured data and lists | Simple lists |
| Sources | Many, some need keys | Many, some need keys |
| Verification | Optional resolution modules | External verification needed |

## Field reference

### What this note is for

amass and subfinder supports one part of reconnaissance: build a broad candidate list of names under an in-scope domain. The tester applies it to an owned domain or a domain named in the scope document. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are certificate logs, search indexes, public DNS datasets, and organisation records. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, confirm the suffix against the scope document. Second, run subfinder with a small source set. Third, run amass with structured output. Fourth, probe a random label for a wildcard. Fifth, verify every candidate with a DNS query. Sixth, write the inventory with source tags. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a name, a source tag, an address answer, and a status. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a missing key produces an empty plugin result, a rate limit produces an error line, a wildcard produces repeated addresses, and a wrong suffix produces no names. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. private names, sources that require keys, and historical entries that no longer resolve. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. run both tools on owned domains, retire unknown names, and watch for new certificates. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does amass and subfinder answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Subdomain-Discovery]] for verification and [[Reconnaissance-Data-Correlation]] for scoring.

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: a missing key empties a plugin

The observed event is a missing key empties a plugin. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: a rate limit produces an error line

The observed event is a rate limit produces an error line. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: a wildcard produces repeated addresses

The observed event is a wildcard produces repeated addresses. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: a wrong suffix produces no names

The observed event is a wrong suffix produces no names. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Treating a tool list as a verified inventory.
- Ignoring wildcard artefacts.
- Sharing API keys between personal and client work.
- Increasing concurrency after a rate limit.
- Probing an out-of-scope name found by a tool.

## Defensive perspective

Run the same tools on your own domains. Investigate names you do not recognise. Retire forgotten services. Monitor new certificates. These steps reduce shadow assets.

## References

- [OWASP Amass documentation](https://github.com/owasp/amass) — OWASP. Current documentation. Accessed 2026-11-26.
- [Subfinder documentation](https://github.com/projectdiscovery/subfinder) — ProjectDiscovery. Current documentation. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [ATT&CK Technique: Active Scanning](https://attack.mitre.org/techniques/T1595/) — MITRE ATT&CK. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
