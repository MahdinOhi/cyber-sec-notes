---
title: IPsec
aliases:
  - IP Security
  - IPsec VPN
  - AH and ESP
tags:
  - network-security
  - vpn
  - ipsec
  - protocols
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# IPsec

> [!info]+ Key idea
>
> IPsec (Internet Protocol Security) is a suite of protocols that protects IP packets at the network layer. It can authenticate and encrypt traffic between hosts or between entire networks, using security associations negotiated by the Internet Key Exchange (IKE) protocol. It is the foundation of most site-to-site VPNs.

> [!important]+ Where this note sits
>
> IPsec is defined by RFCs 4301 through 4309, with IKEv2 in RFC 7296. This note explains architecture, packet structures, modes, key exchange, and NAT traversal. [[VPN-Technologies]] compares IPsec with other VPN approaches, and [[Network-Encryption]] covers the underlying primitives. [[WireGuard]] and [[OpenVPN]] are alternative implementations described separately.

---

## 1. What IPsec Protects and Where It Sits

Most security protocols operate at the transport or application layer. IPsec operates at the network layer (layer 3), which means it can protect any application and any transport protocol without changing them. An IPsec tunnel carries IP packets; to the applications, nothing changes.

IPsec provides:

- Confidentiality through encryption.
- Integrity through a message authentication code.
- Authentication of the peer through pre-shared keys or certificates.
- Anti-replay protection through sequence numbers.

It is used mainly for two scenarios:

- Site-to-site VPNs, connecting two networks so that hosts in each can communicate as if on one network.
- Remote-access VPNs, connecting individual users to a corporate network (often combined with other technologies).

---

## 2. Architecture Components

IPsec is not one protocol but a framework. Its main components are:

- Security Association (SA). A record of the agreed parameters for one direction of traffic: the algorithms, keys, and sequence numbers. SAs are unidirectional, so a two-way connection needs two SAs.
- Security Parameter Index (SPI). A 32-bit identifier that, with the destination address and protocol, uniquely identifies an SA. It lets a receiver know which keys and algorithms to use for an incoming packet.
- Authentication Header (AH). Provides integrity and authentication but not encryption. Defined in RFC 4302.
- Encapsulating Security Payload (ESP). Provides confidentiality and, normally, integrity and authentication. Defined in RFC 4303.
- Internet Key Exchange (IKE). Negotiates SAs and keys automatically. IKEv1 is defined in RFC 2409; IKEv2 in RFC 7296.
- Security Policy Database (SPD). The local policy that decides which traffic must be protected, bypassed, or dropped.
- SA Database (SADB). The table of active SAs.

> [!note+] AH is rarely used now
>
> AH authenticates almost the entire IP packet, including immutable header fields, which makes it incompatible with Network Address Translation (NAT) because NAT changes addresses and checksums. ESP with authentication is preferred, and NAT traversal (later in this note) solves the NAT problem for ESP.

---

## 3. AH and ESP Packet Structures

Understanding the headers shows what is protected.

AH (RFC 4302) sits after the IP header (protocol number 51):

| Field | Size | Purpose |
|---|---|---|
| Next Header | 8 bits | Identifies the following protocol or extension header |
| Payload Len | 8 bits | Length of the AH header in 32-bit words minus one |
| Reserved | 16 bits | Set to zero |
| SPI | 32 bits | Identifies the security association |
| Sequence Number | 32 bits | Monotonically increasing, for anti-replay |
| Integrity Check Value (ICV) | variable | MAC over the packet |
| Payload | variable | The protected data |

ESP (RFC 4303) sits after the IP header (protocol number 50):

| Field | Size | Purpose |
|---|---|---|
| SPI | 32 bits | Identifies the security association |
| Sequence Number | 32 bits | Anti-replay counter |
| Payload data | variable | Encrypted data (e.g. a TCP segment or inner IP packet) |
| Padding | 0-255 bytes | Aligns data to block boundaries and hides length |
| Pad Length | 8 bits | Number of padding bytes |
| Next Header | 8 bits | Type of payload after decryption |
| Authentication Data (ICV) | variable | MAC (present when integrity is enabled) |

```mermaid
flowchart LR
    subgraph TunnelESP["Tunnel-mode ESP packet"]
        IP["Outer IP header"] --> ESPH["ESP header<br/>SPI + sequence"]
        ESPH --> PAY["Encrypted inner IP packet"]
        PAY --> PAD["Padding + pad len + next header"]
        PAD --> ICV["ESP authentication data"]
    end
```

In tunnel mode the encrypted payload is an entire inner IP packet, hiding the original source and destination addresses. In transport mode the payload is just the transport segment (for example TCP), and the original IP header remains visible.

---

## 4. Transport Mode vs Tunnel Mode

