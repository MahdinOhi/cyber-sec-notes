---
title: "RFC 1035 — Domain Names: Implementation and Specification"
module: References and Resources
category: Documentation
resource_type: rfc
difficulty: intermediate
status: ACTIVE
last_verified: 2026-11-27
tags:
  - rfc
  - dns
  - domain-names
  - internet-standard
  - name-resolution
url: https://www.rfc-editor.org/rfc/rfc1035
related_modules:
  - 01-Networking-Fundamentals
  - 03-Network-Security
---

# RFC 1035 — Domain Names: Implementation and Specification

> [!info]+ Key idea
>
> RFC 1035 defines how DNS stores and transmits domain name data: resource record formats, message layout, zone files, and the behavior of name servers and resolvers. It is the implementation companion to the conceptual RFC 1034.

## Verified identification

The following metadata was verified from the RFC Editor info page and the RFC text on 2026-11-27.

| Field | Verified value |
|---|---|
| RFC number | 1035 |
| Exact title | Domain names - implementation and specification |
| Publication date | November 1987 |
| Author | P. Mockapetris |
| Standardization status | Internet Standard (STD 13) |
| Obsoletes | RFC 882, RFC 883, RFC 973 |
| Updated by | RFC 1101, 1183, 1348, 1876, 1982, 1995, 1996, 2065, 2136, 2137, 2181, 2308, 2535, 2673, 2845, 3425, 3658, 4033, 4034, 4035, 4343, 5936, 5966, 6604, 7766, 8482, 8490, 8767, 9619 |
| Official text | https://www.rfc-editor.org/rfc/rfc1035 |
| Official info page | https://www.rfc-editor.org/info/rfc1035 |

> [!important]+ A heavily updated standard
>
> The update list is unusually long. DNS security extensions, dynamic update, internationalized names, and transport changes all modified this base document. Never cite RFC 1035 by itself for DNSSEC or for modern DNS-over-TCP behavior. The related notes in this vault should point to the specific updating RFC.

## Why this RFC exists

The Domain Name System was introduced to replace a centrally maintained host table with a distributed database. RFC 1035 assumes the reader already knows the concepts from RFC 1034, called "Domain Names - Concepts and Facilities." Where RFC 1034 explains what the domain space means, RFC 1035 explains how to build software that uses it.

The text begins with a status section that distinguishes official protocol parts from experimental or obsolete features. Standard queries, responses, and Internet-class resource record formats are official. Several record types in the document are explicitly marked experimental or obsolete. That warning is still useful: when reading old zone files, a record type appearing here may no longer be recommended.

The document is organized around four audiences: implementers of name servers, implementers of resolvers, operators who maintain master files, and developers who add mail support. Understanding which part applies to a task makes the document much easier to read.

## The components of DNS

DNS separates two roles. A name server holds authoritative data for zones and answers queries. A resolver accepts requests from user programs, asks name servers, and uses a cache to avoid repeated work.

A zone is the complete database for a pruned subtree of the domain space. Data in a zone is authoritative. A primary server reads master files from local storage. Secondary servers obtain zones from the primary using zone transfer. The document requires every zone to be supported by more than one name server.

Caching is the second kind of data. A resolver stores answers it learned earlier and discards them after a timeout. Caching improves performance but can return stale data, which is why time-to-live values matter.

```mermaid
flowchart TD
  A["User program sends query to resolver"] --> B{"Resolver cache has answer"}
  B -->|Yes| C["Resolver returns cached answer"]
  B -->|No| D["Resolver queries a known name server"]
  D --> E{"Name server is authoritative"}
  E -->|Yes| F["Name server returns authoritative answer"]
  E -->|No| G["Name server returns referral to another server"]
  G --> D
  F --> H["Resolver caches answer and returns it"]
```

The diagram shows why resolution can take several network accesses. A resolver starts with at least one known name server and follows referrals until it reaches an authoritative source. This referral process is the practical reason a domain can be delegated to different organizations.

## Resource records

Every resource record, abbreviated RR, has the same top-level format.

