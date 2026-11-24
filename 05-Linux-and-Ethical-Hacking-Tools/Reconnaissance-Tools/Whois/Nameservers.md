---
title: Nameservers in Registration Data
aliases:
  - Name Server Records WHOIS
  - RDAP Nameserver Object
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - whois
  - dns
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# Nameservers in Registration Data

> [!info]+ Key idea
>
> Name server information in registration data identifies the authoritative DNS servers delegated for a domain, and RDAP models this as a first-class nameserver object with optional addresses and embedded entities, while WHOIS prints names as plain text with format varying by registry.

## Why name servers matter in recon

A name server is a server that holds the authoritative DNS records for a zone. When a registration record lists name servers, it tells you where the domain's DNS is hosted. That is useful in several ways. It can reveal the DNS provider, which is often a cloud or hosting company. It can connect multiple domains that use the same name server, suggesting common administration. It can expose a misconfiguration, such as a name server that no longer exists. And it tells you where to look if you want to understand the DNS side of an asset.

Name server data is also one of the fields least affected by privacy redaction, because it is operational infrastructure rather than personal contact information. That makes it one of the more reliable pieces of registration data available to a researcher.

## Delegation and glue records

Registration creates a delegation in the parent zone. For `example.com`, the `.com` zone contains records naming the authoritative servers for `example.com`. These are NS records. A subtlety arises when a name server's own hostname is inside the zone it serves, for example `ns1.example.com` serving `example.com`. A resolver needs the address of `ns1.example.com` to query it, but that address lives inside the very zone the server serves. To break this circular dependency, the parent zone includes address records alongside the NS record. These are glue records.

Glue records appear in registration data when the registry requires or records them. In WHOIS output they may appear as lines with a name server name followed by an IP address. In RDAP, the nameserver object may carry an `ipAddresses` member with `v4` and `v6` arrays. Understanding glue helps you interpret why an address appears attached to a name server rather than to a host you discovered elsewhere.

```text
Name Server: NS1.EXAMPLE.COM
Name Server: NS2.EXAMPLE.COM
```

This illustrative WHOIS fragment shows two name server names. It is fabricated for learning. Real output may include addresses, may lowercase or uppercase names, and may list more servers.

## WHOIS representation

In WHOIS text, name servers usually appear as repeated `Name Server:` lines. The format is not standardized by RFC 3912, so layout differs between registries and registrars. Some records list only names; others include addresses. A capable client may follow a referral to the registrar to obtain the full list, especially for thin registries. Because the output is unstructured, automated extraction must handle variations in spacing, case, and trailing dots.

Manual reading is straightforward: look for the name server lines and compare them with what DNS reports. A discrepancy between registration data and live DNS can indicate a recent change that has not propagated, or an error in the registration.

## RDAP representation

RFC 9083 defines a nameserver object class. A nameserver object always has an `objectClassName` of `nameserver` and an `ldhName`, which is the letters-digits-hyphen form of the DNS name. It may include a `unicodeName` for internationalized names, `ipAddresses` with IPv4 and IPv6 arrays, `status`, `remarks`, `links`, `port43`, `events`, and embedded `entities` representing parties responsible for the name server.

```json
{
  "objectClassName": "nameserver",
  "ldhName": "ns1.example.com",
  "ipAddresses": {
    "v4": ["192.0.2.53"],
    "v6": ["2001:db8::53"]
  },
  "status": ["active"]
}
```

This illustrative object is fabricated for learning. It shows the core fields: an object class, the name, optional addresses, and a status. Real responses may omit addresses, especially when the name server is outside the zone and no glue is needed. RFC 9083 explicitly notes that registries differ in whether name servers are first-class objects or merely attributes of a domain, and clients must handle minimal nameserver objects with only an `ldhName`.

A domain object in RDAP references its name servers through a `nameservers` array. The same name server may therefore appear both as a simple embedded object and as a first-class object queryable through the `/nameserver/<name>` path defined by RFC 9082.

## Distinguishing registered name servers from DNS reality

This is the most important interpretive point. Registration data records what was submitted to the registry. Live DNS records what is currently served. They can differ because a change was submitted but not yet reflected, because the authoritative server is misconfigured, or because the registration data is stale.

To compare, query the parent zone for NS records and the name server itself for its records:

```bash
dig +short NS example.com
dig +short A ns1.example.com
```

