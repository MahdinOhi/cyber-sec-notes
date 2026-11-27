---
title: MX Records
aliases:
  - MX Record
  - Mail Exchange Record
tags:
  - osint
  - dns
  - email
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# MX Records

> [!info]+ Key idea
>
> An MX record names a mail server for a domain and gives it a preference value. Mail records reveal the email provider and its routing order, but they say nothing about the people who use the domain.

This note explains mail exchange (MX) records, how simple mail transfer protocol (SMTP) uses them, and how to interpret them in an investigation. Examples use reserved domains and illustrative host names.

## Fundamentals

### Definition

An MX record is a resource record in the Domain Name System that identifies a mail server for a domain. MX stands for mail exchange. The record was defined in Request for Comments (RFC) 1035 and refined by RFC 974. A modern description of mail delivery appears in RFC 5321.

Each MX record has two parts. The preference is a number from 0 to 65535. Lower numbers are tried first. The exchange is the host name of a mail server. A domain may have several MX records. A sender tries them in preference order until one accepts the message.

A preference value alone does not mean "better" in a quality sense. It expresses the order the domain owner wants. Two records with the same preference allow the sender to choose. This is a simple form of load distribution.

### Why MX records matter in OSINT

An MX record often reveals the email provider. A name that points to a large mail service tells an investigator where mail is handled. That fact can be compared with the domain's text records, which may carry sender policy. Together they describe the email setup.

Mail records also help answer narrow questions. Does the domain accept email at all? Is a legacy mail host still listed? Did the provider change recently? A domain with no MX record may still receive mail, because SMTP falls back to the address record of the domain. This fallback is an important exception. The absence of an MX record is not proof that email is unavailable.

> [!note]+ Terminology
>
> A mail transfer agent (MTA) is a server that sends or receives email. The host name in an MX record must resolve to an address record. A host name without an address is a broken record.

### The null MX record

RFC 7505 defines a special value called a null MX. It is written as a preference of `0` and a single dot as the exchange. The dot means "no mail service here". A domain with a null MX explicitly says it does not accept email. This is cleaner than omitting the record, because the absence of an MX record triggers the fallback described above. An investigator should recognise the null MX and report it as an explicit statement.

### Core terms

| Term | Plain meaning |
|---|---|
| MX | Mail exchange. A DNS record that names a mail server. |
| Preference | A number that sets the order in which servers are tried. |
| Exchange | The host name of the mail server. |
| MTA | Mail transfer agent. A server that moves messages. |
| SMTP | Simple Mail Transfer Protocol. The protocol used to send email. |
| Null MX | A record that states the domain accepts no mail. |
| Fallback | Using the domain's address record when no MX record exists. |

## Technical Internals

### How SMTP uses MX records

When a sender wants to deliver a message, it extracts the domain part of the recipient address. It queries DNS for MX records of that domain. It sorts the answers by preference, lowest first. It then opens a connection to the first mail server and attempts delivery. If that server is unreachable or refuses the message, the sender tries the next one.

```mermaid
flowchart TD
  A["Sender reads recipient domain"] --> B["Query MX records"]
  B --> C["Sort by preference"]
  C --> D["Connect to lowest preference host"]
  D --> E{"Accepted"}
  E -->|Yes| F["Message delivered"]
  E -->|No| G["Try next preference"]
  G --> D
  B --> H["No MX record"]
  H --> I["Fall back to A or AAAA record"]
```

The diagram shows the decision path. A key detail is the fallback at the end. If no MX record exists, the sender treats the domain name itself as the mail host. This is why a domain can receive mail without an MX record. It also means a stale or deleted MX record may not stop delivery.

### Zone file syntax

An MX line in a zone file contains the owner name, TTL, class, type, preference, and exchange host name. For example, `example.com. 3600 IN MX 10 mail.example.com.`. The preference comes before the host name. The host name should end with a dot, which makes it absolute. A trailing dot prevents the zone name from being appended twice.

The exchange must be a host name, not an address. That host name needs an A or AAAA record. A common configuration error is an MX host that has no address record. Sender systems cannot connect to it. The record is syntactically valid but operationally useless. An investigator can detect this by querying both types.

### Multiple records and ordering

Several MX records with different preferences create a primary and backup arrangement. The lowest value is tried first. Higher values act as fallbacks. Several records with the same value spread work across servers. The order in a DNS answer is not meaningful for equal preferences. An investigator should sort by preference rather than trusting display order.

A legacy host that remains in the list can reveal a migration. If the lowest preference points to a new provider and a high preference points to an old provider, the domain likely moved mail service. That is an assessment. Confirm it with policy text and with historical DNS before reporting it.

### Mail policy records

