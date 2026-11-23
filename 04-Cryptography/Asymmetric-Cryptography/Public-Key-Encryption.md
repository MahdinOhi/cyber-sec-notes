---
title: Public-Key Encryption
aliases:
  - Asymmetric Encryption
tags:
  - cryptography
  - asymmetric
  - encryption
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Public-Key Encryption

> [!info]+ Key idea
>
> Public-key encryption lets anyone encrypt a message to a recipient using a published key, while only the holder of the matching private key can decrypt. Secure schemes add randomness and integrity checks so that ciphertexts hide all information about the plaintext and resist tampering.

## Definition and syntax

A public-key encryption scheme is a collection of three algorithms.

- Key generation, $\text{KeyGen}(\lambda)$, takes a security parameter $\lambda$ and outputs a key pair $(K_{pub}, K_{priv})$. The public key is published and the private key is kept secret.
- Encryption, $c = \text{Enc}(K_{pub}, m)$, takes the public key and a plaintext message and produces a ciphertext. Encryption may be randomised, meaning it uses fresh randomness on every invocation.
- Decryption, $m = \text{Dec}(K_{priv}, c)$, takes the private key and a ciphertext and recovers the plaintext, or reports failure if the ciphertext is invalid.

Correctness requires that for every key pair and every valid message, decryption of an encryption of that message returns the original message:

$$
\text{Dec}(K_{priv}, \text{Enc}(K_{pub}, m)) = m.
$$

The security parameter $\lambda$ controls key size and therefore security. Larger $\lambda$ means larger keys and slower operations but greater resistance to attack. In RSA, $\lambda$ corresponds roughly to the modulus length in bits, such as 2048 or 3072.

Encryption is normally randomised. If encryption were deterministic, anyone could guess a message, encrypt the guess with the public key, and compare the result with an observed ciphertext. Randomness ensures that encrypting the same message twice produces different ciphertexts, so an observer learns nothing by such guessing.

## The confidentiality goal

The basic goal is confidentiality: an attacker who sees a ciphertext should not be able to determine the plaintext. Cryptographers state this more carefully using an experiment. In the indistinguishability game, an attacker chooses two messages $m_0$ and $m_1$, receives an encryption of one of them under a challenge public key, and must guess which was encrypted. A scheme is secure if every efficient attacker succeeds with probability only negligibly better than one half.

This definition is called semantic security in its older formulation. It captures a strong intuition: the ciphertext reveals no efficiently computable information about the plaintext beyond its length.

The attacker's capabilities are described by an attack model:

- Chosen-plaintext attack (CPA): the attacker can encrypt messages of their choice because the public key is available. All public-key schemes must be secure in this model.
- Chosen-ciphertext attack (CCA): the attacker can also submit chosen ciphertexts to a decryption process and observe the results. This models an attacker who can inject packets into a network and learn whether they were accepted.
- Adaptive chosen-ciphertext attack (CCA2): the attacker can query decryption even after seeing the challenge ciphertext, except for the challenge ciphertext itself. This is the strongest standard model. See [[Chosen-Ciphertext-Attacks]].

Modern public-key encryption aims to be indistinguishable under adaptive chosen-ciphertext attack, written IND-CCA2. RSA-OAEP is the standard RSA-based scheme with this property when implemented correctly.

> [!important]+ Why CCA security matters in practice
>
> Real systems leak information through error messages, timing, and protocol behaviour. A scheme proven secure only against passive attackers can fail badly when an adversary can send malformed ciphertexts and observe how the receiver reacts. The Bleichenbacher and ROBOT attacks are classic examples, covered in [[Bleichenbacher-Attack]] and [[ROBOT-Attack]].

## Why raw textbook RSA is not secure encryption

Textbook RSA computes $c = m^e \bmod n$ and $m = c^d \bmod n$. With mathematically correct keys this is a one-way trapdoor permutation, but it is not a secure encryption scheme for several independent reasons.

- It is deterministic. Encrypting the same message twice gives the same ciphertext, so equality of messages is visible.
- It is multiplicative. Since $(m_1 m_2)^e \equiv m_1^e m_2^e \pmod n$, an attacker can multiply two ciphertexts to produce a valid ciphertext of the product of the plaintexts. This enables chosen-ciphertext manipulation.
- Small messages are exposed. If $m^e < n$, then no modular reduction occurs and an attacker can compute an ordinary $e$-th root. This is why $e = 3$ is dangerous without padding. See [[RSA-Attacks]].
- It provides no integrity. A modified ciphertext may decrypt to a different valid-looking plaintext with no indication of tampering.

