---
title: DNS over HTTPS
aliases:
  - DoH
  - DNS-over-HTTPS RFC 8484
tags:
  - network-security
  - dns
  - privacy
  - protocols
type: defense-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# DNS over HTTPS

> [!info]+ Key idea
>
> DNS over HTTPS (DoH) carries ordinary DNS messages inside HTTPS requests. It hides DNS queries from on-path observers and authenticates the resolver using TLS, but it also makes DNS traffic look like ordinary web traffic, which changes both enterprise policy and network detection.

## What DoH is and why it exists

Plain DNS, described in [[DNS]], sends queries and replies in cleartext, normally over UDP port 53. Anyone on the path can read which names a host resolves, and an active attacker can inject forged replies. [[DNS-Cache-Poisoning]] and [[DNS-Spoofing]] in Network Attacks rely on that weakness. [[Secure-DNS]] explains DNSSEC, which authenticates data but does not hide it.

DoH, standardised in RFC 8484 (October 2018), maps each DNS query and response into one HTTP exchange over HTTPS. Because it uses TLS on TCP port 443, it provides confidentiality and server authentication for the stub-to-resolver leg. RFC 8484 was written for two use cases: preventing on-path devices from interfering with DNS, and letting web applications access DNS through existing browser APIs.

DoH is not the only encrypted DNS transport. [[DNS-over-TLS]] uses a dedicated port and a DNS-specific framing. DoH's distinctive property is that it reuses the web infrastructure, including port 443, HTTP caching, authentication, and proxies.

## Wire format and message structure

RFC 8484 defines a single mandatory media type, `application/dns-message`. Its payload is exactly one DNS message in the on-the-wire format from RFC 1035. There is no two-octet length prefix; that prefix belongs to DNS over TCP and DoT. The maximum message size is 65535 bytes.

| Element | GET method | POST method |
|---|---|---|
| DNS message location | `dns` query parameter | HTTP request body |
| Encoding | base64url, no padding | raw binary, none |
| Content-Type | not needed for parameter | `application/dns-message` |
| Accept header | `application/dns-message` recommended | `application/dns-message` recommended |
| Caching | friendly to HTTP caches | not cacheable by default |

The client is configured with a URI Template (RFC 6570), for example `https://doh.lab.local/dns-query{?dns}`. RFC 8484 does not mandate a fixed path; the template is supplied out of band, by manual configuration or by a protocol such as DHCP. The server must support both GET and POST. There is no STARTTLS-style upgrade and no discovery mechanism that would let an unsolicited response turn a URI into a trusted DoH server; the RFC explicitly forbids using a URI merely because it was discovered outside configuration.

A subtle but important detail is the DNS ID field. RFC 8484 recommends using a DNS ID of zero in every request when using `application/dns-message`, because HTTP already correlates request and response. Using varying IDs would cause semantically identical queries to be cached separately.

Responses use HTTP status 200 for any valid DNS response, including SERVFAIL or NXDOMAIN. A non-2xx status means the HTTP exchange failed, not that the name does not exist. The HTTP freshness lifetime must not exceed the smallest TTL in the answer section, and the client must subtract the HTTP `Age` header from DNS TTLs.

## Transport: HTTP/2 and HTTP/3

RFC 8484 states that HTTP/2 is the minimum recommended version, because only HTTP/2 (RFC 7540) introduced multiplexing, header compression, and prioritisation that make DNS over HTTP competitive with UDP DNS. Each query-response pair is an independent stream, so responses may arrive out of order without interference.

HTTP/3 (RFC 9114) and its transport QUIC (RFC 9000) are current deployment practice, not part of RFC 8484 itself, which predates them. HTTP/3 removes the TCP head-of-line blocking that HTTP/2 still has: a lost packet affects only its own stream. For DNS, that means a single lost packet on one query does not stall unrelated queries sharing the connection. Both transports are protected by TLS 1.3 (RFC 8446), and both use port 443.

```mermaid
sequenceDiagram
    participant C as Stub resolver (DoH client)
    participant N as Network / on-path observer
    participant S as DoH server (recursive resolver)
    participant A as Authoritative DNS server
    C->>N: TCP 443 + TLS ClientHello to doh.lab.local
    N->>S: Forwarded (SNI visible unless encrypted)
    S-->>C: TLS handshake with certificate, client validates
    C->>S: HTTP GET /dns-query?dns=base64url(DNS query)
    S->>A: Plain DNS or DoT query for the name
    A-->>S: DNS answer
    S-->>C: HTTP 200, application/dns-message
    Note over N: Observer sees HTTPS to port 443, not the DNS question
```

The diagram shows the trust boundary clearly. The observer sees a TLS connection to a hostname and port 443. It cannot read the DNS question, but it may still infer the destination from the TLS Server Name Indication (SNI), the certificate, or the destination IP address. The recursive resolver still performs ordinary DNS lookups upstream, so DoH protects only the first leg unless the resolver itself uses encrypted transport onward.

## Privacy properties and encrypted SNI context

