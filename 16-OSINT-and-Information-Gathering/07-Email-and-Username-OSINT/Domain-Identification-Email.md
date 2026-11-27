---
title: Domain Identification for Email
aliases:
  - Email Domain Identification
  - Right-Hand Side Analysis
tags:
  - osint
  - email
  - dns
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Domain Identification for Email

> [!info]+ Key idea
>
> The domain after the at sign tells you which organisation controls the mail namespace. Identify that domain first, then examine its DNS and registration data. The domain is verifiable. The mailbox inside it usually is not.

An email address contains a domain. That domain is the most useful part for open-source work. Domains appear in public DNS. Domains appear in registration records. Domains appear on web pages and in certificates. A careful investigator identifies the exact domain before making any claim about a person or an organisation.

This note uses reserved documentation domains and synthetic lab domains. It does not query private mailboxes or collect personal data.

## Fundamentals

### What "domain identification" means

Domain identification is the process of answering four questions.

1. What is the exact domain string in the address?
2. Is it a registrable domain, a subdomain, or a provider domain?
3. Which organisation or service controls it?
4. What public records describe it?

The first question sounds trivial. In practice, addresses are copied with typos, homoglyphs, and obfuscation. `exampl3.com` is not `example.com`. A Cyrillic letter may replace a Latin letter. A correct identification step prevents a chain of wrong conclusions.

### Registrable domain, subdomain, and suffix

A fully qualified domain name has labels separated by dots. The rightmost label is the top-level domain. The last two labels usually form the registrable domain, but this is not always true. Public suffix rules define the boundary. For `mail.example.co.uk`, the public suffix is `co.uk`, the registrable domain is `example.co.uk`, and `mail` is a subdomain.

Subdomains in email addresses are legal but uncommon. A user might see `alice@students.example.edu`. The mail system may treat the whole domain as the mail domain, or it may route through the parent zone. DNS MX records are looked up at the exact domain in the address first. If no MX record exists, RFC 5321 permits fallback to the A record of that domain.

A provider domain serves many unrelated users. A custom domain serves one organisation. Distinguishing them changes what a finding means. A finding about `example.com` DNS says something about the domain owner. It says nothing about an individual who has an account at a free provider.

### Common sources of the domain part

- A public staff or contact page on an organisation website.
- A conference speaker list or a programme PDF.
- A domain registration record, when not redacted.
- A certificate observed through Certificate Transparency.
- A DNS TXT record that publishes contact information.
- A social media profile that lists a contact address.

Each source has a different reliability level. An official website is stronger than a random repost. A dated source is stronger than an undated copy. Record the source and the capture time.

```mermaid
flowchart TD
  A["Observed address"] --> B["Extract exact domain string"]
  B --> C["Normalise Unicode and case"]
  C --> D["Apply public suffix rule"]
  D --> E["Custom domain or provider domain"]
  E --> F["DNS inspection"]
  E --> G["Registration and certificate records"]
  F --> H["Scoped profile of the domain"]
  G --> H
```

The workflow shows that DNS and registration data are parallel branches. They support the same final profile. Neither branch proves who controls a mailbox.

## Technical Internals

### Normalising the domain string

Before any lookup, normalise the string. Lowercase it. Convert an internationalised domain from Unicode to Punycode. Remove trailing dots used in fully qualified DNS notation. Keep the original string in the notebook. The original is evidence. The normalised string is a search key.

Punycode begins with `xn--`. A domain shown as `bücher.example` may appear in DNS as `xn--bcher-kva.example`. A visual search with one form may miss the other. Record both.

### DNS lookup path

A resolver answers questions about a domain. The typical path is recursive. The resolver asks a root server, then a top-level domain server, then an authoritative name server for the zone. The answer may contain an A record, an AAAA record, an MX record, a TXT record, or a CNAME record.

For email analysis, the key lookups are MX and TXT. MX records identify receiving servers. TXT records may carry SPF, DKIM public keys, DMARC policy, and domain ownership verification tokens. A null MX record uses a zero preference and a single dot as the exchange. RFC 7505 defines it. A null MX states that the domain does not accept mail.

