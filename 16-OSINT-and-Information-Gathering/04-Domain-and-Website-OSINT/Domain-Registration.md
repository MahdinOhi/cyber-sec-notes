---
title: Domain Registration
aliases:
  - Domain Registration OSINT
  - Domain Ownership Records
tags:
  - osint
  - domain
  - registration
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# Domain Registration

> [!info]+ Key idea
>
> Domain registration is the process that records who controls a name and when that control was granted. Registration data is one of the first public sources an investigator checks, but it shows the registry's record, not proven identity.

This note explains how names are registered, which organisations hold the data, and how to read registration records without drawing unsupported conclusions. It uses owned or synthetic domains in every example.

## Fundamentals

### What a domain name is

A domain name is a human-readable label for an Internet Protocol (IP) address. People remember words more easily than numbers. The Domain Name System (DNS) translates the words into numbers. A domain name is also an asset in a global database. Someone must claim the name, pay for it, and keep the claim active. That claim is a registration.

The name space is a tree. The root sits at the top. Below the root are top-level domains (TLDs). A generic TLD (gTLD) such as `.com` or `.org` is not tied to a country. A country-code TLD (ccTLD) such as `.de` or `.jp` is tied to a country. Below a TLD sits a second-level domain such as `example.com`. Below that sit subdomains such as `www.example.com`. Each level is separated by a dot when written as a name.

> [!note]+ Naming
>
> In this vault, `example.com`, `example.org`, and `example.net` are reserved example domains. They are safe to use in teaching. Any other name in this note is illustrative and is not a claim about a real owner.

### A short history

Early networks used a plain text file to map names to addresses. Every computer kept a copy of that file. As the network grew, the file became too large to update by hand. In 1983 the Internet adopted a distributed system instead. The new system split the name space into zones and gave each zone an administrator. The registration of a name became a record in a zone rather than a line in a shared file.

The commercial growth of the web created a need for a single accreditation process. ICANN was formed in 1998 to coordinate names, numbers, and protocol parameters. Accredited registrars then sold names under consistent rules. Country-code registries kept their own policies. This split explains why registration data looks similar across TLDs but is not identical. An investigator should check which registry owns a TLD before assuming a rule applies everywhere.

### Who is involved

Three roles appear in almost every registration.

- The registrant is the person or organisation that holds the right to use the name. The registrant may be an individual or a company.
- The registrar is an accredited company that sells registrations to registrants. Examples are registrars listed by the Internet Corporation for Assigned Names and Numbers (ICANN).
- The registry is the operator of the TLD. The registry keeps the authoritative list of names in its TLD and publishes the DNS zone for that TLD.

A fourth role, the reseller, sometimes sits between the registrant and the registrar. A hosting provider may sell domains through a registrar behind the scenes. This is why the registrar shown in a record is not always the company where the domain was purchased.

ICANN coordinates the gTLD system. The Internet Assigned Numbers Authority (IANA) maintains the Root Zone Database and the list of accredited registrars. Country-code TLDs often follow local rules set by a national registry. Those rules may restrict who can register a name and what data is published.

### Why registration data matters in OSINT

Registration data answers narrow questions. When was the name first created? Which registrar handles it now? Which name servers are nominated? Is the record hidden behind a privacy service? These facts help an investigator build a timeline and separate old infrastructure from new infrastructure.

Registration data does not answer broader questions by itself. A creation date does not prove when an organisation began operating. A name in a record does not prove that the named person controls the domain today. A country code in an address does not prove the physical location of an owner. Treat each field as a claim made by a source at a point in time.

### Core terminology

| Term | Plain meaning |
|---|---|
| Domain name | A readable label that maps to an IP address through DNS. |
| TLD | Top-level domain. The last label, such as `.com`. |
| Registrant | The party recorded as holding the name. |
| Registrar | An accredited seller of domain registrations. |
| Registry | The operator that maintains a TLD and its zone. |
| Registrar of record | The registrar currently shown in the public record. |
| Creation date | The date the registry first added the name. |
| Expiry date | The date the current registration period ends. |
| Privacy service | A service that replaces contact details with its own. |
| Glue record | An IP address published for a name server inside its own zone. |
| EPP | Extensible Provisioning Protocol. The protocol registrars use to talk to registries. |

