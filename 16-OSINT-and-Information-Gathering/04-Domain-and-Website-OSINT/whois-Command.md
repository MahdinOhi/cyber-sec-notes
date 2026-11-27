---
title: whois Command
aliases:
  - WHOIS Client
  - whois Lookup
tags:
  - osint
  - tool
  - registration
type: tool
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# whois Command

> [!info]+ Key idea
>
> The `whois` command queries registration databases for a domain, IP address or autonomous system. It returns registrar, registry or network records that help identify the party responsible for a resource. Modern privacy rules redact many personal fields, so WHOIS data must be corroborated with RDAP and other public sources.

`whois` is one of the oldest network tools still in common use. It speaks a simple text protocol defined in RFC 3912 and normally connects to a server on port 43. An analyst uses it to learn who registered a domain, which registrar handled the registration, when the record was created and updated, which name servers are listed and what status codes apply. The tool is closely related to [[WHOIS]] and its newer replacement [[RDAP]], and it is often the first command used in a domain investigation alongside [[dig-Command]].

## 1. Fundamentals: definition, purpose and importance

WHOIS is both a protocol and a database tradition. The protocol specifies how a client sends a query and how a server returns text. The databases are maintained by registries and registrars. A registry is the organization that operates the database for a top-level domain, such as the `.com` registry. A registrar is a company that sells domain registration to customers. When a person or organization registers a domain, the registrar sends registration data to the registry.

The `whois` command is the client. The user supplies a query such as a domain name, an IP address or an autonomous system number. The client connects to an appropriate server and sends the query as a line of text. The server answers with a human-readable block of fields. There is no standard output format at the protocol level, which is why output differs between registries.

Why does this matter in OSINT? Registration data establishes a starting point for an investigation. It can show the creation date of a domain, which helps date a project. It can show the registrar, which may be a clue about hosting arrangements. It can show name servers, which connect the domain to DNS infrastructure. It can show an abuse contact, which is the correct channel for reporting misuse. Each of these is a lead that must be verified.

Terminology. A registrant is the party that registered the domain. A registrant may be an organization or a privacy service. A privacy service is a company that substitutes its own contact details for the customer's. An authoritative registry is the source of record for a top-level domain. A referrals chain occurs when one WHOIS server points the client to another server for more detail. A status code is a short token from the Extensible Provisioning Protocol, or EPP, that describes the state of the registration.

A simple example of a query:

```bash
whois example.test
```

The command uses a default server chosen from a built-in list. Expected output is a text block containing fields such as `Domain Name`, `Registrar`, `Creation Date` and `Name Server`. Common errors include an unknown server, a network timeout and a thin result that refers the client elsewhere.

## 2. Technical internals: protocol, referral and data fields

RFC 3912 defines the WHOIS protocol in a few paragraphs. The client opens a Transmission Control Protocol connection to port 43 on a WHOIS server. It sends a query string followed by a carriage return and line feed. The server responds with text and closes the connection. There is no authentication, no structured encoding and no standardized field names. This simplicity explains both the tool's longevity and its limitations.

Modern clients contain a referral table. When a user queries `example.com`, the local client first asks a top-level domain server, often the one operated by the registry. That server may return only a thin record, which includes the registrar's WHOIS server address. The client then queries that registrar server to obtain the full record. The referral chain is automatic in most implementations. Understanding it matters because an analyst may see different levels of detail depending on which server answered.

The data fields follow conventions rather than a strict standard. Common fields include domain name, registry domain identifier, registrar name, registrar Internet Assigned Numbers Authority identifier, creation date, updated date, registry expiry date, name servers, registrar whois server, registrar URL and status. Status codes come from EPP, standardized in RFC 5731 for domains. Examples include `clientTransferProhibited`, which means the registrar blocks transfer, and `serverHold`, which means the registry has placed a hold on the domain.

WHOIS also covers IP addresses and autonomous systems. An address query is usually sent to a regional Internet registry, such as RIPE NCC, ARIN or APNIC. The result describes an allocation or assignment block, the organization that holds it, the country, the abuse contact and the source database. This subject is developed in [[IP-Ownership]] and [[IP-Reputation]].

