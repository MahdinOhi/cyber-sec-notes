---
title: WHOIS
aliases:
  - WHOIS Protocol
  - WHOIS Lookup
tags:
  - osint
  - domain
  - registration
  - protocol
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
---

# WHOIS

> [!info]+ Key idea
>
> WHOIS is a simple text protocol that returns registration records for a domain, IP block, or autonomous system. It is still widely used, but its output is unstandardised and often redacted, so every field needs verification.

This note explains where WHOIS came from, how the protocol works, and how to read its output carefully. All examples use owned or reserved domains. The note does not present captured output as fact.

## Fundamentals

### Definition and origin

WHOIS is a query and response protocol. A client sends a short text string to a server, and the server answers with free-form text. The answer usually describes a registered object such as a domain name, an IP address block, or an autonomous system number (ASN). An ASN is a number that identifies a network on the Internet.

The protocol began in the early days of the ARPANET. Network operators needed a directory of people responsible for hosts and networks. A text command called `whois` gave them that directory. The command name became the protocol name. Request for Comments (RFC) 3912, published in 2004, documented the existing practice rather than inventing a new system. That history explains why WHOIS looks old fashioned next to modern web services.

### What a WHOIS record contains

A domain record usually includes the following fields. Availability varies by registry.

- The domain name, sometimes called the domain object.
- The registrar of record and its Internet Assigned Numbers Authority (IANA) identifier.
- The creation date, updated date, and expiry date.
- The status codes, which describe locks and other conditions.
- Name server host names.
- Registrant, administrative, technical, and billing contacts, often redacted.
- Raw data such as the registry identifier and the source server.

Status codes are short labels such as `clientTransferProhibited` or `serverDeleteProhibited`. A client status is set by the registrar. A server status is set by the registry. These codes help explain why a transfer or deletion may be blocked. They do not prove anything about the behaviour of the site.

### Objects beyond domains

The same protocol serves more than domain names. Regional Internet Registries publish WHOIS records for IP address blocks. Those records show which organisation received an allocation, which contact handles abuse reports, and when the record changed. Network operators also publish records for autonomous system numbers. An investigator who follows an address to its registry is using the same skill set as a domain lookup, with different field names.

The query syntax changes with the object type. A domain lookup sends a name such as `example.com`. An address lookup sends an IP address. An autonomous system lookup sends an `AS` prefix followed by a number. The IANA server can point to the correct Regional Internet Registry for address space. Module 5 explains those records in full. The key point here is that one tool name covers several databases, and the correct server must be chosen for each.

### Why WHOIS still matters

WHOIS is still the fastest way to answer a few threshold questions. Is the name registered? When was it created? Which registrar handles it? Which name servers are nominated? The answers guide the next step. If the creation date is recent, an investigator may look for earlier infrastructure in other sources. If a privacy service appears, the investigator knows not to spend time trying to identify a person.

WHOIS also supports IP and network research. Regional Internet Registries (RIRs) publish WHOIS records for address blocks. Those records name the organisation that received an allocation. Module 5 covers that use in detail. The same protocol serves both domains and network objects, which is why a WHOIS client needs to select the right server.

> [!note]+ Terminology
>
> The service is spelled WHOIS as a protocol name and `whois` as a Unix command. Some documents write "Whois". This vault uses WHOIS for the protocol and `whois` for the command.

## Technical Internals

### How the protocol works

WHOIS usually runs over Transmission Control Protocol (TCP) port 43. The client opens a connection, writes a query string followed by a carriage return and line feed, reads the response until the server closes the connection, and then stops. There is no authentication, no encryption, and no structured request format in the original protocol. RFC 3912 describes this minimal design.

Because the response is free text, every registry formats it differently. Some use `Field Name: value`. Others use indented blocks. Some include a legal notice at the end. A parser written for one registry often fails on another. This is the main technical reason the industry moved to Registration Data Access Protocol (RDAP), which returns structured JSON.

### Query path and referrals

The query path depends on the type of registry.

```mermaid
flowchart TD
  A["Client sends query"] --> B["IANA whois server"]
  B --> C["Referral to TLD registry server"]
  C --> D{"Registry type"}
  D -->|Thick| E["Registry returns full record"]
  D -->|Thin| F["Registry returns registrar referral"]
  F --> G["Client queries registrar server"]
  G --> H["Registrar returns contact data"]
  E --> I["Analyst records data and timestamp"]
  H --> I
```

A client often begins at the IANA WHOIS server to find which server handles a TLD. It then queries that registry server. A thick registry keeps the full record and returns it directly. A thin registry keeps only delegation data and returns the name of the registrar's server. The client then sends a second query to the registrar. An analyst who stops after the first answer sees an incomplete record.

Modern `whois` clients follow these referrals automatically. A raw connection to port 43 does not. When writing a script, check whether the response contains a referral line. Follow it with a separate connection.

### Status codes and their meaning

Status codes appear in most domain records. They answer operational questions about whether a name can be changed, transferred, or deleted. A code beginning with `client` was set by the registrar. A code beginning with `server` was set by the registry. A transfer lock, written as `clientTransferProhibited`, prevents an unauthorised transfer. A delete lock, written as `serverDeleteProhibited`, prevents deletion. A pending update code means a change is waiting for approval.