## Technical Internals

### The registration path

A registration starts when a registrant submits a name to a registrar. The registrar checks whether the name is available. If it is, the registrar sends an Extensible Provisioning Protocol (EPP) command to the registry. EPP is a structured protocol that carries create, update, delete, and query operations. The registry writes the new object into its database and adds delegation data to the TLD zone.

The TLD zone then contains name server (NS) records for the new domain. If the name servers sit inside the domain itself, the registry also needs address records for them. Those address records are glue records. Without glue, a resolver cannot find the name server because it would need the answer it is trying to find.

The registrar sends the same kind of EPP command for renewals, transfers, and contact updates. Each change may update timestamps in the record. Some registries preserve an original creation date. Others reset fields when a domain is deleted and re-registered. This difference matters when a date is used as evidence.

### Domain investigation workflow

The diagram below shows where registration data fits in a passive domain investigation. Passive means the investigator reads public sources without sending traffic to the target's own servers. Each step adds a new kind of evidence. The final profile is a set of linked observations, not a verdict about who owns anything.

```mermaid
flowchart TD
  A["Start with a domain name"] --> B["Read registration and RDAP data"]
  B --> C["Collect DNS records"]
  C --> D["Discover subdomains from public sources"]
  D --> E["Query Certificate Transparency logs"]
  E --> F["Inspect public certificates"]
  F --> G["Check public web archives"]
  G --> H["Write a correlated domain profile"]
```

The workflow begins with the name itself. Registration data gives dates, registrar, and name servers. DNS data gives addresses and mail routing. Subdomain discovery and certificates reveal names that may not appear on the main site. Web archives add historical context. The last step combines the observations and rates confidence. An investigator should stop as soon as the research question is answered. More collection is not always better.

### The registration lifecycle

A name is not permanently owned. It is leased for a term, usually one year or more. The lifecycle explains why a name can change hands and why old records may conflict with new ones.

```mermaid
flowchart TD
  A["Name available"] --> B["Registered and active"]
  B --> C["Renewal period"]
  C --> D["Expiration"]
  D --> E["Grace and redemption period"]
  E --> F["Deleted and released"]
  F --> G["Available again"]
  B --> H["Transfer to another registrar"]
  H --> B
  C --> B
```

After expiry, many registrars allow a grace period in which renewal still works. A redemption period may follow. If nobody renews, the registry deletes the name and it becomes available again. Another party may then register it. At that point, a new creation date may appear. An investigator who sees an old article about a domain cannot assume the same party still controls it.

### Transfers and updates

A registrar transfer moves the sponsorship of a name. The registry records the old registrar, the new registrar, and the date of the change. The registrant normally approves the transfer through an authorisation code. The creation date is usually preserved. A transfer is not the same as a change of registrant, although both can occur at the same time. A careful reader checks the event list rather than a single summary field.

Update events can also come from routine actions. A registrar may refresh contact data or correct a spelling. The registry records an update date for each. An update date is therefore not proof of a change in control. It only shows that a record was modified.

### Thin and thick registries

A thick registry stores full contact data for its names. A thin registry stores only limited data, such as the sponsor registrar and name servers. The `.com` and `.net` registries are thick. Many ccTLDs are thin. The practical effect is that a WHOIS or RDAP query may need to be sent to two places before a complete record appears. An investigator who stops at the registry output may miss the registrar's data.

RDAP responses often include a link to the related registrar object. Following that link is a normal part of the workflow. Record both responses. If the two disagree, keep the disagreement in the evidence table instead of choosing one silently. Independent sources that conflict are more informative than a single clean-looking answer.

## Verification and Analysis

### Distinguish fact, claim, and assessment

A careful analyst labels each item.