The following flowchart shows the referral process for a domain query.

```mermaid
flowchart TD
  A["whois example.test"] --> B["Client selects TLD server"]
  B --> C["TLD returns thin record"]
  C --> D{"Referral present"}
  D -->|Yes| E["Query registrar server"]
  D -->|No| F["Use thin record"]
  E --> G["Merge returned fields"]
  F --> G
  G --> H["Analyst records with timestamp"]
```

The diagram explains why output can vary. A thin record and a full record are different evidence. Record which server produced each field.

Privacy changed WHOIS substantially. The General Data Protection Regulation in the European Union and similar rules elsewhere led registries to redact personal names, street addresses, phone numbers and email addresses for individuals. Many registrars now publish a generic privacy service address. An analyst should not try to reverse redaction or to reconstruct a person's identity from historical records. That would cross the boundary into private information collection.

## 3. Verification and analysis: reliability and false positives

WHOIS output is a source claim. It reports what a registry or registrar database contains at the time of the query. It does not prove that the registrant operates the website, that the listed address is real or that the domain is used for the stated purpose.

Common false positives follow. A domain registered through a privacy service shows the service's details, not the customer's. A registrant organization may be a holding company unrelated to the site's brand. A creation date may reflect a re-registration after a lapse rather than the first use of the name. Name server entries may be outdated after a migration. A thin record may omit fields that would be present in the full record.

Corroboration improves reliability. Compare WHOIS name servers with live DNS answers from [[dig-Command]]. If they disagree, the registration data may be stale or the site may use a different authoritative server. Compare registration dates with [[Public-Web-Archives]] captures; a site archived before the creation date suggests a previous registration or a shared history. Compare registrar and hosting data with [[Hosting-Providers]]. Compare registration data with RDAP from [[RDAP]], which returns structured JSON and often has more current information.

Confidence labels keep reports clear. Observed fact: the registrar server returned a specific creation date at a stated time. Source claim: the record names a particular registrant organization. Corroborated finding: RDAP and WHOIS agree on the name servers. Analytical assessment: the domain probably changed operator in 2025. Unverified assumption: the registrant controls the content. Avoid the last one.

Ethical boundaries matter. WHOIS historically exposed personal details, and analysts must not use it to harass, locate or profile individuals. Do not attempt to un-redact privacy-protected data. Do not combine a historical registrant name with social media profiles. Use registry data to understand infrastructure and responsibility, not people. Respect rate limits; a small number of queries is enough.

A reputation flag from a WHOIS-associated email address is still only an indicator. Shared privacy addresses appear on many unrelated domains. Never treat a registration detail as proof of malicious activity. Keep the caution used in [[Reputation-vs-Proof]].

## 4. Practical implementation: commands and code

Examples use an owned or authorized resource. All output shown is illustrative and was not captured in this environment. Commands are `NOT_TESTED`.

Basic domain query:

```bash
whois example.test
```

Expected output is a text block. Common errors include `No match for domain`, which means the name is unregistered, and a referral line that the local client cannot follow.

Select a specific server and port. The `-h` flag names the host and `-p` names the port:

```bash
whois -h whois.verisign-grs.com -p 43 example.com
```

The `-h` flag overrides the built-in referral table. Expected output is the registry's thin record. Common errors include a wrong server name and a blocked port on the local network.

Query an IP address through a regional registry:

```bash
whois -h whois.ripe.net 198.51.100.0/24
```

The address `198.51.100.0/24` is a documentation range from RFC 5737, so the query is safe and will not reveal a real customer. Expected output describes the allocation or returns a not-found message. Use documentation ranges in labs.

Query an autonomous system with the `AS` prefix:

```bash
whois -h whois.ripe.net AS64496
```

AS64496 is reserved for documentation in RFC 5398. Expected output is a not-found or reserved message. Common errors include omitting the `AS` prefix.

