---
title: Sender Policy Framework (SPF)
aliases:
  - SPF
  - Sender Policy Framework
tags:
  - osint
  - email
  - authentication
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Sender Policy Framework (SPF)

> [!info]+ Key idea
>
> SPF is a DNS-published policy that lists which servers may send mail for a domain. It helps a receiver check the envelope sender domain. It does not prove who wrote a message and it does not verify a mailbox.

SPF stands for Sender Policy Framework. It is defined in RFC 7208. The idea is simple. A domain owner publishes a text record in DNS. The record names the hosts and address ranges that are allowed to send mail using that domain in the envelope sender. A receiving server reads the record and compares it with the connecting server's IP address. The result is one of several outcomes, such as pass or fail.

SPF is one of three common email authentication methods. The others are [[DKIM]] and [[DMARC]]. Each solves a different part of the problem. SPF checks the sending server. DKIM checks a cryptographic signature. DMARC checks alignment and applies a policy.

## Fundamentals

### Why SPF exists

Early SMTP had no built-in way to verify that a server was allowed to send mail for a domain. The MAIL FROM address, also called the envelope sender or return path, could contain any domain. A sender could claim to be any organisation. This property made phishing easy.

SPF adds a public check. The domain owner declares authorised senders. A receiver can reject or flag unauthorised sources. SPF does not stop all forgery. It focuses on the envelope domain, which most users never see. The domain in the visible From header is a different field. DMARC addresses that difference.

### Where the record lives

An SPF record is stored as a DNS TXT record at the domain name. A TXT record may contain many strings. An SPF record begins with the version token `v=spf1`. Receivers scan TXT records at the name and select the one that starts with that token.

An early specification defined a dedicated SPF record type. RFC 7208 moved the design back to TXT records. You may see old documentation that mentions a numeric SPF record type. Treat that as historical. Use TXT records in current labs and audits.

### A minimal example

A lab domain might publish the following value.

```text
example.test. 3600 IN TXT "v=spf1 mx -all"
```

The record says that the hosts listed in the domain's MX records may send mail. The `-all` term says that everything else should fail. The spaces separate terms. There is only one SPF record per domain. Publishing two version tokens is an error.

Another example uses an explicit address range.

```text
lab.example.test. 3600 IN TXT "v=spf1 ip4:192.0.2.10 -all"
```

The address `192.0.2.10` is in a documentation range defined by RFC 5737. It is safe for examples. A real record would use the organisation's actual sending addresses.

### The result vocabulary

SPF evaluation produces a result. The common results are:

- Pass means the sender is authorised by the record.
- Fail means the sender is explicitly not authorised.
- Softfail means the sender is probably not authorised, but the domain owner is still testing.
- Neutral means the record makes no statement.
- None means no usable SPF record was found.
- Permerror means the record is malformed or ambiguous.
- Temperror means a temporary DNS problem prevented evaluation.

OSINT work usually reads the published record rather than the result of a live mail transaction. The record reveals policy. It does not reveal whether a specific message passed.

> [!note]+ SPF is about authorisation, not identity
>
> A pass result means a server is allowed to send for a domain. It does not prove that a person owns a mailbox or wrote a message. Keep the claim narrow.

```mermaid
flowchart TD
  A["Receiving server sees envelope domain"] --> B["Query DNS TXT records"]
  B --> C["Find record beginning with version token"]
  C --> D["Evaluate mechanisms in order"]
  D --> E["Apply the matching qualifier"]
  E --> F["Pass Fail Softfail or Neutral"]
```

The diagram shows the evaluation path. The last step produces a result for the envelope domain. It says nothing about the local part of the address.

## Technical Internals

### Record syntax

An SPF record starts with `v=spf1`. It then contains one or more terms separated by spaces. A term is a mechanism or a modifier. Mechanisms can have a qualifier prefix. Modifiers cannot.

Qualifiers are single characters.

- `+` means pass. This is the default when no qualifier is written.
- `-` means fail.
- `~` means softfail.
- `?` means neutral.

