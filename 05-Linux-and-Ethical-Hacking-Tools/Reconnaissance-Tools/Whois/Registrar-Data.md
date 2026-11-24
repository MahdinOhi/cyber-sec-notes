---
title: Registrar Data
aliases:
  - Registrar Information in WHOIS and RDAP
  - Sponsoring Registrar
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - whois
  - rdap
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Registrar Data

> [!info]+ Key idea
>
> Registrar data identifies the registrar that sponsors a domain, its IANA identifier, abuse contact, and WHOIS or RDAP service endpoints, and it appears in WHOIS text and in RDAP as entity objects with registrar roles, shaped by whether the registry is thin or thick.

## What registrar data is

A registrar is the accredited organization through which a registrant obtains a domain name. Registration records identify the sponsoring registrar, which is the registrar currently responsible for the registration in the registry. This information is useful in reconnaissance for several reasons. It tells you where to query for fuller data in a thin-registry model. It reveals the registrar's abuse contact, which matters for incident reporting. It can help correlate multiple domains that use the same registrar, though this is a weak signal because registrars serve millions of domains.

Registrar data must be distinguished from registrant data. The registrar is the service provider; the registrant is the party that registered the domain. Confusing the two leads to incorrect conclusions about who controls an asset. Modern privacy practices mean that registrant data is usually redacted, while registrar data is generally published because a registrar is an organization offering a public service rather than a private individual.

## Where registrar data appears

In a legacy WHOIS record, registrar information typically appears as fields such as Registrar, Registrar IANA ID, Registrar WHOIS Server, and Registrar Abuse Contact Email. The exact names vary by registry. In thin registries, the registry's WHOIS server returns a short record with a referral to the registrar's server, which holds the fuller details. In thick registries, the registry holds more complete data itself.

In RDAP, registrar information is modelled as an entity object with a role of `registrar`. The entity may carry a `publicIds` array containing an IANA Registrar ID, a jCard with contact information, a `port43` member naming the legacy WHOIS server, and links to related resources. The domain object itself references the registrar through its entities array. This unified model is one of the improvements brought by RFC 9083.

```json
{
  "objectClassName": "entity",
  "handle": "9999",
  "roles": ["registrar"],
  "publicIds": [
    { "type": "IANA Registrar ID", "identifier": "9999" }
  ],
  "vcardArray": [
    "vcard",
    [
      ["version", {}, "text", "4.0"],
      ["fn", {}, "text", "Example Registrar, Inc."],
      ["email", {}, "text", "abuse@example-registrar.test"]
    ]
  ],
  "port43": "whois.example-registrar.test"
}
```

This illustrative entity is fabricated for learning. It shows the shape of a registrar entity: a handle, a registrar role, an IANA registrar ID, a jCard with a name and email, and the legacy WHOIS server. Real responses include additional fields and may redact contact details. The email is a placeholder, not a real address.

## The IANA Registrar ID

IANA assigns a unique numeric identifier to each accredited registrar. This identifier is stable and is used in both WHOIS and RDAP, where it appears as a public identifier of type IANA Registrar ID. It is a more reliable correlation key than the registrar's display name, which can change through rebranding or acquisition. When comparing records across sources, prefer the ID over the name.

The list of accredited registrars and their identifiers is published by IANA and ICANN. It is a public registry, which means you can validate that a registrar ID corresponds to a real accredited organization. Treat the existence of an ID as a fact about accreditation, not as a quality judgment.

## Referrals and server endpoints

A registration record often points to another server for more information. WHOIS referrals are plain text lines naming a server, and a capable client follows them automatically. RDAP instead uses links with relationship types such as `related` or `self`, and a `port43` member that names the legacy WHOIS server. Because WHOIS has no URI scheme, `port43` is a hostname rather than a URL.

Server endpoints matter operationally. If you query the wrong RDAP server, you may get a 404 or an incomplete answer. The IANA bootstrap registry, described in [[RDAP]], tells you which server is authoritative for a top-level domain. For WHOIS, clients rely on a built-in or maintained server list and referral handling, as covered in [[Command-Line-Usage]].

## Abuse contacts and responsible reporting

Registrar records commonly include an abuse contact email or phone number. This exists so that people can report malicious domains, phishing, or compromised registrations to the party able to act. In an authorized assessment, you might use such a contact when coordinating about infrastructure, but it is not a channel for casually probing or reporting every suspicious observation.

Use abuse contacts responsibly. Provide factual information, avoid accusations, and do not send test messages that could be mistaken for real abuse. Never use them to request disclosure of redacted registrant data without a lawful basis; a registrar will not reveal personal data simply because someone asks.

