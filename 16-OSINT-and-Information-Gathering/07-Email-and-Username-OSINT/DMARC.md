---
title: DMARC (Domain-based Message Authentication, Reporting, and Conformance)
aliases:
  - DMARC
  - Domain-based Message Authentication Reporting and Conformance
tags:
  - osint
  - email
  - authentication
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# DMARC (Domain-based Message Authentication, Reporting, and Conformance)

> [!info]+ Key idea
>
> DMARC links SPF and DKIM to the domain a user sees in the From header. It lets a domain owner publish a policy for messages that fail authentication and request reports about them.

DMARC stands for Domain-based Message Authentication, Reporting, and Conformance. RFC 7489 is the original specification. DMARC solves a gap left by SPF and DKIM. SPF checks the envelope sender domain. DKIM checks a signature from some domain. Neither alone requires those domains to match the visible From address. DMARC adds that alignment requirement and a policy.

A domain owner publishes a DMARC record as a DNS TXT record at `_dmarc.domain`. The record states what a receiver should do with messages that fail alignment. It also states where to send reports. DMARC is therefore both a technical control and a reporting channel.

This note uses reserved documentation domains. It does not send messages or inspect private mailboxes.

## Fundamentals

### The problem DMARC solves

A phishing message can show a trusted brand in the From header while passing SPF for an unrelated envelope domain. It can also carry a valid DKIM signature from a domain the attacker controls. A receiver that checks SPF or DKIM in isolation may still accept the message.

DMARC requires that at least one authentication result align with the From domain. Alignment means the authenticated domain matches the From domain under a defined rule. If alignment fails, the published policy applies. The policy may ask the receiver to do nothing, to quarantine the message, or to reject it.

### The three outcomes of a check

DMARC evaluation produces a pass or a fail for the domain in the From header. A pass requires two conditions. At least one of SPF or DKIM must pass. The domain that passed must align with the From domain.

A fail means either that neither control passed or that the passing domain did not align. The receiver then applies the policy from the DMARC record. The policy is a request to the receiver, not a guaranteed action. Each receiver decides how to implement it.

### A simple record

A synthetic DMARC record is shown below.

```text
_dmarc.example.test. 3600 IN TXT "v=DMARC1; p=none; rua=mailto:dmarc@example.test"
```

The version token is `v=DMARC1`. The `p` tag sets the policy for the domain. The value `none` means monitor only. The `rua` tag gives an address for aggregate reports. The address uses a reserved domain and is not a real mailbox.

A stricter example uses rejection.

```text
_dmarc.example.test. 3600 IN TXT "v=DMARC1; p=reject; pct=100; adkim=s; aspf=s"
```

The `pct` tag states the share of messages subject to the policy. The `adkim` and `aspf` tags set strict alignment for DKIM and SPF. Strict alignment requires an exact domain match.

> [!note]+ DMARC is a request to receivers
>
> A published policy does not force every receiver to act. Large providers usually honour it. Smaller systems may ignore it. Treat the record as the domain owner's instruction, not a guarantee of delivery behaviour.

```mermaid
flowchart TD
  A["Message arrives"] --> B["Extract From domain"]
  B --> C["Check SPF result"]
  B --> D["Check DKIM result"]
  C --> E{"Aligned with From domain"}
  D --> E
  E -->|Yes| F["DMARC pass"]
  E -->|No| G["Apply published policy"]
  G --> H["None Quarantine or Reject"]
  G --> I["Send aggregate report"]
```

The diagram shows that DMARC depends on the two earlier controls. It does not replace them. It also shows that reporting is part of the design.

## Technical Internals

### Record tags

RFC 7489 defines the DMARC record tags.

- `v` is the version. It must be `DMARC1` and must appear first.
- `p` is the policy for the domain. Values are `none`, `quarantine`, and `reject`.
- `sp` is the policy for subdomains. If absent, the `p` value applies to subdomains as well.
- `rua` lists destinations for aggregate reports. These are typically `mailto:` addresses.
- `ruf` lists destinations for forensic failure reports.
- `pct` is the percentage of messages to which the policy applies. The default is 100.
- `adkim` sets DKIM alignment. Values are `r` for relaxed and `s` for strict.
- `aspf` sets SPF alignment. Values are `r` for relaxed and `s` for strict.
- `fo` controls when failure reports are generated.
- `ri` requested the aggregate report interval in the original specification. Many receivers send daily reports regardless.

A record must contain `v` and `p`. Other tags are optional. Unknown tags are ignored. Multiple DMARC records at the same name are an error.

