---
title: Cryptographic Protocols in IoT
aliases:
  - IoT Cryptography
  - Constrained Device Protocols
tags:
  - cryptography
  - protocol
  - iot
  - constrained-environments
type: protocol
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Cryptographic Protocols in IoT

> [!info]+ Key idea
>
> IoT cryptography must deliver authentication, key establishment, and message protection with tiny messages and minimal code. The IETF answer is a compact stack of CBOR, COSE, OSCORE, and EDHOC, while devices also rely on hardware roots of trust, secure boot, and unique per-device keys.

## Purpose and constraints

Internet of Things devices are often constrained in memory, storage, processing power, energy, and bandwidth. RFC 7228 defines terminology for these constraints. Links may be lossy, low-bandwidth, and sleep-dominated, so a handshake that is cheap on a server can be expensive on a sensor. Message size matters because a few extra bytes can force fragmentation across radio frames. Code size matters because firmware updates must fit in flash memory.

The networking fundamentals of these devices belong in `01-Networking-Fundamentals/`, and device hardening in `02-System-Security/`. This note explains the cryptographic protocols: DTLS, OSCORE, EDHOC, the CBOR-based object-security stack, and the hardware assumptions that make them useful.

## Architecture, participants, and the protocol stack

A typical deployment has a constrained device, a gateway, and a cloud service. The device may talk directly to the cloud or through a gateway that forwards messages. In many protocols the gateway is not trusted with application plaintext, so protection must be end to end between device and service.

The IETF stack layers as follows. CoAP in RFC 7252 is a lightweight request-response protocol with a header only a few bytes long. CBOR in RFC 8949 is a compact binary data format. COSE in RFC 9052 and RFC 9053 provides signing, MACs, and encryption encoded in CBOR. OSCORE in RFC 8613 protects CoAP messages end to end, including selected header options, while leaving the outer headers readable for routing. EDHOC in RFC 9528 establishes keys for OSCORE using a very small authenticated Diffie-Hellman exchange.

DTLS in RFC 9147 is the datagram variant of TLS and can protect CoAP hop by hop. It is heavier than OSCORE but useful when a full transport-security session is needed. These protocols are complements, not rivals: DTLS can protect a device-to-gateway hop while OSCORE protects the device-to-cloud content through the gateway.

```mermaid
flowchart TD
    A["Device with hardware root of trust"] --> B["EDHOC three-message authenticated key exchange"]
    B --> C["Establish OSCORE security context"]
    C --> D["CoAP request protected with COSE and AEAD"]
    D --> E["Gateway forwards ciphertext without decrypting"]
    E --> F["Cloud service verifies and decrypts"]
    A --> G["Secure boot and signed firmware updates"]
```

The diagram shows two independent concerns. EDHOC and OSCORE protect communication; secure boot and signed firmware protect the device itself.

## EDHOC and lightweight key establishment

EDHOC, specified in RFC 9528 and published in 2024, provides mutual authentication, forward secrecy, identity protection, and cipher-suite negotiation in three mandatory messages plus an optional fourth. It is built on a variant of the SIGMA-I protocol, specifically the MAC-then-Sign form also used in IKEv2, and reuses CBOR, COSE, and HKDF so that the additional code size is small.

The initiator sends a method, a list of cipher suites, an ephemeral ECDH public key, and a connection identifier. The responder replies with its ephemeral public key, encrypted identifier and credential reference, and a signature or MAC over a transcript that includes both ephemeral keys. The initiator returns an encrypted authentication value. Transcript hashes bind all messages, so a change to any field causes verification to fail.

Authentication can use signature keys or static Diffie-Hellman keys. Static DH authentication produces much smaller messages because a MAC is shorter than a signature. EDHOC always uses ephemeral-ephemeral DH for the session key, so forward secrecy does not depend on the authentication method. Credentials may be raw public keys, CWT claims sets, X.509 certificates, or C509 certificates, identified by compact COSE header parameters. The application decides whether a credential is trusted; EDHOC provides proof of possession of the corresponding private key.

Example message sizes in the RFC range from about 101 bytes total with static DH keys and key identifiers to more than 240 bytes with signature keys and certificate hashes. By comparison, a DTLS 1.3 handshake with ECDHE and a connection identifier is substantially larger.

## Cryptographic primitives and object security

COSE defines structures analogous to JOSE but encoded in CBOR. COSE_Sign1 provides a single signature, COSE_Mac0 a MAC, and COSE_Encrypt0 encryption with AEAD. Algorithms are named in the COSE registry, for example Ed25519, ES256, A128GCM, and AES-CCM. AES-CCM with a short tag is common on low-power radios because it is efficient in hardware; IEEE 802.15.4 uses AES-CCM at the link layer.

OSCORE protects a CoAP message by encrypting the payload and selected options into a COSE object, while leaving enough of the outer header for proxies to route the request. A security context holds a master secret, a sender ID, a recipient ID, and sequence numbers for each direction. Because the sequence number is used in the AEAD nonce, OSCORE enforces a replay window on received messages. This gives end-to-end confidentiality and integrity even when the gateway is untrusted.

