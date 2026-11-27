---
title: DNS over HTTPS and DNS over TLS
aliases:
  - DoH and DoT
  - DNS over HTTPS
  - DNS over TLS
tags:
  - digital-forensics
  - network-forensics
  - dns
  - encryption
type: concept
status: reviewed
created: 2026-11-27
updated: 2026-11-27
category: Encrypted Protocols
difficulty: advanced
---

# DNS over HTTPS and DNS over TLS

> [!info]+ Key idea
>
> DoH and DoT encrypt the DNS query and response between client and resolver. A network observer can still see endpoints, ports, timing, and sizes, but cannot read the queried name from the encrypted payload. Investigators must use resolver logs or endpoint evidence for names.

This note follows the five depth levels used in the digital forensics vault. Protocol facts come from RFC 8484, RFC 7858, and related RFCs. Command output shown is illustrative and not captured. Code validation is `NOT_TESTED` because nothing was executed while writing. Background on DNS and TLS belongs to `01-Networking-Fundamentals/` and `04-Cryptography/`; this note adds forensic depth only.

> [!warning]+ Do not claim payload inspection
>
> A passive observer of DoH or DoT cannot read the DNS question or answer from the encrypted traffic. Do not report a queried domain from a packet capture of encrypted DNS unless a separate source, such as a resolver log or endpoint record, supports it. State the limitation in every finding.

---

## 1. Fundamentals: Definition, Purpose, and Terminology

### 1.1 The problem both protocols solve

Classic DNS queries and responses are usually sent in cleartext over UDP port 53. Any device on the path can read the question, modify the answer, or redirect the query. [[DNS-Analysis]] covers cleartext analysis. RFC 7626 documents the privacy concerns. RFC 7258 states that pervasive monitoring is an attack. DoH and DoT protect the client-to-resolver hop by carrying DNS inside an encrypted transport.

The two protocols solve the same confidentiality and integrity problem on the wire with different transports. DoT uses TLS directly on a dedicated port. DoH uses HTTPS and maps each query and response to an HTTP exchange. Neither protocol provides DNSSEC response validation. RFC 8484 and RFC 7858 both state that DNSSEC and the encrypted transport are independent and compatible, each solving a different problem.

### 1.2 Definitions

DoT stands for DNS over TLS and is specified in RFC 7858, published in May 2016. It establishes a TLS session over TCP and sends DNS messages inside that session. DoH stands for DNS over HTTPS and is specified in RFC 8484, published in October 2018. It carries a DNS message inside an HTTPS request and response using the media type `application/dns-message`.

A recursive resolver is the server that performs lookup on behalf of a client. A stub resolver is the client component that sends queries. Both RFCs focus on the stub-to-recursive hop. They do not change recursive-to-authoritative traffic.

### 1.3 Ports and transport

| Property | Classic DNS | DoT | DoH |
|---|---|---|---|
| Transport | UDP and TCP | TCP with TLS | HTTPS, HTTP/2 recommended |
| Default port | 53 | 853 | 443 |
| Encryption | None | TLS | TLS via HTTPS |
| Framing | DNS wire format | Two-octet length prefix | HTTP body or URL parameter |
| Observer can read question | Yes | No | No |

RFC 7858 states that a DoT server must listen on TCP port 853 by default, and a client must connect to port 853 unless both sides agree otherwise. An alternative port must not be port 53. The RFC also records that IANA reserved the same port number over UDP for the proposed DNS-over-DTLS protocol. RFC 8484 requires the `https` URI scheme, so DoH normally uses port 443 and shares that port with other HTTPS traffic.

### 1.4 Why this matters in forensics

Cleartext DNS gave investigators a simple source of names. DoH and DoT remove that source. An investigator who relied only on network capture must now find names elsewhere. RFC 8484 explicitly notes that filtering or inspection systems relying on unsecured DNS will not function in a DoH environment because of TLS confidentiality and integrity protection.

This is a visibility change, not proof of malicious intent. Legitimate operating systems, browsers, and applications use encrypted DNS. A finding must state that names were unavailable from the network source and then identify which other source supplied them. [[Network-Forensic-Limitations]] frames the general problem.

### 1.5 Terminology used in this note

- Ciphertext: encrypted data that cannot be read without the keys.
- On-path observer: a device positioned between client and server.
- Stub-to-recursive: the hop from an endpoint's resolver component to the recursive server.
- Media type: an identifier for the format of an HTTP body, here `application/dns-message`.
- Base64url: a URL-safe variant of base64 that omits padding characters in DoH GET requests.
- Padding: extra bytes added to a DNS message to reduce size-based correlation.
- Key pinning: binding a client to a specific server public key, described in RFC 7858.