- An observed fact is what a tool returned at a stated time, such as a creation date in an RDAP response.
- A source claim is what the source says about the world, such as a registrant organisation name.
- A corroborated finding appears in two or more independent sources that agree.
- An analytical assessment is a reasoned conclusion, such as "the domain looks recently repurposed".
- An unverified assumption is an idea with no supporting source. It should not appear in a finding.

This separation matters because registration fields are self-reported. A registrant can supply an unusual name or address. The registrar may verify some fields and not others. The record is still a useful source, but it is a claim, not proof.

### Common sources of error

Privacy protection is the most common source of confusion. When a registrant uses a privacy service, the record shows the service's name and address. The service may forward mail to the real registrant, but that fact is not public. An investigator must not guess the identity behind the mask.

Registrar changes are another source. A transfer moves the sponsorship of a name from one registrar to another. The creation date usually stays the same, but the registrar of record changes. A researcher who only knows the current registrar may misread an old screenshot that shows a different one.

Date formats also cause errors. Some registries show dates in coordinated universal time (UTC). Others show local time or a different format. Convert timestamps before comparing them, and record the original value. Do not compare a date from one source with a time from another without stating the conversion.

> [!warning]+ Boundary
>
> Registration data can contain personal names and addresses. Use it to answer a legitimate research question. Do not publish private contact details, do not use them to harass anyone, and do not try to identify a private person behind a privacy service. Use owned or authorised domains for practice.

### A confidence scale for registration findings

| Finding type | Example | Confidence rule |
|---|---|---|
| Observed fact | RDAP returned a creation date | High for the response itself, at the stated time. |
| Source claim | The record names an organisation | Medium. The registrant supplies this value. |
| Corroborated finding | Two registries list the same name servers | High if both sources are independent. |
| Assessment | The name looks recently repurposed | Low to medium. State the reasons. |
| Assumption | The named city is where the owner lives | Do not report it as a finding. |

Use this table before writing a conclusion. It keeps a raw observation separate from an interpretation. A report that mixes the two can mislead a reader who assumes every line was independently verified.

### Corroboration workflow

1. Query the registry RDAP service and record the raw response with a timestamp.
2. Query the registrar's RDAP service if the registry response points to one.
3. Compare creation date, registrar, and name servers across both responses.
4. Check DNS for the current name servers and addresses.
5. Check a public certificate log for names issued to the domain.
6. Record agreement and conflict in a table. Assign confidence only after this step.

## Practical Implementation

### Read a registration record with RDAP

Registration Data Access Protocol (RDAP) is the modern replacement for WHOIS. It returns structured JavaScript Object Notation (JSON), a format built from name and value pairs. Unlike the older text format, JSON has defined field names. That makes automated parsing safer. The command below queries a public RDAP service through `curl`, a command-line tool that transfers data using a URL. Run it on a domain you own or on a reserved example domain.

```bash
curl -sS https://rdap.org/domain/example.com | python -m json.tool | head -n 40
```

The `-sS` flags keep progress output quiet but still show errors. The pipe passes the response into Python's JSON formatter, which makes the structure readable. `head` shows only the first lines. The expected output is a JSON object with fields such as `ldhName`, `events`, `status`, and `nameservers`. A field called `registration` in `events` is the creation date. A field called `expiration` is the expiry date. If the service returns an error, check spelling and network access before drawing any conclusion.

### Query DNS delegation

The `dig` command asks a resolver for DNS records. The following command requests name server records for a domain.

```bash
dig +short NS example.com
```

The `+short` flag removes extra text and prints only answers. Expected output is a list of host names. Those names should match the name servers shown in the registration record. A mismatch can mean the registration data is stale, or that a service such as a content delivery network now handles DNS. It is a lead, not proof of a problem.

### A small Python parser

The script below reads an RDAP response and prints selected fields. It uses only the standard library so it needs no installation. It sends one request to a public service and respects normal use. Save it as `rdap_summary.py` and run it with `python rdap_summary.py example.com`.

