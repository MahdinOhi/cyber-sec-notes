---
title: Key Agreement
aliases:
  - Key establishment
  - Shared secret agreement
tags:
  - cryptography
  - key-management
  - key-exchange
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Agreement

> [!info]+ Key idea
>
> Key agreement is the process by which two or more parties jointly create a shared secret, with every party contributing to the result. It differs from key transport, where one party generates a secret and sends it to the other, and it is the foundation of protocols such as Diffie-Hellman and its elliptic-curve variants.

## Introduction

Cryptography needs shared secrets. Symmetric encryption, message authentication codes, and many other primitives require two communicating parties to hold the same secret key. The central practical problem is how they obtain that key when they can only communicate over an insecure channel that an attacker can read.

There are two broad answers. In key transport, one party generates the key and securely sends it to the other, typically by encrypting it with the recipient's public key. In key agreement, both parties contribute to creating the key through an interactive protocol, and neither can control the result alone. [[Diffie-Hellman-Key-Exchange]] is the classic key-agreement protocol; RSA key transport was the classic key-transport mechanism.

This note explains the goals and properties of key agreement, the different constructions, the role of authentication, the derivation of usable keys from a raw shared secret, and group key agreement. It ties together the more specific notes in this module, including [[Finite-Field-Diffie-Hellman]], [[Ephemeral-Diffie-Hellman]], [[Elliptic-Curve-Diffie-Hellman]], and [[Key-Encapsulation]].

## Key agreement versus key transport

The distinction matters because the two approaches have different security properties.

In key transport, Alice generates a random secret $K$ and encrypts it under Bob's public key: $C = \text{Enc}_{pk_B}(K)$. Bob decrypts with his private key. Only Alice chose $K$, so Bob's only contribution was his key pair. If Alice's random generator is weak, the key is weak. If an attacker records $C$ and later steals Bob's private key, they recover $K$, so key transport by itself gives no forward secrecy. RSA key transport in TLS 1.2 worked this way and was removed in TLS 1.3.

In key agreement, both parties send public values derived from their own random secrets, and both compute the shared secret locally. The secret is never transmitted, so there is nothing to decrypt later. Because it depends on fresh random input from both sides, key agreement supports forward secrecy when the inputs are ephemeral. This is the approach of DH, ECDH, and X25519.

The following table summarizes the contrast.

| Property | Key transport | Key agreement |
|---|---|---|
| Who chooses the secret | One party | Both parties contribute |
| Is the secret transmitted | Yes, encrypted | No |
| Forward secrecy | No (unless combined with DH) | Yes with ephemeral inputs |
| Interaction | One message can suffice | Typically two or more messages |
| Example | RSA key encapsulation in TLS 1.2 | DH, ECDH, X25519 |

Modern key-encapsulation mechanisms (KEMs), described in [[Key-Encapsulation]], blur the line slightly: they are a public-key primitive that encapsulates a random secret, but when combined with ephemeral keys they can provide similar security properties. NIST's post-quantum ML-KEM (FIPS 203) is a KEM.

## Desired properties

A well-designed key-agreement protocol aims for several properties.

Contributory behaviour: each party's random input affects the resulting key. Neither party can force the key to a value of their choosing. This prevents one side from using a weak or fixed secret.

Key confirmation: at the end, each party is convinced that the other actually computed the same key. In practice this is achieved by exchanging a MAC over the handshake transcript, as the Finished messages do in TLS 1.3.

Authentication: each party knows the identity of the other. Without authentication, key agreement is vulnerable to a man-in-the-middle attack, described in [[Man-in-the-Middle-DH]]. Authentication is normally provided by digital signatures over the public values, by a pre-shared key, or by certificates. See [[Authenticated-Key-Exchange]].

Forward secrecy: compromise of long-term keys does not reveal past session keys. Achieved by ephemeral exponents, as covered in [[Forward-Secrecy-DH]].

Known-key security: compromise of one session key does not compromise other sessions. This follows when each session uses fresh randomness.