---

## 2. Technical Internals: Message Structure and Protocol Behavior

### 2.1 DoT message structure

RFC 7858 states that all messages in the TLS session, both requests and responses, must use the two-octet length field described in RFC 1035 section 4.2.2. The two bytes give the length of the following DNS message. The DNS message itself uses the standard wire format with header, question, answer, authority, and additional sections. The length prefix exists because TCP is a byte stream and the receiver needs a boundary.

```mermaid
flowchart TD
  A["Client DNS stub"] --> B["TCP connection to port 853"]
  B --> C["TLS handshake and server authentication"]
  C --> D["Two octet length field"]
  D --> E["DNS wire format message"]
  E --> F["TLS record with ciphertext"]
  F --> G["Network observer sees TCP and TLS metadata"]
  G --> H["Recursive resolver decrypts and processes"]
```

The diagram shows that the DNS message exists only inside the TLS session. The observer sees the TCP connection and TLS records. The length prefix and DNS fields are inside the encrypted stream.

### 2.2 DoT session behavior

The first data exchange on the TCP connection must be the TLS handshake. RFC 7858 forbids cleartext DNS on port 853 and on any port used for DoT, even after a failed handshake. Clients should remember servers that do not support DoT and avoid them for a reasonable period. Clients should reuse one connection rather than opening a new connection per query, and they should pipeline multiple queries without waiting for each reply.

Because responses can arrive out of order, the client must match responses to outstanding queries using the Message ID. If the response contains a question section, the client must also match QNAME, QCLASS, and QTYPE. This matching detail matters for an analyst reconstructing sessions: query and response order in the stream does not guarantee pairing.

### 2.3 DoT privacy profiles

RFC 7858 defines two profiles. The opportunistic privacy profile does not require authentication of the server, so it provides privacy only when no active on-path attacker is present. The out-of-band key-pinned profile requires the client to have a trusted set of SPKI fingerprints. The fingerprint is the SHA-256 hash of the DER-encoded ASN.1 representation of the Subject Public Key Info, represented as a base64 string. A client using this profile connects only to servers it can authenticate, which helps detect person-in-the-middle and downgrade attempts.

A forensic investigator generally cannot tell which profile a client used from the network alone. That is an endpoint configuration question.

### 2.4 DoH message structure

RFC 8484 maps each DNS query and response pair to one HTTP exchange. Servers must implement both GET and POST. The only mandatory media type is `application/dns-message`, whose payload is a single DNS message in the wire format used for DNS over UDP, as defined in RFC 1035. The RFC notes that this format differs from DoT, which uses the two-length-byte format. The maximum DNS message size for the media type is 65535 bytes.

For GET, the client encodes the DNS message with base64url, omits padding characters, and places it in the `dns` variable of the URI template. For POST, the message is the HTTP request body without base64 encoding. The following example is quoted from RFC 8484 and is a specification example, not captured traffic.

```http
:method = GET
:scheme = https
:authority = dnsserver.example.net
:path = /dns-query?dns=AAABAAABAAAAAAAAA3d3dwdleGFtcGxlA2NvbQAAAQAB
accept = application/dns-message
```

Explanation. The `dns` value is the base64url encoding of a DNS query for `www.example.com`. The path and authority come from a URI template that the client is configured with out of band. RFC 8484 states that a client must not switch to a different URI merely because it discovered one outside its configuration.

The POST form from the same RFC example places 33 bytes of DNS wire format in the body with `content-type: application/dns-message`. Those bytes begin with the DNS header and are not base64 encoded.

### 2.5 DoH identifiers and caching

RFC 8484 recommends that clients using `application/dns-message` set the DNS ID to 0 in every request. HTTP correlates the request and response, so a varying ID would cause semantically equivalent queries to be cached separately. A successful HTTP 2xx status is used for any valid DNS response, even when the DNS response code indicates SERVFAIL or NXDOMAIN. Non-successful HTTP status codes do not carry a reply to the DNS question.

The RFC requires a DoH server to assign an HTTP freshness lifetime no greater than the smallest TTL in the answer section. It also requires clients to account for the `Age` header when calculating the remaining DNS TTL. HTTP/2 is the minimum recommended version because earlier HTTP versions give poor performance.

### 2.6 What encryption leaves visible

