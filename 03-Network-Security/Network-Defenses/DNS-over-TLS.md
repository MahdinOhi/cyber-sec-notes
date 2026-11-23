---
title: DNS over TLS
aliases:
  - DoT
  - DNS-over-TLS RFC 7858
tags:
  - network-security
  - dns
  - privacy
  - tls
type: defense-technique
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# DNS over TLS

> [!info]+ Key idea
>
> DNS over TLS (DoT) wraps DNS messages in a TLS connection on a dedicated port, 853. Because the port is reserved and cleartext DNS is forbidden on it, an observer can identify DoT traffic easily and an enterprise can reliably permit or block it.

## What DoT is

Plain DNS, covered in [[DNS]], offers no confidentiality and no authentication of the server. DNSSEC, covered in [[Secure-DNS]], authenticates data but leaves queries in cleartext. RFC 7858 (May 2016) specifies DNS over TLS to provide privacy for the stub-to-recursive leg: the client opens a TCP connection to port 853, performs a TLS handshake, authenticates the server according to a chosen profile, and then exchanges DNS messages inside the encrypted channel.

DoT differs from [[DNS-over-HTTPS]] in two ways that matter operationally. It uses a dedicated port rather than blending with web traffic, and it uses DNS-specific framing (a two-octet length prefix) rather than HTTP semantics. Both protect the same hop; neither replaces DNSSEC. RFC 7858 explicitly states that DNSSEC and DoT are independent and compatible.

## Framing and message format

Inside the TLS session, every request and response uses the two-octet length field defined in RFC 1035 section 4.2.2 for DNS over TCP. The two length octets give the size of the following DNS message. This differs from DoH, where `application/dns-message` carries the raw DNS message with no length prefix.

| Layer | DoT |
|---|---|
| Transport | TCP |
| Port | 853 (service name `domain-s`), reserved for TCP and UDP |
| First exchange | TLS handshake, no cleartext DNS |
| DNS framing | Two-octet length prefix plus DNS wire message |
| Pipelining | Multiple queries in flight; match by message ID and question fields |
| Cleartext on port 853 | Forbidden by RFC 7858 |

RFC 7858 requires that cleartext DNS never be sent on a port designated for DoT, including after a failed TLS handshake. An earlier draft proposed a STARTTLS-style upgrade with a `STARTTLS` dummy query and a TLS OK bit, but the final RFC removed that design. The dedicated-port model was chosen partly because an upgrade signal would make downgrade attacks easy to distinguish from a broken middlebox.

Clients should pipeline queries rather than waiting for each reply, and must match responses to outstanding queries using the DNS message ID and, if a question section is present, the QNAME, QCLASS, and QTYPE. Connections should be reused so that TCP and TLS setup costs are amortised. Servers may close idle connections under resource pressure, so clients must handle abrupt closes and retry.

## Authentication profiles

RFC 7858 defines two usage profiles. Industry commonly calls them opportunistic and strict, though the RFC's names are more precise.

| Profile | RFC name | Authentication | Resistance to active attacker |
|---|---|---|---|
| Opportunistic | Opportunistic privacy profile | Optional; server may be unauthenticated | Low |
| Strict | Out-of-band key-pinned privacy profile | SPKI fingerprint pin set from a trusted source | High |

In the opportunistic profile, a client might discover a resolver address through DHCP and attempt TLS on port 853, but not require strong authentication. It gains privacy only when no active attacker is present. This is the "some protection most of the time" model similar to opportunistic SMTP security.

In the out-of-band key-pinned profile, the client has a preconfigured set of SPKI (Subject Public Key Info) fingerprints. The client computes the SHA-256 hash of the DER-encoded SPKI of a certificate in the validated chain and compares it with the base64-encoded pins. A match allows the connection; a failure is non-recoverable, and the client must not fall back to cleartext. RFC 7858 recommends deploying a backup pin so that a key rollover does not break every client at once. Because a public CA can be misused, the RFC expects pins specific to the service, such as the end-entity key or a service-specific private CA, rather than a generic public CA key.

> [!note]+ Strict is not the same as DNSSEC
>
> Pinning authenticates the resolver you talk to. DNSSEC authenticates the data in the answer. A strict DoT client can still receive false data from a resolver that lies, unless it also validates DNSSEC. The controls are complementary.

## Connection flow

```mermaid
flowchart TD
    A["Client has resolver IP and optional SPKI pins"] --> B["TCP connect to port 853"]
    B --> C["TLS handshake with TLS 1.2 or 1.3"]
    C --> D{"Profile"}
    D -->|"opportunistic"| E["Accept any working TLS server"]
    D -->|"strict"| F["Compute SPKI SHA-256, compare with pins"]
    F -->|"match"| G["Connection accepted"]
    F -->|"no match"| H["Fail connection, mark address failed, no plaintext fallback"]
    E --> G
    G --> I["Send DNS query with two-octet length prefix"]
    I --> J["Receive reply, match by message ID"]
```