Key derivation in EDHOC uses EDHOC_KDF, which is built on HKDF and mixes in transcript hashes and previous messages so that every derived key depends on the full exchange. Application keys are exported from the resulting PRK_out. The mathematical basis is ordinary elliptic-curve Diffie-Hellman, $K = a \cdot B = b \cdot A$, usually with X25519 or P-256.

## Authentication, trust model, and device identity

Device identity often starts in hardware. A secure element or TPM holds a unique private key generated on the device, with certificate provisioning performed during manufacturing. Secure boot verifies each firmware stage with a signature chain rooted in immutable ROM code, and rollback protection prevents an attacker from loading an older, vulnerable firmware image. Without these controls, cryptographic keys can be extracted and the protocol guarantees collapse.

Commissioning establishes ownership and network credentials. Some ecosystems use a password-authenticated exchange such as SPAKE2+ during commissioning, so a short human-readable code can establish a strong shared secret without exposing it to a passive observer. This is the same family of techniques as PAKE in [[Authentication-Protocols]] and should be preferred over shipping a default password.

The trust model usually combines a manufacturer root of trust with per-device credentials. Cloud services validate device certificates against a manufacturer CA and check revocation or device-registration status. EDHOC deliberately leaves credential validation to the application because different deployments have different trust infrastructures.

## Encryption, integrity, and replay protection

Data at rest and in transit both need protection. Flash encryption protects stored keys and firmware, while OSCORE or DTLS protects messages. Unique per-device keys are essential: a single fleet-wide key means that compromising one device compromises all devices.

Replay protection in OSCORE uses a sequence number in the protected COSE object and a sliding window at the receiver. EDHOC uses transcript hashes and a lockstep message flow, so reordering is detected without additional sequence numbers, although the transport is expected to handle duplication and loss. DTLS 1.3 has its own replay window. A device that loses power and resets its sequence number must persist it or rekey, or an attacker can replay old packets.

## Security assumptions and common attacks

Cryptographic protocols assume the device can generate unpredictable randomness, protect private keys, and retain replay state. Cheap microcontrollers sometimes lack a true random source, and a predictable key generator destroys all subsequent security. Firmware that stores keys in plaintext flash, or debug interfaces left enabled, are common real-world failures.

Attacks include physical tampering and side-channel analysis to extract keys, replay of captured commands, battery-exhaustion denial of service, firmware downgrade, impersonation using cloned credentials, and amplification or fragmentation abuse on lossy links. An attacker who controls a gateway can drop or delay messages even when OSCORE prevents reading them.

Defenses include hardware key storage, secure boot with rollback counters, unique credentials per device, rate limiting, authenticated firmware updates, disabling debug interfaces in production, and using OSCORE so that gateways never see application plaintext. Baselines such as NIST IR 8259 and ETSI EN 303 645 give guidance on device capabilities and lifecycle requirements.

## Defensive configuration and practical implementation

A modern constrained design uses EDHOC to establish an OSCORE context, Ed25519 or P-256 for authentication, X25519 or P-256 for key exchange, AES-CCM or AES-GCM for AEAD, SHA-256 for hashing, and HKDF for derivation. Test vectors for EDHOC are published in RFC 9529, and implementations should validate against them before interoperability testing.

The following simplified configuration sketch shows the kind of policy an application profile must fix in advance. It is illustrative, not a complete implementation:

```text
EDHOC method: 0 with signature authentication
Cipher suite: 2 with AES-CCM-16-64-128 and Ed25519
Credentials: raw public keys referenced by kid
Transport: CoAP in reliable mode with message correlation
OSCORE replay window: 32
Updates: rotate OSCORE context after 2^20 messages
```

Each choice trades message size against security. A 64-bit AEAD tag is acceptable in some constrained radio settings but offers a lower forgery margin than a 128-bit tag, so higher-value deployments should choose a suite with a full-length tag.

## Standards landscape and design history

Early IoT security relied on link-layer mechanisms such as AES-CCM in IEEE 802.15.4 and on TLS or DTLS adapted from the web. Those worked but were expensive for devices with a few kilobytes of RAM. The IETF responded with a family of compact standards. CoAP in 2014 provided a lightweight web transfer protocol, CBOR in 2020 a compact data format, COSE a cryptographic envelope, OSCORE in 2019 end-to-end object security, and EDHOC in 2024 a small authenticated key exchange. DTLS 1.3 in 2022 modernised the datagram transport option.

The design pattern is reuse. EDHOC does not invent a new cryptographic primitive; it uses COSE for algorithms and credentials, CBOR for encoding, and HKDF for key derivation. OSCORE does not invent a new AEAD; it uses COSE encryption. This reuse keeps code size low, which is essential when a firmware update must fit in a constrained flash partition.

A second pattern is separating hop-by-hop from end-to-end protection. DTLS protects a link to a gateway. OSCORE protects the application payload across the gateway to the cloud. A deployment can use both, and doing so is common when the gateway performs routing or protocol translation but should not read sensor data.

## Provisioning and lifecycle in depth