| Aspect | Transport mode | Tunnel mode |
|---|---|---|
| What is protected | The transport payload (TCP/UDP segment) | The entire inner IP packet |
| IP header | Original header remains, mostly unprotected | New outer IP header; inner header encrypted |
| Hides internal addresses | No | Yes |
| Typical use | Host-to-host | Site-to-site VPN gateways, remote access |
| Overhead | Lower | Higher (extra IP header) |

Transport mode is used when the two endpoints are the actual communicating hosts, for example a server and a client securing a specific application. Tunnel mode is the common VPN deployment: a gateway encapsulates traffic from an entire network, so internal addressing is hidden from the transit network.

> [!note]+ Nested headers
>
> A tunnel-mode packet has two IP headers. The outer header routes the packet between the VPN gateways across the untrusted network; the inner header is the original packet and is encrypted. A packet capture at the gateway shows both, while a capture on the public link shows only the outer one.

---

## 5. Security Associations and Parameters

An SA is defined by a triple: SPI, destination IP address, and security protocol (AH or ESP). Each SA records:

- The encryption algorithm and key, such as AES-256-GCM.
- The integrity algorithm and key, if separate.
- The mode (transport or tunnel).
- The lifetime, in seconds or bytes, after which the SA must be renegotiated.
- The sequence number counter and anti-replay window.

SAs are established either manually (static keys, rarely used and hard to scale) or automatically by IKE. Automatic keying is the normal approach.

---

## 6. Internet Key Exchange

IKE establishes SAs in two phases.

In IKEv1:

- Phase 1 establishes an ISAKMP (Internet Security Association and Key Management Protocol) SA, a secure channel for further negotiation. It uses either main mode (six messages, more secure and slower) or aggressive mode (three messages, faster but exposes identity).
- Phase 2 negotiates the IPsec SAs that protect actual traffic, using quick mode.

IKEv2 (RFC 7296) simplifies this into exchanges with four initial messages for IKE SA establishment (IKE_SA_INIT and IKE_AUTH), plus CREATE_CHILD_SA for additional SAs and rekeying. IKEv2 has better NAT traversal, built-in liveness checks, and support formobility and multihoming (MOBIKE).

```mermaid
sequenceDiagram
    participant I as Initiator
    participant R as Responder
    Note over I,R: IKE_SA_INIT - establish secure channel
    I->>R: SA proposal, DH public value, nonce
    R->>I: SA choice, DH public value, nonce, certificate request
    Note over I,R: Both derive shared keys from DH exchange
    Note over I,R: IKE_AUTH - authenticate and create first Child SA
    I->>R: Identity, certificate, AUTH payload, SA for traffic
    R->>I: Identity, certificate, AUTH payload, SA for traffic
    Note over I,R: IPsec SAs ready, traffic now protected by ESP
```

Explanation of the sequence:

1. In IKE_SA_INIT the initiator proposes algorithms and sends an ephemeral Diffie-Hellman value and a nonce (a random number used once). The responder chooses parameters and sends its own values.
2. Both sides derive shared key material from the Diffie-Hellman exchange. At this point they share keys but have not authenticated each other.
3. In IKE_AUTH each side sends its identity, certificate (if certificate authentication is used), and an AUTH payload that proves knowledge of the shared secret and signs the exchange. This authenticates the peers and establishes the first IPsec (Child) SA.
4. Subsequent CREATE_CHILD_SA exchanges add or rekey SAs.

> [!warning]+ Authentication matters
>
> Diffie-Hellman without authentication is vulnerable to man-in-the-middle attacks ([[Network-Encryption]]). IKE authenticates with pre-shared keys or certificates. Weak pre-shared keys are susceptible to offline guessing if an attacker captures the exchange, so use long random keys or certificates.

---

## 7. NAT Traversal

A common problem: NAT devices change IP addresses and ports, but ESP (protocol 50) does not use TCP or UDP ports, so many NAT devices cannot handle it. Also, integrity checks that cover IP addresses break when NAT rewrites them.

NAT traversal (NAT-T, defined in RFC 3947 and RFC 4306) solves this by encapsulating ESP inside UDP on port 4500.

The process:

1. During IKE, both peers detect whether a NAT exists between them by comparing the addresses in the IKE messages with the addresses where packets actually arrive.
2. If NAT is detected, IKE switches to UDP port 4500.
3. ESP packets are wrapped in a UDP header, so NAT devices can translate them using ordinary port mapping.
4. Keepalive packets are sent periodically to keep NAT mappings alive.

| Without NAT-T | With NAT-T |
|---|---|
| ESP is IP protocol 50, no ports | ESP in UDP, destination port 4500 |
| Many NAT devices cannot translate it | NAT translates it like any UDP flow |
| Peer address may change mid-session | UDP encapsulation handles address changes |

> [!note]+ NAT-T and authentication
>
> Because NAT changes outer addresses, IPsec authentication must not cover fields that NAT rewrites. IKEv2 handles this by using the negotiated addresses appropriately; ESP authentication covers the inner packet and ESP header, not the mutable outer UDP/IP header.