Both protocols hide the DNS payload. The observer still sees source and destination addresses, destination port, timing, packet sizes, flow duration, and TLS handshake metadata. For DoT, the dedicated port 853 is a strong indicator that the connection is DNS, even though the question is hidden. For DoH, traffic on port 443 can be mixed with other HTTPS traffic, which makes classification harder.

RFC 8484 notes several correlation features that remain at higher layers. The client IP address is visible. Long-lived connections group requests. Session resumption links TLS connections. HTTP headers such as cookies, User-Agent, and Accept-Language can identify a client. The RFC recommends that DoH clients not accept cookies unless a use case requires them. RFC 7858 notes that traffic analysis based on timing and sizes is not prevented by DNS over TLS and suggests padding as a partial mitigation. RFC 7830 defines the EDNS(0) padding option, and RFC 8467 discusses padding policies.

### 2.7 Illustrative label structure

The following text describes categories an analyst can observe. It is illustrative and not captured output.

```text
transport: TCP
source: <client address>
destination: <resolver address>
destination port: 853 or 443
start time and duration: <recorded with timezone>
bytes and packet counts: <recorded>
TLS handshake fields: <version and cipher suite where visible>
DNS question: not available from this capture
```

Interpretation. These observations support a statement about a connection to a resolver. They do not support a statement about the name that was queried.

---

## 3. Forensic Analysis: Observation, Interpretation, and Limits

### 3.1 Separating layers

> [!note]+ Observation and interpretation
>
> Observation: the capture shows repeated TCP connections to a resolver address on port 853 at short intervals, with small uniform request sizes. Interpretation: the client likely uses DoT and produced repeated small queries. Unsupported conclusion: the queries were for a specific domain. That needs resolver or endpoint evidence.

### 3.2 Observable evidence

The examiner can observe endpoint addresses, ports, connection starts and ends, byte counts, packet sizes, inter-arrival times, TLS records, and visible handshake values. For DoH, HTTP-level details are inside TLS and are not observable to a passive network observer. For DoT, the port reveals the protocol class but not the question.

### 3.3 Supported conclusions

A connection to port 853 supports a statement that the client used a service associated with DoT, subject to local configuration exceptions. Repeated connections at regular intervals support a statement about timing behavior. A large encrypted transfer supports a statement about volume. A resolver log can supply the queried name, and that name can be correlated with the network connection by time and client address.

### 3.4 Unsupported conclusions

A packet capture alone cannot supply the queried domain, the answer, the DNS response code, or the TTL. It cannot distinguish a browser's DoH query from another HTTPS request to the same address unless configuration evidence supports it. It cannot prove that a device was compromised because it used encrypted DNS.

### 3.5 Alternative explanations

Regular small connections may be normal resolver activity, a health check, or application telemetry. A switch from port 53 to encrypted DNS may result from an operating system update or enterprise policy. A rare resolver address may be a configured privacy service, not an attacker-controlled server. The examiner lists alternatives and seeks configuration evidence.

### 3.6 Detection limits

Detection based on port 853 is straightforward but not definitive, because the port can be changed by mutual agreement and other services could use it. Detection of DoH based on port 443 is difficult because it blends with ordinary HTTPS. Research on website fingerprinting and traffic classification exists, but such methods are not reliable enough for a standalone forensic claim. Report them as leads at most.

### 3.7 Correlation strategy

Names come from three practical sources. First, a recursive resolver under the organization's control can log the client address and queried name. Second, an endpoint can supply browser configuration, resolver settings, or application logs. Third, endpoint process and network telemetry can link a process to a connection at a recorded time. [[DNS-Logs]] covers resolver logging. [[Event-Correlation]] covers alignment of sources. All timestamps need a documented timezone and clock source.

---

## 4. Practical Implementation: Observing What Remains

### 4.1 Objective

Use an authorized laboratory network to observe DoT and DoH connections and confirm which fields remain visible. The goal is to document absence of content, not to recover names.

### 4.2 Prerequisites

A lab client, a resolver you control, a capture point on the path, and permission to monitor. Configure the client to use DoT or the DoH URI template provided by the lab. Record the configuration step as endpoint evidence.

### 4.3 Observing DoT

```bash
# Illustrative only. NOT_TESTED.
# Observe connections to the DoT port without reading payload.
tcpdump -i eth0 -nn -s0 'tcp port 853' -w dot-lab.pcap
```

