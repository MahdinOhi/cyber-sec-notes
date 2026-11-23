---
title: RSA-PSS
aliases:
  - RSASSA-PSS
  - Probabilistic Signature Scheme
tags:
  - cryptography
  - asymmetric
  - rsa
  - signatures
  - padding
type: algorithm
status: reviewed
created: 2026-11-24
updated: 2026-11-24
---

# RSA-PSS

> [!info]+ Key idea
>
> RSA-PSS is the modern RSA signature scheme. It salts the message hash, masks the encoded block with MGF1, and uses strict verification checks, giving randomised signatures and a strong security reduction that PKCS #1 v1.5 signatures lack.

## History and standardisation

The Probabilistic Signature Scheme was introduced by Mihir Bellare and Phillip Rogaway in 1996 and refined in later work. It was designed to give RSA signatures a provable security argument under the RSA assumption, something the deterministic PKCS #1 v1.5 signature scheme did not have. PSS was adopted in PKCS #1 version 2.1 and is specified in RFC 8017 section 8.1 as RSASSA-PSS, with the encoding method EMSA-PSS in section 9.1.

The scheme has two notable properties. Signatures are randomised because a fresh salt is chosen each time, so signing the same message twice produces different signatures. And the security reduction is strong: forging a PSS signature is as hard as inverting the RSA function, in the random oracle model, with a much tighter relationship than OAEP's reduction. FIPS 186-5 includes PSS among the approved RSA signature schemes.

## Parameters and notation

| Symbol | Meaning |
|---|---|
| $M$ | Message to be signed |
| $mHash$ | $H(M)$, the message hash |
| $hLen$ | Hash output length in octets |
| $k$ | Modulus length in octets |
| $sLen$ | Salt length in octets |
| $emBits$ | $\operatorname{modBits} - 1$, the intended bit length of the encoded message |
| $emLen$ | $\lceil emBits / 8 \rceil$, the encoded message length in octets |
| $salt$ | Random octet string of length $sLen$ |
| $M'$ | $8$ zero octets $\|\| mHash \|\| salt$ |
| $H$ | Hash function, normally SHA-256 or SHA-512 |
| $\text{MGF}$ | Mask generation function, normally MGF1 |

The salt length is a parameter of the scheme. Common choices are $sLen = hLen$ and $sLen = 0$. Using a full-length salt gives the strongest reduction and randomised signatures; $sLen = 0$ produces deterministic PSS and is used where deterministic signatures are required, with a weaker but still meaningful security argument.

## The EMSA-PSS encoding operation

Signing begins by encoding the message hash into a block of the required length. The steps follow RFC 8017 section 9.1.1.

1. Compute the message hash $mHash = H(M)$, of length $hLen$.
2. Check that the message is not too long for the hash input limit and that $emLen \ge hLen + sLen + 2$.
3. Generate a random salt of $sLen$ octets.
4. Build

$$
M' = \texttt{0x00}\times 8 \,\|\, mHash \,\|\, salt.
$$

The eight zero octets are a fixed prefix that separates this construction from other uses of the hash.
5. Compute $H' = H(M')$, of length $hLen$.
6. Build the padding string $PS$ of $emLen - sLen - hLen - 2$ zero octets and form the data block

$$
DB = PS \,\|\, \texttt{0x01} \,\|\, salt.
$$

7. Compute the mask and the masked data block:

