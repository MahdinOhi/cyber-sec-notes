---
title: AES Key Sizes and Rounds
aliases:
  - AES-128 vs AES-192 vs AES-256
  - AES security levels
tags:
  - cryptography
  - symmetric
  - aes
  - key-management
type: concept
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# AES Key Sizes and Rounds

> [!info]+ Key idea
>
> AES has three key sizes and three matching round counts. A longer key gives a larger search space, and the extra rounds exist so that the cipher's diffusion and confusion keep pace with that larger space. All three variants use the same 128-bit block and the same four transformations; only the key length, number of rounds, and amount of key material change.

## 1. The three variants

FIPS 197 defines exactly three parameter sets. There is no AES with a 64-bit block, a 512-bit key, or any other combination. Choosing AES always means choosing one of these.

| Property | AES-128 | AES-192 | AES-256 |
|---|---|---|---|
| Cipher key length | 128 bits / 16 bytes | 192 bits / 24 bytes | 256 bits / 32 bytes |
| Key words $N_k$ | 4 | 6 | 8 |
| Block size | 128 bits | 128 bits | 128 bits |
| State columns $N_b$ | 4 | 4 | 4 |
| Rounds $N_r$ | 10 | 12 | 14 |
| Full rounds (with MixColumns) | 9 | 11 | 13 |
| Final rounds | 1 | 1 | 1 |
| Key additions | 11 | 13 | 15 |
| Expanded key words | 44 | 52 | 60 |
| Round constant values used | 1 to 10 | 1 to 8 | 1 to 7 |

The relationship $N_r = N_k + 6$ holds in every case. This is not an arbitrary formula. The designers selected round counts so that the best known attacks on reduced-round versions would still leave a comfortable margin for the full cipher, and the pattern happens to be linear across the three key sizes.

> [!note]+ Rcon count detail
>
> Although AES-192 uses 8 round constants and AES-256 uses 7 in their respective schedules, the round constant index is determined by $i/N_k$ for indices that are multiples of $N_k$. The highest indices reached stay within the published Rcon table. [[AES-Key-Expansion]] gives the exact loops.

## 2. How the round count affects the cipher

Adding rounds does not change what each round does. Every full round still applies [[AES-SubBytes]], [[AES-ShiftRows]], [[AES-MixColumns]], and [[AES-AddRoundKey]]. What changes is how many times the data is substituted and mixed.

This matters because attacks such as differential cryptanalysis and linear cryptanalysis work by finding patterns that survive a certain number of rounds. As rounds accumulate, the probability of a useful pattern surviving drops sharply. The designers chose 10, 12, and 14 rounds so that the full cipher sits well beyond the longest attack known at the time, with a large safety margin confirmed by two decades of subsequent analysis.

A larger key also means an attacker has more possible keys to search, but it does not make each round intrinsically stronger. The extra rounds are there so that the cipher's internal diffusion keeps up with the larger key space. Without them, a 256-bit key might be partially compensated for by an attack that needs less than the full key material.

## 3. Brute-force cost

For a key of $n$ bits, an exhaustive search tries up to $2^n$ candidate keys. On average, the correct key is found after about $2^{n-1}$ trials. The practical question is whether that number is reachable.

| Key size | Candidate keys | Approximate decimal |
|---|---|---|
| 56 bits, DES | $2^{56}$ | $7.2 \times 10^{16}$ |
| 128 bits | $2^{128}$ | $3.4 \times 10^{38}$ |
| 192 bits | $2^{192}$ | $6.3 \times 10^{57}$ |
| 256 bits | $2^{256}$ | $1.2 \times 10^{77}$ |

Even $2^{128}$ is physically unreachable with classical computing. To make this concrete, a machine capable of testing a billion keys per second would need about $10^{13}$ years to search half of a 128-bit keyspace, which is roughly a thousand times the age of the universe. AES-192 and AES-256 are correspondingly further out.

The reason to choose more than 128 bits is therefore not current brute force. It is caution about the future. A large-scale quantum computer running Grover's algorithm can search an unstructured space of size $2^n$ in about $2^{n/2}$ operations. Under that model, AES-128 offers roughly 64 bits of post-quantum search resistance, AES-192 about 96, and AES-256 about 128. Since 128 bits remains a comfortable margin, AES-256 is often chosen for information that must stay secret for decades. This is a theoretical consideration today, not an emergency.

## 4. Official test vectors for all three sizes

FIPS 197 Appendix B, C, and D publish known-answer tests using the same plaintext and related keys. These values are reproduced here and were verified on 2026-11-24 with Python 3.13.12 and the `cryptography` 50.0.0 library.

