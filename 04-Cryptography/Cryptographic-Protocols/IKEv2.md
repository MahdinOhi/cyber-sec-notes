---
title: Internet Key Exchange Version 2 (IKEv2)
aliases:
  - IKEv2
  - IKE Version 2
tags:
  - cryptography
  - protocol
  - key-exchange
  - ipsec
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Internet Key Exchange Version 2 (IKEv2)

> [!info]+ Key idea
>
> IKEv2 is the authenticated key-exchange control plane for IPsec. It uses a SIGMA-style exchange to authenticate peers with signatures or pre-shared keys, derives a hierarchy of keys from one Diffie-Hellman secret, and creates child SAs that carry the actual AH or ESP traffic.

## Purpose and scope

IKEv2, standardised in RFC 7296 in 2014, replaces IKEv1 with a simpler two-exchange handshake, built-in liveness checks, and better handling of network address translation and mobility. Its job is not to encrypt user traffic. Its job is to establish and maintain the Security Associations used by IPsec, which are described in [[IPsec]].

The network-level deployment of IPsec VPNs belongs in `03-Network-Security/`. This note explains the cryptographic part: the IKE SA, the key schedule, the AUTH payload, child SA creation, rekeying, and the attacks that target the exchange itself.

## Architecture and participants

The participants are two IKE endpoints, traditionally called the initiator and the responder. In a site-to-site VPN they are gateways; in a remote-access VPN they are a client and a concentrator. Each endpoint has an identity, a set of authentication credentials, and a set of supported cryptographic proposals.

IKEv2 maintains an IKE SA, which is a protected control channel, and one or more child SAs, which protect user traffic with ESP or AH. The IKE SA has its own encryption and integrity keys, distinct from the child SA keys. Separating them means that compromising a child key does not automatically expose the control channel, and rekeying a child does not require re-authenticating the peers.

Every IKEv2 message has a message ID and a request or response flag. The initiator controls the message ID for each exchange. The responder echoes it. This simple mechanism provides ordering, retransmission correlation, and basic replay defence.

## Message sequence

A normal setup uses two round trips. In IKE_SA_INIT, the initiator sends a security association payload with proposed algorithms, a key exchange payload with its Diffie-Hellman public value, and a nonce. The responder replies with its chosen algorithms, its Diffie-Hellman value, a nonce, and optionally a certificate request.

At this point both sides can compute the shared Diffie-Hellman secret and derive keys for the IKE SA, but they have not authenticated each other. In IKE_AUTH, each side sends an identity payload, optional certificates, and an AUTH payload that proves possession of the authentication key over a transcript of the exchange. The initiator also proposes child SA parameters and traffic selectors in this exchange. The responder confirms them and may return additional certificates or an EAP challenge.

```mermaid
flowchart TD
    A["Initiator: SA proposal, DH public value, nonce"] --> B["Responder: chosen SA, DH value, nonce, certificate request"]
    B --> C["Both sides compute DH secret and IKE SA keys"]
    C --> D["IKE AUTH: identity, certificates, AUTH payload over transcript"]
    D --> E["Responder verifies AUTH and returns its own AUTH"]
    E --> F["First child SA created with ESP or AH keys"]
    F --> G["CREATE_CHILD_SA or INFORMATIONAL exchanges for rekey and liveness"]
```

The transcript covered by AUTH includes the two IKE_SA_INIT messages and, for the responder's AUTH, the initiator's IKE_AUTH message. Binding the signature to the transcript prevents an attacker from altering the proposed algorithms, the nonces, or the Diffie-Hellman values after the fact.

## Key schedule and mathematical structure

Let $g^{ab}$ denote the shared Diffie-Hellman value, $N_i$ and $N_r$ the two nonces, and $prf$ a pseudorandom function such as HMAC-SHA-256. RFC 7296 defines:

$$
\text{SKEYSEED} = prf(N_i \parallel N_r, \; g^{ab})
$$

All further keys are generated from SKEYSEED with the prf+ construction, which expands a short secret into as many bytes as needed by feeding previous output blocks back as input:

$$
prf+(K, S) = T_1 \parallel T_2 \parallel \dots
$$
$$
T_1 = prf(K, S \parallel 0x01), \quad T_2 = prf(K, T_1 \parallel S \parallel 0x02)
$$

The derived material includes $SK_d$ for deriving child SA keys, $SK_{ai}$ and $SK_{ar}$ for IKE SA integrity, $SK_{ei}$ and $SK_{er}$ for IKE SA encryption, and $SK_{pi}$ and $SK_{pr}$ for generating the AUTH payloads. The separate integrity keys for encryption and integrity are used with traditional cipher and MAC pairs; when AES-GCM is used as the IKE cipher, the integrity keys are not needed for IKE messages.

Child SA keys are derived from $SK_d$ and the nonces exchanged in the CREATE_CHILD_SA or IKE_AUTH exchange. If a fresh Diffie-Hellman exchange is included, the new DH secret is mixed in, giving perfect forward secrecy for the child SA. This is the `PFS` setting seen in gateway configuration.

## Authentication and the AUTH payload

With certificate authentication, the AUTH payload is a digital signature over the transcript, computed with the private key corresponding to the identity's certificate. The peer verifies it by validating the certificate chain and then checking the signature. RSA-PSS, ECDSA, and EdDSA are modern choices; RSA with PKCS#1 v1.5 and SHA-1 are historical.

With pre-shared key authentication, AUTH is a MAC keyed by a value derived from the PSK. Because the transcript contains the nonces and DH public values, an eavesdropper has all the public inputs needed to test a guessed PSK offline. A PSK for IKEv2 must therefore be a long random value, not a human-chosen password.

Extensible Authentication Protocol (EAP) support lets remote-access clients authenticate with methods such as TLS certificates inside EAP-TLS. In that mode the responder authenticates first with its own AUTH payload, and the client authenticates through EAP messages carried inside IKE_AUTH.

The trust model is pairwise, not global. Certificate deployments rely on a PKI and on correct revocation checking. PSK deployments rely on secure distribution of the shared secret. IKEv2 does not define a global directory of trusted gateways.

## Encryption, integrity, and packet protection

IKE messages after IKE_SA_INIT are encrypted and integrity-protected with the negotiated IKE SA algorithms. Modern choices are AES-256-GCM or ChaCha20-Poly1305, with HMAC-SHA-256 or HMAC-SHA-512 as the pseudorandom function. Encryption and integrity keys are directional, so an attacker cannot reflect a packet from one direction back into the other.

The child SAs use their own keys, as described in [[IPsec]]. Nested AES-GCM and ESP-AES-GCM are common. The important design point is that one authenticated DH exchange seeds everything, but each context gets independent keys through labelled derivation.

## Replay protection, liveness, and freshness

IKEv2 provides replay protection at two levels. The message ID in each request increments, and responders track which IDs they have answered. Retransmissions carrying the same ID are recognised and handled idempotently. Within the encrypted channel, sequence numbers protect individual messages.

The nonces in IKE_SA_INIT ensure that a recorded exchange cannot be replayed to derive the same keys. Because the responder contributes a fresh nonce, an attacker cannot precompute the transcript.

Liveness is handled by the INFORMATIONAL exchange with an empty payload, effectively a dead-peer detection probe. RFC 5996 bis and RFC 7296 specify that a responder who has not heard from an initiator may send such a request; failure to receive a reply allows the SA to be deleted. This is a cryptographic liveness check inside the encrypted channel, not an unauthenticated ping.

## Security assumptions

IKEv2 assumes that the Diffie-Hellman group is strong, that the nonces contain at least as much entropy as the security level requires, that the pseudorandom function is secure, and that authentication credentials are protected. It assumes the responder can distinguish legitimate peers and that certificate validation includes revocation where required.

It also assumes that the implementation correctly handles the cookies used for denial-of-service mitigation. Under load, a responder can reply to an IKE_SA_INIT with a cookie in a notification payload. The initiator must repeat the request including that cookie and the original message. This forces the initiator to receive at the claimed address before the responder commits to expensive Diffie-Hellman work.

## Common attacks and failure modes