Purpose: check live NS delegation and a name server address. Syntax: `dig +short <type> <name>`. Required privileges: none. Expected output: name server names from the first command and an address from the second. Common errors: no answer if the name is not configured, or a trailing-dot mismatch. Security implications: these queries touch DNS infrastructure for the domain, so use an authorized domain. Verification: compare the results with the registration record.

A name server listed in registration data that does not resolve is a finding worth noting: it may indicate a configuration problem. A live name server not listed in registration data is more serious, because the delegation would not normally point to it; verify carefully before drawing conclusions.

## Correlation and infrastructure mapping

Shared name servers are a common correlation signal. If many domains use the same set of name servers, they may be administered by the same party or hosted by the same provider. This is stronger than shared registrar but still not proof of common ownership, because a single provider serves many unrelated customers. The graph model in Amass, described in [[Asset-Relationships]], is a good way to see whether several weak signals converge.

Name server names can also reveal hosting. A name server under a cloud provider's domain indicates managed DNS. A name server under the target's own domain suggests self-hosted DNS and may point to infrastructure worth mapping. Treat all of this as a lead rather than a conclusion.

## Security implications

Name server data matters for security operations. An unexpected change in delegated name servers can indicate a registrar account compromise or a domain hijacking attempt, because control of DNS delegation is a powerful position. Defenders monitor their own registration data for such changes. In an assessment, note the name servers as part of the asset profile but do not attempt to modify anything.

DNS itself has security considerations beyond the scope of this note; foundational material lives in `01-Networking-Fundamentals/`. Relevant practical topics in this domain include DNS resolution behaviour in [[DNS-Resolution-Amass]] and [[DNS-Integration]].

## Troubleshooting name server data

If a record lists no name servers, check whether you are looking at the registry or the registrar and whether a referral should be followed. If an RDAP nameserver object contains only an `ldhName`, that is normal; many registries do not publish addresses. If a name in the record does not resolve, confirm with `dig` and consider whether the record is stale. If the name contains non-ASCII characters, expect an A-label form beginning with `xn--` rather than Unicode. Registration data can lag behind live DNS, so prefer live DNS when the question is "what is actually in use now."

## Summary

Name server information in registration data identifies the authoritative DNS delegation for a domain. WHOIS prints names as unstructured text; RDAP models them as nameserver objects with an `ldhName`, optional addresses, status, and embedded entities. Glue records explain why an address may appear with a name server inside its own zone. Registration data and live DNS can disagree, so compare them with `dig`. Shared name servers are useful but weak correlation signals, and unexpected changes are a defensive red flag. Use the data as infrastructure evidence, not as proof of ownership.

## Worked example: comparing registered and live name servers

This exercise makes the difference between registration data and DNS reality concrete. Use a domain you control and a resolver you trust.

First extract the registered names from a WHOIS record:

```bash
whois example.com | grep -i 'name server'
```

Purpose: list name servers as recorded in registration data. Expected output: one or more name server names. Common errors: a referral-only record, or names shown with trailing dots or addresses.

Next query live DNS for the delegation:

```bash
dig +short NS example.com
```

Purpose: list name servers currently returned by DNS. Expected output: name server names from the authoritative delegation. Comparison: if the two lists match, the registration is current. If they differ, determine which changed and when. A recent change may not have propagated; an old registration may be stale. Record both with timestamps.

Then check glue. If a name server is a subdomain of the zone it serves, query its address:

```bash
dig +short A ns1.example.com
```

Purpose: confirm an address exists for a possibly in-bailiwick name server. Expected output: an address, or no answer if glue or the record is missing. If the name server is inside its own zone and no address can be found, the delegation is broken, which is a real configuration problem worth noting.

Finally, inspect the equivalent RDAP nameserver objects as described in [[RDAP]]. A nameserver object may contain an `ipAddresses` member with IPv4 and IPv6 arrays, but many registries omit it. An object with only an `ldhName` is normal, not an error. This comparison shows why the structured form helps automation but does not add information the registry did not publish.

## Name server changes as a security signal

Because control of DNS delegation is powerful, an unexpected change in name servers can indicate a registrar account compromise or a domain hijacking attempt. Defenders monitor their own records for such changes. A subtle version of the problem occurs when only one of several name servers changes, which can be missed by casual review. Comparing the full set at regular intervals is a cheap and effective control.

From the reconnaissance side, note the name servers as part of the asset profile. Do not attempt to modify anything. A change you observe is a fact to record, not an invitation to act.