A missing MX record is not always an error. Some domains intentionally do not receive mail. Some domains rely on A record fallback. A domain that sends mail may not accept mail. Do not conclude that a domain is unused from a missing MX record alone.

### Registration data and RDAP

WHOIS was the traditional registration lookup protocol. RDAP, defined in RFC 7484, is the modern replacement. RDAP returns structured JSON over HTTPS. Many registrar and registry datasets are redacted now. Redaction hides names, addresses, and contact details of registrants. This is a privacy protection, not a broken tool.

Registration data can show creation date, registrar, name servers, and status codes. It rarely proves current operational control. A domain may be behind privacy protection. A company may use a holding entity. A historical registration may list an employee who no longer works there.

> [!note]+ Redaction is expected
>
> When a registration record shows redacted contact data, record that fact. Do not treat redaction as suspicious. GDPR and similar laws drove widespread redaction. The note on [[Public-Email-Exposure]] explains how to work within that limit.

### Certificate Transparency as a discovery source

Certificate authorities submit issued certificates to public logs. Certificate Transparency, described in RFC 9162, makes those logs auditable. A monitor can search a log for certificates that contain a domain. This can reveal subdomains that are not linked from the website. It can also reveal historical certificate holders.

A certificate entry does not prove that a host is live today. It proves that a certificate was issued at a time. Treat it as a lead for further verification. Cross-domain background is in `04-Domain-and-Website-OSINT/Certificate-Transparency.md` in this vault structure, since that domain owns the protocol explanation.

### Provider domains versus corporate domains

A table helps compare the two cases.

| Property | Provider domain | Corporate custom domain |
|---|---|---|
| DNS controlled by | The provider | The organisation |
| SPF record scope | Provider-wide | Organisation-specific |
| Registration data | Provider | Organisation or registrar |
| Local part pattern | Chosen by user | Often set by policy |
| What a lookup proves | Little about the user | More about the domain |
| Privacy risk of deep probing | Higher | Lower when authorised |

The table is a guide, not a rule. A large organisation may outsource mail to a provider while keeping its own domain. The MX record then points to the provider. The domain still belongs to the organisation. Read both the domain and the MX target.

## Verification and Analysis

### Identify the registrable domain before searching

Search engines often return pages that mention a domain in passing. A search for `example.edu` may return pages about a different domain that contains the same words. Use exact matching where the search tool supports it. Confirm that the string matches the observed address exactly.

Homoglyph detection is important. A domain may use a character that looks like a Latin letter. Unicode normalisation helps but does not remove all risk. Compare code points when the domain uses non-ASCII characters. If the domain is ASCII, check for common substitutions such as zero for the letter o and one for the letter l.

### Corroborate control, not just presence

Presence on a page proves publication. Control requires more evidence. Useful corroboration includes:

- The same domain appears in an official contact page and in DNS.
- The organisation's website links to the domain in a canonical context.
- A certificate for the domain is held by the same organisation.
- A DMARC record at the domain uses a report address at the same domain.

None of these proves who reads a specific mailbox. They build a profile of the domain. Keep the claim scoped to the domain.

### Time and history

Domains change hands. A domain that belonged to one organisation in 2018 may belong to another in 2026. Archived pages preserve the old association. Registration creation dates may be recent even when a brand is old, because the organisation migrated domains. When a finding depends on a time period, state the period.

### Confidence and alternative explanations

A domain that matches an organisation name is suggestive. It is not proof. Alternative explanations include a fan site, a typosquatting domain, a legacy domain retained after a merger, and a parked domain. Record at least one alternative explanation for any high-value inference. This habit reduces confirmation bias.

## Practical Implementation

### Objective

Practise domain identification using only reserved documentation domains and local scripts. No live query against a private domain is required.

### Dependencies

Use Python 3.11 or later. A public suffix library is optional. Install it in a virtual environment if needed.

```bash
python3 -m pip install publicsuffix2
```

The command installs a library that applies the public suffix list. The library does not contact a registry. It uses a bundled list.

### Extracting a domain from an address