### Alignment in detail

Relaxed alignment allows a subdomain of the From domain to match. If the From domain is `example.test` and the SPF domain is `mail.example.test`, relaxed alignment passes. Strict alignment requires an exact match. The same rule applies to the DKIM `d` tag.

The From domain used for alignment is the domain in the visible header. This is why DMARC closes the gap. SPF alignment compares the envelope domain with the From domain. DKIM alignment compares the signing domain with the From domain.

A third-party sender often breaks alignment. A vendor may use its own envelope domain and its own DKIM domain. The message can pass SPF and DKIM but fail DMARC. The fix is usually a custom return path and a DKIM signature aligned with the organisation.

### Aggregate reports

Aggregate reports are XML documents sent to the `rua` address. They summarise authentication results over a period. A report includes the reporting organisation, the date range, the domain, and a set of records. Each record states the source IP, the count of messages, the SPF and DKIM results, and the policy applied.

The report does not include message content. That is a privacy feature. It tells the domain owner that something failed and where it came from. It does not reveal what the message said or who received it.

Forensic reports were intended to include message samples. Many providers no longer send them because of privacy concerns. A student should not expect a `ruf` address to receive useful data.

### Receiver workflow

A receiver typically performs the following steps. It extracts the From domain. It looks up the DMARC record. It evaluates SPF and DKIM. It checks alignment. It applies the policy with the requested percentage. It may generate a report. Some receivers write an Authentication-Results header, described in RFC 7001, that records the outcome.

The Authentication-Results header is written by the receiver. A forger can add a similar header to a message. A receiver removes or marks untrusted authentication headers before adding its own. A student reading a stored message should know which header came from the final receiver.

### Specification status

RFC 7489 remains the original specification. The IETF has worked on a revised document often called DMARCbis. Because the revision changes operational details, check the current IETF publications before building automation that depends on new tags. Do not describe a draft as a final standard. State the version you are using in any report.

## Verification and Analysis

### Reading a record correctly

A published record is an observed fact. A statement about receiver behaviour is an assessment. Say that the domain publishes `p=reject`. Do not say that all mail from that domain is rejected. Receivers vary.

Check for a `sp` tag. A domain may apply a strict policy to itself while leaving subdomains unmonitored. Subdomains are a common weak point. Check for a low `pct` value. A policy with `pct=10` affects only a sample of messages. Check for multiple records. That condition is a configuration error.

### What DMARC proves

A DMARC pass supports a narrow claim. At least one authentication mechanism aligned with the From domain at the receiver that produced the result. It does not prove that the content is truthful. It does not identify a person. It does not prove that the mailbox exists.

A DMARC fail does not prove an attack. It may be a misconfigured legitimate sender. It may be a forwarding path that broke SPF. It may be a mailing list that altered the body. Consider these causes before writing a conclusion.

### Common misconfigurations

- A missing DMARC record. This is common and not suspicious by itself.
- A syntax error that makes the record unusable.
- A `rua` address at a domain that does not accept mail. Reports then bounce.
- A strict policy published before all senders are discovered. Legitimate mail is blocked.
- A policy that applies to the root domain but not to subdomains.
- A third-party sender that fails alignment.

Each issue can be found by reading the record and the reports. None reveals a private individual.

### Report interpretation

An aggregate report with a small number of failing messages is normal. A sudden increase from many sources may indicate a spoofing campaign. A single failing source that sends a steady volume is more likely a misconfigured service. Compare the source IP with the organisation's authorised senders. Use other OSINT sources to attribute the IP only at the network level. Do not infer a person from an IP address.

Reports contain dates and counts. Keep them as evidence. Record the reporting organisation and the report identifier. That allows later corroboration.

### Confidence and alternatives

High confidence applies to the literal record text. Medium confidence applies to a statement about how major providers will treat the domain. Low confidence applies to a claim about intent. Record at least one alternative explanation for a fail result. Common alternatives are forwarding, a mailing list, a vendor change, and a test system.

## Practical Implementation

### Objective

Read a synthetic DMARC record and parse a synthetic aggregate report. All data is generated locally for a reserved domain.

### Dependencies

Use `dig` or `Resolve-DnsName` for DNS. Use Python 3.11 for XML parsing. The standard library `xml.etree.ElementTree` needs no installation.

```bash
dig +short example.com TXT
dig +short _dmarc.example.com TXT
```

The first command lists all TXT records. The second targets the DMARC name. The expected result for a reserved domain may be empty. That is a valid observation. The commands are labelled NOT_TESTED.