## Correlation value and its limits

Analysts sometimes try to link domains by shared registrar, shared registrar ID, or shared abuse contact. This can be a useful lead when combined with other evidence such as shared name servers, certificates, or address blocks. On its own it is weak: large registrars serve enormous numbers of unrelated domains, so a shared registrar is expected by chance.

The graph model in Amass, described in [[Asset-Relationships]], handles this kind of weak signal better than a flat list because it lets you see when several weak indicators converge on the same cluster. Even then, correlation is not proof of common ownership or control. State it as an observation, not a conclusion.

## Privacy and ethical considerations

Registrar data is organizational rather than personal, so it is less sensitive than registrant contact details. Even so, abuse contacts are individuals who receive unsolicited reports, and you should not harvest them for messaging campaigns. Bulk collection of registration records is restricted by most registry and registrar terms of service. Query only the domains within your authorized scope and use the data for legitimate operational or assessment purposes.

> [!note]+ Redaction still applies
>
> Some registrar records include individual contact names in technical or administrative roles. These may be redacted just as registrant details are. If a field is hidden, accept the redaction; do not try to reconstruct personal data from other sources.

## Troubleshooting registrar data

If a WHOIS record shows only a registrar name and no contact details, you may be seeing a thin registry response; follow the referral to the registrar's server. If an RDAP response lacks a registrar entity, check whether the server is the registry or the registrar and whether it omits optional members, which RFC 9083 permits. If a registrar ID looks unfamiliar, verify it against IANA's published list. If an abuse contact is missing, the registrar may have redacted it or the registry may not publish it; use the registrar's published channel instead of guessing an address.

## Defensive applications

Organizations can monitor their own registrar data to detect changes in sponsorship, which may indicate an unauthorized transfer. Registrar-lock status codes, discussed in [[Registration-Dates]] and status fields, are relevant here. Keeping accurate, current registrar data also ensures that abuse reports and renewal notices reach the right party. From a threat-intelligence perspective, tracking how attackers shift registrars can be useful, but it must be done within lawful and terms-of-service boundaries.

## Summary

Registrar data identifies the sponsoring registrar, its IANA ID, abuse contact, and service endpoints. In WHOIS it appears as text fields and referrals, especially in thin registries; in RDAP it appears as an entity with a registrar role, public IDs, jCard contact data, and a port43 reference. The IANA ID is the most reliable correlation key, but shared registrars are weak evidence of common control. Use abuse contacts responsibly, respect redaction and terms of service, and combine registrar data with other signals before drawing conclusions.

## Worked example: from a WHOIS field to an RDAP entity

This exercise shows the same registrar fact in both protocols. Query a domain you own with `whois` and look for lines naming the registrar and its IANA identifier:

```bash
whois example.com | grep -iE 'registrar|iana id|abuse'
```

Purpose: extract registrar-related fields from a saved-style query. Expected output: lines with registrar name, IANA ID, and possibly an abuse contact. Common errors: different field labels in other registries, or a referral-only response. Verification: compare with the full record.

Now fetch the RDAP response for the same domain using the method in [[RDAP]] and look for an entity whose roles include `registrar`:

```python
import json
from pathlib import Path

with Path("rdap-domain.json").open(encoding="utf-8") as handle:
    data = json.load(handle)

for entity in data.get("entities", []):
    if "registrar" in entity.get("roles", []):
        print("Handle:", entity.get("handle"))
        print("Port 43:", entity.get("port43"))
        for identifier in entity.get("publicIds", []):
            print(identifier.get("type"), identifier.get("identifier"))
```

Purpose: extract registrar entity details from an RDAP domain response. Prerequisites: Python 3.11 or newer and a saved RDAP response. Expected output: a handle, a legacy WHOIS server, and public identifiers. Common errors: no registrar entity because the server omits it, or a different structure. Verification: compare the IANA ID with the WHOIS field.

The comparison is instructive. WHOIS gives you labelled text that may require following a referral. RDAP gives you a typed entity with roles and identifiers. Both carry the same underlying fact about which registrar sponsors the domain, but only one is straightforward to automate. Record the source you used, because a thin-registry WHOIS record may be incomplete while the RDAP response comes from a different operator.

## Abuse contacts in practice

An abuse contact exists so that people can report malicious activity involving a domain to the party able to act. In an authorized assessment you might use one to coordinate about infrastructure, but you should not send casual reports about every suspicious observation. Provide factual details, avoid accusations, and never request disclosure of redacted personal data through this channel. A registrar will not reveal registrant identity simply because someone asks; doing so would breach privacy obligations.

