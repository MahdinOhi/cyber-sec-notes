---
title: IPsec (Internet Protocol Security)
aliases:
  - IP Security
  - AH and ESP
tags:
  - cryptography
  - protocol
  - vpn
  - network-layer-security
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# IPsec (Internet Protocol Security)

> [!info]+ Key idea
>
> IPsec protects IP packets at the network layer using Security Associations that specify exactly which cryptographic transforms apply to which traffic. ESP provides confidentiality and integrity, AH provides integrity only, and IKEv2 negotiates and refreshes the keys that both protocols use.

## Purpose and scope

IPsec is a suite of protocols for securing Internet Protocol communication. Unlike TLS, which protects a single transport connection, or SSH, which protects a session, IPsec can protect all traffic between two hosts, two gateways, or a host and a gateway, regardless of the application above it. The architecture is defined in RFC 4301, with the two data-plane protocols specified in RFC 4302 (Authentication Header, AH) and RFC 4303 (Encapsulating Security Payload, ESP). IKEv2 in RFC 7296 supplies the control plane.

The general role of IPsec in defended networks, including firewall traversal and VPN deployment, belongs in `03-Network-Security/`. The packet formats of IP and the role of IP protocol numbers belong in `01-Networking-Fundamentals/Protocols/IP.md`. This note concentrates on the cryptographic structure: what an SA contains, how AH and ESP transform packets, how replay protection works, and which algorithm choices are safe.

## Architecture, participants, and state

The participants are two security gateways, two hosts, or one of each. Each endpoint maintains two databases. The Security Policy Database (SPD) says what must happen to a packet: protect it, bypass IPsec, or discard it. The Security Association Database (SAD) holds the active Security Associations, each containing the algorithms, keys, sequence numbers, lifetime, and anti-replay state for one direction of traffic.

A Security Association (SA) is unidirectional. A bidirectional connection therefore requires two SAs, one in each direction. An SA is identified uniquely by a triple: the Security Parameter Index (SPI), the destination IP address, and the IPsec protocol identifier, which is 51 for AH and 50 for ESP. The SPI is a 32-bit value chosen by the receiver that lets it find the correct SA quickly when a packet arrives.

Two modes are defined. In transport mode, only the payload of the IP packet is protected and the original IP header remains visible. In tunnel mode, the entire original IP packet, including its header, becomes the payload of a new outer IP packet. Tunnel mode hides internal addressing and is the normal choice for site-to-site VPNs. Transport mode is used for host-to-host protection where hiding the endpoints is unnecessary.

```mermaid
flowchart LR
    A["Plain IP packet"] --> B{"SPD decision"}
    B -->|Bypass| C["Forward unchanged"]
    B -->|Discard| D["Drop"]
    B -->|Protect| E["Select SA from SAD by SPI destination and protocol"]
    E --> F["AH integrity only or ESP confidentiality plus integrity"]
    F --> G["Transport mode or tunnel mode"]
    G --> H["Outer IP packet sent"]
```

The diagram shows that policy lookup happens before cryptography. A misconfigured SPD can send sensitive traffic in the clear even though IPsec is running, which is one of the most common operational failures.

## AH and ESP packet structure and processing

AH, defined in RFC 4302, provides connectionless integrity, data origin authentication, and optional anti-replay protection. It does not encrypt. AH covers the entire IP packet, including fields in the IP header that are considered immutable or predictable, such as source and destination addresses and most of the payload length. Mutable fields such as the TTL, the DSCP, and the IPv6 flow label are zeroed before the integrity calculation so that ordinary routing does not invalidate the signature. AH uses IP protocol number 51.

ESP, defined in RFC 4303, provides confidentiality and, in modern deployments, integrity as well. An ESP packet contains the SPI and a 32-bit sequence number in cleartext, followed by the encrypted payload, padding, a pad length byte, a next-header byte, and an integrity check value. The padding aligns the ciphertext to the block size of the cipher and can also hide the true payload length. ESP uses IP protocol number 50.

When ESP is used with an AEAD cipher such as AES-GCM or ChaCha20-Poly1305, one pass produces both ciphertext and authentication tag. When it is used with a traditional cipher such as AES-CBC, a separate HMAC is appended. The older construction requires careful ordering: the receiver must authenticate before decrypting to avoid padding-oracle style leakage. RFC 4305 originally defined algorithm identifiers, and later RFC 8221 updated the mandatory algorithm set for modern use.