A mechanism with no explicit qualifier uses pass. The record `v=spf1 mx -all` therefore means that MX hosts pass and everything else fails.

### Mechanisms

The mechanisms defined in RFC 7208 include the following.

- `all` matches everything. It is usually the last mechanism.
- `ip4` matches an IPv4 address or range in CIDR notation.
- `ip6` matches an IPv6 address or range.
- `a` matches the address records of a domain. An optional prefix length can be used.
- `mx` matches the address records of the domain's MX hosts.
- `include` evaluates the SPF record of another domain.
- `exists` performs an address lookup at a constructed domain name. It is used for advanced configurations.

A record may name a specific domain after `a` or `mx`. For example, `a:mail.example.test` checks the address records of that host. A CIDR suffix can narrow the match, such as `ip4:192.0.2.0/24`.

### Modifiers

Modifiers provide extra instructions.

- `redirect` tells the receiver to use another domain's record instead of the current one. It is useful for organisations with many domains that share one sending policy.
- `exp` points to a domain that supplies an explanation string for a fail result.

Modifiers can appear only once. An `all` mechanism combined with `redirect` is an error because the redirect would never be reached.

### Evaluation order and the ten lookup limit

Mechanisms are evaluated from left to right. The first matching mechanism determines the result. The position of `all` matters. If `all` appears early, later mechanisms are ignored. A well-formed record places `all` at the end.

SPF limits DNS lookups to ten per evaluation. This rule prevents denial of service through long include chains. Each `include`, `a`, `mx`, `exists`, and `redirect` term can consume lookups. A `mx` mechanism may consume more than one lookup because it fetches MX records and then address records. Exceeding the limit produces a permerror. A receiver treats a permerror as a policy failure.

There is also a limit on void lookups. A void lookup is a DNS query that returns no answer. Too many void lookups also produce a permerror. This matters when a record references domains that no longer exist.

### Macro expansion

SPF supports macros in some mechanisms and modifiers. A macro is written with `%{...}` and expands to a value from the SMTP transaction. Examples include the sender domain, the connecting IP address, and the HELO name. Macros allow dynamic policies. They also increase complexity and can leak information through the explanation string. A student should read records with macros carefully. Do not assume that a literal address string is the complete policy.

### TXT record fragments

A DNS TXT record can contain several character strings. Some implementations concatenate them. An SPF record split across strings must be reassembled before parsing. A tool that reads only the first string will produce a wrong result. When analysing a record from a raw answer, check for multiple quoted strings.

### Relationship to DKIM and DMARC

SPF checks the envelope sender domain. DKIM signs parts of the message with a private key and publishes the public key in DNS. DMARC requires either SPF or DKIM to align with the visible From domain. Alignment means the domains match under a strict or relaxed rule.

A domain can pass SPF and still fail DMARC if the envelope domain does not align with the From domain. This happens with many third-party senders. It explains why a record can look correct and messages can still be rejected.

## Verification and Analysis

### Read the record, not the marketing

A public SPF record is an observed fact. The intent behind it is an assessment. A record with `-all` is stricter than one with `~all`. A record with `?all` makes no strong statement. A record that ends with `+all` authorises every server and provides no protection.

Students sometimes assume that the presence of SPF means a domain is secure. That is wrong. SPF is one control. It does not encrypt messages. It does not verify the visible From domain by itself. It does not stop a compromised authorised server.

### Common misconfigurations

Several errors appear frequently.

- Two SPF records at the same domain. This produces a permerror.
- More than ten DNS lookups. This produces a permerror.
- A missing `all` term. The record then leaves the default neutral result for unmatched senders.
- An `all` term placed before other mechanisms. Later terms never apply.
- An obsolete include for a provider no longer used. This wastes lookups and can cause failures.
- A record at a subdomain that conflicts with the parent policy.

Each error is detectable by reading the record. None proves that a mailbox exists or that a person controls it.

### Forwarding and shared senders