Search for records containing a phrase, which some servers support:

```bash
whois -h whois.ripe.net -r 'ORG-EXAMPLE'
```

The `-r` flag on some clients disables recursion and sends the raw pattern. Support varies by client version, so check the local manual page.

A Python script can parse a saved WHOIS response into labelled fields. It performs no network access.

```python
from pathlib import Path

KEYS = {
    "domain name", "registrar", "creation date", "updated date",
    "registry expiry date", "registrar whois server", "status",
}

text = Path("whois.txt").read_text(encoding="utf-8", errors="replace")
for raw in text.splitlines():
    if ":" not in raw:
        continue
    key, value = (part.strip() for part in raw.split(":", 1))
    if key.lower() in KEYS:
        print(f"{key}: {value}")
```

The objective is to extract the fields an analyst needs. `split(":", 1)` keeps colons inside values. The set of keys limits output to relevant lines. Expected output is one labelled line per field. Common errors include wrapped lines and different field names between registries. The limit is that this is a simple line parser; RDAP JSON is more reliable for automation.

## 5. Advanced: automation, OPSEC and enterprise self-audit

Automation should save the raw response and the server used. Because WHOIS output has no standard format, a parser must be tuned per registry. RDAP is the better choice for structured automation. Use WHOIS when an analyst needs a quick human-readable view or when a registry has no RDAP service.

Multi-source workflows combine registration data with [[RDAP]], [[Historical-DNS]], [[Certificate-Transparency]] and [[IP-Ownership]]. A domain whose registration date, first certificate and first archived capture cluster in the same week is likely to have been deployed then. That is an assessment supported by three sources. A domain whose registration predates its first capture by years may have been dormant or used for another purpose.

Operational security is modest. WHOIS queries go to registry servers, not to the target. The provider logs the query. Use a research network and avoid personal accounts. Do not query in bulk at high rates. Many registries throttle clients that send too many requests.

Enterprise self-audit uses WHOIS defensively. An organization can list all domains it owns, check that registrant names and abuse contacts are correct, verify that privacy service settings match policy, and confirm that expiry dates are tracked. A common failure is allowing a domain to expire because renewal notices went to an outdated address.

Common mistakes and misconceptions. WHOIS does not prove ownership of content. It does not show the hosting provider in most cases. It does not guarantee accurate dates after a transfer. It is not a reliable source for personal contact details. These limitations belong in every report that uses registration data.

## 6. Historical background and evolution

WHOIS grew from the early Internet's directory service. Before domain registration was commercial, a single central file listed the few connected hosts and their contacts. As the domain system expanded, the task was distributed to registries. The protocol was documented in RFC 954 and later RFC 3912. For many years output included full personal details, which reflected the small, research-oriented Internet of that era.

Commercialization in the 1990s created the registrar model and a two-step referral. Thin records at the registry pointed to the registrar for detail. In the 2010s, privacy and data protection rules forced widespread redaction. ICANN developed RDAP as a structured replacement, standardized in RFC 7483 and RFC 7484. WHOIS remains useful, but RDAP is the future-facing protocol.

## 7. Components and responsibilities

| Component | Responsibility | Analyst note |
|---|---|---|
| Client | Send query and follow referrals | Behaviour varies by implementation |
| Registry server | Hold authoritative domain data | Often returns thin records |
| Registrar server | Hold customer-level detail | Output format varies widely |
| RIR server | Hold IP and ASN records | Regional differences in fields |
| Privacy service | Replace personal contact data | Do not attempt to reverse |
| RDAP service | Provide structured JSON | Preferred for automation |

The table separates the parties. Knowing which party answered explains the fields in the output.

## 8. Common mistakes and misconceptions

One mistake is assuming that the registrar shown is also the host. Registration and hosting are separate services. Another is treating a creation date as the date the website went live. A third is reading a privacy service address as the registrant's real address. A fourth is ignoring referrals, which produces an incomplete record. Each mistake leads to a stronger claim than the evidence supports.

## 9. Worked scenario