Extended sequence numbers replace the 32-bit counter with a 64-bit value, with only the low 32 bits carried in each packet. The receiver reconstructs the high bits from its replay state. This avoids wrapping the counter on high-speed links.

## Key establishment with IKEv2

IPsec data-plane keys never appear in AH or ESP packets. They come from IKEv2, described in detail in the companion note [[IKEv2]]. IKEv2 performs an authenticated Diffie-Hellman exchange, derives a set of keying material, and then creates child SAs for AH or ESP. A fresh Diffie-Hellman exchange during a child SA rekey gives perfect forward secrecy for the data traffic.

Keys are stored per SA, so each direction and each rekey generation has distinct encryption and integrity keys. Reusing one key across both directions or across rekey generations would break the nonce and sequence-number uniqueness that AEAD requires.

## Message sequence

A typical site-to-site setup proceeds as follows. Each gateway inspects outbound traffic against its SPD. Traffic requiring protection triggers IKEv2 negotiation. Once the IKE SA and child SAs exist, the gateway encapsulates packets with ESP and forwards them. The peer looks up the SA by SPI and destination, verifies the tag or HMAC, checks the sequence number against the replay window, decrypts, and delivers the inner packet.

```mermaid
flowchart TD
    A["Host A sends packet to host B"] --> B["Gateway A consults SPD"]
    B --> C{"Child SA available?"}
    C -->|No| D["IKEv2 SA INIT and IKE AUTH with certificates or PSK"]
    D --> E["Derive child SA keys with optional PFS"]
    C -->|Yes| F["ESP encapsulate and encrypt"]
    E --> F
    F --> G["Gateway B: lookup SA by SPI destination and protocol"]
    G --> H["Verify integrity and replay window"]
    H --> I["Decrypt and forward inner packet"]
```

The sequence shows why IKEv2 and IPsec must be treated as one system. Strong ESP encryption is meaningless if the SA was created by an unauthenticated IKE exchange, and a robust IKE exchange does not help if the SPD accidentally bypasses ESP for a sensitive subnet.

## Cryptographic primitives

A modern IPsec deployment uses the following primitives.

- Key exchange: elliptic-curve Diffie-Hellman groups 19 (256-bit random ECP), 20 (384-bit random ECP), or 21 (521-bit random ECP), or the newer Curve25519 groups. Group 14, a 2048-bit modular group, is the minimum acceptable finite-field fallback.
- Authentication: RSA-PSS or ECDSA signatures over the IKE transcript, or a high-entropy pre-shared key. Certificates are validated against a local trust anchor or an enterprise PKI.
- Encryption: AES-256-GCM, AES-128-GCM, or ChaCha20-Poly1305. AES-CBC is historical and requires a separate HMAC.
- Integrity: the AEAD tag, or HMAC-SHA-256 and HMAC-SHA-512 when a non-AEAD cipher is used. HMAC-MD5 and HMAC-SHA1 are deprecated.
- Key derivation: the IKEv2 prf+ construction built on HMAC-SHA-256 or HMAC-SHA-512, defined in RFC 7296.

The mathematical basis for the Diffie-Hellman exchange is $K = g^{ab} \bmod p$ for finite-field groups or $K = a \cdot B = b \cdot A$ on an elliptic curve, where $a$ and $b$ are private ephemeral scalars and $A$ and $B$ are the transmitted public values. An eavesdropper who sees $A$ and $B$ faces the discrete logarithm problem or the elliptic-curve discrete logarithm problem. See [[Diffie-Hellman-Key-Exchange]] and [[X25519]] for the underlying mathematics.

## Authentication, integrity, and trust model

Authentication happens at two levels. IKEv2 authenticates the peers using certificates or a pre-shared key. ESP and AH then authenticate each packet as coming from the SA holder. A third party cannot forge a packet without the SA's integrity key, even though the SPI and sequence number are visible.

The trust model is pairwise. There is no global IPsec authority; each endpoint decides which peers and which identities it accepts. Certificate-based deployments inherit the trust model of the PKI, including revocation checking. Pre-shared-key deployments have a simpler but weaker model: every participant who knows the key can impersonate every other participant, and the key is subject to offline guessing if it is human-readable.

AH authenticates more of the IP header than ESP does. This matters in environments where header fields such as the source address must be protected. In practice, most deployments use ESP in tunnel mode because it also provides confidentiality and because the outer header is the only one visible to attackers.