Treat abuse addresses as operational endpoints, not as targets for data collection. Bulk harvesting them is restricted by most terms of service and serves little legitimate purpose in asset discovery.

## Common mistakes and misconceptions

One mistake is treating the registrar as the owner. It is the service provider. Registrant data is the field that would describe the party that registered the name, and it is usually redacted.

Another misconception is that a shared registrar implies common ownership. Large registrars serve millions of unrelated domains, so a shared registrar is expected by chance. Look for converging signals such as shared name servers and address blocks before suggesting a relationship.

A third mistake is copying registrar names from an old tutorial. Registrars merge and rebrand, so the IANA ID is the more stable identifier.

## Knowledge check

1. What is the sponsoring registrar? Answer: the registrar currently responsible for the registration in the registry.
2. What is an IANA Registrar ID used for? Answer: a stable identifier for an accredited registrar.
3. What does a port43 member contain? Answer: a hostname for the legacy WHOIS service, not a URL.
4. Why is shared registrar weak evidence? Answer: large registrars serve many unrelated customers.
5. What is an abuse contact for? Answer: reporting malicious activity to the party able to act.

## Key terms and study notes

Sponsoring registrar: the registrar currently responsible for a registration in the registry.
IANA Registrar ID: a stable numeric identifier assigned to an accredited registrar.
Accreditation: formal recognition by ICANN that a registrar may sell gTLD registrations.
Abuse contact: an address designated for reports about malicious use of a domain.
Referral: a response directing a client to another server for fuller data.
Thin registry: a registry that stores minimal data and refers queries to the registrar.
Thick registry: a registry that stores the full registration record.
Entity: the RDAP object class representing an organization, person, or role.
Role: a value such as registrar or registrant describing an entity's relationship to an object.
publicIds: an RDAP member holding identifiers such as an IANA Registrar ID.
port43: a member naming the legacy WHOIS server associated with an object.
jCard: the JSON representation of vCard used for contact information in RDAP.

Registrar data is organizational and therefore more available than registrant data, but it is still not proof of ownership. The registrar is a service provider that may serve millions of domains. A shared registrar is expected by chance and should never be treated as a strong correlation signal on its own. Combine it with shared name servers, certificates, or address blocks before suggesting any relationship.

The IANA Registrar ID is the most reliable field for comparison because names change through rebranding and acquisition. When you record a registrar from a WHOIS record, capture the ID as well. When you read an RDAP entity, look for a publicIds entry of type IANA Registrar ID. This small discipline makes later correlation much more trustworthy.

Abuse contacts deserve careful handling. They exist so that genuine problems can be reported to the party able to act. Use them factually and sparingly, and never as a channel for requesting redacted personal data or as targets for unsolicited messages.

## Quick reference: registrar fields

| Field | Where it appears | Interpretation |
|---|---|---|
| Registrar name | WHOIS text, RDAP entity jCard | The sponsoring service provider |
| IANA Registrar ID | WHOIS text, RDAP publicIds | Stable identifier for comparison |
| Registrar WHOIS server | WHOIS text, RDAP port43 | Hostname for legacy port 43 queries |
| Abuse contact | WHOIS text, RDAP jCard | Channel for reporting misuse |
| Referral | WHOIS text | Pointer to a server with fuller data |

Capture these five fields whenever you query a domain, because together they tell you where the record came from and where to ask follow-up questions. The IANA ID is the most stable for correlation, while the name is the most readable for a human. Keep both. If a record is referral-only, following it is the difference between an incomplete answer and a complete one.

## Final note

Registrar data tells you who sponsors a registration and where to ask fuller questions. It does not tell you who really controls the domain. Keep the registrar and registrant roles distinct in every note and report, and the rest of the registration picture will stay clear.

## References

- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — L. Daigle, IETF, September 2004. Accessed 2026-11-25.
- [RFC 9083: JSON Responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
- [IANA Registrar ID Registry](https://www.iana.org/assignments/registrar-ids/registrar-ids.xhtml) — IANA, current. Accessed 2026-11-25.
- [ICANN: Accredited Registrars](https://www.icann.org/registrar-reports/accredited-list.html) — ICANN, current. Accessed 2026-11-25.
- [RFC 7095: jCard: The JSON Format for vCard](https://www.rfc-editor.org/rfc/rfc7095) — P. Saint-Andre, IETF, October 2013. Accessed 2026-11-25.
- [RFC 7484: Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — M. Blanchet, IETF, March 2015. Accessed 2026-11-25.
