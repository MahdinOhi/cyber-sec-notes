---
title: Reverse DNS
aliases:
  - Reverse DNS Lookup
  - PTR Record Analysis
tags:
  - penetration-testing
  - reconnaissance
  - dns
  - protocol
type: concept
status: reviewed
created: 2026-11-26
updated: 2026-11-26
category: Reconnaissance Concepts
difficulty: intermediate
---

# Reverse DNS

> [!info]+ Key idea
>
> Reverse DNS maps an IP address back to a name through a pointer record. It reveals naming patterns and ownership claims, but a missing or mismatched pointer is common and must be interpreted carefully.

> [!warning]+ Authorization boundary
>
> Query pointer records for owned addresses, in-scope ranges, or lab datasets. A bulk sweep across a third-party range is active collection. Never probe a host discovered through a pointer unless it is in scope.

---

## 1. Fundamentals

Forward DNS maps a name to a value such as an address. Reverse DNS maps an address to a name. The record used is called a pointer record, or `PTR`. Pointer records live in a special reverse zone. For IPv4, that zone sits under a domain used for reverse mapping. For IPv6, a different domain and a nibble based format are used.

A tester queries reverse DNS for three reasons. First, a pointer may reveal a hostname that does not appear in forward DNS. Second, the naming pattern may reveal an environment, a service, or an organisation convention. Third, a mismatch between forward and reverse records may reveal configuration drift.

Reverse DNS is a claim made by the operator of the address range. The operator configures the reverse zone. A pointer does not prove that the named host belongs to the address owner in the way a forward record does. A tester states the distinction.

Many addresses have no pointer record. That is normal. A provider may not configure reverse zones for all customers. A missing pointer is not an error and not a weakness by itself. A tester records it as absent.

A pointer record may be stale. An address may have been reassigned while the name remained. A tester verifies a pointer with a forward query. If the name resolves back to the same address, the pair is consistent. If it resolves elsewhere, the tester records the inconsistency.

Reverse DNS connects to other reconnaissance sources. A hostname from a pointer may be searched in certificate logs and indexes. [[Subdomain-Discovery]] explains verification. [[DNS-Records-Security-Relevance]] covers the pointer record among other types.

---

## 2. Core theory

The reverse namespace is a tree, like the forward namespace. An address is written in reverse order and placed under a special domain. A query for an IPv4 address therefore asks for a name in that reverse tree. A tester can let a tool perform the reversal, or write it manually.

Delegation works in the reverse tree too. The operator of a range delegates the reverse zone to name servers. A tester can query those servers directly for a fresh answer. A query to a public resolver may come from cache.

Forward and reverse mapping are independent. A forward record can exist without a pointer. A pointer can exist without a forward record. Both can exist and disagree. A tester treats these as separate facts. A consistency check compares them.

Mail systems often use reverse DNS as part of anti-spam checks. A mail server address with no pointer may be treated with suspicion. That operational role makes reverse records security relevant. A tester records the pointer status of owned mail addresses.

Naming conventions are informative. A pointer that follows the same pattern as forward hostnames suggests consistent management. A pointer that uses a different pattern may indicate a legacy system or a provider default. A tester records the pattern as a lead, not a conclusion.

Historical analysis uses archived reverse observations. A pointer that changed over time may show a service migration. A tester labels archived data as derived. A current query is required before the pointer is called active.

```mermaid
flowchart TD
  A["IP address"] --> B["Reverse zone query"]
  B --> C{"Pointer found?"}
  C -->|Yes| D["Read hostname"]
  C -->|No| E["Record absent"]
  D --> F["Forward lookup of name"]
  F --> G{"Matches address?"}
  G -->|Yes| H["Consistent pair"]
  G -->|No| I["Record inconsistency"]
```

The diagram shows the consistency check. A pointer is compared with a forward answer. A mismatch becomes an observation rather than a discarded result.

Bulk reverse lookup is a different activity. A tester may sweep an owned address range to find names. Each query is active at the resolver and possibly at the authoritative server. A tester applies a modest rate and stops on errors. A sweep of a third-party range needs explicit permission.

---

## 3. Technical internals

For IPv4, a reverse query writes the four address octets in reverse order followed by the reverse domain suffix. A tool such as `dig` handles this with a flag. A tester should still understand the form, because a manual query may be needed in a lab.