Explanation. The filter selects TCP port 853. `-nn` avoids name resolution during capture. `-s0` records full packet bytes. The output file is a derived record. Expected observation is TCP and TLS metadata. The DNS question is not readable in this capture. Interpretation: packet counts and timing are available; names are not.

### 4.4 Observing possible DoH

```bash
# Illustrative only. NOT_TESTED.
# Observe HTTPS traffic to the lab resolver address.
tcpdump -i eth0 -nn -s0 'host <resolver-address> and tcp port 443' -w doh-lab.pcap
```

Explanation. The filter selects HTTPS traffic to a known resolver address. Because port 443 carries many services, the capture may contain unrelated traffic. The DNS message is inside TLS and cannot be read from this capture without keys from an endpoint, which is outside the scope of passive observation. Interpretation: treat the result as candidate connections, not confirmed DNS queries.

### 4.5 Illustrative analysis with TShark

```bash
# Illustrative only. NOT_TESTED.
# List conversations and visible TLS handshake fields.
tshark -r dot-lab.pcap -q -z conv,tcp
tshark -r dot-lab.pcap -Y 'tls.handshake.type == 1' -T fields -e ip.src -e ip.dst -e tls.handshake.extensions_server_name
```

Explanation. The first command summarizes TCP conversations from the capture. The second attempts to display ClientHello server name values where present. Those values are TLS handshake metadata, not DNS questions. For DoT the server name may be absent or unrelated to queried domains. For DoH with TLS 1.3 and encrypted client hello, even the server name may be unavailable. Interpretation: any displayed name is a TLS observation, not a DNS observation.

### 4.6 Decoding an RFC example, not captured traffic

```python
from __future__ import annotations

import base64
from urllib.parse import parse_qs, urlparse

# Example value quoted from RFC 8484. This is a specification example,
# not traffic captured during an investigation.
uri = "https://dnsserver.example.net/dns-query?dns=AAABAAABAAAAAAAAA3d3dwdleGFtcGxlA2NvbQAAAQAB"
value = parse_qs(urlparse(uri).query)["dns"][0]
wire = base64.urlsafe_b64decode(value + "=" * (-len(value) % 4))
print(len(wire), wire.hex())
```

Objective. Show how a DoH GET parameter becomes a DNS wire message. Dependencies: Python 3 standard library. Expected output is the message length and hexadecimal bytes matching the RFC example. Interpretation: the example decodes because the RFC published the encoded value. In a real investigation, the analyst does not have this value from passive capture. The validation label is `NOT_TESTED`.

Evidence-integrity implication. This exercise uses a published example. Do not present decoded example data as case evidence.

### 4.7 Enterprise logging illustration

An organization that operates its own resolver can log the client address, timestamp, queried name, response code, and policy decision at the resolver. That log is an endpoint or service record, not a network payload observation. The following JSON shows the categories to look for and is invented.

```json
{
  "timestamp": "2026-11-27T10:02:11Z",
  "client": "<lab client address>",
  "transport": "dot",
  "qname": "lab.example.invalid",
  "qtype": "A",
  "rcode": "NOERROR",
  "policy": "allowed"
}
```

Interpretation. This record can supply the name that the network capture cannot. It must be handled as its own evidence source with a hash and retention record. See [[Log-Integrity]] in `08-Log-Analysis/` for log handling principles, expressed there as path text.

### 4.8 Common errors and responses

| Symptom | Likely cause | Response |
|---|---|---|
| No DNS names in capture | Encryption is working as designed | Use resolver or endpoint logs |
| Port 853 traffic not classified | Non-default port or other service | Verify with endpoint configuration |
| DoH not distinguishable from HTTPS | Shared port 443 | Do not classify without configuration evidence |
| TLS server name missing | TLS 1.3 or encrypted client hello | State that the field was unavailable |
| Resolver log and capture times differ | Timezone or clock drift | Normalize with documented offsets |

---

## 5. Advanced: Privacy, Visibility, and Cross-Source Work

### 5.1 Privacy impact summarized

RFC 8484 states that DoH encrypts DNS traffic and authenticates the server, mitigating passive surveillance and active diversion. Using port 443 and sharing a connection with other HTTPS traffic makes analysis harder. RFC 7858 gives DoT similar protections on a dedicated port. Both leave correlation features: addresses, timing, sizes, connection reuse, and TLS session behavior. Padding reduces but does not eliminate size leakage. RFC 8467 discusses padding policies, and RFC 7858 warns that simple padding alone may not defeat traffic analysis.

### 5.2 Enterprise positions

