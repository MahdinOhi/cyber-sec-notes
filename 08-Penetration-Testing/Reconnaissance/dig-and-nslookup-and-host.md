---
title: dig, nslookup and host
aliases:
  - DNS Query Tools
  - dig nslookup host
tags:
  - penetration-testing
  - reconnaissance
  - dns
  - tools
type: tool
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Tools and Techniques
difficulty: beginner
---

# dig, nslookup and host

> [!info]+ Key idea
>
> `dig`, `nslookup`, and `host` are command line clients that query DNS. `dig` gives the most control and the clearest full response. The other two are useful for quick checks and cross platform work.

> [!warning]+ Authorization boundary
>
> Query owned domains or targets in scope. Direct queries to an authoritative server are active. Zone transfers must be explicitly authorized. Do not use these tools to probe discovered third-party hosts.

---

## 1. Fundamentals

A DNS query tool sends a question to a resolver and prints the answer. Three common tools do this job. `dig` is part of the BIND software suite and is the preferred tool for detailed work. `nslookup` is an older tool available on many systems, including Windows. `host` is a simple tool for quick lookups.

The purpose of these tools in reconnaissance is to read published DNS data precisely. A tester uses them to query record types, choose a resolver, inspect response flags, and detect wildcards. [[DNS-Reconnaissance]] explains the protocol behaviour. [[DNS-Records-Security-Relevance]] explains the meaning of each record type.

The three tools differ in output detail. `dig` prints the full DNS message by default, including the header, question, answer, authority, and additional sections. `nslookup` prints a compact answer. `host` prints a short list of answers. A tester uses `dig` when interpretation matters and the others for quick checks.

Installation varies. On Debian and Ubuntu, install the `dnsutils` package for `dig` and `nslookup`, and the `bind9-host` package for `host`. On Red Hat systems, install `bind-utils`. On macOS, the tools are present. On Windows, `nslookup` is built in and `dig` may be installed from a BIND package or used through a lab virtual machine. A tester verifies the version before a test.

None of these tools requires elevated privileges. Each contacts a resolver. A query to a configured resolver is passive toward the target when the answer is cached. A query to an authoritative server is active.

Full tool documentation for protocol analysis belongs to `05-Linux-and-Ethical-Hacking-Tools/`. This note covers the penetration testing application and interpretation.

---

## 2. Core theory

A DNS query tool builds a DNS message. The message contains a question with a name, a type, and a class. The client sets flags such as recursion desired. The server returns a message with a header and sections. A tester reads the whole message.

The header carries an identifier, flags, and counters. The authoritative answer flag says whether the response came from the zone owner. The recursion available flag says whether the server supports recursion. The status code says whether the query succeeded. A tester records these fields.

The answer section holds records. Each record has a name, a time to live, a class, a type, and a data value. The authority section holds referrals or the start of authority record for a negative answer. The additional section holds extra data such as glue addresses. A tester reads all three sections.

Resolver choice changes the result. A configured recursive resolver may answer from cache. An authoritative server gives a fresh answer. A tester records which resolver supplied each observation. A query to `8.8.8.8` or another public resolver is a common lab choice, but a tester follows the client's policy on external services.

Output modes matter. `dig` has a short mode that prints only answer lines. It has a multiline mode that prints the full message. A tester uses short mode for bulk collection and full mode for interpretation. A tester stores full output as evidence.

Reverse lookups use a special form. `dig` has a flag that accepts an address and builds the reverse name. `nslookup` accepts an address directly. `host` accepts an address directly. A tester verifies a pointer with a forward query.

```mermaid
flowchart TD
  A["Tool invocation"] --> B["Build DNS question"]
  B --> C["Send to resolver"]
  C --> D["Receive message"]
  D --> E["Read header and status"]
  E --> F["Read answer authority additional"]
  F --> G["Store evidence"]
```

The diagram shows the query path. A tester reads the whole message, not only the answer lines.

---

## 3. Technical internals

`dig` syntax follows the pattern of a command, optional flags, a name, an optional type, and an optional server. A tester can place the server with an at sign prefix. A common flag selects short output. A common flag removes sections from the output. A common flag requests a specific record type. A tester reads the manual page for the installed version.

