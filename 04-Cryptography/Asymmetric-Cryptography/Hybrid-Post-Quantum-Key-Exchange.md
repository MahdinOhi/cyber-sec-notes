---
title: Hybrid Post-Quantum Key Exchange
aliases:
  - Hybrid Key Exchange
  - PQ Hybrid Key Agreement
tags:
  - cryptography
  - post-quantum
  - key-exchange
  - tls
  - standards
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Hybrid Post-Quantum Key Exchange

> [!info]+ Key idea
>
> Hybrid post-quantum key exchange runs a classical algorithm and a post-quantum algorithm together and combines their secrets, so the session stays secure as long as at least one component remains unbroken. RFC 9954 defines the construction for TLS 1.3, and its security goal is stated in RFC 9794 terminology.

## Introduction

A hybrid key exchange combines two or more key exchange algorithms based on different mathematical assumptions. In the motivating case, one algorithm is traditional, such as X25519 or ECDH with secp256r1, and the other is post-quantum, such as [[ML-KEM]]. The combined shared secret is secure as long as at least one component is secure. This is a hedge against two uncertainties: quantum computers may eventually break the classical component, and the relatively new post-quantum component may have a cryptographic weakness not yet discovered.

RFC 9954, "Hybrid Key Exchange in TLS 1.3," was published by the IETF in July 2026 as an Informational RFC. It grew out of the earlier Internet-Draft draft-ietf-tls-hybrid-design and describes a simple concatenation-based construction. RFC 9794, "Terminology for Post-Quantum Traditional Hybrid Schemes," published June 2025, defines the vocabulary. The hybrid approach is one part of the broader migration described in [[Post-Quantum-Cryptography]] and NIST IR 8547 transition planning.

> [!important]+ Post-quantum is not quantum key distribution
>
> Hybrid post-quantum key exchange combines classical and post-quantum algorithms in an ordinary protocol over an ordinary network. It is not quantum cryptography or quantum key distribution (QKD). QKD uses quantum states and dedicated hardware to detect eavesdropping on a physical channel. Hybrid PQC requires no special channel and can be deployed in software. See [[Quantum-Computing-and-Cryptography]].

## Motivation

Three reasons drive hybrid deployment.

- Harvest-now-decrypt-later. An adversary can record encrypted sessions today and decrypt them later with a quantum computer. Hybrid key exchange offers post-quantum protection for recorded traffic while retaining the classical security guarantee.
- Confidence management. RSA, Diffie-Hellman, and elliptic curves have decades of cryptanalysis behind them. Post-quantum schemes such as ML-KEM have a shorter analysis history. Combining them means neither single assumption must carry the entire session.
- Regulatory compatibility. Some deployments must retain a NIST-approved classical component for compliance reasons while adding a post-quantum component for future safety. RFC 9954 notes that NIST SP 800-56Cr2 lists simple concatenation as an approved method for generating a hybrid shared secret when one constituent secret comes from an approved method.

The ideal long-term state would be to trust a single well-understood algorithm. Hybrid operation is a transitional measure, not an end goal.

## The concatenation construction

RFC 9954 models key agreement as a key encapsulation mechanism with three algorithms: KeyGen, Encaps, and Decaps, as defined in [[Key-Encapsulation]]. Diffie-Hellman can be expressed in this framework by treating the secret exponent as the secret key and $g^{xy}$ as the shared secret.

### Negotiation

Each hybrid combination is registered as a single named group in the TLS supported_groups extension. The identifier represents an ordered pair of component algorithms and is treated as opaque; no internal grammar is implied. Clients list groups in descending preference order and the server selects one.

Real combinations in the IANA registry include X25519 paired with ML-KEM-768 and secp256r1 paired with ML-KEM-768. Consult the IANA TLS parameters registry for the current list, because new identifiers continue to be assigned. Do not invent names for use in configurations.

### Transmitting shares

The TLS 1.3 KeyShareEntry structure holds a key_exchange field. For a hybrid group, that field contains the concatenation of the component values:

- Client share: ephemeral ECDH public key followed by the ML-KEM public key.
- Server share: ephemeral ECDH public key followed by the ML-KEM ciphertext.