Enterprises have competing interests. Encrypted DNS protects users from on-path manipulation, but it can bypass internal filtering and deny security teams name-level visibility. RFC 8484 notes that systems relying on unsecured transport will not function. An organization may operate its own encrypted resolver, configure clients explicitly, and log at that resolver. The forensic value comes from the log, not from inspecting the encrypted channel.

Policy must be documented. A client that silently switches to an external DoH provider changes where logs exist. An investigator should compare the client's effective resolver configuration with the expected enterprise setting.

### 5.3 Detection limits and research

Traffic analysis research attempts to classify encrypted DNS or identify destinations from timing and size patterns. These methods depend on the traffic mix, padding, and application version. They produce probabilities, not certainties. In a forensic report they belong in the alternative explanations or leads section, never as the sole basis for a claim about a queried name. [[Network-Anomaly-Detection]] discusses the broader limits of behavioral detection.

### 5.4 Correlation with endpoint logs

The strongest method is to align a resolver log with endpoint evidence. A browser configuration file can show the DoH URI template. An operating system setting can show the DoT resolver address. Process creation records can show which application started near the connection time. [[DNS-Logs]], [[Network-Timeline-Analysis]], and [[Event-Correlation]] provide the methods. The report must state that the name came from the log and the connection came from the capture.

### 5.5 Encrypted evidence and bootstrapping

RFC 8484 describes a bootstrapping problem. A DoH client cannot use its DoH server to resolve the server's own hostname. Strategies include making the initial resolution part of configuration, using IP-based URIs with matching certificates, or resolving the hostname through traditional DNS or another DoH server while still authenticating the connection. For an investigator, this means early startup traffic may follow a different path than later queries. Do not assume all DNS from a device used the same transport.

### 5.6 Anti-forensic considerations

An actor who controls an endpoint can point it at a resolver outside organizational logging, producing a blind spot. An actor who controls a resolver can return false answers. DoH and DoT do not validate answer correctness; DNSSEC does that. Absence of a name in enterprise logs is therefore weak evidence when clients can choose their resolver. State this explicitly.

### 5.7 Limitations summary

- A passive capture of DoH or DoT does not reveal the DNS question or answer.
- Port 853 suggests DoT but is not definitive; DoH shares port 443.
- TLS 1.3 and encrypted client hello can hide handshake fields.
- Traffic analysis remains possible at the metadata level but is not a reliable name-level method.
- Resolver logs and endpoint configuration are separate evidence sources.
- Padding reduces size correlation but does not remove it.
- DNSSEC validation is independent of transport encryption.

> [!important]+ Reporting rule
>
> State the transport observed, the visible metadata, the source of any queried name, and the limitation on payload inspection. Separate observation, interpretation, and assumption. Never claim that encrypted DNS payload was read from a network capture alone.

---

## References

- [RFC 8484: DNS Queries over HTTPS (DoH)](https://www.rfc-editor.org/rfc/rfc8484.txt) — P. Hoffman and P. McManus, IETF. October 2018. Accessed 2026-11-27.
- [RFC 7858: Specification for DNS over Transport Layer Security (TLS)](https://www.rfc-editor.org/rfc/rfc7858.txt) — Z. Hu, L. Zhu, J. Heidemann, A. Mankin, D. Wessels, and P. Hoffman, IETF. May 2016. Accessed 2026-11-27.
- [RFC 7626: DNS Privacy Considerations](https://www.rfc-editor.org/rfc/rfc7626.txt) — S. Bortzmeyer, IETF. August 2015. Accessed 2026-11-27.
- [RFC 7830: The EDNS(0) Padding Option](https://www.rfc-editor.org/rfc/rfc7830.txt) — A. Mayrhofer, IETF. May 2016. Accessed 2026-11-27.
- [RFC 8467: Padding Policies for Extension Mechanisms for DNS](https://www.rfc-editor.org/rfc/rfc8467.txt) — A. Mayrhofer, IETF. October 2018. Accessed 2026-11-27.
- [RFC 1035: Domain names - implementation and specification](https://www.rfc-editor.org/rfc/rfc1035.txt) — P. Mockapetris, IETF. November 1987. Accessed 2026-11-27.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446.txt) — E. Rescorla, IETF. August 2018. Accessed 2026-11-27.
- [NIST SP 800-86, Guide to Integrating Forensic Techniques into Incident Response](https://csrc.nist.gov/pubs/sp/800/86/final) — NIST. August 2006. Historical guidance. Accessed 2026-11-27.
