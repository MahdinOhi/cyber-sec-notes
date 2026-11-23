---
title: WireGuard
aliases:
  - WireGuard VPN
  - WG
  - Noise-based VPN
tags:
  - network-security
  - vpn
  - wireguard
  - cryptography
type: concept
status: reviewed
created: 2026-11-23
updated: 2026-11-23
---

# WireGuard

> [!info]+ Key idea
>
> WireGuard is a high-performance VPN protocol built on a deliberately small codebase and modern cryptography. It uses public keys as identities, a Noise-based handshake for authenticated key exchange, and a simple "allowed IPs" model for routing, making it easier to configure and audit than older VPNs.

> [!important]+ Where this note sits
>
> [[VPN-Technologies]] compares VPN options and [[IPsec]] covers the traditional alternative. [[Network-Encryption]] explains the primitives such as ChaCha20-Poly1305 and Diffie-Hellman. This note covers WireGuard's design, key model, handshake, configuration, and verification.

---

## 1. Design Philosophy

WireGuard was designed to fix the complexity of IPsec and OpenVPN. Its author, Jason Donenfeld, emphasized a small, auditable implementation: the core is roughly a few thousand lines of code, far smaller than traditional VPN stacks. Fewer lines mean fewer bugs and easier review.

The design goals were:

- Simplicity. Easy to configure, with a small set of concepts.
- Modern cryptography. A fixed set of strong algorithms, no negotiable cipher suites to misconfigure.
- Performance. Runs in the kernel on Linux for high throughput.
- Robustness. Handles IP changes (roaming) and reconnect transparently.

WireGuard operates at layer 3, carrying IP packets inside UDP. By default it listens on UDP port 51820.

> [!note+] No algorithm negotiation
>
> Unlike IPsec or TLS, WireGuard does not let peers negotiate from a menu of ciphers. It fixes a modern suite, which removes downgrade attacks and configuration mistakes. The trade-off is inflexibility, for example in environments that require specific certified algorithms.

---

## 2. Cryptographic Foundations

WireGuard uses a fixed set of primitives:

- Curve25519 for elliptic-curve Diffie-Hellman key exchange.
- ChaCha20 for symmetric encryption.
- Poly1305 for message authentication.
- BLAKE2s for hashing.
- HKDF (HMAC-based extract-and-expand key derivation function) for deriving keys.
- The Noise protocol framework, specifically the Noise_IK pattern, for the handshake structure.

The Noise framework (documented at noiseprotocol.org) is a collection of patterns for building cryptographic handshakes. It describes how messages carrying public keys and ciphertext are exchanged and how keys are derived at each step. WireGuard uses Noise_IK to achieve mutual authentication with a minimal number of messages.

ChaCha20-Poly1305 is an AEAD cipher ([[Network-Encryption]]) that is fast in software and avoids the need for hardware AES support, which is useful on a wide range of devices.

---

## 3. Keys as Identities

In WireGuard, a peer's public key is its identity. There are no usernames or certificates in the basic model.

- Each peer generates a private key and derives a public key.
- Configuration lists peers by their public key and the IP addresses they are allowed to use.
- A peer proves possession of its private key during the handshake; an attacker who does not have the private key cannot impersonate that peer.

Generate keys with the `wg` command:

```bash
wg genkey | tee /lab/keys/private.key | wg pubkey > /lab/keys/public.key
```

Explanation:

- `wg genkey` generates a random private key (a base64-encoded 32-byte value).
- `tee` writes it to a file while also passing it onward.
- `wg pubkey` reads a private key from standard input and outputs the corresponding public key.
- The private key file must be protected: `chmod 600 /lab/keys/private.key`.

Separate commands are also available:

```bash
wg genkey > /lab/keys/private.key
wg pubkey < /lab/keys/private.key > /lab/keys/public.key
```

> [!warning]+ Private keys are bearer credentials
>
> Anyone who has a WireGuard private key can impersonate that peer. Never share it, commit it, or paste it into documentation. Use lab-generated keys only. In production, consider hardware security modules or secure key stores.

---

## 4. Allowed IPs: The Routing and Access Model

The `AllowedIPs` setting is central and often misunderstood. For a given peer it means two things:

1. Routing. Packets destined for an address in `AllowedIPs` are sent to that peer.
2. Access control. Packets arriving from that peer are accepted only if their source address is in `AllowedIPs`.

```text
[Peer]
PublicKey = <peer-public-key>
AllowedIPs = 10.0.0.2/32, 10.1.0.0/24
Endpoint = 192.168.56.20:51820
```

This means: route traffic for `10.0.0.2` and the `10.1.0.0/24` network to this peer, and accept traffic from the peer only if its source address is within those ranges. It combines routing and a cryptographic access policy in one setting.

> [!tip]+ Common mistake
>
> Setting `AllowedIPs = 0.0.0.0/0` routes all traffic through that peer (full tunnelling) and accepts any source from it. That may be intended for a remote user whose traffic should all pass through the VPN, but on a site-to-site peer it can hijack routing. Scope it carefully.

---

## 5. The Handshake

WireGuard's handshake establishes symmetric session keys for each direction and authenticates both peers using their long-term private keys.

```mermaid
sequenceDiagram
    participant I as Initiator
    participant R as Responder
    Note over I,R: Both know each other's long-term public key from config
    I->>R: msg1: ephemeral DH value + encrypted static identity
    R->>R: Verify initiator identity against known public key
    R->>I: msg2: ephemeral DH value + encrypted static identity + MAC
    I->>I: Verify responder identity
    Note over I,R: Both derive session keys from long-term + ephemeral DH
    I->>R: msg3: encrypted empty payload (confirmation)
    Note over I,R: Session established, data packets use ChaCha20-Poly1305
```

