---
title: TLS Packet
aliases:
  - TLS Record
  - TLS Handshake Packet
  - RFC 8446
tags:
  - packet-analysis
  - tls
  - cryptography
  - rfc-8446
type: concept
status: reviewed
created: 2026-11-25
updated: 2026-11-25
---

# TLS Packet

> [!info]+ Key idea
>
> TLS wraps application traffic in encrypted records and negotiates the keys and algorithms in a handshake. After the handshake, an observer can still see record boundaries, sizes, and timing, but not the URLs or payloads inside. Analysts therefore focus on the visible handshake fields, certificate metadata, and traffic patterns to tell legitimate encryption from downgrade attempts, malicious servers, and covert channels.

## Standards and versions

Transport Layer Security is standardised by the IETF. TLS 1.2 is defined in RFC 5246 and TLS 1.3 in RFC 8446. TLS 1.3, published in 2018, is the current version and simplifies the handshake, removes insecure algorithms, and encrypts more of the exchange. Earlier versions including SSLv3 and TLS 1.0 and 1.1 are deprecated and should not be used. The cryptographic background on ciphers and key exchange is in `04-Cryptography/`.

TLS runs on top of TCP, normally on port 443 for HTTPS, and QUIC uses TLS 1.3 handshake messages inside UDP-based QUIC packets, as noted in [[UDP-Packet]] and [[HTTP-Packet]]. The encapsulation chain for HTTPS is shown below.

```mermaid
flowchart TD
    HTTP["HTTP request or response"]
    TLS["TLS record with content type version and length"]
    TCP["TCP segment with sequence numbers"]
    IP["IPv4 or IPv6 packet"]
    HTTP --> TLS
    TLS --> TCP
    TCP --> IP
```

## The TLS record layer field table

All TLS data is carried in records. The table below follows the record format common to TLS 1.2 and TLS 1.3 as described in RFC 5246 and RFC 8446.

| Field | Size in bytes | Purpose and normal value |
|---|---:|---|
| Content type | 1 | Identifies the type of the payload, for example 20 change cipher spec, 21 alert, 22 handshake, 23 application data |
| Legacy record version | 2 | For compatibility, typically 0x0303 for TLS 1.2 and also often 0x0303 in TLS 1.3 records |
| Length | 2 | Length of the payload in bytes, maximum 2^14 for plaintext records |
| Payload | Variable | The handshake message, alert, or encrypted application data |

> [!note]+ The version field is misleading in TLS 1.3
>
> For compatibility with middleboxes, TLS 1.3 records still commonly carry the legacy version value 0x0303, which looks like TLS 1.2. The real version is negotiated in the handshake through the supported_versions extension. An analyst who trusts only the record version field will misidentify TLS 1.3 sessions.

## The TLS handshake

The handshake establishes the version, cipher suite, keys, and identities. The exchange differs notably between TLS 1.2 and TLS 1.3.

In TLS 1.2 the client sends a ClientHello with a random value, supported cipher suites, and extensions. The server replies with a ServerHello choosing a cipher suite, then sends its certificate, a server key exchange message where needed, and a ServerHelloDone. The client verifies the certificate, sends its key exchange data, and a ChangeCipherSpec message, followed by an encrypted Finished message. The server responds with its own ChangeCipherSpec and Finished. Application data follows.

In TLS 1.3 the client sends a ClientHello containing key share values for one or more groups. The server responds with a ServerHello containing its own key share, and from that point most handshake messages are encrypted. The certificate and other parameters are sent within the encrypted handshake. This reduces round trips and hides more metadata. A 1-RTT handshake is typical, and a 0-RTT mode exists for resumed sessions with a replay risk that applications must manage.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello with cipher suites and key share
    S->>C: ServerHello with selected cipher and key share
    S->>C: Encrypted extensions and certificate
    S->>C: Finished
    C->>S: Finished
    Note over C,S: Application data can now be encrypted