Email forwarding breaks SPF. When a mailbox forwards a message, the connecting server is the forwarder, not the original sender. The envelope domain may still be the original domain. SPF then fails because the forwarder is not authorised. Sender Rewriting Scheme, defined in RFC 6596, addresses this by rewriting the envelope sender. A student who sees an SPF failure should consider forwarding before assuming spoofing.

Shared senders create another complication. A marketing platform may send for many customers. The domain includes the platform in its SPF record. A pass result then says that the platform was authorised. It does not identify the human sender.

### Confidence and scope

Assign high confidence to the literal record text from an authoritative DNS answer. Assign medium confidence to a statement about which provider is authorised, based on the included domain name. Assign low confidence to a claim about intent, such as "the organisation is still testing SPF" from a softfail. Record alternative explanations for every low-confidence claim.

## Practical Implementation

### Objective

Read and interpret SPF records for reserved documentation domains and for a lab domain you control. Build a simple policy in a lab zone. No live mail is sent.

### Dependencies

Use `dig` on Linux or macOS, `Resolve-DnsName` on Windows, and optionally Python with `dnspython`.

```bash
python3 -m pip install dnspython
```

The command installs the DNS library in the current environment. Use a virtual environment for labs.

### Querying an SPF record

```bash
dig +short example.com TXT
```

The command returns all TXT records at the domain. Look for a string beginning with `v=spf1`. A reserved domain may return an empty answer. That result is valid. The example is labelled NOT_TESTED because no query was executed here.

```powershell
Resolve-DnsName -Name example.com -Type TXT |
  Where-Object { $_.Strings -match 'v=spf1' }
```

The PowerShell form filters the returned records to those containing the SPF version token. The `Strings` property may need adjustment across Windows versions. Inspect the full output if the filter returns nothing.

### Extracting and validating the record with Python

```python
import dns.resolver

def find_spf(domain):
    """Return SPF records for a reserved or owned domain."""
    found = []
    try:
        answers = dns.resolver.resolve(domain, "TXT")
    except (dns.resolver.NoAnswer, dns.resolver.NXDOMAIN):
        return found
    for answer in answers:
        text = "".join(part.decode() if isinstance(part, bytes) else part
                       for part in answer.strings)
        if text.startswith("v=spf1"):
            found.append(text)
    return found

for name in ["example.test", "example.com"]:
    records = find_spf(name)
    print(name, "SPF records found:", len(records))
    for record in records:
        print(" ", record)
```

The code joins TXT string fragments before testing the prefix. It counts records to detect duplicate SPF policies. The print output is illustrative. The code is labelled NOT_TESTED. Common errors include a missing library, a blocked DNS query, and a record that uses a non-standard prefix.

### Building a lab policy

For a lab zone you own, a safe starting policy is shown below.

```text
lab.example.test. 300 IN TXT "v=spf1 ip4:192.0.2.10 -all"
```

The policy authorises one documentation address and fails everything else. Change the address to a lab host only if you control it. Do not copy a real organisation's address range into a lab record. After publishing, verify the record with `dig` before sending any lab mail.

### Error handling

A permerror usually means duplicate records, too many lookups, or bad syntax. A temperror means DNS was temporarily unavailable. A neutral result means the record makes no statement. Record the exact error string rather than paraphrasing it. If a tool disagrees with `dig`, compare the resolver used by each tool.

## Advanced Considerations

### Designing a policy for an organisation

A careful deployment starts in monitoring mode. A domain publishes `~all`, collects DMARC aggregate reports, and discovers all legitimate senders. Only then does it move to `-all`. Moving too early blocks legitimate mail. The process is described in the DMARC note and in RFC 7489.

Every third-party sender should be inventoried. CRM systems, ticketing systems, and marketing tools often send using the organisation's domain. Each one needs an entry or an include. Forgotten senders are a common cause of failures after a strict policy is published.

### Automation limits

A script that parses SPF records from many domains must handle TXT fragmentation, include chains, and lookup counting. A naive count of terms is not enough because `mx` may consume multiple lookups. Use a maintained library for serious work. Respect DNS rate limits and cache results.