Key-compromise impersonation resistance: if Alice's long-term key is compromised, the attacker cannot impersonate other parties to Alice. Some AKE protocols have this property and some do not.

Perfect forward secrecy is the stronger version of forward secrecy where even compromise of all long-term keys and all session states does not reveal past sessions, except for the currently active one.

## The raw secret is not the final key

A key-agreement protocol produces a raw shared value $Z$. For DH, $Z = g^{ab} \bmod p$; for ECDH, $Z$ is the $x$-coordinate of $d_A d_B G$. This raw value is not suitable to use directly as a symmetric key.

First, $Z$ may not be uniformly distributed over the key space. Second, it may be longer or shorter than the key size the symmetric algorithm expects. Third, it contains no binding to the identities or the protocol transcript, so an attacker could potentially replay values.

The solution is a key derivation function (KDF). A KDF takes the shared secret and additional context and produces one or more clean keys:

$$K_{\text{session}} = \text{KDF}(Z, \text{transcript}, \text{labels}).$$

Here:

- $Z$ is the raw shared secret from the agreement.
- `transcript` is the concatenation of all messages exchanged, which binds the key to this specific run.
- `labels` are fixed strings that separate different keys derived from the same secret (for example, a client-to-server key and a server-to-client key).

HKDF (HMAC-based Extract-and-Expand Key Derivation Function) is the standard choice, specified in RFC 5869 and covered in `04-Cryptography/Hashing-and-MAC/HKDF.md`. TLS 1.3 uses HKDF extensively to derive traffic keys from the ECDHE secret.

## A generic key-agreement flow

The diagram below shows the abstract structure shared by most two-party key-agreement protocols. The exact cryptography inside each box varies: finite-field DH, ECDH, or a post-quantum KEM.

```mermaid
flowchart TD
    A["Alice generates random secret a"] --> B["Alice computes public value A"]
    B --> C["Alice sends A to Bob"]
    D["Bob generates random secret b"] --> E["Bob computes public value B"]
    E --> F["Bob sends B to Alice"]
    C --> G["Alice computes Z from a and B"]
    F --> H["Bob computes Z from b and A"]
    G --> I["Both derive K = KDF of Z and transcript"]
    H --> I
    I --> J["Exchange authentication tags"]
    J --> K["Use K for symmetric encryption"]
```

The critical observation is that $Z$ is computed locally from one's own secret and the peer's public value. It is never sent. The final authentication step is what turns an unauthenticated exchange into a usable one.

## Group key agreement

Extending key agreement beyond two participants is harder. The naive approach of running pairwise DH between every pair of $N$ participants requires $O(N^2)$ exchanges and produces many different pairwise keys, which is awkward for group encryption.

Group key-agreement protocols aim to let $N$ parties derive one shared secret. The Diffie-Hellman idea generalizes: each party $i$ contributes a secret $r_i$, and the group computes a secret proportional to the product of all exponents. The GDH.2 and Burmester-Desmedt protocols are well-known constructions. Tree-based approaches such as the Tree Group Diffie-Hellman protocol scale better for large groups.

In practice, many systems use a simpler model: a group controller generates a group key and distributes it encrypted to each member. This is key transport rather than true group agreement and requires trusting the controller. Messaging systems like Signal use a different approach, combining pairwise ECDH with a ratchet to provide group messaging with forward secrecy; see `05-Cryptographic-Protocols/Secure-Group-Communication.md`.

## Authentication methods

Unauthenticated key agreement is vulnerable to an active attacker. The main ways to add authentication are:

- Digital signatures. Each party signs their ephemeral public value (and the transcript) with a long-term private key. The signature is verified against a certificate or known public key. TLS 1.3 and SSH use this method.
- Pre-shared keys. If both parties already share a secret, they can MAC the exchange. This is faster and is used in some IoT and Wi-Fi settings.
- Public-key encryption or KEM. A party can encrypt a contribution to the secret under the peer's public key, implicitly authenticating the peer.
- Certificate-based authentication. A public-key infrastructure binds identities to public keys; see [[Public-Key-Infrastructure]].