For IPv6, the address is expanded to full hexadecimal groups. Each hexadecimal digit becomes a separate label, called a nibble. The labels are written in reverse order and placed under the IPv6 reverse domain. A full IPv6 reverse name is long. A tester usually lets a tool build it. A tester records that IPv6 reverse coverage is often sparse.

A pointer record value is a domain name. It must end with a root label in zone file form. A tester records the exact value. A trailing dot indicates an absolute name.

The reverse zone may contain other record types. Name server records delegate the zone. Start of authority records hold zone administration data. A tester can query these to learn who operates the reverse zone. That is a lead about the address provider.

Classless reverse delegation allows smaller ranges to be delegated. A tester may see a chain of delegations inside a provider range. A tester records the final authoritative server for the address.

Time to live applies to pointer records. A short time to live means the pointer may change quickly. A tester records the value. A cached pointer may persist after a change. A tester queries the authoritative server for a fresh answer.

Forward confirmed reverse DNS, or FCrDNS, is a consistency check. A name from a pointer is resolved forward. If it returns the original address, the pair is consistent. Many mail systems use this check. A tester can use it to validate a pointer. A tester does not claim that the check proves ownership.

```mermaid
flowchart TD
  A["IPv4 address"] --> B["Reverse the octets"]
  A --> C["IPv6 expanded digits"]
  B --> D["Reverse zone name"]
  C --> D
  D --> E["Pointer answer"]
```

The diagram shows name construction for both address families. A tester uses a tool for the common case and understands the form for a lab exercise.

---

## 4. Practical implementation

Use an address you own. The workflow checks a pointer and its forward consistency.

1. Confirm the address is in scope.
2. Query the pointer record for the address.
3. If a name is returned, query its forward address record.
4. Compare the forward answer with the original address.
5. Record the time to live and the authoritative source.
6. Repeat for a small owned range if authorized.
7. Store each result as a fact or an inconsistency.

```bash
# Reverse lookup for an owned address, replacing the example value.
dig -x 192.0.2.10 PTR +noall +answer

# Forward verification of a returned name.
dig host.lab.example.test A +noall +answer

# Inspect the reverse zone authority.
dig -x 192.0.2.10 NS +noall +answer
```

The first command queries a pointer for a documentation address. Replace it with an address you control. The second verifies a returned name. The third reads the reverse zone name servers. All queries are read-only. A bulk range sweep would be active and needs permission.

Expected output is a pointer name, a forward address, or negative answers. A tester records the exact status. An absent pointer is a normal result.

Interpretation follows the consistency check. A pointer that resolves forward to the same address is consistent. A pointer that resolves elsewhere is an inconsistency. A pointer with no forward record is a one way claim. A tester records all three outcomes.

Common errors include using a documentation address as if it were live, misreading a nibble based IPv6 name, and treating an absent pointer as a failure. Record the exact response and repeat through the authoritative server when needed.

Limitations include sparse IPv6 reverse coverage, provider defaults, and stale records. A tester states that a missing pointer does not prove anything about the host.

Defensive relevance is practical. An organisation can configure pointers for its public services, align them with forward records, and monitor for unexpected changes. Good reverse hygiene helps mail delivery and incident response.

---

## 5. Advanced practice

Enterprise reverse DNS work is an inventory exercise. The team holds a list of public addresses and compares pointer records with the canonical hostname list. A mismatch triggers a review. A missing pointer on a mail address is prioritised. A pointer that uses an old naming convention is a lead for a legacy service.

Provider relationships appear in reverse zones. A range delegated to a cloud provider indicates hosted infrastructure. A tester records the provider. A tester does not probe the provider's name servers beyond a read-only query.

Historical reverse data reveals moves. An address that pointed to one name and later to another may indicate a reassignment. A tester labels historical data as derived. A current query confirms the present state.

Correlation improves value. A pointer name that also appears in a certificate log is stronger evidence of a real service. A pointer name that matches a job advert convention may identify a team. [[Reconnaissance-Data-Correlation]] explains scoring.

Automation can sweep an owned range. A script queries each address, records the pointer, and performs a forward check. It writes raw responses and field rows. [[Reconnaissance-Automation]] describes the design. A script must stop on rate limits and never expand beyond the authorized range.