The values are concatenated directly, without extra length fields, because each component has a fixed length once the group is fixed. RFC 9954 warns that variable-length secrets are dangerous because they can introduce timing side channels in hash processing.

### Combining the secrets

Both shared secrets are concatenated and inserted into the TLS 1.3 key schedule in place of the ordinary ECDHE secret:

\[
S_{\text{hybrid}} = S_{\text{classical}} \,\|\, S_{\text{pq}},
\]

\[
K = \mathsf{HKDF\text{-}Extract}(\text{salt},\, S_{\text{hybrid}}).
\]

Here $S_{\text{classical}}$ is the ECDH shared secret, $S_{\text{pq}}$ is the ML-KEM shared secret from [[ML-KEM]], the operator $\|$ denotes concatenation, and $K$ becomes the Handshake Secret input to the key schedule. From that point on, TLS uses [[HKDF]] Derive-Secret calls exactly as in [[TLS]] and [[TLS-Handshake]].

Security analysis by Bindel and colleagues, cited by RFC 9954, shows this combiner corresponds to a dual-PRF combiner and preserves security as long as the hash function behaves as a dual PRF. Informally, an attacker must break both components to learn the session key, because either component alone leaves the concatenated secret unpredictable.

## Message flow

```mermaid
flowchart TD
    A["Client sends ClientHello with supported_groups listing hybrid groups"] --> B["Client sends KeyShare with X25519 share plus ML-KEM public key"]
    B --> C["Server selects the hybrid group"]
    C --> D["Server computes ECDH secret and ML-KEM encapsulation"]
    D --> E["Server sends KeyShare with ECDH share plus ML-KEM ciphertext"]
    E --> F["Client computes ECDH secret and decapsulates ML-KEM ciphertext"]
    D --> G["Both sides concatenate the two shared secrets"]
    F --> G
    G --> H["HKDF-Extract produces the Handshake Secret"]
    H --> I["Finish the TLS handshake with authenticated transcript"]
    I --> J["Application traffic protected by AEAD"]
```

The diagram shows that both parties perform two independent key agreements and that the combination happens before the TLS key schedule. The Finished messages authenticate the transcript, which is what prevents an attacker from silently stripping the post-quantum component.

## Security considerations

### Downgrade protection

If an attacker can remove the hybrid group from negotiation, the connection falls back to a purely classical group and loses post-quantum protection. TLS 1.3 protects against this because the handshake transcript is authenticated by the Finished messages. Any modification to ClientHello or ServerHello changes the transcript and causes verification to fail. This is the same principle used against the downgrade attacks described in [[Common-TLS-Attacks]] and [[Downgrade-Attacks]].

Clients must also consider their fallback policy. RFC 9954 describes three scenarios: hybrid-aware client and server negotiate hybrid; a hybrid-aware client may fall back to classical with a non-hybrid-aware server; and a hybrid-aware server may accept a classical-only client. Whether to permit fallback is a policy decision, not purely a protocol detail.

### Component independence

The component key shares must be generated independently, except that the same component value may be reused within a single ClientHello when offering multiple groups that share a component. Reusing randomness across sessions is forbidden. For ML-KEM, the encapsulation randomness must never repeat, as emphasized in [[ML-KEM]].

### Public key and ciphertext sizes

Post-quantum public keys and ciphertexts are far larger than elliptic-curve values. ML-KEM-768 uses a 1184-byte public key and a 1088-byte ciphertext, compared with 32 bytes for X25519. A ClientHello offering several hybrid groups can exceed a single network packet, which affects latency and can interact with middleboxes. RFC 9954 discusses these constraints and notes that all ML-KEM parameter sets fit within the 16-bit KeyShareEntry field.

### Failure handling

ML-KEM decapsulation can return an implicit rejection value rather than an explicit failure, as described in [[ML-KEM]]. The hybrid construction must not branch differently based on failure, because that would create an oracle. Constant-time implementation is required throughout.

### Standards status

RFC 9954 is an Informational RFC, not an Internet Standards Track specification. It documents the IETF community's agreed construction, but protocols continue to evolve. The relevant NIST documents are FIPS 203 for ML-KEM and SP 800-56Cr2 for key derivation in key establishment. Recheck the IANA registry and IETF TLS working group before treating a specific named group as a stable deployment recommendation.