```powershell
Resolve-DnsName -Name _dmarc.example.com -Type TXT
```

The Windows cmdlet returns the TXT records at the DMARC name. Inspect the `Strings` property. Field layout varies by version.

### Parsing a record with Python

```python
import dns.resolver

def dmarc_record(domain):
    """Return the DMARC record for a reserved or owned domain."""
    name = f"_dmarc.{domain}"
    try:
        answers = dns.resolver.resolve(name, "TXT")
    except (dns.resolver.NoAnswer, dns.resolver.NXDOMAIN):
        return None
    for answer in answers:
        text = "".join(part.decode() if isinstance(part, bytes) else part
                       for part in answer.strings)
        if text.startswith("v=DMARC1"):
            return text
    return None

record = dmarc_record("example.test")
print(record)
```

The function joins TXT fragments and returns the record that begins with the DMARC version token. The output is illustrative. A `None` result means no usable record was found. The code is labelled NOT_TESTED.

### Parsing a synthetic aggregate report

```python
import xml.etree.ElementTree as ET

sample = """<?xml version="1.0"?>
<feedback>
  <report_metadata>
    <org_name>Synthetic Reporter</org_name>
  </report_metadata>
  <policy_published><domain>example.test</domain></policy_published>
  <record><row><source_ip>192.0.2.10</source_ip><count>3</count></row>
    <auth_results>
      <spf><domain>example.test</domain><result>pass</result></spf>
      <dkim><domain>example.test</domain><result>fail</result></dkim>
    </auth_results>
  </record>
</feedback>"""

root = ET.fromstring(sample)
for record in root.findall("record"):
    ip = record.findtext("./row/source_ip")
    count = record.findtext("./row/count")
    spf = record.findtext("./auth_results/spf/result")
    print(f"source={ip} count={count} spf={spf}")
```

The code parses an XML string with the standard library. It finds each record element and reads the source address, count, and SPF result. The sample uses a documentation address from RFC 5737. The printed output is illustrative because the XML is fixed in the code. The code does not query any external service.

### Error handling

Malformed XML raises a parse error. Catch that error and record the raw text. A missing element returns `None` from `findtext`. Check for `None` before printing in production code. A DNS error should be logged with the resolver address.

## Advanced Considerations

### Deployment phases

A careful rollout has stages. The owner publishes a monitoring record with `p=none`. Reports reveal all legitimate senders. The owner fixes alignment problems. The policy moves to `quarantine` with a small `pct`. After the reports stay clean, the policy moves to `reject` with `pct=100`. Each stage takes weeks in a real organisation. Rushing the process blocks business mail.

A lab can compress the stages into minutes because no real mail is at risk. Use the lab to learn the record syntax. Do not treat a lab timeline as operational guidance.

### Automation limits

Report parsing at scale needs care. Reports arrive as ZIP archives containing XML. Report schemas vary between providers. Some providers include extra elements. A robust parser ignores unknown elements and reports missing fields. Store the original report with a hash before parsing.

Rate limits matter for DNS collection. Cache DMARC answers. Do not poll a large set of domains rapidly. Use a resolver you control for bulk work.

### Researcher privacy and OPSEC

A DMARC lookup is passive. Reading an organisation's published record is low impact. Handling aggregate reports requires more care. They may reveal internal sender infrastructure. Treat them as sensitive operational data. Do not publish a report that exposes another party's internal addresses without permission.

Use a research profile and a dedicated mailbox for any lab report address. Do not use a personal address. Do not sign up for third-party DMARC analysers with a personal account.

### Defensive value

For an owner, DMARC reports are a discovery tool. They reveal shadow IT services that send using the domain. They reveal misconfigured systems. They reveal spoofing attempts. The value comes from the aggregate data, not from the policy alone. A domain with a reject policy and no reporting still lacks visibility.

### Connecting to the rest of the module

DMARC depends on [[SPF]] and [[DKIM]]. [[MX-Record-Analysis]] covers the receiving side. [[Domain-Identification-Email]] finds the domain. [[Email-Verification-Limits]] explains the boundary between domain authentication and mailbox ownership. [[Email-Auth-Records-Lab]] provides a guided exercise. Cross-domain mail security material is in `03-Network-Security/` and `12-Security-Standards-and-Frameworks/`.

### Comparing the policy values

The three policy values are often described too briefly. A clear comparison helps.

