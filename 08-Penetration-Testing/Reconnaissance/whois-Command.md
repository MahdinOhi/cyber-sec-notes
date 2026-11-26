---
title: whois Command
aliases:
  - whois Tool
  - WHOIS Client
tags:
  - penetration-testing
  - reconnaissance
  - whois
  - tools
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Tools and Techniques
difficulty: beginner
---

# whois Command

> [!info]+ Key idea
>
> `whois` is a command line client that reads registration records for domains, address ranges, and autonomous systems. It returns a text response whose fields vary by registry.

> [!warning]+ Authorization boundary
>
> Query owned domains, in-scope targets, or lab datasets. Avoid bulk automated queries. Redacted contact fields are normal and must not be unmasked.

---

## 1. Fundamentals

`whois` is a client program for the WHOIS protocol. The protocol is defined in RFC 3912. A client opens a connection to a server on port 43, sends a query string, and reads a text response. The response describes the registration of a domain, an IP address block, or an autonomous system number.

The purpose of `whois` in reconnaissance is to obtain registration facts before active testing. The useful fields are the registrar, the name servers, the creation date, the updated date, the expiry date, and the domain status codes. Personal contact fields are usually redacted. A tester uses the facts to build a domain map. [[WHOIS-and-Registration-Information]] explains the meaning of the fields.

`whois` is a legacy tool. It has no encryption and no standard response format. Its successor is RDAP, which returns JSON over HTTPS. A tester uses `whois` for a quick read and `curl` for structured RDAP data. [[curl-for-Reconnaissance]] covers the request tool.

Installation is simple on most systems. Linux distributions provide a package named `whois`. macOS includes a client. Windows does not ship a native client; a tester uses a package manager or an RDAP query with `curl` or PowerShell. A tester verifies the installed version with a help flag.

The command is read-only. It contacts a registry or registrar server, not the target host. It is therefore passive with respect to the client. The server operator sees the query.

---

## 2. Core theory

The WHOIS protocol has a simple design. A client sends a domain name followed by a line ending. The server returns a text block and closes the connection. There is no authentication and no session state. The server selects the response based on the suffix and its local policy.

Referrals are common. A registry server may hold thin data and refer the client to a registrar server for details. Some clients follow referrals automatically. A tester checks the output for a referral line. A manual follow is sometimes needed.

Registry policies shape the response. Generic top level domains and country code domains publish different field sets. Privacy rules redact personal data for many registrants. A tester records the registry and the query date to explain differences.

Output fields have consistent concepts but variable labels. A tester looks for concepts rather than exact strings. The registrar concept may appear as `Registrar`. The name server concept may appear as `Name Server`. Dates may use different labels and formats. A tester stores the original text.

Domain status codes are important. A status such as a transfer prohibition or a deletion prohibition is a protective setting. A tester records the codes. A domain with no protective codes may be at higher risk of hijack. A tester avoids overstating the risk.

RDAP comparison is useful. A tester can query the same domain through both protocols and compare fields. RDAP usually provides cleaner dates and structured events. A tester uses the structured response for automation.

```mermaid
flowchart TD
  A["Client query"] --> B["WHOIS server on port 43"]
  B --> C{"Thin record?"}
  C -->|Yes| D["Referral to registrar server"]
  C -->|No| E["Text response"]
  D --> E
  E --> F["Extract fields"]
```

The diagram shows a referral. A thin record leads to a second server. The tester records which server supplied the final answer.

---

## 3. Technical internals

A WHOIS query is a line of text. The query string may be a domain name, an address, an autonomous system number, or a handle. The server interprets the string according to its database. A tester sends one query per invocation.

Port 43 is reserved for the protocol. A firewall may block it. A tester records a connection timeout as a network issue, not as absence of data. A tester can use an RDAP query over HTTPS as an alternative.

Client behaviour varies by implementation. Some clients strip comments and normalise line endings. Some clients follow referrals. A tester reads the client help output before relying on flags. A tester records the client version in the activity log.

Response encoding is usually ASCII, but registry specific text may include other characters. A tester records the raw response. A tester does not edit the raw file. A tester writes parsed fields separately.

Time to live does not apply to registration data. A registry record changes on registration events. A cached response may be stale. A tester records the observation time and repeats a query when a change is expected.

Rate limiting is common. A registry may cap queries per source address. A tester reads the policy and applies a modest rate. A tester stops on a rate limit response. A tester never loops rapidly to bypass a limit.

Redaction is a policy outcome. A tester records the redaction text. A tester does not attempt to reveal the underlying data. A tester does not copy any personal value into a report.

```mermaid
flowchart TD
  A["Text response"] --> B["Registrar field"]
  A --> C["Name server fields"]
  A --> D["Lifecycle dates"]
  A --> E["Status codes"]
  B --> F["Evidence table"]
  C --> F
  D --> F
  E --> F
```

The diagram shows field extraction. A tester keeps the raw response beside the table.

---

## 4. Practical implementation

Purpose: read registration data for an owned domain. Installation: install the `whois` package on Linux, use the built in client on macOS, or use an RDAP query on Windows. Privileges: no elevated rights are needed. Syntax: `whois [options] target`.

Important flags vary by implementation. A common flag selects a specific server. A common flag requests the raw response without processing. A common flag enables or disables referral following. A tester reads local help output with `whois --help` or the manual page, because flags differ across builds.

```bash
# Read registration data for a domain you own.
whois lab.example.test

# Select a specific server when a referral is needed.
whois -h whois.example-registry.test lab.example.test

# Query an address range you own.
whois 192.0.2.0
```