The diagram shows why strict mode resists downgrade. If the handshake or pin check fails, there is no path to plaintext DNS; the client treats the address as failed. In opportunistic mode a failed handshake may lead to a plaintext fallback, which an on-path attacker can force.

## Padding and traffic analysis

Encryption hides content but not size or timing. RFC 7858 acknowledges that it does not itself resist traffic analysis and points to the EDNS(0) padding option in RFC 7830. Padding makes query sizes more uniform. RFC 8467 offers experimental guidance on choosing padding lengths. Both DoT and DoH can use padding; it costs bandwidth and is only one part of a broader mitigation.

Persistent connections improve performance but group queries, which gives the resolver more correlation information. A design trade-off exists between reusing a connection for efficiency and opening new connections to limit correlation. Most implementations favour reuse and accept the trade-off.

## Attack surface and limitations

DoT addresses eavesdropping and on-path tampering on the last mile. It does not:

- authenticate the DNS data itself, which requires DNSSEC;
- hide the fact that a host is using DNS or the resolver's IP address;
- protect traffic between the recursive resolver and authoritative servers, unless that hop is separately protected;
- work where port 853 is blocked by a firewall or middlebox, which RFC 7858 anticipated;
- prevent a compromised host from using DoT to reach an attacker-controlled resolver.

Because port 853 is distinctive, malware can be detected by that port, but legitimate DoT clients can also be identified and blocked by the same signal. That observability is the operational advantage over DoH.

## Detection and policy

Detection is straightforward compared with DoH:

- network flow records to TCP port 853;
- TLS certificates and SNI observed on those connections;
- Zeek `ssl.log` entries with port 853;
- Suricata rules matching TLS sessions on port 853.

```text
# Illustrative Suricata 7.x rule for lab use
alert tls any any -> any 853 ( \
  msg:"LAB DNS over TLS connection"; \
  flow:established,to_server; \
  tls.handshake.type == 1; \
  classtype:policy-violation; sid:1000330; rev:1; )
```

An enterprise policy usually does one of three things: permit only the approved internal resolver on port 853, block all port 853 traffic and permit only plain DNS to internal resolvers, or allow DoT broadly and enforce policy at the endpoint. The first option preserves privacy and central logging. [[Firewall-Rules]] explains how to write and verify the corresponding rules.

> [!warning]+ Access-affecting change
>
> Blocking port 853 or forcing clients to a new resolver can break name resolution for hosts that rely on DoT. Keep console access, change one lab host first, and roll back by restoring the previous firewall rule or resolver setting. Confirm the approved resolver is reachable before enforcing a block.

## Practical verification

Assume a lab DoT resolver at `10.0.0.53` with a certificate for `dot.lab.local` signed by your lab CA. Verify the TLS service first:

```bash
# Purpose: test a lab DoT listener and validate its certificate (Ubuntu 24.04)
openssl s_client -connect 10.0.0.53:853 -servername dot.lab.local \
  -CAfile /etc/ssl/certs/lab-ca.pem </dev/null
```

Expected output (illustrative, OpenSSL 3.x) includes `CONNECTED(00000003)`, the certificate chain, `Verify return code: 0 (ok)`, and the negotiated protocol such as `Protocol: TLSv1.3`. A verification failure means the CA or name is wrong; a connection refusal means the service is not listening or a firewall blocks port 853.

Then send a DNS query with a DoT-capable tool:

```bash
# Purpose: query a lab DoT resolver with kdig (knot-dnsutils 3.x)
kdig +tls +tls-ca=/etc/ssl/certs/lab-ca.pem \
  +tls-host=dot.lab.local @10.0.0.53 www.example.com A
```

`+tls` enables DoT, `+tls-ca` supplies the trust anchor, and `+tls-host` sets the expected server name. `@10.0.0.53` is the resolver address. Expected output (illustrative) is a normal DNS answer with a `;; TLS session` or similar line. Exact flag names vary across versions; check `kdig -h` before use. To test strict pinning, replace `+tls-ca` with `+tls-pin` using the base64 SHA-256 SPKI fingerprint of the lab certificate, and confirm that a different certificate is rejected.

Capture verification in Wireshark: a filter of `tcp.port == 853` shows the TCP handshake, TLS handshake, and encrypted application data. With a key log from the lab client, the decrypted DNS messages show the two-octet length prefix followed by a standard DNS query. [[Packet-Capture]] covers key-log handling.

