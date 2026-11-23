---
title: RSA-OAEP
aliases:
  - RSAES-OAEP
  - Optimal Asymmetric Encryption Padding
tags:
  - cryptography
  - asymmetric
  - rsa
  - padding
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA-OAEP

> [!info]+ Key idea
>
> RSA-OAEP is the modern RSA encryption scheme. It masks the message with a random seed before exponentiation and checks a precise structure on decryption, giving randomised ciphertexts and resistance to adaptive chosen-ciphertext attacks when failures are handled uniformly.

## History and standardisation

Optimal Asymmetric Encryption Padding, or OAEP, was introduced by Mihir Bellare and Phillip Rogaway in 1994. It was designed to turn a deterministic trapdoor permutation such as raw RSA into a randomised encryption scheme with strong security properties. PKCS #1 version 2.0 adopted it in 1998, and the current specification is in RFC 8017, section 7.1, as RSAES-OAEP.

The security history is instructive. Bellare and Rogaway originally proved a property called plaintext awareness, but the precise flavour of chosen-ciphertext security it implied was weaker than later protocols required. In 2001 Victor Shoup showed that OAEP could not be proven secure against adaptive chosen-ciphertext attacks in the general case under the original argument. Shortly afterward, Fujisaki, Okamoto, Pointcheval, and Stern proved that RSA-OAEP is secure against adaptive chosen-ciphertext attacks in the random oracle model, using lattice reduction to show that partial inversion of RSA suffices for full inversion. RFC 8017 discusses this history and notes that the resulting reduction is not tight for concrete parameters. The practical conclusion is that OAEP is well founded, but its proof should not be overstated.

## Parameters and notation

| Symbol | Meaning |
|---|---|
| $k$ | Length of the RSA modulus in octets |
| $hLen$ | Output length of the hash function in octets |
| $mLen$ | Length of the message in octets |
| $L$ | Optional label, empty by default |
| $\text{lHash}$ | $H(L)$, the hash of the label |
| $M$ | The message octet string |
| $EM$ | Encoded message of length $k$ |
| $\text{MGF}$ | Mask generation function, normally MGF1 |
| $seed$ | Random octet string of length $hLen$ |

The message capacity is

$$
mLen \le k - 2\,hLen - 2.
$$

For a 2048-bit modulus ($k = 256$) with SHA-256 ($hLen = 32$), the limit is 190 octets. With SHA-512 ($hLen = 64$), it is 126 octets. For a 3072-bit modulus ($k = 384$) with SHA-256, the limit is 318 octets.

## The encoding operation in full

Encryption takes the recipient's public key $(n, e)$, the message $M$, and the label $L$. The steps follow RFC 8017 section 7.1.1.

1. Length checking. Reject if the label is too long for the hash or if $mLen > k - 2hLen - 2$.
2. Compute $\text{lHash} = H(L)$.
3. Build the padding string $PS$ of $k - mLen - 2hLen - 2$ zero octets. This may be empty when the message is at the maximum length.
4. Build the data block

$$
DB = \text{lHash} \,\|\, PS \,\|\, \texttt{0x01} \,\|\, M.
$$

Its length is $k - hLen - 1$ octets.
5. Generate a random seed of $hLen$ octets using a cryptographically secure generator.
6. Compute the data-block mask and masked data block:

$$
\text{dbMask} = \text{MGF}(seed,\, k - hLen - 1),
$$
$$
\text{maskedDB} = DB \oplus \text{dbMask}.
$$

7. Compute the seed mask and masked seed:

$$
\text{seedMask} = \text{MGF}(\text{maskedDB},\, hLen),
$$
$$
\text{maskedSeed} = seed \oplus \text{seedMask}.
$$

8. Build the encoded message

$$
EM = \texttt{0x00} \,\|\, \text{maskedSeed} \,\|\, \text{maskedDB}.
$$

9. Convert to an integer with $m = \text{OS2IP}(EM)$, compute $c = m^e \bmod n$, and convert to ciphertext with $C = \text{I2OSP}(c, k)$.

The leading zero octet is essential: it guarantees $EM < 2^{8(k-1)} \le n$ for a properly sized modulus, so the OS2IP result is in the valid input range for RSAEP.

The structure can be shown compactly.