| Field | Size | Meaning |
|---|---|---|
| NAME | Variable | Owner name of the node the record belongs to. |
| TYPE | 16 bits | Record type code, for example A, NS, or MX. |
| CLASS | 16 bits | Class code, normally IN for Internet. |
| TTL | 32 bits | Seconds the record may be cached. Zero means do not cache. |
| RDLENGTH | 16 bits | Length of RDATA in octets. |
| RDATA | Variable | Type-specific data. |

Common TYPE values in RFC 1035 include A (1, host address), NS (2, authoritative name server), CNAME (5, canonical name), SOA (6, start of authority), PTR (12, domain name pointer), HINFO (13, host information), MX (15, mail exchange), and TXT (16, text strings). The document also defines MD, MF, MB, MG, MINFO, MR, NULL, and WKS, several of which are marked obsolete or experimental.

CLASS values are IN (1, Internet), CS (2, CSNET, obsolete), CH (3, CHAOS), and HS (4, Hesiod). QTYPE and QCLASS values used in queries are supersets of the record values. QTYPE adds AXFR (252, full zone transfer), MAILB (253), MAILA (254, obsolete), and the wildcard 255.

The SOA record deserves special attention. Its fields are MNAME, RNAME, SERIAL, REFRESH, RETRY, EXPIRE, and MINIMUM, all in seconds where applicable. MINIMUM acts as a lower bound on TTL for records exported from the zone. SERIAL should be compared using sequence space arithmetic because it wraps.

## Message format and compression

A DNS message has a header, a question section, an answer section, an authority section, and an additional section. The header contains an identifier, flags, and four counts. RFC 1035 defines the flag bits that control recursion, indicate authoritative answers, and report truncation.

Domain names in messages are stored as a sequence of labels. Each label is one length octet followed by that many octets of data. A zero length byte terminates the name. Labels are limited to 63 octets, and a full name is limited to 255 octets.

Message compression is a clever optimization. Because names often repeat, a label sequence can be replaced by a pointer to an earlier occurrence. A pointer is a two-octet value whose leading bits are 11. This keeps messages small but makes parsing trickier, because a parser must follow pointers safely and avoid loops.

Size limits stated in the document are worth memorizing:

- Labels: 63 octets or less.
- Names: 255 octets or less.
- TTL: positive values of a signed 32-bit number.
- UDP messages: 512 octets or less.

The 512-octet UDP limit shaped DNS for decades. Later extension mechanisms raised effective sizes, which is one of the areas covered by updating RFCs.

## Transport behavior

Section 4.2 defines UDP and TCP usage. Queries over UDP are simple request and response exchanges. A response that exceeds the UDP limit is truncated and the TC flag is set, so the resolver may retry over TCP. Zone transfers use TCP because they need a reliable stream.

The practical split is still visible today: small queries use [[RFC-768-UDP]], and large transfers or large responses use [[RFC-793-TCP]]. Modern DNS-over-TLS and DNS-over-HTTPS are later developments and are not described in this RFC.

## Master files and zone maintenance

Master files are text representations of zones. RFC 1035 defines their syntax, including the use of `@` for the current origin and parentheses for line continuation. Each resource record line begins with an owner name, followed by optional TTL and class, then type and RDATA.

A primary server reads the master file. Secondary servers periodically check the serial number and perform a zone transfer when the serial increases. The refresh, retry, and expire values in the SOA record control this schedule. An operator who edits a zone but forgets to increment the serial will find that secondaries never pick up the change. That is one of the most common operational mistakes in DNS.

## Practical observation

The commands below use a local or authorized resolver and show the structures described in the RFC.

```bash
# Query a record and show the answer section
dig +short A example.com

# Trace delegation from the root down
dig +trace example.com

# Query a specific record type directly
dig MX example.com

# Inspect the SOA record serial and timers
dig SOA example.com
```

The `dig` output separates the question, answer, authority, and additional sections. Compare them with the message layout in the RFC. The `+trace` option performs iterative resolution and makes the referral process visible.

In Wireshark, the display filter `dns` shows queries and responses, and `dns.qry.type == 15` selects MX queries. These filters appear in `15-References-and-Resources/Cheat-Sheets/DNS-Cheat-Sheet.md`.

## Resolver implementation details

Section 7 of RFC 1035 describes resolver behavior in four steps. First, the resolver transforms a user request into a query. Second, it sends the query to a name server. Third, it processes the response. Fourth, it uses the cache. The resolver must decide when to use cached data, when to contact a server, and how to handle a referral.