```text
Plaintext (all three):
32 43 f6 a8 88 5a 30 8d 31 31 98 a2 e0 37 07 34

AES-128 key:
2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c
AES-128 ciphertext:
39 25 84 1d 02 dc 09 fb dc 11 85 97 19 6a 0b 32

AES-192 key:
2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c
4f 5c 5d 63 54 5a 7a 0e
AES-192 ciphertext:
04 cd 32 07 d3 21 95 03 41 bb ba f2 6d 13 d5 27

AES-256 key:
2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c
4f 5c 5d 63 54 5a 7a 0e 12 34 56 78 9a bc de f0
AES-256 ciphertext:
04 30 9d c4 b3 93 61 87 bd d1 c3 e0 3e 25 f4 ef
```

Notice that the AES-192 and AES-256 keys extend the AES-128 key rather than being independent random values. That is a property of the test vectors only. Real keys should be generated randomly with a cryptographically secure generator such as Python's `secrets` module, as explained in [[Key-and-Nonce-Generation]].

### Verification code

This test-only code checks all three vectors with a library. ECB is used solely because it applies the raw block cipher with no mode machinery.

```python
# Test-only code: verifies all FIPS 197 AES known-answer tests.
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes

plaintext = bytes.fromhex("3243f6a8885a308d313198a2e0370734")
vectors = {
    128: ("2b7e151628aed2a6abf7158809cf4f3c",
          "3925841d02dc09fbdc118597196a0b32"),
    192: ("2b7e151628aed2a6abf7158809cf4f3c4f5c5d63545a7a0e",
          "04cd3207d321950341bbbaf26d13d527"),
    256: ("2b7e151628aed2a6abf7158809cf4f3c4f5c5d63545a7a0e"
          "123456789abcdef0",
          "04309dc4b3936187bdd1c3e03e25f4ef"),
}

for bits, (key_hex, expected_hex) in vectors.items():
    key = bytes.fromhex(key_hex)
    encryptor = Cipher(algorithms.AES(key), modes.ECB()).encryptor()
    output = (encryptor.update(plaintext) + encryptor.finalize()).hex()
    assert output == expected_hex, (bits, output, expected_hex)
    print(f"AES-{bits}: {output}")
```

Expected output:

```text
AES-128: 3925841d02dc09fbdc118597196a0b32
AES-192: 04cd3207d321950341bbbaf26d13d527
AES-256: 04309dc4b3936187bdd1c3e03e25f4ef
```

The `algorithms.AES` constructor accepts 16, 24, or 32-byte keys and rejects anything else with a `ValueError`. That is a useful guard when loading keys from configuration.

## 5. Performance differences

All three variants use the same operations, so their raw throughput is similar on a given processor. AES-128 is usually the fastest because it has the fewest rounds and the shortest key schedule. AES-256 does more work per block, but AES-NI hardware makes the difference modest on modern x86 systems.

Key setup also differs. AES-128 expands 44 words, AES-192 expands 52, and AES-256 expands 60. The expansion is cheap compared with block encryption, so it matters only in applications that change keys extremely often.

In protocols, performance is rarely the deciding factor between the three. Interoperability and policy usually are. A TLS cipher suite names a specific variant, and both endpoints must support it.

## 6. How to choose

A practical decision guide looks like this.

- Use AES-128 when performance matters and the data has a normal lifetime. It is secure, widely supported, and the default in many protocols.
- Use AES-256 when data must remain secret for many years, when policy requires it, or when a post-quantum security margin is desired. Government guidance for sensitive information commonly requires 256-bit keys.
- Use AES-192 when a 192-bit key is mandated by a specific standard or interoperability requirement. It is a valid and secure middle option, but it is less commonly deployed than the other two.

The choice of key size is far less important than the choice of mode and nonce handling. A system using AES-256 with a reused GCM nonce can be catastrophically broken, while a system using AES-128 with correct authenticated encryption is sound. [[GCM]], [[Misuse-Resistant-Encryption]], and [[Nonce-Reuse-Symmetric]] cover these failure modes.

> [!warning]+ Key length does not fix a bad password
>
> If the AES key is derived from a human password, the effective security is limited by the password's entropy, not by the AES key size. A 256-bit key derived from a weak password is still weak. Use a proper password-based key derivation function such as Argon2id, described in [[Argon2id]].

## 7. Implementation and storage implications

Key length affects how keys are stored and exchanged.

- An AES-128 key is 16 bytes, often displayed as 32 hexadecimal characters.
- An AES-192 key is 24 bytes, or 48 hexadecimal characters.
- An AES-256 key is 32 bytes, or 64 hexadecimal characters.

Key management systems and hardware security modules commonly support all three. When a key is wrapped or transported, the wrapping format must record the length so the receiver knows which variant to use. A 32-byte blob could be an AES-256 key or two 16-byte keys, and context must disambiguate.