An analyst investigates a domain owned by the analyst's own lab. A WHOIS query shows a creation date, a registrar and two name servers. An RDAP query returns the same name servers in structured form. DNS inspection confirms that the same servers are authoritative. The analyst records the name servers as corroborated and the registrant as a source claim because privacy redaction hides the customer. The report notes that creation date is not the site launch date. No personal details are collected.

## Supplementary discussion

### Reading a referral chain

When a query returns a thin record, look for the registrar WHOIS server line. Follow it with the `-h` option to obtain the full record. Compare the fields from both servers. The registry record is authoritative for the top-level domain data. The registrar record is authoritative for customer-level data. A conflict between them is worth recording because it may indicate a delay after a transfer.

Save both responses. A report that cites a registrar field should name the registrar server. A report that cites a creation date should name the registry server.

### Field reliability

| Field | Source | Reliability |
|---|---|---|
| Registry expiry date | Registry | High for recorded date |
| Creation date | Registry or registrar | High for record, not site launch |
| Registrar name | Registry | High at query time |
| Registrant organization | Registrar | Source claim, may be redacted |
| Name servers | Registry | High at query time |
| Status codes | Registry | High for administrative state |

### A longer worked case

An analyst queries an owned domain and receives a thin registry record with a registrar server reference. A second query to that server returns creation and expiry dates, two name servers and a redacted registrant. The analyst saves both responses.

An RDAP query returns the same name servers in structured form. The analyst records name servers as corroborated. The registrant field is recorded as redacted and is not used. Creation date is recorded as a registry field with an explicit note that it does not establish the website launch date.

A DNS query confirms that the two name servers are authoritative. The report now has a consistent chain from registration to DNS. No personal data is collected.

### Defensive perspective

Organizations should keep registration data accurate. Renew domains early, monitor expiry dates, use a role-based abuse contact that is actually monitored, and review privacy settings against policy. A stale registrant name can cause lost mail and failed verification.

WHOIS is not a security control. Privacy redaction is a legitimate protection. Do not try to reverse it. If contact is needed for abuse handling, use the published abuse channel.

## Glossary
- Registry: The organization that operates the database for a top-level domain.
- Registrar: A company that sells domain registration to customers.
- Thin record: A minimal registry response that refers to a registrar server.
- Referral: A pointer from one WHOIS server to another.
- Status code: An EPP token describing the administrative state of a domain.
- Privacy service: A company that substitutes its own contact details for a customer's.
- Registrant: The party that registered a domain.
- Port 43: The network port used by the WHOIS protocol.

## Review questions
1. What is a thin record?

   Answer: A minimal registry response that refers to a registrar server.
2. Why are personal fields redacted?

   Answer: Privacy and data protection rules.
3. Does a creation date equal the site launch date?

   Answer: No. It records the domain registration.

## References

- [RFC 3912 — WHOIS protocol specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF. Accessed 2026-11-27.
- [RFC 7484 — Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc7484) — IETF. Accessed 2026-11-27.
- [RFC 5731 — Extensible Provisioning Protocol (EPP) domain name mapping](https://www.rfc-editor.org/rfc/rfc5731) — IETF. Accessed 2026-11-27.
- [RFC 5737 — IPv4 Address Blocks Reserved for Documentation](https://www.rfc-editor.org/rfc/rfc5737) — IETF. Accessed 2026-11-27.
- [RFC 5398 — Autonomous System (AS) Number Reservation for Documentation Use](https://www.rfc-editor.org/rfc/rfc5398) — IETF. Accessed 2026-11-27.
- [ICANN — Registration Data Lookup](https://lookup.icann.org/) — ICANN. Accessed 2026-11-27.
- [RIPE NCC — WHOIS documentation](https://www.ripe.net/manage-ips-and-asns/db/support/documentation/ripe-database-documentation/) — RIPE NCC. Accessed 2026-11-27.
- [Linux man page — whois(1)](https://man7.org/linux/man-pages/man1/whois.1.html) — Linux man-pages project. Accessed 2026-11-27.