RFC 8484 discusses privacy in two contexts. On the wire, DoH provides encryption and server authentication, defeating passive surveillance and on-path redirection. In the server, the DNS wire format has no client identifier, but the layers underneath provide plenty: source IP, long-lived TCP connections, TLS session resumption, HTTP cookies, User-Agent, and Accept-Language. RFC 8484 recommends that clients not accept cookies unless a specific use case requires them.

Port 443 blending is a deliberate privacy property. A DoH request shares a connection and port with ordinary HTTPS, so an observer cannot easily single out DNS traffic by port number. That same property is what makes enterprise control difficult. Encrypted Client Hello (ECH), an evolving TLS 1.3 extension that encrypts SNI, further reduces the observable hostname; where ECH is deployed, even the destination name disappears from the handshake. ECH is not a completed standards-track RFC at the time of writing, so treat it as a developing area rather than a fixed guarantee. The practical implication is that network identification of DoH must rely on endpoint IPs, certificate fingerprints, TLS behaviour, and traffic patterns rather than on a readable name.

Padding helps against size-based analysis: RFC 7830 defines an EDNS(0) padding option, and RFC 8467 gives experimental guidance on choosing lengths. Padding increases bandwidth and is not a complete answer to traffic analysis.

## Attack surface and what DoH does not fix

DoH is a transport protection, not a general security control.

- It stops on-path eavesdropping, injection, and redirection of the stub-to-resolver exchange, provided the client authenticates the server correctly.
- It does not stop a malicious resolver from returning false answers. DNSSEC is still needed for data integrity; RFC 8484 and DNSSEC are independent and compatible.
- It does not hide traffic patterns. Query timing, sizes, and destination IPs remain observable.
- It can be abused by malware. A compromised host can use DoH as a covert channel or to reach an attacker-controlled resolver over port 443, bypassing DNS-based security controls. This is the central operational dilemma of DoH.
- Bootstrap is circular. The client must resolve the DoH server's own hostname before it can use DoH. RFC 8484 lists strategies: configure the address, use an IP-based URI with a matching certificate, or resolve the name by traditional DNS or another DoH server.

A hostname that resolves through a different resolver can also produce different answers because of split DNS and DNS64, which matters when an enterprise moves clients to an external DoH provider.

## Detection on the network

Detecting DoH is possible but inherently imperfect, because it looks like HTTPS. Useful signals include:

- connections to known public DoH resolver addresses, maintained as an indicator feed;
- TLS certificates whose names match known DoH services;
- HTTP URI paths such as `/dns-query` where HTTP is visible;
- the `application/dns-message` media type in observable HTTP metadata;
- distinctive HTTP/2 patterns such as small repeated POSTs with similar sizes;
- TLS client fingerprints (JA3/JA3S) of known DoH clients, used as a weak signal.

An illustrative Suricata rule for a lab where HTTP/1.1 is visible:

```text
# Illustrative Suricata 7.x rule; adjust to your lab and test before use
alert http any any -> any 443 ( \
  msg:"LAB possible DoH GET dns-query"; \
  flow:established,to_server; \
  http.uri; content:"/dns-query"; \
  classtype:policy-violation; sid:1000320; rev:1; )
```

This rule only sees HTTP/1.1 semantics. Suricata's HTTP/2 and HTTP/3 inspection capabilities differ by version and configuration, so the rule must be adapted and validated. A high-false-positive approach is unacceptable on a production network; treat these detections as leads requiring correlation with endpoint data. [[DNS-Monitoring]] covers the broader observation strategy.

## Enterprise policy and implementation

Enterprises generally take one of three positions:

1. Provide an internal DoH resolver and configure managed clients to use it. This preserves logging, policy, and split-DNS behaviour while encrypting the last mile.
2. Block known external DoH endpoints with firewall rules and DNS sinkholing of their names, while allowing the internal resolver.
3. Accept external DoH and move policy enforcement to the endpoint, which aligns with [[Zero-Trust-Network-Architecture]].

Windows, macOS, and browsers expose DoH configuration through settings, group policy, or configuration profiles. Changing these settings centrally is the reliable route; relying on users not to enable DoH is not.

> [!warning]+ Access-affecting change
>
> Enabling DoH or pointing a client at a remote resolver can break internal name resolution, split-horizon DNS, and security tooling that inspects DNS. Keep a documented rollback (restore the previous resolver setting), test on one lab host first, and confirm that internal names still resolve before rolling out broadly.

## Practical verification in a lab

Assume a lab DoH server at `doh.lab.local` with a certificate signed by your lab CA. First construct the exact DNS query from RFC 8484:

```python
# Purpose: build a DoH GET URL for a lab server (Python 3.11+)
import base64
import struct

qname = b"www.example.com"
labels = b"".join(bytes([len(x)]) + x for x in qname.split(b".")) + b"\x00"
header = struct.pack("!HHHHHH", 0, 0x0100, 1, 0, 0, 0)
question = struct.pack("!HH", 1, 1)  # A record, IN class
wire = header + labels + question
print(base64.urlsafe_b64encode(wire).rstrip(b"=").decode())
```

