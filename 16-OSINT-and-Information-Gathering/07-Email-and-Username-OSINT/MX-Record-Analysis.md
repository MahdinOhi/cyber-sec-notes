---
title: MX Record Analysis
aliases:
  - Mail Exchange Records
  - Email Routing Records
tags:
  - osint
  - email
  - dns
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# MX Record Analysis

> [!info]+ Key idea
>
> An MX record tells a sending mail server where to deliver mail for a domain. MX analysis reveals mail infrastructure and provider relationships. It does not reveal whether a specific mailbox exists or who reads it.

When a sender hands a message to a mail server, the server must find the recipient's mail system. The Domain Name System provides that answer through a mail exchanger record. The record is short. Its meaning is precise. Learning to read it correctly prevents many wrong conclusions in email OSINT.

This note uses reserved documentation domains and owned lab domains. It does not test real mailboxes and does not send mail to private recipients.

## Fundamentals

### The purpose of an MX record

MX stands for mail exchanger. RFC 1035 defines the record type. RFC 5321 explains how SMTP uses it. A domain publishes one or more MX records in its DNS zone. Each record contains a preference value and a hostname. The hostname is the name of a server that accepts mail for the domain.

The sending server performs a DNS lookup for the recipient domain. It receives a list of hosts with preference values. It sorts the list from lowest preference to highest. It tries the lowest value first. A lower preference number means higher priority. This often confuses students because a larger number sounds more important. In MX records, smaller wins.

If several records share the same preference, the sender may choose among them. SMTP clients typically try them in a randomised or implementation-specific order. This provides load distribution and redundancy. If the lowest preference host is unreachable, the sender tries the next one.

### A simple example

A lab domain might publish the following conceptual records.

```text
example.test.   3600  IN  MX  10  mail1.example.test.
example.test.   3600  IN  MX  20  mail2.example.test.
```

The first field is the owner name. The number `3600` is the time to live in seconds. `IN` means Internet class. `MX` is the record type. `10` and `20` are preferences. The final field is the exchange hostname. A trailing dot means the name is fully qualified.

A sender tries `mail1.example.test` first. If that host refuses the connection, the sender tries `mail2.example.test`. Each exchange hostname must resolve to an address record. A missing address record makes that MX entry unusable.

### Why MX matters in OSINT

An MX record is a public infrastructure fact. It reveals which provider handles incoming mail. It can show that an organisation uses a large cloud mail service. It can show that a domain does not accept mail at all. It can reveal a legacy server that was forgotten during a migration.

These facts help scope an investigation. If a domain uses a shared provider, the provider's infrastructure is not unique to the target. If a domain runs its own mail server, the server may be part of the organisation's own network. That distinction affects what a finding means. It never proves who controls a mailbox.

> [!warning]+ MX records describe routing, not people
>
> A valid MX record means a domain has a mail delivery path. It does not mean a named person has an account. Do not use MX data to claim that an individual owns a mailbox.

```mermaid
flowchart TD
  A["Sender has recipient domain"] --> B["Query DNS for MX"]
  B --> C{"MX records found"}
  C -->|Yes| D["Sort by preference"]
  C -->|No| E["Fall back to A record"]
  D --> F["Connect to exchange host"]
  E --> F
  F --> G["SMTP dialogue and delivery"]
```

The diagram shows the branch that students often miss. When no MX record exists, RFC 5321 permits a fallback to the address record of the domain. This is called an implicit MX. A missing MX answer is therefore not always a dead end.

## Technical Internals

### The preference algorithm in detail

The preference value is an unsigned 16-bit integer. Valid values run from 0 to 65535. Lower values are tried first. RFC 5321 requires the client to try exchanges in preference order. When preferences tie, the client may use any order.

A preference of zero is not special in general MX records. It becomes special in the null MX case. A null MX record is written with preference zero and a single dot as the exchange name. RFC 7505 defines this form. A single dot is the DNS root and is not a usable mail host. The record therefore says that the domain accepts no mail. A sender that understands null MX will not try to deliver.

