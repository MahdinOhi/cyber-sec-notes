---
title: theHarvester and crt.sh
aliases:
  - theHarvester Tool
  - crt.sh Query
tags:
  - penetration-testing
  - reconnaissance
  - osint
  - tools
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Tools and Techniques
difficulty: beginner
---

# theHarvester and crt.sh

> [!info]+ Key idea
>
> `theHarvester` collects public email patterns, hostnames, and employee role information from many sources. `crt.sh` is a public index of certificate transparency records. Both produce leads that require verification.

> [!warning]+ Authorization boundary
>
> Use owned domains or in-scope targets. Do not collect personal contact lists or contact anyone. Do not use any credential or email address found. Respect platform terms and rate limits.

---

## 1. Fundamentals

`theHarvester` is an open source OSINT tool. It queries search engines, public records, certificate data, and other sources for a domain. It returns hostnames, email patterns, and related public information. A tester uses it for a broad first pass. The tool is passive with respect to the target because it reads public sources. Some sources require an API key.

`crt.sh` is a web service that indexes certificate transparency logs. A tester queries it by domain and receives certificate records with names, dates, and issuers. It is one of the most useful sources for subdomain discovery. [[Certificate-Transparency]] explains the log system. [[theHarvester-and-crt.sh]] explains how a tester uses both together.

The two tools complement each other. `theHarvester` gives breadth across sources. `crt.sh` gives depth on certificate names. A tester runs both, merges results, and verifies names with DNS. [[Subdomain-Discovery]] explains the verification step.

Installation differs. `theHarvester` is distributed through package managers and from its repository. It requires Python and several dependencies. `crt.sh` needs no installation because it is a web service. A tester accesses it through a browser or `curl`. A tester verifies versions and reads official documentation.

Neither tool requires elevated privileges. A tester uses an assessment account for sources that need keys. A tester stores keys outside the evidence store. Full tool internals belong to `05-Linux-and-Ethical-Hacking-Tools/`. This note covers the reconnaissance application.

---

## 2. Core theory

`theHarvester` follows a source plugin model. Each plugin queries one provider. The tool runs selected plugins for a target domain and collects their output. It normalises names and addresses and writes a report. A tester selects plugins based on the requirement and the available keys.

`crt.sh` follows an index query model. A tester supplies a domain, sometimes with a wildcard prefix. The service returns certificate records. A tester extracts the subject alternative names and dates. A tester de-duplicates names because many certificates may cover the same name.

Email results need special care. A tester records only the pattern type and the domain suffix. A tester does not build a list of addresses. A tester does not send messages. A tester does not store personal data. [[Email-and-Organization-Information]] explains the boundary.

Source independence matters. A hostname from a certificate log and the same hostname from a search index are independent. Two hostnames from the same index are not. A tester records source tags in the output. [[Reconnaissance-Data-Correlation]] explains scoring.

Historical data is common. A certificate may exist for a name that no longer resolves. A search result may point to a deleted page. A tester marks those as historical leads. A tester verifies current state with DNS.

Wildcards matter for `crt.sh`. A certificate name beginning with an asterisk is a wildcard. A tester records it literally. A tester does not expand it into guessed names.

```mermaid
flowchart TD
  A["In-scope domain"] --> B["theHarvester plugins"]
  A --> C["crt.sh query"]
  B --> D["Hostnames and patterns"]
  C --> E["Certificate names and dates"]
  D --> F["Merge and de-duplicate"]
  E --> F
  F --> G["DNS verification"]
  G --> H["Verified inventory"]
```

The diagram shows two sources joining a verification step. A tester keeps source tags through the merge.

---

## 3. Technical internals

`theHarvester` command syntax takes a domain and a set of source names. A tester reads the installed help output because source names change over time. A common option selects sources. A common option selects output format. A common option loads API keys from a file. A tester uses a small source set first.

Output from `theHarvester` may be text, JSON, or HTML. A tester prefers structured output for parsing. A tester stores the raw output. A tester extracts hostnames and pattern types. A tester discards personal values.

`crt.sh` supports a web interface and a structured endpoint. A tester queries with a domain string. A leading percent sign acts as a wildcard in that service. A tester reads the documentation for current syntax. The output includes fields such as an identifier, a name value, an issuer, and dates.

Name parsing needs care. A `name_value` field may contain several names separated by newlines. A tester splits them. A tester lowercases and de-duplicates. A tester keeps the certificate identifier as a reference. A tester records the first and last observed dates.

Rate limits apply to both services. `theHarvester` plugins may be limited by their providers. `crt.sh` may limit repeated requests. A tester uses a modest pace. A tester stops on an error. A tester records the response.

Verification uses DNS. A tester queries each candidate name. A name with an address is verified. A name with a negative answer is historical. A name that matches a wildcard address is an artefact. A tester records the probe used.

```mermaid
flowchart TD
  A["Raw name list"] --> B["Normalize case"]
  B --> C["Split multiple names"]
  C --> D["Remove duplicates"]
  D --> E["Scope filter"]
  E --> F["DNS verification"]
  F --> G["Classified inventory"]
```

The diagram shows name processing. A tester keeps source tags through every step.

---

## 4. Practical implementation

Purpose: collect public hostnames for an owned domain. Installation: install `theHarvester` from its repository with Python dependencies; use `curl` for `crt.sh`. Privileges: none. Syntax: `theharvester -d domain -b sources` and an HTTPS query to `crt.sh`.

Important options include a source list, an output file, an output format, and a key file. A tester reads the help output for exact spelling. A tester selects sources that are allowed by the engagement and the provider terms.

