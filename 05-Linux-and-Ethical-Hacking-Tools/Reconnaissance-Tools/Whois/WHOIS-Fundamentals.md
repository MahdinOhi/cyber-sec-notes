---
title: WHOIS Fundamentals
aliases:
  - WHOIS Protocol
  - WHOIS Basics
tags:
  - linux
  - ethical-hacking
  - reconnaissance
  - whois
  - osint
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# WHOIS Fundamentals

> [!info]+ Key idea
>
> WHOIS is a simple TCP-based query and response protocol, specified in RFC 3912, that returns human-readable registration records from port 43 servers, and it remains widely deployed despite lacking authentication, confidentiality, internationalization, and a structured data format.

## What WHOIS is

WHOIS is a protocol for asking a database who is responsible for an internet resource, such as a domain name, an IP address block, or an autonomous system. The word is also used to describe the tool that performs the query and the record that comes back. A WHOIS record typically names the registrar, the registration and expiry dates, the name servers, and, historically, contact details for the parties involved.

The protocol was created in the early days of the internet, when the network was small and trust was implicit. Its original specification was RFC 954 from 1985. RFC 3912, published in September 2004 by Leslie Daigle, is the current specification of the on-the-wire protocol and obsoletes RFC 954. RFC 3912 deliberately documents the protocol as it exists rather than trying to modernize it, and it openly notes that WHOIS lacks features that any newly designed IETF protocol would be expected to have.

Understanding WHOIS matters because it is still the first stop for registration data in many workflows. It is also the baseline against which the modern replacement, RDAP, is best understood. The next note, [[RDAP]], explains that replacement precisely, including its RFCs.

## How the protocol works

WHOIS is remarkably simple. A client opens a TCP connection to a WHOIS server on port 43, sends a text query terminated by a carriage return and line feed (CRLF), receives free-form text in response, and reads until the server closes the connection. The closure of the connection is the end-of-response signal; there is no length field or message terminator in the data itself.

```mermaid
sequenceDiagram
    participant C as WHOIS client
    participant S as WHOIS server port 43
    C->>S: TCP SYN
    S->>C: TCP SYN-ACK
    C->>S: TCP ACK
    C->>S: "example.com" plus CRLF
    S->>C: Human-readable text lines
    S->>C: TCP FIN closes the response
```

The sequence diagram shows a complete transaction. After the three-way handshake, the client sends one line of text. The server replies with as many lines as needed and then closes the connection. There is no session, no authentication, and no structured framing.

Because the response is human-readable text with no defined field names, every server can format output differently. This is the root of many difficulties in parsing WHOIS programmatically. The protocol specifies the transport and the query format, not a schema for the answer.

## Finding the right server

A query must go to the server that holds the relevant record. For domain names, that is usually the WHOIS server of the registrar or the registry, depending on the top-level domain. For IP addresses and autonomous systems, it is the server of the regional internet registry, such as ARIN, RIPE NIS, APNIC, LACNIC, or AFRINIC.

Most users never choose a server manually. The `whois` client program contains or consults a list that maps top-level domains and address ranges to servers, and follows referrals. A referral is a response that says, in effect, "ask this other server for the full record." Handling referrals correctly is one of the main reasons to use a real client rather than writing a raw socket script for production work. The command-line behavior is covered in [[Command-Line-Usage]], and the Python approach in [[Python-Automation-Whois]].

## What a WHOIS record contains

Content varies by registry and registrar, but common fields include the following. The domain name and registrar are nearly always present. Creation, update, and expiration dates are common. Name server names appear in most records. Status codes, such as clientTransferProhibited or serverHold, describe the state of the registration. Registrant, administrative, and technical contacts may appear, although privacy redaction now removes or replaces most personal details. Registrar-specific fields such as a registrar WHOIS server URL, abuse contact email, and domain status codes are also common.

```text
Domain Name: EXAMPLE.COM
Registrar: Example Registrar, Inc.
Creation Date: 1995-08-14T04:00:00Z
Registry Expiry Date: 2027-08-13T04:00:00Z
Name Server: NS1.EXAMPLE.COM
Status: clientTransferProhibited
```

This illustrative record shows the kind of plain-text fields a client typically prints. It is a fabricated example for learning, not output from a real query. Real records vary widely in layout and in which fields are present.

## Thin and thick registries

An important structural distinction is between thin and thick registries. A thin registry stores only minimal data, typically the name servers and the identity of the sponsoring registrar; the full contact record lives at the registrar. A thick registry stores the full registration record itself. Historically, `.com` and `.net` were thin, while many country-code and new generic top-level domains were thick. This difference explains why a query sometimes returns a short record with a referral and sometimes a full record directly. It also explains why a single parsing approach fails across domains.