Key rotation is independent of the variant but interacts with it: deploying AES-256 may require new key hierarchy sizes and new provisioning procedures.

## 8. Misconceptions

- AES-256 does not have a 256-bit block. The block is always 128 bits.
- More rounds do not automatically mean a cipher is stronger than another cipher with fewer rounds. Round counts are meaningful only within one design.
- AES-128 is not deprecated. It remains secure and is widely deployed.
- A longer key does not protect against nonce reuse or unauthenticated encryption.
- The three variants are not different algorithms. They share the same round structure and differ only in parameters.

## 9. Design rationale in more detail

The relationship $N_r = N_k + 6$ can be read as a rule about security margins. A cipher needs enough rounds that the best known attack on a reduced-round version costs more than a brute-force search over the full key. When the key grows, brute force gets more expensive, so the number of rounds can in principle stay the same. The designers chose to increase it anyway, which gives a larger safety margin and accounts for the longer key schedule of AES-256.

The following table summarises the published attack picture as of this writing. These are research results, not practical threats.

| Variant | Full rounds | Best key-recovery result | Practicality |
|---|---|---|---|
| AES-128 | 10 | Biclique attack near $2^{126}$ | Far beyond reach |
| AES-192 | 12 | Biclique attack near $2^{190}$ | Far beyond reach |
| AES-256 | 14 | Biclique attack near $2^{254}$ | Far beyond reach |

Biclique attacks are a form of meet-in-the-middle analysis that saves a small factor over exhaustive search. A saving of two or three bits does not change the practical assessment. It does confirm that AES has no hidden structural weakness that collapses its security.

Reduced-round attacks are much cheaper: versions of AES with around 7 to 9 rounds can be attacked with specialised techniques. That is precisely why 10, 12, and 14 rounds were chosen rather than fewer. [[Differential-Cryptanalysis]] and [[Linear-Cryptanalysis]] provide the background for these techniques.

## 10. Quantum and long-term considerations

Grover's algorithm gives a quadratic speedup for searching an unstructured space. Against an $n$-bit symmetric key, the expected work falls from roughly $2^n$ to roughly $2^{n/2}$ ideal quantum operations. For AES-128 that is about $2^{64}$, which is still a very large number but much closer to feasibility than $2^{128}$. For AES-256 it is about $2^{128}$, which remains comfortable.

This reasoning assumes a fault-tolerant quantum computer with enough logical qubits and gates to run Grover's algorithm on AES, which does not exist today. It also assumes that the rest of the system, including key exchange and signatures, has been upgraded to post-quantum algorithms. Using AES-256 alone does not make a protocol post-quantum if its key exchange is classical RSA or Diffie-Hellman. [[Post-Quantum-Cryptography]] covers the broader transition, and [[ML-KEM]] describes the current NIST key encapsulation standard.

For data that must remain confidential for decades, the common recommendation is AES-256 plus post-quantum key establishment. For short-lived session traffic, AES-128 remains acceptable and is widely deployed.

## 11. Summary

AES offers three key sizes with 10, 12, and 14 rounds. The formula $N_r = N_k + 6$ connects key length to round count. All variants use the same 128-bit block and the same four transformations, and their known-answer tests are published in FIPS 197. AES-128 is secure and fast; AES-256 gives a larger margin and better post-quantum search resistance. In practice, correct mode choice, nonce management, and authentication matter more than the difference between 128 and 256 bits.

## References

- National Institute of Standards and Technology. FIPS 197: Advanced Encryption Standard, Sections 5, 6 and Appendices B, C, D. November 2001. https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.197.pdf. Accessed 2026-11-24.
- National Institute of Standards and Technology. SP 800-57 Part 1 Revision 5: Recommendation for Key Management, Section 5. May 2020. https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf. Accessed 2026-11-24.
- National Institute of Standards and Technology. IR 8105: Report on Post-Quantum Cryptography. April 2016. https://nvlpubs.nist.gov/nistpubs/ir/2016/NIST.IR.8105.pdf. Accessed 2026-11-24.
- Grover, Lov K. A Fast Quantum Mechanical Algorithm for Database Search. STOC 1996. https://dl.acm.org/doi/10.1145/237814.237866. Accessed 2026-11-24.
- Bogdanov, Andrey et al. Biclique Cryptanalysis of the Full AES. ASIACRYPT 2011. https://eprint.iacr.org/2011/449. Accessed 2026-11-24.
- Python Cryptographic Authority. Python cryptography documentation, AES algorithm. Current. https://cryptography.io/en/latest/hazmat/primitives/symmetric-encryption/. Accessed 2026-11-24.