| Policy value | What the owner asks for | Typical use |
|---|---|---|
| `none` | Monitor and report only | Initial discovery phase |
| `quarantine` | Treat failing messages as suspicious | Transition phase |
| `reject` | Refuse failing messages at SMTP time | Mature configuration |

A policy with `p=none` is not a weak configuration in the early stages. It is a deliberate data-gathering step. A student who sees `none` should not write that the domain has no protection. Write that the domain publishes a monitoring policy.

The `pct` tag modifies all three values. A `reject` policy with `pct=5` applies to a five percent sample. That setting is common during a cautious rollout. Record both tags together.

### Worked record walkthrough

Consider the synthetic record `v=DMARC1; p=quarantine; sp=reject; rua=mailto:dmarc@example.test; adkim=r; aspf=s; pct=25`.

The version is valid. The root domain requests quarantine. Subdomains request reject, which is stricter. Aggregate reports go to a mailbox at the domain. DKIM alignment is relaxed, so a subdomain can match. SPF alignment is strict, so the envelope domain must match the From domain exactly. Only a quarter of failing messages are subject to the policy.

Now consider a message from `example.test` with an SPF pass for `bounce.vendor.example.net` and a DKIM pass for `example.test`. SPF fails strict alignment because the vendor domain is not the From domain. DKIM passes relaxed alignment. DMARC passes because at least one mechanism aligns. This example shows why an SPF failure does not always mean a DMARC failure.

### What reports cannot show

Aggregate reports are summaries. They do not contain the recipient address. They do not contain the message body. They do not show which user clicked a link. They cannot tell you whether a message was malicious. A high count from one IP means many messages, not many victims.

Forensic reports were intended to fill some gaps, but privacy concerns reduced their use. Do not build a lab exercise that assumes forensic reports will arrive. Generate a synthetic sample instead and label it clearly.

### Common mistakes and corrections

A common mistake is treating a DMARC record as a guarantee of delivery. Receivers interpret policy at their discretion. Another mistake is ignoring the `sp` tag. A domain can look strict while its subdomains remain unmonitored. A third mistake is publishing a reject policy before discovering all senders. That blocks legitimate mail.

A fourth mistake is assuming that a DMARC pass proves a mailbox exists. DMARC works at the domain level. A fifth mistake is treating the `rua` address as a general contact address. It is a reporting endpoint. Do not send ordinary mail to it.

### Historical development

DMARC emerged from industry frustration with phishing. Large mail providers wanted a way to express a policy that receivers could honour consistently. An early draft was published by a group of companies before the work moved to the IETF. RFC 7489 became the standards-track specification in 2015. Adoption grew after major providers began requiring alignment for bulk senders.

The original specification includes features that operators later found problematic. Forensic reporting raised privacy concerns. The requested report interval was rarely honoured. A revised specification has been under discussion to clarify these areas. When writing about current requirements, check the IETF datatracker for the latest status instead of relying on an old blog post.

### Relationship to bulk sender requirements

Large receivers publish sender guidelines that go beyond the RFCs. They may require SPF and DKIM for high-volume sending. They may require a DMARC policy and a one-click unsubscribe mechanism. These are provider policies, not universal standards. State the provider and the date when mentioning them. A requirement from one provider does not bind every mail system.

For OSINT, this matters because a domain that sends bulk mail may publish stricter records than a small domain. The record reflects operational pressure. Do not read it as a statement about the organisation's security maturity alone.

## References

- [RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance](https://www.rfc-editor.org/rfc/rfc7489) — IETF. 2015. Accessed 2026-11-27.
- [RFC 7208 — Sender Policy Framework](https://www.rfc-editor.org/rfc/rfc7208) — IETF. 2014. Accessed 2026-11-27.
- [RFC 6376 — DomainKeys Identified Mail Signatures](https://www.rfc-editor.org/rfc/rfc6376) — IETF. 2011. Accessed 2026-11-27.
- [RFC 7001 — Message Header Field for Indicating Message Authentication Status](https://www.rfc-editor.org/rfc/rfc7001) — IETF. 2013. Accessed 2026-11-27.
- [RFC 6596 — The Sender Rewriting Scheme](https://www.rfc-editor.org/rfc/rfc6596) — IETF. 2012. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. 2010. Accessed 2026-11-27.
- [Google Email sender guidelines](https://support.google.com/a/answer/81126) — Google. 2026. Accessed 2026-11-27.
- [Python xml.etree.ElementTree documentation](https://docs.python.org/3/library/xml.etree.elementtree.html) — Python Software Foundation. 2026. Accessed 2026-11-27.