---

## 8. Practical Configuration and Verification

IPsec implementations are configuration-heavy and vendor-specific. The following uses strongSwan on Linux, a common open-source implementation. Commands assume Ubuntu 24.04 with strongSwan installed.

Check status:

```bash
sudo ipsec status
```

Purpose: show active security associations and installed policies. `ipsec statusall` adds more detail including IKE SAs, algorithms, and traffic counters. Run as root because the security database is privileged. Expected output lists named connections, their state (`ESTABLISHED`), and the SAs with SPIs and lifetimes. An empty listing means no tunnel is up.

Start and stop a named connection:

```bash
sudo ipsec up lab-tunnel
sudo ipsec down lab-tunnel
```

Purpose: `up` initiates negotiation for the connection named `lab-tunnel`, `down` tears it down. These are access-affecting operations: starting a tunnel changes routing and can affect connectivity. Use only on lab gateways.

Illustrative configuration (`/etc/ipsec.conf`):

```text
config setup
    charondebug="ike 2, esp 2"

conn lab-tunnel
    auto=start
    type=tunnel
    keyexchange=ikev2
    left=192.168.56.10
    leftsubnet=10.0.0.0/24
    right=192.168.56.20
    rightsubnet=10.1.0.0/24
    authby=secret
    ike=aes256-sha256-modp2048
    esp=aes256gcm16
```

Explanation:

- `keyexchange=ikev2` selects IKEv2.
- `left` and `right` are the gateway public addresses; `leftsubnet` and `rightsubnet` are the private networks behind them.
- `authby=secret` uses a pre-shared key stored in `/etc/ipsec.secrets`.
- `ike=aes256-sha256-modp2048` sets the IKE SA algorithms: AES-256, SHA-256 integrity, and a 2048-bit Diffie-Hellman group.
- `esp=aes256gcm16` selects AES-256-GCM (the `16` refers to a 16-byte ICV) for ESP, an AEAD cipher.
- `auto=start` brings the tunnel up automatically.

Verify with `sudo ipsec statusall` and test connectivity by pinging a host in the remote subnet from a host in the local subnet. Use Wireshark at the gateway to observe IKE on UDP 500 and, if NAT is present, UDP 4500, and ESP (or UDP-encapsulated ESP).

> [!warning]+ Configuration errors break connectivity
>
> Mismatched algorithms, wrong subnets, or a wrong pre-shared key prevent the tunnel from establishing. A too-broad `leftsubnet` can hijack routing. Make changes in a lab, keep a backup of the configuration, and verify with status commands before relying on the tunnel.

---

## 9. Strengths, Limitations, and Common Errors

Strengths:

- Operates at layer 3, protecting all applications transparently.
- Mature, standardized, and widely supported by vendors.
- Strong security when configured with modern algorithms and IKEv2.

Limitations:

- Complex configuration; many interacting parameters and two SAs per direction.
- Troubleshooting requires understanding IKE phases and SA state.
- NAT traversal adds complexity.
- Tunnel mode adds overhead.
- Firewall rules must permit UDP 500 and 4500, and ESP where no NAT is present.

| Common error | Consequence | Fix |
|---|---|---|
| Mismatched IKE/ESP proposals | Tunnel fails to establish | Match algorithms on both peers |
| Weak pre-shared key | Offline guessing possible | Use long random key or certificates |
| Missing firewall rules for UDP 500/4500 | No IKE negotiation | Permit the ports |
| Forgetting NAT-T through NAT | ESP dropped | Enable NAT traversal |
| No anti-replay window checking | Replay attacks possible | Enable anti-replay |

---

## References

- Kent, S. and Seo, K. *RFC 4301: Security Architecture for the Internet Protocol*. IETF, December 2005. https://www.rfc-editor.org/rfc/rfc4301. Accessed 2026-11-23.
- Kent, S. *RFC 4302: IP Authentication Header*. IETF, December 2005. https://www.rfc-editor.org/rfc/rfc4302. Accessed 2026-11-23.
- Kent, S. and Seo, K. *RFC 4303: IP Encapsulating Security Payload (ESP)*. IETF, December 2005. https://www.rfc-editor.org/rfc/rfc4303. Accessed 2026-11-23.
- Kaufman, C. et al. *RFC 7296: Internet Key Exchange Protocol Version 2 (IKEv2)*. IETF, October 2014. https://www.rfc-editor.org/rfc/rfc7296. Accessed 2026-11-23.
- Huttunen, A. et al. *RFC 3947: Negotiation of NAT-Traversal in the IKE*. IETF, January 2005. https://www.rfc-editor.org/rfc/rfc3947. Accessed 2026-11-23.
- strongSwan Project. *strongSwan Documentation and ipsec.conf Reference*. strongSwan, current. https://docs.strongswan.org/. Accessed 2026-11-23.