Null MX is useful for domains that exist only for web hosting or for names that must never receive messages. It prevents wasted delivery attempts. It also prevents a domain from appearing to accept mail when it does not.

### Implicit MX and address fallback

Before MX records existed, mail was delivered to the address record of the domain. RFC 5321 preserves that behaviour. If a domain has no MX record, the sender looks for an A or AAAA record at the domain name and treats it as the mail host. This is the implicit MX rule.

The fallback creates a verification trap. A domain with a website and no MX record may stillreceive mail through its web host. A student who concludes that mail is impossible would be wrong. The correct statement is that no explicit MX record was found and that implicit fallback may apply.

### DNS answer structure and caching

A DNS response contains a header, a question, an answer, an authority section, and an additional section. The answer section carries the MX records. The additional section may carry address records for the exchange hosts. A resolver may supply those addresses to save a second lookup. This is called glue or additional data.

Time to live controls caching. A resolver may keep the answer for the stated number of seconds. During that window, a change at the authoritative server is not visible to that resolver. Two investigators using different resolvers can therefore see different answers. Record the resolver and the capture time when precision matters.

DNSSEC can sign DNS answers. A validating resolver can confirm that the MX answer came from the authoritative zone and was not altered in transit. Validation proves integrity of the DNS answer. It does not prove that the mail host is trustworthy.

### CNAMEs and MX at the wrong name

DNS rules discourage placing an MX record at a name that is itself an alias. A CNAME at the owner name can cause unexpected behaviour. Some resolvers follow the alias. Others return a partial answer. The reliable design is to place MX records at a canonical name.

For OSINT, this means you should check the exact name in the address. If you find a CNAME, record it and query the target separately. A record at the parent domain does not automatically apply to a subdomain. Each name must be examined on its own.

### The SMTP connection that follows

The MX lookup is only the first step. The sending server opens a TCP connection to the exchange host on port 25. The server identifies itself with an EHLO command. It states the sender and recipient using MAIL FROM and RCPT TO commands. Only after those steps does it send the message data.

Authentication checks happen during this dialogue and after delivery. SPF checks the envelope sender domain. DKIM checks a signature in the message. DMARC checks alignment between domains and applies a policy. The MX record itself carries no authentication information.

This sequence explains why MX analysis has limits. The record tells you where to knock. It does not tell you who lives inside.

## Verification and Analysis

### What an MX answer proves

An MX answer proves that a domain publishes a mail routing instruction at the time of the query. That is all. From there, you can make careful inferences.

- The exchange hostname may identify a mail provider. A hostname that belongs to a large provider means the domain outsources mail.
- The number of records may suggest redundancy. Two or more records at different preferences suggest a primary and backup path.
- A null MX record states that the domain does not accept mail.
- An unexpected hostname may show a legacy system or a migration in progress.

Each inference is an assessment. Mark it as such in the notebook. Do not write it as an observed fact.

### False positives and shared infrastructure

Shared providers create the most common false positive. Thousands of unrelated domains may point to the same exchange hostname. A finding about that hostname says nothing unique about one domain. Always scope the claim to the domain you queried.

Hostnames can be misleading. A provider may use neutral names that reveal nothing. An organisation may use a vanity hostname that points to a shared provider. The hostname alone cannot distinguish dedicated from shared hosting. You would need additional evidence such as certificate data or network ownership.

### Historical and time-based issues

MX records change. An organisation may migrate mail providers. The old record may persist during a transition. A cached answer may show the old value after the authoritative zone changed. An archived DNS dataset may show a configuration from a previous year.

When a finding depends on a specific MX value, record the query time and the resolver. If the question is historical, use a passive DNS source and cite its capture window. Do not present a historical answer as current.

### Security interpretation

