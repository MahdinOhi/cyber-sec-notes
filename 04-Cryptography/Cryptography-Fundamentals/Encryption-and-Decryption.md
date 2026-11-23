---
title: Encryption and Decryption
aliases:
  - Encryption
  - Decryption
tags:
  - cryptography
  - fundamentals
  - operations
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Encryption and Decryption

> [!info]+ Key idea
>
> Encryption is the keyed transformation of readable data into an unreadable form; decryption is the keyed inverse that recovers the original data. In modern systems these operations are defined by public algorithms, parameterised by secret keys, and embedded in modes that also protect integrity.

## The two operations

Encryption and decryption are the core operations of cryptography. They are functions, which means that for a given key and input the result is determined, even when the function uses randomness internally.

Let $E$ be the encryption algorithm, $D$ the decryption algorithm, $k$ the key, $m$ the plaintext, and $c$ the ciphertext. The forward operation is

$$c = E(k, m)$$

and the inverse operation is

$$m = D(k, c)$$

The correctness condition is

$$D(k, E(k, m)) = m$$

for every valid key and message. Here $k \in \mathcal{K}$ is drawn from the key space, $m \in \mathcal{M}$ from the message space, and $c \in \mathcal{C}$ from the ciphertext space. The algorithm $E$ may be randomised, in which case $E(k, m)$ is better written as $E(k, m; r)$ where $r$ is a random value such as an initialisation vector; see [[Randomness-and-Entropy]].

A careful distinction: the encryption algorithm is public, the key is secret, and the ciphertext is assumed to be observable by the attacker. This is the modern default and is explained in [[Kerckhoffs-Principle]]. The opposite design, hiding the algorithm, is [[Security-Through-Obscurity]].

## The complete communication flow

The diagram below shows the full path from sender to receiver, including the attacker. It is the central picture of symmetric encryption and will be reused conceptually throughout the series.

```mermaid
flowchart LR
    subgraph Sender["Sender side"]
        M["Plaintext message m"] --> EAlgo["Encryption algorithm E"]
        K["Secret key k"] --> EAlgo
        R["Random nonce r"] --> EAlgo
        EAlgo --> C["Ciphertext c"]
    end

    subgraph Channel["Public channel"]
        C --> X["Transmission and storage"]
    end

    subgraph Receiver["Receiver side"]
        C2["Received ciphertext c"] --> DAlgo["Decryption algorithm D"]
        K2["Same secret key k"] --> DAlgo
        N["Nonce r from packet"] --> DAlgo
        DAlgo --> M2["Recovered plaintext m"]
    end

    X --> C2
    X -.->|"observes and records"| Eve["Attacker"]
    Eve -.->|"attempts key recovery or manipulation"| Attack["Cryptanalysis"]
```

The diagram contains three regions. On the sender side, the encryption algorithm takes three inputs: the plaintext, the secret key, and a random nonce. The nonce is not secret but must be unique per message under a given key; see [[Nonces]]. On the receiver side, the decryption algorithm needs the same key and the nonce, which is normally transmitted alongside the ciphertext. The public channel is where the attacker operates. The attacker can observe and record everything, and in an active model can modify or inject data; see [[Passive-and-Active-Attacks]].

Notice that the key is never transmitted through the public channel. Encryption therefore assumes that a secure channel or key-agreement mechanism already exists. In practice this is solved by public-key exchange in protocols such as TLS; see [[Diffie-Hellman-Key-Exchange]] and [[TLS-1.3]].

## Symmetric and asymmetric variants

The picture above is symmetric: the same key is used in both directions. This is efficient and is used for bulk data. AES encryption and decryption are inverse operations using the same key, with round keys derived by the key schedule; see [[AES-Key-Expansion]].

Asymmetric encryption uses two different keys. A public key $pk$ encrypts and a private key $sk$ decrypts:

$$c = E(pk, m)$$

$$m = D(sk, c)$$

Here $pk$ is the public key that can be shared with anyone and $sk$ is the private key that must remain secret. The keys are mathematically related, but computing $sk$ from $pk$ is assumed to be infeasible. RSA is the standard example; see [[Public-and-Private-Keys]] and [[Public-Key-Encryption]].