$$
dbMask = \text{MGF}(H',\, emLen - hLen - 1),
$$
$$
maskedDB = DB \oplus dbMask.
$$

8. Clear the leftmost $8\,emLen - emBits$ bits of the first octet of $\text{maskedDB}$. This makes the resulting encoded integer smaller than $n$.
9. Form the encoded message

$$
EM = maskedDB \,\|\, H' \,\|\, \texttt{0xBC}.
$$

The trailing `0xBC` byte is a fixed trailer that identifies the encoding.

The encoded message is then converted to an integer with OS2IP, and the signature representative is computed with the private key:

$$
s = \text{RSASP1}(K, m) = m^d \bmod n,
$$

where $m = \text{OS2IP}(EM)$. Finally $S = \text{I2OSP}(s, k)$ is the signature octet string.

```mermaid
flowchart TD
    MSG["Message M"] --> HASH["Compute mHash equals hash of M"]
    SALT["Fresh random salt of sLen octets"] --> MPRIME["M prime equals eight zeros plus mHash plus salt"]
    HASH --> MPRIME
    MPRIME --> H2["Compute H prime equals hash of M prime"]
    PS["Zero padding string PS"] --> DBP["DB equals PS plus 0x01 plus salt"]
    SALT --> DBP
    H2 --> MASK["MGF1 from H prime produces dbMask"]
    MASK --> XOR["DB XOR dbMask then clear high bits"]
    DBP --> XOR
    XOR --> MDB["maskedDB"]
    MDB --> EM["EM equals maskedDB plus H prime plus trailer 0xBC"]
    H2 --> EM
    EM --> SIGN["RSASP1 with private key produces signature S"]
```

## The verification operation

Verification is slightly more involved because it must recover the salt rather than being told it. The steps follow RFC 8017 section 9.1.2.

1. Length checks: reject if the signature is not $k$ octets or if $emLen < hLen + sLen + 2$.
2. Convert the signature to an integer $s$ and apply the verification primitive:

$$
m = \text{RSAVP1}((n, e), s) = s^e \bmod n.
$$

Convert $m$ to an encoded message $EM$ of length $emLen$ with I2OSP. Reject if the high bits outside $emBits$ are not zero.
3. Split $EM$ into $\text{maskedDB}$, $H'$, and the trailer byte. Reject if the trailer is not `0xBC`.
4. Recover the data block:

$$
dbMask = \text{MGF}(H',\, emLen - hLen - 1), \qquad DB = maskedDB \oplus dbMask.
$$

5. Clear the leftmost $8\,emLen - emBits$ bits of the first octet of $DB$.
6. Check that $DB$ consists of $emLen - hLen - sLen - 2$ zero octets followed by `0x01`. Reject otherwise; the salt is the final $sLen$ octets.
7. Recompute $M' = \texttt{0x00}\times 8 \,\|\, H(M) \,\|\, salt$ and compare $H(M')$ with the recovered $H'$. Accept only if they are equal.

Verification either returns "valid" or "invalid". As with decryption, a single generic failure result is good practice, although signature verification does not provide the same kind of decryption oracle because the verifier holds no secret.

## Why the construction is secure

The security argument for PSS has three ingredients.

- The salt makes the encoding probabilistic, so an attacker cannot precompute a target encoded block.
- The mask $dbMask$ is derived from $H'$, which commits to the message hash and the salt. To forge a signature an attacker must produce values that satisfy all the structural checks after the RSA operation, which requires inverting the RSA function or breaking the hash.
- The fixed prefix and trailer provide domain separation and prevent a PSS encoding from being confused with another format.

Bellare and Rogaway proved that forging a PSS signature is as hard as inverting the RSA function in the random oracle model, with a tight reduction when the salt length is chosen appropriately. This is a stronger practical statement than the corresponding result for OAEP. RFC 8017 discusses the assumptions, and FIPS 186-5 approves PSS for signature generation.

> [!important]+ PSS is randomised but deterministic variants exist
>
> With $sLen = 0$, PSS becomes deterministic: the same message and key always produce the same signature. This mode is used in some protocols for reproducibility, but it loses the full salt-based security argument. Use a full-length salt unless a protocol explicitly requires otherwise.

## Library example: signing and verifying with PSS

```python
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.asymmetric import padding, rsa

private_key = rsa.generate_private_key(public_exponent=65537, key_size=2048)
public_key = private_key.public_key()

pss = padding.PSS(
    mgf=padding.MGF1(hashes.SHA256()),
    salt_length=padding.PSS.MAX_LENGTH,
)

message = b"firmware image hash or other signed object"
sig1 = private_key.sign(message, pss, hashes.SHA256())
sig2 = private_key.sign(message, pss, hashes.SHA256())

print("signature octets:", len(sig1))
print("signatures differ:", sig1 != sig2)

public_key.verify(sig1, message, pss, hashes.SHA256())
print("valid signature accepted")

try:
    public_key.verify(sig1, b"modified message", pss, hashes.SHA256())
    print("unexpected success")
except Exception:
    print("modified message rejected")
```

Objective: show PSS signing, the effect of random salt, and strict verification.

Dependencies: Python 3.11 or later with `pip install cryptography`.

Important parts: `salt_length=padding.PSS.MAX_LENGTH` selects the largest salt that fits, corresponding to $sLen = hLen$ in the encoding. The same `pss` object and hash must be used for signing and verification. `sign()` hashes the message internally, and `verify()` raises an exception on failure.

Expected output: a 256-octet signature for a 2048-bit key, two different signatures for the same message, acceptance of a valid signature, and rejection of a modified message.

Common errors: using different salt lengths on the two sides, using a hash inconsistent with the MGF, and comparing signatures byte by byte instead of calling `verify`.

Security properties: randomised, provably secure signatures under the RSA assumption in the random oracle model. Production limitations: the example does not bind the signature to a context string or certificate, and real signing systems must protect the private key in hardware where possible.

## PSS versus PKCS #1 v1.5 signatures

| Property | RSASSA-PSS | RSASSA-PKCS1-v1_5 |
|---|---|---|
| Randomised | Yes, unless salt length is zero | No, deterministic |
| Security reduction | Tight reduction to RSA inversion | No comparable proof |
| Verification strictness | Structured checks including trailer and mask | Must compare exact expected encoding |
| Historical forgery issues | None of comparable severity | Lax verifiers enabled forgeries |
| Adoption in TLS 1.3 | Required for CertificateVerify with RSA | Not used for new handshake signatures |

A deterministic PKCS #1 v1.5 signature is not inherently insecure when verification is implemented strictly. The problem was that many verifiers searched for a hash prefix rather than reconstructing and comparing the exact encoding, which allowed attackers to append or manipulate data. RFC 8017 and later guidance therefore prefer PSS for new systems.

## PSS in protocols

TLS 1.3 uses RSASSA-PSS for RSA-based handshake signatures. The signature covers a transcript hash that includes the handshake messages, so an attacker cannot transplant a signature from one session to another. Older TLS versions used PKCS #1 v1.5 signatures. Code signing and document signing formats are gradually adding PSS support, although v1.5 remains common for compatibility. See [[TLS]], [[RSA-Digital-Signatures]], and [[Digital-Signatures]].

## Summary

RSA-PSS encodes a message hash with a random salt, a masked data block, and a fixed trailer before applying the private RSA operation. Verification recovers the salt and recomputes the hash to check the encoding. The scheme gives randomised signatures and a tight security reduction, and it is the preferred RSA signature scheme in current standards. The next note places PSS in the broader context of RSA digital signatures and key usage.

## References

- [RFC 8017: PKCS #1 RSA Cryptography Specifications Version 2.2](https://www.rfc-editor.org/rfc/rfc8017) — K. Moriarty et al., IETF, 2016. Accessed 2026-11-24.
- [The Exact Security of Digital Signatures: How to Sign with RSA and Rabin](https://link.springer.com/content/pdf/10.1007/3-540-69053-0_33.pdf) — Mihir Bellare and Phillip Rogaway, EUROCRYPT 1996, Springer, 1996. Accessed 2026-11-24.
- [FIPS 186-5: Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final) — National Institute of Standards and Technology, 2023. Accessed 2026-11-24.
- [RFC 8446: The Transport Layer Security (TLS) Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc8446) — E. Rescorla, IETF, 2018. Accessed 2026-11-24.
- [Handbook of Applied Cryptography, Chapter 11](https://cacr.uwaterloo.ca/hac/) — Alfred Menezes, Paul van Oorschot, and Scott Vanstone, CRC Press, 1996. Accessed 2026-11-24.
- [Python cryptography documentation: PSS](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/padding/#cryptography.hazmat.primitives.asymmetric.padding.PSS) — Python Cryptographic Authority, current. Accessed 2026-11-24.