MX records work beside text (TXT) records. Sender Policy Framework (SPF) uses a TXT record to say which hosts may send mail for a domain. DomainKeys Identified Mail (DKIM) publishes public keys in DNS. Domain-based Message Authentication, Reporting and Conformance (DMARC) publishes a policy for handling failures. These are covered in Module 7. In this module, the relevant idea is that MX and policy records should agree. An MX that names one provider while SPF names another can be legitimate, but it is worth checking.

### DNSSEC and mail records

If the zone is signed, the MX answer can be validated with DNSSEC. Validation proves the record came from the zone operator. It does not prove the mail server is trustworthy. Automated mail systems use transport security and authentication policies for that. Keep the two ideas separate in reporting.

## Verification and Analysis

### Confirm the exchange host

Query the MX record, then query the address of each exchange host. If an exchange host has no address record, record that as an observed fact. Do not claim the domain cannot receive email, because the fallback and other MX records may still work. The weaker claim is accurate and useful.

Check the preference values. A single record with preference `10` is a normal simple setup. A record with preference `0` and exchange `.` is the explicit null MX. Several records with a spread of values suggest a primary and backup arrangement. Each of these is an observation about configuration.

### Identify the provider cautiously

An exchange host name often contains the provider's name. A domain that uses a large cloud mail service will show that service's host name. This is strong evidence about which service handles incoming mail. It is not evidence about who reads the mail. Do not describe a provider as the owner of the domain.

Compare MX with policy text and with registration data. Agreement across sources raises confidence. A conflict is a lead. A provider change can leave old records in place for weeks. Record timestamps so a reader can see which value was current.

### Common false leads

- A missing MX record does not mean missing email, because of the address fallback.
- A null MX means no mail service, which is different from a missing record.
- A high preference host may be a backup that never receives traffic.
- A shared mail provider host name does not identify the customer.
- A cached MX answer may show the old provider after a change.

> [!warning]+ Boundary
>
> Do not attempt to connect to mail servers or test delivery on third-party domains. Never enumerate mailboxes or try to verify whether a person has an account. Use MX records only as passive configuration data for owned or authorised domains. Module 7 covers ethical email research in detail.

## Practical Implementation

### Query with dig

The basic command asks for MX records.

```bash
dig +short MX example.com
```

Expected output is one or more lines with a preference number followed by a host name. An empty result means no MX answer was returned. It does not prove the domain lacks email service. Remove `+short` to see TTL and status, and query the authoritative server when current data matters.

```bash
dig @ns1.example.com example.com MX +norecurse
```

This form queries a chosen authoritative server without recursion. Use it only for a domain you own or are authorised to study. Expected output shows the MX records from the zone with their TTL. A refused response means the server is not authoritative for that name.

### Resolve the exchange host

```bash
dig +short A mail.example.com
dig +short AAAA mail.example.com
```

These commands check whether the exchange host has address records. At least one address is normally required for delivery. An empty result for both types is a lead worth recording. It may be a temporary condition or a configuration error.

### Python with dnspython

Install `dnspython` in a virtual environment with `python -m pip install dnspython`. The script sorts MX records by preference and prints them.

```python
import dns.resolver

answer = dns.resolver.resolve("example.com", "MX")
records = sorted((r.preference, str(r.exchange)) for r in answer)
for preference, exchange in records:
    print(preference, exchange)
```

The `resolve` call requests MX records. Each answer object has a `preference` and an `exchange`. `sorted` orders them from lowest to highest preference. `str` converts the exchange host name to text. Expected output is one line per record. A `NoAnswer` exception means no MX record exists. Code in this note is `NOT_TESTED`; treat the described output as illustrative.

### Read policy text

```bash
dig +short TXT example.com
```

This command shows text records, which may include SPF policy. Expected output is one or more quoted strings. Compare them with the MX host names. Agreement is corroboration. A conflict should be recorded with both values and timestamps.

## Advanced Topics

### Mail flow and privacy

Mail can pass through several servers before delivery. Each hop may add headers. Those headers are outside the scope of DNS. An OSINT investigator who wants to understand mail routing from the outside sees only the published records. Do not infer internal mail architecture from an MX list. Outbound routing, filtering, and mailbox hosting can all differ from the published incoming path.

### Provider migrations

During a migration, an operator may add the new provider at a low preference and keep the old one at a high preference. After the change is stable, the old record is removed. A timeline of MX answers can show this sequence. Passive DNS is the usual source. The timeline supports an assessment about migration, not proof of a contract or a business decision.

### Enterprise self-audit

An organisation can check its MX records against an approved provider list. Check for unknown hosts, missing fallback records, and stale high-preference entries. Compare the published set with the internal mail configuration. Keep the results internal because they reveal infrastructure choices. This is an authorised and passive use of the same commands.

### Safe automation

MX lookups are light. A script can query a modest list of owned domains with delays. Store the raw answer, the time, and the resolver. Do not loop over large lists of third-party domains. Do not use mail records to build contact lists. That crosses the boundary into private information collection.