```python
import json
import sys
import urllib.request

def lookup(domain):
    url = "https://rdap.org/domain/" + domain
    request = urllib.request.Request(url, headers={"User-Agent": "osint-study/1.0"})
    with urllib.request.urlopen(request, timeout=15) as response:
        return json.load(response)

def main():
    if len(sys.argv) != 2:
        print("usage: python rdap_summary.py DOMAIN")
        return
    data = lookup(sys.argv[1])
    print("domain:", data.get("ldhName"))
    for event in data.get("events", []):
        print(event.get("eventAction"), event.get("eventDate"))
    for server in data.get("nameservers", []):
        print("nameserver:", server.get("ldhName"))

if __name__ == "__main__":
    main()
```

The `lookup` function opens one HTTPS connection and decodes the JSON body. The `User-Agent` header identifies the script politely. The `events` list carries timestamped actions such as registration and last update. The `nameservers` list shows delegation. Expected output is a few plain lines. An `HTTPError` with status 404 means the name is not registered or the service has no object. A timeout may indicate network restrictions. Code in this note is `NOT_TESTED`; treat printed shapes as illustrative until you run it yourself.

## Advanced Topics

### Bulk work and rate limits

An enterprise may need to monitor thousands of names. Bulk collection needs a different design. Use official application programming interfaces (APIs) where they exist. Read the terms of service. Add delays between requests. Cache responses so repeated questions do not create new traffic. Record when each response was fetched. A single rapid script against a public service can be treated as abuse and can block future research.

### Registration data in enterprise self-audit

A defensive team can query its own domains to see what outsiders see. The goal is to find stale contact data, unintended registrar accounts, and names that lack renewal ownership. This is an authorised use of the same technique. Keep a private inventory of expected registrars and creation dates. Compare the public record with the inventory on a schedule. Investigate differences internally instead of publishing them.

### Privacy law and data reduction

Since 2018, registration data for many gTLDs has been redacted to protect personal data under European privacy rules. ICANN also operates a structured access framework for legitimate requests. An investigator should collect only the fields needed for the question. Copying whole records into a report can leak personal data. Reduce the data before storing it.

### Operational security for the investigator

Registration lookups are usually passive. The target does not see them. However, the researcher's IP address and query pattern are visible to the lookup provider. Use a dedicated research profile or container. Keep research accounts separate from personal accounts. Do not rely on a single free service for time-sensitive work. More guidance on this topic sits in `10-Reporting-and-Operational-Security/`.

## Limitations and Common Mistakes

- A creation date is not the founding date of an organisation. A company may buy an old name or register a new name for an old company.
- A privacy service hides the registrant. Do not attempt to unmask a private individual.
- A registrar of record can change. An old screenshot may show a different registrar.
- A name may be deleted and re-registered. Old and new records then describe different owners.
- Thin registries require a second lookup. A single response may be incomplete.
- Time zones and date formats differ. Normalise before comparison.
- Public registration data is not a property deed. Ownership disputes are legal questions.

## Related Notes

- [[WHOIS]] explains the older text protocol and its quirks.
- [[RDAP]] explains the structured protocol used in the examples above.
- [[DNS-Records-Overview]] places registration data beside live DNS data.
- [[Historical-DNS]] covers older observations that can predate a current record.
- [[Registration-Info-Lab]] applies this workflow to an owned domain.

## References

- [RFC 1034 — Domain names: concepts and facilities](https://www.rfc-editor.org/rfc/rfc1034) — IETF, 1987. Accessed 2026-11-27.
- [RFC 3912 — WHOIS protocol specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF, 2004. Accessed 2026-11-27.
- [RFC 5730 — Extensible Provisioning Protocol](https://www.rfc-editor.org/rfc/rfc5730) — IETF, 2009. Accessed 2026-11-27.
- [IANA Root Zone Database](https://www.iana.org/domains/root/db) — IANA. Accessed 2026-11-27.
- [ICANN Registration Data Lookup](https://lookup.icann.org/) — ICANN. Accessed 2026-11-27.
- [ICANN Accredited Registrars](https://www.icann.org/registrar-reports/accredited-list.html) — ICANN. Accessed 2026-11-27.