Offline PSK guessing is the most direct attack on weak configurations, as noted above. Downgrade attacks are possible when a responder accepts weak proposals such as MODP group 2 or SHA-1, because an active attacker can block stronger offers. Strict proposal lists on both endpoints eliminate this.

Denial-of-service amplification is possible against an unprotected responder, since IKE_SA_INIT is unauthenticated and Diffie-Hellman is expensive. Cookies, rate limiting, and the optional puzzle mechanisms are the defences.

Man-in-the-middle attacks succeed if certificate validation is disabled or if an organisations uses a PSK shared with an untrusted party. Reflection attacks are prevented by the direction-specific keys and by binding identities to the transcript.

A subtle failure is the absence of forward secrecy on child SAs when `PFS` is disabled. A compromised $SK_d$ then exposes all current and future child keys until the IKE SA itself is rekeyed.

## Defensive configuration and practical implementation

A strong IKEv2 policy uses elliptic-curve Diffie-Hellman, AEAD encryption, SHA-2 pseudorandom functions, certificate authentication, and PFS on child SA rekeys. The following vendor-neutral proposal illustrates the intent:

```text
IKE SA proposal:
  DH group: 20 or 19, never groups 1, 2, or 5
  encryption: AES-256-GCM
  prf: PRF-HMAC-SHA-256
  authentication: ECDSA P-256 certificate or RSA-PSS with SHA-256

Child SA proposal:
  protocol: ESP with AES-256-GCM
  PFS DH group: 20 or 19
  lifetime: 3600 seconds
```

On Linux with strongSwan, these settings appear in `swanctl.conf` under `proposals` and `local`/`remote` authentication sections. The following commands inspect the result:

```bash
swanctl --list-sas
swanctl --list-conns
swanctl --initiate --child net-to-net
```

The output of `--list-sas` shows the negotiated IKE SA and child SA, including the algorithms and the rekey times. That is the verification step that confirms the intended proposal was actually selected.

## Message formats and negotiation mechanics

Every IKEv2 message begins with an ISAKMP header containing two SPIs, a version field, exchange type, flags, a message ID, and a length. The initiator's SPI and responder's SPI together identify the IKE SA. The flags include the response bit and, for IKE_SA_INIT, an encryption bit that is set once the initial keys are available. The message ID acts as a sequence number for the exchange and as the base for the sequence numbers of encrypted IKE messages.

Payloads are chained after the header. Common payload types include SA, KE, Nonce, ID, CERT, CERTREQ, AUTH, TS, N, and SK. The SA payload carries proposals, each containing transforms; transforms are nested so that an encryption algorithm can be paired with a key length. The KE payload carries the Diffie-Hellman public value, and its group number must match one of the transforms offered in the SA payload. A mismatch is a malformed exchange and must be rejected.

Negotiation follows a simple rule. The initiator lists proposals in preference order. The responder selects one proposal and returns it. Because the selected proposal is also covered by the transcript that AUTH signs, an active attacker cannot replace it with a weaker one after the fact. This is a major simplification over IKEv1, where aggressive mode and multiple negotiation rounds created many opportunities for downgrade and offline guessing.

## Cookies and denial-of-service handling in detail

The IKE_SA_INIT exchange is unauthenticated, so any host can force the responder to generate a Diffie-Hellman value and perform a scalar multiplication. Under flood conditions, the responder may respond with a notification payload containing a cookie instead of doing the expensive work. The cookie is typically a keyed hash over the initiator's address and port, a secret known only to the responder, and the original message contents.

The initiator must then resend the IKE_SA_INIT with the cookie included and with the same nonce and Diffie-Hellman value as before. The responder verifies the cookie cheaply and only then performs the full exchange. Because an attacker who spoofs a source address cannot receive the cookie, the mechanism forces the attacker to be reachable at the claimed address. It does not stop a flooding attacker who uses real addresses, so rate limiting and puzzle-based mechanisms remain necessary at the network layer.

## Child SA creation, rekeying, and deletion