## Common mistakes and misconceptions

A frequent mistake is assuming registration data and live DNS must agree. They can differ because of propagation, stale records, or errors. Record both rather than choosing one.

Another misconception is that a name server address in a record identifies a host you can then scan. It identifies where DNS is served; scanning it is a separate activity requiring its own authorization.

A third mistake is expecting RDAP nameserver objects to always include addresses. Many do not. The minimal object with a single name is valid per RFC 9083.

## Knowledge check

1. What does an NS record do? Answer: delegates a zone to named authoritative servers.
2. Why are glue records needed? Answer: to break the circular dependency when a name server is inside its own zone.
3. What does a nameserver object always contain? Answer: an objectClassName and an ldhName.
4. Why might registration and live DNS disagree? Answer: propagation, stale data, or configuration errors.
5. Why are name server changes security-relevant? Answer: control of delegation is powerful and changes may indicate account compromise.

## Key terms and study notes

Authoritative server: a DNS server that holds the actual records for a zone.
Delegation: the NS records in the parent zone pointing to a zone's servers.
NS record: the DNS record type that names a delegated server.
Glue record: an address record in the parent zone for a name server inside the delegated zone.
In bailiwick: describing a name server whose name lies within the zone it serves.
ldhName: the letters-digits-hyphen form of a DNS name used in RDAP.
unicodeName: the Unicode form of an internationalized DNS name.
ipAddresses: an RDAP member holding IPv4 and IPv6 addresses for a name server.
First-class object: an object that can be queried directly, as RDAP nameservers can be.
Embedded object: an object included inside another, such as a nameserver inside a domain response.
Status: an array of strings describing an object's state.
Port43: a member naming the legacy WHOIS server for an object.

Name servers are one of the more reliable fields in registration data because they are operational infrastructure rather than personal contact information. They are also a good example of the difference between an administrative record and a live system: the registry stores what was submitted, while DNS serves what is currently configured. When those differ, both facts are useful with timestamps attached.

RDAP models nameservers as objects that may be queried directly or embedded in a domain response. RFC 9083 deliberately accommodates registries with different data models, so a minimal object with only an ldhName is valid. Do not treat a sparse object as a failure. Where addresses are present, they often reflect glue rather than a complete picture of the server's configuration.

For defensive work, monitor changes to the set of name servers for domains you own. A change in delegation is significant because control of DNS is powerful. A subtle change affecting only one server in a set is easy to miss, so compare complete sets at regular intervals.

## Quick reference: name server checks

| Check | Command idea | Meaning |
|---|---|---|
| Registered names | whois domain filtered for name server lines | What was submitted to the registry |
| Delegated names | dig +short NS domain | What parent-zone DNS currently says |
| Address of in-zone server | dig +short A ns1.domain | Whether glue or the record resolves |
| RDAP nameserver object | Query /nameserver/name | Structured view of the registered object |
| Wildcard status | dig random name | Whether arbitrary names resolve |

Running these five checks gives a complete picture of the delegation from both the administrative and technical sides. Agreement is reassuring; disagreement is informative and should be recorded with timestamps. A registry record that lags live DNS usually reflects a recent change propagating. A live DNS answer that contradicts an old registry record may indicate stale registration data.

## Final note

Name server data is most valuable when you treat it as one view of a delegation rather than the whole truth. Compare it with live DNS, record both with timestamps, and describe any difference as an observation to investigate rather than an error to dismiss.

## References

- [RFC 9083: JSON Responses for RDAP](https://www.rfc-editor.org/rfc/rfc9083) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
- [RFC 1035: Domain Names - Implementation and Specification](https://www.rfc-editor.org/rfc/rfc1035) — P. Mockapetris, IETF, November 1987. Accessed 2026-11-25.
- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — L. Daigle, IETF, September 2004. Accessed 2026-11-25.
- [RFC 5890: Internationalized Domain Names for Applications](https://www.rfc-editor.org/rfc/rfc5890) — J. Klensin, IETF, August 2010. Accessed 2026-11-25.
- [ICANN: Glue Records](https://www.icann.org/resources/pages/glue-2016-08-05-en) — ICANN, current. Accessed 2026-11-25.
- [ISC BIND 9 Administrator Reference Manual](https://bind9.readthedocs.io/) — Internet Systems Consortium, current. Accessed 2026-11-25.
