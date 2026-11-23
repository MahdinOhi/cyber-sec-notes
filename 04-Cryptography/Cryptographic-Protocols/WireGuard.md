---
title: WireGuard
aliases:
  - WireGuard VPN
  - Noise IKpsk2
tags:
  - cryptography
  - protocol
  - vpn
  - noise-framework
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# WireGuard

> [!info]+ Key idea
>
> WireGuard builds a minimal VPN from a single Noise handshake pattern, Curve25519 keys, and fixed modern primitives. There is no algorithm negotiation and no certificate infrastructure: a peer's public key is its identity, and every data packet is an authenticated message with a strictly increasing counter.

## Purpose and design philosophy

WireGuard is a layer-3 VPN protocol created by Jason Donenfeld and first presented at NDSS in 2017. Its goal is to provide a simple, fast, and auditable secure tunnel. The reference implementation is roughly a few thousand lines of code, which is far smaller than IPsec or OpenVPN stacks. Small code size is a security property: fewer parsing paths mean fewer implementation bugs.

The general place of WireGuard among VPN technologies belongs in `03-Network-Security/`. This note explains its cryptography: the Noise pattern, the key hierarchy, the handshake messages, the transport keys, and the consequences of fixing the primitive set once instead of negotiating it.

WireGuard is not currently an IETF standard. It is specified by the WireGuard project documentation and the protocol paper. The primitives it uses are standardised separately: X25519 in RFC 7748, ChaCha20-Poly1305 in RFC 7539, and BLAKE2s in RFC 7693. The Noise protocol framework is specified by Trevor Perrin outside the IETF.

## Architecture, participants, and key material

The participants are peers. Every peer has a static Curve25519 key pair: a 32-byte private key and a derived 32-byte public key. There is no distinction between a server and a client at the cryptographic level; roles are determined by which side initiates a handshake. Each peer may also configure an optional 32-byte pre-shared key, which adds a post-quantum-style defence in depth against a future quantum adversary who could otherwise recover the X25519 shared secret.

The interface itself owns a private key. Each remote peer is configured with its public key, a list of allowed IP ranges, and optionally an endpoint address and port. The allowed-IP list is both a routing table and an access-control list: packets from a peer whose source address is outside its allowed IPs are dropped, and packets destined for an address in a peer's allowed IPs are encrypted to that peer.

Per session, each side also generates short-lived ephemeral Curve25519 key pairs. The static key proves identity; the ephemeral keys provide forward secrecy. WireGuard does not use Ed25519 signatures, X.509 certificates, or RSA. Identity is possession of the static private key.

```mermaid
flowchart LR
    A["Interface private key and public key"] --> B["Peer configuration: public key, allowed IPs, endpoint"]
    B --> C["Ephemeral Curve25519 pair per handshake"]
    C --> D["Noise IKpsk2 handshake with optional PSK"]
    D --> E["ChaCha20-Poly1305 transport keys"]
    E --> F["Data packets with 64-bit counter"]
```

The diagram shows the three layers of key material. Long-term identity keys anchor trust, ephemeral keys provide forward secrecy, and transport keys are derived fresh after every handshake.

## The Noise-based design

Noise is a framework for building cryptographic protocols from DH patterns rather than a single fixed protocol. A pattern describes the order in which static and ephemeral public keys are transmitted and which DH computations are performed at each step. WireGuard uses the pattern `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s`.

Reading that name from left to right:

- IK means the initiator sends its ephemeral key first, then its static key. The responder's static key is known to the initiator before the handshake, which is required for the IK pattern. In WireGuard this knowledge comes from peer configuration.
- psk2 means a pre-shared key is mixed into the handshake after the ephemeral-ephemeral DH and the static-ephemeral DH have contributed. If no PSK is configured, a string of 32 zero bytes is used and contributes no additional entropy.
- 25519 selects X25519 for the Diffie-Hellman function.
- ChaChaPoly selects ChaCha20-Poly1305 as the AEAD cipher.
- BLAKE2s selects the hash function used for the chaining key and key derivation.

The IK pattern has two important properties. First, the initiator's static key is encrypted under a key derived from an ephemeral-static DH, so an eavesdropper cannot learn the initiator's identity from the first message. Second, the responder is authenticated because the initiator already knows the responder's static public key and mixes it into the chain before sending anything. The handshake provides mutual authentication, forward secrecy, identity hiding for the initiator, and key confirmation.