Secure RSA encryption therefore applies a padding or encoding scheme before exponentiation. RFC 8017 specifies RSAES-OAEP, which is required for new applications, and RSAES-PKCS1-v1_5, which is retained only for compatibility. The details are in [[RSA-Padding]] and [[RSA-OAEP]].

## The OAEP construction at a glance

Optimal Asymmetric Encryption Padding, or OAEP, transforms a message into a randomised encoded block before the RSA exponentiation. Using a hash function $H$ and a mask generation function $\text{MGF}$, the encoding builds a data block and then masks it with a random seed.

The encoded message has the structure

$$
EM = \texttt{0x00} \,\|\, \text{maskedSeed} \,\|\, \text{maskedDB},
$$

where the data block is

$$
DB = \text{lHash} \,\|\, PS \,\|\, \texttt{0x01} \,\|\, M.
$$

Here $\text{lHash}$ is the hash of an optional label, $PS$ is a string of zero octets, $M$ is the message, $\text{maskedSeed}$ is the random seed XORed with a mask derived from $DB$, and $\text{maskedDB}$ is $DB$ XORed with a mask derived from the seed. The leading zero octet guarantees that the encoded block is numerically smaller than the modulus. On decryption, the receiver reverses the masking, checks the structure and the label hash, and rejects any malformed block with a single generic error.

The randomness of the seed is what makes encryption probabilistic, and the structure checks are what give the scheme resistance to chosen-ciphertext attacks. RFC 8017 explains that the security reduction relates breaking RSAES-OAEP to inverting the RSA function in the random oracle model, with the important caveat that the reduction is not tight for concrete parameters. The full worked structure is in [[RSA-OAEP]].

## Hybrid encryption and the KEM/DEM pattern

Public-key encryption is slow and limited in message size. With RSA and OAEP using SHA-256, a 2048-bit modulus has $k = 256$ octets, and the maximum message length is $k - 2hLen - 2 = 256 - 64 - 2 = 190$ octets. Encrypting a large file directly is impossible in one block, and doing it in many blocks would be slow.

The standard solution is hybrid encryption. The sender generates a random symmetric key, encrypts the data with a fast symmetric cipher under that key, and encrypts only the symmetric key with the recipient's public key. The recipient decrypts the symmetric key with their private key and then decrypts the data.

```mermaid
flowchart TD
    subgraph Sender["Sender side"]
        M["Plaintext message"] --> SYM["Symmetric cipher such as AES-GCM"]
        RAND["Random session key"] --> SYM
        RAND --> PKE["Public-key encryption with recipient public key"]
        PUB["Recipient public key"] --> PKE
        SYM --> CT["Encrypted data"]
        PKE --> EK["Encrypted session key"]
    end
    CT --> WIRE["Network or storage"]
    EK --> WIRE
    WIRE --> DEC["Private-key decryption"]
    PRIV["Recipient private key"] --> DEC
    DEC --> SESS["Recovered session key"]
    SESS --> DSYM["Symmetric decryption"]
    CT --> DSYM
    DSYM --> OUT["Recovered message"]
```

This pattern is formalised as the KEM/DEM construction. A key encapsulation mechanism, or KEM, generates and encrypts a random secret. A data encapsulation mechanism, or DEM, uses that secret to encrypt the actual data, typically with authenticated encryption. See [[Key-Encapsulation]] and [[Authenticated-Encryption]].

Hybrid encryption is what TLS, PGP, and most secure storage systems actually use. The public-key part solves the problem of getting a secret to someone you have never met; the symmetric part handles bulk data with good performance and built-in authentication.

## A worked library example with RSA-OAEP

The following Python example encrypts a short message with RSA-OAEP using the `cryptography` library. It is a small demonstration of the API and the properties of randomised encryption.