```bash
# Collect public data for an owned domain.
theharvester -d lab.example.test -b certspotter,crtsh -f harvester_lab.json

# Query certificate records through curl.
curl -sS "https://crt.sh/?q=%.lab.example.test&output=json"

# Verify one discovered name.
dig dev.lab.example.test A +noall +answer
```

The first command uses source names that should be confirmed against the installed tool help. The second queries a public certificate index. The third verifies a name on the owned domain. A tester does not email any address found.

Expected output from `theHarvester` is a structured report with hostnames. Expected output from `crt.sh` is JSON with certificate records. Expected output from `dig` is an answer or a negative status.

Interpretation follows the lead rule. A hostname from a public source is a candidate. A DNS answer verifies it. A certificate name with no answer is historical. A wildcard is literal. A tester records a claim with a source and a date.

Common errors include a missing API key, a rate limit response, a wrong source name, and a parse error in JSON. A tester records the exact error and adjusts configuration.

Limitations include provider coverage and privacy rules. A tester states that the results reflect public sources at that time. A tester does not claim completeness.

Defensive relevance is direct. An organisation can run both tools on its own domains. It can retire unknown names and monitor new certificates. A tester can recommend this as a remediation.

---

## 5. Advanced practice

Enterprise use runs both tools on a schedule. A script collects output, normalizes names, and writes a diff. New names become alerts. A tester reviews each alert. [[Reconnaissance-Automation]] describes the pipeline. A tester uses assessment accounts for provider keys.

Source governance matters. A tester keeps a list of sources with their terms, rate limits, and key requirements. A new source is added only after review. A tester removes a source that becomes unreliable.

Email result handling is strict. A tester records the pattern type and the domain suffix. A tester does not build address lists. A tester does not contact anyone. A tester deletes raw email values after the pattern is recorded. A report states that role-level public information was reviewed.

Correlation improves results. A name from `crt.sh` and the same name from `theHarvester` is stronger than either alone. A name confirmed by DNS is stronger still. [[Reconnaissance-Data-Correlation]] explains scoring.

Trade-offs involve breadth and noise. Running many sources produces volume. Running a few trusted sources is cleaner. A tester starts with a small set and expands when a requirement needs it. A tester records which sources were used.

> [!important]+ Lead rule
>
> Output from both tools is a list of leads. A DNS answer or an authoritative source turns a lead into an asset.

---

## Guided lab exercise

The objective is to collect and verify public names for a domain you own. Prerequisites are the two tools and a DNS query tool. Store raw output in a lab folder.

Follow these steps. First, run `theHarvester` with two sources for the owned domain. Second, query `crt.sh` for the same domain. Third, save both raw outputs. Fourth, extract hostnames and split multi name fields. Fifth, de-duplicate while keeping source tags. Sixth, probe a random label for a wildcard. Seventh, verify each name with DNS. Eighth, write an inventory with name, source, answer, and status.

Expected observations include overlapping names, names that no longer resolve, and possible wildcard artefacts. A source may fail without a key. All outcomes are normal.

Interpretation stays narrow. State how many names came from each tool. State how many were verified. State how many were historical. Explain any wildcard filtering. Do not include personal data.

Cleanup is read-only. Delete the lab folder after the inventory is stored. Remove any temporary keys. Restore nothing.

## Tool comparison table

| Aspect | theHarvester | crt.sh |
|---|---|---|
| Type | Local OSINT tool | Public web index |
| Main output | Hostnames and email patterns | Certificate names and dates |
| Installation | Python package or repository | None |
| Verification | External DNS needed | External DNS needed |
| Personal data risk | Must be managed | Low |

## Field reference

### What this note is for

theHarvester and crt.sh supports one part of reconnaissance: collect public hostnames and certificate names for an owned domain. The tester applies it to owned domains or targets named in the scope document. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are search engines, public records, certificate logs, and organisation data. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, confirm the domain is in scope. Second, run theHarvester with a small source set. Third, query crt.sh for certificate records. Fourth, extract and normalize names from both outputs. Fifth, verify each name with DNS. Sixth, store the inventory with source tags. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a hostname, a source tag, a certificate date, and a DNS status. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a missing key empties a plugin, a rate limit truncates results, a certificate name may be historical, and a wildcard is not a real name. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. provider coverage, privacy rules, and the time lag of public indexes. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. run both tools on owned domains, retire unknown names, and monitor certificates. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does theHarvester and crt.sh answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Certificate-Transparency]] and [[Subdomain-Discovery]].

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: a missing key empties a plugin

The observed event is a missing key empties a plugin. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: a rate limit truncates results

The observed event is a rate limit truncates results. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: a certificate name may be historical

The observed event is a certificate name may be historical. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: a wildcard is not a real name

The observed event is a wildcard is not a real name. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Building an email address list from tool output.
- Treating certificate names as live hosts.
- Expanding wildcard names.
- Ignoring rate limits.
- Claiming the output is a complete inventory.

## Defensive perspective

Run both tools on your own domains. Investigate unknown names. Remove internal hostnames from public material. Monitor certificates. These steps reduce the public footprint an adversary can map.

## References

- [theHarvester documentation](https://github.com/laramies/theHarvester) — theHarvester project. Current documentation. Accessed 2026-11-26.
- [crt.sh certificate search](https://crt.sh/) — Sectigo. Current service. Accessed 2026-11-26.
- [RFC 9162: Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — RFC Editor. December 2021. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [ATT&CK Technique: Search Open Technical Databases](https://attack.mitre.org/techniques/T1593/006/) — MITRE ATT&CK. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