Because asymmetric operations are slow, real systems use a hybrid approach: the data is encrypted with a fast symmetric algorithm under a fresh random key, and that key is encrypted with the recipient's public key or wrapped through a key-encapsulation mechanism. See [[Key-Encapsulation]].

The following table compares the two modes.

| Aspect | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared secret | Public and private pair |
| Speed | Fast, suitable for bulk data | Slow, suitable for small values |
| Key distribution | Requires a secure channel or prior agreement | Public key can be distributed openly |
| Typical use | Data encryption, AEAD | Key exchange, signatures, key wrapping |
| Examples | AES-GCM, ChaCha20-Poly1305 | RSA-OAEP, ML-KEM |

## Block ciphers, stream ciphers, and modes

A block cipher encrypts fixed-size blocks, such as the 128-bit blocks of AES. It is a keyed permutation: for each key it maps every possible plaintext block to exactly one ciphertext block, and the mapping is one-to-one. Encrypting a longer message requires a mode of operation; see [[Block-Ciphers]] and [[Advanced-Encryption-Standard]].

A stream cipher generates a pseudo-random keystream and combines it with the plaintext, usually by exclusive-or. Encryption and decryption are then the same operation at the bit level:

$$c_i = m_i \oplus s_i$$

$$m_i = c_i \oplus s_i$$

Here $m_i$ is the $i$-th plaintext bit or byte, $c_i$ the corresponding ciphertext unit, $s_i$ the keystream unit generated from the key and nonce, and $\oplus$ the exclusive-or operation. Exclusive-or is its own inverse, which is why the same function works in both directions. See [[Stream-Ciphers]] and [[ChaCha20]].

The critical rule for stream ciphers and counter-based modes is that a keystream must never be reused. If the same key and nonce produce the same keystream for two messages $m$ and $m'$, then

$$c \oplus c' = (m \oplus s) \oplus (m' \oplus s) = m \oplus m'$$

The keystream $s$ cancels out, and an attacker who knows one plaintext can recover the other. This is not a theoretical concern; it has caused real breaches. See [[Nonce-Reuse-Symmetric]] and [[Counter-Management]].

Modes such as Cipher Block Chaining and Counter change how the block cipher is applied to multiple blocks and how errors propagate; see [[CBC]], [[CTR]], and [[Initialization-Vectors]]. Modern practice strongly prefers authenticated encryption, which combines confidentiality with integrity; see [[Authenticated-Encryption]] and [[AEAD]].

## A worked example with AES-GCM

The following example encrypts and decrypts a message with AES-256-GCM using a maintained library. The objective is to show a correct, authenticated encryption and decryption round trip, including the two outputs that must travel with the ciphertext: the nonce and the authentication tag.

```python
# Production-style pattern using a maintained library.
# Objective: show authenticated encryption and decryption with AES-GCM.
# Dependencies: Python 3.11+, cryptography (pip install cryptography)
# Note: the key here is generated in-process for demonstration only;
# real keys must come from a managed key store.

import os
from cryptography.hazmat.primitives.ciphers.aead import AESGCM


def encrypt(key: bytes, plaintext: bytes, associated_data: bytes) -> tuple[bytes, bytes, bytes]:
    aes = AESGCM(key)
    nonce = os.urandom(12)  # 96-bit nonce recommended for GCM
    ciphertext_with_tag = aes.encrypt(nonce, plaintext, associated_data)
    # GCM appends a 16-byte authentication tag to the ciphertext.
    ciphertext = ciphertext_with_tag[:-16]
    tag = ciphertext_with_tag[-16:]
    return nonce, ciphertext, tag


def decrypt(key: bytes, nonce: bytes, ciphertext: bytes,
            tag: bytes, associated_data: bytes) -> bytes:
    aes = AESGCM(key)
    return aes.decrypt(nonce, ciphertext + tag, associated_data)


if __name__ == "__main__":
    key = AESGCM.generate_key(bit_length=256)
    message = b"Authorized lab message"
    context = b"packet-header-v1"  # authenticated but not encrypted

    n, c, t = encrypt(key, message, context)
    print("nonce bytes:", len(n), "tag bytes:", len(t))
    print("recovered:", decrypt(key, n, c, t, context))

    tampered = bytes([c[0] ^ 1]) + c[1:]
    try:
        decrypt(key, n, tampered, t, context)
    except Exception as exc:
        print("tamper detected:", type(exc).__name__)
```