The first command queries a domain. The second selects a server for a referral case. The third queries a documentation address range. Replace placeholders with owned values in a lab. Each command is read-only.

Expected output is a text block. It contains registrar, name servers, dates, statuses, and redacted contacts. A tester records the block as raw evidence. A tester does not paste the whole block into a report.

Interpretation follows the field meanings. Registrar names the registration provider. Name servers point to DNS authority. Dates describe the lifecycle. Statuses describe protective locks. Redacted contacts are policy. A tester writes one claim per field group.

Common errors include a `No match` response for a typo, a connection timeout on port 43, a thin referral that needs a follow up query, and a rate limit message. A tester records the exact response and retries once after a pause.

Limitations include redaction, registry variation, and text formatting. A tester states that registration data does not prove reachability or ownership. A tester uses RDAP for automation.

Defensive relevance is direct. An organisation can check its own records for accuracy, keep protective locks enabled, and monitor for unauthorised changes. A tester can recommend those controls.

---

## 5. Advanced practice

Enterprise use treats registration data as inventory. A script queries a domain list and stores extracted fields. A tester prefers RDAP for this work because JSON parsing is stable. `whois` is kept for spot checks and unusual suffixes. [[Reconnaissance-Automation]] describes the pipeline.

Correlation joins registration data with DNS. A name server in the record that differs from the live `NS` answer is a lead. A creation date that precedes the first certificate by years suggests a dormant domain. [[Reconnaissance-Data-Correlation]] explains scoring.

Thin registry handling needs a follow up. A tester reads the referral line and queries the named server. A tester records both servers. A tester does not assume the first response is complete.

Historical analysis uses archived responses. A tester may see a registrar change or a name server change. Archived data is derived. A tester labels it and verifies the current state.

Trade-offs involve speed and detail. A single `whois` query is fast. A referral chain and a manual comparison take longer. A tester chooses based on the requirement. A quick inventory uses one query per domain.

> [!important]+ Tool limit
>
> `whois` returns registration data only. It does not prove that a host is live or that the registrant operates the service.

---

## Guided lab exercise

The objective is to read and interpret a registration record for a domain you own. Prerequisites are the `whois` client and the domain. Store the raw response in a lab file.

Follow these steps. First, run the command for the owned domain. Second, save the raw output. Third, extract the registrar and name servers. Fourth, extract the three lifecycle dates. Fifth, list every status code. Sixth, note every redacted field. Seventh, query the live `NS` records and compare them with the registration response. Eighth, write a short claim with a source and a date.

Expected observations include a registrar, several name servers, dates, statuses, and redacted contacts. A mismatch with live `NS` records is possible after a recent change. All outcomes are normal.

Interpretation stays narrow. State what the record supplies. State what it does not prove. Do not infer a registrant identity from a redacted field. Do not treat a status code as a vulnerability.

Cleanup is read-only. Delete the raw file after the claim is stored. Keep no personal data. Restore nothing.

## Command reference table

| Aspect | Detail |
|---|---|
| Protocol | WHOIS over TCP port 43 |
| Standard | RFC 3912 |
| Transport | Plain text, no encryption |
| Common output | Registrar, name servers, dates, statuses |
| Structured successor | RDAP over HTTPS, RFC 7484 |
| Privileges | None |
| Authorization | Owned or in-scope domain only |

## Field reference

### What this note is for

the whois command supports one part of reconnaissance: read registration facts for an owned domain or address range. The tester applies it to owned domains, in-scope targets, and lab records. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are registry servers, registrar servers, and referral responses. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, confirm the domain is in scope. Second, run whois and save the raw response. Third, extract registrar and name servers. Fourth, extract lifecycle dates and statuses. Fifth, compare name servers with live DNS. Sixth, write a claim with source and date. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a registrar, a name server, a lifecycle date, and a status code. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a typo returns no match, a firewall blocks port 43, a thin record needs a referral, and a rate limit stops the run. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. redaction, registry variation, and the fact that registration data proves no reachability. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. keep records accurate, enable transfer and delete locks, and review changes. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does the whois command answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[WHOIS-and-Registration-Information]] and [[dig-and-nslookup-and-host]].

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: a typo returns no match

The observed event is a typo returns no match. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: a firewall blocks port 43

The observed event is a firewall blocks port 43. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: a thin record needs a referral

The observed event is a thin record needs a referral. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: a rate limit stops the run

The observed event is a rate limit stops the run. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Treating redacted data as missing data to recover.
- Assuming a registrant name proves ownership.
- Ignoring a thin referral.
- Running a bulk query without checking the policy.
- Using registration dates as service uptime evidence.

## Defensive perspective

Keep registration records accurate. Enable transfer and delete locks. Review changes. Use multi-factor authentication on registrar accounts. These controls reduce domain hijack risk.

## References

- [RFC 3912: WHOIS protocol specification](https://www.rfc-editor.org/rfc/rfc3912) — RFC Editor. September 2004. Accessed 2026-11-26.
- [RFC 7484: Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc7484) — RFC Editor. March 2015. Accessed 2026-11-26.
- [IANA RDAP Bootstrap Registry](https://data.iana.org/rdap/dns.json) — IANA. Current registry file. Accessed 2026-11-26.
- [Linux man page: whois(1)](https://man.openbsd.org/whois.1) — OpenBSD. Current manual. Accessed 2026-11-26.
- [BIND 9 Administrator Reference Manual, dig documentation](https://downloads.isc.org/isc/bind9/cur/9.20/doc/arm/html/tools.html) — Internet Systems Consortium. Current stable branch. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