A resolver starts with knowledge of at least one name server. If that server is not authoritative for the requested name, it returns a referral that names other servers. The resolver follows referrals until it obtains an answer or determines that the name does not exist. A negative answer may also be cached, which reduces traffic for repeated queries about the same missing name.

The document notes that stub resolvers can act as front ends to recursive servers. This is the architecture used by most end devices today: a small local resolver forwards queries to a recursive resolver operated by a network provider. Recognizing this model helps when reading modern DNS configuration files, because options such as recursion desired and recursion available map directly to the flag bits defined here.

## Inverse mapping and the IN-ADDR.ARPA domain

Section 3.5 defines a special domain for mapping internet addresses back to host names. The domain begins at IN-ADDR.ARPA and has one label per octet of an IPv4 address, written in reverse order. The address 10.2.0.52 maps to the name 52.0.2.10.IN-ADDR.ARPA.

Reversing the octets allows zones to be delegated on network boundaries. A zone at 10.IN-ADDR.ARPA can hold data for one network while 26.IN-ADDR.ARPA holds data for another. PTR records at full address nodes point back to primary host names in the normal domain space. Network nodes hold pointers for gateways attached to that network.

This mechanism is still used for reverse DNS lookups. It is also a reminder that DNS data is a tree, and the tree can be organized around addresses as well as names. The same section explains why reverse mapping cannot be guaranteed by an ordinary forward lookup: the two namespaces are separate delegations.

## Mail support

Section 8 describes how DNS supports mail. The MX record identifies a host willing to act as a mail exchange for an owner name, and the preference value selects among several exchanges, with lower values preferred. The document states that MX records cause additional section processing to locate address records for the exchange host.

Older record types MD and MF are marked obsolete in RFC 1035 and should be rejected or converted to MX records when found in master files. This is a concrete example of the warning in the status section: not every definition in an old RFC is still recommended. When studying mail security in `07-Web-Security/` or identity topics in `11-Identity-and-Access-Management/`, use current MX guidance rather than the obsolete types.

## Security considerations

RFC 1035 was written before DNS security was a primary concern. Its cache model, UDP transport, and lack of authentication enable several attack classes studied in `03-Network-Security/`:

- Cache poisoning inserts false records into a resolver cache.
- Spoofed responses exploit predictable transaction identifiers.
- Zone transfers can expose the full zone if not restricted.
- Reflection and amplification abuse open resolvers.

DNSSEC was developed later and is specified in a set of updating RFCs, including RFC 4033, RFC 4034, and RFC 4035, all of which appear in the verified update list. Never describe DNSSEC as a feature of RFC 1035 itself.

## Relationship to other RFCs

RFC 1035 obsoletes RFC 882, RFC 883, and RFC 973, and it depends on the concepts in RFC 1034. It is updated by the long list recorded in the identification table. Within this vault, compare [[RFC-768-UDP]] for the query transport and [[RFC-9110-HTTP-Semantics]] for the later application protocols that rely on DNS names. The metadata automation in [[Parse-RFC-Metadata]] demonstrates how the update list was retrieved.

## Limitations and common misconceptions

- This is an implementation specification, not an introduction. Read RFC 1034 first if the domain concept is new.
- Many record types in it are obsolete or experimental. Check modern registries before using them.
- The classful and 512-octet assumptions are historical in part. Later RFCs change them.
- DNS maps names to data; it does not by itself authenticate that data.

## Related vault notes

- `01-Networking-Fundamentals/`: name resolution, addressing, and transport protocols.
- `03-Network-Security/`: DNS poisoning, tunneling, and resolver hardening.
- `15-References-and-Resources/Cheat-Sheets/DNS-Cheat-Sheet.md`: command and filter reference.

## References

- [RFC 1035: Domain names - implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — RFC Editor, November 1987. Accessed 2026-11-27.
- [RFC 1035 info page](https://www.rfc-editor.org/info/rfc1035) — RFC Editor, status and update relationships. Accessed 2026-11-27.
- [RFC Editor home](https://www.rfc-editor.org/) — IETF. Accessed 2026-11-27.