Cryptography on a device is only as good as the lifecycle around it. Manufacturing should generate a unique key pair inside the device or inject keys in a secured facility, then record the public key and device identifier in a registry. Provisioning transfers ownership and installs network credentials using a authenticated channel, often with a short code shown on the device or a QR label. Commissioning protocols based on PAKE allow a low-entropy code to establish a strong secret without exposing it to an observer.

During operation, signed firmware updates are verified with a public key stored in immutable boot ROM or a secure element. A monotonic version counter prevents rollback. Firmware should disable debug interfaces in production, lock flash where possible, and store keys in a secure element that resists extraction. When a device is decommissioned, its credentials must be revoked in the registry and any locally stored keys erased.

Rekeying is part of the lifecycle. OSCORE sequence numbers eventually approach exhaustion, EDHOC sessions may need refreshing after a device reboot, and static authentication keys may be rotated. A design that assumes a device will never be rekeyed will fail in the field. Choosing how often to rekey is a trade-off between energy cost and the window of exposure after a compromise.

## Approaches compared

| Approach | Message overhead | End to end through gateway | Authentication | Typical use |
|---|---|---|---|---|
| DTLS 1.3 | Moderate, handshake is large | No, terminates at gateway | Certificates or PSK | Device to local gateway |
| OSCORE | Small, a few bytes per message | Yes | Context from EDHOC or provisioning | CoAP to cloud |
| EDHOC plus OSCORE | Three small setup messages | Yes | RPK, CWT or certificate | Constrained device onboarding |
| Link-layer AES-CCM | Minimal | No | Pre-shared keys | Radio link only |

The table shows why EDHOC and OSCORE are often chosen together. DTLS remains valuable where a full security session is required, but its handshake is much larger than EDHOC's roughly one hundred byte messages.

## Randomness, key storage, and physical security

Constrained devices are particularly vulnerable to randomness failures. A sensor that boots from a deterministic state and reads the same radio measurements may produce the same "random" bytes on every device. If X25519 private keys or AEAD nonces are derived from that source, the entire fleet can be compromised at once. A hardware random number generator, combined with a health test and a seed mixed in at manufacturing, is the expected design. The same principle appears in the general guidance in [[Secure-Random-Number-Generation]].

Key storage should use a secure element or a Trusted Execution Environment where available. These components protect against direct flash reads and can perform signing operations without exposing the private key to the main processor. They also support monotonic counters used for rollback protection and for OSCORE sequence-number persistence. If a device lacks such hardware, keys should at least be encrypted under a key derived from a device-unique secret and stored separately from the ciphertext.

Physical security cannot be assumed. An attacker with the device can probe debug ports, decapsulate chips, or glitch the processor to bypass checks. Cryptographic protocol design cannot fully compensate for this, so the practical defence is a combination of hardware protections, short key lifetimes, fleet monitoring for abnormal behaviour, and rapid revocation of compromised device credentials. A protocol that assumes devices are physically secure will fail in most IoT deployments. This is why standards and baselines for connected devices treat hardware protection, updateability, and credential lifecycle as first-class security requirements rather than optional extras. A device that cannot be securely updated will eventually run vulnerable firmware, and a device whose keys cannot be revoked will remain a liability long after it is removed from service.

## Relationship to the rest of the vault

IKEv2 is the larger sibling of EDHOC and is documented in [[IKEv2]]. DTLS and TLS are in [[Introduction-to-TLS]] and `01-Networking-Fundamentals/Protocols/DTLS.md`. The primitives are [[X25519]], [[Ed25519]], [[AEAD]], and [[HKDF]]. Key management and hardware storage belong in `02-System-Security/` and `07-Web-Security/` covers provisioning interfaces.

## References

- [RFC 9528: Ephemeral Diffie-Hellman Over COSE (EDHOC)](https://www.rfc-editor.org/rfc/rfc9528) — IETF, 2024. Accessed 2026-11-24.
- [RFC 8613: Object Security for Constrained RESTful Environments (OSCORE)](https://www.rfc-editor.org/rfc/rfc8613) — IETF, 2019. Accessed 2026-11-24.
- [RFC 9052: CBOR Object Signing and Encryption (COSE): Structures and Process](https://www.rfc-editor.org/rfc/rfc9052) — IETF, 2022. Accessed 2026-11-24.
- [RFC 9053: CBOR Object Signing and Encryption (COSE): Initial Algorithms](https://www.rfc-editor.org/rfc/rfc9053) — IETF, 2022. Accessed 2026-11-24.
- [RFC 7252: The Constrained Application Protocol (CoAP)](https://www.rfc-editor.org/rfc/rfc7252) — IETF, 2014. Accessed 2026-11-24.
- [RFC 8949: Concise Binary Object Representation (CBOR)](https://www.rfc-editor.org/rfc/rfc8949) — IETF, 2020. Accessed 2026-11-24.
- [RFC 9147: The Datagram Transport Layer Security (DTLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9147) — IETF, 2022. Accessed 2026-11-24.
- [RFC 7228: Terminology for Constrained-Node Networks](https://www.rfc-editor.org/rfc/rfc7228) — IETF, 2014. Accessed 2026-11-24.