## Internationalization and its absence

RFC 3912 states plainly that WHOIS has not been internationalized. The protocol has no mechanism to indicate which character set a request or response uses. Originally US-ASCII predominated, but servers outside the United States may use other encodings. This ambiguity damages interoperability and is one of the motivations for RDAP, which uses JSON and UTF-8 with defined semantics.

Internationalized domain names, which contain non-ASCII characters, are represented in DNS using an ASCII-compatible encoding called punycode, producing labels such as `xn--...`. Whether a WHOIS server accepts such labels or their Unicode form varies, which is another source of inconsistency.

## Security properties

RFC 3912 is candid: WHOIS has no provisions for strong security. There is no access control, no integrity protection, and no confidentiality. The transport is plain TCP on port 43. The protocol specification says WHOIS-based services should only be used for information that is non-sensitive and intended to be publicly accessible.

For the learner, this means three things. Do not send secrets over a WHOIS connection. Do not assume a response has not been altered in transit; in practice the risk is modest, but the protocol offers no guarantee. And do not put sensitive personal data into a query, because the query and the record are both in the clear.

> [!note]+ No authentication, no rate limit guarantee
>
> WHOIS servers may rate-limit clients, but the protocol defines no standard mechanism for authentication, authorization, or differentiated access. This is a major reason the IETF developed RDAP with defined security services in RFC 7481.

## Real-world uses

WHOIS is used for several practical tasks during authorized reconnaissance and operations. It identifies the registrar and registration dates of a domain, which helps establish the age of an asset. It reveals name server names, which can point to the provider hosting DNS. For IP addresses and autonomous systems, it identifies the network owner and abuse contact, which is useful for incident response and for understanding where a discovered asset is hosted. Security researchers use registration data to correlate domains, though redaction has reduced this capability substantially.

Defenders use the same data for asset inventory and for tracking their own registrations. If a domain's expiry date is approaching, renewal can be scheduled. If an unexpected name server appears, that may indicate a compromise of the registrar account.

## Limitations

The protocol returns unstructured text, so automated parsing is fragile. Output differs between registries, registrars, and even between record types from the same server. Referral handling adds complexity. There is no standard query for "give me all domains registered to this organization," which is why bulk WHOIS scraping is both unreliable and often forbidden by terms of service. Privacy redaction now removes much of the contact data that older tutorials assume is present. Rate limits can block repeated queries. And the protocol has no modern security features.

These limitations are not reasons to ignore WHOIS; they are reasons to use it for what it is good at and to prefer RDAP when structured data and access control matter. The full list is collected in [[Limitations-Whois]].

## WHOIS and RDAP in one sentence

WHOIS is an old, text-based, unauthenticated query protocol on port 43, while RDAP is its modern replacement using HTTP and JSON with defined semantics and security services. RFC 3912 defines the former; RFC 7484 originally defined how to find the latter, RFC 9082 defines its query format, and RFC 9083 defines its JSON responses, with RFC 7484 now obsoleted by RFC 9224. The next note explains that transition precisely.

## Summary

WHOIS is a minimal TCP port 43 protocol standardized in RFC 3912 that returns human-readable registration records. Its simplicity made it ubiquitous, but its lack of structure, internationalization, and security makes it awkward for modern automated use. It still reveals registrar, dates, name servers, status codes, and network ownership, subject to thick versus thin registry differences and widespread privacy redaction. Use a proper client for referrals, treat the output as unstructured, and turn to RDAP when you need structured, authenticated access.

## Worked example: reading a record field by field

A careful first exercise is to query a domain you own and interpret each line. Use a documentation-oriented or owned domain and save the raw output:

```bash
whois example.com > /tmp/example-whois.txt
head -n 40 /tmp/example-whois.txt
```

Purpose: capture and inspect a complete WHOIS response. Expected output: a text record with labelled fields. Common errors: a referral-only response in a thin registry, or sparse output from redaction. Verification: compare the record with what you know about the domain.

Read the fields in a deliberate order. The domain name line confirms you queried the right object. The registrar line identifies the sponsoring registrar. The WHOIS server line tells you where a fuller record may live. Creation, update, and expiry dates give the administrative timeline. The name server lines show the delegation. Status lines describe locks and holds. Any contact fields that remain are likely role addresses or redacted values.

For each field, ask what it proves and what it does not. The registrar is the service provider, not necessarily the owner. The creation date is a registry event, not the launch of a website. The name servers are what was submitted to the registry, which may differ from live DNS. A missing contact field is redaction, not an anomaly. Writing these qualifications into your notes is the habit that turns a record into evidence.

