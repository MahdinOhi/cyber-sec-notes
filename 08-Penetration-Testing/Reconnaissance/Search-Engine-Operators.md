---
title: Search Engine Operators
aliases:
  - Search Operators
  - Query Operators for OSINT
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

# Search Engine Operators

> [!info]+ Key idea
>
> Search operators are special keywords that narrow a query to a site, a file type, a phrase, or a time window. A tester uses them to find public exposure on owned or in-scope domains.

> [!warning]+ Authorization boundary
>
> Search only in-scope domains and owned assets. Do not download private documents, bypass login walls, or test a host because it appeared in a result. A result is a snapshot, not proof of a live system.

---

## 1. Fundamentals

A search operator is a keyword or symbol that changes the scope of a query. A plain query matches general terms. An operator can restrict results to one website, one file extension, an exact phrase, or a date range. A tester uses operators to turn a broad question into a precise query.

The purpose in reconnaissance is to find exposure that a plain query would miss. A query restricted to an owned domain may reveal subdomains in indexed links. A query restricted to a file extension may reveal published documents. A query for an exact phrase may reveal a configuration string. [[Search-Engine-Reconnaissance]] explains the method around the operators.

Operators are a technique, not software to install. A tester uses the search interface or an official application programming interface. A tester follows the provider's terms. A tester uses an assessment account where bulk access is needed.

Provider syntax differs. A tester checks the current help page for the provider in use. A tester does not assume that an operator from one provider works on another. A tester records the provider and the exact query string as evidence.

Operators are passive with respect to the target. The search provider sees the query. The target does not. A tester still records the query in the activity log for audit.

---

## 2. Core theory

Operators fall into functional groups.

1. Site restriction limits results to a domain or a path.
2. File type restriction limits results to a media or file extension.
3. Phrase matching requires an exact sequence of words.
4. Exclusion removes terms or sites from the result set.
5. Time restriction limits results to a date window.
6. Boolean combination joins terms with AND, OR, or NOT logic.

Site restriction is the most useful. A tester uses it to keep all results on an in-scope domain. A site operator with a bare domain may include subdomains. A site operator with a path restricts further. A tester records the exact string.

File type restriction is useful for exposure discovery. A tester searches for extensions that commonly hold configuration, documents, or archives. A result is a lead. A tester handles any file under the data rules. A tester does not download more than needed.

Phrase matching is useful for specific strings. A tester may search for an internal looking name seen in a certificate. A match in an indexed page raises confidence. A tester records the page URL and the crawl time.

Exclusion cleans noisy results. A tester may remove a documentation subdomain that dominates results. A tester records the exclusion so that another person can repeat the query.

Boolean combination adds precision. A tester joins a site restriction with a file type restriction. A tester avoids overly complex queries, because an empty result is hard to interpret. A tester simplifies and retries.

```mermaid
flowchart TD
  A["Question"] --> B["Choose operator group"]
  B --> C["Build query string"]
  C --> D["Run query"]
  D --> E["Record provider and time"]
  E --> F["Classify results"]
  F --> G["Refine query"]
  G --> C
```

The diagram shows the refinement loop. A tester records each query so that the loop is repeatable.

---

## 3. Technical internals

A query string is data. A tester stores it exactly as entered. A tester records the provider, the language setting, and the time. Two identical strings on different providers may return different results.

Index entries have metadata. A result may show a title, a URL, a snippet, a crawl date, and a cached link. A tester reads all fields. A tester stores the URL and the crawl date. A tester treats a cached link as historical evidence.

URL structure reveals application clues. A path may name a directory. A parameter may name a feature. A tester records the observation without claiming a vulnerability. A path such as an administrative route is a lead for later validation.

Result counts are unreliable. A provider may round a count or report an estimate. A tester does not treat a count as an exact inventory. A tester reviews result pages directly.

Ranking affects coverage. Results beyond the first pages may be low quality. A tester refines the query rather than scrolling indefinitely. A tester records how many pages were reviewed.

Regional settings affect results. A query may return different items in different regions. A tester records the region where relevant. A global target may have region specific subdomains.

Redirects and canonical URLs complicate interpretation. A result may point to a URL that redirects elsewhere. A tester checks the destination before any action. A destination outside the scope is a boundary. A tester records the chain.

```mermaid
flowchart TD
  A["Query string"] --> B["Provider index"]
  B --> C["Result metadata"]
  C --> D["Check destination scope"]
  D -->|In scope| E["Verify with DNS or request"]
  D -->|Out of scope| F["Refer only"]
```

The diagram shows a scope check before verification. A tester never probes an out-of-scope destination.

---

## 4. Practical implementation

Purpose: find indexed exposure on an owned domain. Installation: none. Privileges: none. Syntax: provider specific operator keywords. A tester reads the current provider help page before running a series.

Important syntax concepts include a site prefix, a file type prefix, quoted phrases, a minus sign for exclusion, and date filters. A tester confirms the exact spelling on the provider help page. A tester uses one operator at first, then adds another.

```text
# Example query strings for an owned domain, shown as data.
site:lab.example.test
site:lab.example.test filetype:pdf
site:lab.example.test "internal"
site:lab.example.test -site:docs.lab.example.test
```

The block shows query strings as text. A tester enters them into a search interface and follows the provider terms. The strings target an owned domain. A tester does not paste personal data into a query.