The CREATE_CHILD_SA exchange serves three purposes. It creates an additional child SA, it rekeys an existing child SA, and it rekeys the IKE SA itself. When rekeying a child with forward secrecy, the exchange carries a new KE payload; the resulting Diffie-Hellman value is mixed with $SK_d$ to produce fresh child keys. When no KE payload is present, the new keys come only from the existing IKE SA material, which is cheaper but does not provide forward secrecy against later compromise of $SK_d$.

The INFORMATIONAL exchange carries delete notifications, liveness probes, and other control information. Deletion is a cooperative notification: a peer sends a DELETE payload listing the SPIs it is removing. The receiver removes the matching SA. Because deletion messages are authenticated and encrypted, an attacker cannot force a peer to drop an SA by spoofing a delete, but they can drop genuine delete packets, leaving stale state until lifetimes expire.

Rekeying the IKE SA replaces the whole key hierarchy, including the AUTH keys. The old IKE SA remains until the new one is established. During this overlap, both sets of SPIs are valid, which is a detail that packet traces often show as apparently duplicate exchanges.

## A worked key-schedule sketch

Suppose the negotiated pseudorandom function is HMAC-SHA-256 and the group is 20, the 384-bit random elliptic curve. Both sides contribute 32-byte nonces. The shared point is encoded as a byte string and used as input to the first prf call with the concatenation of the two nonces as the key. The result, SKEYSEED, is 32 bytes. A second prf+ expansion then produces seven values in sequence, each 32 bytes: the child derivation key, two IKE integrity keys, two IKE encryption keys, and two AUTH keys. If AES-256-GCM is selected as the IKE cipher, the 32-byte encryption keys are used directly and the integrity keys are not needed for IKE record protection.

The AUTH payload for the initiator is then computed over the concatenation of the two IKE_SA_INIT messages and the initiator's IKE_AUTH message header and payloads up to the AUTH field. With a signature, the transcript is hashed and signed. With a pre-shared key, $SK_{pi}$ is used as the prf key over the transcript. The responder computes a related value with $SK_{pr}$. If either check fails, the SA is deleted immediately.

This construction is a variant of the SIGMA family, the same broad design used in TLS 1.3 and in the lightweight EDHOC protocol described in [[Cryptographic-Protocols-in-IoT]]. Its strength is that it couples identity to a fresh DH exchange and to the exact algorithm negotiation, so an attacker cannot mix values from different sessions.

## Relationship to the rest of the vault

IKEv2 is the control plane of the protocol documented in [[IPsec]]. Its SIGMA-style construction is conceptually related to the authenticated key exchange in [[TLS-1.3]] and to the lightweight EDHOC design described in [[Cryptographic-Protocols-in-IoT]]. The mathematics is covered in [[Diffie-Hellman-Key-Exchange]], [[HKDF]], [[HMAC]], and [[Digital-Signatures]]. Operational deployment belongs in `03-Network-Security/`.

## References

- [RFC 7296: Internet Key Exchange Protocol Version 2 (IKEv2)](https://www.rfc-editor.org/rfc/rfc7296) — IETF, 2014. Accessed 2026-11-24.
- [RFC 4301: Security Architecture for the Internet Protocol](https://www.rfc-editor.org/rfc/rfc4301) — IETF, 2005. Accessed 2026-11-24.
- [RFC 5996: Internet Key Exchange Protocol Version 2 (IKEv2), obsoleted by RFC 7296](https://www.rfc-editor.org/rfc/rfc5996) — IETF, 2010. Accessed 2026-11-24.
- [RFC 4555: IKEv2 Mobility and Multihoming Protocol (MOBIKE)](https://www.rfc-editor.org/rfc/rfc4555) — IETF, 2006. Accessed 2026-11-24.
- [RFC 5723: Internet Key Exchange Protocol Version 2 (IKEv2) Session Resumption](https://www.rfc-editor.org/rfc/rfc5723) — IETF, 2010. Accessed 2026-11-24.
- [RFC 8247: Algorithm Implementation Requirements and Usage Guidance for IKEv2](https://www.rfc-editor.org/rfc/rfc8247) — IETF, 2017. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, 2010. Accessed 2026-11-24.