### Investigator OPSEC

DNS queries reveal the researcher's address to the resolver. Use a dedicated research profile. Keep it separate from personal accounts and browsing. If the research is sensitive, choose a resolver that supports encrypted queries. More guidance is in `10-Reporting-and-Operational-Security/`.

## Historical Background and Edge Cases

Early email systems relied on a single host table. Addresses were written as paths through machines rather than as domain names. The growth of the internet made that approach unworkable. RFC 974 defined how mail should be routed through the domain system. RFC 1035 added the MX record type that is still used today. The design separated the recipient domain from the machine that receives messages. That separation is why a domain can change mail providers without changing its name.

A preference of zero has a special role. In the original design, zero could be used for the best host. Today a preference of zero with a dot as the exchange is the null MX defined by RFC 7505. An investigator should read the pair together rather than treating the number alone as meaningful. A preference of zero with a normal host name still means the first choice. The dot changes the meaning completely.

Another edge case involves equal preferences. When several records share a preference, a sender may choose any of them. DNS answers often rotate the order of equal records. A tool that reports the first line as primary will sometimes be wrong. Sort by preference and treat equal values as a set.

Domains that use no MX record rely on the address fallback. This is a legal configuration. A single mail host can then be reached at the domain name itself. An investigator who reports "no mail configuration" for such a domain has missed the fallback. The correct observation is that no MX record was returned.

## Additional Practical Notes

The `host` command is a compact alternative. `host -t MX example.com` prints the preference and host name for each record. `nslookup -type=MX example.com` gives a similar result on Windows. Both are quick checks. Use `dig` for evidence because it shows TTL, status, and the answering server.

When saving evidence, keep the raw output rather than a cleaned summary. A raw answer shows the exact preference values and the order in which the server returned them. A later reviewer can then decide how to sort. A summary that only lists host names loses information. Store the query command, the time, the resolver address, and the output together.

Be careful with internationalised domain names. DNS stores them in a special encoded form. A mail address displayed with non-Latin characters may not match the text in a DNS answer. Convert both to the same form before comparing. Most modern tools handle this automatically, but a manual copy into a report can break the name.

## Worked Investigation Scenario

### Question and scope

The reader owns a domain and asks whether its published mail setup matches the intended configuration. The scope allows passive DNS lookups only. No connection to a mail server is made.

### Collection

The investigator queries MX, TXT, and address records for the exchange host. Each answer is saved with a timestamp and the resolver name. The answers show one MX record with preference ten, one text record containing a sender policy, and an address record for the exchange host. All three are recorded as observed facts.

### Analysis

The exchange host name matches the expected provider. The sender policy names the same provider. The address record resolves to a prefix allocated to that provider. These three independent points agree, so the finding that incoming mail is directed to the expected provider has high confidence. The finding does not say who operates the mailboxes or whether messages are delivered successfully.

### Limitations recorded

No delivery test was performed. No mail headers were examined. Historical data was not consulted, so the duration of the configuration is unknown. The report states these limits next to the finding. A second investigator can repeat the lookup and compare results.

## Limitations and Common Mistakes

- A missing MX record does not prove missing email service.
- A null MX is an explicit statement of no service.
- Preference values show order, not quality.
- Exchange host names may belong to a shared provider.
- Cached answers can hide a recent provider change.
- A valid MX record can point to a host with no address.
- DNS proves publication, not successful delivery.

An MX answer is a routing instruction published by the zone operator. Record the instruction exactly, then decide what it supports. Combine it with text policy records and address records before assessing the mail setup. The next notes explain those supporting record types. A preference value is part of that instruction. It is not a rating of the provider and must never be reported as one. Record it exactly as the server returned it.

## Related Notes

- [[DNS-Records-Overview]] explains where MX fits among other record types.
- [[TXT-Records]] covers the policy records used with mail.
- [[A-Records]] and [[AAAA-Records]] resolve the exchange host name.
- [[Historical-DNS]] can show a provider change over time.
- [[DNS-Record-Analysis-Lab]] queries mail records in a lab.

## References

- [RFC 1035 — Domain names: implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, 1987. Accessed 2026-11-27.
- [RFC 974 — Mail routing and the domain system](https://www.rfc-editor.org/rfc/rfc974) — IETF, 1986. Accessed 2026-11-27.
- [RFC 5321 — Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF, 2008. Accessed 2026-11-27.
- [RFC 7505 — A null MX no service resource record](https://www.rfc-editor.org/rfc/rfc7505) — IETF, 2015. Accessed 2026-11-27.
- [RFC 8499 — DNS terminology](https://www.rfc-editor.org/rfc/rfc8499) — IETF, 2019. Accessed 2026-11-27.
- [IANA DNS parameters](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml) — IANA. Accessed 2026-11-27.