The choice determines the AKE construction, as discussed in [[Authenticated-Key-Exchange]].

## Worked perspective on a small exchange

To see the contributions of both parties, revisit the small finite-field group from [[Diffie-Hellman-Key-Exchange]] with $p = 23$, $g = 5$, $a = 6$, $b = 15$:

- Alice's public value: $A = 5^6 \bmod 23 = 8$.
- Bob's public value: $B = 5^{15} \bmod 23 = 19$.
- Shared raw secret: $Z = 19^6 \bmod 23 = 8^{15} \bmod 23 = 2$.

Neither Alice nor Bob transmitted 2. It exists only after each combines their own secret with the other's public value. An attacker who recorded 8 and 19 sees the same values as a passive observer but cannot form 2 without solving a discrete log. If later Alice picks a fresh $a' = 9$, the raw secret changes, illustrating the contribution of fresh randomness.

With $p = 23$ this is of course breakable by brute force. It illustrates the structure, not the security.

## Key agreement in standards

Several standards define key-agreement schemes. NIST SP 800-56A Rev. 3 specifies finite-field and elliptic-curve DH schemes, including requirements for key validation and pairing checks. ANSI X9.63 and SEC 1 define elliptic-curve key agreement. RFC 7748 defines X25519. RFC 8446 specifies how TLS 1.3 performs ephemeral key agreement with key shares. These standards should be consulted when implementing a real protocol.

## HKDF and transcript binding in detail

The raw shared secret $Z$ from a key agreement must be turned into one or more symmetric keys. HKDF, specified in RFC 5869, is the standard tool. It operates in two steps.

The extract step takes the input secret $Z$ and a salt and produces a pseudorandom key of fixed length:

$$\text{PRK} = \text{HMAC}(\text{salt}, Z).$$

Variables: $Z$ is the raw shared secret, `salt` is a public random value or a fixed protocol string, HMAC is a keyed hash (see `04-Cryptography/Hashing-and-MAC/HMAC.md`), and PRK is the pseudorandom key.

The expand step generates as many output keys as needed:

$$K_i = \text{HMAC}(\text{PRK}, K_{i-1} \parallel \text{info} \parallel i),$$

where `info` is context data and $i$ is a counter. The outputs $K_i$ are concatenated and truncated to the required length.

Binding the `info` field to the handshake transcript is critical. The transcript is the concatenation of all messages exchanged up to that point, usually hashed. Because the derived keys depend on the transcript, an attacker who modifies any message changes the keys and causes the MAC verification at the end of the handshake to fail. This is how protocols detect tampering that would otherwise go unnoticed.

TLS 1.3 uses HKDF with labels such as "tls13 c hs traffic" and "tls13 ap traffic" to derive separate keys for handshake and application data in each direction. The labels provide domain separation, so a key meant for one purpose cannot be used as another.

## Group key agreement protocols

Extending two-party agreement to a group is nontrivial. A naive approach of running pairwise DH for every pair of $N$ participants requires $N(N-1)/2$ exchanges and produces that many distinct keys. For group messaging this does not scale.

The Diffie-Hellman idea can be generalized. In the GDH.2 protocol, participants are arranged in a chain. Each participant raises all received values to their own secret exponent before passing them on, and in a second round the accumulated values are broadcast. At the end, every participant can compute $g^{r_1 r_2 \dots r_N}$ using their own secret and the values received from neighbours.

The Burmester-Desmedt protocol is more efficient: after each participant broadcasts a value $g^{r_i}$, a second round of broadcasts lets everyone compute the same group key with a constant number of exponentiations per participant. It requires authenticated channels but not a trusted server.

Tree-based constructions, such as Tree Group Diffie-Hellman, arrange participants in a binary tree. Each internal node holds a key derived from its children, and the root key is the group key. Adding or removing a member requires updating only the path from that member to the root, which is logarithmic in the group size.