The chaining key idea comes from Noise. A running chaining key $CK$ starts as the hash of a fixed construction string. Every new secret or public value is mixed in with a construction of the form:

$$
CK, \; k \leftarrow \text{HKDF}(CK, \; \text{input})
$$

where one part of the output becomes a key used immediately and the other becomes the new chaining key. Because HKDF is a one-way function, learning a later chaining key does not reveal earlier inputs, and learning an earlier one does not reveal later outputs. WireGuard instantiates this with BLAKE2s rather than the HMAC construction typically used with HKDF, as described in the Noise specification.

## Handshake message sequence

WireGuard has two handshake messages and an optional cookie reply used for denial-of-service defence.

Message 1, the handshake initiation, is sent from initiator to responder. It contains a type byte, three reserved zero bytes, an index chosen by the initiator to label a responder key, the initiator's ephemeral public key, an encrypted copy of its static public key, and an encrypted timestamp. The timestamp is a 12-byte TAI64N value that prevents replay of an old handshake: the responder rejects a timestamp that is not newer than the last one seen from that peer. Two MAC fields, mac1 and mac2, complete the message.

Message 2, the handshake response, is sent back by the responder. It contains its own ephemeral public key, an echo of the initiator's index, an index chosen by the responder, and an empty encrypted payload that serves as key confirmation.

```mermaid
flowchart TD
    A["Initiator knows responder static public key from config"] --> B["Message 1: ephemeral key, encrypted static key, encrypted timestamp, mac1 and mac2"]
    B --> C["Responder verifies mac1 and timestamp"]
    C --> D["Responder mixes DH values and PSK into chaining key"]
    D --> E["Message 2: responder ephemeral key and encrypted confirmation"]
    E --> F["Both sides derive separate sending and receiving transport keys"]
    F --> G["Data phase with ChaCha20-Poly1305 and monotonically increasing counter"]
```

The timestamp is encrypted, so passive observers cannot track a peer across handshakes by reading it. The two MAC fields are not authentication of the peer in the cryptographic sense. mac1 is a keyed hash keyed by a value derived from the responder's public key, which is public information, so anyone who knows the responder can compute it. Its purpose is to filter out random spoofed packets before expensive Curve25519 work. mac2 uses a cookie supplied by the responder in a cookie-reply message and proves that the initiator can receive packets at the claimed address.

## Cryptographic primitives and key derivation

WireGuard fixes its primitive set entirely.

- Diffie-Hellman: X25519 as defined in RFC 7748. Public keys are 32-byte compressed u-coordinates, private keys are clamped scalars.
- AEAD: ChaCha20-Poly1305 as defined in RFC 7539. The 64-bit packet counter is used as the nonce, zero-padded to the 12-byte nonce length. Because each direction has its own key and counter, nonces never repeat.
- Hash and key derivation: BLAKE2s as defined in RFC 7693, used with a Noise-style KDF.
- Optional pre-shared key: 32 random bytes configured independently for each peer.

From the final chaining key, WireGuard derives one sending key and one receiving key for the data phase. These are distinct for the two directions, so a nonce value in one direction cannot collide with the same nonce in the other. After a configurable number of messages or about two minutes of active use, WireGuard initiates a new handshake to rotate the transport keys. It also enforces a reject-after-time bound; packets protected by a key older than that are discarded. The exact time constants are defined in the protocol specification and should be checked against the current implementation before relying on precise values.

## Encryption, integrity, and replay protection

Every data packet carries an 8-byte receiver index, an 8-byte counter, and a ChaCha20-Poly1305 ciphertext with a 16-byte authentication tag. There is no separate MAC. The receiver uses the index to locate the correct peer and key, then checks the counter against a small sliding replay window before decrypting. Counters below the window are rejected, and counters inside it are checked against a bitmap of already-seen values.

Replay protection is therefore built into the data phase rather than added as an option. The counter is also the AEAD nonce, so rejecting duplicates is necessary for both freshness and nonce safety. After a handshake, the counter resets, but the keys change, so nonce uniqueness is preserved across rekeys.

Because there is no algorithm negotiation, there is no downgrade attack surface. Both sides either speak the one defined protocol or they do not connect. The cost is inflexibility: adding a post-quantum KEM or a new cipher requires a new protocol version, not a new cipher-suite entry.