`nslookup` supports two modes. Interactive mode starts a prompt where a tester enters queries. Non interactive mode takes a name and an optional server as arguments. A tester can set the record type inside the session. A tester records that output formatting differs from `dig`.

`host` takes a name or an address and an optional server. It prints answers in a compact form. It supports a flag to choose a record type. It is useful for a quick check during a workflow.

Status codes are central to interpretation. A success status means the query completed, though the answer may be empty. An `NXDOMAIN` status means the name does not exist in that zone. A `SERVFAIL` status means the server failed. A `REFUSED` status means the server declined. A tester records the exact code.

Time to live is reported in seconds. A tester records it. A low value means the record may change quickly. A cached answer may show a reduced time to live because time has elapsed.

The authoritative flag is important. A response with it set came from a server that holds the zone. A response without it may come from cache. A tester uses the flag to decide how strongly to state a claim.

EDNS0 options may appear in the additional section. A tester records them when relevant. A large response may include DNSSEC records. A tester reads the record types present.

Zone transfer syntax uses a special type name. A tester only uses it on a zone the tester owns or one explicitly authorized. A transfer returns every record in the zone. A refusal is a secure configuration.

```mermaid
flowchart TD
  A["Query name"] --> B{"Status code"}
  B -->|NOERROR| C["Read answer records"]
  B -->|NXDOMAIN| D["Record negative"]
  B -->|SERVFAIL or REFUSED| E["Record error"]
  C --> F{"Authoritative flag set?"}
  F -->|Yes| G["Strong claim"]
  F -->|No| H["Cached view claim"]
```

The diagram shows interpretation by status and authority. A tester records the branch.

---

## 4. Practical implementation

Purpose: query DNS records for an owned domain. Installation: use the system package manager as described above. Privileges: none. Syntax: `dig [flags] name [type] [@server]`, `nslookup [-type=TYPE] name [server]`, `host [-t TYPE] name [server]`.

Important `dig` flags include short output, no all sections with answer only, a chosen record type, and a chosen server. A tester confirms flag spelling with the local manual page, because builds differ. A tester uses full output for interpretation and short output for collection.

```bash
# Full answer for an owned domain.
dig lab.example.test A

# Short answer for collection.
dig lab.example.test MX +noall +answer

# Ask an authoritative server directly.
dig @ns1.example.test lab.example.test SOA

# Reverse lookup with dig.
dig -x 192.0.2.10

# Quick checks with the other tools.
nslookup lab.example.test
host -t TXT lab.example.test
```

The commands query an owned domain and a documentation address. Replace placeholders with owned values in a lab. The authoritative query is active. The transfer is not shown and must not be used outside an owned zone.

Expected output from `dig` full mode is a header, a question, an answer, and possibly authority and additional sections. Short mode prints answer lines only. `nslookup` and `host` print compact answers. A tester records the exact output and the resolver used.

Interpretation follows the status and authority flags. A name with an authoritative address is verified. A name with a negative answer is a lead. A name with an error is not a negative result. A tester writes a claim with a source and a date.

Common errors include a typo in the name, a timeout against an unreachable server, a refused transfer, and a cached answer after a zone change. Record each and repeat through a second resolver before concluding.

Limitations include split horizon views and cached data. A tester states that the answer describes the resolver's view. A tester does not infer host reachability from a DNS answer.

Defensive relevance is strong. An organisation can monitor authoritative DNS logs for enumeration patterns. It can restrict transfers. It can keep records accurate. A tester can recommend those controls.

---

## 5. Advanced practice

Enterprise use combines these tools in scripts. A tester uses `dig` short output for parsing because the fields are stable. A tester stores full output separately as evidence. `nslookup` is preferred on Windows where `dig` is not installed. `host` is used for quick cross checks. [[Reconnaissance-Automation]] describes the pipeline.

Wildcard detection uses a random label. A tester queries a label that is unlikely to exist. If the answer contains an address, the zone has a wildcard. A tester then filters enumeration results by answer value. A tester records the probe.

Authoritative comparison is a useful check. A tester queries a configured resolver and the authoritative server for the same name. A difference in time to live or value indicates cache or a recent change. A tester records both.