```mermaid
flowchart TD
    LH["lHash equals hash of label L"] --> DB["DB equals lHash plus PS plus 0x01 plus message"]
    PS["Zero padding string PS"] --> DB
    M["Message M"] --> DB
    SEED["Random seed of hLen octets"] --> MASK1["MGF1 from seed produces dbMask"]
    DB --> XOR1["XOR with dbMask"]
    MASK1 --> XOR1
    XOR1 --> MDB["maskedDB"]
    MDB --> MASK2["MGF1 from maskedDB produces seedMask"]
    MASK2 --> XOR2["seed XOR seedMask"]
    SEED --> XOR2
    XOR2 --> MS["maskedSeed"]
    ZERO["Leading zero octet"] --> EM["EM equals zero plus maskedSeed plus maskedDB"]
    MS --> EM
    MDB --> EM
    EM --> RSA["RSAEP with public key produces ciphertext C"]
```

## The decoding operation in full

Decryption follows RFC 8017 section 7.1.2.

1. Length checks: reject if the label is too long, the ciphertext is not $k$ octets, or $k < 2hLen + 2$.
2. Convert the ciphertext to an integer $c$ with OS2IP, apply RSADP to obtain $m$, and convert $m$ to $EM$ of length $k$ with I2OSP. Reject if $c \ge n$.
3. Split $EM$ into the leading octet, $\text{maskedSeed}$ of $hLen$ octets, and $\text{maskedDB}$ of $k - hLen - 1$ octets.
4. Recover the seed:

$$
\text{seedMask} = \text{MGF}(\text{maskedDB},\, hLen), \qquad seed = \text{maskedSeed} \oplus \text{seedMask}.
$$

5. Recover the data block:

$$
\text{dbMask} = \text{MGF}(seed,\, k - hLen - 1), \qquad DB = \text{maskedDB} \oplus \text{dbMask}.
$$

6. Check the structure: the leading octet must be `0x00`; the first $hLen$ octets of $DB$ must equal $\text{lHash}$; after that there must be zero or more `0x00` octets followed by a single `0x01`. If any check fails, report a generic decryption error.
7. Return the message $M$ following the `0x01` octet.

Every failure, including wrong ciphertext length, out-of-range representative, and any structural mismatch, must produce the same error and should take the same amount of time. This is the central implementation requirement for OAEP; see [[RSA-Decryption]] and [[Bleichenbacher-Attack]].

## MGF1 in detail

RFC 8017 defines the mask generation function MGF1 from a hash function $H$:

$$
\text{MGF1}(seed, maskLen) = H(seed \,\|\, I(0)) \,\|\, H(seed \,\|\, I(1)) \,\|\, \cdots
$$

where $I(counter)$ is the four-octet big-endian encoding of the counter, starting at zero, and the concatenation is truncated to exactly $maskLen$ octets.

For a 2048-bit modulus and SHA-256, $\text{dbMask}$ requires $k - hLen - 1 = 256 - 32 - 1 = 223$ octets, so seven hash blocks are computed and the last is truncated. The seed mask requires exactly 32 octets, so one hash block is computed. The cost of masking is therefore small compared with the RSA exponentiation.

The hash used for MGF1 should be the same as the main hash unless a protocol explicitly says otherwise, and the choice must be fixed for a given key. Algorithm identifiers in certificate and protocol formats record this choice.

## Why the construction works

The security intuition rests on the properties of the mask generation function and the random seed.

- The seed masks the data block, so an attacker who does not know the seed sees a pseudorandom block and learns nothing about $M$.
- The data block masks the seed in the other direction, so an attacker cannot recover the seed without inverting the RSA function or inverting the hash-based mask.
- The structure checks make malformed ciphertexts detectable with overwhelming probability. A random residue has only a $2^{-8}$ chance of starting with the required zero octet, and further checks reduce this further.
- Fresh randomness means encrypting the same message twice gives different encoded blocks and different ciphertexts.

The reduction to the RSA inversion problem is proven in the random oracle model, where MGF1 and the hash are treated as ideal random functions. RFC 8017 notes that the reduction is not tight: an attacker against OAEP does not translate into an equally efficient RSA inverter. There are also results showing that the security depends on the hash and mask being modelled appropriately. These caveats motivate hybrid KEM constructions with tighter proofs, discussed in [[Key-Encapsulation]].

## Manger's attack and error handling

In 2003, James Manger described an attack against OAEP implementations that reveal different timing or behaviour depending on which structural check failed. If an implementation returns early when the leading octet is wrong, an attacker can use timing to learn information about the decoded block and, with enough queries, recover the plaintext. This is an OAEP analogue of the Bleichenbacher attack against PKCS #1 v1.5 encryption.