## Operational trade-offs and failure scenarios

The dedicated port that makes DoT easy to control also makes it easy to block. RFC 7858 anticipated that some firewalls would not pass port 853, and clients are expected to remember servers that fail and avoid retrying them for a period. In a lab, confirm that the path between client and resolver permits TCP 853 before debugging the resolver itself.

| Failure | Symptom | Response |
|---|---|---|
| Port 853 filtered | Connection timeout | Check firewall and carrier policy; allow the approved resolver |
| Wrong CA or name | Certificate verification failure | Install correct trust anchor; check SNI |
| Pin mismatch in strict mode | Connection refused, no plaintext fallback | Update the pin set out of band after key rollover |
| Server closes idle sessions | Occasional query retries | Tune idle timers; ensure clients reconnect cleanly |
| Excessive new connections | Resolver CPU or memory pressure | Enable session reuse; add a local forwarder |
| DNSSEC broken upstream | DNSSEC validation failures inside answers | Fix the signing zone; DoT is not the cause |

Strict mode needs a rollover plan. Because a pin mismatch is a non-recoverable error, the new pin must be distributed to every client before the server switches keys. RFC 7858 recommends a backup pin so that a single rollover does not require a coordinated update of all clients. This is the same operational pattern as [[Certificate-Based-Authentication]]: trust anchors must be rotated deliberately, not discovered at failure time.

A local forwarder is a useful design pattern. Clients continue to send ordinary UDP DNS to a resolver on the same host or network, and that resolver maintains one authenticated DoT connection upstream. This reduces connection count and lets applications that cannot speak DoT benefit from encryption. The trust boundary moves to the forwarder, so it must be protected like any other infrastructure component.

Compared with DoH, DoT offers stronger network-level observability and weaker blending. [[DNS-over-HTTPS]] compares the two in detail. In practice many organizations run both: DoT to the internal resolver on managed networks, and a controlled DoH configuration for roaming clients.

## Client and server responsibilities

RFC 7858 assigns concrete duties to both ends. A DoT server must listen on TCP 853 and must not transport cleartext DNS on that port, including after a failed handshake. A client must initiate TLS as the first data exchange, must not send cleartext on a DoT port, and must match pipelined responses using the message ID and question fields. Both should reuse connections and tolerate an idle connection being closed by the other side.

These requirements explain several operational symptoms. A client that opens a new connection for every query wastes CPU on both ends and can exhaust server resources; the RFC recommends a local request aggregator where many applications need DNS. A server that immediately closes connections forces repeated handshakes and adds latency. Using the TLS close-notify handshake lets the server move the TCP TIME-WAIT state to the client, which matters on busy resolvers. Clients that keep a list of servers known to support TLS can also detect a downgrade attempt: an address that previously worked but now refuses TLS should be treated as suspicious rather than silently replaced with plaintext.

## Verification checklist

1. Confirm the listener accepts TCP 853 and no cleartext DNS on that port.
2. Confirm the TLS certificate validates against the expected CA or pin.
3. Confirm a strict client rejects a mismatched certificate without falling back to plaintext.
4. Confirm query and reply framing uses the two-octet length prefix.
5. Confirm pipelined queries are matched correctly by message ID.
6. Confirm monitoring sees the expected port 853 flows and alerts are actionable.

## References

- [RFC 7858: Specification for DNS over Transport Layer Security (TLS)](https://www.rfc-editor.org/rfc/rfc7858) — IETF, May 2016. Accessed 2026-11-24.
- [RFC 1035: Domain names - implementation and specification](https://www.rfc-editor.org/rfc/rfc1035) — IETF, November 1987. Accessed 2026-11-24.
- [RFC 7766: DNS Transport over TCP - Implementation Requirements](https://www.rfc-editor.org/rfc/rfc7766) — IETF, March 2016. Accessed 2026-11-24.
- [RFC 7830: The EDNS(0) Padding Option](https://www.rfc-editor.org/rfc/rfc7830) — IETF, May 2016. Accessed 2026-11-24.
- [RFC 8467: Padding Policies for EDNS(0)](https://www.rfc-editor.org/rfc/rfc8467) — IETF, October 2018. Accessed 2026-11-24.
- [RFC 7525: Recommendations for Secure Use of TLS and DTLS (BCP 195)](https://www.rfc-editor.org/rfc/rfc7525) — IETF, May 2015. Accessed 2026-11-24.
- [RFC 7626: DNS Privacy Considerations](https://www.rfc-editor.org/rfc/rfc7626) — IETF, August 2015. Accessed 2026-11-24.