## Replay protection and freshness

Both AH and ESP include a monotonic sequence number. The receiver keeps a sliding window, typically 32 or 64 packets wide, represented as a bitmap. A packet with a sequence number below the window is rejected as a replay. A packet inside the window is checked against the bitmap and accepted only if its bit is unset; the bit is then set. A packet above the window advances the window and clears the corresponding bit.

The window tolerates legitimate reordering on real networks while blocking duplicate delivery. With extended sequence numbers, the same logic applies to the reconstructed 64-bit value. Anti-replay should never be disabled, because AEAD encryption alone does not prevent an attacker from replaying a valid ciphertext.

Freshness at the SA level comes from the IKE nonces and Diffie-Hellman values. Even if an attacker records an entire IKEv2 exchange and all ESP packets, a later session uses fresh randomness and derives different keys.

## Security assumptions

IPsec assumes that the SAD and SPD are protected from unauthorised modification, that the endpoint's random number generator is sound, that the IKE authentication credentials are not shared carelessly, and that the implementation validates certificates correctly. It assumes the network is hostile and that an attacker can read, drop, reorder, and inject packets.

It does not hide traffic patterns. Even in tunnel mode, an observer sees the outer source and destination, packet sizes, and timing. It also does not protect against a compromised endpoint, and it does not provide confidentiality if the SPD is misconfigured to bypass protection.

## Common attacks and failure modes

Downgrade to weak transforms is possible when implementations accept legacy algorithm identifiers. A peer that offers 3DES, HMAC-MD5, or MODP group 2 can be steered toward those algorithms by an active attacker who blocks stronger proposals. Strict policy on both ends removes this class of attack.

Pre-shared key guessing is practical when the key is a word or short phrase. IKEv2 AUTH payloads are computed over a transcript that includes nonces and Diffie-Hellman values, which an eavesdropper can record, so a weak PSK can be recovered offline. High-entropy keys of at least 32 random bytes avoid this.

Replay attacks succeed if anti-replay windows are disabled or if sequence numbers wrap without a rekey. Fragmentation and NAT traversal introduce implementation risk: NAT-T encapsulates ESP in UDP port 4500 as defined in RFC 3948, and poorly handled fragments can be dropped or used for amplification.

Traffic analysis remains possible regardless of encryption. An attacker can correlate encrypted packet timing with known activity and infer application behaviour. IPsec does not attempt to solve this.

Finally, policy errors are the dominant real-world failure. A broad `bypass` entry, an SA listing the wrong SPI, or a lifetime so long that keys never rotate can all leave traffic effectively unprotected while the operator believes IPsec is active.

## Defensive configuration and practical implementation

A hardened policy uses IKEv2 only, certificate authentication where possible, strong Diffie-Hellman groups, AEAD encryption, and short enough lifetimes to force regular rekeying with forward secrecy. The following illustrates a typical strong proposal set in a vendor-neutral form:

```text
IKEv2 proposal:
  encryption: aes256-gcm16
  integrity: none required with AEAD
  dh-group: group20 or curve25519
  prf: hmac-sha256
  lifetime: 28800 seconds

IPsec child SA proposal:
  protocol: ESP
  encryption: aes256-gcm16
  dh-group: group20 for perfect forward secrecy on rekey
  lifetime: 3600 seconds
  anti-replay: enabled with 64-packet window
  mode: tunnel
```

On a Linux host using strongSwan, the following commands inspect the installed policy and active SAs:

```bash
swanctl --list-sas
swanctl --list-pols
ip -s xfrm state
ip -s xfrm policy
```

The `ip xfrm state` output shows the SPIs, algorithm names, replay window, and byte counters for each SA. Those counters are the practical way to confirm that traffic is actually matching the intended SA rather than being bypassed.

## Security Association parameters in detail

An SA is more than a key. It records the protocol, the mode, the SPI, the peer address, the encryption and integrity transforms, key lifetimes expressed in seconds and in bytes or packets, the sequence-number state, the anti-replay window, and the traffic selectors that define which packets may use it. Traffic selectors are especially important: they bind the SA to particular IP ranges, protocols, and ports. A child SA whose selectors are too broad can accidentally protect, or fail to protect, the wrong traffic.

Lifetime management has two dimensions. A soft lifetime triggers a rekey while the old SA is still usable, and a hard lifetime retires the SA. Because rekeying takes time and packets may be in flight, both SAs coexist briefly. Implementations must choose the correct SPI on transmit and must accept packets under either SPI during the overlap. Bugs in this handover are a common cause of brief outages during rekeying.