```

The diagram represents the TLS 1.3 flow in simplified form. The important observation for an analyst is how much of the server's information is encrypted compared with TLS 1.2.

## Common handshake message types

Handshake messages have their own type byte inside the record payload. The following are frequently seen.

| Type | Name | Purpose |
|---:|---|---|
| 1 | ClientHello | Client proposes version, random, cipher suites, and extensions |
| 2 | ServerHello | Server selects parameters and provides its random and key share |
| 4 | NewSessionTicket | Server provides a ticket for session resumption |
| 8 | EncryptedExtensions | TLS 1.3 extensions sent under encryption |
| 11 | Certificate | Server or client certificate chain |
| 12 | ServerKeyExchange | Key exchange parameters in TLS 1.2 |
| 13 | CertificateRequest | Server requests a client certificate |
| 14 | ServerHelloDone | End of server hello in TLS 1.2 |
| 15 | CertificateVerify | Proof of possession of the certificate private key |
| 16 | ClientKeyExchange | Client key exchange data in TLS 1.2 |
| 20 | Finished | Confirms the handshake and integrity of prior messages |

## Extensions and what they reveal

Extensions are carried in the ClientHello and ServerHello and are a rich source of information even when the rest of the handshake is encrypted.

- server_name, commonly called SNI, carries the hostname the client wants. It is visible in TLS 1.2 and in TLS 1.3 unless encrypted client hello is used. See [[DNS-Packet]] for how the name is resolved.
- supported_versions lists the versions the client accepts and is the reliable way to identify TLS 1.3.
- supported_groups lists the elliptic curves or finite-field groups for key exchange.
- signature_algorithms lists the algorithms the client accepts for signatures.
- application_layer_protocol_negotiation, abbreviated ALPN, identifies the application protocol such as `http/1.1` or `h2`.
- key_share carries the client's key exchange value in TLS 1.3.
- session_ticket allows resumption.

The combination of extension order, supported groups, cipher suites, and other values forms a client fingerprint. The JA3 method hashes these fields to produce an identifier for a TLS client implementation, and JA3S does the same for servers. Security products use these fingerprints to detect malware that uses unusual TLS stacks, even when the destination is encrypted. Fingerprints are a heuristic and change when software is updated, so they must be maintained.

## Normal versus abnormal behaviour

Normal TLS traffic has a complete handshake followed by application data records. The certificate matches the server name, the version is current, the cipher suite is strong, and record sizes are consistent with the application. The SNI value in the ClientHello matches the Host header in the HTTP request after decryption.

Abnormal behaviour includes the following.

- A ClientHello advertising only old versions or weak cipher suites, which may indicate an old client or a downgrade attempt.
- A server selecting a weak cipher suite despite a strong one being offered, which may indicate a misconfiguration or an active downgrade.
- A certificate whose subject does not match the SNI or Host, which may indicate a malicious server or a man-in-the-middle.
- A self-signed certificate where a trusted one is expected.
- Missing SNI in a ClientHello that should have it, which may indicate a client attempting to hide the destination or an encrypted client hello.
- A record length distribution that is highly regular or unusually small, which may indicate a covert channel or a heartbeat-style probe.
- Alerts appearing immediately after the handshake, which may indicate a failed validation.
- TLS on an unexpected port, which may be a covert channel or a misconfigured service.

> [!tip]+ Certificate metadata is visible in TLS 1.2
>
> In a TLS 1.2 handshake the certificate is sent in plaintext, so an analyst can read the subject, issuer, validity dates, and subject alternative names directly from the capture. In TLS 1.3 the certificate is encrypted, so this information is not available to a passive observer. This difference is one of the biggest practical changes between the versions.

## How attackers abuse TLS

Downgrade attacks try to force a client and server to use an older, weaker version or cipher suite. An attacker in the middle can modify the ClientHello or drop the supported_versions extension so the parties fall back to TLS 1.2 or earlier. TLS 1.3 includes mechanisms to prevent downgrade, and the supported_versions extension reveals an attempt. Detection monitors for unexpected version negotiation and for weak cipher suites.

Malicious certificates and man-in-the-middle proxies are a second concern. An attacker who can issue or steal a certificate for a domain, or who controls a trusted root, can present a valid-looking certificate and decrypt traffic. Certificate Transparency logs help detect mis-issued certificates. In a corporate environment, TLS inspection proxies deliberately terminate and re-encrypt traffic; an analyst must know whether such a proxy is in the path before interpreting a certificate.

Historical vulnerabilities show why version visibility matters. Heartbleed, disclosed in 2014, affected certain OpenSSL implementations of the TLS heartbeat extension and allowed reading memory from a server. POODLE exploited SSLv3 padding. These are largely patched, but they illustrate why deprecated versions must be disabled and why an analyst should alert on their use.

TLS is also used to conceal command-and-control and exfiltration traffic. Malware may connect to an attacker-controlled server with a valid certificate, so the traffic looks like ordinary HTTPS. Detection then relies on JA3 fingerprints, certificate properties such as issuer and lifetime, SNI reputation, and traffic patterns such as beaconing. See [[Anomaly-Detection-Packets]] for the behavioural side.

> [!warning]+ Authorized lab only
>
> Generate TLS test traffic only against local services you control on a lab network such as 192.168.56.0/24. Use self-signed certificates created for the lab, never real credentials and never third-party domains. If you demonstrate a downgrade or a malicious certificate, do it against your own service and verify that the client rejects it or that your detection rule alerts. Remove test certificates and services during cleanup.

## Detection and remediation

Remediation includes disabling deprecated versions and weak ciphers, enabling certificate validation and Certificate Transparency monitoring, using modern key exchange with forward secrecy, and keeping TLS libraries patched. Where TLS inspection is used, document it so analysts do not mistake the proxy for an attacker.

The following commands inspect TLS in a prepared capture.

```bash
# List TLS ClientHello messages with SNI and supported versions
tshark -r lab.pcap -Y "tls.handshake.type == 1" -T fields -e frame.number -e ip.dst -e tls.handshake.extensions_server_name -e tls.handshake.version

