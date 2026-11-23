---
title: Key Encapsulation
aliases:
  - KEM
  - Key Encapsulation Mechanism
tags:
  - cryptography
  - asymmetric
  - key-exchange
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# Key Encapsulation

> [!info]+ Key idea
>
> A key encapsulation mechanism, or KEM, uses a public key to encapsulate a freshly generated random secret so that only the private-key holder can recover it. KEMs are the modern way to deliver symmetric keys and are the standard interface for post-quantum key establishment.

## Definition and syntax

A key encapsulation mechanism consists of three algorithms.

- Key generation, $(K_{pub}, K_{priv}) = \text{KeyGen}(\lambda)$, produces a key pair.
- Encapsulation, $(c, k) = \text{Encap}(K_{pub})$, generates a random secret $k$ and a ciphertext $c$ that encapsulates it under the public key. Encapsulation takes no message from the caller; the secret is chosen internally at random.
- Decapsulation, $k = \text{Decap}(K_{priv}, c)$, recovers the secret from the ciphertext, or reports failure if the ciphertext is invalid.

Correctness requires that decapsulation of a ciphertext produced by encapsulation returns the same secret:

$$
\Pr[\text{Decap}(K_{priv}, c) = k] = 1
$$

for $(c, k)$ produced by $\text{Encap}(K_{pub})$.

The security goal is indistinguishability under adaptive chosen-ciphertext attack, written IND-CCA2. An attacker receives a ciphertext and a value that is either the encapsulated secret or a random value of the same length, and must tell which. A secure KEM makes this infeasible even when the attacker can submit other ciphertexts for decapsulation.

## How a KEM differs from public-key encryption

Public-key encryption and key encapsulation are closely related but not identical. Encryption takes a message chosen by the sender and produces a ciphertext. Encapsulation chooses its own random secret and outputs both the secret and the ciphertext. This difference has important consequences.

- The KEM secret is always fresh and uniformly random, so it is suitable as input to a key derivation function. A caller cannot accidentally encapsulate a predictable message.
- KEM decapsulation can fail cleanly and reports validation of the ciphertext. The interface makes chosen-ciphertext security a first-class requirement.
- A KEM hides all message-dependent structure. There is no padding of arbitrary user data to reason about.
- KEMs compose cleanly with symmetric authenticated encryption in the KEM/DEM construction, giving hybrid encryption with good security proofs.

Any secure public-key encryption scheme can be turned into a KEM by encrypting a random value, but not every encryption interface makes the right guarantees easy to use. The KEM abstraction was formalised partly to support stronger and simpler security proofs for hybrid schemes.

> [!important]+ KEMs in modern standards
>
> NIST's post-quantum key establishment standard FIPS 203 defines ML-KEM, a module-lattice-based KEM. TLS 1.3 post-quantum deployments use hybrid key exchange that combines a classical ECDH share with an ML-KEM encapsulation, so security holds if either component remains secure. See [[ML-KEM]] and [[Hybrid-Post-Quantum-Key-Exchange]].

## The RSA-KEM construction

RSA-KEM is the simplest illustration of the pattern. It requires a modulus $n$ of $k$ octets and a hash or key derivation function $H$.

Encapsulation:

1. Choose a uniformly random integer $r$ in the range $0 < r < n$, with enough entropy that guessing is infeasible. In practice $r$ is generated as a full-length random octet string and converted to an integer.
2. Compute the ciphertext $c = r^e \bmod n$ using the recipient's RSA public key.
3. Derive the shared secret $k = H(r)$, usually with a KDF that also includes context such as algorithm identifiers and party identities.
4. Output $(c, k)$.

Decapsulation:

1. Reject $c$ if it is out of range or malformed.
2. Recover $r = c^d \bmod n$ using the private key.
3. Re-encapsulate by computing $c' = r^e \bmod n$ and reject unless $c' = c$. This check, called implicit rejection or re-encryption, prevents certain chosen-ciphertext attacks.
4. Derive $k = H(r)$ with the same context and output it.

The crucial difference from RSA-OAEP is that no padding is applied to $r$ before exponentiation. Randomness comes from $r$ itself, which is a full-domain element. The scheme is defined in ISO/IEC 18033-2 and is discussed in RFC 8017 as a paradigm with tight security proofs when combined with a suitable KDF. See [[RSA-OAEP]] for the contrasting encryption scheme and [[RSA-Security]] for the underlying assumptions.

> [!warning]+ Never implement raw RSA-KEM casually
>
> RSA-KEM uses the raw RSA primitive on a full-length random value. Implementing this with a library that applies automatic padding, or mishandling the range of $r$, silently breaks the construction. Prefer a standard, reviewed KEM implementation such as ML-KEM or a protocol that specifies RSA-KEM exactly.

## KEM/DEM hybrid encryption

A KEM on its own delivers only a short secret. To encrypt data, the secret is fed into a data encapsulation mechanism, typically an AEAD cipher such as AES-GCM or ChaCha20-Poly1305. The combination is called hybrid encryption.

```mermaid
flowchart TD
    subgraph Initiator["Initiator"]
        KG["KEM key generation"] --> PUB["Recipient public key"]
        ENC["Encap with public key"] --> C1["KEM ciphertext c"]
        ENC --> SEC["Shared secret k"]
        KDF["Key derivation with context"] --> DEMKEY["Symmetric data key"]
        SEC --> KDF
        DATA["Plaintext data"] --> AEAD["AEAD encryption"]
        DEMKEY --> AEAD
        AEAD --> C2["Encrypted data"]
    end
    PUB --> ENC
    C1 --> RECIP["Recipient"]
    C2 --> RECIP
    RECIP --> DEC["Decap with private key"]
    PRIV["Recipient private key"] --> DEC
    DEC --> S2["Recovered secret k"]
    S2 --> KDF2["Same key derivation"]
    KDF2 --> DKEY["Same symmetric key"]
    DKEY --> DAEAD["AEAD decryption"]
    C2 --> DAEAD
    DAEAD --> MSG["Recovered plaintext"]
```