Installation: create a virtual environment and run `pip install cryptography`. The `AESGCM` class performs authenticated encryption with a 96-bit nonce and a 128-bit tag. `associated_data` is authenticated but not encrypted, which is useful for packet headers. `os.urandom` draws from the operating system's cryptographically secure source; see [[Secure-Random-Number-Generation]].

Expected output: the nonce is 12 bytes, the tag is 16 bytes, the recovered message matches the original, and modifying one ciphertext byte raises an `InvalidTag` exception whose class name is printed. This is a described expectation; the code was not executed in this writing environment. Common errors include reusing a nonce with the same key, which destroys GCM's security, and forgetting to authenticate associated data.

Production limitations: the key in the snippet is ephemeral, real systems need key storage and rotation; the exception is caught broadly here for illustration and should be a specific `InvalidTag` in production; and the nonce must be unique, not merely random, for large message counts. See [[GCM]] for the internal mechanism.

## Key properties of a good encryption scheme

A scheme is judged against several properties, and confusion between them causes many design errors.

Correctness means honest decryption recovers the plaintext.

Confidentiality means an attacker without the key learns negligible information; see [[Confidentiality]] and [[Information-Theoretic-Security]].

Integrity means unauthorised modification is detected. This is not provided by encryption alone; see [[Integrity]].

Authentication means the source of the data can be verified; see [[Authentication]].

Non-malleability means an attacker cannot transform a ciphertext into another ciphertext whose plaintext is meaningfully related to the original. Chosen-ciphertext security implies this; see [[Chosen-Ciphertext-Attacks]].

Randomisation or unique-nonce use means encrypting the same message twice does not produce identical ciphertexts; see [[Plaintext-and-Ciphertext]].

Key-dependent behaviour means changing the key changes the output completely. A weakness here enables related-key attacks; see [[Related-Key-Attacks]].

> [!warning]+ Encryption alone is rarely enough
>
> A system that encrypts but does not authenticate can be manipulated. A system that authenticates but does not encrypt exposes content. Most real applications need both, which is why AEAD is the default recommendation in modern protocols.

## Where decryption can fail

Decryption is a verification point. It can fail for several reasons, and each has design implications.

Wrong key produces garbage output or an authentication failure. In authenticated modes the failure is detected immediately.

Tampered ciphertext fails authentication in AEAD, but in unauthenticated modes may produce plausible-looking plaintext. This difference is why unauthenticated modes are dangerous.

Truncated ciphertext may be accepted by some implementations if length is not checked. Always verify expected lengths.

Nonce mismatch produces garbage in stream modes and may be undetectable without authentication.

Padding errors in older schemes can leak information through error messages, enabling padding-oracle attacks; see [[Padding-Oracle-Vulnerabilities]]. The safe behaviour is to return a single generic error and to avoid revealing whether padding or MAC verification failed.

Replay occurs when an old valid ciphertext is resubmitted. Encryption does not prevent this; protocols need sequence numbers or nonces checked at the application layer; see [[Replay-Protection]].

## The relationship to cryptanalysis

Cryptanalysis can target the encryption function, the decryption function, or their combination. A chosen-plaintext attack queries $E$ and tries to learn the key or distinguish the cipher; see [[Chosen-Plaintext-Attacks]]. A chosen-ciphertext attack queries $D$, which is often possible in protocols that reveal decryption failures; see [[Chosen-Ciphertext-Attacks]]. A ciphertext-only attack is the weakest model and requires the least access; see [[Ciphertext-Only-Attacks]].

The existence of a decryption interface is what makes active attacks possible. Designers therefore limit what an attacker can learn from decryption errors, and they bind ciphertexts to context so that a value from one session cannot be used in another.

## Layering and key hierarchies

Real systems do not encrypt everything with one key. They use layers, and each layer has a different lifetime and purpose. Understanding the layers prevents a common mistake: assuming that because the inner algorithm is strong, the outer system is safe.

At the top of a typical hierarchy sits a master key or root key, often stored in hardware and changed rarely. It protects other keys rather than user data. Below it are key-encryption keys, which wrap data-encryption keys. At the bottom are the data-encryption keys that actually protect records or sessions. This arrangement limits exposure: compromising a single session key does not reveal the master key, and rotating the master key does not require re-encrypting all data immediately if the wrapped keys are handled carefully. See [[Key-Encapsulation]] and [[Session-Keys]].