### Researcher privacy and OPSEC

SPF lookups are passive DNS queries. They leak interest to the resolver. Use a trusted resolver and a research profile. Do not combine SPF data with personal identifiers in a published report. Keep a lab domain for all experiments.

### Defensive value

Reading your own SPF record is a quick self-audit. It can reveal a stale include after a provider change. It can reveal duplicate records created by two administrators. It can reveal a permissive `+all` that offers no protection. Fix such issues through the domain's change process and verify the result after propagation.

### Connecting to the rest of the module

SPF works with [[DKIM]] and [[DMARC]]. [[MX-Record-Analysis]] covers the receiving side of mail routing. [[Domain-Identification-Email]] explains how to locate the domain. [[Email-Verification-Limits]] explains why an SPF pass is not mailbox verification. [[Email-Auth-Records-Lab]] provides a guided lab. Cross-domain DNS background is in `04-Domain-and-Website-OSINT/`.

### Reading a record term by term

A worked example builds confidence. Consider the synthetic record `v=spf1 a mx ip4:192.0.2.10 include:spf.example.test ~all`. The version token identifies the format. The `a` term authorises addresses at the domain itself. The `mx` term authorises addresses of the mail exchangers. The `ip4` term authorises one documentation address. The `include` term asks the receiver to evaluate another domain's record. The `~all` term marks everything else as softfail.

Now count the potential DNS work. The `a` term may require one lookup. The `mx` term may require one lookup for MX records and more for the addresses of those hosts. The include may require several lookups depending on its content. A record that looks short can still approach the ten-lookup limit. A careful analyst counts lookups rather than terms.

Consider how the result changes when a sender matches an early term. Evaluation stops at the first match. If the connecting address matches the explicit `ip4` term, the include is never evaluated. This matters when troubleshooting. A problem in an include may not appear for a sender that matches an earlier mechanism.

### Explaining results in a report

A report should never say that a domain is protected because SPF exists. Say what the record authorises. Say which qualifiers are used. Say whether the record is reachable and syntactically valid. Then state the limitation. A good sentence reads like this. The domain publishes a single SPF record with one included provider and a softfail default, which means unauthorised senders are marked rather than rejected. That sentence is precise and verifiable.

If the record uses a redirect, say that the effective policy lives at the target domain. A reader can then verify the target separately. If the record uses macros, note that expansion depends on the transaction and cannot be fully resolved from DNS alone.

### Historical context

SPF grew from earlier experiments such as Sender Permitted From and the DomainKeys era. Those names appear in old documentation and old mail logs. RFC 4408 was the first standards-track SPF specification. RFC 7208 later replaced it and moved the record back to TXT. When reading an old guide, check whether it describes the current TXT form or the retired dedicated record type. Presenting the old form as current is a common error in training material. Check the publication date of any guide before copying its syntax into a lab record. RFC 7208 is the document to cite for current practice. A record copied from an old tutorial should be checked against that RFC before it is published in a lab zone. The habit of verifying a syntax source is as important as verifying the record itself.

## References

- [RFC 7208 — Sender Policy Framework (SPF) for Authorizing Use of Domains in Email](https://www.rfc-editor.org/rfc/rfc7208) — IETF. 2014. Accessed 2026-11-27.
- [RFC 5321 — Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF. 2008. Accessed 2026-11-27.
- [RFC 6596 — The Sender Rewriting Scheme](https://www.rfc-editor.org/rfc/rfc6596) — IETF. 2012. Accessed 2026-11-27.
- [RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance](https://www.rfc-editor.org/rfc/rfc7489) — IETF. 2015. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. 2010. Accessed 2026-11-27.
- [RFC 1035 — Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. 1987. Accessed 2026-11-27.
- [Google Email sender guidelines](https://support.google.com/a/answer/81126) — Google. 2026. Accessed 2026-11-27.
- [dnspython documentation](https://www.dnspython.org/docs/2.7.0/) — dnspython project. 2026. Accessed 2026-11-27.