## Authentication, trust model, and identity

Authentication is purely key-based. Presenting a public key in the configuration is the act of trusting that peer. There is no certificate authority, no revocation list, and no signed identity binding. If a static private key is stolen, the attacker can impersonate that peer from any address, because identity is independent of IP address and roaming is supported by design.

This makes key distribution the central operational problem. A small deployment can exchange public keys out of band. A large deployment usually needs a configuration-management system that generates keys on devices and distributes peer lists securely. The optional pre-shared key adds a second factor: an attacker who steals only the static private key cannot complete handshakes without the PSK.

Identity hiding is partial. The initiator's static key is encrypted in message 1, but the responder's static key is referenced by an index, and traffic still reveals the endpoint IP addresses and packet timing. WireGuard does not provide anonymity.

## Security assumptions

WireGuard assumes that static private keys are generated with a cryptographically secure random source and stored safely, that X25519 and ChaCha20-Poly1305 remain secure, that BLAKE2s collisions are infeasible, and that the implementation enforces the replay window and key lifetimes. It assumes the underlying UDP network can drop and reorder packets but not forge authenticated ciphertexts.

It does not assume a trusted clock for authentication, because the encrypted timestamp is only compared for monotonic increase relative to previously seen values from the same peer. It does not rely on DNS names or certificates for identity, which removes a large class of PKI failures.

## Common attacks and limitations

Static key theft is the most serious threat. Because a key is an identity and can roam, an attacker with the key can take over the peer from anywhere. There is no revocation mechanism inside the protocol; the key must be removed from every peer configuration.

Denial of service against the handshake is mitigated by mac1 and the cookie mechanism, but a determined attacker who controls a network path can still flood UDP packets. WireGuard deliberately does not try to solve bandwidth exhaustion.

A compromised PSK alone does not break the handshake, because the X25519 contributions remain secret. A future quantum computer running Shor's algorithm could recover X25519 private keys from public keys, so the PSK is recommended when long-term confidentiality against harvest-now-decrypt-later adversaries matters. Note that the PSK must have at least 256 bits of entropy to provide a comparable margin.

Configuration mistakes are more common than protocol flaws. A too-broad allowed-IPs entry can route traffic to the wrong peer. Reusing a private key across devices defeats identity separation. Exposing the interface to unnecessary peers enlarges the attack surface.

## Defensive configuration and practical implementation

Key generation and inspection use the `wg` command-line tool. The following sequence creates a key pair and a pre-shared key, then shows a minimal peer configuration:

```bash
umask 077
wg genkey | tee privatekey | wg pubkey > publickey
wg genpsk > psk
```

```ini
[Interface]
PrivateKey = <interface-private-key>
Address = 10.9.0.2/32
ListenPort = 51820

[Peer]
PublicKey = <peer-public-key>
PresharedKey = <32-byte-psk>
AllowedIPs = 10.9.0.1/32
Endpoint = peer.example:51820
PersistentKeepalive = 25
```

The `umask 077` command ensures generated key files are readable only by the owner. `PersistentKeepalive` sends a small encrypted packet periodically so that NAT mappings stay open; it does not change the cryptographic protocol. The `wg show` command displays the current handshake times, transfer counters, and the public keys of configured peers, which is the practical verification step.

Operators should use one key pair per device, keep private keys in a protected store or hardware security module where possible, configure PSKs for high-value links, and keep allowed-IP lists as narrow as routing permits.

## Noise pattern internals in more detail

The IK pattern can be read as a short script. Before the handshake, the initiator knows the responder's static public key; this is the I in IK. The initiator generates an ephemeral pair and sends its public value. The first DH contribution mixes the initiator's ephemeral private key with the responder's static public key. That shared secret encrypts the initiator's static public key, which is why an eavesdropper cannot identify the initiator from message 1. A second contribution mixes the initiator's ephemeral private key with the responder's ephemeral public key once message 2 arrives, giving forward secrecy. The optional PSK is mixed after the ephemeral-ephemeral and static-ephemeral contributions, which is the meaning of the suffix psk2.

The transcript is handled with a chaining key rather than by hashing a growing byte string. A fixed construction string is hashed first. The responder's static public key is mixed in next, then the initiator's ephemeral public value, then the result of each DH computation. Each mixing step uses a KDF that returns both a key for immediate use and a new chaining key. The immediate keys encrypt the static key and timestamp in message 1 and the empty confirmation payload in message 2. The final chaining key yields the two transport keys.