Protocols add another layer. TLS, for example, derives separate keys for each direction of traffic and for handshake messages, using a derivation function whose inputs include a transcript hash. This binds the keys to the exact negotiation, so an attacker who modifies the handshake causes the handshake to fail rather than silently producing different keys. See [[HKDF-in-TLS]] and [[Finished-Messages]].

Storage systems use similar separation. A file-encryption system may generate a random key per file, encrypt that key under a key derived from the user password, and store the wrapped key with the file. Changing the password then requires re-wrapping only the file keys, not re-encrypting every file. The derivation from a password must be deliberately slow; see [[Password-Hashing]] and [[Argon2]].

Each layer also introduces a place where errors can occur. A wrapped key with no integrity protection can be replaced by an attacker who cannot read it but can cause denial of service or key substitution. A session key reused across protocols enables cross-protocol attacks. A master key stored in source code defeats the entire structure. See [[Insecure-Key-Storage]] and [[Cross-Protocol-Attacks]].

> [!tip]+ Follow the key
>
> When reading a protocol specification, trace each key from generation to use and destruction. Ask which key encrypts which data, which key authenticates which context, and what happens if each key is compromised. This exercise reveals more design problems than inspecting the block cipher.

## Encryption in hardware and constrained devices

Encryption is not always executed on a general-purpose processor. Smart cards, secure elements, hardware security modules and embedded controllers perform cryptographic operations under constraints that change the engineering trade-offs.

Hardware security modules keep keys inside a tamper-resistant boundary and expose an interface for operations rather than raw key material. This reduces the risk of key extraction but introduces interface risks: if the module allows decryption of arbitrary ciphertexts, an attacker with access to that interface may use it as an oracle. See [[Side-Channel-Attacks]] and [[Fault-Injection]].

Constrained devices such as sensors and RFID tags have limited power, memory and processing. They may use lightweight block ciphers or elliptic curves with small parameters, but the same security rules apply: unique nonces, authenticated encryption, and secure randomness. A device that generates keys from a fixed factory seed is insecure regardless of its algorithm. See [[Randomness-and-Entropy]] and [[Cryptographic-Protocols-in-IoT]].

Side-channel resistance is often more important on embedded devices because an attacker may have physical access. Power analysis and electromagnetic analysis can recover keys from a device that implements a mathematically perfect algorithm. Countermeasures include constant-time code, masking, and noise generation, and they must be validated with laboratory measurements rather than assumed. See [[Power-Analysis]] and [[Electromagnetic-Analysis]].

## Summary

Encryption and decryption are keyed inverse transformations. They apply symmetrically with one shared key or asymmetrically with a public-private pair, and real systems use a hybrid combination. Block ciphers require modes, stream ciphers require unique nonces, and both should be wrapped in authenticated encryption. Decryption is also a trust boundary where tampering, wrong keys, truncation, and replay must be handled explicitly.

The next notes, [[Keys-and-Keyspaces]] and [[Cryptographic-Algorithms]], examine the secret that parameterises these operations and the formal object that a cipher really is.

## References

- [FIPS 197: Advanced Encryption Standard](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf) — National Institute of Standards and Technology, 2001. Accessed 2026-11-24.
- [NIST SP 800-38D: Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf) — National Institute of Standards and Technology, 2007. Accessed 2026-11-24.
- [RFC 5116: An Interface and Algorithms for Authenticated Encryption](https://www.rfc-editor.org/rfc/rfc5116) — Internet Engineering Task Force, 2008. Accessed 2026-11-24.
- [RFC 7539: ChaCha20 and Poly1305 for IETF Protocols](https://www.rfc-editor.org/rfc/rfc7539) — Internet Engineering Task Force, 2015. Accessed 2026-11-24.
- [RFC 4949: Internet Security Glossary, Version 2](https://www.rfc-editor.org/rfc/rfc4949) — Internet Engineering Task Force, 2007. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 1](https://cacr.uwaterloo.ca/hac/about/chap1.pdf) — Menezes, van Oorschot and Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Python cryptography documentation: AESGCM](https://cryptography.io/en/latest/hazmat/primitives/aead/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