Now compare with RDAP for the same domain using the methods in [[RDAP]] and [[Command-Line-Usage]]. Notice how the same facts appear as structured objects with event actions and object classes. The comparison makes the design difference concrete: WHOIS gives you text you must interpret; RDAP gives you fields you can parse but still must interpret.

## Protocol details worth remembering

RFC 3912 specifies that the client query is terminated by CRLF and that the server closes the connection when the response is complete. There is no length prefix and no terminator in the data. This is why a naive script that reads until a newline gets only the first line, and why reading until connection close is the correct approach. The raw socket example in [[Python-Automation-Whois]] implements exactly this behaviour.

The protocol also has no authentication and no encryption. The specification explicitly says WHOIS services should only carry information that is non-sensitive and intended to be public. That design decision, made when the internet was small and cooperative, is the root of most of the modern limitations. RDAP keeps the function but rebuilds the delivery on HTTP with defined security services.

## Common mistakes and misconceptions

A frequent mistake is assuming all registries format records the same way. They do not, because RFC 3912 specifies the transport but not the response schema. Parsers that work for one top-level domain often fail on another.

Another misconception is that a missing contact field indicates an error. Modern redaction removes most personal data by design. See [[Registrant-Privacy]].

A third mistake is treating the WHOIS server name as a URL. It is a hostname for a port 43 service; there is no WHOIS URI scheme. This is why RDAP responses include a `port43` member as a plain string.

## Knowledge check

1. What RFC specifies the WHOIS protocol? Answer: RFC 3912, with RFC 954 as its predecessor.
2. Which port and transport does WHOIS use? Answer: TCP port 43 with a text query terminated by CRLF.
3. How does a client know a response is complete? Answer: the server closes the connection.
4. What is a referral? Answer: a response pointing to another server that holds fuller data.
5. Why is parsing WHOIS fragile? Answer: the response format is not standardized.
6. What security features does WHOIS lack? Answer: authentication, integrity, confidentiality, and internationalization.

## Key terms and study notes

WHOIS: both the port 43 query protocol and the records it returns.
RFC 3912: the 2004 specification of the WHOIS on-the-wire protocol.
Port 43: the TCP port on which WHOIS servers listen.
CRLF: the carriage return and line feed pair that terminates a WHOIS query.
Referral: a response pointing to another server for fuller data.
Thin registry: a registry holding minimal data with details at the registrar.
Thick registry: a registry holding the full registration record.
Registrant: the party that registered a domain.
Registrar: the accredited organization through which registration was made.
Registry: the operator of a top-level domain.
Redaction: removal of personal data from public records.
Internationalization: support for non-ASCII names and text, which WHOIS lacks.

WHOIS is best understood as a product of its time. It solved a real problem, letting anyone ask who was responsible for a resource, with remarkably little machinery. Its simplicity made it ubiquitous. The same simplicity is now its limitation: no defined response schema, no way to declare a character set, and no security services. RFC 3912 documents these shortcomings openly rather than pretending they do not exist.

The protocol details are worth remembering because they explain practical behaviour. Sending CRLF is required, and the server's connection close is the end-of-response signal. There is no length field, so a client must read until close. There is no authentication, so any query is accepted from anyone who can reach the port. These facts explain both the raw socket example in [[Python-Automation-Whois]] and the security caution in this note.

When you read a record, keep the layers in mind. The registry or registrar produced it through an administrative process, and the output format is chosen by that operator. A missing field is usually redaction or a thin-registry referral, not a broken tool. RDAP, covered in [[RDAP]], keeps the purpose while rebuilding the delivery.

## References

- [RFC 3912: WHOIS Protocol Specification](https://www.rfc-editor.org/rfc/rfc3912) — L. Daigle, IETF, September 2004. Accessed 2026-11-25.
- [RFC 954: NICNAME/WHOIS](https://www.rfc-editor.org/rfc/rfc954) — K. Harrenstien, M. Stahl, E. Feinler, IETF, October 1985. Accessed 2026-11-25.
- [RFC 7484: Finding the Authoritative Registration Data (RDAP) Service](https://www.rfc-editor.org/rfc/rfc7484) — M. Blanchet, IETF, March 2015. Accessed 2026-11-25.
- [RFC 9083: JSON Responses for the Registration Data Access Protocol (RDAP)](https://www.rfc-editor.org/rfc/rfc9083) — S. Hollenbeck, A. Newton, IETF, June 2021. Accessed 2026-11-25.
- [ICANN: WHOIS](https://www.icann.org/resources/pages/whois-2012-02-25-en) — ICANN, current. Accessed 2026-11-25.
- [IANA Root Zone Database](https://www.iana.org/domains/root/db) — IANA, current. Accessed 2026-11-25.