Trade-offs involve range size and politeness. A large sweep gives coverage but creates load. A targeted check on known addresses is quiet and fast. A tester starts with known addresses and expands only with permission.

> [!important]+ Claim rule
>
> A pointer record is a claim by the address operator. Verify it with a forward lookup before calling the name an asset.

---

## Guided lab exercise

The objective is to check reverse DNS for an owned address. Prerequisites are an address you control, a DNS query tool, and permission to change its pointer in a lab zone. Take a snapshot of the reverse zone before starting.

Follow these steps. First, query the pointer for the address. Second, if a name is returned, query its forward address record. Third, compare the two. Fourth, record the time to live and the reverse zone name servers. Fifth, change the lab pointer to a different name. Sixth, lower the time to live before the change so that a resolver refreshes quickly. Seventh, repeat the queries and describe the difference. Eighth, restore the original pointer.

Expected observations include an initial pointer, a matching forward answer, and a changed pointer after the edit. A resolver may return the old value for a while because of cache. That is normal. A tester queries the authoritative server for a fresh answer.

Interpretation stays narrow. State what the pointer claimed at each time. State whether the forward check matched. State the time to live. Do not claim ownership from a pointer alone.

Cleanup requires restoring the original pointer and time to live. Confirm the restored value with a fresh query. Delete temporary files after the evidence table is stored.

## Depth checkpoints

At the fundamentals level, the reader should be able to explain what a pointer record does. At the core theory level, the reader should be able to describe forward and reverse independence. At the internals level, the reader should be able to describe reverse name construction for both address families. At the practical level, the reader should be able to check a pointer and its forward consistency. At the advanced level, the reader should be able to run an authorized range sweep and interpret historical changes.

## Field reference

### What this note is for

reverse DNS supports one part of reconnaissance: map an owned address to a name through a pointer record. The tester applies it to owned addresses, in-scope ranges, and lab reverse zones. It does not replace authorization, verification, or judgement. It produces observations that enter the evidence store with a source and a date. An observation is a record of what a source returned. A claim is an interpretation of that record. Keep the two apart.

### Sources and dependencies

The useful sources are reverse zones, forward DNS, and address registration data. Each source has an operator and a policy. Record the operator beside an observation. Where a source requires an account, use an assessment account and keep keys out of the evidence store. Where a source is derived, label it as derived. A derived source repeats data published elsewhere. It is useful for breadth but weak for confirmation. A source that requires a key should be enabled only when the engagement needs it. Record which sources were enabled during a run.

### Standard procedure

The procedure has six steps. First, confirm the address is in scope. Second, query the pointer record. Third, resolve the returned name forward. Fourth, compare the two values. Fifth, record the time to live and the reverse zone authority. Sixth, repeat for a small owned range if authorized. Keep raw responses. Write a claim after the observation, not before it. If a step fails, record the failure and continue with another source. Do not turn a failed step into a negative claim. A negative claim needs a successful query that returned an empty or negative answer. An error is not an empty answer.

### Reading the output

An observation has several layers. The first layer is the raw response, which is stored unchanged. The second layer is the parsed field, such as an address, a pointer name, a forward answer, and a consistency status. The third layer is the claim, which states what the field supports. The fourth layer is the confidence level. A tester who skips a layer loses the ability to review the claim later. A claim must fit the evidence. A name in a log is an issuance claim. A name in DNS is a resolution claim. They are not the same claim. A value in a header is a claim made by a server. A value in a signed certificate is a stronger claim. State which kind supports the sentence.

### Error handling

Errors fall into groups. a missing pointer is normal, a stale pointer conflicts with forward DNS, a cached answer hides a change, and a sweep of a third-party range is out of scope. A rate limit response means the source asked for a slower pace. Stop the run. A timeout means no response arrived in time. Repeat once through a different resolver or endpoint and record both attempts. A refusal means the server declined the request. Record it. A parse error means the format changed. Keep the raw response and adjust the parser. None of these errors proves that a target asset is absent. A tester writes a limitation, not a negative finding.

### Limits

Every method has limits. sparse IPv6 reverse coverage, provider defaults, and stale records. State the limit in the working note. A statement that sounds complete but is not is worse than a statement with a clear gap. A reader of the report should be able to see where the evidence ends. A limited observation is still useful. It becomes one piece of a larger picture when another source confirms it.