These codes are useful but limited. A lock does not prove that the registrant is careful, and the absence of a lock does not prove neglect. Registrars set locks as a routine service. Some registries add codes automatically during a dispute. Read codes as operational state, not as evidence of intent.

### Redaction and the thick registry model

European privacy rules changed WHOIS output in 2018. Many registrant fields were replaced with generic values or with the name of a privacy service. Registrars also began to redact data for registrants in other regions. The registry still holds the underlying data, but public WHOIS no longer shows it. Some registries offer a structured request process for legitimate access. That process is governed by policy, not by a special command.

The thick registry model means the `.com` and `.net` registries hold contact data, while many country-code TLDs do not. The distinction is practical. If a `.de` record looks sparse, that is normal. It does not mean the name is suspicious.

## Verification and Analysis

### Read the output as a claim

WHOIS text is a source claim. It reports what the server chose to publish at the time of the query. It does not guarantee that the values are current in a legal sense. A registrant may have supplied an old address. A privacy service may hide the real party. A registry may show an update date for an automated change.

Label three things separately in notes.

- The observed response: what the server returned, with a timestamp and the server name.
- The source claim: the human-readable meaning of a field, such as a creation date.
- The assessment: what the value suggests about the domain, stated with confidence.

### Typical errors and how to handle them

| Problem | Effect | Handling |
|---|---|---|
| Referral not followed | Missing contact data | Query the referred server as a second step. |
| Different date formats | Wrong timeline | Convert to UTC and keep the original text. |
| Privacy redaction | No registrant identity | Record the redaction. Do not guess a name. |
| Free-text parser error | Wrong field value | Check the raw response by eye before parsing. |
| Stale cache in a client | Old data | Query the authoritative server directly. |
| Rate limit or block | No response | Wait and retry within terms. Do not flood. |

### Reading a record step by step

Work through a response in a fixed order. First identify the server that answered and the time of the query. Second, find the domain object and confirm it matches the name requested. Third, copy the creation, update, and expiry dates into a table with their original text. Fourth, note the registrar and the IANA identifier. Fifth, list the name servers exactly as written. Sixth, record the status codes. Seventh, note whether contact data is redacted and which service appears in its place.

This order prevents a common mistake. Readers often jump to a contact name because it looks like the most useful field. If that field is redacted, they may stop and conclude the lookup failed. In fact the remaining fields still answer most technical questions. A record with no contact data can still confirm when the name was created and where it is delegated.

Write the raw response to a file before cleaning it. Keep the file name and timestamp in the evidence log. Later, when a question arises about a field, the raw text settles the dispute. A summary written from memory does not.

### Corroboration with other sources

Compare WHOIS with RDAP. RDAP usually returns the same underlying registry data in a consistent structure. If both agree, confidence in the observed values is high. If they differ, note the difference and prefer the more recent timestamp from the authoritative server. Then compare name servers with live DNS. A name server in WHOIS that no longer answers in DNS is a lead worth investigating, but it may simply be a stale record.

Certificate Transparency logs can show names issued to a domain. If a certificate exists for a subdomain that is absent from WHOIS, that is expected. WHOIS covers the registered domain, not every subdomain. Do not treat the gap as an anomaly.

> [!warning]+ Boundary
>
> WHOIS records may contain personal data. Do not copy private names, street addresses, or phone numbers into a shared report. Do not use WHOIS to locate or contact a private individual. Practise on domains you own or on reserved example domains.

## Practical Implementation

### Basic command use

The `whois` client is installed by default on most Linux and macOS systems. On Windows it is available through package managers or through web-based lookup services. The syntax is `whois [options] OBJECT`.

```bash
whois example.com
```

This query asks the client to select the correct server and follow referrals. The expected output is a text block with fields such as Domain Name, Registry Domain ID, Creation Date, and Name Server. Field names differ by registry. A `No match` message means the object was not found in that registry. It does not prove the name is unused.

```bash
whois -h whois.iana.org example.com
```

The `-h` flag selects a specific server. Here the IANA server returns the referral information for the top-level domain rather than the full record. The `-p` flag can change the port when a registry uses a non-standard value. Use a custom port only when the registry documents it.

Some clients add flags such as `-r` to follow referrals or `-a` to query all relevant servers. Flags differ between implementations, so check the local manual page with `man whois` before relying on one. A query for an IP address uses the same command with an address instead of a name. The expected output then contains network range, organisation, and abuse contact fields. The structure differs from a domain record because the registry holds different data.

### Raw protocol request

A raw request shows what the protocol actually sends. `nc` is a networking utility that opens a connection. The command below uses it to contact a server on port 43.

```bash
printf 'example.com\r\n' | nc whois.iana.org 43
```

`printf` writes the query followed by a carriage return and line feed. `nc` opens the TCP connection and forwards the text. The expected output is the registry's referral text. If the command hangs, the server may require a different format, or outbound port 43 may be blocked by the local network. This is a common error in filtered environments. Use RDAP over HTTPS when port 43 is unavailable.