```python
from email.utils import parseaddr

def domain_of(raw):
    """Return the normalised domain of an owned or synthetic address."""
    _, address = parseaddr(raw)
    if "@" not in address:
        return None
    domain = address.rsplit("@", 1)[1].strip(".")
    return domain.lower()

for item in ["Lab User <lab.user+test@example.org>", "role@Example.NET."]:
    print(domain_of(item))
```

The code parses each string and strips a trailing dot from the domain. It lowercases the result. The function returns `None` when no at sign is present. The expected result for the two samples is `example.org` and `example.net`. The output is illustrative because the input list is fixed.

### Applying a public suffix rule

```python
from publicsuffix2 import get_sld

samples = ["mail.example.co.uk", "students.example.edu", "example.net"]
for host in samples:
    print(host, "->", get_sld(host))
```

The function returns the registrable domain under the public suffix list. For `mail.example.co.uk`, the result should be `example.co.uk`. If the library is not installed, the code raises an import error. Install it or skip the example. The code does not perform DNS resolution.

### DNS inspection with dig

```bash
dig +short example.com MX
dig +short example.com TXT
```

The first command requests mail exchanger records. The second requests text records. The `+short` flag removes commentary. Reserved domains may return an empty answer. An empty answer is a valid observation. These commands are syntax examples and are labelled NOT_TESTED because they were not executed in this environment.

On Windows, the equivalent cmdlets are shown below.

```powershell
Resolve-DnsName -Name example.com -Type MX
Resolve-DnsName -Name example.com -Type TXT
```

The `Resolve-DnsName` cmdlet queries the configured resolver. `-Type` selects the record type. Output format varies by Windows version. Use a lab network and avoid querying domains you do not own when learning the command.

### Recording results

| Field | Value | Status |
|---|---|---|
| Raw address | `lab.user+test@example.org` | Observed |
| Normalised domain | `example.org` | Derived |
| Registrable domain | `example.org` | Derived |
| MX answer | not executed here | Unverified |
| Domain owner | reserved for documentation | Verified by RFC 2606 |

The status column separates observation, derivation, and verification. This is the core habit of evidence handling.

## Advanced Considerations

### Automation and rate limits

A script that resolves thousands of domains can exhaust resolver quotas. It can also trigger abuse controls at public DNS services. Use a lab resolver for bulk experiments. Cache results. Respect service terms. Do not use a search engine as a high-volume DNS API.

Automated domain discovery from certificates is useful but noisy. A single certificate may contain many unrelated hostnames. Deduplicate and then verify each host through a second source. Never treat a certificate hostname as a live service.

### Researcher privacy

DNS queries leak your interest to the resolver and to the authoritative name server. Use a resolver you trust. Keep research infrastructure separate from personal browsing. A dedicated profile or container prevents cookies from linking research to personal accounts. Do not register on a site with a personal address during a lab.

### Legal and ethical limits

Only investigate domains you own or that are clearly public organisational infrastructure. Do not probe private individuals. Do not attempt to take over an account, reset a password, or intercept mail. Registration data that is redacted should stay redacted. Do not try to reverse privacy protection through unrelated leaks.

### Reading a DNS answer carefully

A raw DNS answer contains more than the final value. The header section states whether the answer is authoritative. The answer section carries the records. The authority section names the name servers for the zone. The additional section may include addresses for those name servers. A student who reads only the answer section can miss an important detail.

Consider a CNAME. If `mail.example.org` is an alias for `provider.example.net`, the answer contains the alias chain. The records that matter may live at the target, not at the alias. SPF and DMARC are defined at the name used in the envelope domain, so an alias can change which record applies. Record the full chain in the notebook. Do not assume that a record at the parent zone applies to every subdomain.

Time to live is another useful field. A short time to live suggests that the operator may change the record often. A long time to live suggests stability. Neither proves intent. A low value may simply be a migration setting. Treat it as context, not a conclusion.

### Worked identification scenario

A fictional scenario shows how the steps combine. Assume a public page lists `contact@lab.example.test` for a synthetic project. The investigator records the raw string. The domain is extracted and normalised to `lab.example.test`. The public suffix check shows that `.test` is a special-use suffix reserved by RFC 6761. The domain is therefore a lab domain, not a registrable public domain.