### Defensive application

The same method helps a defender. configure and align pointers for public services and monitor reverse zone changes. A defensive team can repeat the observation on its own assets and compare the result with the official inventory. Differences reveal shadow assets and stale records. A tester can recommend that repetition as a remediation item. The recommendation stays general. It does not depend on an unauthorised action. The defender sees the same public data an adversary sees and can act on it first.

### Self-check

A reader should be able to answer five questions. What question does reverse DNS answer? Which sources supply the evidence? Which step in the procedure produces the raw response? Which error would stop the run? Which limit must be stated in the report? A reader who can answer these is ready to use the method in an authorised lab. A reader who cannot should return to the fundamentals section before continuing.

### Cross reference

See [[DNS-Records-Security-Relevance]] and [[DNS-Reconnaissance]].

## Error walkthrough

An error is a result that needs interpretation. A tester never converts an error into a negative claim. The following four cases are common. Each one has a cause, a response, and a limit that must be recorded.

### Case 1: a missing pointer is normal

The observed event is a missing pointer is normal. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an input that does not match the source naming rules. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is pause the run, correct the input, and repeat once. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the source did not answer, so absence is not established. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 2: a stale pointer conflicts with forward DNS

The observed event is a stale pointer conflicts with forward DNS. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a source that enforces a request budget. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is stop the run and wait for the stated reset window. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the observation describes one resolver view at one time. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 3: a cached answer hides a change

The observed event is a cached answer hides a change. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is an infrastructure setting that changes the observed value. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is record both the original and the repeated observation. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the result may be historical and needs verification. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

### Case 4: a sweep of a third-party range is out of scope

The observed event is a sweep of a third-party range is out of scope. This happens in an authorised lab when the input, the network path, or the source policy does not match the request. The tester first records the exact response text. The response text is raw evidence. It stays in the evidence store even when the case is resolved.

The likely cause is a configuration that was copied from a different context. A tester checks the simplest explanation first. The input string is compared with the scope document. The configured resolver or endpoint is confirmed. The account and any key are verified without sharing them. A tester does not increase the request rate while investigating. A slower pace gives cleaner evidence and respects the source.

The response is refer the item to the client when it falls outside scope. If a second attempt succeeds, the tester records both attempts. If it fails again, the tester writes a limitation. A limitation states which source could not be queried and when. A limitation is not a finding. It tells the reader where the evidence ends.

The limit to state is the item is a lead and is not added to the asset inventory. A reader of the report should see that limit beside any claim that depends on this source. A claim with a clear limit is more useful than a claim that sounds complete. The tester continues with another independent source where one is available. Two partial sources often give a better picture than one forced result.

These cases share one habit. Record the error before you interpret it. A tester who records the raw response can revisit the decision later. A tester who discards the response loses the ability to explain the gap. This habit is part of the discipline described in [[Reconnaissance-Documentation]].

## Common mistakes

- Treating a pointer as proof of ownership.
- Ignoring IPv6 reverse records.
- Sweeping a third-party range.
- Forgetting cache effects after a change.
- Reporting an absent pointer as a weakness by itself.

## Defensive perspective

Configure pointers for public services and keep them aligned with forward records. Prioritise mail addresses. Monitor reverse zone changes. Remove stale pointers when hosts retire. These steps improve mail reliability and reduce confusion during incident response.

## References

- [RFC 1035: Domain names, implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor. November 1987. Accessed 2026-11-26.
- [RFC 3596: DNS Extensions to Support IP Version 6](https://www.rfc-editor.org/rfc/rfc3596) — RFC Editor. October 2003. Accessed 2026-11-26.
- [RFC 2317: Classless IN-ADDR.ARPA delegation](https://www.rfc-editor.org/rfc/rfc2317) — RFC Editor. March 1998. Accessed 2026-11-26.
- [RFC 7208: Sender Policy Framework (SPF)](https://www.rfc-editor.org/rfc/rfc7208) — RFC Editor. April 2014. Accessed 2026-11-26.
- [BIND 9 Administrator Reference Manual, dig documentation](https://downloads.isc.org/isc/bind9/cur/9.20/doc/arm/html/tools.html) — Internet Systems Consortium. Current stable branch. Accessed 2026-11-26.