### Python standard library client

The script below performs the same request using only the Python standard library. No installation is needed. It reads the reply in chunks until the server closes the connection. Save it as `raw_whois.py`.

```python
import socket
import sys

def query(server, term, port=43):
    with socket.create_connection((server, port), timeout=10) as sock:
        sock.sendall((term + "\r\n").encode("ascii"))
        chunks = []
        while True:
            data = sock.recv(4096)
            if not data:
                break
            chunks.append(data)
    return b"".join(chunks).decode("utf-8", errors="replace")

def main():
    if len(sys.argv) != 2:
        print("usage: python raw_whois.py DOMAIN")
        return
    print(query("whois.iana.org", sys.argv[1]))

if __name__ == "__main__":
    main()
```

The `socket.create_connection` call opens TCP port 43 with a ten second timeout. `sendall` writes the query and the required line ending. The loop reads until the server closes the stream, because WHOIS has no length field. `decode` with `errors="replace"` keeps unusual characters from stopping the script. Expected output is plain text. A `socket.timeout` means the server did not answer in time. Code in this note is `NOT_TESTED`; treat the described output as illustrative until you run it.

## Advanced Topics

### Automation limits

WHOIS was not designed for bulk access. Many registries limit repeated queries. Some block addresses that send too many requests in a short time. A script that loops over a large list without delay can lose access for the whole team. Use official bulk interfaces where available. Add delays, cache answers, and keep a record of each query time. Prefer RDAP for automation because it is designed for structured access and is usually served over HTTPS.

### Migrating from WHOIS to RDAP

RDAP returns JSON with defined keys, supports pagination, and can be authenticated under an access framework. WHOIS returns text with no defined schema. For new projects, start with RDAP. Keep WHOIS as a fallback for older systems and for network objects where an RDAP service is not yet available. A common design queries RDAP first and only falls back when a structured response is missing.

### Legal notices and data accuracy

Almost every WHOIS response ends with a legal notice. The notice usually states that the data is provided for information purposes and may not be used for certain commercial or bulk purposes. An investigator should read that notice. A public protocol does not remove contractual conditions attached to its use. If a notice restricts use, choose another source or request permission.

Data accuracy is another concern. The registry records what the registrar sent. It does not independently verify each value. A registrant may provide a mailing address in one country and a phone number in another. A privacy service may replace both. This is why a WHOIS field is a claim rather than a confirmed fact. When a field matters to a conclusion, find a second source. A public company filing, an official site footer, or a previous archive can corroborate an organisation name without exposing private data.

### Enterprise self-audit

An organisation can query its own domains with WHOIS to see what outsiders see. Check for stale contact data, unintended registrar accounts, and names approaching expiry. Compare the result with an internal inventory. This is authorised and passive. Store only the fields needed for the audit. Do not expose personal data in a shared dashboard.

### Investigator privacy

A WHOIS query does not touch the target's servers. It touches the lookup provider. That provider can see the researcher's address and query list. Use a dedicated research environment and keep it separate from personal browsing. Be aware that web-based WHOIS sites may log queries and may display advertisements or tracking scripts. Command-line access to a registry server is often cleaner than a third-party web page.

## Limitations and Common Mistakes

- WHOIS output has no single standard format. Do not assume field names are stable.
- A thin registry needs a second query. One answer is not always complete.
- Redaction is normal. Do not present a privacy service as the real owner.
- Public WHOIS is not a legal record of ownership. It is a published claim.
- Port 43 is often blocked on managed networks. RDAP over HTTPS is more reliable there.
- Free-text parsing is fragile. Check the raw response before trusting parsed fields.
- A `No match` result may mean the wrong server was queried, not that the name is free.
- A lock status is an operational setting, not evidence of a security policy.
- Rounded dates in a summary can hide a time zone shift. Keep the original string.

WHOIS remains useful when it is treated as one source among several. Use it to frame a question, then verify the answer with structured data and with the live DNS records described in the next notes.

## Related Notes

- [[Domain-Registration]] explains the roles behind the record.
- [[RDAP]] covers the structured replacement protocol.
- [[Registration-Info-Lab]] practises reading records from an owned domain.
- `09-OSINT-Tools/` compares WHOIS and RDAP client tools in Module 9.

## References

- [RFC 3912 — WHOIS protocol specification](https://www.rfc-editor.org/rfc/rfc3912) — IETF, 2004. Accessed 2026-11-27.
- [RFC 7482 — Registration Data Access Protocol query format](https://www.rfc-editor.org/rfc/rfc7482) — IETF, 2015. Accessed 2026-11-27.
- [IANA WHOIS server list](https://www.iana.org/domains/root/servers) — IANA. Accessed 2026-11-27.
- [ICANN Registration Data Lookup](https://lookup.icann.org/) — ICANN. Accessed 2026-11-27.
- [ICANN Registration Data Access Protocol overview](https://www.icann.org/rdap) — ICANN. Accessed 2026-11-27.
- [RIPE Database documentation](https://www.ripe.net/manage-ips-and-asns/db) — RIPE NCC. Accessed 2026-11-27.