Mail routing has security implications. A domain without authentication records is easier to spoof. A domain with a weak backup host may route mail through a system with poor controls. A legacy exchange may be unpatched. These are leads for an authorised self-audit. They are not proof of a vulnerability.

Do not attempt to connect to a third-party mail server to test behaviour unless you own it or have written permission. A passive MX lookup is low impact. Active SMTP probing can be logged as reconnaissance. Keep lab work on a domain you control.

### Confidence and alternative explanations

Assign confidence to the narrow claim. High confidence applies to the exact MX answer from an authoritative source. Medium confidence applies to a provider inference from the hostname. Low confidence applies to a guess about why the configuration exists.

List alternative explanations. A strange hostname may be a migration, a test record, a third-party service, or a typo. A missing record may be deliberate, misconfigured, or hidden behind implicit fallback. Recording alternatives keeps the analysis honest.

## Practical Implementation

### Objective

Query and interpret MX records for reserved documentation domains and for a lab domain you own. All queries are passive DNS lookups. No mail is sent.

### Dependencies and installation

On Linux and macOS, `dig` is part of the BIND utilities. On Windows, `Resolve-DnsName` is built in. For Python, install `dnspython` in a virtual environment.

```bash
python3 -m pip install dnspython
```

The command installs a DNS library. The library performs queries but does not bypass resolver caching. It respects the configured network path.

### Querying MX records with dig

```bash
dig +short example.com MX
dig example.com MX +noall +answer
```

The first command prints only the answer values. The second prints the answer section with owner name, TTL, class, type, preference, and exchange. The `+noall` flag removes default sections. `+answer` keeps the answer section. The expected result for a reserved documentation domain may be empty. That is a valid observation and the example is labelled NOT_TESTED.

### Querying with PowerShell

```powershell
Resolve-DnsName -Name example.com -Type MX |
  Select-Object Name, Type, Preference, NameExchange, TTL
```

The cmdlet asks the configured resolver for MX records. `Select-Object` keeps the useful fields. Field names can differ across Windows versions. If `NameExchange` is absent, inspect the full output with `Format-List`. Run this in a lab and avoid bulk queries against third parties.

### Parsing records with Python

```python
import dns.resolver

def list_mx(domain):
    """Return preference and exchange for an owned or reserved domain."""
    try:
        answers = dns.resolver.resolve(domain, "MX")
    except dns.resolver.NoAnswer:
        return []
    except dns.resolver.NXDOMAIN:
        return []
    return sorted((r.preference, str(r.exchange)) for r in answers)

for host in ["example.test", "example.com"]:
    for pref, exchange in list_mx(host):
        print(f"{host} preference={pref} exchange={exchange}")
```

The code calls `resolve` with record type MX. It catches two common errors. `NoAnswer` means the name exists but has no MX record. `NXDOMAIN` means the name does not exist. The results are sorted by preference. The print statement describes the intended output. Because no query was executed here, all output is illustrative and the code is labelled NOT_TESTED.

### Interpreting a null MX

A lab zone can publish a record with preference zero and exchange dot. The expected conceptual answer is shown below.

```text
example.test. 300 IN MX 0 .
```

The dot is the root label. The answer means that the domain accepts no mail. A student should not try to connect to a host named dot. The correct interpretation is a deliberate no-service statement under RFC 7505.

### Error handling and limits

Common problems include a local resolver that returns NXDOMAIN for reserved domains, a firewall that blocks outbound DNS, and a library that is not installed. Each problem has a different fix. Check the resolver with a known domain first. Check the library import. Record the error text in the lab notebook.

The code does not verify that the exchange host is reachable. It does not check TLS, authentication, or mailbox existence. Those are separate questions. Do not extend the script to probe mailboxes on domains you do not own.

## Advanced Considerations

### Automation limits