## Deployment options beyond TLS

- IKEv2 supports multiple key exchanges in RFC 9370 and can mix preshared keys for post-quantum resistance in RFC 8784.
- HPKE, defined in RFC 9180, provides a general hybrid public key encryption framework into which KEMs can be plugged.
- SSH, WireGuard, and messaging protocols have their own hybrid designs at various stages; verify each before describing it as standardized.

The same principle applies everywhere: combine independent assumptions, feed all component secrets into a single key schedule, and authenticate the negotiation so it cannot be downgraded unnoticed.

## Comparison of approaches

| Approach | Security if classical is broken | Security if PQ is broken | Deployment cost |
|---|---|---|---|
| Classical only | No | Not applicable | Low |
| Post-quantum only | Yes | No | Low to moderate |
| Hybrid classical plus PQ | Yes | Yes | Higher bandwidth, moderate CPU |
| QKD | Physical-layer dependent | Not applicable | Dedicated hardware and channel |

Hybrid is the only option in this table that tolerates a failure of either algorithmic assumption, which is why it is the default choice for early TLS deployment.

## Relationship to other notes

[[ML-KEM]] supplies the post-quantum component. [[Diffie-Hellman-Key-Exchange]], [[X25519]], and [[Elliptic-Curve-Diffie-Hellman]] supply the classical component. [[TLS]], [[TLS-Handshake]], and [[HKDF]] explain the key schedule, while [[Post-Quantum-Cryptography]] and [[Quantum-Computing-and-Cryptography]] explain why migration is needed. [[Key-Encapsulation]] defines the KEM abstraction used by RFC 9954.

## Historical experiments and deployments

Hybrid key exchange is not new. Google ran CECPQ1 in 2016, combining X25519 with the NewHope lattice scheme in Chrome, and CECPQ2 in 2018, combining X25519 with a lattice-based KEM. Cloudflare and AWS subsequently deployed hybrid TLS in production, and the Open Quantum Safe project provided provider implementations for OpenSSL. RFC 9954 cites these experiments as motivation and related work.

These deployments demonstrated that hybrid key exchange is operationally feasible: the main costs are larger handshakes and additional CPU work, both of which proved acceptable on ordinary networks. They also showed why standards work matters. Early experiments used ad hoc encodings and algorithm identifiers, whereas RFC 9954 defines a single construction that multiple implementations can follow and that can be registered in the IANA supported groups registry.

## Why concatenation works

The combiner in RFC 9954 is deliberately simple. Suppose the classical secret $S_c$ is unpredictable to an attacker who lacks the classical private key, and the post-quantum secret $S_p$ is unpredictable to an attacker who lacks the post-quantum secret key. If the two components are generated independently, then an attacker who breaks only one component still sees a value $S_c \,\|\, S_p$ with one unknown, high-entropy half. Feeding that value through HKDF-Extract produces a pseudorandom key as long as the hash behaves as a dual PRF, which is the formal property identified in the security analysis.

Independence is essential. If the same random source with the same output were reused for both components, breaking one would reveal the other. RFC 9954 therefore requires that key exchange values for different algorithms be generated independently. It permits reusing the same component share within a single ClientHello when offering multiple hybrid groups, which reduces duplicated data without introducing cross-session reuse.

Fixed lengths are the other essential condition. Because the concatenation has no length prefix, both components must have fixed sizes once the group is chosen. Variable-length secrets would make the combined value ambiguous and could create timing side channels in the hash function, as discussed in [[Timing-Attacks]]. All ML-KEM parameter sets have fixed-length public keys, ciphertexts, and shared secrets, which is one reason they fit this construction cleanly.

## Other protocols and further reading

- IKEv2 can perform multiple key exchanges in a single handshake using RFC 9370, and RFC 8784 lets it mix in a preshared key for post-quantum resistance. This follows the same principle as TLS hybrid groups: all component secrets feed into the key derivation.
- HPKE, specified in RFC 9180, defines a flexible hybrid public key encryption framework that can use different KEMs and key derivation functions. It is useful for application-layer encryption where a full TLS handshake is inappropriate.
- SSH and messaging protocols have their own designs. Some are still evolving, so check the current specification before describing a particular combination as stable or standardized.
- Cryptographic combiners have been studied generally by Giacon and colleagues and by Bindel and colleagues; RFC 9954 references this work when justifying its dual-PRF analysis.