```python
import os
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

oaep = padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA256()),
    algorithm=hashes.SHA256(),
    label=None,
)

message = b"short demonstration message"
ciphertext_1 = public_key.encrypt(message, oaep)
ciphertext_2 = public_key.encrypt(message, oaep)

print("ciphertexts differ:", ciphertext_1 != ciphertext_2)
print("ciphertext length:", len(ciphertext_1), "octets")

recovered = private_key.decrypt(ciphertext_1, oaep)
print("round trip:", recovered == message)
```

Objective: show that OAEP encryption is randomised and that the private key reverses it.

Dependencies: Python 3.11 or later and `pip install cryptography`. No other packages are needed.

Important parts: `public_exponent=65537` is the conventional RSA exponent; `key_size=2048` meets the current minimum but 3072 is preferable for longer protection. The `padding.OAEP` object binds a hash function and a mask generation function to the operation. The `mgf` parameter selects MGF1 with the same hash, the `algorithm` parameter selects the main hash, and `label` is normally left as `None`, which corresponds to the empty label in RFC 8017.

Expected output: the two ciphertexts differ because each encryption uses a fresh random seed, each ciphertext is 256 octets for a 2048-bit modulus, and the round trip returns the original bytes.

Common errors: using `None` as the padding argument is not accepted by this API for RSA encryption; passing a message longer than the OAEP limit raises a `ValueError`; using different hash or label parameters on decryption produces a generic decryption failure.

Security properties: OAEP gives indistinguishability under adaptive chosen-ciphertext attacks when implemented as specified and when all decryption failures are handled uniformly. Production limitations: this example encrypts only a short message, it does not authenticate the sender, and real protocols combine public-key encryption with signatures or MACs and move to symmetric authenticated encryption for bulk data.

## When to use public-key encryption

Public-key encryption is appropriate when the sender and recipient have no pre-shared secret and confidentiality is required. Typical cases include:

- Transporting a session key to a server whose public key is authenticated by a certificate.
- Encrypting email to a recipient whose public key is obtained from a key server or Web of Trust.
- Sealing small configuration secrets to a deployment key.
- Key encapsulation in hybrid schemes and in post-quantum key establishment.

It is not appropriate for bulk data encryption, for high-throughput links, or as a substitute for authentication. Signatures or MACs are needed to prove who sent a message, and symmetric AEAD is needed for efficient, authenticated data encryption.

## Security properties summary

| Property | Provided by public-key encryption | Notes |
|---|---|---|
| Confidentiality | Yes, against passive and active attackers if IND-CCA2 secure | Depends on padding and correct implementation |
| Integrity of ciphertext | Not by confidentiality alone | OAEP structure checks reject malformed blocks |
| Sender authentication | No | Requires a signature or MAC |
| Non-repudiation | No | Requires a digital signature |
| Forward secrecy | Not by static RSA encryption | Requires ephemeral key exchange such as ECDHE |

Static RSA key transport, where the same server key encrypts session keys for years, does not provide forward secrecy: if the private key is later stolen, all recorded sessions can be decrypted. TLS 1.3 removed static RSA key transport for this reason and uses ephemeral key exchange. See [[Forward-Secrecy-DH]] and [[TLS]].

## Summary

Public-key encryption is defined by key generation, encryption, and decryption algorithms, with security stated as indistinguishability under chosen-plaintext and chosen-ciphertext attacks. Raw RSA fails as an encryption scheme because it is deterministic, multiplicative, and unstructured; OAEP fixes these problems with randomness and checked encoding. Real systems use hybrid encryption so that public-key operations handle key delivery and symmetric authenticated encryption handles data. The next notes cover signatures, key exchange, and key encapsulation, followed by the infrastructure that makes public keys trustworthy.

## References

- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [New Directions in Cryptography](https://ieeexplore.ieee.org/document/1055638) — Whitfield Diffie and Martin Hellman, IEEE Transactions on Information Theory, 22(6), 1976. Accessed 2026-11-24.
- [OAEP Reconsidered](https://link.springer.com/content/pdf/10.1007/3-540-44647-8_20.pdf) — Victor Shoup, CRYPTO 2001, Springer, 2001. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Pair-Wise Key-Establishment Using Integer Factorization Cryptography](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — Elaine Barker et al., NIST, 2019. Accessed 2026-11-24.
- [Python cryptography documentation: Asymmetric padding](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/padding/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, 2018. Accessed 2026-11-24.