Bulk MX collection is easy to script. Bulk interpretation is hard. Providers change hostnames. Records are cached. Some zones return large answer sets. Add rate limiting and a cache to any collector. Respect the acceptable use policy of the resolver you use. Do not use a public DNS service as a high-volume scanning tool.

A collector should store the raw answer, the resolver address, and the timestamp. It should also store a hash of the answer for change detection. When a record changes, the hash changes and the analyst can review the event. This is a low-cost way to monitor a domain you own.

### Defensive self-audit

An organisation can use MX analysis to check its own configuration. The audit asks simple questions. Does the domain publish the expected records? Are the preferences correct? Is there a null MX where no mail should arrive? Do the exchange hostnames resolve? Are authentication records consistent with the mail provider?

Run the audit against your own zone. Compare the live answer with the intended configuration. A mismatch may indicate a stale record after a provider migration. Record the finding and correct it through the normal change process.

### Operational security

DNS queries reveal interest. A query for a sensitive domain can be logged by the resolver and by the authoritative server. Use a research resolver that you trust. Keep the research browser profile separate from personal accounts. Do not use a personal email address when registering for any tool used in a lab.

### Privacy and ethics

Passive MX lookup is low impact. It does not collect private information about a person. It becomes sensitive when combined with personal identifiers and used to target someone. Keep the analysis at the domain level. Do not publish a list that links private individuals to their mail providers.

### Connecting to the rest of the module

MX analysis identifies the routing layer. [[SPF]] and [[DKIM]] describe sender authorisation and message signatures. [[DMARC]] ties them together with a policy. [[Domain-Identification-Email]] explains how to find the domain from an address. [[Email-Verification-Limits]] explains why none of these records proves mailbox ownership. Cross-domain DNS background is in `04-Domain-and-Website-OSINT/` and `01-Networking-Fundamentals/`.

### Comparing two lab configurations

A useful exercise compares two synthetic zones.Zone A publishes a single MX record with preference ten that points to a dedicated host. Zone B publishes a null MX record. An investigator who reads only the count of records might say that both zones have mail configured. That statement is wrong for Zone B. The single dot exchange is a deliberate no-service marker. The correct reading requires understanding the value, not counting entries.

A third synthetic zone publishes two records at the same preference. That pattern suggests load distribution or redundancy. It does not tell you whether both hosts are healthy. A DNS answer cannot reveal host state. A student should resist the temptation to infer uptime from a record.

### Misconceptions worth correcting early

The first misconception is that a lower preference number is worse. In MX records, the lowest value is the first choice. The second misconception is that MX records encrypt mail. They do nothing of the kind. Transport encryption depends on server behaviour and STARTTLS support. The third misconception is that an MX hostname identifies the organisation that owns the domain. Shared providers make that false.

The fourth misconception is that MX records appear in the message header. They do not. MX records are in DNS. A message header may show the path a message took, but that path is written by the servers that handled it. Header lines can be forged. DNS answers from an authoritative zone are a different kind of evidence. Keep the two sources separate in the notebook.

## References

- [RFC 1035 — Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. 1987. Accessed 2026-11-27.
- [RFC 5321 — Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF. 2008. Accessed 2026-11-27.
- [RFC 7505 — A "Null MX" No Service Resource Record](https://www.rfc-editor.org/rfc/rfc7505) — IETF. 2015. Accessed 2026-11-27.
- [RFC 7208 — Sender Policy Framework](https://www.rfc-editor.org/rfc/rfc7208) — IETF. 2014. Accessed 2026-11-27.
- [RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance](https://www.rfc-editor.org/rfc/rfc7489) — IETF. 2015. Accessed 2026-11-27.
- [dnspython documentation](https://www.dnspython.org/docs/2.7.0/) — dnspython project. 2026. Accessed 2026-11-27.
- [BIND 9 ARM — dig](https://www.isc.org/bind-9-11-arm/) — Internet Systems Consortium. 2026. Accessed 2026-11-27.