## Operational guidance

- Log the negotiated named group so you can verify that hybrid groups are actually being used. A connection that silently falls back to classical provides no post-quantum protection.
- Test handshake sizes on your network path. A ClientHello carrying several hybrid shares can exceed a single packet and may interact badly with middleboxes.
- Monitor CPU cost on high-volume servers. ML-KEM operations are fast, but doing both a classical and a post-quantum exchange increases work, and signature sizes affect certificate chains too.
- Plan for algorithm replacement. Crypto-agility means keeping the group list configurable and avoiding hardcoded assumptions about key lengths.
- Do not claim FIPS compliance for a hybrid combination merely because one component is FIPS-approved. Consult the current validation guidance and the exact module's validation certificate.

## What happens when a component fails

It is useful to walk through the two failure cases explicitly. If the classical component is broken by a quantum computer but the post-quantum component remains secure, the attacker learns $S_c$ but still faces the unknown $S_p$. Because the two are concatenated before HKDF-Extract, the attacker cannot compute the handshake secret. If instead the post-quantum scheme is broken by a cryptanalytic advance but X25519 or ECDH remains secure, the attacker learns $S_p$ but not $S_c$, and the session is still protected. Only the failure of both components at once breaks the session key. This is exactly the property that single-algorithm key exchange cannot offer.

The same reasoning does not automatically extend to authentication. A hybrid key exchange protects the confidentiality of the session key, but the peer is still authenticated by signatures or certificates. If those signatures come from a quantum-vulnerable algorithm, a future quantum attacker can forge them and impersonate a server in a recorded or future session. A complete post-quantum migration therefore needs both hybrid or post-quantum key establishment and post-quantum authentication, using algorithms such as [[ML-DSA]] or [[SLH-DSA]]. RFC 9954 explicitly excludes authentication from its scope, and the NIST FAQ notes that session authentication cannot be broken retroactively in the same way as encryption, which affects prioritization.

## Testing and verification

To verify a hybrid deployment, capture a local handshake and inspect the supported_groups and key_share extensions. Confirm that the negotiated group is a hybrid group and that the key share contains two concatenated values of the expected lengths. RFC 9954 specifies that the order of concatenated values follows the order of algorithms in the named group, so a parser that knows the group definition can split the field unambiguously.

Negative tests should include a server that offers only classical groups, to confirm the intended fallback behavior, and a modified transcript, to confirm that the Finished messages reject the downgrade. Never test against public systems; use a local lab server with generated keys as described in the vault's lab environment guidance.

## References

- [Hybrid Key Exchange in TLS 1.3](https://www.rfc-editor.org/info/rfc9954) — IETF, RFC 9954, July 2026. Accessed 2026-11-24.
- [Terminology for Post-Quantum Traditional Hybrid Schemes](https://www.rfc-editor.org/info/rfc9794) — IETF, RFC 9794, June 2025. Accessed 2026-11-24.
- [The Transport Layer Security Protocol Version 1.3](https://www.rfc-editor.org/info/rfc8446) — IETF, RFC 8446, 2018. Accessed 2026-11-24.
- [Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://doi.org/10.6028/NIST.FIPS.203) — NIST, FIPS 203, 13 August 2024. Accessed 2026-11-24.
- [Recommendation for Key-Derivation Methods in Key-Establishment Schemes](https://doi.org/10.6028/NIST.SP.800-56Cr2) — NIST, SP 800-56C Rev. 2, August 2020. Accessed 2026-11-24.
- [Multiple Key Exchanges in the Internet Key Exchange Protocol Version 2](https://www.rfc-editor.org/info/rfc9370) — IETF, RFC 9370, May 2023. Accessed 2026-11-24.
- [Hybrid Public Key Encryption](https://www.rfc-editor.org/info/rfc9180) — IETF, RFC 9180, February 2022. Accessed 2026-11-24.
- [Transition to Post-Quantum Cryptography Standards](https://doi.org/10.6028/NIST.IR.8547) — NIST, NIST IR 8547, final, 27 October 2026. Accessed 2026-11-24.