# Show all TLS alerts
tshark -r lab.pcap -Y tls.alert_message -T fields -e frame.number -e tls.alert_message.level -e tls.alert_message.desc

# Show cipher suites offered in the first ClientHello
tshark -r lab.pcap -Y "tls.handshake.type == 1" -T fields -e tls.handshake.ciphersuite | head -n 20
```

The first command extracts the SNI and version from ClientHello messages, which helps identify the destination and detect old versions. The second prints alert levels and descriptions. The third lists cipher suites; note that a field may appear multiple times per packet and that field names vary between Wireshark versions, so verify them against your display filter reference. Syntax is explained in [[Packet-Filtering-Fundamentals]].

```python
from scapy.all import PcapReader, TCP, Raw

with PcapReader("lab.pcap") as reader:
    for pkt in reader:
        if TCP in pkt and Raw in pkt:
            data = bytes(pkt[Raw].load)
            if len(data) > 5 and data[0] == 0x16 and data[5] == 0x01:
                print(f"ClientHello candidate, {len(data)} bytes")
```

This Scapy script identifies likely ClientHello records by checking that the record content type is 0x16, meaning handshake, and that the handshake message type at offset five is 0x01, meaning ClientHello, assuming no TLS extension changes that layout. Scapy does not fully dissect TLS, so raw byte inspection is common for focused tasks. For reliable parsing of SNI and extensions, use tshark with -T fields or a specialised TLS parsing library. SNI appears as length-prefixed bytes inside the extension section and cannot be extracted reliably with a simple regular expression.

## Practical lab workflow

1. Visit a local HTTPS service you control and capture the handshake, identifying the record layer and the ClientHello and ServerHello messages.
2. Extract the SNI, supported versions, and ALPN values and compare them with the actual service configuration.
3. Compare a TLS 1.2 handshake with a TLS 1.3 handshake and note which messages are encrypted in the newer version.
4. In the lab only, connect with an old cipher configuration and verify that your detection check flags the weak offer.
5. Generate a connection to a service using a self-signed certificate and observe the client's alert in the capture.
6. Confirm that the client rejects the untrusted certificate and record the evidence.
7. Remove test certificates and restore configuration during cleanup.

## Advanced considerations

Encrypted Client Hello, abbreviated ECH, encrypts the SNI and other extensions so a passive observer cannot see the requested hostname. This improves privacy but removes a common detection input. Organisations adapt by controlling their resolvers and using other telemetry, a trade-off that is actively evolving and should be rechecked against current documentation.

TLS 1.3 0-RTT resumption reduces latency but allows a recorded early-data request to be replayed. Applications must ensure that operations performed in 0-RTT are safe to repeat. From a capture view, 0-RTT appears as early application data before the handshake completes.

JA3 and JA3S fingerprints are widely used but not standardised, and their values depend on the exact ClientHello fields. When documenting a fingerprint, record the tool version and the raw field values so another analyst can reproduce it. Treat a matching fingerprint as a lead, not proof of a specific malware family.

## Common mistakes and misconceptions

The first mistake is reading the version from the record header. TLS 1.3 records commonly carry the legacy value that looks like TLS 1.2, so the negotiated version must be taken from the supported_versions extension. An analyst who reports a version from the record header alone may be wrong, and that error can lead to an incorrect conclusion about whether deprecated protocol support is present.

A second mistake is assuming that the server certificate is visible. In TLS 1.2 it normally is, because the certificate travels in plaintext. In TLS 1.3 it is encrypted, so a passive capture does not show the subject, issuer, or validity dates. A report that claims to have read a certificate from a TLS 1.3 session without keys should be treated as suspect.

A third mistake is treating JA3 or JA3S as proof of a particular tool or malware family. A fingerprint is a hash of handshake fields, and different software can produce the same value. Updates change the fields and therefore the fingerprint. Use a match as a lead for further investigation, not as a conclusion, and record the field values alongside the hash so the result can be reproduced.

A fourth mistake is assuming that encryption means nothing can be analysed. Record sizes, timing, destination addresses, SNI when it is not encrypted, and ALPN values remain visible and are enough for many detections, including beaconing and unusual destination analysis. The limits are described in [[Anomaly-Detection-Packets]].

Finally, do not assume that every TLS session on port 443 is HTTPS over TCP. QUIC uses UDP and its own handshake, and other protocols use TLS on other ports. Identify the transport and the ALPN value before deciding which application decoder applies, as noted in [[UDP-Packet]] and [[HTTP-Packet]].

## Where to go next

Read [[TCP-Packet]] and [[UDP-Packet]] for the transports, [[HTTP-Packet]] for the traffic inside TLS, [[DNS-Packet]] for name resolution, and [[Anomaly-Detection-Packets]] for fingerprinting and beacon detection. Cryptographic background is in `04-Cryptography/` and web security in `07-Web-Security/`.

## References

- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, 2018. Accessed 2026-11-25.
- [RFC 5246: The Transport Layer Security (TLS) Protocol Version 1.2](https://www.rfc-editor.org/rfc/rfc5246) — IETF, 2008. Accessed 2026-11-25.
- [RFC 9001: Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001) — IETF, 2021. Accessed 2026-11-25.
- [Wireshark: TLS Dissector](https://www.wireshark.org/docs/dfref/t/tls.html) — Wireshark documentation team, current. Accessed 2026-11-25.
- [JA3: TLS Client Fingerprinting](https://github.com/salesforce/ja3) — Salesforce, current. Accessed 2026-11-25.
- [Scapy documentation](https://scapy.readthedocs.io/en/latest/) — Scapy contributors, current. Accessed 2026-11-25.
- [MITRE ATT&CK: Encrypted Channel](https://attack.mitre.org/techniques/T1573/) — MITRE, current. Accessed 2026-11-25.