In practice, most messaging systems use a hybrid approach. A group controller or the initiator generates a group key and distributes it to members encrypted under pairwise channels. Signal's group messaging extends the Double Ratchet to groups by maintaining pairwise ratchets and deriving a message key that mixes a sender ratchet key with a chain key derived from previous messages. See `05-Cryptographic-Protocols/Secure-Group-Communication.md`.

## Key agreement and key lifecycle

Key agreement is one stage in the full lifecycle of a session key. Before agreement, the parties need trusted public keys or a pre-shared secret. After agreement, they derive keys, use them for a bounded amount of data, and then discard them.

The lifetime of a session key should be limited. Long-lived keys accumulate more ciphertext under the same key, which gives cryptanalysts more data, and they increase the impact of a key leak. Protocols therefore define rekeying thresholds based on the number of messages or bytes encrypted. TLS 1.3 requires rekeying before too much data is sent under one traffic key.

Key agreement also interacts with identity management. In a PKI-based system, the public key used for authentication is bound to an identity by a certificate. If that binding is weak or the certificate validation is incorrect, the key agreement may establish a secure channel to an attacker. This is why key agreement cannot be studied in isolation from authentication; see [[Authenticated-Key-Exchange]] and [[Public-Key-Infrastructure]].

## Key agreement and key transport in hybrid systems

Modern protocols often combine key agreement with key encapsulation. A hybrid exchange might run an ephemeral ECDH and a post-quantum KEM in parallel, then derive the session key from both secrets. The construction is secure as long as at least one component remains unbroken, which makes it a hedge against advances in cryptanalysis or the arrival of quantum computers.

In such a design, key agreement contributes freshness and forward secrecy, while the KEM contributes post-quantum resistance. The KEM's encapsulation is a form of key transport: one party generates a secret and encapsulates it to the other's public key. Combining it with DH restores the contributory property, because the DH secret also depends on both parties' random input.

The key derivation must combine the two secrets correctly. A common pattern is to concatenate them and pass the result through HKDF with the transcript. Simply choosing one secret or the other would discard the protection of the other component. See [[Hybrid-Post-Quantum-Key-Exchange]].

## Authentication and key agreement are inseparable

A key agreement protocol without authentication creates a key, but it does not create a secure channel. The distinction is purely about identity. The attacker in [[Man-in-the-Middle-DH]] runs two valid agreements and learns both keys; the mathematics is never violated.

Authentication can be viewed as adding a statement of the form "the value I sent is bound to identity X and to this conversation." A signature provides this binding through a long-term private key and a certificate. A MAC provides it through a pre-shared secret. A KEM provides it implicitly when the encapsulation is made to a known public key.

The binding must cover the entire transcript. If a signature covers only one's own public value, an attacker may replay it in a different session with different parameters. If it covers the full set of messages, including nonces and the peer's value, replay and substitution both fail. This is the principle behind the Finished messages in TLS 1.3 and the signature in CertificateVerify.

## Security properties revisited

A useful way to remember the properties of key agreement is to group them by the question they answer.

Who is involved: mutual authentication, key confirmation, and key-compromise impersonation resistance.

When the key is valid: freshness, replay protection, and known-key security.

What happens after compromise: forward secrecy and post-compromise security.

How the key is used: key separation through labels, transcript binding, and bounded lifetime.

A protocol that claims to provide key agreement should be evaluated against each question. Many real failures come from assuming a property that the protocol does not actually have, such as assuming forward secrecy from a PSK-only handshake or assuming authentication from an unauthenticated key share.

## References

- [NIST SP 800-56A Rev. 3: Recommendation for Pair-Wise Key-Establishment Schemes Using Discrete Logarithm Cryptography](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-56Ar3.pdf) — NIST, April 2018. Accessed 2026-11-24.
- [RFC 5869: HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — IETF, May 2010. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — IETF, August 2018. Accessed 2026-11-24.
- [RFC 7748: Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — IETF, January 2016. Accessed 2026-11-24.
- [NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf) — NIST, May 2020. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 12: Key Establishment Protocols](https://cacr.uwaterloo.ca/hac/about/chap12.pdf) — Alfred Menezes, Paul van Oorschot, Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