Explanation:

1. The initiator sends a handshake initiation containing an ephemeral public key and its static (long-term) identity encrypted so only the intended responder can read it.
2. The responder verifies the initiator against its configured peers. It replies with its own ephemeral value, encrypted identity, and a message authentication code.
3. The initiator verifies the responder. Both compute the same session keys by combining long-term and ephemeral Diffie-Hellman values.
4. A short confirmation message completes the handshake.

Because both long-term and ephemeral keys contribute to the session keys, WireGuard provides mutual authentication and forward secrecy. The handshake is designed to complete in one round trip, which keeps connection setup fast.

After the handshake, data packets carry a small header with the receiver's index and a counter, then authenticated ciphertext. The counter provides anti-replay protection.

---

## 6. Configuration Example

Consider two lab gateways. Gateway A has private address `10.0.0.1` on the tunnel and public/endpoint address `192.168.56.10`. Gateway B has tunnel address `10.0.0.2` and endpoint `192.168.56.20`.

Gateway A configuration (`/etc/wireguard/wg0.conf`):

```ini
[Interface]
PrivateKey = <A-private-key>
Address = 10.0.0.1/32
ListenPort = 51820

[Peer]
PublicKey = <B-public-key>
AllowedIPs = 10.0.0.2/32, 10.1.0.0/24
Endpoint = 192.168.56.20:51820
PersistentKeepalive = 25
```

Gateway B configuration:

```ini
[Interface]
PrivateKey = <B-private-key>
Address = 10.0.0.2/32
ListenPort = 51820

[Peer]
PublicKey = <A-public-key>
AllowedIPs = 10.0.0.1/32, 10.0.0.0/24
Endpoint = 192.168.56.10:51820
PersistentKeepalive = 25
```

Explanation:

- `PrivateKey` is this host's generated private key.
- `Address` is the tunnel interface address in CIDR notation.
- `ListenPort` is the UDP port; 51820 is the conventional default.
- `PublicKey` in the Peer section is the other side's public key.
- `AllowedIPs` defines routing and accepted sources as described above.
- `Endpoint` is the other peer's reachable address and port.
- `PersistentKeepalive` sends a small packet every 25 seconds to keep NAT mappings and state alive, useful when a peer is behind NAT.

> [!note]+ Placeholders are intentional
>
> `<A-private-key>` and `<B-public-key>` stand for real key material generated with `wg genkey` and `wg pubkey`. They are shown as placeholders because keys are secrets and must never be published. Fill them from your lab's generated files.

Bring the interface up and verify:

```bash
sudo wg-quick up wg0
sudo wg show
```

Explanation: `wg-quick up wg0` reads `/etc/wireguard/wg0.conf`, creates the interface, assigns addresses, adds routes for `AllowedIPs`, and configures peers. `wg show` displays the public key, endpoint, allowed IPs, and handshake and transfer statistics.

Expected output of `wg show` (illustrative):

```text
peer: <B-public-key>
  endpoint: 192.168.56.20:51820
  allowed ips: 10.0.0.2/32, 10.1.0.0/24
  latest handshake: 12 seconds ago
  transfer: 1.20 KiB received, 2.10 KiB sent
```

A recent handshake and non-zero transfer confirm the tunnel is working. Test with `ping -I wg0 10.0.0.2` from gateway A.

> [!warning]+ Access-affecting command
>
> `wg-quick up/down` changes interfaces and routing and can affect connectivity. Use it in a lab. To roll back: `sudo wg-quick down wg0`. Keep an out-of-band session available if the tunnel carries your management traffic.

---

## 7. Strengths, Limitations, and Errors

Strengths:

- Small, auditable codebase and fixed modern cryptography.
- Fast, with kernel-level performance on Linux.
- Simple configuration with a clear key-based identity model.
- Fast one-round-trip handshake and transparent roaming.

Limitations:

- Newer and less universally supported by traditional network vendors than IPsec.
- No built-in user authentication in the base protocol; keys identify machines, not people. User management is layered on by management tools.
- Key distribution at scale needs an external management system.
- Some environments require specific algorithms that WireGuard does not negotiate.

| Error | Consequence | Fix |
|---|---|---|
| Wrong peer public key | Handshake fails | Verify keys on both sides |
| Overly broad AllowedIPs | Routing hijack or unintended access | Scope to required prefixes |
| Private key leaked | Peer impersonation | Rotate immediately |
| Firewall blocks UDP 51820 | No handshake | Permit the port |
| Missing keepalive behind NAT | Tunnel goes stale | Set PersistentKeepalive |

---

## References

- Donenfeld, J. A. *WireGuard: Next Generation Kernel Network Tunnel*. NDSS Symposium, 2017. https://www.wireguard.com/papers/wireguard.pdf. Accessed 2026-11-23.
- Donenfeld, J. A. *WireGuard Protocol and Key Exchange Documentation*. WireGuard, current. https://www.wireguard.com/protocol/. Accessed 2026-11-23.
- WireGuard Project. *wg(8), wg-quick(8) manual pages and Installation Guide*. WireGuard, current. https://www.wireguard.com/. Accessed 2026-11-23.
- Nir, Y. and Langley, A. *RFC 8439: ChaCha20 and Poly1305 for IETF Protocols*. IETF, June 2018. https://www.rfc-editor.org/rfc/rfc8439. Accessed 2026-11-23.
- Noise Protocol Framework. *The Noise Protocol Framework, Revision 34*. noiseprotocol.org, 2018. https://noiseprotocol.org/noise.html. Accessed 2026-11-23.