The defence is to decode the whole block and perform all checks before reporting failure, and to return a single generic error. RFC 8017 explicitly explains that the decoding and encoding operations are embedded in the scheme specification rather than defined separately, precisely so that implementers handle errors correctly. See [[Bleichenbacher-Attack]] and [[ROBOT-Attack]].

## Library example with explicit parameters

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

oaep_sha256 = padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA256()),
    algorithm=hashes.SHA256(),
    label=None,
)

message = b"OAEP demonstration"
ciphertext = public_key.encrypt(message, oaep_sha256)
print("ciphertext octets:", len(ciphertext))
print("decrypted:", private_key.decrypt(ciphertext, oaep_sha256) == message)

oaep_sha512 = padding.OAEP(
    mgf=padding.MGF1(algorithm=hashes.SHA512()),
    algorithm=hashes.SHA512(),
    label=None,
)
print("capacity with SHA-256:", 256 - 2 * 32 - 2)
print("capacity with SHA-512:", 256 - 2 * 64 - 2)
```

Objective: show how hash and MGF choices are bound to an OAEP operation and how they affect message capacity.

Dependencies: Python 3.11 or later with `pip install cryptography`.

Important parts: the `mgf` and `algorithm` parameters are set independently in the API, but best practice is to use the same hash for both. The `label` parameter is `None`, corresponding to the empty label; using a non-empty label on one side and not the other causes decryption failure. The capacity calculations use the formula $k - 2hLen - 2$.

Expected output: a 256-octet ciphertext, a successful round trip, and capacities of 190 and 126 octets.

Common errors: mixing hashes between encryption and decryption, using a label inconsistently, and exceeding the capacity limit, which raises a `ValueError`.

Security properties: the library performs full OAEP encoding, masking, and strict decoding. Production limitations: the example does not authenticate the sender or validate the public key, and real systems should use a KEM or OAEP to carry a symmetric key rather than encrypt application data directly.

## Comparing OAEP with PKCS #1 v1.5 encryption

| Property | OAEP | PKCS #1 v1.5 encryption |
|---|---|---|
| Randomised | Yes, via the seed | Yes, via random padding octets |
| Structural checks | Hash, leading zero, zero string, marker | Marker byte and at least eight nonzero octets |
| Chosen-ciphertext security | Proven under stated assumptions | Broken by Bleichenbacher if an oracle exists |
| Standard status | Required for new applications | Compatibility only |
| Message capacity with 2048-bit key and SHA-256 | 190 octets | 245 octets |

OAEP has slightly lower capacity because it reserves space for a hash and a seed, but the security gain is decisive.

## Summary

RSA-OAEP encodes a message with a label hash, zero padding, a marker, and a random seed, then masks the data block and seed with MGF1 before exponentiation. Decoding reverses the masks, checks the structure, and returns a single generic error on any failure. The scheme is required for new applications by RFC 8017 and has a security reduction in the random oracle model, with the caveat that the reduction is not tight. Careful error handling is essential to prevent Manger-style timing attacks. The next note covers the signature analogue, PSS.

## References

- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [Optimal Asymmetric Encryption](https://link.springer.com/content/pdf/10.1007/BFb0048926.pdf) — Mihir Bellare and Phillip Rogaway, EUROCRYPT 1994, Springer, 1994. Accessed 2026-11-24.
- [OAEP Reconsidered](https://link.springer.com/content/pdf/10.1007/3-540-44647-8_20.pdf) — Victor Shoup, CRYPTO 2001, Springer, 2001. Accessed 2026-11-24.
- [Chosen Ciphertext Attacks Against Protocols Based on the RSA Encryption Standard PKCS #1](https://link.springer.com/content/pdf/10.1007/BFb0055716.pdf) — Daniel Bleichenbacher, CRYPTO 1998, Springer, 1998. Accessed 2026-11-24.
- [A Chosen Ciphertext Attack on RSA Optimal Asymmetric Encryption Padding as Standardized in PKCS #1 v2.0](https://link.springer.com/content/pdf/10.1007/978-3-540-45146-4_16.pdf) — James Manger, CRYPTO 2001, Springer, 2001. Accessed 2026-11-24.
- [Python cryptography documentation: OAEP](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/padding/#cryptography.hazmat.primitives.asymmetric.padding.OAEP) — Python Cryptographic Authority, current. Accessed 2026-11-24.