This design has a useful property for analysis. An attacker who learns a transport key cannot recompute the earlier mixing steps, because the KDF is one-way. An attacker who observes the handshake cannot verify guesses about the static keys, because every identity-bearing field is encrypted under keys derived from secret DH values. The protocol therefore provides key compromise impersonation resistance only in a limited sense: if the responder's static private key leaks, an attacker can impersonate that responder to anyone who configured it.

The PSK raises the cost of a quantum attack. Shor's algorithm would let a cryptographically relevant quantum computer recover X25519 private keys from public values, but it does not recover a 256-bit symmetric PSK any faster than Grover's algorithm speeds up brute force. Mixing both means an attacker must defeat both assumptions. This is why a PSK is recommended for links whose traffic must remain confidential for many years.

## Roaming, cookies, and packet details

WireGuard supports roaming: when a peer's IP address or port changes, a valid data packet from the new address updates the endpoint association. This is possible because identity is the static public key, not the address. An attacker who can spoof the source address of a valid packet could redirect traffic, but they cannot forge the authentication tag, so an off-path attacker cannot do this. A well-positioned on-path attacker can replay a captured packet from a new address, which is one reason the timestamp and replay window exist.

When the responder is under load and suspects source-address spoofing, it sends a cookie reply containing a value derived from the source address and a secret rotated periodically. The initiator includes the corresponding mac2 in a new handshake attempt. Because receiving the cookie requires receiving a packet at the claimed address, this proves reachability before the responder performs expensive elliptic-curve work.

A data packet begins with a 4-byte header and a 4-byte receiver index, followed by an 8-byte counter and the encrypted payload. The AEAD authentication tag covers the header and counter as associated data, so an attacker cannot change the receiver index to route a packet to a different peer. The fixed header and fixed cipher reduce the parsing surface to a minimum, which is a major reason the implementation is small.

## Comparison with the other VPN protocols in this module

| Property | WireGuard | IPsec with IKEv2 | OpenVPN |
|---|---|---|---|
| Primitive negotiation | None, fixed set | Extensive proposal lists | TLS and data-channel negotiation |
| Identity | Static Curve25519 public key | Certificate or pre-shared key | X.509 certificate or credentials |
| Handshake rounds | One round trip | Two round trips | TLS 1.2 or 1.3 handshake |
| Forward secrecy | Ephemeral DH plus automatic rekey | DH with optional PFS on child SAs | Ephemeral DH in TLS and renegotiation |
| Code size | Very small | Large | Moderate to large |
| NAT traversal | Built into UDP design | Requires NAT-T on UDP 4500 | Native over UDP |

The table describes design properties, not a performance ranking. Real throughput depends on hardware, kernel integration, and configuration. Choosing a VPN should consider key management and operational tooling at least as much as the handshake itself.

## Relationship to the rest of the vault

WireGuard is an alternative to the IPsec stack documented in [[IPsec]] and the TLS-based design in [[OpenVPN]]. Its Diffie-Hellman primitive is explained in [[X25519]], its AEAD cipher in [[ChaCha20]], and its hash in [[BLAKE2]]. The Noise framework is a protocol-construction technique related to the design principles in [[Protocol-Design-Principles]]. Deployment and firewall considerations belong in `03-Network-Security/`.

## References

- [WireGuard: Next Generation Kernel Network Tunnel](https://www.ndss-symposium.org/ndss2017/ndss-2017-programme/wireguard-next-generation-kernel-network-tunnel/) — Jason A. Donenfeld, NDSS 2017. Accessed 2026-11-24.
- [WireGuard Protocol Specification](https://www.wireguard.com/protocol/) — WireGuard Project, current. Accessed 2026-11-24.
- [The Noise Protocol Framework](https://noiseprotocol.org/noise.html) — Trevor Perrin, revision 34, 2018. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, 2016. Accessed 2026-11-24.
- [RFC 7539: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc7539) — IETF, 2015. Accessed 2026-11-24.
- [RFC 7693: The BLAKE2 Cryptographic Hash and Message Authentication Code](https://www.rfc-editor.org/rfc/rfc7693) — IETF, 2015. Accessed 2026-11-24.
- [WireGuard Official Documentation](https://www.wireguard.com/) — WireGuard Project, current. Accessed 2026-11-24.