The investigator does not query a live DNS server for the lab domain. Instead, the notebook records that no public claim can be made because the domain is reserved for testing. If the same address appeared on a page with a real organisational domain, the next step would be a passive DNS lookup and a check of the organisation's official contact page. The investigator would then record two independent sources before assigning medium or high confidence.

This scenario matters because it prevents a common mistake. A student who finds a reserved domain in a lab may try to treat it as a real target. Reserved domains exist precisely so that learners can practise without touching real infrastructure. Use them as intended.

### Common mistakes and how to avoid them

The first mistake is searching for the local part only. A local part such as `contact` appears on thousands of domains. Add the domain before searching. The second mistake is ignoring the public suffix. Treating `co.uk` as a registrable domain leads to wrong ownership claims. Use a maintained suffix list. The third mistake is copying a URL without a timestamp. A page can change after it is read. Record the capture time.

The fourth mistake is conflating registrar and host. A registrar sells the domain. A hosting provider serves the site. A mail provider handles messages. These roles can be split across three different companies. A registration record identifies one role. An MX record identifies another. State which role a finding describes.

The fifth mistake is assuming that a domain name reflects a legal entity. Brand names, holding companies, and personal registrations complicate the picture. Registration data is a clue about administration, not a definitive ownership statement. Where redaction hides the registrant, say so plainly.

### Handling conflicting sources

Sources sometimes disagree. One page may list `info@example.edu` while another lists `help@example.edu`. Both may be correct for different time periods. One may be a general inbox and the other a support queue. Do not choose one and discard the other. Record both with their sources and dates.

When conflicts remain unresolved, write a short conflict note. State the two claims. State what evidence would resolve the conflict. Then continue the investigation without relying on either claim for a strong conclusion. This practice keeps the report honest and gives a future reader a clear next step.

### Why the distinction between owner and operator matters

A frequent error in student reports is the phrase "the company owns the mail server." The available evidence often supports a weaker statement. The company may own the domain. It may rent mail service from a provider. The provider may own the servers, the network, and the certificates. The company only controls the configuration. Write the precise sentence. Say that the domain is configured to use a named provider for mail. Do not say that the company owns the infrastructure unless an independent source confirms it.

This distinction has practical consequences. If an investigation concerns a security incident, the party that can change the DNS record is not always the party that can read mail logs. Knowing which role you are describing helps you decide who can act on a finding. It also prevents a report from accusing the wrong party.

### A short checklist for a domain identification note

A consistent checklist reduces omissions.

1. Copy the exact domain string from the source.
2. Normalise case, Unicode, and trailing dots.
3. Apply the public suffix rule and name the registrable domain.
4. Decide whether the domain is a provider domain or a custom domain.
5. Record DNS answers with resolver and timestamp.
6. Record registration data, including any redaction.
7. Record certificate observations as leads with dates.
8. State which claims are observed facts and which are assessments.
9. List at least one alternative explanation for each inference.
10. Assign a confidence term and define the terms in the report.

The checklist is a habit, not a rigid form. Use it during training. Experienced researchers internalise it and apply it only where the question demands rigour.

## References

- [RFC 1035 — Domain Names, Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF. 1987. Accessed 2026-11-27.
- [RFC 5321 — Simple Mail Transfer Protocol](https://www.rfc-editor.org/rfc/rfc5321) — IETF. 2008. Accessed 2026-11-27.
- [RFC 7505 — A "Null MX" No Service Resource Record for Domains That Accept No Mail](https://www.rfc-editor.org/rfc/rfc7505) — IETF. 2015. Accessed 2026-11-27.
- [RFC 7484 — Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc7484) — IETF. 2015. Accessed 2026-11-27.
- [RFC 9162 — Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162) — IETF. 2021. Accessed 2026-11-27.
- [RFC 2606 — Reserved Top Level DNS Names](https://www.rfc-editor.org/rfc/rfc2606) — IETF. 1999. Accessed 2026-11-27.
- [Public Suffix List](https://publicsuffix.org/list/) — Mozilla Foundation. 2026. Accessed 2026-11-27.
- [dig manual](https://www.isc.org/bind-9-11-arm/) — Internet Systems Consortium. 2026. Accessed 2026-11-27.