The context bound into the KDF is essential. It should include the KEM algorithm identifier, the DEM algorithm identifier, the version of the protocol, and the identities or public keys of the parties. Without this binding, a clever attacker can redirect a key from one context to another.

## A practical library example

The `cryptography` library does not expose RSA-KEM as a high-level API, because the raw-RSA construction is easy to misuse. The following example shows the closely related and widely deployed pattern of wrapping a random symmetric key with RSA-OAEP and deriving a data key with HKDF. It is labelled as hybrid key transport, not pure RSA-KEM.

```python
import os
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

oaep = padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA256()),
    algorithm=hashes.SHA256(),
    label=None,
)

# Sender side: generate a random secret and wrap it.
secret = os.urandom(32)
wrapped = public_key.encrypt(secret, oaep)

context = b"example hybrid scheme v1"

def derive_key(secret_material):
    hkdf = HKDF(
        algorithm=hashes.SHA256(),
        length=32,
        salt=None,
        info=context,
    )
    return hkdf.derive(secret_material)

data_key = derive_key(secret)

nonce = os.urandom(12)
ciphertext = AESGCM(data_key).encrypt(nonce, b"payload", None)

# Recipient side: unwrap and derive the same key.
recovered_secret = private_key.decrypt(wrapped, oaep)
recovered_key = derive_key(recovered_secret)
plaintext = AESGCM(recovered_key).decrypt(nonce, ciphertext, None)

print("plaintext recovered:", plaintext == b"payload")
```

Objective: demonstrate the hybrid pattern in which a public-key operation protects a random secret and a KDF produces a symmetric key for authenticated encryption.

Dependencies: Python 3.11 or later with `pip install cryptography`.

Important parts: `os.urandom(32)` supplies 256 bits of entropy, matching the strength of the underlying hash. The OAEP object applies the standard RSA padding. HKDF with an `info` context binds the derived key to this example scheme, and a fresh HKDF object is created for each derivation because the library finalises an HKDF context after one use. AES-GCM provides authenticated encryption with a fresh 12-octet nonce.

Expected output: the final print statement reports that the plaintext was recovered.

Common errors: reusing the nonce with the same data key, using `random` instead of `os.urandom`, omitting the context from HKDF, and treating the wrapped secret as an encryption key directly.

Security properties: confidentiality and integrity of the payload, freshness of the wrapping secret, and a clean separation between key establishment and data encryption. Production limitations: this example has no sender authentication or certificate validation, and a real protocol must authenticate the public key and bind the whole transcript.

## Comparison with key exchange

Key exchange and key encapsulation solve similar problems with different mechanics. In ephemeral Diffie-Hellman both parties contribute randomness and neither can control the shared secret alone. In a KEM the initiator chooses the secret and sends a ciphertext to the recipient. The recipient's public key must be available and trusted before encapsulation.

Key exchange with ephemeral keys naturally provides forward secrecy when the ephemeral secrets are discarded. A KEM using a long-term recipient key does not provide forward secrecy: if that key is later compromised, all previously encapsulated secrets can be recovered. Post-quantum hybrid designs combine an ephemeral classical exchange with a KEM to obtain both quantum resistance and forward secrecy.

KEMs have an advantage in protocols where one party is offline or where a message must be encrypted to a recipient who will read it later, such as email. A key exchange requires both parties to be online and interacting.

## KEMs and the post-quantum transition

The post-quantum standards selected by NIST include one KEM and two signature schemes. ML-KEM, standardised in FIPS 203, is derived from the CRYSTALS-Kyber design and is a lattice-based KEM with IND-CCA2 security. It has much smaller ciphertexts and public keys than earlier lattice proposals and is fast enough for general use.

Because lattice assumptions are relatively new compared with factoring and discrete logarithms, early deployments combine ML-KEM with X25519 or ECDHE. The combined shared secret is the concatenation or hash of both contributions, so an attacker must break both mechanisms. This hybrid approach is described in [[Hybrid-Post-Quantum-Key-Exchange]] and is being standardised in protocol specifications.

## Summary

A KEM encapsulates a freshly generated random secret under a public key, with security stated as indistinguishability under adaptive chosen-ciphertext attack. RSA-KEM illustrates the pattern using raw RSA on a full-domain random value plus a KDF, but it is easy to implement incorrectly. KEMs compose with AEAD in the KEM/DEM pattern to give hybrid encryption, and ML-KEM is the current post-quantum standard. The next notes move from mechanisms to trust: how public keys are authenticated through infrastructure, certificate authorities, and certificates.

## References

- [FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard](https://csrc.nist.gov/pubs/fips/203/final) — National Institute of Standards and Technology, 2024. Accessed 2026-11-24.
- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [ISO/IEC 18033-2: Information technology — Security techniques — Encryption algorithms — Part 2: Asymmetric ciphers](https://www.iso.org/standard/37969.html) — ISO/IEC, 2006. Accessed 2026-11-24.
- [NIST SP 800-56B Revision 2: Pair-Wise Key-Establishment Using Integer Factorization Cryptography](https://csrc.nist.gov/pubs/sp/800/56/b/r2/final) — Elaine Barker et al., NIST, 2019. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, 2018. Accessed 2026-11-24.
- [Python cryptography documentation: Key derivation functions](https://cryptography.io/en/latest/hazmat/primitives/key-derivation-functions/) — Python Cryptographic Authority, current. Accessed 2026-11-24.