Expected output (illustrative): `AAABAAABAAAAAAAAA3d3dwdleGFtcGxlA2NvbQAAAQAB`. This matches the RFC 8484 GET example. The `rstrip(b"=")` removes base64url padding, as required.

Then send it with curl:

```bash
# Purpose: query a lab DoH server and inspect the response (Ubuntu 24.04)
curl -sS --cacert /etc/ssl/certs/lab-ca.pem \
  -H 'accept: application/dns-message' \
  'https://doh.lab.local/dns-query?dns=AAABAAABAAAAAAAAA3d3dwdleGFtcGxlA2NvbQAAAQAB' \
  -o /tmp/doh-response.bin -D -
xxd /tmp/doh-response.bin | head -5
```

`--cacert` supplies the lab CA so the server certificate is validated; do not disable verification with `-k` except in a throwaway experiment. The `-D -` flag prints response headers. Expected output includes `HTTP/2 200` (or HTTP/3) and `content-type: application/dns-message`; the hex dump begins with a DNS header such as `00 00 81 80`. A 4xx or 5xx status means the HTTP exchange failed, not that the name was unknown. Common errors are certificate verification failure (wrong CA or name), a 415 if the server does not support the media type, and a connection timeout if port 443 is filtered.

In Wireshark, a capture of the lab connection shows TLS on port 443; with the server key or SSLKEYLOGFILE you can see the decrypted HTTP/2 exchange and confirm the DNS payload. [[Packet-Capture]] describes how to use key logs safely in a lab.

## DoH versus DoT: choosing a transport

Both transports encrypt the stub-to-resolver exchange and both are compatible with DNSSEC, but they make different operational trade-offs.

| Aspect | DoH (RFC 8484) | DoT (RFC 7858) |
|---|---|---|
| Port | 443, shared with web traffic | 853, dedicated |
| Framing | HTTP with `application/dns-message` | Two-octet length prefix plus DNS message |
| Visibility to the network | Low; blends with HTTPS | High; port 853 is distinctive |
| Enterprise control | Endpoint policy or blocking known endpoints | Simple firewall rule on port 853 |
| HTTP caching and proxies | Available, with TTL constraints | Not applicable |
| Minimum recommended version | HTTP/2 | TLS 1.2 or later |
| Bootstrap problem | Present | Present |

The choice is usually a governance decision rather than a technical one. An organization that wants to keep network visibility and central logging prefers DoT, because port 853 can be permitted to the approved resolver and blocked everywhere else. An organization that wants to resist on-path interference even on hostile networks may prefer DoH, accepting that endpoint policy becomes the main enforcement point. The two can coexist: a laptop might use DoT on the corporate network and DoH through a VPN elsewhere, provided the policy is explicit.

A third consideration is caching. DoH can use HTTP caches, which reduces resolver load but introduces a second cache with different semantics. RFC 8484 sets strict rules: the HTTP freshness lifetime must not exceed the smallest DNS TTL, and clients must subtract the `Age` header from the DNS TTL. DoT has no HTTP cache layer, so only ordinary DNS caches apply. For operators with split-horizon DNS or frequently changing records, the DoH caching rules need explicit testing because an upstream proxy can ignore them.

Failure behaviour also differs. With DoT, a blocked port gives an immediate connection refusal that is easy to diagnose. With DoH, a blocked resolver may produce a TLS error, an HTTP error, or a slow fallback to a different resolver, depending on client software. Troubleshooting therefore starts with the client configuration rather than with the network. [[Firewall-Troubleshooting]] describes a general method that applies here.

## Verification checklist

1. Confirm the client uses a configured URI template and authenticates the server certificate.
2. Confirm both GET and POST work against the lab server.
3. Confirm an NXDOMAIN still returns HTTP 200.
4. Confirm HTTP caching metadata does not exceed the DNS TTL.
5. Confirm internal names still resolve after enabling DoH, or document that they do not.
6. Confirm detection tooling sees the expected HTTPS metadata and that alerts are actionable.

## References

- [RFC 8484: DNS Queries over HTTPS (DoH)](https://www.rfc-editor.org/rfc/rfc8484) — IETF, October 2018. Accessed 2026-11-24.
- [RFC 7858: Specification for DNS over Transport Layer Security (TLS)](https://www.rfc-editor.org/rfc/rfc7858) — IETF, May 2016. Accessed 2026-11-24.
- [RFC 7540: Hypertext Transfer Protocol Version 2 (HTTP/2)](https://www.rfc-editor.org/rfc/rfc7540) — IETF, May 2015. Accessed 2026-11-24.
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114) — IETF, June 2022. Accessed 2026-11-24.
- [RFC 7830: The EDNS(0) Padding Option](https://www.rfc-editor.org/rfc/rfc7830) — IETF, May 2016. Accessed 2026-11-24.
- [RFC 7626: DNS Privacy Considerations](https://www.rfc-editor.org/rfc/rfc7626) — IETF, August 2015. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-24.