Expected output is a result list with titles, URLs, snippets, and sometimes crawl dates. A tester records the provider and the exact query. A tester stores raw metadata for any result that supports a claim.

Interpretation follows the snapshot rule. A result proves that the index held an item at the crawl time. A DNS query proves current resolution. A direct request proves a live response if authorized. A tester states which applies.

Common errors include an unsupported operator, a query that is too narrow, a result that points outside scope, and a cached page mistaken for a live page. A tester records each and refines the query.

Limitations include crawler blind spots, regional differences, and rate limits. A tester states that the index is partial. A negative result is not proof of absence.

Defensive relevance is clear. An organisation can run the same queries on its own domain. It can remove exposed files and review public documentation. A tester can recommend periodic review.

---

## 5. Advanced practice

Enterprise use keeps a query catalogue. Each entry holds the question, the provider, the exact string, the last run date, and the result count. A tester repeats the catalogue on each engagement and compares results. A new result becomes a lead. [[Reconnaissance-Automation]] describes the pipeline side.

API access is preferred for larger scopes. An official application programming interface provides stable syntax and documented limits. A tester uses an assessment key. A tester stores the key outside evidence. A tester respects the quota.

Operator combinations need testing. A tester validates each combination on an owned domain before using it on a client target. A tester records the validation. That prevents an empty result caused by a syntax error from being read as no exposure.

Correlation joins results to other sources. A hostname from a query that also appears in a certificate log is stronger. [[Reconnaissance-Data-Correlation]] explains scoring. A tester records source independence.

Trade-offs involve breadth and precision. A site only query is broad and noisy. A site plus file type query is precise but may miss other exposures. A tester starts broad and narrows. A tester ends when new queries repeat known results.

> [!important]+ Snapshot rule
>
> Record the provider, the query string, the time, and the crawl date. A result without those fields cannot be audited.

---

## Guided lab exercise

The objective is to use operators to find indexed information about an owned domain. Prerequisites are a search interface and the owned domain. Store query metadata in a table.

Follow these steps. First, run a site only query. Second, add a file type restriction. Third, run an exact phrase query. Fourth, add an exclusion for a noisy subdomain. Fifth, record the provider, string, time, and result metadata for each. Sixth, check the destination scope of every result. Seventh, verify any discovered hostname with DNS. Eighth, classify each item as live, historical, or out of scope.

Expected observations include indexed pages, a few file results, and possibly a hostname that no longer resolves. A query may return no results. All outcomes are normal.

Interpretation stays narrow. State that the index is a snapshot. State which items were verified. Refer out-of-scope results without probing them. Do not download exposed files.

Cleanup is read-only. Delete any downloaded content after the exposure is recorded. Keep the metadata table. Restore nothing.

## Operator reference table

| Operator group | Purpose | Typical use |
|---|---|---|
| Site restriction | Limit results to a domain | Keep queries inside scope |
| File type restriction | Limit results to an extension | Find published documents |
| Phrase matching | Require an exact string | Confirm a specific clue |
| Exclusion | Remove terms or sites | Reduce noise |
| Time restriction | Limit to a date window | Focus on recent exposure |
| Boolean combination | Join or separate terms | Add precision |

## Field reference

### What this note is for

search engine operators supports one part of reconnaissance: narrow a public index query to a site, a file type, a phrase, or a window. The tester applies it to in-scope domains and owned assets only. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are search engine indexes, cached pages, and result metadata. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, write the question before the query. Second, choose one operator group. Third, build and record the exact query string. Fourth, check each result destination against scope. Fifth, verify discovered hostnames with DNS. Sixth, classify items as live, historical, or out of scope. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a provider, a query string, a result URL, and a crawl time. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. an unsupported operator returns nothing, an over-narrow query hides results, a cached page is historical, and a redirect can leave scope. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. crawler blind spots, regional differences, and rate limits. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. run a small query catalogue on your own domains and remove exposed files. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does search engine operators answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[Search-Engine-Reconnaissance]] and [[Reconnaissance-Data-Correlation]].

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: an unsupported operator returns nothing

The observed event is an unsupported operator returns nothing. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: an over-narrow query hides results

The observed event is an over-narrow query hides results. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: a cached page is historical

The observed event is a cached page is historical. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: a redirect can leave scope

The observed event is a redirect can leave scope. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Assuming an operator works the same on every provider.
- Treating a cached page as live.
- Probing a third-party destination from a result.
- Using too many operators and misreading an empty result.
- Forgetting to record the query string.

## Defensive perspective

Run a small query catalogue on your own domains. Review new results. Remove exposed files. Keep public documentation free of internal details. Ask providers to remove cached copies where supported. These steps reduce the snapshot an adversary can read.

## References

- [Google Search Help: Search operators](https://support.google.com/websearch/answer/2466433) — Google. Current help documentation. Accessed 2026-11-26.
- [Microsoft Bing search help](https://support.microsoft.com/en-us/bing) — Microsoft. Current help documentation. Accessed 2026-11-26.
- [RFC 9309: Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309) — RFC Editor. September 2022. Accessed 2026-11-26.
- [ATT&CK Technique: Search Victim-Owned Websites](https://attack.mitre.org/techniques/T1594/) — MITRE ATT&CK. Accessed 2026-11-26.
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) — OWASP. Current release. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