The SPI itself is not secret. It is a label chosen by the receiver, analogous to a connection identifier. An attacker who observes SPIs can count SAs and infer rekey timing. That is a metadata leak, not a confidentiality failure.

## Worked encapsulation example

Consider a host behind gateway A sending a packet to a host behind gateway B. The gateway takes the original IP packet, which contains the inner source and destination addresses, and appends ESP trailer fields. It encrypts the payload and trailer with the SA's AES-256-GCM key, using the 32-bit sequence number combined with the SPI as the AEAD nonce construction defined for the cipher. It then prepends an ESP header containing the receiver's SPI and the sequence number, calculates the authentication tag over the header and ciphertext, and wraps the result in a new outer IP packet addressed from gateway A to gateway B.

At gateway B, the outer header is removed and the SPI is used as an index into the SAD. If no SA matches, the packet is dropped. If one matches, the sequence number is checked against the replay window. The tag is verified before any decryption is attempted. Only after successful verification does the gateway decrypt, remove the ESP header and trailer, and forward the original inner packet according to its own routing table.

This ordering has a security consequence. Verifying before decrypting means that a forged packet never reaches the cipher as trusted input, which avoids padding-oracle leakage. Implementations that decrypt first and check the tag later are vulnerable even though they use the correct algorithms.

## Choosing security levels

The security level of an IPsec deployment is the minimum of its components. A 256-bit AES key with a 2048-bit Diffie-Hellman group and a 128-bit MAC is limited by the group, not by the cipher. RFC 8221 and RFC 8247 give current guidance: prefer 256-bit AEAD ciphers, elliptic-curve groups 19 or 20 or Curve25519, and SHA-256-based pseudorandom functions. Finite-field group 14 at 2048 bits is a legacy floor; groups 1, 2, and 5 should be disabled.

There is a performance trade-off. AES-GCM is fast in software on processors with AES-NI, while ChaCha20-Poly1305 is usually faster on devices without that instruction set. Both provide 128-bit or better security. The choice should be driven by the deployed hardware and by interoperability, not by key-length numerology.

Traffic-analysis resistance is not provided. Tunnel mode hides inner addresses but the outer endpoints, packet lengths, and timing remain visible. Padding can reduce length leakage, but only at a bandwidth cost. Applications that need stronger anonymity require an additional system such as a mix network or an overlay, which IPsec does not supply.

## Relationship to the rest of the vault

The network-level role of IPsec and VPN deployment belong in `03-Network-Security/`. The control plane is documented in [[IKEv2]]. The mathematical foundations are in [[Diffie-Hellman-Key-Exchange]], [[Elliptic-Curve-Diffie-Hellman]], [[AES-GCM-Encryption-and-Decryption]], and [[HMAC]]. Certificate validation is covered in [[Public-Key-Infrastructure]]. TLS-based alternatives are compared in [[Introduction-to-TLS]] and the WireGuard note in this directory.

## References

- [RFC 4301: Security Architecture for the Internet Protocol](https://www.rfc-editor.org/rfc/rfc4301) — IETF, 2005. Accessed 2026-11-24.
- [RFC 4302: IP Authentication Header](https://www.rfc-editor.org/rfc/rfc4302) — IETF, 2005. Accessed 2026-11-24.
- [RFC 4303: IP Encapsulating Security Payload](https://www.rfc-editor.org/rfc/rfc4303) — IETF, 2005. Accessed 2026-11-24.
- [RFC 4305: Cryptographic Algorithm Implementation Requirements for ESP and AH](https://www.rfc-editor.org/rfc/rfc4305) — IETF, 2005. Accessed 2026-11-24.
- [RFC 7296: Internet Key Exchange Protocol Version 2 (IKEv2)](https://www.rfc-editor.org/rfc/rfc7296) — IETF, 2014. Accessed 2026-11-24.
- [RFC 8221: Cryptographic Algorithm Implementation Requirements and Usage Guidance for ESP and AH](https://www.rfc-editor.org/rfc/rfc8221) — IETF, 2017. Accessed 2026-11-24.
- [RFC 3948: UDP Encapsulation of IPsec ESP Packets](https://www.rfc-editor.org/rfc/rfc3948) — IETF, 2005. Accessed 2026-11-24.