Cross tool verification catches mistakes. A tester confirms an important answer with two tools. Agreement raises confidence. A disagreement usually means a different resolver was used. [[Reconnaissance-Data-Correlation]] explains scoring.

Zone transfer analysis is an authorized lab exercise. A tester creates a local zone with permissive transfer, captures the full output, then restricts transfers and confirms a refusal. The exercise demonstrates both the risk and the fix.

Trade-offs involve detail and speed. Full output is informative but slow to parse. Short output is fast but loses flags. A tester uses both. A tester never relies on a single compact output for an important claim.

> [!important]+ Tool rule
>
> A DNS answer proves what a resolver returned. It does not prove that a host is live or that the client owns it.

---

## Guided lab exercise

The objective is to query and interpret DNS data for an owned domain with all three tools. Prerequisites are the tools and the domain. Store raw output in a lab folder.

Follow these steps. First, run `dig` in full mode for an address record. Second, run `dig` in short mode for mail records. Third, query the authoritative server for the start of authority record. Fourth, probe a random label for a wildcard. Fifth, repeat one query with `nslookup`. Sixth, repeat one query with `host`. Seventh, write a claim for each answer with a status and a source. Eighth, note any difference between tools.

Expected observations include matching answers from the three tools, a full header from `dig`, and either a wildcard address or a negative answer for the random probe. Differences between tools usually come from different resolvers.

Interpretation stays within the evidence. State the status code. State whether the authoritative flag was set. State the time to live. Do not claim reachability.

Cleanup is read-only. Delete the lab folder after the claims are stored. Restore nothing.

## Tool comparison table

| Tool | Output detail | Best use | Availability |
|---|---|---|---|
| `dig` | Full DNS message | Interpretation and evidence | BIND package, Linux and macOS |
| `nslookup` | Compact answer | Quick checks, Windows | Built in on Windows |
| `host` | Short answer list | Fast lookups | BIND package, Linux and macOS |

## Field reference

### What this note is for

dig, nslookup and host supports one part of reconnaissance: query DNS records and interpret the full response. The tester applies it to owned domains, in-scope zones, and authorized authoritative servers. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are recursive resolvers, authoritative name servers, and reverse zones. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, confirm the name is in scope. Second, choose the record type and the resolver. Third, run the query and capture full output. Fourth, read the status code and flags. Fifth, read the answer, authority, and additional sections. Sixth, store the response with the resolver and time. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as a name, a record type, a value, a time to live, and a status code. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a typo returns no name, a timeout means no reply, a refusal means the server declined, and a stale cache hides a change. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. split horizon views, cached answers, and the difference between resolution and reachability. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. restrict transfers, monitor query volume, and keep published records accurate. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does dig, nslookup and host answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[DNS-Reconnaissance]] and [[DNS-Records-Security-Relevance]].

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: a typo returns no name

The observed event is a typo returns no name. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: a timeout means no reply

The observed event is a timeout means no reply. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: a refusal means the server declined

The observed event is a refusal means the server declined. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: a stale cache hides a change

The observed event is a stale cache hides a change. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Reading only the answer lines and ignoring the status.
- Treating a cached answer as authoritative.
- Running a zone transfer outside scope.
- Forgetting that different resolvers can return different answers.
- Assuming a DNS answer proves a live host.

## Defensive perspective

Restrict transfers to approved secondaries. Monitor authoritative DNS query volume. Keep records accurate and remove stale entries. Use DNSSEC where operationally practical. These controls improve both security and reliability.

## References

- [BIND 9 Administrator Reference Manual, dig documentation](https://downloads.isc.org/isc/bind9/cur/9.20/doc/arm/html/tools.html) — Internet Systems Consortium. Current stable branch. Accessed 2026-11-26.
- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [Linux man page: nslookup(1)](https://linux.die.net/man/1/nslookup) — Linux man-pages project. Current manual. Accessed 2026-11-26.
- [Linux man page: host(1)](https://linux.die.net/man/1/host) — Linux man-pages project. Current manual. Accessed 2026-11-26.
- [Microsoft Learn: nslookup](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/nslookup) — Microsoft. Current documentation. Accessed 2026-11-26.
- [NIST Special Publication 800-115, Technical Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final) — NIST. Final. Accessed 2026-11-26.
